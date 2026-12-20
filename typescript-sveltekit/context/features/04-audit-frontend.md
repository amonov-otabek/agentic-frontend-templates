# Feature 04 — Audit Log & Alerts (Frontend)

- Feature ID: FEAT-04
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-04"; `/review 04` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

The admin audit viewer: a filterable audit-log table and a security-alerts table with a resolve action.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Audit route is guarded and admin-gated (a non-admin sees the forbidden state — a 403 never signs out); renders in the dashboard shell.
- [ ] Audit-log table paginates against `GET /audit` and filters by user / action / date (filters in the URL query).
- [ ] Alerts table paginates against `GET /audit/alerts` and filters by severity / resolved.
- [ ] Resolving an alert calls `PATCH /audit/alerts/:id/resolve` and invalidates the alerts query.
- [ ] Loading / empty / error states handled; errors branch on `error.code`.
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
