# Lampiran: User Manual Book — Sistem Tracking Resi

## 1. Petunjuk Umum
Aplikasi diakses lewat browser. Ada tiga jenis pengguna: **Publik**, **Pelanggan**, dan **Admin**.

## 2. Cara Mengakses
Buka `http://localhost/tracking-resi/index.php` (setelah Apache & MySQL XAMPP aktif).
`[Screenshot S01: halaman utama]`

## 3. Panduan Publik
### 3.1 Melacak Paket
1. Di halaman utama, isi **nomor resi**.
2. Klik tombol lacak.
3. Status dan riwayat paket tampil.
`[S02: hasil pelacakan] [S03: resi tidak ditemukan]`

## 4. Panduan Pelanggan
### 4.1 Registrasi
1. Buka halaman registrasi (`auth/registrasi_pelanggan.php`).
2. Isi nama, username (3–50 karakter), telepon (8–15 digit), password (8–72 karakter), konfirmasi password.
3. Kirim formulir.
`[S04]`
### 4.2 Login
Buka `auth/login_pelanggan.php`, isi username & password. `[S05]`
### 4.3 Dashboard
Menampilkan ringkasan paket milik pelanggan. `[S06]`
### 4.4 Lacak Resi
Menu **Lacak** → isi nomor resi milik sendiri → buka detail. `[S07]`
### 4.5 Detail & Timeline
Melihat data paket dan riwayat perjalanan. `[S08]`
### 4.6 Logout
Pilih menu keluar. Sesi juga berakhir otomatis setelah 30 menit tidak aktif.

## 5. Panduan Admin
### 5.1 Login
Buka `auth/login.php`. `[S09]`
### 5.2 Dashboard
Ringkasan jumlah paket per status dan 5 pengiriman terbaru. `[S10]`
### 5.3 Daftar Pengiriman
Menu **Pengiriman**: melihat daftar, detail, edit. `[S11]`
### 5.4 Tambah Pengiriman
Isi data pengirim, penerima, kota asal/tujuan, layanan, berat, biaya, tanggal kirim, estimasi tiba; opsional pilih akun pelanggan. Nomor resi dibuat otomatis. `[S12]`
### 5.5 Edit Pengiriman
Ubah data dan status, simpan. `[S13]`
### 5.6 Detail & Timeline
Melihat data lengkap dan timeline; tombol **Update Status**. `[S14]`
### 5.7 Update Status
Pilih paket, isi status riwayat, status utama (opsional), lokasi, keterangan, waktu kejadian → simpan. `[S15]`
### 5.8 Pelanggan
Daftar pelanggan dengan pencarian nama/username; buka detail untuk melihat paket pelanggan. `[S16, S17]`
### 5.9 Laporan
Menu **Laporan**: tabel pengiriman (ID, resi, pengirim, penerima, status, tanggal). `[S18]`
### 5.10 Logout
Pilih menu keluar.

## 6. Pesan Kesalahan Umum
| Pesan | Penyebab | Solusi |
|-------|----------|--------|
| Nomor resi tidak ditemukan pada akun Anda | Resi bukan milik akun | Periksa nomor resi |
| Username sudah digunakan | Username terpakai | Pilih username lain |
| Sesi formulir tidak valid | Token kedaluwarsa | Muat ulang halaman |
| Login diminta ulang | Sesi 30 menit habis | Login kembali |
