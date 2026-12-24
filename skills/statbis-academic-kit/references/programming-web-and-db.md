# Algoritma Pemrograman, Web, Basis Data (MBD), & Komputasi Statistika

Selaras penuh dengan RPS resmi rumpun komputasi D4 Statistika Bisnis ITS: **Algoritma Pemrograman (`VS191102`, Sem 1, T=1 P=1)**, **Pemrograman Web (`VS191303`, Sem 2, T=1 P=1)**, **Manajemen Basis Data (`VS191303`, Sem 3, T=1 P=1)**, dan **Komputasi Statistika (`VS191403`, Sem 4, T=1 P=1)**.

---

## Bagian A — Algoritma dan Pemrograman (`VS191102` — Python)
*Acuan RPS: Wibowo dkk. (ITSpress), Schneider, Summerfield, McKinney.*

- **Dasar & I/O:** Tipe data primitif (`int`, `float`, `bool`, `str`), operasi aritmetika & manipulasi string, konversi/*casting* tipe data, serta pemformatan output menggunakan `f-string` / `printf`.
- **Struktur Data Koleksi:** Penggunaan `list`, `tuple`, `dict`, dan `set` — bedakan *mutable vs immutable*, *indexing & slicing*, serta *nested list/tuple*.
- **Kontrol Alur & Perulangan:** Operator relasional & logika, percabangan `if / elif / else` & *nested if*, perulangan `for` & `while`, kontrol `break`/`continue`, serta *nested loop*.
- **Fungsi & OOP:** Penulisan fungsi modular dengan parameter tunggal/jamak, *return value*, pembedaan variabel **lokal vs global**, fungsi memanggil fungsi lain (komposisi/rekursi), serta dasar **Object-Oriented Programming** (`class`, `__init__`, atribut *instance*, *method*).
- **Komputasi Aljabar Linear (`NumPy`):** Pembuatan vektor & matriks (`np.array`), *broadcasting*, perkalian matriks (`@` / `np.dot`), determinan, dan invers dengan `numpy.linalg`.

---

## Bagian B — Pemrograman Web (`VS191303`)
*Acuan RPS: Howe (HTML/CSS), Broucke (Web Scraping), Raghavendra (Streamlit with Python).*

- **Web Dasar & Statis:** Konsep arsitektur web & CMS (WordPress), struktur semantik **HTML5**, penataan layout & styling **CSS3** (Flexbox/Grid, responsif), serta menerjemahkan *wireframe* menjadi halaman web statis yang rapi.
- **Web Dinamis & CRUD (Python):** Membangun halaman dinamis yang terhubung ke data (mis. tampilan harga saham *real-time*) dan mendukung operasi **CRUD** (*Create, Read, Update, Delete*).
- **Data Crawling / Web Scraping & API:**
  - Bedakan **web statis** (`requests` + `BeautifulSoup`) vs **web dinamis** berbasis JS (`Selenium` / `Playwright`) serta pengambilan data terstruktur lewat **REST API** (`requests` + JSON parsing).
  - Hormati etika scraping (`robots.txt`, *rate limiting*), lalu simpan hasil crawling rapi ke **CSV / JSON / Database**.
- **Interactive Web App:** Menyajikan dataset hasil crawling ke dalam aplikasi web interaktif (mis. **Streamlit** / Flask / FastAPI) lengkap dengan filter, tabel, dan grafik.

---

## Bagian C — Manajemen Basis Data (`VS191303` — MBD)
*Acuan RPS: Wibowo dkk. (Modul MBD), Silberschatz, Elmasri & Navathe, Fontaine (The Art of PostgreSQL).*

### 1. MS Access, Desain ERD, & Normalisasi
- **MS Access:** Pembuatan tabel berelasi, *Form* input data, dan *Report* laporan otomatis.
- **Pemodelan Data:** Susun **ERD / CDM → PDM** lengkap dengan kardinalitas (*1:1, 1:N, M:N* + tabel perantara), **Integritas Data** (*Primary Key, Foreign Key, NOT NULL, UNIQUE, CHECK*), dan verifikasi **Normalisasi (1NF → 2NF → 3NF)**.

### 2. SQL (PostgreSQL / DBeaver / MySQL) & Optimasi Big Data
- **DDL & DML:** `CREATE/ALTER/DROP TABLE`, `INSERT`, `UPDATE`, `DELETE` dengan *constraint* bersih.
- **Query & Analitik SQL:** `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, fungsi agregasi, `INNER / LEFT / RIGHT / FULL OUTER JOIN`, `UNION`, Subquery, **CTE (`WITH`)**, dan **Window Functions** (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG/LEAD`, `SUM() OVER()`). Selalu tangani nilai `NULL` dengan benar (`IS NULL`, `COALESCE`).
- **Optimasi Query & Big Data:** Pembuatan **Index** (B-Tree, composite index), **Materialized View** (`CREATE MATERIALIZED VIEW` + `REFRESH`), dan evaluasi kecepatan eksekusi menggunakan **`EXPLAIN ANALYZE`** (bandingkan *Seq Scan* vs *Index Scan* dan *execution time*).

### 3. Survei Online (`XLSForm`) & Cloud Database Web App
- **XLSForm:** Rancang kuesioner digital terstruktur (sheet `survey`, `choices`, `settings`) mendukung *skip logic (`relevant`)*, validasi (`constraint`), dan **multi-stage form**, siap deploy ke **KoboToolbox / SurveyCTO**.
- **Sistem Informasi Sederhana:** Deploy database ke *cloud* (mis. Supabase / Neon / PostgreSQL cloud) dan hubungkan ke aplikasi web sederhana.

---

## Bagian D — Komputasi Statistika (`VS191403` — R & Excel)
*Acuan RPS: Maria L. Rizzo (Statistical Computing with R), Hadley Wickham (Advanced R), ITSPress Komputasi Analitika Excel & R.*

- **Struktur Data & Manajemen File (R & Excel):**
  - Pahami dan manipulasi struktur data R: `vector`, `matrix`, `array`, `data.frame`, `list`, dan `factor` beserta operator aritmetika, relasional, dan logika.
  - Import/export bersih lintas format (`.csv`, `.txt`, `.xls`/`.xlsx` via `readr`/`readxl`/`writexl`) serta otomatisasi Excel VBA/Macro (`.xlsm`) bila diminta.
- **Kontrol Alur & Fungsi Statistik Mandiri:** Implementasi `if / else`, `for`, `while`, `break`, `next`, serta penulisan **fungsi R dari nol** untuk kombinasi/permutasi, kepadatan peluang, mean, median, modus, dan varians (termasuk vektorisasi & `apply`/`lapply`/`sapply`).
- **Komputasi Aljabar Linear & Optimasi Numerik di R:**
  - Operasi matriks (`%*%`, `t()`, `det()`, `solve()`, `eigen()`), penyelesaian SPL, dan implementasi **regresi linear pendekatan matriks** $\hat{\boldsymbol{\beta}} = (X^T X)^{-1} X^T y$.
  - **Optimasi Komputasi:** Pencarian akar & optimum univariat (`optimize` / `optimise`, `uniroot`), implementasi metode **Bisection**, serta optimasi multivariat/least squares menggunakan **`nlminb` / `optim`**.
- **Simulasi Distribusi & Inferensia:** Pembangkitan data acak (`r*`), kepadatan (`d*`), kumulatif (`p*`), kuantil (`q*`) untuk distribusi diskrit & kontinu (wajib `set.seed(42)`), serta uji hipotesis, korelasi, dan pemodelan sederhana dalam laporan **R Markdown (`.Rmd`)**.
