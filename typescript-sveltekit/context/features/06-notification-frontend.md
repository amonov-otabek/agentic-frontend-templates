# Feature 06 — Notifications (Frontend)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

The notification feed with live updates, unread count, mark-read actions and preferences.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Notifications route is guarded and renders in the dashboard shell.
- [ ] Feed paginates against `GET /notifications` with an unread-only filter.
- [ ] Unread count in the header renders from `GET /notifications/unread-count` and updates live through the transport of `context/architecture.md` → Stack → Realtime (TBD — decided at `/setup`).
- [ ] Mark-read (`PATCH /notifications/:id/read`) and mark-all-read update the feed and count without a reload.
- [ ] Preferences load and save (`GET`/`PUT /notifications/preferences`) with a per-channel toggle form.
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
