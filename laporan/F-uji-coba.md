# F. Dokumentasi Proses Uji Coba (*Testing*)

## F.1 Rencana & Strategi Pengujian
Tahap uji coba bertujuan memverifikasi bahwa seluruh fungsi sistem berjalan sesuai spesifikasi kebutuhan (`K001`–`K013`) dan memenuhi standar keamanan serta kenyamanan pengguna (`NF01`–`NF08`). Metode pengujian yang diterapkan meliputi:
1. **Pengujian Fungsional (*Black-Box Testing*):** Menguji masukan dan keluaran setiap fitur dari sudut pandang pengguna tanpa melihat struktur kode internal.
2. **Pengujian Keamanan:** Menguji ketahanan sistem terhadap SQL Injection, XSS, manipulasi CSRF token, akses lintas-role, dan kedaluwarsa sesi 30 menit.
3. **Pengujian Regresi:** Mengulang pengujian fitur inti setelah dilakukan perbaikan bug.
4. **Pengujian Penerimaan Pengguna (*User Acceptance Testing* / UAT):** Mengukur tingkat kepuasan dan kemudahan penggunaan melalui kuesioner terstruktur kepada responden.

> **Petunjuk Pengisian:** Kolom **Hasil Aktual** dan **Status** pada tabel di bawah ini sengaja dikosongkan. Jalankan setiap skenario secara langsung di aplikasi XAMPP lokal, lalu isi hasilnya (**Berhasil** / **Gagal**) beserta catatan temuan sebenarnya.

---

## F.2 Kasus Uji Fungsional (*Black-Box Testing*)

| ID Uji | Modul / Fitur | Prasyarat | Langkah Pengujian | Data Uji | Hasil yang Diharapkan | Hasil Aktual | Status |
|--------|---------------|-----------|-------------------|----------|-----------------------|--------------|--------|
| **TC01** | Pelacakan Publik (`index.php` → `tracking.php`) | Ada minimal 1 data pengiriman di DB | 1. Buka `index.php`.<br>2. Ketik nomor resi valid.<br>3. Klik **Lacak Sekarang**. | Nomor resi valid (misal `RESI-...`) | Halaman `tracking.php` menampilkan detail paket, status terkini, dan timeline riwayat. | | |
| **TC02** | Pelacakan Publik — Resi Tidak Ditemukan | Berada di `index.php` | 1. Masukkan nomor resi acak.<br>2. Klik **Lacak Sekarang**. | `RESI-TIDAKADA-999` | Muncul notifikasi "Nomor resi tidak ditemukan." dan form pencarian ulang. | | |
| **TC03** | Pelacakan Publik — Input Kosong | Berada di `index.php` | Biarkan kolom kosong, lalu kirim form (atau bypass atribut `required`). | `""` (kosong) | Validasi browser menahan submit atau sistem menampilkan pesan wajib isi nomor resi. | | |
| **TC04** | Registrasi Pelanggan — Data Valid | Buka `auth/registrasi_pelanggan.php` | Isi seluruh field sesuai aturan lalu submit. | Nama: `Budi Santoso`, Username: `budi.test`, Telp: `081234567890`, Pass: `Rahasia123` | Akun tersimpan di `users` dengan `role='pelanggan'` dan password ter-hash; muncul pesan sukses. | | |
| **TC05** | Registrasi Pelanggan — Username Duplikat | Username `budi.test` sudah ada | Isi form registrasi memakai username yang sama. | Username: `budi.test` | Sistem menolak dan menampilkan "Username sudah digunakan. Silakan pilih username lain." | | |
| **TC06** | Registrasi Pelanggan — Username Tidak Valid | Buka form registrasi | Isi username < 3 karakter atau karakter spesial terlarang. | `a!` | Muncul pesan error aturan username (3–50 karakter, huruf/angka/`.`/`_`/`-`). | | |
| **TC07** | Registrasi Pelanggan — Telepon Tidak Valid | Buka form registrasi | Isi nomor telepon kurang dari 8 digit atau berisi huruf. | `12ab` | Muncul pesan "Nomor telepon tidak valid. Gunakan 8–15 digit dan format angka yang wajar." | | |
| **TC08** | Registrasi Pelanggan — Password Pendek | Buka form registrasi | Isi password kurang dari 8 karakter. | `12345` | Muncul pesan "Password harus terdiri dari 8–72 karakter." | | |
| **TC09** | Registrasi Pelanggan — Konfirmasi Tidak Cocok | Buka form registrasi | Isi password dan konfirmasi berbeda. | Pass: `Rahasia123`, Konf: `Rahasia456` | Muncul pesan "Password dan konfirmasi password tidak cocok." | | |
| **TC10** | Login Pelanggan — Valid | Akun pelanggan sudah terdaftar | Buka `auth/login_pelanggan.php`, isi kredensial valid, submit. | `budi.test` / `Rahasia123` | Login berhasil, diarahkan ke `pelanggan/dashboard.php`. | | |
| **TC11** | Login Pelanggan — Password Salah | Akun pelanggan ada | Isi username benar, password salah. | `budi.test` / `Salah123` | Login ditolak dan muncul pesan error login. | | |
| **TC12** | Login Admin — Valid | Akun admin sudah dibuat | Buka `auth/login.php`, isi kredensial admin, submit. | `admin` / `<password>` | Login berhasil, diarahkan ke `admin/dashboard.php`. | | |
| **TC13** | Login Admin — Pakai Akun Pelanggan | Akun pelanggan ada | Coba login di `auth/login.php` memakai akun `pelanggan`. | `budi.test` / `Rahasia123` | Ditolak dengan pesan "Username atau password admin tidak valid." | | |
| **TC14** | Proteksi Akses Lintas-Role | Login sebagai Pelanggan | Akses langsung URL `admin/dashboard.php`. | URL `admin/dashboard.php` | Akses ditolak dan diarahkan ke halaman login. | | |
| **TC15** | Proteksi Halaman Tanpa Login | Belum login | Akses langsung URL `admin/pengiriman.php` atau `pelanggan/dashboard.php`. | URL terproteksi | Diarahkan ke halaman login masing-masing. | | |
| **TC16** | Dashboard Pelanggan | Login sebagai Pelanggan | Buka `pelanggan/dashboard.php`. | Akun `budi.test` | Hanya menampilkan paket dengan `pelanggan_id` milik akun tersebut. | | |
| **TC17** | Lacak Resi Pelanggan — Milik Sendiri | Login sebagai Pelanggan yang punya paket | Buka `pelanggan/lacak.php`, masukkan nomor resi milik sendiri. | Nomor resi milik `budi.test` | Diarahkan ke `pelanggan/detail_pengiriman.php?id=...`. | | |
| **TC18** | Lacak Resi Pelanggan — Milik Orang Lain | Login sebagai Pelanggan; ada resi milik akun lain | Buka `pelanggan/lacak.php`, masukkan resi akun lain. | Nomor resi milik pelanggan lain | Muncul pesan "Nomor resi tidak ditemukan pada akun Anda." | | |
| **TC19** | Dashboard Admin | Login sebagai Admin | Buka `admin/dashboard.php`. | — | Menampilkan jumlah akurat 4 status (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`) dan 5 pengiriman terbaru. | | |
| **TC20** | Tambah Pengiriman | Login sebagai Admin | Buka `admin/tambah_pengiriman.php`, isi semua field, pilih akun pelanggan, simpan. | Data pengiriman lengkap + `pelanggan_id` | Alert menampilkan nomor resi baru `RESI-...`, data tersimpan dengan status `menunggu`, redirect ke `admin/pengiriman.php`. | | |
| **TC21** | Edit Pengiriman | Login sebagai Admin; ada pengiriman | Buka `admin/edit_pengiriman.php?id=...`, ubah kota tujuan & layanan, simpan. | Kota tujuan baru | Perubahan tersimpan di database dan tampil di detail/pelacakan. | | |
| **TC22** | Update Status & Riwayat — Valid | Login sebagai Admin; ada pengiriman | Buka `admin/update_status.php`, pilih paket, isi status riwayat, ubah status utama ke `dalam perjalanan`, isi lokasi & keterangan, simpan. | Status: `Dalam Transit`, Utama: `dalam perjalanan`, Lokasi: `Hub Yogyakarta` | Pesan sukses tampil; status di `pengiriman` berubah dan baris baru masuk ke `riwayat_pengiriman`. | | |
| **TC23** | Update Status — Lokasi / Keterangan Kosong | Login sebagai Admin | Kosongkan lokasi atau keterangan lalu submit. | Lokasi: `""` | Validasi menolak dan menampilkan pesan "Lokasi wajib diisi dan maksimal 100 karakter." | | |
| **TC24** | Cari & Detail Pelanggan | Login sebagai Admin | Buka `admin/pelanggan.php`, ketik sebagian nama di kotak pencarian, lalu klik detail. | Kata kunci `budi` | Daftar tersaring sesuai kata kunci; halaman detail menampilkan daftar paket pelanggan tersebut. | | |
| **TC25** | Laporan Pengiriman | Login sebagai Admin | Buka `admin/laporan.php`. | — | Tabel menampilkan seluruh data pengiriman (ID, nomor resi, pengirim, penerima, status, tanggal). | | |
| **TC26** | Hapus Pengiriman (`admin/pengiriman.php`) | Login sebagai Admin; ada pengiriman | Klik tombol **Hapus** pada salah satu baris di `admin/pengiriman.php`, konfirmasi dialog. | Klik Hapus | Diharapkan paket terhapus. *(Catatan kode: file `admin/delete_pengiriman.php` tidak ditemukan pada codebase saat dokumentasi disusun — uji dan catat hasil aktualnya)*. | | |
| **TC27** | Logout Sistem | Dalam kondisi login | Klik tombol **Logout**. | — | Sesi dihapus dan pengguna diarahkan ke halaman login; tombol Back browser tidak menampilkan data sensitif. | | |

---

## F.3 Pengujian Keamanan & Non-Fungsional

| ID Uji | Aspek Keamanan | Skenario Pengujian | Hasil yang Diharapkan | Hasil Aktual | Status |
|--------|----------------|--------------------|-----------------------|--------------|--------|
| **SEC01** | SQL Injection | Masukkan payload `' OR '1'='1` pada kolom nomor resi di `index.php` dan username di `auth/login.php`. | Query tidak bocor/error; payload diperlakukan sebagai string biasa dan login/resi ditolak aman. | | |
| **SEC02** | Cross-Site Scripting (XSS) | Input `<script>alert('XSS')</script>` pada field nama/keterangan (saat registrasi atau update status), lalu lihat tampilan detail. | Skrip tidak dieksekusi oleh browser; tampil sebagai teks biasa karena `htmlspecialchars()`. | | |
| **SEC03** | Proteksi CSRF | Ubah nilai hidden input `csrf_token` pada form registrasi atau update status via Inspect Element, lalu submit. | Sistem menolak permintaan dengan pesan "Sesi formulir tidak valid. Muat ulang halaman, lalu coba kembali." | | |
| **SEC04** | Session Idle Timeout | Login sebagai Admin/Pelanggan, biarkan tidak aktif selama > 30 menit (1.800 detik), lalu muat ulang halaman. | Sesi otomatis berakhir dan pengguna diminta login ulang. | | |

---

## F.4 Pengujian Kompatibilitas Browser
| Browser | Versi | Resolusi | Halaman Publik | Portal Pelanggan | Panel Admin | Catatan |
|---------|-------|----------|----------------|------------------|-------------|---------|
| Google Chrome | `[ISI]` | Desktop & Mobile | | | | |
| Microsoft Edge | `[ISI]` | Desktop | | | | |
| Mozilla Firefox | `[ISI]` | Desktop | | | | |

---

## F.5 Pelaporan Hasil Pengujian & Tindak Perbaikan
| No | ID Uji | Deskripsi Temuan / Bug | Tingkat Keparahan | Rencana / Tindakan Perbaikan | Status Uji Ulang (Regresi) |
|----|--------|------------------------|-------------------|------------------------------|----------------------------|
| 1 | `TC26` | Tautan tombol Hapus di `admin/pengiriman.php` mengarah ke `delete_pengiriman.php` yang belum ada di folder `admin/`. | Tinggi | Membuat berkas `admin/delete_pengiriman.php` dengan proteksi `admin_auth.php`, metode `POST` + CSRF token, atau menghapus tombol jika tidak dipakai. | `[ISI setelah diperbaiki]` |
| 2 | `[ISI]` | `[ISI jika ditemukan temuan lain saat testing]` | | | |

---

## F.6 Pengujian Regresi
Setelah perbaikan bug dilakukan, pengujian ulang (*regression testing*) wajib dijalankan minimal pada skenario inti berikut: `TC01`, `TC04`, `TC10`, `TC12`, `TC14`, `TC20`, `TC22`, dan `TC26`.

---

## F.7 Kesimpulan Fase Uji Coba
`[ISI setelah seluruh pengujian dijalankan: Total skenario diuji = ... kasus, Berhasil = ... kasus, Gagal = ... kasus, persentase kelulusan = ...%, serta ringkasan hasil rata-rata UAT.]`

---

## Lampiran F — Kuesioner User Acceptance Testing (UAT)

> **Petunjuk:** Berikan kuesioner ini kepada minimal 2–5 responden uji coba (perwakilan Admin & Pelanggan) setelah mencoba aplikasi, lalu hitung skor rata-ratanya.  
> **Skala Penilaian:** `1` = Sangat Tidak Setuju | `2` = Tidak Setuju | `3` = Netral | `4` = Setuju | `5` = Sangat Setuju.

- **Nama Responden:** `[ISI]`
- **Peran Uji:** `[Admin / Pelanggan / Publik]`
- **Tanggal Pengisian:** `[ISI]`

| No | Pernyataan Evaluasi | 1 | 2 | 3 | 4 | 5 |
|----|---------------------|---|---|---|---|---|
| 1 | Tampilan halaman utama (`index.php`) jelas dan mudah dipahami. | | | | | |
| 2 | Proses pelacakan nomor resi tanpa login berjalan cepat dan praktis. | | | | | |
| 3 | Informasi detail paket dan status terkini mudah dibaca. | | | | | |
| 4 | Linimasa (*timeline*) riwayat perjalanan paket tersaji secara kronologis dan informatif. | | | | | |
| 5 | Pesan kesalahan ketika nomor resi tidak ditemukan cukup jelas. | | | | | |
| 6 | Formulir registrasi akun pelanggan mudah diisi dan dipahami. | | | | | |
| 7 | Validasi isian saat registrasi membantu mencegah kesalahan input. | | | | | |
| 8 | Proses login pelanggan dan admin berjalan lancar. | | | | | |
| 9 | Dashboard pelanggan menampilkan daftar paket milik sendiri secara akurat. | | | | | |
| 10 | Fitur lacak resi pada portal pelanggan mempermudah pencarian paket pribadi. | | | | | |
| 11 | Dashboard admin menyajikan ringkasan 4 status pengiriman dengan jelas. | | | | | |
| 12 | Formulir tambah pengiriman oleh admin mudah digunakan. | | | | | |
| 13 | Fitur penautan pengiriman ke akun pelanggan bekerja sesuai harapan. | | | | | |
| 14 | Fitur ubah (*edit*) data pengiriman mudah diakses dan berfungsi baik. | | | | | |
| 15 | Fitur update status dan penambahan riwayat perjalanan mudah dioperasikan. | | | | | |
| 16 | Pencarian dan tampilan detail pelanggan oleh admin sangat membantu. | | | | | |
| 17 | Halaman laporan pengiriman menyajikan data ringkasan yang dibutuhkan. | | | | | |
| 18 | Navigasi menu sidebar (Admin dan Pelanggan) konsisten dan tidak membingungkan. | | | | | |
| 19 | Warna lencana status (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`) mudah dibedakan. | | | | | |
| 20 | Aplikasi responsif dan nyaman dilihat pada ukuran layar berbeda. | | | | | |
| 21 | Waktu muat (*loading*) antar halaman terasa cepat. | | | | | |
| 22 | Sistem menjaga keamanan akses antar pengguna (Admin vs Pelanggan). | | | | | |
| 23 | Fitur logout dan pembatasan sesi memberikan rasa aman bagi pengguna. | | | | | |
| 24 | Aplikasi layak digunakan untuk mendukung operasional tracking resi CV Gunung Putri Sukses Jaya. | | | | | |
| 25 | Secara keseluruhan, saya puas dengan kinerja Sistem Informasi Tracking Resi ini. | | | | | |
