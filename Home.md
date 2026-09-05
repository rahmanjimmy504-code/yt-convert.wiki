# YT Convert Wiki

Welcome to the YT Convert project wiki.

YT Convert is a GPL-3.0-or-later web and Android app for saving public media links in practical formats. The web app streams files to the browser when it can, and the Android app converts media on the device so files are saved directly to the phone.

## Quick links

- [[Getting-Started]] — basic usage for web and Android.
- [[Supported-Platforms]] — what works, what is best-effort, and what is not supported.
- [[How-Downloads-Work]] — source order, streaming, allowlists, and fallback behavior.
- [[Android-App]] — Android features, formats, permissions, and privacy.
- [[Apify-Fallback]] — optional paid Apify fallback for bot-walled YouTube requests.
- [[F-Droid-Publishing]] — F-Droid/RFP/fdroiddata packaging notes.
- [[Release-Process]] — signed APK/AAB releases and release notes.
- [[Development]] — local setup, tests, and deployment commands.
- [[Troubleshooting]] — common problems and fixes.

## What YT Convert does

- Accepts public media links from supported platforms.
- Shows metadata and thumbnails where available.
- Streams downloadable files when a safe, allowlisted media URL is found.
- Offers fallback converter cards when first-party download is not available.
- On Android, saves media to the device and converts audio/video locally.

## What YT Convert does not do

YT Convert does not unlock private, deleted, DRM-protected, members-only, or region-blocked media. It also does not promise that every YouTube upload will work: YouTube frequently changes behavior and may block server egress IPs.

Use the app responsibly and respect copyright and platform terms.
