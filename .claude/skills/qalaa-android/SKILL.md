---
name: qalaa-android
description: Rules for Qalaa for Android (apps/android, Kotlin) - the on-device scanner, call screening, link warnings, account link and the Trusted Web Activity. Load when changing the Android app or the device endpoints it uses.
---

# Qalaa for Android

## Shape
- `scanner-core/`: every decision (app risk rules, device and file checks, account
  protocol, English and Arabic text). Plain Kotlin, unit-tested on the JVM.
- `app/`: the Android side only. Platform APIs, no AndroidX in the scanner.
- `MainActivity` is the scanner; `LauncherActivity` opens the web app as a TWA.

## Must
- New rules go in `scanner-core` with a test.
- Only names, verdicts, fingerprints and a settings summary are sent; never file
  contents or paths. Call and link matching happen on the phone.
- Remote scans are opt-in and off by default.
- No SMS permissions. Justify any new permission for Play Console.
- Say what Android does not allow (no access to other apps' data, cannot remove
  apps without the person confirming).
- The app has not been run on a physical phone; do not claim otherwise.

## Checks
```sh
cd apps/android
gradle :scanner-core:test
gradle assembleDebug
```
