# Pocket Ledger
Personal income and expense tracker, built with React, Vite and Tailwind CSS. Includes monthly summaries, category charts and CSV export. Currency: MYR.

## Run locally
Install Node.js 20+ and run:

```bash
npm install
npm run dev
```

## Build web version
```bash
npm run build
```

## Build an Android APK
Install Android Studio and its Android SDK, plus a compatible JDK.

```bash
npm install
npm run build
npm run android:add
npm run android:sync
npm run android:open
```

In Android Studio, wait for Gradle sync and select **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The debug APK is typically under `android/app/build/outputs/apk/debug/`.

For later updates, run `npm run android:sync` and rebuild in Android Studio. Do not commit signing keys or personal financial records.

**Note:** Data is stored locally on the device/browser using localStorage. Installing the Android app does not migrate entries from the browser. CSV export may need a native file-sharing integration on some Android WebViews.

## Build APK automatically on GitHub
Upload the **contents** of this project (including the hidden `.github` folder) to a GitHub repository.
Open **Actions > Build Android APK > Run workflow**. Once complete, download the `pocket-ledger-debug-apk` artifact from the workflow run and extract `app-debug.apk`.
The workflow also runs on pushes to `main` or `master`. It produces a debug APK for testing/personal installation, not a Play Store signed release.

### SDK setup troubleshooting
This workflow uses the Android SDK already installed on GitHub-hosted Ubuntu runners, avoiding the `android-actions/setup-android` step. If it still fails, copy the exact error message from the Actions log so the SDK path or license handling can be adjusted.

## Monthly budgets and custom alert sound
Open **Budget** in the app to set a budget per month and an alert threshold (50, 70, 80, 90 or 95%). A custom-generated `budget_alert.wav` is included for alert previews and Android notification channels. The Android build workflow copies it into the native `res/raw` folder. Android notification permission must be granted. Alerts are evaluated while the app is running when transactions or budgets change, not as an always-on background monitoring service. Android may use the default channel sound if the notification channel was previously created with different settings; reinstall or change the channel settings if needed.
