# Progress Tracker

Single source of truth for build state. Every stage that changes state updates this file
before finishing. Sessions resume from this file, not from chat history.

---

## Next

> The single next action. Every stage updates this line as its last step.

- Run `/setup`, then `/prototype design`, then `/prototype 01` → lock → `build FEAT-01`.

---

## Features

Statuses: `todo` · `in-progress` · `done` (derived from the capability checkboxes and open bugs).

| Feature | Title | Status | Capabilities ([x]/total) | Open bugs | Updated |
| ------- | ----- | ------ | ------------------------ | --------- | ------- |
| FEAT-01 | Frontend Setup & Scaffold | todo | 0/10 | 0 | 2026-12-20 |
| FEAT-02 | Identity & Auth (Frontend) | todo | 0/10 | 0 | 2026-12-20 |
| FEAT-03 | Analytics Dashboard (Frontend) | todo | 0/6 | 0 | 2026-12-05 |
| FEAT-04 | Audit Log & Alerts (Frontend) | todo | 0/6 | 0 | 2026-12-05 |
| FEAT-05 | Payments & Invoices (Frontend) | todo | 0/7 | 0 | 2026-12-05 |
| FEAT-06 | Notifications (Frontend) | todo | 0/7 | 0 | 2026-12-05 |
| FEAT-07 | Messages (Frontend) | todo | 0/5 | 0 | 2026-12-05 |
| FEAT-08 | Frontend Testing & Quality Gates | todo | 0/7 | 0 | 2026-12-05 |
| FEAT-09 | Public Marketing Site (Frontend) | todo | 0/6 | 0 | 2026-12-05 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-05: kit migrated to the build → /review → /solve workflow (`features/`, `bugs.md`).
  Capability counts are as written in the specs, not yet verified by `/review`.
- 2026-12-06: template ships docs only — every capability reset to `[ ]`; "Template state"
  notes renamed to "Reference implementation (not shipped)".
- 2026-12-20: template review — auth rules corrected (`403` keeps the session, single-flight
  refresh, session status `restoring | authenticated | anonymous` for guards); test harness
  moved into FEAT-01 (+1 capability); FEAT-02 +1 capability (`401` / `403` handling); feature
  files renamed to `context/ui-rules.md` → File naming. Docs only, nothing built.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
