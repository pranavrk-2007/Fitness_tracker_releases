# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v3.2.4` (`versionCode 10`)

## What's New in v3.2.4

- **Cleaner progress photos:** Grouped by day (`Today`, `Yesterday`, or date) with a compact **All / Front / Side / Back** dropdown, a single **+** menu (**Take photo** / **Choose from gallery**), and an inverted detail view (**Delete** moved to a top-right icon, modest **Done** button at the bottom).
- **Smoother streak calendar:** Fixed 6-row height so month arrows never jump, swipe left/right to change months, and tap the month/year label to jump straight to any month and year.
- **No-shift UI polish:** Fixed plate calculator sleeve preview height, reserved onboarding caption and loading-bar heights, and locked font weights on active tabs/chips to eliminate jitter.

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/orange download page hosted via GitHub Pages.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code and private analytics are maintained in a separate private repository. This repository contains only the public download website, `version.json`, and release APK binaries.
