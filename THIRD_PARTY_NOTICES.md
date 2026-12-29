# Third-party notices

ZLa includes the work below. Thank you to everyone who made it. The Indonesian version, [PIHAK-KETIGA.txt](lisensi/PIHAK-KETIGA.txt), ships with every release.

| Component | License | Source |
| --- | --- | --- |
| **mpv / libmpv** v0.42.0-269-gafd386480 (`libmpv-2.dll`), LGPL build, unmodified, in a separate DLL you may replace | [GNU LGPL 3](lisensi/LGPL-3.0.txt) | [Package](https://github.com/zhongfly/mpv-winbuild/releases/tag/2026-12-10-afd386480c), [mpv source](https://github.com/mpv-player/mpv/tree/afd386480), [build recipe](https://github.com/zhongfly/mpv-winbuild/tree/4b2acbd735), based on [this one](https://github.com/shinchiro/mpv-winbuild-cmake/tree/75033c1e5b) |
| **Qt** 6.12.1, unmodified, in separate DLLs you may replace | [GNU LGPL 3](lisensi/LGPL-3.0.txt) | [Qt source](https://download.qt.io/official_releases/qt/6.12/6.12.1/), [libraries inside Qt](https://doc.qt.io/qt-6/licenses-used-in-qt.html) |
| **Inter** typeface | [SIL Open Font License 1.1](aset/font/LICENSE-Inter.txt) | [rsms/inter](https://github.com/rsms/inter) |
| Rounded-box distance and smooth-minimum formulas in `qml/kaca.frag`, by **Inigo Quilez** | MIT | [2D distance functions](https://iquilezles.org/articles/distfunctions2d/) |
| **Microsoft Visual C++ Runtime** and `d3dcompiler_47.dll` | Microsoft Distributable Code | Visual Studio and the Windows SDK |

`libmpv-2.dll` also contains other libraries, among them FFmpeg ([N-129786-g3166f4523](https://github.com/FFmpeg/FFmpeg/tree/3166f4523)), libass, libplacebo, dav1d, FreeType, HarfBuzz, FriBidi, Fontconfig, libbluray, Little CMS, OpenAL Soft, OpenSSL, libcurl, LuaJIT/Lua and MuJS. mpv and FFmpeg are built without their GPL parts (`gpl=false`, no `--enable-gpl`), so x264, x265, Rubber Band and libdvdnav are not included. The full list, with source addresses, is in the build recipe.

LGPL version 3 adds to [GPL version 3](lisensi/GPL-3.0.txt), so both texts ship with ZLa. ZLa itself is not under the GPL. If a source address above stops working, open an issue and you will get the source of the LGPL parts.

All icons and sample pictures in this repository were made for ZLa.
