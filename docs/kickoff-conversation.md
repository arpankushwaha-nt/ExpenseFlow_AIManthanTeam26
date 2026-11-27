# ExpenseFlow — Kickoff conversation with Claude (team handoff)

Purpose: give every team member (and their Claude Code session) the same starting context.
Paste or reference this file at the start of your Claude session: "Read CLAUDE.md and docs/kickoff-conversation.md, then ...".

Source documents (in this repo): `docs/brief/ExpenseFlowDoc.pdf` (use case) and
`docs/brief/AI Manthan - Evaluation Guidelines.md` (rubric, gates, submission checklist).

---

## 1. Arpan: "Explore the codebase and suggest a change"
Claude found the working folder empty (no code, not a git repo) and asked whether the project lived elsewhere or was new.

## 2. Arpan: shared the brief + rubric — "We have 2 hours, 2 people now (a 3rd joins later). Tell me the plan to start and finish."

Claude's plan (summary):

**Where the points are.** Claude usage across the lifecycle is the biggest criterion (25). Functional completeness 15, UI/UX 15, demo + reusable asset 15, engineering / deploy+CI / SRE 10 each.
→ Start the Claude usage journal at minute 0. Visible evidence in every rubric row beats polishing one area.

**Timeline (120 min)**
- 0–15 — together: repo, CLAUDE.md with business rules, agree the claim state machine, API contract, policy config. Journal entry #1.
- 15–75 — parallel build: Person 1 backend, Person 2 frontend (mock JSON against the contract until the API is up). Person 3, on arrival, takes DevOps / SRE / docs.
- 75–95 — integrate + test: wire the frontend to the real API, log defects, write 10 E2E cases, ask Claude to review the code as a *skeptical finance auditor* ("how could someone bypass approvals?") and against common web vulnerabilities. Fix real issues, reject false alarms, log both in the journal (this is the required "correction of Claude" entry).
- 95–110 — SRE drill: break something on purpose (stop the DB / flood the queue), show the alert firing, follow the runbook, write the RCA.
- 110–120 — code freeze, rehearse the 5-minute demo.

**Demo story:** employee submits a claim with a duplicate + a weekend line → policy engine flags it → manager → auditor → head → payout CSV export → dashboard updates → show the alert + RCA.

**Easy to forget**
- Journal entries must come from real prompts used during the build (5–8, CREATE format, at least one correction).
- Use plan mode before each big feature (evidence of plan-first workflow).
- Policy limits live in config, never hard-coded.
- Synthetic data only; code stays on laptops / the team Git repo.

(Claude initially suggested Python/FastAPI — superseded by step 3.)

## 3. Arpan: "We want to use Java (team familiarity). Repo: github.com/arpankushwaha-nt/ExpenseFlow_AIManthanTeam26"

Claude cloned the repo and scaffolded the shared foundation (verified: backend compiles, `./mvnw test` passes incl. Flyway migration).

**Stack:** Java 21 · Spring Boot 4.2 · Spring Data JPA · PostgreSQL 16 · Flyway · JUnit 5 + MockMvc (H2 in PostgreSQL mode for tests) · Micrometer/Prometheus · React + Vite + TypeScript (add Tailwind + Recharts) · Docker Compose · GitHub Actions · Prometheus + Grafana.

**Files created**
| File | Purpose |
|---|---|
| `CLAUDE.md` | Stack, commands, ALL business rules, state machine, working agreement — every Claude session reads it |
| `backend/src/main/resources/application.yml` | Policy limits, thresholds, tier-1 cities, 10% sample rate as config |
| `backend/src/main/resources/db/migration/V1__init.sql` | Full schema: users, departments, claims, lines, receipts (sha256), approval steps, payout batches, append-only audit_event |
| `docs/api.md` | API contract — frontend and backend build against it in parallel |
| `docker-compose.yml` | db + api + web (nginx proxies /api) + prometheus + grafana — `docker compose up --build` |
| `.github/workflows/ci.yml` | Maven verify, frontend build, npm audit, gitleaks secret scan |
| `ops/prometheus/alerts.yml` | Oldest pending approval > 48h, queue backlog > 200, API p95 > 1s (thresholds to be validated by the team) |
| `frontend/` | Vite React-TS scaffold, Dockerfile, nginx.conf |
| `README.md`, `docs/claude-journal.md` (entry #1), `docs/defect-log.md` | Submission docs |

**Work split**
- **Person 1 — backend** (plan mode each step):
  1. Entities + repositories + `X-User-Id` auth filter
  2. Policy engine TESTS FIRST (boundaries 500/501, 25000/25001, 100000/100001), then `PolicyEngine`
  3. Claim CRUD/submit, approval chain (approve / reject / send-back / comment, delegation), audit trail
  4. Seed data (150 employees, 8 depts, hierarchy, 3,000 claims with planted duplicates + breaches), auditor queue + bulk approve, payout + CSV export, dashboard, Micrometer gauges `expenseflow_approval_queue_size` and `expenseflow_oldest_pending_approval_hours`
- **Person 2 — frontend:** `cd frontend && npm install`, add Tailwind + Recharts. Screens: login picker, mobile-friendly claim capture with receipt upload, approver inbox with side-by-side receipt viewer, auditor table with filters + bulk select, payout screen, dashboard. Every table needs empty / loading / error states.
- **Person 3 — on arrival:** 2 ADRs (`docs/adr/`: approval-chain model, policy-as-configuration), Mermaid context + container diagram (`docs/architecture.md`), Grafana dashboard, `docs/runbook.md`, SRE drill + `docs/rca.md`, 10 written E2E cases (`docs/test-cases.md`), reusable asset (e.g. a Claude skill that generates rule-by-rule tests from the policy config). Until they arrive, Person 1 picks this up after step 3.

**Decisions made (recorded in CLAUDE.md — change there if you disagree, and write the ADR)**
- Auto-approve only if no violations AND claim total ≤ 5,000 INR.
- Missing receipt on a line > 500 INR → AUTO_REJECT. Limit breach / duplicate / weekend → ROUTE to approval.
- Claim outcome = worst outcome of its lines. 10% of auto-approved claims get `sampleAudit=true` → PENDING_AUDITOR.
- Approval thresholds are strict `>` (auditor if total > 25,000; head if total > 1,00,000).
- Auth is mocked: pick a user on a login screen; server enforces role + ownership on every endpoint.
- No Lombok; DTOs are Java records. Package-by-feature under `com.expenseflow`.

## 4. Arpan: "Push everything, including the given documents, plus a text file of this conversation for the team."
Claude copied the brief into `docs/brief/`, wrote this file, and pushed to `main`.

---

## Suggested first prompts for teammates
- Backend: "Read CLAUDE.md and docs/api.md. In plan mode, plan the JPA entities, repositories and the X-User-Id auth filter for the V1 schema. Don't write code until I approve the plan."
- Backend: "Write JUnit tests for every policy rule in CLAUDE.md, including boundary values, before any PolicyEngine implementation. Read limits from the expenseflow.policy config."
- Frontend: "Read CLAUDE.md and docs/api.md. Propose the layout and empty/loading/error states for the auditor review queue table with filters and bulk approve, mobile-friendly. Plan first."
- Review: "Act as a skeptical finance auditor. Review our approval chain design and list every way an employee or manager could bypass approvals."
