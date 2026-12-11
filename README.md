# Udipop Smart Mangkal

Android WebView wrapper for the hosted Udipop Smart Mangkal app.

- App URL: https://dainty-deeppink-dugong-78.hostingersite.com/
- Android GPS permission is requested when the website asks for geolocation.
- Website updates are served directly by the server and do not require reinstalling this wrapper.
- Native Android changes require a new APK build.

## Build

GitHub Actions builds a debug APK on every push to `main` and on manual workflow dispatch. Download the `Udipop-Smart-Mangkal-APK` artifact from the Actions run.

The debug APK is suitable for direct testing/installing. A signed release APK requires a private signing keystore and credentials supplied securely by the owner.
