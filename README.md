<div align="center">

<img src="design/aset/ikon-aplikasi.png" width="112" alt="ZLa icon">

# ZLa

**A lightweight video player for Windows with a glass interface inspired by macOS.**<br>
Free, with no ads, no account and no tracking.

[![Version](https://img.shields.io/github/v/release/zeroo-crypto/ZLa?label=version&color=0a6cf5)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0a6cf5)](#install)
[![License](https://img.shields.io/badge/license-freeware-0a6cf5)](LICENSE)

### [Download ZLa for Windows](../../releases/latest)

[User guide](docs/USER_GUIDE.md) · [What's new](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Report a problem](../../issues/new/choose) · [Bahasa Indonesia](README.id.md)

![ZLa playing a video, with glass controls and subtitles](docs/images/player.webp)

</div>

| Memory, 1080p60 | Memory, 4K30 | Opens in | Download | Languages |
| :---: | :---: | :---: | :---: | :---: |
| **about 220 MB** | **about 310 MB** | **about half a second** | **50 MB** | **3** |

<div align="center"><sub>Measured on one laptop with Intel UHD Graphics. <a href="#performance">See all the numbers</a>.</sub></div>

## Why ZLa

- **Light on your PC.** The graphics chip decodes the video, so 1080p60 takes less than 6% of the processor on the test laptop.
- **The video stays with you.** Shrink it to a small window above your other apps, or keep it playing in a corner while you browse the library.
- **Your videos, found for you.** On first launch ZLa offers the folders that hold videos. It adds only the ones you tick, and never moves or changes your files.
- **One panel for picture and sound.** Color, a 10-band equalizer, crop, zoom and rotation sit next to the video, and you see each change right away.
- **Private.** Library, history and settings stay on your PC. ZLa goes online only when you open an address or a network device.
- **Yours to adjust.** Light or dark, eight themes, your own colors, adjustable glass, a sidebar that reflects your videos or shows your desktop, and shortcuts you can change.

## A closer look

### Your library

Thumbnails, moving previews, search and sorting. The video you were watching waits at the top, at the moment you left it.

| Dark | Light |
| :---: | :---: |
| ![Library in dark mode, with continue watching at the top](docs/images/library-dark.webp) | ![Library in light mode](docs/images/library-light.webp) |

### Controls made of glass

Drag a slider, and its knob turns into a lens. Menus grow out of the button you clicked. The glass bends the video behind it, frame by frame.

![Preview: dragging the timeline and the volume, then opening the speed menu](docs/images/preview-controls.webp)

You decide how clear it is, from frosted to almost see-through, in **Settings > Appearance > Transparency**. The pictures on this page use the clearest setting. A new ZLa starts a little more frosted.

![Preview: changing the glass from frosted to clear](docs/images/preview-glass.webp)

### Keep watching while you do something else

Click the back button, and the video glides to the corner of the library and keeps playing. One click makes it big again.

![Preview: the video moves to the corner of the library and back](docs/images/preview-browse.webp)

Or press **I** for a mini player that stays above other windows, and line up what comes next in a playlist.

| Mini player | Playlists |
| :---: | :---: |
| ![The mini player with its buttons](docs/images/mini-player.webp) | ![Playlist panel next to a video](docs/images/playlist.webp) |

### Adjust the picture and the sound

Start from a preset or move the sliders. Hold **Compare** to see the original colors again.

![Preview: changing the saturation and contrast, then comparing with the original](docs/images/preview-color.webp)

| Sound | Shape and precise control |
| :---: | :---: |
| ![Sound panel with a 10-band equalizer](docs/images/sound.webp) | ![Video panel with crop, zoom, rotate and flip](docs/images/picture-shape.webp) |

### Make it yours

Pick one of eight themes, or choose the accent color, background color and glass yourself.

![Appearance settings with eight themes](docs/images/themes.webp)

## Performance

Measured with the released 0.3.3 files on one laptop: Windows 11, Intel UHD Graphics, hardware decoding on.

| What ZLa is doing | Memory (RAM) | Processor | Graphics chip |
| --- | ---: | ---: | ---: |
| Library, empty | 137–139 MB | 0% | – |
| Library with 12 videos, idle | 165–216 MB | 0% | – |
| Playing 1080p at 60 fps, H.264 | 220 MB | 1.7% | 20.5% |
| The same, with the controls showing | 220 MB | 2.9% | 27.2% |
| Playing 4K at 30 fps, H.265 | 304 MB | 1.3% | 18.9% |
| The same, with the controls showing | 304 MB | 3.6% | 31.3% |

- **Smoothness:** in our tests, 1080p60 played at 58 to 60 frames per second, also with a panel or Settings open.
- **Opening:** the window appears in 0.4 to 0.7 seconds.
- **Size:** 50 MB to download as an installer, 164 MB on disk.
- **Heavier cases:** flipping a video doubles the work of the graphics chip, to 44% for 1080p60 (measured with 0.3.0).

Memory is the private memory of the ZLa process. The higher library number is with the "Continue watching" banner showing. When ZLa is left idle without a video, it hands unused memory back to Windows, so Task Manager shows much less than this. Your numbers will differ with your PC and your videos.

## Everything it does

| Area | What you get |
| --- | --- |
| **Formats** | MP4, MKV, AVI, MOV, WebM and more. H.264, H.265, VP9 and AV1, with hardware decoding |
| **Playback** | Speeds from 0.25x to 4x, four skip lengths, chapters, go to a time, and continue where you stopped |
| **Precise control** | A-B repeat, frame stepping, bookmarks and snapshots |
| **Mini player** | A small window above other apps, or a video in the corner of the library |
| **Library** | Thumbnails, moving previews, search and sorting. New videos in your folders appear on their own |
| **Playlists** | Several playlists with names, shuffle, repeat all, search, and M3U, M3U8 and XSPF files |
| **Folders and music** | Play a folder or subfolder from the sidebar or File Explorer. Music files (MP3, M4A, FLAC, WAV and more) play too |
| **Picture** | Brightness, contrast, saturation, hue, gamma and presets. Crop, zoom, rotate, flip, aspect ratio, and removing jagged lines |
| **Window** | Takes the shape of the video, also for upright phone videos |
| **Sound** | 10-band equalizer, volume boost up to 200%, clearer dialogue, and volume leveling |
| **Subtitles and audio** | Pick tracks, load SRT or ASS files, shift their timing, and move or resize the text |
| **Network** | HTTP, HLS, DASH, RTSP, RTMP, FTP, Windows shares and DLNA devices |
| **Windows** | Opens videos from File Explorer in the ZLa that is already open, and follows the media keys on keyboards and headsets |
| **Languages** | English, Indonesian and Japanese, switched without a restart |

### Shortcuts to start with

| Key | Action | Key | Action |
| --- | --- | --- | --- |
| **Space** | Play or pause | **I** | Mini player |
| **← →** | Skip back and forward | **F** | Full screen |
| **↑ ↓** | Volume | **S** | Save a snapshot |
| **[ ]** | Slower and faster | **Ctrl+G** | Go to a time |

The [user guide](docs/USER_GUIDE.md#keyboard-shortcuts) lists them all.

## Install

You need Windows 10 (1809 or later) or Windows 11, 64-bit. The minimum RAM we aim for is 6 GB.

1. Open the [latest release](../../releases/latest) and download `ZLa-…-windows-x64-installer.exe`.
2. Run it and follow the steps. No administrator rights needed.

**Updating?** Close ZLa and run the new installer. Your library, history and settings stay.

<details>
<summary><b>Windows says "Windows protected your PC"?</b></summary>

<br>

This appears because ZLa does not have a digital signature yet. Those certificates cost money. If you downloaded the file from this repository's Releases page, first make sure it is intact. This command prints its checksum, which should match the `sha256` shown next to the file on the Releases page:

```powershell
Get-FileHash .\ZLa-*-installer.exe
```

If they match, click **More info**, then **Run anyway**.

</details>

## Good to know

- ZLa is an early version, so expect some bugs.
- It has been tested on one laptop only. Windows 10, and AMD or NVIDIA graphics, are untested.
- YouTube and other streaming sites are not supported. **Open address** needs a link that points to the video itself.
- The AI tab just says "Coming later". There is no AI code in the app.
- The Japanese translation has not been checked by a native speaker yet.

Reports from other PCs help a lot. Please [open an issue](../../issues/new/choose).

## Documentation

| Document | What it covers |
| --- | --- |
| [User guide](docs/USER_GUIDE.md) | Using ZLa, shortcuts, and fixes for common problems |
| [Changelog](CHANGELOG.md) | What changed in each version |
| [Roadmap](ROADMAP.md) | What is done, what comes next, and what is on hold |
| [Security](SECURITY.md) | What ZLa stores, when it uses the network, and how to report a flaw |
| [Helping out](CONTRIBUTING.md) | How to report problems, suggest features and correct translations |

## License

ZLa is free to use, at home and at work. Its source code is not public, and you may not sell or modify it. The full terms are in the [ZLa License](LICENSE). Versions 0.1.0 and 0.2.0 remain under the GNU GPL version 3.

ZLa is written in C++ and built with [mpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [Qt](https://www.qt.io) and the [Inter](https://rsms.me/inter/) typeface. See the [third-party notices](THIRD_PARTY_NOTICES.md). ZLa is not affiliated with Apple and does not use Apple logos or assets.
