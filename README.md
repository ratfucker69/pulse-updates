# pulse-updates

Release assets for the **Pulse** Android app. This repository holds built APKs and
the update manifest only — the app's source is not published here.

## What the app reads

Every release carries two assets:

| Asset | Purpose |
| --- | --- |
| `pulse-update.json` | Manifest: `versionCode`, `versionName`, `sha256`, `apk`, `sizeBytes`, `notes` |
| `Pulse-<version>-stable.apk` | The signed build |

On launch the app fetches `releases/latest`, reads the manifest, and compares
`versionCode` against its own. If the published code is higher it downloads the
APK, verifies the SHA-256, and hands it to the Android installer.

## Publishing

From the build machine (auth token is not in this repo):

```powershell
.\tools\publish-release.ps1 -Version 1.41 -Notes "what changed"
```

The script builds the manifest, creates or reuses the `v<version>` release,
replaces its assets, and prints the release URL.

## Notes

- Version codes only ever increase; Android refuses downgrades, so a bad build is
  fixed by publishing a higher version rather than by rolling back.
- The app is signed with a fixed key, so updates install over the existing app and
  keep library, downloads, settings and separated stems.