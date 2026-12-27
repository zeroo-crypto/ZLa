# Panduan ZLa

[English](../USER_GUIDE.md)

Panduan ini memakai label bahasa Indonesia.

## Mengganti bahasa

Mulai versi 0.2.0, ZLa berbahasa Inggris dari awal. Untuk menggantinya, buka **Settings > General > Language**, lalu pilih **Indonesia**. Tampilannya langsung berganti. Pilihannya: Inggris, Indonesia, dan Jepang.

Bahasa juga ditanyakan di installer dan di kotak sambutan saat ZLa pertama kali dibuka.

## Membuka video

- Seret video ke jendela ZLa, atau tekan **Ctrl+O**.
- Dari File Explorer: klik kanan videonya, **Buka dengan**, lalu **ZLa**.
- Dari internet atau folder jaringan: tekan **Ctrl+L** dan tempel alamatnya.
- Dari TV box, NAS, atau komputer lain (DLNA): tombol **+** di pustaka, lalu **Perangkat jaringan…**.

### Menjadikan ZLa pemutar bawaan

Buka **Pengaturan > Umum > Pemutar bawaan > Pilih…**. Jendela Pengaturan Windows terbuka. Di sana pilih ZLa untuk jenis video yang Anda mau. Windows memang mengharuskan langkah ini dilakukan sendiri oleh pengguna.

## Pustaka

**Pertama kali dibuka**, ZLa menawarkan folder Video, Unduhan, dan Dokumen. Centang yang diinginkan, lalu tekan **Mulai**. Centang juga **Cari juga di tempat lain** kalau videonya tersebar. ZLa akan menampilkan daftar folder yang ketemu, dan hanya yang dicentang yang masuk pustaka. Tekan **Lewati** kalau tidak ingin.

Kotak ini bisa dibuka lagi lewat **+**, lalu **Cari folder otomatis…**. Untuk memilih satu folder sendiri:

1. Tekan **+**, lalu **Tambah folder…**.
2. Videonya muncul dengan gambar dan durasinya. Gambarnya dibuat sedikit demi sedikit di latar belakang.

Video baru di folder itu muncul sendiri. Menghapus video dari pustaka tidak menghapus berkasnya.

- **Lanjutkan menonton**: video dibuka lagi di posisi terakhir.
- **Cari dan urutkan**: menurut nama, tanggal, ukuran, atau durasi.
- **Cuplikan bergerak**: arahkan kursor ke gambar videonya.
- **Klik kanan** sebuah video untuk menambahkannya ke daftar putar, menandainya sudah ditonton, atau membuka lokasinya.

## Tombol di pemutar

- **Segitiga ganda**: video sebelumnya dan berikutnya. Urutannya mengikuti daftar putar, pustaka, atau folder videonya. Kalau videonya sudah berjalan lebih dari 3 detik, tombol "sebelumnya" kembali ke awal video dulu.
- **Panah melingkar berangka**: mundur dan maju beberapa detik. Jumlah detiknya diatur di **Pengaturan > Pemutaran**. Di jendela yang sempit tombol ini tidak ditampilkan, tetapi panah di keyboard tetap bekerja.
- **Waktu di kanan**: klik untuk berganti antara sisa waktu dan panjang video.

## Mengganti tampilan

Buka **Pengaturan > Tampilan**. Pilih salah satu tema siap pakai, atau atur sendiri warna aksen (warna tombol dan pilihan), warna latar, dan kebeningan kacanya. Untuk kembali ke awal: **Pengaturan > Umum > Kembalikan semua setelan**.

## Pintasan keyboard

| Tombol | Guna |
| --- | --- |
| Spasi | Putar atau jeda |
| ← dan → | Mundur dan maju |
| ↑ dan ↓ | Volume |
| M | Bisukan |
| F | Layar penuh |
| Koma dan Titik | Bingkai sebelumnya dan berikutnya |
| R | Ulang A-B: tekan di awal bagian, lalu tekan lagi di akhirnya |
| S | Simpan gambar |
| B | Tambah penanda |
| N dan P | Video berikutnya dan sebelumnya |
| [ dan ] | Perlambat dan percepat |
| = | Kecepatan normal |
| V | Teks film hidup atau mati |
| A | Ganti trek suara |
| Ctrl+O | Buka video |
| Ctrl+L | Buka alamat |
| Ctrl+Koma | Pengaturan |

Tombol tanpa Ctrl bisa diganti di **Pengaturan > Pintasan**.

## Teks film dan suara

Tombol **Teks film dan suara** di bilah kontrol berisi pilihan trek, **Muat berkas…** untuk SRT atau ASS, dan pengatur jeda kalau teks atau suaranya tidak pas. Berkas teks film juga bisa diseret ke atas video.

## Warna dan suara

Tombol **Warna, suara, dan video** membuka panel di kanan.

- **Warna**: preset dan penggeser. Tahan **Bandingkan** untuk melihat warna aslinya.
- **Suara**: equalizer, penguat volume, perjelas dialog, dan samakan volume.

Hati-hati saat menguatkan volume dengan headphone.

## Membuka lewat baris perintah

```powershell
zla.exe "D:\Video\Liburan.mp4"
zla.exe https://contoh.id/video.mp4
```

## Data yang disimpan

Setelan, pustaka, dan riwayat hanya disimpan di laptop Anda, di folder `%LOCALAPPDATA%\ZLa`. Riwayat bisa dimatikan atau dihapus di **Pengaturan > Privasi**. Saat ZLa dicopot, Anda ditanya apakah data ini ikut dihapus.

## Kalau ada masalah

| Masalah | Coba |
| --- | --- |
| Video patah-patah atau gambarnya rusak | Ubah **Pengaturan > Pemutaran > Dekode perangkat keras**, dan perbarui driver kartu grafis |
| Tampilan terasa berat | Matikan efek kaca di **Pengaturan > Tampilan** |
| Video dari folder jaringan tidak terbuka | Buka dulu foldernya di File Explorer sampai isinya terlihat |
| ZLa tidak ada di "Buka dengan" | Pasang lewat installernya, bukan ZIP |
