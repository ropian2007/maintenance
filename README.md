# PM Checklist (Android)

Offline plant-maintenance inspection checklist. Data is stored on the phone.

## Get the APK (no Android Studio needed)
1. Create a free GitHub account and a new repository.
2. Upload ALL files from this folder (including the hidden .github folder) to the repository.
3. Open the Actions tab, run "Build APK" (it also runs on every upload). Takes about 5 minutes.
4. Open the finished run, download the artifact PM-Checklist-APK, unzip it to get app-debug.apk.
5. Copy app-debug.apk to the phone, open it, and allow "Install unknown apps" when asked.

## Or build locally
Install Node 20, JDK 17 and Android Studio, then:
npm install && npx cap add android && npx cap sync android && cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

## Change the checklists
Edit the TPL array near the top of the script in www/index.html, then rebuild.
