<div align="center">

<img src="assets/branding/kinoman.svg" width="84" height="84" alt="Kinoman, the Kinotor cat">

# Kinotor

**Your personal media hub for Windows, Android and Android TV** — movies, TV shows, and anime in one app.

[![Windows 10/11 x64 · 0.1.18](https://img.shields.io/badge/Windows%2010%2F11%20x64-0.1.18-0078D6?logo=windows&logoColor=white)](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.18)
[![Android 8.0+ · 0.1.18](https://img.shields.io/badge/Android%208.0%2B-0.1.18-3DDC84?logo=android&logoColor=white)](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.18)
[![Status](https://img.shields.io/badge/status-public%20beta-orange)](CHANGELOG.md)

[Download for Windows](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-Setup-0.1.18.exe) · [Download for Android](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-0.1.18-universal.apk) · [Telegram](https://t.me/kinotorapp) · [Changelog](CHANGELOG.md)

</div>

## Downloads

Choose **one file**. Use **Setup** on Windows or **arm64-v8a** on most modern phones. If you are unsure which processor your device uses, choose the **universal APK**. Every build includes a player and TorrServer. The catalog works without a personal API key.

| Download | Size | When to use it |
|---|---:|---|
| **[Windows x64 · Setup](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-Setup-0.1.18.exe)** | 190.2 MiB | Install on Windows 10 or 11 with automatic updates. |
| [Windows x64 · Portable](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-Portable-0.1.18.exe) | 175.3 MiB | Run without an installation wizard. |
| **[Android · Universal APK](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-0.1.18-universal.apk)** | 101.3 MiB | Phones, tablets and Android TV if you are unsure of the CPU. |
| [Android · arm64-v8a](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-0.1.18-arm64-v8a.apk) | 27.9 MiB | Most current phones running 64-bit ARM Android. |
| [Android · armeabi-v7a](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-0.1.18-armeabi-v7a.apk) | 28.5 MiB | 32-bit ARM systems, including some TV boxes. |
| [Android · x86_64](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-0.1.18-x86_64.apk) | 28.9 MiB | 64-bit x86 devices and emulators. |
| [Android · x86](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/Kinotor-0.1.18-x86.apk) | 29.3 MiB | 32-bit x86 devices and emulators. |

Install the new APK over your current version to keep your settings and library. For Portable, download the new EXE. The Windows updater uses `latest.yml` and `.blockmap` automatically.

[Getting started in Russian](docs/user-guide/getting-started.ru.md) · [Release notes for 0.1.18](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.18) · [Changelog](CHANGELOG.md)

## What's new in Kinotor 0.1.18

Pick a film together from a phone and a PC. Add suggestions, vote, or let the room draw a winner. On Android, you can start watching a torrent on your phone and pick up where you left off on Android TV.

![Kinotor 0.1.18 home screen with movie recommendations on Windows](docs/screenshots/home.png)

## Watch together

1. Open **Watch Together** on Windows or **Settings → Watch Together** on Android. Create a room on your home network or over the internet.
2. Invite friends using the room code. On a phone you can also scan the QR code.
3. Suggest titles and vote. The host can choose the most popular film or run a draw. In a weighted draw, every film gets one chance plus one more for each vote.

| The group votes | The room picks a film |
|:---:|:---:|
| ![A six-film ballot in a Kinotor watch party](docs/screenshots/watch-party.png) | ![The movie selected for the group](docs/screenshots/watch-party-winner.png) |

Each participant streams the video separately. Choose the same file when watching a torrent. Windows also supports synchronized playback with compatible web players. Video and audio track availability depends on the provider.

## Android and Android TV

| Home | Genres | Movie details | Join a room |
|:---:|:---:|:---:|:---:|
| ![Kinotor home on Android](docs/screenshots/android-home.png) | ![Browse genres on a phone](docs/screenshots/android-genres.png) | ![Movie details and playback options on Android](docs/screenshots/android-detail.png) | ![Scan a room invitation or enter a code](docs/screenshots/android-room.png) |

**Resume playback.** The built-in player saves a separate position for each episode. Resume a torrent from Home or from History in your library.

**Switch screens.** Connect your phone and TV to the same home network. Open **My Library → Pair devices** on both. Display the pairing QR code on the TV and scan it on your phone. Keep both apps open until the sync finishes. Pairing uses its own code, separate from a room invitation.

![Kinotor home screen with remote navigation on Android TV](docs/screenshots/android-tv.png)

Choose the TV layout under **Settings → Interface**. To update from the app, open **Maintenance**, download the suggested APK and confirm installation in Android.

## Windows

| Movie details | A weekend collection |
|:---:|:---:|
| ![Interstellar on Windows with resume and torrent search actions](docs/screenshots/detail.png) | ![Weekend movies in the Kinotor library](docs/screenshots/windows-weekend.png) |

- Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to find a film or series. Save it to a collection or select an actor to explore more of their work.
- Filter the anime schedule to titles you follow or plan to watch.
- Choose an mpv playback profile. A guest on Android can control pause and seek when the host grants permission.
- Under **Privacy**, you can enable Discord Rich Presence with or without the title. It is off by default.

Core features are free. On Windows, additional profiles and standalone torrent search require the full version. Safe mode disables torrent features.

## File verification and support

[Download SHA-256 checksums](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.18/SHA256SUMS.txt) · [Verification guide and Android certificate](SECURITY.md)

All APKs share the same signing certificate. Windows builds are unsigned. VirusTotal reports for 0.1.18 have not been published.

When reporting a problem, include the version, device, operating system and steps to reproduce. Keep personal keys, invitation codes and backups private.

[Report an issue](https://github.com/wendercurent/KINOTOR/issues) · [Telegram](https://t.me/kinotorapp) · [Privacy](docs/legal/privacy.ru.md) · [Terms of use](docs/legal/terms.ru.md) · [Third-party components](docs/components.md)
