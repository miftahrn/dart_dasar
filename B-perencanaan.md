# B. Dokumentasi Proses Perencanaan

## B.1 Tujuan
1. Membangun aplikasi web pelacakan resi untuk Publik, Pelanggan, dan Admin.
2. Menghasilkan dokumentasi lengkap tiap fase SDLC Waterfall.

## B.2 Ruang Lingkup
**Termasuk:** pelacakan publik, registrasi/login pelanggan, dashboard & detail paket pelanggan, login admin, kelola pengiriman, update status/riwayat, kelola pelanggan, laporan pengiriman.
**Tidak termasuk:** pembayaran online, integrasi API kurir pihak ketiga, notifikasi email/SMS, aplikasi mobile native.

## B.3 Latar Belakang Perencanaan
Proyek dikerjakan kelompok `[ISI JUMLAH]` orang dalam `[ISI]` minggu, dengan tumpukan teknologi PHP Native, MySQL, HTML/CSS/JS, dan XAMPP.

## B.4 Jadwal Proyek (contoh — sesuaikan tanggal)
```mermaid
gantt
    title Jadwal Proyek Tracking Resi
    dateFormat  YYYY-MM-DD
    section Persiapan
    Identifikasi Kebutuhan      :a1, 2026-10-05, 7d
    Perencanaan                 :a2, after a1, 5d
    section Perancangan
    Analisis                    :b1, after a2, 7d
    Desain Sistem               :b2, after b1, 10d
    section Pembangunan
    Implementasi                :c1, after b2, 14d
    Uji Coba                    :c2, after c1, 7d
    Integrasi & Penerapan       :c3, after c2, 5d
    section Penutup
    Pelatihan & Dokumentasi     :d1, after c3, 5d
```

## B.5 Sumber Daya
| Jenis | Kebutuhan |
|-------|-----------|
| SDM | `[ISI]` anggota: analis, desainer UI, programmer, penguji, penulis dokumen |
| Hardware | Laptop/PC ≥ 4 GB RAM |
| Software | XAMPP (Apache, PHP, MySQL), editor kode, browser, Git, PlantUML/Mermaid |
| Anggaran | Rp 0 untuk perangkat lunak (open source); biaya lain `[ISI jika ada]` |

## B.6 Pembagian Tugas (template)
| Anggota | Peran |
|---------|-------|
| `[ISI]` | Ketua / koordinator |
| `[ISI]` | Analisis & desain |
| `[ISI]` | Implementasi |
| `[ISI]` | Pengujian & dokumentasi |

## B.7 Manajemen Risiko
| Risiko | Probabilitas | Mitigasi |
|--------|--------------|----------|
| Anggota berhalangan | Sedang | Pembagian tugas cadangan |
| Bug saat integrasi | Sedang | Uji per modul sebelum integrasi |
| Data hilang | Rendah | Versi kode di Git, backup database |

## B.8 Strategi Komunikasi
Grup chat harian, rapat mingguan `[ISI]`, repositori Git bersama.

## B.9 Kriteria Keberhasilan
1. Seluruh kebutuhan K001–K013 berjalan sesuai uji Black-Box.
2. Dokumen A–H dan User Manual lengkap.
3. Aplikasi dapat dipasang ulang dari `database.schema.sql` dan README.

## B.10 Kesimpulan
Perencanaan menetapkan ruang lingkup, jadwal, sumber daya, dan risiko sebagai acuan fase berikutnya.
