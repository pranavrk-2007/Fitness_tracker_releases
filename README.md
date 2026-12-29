# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v3.2.2` (`versionCode 8`)

## What's New in v3.2.2

- Redesigned **Train**, **Cardio**, and **Body** screens with cleaner rounded cards and oval pill buttons.
- **Personal Records Trophy Screen** (best estimated 1RM lifts, longest run, fastest pace).
- **Weekly / Monthly Recap Card** with one-tap share.
- **CSV Export** in Settings for spreadsheets.
- Optional **PIN / biometric lock** for progress photos.
- **Custom barbell weight & plate inventory** in the plate calculator.
- **Live auto-pause indicator pill** on active runs and oval **Rest Timer** quick controls (`-15s` / `+15s` / `Skip`).

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/orange download page hosted via GitHub Pages.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code and private analytics are maintained in a separate private repository. This repository contains only the public download website, `version.json`, and release APK binaries.
