# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v3.2.5` (`versionCode 11`)

## What's New in v3.2.5

- **New Plate Calculator:** Full symmetric Olympic barbell with metallic vector plates mirrored on both sides, locking collars, and a fixed zero-shift card (no more jumping when switching bars or weights).
- **Better Cardio Pace & Speed:** Pace is now shown in **`min'sec"/km`** (`min'sec"/mi` imperial), plus live **Speed (`km/hr`)** during runs and **Avg speed (`km/hr`)** on run details.
- **Swipe Between Tabs:** Swipe left/right smoothly across **Today**, **Train**, **Cardio**, **Body**, and **Metrics**.
- **Cleaner Navigation:** Tapping **Start Workout** on **Today** now takes you straight to the **Train** tab (matching **Track Run → Cardio**).

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/orange download page hosted via GitHub Pages.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code and private analytics are maintained in a separate private repository. This repository contains only the public download website, `version.json`, and release APK binaries.
