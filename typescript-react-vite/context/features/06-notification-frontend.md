# Feature 06 — Notifications (Frontend)

- Feature ID: FEAT-06
- Status: todo
- Depends on: FEAT-01 (scaffold), FEAT-02 (auth — guarded dashboard surface)
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-06"; `/review 06` records what works.

## Goal

Give authenticated users a notifications surface on `/notifications`: read the feed, see
the unread count, mark one or all read, and manage delivery preferences — all through
TanStack Query against the backend notification API.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `/notifications` renders behind the auth guard (a settled `anonymous` session →
      `/sign-in`).
- [ ] The feed paginates, supports an `unread_only` filter, and shows read/unread state.
- [ ] The unread-count badge reflects `GET /notifications/unread-count` and updates after
      mark-read / mark-all-read.
- [ ] Mark-read and mark-all-read call their endpoints and invalidate the feed + unread count.
- [ ] The preferences form loads current prefs and persists via `PUT`; success/error toast;
      optimistic update reverts on error.
- [ ] Loading, error, and empty states render.
- [ ] All HTTP flows through `api/notificationApi` + the `queries/` hooks;
      responses typed via `types/notificationTypes`; no `fetch` in components.
- [ ] All labels localized (en/ru/uz).
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1/notifications`, envelope `{ success, data, meta? }`.

- `GET /notifications?page&limit&unread_only` → paginated `AppNotification[]` with `meta`.
- `GET /notifications/unread-count` → `{ unread }`.
- `GET /notifications/preferences` → `NotificationPreferences`.
- `PUT /notifications/preferences` → `NotificationPreferences`.
- `PATCH /notifications/:id/read` → `AppNotification`.
- `PATCH /notifications/read-all` → `{ updated }`.

### UI / components used

- `features/notification/components/{NotificationList,PreferencesForm}.tsx`.
- shadcn `card`, `table`/`item`, `switch`, `checkbox`, `badge`, `button`, `tabs`,
  `skeleton`, `empty`, `sonner`; widget `Pager`; `shared/hooks/usePagination`;
  `DashboardLayout`.

## Notes

### Scope

- **Notifications page** (`features/notification/pages/NotificationsPage.tsx`, route
  `/notifications` under `DashboardLayout`) — orchestrates the feed + preferences.
- **Notification list** (`components/NotificationList.tsx`) — paginated feed with an
  unread-only filter; per-item Mark-read and a Mark-all-read action; visual read/unread state.
- **Unread count** — `useUnreadCount` drives a badge (suitable for the dashboard header /
  user nav) and refreshes after mark-read.
- **Preferences form** (`components/PreferencesForm.tsx`) — channel/category toggles; loads
  current preferences and persists via PUT (optimistic update where safe).
- **Queries** (`queries/`, one hook per file) — `useNotifications.ts`, `useUnreadCount.ts`,
  `usePreferences.ts`, `useUpdatePreferences.ts`, `useMarkRead.ts`, `useMarkAllRead.ts`, key
  factory `notificationKeys.ts`; mutations invalidate the feed + unread count. Typed via
  `types/notificationTypes.ts`
  (`AppNotification`, `NotificationPreferences`, `NotificationListQuery`).
- Loading / error / empty / success states.
- Out of scope: real-time push/socket delivery (not wired in this template), per-notification deep links.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
