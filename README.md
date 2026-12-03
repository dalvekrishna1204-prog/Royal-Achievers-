# ROYAL ACHIEVERS

Offline-first personal customer follow-up and sales CRM built with Kotlin, Jetpack Compose, Material 3, Room SQLite, WorkManager, AlarmManager, and DataStore.

## Build & Release Signing
- Push to GitHub to run `.github/workflows/android-build.yml` and download `app-debug.apk` from the **Actions** artifact tab.
- **Release Signing:** Do not commit `.jks`/`.keystore` files or passwords to Git. Generate a local release keystore via `keytool -genkeypair -v -keystore release.keystore -alias royal_achievers -keyalg RSA -keysize 2048 -validity 10000` and configure `signingConfigs` locally or via GitHub Secrets when building release builds.

## Redmi (Android 16 / HyperOS) Installation & Reliability
1. Download `app-debug.apk` on your Redmi phone and allow **Install unknown apps** for your browser or file manager.
2. Open **Settings -> Apps -> Royal Achievers**:
   - Enable **Notifications**.
   - Enable **Autostart** (under Security / Autostart).
   - Set **Battery saver** to **No restrictions**.
3. Lock **Royal Achievers** in the **Recent Apps** view so MIUI/HyperOS does not evict pending reminder state.
