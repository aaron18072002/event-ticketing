# 🚀 Backend Roadmap (5 Steps)

> Lộ trình ngắn gọn để nắm **bức tranh lớn trước**. Chi tiết cài đặt sẽ đào kỹ ở phase **spec & plan** khi code từng tính năng.
>
> **Bộ tài liệu đồng hành:** [sql_roadmap.md](./sql_roadmap.md) *(SQL & luồng chạy query)* · [devops_roadmap.md](./devops_roadmap.md) *(Linux, Docker, CI/CD, K8s, Monitoring)* · [git_roadmap.md](./git_roadmap.md) *(local vs remote, merge vs rebase, refspec)* · [event_ticketing_skill_application.md](./event_ticketing_skill_application.md) *(System Design thực chiến với API Gateway + Eureka + MQ)*.

---

## 🗺️ Evolution Overview

```mermaid
flowchart LR
    S1["Step 1: Console & DB Basics"] --> S2["Step 2: REST API & Layers"]
    S2 --> S3["Step 3: Auth, Cache & Async MQ"]
    S3 --> S4["Step 4: Resilience & Production"]
    S4 --> S5["Step 5: Scale & Microservices"]
```

---

## Step 1 — Clean Java & Data Persistence

```text
[CLI] ──▶ [Service (Logic)] ──▶ [Repository (JDBC)] ──▶ [PostgreSQL]
```

* **Vấn đề:** Lưu trên RAM tắt app là mất; nhồi hết vào `main()` thì khó sửa và khó test.
* **Cần học:**
  * **Java chạy thế nào:** Code ➔ Bytecode ➔ JVM; Stack (biến cục bộ) vs Heap (object); *pass-by-value*; `String` bất biến (`StringBuilder`); OOP/SOLID cơ bản; Exception & `try-with-resources`.
  * **Dữ liệu chuẩn:** `BigDecimal` cho tiền *(so sánh bằng `compareTo()`)*, `Instant` (UTC) cho thời gian.
  * **Kết nối DB thuần:** `PreparedStatement` chống SQL Injection, transaction thủ công (`commit`/`rollback`). *(Chi tiết SQL xem [sql_roadmap.md](./sql_roadmap.md).)*
  * **Thói quen tốt:** Maven/Gradle, SLF4J logging, Unit Test (JUnit + AssertJ), Git cơ bản.
* **DSA đi kèm:** *Array / LinkedList* · *Hash Table* (`HashMap` + `equals`/`hashCode`) · *Call Stack*.

---

## Step 2 — REST API, Layered Architecture & Business Integrity

```text
[Client] ⇄ [Controller] ──▶ [Service (@Transactional)] ──▶ [Repository (ORM)] ──▶ [PostgreSQL + Flyway]
```

* **Vấn đề:** Nhiều người dùng truy cập qua HTTP; cần code có cấu trúc, dữ liệu không sai nghiệp vụ và kiểm soát được query.
* **Cần học:**
  * **1 request đi qua Java như thế nào:**
    1. Filter (CORS, Auth, gắn `traceId` vào log)
    2. `DispatcherServlet` tìm đúng endpoint
    3. **JSON ➔ Java Object** *(Deserialization)* & chuyển path/query params
    4. **Validation** *(sai dữ liệu nghiệp vụ — khác lỗi sai cú pháp JSON)*
    5. Controller ➔ Service ➔ Repository *(Bean là singleton nên **không lưu state chung** ở biến class)*
    6. **Java Object ➔ JSON** *(Serialization)*, hoặc bắt lỗi tập trung trả **RFC 7807 `ProblemDetail`**
  * **Cách Spring chạy ngầm:** DI (Constructor Injection), **Dynamic Proxy** *(vì sao `@Transactional` bị bỏ qua khi gọi hàm cùng class)*, Stream API & `Optional` *(chỉ dùng làm return type)*.
  * **Tư duy nghiệp vụ:** **Không tin dữ liệu client gửi** (giá tiền, `userId`, trạng thái luôn lấy/tính ở server); dùng **State Machine** chặn chuyển trạng thái sai; lưu **snapshot giá/tên** cho lịch sử; tách **DTO** khỏi **Entity**; chia code theo **module**.
  * **Testing & Migration:** Flyway *(tắt tự sửa bảng)*, Unit Test + test Controller/DB trên PostgreSQL thật (Testcontainers), OpenAPI/Swagger.
* **Công nghệ:** Spring Boot (Web MVC, JPA/ORM, Validation) · Jackson · MapStruct · Flyway · OpenAPI · ArchUnit.
* **DSA đi kèm:** *Trie / Tree* (match URL & parse JSON) · *State Machine (FSM)* · *Cycle Detection* (tránh module phụ thuộc vòng).

---

## Step 3 — Security, Concurrency, Caching & Message Queue

```text
                                      ┌──▶ [Redis] (Cache · Rate Limit · Lock)
[Client] ──▶ [Security / Auth] ──▶ [Service] ──▶ [PostgreSQL + Outbox]
                                      │                    │
                                      └──▶ [Scheduler]     ▼
                                                   [RabbitMQ + Retry/DLQ] ──▶ [Worker]
```

* **Vấn đề:** DB nghẽn vì đọc nhiều; gửi thông báo đồng bộ làm chậm API; nhiều người tranh 1 tài nguyên gây **bán lố / deadlock**; bấm đúp gây **trùng đơn**; mất sự kiện khi DB lưu xong nhưng gửi queue lỗi.
* **Cần học:**
  * **Xác thực & Phân quyền:**
    * *Stateful* (Session server/Redis) vs *Stateless* (Token có chữ ký) vs *Hybrid thực tế* (**Access Token ngắn hạn + Refresh Token hash lưu DB**).
    * *Các loại Token:* **Opaque random** *(thu hồi ngay, hợp làm `refresh_token`)* · **JWT/JWS** *(chỉ encode, không giấu mật khẩu/PII, hợp làm `access_token`)* · **JWE** *(mã hóa payload)* · **PASETO** *(ít bẫy hơn JWT)* · **API Key / HMAC** *(dùng cho webhook / server–server)*.
    * *Xử lý `refresh_token`:* Lưu hash + `family_id`; **xoay token mới (Rotation)** mỗi lần refresh; nếu token cũ bị gửi lại (**Reuse Detection**) thì khóa cả family; gửi cookie `HttpOnly; Secure; SameSite` hoặc header an toàn.
    * **RBAC + kiểm tra quyền sở hữu (IDOR)**, Rate Limiting.
  * **Đa luồng trong Java:** JMM (`happens-before`), `volatile` *(không atomic!)* vs `synchronized` vs `Atomic*` (CAS), `ConcurrentHashMap`, `ThreadPoolExecutor` *(tránh queue/thread vô hạn)*, `CompletableFuture`, nhớ gọi `ThreadLocal.remove()`.
  * **Chống trùng & đồng thời:** **`Idempotency-Key`**, khóa tài nguyên an toàn (*chi tiết locking/isolation ở [sql_roadmap.md](./sql_roadmap.md)*), xử lý sự kiện đến muộn/sai thứ tự.
  * **Cache (Redis):** Cache-Aside & xóa cache đúng lúc, tránh 3 lỗi (*Penetration / Stampede / Avalanche*), nhớ **DB mới là nơi giữ sự thật cuối cùng**.
  * **Message Queue (RabbitMQ):** Exchange / Queue / Routing, Manual ACK, **Retry theo từng hàng đợi thời gian** *(tránh kẹt head-of-line)* + **DLQ**, **Transactional Outbox** *(ghi nghiệp vụ + event chung 1 transaction DB)*, **Idempotent Consumer** *(chống xử lý trùng)*.
* **Công nghệ:** Spring Security · JWT/JWKS · Redis · RabbitMQ · ShedLock · Testcontainers.
* **DSA đi kèm:** *Hash / Crypto Signing* · *Token Bucket / Sliding Window* (Rate Limit) · *Skip List* (`ZSet`) · *Bloom Filter* · *Queue + Exponential Backoff & Jitter* · *Set* (`processed_messages`).

---

## Step 4 — Resilience, JVM Internals & Production Readiness

```text
[Gateway] ──▶ [Service] ──▶ [DB / Redis / MQ / API ngoài]  (+ Logs · Metrics · Traces)
```

* **Vấn đề:** Đối tác chậm kéo chết cả app; container bị kill vì hết RAM; khó biết code đang chậm ở chỗ nào trên server. *(Phần Docker, CI/CD, K8s, Monitoring tách riêng ở [devops_roadmap.md](./devops_roadmap.md).)*
* **Cần học:**
  * **Chịu lỗi (Resilience):** Luôn đặt **Timeout** khi gọi API ngoài; **Retry** *(chỉ thao tác idempotent)*, **Circuit Breaker** *(ngắt khi đối tác lỗi)*, **Bulkhead** *(cô lập lỗi)*, **Fallback**.
  * **JVM bên trong & Chỉnh pool:** Vùng nhớ (Heap Young/Old, Metaspace, Thread Stacks, Off-heap — *lý do hết RAM dù Heap chưa đầy*), cơ chế **GC** & pause time, **JIT warm-up**, chỉnh **Thread Pool** & **HikariCP** hợp lý, dùng `jcmd`/`jstack`/`JFR`.
  * **Quan sát từ phía code:** Log JSON có `traceId` (che PII), đẩy metric nghiệp vụ/queue lag, truyền `traceparent` xuyên API ➔ DB ➔ RabbitMQ ➔ Worker.
* **Công nghệ:** Resilience4j · WireMock *(giả lập lỗi)* · OpenTelemetry · Micrometer.
* **DSA đi kèm:** *Sliding Window* (Circuit Breaker) · *Semaphore / Bounded Queue* (Bulkhead) · *DAG* (Trace spans) · *Histogram* (`p95`/`p99`).

---

## Step 5 — High Scale, Microservices & Architectural Decisions

```text
[Clients] ──▶ [API Gateway] ──▶ [Eureka / Service Discovery] ──▶ [Services 1..N (Stateless)]
                                                                       ├──▶ [Redis Cluster]
                                                                       ├──▶ [RabbitMQ / Kafka]
                                                                       └──▶ [DBs (Primary / Replicas)]
```

* **Vấn đề:** Traffic đột biến; nhiều service cần nói chuyện ổn định mà không dính chặt vào nhau; phải cân bằng giữa tốc độ, tính nhất quán và chi phí.
* **Cần học:**
  * **Chống quá tải & Scale ngang:** App **stateless**, ước lượng RPS/RAM/đĩa 3–5 năm, **Load Shedding** (`429`/`503`) và **hàng đợi ảo (Waiting Room)**.
  * **Tách Microservices đúng cách:** **API Gateway** (routing, rate limit, auth), **Service Discovery (Eureka)**, **Database per Service**, **Eventual Consistency** & **Saga** *(có bước bù trừ khi lỗi)*.
  * **Message Queue vs Streaming:** Giữ **RabbitMQ** cho giao việc/retry/DLQ; chỉ thêm **Kafka** khi cần stream cực lớn hoặc đọc lại lịch sử.
  * **Profiling sâu:** Đọc **Heap Dump** (tìm memory leak), **Thread Dump** (tìm nghẽn lock), **Flame Graph** (tìm chỗ ngốn CPU / tạo rác GC).
  * **Tư duy kiến trúc:** **CAP / PACELC** theo từng luồng, **SLI / SLO / Error Budget**, **Chaos Test**, **FinOps**, viết **ADR**.
* **Công nghệ:** API Gateway · Eureka Server · Redis Cluster · Kafka *(khi cần)* · Eclipse MAT · `async-profiler` · `k6` / Gatling.
* **DSA đi kèm:** *Consistent Hashing* · *Append-only Log* (Kafka) · *Dominator Tree / Graph* (Heap Dump) · *HyperLogLog*.

---

## 📚 Recommended Resources

* **Java & JVM:** *Effective Java* · *Java Concurrency in Practice* · *Java Performance*
* **Cache, Queue & Auth:** *Redis Docs* · *RabbitMQ Reliability Guide* · *Spring Security in Action* · *Microservices Patterns*
* **System Design:** *Designing Data-Intensive Applications (DDIA)* · *Release It!* · *System Design Interview Vol. 1 & 2*
