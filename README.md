# Skyglider iOS Icon Pack — Lenovo Tab M11

This is an Android icon-pack starter project using crops from your uploaded 7-column icon reference sheet. It includes appfilter mappings for common Google/Android apps and a GitHub Actions workflow to build a debug APK in the cloud.

## Build from your tablet (no PC)
1. Create a GitHub account or sign in at https://github.com.
2. Create a new repository. Upload the **contents** of this folder (including the hidden `.github` folder).
3. Open the repository's **Actions** tab. Allow workflows if GitHub asks.
4. Select **Build Android APK** → **Run workflow**.
5. When it finishes, open the run, scroll to **Artifacts**, and download `M11-iOS-Icon-Pack-APK`.
6. Extract the ZIP and tap `app-debug.apk` to install. Android may ask you to allow installs from that browser/files app.

## Important compatibility note
This APK exposes the standard `appfilter.xml` icon-pack format. Only launchers that support third-party icon packs will automatically read it. Folio Launcher may not support this format; if it does not show the pack in its icon/theme settings, this APK cannot force icons to change. The Play Store icon is only a visual replacement; tapping it still opens Play Store only when the launcher applies it to the Play Store app.

This project is source code, **not a prebuilt APK**. It must be built through the GitHub Actions workflow above.
