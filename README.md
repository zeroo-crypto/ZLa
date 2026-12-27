<div align="center">

<img src="design/aset/ikon-aplikasi.png" width="112" alt="ZLa icon">

# ZLa

**A lightweight video player for Windows with a glass interface inspired by macOS.**<br>
Free, with no ads and no tracking.

[![Version](https://img.shields.io/github/v/release/zeroo-crypto/ZLa?label=version&color=0a6cf5)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0a6cf5)](#install)
[![License](https://img.shields.io/badge/license-freeware-0a6cf5)](LICENSE)

### [Download ZLa for Windows](../../releases/latest)

[User guide](docs/USER_GUIDE.md) · [Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Report a problem](../../issues/new/choose) · [Bahasa Indonesia](README.id.md)

![ZLa playing a video, with glass controls and subtitles](docs/images/player.png)

</div>

> [!NOTE]
> ZLa is an early version. Expect bugs, and animations that are not finished yet. Reports are welcome.

## Why ZLa

- **It finds your videos.** On first launch, ZLa offers the folders that hold videos. Only the ones you tick are added.
- **It is light.** It opens in about 0.3 seconds and uses about 340 MB of RAM while playing 1080p60 on the test laptop.
- **It moves well.** Menus and panels grow out of their buttons and melt back in, driven by springs like those in macOS and iOS.
- **It is private.** It works offline. Settings and history never leave your PC.
- **It speaks your language.** English, Indonesian or Japanese, switched right away without a restart.

## Screenshots

| Library, dark | Library, light |
| --- | --- |
| ![Library in dark mode](docs/images/library-dark.png) | ![Library in light mode](docs/images/library-light.png) |
| **Color panel** | **Sound panel** |
| ![Color panel with presets and sliders](docs/images/panel-color.png) | ![Sound panel with a 10-band equalizer](docs/images/panel-sound.png) |
| **First launch: choose which folders to add** | **Themes, accent and background colors** |
| ![Welcome sheet that lists video folders](docs/images/welcome.png) | ![Appearance settings with eight themes](docs/images/settings.png) |

## Features

| Area | What you get |
| --- | --- |
| **Playback** | MP4, MKV, AVI, MOV, WebM and more. H.264, H.265, VP9 and AV1, with hardware decoding and speeds from 0.25x to 4x |
| **Library** | Thumbnails, moving previews, search, sorting, playlist, and continue watching |
| **Subtitles and audio** | Pick tracks, load SRT or ASS files, and shift their timing |
| **Color** | Brightness, contrast, saturation, hue, gamma and presets. Hold a button to compare with the original |
| **Sound** | 10-band equalizer, volume boost up to 200%, clearer dialogue, and volume leveling |
| **Network** | HTTP, HLS, DASH, RTSP, RTMP, FTP, Windows shares and DLNA devices |
| **Precise control** | A-B repeat, frame stepping, bookmarks, snapshots, and shortcuts you can change |
| **Appearance** | Light or dark, eight themes, your own accent and background colors, adjustable glass |
| **Languages** | English, Indonesian and Japanese |

## Install

You need Windows 10 (1809 or later) or Windows 11, 64-bit. The minimum RAM we aim for is 6 GB.

1. Open the [latest release](../../releases/latest) and download `ZLa-…-windows-x64-installer.exe`.
2. Run it and follow the steps. No administrator rights needed.

Prefer not to install? Download the `.zip`, extract it anywhere, and run `zla.exe`.

<details>
<summary><b>Windows says "Windows protected your PC"?</b></summary>

<br>

This appears because ZLa does not have a digital signature yet. Those certificates cost money. If you downloaded the file from this repository's Releases page, click **More info**, then **Run anyway**. To make sure the file is intact, compare its checksum with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\ZLa-0.2.1-windows-x64-installer.exe
```

</details>

## Known limits

- Tested on one laptop only, with Windows 11 and Intel UHD Graphics. Windows 10 and other graphics cards are untested.
- The Japanese translation has not been checked by a native speaker yet. Corrections are welcome.
- The AI tab just says "Coming later". There is no AI code in the app.
- YouTube and other streaming sites are not supported. **Open address** needs a link that points to the video itself.

Reports from other PCs help a lot. Please [open an issue](../../issues/new/choose).

## Documentation

| Document | What it covers |
| --- | --- |
| [User guide](docs/USER_GUIDE.md) | Using ZLa, shortcuts, and fixes for common problems |
| [Helping out](CONTRIBUTING.md) | How to report problems, suggest features and correct translations |
| [Roadmap](ROADMAP.md) | What is done, what comes next, and what is on hold |
| [Security](SECURITY.md) | What ZLa stores, when it uses the network, and how to report a flaw |

## License

ZLa is free to use, at home and at work. Its source code is not public, and you may not sell or modify it. The full terms are in the [ZLa License](LICENSE). Versions 0.1.0 and 0.2.0 remain under the GNU GPL version 3.

ZLa is written in C++ and built with [mpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [Qt](https://www.qt.io) and the [Inter](https://rsms.me/inter/) typeface. See the [third-party notices](THIRD_PARTY_NOTICES.md). ZLa is not affiliated with Apple and does not use Apple logos or assets.
