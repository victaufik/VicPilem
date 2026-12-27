# VicPilem 1.4.5 — Pembaruan online Android & Windows

**Status: draf. Paket, hasil pengujian, dan checksum akhir belum dipublikasikan.**

Rilis ini menambahkan jalur pembaruan aplikasi melalui repositori resmi **victaufik/VicPilem**, dengan nomor versi yang seragam untuk Android dan Windows.

## Fitur baru

### 1. Cek versi dari dalam aplikasi

- Buka **Setelan → Cek versi & pembaruan** untuk memeriksa rilis yang tersedia.
- Aplikasi membandingkan versi terpasang dengan manifest pembaruan.
- Versi sama atau lebih lama tidak ditawarkan sebagai pembaruan.
- Pemeriksaan juga dilakukan saat aplikasi dibuka; kegagalan jaringan tidak menghalangi penggunaan aplikasi.
- Pemeriksaan tidak mengunduh atau memasang paket tanpa persetujuan.

### 2. Catatan perubahan sebelum mengunduh

Dialog pembaruan menampilkan versi terpasang, versi yang tersedia, dan catatan rilis. Pengguna dapat membaca perubahan terlebih dahulu, lalu memilih mengunduh atau menundanya.

### 3. Pengunduhan dan pemeriksaan berkas

- Paket diambil melalui HTTPS dari GitHub Releases repositori resmi.
- Ukuran unduhan serta SHA-256 harus cocok dengan manifest.
- Paket yang tidak cocok tidak diteruskan ke pemasangan.
- Unduhan aplikasi dipisahkan dari unduhan film dan dari data Pustaka/Riwayat.
- Token GitHub tidak diperlukan dan tidak ditanam dalam aplikasi.

### 4. Pemasangan Android dan Android TV

- Setelah unduhan terverifikasi, pengguna memilih **Pasang pembaruan**.
- Jika diperlukan, Android meminta izin pemasangan aplikasi dari sumber ini.
- Konfirmasi terakhir tetap dilakukan melalui pemasang Android.
- Paket APK harus memiliki identitas serta tanda tangan yang sesuai dengan aplikasi terpasang.
- Tidak ada pemasangan diam-diam, akses root, atau penghapusan data.

### 5. Pemasangan Windows

- Edisi terpasang menggunakan paket **Setup** resmi. Pengguna menyetujui pembukaan pemasang dan mengikuti petunjuknya.
- Edisi portabel menggunakan **ZIP portabel**. Seluruh folder aplikasi diperlukan; berkas `VicPilem.exe` tidak digunakan sendirian.
- Folder `Data` portabel harus dipertahankan saat mengganti berkas aplikasi.
- Pemeriksaan versi tidak menjalankan program yang diunduh secara otomatis.

## Yang tetap dipertahankan dari 1.4.4

- **PIN Mode Dewasa opsional:** mengaktifkan Konten 18+ tidak memaksa membuat PIN.
- **Penguncian sesi dewasa:** berlaku bila PIN diaktifkan.
- **Beranda tersaring** dan perbaikan banner Android.
- **Tema dan Setelan pengguna** tidak diatur ulang oleh pembaruan.
- **Label DNS Windows “Sistem”**, bukan “Sistem Android”.

Catatan: DNS Windows yang hanya menyimpan pilihan/probe tidak diklaim mengubah resolver sistem atau seluruh koneksi aplikasi.

## Paket yang dipilih

| Paket | Kegunaan |
| --- | --- |
| `VicPilem-v1.4.5.apk` | Android / Android TV |
| `VicPilem-Setup-1.4.5.exe` | Windows 10/11 64-bit terpasang |
| `VicPilem-1.4.5-portable.zip` | Windows portabel |
| `SHA256SUMS.txt` | Checksum ketiga paket |

## Cara memperbarui tanpa kehilangan data

### Dari Android 1.4.4 atau lebih lama

1. Unduh APK 1.4.5 dari halaman Releases resmi.
2. Pasang di atas aplikasi lama; **jangan mencopot aplikasi terlebih dahulu**.
3. Buka Setelan untuk menemukan tombol cek pembaruan.
4. Rilis berikutnya dapat diperiksa dari tombol tersebut.

### Dari Windows 1.4.4 atau lebih lama

1. Tutup VicPilem yang sedang berjalan.
2. Jalankan Setup baru untuk edisi terpasang.
3. Untuk edisi portabel, cadangkan `Data`, ekstrak ZIP lengkap, lalu pertahankan data lama saat memperbarui folder aplikasi.
4. Buka aplikasi yang sudah diperbarui, bukan salinan lama dari folder lain.

**Penting:** versi lama yang belum memiliki updater harus diperbarui manual satu kali. Membuka kembali aplikasi lama tidak menambahkan fitur baru.

## Privasi dan batasan

- Data tontonan, Setelan, dan PIN tidak diunggah ke GitHub serta tidak disertakan dalam paket rilis.
- Pemeriksaan pembaruan memerlukan internet dan akses ke GitHub. Jika tidak tersedia, coba kembali nanti.
- SHA-256 memeriksa kecocokan unduhan; gunakan hanya repositori resmi dan konfirmasi pemasangan sistem.
- Ketersediaan film serta subtitle bergantung pada penyedia sumber, bukan mekanisme pembaruan aplikasi.
- Hasil pengujian akhir akan dicatat setelah build dan verifikasi selesai; draf ini bukan klaim lulus uji perangkat.

Rilis resmi: https://github.com/victaufik/VicPilem/releases/tag/v1.4.5
