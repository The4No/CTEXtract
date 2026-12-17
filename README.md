# CTEXtract

A simple, offline Android app that opens a Godot game's **APK, PCK or EXE** (plus loose files),
lists the images, audio and video inside, previews textures, and saves them to
**Downloads / CTEXtract** (Images, Audio, Video).

- `.ctex` / `.stex` → PNG; PNG/JPG/WebP copied as-is
- `.mp3str` → MP3, `.oggvorbisstr` → OGG, `.sample` → WAV; OGV/WebM video copied as-is
- **Installed apps** (v0.2 beta): pick an installed app to open it here, or save a copy of its APK to Downloads / CTEXtract / Backups (apps in several parts are bundled as .apks). User apps only.
- Single-file EXE with embedded PCK supported
- Not supported yet (shown greyed out): GPU-compressed textures (DXT/ETC/ASTC/Basis), ADPCM audio
- Encrypted packs are skipped (extraction only, no cracking)
- No ads, no tracking, no internet permission, no account. Only the system file picker.
- QOA audio decoding is beta.

Only extract assets you have the right to use.

## Build
Open the folder in Android Studio, let Gradle sync, then Build > Build APK(s)
(or `./gradlew assembleDebug`). Package: `com.the4no.ctextract`, minSdk 29.

## Licence
MIT, see LICENSE. © 2026 The4No
