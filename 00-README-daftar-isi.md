# Laporan Teknik Dokumentasi — Sistem Tracking Resi

Metode pengembangan: **SDLC Waterfall**. Struktur mengikuti portofolio contoh (bagian A–H + User Manual), disesuaikan dengan project `tracking-resi`.

## Daftar Berkas

| No | Berkas | Isi |
|----|--------|-----|
| 0 | `00-README-daftar-isi.md` | Daftar isi, cara render diagram, catatan pengisian |
| A | `A-identifikasi-kebutuhan.md` | Latar belakang, aktor, kebutuhan fungsional/non-fungsional, wawancara |
| B | `B-perencanaan.md` | Tujuan, ruang lingkup, jadwal (Gantt), risiko, komunikasi |
| C | `C-analisis.md` | DFD, Use Case, Activity Diagram, flowchart, analisis proses |
| D | `D-desain-sistem.md` | Arsitektur, ERD, Class Diagram, kamus data, desain UI, keamanan |
| E | `E-implementasi.md` | Kebutuhan HW/SW, instalasi, konfigurasi, struktur file |
| F | `F-uji-coba.md` | Rencana & kasus uji Black-Box, UAT |
| G | `G-implementasi-integrasi.md` | Integrasi modul, migrasi database, uji integrasi |
| H | `H-pelatihan-pengguna.md` | Jadwal & materi pelatihan per aktor |
| I | `I-user-manual.md` | Buku panduan pengguna (placeholder screenshot) |
| J | `J-daftar-pustaka.md` | Daftar pustaka |
| S | `S-checklist-screenshot.md` | Daftar screenshot yang perlu diambil |

## Cara Render Diagram
- **Mermaid** (blok ```` ```mermaid ````): tempel kode ke https://mermaid.live → Actions → PNG/SVG. Di VS Code juga tampil langsung lewat Markdown Preview (ekstensi *Markdown Preview Mermaid Support*).
- **PlantUML** (blok ```` ```plantuml ````): tempel kode (dari `@startuml` sampai `@enduml`) ke https://www.plantuml.com/plantuml → unduh PNG/SVG.

## Catatan Penting (WAJIB dibaca kelompok)
> [!IMPORTANT]
> Isi teknis (tabel, kolom, fitur, alur) diambil dari kode project. Namun beberapa bagian **bersifat template/simulasi dan harus diisi/disesuaikan kelompok**:
> - Nama anggota, NIM, dosen, tanggal → tanda `[ISI ...]`.
> - Hasil wawancara dan kuesioner UAT → contoh skenario; ganti dengan hasil asli bila ada.
> - Kolom **"Hasil Aktual"** pada tabel uji → dikosongkan; isi setelah kelompok benar-benar menjalankan pengujian.
> - Jadwal & anggaran pada bagian B → perkiraan, sesuaikan dengan kenyataan kelompok.
