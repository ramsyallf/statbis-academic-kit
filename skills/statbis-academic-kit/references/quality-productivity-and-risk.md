# Pengendalian Kualitas (`VS231425`), Produktivitas (`VS231426`), & Risiko (`VS231640`)

Selaras penuh dengan RPS resmi D4 Statistika Bisnis ITS: **Pengendalian Kualitas Statistik (`VS231425`, Sem 4, T=3 P=1)** (*Montgomery 8th ed., Mumpuni-Dinanti-Ratih ITS Press 2022*), **Teknik Pengukuran Produktivitas (`VS231426`, Sem 4)** (*Sritomo Wignyosubroto, Modul LSPI, Heizer & Render*), dan **Manajemen Risiko (`VS231640` / `VS191803`, Sem 6, T=2)** (*Mamduh M. Hanafi, Susilo & Kaho ISO 31000, Jorion VaR, Klugman*).

---

## Bagian A — Pengendalian Kualitas Statistik (`VS231425` / `PKS`)

### 1. Konsep Kualitas, 7 QC Tools, & Fase Peta Kendali
- Bedakan tegas **Quality of Design** vs **Quality of Conformance**, 8 dimensi kualitas, penyebab variasi (*common cause* vs *assignable/special cause*), konsep *rational subgroup*, serta perbedaan **Fase I** (estimasi & revisi batas kendali) vs **Fase II** (pemantauan berjalan).
- **7 QC Tools:** Check Sheet, Histogram, Pareto Chart (80/20 + garis kumulatif), Fishbone (5M+1E), Scatter Diagram, Stratification, dan Control Chart.

### 2. Peta Kendali Univariat (Variabel & Atribut) & Multivariat
- **Peta Kendali Variabel:**
  - **$\bar{X}$-R** ($2 \le n \le 10$), **$\bar{X}$-S** ($n > 10$ atau $n$ bervariasi), **I-MR** ($n = 1$), dan **Peta Standar ($Z$-chart / Standardized Control Chart)** untuk produk *short-run* / $n$ berubah.
  - *Aturan Wajib:* Evaluasi peta variabilitas (**R / S / MR**) terlebih dahulu sebelum menafsirkan peta $\bar{X}$ / I; buang subgrup *out-of-control* berpenyebab khusus dan revisi batas kendali (Fase I) hingga terkendali.
- **Peta Kendali Atribut:**
  - **Peta $p$** & **Peta $np$** (Binomial — proporsi/jumlah unit cacat), **Peta $c$** & **Peta $u$** (Poisson — jumlah cacat per unit), serta **Peta Demerit ($u_D$)** untuk cacat dengan **bobot tingkat keparahan berbeda** (Kritis, Mayor, Minor, Insidental).
- **Peta Kendali Multivariat (CPMK 5 RPS!):**
  - Memantau $p \ge 2$ karakteristik kualitas yang saling berkorelasi secara simultan: **Peta Generalized Variance ($|\mathbf{S}|$ / GV)** untuk memantau variabilitas matriks kovarians, dan **Peta Hotelling's $T^2$** untuk memantau vektor rata-rata proses (Fase I vs Fase II; dekomposisi MYT bila *out-of-control*).

### 3. Analisis Kapabilitas Proses (AnKapro) & Rancangan Sampling Penerimaan
- **AnKapro Variabel (Syarat: terkendali statistik & normal):**
  - Hitung **$C_p, C_{pk}$** (*within* $\hat{\sigma} = \bar{R}/d_2$), **$P_p, P_{pk}$** (*overall* $s$), serta **Kasus Non-Centering ($C_{pm}$ Taguchi)** saat target $T \ne \frac{\text{USL}+\text{LSL}}{2}$ ($C_{pm} = \frac{\text{USL}-\text{LSL}}{6\sqrt{\hat{\sigma}^2+(\bar{\bar{X}}-T)^2}}$). Standar: $C_{pk} \ge 1.33$ kapabel.
- **AnKapro Atribut (Binomial & Poisson):** Hitung $\bar{p}$ atau $\bar{u}$, estimasi **PPM / DPMO**, dan konversi ke **Process Sigma ($Z_{bench}$)**.
- **Acceptance Sampling / Rancangan Sampling Penerimaan (CPMK 6 RPS!):**
  - **Data Atribut (Tunggal & Ganda):** Rancang $(n, c)$ berdasarkan **Risiko Produsen ($\alpha$, AQL)** & **Risiko Konsumen ($\beta$, LTPD/RQL)**, hitung kurva **OC (*Operating Characteristic*)**, **AOQ / AOQL**, **ATI** (*Average Total Inspection*) dengan *rectifying inspection*, serta rancangan standar **MIL-STD-105E (ANSI/ASQ Z1.4)** (Normal, Tightened, Reduced).
  - **Data Variabel:** Rancang $(n, k)$ / metode $M$ berdasarkan risiko produsen & konsumen ($\sigma$ diketahui vs tidak diketahui) serta standar **MIL-STD-414 (ANSI/ASQ Z1.9)**.
- *Tooling:* Minitab (`.mpx`), R (`qcc`, `MSQC`, `AcceptanceSampling`), Excel (rumus + tabel konstanta).

---

## Bagian B — Teknik Pengukuran Produktivitas (`VS231426` / `TPP`)

Ikuti **5 Metode Pengukuran Produktivitas Resmi RPS**:
1. **Produktivitas Makro (25%):** Pengukuran produktivitas tingkat nasional/regional/sektor (mis. rasio PDRB terhadap jumlah tenaga kerja / jam kerja, perbandingan antar-wilayah/tahun).
2. **Produktivitas Mikro — Metode Nilai Tambah (*Value Added*, 15%):** Hitung Nilai Tambah (penjualan/output dikurangi input antara), rasio produktivitas tenaga kerja, modal, dan efisiensi nilai tambah perusahaan.
3. **Produktivitas Mikro — Metode OMAX (*Objectives Matrix*, 10%):**
   - Susun kriteria rasio produktivitas + satuan → Performance aktual → Skala **Skor 0–10** (Level 0 terburuk, **Level 3 baseline**, Level 10 target ideal, interpolasi linier) → Bobot (total `100%`) → Value (`Skor × Bobot`) → **Performance Indicator (PI)** & persentase perubahan produktivitas ($IP$).
4. **Produktivitas Individu — Metode Kuantitatif (20%) & Kualitatif (20%):**
   - *Kuantitatif (Time Study):* Wajib jalankan **Uji Keseragaman Data** (peta kendali $\bar{X}$ / batas atas-bawah) dan **Uji Kecukupan Data** ($N' = \left[\frac{k/s\sqrt{N\sum X^2 - (\sum X)^2}}{\sum X}\right]^2 \le N$) sebelum menghitung Waktu Siklus, Waktu Normal (*performance rating*), dan **Waktu Baku** (+ *allowance*).
   - *Kualitatif (Work Sampling):* Hitung proporsi kegiatan produktif ($p$) vs non-produktif, wajib lakukan **Uji Keseragaman (peta $p$)** dan **Uji Kecukupan Data** ($N' = \frac{k^2(1-p)}{s^2 p} \le N$).
5. **Pengukuran Waktu Standar Tak Langsung — Metode Regresi (10%):** Pemodelan regresi linear hubungan elemen/beban kerja terhadap waktu standar + uji signifikansi & asumsi.

---

## Bagian C — Manajemen Risiko (`VS231640` / `VS191803`)

### 1. Identifikasi & Pengukuran Risiko Murni (*Pure Risk*)
- Bedakan tegas **Risiko vs Ketidakpastian**, serta **Risiko Murni** (hanya berpotensi rugi/impas) vs **Risiko Spekulatif** (berpotensi untung atau rugi).
- **Risiko Kematian:** Penggunaan **Tabel Kematian (*Mortality Table*)**, perhitungan probabilitas & eksposur finansial kematian awal.
- **Risiko Properti & Gugatan (*Liability*):** Cakupan aset properti, metode penilaian kembali aset fisik (*replacement cost* vs *actual cash value*), serta analisis eksposur & studi kasus risiko gugatan hukum.

### 2. Identifikasi & Pengukuran Risiko Spekulatif (*Speculative Risk*)
- **Risiko Perubahan Tingkat Suku Bunga:** Pengukuran melalui **Metode Penilaian Kembali (*Repricing Model*)**, **Metode Jangka Waktu (*Maturity Model*)**, dan **Metode Durasi (*Duration Gap* — Macaulay & Modified Duration)**.
- **Risiko Pasar (*Market Risk*):**
  - Pengukuran volatilitas dengan **Deviasi Standar** dan **Value at Risk (VaR)** pada tingkat kepercayaan $(1-\alpha)$ (mis. 95%/99%) & horizon $T$ hari menggunakan **3 Metode Wajib RPS**:
    1. **Simulasi Historis (*Historical Simulation VaR*)** — kuantil empiris distribusi return historis.
    2. **Analitis / Varians-Kovarians (*Parametric VaR*)** — $\text{VaR} = W_0 (\mu - z_\alpha \sigma)\sqrt{T}$.
    3. **Simulasi Monte Carlo** — bangkitkan ribuan skenario return acak (`seed=42`) dan ambil persentil kerugian.
  - Wajib interpretasikan VaR secara tepat (mis. *"dengan tingkat keyakinan 95%, kerugian maksimum portofolio dalam 1 hari ke depan tidak melebihi Rp X"*).
- **Risiko Kredit (*Credit Risk*):** Penilaian **Kualitatif** (5C) dan **Kuantitatif**: Rating perusahaan & **Model Credit Scoring** menggunakan **Model Diskriminan (Altman Z-Score / LDA)**, **Linear Probability Model**, dan **Model Probabilitas Logit**.

### 3. Manajemen Risiko Berbasis ISO 31000:2018 (Aplikasi Organisasi)
Ikuti tahapan baku **ISO 31000:2018** pada studi kasus organisasi/perusahaan:
1. **Lingkup, Konteks, & Kriteria:** Tetapkan lingkup (organisasi/fungsi/unit), **Konteks Internal & Eksternal**, kriteria risiko (skala *Likelihood* & *Impact* 1–5 + Matriks Peta Risiko / *Risk Heatmap*), dan struktur analisis risiko.
2. **Identifikasi Risiko Berbasis SWOT:** Susun formulir **SWOT Organisasi** untuk memetakan sumber risiko dari pihak **Internal, Eksternal, dan Mitra Bisnis**.
3. **Penyusunan Risk Register Lengkap:**
   `| Kode | Sumber/Kategori Risiko | Deskripsi Risiko | Akar Penyebab | Pengendalian Eksisting | Likelihood (L) | Impact (I) | Nilai Risiko (L×I) & Level | Rencana Mitigasi / Perlakuan Risiko (Avoid/Reduce/Transfer/Accept) | Risiko Residual | PIC |`
- *Tooling:* Excel (VaR, Durasi, Risk Register & Heatmap), Python (`numpy`, `scipy.stats`, `statsmodels`), R.
