# khepri-studio-releases

Release feed for **Khepri Studio** (the per-studio admin/manager Electron app).

This repository is the publish target for the
[`pipehub-core` → `release-studio.yml`](https://github.com/WallanMBlab/pipehub-core/blob/main/.github/workflows/release-studio.yml)
workflow. Each push to `pipehub-core/main` that touches `electron/**`,
`ui/**` or `studios/**` runs `electron-builder --publish always` and
uploads the installer (`.exe`) + `latest.yml` (electron-updater feed)
to a new release here.

Installed Studios poll this repo's `/releases/latest` every 15 minutes
via electron-updater. When a newer version shows up, the in-app
"Restart & install" prompt fires.

| Asset | What it is |
|---|---|
| `Khepri Studio - Sunny Animation Setup.exe` | NSIS installer |
| `latest.yml` | electron-updater feed (version + checksum + URL) |

macOS Studio builds are **not** published here — Squirrel.Mac
requires Developer ID-signed binaries to verify update signatures.
That path turns on once an Apple cert is acquired.
