ARENA CLASH 3D - Android project (Capacitor)

EASIEST (no Android Studio needed):
1. Make a free GitHub account, create a new repository, upload ALL files of this folder
   (keep the .github folder).
2. Open the repo > Actions tab > "Build Android APK" > Run workflow.
3. After ~5-8 minutes open the finished run > Artifacts > download arena-clash-android.
   - app-debug.apk  : install on your phone to test
   - app-release.aab: upload to Google Play Console (Play App Signing signs it for you)

ON A COMPUTER (Node 18+, Java 17, Android Studio SDK):
  npm install
  npx cap add android
  npx cap sync android
  npx cap open android      (then Build > Generate Signed Bundle)

Change appId (com.arenaclash.game) in capacitor.config.json to your own unique id before publishing.
Game works offline: Three.js is bundled in www/.
