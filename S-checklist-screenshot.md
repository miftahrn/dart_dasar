# Checklist Screenshot Aplikasi

Jalankan XAMPP (Apache + MySQL), pastikan ada akun admin & minimal 1 akun pelanggan serta 2–3 paket dengan riwayat. Ambil screenshot seluruh jendela browser (lebar penuh), simpan sebagai `S01.png`, dst.

| Kode | Halaman / Kondisi | URL | Dipakai di |
|------|-------------------|-----|-----------|
| S01 | Halaman utama | `/tracking-resi/index.php` | UM 2, D |
| S02 | Hasil pelacakan resi valid | isi resi di halaman utama | UM 3, F |
| S03 | Resi tidak ditemukan | isi resi acak | UM 3, F |
| S04 | Form registrasi (terisi) + contoh error | `/auth/registrasi_pelanggan.php` | UM 4.1, F |
| S05 | Login pelanggan | `/auth/login_pelanggan.php` | UM 4.2 |
| S06 | Dashboard pelanggan | `/pelanggan/dashboard.php` | UM 4.3 |
| S07 | Lacak resi (pelanggan) | `/pelanggan/lacak.php` | UM 4.4 |
| S08 | Detail pengiriman + timeline (pelanggan) | `/pelanggan/detail_pengiriman.php?id=..` | UM 4.5 |
| S09 | Login admin | `/auth/login.php` | UM 5.1 |
| S10 | Dashboard admin | `/admin/dashboard.php` | UM 5.2 |
| S11 | Daftar pengiriman | `/admin/pengiriman.php` | UM 5.3 |
| S12 | Form tambah pengiriman + alert nomor resi | `/admin/tambah_pengiriman.php` | UM 5.4 |
| S13 | Form edit pengiriman | `/admin/edit_pengiriman.php?id=..` | UM 5.5 |
| S14 | Detail pengiriman + timeline (admin) | `/admin/detail_pengiriman.php?id=..` | UM 5.6 |
| S15 | Form update status + pesan sukses | `/admin/update_status.php?pengiriman_id=..` | UM 5.7 |
| S16 | Daftar pelanggan + hasil pencarian | `/admin/pelanggan.php` | UM 5.8 |
| S17 | Detail pelanggan | `/admin/detail_pelanggan.php?id=..` | UM 5.8 |
| S18 | Laporan pengiriman | `/admin/laporan.php` | UM 5.9 |
| S19 | phpMyAdmin: struktur 3 tabel | phpMyAdmin → db_tracking_resi | E, D |
| S20 | phpMyAdmin: Designer / relasi tabel | Designer | D |
| S21 | Bukti uji: tiap kasus uji penting (error validasi, akses ditolak) | — | F |
| S22 | Tombol Hapus di daftar pengiriman setelah diklik (hasil) | `/admin/pengiriman.php` | F (TC25) |

Tips: samarkan data pribadi asli; pakai data contoh.
