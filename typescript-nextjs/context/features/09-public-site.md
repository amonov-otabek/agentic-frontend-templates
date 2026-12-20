# Feature 09 — Public Marketing Site (Frontend)

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-01
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

A fast, SEO-friendly, localized public landing page (and any supporting marketing /
legal pages) on the `(public)` route group that introduces the product and converts
visitors into sign-ups — fully public, statically rendered where possible.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `(public)` landing renders in the marketing shell (header + footer), no auth
      required, responsive desktop → mobile.
- [ ] CTAs deep-link into `(auth)` sign-up / sign-in via locale-aware `Link`.
- [ ] All copy localized in `en`/`ru`/`uz` with `localePrefix: 'always'`; locale
      toggle + theme toggle work.
- [ ] SEO: per-page metadata, OG / Twitter cards, JSON-LD Organization on the
      landing, `sitemap.xml`, `robots.txt`, `hreflang`; pages statically generated.
- [ ] Localized 404 / not-found handled.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

- None required for the landing (public, static). If a contact form is added, it
  posts through the typed client (`shared/libs/api.ts`) to a backend
  notification/message endpoint under `${NEXT_PUBLIC_API_URL}/api/v1` — flag the
  chosen path; otherwise the page is API-free.

### UI / components used

- `src/app/[locale]/(public)/{layout,page}.tsx` (thin);
  `features/marketing/pages/LandingPage.tsx` + `features/marketing/components/*`;
  `src/layout/{PublicHeader,PublicFooter}.tsx`;
  shared widgets `LocaleSwitch`, `ThemeToggle`, `Icons`; `button`/`buttonVariants`,
  `card`, `accordion` (FAQ), `carousel` (hero) from `shared/components/ui/*`;
  `Link` from `shared/i18n/navigation`.

## Notes

### Scope

- **Route group:** `src/app/[locale]/(public)/` with its own `layout.tsx` wrapping
  pages in the marketing shell (header + footer), separate from the dashboard shell.
- **Landing** (`features/marketing/pages/LandingPage.tsx`, rendered by the thin
  `(public)/page.tsx` — route files hold no section markup, `context/architecture.md` →
  Boundary rules 1–2): hero (tagline / title / subtitle), primary CTAs (`get-started` →
  `(auth)` sign-up, `learn-more`), value-prop / how-it-works sections as
  `features/marketing/components/<Concern>.tsx`, footer. Create the landing and any
  supporting marketing page(s).
- **Marketing shell:** `src/layout/PublicHeader.tsx` (logo, locale switch, theme
  toggle, sign-in / sign-up CTAs) + `src/layout/PublicFooter.tsx` (links, socials).
- **i18n:** all copy through `next-intl` under the `marketing.*` / `common.*` keys in
  `messages/{en,ru,uz}.json`; locale-prefixed routes; instant locale toggle.
- **SEO / metadata:** per-page `<title>` / meta description / canonical via App
  Router `metadata`/`generateMetadata`, Open Graph + Twitter cards, JSON-LD
  (Organization) on the landing, `sitemap.ts`, `robots.ts`, per-locale `hreflang`;
  statically generated (SSG) where possible.
- **404 / not-found** localized handling.
- **Out of scope:** authenticated product screens (those are `(protected)`); auth
  forms (FEAT-02). No backend calls beyond an optional contact form (flag the target
  if added).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
