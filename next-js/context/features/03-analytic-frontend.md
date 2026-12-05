# Feature 03 — Analytics Dashboard (Frontend)

- Feature ID: FEAT-03
- Status: todo
- Depends on: 01, 02
- App: `next-js`

> Source of truth for the **analytics** feature slice — a guarded dashboard that
> summarizes activity (stat cards + chart) and lists the raw event stream from the
> backend analytic domain. The suggested build order is in `## Notes`.

## Goal

An authenticated analytics overview: at-a-glance summary metrics, a trend chart,
and a paginated event list — fetched through TanStack Query and rendered with
`recharts`, in the dashboard shell.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Analytics route is guarded (unauthenticated → sign-in) and renders inside the
      dashboard shell.
- [ ] Stat cards render `DashboardSummary` from `GET /analytics/dashboard`.
- [ ] Events chart renders the trend via `recharts` from the events data.
- [ ] Event list paginates against `GET /analytics/events` using `meta`
      (total/page/limit) + `usePagination`.
- [ ] Loading / empty / error states handled on each panel; errors branch on
      `error.code`.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `${NEXT_PUBLIC_API_URL}/api/v1`, envelope; called only from
`features/analytic/api/analytics.api.ts`.

- `GET /analytics/dashboard` → `DashboardSummary`
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` (`meta`)

### UI / components used

- `features/analytic/components/{stat-cards,events-chart,event-list}.tsx`.
- Shared UI: `card`, `chart` (recharts wrapper), `table`, `skeleton`, `empty`,
  `pagination`/`pager`; `usePagination` hook; dashboard shell from `(protected)`.

## Notes

### Scope

- **Route:** `src/app/[locale]/(protected)/analytics/page.tsx` (thin) → renders
  `features/analytic/pages/AnalyticsPage.tsx`.
- **Summary:** `StatCards.tsx` renders the dashboard summary metrics
  (`DashboardSummary`).
- **Chart:** `EventsChart.tsx` renders an events trend via `recharts`
  (`shared/components/ui/chart`).
- **Event list:** `EventList.tsx` paginated table of `AnalyticsEvent` rows with
  `usePagination` + `pager`.
- **Queries:** `queries/analytics.queries.ts` — `useDashboard`, `useEvents(query)`
  with a key factory; list invalidation on relevant mutations (read-mostly slice).
- **Types:** `types/analytics.types.ts` — `DashboardSummary`, `AnalyticsEvent`,
  `EventListQuery`.
- **Out of scope:** event ingestion/writing (backend-owned); custom report builder.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
