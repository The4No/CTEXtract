# CTEXtract

Extract images, audio and video from Godot games, right on your phone.

Open a game's **APK, PCK or EXE**, see what's inside, preview it, and save what you want to
**Downloads / CTEXtract**. Everything happens offline on your device.

## Features

- Opens Android APKs, Godot PCK packs and single-file EXEs with the pack built in, plus loose files
- Lists every image, audio and video file, with thumbnails, type icons, filters and search
- Select all, extract all, or pick files one at a time, with a live progress count
- Full-screen image viewer: swipe (or use Back / Next) through the images in your list
- Tap a file's icon to preview it. Images open in the viewer, audio plays in a small built-in player, and video opens in your own video player (Android asks which one, with Just once / Always)
- Pick an installed app to open it directly, or save a backup copy of its APK (user apps only)
- A small 2048 game to play while a long extraction runs
- Light and dark theme that follows your phone
- No ads, no tracking, no account and no internet permission

## What it converts

| Found in the game | Saved as |
| --- | --- |
| `.ctex`, `.stex` textures | PNG |
| PNG, JPG, WebP images | Unchanged |
| `.mp3str` | MP3 |
| `.oggvorbisstr` | OGG |
| `.sample` | WAV |
| OGV, WebM video | Unchanged |

Files are saved into **Downloads / CTEXtract** in the folders **Images**, **Audio**, **Video** and **Backups**.

## Not supported

- GPU-compressed textures (DXT, ETC, ASTC, Basis) and ADPCM audio. These stay in the list greyed out and marked "Not supported yet".
- Encrypted packs. CTEXtract only extracts, it does not break encryption.
- Some QOA-compressed audio may not sound right when converted to WAV.
- Videos in formats Android can't play need a player such as VLC installed for previews. Extracting always works.

## How to use

1. Tap **Open APK, PCK or EXE** and pick the game's file, or tap **Installed apps** and pick a game on your phone.
2. Browse or search the list. Tap a file's icon to preview it, or its name to select it.
3. Tap **Extract selected** or **Extract all**.
4. When it finishes, tap **Open folder** to see your files.

## Privacy

CTEXtract works fully offline. It has no internet permission, no ads, no analytics and no account.
It reads only the files you choose with Android's file picker. The installed-apps list reads only
app names and icons on your phone, and nothing leaves it.

## Install

Download the latest APK from the [Releases](../../releases) page and open it on your phone
(Android 10 or newer). Android may ask you to allow installs from your browser or file manager.

## Build from source

1. Open the project folder in Android Studio and let Gradle sync.
2. Choose Build > Build APK(s), or run `./gradlew assembleDebug`.

Requires JDK 17 or newer. Package name: `com.the4no.ctextract`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Responsible use

Only extract assets you have the right to use. Many games' assets are copyrighted by their creators.

## Licence

MIT. See [LICENSE](LICENSE). Copyright © 2026 The4No.

The 2048 game is inspired by 2048 by Gabriele Cirulli (MIT). The code in this project is original.
