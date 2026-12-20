# Feature 03 — Analytics Dashboard (Frontend)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

The admin analytics dashboard: stat cards, an events trend chart, and a paginated event list from the backend analytic module.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Analytics route is guarded and admin-gated (a non-admin sees the forbidden state — a 403 never signs out); renders inside the dashboard shell.
- [ ] Stat cards render the summary from `GET /analytics/dashboard`.
- [ ] Events trend chart renders with `layerchart` (shadcn-svelte chart) using chart tokens only.
- [ ] Event list paginates against `GET /analytics/events` using `meta`.
- [ ] Loading / empty / error states on each panel; errors branch on `error.code`.
- [ ] Tokens-only styling, a11y (`svelte-check` clean), `pnpm lint`, `pnpm check`, `pnpm build`, and `pnpm test` pass; design lint has zero errors.

## Contract

### Consumed API

The backend endpoints named in the capabilities above; every one is added to the
consumed-endpoints registry in `context/api-context.md` when first called.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
