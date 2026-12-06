# G. Dokumentasi Proses Implementasi dan Integrasi

## G.1 Persiapan Integrasi
Tahap implementasi dan integrasi bertujuan menyatukan seluruh modul yang dibangun secara terpisah—meliputi **Modul Publik**, **Modul Autentikasi**, **Modul Portal Pelanggan**, **Modul Administrasi**, dan **Basis Data `db_tracking_resi`**—agar beroperasi sebagai satu sistem yang utuh dan konsisten.

Sebelum uji integrasi dijalankan, dilakukan pemeriksaan pra-integrasi:
1. Seluruh berkas pada `includes/` (`auth_session.php`, `admin_auth.php`, `customer_auth.php`, `customer_link.php`) tersedia dan di-*require* pada posisi paling atas sebelum output HTML.
2. Koneksi PDO di `config/database.php` mengarah ke database `db_tracking_resi` dengan `charset=utf8mb4`.
3. Skema database (`database.schema.sql`) beserta 3 trigger telah aktif di MySQL.

---

## G.2 Arsitektur Integrasi Antar-Modul

```mermaid
flowchart TD
    subgraph Publik [Modul Publik]
        IDX[index.php] --> TRK[tracking.php]
    end

    subgraph Auth [Modul Autentikasi]
        REG[registrasi_pelanggan.php] --> LNK[includes/customer_link.php]
        LP[login_pelanggan.php] --> SES[includes/auth_session.php]
        LA[login.php Admin] --> SES
        LGO[logout.php] --> SES
    end

    subgraph Pelanggan [Modul Portal Pelanggan]
        CA[includes/customer_auth.php] --> PD[pelanggan/dashboard.php]
        CA --> PL[pelanggan/lacak.php]
        CA --> PDT[pelanggan/detail_pengiriman.php]
    end

    subgraph Admin [Modul Administrasi]
        AA[includes/admin_auth.php] --> AD[admin/dashboard.php]
        AA --> PG[admin/pengiriman.php]
        AA --> TB[admin/tambah_pengiriman.php]
        AA --> ED[admin/edit_pengiriman.php]
        AA --> DT[admin/detail_pengiriman.php]
        AA --> US[admin/update_status.php]
        AA --> PLG[admin/pelanggan.php]
        AA --> DPL[admin/detail_pelanggan.php]
        AA --> LAP[admin/laporan.php]
    end

    DB[(MySQL: db_tracking_resi)]

    SES --> CA
    SES --> AA
    TRK --> DB
    LNK --> DB
    Pelanggan --> DB
    Admin --> DB
```

---

## G.3 Integrasi Akun Pelanggan dan Migrasi Basis Data

Salah satu integrasi penting dalam pengembangan sistem `tracking-resi` adalah penggabungan fitur pelacakan publik dengan sistem akun pelanggan melalui dua skrip migrasi di folder `migrations/`:

1. **`migrations/20261201_customer_accounts.sql`:**
   Menyiapkan struktur dukungan akun pelanggan pada tabel `users` (`role = 'pelanggan'`, kolom `nama`, `telepon`).
2. **`migrations/20261203_pelanggan_id.sql`:**
   - Menambahkan kolom `pengiriman.pelanggan_id` (`nullable`) dengan *foreign key* ke `users(id)` (`ON DELETE SET NULL`), sambil tetap mempertahankan kolom lama `customer_id` demi kompatibilitas ke belakang.
   - Menjalankan pencocokan otomatis data pengiriman lama yang belum tertaut tanpa menghapus data apa pun:
     1. Mempertahankan tautan `customer_id` lama yang valid.
     2. Mencocokkan nomor telepon pengirim yang telah dinormalisasi (`tracking_normalize_phone_number`) secara unik ke akun pelanggan.
     3. Sebagai cadangan terakhir, mencocokkan nama lengkap secara persis hanya jika nama tersebut dimiliki oleh tepat satu akun pelanggan.
     4. Data yang ambigu atau tidak cocok dibiarkan tidak tertaut agar dapat ditautkan secara manual oleh Admin pada halaman `admin/edit_pengiriman.php`.

Selain itu, integrasi dijaga di level basis data dengan tiga trigger (`trg_pengiriman_pelanggan_insert`, `trg_pengiriman_pelanggan_update`, `trg_users_keep_pelanggan_role`), serta pada form `admin/tambah_pengiriman.php` dan `admin/edit_pengiriman.php` yang menulis nilai `pelanggan_id` dan `customer_id` secara seragam.

---

## G.4 Kasus Uji Integrasi

| ID Uji | Skenario Integrasi Lintas-Modul | Modul Terlibat | Hasil yang Diharapkan | Hasil Aktual | Status |
|--------|--------------------------------|----------------|-----------------------|--------------|--------|
| **IT01** | Admin membuat paket baru dan menautkan ke akun Pelanggan A → Pelanggan A login | `admin/tambah_pengiriman.php`, `auth/login_pelanggan.php`, `pelanggan/dashboard.php` | Paket langsung muncul di dashboard Pelanggan A. | | |
| **IT02** | Admin memperbarui status & menambah riwayat → Publik melacak nomor resi tersebut | `admin/update_status.php`, `tracking.php` | Halaman publik menampilkan status utama terbaru dan baris riwayat baru di paling atas timeline. | | |
| **IT03** | Admin memperbarui status → Pelanggan membuka detail paket | `admin/update_status.php`, `pelanggan/detail_pengiriman.php` | Timeline pada portal pelanggan identik dengan yang tampil di panel admin. | | |
| **IT04** | Pelanggan baru mendaftar dengan nomor telepon yang sama dengan pengiriman lama → Login | `auth/registrasi_pelanggan.php`, `includes/customer_link.php`, `pelanggan/dashboard.php` | Pengiriman lama milik nomor telepon tersebut otomatis tertaut dan tampil di dashboard pelanggan baru. | | |
| **IT05** | Upaya menautkan `pengiriman.pelanggan_id` ke akun ber-role `admin` via SQL | `pengiriman`, Trigger `trg_pengiriman_pelanggan_insert` | Database menolak dengan pesan `'pelanggan_id harus menunjuk akun ber-role pelanggan'`. | | |
| **IT06** | Upaya mengubah `users.role` menjadi `admin` pada akun yang memiliki paket tertaut via SQL | `users`, Trigger `trg_users_keep_pelanggan_role` | Database menolak dengan pesan `'Akun dengan pengiriman tertaut tidak dapat diubah menjadi admin'`. | | |
| **IT07** | Penghapusan akun pelanggan dari tabel `users` | `users`, `pengiriman` (`ON DELETE SET NULL`) | Baris `pengiriman` tidak ikut terhapus, kolom `pelanggan_id` berubah menjadi `NULL`. | | |
| **IT08** | Penghapusan baris `pengiriman` | `pengiriman`, `riwayat_pengiriman` (`ON DELETE CASCADE`) | Seluruh baris `riwayat_pengiriman` terkait ikut terhapus otomatis. | | |
| **IT09** | Admin mencari pelanggan di daftar pelanggan → membuka detail pelanggan | `admin/pelanggan.php`, `admin/detail_pelanggan.php` | Daftar pelanggan terfilter akurat dan detail menampilkan seluruh paket pelanggan tersebut. | | |
| **IT10** | Admin menambah/mengubah pengiriman → membuka halaman laporan | `admin/tambah_pengiriman.php`, `admin/laporan.php` | Data pengiriman baru dan status terbarunya langsung muncul di tabel laporan. | | |

---

## G.5 Prosedur Monitoring & Pemeliharaan Sistem

| Aspek Pemeliharaan | Frekuensi | Prosedur Operasional Standar (SOP) |
|--------------------|-----------|------------------------------------|
| **Backup Basis Data** | Mingguan / Sebelum perubahan besar | Buka phpMyAdmin → pilih `db_tracking_resi` → **Export** (format `.sql`) dan simpan di penyimpanan cadangan. |
| **Pemeriksaan Log Error** | Mingguan / Saat ada keluhan | Periksa `apache/logs/error.log` dan `php_error_log` di XAMPP (kegagalan koneksi PDO dicatat melalui `error_log()`). |
| **Penerapan Migrasi Baru** | Saat ada pembaruan skema | Jalankan setiap berkas `.sql` baru di folder `migrations/` tepat satu kali melalui tab SQL phpMyAdmin setelah backup dilakukan. |
| **Audit Akun Admin** | Bulanan | Pastikan hanya staf berwenang yang memiliki `role = 'admin'` pada tabel `users` dan tidak ada akun uji yang tertinggal di lingkungan produksi. |

---

## G.6 Evaluasi Fase Implementasi dan Integrasi
`[ISI setelah seluruh 10 skenario uji integrasi IT01–IT10 dijalankan dan diverifikasi pada aplikasi.]`
