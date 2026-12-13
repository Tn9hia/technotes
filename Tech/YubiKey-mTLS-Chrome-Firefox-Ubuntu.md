# YubiKey PIV + PKCS#11 — Đọc cert trực tiếp trong Chrome & Firefox (Ubuntu)
Tags: #yubikey #pkcs11 #mtls #ubuntu
Last updated: 2026-12-06
Related: [[pki--x509-certificate]], [[pki--csr-enrollment]]

Thay vì import cert/key dạng `.p12` vào browser, cài middleware PKCS#11 để Chrome/Firefox gọi trực tiếp vào YubiKey. Giả định YubiKey đã có cert trong slot PIV `9a`.

## 1. Cài middleware PKCS#11

```bash
sudo apt update
sudo apt install -y pcscd pcsc-tools libccid opensc opensc-pkcs11 libnss3-tools yubikey-manager
sudo systemctl enable --now pcscd
```

## 2. Tìm path module và kiểm tra cert trên YubiKey

```bash
dpkg -L opensc-pkcs11 | grep '\.so$'
# vd amd64: /usr/lib/x86_64-linux-gnu/pkcs11/opensc-pkcs11.so

pkcs11-tool --module <path-module> --list-objects --login
```

## 3. Đăng ký module cho Chrome (NSS DB `~/.pki/nssdb`)

Đóng Chrome trước khi chạy:

```bash
mkdir -p ~/.pki/nssdb
certutil -N -d sql:$HOME/.pki/nssdb --empty-password
modutil -dbdir sql:$HOME/.pki/nssdb -add "OpenSC PKCS#11" -libfile <path-module>
modutil -dbdir sql:$HOME/.pki/nssdb -list   # kiểm tra
```

## 4. Đăng ký module cho Firefox

> Firefox mặc định trên Ubuntu là **snap**, bị sandbox chặn truy cập `pcscd`/`.so` — phải đổi sang bản `.deb` trước.

```bash
sudo snap remove firefox
sudo add-apt-repository ppa:mozillateam/ppa
```

`/etc/apt/preferences.d/mozilla-firefox`:

```text
Package: *
Pin: release o=LP-PPA-mozillateam
Pin-Priority: 1001
```

```bash
sudo apt update
sudo apt install -y firefox
which firefox   # phải ra /usr/bin/firefox, không phải /snap/...
```

Đóng/mở lại Firefox → `about:preferences#privacy` → **Security Devices** → **Load** → dán `<path-module>` vào Module filename (làm lại cho từng profile Firefox).

## 5. Kiểm tra

Truy cập site mTLS → dialog chọn cert hiện cert từ YubiKey → nhập PIN PIV. Rút YubiKey ra là site không login được nữa.

## Troubleshooting nhanh

- PIN sai quá số lần → bị khoá: `ykman piv access unblock-pin` (cần PUK).
- Module không add được: chạy lại `dpkg -L opensc-pkcs11 | grep '\.so$'` xem đúng kiến trúc chưa.
