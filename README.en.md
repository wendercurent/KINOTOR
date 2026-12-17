<div align="center">

# Kinotor

**Your personal media hub for Windows and Android** — movies, TV shows, and anime in one app.

[![Windows 10/11 x64 · 0.1.7](https://img.shields.io/badge/Windows%2010%2F11%20x64-0.1.7-0078D6?logo=windows&logoColor=white)](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.7)
[![Android 8.0+ · 0.1.8](https://img.shields.io/badge/Android%208.0%2B-0.1.8-3DDC84?logo=android&logoColor=white)](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.8)
[![Status](https://img.shields.io/badge/status-public%20beta-orange)](CHANGELOG.md)

[Download for Windows](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.7) · [Download for Android](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.8) · [Telegram](https://t.me/kinotorapp) · [Changelog](CHANGELOG.md)

</div>

<img src="assets/branding/kinoman.png" align="right" width="92" alt="Kinoman, the Kinotor cat">

## Kinotor for Windows and Android

Pick a movie for tonight, save a series for later or follow seasonal anime. Open a title to explore its cast and choose an available source. [Android 0.1.8](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.8) fixes torrent search on phones, tablets and Android TV. Install the APK over 0.1.7 to keep your settings and library. Windows stays on [0.1.7](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.7).

## Downloads

Choose **one file**. Start with Setup on Windows or the universal APK on Android 8.0 and newer. A player and TorrServer are included. You can browse without a personal catalog API key.

| Download | Size | Which one? | VirusTotal |
|---|---:|---|:---:|
| **[Windows x64 · Setup](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-Setup-0.1.7.exe)** | 190 MiB | Recommended for a Windows 10 or 11 PC. | [0/48](https://www.virustotal.com/gui/file/355eaa51fdbb2962666ca4eb240a670896b23a13c970ddcb0f54b827bcc4d034) |
| [Windows x64 · Portable](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-Portable-0.1.7.exe) | 175 MiB | Run the EXE without an installation wizard. | [0/63](https://www.virustotal.com/gui/file/413d63f6a8e4cf466c228b8d5e4ca9efc65b996dce3c017b923a1097b8d2bbb9) |
| **[Android · Universal APK](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.8/Kinotor-0.1.8-universal.apk)** | 101 MiB | Choose this if you are unsure which processor you have. | — |
| [Android · arm64-v8a](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.8/Kinotor-0.1.8-arm64-v8a.apk) | 27 MiB | Most current Android phones and tablets. | — |
| [Android · armeabi-v7a](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.8/Kinotor-0.1.8-armeabi-v7a.apk) | 28 MiB | Devices with a 32-bit ARM system. | — |
| [Android · x86](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.8/Kinotor-0.1.8-x86.apk) | 29 MiB | 32-bit Intel devices and emulators. | — |
| [Android · x86_64](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.8/Kinotor-0.1.8-x86_64.apk) | 28 MiB | 64-bit Intel or AMD devices and emulators. | — |

The five APKs have the same features. The universal build includes all four sets of processor-specific libraries. Leave room for extraction and the playback cache.

## Windows

![Windows home screen](docs/screenshots/home.png)

Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search for a title or a command. Keep favorites, collections and watch history in your library. Torrent playback can start while data is still downloading. Jackett and Prowlarr are optional. Safe mode disables torrent features.

| Search | Movie details |
|:---:|:---:|
| ![Quick search](docs/screenshots/search.png) | ![Movie details](docs/screenshots/detail.png) |
| **Anime** | **Watch together** |
| ![Seasonal anime and schedule](docs/screenshots/anime.png) | ![Create or join a room](docs/screenshots/watch-party.png) |

Share an invitation code to watch together over the internet with up to ten participants. Local network rooms are also available. Each viewer opens the same file in mpv. The room synchronizes playback controls without transmitting the video. Rooms are currently available on Windows only.

## Android

### What changed in 0.1.8

- Kinotor now waits for the RuTor index to finish loading and displays matches automatically. Other sources can show results while the index loads. The initial download requires an internet connection.
- If another TorrServer is using the default port, the built-in server picks a free port. You can keep the other app installed.
- Results stay visible if a search for an alternate title times out. Kinotor also filters unrelated entries from the EZTV feed.

### First launch

| Home | Movie details | Anime |
|:---:|:---:|:---:|
| ![Mobile home](docs/screenshots/android-home.png) | ![Movie and cast](docs/screenshots/android-detail.png) | ![Anime releases](docs/screenshots/android-anime.png) |

Choose the phone or automatic layout on a mobile device. Select Android TV to navigate with a remote. Rotate your device to switch from bottom navigation to a sidebar. Choose an online source or torrent from the title page, or play a local video. The built-in catalog contains 1,363 titles. Posters, live listings and streaming require a network connection. Source, audio and subtitle availability vary.

## File verification and support

The VirusTotal links in the table cover Windows 0.1.7. See the [verification guide and archived 0.1.7 reports](SECURITY.md). VirusTotal reports for the Android 0.1.8 APKs have not been published yet.

The Android APKs share the same signing certificate. SHA-256 checksums are available in the [Android 0.1.8 release notes](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.8). The Windows executables are unsigned. Compare them with the [Windows 0.1.7 checksums](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/SHA256SUMS.txt).

Core features are free. Custom torrent queries and additional profiles on Windows require the full version. Kinotor is a public beta. Include your OS, build and steps to reproduce when [reporting an issue](https://github.com/wendercurent/KINOTOR/issues). Keep tokens and invitations private.

This repository contains documentation and binary releases. Kinotor is closed source. Use only material you are entitled to access. See the [license](LICENSE) and [third-party components](docs/components.md).
