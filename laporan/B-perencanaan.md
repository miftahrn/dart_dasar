# B. Dokumentasi Proses Perencanaan

## B.1 Tujuan Perencanaan
Tahap perencanaan bertujuan menetapkan arah kerja, batasan ruang lingkup, struktur rincian pekerjaan (*Work Breakdown Structure*), jadwal pelaksanaan, alokasi sumber daya, pembagian peran tim, rencana manajemen risiko, strategi komunikasi, serta kriteria keberhasilan proyek **Sistem Informasi Tracking Resi Berbasis Website** agar selesai tepat waktu dan memenuhi seluruh standar dokumen Teknik Dokumentasi.

---

## B.2 Ruang Lingkup Proyek

### B.2.1 Dalam Ruang Lingkup (*In-Scope*)
1. **Modul Pelacakan Publik:** Halaman utama (`index.php`) dan halaman hasil pelacakan (`tracking.php`) tanpa memerlukan login.
2. **Modul Autentikasi & Akun:** Registrasi pelanggan (`auth/registrasi_pelanggan.php`), login pelanggan (`auth/login_pelanggan.php`), login admin (`auth/login.php`), dan logout (`auth/logout.php`) dengan manajemen sesi dan timeout 30 menit.
3. **Modul Portal Pelanggan:** Dashboard pelanggan (`pelanggan/dashboard.php`), pencarian resi milik sendiri (`pelanggan/lacak.php`), dan halaman detail/linimasa paket (`pelanggan/detail_pengiriman.php`).
4. **Modul Administrasi:** Dashboard ringkasan status (`admin/dashboard.php`), daftar pengiriman (`admin/pengiriman.php`), tambah pengiriman (`admin/tambah_pengiriman.php`), ubah pengiriman (`admin/edit_pengiriman.php`), detail pengiriman (`admin/detail_pengiriman.php`), update status & riwayat (`admin/update_status.php`), daftar & pencarian pelanggan (`admin/pelanggan.php`), detail pelanggan (`admin/detail_pelanggan.php`), dan laporan pengiriman (`admin/laporan.php`).
5. **Basis Data & Migrasi:** Skema `db_tracking_resi` (`users`, `pengiriman`, `riwayat_pengiriman`), 3 trigger integritas, serta skrip migrasi (`migrations/20261201_customer_accounts.sql` dan `migrations/20261203_pelanggan_id.sql`).
6. **Dokumentasi Lengkap:** Portofolio fase A–H, User Manual Book, dan Daftar Pustaka.

### B.2.2 Di Luar Ruang Lingkup (*Out-of-Scope*)
1. Integrasi gateway pembayaran (*payment gateway*) secara online.
2. Integrasi API pihak ketiga dari ekspedisi eksternal (JNE, J&T, SiCepat, dsb.) atau pelacakan GPS kurir secara *real-time*.
3. Notifikasi otomatis melalui WhatsApp Gateway, SMS, atau Email SMTP.
4. Aplikasi mobile native (Android/iOS).

---

## B.3 Latar Belakang Perencanaan
Berdasarkan kompleksitas sistem yang terdiri dari 3 aktor, 3 tabel inti basis data, dan 17 halaman antarmuka web berbasis PHP Native dan MySQL, dibutuhkan perencanaan terstruktur agar pekerjaan antara penyusunan kode aplikasi dan penyusunan portofolio dokumentasi berjalan seiring. Tanpa jadwal dan pembagian tugas yang jelas, terdapat risiko keterlambatan pada salah satu fase Waterfall yang dapat menghambat penyelesaian laporan akhir.

---

## B.4 Work Breakdown Structure (WBS)

| Kode WBS | Paket Kerja | Deskripsi Aktivitas | Output / Artefak |
|----------|-------------|---------------------|------------------|
| **1.0** | **Inisiasi & Identifikasi Kebutuhan** | Studi kasus, wawancara/observasi, perumusan kebutuhan fungsional & non-fungsional | Dokumen Fase A |
| **2.0** | **Perencanaan Proyek** | Penentuan ruang lingkup, penyusunan WBS, Gantt Chart, analisis risiko, rencana komunikasi | Dokumen Fase B |
| **3.0** | **Analisis Sistem** | Pembuatan DFD Level 0–2, Use Case Diagram & deskripsi, Activity Diagram, Flowchart | Dokumen Fase C |
| **4.0** | **Desain Sistem** | Arsitektur aplikasi, ERD, Kamus Data, Class Diagram, Sequence Diagram, desain UI & keamanan | Dokumen Fase D |
| **5.0** | **Implementasi** | Instalasi XAMPP, pembuatan database & trigger, pengkodean modul Publik, Auth, Pelanggan, Admin | Aplikasi Web + Dokumen Fase E |
| **6.0** | **Pengujian (*Testing*)** | Penyusunan skenario Black-Box, uji keamanan, uji regresi, pencatatan temuan & UAT | Dokumen Fase F |
| **7.0** | **Integrasi & Penerapan** | Uji keterpaduan antar modul, verifikasi migrasi DB, penyusunan SOP pemeliharaan | Dokumen Fase G |
| **8.0** | **Pelatihan & Penutupan** | Penyusunan User Manual Book, pelaksanaan pelatihan/demo, evaluasi kuis, finalisasi laporan | Dokumen Fase H + User Manual |

---

## B.5 Jadwal Proyek (*Gantt Chart*)

Jadwal disusun dengan estimasi durasi **8 minggu** mengikuti alur sekuensial SDLC Waterfall *(sesuaikan tanggal aktual pelaksanaan kelompok Anda)*:

```mermaid
gantt
    title Jadwal Pelaksanaan Proyek Tracking Resi (SDLC Waterfall)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Fase Persiapan
    A. Identifikasi Kebutuhan      :a1, 2026-10-05, 7d
    B. Perencanaan Proyek          :a2, after a1, 5d
    section Fase Perancangan
    C. Analisis Sistem             :b1, after a2, 7d
    D. Desain Sistem               :b2, after b1, 10d
    section Fase Pembangunan
    E. Implementasi Sistem         :c1, after b2, 14d
    F. Uji Coba (Black-Box & UAT)  :c2, after c1, 7d
    G. Integrasi & Penerapan       :c3, after c2, 5d
    section Fase Penutup
    H. Pelatihan & User Manual     :d1, after c3, 5d
```

| Fase | Kegiatan Utama | Durasi | Perkiraan Tanggal | Status |
|------|----------------|--------|-------------------|--------|
| A | Identifikasi Kebutuhan | 7 hari | Minggu 1 | `[ISI]` |
| B | Perencanaan Proyek | 5 hari | Minggu 2 | `[ISI]` |
| C | Analisis Sistem | 7 hari | Minggu 2–3 | `[ISI]` |
| D | Desain Sistem | 10 hari | Minggu 3–4 | `[ISI]` |
| E | Implementasi Kode & DB | 14 hari | Minggu 5–6 | `[ISI]` |
| F | Pengujian & UAT | 7 hari | Minggu 7 | `[ISI]` |
| G | Integrasi & Penerapan | 5 hari | Minggu 8 | `[ISI]` |
| H | Pelatihan & Finalisasi Dokumen | 5 hari | Minggu 8 | `[ISI]` |

---

## B.6 Estimasi Sumber Daya & Anggaran

### B.6.1 Sumber Daya Perangkat Keras & Lunak
| Kategori | Spesifikasi Minimum | Keterangan |
|----------|---------------------|------------|
| **Perangkat Keras** | Laptop/PC Prosesor Dual Core / i3+, RAM ≥ 4 GB, Penyimpanan kosong ≥ 2 GB | Digunakan untuk pengembangan, server lokal XAMPP, dan pengujian. |
| **Perangkat Lunak Server** | XAMPP (Apache Web Server, PHP 7.4+/8.x, MySQL / MariaDB, phpMyAdmin) | Lisensi open-source / gratis. |
| **Alat Pengembangan** | Visual Studio Code, Git, Browser (Chrome/Edge/Firefox) | Lisensi gratis. |
| **Alat Dokumentasi & Diagram** | Google Docs / Microsoft Word, Mermaid Live, PlantUML | Lisensi gratis. |

### B.6.2 Estimasi Anggaran Proyek
| No | Komponen Biaya | Estimasi Biaya | Keterangan |
|----|----------------|----------------|------------|
| 1 | Lisensi Perangkat Lunak (XAMPP, VS Code, PHP, MySQL) | Rp 0 | Menggunakan perangkat lunak *open-source* |
| 2 | Biaya Operasional Internet & Riset | `[ISI, misal: Rp 100.000]` | Kuota internet selama pengembangan & sinkronisasi |
| 3 | Biaya Cetak / Penjilidan Laporan (jika diminta fisik) | `[ISI, misal: Rp 50.000 / Opsional]` | Jika pengumpulan dalam bentuk PDF, Rp 0 |
| **Total Estimasi** | | **`[ISI TOTAL]`** | |

---

## B.7 Pembagian Tugas Tim

| No | Nama Anggota | NIM | Peran Utama | Tanggung Jawab Spesifik |
|----|--------------|-----|-------------|-------------------------|
| 1 | **Miftah Rafli Nuryatama** | `124230098` | Koordinator Proyek, Arsitek Basis Data & Backend | Penyusunan skema database & trigger, integrasi modul PHP, desain teknis, serta koordinasi sinkronisasi dokumentasi. |
| 2 | **Haris Saifullah Siddiq** | `124230119` | Analis Sistem, Desainer UI & Penjamin Kualitas | Pemodelan diagram (DFD, Use Case, Activity), penyusunan skenario Black-Box Testing & UAT, pengambilan screenshot, dan penyusunan User Manual. |

*(Pembagian di atas dapat disesuaikan kembali sesuai kesepakatan internal kelompok).*

---

## B.8 Manajemen Risiko Proyek

| Kode | Risiko | Kategori | Probabilitas | Dampak | Rencana Mitigasi | Rencana Kontingensi |
|------|--------|----------|--------------|--------|------------------|---------------------|
| **RM-01** | Keterlambatan penyelesaian satu fase Waterfall. | Jadwal | Sedang | Tinggi | Monitoring progres mingguan dan menetapkan target per sub-bab. | Menambah jam kerja kelompok pada akhir pekan untuk mengejar ketertinggalan. |
| **RM-02** | Perbedaan versi kode atau konflik file antar anggota. | Teknis | Sedang | Sedang | Menggunakan repositori Git dengan pesan commit yang jelas. | Melakukan merge manual dan backup berkala sebelum perubahan besar. |
| **RM-03** | Ketidaksesuaian diagram dokumentasi dengan kode aktual. | Kualitas | Sedang | Tinggi | Menulis diagram dan kamus data langsung berdasarkan `database.schema.sql` dan file PHP aktual. | Melakukan audit silang sebelum pengumpulan akhir. |
| **RM-04** | Kerusakan atau kehilangan data uji di MySQL lokal. | Teknis | Rendah | Sedang | Menyimpan skema bersih di `database.schema.sql` dan skrip migrasi terpisah. | Melakukan re-import skema di phpMyAdmin dan membuat ulang akun/data uji. |
| **RM-05** | Anggota tim sakit atau berhalangan hadir saat presentasi/uji. | SDM | Rendah | Sedang | Dokumentasi disusun kolaboratif di Google Docs agar kedua anggota menguasai seluruh materi. | Anggota lain membackup presentasi bagian yang bersangkutan. |

---

## B.9 Strategi Komunikasi Tim

| Jenis Komunikasi | Media | Frekuensi | Peserta | Tujuan |
|------------------|-------|-----------|---------|--------|
| Koordinasi Harian | Grup WhatsApp / Chat | Harian (fleksibel) | Seluruh Anggota | Update progres cepat dan kendala teknis harian. |
| Rapat Evaluasi Mingguan | Tatap Muka / Google Meet | 1x per minggu | Seluruh Anggota | Review hasil fase yang selesai dan pembagian target minggu berikutnya. |
| Kolaborasi Dokumen | Google Docs & GitHub/Git | Berkelanjutan | Seluruh Anggota | Penulisan laporan bersama dan sinkronisasi kode sumber. |
| Konsultasi Dosen | Kelas / Bimbingan | Sesuai jadwal kuliah | Tim & Dosen Pengampu | Validasi kesesuaian format portofolio dan review progres. |

---

## B.10 Kriteria Keberhasilan Proyek
Proyek dinyatakan berhasil apabila memenuhi seluruh kriteria berikut:
1. **Kelengkapan Fungsional:** Seluruh 13 kebutuhan fungsional (`K001`–`K013`) dan fitur keamanan non-fungsional (`NF01`–`NF08`) berjalan baik pada server lokal XAMPP.
2. **Keandalan Basis Data:** Skema `db_tracking_resi` dapat diimpor ulang secara bersih melalui `database.schema.sql` serta seluruh relasi dan trigger bekerja tanpa error.
3. **Kelengkapan Portofolio Dokumentasi:** Seluruh dokumen dari Fase A sampai Fase H, User Manual Book, dan Daftar Pustaka tersusun lengkap dengan diagram teknis dan bukti pengujian.
4. **Kesiapan Presentasi:** Aplikasi dan laporan siap didemonstrasikan pada jadwal presentasi mata kuliah Teknik Dokumentasi.

---

## B.11 Kesimpulan Fase Perencanaan
Fase perencanaan telah menetapkan batas ruang lingkup (*in-scope* dan *out-of-scope*), rincian pekerjaan melalui WBS, estimasi jadwal 8 minggu dalam Gantt Chart, alokasi peran antara dua anggota tim, serta mitigasi risiko. Dokumen ini menjadi pedoman operasional untuk melangkah ke Fase C (Analisis Sistem).
