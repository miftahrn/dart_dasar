# Checklist Screenshot Aplikasi & Basis Data

Jalankan XAMPP (Apache + MySQL), siapkan minimal 1 akun Admin, 1–2 akun Pelanggan, serta 3–4 data pengiriman dengan variasi status (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`) dan riwayat perjalanan. Ambil tangkapan layar penuh jendela browser, simpan sebagai `S01.png` sampai `S22.png`.

| Kode | Halaman / Kondisi yang Diambil | Alamat URL / Lokasi | Ditempel pada Bagian |
|------|-------------------------------|---------------------|----------------------|
| **S01** | Halaman Utama Publik | `http://localhost/tracking-resi/index.php` | Desain UI (D) & User Manual (2) |
| **S02** | Hasil Pelacakan Resi Valid + Timeline | `tracking.php` (submit resi valid) | User Manual (3.1) & Uji Coba (F) |
| **S03** | Hasil Pelacakan Resi Tidak Ditemukan | `tracking.php` (submit resi acak) | User Manual (3.1) & Uji Coba (F) |
| **S04** | Formulir Registrasi Pelanggan | `http://localhost/tracking-resi/auth/registrasi_pelanggan.php` | User Manual (4.1) & Uji Coba (F) |
| **S05** | Halaman Login Pelanggan | `http://localhost/tracking-resi/auth/login_pelanggan.php` | User Manual (4.2) |
| **S06** | Dashboard Pelanggan (terdapat paket tertaut) | `http://localhost/tracking-resi/pelanggan/dashboard.php` | User Manual (4.3) |
| **S07** | Halaman Lacak Resi Pelanggan | `http://localhost/tracking-resi/pelanggan/lacak.php` | User Manual (4.4) |
| **S08** | Detail Pengiriman & Timeline Pelanggan | `http://localhost/tracking-resi/pelanggan/detail_pengiriman.php?id=1` | User Manual (4.5) |
| **S09** | Halaman Login Admin | `http://localhost/tracking-resi/auth/login.php` | User Manual (5.1) |
| **S10** | Dashboard Admin (4 metrik + 5 terbaru) | `http://localhost/tracking-resi/admin/dashboard.php` | User Manual (5.2) |
| **S11** | Daftar Pengiriman Admin | `http://localhost/tracking-resi/admin/pengiriman.php` | User Manual (5.3) |
| **S12** | Form Tambah Pengiriman + Alert Nomor Resi | `http://localhost/tracking-resi/admin/tambah_pengiriman.php` | User Manual (5.4) |
| **S13** | Form Edit Pengiriman | `http://localhost/tracking-resi/admin/edit_pengiriman.php?id=1` | User Manual (5.5) |
| **S14** | Detail Pengiriman & Timeline Admin | `http://localhost/tracking-resi/admin/detail_pengiriman.php?id=1` | User Manual (5.6) |
| **S15** | Form Update Status + Notifikasi Sukses | `http://localhost/tracking-resi/admin/update_status.php` | User Manual (5.7) |
| **S16** | Daftar Pelanggan + Hasil Pencarian | `http://localhost/tracking-resi/admin/pelanggan.php` | User Manual (5.8) |
| **S17** | Detail Pelanggan & Paket Tertaut | `http://localhost/tracking-resi/admin/detail_pelanggan.php?id=...` | User Manual (5.8) |
| **S18** | Halaman Laporan Pengiriman | `http://localhost/tracking-resi/admin/laporan.php` | User Manual (5.9) |
| **S19** | phpMyAdmin: Struktur 3 Tabel (`users`, `pengiriman`, `riwayat_pengiriman`) | `http://localhost/phpmyadmin` → `db_tracking_resi` | Desain DB (D) & Implementasi (E) |
| **S20** | phpMyAdmin: Tampilan Relasi / Designer | `http://localhost/phpmyadmin` → **Designer** | Desain DB (D) |
| **S21** | Bukti Pengujian Keamanan & Validasi (error CSRF / XSS / akses ditolak) | Aplikasi lokal | Uji Coba (F.3) |
| **S22** | Bukti Pengujian Tombol Hapus (`TC26`) | `admin/pengiriman.php` → klik Hapus | Uji Coba (F.2 & F.5) |

> **Tips:** Gunakan data nama, alamat, dan nomor telepon simulasi (bukan data pribadi asli) agar aman saat laporan dibagikan atau dipresentasikan.
