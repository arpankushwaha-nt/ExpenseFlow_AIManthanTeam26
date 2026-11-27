# ExpenseFlow — AI Manthan Team 26

Expense claims with a config-driven policy engine, multi-level approval chain, auditor review queue,
payout CSV export, dashboard and append-only audit trail. Synthetic data only.

## One-command start
```bash
docker compose up --build
```
| Service | URL |
|---|---|
| Web app | http://localhost:5173 |
| API | http://localhost:8080/api |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Seed data loads on first start: 150 employees, 8 departments, 3,000 historical claims (with planted duplicates and limit breaches).
Log in by picking a user (employee / manager / auditor / head) on the login screen.

## Docs
- Business rules & conventions: [CLAUDE.md](CLAUDE.md)
- API contract: [docs/api.md](docs/api.md)
- Architecture & ADRs: [docs/architecture.md](docs/architecture.md), [docs/adr/](docs/adr/)
- Tests & defects: [docs/test-cases.md](docs/test-cases.md), [docs/defect-log.md](docs/defect-log.md)
- SRE: [docs/runbook.md](docs/runbook.md), [docs/rca.md](docs/rca.md)
- Claude usage journal: [docs/claude-journal.md](docs/claude-journal.md)
