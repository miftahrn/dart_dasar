# LAPORAN PEMBUATAN PROYEK AKHIR

## MagnetFlow Lite

**Aplikasi pengelola unduhan berbasis Flutter**

Disusun untuk memenuhi tugas mata kuliah **Pemrograman Aplikasi Mobile**

| Identitas | Isian |
|---|---|
| Nama mahasiswa | [Isi nama mahasiswa] |
| NIM | [Isi NIM] |
| Kelas | [Isi kelas] |
| Program studi | [Isi program studi] |
| Dosen pengampu | [Isi nama dosen] |
| Institusi | [Isi nama institusi] |
| Tahun | 2026 |

> Lengkapi bagian dalam tanda kurung siku sebelum laporan dikumpulkan. Halaman
> ini adalah naskah Markdown; format halaman, nomor halaman, dan tanda tangan
> dapat disesuaikan ketika diekspor ke PDF.

---

# HALAMAN PENGESAHAN

Laporan pembuatan proyek akhir **MagnetFlow Lite** ini disusun oleh:

- Nama: [Isi nama mahasiswa]
- NIM: [Isi NIM]
- Kelas: [Isi kelas]
- Program studi: [Isi program studi]

Laporan ini diajukan sebagai salah satu pemenuhan tugas mata kuliah
Pemrograman Aplikasi Mobile.

| Mengetahui | Disusun oleh |
|---|---|
| Dosen pengampu, | Mahasiswa, |
|  |  |
|  |  |
| (________________________) | (________________________) |
| Tanggal: _________________ | Tanggal: _________________ |

> Halaman pengesahan ini belum ditandatangani. Lengkapi sesuai format resmi
> institusi dan proses penilaian dosen.

---

# DAFTAR ISI

1. [Abstrak](#abstrak)
2. [BAB I Pendahuluan](#bab-i-pendahuluan)
   1. [Latar belakang](#11-latar-belakang)
   2. [Rumusan masalah](#12-rumusan-masalah)
   3. [Tujuan dan manfaat](#13-tujuan-dan-manfaat)
   4. [Batasan proyek](#14-batasan-proyek)
3. [BAB II Landasan Teori dan Tema Aplikasi](#bab-ii-landasan-teori-dan-tema-aplikasi)
4. [BAB III Analisis dan Perancangan Perangkat Lunak](#bab-iii-analisis-dan-perancangan-perangkat-lunak)
   1. [Metode pengembangan](#31-metode-pengembangan)
   2. [Analisis kebutuhan](#32-analisis-kebutuhan)
   3. [Use case](#33-use-case)
   4. [Arsitektur](#34-arsitektur)
   5. [Perancangan data](#35-perancangan-data)
   6. [Alur unduhan](#36-alur-unduhan)
5. [BAB IV Implementasi dan Penjelasan Source Code](#bab-iv-implementasi-dan-penjelasan-source-code)
6. [BAB V Pengujian dan Evaluasi Perangkat Lunak](#bab-v-pengujian-dan-evaluasi-perangkat-lunak)
7. [BAB VI Kesimpulan dan Saran](#bab-vi-kesimpulan-dan-saran)
8. [Lampiran: Prompt Gambar dan Screenshot](#lampiran-prompt-gambar-dan-screenshot)

---

# ABSTRAK

MagnetFlow Lite adalah aplikasi mobile bertema pengelola unduhan yang
dikembangkan menggunakan Flutter dan Dart. Aplikasi menyediakan halaman
beranda, antrean unduhan, katalog digital Internet Archive, pencarian konten,
detail dan pemilihan berkas, serta penyimpanan riwayat lokal. Berkas katalog
yang memiliki URL unduhan diproses dengan `background_downloader`; item contoh
tanpa URL menggunakan simulasi antrean. Pada Android, berkas yang selesai
diunduh dipindahkan ke folder Download bersama melalui fasilitas penyimpanan
Android.

Aplikasi juga menyediakan autentikasi dan session melalui backend FastAPI,
SQLite lokal, profil dan masukan praktikum, konversi mata uang dan waktu,
rekomendasi konten lokal, asisten Gemini melalui backend, mini-game Paket Rush
yang memakai accelerometer dan gyroscope, notifikasi, lokasi Network Spots,
serta ledger lokal berbasis rantai hash SHA-256. Ledger ini merupakan
implementasi edukasi yang berjalan di perangkat, bukan jaringan blockchain
terdesentralisasi.

Pengujian otomatis pada versi kode yang menjadi dasar laporan mencakup 34 tes
Flutter dan 3 tes backend; keduanya lulus. `flutter analyze` juga tidak
menemukan masalah pada pemeriksaan terakhir. Pengujian langsung semua fitur
pada perangkat fisik tetap perlu dicatat pada lembar evaluasi. Saat laporan
disusun, endpoint Gemini pernah mengembalikan HTTP 503 karena backend
dijalankan tanpa memuat konfigurasi `.env`; keberhasilan setelah konfigurasi
dimuat ulang belum dikonfirmasi.

**Kata kunci:** Flutter, download manager, FastAPI, SQLite, sensor, LBS,
rekomendasi, Gemini, hash-chain.

---

# BAB I PENDAHULUAN

## 1.1 Latar belakang

Perangkat mobile dapat menggabungkan antarmuka, penyimpanan lokal, layanan
web, sensor, lokasi, dan notifikasi dalam satu aplikasi. MagnetFlow Lite
menggunakan tema pengelolaan unduhan sebagai konteks untuk menerapkan
komponen-komponen tersebut.

Pengguna dapat mencari konten digital, memeriksa metadata dan pilihan berkas,
lalu mengunduh berkas yang menyediakan URL. Status unduhan disimpan agar
antrean dan riwayat dapat ditampilkan kembali. Aplikasi juga dilengkapi
perangkat pendukung seperti pencarian tempat umum sekitar, konversi, rekomendasi
konten, game sensor, dan pencatatan integritas riwayat.

## 1.2 Rumusan masalah

1. Bagaimana merancang aplikasi Flutter untuk mencari dan mengelola unduhan?
2. Bagaimana menggabungkan penyimpanan lokal, API, autentikasi, dan session?
3. Bagaimana menerapkan lokasi, notifikasi, sensor, rekomendasi, dan LLM dalam
   konteks aplikasi?
4. Bagaimana menguji fungsi aplikasi dan mencatat hasil pengujian secara
   terstruktur?

## 1.3 Tujuan dan manfaat

Tujuan proyek adalah:

1. Membuat aplikasi mobile bertema download manager.
2. Menerapkan navigasi, state management, database lokal, dan integrasi API.
3. Menerapkan login, session, opsi biometrik, dan profil pengguna.
4. Menggunakan sensor pada game sederhana dan lokasi pada pencarian Network
   Spots.
5. Memberikan contoh penerapan rekomendasi konten, LLM, notifikasi, dan
   pencatatan hash.
6. Menyediakan bahan demonstrasi dan pengujian fitur pada mata kuliah
   Pemrograman Aplikasi Mobile.

## 1.4 Batasan proyek

- Flutter menjadi teknologi aplikasi mobile; target demonstrasi utama adalah
  Android. Dukungan dan pengujian iOS belum dikonfirmasi.
- Katalog live bersumber dari Internet Archive. Item contoh/fallback tidak
  memiliki URL unduhan dan hanya memakai simulasi.
- Pengguna bertanggung jawab memeriksa lisensi dan hak penggunaan konten di
  sumbernya.
- SQLite perangkat menyimpan data unduhan dan ledger. Preferensi serta umpan
  balik disimpan secara lokal menggunakan SharedPreferences.
- Backend dapat memakai SQLite lokal untuk pengembangan. Konfigurasi Docker
  menyediakan PostgreSQL, tetapi deployment ke server cloud belum diverifikasi.
- Chatbot Gemini memerlukan konfigurasi API key di backend. API key tidak
  disimpan di aplikasi Flutter.
- Network Spots bergantung pada izin lokasi, koneksi internet, OpenStreetMap,
  dan ketersediaan layanan Overpass. Tag Wi-Fi di peta bukan jaminan bahwa
  hotspot tersedia atau dapat digunakan.
- Ledger hanya berupa hash-chain lokal. Proyek belum menerapkan smart contract
  atau transaksi Ethereum Sepolia.

---

# BAB II LANDASAN TEORI DAN TEMA APLIKASI

## 2.1 Tema aplikasi: pengelola unduhan

MagnetFlow Lite mengambil tema aplikasi pengelola unduhan. Konsep utamanya
adalah menjelajah katalog digital, memilih konten/berkas, mengatur antrean,
memantau status, dan membuka riwayat. Lokasi dan Network Spots menjadi fitur
pendukung untuk membantu pengguna menemukan tempat umum yang mungkin memiliki
koneksi internet.

## 2.2 Flutter dan Dart

Flutter adalah framework UI lintas platform yang menggunakan bahasa Dart.
Antarmuka MagnetFlow dibangun dari widget Material. `StatefulWidget` dipakai
untuk halaman yang mengelola state lokal, sementara state lintas halaman
dikelola melalui controller GetX. Android menjadi target implementasi yang
divalidasi dalam tugas ini.

## 2.3 Navigasi dan state management

`NavigationBar` menyediakan lima tab utama: Beranda, Unduhan, Jelajah, Lokasi,
dan Profil. `IndexedStack` mempertahankan halaman tab yang sudah dibuka.
GetX digunakan untuk dependency injection (`Get.put`/`Get.find`), state
reaktif (`Rx`/`Obx`), dan navigasi ke halaman detail (`Get.to`).

## 2.4 API, HTTP, dan JSON

API adalah antarmuka bagi aplikasi untuk meminta layanan atau data. Aplikasi
menggunakan HTTP dan JSON untuk berkomunikasi dengan Internet Archive,
ExchangeRate-API, Overpass, dan backend FastAPI. Respons diperiksa dan dipetakan
ke model Dart sebelum ditampilkan.

Backend menyediakan API autentikasi dan chat Gemini. Endpoint inti:

- `GET /api/health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `POST /api/auth/logout`
- `POST /api/assistant/chat`

## 2.5 SQLite dan SharedPreferences

SQLite digunakan untuk data terstruktur yang memiliki beberapa kolom dan
relasi logis, seperti unduhan dan ledger. SharedPreferences digunakan untuk
data preferensi kecil seperti nama tampilan, tema, path foto profil, dan daftar
umpan balik lokal.

## 2.6 Password hashing dan session

Password tidak disimpan sebagai teks biasa. Backend menggunakan Argon2id untuk
membuat hash password dan memverifikasi password saat login. Session memakai
token acak; token mentah diberikan ke aplikasi saat autentikasi, sedangkan
backend menyimpan hash token untuk validasi dan pencabutan session. Token
aplikasi disimpan melalui secure storage.

## 2.7 Biometrik

Biometrik Android digunakan sebagai pengunci lokal untuk membuka session yang
telah tersimpan. Ketersediaan sidik jari/wajah bergantung pada perangkat dan
pengaturan pengguna. Biometrik tidak menggantikan autentikasi akun di backend.

## 2.8 Sensor dan mini-game

Accelerometer mengukur gerakan/percepatan perangkat, sedangkan gyroscope
mengukur kecepatan sudut. Pada Paket Rush, nilai accelerometer X menentukan
posisi horizontal kurir. Putaran cepat yang melewati ambang gyroscope
mengaktifkan dash sementara, dengan durasi dan cooldown.

## 2.9 LBS dan peta

Location-Based Service (LBS) menggunakan posisi perangkat untuk menyediakan
informasi berbasis lokasi. MagnetFlow mengambil posisi dengan Geolocator,
mencari tempat umum sekitar menggunakan Overpass API, dan menampilkan peta dari
tile OpenStreetMap. Daftar tempat meliputi kafe, perpustakaan, coworking space,
dan internet cafe.

## 2.10 Rekomendasi AI dan LLM

Rekomendasi lokal memberi peringkat pada item katalog menggunakan token dari
judul/deskripsi, kemiripan cosine, dan preferensi kategori dari riwayat. Ini
adalah pendekatan rekomendasi content-based yang ringan, bukan model machine
learning yang dilatih.

LLM adalah model bahasa yang dapat menghasilkan respons percakapan. MagnetFlow
mengirim percakapan ke backend FastAPI, lalu backend meneruskan permintaan ke
Gemini. API key hanya dibaca oleh backend. Operasi LLM membutuhkan konfigurasi
dan koneksi yang benar.

## 2.11 Hash-chain sebagai ledger edukasi

Setiap entri ledger menyimpan payload dan hash SHA-256 yang mengikutsertakan
hash entri sebelumnya. Pemeriksaan rantai dapat mengidentifikasi perubahan
payload atau urutan. Implementasi ini tidak memiliki konsensus, node
terdistribusi, atau immutability jaringan publik; karena itu lebih tepat
disebut ledger lokal/hash-chain edukatif, bukan Ethereum.

---

# BAB III ANALISIS DAN PERANCANGAN PERANGKAT LUNAK

## 3.1 Metode pengembangan

Proyek dikembangkan secara iteratif: kebutuhan fitur ditentukan, fitur
diimplementasikan, diuji, kemudian disesuaikan berdasarkan hasil dan kebutuhan
demonstrasi. Pendekatan ini cocok untuk prototipe praktikum karena perubahan
antarmuka dan fitur dapat dilakukan bertahap.

Siklus kerja:

1. Menentukan kebutuhan dan batas fitur.
2. Merancang alur halaman, data, dan layanan.
3. Mengimplementasikan halaman, controller, service, dan backend.
4. Menjalankan analisis statis dan tes otomatis.
5. Memeriksa fitur yang memerlukan Android/perangkat atau layanan eksternal.
6. Mencatat batasan dan pekerjaan yang belum tervalidasi.

## 3.2 Analisis kebutuhan

### 3.2.1 Aktor

- **Pengguna:** mendaftar, login, menjelajah dan memilih konten, mengelola
  unduhan, memakai utilities, melihat rekomendasi, bermain Paket Rush, mengirim
  masukan, dan logout.
- **Layanan eksternal:** Internet Archive, ExchangeRate-API, OpenStreetMap,
  Overpass, layanan Gemini, Android OS, dan sensor perangkat.

### 3.2.2 Kebutuhan fungsional

| ID | Kebutuhan |
|---|---|
| FR-01 | Pengguna dapat mendaftar dan login dengan email serta password. |
| FR-02 | Backend menerbitkan session dan pengguna dapat logout/mencabut session. |
| FR-03 | Pengguna dapat mengunci pembukaan session lokal dengan biometrik jika perangkat mendukung. |
| FR-04 | Pengguna dapat melihat unduhan, mencari item, melihat progres, menjeda, melanjutkan, membatalkan, mencoba lagi, dan membuka detail. |
| FR-05 | Pengguna dapat menelusuri katalog Internet Archive, mencari/memfilter konten, melihat detail, dan memilih berkas. |
| FR-06 | Unduhan dengan URL HTTP/HTTPS dapat dijalankan melalui downloader; item sampel tanpa URL menggunakan simulasi. |
| FR-07 | Data unduhan dan ledger disimpan di SQLite lokal. |
| FR-08 | Pengguna dapat mengatur profil, foto profil, tema, melihat/mengirim umpan balik, menguji notifikasi, dan logout. |
| FR-09 | Pengguna dapat mengonversi IDR, USD, EUR, dan JPY serta melihat waktu WIB, WITA, WIT, dan London. |
| FR-10 | Pengguna dapat melihat rekomendasi lokal berdasarkan katalog dan riwayat. |
| FR-11 | Pengguna yang sudah login dapat mengirim percakapan ke asisten Gemini melalui backend. |
| FR-12 | Pengguna dapat bermain Paket Rush menggunakan accelerometer dan gyroscope. |
| FR-13 | Pengguna dapat mencari Network Spots di sekitar lokasi perangkat. |
| FR-14 | Penyelesaian unduhan menampilkan notifikasi dan membuat entri ledger lokal. |

### 3.2.3 Kebutuhan nonfungsional

- Antarmuka menggunakan Flutter Material dan mendukung tema terang/gelap.
- API dan fitur lokasi/katalog/kurs memerlukan koneksi internet.
- Fitur biometrik, sensor, unduhan latar belakang, penyimpanan publik, lokasi,
  dan notifikasi bergantung pada dukungan serta izin perangkat Android.
- API key Gemini tidak boleh disimpan di aplikasi mobile atau repositori.
- Kesalahan dari layanan eksternal perlu diberi status/pesan, tidak dianggap
  sebagai hasil data yang valid.

## 3.3 Use case

```plantuml
@startuml
left to right direction
actor Pengguna
actor "Android OS" as Android
actor "Internet Archive" as IA
actor "Layanan lokasi dan Overpass" as LBS
actor "Gemini API" as Gemini

rectangle "MagnetFlow Lite" {
  usecase "Daftar / login" as UCAuth
  usecase "Kelola session dan profil" as UCProfile
  usecase "Cari katalog" as UCCatalog
  usecase "Pilih konten dan berkas" as UCSelect
  usecase "Unduh dan kelola antrean" as UCDownload
  usecase "Cari Network Spots" as UCLocation
  usecase "Konversi mata uang dan waktu" as UCConvert
  usecase "Lihat rekomendasi" as UCRecommend
  usecase "Chat dengan asisten LLM" as UCChat
  usecase "Main Paket Rush" as UCGame
  usecase "Periksa ledger unduhan" as UCLedger
  usecase "Terima notifikasi" as UCNotify
  usecase "Kirim saran dan kesan" as UCFeedback
}

Pengguna --> UCAuth
Pengguna --> UCProfile
Pengguna --> UCCatalog
Pengguna --> UCSelect
Pengguna --> UCDownload
Pengguna --> UCLocation
Pengguna --> UCConvert
Pengguna --> UCRecommend
Pengguna --> UCChat
Pengguna --> UCGame
Pengguna --> UCLedger
Pengguna --> UCFeedback
UCSelect --> UCCatalog
UCDownload --> UCNotify
Android --> UCNotify
Android --> UCGame
Android --> UCLocation
IA --> UCCatalog
IA --> UCDownload
LBS --> UCLocation
Gemini --> UCChat
@enduml
```

## 3.4 Arsitektur

```plantuml
@startuml
skinparam componentStyle rectangle

package "Aplikasi Flutter / Android" {
  [Pages dan Widgets] as UI
  [GetX Controllers] as Controllers
  [Services Flutter] as Services
  database "SQLite perangkat\nunduhan + ledger" as LocalDB
  [SharedPreferences\nprofil + tema + feedback] as Preferences
  [Secure Storage\nsession token] as SecureStorage
  [Plugin Android\nsensor, lokasi, notifikasi,\nbackground download] as AndroidPlugins
}

package "Backend MagnetFlow" {
  [FastAPI\nAuth + Chat endpoint] as API
  database "SQLite lokal\natau PostgreSQL via Docker" as ServerDB
}

cloud "Internet Archive" as IA
cloud "ExchangeRate-API" as Rates
cloud "OpenStreetMap tiles" as OSM
cloud "Overpass API" as Overpass
cloud "Gemini API" as Gemini

UI --> Controllers
Controllers --> Services
Services --> LocalDB
Services --> Preferences
Services --> SecureStorage
Services --> AndroidPlugins
Services --> IA : katalog dan metadata
Services --> Rates : kurs mata uang
Services --> OSM : tile peta
Services --> Overpass : tempat sekitar
Services --> API : auth dan chat
API --> ServerDB
API --> Gemini : prompt LLM
AndroidPlugins --> IA : unduh URL terpilih
@enduml
```

Backend lokal untuk pengembangan dapat menggunakan SQLite. `docker-compose.yml`
menyediakan konfigurasi PostgreSQL untuk menjalankan API dan database melalui
Docker, tetapi deployment ke host publik tidak termasuk validasi yang telah
dilakukan.

## 3.5 Perancangan data

### Data aplikasi lokal

| Tabel | Kolom utama | Kegunaan |
|---|---|---|
| `downloads` | `id`, `name`, `description`, `file_size`, `progress`, `status`, `speed`, `source`, `created_at`, `completed_at`, `download_url`, `file_path` | Metadata, status, dan lokasi berkas unduhan. |
| `ledger_blocks` | `block_index`, `download_id`, `previous_hash`, `payload_json`, `block_hash`, `created_at` | Rantai hash lokal yang mencatat item selesai. |

SharedPreferences menyimpan `display_name`, `profile_image_path`, `dark_theme`,
dan daftar `feedback`. Secure storage menyimpan token autentikasi serta
preferensi biometrik.

### Data backend

| Entitas | Kolom utama | Relasi |
|---|---|---|
| `users` | `id`, `email`, `display_name`, `password_hash`, `created_at` | Satu pengguna memiliki beberapa session. |
| `login_sessions` | `id`, `user_id`, `token_hash`, `created_at`, `expires_at`, `revoked_at` | Mengacu pada `users.id`; session dapat kedaluwarsa atau dicabut. |

```plantuml
@startuml
hide methods
hide stereotypes

entity "users" as users {
  * id : string <<PK>>
  --
  email : string <<unique>>
  display_name : string
  password_hash : string
  created_at : datetime
}

entity "login_sessions" as sessions {
  * id : string <<PK>>
  --
  user_id : string <<FK>>
  token_hash : string <<unique>>
  created_at : datetime
  expires_at : datetime
  revoked_at : datetime?
}

entity "downloads (SQLite)" as downloads {
  * id : string <<PK>>
  --
  name : string
  file_size : integer
  progress : real
  status : string
  download_url : string?
  file_path : string?
}

entity "ledger_blocks (SQLite)" as blocks {
  * block_index : integer <<PK>>
  --
  download_id : string <<unique>>
  previous_hash : string
  payload_json : text
  block_hash : string
  created_at : datetime
}

users ||--o{ sessions : memiliki
downloads ||--o| blocks : dicatat setelah selesai
@enduml
```

Relasi unduhan-ledger pada diagram adalah relasi logis berdasarkan
`download_id`; tabel lokal tidak membuat foreign key SQL di antara keduanya.

## 3.6 Alur unduhan

```plantuml
@startuml
actor Pengguna
participant "ExplorePage" as Explore
participant "CatalogService" as Catalog
participant "Internet Archive" as IA
participant "ContentDetailPage" as Detail
participant "DownloadController" as Controller
participant "LocalDownloadEngine" as Engine
database "SQLite perangkat" as DB
participant "Android Downloads / MediaStore" as MediaStore
participant "BlockchainLedgerService" as Ledger

Pengguna -> Explore : buka katalog / cari item
Explore -> Catalog : fetchContents(query)
Catalog -> IA : HTTP GET Advanced Search
IA --> Catalog : JSON hasil pencarian
Catalog --> Explore : DigitalContent[]
Pengguna -> Explore : pilih konten
Explore -> Detail : buka detail
Detail -> Catalog : fetchDetails(identifier)
Catalog -> IA : metadata + daftar berkas
IA --> Catalog : JSON detail
Catalog --> Detail : detail + URL berkas
Pengguna -> Detail : pilih berkas dan unduh
Detail -> Controller : addDownload(url)
Controller -> DB : simpan antrean
Controller -> Engine : mulai background download
Engine -> IA : GET URL berkas
IA --> Engine : byte berkas + progres
Engine -> MediaStore : pindahkan file selesai ke Downloads
Engine --> Controller : status selesai + path publik
Controller -> DB : simpan status dan path
Controller -> Ledger : appendCompletedDownload(item)
Ledger -> DB : simpan blok SHA-256
Controller --> Pengguna : tampilkan selesai/notifikasi
@enduml
```

Item contoh yang tidak memiliki URL melewati cabang simulasi pada
`DownloadController`; item tersebut tidak mengunduh konten dari jaringan.

---

# BAB IV IMPLEMENTASI DAN PENJELASAN SOURCE CODE

## 4.1 Struktur source code

| Berkas/folder | Tanggung jawab |
|---|---|
| [`lib/main.dart`](../lib/main.dart) | Entry point; inisialisasi plugin, tanggal lokal, dan pendaftaran service/controller GetX. |
| [`lib/app.dart`](../lib/app.dart) | Membuat `GetMaterialApp`, memilih tema terang/gelap dari `SettingsController`, dan menampilkan `AuthGate`. |
| [`lib/pages/main_shell.dart`](../lib/pages/main_shell.dart) | Lima tab navigasi dan `IndexedStack`. |
| [`lib/pages/home_page.dart`](../lib/pages/home_page.dart) | Ringkasan status unduhan, aksi cepat, dan unduhan terbaru. |
| [`lib/pages/downloads_page.dart`](../lib/pages/downloads_page.dart) | Daftar, pencarian, serta navigasi ke detail dan riwayat unduhan. |
| [`lib/widgets/download_card.dart`](../lib/widgets/download_card.dart) | Kartu item, progres, status, dan tombol kontrol. |
| [`lib/controllers/download_controller.dart`](../lib/controllers/download_controller.dart) | Antrean, status unduhan, simulasi, penyimpanan, notifikasi, serta pemanggilan downloader dan ledger. |
| [`lib/data/services/local_download_engine.dart`](../lib/data/services/local_download_engine.dart) | Menggunakan `background_downloader`, memvalidasi URL, memantau progres, dan memindahkan hasil ke shared Downloads. |
| [`lib/data/services/database_service.dart`](../lib/data/services/database_service.dart) | Membuat dan mengakses database SQLite lokal. |
| [`lib/data/models/download_item.dart`](../lib/data/models/download_item.dart) | Model item dan status unduhan, termasuk serialisasi ke/dari SQLite. |
| [`lib/pages/explore_page.dart`](../lib/pages/explore_page.dart) | Antarmuka pencarian, kategori, dan daftar katalog. |
| [`lib/data/services/catalog_service.dart`](../lib/data/services/catalog_service.dart) | HTTP Internet Archive, validasi JSON, metadata, dan URL berkas. |
| [`lib/pages/content_detail_page.dart`](../lib/pages/content_detail_page.dart) | Detail konten, pemilihan berkas, serta pemanggilan antrean unduhan. |
| [`lib/controllers/auth_controller.dart`](../lib/controllers/auth_controller.dart) | State UI autentikasi, pemulihan session, login, registrasi, dan logout. |
| [`lib/data/services/auth_service.dart`](../lib/data/services/auth_service.dart) | HTTP autentikasi, secure storage token, restore session, dan biometrik. |
| [`backend/app/main.py`](../backend/app/main.py) | Membuat aplikasi FastAPI, tabel, router, dan endpoint health. |
| [`backend/app/auth.py`](../backend/app/auth.py) | Endpoint registrasi/login/me/logout dan pemeriksaan session bearer. |
| [`backend/app/security.py`](../backend/app/security.py) | Hash/verify password Argon2id, token session acak, dan hash token SHA-256. |
| [`backend/app/assistant.py`](../backend/app/assistant.py) | Endpoint chat, autentikasi, request Gemini, dan pemetaan respons/error. |
| [`lib/controllers/settings_controller.dart`](../lib/controllers/settings_controller.dart) | State profil, tema, foto profil, dan masukan lokal. |
| [`lib/pages/profile_page.dart`](../lib/pages/profile_page.dart) | Antarmuka profil, biometrik, notifikasi, umpan balik, dan logout. |
| [`lib/pages/tools_page.dart`](../lib/pages/tools_page.dart) | Utilities: konversi, rekomendasi, chat, game, dan ledger. |
| [`lib/data/services/ai_recommendation_service.dart`](../lib/data/services/ai_recommendation_service.dart) | Tokenisasi konten dan pemeringkatan lokal berdasarkan riwayat. |
| [`lib/data/services/currency_rate_service.dart`](../lib/data/services/currency_rate_service.dart) | Mengambil kurs dari ExchangeRate-API dan mengonversi nominal. |
| [`lib/utils/time_zone_converter.dart`](../lib/utils/time_zone_converter.dart) | Konversi waktu WIB, WITA, WIT, dan London. |
| [`lib/pages/sensor_game_page.dart`](../lib/pages/sensor_game_page.dart) | UI, timer permainan, objek jatuh, collision, skor, nyawa, jeda, dan restart Paket Rush. |
| [`lib/utils/sensor_motion.dart`](../lib/utils/sensor_motion.dart) | Pemetaan akselerasi ke posisi kurir dan aturan dash gyroscope. |
| [`lib/data/services/blockchain_ledger_service.dart`](../lib/data/services/blockchain_ledger_service.dart) | Membuat dan memverifikasi rantai hash SHA-256 lokal. |
| [`lib/data/services/network_spot_service.dart`](../lib/data/services/network_spot_service.dart) | Izin/posisi lokasi, query Overpass, pemetaan tempat, dan jarak. |
| [`lib/data/services/notification_service.dart`](../lib/data/services/notification_service.dart) | Inisialisasi plugin dan notifikasi lokal. |
| [`test/`](../test/) | Tes Flutter unit/widget untuk service, controller, model, navigasi, dan logika sensor. |
| [`backend/tests/`](../backend/tests/) | Tes backend untuk registrasi, login, session, logout, dan validasi. |

## 4.2 Startup, dependency injection, tema, dan navigasi

`main()` memastikan Flutter binding siap, menginisialisasi downloader dan
format tanggal Indonesia, lalu mendaftarkan service/controller dengan `Get.put`.
Setelah itu `runApp` menjalankan `MagnetFlowApp`.

`MagnetFlowApp` mengambil `SettingsController`. Perubahan nilai tema reaktif
membangun ulang `GetMaterialApp` dengan tema terang atau gelap. `MainShell`
menyediakan lima destination: Beranda, Unduhan, Jelajah, Lokasi, dan Profil.
Halaman tab dipertahankan menggunakan `IndexedStack`; halaman detail dibuka
sebagai route GetX.

## 4.3 Registrasi, login, dan session

1. Halaman login mengirim email dan password ke `AuthService`.
2. Service mengirim request ke `/api/auth/register` atau `/api/auth/login`.
3. Backend memvalidasi data, memverifikasi password Argon2id, dan membuat
   session acak.
4. Server menyimpan hash token dan masa berlaku session; token dikirim ke
   aplikasi.
5. Aplikasi menyimpan token di `FlutterSecureStorage` dan mengirimkannya sebagai
   bearer token untuk endpoint yang memerlukan login.
6. Logout memanggil server untuk mencabut session dan tetap menghapus token
   lokal.

Biometrik memakai `local_auth` untuk membuka session yang sudah disimpan.

## 4.4 Katalog, antrean, dan unduhan

`CatalogService` meminta metadata Internet Archive, mengubah JSON menjadi
model `DigitalContent`, dan membentuk URL unduh dari identifier/nama berkas.
`ExplorePage` menyediakan pencarian dan kategori. Jika katalog tidak tersedia,
aplikasi dapat menampilkan katalog contoh yang diberi status fallback.

Saat pengguna memilih berkas live, `ContentDetailPage` mengirim URL ke
`DownloadController`. Controller memvalidasi URL HTTP/HTTPS, menyimpan record,
membatasi pekerjaan aktif paling banyak dua, lalu menjalankan
`LocalDownloadEngine`. Engine menggunakan `background_downloader`, melaporkan
progres/status dan memindahkan file selesai ke koleksi Downloads Android
melalui shared storage/MediaStore.

Item contoh tanpa URL memakai timer simulasi. Tombol jeda/lanjut/batal/coba lagi
memanggil jalur downloader untuk unduhan nyata dan mengubah timer/state untuk
simulasi. Perbedaan ini perlu dijelaskan saat demonstrasi agar progres
simulasi tidak dianggap transfer jaringan.

## 4.5 Database dan persistensi

`DatabaseService` membuat database `magnetflow_lite.db` dan tabel `downloads`
serta `ledger_blocks`. `DownloadItem.toMap()`/`fromMap()` mengubah model menjadi
baris database dan sebaliknya. Data penting meliputi status, progres, URL, dan
path file.

`SettingsController` menggunakan SharedPreferences untuk nama, foto profil,
tema, dan umpan balik. Umpan balik berisi nama, saran, kesan, dan timestamp;
data ini hanya disimpan lokal, tidak dikirim ke API. Kartu masukan pada Profil
menampilkan daftar yang sudah tersimpan.

Backend memakai SQLAlchemy dan dapat dikonfigurasi dengan SQLite lokal atau
PostgreSQL pada Docker. Tabel backend `users` dan `login_sessions` menyimpan
akun serta session.

## 4.6 Utilities: kurs dan waktu

`CurrencyRateService` meminta nilai tukar dari endpoint kurs berbasis USD.
`ToolsPage` menyediakan IDR, USD, EUR, dan JPY, lalu menghitung konversi
berdasarkan nilai yang diterima. Nilai kurs adalah informasi indikatif dan
bukan jaminan kurs transaksi bank.

`TimeZoneConverter` mengubah waktu pilihan ke WIB, WITA, WIT, dan London.
Zona London memakai aturan waktu setempat termasuk perubahan daylight saving.

## 4.7 Rekomendasi dan asisten LLM

`AIRecommendationService` mengubah kata pada judul/deskripsi konten dan riwayat
menjadi token, menghitung kemiripan cosine serta prior kategori, lalu
mengurutkan konten. Jika riwayat kosong, halaman memberi label rekomendasi awal
dan tidak mengklaim personalisasi.

`LlmChatService` mengirim pesan dan riwayat chat dengan bearer token ke
`/api/assistant/chat`. Backend memeriksa session dan konfigurasi Gemini sebelum
mengirim request upstream. API key Gemini hanya perlu tersedia di backend.

**Status yang perlu diverifikasi sebelum laporan final:** pada sesi pengujian
terakhir endpoint chat mengembalikan HTTP 503 dengan pesan LLM belum
dikonfigurasi. File `backend/.env` berisi konfigurasi key, tetapi backend harus
dijalankan dengan opsi `--env-file .env` agar konfigurasi dibaca. Setelah
restart, kirim chat uji dan catat hasil aktual pada lembar evaluasi; jangan
menulis bahwa Gemini berhasil sebelum uji tersebut sukses.

## 4.8 Paket Rush, lokasi, notifikasi, dan ledger

- **Paket Rush:** berlangsung 45 detik, memiliki tiga nyawa, memberi skor saat
  mengambil paket dan mengurangi nyawa saat terkena virus. Accelerometer X
  menggerakkan kurir. Gyroscope Z melewati ambang `2.2 rad/s` untuk dash selama
  750 ms dengan cooldown 2 detik. Ambang dan kenyamanan kontrol perlu dicoba di
  perangkat fisik.
- **Network Spots:** Geolocator meminta posisi dan izin lokasi. Service
  mengirim query ke Overpass dengan endpoint cadangan dan radius pencarian
  sekitar 4.500 meter. FlutterMap menampilkan tile OpenStreetMap. Data Wi-Fi
  hanya berasal dari tag di OpenStreetMap.
- **Notifikasi:** `NotificationService` membungkus
  `flutter_local_notifications`. Permission Android dapat diminta saat uji
  notifikasi. `background_downloader` juga mengatur notifikasi tugas unduhan.
- **Ledger:** setiap download selesai menghasilkan payload JSON, `previous_hash`,
  timestamp, dan hash SHA-256. `verifyChain()` menghitung ulang hash dan
  memeriksa urutan. Data hanya ada dalam SQLite perangkat, bukan di Sepolia.

## 4.9 Screenshot aplikasi

Tempatkan screenshot asli dari aplikasi yang berjalan pada perangkat di folder
`docs/screenshots/`. Jangan mengganti screenshot pengujian dengan gambar
generatif, karena screenshot digunakan sebagai bukti hasil implementasi.

| No. | Bukti layar yang perlu diambil | Nama file yang disarankan |
|---|---|---|
| 1 | Beranda, statistik, dan aksi cepat | `screenshots/01-beranda.png` |
| 2 | Login dan/atau formulir registrasi | `screenshots/02-login-registrasi.png` |
| 3 | Katalog, pencarian, dan kategori | `screenshots/03-katalog.png` |
| 4 | Detail item dan pemilihan berkas live | `screenshots/04-detail-konten.png` |
| 5 | Antrean unduhan dan progres | `screenshots/05-antrean-unduhan.png` |
| 6 | Profil, foto, dan umpan balik tersimpan | `screenshots/06-profil-umpan-balik.png` |
| 7 | Utilities dan konverter | `screenshots/07-utilities.png` |
| 8 | Paket Rush sedang dimainkan | `screenshots/08-paket-rush.png` |
| 9 | Network Spots dengan izin lokasi | `screenshots/09-network-spots.png` |
| 10 | Ledger serta hasil verifikasi | `screenshots/10-ledger.png` |
| 11 | Notifikasi Android setelah unduhan/uji | `screenshots/11-notifikasi.png` |
| 12 | Chat LLM setelah berhasil dikonfigurasi | `screenshots/12-chat-llm.png` |

Untuk menampilkan screenshot di PDF setelah berkas tersedia, tambahkan sintaks
Markdown berikut pada bagian yang sesuai:

```markdown
![Beranda MagnetFlow Lite](screenshots/01-beranda.png)
```

---

# BAB V PENGUJIAN DAN EVALUASI PERANGKAT LUNAK

## 5.1 Lingkungan dan hasil pengujian otomatis

Pemeriksaan berikut dijalankan pada workspace proyek:

| Pemeriksaan | Hasil |
|---|---|
| `flutter analyze` | Lulus; tidak ditemukan issue pada pemeriksaan terakhir. |
| `flutter test` | 34 tes lulus. |
| `.\.venv\Scripts\python.exe -m pytest` dari folder `backend` | 3 tes lulus. |
| Android build | APK debug berhasil dibuat sebelum perubahan terbaru pada tampilan umpan balik; build ulang diperlukan untuk menyertakan perubahan terakhir. |
| Uji fisik Paket Rush, lokasi, notifikasi, unduhan file, dan LLM | Belum seluruhnya dikonfirmasi; isi lembar uji manual di bawah. |

Tes otomatis menggunakan mock/fake untuk beberapa API dan plugin. Hasil
tersebut memvalidasi kode sesuai skenario tes, tetapi tidak membuktikan semua
layanan eksternal atau perangkat fisik selalu berhasil.

## 5.2 Ringkasan cakupan tes otomatis

| Area | Cakupan yang sudah diuji | Hasil |
|---|---|---|
| Login/session Flutter | Token disimpan, session expired dibersihkan, logout membersihkan token lokal saat server tidak dapat diakses. | Lulus |
| API auth backend | Registrasi, login, session dapat dicabut, email duplikat, password tidak valid, dan pesan kesalahan login. | Lulus |
| Antrean unduhan | Maksimal dua simulasi aktif; URL unduhan dipertahankan; URL non-HTTP ditolak; migrasi file privat diuji. | Lulus |
| Katalog | Pemetaan hasil pencarian/detail dan penanganan status HTTP non-sukses. | Lulus |
| Rekomendasi | Pemeringkatan konten dan label cold-start tanpa riwayat. | Lulus |
| Konverter | Kurs dan validasi respons; WIB/WITA/WIT/London termasuk aturan daylight saving. | Lulus |
| Network Spots | Request Overpass, fallback endpoint, parsing, dan status error dengan HTTP tiruan. | Lulus |
| Ledger | Rantai valid terverifikasi dan konten yang diubah terdeteksi. | Lulus |
| Sensor | Batas gerak, aktivasi dash, durasi, dan cooldown. | Lulus |
| Tampilan umpan balik | Isi tersimpan ditampilkan dan format rusak memberi pesan. | Lulus |
| Integrasi Gemini live | Tidak diuji sukses dalam hasil ini; backend sebelumnya mengembalikan 503 karena konfigurasi belum dimuat. | Perlu uji manual |

## 5.3 Lembar pengujian black-box perangkat lunak

Isi kolom **Hasil aktual** dan **Status** setelah menjalankan skenario pada
perangkat yang akan dipakai untuk presentasi. Jangan menandai lulus hanya
berdasarkan tes unit.

| ID | Skenario dan langkah | Hasil yang diharapkan | Hasil aktual | Status |
|---|---|---|---|---|
| M-01 | Jalankan backend dan buka `/api/health`. | Respons JSON menunjukkan status API `ok`. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-02 | Daftar dengan email baru dan password minimal 12 karakter, lalu logout dan login lagi. | Registrasi berhasil; login membuat session; logout mengakhiri session. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-03 | Aktifkan biometrik dari Profil, tutup/buka kembali aplikasi. | Perangkat meminta biometrik untuk membuka session, jika fitur tersedia. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-04 | Cari item di Jelajah, buka detail, pilih berkas ber-URL, mulai unduhan. | Progres nyata muncul dan file selesai terlihat di folder Downloads. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-05 | Jeda, lanjutkan, batalkan, dan coba lagi unduhan live. | Status dan progres berubah sesuai aksi; operasi ditangani downloader. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-06 | Tambahkan item contoh dari aksi simulasi. | Item masuk antrean dan progres simulasi berjalan; tidak diklaim sebagai file live. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-07 | Simpan masukan saran dan kesan, lalu buka kembali Profil. | Nama, saran, kesan, dan tanggal muncul di bawah tombol Kirim masukan. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-08 | Ubah tema gelap/terang dan foto profil. | Preferensi tersimpan dan tampil kembali setelah halaman dibuka ulang. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-09 | Ubah nominal dan mata uang pada Utilities. | Konversi tampil setelah kurs tersedia; error ditampilkan bila jaringan gagal. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-10 | Pilih waktu dan periksa WIB, WITA, WIT, serta London. | Empat zona waktu ditampilkan dengan waktu yang sesuai. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-11 | Minta izin notifikasi lalu kirim notifikasi uji. | Notifikasi terlihat di panel sistem Android setelah izin diberikan. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-12 | Buka Lokasi dengan GPS dan internet aktif. | Posisi/peta dimuat dan tempat sekitar ditampilkan atau pesan kosong/error yang jelas. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-13 | Mainkan Paket Rush: miringkan HP dan lakukan gerakan dash. | Kurir bergerak; dash dapat dipicu; paket, virus, waktu, dan nyawa berjalan. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-14 | Selesaikan satu unduhan dan buka Blockchain unduhan. | Ledger bertambah dan verifikasi rantai menyatakan valid. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |
| M-15 | Dengan backend berjalan memakai `--env-file .env`, kirim pesan melalui LLM. | Chat menerima respons Gemini dan tidak menampilkan “LLM belum dikonfigurasi”. | [Isi setelah uji] | [ ] Lulus [ ] Gagal |

## 5.4 Lembar evaluasi pengguna

Evaluator dapat memberi nilai 1–5: **1 = sangat kurang**, **2 = kurang**,
**3 = cukup**, **4 = baik**, **5 = sangat baik**.

| No. | Aspek evaluasi | Nilai (1–5) | Catatan evaluator |
|---|---|---:|---|
| 1 | Kemudahan memahami menu dan navigasi |  |  |
| 2 | Keterbacaan teks dan konsistensi warna |  |  |
| 3 | Kemudahan mencari serta memilih konten |  |  |
| 4 | Kejelasan informasi status/progres unduhan |  |  |
| 5 | Kemudahan menggunakan utilities dan Paket Rush |  |  |
| 6 | Kejelasan pesan error/izin/koneksi |  |  |
| 7 | Kestabilan aplikasi selama pengujian |  |  |
| 8 | Kesesuaian fitur dengan tema MagnetFlow |  |  |

**Nama evaluator:** ____________________  
**Tanggal pengujian:** __________________  
**Perangkat/versi Android:** ____________  
**Saran evaluator:**  

________________________________________________________________________

________________________________________________________________________

---

# BAB VI KESIMPULAN DAN SARAN

## 6.1 Kesimpulan

MagnetFlow Lite telah menggabungkan fitur mobile yang relevan dengan tema
pengelola unduhan: katalog dan pemilihan konten, antrean dan penyimpanan lokal,
akun/session, Utilities, lokasi, notifikasi, rekomendasi, LLM, game sensor, dan
ledger hash-chain. Kode Flutter melewati `flutter analyze` dan 34 tes Flutter
lulus; 3 tes backend juga lulus pada pemeriksaan yang menjadi dasar laporan.

Implementasi mencakup gabungan unduhan nyata dan simulasi. Item katalog live
dengan URL diproses oleh downloader; item contoh tanpa URL hanya disimulasikan.
Oleh karena itu, presentasi perlu menyebutkan jalur mana yang sedang
ditunjukkan.

## 6.2 Keterbatasan dan pekerjaan lanjutan

1. Uji ulang Gemini setelah Uvicorn dijalankan dengan konfigurasi
   `backend/.env`; keberhasilan jawaban belum dikonfirmasi.
2. Isi lembar uji manual dan ambil screenshot langsung dari perangkat Android.
3. Uji unduhan nyata, izin penyimpanan/notifikasi/lokasi, dan sensor pada HP
   sasaran.
4. Backend lokal memakai SQLite; deployment PostgreSQL/cloud dan keamanan
   operasi produksi perlu diuji terpisah.
5. Umpan balik masih tersimpan di perangkat, belum tersinkron ke backend.
6. Rekomendasi merupakan pemeringkatan content-based ringan, bukan model yang
   dilatih.
7. Ledger lokal bukan blockchain publik. Integrasi Ethereum Sepolia—jika
   dibutuhkan oleh penilaian—merupakan pengembangan terpisah yang memerlukan
   smart contract, wallet, dan pengelolaan transaksi/test ETH.
8. Ketersediaan katalog, kurs, peta, Overpass, dan Gemini bergantung pada
   jaringan serta layanan eksternal.

---

# LAMPIRAN: PROMPT GAMBAR DAN SCREENSHOT

## A. Prompt ilustrasi sampul

Prompt berikut untuk ilustrasi dekoratif sampul, bukan bukti tampilan aplikasi:

> Buat ilustrasi sampul laporan akademik bertema aplikasi mobile pengelola
> unduhan bernama MagnetFlow Lite. Tampilkan sebuah smartphone generik dengan
> ikon paket unduhan, progress bar, aliran data, dan aksen peta lokasi. Gaya
> modern, bersih, profesional, warna teal dan biru tua dengan latar terang,
> komposisi vertikal A4 dengan ruang kosong di bagian atas untuk judul. Jangan
> membuat logo merek pihak ketiga, jangan menulis teks acak, jangan menampilkan
> kredensial, dan jangan menggambarkan UI palsu sebagai screenshot produk.

## B. Prompt ilustrasi arsitektur

> Buat diagram arsitektur aplikasi mobile yang rapi dan mudah dibaca untuk
> laporan akademik. Susun Flutter Android di kiri, FastAPI backend di tengah,
> dan layanan eksternal di kanan. Tampilkan komponen UI/GetX, service, SQLite
> lokal, SharedPreferences, secure storage, Android sensor/lokasi/notifikasi,
> FastAPI auth dan chat, database server SQLite/PostgreSQL, Internet Archive,
> ExchangeRate-API, OpenStreetMap/Overpass, serta Gemini. Gunakan panah berlabel
> untuk aliran data dan warna yang konsisten. Jangan mengarang komponen cloud
> yang belum ada. Jika label gambar tidak akurat, gunakan diagram PlantUML pada
> BAB III sebagai sumber kebenaran.

## C. Prompt ilustrasi alur unduhan

> Buat diagram alur sederhana untuk aplikasi pengelola unduhan: pengguna
> mencari katalog, memilih konten dan berkas, aplikasi memeriksa apakah URL
> unduhan tersedia. Jika tersedia, unduh melalui background downloader,
> pantau progres, simpan ke Downloads Android, simpan metadata ke SQLite,
> buat catatan hash, lalu kirim notifikasi. Jika item contoh tidak memiliki
> URL, jalankan simulasi antrean dan beri label simulasi. Tampilkan keputusan
> bercabang dengan jelas; jangan mengklaim bahwa jalur simulasi mengunduh file.

## D. Diagram PlantUML sebagai sumber diagram

Use case, arsitektur, ERD, dan alur unduhan PlantUML telah disertakan pada
[BAB III](#bab-iii-analisis-dan-perancangan-perangkat-lunak). Blok tersebut
dapat dirender memakai PlantUML atau ekstensi PlantUML editor dan diekspor
sebagai gambar untuk dokumen PDF.

## E. Screenshot nyata yang harus dilampirkan

Screenshot merupakan bukti dari versi aplikasi yang diuji, sehingga ambil
langsung dari HP/emulator dan simpan sesuai daftar pada
[Subbab 4.9](#49-screenshot-aplikasi). Jika suatu fitur belum berhasil diuji,
jangan membuat screenshot seolah-olah fitur tersebut berhasil; catat statusnya
di lembar pengujian.
