# JARVIS AI v1.0 — Android project

Ye starter Android app hai. Ismein Hindi speech recognition, Hindi text-to-speech, app launch commands, flashlight, time aur battery status ka basic implementation diya gaya hai.

## Important reality check
- Is ZIP mein **source code** hai, prebuilt APK nahi.
- Build ke liye GitHub Actions cloud workflow diya hai. Phone browser se GitHub repo bana kar files upload karni hongi, phir Actions tab se build run karna hoga.
- App abhi foreground mein microphone button dabane par sunta hai. Always-on "Hey Jarvis" wake-word detection v1.0 mein included nahi hai; uske liye alag on-device wake-word engine, foreground service, notification aur battery testing chahiye.
- Call command abhi Android dialer kholta hai; bina user confirmation direct call nahi karta.
- WhatsApp messaging, contact-name resolution, Grok AI, long-term memory aur background wake word abhi future modules hain.
- Hindi/male voice phone ke installed Text-to-Speech engine par depend karti hai. Agar male Hindi voice installed nahi hai, Android default Hindi voice use karega.

## Phone-only cloud build
1. ZIP extract karein.
2. GitHub par sign in karke New repository banayein, naam `jarvis-ai-android` rakh sakte hain.
3. Browser mein repository ke **Add file → Upload files** se extracted project ke andar ki files/folders upload karein. Hidden `.github` folder bhi upload hona chahiye.
4. Commit changes karein.
5. Repository ke **Actions** tab mein `Build JARVIS APK` workflow kholein.
6. **Run workflow** dabayein aur build complete hone dein.
7. Build run ke Artifacts section se `JARVIS-AI-debug-APK` download karein.
8. ZIP artifact extract karein. `app-debug.apk` install karein. Android pooche to browser/files app ko “Install unknown apps” permission dein.

## API key security
Grok API key abhi nahi hai, isliye AI chat feature enabled nahi hai. Production app mein API key ko APK ke andar hardcode karna unsafe hai. Future AI integration ke liye secure backend/proxy use karein; apni API key chat ya public GitHub repo mein kabhi paste na karein.

## Build configuration
- Package: `com.piyush.jarvis`
- minSdk: 26 (Android 8.0)
- compileSdk/targetSdk: 35
- Kotlin + Android Gradle Plugin
