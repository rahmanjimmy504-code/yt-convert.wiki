# Apify Fallback

Apify is the optional paid fallback for YouTube requests that the free extraction chain cannot satisfy.

It is disabled unless `APIFY_TOKEN` is configured.

## Why it exists

When YouTube bot-blocks the app server or Cloudflare Worker IP, direct server-side extraction can fail even for public videos. An Apify Actor runs yt-dlp from Apify infrastructure instead, so it uses a different egress path.

## Normal order

For normal requests, Apify is last, after all free sources:

1. Innertube.
2. Mirrors/embed paths.
3. 9Convert/dlsrv.
4. AllDL.
5. Cobalt.
6. Apify.

For confirmed BotGuard/IP-wall responses, Apify may be tried earlier before slower free fallbacks.

## Required configuration

| Variable | Default | Meaning |
|---|---|---|
| `APIFY_TOKEN` | empty | Enables the fallback. Store as a secret. |
| `APIFY_ACTOR_ID` | `marielise.dev~youtube-video-downloader` | Actor to run. |
| `APIFY_MONTHLY_CAP_USD` | `8` | Soft monthly spend stop. Checked before every run. `0` disables Apify. |
| `APIFY_RUN_TIMEOUT_S` | `90` | Sync run timeout, clamped to 30–300 seconds. |
| `APIFY_MAX_TOTAL_CHARGE_USD` | `0.50` | Per-run billing cap sent as `maxTotalChargeUsd` in the sync endpoint query string. `0` omits it. |
| `APIFY_ACTOR_BUILD` | empty | Optional build pin. Leave empty by default. If pinning build 64 later, use `0.0.64`, not `0.064`. |
| `APIFY_PROXY_HOSTS` | empty | Extra exact media hosts if the Actor returns files outside `api.apify.com`. |
| `APIFY_YOUTUBE_COOKIES` | empty | Optional Netscape cookies.txt for a throwaway YouTube account. Never log this. |
| `APIFY_RESIDENTIAL_PROXY_MODE` | empty | Only exact `fallback` is accepted. Residential proxy traffic costs extra and is off by default. |

## Correct sync endpoint shape

`maxTotalChargeUsd` belongs in the URL query string, not the Actor JSON input.

Preferred app-side request shape:

```text
POST https://api.apify.com/v2/acts/<actor>/run-sync-get-dataset-items?timeout=90&maxTotalChargeUsd=0.50
Authorization: Bearer <APIFY_TOKEN>
Content-Type: application/json
```

Example JSON body:

```json
{
  "urls": [{ "url": "https://www.youtube.com/watch?v=..." }],
  "format": "default",
  "quality": "720"
}
```

Do not put `maxTotalChargeUsd` in that JSON body.

## Build pinning

There is no default build pin. The old `0.064` value should not be used as the default; build 64 would be `0.0.64`. Leaving `build` unset lets the Actor receive upstream reliability fixes.

## Cost safety rules

- One request starts at most one Actor run.
- No retries.
- No fan-out to multiple Actors.
- Monthly usage is checked before each run.
- Usage-check failure means no run starts.
- Residential proxy is off unless explicitly set to `fallback`.