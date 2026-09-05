# Android App

The Android app is the phone-first version of YT Convert. It saves media directly to the device and performs conversions locally.

## Features

- Paste a public YouTube link.
- Download video as MP4.
- Save audio as M4A where available.
- Convert audio to MP3, WAV, FLAC, or Opus where supported.
- Run downloads/conversions in a background service.
- Show progress in a notification.
- Save finished files into Downloads / MediaStore.

## On-device conversion

The Android app is designed so media conversion happens on the phone. This avoids uploading the user's media to a conversion server.

MP3 output uses the bundled LAME encoder source, built by CMake. Other formats depend on Android/media codec support.

## Permissions and privacy

The Android app should not require an account, tracking, advertising IDs, cookies, PO tokens, BotGuard tokens, or private API keys.

The app talks to public media/player interfaces and validates stream hosts before fetching.

## Format notes

| Format | Notes |
|---|---|
| MP4 | Video output. For compatible streams, video/audio can be combined without re-encoding. |
| M4A | Original AAC audio where available. |
| MP3 | Transcoded locally with LAME. |
| WAV | Larger uncompressed output. |
| FLAC | Requires device/platform support. |
| Opus | Requires device/platform support. |

## Best use case

Use the Android app when the hosted web app is blocked by YouTube bot checks. A phone's residential/mobile/home network often succeeds where shared server IPs fail.