# Feature 02 — Identity & Auth (Frontend)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01 (scaffold: API client, providers, router, layouts, theme, i18n)
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the full identity surface work end-to-end against the backend
`/api/v1` identity API: token persistence with refresh rotation, guarded dashboard
routes, email verification, password reset, 2FA, profile/settings, and an admin
user-management surface gated by role.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API; access token in memory, refresh
      persisted in `localStorage` and rehydrated on startup.
- [ ] Refresh rotation works: expired access → one silent refresh shared by parallel `401`s,
      each request retried once; revoked/invalid refresh → sign-out and redirect to
      `/sign-in`; a `401` from sign-in / sign-up / refresh / 2FA verify shows an inline
      credentials error with no refresh; a `403` shows the forbidden state and keeps the session.
- [ ] On `requires_two_fa`, the pending token is stashed and `/two-factor` completes auth.
- [ ] Session restore: `loadSession()` moves the status `restoring` → `authenticated` |
      `anonymous`; dashboard routes show the loading state while `restoring` and redirect only
      a settled `anonymous` session to `/sign-in` — a signed-in user who reloads a deep link
      stays on it, and sign-in returns to the requested URL; authenticated users skip the
      auth group.
- [ ] Email-link verification, forgot → reset, and change-password flows work.
- [ ] 2FA full cycle: status → setup (QR) → enable (backup codes) → sign-in challenge
      verify → disable.
- [ ] Settings page edits profile, lists + revokes sessions (single + all), and manages 2FA.
- [ ] Admin users page lists (paginated), shows detail, toggles active, assigns a role,
      and deletes — gated by `usePermission`; a non-admin sees the forbidden state (never a
      sign-out).
- [ ] Server field errors (`error.fields`) map onto the right form inputs; assertions
      branch on `error.code`, never message text.
- [ ] All copy + validation errors localized (en/ru/uz); auth state in the Zustand store;
      mutations invalidate query keys.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `/api/v1`, envelope `{ success, data, meta? }`. Branch on `error.code` / `error.fields`.

- **Auth:** `POST /auth/sign-in` (2FA → `requires_two_fa` + `pending_token`, else `tokens`)
  · `POST /auth/sign-up` · `POST /auth/refresh` (rotate pair) · `POST /auth/logout`.
- **Verify / password:** `POST /auth/verify-email-link` · `POST /auth/forgot-password`
  · `POST /auth/reset-password` · `PATCH /auth/password`.
- **2FA:** `GET /2fa/status` · `POST /2fa/setup` (secret + QR) · `POST /2fa/enable`
  (backup codes) · `POST /2fa/verify` (challenge → tokens) · `DELETE /2fa/disable`.
- **Profile:** `GET /profile/me` · `PATCH /profile/me`.
- **Sessions:** `GET /sessions` · `DELETE /sessions/:id` · `DELETE /sessions`.
- **Admin (role-gated):** `GET /admin/users` (paginated) · `GET /admin/users/:id`
  · `PATCH /admin/users/:id/toggle-active` · `PATCH /admin/users/:id/role` ·
  `DELETE /admin/users/:id` · `GET /admin/roles`.

### UI / components used

- `features/identity/components/*`: `SignInForm.tsx`, `SignUpForm.tsx`, `TwoFactorForm.tsx`,
  `ForgotPasswordForm.tsx`, `ResetPasswordForm.tsx`, `VerifyEmailView.tsx`, `AuthBanner.tsx`,
  `ProfileForm.tsx`, `PasswordForm.tsx`, `TwoFactorCard.tsx`, `SessionsTable.tsx`,
  `UsersTable.tsx`, `RolesTable.tsx`.
- shadcn primitives (`button`, `card`, `input`, `field`, `label`, `tabs`, `table`,
  `dialog`, `alert-dialog`, `badge`, `input-otp`, `pagination`, `sonner`), `shared/hooks`
  (`usePermission`, `usePagination`, `use-toast`), `AuthLayout` / `DashboardLayout`.

## Notes

### Scope

- **Auth pages** (`AuthLayout` group, `features/identity/pages/*`):
  - `SignInPage.tsx` — identifier (email/phone) + password, `remember_me`, `trust_device`;
    on `requires_two_fa` stash the pending token and route to `/two-factor`.
  - `SignUpPage.tsx` — email/phone + password + names, terms/privacy acceptance.
  - `VerifyEmailPage.tsx` — consume an email-link token (`/auth/verify-email-link`).
  - `ForgotPasswordPage.tsx` — request a reset email.
  - `ResetPasswordPage.tsx` — submit token + new password.
  - `TwoFactorPage.tsx` — complete the 2FA challenge with the pending token.
- **Settings page** (`features/identity/pages/SettingsPage.tsx` under `DashboardLayout`,
  `/settings`) — profile edit, password change, 2FA setup/enable/disable, active-session
  list + revoke / revoke-all.
- **Admin users page** (`features/identity/pages/UsersPage.tsx`, `/users`) — paginated user
  list, detail, toggle-active, role assignment, delete; roles list. Gated by role via
  `shared/hooks/usePermission`.
- **Session / token handling** (`services/authService.ts`) — persist access + refresh in
  `localStorage`, hydrate via `loadSession()`, in-memory bearer; refresh-token rotation
  through the client's single-flight flow (this service registers the refresh call and the
  session-lost callback); sign-out (clear tokens, store, query cache + redirect `/sign-in`)
  only when a refresh fails — never on a `403`; pending-2FA token in `sessionStorage`. Rules:
  `context/architecture.md` → Cross-cutting invariants.
- **Client auth state** (`store/authStore.ts`, Zustand) — `user`, `status`
  (`restoring | authenticated | anonymous`), `setUser`, `clear`; `loadSession()` settles the
  status and `useMe` fills `user`; the route guard reads `status` only.
- **Validators** (`validators/`, one Zod schema file per input surface: `signIn.ts`,
  `signUp.ts`, `forgotPassword.ts`, `resetPassword.ts`, `twoFactor.ts`, `profile.ts`,
  `changePassword.ts`); server field errors (`error.fields`) map onto inputs.
- **Queries** (`queries/`, one hook per file named after the hook) — `useMe.ts`,
  `useSignIn.ts`, `useSignUp.ts`, `useSignOut.ts`, `useVerifyTwoFactor.ts`,
  `useForgotPassword.ts`, `useResetPassword.ts`, `useVerifyEmail.ts`,
  profile/password/2FA/session hooks, admin user hooks, and the key factory `authKeys.ts`;
  mutations invalidate the relevant query keys.
- Out of scope: OAuth providers, devices/security center, and address book (add as token
  follow-ups only if the backend exposes them — not in the base template).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
