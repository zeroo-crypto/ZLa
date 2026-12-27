# ZLa user guide

[Bahasa Indonesia](id/PANDUAN.md)

This guide describes version 0.2.2. Version 0.1.0 works the same way, but its labels are in Indonesian. The [Indonesian guide](id/PANDUAN.md) shows them.

## Change the language

ZLa starts in English. To switch, open **Settings > General > Language** and pick English, Indonesia or 日本語. The change is immediate, and your library and settings stay as they are.

The installer and the first-launch sheet also ask for the language.

## Open a video

- Drag a video onto the ZLa window, or press **Ctrl+O**.
- From File Explorer: right-click the video, choose **Open with**, then **ZLa**.
- From the internet or a network folder: press **Ctrl+L** and paste the address.
- From a TV box, NAS or another computer (DLNA): click **+** in the library, then **Network devices…**.

The address must point to the video itself. Links to YouTube and similar sites do not work.

### Make ZLa your default player

Open **Settings > General > Default player > Choose…**. Windows Settings opens, and you pick ZLa for the video types you want. Windows requires you to do this step yourself.

## Library

**The first time you open ZLa**, it offers your Videos, Downloads and Documents folders.

1. Tick the folders you want.
2. If your videos are spread around, also tick **Also search other places**. ZLa then lists the other folders it found, and you choose again.
3. Click **Start**, or **Skip** if you do not want this.

ZLa does not move, change or upload your videos.

You can open this sheet again from **+ > Find folders automatically…**. To add one folder yourself, use **+ > Add folder…**.

New videos in those folders appear on their own. Removing a video from the library does not delete the file.

- **Continue watching**: videos reopen where you stopped.
- **Search and sort**: by name, date, size or length.
- **Moving preview**: point at a thumbnail.
- **Right-click** a video to add it to the playlist, mark it as watched, or show it in File Explorer.

## Player buttons

- **Double triangles**: previous and next video. The order follows the playlist, the library, or the video's folder. After 3 seconds of playback, "previous" goes back to the start of the video first.
- **Circular arrows with a number**: skip back and forward. Set the number of seconds in **Settings > Playback**. They are hidden in narrow windows, but the arrow keys still work.
- **Time on the right**: click it to switch between time left and total length.

## Subtitles and audio

The **Subtitles and audio** button lists the tracks. Use **Load file…** for SRT or ASS files, and the delay controls if the text or sound is out of sync. You can also drag a subtitle file onto the video.

## Color and sound

The **Color, sound, and video** button opens a panel on the right.

- **Color**: presets and sliders. Hold **Compare** to see the original colors.
- **Sound**: equalizer, volume boost, clearer dialogue and volume leveling.

Be careful when you boost the volume with headphones on.

## Change the look

Open **Settings > Appearance**. Pick one of the themes, or set the accent color, background color and glass yourself. To go back to the defaults, use **Settings > General > Reset all settings**. The language stays as it is.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play or pause |
| ← and → | Skip back and forward |
| ↑ and ↓ | Volume |
| M | Mute |
| F or F11 | Full screen |
| Comma and period | Previous and next frame |
| R | A-B repeat: press at the start of the part, then again at its end |
| S | Save a snapshot |
| B | Add a bookmark |
| N and P | Next and previous video |
| [ and ] | Slower and faster |
| = | Normal speed |
| V | Subtitles on or off |
| A | Next audio track |
| Ctrl+O | Open a video |
| Ctrl+L | Open an address |
| Ctrl+K | Network devices |
| Ctrl+F | Search the library |
| Ctrl+comma | Settings |
| Esc | Close a panel or leave full screen |

The single-key shortcuts, except Esc, can be changed in **Settings > Shortcuts**.

## Command line

```powershell
zla.exe "D:\Videos\Holiday.mp4"
zla.exe https://example.com/video.mp4
```

## Where your data is

Settings, library and history are stored only on your PC, in `%LOCALAPPDATA%\ZLa`. You can turn history off or clear it in **Settings > Privacy**. When you uninstall ZLa, it asks whether to delete this data too.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| The video stutters or looks broken | Change **Settings > Playback > Hardware decoding**, and update your graphics driver |
| The interface feels slow | Turn off the glass effect in **Settings > Appearance** |
| A video in a network folder does not open | First open that folder in File Explorer until you can see its contents |
| ZLa is missing from "Open with" | Install it with the installer, not the ZIP |

Still stuck? [Open an issue](https://github.com/zeroo-crypto/ZLa/issues/new/choose).
