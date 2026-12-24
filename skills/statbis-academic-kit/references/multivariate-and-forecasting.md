# Metode Multivariat (Multivar) & Metode Peramalan Bisnis (Peramalan)

Referensi mata kuliah analisis peubah ganda dan pemodelan deret waktu Program Studi D4 Statistika Bisnis ITS (**Metode Multivariat / `VS231528`** dan **Metode Peramalan Bisnis / `MPB`**).

---

## Bagian A — Metode Multivariat (`Multivar` / `VS231528`)
*Acuan utama: Johnson & Wichern — Applied Multivariate Statistical Analysis; Hair et al. — Multivariate Data Analysis.*

### 1. Pre-Processing & Uji Asumsi Prasyarat Multivariat
Sebelum menjalankan metode multivariat, selalu lakukan pemeriksaan prasyarat berikut:
- **Pre-Processing:** Audit *missing values*, deteksi **outlier multivariat** menggunakan **Jarak Mahalanobis ($d_i^2 > \chi^2_{p;\,\alpha}$)**, dan lakukan **standardisasi ($Z$-score)** jika satuan/skala antar-variabel berbeda jauh.
- **Uji Normal Multivariat:** Plot Q-Q Chi-Square ($d_i^2$ vs kuantil $\chi^2_p$) + proporsi titik dengan $d_i^2 \le \chi^2_{p;\,0.50}$ (seharusnya mendekati 50%) atau uji Mardia / Henze-Zirkler / Royston.
- **Uji Homogenitas Matriks Kovarians (untuk MANOVA & Diskriminan):** **Box's M Test** ($H_0: \Sigma_1 = \Sigma_2 = \dots = \Sigma_g$; catatan: Box's M sensitif terhadap ukuran sampel besar, sering dievaluasi pada $\alpha = 0.001$ dan bila dilanggar gunakan **Pillai's Trace** di MANOVA).
- **Uji Kelayakan Reduksi Dimensi (untuk PCA & Factor Analysis):**
  - **Bartlett's Test of Sphericity** ($p < \alpha \Rightarrow$ matriks korelasi bukan matriks identitas, variabel saling berkorelasi).
  - **Kaiser-Meyer-Olkin (KMO) $\ge 0.50$** (ideal $\ge 0.70$) dan nilai **MSA (*Measure of Sampling Adequacy*)** individual di diagonal *Anti-Image Correlation* $> 0.50$ (keluarkan variabel dengan MSA terendah $< 0.50$ satu per satu).

### 2. Lima Metode Inti Multivariat
1. **Principal Component Analysis (PCA):**
   - Putuskan memakai **Matriks Korelasi** (wajib jika satuan variabel berbeda) vs **Matriks Kovarians** (satuan sama).
   - Tentukan jumlah komponen utama berdasarkan: **Eigenvalue $> 1$ (Kaiser)**, **Scree Plot**, dan **Proporsi Varians Kumulatif** (umumnya $\ge 70\%\text{–}80\%$).
   - Tulis persamaan skor komponen utama $PC_k = e_{k1}Z_1 + \dots + e_{kp}Z_p$, sajikan **Biplot**, dan beri label interpretatif tiap komponen.
2. **Factor Analysis (FA):**
   - Jelaskan perbedaan PCA (reduksi total varians) vs FA (mengidentifikasi variabel laten/konstruk dari *common variance*).
   - Tampilkan **Communalities** ($h_i^2$), lakukan rotasi ortogonal (**Varimax**) atau oblik (**Promax/Oblimin**) agar struktur *factor loading* bersih (umumnya $|loading| \ge 0.50$), lalu beri **nama faktor** yang bermakna bisnis.
3. **Cluster Analysis (Analisis Klaster):**
   - **Hierarki:** Bandingkan metode linkage (**Single, Complete, Average, Ward's Method**) dengan jarak Euclidean/Manhattan; tampilkan **Dendrogram** dan pilih jumlah klaster optimal (+ evaluasi *Cophenetic Correlation* bila perlu).
   - **Non-Hierarki (K-Means):** Tentukan $k$ optimal menggunakan **Elbow Method (WSS)** dan **Silhouette Score** (atau *Pseudo-F* / icdrate).
   - **Wajib Profiling Klaster:** Tampilkan tabel rata-rata/centroid tiap variabel per klaster, uji perbedaan antar-klaster (ANOVA/Kruskal-Wallis), dan beri **nama persona/segmen klaster** (mis. *"Klaster 1: Wilayah Maju Industri"*).
4. **MANOVA (1-Arah & 2-Arah):**
   - Digunakan untuk menguji perbedaan vektor rata-rata beberapa variabel respon sekaligus antar-grup ($H_0: \boldsymbol{\mu}_1 = \dots = \boldsymbol{\mu}_g$).
   - Laporkan 4 statistik uji multivariat: **Wilks' Lambda**, **Pillai's Trace** (paling robust terhadap pelanggaran asumsi), **Hotelling's Trace**, dan **Roy's Largest Root**.
   - Jika MANOVA signifikan, lanjutkan ke **Univariate ANOVA** per respon dan uji post-hoc (Tukey/Bonferroni).
5. **Analisis Diskriminan (LDA / QDA):**
   - Cek Box's M (jika homogen pakai Linear Discriminant; jika heterogen pertimbangkan Quadratic Discriminant).
   - Evaluasi uji kesamaan rata-rata grup (Wilks' Lambda per variabel), fungsi diskriminan kanonik & *Canonical Correlation*, *group centroids*, *cutting score*, serta **ketepatan klasifikasi (Hit Ratio / APER)** — bandingkan dengan kriteria peluang proporsional ($C_{pro}$) dan uji **Press's $Q$**.
- *Tooling:* R (`psych`, `FactoMineR`, `factoextra`, `cluster`, `MASS::lda`, `biotools::boxM`, `MVN`), SPSS, Python (`scikit-learn`, `factor_analyzer`, `scipy.cluster`), Excel (operasi matriks `MMULT`, `MINVERSE`, `MDETERM`).

---

## Bagian B — Metode Peramalan Bisnis (`Peramalan` / `MPB`)
*Acuan utama: Makridakis, Wheelwright, & Hyndman; Cryer & Chan; Wei — Time Series Analysis.*

### 1. Eksplorasi Deret Waktu & Evaluasi Out-of-Sample
- Plot *Time Series* awal untuk mengidentifikasi 4 komponen: **Tren ($T_t$), Musiman ($S_t$), Siklis ($C_t$), dan Acak/Irregular ($I_t$)**.
- **Aturan Split Wajib:** Pisahkan data secara kronologis menjadi **In-Sample (Training)** dan **Out-of-Sample (Testing, mis. 10%–20% periode terakhir)** — **jangan pernah mengacak urutan waktu!**
- **Metrik Akurasi Wajib:** Laporkan **RMSE**, **MAE / MAD**, dan **MAPE** ($\frac{100\%}{n}\sum |\frac{y_t - \hat{y}_t}{y_t}|$ — kategori standar: $<10\%$ sangat akurat, $10\text{–}20\%$ baik, $20\text{–}50\%$ cukup, $>50\%$ kurang; hindari MAPE bila ada nilai $y_t = 0$, gunakan sMAPE/MASE).

### 2. Metode Pemulusan & Dekomposisi
- **Dekomposisi Klasik:** Bedakan **Model Aditif** ($Y_t = T_t + S_t + I_t$, amplitudo musiman konstan) vs **Model Multiplikatif** ($Y_t = T_t \times S_t \times I_t$, amplitudo musiman membesar seiring tren); hitung indeks musiman per periode.
- **Moving Average (SMA / DMA)** & **Regresi Tren** (Linear, Kuadratik, Eksponensial).
- **Exponential Smoothing:**
  - **Single Exponential Smoothing (SES — $\alpha$):** Data stasioner tanpa tren & musiman.
  - **Double Exponential Smoothing / Holt's Linear ($\alpha, \beta$):** Ada tren, tanpa musiman.
  - **Holt-Winters ($\alpha, \beta, \gamma$ — Aditif vs Multiplikatif):** Ada tren dan musiman ($s = 4$ kuartalan, $s = 12$ bulanan, $s = 7$ harian).

### 3. Metodologi Box-Jenkins: ARIMA $(p,d,q)$ & SARIMA $(p,d,q)(P,D,Q)_s$
Ikuti **5 Tahap Baku Box-Jenkins** secara berurutan:
1. **Uji Stasioneritas dalam Varians:** Cek plot **Box-Cox** ($\lambda$). Jika selang kepercayaan $\lambda$ tidak memuat `1`, lakukan transformasi (mis. $\lambda = 0 \Rightarrow \ln Y_t$, $\lambda = 0.5 \Rightarrow \sqrt{Y_t}$, $\lambda = -1 \Rightarrow 1/Y_t$) sampai $\lambda \approx 1$.
2. **Uji Stasioneritas dalam Rata-Rata:** Periksa penurunan lambat pada plot **ACF** dan jalankan **Uji Augmented Dickey-Fuller (ADF)** ($p < \alpha \Rightarrow$ stasioner). Jika belum stasioner, lakukan *differencing* non-musiman ($d$) dan/atau musiman ($D$, lag $s$) hingga stasioner.
3. **Identifikasi Orde Tentatif (ACF & PACF):**
   - AR($p$): ACF *dies down* eksponensial/sinusoidal, **PACF *cuts off* setelah lag $p$**.
   - MA($q$): **ACF *cuts off* setelah lag $q$**, PACF *dies down*.
   - ARMA($p,q$): keduanya *dies down* — susun beberapa kandidat model parsimoni (sederhana).
4. **Estimasi Parameter & Uji Signifikansi:** Pastikan seluruh koefisien AR/MA pada model kandidat signifikan secara statistik ($p < \alpha$) serta memenuhi syarat stasioneritas & invertibilitas.
5. **Diagnostik Residual (Wajib 2 Cek!):**
   - **White Noise (Non-Autokorelasi Residual):** **Uji Ljung-Box ($Q$)** pada beberapa lag (mis. lag 12, 24, 36) — diharapkan **gagal tolak $H_0$ ($p \ge \alpha$)** dan tidak ada lag ACF/PACF residual yang keluar batas signifikansi.
   - **Normalitas Residual:** Uji Anderson-Darling / Kolmogorov-Smirnov / Shapiro-Wilk + histogram/Q-Q plot residual.
6. **Pemilihan Model Terbaik & Peramalan:** Bandingkan semua model yang lolos diagnostik menggunakan **AIC/BIC** (in-sample) dan **RMSE/MAPE** (out-of-sample), lakukan *back-transformation* bila sebelumnya ditransformasi Box-Cox, lalu sajikan tabel + grafik ramalan $h$-periode ke depan beserta **95% Prediction Interval**.

### 4. Volatilitas Deret Waktu: ARCH / GARCH
- Khusus data finansial/saham/kurs/komoditas dengan *volatility clustering*: uji efek ARCH menggunakan **ARCH-LM Test** (atau Ljung-Box pada residual kuadrat $a_t^2$). Jika signifikan ($p < \alpha$), lanjutkan ke model **ARCH($q$)** / **GARCH($p,q$)** (umumnya $\text{GARCH}(1,1)$) setelah model mean ARIMA.
- *Tooling:* Minitab (`.mpx`), R (`forecast`, `tseries`, `TSA`, `rugarch`), Python (`statsmodels`, `pmdarima`, `arch`), Excel.
