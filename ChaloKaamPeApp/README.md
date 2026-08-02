# ChaloKaamPe Android App

WebView wrapper around https://chalokaampe.com/app.

## What's included
- Full Android Studio project (Java, no Node/Composer deps — Gradle only, as Android requires)
- WebView with: pull-to-refresh, back-button navigation, offline/retry screen, file upload + camera support (for any upload forms on the site), external links open in browser, in-app SSL pinning to system trust store only, cleartext traffic blocked
- Adaptive launcher icon using navy/gold/obsidian palette
- GitHub Actions workflow (`.github/workflows/build-apk.yml`) that builds a debug APK on every push

## Fastest path to an actual .apk (no local setup)
1. Push this folder to a new GitHub repo.
2. GitHub Actions runs automatically → check the "Actions" tab → download `ChaloKaamPe-debug-apk` artifact once the run finishes (~3–5 min).
3. That zip contains `app-debug.apk` — install directly on any Android device (enable "install unknown apps" for your file manager/browser).

## Local build (Android Studio)
1. Open this folder in Android Studio (Koala+ recommended).
2. Let Gradle sync.
3. Build > Build Bundle(s)/APK(s) > Build APK(s).
4. APK lands in `app/build/outputs/apk/debug/`.

## Before Play Store submission
- Debug APK is unsigned for release. Generate a release keystore and configure `signingConfigs` in `app/build.gradle`, then `assembleRelease` / `bundleRelease`.
- Update `applicationId` in `app/build.gradle` if `com.chalokaampe.app` isn't the final package name.
- Replace the placeholder launcher icon (`res/mipmap-*/ic_launcher.png`, `res/drawable/ic_launcher_foreground.xml`) with your real logo.
- If chalokaampe.com/app requires camera/file uploads (job applications, ID proof etc.), the CAMERA permission and file-chooser handling are already wired in `MainActivity.java`.
