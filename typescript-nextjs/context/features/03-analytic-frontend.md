# Feature 03 — Analytics Dashboard (Frontend)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

An authenticated analytics overview: at-a-glance summary metrics, a trend chart,
and a paginated event list — fetched through TanStack Query and rendered with
`recharts`, in the dashboard shell.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Analytics route is guarded (a settled `anonymous` session → sign-in) and renders
      inside the dashboard shell.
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
`features/analytic/api/analyticsApi.ts`.

- `GET /analytics/dashboard` → `DashboardSummary`
- `GET /analytics/events?page&limit` → paginated `AnalyticsEvent[]` (`meta`)

### UI / components used

- `features/analytic/components/{StatCards,EventsChart,EventList}.tsx`.
- Shared UI: `card`, `chart` (recharts wrapper), `table`, `skeleton`, `empty`,
  `pagination` / the `Pager` widget; `usePagination` hook; dashboard shell from `(protected)`.

## Notes

### Scope

- **Route:** `src/app/[locale]/(protected)/analytics/page.tsx` (thin) → renders
  `features/analytic/pages/AnalyticsPage.tsx`.
- **Summary:** `StatCards.tsx` renders the dashboard summary metrics
  (`DashboardSummary`).
- **Chart:** `EventsChart.tsx` renders an events trend via `recharts`
  (`shared/components/ui/chart`).
- **Event list:** `EventList.tsx` paginated table of `AnalyticsEvent` rows with
  `usePagination` + `Pager`.
- **Queries:** `queries/useDashboard.ts`, `queries/useEvents.ts` (`useEvents(query)`)
  with the key factory `queries/analyticsKeys.ts`; list invalidation on relevant mutations (read-mostly slice).
- **Types:** `types/analyticsTypes.ts` — `DashboardSummary`, `AnalyticsEvent`,
  `EventListQuery`.
- **Out of scope:** event ingestion/writing (backend-owned); custom report builder.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
