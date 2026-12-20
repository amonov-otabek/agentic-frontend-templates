# API Context — Backend Surface (consumed)

Machine-readable contract this client **depends on**. The backend monolith owns and
builds these endpoints; this file is the shape the client trusts and the living registry of
what we actually call. The typed client (`src/shared/api.rs`) encodes this contract — keep
them consistent with `context/architecture.md`.

## Base URL

- Configured via `API_URL` (public config read at build / start, default `http://localhost:3000`), trailing slash stripped.
- All endpoints live under `/api/v1` (e.g. `/api/v1/auth/sign-in`).

## Response envelope (every endpoint, no exceptions)

Encoded once in `src/shared/api.rs`; the client unwraps `data` for callers and returns `Err(ApiError)` on failure.

```rust
#[derive(Deserialize)]
struct ApiSuccess<T> { success: bool, data: T, meta: Option<ApiMeta> }

#[derive(Deserialize)]
struct ApiFailure { success: bool, error: ApiErrorBody }

#[derive(Deserialize)]
struct ApiErrorBody { code: String, message: String, fields: Option<HashMap<String, Vec<String>>> }

#[derive(Deserialize, Clone, PartialEq)]
#[serde(rename_all = "camelCase")]
pub struct ApiMeta { pub page: u32, pub limit: u32, pub total: u64, pub total_pages: u32 }
```

The error is an **object** (`{ code, message, fields? }`), not a bare string. On failure the
client returns `Err(ApiError { status, code, message, fields })` — branch on `error.code`, never on
message text (messages are i18n-localized server-side). `204 No Content` resolves to `()`.

## Auth model

- Mechanism: **JWT** — access token + refresh token pair returned on sign-in / sign-up.
  The client holds the access token in memory (the auth context) and persists both to
  `localStorage`; the refresh token is used to re-auth. `Authorization: Bearer <token>` is
  attached automatically to every request; browser requests are sent with credentials
  included.
- 2FA: when sign-in returns `requires_two_fa`, the `pending_token` is stashed in
  `sessionStorage` and exchanged at `/api/v1/2fa/verify` for the real token pair.
- Session status is `Restoring | Authenticated | Anonymous` (auth context). Route guarding
  is client-side: the protected layout in `src/routes.rs` renders the loading state while
  `Restoring` and redirects to sign-in only on a settled `Anonymous`.
- Public endpoints (no bearer required): sign-in/up, refresh, 2FA verify, forgot/reset
  password, verify-email links.
- `401` from a protected endpoint → the client refreshes once (single-flight: parallel `401`s
  share one `POST /auth/refresh`) and retries; a request that raced a finished refresh retries
  with the new token without refreshing again. `401` from a public endpoint → no refresh, an
  `ApiError` shown inline (wrong credentials / code). Only a failed refresh clears the session
  and routes to sign-in.
- `403` → forbidden `ApiError` shown in place; the session is kept.

## Pagination convention

- Request: `?page=1&limit=20`. `limit` is 1–100 (mirrors `src/shared/validators.rs`, default page 1 / limit 20).
- Response: `meta: { page, limit, total, totalPages }`. Use `api::get_paginated::<T>(path)` → `(Vec<T>, ApiMeta)`.

## Validation convention

- The backend returns field errors in `error.fields` (`Record<string, string[]>`) on `400`.
  The client maps `validator` errors into the same shape, so client- and server-side
  validation errors map onto form fields identically.

## Consumed endpoints (living registry)

Updated by the build with every backend endpoint the client calls (in a feature's `api.rs`); checked before adding a new call (reuse > duplicate); audited by `/review`.
One row per consumed `/api/v1` endpoint. Auth = whether a bearer token is required.

| Method | Path | Auth | Feature | Called from | Purpose |
| --- | --- | --- | --- | --- | --- |
| _(empty — first row added by the first feature that calls the API)_ |


## Invariants

1. No backend call outside a feature's `api.rs`, and every call goes through the typed
   client — no bare `reqwest` / `web_sys::fetch`.
2. No response shape trusted outside the envelope; always unwrap via the client.
3. DTOs/response types are defined once in the feature's `types.rs` and imported — never
   hand-duplicated across layers.
4. Every consumed endpoint appears in this registry.
