# C. Dokumentasi Proses Analisis

## C.1 Metodologi Analisis
Pemodelan terstruktur & berorientasi objek: **DFD** (Context, Level 1, Level 2), **Use Case**, **Activity Diagram (swimlane)**, dan **Flowchart**. DFD digambar dengan Mermaid (flowchart) — entitas luar = kotak, proses = lingkaran/kapsul, data store = silinder.

## C.2 Diagram Konteks (DFD Level 0)
```mermaid
flowchart LR
    PUB[Publik]
    PEL[Pelanggan]
    ADM[Admin]
    SYS((Sistem Tracking Resi))
    PUB -- nomor resi --> SYS
    SYS -- status & riwayat paket --> PUB
    PEL -- data registrasi, login, nomor resi --> SYS
    SYS -- dashboard, detail & timeline paket --> PEL
    ADM -- login, data pengiriman, update status, pencarian pelanggan --> SYS
    SYS -- dashboard, daftar pengiriman/pelanggan, laporan --> ADM
```

## C.3 DFD Level 1
```mermaid
flowchart LR
    PUB[Publik]
    PEL[Pelanggan]
    ADM[Admin]
    P1((1.0 Pelacakan Publik))
    P2((2.0 Autentikasi & Registrasi))
    P3((3.0 Portal Pelanggan))
    P4((4.0 Kelola Pengiriman))
    P5((5.0 Update Status & Riwayat))
    P6((6.0 Kelola Pelanggan & Laporan))
    D1[(D1 users)]
    D2[(D2 pengiriman)]
    D3[(D3 riwayat_pengiriman)]

    PUB -- nomor resi --> P1
    P1 -- hasil pelacakan --> PUB
    P1 <--> D2
    P1 <--> D3

    PEL -- data registrasi / kredensial --> P2
    ADM -- kredensial --> P2
    P2 <--> D1
    P2 -- sesi & role --> PEL
    P2 -- sesi & role --> ADM

    PEL -- nomor resi --> P3
    P3 -- dashboard, detail, timeline --> PEL
    P3 <--> D2
    P3 <--> D3

    ADM -- data pengiriman --> P4
    P4 -- daftar & detail --> ADM
    P4 <--> D2
    P4 -- daftar akun pelanggan --> D1

    ADM -- status baru, lokasi, keterangan --> P5
    P5 --> D2
    P5 --> D3

    ADM -- kata kunci pelanggan --> P6
    P6 -- daftar pelanggan, laporan --> ADM
    P6 <--> D1
    P6 <--> D2
```

## C.4 DFD Level 2 — Proses 5.0 Update Status & Riwayat
```mermaid
flowchart LR
    ADM[Admin]
    P51((5.1 Validasi Token & Input))
    P52((5.2 Kunci Data Paket))
    P53((5.3 Ubah Status Utama))
    P54((5.4 Simpan Riwayat))
    D2[(D2 pengiriman)]
    D3[(D3 riwayat_pengiriman)]
    ADM -- form update --> P51
    P51 -- pesan error --> ADM
    P51 -- data valid --> P52
    P52 <--> D2
    P52 --> P53
    P53 --> D2
    P53 --> P54
    P54 --> D3
    P54 -- pesan sukses --> ADM
```

## C.5 Use Case Diagram
```plantuml
@startuml
left to right direction
actor "Publik" as PUB
actor "Pelanggan" as PEL
actor "Admin" as ADM
PEL -|> PUB

rectangle "Sistem Tracking Resi" {
  usecase "UC01 Lacak Resi (tanpa login)" as UC01
  usecase "UC02 Registrasi Pelanggan" as UC02
  usecase "UC03 Login" as UC03
  usecase "UC04 Logout" as UC04
  usecase "UC05 Lihat Dashboard Pelanggan" as UC05
  usecase "UC06 Lacak Resi Milik Sendiri" as UC06
  usecase "UC07 Lihat Detail & Timeline Paket" as UC07
  usecase "UC08 Lihat Dashboard Admin" as UC08
  usecase "UC09 Tambah Pengiriman" as UC09
  usecase "UC10 Ubah Pengiriman" as UC10
  usecase "UC11 Lihat Daftar & Detail Pengiriman" as UC11
  usecase "UC12 Update Status & Riwayat" as UC12
  usecase "UC13 Kelola/Cari Pelanggan" as UC13
  usecase "UC14 Lihat Laporan Pengiriman" as UC14
}
PUB --> UC01
PUB --> UC02
PEL --> UC03
ADM --> UC03
PEL --> UC04
ADM --> UC04
PEL --> UC05
PEL --> UC06
PEL --> UC07
ADM --> UC08
ADM --> UC09
ADM --> UC10
ADM --> UC11
ADM --> UC12
ADM --> UC13
ADM --> UC14
UC12 ..> UC11 : <<include>>
UC05 ..> UC03 : <<include>>
@enduml
```

### Deskripsi Use Case (utama)

**UC01 — Lacak Resi (tanpa login)**
| Item | Isi |
|------|-----|
| Aktor | Publik |
| Prasyarat | Memiliki nomor resi |
| Alur utama | 1. Buka halaman utama. 2. Isi nomor resi. 3. Kirim. 4. Sistem menampilkan status dan riwayat. |
| Alur alternatif | Nomor tidak ditemukan → pesan tidak ditemukan |
| Pascakondisi | Informasi paket tampil |

**UC02 — Registrasi Pelanggan**
| Item | Isi |
|------|-----|
| Aktor | Publik |
| Alur utama | 1. Buka form registrasi. 2. Isi nama, username, telepon, password, konfirmasi. 3. Sistem memvalidasi (token CSRF; username 3–50 karakter alfanumerik/`._-`; telepon 8–15 digit; password 8–72 karakter; konfirmasi cocok). 4. Akun dibuat dengan role `pelanggan` (password di-hash). |
| Alur alternatif | Validasi gagal / username sudah dipakai → pesan error |

**UC03 — Login**
| Item | Isi |
|------|-----|
| Aktor | Admin, Pelanggan |
| Alur utama | Isi username & password → sistem verifikasi → sesi dibuat → diarahkan ke dashboard sesuai role |
| Alternatif | Kredensial salah → pesan error. Sesi berakhir setelah 30 menit tidak aktif |

**UC06 — Lacak Resi Milik Sendiri**
| Item | Isi |
|------|-----|
| Aktor | Pelanggan (login) |
| Alur utama | Masukkan nomor resi → sistem mencari resi dengan `pelanggan_id` = akun yang login → buka halaman detail |
| Alternatif | Kosong / > 50 karakter / tidak ditemukan pada akun → pesan error |

**UC09 — Tambah Pengiriman**
| Item | Isi |
|------|-----|
| Aktor | Admin |
| Alur utama | Isi data pengirim, penerima, kota, layanan, berat, biaya, tanggal, estimasi; opsional pilih akun pelanggan → sistem membuat nomor resi unik berawalan `RESI-` dan menyimpan dengan status awal `menunggu` |
| Alternatif | Akun pelanggan tidak valid → pesan error |

**UC12 — Update Status & Riwayat**
| Item | Isi |
|------|-----|
| Aktor | Admin |
| Alur utama | Pilih paket → isi status riwayat, status utama (opsional), lokasi, keterangan, waktu kejadian → sistem validasi (token CSRF, panjang field) → transaksi: kunci paket, ubah status utama, simpan riwayat → pesan sukses |
| Alternatif | Validasi gagal → pesan error spesifik |

## C.6 Activity Diagram (Swimlane) — Proses Pengiriman dan Pelacakan
```plantuml
@startuml
|Admin|
start
:Login;
:Tambah pengiriman;
|Sistem|
:Validasi data;
:Buat nomor resi (RESI-...);
:Simpan pengiriman (status: menunggu);
|Admin|
:Update status & riwayat;
|Sistem|
:Validasi token & input;
:Simpan status utama + riwayat (transaksi);
|Pelanggan / Publik|
:Masukkan nomor resi;
|Sistem|
if (Resi ditemukan?) then (ya)
  :Tampilkan status & timeline;
else (tidak)
  :Tampilkan pesan tidak ditemukan;
endif
|Pelanggan / Publik|
:Lihat hasil;
stop
@enduml
```

## C.7 Flowchart — Login & Pembatasan Akses
```mermaid
flowchart TD
    A([Mulai]) --> B[Buka halaman terproteksi]
    B --> C{Sesi aktif?}
    C -- Tidak --> L[Arahkan ke halaman login]
    C -- Ya --> D{Idle lebih dari 30 menit?}
    D -- Ya --> E[Hapus sesi] --> L
    D -- Tidak --> F{Role sesuai halaman?}
    F -- Tidak --> L
    F -- Ya --> G[Tampilkan halaman]
    G --> H([Selesai])
    L --> H
```

## C.8 Analisis Kebutuhan Fungsional & Prioritas
Lihat tabel K001–K013 pada [A-identifikasi-kebutuhan.md](A-identifikasi-kebutuhan.md). Prioritas **Tinggi**: pelacakan, autentikasi, tambah pengiriman, update status, dashboard.

## C.9 Analisis Proses Bisnis
1. **Pembuatan paket** — Admin membuat pengiriman; nomor resi otomatis; status awal `menunggu`.
2. **Penautan pelanggan** — pengiriman dapat ditautkan ke akun pelanggan (`pelanggan_id`); trigger memastikan akun tersebut ber-role `pelanggan`.
3. **Pembaruan status** — status utama: `menunggu`, `dalam perjalanan`, `berhasil`, `bermasalah`; setiap pembaruan menambah baris riwayat.
4. **Pelacakan** — Publik via nomor resi; Pelanggan hanya paket miliknya.
5. **Pelaporan** — Admin melihat dashboard rekap status dan halaman laporan.

## C.10 Evaluasi, Risiko, Kesimpulan
Seluruh kebutuhan terpetakan ke use case UC01–UC14. Risiko utama: konsistensi data pelanggan–pengiriman (ditangani relasi & trigger). Analisis menghasilkan model proses yang siap menjadi dasar desain.
