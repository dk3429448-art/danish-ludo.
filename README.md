# Danish Ludo Android project

This project wraps the updated standalone Danish Ludo HTML game in an Android WebView.

## Build an APK using only your Android phone (GitHub Actions)

1. Sign in to GitHub in your phone browser and create a **new repository**.
2. Upload the contents of this `DanishLudoAndroid` folder to the repository (make sure `.github/workflows/android.yml` is included). A public repository can use GitHub Actions without paid build services.
3. Open the repository's **Actions** tab. Select **Build Danish Ludo APK**, then tap **Run workflow** if it has not started automatically.
4. Wait for the workflow to finish successfully.
5. Open the completed workflow run, scroll to **Artifacts**, and download `Danish-Ludo-debug-APK`.
6. Extract the ZIP on your phone, tap `app-debug.apk`, and allow installation from your browser or file manager if Android asks.

If GitHub asks you to enable Actions, enable them for this repository. Do not upload passwords, API keys, or other secrets.

## Build with Android Studio
Open this folder in Android Studio, allow Gradle sync, then build the debug APK.

Package: `com.danishludo.app`  
Version: `1.0`  
Minimum Android: 6.0 (API 23)

The app uses internet access for the HTML's Tailwind CDN and Google Fonts. Core game code is bundled locally. Wallet/team persistence uses WebView local storage.

The online club room in the game remains simulated; this wrapper does not add real multiplayer networking.
