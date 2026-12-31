# VicPilem

**Nonton Seme-mele · buatan by Victaufik Studio**

Aplikasi untuk Android, Android TV, dan Windows 64-bit.

## Unduh aplikasi

Buka **[rilis terbaru](https://github.com/victaufik/VicPilem/releases/latest)**, baca catatan perubahan, lalu pilih paket sesuai perangkat:

| Perangkat | Paket | Cara memakai |
| --- | --- | --- |
| Android / Android TV | `VicPilem-v<versi>.apk` | Pasang APK dan konfirmasikan pemasangan di perangkat. |
| Windows 10/11 64-bit | `VicPilem-Setup-<versi>.exe` | Jalankan pemasang; Java dan pemutar sudah disertakan. |
| Windows portabel | `VicPilem-<versi>-portable.zip` | Ekstrak seluruh ZIP, lalu buka `VicPilem.exe`. |

Jangan memasang file dari komentar, pesan pribadi, atau tautan yang mengatasnamakan proyek ini. Paket resmi berada pada halaman **Releases** repositori `victaufik/VicPilem`.

## Pembaruan dari dalam aplikasi

Mulai versi **1.4.5**, kedua aplikasi menyediakan **Setelan → Cek versi & pembaruan**.

1. Periksa versi terbaru dan baca catatan perubahannya.
2. Pilih **Unduh** untuk mengambil paket resmi dari GitHub Releases.
3. Aplikasi memeriksa ukuran dan SHA-256 paket sebelum menawarkan pemasangan.
4. Konfirmasikan pemasangan. Android tetap memakai konfirmasi pemasang sistem; Windows terpasang memakai Setup. Edisi portabel memberi petunjuk pembaruan folder aplikasi.

Pemeriksaan otomatis tidak memasang pembaruan tanpa persetujuan Anda. Jika koneksi gagal, aplikasi tetap dapat dipakai seperti biasa.

**Pengguna versi 1.4.4 atau lebih lama:** pasang versi yang mendukung updater secara manual terlebih dahulu. Fitur baru tidak muncul hanya dengan membuka kembali aplikasi lama.

## Menjaga data saat memperbarui

- **Android:** pasang di atas aplikasi lama, tanpa mencopotnya. Paket dan tanda tangan harus sama agar Riwayat, Pustaka, dan Setelan tetap tersimpan.
- **Windows terpasang:** tutup aplikasi sebelum melanjutkan Setup. Data tersimpan terpisah di `%LOCALAPPDATA%\VicPilem`, bukan di folder program.
- **Windows portabel:** simpan cadangan folder `Data`. Saat memperbarui, pertahankan `Data` dan jangan menggantinya dengan folder kosong.
- Jangan membagikan folder data pribadi atau berkas PIN Anda. Bagikan APK, Setup, atau ZIP asli dari Releases.

## Catatan perubahan dan verifikasi

- [Catatan perubahan](CHANGELOG.md)
- [Catatan rilis 1.4.11](RELEASE-NOTES-1.4.11.md)
- Setiap rilis menyertakan `SHA256SUMS.txt` untuk tiga paket aplikasinya.

Contoh pemeriksaan berkas di PowerShell:

```powershell
Get-FileHash .\VicPilem-Setup-1.4.11.exe -Algorithm SHA256
```

Cocokkan hasilnya dengan berkas checksum pada rilis yang sama.

## Tentang repositori ini

Repositori ini khusus untuk **distribusi rilis**, dokumentasi, dan manifest pembaruan. Kode sumber aplikasi, kunci tanda tangan, token, serta data pengguna tidak diunggah di sini.

Alamat manifest publik:

- [Android](https://raw.githubusercontent.com/victaufik/VicPilem/main/updates/vicpilem-android.json)
- [Windows](https://raw.githubusercontent.com/victaufik/VicPilem/main/updates/vicpilem-windows.json)

Ketersediaan katalog, video, serta subtitle mengikuti penyedia sumber. Pembaruan aplikasi tidak menjamin setiap judul selalu tersedia.
