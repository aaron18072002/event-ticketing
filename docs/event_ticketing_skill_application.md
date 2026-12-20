# 🎟️ System Design & Roadmap Application: `event-ticketing`

> Tài liệu này tập trung **System Design thực chiến** và cách áp dụng 4 roadmap vào dự án **`event-ticketing` — hệ thống đặt vé rạp chiếu phim (Cinema / Movie Ticketing)**:
> [backend_roadmap.md](./backend_roadmap.md) · [sql_roadmap.md](./sql_roadmap.md) · [devops_roadmap.md](./devops_roadmap.md) · [git_roadmap.md](./git_roadmap.md).
>
> **Kiến trúc mục tiêu:** **API Gateway + Eureka Server + 4 Services độc lập (`identity`, `event`, `booking`, `notification`) kết nối async với nhau qua Message Queue (RabbitMQ)**. Kiểm thử/demo bằng **Swagger UI · Postman/Bruno · `curl` · Testcontainers · `k6`**.
>
> **Ánh xạ nghiệp vụ rạp chiếu phim vào 4 modules:** `event-service` quản lý **rạp (`cinemas`), phòng chiếu (`screens`), sơ đồ ghế (Standard / VIP / Couple), phim (`movies`) và suất chiếu (`showtimes`)** · `booking-service` quản lý giữ ghế có TTL, đặt vé suất chiếu, thanh toán/Late Payment & soát vé QR tại cửa phòng chiếu. *(Bản `v1–v2` khởi đầu đơn giản theo số lượng ghế trống mỗi suất chiếu; `v3–v5` lên full sơ đồ ghế Reserved Seating + QR Check-in.)*

---

## 1. System Design Architecture: API Gateway + Eureka + Async MQ

### 1.1 High-Level Architecture Diagram

```mermaid
flowchart TB
    Client["Client (Postman / Swagger / App / k6)"] --> GW["API Gateway (Routing, Auth Check, Rate Limit)"]
    GW -. "Service Lookup" .-> EU["Eureka Server (Service Discovery)"]

    GW --> ID["identity-service"]
    GW --> EV["event-service"]
    GW --> BK["booking-service (Holds, Payment Port, QR)"]
    GW --> NT["notification-service"]

    ID -. "Register / Heartbeat" .-> EU
    EV -. "Register / Heartbeat" .-> EU
    BK -. "Register / Heartbeat" .-> EU
    NT -. "Register / Heartbeat" .-> EU

    ID --- IDDB[("identity_db (PostgreSQL)")]
    EV --- EVDB[("event_db (PostgreSQL)")]
    BK --- BKDB[("booking_db (PostgreSQL)")]
    NT --- NTDB[("notification_db (PostgreSQL)")]

    BK --- RD[("Redis")]
    EV --- RD
    GW --- RD

    BK -- "HTTP + Timeout + CB" --> PGW["Payment Gateway (WireMock)"]
    PGW -- "Signed Webhook (HMAC)" --> GW

    ID -. "Outbox Relay" .-> MQ["RabbitMQ (Topic Exchange + Retry/DLQ)"]
    EV -. "Outbox Relay" .-> MQ
    BK -. "Outbox Relay" .-> MQ

    MQ --> NT
    MQ --> BK
    MQ --> EV
```

### 1.2 Infrastructure Component Responsibilities

| Thành phần | Trách nhiệm | Lưu ý System Design |
| :--- | :--- | :--- |
| **API Gateway** | Cửa ngõ duy nhất: routing `/api/v1/auth/**`, `/events/**`, `/bookings/**`, `/notifications/**`, verify Access JWT *(gắn header `X-User-Id`, `X-Roles`)*, CORS, Edge Rate Limit, correlation `traceparent` | Downstream vẫn phải kiểm tra **ownership (IDOR)** — không tin mù nếu mạng nội bộ bị lộ |
| **Eureka Server** | Service Registry: 4 services tự đăng ký lúc khởi động, gửi **heartbeat** định kỳ; Gateway dùng tên logic (`lb://booking-service`) để cân bằng tải qua nhiều instance | Chú ý **stale registry** khi 1 pod chết đột ngột (cần graceful deregister + retry/timeout phía Gateway) |
| **RabbitMQ** | Xương sống **giao tiếp async** giữa 4 services qua `Topic Exchange` + **Bucketed Retry Queues** (`retry.10s.q`, `retry.60s.q`) + **DLQ** | Mọi producer ghi **`outbox_events`** trong cùng local DB TX; mọi consumer lưu **`processed_messages`** chống xử lý trùng |
| **Database per Service** | Mỗi service sở hữu **database (hoặc schema) riêng** — cấm service này query/join thẳng DB của service khác | Dùng **Eventual Consistency** qua sự kiện RabbitMQ để đồng bộ bản sao dữ liệu tối thiểu cần đọc |
| **Redis** | Cache sự kiện hot, Edge Rate Limit ở Gateway, blacklist `jti` khi logout, Virtual Waiting Room (`ZSet`) lúc Flash Sale | Chỉ tăng tốc & lọc tải — **PostgreSQL vẫn là chốt chặn cuối cho ghế, tiền, vé** |

### 1.3 Async Messaging Matrix Across 4 Services (RabbitMQ)

| Service | Bảng sở hữu | Events phát ra (`Outbox ➔ MQ`) | Events tiêu thụ (Async) | Dữ liệu bản sao (Local Projection) |
| :--- | :--- | :--- | :--- | :--- |
| **`identity-service`** | `users`, `roles`, `user_roles`, `refresh_tokens`, `outbox_events` | `identity.user.registered`, `identity.password.reset_requested` | — | — |
| **`event-service`** | `venues` *(rạp/phòng chiếu)*, `events` *(phim/suất chiếu)*, `event_schedules`, `ticket_tiers` *(loại ghế Standard/VIP/Couple)*, `seat_sections`, `seats`, `event_seats` *(ghế theo suất chiếu)*, `outbox_events` | `event.published`, `event.tier.updated`, `event.seat_map.created`, `event.cancelled`, `event.schedule_changed` | `booking.confirmed` *(cập nhật thống kê bán)*, `booking.expired`, `booking.refunded` *(chỉ nếu giữ read-view tổng hợp)* | — |
| **`booking-service`** | `bookings`, `booking_items`, `seat_holds`, `seat_inventory`, `event_snapshot`, `payments`, `payment_events`, `tickets`, `idempotency_keys`, `outbox_events`, `processed_messages` | `booking.created`, `booking.confirmed`, `booking.expired`, `booking.cancelled`, `booking.refunded`, `booking.late_payment_detected`, `ticket.issued` | `event.published`, `event.tier.updated`, `event.seat_map.created` *(khởi tạo tồn vé/ghế local)*, `event.cancelled` *(hủy & hoàn tiền hàng loạt)* | **`event_snapshot`** (tên, khung giờ bán, giá vé) + **`seat_inventory`** (trạng thái `AVAILABLE/HELD/SOLD` của từng ghế/quota GA) |
| **`notification-service`** | `notification_templates`, `notification_logs`, `user_contact_projection`, `processed_messages` | `notification.delivery_failed` *(tùy chọn)* | `identity.*`, `event.cancelled`, `event.schedule_changed`, `booking.confirmed`, `booking.expired`, `booking.refunded`, `ticket.issued` | **`user_contact_projection`** (email, tên hiển thị cập nhật từ `identity.*`) |

> [!IMPORTANT]
> **Trade-off System Design cực quan trọng khi kết nối 100% async bằng MQ**
> - **Vấn đề:** Khi user bấm giữ ghế ở `booking-service`, bạn **không được** gọi sang `event-service` kiểu *"gửi event rồi ngồi chờ vô hạn"* — vừa chậm vừa dễ race condition!
> - **Cách giải quyết sạch theo đúng hướng async-first:** Khi `event-service` publish sự kiện (`event.published` / `event.seat_map.created` / `event.tier.updated`), RabbitMQ đẩy xuống cho **`booking-service` tự lưu bản sao `event_snapshot` & `seat_inventory`** ngay trong `booking_db`. Nhờ vậy lúc mở bán Flash Sale:
>   - `booking-service` **tự giữ ghế + trừ quota + tính giá cục bộ bằng ACID Transaction cực nhanh** (không phụ thuộc `event-service` đang sống hay chết!).
>   - **Đánh đổi (Eventual Consistency):** Khi organizer đổi giá ở `event-service`, mất vài chục ms–vài giây `booking-service` mới cập nhật giá mới. Vì vậy luôn lưu **`price_version` / snapshot giá** trên mỗi `booking_item` và có cảnh báo khi sửa sự kiện đang `ON_SALE`.
> - **Khởi đầu thông minh:** Có thể code `v1.0–v2.0` gọn trong **1 repo multi-module** (cùng tư duy ranh giới), rồi đến `v3.0` bật trọn bộ **Eureka + API Gateway + RabbitMQ** để thấy rõ *nỗi đau & lợi ích* của Microservices!

---

## 2. Core ERD & State Machines

### 2.1 ERD (Database-per-Service Ownership)

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    USERS ||--o{ REFRESH_TOKENS : owns

    VENUES ||--o{ SEAT_SECTIONS : contains
    SEAT_SECTIONS ||--o{ SEATS : defines
    VENUES ||--o{ EVENTS : hosts
    EVENTS ||--o{ TICKET_TIERS : defines_ga
    EVENTS ||--o{ EVENT_SEATS : defines_reserved
    SEATS ||--o{ EVENT_SEATS : mapped_to

    EVENT_SNAPSHOT ||--o{ SEAT_INVENTORY : tracks_in_booking
    BOOKINGS ||--|{ BOOKING_ITEMS : contains
    BOOKINGS ||--o{ SEAT_HOLDS : locks
    BOOKINGS ||--o{ PAYMENTS : paid_by
    PAYMENTS ||--o{ PAYMENT_EVENTS : logs_webhook
    BOOKINGS ||--o{ TICKETS : issues

    NOTIFICATION_TEMPLATES ||--o{ NOTIFICATION_LOGS : renders

    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar status
    }
    EVENTS {
        uuid id PK
        uuid organizer_id
        uuid venue_id FK
        varchar title
        varchar sale_mode
        varchar status
        timestamptz sale_start_at
    }
    SEAT_INVENTORY {
        uuid id PK
        uuid event_id
        uuid ref_id
        varchar kind
        numeric unit_price
        int available_qty
        varchar status
        bigint version
    }
    BOOKINGS {
        uuid id PK
        uuid user_id
        uuid event_id
        varchar booking_code UK
        varchar status
        numeric total_amount
        char currency
        timestamptz expires_at
        timestamptz created_at
    }
    SEAT_HOLDS {
        uuid id PK
        uuid booking_id FK
        uuid seat_inventory_id FK
        varchar status
        timestamptz expires_at
    }
    PAYMENTS {
        uuid id PK
        uuid booking_id FK
        varchar provider_ref UK
        numeric amount
        varchar status
    }
    TICKETS {
        uuid id PK
        uuid booking_id FK
        varchar ticket_code UK
        varchar qr_signature
        varchar status
        timestamptz checked_in_at
    }
    OUTBOX_EVENTS {
        uuid id PK
        varchar routing_key
        jsonb payload
        varchar status
        timestamptz next_attempt_at
    }
    PROCESSED_MESSAGES {
        uuid message_id PK
        varchar consumer_name
        timestamptz processed_at
    }
```

### 2.2 State Machines

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PUBLISHED : Organizer approves
    PUBLISHED --> ON_SALE : Reaches sale_start_at
    ON_SALE --> SOLD_OUT : Quota or seats exhausted
    SOLD_OUT --> ON_SALE : Refund or hold expired
    ON_SALE --> ENDED : Event ended
    SOLD_OUT --> ENDED : Event ended
    PUBLISHED --> CANCELLED : Event cancelled
    ON_SALE --> CANCELLED : Event cancelled
    SOLD_OUT --> CANCELLED : Event cancelled
```

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT : Hold seats or reserve GA quota
    PENDING_PAYMENT --> CONFIRMED : Payment succeeds before expiry
    PENDING_PAYMENT --> CANCELLED : User cancels (release seats)
    PENDING_PAYMENT --> EXPIRED : Past expires_at (release seats)
    EXPIRED --> LATE_PAYMENT_REVIEW : Late SUCCESS webhook received
    LATE_PAYMENT_REVIEW --> CONFIRMED : Seats still available (re-allocate)
    LATE_PAYMENT_REVIEW --> REFUND_PENDING : Seats already sold to another user
    CONFIRMED --> REFUND_PENDING : Event cancelled or refund requested
    REFUND_PENDING --> REFUNDED : Refund succeeds (release seats if allowed)
```

### 2.3 Required Domain Invariants
* **`identity`:** Email duy nhất (`LOWER(email)`), mật khẩu hash BCrypt/Argon2, `refresh_token` lưu hash + `family_id`.
* **`event`:** Chỉ mở bán khi `ON_SALE` và đúng khung giờ UTC; cấm đổi sơ đồ ghế khi đã có vé bán.
* **`booking`:** **Zero-trust client** (lấy `userId` từ Gateway/Token, tự tính giá từ `event_snapshot`/`seat_inventory` và lưu snapshot vào `booking_items`); 1 ghế tối đa 1 hold `ACTIVE`; 1 QR check-in đúng 1 lần; không bỏ qua **Late Payment**.
* **`notification`:** Lỗi gửi mail/SMS không bao giờ làm fail booking; retry có dedup `processed_messages`.

---

## 3. Evolution Plan (5 Git Tags) & Deep System Design

| Git Tag | Triển khai chính (BE + SQL + DevOps) | Kiểm chứng (Definition of Done) |
| :--- | :--- | :--- |
| **`v1.0-core-cli`** | 4 package (`identity`, `event`, `booking`, `notification`), schema 3NF trên DBeaver, JDBC thuần, `BigDecimal`/`TIMESTAMPTZ`, Showtime Booking State Machine | Unit Test tiền tệ & State Machine; `0` SQL Injection / leak |
| **`v2.0-rest-jpa`** | Multi-module Spring Boot REST API, Flyway, DTO/MapStruct, RFC 7807, OpenAPI, Index + `EXPLAIN (ANALYZE, BUFFERS)` | Slice tests trên PG thật; **`0 N+1 Query`**; có ảnh/log `EXPLAIN` trước/sau |
| **`v3.0-microservices-mq`** | Tách **4 services + Eureka Server + API Gateway**, Database-per-Service, **RabbitMQ Outbox (`SKIP LOCKED`) + Bucketed Retry + DLQ + Idempotent Consumer**, JWT + Refresh Rotation + IDOR, **Reserved Seating + Hold TTL**, Payment Webhook + Late Payment, QR Check-in, ShedLock | 200 luồng tranh 5 ghế (`0 double-booking`, `0 deadlock`); tắt RabbitMQ 60s vẫn **`0 lost event`**; tắt `event-service` mà `booking-service` vẫn giữ ghế được từ local projection! |
| **`v4.0-devops-observability`** | Multi-stage non-root Dockerfiles, Compose trọn bộ (+ Eureka, Gateway, PG, Redis, RabbitMQ, **WireMock Payment**), GitHub Actions + Testcontainers + Trivy, Timeout/CB/Bulkhead, K8s probes + graceful shutdown, **Expand-and-Contract**, Grafana + Prometheus + Loki + Tempo (`traceparent` xuyên Gateway ➔ Service ➔ MQ) | Restart pod `502 = 0`; WireMock lỗi không sập `event`/`booking`; truy vết 1 booking xuyên suốt mọi service < 5 phút |
| **`v5.0-flash-sale-scale`** | Multi-instance sau Gateway/Eureka (2–3 replicas `booking-service`), PG Primary + Read Replica (*Read-your-own-writes*), PgBouncer, `UUIDv7`/`TSID` + Keyset Pagination, Partition `outbox_events`/`notification_logs`, **Virtual Waiting Room (Redis `ZSet`)**, `k6` Flash Sale Stress Test | Báo cáo `k6` trước/sau đạt SLO (`0 overselling`, `p99 < 250ms`); tối thiểu **2 ADR** trong `docs/adr/` |

### Back-of-the-Envelope Example: Blockbuster Movie Premiere Flash Sale (100k Seats / 200k Users)
* **Kịch bản:** Mở bán đồng loạt vé suất chiếu sớm phim bom tấn (vd **500 suất chiếu × 200 ghế = 100,000 ghế**), **200,000 users** đổ vào chọn ghế giờ vàng tối cuối tuần.
* **Read Peak:** 200k user F5 mỗi 10s ≈ **20,000 RPS** ➔ **Redis Cache / snapshot JSON mỗi 1–2s** ở `event-service` + Gateway cache header ngắn *(không cho 20k RPS chạm DB!)*.
* **Write Peak:** Nếu thả tự do, 50k hold dồn 10s (~**5,000 RPS write**) vào các suất chiếu hot ➔ **Virtual Waiting Room** ở Gateway/Redis `ZSet` cấp admission token thả đều **500–1,000 user/s** vào `booking-service`.
* **Redis RAM:** 100k ghế (~2 MB dạng Hash/Bitmap) + 200k waiting room (~20 MB) + rate limit/jti vài chục MB ➔ nút thắt là **hot-key / CPU**, không phải RAM!
* **PostgreSQL 3 năm** *(giả định chuỗi rạp 100 suất/ngày × TB 80 vé = ~2.9M vé/năm)*: ~**8.7M `tickets`**, **~4M `bookings`**, **~18M `notification_logs`**, **35M+ `outbox_events`** *(nếu không dọn!)* ≈ **35–55 GB** data/index nóng ➔ **Range Partition + job archive/drop outbox** + autovacuum mạnh cho bảng `seat_inventory` & `outbox_events`.
* **RabbitMQ vs Kafka:** Giữ **RabbitMQ** cho event liên service (`booking` / `event` / `notification`), retry/DLQ; chỉ thêm **Kafka** nếu cần analytics/clickstream quy mô lớn hoặc replay lịch sử nhiều ngày.
* **CAP / PACELC:** Giữ ghế / Payment / Check-in chọn **CP**; Đồng bộ `event` ➔ `booking`, catalog, search, notification chọn **AP (Eventual Consistency)**.
* **SLO & DR:** `booking-service` availability ≥ `99.95%`, `p99 < 250ms`, **`0 overselling`**; có backup + diễn tập restore định kỳ (`RPO`/`RTO`).

---

## 4. Suggested Repository Structure (Backend Only)

```text
event-ticketing/
├── backend/
│   ├── pom.xml                           # Parent multi-module (hoặc Gradle settings)
│   ├── discovery-server/                 # Eureka Server
│   ├── api-gateway/                      # API Gateway (routing, JWT verify, edge rate limit)
│   ├── common-contracts/                 # Event payload contracts, ProblemDetail, UUIDv7 (KHÔNG nhét logic/entity!)
│   ├── identity-service/                 # Auth, users, roles, refresh_tokens, outbox
│   ├── event-service/                    # Cinemas, screens, movies, showtimes, seat maps, outbox
│   ├── booking-service/                  # event_snapshot, seat_inventory, holds, payment port, QR tickets, outbox
│   └── notification-service/             # Templates, delivery logs, user_contact_projection, MQ consumers
├── infra/
│   ├── docker-compose.yml                # PG, Redis, RabbitMQ, WireMock, Eureka, Gateway, Services, OTel stack
│   ├── k8s/                              # Deployments, Services, Probes, HPA
│   ├── nginx/  prometheus/  grafana/  otel/  wiremock/  k6/
└── docs/
    ├── backend_roadmap.md
    ├── sql_roadmap.md
    ├── devops_roadmap.md
    ├── event_ticketing_skill_application.md
    └── adr/                              # 0001-gateway-eureka-async-mq.md, 0002-local-projection-tradeoffs.md
```

---

## 5. SQL Reference, Sequence Flow & Classic Pitfalls

### 5.1 Core PostgreSQL DDL (Booking DB — Runnable in DBeaver)

```sql
CREATE SCHEMA IF NOT EXISTS booking;

CREATE TABLE booking.bookings (
    id              UUID PRIMARY KEY,                     -- time-ordered UUID (e.g. UUIDv7)
    user_id         UUID NOT NULL,                        -- logical ref -> identity-service
    event_id        UUID NOT NULL,                        -- logical ref -> event-service
    booking_code    VARCHAR(32) NOT NULL UNIQUE,
    status          VARCHAR(32) NOT NULL CHECK (status IN (
                        'PENDING_PAYMENT','CONFIRMED','CANCELLED',
                        'EXPIRED','LATE_PAYMENT_REVIEW','REFUND_PENDING','REFUNDED'
                    )),
    total_amount    NUMERIC(19,4) NOT NULL CHECK (total_amount >= 0),
    currency        CHAR(3) NOT NULL DEFAULT 'VND',
    expires_at      TIMESTAMPTZ NOT NULL,
    version         BIGINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bookings_pending_expires
    ON booking.bookings (expires_at)
    WHERE status = 'PENDING_PAYMENT';

CREATE INDEX idx_bookings_user_created_desc
    ON booking.bookings (user_id, created_at DESC, id DESC);

CREATE TABLE booking.seat_holds (
    id                UUID PRIMARY KEY,
    booking_id        UUID NOT NULL REFERENCES booking.bookings(id),
    seat_inventory_id UUID NOT NULL,
    status            VARCHAR(16) NOT NULL CHECK (status IN ('ACTIVE','CONVERTED','RELEASED','EXPIRED')),
    expires_at        TIMESTAMPTZ NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Chốt chặn vật lý chống 2 booking giữ cùng 1 ghế (KHÔNG dùng WHERE expires_at > now()!)
CREATE UNIQUE INDEX uq_seat_holds_active_seat
    ON booking.seat_holds (seat_inventory_id)
    WHERE status = 'ACTIVE';

CREATE TABLE booking.tickets (
    id              UUID PRIMARY KEY,
    booking_id      UUID NOT NULL REFERENCES booking.bookings(id),
    ticket_code     VARCHAR(40) NOT NULL UNIQUE,
    qr_signature    VARCHAR(128) NOT NULL,                -- HMAC-SHA256 / Ed25519
    status          VARCHAR(16) NOT NULL CHECK (status IN ('ISSUED','CHECKED_IN','VOIDED','REFUNDED')),
    checked_in_at   TIMESTAMPTZ,
    checked_in_by   UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE booking.outbox_events (
    id              UUID PRIMARY KEY,
    routing_key     VARCHAR(128) NOT NULL,
    traceparent     VARCHAR(128),                         -- nối OTel trace xuyên service -> MQ -> worker
    payload         JSONB NOT NULL,
    status          VARCHAR(16) NOT NULL CHECK (status IN ('PENDING','SENT','FAILED')),
    retry_count     INT NOT NULL DEFAULT 0,
    next_attempt_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_outbox_pending_next
    ON booking.outbox_events (next_attempt_at, created_at)
    WHERE status = 'PENDING';

CREATE TABLE booking.processed_messages (
    message_id      UUID NOT NULL,
    consumer_name   VARCHAR(64) NOT NULL,
    processed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (message_id, consumer_name)
);
```

```sql
-- 1) Outbox Relay đa instance không giẫm chân nhau
SELECT id, routing_key, traceparent, payload
FROM booking.outbox_events
WHERE status = 'PENDING' AND next_attempt_at <= now()
ORDER BY next_attempt_at ASC, created_at ASC
LIMIT 100
FOR UPDATE SKIP LOCKED;

-- 2) Khóa nhiều ghế theo thứ tự tăng dần chống Deadlock
SELECT id, status, unit_price
FROM booking.seat_inventory
WHERE id = ANY(:sortedSeatIds)
ORDER BY id ASC
FOR UPDATE NOWAIT;

-- 3) QR Check-in nguyên tử (2 cổng quét cùng lúc chỉ 1 cổng thắng)
UPDATE booking.tickets
SET status = 'CHECKED_IN', checked_in_at = now(), checked_in_by = :staffId
WHERE id = :ticketId AND status = 'ISSUED'
RETURNING id, checked_in_at;
```

### 5.2 Sequence Diagram: Async Flow (`event` ➔ `booking` ➔ `notification` + Late Payment)

```mermaid
sequenceDiagram
    actor C as Client
    participant GW as API Gateway
    participant EV as event-service
    participant MQ as RabbitMQ
    participant BK as booking-service
    participant PGW as Payment Gateway
    participant NT as notification-service

    EV->>MQ: event.published / seat_map.created (via Outbox)
    MQ->>BK: Sync event_snapshot & seat_inventory (dedup processed_messages)

    C->>GW: POST /api/v1/bookings/holds (seatIds, Idempotency-Key)
    GW->>BK: Route via Eureka (forward X-User-Id, traceparent)
    BK->>BK: Sort seatIds ASC + FOR UPDATE NOWAIT (local DB)
    BK-->>C: 201 Created (bookingId, expiresAt UTC)

    alt Payment succeeds before expiry
        PGW->>GW: Webhook (HMAC + providerEventId)
        GW->>BK: Forward webhook
        BK->>BK: 1 TX: CONFIRMED + tickets ISSUED + outbox
        BK-->>PGW: 200 OK
        BK->>MQ: booking.confirmed / ticket.issued (via Outbox)
        MQ->>NT: Dedup + send Email/In-App + Manual ACK
    else Late SUCCESS webhook (Booking already EXPIRED)
        PGW->>GW: Late Webhook
        GW->>BK: Forward webhook
        BK->>BK: 1 TX: LATE_PAYMENT_REVIEW + re-allocate or REFUND_PENDING + outbox
        BK-->>PGW: 200 OK
        BK->>MQ: booking.late_payment_detected / booking.refunded
        MQ->>NT: Notify user (apology / refund status)
    end
```

### 5.3 6 Classic `event-ticketing` Pitfalls to Avoid
1. **Stale Eureka Registry:** Pod `booking-service` tắt đột ngột nhưng Gateway vẫn route vào IP cũ vài chục giây ➔ bật graceful deregister, healthcheck chặt và timeout hợp lý.
2. **Quên độ trễ Eventual Consistency:** `event-service` vừa sửa giá/hủy event nhưng `booking-service` chưa xử lý event MQ ➔ lưu `price_version` trên booking & cảnh báo rõ khi sửa event đang `ON_SALE`.
3. **Deadlock chọn nhiều ghế:** Không `sort` ID tăng dần trước khi `FOR UPDATE`.
4. **2 cổng quét cùng 1 mã QR:** Đọc `status` lên Java rồi mới `UPDATE` thay vì conditional atomic `UPDATE`.
5. **RabbitMQ gửi trùng phát hành 2 vé / gửi 2 email:** Thiếu bảng `processed_messages` (Idempotent Consumer).
6. **Bỏ qua Late Payment hoặc để `outbox_events` phình vô hạn:** Luôn xử lý `LATE_PAYMENT_REVIEW` / `REFUND_PENDING` và định kỳ partition/dọn outbox.
