# Troubleshooting

## “Download here” is not available

This usually means no safe first-party media URL was found. Use a fallback converter card or try the Android app.

Common causes:

- the platform changed its public API/HTML,
- the media is private, deleted, DRM-protected, members-only, or region-blocked,
- YouTube bot-blocked the server/Worker IP,
- the returned media host was not allowlisted.

## YouTube says sign in / bot check

This is a YouTube egress/IP challenge. The server may be blocked even when the video is public.

Try:

- Android app on your own network,
- another network,
- later retry,
- optional Apify fallback if you operate the hosted app and accept paid usage.

## The media host refused the stream

The app found a URL but the host refused or changed behavior while streaming.

Try again first. If it repeats, inspect provider logs and check whether a new exact media host needs to be allowlisted.

## Apify is not running

Check:

- `APIFY_TOKEN` is set as a secret.
- `APIFY_MONTHLY_CAP_USD` is not `0`.
- Monthly usage is below the cap.
- The limits endpoint can be reached.
- The Actor ID is valid.

Every Apify skip/start/success/failure should log a line beginning with `[apify]`.

## Apify costs too much

Keep residential proxy off. Only exact `APIFY_RESIDENTIAL_PROXY_MODE=fallback` enables it.

Use:

- `APIFY_MONTHLY_CAP_USD` for a monthly soft stop,
- `APIFY_MAX_TOTAL_CHARGE_USD` for a per-run billing cap,
- a card-less/free Apify account where possible.

## F-Droid MR pipeline failed

Open the failed fdroiddata job and read the first real error. Common issues are YAML indentation, metadata field formatting, tag choice, or build dependency commands.

Do not open a second RFP. Keep fixing the existing fdroiddata MR.

## Android release signing failed

Check that all four signing secrets are present and match the same keystore:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

If a keystore was generated on the first workflow run, save those exact values and reuse them for future releases.