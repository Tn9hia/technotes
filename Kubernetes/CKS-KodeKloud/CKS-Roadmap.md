---
title: CKS — Roadmap ôn thi & Tracking tiến độ
tags:
  - kubernetes
  - cks
  - security
  - roadmap
  - tracking
date: 2026-12-05
---

# CKS — Roadmap ôn thi & Tracking tiến độ

> Đã mua voucher thi CKS (Black Friday 2026, hạn dùng **1 năm** → chậm nhất phải thi xong khoảng **tháng 11/2027**, nhưng mục tiêu cá nhân là thi **chậm nhất tháng 6/2027** để dư buffer). Lịch học chính: **thứ 7 + chủ nhật** hàng tuần. Ngày thường học thêm nếu rảnh, không bắt buộc. Tick `[x]` khi hoàn thành phần luyện tập — không cần làm đúng thứ tự tuyệt đối, nhưng nên theo đúng Phase (học nội dung → luyện tay → mock exam → review).
>
> Chi tiết domain/tool/trọng số xem [[CKS-KodeKloud]] (bảng "Tool by domain" + "Domain theo trọng số").

## Theo dõi tổng quan

| Phase | Nội dung                          | Ước tính (số cuối tuần) | Trạng thái     |
| ----- | --------------------------------- | ----------------------- | -------------- |
| 1     | Hoàn thành nốt nội dung KodeKloud | 2–3                     | ⬜ Chưa bắt đầu |
| 2     | Hands-on lab theo từng domain     | 8–10                    | ⬜ Chưa bắt đầu |
| 3     | Mock exam (killer.sh + simulator) | 3–4                     | ⬜ Chưa bắt đầu |
| 4     | Final review & đặt ngày thi       | 2–3                     | ⬜ Chưa bắt đầu |

> Cập nhật cột "Trạng thái" tay: ⬜ Chưa bắt đầu / 🟦 Đang làm / ✅ Done.

---

## Phase 1 — Hoàn thành nội dung KodeKloud còn thiếu

Theo bảng tiến độ trong [[CKS-KodeKloud]]: 2 file còn chưa xong.

- [ ] **Supply Chain Security** — hoàn thành 4 session còn lại (đang 7/11)
- [ ] **Monitoring, Logging and Runtime Security** — xem toàn bộ 7 session (đang 0/7)
- [ ] Update lại bảng "Domain theo trọng số" trong `CKS-KodeKloud.md` sau khi xong (sessions x/x)

---

## Phase 2 — Hands-on lab theo domain

> Mỗi dòng là một kỹ năng phải **tự tay làm được trên cluster thật**, không chỉ đọc note. 🔴 = must-have, ưu tiên làm trước; 🟡/🟢 = làm sau nếu còn thời gian.

### Cluster Setup (15%)

- [ ] 🔴 NetworkPolicy: default-deny ingress/egress, allow theo label/namespace, chặn egress ra `169.254.169.254`
- [ ] 🔴 kube-bench: chạy CIS benchmark, đọc FAIL, fix flag trong manifest apiserver/kubelet/etcd
- [ ] 🟡 Ingress + TLS: tạo TLS secret, gắn vào Ingress
- [ ] 🟡 `sha512sum`: verify binary kubelet/kubectl so với checksum release

### Cluster Hardening (15%)

- [ ] 🔴 RBAC: tạo Role/RoleBinding/ClusterRole, dùng `kubectl auth can-i`, gỡ quyền thừa
- [ ] 🔴 ServiceAccount: `automountServiceAccountToken: false`, tạo SA riêng cho app
- [ ] 🔴 kube-apiserver flags: tắt anonymous-auth, chỉnh `--authorization-mode`, NodeRestriction
- [ ] 🟡 `kubeadm upgrade` control plane + node (ôn nhanh, đã cover ở CKA)

### System Hardening (10%)

- [ ] 🔴 AppArmor: load profile bằng `apparmor_parser`, gắn qua `securityContext.appArmorProfile`
- [ ] 🔴 seccomp: viết/apply profile `RuntimeDefault` và `Localhost`
- [ ] 🟡 Linux capabilities: drop ALL + add specific, decode bằng `capsh`
- [ ] 🟡 Host hardening: đóng port thừa (`ss`), tắt service (`systemctl`), gỡ package (`apt`)

### Minimize Microservice Vulnerabilities (20%)

- [ ] 🔴 Pod Security Admission: label namespace `enforce=baseline/restricted`
- [ ] 🔴 securityContext: `runAsNonRoot`, `readOnlyRootFilesystem`, drop capabilities, `allowPrivilegeEscalation: false`
- [ ] 🔴 Secrets + `EncryptionConfiguration`: encrypt at rest (aescbc/secretbox), verify bằng `etcdctl`
- [ ] 🔴 RuntimeClass + gVisor/Kata: chạy pod sandboxed, biết khi nào dùng cái nào
- [ ] 🟡 OPA/Gatekeeper: viết ConstraintTemplate + Constraint
- [ ] 🟢 Kyverno: policy validate/mutate/generate
- [ ] 🟡 mTLS: Istio PeerAuthentication/AuthorizationPolicy (hoặc Cilium)

### Supply Chain Security (20%)

- [ ] 🔴 Trivy: scan image, filter `--severity HIGH,CRITICAL`, generate SBOM
- [ ] 🔴 SBOM: generate bằng Syft, đọc để tìm package lỗi, `cosign attach/attest`
- [ ] 🟡 Kubesec, KubeLinter: static analysis manifest
- [ ] 🔴 ImagePolicyWebhook: viết admission config + kubeconfig webhook, `defaultAllow: false`
- [ ] 🟡 cosign: sign/verify image (keyless + key-based)
- [ ] 🟡 Dockerfile hardening: pin tag, non-root `USER`, multi-stage, bỏ package thừa

### Monitoring, Logging and Runtime Security (20%)

- [ ] 🔴 Falco: đọc alert, sửa rule trong `falco_rules.local.yaml`, đổi output format
- [ ] 🔴 Audit Logging: viết `Policy`, bật `--audit-policy-file`/`--audit-log-path`, mount volume
- [ ] 🔴 `crictl`: tìm container theo PID/process, inspect, stop
- [ ] 🟡 Immutability: detect pod có shell/write access rồi xoá/sửa

---

## Phase 3 — Mock exam

- [ ] Làm killer.sh session 1 — full timed 2h, không xem đáp án trước
- [ ] Review toàn bộ câu sai/chưa làm được của killer.sh session 1, ghi lại lỗi sai
- [ ] Làm killer.sh session 2 — full timed 2h
- [ ] Review killer.sh session 2
- [ ] Luyện tốc độ: set alias/vim snippet, mục tiêu câu dễ <10 phút
- [ ] (optional) Thêm 1 bộ đề luyện khác (KodeKloud practice test / udemy mock) nếu còn thời gian

---

## Phase 4 — Final review & đặt ngày thi

- [ ] Tổng hợp danh sách lỗi sai lặp lại từ mock exam vào 1 note riêng
- [ ] Ôn lại tốc độ tất cả mục 🔴 Must ở Phase 2 (không cần làm lại từ đầu, chỉ refresh)
- [ ] Setup sẵn alias/vimrc/bashrc giống môi trường thi, thuộc tay các kubectl imperative command
- [ ] Review nhanh các trang docs.kubernetes.io được whitelist trong exam (biết tìm nhanh, không học thuộc)
- [ ] Check lại ngày hết hạn voucher chính xác
- [ ] Đặt ngày thi chính thức (có buffer ít nhất 2 tuần trước hạn voucher)

---

## Ghi chú

- File tiến độ nội dung (số session đã học) vẫn update trong [[CKS-KodeKloud]] — file này chỉ track phần **luyện tay + ôn thi**, không lặp lại nội dung lý thuyết.
- Nếu một cuối tuần không học được (bận việc), không cần dời lại cả roadmap — chỉ cần tiếp tục từ checkbox cuối cùng chưa tick.
