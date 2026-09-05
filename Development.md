# Development

## Requirements

- Node.js 20 or newer is recommended.
- npm.
- Java/JDK 21 for Android release/debug builds.
- Android SDK/NDK for local Android builds.

## Web app setup

```bash
npm ci
npm run dev
```

Useful commands:

```bash
npm run typecheck
npm test
npm run build
npm run verify:youtube
```

Cloudflare-related commands:

```bash
npm run cf:build
npm run cf:preview
npm run cf:deploy
```

## Android app setup

```bash
cd android-app
npm ci
npm run build
npm run sync
npm run apk:debug
```

The native Android project lives under:

```text
android-app/android
```

## Test commands used often

For focused provider tests:

```bash
npx vitest run src/lib/apify.test.ts src/lib/extract.test.ts
```

For Android release-note script tests, when present:

```bash
python3 -m unittest scripts/android-release-notes.test.py
```

## Environment files

Use `.env.local` for local secrets/settings. Do not commit tokens, cookies, keystores, passwords, or private API keys.

See `.env.example` for available settings.

## Contribution safety rules

- Keep media host allowlists narrow.
- Do not add wildcard proxying.
- Do not hardcode secrets.
- Do not add residential proxy defaults.
- Do not add retries/fan-out to paid providers unless explicitly reviewed.
- Keep unrelated changes in separate commits.