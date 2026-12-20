# Feature 02 — Identity & Auth (Frontend)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

Make sign-in / sign-up and the full identity surface work end-to-end: token
persistence + in-memory bearer, refresh re-auth, 2FA challenge hop, guarded
routes, profile & security settings, and an admin-only user-management area —
all localized and tokens-themed.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in (identifier + password) work against the live API; access
      token in memory + persisted, refresh persisted.
- [ ] 2FA: `requires_two_fa` stashes `pending_token` in `sessionStorage`; the
      two-factor page exchanges it at `/2fa/verify` for the token pair.
- [ ] Session restore on reload: `loadSession` moves the status `restoring` →
      `authenticated` | `anonymous` (one refresh if the stored access token is rejected);
      sign-out revokes the refresh token and clears storage + query cache.
- [ ] `(protected)` routes show the loading state while `restoring` and redirect only a
      settled `anonymous` session to sign-in — a signed-in user who reloads a deep link stays
      on it; after sign-in the user returns to the requested URL; authenticated users are
      kept out of the `(auth)` group.
- [ ] `401` / `403` handling: parallel `401`s trigger one refresh and each request retries
      once; a `401` from sign-in / sign-up / refresh / 2FA verify shows an inline credentials
      error with no refresh; only a failed refresh signs the user out; a `403` shows the
      forbidden state in place and keeps the session.
- [ ] Email verification (link), forgot → reset password flows work; resend respects
      backend rate limits (surfaced via `error.code`).
- [ ] Settings: profile edit persists; password change works; 2FA setup → enable
      (backup codes shown) → disable cycle; sessions list + revoke / revoke-all.
- [ ] Admin users area gated by `usePermission` (admin) + the route guard: list,
      detail, toggle-active, role assign, delete, roles list; a non-admin sees the forbidden
      state (a `403` never signs out).
- [ ] Zod field errors map onto form fields; assertions branch on `error.code`.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

Base `${NEXT_PUBLIC_API_URL}/api/v1`, envelope `{ success, data, error, meta }`.

- **Auth:** `POST /auth/sign-up` · `POST /auth/sign-in` (2FA-enabled → `requires_two_fa` + `pending_token`, not tokens) · `POST /auth/refresh` (new pair) · `POST /auth/logout`
- **Verify / password:** `POST /auth/verify-email-link` · `POST /auth/forgot-password` · `POST /auth/reset-password`
- **2FA:** `GET /2fa/status` · `POST /2fa/setup` (secret + QR) · `POST /2fa/enable` (→ backup codes) · `POST /2fa/verify` (challenge → token pair) · `DELETE /2fa/disable`
- **Profile / sessions:** `GET /profile/me` · `GET /sessions` · `DELETE /sessions/:id` · `DELETE /sessions`
- **Admin (RBAC):** `GET /admin/users` · `GET /admin/users/:id` · `PATCH /admin/users/:id/toggle-active` · `PATCH /admin/users/:id/role` · `DELETE /admin/users/:id` · `GET /admin/roles`
- Types mirror the backend: `PublicUser`, `AuthResponse`, `TokenPair`, `SignInDto`,
  `SignUpDto`, `Session`, `TwoFaStatus`, `TwoFaSetup`, `AdminUser`, `Role`.

### UI / components used

- `features/identity/components/`: `SignInForm.tsx`, `SignUpForm.tsx`,
  `TwoFactorForm.tsx`, `ForgotPasswordForm.tsx`, `ResetPasswordForm.tsx`,
  `VerifyEmailView.tsx`, `AuthBanner.tsx`, `ProfileForm.tsx`, `PasswordForm.tsx`,
  `TwoFactorCard.tsx`, `SessionsTable.tsx`, `UsersTable.tsx`, `RolesTable.tsx`.
- `(auth)/layout.tsx` auth shell; `(protected)/layout.tsx` dashboard guard shell.
- Shared UI primitives (`button`, `card`, `input`, `field`, `label`, `input-otp`,
  `table`, `dialog`, `badge`, `tabs`, `sonner`); `usePermission`, `use-toast`,
  `usePagination` hooks; `Link`/`redirect` from `shared/i18n/navigation`.

## Notes

### Scope

- **Auth pages (8) under `src/app/[locale]/(auth)/` + `(protected)`:**
  `sign-up`, `sign-in`, `verify-email`, `forgot-password`, `reset-password`,
  `two-factor` (`(auth)` group), plus `settings` and admin `users` (`(protected)`
  group). Route files are thin and render `features/identity/pages/*`.
- **Session / token handling** (`services/authService.ts`): persist access +
  refresh to `localStorage` (`auth.access_token` / `auth.refresh_token`), prime the
  in-memory bearer via `setAccessToken`, hydrate on startup (`loadSession`), clear on
  sign-out (revokes refresh via `/auth/logout`). The 2FA challenge `pending_token` is
  stashed in `sessionStorage` across the sign-in → two-factor hop and exchanged at
  `/2fa/verify`. The service registers the refresh call and the session-lost callback
  with the typed client (FEAT-01) — the `401` / `403` rules are in
  `context/architecture.md` → Cross-cutting invariants.
- **State:** Zustand `store/authStore.ts` (`user`, `status`:
  `restoring | authenticated | anonymous`, `setUser`, `clear`) with the auto-selector
  helper; key factory `queries/authKeys.ts` (`authKeys.me`).
- **Queries** (`queries/`, one hook per file named after the hook — `useMe.ts`,
  `useSignIn.ts`, `useSignUp.ts`, `useSignOut.ts`, `useVerifyTwoFactor.ts`,
  `useForgotPassword.ts`, `useResetPassword.ts`, `useVerifyEmail.ts`); settings hooks
  (profile/password/sessions/2FA); admin hooks (users list/detail/toggle/role/delete/roles).
- **Validators** (`validators/`, one Zod schema file per input surface: `signIn.ts`,
  `signUp.ts`, `forgotPassword.ts`, `resetPassword.ts`, `twoFactor.ts`, `profile.ts`,
  `password.ts`) — field errors map onto form fields via the envelope's `error.fields`.
- **Profile / settings hub** (`pages/SettingsPage.tsx`): edit profile
  (`ProfileForm`), change password (`PasswordForm`), 2FA setup/enable/disable
  (`TwoFactorCard`), active sessions list + revoke (`SessionsTable`).
- **RBAC-gated admin** (`pages/UsersPage.tsx`): user list/search, detail,
  toggle-active, role assign, delete, roles list — gated by the `usePermission`
  hook (admin role) and the `(protected)` guard.
- **Out of scope:** OAuth provider linking and address book (not in the template
  surface); bespoke settings redesigns.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
