---
name: four-phase-dev
description: >-
  Enforces a gated four-phase development workflow (REQ, PLAN, CODING, TESTING)
  with a per-requirement temporary folder and JSON gate-approval files in the
  event-ticketing project. Use this skill whenever the user asks to build a new
  feature, API, service, database migration, bug fix, or refactor.
---

# Four-Phase Development Workflow (`REQ -> PLAN -> CODING -> TESTING`)

Execute every feature or non-trivial code change strictly through 4 gated phases.
**Never advance to the next phase until the current phase's JSON gate file is approved by the user.**

Respond to the user in Vietnamese; keep code identifiers, JSON keys/enums,
Mermaid diagram labels, and Markdown headings in English.

---

## Per-Requirement Temporary Folder & JSON Gate Protocol

For every new requirement, create a dedicated temporary folder at the repo root
(already ignored by `.gitignore`):

```text
.work/<req-slug>/
├── 01-req.json
├── 02-plan.json
├── 03-coding.json
└── 04-testing.json
```

* `<req-slug>`: concise kebab-case identifier (e.g., `seat-hold-ttl`, `auth-refresh-rotation`).
* Create `.work/<req-slug>/` at the start of **Phase 1 (`REQ`)**. If resuming an in-progress requirement, inspect `.work/<req-slug>/` first to determine the active gate.

### Gate JSON Schema

```json
{
  "req": "<req-slug>",
  "phase": "REQ | PLAN | CODING | TESTING",
  "status": "PENDING_APPROVAL | CHANGES_REQUESTED | APPROVED",
  "approved_by_user": false,
  "approved_at": null,
  "summary": "Short summary of this phase deliverable",
  "details": {},
  "next_phase": "PLAN | CODING | TESTING | CLEANUP",
  "notes": ""
}
```

### Hard Gate Enforcement Rules

1. **Agent always writes `PENDING_APPROVAL`:** Never set `"status": "APPROVED"` or `"approved_by_user": true` unless the user explicitly approves that gate in the conversation (or has already updated the JSON file themselves).
2. **Verify previous gate before acting:** Before starting Phase 2, 3, or 4, **read** the previous phase's JSON file and confirm BOTH `"status": "APPROVED"` AND `"approved_by_user": true`. If not, stop immediately and ask the user to review/approve that gate.
3. **Handling revisions:** If the user asks for changes at any gate, set `"status": "CHANGES_REQUESTED"` briefly (or record feedback in `"notes"`), revise the deliverable, reset `"status": "PENDING_APPROVAL"` and `"approved_by_user": false`, and ask for approval again.
4. **Cleanup only after Gate 4 is approved:** Once **`04-testing.json`** is `"status": "APPROVED"` and `"approved_by_user": true`, **delete `.work/<req-slug>/`** (and remove `.work/` itself if empty) and confirm cleanup to the user. Never delete the folder early.

---

## Gate Summary

| Phase | Gate File | Allowed Actions | Forbidden Actions | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **1. REQ** | `01-req.json` | Create `.work/<req-slug>/`, read repo, analyze & explain, draw Mermaid diagrams, ask questions | Modifying source code or writing tests | User approves `01-req.json` |
| **2. PLAN** | `02-plan.json` | Read `01-req.json` (must be approved), list files `[NEW]/[MODIFY]/[DELETE]`, show concise code/SQL/event previews & local test steps | Creating/editing source files, running modifying commands | User approves `02-plan.json` |
| **3. CODING** | `03-coding.json` | Read `02-plan.json` (must be approved), write only approved code & migrations, run compile/build check, give local test steps | Writing full unit test suites prematurely, unapproved refactors | User tests locally & approves `03-coding.json` |
| **4. TESTING** | `04-testing.json` | Read `03-coding.json` (must be approved), write & run unit tests, report real output | Changing production behavior outside approved plan | User approves `04-testing.json` -> **delete `.work/<req-slug>/`** |

---

## Phase 1: `REQ` (`01-req.json`)

1. Create `.work/<req-slug>/`. Read relevant repo files first; never guess existing code.
2. Explain the requirement clearly in Vietnamese: problem, business value, and owning service (`discovery-server`, `api-gateway`, `identity-service`, `event-service`, `booking-service`, `notification-service`).
3. Draw at least one **Mermaid diagram** (English labels, no HTML tags): API/request flow, async RabbitMQ/Outbox flow, or `stateDiagram-v2`.
4. List **domain invariants**, **edge cases**, **SQL/concurrency considerations**, and **open questions**.
5. Write `01-req.json` with `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, and `details` containing `services`, `invariants`, `edge_cases`, and `open_questions`.
6. Stop and ask the user to approve **Gate 1 (`01-req.json`)**.

## Phase 2: `PLAN` (`02-plan.json`)

1. **Gate check:** Read `01-req.json`; abort if not `"APPROVED"` with `"approved_by_user": true`.
2. Present a scannable blueprint before editing any source file:
   - File change list grouped by service using `[NEW]`, `[MODIFY]`, `[DELETE]` with single responsibility per file.
   - Concise previews: key method signatures, DTO `record` fields, endpoint paths/HTTP statuses/`ProblemDetail` codes, Flyway SQL snippet, RabbitMQ routing-key/payload if async.
   - Safety checks: DB-per-service boundary, Outbox for async publishes, `Idempotency-Key` / lock ordering / atomic updates, zero-trust client inputs.
   - Local manual test plan (`curl`/Swagger/Postman requests, DBeaver SQL checks, expected outputs).
3. Write `02-plan.json` with `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, and `details` containing `files_to_create`, `files_to_modify`, `files_to_delete`, `migrations`, `events`, and `local_test_plan`.
4. Stop and ask the user to approve **Gate 2 (`02-plan.json`)**.

## Phase 3: `CODING` (`03-coding.json`)

1. **Gate check:** Read `02-plan.json`; abort if not `"APPROVED"` with `"approved_by_user": true`.
2. Implement **strictly** what was approved in `02-plan.json`. Keep edits minimal and clean.
3. Do **not** write the unit test suite in this phase (unless the user explicitly opts in).
4. Run a non-destructive compile/build check to ensure zero syntax or wiring errors. Fix compile errors before handing off.
5. Write `03-coding.json` with `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, and `details` containing `created_files`, `modified_files`, `deleted_files`, `build_check`, and `local_test_verified: false`.
6. Hand off with clickable `file:///` links and exact **local test steps**. Stop and ask the user to test locally and approve **Gate 3 (`03-coding.json`)**.

## Phase 4: `TESTING` (`04-testing.json`) & Cleanup

1. **Gate check:** Read `03-coding.json`; abort if not `"APPROVED"` with `"approved_by_user": true` (`local_test_verified: true`).
2. Write focused **Unit Tests** (JUnit / AssertJ / Mockito) covering happy paths, validation/invariants, invalid state transitions, and edge cases from `01-req.json`.
3. Run the exact test command and report real pass/fail output (never claim tests passed without executing them). Note any scenarios better covered later by Testcontainers or `k6`.
4. Write `04-testing.json` with `"status": "PENDING_APPROVAL"`, `"approved_by_user": false`, and `details` containing `test_files`, `test_command`, `passed`, `failed`, and `uncovered_gaps`.
5. Stop and ask the user to approve **Gate 4 (`04-testing.json`)**.
6. **Final cleanup (after Gate 4 approval only):** Update `04-testing.json` to `"APPROVED"` / `"approved_by_user": true` with `"approved_at"`, then delete `.work/<req-slug>/` (and `.work/` if empty) and confirm deletion to the user.

---

## Trivial Change Escape Hatch

For strictly trivial edits (typos, documentation tweaks, 1-line config fixes with no logic change), skip creating `.work/<req-slug>/` and make the change directly — unless the user explicitly asks for the 4-phase flow.
