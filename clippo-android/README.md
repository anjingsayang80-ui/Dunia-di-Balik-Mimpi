# Clippo Android

A small Android WebView wrapper for the official Clippo campaign app.

- Opens the official campaign page: https://app.clippo.id/campaigns
- Keeps WebView cookies for login sessions.
- Supports JavaScript, local storage, file selection for uploads, downloads, and Android back navigation.
- Opens links outside the Clippo domains in the browser or matching installed app.

## Build APK with GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **Build Clippo Android APK**.
3. Tap **Run workflow** on the `main` branch.
4. When the run completes successfully, open it and download the `Clippo-Android-APK` artifact.
5. Extract the ZIP and install `app-debug.apk` on your Android phone.

This is a debug APK for personal testing, not a Play Store release. Clippo's account, campaign, reward, and payment systems remain operated by Clippo. Third-party sign-in and social-network linking may open in the browser depending on Clippo's authentication requirements.
