# A. Dokumentasi Proses Identifikasi Kebutuhan

## A.1 Pendahuluan

Dokumen Proses Identifikasi Kebutuhan ini disusun sebagai tahapan awal dalam pengembangan **Sistem Informasi Tracking Resi Berbasis Website** (studi kasus: **CV Gunung Putri Sukses Jaya**) pada mata kuliah **Teknik Dokumentasi**, Program Studi Sistem Informasi, Fakultas Teknik Industri, UPN "Veteran" Yogyakarta.

Tujuan utama dari tahap identifikasi kebutuhan adalah menggali, mengklasifikasikan, dan memvalidasi seluruh kebutuhan pengguna (*user requirements*) serta kebutuhan sistem (*system requirements*), baik yang bersifat fungsional maupun non-fungsional. Dokumentasi yang jelas pada fase ini menjadi kontrak acuan (*baseline*) bagi fase perencanaan, analisis, perancangan, implementasi, pengujian, hingga pelatihan pengguna agar sistem yang dibangun tepat sasaran, terukur, dan mudah dipelihara.

**Identitas Proyek & Tim Penyusun:**
- **Nama Sistem:** Sistem Informasi Tracking Resi Berbasis Website (`tracking-resi`)
- **Studi Kasus:** CV Gunung Putri Sukses Jaya
- **Tim Penyusun:**
  1. Miftah Rafli Nuryatama (`124230098`)
  2. Haris Saifullah Siddiq (`124230119`)
- **Metodologi:** Software Development Life Cycle (SDLC) — Model Waterfall

---

## A.2 Latar Belakang

Dalam operasional layanan pengiriman barang dan logistik, transparansi informasi status paket merupakan aspek krusial yang menentukan tingkat kepercayaan pelanggan. Pada sistem konvensional atau pencatatan manual (misalnya menggunakan buku ekspedisi, lembar kerja terpisah, atau konfirmasi melalui pesan singkat/telepon), muncul sejumlah kendala operasional sebagai berikut:

1. **Keterlambatan Informasi Pelacakan:** Pengirim maupun penerima harus menghubungi admin secara manual untuk menanyakan posisi paket terkini, sehingga membebani staf operasional dengan pertanyaan berulang.
2. **Riwayat Perjalanan Paket Tidak Terstruktur:** Perubahan lokasi dan status paket tidak tercatat dalam linimasa (*timeline*) yang kronologis, sehingga sulit ditelusuri ketika terjadi keterlambatan atau kendala pengiriman (`bermasalah`).
3. **Kesulitan Rekapitulasi & Pelaporan:** Admin membutuhkan waktu lama untuk menghitung jumlah paket yang berstatus `menunggu`, `dalam perjalanan`, `berhasil`, maupun `bermasalah`, serta melacak daftar pengiriman milik pelanggan tertentu.
4. **Keterbatasan Akses Mandiri Pelanggan:** Pelanggan tetap tidak memiliki portal khusus untuk memantau seluruh riwayat paket yang tertaut ke akunnya secara mandiri.

Berdasarkan permasalahan tersebut, diperlukan sebuah **Sistem Informasi Tracking Resi Berbasis Website** yang mampu:
- Menghasilkan nomor resi unik secara otomatis (`RESI-...`) setiap kali pengiriman baru dicatat oleh admin.
- Menyediakan fitur pelacakan publik secara langsung tanpa perlu login.
- Menyediakan portal khusus pelanggan (registrasi mandiri, login, dashboard, pelacakan resi milik sendiri, dan detail linimasa).
- Menyediakan panel administrasi terpusat bagi admin untuk mengelola data pengiriman, memperbarui status beserta riwayat perjalanan, mengelola data pelanggan, dan melihat laporan operasional.

---

## A.3 Metodologi Pengembangan: SDLC Waterfall

Pengembangan sistem ini menggunakan metodologi **Software Development Life Cycle (SDLC) model Waterfall**. Model Waterfall dipilih karena:
1. **Kebutuhan Sistem Terdefinisi Jelas:** Ruang lingkup fitur pelacakan resi, manajemen pengiriman, akun pelanggan, dan pelaporan sudah dapat dipetakan secara utuh sejak awal.
2. **Alur Dokumentasi Runtut dan Terstruktur:** Setiap fase menghasilkan artefak dokumentasi yang jelas dan menjadi masukan bagi fase berikutnya, sangat sesuai dengan standar portofolio mata kuliah Teknik Dokumentasi (Fase A hingga Fase H).
3. **Kontrol Kualitas Per Tahap:** Kesalahan analisis atau desain dapat dideteksi lebih awal sebelum masuk ke tahap pengkodean dan pengujian.

```mermaid
flowchart LR
    A[A. Identifikasi Kebutuhan] --> B[B. Perencanaan]
    B --> C[C. Analisis]
    C --> D[D. Desain Sistem]
    D --> E[E. Implementasi]
    E --> F[F. Uji Coba]
    F --> G[G. Integrasi & Penerapan]
    G --> H[H. Pelatihan & Pemeliharaan]
```

**Penjelasan Tiap Fase:**
- **Fase A (Identifikasi Kebutuhan):** Mengumpulkan dan mendokumentasikan kebutuhan fungsional, non-fungsional, aktor, dan risiko awal.
- **Fase B (Perencanaan):** Menetapkan ruang lingkup, Work Breakdown Structure (WBS), jadwal (Gantt Chart), alokasi sumber daya, strategi komunikasi, dan rencana mitigasi risiko.
- **Fase C (Analisis):** Memodelkan proses bisnis dan aliran data sistem menggunakan DFD, Use Case Diagram, Activity Diagram, dan Flowchart.
- **Fase D (Desain Sistem):** Merancang arsitektur aplikasi, skema basis data (ERD, Kamus Data, Trigger), Class Diagram, Sequence Diagram, desain antarmuka, dan desain keamanan.
- **Fase E (Implementasi):** Menyiapkan lingkungan server lokal (XAMPP), menerapkan skema database MySQL, dan mengimplementasikan kode PHP/HTML/CSS/JS.
- **Fase F (Uji Coba):** Melakukan pengujian fungsional (Black-Box Testing), pengujian keamanan, regresi, serta User Acceptance Testing (UAT).
- **Fase G (Implementasi & Integrasi):** Mengintegrasikan seluruh modul (Publik, Auth, Pelanggan, Admin) serta skrip migrasi database dan memverifikasi alur lintas modul.
- **Fase H (Pelatihan Pengguna & Pemeliharaan):** Melaksanakan pelatihan bagi Admin dan Pelanggan menggunakan User Manual serta menetapkan prosedur pemeliharaan.

---

## A.4 Pemangku Kepentingan (*Stakeholder*)

| Kode | Pemangku Kepentingan | Peran & Kepentingan dalam Sistem | Hak Akses |
|------|----------------------|----------------------------------|-----------|
| SH-01 | **Publik / Pengunjung Umum** | Pihak eksternal (pengirim atau penerima) yang ingin melacak status dan riwayat perjalanan paket secara cepat tanpa membuat akun. | Publik (tanpa login): `index.php`, `tracking.php` |
| SH-02 | **Pelanggan Terdaftar** | Pelanggan yang memiliki akun di sistem untuk memantau seluruh paket miliknya secara terpusat melalui dashboard dan pencarian resi pribadi. | Role `pelanggan`: `pelanggan/dashboard.php`, `pelanggan/lacak.php`, `pelanggan/detail_pengiriman.php` |
| SH-03 | **Administrator (Admin)** | Staf operasional CV Gunung Putri Sukses Jaya yang bertugas menginput data pengiriman, menautkan akun pelanggan, memperbarui status/riwayat, memantau pelanggan, dan melihat laporan. | Role `admin`: seluruh halaman di folder `admin/` |
| SH-04 | **Pimpinan / Manajemen** | Pihak yang berkepentingan terhadap ringkasan operasional dan laporan status pengiriman untuk evaluasi layanan. | Melalui laporan yang disajikan Admin (`admin/laporan.php`) |
| SH-05 | **Tim Pengembang** | Mahasiswa pengembang yang bertanggung jawab atas analisis, desain, implementasi, pengujian, dan penyusunan dokumentasi sistem. | Akses penuh ke kode sumber dan basis data (`db_tracking_resi`) |

---

## A.5 Kebutuhan Aktor, Input, Proses, Output, dan Antarmuka

### A.5.1 Matriks Kebutuhan Aktor
| Aktor | Deskripsi Tugas & Kebutuhan Utama |
|-------|-----------------------------------|
| **Publik** | Memasukkan nomor resi pada halaman utama (`index.php`), melihat hasil status paket terkini, informasi pengirim/penerima/rute, serta linimasa riwayat perjalanan di `tracking.php`. |
| **Pelanggan** | Melakukan registrasi akun baru, login ke portal pelanggan, melihat ringkasan dan daftar paket miliknya di dashboard, mencari resi khusus milik akunnya sendiri, melihat detail dan linimasa paket, serta logout. |
| **Admin** | Login ke panel admin, memantau ringkasan jumlah paket per status dan 5 pengiriman terbaru di dashboard, menambah dan mengubah data pengiriman, menautkan pengiriman ke akun pelanggan, memperbarui status utama dan menambah catatan riwayat perjalanan, mencari dan melihat detail pelanggan beserta daftar paketnya, melihat laporan pengiriman, serta logout. |

### A.5.2 Kebutuhan Input, Proses, Output, dan Antarmuka
| Aspek | Rincian Kebutuhan |
|-------|-------------------|
| **Kebutuhan Input** | 1. **Pelacakan Publik:** `tracking_number` (4–50 karakter, alfanumerik dan tanda hubung `-`).<br>2. **Registrasi Pelanggan:** `nama` (maks. 100 karakter), `username` (3–50 karakter, huruf/angka/`.`/`_`/`-`), `telepon` (8–15 digit), `password` (8–72 karakter), `konfirmasi_password`, dan `csrf_token`.<br>3. **Login (Admin & Pelanggan):** `username` dan `password`.<br>4. **Data Pengiriman (Admin):** `pelanggan_id` (opsional), `nama_pengirim`, `telepon_pengirim`, `alamat_pengirim`, `nama_penerima`, `telepon_penerima`, `alamat_penerima`, `kota_asal`, `kota_tujuan`, `layanan`, `berat`, `biaya`, `tanggal_pengiriman`, `estimasi_tiba`, dan `status`.<br>5. **Update Status & Riwayat (Admin):** `pengiriman_id`, `status` (riwayat, maks. 100 karakter), `status_utama` (opsional: `menunggu`/`dalam perjalanan`/`berhasil`/`bermasalah`), `lokasi` (maks. 100 karakter), `keterangan` (maks. 5000 karakter), `waktu_kejadian`, dan `csrf_token`.<br>6. **Pencarian Pelanggan (Admin):** kata kunci `nama` atau `username`. |
| **Kebutuhan Proses** | 1. Validasi format masukan, panjang karakter, dan verifikasi token CSRF pada form sensitif.<br>2. Hashing password menggunakan `password_hash(..., PASSWORD_DEFAULT)` dan verifikasi dengan `password_verify()`.<br>3. Manajemen sesi PHP dengan regenerasi ID sesi dan batas waktu tidak aktif (*inactivity timeout*) 1.800 detik (30 menit).<br>4. Pembangkitan nomor resi unik otomatis dengan awalan `RESI-` (`uniqid('RESI-')`).<br>5. Penautan pengiriman lama ke akun pelanggan baru secara otomatis melalui helper `tracking_link_legacy_shipments()`.<br>6. Transaksi basis data (`BEGIN` / `FOR UPDATE` / `COMMIT`) saat memperbarui status utama dan menyisipkan riwayat perjalanan.<br>7. Rekapitulasi statistik status paket untuk dashboard admin dan laporan. |
| **Kebutuhan Output** | 1. Halaman detail pelacakan publik beserta linimasa riwayat.<br>2. Dashboard pelanggan dan halaman detail paket milik pelanggan.<br>3. Dashboard admin (4 kartu metrik status + tabel 5 pengiriman terbaru).<br>4. Tabel daftar pengiriman, daftar pelanggan, detail pelanggan, dan tabel laporan pengiriman.<br>5. Notifikasi status berhasil/gagal yang informatif pada setiap aksi. |
| **Kebutuhan Antarmuka** | Antarmuka web responsif menggunakan HTML5, CSS3 kustom (`assets/css/style.css`), JavaScript (`assets/js/app.js`), serta ikon SVG inline tanpa ketergantungan pada library eksternal seperti Bootstrap JS. Navigasi menggunakan sidebar terpisah untuk Admin (`includes/sidebar.php`) dan Pelanggan (`includes/customer_sidebar.php`). |

---

## A.6 Klasifikasi & Spesifikasi Kebutuhan

### A.6.1 Kebutuhan Fungsional (`K001`–`K013`)
| ID | Nama Kebutuhan | Deskripsi Rinci | Aktor | Prioritas | Kriteria Penerimaan (*Acceptance Criteria*) |
|----|----------------|-----------------|-------|-----------|---------------------------------------------|
| **K001** | Pelacakan Resi Publik | Sistem menyediakan form pencarian nomor resi di halaman utama tanpa mengharuskan pengguna login. | Publik | Tinggi | Resi valid menampilkan data pengiriman & linimasa; resi tidak ada menampilkan pesan "Nomor resi tidak ditemukan." |
| **K002** | Registrasi Akun Pelanggan | Sistem menyediakan form pendaftaran akun baru bagi pelanggan dengan validasi lengkap dan proteksi CSRF. | Publik / Pelanggan | Tinggi | Akun tersimpan di tabel `users` dengan `role = 'pelanggan'` dan password ter-hash; duplikat username ditolak. |
| **K003** | Autentikasi Login & Logout | Sistem menyediakan halaman login terpisah untuk Admin (`auth/login.php`) dan Pelanggan (`auth/login_pelanggan.php`), serta fitur logout (`auth/logout.php`). | Admin, Pelanggan | Tinggi | Kredensial valid mengarahkan ke dashboard sesuai role; kredensial salah ditolak; logout menghancurkan sesi. |
| **K004** | Dashboard Pelanggan | Sistem menampilkan ringkasan dan daftar paket yang tertaut dengan akun pelanggan yang sedang login. | Pelanggan | Tinggi | Hanya paket dengan `pelanggan_id` milik user tersebut yang ditampilkan. |
| **K005** | Lacak Resi Milik Pelanggan | Pelanggan dapat mencari nomor resi di portal pelanggan, terbatas hanya pada paket miliknya sendiri. | Pelanggan | Tinggi | Pencarian resi milik sendiri mengarah ke detail; resi milik orang lain menampilkan pesan "Nomor resi tidak ditemukan pada akun Anda." |
| **K006** | Detail & Timeline Paket (Pelanggan) | Pelanggan dapat melihat rincian pengirim, penerima, biaya, estimasi, dan riwayat perjalanan paket miliknya. | Pelanggan | Sedang | Data tampil lengkap dan riwayat terurut kronologis terbaru (`ORDER BY waktu DESC`). |
| **K007** | Dashboard Admin | Sistem menampilkan jumlah paket untuk 4 status (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`) dan 5 pengiriman terbaru. | Admin | Tinggi | Angka metrik sesuai dengan jumlah baris pada tabel `pengiriman`. |
| **K008** | Tambah Data Pengiriman | Admin dapat menginput pengiriman baru; sistem membuat nomor resi unik `RESI-...` dengan status awal `menunggu` dan opsi penautan `pelanggan_id`. | Admin | Tinggi | Data tersimpan di `pengiriman`; akun non-pelanggan ditolak oleh validasi aplikasi dan trigger DB. |
| **K009** | Ubah Data Pengiriman | Admin dapat mengedit rincian pengiriman termasuk pengirim, penerima, kota, layanan, berat, biaya, tanggal, estimasi, dan status. | Admin | Sedang | Perubahan tersimpan dan langsung terlihat pada halaman detail dan pelacakan. |
| **K010** | Daftar & Detail Pengiriman (Admin) | Admin dapat melihat seluruh daftar pengiriman serta membuka halaman detail lengkap beserta linimasa riwayat. | Admin | Tinggi | Seluruh baris tabel `pengiriman` tampil rapi dan tombol detail mengarah ke ID yang tepat. |
| **K011** | Update Status & Riwayat Pengiriman | Admin dapat menambahkan catatan riwayat baru (status riwayat, lokasi, keterangan, waktu) sekaligus memperbarui status utama paket. | Admin | Tinggi | Tersimpan dalam satu transaksi database; riwayat langsung muncul di detail admin, pelanggan, dan publik. |
| **K012** | Manajemen & Pencarian Pelanggan | Admin dapat melihat daftar akun pelanggan, mencari berdasarkan nama atau username, dan melihat detail paket milik pelanggan tersebut. | Admin | Sedang | Pencarian memfilter daftar sesuai kata kunci; halaman detail menampilkan seluruh pengiriman pelanggan terkait. |
| **K013** | Laporan Pengiriman | Admin dapat melihat halaman ringkasan laporan operasional seluruh pengiriman paket. | Admin | Sedang | Tabel laporan menampilkan ID, nomor resi, pengirim, penerima, status, dan tanggal pengiriman. |

### A.6.2 Kebutuhan Non-Fungsional (`NF01`–`NF08`)
| ID | Kategori | Deskripsi Kebutuhan | Target Implementasi |
|----|----------|---------------------|---------------------|
| **NF01** | Keamanan Kredensial | Password pengguna tidak boleh disimpan dalam bentuk teks polos (*plaintext*). | Menggunakan `password_hash()` (`PASSWORD_DEFAULT`) dan `password_verify()`. |
| **NF02** | Manajemen Sesi | Sesi pengguna harus berakhir secara otomatis apabila tidak ada aktivitas dalam jangka waktu tertentu. | Timeout sesi **1.800 detik (30 menit)** di `includes/auth_session.php` serta pengiriman header anti-cache (`no-store`). |
| **NF03** | Kontrol Akses (Otorisasi) | Setiap halaman internal wajib memverifikasi role pengguna di sisi server. | `tracking_require_role('admin', ...)` dan `tracking_require_role('pelanggan', ...)`. |
| **NF04** | Proteksi CSRF | Form kritikal harus dilindungi dari serangan *Cross-Site Request Forgery*. | Token acak 64 karakter heksadesimal (`bin2hex(random_bytes(32))`) diverifikasi dengan `hash_equals()` pada registrasi dan update status. |
| **NF05** | Keamanan Query & Output | Aplikasi harus aman dari SQL Injection dan Cross-Site Scripting (XSS). | Seluruh query berparameter menggunakan **PDO Prepared Statement**; output HTML menggunakan `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`. |
| **NF06** | Integritas Basis Data | Relasi antara akun pelanggan dan data pengiriman harus terjaga di tingkat basis data. | Foreign key (`ON DELETE SET NULL`, `ON DELETE CASCADE`) dan 3 trigger (`trg_pengiriman_pelanggan_insert`, `trg_pengiriman_pelanggan_update`, `trg_users_keep_pelanggan_role`). |
| **NF07** | Usabilitas & Kompatibilitas | Antarmuka harus responsif, konsisten, dan mudah dipahami di browser desktop maupun mobile. | CSS kustom responsif (`assets/css/style.css`), navigasi sidebar jelas, tanpa ketergantungan CDN JS berat. |
| **NF08** | Lingkungan Operasional | Sistem dapat dijalankan pada lingkungan server web lokal standar tanpa konfigurasi rumit. | Berjalan di paket **XAMPP** (Apache, PHP, MySQL/MariaDB) dengan `config/database.php`. |

---

## A.7 Tinjauan & Validasi Kebutuhan

Validasi kebutuhan dilakukan untuk memastikan tidak ada kebutuhan yang saling bertentangan, ambigu, atau di luar jangkauan implementasi. Metode validasi yang digunakan adalah:
1. **Peninjauan Bersama Tim (*Peer Review*):** Memeriksa kesesuaian antara daftar kebutuhan K001–K013 dengan alur bisnis pengiriman barang di CV Gunung Putri Sukses Jaya.
2. **Pemetaan Keterlacakan (*Traceability Check*):** Memastikan setiap kebutuhan fungsional memiliki pasangan Use Case pada Fase C dan kasus uji Black-Box pada Fase F.
3. **Persetujuan Baseline:** Daftar kebutuhan disepakati bersama dosen pengampu/pembimbing proyek pada `[ISI TANGGAL VALIDASI]`.

---

## A.8 Analisis Risiko Tahap Kebutuhan

| Kode Risiko | Deskripsi Risiko | Dampak | Kemungkinan | Strategi Mitigasi |
|-------------|------------------|--------|-------------|-------------------|
| **RK-A01** | Perubahan ruang lingkup kebutuhan di tengah pengerjaan (*scope creep*). | Tinggi | Sedang | Mengunci daftar K001–K013 sebagai baseline sebelum masuk fase desain. |
| **RK-A02** | Perbedaan persepsi alur penautan pengiriman lama ke akun pelanggan baru. | Sedang | Sedang | Menyepakati aturan pencocokan (nomor telepon ternormalisasi lalu nama unik) serta opsi penautan manual oleh Admin. |
| **RK-A03** | Ketidaksesuaian format data antara masukan pengguna dan tipe kolom MySQL. | Sedang | Rendah | Menetapkan panjang maksimal dan aturan validasi sejak fase identifikasi kebutuhan. |

---

## A.9 Kesimpulan Fase Identifikasi Kebutuhan

Tahap identifikasi kebutuhan telah berhasil merumuskan **13 kebutuhan fungsional (`K001`–`K013`)** dan **8 kebutuhan non-fungsional (`NF01`–`NF08`)** yang melayani **3 aktor utama** (Publik, Pelanggan, dan Admin). Seluruh kebutuhan ini menjadi fondasi utama untuk penyusunan jadwal dan perencanaan proyek pada Fase B.

---

## Lampiran A — Hasil Wawancara Kebutuhan (Template)

> **Petunjuk Pengisian:** Lengkapi nama narasumber, tanggal wawancara, serta ringkasan jawaban hasil diskusi/simulasi wawancara kelompok Anda.

- **Narasumber:** `[ISI NAMA & JABATAN NARASUMBER, misal: Staf Admin Operasional CV Gunung Putri Sukses Jaya]`
- **Tanggal Wawancara:** `[ISI TANGGAL]`
- **Pewawancara:** Miftah Rafli Nuryatama & Haris Saifullah Siddiq

| No | Pertanyaan Wawancara | Ringkasan Jawaban Narasumber |
|----|----------------------|------------------------------|
| 1 | Bagaimana proses pencatatan dan pelacakan pengiriman paket yang berjalan saat ini? | `[ISI JAWABAN]` |
| 2 | Kendala apa yang paling sering dialami admin saat melayani pertanyaan status paket dari pelanggan? | `[ISI JAWABAN]` |
| 3 | Data apa saja yang wajib dicatat ketika menerima paket baru dari pengirim? | `[ISI JAWABAN]` |
| 4 | Bagaimana sistem penomoran resi yang diinginkan agar tidak terjadi duplikasi? | `[ISI JAWABAN]` |
| 5 | Apakah masyarakat umum/penerima perlu login untuk melacak satu nomor resi? | `[ISI JAWABAN]` |
| 6 | Fitur apa saja yang dibutuhkan jika pelanggan tetap mendaftar dan memiliki akun sendiri? | `[ISI JAWABAN]` |
| 7 | Status utama apa saja yang perlu ditampilkan untuk menggambarkan kondisi paket? | `[ISI JAWABAN]` |
| 8 | Informasi detail apa yang harus ada pada setiap pembaruan riwayat perjalanan paket? | `[ISI JAWABAN]` |
| 9 | Siapa saja yang berhak menambah pengiriman dan memperbarui status paket? | `[ISI JAWABAN]` |
| 10 | Apakah admin perlu melihat riwayat seluruh paket yang dimiliki oleh satu pelanggan tertentu? | `[ISI JAWABAN]` |
| 11 | Laporan operasional seperti apa yang dibutuhkan dari sistem ini? | `[ISI JAWABAN]` |
| 12 | Apakah ada kebutuhan pencetakan atau tampilan ringkasan status di halaman awal admin? | `[ISI JAWABAN]` |
| 13 | Bagaimana harapan terkait keamanan akun admin dan akun pelanggan? | `[ISI JAWABAN]` |
| 14 | Jika pengguna lupa logout di komputer operasional, apakah diperlukan batas waktu sesi otomatis? | `[ISI JAWABAN]` |
| 15 | Perangkat apa yang akan digunakan admin dan pelanggan untuk mengakses sistem? | `[ISI JAWABAN]` |
| 16 | Fitur apa yang belum menjadi prioritas saat ini (di luar ruang lingkup versi pertama)? | `[ISI JAWABAN]` |
| 17 | Apa harapan utama terhadap sistem tracking resi berbasis website ini setelah diterapkan? | `[ISI JAWABAN]` |
