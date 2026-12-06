# D. Dokumentasi Proses Desain Sistem

## D.1 Arsitektur Sistem
Aplikasi web **client–server** berbasis PHP Native, tanpa framework. Halaman PHP mengakses MySQL lewat PDO (`config/database.php`, database `db_tracking_resi`).

```mermaid
flowchart LR
    B[Browser: Publik / Pelanggan / Admin] -- HTTP --> A[Apache + PHP - XAMPP]
    A -- PDO --> M[(MySQL: db_tracking_resi)]
    A --- S[Session PHP - timeout 30 menit]
```

### Struktur Modul
| Folder | Fungsi |
|--------|--------|
| (root) | `index.php` (landing + form resi), `tracking.php` (hasil pelacakan) |
| `auth/` | `login.php`, `login_pelanggan.php`, `registrasi_pelanggan.php`, `logout.php` |
| `admin/` | dashboard, pengiriman (tambah/edit/detail), update status, pelanggan (daftar/detail), laporan |
| `pelanggan/` | dashboard, lacak, detail pengiriman |
| `includes/` | header, footer, sidebar, auth & session helper |
| `config/` | koneksi database |
| `migrations/` | skrip migrasi akun pelanggan & `pelanggan_id` |
| `assets/` | `css/style.css`, `js/app.js` |

## D.2 Desain Basis Data

### ERD
```mermaid
erDiagram
    USERS ||--o{ PENGIRIMAN : "pelanggan_id"
    USERS ||--o{ PENGIRIMAN : "customer_id"
    PENGIRIMAN ||--o{ RIWAYAT_PENGIRIMAN : "memiliki"

    USERS {
        int id PK
        varchar username UK
        varchar password
        varchar nama
        varchar telepon
        enum role "admin|pelanggan"
        timestamp created_at
    }
    PENGIRIMAN {
        int id PK
        int customer_id FK
        int pelanggan_id FK
        varchar nomor_resi UK
        varchar nama_pengirim
        varchar telepon_pengirim
        text alamat_pengirim
        varchar nama_penerima
        varchar telepon_penerima
        text alamat_penerima
        varchar kota_asal
        varchar kota_tujuan
        varchar layanan
        decimal berat
        decimal biaya
        date tanggal_pengiriman
        date estimasi_tiba
        enum status "menunggu|dalam perjalanan|berhasil|bermasalah"
        timestamp created_at
        timestamp updated_at
    }
    RIWAYAT_PENGIRIMAN {
        int id PK
        int pengiriman_id FK
        varchar status
        varchar lokasi
        text keterangan
        datetime waktu
        timestamp created_at
    }
```

### Kamus Data

**users**
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| id | int(11) | PK, auto increment |
| username | varchar(50) | unik |
| password | varchar(255) | hash |
| nama | varchar(100) | |
| telepon | varchar(20) | boleh null |
| role | enum('admin','pelanggan') | |
| created_at | timestamp | default waktu sekarang |

**pengiriman**
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| id | int(11) | PK |
| customer_id | int(11) | FK → users.id (SET NULL), boleh null |
| pelanggan_id | int(11) | FK → users.id (SET NULL), boleh null |
| nomor_resi | varchar(50) | unik |
| nama_pengirim / telepon_pengirim / alamat_pengirim | varchar(100) / varchar(15) / text | |
| nama_penerima / telepon_penerima / alamat_penerima | varchar(100) / varchar(15) / text | |
| kota_asal / kota_tujuan | varchar(100) | |
| layanan | varchar(100) | |
| berat / biaya | decimal(10,2) | |
| tanggal_pengiriman / estimasi_tiba | date | |
| status | enum('menunggu','dalam perjalanan','berhasil','bermasalah') | |
| created_at / updated_at | timestamp | updated_at otomatis |

**riwayat_pengiriman**
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| id | int(11) | PK |
| pengiriman_id | int(11) | FK → pengiriman.id (CASCADE) |
| status | varchar(100) | |
| lokasi | varchar(100) | |
| keterangan | text | boleh null |
| waktu | datetime | waktu kejadian |
| created_at | timestamp | |

### Trigger
| Trigger | Fungsi |
|---------|--------|
| `trg_pengiriman_pelanggan_insert` | Tolak insert bila `pelanggan_id` bukan akun ber-role `pelanggan` |
| `trg_pengiriman_pelanggan_update` | Tolak update dengan syarat yang sama |
| `trg_users_keep_pelanggan_role` | Tolak perubahan role akun menjadi non-pelanggan bila sudah punya pengiriman tertaut |

## D.3 Class Diagram
Aplikasi ditulis prosedural (tanpa class PHP); diagram berikut memodelkan **entitas domain** dan helper utama.
```mermaid
classDiagram
    class User {
        +int id
        +string username
        +string password
        +string nama
        +string telepon
        +string role
        +register()
        +login()
        +logout()
    }
    class Pengiriman {
        +int id
        +string nomor_resi
        +string status
        +date tanggal_pengiriman
        +date estimasi_tiba
        +tambah()
        +ubah()
        +lihatDetail()
    }
    class RiwayatPengiriman {
        +int id
        +string status
        +string lokasi
        +string keterangan
        +datetime waktu
        +tambahRiwayat()
    }
    class SessionManager {
        +startSession()
        +requireRole(role)
        +sendPrivateHeaders()
        +timeout 1800 detik
    }
    User "1" --> "0..*" Pengiriman : memiliki
    Pengiriman "1" --> "0..*" RiwayatPengiriman : memiliki
    SessionManager ..> User : memeriksa role
```

## D.4 Sequence Diagram — Update Status
```mermaid
sequenceDiagram
    actor Admin
    participant UI as update_status.php
    participant DB as MySQL
    Admin->>UI: Buka form (pengiriman_id)
    UI-->>Admin: Form + token CSRF
    Admin->>UI: Submit status, lokasi, keterangan, waktu
    UI->>UI: Validasi token & input
    alt tidak valid
        UI-->>Admin: Pesan error
    else valid
        UI->>DB: BEGIN
        UI->>DB: SELECT ... FOR UPDATE
        UI->>DB: UPDATE pengiriman (status utama)
        UI->>DB: INSERT riwayat_pengiriman
        UI->>DB: COMMIT
        UI-->>Admin: Pesan sukses
    end
```

## D.5 Desain Logika Bisnis — Siklus Status Paket
```mermaid
stateDiagram-v2
    [*] --> menunggu : paket dibuat admin
    menunggu --> dalam_perjalanan : update status
    dalam_perjalanan --> berhasil : paket diterima
    dalam_perjalanan --> bermasalah : kendala
    menunggu --> bermasalah : kendala
    bermasalah --> dalam_perjalanan : diproses ulang
    berhasil --> [*]
```
> Catatan: aplikasi mengizinkan admin memilih status utama apa pun dari 4 nilai; diagram ini menggambarkan alur bisnis yang lazim.

## D.6 Desain Antarmuka (Daftar Halaman)
| No | Halaman | Berkas | Aktor |
|----|---------|--------|-------|
| 1 | Landing + form resi | `index.php` | Publik |
| 2 | Hasil pelacakan | `tracking.php` | Publik |
| 3 | Registrasi pelanggan | `auth/registrasi_pelanggan.php` | Publik |
| 4 | Login pelanggan | `auth/login_pelanggan.php` | Pelanggan |
| 5 | Login admin | `auth/login.php` | Admin |
| 6 | Dashboard pelanggan | `pelanggan/dashboard.php` | Pelanggan |
| 7 | Lacak resi | `pelanggan/lacak.php` | Pelanggan |
| 8 | Detail pengiriman (pelanggan) | `pelanggan/detail_pengiriman.php` | Pelanggan |
| 9 | Dashboard admin | `admin/dashboard.php` | Admin |
| 10 | Daftar pengiriman | `admin/pengiriman.php` | Admin |
| 11 | Tambah pengiriman | `admin/tambah_pengiriman.php` | Admin |
| 12 | Edit pengiriman | `admin/edit_pengiriman.php` | Admin |
| 13 | Detail pengiriman (admin) | `admin/detail_pengiriman.php` | Admin |
| 14 | Update status | `admin/update_status.php` | Admin |
| 15 | Daftar pelanggan | `admin/pelanggan.php` | Admin |
| 16 | Detail pelanggan | `admin/detail_pelanggan.php` | Admin |
| 17 | Laporan pengiriman | `admin/laporan.php` | Admin |

Mockup: gunakan screenshot aplikasi nyata (lihat [S-checklist-screenshot.md](S-checklist-screenshot.md)) atau gambar ulang di Figma `[opsional]`.

## D.7 Desain Keamanan
| Aspek | Penerapan |
|-------|-----------|
| Autentikasi | Login berbasis sesi, password di-hash |
| Otorisasi | Pemeriksaan role per halaman (`admin_auth.php`, `customer_auth.php`) |
| Sesi | Timeout 30 menit; header privat anti-cache |
| CSRF | Token pada registrasi pelanggan dan update status |
| SQL Injection | Prepared statement PDO |
| XSS | `htmlspecialchars` pada output |
| Integritas data | Foreign key + trigger |

## D.8 Review Desain & Kriteria Keberhasilan
Desain ditinjau kesesuaiannya dengan kebutuhan K001–K013 dan NF01–NF08. Berhasil bila tiap kebutuhan terpetakan ke halaman/tabel dan dapat diuji pada fase F.
