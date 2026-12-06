# Project Standards

Implementation rules for all code in `svelte-js` (SvelteKit 2 + Svelte 5). Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — if it can't be tested or observed, it isn't done.
4. **Clean over clever** — boring, readable code wins.
5. **One thing at a time** — never mix refactoring with feature work.
6. **Failures are expected** — handle errors as first-class flow.
7. **Fix root causes** — never patch symptoms or wrap broken code.

## TypeScript

- **File names (HARD):** PascalCase for components, pages and layouts (`SignInForm.svelte`,
  `DashboardPage.svelte`); camelCase for every other module (`authApi.ts`, `signIn.ts`,
  `authStore.svelte.ts`); lowercase/kebab-case folders; SvelteKit route files and generated
  files keep their names — full table in `context/ui-rules.md` → File naming.
- Strict mode; no `any` — precise types or `unknown` + narrowing. `<script lang="ts">` in every
  component.
- Use `$lib/...` imports — no deep `../../..` chains across features.
- Explicit return types on exported functions. DTOs live in the feature's `types/` and mirror
  backend shapes.

## Svelte 5 idioms

- **Runes only.** Props via `let { a, b = 1 }: Props = $props()`; derived values via
  `$derived` / `$derived.by`; side effects via `$effect` (never to compute state); events via
  `onclick={…}` and callback props — no `createEventDispatcher`, no `on:`, no `export let`,
  no `$:`, no `writable()` in new code.
- Shared state lives in rune stores: a class with `$state` fields in a `*.svelte.ts` module,
  exported as a singleton or created via context (`setContext` / `getContext`) when it must be
  per-request.
- Snippets (`{#snippet}` + `{@render}`) replace slots for composition.
- Keep components under ~400 lines; extract sub-components instead of growing one file.
- Static lists (nav, footer) live inside the component as explicit markup — pages pass only
  dynamic data.

## Data fetching

- All HTTP goes through `$lib/shared/libs/api.ts` from a feature's `api/` folder.
- Server state is TanStack Query only (`createQuery(() => options)`); each feature defines a
  **query-key factory**; mutations invalidate by key.
- Paginated lists use `api.getPaginated` and the `meta` it returns.
- SvelteKit `load` functions are used only for public SSR pages (no auth); never call the
  authenticated API from `+page.server.ts`.

## Forms, responses & errors

- Validate input with Zod at the form boundary; map `error.fields` from the server onto the
  same fields (`formatZodErrors`).
- The client unwraps the envelope and throws `ApiError(status, code, message, fields)`;
  branch on `error.code`, never on message text.
- Every async surface renders all states: loading, empty, error, success. Surface failures via
  `svelte-sonner` toasts or inline field errors.

## Styling

- Tokens only: every color/size/radius/spacing comes from a token in `context/ui-context.md`
  (CSS vars in `src/app.css`, exposed through Tailwind `@theme`).
- Compose classes with `cn`; variants with `tailwind-variants`; reuse
  `$lib/shared/components/ui` primitives (add new ones with the shadcn-svelte CLI).

## Accessibility

- Semantic HTML first; labels on inputs; visible focus styles; full keyboard reachability;
  `svelte-check` a11y warnings are errors.

## i18n

- All user-facing strings come from Paraglide messages (`import { m } from '$lib/paraglide/messages'`).
  New keys go into all three `messages/*.json` files in the same change.

## Security

- Browser code reads only `PUBLIC_*` env via `$env/static/public`; private env only in
  `*.server.ts`. Never hardcode URLs or secrets.
- Never render untrusted HTML with `{@html}`; never log tokens, passwords or PII.

## Testing

- **Where tests live (HARD):** every test file goes in `test/` (`main`, `app`, `setup`,
  `helpers`, `e2e/`), at the path that mirrors its source file — see
  `context/architecture.md` → **Test structure**. Never beside a source file.
- New behaviour ships with a happy-path test plus one edge/error case. Components are tested
  with `@testing-library/svelte` (`render(Component, { props })`), assertions on roles and
  text, not markup.
- Pre-existing tests stay green; a change that breaks them is not done.

## Comments, TODOs, dependencies

- Comments explain *why*. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing dependencies; a new one requires developer approval (note it in the build report).
- Before using a library, verify against the installed version's docs — Svelte 5 and SvelteKit
  APIs differ from Svelte 4 examples found online.
- pnpm is the package manager; do not introduce a second lockfile.
