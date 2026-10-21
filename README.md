# StudioZea: download untuk Windows

**StudioZea** adalah aplikasi Windows untuk prepress cetak kaos DTF: hapus background, ukuran
cetak & DPI, halftone (LPI, sudut, bentuk titik), tekstur vintage, penghapus, export banyak
sekaligus, dan gang sheet. Hasilnya PNG siap cetak.

## Download

👉 **[Download versi terbaru](https://github.com/yopish04/studiozea-update/releases/latest)**

Di halaman itu, pilih salah satu file:

| File | Untuk |
|---|---|
| `StudioZea_x.y.z_x64-setup.exe` | **installer (disarankan)** |
| `StudioZea_x.y.z_x64_en-US.msi` | installer MSI (untuk pemasangan lewat IT/kantor) |

Butuh Windows 10/11 (64-bit). WebView2 sudah ada di Windows 10/11 terbaru; kalau belum,
installer memasangnya sendiri.

## Memasang

1. Jalankan `StudioZea_x.y.z_x64-setup.exe`.
2. Kalau muncul **"Windows protected your PC"**, klik **More info → Run anyway**.
   (Installer belum memakai sertifikat code-signing Windows; file update tetap
   ditandatangani dan dicek oleh aplikasi.)
3. Buka **StudioZea** dari menu Start.

## Update

Cukup sekali download. Saat dibuka, StudioZea mengecek sendiri apakah ada versi baru. Kalau
ada, muncul bar **"Versi x.y.z tersedia… [Update sekarang] [Nanti]"**. Klik *Update sekarang*:
file diunduh, tanda tangannya dicek, dipasang, lalu aplikasi terbuka lagi. Pengaturan,
preset dan proyek tidak hilang. Bisa juga dicek kapan saja lewat **Cek update** di kartu
paling atas.

---

Repo ini hanya berisi file rilis (installer + `latest.json` untuk update otomatis).
Rilis dibuat otomatis oleh GitHub Actions dari kode StudioZea.
