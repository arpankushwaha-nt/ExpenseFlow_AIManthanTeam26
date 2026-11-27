# ExpenseFlow — CLAUDE.md

Expense claims with a policy engine, multi-level approvals, auditor queue, payout export.
Hackathon build (AI Manthan, Track A). Synthetic data only. Open-source stack only.

## Stack
- backend/ — Java 21, Spring Boot 4, Spring Data JPA, PostgreSQL 16, Flyway, JUnit 5 + MockMvc, Micrometer/Prometheus
- frontend/ — React + Vite + TypeScript, Tailwind, Recharts
- ops/ — Prometheus + Grafana config; docker-compose.yml at repo root

## Commands
- Whole stack (seeded): `docker compose up --build`  → web http://localhost:5173, api http://localhost:8080
- Backend tests: `cd backend && ./mvnw test`
- Backend run locally: `cd backend && ./mvnw spring-boot:run` (needs Postgres from compose: `docker compose up db`)
- Frontend dev: `cd frontend && npm install && npm run dev`

## Code layout (backend, package-by-feature under com.expenseflow)
user · claim · policy · approval · audit · payout · dashboard · receipt · common
- Controllers are thin; business rules live in services. DTOs are Java records.
- Schema changes ONLY via Flyway migrations in `backend/src/main/resources/db/migration` (V1__, V2__ …). Never edit an applied migration.
- API contract is `docs/api.md`. Change the doc first, then the code, and tell the frontend dev.

## Auth (hackathon simplification — see ADR)
- Frontend sends `X-User-Id: <id>` header (user chosen on a mock login screen).
- A servlet filter loads the user; every endpoint enforces role + ownership server-side.
- Roles: EMPLOYEE, MANAGER, AUDITOR, HEAD (HEAD is also admin). Managers/auditors/heads are also employees.

## Business rules (source of truth — all numbers come from config `expenseflow.*` in application.yml, NEVER hard-code)
Policy, per line:
- MEAL ≤ 1,500 INR per day (sum of meal lines on the same date across the employee's claims)
- HOTEL ≤ 6,000 INR/night in tier-1 cities, ≤ 4,000 elsewhere (tier-1 list in config)
- CAB (local) ≤ 2,000 INR per trip
- Receipt mandatory when amount > 500 INR
- Duplicate: same vendor + amount + date as an earlier line (any claim of that employee), OR same receipt SHA-256 hash (any claim)
- Weekend date → flag for manager attention (not a violation by itself)

Policy outcome (claim = worst outcome of its lines):
- AUTO_REJECT — a line > 500 INR has no receipt. Reason stored per line.
- ROUTE — any limit breach, duplicate, weekend flag, or claim total > `auto-approve-max-total`.
- AUTO_APPROVE — otherwise. A random `sample-audit-rate` (10%) of auto-approved claims get `sampleAudit=true` and go to PENDING_AUDITOR.

Claim state machine:
DRAFT → SUBMITTED → (AUTO_REJECTED | APPROVED [auto] | PENDING_MANAGER)
PENDING_MANAGER → PENDING_AUDITOR if total > 25,000, else APPROVED
PENDING_AUDITOR → PENDING_HEAD if total > 1,00,000, else APPROVED
PENDING_HEAD → APPROVED
Any PENDING_* → REJECTED | SENT_BACK. SENT_BACK → (employee edits) → SUBMITTED (policy re-runs).
APPROVED → IN_PAYOUT (added to batch) → PAID (batch exported).
Thresholds are strict `>`. Illegal transitions throw and return 409.

Approvals:
- Approver actions: APPROVE, REJECT, SEND_BACK, COMMENT. Reject/send-back require a comment.
- Delegation: a user on leave (leaveFrom..leaveTo) with `delegateId` — their pending tasks are actionable by the delegate. Audit records both actor and on-behalf-of.
- Separation of duties: nobody approves their own claim; a delegate cannot be the claimant.
- Auditor queue: filters (status, dept, category, amount range, flags), bulk approve.

Audit trail: append-only `audit_event` table (no UPDATE/DELETE in code). Every state change, comment, export writes one row.
Visibility: EMPLOYEE sees only own claims. MANAGER sees own + direct reports' pending. AUDITOR/HEAD see all.

Payout: HEAD/AUDITOR creates a batch from APPROVED claims → CSV (mock bank format, see docs/api.md) → claims PAID.

## Working agreement
- Plan mode before any feature touching more than 2 files.
- Tests first for the policy engine and approval chain (one test per rule/threshold, incl. boundary values 500/501, 25000/25001, 100000/100001).
- Log notable Claude interactions (incl. corrections) in docs/claude-journal.md.
- Never commit secrets; config via env vars with dev defaults only.
