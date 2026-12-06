# Laporan Teknik Dokumentasi (Edisi Lengkap) — Sistem Informasi Tracking Resi Berbasis Website

**Judul Laporan:** Perancangan Sistem Informasi Tracking Resi Berbasis Website Menggunakan Metode SDLC Waterfall (Studi Kasus: CV Gunung Putri Sukses Jaya)  
**Mata Kuliah:** Teknik Dokumentasi  
**Program Studi:** Sistem Informasi — Jurusan Informatika, Fakultas Teknik Industri  
**Institusi:** Universitas Pembangunan Nasional "Veteran" Yogyakarta (2026)  
**Anggota Kelompok:**
1. Miftah Rafli Nuryatama (`124230098`)
2. Haris Saifullah Siddiq (`124230119`)

---

## Struktur Folder `docs/laporan-lengkap/`

Dokumen disusun mengikuti kerangka lengkap portofolio **8 tahapan SDLC Waterfall (A–H) + User Manual Book + Daftar Pustaka**, disesuaikan 100% dengan arsitektur, basis data, dan fitur aktual pada project `tracking-resi`.

| Kode | Nama Berkas | Cakupan Materi |
|------|-------------|----------------|
| 00 | `00-README-daftar-isi.md` | Informasi dokumen, daftar berkas, panduan render diagram |
| A | `A-identifikasi-kebutuhan.md` | Pendahuluan, latar belakang, SDLC Waterfall, stakeholder, kebutuhan aktor/I-P-O/antarmuka, K001–K013 & NF01–NF08, validasi, risiko, lampiran 17 pertanyaan wawancara |
| B | `B-perencanaan.md` | Tujuan, ruang lingkup, WBS, jadwal proyek (Gantt Chart), estimasi sumber daya & anggaran, pembagian tugas, manajemen risiko, komunikasi, kriteria keberhasilan |
| C | `C-analisis.md` | Metodologi analisis, DFD Level 0, DFD Level 1, DFD Level 2 (2 proses), proses bisnis berjalan vs usulan, Use Case Diagram (PlantUML) + 14 Use Case Description lengkap, Activity Diagram Swimlane (PlantUML), Flowchart, evaluasi |
| D | `D-desain-sistem.md` | Arsitektur client–server, struktur modul, ERD (Mermaid), Kamus Data 3 tabel + 3 trigger, Class Diagram + deskripsi class/method, Sequence Diagram (4 alur), State Diagram, desain antarmuka 17 halaman, desain keamanan |
| E | `E-implementasi.md` | Spesifikasi HW/SW/jaringan, tugas pra-instalasi, prosedur instalasi XAMPP & MySQL, implementasi skema database, implementasi modul & cuplikan kode terverifikasi, evaluasi |
| F | `F-uji-coba.md` | Rencana pengujian, 26 kasus uji Black-Box terperinci, uji keamanan, uji regresi & kompatibilitas, pelaporan temuan (`delete_pengiriman.php`), lampiran kuesioner UAT 25 pertanyaan |
| G | `G-implementasi-integrasi.md` | Persiapan integrasi, diagram integrasi modul, integrasi migrasi database (`20261201` & `20261203`), 8 kasus uji integrasi, SOP monitoring & pemeliharaan, evaluasi |
| H | `H-pelatihan-pengguna.md` | Tujuan, jadwal pelatihan, metodologi, materi detail per aktor (Admin, Pelanggan, Publik), evaluasi kuis (10 soal + kunci), kesimpulan |
| I | `I-user-manual.md` | Buku Panduan Pengguna (User Manual Book) lengkap step-by-step untuk Publik, Pelanggan, dan Admin + daftar pesan kesalahan |
| J | `J-daftar-pustaka.md` | Daftar pustaka standar rekayasa perangkat lunak & dokumentasi teknis |
| S | `S-checklist-screenshot.md` | Daftar 22 screenshot aplikasi & phpMyAdmin yang harus diambil untuk melengkapi laporan |

---

## Panduan Render Diagram
1. **Diagram Mermaid** (```` ```mermaid ````): Buka **https://mermaid.live**, tempel kode di panel kiri, lalu klik **Actions → Export PNG** (disarankan skala 2x atau resolusi tinggi agar tajam di Google Docs/Word).
2. **Diagram PlantUML** (```` ```plantuml ````): Buka **https://www.plantuml.com/plantuml**, tempel kode mulai `@startuml` hingga `@enduml`, lalu unduh dalam format **PNG**.
3. **Catatan Pengisian Data Kelompok:**
   - Bagian bertanda `[ISI ...]` (seperti tanggal wawancara, jawaban narasumber, dan nilai **Hasil Aktual** pada tabel pengujian Bagian F & G) wajib diisi setelah kelompok menjalankan wawancara/pengujian langsung pada aplikasi.
