# Rancangan Percobaan (`VS231314`) & Teknik Pengambilan Sampel (`VS231315`)

Selaras penuh dengan RPS resmi D4 Statistika Bisnis ITS: **Rancangan Percobaan (`VS231314`, Sem 3, 3 SKS)** (*Montgomery 6th ed., Gaspersz, Box-Hunter-Hunter, Modul Praktikum RanCob*) dan **Teknik Pengambilan Sampel (`VS231315`, Sem 3, T=2 P=1)** (*Destri Susilaningrum 2019, Scheaffer-Mendenhall-Ott, Cochran 3rd ed.*).

---

## Bagian A — Rancangan Percobaan (`VS231314` / `RanCob`)

### 1. Prinsip Dasar Eksperimen & Jenis Model
- Identifikasi jelas sebelum analisis: **Unit percobaan**, **Faktor & taraf (level)**, **Perlakuan**, **Variabel respon**, **Ulangan (replikasi)**, serta 3 prinsip dasar eksperimen (**Replikasi, Randomisasi, dan Blocking**).
- Bedakan tegas **Model Tetap (*Fixed Effects Model*)** (taraf dipilih spesifik oleh peneliti) vs **Model Acak (*Random Effects Model*)** (taraf dipilih acak dari populasi taraf — berimplikasi pada komponen varians & penyebut uji $F$).
- Tuliskan **Model Linear Aditif** secara eksplisit sesuai rancangan (mis. $Y_{ij} = \mu + \tau_i + \varepsilon_{ij}$ dengan $\varepsilon_{ij} \sim \text{IIDN}(0, \sigma^2)$).

### 2. Rancangan Percobaan Lengkap Sesuai RPS (7 CPMK)
1. **RAL — Rancangan Acak Lengkap (*CRD*):** Lingkungan/unit percobaan homogen; 1 faktor perlakuan (perhatikan replikasi seimbang vs tak seimbang).
2. **RBAL / RAK (*RCBD*) & BIBD (*Balanced Incomplete Block Design*):**
   - **RBAL:** Mengendalikan 1 sumber keragaman (blok) lengkap; hitung pula **Efisiensi Relatif (RE)** terhadap RAL bila relevan.
   - **BIBD:** Ketika ukuran blok $k$ lebih kecil dari jumlah perlakuan $a$ ($k < a$) sehingga tiap blok hanya memuat sebagian perlakuan secara seimbang — gunakan **Adjusted Treatment Sum of Squares ($SS_{\text{Treat(adj)}}$)**!
3. **RBSL (*Latin Square*) & Graeco-Latin Square (*GLS*):**
   - **RBSL:** Mengendalikan 2 sumber keragaman (Baris & Kolom) dengan $p \times p$.
   - **GLS:** Mengendalikan **3 sumber keragaman sekaligus** (Baris, Kolom, dan huruf Yunani) lewat superposisi dua bujur sangkar Latin ortogonal.
4. **Rancangan Faktorial Umum ($A \times B$ & $A \times B \times C$):**
   - Evaluasi **Efek Interaksi** ($AB$, $ABC$) **terlebih dahulu** sebelum menafsirkan efek utama ($A, B, C$)! Jika interaksi signifikan, wajib sertakan **Interaction Plot** dan analisis per kombinasi taraf.
5. **Rancangan Faktorial $2^k$:**
   - Estimasi efek lewat kontras standar / tabel tanda ($+/-$); untuk $2^k$ tanpa ulangan gunakan **Normal Probability Plot of Effects** / Pareto Efek untuk memisahkan efek aktif vs *error pooling*.
6. **Rancangan Fraksional Faktorial ($2^{k-p}$, mis. $2^{5-2}$, $2^{4-1}$):**
   - Wajib tuliskan: **Generator**, **Defining Relation ($I = \dots$)**, **Struktur Alias (*Confounding*)**, dan **Resolusi Rancangan** (Resolusi III, IV, atau V) sebelum menafsirkan efek signifikan.

### 3. ANOVA, Diagnostik Residual IIDN, & 4 Metode Uji Lanjut Wajib
1. **Tabel ANOVA Lengkap:** Wajib memuat `SK`, `DB`, `JK`, `KT`, `F_hitung`, dan `p-value` (+ $R^2$ / $R^2_{adj}$).
2. **Pemeriksaan Asumsi Residual IIDN (Wajib 3 Uji!):**
   - **Normalitas Residual:** Uji Anderson-Darling / Shapiro-Wilk + Normal Probability Plot ($p \ge \alpha \Rightarrow$ normal).
   - **Identik (Kesamaan Varians):** Uji Levene / Bartlett + plot *Residuals vs Fitted* (tidak berbentuk corong).
   - **Independen:** Plot *Residuals vs Observation Order* (acak di sekitar nol, tanpa tren/siklus).
3. **Uji Perbandingan Berganda (*Post-Hoc*) — 4 Metode Resmi RPS (Wajib Jika $H_0$ Ditolak):**
   - **LSD / BNT** (*Least Significant Difference*)
   - **Tukey HSD** (menjaga *family-wise error rate* antar semua pasangan)
   - **Duncan (DMRT)**
   - **Dunnett's Test** (khusus membandingkan setiap perlakuan terhadap **1 kelompok kontrol**!).
   - Sajikan tabel pengelompokan huruf (*grouping letters* A, B, C) dan interpretasikan perlakuan optimalnya.
- *Tooling:* Minitab (`.mpx`), SAS, R (`aov`, `agricolae`, `DescTools::DunnettTest`, `ibd`, `FrF2`, `car::leveneTest`), Excel.

---

## Bagian B — Teknik Pengambilan Sampel (`VS231315` / `TPS`)

### 1. Konsep Survei, Tabel Angka Acak, & FPC
- Definisikan tegas: **Populasi target**, **Kerangka sampel (*sampling frame*)**, **Unit sampling**, serta teknik penarikan unit sampel terpilih menggunakan **Tabel Bilangan / Angka Acak** (atau RNG reproducible).
- **FPC (*Finite Population Correction*):** $\frac{N - n}{N}$ wajib disertakan pada varians penduga setiap kali populasi $N$ berhingga (khususnya bila $n/N > 5\%$).
- **Bound on the Error of Estimation ($B$):** $B = 2\sqrt{\widehat{V}(\hat{\theta})}$ (atau $z_{\alpha/2}\sqrt{\widehat{V}(\hat{\theta})}$) untuk selang kepercayaan $[\hat{\theta} - B,\; \hat{\theta} + B]$.

### 2. Rancangan Sampling Wajib Sesuai RPS
1. **Simple Random Sampling (SRS):** Penduga rata-rata $\bar{y}$, total $\hat{\tau} = N\bar{y}$, proporsi $\hat{p}$, varians penduga, dan ukuran sampel minimum $n = \frac{N\sigma^2}{(N-1)D + \sigma^2}$ dengan $D = B^2/4$ (atau $D = B^2/(4N^2)$ untuk total).
2. **Sampling Acak Sistematik (*Systematic Sampling*):** Interval $k = \lfloor N/n \rfloor$, pilih titik awal acak $r \in \{1, \dots, k\}$, waspadai periodisitas kerangka sampel, serta hitung taksiran rata-rata, total, proporsi, dan ukuran sampel.
3. **Sampling Acak Stratifikasi (*Stratified Random Sampling*):**
   - Populasi heterogen antar-strata namun homogen di dalam strata ($W_h = N_h/N$).
   - Hitung $\bar{y}_{st} = \sum W_h \bar{y}_h$, $\hat{\tau}_{st} = \sum N_h \bar{y}_h$, $\hat{p}_{st}$, varians penduga, serta **alokasi ukuran sampel $n_h$**:
     - **Proporsional:** $n_h = n \cdot \frac{N_h}{N}$
     - **Neyman:** $n_h = n \cdot \frac{N_h \sigma_h}{\sum N_i \sigma_i}$
     - **Optimal (berbiaya $c_h$):** $n_h = n \cdot \frac{N_h \sigma_h / \sqrt{c_h}}{\sum N_i \sigma_i / \sqrt{c_i}}$ (dan pembentukan batas stratum optimal).
4. **Sampling Klaster 1-Tahap (*Single-Stage Cluster*) & Kombinasi Stratifikasi + Klaster 1-Tahap:**
   - Pilih $n$ dari $N$ klaster, sensus semua $m_i$ elemen di klaster terpilih. Gunakan **penduga rasio** $\bar{y}_c = \frac{\sum y_i}{\sum m_i}$ dan varians $s_r^2$ bila ukuran klaster $m_i$ berbeda (*unequal size*).
   - Dukung pula rancangan **kombinasi Stratifikasi dengan Klaster 1-Tahap** sesuai RPS Mg 9–10.
5. **Sampling Klaster 2-Tahap (*Two-Stage Cluster*):**
   - Tahap 1 pilih $n$ klaster (PSU), tahap 2 pilih $m_i$ dari $M_i$ elemen (SSU); hitung taksiran rata-rata/total/proporsi, komponen varians *between-cluster* & *within-cluster*, serta ukuran sampelnya.

### 3. Deliverable Final Project TPS & Excel Formula-Driven
- **Final Project Survei & Pemetaan Lokasi:** Dokumentasikan desain sampling, kerangka sampel, proses penarikan sampel acak, **peta sebaran lokasi unit sampling terpilih**, hasil estimasi parameter + $B$, dan evaluasi efisiensi (**Design Effect / $\text{Deff}$**).
- Pada file Excel TPS (Kuis/ETS/EAS/FP): seluruh perhitungan $N_h, n_h, \bar{y}_h, s_h^2$, FPC, $B$, dan ukuran sampel wajib menggunakan **rumus Excel live** tanpa *hardcode*.
- *Tooling:* Excel (formula-driven), R (`survey`, `sampling`), Python, QGIS/Leaflet/Google Maps (untuk pemetaan unit sampling).
