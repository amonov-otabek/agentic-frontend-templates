# Feature 05 — Payments & Invoices (Frontend)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

An authenticated payments area: browse payments (filter by status), create a new
payment, refund an existing one, and browse + pay invoices — fetched and mutated
through TanStack Query in the dashboard shell.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Payments route is guarded and renders in the dashboard shell.
- [ ] Payments list paginates against `GET /payments` and filters by status.
- [ ] Create payment validates with Zod (field errors mapped from `error.fields`)
      and invalidates the payments list on success.
- [ ] Refund (`POST /payments/:id/refund`) updates the row; pay invoice
      (`PATCH /invoices/:id/pay`) updates the invoice row.
- [ ] Invoices list paginates against `GET /invoices` and filters by status.
- [ ] Loading / empty / error / success states handled; errors branch on `error.code`.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `${NEXT_PUBLIC_API_URL}/api/v1`, envelope; called only from
`features/payment/api/paymentApi.ts`.

- `GET /payments?page&limit&status` → paginated `Payment[]`
- `POST /payments` → `Payment`
- `POST /payments/:id/refund` → `Payment`
- `GET /invoices?page&limit&status` → paginated `Invoice[]`
- `PATCH /invoices/:id/pay` → `Invoice`

### UI / components used

- `features/payment/components/{PaymentList,PaymentCreateForm,InvoiceList}.tsx`.
- Shared UI: `table`, `badge` (status), `select`/`native-select` (filter), `dialog`
  (create/refund/pay confirm), `field`/`input`/`label`, `button`,
  `pagination` / the `Pager` widget, `empty`, `skeleton`, `sonner`; `usePagination`,
  `use-toast` hooks.

## Notes

### Scope

- **Route:** `src/app/[locale]/(protected)/payments/page.tsx` (thin) → renders
  `features/payment/pages/PaymentsPage.tsx`.
- **Payments list** (`PaymentList.tsx`): paginated `Payment` rows with a status
  filter and a per-row refund action.
- **Create payment** (`PaymentCreateForm.tsx`): Zod-validated form (amount /
  currency / metadata) calling `createPayment`.
- **Invoices list** (`InvoiceList.tsx`): paginated `Invoice` rows with a status
  filter and a per-row pay action.
- **Queries** (`queries/`, one hook per file): `usePayments.ts`, `useCreatePayment.ts`,
  `useRefundPayment.ts`, `useInvoices.ts`, `usePayInvoice.ts` + the key factory
  `paymentKeys.ts`; mutations invalidate the respective list keys.
- **Validators / types:** `validators/createPayment.ts`;
  `types/paymentTypes.ts` — `Payment`, `Invoice`, `CreatePaymentDto`,
  `PaymentListQuery`, `InvoiceListQuery`.
- **Out of scope:** real payment-gateway integration / checkout redirects
  (backend-owned); subscription management.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
