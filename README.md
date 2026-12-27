# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Download Stats:** https://pranavrk-2007.github.io/Fitness_tracker_releases/stats.html
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v2.1.0` (`versionCode 3`)

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/copper download page hosted via GitHub Pages (shows a live total download count).
- **`stats.html`** — Live download tracking dashboard showing total downloads, latest version count, and per-release breakdown bars.
- **`downloads.json`** — Snapshot fallback updated automatically every 6 hours and on new releases via `.github/workflows/update-stats.yml`.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code is maintained in a separate private repository. This repository contains only the public download website, `version.json`, `downloads.json`, and release APK binaries.
