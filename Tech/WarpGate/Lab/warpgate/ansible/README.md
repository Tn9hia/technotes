# Ansible triển khai SMGMT PAM (Warpgate whitelabel) trên 4 VM /32

Tự động hoá phần cài đặt trong `../runbook.md`, bản rút gọn:
- 3 role: `postgresql`, `openbao`, `smgmt`.
- PostgreSQL dựng **2 giai đoạn**: primary trước, standby thêm sau.
- **VIP chỉ cho OpenBao** (HAProxy container + keepalived trên 2 controller). User vào **thẳng** smgmt trên edge, không có LB phía edge.
- Dùng bộ cert wildcard có sẵn. Không có backup S3.

| Node | IP /32 | Giai đoạn 1 | Giai đoạn 2 |
| --- | --- | --- | --- |
| `smgmt-controller-01` | `172.29.10.81` | PG **primary**, OpenBao, HAProxy + keepalived | (không đổi) |
| `smgmt-controller-02` | `172.29.10.82` | OpenBao, HAProxy + keepalived | + PG **standby** |
| **VIP OpenBao** | `172.29.10.83` | `smgmt-bao.<domain>:8200` → OpenBao 2 node | |
| `smgmt-edge-01` | `172.29.10.84` | smgmt (chạy `unattended-setup`) | |
| `smgmt-edge-02` | `172.29.10.85` | smgmt (copy data dir từ edge-01) | |

```mermaid
flowchart TD
    U[User] -- "https :8888, ssh :2222 ... (vào thẳng)" --> E["smgmt-edge-01 / 02"]
    E -- "DB smgmt :5432 (FQDN primary)" --> C1["smgmt-controller-01<br/>PG primary + OpenBao"]
    E -- "https://smgmt-bao.&lt;domain&gt;:8200" --> VC["VIP 172.29.10.83<br/>HAProxy (container) + keepalived"]
    VC -- ":8200 node còn sống" --> C1 & C2["smgmt-controller-02<br/>OpenBao (+ PG standby ở giai đoạn 2)"]
    C2 -- "OpenBao storage" --> C1
    C2 -. "streaming replication (giai đoạn 2)" .-> C1
```

## Cấu trúc

```text
ansible/
├── ansible.cfg / requirements.yml / site.yml
├── files/tls/                       # Bộ cert wildcard: tls.crt (fullchain), tls.key, ca.crt
├── inventory/
│   ├── hosts.yml                    # 4 VM; controllers[0] = primary, edges[0] = bootstrap
│   ├── host_vars/smgmt-controller-02.yml   # pg_standby_enabled: false/true (giai đoạn 1/2)
│   └── group_vars/all/
│       ├── main.yml                 # domain, VIP, IP, image, DB ...
│       └── vault.yml.example        # Mẫu secret -> vault.yml (ansible-vault)
├── tasks/
│   ├── tls_check.yml                # Kiểm tra đủ 3 file cert trước khi chạy
│   └── base.yml                     # hostname, /etc/hosts, netplan /32, NTP/DNS, data disk, Docker
├── handlers/base.yml
├── templates/base/                  # netplan.yaml.j2, daemon.json.j2
└── roles/
    ├── postgresql/                  # primary; standby clone khi pg_standby_enabled = true
    ├── openbao/                     # OpenBao + HAProxy (container) + keepalived (systemd) cho VIP
    └── smgmt/                       # unattended-setup, copy data dir, chỉnh smgmt.yaml, start
```

Trên VM:

```text
/opt/docker-compose/
├── pki/ca.crt
├── postgresql/   docker-compose.yml, .env, conf/, tls/, data/           (controller)
├── openbao/      docker-compose.yml (openbao + haproxy), .env, config/, tls/, secrets/, logs/,
│                 haproxy/haproxy.cfg, haproxy-run/admin.sock          (controller)
└── smgmt/        docker-compose.yml, .env, tls/, data/                  (edge)
/etc/keepalived/keepalived.conf                                          (controller, systemd)
```

## Cert wildcard và tên miền

Cert wildcard `*.<domain>` không có IP SAN, nên **mọi kết nối TLS đều đi bằng tên**:

| Tên | Trỏ về | Dùng cho |
| --- | --- | --- |
| `smgmt-controller-01.<domain>` | `172.29.10.81` | Replication, OpenBao storage, smgmt → DB (`sslmode=verify-full`) |
| `smgmt-bao.<domain>` | VIP `172.29.10.83` | smgmt → OpenBao, HAProxy health check verify cert |
| `smgmt-pam.<domain>` | IP edge (DNS) | User truy cập smgmt (`external_host`) |
| `smgmt-edge-0x.<domain>` | IP từng edge | Truy cập thẳng 1 edge cụ thể |

Playbook ghi tên node + `smgmt-bao` vào `/etc/hosts` của 4 VM và `extra_hosts` của container (container không đọc `/etc/hosts` host). Phía user thì cần DNS: `smgmt-pam.<domain>` trỏ về IP edge-01 (hoặc round-robin cả 2 edge).

## Chạy

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml

# Cert wildcard
cp /path/to/fullchain.pem files/tls/tls.crt
cp /path/to/privkey.pem   files/tls/tls.key
cp /path/to/root-ca.pem   files/tls/ca.crt
ansible-vault encrypt files/tls/tls.key

# Secret
cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
vi inventory/group_vars/all/vault.yml          # password: `openssl rand -hex 24`, VRRP: `openssl rand -hex 4`
ansible-vault encrypt inventory/group_vars/all/vault.yml

ansible all -m ping --ask-vault-pass
```

### Giai đoạn 1: PostgreSQL 1 node + OpenBao + smgmt

`inventory/host_vars/smgmt-controller-02.yml` để `pg_standby_enabled: false` (mặc định):

```bash
ansible-playbook site.yml --ask-vault-pass
```

- Controller-01: PostgreSQL primary, OpenBao (init 1 lần), HAProxy + keepalived.
- Controller-02: OpenBao, HAProxy + keepalived. Role `postgresql` bỏ qua node này. OpenBao node 02 vẫn chạy bình thường vì storage luôn là primary.
- Edge: smgmt.

> [!WARNING]
> Giai đoạn 1 dữ liệu chỉ có 1 bản. Trước khi dùng thật, chạy `pg_dump` tay 1 lần và cất kèm static seal key OpenBao + `SMGMT_ENCRYPTION_KEY`.

### Giai đoạn 2: thêm PostgreSQL standby trên controller-02

Đổi `pg_standby_enabled: true` trong `inventory/host_vars/smgmt-controller-02.yml`, rồi:

```bash
ansible-playbook site.yml --ask-vault-pass --tags postgresql --limit controllers
```

- Không downtime: primary không restart, smgmt/OpenBao không phải sửa gì.
- `pg_basebackup` clone từ primary đang chạy, **tự tạo replication slot đúng lúc clone** (`-C`). Không tạo slot từ giai đoạn 1, để slot không giữ WAL trên primary trong lúc chưa có standby.
- Clone vào `<PGDATA>.clone`, tạo `standby.signal`, rồi mới đổi tên thành PGDATA. Nhờ vậy không bao giờ có data dir thiếu `standby.signal` (node lên như primary thứ 2).
- Playbook kiểm tra `pg_stat_replication` trên primary phải `streaming`.
- Chỉ clone khi PGDATA chưa có (`PG_VERSION`). **Clone lại** (standby hỏng/lệch) làm tay theo runbook. Ansible không tự xoá data. Nếu còn sót `<PGDATA>.clone` từ lần lỗi trước, playbook dừng và báo để bạn kiểm tra, xoá tay.

### Chạy từng phần

```bash
ansible-playbook site.yml --ask-vault-pass --tags base
ansible-playbook site.yml --ask-vault-pass --tags postgresql
ansible-playbook site.yml --ask-vault-pass --tags openbao     # gồm HAProxy + keepalived
ansible-playbook site.yml --ask-vault-pass --tags smgmt
```

Chạy lại nhiều lần được: DB/role chỉ tạo khi chưa có, OpenBao chỉ init 1 lần, `unattended-setup` chỉ chạy khi edge-01 chưa có `smgmt.yaml`.

## VIP OpenBao (trong role `openbao`)

- **HAProxy**: container `smgmt-haproxy` (image `haproxy:2.8`), cùng compose project với OpenBao, `network_mode: host`. Bind `VIP:8200`, chuyển TCP thẳng (TLS end-to-end) sang OpenBao 2 node. Health check `/v1/sys/health?standbyok=true`, verify cert theo tên `smgmt-bao.<domain>`. Ansible kiểm tra config bằng `haproxy -c` trong image trước khi ghi. Đổi config thì reload bằng `docker kill -s HUP` (mount cả thư mục config nên HAProxy thấy file mới).
- **keepalived**: cài bằng apt, chạy systemd trên host. VRRP unicast, `state BACKUP` + `nopreempt`, controller-01 priority 100, controller-02 priority 90. Track `http://127.0.0.1:8404/healthz` của HAProxy.
- `net.ipv4.ip_nonlocal_bind = 1` để HAProxy node BACKUP vẫn bind được VIP.
- Cuối role, playbook kiểm tra VIP nằm trên **đúng 1** controller và gọi được `https://smgmt-bao.<domain>:8200` qua VIP.
- AppRole của smgmt bind CIDR theo nguồn HAProxy: `172.29.10.81-82/32` và gateway bridge `10.250.81.1`, `10.250.82.1`.

## smgmt (edge)

- User vào thẳng `https://smgmt-pam.<domain>:8888` (Web UI), SSH `-p 2222`, MySQL `33306`, PostgreSQL `55432`, K8s `8443`, RDP `3389`.
- Không có proxy phía trước nên `smgmt.yaml` để `proxy_protocol: false` và `trust_x_forwarded_headers: false`.
- Mất edge-01 thì user phải đổi sang edge-02 (DNS hoặc vào `smgmt-edge-02.<domain>:8888`). Không có failover tự động phía edge.

## File sinh ra trên control node (KHÔNG commit)

| File | Nội dung | Việc cần làm |
| --- | --- | --- |
| `.credentials/openbao-init.json` | 5 recovery key + root token | Chuyển vào kho secret, xoá file. Lần sau cần cấu hình lại thì truyền `-e bao_root_token=...` |
| `.credentials/openbao-approle-smgmt.json` | `role_id` + `secret_id` cho smgmt | Nhập vào UI smgmt |

## Bước thủ công sau khi chạy

1. DNS: `smgmt-pam.<domain>` → IP edge. Nếu admin cần gọi OpenBao từ máy mình thì thêm `smgmt-bao.<domain>` → `172.29.10.83`.
2. Admin UI `https://smgmt-pam.<domain>:8888/`, đăng nhập `admin` / `vault_smgmt_admin_password`:
   - Bật OTP cho admin; cấu hình session recording.
   - `Config > Secret backends` → OpenBao: URL `https://smgmt-bao.<domain>:8200`, AppRole lấy từ `.credentials/openbao-approle-smgmt.json`, prefix `smgmt/`.
3. Target SSH: playbook in ra `smgmt client-keys` ở cuối role smgmt. Import vào `authorized_keys` của target với `from="172.29.10.84,172.29.10.85"`.
4. Kiểm tra `SMGMT_ENCRYPTION_KEY` có hiệu lực (runbook mục "Tài khoản admin và recording").
5. Revoke root token OpenBao khi không cần cấu hình nữa.

## Kiểm tra nhanh

```bash
# VIP OpenBao: đúng 1 controller có 172.29.10.83
ansible controllers -b -m shell -a "ip -4 -o addr show dev ens33 | grep '172\.29\.10\.83/' || true"
# OpenBao: Sealed false, 1 active + 1 standby
ansible controllers -b -m shell -a "docker exec smgmt-openbao bao status | grep -E 'Sealed|HA Mode'"
# Backend HAProxy: 2 server UP (op_state=2)
ansible controllers -b -m shell -a "echo 'show servers state' | socat stdio /opt/docker-compose/openbao/haproxy-run/admin.sock | awk 'NR>2 {print \$2, \$4, \"op_state=\" \$6}'"
# Replication (giai đoạn 2, trên controller-01): client_addr = 172.29.10.82, state = streaming
ansible smgmt-controller-01 -b -m command -a "docker exec -u postgres smgmt-postgres psql -XAtc 'select client_addr,state from pg_stat_replication'"
# smgmt healthy
ansible edges -b -m command -a "docker ps --filter name=smgmt-warpgate --format '{{ '{{' }}.Status{{ '}}' }}'"
```

## Khác với runbook

- **Cert**: dùng bộ cert wildcard của domain thay cho Internal CA tự ký; mọi kết nối TLS đi bằng tên, có `extra_hosts` trong container.
- **Không có VIP edge / HAProxy edge**: user vào thẳng smgmt, không có PROXY protocol.
- **VIP controller chỉ cho OpenBao**: smgmt gọi PostgreSQL thẳng `smgmt-controller-01.<domain>:5432`. `pg_hba` cho phép DB `smgmt` từ IP 2 edge.
- **PostgreSQL 2 giai đoạn**, replication slot tạo lúc clone thay vì lúc dựng primary.
- **Không có backup** PostgreSQL lên S3.
- **Audit log OpenBao khai trong `openbao.hcl`** (stanza `audit "file"`). OpenBao 2.x tắt tạo audit device qua API mặc định (`unsafe_allow_api_audit_creation = false`), nên lệnh `bao audit enable` trong runbook sẽ bị từ chối.
- Config PostgreSQL và HAProxy mount **cả thư mục**, không mount từng file. File do Ansible ghi có inode mới, nếu mount từng file thì container vẫn thấy bản cũ và reload vô tác dụng.
- Không cấu hình router `smgmt-frr`: router phải có sẵn host route `/32` tới 4 VM và VIP `172.29.10.83`.

## Lưu ý

- **Netplan**: nếu VM đã có file netplan khác cấu hình `ens33` (vd `50-cloud-init.yaml`), khai `net_remove_files`. VM đã có IP /32 đúng thì đặt `net_manage: false`.
- **Static seal key** chỉ ghi khi file chưa tồn tại (cố ý: đổi key trên cụm đang chạy = mất dữ liệu OpenBao).
- **Đổi cert** (gia hạn): thay file trong `files/tls/` rồi chạy lại cả playbook. Các role copy cert mới và restart/reload service.
- **Peer address cluster của smgmt**: vẫn phải kiểm tra như mục "Kiểm tra peer address của cluster" trong runbook.
- **Split-brain VRRP**: nếu 2 controller cùng giữ VIP, task kiểm tra cuối role `openbao` sẽ fail. Kiểm tra VRRP unicast (IP protocol 112) giữa 2 node.
