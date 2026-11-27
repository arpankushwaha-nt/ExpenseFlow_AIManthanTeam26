# **AI Manthan Hackathon \- Evaluation Guidelines**

# **What every team must evidence, by lifecycle phase**

| Phase | Track A expectation | Track B expectation | AEP learning it draws on |
| :---- | :---- | :---- | :---- |
| Architecture design | Context and container diagram, 2 ADRs, API contract | Pipeline or stream architecture, data model, 2 ADRs, data contract | AEP0 prompting (CREATE, chain-of-thought); AEP-E1 Developers and Data Engineers |
| UI and UX design | Wireframes, design tokens, clickable UI, accessibility basics. Heavily scored | One dashboard with defined metrics and a clear layout. Lightly scored | AEP0 Artifacts for prototypes and living deliverables |
| Development | Working full-stack slice with persisted data | Working ingestion, transform and serve slice | AEP-E1 Developers: Claude Code, CLAUDE.md, context management; Skills |
| Testing | Unit, API and UI tests, written test cases, defect log | Data quality checks, reconciliation, idempotency and bad-data tests | AEP-E1 Testers/QA; AEP0 hallucination mitigation (verify before ship) |
| Deployment | Docker Compose, GitHub Actions CI, one-command start | Docker Compose stack, orchestrated DAG or job, CI lint and test | AEP-E1 Developers and Data Engineers |
| Support (SRE) | Metrics, dashboard, alert, runbook, incident drill with RCA | Freshness and volume metrics, alert, backfill runbook, data incident drill | AEP-E1 SRE |
| Team practice | Claude usage journal, CLAUDE.md, one reusable skill or prompt asset | Same | AEP0 human-in-the-loop and guardrails; AEP-E1 Team Leads |

## **Evaluation rubric**

Both tracks are scored out of 100\. Track A puts 20 points on UI and UX; Track B replaces that with data correctness and quality, and keeps the UI weight small.

| Criterion | Track A (points) | Track B (points) DP | What judges look for |
| :---- | :---- | :---- | :---- |
| Functional completeness | 15 | 20 | Must-have scope works end to end on synthetic data |
| UI and UX quality | 15 | 5 | Track A: usability, responsiveness, accessibility, empty, loading and error states, consistency. Track B: dashboard clarity and metric definitions |
| Claude usage across the lifecycle | 25 | 20 | Depth and variety of use in architecture, build, test, deploy and support. Prompt quality (CREATE), CLAUDE.md, plan-first workflow, context management, evidence in a usage journal |
| Engineering and data quality | 10 | 20 | Track A: code structure, tests, API design. Track B: data model, quality checks, idempotency, reconciliation |
| Working Code, Deployment and CI/CD | 10 | 10 | One-command start, containerised stack, pipeline that runs tests. Minimum Expectation is to create working code. |
| SRE and observability | 10 | 10 | Metrics, dashboards, alert, runbook, incident drill handled with a written RCA |
| Demo and reusable AI asset | 15 | 15 | Clear 5-minute story, plus one reusable prompt pack, skill or template other squads can adopt |

**Pass-or-fail gates.** A team that breaks a gate is removed from the award ranking, but still earns its participation certificate and AEP E1 badge.

* Synthetic or public data only; open-source stack only.  
* Code stays on the laptop or in the company Git repository.  
* No pre-built solution code brought into the room.

**Submission checklist for every team**

* Repository link with a README and a one-command start  
* Architecture diagram and two ADRs  
* Test results and a defect log (Track A also lists the written UI test cases)  
* Claude usage journal with 5 to 8 entries, including at least one correction of Claude's output  
* CLAUDE.md and one reusable asset (prompt pack, skill or template)  
* Runbook and RCA from the SRE drill  
* Five-minute demo

