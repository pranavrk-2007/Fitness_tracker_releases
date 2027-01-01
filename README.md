# Fitness Tracker — Releases & Download Page

Public download website and release feed for **Fitness Tracker** (Android 8.0+, 100% offline-first, no account required).

- **Download Page:** https://pranavrk-2007.github.io/Fitness_tracker_releases/
- **Latest APK:** https://github.com/pranavrk-2007/Fitness_tracker_releases/releases/latest
- **Current Release:** `v3.2.7` (`versionCode 13`)

## What's New in v3.2.7

- **Redesigned Onboarding:** New welcome screen and highlights overview, plus a **Skip** button on every step.
- **Weekly Cardio Goal Setup:** Onboarding now asks for your weekly **Distance** or **Avg pace** goal (replacing the unused training level step).
- **Tactile Oval Toggles:** Smooth recessed sliding pill toggles for **Measurement units** (`Metric` / `Imperial`) and **Appearance** (**Sun / Moon / System** icons) in both Onboarding and Settings, plus matching recessed workout-goal circles.
- **Full Release Notes Card:** Tap the update banner text or hit **Changes** in **Settings → Updates** to read the full changelog and update right from the card.
- **Theme Consistency:** Fixed the accent color checkmark tint in Settings to use the active theme token.

## How This Repo Works

- **`index.html` & `assets/`** — Responsive dark-charcoal/orange download page hosted via GitHub Pages.
- **`version.json`** — Machine-readable manifest (`versionCode`, `versionName`, `apkUrl`, `pageUrl`, `changelog`, `publishedAt`) read by both the download page and the Android app's in-app update banner.
- **GitHub Releases** — Hosts signed direct `.apk` binaries (`Fitness_Tracker_v<version>.apk`) published automatically by the private source repo's GitHub Actions workflow.

> Source code and private analytics are maintained in a separate private repository. This repository contains only the public download website, `version.json`, and release APK binaries.
