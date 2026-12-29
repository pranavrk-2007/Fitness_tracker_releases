# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v3.2.3` (`versionCode 9`)

## What's New in v3.2.3

- **Easier progress photos:** 1-tap **Take photo** and **Gallery** buttons that remember your active angle tab instead of always defaulting to **Front**.
- **Re-tag any photo:** Tap any new or existing progress photo to switch between **Front**, **Side**, and **Back** in 1 tap.
- **Even card layouts:** Side-by-side stat and quick-action cards across **Today**, **Train**, **Metrics**, **Personal Records**, and **Workout Summary** now match heights cleanly.

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/orange download page hosted via GitHub Pages.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code and private analytics are maintained in a separate private repository. This repository contains only the public download website, `version.json`, and release APK binaries.
