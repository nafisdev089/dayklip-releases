# DayKlip

An offline-first personal productivity app combining **Tasks**, **Spends**, and **Notes** in one minimalist interface — built as a PWA and signed Android APK.

[https://img.shields.io/github/v/release/nafisdev089/dayklip-releases?label=release&style=flat-square]
[https://img.shields.io/badge/platform-Web%20PWA%20%7C%20Android-111827?style=flat-square]
[https://img.shields.io/badge/distribution-Signed%20APK-2563eb?style=flat-square]

## Live Links & Download

- **Web App (PWA):** [dayklip.pages.dev](https://dayklip.pages.dev)
- **Latest Release & Changelog:** [Releases Page](https://github.com/nafisdev089/dayklip-releases/releases/latest)
- **Direct APK:** [DayKlip-signed.apk](https://github.com/nafisdev089/dayklip-releases/releases/latest/download/DayKlip-signed.apk)
- **Privacy Policy:** [nafisdev089.github.io/dayklip-privacy](https://nafisdev089.github.io/dayklip-privacy/)

> Source code is kept in a private repository. This public repo distributes signed Android releases, changelogs, and issue tracking.

## Core Features

- **Tasks & Reminders:** Checklists, pins, To Buy filter, and 15-min advance + due-time Android exact alarms that fire reliably even after swiping the app from Recents.
- **Spends Tracker:** Quick ₹ entry with per-field validation, custom categories, date-range search, and an auto-collapsing monthly overview with a tap-to-filter donut chart.
- **Notes & Privacy:** Rich-text formatting, inline checklists, image layouts, 30-day Trash recovery, and **Locked Notes** (double pull-down reveal, Fingerprint unlock, AES-256-GCM encryption).
- **Sync & Experience:** Offline-first local storage, optional Google Sign-In & silent Cloud Firestore sync (isolated account switching + account deletion), Light/Dark/System themes, app shortcuts, and in-app APK updates.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | Vanilla HTML, CSS, JavaScript |
| Hosting & Edge | Cloudflare Pages, Workers + D1 (FCM cron) |
| Auth & Sync | Firebase Auth & Cloud Firestore |
| Android & CI | Capacitor, GitHub Actions & Releases |

## Android Installation

1. Download **`DayKlip-signed.apk`** from the [latest release page](https://github.com/nafisdev089/dayklip-releases/releases/latest).
2. *(Optional)* Verify SHA-256 checksum from the release notes:
   ```bash
   sha256sum DayKlip-signed.apk
