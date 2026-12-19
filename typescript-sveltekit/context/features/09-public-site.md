# Feature 09 — Public Site (Frontend)

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-01
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-09"; `/review 09` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

The public marketing landing: SSR/prerendered, localized, SEO-ready, with calls to action into the auth flow.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `(public)` landing renders in the marketing shell (header + footer) without auth and is prerendered.
- [ ] CTAs link into sign-up / sign-in via `localizeHref`.
- [ ] All copy localized in `en`/`ru`/`uz`; `hreflang` alternates are emitted for every locale.
- [ ] SEO: per-page `<svelte:head>` title/description, Open Graph + Twitter cards, JSON-LD Organization on the landing; `sitemap.xml` and `robots.txt` served.
- [ ] Localized 404 via `+error.svelte`.
- [ ] Tokens-only styling, a11y (`svelte-check` clean), `pnpm lint`, `pnpm check`, `pnpm build`, and `pnpm test` pass; design lint has zero errors.

## Contract

### Consumed API

The backend endpoints named in the capabilities above; every one is added to the
consumed-endpoints registry in `context/api-context.md` when first called.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
