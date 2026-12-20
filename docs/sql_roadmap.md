# 🗄️ SQL & PostgreSQL Roadmap (7 Steps)

> Lộ trình 7 bước đi từ nền tảng quan hệ đến mở rộng dữ liệu lớn, kết hợp cách một câu SQL **thực sự chạy bên trong database** và thực hành trực tiếp trên **PostgreSQL + DBeaver**.
>
> **Bộ tài liệu đồng hành:** [backend_roadmap.md](./backend_roadmap.md) · [devops_roadmap.md](./devops_roadmap.md) · [git_roadmap.md](./git_roadmap.md) · [event_ticketing_skill_application.md](./event_ticketing_skill_application.md).

---

## 🗺️ 7-Step Overview

```mermaid
flowchart LR
    S1["Step 1: Schema & CRUD"] --> S2["Step 2: Basic Query"]
    S2 --> S3["Step 3: Multi-Table"]
    S3 --> S4["Step 4: Transform & Agg"]
    S4 --> S5["Step 5: Advanced Query"]
    S5 --> S6["Step 6: Design & Ops"]
    S6 --> S7["Step 7: Scale & Beyond SQL"]
```

---

## 🔍 Core Foundation: How a SQL Query Executes

### A. Logical Execution Order (Different from Written Order)

```text
1. FROM / JOIN    (Xác định bảng & ghép dữ liệu)
2. WHERE          (Lọc từng dòng TRƯỚC khi gom nhóm)
3. GROUP BY       (Gom các dòng có cùng khóa thành nhóm)
4. HAVING         (Lọc nhóm SAU khi gom)
5. WINDOW FN      (Tính ROW_NUMBER, RANK, LAG, LEAD, SUM() OVER...)
6. SELECT         (Tính biểu thức, chọn cột, đặt alias)
7. DISTINCT       (Loại dòng trùng)
8. ORDER BY       (Sắp xếp — đến bước này mới dùng được alias của SELECT)
9. LIMIT / OFFSET (Cắt số dòng trả về)
```

> **3 lỗi hết ngay khi hiểu thứ tự này:** Không dùng được alias của `SELECT` trong `WHERE` · không đặt `COUNT(*)` trong `WHERE` (phải đặt ở `HAVING`) · `OFFSET 100000` vẫn phải quét & vứt đi 100,000 dòng trước khi trả 20 dòng.

### B. PostgreSQL Internal Execution Pipeline

```text
SQL text ──▶ [Parser] ──▶ [Analyzer / Rewrite] ──▶ [Planner / Optimizer] ──▶ [Executor]
                                                        (Ước tính cost,       (Quét Index/Table,
                                                         chọn Index & Join)    Join, Sort, Filter)
                                                                                    │
                                                       ┌────────────────────────────┴──────────────────────┐
                                                       ▼                                                   ▼
                                             [Shared Buffers (RAM)] ──(miss)──▶ [Disk]      [WAL khi ghi dữ liệu]
```

* **Parser:** Kiểm tra cú pháp, dựng cây cú pháp (AST).
* **Analyzer / Rewrite:** Kiểm tra tên bảng/cột/kiểu dữ liệu/quyền truy cập; mở rộng `VIEW`.
* **Planner / Optimizer:** Dùng **thống kê (`ANALYZE`)** để ước tính số dòng & chi phí ➔ chọn `Seq Scan` hay `Index Scan`, chọn `Nested Loop` / `Hash Join` / `Merge Join`.
* **Executor:** Đọc trang dữ liệu từ **Shared Buffers (RAM)** trước, không có mới đọc **Disk**. Mọi lệnh ghi đều ghi nhật ký **`WAL` (Write-Ahead Log)** trước để bảo đảm không mất dữ liệu khi sự cố nguồn.

---

## Step 1 — Database Fundamentals & CRUD

* **Cần học:**
  * Khái niệm Database, Schema, Table, Row, Column, **`NULL`** *(khác chuỗi rỗng `""` và số `0` — so sánh bằng `IS NULL`, không dùng `= NULL`!)*.
  * Kiểu dữ liệu chuẩn: Số nguyên (`INT`, `BIGINT`), số thực chính xác (**`NUMERIC`** cho tiền tệ — cấm `FLOAT`/`DOUBLE`), chuỗi (`VARCHAR`, `TEXT`), **`BOOLEAN`**, thời gian (**`TIMESTAMPTZ`** lưu UTC), `UUID`, `JSONB`.
  * Khóa & liên kết: **`PRIMARY KEY`**, **`FOREIGN KEY`** (`ON DELETE RESTRICT / CASCADE / SET NULL`), `UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK`.
  * Chuẩn hóa cơ bản **`1NF – 3NF`** để tránh dữ liệu trùng lặp và lệch khi cập nhật.
  * Thao tác DDL & DML: `CREATE / ALTER / DROP TABLE`, `INSERT ... RETURNING`, `UPDATE`, `DELETE`, **`TRUNCATE` vs `DELETE`**.
  * **DBeaver:** Tạo connection, phân biệt schema, xem **ER Diagram**, xem tab **DDL**, import/export CSV seed data, **bật `Manual Commit`** khi sửa dữ liệu tay.

---

## Step 2 — Basic Querying & Filtering

* **Cần học:**
  * `SELECT`, alias (`AS`), `DISTINCT`, `ORDER BY` (`ASC`/`DESC`, `NULLS FIRST/LAST`), `LIMIT / OFFSET`.
  * Toán tử lọc `WHERE`: `=`, `<>`, `<`, `>`, `BETWEEN`, `IN`, `LIKE` / `ILIKE`, `AND` / `OR` / `NOT` *(chú ý độ ưu tiên ngoặc!)*, `IS NULL` / `IS NOT NULL`.
  * **`GROUP BY`** (gom nhóm) và **`HAVING`** (lọc sau khi gom — phân biệt rõ với `WHERE`).
  * Quy tắc an toàn: luôn dùng tham số hóa (`PreparedStatement`) thay vì nối chuỗi input người dùng (chống SQL Injection).

---

## Step 3 — Combining Multiple Tables & Sets

* **Cần học:**
  * **`INNER JOIN`**, **`LEFT JOIN`**, **`RIGHT JOIN`**, **`FULL OUTER JOIN`**, **`CROSS JOIN`**, **`SELF JOIN`** *(ví dụ cây danh mục / nhân viên–quản lý)*.
  * Cách chọn **bảng lái** và tránh lỗi phổ biến: đặt điều kiện lọc của bảng phải vào `WHERE` làm `LEFT JOIN` vô tình biến thành `INNER JOIN`!
  * **Lỗi nhân bản dòng (Fan-out / Cartesian explosion):** Hiểu vì sao `JOIN` 2 bảng `1-N` cùng lúc làm `SUM`/`COUNT` bị gấp đôi sai lệch.
  * **Phép toán tập hợp:** `UNION` *(loại trùng — có sort/hash)* vs **`UNION ALL`** *(giữ nguyên — nhanh hơn)*, `INTERSECT`, `EXCEPT`.

---

## Step 4 — Data Transformation & Aggregation

* **Cần học:**
  * **Hàm tổng hợp:** `COUNT(*)` vs `COUNT(col)` *(bỏ qua `NULL`)*, `SUM`, `AVG`, `MIN`, `MAX`, `STRING_AGG` / `ARRAY_AGG`.
  * **Tổng hợp có điều kiện:** **`CASE WHEN ... THEN ... ELSE ... END`**, **`FILTER (WHERE ...)`** *(đếm nhiều trạng thái trong 1 lần quét bảng)*, `ROLLUP` / `CUBE` *(báo cáo tổng phụ)*.
  * **Xử lý `NULL`:** `COALESCE`, `NULLIF` *(vd chống chia cho 0!)*.
  * **Hàm xử lý chuỗi:** `LOWER`/`UPPER`, `TRIM`, `SUBSTRING`, `REPLACE`, `CONCAT`, `SPLIT_PART`, regex cơ bản.
  * **Hàm xử lý số:** `ROUND`, `FLOOR`, `CEIL`, `ABS`, `MOD`, ép kiểu `CAST` (`::`).
  * **Hàm ngày giờ (`TIMESTAMPTZ`):** `now()`, `CURRENT_TIMESTAMP`, **`DATE_TRUNC`** *(gom theo ngày/tuần/tháng)*, `EXTRACT`, phép toán với `INTERVAL`, chuyển múi giờ (`AT TIME ZONE`).
  * **Xử lý `JSONB` cơ bản trong PostgreSQL:** `->`, `->>`, `@>`, `jsonb_build_object`.

---

## Step 5 — Advanced Queries & Analytics

* **Cần học:**
  * **Subquery:** Scalar subquery, Inline view, **Correlated subquery** *(hiểu chi phí chạy lặp từng dòng!)*.
  * **`EXISTS` / `NOT EXISTS` vs `IN` / `NOT IN`:** Luôn cẩn thận **`NOT IN`** khi tập con có khả năng trả `NULL` *(sẽ trả về 0 dòng ngoài ý muốn!)*.
  * **CTE (`WITH ... AS`)** và **Recursive CTE (`WITH RECURSIVE`)** *(duyệt cây danh mục, sơ đồ tổ chức, chuỗi ngày liên tục)*.
  * **`LATERAL` Join:** Cho subquery ở `FROM` tham chiếu cột của bảng bên trái *(vd lấy 3 đơn mới nhất của từng user)*.
  * **Window Functions** *(tính toán qua cửa sổ dòng mà **không làm mất dòng** như `GROUP BY`)*:
    * Xếp hạng: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE()`.
    * So sánh dòng trước/sau: **`LAG()`**, **`LEAD()`**, `FIRST_VALUE()`, `LAST_VALUE()`.
    * Cộng dồn / trung bình trượt: `SUM() OVER (PARTITION BY ... ORDER BY ... ROWS BETWEEN ...)`.

---

## Step 6 — Database Design, Tuning & Operations

* **Cần học:**
  * **Constraint & Tính toàn vẹn:** Khi nào ràng buộc ở DB (`CHECK`, `UNIQUE`, `FK`, **Partial Unique Index** — nhớ predicate phải `IMMUTABLE`, cấm `now()`!) thay vì chỉ `if` trong code.
  * **View & Materialized View:** Khác biệt dữ liệu ảo vs dữ liệu tính sẵn (`REFRESH MATERIALIZED VIEW CONCURRENTLY`).
  * **Metadata & System Catalogs:** Khám phá schema/index/kích thước bảng/query đang chạy qua **`information_schema`**, **`pg_catalog`**, **`pg_stat_activity`**, **`pg_locks`**, **`pg_stat_user_tables`**, **`pg_stat_statements`**.
  * **Indexing chuyên sâu:**
    * **B-Tree** (`=`, `<`, `>`, `BETWEEN`, `ORDER BY`) · **Composite Index** *(quy tắc Leftmost Prefix)* · **Partial Index** · **Covering Index (`INCLUDE`)** · **GIN / `pg_trgm`** *(JSONB, mảng, full-text / gần đúng)* · **Hash / GiST / BRIN** *(BRIN rất nhẹ cho bảng time-series cực lớn)*.
    * Biết lúc **không** nên đánh index *(bảng nhỏ, cột ít giá trị khác biệt, bảng ghi liên tục)*.
  * **Đọc `EXPLAIN (ANALYZE, BUFFERS)` trên DBeaver (`Ctrl+Shift+E`):** `Seq Scan` vs `Index Scan` vs `Index Only Scan` vs `Bitmap Heap Scan`, `estimated` vs `actual rows`, `shared hit` (RAM) vs `read` (disk), diệt **N+1 Query** sinh từ ORM.
  * **Transaction, Isolation & Locking:**
    * **ACID**; Isolation Levels (`READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE` + retry lỗi `40001`).
    * Dị thường: *Lost Update*, *Non-Repeatable Read*, *Phantom Read*, *Write Skew*.
    * **Atomic Conditional Update** · **`FOR UPDATE` / `NOWAIT` / `SKIP LOCKED`** · **sắp xếp ID trước khi khóa nhiều dòng** (chống Deadlock).
    * Thực hành trên DBeaver: mở 2 tab (`Manual Commit`) tự tái hiện *Lost Update* & *Deadlock*.
  * **Vận hành PostgreSQL & Migration an toàn:**
    * **MVCC, Bloat & Autovacuum** *(cơ chế dead tuples khi `UPDATE`/`DELETE` nhiều)*.
    * **Flyway**, **Expand-and-Contract**, **`CREATE INDEX CONCURRENTLY`** *(ngoài transaction block)*, thêm `NOT NULL` 2 pha (`NOT VALID` ➔ `VALIDATE`).
    * Stored Procedure / Function / Trigger *(biết ưu–nhược: chỉ dùng khi thật sự cần, tránh giấu business logic khó debug)*.
    * **Backup & Restore:** `pg_dump` / `pg_restore`, khái niệm **PITR** *(Point-in-Time Recovery qua WAL archiving)*.

---

## Step 7 — Big Data Scaling, NoSQL & Cloud

* **Cần học:**
  * **Phân trang & ID ở bảng trăm triệu dòng:** **Keyset (Cursor) Pagination** thay `OFFSET` lớn; dùng **ID tăng dần theo thời gian** (`UUIDv7` / `TSID` / `BIGINT`) thay `UUIDv4` (giảm phân mảnh B-Tree).
  * **Mở rộng trong PostgreSQL:**
    * **Replication & Read/Write Splitting:** Primary (ghi) + Read Replicas (đọc), xử lý *replication lag* & *Read-your-own-writes*.
    * **Connection Pooling:** **PgBouncer** khi nhiều app instances cùng kết nối DB.
    * **Partitioning:** Chia bảng logic theo **Range** (thời gian — dễ `DROP PARTITION`), **List** hoặc **Hash**.
    * **Clustering:** `CLUSTER` sắp xếp vật lý theo index *(khái niệm & trade-off lock)*; **Database Cluster / HA failover**.
    * **Sharding:** Chia dữ liệu sang nhiều máy chủ vật lý theo *shard key* (đánh đổi *hotspot* vs *cross-shard query*).
  * **NoSQL — Khi nào dùng thay / song song SQL?**
    * *Key-Value* (**Redis** — cache, session, rate limit, atomic counter)
    * *Document* (**MongoDB** — dữ liệu cấu trúc linh hoạt, ít join)
    * *Search Engine* (**OpenSearch / Elasticsearch** — full-text, facets, lọc phức tạp)
    * *Wide-Column* (**Cassandra / ScyllaDB** — ghi cực lớn theo time-series/key)
  * **Big Data & Analytics (tách khỏi OLTP):** Hiểu **OLTP vs OLAP**, Data Warehouse (**ClickHouse / BigQuery / Snowflake**), **Columnar Storage**, khái niệm **ETL/ELT & CDC** (đẩy dữ liệu từ PG sang kho phân tích không làm nghẽn DB chính).
  * **Cloud Database:** Managed DB (RDS / Cloud SQL), Multi-AZ, Read Replica tự động, automated backup, chi phí storage/IOPS.

---

## 🧩 Data Structures & Algorithms Behind SQL

* **B-Tree / B+Tree & Binary Search:** Nền tảng mọi index mặc định & Keyset Pagination.
* **Hash Table & Merge Sort:** `Hash Join`, `Merge Join`, `GROUP BY`, `ORDER BY`, `DISTINCT`.
* **Inverted Index & Trigram:** `GIN` / `pg_trgm` / OpenSearch full-text.
* **MVCC Version Chain & Wait-for Graph:** Đọc snapshot không chặn ghi & phát hiện deadlock.
* **Deterministic Sort:** Khóa nhiều dòng theo thứ tự ID cố định để tránh deadlock.
* **Consistent Hashing:** Phân tán dữ liệu khi Sharding.

---

## 📚 Recommended Resources

* *Learning SQL* (Alan Beaulieu) — mạch học chuẩn từ Step 1 ➔ Step 5.
* *SQL Performance Explained / Use The Index, Luke* (Markus Winand) — hiểu tận gốc Index & Execution Plan.
* *PostgreSQL Official Documentation* (Indexes, Window Functions, Concurrency Control/MVCC, Partitioning).
* *PostgreSQL Internals* (Egor Rogov) — đào sâu bên trong Step 6–7.
* *DBeaver Official Docs* (ER Diagram, Execution Plan, Manual Commit).
