# Feature 06 — Notifications (Frontend)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

An authenticated notifications area: a paginated feed with read/unread state, an
unread count, mark-read / mark-all-read actions, and a preferences form — through
TanStack Query in the dashboard shell.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Notifications route is guarded and renders in the dashboard shell.
- [ ] Feed paginates against `GET /notifications` with an unread-only filter.
- [ ] Unread count renders from `GET /notifications/unread-count`.
- [ ] Mark-read (`PATCH /notifications/:id/read`) and mark-all-read
      (`PATCH /notifications/read-all`) update state and invalidate the feed +
      unread-count keys.
- [ ] Preferences load (`GET …/preferences`) and save (`PUT …/preferences`) with a
      success toast; field errors mapped from `error.fields`.
- [ ] Loading / empty / error states handled; errors branch on `error.code`.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `${NEXT_PUBLIC_API_URL}/api/v1`, envelope; called only from
`features/notification/api/notificationApi.ts`.

- `GET /notifications?page&limit&unread_only` → paginated `AppNotification[]`
- `GET /notifications/unread-count` → `{ unread: number }`
- `PATCH /notifications/:id/read` → `AppNotification`
- `PATCH /notifications/read-all` → `{ updated: number }`
- `GET /notifications/preferences` → `NotificationPreferences`
- `PUT /notifications/preferences` → `NotificationPreferences`

### UI / components used

- `features/notification/components/{NotificationList,PreferencesForm}.tsx`.
- Shared UI: `card`, `badge` (unread), `switch`/`checkbox` (preferences), `button`,
  `table`/`item`, `pagination` / the `Pager` widget, `empty`, `skeleton`, `sonner`;
  `usePagination`, `use-toast` hooks.

## Notes

### Scope

- **Route:** `src/app/[locale]/(protected)/notifications/page.tsx` (thin) → renders
  `features/notification/pages/NotificationsPage.tsx`.
- **Feed** (`NotificationList.tsx`): paginated `AppNotification` rows, an
  unread-only filter, per-row mark-read, and a mark-all-read action; unread count
  badge.
- **Preferences** (`PreferencesForm.tsx`): edit channel preferences
  (`NotificationPreferences`) and save.
- **Queries** (`queries/`, one hook per file): `useNotifications.ts`,
  `useUnreadCount.ts`, `useMarkRead.ts`, `useMarkAllRead.ts`, `usePreferences.ts`,
  `useUpdatePreferences.ts` + the key factory `notificationKeys.ts`; mutations invalidate
  the feed + unread-count keys.
- **Types:** `types/notificationTypes.ts` — `AppNotification`,
  `NotificationListQuery`, `NotificationPreferences`.
- **Out of scope:** real-time push / websocket delivery (backend-owned); per-event
  templating.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
