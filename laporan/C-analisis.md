# C. Dokumentasi Proses Analisis

## C.1 Metodologi Analisis
Tahap analisis bertujuan memodelkan aliran data, interaksi aktor, dan logika proses bisnis secara rinci berdasarkan kebutuhan yang telah ditetapkan pada Fase A (`K001`–`K013` dan `NF01`–`NF08`). Metode pemodelan yang digunakan mengombinasikan dua pendekatan standar industri:
1. **Pemodelan Terstruktur:** Menggunakan *Data Flow Diagram* (DFD Level 0/Context Diagram, DFD Level 1, dan DFD Level 2) serta *Flowchart* untuk menggambarkan aliran data antara entitas eksternal, proses sistem, dan penyimpanan data (*data store*).
2. **Pemodelan Berorientasi Objek (UML):** Menggunakan *Use Case Diagram* beserta tabel *Use Case Description* untuk memetakan fungsionalitas sistem dari sudut pandang pengguna, serta *Activity Diagram* (dengan *swimlane*) untuk memodelkan alur aktivitas lintas aktor dan sistem.

> **Catatan Notasi DFD pada Mermaid:** Karena Mermaid menggunakan bentuk blok `flowchart`, konvensi berikut digunakan pada DFD di bawah ini: persegi `[...]` merepresentasikan **Entitas Eksternal**, lingkaran `((...))` merepresentasikan **Proses**, dan silinder `[(...)]` merepresentasikan **Data Store**.

---

## C.2 Analisis Proses Bisnis (Berjalan vs Usulan)

Sebelum merancang sistem, dilakukan analisis perbandingan antara proses bisnis yang berjalan secara konvensional di CV Gunung Putri Sukses Jaya dengan proses bisnis usulan berbasis **Sistem Informasi Tracking Resi**.

| Aspek Proses | Proses Berjalan (Konvensional) | Proses Usulan (Sistem Tracking Resi) |
|--------------|--------------------------------|--------------------------------------|
| **Pencatatan Pengiriman** | Dicatat pada buku ekspedisi atau spreadsheet terpisah; nomor resi dibuat manual sehingga berisiko ganda. | Admin menginput pengiriman melalui `admin/tambah_pengiriman.php`; sistem membangkitkan nomor resi unik otomatis (`RESI-...`) dan menyimpannya ke tabel `pengiriman`. |
| **Pembaruan Status Paket** | Admin mencatat posisi paket di catatan internal tanpa linimasa terstruktur yang dapat diakses pelanggan. | Admin memperbarui status melalui `admin/update_status.php` dalam transaksi database, mengubah status utama dan menambah riwayat lokasi, waktu, serta keterangan di `riwayat_pengiriman`. |
| **Pelacakan oleh Penerima/Publik** | Penerima harus menghubungi admin lewat telepon/chat dan menunggu admin mengecek catatan secara manual. | Publik langsung membuka `index.php`, memasukkan nomor resi, dan melihat status serta linimasa paket secara mandiri di `tracking.php`. |
| **Pemantauan Pelanggan Tetap** | Pelanggan tetap tidak memiliki riwayat paket terkumpul; harus menyimpan nomor resi satu per satu secara manual. | Pelanggan dapat mendaftar akun (`auth/registrasi_pelanggan.php`), login (`auth/login_pelanggan.php`), dan melihat seluruh paket tertaut di `pelanggan/dashboard.php`. |
| **Pelaporan Operasional** | Admin merekap data secara manual satu per satu di akhir periode. | Dashboard admin menampilkan metrik 4 status secara real-time dan halaman `admin/laporan.php` menyajikan tabel ringkasan pengiriman. |

---

## C.3 Data Flow Diagram (DFD)

### C.3.1 Diagram Konteks (DFD Level 0)
Diagram Konteks menggambarkan sistem sebagai satu proses tunggal yang berinteraksi dengan tiga entitas eksternal: **Publik**, **Pelanggan**, dan **Admin**.

```mermaid
flowchart LR
    PUB[Publik]
    PEL[Pelanggan]
    ADM[Admin]
    SYS((0.0 Sistem Informasi Tracking Resi))

    PUB -- "Nomor Resi" --> SYS
    SYS -- "Detail Pengiriman & Timeline Riwayat" --> PUB

    PEL -- "Data Registrasi, Kredensial Login, Nomor Resi" --> SYS
    SYS -- "Status Sesi, Dashboard Pelanggan, Detail & Timeline Paket" --> PEL

    ADM -- "Kredensial Login, Data Pengiriman, Update Status & Riwayat, Kata Kunci Pelanggan" --> SYS
    SYS -- "Dashboard Metrik, Daftar Pengiriman, Daftar & Detail Pelanggan, Laporan" --> ADM
```

### C.3.2 DFD Level 1
DFD Level 1 memecah proses utama menjadi **6 sub-proses** yang saling terhubung dengan 3 *data store* (`D1 users`, `D2 pengiriman`, dan `D3 riwayat_pengiriman`).

```mermaid
flowchart LR
    PUB[Publik]
    PEL[Pelanggan]
    ADM[Admin]

    P1((1.0 Pelacakan Publik))
    P2((2.0 Autentikasi & Registrasi))
    P3((3.0 Portal Pelanggan))
    P4((4.0 Kelola Data Pengiriman))
    P5((5.0 Update Status & Riwayat))
    P6((6.0 Kelola Pelanggan & Laporan))

    D1[(D1 users)]
    D2[(D2 pengiriman)]
    D3[(D3 riwayat_pengiriman)]

    PUB -- "nomor resi" --> P1
    P1 -- "detail & riwayat / pesan error" --> PUB
    D2 -- "data pengiriman" --> P1
    D3 -- "data riwayat" --> P1

    PUB -- "data registrasi" --> P2
    PEL -- "username & password" --> P2
    ADM -- "username & password" --> P2
    P2 <--> D1
    P2 -- "tautkan pengiriman lama" --> D2
    P2 -- "sesi pelanggan" --> PEL
    P2 -- "sesi admin" --> ADM

    PEL -- "permintaan dashboard / nomor resi" --> P3
    P3 -- "daftar & detail paket milik akun" --> PEL
    D2 -- "data pengiriman (pelanggan_id)" --> P3
    D3 -- "data riwayat" --> P3

    ADM -- "data pengiriman baru / ubahan" --> P4
    P4 -- "konfirmasi & daftar pengiriman" --> ADM
    P4 <--> D2
    D1 -- "daftar akun pelanggan" --> P4

    ADM -- "status riwayat, status utama, lokasi, waktu" --> P5
    P5 -- "notifikasi sukses / error" --> ADM
    P5 <--> D2
    P5 --> D3

    ADM -- "kata kunci pencarian / buka laporan" --> P6
    P6 -- "daftar pelanggan, detail paket, laporan" --> ADM
    D1 -- "data user pelanggan" --> P6
    D2 -- "rekap pengiriman" --> P6
```

### C.3.3 DFD Level 2 — Proses 4.0 (Kelola Data Pengiriman)
```mermaid
flowchart LR
    ADM[Admin]
    P41((4.1 Validasi Input & Pelanggan))
    P42((4.2 Generate Nomor Resi))
    P43((4.3 Simpan / Ubah Pengiriman))
    P44((4.4 Tampilkan Daftar & Detail))

    D1[(D1 users)]
    D2[(D2 pengiriman)]
    D3[(D3 riwayat_pengiriman)]

    ADM -- "form tambah/edit pengiriman" --> P41
    D1 -- "validasi role pelanggan" --> P41
    P41 -- "error akun tidak valid" --> ADM
    P41 -- "data tervalidasi (baru)" --> P42
    P42 -- "nomor resi RESI-..." --> P43
    P41 -- "data tervalidasi (edit)" --> P43
    P43 --> D2
    P43 -- "notifikasi berhasil" --> ADM
    ADM -- "permintaan daftar/detail" --> P44
    D2 --> P44
    D3 --> P44
    P44 -- "tabel pengiriman / detail" --> ADM
```

### C.3.4 DFD Level 2 — Proses 5.0 (Update Status & Riwayat)
```mermaid
flowchart LR
    ADM[Admin]
    P51((5.1 Validasi Token CSRF & Input))
    P52((5.2 Kunci Baris Paket FOR UPDATE))
    P53((5.3 Perbarui Status Utama))
    P54((5.4 Tambah Catatan Riwayat))

    D2[(D2 pengiriman)]
    D3[(D3 riwayat_pengiriman)]

    ADM -- "form update status" --> P51
    P51 -- "pesan validasi gagal" --> ADM
    P51 -- "input valid" --> P52
    D2 <--> P52
    P52 --> P53
    P53 -- "UPDATE status" --> D2
    P53 --> P54
    P54 -- "INSERT riwayat" --> D3
    P54 -- "pesan update berhasil" --> ADM
```

---

## C.4 Use Case Diagram & Deskripsi Use Case

### C.4.1 Use Case Diagram (PlantUML)
```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Publik" as PUB
actor "Pelanggan" as PEL
actor "Admin" as ADM

PEL -|> PUB

rectangle "Sistem Informasi Tracking Resi" {
  usecase "UC01: Lacak Resi Publik" as UC01
  usecase "UC02: Registrasi Akun Pelanggan" as UC02
  usecase "UC03: Login Sistem" as UC03
  usecase "UC04: Logout Sistem" as UC04
  usecase "UC05: Lihat Dashboard Pelanggan" as UC05
  usecase "UC06: Lacak Resi Milik Sendiri" as UC06
  usecase "UC07: Lihat Detail & Timeline (Pelanggan)" as UC07
  usecase "UC08: Lihat Dashboard Admin" as UC08
  usecase "UC09: Tambah Data Pengiriman" as UC09
  usecase "UC10: Ubah Data Pengiriman" as UC10
  usecase "UC11: Lihat Daftar & Detail Pengiriman" as UC11
  usecase "UC12: Update Status & Riwayat Pengiriman" as UC12
  usecase "UC13: Kelola & Cari Pelanggan" as UC13
  usecase "UC14: Lihat Laporan Pengiriman" as UC14
}

PUB --> UC01
PUB --> UC02

PEL --> UC03
PEL --> UC04
PEL --> UC05
PEL --> UC06
PEL --> UC07

ADM --> UC03
ADM --> UC04
ADM --> UC08
ADM --> UC09
ADM --> UC10
ADM --> UC11
ADM --> UC12
ADM --> UC13
ADM --> UC14

UC05 ..> UC03 : <<include>>
UC06 ..> UC03 : <<include>>
UC07 ..> UC03 : <<include>>
UC08 ..> UC03 : <<include>>
UC12 ..> UC11 : <<include>>
UC07 ..> UC06 : <<extend>>
@enduml
```

### C.4.2 Tabel Deskripsi Use Case Lengkap (`UC01`–`UC14`)

#### UC01 — Lacak Resi Publik
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC01 — Lacak Resi Publik |
| **Aktor** | Publik |
| **Deskripsi** | Pengunjung melacak status dan riwayat perjalanan paket menggunakan nomor resi tanpa login. |
| **Prasyarat** | Pengguna berada di halaman `index.php` dan mengetahui nomor resi. |
| **Alur Utama** | 1. Pengguna mengetikkan nomor resi pada kolom pencarian.<br>2. Pengguna menekan tombol **Lacak Sekarang**.<br>3. Sistem mengirim permintaan `POST` ke `tracking.php`.<br>4. Sistem mencari nomor resi di tabel `pengiriman` dan riwayatnya di `riwayat_pengiriman` (`ORDER BY waktu DESC`).<br>5. Sistem menampilkan detail pengiriman dan timeline perjalanan. |
| **Alur Alternatif** | - Input kosong → sistem menampilkan pesan "Masukkan nomor resi untuk melihat status pengiriman."<br>- Nomor resi tidak ditemukan → sistem menampilkan pesan "Nomor resi tidak ditemukan." |
| **Pascakondisi** | Informasi paket beserta linimasa perjalanan tampil di layar. |

#### UC02 — Registrasi Akun Pelanggan
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC02 — Registrasi Akun Pelanggan |
| **Aktor** | Publik |
| **Deskripsi** | Pengguna mendaftarkan akun baru dengan role `pelanggan`. |
| **Prasyarat** | Pengguna belum login sebagai pelanggan dan membuka `auth/registrasi_pelanggan.php`. |
| **Alur Utama** | 1. Pengguna mengisi nama lengkap, username, nomor telepon, password, dan konfirmasi password.<br>2. Sistem memverifikasi `csrf_token`.<br>3. Sistem memvalidasi nama (maks. 100 karakter), username (3–50 karakter `[A-Za-z0-9._-]`), telepon (8–15 digit), password (8–72 karakter), dan kesamaan konfirmasi password.<br>4. Sistem mengecek keunikan username di tabel `users`.<br>5. Sistem menyimpan akun baru dengan `password_hash()` dan `role = 'pelanggan'`.<br>6. Sistem memanggil `tracking_link_legacy_shipments()` untuk menautkan pengiriman lama yang cocok (berdasarkan telepon/nama unik). |
| **Alur Alternatif** | - Token CSRF tidak valid → pesan error sesi formulir.<br>- Username sudah ada → pesan "Username sudah digunakan. Silakan pilih username lain."<br>- Validasi field gagal → pesan error spesifik pada halaman registrasi. |
| **Pascakondisi** | Akun pelanggan tersimpan di `users` dan siap digunakan untuk login. |

#### UC03 — Login Sistem
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC03 — Login Sistem |
| **Aktor** | Pelanggan, Admin |
| **Deskripsi** | Pengguna masuk ke sistem sesuai perannya (`auth/login_pelanggan.php` atau `auth/login.php`). |
| **Prasyarat** | Pengguna memiliki akun terdaftar di tabel `users`. |
| **Alur Utama** | 1. Pengguna memasukkan `username` dan `password`.<br>2. Sistem mencari user berdasarkan `username`.<br>3. Sistem memeriksa kesesuaian `role` (`admin` atau `pelanggan`) dan memverifikasi password dengan `password_verify()`.<br>4. Sistem memanggil `session_regenerate_id(true)`, menyimpan `user_id`, `username`, `role`, dan `last_activity` di `$_SESSION`.<br>5. Sistem mengarahkan ke dashboard masing-masing role. |
| **Alur Alternatif** | Kredensial salah atau role tidak cocok → sistem menampilkan pesan error login. |
| **Pascakondisi** | Sesi aktif terbentuk dengan batas waktu idle 30 menit. |

#### UC04 — Logout Sistem
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC04 — Logout Sistem |
| **Aktor** | Pelanggan, Admin |
| **Deskripsi** | Pengguna mengakhiri sesi kerja di sistem melalui `auth/logout.php`. |
| **Prasyarat** | Pengguna dalam keadaan login. |
| **Alur Utama** | 1. Pengguna menekan tombol/menu **Logout**.<br>2. Sistem menghapus variabel sesi dan menghancurkan sesi aktif.<br>3. Sistem mengarahkan pengguna kembali ke halaman login/beranda. |
| **Pascakondisi** | Sesi berakhir; halaman terproteksi tidak dapat diakses sebelum login ulang. |

#### UC05 — Lihat Dashboard Pelanggan
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC05 — Lihat Dashboard Pelanggan |
| **Aktor** | Pelanggan |
| **Deskripsi** | Pelanggan melihat ringkasan dan daftar paket yang tertaut ke akunnya. |
| **Prasyarat** | Pelanggan telah login (`role = 'pelanggan'`). |
| **Alur Utama** | 1. Sistem memeriksa sesi dan role via `includes/customer_auth.php`.<br>2. Sistem mengambil data pengiriman di mana `pelanggan_id = $_SESSION['user_id']`.<br>3. Sistem menampilkan ringkasan dan tabel daftar paket pada `pelanggan/dashboard.php`. |
| **Alur Alternatif** | Belum ada paket tertaut → tampil status kosong yang informatif. |
| **Pascakondisi** | Daftar paket pribadi pelanggan tampil. |

#### UC06 — Lacak Resi Milik Sendiri
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC06 — Lacak Resi Milik Sendiri |
| **Aktor** | Pelanggan |
| **Deskripsi** | Pelanggan mencari nomor resi di portal pelanggan (`pelanggan/lacak.php`). |
| **Prasyarat** | Pelanggan telah login. |
| **Alur Utama** | 1. Pelanggan memasukkan `nomor_resi` melalui metode `GET`.<br>2. Sistem memvalidasi input (tidak kosong, maks. 50 karakter).<br>3. Sistem melakukan query `WHERE nomor_resi = :nomor_resi AND pelanggan_id = :pelanggan_id`.<br>4. Jika ditemukan, sistem mengarahkan ke `pelanggan/detail_pengiriman.php?id=...`. |
| **Alur Alternatif** | Resi tidak ada atau milik pelanggan lain → tampil pesan "Nomor resi tidak ditemukan pada akun Anda." |
| **Pascakondisi** | Pelanggan diarahkan ke halaman detail paket miliknya. |

#### UC07 — Lihat Detail & Timeline (Pelanggan)
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC07 — Lihat Detail & Timeline (Pelanggan) |
| **Aktor** | Pelanggan |
| **Deskripsi** | Pelanggan melihat informasi lengkap paket dan riwayat perjalanannya di `pelanggan/detail_pengiriman.php`. |
| **Prasyarat** | Pelanggan telah login dan memilih salah satu paket miliknya. |
| **Alur Utama** | 1. Sistem memverifikasi `id` pengiriman dan kepemilikan `pelanggan_id`.<br>2. Sistem mengambil data dari `pengiriman` dan `riwayat_pengiriman`.<br>3. Sistem menampilkan detail pengirim, penerima, biaya, status, dan linimasa. |
| **Alur Alternatif** | ID tidak ditemukan atau bukan milik akun tersebut → akses ditolak / tampil pesan tidak ditemukan. |
| **Pascakondisi** | Detail dan timeline paket ditampilkan. |

#### UC08 — Lihat Dashboard Admin
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC08 — Lihat Dashboard Admin |
| **Aktor** | Admin |
| **Deskripsi** | Admin melihat ringkasan jumlah paket berdasarkan 4 status dan 5 pengiriman terbaru di `admin/dashboard.php`. |
| **Prasyarat** | Admin telah login (`role = 'admin'`). |
| **Alur Utama** | 1. Sistem memverifikasi role admin via `includes/admin_auth.php`.<br>2. Sistem menghitung total paket untuk status `menunggu`, `dalam perjalanan`, `berhasil`, dan `bermasalah`.<br>3. Sistem mengambil 5 data pengiriman terbaru (`ORDER BY created_at DESC LIMIT 5`).<br>4. Sistem menampilkan kartu metrik dan tabel ringkasan. |
| **Pascakondisi** | Informasi ringkasan operasional tampil di dashboard admin. |

#### UC09 — Tambah Data Pengiriman
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC09 — Tambah Data Pengiriman |
| **Aktor** | Admin |
| **Deskripsi** | Admin mencatat pengiriman paket baru melalui `admin/tambah_pengiriman.php`. |
| **Prasyarat** | Admin telah login. |
| **Alur Utama** | 1. Admin mengisi data pengirim, penerima, kota asal/tujuan, layanan, berat, biaya, tanggal pengiriman, estimasi tiba, dan opsional memilih akun pelanggan.<br>2. Sistem memvalidasi ID pelanggan melalui `tracking_resolve_customer_id()`.<br>3. Sistem membuat nomor resi unik `uniqid('RESI-')` dengan status awal `menunggu`.<br>4. Sistem menyimpan ke tabel `pengiriman`.<br>5. Sistem menampilkan alert nomor resi yang terbentuk dan mengarahkan ke `admin/pengiriman.php`. |
| **Alur Alternatif** | Akun pelanggan yang dipilih tidak valid → sistem menampilkan pesan "Akun pelanggan yang dipilih tidak valid." |
| **Pascakondisi** | Pengiriman baru tersimpan di database dengan nomor resi unik. |

#### UC10 — Ubah Data Pengiriman
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC10 — Ubah Data Pengiriman |
| **Aktor** | Admin |
| **Deskripsi** | Admin memperbarui informasi pengiriman yang sudah ada melalui `admin/edit_pengiriman.php`. |
| **Prasyarat** | Admin telah login dan memilih pengiriman dari daftar. |
| **Alur Utama** | 1. Sistem menampilkan data pengiriman pada form edit.<br>2. Admin mengubah data yang diperlukan (termasuk nomor resi, data pihak terkait, tautan pelanggan, atau status).<br>3. Sistem menjalankan query `UPDATE pengiriman`.<br>4. Sistem menyimpan perubahan dan kembali ke daftar/detail. |
| **Alur Alternatif** | Akun pelanggan tertaut tidak valid atau gagal query → tampil pesan error di form. |
| **Pascakondisi** | Data pengiriman di database terbarui. |

#### UC11 — Lihat Daftar & Detail Pengiriman
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC11 — Lihat Daftar & Detail Pengiriman |
| **Aktor** | Admin |
| **Deskripsi** | Admin melihat daftar seluruh paket di `admin/pengiriman.php` dan detail lengkapnya di `admin/detail_pengiriman.php`. |
| **Prasyarat** | Admin telah login. |
| **Alur Utama** | 1. Admin membuka menu **Pengiriman**.<br>2. Sistem menampilkan tabel seluruh pengiriman.<br>3. Admin mengklik tombol **Detail** pada salah satu baris.<br>4. Sistem menampilkan data paket, lencana status, tombol **Update Status**, serta linimasa dari `riwayat_pengiriman`. |
| **Pascakondisi** | Daftar dan/atau detail pengiriman tampil. |

#### UC12 — Update Status & Riwayat Pengiriman
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC12 — Update Status & Riwayat Pengiriman |
| **Aktor** | Admin |
| **Deskripsi** | Admin menambahkan catatan riwayat perjalanan baru dan dapat memperbarui status utama paket melalui `admin/update_status.php`. |
| **Prasyarat** | Admin telah login dan memilih pengiriman. |
| **Alur Utama** | 1. Admin memilih paket, mengisi `status` riwayat (maks. 100 karakter), opsional `status_utama` (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`), `lokasi` (maks. 100 karakter), `keterangan` (maks. 5000 karakter), dan `waktu_kejadian`.<br>2. Sistem memverifikasi `csrf_token` dengan `hash_equals()`.<br>3. Sistem memvalidasi panjang seluruh input dan format tanggal-jam.<br>4. Sistem memulai transaksi (`beginTransaction()`), mengunci baris paket (`SELECT id FROM pengiriman WHERE id = :id FOR UPDATE`), memperbarui status utama bila dipilih, dan menyisipkan baris ke `riwayat_pengiriman`.<br>5. Sistem melakukan `commit()` dan menampilkan pesan sukses. |
| **Alur Alternatif** | Token CSRF salah, field kosong/melebihi batas, atau paket tidak ditemukan → `rollBack()` dan tampil pesan error spesifik. |
| **Pascakondisi** | Status dan riwayat perjalanan terbaru tersimpan secara atomik. |

#### UC13 — Kelola & Cari Pelanggan
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC13 — Kelola & Cari Pelanggan |
| **Aktor** | Admin |
| **Deskripsi** | Admin melihat daftar akun pelanggan, melakukan pencarian berdasarkan nama/username (`admin/pelanggan.php`), dan melihat detail serta daftar paket pelanggan (`admin/detail_pelanggan.php`). |
| **Prasyarat** | Admin telah login. |
| **Alur Utama** | 1. Admin membuka menu **Pelanggan**.<br>2. Sistem menampilkan daftar user dengan `role = 'pelanggan'` beserta jumlah paketnya.<br>3. Opsional: Admin mengetik kata kunci nama/username untuk menyaring daftar (`LIKE`).<br>4. Admin mengklik detail pelanggan untuk melihat profil dan seluruh pengiriman yang tertaut. |
| **Alur Alternatif** | Pelanggan tidak ditemukan → sistem menampilkan status kosong "Pelanggan tidak ditemukan." |
| **Pascakondisi** | Data pelanggan dan riwayat kirimannya tampil. |

#### UC14 — Lihat Laporan Pengiriman
| Komponen | Keterangan |
|----------|------------|
| **Kode / Nama** | UC14 — Lihat Laporan Pengiriman |
| **Aktor** | Admin |
| **Deskripsi** | Admin melihat ringkasan laporan operasional seluruh pengiriman pada `admin/laporan.php`. |
| **Prasyarat** | Admin telah login. |
| **Alur Utama** | 1. Admin membuka menu **Laporan**.<br>2. Sistem mengambil seluruh data dari tabel `pengiriman`.<br>3. Sistem menampilkan tabel berisi ID, Nomor Resi, Nama Pengirim, Nama Penerima, Status (dengan lencana warna), dan Tanggal Pengiriman. |
| **Pascakondisi** | Tabel laporan operasional siap dibaca atau dicetak lewat browser. |

---

## C.5 Activity Diagram (Swimlane)

### C.5.1 Activity Diagram — Proses Pengiriman, Update Status, dan Pelacakan
```plantuml
@startuml
|Admin|
start
:Login melalui auth/login.php;
:Buka menu Tambah Pengiriman;
:Isi data pengirim, penerima, layanan, biaya, & pelanggan;
|Sistem|
:Validasi akun pelanggan (jika dipilih);
:Generate nomor resi unik (RESI-...);
:Simpan pengiriman dengan status 'menunggu';
|Admin|
:Buka halaman Update Status;
:Input status riwayat, status utama, lokasi, keterangan, waktu;
|Sistem|
:Validasi CSRF token & panjang input;
:Mulai transaksi database;
:Update status utama & tambah baris riwayat_pengiriman;
:Commit transaksi;
|Publik / Pelanggan|
:Masukkan nomor resi di halaman lacak;
|Sistem|
:Cari data pengiriman & riwayat (ORDER BY waktu DESC);
if (Nomor resi ditemukan?) then (Ya)
  :Tampilkan detail paket & timeline perjalanan;
else (Tidak)
  :Tampilkan pesan resi tidak ditemukan;
endif
|Publik / Pelanggan|
:Membaca hasil pelacakan;
stop
@enduml
```

### C.5.2 Activity Diagram — Registrasi & Login Pelanggan
```plantuml
@startuml
|Pelanggan|
start
:Buka halaman Registrasi (auth/registrasi_pelanggan.php);
:Isi nama, username, telepon, password, konfirmasi password;
|Sistem|
:Validasi CSRF token & format input;
if (Input valid & username unik?) then (Ya)
  :Hash password (password_hash);
  :Simpan user dengan role 'pelanggan';
  :Tautkan pengiriman lama yang cocok (tracking_link_legacy_shipments);
  :Tampilkan notifikasi registrasi berhasil;
else (Tidak)
  :Tampilkan pesan kesalahan validasi;
  stop
endif
|Pelanggan|
:Buka halaman Login Pelanggan (auth/login_pelanggan.php);
:Masukkan username & password;
|Sistem|
if (Username ada, role pelanggan, & password cocok?) then (Ya)
  :Regenerasi session ID & simpan sesi;
  :Arahkan ke pelanggan/dashboard.php;
else (Tidak)
  :Tampilkan pesan login gagal;
endif
stop
@enduml
```

---

## C.6 Flowchart Sistem — Mekanisme Autentikasi & Session Timeout

```mermaid
flowchart TD
    A([Pengguna mengakses halaman terproteksi]) --> B[Panggil tracking_session_start & headers anti-cache]
    B --> C{Apakah user_id & role ada di SESSION?}
    C -- Tidak --> L[Redirect ke halaman login]
    C -- Ya --> D{Selisih waktu >= 1800 detik / 30 menit?}
    D -- Ya --> E[Hapus dan hancurkan sesi] --> L
    D -- Tidak --> F{Apakah role sesuai halaman?}
    F -- Tidak --> L
    F -- Ya --> G[Perbarui last_activity = waktu sekarang]
    G --> H[Render halaman yang diminta]
    H --> I([Selesai])
    L --> I
```

---

## C.7 Analisis Prioritas Kebutuhan (Metode MoSCoW)

| Kategori Prioritas | Kode Kebutuhan | Alasan Penetapan |
|--------------------|----------------|------------------|
| **Must Have** (Wajib Ada) | `K001`, `K002`, `K003`, `K004`, `K005`, `K007`, `K008`, `K010`, `K011`, `NF01`–`NF06` | Merupakan fungsi inti pelacakan resi, autentikasi berbasis role, pencatatan pengiriman, pembaruan riwayat, dan keamanan data dasar. |
| **Should Have** (Sebaiknya Ada) | `K006`, `K009`, `K012`, `K013`, `NF07`, `NF08` | Melengkapi pengelolaan edit data, detail timeline pelanggan, pencarian pelanggan, laporan operasional, serta kenyamanan antarmuka responsif. |
| **Could Have** (Opsional/Pengembangan Lanjut) | Ekspor laporan PDF/Excel langsung, cetak label resi otomatis | Dapat ditambahkan pada iterasi lanjutan setelah sistem inti stabil. |
| **Won't Have** (Di Luar Versi Ini) | Gateway pembayaran, notifikasi WA/Email, integrasi API kurir eksternal | Sesuai batasan ruang lingkup pada Fase B. |

---

## C.8 Evaluasi, Risiko Analisis, dan Kesimpulan

### C.8.1 Evaluasi & Validasi Model Analisis
Seluruh 13 kebutuhan fungsional (`K001`–`K013`) telah dipetakan secara konsisten ke dalam **6 proses DFD Level 1**, **14 Use Case (`UC01`–`UC14`)**, serta diagram alur aktivitas dan flowchart. Tidak ditemukan kebutuhan yang belum terwakili pada model analisis.

### C.8.2 Risiko & Tantangan Tahap Analisis
1. **Pemisahan Hak Akses Pelacakan:** Pelanggan yang sudah login di `pelanggan/lacak.php` dibatasi hanya dapat melihat paket miliknya (`pelanggan_id`), berbeda dengan `tracking.php` yang bersifat terbuka bagi siapa saja yang memiliki nomor resi. Hal ini perlu didokumentasikan jelas agar tidak dianggap bug oleh penguji.
2. **Transaksi Pembaruan Status:** Pembaruan status utama dan penambahan riwayat terjadi pada dua tabel berbeda (`pengiriman` dan `riwayat_pengiriman`), sehingga wajib dimodelkan menggunakan transaksi database dan penguncian baris (`FOR UPDATE`) untuk mencegah inkonsistensi data.

### C.8.3 Kesimpulan Fase Analisis
Fase analisis telah menghasilkan spesifikasi lengkap proses bisnis usulan, pemodelan aliran data (DFD Level 0–2), spesifikasi interaksi pengguna (14 Use Case), serta logika aktivitas dan keamanan sesi. Seluruh artefak ini menjadi landasan langsung bagi penyusunan arsitektur dan skema teknis pada **Fase D (Desain Sistem)**.
