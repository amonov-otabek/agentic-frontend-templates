# Feature 05 — Payments & Invoices (Frontend)

- Feature ID: FEAT-05
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded dashboard surface)
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-05"; `/review 05` records what works.

## Goal

Give authenticated users a payments surface on `/payments`: list payments (filter by
status), create a payment, refund a payment, and list + pay invoices — all through
TanStack Query against the backend payment API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/payments` renders behind the auth guard (a settled `anonymous` session → `/sign-in`).
- [ ] The payment list paginates and filters by `status` (counts from `meta`).
- [ ] Creating a payment validates with Zod, posts to `POST /payments`, invalidates the
      list, and shows success/error via toast; server field errors map onto inputs.
- [ ] Refunding a payment confirms, calls `POST /payments/:id/refund`, and refetches.
- [ ] The invoice list paginates/filters by `status`; Pay calls `PATCH /invoices/:id/pay`
      and refetches.
- [ ] Loading, error, and empty states render on every list/form.
- [ ] All HTTP flows through `api/paymentApi` + the `queries/` hooks; responses typed
      via `types/paymentTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`.

- `GET /payments?page&limit&status` → paginated `Payment[]` with `meta`.
- `POST /payments` → `Payment`.
- `POST /payments/:id/refund` (`{ amount }`) → `Payment`.
- `GET /invoices?page&limit&status` → paginated `Invoice[]`.
- `PATCH /invoices/:id/pay` → `Invoice`.

### UI / components used

- `features/payment/components/{PaymentList,PaymentCreateForm,InvoiceList}.tsx`.
- shadcn `table`, `card`, `input`, `field`, `select`/`native-select`, `button`,
  `dialog`/`alert-dialog` (refund/pay confirm), `badge`, `skeleton`, `empty`, `sonner`;
  widget `Pager`; `shared/hooks/usePagination`; `DashboardLayout`.

## Notes

### Scope

- **Payments page** (`features/payment/pages/PaymentsPage.tsx`, route `/payments` under
  `DashboardLayout`) — orchestrates the payments list, the create form, and the invoices list.
- **Payment list** (`components/PaymentList.tsx`) — paginated, filterable by `status`; per-row
  refund action.
- **Payment create form** (`components/PaymentCreateForm.tsx`) — Zod-validated
  (`validators/createPayment.ts`) amount/currency/description; create mutation.
- **Invoice list** (`components/InvoiceList.tsx`) — paginated, filterable by `status`; per-row
  Pay action.
- **Queries** (`queries/`, one hook per file) — `usePayments.ts`, `useCreatePayment.ts`,
  `useRefundPayment.ts`, `useInvoices.ts`, `usePayInvoice.ts`, key factory `paymentKeys.ts`;
  mutations invalidate the relevant lists. Typed via `types/paymentTypes.ts` (`Payment`, `Invoice`, `CreatePaymentDto`,
  `PaymentListQuery`, `InvoiceListQuery`).
- Loading / error / empty / success states; status badges via the semantic tokens of `context/ui-context.md`.
- Out of scope: a real payment-gateway integration, checkout/redirect flows, webhooks (server-side).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
