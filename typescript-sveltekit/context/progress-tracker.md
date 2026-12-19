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
| FEAT-01 | Frontend Setup & Scaffold | todo | 0/11 | 0 | 2026-12-06 |
| FEAT-02 | Identity & Auth (Frontend) | todo | 0/9 | 0 | 2026-12-06 |
| FEAT-03 | Analytics Dashboard (Frontend) | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-04 | Audit Log & Alerts (Frontend) | todo | 0/6 | 0 | 2026-12-06 |
| FEAT-05 | Payments & Invoices (Frontend) | todo | 0/7 | 0 | 2026-12-06 |
| FEAT-06 | Notifications (Frontend) | todo | 0/7 | 0 | 2026-12-06 |
| FEAT-07 | Messages (Frontend) | todo | 0/5 | 0 | 2026-12-06 |
| FEAT-08 | Frontend Testing & Quality Gates | todo | 0/8 | 0 | 2026-12-06 |
| FEAT-09 | Public Site (Frontend) | todo | 0/6 | 0 | 2026-12-06 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-06: template created (SvelteKit 2 + Svelte 5); every capability starts `[ ]`.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.
