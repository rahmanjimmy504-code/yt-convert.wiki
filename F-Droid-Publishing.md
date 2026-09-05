# F-Droid Publishing

YT Convert is being submitted to F-Droid through the standard fdroiddata merge request path.

## Current packaging path

- RFP: `fdroid/rfp#4347`
- fdroiddata merge request: `fdroiddata!47815`
- Do not open a second RFP.
- Keep the MR linked to the RFP with `Closes rfp#4347`.

## Maintainer feedback to address

If a maintainer asks to “check boxes in OP”, edit the opening merge request description and tick the checklist items that are true.

If a maintainer asks to “fix the formatting of the .yml”, replace the metadata file with correctly indented YAML.

## Correct fdroiddata metadata

File path in fdroiddata:

```text
metadata/io.github.rahmanjimmy504.ytconvert.yml
```

Correctly formatted content:

```yaml
AntiFeatures:
  NonFreeNet:
    en-US: Uses YouTube, a proprietary service, for media metadata and streams.
Categories:
  - Internet
  - Multimedia
License: GPL-3.0-or-later
AuthorName: rahmanjimmy504
AuthorWebSite: https://github.com/rahmanjimmy504-code
SourceCode: https://github.com/rahmanjimmy504-code/yt-convert
IssueTracker: https://github.com/rahmanjimmy504-code/yt-convert/issues

AutoName: YT Convert

RepoType: git
Repo: https://github.com/rahmanjimmy504-code/yt-convert

Builds:
  - versionName: '1.0'
    versionCode: 1
    commit: v1.1
    subdir: android-app/android
    sudo:
      - apt-get update
      - apt-get install -y openjdk-21-jdk-headless nodejs npm
    prebuild:
      - cd .. && npm ci && npm run build && npx cap sync android
    scanignore:
      - android-app/android/app/src/main/cpp/lame
    ndk: 27.3.13750724
    gradle:
      - yes

AutoUpdateMode: None
UpdateCheckMode: None
CurrentVersion: '1.0'
CurrentVersionCode: 1
```

## Important tag rule

Do not use `commit: v1.0` for fdroiddata if that tag predates the Gradle wrapper checksum. Use `v1.1` or a newer release tag whose source tree contains:

```properties
distributionSha256Sum=89d4e70e4e84e2d2dfbb63e4daa53e21b25017cc70c37e4eea31ee51fb15098a
```

## Checklist guidance

Usually safe to check:

```markdown
- [x] The app complies with the inclusion criteria
- [x] The original app author has been notified (and does not oppose the inclusion)
- [x] All related fdroiddata and RFP issues have been referenced in this merge request
- [x] There is an issue tracker and contact info of the author so that we can report bugs and contact the author.
- [x] The upstream app source code repo contains the app metadata in a Fastlane or Triple-T folder structure
```

Leave unchecked until true:

```markdown
- [ ] Builds with `fdroid build` and all pipelines pass
- [ ] Releases are tagged and auto update is enabled
- [ ] Enable Reproducible Builds
- [ ] Multiple apks for native code
```

## After fixing the MR

1. Push the corrected YAML to the MR source branch.
2. Rerun or wait for the pipeline.
3. If CI fails, inspect the failed job log and fix only the reported issue.
4. Wait for maintainer review.