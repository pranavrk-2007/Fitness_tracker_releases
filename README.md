# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v3.2.6` (`versionCode 12`)

## What's New in v3.2.6

- **True Time-Scaled Charts:** Weight, Est. 1RM, and exercise volume graphs now scale the horizontal axis by actual elapsed time so slopes reflect your real pace of progress.
- **Zero-Filled Missed Weeks:** Weekly strength volume and cardio distance bar charts now show empty weeks accurately so training gaps are clear.
- **Accurate Partial Splits:** Run pace trend scales by cumulative distance, so a shorter final split isn't stretched.
- **New Year 2027 Card:** A special one-time greeting card on **January 1, 2027** that shrinks to a colorful **27** corner box (tap to reopen anytime that day) and disappears automatically on **January 2, 2027**.

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/orange download page hosted via GitHub Pages.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code and private analytics are maintained in a separate private repository. This repository contains only the public download website, `version.json`, and release APK binaries.
