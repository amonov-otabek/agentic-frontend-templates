# Feature 03 — Analytics Dashboard (Frontend)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — this is a guarded dashboard surface)
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

Give authenticated users an analytics overview on `/analytics`: headline stat cards, a
time-series chart of events, and a paginated event list — all read through TanStack Query
against the backend analytic API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/analytics` renders behind the auth guard (a settled `anonymous` session → `/sign-in`).
- [ ] Stat cards render headline metrics from `GET /analytics/dashboard`.
- [ ] The events chart renders a time series with the chart library of
      `context/architecture.md` → Stack using only chart tokens
      (`--chart-1…5`) — no hardcoded colors.
- [ ] The event list paginates via `?page&limit` and reads counts from `meta`
      (`total/page/limit`); the pager reflects `totalPages`.
- [ ] Loading (skeleton), error, and empty states render on every panel.
- [ ] Data flows through the `queries/` hooks (`useDashboard`, `useEvents`) +
      `api/analyticsApi` only — no `fetch` in components; responses typed via
      `types/analyticsTypes`.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/analytics`, envelope `{ success, data, meta? }`.

- `GET /analytics/dashboard` → `DashboardSummary` (headline metrics).
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` with `meta`.

### UI / components used

- `features/analytic/components/{StatCards,EventsChart,EventList}.tsx`.
- shadcn `card`, `chart`, `table`, `skeleton`, `empty`, `badge`; widget `Pager`;
  the chart library (`context/architecture.md` → Stack, TBD — decided at `/setup`);
  `shared/hooks/usePagination`; `DashboardLayout`.

## Notes

### Scope

- **Analytics page** (`features/analytic/pages/AnalyticsPage.tsx`, route `/analytics` under
  `DashboardLayout`) — orchestrates the summary + chart + event list.
- **Summary stat cards** (`components/StatCards.tsx`) — headline counts from the dashboard summary.
- **Events chart** (`components/EventsChart.tsx`) — time-series visualization built with
  the chart library chosen at `/setup` (recommended: `recharts` through the shadcn `chart`
  primitive, `shared/components/ui/chart`) using the chart token ramp (`--chart-1…5`).
- **Event list** (`components/EventList.tsx`) — paginated table of analytics events
  (`?page&limit`), using `shared/hooks/usePagination` + the `Pager` widget.
- **Queries** (`queries/useDashboard.ts` — summary, `queries/useEvents.ts` — paginated,
  key factory `queries/analyticsKeys.ts`); typed via `types/analyticsTypes.ts` (`DashboardSummary`, `AnalyticsEvent`,
  `EventListQuery`).
- Every panel handles loading (skeleton) / error / empty / success states.
- Out of scope: writing/emitting analytics events (server-side), CSV export, custom date-range pickers.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
