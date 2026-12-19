# Feature 09 — Public Site (Frontend)

- Feature ID: FEAT-09
- Status: todo
- Depends on: FEAT-01
- App: `rust-dioxus`
- Prototype: pending

> Build it with "build FEAT-09"; `/review 09` records what works.

## Goal

The public marketing landing: server-rendered, localized, SEO-ready, with calls to action into the auth flow.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] The landing renders in the marketing shell (header + footer) without auth and is server-rendered.
- [ ] CTAs link into sign-up / sign-in with the locale prefix kept.
- [ ] All copy localized in `en`/`ru`/`uz`; `hreflang` alternates are emitted for every locale.
- [ ] SEO: per-page title and description, Open Graph + Twitter cards, JSON-LD Organization on the landing; `sitemap.xml` and `robots.txt` served.
- [ ] A localized not-found page.
- [ ] Tokens-only styling, a11y, `cargo fmt` + `dx fmt`, clippy (`-D warnings`, both targets), `dx build --release`, and `cargo test --test spec` pass; design lint has zero errors.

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
