# Release Process

This page covers signed Android APK/AAB releases and release notes.

## Android release workflow

The intended workflow is **Android release APK/AAB**.

Because some automation integrations cannot write directly to `.github/workflows/`, the source copy may live at:

```text
github/workflows/android-release.yml
```

An operator with GitHub workflow permissions can paste that file into:

```text
.github/workflows/android-release.yml
```

## Running a release

1. Open the GitHub repo.
2. Go to **Actions**.
3. Select **Android release APK/AAB**.
4. Click **Run workflow**.
5. Enter the version, for example `1.1`.
6. Wait for the workflow to finish.
7. Download artifacts or use the created GitHub Release.

The release tag is created as `v<version>`, for example `v1.1`.

## Signing secrets

The first run can mint a throwaway signing keystore and print the values that must be saved as repository secrets:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Save them under **Settings → Secrets and variables → Actions**.

Do not commit keystores, passwords, or base64 keystore content.

## Release notes

The release workflow can generate `android-release-notes.md` from APK-related changes.

AI providers are used only when credentials are available. If no provider answers, the script falls back to git history.

Release notes should describe user-visible Android changes only and must not reveal signing secrets, tokens, passwords, or private implementation details.

## F-Droid tag reminder

For F-Droid, the `commit:` field in fdroiddata should point to a release tag whose source tree contains the Gradle wrapper checksum. Do not use a tag that predates the checksum fix.