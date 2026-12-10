<div align="center">

# Holy Grail POS

**Aplikasi kasir dan manajemen restoran: transaksi yang aman, stok yang akurat, laporan yang langsung terbaca.**

[![CI](https://github.com/Rangggase/Holy-Grail/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rangggase/Holy-Grail/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12%20%7C%203.13-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.x-D71F00)
![Database](https://img.shields.io/badge/Database-SQLite%20%7C%20PostgreSQL-0F5C4D)
![Tests](https://img.shields.io/badge/tests-120%20passed-0F5C4D)

[Tampilan](#tampilan) · [Fitur](#fitur) · [Sorotan teknis](#sorotan-teknis) · [Mulai cepat](#mulai-cepat) · [Database & DBeaver](#membuka-database-di-dbeaver) · [Arsitektur](docs/ARCHITECTURE.md)

<img src="docs/screenshots/pos-terminal.png" alt="Layar POS Terminal: daftar menu di kiri dan panel pesanan di kanan" width="100%">

</div>

> **In English:** a restaurant point-of-sale and back-office app with atomic checkout, stock control, role-based access, an analytics dashboard and a relational schema (SQLite or PostgreSQL). Built with Streamlit and SQLAlchemy as an Information Systems portfolio project. The interface is in Indonesian.

## Tentang proyek

Restoran kecil sering mencatat pesanan secara manual: total dan kembalian salah hitung, stok tidak terpantau, dan pemilik tidak tahu menu apa yang paling laku. Holy Grail POS menyelesaikan tiga hal itu dalam satu aplikasi, dengan dua peran: **kasir** untuk melayani pesanan dan **admin** untuk mengelola toko.

| Masalah | Solusi |
|---|---|
| Total dan kembalian salah hitung | Dihitung di server dari harga di database; nota langsung tampil |
| Pesanan melebihi stok | Stok dikurangi secara atomik saat bayar; pembayaran ditolak bila stok kurang |
| Harga berubah, laporan lama ikut berubah | Harga disalin (*snapshot*) ke setiap baris transaksi |
| Tidak tahu jam sibuk dan menu terlaris | Dasbor analitik, segmentasi pelanggan, ekspor CSV |

## Tampilan

### Dasbor Analitik
<img src="docs/screenshots/dashboard.png" alt="Dasbor analitik: empat kartu KPI, tren omzet, produk terlaris, jam sibuk, stok menipis, dan metode pembayaran" width="100%">

<table>
<tr>
<td width="50%"><b>Menu &amp; Stok</b><br><img src="docs/screenshots/menu-stok.png" alt="Halaman pengelolaan menu dan stok"></td>
<td width="50%"><b>Riwayat Transaksi</b><br><img src="docs/screenshots/riwayat.png" alt="Halaman riwayat transaksi dengan filter dan ekspor CSV"></td>
</tr>
<tr>
<td width="50%"><b>Nota setelah pembayaran</b><br><img src="docs/screenshots/nota.png" alt="Nota pembayaran di panel kanan kasir"></td>
<td width="50%"><b>Tampilan tablet kasir</b><br><img src="docs/screenshots/tablet-kasir.png" alt="Layar kasir pada ukuran tablet"></td>
</tr>
<tr>
<td width="50%"><b>Masuk</b><br><img src="docs/screenshots/login.png" alt="Halaman masuk staf"></td>
<td width="50%"></td>
</tr>
</table>

<sub>Semua gambar memakai data demo fiktif yang dibangkitkan oleh <code>scripts/seed_demo.py</code>.</sub>

## Fitur

**POS Terminal (kasir)**
- Kartu produk dengan harga dan sisa stok, pencarian, dan filter kategori
- Panel pesanan yang selalu terlihat, dengan tombol −/+ yang nyaman disentuh
- Pembayaran Tunai, QRIS, atau Debit/Kredit; tombol uang cepat dan kembalian otomatis
- Saran menu berdasarkan cuaca, jumlah rombongan, dan riwayat penjualan, lengkap dengan alasannya
- Nota di layar dan dapat diunduh

**Dasbor admin**
- Omzet, jumlah transaksi, rata-rata keranjang, dan menu terlaris per periode
- Tren penjualan, jam sibuk, metode pembayaran, dan peringatan stok menipis
- Segmentasi pelanggan dari total belanja
- Pengelolaan menu, harga, dan stok dengan riwayat mutasi
- Riwayat transaksi dengan filter dan ekspor CSV

## Sorotan teknis

| Topik | Penerapan |
|---|---|
| **Integritas data** | 6 tabel relasional dengan `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, dan `CHECK` di level database |
| **Konkurensi** | `UPDATE … WHERE stock >= qty` dalam satu transaksi. Diuji dengan 6 pembayaran bersamaan pada stok 3: tepat 3 berhasil |
| **Idempotensi** | Kunci unik per keranjang, sehingga klik ganda tidak membuat transaksi ganda |
| **Keamanan** | Password di-hash `scrypt`, akses berbasis peran, validasi input, query terparameter, HTML di-*escape*, CSV aman dari *formula injection* |
| **Arsitektur berlapis** | `ui → services → database`; logika bisnis tidak bergantung pada Streamlit sehingga mudah diuji |
| **Aksesibilitas** | Kontras warna WCAG AA diuji otomatis, angka tabular, target sentuh 44px |

```mermaid
flowchart LR
    B[Browser / tablet] --> A[app.py<br/>router & peran]
    A --> UI[ui/<br/>kasir · admin]
    UI --> S[services/<br/>checkout · menu · reports · auth]
    S --> D[(SQLite / PostgreSQL)]
```

Diagram alur transaksi dan ERD lengkap ada di **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Mulai cepat

Prasyarat: Python 3.11 atau lebih baru.

```bash
git clone https://github.com/Rangggase/Holy-Grail.git
cd Holy-Grail
python -m venv .venv
.venv/Scripts/activate            # Windows. Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # isi ADMIN_PASSWORD dan KASIR_PASSWORD (min. 8 karakter, huruf + angka)
python -m scripts.init_db --demo  # skema, 70 menu, 2 akun, ±6.000 transaksi fiktif
streamlit run app.py
```

Buka <http://localhost:8501>, lalu masuk dengan username `admin` atau `kasir` dan password dari `.env`. Bila password dikosongkan, `init_db` membuat password acak dan menampilkannya satu kali. Tambahkan `--reset` untuk membuat ulang database dari awal.

## Membuka database di DBeaver

Database default adalah satu file SQLite: `data/holygrail.db`, dibuat oleh `init_db`.

1. DBeaver → **Database → New Database Connection** → **SQLite** → *Next*
2. Pada **Path**, pilih file `data/holygrail.db` di folder proyek (username dan password dikosongkan)
3. **Test Connection** → **Finish**
4. Klik kanan database → **View Diagram** untuk melihat relasi antar tabel

Skema SQL lengkap: [docs/schema.sql](docs/schema.sql).

<details>
<summary><b>Memakai PostgreSQL</b></summary>

Isi `DATABASE_URL=postgresql+psycopg2://user:password@host:5432/holygrail` di `.env`, jalankan `pip install psycopg2-binary`, lalu `python -m scripts.init_db --demo`. Di DBeaver pilih driver **PostgreSQL** dengan host, port, dan database yang sama.

</details>

## Pengujian

```bash
pip install -r requirements-dev.txt
pytest --cov=holygrail --cov=scripts
```

**120 tes lulus**, cakupan baris **92%**. [GitHub Actions](https://github.com/Rangggase/Holy-Grail/actions) menjalankannya pada Python 3.11, 3.12, dan 3.13.

| Jenis | Jumlah | Yang diverifikasi |
|---|---|---|
| Unit | 80 | Validasi input, hash password, pembatas login, aturan rekomendasi, kontras WCAG AA, routing per peran |
| Integrasi | 31 | Checkout atomik dan konkurensi, constraint database, autentikasi, stok, laporan, ekspor CSV |
| End-to-end | 9 | Aplikasi dijalankan lewat Streamlit AppTest: login, alur penjualan sampai nota, pembatasan akses admin |

## Struktur folder

```
app.py              entry point Streamlit
holygrail/
  services/         logika bisnis (auth, menu, customers, checkout, reports, recommender)
  ui/               design system, app shell, layar kasir dan admin
  db.py             skema database
scripts/            inisialisasi database & data demo
tests/              unit, integrasi, end-to-end
docs/               arsitektur, skema SQL, screenshot
legacy/             arsip prototipe awal (tidak dipakai)
```

## Batasan & rencana

Ini proyek portofolio untuk dijalankan di jaringan lokal, belum untuk produksi:

- Pembatas login berlaku per sesi browser, belum per alamat IP
- Belum ada HTTPS bawaan, 2FA, pengelolaan akun staf lewat antarmuka, atau retur/pembatalan transaksi
- SQLite cocok untuk satu toko; untuk banyak cabang gunakan PostgreSQL
- Saran menu berbasis aturan dan riwayat, bukan model *machine learning*

## Perjalanan proyek

Versi awal adalah prototipe Streamlit dengan model TensorFlow dan password yang tertulis di kode. Versi 2 dirombak total: skema relasional baru, lapisan layanan yang teruji, autentikasi berperan, dan antarmuka yang didesain ulang. Kode lama disimpan di [`legacy/`](legacy/) sebagai perbandingan.

## Pembuat

Dibuat oleh [**@Rangggase**](https://github.com/Rangggase), mahasiswa Sistem Informasi.
