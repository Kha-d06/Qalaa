---
name: qalaa-browser-mail-extensions
description: Rules for Qalaa Protect (apps/extension, Chrome/Edge/Firefox MV3) and the Thunderbird add-on (apps/thunderbird) - permissions, local checks, privacy of what is sent, warning pages and tests. Load when changing either add-on or the endpoints they call.
---

# Qalaa browser and mail extensions

## Browser extension (`apps/extension`)
- TypeScript, bundled by `scripts/build.mjs`. Entry points `src/background.ts`,
  `assistant.ts`, `hover.ts`, `search.ts`, `src/pages`, logic in `src/lib`.
- Checks run in the browser first (`lib/local-check.ts`) with the server's rules
  file; known threats use 4-byte hash prefixes plus random decoys.
- Timeout, offline or server error means "Check unavailable", never clean.
- Optional features (assistant, hover, search labels) stay off by default and
  request their permissions only when turned on.
- The test build (`SENTINEL_TEST_BUILD=1`) grants permissions up front. Never publish it.
- Firefox is experimental and has not been tested.

## Thunderbird (`apps/thunderbird`)
- Plain JavaScript, no build and no dependencies (no lockfile, so no `npm ci`).
- Analysis runs on the device (`src/lib/analysis.js`). Only links, without query,
  fragment or user name, go to `POST /api/v1/email/links`.
- Bodies, headers, subjects, addresses and attachments never leave the computer.

## Must
- Ask for the narrowest permissions; explain any new one in the README.
- Strings in English and Arabic.
- Keep the URL rule vectors passing on both sides
  (`services/api/tests/fixtures/url-vectors.json`).

## Checks
```sh
cd apps/extension && npm run typecheck && npm test && npm run build && npm run test:e2e
cd apps/thunderbird && npm test && npm run pack
```
