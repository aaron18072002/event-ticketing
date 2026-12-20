# 🎟️ Event Ticketing System

> **Trạng thái hiện tại:** Đang ở giai đoạn **thiết kế & chuẩn bị nền tảng** (chưa triển khai mã nguồn).

**`event-ticketing`** là dự án Backend thực chiến mô phỏng hệ thống **đặt vé rạp chiếu phim (Cinema / Movie Ticketing)** quy mô thực tế — quản lý cụm rạp, phòng chiếu, phim, suất chiếu, sơ đồ ghế (**Standard / VIP / Couple**), giữ ghế có TTL, chống đặt trùng/overselling, xử lý thanh toán đến muộn và phát hành/soát vé **QR Check-in** tại cửa phòng chiếu.

---

## 1. What This Project Solves

* **Quản lý danh tính & phân quyền:** Đăng ký/đăng nhập cho khách xem phim, JWT + `refresh_token` rotation/reuse detection, RBAC (`USER`, `STAFF` soát vé tại rạp, `ORGANIZER` quản lý rạp, `ADMIN`) và kiểm tra quyền sở hữu vé (IDOR).
* **Quản lý rạp, phim & suất chiếu:** Tạo rạp chiếu, phòng chiếu, sơ đồ ghế cố định (Standard / VIP / Couple), danh mục phim và **suất chiếu** theo vòng đời trạng thái (`DRAFT` ➔ `PUBLISHED` ➔ `ON_SALE` ➔ `SOLD_OUT` / `ENDED` / `CANCELLED`).
* **Đặt vé suất chiếu, giữ ghế & thanh toán an toàn:**
  * Chọn ghế trên sơ đồ phòng chiếu; tính giá phía server (theo loại ghế, khung giờ, ngày lễ) và lưu snapshot bất biến khi tạo đơn.
  * Giữ nhiều ghế cùng lúc không deadlock, không double-booking, tự động nhả ghế khi hết hạn (`TTL` giữ ghế trước khi thanh toán).
  * `Idempotency-Key` chống tạo trùng đơn; webhook thanh toán có chữ ký HMAC; xử lý **Late Payment** (thanh toán thành công sau khi giữ ghế đã hết hạn).
* **Phát hành & soát vé QR tại phòng chiếu:** Ký số mã vé (HMAC/Ed25519) chống giả mạo và check-in nguyên tử (2 máy quét cùng lúc chỉ 1 máy hợp lệ).
* **Thông báo bất đồng bộ đáng tin cậy:** Gửi vé QR qua Email / In-App / Mock SMS, nhắc giờ chiếu và báo hủy/đổi suất chiếu qua RabbitMQ + **Transactional Outbox** + Retry/DLQ + chống gửi trùng (`processed_messages`).

---

## 2. Target Architecture

Hệ thống đi theo hướng **Microservices** gồm **API Gateway + Eureka Server + 4 Services độc lập**, giao tiếp liên service **bất đồng bộ qua RabbitMQ** (mỗi service giữ database/schema riêng và đồng bộ bản sao dữ liệu tối thiểu qua event):

```mermaid
flowchart LR
    Client["Client (Postman / Swagger / curl / k6)"] --> GW["API Gateway"]
    GW -. "Lookup" .-> EU["Eureka Server"]
    GW --> ID["identity-service"]
    GW --> EV["event-service"]
    GW --> BK["booking-service"]
    GW --> NT["notification-service"]

    ID -. "Outbox" .-> MQ["RabbitMQ (Topic + Retry/DLQ)"]
    EV -. "Outbox" .-> MQ
    BK -. "Outbox" .-> MQ
    MQ --> BK
    MQ --> EV
    MQ --> NT

    BK --- RD[("Redis")]
    BK --- PG[("PostgreSQL (DB per Service)")]
```

| Service | Responsibility |
| :--- | :--- |
| **`discovery-server`** | **Eureka Server** — service registry & heartbeat cho các service |
| **`api-gateway`** | Routing, verify access JWT, edge rate limit, CORS, truyền `traceparent` |
| **`identity-service`** | Users, roles, authentication, refresh token rotation, phát event `identity.*` |
| **`event-service`** | Cụm rạp, phòng chiếu, phim, **suất chiếu** (`showtimes`), sơ đồ ghế Standard/VIP/Couple, phát event `event.*` |
| **`booking-service`** | Local projections (`event_snapshot`, `seat_inventory`), giữ ghế TTL cho suất chiếu, bookings, payment adapter/webhook, QR tickets & check-in tại rạp, phát event `booking.*` / `ticket.*` |
| **`notification-service`** | Templates, gửi vé QR / nhắc giờ chiếu / báo đổi-hủy suất chiếu async, delivery logs, inbox API, chống gửi trùng |

*Lưu ý: Dự án **không xây dựng Frontend** — toàn bộ API, hiệu năng và luồng nghiệp vụ được kiểm thử và demo qua **Swagger UI · Postman/Bruno · `curl` · Testcontainers · `k6` · Grafana**.*

---

## 3. Core Tech Stack (Concept-Level)

* **Backend:** Java · Spring Boot · Spring Cloud (API Gateway, Eureka) · Spring Security · ORM/JPA · Validation · OpenAPI · MapStruct
* **Data & Messaging:** PostgreSQL (DBeaver) · Flyway · Redis · RabbitMQ *(Transactional Outbox, Retry/DLQ, Idempotent Consumer)*
* **Testing & Observability:** JUnit · Mockito · Testcontainers · WireMock · `k6` / Gatling · OpenTelemetry · Prometheus · Grafana · Loki · Tempo
* **DevOps:** Docker · Docker Compose · GitHub Actions · SonarQube · Trivy · Nginx · Kubernetes · Terraform

---

## 4. Evolution Milestones

| Tag | Goal |
| :--- | :--- |
| **`v1.0-core-cli`** | 4 package nghiệp vụ, PostgreSQL 3NF trên DBeaver, JDBC thuần, GA Booking State Machine |
| **`v2.0-rest-jpa`** | Multi-module REST API, Flyway, DTO/MapStruct, RFC 7807, OpenAPI, Indexing & `0 N+1` |
| **`v3.0-microservices-mq`** | Tách **4 services + Eureka + API Gateway**, RabbitMQ Outbox/Retry/DLQ, JWT + Refresh Rotation + IDOR, Reserved Seating, Late Payment, QR Check-in, ShedLock |
| **`v4.0-devops-observability`** | Docker multi-stage non-root, Compose full stack (+ WireMock Payment), CI/CD + Trivy, Resilience (Timeout/CB/Bulkhead), K8s probes/graceful shutdown, Expand-and-Contract, Grafana/Loki/Tempo |
| **`v5.0-flash-sale-scale`** | Multi-instance sau Gateway/Eureka, PG Primary/Replica, PgBouncer, `UUIDv7`/Keyset Pagination, Partitioning, Virtual Waiting Room (mở bán phim bom tấn), `k6` Stress Test & ADRs |

---

## 5. Planned Repository Structure

```text
event-ticketing/
├── backend/
│   ├── discovery-server/         # Eureka Server
│   ├── api-gateway/              # API Gateway
│   ├── common-contracts/         # Event payload contracts & shared infra helpers
│   ├── identity-service/         # Auth, users, roles, refresh_tokens
│   ├── event-service/            # Cinemas, screens, movies, showtimes, seat maps
│   ├── booking-service/          # Inventory projection, holds, payment port, QR tickets
│   └── notification-service/     # Templates, delivery logs, MQ consumers
├── infra/                        # Docker Compose, K8s, Nginx, OTel/Grafana, WireMock, k6
├── docs/                         # Roadmaps, System Design & ADRs
├── .gitignore
└── README.md
```

---

## 6. Documentation Index

| Document | Purpose |
| :--- | :--- |
| [event_ticketing_skill_application.md](./docs/event_ticketing_skill_application.md) | **System Design chi tiết** cho `event-ticketing`: kiến trúc Gateway + Eureka + MQ, ERD, State Machines, Flash Sale estimation, DDL PostgreSQL, sequence diagram & lỗi kinh điển |
| [backend_roadmap.md](./docs/backend_roadmap.md) | Backend Roadmap *(5 Steps)*: Java/JVM, Request ➔ Object ➔ Response, Auth/Tokens/`refresh_token`, Concurrency, Redis, RabbitMQ, Resilience, Scale & DSA |
| [sql_roadmap.md](./docs/sql_roadmap.md) | SQL & PostgreSQL Roadmap *(7 Steps)*: luồng chạy logic & nội bộ PG, CRUD ➔ JOIN ➔ Window Fn ➔ Index/`EXPLAIN`/Locking/MVCC ➔ Scale/NoSQL/Cloud |
| [devops_roadmap.md](./docs/devops_roadmap.md) | DevOps Roadmap *(6 Steps)*: Linux, Docker/Compose, CI/CD & Security, Proxy/TLS, Kubernetes, Observability/IaC/DR/FinOps |
| [git_roadmap.md](./docs/git_roadmap.md) | Git Roadmap *(5 Steps)*: local vs remote vs remote-tracking, `merge` vs `rebase`, `HEAD:main`, `rebase --onto`, 9 real-world cases & 4 push workflows |
