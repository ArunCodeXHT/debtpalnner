# Debt Planner app

Build the Android APK on GitHub, no Android Studio needed.

1. Create a new private repository on github.com.
2. Upload everything in this folder, including the hidden `.github` folder, `www`, `debug.keystore`, `package.json` and `capacitor.config.json`.
3. Open the repository's Actions tab, choose "Build APK", click Run workflow.
4. When it finishes (about 5 to 8 minutes), open the run and download the `debt-planner-apk` file. Unzip it to get `app-debug.apk`.
5. Send the APK to your phone and open it. Allow installing from unknown sources when asked.

Your data is saved on the phone only. Every new build is signed with the same key, so you can install a new version over the old one and keep your numbers.
