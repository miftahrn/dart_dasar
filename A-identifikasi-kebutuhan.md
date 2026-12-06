# A. Dokumentasi Proses Identifikasi Kebutuhan

## A.1 Pendahuluan
Dokumen ini mencatat hasil identifikasi kebutuhan **Sistem Tracking Resi**, aplikasi web untuk mencatat dan melacak status pengiriman paket. Kelompok: `[ISI NAMA KELOMPOK / ANGGOTA / NIM]`.

## A.2 Latar Belakang
Pelacakan paket secara manual (telepon/chat) lambat dan sulit dilacak riwayatnya. Dibutuhkan sistem yang:
1. Membuat nomor resi unik tiap pengiriman.
2. Mencatat riwayat perjalanan paket (status, lokasi, waktu, keterangan).
3. Memungkinkan pelacakan oleh publik (tanpa login) dan oleh pelanggan terdaftar.
4. Memberi admin alat mengelola pengiriman, pelanggan, dan laporan.

Studi kasus: layanan ekspedisi/logistik `[ISI NAMA STUDI KASUS / SIMULASI]`.

## A.3 Metodologi: SDLC Waterfall
Alasan: kebutuhan jelas dan stabil, dokumen dihasilkan berurutan per fase, selaras dengan penilaian mata kuliah Teknik Dokumentasi.

```mermaid
flowchart LR
    A[Identifikasi Kebutuhan] --> B[Perencanaan] --> C[Analisis] --> D[Desain Sistem]
    D --> E[Implementasi] --> F[Uji Coba] --> G[Integrasi & Penerapan] --> H[Pelatihan & Pemeliharaan]
```

## A.4 Pemangku Kepentingan (Stakeholder)
| Aktor | Peran |
|-------|-------|
| Publik (tanpa login) | Melacak paket dengan nomor resi dari halaman utama |
| Pelanggan (akun) | Registrasi, login, melihat dashboard, melacak dan melihat detail paket miliknya |
| Admin | Login, mengelola pengiriman, update status, mengelola/melihat pelanggan, melihat laporan |
| Tim pengembang | Merancang, membangun, menguji, mendokumentasikan |

## A.5 Kebutuhan Aktor
| Aktor | Kebutuhan |
|-------|-----------|
| Publik | Memasukkan nomor resi dan melihat status serta riwayat |
| Pelanggan | Mendaftar akun, login, melihat paket miliknya, melacak resi miliknya |
| Admin | CRUD pengiriman, update status + riwayat, melihat daftar & detail pelanggan, laporan pengiriman |

## A.6 Kebutuhan Input, Proses, Output
| Kategori | Uraian |
|----------|--------|
| Input | Nomor resi; data registrasi (nama, username, telepon, password, konfirmasi); kredensial login; data pengiriman (pengirim, penerima, alamat, kota asal/tujuan, layanan, berat, biaya, tanggal kirim, estimasi tiba, pelanggan tertaut); update status (status riwayat, status utama, lokasi, keterangan, waktu kejadian) |
| Proses | Validasi form, hash password, autentikasi & sesi, pembuatan nomor resi unik, penyimpanan data & riwayat (transaksi), pencarian pelanggan, rekap status |
| Output | Halaman hasil pelacakan, timeline riwayat, dashboard ringkasan status, daftar pengiriman/pelanggan, laporan pengiriman |
| Antarmuka | Web (HTML/CSS/JS) responsif dengan sidebar untuk Admin dan Pelanggan |

## A.7 Klasifikasi & Format Kebutuhan

### Kebutuhan Fungsional
| ID | Kebutuhan | Aktor | Prioritas |
|----|-----------|-------|-----------|
| K001 | Sistem menyediakan pelacakan resi tanpa login | Publik | Tinggi |
| K002 | Sistem menyediakan registrasi akun pelanggan | Pelanggan | Tinggi |
| K003 | Sistem menyediakan login dan logout (Admin & Pelanggan) | Admin, Pelanggan | Tinggi |
| K004 | Pelanggan melihat dashboard dan daftar paket miliknya | Pelanggan | Tinggi |
| K005 | Pelanggan melacak resi hanya pada paket miliknya | Pelanggan | Tinggi |
| K006 | Pelanggan melihat detail & timeline paket | Pelanggan | Sedang |
| K007 | Admin melihat dashboard ringkasan status (menunggu, dalam perjalanan, berhasil, bermasalah) | Admin | Tinggi |
| K008 | Admin menambah pengiriman (nomor resi dibuat otomatis, dapat ditautkan ke akun pelanggan) | Admin | Tinggi |
| K009 | Admin mengubah data pengiriman | Admin | Sedang |
| K010 | Admin melihat daftar dan detail pengiriman beserta timeline | Admin | Tinggi |
| K011 | Admin memperbarui status dan menambah riwayat pengiriman | Admin | Tinggi |
| K012 | Admin melihat/mencari daftar pelanggan dan detailnya | Admin | Sedang |
| K013 | Admin melihat laporan pengiriman | Admin | Sedang |

### Kebutuhan Non-Fungsional
| ID | Kebutuhan |
|----|-----------|
| NF01 | Password disimpan sebagai hash (`password_hash`) |
| NF02 | Sesi otomatis berakhir setelah 30 menit tidak aktif |
| NF03 | Halaman terproteksi berdasarkan role (admin / pelanggan) |
| NF04 | Form sensitif memakai token CSRF (registrasi pelanggan, update status) |
| NF05 | Query memakai prepared statement (PDO); output di-escape `htmlspecialchars` |
| NF06 | Integritas data dijaga relasi foreign key dan trigger database |
| NF07 | Antarmuka mudah digunakan dan berjalan di browser modern |
| NF08 | Berjalan di XAMPP (PHP + MySQL/MariaDB) |

## A.8 Tinjauan & Validasi Kebutuhan
Kebutuhan ditinjau bersama anggota kelompok dan dosen `[ISI]`. Kebutuhan K001–K013 dinyatakan valid bila dapat diuji pada fase F.

## A.9 Risiko
| Risiko | Dampak | Mitigasi |
|--------|--------|----------|
| Kebutuhan berubah di tengah jalan | Jadwal mundur | Baseline kebutuhan disepakati di fase A |
| Data tidak konsisten (akun vs pengiriman) | Paket tidak muncul di akun | Foreign key + trigger |
| Akses tidak sah | Kebocoran data | Role check + sesi timeout |

## A.10 Kesimpulan
Terdapat 13 kebutuhan fungsional dan 8 non-fungsional untuk 3 aktor (Publik, Pelanggan, Admin) dengan 3 tabel utama.

## Lampiran A — Panduan Wawancara (template; isi jawaban asli bila ada)
Narasumber: `[ISI — misal: staf admin ekspedisi / calon pelanggan]`

| No | Pertanyaan | Jawaban |
|----|------------|---------|
| 1 | Bagaimana cara Anda melacak paket saat ini? | `[ISI]` |
| 2 | Informasi apa yang paling dibutuhkan saat pelacakan? | `[ISI]` |
| 3 | Apakah pelacakan perlu login atau cukup nomor resi? | `[ISI]` |
| 4 | Status paket apa saja yang dipakai? | `[ISI]` |
| 5 | Data apa yang dicatat saat paket dibuat? | `[ISI]` |
| 6 | Siapa yang memperbarui status paket? | `[ISI]` |
| 7 | Seberapa sering status diperbarui? | `[ISI]` |
| 8 | Laporan apa yang dibutuhkan pimpinan? | `[ISI]` |
| 9 | Apakah pelanggan perlu akun sendiri? | `[ISI]` |
| 10 | Apa kendala utama proses saat ini? | `[ISI]` |
