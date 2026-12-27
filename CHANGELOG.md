# Changelog

## 0.2.2 (27 December 2026)

### Fixed

- The original Windows corners no longer show behind ZLa's rounded corners.
- Full screen now stays on after closing a video and after minimizing the window.
- In a full screen library, Esc closes an open panel or search before leaving full screen.

### Changed

- Clicking outside the color, sound and video panel or the playlist closes it, and only one panel or menu can be open at a time.
- Windows snapped to the side of the screen keep their rounded corners.

## 0.2.1 (27 December 2026)

### Fixed

- Thumbnails filled only part of their card when Windows display scaling was above 100%.
- A jump requested at the very moment a video opened could be ignored.

### Changed

- ZLa is still free, but no longer open source. It now has its own [license](LICENSE). Versions 0.1.0 and 0.2.0 stay under the GNU GPL version 3.
- The playback engine is now the LGPL build of the same mpv version.
- The large picture above the library is now stored at 1920x1080 instead of 1280x720.

### Removed

- `srt://` addresses and teletext subtitles, which the LGPL engine does not include. SRT subtitle files still work.

## 0.2.0 (27 December 2026)

### Added

- English and Japanese, next to Indonesian. Change it in Settings > General > Language, on the first-launch sheet, or in the installer. No restart needed.

### Changed

- English is now the default language, also when you update from 0.1.0. Your library, history and other settings are kept.
- Dates, decimal signs and track names follow the chosen language.

## 0.1.0 (27 December 2026)

First release.

### Added

- Video player: MP4, MKV, AVI, MOV and WebM, speeds from 0.25x to 4x, full screen, A-B repeat, frame stepping, bookmarks and snapshots.
- Subtitle and audio tracks, with delay controls.
- Library: automatic folder finder, thumbnails, moving previews, search, continue watching and playlist.
- Internet addresses, network folders and DLNA devices.
- Color panel, 10-band equalizer and volume boost up to 200%.
- Settings with ready-made themes, your own accent and background colors, and keyboard shortcuts you can change.
- Installer that needs no administrator rights, and a ZIP that needs no installation.

### Good to know

- The interface and the installer are in Indonesian.
- The files are not digitally signed yet, so Windows may show a warning the first time.
- Tested on one laptop only, with Windows 11 and Intel UHD Graphics.
