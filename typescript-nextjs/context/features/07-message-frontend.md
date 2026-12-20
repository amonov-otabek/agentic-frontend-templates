# Feature 07 — Messages (Frontend)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

An authenticated messages area: compose a message (channel email/SMS), submit it
for async delivery, and browse the delivery list with status — through TanStack
Query in the dashboard shell.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Messages route is guarded and renders in the dashboard shell.
- [ ] Compose validates with Zod (channel email/SMS), posts `POST /messages`, shows a
      success toast, and invalidates the list; field errors mapped from `error.fields`.
- [ ] List paginates against `GET /messages` and filters by status; per-row detail
      via `GET /messages/:id`.
- [ ] Loading / empty / error / success states handled; errors branch on `error.code`.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `${NEXT_PUBLIC_API_URL}/api/v1`, envelope; called only from
`features/message/api/messageApi.ts`.

- `GET /messages?page&limit&status` → paginated `Message[]`
- `GET /messages/:id` → `Message`
- `POST /messages` → `Message` (queued for async delivery)

### UI / components used

- `features/message/components/{MessageComposeForm,MessageList}.tsx`.
- Shared UI: `field`/`input`/`textarea`/`label`, `select`/`native-select`
  (channel + status filter), `button`, `table`, `badge` (status), `dialog`/`sheet`
  (detail), `pagination` / the `Pager` widget, `empty`, `skeleton`, `sonner`; `usePagination`,
  `use-toast` hooks.

## Notes

### Scope

- **Route:** `src/app/[locale]/(protected)/messages/page.tsx` (thin) → renders
  `features/message/pages/MessagesPage.tsx`.
- **Compose** (`MessageComposeForm.tsx`): Zod-validated form — channel
  (`email` | `sms`), recipient, subject/body — calling `createMessage`.
- **List** (`MessageList.tsx`): paginated `Message` rows with a status filter
  (queued / sent / failed) and per-row detail.
- **Queries** (`queries/`, one hook per file): `useMessages.ts`, `useMessage.ts`,
  `useCreateMessage.ts` + the key factory `messageKeys.ts`; create invalidates the
  messages list key.
- **Validators / types:** `validators/createMessage.ts`;
  `types/messageTypes.ts` — `Message`, `CreateMessageDto`, `MessageListQuery`.
- **Out of scope:** worker/provider delivery internals (backend-owned); inbound
  message threads / conversations.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
