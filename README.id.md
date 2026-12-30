<div align="center">

<img src="design/aset/ikon-aplikasi.png" width="112" alt="Ikon ZLa">

# ZLa

**Pemutar video untuk Windows yang ringan, dengan tampilan kaca bergaya macOS.**<br>
Gratis, tanpa iklan, tanpa akun, dan tidak mengirim data tontonan Anda.

[![Versi](https://img.shields.io/github/v/release/zeroo-crypto/ZLa?label=versi&color=0a6cf5)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0a6cf5)](#memasang)
[![Lisensi](https://img.shields.io/badge/lisensi-gratis%20dipakai-0a6cf5)](LICENSE)

### [Unduh ZLa untuk Windows](../../releases/latest)

[Panduan](docs/id/PANDUAN.md) · [Yang baru](CHANGELOG.md) · [Rencana](ROADMAP.md) · [Laporkan masalah](../../issues/new/choose) · [English](README.md)

![Pemutar ZLa dengan kontrol kaca dan teks film](docs/images/player.webp)

</div>

| RAM, 1080p60 | RAM, 4K30 | Terbuka dalam | Unduhan | Bahasa |
| :---: | :---: | :---: | :---: | :---: |
| **sekitar 220 MB** | **sekitar 310 MB** | **sekitar setengah detik** | **50 MB** | **3** |

<div align="center"><sub>Diukur di satu laptop dengan Intel UHD Graphics. <a href="#beban-di-laptop">Lihat semua angkanya</a>.</sub></div>

## Kenapa ZLa

- **Ringan.** Videonya diolah chip grafis, jadi 1080p60 hanya memakai kurang dari 6% prosesor di laptop penguji.
- **Videonya ikut Anda.** Kecilkan menjadi jendela mini di atas aplikasi lain, atau biarkan jalan di sudut selagi Anda membuka pustaka.
- **Videonya ditemukan sendiri.** Saat pertama dibuka, ZLa menawarkan folder berisi video. Hanya yang Anda centang yang ditambahkan, dan berkasnya tidak dipindah atau diubah.
- **Gambar dan suara diatur di satu panel.** Warna, equalizer 10 pita, potong, perbesar, dan putar ada di samping videonya, dan hasilnya langsung terlihat.
- **Privat.** Pustaka, riwayat, dan setelan hanya disimpan di laptop Anda. ZLa memakai jaringan hanya saat Anda membuka alamat atau perangkat jaringan.
- **Bisa diatur sesuai selera.** Terang atau gelap, delapan tema, warna sendiri, kebeningan kaca, bilah samping yang memantulkan video atau tembus ke desktop, dan pintasan keyboard.

## Lihat lebih dekat

### Pustaka

Gambar kecil, cuplikan bergerak, pencarian, dan urutan. Video yang terakhir Anda tonton menunggu di atas, tepat di detik Anda berhenti.

| Gelap | Terang |
| :---: | :---: |
| ![Pustaka mode gelap dengan Lanjutkan menonton di atas](docs/images/library-dark.webp) | ![Pustaka mode terang](docs/images/library-light.webp) |

### Kontrol dari kaca

Geser slidernya, dan kenopnya berubah menjadi lensa. Menu tumbuh dari tombol yang Anda klik. Kacanya membelokkan video di belakangnya, gambar demi gambar.

![Pratinjau: menggeser garis waktu dan volume, lalu membuka menu kecepatan](docs/images/preview-controls.webp)

Kebeningannya Anda atur sendiri, dari buram sampai hampir tembus pandang, di **Pengaturan > Tampilan**. Gambar di halaman ini memakai yang paling bening. ZLa yang baru dipasang sedikit lebih buram.

![Pratinjau: kaca berubah dari buram menjadi bening](docs/images/preview-glass.webp)

### Tetap menonton sambil mengerjakan hal lain

Klik tombol kembali, dan videonya meluncur ke sudut pustaka sambil tetap jalan. Satu klik membesarkannya lagi.

![Pratinjau: video pindah ke sudut pustaka, lalu besar lagi](docs/images/preview-browse.webp)

Atau tekan **I** untuk pemutar mini yang selalu di atas jendela lain, dan susun tontonan berikutnya di daftar putar.

| Pemutar mini | Daftar putar |
| :---: | :---: |
| ![Pemutar mini dengan tombolnya](docs/images/mini-player.webp) | ![Panel daftar putar di samping video](docs/images/playlist.webp) |

### Atur gambar dan suaranya

Mulai dari preset atau geser sendiri. Tahan **Bandingkan** untuk melihat warna aslinya.

![Pratinjau: mengubah saturasi dan kontras, lalu membandingkan dengan aslinya](docs/images/preview-color.webp)

| Suara | Bentuk gambar dan kontrol teliti |
| :---: | :---: |
| ![Panel suara dengan equalizer 10 pita](docs/images/sound.webp) | ![Panel video dengan potong, perbesar, putar, dan cermin](docs/images/picture-shape.webp) |

### Sesuaikan tampilannya

Pilih satu dari delapan tema, atau tentukan sendiri warna aksen, warna latar, dan kacanya.

![Pengaturan tampilan dengan delapan tema](docs/images/themes.webp)

<sub>Gambar di halaman ini memakai bahasa Inggris. Semua tulisannya juga tersedia dalam bahasa Indonesia.</sub>

## Beban di laptop

Diukur dengan berkas rilis 0.3.3 di satu laptop: Windows 11, Intel UHD Graphics, dekode perangkat keras menyala.

| Yang dikerjakan ZLa | RAM | Prosesor | Chip grafis |
| --- | ---: | ---: | ---: |
| Pustaka kosong | 137–139 MB | 0% | – |
| Pustaka berisi 12 video, diam | 165–216 MB | 0% | – |
| Memutar 1080p 60 fps, H.264 | 220 MB | 1,7% | 20,5% |
| Sama, dengan kontrol tampil | 220 MB | 2,9% | 27,2% |
| Memutar 4K 30 fps, H.265 | 304 MB | 1,3% | 18,9% |
| Sama, dengan kontrol tampil | 304 MB | 3,6% | 31,3% |

- **Kelancaran:** dalam uji kami, 1080p60 berjalan 58 sampai 60 gambar per detik, juga saat panel atau Pengaturan terbuka.
- **Waktu buka:** jendelanya muncul dalam 0,4 sampai 0,7 detik.
- **Ukuran:** unduhan installer 50 MB, dan 164 MB setelah terpasang.
- **Yang lebih berat:** mencerminkan video membuat chip grafis bekerja dua kali lipat, 44% untuk 1080p60 (diukur di 0.3.0).

Angka RAM adalah memori yang dipakai ZLa sendiri (*private memory*). Angka Pustaka yang lebih tinggi adalah saat spanduk "Lanjutkan menonton" tampil. Kalau ZLa didiamkan tanpa video, RAM yang tidak dipakai diserahkan ke Windows, sehingga Task Manager menampilkan angka yang jauh lebih kecil. Hasil di laptop Anda bisa berbeda, tergantung perangkat dan videonya.

## Semua yang bisa dilakukan

| Bagian | Isinya |
| --- | --- |
| **Format** | MP4, MKV, AVI, MOV, WebM, dan lainnya. H.264, H.265, VP9, dan AV1, dengan dekode perangkat keras |
| **Memutar** | Kecepatan 0,25x sampai 4x, empat jarak lompat, bab, lompat ke waktu, dan lanjut dari tempat Anda berhenti |
| **Kontrol teliti** | Ulang A-B, maju per bingkai, penanda, dan simpan gambar |
| **Folder dan lagu** | Memutar folder atau subfolder dari bilah samping atau File Explorer. Berkas lagu (MP3, M4A, FLAC, WAV, dan lainnya) juga bisa diputar |
| **Pemutar mini** | Jendela kecil di atas aplikasi lain, atau video di sudut pustaka |
| **Pustaka** | Gambar kecil, cuplikan bergerak, pencarian, dan urutan. Video baru di folder Anda muncul sendiri |
| **Daftar putar** | Beberapa daftar bernama, acak, ulangi semua, pencarian, dan berkas M3U, M3U8, serta XSPF |
| **Gambar** | Kecerahan, kontras, saturasi, rona, gamma, dan preset. Potong, perbesar, putar, cermin, rasio, dan hilangkan garis bergerigi |
| **Jendela** | Mengikuti bentuk videonya, juga untuk video tegak dari ponsel |
| **Suara** | Equalizer 10 pita, penguat volume sampai 200%, perjelas dialog, dan samakan volume |
| **Teks film dan suara** | Pilih trek, muat berkas SRT atau ASS, geser waktunya, dan pindahkan atau ubah ukuran tulisannya |
| **Dari jaringan** | HTTP, HLS, DASH, RTSP, RTMP, FTP, folder bersama Windows, dan perangkat DLNA |
| **Windows** | Video dari File Explorer dibuka di ZLa yang sudah terbuka, dan tombol media di keyboard atau headset ikut berfungsi |
| **Bahasa** | Inggris, Indonesia, dan Jepang, diganti tanpa membuka ulang |

### Pintasan untuk memulai

| Tombol | Gunanya | Tombol | Gunanya |
| --- | --- | --- | --- |
| **Spasi** | Putar atau jeda | **I** | Pemutar mini |
| **← →** | Mundur dan maju | **F** | Layar penuh |
| **↑ ↓** | Volume | **S** | Simpan gambar |
| **[ ]** | Lebih lambat dan lebih cepat | **Ctrl+G** | Lompat ke waktu |

Daftar lengkapnya ada di [panduan](docs/id/PANDUAN.md).

## Memasang

Kebutuhan: Windows 10 (1809 atau lebih baru) atau Windows 11, 64-bit. RAM minimum yang ditargetkan 6 GB.

1. Buka [rilis terbaru](../../releases/latest) dan unduh `ZLa-…-windows-x64-installer.exe`.
2. Jalankan berkasnya dan ikuti langkahnya. Tidak perlu izin administrator.

**Sudah punya ZLa?** Tutup ZLa, lalu jalankan installer yang baru. Pustaka, riwayat, dan setelan Anda tetap ada.

<details>
<summary><b>Windows menampilkan "Windows protected your PC"?</b></summary>

<br>

Itu muncul karena ZLa belum punya sertifikat tanda tangan digital, yang harus dibeli. Kalau berkasnya memang dari halaman Releases ini, pastikan dulu berkasnya utuh. Perintah ini menampilkan sidik jarinya, yang harus sama dengan `sha256` di samping berkas itu di halaman Releases:

```powershell
Get-FileHash .\ZLa-*-installer.exe
```

Kalau sama, klik **More info**, lalu **Run anyway**.

</details>

## Yang perlu diketahui

- ZLa masih versi awal, jadi mungkin masih ada bug.
- Baru diuji di satu laptop. Windows 10 dan kartu grafis AMD atau NVIDIA belum diuji.
- YouTube dan situs streaming lain tidak didukung. **Buka alamat** memerlukan tautan yang langsung menuju videonya.
- Tab AI hanya bertuliskan "Belum tersedia". Tidak ada kode AI di dalamnya.
- Terjemahan Jepangnya belum diperiksa penutur asli.

Laporan dari laptop lain sangat membantu. [Laporkan di Issues](../../issues/new/choose), sertakan versi Windows dan jenis videonya.

## Lisensi

ZLa gratis dipakai, untuk pribadi maupun kerja. Kodenya tidak dibuka untuk umum, dan ZLa tidak boleh dijual atau diubah. Ketentuan lengkapnya ada di [Lisensi ZLa](LICENSE). Versi 0.1.0 dan 0.2.0 tetap memakai GNU GPL versi 3.

ZLa ditulis dengan C++ dan dibuat dengan [mpv](https://mpv.io), [FFmpeg](https://ffmpeg.org), [Qt](https://www.qt.io), dan huruf [Inter](https://rsms.me/inter/). Daftar lengkapnya di [lisensi/PIHAK-KETIGA.txt](lisensi/PIHAK-KETIGA.txt). ZLa tidak berafiliasi dengan Apple dan tidak memakai logo atau aset Apple.
