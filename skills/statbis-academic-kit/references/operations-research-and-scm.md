# Riset Operasi, PTSI (`VS231319`), & Manajemen Rantai Pasok

Selaras penuh dengan RPS resmi rumpun optimasi & sistem industri D4 Statistika Bisnis ITS: **Riset Operasi (Sem 2, T=3)** (*Retnaningsih & Irhamah ITS Press, Hillier & Lieberman 11th ed., Taha 10th ed.*), **Pengantar Teknik & Sistem Industri (`VS231319`, Sem 3, 3 SKS)** (*Stevenson 14th ed., Jacobs & Chase 16th ed.*), dan **Manajemen Rantai Pasok (Sem 5, T=3)** (*Pujawan & Mahendrawati Ed. 4, Heizer & Render 14th ed., SCOR Model*).

---

## Bagian A — Riset Operasi (Optimasi Deterministik & Stokastik Dasar)

### 1. Program Linear (LP) & Analisis Sensitivitas
- **Formulasi Model Matematis Wajib 3 Komponen:** (1) **Variabel Keputusan** (lengkap dengan satuan), (2) **Fungsi Tujuan** ($\max Z$ atau $\min Z$), dan (3) **Kendala Fungsional + Non-Negativitas** ($x_i \ge 0$).
- **Metode Penyelesaian:**
  - **Metode Grafis** (2 variabel — tentukan daerah layak/*feasible region*, titik pojok, dan garis selidik).
  - **Metode Simpleks Tabel** (bentuk kanonik/standar dengan variabel *slack*, pilih *entering* & *leaving variable* via rasio minimum).
  - **Metode Big-M** & **Metode Dua Fase (*Two-Phase Simplex*)** untuk kendala $\ge$ dan $=$ (variabel *surplus* & *artificial*).
  - **Interpretasi Tabel Simpleks Optimal:** Nilai solusi optimal, variabel basis vs non-basis, *slack/surplus*, **Shadow Price (Dual Price)**, dan *Reduced Cost*.
- **Analisis Sensitivitas:** Evaluasi rentang optimalitas & kelayakan saat terjadi: (1) perubahan **vektor koefisien biaya/laba ($c_j$)**, (2) perubahan **sumber daya ruas kanan ($b_i$ / RHS)**, dan (3) perubahan **matriks koefisien teknologi ($A$)**.

### 2. Transportasi & Penugasan (*Assignment*)
- **Persoalan Transportasi:** Cek keseimbangan total pasokan vs permintaan (tambah *dummy supply/demand* berbiaya 0 bila tak seimbang). Solusi awal dengan **North-West Corner (NWC)** dan **Vogel's Approximation Method (VAM)**, lalu optimalkan hingga biaya minimum (**Stepping Stone** / **MODI**).
- **Persoalan Penugasan (*Assignment*):** Selesaikan dengan **Metode Hungarian** untuk kasus **minimasi biaya** maupun **maksimasi output/laba** (ubah matriks menjadi *opportunity loss* untuk maksimasi; tambah baris/kolom *dummy* bila tak persegi).

### 3. Teori Antrian (*Queueing Theory*) & Manajemen Proyek (CPM / PERT)
- **Model Antrian (Notasi Kendall & Proses Kelahiran-Kematian):**
  - Identifikasi laju kedatangan $\lambda$, laju pelayanan $\mu$, jumlah server $s$, dan faktor utilisasi $\rho = \frac{\lambda}{s\mu}$ (syarat steady-state $\rho < 1$ untuk antrian tak berhingga).
  - Hitung metrik lengkap ($P_0, P_n, L_s, L_q, W_s, W_q$) untuk 4 model wajib RPS: **`(M/M/1/I/I)`**, **`(M/M/S/I/I)`**, **`(M/M/1/I/F)`**, dan **`(M/M/S/I/F)`**.
- **Manajemen Proyek (CPM & PERT):**
  - Susun jaringan kerja (*AON / AOA*), hitung **Forward Pass ($ES, EF$)**, **Backward Pass ($LS, LF$)**, **Slack/Float**, dan identifikasi **Lintasan Kritis (*Critical Path*)**.
  - **PERT (waktu probabilistik):** Hitung waktu harapan $t_e = \frac{a + 4m + b}{6}$, varians $\sigma^2 = \left(\frac{b-a}{6}\right)^2$, dan probabilitas proyek selesai dalam target waktu tertentu ($Z$-score), serta analisis percepatan biaya-waktu (*Crashing*).
- *Tooling:* Excel Solver, QM for Windows / LINGO, Python (`scipy.optimize.linprog`, `pulp`), R (`lpSolve`).

---

## Bagian B — Pengantar Teknik & Sistem Industri (`VS231319` / `PTSI`)

- **Pengambilan Keputusan Kuantitatif:** Analisis **Break-Even Point (BEP)** (unit & rupiah) dan **Decision Tree (Pohon Keputusan)** dengan perhitungan *Expected Monetary Value (EMV)*.
- **Perancangan Produk, Proses, & Kapasitas:** Siklus hidup produk, pemilihan rancangan produk secara kuantitatif (**metode pembobotan** & **metode grafis**), analisis kapasitas sistem, dan perhitungan **jumlah mesin dibutuhkan**.
- **Perancangan Sistem Kerja (Ergonomi & Waktu Standar):** Konsep **Antropometri** (persentil $P_5, P_{50}, P_{95}$), perhitungan **Waktu Siklus**, **Waktu Normal ($W_n = W_s \times p$)**, dan **Waktu Baku/Standar** ($W_b = W_n \times (1 + \text{allowance})$ atau $W_n / (1 - \text{allowance})$).
- **Penjadwalan Produksi (*Scheduling*):**
  - Kasus **$n$ job 1 mesin** dengan aturan skala prioritas (**FCFS, SPT, EDD, LPT, Critical Ratio** — bandingkan *mean flow time*, utilisasi, dan *average tardiness*).
  - Kasus **$n$ job 2 mesin** & **$n$ job 3 mesin** dengan **Algoritma Johnson** (cek syarat reduksi 3 mesin → 2 mesin semu, lalu hitung *makespan* & *idle time* lewat Gantt Chart).
- **Persediaan Permintaan Independen:** Model **EOQ** ($Q^* = \sqrt{\frac{2DS}{H}}$) dan **EPQ (*Economic Production Quantity*)** ($Q^* = \sqrt{\frac{2DS}{H(1 - d/p)}}$) lengkap dengan total biaya persediaan & ROP.
- **Lokasi, Tata Letak Fasilitas, & Kualitas:**
  - *Pemilihan Lokasi:* **Metode BEP Lokasi** & **Metode Transportasi**.
  - *Tata Letak & Lini Produksi:* **Metode Jarak & Frekuensi** (*Load-Distance*) dan **Keseimbangan Lintas Produksi (*Line Balancing*):** *Cycle Time*, jumlah stasiun kerja minimum, efisiensi lini, dan *balance delay*.
  - *Pengendalian Kualitas Awal:* Penerapan **7 QC Tools** pada permasalahan proses.

---

## Bagian C — Manajemen Rantai Pasok (`Rantai Pasok` / `SCM`)

- **Strategi SCM & Perencanaan Permintaan:** Area cakupan SCM (*upstream–internal–downstream*), strategi *responsive vs efficient*, pembedaan peramalan vs manajemen permintaan, serta konsep **Sales and Operations Planning (S&OP)**.
- **Perencanaan Agregat (*Aggregate Planning*):** Bandingkan strategi *Chase, Level, & Mixed* menggunakan **metode Trial & Error** maupun **Program Linear (Excel Solver)** — sajikan tabel perbandingan total biaya (reguler, lembur, hire/layoff, simpan, backorder, subkontrak).
- **Perencanaan Persediaan Lanjutan:**
  - Persediaan **multi-item** (EOQ multi-item / batas anggaran/ruang) dan **Quantity Discount (potongan harga)**.
  - Penentuan **Safety Stock & ROP** berdasarkan **Service Level** tertentu untuk **distribusi permintaan teoritis** (Normal: $z \cdot \sigma_L$) maupun **distribusi permintaan empiris**.
- **Perencanaan Kebutuhan Bahan (MRP I & MRP II):**
  - Bangun **Struktur Produk / BOM** (*low-level coding*) + **MPS**.
  - Susun tabel **MRP I** per komponen (`GR, SR, POH, NR, PORec, PORel` dengan pergeseran *Lead Time* & *Lot Sizing*: L4L, FOQ, EOQ, POQ) dan hubungkan ke perencanaan sumber daya (**MRP II** / kapasitas).
- **Pengadaan, Pemilihan Supplier, & Logistik:** Prosedur pengadaan, metode kuantitatif **pemilihan supplier** (pembobotan / AHP), **e-Procurement**, serta pemetaan aktivitas **Logistik** internal & eksternal (pergudangan/penyimpanan & jaringan distribusi).
- **Pengukuran Kinerja Rantai Pasok (SCOR Model & KPI):** Evaluasi kinerja SCM berbasis **SCOR (*Plan, Source, Make, Deliver, Return*)** menggunakan KPI terukur (**OTIF**, *Order Fill Rate*, *Inventory Turnover*, *Days of Supply*, *Cash-to-Cash Cycle Time*, *Bullwhip Effect*) dan kaitkan dengan temuan **Laporan Kuliah Lapangan**.
- *Tooling:* Excel (formula-driven & Solver), Python (`pulp`/`scipy`), R.
