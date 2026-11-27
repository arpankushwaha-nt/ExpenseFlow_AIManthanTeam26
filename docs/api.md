# ExpenseFlow API contract (v1)

Base: `/api`. All requests carry `X-User-Id`. Errors: `{ "error": "CODE", "message": "..." }`
with 400 validation · 403 forbidden · 404 not found · 409 illegal state transition.
Money: number in INR (2 decimals). Dates: `YYYY-MM-DD`. Timestamps: ISO-8601.

## Users
- `GET /api/users` → `[{id, name, email, role, departmentId, departmentName, managerId}]` (for mock login picker)
- `GET /api/me` → current user + `{onLeave, delegateId}`
- `PUT /api/me/leave` `{leaveFrom, leaveTo, delegateId}` → delegation

## Claims
Claim: `{id, employeeId, employeeName, departmentName, title, status, total, policyOutcome, sampleAudit, createdAt, submittedAt, lines:[Line], flags:[string]}`
Line: `{id, category: MEAL|HOTEL|CAB|OTHER, description, vendor, city, amount, expenseDate, receiptId|null, outcome: OK|ROUTE|REJECT, reasons:[string]}`
Status: `DRAFT|SUBMITTED|AUTO_REJECTED|PENDING_MANAGER|PENDING_AUDITOR|PENDING_HEAD|SENT_BACK|REJECTED|APPROVED|IN_PAYOUT|PAID`

- `GET /api/claims?mine=true&status=&page=&size=` → `{items:[Claim], total}` (employees forced to own)
- `POST /api/claims` `{title, lines:[{category, description, vendor, city, amount, expenseDate, receiptId}]}` → Claim (DRAFT)
- `PUT /api/claims/{id}` same body → Claim (only DRAFT/SENT_BACK, owner only)
- `GET /api/claims/{id}` → Claim + `approvals:[{step, approverName, action, comment, at}]`
- `POST /api/claims/{id}/submit` → Claim (policy runs; status per state machine)
- `POST /api/claims/validate` same body as create → lines with outcome/reasons (live preview, no save)

## Receipts
- `POST /api/receipts` multipart `file` → `{id, fileName, contentType, sha256}`
- `GET /api/receipts/{id}` → file bytes (owner, their approvers, auditor, head)

## Approvals
- `GET /api/approvals/inbox` → `[Claim]` pending for me (incl. delegated, marked `delegatedFrom`)
- `POST /api/claims/{id}/actions` `{action: APPROVE|REJECT|SEND_BACK|COMMENT, comment}` → Claim

## Auditor queue
- `GET /api/audit-queue?status=&departmentId=&category=&minAmount=&maxAmount=&flag=DUPLICATE|LIMIT|WEEKEND|SAMPLE&page=&size=` → `{items:[Claim], total}`
- `POST /api/audit-queue/bulk-approve` `{claimIds:[...] , comment}` → `{approved:[ids], failed:[{id, reason}]}`

## Payouts (AUDITOR/HEAD)
- `POST /api/payouts` `{claimIds?: [...]}` (default: all APPROVED) → `{batchId, claimCount, total}` (claims → IN_PAYOUT)
- `GET /api/payouts` → `[{batchId, createdAt, claimCount, total, status}]`
- `GET /api/payouts/{batchId}/export.csv` → CSV, claims → PAID
  CSV header: `BATCH_ID,TXN_REF,EMPLOYEE_ID,EMPLOYEE_NAME,BANK_ACCOUNT,IFSC,AMOUNT,CURRENCY,NARRATION,VALUE_DATE`

## Dashboard (MANAGER scoped to team; AUDITOR/HEAD all)
- `GET /api/dashboard?from=&to=` → `{spendByCategory:[{key,total}], spendByDepartment:[{key,total}], spendByMonth:[{key,total}], violations:{duplicate, limit, missingReceipt, weekend}, avgApprovalHours, pendingCount, oldestPendingHours}`

## Audit trail
- `GET /api/claims/{id}/audit` → `[{at, actorName, onBehalfOfName, action, fromStatus, toStatus, detail}]`
