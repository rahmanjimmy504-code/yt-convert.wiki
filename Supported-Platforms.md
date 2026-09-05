# Supported Platforms

Support is best understood in two groups: first-party download support and fallback converter support.

## First-party download support

| Platform | Status | Notes |
|---|---|---|
| YouTube | Yes, best-effort | Uses a layered extraction chain. Server-side requests may be bot-blocked. |
| YouTube Music | Yes, best-effort | Same core pipeline as YouTube. |
| SoundCloud | Yes, for public progressive streams | Uses public progressive stream information when available. |
| X / Twitter | Attempt | Uses public syndication/embed paths where possible; otherwise fallback cards are shown. |
| TikTok | Attempt | Public URLs only; behavior can change. |
| Instagram | Attempt | Public URLs only; no private/login-only content. |
| Facebook | Attempt | Public URLs only; no private/login-only content. |

## Fallback converter cards

If YT Convert cannot safely stream the file itself, it can show fallback converter cards. Some cards can be auto-opened with the link filled in; others require manual copy/paste.

## Not supported

YT Convert does not support:

- private links,
- deleted media,
- DRM-protected media,
- paid/members-only content,
- region-blocked content,
- login-only media,
- content where the host refuses all public extraction paths.

## YouTube note

YouTube is the hardest platform because it changes often and may challenge datacenter IPs. The Android app can be more reliable than the web app because it runs on the user's device/network instead of a shared server or Worker egress IP.