# Safayet Finance Android wrapper

This Android WebView app packages the all-in-one HTML file as an installed app. Android app-private WebView DOM storage is enabled so localStorage data is retained between launches, unlike opening a downloaded HTML file in a browser. Seed initialization was changed to run only when the key is absent so demo values do not overwrite saved entries on launch.

## Build APK with GitHub Actions
1. Create a GitHub repository and upload the contents of this folder to its `main` branch.
2. Open Actions tab and run `Build Safayet Finance APK` (or push to main).
3. Download the workflow artifact `Safayet-Finance-debug-apk`, extract `app-debug.apk`, and install it on Android.

Note: no Android SDK/Gradle build environment was available in this workspace, so the APK itself has not been compiled here.
