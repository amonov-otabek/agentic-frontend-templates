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
| FEAT-01 | Frontend Setup & Scaffold | todo | 0/14 | 0 | 2026-12-20 |
| FEAT-02 | Identity & Auth (Frontend) | todo | 0/13 | 0 | 2026-12-05 |
| FEAT-03 | Analytics Dashboard (Frontend) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-04 | Audit Log Viewer (Frontend) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-05 | Payments & Invoices (Frontend) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-06 | Notifications (Frontend) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-07 | Messages (Frontend) | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-08 | Frontend Testing & Quality Gate | todo | 0/8 | 0 | 2026-12-05 |
| FEAT-09 | Public Marketing Site (Frontend) | todo | 0/8 | 0 | 2026-12-05 |

---

## Session notes

Append-only, newest first. One dated line per significant event (build, review, solve,
scope change), with the gates that ran.

- 2026-12-05: kit migrated to the build → /review → /solve workflow (`features/`, `bugs.md`).
  Capability counts are as written in the specs, not yet verified by `/review`.
- 2026-12-20: template review — auth rules corrected (`403` keeps the session, single-flight
  refresh, session status `restoring | authenticated | anonymous` for guards); test harness
  capability added to FEAT-01 (+1); unit runner, i18n and chart libraries marked TBD (Open
  questions). Docs only, nothing built.

---

## Open questions

Questions waiting for the developer, with the options and the recommendation.

- **Unit test runner (`ng test`, FEAT-01)** — `context/architecture.md` → Stack says TBD.
  Options: (a) Vitest through the Angular CLI unit-test builder, (b) Jest, (c) Karma +
  Jasmine. Recommended: (a) — the default of current Angular, no extra runner config.
- **i18n library (FEAT-01)** — Stack says TBD. Options: (a) Transloco, (b)
  `@ngx-translate/core`, (c) built-in `@angular/localize` (compile-time, one build per
  locale — no instant toggle). Recommended: (a) — runtime switch without a reload.
- **Chart library (FEAT-03)** — Stack says TBD. Options: (a) `ng2-charts` (Chart.js), (b)
  `ngx-echarts`, (c) `@swimlane/ngx-charts`. Recommended: (a) — smallest surface for
  line / bar / pie.

Each is decided at `/setup`; then replace the TBD row in the Stack table.
