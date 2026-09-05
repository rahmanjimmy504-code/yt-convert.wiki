# Getting Started

## Web app

1. Open YT Convert in your browser.
2. Paste a supported media link.
3. Wait for the preview/metadata to load.
4. Choose **Download here** if it is available, or use one of the fallback converter cards.

When **Download here** works, the server streams the media to your browser. Files are not stored permanently by the app.

## Android app

1. Install the APK from GitHub Releases, or from F-Droid once the fdroiddata merge request is accepted and indexed.
2. Paste a public YouTube link.
3. Pick the output format and quality.
4. Start the download/conversion.
5. The finished file is saved to Downloads / MediaStore so other apps can see it.

## Common output choices

- **MP4** — video file.
- **M4A** — original AAC audio where available, without transcoding.
- **MP3** — audio transcoded on-device using LAME.
- **WAV / FLAC / Opus** — available depending on Android version/device support.

## Honest limitations

YT Convert works only where public media can be fetched legally and technically. It does not bypass DRM, private media restrictions, deleted media, members-only access, or region locks.

For YouTube, availability can change because YouTube may bot-block datacenter or Worker IPs. When this happens, Android often works better because it uses the phone's own network connection.