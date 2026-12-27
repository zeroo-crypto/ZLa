<div align="center">

<img src="design/aset/ikon-aplikasi.png" width="112" alt="Ikon ZLa">

# ZLa

**Pemutar video untuk Windows yang ringan, dengan tampilan kaca bergaya macOS.**<br>
Gratis, tanpa iklan, dan tidak mengirim data tontonan Anda.

[![Versi](https://img.shields.io/github/v/release/zeroo-crypto/ZLa?label=versi&color=0a6cf5)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0a6cf5)](#memasang)
[![Lisensi](https://img.shields.io/badge/lisensi-gratis%20dipakai-0a6cf5)](LICENSE)

### [Unduh ZLa untuk Windows](../../releases/latest)

[Panduan](docs/id/PANDUAN.md) · [Catatan perubahan](CHANGELOG.md) · [Laporkan masalah](../../issues) · [English](README.md)

![Pemutar ZLa dengan kontrol kaca dan teks film](docs/images/player.png)

</div>

## Kenapa ZLa

- **Videonya ditemukan sendiri.** Saat pertama dibuka, ZLa menawarkan folder berisi video. Anda tinggal mencentang yang diinginkan.
- **Ringan.** Terbuka dalam 0,3 detik, dan memakai sekitar 340 MB RAM saat memutar 1080p60 di laptop penguji.
- **Halus.** Kontrol berbahan kaca, dan gerakannya memakai pegas seperti di macOS dan iOS.
- **Privat.** Bekerja tanpa internet. Setelan dan riwayat hanya disimpan di laptop Anda.
- **Tiga bahasa.** Inggris, Indonesia, dan Jepang, bisa diganti langsung tanpa membuka ulang ZLa.

![Pustaka ZLa berisi gambar kecil video](docs/images/library-dark.png)

## Yang bisa dilakukan

| Bagian | Isinya |
| --- | --- |
| **Memutar video** | MP4, MKV, AVI, MOV, WebM, dan lainnya. Codec H.264, H.265, VP9, dan AV1, dengan kecepatan 0,25x sampai 4x |
| **Pustaka** | Gambar kecil, cuplikan bergerak, pencarian, daftar putar, dan lanjutkan menonton |
| **Teks film dan suara** | Pilih trek, muat berkas SRT atau ASS, dan geser waktunya kalau tidak pas |
| **Warna** | Kecerahan, kontras, saturasi, rona, gamma, dan preset. Bisa dibandingkan dengan aslinya |
| **Suara** | Equalizer 10 pita, penguat volume sampai 200%, perjelas dialog, dan samakan volume |
| **Dari jaringan** | HTTP, HLS, DASH, RTSP, RTMP, FTP, folder bersama Windows, dan perangkat DLNA |
| **Kontrol lanjutan** | Ulang A-B, maju per bingkai, penanda, simpan gambar, dan pintasan keyboard yang bisa diganti |

### Tampilan yang bisa Anda atur

Terang atau gelap, delapan tema siap pakai, warna aksen dan latar sendiri, sampai kebeningan kacanya.

<div align="center">

![Pengaturan tampilan ZLa dengan delapan tema](docs/images/settings.png)

</div>

## Memasang

Kebutuhan: Windows 10 (1809 atau lebih baru) atau Windows 11, 64-bit. RAM minimum yang ditargetkan 6 GB.

1. Buka [rilis terbaru](../../releases/latest) dan unduh `ZLa-…-windows-x64-installer.exe`.
2. Jalankan berkasnya dan ikuti langkahnya. Tidak perlu izin administrator.

Tidak ingin memasang? Unduh berkas `.zip`, buka isinya ke folder mana saja, lalu jalankan `zla.exe`.

<details>
<summary><b>Windows menampilkan "Windows protected your PC"?</b></summary>

<br>

Itu muncul karena ZLa belum punya sertifikat tanda tangan digital, yang harganya mahal. Kalau berkasnya memang dari halaman Releases ini, klik **More info**, lalu **Run anyway**. Untuk memastikan berkasnya utuh, cocokkan sidik jarinya dengan isi `SHA256SUMS.txt`:

```powershell
Get-FileHash .\ZLa-0.2.2-windows-x64-installer.exe
```

</details>

## Batasan versi ini

- ZLa masih tahap awal. Masih ada bug, dan animasinya belum selesai semua.
- Baru diuji di satu laptop dengan Windows 11 dan Intel UHD Graphics. Windows 10 dan kartu grafis lain belum diuji.
- Terjemahan Jepangnya belum diperiksa penutur asli.
- Tab AI hanya bertuliskan "Belum tersedia".

Menemukan masalah? [Laporkan di Issues](../../issues), sertakan versi Windows dan jenis videonya. Laporan dari laptop lain sangat membantu.

## Lisensi

ZLa gratis dipakai, untuk pribadi maupun kerja. Kodenya tidak dibuka untuk umum, dan ZLa tidak boleh dijual atau diubah. Ketentuan lengkapnya ada di [Lisensi ZLa](LICENSE). Versi 0.1.0 dan 0.2.0 tetap memakai GNU GPL versi 3.

ZLa ditulis dengan C++ dan dibuat dengan [mpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [Qt](https://www.qt.io), dan huruf [Inter](https://rsms.me/inter/). Daftar lengkapnya di [lisensi/PIHAK-KETIGA.txt](lisensi/PIHAK-KETIGA.txt). ZLa tidak berafiliasi dengan Apple dan tidak memakai logo atau aset Apple.
