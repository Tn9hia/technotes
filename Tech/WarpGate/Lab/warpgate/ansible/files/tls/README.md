# Bộ cert wildcard của domain

Đặt 3 file vào thư mục này (tên file đổi được qua biến `tls_*` trong `inventory/group_vars/all/main.yml`):

| File | Nội dung |
| --- | --- |
| `tls.crt` | Cert wildcard `*.<domain>` **kèm intermediate** (fullchain: leaf trước, intermediate sau) |
| `tls.key` | Private key của cert (PEM, không đặt passphrase) |
| `ca.crt`  | Root CA (+ intermediate nếu cần) để PostgreSQL client, OpenBao, HAProxy verify cert |

Mã hoá private key trước khi commit (Ansible tự giải mã khi copy):

```bash
ansible-vault encrypt files/tls/tls.key
```
