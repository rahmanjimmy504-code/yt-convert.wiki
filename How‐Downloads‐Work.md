# How Downloads Work

YT Convert tries to stream directly only when it can find a safe media URL from an allowlisted host. If it cannot, it fails honestly and shows fallback options.

## YouTube / YouTube Music order

Normal web requests use this order:

1. Innertube clients.
2. Public mirror/embed paths such as Piped/Invidious/embed where available.
3. 9Convert/dlsrv public farm.
4. AllDL endpoint.
5. Cobalt instances.
6. Optional paid Apify fallback, only when configured.

## Bot-walled Worker fast path

When Innertube clearly reports a BotGuard/IP wall, the app skips mirror paths as before and tries Apify earlier, before the slower free farms. This gives the single Apify sync run a better chance to finish within Cloudflare Worker wall-clock limits.

If Apify fails, is not configured, or is capped off, the request falls through to the free farms as normal.

## Streaming behavior

- The app streams bytes to the browser.
- It does not intentionally store downloaded media files.
- `Range` requests and `206 Partial Content` are supported where possible.
- Browser-facing code should use the app's own API routes, not direct secret-bearing provider URLs.

## Host allowlists

Every media URL is checked before it is proxied. This prevents the server from becoming an open proxy or SSRF tool.

Provider-specific hosts are intentionally narrow. If a provider starts returning media from a new host, the correct fix is to inspect and explicitly allow that exact host, not to add wildcards.

## Honest failure

If no safe URL is found, the app returns a plain failure message and suggests third-party converters. This is intentional: guessing or widening host rules would be unsafe.