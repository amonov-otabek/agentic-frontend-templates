# Feature 07 — Messages (Frontend)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded dashboard surface)
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Give authenticated users a messages surface on `/messages`: compose a message to a chosen
channel and watch its delivery status in a paginated list — all through TanStack Query
against the backend message API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/messages` renders behind the auth guard (a settled `anonymous` session → `/sign-in`).
- [ ] The compose form validates with Zod, posts to `POST /messages` with the chosen
      channel, invalidates the list, and shows success/error via toast; server field errors
      map onto inputs.
- [ ] The message list paginates and filters by `status` (counts from `meta`) and renders
      channel + delivery-status badges.
- [ ] Loading, error, and empty states render on the form and list.
- [ ] All HTTP flows through `api/messageApi` + the `queries/` hooks; responses typed
      via `types/messageTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/messages`, envelope `{ success, data, meta? }`.

- `GET /messages?page&limit&status` → paginated `Message[]` with `meta`.
- `GET /messages/:id` → `Message`.
- `POST /messages` → `Message` (enqueues `email.jobs` / `sms.jobs` server-side).

### UI / components used

- `features/message/components/{MessageComposeForm,MessageList}.tsx`.
- shadcn `card`, `table`, `input`, `textarea`, `field`, `select`/`native-select`,
  `button`, `badge`, `skeleton`, `empty`, `sonner`; widget `Pager`;
  `shared/hooks/usePagination`; `DashboardLayout`.

## Notes

### Scope

- **Messages page** (`features/message/pages/MessagesPage.tsx`, route `/messages` under
  `DashboardLayout`) — orchestrates the compose form + message list.
- **Compose form** (`components/MessageComposeForm.tsx`) — Zod-validated
  (`validators/createMessage.ts`): channel (`email` | `sms`), recipient, subject/body;
  create mutation enqueues an async delivery job server-side.
- **Message list** (`components/MessageList.tsx`) — paginated, filterable by `status`;
  shows channel, recipient, and delivery status (queued/sent/failed) badges.
- **Queries** (`queries/`, one hook per file) — `useMessages.ts` (paginated),
  `useMessage.ts` (detail), `useCreateMessage.ts` (invalidates the list), key factory
  `messageKeys.ts`. Typed via `types/messageTypes.ts`
  (`Message`, `CreateMessageDto`, `MessageListQuery`).
- Loading / error / empty / success states; status badges via the semantic tokens of `context/ui-context.md`.
- Out of scope: live status streaming, provider/template configuration (server-side), threaded conversations.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
