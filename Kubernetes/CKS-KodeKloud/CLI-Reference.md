---
title: CKS — CLI Reference (cheat-sheet lệnh)
tags:
  - kubernetes
  - cks
  - security
  - cli
  - cheat-sheet
date: 2026-12-06
---

# CKS — CLI Reference

> Tra lệnh nhanh khi luyện tay / đi thi. Theo đúng cấu trúc Phase 2 trong [[CKS-Roadmap]]. Giải thích chi tiết xem [[CKS-KodeKloud]] và các file note gốc (`Cluster Setup and Hardening.md`, `System Hardening.md`, `Minimize Microservice Vulnerabilities.md`, `Supply Chain Security.md`, `Monitoring Logging and Runtime Security.md`). Mục nào note gốc chưa có ví dụ cụ thể được đánh dấu *(tổng hợp thêm)*.

## Cluster Setup (15%)

### NetworkPolicy

```yaml
# Default deny all (ingress + egress) — baseline cho namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  # không khai ingress/egress rules -> deny tất cả
---
# Allow DNS — bắt buộc nếu đã default-deny egress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: production
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
      to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {k8s-app: kube-dns}}
---
# Allow cụ thể theo pod + namespace (AND khi cùng 1 item trong "from")
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector: {matchLabels: {role: db}}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {matchLabels: {name: api-pod}}
          namespaceSelector: {matchLabels: {name: prod}}   # cùng item -> AND
      ports: [{protocol: TCP, port: 3306}]
```

```bash
# Áp default-deny cho toàn bộ namespace trừ namespace hệ thống
for ns in $(kubectl get namespaces -o name | grep -vE 'kube-system|kube-public|kube-node-lease'); do
  kubectl apply -f default-deny-all.yaml -n ${ns##*/}
done

# Test policy có enforce thật không (đừng chỉ tin YAML)
kubectl run test-client --image=busybox --rm -it -- wget -qO- http://backend-service:8080/health
kubectl run test-client -n staging --image=busybox --rm -it -- wget --timeout=2 -qO- http://backend-service.production:8080/health
```

> **Bẫy hay gặp**: Flannel KHÔNG hỗ trợ NetworkPolicy — `kubectl apply` vẫn pass nhưng không enforce. Calico/Weave/Cilium mới enforce được.

### kube-bench

```bash
# Chạy CIS benchmark, lọc đúng vài check sau khi remediate
kube-bench run --check 1.2.1,1.2.4,4.2.1

# Xuất JSON, lọc riêng check FAIL
kube-bench --json 2>/dev/null | jq '.[] | select(.state=="FAIL")'

# Check file permission (ví dụ fix nhanh)
stat -c %a /etc/kubernetes/manifests/kube-apiserver.yaml
chmod 644 /etc/kubernetes/manifests/kube-apiserver.yaml
```

| Check ID | Fix |
|---|---|
| 1.2.1 | `--anonymous-auth=false` |
| 1.2.4 | `--profiling=false` |
| 1.2.22 | thêm `--audit-policy-file`, `--audit-log-path` |
| 4.2.1 | kubelet `authentication.anonymous.enabled: false` |
| 4.2.2 | kubelet `authorization.mode: Webhook` |
| 4.2.4 | kubelet `readOnlyPort: 0` |

### Ingress + TLS

```yaml
apiVersion: v1
kind: Secret
metadata: {name: myapp-tls, namespace: production}
type: kubernetes.io/tls
data:
  tls.crt: <base64-cert>
  tls.key: <base64-key>
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls: [{hosts: [myapp.example.com], secretName: myapp-tls}]
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: {service: {name: myapp, port: {number: 80}}}
```

```bash
# (tổng hợp thêm) cách nhanh dùng kubectl thay vì viết Secret YAML thủ công
kubectl create secret tls myapp-tls --cert=tls.crt --key=tls.key -n production
```

### Verify binary checksum

```bash
curl https://dl.k8s.io/v1.20.0/kubernetes.tar.gz -L -o kubernetes.tar.gz
sha512sum kubernetes.tar.gz          # Linux
shasum -a 512 kubernetes.tar.gz      # macOS
# So sánh với checksum công bố trên GitHub release page
```

---

## Cluster Hardening (15%)

### RBAC

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: developer, namespace: default}
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list", "get", "create", "update", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: devuser-developer-binding}
subjects:
  - kind: User
    name: dev-user
    apiGroup: rbac.authorization.k8s.io
roleRef: {kind: Role, name: developer, apiGroup: rbac.authorization.k8s.io}
```

```bash
kubectl get roles,rolebindings,clusterroles,clusterrolebindings
kubectl describe role developer

# Kiểm tra quyền — công cụ quan trọng nhất khi debug RBAC
kubectl auth can-i create deployments
kubectl auth can-i create pods --as=dev-user --namespace=dev
kubectl auth can-i --list --as=system:serviceaccount:default:myapp-sa

# Truy vết cert -> user/group
openssl x509 -in nghia.crt -noout -subject
# subject=CN=nghia, O=viettel-ops  -> CN = username, O = group

# Tìm ai đang có cluster-admin (audit RBAC)
kubectl get clusterrolebindings -o json | jq -r '
.items[] | select(.roleRef.name=="cluster-admin") |
{binding: .metadata.name, subjects: .subjects}'
```

### ServiceAccount

```bash
kubectl create serviceaccount dashboard-sa
kubectl create token dashboard-sa   # token có hạn, mặc định 1h (từ v1.24+)
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: {name: myapp, namespace: production}
automountServiceAccountToken: false   # áp cho mọi pod dùng SA này
---
apiVersion: v1
kind: Pod
metadata: {name: my-pod}
spec:
  serviceAccountName: myapp
  automountServiceAccountToken: false   # override ở cấp pod
  containers: [{name: app, image: myapp}]
```

### kube-apiserver flags

```bash
# Xem flag đang active
ps aux | grep kube-apiserver | tr ' ' '\n' | grep -E "^\-\-"

# Test anonymous access -> phải 401
curl -k https://localhost:6443/api/v1/pods
```

| Nhóm | Flag |
|---|---|
| Authentication | `--anonymous-auth=false` |
| Authorization | `--authorization-mode=Node,RBAC` |
| Attack surface | `--profiling=false`, `--insecure-port=0` |
| Admission | `--enable-admission-plugins=NodeRestriction,PodSecurity,ResourceQuota,LimitRanger` |
| Audit | `--audit-policy-file`, `--audit-log-path` |
| etcd client | `--etcd-cafile`, `--etcd-certfile`, `--etcd-keyfile` |

### kubeadm upgrade

```bash
kubeadm upgrade plan
apt-mark unhold kubeadm && apt-get install -y kubeadm='1.29.3-1.1' && apt-mark hold kubeadm
kubeadm upgrade apply v1.29.3          # chỉ chạy apply trên control plane

kubectl drain controlplane --ignore-daemonsets
apt-mark unhold kubelet kubectl && apt-get install -y kubelet='1.29.3-1.1' kubectl='1.29.3-1.1' && apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon controlplane

# Worker node: kubeadm upgrade node (KHÔNG dùng apply)
kubeadm upgrade node
kubectl drain <node-name> --ignore-daemonsets
kubectl uncordon <node-name>
```

---

## System Hardening (10%)

### AppArmor

```bash
systemctl status apparmor
cat /sys/module/apparmor/parameters/enabled   # phải là "Y"
aa-status                                      # profile nào loaded/enforce/complain

# Load/reload profile
apparmor_parser -r -W /etc/apparmor.d/k8s-myapp
aa-status | grep k8s-myapp

# Sinh profile tự động bằng observation
apt-get install -y apparmor-utils
aa-genprof /root/add_data.sh
```

```yaml
# Gắn profile vào Pod (cách mới, >= v1.30)
apiVersion: v1
kind: Pod
metadata: {name: ubuntu-sleeper}
spec:
  securityContext:
    appArmorProfile: {type: Localhost, localhostProfile: apparmor-deny-write}
  containers:
    - name: ubuntu-sleeper
      image: ubuntu
      command: ["sh", "-c", "sleep 1h"]
```

```bash
kubectl exec -ti ubuntu-sleeper -- touch /tmp/test   # phải "Permission denied"
```

### seccomp

```bash
# Kiểm tra mức Seccomp hiện tại của pod
kubectl run amicontained --image=r.j3ss.co/amicontained amicontained -- amicontained
kubectl logs amicontained
```

```yaml
# RuntimeDefault
apiVersion: v1
kind: Pod
metadata: {name: amicontained}
spec:
  securityContext:
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: amicontained
      image: r.j3ss.co/amicontained
      securityContext: {allowPrivilegeEscalation: false}
---
# Localhost — path tương đối với /var/lib/kubelet/seccomp/
apiVersion: v1
kind: Pod
metadata: {name: test-audit}
spec:
  securityContext:
    seccompProfile: {type: Localhost, localhostProfile: profiles/audit.json}
  containers: [{name: ubuntu, image: ubuntu, command: ["sleep", "100"]}]
```

```bash
grep syscall /var/log/syslog   # xem syscall đã log khi dùng profile SCMP_ACT_LOG
```

### Linux capabilities

```bash
getcap /usr/bin/ping                 # capability binary yêu cầu
getpcaps <PID>                       # capability của process đang chạy
kubectl exec myapp -- cat /proc/1/status | grep Cap
capsh --decode=0000000000000400      # decode bitmask -> tên capability
```

```yaml
securityContext:
  capabilities:
    add: ["SYS_TIME"]      # bỏ tiền tố CAP_
    drop: ["CHOWN"]
```

### Host hardening (ss/systemctl/apt/ufw/ssh)

```bash
netstat -an | grep -w LISTEN           # port đang mở
ss -tulnp                              # (tổng hợp thêm) tương đương netstat, có trên hầu hết distro mới

# UFW
ufw default allow outgoing
ufw default deny incoming
ufw allow from 172.16.238.5 to any port 22 proto tcp
ufw deny 8080
ufw enable
ufw status

# SSH hardening — sửa /etc/ssh/sshd_config
# PermitRootLogin no
# PasswordAuthentication no
systemctl restart sshd

# Gỡ service/package thừa
systemctl list-units --type service
systemctl stop apache2 && systemctl disable apache2 && apt remove apache2
```

---

## Minimize Microservice Vulnerabilities (20%)

### Pod Security Admission

```bash
kubectl label ns payroll pod-security.kubernetes.io/enforce=restricted
kubectl label ns hr pod-security.kubernetes.io/enforce=baseline
kubectl label ns dev pod-security.kubernetes.io/warn=restricted
```

```yaml
# Set default profile toàn cluster qua AdmissionConfiguration
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: PodSecurity
    configuration:
      apiVersion: pod-security.admission.config.k8s.io/v1
      kind: PodSecurityConfiguration
      defaults: {enforce: baseline, enforce-version: latest}
      exemptions: {namespaces: [kube-system, monitoring]}
```

### securityContext

```yaml
apiVersion: v1
kind: Pod
metadata: {name: secure-app, namespace: production}
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: app
      image: myapp:v1.2.3
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: {drop: ["ALL"]}
      volumeMounts: [{mountPath: /tmp, name: tmp-dir}]
  volumes: [{name: tmp-dir, emptyDir: {}}]
```

### Secrets + EncryptionConfiguration

```bash
ps aux | grep kube-api                      # check đã có --encryption-provider-config chưa
head -c 32 /dev/urandom | base64            # sinh key AES-CBC
```

```yaml
# /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: ["secrets"]
providers:
  - aescbc: {keys: [{name: key1, secret: <base64-32-bytes>}]}
  - identity: {}
```

```yaml
# Thêm flag vào manifest kube-apiserver + mount volume
spec:
  containers:
    - command: [kube-apiserver, ..., --encryption-provider-config=/etc/kubernetes/enc/enc.yaml]
      volumeMounts: [{name: enc, mountPath: /etc/kubernetes/enc, readOnly: true}]
  volumes: [{name: enc, hostPath: {path: /etc/kubernetes/enc, type: DirectoryOrCreate}}]
```

```bash
kubectl create secret generic my-secret-2 --from-literal=key2=topsecret

# Verify đã mã hoá trong etcd (không còn plaintext)
ETCDCTL_API=3 etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret-2 | hexdump -C

# Secret cũ tạo trước khi bật encryption KHÔNG tự mã hoá -> phải rewrite
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

### RuntimeClass + gVisor/Kata

```bash
# Cài gVisor (runsc) + khai runtime handler trong containerd
curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
apt-get install -y runsc
cat >> /etc/containerd/config.toml <<EOF
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
EOF
systemctl restart containerd
```

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata: {name: gvisor}
handler: runsc
---
apiVersion: v1
kind: Pod
metadata: {name: gvisor-pod}
spec:
  runtimeClassName: gvisor
  containers: [{name: nginx, image: nginx}]
```

```bash
# Verify pod thực sự chạy trong gVisor (kernel version khác host)
kubectl run gvisor-test --image=nginx --overrides='{"spec":{"runtimeClassName":"gvisor"}}' --rm -it -- uname -r
```

### OPA/Gatekeeper

```bash
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/v3.14.0/deploy/gatekeeper
kubectl apply -f requiredlabels-template.yaml   # ConstraintTemplate TRƯỚC
kubectl apply -f require-label-billing.yaml     # Constraint SAU
```

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata: {name: systemrequiredlabels}
spec:
  crd: {spec: {names: {kind: SystemRequiredLabel}}}
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package systemrequiredlabels
        violation[{"msg": msg}] {
          provided := {label | input.request.object.metadata.labels[label]}
          required := {label | label == input.parameters.labels[_]}
          missing = required - provided
          count(missing) > 0
          msg = sprintf("you must provide labels: %v", [missing])
        }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: SystemRequiredLabel
metadata: {name: require-billing-label}
spec:
  match: {namespaces: ["expensive"]}
  parameters: {labels: ["billing"]}
```

### Kyverno

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm install kyverno kyverno/kyverno -n kyverno --create-namespace

kyverno apply disallow-privileged.yaml --resource pod.yaml   # test offline trước khi apply
kyverno test .
```

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: {name: disallow-privileged-containers}
spec:
  validationFailureAction: Enforce
  background: true
  rules:
    - name: privileged-containers
      match: {any: [{resources: {kinds: [Pod]}}]}
      validate:
        message: "Privileged mode is not allowed."
        pattern: {spec: {containers: [{"=(securityContext)": {"=(privileged)": "false"}}]}}
```

### mTLS (Istio/Cilium)

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata: {name: default, namespace: production}
spec:
  mtls: {mode: STRICT}   # STRICT | PERMISSIVE | DISABLE
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata: {name: backend-authz, namespace: production}
spec:
  selector: {matchLabels: {app: backend}}
  action: ALLOW
  rules:
    - from: [{source: {principals: ["cluster.local/ns/production/sa/frontend"]}}]
```

```bash
istioctl x describe pod <pod-name> -n production   # -> mTLS: Yes
istioctl proxy-config secret <pod-name> -n production
```

---

## Supply Chain Security (20%)

### Trivy

```bash
trivy image nginx:1.18.0
trivy image --severity CRITICAL,HIGH nginx:1.18.0
trivy image --ignore-unfixed nginx:1.18.0
docker save nginx:1.18.0 > nginx.tar && trivy image --input nginx.tar
```

### SBOM (Syft/Grype + cosign attach/attest)

```bash
# Generate
syft <image-name>:<tag> -o spdx-json > sbom.spdx.json

# Scan dựa trên SBOM
grype sbom:nginx-sbom.cyclonedx.json

# Gắn SBOM vào image (attach — không ký)
cosign attach sbom --sbom sbom.spdx.json ghcr.io/myorg/myapp@sha256:abc123...

# Attest — gắn kèm chữ ký (khuyến nghị hơn attach)
cosign attest --predicate sbom.spdx.json --type spdxjson --key cosign.key ghcr.io/myorg/myapp@sha256:abc123...

# Lấy lại + verify SBOM đã attest
cosign verify-attestation --type spdxjson --key cosign.pub ghcr.io/myorg/myapp:v1.2.3 | jq '.payload | @base64d | fromjson | .predicate'
```

### Kubesec, KubeLinter

```bash
kube-linter lint .

# (tổng hợp thêm) kubesec — không có ví dụ trong note gốc, lệnh chuẩn:
kubesec scan deployment.yaml
docker run -i kubesec/kubesec:v2 scan /dev/stdin < deployment.yaml
```

### ImagePolicyWebhook

```yaml
# AdmissionConfiguration
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: ImagePolicyWebhook
    configuration:
      imagePolicy:
        kubeConfigFile: <path-to-kubeconfig-file>
        allowTTL: 50
        denyTTL: 50
        retryBackoff: 500
        defaultAllow: false   # (nên false để fail-closed khi webhook down)
```

```bash
# Bật trên kube-apiserver
--enable-admission-plugins=ImagePolicyWebhook
--admission-control-config-file=/etc/kubernetes/admission-config.yaml
```

### cosign (sign/verify)

```bash
# Keyless (CI, OIDC)
cosign sign --yes ghcr.io/myorg/myapp@<digest>

# Key-based
cosign generate-key-pair
cosign sign --key cosign.key ghcr.io/myorg/myapp:v1.2.3
cosign verify --key cosign.pub ghcr.io/myorg/myapp:v1.2.3
```

### Dockerfile hardening

```bash
# So sánh base image để chọn image ít lỗ hổng
trivy image httpd
trivy image httpd:alpine
```

```dockerfile
# (tổng hợp thêm) multi-stage build + non-root — không có ví dụ đầy đủ trong note gốc
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN go build -o app .

FROM gcr.io/distroless/base-debian12
COPY --from=build /src/app /app
USER 1000:1000
ENTRYPOINT ["/app"]
```

---

## Monitoring, Logging and Runtime Security (20%)

### Falco

```bash
systemctl status falco
journalctl -fu falco                    # stream log real-time

# Hot reload sau khi sửa rule, không cần restart full service
kill -1 $(cat /var/run/falco.pid)
```

```yaml
# /etc/falco/falco.yaml — thứ tự load quan trọng, file sau override file trước
rules_file:
  - /etc/falco/falco_rules.yaml          # built-in, luôn load đầu tiên
  - /etc/falco/falco_rules.local.yaml    # custom rule, sửa ở đây, KHÔNG sửa file built-in
  - /etc/falco/k8s_audit_rules.yaml
```

```yaml
# Custom rule trong falco_rules.local.yaml
- rule: Anomalous read in webapp pod
  desc: Detect suspicious file reads in a custom webapp container.
  condition: >
    open_read and container
    and container.image.repository == "kodekloud/simple-webapp"
    and fd.directory != "/opt/app"
  output: >
    File opened outside /opt/app (user=%user.name container_id=%container.id image=%container.image.repository)
  priority: CRITICAL
```

```bash
# Demo nhanh: deploy pod, exec vào, đọc file nhạy cảm -> xem Falco alert
kubectl run nginx --image=nginx
kubectl exec -ti nginx -- bash
cat /etc/shadow
```

### Audit Logging

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    verbs: ["get", "list", "create", "delete", "update"]
    resources: [{group: "", resources: ["pods"]}]
```

```bash
# Flag trên kube-apiserver manifest
--audit-policy-file=/etc/kubernetes/audit-policy.yaml
--audit-log-path=/var/log/kubernetes/audit.log
--audit-log-maxage=30
--audit-log-maxbackup=10
```

```bash
# Query nhanh trên audit log (jsonlines)
jq -r 'select(.user.username=="nghia")' /var/log/kubernetes/audit.log
jq -r 'select(.verb=="delete" and .objectRef.resource=="pods" and .objectRef.namespace=="production")' /var/log/kubernetes/audit.log
jq -r 'select(.responseStatus.code >= 400)' /var/log/kubernetes/audit.log
```

### crictl

```bash
crictl ps -a                 # liệt kê container (khi control plane down, kubectl không dùng được)
crictl logs <container-id>
crictl inspect <container-id>
crictl stop <container-id>
crictl pods                  # (tổng hợp thêm) liệt kê pod ở tầng CRI
```

### Immutability / readOnlyRootFilesystem

```yaml
apiVersion: v1
kind: Pod
metadata: {name: nginx, labels: {run: nginx}}
spec:
  containers:
    - image: nginx
      name: nginx
      securityContext: {readOnlyRootFilesystem: true}
      volumeMounts:
        - {name: cache-volume, mountPath: /var/cache/nginx}
        - {name: runtime-volume, mountPath: /var/run}
  volumes:
    - {name: cache-volume, emptyDir: {}}
    - {name: runtime-volume, emptyDir: {}}
```

```bash
# readOnlyRootFilesystem vẫn hiệu lực dù pod privileged: true (điểm hay bị hỏi)
kubectl exec -ti nginx -- apt update
# -> Read-only file system
```
