# Fondasi Statistika Bisnis — Semester 1 sampai 5

Gunakan referensi ini untuk mata kuliah fondasi Sem 1–5 maupun saat metode fondasi dipakai ulang pada Proyek Analitik, Riset Sosial & Bisnis, dan Tugas Akhir.

## 1. Statistika Dasar, Non-Parametrik, Eksperimen & Sampling
- **Peluang Terapan & PSB:** Statistika deskriptif lengkap (mean, median, SD, IQR, skewness, boxplot/histogram), distribusi peluang diskrit/kontinu, selang kepercayaan, uji hipotesis 1 & 2 populasi ($Z$, $t$ independen/berpasangan, $F$ varians, proporsi).
- **Statistika Non-Parametrik (`NonPar`):**
  - 1 sampel: Binomial, Runs test, Kolmogorov-Smirnov / Chi-Square keselarasan distribusi.
  - Tabel kontingensi: Chi-Square independensi/homogenitas, Fisher's Exact (jika expected count < 5).
  - 2 & $k$ sampel independen: Mann-Whitney U, Kruskal-Wallis (+ post-hoc Dunn).
  - 2 & $k$ sampel dependen: Wilcoxon Signed-Rank, Friedman Test.
- **Rancangan Percobaan (`RanCob`):**
  - Rancangan: **RAL (CRD)**, **RAK (RCBD)**, **RBSL (Latin Square)**, **Faktorial $2^k$ & Fraksional $2^{k-p}$**.
  - Wajib: Tabel ANOVA lengkap (SK, DB, JK, KT, $F_{hitung}$, $p$-value), cek asumsi residual **IIDN** (*Identik, Independen, Distribusi Normal*), dan uji lanjut (Tukey HSD / BNT / Duncan) bila $H_0$ ditolak.
- **Teknik Pengambilan Sampel (`TPS`):**
  - Desain: **SRS**, **Stratified** (proporsional & alokasi Neyman/optimal), **Systematic**, dan **Cluster Sampling** (1-stage & 2-stage).
  - Sertakan: penduga rata-rata/total/proporsi, varians penduga dengan faktor koreksi populasi hingga (**FPC** $\frac{N-n}{N}$ bila $n/N > 5\%$), bound of error $B$, dan perhitungan ukuran sampel $n$.

## 2. Pemodelan Sem 4–5 (`MetReg`, `PDK`, `Multivar`, `Peramalan`)
- **Metode Regresi (`MetReg`):**
  - OLS sederhana & berganda, uji simultan ($F$), uji parsial ($t$), $R^2$ & $R^2_{adj}$, diagnostik **IIDN** (Normalitas residual, Homoskedastisitas Glejser/BP, Non-autokorelasi DW) + **Multikolinearitas (VIF < 10)**, deteksi outlier/leverage (Cook's Distance), serta seleksi model (Stepwise / Backward / Best Subsets).
- **Pemodelan Data Kategori (`PDK`):**
  - **Regresi Logistik Biner**, **Ordinal** (wajib cek asumsi *Parallel Lines / Proportional Odds*), dan **Multinomial** (tetapkan *reference category* secara eksplisit).
  - Evaluasi wajib: Uji serentak ($G$ / Likelihood Ratio), uji parsial (Wald), Goodness-of-Fit (Hosmer-Lemeshow / Deviance / Pearson), Pseudo-$R^2$ (Nagelkerke/McFadden), **Odds Ratio ($\exp(\beta)$)** beserta interpretasinya, tabel klasifikasi (Accuracy, Sensitivity, Specificity, Macro/Weighted F1 untuk multiclass).
- **Metode Multivariat (`Multivar`):**
  - Cek prasyarat: Normal Multivariat (Mahalanobis distance $d^2$ vs $\chi^2$), Homogenitas matriks kovarians (**Box's M**), uji dependensi (**Bartlett's Test of Sphericity** & **KMO > 0.5**).
  - Metode: **PCA** (eigenvalue > 1, scree plot, proporsi varians kumulatif), **Factor Analysis** (rotasi Varimax, loading factor), **Cluster Analysis** (Hierarki Ward/Single/Complete + Dendrogram & K-Means + Elbow/Silhouette), **MANOVA** (Wilks' Lambda / Pillai's Trace), dan **Analisis Diskriminan** (Hit Ratio vs Press's Q).
- **Peramalan Bisnis (`Peramalan`):**
  - Eksplorasi pola deret waktu (tren, musiman, siklis, acak), **Dekomposisi** (aditif vs multiplikatif), **Exponential Smoothing** (SES, Double/Holt, Holt-Winters).
  - **Box-Jenkins ARIMA / SARIMA:** uji stasioneritas dalam varians (Box-Cox $\lambda$) & rata-rata (ADF / differencing $d, D$), identifikasi orde dari **ACF & PACF**, estimasi parameter signifikan, diagnostik residual (**White Noise Ljung-Box** & Normalitas), serta pembandingan model terbaik dengan **AIC/BIC, RMSE, dan MAPE** (out-of-sample test set). Sertakan **ARCH/GARCH** jika terdapat efek volatilitas heteroskedastik pada residual.

## 3. Statistika Industri, Bisnis & Keuangan
- **Pengendalian Kualitas Statistika (`PKS`):**
  - 7 QC Tools (Check Sheet, Histogram, Pareto, Cause-Effect/Fishbone, Scatter, Stratification, Control Chart).
  - Peta Kendali Variabel ($\bar{X}$-R, $\bar{X}$-S, I-MR) dan Atribut ($p, np, c, u$) — evaluasi *out-of-control* (titik luar UCL/LCL & pola run/trend), revisi batas kendali bila penyebab khusus dibuang, lalu hitung **Kapabilitas Proses** ($C_p, C_{pk}, P_p, P_{pk}$, termasuk kasus *non-centering*).
- **Matematika Keuangan (`MatKeu`) & Manajemen Portofolio (`Manajemen Porto`):**
  - TVM (NPV, IRR, anuitas, amortisasi), Binomial Tree option pricing, **Markowitz** (expected return, matriks kovarians, bobot optimal Minimum Variance & Max Sharpe Ratio), **CAPM** (risk-free rate, $\beta$, $\alpha$, SML), dan **APT** (multi-faktor makro/komoditas).
- **TPP, Rantai Pasok & Statof:**
  - `TPP`: Pengukuran produktivitas **OMAX** (Objectives Matrix), nilai tambah, dan pendekatan regresi.
  - `Rantai Pasok`: Aggregate Planning, **MRP** (Gross/Net Requirements, POH, PORel), KPI SCM, dan laporan kuliah lapangan industri.
  - `Statof`: Indikator resmi **BPS** (IHK & inflasi, PDRB lapangan usaha/pengeluaran, ketenagakerjaan TPT/TPAK, demografi & piramida penduduk) — selalu cantumkan sumber tabel BPS resmi & tahun rilis.
