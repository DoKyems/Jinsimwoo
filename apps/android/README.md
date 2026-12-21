# Android staff app

The Android client runs the [staff app](../operations/) in a WebView. It connects the web interface to Android’s file picker and a contact picker that supports Korean names. [AppLinks.java](app/src/main/java/kr/jinsimwoo/crew/AppLinks.java) defines which hosts the app can open.

## Build

Install JDK 17 and Android SDK 36. From this directory, run the unit tests and build a debug APK.

```sh
sh ./gradlew testDebugUnitTest assembleDebug
```

On Windows, run `gradlew.bat testDebugUnitTest assembleDebug`. The APK appears in `app/build/outputs/apk/debug/`.

## Test on a device

The default host, `crew.example.invalid`, is a placeholder. To load the app on a device, point `ORIGIN` and `HOST` to an HTTPS demo site you control and update the host allowlist tests. The repository excludes private signing keys and the restaurant’s production APK.
