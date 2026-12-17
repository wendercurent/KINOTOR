<div align="center">

# Kinotor

**Your personal media hub for Windows and Android** — movies, TV shows, and anime in one app.

[![Version](https://img.shields.io/badge/version-0.1.7-blue)](https://github.com/wendercurent/KinoTor/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white)](https://github.com/wendercurent/KinoTor/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://github.com/wendercurent/KINOTOR/releases/latest)
[![Status](https://img.shields.io/badge/status-public%20beta-orange)](CHANGELOG.md)

[Download latest release](https://github.com/wendercurent/KinoTor/releases/latest) · [Telegram](https://t.me/kinotorapp) · [Changelog](CHANGELOG.md)

</div>

<img src="assets/branding/kinoman.png" align="right" width="92" alt="Kinoman, the Kinotor cat">

## Kinotor 0.1.7

Pick a movie for tonight, save a series for later or follow seasonal anime. Open a title to explore its cast and choose an available source. This is the [first release with Android builds](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.7).

## Downloads

Choose **one file**. Start with Setup on Windows or the universal APK on Android 8.0 and newer. A player and TorrServer are included. You can browse without a personal catalog API key.

| Download | Size | Which one? | VirusTotal |
|---|---:|---|:---:|
| **[Windows x64 · Setup](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-Setup-0.1.7.exe)** | 190 MiB | Recommended for a Windows 10 or 11 PC. | [0/48](https://www.virustotal.com/gui/file/355eaa51fdbb2962666ca4eb240a670896b23a13c970ddcb0f54b827bcc4d034) |
| [Windows x64 · Portable](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-Portable-0.1.7.exe) | 175 MiB | Run the EXE without an installation wizard. | [0/63](https://www.virustotal.com/gui/file/413d63f6a8e4cf466c228b8d5e4ca9efc65b996dce3c017b923a1097b8d2bbb9) |
| **[Android · Universal APK](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-0.1.7-universal.apk)** | 101 MiB | Choose this if you are unsure which processor you have. | [0/63](https://www.virustotal.com/gui/file/f2032cbf925965f41b39bde73e49e948950e37786be27d8085afbd54a1bdfe7b) |
| [Android · arm64-v8a](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-0.1.7-arm64-v8a.apk) | 27 MiB | Most current Android phones and tablets. | [0/65](https://www.virustotal.com/gui/file/36be50db141e57400de0c62bce1137c951425eeb4bbd7650f8ea3ef8870392a7) |
| [Android · armeabi-v7a](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-0.1.7-armeabi-v7a.apk) | 28 MiB | Devices with a 32-bit ARM system. | [0/65](https://www.virustotal.com/gui/file/5811f0e5fcf0203ff102003db5f69919f1b72e9a25d627f1e63fb007f4331b50) |
| [Android · x86](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-0.1.7-x86.apk) | 29 MiB | 32-bit Intel devices and emulators. | [0/52](https://www.virustotal.com/gui/file/2a7f1b8be167df59b676eca3d7d34498e88cb58db1c8d2ecf525aedb828663c1) |
| [Android · x86_64](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/Kinotor-0.1.7-x86_64.apk) | 28 MiB | 64-bit Intel or AMD devices and emulators. | [0/67](https://www.virustotal.com/gui/file/6e65660046098863ebcb8b45aa65c399818d367d1048d03b2226952033af3609) |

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

| Home | Movie details | Anime |
|:---:|:---:|:---:|
| ![Mobile home](docs/screenshots/android-home.png) | ![Movie and cast](docs/screenshots/android-detail.png) | ![Anime releases](docs/screenshots/android-anime.png) |

Select the phone or automatic layout on first launch. Rotate your device to switch from bottom navigation to a sidebar. Choose an online source or torrent from the title page, or play a local video. The built-in catalog contains 1,363 titles. Posters, live listings and streaming require a network connection. Source, audio and subtitle availability vary.

## File verification and support

On December 17, 2026, none of the responding VirusTotal engines flagged these files. The denominator counts engines that returned a result. Some scans timed out. Results can change.

The Windows executables are unsigned. The APKs share a release signing certificate. Compare your download with [SHA-256 checksums](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/SHA256SUMS.txt) and see [file verification and VirusTotal reports](SECURITY.md).

Core features are free. Custom torrent queries and additional profiles on Windows require the full version. Kinotor is a public beta. Include your OS, build and steps to reproduce when [reporting an issue](https://github.com/wendercurent/KINOTOR/issues). Keep tokens and invitations private.

This repository contains documentation and binary releases. Kinotor is closed source. Use only material you are entitled to access. See the [license](LICENSE) and [third-party components](docs/components.md).
