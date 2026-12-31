# VicPilem

**Nonton Seme-mele · buatan by Victaufik Studio**

Aplikasi untuk Android, Android TV, dan Windows 64-bit.

## Unduh aplikasi

Buka **[rilis Windows 1.4.12](https://github.com/victaufik/VicPilem/releases/tag/v1.4.12)** atau **[rilis Android 1.4.11](https://github.com/victaufik/VicPilem/releases/tag/v1.4.11)**, lalu pilih paket sesuai perangkat:

| Perangkat | Paket | Cara memakai |
| --- | --- | --- |
| Android / Android TV | `VicPilem-v<versi>.apk` | Pasang APK dan konfirmasikan pemasangan di perangkat. |
| Windows 10/11 64-bit | `VicPilem-Setup-<versi>.exe` | Jalankan pemasang; Java dan pemutar sudah disertakan. |
| Windows portabel | `VicPilem-<versi>-portable.zip` | Ekstrak seluruh ZIP, lalu buka `VicPilem.exe`. |

Jangan memasang file dari komentar, pesan pribadi, atau tautan yang mengatasnamakan proyek ini. Paket resmi berada pada halaman **Releases** repositori `victaufik/VicPilem`.

## Pembaruan dari dalam aplikasi

Mulai versi **1.4.5**, kedua aplikasi menyediakan **Setelan → Cek versi & pembaruan**.

1. Periksa versi terbaru dan baca catatan perubahannya.
2. Di Windows 1.4.12 atau lebih baru, pilih **Unduh Setup (.exe)**. Di Android, pilih **Unduh**.
3. Aplikasi memeriksa ukuran dan SHA-256 paket sebelum menawarkan pemasangan.
4. Di Windows, pilih **Pasang pembaruan** dan ikuti petunjuk Setup. Mulai 1.4.12, tombol ini juga membuka Setup untuk memperbarui edisi portabel langsung di foldernya. Android tetap memakai konfirmasi pemasang sistem.

Pemeriksaan otomatis tidak memasang pembaruan tanpa persetujuan Anda. Jika koneksi gagal, aplikasi tetap dapat dipakai seperti biasa.

**Pengguna versi 1.4.4 atau lebih lama:** pasang versi yang mendukung updater secara manual terlebih dahulu. Fitur baru tidak muncul hanya dengan membuka kembali aplikasi lama.

## Menjaga data saat memperbarui

- **Android:** pasang di atas aplikasi lama, tanpa mencopotnya. Paket dan tanda tangan harus sama agar Riwayat, Pustaka, dan Setelan tetap tersimpan.
- **Windows terpasang:** tutup aplikasi sebelum melanjutkan Setup. Data tersimpan terpisah di `%LOCALAPPDATA%\VicPilem`, bukan di folder program.
- **Windows portabel:** simpan cadangan folder `Data`. Edisi 1.4.11 atau lebih lama masih mengambil ZIP. Untuk tetap memakai profil portabel, perbarui sekali dengan ZIP sambil mempertahankan `Data`. Setelah itu gunakan **Pasang pembaruan** dari aplikasi. Menjalankan Setup sendiri dari File Explorer membuat instalasi biasa dengan profil terpisah.
- Jangan membagikan folder data pribadi atau berkas PIN Anda. Bagikan APK, Setup, atau ZIP asli dari Releases.

## Catatan perubahan dan verifikasi

- [Catatan perubahan](CHANGELOG.md)
- [Catatan rilis Windows 1.4.12](RELEASE-NOTES-1.4.12.md)
- [Catatan rilis Android 1.4.11](RELEASE-NOTES-1.4.11.md)
- Setiap rilis menyertakan `SHA256SUMS.txt` untuk paket yang diterbitkan.

Contoh pemeriksaan berkas di PowerShell:

```powershell
Get-FileHash .\VicPilem-Setup-1.4.12.exe -Algorithm SHA256
```

Cocokkan hasilnya dengan berkas checksum pada rilis yang sama.

## Tentang repositori ini

Repositori ini khusus untuk **distribusi rilis**, dokumentasi, dan manifest pembaruan. Kode sumber aplikasi, kunci tanda tangan, token, serta data pengguna tidak diunggah di sini.

Alamat manifest publik:

- [Android](https://raw.githubusercontent.com/victaufik/VicPilem/main/updates/vicpilem-android.json)
- [Windows](https://raw.githubusercontent.com/victaufik/VicPilem/main/updates/vicpilem-windows.json)

Ketersediaan katalog, video, serta subtitle mengikuti penyedia sumber. Pembaruan aplikasi tidak menjamin setiap judul selalu tersedia.
