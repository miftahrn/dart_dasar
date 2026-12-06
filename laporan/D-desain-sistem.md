# D. Dokumentasi Proses Desain Sistem

## D.1 Arsitektur Sistem

Sistem Informasi Tracking Resi dibangun menggunakan arsitektur **Client–Server (3-Tier Web Architecture)** berbasis **PHP Native** dan **MySQL/MariaDB** tanpa framework eksternal. Pemisahan tanggung jawab dibagi menjadi tiga lapisan utama:
1. **Presentation Layer (Client/Browser):** Merender antarmuka HTML5, CSS3 kustom (`assets/css/style.css`), JavaScript (`assets/js/app.js`), dan ikon SVG inline.
2. **Application Layer (Server Web Apache + PHP):** Menangani perutean halaman, validasi masukan, proteksi sesi (`includes/auth_session.php`, `admin_auth.php`, `customer_auth.php`), verifikasi CSRF, serta logika bisnis pada folder `auth/`, `pelanggan/`, dan `admin/`.
3. **Data Layer (Database Server MySQL/MariaDB):** Menyimpan data persisten dalam database `db_tracking_resi` yang diakses melalui **PDO** (`config/database.php`) dengan dukungan *prepared statement*, transaksi, *foreign key*, dan *trigger*.

```mermaid
flowchart LR
    subgraph Client [Presentation Layer - Browser]
        PUB[Pengunjung Publik]
        PEL[Pelanggan]
        ADM[Admin]
    end

    subgraph Server [Application Layer - Apache & PHP Native]
        R1[index.php & tracking.php]
        R2[auth/* - Login & Registrasi]
        R3[pelanggan/* - Portal Pelanggan]
        R4[admin/* - Panel Admin]
        INC[includes/* - Session, Role Guard, Helpers]
    end

    subgraph Data [Data Layer - MySQL db_tracking_resi]
        T1[(users)]
        T2[(pengiriman)]
        T3[(riwayat_pengiriman)]
    end

    PUB --> R1
    PUB --> R2
    PEL --> R2
    PEL --> R3
    ADM --> R2
    ADM --> R4

    R2 --> INC
    R3 --> INC
    R4 --> INC

    R1 -- PDO --> Data
    R2 -- PDO --> T1
    R2 -- PDO --> T2
    R3 -- PDO --> T2
    R3 -- PDO --> T3
    R4 -- PDO --> Data
```

### D.1.1 Struktur Direktori dan Modul Aplikasi
| Direktori / Berkas | Peran & Tanggung Jawab |
|--------------------|------------------------|
| `index.php`, `tracking.php` | Halaman utama publik dan halaman hasil pelacakan resi tanpa login. |
| `auth/` | Modul autentikasi: `login.php` (Admin), `login_pelanggan.php` (Pelanggan), `registrasi_pelanggan.php` (Pendaftaran Pelanggan), `logout.php`. |
| `pelanggan/` | Modul portal pelanggan: `dashboard.php`, `lacak.php`, `detail_pengiriman.php`. |
| `admin/` | Modul administrasi: `dashboard.php`, `pengiriman.php`, `tambah_pengiriman.php`, `edit_pengiriman.php`, `detail_pengiriman.php`, `update_status.php`, `pelanggan.php`, `detail_pelanggan.php`, `laporan.php`. |
| `includes/` | Komponen antarmuka bersama (`header.php`, `footer.php`, `sidebar.php`, `customer_sidebar.php`) dan fungsi keamanan/helper (`auth_session.php`, `admin_auth.php`, `customer_auth.php`, `customer_link.php`). |
| `config/database.php` | Konfigurasi koneksi PDO ke MySQL `db_tracking_resi` dengan `utf8mb4` dan mode error `PDO::ERRMODE_EXCEPTION`. |
| `migrations/` | Skrip migrasi bertahap: `20261201_customer_accounts.sql` dan `20261203_pelanggan_id.sql`. |
| `assets/` | Aset statis antarmuka (`css/style.css` dan `js/app.js`). |
| `database.schema.sql` | Definisi lengkap skema awal database `db_tracking_resi` (3 tabel, indeks, foreign key, 3 trigger). |

---

## D.2 Desain Basis Data

### D.2.1 Entity Relationship Diagram (ERD)
Basis data `db_tracking_resi` menggunakan mesin penyimpanan **InnoDB** dengan *character set* `utf8mb4` dan *collation* `utf8mb4_general_ci`.

```mermaid
erDiagram
    USERS ||--o{ PENGIRIMAN : "pelanggan_id (0..*)"
    USERS ||--o{ PENGIRIMAN : "customer_id (0..*)"
    PENGIRIMAN ||--o{ RIWAYAT_PENGIRIMAN : "pengiriman_id (0..*)"

    USERS {
        int id PK
        varchar username UK
        varchar password
        varchar nama
        varchar telepon
        enum role "admin | pelanggan"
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
        enum status "menunggu | dalam perjalanan | berhasil | bermasalah"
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

### D.2.2 Kamus Data (*Data Dictionary*)

#### 1. Tabel `users`
Menyimpan seluruh akun pengguna sistem (Admin dan Pelanggan).

| No | Nama Kolom | Tipe Data | Null | Default | Kunci / Batasan | Keterangan |
|----|------------|-----------|------|---------|-----------------|------------|
| 1 | `id` | `int(11)` | NO | Auto Increment | `PRIMARY KEY` | Identitas unik pengguna |
| 2 | `username` | `varchar(50)` | NO | — | `UNIQUE KEY` | Nama pengguna untuk login |
| 3 | `password` | `varchar(255)` | NO | — | — | Password ter-hash (`password_hash`) |
| 4 | `nama` | `varchar(100)` | NO | — | — | Nama lengkap pengguna |
| 5 | `telepon` | `varchar(20)` | YES | `NULL` | — | Nomor telepon pelanggan ternormalisasi |
| 6 | `role` | `enum('admin','pelanggan')` | NO | — | — | Peran hak akses pengguna |
| 7 | `created_at` | `timestamp` | NO | `current_timestamp()` | — | Waktu pembuatan akun |

#### 2. Tabel `pengiriman`
Menyimpan data utama setiap paket yang dikirim beserta informasi pengirim, penerima, tarif, dan status terkini.

| No | Nama Kolom | Tipe Data | Null | Default | Kunci / Batasan | Keterangan |
|----|------------|-----------|------|---------|-----------------|------------|
| 1 | `id` | `int(11)` | NO | Auto Increment | `PRIMARY KEY` | Identitas unik pengiriman |
| 2 | `customer_id` | `int(11)` | YES | `NULL` | `FK → users(id)` (`ON DELETE SET NULL`) | Kolom relasi pelanggan warisan (dipertahankan untuk kompatibilitas) |
| 3 | `pelanggan_id` | `int(11)` | YES | `NULL` | `FK → users(id)` (`ON DELETE SET NULL`) | Relasi utama ke akun pelanggan |
| 4 | `nomor_resi` | `varchar(50)` | NO | — | `UNIQUE KEY` | Nomor resi unik (misal: `RESI-...`) |
| 5 | `nama_pengirim` | `varchar(100)` | NO | — | — | Nama lengkap pengirim |
| 6 | `telepon_pengirim` | `varchar(15)` | NO | — | — | Nomor telepon pengirim |
| 7 | `alamat_pengirim` | `text` | NO | — | — | Alamat lengkap pengirim |
| 8 | `nama_penerima` | `varchar(100)` | NO | — | — | Nama lengkap penerima |
| 9 | `telepon_penerima` | `varchar(15)` | NO | — | — | Nomor telepon penerima |
| 10 | `alamat_penerima` | `text` | NO | — | — | Alamat lengkap penerima |
| 11 | `kota_asal` | `varchar(100)` | NO | — | — | Kota asal pengiriman |
| 12 | `kota_tujuan` | `varchar(100)` | NO | — | — | Kota tujuan pengiriman |
| 13 | `layanan` | `varchar(100)` | NO | — | — | Jenis layanan pengiriman (misal: Reguler/Ekspres) |
| 14 | `berat` | `decimal(10,2)` | NO | — | — | Berat paket (kg) |
| 15 | `biaya` | `decimal(10,2)` | NO | — | — | Biaya pengiriman (Rp) |
| 16 | `tanggal_pengiriman` | `date` | NO | — | — | Tanggal paket dikirim |
| 17 | `estimasi_tiba` | `date` | NO | — | — | Perkiraan tanggal tiba |
| 18 | `status` | `enum('menunggu','dalam perjalanan','berhasil','bermasalah')` | NO | — | — | Status utama pengiriman terkini |
| 19 | `created_at` | `timestamp` | NO | `current_timestamp()` | — | Waktu pembuatan data |
| 20 | `updated_at` | `timestamp` | NO | `current_timestamp() ON UPDATE` | — | Waktu pembaruan terakhir |

#### 3. Tabel `riwayat_pengiriman`
Menyimpan catatan log kronologis perjalanan dan pembaruan lokasi setiap paket.

| No | Nama Kolom | Tipe Data | Null | Default | Kunci / Batasan | Keterangan |
|----|------------|-----------|------|---------|-----------------|------------|
| 1 | `id` | `int(11)` | NO | Auto Increment | `PRIMARY KEY` | Identitas unik entri riwayat |
| 2 | `pengiriman_id` | `int(11)` | NO | — | `FK → pengiriman(id)` (`ON DELETE CASCADE`) | Relasi ke paket terkait |
| 3 | `status` | `varchar(100)` | NO | — | — | Status deskriptif riwayat (misal: "Tiba di Hub Transit") |
| 4 | `lokasi` | `varchar(100)` | NO | — | — | Lokasi pos/kota kejadian |
| 5 | `keterangan` | `text` | YES | `NULL` | — | Catatan tambahan kejadian |
| 6 | `waktu` | `datetime` | NO | — | — | Tanggal dan jam kejadian |
| 7 | `created_at` | `timestamp` | NO | `current_timestamp()` | — | Waktu pencatatan ke sistem |

### D.2.3 Desain Trigger Integritas Data
| Nama Trigger | Waktu & Aksi | Tujuan & Aturan Bisnis |
|--------------|--------------|------------------------|
| `trg_pengiriman_pelanggan_insert` | `BEFORE INSERT ON pengiriman` | Memastikan apabila `pelanggan_id` diisi (`NOT NULL`), ID tersebut wajib merujuk ke baris di `users` dengan `role = 'pelanggan'`. Jika tidak, SQLSTATE `'45000'` dilemparkan. |
| `trg_pengiriman_pelanggan_update` | `BEFORE UPDATE ON pengiriman` | Memastikan pembaruan kolom `pelanggan_id` tetap hanya mengizinkan akun ber-role `pelanggan`. |
| `trg_users_keep_pelanggan_role` | `BEFORE UPDATE ON users` | Mencegah akun pelanggan yang sudah memiliki pengiriman tertaut (`pengiriman.pelanggan_id`) diubah rolenya menjadi `admin`. |

---

## D.3 Class Diagram & Deskripsi Entitas

Meskipun implementasi PHP ditulis secara prosedural dengan *include* helper modular, pemodelan berorientasi objek berikut mendokumentasikan entitas domain dan komponen layanan sistem:

```mermaid
classDiagram
    class User {
        +int id
        +string username
        +string passwordHash
        +string nama
        +string telepon
        +string role
        +timestamp created_at
        +registerPelanggan()
        +authenticate(username, password, expectedRole)
        +logout()
    }

    class Pengiriman {
        +int id
        +int customer_id
        +int pelanggan_id
        +string nomor_resi
        +string nama_pengirim
        +string nama_penerima
        +string kota_asal
        +string kota_tujuan
        +string layanan
        +decimal berat
        +decimal biaya
        +date tanggal_pengiriman
        +date estimasi_tiba
        +string status
        +tambahPengiriman()
        +editPengiriman()
        +cariByResi(nomorResi)
        +cariByPelanggan(pelangganId)
    }

    class RiwayatPengiriman {
        +int id
        +int pengiriman_id
        +string status
        +string lokasi
        +string keterangan
        +datetime waktu
        +tambahRiwayat()
        +getTimelineByPengiriman(pengirimanId)
    }

    class AuthSessionHelper {
        +int TRACKING_SESSION_IDLE_TIMEOUT = 1800
        +tracking_session_start()
        +tracking_send_private_headers()
        +tracking_require_role(role, redirectPath)
    }

    class CustomerLinkHelper {
        +tracking_valid_phone_number(phone)
        +tracking_normalize_phone_number(phone)
        +tracking_resolve_customer_id(conn, rawId)
        +tracking_link_legacy_shipments(conn, userId, nama, phone)
    }

    User "1" --> "0..*" Pengiriman : "pelanggan_id"
    Pengiriman "1" *-- "0..*" RiwayatPengiriman : "memiliki riwayat"
    AuthSessionHelper ..> User : "validasi sesi & role"
    CustomerLinkHelper ..> User : "validasi & penautan"
    CustomerLinkHelper ..> Pengiriman : "tautkan paket lama"
```

---

## D.4 Sequence Diagram Alur Utama

### D.4.1 Sequence Diagram — Pelacakan Resi Publik (`UC01`)
```mermaid
sequenceDiagram
    actor Publik
    participant IDX as index.php
    participant TRK as tracking.php
    participant DB as MySQL

    Publik->>IDX: Buka beranda & ketik nomor resi
    IDX->>TRK: POST tracking_number
    TRK->>TRK: Trim & validasi tidak kosong
    alt Kosong
        TRK-->>Publik: Tampilkan pesan wajib isi nomor resi
    else Terisi
        TRK->>DB: SELECT * FROM pengiriman WHERE nomor_resi = :resi
        DB-->>TRK: Baris pengiriman / false
        alt Ditemukan
            TRK->>DB: SELECT * FROM riwayat_pengiriman WHERE pengiriman_id = :id ORDER BY waktu DESC
            DB-->>TRK: Daftar riwayat
            TRK-->>Publik: Tampilkan kartu detail & timeline
        else Tidak ditemukan
            TRK-->>Publik: Tampilkan "Nomor resi tidak ditemukan."
        end
    end
```

### D.4.2 Sequence Diagram — Registrasi Akun Pelanggan (`UC02`)
```mermaid
sequenceDiagram
    actor Publik
    participant REG as registrasi_pelanggan.php
    participant LNK as customer_link.php
    participant DB as MySQL

    Publik->>REG: Buka form registrasi
    REG-->>Publik: Render form + csrf_token
    Publik->>REG: POST nama, username, telepon, password, konfirmasi, csrf_token
    REG->>REG: Verifikasi CSRF & validasi format field
    alt Validasi gagal
        REG-->>Publik: Tampilkan pesan error validasi
    else Validasi lolos
        REG->>DB: SELECT id FROM users WHERE username = :username
        DB-->>REG: Cek ketersediaan username
        alt Username sudah ada
            REG-->>Publik: Tampilkan "Username sudah digunakan."
        else Username tersedia
            REG->>DB: BEGIN TRANSACTION
            REG->>DB: INSERT INTO users (role='pelanggan', password_hash)
            DB-->>REG: customerId
            REG->>LNK: tracking_link_legacy_shipments(conn, customerId, nama, telepon)
            LNK->>DB: UPDATE pengiriman SET pelanggan_id = :id (jika cocok)
            REG->>DB: COMMIT
            REG-->>Publik: Notifikasi pendaftaran berhasil
        end
    end
```

### D.4.3 Sequence Diagram — Tambah Pengiriman (`UC09`)
```mermaid
sequenceDiagram
    actor Admin
    participant ADD as tambah_pengiriman.php
    participant LNK as customer_link.php
    participant DB as MySQL

    Admin->>ADD: Buka form tambah pengiriman
    ADD->>DB: SELECT id, username, nama FROM users WHERE role = 'pelanggan'
    DB-->>ADD: Daftar akun pelanggan
    ADD-->>Admin: Tampilkan form pengiriman
    Admin->>ADD: POST data pengiriman + pelanggan_id (opsional)
    ADD->>LNK: tracking_resolve_customer_id(conn, selectedCustomerId)
    LNK-->>ADD: customerId (int/null) atau false
    alt Akun pelanggan tidak valid
        ADD-->>Admin: Tampilkan "Akun pelanggan yang dipilih tidak valid."
    else Valid
        ADD->>ADD: Generate $nomor_resi = uniqid('RESI-')
        ADD->>DB: INSERT INTO pengiriman (..., status='menunggu')
        DB-->>ADD: Sukses
        ADD-->>Admin: Alert nomor resi & redirect ke pengiriman.php
    end
```

### D.4.4 Sequence Diagram — Update Status & Riwayat (`UC12`)
```mermaid
sequenceDiagram
    actor Admin
    participant UPD as update_status.php
    participant DB as MySQL

    Admin->>UPD: Buka form (opsional ?pengiriman_id=...)
    UPD-->>Admin: Render form + update_status_token (CSRF)
    Admin->>UPD: POST pengiriman_id, status, status_utama, lokasi, keterangan, waktu_kejadian, csrf_token
    UPD->>UPD: Verifikasi CSRF (hash_equals) & validasi panjang/format tanggal
    alt Gagal validasi
        UPD-->>Admin: Tampilkan pesan error spesifik
    else Valid
        UPD->>DB: BEGIN TRANSACTION
        UPD->>DB: SELECT id FROM pengiriman WHERE id = :id FOR UPDATE
        alt Paket tidak ada
            UPD->>DB: ROLLBACK
            UPD-->>Admin: Tampilkan "Paket yang dipilih tidak ditemukan."
        else Paket ditemukan
            opt status_utama diisi
                UPD->>DB: UPDATE pengiriman SET status = :status WHERE id = :id
            end
            UPD->>DB: INSERT INTO riwayat_pengiriman (pengiriman_id, status, lokasi, keterangan, waktu)
            UPD->>DB: COMMIT
            UPD-->>Admin: Redirect / tampilkan pesan sukses
        end
    end
```

---

## D.5 Desain Logika Bisnis — Siklus Status Pengiriman

Tabel `pengiriman.status` memiliki 4 nilai enum baku (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`). Transisi status dalam alur operasional logistik digambarkan pada *State Diagram* berikut:

```mermaid
stateDiagram-v2
    [*] --> menunggu : Admin membuat pengiriman baru (UC09)
    menunggu --> dalam_perjalanan : Paket diserahkan ke kurir / berangkat (UC12)
    menunggu --> bermasalah : Kendala sebelum pengiriman
    dalam_perjalanan --> berhasil : Paket diterima oleh penerima (UC12)
    dalam_perjalanan --> bermasalah : Paket terkendala di perjalanan (UC12)
    bermasalah --> dalam_perjalanan : Kendala teratasi, pengiriman dilanjutkan
    berhasil --> [*]
```

---

## D.6 Desain Antarmuka (*User Interface*)

### D.6.1 Prinsip Tata Letak & Visual
- **Gaya Desain:** Antarmuka bersih dan modern menggunakan font `Inter`, tata letak kartu (*panel*), tabel responsif (`table-scroll`), serta lencana status (*status badge*) berkode warna:
  - `menunggu` → `.status-pending`
  - `dalam perjalanan` → `.status-progress`
  - `berhasil` → `.status-success`
  - `bermasalah` → `.status-danger`
- **Komponen Bersama:**
  - `includes/header.php` & `includes/footer.php`: Kerangka HTML, pemuatan `assets/css/style.css` dan `assets/js/app.js`.
  - `includes/sidebar.php`: Menu navigasi panel Admin.
  - `includes/customer_sidebar.php`: Menu navigasi portal Pelanggan.

### D.6.2 Inventarisasi Desain Halaman (17 Halaman Antarmuka)
| No | Nama Halaman | Berkas | Aktor | Komponen UI Utama |
|----|--------------|--------|-------|-------------------|
| 1 | Beranda / Pelacakan Publik | `index.php` | Publik | Hero section, form pencarian nomor resi, tombol navigasi login/daftar |
| 2 | Detail Hasil Pelacakan | `tracking.php` | Publik | Kartu ringkasan paket, badge status, timeline vertikal riwayat, form cari ulang |
| 3 | Registrasi Pelanggan | `auth/registrasi_pelanggan.php` | Publik | Split layout intro + form pendaftaran (5 field + CSRF hidden) |
| 4 | Login Pelanggan | `auth/login_pelanggan.php` | Pelanggan | Form username & password, tautan ke registrasi & halaman utama |
| 5 | Login Admin | `auth/login.php` | Admin | Form login panel administrator dengan layout terpisah dari pelanggan |
| 6 | Dashboard Pelanggan | `pelanggan/dashboard.php` | Pelanggan | Sidebar pelanggan, ringkasan paket tertaut, tabel daftar paket pribadi |
| 7 | Lacak Resi Pelanggan | `pelanggan/lacak.php` | Pelanggan | Form pencarian resi (GET) terbatas milik akun, notifikasi error |
| 8 | Detail Pengiriman Pelanggan | `pelanggan/detail_pengiriman.php` | Pelanggan | Informasi pengirim, penerima, tarif, status, dan timeline perjalanan |
| 9 | Dashboard Admin | `admin/dashboard.php` | Admin | Sidebar admin, 4 kartu metrik status, tabel 5 pengiriman terbaru |
| 10 | Daftar Pengiriman | `admin/pengiriman.php` | Admin | Tombol tambah pengiriman, tabel seluruh pengiriman dengan aksi Detail/Edit/Hapus |
| 11 | Tambah Pengiriman | `admin/tambah_pengiriman.php` | Admin | Form multi-bagian (pelanggan tertaut, pengirim, penerima, detail paket & tarif) |
| 12 | Edit Pengiriman | `admin/edit_pengiriman.php` | Admin | Form pra-isi data pengiriman termasuk dropdown status utama |
| 13 | Detail Pengiriman Admin | `admin/detail_pengiriman.php` | Admin | Ringkasan lengkap paket, tombol **Update Status**, timeline riwayat |
| 14 | Update Status & Riwayat | `admin/update_status.php` | Admin | Dropdown pilih paket, status riwayat, status utama, lokasi, keterangan, datetime-local |
| 15 | Daftar Pelanggan | `admin/pelanggan.php` | Admin | Form pencarian nama/username, tabel akun pelanggan & jumlah pengiriman |
| 16 | Detail Pelanggan | `admin/detail_pelanggan.php` | Admin | Profil pelanggan dan tabel daftar pengiriman milik pelanggan tersebut |
| 17 | Laporan Pengiriman | `admin/laporan.php` | Admin | Tabel ringkasan operasional seluruh pengiriman (ID, resi, pengirim, penerima, status, tanggal) |

*(Bukti tampilan visual tiap halaman didokumentasikan pada lampiran screenshot di [S-checklist-screenshot.md](S-checklist-screenshot.md)).*

---

## D.7 Desain Keamanan Sistem

| Lapisan Keamanan | Mekanisme yang Dirancang | Implementasi pada Berkas |
|------------------|--------------------------|--------------------------|
| **Penyimpanan Password** | Hashing satu arah adaptif (Bcrypt/Argon) | `password_hash($password, PASSWORD_DEFAULT)` di `auth/registrasi_pelanggan.php`; `password_verify()` di `auth/login.php` & `auth/login_pelanggan.php` |
| **Keamanan Sesi** | Timeout idle 30 menit (1.800 detik), regenerasi ID sesi saat login, dan header anti-cache | `includes/auth_session.php` (`tracking_session_start()`, `tracking_send_private_headers()`) |
| **Otorisasi Role** | Pemisahan sesi ketat antara `admin` dan `pelanggan` di sisi server | `includes/admin_auth.php` dan `includes/customer_auth.php` |
| **Anti-CSRF** | Token acak 256-bit (64 hex) pada form registrasi dan update status | `bin2hex(random_bytes(32))` & `hash_equals()` |
| **Anti-SQL Injection** | Parameterized queries pada seluruh operasi baca/tulis | PDO `prepare()` + `execute()` |
| **Anti-XSS** | Penyaringan karakter khusus HTML pada semua data keluaran | `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` |
| **Integritas Relasi** | Validasi role di level database | Trigger `trg_pengiriman_pelanggan_*` dan `trg_users_keep_pelanggan_role` |

---

## D.8 Review Desain & Kriteria Keberhasilan
Desain sistem telah ditinjau ulang terhadap seluruh kebutuhan pada Fase A (`K001`–`K013` dan `NF01`–`NF08`) serta model analisis pada Fase C (`UC01`–`UC14`). Kriteria keberhasilan desain dinyatakan terpenuhi karena:
1. Setiap tabel dalam ERD menampung seluruh atribut input/output yang dibutuhkan.
2. Setiap Use Case terpetakan langsung ke berkas PHP spesifik pada struktur modul.
3. Mekanisme keamanan telah dirancang menyeluruh mulai dari sisi antarmuka, sesi server, hingga trigger basis data.
