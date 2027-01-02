# Catatan Perubahan VicPilem

## 1.4.15 — Setelan dan kontrol pemutar

- Android dan Android TV: Setelan dibagi menjadi enam kelompok, dengan Tampilan dan Tema warna di bagian pertama.
- Ponsel: tombol kembali di kiri atas, pilihan episode di kanan bawah, serta putar/jeda dan lompat 10 detik di tengah video.

[Catatan rilis Android 1.4.15](RELEASE-NOTES-1.4.15.md). Windows tetap di 1.4.13.

## 1.4.14 — Android dan Android TV

- Pemutar mencoba kembali episode yang sama jika koneksi gagal saat mencari sumber video.
- Permintaan yang dibatalkan melepas koneksi. Pencarian DNS untuk alamat yang sama bisa dipakai bersama.
- Uji DNS berjalan terpisah dari pemuatan katalog.

[Petunjuk pembaruan Android 1.4.14](RELEASE-NOTES-1.4.14.md). Windows tetap di 1.4.13.

## 1.4.13 — Perbaikan stabilitas dan data

- Memperbaiki riwayat dan favorit lintas pilihan suara, serta antrean dan penyimpanan unduhan.
- Memperbaiki filter keluarga, perlindungan PIN dan kontrol pemutar offline.
- Meningkatkan pemulihan koneksi serta pemuatan katalog.

Lihat [catatan rilis 1.4.13](RELEASE-NOTES-1.4.13.md) untuk petunjuk pembaruan.

## 1.4.12 — Layar Android TV dan pembaruan Windows

- Mulai versi ini, tombol **Unduh Setup (.exe)** mengambil pemasang Windows untuk kedua edisi. Pilih **Pasang pembaruan** untuk menjalankannya setelah ukuran dan SHA-256 diverifikasi.
- Saat dibuka melalui tombol tersebut, Setup memperbarui edisi portabel di folder yang sama dan mempertahankan `Data`.
- **Android dan Android TV:** layar tetap menyala saat video diputar atau buffering, sehingga screensaver tidak mengganggu tontonan. Pengaturan layar tetap menyala tetap dihormati.

Lihat [catatan rilis 1.4.12](RELEASE-NOTES-1.4.12.md) untuk petunjuk bagi pengguna versi lama.

## 1.4.11 — Pemutaran Full HD dan pemulihan koneksi

- **Semua perangkat:** batas bawaan 1080p, pemeriksaan resolusi dari halaman detail, dan pemulihan saat aliran video terputus. Setelan kualitas yang sudah dipilih tetap berlaku.
- **Windows:** perbaikan koneksi melalui DNS pilihan dan pemuatan kategori 18+, termasuk judul Filipina. Kategori pilihan platform dan tombol Bagikan juga tersedia.

Lihat [catatan rilis 1.4.11](RELEASE-NOTES-1.4.11.md) untuk rincian dan petunjuk pembaruan.

## 1.4.5 — Pembaruan online Android dan Windows

### Ditambahkan

- Tombol **Cek versi & pembaruan** pada Setelan Android, Android TV, dan Windows.
- Pemeriksaan versi saat aplikasi dibuka, dengan jalur manual untuk memeriksa kembali.
- Dialog pembaruan berisi versi terpasang, versi baru, dan catatan perubahan.
- Pengunduhan paket resmi GitHub Releases dengan pemeriksaan ukuran serta SHA-256.
- Alur pemasangan dengan persetujuan pengguna, bukan instalasi diam-diam.
- Manifest pembaruan terpisah untuk Android dan Windows dalam satu repositori.
- Dokumentasi rilis serta checksum paket yang dapat diperiksa pengguna.

### Dipertahankan

- Nomor versi Android dan Windows seragam; Android memakai kode versi yang meningkat.
- Identitas paket dan kunci tanda tangan Android dipertahankan untuk pemasangan di atas versi lama.
- Data Pustaka, Riwayat, Setelan, dan PIN tidak dimasukkan ke paket rilis.
- Fitur PIN opsional, filter Beranda, pilihan tema, serta kontrol pemutar tetap tersedia.

Lihat [catatan rilis lengkap](RELEASE-NOTES-1.4.5.md) untuk alur pemasangan, keamanan, dan batasan.

## 1.4.4 — PIN opsional dan perbaikan tampilan

Versi ini telah disiapkan sebelum publikasi repositori GitHub; belum memiliki updater online.

### Android / Android TV

- PIN Mode Dewasa 4–6 digit bersifat opsional dan nonaktif secara bawaan.
- Mengaktifkan Konten 18+ tidak memaksa pengguna membuat PIN.
- Saat PIN aktif, area serta pemutaran dewasa dikunci kembali setelah aplikasi ditinggalkan.
- Banner Beranda diperbaiki agar gambar kanan dan gradasi tidak meninggalkan strip kosong.
- Beranda tetap menyaring judul dewasa.

### Windows

- Versi diselaraskan menjadi 1.4.4.
- PIN opsional serta penguncian area dewasa diterapkan pada edisi PC.
- Filter Beranda diperluas; keterbacaan tombol **Lihat semua** diperbaiki.
- Pilihan DNS ditambahkan, dengan label sistem operasi **Sistem**, bukan **Sistem Android**.

**Catatan DNS Windows:** menyimpan pilihan/probe DNS tidak sama dengan menerapkan resolver tersebut ke seluruh koneksi aplikasi. Tidak ada klaim bahwa DNS Windows berubah pada tingkat sistem.
