# SDLC Workflow (`Software Development Life Cycle`) & Sample Prompts Guide

Tài liệu tham chiếu đầy đủ cho skill [SKILL.md](./SKILL.md): sơ đồ tổng quan 4 phase, cấu trúc **mỗi phase 1 folder + đúng 1 file `gate.json`**, quy tắc versioning bên trong `gate.json` (`version` + `history[]`), checklist từng bước và **prompt mẫu copy-paste** cho mọi tình huống.

---

## 1. End-to-End SDLC Workflow (4 Phases)

```mermaid
flowchart TD
    Start["Start Task"] --> CreateFolder["Create .work/SERVICE-TICKETn/01-req/"]
    CreateFolder --> P1["Phase 1 REQ: requirement_definition.md + 01-req/gate.json"]
    P1 --> G1{"Gate 1 Approved?"}
    G1 -- "Revise draft (keep version)" --> P1
    G1 -- "Yes: 01-req/gate.json APPROVED" --> P2["Phase 2 PLAN: 02-plan/plan.md + 02-plan/gate.json"]
    P2 --> G2{"Gate 2 Approved?"}
    G2 -- "Revise draft (keep version)" --> P2
    G2 -- "Update approved REQ (archive v1 in history, bump v2)" --> P1V2["Update 01-req/requirement_definition.md + bump 01-req/gate.json to v2"]
    P1V2 --> P2
    G2 -- "Yes: 02-plan/gate.json APPROVED" --> P3["Phase 3 CODING: code from 02-plan/plan.md + 03-coding/gate.json"]
    P3 --> G3{"Gate 3 Local Test Approved?"}
    G3 -- "Fix coding draft (keep version)" --> P3
    G3 -- "Update approved PLAN (archive v1 in history, bump v2)" --> P2V2["Update 02-plan/plan.md + bump 02-plan/gate.json to v2"]
    P2V2 --> P3
    G3 -- "Yes: 03-coding/gate.json APPROVED" --> P4["Phase 4 TESTING: unit tests from 02-plan/plan.md + 04-testing/gate.json"]
    P4 --> G4{"Gate 4 Approved?"}
    G4 -- "Add/fix test draft (keep version)" --> P4
    G4 -- "Yes: 04-testing/gate.json APPROVED" --> Cleanup["Delete .work/SERVICE-TICKETn/"]
```

---

## 2. Ticket Folder Naming & Per-Phase Folder Structure

### Service Prefix Table

| Service | Prefix | Example Folder |
| :--- | :--- | :--- |
| `identity-service` | `IDENTITY` | `.work/IDENTITY-TICKET1/` |
| `event-service` | `EVENT` | `.work/EVENT-TICKET1/` |
| `booking-service` | `BOOKING` | `.work/BOOKING-TICKET1/` |
| `notification-service` | `NOTIFICATION` | `.work/NOTIFICATION-TICKET1/` |
| `api-gateway` | `GATEWAY` | `.work/GATEWAY-TICKET1/` |
| `discovery-server` | `DISCOVERY` | `.work/DISCOVERY-TICKET1/` |
| Cross-service / shared infra | `SHARED` | `.work/SHARED-TICKET1/` |

### Clean Per-Phase Folder Tree (Always Exactly 1 `gate.json` Per Phase)

```text
.work/IDENTITY-TICKET1/
├── 01-req/
│   ├── requirement_definition.md   # Luôn là bản mới nhất, có bảng Revision History (v1, v2...)
│   └── gate.json                   # Duy nhất 1 file JSON cho REQ (version + history[])
├── 02-plan/
│   ├── plan.md                     # Code mẫu + file mẫu + giải thích từng dòng + local & unit test plan
│   └── gate.json                   # Duy nhất 1 file JSON cho PLAN (version + based_on + history[])
├── 03-coding/
│   └── gate.json                   # KHÔNG có file .md riêng (code dựa trên 02-plan/plan.md)
└── 04-testing/
    └── gate.json                   # KHÔNG có file .md riêng (test dựa trên 02-plan/plan.md)
```

---

## 3. Quick Decision Table: Update In-Place vs. Bump `version` (`v2`, `v3`, ...)

| Trạng thái `<phase>/gate.json` hiện tại | Khi bạn yêu cầu sửa | Agent phải làm gì |
| :--- | :--- | :--- |
| `PENDING_APPROVAL` hoặc `CHANGES_REQUESTED` | Sửa nháp trước khi chốt | Cập nhật file `.md` (nếu là `01-req`/`02-plan`) và sửa trực tiếp `<phase>/gate.json`, **giữ nguyên `version`**, không ghi vào `history[]`, ghi feedback vào `notes` |
| `APPROVED` (`approved_by_user: true`) | Sửa lại REQ hoặc PLAN (hoặc phase đã chốt) | **Push snapshot bản cũ vào `history[]`** -> update file `.md` (thêm dòng `v<N+1>` vào Revision History) -> trên **chính `<phase>/gate.json` đó** (không tạo file JSON thứ 2), tăng `version` lên `N+1`, reset `status: "PENDING_APPROVAL"`, `approved_by_user: false`, `approved_at: null`, ghi `change_reason` -> cảnh báo các phase downstream bị stale |

> **Quy tắc cascade khi upstream tăng version:**
> Ví dụ `01-req/gate.json` và `02-plan/gate.json` đều đã `APPROVED` ở `v1`, sau đó bạn sửa REQ -> `01-req/gate.json` tăng lên `version: 2` (lưu `v1` vào `history[]`).
> Lúc này `02-plan/gate.json` (có `based_on.req_version: 1`) tự động bị xem là **stale**. Phải approve `01-req/gate.json` `v2` -> cập nhật `02-plan/plan.md` và bump `02-plan/gate.json` lên `v2` (`based_on.req_version: 2`) -> approve lại `02-plan/gate.json` `v2` rồi mới được `CODING` / `TESTING`.

> **Nguyên tắc bắt buộc (Hard Gate):** Luôn phải **approve `gate.json` của phase hiện tại** (`status: "APPROVED"` và `approved_by_user: true`) **và** mọi phase trước đó đều khớp `based_on` version rồi mới được chuyển sang phase kế tiếp. Không gộp/nhảy cóc 2 phase khi chưa có xác nhận approve.

---

## 4. Complete Step-by-Step Checklist (All 4 Phases)

| Step | Phase | Người làm | Folder / File tạo hoặc cập nhật | Điều kiện chuyển bước |
| :--- | :--- | :--- | :--- | :--- |
| **1.1** | `REQ` | Bạn gửi prompt mở task | `01-req/requirement_definition.md`, `01-req/gate.json` (`v1`, `PENDING_APPROVAL`) | — |
| **1.2** | `REQ` | Bạn review spec (sửa nháp, giữ `v1`) | Cập nhật `01-req/requirement_definition.md` + `01-req/gate.json` | — |
| **1.3** | `REQ` | Bạn approve Gate 1 | `01-req/gate.json` (`v1` -> `APPROVED`, `approved_by_user: true`) | Mở khóa Phase 2 (`02-plan/`) |
| **2.1** | `PLAN` | Bạn yêu cầu lập plan chi tiết | `02-plan/plan.md`, `02-plan/gate.json` (`v1`, `PENDING_APPROVAL`, `based_on.req_version: 1`) | `01-req/gate.json` đã `APPROVED` |
| **2.2** | `PLAN` | Bạn review kĩ `02-plan/plan.md` (code mẫu, file mẫu, ý nghĩa từng dòng code, SQL, test plan) | Cập nhật `02-plan/plan.md` + `02-plan/gate.json` (nếu còn draft) | — |
| **2.3** | `PLAN` | Bạn approve Gate 2 | `02-plan/gate.json` (`v1` -> `APPROVED`, `approved_by_user: true`) | Mở khóa Phase 3 (`03-coding/`) |
| **3.1** | `CODING` | Bạn yêu cầu code theo `02-plan/plan.md` | Source code + `03-coding/gate.json` (`v1`, `PENDING_APPROVAL`, không tạo `.md`) | `02-plan/gate.json` `APPROVED` & khớp `req_version` |
| **3.2** | `CODING` | Bạn test local bằng `curl`/Swagger/DBeaver | Báo bug nhỏ -> sửa draft `03-coding/gate.json`; lỗi thiết kế -> quay lại bump `02-plan/gate.json` lên `v2` | Build xanh + test local OK |
| **3.3** | `CODING` | Bạn approve Gate 3 | `03-coding/gate.json` (`v1` -> `APPROVED`, `local_test_verified: true`) | Mở khóa Phase 4 (`04-testing/`) |
| **4.1** | `TESTING` | Bạn yêu cầu viết & chạy unit test theo `02-plan/plan.md` | Unit test files + `04-testing/gate.json` (`v1`, `PENDING_APPROVAL`, không tạo `.md`) | `03-coding/gate.json` `APPROVED` & `based_on` khớp |
| **4.2** | `TESTING` | Bạn review kết quả pass/fail & coverage | Thêm test case nếu thiếu (giữ `v1` khi chưa chốt) | — |
| **4.3** | `TESTING` | Bạn approve Gate 4 | `04-testing/gate.json` -> `APPROVED` -> **xóa `.work/<TICKET_ID>/`** | Hoàn tất ticket |

---

## 5. Sample Prompts for Every Phase & Folder

> Thay `.work/IDENTITY-TICKET1` bằng folder ticket thực tế của bạn.

### Phase 1 — `REQ` (`.work/IDENTITY-TICKET1/01-req/`)

**1A. Bắt đầu task mới (tự sinh tên folder `<SERVICE>-TICKET<N>`):**
```text
REQ (identity-service): Tôi muốn tạo API refresh token rotation cho identity-service.
Khi client gửi refresh token hợp lệ thì thu hồi token cũ, cấp cặp access token + refresh token mới; nếu phát hiện refresh token đã bị thu hồi được dùng lại thì revoke toàn bộ session của user đó.
Hãy làm theo workflow 4 phase, tạo folder .work/<SERVICE>-TICKET<N>/01-req/ với requirement_definition.md và gate.json (v1), rồi dừng chờ tôi duyệt Gate 1.
```

**1B. Bắt đầu task mới (chỉ định sẵn tên folder):**
```text
REQ [IDENTITY-TICKET1]: Tôi muốn tạo API đăng ký tài khoản (register) cho identity-service với kiểm tra trùng email, mã hóa mật khẩu bằng BCrypt và trả ProblemDetail theo chuẩn RFC 7807.
Hãy tạo .work/IDENTITY-TICKET1/01-req/requirement_definition.md và .work/IDENTITY-TICKET1/01-req/gate.json rồi dừng để tôi review.
```

**1C. Sửa draft khi `01-req/gate.json` CHƯA được approve (giữ nguyên `v1`):**
```text
Ở .work/IDENTITY-TICKET1/01-req/: Tôi thấy spec trong requirement_definition.md chưa tốt ở phần edge case và concurrency.
Hãy bổ sung:
1. Trường hợp 2 request gửi cùng một refresh token đồng thời (race condition).
2. Quy tắc chuẩn hóa email (trim + lowercase) trước khi check unique.
3. Vẽ thêm stateDiagram-v2 cho vòng đời của refresh token.
Cập nhật lại requirement_definition.md và gate.json (chưa chốt nên giữ nguyên version 1).
```

**1D. Trả lời open questions và Approve Gate 1 (`01-req/gate.json`):**
```text
Ở .work/IDENTITY-TICKET1/01-req/:
- Trả lời open question 1: TTL refresh token là 7 ngày.
- Trả lời open question 2: Lưu SHA-256 hash của refresh token, không lưu raw token.
Tôi chốt REQ này. Hãy cập nhật câu trả lời vào requirement_definition.md và approve gate.json (status: APPROVED, approved_by_user: true), rồi dừng lại trước khi tôi gọi Phase 2 PLAN.
```

---

### Phase 2 — `PLAN` (`.work/IDENTITY-TICKET1/02-plan/`)

**2A. Bắt đầu lập `plan.md` (sau khi `01-req/gate.json` đã APPROVED):**
```text
PLAN ở .work/IDENTITY-TICKET1: Gate 1 (01-req/gate.json) đã được approve.
Hãy đọc kỹ codebase identity-service hiện tại, tạo folder 02-plan/ chứa plan.md và gate.json.
Yêu cầu bắt buộc cho 02-plan/plan.md:
- Ghi rõ danh sách file [NEW] / [MODIFY] / [DELETE] kèm trách nhiệm từng file.
- Có file mẫu và code mẫu đầy đủ (không viết pseudocode chung chung), đúng package/convention của repo.
- Giải thích ý nghĩa từng dòng code (annotation, guard, lock, transaction, SQL, mã lỗi trả về).
- Có sẵn Local Manual Test Plan (curl/SQL) cho Phase 3 và Unit Test Plan chi tiết cho Phase 4.
Chỉ viết plan, tuyệt đối chưa sửa source code.
```

**2B. Yêu cầu làm rõ/sửa `plan.md` khi `02-plan/gate.json` CHƯA approve (giữ nguyên `v1`):**
```text
Ở .work/IDENTITY-TICKET1/02-plan/: Tôi đã đọc plan.md nhưng thấy RefreshTokenService.java chưa giải thích đủ ý nghĩa từng dòng code, và câu SQL atomic update chưa có index rõ ràng.
Hãy bổ sung giải thích chi tiết từng dòng cho RefreshTokenService.java, cập nhật snippet Flyway migration trong plan.md, và giữ gate.json ở version 1 (PENDING_APPROVAL) để tôi review lại.
```

**2C. Approve Gate 2 (`02-plan/gate.json`):**
```text
Ở .work/IDENTITY-TICKET1/02-plan/: Tôi đã review kỹ plan.md và đồng ý toàn bộ thiết kế.
Hãy approve gate.json (status: APPROVED, approved_by_user: true), rồi dừng lại trước khi tôi gọi Phase 3 CODING.
```

---

### Phase 3 — `CODING` (`.work/IDENTITY-TICKET1/03-coding/`, KHÔNG tạo `.md` riêng)

**3A. Bắt đầu code theo `02-plan/plan.md`:**
```text
CODING ở .work/IDENTITY-TICKET1: Gate 2 (02-plan/gate.json) đã được approve.
Hãy implement code bám sát 100% file 02-plan/plan.md đã duyệt (không tạo file .md riêng trong 03-coding/, chưa viết unit test suite).
Sau khi code xong hãy chạy compile/build check, tạo 03-coding/gate.json (PENDING_APPROVAL) và gửi lại các bước test local để tôi tự kiểm tra.
```

**3B. Báo lỗi nhỏ khi test local (khi `03-coding/gate.json` CHƯA approve, giữ `v1`):**
```text
Ở .work/IDENTITY-TICKET1/03-coding/: Tôi test local API POST /api/v1/auth/refresh thì khi gửi token rỗng đang trả 500 thay vì 400 ProblemDetail.
Hãy kiểm tra và sửa lỗi bám theo đúng 02-plan/plan.md (nếu cần đổi thiết kế so với plan.md thì dừng lại báo tôi để bump plan lên v2), build lại, cập nhật 03-coding/gate.json và gửi lại lệnh curl để tôi re-test.
```

**3C. Approve Gate 3 (`03-coding/gate.json`):**
```text
Ở .work/IDENTITY-TICKET1/03-coding/: Tôi đã test local xong tất cả các case trong 02-plan/plan.md và kết quả đều đúng.
Hãy cập nhật local_test_verified: true và approve gate.json (status: APPROVED, approved_by_user: true), rồi dừng lại trước khi tôi gọi Phase 4 TESTING.
```

---

### Phase 4 — `TESTING` (`.work/IDENTITY-TICKET1/04-testing/`, KHÔNG tạo `.md` riêng) & Cleanup

**4A. Bắt đầu viết & chạy unit test theo `02-plan/plan.md`:**
```text
TESTING ở .work/IDENTITY-TICKET1: Gate 3 (03-coding/gate.json) đã được approve.
Hãy viết và chạy bộ Unit Test bám sát Unit Test Plan trong 02-plan/plan.md (không tạo file .md riêng trong 04-testing/, không đổi logic production ngoài plan.md).
Báo cáo output test thực tế và tạo 04-testing/gate.json (PENDING_APPROVAL) để tôi duyệt.
```

**4B. Bổ sung test case còn thiếu (khi `04-testing/gate.json` CHƯA approve, giữ `v1`):**
```text
Ở .work/IDENTITY-TICKET1/04-testing/: Kết quả test ổn nhưng còn thiếu test case cho trường hợp refresh token đã hết hạn đúng tại biên thời gian (expiresAt == now).
Hãy bổ sung test case này, chạy lại test suite, cập nhật số lượng passed/failed trong gate.json và gửi lại output thực tế.
```

**4C. Approve Gate 4 (`04-testing/gate.json`) & Dọn dẹp folder tạm:**
```text
Ở .work/IDENTITY-TICKET1/04-testing/: Tôi duyệt kết quả test và approve gate.json (status: APPROVED, approved_by_user: true).
Hãy thực hiện cleanup xóa .work/IDENTITY-TICKET1/ (và xóa .work/ nếu rỗng) rồi xác nhận lại cho tôi.
```

---

### Versioning Scenarios (Cập nhật SAU KHI `gate.json` đã `APPROVED` -> `v2`, `v3`, ...)

**V1. Sửa `REQ` khi `01-req/gate.json` ĐÃ `APPROVED` (lưu `v1` vào `history[]`, bump lên `v2`):**
```text
Ở .work/IDENTITY-TICKET1/01-req/: Dù gate.json v1 đã chốt, tôi muốn đổi requirement:
thay vì revoke toàn bộ session ngay khi token cũ bị dùng lại, chỉ revoke token family hiện tại và ghi audit event.
Hãy cập nhật requirement_definition.md (thêm mục v2 vào Revision History), đẩy snapshot v1 vào history[] trong 01-req/gate.json rồi bump chính gate.json lên version 2 (status: PENDING_APPROVAL), và báo cho tôi biết nếu có phase downstream nào bị stale.
```

**V2. Approve `REQ v2` (`01-req/gate.json`):**
```text
Ở .work/IDENTITY-TICKET1/01-req/: Tôi đã đọc lại requirement_definition.md bản v2 và đồng ý.
Hãy approve gate.json version 2 (status: APPROVED, approved_by_user: true).
```

**V3. Cập nhật `PLAN` lên `v2` sau khi `01-req/gate.json` lên `v2` (hoặc khi `02-plan/gate.json` đã chốt nhưng muốn đổi thiết kế):**
```text
Ở .work/IDENTITY-TICKET1/02-plan/: Dựa trên 01-req/gate.json v2 vừa approve, hãy cập nhật plan.md (ghi rõ thay đổi v2 trong Revision History, cập nhật đầy đủ code mẫu và giải thích từng dòng code).
Đẩy snapshot v1 vào history[] trong 02-plan/gate.json, bump version lên 2, cập nhật based_on.req_version = 2, đặt status: PENDING_APPROVAL rồi dừng chờ tôi review và approve lại Gate 2 v2.
```
*(Nếu `REQ` không đổi, chỉ muốn sửa `PLAN` đã `APPROVED`, giữ `based_on.req_version: 1` và chỉ bump `02-plan/gate.json` lên `v2`.)*

**V4. Approve `PLAN v2` (`02-plan/gate.json`):**
```text
Ở .work/IDENTITY-TICKET1/02-plan/: Tôi đã review plan.md bản v2 và chốt.
Hãy approve gate.json version 2 (status: APPROVED, approved_by_user: true). Nếu đã có 03-coding/gate.json trước đó thì báo để tôi bump sang CODING v2.
```

**V5. Tiếp tục code lại theo `PLAN v2` (`03-coding/gate.json` bump lên `v2`):**
```text
Ở .work/IDENTITY-TICKET1/03-coding/: Gate 2 (02-plan/gate.json v2) đã được approve.
Hãy cập nhật code theo đúng phần thay đổi trong 02-plan/plan.md v2, chạy build check, đẩy v1 vào history[] trong 03-coding/gate.json và bump lên version 2 (based_on: req_version 2 + plan_version 2, status: PENDING_APPROVAL) để tôi test local lại.
```

---

### Utility Prompts (Q&A / Resume / Check Status)

**Hỏi ý nghĩa hoặc mục đích của 1 đoạn source code (KHÔNG tạo `.work/`, KHÔNG chạy SDLC 4 phase):**
```text
Q&A (chỉ giải thích, không sửa code và không tạo folder .work/):
Hãy giải thích ý nghĩa, mục đích và luồng chạy của [tên file / class / method / dòng X-Y].
Vui lòng nêu rõ:
1. Đoạn code này giải quyết bài toán gì và được gọi từ đâu.
2. Ý nghĩa từng bước / từng dòng quan trọng (annotation, transaction, lock, guard, SQL...).
3. Edge case hoặc rủi ro tiềm ẩn (nếu có) + sơ đồ Mermaid minh họa ngắn gọn nếu luồng phức tạp.
```

**Resume ticket ở conversation mới:**
```text
Hãy đọc tất cả các folder phase trong .work/IDENTITY-TICKET1/ theo skill sdlc, báo version và status hiện tại của từng gate.json, kiểm tra xem chuỗi based_on có phase nào bị stale không, rồi cho tôi biết bước tiếp theo cần làm.
```

---

## 6. Single-File Versioned `gate.json` Examples

### `01-req/gate.json` (sau khi sửa `v1` đã chốt -> `v2` đang chờ approve lại)
```json
{
  "ticket": "IDENTITY-TICKET1",
  "service": "identity-service",
  "phase": "REQ",
  "version": 2,
  "doc_file": "requirement_definition.md",
  "based_on": {},
  "status": "PENDING_APPROVAL",
  "approved_by_user": false,
  "approved_at": null,
  "change_reason": "Switch from revoke-all-user-sessions to revoke-token-family on reuse",
  "summary": "Refresh token rotation revoking only token family on reuse + audit event",
  "details": {
    "services": ["identity-service"],
    "invariants": ["Refresh token is single-use", "Reuse revokes entire token family"],
    "edge_cases": ["Concurrent refresh with same token"],
    "open_questions": []
  },
  "next_phase": "PLAN",
  "notes": "Re-approval required; invalidates 02-plan/gate.json (based_on.req_version: 1)",
  "history": [
    {
      "version": 1,
      "status": "APPROVED",
      "approved_by_user": true,
      "approved_at": "2026-12-26T22:45:00+07:00",
      "based_on": {},
      "change_reason": "Initial draft",
      "summary": "Refresh token rotation revoking all user sessions on reuse",
      "notes": "TTL 7 days, store SHA-256 hash"
    }
  ]
}
```

### `02-plan/gate.json` (sau khi bump lên `v2` theo `01-req/gate.json` `v2`)
```json
{
  "ticket": "IDENTITY-TICKET1",
  "service": "identity-service",
  "phase": "PLAN",
  "version": 2,
  "doc_file": "plan.md",
  "based_on": {
    "req_version": 2
  },
  "status": "PENDING_APPROVAL",
  "approved_by_user": false,
  "approved_at": null,
  "change_reason": "Aligned plan with 01-req/gate.json v2 (token family revocation)",
  "summary": "Updated Flyway schema, RefreshTokenService, and unit test plan for token family",
  "details": {
    "files_to_create": [],
    "files_to_modify": [],
    "files_to_delete": [],
    "migrations": [],
    "events": [],
    "local_test_plan": [],
    "unit_test_plan_summary": []
  },
  "next_phase": "CODING",
  "notes": "",
  "history": [
    {
      "version": 1,
      "status": "APPROVED",
      "approved_by_user": true,
      "approved_at": "2026-12-26T23:05:00+07:00",
      "based_on": {
        "req_version": 1
      },
      "change_reason": "Initial draft",
      "summary": "Plan for revoke-all-user-sessions refresh token rotation",
      "notes": ""
    }
  ]
}
```
