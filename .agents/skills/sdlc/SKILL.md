---
name: sdlc
description: >-
  Enforces a gated SDLC (Software Development Life Cycle) four-phase workflow
  (REQ, PLAN, CODING, TESTING) with per-ticket folders (e.g.
  .work/IDENTITY-TICKET1/), one subfolder per phase (01-req, 02-plan, 03-coding,
  04-testing), phase Markdown docs (requirement_definition.md, plan.md), and a
  single versioned gate.json per phase in the event-ticketing project. Use this
  skill whenever the user asks to build a new feature, API, service, database
  migration, bug fix, or refactor.
---

# SDLC Workflow (`Software Development Life Cycle`: `REQ -> PLAN -> CODING -> TESTING`)

Execute every feature or non-trivial code change strictly through 4 gated phases.
**Never advance to the next phase until the current phase's `gate.json` is approved by the user and its `based_on` version numbers match the latest upstream versions.**

For the full end-to-end checklist, versioning examples, and copy-paste Vietnamese sample prompts, see [WORKFLOW_PROMPTS.md](./WORKFLOW_PROMPTS.md).

Respond to the user in Vietnamese; keep code identifiers, JSON keys/enums,
Mermaid diagram labels, and Markdown headings in English.

---

## Per-Ticket Folder, Per-Phase Subfolders & Single Versioned `gate.json`

For every new task, create a dedicated temporary folder at the repo root
(already ignored by `.gitignore`), with **one subfolder per phase** and **exactly one `gate.json` file per phase**:

```text
.work/<SERVICE>-TICKET<N>/
├── 01-req/
│   ├── requirement_definition.md   # Phase 1 deliverable (with Revision History table)
│   └── gate.json                   # Single gate file for REQ (tracks version + history[])
├── 02-plan/
│   ├── plan.md                     # Phase 2 deliverable (source of truth for Phase 3 & 4)
│   └── gate.json                   # Single gate file for PLAN (tracks version + history[])
├── 03-coding/
│   └── gate.json                   # Single gate file for CODING (NO separate .md; uses 02-plan/plan.md)
└── 04-testing/
    └── gate.json                   # Single gate file for TESTING (NO separate .md; uses 02-plan/plan.md)
```

### Folder Naming Rules

* Ticket folder format: `<SERVICE>-TICKET<N>` (uppercase prefix, sequential integer `N >= 1`).
* Service prefixes:
  * `identity-service` -> `IDENTITY`
  * `event-service` -> `EVENT`
  * `booking-service` -> `BOOKING`
  * `notification-service` -> `NOTIFICATION`
  * `api-gateway` -> `GATEWAY`
  * `discovery-server` -> `DISCOVERY`
  * Cross-service / shared infra -> `SHARED` (or primary owning service if one clearly owns the ticket)
* If the user explicitly provides a ticket folder name (e.g., `IDENTITY-TICKET1`, `BOOKING-TICKET3`), use it verbatim (uppercased).
* Otherwise, inspect `.work/` for existing `<SERVICE>-TICKET<N>` folders and pick the next available number (starting at `1`).
* Create each phase subfolder (`01-req/`, `02-plan/`, `03-coding/`, `04-testing/`) when entering that phase. If resuming an existing ticket, inspect `.work/<TICKET_ID>/` and read every existing `<phase>/gate.json` first.

### Phase Folder & Markdown File Rules

| Phase | Subfolder | Gate JSON File | Markdown Deliverable | Source of Truth |
| :--- | :--- | :--- | :--- | :--- |
| **1. REQ** | `01-req/` | `01-req/gate.json` | `01-req/requirement_definition.md` | Repo inspection + user requirements |
| **2. PLAN** | `02-plan/` | `02-plan/gate.json` | `02-plan/plan.md` (code samples, file templates & line-by-line explanations) | Latest approved `01-req/requirement_definition.md` |
| **3. CODING** | `03-coding/` | `03-coding/gate.json` | **None** (do **not** create a separate `.md` file) | Latest approved `02-plan/plan.md` |
| **4. TESTING** | `04-testing/` | `04-testing/gate.json` | **None** (do **not** create a separate `.md` file) | Latest approved `02-plan/plan.md` (plus invariants/edge cases in `01-req/requirement_definition.md`) |

### Single Versioned `gate.json` Schema

Keep **only one** `gate.json` per phase folder. Track version bumps inside `version` and preserve every previous approved snapshot inside `history[]`:

```json
{
  "ticket": "IDENTITY-TICKET1",
  "service": "identity-service",
  "phase": "REQ | PLAN | CODING | TESTING",
  "version": 1,
  "doc_file": "requirement_definition.md | plan.md | null",
  "based_on": {},
  "status": "PENDING_APPROVAL | CHANGES_REQUESTED | APPROVED",
  "approved_by_user": false,
  "approved_at": null,
  "change_reason": "Initial draft",
  "summary": "Short summary of this phase deliverable",
  "details": {},
  "next_phase": "PLAN | CODING | TESTING | CLEANUP",
  "notes": "",
  "history": []
}
```

* `based_on` pins each phase to the exact upstream `version` integer(s) it was built from:
  * **`01-req/gate.json`:** `{}`
  * **`02-plan/gate.json`:** `{"req_version": 1}`
  * **`03-coding/gate.json`:** `{"req_version": 1, "plan_version": 1}`
  * **`04-testing/gate.json`:** `{"req_version": 1, "plan_version": 1, "coding_version": 1}`
* `doc_file`: `"requirement_definition.md"` for REQ, `"plan.md"` for PLAN, and `null` for CODING/TESTING. (In CODING/TESTING `details`, include `"source_plan": "02-plan/plan.md"` and `"source_plan_version": <M>`.)
* Each entry archived into `history[]` when bumping from `v<N>` to `v<N+1>` keeps:
  `{"version": N, "status": "APPROVED", "approved_by_user": true, "approved_at": "...", "based_on": {...}, "change_reason": "...", "summary": "...", "notes": "..."}`.

### Hard Gate & In-File Versioning Enforcement Rules

1. **Agent always writes `PENDING_APPROVAL`:** Never set `"status": "APPROVED"` or `"approved_by_user": true` unless the user explicitly approves that exact phase and version in the conversation (e.g., `"Approve REQ v2"`, `"Chốt 02-plan/gate.json v1"`) or has already updated `gate.json` themselves. When recording an approval, set `"approved_at"` to the current ISO-8601 timestamp.
2. **One phase per turn / mandatory hard stop (No phase skipping or chaining):**
   * **Always** require the current phase's `gate.json` to be `APPROVED` (`"status": "APPROVED"` AND `"approved_by_user": true`) **before** starting the next phase.
   * Never chain or bundle multiple phases together before approval (e.g., do **not** run `REQ -> PLAN -> CODING` in one go, and do **not** start Phase 2/3/4 if the user says `"làm luôn cả plan và code"`). Complete only the current phase, write its `gate.json` as `PENDING_APPROVAL`, **stop immediately**, and ask the user to approve it.
   * If the user asks to move to a new phase while any earlier phase's `gate.json` is missing, still `PENDING_APPROVAL` / `CHANGES_REQUESTED`, or stale (`based_on` version mismatch), **refuse to advance**, list the exact blocking `<phase>/gate.json` path(s) and status/version, and ask the user to review and approve them first.
3. **Draft feedback vs. post-approval revision (Single-JSON Versioning Rule):**
   * **Unapproved `gate.json` (`PENDING_APPROVAL` or `CHANGES_REQUESTED`):** Do **not** increment `version` and do **not** push to `history[]`. Record feedback in `"notes"`, revise the phase `.md` file (for REQ/PLAN) or deliverable, and update the same `gate.json` in place with `"status": "PENDING_APPROVAL"` and `"approved_by_user": false`.
   * **Already-`APPROVED` `gate.json` (`"status": "APPROVED"` and `"approved_by_user": true`):** When the user requests changes to that phase:
     1. Append a snapshot of the current approved state (`version`, `status`, `approved_by_user`, `approved_at`, `based_on`, `change_reason`, `summary`, `notes`) to `history[]` — never lose previous approval history.
     2. Update the phase `.md` file (`01-req/requirement_definition.md` or `02-plan/plan.md`, when applicable) and add a new row to its **Revision History** table explaining what changed in `v<N+1>` and why.
     3. Update that **same** `<phase>/gate.json` (never create a second JSON file like `gate-v2.json`): increment `"version"` to `N + 1`, reset `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, `"approved_at": null`, set `"change_reason"` to the user's revision reason, and refresh `based_on`, `summary`, `details`, and `notes`.
     4. Stop and ask the user to **re-approve** `<phase>/gate.json` at `v<N+1>`.
4. **Verify ALL previous gates AND upstream version alignment before acting:**
   * Before starting Phase 2, 3, or 4, read the `gate.json` of **every** preceding phase (not just the immediately preceding one) and confirm:
     1. Every preceding phase's `gate.json` exists and has `"status": "APPROVED"` AND `"approved_by_user": true`.
     2. Every version number in `based_on` matches the current `version` of its upstream phase's `gate.json`.
   * **Stale downstream cascade:** If an upstream phase bumps its `version` (e.g., `01-req/gate.json` becomes `v2` while `02-plan/gate.json` still has `based_on.req_version == 1`), **do not** silently mutate or wipe already-approved downstream `gate.json` files. Explicitly warn the user which downstream phase(s) are now **stale** and must be updated to a new `version` (with their old approved snapshot pushed into `history[]`) and re-approved in order before advancing.
5. **Cleanup only after Gate 4 is approved & aligned:** Once `04-testing/gate.json` is `"status": "APPROVED"` and `"approved_by_user": true` **and** every `based_on` version matches the current approved `01-req/gate.json`, `02-plan/gate.json`, and `03-coding/gate.json`, **delete `.work/<TICKET_ID>/`** (and remove `.work/` itself if empty) and confirm cleanup to the user. Never delete the folder early.

---

## Gate Summary

| Phase | Folder & Gate File | Doc File | Allowed Actions | Forbidden Actions | Exit Gate |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. REQ** | `01-req/gate.json` | `requirement_definition.md` | Create `.work/<TICKET_ID>/01-req/`, read repo, write/revise `requirement_definition.md`, draw Mermaid diagrams, ask questions | Modifying source code or writing tests | User approves `01-req/gate.json` (current `version`) |
| **2. PLAN** | `02-plan/gate.json` | `plan.md` | Verify `01-req/gate.json` approved, create `02-plan/`, write/revise detailed `plan.md` (file templates, full code samples, line-by-line explanations, SQL/API/event previews, local test plan, unit test plan) | Creating/editing source files, running modifying commands | User approves `02-plan/gate.json` (current `version`) |
| **3. CODING** | `03-coding/gate.json` | *(none — uses `02-plan/plan.md`)* | Verify `02-plan/gate.json` approved & aligned, create `03-coding/`, implement strictly what `02-plan/plan.md` specifies, run compile/build check, give local test steps | Creating a separate coding `.md`, writing full unit test suites prematurely, unapproved refactors | User tests locally & approves `03-coding/gate.json` (current `version`) |
| **4. TESTING** | `04-testing/gate.json` | *(none — uses `02-plan/plan.md`)* | Verify `03-coding/gate.json` approved & aligned, create `04-testing/`, write & run unit tests from `02-plan/plan.md`, report real output | Creating a separate testing `.md`, changing production behavior outside approved `02-plan/plan.md` | User approves `04-testing/gate.json` (current `version`) -> **delete `.work/<TICKET_ID>/`** |

---

## Phase 1: `REQ` (`01-req/`)

1. Determine `<SERVICE>-TICKET<N>` and create `.work/<TICKET_ID>/01-req/`. Read relevant repo files first; never guess existing code.
2. Write `.work/<TICKET_ID>/01-req/requirement_definition.md` in Vietnamese (English headings, identifiers, and Mermaid labels) containing:
   - **Revision History** table (`Version | Date | Change Summary`).
   - **Problem & Business Value**, scope (in-scope / out-of-scope), and owning service (`discovery-server`, `api-gateway`, `identity-service`, `event-service`, `booking-service`, `notification-service`).
   - **Mermaid Diagram(s)** (no HTML tags, quote labels with special characters): API/request flow, async RabbitMQ/Outbox flow, or `stateDiagram-v2`.
   - **Domain Invariants**, **Edge Cases**, **SQL / Concurrency Considerations**, and **Open Questions**.
3. Write `01-req/gate.json` (`"version": 1`, `"doc_file": "requirement_definition.md"`, `"based_on": {}`, `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, `"history": []`, and `details` containing `services`, `invariants`, `edge_cases`, `open_questions`) — or bump `version` + archive to `history[]` if revising an already-`APPROVED` REQ.
4. Stop and present a concise summary + clickable links to `01-req/requirement_definition.md` and `01-req/gate.json`, and ask the user to review and approve **Gate 1 (`01-req/gate.json` v`<N>`)**.

## Phase 2: `PLAN` (`02-plan/`)

1. **Gate check:** Read `01-req/gate.json`; abort if not `"APPROVED"` with `"approved_by_user": true`.
2. Create `.work/<TICKET_ID>/02-plan/` and write `02-plan/plan.md` as a **thorough, self-contained review blueprint** before editing any source file. It must include:
   - **Revision History** table (`Version | Date | Based On REQ Version | Change Summary`).
   - **Overview & Safety Checks:** reference the exact `01-req/requirement_definition.md` / `01-req/gate.json` version; verify DB-per-service boundary, Outbox for async publishes, `Idempotency-Key` / lock ordering / atomic updates, and zero-trust client inputs.
   - **File Change Matrix:** grouped by service using `[NEW]`, `[MODIFY]`, `[DELETE]` with exact repo-relative path and single responsibility per file.
   - **Detailed File-by-File Blueprint** (for **every** file in the matrix):
     - **Sample file / code preview (`file mẫu` & `code mẫu`):** complete proposed file template for `[NEW]`, exact before/after diff or full modified methods with context for `[MODIFY]`, and reason + usage check for `[DELETE]`. Follow real repo packages, imports, conventions, and Java/Spring idioms (no vague pseudocode).
     - **Line-by-line explanation (`ý nghĩa từng dòng code`):** explain the meaning and rationale of every meaningful line, annotation, guard, query clause, lock, transaction boundary, exception/error code, and return value — using a clear line-by-line walkthrough table and/or concise inline comments so the user can review every detail rigorously.
   - **API / Migration / Event Contracts:** endpoint paths, HTTP methods & statuses, DTO `record` fields, RFC 7807 `ProblemDetail` codes, Flyway SQL snippet, RabbitMQ exchange/routing-key/payload if async.
   - **Local Manual Test Plan:** `curl`/Swagger/Postman requests, DBeaver SQL checks, and expected outputs (reused directly in Phase 3).
   - **Unit Test Plan (for Phase 4):** target test class paths, test method names, Given/When/Then scenarios, mocked dependencies, assertions, and traceability to invariants/edge cases in `01-req/requirement_definition.md` (reused directly in Phase 4).
3. Write `02-plan/gate.json` (`"version": 1`, `"doc_file": "plan.md"`, `"based_on": {"req_version": <N>}`, `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, `"history": []`, and `details` containing `files_to_create`, `files_to_modify`, `files_to_delete`, `migrations`, `events`, `local_test_plan`, `unit_test_plan_summary`) — or bump `version` + archive to `history[]` if revising an already-`APPROVED` PLAN.
4. Stop and share clickable links to `02-plan/plan.md` and `02-plan/gate.json`, highlight key review points/trade-offs, and ask the user to read `plan.md` thoroughly and approve **Gate 2 (`02-plan/gate.json` v`<M>`)**.

## Phase 3: `CODING` (`03-coding/` — no separate `.md`)

1. **Gate check:** Read `01-req/gate.json` and `02-plan/gate.json`. Abort if either file is missing, not `"APPROVED"` with `"approved_by_user": true`, or if `02-plan/gate.json`'s `based_on.req_version` does not match `01-req/gate.json`'s `version`.
2. Create `.work/<TICKET_ID>/03-coding/` (if it doesn't exist yet). **Do not create a coding `.md` file.** Implement **strictly** what was approved in `02-plan/plan.md` (matching the approved `02-plan/gate.json`). Keep edits minimal and clean.
3. Do **not** write the unit test suite in this phase (unless the user explicitly opts in).
4. Run a non-destructive compile/build check to ensure zero syntax or wiring errors. Fix compile errors before handing off.
   * If coding reveals a flaw or needed deviation from `02-plan/plan.md`, **stop**, explain the gap, and ask the user to bump `02-plan/plan.md` + `02-plan/gate.json` (and `01-req/` if needed) rather than silently diverging.
5. Write `03-coding/gate.json` (`"doc_file": null`, `"based_on": {"req_version": <N>, "plan_version": <M>}`, `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, and `details` containing `source_plan: "02-plan/plan.md"`, `source_plan_version: <M>`, `created_files`, `modified_files`, `deleted_files`, `build_check`, `local_test_verified: false`) — or bump `version` + archive to `history[]` if re-coding after an already-`APPROVED` coding gate.
6. Hand off with clickable `file:///` links and exact **local test steps** (from `02-plan/plan.md`). Stop and ask the user to test locally and approve **Gate 3 (`03-coding/gate.json` v`<K>`)**.

## Phase 4: `TESTING` (`04-testing/` — no separate `.md`) & Cleanup

1. **Gate check:** Read `01-req/gate.json`, `02-plan/gate.json`, and `03-coding/gate.json`. Abort if:
   - Any of the three files is missing or not `"APPROVED"` with `"approved_by_user": true` (and `03-coding/gate.json` must have `details.local_test_verified: true`), OR
   - `02-plan/gate.json`'s or `03-coding/gate.json`'s `based_on` versions do not match the current approved `version` of upstream gates.
2. Create `.work/<TICKET_ID>/04-testing/` (if it doesn't exist yet). **Do not create a testing `.md` file.** Write focused **Unit Tests** (JUnit / AssertJ / Mockito) strictly following the **Unit Test Plan** inside the approved `02-plan/plan.md` (covering happy paths, validation/invariants, invalid state transitions, and edge cases traced from `01-req/requirement_definition.md`).
3. Run the exact test command and report real pass/fail output (never claim tests passed without executing them). Note any scenarios better covered later by Testcontainers or `k6`.
4. Write `04-testing/gate.json` (`"doc_file": null`, `"based_on": {"req_version": <N>, "plan_version": <M>, "coding_version": <K>}`, `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, and `details` containing `source_plan: "02-plan/plan.md"`, `source_plan_version: <M>`, `test_files`, `test_command`, `passed`, `failed`, `uncovered_gaps`) — or bump `version` + archive to `history[]` if re-testing after an already-`APPROVED` testing gate.
5. Stop and ask the user to approve **Gate 4 (`04-testing/gate.json` v`<P>`)**.
6. **Final cleanup (after Gate 4 approval only):** Update `04-testing/gate.json` to `"APPROVED"` / `"approved_by_user": true` with `"approved_at"`, confirm full `based_on` alignment across all 4 phase folders, then delete `.work/<TICKET_ID>/` (and `.work/` if empty) and confirm deletion to the user.

---

## Escape Hatch (Non-SDLC Requests)

Skip creating `.work/<SERVICE>-TICKET<N>/` and answer/act directly — unless the user explicitly asks for the 4-phase SDLC flow — for:
* **Read-only Q&A / code explanation:** asking the meaning, purpose, call flow, or design rationale of existing code, logs, SQL, or configs (no file edits requested).
* **Strictly trivial edits:** typos, documentation tweaks, or 1-line config fixes with no logic change.
