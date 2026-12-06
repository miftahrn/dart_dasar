# H. Dokumentasi Proses Pelatihan Pengguna

## H.1 Tujuan Pelatihan
Tahap pelatihan pengguna bertujuan memastikan seluruh pemangku kepentingan—baik **Administrator**, **Pelanggan**, maupun pengguna **Publik**—memahami cara mengoperasikan Sistem Informasi Tracking Resi secara tepat, efisien, dan aman sesuai hak akses masing-masing.

---

## H.2 Jadwal Pelatihan Pengguna (Template)
> Sesuaikan tanggal, waktu, dan lokasi pelaksanaan dengan jadwal kelompok Anda.

| Sesi | Kelompok Peserta | Materi Utama | Durasi | Tanggal & Waktu | Lokasi / Media |
|------|------------------|--------------|--------|-----------------|----------------|
| **Sesi 1** | Administrator (Staf Operasional) | Login admin, dashboard, tambah & edit pengiriman, penautan pelanggan, update status & riwayat, pencarian pelanggan, laporan, logout | 60 menit | `[ISI TANGGAL]` | `[ISI LOKASI / MEET]` |
| **Sesi 2** | Pelanggan Terdaftar | Registrasi akun, login pelanggan, membaca dashboard, melacak resi milik sendiri, membaca detail & timeline, logout | 30 menit | `[ISI TANGGAL]` | `[ISI LOKASI / MEET]` |
| **Sesi 3** | Publik (Demo Singkat) | Akses `index.php`, input nomor resi, membaca status dan timeline perjalanan paket | 15 menit | `[ISI TANGGAL]` | `[ISI LOKASI / MEET]` |

---

## H.3 Metodologi Pelatihan
1. **Presentasi & Demonstrasi Langsung (*Live Demo*):** Pemateri mendemonstrasikan alur penggunaan aplikasi secara langsung melalui browser pada server XAMPP.
2. **Praktik Terbimbing (*Hands-On*):** Peserta mencoba skenario utama (input resi, registrasi, tambah pengiriman, update status) menggunakan akun uji.
3. **Panduan Tertulis:** Peserta dibekali dokumen **User Manual Book** ([I-user-manual.md](I-user-manual.md)) sebagai referensi mandiri.
4. **Sesi Tanya Jawab & Evaluasi Kuis:** Mengukur pemahaman peserta setelah pelatihan selesai.

---

## H.4 Rincian Materi Pelatihan per Aktor

### H.4.1 Materi Pelatihan Administrator
1. **Akses & Keamanan Sesi:** Login melalui `auth/login.php`, menjaga kerahasiaan password, serta pemahaman batas waktu sesi otomatis 30 menit.
2. **Membaca Dashboard Admin (`admin/dashboard.php`):** Memahami 4 kartu metrik (`menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`) dan daftar 5 pengiriman terbaru.
3. **Manajemen Pengiriman:**
   - Menambah pengiriman baru (`admin/tambah_pengiriman.php`) dan mencatat nomor resi otomatis (`RESI-...`).
   - Menautkan pengiriman ke akun pelanggan yang terdaftar.
   - Mengubah data pengiriman (`admin/edit_pengiriman.php`).
4. **Pembaruan Status & Riwayat (`admin/update_status.php`):** Memilih paket, mengisi status riwayat, lokasi, keterangan, waktu kejadian, dan memperbarui status utama paket.
5. **Manajemen Pelanggan & Laporan:** Mencari akun pelanggan (`admin/pelanggan.php`), membuka detail pelanggan (`admin/detail_pelanggan.php`), dan memantau tabel laporan (`admin/laporan.php`).

### H.4.2 Materi Pelatihan Pelanggan
1. **Pendaftaran Akun (`auth/registrasi_pelanggan.php`):** Aturan format username (3–50 karakter), nomor telepon (8–15 digit), dan panjang password (8–72 karakter).
2. **Login & Dashboard (`auth/login_pelanggan.php`, `pelanggan/dashboard.php`):** Melihat daftar seluruh paket yang tertaut ke akun.
3. **Pelacakan & Detail Paket (`pelanggan/lacak.php`, `pelanggan/detail_pengiriman.php`):** Melacak nomor resi milik sendiri dan membaca linimasa perjalanan paket.

### H.4.3 Materi Pelatihan Publik
1. Mengakses halaman utama `index.php`.
2. Memasukkan nomor resi pada kolom pencarian dan membaca hasil status serta timeline di `tracking.php`.

---

## H.5 Pelaksanaan Pelatihan
- **Tanggal Pelaksanaan:** `[ISI]`
- **Pemateri:** Miftah Rafli Nuryatama & Haris Saifullah Siddiq
- **Jumlah Peserta:** `[ISI]`
- **Catatan Pelaksanaan / Tanya Jawab:** `[ISI pertanyaan atau masukan peserta selama sesi pelatihan]`

---

## H.6 Evaluasi Pemahaman — Kuis Pelatihan

| No | Pertanyaan Evaluasi | Kunci Jawaban |
|----|---------------------|---------------|
| 1 | Di halaman mana pengunjung publik dapat melacak paket tanpa harus login terlebih dahulu? | Halaman utama (`index.php`) |
| 2 | Sebutkan 4 status utama pengiriman yang tersedia di sistem! | `menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah` |
| 3 | Berapa lama batas waktu tidak aktif (*idle timeout*) sebelum sesi pengguna otomatis berakhir? | 30 menit (1.800 detik) |
| 4 | Apa perbedaan utama antara `tracking.php` (publik) dan `pelanggan/lacak.php`? | `tracking.php` melacak resi apa saja tanpa login; `pelanggan/lacak.php` hanya menampilkan resi milik akun pelanggan yang sedang login. |
| 5 | Bagaimana sistem membuat nomor resi saat admin menambahkan pengiriman baru? | Dibuat otomatis oleh sistem dengan awalan `RESI-` (`uniqid('RESI-')`) |
| 6 | Apa syarat panjang password saat registrasi akun pelanggan? | Minimal 8 karakter dan maksimal 72 karakter, serta cocok dengan konfirmasi password. |
| 7 | Apa syarat panjang username dan karakter yang diperbolehkan saat registrasi? | 3–50 karakter, hanya huruf, angka, titik (`.`), garis bawah (`_`), atau tanda hubung (`-`). |
| 8 | Siapa yang memiliki hak akses untuk menambahkan data pengiriman dan memperbarui status? | Administrator (`role = 'admin'`) |
| 9 | Data apa saja yang harus diisi admin saat melakukan update status di `admin/update_status.php`? | Pilihan paket, status riwayat, lokasi, keterangan, waktu kejadian, dan opsional status utama paket. |
| 10 | Apa yang harus dilakukan jika muncul pesan "Sesi formulir tidak valid" pada form? | Muat ulang (*refresh*) halaman agar token CSRF diperbarui, lalu kirim ulang formulir. |

---

## H.7 Kesimpulan Fase Pelatihan Pengguna
`[ISI setelah sesi pelatihan dilaksanakan: tingkat pemahaman peserta, skor rata-rata kuis, dan kesiapan operasional sistem.]`
