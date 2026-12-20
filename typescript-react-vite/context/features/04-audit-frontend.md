# Feature 04 — Audit Log & Alerts (Frontend)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded dashboard surface)
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works.

## Goal

Give authenticated (admin) users an audit surface on `/audit`: browse the paginated audit
log with filters, review security alerts by severity/resolution, and resolve open alerts —
all through TanStack Query against the backend audit API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/audit` renders behind the auth guard (a settled `anonymous` session → `/sign-in`)
      and is role-gated via `usePermission`; a non-admin sees the forbidden state (a `403`
      never signs out).
- [ ] The audit-log table paginates and filters by `userId` / `action` / `entity`.
- [ ] The alert table paginates and filters by `severity` / `resolved`.
- [ ] Resolving an alert calls `PATCH /audit/alerts/:id/resolve`, invalidates the alerts
      query, and surfaces success/error via toast.
- [ ] Loading (skeleton), error, and empty states render on both tables.
- [ ] All HTTP flows through `api/auditApi` + the `queries/` hooks; responses typed
      via `types/auditTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/audit`, envelope `{ success, data, meta? }`.

- `GET /audit?page&limit&userId&action&entity` → paginated `AuditLog[]` with `meta`.
- `GET /audit/alerts?page&limit&severity&resolved` → paginated `SecurityAlert[]`.
- `PATCH /audit/alerts/:id/resolve` → updated `SecurityAlert`.

### UI / components used

- `features/audit/components/{AuditLogTable,AlertTable}.tsx`.
- shadcn `table`, `card`, `tabs`, `badge`, `select`/`native-select`, `button`,
  `skeleton`, `empty`, `sonner`; widget `Pager`; `shared/hooks/usePagination`;
  `shared/hooks/usePermission` (gating); `DashboardLayout`.

## Notes

### Scope

- **Audit page** (`features/audit/pages/AuditPage.tsx`, route `/audit` under `DashboardLayout`)
  — orchestrates the log table and the alerts panel (e.g. via tabs).
- **Audit-log table** (`components/AuditLogTable.tsx`) — paginated log with filters
  (`userId`, `action`, `entity`); columns for actor, action, entity, timestamp.
- **Alert table** (`components/AlertTable.tsx`) — paginated security alerts with `severity`
  + `resolved` filters and a per-row Resolve action.
- **Queries** (`queries/`, one hook per file) — `useAuditLogs.ts`, `useAlerts.ts`,
  `useResolveAlert.ts` (mutation invalidates the alerts list), key factory `auditKeys.ts`;
  typed via `types/auditTypes.ts` (`AuditLog`,
  `SecurityAlert`, `AuditListQuery`, `AlertListQuery`).
- Loading / error / empty states on both tables; resolve gives optimistic/toast feedback.
- Out of scope: writing audit entries (server-side), CSV export, alert-rule configuration.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
