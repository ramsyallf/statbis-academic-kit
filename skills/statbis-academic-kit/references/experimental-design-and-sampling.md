# Rancangan Percobaan (RanCob) & Teknik Pengambilan Sampel (TPS)

Referensi mata kuliah desain eksperimen dan teori survei sampling Program Studi D4 Statistika Bisnis ITS (**Rancangan Percobaan / RanCob** dan **Teknik Pengambilan Sampel / TPS**).

---

## Bagian A — Rancangan Percobaan (`RanCob`)
*Acuan utama: Douglas C. Montgomery — Design and Analysis of Experiments.*

### 1. Prinsip Dasar Eksperimen & Struktur Wajib Laporan
- Identifikasi jelas sebelum analisis: **Unit percobaan**, **Faktor & taraf (level)**, **Perlakuan**, **Variabel respon**, **Ulangan (replikasi)**, serta 3 prinsip dasar eksperimen (**Replikasi, Randomisasi, dan Blocking/Pengelompokan**).
- Tuliskan **Model Linear Aditif** secara eksplisit sesuai jenis rancangan beserta definisi setiap sukunya (mis. $Y_{ij} = \mu + \tau_i + \varepsilon_{ij}$ dengan $\varepsilon_{ij} \sim \text{IIDN}(0, \sigma^2)$).

### 2. Jenis-Jenis Rancangan Percobaan
1. **RAL — Rancangan Acak Lengkap (*Completely Randomized Design / CRD*):**
   - Kondisi lingkungan/unit percobaan homogen; hanya 1 sumber keragaman (perlakuan).
2. **RAK — Rancangan Acak Kelompok (*Randomized Complete Block Design / RCBD*):**
   - Ada 1 sumber keragaman eksternal (blok) yang dikendalikan; cek pula **Efisiensi Relatif (RE)** RAK terhadap RAL untuk membuktikan efektivitas pengelompokan.
3. **RBSL — Rancangan Bujur Sangkar Latin (*Latin Square Design*):**
   - Mengendalikan 2 sumber keragaman sekaligus (Baris dan Kolom) dengan syarat jumlah baris = jumlah kolom = jumlah perlakuan ($p \times p$).
4. **Rancangan Faktorial (2 Faktor & Faktorial $2^k$):**
   - Evaluasi **Efek Interaksi ($AB$)** terlebih dahulu sebelum menginterpretasikan **Efek Utama ($A, B$)**! Jika interaksi signifikan, interpretasi wajib dilakukan per kombinasi taraf disertai **Interaction Plot**.
   - Untuk $2^k$ tanpa ulangan: gunakan **Normal Probability Plot of Effects** / Pareto Efek untuk memisahkan efek aktif vs *error pooling*.
5. **Rancangan Fraksional Faktorial ($2^{k-p}$, mis. $2^{5-2}$, $2^{4-1}$):**
   - Wajib tuliskan: **Generator**, **Defining Relation ($I = \dots$)**, **Struktur Alias (*Confounding*)**, dan **Resolusi Rancangan** (Resolusi III, IV, atau V) sebelum menafsirkan efek signifikan.

### 3. Alur Analisis ANOVA, Diagnostik Residual IIDN, & Uji Lanjut
1. **Tabel ANOVA Lengkap:** Wajib memuat kolom `Sumber Keragaman (SK)`, `Derajat Bebas (DB)`, `Jumlah Kuadrat (JK)`, `Kuadrat Tengah (KT)`, `F_hitung`, dan `p-value` (beserta $R^2$ / $R^2_{adj}$).
2. **Pemeriksaan Asumsi Residual IIDN (Wajib 3 Uji!):**
   - **Normalitas Residual:** Uji Anderson-Darling / Shapiro-Wilk + Normal Probability Plot of Residuals ($p \ge \alpha \Rightarrow$ normal).
   - **Identik (Homogenitas Varians):** Uji Levene / Bartlett + plot *Residuals vs Fitted Values* (tidak membentuk pola corong/megaphone).
   - **Independen:** Plot *Residuals vs Observation Order* (acak di sekitar garis nol, tidak ada pola tren/siklus) / uji Durbin-Watson bila berurutan waktu.
   - *(Jika asumsi dilanggar, diskusikan solusi Transformasi Box-Cox / $\ln(Y)$ / $\sqrt{Y}$ atau uji non-parametrik).*
3. **Uji Perbandingan Ganda (*Post-Hoc*) — Wajib Jika $H_0$ Ditolak:**
   - **Tukey HSD** (paling umum & menjaga *family-wise error rate*), **BNT / Fisher's LSD**, atau **Duncan (DMRT)** — sajikan tabel pengelompokan huruf (*grouping letters* A, B, C) dan jelaskan perlakuan mana yang optimal secara bisnis/teknis.
- *Tooling:* Minitab (`.mpx` — GLM / Factorial Design), R (`aov`, `agricolae`, `FrF2`, `car::leveneTest`), Python (`statsmodels`), Excel (rumus ANOVA live).

---

## Bagian B — Teknik Pengambilan Sampel (`TPS`)
*Acuan utama: Scheaffer, Mendenhall, & Ott — Elementary Survey Sampling.*

### 1. Konsep Survei & Faktor Koreksi Populasi Hingga (FPC)
- Definisikan tegas: **Populasi target**, **Populasi sampel**, **Kerangka sampel (*sampling frame*)**, **Unit sampling**, serta bedakan *sampling error* vs *non-sampling error*.
- **FPC (*Finite Population Correction*):** $\frac{N - n}{N}$ (atau $1 - \frac{n}{N}$) wajib disertakan pada varians penduga setiap kali fraksi sampling $n/N > 5\%$ (atau populasi berhingga $N$ diketahui).
- **Bound on the Error of Estimation ($B$):** $B = 2\sqrt{\widehat{V}(\hat{\theta})}$ (atau $z_{\alpha/2}\sqrt{\widehat{V}(\hat{\theta})}$) untuk menyusun selang kepercayaan $[\hat{\theta} - B,\; \hat{\theta} + B]$.

### 2. Empat Desain Sampling Probabilitas Utama
1. **Simple Random Sampling (SRS):**
   - Penduga rata-rata $\bar{y}$, total $\hat{\tau} = N\bar{y}$, dan proporsi $\hat{p}$ beserta varians penduga dan ukuran sampel minimum $n = \frac{N\sigma^2}{(N-1)D + \sigma^2}$ dengan $D = B^2/4$ (atau $D = B^2/(4N^2)$ untuk total).
2. **Stratified Random Sampling (Acak Berlapis):**
   - Cocok saat populasi heterogen antar-strata namun homogen di dalam tiap strata ($L$ strata dengan ukuran $N_h$, $W_h = N_h/N$).
   - Hitung penduga gabungan $\bar{y}_{st} = \sum W_h \bar{y}_h$, $\hat{\tau}_{st} = \sum N_h \bar{y}_h$, dan varians $\widehat{V}(\bar{y}_{st})$.
   - **Alokasi Sampel $n_h$:** Bedakan dan hitung sesuai permintaan soal:
     - **Proporsional:** $n_h = n \cdot \frac{N_h}{N}$
     - **Neyman Allocation:** $n_h = n \cdot \frac{N_h \sigma_h}{\sum N_i \sigma_i}$ (meminimumkan varians untuk $n$ tetap)
     - **Optimum Allocation (berbiaya $c_h$):** $n_h = n \cdot \frac{N_h \sigma_h / \sqrt{c_h}}{\sum N_i \sigma_i / \sqrt{c_i}}$.
3. **Systematic Sampling (Sampling Sistematis):**
   - Tentukan interval $k = \lfloor N/n \rfloor$, pilih titik awal acak $r \in \{1, \dots, k\}$, lalu ambil unit $r, r+k, r+2k, \dots$.
   - Waspadai bahaya **periodisitas** pada kerangka sampel dan jelaskan keunggulannya terhadap SRS bila kerangka sampel terurut.
4. **Cluster Sampling (Sampling Gerombol — 1-Stage & 2-Stage):**
   - Cocok saat tidak ada kerangka sampel elemen lengkap atau biaya lapangan tinggi; heterogen di dalam klaster namun homogen antar-klaster.
   - **1-Stage Cluster:** Pilih $n$ dari $N$ klaster, sensus seluruh elemen $m_i$ di klaster terpilih. Gunakan **penduga rasio** $\bar{y}_c = \frac{\sum y_i}{\sum m_i}$ bila ukuran klaster $m_i$ tidak sama (*unequal cluster sizes*), dan hitung $s_r^2$ dengan tepat!
   - **2-Stage Cluster:** Tahap 1 pilih $n$ klaster (PSU), tahap 2 pilih $m_i$ dari $M_i$ elemen (SSU) di tiap klaster terpilih; tampilkan komponen varians *between-cluster* dan *within-cluster*.

### 3. Perbandingan Efisiensi & Deliverable Excel/Laporan
- Bila membandingkan beberapa desain sampling pada data yang sama, hitung **Design Effect ($\text{Deff}$)** / rasio varians untuk menyimpulkan desain mana yang paling presisi dan efisien secara biaya.
- Pada tugas/UTS/UAS Excel TPS: seluruh perhitungan $N_h, n_h, \bar{y}_h, s_h^2$, FPC, $B$, dan ukuran sampel wajib menggunakan **rumus Excel live** tanpa *hardcode*.
- *Tooling:* Excel (formula-driven), R (`survey`, `sampling`), Python.
