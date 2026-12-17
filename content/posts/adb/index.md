---
title: Extracting Android APKs as a Preparation for reverse Engineering
date: 2026-12-17
draft: true
---
# 3rd-party (user-installed)
```bash
adb shell pm list packages -3
```

## System apps only:bash
```bash
adb shell pm list packages -s
```

## Filter by keyword (e.g., searching for a specific app):bash
```bash
adb shell pm list packages | grep -i keyword
```
## Include the APK file path alongside each package name:bash
```bash
adb shell pm list packages -f
```

# Dump The App's Files
If you already have the app installed on a phone, tablet, or emulator (via Play Store):

1. Connect the device with USB debugging enabled (or point adb at your emulator).
2. Find the package path:

  ```bash
  adb shell pm path com.example.app
  ```

3. Pull the file(s) to your desktop

```bash
adb pull /data/app/~~.../base.apk ~/Desktop/
```
