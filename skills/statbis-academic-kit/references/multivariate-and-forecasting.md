# Metode Multivariat (`VS231528`) & Metode Peramalan Bisnis (`MPB`)

Selaras penuh dengan RPS resmi D4 Statistika Bisnis ITS: **Metode Multivariat (`VS231528`, Sem 5, T=2 P=1)** (*Johnson & Wichern 6th ed., Hair et al. 8th ed., Mardia-Kent-Bibby*) dan **Metode Peramalan Bisnis (`MPB`, Sem 5, T=2 P=1)** (*Cryer & Chan, Wei 2nd ed., Hyndman & Athanasopoulos, Box-Jenkins-Reinsel-Ljung 5th ed.*).

---

## Bagian A — Metode Multivariat (`VS231528` / `Multivar`)

### 1. Pre-Processing & Uji Asumsi Prasyarat Multivariat
- **Pre-Processing Data:** Deteksi & penanganan *missing value*, deteksi **outlier univariat & multivariat** via **Jarak Mahalanobis ($d_i^2 > \chi^2_{p;\,\alpha}$)**, dan standardisasi ($Z$-score) jika satuan antar-variabel berbeda.
- **Uji Normal Multivariat:** Plot Q-Q Chi-Square ($d_i^2$ vs kuantil $\chi^2_p$) + proporsi $d_i^2 \le \chi^2_{p;\,0.50}$ ($\approx 50\%$) atau uji Mardia / Henze-Zirkler / Royston.
- **Uji Homogenitas Matriks Kovarians:** **Box's M Test** ($H_0: \Sigma_1 = \dots = \Sigma_g$; bila dilanggar pada MANOVA gunakan **Pillai's Trace**, pada Diskriminan pertimbangkan QDA).
- **Uji Kelayakan PCA & Factor Analysis:** **Bartlett's Test of Sphericity** ($p < \alpha$) & **KMO $\ge 0.50$** (ideal $\ge 0.70$) serta **MSA individual $> 0.50$** (keluarkan variabel ber-MSA terendah $< 0.50$ bertahap).

### 2. Tujuh Metode Inti Sesuai RPS Multivariat
1. **Uji Hipotesis Vektor Rata-Rata (Hotelling's $T^2$):**
   - Uji 1 populasi ($H_0: \boldsymbol{\mu} = \boldsymbol{\mu}_0$) dan 2 populasi (independen $\Sigma_1 = \Sigma_2$ vs $\Sigma_1 \ne \Sigma_2$, serta berpasangan) lengkap dengan selang kepercayaan simultan **Bonferroni** atau $T^2$.
2. **MANOVA (One-Way & Two-Way):**
   - Uji perbedaan vektor rata-rata antar $g \ge 2$ kelompok; laporkan **Wilks' Lambda**, **Pillai's Trace**, **Hotelling's Trace**, dan **Roy's Largest Root** → lanjutkan Univariate ANOVA + post-hoc jika signifikan.
3. **Principal Component Analysis (PCA):**
   - Pilih **Matriks Korelasi** (satuan berbeda) vs **Kovarians** (satuan sama); tentukan jumlah PC via **Eigenvalue $> 1$**, **Scree Plot**, dan **Proporsi Varians Kumulatif ($\ge 70\text{–}80\%$)**; sajikan persamaan $PC_k$, **Biplot**, dan label interpretatif.
4. **Analisis Faktor (*Factor Analysis*):**
   - Bedakan PCA vs FA (*common variance* / faktor laten); tampilkan **Communalities ($h_i^2$)**, rotasi **Varimax** / **Promax**, *factor loadings* ($|\text{loading}| \ge 0.50$), dan beri nama faktor yang bermakna bisnis.
5. **Analisis Cluster:**
   - **Hierarki:** Bandingkan *Single, Complete, Average, Ward's Method* + **Dendrogram** (+ *Cophenetic Correlation*).
   - **Non-Hierarki (K-Means):** Tentukan $k$ optimal dengan **Elbow Method (WSS)**, **Silhouette Score**, atau *Pseudo-F*.
   - **Wajib Profiling Klaster:** Tabel centroid/rata-rata tiap klaster, uji beda antar-klaster, dan penamaan segmen klaster.
6. **Analisis Diskriminan (LDA / QDA):**
   - Cek asumsi normalitas & Box's M; laporkan Wilks' Lambda tiap prediktor, fungsi diskriminan kanonik & *Canonical Correlation*, *group centroids*, *cutting score*, serta ketepatan klasifikasi (**Hit Ratio / APER**) dibandingkan $C_{pro}$ dan uji **Press's $Q$**.
7. **Analisis Korespondensi (*Correspondence Analysis* — Mg 15 RPS!):**
   - Eksplorasi hubungan dua variabel kategori berdimensi banyak lewat tabel kontingensi → cek uji Chi-Square independensi, hitung **Total Inertia** & proporsi inersia per dimensi, lalu interpretasikan **Biplot / Peta Persepsi (*Perceptual Map*)** kedekatan antar-kategori baris dan kolom.
- *Tooling:* R (`MVN`, `biotools::boxM`, `psych`, `FactoMineR`, `factoextra`, `ca`, `cluster`, `MASS::lda`), SPSS, Python (`scikit-learn`, `factor_analyzer`, `prince`), Excel (`MMULT`, `MINVERSE`, `MDETERM`).

---

## Bagian B — Metode Peramalan Bisnis (`MPB`)

### 1. Eksplorasi Deret Waktu, Regresi Tren, & Variasi Kalender
- Identifikasi komponen **Tren ($T_t$), Musiman ($S_t$), Siklis ($C_t$), dan Irregular ($I_t$)**; pisahkan data secara kronologis menjadi **In-Sample (Training)** dan **Out-of-Sample (Testing)** tanpa mengacak waktu.
- **Ukuran Kesalahan Peramalan:** Laporkan **RMSE, MAE/MAD, dan MAPE** (gunakan sMAPE/MASE bila ada nilai aktual 0).
- **Analisis Tren, Moving Average, & Variasi Kalender:**
  - Tren linear & non-linear (kuadratik, eksponensial, S-curve), *Single & Double Moving Average* (SMA/DMA).
  - **Regresi Variabel Dummy & Model Variasi Kalender:** Gunakan dummy musiman (bulan/kuartal), dummy kejadian khusus/hari libur bergerak (mis. efek **Idul Fitri / Ramadhan / hari perdagangan**), dan gabungan tren + musiman.

### 2. Pemulusan (*Exponential Smoothing*) & Dekomposisi
- **Dekomposisi Klasik:** Bedakan **Aditif** ($Y_t = T_t + S_t + I_t$) vs **Multiplikatif** ($Y_t = T_t \times S_t \times I_t$) beserta indeks musiman.
- **Exponential Smoothing:** **SES** ($\alpha$, stasioner), **Double / Holt** ($\alpha, \beta$, ada tren), dan **Holt-Winters** ($\alpha, \beta, \gamma$ Aditif/Multiplikatif, tren + musiman).

### 3. Box-Jenkins: ARIMA $(p,d,q)$ & SARIMA $(p,d,q)(P,D,Q)_s$
1. **Stasioneritas Varians:** Cek plot **Box-Cox ($\lambda$)**; lakukan transformasi hingga 95% CI $\lambda$ memuat `1`.
2. **Stasioneritas Rata-Rata:** Plot ACF & uji **ADF** ($p < \alpha \Rightarrow$ stasioner); lakukan *differencing* reguler ($d$) & musiman ($D$, lag $s$) bila belum stasioner.
3. **Identifikasi Orde (ACF & PACF):** Tentukan orde tentatif reguler ($p, q$) dan musiman ($P, Q$ pada lag kelipatan $s$).
4. **Estimasi & Signifikansi Parameter:** Semua koefisien AR/MA signifikan ($p < \alpha$) serta memenuhi syarat stasioneritas & invertibilitas.
5. **Diagnostik Residual (Wajib 2 Uji):** **White Noise (Ljung-Box $Q$**, $p \ge \alpha$) & **Normalitas Residual** (KS/Anderson-Darling/Shapiro-Wilk).
6. **Pemilihan Model & Ramalan:** Bandingkan **AIC/BIC** (in-sample) + **RMSE/MAPE** (out-of-sample), *back-transform* jika sebelumnya Box-Cox, tampilkan ramalan + **95% Prediction Interval**.

### 4. Peramalan Lanjutan Sesuai RPS (Intervensi, Outlier, Fungsi Transfer, VAR, & GARCH)
- **Model ARIMA dengan Intervensi:** Memodelkan efek kejadian/kebijakan mendadak menggunakan fungsi *Step* ($S_t^{(T)}$ — efek permanen) atau *Pulse* ($P_t^{(T)}$ — efek sesaat) dengan orde $(b, s, r)$ di atas model noise ARIMA pra-intervensi.
- **Deteksi & Pemodelan Outlier Deret Waktu:** Identifikasi dan tambahkan komponen outlier: **AO (*Additive Outlier*)**, **IO (*Innovational Outlier*)**, **LS (*Level Shift*)**, dan **TC (*Temporary Change*)**.
- **Model Fungsi Transfer (*Transfer Function* — Single/Multi Input):** Pre-whitening seri input $X_t$ & respon $Y_t$, identifikasi orde $(b, r, s)$ dari **Cross-Correlation Function (CCF)**, identifikasi model noise ARIMA, estimasi gabungan, dan cek **diagnostik residual white noise + independensi residual terhadap $X_t$ (CCF residual vs pre-whitened $X_t$)**.
- **Vector Autoregression (VAR — Peramalan Multivariat):** Cek stasioneritas seluruh seri, identifikasi lag orde $p$ berdasarkan **MACF, MPACF, & kriteria AIC/BIC/HQ**, estimasi sistem VAR($p$), uji **Granger Causality**, cek stabilitas akar karakteristik & diagnostik residual multivariat (Portmanteau), serta tampilkan *Impulse Response Function (IRF)* dan ramalan.
- **ARCH / GARCH:** Bila data finansial/volatilitas tinggi memiliki efek ARCH signifikan (**ARCH-LM Test**), gabungkan model mean ARIMA dengan varians **ARCH/GARCH**.
- *Tooling:* Minitab (`.mpx`), SAS, R (`forecast`, `TSA`, `tsoutliers`, `vars`, `tseries`, `rugarch`), Python (`statsmodels`, `pmdarima`, `arch`), Excel.
