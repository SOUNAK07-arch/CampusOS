STUDION ANDROID PROJECT
=======================

This is an Android Studio project wrapping the current offline STUDION build in a native Android WebView shell.
It is designed to run without internet. The HTML app is bundled inside app/src/main/assets/index.html.
Browser DOM storage is enabled so the app can store its local data on the device.

BUILD AN APK (requires a computer):
1. Install Android Studio on Windows, macOS, or Linux.
2. Open Android Studio -> Open -> select this extracted STUDION_Android_Project folder.
3. Allow Gradle sync and install the Android SDK components requested by Android Studio.
4. Select Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. Android Studio will show the APK location (normally app/build/outputs/apk/debug/app-debug.apk).
6. Transfer app-debug.apk to your Android phone, open it, and allow installation from that source if Android asks.

IMPORTANT:
- This ZIP is Android source code, not an already compiled APK.
- A local Android SDK/Gradle build environment was not available here, so no APK binary has been compiled or tested.
- Package ID: com.studion.student
- App label: STUDION
- The app has no network permission and its HTML interface is bundled locally.
- Keep a backup of important records. Clearing app storage or uninstalling the app can erase local data.
