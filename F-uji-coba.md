# F. Dokumentasi Proses Uji Coba (Testing)

## F.1 Rencana Pengujian
| Jenis | Tujuan |
|-------|--------|
| Fungsional (Black-Box) | Memastikan tiap fitur sesuai kebutuhan K001–K013 |
| Keamanan | Memastikan proteksi role, sesi, validasi |
| Regresi | Mengulang uji inti setelah perbaikan |
| UAT | Penilaian pengguna terhadap kemudahan dan kesesuaian |

> [!IMPORTANT]
> Kolom **Hasil Aktual** dan **Status** sengaja dikosongkan. Jalankan tiap skenario di aplikasi lalu isi (✔ Berhasil / ✘ Gagal). Jangan menulis hasil sebelum benar-benar diuji.

## F.2 Kasus Uji Black-Box

| ID | Fitur | Skenario | Data Uji | Hasil Diharapkan | Hasil Aktual | Status |
|----|-------|----------|----------|------------------|--------------|--------|
| TC01 | Lacak publik | Resi valid | Nomor resi yang ada | Status & riwayat tampil | | |
| TC02 | Lacak publik | Resi tidak ada | `RESI-XXXX` | Pesan tidak ditemukan | | |
| TC03 | Lacak publik | Resi kosong | (kosong) | Validasi / pesan error | | |
| TC04 | Registrasi | Data valid | Semua field benar | Akun `pelanggan` dibuat | | |
| TC05 | Registrasi | Username duplikat | Username sudah ada | Pesan "Username sudah digunakan" | | |
| TC06 | Registrasi | Password < 8 karakter | `abc123` | Pesan password 8–72 karakter | | |
| TC07 | Registrasi | Konfirmasi tidak cocok | Password ≠ konfirmasi | Pesan tidak cocok | | |
| TC08 | Registrasi | Telepon tidak valid | `12ab` | Pesan nomor telepon tidak valid | | |
| TC09 | Login admin | Kredensial benar | Akun admin | Masuk dashboard admin | | |
| TC10 | Login admin | Kredensial salah | Password salah | Pesan gagal login | | |
| TC11 | Login pelanggan | Kredensial benar | Akun pelanggan | Masuk dashboard pelanggan | | |
| TC12 | Akses | Pelanggan buka halaman admin | URL `admin/dashboard.php` | Ditolak / diarahkan ke login | | |
| TC13 | Akses | Buka halaman tanpa login | URL `admin/...` | Diarahkan ke login | | |
| TC14 | Sesi | Idle > 30 menit | Tunggu / ubah waktu sesi | Sesi berakhir, perlu login ulang | | |
| TC15 | Tambah pengiriman | Data lengkap | Semua field | Resi `RESI-...` dibuat, status `menunggu` | | |
| TC16 | Tambah pengiriman | Tautkan pelanggan | Pilih akun pelanggan | Paket muncul di dashboard pelanggan | | |
| TC17 | Edit pengiriman | Ubah data | Ubah kota tujuan | Data terbarui | | |
| TC18 | Update status | Data valid | Status, lokasi, keterangan | Status utama & riwayat tersimpan | | |
| TC19 | Update status | Lokasi kosong | Lokasi kosong | Pesan lokasi wajib diisi | | |
| TC20 | Update status | Token tidak valid | Hapus/ubah `csrf_token` | Pesan sesi formulir tidak valid | | |
| TC21 | Lacak pelanggan | Resi milik sendiri | Resi akun login | Buka halaman detail | | |
| TC22 | Lacak pelanggan | Resi milik orang lain | Resi akun lain | Pesan tidak ditemukan pada akun | | |
| TC23 | Cari pelanggan | Kata kunci nama | Sebagian nama | Daftar terfilter | | |
| TC24 | Laporan | Buka laporan | — | Tabel pengiriman tampil | | |
| TC25 | Hapus pengiriman | Klik tombol Hapus di daftar pengiriman | Pilih satu paket | Paket terhapus | | |
| TC26 | Logout | Klik logout | — | Sesi berakhir, ke halaman login | | |

> Catatan pengamatan kode: tombol **Hapus** di `admin/pengiriman.php` mengarah ke `delete_pengiriman.php`, tetapi berkas tersebut **tidak ada** di folder `admin/` pada daftar berkas project saat dokumen ini disusun. TC25 diperkirakan gagal sampai fitur hapus dibuat. Verifikasi dengan menjalankannya, lalu catat sebagai temuan di F.4.

## F.3 Pengujian Keamanan (ringkas)
| Aspek | Cara uji |
|-------|----------|
| SQL Injection | Isi `' OR '1'='1` pada nomor resi / login |
| XSS | Isi `<script>alert(1)</script>` pada nama/keterangan, pastikan tampil sebagai teks |
| Akses antar-role | Lihat TC12, TC13 |
| Sesi | Lihat TC14 |

## F.4 Pelaporan Hasil & Tindak Perbaikan
| No | Temuan | Tingkat | Perbaikan | Status uji ulang |
|----|--------|---------|-----------|------------------|
| 1 | `[ISI hasil uji TC25 / lainnya]` | | | |

## F.5 Regresi & Uji Ulang
Ulangi TC01, TC09, TC11, TC15, TC18, TC21 setelah setiap perbaikan.

## F.6 Kesimpulan
`[ISI setelah pengujian: jumlah kasus uji, berhasil, gagal]`

## Lampiran F — Kuesioner UAT (template, skala 1–5)
Responden: `[ISI nama / peran]`

| No | Pernyataan | 1 | 2 | 3 | 4 | 5 |
|----|------------|---|---|---|---|---|
| 1 | Halaman pelacakan mudah digunakan | | | | | |
| 2 | Informasi status paket jelas | | | | | |
| 3 | Timeline riwayat mudah dipahami | | | | | |
| 4 | Proses registrasi mudah | | | | | |
| 5 | Proses login mudah | | | | | |
| 6 | Dashboard menampilkan informasi yang dibutuhkan | | | | | |
| 7 | Admin mudah menambah pengiriman | | | | | |
| 8 | Admin mudah memperbarui status | | | | | |
| 9 | Laporan sesuai kebutuhan | | | | | |
| 10 | Tampilan menarik dan konsisten | | | | | |
| 11 | Aplikasi cepat diakses | | | | | |
| 12 | Secara keseluruhan puas dengan aplikasi | | | | | |
