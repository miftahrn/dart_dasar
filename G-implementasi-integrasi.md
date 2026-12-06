# G. Dokumentasi Proses Implementasi dan Integrasi

## G.1 Persiapan
Seluruh modul (auth, pelanggan, admin) dan database sudah tersedia; tahap ini menyatukan dan memverifikasi keterpaduan antar modul.

## G.2 Integrasi Modul
```mermaid
flowchart TD
    subgraph Publik
        IDX[index.php] --> TRK[tracking.php]
    end
    subgraph Auth
        REG[registrasi_pelanggan] --> LP[login_pelanggan]
        LA[login admin]
    end
    subgraph Pelanggan
        PD[dashboard] --- PL[lacak] --- PDT[detail_pengiriman]
    end
    subgraph Admin
        AD[dashboard] --- PG[pengiriman] --- TB[tambah/edit/detail] --- US[update_status]
        AD --- PLG[pelanggan] --- DPL[detail_pelanggan]
        AD --- LAP[laporan]
    end
    LP --> PD
    LA --> AD
    TRK --> DB[(db_tracking_resi)]
    PD --> DB
    AD --> DB
```

## G.3 Integrasi Akun Pelanggan dengan Pengiriman
- Migrasi `20261201_customer_accounts.sql` menyiapkan akun pelanggan.
- Migrasi `20261203_pelanggan_id.sql` menambah kolom `pengiriman.pelanggan_id` (nullable, FK ke `users`), mempertahankan kolom lama `customer_id`, dan menautkan data lama yang memenuhi syarat tanpa menghapus data (pencocokan nomor telepon pengirim ternormalisasi, lalu nama lengkap bila unik).
- Trigger menjaga hanya akun ber-role `pelanggan` yang dapat ditautkan.
- Form tambah/edit pengiriman menulis `pelanggan_id` dan `customer_id` dengan nilai yang sama.

## G.4 Uji Coba Integrasi
| ID | Skenario | Hasil Diharapkan | Hasil Aktual | Status |
|----|----------|------------------|--------------|--------|
| IT01 | Admin tambah paket untuk pelanggan A → login A | Paket tampil di dashboard A | | |
| IT02 | Admin update status → publik lacak resi | Timeline publik memuat riwayat terbaru | | |
| IT03 | Admin update status → pelanggan buka detail | Timeline pelanggan sama dengan admin | | |
| IT04 | Registrasi pelanggan baru → login | Masuk dashboard pelanggan | | |
| IT05 | Tautkan paket ke akun admin (uji trigger via SQL) | Ditolak: "pelanggan_id harus menunjuk akun ber-role pelanggan" | | |
| IT06 | Ubah role akun yang punya paket tertaut menjadi admin (via SQL) | Ditolak oleh trigger | | |
| IT07 | Hapus akun pelanggan | `pelanggan_id` paket menjadi NULL (ON DELETE SET NULL) | | |
| IT08 | Cari pelanggan di admin → buka detail | Daftar paket pelanggan tampil | | |

## G.5 Monitoring & Pemeliharaan
- Cadangkan database berkala (export phpMyAdmin).
- Periksa log error PHP/Apache (koneksi database dicatat lewat `error_log`).
- Terapkan migrasi baru hanya sekali per berkas.

## G.6 Evaluasi
`[ISI setelah uji integrasi dijalankan]`
