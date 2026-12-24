---
name: qalaa-web-app
description: Rules for Qalaa's website, dashboard and PWA (apps/web, Next.js) - routes, components, design tokens, English and Arabic strings, CSP and accessibility. Load when changing pages, components, styles or client code in apps/web. For metadata and discoverability also load qalaa-seo-geo.
---

# Qalaa web app

## Shape
- Next.js App Router. Read `node_modules/next/dist/docs` before using an API.
- `src/app/(site)` public pages, `(auth)` sign-in, `dashboard` signed-in area,
  `api/v1` proxy to the API.
- `src/components/`: `ui`, `site`, `scan`, `dashboard`, `admin`, `community`, `brand`, `seo`.
- `src/lib/`: logic with tests beside it (vault, TOTP, passkeys, risk, downloads, releases).
- `src/proxy.ts`: per-request Content Security Policy nonce and language override.
- `src/app/globals.css`: colour, type, radius and motion tokens for light and dark.

## Must
- Server-hosted only. No static export or GitHub Pages: the CSP nonce, language
  negotiation and API proxy need a server.
- Every string in `src/lib/i18n` in both English and Arabic; check RTL.
- Components use token roles (`surface`, `ink`, `accent`, `danger`), not raw colours.
- State is never shown by colour alone. Keep focus rings and reduced-motion handling.
- Do not add inline scripts or new `connect-src` origins without a reason in the code.
- Untrusted evidence is rendered as text.
- Release links come from `src/lib/releases.ts`, never a version-specific URL.

## Checks
```sh
cd apps/web
npm run lint && npm run typecheck && npm test && npm run build
npm run test:a11y   # accessibility, see test/a11y.mjs
```
