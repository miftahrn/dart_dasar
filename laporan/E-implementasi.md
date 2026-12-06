# E. Dokumentasi Proses Implementasi

## E.1 Spesifikasi Kebutuhan Lingkungan

### E.1.1 Kebutuhan Perangkat Keras (*Hardware*)
| Komponen | Spesifikasi Minimum | Spesifikasi Pengembang (`[ISI jika perlu]`) |
|----------|---------------------|----------------------------------------------|
| Prosesor | Dual Core / Intel Core i3 atau setara | `[ISI]` |
| Memori (RAM) | 4 GB | `[ISI]` |
| Penyimpanan | Ruang kosong ≥ 2 GB untuk XAMPP & kode sumber | `[ISI]` |
| Tampilan | Resolusi minimal 1280 × 720 piksel | `[ISI]` |

### E.1.2 Kebutuhan Perangkat Lunak (*Software*)
| Komponen | Versi / Keterangan | Fungsi |
|----------|--------------------|--------|
| Sistem Operasi | Windows 10 / 11 | Lingkungan kerja lokal |
| Paket Server Lokal | XAMPP (Apache + PHP + MariaDB/MySQL) | Menjalankan skrip PHP dan layanan basis data |
| Manajemen Basis Data | phpMyAdmin | Impor skema `database.schema.sql` dan administrasi DB |
| Bahasa & Teknologi | PHP Native (PDO), HTML5, CSS3, JavaScript | Implementasi logika server dan antarmuka responsif |
| Editor Kode | Visual Studio Code | Penulisan dan pemeliharaan kode |
| Browser | Google Chrome / Microsoft Edge / Firefox | Pengujian tampilan dan fungsionalitas aplikasi |

### E.1.3 Kebutuhan Jaringan (*Network*)
Aplikasi dijalankan pada lingkungan server lokal (`http://localhost/tracking-resi/`) menggunakan protokol HTTP standar melalui Apache XAMPP pada port default `80` (atau port kustom sesuai konfigurasi XAMPP lokal) serta koneksi MySQL pada `localhost:3306`.

---

## E.2 Jadwal & Tahapan Implementasi
Implementasi dilaksanakan selama 14 hari pada Minggu 5–6 (lihat Gantt Chart pada [B-perencanaan.md](B-perencanaan.md)) dengan urutan:
1. Penyiapan lingkungan XAMPP dan pembuatan basis data `db_tracking_resi`.
2. Implementasi konfigurasi koneksi PDO (`config/database.php`) dan helper keamanan (`includes/`).
3. Implementasi modul publik (`index.php`, `tracking.php`) dan autentikasi (`auth/`).
4. Implementasi modul portal pelanggan (`pelanggan/`).
5. Implementasi modul administrasi (`admin/`) dan antarmuka CSS/JS (`assets/`).

---

## E.3 Tugas Pra-Instalasi
Sebelum melakukan instalasi aplikasi, pastikan hal-hal berikut telah dipenuhi:
1. Paket **XAMPP** sudah terpasang di sistem operasi Windows (misal di `C:\xampp\`).
2. Tidak ada layanan lain yang bentrok dengan port Apache (`80`/`443`) dan port MySQL (`3306`).
3. Seluruh berkas proyek `tracking-resi` tersedia lengkap di direktori kerja.

---

## E.4 Prosedur Instalasi & Konfigurasi

### Langkah 1 — Menjalankan Layanan Server Lokal
1. Buka **XAMPP Control Panel**.
2. Klik **Start** pada modul **Apache** dan **MySQL** hingga status keduanya berwarna hijau.

### Langkah 2 — Penempatan Berkas Aplikasi
Salin seluruh folder proyek ke dalam direktori web root XAMPP:
`C:\xampp\htdocs\tracking-resi\`

### Langkah 3 — Pembuatan & Impor Basis Data
1. Buka browser dan akses `http://localhost/phpmyadmin`.
2. Klik tab **Import** → pilih berkas `database.schema.sql` dari folder proyek → klik **Import / Go**.
   - Skrip ini otomatis membuat database `db_tracking_resi`, 3 tabel (`users`, `pengiriman`, `riwayat_pengiriman`), relasi *foreign key*, serta 3 *trigger* tanpa menyisipkan data dummy.
3. *(Khusus jika memperbarui database lama yang sudah ada sebelumnya)*: pilih database `db_tracking_resi`, buka tab **SQL**, lalu jalankan `migrations/20261201_customer_accounts.sql` sekali, dilanjutkan `migrations/20261203_pelanggan_id.sql` sekali.

### Langkah 4 — Konfigurasi Koneksi Basis Data (`config/database.php`)
Pastikan parameter koneksi pada `config/database.php` sesuai dengan kredensial MySQL lokal:
```php
<?php
$host = 'localhost';
$dbname = 'db_tracking_resi';
$username = 'root';
$password = '';

try {
    $conn = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password,
        array(PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION)
    );
} catch (PDOException $exception) {
    error_log('Database connection failed: ' . $exception->getMessage());
    http_response_code(500);
    exit('Database connection failed. Check config/database.php.');
}
?>
```

### Langkah 5 — Pembuatan Akun Administrator Awal
Karena `database.schema.sql` sengaja tidak menyertakan akun admin bawaan demi keamanan, admin pertama harus dibuat secara lokal dengan password yang di-hash menggunakan `password_hash()`:
1. Jalankan perintah PHP untuk menghasilkan hash password:
   ```php
   <?php echo password_hash('PASSWORD_ADMIN_ANDA', PASSWORD_DEFAULT);
   ```
2. Sisipkan akun admin melalui tab **SQL** di phpMyAdmin:
   ```sql
   INSERT INTO users (username, password, nama, role)
   VALUES ('admin', '<HASH_YANG_DIHASILKAN>', 'Administrator', 'admin');
   ```
3. *(Catatan keamanan)*: Jangan pernah menyimpan atau meng-commit password polos maupun hash akun admin ke dalam repositori Git.

### Langkah 6 — Pengujian Akses Awal
Buka browser dan akses `http://localhost/tracking-resi/index.php` untuk halaman publik, serta `http://localhost/tracking-resi/auth/login.php` untuk login Admin.

---

## E.5 Implementasi Modul & Cuplikan Kode Utama

### E.5.1 Manajemen Sesi & Proteksi Role (`includes/auth_session.php`)
Mengatur konstanta timeout sesi **1.800 detik (30 menit)**, header HTTP anti-cache untuk halaman privat, serta validasi role pengguna di sisi server:
```php
define('TRACKING_SESSION_IDLE_TIMEOUT', 1800);
```
Setiap halaman di folder `admin/` memanggil `includes/admin_auth.php`, sedangkan halaman di folder `pelanggan/` memanggil `includes/customer_auth.php` sehingga akses lintas-role otomatis ditolak dan diarahkan ke halaman login.

### E.5.2 Pelacakan Resi Publik (`tracking.php`)
Menggunakan *prepared statement* PDO untuk mencegah SQL Injection dan mengurutkan riwayat dari kejadian paling baru:
```php
$stmt = $conn->prepare("SELECT * FROM pengiriman WHERE nomor_resi = :nomor_resi");
$stmt->execute(array(':nomor_resi' => $tracking_number));
$shipment = $stmt->fetch(PDO::FETCH_ASSOC);

if ($shipment !== false) {
    $stmt_history = $conn->prepare(
        "SELECT * FROM riwayat_pengiriman WHERE pengiriman_id = :pengiriman_id ORDER BY waktu DESC"
    );
    $stmt_history->execute(array(':pengiriman_id' => (int) $shipment['id']));
    $history = $stmt_history->fetchAll(PDO::FETCH_ASSOC);
}
```

### E.5.3 Pelacakan Resi Khusus Pelanggan (`pelanggan/lacak.php`)
Membatasi hasil pencarian hanya pada paket yang kolom `pelanggan_id`-nya sama dengan ID pengguna yang sedang login:
```php
$shipmentStmt = $conn->prepare(
    'SELECT id
    FROM pengiriman
    WHERE nomor_resi = :nomor_resi AND pelanggan_id = :pelanggan_id
    LIMIT 1'
);
$shipmentStmt->execute(array(
    ':nomor_resi' => $trackingNumber,
    ':pelanggan_id' => $customerId
));
```

### E.5.4 Tambah Pengiriman & Pembangkitan Resi (`admin/tambah_pengiriman.php`)
Memvalidasi akun pelanggan yang dipilih lewat `tracking_resolve_customer_id()`, membuat nomor resi unik `uniqid('RESI-')`, lalu menyimpan data awal dengan status `menunggu`.

### E.5.5 Pembaruan Status & Riwayat Atomik (`admin/update_status.php`)
Menggunakan token CSRF (`$_SESSION['update_status_token']` + `hash_equals()`), validasi batas panjang karakter, validasi format `DateTime`, serta transaksi database (`beginTransaction()`, `SELECT id FROM pengiriman WHERE id = :id FOR UPDATE`, update status utama, insert riwayat, `commit()`).

### E.5.6 Ringkasan Implementasi Seluruh Berkas
| Modul | Berkas Terimplementasi | Keterangan |
|-------|------------------------|------------|
| Publik | `index.php`, `tracking.php` | Pelacakan tanpa login |
| Autentikasi | `auth/login.php`, `auth/login_pelanggan.php`, `auth/registrasi_pelanggan.php`, `auth/logout.php` | Login terpisah, registrasi pelanggan, logout |
| Pelanggan | `pelanggan/dashboard.php`, `pelanggan/lacak.php`, `pelanggan/detail_pengiriman.php` | Portal pribadi pelanggan |
| Admin | `admin/dashboard.php`, `pengiriman.php`, `tambah_pengiriman.php`, `edit_pengiriman.php`, `detail_pengiriman.php`, `update_status.php`, `pelanggan.php`, `detail_pelanggan.php`, `laporan.php` | Manajemen operasional lengkap |
| Antarmuka | `assets/css/style.css`, `assets/js/app.js`, `includes/*.php` | Tampilan responsif + ikon SVG inline |

---

## E.6 Penerapan, Monitoring Awal, dan Evaluasi Implementasi
1. **Penerapan Lokal:** Aplikasi berhasil dijalankan pada lingkungan XAMPP lokal tanpa ketergantungan library CDN eksternal untuk ikon maupun script UI.
2. **Monitoring Awal:** Kesalahan koneksi database ditangani dengan `error_log()` agar detail kredensial/server tidak terekspos ke layar pengguna.
3. **Catatan Temuan Kode:** Pada `admin/pengiriman.php`, terdapat tautan tombol **Hapus** yang mengarah ke `delete_pengiriman.php`, namun berkas `admin/delete_pengiriman.php` belum tersedia di direktori `admin/`. Hal ini dicatat untuk diverifikasi pada tahap pengujian (Fase F).
4. **Evaluasi:** Seluruh modul inti (Publik, Auth, Pelanggan, Admin, serta skema database + trigger) telah terimplementasi sesuai desain pada Fase D dan siap diuji pada Fase F.
