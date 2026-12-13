# lab-03 — mTLS Certificate Pre-Authentication cho authentik Community Edition qua nginx + Expression Policy

Tags: #authentik #mtls #ejbca #pki #nginx #lab #ce
Last updated: 2026-12-13
Related: [[lab-02-authentik-saml-idp-horizon]], [[lab-01-authentik-ad-ldap-source]], [[iam--authentication]], [[pki--revocation-crl-ocsp]], [[ejbca--publishers-services-crl-ocsp]]

- **Bối cảnh và vấn đề**: authentik (docker) hiện chỉ xác thực bằng password (LDAP, lab-01) + MFA TOTP (lab-02). Lab-02 (§0, §9) từng ghi nhận Certificate/PIV authentication **fail vì mTLS Stage là tính năng Enterprise-only** trên authentik CE — và bản đang chạy thực tế **là Community Edition**, không có license Enterprise. authentik CE **không có bất kỳ stage built-in nào đọc được client certificate**.
- **Cách giải quyết**: Dùng **toàn bộ component có sẵn trong authentik CE** (không cần license) để tự dựng cơ chế tương đương: thêm service **nginx** làm điểm kết thúc TLS, verify client cert (chain + CRL từ EJBCA), trích CN ra thành 1 HTTP header thường; rồi viết **2 Expression Policy** (Python, chạy ngay trong authentik, không cần Enterprise) gắn vào đúng 3 stage binding đã có sẵn từ lab-01/lab-02 (Identification, Password, MFA) để: nếu header hợp lệ và khớp user → tự set `pending_user` và **skip** luôn 3 stage đó; nếu không → các stage chạy bình thường như cũ.
- **Kết quả sau khi hoàn thành**: User có cert hợp lệ (chưa bị EJBCA revoke) → vào thẳng authentik, không cần nhập gì. User không có cert / cert sai CA / cert đã revoke / CN không khớp user nào → rơi về đúng luồng cũ (username/password LDAP + TOTP). **Không tốn license Enterprise.**

> [!NOTE]
> Bài này **thay thế hoàn toàn** cách tiếp cận "Mutual TLS Stage (Enterprise)" đã viết nhầm ở bản trước — giữ lại nhưng không dùng nếu sau này công ty mua Enterprise license (xem §8). EJBCA, cert người dùng, docker-compose authentik nền tảng **đã có sẵn**, lab chỉ viết phần tích hợp.
>
> **4 quyết định quan trọng đã chốt cho lab này:**
>
> | Quyết định | Chốt | Vì sao |
> |---|---|---|
> | Cơ chế đọc cert phía authentik | **Expression Policy tự viết** (Python), không phải stage built-in nào | CE không có stage nào đọc client cert. Expression Policy là tính năng CE đầy đủ, có quyền truy cập `request.http_request` (Django request, đọc được header) và `context["flow_plan"].context` (ghi được `pending_user`) — đủ để tự làm tương đương. Đã verify qua docs chính thức (`customize/policies/types/expression/reference`), không đoán. |
> | Revocation (CRL) check | Vẫn ở **nginx**, không ở authentik | Dù CE hay Enterprise, authentik **không có** cơ chế check CRL built-in nào cho client cert — ở CE ta tự viết 100% logic nên càng phải tự chịu trách nhiệm khoản này ở nginx (`ssl_crl`), y hệt lý do ở bản trước. |
> | Bảo vệ header khỏi bị giả mạo | **Bắt buộc** khoá cứng không cho request đi thẳng vào authentik, bỏ qua nginx — **không có safety net nào khác** | Enterprise stage có cơ chế `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` chỉ tin header cert nếu đến từ IP tin cậy. Header tự đặt tên (`X-SSL-Client-CN`) của ta **không nằm trong danh sách đó** — authentik sẽ tin bất kỳ ai gửi header này nếu request chạm được thẳng vào container. Policy ở §4 Bước 5 có thêm 1 lớp kiểm tra `REMOTE_ADDR` cho chắc, nhưng lớp phòng vệ chính vẫn là network isolation (Bước 1). |
> | Cert → user mapping | **Common Name (CN) trong Subject DN → username** | nginx vanilla đọc được Subject DN qua `$ssl_client_s_dn` nhưng **không tự tách được SAN** (email, UPN) nếu không cài thêm njs/Lua. Nếu EJBCA End Entity Profile đặt định danh người dùng (email/UPN) trong SAN thay vì CN, cần đổi hướng này — xem gotcha ở §6. |

---

## 1. Prerequisites

- **Hạ tầng**: authentik đang chạy bằng docker compose, Community Edition, host `auth-02.lab.internal` (theo lab-01/lab-02). **Không cần license Enterprise** cho lab này.
- **Máy chủ**: cùng VM đang chạy container authentik (thêm service `nginx` vào cùng `docker-compose.yml`, không dựng VM riêng).
- **Tài khoản và quyền**: quyền admin authentik (tạo Policy + sửa Stage Bindings — đều là tính năng CE, menu **Customize > Policies**); quyền export CA chain (root + issuing CA) và CRL hiện hành từ EJBCA — xem lại [[ejbca--publishers-services-crl-ocsp]] nếu cần nhớ cách EJBCA publish CRL.
- **Mạng**: port 443/tcp mở từ client đến `auth-02.lab.internal` (nginx). Port nội bộ container authentik (9000/9443) **không** được publish ra ngoài sau lab này (Bước 1) — đây là điều kiện bắt buộc, không phải tuỳ chọn, vì lý do bảo mật ở bảng quyết định trên.
- **Kiến thức nền**: đã làm lab-01 (LDAP password backend, stage Password) và lab-02 (MFA TOTP, stage Authenticator Validation, cách bind stage/policy vào flow) — lab này **chỉ gắn thêm Policy vào 3 stage binding đã tồn tại sẵn**, không tạo stage mới, không tạo flow mới.

> [!WARNING]
> Bước 1 (khoá port) và Bước 6 (gắn policy vào `default-authentication-flow`) ảnh hưởng **toàn bộ** user đang login vào authentik, không riêng user dùng cert. Nên làm ngoài giờ cao điểm. Downtime dự kiến: vài chục giây mỗi lần `docker compose up -d` / restart nginx.

## 2. Thông tin Planning liên quan

| Thành phần | Giá trị | Ghi chú |
|---|---|---|
| authentik host | `auth-02.lab.internal` | Giữ nguyên từ lab-01/lab-02 |
| Service nginx mới | `nginx` (trong `docker-compose.yml` của authentik) | Container mới, map port 443 ra host |
| EJBCA host | `<ejbca-xx.lab.internal>` | Placeholder — điền đúng host/URL EJBCA nội bộ |
| CA chain cho nginx | `./nginx/certs/ejbca-ca-chain.pem` | Gộp root CA + issuing CA (PEM), đúng thứ tự chain |
| CRL cho nginx | `./nginx/certs/ejbca.crl` | PEM; nhiều CA trung gian thì nối CRL từng CA vào 1 file đúng thứ tự |
| Server cert cho nginx (TLS listener) | `./nginx/certs/server.crt` + `server.key` | Cert TLS của chính nginx cho client — khác CA chain dùng để verify client, dễ nhầm 2 vai trò |
| Header forward CN | `X-SSL-Client-CN` | Tên tự đặt — **không** trùng tên header enterprise (`SSL-Client-Cert`), tránh nhầm lẫn 2 cơ chế |
| Header verify (chỉ để log) | `X-SSL-Client-Verify` | Không dùng để quyết định auth trong policy — quyết định đã nằm trong việc CN có rỗng hay không ở tầng nginx |
| Docker network subnet nginx↔authentik | `<vd 172.20.0.0/16, lấy từ `docker network inspect`>` | Dùng để policy §4 Bước 5 tự kiểm tra `REMOTE_ADDR` — lớp phòng vệ bổ sung, không phải cơ chế authentik cấp sẵn |
| Policy 1 | `policy-mtls-identify` | Gắn vào binding của **Identification stage** |
| Policy 2 | `policy-skip-if-mtls` | Gắn vào binding của **Password stage** (lab-01) và **MFA Authenticator Validation stage** (lab-02) |
| Cert attribute dùng để map | Common Name (CN), Subject DN | Phải khớp đúng field `username` của user trong authentik (sync từ AD ở lab-01) |

## 3. Diagram

```mermaid
flowchart TD
    Client[Client có/không có cert]
    EJBCA[EJBCA<br/>CA chain + CRL]
    Nginx["nginx (docker, mTLS terminate)<br/>auth-02.lab.internal:443"]
    AK["authentik server container<br/>chỉ nghe nội bộ, không publish port"]
    P1["Expression Policy: policy-mtls-identify<br/>(gắn vào Identification stage)"]
    P2["Expression Policy: policy-skip-if-mtls<br/>(gắn vào Password + MFA stage)"]
    UL["User Login stage (có sẵn, cuối default-authentication-flow)"]

    EJBCA -- "0. export CA chain + CRL định kỳ" --> Nginx
    Client -- "1. TLS handshake, nginx hỏi cert (optional)" --> Nginx
    Nginx -- "2. verify chain + CRL, set $ssl_client_verify" --> Nginx
    Nginx -- "3. forward X-SSL-Client-CN = CN (nếu SUCCESS) hoặc rỗng" --> AK
    AK -- "4. Identification stage chạy -> policy-mtls-identify" --> P1
    P1 -- "5a. CN khớp user -> set pending_user, trả False (skip Identification)" --> P2
    P1 -- "5b. không cert/không khớp -> trả True (Identification chạy bình thường)" --> AK
    P2 -- "6a. mtls_authenticated=True -> trả False (skip Password + MFA)" --> UL
    P2 -- "6b. không có cờ mtls -> trả True (Password + MFA chạy như lab-01/lab-02)" --> UL
    UL --> Client
```

```mermaid
sequenceDiagram
    participant U as User
    participant N as nginx (auth-02)
    participant AK as authentik server
    participant DC as dc-02 (AD, lab-01)

    U->>N: TLS ClientHello (có hoặc không kèm cert)
    N->>N: ssl_verify_client optional + ssl_crl check
    alt Cert hợp lệ, chưa revoke
        N->>AK: Header X-SSL-Client-CN = CN
        AK->>AK: policy-mtls-identify: ak_user_by(username=CN) tìm thấy user
        AK->>AK: set pending_user + mtls_authenticated=True, skip Identification
        AK->>AK: policy-skip-if-mtls: mtls_authenticated=True -> skip Password + MFA
        AK-->>U: User Login stage chạy thẳng -> login thành công
    else Không cert / cert revoked / sai CA / CN không khớp user nào
        N->>AK: Header X-SSL-Client-CN rỗng (hoặc không match)
        AK->>U: policy trả True -> Identification + Password hiện bình thường
        U->>AK: username/password
        AK->>DC: Bind LDAP (lab-01)
        AK->>U: Yêu cầu TOTP (lab-02)
        AK-->>U: Login thành công theo luồng cũ
    end
```

---

## 4. Installation

### Bước 1 - Khoá đường vào trực tiếp của authentik, chỉ cho nginx là cổng duy nhất

Đây là bước nền tảng quan trọng nhất của toàn bộ lab: vì header `X-SSL-Client-CN` là header tự đặt, authentik **không có cơ chế built-in nào** để chỉ tin header này khi đến từ nginx — an toàn của cả hệ thống phụ thuộc 100% vào việc **không ai gửi request thẳng tới authentik mà bỏ qua nginx được**.

- Mở `docker-compose.yml` hiện tại của authentik, tìm service `server`, **xoá phần `ports:`** đang publish 9000/9443 ra host:

```yaml
services:
  server:
    image: ghcr.io/goauthentik/server:2026.x
    # ports:              # <-- xoá hoặc comment toàn bộ mapping cũ, ví dụ "9000:9000", "9443:9443"
    #   - "9000:9000"
    #   - "9443:9443"
    networks:
      - internal           # giữ nguyên network nội bộ hiện có để nginx vẫn gọi được qua tên service
```

> [!WARNING]
> Nếu xoá `ports:` mà chưa có service nào khác expose ra ngoài, bạn sẽ **mất hoàn toàn quyền truy cập authentik** qua web cho tới khi nginx (Bước 3) chạy xong. Chỉ apply thay đổi này **cùng lúc** với khi đã có sẵn file cấu hình nginx ở Bước 3, không áp dụng riêng lẻ.

- Tạm giữ `ports:` lại (comment như trên) để không bị lock out, chỉ apply thật ở cuối Bước 3.

### Bước 2 - Chuẩn bị CA chain + CRL từ EJBCA cho nginx

- Tạo thư mục chứa cert cho nginx cạnh `docker-compose.yml`:

```bash
mkdir -p ./nginx/certs
```

- Export CA chain (root + issuing CA) từ EJBCA — nếu dùng Public Web, theo mẫu URL (điền đúng Issuer DN của CA dùng để ký cert người dùng):

```bash
curl -s "https://<ejbca-xx.lab.internal>:8442/ejbca/publicweb/webdist/certdist?cmd=cachain&issuer=<CN=Issuing+CA,O=...,C=VN>" \
  -o ./nginx/certs/ejbca-ca-chain.pem
```

> [!TODO] Cần xác nhận: endpoint/Issuer DN thật của EJBCA nội bộ bạn — mẫu trên theo Public Web mặc định của EJBCA, nếu môi trường disable Public Web hoặc dùng Peer/RA riêng, lấy CA chain qua Admin Web (**Certification Authorities** > chọn CA > **Info** > download) hoặc CLI `ejbca.sh ca getcacert` thay thế.

- Export CRL hiện hành (của từng CA trong chain, nối vào 1 file theo đúng thứ tự mà `ssl_crl` yêu cầu):

```bash
curl -s "https://<ejbca-xx.lab.internal>:8442/ejbca/publicweb/webdist/certdist?cmd=crl&issuer=<CN=Issuing+CA,O=...,C=VN>" \
  -o ./nginx/certs/ejbca.crl
```

- CRL có `nextUpdate` (hết hạn) — tạo script refresh định kỳ, ví dụ `./nginx/refresh-crl.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
CRL_URL="https://<ejbca-xx.lab.internal>:8442/ejbca/publicweb/webdist/certdist?cmd=crl&issuer=<CN=Issuing+CA,O=...,C=VN>"
curl -sf "$CRL_URL" -o /tmp/ejbca.crl.new
mv /tmp/ejbca.crl.new ./nginx/certs/ejbca.crl
docker compose exec nginx nginx -s reload   # reload, không restart -> không drop connection đang mở
```

- Đăng ký cron chạy trước thời điểm `nextUpdate` của CRL (ví dụ EJBCA cấu hình CRL period 24h thì refresh mỗi 6h để có buffer):

```bash
crontab -e
# thêm dòng:
0 */6 * * * /path/to/nginx/refresh-crl.sh >> /var/log/ejbca-crl-refresh.log 2>&1
```

> [!NOTE]
> EJBCA cũng hỗ trợ **Publisher** đẩy CRL ra filesystem tự động mỗi khi CRL mới được sinh (xem [[ejbca--publishers-services-crl-ocsp]]), tránh phải poll qua cron. Nếu đã có Publisher dạng này, trỏ volume nginx thẳng vào thư mục đó, cron chỉ cần gọi `nginx -s reload` định kỳ, bỏ qua bước `curl`.

- Kiểm tra kết quả bước này:

```bash
openssl crl -in ./nginx/certs/ejbca.crl -noout -text | grep -E "Next Update|Issuer"
openssl verify -CAfile ./nginx/certs/ejbca-ca-chain.pem ./nginx/certs/ejbca-ca-chain.pem
```

Kết quả mong đợi: `Next Update` còn hạn, lệnh `verify` không báo lỗi chain.

### Bước 3 - Cấu hình nginx: terminate mTLS, verify CRL, trích CN và forward qua header

- Thêm service `nginx` vào `docker-compose.yml`:

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    depends_on:
      - server
    ports:
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    networks:
      - internal
    restart: unless-stopped
```

- Tạo `./nginx/conf.d/authentik-mtls.conf`. Phần quan trọng nhất là khối `map` ở context `http` (ngoài `server`) để trích CN từ `$ssl_client_s_dn` **chỉ khi verify PASS**:

```nginx
# Trích Common Name từ Subject DN dạng "CN=jdoe,OU=...,O=...,C=VN"
# nginx vanilla không tự tách SAN (email/UPN) - nếu cert EJBCA đặt định danh trong SAN, xem gotcha §6
map $ssl_client_s_dn $ssl_client_s_dn_cn_raw {
    default "";
    "~CN=(?<CN>[^,]+)" $CN;
}

# Chỉ tin CN vừa trích khi verify thực sự SUCCESS (bao gồm cả check CRL).
# Revoked / sai CA / không mang cert -> rỗng -> authentik coi như "không có cert".
map $ssl_client_verify $mtls_cn {
    SUCCESS $ssl_client_s_dn_cn_raw;
    default "";
}

server {
    listen 443 ssl;
    server_name auth-02.lab.internal;

    # Cert TLS của nginx cho client (KHÁC với CA chain verify client ở dưới)
    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    # CA chain dùng để verify client certificate
    ssl_client_certificate /etc/nginx/certs/ejbca-ca-chain.pem;
    ssl_crl                /etc/nginx/certs/ejbca.crl;

    # optional: hỏi cert nhưng KHÔNG reject nếu thiếu -> giữ fallback password/OTP
    ssl_verify_client optional;

    location / {
        proxy_pass http://server:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Header tự đặt - đọc trong Expression Policy ở Bước 5
        proxy_set_header X-SSL-Client-CN     $mtls_cn;
        proxy_set_header X-SSL-Client-Verify $ssl_client_verify;   # chỉ để log/debug, không dùng để quyết định auth
    }
}
```

> [!NOTE]
> `proxy_set_header` luôn **ghi đè** giá trị header gốc của client bất kể client có tự gửi sẵn 1 header trùng tên hay không — vì `$mtls_cn` và `$ssl_client_verify` là biến nginx tự tính ra từ chính phiên TLS đang verify, client không thể tự set giá trị 2 biến này. Đây là lý do header tự đặt tên vẫn an toàn **miễn là** request bắt buộc phải đi qua chính nginx này (Bước 1).

- Áp dụng cả Bước 1 (xoá ports của `server`) và service `nginx` mới cùng lúc:

```bash
docker compose up -d
```

- Kiểm tra kết quả bước này — test không mang cert (phải vẫn connect được, không bị TLS alert):

```bash
curl -vk https://auth-02.lab.internal/if/flow/default-authentication-flow/ 2>&1 | grep -E "SSL connection|HTTP/"
```

Kết quả mong đợi: TLS handshake thành công, trả về trang login bình thường.

- Test có cert hợp lệ (thay đúng path cert/key test của 1 user) và xem CN được trích đúng chưa:

```bash
curl -vk --cert ./test-user.crt --key ./test-user.key https://auth-02.lab.internal/if/flow/default-authentication-flow/ 2>&1 | grep -E "SSL connection|HTTP/"
openssl x509 -in ./test-user.crt -noout -subject   # đối chiếu CN in ra với username thật trong authentik
```

### Bước 4 - Xác nhận network isolation + ghi lại subnet nội bộ nginx↔authentik

- Kiểm tra subnet docker network mà `nginx` dùng để gọi `server`:

```bash
docker network inspect <project>_internal | grep -A2 "\"Subnet\""
```

Ghi lại giá trị này (ví dụ `172.20.0.0/16`) — dùng trong policy ở Bước 5 như một lớp kiểm tra bổ sung.

> [!WARNING]
> Khác với Enterprise mTLS Stage (có cơ chế `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` chặn header lạ built-in), header `X-SSL-Client-CN` do ta tự đặt **không được authentik tự động bảo vệ theo IP nguồn**. Lớp phòng vệ chính vẫn là Bước 1 (không publish port authentik). Bước này chỉ thêm 1 lớp kiểm tra bổ sung bên trong chính policy (so khớp `REMOTE_ADDR`) — không thay thế được việc khoá port.

### Bước 5 - Tạo 2 Expression Policy

**Customize > Policies > Create > Expression Policy** *(tính năng CE đầy đủ, không cần license).*

**Policy 1 — `policy-mtls-identify`** (gắn vào Identification stage):

```python
# Chỉ tin header nếu request đến từ đúng subnet nội bộ nginx<->authentik (Bước 4)
# Lớp phòng vệ bổ sung - lớp chính vẫn là không publish port authentik ra ngoài (Bước 1)
from ipaddress import ip_address, ip_network

remote_addr = request.http_request.META.get("REMOTE_ADDR", "")
trusted_net = ip_network("172.20.0.0/16")   # thay bằng subnet thật ghi lại ở Bước 4
try:
    if ip_address(remote_addr) not in trusted_net:
        ak_logger.warning("mTLS: request không đến từ nginx, bỏ qua header", remote_addr=remote_addr)
        return True   # không tin -> để Identification stage chạy bình thường
except ValueError:
    return True

cn = request.http_request.headers.get("X-SSL-Client-CN", "").strip()
if not cn:
    return True   # không có cert -> Identification chạy bình thường

user = ak_user_by(username=cn)
if not user:
    ak_logger.info("mTLS: CN không khớp user nào, fallback password", cn=cn)
    return True   # fallback về nhập username/password - KHÔNG chặn cứng như Enterprise stage

# Khớp user -> set pending_user, đánh dấu đã auth bằng mTLS, SKIP chính Identification stage này
context["flow_plan"].context["pending_user"] = user
context["flow_plan"].context["mtls_authenticated"] = True
context["flow_plan"].context["auth_method"] = "mtls"
ak_logger.info("mTLS: login bằng cert thành công", username=user.username)
return False   # False = skip stage đang gắn policy này (Identification)
```

**Policy 2 — `policy-skip-if-mtls`** (gắn vào Password stage và MFA stage):

```python
# Nếu đã login bằng mTLS ở policy-mtls-identify thì skip stage đang gắn policy này (Password/MFA)
# Ngược lại chạy bình thường như lab-01/lab-02
return not context["flow_plan"].context.get("mtls_authenticated", False)
```

> [!WARNING]
> Với cả 2 policy, phải set **Failure Result = Passed** trong cấu hình binding (không để mặc định nếu mặc định là Failed). Lý do: "Passed" ở đây nghĩa là **stage vẫn chạy bình thường** (yêu cầu nhập password/MFA như cũ) nếu policy lỗi/exception — đây là hướng fail-safe đúng. Nếu lỡ để Failure Result khiến stage **bị skip** khi policy lỗi, 1 bug nhỏ trong code Python ở trên sẽ vô tình cho qua cả bước Password lẫn MFA mà không cần xác thực gì — một lỗ hổng bảo mật nghiêm trọng.

- Kiểm tra kết quả bước này: lưu cả 2 policy xong, vào lại **Customize > Policies**, thấy cả `policy-mtls-identify` và `policy-skip-if-mtls` trong danh sách, type `Expression Policy`, không báo lỗi syntax khi Save.

### Bước 6 - Gắn 2 policy vào 3 stage binding đã có sẵn

**Flows and Stages > Flows > `default-authentication-flow` > tab Stage Bindings.**

- Mở binding của **Identification stage** (đã có sẵn, order thường là 10) → **Bind policy** → chọn `policy-mtls-identify` → Policy engine mode `Any` (mặc định, chỉ có 1 policy) → **Failure Result = Passed**.
- Mở binding của **Password stage** (lab-01, order ~20) → **Bind policy** → chọn `policy-skip-if-mtls` → **Failure Result = Passed**.
- Mở binding của **MFA Authenticator Validation stage** (`mfa-validate`, lab-02, order ~25) → **Bind policy** → chọn `policy-skip-if-mtls` (cùng 1 policy, gắn vào 2 binding khác nhau) → **Failure Result = Passed**.

Không tạo stage mới, không đổi order — chỉ thêm policy vào 3 binding đang tồn tại từ lab-01/lab-02.

| Order | Stage | Policy gắn thêm | Nguồn |
|---|---|---|---|
| 10 | Identification | `policy-mtls-identify` | Mặc định + lab này |
| 20 | Password (LDAP) | `policy-skip-if-mtls` | lab-01 + lab này |
| 25 | MFA TOTP validate | `policy-skip-if-mtls` | lab-02 + lab này |
| (cuối flow) | User Login | *(không đổi)* | Mặc định — chạy với `pending_user` dù set bởi mTLS hay bởi Password+MFA như cũ |

- Kiểm tra kết quả bước này:

```text
Mở https://auth-02.lab.internal/if/flow/default-authentication-flow/ bằng browser KHÔNG có cert nào được cài
→ Vẫn hiện trang nhập username như cũ (policy-mtls-identify trả True vì không có header -> Identification không bị skip)
```

### Khai báo thông tin nhạy cảm

Không áp dụng — lab này không phát sinh secret/credential mới. CA chain và CRL là dữ liệu public theo bản chất PKI (không chứa private key), không cần mã hoá khi lưu trong repo/volume. Private key của server cert nginx (`server.key`) **phải** giữ quyền file `600`, không commit vào git nếu `docker-compose.yml` đang version control.

## 5. Kiểm tra kết quả

| Hạng mục cần kiểm tra | Cách kiểm tra | Kết quả đúng |
|---|---|---|
| Login bằng cert hợp lệ, chưa revoke, CN khớp username | Browser đã cài cert (hoặc YubiKey, xem [[YubiKey-mTLS-Chrome-Firefox-Ubuntu]]) truy cập `https://auth-02.lab.internal/if/flow/default-authentication-flow/` | Vào thẳng dashboard authentik, không hiện form nhập username/password/TOTP |
| Login không có cert | Browser/profile không có cert client nào, truy cập cùng URL | Hiện form Identification bình thường → login password LDAP + TOTP như lab-01/02 |
| Cert đã bị revoke (EJBCA đã thu hồi) | Dùng cert vừa revoke, truy cập cùng URL | **Không** login thẳng được — rơi về form password (do nginx: `$ssl_client_verify` = `FAILED:...` → header rỗng) |
| Cert ký bởi CA khác (không nằm trong CA chain đã import vào nginx) | `curl -k --cert wrong-ca.crt --key wrong-ca.key ...` | `$ssl_client_verify` = `FAILED:...` → header rỗng → fallback password, **không** báo lỗi |
| Cert hợp lệ, CA đúng, nhưng CN không khớp user nào trong authentik | Cert test issue cho 1 identity không tồn tại trong authentik | `ak_user_by` trả `None` → policy trả `True` → fallback password êm, **không** báo lỗi (khác hẳn hành vi "No user found" của Enterprise stage) |
| Policy có bug (ví dụ tạm đổi code policy-skip-if-mtls thành raise lỗi cố ý, chỉ để test) | Trigger exception trong policy | Password/MFA **vẫn hiện** (nhờ Failure Result = Passed) — không bị bypass |
| Events log | **Events > Logs** trên authentik sau khi login bằng cert | Thấy event login gắn `auth_method: mtls` — field này do chính policy set, không phải field có sẵn |

## 6. Troubleshooting

| Triệu chứng | Nguyên nhân | Cách xử lý |
|---|---|---|
| Cert đã revoke vẫn login thẳng được | Quên `ssl_crl` ở nginx, hoặc CRL đã hết hạn (`nextUpdate` qua) mà cron refresh chưa chạy/lỗi | `openssl crl -in ejbca.crl -noout -text \| grep "Next Update"`; xem log `/var/log/ejbca-crl-refresh.log` |
| Có cert hợp lệ, CN đúng, nhưng vẫn rơi về trang password | `request.http_request.headers.get("X-SSL-Client-CN")` không đọc được giá trị — thường do **dùng `.META.get("HTTP_X_SSL_CLIENT_CN")`** (viết sai format, phải gạch dưới + viết hoa đúng chuẩn WSGI) thay vì `.headers.get("X-SSL-Client-CN")`, hoặc nginx chưa reload sau khi sửa conf | Dùng `request.http_request.headers.get(...)` (case-insensitive, không cần lo format `HTTP_`), test lại bằng `curl -v` xem header có vào tới authentik không |
| Policy báo lỗi "REMOTE_ADDR not in trusted_net" dù chắc chắn request đi qua nginx | Subnet ghi ở Bước 4 sai, hoặc có thêm 1 lớp proxy khác trước nginx (vd cloud LB) làm `REMOTE_ADDR` thực tế là IP của lớp đó chứ không phải nginx | `docker network inspect` lại đúng tên network; nếu có LB phía trước nginx, đổi `trusted_net` thành dải IP của chính container nginx trong docker network, không phải IP client |
| EJBCA cert có CN khác hẳn username AD | EJBCA End Entity Profile đặt CN theo tên đầy đủ (vd `"Nguyen Van A"`) thay vì username/sAMAccountName | Sửa End Entity Profile trong EJBCA để CN = username, hoặc đổi policy sang parse field khác (vd `OU`) nếu EJBCA đặt username ở đó |
| Cert có username trong SAN (email/UPN) thay vì CN | nginx vanilla không đọc được SAN qua biến built-in | Cần thêm module `njs` (`ngx_http_js_module`) hoặc chuyển sang OpenResty/Lua để parse SAN rồi set header tương tự `$mtls_cn` — ngoài phạm vi lab này, nhưng là hướng mở rộng rõ ràng nếu cần |
| Mất quyền truy cập authentik hoàn toàn sau Bước 1 | Áp dụng xoá `ports:` của `server` trước khi nginx chạy ổn | Tạm thêm lại `ports: ["9000:9000"]` vào `server`, `docker compose up -d server`, sửa lại nginx cho đúng rồi mới xoá port lần 2 |
| Login bằng password vẫn yêu cầu TOTP dù đã login bằng cert trước đó (session cũ) | `mtls_authenticated` chỉ tồn tại trong flow context của lần chạy flow hiện tại, không phải thuộc tính user lâu dài | Đúng hành vi thiết kế — mỗi lần bắt đầu flow mới (session mới/logout) đều phải qua lại policy từ đầu, không có gì sai |

## 7. Rollback

- Gỡ policy khỏi 3 binding (ngược Bước 6): **Flows and Stages > `default-authentication-flow` > Stage Bindings** → mở từng binding (Identification, Password, MFA) → xoá policy đã gắn. Flow chạy lại y hệt trước lab này ngay lập tức, không cần restart gì.
- Xoá 2 Expression Policy (ngược Bước 5): **Customize > Policies** → xoá `policy-mtls-identify` và `policy-skip-if-mtls`.
- Dừng và gỡ service nginx (ngược Bước 3):

```bash
docker compose stop nginx
docker compose rm -f nginx
```

- Trả lại `ports:` publish trực tiếp cho `server` trong `docker-compose.yml` (ngược Bước 1) nếu cần truy cập lại trong lúc chưa dựng nginx khác:

```bash
docker compose up -d server
```

> [!CAUTION]
> Không có bước nào trong lab này đụng đến dữ liệu user hoặc EJBCA — toàn bộ rollback chỉ là cấu hình authentik + docker compose, **không có thao tác nào không thể hoàn tác**.

## 8. Việc chưa làm trong lab này (mở rộng sau)

- **Nếu sau này mua Enterprise license**: nên cân nhắc migrate sang **Mutual TLS Stage** chính thức thay vì giữ 2 Expression Policy tự viết — lý do: Enterprise stage có cơ chế `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` bảo vệ header built-in (không phải tự check `REMOTE_ADDR` trong Python như ở đây), hỗ trợ sẵn nhiều kiểu certificate attribute (subject/CN/email) không cần nginx tự parse, và không phụ thuộc vào 2 đoạn code Python tự maintain. Lưu ý mang theo: authentik vẫn **không** tự check CRL dù là Enterprise — nginx vẫn phải giữ nguyên vai trò đó.
- Parse SAN (email/UPN) ở tầng nginx bằng njs/Lua thay vì chỉ CN trong Subject DN (xem Troubleshooting).
- OCSP real-time thay vì CRL tĩnh refresh theo cron — nginx chỉ hỗ trợ `ssl_crl` tĩnh cho client certificate.
- Giới hạn mTLS chỉ cho 1 nhóm user/app cụ thể — hiện áp dụng cho **mọi** login qua `default-authentication-flow`. Muốn giới hạn, clone flow riêng và gán Authentication flow riêng cho Application cụ thể (giống lab-02 §3.3 đã làm cho MFA).

## Reference

- Expression Policy — execution environment, biến `request`, `context["flow_plan"]`: https://docs.goauthentik.io/customize/policies/types/expression/reference/
- Expression Policy — tổng quan, ví dụ skip stage: https://docs.goauthentik.io/customize/policies/types/expression/
- Quản lý flow context key (`context["flow_plan"].context`): https://docs.goauthentik.io/customize/policies/types/expression/managing_flow_context_keys/
- Policy bindings & evaluation (stage binding = "whether a stage runs", Failure Result): https://docs.goauthentik.io/customize/policies/bindings/
- Identification Stage: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/identification/
- User Login Stage: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/user_login/
- nginx `ssl_verify_client`, `ssl_client_certificate`, `ssl_crl`, `$ssl_client_s_dn`, `$ssl_client_verify`: https://nginx.org/en/docs/http/ngx_http_ssl_module.html
- (Tham khảo, không dùng trong lab này) Mutual TLS Stage Enterprise — để biết hướng migrate nếu mua license sau này: https://docs.goauthentik.io/add-secure-apps/flows-stages/stages/mtls/
- [[lab-01-authentik-ad-ldap-source]] — password backend LDAP đang giữ nguyên làm fallback
- [[lab-02-authentik-saml-idp-horizon]] — nơi đã ghi nhận giới hạn mTLS Enterprise-only lần đầu, và MFA TOTP đang giữ nguyên làm fallback
- [[ejbca--publishers-services-crl-ocsp]] — cách EJBCA publish CRL, dùng cho Bước 2
- [[pki--revocation-crl-ocsp]] — khái niệm CRL/OCSP nền tảng
