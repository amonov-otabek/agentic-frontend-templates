# Feature 05 — Payments & Invoices (Frontend)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

Payments and invoices screens: list and filter payments, create a payment, refund, list invoices, mark paid, and download the invoice PDF.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Payments route is guarded and renders in the dashboard shell.
- [ ] Payments list paginates against `GET /payments` and filters by status; amounts are formatted from minor units per locale.
- [ ] Create payment validates with Zod (server `error.fields` mapped to fields) and sends an idempotency key.
- [ ] Refund (`POST /payments/:id/refund`) asks for confirmation and updates the row; mark invoice paid works.
- [ ] Invoices list paginates against `GET /invoices`; the PDF downloads from `GET /invoices/:id/pdf`.
- [ ] Loading / empty / error / success states handled; errors branch on `error.code`.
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
