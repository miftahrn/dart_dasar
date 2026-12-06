# E. Dokumentasi Proses Implementasi

## E.1 Kebutuhan Lingkungan
| Jenis | Spesifikasi |
|-------|-------------|
| Hardware | PC/laptop ≥ 4 GB RAM (`[ISI spesifikasi perangkat kelompok]`) |
| Software | Windows, XAMPP (Apache, PHP, MySQL/MariaDB), phpMyAdmin, browser modern |
| Bahasa | PHP Native, HTML5, CSS3, JavaScript; ikon SVG inline (tanpa Bootstrap JS) |
| Jaringan | Lokal (`localhost`) |

## E.2 Struktur Proyek
```
tracking-resi/
├── index.php, tracking.php
├── database.schema.sql
├── admin/      (dashboard, pengiriman, tambah/edit/detail, update_status, pelanggan, detail_pelanggan, laporan)
├── auth/       (login, login_pelanggan, registrasi_pelanggan, logout)
├── pelanggan/  (dashboard, lacak, detail_pengiriman)
├── includes/   (header, footer, sidebar, customer_sidebar, auth_session, admin_auth, customer_auth, customer_link)
├── config/     (database.php)
├── migrations/ (20261201_customer_accounts.sql, 20261203_pelanggan_id.sql)
└── assets/     (css/style.css, js/app.js)
```

## E.3 Prosedur Instalasi
1. Pasang XAMPP; jalankan **Apache** dan **MySQL** dari XAMPP Control Panel.
2. Salin folder `tracking-resi` ke `C:\xampp\htdocs\`.
3. Buka phpMyAdmin → **Import** → pilih `database.schema.sql` (membuat database `db_tracking_resi`, 3 tabel, 3 trigger; tanpa data).
4. *(Hanya jika memakai database lama)* jalankan `migrations/20261201_customer_accounts.sql` lalu `migrations/20261203_pelanggan_id.sql` masing-masing sekali.
5. Periksa `config/database.php` (host `localhost`, database `db_tracking_resi`, user `root`, password kosong) — sesuaikan bila perlu.
6. **Buat akun admin** (skema tidak menyertakan admin): buat hash dengan PHP `password_hash()`, lalu insert ke tabel `users` dengan `role = 'admin'`. Jangan menyimpan password/hash di repositori.
7. Buka `http://localhost/tracking-resi/index.php`.

Contoh pembuatan hash (jalankan di terminal PHP / skrip lokal):
```php
<?php echo password_hash('PASSWORD_ANDA', PASSWORD_DEFAULT);
```
```sql
INSERT INTO users (username, password, nama, role)
VALUES ('admin', '<HASH_DARI_LANGKAH_DI_ATAS>', 'Administrator', 'admin');
```

## E.4 Implementasi Fitur Utama
| Fitur | Berkas | Catatan implementasi |
|-------|--------|----------------------|
| Pelacakan publik | `index.php`, `tracking.php` | Form nomor resi tanpa login |
| Registrasi pelanggan | `auth/registrasi_pelanggan.php` | Validasi input, token CSRF, `password_hash`, role `pelanggan` |
| Login/Logout | `auth/*.php` | Sesi, redirect per role |
| Sesi & proteksi | `includes/auth_session.php`, `admin_auth.php`, `customer_auth.php` | Timeout 1800 detik, `tracking_require_role` |
| Tambah pengiriman | `admin/tambah_pengiriman.php` | `uniqid('RESI-')`, status awal `menunggu`, prepared statement |
| Update status | `admin/update_status.php` | Transaksi + `FOR UPDATE`, validasi panjang field |
| Lacak resi pelanggan | `pelanggan/lacak.php` | Query dibatasi `pelanggan_id` akun login |
| Cari pelanggan | `admin/pelanggan.php` | `LIKE` pada nama/username |
| Laporan | `admin/laporan.php` | Tabel seluruh pengiriman |

Cuplikan kode (pelacakan milik sendiri, `pelanggan/lacak.php`):
```php
$shipmentStmt = $conn->prepare(
    'SELECT id FROM pengiriman
     WHERE nomor_resi = :nomor_resi AND pelanggan_id = :pelanggan_id
     LIMIT 1'
);
```

## E.5 Jadwal Implementasi
Lihat Gantt di [B-perencanaan.md](B-perencanaan.md).

## E.6 Evaluasi
Instalasi dinilai berhasil bila halaman `index.php` terbuka, login admin & pelanggan berfungsi, dan data tersimpan di database.
