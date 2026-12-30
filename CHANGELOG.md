# Changelog

## 0.3.3 (30 December 2026)

### Added

- Right-click a folder in the sidebar to play it or add it to the playlist. The installer adds the same choices to the File Explorer folder menu.
- Music files (MP3, M4A, FLAC, WAV and more) can be opened and played. The library still lists videos only.
- Subfolders: the sidebar can unfold them, and a folder can show all videos together or by subfolder.

### Changed

- Choose the sidebar glass in Settings: a reflection of your videos, or see-through to your desktop on Windows 11. Video info and Open address are see-through too.
- The folder finder and the mini player buttons are glass too.
- The highlight in the sidebar slides between rows.
- The mini player timeline is shorter, and its handle has the same glass lens as the large window.
- ZLa uses less memory, and returns what a video used a few seconds after you close it or stop pointing at it.
- 4K videos use much less memory, also when they resume from the middle. Smooth color gradients now applies to videos up to 2560 pixels wide.
- When you leave ZLa idle without a video, it hands unused memory back to Windows.

### Fixed

- The sidebar reflection now shows the wide picture at the top of the library.
- Opening a file while ZLa was running could sometimes open a second window.

## 0.3.1 (29 December 2026)

### Changed

- Releases now contain only the installer. The checksum is shown next to it on the Releases page. ZLa itself works the same as 0.3.0.

## 0.3.0 (29 December 2026)

### Added

- **Mini player**: press I, and the ZLa window shrinks to a corner of the screen and stays above other windows.
- **Watch while you browse**: the back button now keeps the video playing in the corner of the library.
- **The window follows the video**: it takes the shape of the video, so there are no black bars around it. Upright phone videos get an upright window with smaller controls.
- **Picture shape**: aspect ratio, crop, zoom, rotate, flip, and removing jagged lines.
- **Playlists**: several playlists with names, shuffle, repeat all, search, and M3U, M3U8 and XSPF files.
- **One window**: videos opened from File Explorer play in the ZLa that is already open. The installer can also add "Add to ZLa playlist" to the File Explorer menu.
- **Chapters** in a list and on the timeline, and **Ctrl+G** to go to a time you type.
- Media keys on keyboards and headsets work while ZLa is behind other windows.
- Four skip lengths, speed steps of 0.05, moving and resizing subtitles from the keyboard, and hiding ZLa instantly with Ctrl+H.
- Shortcuts can use Ctrl, Alt and Shift.

### Changed

- Glass now bends and reflects what is behind it, in the player, the library, menus and Settings. You can still turn it off or make it clearer in **Settings > Appearance**.
- Settings open inside the main window instead of a separate one.
- Spacing, outlines and dividers are the same everywhere, and stay sharp at 125% and 150% display scaling.
- Changing the theme, removing a video and closing a video now move or fade instead of jumping.
- Videos up to 4K30 use less memory when you continue them from the middle.

### Fixed

- Thumbnails of videos filmed upright on a phone lay on their side. To redo the old ones, clear them in **Settings > Library folders**.
- ASS subtitles sometimes stayed hidden while the video was paused.

### Good to know

- Flipping a video sideways or upside down makes the graphics chip work harder: 44% instead of 22% for 1080p60 on the test laptop.
- Playlist files can hold addresses from anyone, so ZLa skips the ones that are not videos and network computers you have not used before.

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
