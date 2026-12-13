# SMGMT PAM - Triển khai Warpgate trên Docker Compose network bridge, VIP keepalived cho edge và controller, PostgreSQL primary/standby, OpenBao storage PostgreSQL và 1 Internal CA tự ký trên 4 node
 
- **Bối cảnh và vấn đề**: Runbook `smgmt-pam-ha-docker-runbook.md` chạy mọi container bằng `network_mode: host` và cần LB ngoài. Bản này cần: container nằm trong network bridge riêng, IP container **không trùng giữa các node**, hạn chế `extra_hosts`, dùng 1 CA tự ký cho toàn bộ cert thay vì EJBCA, **không có LB ngoài** nên phải tự có VIP cho user, sếp yêu cầu controller cũng có VIP, và đơn giản hoá vận hành (không failover PostgreSQL, SSH tới target bằng key).
- **Cách giải quyết**: Mỗi node có 1 network bridge `smgmt` với subnet riêng khai báo bằng `ipam` trong compose (lấy từ `.env`); IP container do Docker tự cấp trong subnet đó. Port dịch vụ publish ra đúng IP host. 2 VIP do keepalived (VRRP unicast) quản lý, HAProxy (host network) bind trên VIP:
    - VIP edge `172.29.10.86` (`smgmt-pam.lab.internal`): cửa vào của user, thay LB ngoài, chia tải sang Warpgate 2 edge.
    - VIP controller `172.29.10.83`: endpoint cố định để Warpgate gọi PostgreSQL (luôn về primary `smgmt-controller-01`) và OpenBao (2 node).
    PostgreSQL 18 chạy streaming replication: mọi đọc ghi vào `smgmt-controller-01`, `smgmt-controller-02` là standby và chạy job backup. OpenBao dùng PostgreSQL làm storage, HA bằng lock trong DB, static seal, chỉ lưu credential target (KV). Warpgate (image `infra/smgmt`) SSH tới target bằng SSH key của chính nó.
- **Kết quả sau khi hoàn thành**: User truy cập `https://smgmt-pam.lab.internal` (VIP edge), đăng nhập bằng password + OTP hoặc SSH public key đã import, Warpgate kết nối target bằng key riêng, session được record lên S3. Mất 1 edge hoặc 1 node OpenBao thì dịch vụ không gián đoạn (VIP chuyển trong ~3 giây). DB được backup hằng ngày từ node standby, mã hoá GPG, đẩy lên S3, có quy trình restore.
 
> [!WARNING]
> **Không có failover PostgreSQL.** VIP controller chỉ làm endpoint cố định, không làm PostgreSQL HA: mất `smgmt-controller-01` (primary) thì VIP chuyển sang node 02 nhưng Warpgate vẫn không có DB để ghi, cho tới khi node 01 được bật lại hoặc restore từ backup. Standby chỉ giữ bản sao dữ liệu và chạy backup.
 
> [!NOTE]
> **Khác biệt so với `smgmt-pam-ha-docker-runbook.md`:**
> - Docker network **bridge** + `ipam` theo node thay cho `network_mode: host`. Port publish ra `NODE_IP`, `userland-proxy` tắt. Ngoại lệ: HAProxy chạy `network_mode: host` vì phải bind lên VIP của host.
> - **VIP keepalived** cho edge (thay LB ngoài) và cho controller. keepalived chạy trên host (apt), config nằm trong project.
> - **Không dùng `extra_hosts`**: mọi kết nối giữa các node dùng IP host hoặc VIP; cert có IP SAN.
> - **1 Internal CA tự ký** (`SMGMT Lab CA`) ký mọi cert. Không có EJBCA, không có SubCA.
> - Image Warpgate: `rd-harbor-secops.servicemicro.net/infra/smgmt:20261201`.
> - SSH tới target bằng **SSH key của Warpgate** (public key import vào `authorized_keys` của target), không dùng SSH CA của OpenBao.
> - Bảo mật ở mức cơ bản: TLS + SCRAM cho DB, `pg_hba` theo IP, file secret `0600`, không có phần firewall.
 
> [!NOTE]
> `.env` có mode `0600` owner `root`, nên **chạy mọi lệnh trong runbook bằng shell root** (`sudo -i`). Phần lớn lệnh đọc password từ `.env` qua `set -a; source .env; set +a`. Lệnh nào phải gõ password thì **gõ thêm 1 dấu cách ở đầu** để không bị lưu vào `~/.bash_history`.
 
## Prerequisites
 
- **Hạ tầng**:
    - Harbor `rd-harbor-secops.servicemicro.net` có project proxy cache `docker.io` và project `infra` chứa image `smgmt:20261201`; 1 account quyền `pull` trên cả 2 project.
    - S3-compatible `172.29.70.78:3900` (Garage, region `garage`, path-style) có 2 bucket `smgmt-recordings`, `smgmt-pg-backup` và 2 access key riêng.
    - DNS nội bộ có record `smgmt-pam.lab.internal` → `172.29.10.86` (hoặc user tự thêm vào hosts máy mình).
- **Máy chủ / VM**: Ubuntu 24.04 LTS.
 
| VM                        | vCPU | RAM  | Disk                                                         | Vai trò                                       |
| ------------------------- | ---- | ---- | ------------------------------------------------------------ | --------------------------------------------- |
| `smgmt-frr`               | 2    | 4 GB | 40 GB                                                        | Router ảo lab, 3 NIC                          |
| `smgmt-controller-0[1-2]` | 4    | 8 GB | 40 GB OS + 100 GB data (SSD) mount vào `/opt/docker-compose` | PostgreSQL + OpenBao + HAProxy + keepalived   |
| `smgmt-edge-0[1-2]`       | 4    | 8 GB | 40 GB OS + 50 GB data mount vào `/opt/docker-compose`        | Warpgate + HAProxy + keepalived               |
 
- **Tài khoản và quyền**: user có `sudo` trên tất cả VM; account Harbor pull-only; 1 cặp GPG key của người phụ trách backup (private key giữ offline).
- **Mạng**: Mọi VM dùng IP `/32` trên NIC `ens33`, gateway on-link `172.29.10.250` (NIC `ens36` của `smgmt-frr`). 4 VM và `ens36` của router nằm chung 1 L2 port group (bắt buộc để VIP chuyển node bằng gratuitous ARP). VM ra được Harbor (`tcp/443`), S3 (`tcp/3900`) và apt mirror/Internet. Dải `10.250.0.0/16`, `10.251.0.0/16` không được dùng ở bất kỳ đâu trong mạng doanh nghiệp (Docker dùng nội bộ trên từng host).
- **Kiến thức nền**: Docker Compose, Docker bridge networking, keepalived/VRRP, PostgreSQL physical replication, OpenBao/Vault, X.509.
 
> [!WARNING]
> Triển khai mới nên không ảnh hưởng hệ thống đang chạy. Mục **Kiểm thử HA** và **Restore vào cụm đang chạy** chủ động dừng dịch vụ: làm trong maintenance window.
 
## Thông tin Planning liên quan
 
| Thành phần                | Giá trị                                                   | Ghi chú                                                |
| ------------------------- | --------------------------------------------------------- | ------------------------------------------------------ |
| `smgmt-frr` uplink        | `172.29.70.79/24` - NIC `ens33`                           | Default gw `172.29.70.254`                             |
| `smgmt-frr` other-service | `172.29.25.79/24` - NIC `ens35`                           | NTP, DNS                                               |
| `smgmt-frr` VM segment    | `172.29.10.250/32` - NIC `ens36`                          | Gateway on-link của mọi VM                             |
| `smgmt-controller-01`     | `172.29.10.81/32` - NIC `ens33`                           | PostgreSQL **primary** + OpenBao + HAProxy             |
| `smgmt-controller-02`     | `172.29.10.82/32` - NIC `ens33`                           | PostgreSQL **standby** + job backup + OpenBao + HAProxy |
| **VIP controller**        | `172.29.10.83/32` - VRRP `virtual_router_id 83`           | `:5432` → primary node 01, `:8200` → OpenBao 2 node    |
| `smgmt-edge-01`           | `172.29.10.84/32` - NIC `ens33`                           | Warpgate + HAProxy                                     |
| `smgmt-edge-02`           | `172.29.10.85/32` - NIC `ens33`                           | Warpgate + HAProxy                                     |
| **VIP edge**              | `172.29.10.86/32` - VRRP `virtual_router_id 86`           | `smgmt-pam.lab.internal`, cửa vào của user             |
| Thư mục project           | `/opt/docker-compose/smgmt`                               | Compose, `.env`, config, keepalived, script, data      |
| Internal CA               | `SMGMT Lab CA` - thư mục `~/smgmt-ca` trên `smgmt-controller-01` | Ký mọi cert                                     |
| S3 endpoint               | `http://172.29.70.78:3900`                                | Region `garage`, path-style                            |
| S3 bucket recording       | `smgmt-recordings` - key `smgmt-key`                      | Warpgate ghi                                           |
| S3 bucket backup          | `smgmt-pg-backup` - key `smgmt-backup-key`                | Key riêng cho backup                                   |
| Harbor                    | `rd-harbor-secops.servicemicro.net` - `172.29.70.107`     | Account `trainee`, quyền `pull`                        |
| NTP / DNS                 | `172.29.25.1`, `172.29.25.2` / `172.29.25.95`             |                                                        |
| PostgreSQL database       | `smgmt` (Warpgate), `smgmt_bao` (OpenBao storage)         | Owner cùng tên                                         |
| OpenBao mount / AppRole   | `smgmt` (KV v2) / role `smgmt`, policy `smgmt-policy`     |                                                        |
| Lịch backup               | `01:47` hằng ngày                                         | Chạy trên node standby                                 |
| Version                   | `docker.io` + `docker-compose-v2` (Ubuntu 24.04 archive)  |                                                        |
| Version                   | `keepalived` (Ubuntu 24.04 archive)                       | Chạy trên host                                         |
| Version                   | `postgres:18`                                             | Image official qua Harbor proxy                        |
| Version                   | `openbao/openbao:2.7.2`                                   | PostgreSQL HA backend + static seal                    |
| Version                   | `infra/smgmt:20261201`                                    | Image Warpgate build nội bộ                            |
| Version                   | `haproxy:2.8`                                             | LTS, hỗ trợ named `defaults`                           |
| Version                   | `amazon/aws-cli:<AWSCLI_TAG>`                             | Đẩy backup lên S3, pin 1 tag                           |
 
#### IP planning cho Docker network
 
Mỗi node có subnet bridge riêng, octet thứ 3 = octet cuối IP host, nhìn IP container là biết container nằm trên node nào (log, `pg_hba`, `tcpdump`). IP từng container **do Docker tự cấp** trong subnet đó: không chỗ nào trong hệ thống tham chiếu 1 IP container cụ thể, chỉ tham chiếu cả subnet hoặc IP gateway. Subnet chỉ tồn tại bên trong từng host, traffic ra ngoài được masquerade thành IP host, nên không cần khai route trên router.
 
| Node                  | Network `smgmt` (`ipam`) | Gateway          | Container trong network                     |
| --------------------- | ------------------------ | ---------------- | ------------------------------------------- |
| `smgmt-controller-01` | `10.250.81.0/24`         | `10.250.81.1`    | `smgmt-postgres`, `smgmt-openbao`           |
| `smgmt-controller-02` | `10.250.82.0/24`         | `10.250.82.1`    | `smgmt-postgres`, `smgmt-openbao`           |
| `smgmt-edge-01`       | `10.250.84.0/24`         | `10.250.84.1`    | `smgmt-warpgate`                            |
| `smgmt-edge-02`       | `10.250.85.0/24`         | `10.250.85.1`    | `smgmt-warpgate`                            |
| Mọi node              | `docker0` (`bip`)        | `10.250.0.1/24`  | Container tạm (`docker run --rm`)           |
| Mọi node              | `default-address-pools`  | `10.251.0.0/16` chia `/24` | Network Docker tạo mà không khai `ipam` |
| Mọi node              | host network             | -                | `smgmt-haproxy` (bind VIP)                  |
 
Vì sao phải khai `bip` + `default-address-pools`: pool mặc định của Docker là `172.17.0.0/16` → `172.31.0.0/16`. Mỗi network mới lấy 1 `/16` kế tiếp, tới lúc nào đó Docker cấp `172.29.0.0/16` cho 1 network → host có route `172.29.0.0/16` trỏ vào bridge, **mất kết nối tới controller, Harbor, S3**. Khai pool riêng loại bỏ hẳn khả năng này.
 
#### Layout thư mục
 
**Controller**
 
```text
/opt/docker-compose/smgmt/
├── docker-compose.yml
├── .env                         # Image, UID, node info, network, password (0600)
├── pki/ca.crt
├── postgres/
│   ├── postgresql.conf
│   ├── pg_hba.conf
│   └── tls/                     # ca.crt, node.crt, node.key (UID postgres)
├── openbao/
│   ├── openbao.hcl
│   ├── tls/                     # ca.crt, node.crt, node.key (UID openbao)
│   └── secrets/unseal-static-1.key
├── haproxy/                     # haproxy.cfg, run/admin.sock
├── keepalived/keepalived.conf   # symlink từ /etc/keepalived/keepalived.conf
├── backup/                      # backup-operator.pub.asc, gnupg/
├── scripts/pg-backup.sh
└── data/
    ├── pgsql/                   # .pgpass + 18/docker (PGDATA)
    ├── openbao-log/
    ├── pg-backup/
    └── restore/
```
 
**Edge**
 
```text
/opt/docker-compose/smgmt/
├── docker-compose.yml
├── .env
├── pki/                         # ca.crt, ca-bundle.crt
├── haproxy/                     # haproxy.cfg, certs/smgmt-pam.pem, run/admin.sock
├── keepalived/keepalived.conf   # symlink từ /etc/keepalived/keepalived.conf
├── smgmt/tls/                # tls.crt, tls.key
└── data/smgmt/               # smgmt.yaml, SSH host key, recordings-scratch
```
 
#### Danh sách port
 
Port publish của container bridge gắn **đúng IP host** (`NODE_IP:port:port`), HAProxy bind **đúng VIP**. Không có gì bind `0.0.0.0`.
 
| Node       | Địa chỉ:port                                                         | Thành phần                   | Ai kết nối                                   |
| ---------- | -------------------------------------------------------------------- | ---------------------------- | -------------------------------------------- |
| controller | `NODE_IP:5432`                                                       | `smgmt-postgres` (publish)   | HAProxy controller, standby, OpenBao         |
| controller | `NODE_IP:8200`, `NODE_IP:8201`                                       | `smgmt-openbao` (publish)    | HAProxy controller, OpenBao node kia         |
| controller | `172.29.10.83:5432`, `172.29.10.83:8200`                             | `smgmt-haproxy` (VIP)        | Warpgate 2 edge                              |
| controller | VRRP (IP protocol 112) unicast                                       | keepalived                   | Controller kia                               |
| edge       | `NODE_IP:8888`                                                       | `smgmt-warpgate` (publish)   | HAProxy edge (L7), edge kia (peer traffic)   |
| edge       | `NODE_IP:2222`, `:33306`, `:55432`, `:8443`, `:3389`                 | `smgmt-warpgate` (publish)   | HAProxy edge (L4 + PROXY v2)                 |
| edge       | `172.29.10.86:80/443/22/3306/5432/6443/3389`                         | `smgmt-haproxy` (VIP)        | User                                         |
| edge       | `NODE_IP:22`                                                         | `sshd` của host              | Admin                                        |
| edge       | VRRP (IP protocol 112) unicast                                       | keepalived                   | Edge kia                                     |
 
## Diagram
 
```mermaid
flowchart TD
    User[User / Admin] -- "1. HTTPS 443, SSH 22, RDP..." --> VE["VIP edge 172.29.10.86<br/>smgmt-pam.lab.internal<br/>keepalived + HAProxy"]
    VE -- "2. NODE_IP:8888 L7 / :2222... L4 + PROXY v2" --> E["smgmt-edge-01 / 02<br/>bridge 10.250.84-85.0/24<br/>smgmt-warpgate"]
    E -- "3. VIP :5432 DB smgmt<br/>VIP :8200 OpenBao" --> VC["VIP controller 172.29.10.83<br/>keepalived + HAProxy"]
    VC -- "4. :5432 luôn về primary" --> C1["smgmt-controller-01<br/>bridge 10.250.81.0/24<br/>PG primary + OpenBao"]
    VC -- ":8200 node còn sống" --> C2
    C1 -- "5. streaming replication async" --> C2["smgmt-controller-02<br/>bridge 10.250.82.0/24<br/>PG standby + OpenBao"]
    C2 -- "OpenBao storage -> 172.29.10.81:5432" --> C1
    C2 -- "6. pg_dump + GPG hằng ngày" --> S3[S3 172.29.70.78:3900]
    E -- "7. Recording" --> S3
    E -- "8. SSH bằng key của Warpgate<br/>nguồn = IP host edge" --> T[Target servers]
```
 
Luồng IP (ví dụ Warpgate edge-01 ghi DB khi VIP controller đang ở node 01):
 
```text
smgmt-warpgate 10.250.84.x --> br-smgmt --> MASQUERADE --> 172.29.10.84 --> VIP 172.29.10.83:5432 (controller-01)
  --> smgmt-haproxy (host network) mở kết nối mới tới 172.29.10.81:5432 (IP host của chính node)
  --> DNAT (publish) + MASQUERADE src-type LOCAL --> smgmt-postgres
PostgreSQL thấy nguồn = 10.250.81.1 (gateway br-smgmt node 01)
Nếu VIP đang ở controller-02: HAProxy node 02 gọi sang 172.29.10.81 --> PostgreSQL thấy nguồn = 172.29.10.82
```
 
Hệ quả: PostgreSQL và OpenBao không còn thấy IP edge, chỉ thấy "HAProxy controller". `pg_hba` và AppRole CIDR khai theo nguồn đó (mục PostgreSQL, OpenBao).
 
---
 
## Installation
 
### Cấu hình router `smgmt-frr`
 
Môi trường thật dùng firewall của cụm làm router. Ở lab, `smgmt-frr` đóng vai router: host route `/32` cho từng VM qua NIC `ens36`.
 
- Ghi file `/etc/netplan/50-smgmt-frr.yaml`:
 
```yaml
network:
  version: 2
  ethernets:
    ens33:
      addresses: [172.29.70.79/24]
      routes:
        - to: default
          via: 172.29.70.254
    ens35:
      addresses: [172.29.25.79/24]
    ens36:
      addresses: [172.29.10.250/32]
      routes:
        # Host routes on-link, no next-hop. Only declare IPs in use
        - { to: 172.29.10.81/32, scope: link }
        - { to: 172.29.10.82/32, scope: link }
        - { to: 172.29.10.84/32, scope: link }
        - { to: 172.29.10.85/32, scope: link }
        # VIPs: on-link too, router ARPs for them and follows keepalived gratuitous ARP
        - { to: 172.29.10.83/32, scope: link }
        - { to: 172.29.10.86/32, scope: link }
        # Drop unallocated IPs instead of leaking them via the default route
        - { to: 172.29.10.0/24, type: blackhole }
```
 
```bash
sudo chmod 600 /etc/netplan/50-smgmt-frr.yaml
sudo netplan try
```
 
- Ghi file `/etc/sysctl.d/90-smgmt-frr.conf`:
 
```ini
net.ipv4.ip_forward = 1
# Router không gửi redirect: nếu gửi, VM học đường đi thẳng tới nhau và bỏ qua router
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
```
 
```bash
sudo sysctl --system
```
 
> [!NOTE]
> Runbook không cấu hình NAT trên router. Upstream `172.29.70.254` phải có route `172.29.10.0/24 via 172.29.70.79`, hoặc firewall của cụm NAT dải này, để VM đi được Harbor/S3/apt. Dải Docker `10.250.x.x` không bao giờ ra tới router (đã masquerade trên từng host).
 
- Kiểm tra:
 
```bash
ip route | grep -E '172\.29\.10\.'
sysctl net.ipv4.ip_forward
```
 
Kết quả mong đợi: 6 route `172.29.10.8x dev ens36 scope link` (4 VM + 2 VIP), `blackhole 172.29.10.0/24`, `ip_forward = 1`. Môi trường thật: firewall của cụm cũng phải có host route cho 2 VIP `172.29.10.83`, `172.29.10.86`.
 
### Setup OS cho 4 VM
 
Áp dụng cho `smgmt-controller-01`, `smgmt-controller-02`, `smgmt-edge-01`, `smgmt-edge-02`.
 
- Đặt hostname đúng tên node (script backup dùng hostname đặt tên file):
 
```bash
sudo hostnamectl set-hostname smgmt-controller-01   # controller-02 / edge-01 / edge-02 tuỳ node
```
 
- Thêm vào cuối file `/etc/hosts` trên **cả 4 VM** (chỉ phục vụ lệnh chạy trên host và Docker daemon pull image; container không đọc file này):
 
```text
172.29.10.81 smgmt-controller-01.lab.internal smgmt-controller-01
172.29.10.82 smgmt-controller-02.lab.internal smgmt-controller-02
172.29.10.84 smgmt-edge-01.lab.internal smgmt-edge-01
172.29.10.85 smgmt-edge-02.lab.internal smgmt-edge-02
172.29.70.107 rd-harbor-secops.servicemicro.net
```
 
- Thiết lập NTP và DNS:
 
```bash
echo "NTP=172.29.25.1 172.29.25.2" | sudo tee -a /etc/systemd/timesyncd.conf
echo "DNS=172.29.25.95" | sudo tee -a /etc/systemd/resolved.conf
sudo systemctl restart systemd-timesyncd systemd-resolved
timedatectl show -p NTPSynchronized
```
 
Kết quả mong đợi: `NTPSynchronized=yes`.
 
#### Network /32 cho các VM
 
- Ghi file `/etc/netplan/50-smgmt.yaml` (đặt biến `IP` đúng node trước khi chạy):
 
```bash
IP=172.29.10.81   # 82 / 84 / 85 tuỳ node
sudo tee /etc/netplan/50-smgmt.yaml >/dev/null <<EOF
network:
  version: 2
  ethernets:
    ens33:
      addresses: [${IP}/32]
      routes:
        - to: default
          via: 172.29.10.250
          on-link: true
          # Always use the host IP as source, never the keepalived VIP
          from: ${IP}
EOF
sudo chmod 600 /etc/netplan/50-smgmt.yaml
sudo netplan try
```
 
- `on-link: true`: với `/32` kernel không có connected subnet, phải khai báo tường minh gateway nằm trực tiếp trên `ens33`.
- `from: ${IP}`: node đang giữ VIP có 2 địa chỉ `/32` trên `ens33`; ghim IP nguồn để kết nối đi ra (replication, backup, Warpgate → target) luôn mang IP host, không mang VIP.
 
- Ghi file `/etc/sysctl.d/90-smgmt.conf`:
 
```ini
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
# PostgreSQL bị swap thì latency nhảy vọt
vm.swappiness = 1
```
 
```bash
sudo sysctl --system
```
 
- Kiểm tra:
 
```bash
ip route
ping -c2 172.29.10.250
```
 
Kết quả mong đợi: `default via 172.29.10.250 dev ens33 onlink`, ping gateway OK.
 
#### Mount data disk vào `/opt/docker-compose`
 
- Xác định disk trống rồi format (ví dụ `/dev/sdb`):
 
```bash
lsblk
sudo mkfs.xfs -L smgmtdata /dev/sdb
sudo install -d -m 0755 /opt/docker-compose
echo 'LABEL=smgmtdata /opt/docker-compose xfs defaults,noatime 0 0' | sudo tee -a /etc/fstab
sudo mount -a && df -h /opt/docker-compose
```
 
> [!WARNING]
> `mkfs.xfs` xoá sạch disk. Chạy `lsblk` xác nhận đúng disk trống trước khi format.
 
### Cài Docker với cấu hình bridge
 
- Cài Docker trên **cả 4 VM**:
 
```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2 socat jq postgresql-client
docker --version && docker compose version
```
 
- Ghi file `/etc/docker/daemon.json` trên **cả 4 VM**:
 
```json
{
  "bip": "10.250.0.1/24",
  "default-address-pools": [{ "base": "10.251.0.0/16", "size": 24 }],
  "userland-proxy": false,
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "3" },
  "live-restore": true
}
```
 
- `bip` + `default-address-pools`: Docker không bao giờ cấp dải `172.x` trùng hạ tầng (xem mục IP planning).
- `userland-proxy: false`: mọi port publish đi bằng DNAT của kernel thay vì process `docker-proxy`, IP nguồn được giữ nguyên trong mọi trường hợp (kể cả kết nối hairpin từ container ra IP host rồi quay vào container cùng node). Bật `docker-proxy` thì kết nối kiểu này bị đổi nguồn thành IP gateway bridge.
- `live-restore`: restart/upgrade `dockerd` không kill container.
 
- Khởi động lại Docker và kiểm tra:
 
```bash
sudo systemctl enable docker
sudo systemctl restart docker
ip -4 addr show docker0
sysctl net.ipv4.ip_forward
```
 
Kết quả mong đợi: `docker0` có `10.250.0.1/24`; `ip_forward = 1` (Docker tự bật để route traffic bridge, đồng thời đặt policy chain `FORWARD` về `DROP`).
 
> [!NOTE]
> Với bridge, port publish đi qua chain `DOCKER` / `FORWARD` của iptables, **không qua chain `INPUT`**. Khi làm hardening sau này, rule lọc port dịch vụ phải viết vào chain `DOCKER-USER`, rule trong `INPUT` không có tác dụng với port publish.
 
- Đăng nhập Harbor:
 
```bash
 sudo docker login rd-harbor-secops.servicemicro.net -u 'trainee' -p '<HARBOR_PASSWORD>'
sudo chmod 0600 /root/.docker/config.json
```
 
> [!TODO]
> Cần xác nhận: cert HTTPS của Harbor do CA nào ký. Nếu không phải CA public, copy Root CA của Harbor vào `/etc/docker/certs.d/rd-harbor-secops.servicemicro.net/ca.crt` trước khi `docker login`.
 
- Tạo thư mục project trên **cả 4 VM**:
 
```bash
sudo install -d -m 0750 /opt/docker-compose/smgmt
sudo install -d -m 0750 /opt/docker-compose/smgmt/pki /opt/docker-compose/smgmt/data
```
 
### Khai báo `.env`
 
#### Controller
 
- Ghi file `/opt/docker-compose/smgmt/.env` trên `smgmt-controller-01`:
 
```ini
# ---------- Node ----------
NODE_NAME=smgmt-controller-01
NODE_IP=172.29.10.81
 
# ---------- Docker network (unique per node) ----------
DOCKER_SUBNET=10.250.81.0/24
DOCKER_GATEWAY=10.250.81.1
 
# ---------- Images ----------
PG_IMG=rd-harbor-secops.servicemicro.net/docker.io/library/postgres:18
BAO_IMG=rd-harbor-secops.servicemicro.net/docker.io/openbao/openbao:2.7.2
HAPROXY_IMG=rd-harbor-secops.servicemicro.net/docker.io/library/haproxy:2.8
AWSCLI_IMG=rd-harbor-secops.servicemicro.net/docker.io/amazon/aws-cli:<AWSCLI_TAG>
 
# ---------- UID trong container (điền ở bước sau) ----------
PG_UID=
PG_GID=
BAO_UID=
BAO_GID=
HAP_UID=
 
# ---------- PostgreSQL ----------
# Fixed primary: OpenBao storage and replication connect here directly (not through the VIP)
PG_PRIMARY_IP=172.29.10.81
POSTGRES_PASSWORD=<PG_SUPERUSER_PASSWORD>
PG_REPLICATION_PASSWORD=<PG_REPLICATION_PASSWORD>
SMGMT_DB_PASSWORD=<SMGMT_DB_PASSWORD>
SMGMT_BAO_DB_PASSWORD=<SMGMT_BAO_DB_PASSWORD>
 
# ---------- Backup ----------
BACKUP_GPG_RECIPIENT=<BACKUP_GPG_KEY_ID>
BACKUP_S3_ENDPOINT=http://172.29.70.78:3900
BACKUP_S3_BUCKET=smgmt-pg-backup
BACKUP_S3_ACCESS_KEY=<SMGMT_BACKUP_KEY_ID>
BACKUP_S3_SECRET_KEY=<SMGMT_BACKUP_KEY_SECRET>
BACKUP_LOCAL_RETENTION_DAYS=7
```
 
- Ghi file `/opt/docker-compose/smgmt/.env` trên `smgmt-controller-02`: copy nguyên file của node 01, đổi các dòng sau:
 
```ini
NODE_NAME=smgmt-controller-02
NODE_IP=172.29.10.82
DOCKER_SUBNET=10.250.82.0/24
DOCKER_GATEWAY=10.250.82.1
```
 
> [!TODO]
> Cần xác nhận: path image OpenBao trên Harbor proxy. Image official có trên cả `docker.io/openbao/openbao` và `quay.io/openbao/openbao`; dùng project proxy nào thì sửa `BAO_IMG` theo project đó.
 
#### Edge
 
- Sinh encryption key Warpgate **1 lần**, dùng chung cho 2 edge:
 
```bash
openssl rand -base64 32
```
 
- Ghi file `/opt/docker-compose/smgmt/.env` trên `smgmt-edge-01`:
 
```ini
# ---------- Node ----------
NODE_NAME=smgmt-edge-01
NODE_IP=172.29.10.84
 
# ---------- Docker network (unique per node) ----------
DOCKER_SUBNET=10.250.84.0/24
DOCKER_GATEWAY=10.250.84.1
 
# ---------- Images ----------
WG_IMG=rd-harbor-secops.servicemicro.net/infra/smgmt:20261201
HAPROXY_IMG=rd-harbor-secops.servicemicro.net/docker.io/library/haproxy:2.8
 
# ---------- UID trong container (điền ở bước sau) ----------
WG_UID=
WG_GID=
HAP_UID=
 
# ---------- Warpgate ----------
# Same key on both edges, 32 bytes base64
SMGMT_ENCRYPTION_KEY=<SMGMT_ENCRYPTION_KEY>
# Controller VIP: PostgreSQL :5432 and OpenBao :8200
CTRL_VIP=172.29.10.83
SMGMT_DB_PASSWORD=<SMGMT_DB_PASSWORD>
```
 
- Ghi file `/opt/docker-compose/smgmt/.env` trên `smgmt-edge-02`: copy nguyên file của edge-01, đổi các dòng sau:
 
```ini
NODE_NAME=smgmt-edge-02
NODE_IP=172.29.10.85
DOCKER_SUBNET=10.250.85.0/24
DOCKER_GATEWAY=10.250.85.1
```
 
- Khoá quyền trên **cả 4 VM**:
 
```bash
sudo chmod 0600 /opt/docker-compose/smgmt/.env
```
 
> [!CAUTION]
> Warpgate **không lưu** `SMGMT_ENCRYPTION_KEY`. Mất key = mọi credential đã lưu trong DB Warpgate (AppRole secret ID, S3 key, password target nhập tay, private SSH key của Warpgate nếu được mã hoá) không đọc được, kể cả khi restore được DB. Lưu key vào kho secret offline ngay khi sinh.
 
#### Pull image và xác định UID
 
- Trên **2 controller**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker pull "$PG_IMG"
sudo docker pull "$BAO_IMG"
sudo docker pull "$AWSCLI_IMG"
echo "PG_UID=$(sudo docker run --rm --entrypoint id "$PG_IMG" -u postgres)"
echo "PG_GID=$(sudo docker run --rm --entrypoint id "$PG_IMG" -g postgres)"
echo "BAO_UID=$(sudo docker run --rm --entrypoint id "$BAO_IMG" -u openbao)"
echo "BAO_GID=$(sudo docker run --rm --entrypoint id "$BAO_IMG" -g openbao)"
```
 
- Trên **2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker pull "$WG_IMG"
sudo docker pull "$HAPROXY_IMG"
sudo docker image inspect "$WG_IMG" --format 'user={{.Config.User}} entrypoint={{.Config.Entrypoint}} cmd={{.Config.Cmd}}'
sudo docker run --rm --entrypoint id "$WG_IMG"
sudo docker run --rm "$WG_IMG" --help | grep -E 'config|SMGMT_CONFIG'
echo "HAP_UID=$(sudo docker run --rm --entrypoint id "$HAPROXY_IMG" -u)"
```
 
Kết quả mong đợi với `infra/smgmt:20261201` (đã kiểm chứng):
 
```text
user=smgmt entrypoint=[smgmt] cmd=[run]
uid=1000(smgmt) gid=1000(smgmt) groups=1000(smgmt)
  -c, --config <CONFIG>          [env: SMGMT_CONFIG=/data/smgmt.yaml] [default: /etc/smgmt.yaml]
```
 
- Điền `WG_UID=1000`, `WG_GID=1000` và `HAP_UID` vào `.env` của edge.
 
Image whitelabel khác upstream `warp-tech/warpgate` ở các điểm runbook phụ thuộc:
 
| Điểm | Upstream | `infra/smgmt` | Runbook dùng |
| --- | --- | --- | --- |
| Binary / entrypoint | `warpgate` | `smgmt` | Không gọi tên binary trong compose (dùng `cmd=[run]` mặc định); `docker exec` dùng `smgmt` |
| Config mặc định | `/data/warpgate.yaml` | `/data/smgmt.yaml` (env `SMGMT_CONFIG` có sẵn trong image) | `/data/smgmt.yaml`, không truyền `--config` |
| Prefix biến môi trường | `WARPGATE_*` | `SMGMT_*` | `SMGMT_ENCRYPTION_KEY`, `SMGMT_ENCRYPTION_KEY_OLD`, `SMGMT_ADMIN_PASSWORD` |
| Lệnh phụ trợ | | `client-keys`, `healthcheck`, `recover-access`, `check` | Lấy SSH public key, healthcheck compose |
 
Danh sách biến `SMGMT_*` lấy bằng `grep -aoE '\b(SMGMT|WARPGATE)_[A-Z0-9_]{3,}\b' /usr/local/bin/smgmt | sort -u` trong image: có `SMGMT_ENCRYPTION_KEY`, `SMGMT_ENCRYPTION_KEY_OLD`, `SMGMT_ADMIN_PASSWORD`; **không có** biến peer address và không còn biến `WARPGATE_*` nào. Truyền `WARPGATE_*` vào image này sẽ bị bỏ qua mà không báo lỗi.
 
- Kiểm tra:
 
```bash
sudo grep -E '_UID=|_GID=' /opt/docker-compose/smgmt/.env
sudo docker images --digests | grep rd-harbor-secops
```
 
Kết quả mong đợi: mọi dòng UID/GID có giá trị số. Ghi lại digest image để rollback.
 
### Tạo Internal CA và toàn bộ cert
 
1 CA tự ký `SMGMT Lab CA` ký mọi cert trong hệ thống: PostgreSQL + OpenBao (chung 1 cert mỗi controller), Web UI Warpgate + HAProxy VIP edge. Mọi client chỉ cần tin 1 file `ca.crt`. Làm trên `smgmt-controller-01`, thư mục `~/smgmt-ca`.
 
- Tạo CA:
 
```bash
mkdir -p ~/smgmt-ca && cd ~/smgmt-ca && umask 077
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out ca.key
openssl req -x509 -new -key ca.key -sha384 -days 3650 \
  -subj "/O=SMGMT/CN=SMGMT Lab CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:0" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -out ca.crt
```
 
- Ghi script ký cert `~/smgmt-ca/issue.sh` để mọi cert cấp cùng 1 cách:
 
```bash
#!/bin/bash
# Issue a server/client cert signed by SMGMT Lab CA. Usage: issue.sh <name> <SAN list>
set -euo pipefail
N="${1:?usage: issue.sh <name> <subjectAltName>}"; SAN="${2:?missing SAN}"
cd "$(dirname "$0")" && umask 077
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$N.key"
openssl req -new -key "$N.key" -subj "/O=SMGMT/CN=$N" -out "$N.csr"
cat > "$N.ext" <<EOF
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
subjectAltName=$SAN
EOF
openssl x509 -req -in "$N.csr" -CA ca.crt -CAkey ca.key -CAcreateserial -days 825 -sha256 -extfile "$N.ext" -out "$N.crt"
openssl x509 -in "$N.crt" -noout -subject -ext subjectAltName
```
 
```bash
chmod 0700 ~/smgmt-ca/issue.sh
```
 
- Cấp cert cho 2 controller. SAN có IP host (node kia, HAProxy gọi bằng IP), có **VIP controller `172.29.10.83`** (Warpgate gọi PostgreSQL/OpenBao qua VIP, HAProxy chỉ passthrough TCP nên cert của node đứng sau phải khớp VIP), có `127.0.0.1` cho CLI trong container:
 
```bash
cd ~/smgmt-ca
./issue.sh smgmt-controller-01 "DNS:smgmt-controller-01.lab.internal,IP:172.29.10.81,IP:172.29.10.83,IP:127.0.0.1"
./issue.sh smgmt-controller-02 "DNS:smgmt-controller-02.lab.internal,IP:172.29.10.82,IP:172.29.10.83,IP:127.0.0.1"
```
 
- Cấp cert Web UI Warpgate (dùng chung cho Warpgate 2 edge và HAProxy VIP edge). Wildcard để dùng được HTTP target domain binding, IP `172.29.10.86` cho user gõ thẳng IP VIP:
 
```bash
cd ~/smgmt-ca
./issue.sh smgmt-pam "DNS:smgmt-pam.lab.internal,DNS:*.smgmt-pam.lab.internal,IP:172.29.10.84,IP:172.29.10.85,IP:172.29.10.86"
```
 
- Phân phối:
 
```bash
cd ~/smgmt-ca
scp ca.crt smgmt-controller-02.crt smgmt-controller-02.key root@172.29.10.82:/tmp/
scp ca.crt smgmt-pam.crt smgmt-pam.key root@172.29.10.84:/tmp/
scp ca.crt smgmt-pam.crt smgmt-pam.key root@172.29.10.85:/tmp/
```
 
- Cài cert trên `smgmt-controller-01` (mỗi service 1 bản copy đúng UID):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
N=smgmt-controller-01; SRC=~/smgmt-ca
sudo install -d -m 0755 postgres postgres/tls openbao openbao/tls
sudo install -m 0644 $SRC/ca.crt pki/ca.crt
sudo install -o $PG_UID -g $PG_GID -m 0644 $SRC/ca.crt postgres/tls/ca.crt
sudo install -o $PG_UID -g $PG_GID -m 0644 $SRC/$N.crt postgres/tls/node.crt
sudo install -o $PG_UID -g $PG_GID -m 0600 $SRC/$N.key postgres/tls/node.key
sudo install -o $BAO_UID -g $BAO_GID -m 0644 $SRC/ca.crt openbao/tls/ca.crt
sudo install -o $BAO_UID -g $BAO_GID -m 0644 $SRC/$N.crt openbao/tls/node.crt
sudo install -o $BAO_UID -g $BAO_GID -m 0600 $SRC/$N.key openbao/tls/node.key
```
 
- Cài cert trên `smgmt-controller-02`:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
N=smgmt-controller-02; SRC=/tmp
sudo install -d -m 0755 postgres postgres/tls openbao openbao/tls
sudo install -m 0644 $SRC/ca.crt pki/ca.crt
sudo install -o $PG_UID -g $PG_GID -m 0644 $SRC/ca.crt postgres/tls/ca.crt
sudo install -o $PG_UID -g $PG_GID -m 0644 $SRC/$N.crt postgres/tls/node.crt
sudo install -o $PG_UID -g $PG_GID -m 0600 $SRC/$N.key postgres/tls/node.key
sudo install -o $BAO_UID -g $BAO_GID -m 0644 $SRC/ca.crt openbao/tls/ca.crt
sudo install -o $BAO_UID -g $BAO_GID -m 0644 $SRC/$N.crt openbao/tls/node.crt
sudo install -o $BAO_UID -g $BAO_GID -m 0600 $SRC/$N.key openbao/tls/node.key
sudo shred -u /tmp/$N.key
```
 
- Cài cert trên **2 edge**. `ca-bundle.crt` = trust store hệ thống + `SMGMT Lab CA`, mount cho Warpgate verify OpenBao:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo install -d -m 0755 smgmt
sudo install -d -o $WG_UID -g $WG_GID -m 0750 smgmt/tls
sudo install -m 0644 /tmp/ca.crt pki/ca.crt
sudo sh -c 'cat /etc/ssl/certs/ca-certificates.crt pki/ca.crt > pki/ca-bundle.crt'
sudo install -o $WG_UID -g $WG_GID -m 0644 /tmp/smgmt-pam.crt smgmt/tls/tls.crt
sudo install -o $WG_UID -g $WG_GID -m 0600 /tmp/smgmt-pam.key smgmt/tls/tls.key
sudo shred -u /tmp/smgmt-pam.key
```
 
- Cài CA vào trust store host của **cả 4 VM** (để `curl`, `psql` trên host verify được):
 
```bash
sudo install -m 0644 /opt/docker-compose/smgmt/pki/ca.crt /usr/local/share/ca-certificates/smgmt-lab-ca.crt
sudo update-ca-certificates
```
 
- Kiểm tra trên từng node:
 
```bash
cd /opt/docker-compose/smgmt
for C in postgres/tls/node.crt openbao/tls/node.crt smgmt/tls/tls.crt; do
  [ -f "$C" ] && openssl verify -CAfile pki/ca.crt "$C"
done
```
 
Kết quả mong đợi: mọi cert có trên node đó đều `OK`.
 
> [!WARNING]
> `~/smgmt-ca/ca.key` ký được cert cho mọi thành phần. Sau khi cấp xong, copy `~/smgmt-ca` ra kho offline (cần lại khi gia hạn cert sau 825 ngày), rồi `shred -u ~/smgmt-ca/*.key` trên `smgmt-controller-01`.
 
### Dựng PostgreSQL 18 primary/standby
 
#### Chuẩn bị config dùng chung cho 2 controller
 
- Tạo data dir trên **cả 2 controller**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo install -d -o $PG_UID -g $PG_GID -m 0700 data/pgsql
sudo install -d -m 0700 data/restore
```
 
- Ghi file `/opt/docker-compose/smgmt/postgres/postgresql.conf` trên **cả 2 controller**:
 
```ini
# Bridge: lắng nghe trên mọi interface của container; host chỉ publish ra NODE_IP
listen_addresses = '*'
port = 5432
max_connections = 200
password_encryption = scram-sha-256
 
shared_buffers = 2GB
effective_cache_size = 6GB
 
ssl = on
ssl_cert_file = '/etc/postgresql/tls/node.crt'
ssl_key_file = '/etc/postgresql/tls/node.key'
ssl_ca_file = '/etc/postgresql/tls/ca.crt'
ssl_min_protocol_version = 'TLSv1.2'
 
# Replication
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
wal_keep_size = 1GB
# Slot giữ WAL khi standby chết; giới hạn để disk primary không đầy
max_slot_wal_keep_size = 20GB
hot_standby = on
# Standby báo primary biết query đang chạy, primary không vacuum mất row pg_dump trên standby đang đọc
hot_standby_feedback = on
# pg_dump trên standby xung đột với WAL replay thì cho replay chờ tối đa 15 phút thay vì cancel pg_dump (mặc định 30s)
max_standby_streaming_delay = 900s
 
# Logging: log_connections ghi IP nguồn, dùng để kiểm tra pg_hba sau khi chuyển sang bridge
log_connections = on
log_disconnections = on
log_line_prefix = '%m [%p] %q%u@%d %h '
```
 
- Ghi file `/opt/docker-compose/smgmt/postgres/pg_hba.conf` trên **cả 2 controller**:
 
```text
# TYPE  DATABASE     USER         ADDRESS            METHOD
local   all          all                             peer
# Standby smgmt-controller-02 (container masquerade ra IP host)
hostssl replication  replicator   172.29.10.82/32    scram-sha-256
# Warpgate đi qua HAProxy VIP controller. VIP ở node 01: HAProxy gọi IP host của chính node -> nguồn = gateway br-smgmt
hostssl smgmt        smgmt        10.250.81.1/32     scram-sha-256
# VIP ở node 02: HAProxy node 02 gọi sang 172.29.10.81 -> nguồn = IP host node 02
hostssl smgmt        smgmt        172.29.10.82/32    scram-sha-256
# OpenBao node 02: masquerade ra IP host
hostssl smgmt_bao    smgmt_bao    172.29.10.82/32    scram-sha-256
# OpenBao node 01: cùng node với primary, đi hairpin qua IP host nên nguồn là IP container
hostssl smgmt_bao    smgmt_bao    10.250.81.0/24     scram-sha-256
host    all          all          0.0.0.0/0          reject
```
 
Hiểu IP nguồn trong bridge:
 
- Container đi ra node khác: masquerade thành **IP host** (`172.29.10.8x`).
- Container đi tới IP host của **chính node mình** (OpenBao node 01 → `172.29.10.81:5432`): DNAT quay về bridge, không masquerade, nguồn là **IP container** (Docker tự cấp trong `10.250.81.0/24`). Vì IP container không cố định nên khai cả subnet; subnet này chỉ tồn tại bên trong node 01.
- Process trên **host** (HAProxy host network) đi tới port publish của chính node: Docker masquerade theo rule `src-type LOCAL`, nguồn là **gateway bridge** `10.250.81.1`.
- Warpgate không còn kết nối thẳng PostgreSQL nên `pg_hba` không phân biệt được edge-01 với edge-02; lớp chặn là "chỉ đi qua HAProxy controller" + SCRAM. Đúng với mức bảo mật cơ bản đã chọn.
- Sau khi Warpgate chạy, kiểm tra IP nguồn thật trong log (`log_connections = on`): `sudo docker logs smgmt-postgres 2>&1 | grep 'connection authorized: user=smgmt '`. Nếu IP khác 2 dòng trên thì sửa `pg_hba.conf` theo log rồi `docker exec -u postgres smgmt-postgres psql -c 'SELECT pg_reload_conf();'`.
 
- Ghi `.pgpass` trên **cả 2 controller** (home của user `postgres` trong image = `data/pgsql`; walreceiver và `pg_basebackup` tự đọc):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
echo "${PG_PRIMARY_IP}:5432:replication:replicator:${PG_REPLICATION_PASSWORD}" | sudo tee data/pgsql/.pgpass >/dev/null
sudo chown $PG_UID:$PG_GID data/pgsql/.pgpass && sudo chmod 0600 data/pgsql/.pgpass
```
 
#### Viết compose cho controller
 
- Ghi file `/opt/docker-compose/smgmt/docker-compose.yml` trên **cả 2 controller**:
 
```yaml
name: smgmt
 
networks:
  smgmt:
    name: smgmt
    driver: bridge
    driver_opts:
      # Fixed interface name, easy to find in "ip addr" / tcpdump
      com.docker.network.bridge.name: br-smgmt
    ipam:
      config:
        - subnet: ${DOCKER_SUBNET}
          gateway: ${DOCKER_GATEWAY}
 
x-common: &common
  restart: unless-stopped
  security_opt: ["no-new-privileges:true"]
 
services:
  postgres:
    <<: *common
    image: ${PG_IMG}
    container_name: smgmt-postgres
    hostname: ${NODE_NAME}-postgres
    # Docker mặc định chỉ chờ 10s rồi SIGKILL; PostgreSQL cần thời gian checkpoint và gửi hết WAL cho standby
    stop_grace_period: 120s
    shm_size: 1g
    networks:
      - smgmt
    ports:
      - "${NODE_IP}:5432:5432"
    environment:
      PGDATA: /var/lib/postgresql/18/docker
      # Chỉ dùng lúc initdb trên primary
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    command:
      - postgres
      - -c
      - config_file=/etc/postgresql/postgresql.conf
      - -c
      - hba_file=/etc/postgresql/pg_hba.conf
    volumes:
      - ./data/pgsql:/var/lib/postgresql
      - ./postgres/postgresql.conf:/etc/postgresql/postgresql.conf:ro
      - ./postgres/pg_hba.conf:/etc/postgresql/pg_hba.conf:ro
      - ./postgres/tls:/etc/postgresql/tls:ro
      - ./data/restore:/restore:ro
    healthcheck:
      test: ["CMD", "pg_isready", "-h", "127.0.0.1", "-p", "5432"]
      interval: 10s
      timeout: 5s
      retries: 5
 
  openbao:
    <<: *common
    image: ${BAO_IMG}
    container_name: smgmt-openbao
    hostname: ${NODE_NAME}-openbao
    user: "${BAO_UID}:${BAO_GID}"
    networks:
      - smgmt
    ports:
      - "${NODE_IP}:8200:8200"
      - "${NODE_IP}:8201:8201"
    entrypoint: ["bao", "server", "-config=/openbao/config/openbao.hcl"]
    environment:
      # Storage luôn trỏ IP host của primary, dù OpenBao nằm node nào
      BAO_PG_CONNECTION_URL: "postgres://smgmt_bao:${SMGMT_BAO_DB_PASSWORD}@${PG_PRIMARY_IP}:5432/smgmt_bao?sslmode=verify-full&sslrootcert=/openbao/tls/ca.crt"
      # api_addr / cluster_addr phải là địa chỉ node kia gọi được: IP host, không phải IP container
      BAO_API_ADDR: https://${NODE_IP}:8200
      BAO_CLUSTER_ADDR: https://${NODE_IP}:8201
      # Chỉ dùng cho CLI "docker exec smgmt-openbao bao ..."
      BAO_ADDR: https://127.0.0.1:8200
      BAO_CACERT: /openbao/tls/ca.crt
    volumes:
      - ./openbao/openbao.hcl:/openbao/config/openbao.hcl:ro
      - ./openbao/tls:/openbao/tls:ro
      - ./openbao/secrets:/openbao/secrets:ro
      - ./data/openbao-log:/openbao/logs
```
 
- `ipam.config` lấy subnet/gateway từ `.env`: 2 node dùng chung 1 file compose nhưng mỗi node có dải riêng. Không khai `ipv4_address`: Docker tự cấp IP container trong subnet; `pg_hba` khai cả subnet nên recreate container đổi IP cũng không ảnh hưởng.
- Service `haproxy` (host network, bind VIP) được thêm vào file này ở mục **Dựng VIP controller**.
- `ports` gắn `NODE_IP`: không publish ra `0.0.0.0`.
 
> [!NOTE]
> Luôn gọi `docker compose up -d <tên service>` thay vì `up -d` trống: `openbao` chưa có config cho tới bước OpenBao, và trên standby `postgres` chỉ được start sau khi `pg_basebackup`.
 
- Validate trên **cả 2 controller**:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose config --quiet && echo OK
```
 
#### Khởi tạo primary trên `smgmt-controller-01`
 
- Start PostgreSQL (data rỗng nên entrypoint image chạy `initdb`):
 
```bash
cd /opt/docker-compose/smgmt
sudo docker compose up -d postgres
sudo docker logs -f smgmt-postgres
```
 
Kết quả mong đợi: `database system is ready to accept connections`.
 
- Kiểm tra network và IP container:
 
```bash
sudo docker network inspect smgmt --format '{{range .IPAM.Config}}{{.Subnet}} gw {{.Gateway}}{{end}}'
sudo docker inspect smgmt-postgres --format '{{.NetworkSettings.Networks.smgmt.IPAddress}}'
ip -4 addr show br-smgmt
```
 
Kết quả mong đợi: `10.250.81.0/24 gw 10.250.81.1`, IP container nằm trong `10.250.81.0/24` (giá trị cụ thể do Docker cấp), interface `br-smgmt` có `10.250.81.1/24`.
 
- Tạo role, slot và database (password đọc từ `.env` qua biến `psql`):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker exec -i -u postgres smgmt-postgres psql -v ON_ERROR_STOP=1 \
  -v repl_pw="$PG_REPLICATION_PASSWORD" -v smgmt_pw="$SMGMT_DB_PASSWORD" -v bao_pw="$SMGMT_BAO_DB_PASSWORD" <<'SQL'
CREATE ROLE replicator WITH LOGIN REPLICATION PASSWORD :'repl_pw';
-- Slot cho standby: primary giữ WAL tới khi standby nhận xong
SELECT pg_create_physical_replication_slot('smgmt_controller_02');
 
CREATE ROLE smgmt LOGIN PASSWORD :'smgmt_pw';
CREATE DATABASE smgmt OWNER smgmt ENCODING 'UTF8';
REVOKE ALL ON DATABASE smgmt FROM PUBLIC;
GRANT CONNECT ON DATABASE smgmt TO smgmt;
 
CREATE ROLE smgmt_bao LOGIN PASSWORD :'bao_pw';
CREATE DATABASE smgmt_bao OWNER smgmt_bao ENCODING 'UTF8';
REVOKE ALL ON DATABASE smgmt_bao FROM PUBLIC;
GRANT CONNECT ON DATABASE smgmt_bao TO smgmt_bao;
SQL
```
 
`OWNER` = role ứng dụng nên có sẵn quyền trên schema `public` (PG15+), không cần `GRANT ALL ON SCHEMA public`. `REVOKE ALL ... FROM PUBLIC`: `smgmt` không vào được `smgmt_bao` và ngược lại.
 
- Kiểm tra:
 
```bash
sudo docker exec -u postgres smgmt-postgres psql -c '\l smgmt*' -c 'SELECT slot_name, active FROM pg_replication_slots;'
```
 
Kết quả mong đợi: 2 database `smgmt`, `smgmt_bao`; slot `smgmt_controller_02` `active = f`.
 
#### Dựng standby trên `smgmt-controller-02`
 
- Clone dữ liệu từ primary. Container tạm chạy trên `docker0`, đi ra ngoài được masquerade thành `172.29.10.82` nên khớp dòng `replication` trong `pg_hba`:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker run --rm -u $PG_UID:$PG_GID \
  -v "$PWD/data/pgsql:/var/lib/postgresql" \
  -v "$PWD/postgres/tls:/etc/postgresql/tls:ro" \
  "$PG_IMG" \
  pg_basebackup -d "host=${PG_PRIMARY_IP} port=5432 user=replicator sslmode=verify-full sslrootcert=/etc/postgresql/tls/ca.crt" \
    -D /var/lib/postgresql/18/docker -X stream -S smgmt_controller_02 -c fast -P
```
 
- Đặt node làm standby: thêm `primary_conninfo` (không chứa password, password lấy từ `.pgpass`) và file `standby.signal`:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
PGD=data/pgsql/18/docker
sudo tee -a $PGD/postgresql.auto.conf >/dev/null <<EOF
primary_conninfo = 'host=${PG_PRIMARY_IP} port=5432 user=replicator application_name=${NODE_NAME} sslmode=verify-full sslrootcert=/etc/postgresql/tls/ca.crt'
primary_slot_name = 'smgmt_controller_02'
EOF
sudo touch $PGD/standby.signal
sudo chown $PG_UID:$PG_GID $PGD/postgresql.auto.conf $PGD/standby.signal
sudo chmod 0600 $PGD/postgresql.auto.conf $PGD/standby.signal
```
 
- Start PostgreSQL:
 
```bash
cd /opt/docker-compose/smgmt
sudo docker compose up -d postgres
sudo docker logs -f smgmt-postgres
```
 
Kết quả mong đợi: `entering standby mode` và `started streaming WAL from primary`.
 
- Kiểm tra trên **primary** `smgmt-controller-01`:
 
```bash
sudo docker exec -u postgres smgmt-postgres psql -x -c \
  "SELECT application_name, client_addr, state, pg_size_pretty(pg_wal_lsn_diff(sent_lsn, replay_lsn)) AS lag FROM pg_stat_replication;"
```
 
Kết quả mong đợi: `application_name = smgmt-controller-02`, `client_addr = 172.29.10.82` (IP host, không phải `10.250.82.x`: chứng minh masquerade đúng), `state = streaming`.
 
### Dựng OpenBao 2 node với storage PostgreSQL và static seal
 
OpenBao dùng database `smgmt_bao` làm storage và HA lock, node giữ lock trong `openbao_ha_locks` là active. Cả 2 node ghi thẳng vào primary `172.29.10.81:5432`. Static seal tự unseal khi container restart, không phải nhập key.
 
- Sinh static seal key **1 lần** trên `smgmt-controller-01`:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo install -d -o $BAO_UID -g $BAO_GID -m 0750 openbao/secrets
sudo openssl rand -out openbao/secrets/unseal-static-1.key 32
sudo chown $BAO_UID:$BAO_GID openbao/secrets/unseal-static-1.key
sudo chmod 0400 openbao/secrets/unseal-static-1.key
sudo scp openbao/secrets/unseal-static-1.key root@172.29.10.82:/tmp/
```
 
- Cài cùng key trên `smgmt-controller-02` (2 node dùng chung storage nên phải chung key):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo install -d -o $BAO_UID -g $BAO_GID -m 0750 openbao/secrets
sudo install -o $BAO_UID -g $BAO_GID -m 0400 /tmp/unseal-static-1.key openbao/secrets/unseal-static-1.key
sudo shred -u /tmp/unseal-static-1.key
sudo sha256sum openbao/secrets/unseal-static-1.key
```
 
Kết quả mong đợi: hash giống `sha256sum` trên node 01.
 
> [!CAUTION]
> Static seal key là chìa khoá của toàn bộ OpenBao. Mất key = backup `smgmt_bao` vô dụng vĩnh viễn. Escrow key vào kho secret offline ngay. Script backup **không** đóng gói key này.
 
- Ghi file `/opt/docker-compose/smgmt/openbao/openbao.hcl` trên **cả 2 controller** (giống hệt nhau: phần khác nhau giữa 2 node nằm ở env trong compose):
 
```hcl
ui            = true
cluster_name  = "smgmt-bao"
# Storage là PostgreSQL, không có dữ liệu local nên không cần mlock
disable_mlock = true
 
storage "postgresql" {
  # connection_url từ env BAO_PG_CONNECTION_URL; api_addr/cluster_addr từ BAO_API_ADDR/BAO_CLUSTER_ADDR
  ha_enabled = "true"
  table      = "openbao_kv_store"
  ha_table   = "openbao_ha_locks"
}
 
seal "static" {
  current_key_id = "smgmt-static-1"
  current_key    = "file:///openbao/secrets/unseal-static-1.key"
}
 
listener "tcp" {
  # Bridge: bind mọi interface trong container (gồm 127.0.0.1 cho CLI); host chỉ publish ra NODE_IP
  address         = "0.0.0.0:8200"
  cluster_address = "0.0.0.0:8201"
  tls_cert_file   = "/openbao/tls/node.crt"
  tls_key_file    = "/openbao/tls/node.key"
  tls_min_version = "tls12"
}
```
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo chown $BAO_UID:$BAO_GID openbao/openbao.hcl && sudo chmod 0640 openbao/openbao.hcl
sudo install -d -o $BAO_UID -g $BAO_GID -m 0750 data/openbao-log
```
 
- Start trên `smgmt-controller-01` trước, `smgmt-controller-02` sau:
 
```bash
cd /opt/docker-compose/smgmt
sudo docker compose up -d openbao
sudo docker logs smgmt-openbao 2>&1 | tail -20
```
 
Kết quả mong đợi: không có `x509`, `password authentication failed` hay `no pg_hba.conf entry`. Nếu có `no pg_hba.conf entry for host "<IP>"`, IP trong log là nguồn thật PostgreSQL nhìn thấy: đối chiếu với `pg_hba.conf`.
 
- Init trên `smgmt-controller-01` (chỉ 1 lần, 1 node):
 
```bash
sudo docker exec -it smgmt-openbao bao operator init -recovery-shares=5 -recovery-threshold=3
```
 
Với auto-unseal, lệnh trả về **recovery key** và root token. Lưu 5 recovery key + root token vào kho secret, **không** dán vào tài liệu/chat.
 
- Kiểm tra trên **cả 2 controller**:
 
```bash
sudo docker exec smgmt-openbao bao status | grep -E 'Seal Type|Sealed|Storage Type|HA Mode|Active Node Address'
```
 
Kết quả mong đợi: `Seal Type static`, `Sealed false`, `Storage Type postgresql`; 1 node `active`, node kia `standby` với `Active Node Address` = `https://172.29.10.8x:8200` (IP host, không phải IP container).
 
- Bật audit log:
 
```bash
 sudo docker exec smgmt-openbao sh -c 'bao login -no-print <ROOT_TOKEN> && bao audit enable file file_path=/openbao/logs/audit.log'
```
 
> [!WARNING]
> OpenBao không ghi được audit log (disk đầy, sai quyền) thì **từ chối mọi request**. Theo dõi dung lượng `data/openbao-log`.
 
### Cấu hình OpenBao: KV và AppRole cho Warpgate
 
OpenBao chỉ lưu credential target (password RDP/DB, token K8s). SSH tới target dùng key của Warpgate, không qua OpenBao.
 
- Vào container trên node active (đã `bao login` ở bước trên):
 
```bash
sudo docker exec -it smgmt-openbao sh
```
 
- Bật KV v2 tại mount `smgmt`:
 
```bash
# Inside the smgmt-openbao container
bao secrets enable -path=smgmt -version=2 kv
```
 
Quy ước path:
 
```text
smgmt/rdp/<target-name>
smgmt/mysql/<target-name>
smgmt/postgres/<target-name>
smgmt/k8s/<target-name>
smgmt/ssh/<target-name>        # chỉ cho target SSH bắt buộc dùng password
```
 
- Tạo policy chỉ đọc cho Warpgate:
 
```bash
# Inside the smgmt-openbao container
bao policy write smgmt-policy - <<'EOF'
path "smgmt/data/*" {
  capabilities = ["read"]
}
path "smgmt/metadata/*" {
  capabilities = ["read", "list"]
}
EOF
```
 
- Bật AppRole, tạo role `smgmt`. Warpgate gọi OpenBao qua HAProxy VIP controller, nên OpenBao thấy nguồn là HAProxy chứ không phải edge: IP host controller (HAProxy gọi sang node kia) hoặc gateway bridge `10.250.8x.1` (HAProxy gọi OpenBao cùng node). Bind CIDR theo 4 nguồn đó, nghĩa là "chỉ chấp nhận khi đi qua HAProxy controller":
 
```bash
# Inside the smgmt-openbao container
bao auth enable approle
bao write auth/approle/role/smgmt \
  token_policies=smgmt-policy token_ttl=1h token_max_ttl=4h \
  secret_id_ttl=0 secret_id_num_uses=0 \
  token_bound_cidrs="172.29.10.81/32,172.29.10.82/32,10.250.81.1/32,10.250.82.1/32" \
  secret_id_bound_cidrs="172.29.10.81/32,172.29.10.82/32,10.250.81.1/32,10.250.82.1/32"
bao read -field=role_id auth/approle/role/smgmt/role-id
bao write -f -field=secret_id auth/approle/role/smgmt/secret-id
bao secrets list
bao read auth/approle/role/smgmt
exit
```
 
Kết quả mong đợi: có mount `smgmt/`; role `smgmt` có `token_bound_cidrs` đúng 4 địa chỉ trên, `token_policies = [smgmt-policy]`.
 
`secret_id_ttl=0`: Warpgate dùng secret ID để tự login lại khi token hết hạn, nên secret ID không được hết hạn; rotate thủ công theo quý. Ghi `role_id`, `secret_id` vào kho secret.
 
- Tạo token admin để ghi secret KV về sau (thay cho root token), rồi revoke root token:
 
```bash
sudo docker exec smgmt-openbao sh -c 'bao policy write smgmt-admin - <<EOF
path "smgmt/*" { capabilities = ["create", "read", "update", "delete", "list"] }
EOF
bao token create -policy=smgmt-admin -ttl=720h -display-name=smgmt-admin -field=token'
sudo docker exec smgmt-openbao bao token revoke -self
```
 
Lưu token in ra (`<ADMIN_TOKEN>`) vào kho secret. Đăng nhập AppRole của Warpgate được kiểm tra ở mục Warpgate UI.
 
### Dựng VIP controller bằng keepalived + HAProxy
 
VIP `172.29.10.83` là endpoint duy nhất Warpgate dùng để gọi PostgreSQL và OpenBao. HAProxy trên controller giữ VIP nhận kết nối rồi chuyển tiếp:
 
- `172.29.10.83:5432` → **chỉ** `smgmt-controller-01:5432` (primary cố định). Không trỏ sang node 02 vì đó là standby read-only, Warpgate ghi vào sẽ lỗi.
- `172.29.10.83:8200` → OpenBao 2 node, node nào sống (unsealed) thì nhận.
 
VIP chuyển node khi HAProxy chết hoặc cả node chết. Nhưng **PostgreSQL không HA**: node 01 chết thì VIP nằm ở node 02 vẫn không có DB để ghi. VIP ở đây cho Warpgate 1 địa chỉ cố định và giữ OpenBao sống khi 1 node OpenBao chết.
 
```text
Warpgate (edge) --> 172.29.10.83 (VIP, đang ở controller-01 hoặc 02)
                      |-- :5432 --> HAProxy --> 172.29.10.81:5432  (primary, cố định)
                      |-- :8200 --> HAProxy --> 172.29.10.81:8200 | 172.29.10.82:8200
```
 
#### Cài keepalived và cho phép bind VIP (cả 4 node)
 
keepalived chạy trên host (apt) vì nó phải gắn VIP vào `ens33` của host. Config vẫn nằm trong project, `/etc/keepalived/keepalived.conf` chỉ là symlink.
 
- Ghi file `/etc/sysctl.d/91-smgmt-vip.conf` trên **cả 4 node**:
 
```ini
# HAProxy bind được VIP ngay cả khi VIP đang nằm ở node kia (node BACKUP)
net.ipv4.ip_nonlocal_bind = 1
```
 
```bash
sudo sysctl --system
sudo apt-get install -y keepalived curl
sudo install -d -m 0750 /opt/docker-compose/smgmt/keepalived
```
 
> [!NOTE]
> VIP là địa chỉ `/32` thứ 2 trên `ens33`. Default route trong netplan đã có `from: <IP host>` (mục Network /32) để kernel luôn dùng IP host làm IP nguồn cho kết nối đi ra. Thiếu dòng đó, kết nối từ node đang giữ VIP có thể đi ra bằng IP VIP, làm sai `pg_hba`, `from=` trên target và audit log.
 
#### HAProxy trên 2 controller
 
HAProxy này chạy `network_mode: host` (ngoại lệ duy nhất trên controller) vì phải bind lên VIP của host. PostgreSQL và OpenBao vẫn ở network bridge.
 
- Tạo thư mục trên **cả 2 controller**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo install -d -m 0755 haproxy
sudo install -d -o $HAP_UID -m 0750 haproxy/run
```
 
- Ghi file `/opt/docker-compose/smgmt/haproxy/haproxy.cfg` trên **cả 2 controller** (giống hệt nhau):
 
```text
global
  log stdout format raw local0
  maxconn 4000
  stats socket /var/run/haproxy/admin.sock mode 660 level admin
  ssl-default-server-options ssl-min-ver TLSv1.2
 
defaults
  log global
  mode tcp
  option tcplog
  timeout connect 3s
  # Long timeout for Warpgate DB connection pool
  timeout client 30m
  timeout server 30m
  timeout check 3s
 
# Health endpoint for keepalived track script
frontend fe_health
  mode http
  bind 127.0.0.1:8404
  monitor-uri /healthz
 
frontend fe_pg
  bind 172.29.10.83:5432
  default_backend be_pg
 
backend be_pg
  default-server inter 3s fall 2 rise 2 on-marked-down shutdown-sessions
  # Fixed primary. Do NOT add smgmt-controller-02: it is a read-only standby
  server smgmt-controller-01 172.29.10.81:5432 check
 
frontend fe_bao
  bind 172.29.10.83:8200
  default_backend be_bao
 
backend be_bao
  option httpchk
  # standbyok=true: standby answers 200 and forwards to active; sealed/down node is removed
  http-check send meth GET uri /v1/sys/health?standbyok=true
  http-check expect status 200
  balance first
  default-server inter 3s fall 2 rise 2 check-ssl verify required ca-file /etc/smgmt-pki/ca.crt
  server smgmt-controller-01 172.29.10.81:8200 check
  server smgmt-controller-02 172.29.10.82:8200 check
```
 
HAProxy chỉ passthrough TCP; TLS end-to-end giữa Warpgate và PostgreSQL/OpenBao. Cert của 2 controller có SAN `IP:172.29.10.83` nên Warpgate verify được dù VIP đang ở node nào.
 
- Thêm service `haproxy` vào cuối khối `services:` trong `/opt/docker-compose/smgmt/docker-compose.yml` trên **cả 2 controller**:
 
```yaml
  haproxy:
    <<: *common
    image: ${HAPROXY_IMG}
    container_name: smgmt-haproxy
    # Host network: must bind the VIP on ens33
    network_mode: host
    volumes:
      - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
      - ./haproxy/run:/var/run/haproxy
      - ./pki:/etc/smgmt-pki:ro
```
 
- Validate và start trên **cả 2 controller**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker compose config --quiet && echo OK
sudo docker run --rm -v "$PWD/haproxy/haproxy.cfg:/c.cfg:ro" -v "$PWD/pki:/etc/smgmt-pki:ro" \
  "$HAPROXY_IMG" haproxy -c -f /c.cfg
sudo docker compose up -d haproxy
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8404/healthz
```
 
Kết quả mong đợi: `Configuration file is valid`, healthz trả `200`. HAProxy start được trên cả 2 node dù chưa có VIP nhờ `ip_nonlocal_bind`.
 
#### keepalived cho VIP controller
 
- Ghi file `/opt/docker-compose/smgmt/keepalived/keepalived.conf` trên `smgmt-controller-01`:
 
```text
global_defs {
  router_id smgmt-controller-01
  enable_script_security
  script_user root
}
 
vrrp_script chk_haproxy {
  # Real health check through HAProxy, not just "process exists"
  script "/usr/bin/curl -fsS -o /dev/null --max-time 2 http://127.0.0.1:8404/healthz"
  interval 2
  fall 2
  rise 2
}
 
vrrp_instance VI_SMGMT_CTRL {
  state BACKUP
  # Do not take the VIP back after a reboot: avoids a second disruption
  nopreempt
  interface ens33
  virtual_router_id 83
  priority 100
  advert_int 1
  # Unicast VRRP: no reliance on multicast in the port group
  unicast_src_ip 172.29.10.81
  unicast_peer {
    172.29.10.82
  }
  authentication {
    auth_type PASS
    auth_pass <VRRP_CTRL_PASS>
  }
  virtual_ipaddress {
    172.29.10.83/32 dev ens33
  }
  track_script {
    chk_haproxy
  }
}
```
 
- Ghi file `/opt/docker-compose/smgmt/keepalived/keepalived.conf` trên `smgmt-controller-02`:
 
```text
global_defs {
  router_id smgmt-controller-02
  enable_script_security
  script_user root
}
 
vrrp_script chk_haproxy {
  script "/usr/bin/curl -fsS -o /dev/null --max-time 2 http://127.0.0.1:8404/healthz"
  interval 2
  fall 2
  rise 2
}
 
vrrp_instance VI_SMGMT_CTRL {
  state BACKUP
  nopreempt
  interface ens33
  virtual_router_id 83
  priority 90
  advert_int 1
  unicast_src_ip 172.29.10.82
  unicast_peer {
    172.29.10.81
  }
  authentication {
    auth_type PASS
    auth_pass <VRRP_CTRL_PASS>
  }
  virtual_ipaddress {
    172.29.10.83/32 dev ens33
  }
  track_script {
    chk_haproxy
  }
}
```
 
- `state BACKUP` + `nopreempt` trên cả 2 node: lần đầu node priority cao hơn (01) lên MASTER; sau đó VIP ở đâu thì nằm yên ở đó tới khi node đó lỗi. `nopreempt` chỉ có tác dụng khi cả 2 node khai `state BACKUP`.
- `vrrp_script` không có `weight`: check lỗi thì instance vào `FAULT` và nhả VIP ngay.
- `virtual_router_id 83` (VIP controller) khác `86` (VIP edge) vì 4 node chung 1 L2.
- `auth_pass` tối đa 8 ký tự, gửi dạng plaintext: chỉ chống nhầm cấu hình, không phải lớp bảo mật.
 
- Liên kết config và start keepalived trên **cả 2 controller**:
 
```bash
sudo chmod 0600 /opt/docker-compose/smgmt/keepalived/keepalived.conf
sudo ln -sf /opt/docker-compose/smgmt/keepalived/keepalived.conf /etc/keepalived/keepalived.conf
sudo keepalived -t -f /etc/keepalived/keepalived.conf && echo CONFIG_OK
sudo systemctl enable keepalived
sudo systemctl restart keepalived
```
 
- Kiểm tra:
 
```bash
ip -4 addr show ens33 | grep -E '172\.29\.10\.8[1-3]'
sudo journalctl -u keepalived -n 20 --no-pager | grep -E 'MASTER|BACKUP|FAULT'
```
 
Kết quả mong đợi: `smgmt-controller-01` có cả `172.29.10.81/32` và `172.29.10.83/32`, log `Entering MASTER STATE`; `smgmt-controller-02` chỉ có `172.29.10.82/32`, log `Entering BACKUP STATE`.
 
- Kiểm tra VIP từ `smgmt-edge-01` (cài `postgresql-client` ở bước Docker):
 
```bash
curl -sS --cacert /usr/local/share/ca-certificates/smgmt-lab-ca.crt https://172.29.10.83:8200/v1/sys/health | jq '{sealed, standby}'
```
 
Kết quả mong đợi: `"sealed": false`. Kiểm tra DB qua VIP làm ở mục Warpgate (cần password `smgmt` trong `.env` edge).
 
> [!WARNING]
> **Split-brain VRRP**: nếu 2 controller không gửi được VRRP unicast cho nhau (mạng lỗi giữa 2 node) thì cả 2 cùng lên MASTER và cùng giữ VIP, ARP của VIP trên router nhảy qua lại. Với VIP controller, hậu quả nhẹ vì HAProxy 2 node trỏ cùng primary. Kiểm tra bằng `ip addr` trên 2 node: chỉ 1 node được có `172.29.10.83`.
 
### Cài Warpgate trên 2 edge
 
Warpgate gọi PostgreSQL và OpenBao qua VIP controller `172.29.10.83`, không còn HAProxy sidecar trong network bridge, không cần `extra_hosts`.
 
#### Chuẩn bị thư mục và compose
 
- Tạo thư mục trên **cả 2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo install -d -m 0755 haproxy haproxy/certs
sudo install -d -o $HAP_UID -m 0750 haproxy/run
sudo install -d -o $WG_UID -g $WG_GID -m 0750 data/smgmt data/smgmt/recordings-scratch
```
 
- Ghi file `/opt/docker-compose/smgmt/docker-compose.yml` trên **cả 2 edge**:
 
```yaml
name: smgmt
 
networks:
  smgmt:
    name: smgmt
    driver: bridge
    driver_opts:
      com.docker.network.bridge.name: br-smgmt
    ipam:
      config:
        - subnet: ${DOCKER_SUBNET}
          gateway: ${DOCKER_GATEWAY}
 
x-common: &common
  restart: unless-stopped
  security_opt: ["no-new-privileges:true"]
 
services:
  warpgate:
    <<: *common
    image: ${WG_IMG}
    container_name: smgmt-warpgate
    hostname: ${NODE_NAME}-warpgate
    user: "${WG_UID}:${WG_GID}"
    stop_grace_period: 30s
    networks:
      - smgmt
    ports:
      - "${NODE_IP}:8888:8888"
      - "${NODE_IP}:2222:2222"
      - "${NODE_IP}:33306:33306"
      - "${NODE_IP}:55432:55432"
      - "${NODE_IP}:8443:8443"
      - "${NODE_IP}:3389:3389"
    environment:
      # Whitelabel image reads SMGMT_* only; a WARPGATE_* name would be silently ignored
      SMGMT_ENCRYPTION_KEY: ${SMGMT_ENCRYPTION_KEY}
      SSL_CERT_FILE: /etc/smgmt-pki/ca-bundle.crt
    # No command/--config: image defaults cmd=[run] and SMGMT_CONFIG=/data/smgmt.yaml
    healthcheck:
      test: ["CMD", "smgmt", "healthcheck"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 30s
    volumes:
      - ./data/smgmt:/data
      - ./smgmt/tls:/etc/smgmt/tls:ro
      - ./pki:/etc/smgmt-pki:ro
 
  haproxy:
    <<: *common
    image: ${HAPROXY_IMG}
    container_name: smgmt-haproxy
    # Host network: must bind the edge VIP on ens33
    network_mode: host
    volumes:
      - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
      - ./haproxy/certs:/etc/haproxy/certs:ro
      - ./haproxy/run:/var/run/haproxy
      - ./pki:/etc/smgmt-pki:ro
```
 
- Container `warpgate` không khai `ipv4_address`: Docker tự cấp IP trong `DOCKER_SUBNET` của node. Không chỗ nào trong hệ thống phụ thuộc IP container của Warpgate (đi ra đều masquerade thành IP host).
- `healthcheck` dùng lệnh `smgmt healthcheck` có sẵn trong image: `docker compose ps` hiện `healthy` khi app sẵn sàng.
 
> [!WARNING]
> **Peer address của cluster trong bridge.** Image `infra/smgmt` không có biến môi trường để khai peer address. Nếu app tự phát hiện địa chỉ của mình thì sẽ lấy IP container (`10.250.84.x`); edge kia không route được tới IP này, nên request web bị proxy chéo sang node khác sẽ lỗi. Phải kiểm tra ở mục **Kiểm tra peer address của cluster** ngay sau khi start, trước khi đưa vào dùng.
 
> [!TODO]
> Cần xác nhận: Warpgate trong image `infra/smgmt` verify cert OpenBao bằng `SSL_CERT_FILE` hay trust store gắn sẵn. Nếu UI secret backend báo `unknown authority`, mount thêm `./pki/ca-bundle.crt:/etc/ssl/certs/ca-certificates.crt:ro`.
 
- Validate trên **cả 2 edge** (HAProxy start ở mục VIP edge):
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose config --quiet && echo OK
```
 
- Kiểm tra DB và OpenBao qua VIP controller từ **cả 2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
curl -sS --cacert pki/ca.crt https://${CTRL_VIP}:8200/v1/sys/health | jq '{sealed, standby}'
PGPASSWORD="$SMGMT_DB_PASSWORD" psql "host=${CTRL_VIP} dbname=smgmt user=smgmt sslmode=verify-full sslrootcert=pki/ca.crt" \
  -Atc 'select current_user, ssl_is_used(), pg_is_in_recovery();'
```
 
Kết quả mong đợi: `"sealed": false`; psql trả `smgmt|t|f` (đúng user, có TLS, đang vào primary).
 
#### Khởi tạo Warpgate trên `smgmt-edge-01`
 
- Chạy `unattended-setup` **chỉ trên `smgmt-edge-01`** (chạy migration và tạo admin user trong DB dùng chung):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
read -rs -p 'smgmt admin password: ' SMGMT_ADMIN_PASSWORD; echo; export SMGMT_ADMIN_PASSWORD
sudo --preserve-env=SMGMT_ADMIN_PASSWORD,SMGMT_ENCRYPTION_KEY docker run --rm -it -u $WG_UID:$WG_GID \
  -e SMGMT_ENCRYPTION_KEY -e SMGMT_ADMIN_PASSWORD \
  -v "$PWD/data/smgmt:/data" -v "$PWD/pki:/etc/smgmt-pki:ro" \
  "$WG_IMG" unattended-setup \
  --data-path /data \
  --http-port 8888 \
  --ssh-port 2222 \
  --external-host smgmt-pam.lab.internal \
  --database-url "postgres://smgmt:${SMGMT_DB_PASSWORD}@${CTRL_VIP}:5432/smgmt?sslmode=verify-full&sslrootcert=/etc/smgmt-pki/ca.crt"
unset SMGMT_ADMIN_PASSWORD
```
 
Khác mẫu init của dev (`-v smgmt-data:/data`, `postgres://smgmt:pass@postgres/smgmt`, không có encryption key): runbook dùng bind mount trong project, DB qua VIP controller có `sslmode=verify-full`, password đọc từ `.env`/`read -rs`, và **bắt buộc có `SMGMT_ENCRYPTION_KEY` ngay từ lần init**. Init không có key thì credential đã lưu nằm plaintext trong DB.
 
- Kiểm tra file config được sinh đúng chỗ:
 
```bash
sudo ls -l /opt/docker-compose/smgmt/data/smgmt/smgmt.yaml
```
 
Kết quả mong đợi: file tồn tại, owner `1000`.
 
- Sửa các key sau trong `/opt/docker-compose/smgmt/data/smgmt/smgmt.yaml` (giữ nguyên các key khác setup đã sinh). Bridge: bind `0.0.0.0` **trong container**, host đã giới hạn bằng `ports: NODE_IP:...`, nên file này **giống hệt nhau trên 2 edge**:
 
```yaml
external_host: smgmt-pam.lab.internal
ssh:
  enable: true
  listen: "0.0.0.0:2222"
  # HAProxy VIP edge gửi PROXY v2 -> Warpgate thấy IP thật của user
  proxy_protocol: true
http:
  enable: true
  listen: "0.0.0.0:8888"
  certificate: /etc/smgmt/tls/tls.crt
  key: /etc/smgmt/tls/tls.key
  # Listener HTTP còn nhận peer traffic từ edge kia (không có PROXY header); IP user lấy qua X-Forwarded-For
  proxy_protocol: false
  trust_x_forwarded_headers: true
mysql:
  enable: true
  listen: "0.0.0.0:33306"
  proxy_protocol: true
postgres:
  enable: true
  listen: "0.0.0.0:55432"
  proxy_protocol: true
```
 
> [!TODO]
> Cần xác nhận: tên key bật listener Kubernetes (`8443`) và RDP (`3389`) trong `smgmt.yaml` của image `infra/smgmt`. Giữ nguyên key setup sinh ra, đổi `listen` sang `0.0.0.0:<port>`, thêm `proxy_protocol: true`.
 
- Khoá quyền file (chứa DB URL có password):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo chown -R $WG_UID:$WG_GID data/smgmt && sudo chmod 0600 data/smgmt/smgmt.yaml
sudo grep -nE 'listen|proxy_protocol|database_url' data/smgmt/smgmt.yaml
```
 
Kết quả mong đợi: `database_url` trỏ `172.29.10.83:5432`, mọi `listen` là `0.0.0.0:<port>`.
 
#### Copy sang `smgmt-edge-02`
 
Data dir chứa SSH host key của Warpgate: 2 node **phải cùng host key**, nếu không user thấy cảnh báo "host key changed" khi HAProxy đẩy sang node khác. `smgmt.yaml` bind `0.0.0.0` nên copy sang không phải sửa gì.
 
- Trên `smgmt-edge-01`:
 
```bash
cd /opt/docker-compose/smgmt
sudo tar czf /tmp/smgmt-warpgate-bootstrap.tgz --exclude=data/smgmt/recordings-scratch data/smgmt
sudo scp /tmp/smgmt-warpgate-bootstrap.tgz root@172.29.10.85:/tmp/
sudo shred -u /tmp/smgmt-warpgate-bootstrap.tgz
```
 
- Trên `smgmt-edge-02`:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo tar xzf /tmp/smgmt-warpgate-bootstrap.tgz -C /opt/docker-compose/smgmt
sudo shred -u /tmp/smgmt-warpgate-bootstrap.tgz
sudo chown -R $WG_UID:$WG_GID data/smgmt && sudo chmod 0600 data/smgmt/smgmt.yaml
```
 
> [!WARNING]
> **Không** chạy `unattended-setup` trên `smgmt-edge-02`: DB đã khởi tạo, chạy lại tạo thêm admin user / ghi đè config.
 
#### Start Warpgate và kiểm tra
 
- Start trên `smgmt-edge-01` trước, `smgmt-edge-02` sau:
 
```bash
cd /opt/docker-compose/smgmt
sudo docker compose up -d warpgate
sudo docker logs smgmt-warpgate 2>&1 | tail -50
```
 
- Kiểm tra port publish và IP container:
 
```bash
sudo docker port smgmt-warpgate
sudo docker inspect smgmt-warpgate --format '{{.NetworkSettings.Networks.smgmt.IPAddress}}'
```
 
Kết quả mong đợi: mọi port dạng `172.29.10.84:<port>` (edge-01); IP container nằm trong `10.250.84.0/24` (edge-01) / `10.250.85.0/24` (edge-02), giá trị cụ thể do Docker cấp.
 
- Kiểm tra từ máy admin (đã có `ca.crt`):
 
```bash
curl -sS -o /dev/null -w '%{http_code} -> %{redirect_url}\n' --cacert ca.crt --resolve smgmt-pam.lab.internal:8888:172.29.10.84 https://smgmt-pam.lab.internal:8888/
curl -sS -o /dev/null -w '%{http_code} -> %{redirect_url}\n' --cacert ca.crt --resolve smgmt-pam.lab.internal:8888:172.29.10.85 https://smgmt-pam.lab.internal:8888/
sudo docker compose -f /opt/docker-compose/smgmt/docker-compose.yml ps warpgate
```
 
Kết quả mong đợi: cả 2 trả `200` hoặc `30x` kèm URL trang đăng nhập (ghi lại URL này: đó là đường dẫn Admin UI của bản whitelabel); container `healthy`; log 2 node không lỗi DB.
 
#### Kiểm tra peer address của cluster
 
Nhiều node dùng chung DB, request web có thể bị node nhận proxy sang node đang giữ session. Node phải quảng bá địa chỉ mà node kia gọi được, tức là IP host, không phải IP container.
 
- Tìm key cấu hình liên quan peer trong binary và trong config đã sinh:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker run --rm --entrypoint sh "$WG_IMG" -c "grep -aoE '\b[a-z_]*peer[a-z_]*\b' /usr/local/bin/smgmt | sort -u"
sudo grep -niE 'peer|cluster|advertis' data/smgmt/smgmt.yaml
```
 
- Xem địa chỉ app quảng bá lúc start:
 
```bash
sudo docker logs smgmt-warpgate 2>&1 | grep -iE 'peer|cluster|node' | head
```
 
- Đánh giá:
    - Log/config cho thấy địa chỉ `172.29.10.84:8888` (edge-01) / `172.29.10.85:8888` (edge-02): đúng, đi tiếp.
    - Thấy `10.250.8x.x`: sai. Nếu bước grep ra 1 key cấu hình kiểu `peer_address`, thêm key đó vào `smgmt.yaml` với giá trị `<IP host>:8888` (file này lúc đó **khác nhau** giữa 2 edge). Không có key nào thì báo dev bổ sung biến `SMGMT_PEER_ADDRESS`, tạm thời chuyển riêng service `warpgate` sang `network_mode: host` (bỏ `networks`/`ports`, sửa `listen` trong `smgmt.yaml` về IP host).
    - Không có dòng nào nhắc peer/cluster: thử thực tế bằng TC-02 (dừng 1 edge, đăng nhập web qua VIP) và theo dõi log lỗi proxy.
 
> [!TODO]
> Cần xác nhận với dev: bản `infra/smgmt:20261201` xác định peer address của node thế nào (auto-detect, key trong `smgmt.yaml`, hay không dùng peer proxy). Câu trả lời quyết định edge chạy được bridge hay phải host network.
 
### Dựng VIP edge bằng keepalived + HAProxy (thay LB ngoài)
 
VIP `172.29.10.86` (`smgmt-pam.lab.internal`) là cửa vào duy nhất của user. HAProxy trên edge giữ VIP terminate HTTPS và chuyển L4 cho các protocol khác, chia đều sang Warpgate **cả 2 edge**. Đây là active/passive ở tầng HAProxy (1 edge nhận toàn bộ traffic vào), active/active ở tầng Warpgate.
 
| Protocol              | VIP port | Warpgate (IP host edge) | Mode                           |
| --------------------- | -------- | ----------------------- | ------------------------------ |
| Web UI + HTTP targets | 443      | 8888                    | L7, re-encrypt, WebSocket, XFF |
| SSH                   | 22       | 2222                    | L4 + PROXY v2                  |
| MySQL                 | 3306     | 33306                   | L4 + PROXY v2                  |
| PostgreSQL            | 5432     | 55432                   | L4 + PROXY v2                  |
| Kubernetes            | 6443     | 8443                    | L4 + PROXY v2                  |
| RDP                   | 3389     | 3389                    | L4 + PROXY v2                  |
 
#### Giải phóng port 22 cho VIP
 
`sshd` mặc định nghe `0.0.0.0:22`, chiếm luôn port 22 trên VIP → HAProxy không bind được `172.29.10.86:22`. Giới hạn `sshd` chỉ nghe IP host.
 
- Trên **cả 2 edge** (đặt `IP` đúng node):
 
```bash
IP=172.29.10.84   # 85 on smgmt-edge-02
echo "ListenAddress ${IP}" | sudo tee /etc/ssh/sshd_config.d/10-smgmt-listen.conf
sudo sshd -t
# Ubuntu 24.04 uses ssh.socket: the generator rebuilds the socket from ListenAddress
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket ssh.service
sudo ss -ltnp | grep ':22 '
```
 
Kết quả mong đợi: chỉ có `172.29.10.84:22` (hoặc `.85:22`), không còn `0.0.0.0:22`.
 
> [!WARNING]
> Làm từ console VMware hoặc giữ sẵn 1 phiên SSH. Gõ sai IP thì mất SSH vào edge.
 
#### HAProxy edge
 
- Gộp cert + key thành file PEM cho HAProxy trên **cả 2 edge** (cert `smgmt-pam` có SAN `IP:172.29.10.86`):
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo sh -c 'cat smgmt/tls/tls.crt smgmt/tls/tls.key > haproxy/certs/smgmt-pam.pem'
sudo chown $HAP_UID haproxy/certs/smgmt-pam.pem && sudo chmod 0600 haproxy/certs/smgmt-pam.pem
```
 
- Ghi file `/opt/docker-compose/smgmt/haproxy/haproxy.cfg` trên **cả 2 edge** (giống hệt nhau):
 
```text
global
  log stdout format raw local0
  maxconn 20000
  stats socket /var/run/haproxy/admin.sock mode 660 level admin
  ssl-default-bind-options ssl-min-ver TLSv1.2
  ssl-default-server-options ssl-min-ver TLSv1.2
 
defaults l7
  mode http
  log global
  option httplog
  timeout connect 5s
  timeout client 1m
  timeout server 1m
  # WebSocket: web terminal, in-browser RDP
  timeout tunnel 1h
 
defaults l4
  mode tcp
  log global
  option tcplog
  timeout connect 5s
  # Long-lived sessions: SSH, DB, RDP, kubectl exec/watch
  timeout client 8h
  timeout server 8h
  balance leastconn
  # PROXY v2 on data AND health-check connections so checks hit the real listener without log noise
  default-server send-proxy-v2 check check-send-proxy inter 5s fall 2 rise 2
 
# Health endpoint for keepalived: fails when no Warpgate backend is alive
frontend fe_health from l7
  bind 127.0.0.1:8404
  monitor-uri /healthz
  monitor fail if { nbsrv(be_https) lt 1 }
 
frontend fe_http from l7
  bind 172.29.10.86:80
  http-request redirect scheme https code 301
 
frontend fe_https from l7
  bind 172.29.10.86:443 ssl crt /etc/haproxy/certs/smgmt-pam.pem alpn h2,http/1.1
  # Warpgate trusts X-Forwarded-*, never pass client-supplied values through
  http-request del-header X-Forwarded-For
  http-request del-header X-Forwarded-Proto
  option forwardfor
  http-request set-header X-Forwarded-Proto https
  default_backend be_https
 
backend be_https from l7
  balance leastconn
  option httpchk
  # Check "/" so the check does not depend on the whitelabel admin URL prefix; 200 or a redirect means the app answers
  http-check send meth GET uri / hdr Host smgmt-pam.lab.internal
  http-check expect rstatus ^[23]
  default-server ssl verify required ca-file /etc/smgmt-pki/ca.crt sni str(smgmt-pam.lab.internal) check-sni smgmt-pam.lab.internal check inter 5s fall 2 rise 2
  server smgmt-edge-01 172.29.10.84:8888
  server smgmt-edge-02 172.29.10.85:8888
 
listen ssh from l4
  bind 172.29.10.86:22
  server smgmt-edge-01 172.29.10.84:2222
  server smgmt-edge-02 172.29.10.85:2222
 
listen mysql from l4
  bind 172.29.10.86:3306
  server smgmt-edge-01 172.29.10.84:33306
  server smgmt-edge-02 172.29.10.85:33306
 
listen postgres from l4
  bind 172.29.10.86:5432
  server smgmt-edge-01 172.29.10.84:55432
  server smgmt-edge-02 172.29.10.85:55432
 
listen kubernetes from l4
  bind 172.29.10.86:6443
  server smgmt-edge-01 172.29.10.84:8443
  server smgmt-edge-02 172.29.10.85:8443
 
listen rdp from l4
  bind 172.29.10.86:3389
  server smgmt-edge-01 172.29.10.84:3389
  server smgmt-edge-02 172.29.10.85:3389
```
 
- `send-proxy-v2`: HAProxy mở kết nối mới tới Warpgate nên IP nguồn TCP là IP edge (hoặc IP gateway bridge khi cùng node). IP thật của user đi trong header PROXY v2 (L4) và `X-Forwarded-For` (L7).
- `monitor fail if { nbsrv(be_https) lt 1 }`: cả 2 Warpgate chết thì healthz lỗi, keepalived nhả VIP; không giữ VIP trên 1 HAProxy không có backend.
 
- Validate và start HAProxy trên **cả 2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker run --rm -v "$PWD/haproxy/haproxy.cfg:/c.cfg:ro" -v "$PWD/haproxy/certs:/etc/haproxy/certs:ro" \
  -v "$PWD/pki:/etc/smgmt-pki:ro" "$HAPROXY_IMG" haproxy -c -f /c.cfg
sudo docker compose up -d haproxy
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8404/healthz
echo "show servers state" | sudo socat stdio haproxy/run/admin.sock | awk 'NR>2 {print $2, $4, "op_state=" $6}'
```
 
Kết quả mong đợi: healthz `200`; mọi server `smgmt-edge-0[1-2]` ở mọi backend `op_state=2`.
 
#### keepalived cho VIP edge
 
- Ghi file `/opt/docker-compose/smgmt/keepalived/keepalived.conf` trên `smgmt-edge-01`:
 
```text
global_defs {
  router_id smgmt-edge-01
  enable_script_security
  script_user root
}
 
vrrp_script chk_haproxy {
  script "/usr/bin/curl -fsS -o /dev/null --max-time 2 http://127.0.0.1:8404/healthz"
  interval 2
  fall 2
  rise 2
}
 
vrrp_instance VI_SMGMT_EDGE {
  state BACKUP
  nopreempt
  interface ens33
  virtual_router_id 86
  priority 100
  advert_int 1
  unicast_src_ip 172.29.10.84
  unicast_peer {
    172.29.10.85
  }
  authentication {
    auth_type PASS
    auth_pass <VRRP_EDGE_PASS>
  }
  virtual_ipaddress {
    172.29.10.86/32 dev ens33
  }
  track_script {
    chk_haproxy
  }
}
```
 
- Ghi file `/opt/docker-compose/smgmt/keepalived/keepalived.conf` trên `smgmt-edge-02`:
 
```text
global_defs {
  router_id smgmt-edge-02
  enable_script_security
  script_user root
}
 
vrrp_script chk_haproxy {
  script "/usr/bin/curl -fsS -o /dev/null --max-time 2 http://127.0.0.1:8404/healthz"
  interval 2
  fall 2
  rise 2
}
 
vrrp_instance VI_SMGMT_EDGE {
  state BACKUP
  nopreempt
  interface ens33
  virtual_router_id 86
  priority 90
  advert_int 1
  unicast_src_ip 172.29.10.85
  unicast_peer {
    172.29.10.84
  }
  authentication {
    auth_type PASS
    auth_pass <VRRP_EDGE_PASS>
  }
  virtual_ipaddress {
    172.29.10.86/32 dev ens33
  }
  track_script {
    chk_haproxy
  }
}
```
 
- Liên kết config và start keepalived trên **cả 2 edge**:
 
```bash
sudo chmod 0600 /opt/docker-compose/smgmt/keepalived/keepalived.conf
sudo ln -sf /opt/docker-compose/smgmt/keepalived/keepalived.conf /etc/keepalived/keepalived.conf
sudo keepalived -t -f /etc/keepalived/keepalived.conf && echo CONFIG_OK
sudo systemctl enable keepalived
sudo systemctl restart keepalived
ip -4 addr show ens33 | grep -E '172\.29\.10\.8[4-6]'
```
 
Kết quả mong đợi: `smgmt-edge-01` có `172.29.10.84/32` và `172.29.10.86/32`; `smgmt-edge-02` chỉ có `172.29.10.85/32`.
 
- Kiểm tra end-to-end từ máy admin (DNS `smgmt-pam.lab.internal` → `172.29.10.86`, đã import `ca.crt`):
 
```bash
curl -sS -o /dev/null -w '%{http_code} -> %{redirect_url}\n' --cacert ca.crt https://smgmt-pam.lab.internal/
ssh -p 22 -o StrictHostKeyChecking=accept-new admin@smgmt-pam.lab.internal
```
 
Kết quả mong đợi: HTTPS `200` hoặc `30x` về trang đăng nhập; SSH hiện banner/prompt của smgmt (không phải sshd của edge).
 
### Cấu hình Warpgate trên Admin UI
 
Thao tác 1 lần trên Admin UI: mở `https://smgmt-pam.lab.internal/`, đăng nhập `admin` (đường dẫn admin của bản whitelabel là URL ghi lại ở bước kiểm tra Warpgate). Config lưu trong DB nên áp dụng cho cả 2 edge.
 
#### Tài khoản admin và recording
 
- Bật OTP cho `admin`; `Config > Global parameters`: MFA enforcement = Enroll, bật Login Protection.
- Áp CORS cho bucket recording. Ghi file `cors.json` trên máy admin:
 
```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://smgmt-pam.lab.internal"],
      "AllowedMethods": ["GET", "HEAD"],
      "AllowedHeaders": ["*"],
      "MaxAgeSeconds": 3000
    }
  ]
}
```
 
```bash
export AWS_ACCESS_KEY_ID=<SMGMT_KEY_ID> AWS_SECRET_ACCESS_KEY=<SMGMT_KEY_SECRET> AWS_DEFAULT_REGION=garage
aws --endpoint-url http://172.29.70.78:3900 s3api put-bucket-cors --bucket smgmt-recordings --cors-configuration file://cors.json
```
 
- `Config > Global parameters > Session recordings` → S3: endpoint `http://172.29.70.78:3900`, bucket `smgmt-recordings`, region `garage`, bật path-style, key `smgmt-key`, Local scratch directory `/data/recordings-scratch`.
 
- Kiểm tra `SMGMT_ENCRYPTION_KEY` thật sự có hiệu lực: S3 secret key vừa nhập phải được lưu **mã hoá** trong DB. Trên `smgmt-controller-01`:
 
```bash
 sudo docker exec -u postgres smgmt-postgres pg_dump -d smgmt --data-only | grep -c '<SMGMT_KEY_SECRET>'
```
 
Kết quả mong đợi: `0`. Lớn hơn `0` nghĩa là app không đọc được encryption key (sai tên biến hoặc biến rỗng): dừng lại, kiểm tra `docker exec smgmt-warpgate env | grep -c SMGMT_ENCRYPTION_KEY`, sửa rồi nhập lại secret. Đây là cách duy nhất phát hiện lỗi này vì app không báo lỗi khi thiếu key.
 
#### OpenBao secret backend
 
- `Config > Secret backends` → Add OpenBao:
    - URL: `https://172.29.10.83:8200` (VIP controller; cert OpenBao có SAN `IP:172.29.10.83`)
    - Auth: AppRole, `role_id` + `secret_id` của role `smgmt`
    - Allowed path prefixes: `smgmt/`
 
Kết quả mong đợi: backend kết nối OK. Nếu lỗi `permission denied`, xem IP nguồn OpenBao thấy trong audit log trên node active:
 
```bash
sudo tail -n 50 /opt/docker-compose/smgmt/data/openbao-log/audit.log | jq -r 'select(.request.path=="auth/approle/login") | .request.remote_address' | sort -u
```
 
IP nào không nằm trong 4 địa chỉ đã bind ở AppRole thì thêm vào `token_bound_cidrs` / `secret_id_bound_cidrs` (bằng token admin) rồi thử lại.
 
#### Đăng nhập Warpgate bằng SSH key của user
 
- `Config > Users` → chọn user → `Credentials` → **Add public key** → dán nội dung `~/.ssh/id_ed25519.pub` của user.
- User SSH qua VIP edge:
 
```bash
ssh -p 22 '<warpgate-user>:<target-name>@smgmt-pam.lab.internal'
```
 
Kết quả mong đợi: Warpgate xác thực bằng key của user, không hỏi password (trừ khi user có bật thêm OTP cho SSH).
 
#### Target SSH bằng key của Warpgate
 
Warpgate có cặp SSH client key riêng (sinh lúc setup, lưu trong DB, dùng chung cho cả cluster). Import public key này vào `authorized_keys` của user trên target; Warpgate dùng private key tương ứng để đăng nhập.
 
- Lấy public key bằng lệnh `client-keys` có sẵn trong image (chạy trên 1 edge; 2 edge in ra cùng key vì key lưu trong DB):
 
```bash
sudo docker exec smgmt-warpgate smgmt client-keys
```
 
Kết quả mong đợi: 1 hoặc nhiều dòng `ssh-ed25519 AAAA...` / `ssh-rsa AAAA...`. Copy dòng `ssh-ed25519`.
 
- Trên **mỗi target server**, import public key cho user Linux sẽ dùng (ví dụ `ubuntu`). Option `from=` chỉ cho key dùng được khi kết nối đến từ 2 edge (Warpgate trong bridge đi ra bằng IP host nên `from=` khớp IP host):
 
```bash
TUSER=ubuntu
WG_PUB='ssh-ed25519 AAAA<...> warpgate'
sudo install -d -o $TUSER -g $TUSER -m 0700 /home/$TUSER/.ssh
echo "from=\"172.29.10.84,172.29.10.85\" ${WG_PUB}" | sudo tee -a /home/$TUSER/.ssh/authorized_keys
sudo chown $TUSER:$TUSER /home/$TUSER/.ssh/authorized_keys
sudo chmod 0600 /home/$TUSER/.ssh/authorized_keys
```
 
- Trên Admin UI: `Config > Targets > Add target` → SSH, host/port target, username `ubuntu`, Authentication = **Public key** (Warpgate's own private keys). Gán target vào Access Role phù hợp.
- Lần kết nối đầu, Warpgate hỏi xác nhận host key của target: đối chiếu với `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` chạy trên target.
 
- Kiểm tra trên target sau 1 phiên thử:
 
```bash
sudo journalctl -u ssh --since '10 min ago' | grep -E 'Accepted publickey'
```
 
Kết quả mong đợi: `Accepted publickey for ubuntu from 172.29.10.84` (hoặc `.85`), không phải IP `10.250.x.x`.
 
> [!WARNING]
> Key của Warpgate là key dùng chung cho **mọi target** đã import nó. Lộ DB Warpgate + `SMGMT_ENCRYPTION_KEY` = vào được mọi target đó (trong phạm vi `from=` 2 edge). Rotate: sinh key mới, lấy lại bằng `smgmt client-keys`, đẩy public key mới lên target, rồi xoá dòng key cũ khỏi `authorized_keys`.
 
#### Target dùng password lưu trong OpenBao
 
- Ghi secret bằng token admin (không phải AppRole Warpgate). Ví dụ RDP target `ad-01`:
 
```bash
 sudo docker exec smgmt-openbao sh -c 'bao login -no-print <ADMIN_TOKEN> && bao kv put smgmt/rdp/ad-01 username=administrator password=<TARGET_PASSWORD>'
```
 
- Admin UI, target `ad-01` → Authentication → Password → **Use secret backend** → path `smgmt/rdp/ad-01`, field `password`.
 
Kết quả mong đợi: UI hiển thị `Secret is available`, user kết nối được mà không thấy password.
 
## Backup và restore PostgreSQL
 
Backup logical hằng ngày cho `smgmt`, `smgmt_bao` và global objects, chạy trên **standby** `smgmt-controller-02`. Mã hoá GPG public key, đẩy lên `smgmt-pg-backup`. RPO = 24h.
 
### Cấu hình backup
 
- Import GPG public key vào GNUPGHOME của project trên **cả 2 controller**:
 
```bash
cd /opt/docker-compose/smgmt
sudo install -d -m 0700 backup backup/gnupg data/pg-backup scripts
sudo install -m 0644 /tmp/backup-operator.pub.asc backup/backup-operator.pub.asc
sudo gpg --homedir backup/gnupg --import backup/backup-operator.pub.asc
sudo gpg --homedir backup/gnupg --list-keys
```
 
- Ghi script `/opt/docker-compose/smgmt/scripts/pg-backup.sh` trên **cả 2 controller**:
 
```bash
#!/bin/bash
# Daily logical backup of smgmt + smgmt_bao.
# Runs on the standby; runs on the primary only when no standby is streaming (degraded mode).
set -euo pipefail
BASE="$(cd "$(dirname "$0")/.." && pwd)"
set -a; source "$BASE/.env"; set +a
PSQL=(docker exec -u postgres smgmt-postgres psql -XAtq)
LOG() { echo "[$(date '+%F %T')] $*"; }
 
if [ "$("${PSQL[@]}" -c 'SELECT pg_is_in_recovery()')" = "f" ]; then
  if [ "$("${PSQL[@]}" -c "SELECT count(*) FROM pg_stat_replication WHERE state = 'streaming'")" != "0" ]; then
    LOG "primary with healthy standby -> skip"; exit 0
  fi
  LOG "WARNING: no streaming standby -> backup from primary"
fi
 
TS="$(date +%Y%m%d-%H%M)"
WORK="$BASE/data/pg-backup/$TS"
install -d -m 0700 "$WORK"
trap 'rm -rf "$WORK"' EXIT
 
docker exec -u postgres smgmt-postgres pg_dumpall --globals-only > "$WORK/globals.sql"
for DB in smgmt smgmt_bao; do
  LOG "dump $DB"
  docker exec -u postgres smgmt-postgres pg_dump -Fc -Z 6 -d "$DB" > "$WORK/$DB.dump"
  # Make sure the archive is readable before trusting it
  docker exec -i -u postgres smgmt-postgres pg_restore -l < "$WORK/$DB.dump" > /dev/null
done
# Config bundle for rebuild; excludes data, the OpenBao seal key and the GPG home
tar -C "$BASE" -czf "$WORK/config.tgz" --exclude=./data --exclude=./openbao/secrets --exclude=./backup/gnupg .
 
OUT="$BASE/data/pg-backup/${NODE_NAME}-${TS}.tar.gpg"
tar -C "$BASE/data/pg-backup" -cf - "$TS" \
  | gpg --homedir "$BASE/backup/gnupg" --batch --yes --trust-model always -r "$BACKUP_GPG_RECIPIENT" --encrypt -o "$OUT"
( cd "$BASE/data/pg-backup" && sha256sum "$(basename "$OUT")" > "$(basename "$OUT").sha256" )
 
for F in "$OUT" "$OUT.sha256"; do
  docker run --rm \
    -e AWS_ACCESS_KEY_ID="$BACKUP_S3_ACCESS_KEY" -e AWS_SECRET_ACCESS_KEY="$BACKUP_S3_SECRET_KEY" \
    -e AWS_DEFAULT_REGION=garage \
    -e AWS_REQUEST_CHECKSUM_CALCULATION=when_required -e AWS_RESPONSE_CHECKSUM_VALIDATION=when_required \
    -v "$BASE/data/pg-backup:/backup:ro" \
    "$AWSCLI_IMG" --endpoint-url "$BACKUP_S3_ENDPOINT" \
    s3 cp "/backup/$(basename "$F")" "s3://$BACKUP_S3_BUCKET/$NODE_NAME/$(basename "$F")"
done
 
find "$BASE/data/pg-backup" -maxdepth 1 -name '*.tar.gpg*' -mtime +"$BACKUP_LOCAL_RETENTION_DAYS" -delete
LOG "OK: $OUT"
```
 
```bash
sudo chmod 0750 /opt/docker-compose/smgmt/scripts/pg-backup.sh
```
 
- Backup từ standby để `pg_dump` không giữ transaction dài trên primary; `hot_standby_feedback` + `max_standby_streaming_delay` giữ dump không bị cancel.
- Container `aws-cli` chạy trên `docker0` (không cần `--network host`): đi ra S3 bằng masquerade.
- `config.tgz` không có static seal key: lộ backup không mở được OpenBao.
 
- Ghi file `/etc/cron.d/smgmt-pg-backup` trên **cả 2 controller**:
 
```text
SHELL=/bin/bash
47 1 * * * root /opt/docker-compose/smgmt/scripts/pg-backup.sh >> /opt/docker-compose/smgmt/data/pg-backup/backup.log 2>&1
```
 
```bash
sudo chmod 0644 /etc/cron.d/smgmt-pg-backup
```
 
- Chạy thử trên **cả 2 controller**:
 
```bash
sudo /opt/docker-compose/smgmt/scripts/pg-backup.sh
```
 
Kết quả mong đợi: `smgmt-controller-02` log `OK: .../smgmt-controller-02-<TS>.tar.gpg`; `smgmt-controller-01` log `primary with healthy standby -> skip`.
 
### Giải mã và kiểm tra restore định kỳ (hằng tháng)
 
Làm trên máy admin có GPG private key và Docker, không làm trên controller.
 
- Tải, kiểm tra toàn vẹn, giải mã:
 
```bash
export AWS_ACCESS_KEY_ID=<SMGMT_BACKUP_KEY_ID> AWS_SECRET_ACCESS_KEY=<SMGMT_BACKUP_KEY_SECRET> AWS_DEFAULT_REGION=garage
aws --endpoint-url http://172.29.70.78:3900 s3 cp s3://smgmt-pg-backup/smgmt-controller-02/<FILE>.tar.gpg .
aws --endpoint-url http://172.29.70.78:3900 s3 cp s3://smgmt-pg-backup/smgmt-controller-02/<FILE>.tar.gpg.sha256 .
sha256sum -c <FILE>.tar.gpg.sha256
umask 077 && gpg --decrypt <FILE>.tar.gpg | tar -xf -
```
 
- Restore vào PostgreSQL tạm:
 
```bash
docker run -d --name smgmt-restore-test -e POSTGRES_PASSWORD=test rd-harbor-secops.servicemicro.net/docker.io/library/postgres:18
sleep 10
docker exec -i smgmt-restore-test psql -U postgres -q < <TS>/globals.sql
for DB in smgmt smgmt_bao; do
  docker exec smgmt-restore-test createdb -U postgres -O "$DB" "$DB"
  docker exec -i smgmt-restore-test pg_restore -U postgres -d "$DB" --no-owner --role="$DB" --exit-on-error < "<TS>/$DB.dump"
done
docker exec smgmt-restore-test psql -U postgres -d smgmt_bao -Atc 'SELECT count(*) FROM openbao_kv_store;'
docker exec smgmt-restore-test psql -U postgres -d smgmt -c '\dt' | head -20
docker rm -f smgmt-restore-test && rm -rf <TS>
```
 
Kết quả mong đợi: `pg_restore` không lỗi (riêng `role "postgres" already exists` từ `globals.sql` là bình thường), `openbao_kv_store` > 0 dòng, `smgmt` đủ bảng Warpgate.
 
### Restore vào cụm đang chạy
 
Dùng khi dữ liệu sai (xoá nhầm, migration lỗi). Restore trên primary, standby nhận lại qua replication. Downtime ước tính 10-20 phút.
 
> [!CAUTION]
> Mọi dữ liệu sau thời điểm backup bị ghi đè (target/user mới, secret KV mới, AppRole secret ID mới). Chạy `pg-backup.sh` trên standby trước để giữ bản hiện tại.
 
- Dừng Warpgate trên **2 edge**, OpenBao trên **2 controller**:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose stop warpgate
```
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose stop openbao
```
 
- Copy dump đã giải mã vào `data/restore` của **primary** `smgmt-controller-01` (mount read-only vào container tại `/restore`):
 
```bash
scp <TS>/smgmt.dump <TS>/smgmt_bao.dump root@172.29.10.81:/opt/docker-compose/smgmt/data/restore/
```
 
- Tạo lại database và restore trên **primary**:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo chown $PG_UID:$PG_GID data/restore/*.dump && sudo chmod 0600 data/restore/*.dump
sudo docker exec -u postgres smgmt-postgres psql -v ON_ERROR_STOP=1 <<'SQL'
DROP DATABASE IF EXISTS smgmt WITH (FORCE);
DROP DATABASE IF EXISTS smgmt_bao WITH (FORCE);
CREATE DATABASE smgmt OWNER smgmt ENCODING 'UTF8';
CREATE DATABASE smgmt_bao OWNER smgmt_bao ENCODING 'UTF8';
REVOKE ALL ON DATABASE smgmt FROM PUBLIC;
REVOKE ALL ON DATABASE smgmt_bao FROM PUBLIC;
GRANT CONNECT ON DATABASE smgmt TO smgmt;
GRANT CONNECT ON DATABASE smgmt_bao TO smgmt_bao;
SQL
for DB in smgmt smgmt_bao; do
  sudo docker exec -u postgres smgmt-postgres pg_restore -d "$DB" --no-owner --role="$DB" --exit-on-error "/restore/$DB.dump"
done
# Stale HA lock from the dump would make both OpenBao nodes wait for it to expire
sudo docker exec -u postgres smgmt-postgres psql -d smgmt_bao -c 'TRUNCATE openbao_ha_locks;'
sudo shred -u data/restore/*.dump
```
 
- Start OpenBao trên **2 controller**, rồi Warpgate trên **2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose up -d openbao
sudo docker exec smgmt-openbao bao status | grep -E 'Sealed|HA Mode'
```
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose up -d warpgate
```
 
Kết quả mong đợi: OpenBao `Sealed false`, 1 active + 1 standby; standby PostgreSQL có cùng số dòng `openbao_kv_store` với primary; Warpgate hiển thị dữ liệu tại thời điểm backup và mở được session mới.
 
### Dựng lại `smgmt-controller-01` từ backup (mất primary hẳn)
 
Không có failover, nên mất hẳn disk của node 01 thì dựng lại node 01 từ backup mới nhất (hoặc từ `pg_basebackup` của standby nếu node 02 còn sống, xem ghi chú cuối mục).
 
- Dựng lại VM theo **Setup OS cho 4 VM** và **Cài Docker với cấu hình bridge**.
- Khôi phục config từ `config.tgz` (giải mã trên máy admin) và static seal key từ kho offline:
 
```bash
scp <TS>/config.tgz unseal-static-1.key root@172.29.10.81:/tmp/
```
 
```bash
# On smgmt-controller-01
sudo install -d -m 0750 /opt/docker-compose/smgmt
sudo tar xzf /tmp/config.tgz -C /opt/docker-compose/smgmt && sudo shred -u /tmp/config.tgz
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
grep -E '^(NODE_|DOCKER_)' .env
sudo install -d -o $BAO_UID -g $BAO_GID -m 0750 openbao/secrets data/openbao-log
sudo install -o $BAO_UID -g $BAO_GID -m 0400 /tmp/unseal-static-1.key openbao/secrets/unseal-static-1.key
sudo shred -u /tmp/unseal-static-1.key
sudo install -d -o $PG_UID -g $PG_GID -m 0700 data/pgsql
sudo install -d -m 0700 data/restore data/pg-backup
echo "${PG_PRIMARY_IP}:5432:replication:replicator:${PG_REPLICATION_PASSWORD}" | sudo tee data/pgsql/.pgpass >/dev/null
sudo chown $PG_UID:$PG_GID data/pgsql/.pgpass && sudo chmod 0600 data/pgsql/.pgpass
```
 
Kết quả mong đợi: `.env` có `NODE_NAME=smgmt-controller-01`, `DOCKER_SUBNET=10.250.81.0/24`. Nếu `config.tgz` lấy từ node 02 thì sửa các dòng `NODE_*`, `DOCKER_*` về giá trị node 01 và thay cert trong `postgres/tls`, `openbao/tls` bằng cert của node 01.
 
- Start PostgreSQL (initdb), restore role và database:
 
```bash
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo docker compose up -d postgres
sudo docker logs smgmt-postgres 2>&1 | tail -3
```
 
- Từ máy admin, copy globals và dump vào `data/restore`:
 
```bash
scp <TS>/globals.sql <TS>/smgmt.dump <TS>/smgmt_bao.dump root@172.29.10.81:/opt/docker-compose/smgmt/data/restore/
```
 
```bash
# On smgmt-controller-01
cd /opt/docker-compose/smgmt && set -a && source .env && set +a
sudo chown $PG_UID:$PG_GID data/restore/* && sudo chmod 0600 data/restore/*
# Error 'role "postgres" already exists' is expected
sudo docker exec -u postgres smgmt-postgres psql -f /restore/globals.sql
for DB in smgmt smgmt_bao; do
  sudo docker exec -u postgres smgmt-postgres createdb -O "$DB" -E UTF8 "$DB"
  sudo docker exec -u postgres smgmt-postgres psql -c "REVOKE ALL ON DATABASE $DB FROM PUBLIC; GRANT CONNECT ON DATABASE $DB TO $DB;"
  sudo docker exec -u postgres smgmt-postgres pg_restore -d "$DB" --no-owner --role="$DB" --exit-on-error "/restore/$DB.dump"
done
sudo docker exec -u postgres smgmt-postgres psql -d smgmt_bao -c 'TRUNCATE openbao_ha_locks;'
sudo docker exec -u postgres smgmt-postgres psql -c "SELECT pg_create_physical_replication_slot('smgmt_controller_02');"
sudo shred -u data/restore/*
sudo docker compose up -d openbao
sudo docker exec smgmt-openbao bao status | grep -E 'Seal Type|Sealed|HA Mode'
```
 
Kết quả mong đợi: `Sealed false`. `Sealed true` kèm lỗi decrypt = sai static seal key.
 
- Dựng lại standby `smgmt-controller-02`: dừng PostgreSQL node 02, chuyển data cũ sang bên, làm lại mục **Dựng standby trên `smgmt-controller-02`**:
 
```bash
# On smgmt-controller-02
cd /opt/docker-compose/smgmt
sudo docker compose stop postgres
sudo mv data/pgsql/18/docker data/pgsql/18/docker.old-$(date +%Y%m%d%H%M)
```
 
- Restart Warpgate trên **2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose restart warpgate
```
 
> [!NOTE]
> Nếu node 02 vẫn sống và dữ liệu mới hơn backup, có thể giảm mất dữ liệu: promote node 02 tạm thời, `pg_basebackup` node 01 từ node 02, rồi chuyển lại. Quy trình này là failover, nằm ngoài phạm vi runbook; dùng mục Switchover/Failover của `smgmt-pam-ha-docker-runbook.md` (thay `pg-switch.sh` bằng việc sửa `PG_PRIMARY_IP` trong `.env` 2 controller, sửa dòng `server` của `be_pg` trong `haproxy/haproxy.cfg` 2 controller sang primary mới, rồi `docker compose up -d`). Edge không phải sửa gì vì luôn gọi VIP.
 
## Kiểm tra kết quả
 
| Hạng mục cần kiểm tra | Cách kiểm tra                                                                              | Kết quả đúng                                           |
| --------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| Container             | `sudo docker compose ps` trên 4 node                                                       | Mọi service `running`, postgres `healthy`              |
| Network không trùng   | `docker network inspect smgmt --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'` trên 4 node | 4 subnet khác nhau `10.250.81/82/84/85.0/24`       |
| Không đụng 172.29     | `ip route \| grep -E '^172\.(1[7-9]\|2[0-9]\|3[01])\.'` trên 4 node                       | Không có route `172.x` nào trỏ vào bridge Docker       |
| Port publish          | `sudo docker port smgmt-warpgate` / `smgmt-postgres` / `smgmt-openbao`                     | Mọi port bind IP host `172.29.10.8x`, không có `0.0.0.0` |
| Replication           | `pg_stat_replication` trên node 01                                                         | `client_addr = 172.29.10.82`, `streaming`              |
| OpenBao               | `bao status` trên 2 node                                                                   | `Sealed false`, 1 active + 1 standby                   |
| Encryption at rest    | `pg_dump -d smgmt --data-only \| grep -c '<SMGMT_KEY_SECRET>'` trên primary                | `0`                                                    |
| smgmt healthy         | `sudo docker compose ps warpgate` trên 2 edge                                              | `healthy`                                              |
| VIP controller        | `ip -4 addr show ens33` trên 2 controller                                                  | Đúng 1 node có `172.29.10.83/32`                       |
| VIP edge              | `ip -4 addr show ens33` trên 2 edge                                                        | Đúng 1 node có `172.29.10.86/32`                       |
| DB qua VIP            | `psql "host=172.29.10.83 ..."` từ edge                                                    | `smgmt\|t\|f`                                          |
| sshd edge             | `ss -ltnp \| grep ':22 '` trên edge                                                         | `sshd` chỉ nghe IP host, HAProxy nghe `172.29.10.86:22` (trên node giữ VIP) |
| IP nguồn tới target   | `journalctl -u ssh` trên target                                                            | `from 172.29.10.84/85`, không phải `10.250.x.x`        |
| IP thật user          | Warpgate UI > Sessions                                                                     | IP client, không phải IP edge/gateway bridge           |
| Recording             | `aws s3 ls s3://smgmt-recordings --recursive` sau 1 session                                | Có object mới                                          |
| Backup                | `tail data/pg-backup/backup.log` trên node 02                                              | `OK: ...tar.gpg` trong 24h                             |
 
## Kiểm thử HA
 
### TC-01 - Down node standby (`smgmt-controller-02`)
 
- Power off `smgmt-controller-02`.
- **Kết quả mong đợi**: Warpgate hoạt động bình thường; nếu VIP controller đang ở node 02 thì chuyển sang node 01 trong ~3 giây; OpenBao node 01 lên `active` nếu node 02 đang active; `be_bao` trên HAProxy controller còn 1 UP; chạy `pg-backup.sh` trên node 01 log `no streaming standby -> backup from primary`.
- **Join lại**: bật VM, kiểm tra:
 
```bash
sudo docker exec -u postgres smgmt-postgres psql -Atc "SELECT pg_is_in_recovery(), pg_last_xact_replay_timestamp();"
sudo docker exec smgmt-openbao bao status | grep -E 'Sealed|HA Mode'
```
 
Kết quả mong đợi: `t|<timestamp gần hiện tại>`, OpenBao tự unseal.
 
### TC-02 - Down 1 edge
 
- Trên `smgmt-edge-01`:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose stop warpgate
```
 
- **Kết quả mong đợi**: HAProxy VIP edge đánh backend `smgmt-edge-01` DOWN sau ~10s; VIP edge **không** chuyển (HAProxy vẫn sống, còn backend edge-02); session trên Warpgate edge-01 bị ngắt, kết nối lại vào edge-02 bình thường, web không phải đăng nhập lại.
- Khôi phục:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose start warpgate
```
 
### TC-03 - Restart Docker daemon trên 1 node
 
- **Mục tiêu**: xác nhận `live-restore` giữ container và network bridge khi `dockerd` restart (tình huống `apt upgrade docker.io`).
 
```bash
sudo systemctl restart docker
sudo docker compose -f /opt/docker-compose/smgmt/docker-compose.yml ps
sudo docker port smgmt-warpgate 2>/dev/null || sudo docker port smgmt-postgres
```
 
- **Kết quả mong đợi**: container không restart (cột `STATUS` giữ nguyên uptime), port publish vẫn còn, session SSH đang mở qua node này không đứt.
 
### TC-04 - Down primary (`smgmt-controller-01`) - hành vi đã chấp nhận
 
- Power off `smgmt-controller-01` trong maintenance window.
- **Kết quả mong đợi**: VIP controller (nếu đang ở node 01) chuyển sang node 02, OpenBao node 02 lên `active` nhưng Warpgate vẫn báo lỗi DB khi đăng nhập/mở session mới (HAProxy `be_pg` chỉ có node 01). Session SSH đang mở không bị ngắt. Bật lại node 01 → PostgreSQL, OpenBao tự lên (static seal), standby tự kết nối lại, Warpgate tự reconnect DB. VIP nằm yên ở node 02 (`nopreempt`), vẫn chạy đúng vì HAProxy node 02 trỏ về `172.29.10.81`. Ghi lại thời gian từ lúc bật VM tới khi đăng nhập lại được.
 
### TC-05 - VIP edge chuyển node
 
- **Mục tiêu**: mất node đang giữ VIP edge, user vẫn vào được qua node còn lại.
- Xác định node giữ VIP (`ip -4 addr show ens33 | grep 172.29.10.86`), giả sử `smgmt-edge-01`. Mở 1 phiên SSH qua `smgmt-pam.lab.internal` để quan sát, rồi power off `smgmt-edge-01` trên vCenter.
- **Kết quả mong đợi**: trong ~3-5 giây `smgmt-edge-02` có `172.29.10.86/32` (`journalctl -u keepalived` báo `Entering MASTER STATE`); phiên SSH cũ bị đứt; mở lại HTTPS/SSH tới `smgmt-pam.lab.internal` thành công. Bật lại edge-01: VIP **ở yên** edge-02 (`nopreempt`).
- Kiểm tra router đã học MAC mới của VIP:
 
```bash
# On smgmt-frr
ip neigh show 172.29.10.86
```
 
Kết quả mong đợi: MAC trùng MAC `ens33` của `smgmt-edge-02`.
 
### TC-06 - VIP controller chuyển node khi HAProxy lỗi
 
- Trên node đang giữ VIP controller (giả sử `smgmt-controller-01`):
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose stop haproxy
```
 
- **Kết quả mong đợi**: track script lỗi 2 lần (~4 giây), keepalived node 01 vào `FAULT`, VIP `172.29.10.83` sang node 02; Warpgate mở session mới bình thường (HAProxy node 02 vẫn trỏ PostgreSQL `172.29.10.81`).
- Khôi phục:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose start haproxy
```
 
## Rollback
 
- Gỡ VIP trên **cả 4 node** (VIP biến mất ngay khi keepalived dừng):
 
```bash
sudo systemctl disable --now keepalived
sudo rm -f /etc/keepalived/keepalived.conf /etc/sysctl.d/91-smgmt-vip.conf
```
 
- Trả `sshd` về nghe mọi địa chỉ trên **2 edge**:
 
```bash
sudo rm -f /etc/ssh/sshd_config.d/10-smgmt-listen.conf
sudo systemctl daemon-reload && sudo systemctl restart ssh.socket ssh.service
```
 
- Gỡ trên **2 edge**:
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose down
sudo rm -rf /opt/docker-compose/smgmt/data/smgmt
```
 
- Gỡ OpenBao và xoá database (trên primary):
 
```bash
cd /opt/docker-compose/smgmt && sudo docker compose rm -sf openbao
sudo docker exec -u postgres smgmt-postgres psql -c 'DROP DATABASE smgmt_bao WITH (FORCE);' -c 'DROP ROLE smgmt_bao;' \
  -c 'DROP DATABASE smgmt WITH (FORCE);' -c 'DROP ROLE smgmt;'
```
 
- Gỡ PostgreSQL và backup trên **2 controller**:
 
```bash
sudo rm -f /etc/cron.d/smgmt-pg-backup
cd /opt/docker-compose/smgmt && sudo docker compose down
sudo rm -rf /opt/docker-compose/smgmt/data/pgsql /opt/docker-compose/smgmt/data/openbao-log
```
 
`docker compose down` xoá luôn network `smgmt` và interface `br-smgmt`.
 
- Quay về host network: dùng runbook `smgmt-pam-ha-docker-runbook.md`; `daemon.json` của bản này (`bip`, `default-address-pools`, `userland-proxy`) giữ lại được, không ảnh hưởng container host mode.
- Rollback image: sửa image ref trong `.env` sang digest đã ghi, `sudo docker compose up -d <service>`.
 
> [!CAUTION]
> Không hoàn tác được:
> - **Xoá `smgmt_bao` hoặc mất static seal key**: mất vĩnh viễn mọi secret KV.
> - **Mất `SMGMT_ENCRYPTION_KEY`**: mất toàn bộ credential đã lưu trong DB Warpgate.
> - **Mất `~/smgmt-ca/ca.key`**: không gia hạn được cert, phải tạo CA mới và cấp lại toàn bộ cert + import CA mới lên máy user.
> - **Restore DB**: dữ liệu sau thời điểm backup bị ghi đè.
 
## Reference
 
- [Docker - Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker - Packet filtering and firewalls (DOCKER-USER)](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Docker - daemon.json: bip, default-address-pools, userland-proxy](https://docs.docker.com/reference/cli/dockerd/#daemon-configuration-file)
- [Docker Compose - networks, ipam](https://docs.docker.com/reference/compose-file/networks/)
- [keepalived - configuration synopsis (vrrp_instance, vrrp_script, unicast_peer, nopreempt)](https://keepalived.readthedocs.io/en/latest/configuration_synopsis.html)
- [HAProxy 2.8 - Configuration manual (monitor-uri, send-proxy-v2, named defaults)](https://docs.haproxy.org/2.8/configuration.html)
- [Docker - Live restore](https://docs.docker.com/engine/daemon/live-restore/)
- [PostgreSQL 18 - Log-Shipping Standby Servers](https://www.postgresql.org/docs/18/warm-standby.html)
- [PostgreSQL 18 - Hot Standby, query conflicts](https://www.postgresql.org/docs/18/hot-standby.html)
- [PostgreSQL 18 - pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html) / [pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html)
- [OpenBao - PostgreSQL storage backend](https://openbao.org/docs/configuration/storage/postgresql/)
- [OpenBao - Static seal](https://openbao.org/docs/configuration/seal/static/)
- [HAProxy 2.8 - Management guide](https://docs.haproxy.org/2.8/management.html)
- [Warpgate - Running a cluster](https://warpgate.null.page/clustering/)
- [Warpgate - Session recordings](https://warpgate.null.page/recordings/)
- [Warpgate - Secret backends](https://warpgate.null.page/secret-backends/)
 