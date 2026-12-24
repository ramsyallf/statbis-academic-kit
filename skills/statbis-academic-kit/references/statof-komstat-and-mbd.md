# Statistika Resmi (Statof), Komputasi Statistika (Komstat), & Basis Data (MBD)

Referensi mata kuliah statistika resmi pemerintah serta komputasi dan manajemen basis data Program Studi D4 Statistika Bisnis ITS (**Statistika Resmi / `Statof`**, **Komputasi Statistika / `Komstat`**, dan **Manajemen Basis Data / `MBD`**).

---

## Bagian A — Statistika Resmi / Pemerintah (`Statof`)

### 1. Sumber Data & Kepatuhan Sitasi BPS
- Wajib merujuk data resmi **Badan Pusat Statistik (BPS)** (*Provinsi/Kabupaten/Kota Dalam Angka*, Berita Resmi Statistik, atau tabel dinamis `bps.go.id`) dengan mencantumkan **judul tabel lengkap, wilayah, periode data, dan tahun publikasi**.

### 2. Empat Domain Indikator Utama
1. **Demografi & Piramida Penduduk:**
   - Laju Pertumbuhan Penduduk (geometrik/eksponensial), **Sex Ratio** ($\frac{L}{P} \times 100$), **Rasio Ketergantungan (*Dependency Ratio*)** ($\frac{P_{0\text{–}14} + P_{65+}}{P_{15\text{–}64}} \times 100$), kepadatan penduduk, serta analisis bentuk **Piramida Penduduk** (Ekspansif / Stasioner / Konstruktif & indikasi bonus demografi).
2. **Indeks Harga Konsumen (IHK) & Inflasi:**
   - Perhitungan indeks harga (**Laspeyres, Paasche, Fisher**, serta **IHK Modified Laspeyres** berdasarkan kelompok pengeluaran).
   - Bedakan tegas: **Inflasi Bulanan (MtM)**, **Tahun Kalender (YtD)**, dan **Tahunan (YoY)**, serta identifikasi komoditas penyumbang andil inflasi/deflasi terbesar.
3. **Ketenagakerjaan (SAKERNAS):**
   - Klasifikasi Penduduk Usia Kerja ($\ge 15$ tahun) → Angkatan Kerja (Bekerja + Pengangguran Terbuka) vs Bukan Angkatan Kerja.
   - Hitung & interpretasikan **TPAK** (Tingkat Partisipasi Angkatan Kerja) dan **TPT** (Tingkat Pengangguran Terbuka).
4. **PDRB & Pertumbuhan Ekonomi:**
   - Bedakan **PDRB ADHB** (Atas Dasar Harga Berlaku — untuk struktur/distribusi persentase sektor) vs **PDRB ADHK** (Atas Dasar Harga Konstan — untuk **laju pertumbuhan ekonomi riil**), baik menurut **Lapangan Usaha (17 sektor)** maupun **Pengeluaran**.

---

## Bagian B — Komputasi Statistika (`Komstat`) & Manajemen Basis Data (`MBD`)

### 1. Komputasi Statistika (`Komstat`)
- **R & R Markdown (`.R` / `.Rmd`):** Struktur skrip modular (fungsi bersih, vektorisasi, `tidyverse`/`ggplot2`), laporan dinamis `.Rmd` → HTML/PDF/Word lengkap dengan *chunk options* rapi (`echo`, `warning=FALSE`, `message=FALSE`).
- **Excel VBA / Macro (`.xlsm`):** Otomatisasi perhitungan/form input dengan kode VBA terstruktur, penamaan variabel jelas (`Option Explicit`), dan penanganan error dasar.

### 2. Manajemen Basis Data (`MBD` — SQL & Desain Relasional)
- **Desain Basis Data:** Susun **ERD / Conceptual Data Model (CDM)** → **Physical Data Model (PDM)** lengkap dengan *Primary Key (PK)*, *Foreign Key (FK)*, kardinalitas, dan verifikasi **Normalisasi (1NF → 2NF → 3NF)**.
- **Kueri SQL (MySQL / PostgreSQL / MS Access):**
  - DDL (`CREATE`, `ALTER`, `DROP`, constraint `PK/FK/CHECK/UNIQUE`) & DML (`INSERT`, `UPDATE`, `DELETE`).
  - Analitik `SELECT`: `INNER/LEFT/RIGHT JOIN`, agregasi `GROUP BY` + `HAVING`, `CASE WHEN`, Subquery, **CTE (`WITH`)**, dan **Window Functions** (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG/LEAD`, `SUM() OVER()`).
  - Selalu uji kueri pada skema/dump database asli jika tersedia, dan pastikan penanganan `NULL` (`COALESCE`, `IS NULL`) tepat.
