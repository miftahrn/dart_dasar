# Lampiran: User Manual Book — Sistem Informasi Tracking Resi

**Versi Dokumen:** 1.0  
**Aplikasi:** Sistem Informasi Tracking Resi Berbasis Website (`tracking-resi`)  
**Studi Kasus:** CV Gunung Putri Sukses Jaya

---

## Daftar Isi User Manual
1. Petunjuk Umum
2. Cara Mengakses Aplikasi
3. Panduan Pengguna Publik (Tanpa Login)
4. Panduan Pengguna Pelanggan
5. Panduan Administrator (Admin)
6. Daftar Pesan Kesalahan Umum & Solusinya

---

## 1. Petunjuk Umum
Sistem Informasi Tracking Resi adalah aplikasi berbasis web yang dirancang untuk memudahkan pelacakan status pengiriman paket. Terdapat tiga kategori pengguna dengan hak akses berbeda:
- **Publik:** Pengunjung umum yang dapat langsung melacak status paket dengan memasukkan nomor resi di halaman utama tanpa perlu mendaftar atau login.
- **Pelanggan:** Pengguna terdaftar yang memiliki akun pribadi untuk memantau seluruh riwayat pengiriman paket yang tertaut ke akunnya.
- **Administrator (Admin):** Staf operasional yang bertugas mengelola data pengiriman, menautkan paket ke akun pelanggan, memperbarui status dan riwayat perjalanan, mengelola data pelanggan, serta melihat laporan operasional.

---

## 2. Cara Mengakses Aplikasi
1. Pastikan layanan **Apache** dan **MySQL** pada **XAMPP Control Panel** sudah berjalan (berwarna hijau).
2. Buka browser modern (Google Chrome, Microsoft Edge, atau Mozilla Firefox).
3. Ketikkan alamat berikut pada bilah alamat browser:
   `http://localhost/tracking-resi/index.php`
4. Halaman utama aplikasi akan tampil.
   `[Sisipkan Screenshot S01: Halaman Utama]`

---

## 3. Panduan Pengguna Publik (Tanpa Login)

### 3.1 Melacak Paket
1. Pada halaman utama (`index.php`), temukan kolom pencarian bertuliskan **Masukkan nomor resi Anda**.
2. Ketik nomor resi yang ingin dilacak (panjang 4–50 karakter, huruf/angka/tanda hubung `-`, contoh: `RESI-...`).
3. Klik tombol **Lacak Sekarang →**.
4. Sistem akan membuka halaman **Detail Tracking** (`tracking.php`) yang menampilkan:
   - Lencana status utama paket (`Menunggu`, `Dalam Perjalanan`, `Berhasil`, atau `Bermasalah`).
   - Informasi pengirim, penerima, kota asal, kota tujuan, layanan, berat, biaya, tanggal kirim, dan estimasi tiba.
   - **Timeline Pengiriman** berisi riwayat lokasi, status, keterangan, dan waktu kejadian secara kronologis dari yang paling baru.
   `[Sisipkan Screenshot S02: Hasil Pelacakan Resi Valid]`
5. Apabila nomor resi salah ketik atau tidak terdaftar, sistem akan menampilkan peringatan **Resi belum dapat ditemukan** disertai kotak pencarian ulang.
   `[Sisipkan Screenshot S03: Resi Tidak Ditemukan]`

---

## 4. Panduan Pengguna Pelanggan

### 4.1 Registrasi Akun Pelanggan
1. Dari halaman utama atau halaman login pelanggan, klik tautan menuju **Registrasi Pelanggan** (`auth/registrasi_pelanggan.php`).
2. Lengkapi formulir pendaftaran dengan ketentuan berikut:
   - **Nama Lengkap:** Wajib diisi, maksimal 100 karakter.
   - **Username:** Wajib diisi, 3–50 karakter (hanya huruf, angka, titik `.`, garis bawah `_`, atau tanda hubung `-`).
   - **Nomor Telepon:** Wajib diisi, 8–15 digit angka.
   - **Password:** Wajib diisi, 8–72 karakter.
   - **Konfirmasi Password:** Harus sama persis dengan kolom Password.
3. Klik tombol **Daftar**. Jika berhasil, akun dibuat dan sistem otomatis menautkan pengiriman lama yang cocok dengan data Anda.
   `[Sisipkan Screenshot S04: Form Registrasi Pelanggan]`

### 4.2 Login Pelanggan
1. Buka halaman `auth/login_pelanggan.php`.
2. Masukkan **Username** dan **Password** akun pelanggan Anda.
3. Klik tombol **Masuk**. Anda akan diarahkan ke **Dashboard Pelanggan**.
   `[Sisipkan Screenshot S05: Halaman Login Pelanggan]`

### 4.3 Dashboard Pelanggan (`pelanggan/dashboard.php`)
- Setelah login, sidebar navigasi pelanggan tampil di sisi kiri.
- Halaman Dashboard menampilkan ringkasan dan tabel daftar seluruh paket yang tertaut ke akun Anda (`pelanggan_id`).
- Klik tombol **Detail** pada salah satu baris untuk membuka rincian paket tersebut.
  `[Sisipkan Screenshot S06: Dashboard Pelanggan]`

### 4.4 Lacak Resi Milik Sendiri (`pelanggan/lacak.php`)
1. Pilih menu **Lacak Resi** pada sidebar pelanggan.
2. Masukkan nomor resi pada kolom pencarian lalu klik cari.
3. Jika nomor resi tersebut tertaut pada akun Anda, sistem langsung membuka halaman detailnya. Jika milik akun lain atau tidak ada, muncul pesan *"Nomor resi tidak ditemukan pada akun Anda."*
   `[Sisipkan Screenshot S07: Halaman Lacak Pelanggan]`

### 4.5 Detail Pengiriman & Timeline (`pelanggan/detail_pengiriman.php`)
Menampilkan rincian lengkap paket milik pelanggan beserta linimasa perjalanan paket secara kronologis.
`[Sisipkan Screenshot S08: Detail Pengiriman Pelanggan]`

### 4.6 Logout Pelanggan
Klik menu **Logout** di sidebar untuk keluar dari akun. Demi keamanan, sesi akan otomatis berakhir apabila tidak ada aktivitas selama **30 menit**.

---

## 5. Panduan Administrator (Admin)

### 5.1 Login Admin
1. Buka halaman login khusus administrator di `auth/login.php`.
2. Masukkan **Username** dan **Password** akun Admin.
3. Klik **Masuk**. Akun ber-role `pelanggan` tidak dapat masuk melalui halaman ini.
   `[Sisipkan Screenshot S09: Halaman Login Admin]`

### 5.2 Dashboard Admin (`admin/dashboard.php`)
Menampilkan:
- **4 Kartu Ringkasan Status:** Jumlah total paket dengan status `Menunggu`, `Dalam Perjalanan`, `Berhasil`, dan `Bermasalah`.
- **Tabel 5 Pengiriman Terbaru:** Menampilkan ID, Nomor Resi, Nama Pengirim, Status, dan Tanggal Pengiriman terbaru.
  `[Sisipkan Screenshot S10: Dashboard Admin]`

### 5.3 Mengelola Daftar Pengiriman (`admin/pengiriman.php`)
1. Klik menu **Pengiriman** pada sidebar admin.
2. Halaman ini menampilkan seluruh data pengiriman beserta tombol aksi **Detail** dan **Edit** (serta tombol **Tambah Pengiriman** di bagian atas).
   `[Sisipkan Screenshot S11: Daftar Pengiriman Admin]`

### 5.4 Menambah Pengiriman Baru (`admin/tambah_pengiriman.php`)
1. Klik tombol **Tambah Pengiriman** pada halaman daftar pengiriman.
2. Lengkapi seluruh kolom formulir:
   - **Akun Pelanggan (Opsional):** Pilih akun pelanggan dari dropdown jika paket ingin ditautkan ke portal pelanggan tertentu.
   - **Data Pengirim:** Nama, Telepon, dan Alamat Pengirim.
   - **Data Penerima:** Nama, Telepon, dan Alamat Penerima.
   - **Detail Pengiriman:** Kota Asal, Kota Tujuan, Jenis Layanan, Berat (kg), Biaya (Rp), Tanggal Pengiriman, dan Estimasi Tiba.
3. Klik **Simpan**. Sistem otomatis membuat nomor resi unik berawalan `RESI-` dengan status awal `menunggu` dan menampilkan dialog konfirmasi nomor resi.
   `[Sisipkan Screenshot S12: Form Tambah Pengiriman]`

### 5.5 Mengubah Data Pengiriman (`admin/edit_pengiriman.php`)
1. Dari daftar pengiriman, klik tombol **Edit** pada paket yang ingin diubah.
2. Perbarui data yang diperlukan (termasuk status utama atau penautan akun pelanggan), lalu simpan perubahan.
   `[Sisipkan Screenshot S13: Form Edit Pengiriman]`

### 5.6 Melihat Detail & Timeline Pengiriman (`admin/detail_pengiriman.php`)
1. Klik tombol **Detail** pada salah satu pengiriman.
2. Halaman menampilkan seluruh informasi paket, status terkini, tombol cepat **Update Status**, serta linimasa riwayat perjalanan.
   `[Sisipkan Screenshot S14: Detail Pengiriman Admin]`

### 5.7 Memperbarui Status & Menambah Riwayat (`admin/update_status.php`)
1. Klik menu **Update Status** di sidebar atau tombol **Update Status** dari halaman detail pengiriman.
2. Isi formulir pembaruan:
   - **Pilih Paket:** Pilih nomor resi yang akan diperbarui.
   - **Status Riwayat:** Deskripsi tahap perjalanan (maks. 100 karakter, misal: *"Paket tiba di Hub Yogyakarta"*).
   - **Status Utama (Opsional):** Pilih untuk mengubah status utama paket (`Menunggu`, `Dalam Perjalanan`, `Berhasil`, atau `Bermasalah`).
   - **Lokasi:** Lokasi pos/kota kejadian (maks. 100 karakter).
   - **Keterangan:** Penjelasan detail kejadian (maks. 5000 karakter).
   - **Tanggal & Jam Kejadian:** Otomatis terisi waktu saat ini, dapat disesuaikan bila perlu.
3. Klik simpan. Status utama dan catatan riwayat baru akan langsung tercatat.
   `[Sisipkan Screenshot S15: Form Update Status]`

### 5.8 Mengelola & Mencari Pelanggan (`admin/pelanggan.php` & `admin/detail_pelanggan.php`)
1. Klik menu **Pelanggan** pada sidebar admin untuk melihat daftar seluruh akun ber-role `pelanggan` beserta jumlah paketnya.
2. Gunakan kolom pencarian untuk menyaring berdasarkan nama atau username.
3. Klik **Detail** pada salah satu pelanggan untuk melihat profil dan seluruh daftar pengiriman miliknya.
   `[Sisipkan Screenshot S16: Daftar Pelanggan]` `[Sisipkan Screenshot S17: Detail Pelanggan]`

### 5.9 Melihat Laporan Pengiriman (`admin/laporan.php`)
1. Klik menu **Laporan** pada sidebar admin.
2. Sistem menampilkan tabel ringkasan operasional seluruh pengiriman (ID, Nomor Resi, Nama Pengirim, Nama Penerima, Status, dan Tanggal Pengiriman). Gunakan fitur cetak browser (`Ctrl + P`) apabila diperlukan salinan cetak.
   `[Sisipkan Screenshot S18: Laporan Pengiriman]`

### 5.10 Logout Admin
Klik menu **Logout** di sidebar setelah selesai bertugas agar sesi administrator ditutup dengan aman.

---

## 6. Daftar Pesan Kesalahan Umum & Solusinya

| Pesan yang Muncul | Penyebab | Cara Mengatasi |
|-------------------|----------|----------------|
| *Nomor resi tidak ditemukan.* | Nomor resi salah ketik atau belum didaftarkan oleh Admin. | Periksa kembali huruf besar/kecil dan tanda hubung pada nomor resi. |
| *Nomor resi tidak ditemukan pada akun Anda.* | Pelanggan melacak resi yang bukan miliknya atau belum tertaut ke akunnya. | Gunakan pelacakan publik di `index.php` atau minta Admin menautkan paket ke akun Anda. |
| *Username sudah digunakan. Silakan pilih username lain.* | Username yang didaftarkan sudah terdaftar di tabel `users`. | Gunakan kombinasi username lain yang unik. |
| *Sesi formulir tidak valid. Muat ulang halaman, lalu coba kembali.* | Token keamanan CSRF kedaluwarsa atau halaman dibiarkan terbuka terlalu lama. | Muat ulang (*refresh*) halaman tersebut, lalu isi dan kirim ulang formulir. |
| Diarahkan kembali ke halaman Login secara tiba-tiba | Sesi telah melewati batas waktu tidak aktif 30 menit atau mencoba membuka halaman di luar hak akses. | Login kembali menggunakan akun yang sesuai perannya. |
