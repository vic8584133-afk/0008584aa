# R34 Downloader Android

Android rewrite based on the public MIT-licensed Rule34.xxx Downloader project.

## Build
Requires JDK 17, Android SDK platform 35, and Gradle 8.9.

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

A GitHub Actions workflow is included at `.github/workflows/build-apk.yml`; push this project to a GitHub repository and run **Actions → Build Android APK → Run workflow**. Download the APK from the completed workflow's Artifacts.

## Features in this initial port
- Rule34.xxx official XML API search using personal user_id and api_key.
- Tag search, media type filters, capped result list.
- Android DownloadManager downloads to `Downloads/R34Downloader/{Images,Gif,Video}`.
- Android Keystore AES-GCM encryption for stored credentials.
- Retry for temporary HTTP/network failures.

## Limitations
This is an initial Android port, not a verified release build. Search and download should be tested on a device with valid API credentials. Search results are shown as post IDs/types; thumbnails, background queue controls, duplicate-file cache, and richer per-file progress UI are not yet implemented. API behavior/rate limits are controlled by rule34.xxx.
