# EDU MASTER AI (Flutter, Android)

This zip holds the app code (lib/, test/, pubspec.yaml) and the server (server/worker.js).
The android/ folder is NOT included: Flutter generates it for your own SDK version.

## 1. Build steps  ·  የመገንቢያ ደረጃዎች
1. Install Flutter (flutter.dev) and Android Studio, then run `flutter doctor`.
2. Create a fresh project:
   `flutter create --org com.yourname --project-name edu_master_ai edu_master_ai`
3. Unzip this file and COPY these over the new project folder (overwrite):
   `lib/`, `test/`, `pubspec.yaml`, `analysis_options.yaml`, `server/`
4. Edit `android/app/src/main/AndroidManifest.xml`:
   - Directly inside `<manifest ...>` (before `<application>`) add:
     `<uses-permission android:name="android.permission.INTERNET"/>`
   - Inside `<application ...>` (before `<activity>`) add:
     `<meta-data android:name="com.google.android.gms.ads.APPLICATION_ID" android:value="ca-app-pub-3940256099942544~3347511713"/>`
     (this is Google's TEST app ID)
5. `flutter pub get` then `flutter run` (phone with USB debugging, or an emulator).

## 2. AI  ·  ነጻ AI
- Testing: tap the key icon in the app and paste a free Gemini API key (Google AI Studio).
- Publishing: deploy `server/worker.js` as a Cloudflare Worker, add secret GEMINI_KEY,
  (optional) create a KV namespace and bind it as BOOKS, then put the Worker URL in
  `lib/config.dart` (`workerUrl`). Then the key never lives inside the app.
- Check the current Gemini model name and the free limits in AI Studio; change `geminiModel` if needed.

## 3. AdMob  ·  ማስታወቂያ
- The app uses Google TEST ad IDs. Never click your own real ads.
- Before publishing: create your AdMob app + 3 ad units, replace the IDs in `lib/config.dart`
  and the APPLICATION_ID in AndroidManifest.xml.

## 4. Release
`flutter build appbundle` (Google Play) or `flutter build apk`.

## Troubleshooting
- Error mentioning `minSdkVersion`: in `android/app/build.gradle(.kts)` set minSdk to 23.
- Error in pubspec resolving: run `flutter pub upgrade`.
- Paste any other error to Claude and it will be fixed.
