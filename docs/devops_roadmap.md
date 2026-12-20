# ⚙️ DevOps Roadmap for Backend Engineers (6 Steps)

> Tập trung vào **những gì BE cần biết để tự đóng gói, deploy an toàn, vận hành ổn định và xử lý sự cố trên Production** — thực chiến, rõ ràng, không sa đà vào quản trị hạ tầng chuyên sâu.
>
> **Companion docs:** [backend_roadmap.md](./backend_roadmap.md) · [sql_roadmap.md](./sql_roadmap.md) · [git_roadmap.md](./git_roadmap.md) · [event_ticketing_skill_application.md](./event_ticketing_skill_application.md).

---

## 🗺️ 6-Step Overview

```mermaid
flowchart LR
    D1["Step 1: Linux & Server"] --> D2["Step 2: Docker & Compose"]
    D2 --> D3["Step 3: CI/CD & Security"]
    D3 --> D4["Step 4: Proxy & TLS"]
    D4 --> D5["Step 5: Kubernetes"]
    D5 --> D6["Step 6: Observability, IaC & DR"]
```

---

## Step 1 — Linux, Shell & Server Operations

* **Vấn đề:** Server thật gần như luôn chạy Linux không có GUI; cần tự kiểm tra tiến trình, log, file và tài nguyên khi app lỗi.
* **Cần học:**
  * **Filesystem & Phân quyền:** Cấu trúc `/etc`, `/var/log`, `/tmp`, `/opt`; `chmod`, `chown`, `umask`, user/group, `sudo` (nguyên tắc *least privilege*).
  * **Tiến trình & Signals:** `ps`, `htop`/`top`, `lsof`, `kill`; hiểu rõ **`SIGTERM`** *(yêu cầu tắt êm — nền tảng của graceful shutdown!)* vs **`SIGKILL`** *(giết ngay, có thể làm rớt request/hỏng việc dở dang)*.
  * **Log & Text processing:** `less`, `grep`, `tail -f`, `journalctl`, pipe (`|`), redirect (`>`, `2>&1`), `awk`/`sed`/`jq` cơ bản để đọc JSON log.
  * **Tài nguyên & Giới hạn OS:** `df -h` (đĩa), `du -sh` (thư mục ngốn chỗ), `free -m` (RAM/swap), `ulimit -n` (giới hạn file/socket mở).
  * **SSH & Automation:** SSH key-based auth, `scp`/`rsync`, **SSH tunneling / port forwarding** *(vào DB nội bộ an toàn)*; `systemd` khái niệm; bash script an toàn (`set -euo pipefail`) & `cron`.
* **Công cụ:** Bash · SSH · `curl` · `jq` · `htop` · `systemctl`.

---

## Step 2 — Docker & Containerization

* **Vấn đề:** *"Chạy ngon trên máy tôi nhưng lên server lỗi"* vì lệch runtime, biến môi trường và thư viện.
* **Cần học:**
  * **Cơ chế container:** Image (bất biến, xếp theo **layers** — tận dụng **layer cache** để build nhanh!) vs Container (process cô lập) vs **Volume** (dữ liệu bền vững) vs **Bind Mount** (dev) vs **Bridge Network** *(gọi nhau bằng tên service, không dùng `localhost`)*.
  * **Viết `Dockerfile` chuẩn Production:**
    * **Multi-stage build:** Stage build nặng (JDK/Maven/Gradle), stage runtime tối giản (JRE slim/distroless).
    * Chạy **non-root user**, có `.dockerignore` (tránh copy `.git`, `target/`, `.env` vào image!).
    * Phân biệt `CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`, dùng tag image rõ ràng (SHA/semver — tránh dựa vào `:latest`).
    * Đặt giới hạn CPU/RAM & cấu hình runtime nhận thức cgroup (`MaxRAMPercentage`).
  * **Docker Compose:** Dựng full stack local/staging (DB, Redis, RabbitMQ, App, Gateway, WireMock, Monitoring); dùng **`healthcheck`** + `depends_on: condition: service_healthy`; dùng `profiles` tách nhóm service.
  * **Debug nhanh:** `docker logs -f`, `docker exec -it`, `docker inspect`, `docker stats`, `docker system df` / `prune`.
* **Công cụ:** Docker · Buildx/BuildKit · Docker Compose.

---

## Step 3 — CI/CD Pipelines & Supply Chain Security

* **Vấn đề:** Build, test và deploy thủ công rất dễ quên bước, đẩy bug, lộ secret hoặc đưa lỗ hổng bảo mật lên server.
* **Cần học:**
  * **CI Pipeline chuẩn (tự chạy mỗi PR):**
    1. Lint / Format check
    2. Unit Test
    3. **Integration Test** với **Testcontainers** (PG/Redis/MQ thật)
    4. SAST (phân tích mã tĩnh: **SonarQube**)
    5. SCA & Container Scan (**Trivy** quét lỗ hổng dependency + base image)
    6. Build & Push image (tag theo Git commit SHA / release tag) + cache dependency cho nhanh
  * **Chiến lược CD & Rollback:**
    * **Rolling Update** (thay từng pod — cần tương thích ngược schema DB!)
    * **Blue-Green** (2 môi trường song song, đổi traffic tức thì, rollback cực nhanh nhưng tốn RAM ×2)
    * **Canary** (đổ 5% ➔ 20% ➔ 100% traffic, theo dõi metric rồi mới mở rộng)
    * **Feature Flags** *(tách việc deploy code khỏi việc bật tính năng!)*
  * **Secrets Management:** Cấm tuyệt đối commit mật khẩu/key vào Git; dùng CI secrets, Secret Manager / Vault, External Secrets và xoay vòng secret định kỳ.
  * **Environment Promotion & GitOps:** Tách config rõ giữa `dev / staging / prod` (không build lại image khác nhau cho từng env — *build once, deploy everywhere!*); khái niệm GitOps (**ArgoCD** đồng bộ Git ➔ K8s).
* **Công cụ:** GitHub Actions / GitLab CI · Container Registry · SonarQube · Trivy · Vault / Secret Manager · ArgoCD *(khái niệm)*.

---

## Step 4 — Reverse Proxy, TLS & Edge Protection

* **Vấn đề:** Không nên phơi trực tiếp port của từng service ra Internet; cần một cửa ngõ xử lý HTTPS, điều hướng, timeout và chống spam.
* **Cần học:**
  * **Routing & Upstream:** Reverse proxy đứng trước app/API Gateway, healthcheck upstream, path prefix/header routing, forward headers (`X-Forwarded-For`, `X-Forwarded-Proto`).
  * **TLS / HTTPS:** Cấp phát và tự động gia hạn chứng chỉ (**Let's Encrypt / cert-manager**), TLS termination, **HSTS**, security headers (`X-Content-Type-Options`, `CSP`).
  * **Timeouts & `502` kinh điển:** Hiểu **`connect_timeout` / `read_timeout` / `keepalive_timeout`** — luôn đặt idle/keep-alive timeout của **Proxy nhỏ hơn App Server** để không tái sử dụng socket vừa bị app đóng gây lỗi `502 Bad Gateway`!
  * **Edge Controls:** Rate limit biên, giới hạn kích thước request body (`client_max_body_size` chống upload rác), compression (`gzip`/`br`).
* **Công cụ:** Nginx · API Gateway · Caddy / Traefik · cert-manager / Let's Encrypt.

---

## Step 5 — Kubernetes & Container Orchestration

* **Vấn đề:** Khi chạy nhiều services và nhiều replicas, Docker Compose không đủ để tự khởi động lại, tự mở rộng tải, cân bằng tải và deploy không rớt request.
* **Cần học:**
  * **Kiến trúc tối thiểu:** Control Plane vs Worker Node; `Namespace` tách môi trường/nhóm app.
  * **Resources cốt lõi:** `Pod`, `Deployment` (quản lý `ReplicaSet`), `Service` (`ClusterIP` nội bộ, `NodePort`, `LoadBalancer`), `Ingress`, `ConfigMap`, `Secret`.
  * **Resource `requests` vs `limits`:** Hiểu khác biệt **CPU throttling** *(bị bóp chậm nhưng không chết)* vs **Memory `OOMKilled`** *(vượt limit bị kill ngay!)*.
  * **Zero-downtime Lifecycle:**
    * **`startupProbe`** (chờ app khởi động xong, nhất là app nặng)
    * **`livenessProbe`** (app bị treo? ➔ restart)
    * **`readinessProbe`** (chưa sẵn sàng/mất DB? ➔ tạm gỡ khỏi Load Balancer, không restart)
    * **`preStop` hook + `graceful shutdown`** *(chờ LB rút pod ra khỏi rotation rồi mới đóng socket & drain request đang chạy!)*
  * **Scaling & Availability:** **`HPA`** (auto-scale theo CPU/custom metric), **`PodDisruptionBudget` (PDB)** (đảm bảo luôn còn tối thiểu N pod khi bảo trì node), **anti-affinity** (rải pod sang nhiều AZ).
  * **Packaging:** **`Helm`** (template + `values-{env}.yaml`).
* **Công cụ:** Kubernetes (`kubectl`, `k9s`) · kind / minikube / k3s (local practice) · Helm.

---

## Step 6 — Observability, IaC, Backup/DR & FinOps

* **Vấn đề:** Tạo hạ tầng bằng tay khó lặp lại; lỗi production không biết nằm ở đâu; mất DB không có bản restore thật; hóa đơn cloud tăng mất kiểm soát.
* **Cần học:**
  * **Observability (3 trụ cột):**
    * **Logs:** Structured JSON gắn `traceId`/`requestId`, che PII ➔ **Loki / ELK** *(kèm log retention tránh đầy đĩa!)*.
    * **Metrics & Alerting:** **RED** (Rate, Errors, Duration `p95`/`p99`) cho API + **USE** (Utilization, Saturation, Errors) cho CPU/RAM/Disk + DB pool + queue depth/DLQ ➔ **Prometheus + Grafana + Alertmanager** *(cảnh báo theo triệu chứng người dùng, tránh alert fatigue!)*.
    * **Traces:** OpenTelemetry Collector thu thập trace xuyên Gateway ➔ Services ➔ DB ➔ RabbitMQ ➔ Worker ➔ **Tempo / Jaeger**.
  * **IaC (Terraform):** Khai báo VM, managed DB, Redis, bucket, firewall bằng code; hiểu **`state` file**, remote backend + **state lock**, quy trình `plan ➔ review ➔ apply`, phát hiện **drift**.
  * **Backup & Disaster Recovery:**
    * Backup DB tự động + **diễn tập restore thật định kỳ** *(chưa restore thử = chưa có backup!)*.
    * `pg_dump`/`pg_restore` (logic) vs **PITR / WAL archiving** (khôi phục về đúng từng giây!).
    * Hiểu **`RPO`** *(chấp nhận mất bao nhiêu dữ liệu)* & **`RTO`** *(chấp nhận gián đoạn bao lâu)*, Multi-AZ failover.
  * **Reliability & Cost (FinOps):** Load testing (`k6`/Gatling) trước đợt cao điểm, **Chaos cơ bản** (tắt 1 pod / Redis / delay payment), **Runbook** cho sự cố lặp lại, **blameless post-mortem**, budget alert & right-sizing tài nguyên.
* **Công cụ:** Prometheus · Grafana · Loki · Alertmanager · OpenTelemetry · Tempo/Jaeger · Terraform · `k6` / Gatling.

---

## ✅ DevOps Checklist for Backend Engineers
- [ ] Thành thạo SSH, xem log/RAM/CPU, phân biệt `SIGTERM` vs `SIGKILL` trên Linux.
- [ ] Viết multi-stage Dockerfile non-root + Compose có `healthcheck` & `depends_on` đúng.
- [ ] Có CI tự chạy Testcontainers + Trivy scan + push image gắn tag SHA/semver (0 secret trong Git).
- [ ] Chỉnh đúng timeout Proxy < App (`502 = 0`) và `readinessProbe` + `preStop` + `graceful shutdown`.
- [ ] Điều tra được sự cố chậm/5xx trong vài phút qua Grafana + Loki + Tempo.
- [ ] Có script IaC cơ bản **và đã tự tay backup + restore thử PostgreSQL ít nhất 1 lần**.
