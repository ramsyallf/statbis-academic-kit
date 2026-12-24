# Metode Regresi (`VS231421`) & Pemodelan Data Kategorik (`PDK`)

Selaras penuh dengan RPS resmi D4 Statistika Bisnis ITS: **Metode Regresi (`VS231421`, Sem 4, T=2 P=1)** (*Montgomery, Peck & Vining 6th ed., Gujarati & Porter 5th ed., Ratih dkk. ITS Press 2024*) dan **Pemodelan Data Kategorik (`PDK`, Sem 5, T=1 P=1)** (*Alan Agresti 3rd ed., James-Witten-Hastie-Tibshirani ISLR 2023*).

---

## Bagian A — Metode Regresi (`VS231421` / `MetReg`)

### 1. Regresi Linear Sederhana & Berganda (OLS & Pendekatan Matriks)
- **Eksplorasi & Linearitas Awal:** Scatter plot matrix, matriks korelasi Pearson (uji signifikansi & arah/keeratan hubungan linear — bedakan tegas *korelasi* vs *regresi*).
- **Estimasi OLS & Pendekatan Matriks:**
  - Persamaan sampel $\hat{Y} = b_0 + b_1 X_1 + \dots + b_p X_p$ (pendekatan matriks: $\hat{\boldsymbol{\beta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$) lengkap dengan satuan & interpretasi *ceteris paribus*.
  - **Uji Simultan ($F$-test / Tabel ANOVA Regresi):** $H_0: \beta_1 = \dots = \beta_p = 0$.
  - **Uji Parsial ($t$-test):** Signifikansi masing-masing parameter ($H_0: \beta_j = 0$).
  - **Kebaikan Model & Prediksi:** Laporkan **$R^2$**, **$R^2_{adj}$**, **Standard Error of Estimate ($S$ / RMSE)**, serta prediksi observasi baru lengkap dengan **Confidence Interval (mean response)** vs **Prediction Interval (individual response)**.

### 2. Uji Asumsi Residual IIDN, Multikolinearitas, & Titik Berpengaruh
1. **Normalitas Residual:** Uji Anderson-Darling / Shapiro-Wilk / Kolmogorov-Smirnov + Normal Probability Plot.
2. **Homoskedastisitas (Identik):** Plot *Residuals vs Fitted* + uji **Glejser** atau **Breusch-Pagan** ($p \ge \alpha \Rightarrow$ homoskedastis).
3. **Non-Autokorelasi (Independen):** Uji **Durbin-Watson ($DW$)** (bandingkan dengan $d_L, d_U$) dan plot *Residuals vs Order*.
4. **Multikolinearitas:** Cek **VIF** (*Variance Inflation Factor*) & *Tolerance* ($1/\text{VIF}$) — kriteria bebas multikolinearitas serius umumnya **$\text{VIF} < 10$** (atau ketat $< 5$).
5. **Deteksi Outlier, Leverage, & Influential Points:** Standardized/Studentized Residuals ($|r_i| > 2$ atau $> 3$), Leverage $h_{ii} > \frac{2(p+1)}{n}$, **Cook's Distance ($D_i > 1$ atau $> 4/n$)**, dan DFFITS.

### 3. Penanganan Pelanggaran Asumsi, Regresi Poisson, & Seleksi Model Terbaik
- **Penanganan Pelanggaran Asumsi Sesuai RPS:**
  - *Multikolinearitas:* **PCR (*Principal Component Regression*)** atau Ridge Regression / seleksi variabel.
  - *Heteroskedastisitas:* **WLS (*Weighted Least Squares*)** atau transformasi variabel (**Box-Cox**, $\ln Y$, $\sqrt{Y}$).
  - *Autokorelasi:* **GLS (*Generalized Least Squares*)** / Cochrane-Orcutt.
- **Regresi Poisson (Respon Data Cacahan / *Count Data* — CPMK RPS!):**
  - Gunakan link log: $\ln(\mu_i) = \beta_0 + \beta_1 X_{1i} + \dots + \beta_p X_{pi}$ (estimasi MLE); interpretasikan **Incidence Rate Ratio ($\text{IRR} = \exp(\beta)$)**.
  - **Wajib cek Equidispersion / Overdispersi** ($\text{Deviance}/df \approx 1$ atau Pearson $\chi^2/df \approx 1$); jika terjadi **overdispersi** ($\text{Var}(Y) > E(Y)$), rekomendasikan **Regresi Binomial Negatif** atau *Quasi-Poisson*.
- **Pemilihan Model Terbaik:** Bandingkan **All Possible Regressions, Best Subsets, Forward, Backward, dan Stepwise** berdasarkan **$R^2_{adj}$, Mallows' $C_p$** (mendekati $p+1$), **AIC, BIC, dan PRESS / $R^2_{pred}$**.
- *Tooling:* Minitab (`.mpx`), SPSS (`.sav`), R (`lm`, `glm(..., family=poisson)`, `car::vif`, `lmtest`, `pls::pcr`, `MASS::boxcox`, `olsrr`/`leaps`), Python (`statsmodels`), Excel.

---

## Bagian B — Pemodelan Data Kategorik (`PDK`)

### 1. Tabel Kontingensi 2 & 3 Dimensi serta Ukuran Asosiasi
- Analisis **Tabel Kontingensi 2 Dimensi & 3 Dimensi** (independensi marginal vs independensi bersyarat / *conditional independence* antar-strata, uji **Pearson Chi-Square** & **Likelihood Ratio $G^2$**, serta deteksi *Simpson's Paradox*).
- Hitung dan interpretasikan **Risiko Nisbi (*Relative Risk / RR*)** dan **Odds Ratio (OR)** beserta 95% CI, baik dengan kategori referensi **`"first"`** maupun **`"last"`** untuk variabel bebas 2 kategori maupun banyak kategori.

### 2. Tiga Model Regresi Logistik Utama (MLE)
1. **Regresi Logistik Biner ($Y \in \{0, 1\}$):**
   - Model logit: $\ln\left(\frac{\pi(x)}{1 - \pi(x)}\right) = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p$. Nyatakan tegas kategori `1` (*event*) vs `0` (*referensi*) dan skema pengkodean dummy (*first* vs *last*).
2. **Regresi Logistik Multinomial ($Y$ nominal $\ge 3$ kategori):**
   - Tetapkan **Reference Category** secara eksplisit sehingga terbentuk $J - 1$ fungsi logit; interpretasikan koefisien & **Odds Ratio / Relative Risk Ratio ($\exp(\beta)$)** masing-masing kategori terhadap referensi.
3. **Regresi Logistik Ordinal ($Y$ ordinal berjenjang, mis. Rendah < Sedang < Tinggi):**
   - Gunakan *Cumulative Logit / Proportional Odds Model*.
   - **Uji Prasyarat Wajib — Test of Parallel Lines (*Brant Test*):** Cek apakah slope $\beta$ sama antar batas kumulatif ($H_0$: paralel terpenuhi, diharapkan $p \ge \alpha$). Jika dilanggar, diskusikan *Partial Proportional Odds* atau beralih ke Multinomial.

### 3. Rangkaian Evaluasi Wajib Model PDK
1. **Uji Serentak (*Overall Test*):** Uji **Likelihood Ratio ($G$)** / Omnibus Test ($p < \alpha \Rightarrow$ minimal satu prediktor berpengaruh signifikan).
2. **Uji Parsial:** Uji **Wald** ($W = (\hat{\beta}/SE)^2$ atau $z$-stat) + seleksi model terbaik (*Backward/Forward LR* atau AIC).
3. **Goodness-of-Fit:** **Hosmer-Lemeshow Test** (diharapkan **gagal tolak $H_0$ / $p \ge \alpha$** artinya model cocok dengan data), serta **Deviance & Pearson Chi-Square**.
4. **Pseudo-$R^2$:** Laporkan **Nagelkerke $R^2$**, Cox & Snell $R^2$, atau McFadden $R^2$.
5. **Interpretasi Odds Ratio ($\exp(\beta)$):** Wajib dalam Bahasa Indonesia bisnis yang lugas (mis. *"kecenderungan sebesar $2,45$ kali lebih besar dibandingkan kategori referensi, ceteris paribus"*).
6. **Ketepatan Klasifikasi (Biner & Multiclass):**
   - *Biner:* Confusion Matrix, Accuracy, Sensitivity (Recall), Specificity, Precision, F1-Score, dan ROC-AUC.
   - *Multiclass:* Confusion Matrix $J \times J$, Overall Accuracy, Precision/Recall per kelas, **Macro-F1**, dan **Weighted-F1**.
- *Tooling:* R (`glm`, `nnet::multinom`, `MASS::polr`, `brant::brant`, `vcd`, `ResourceSelection::hoslem.test`, `pROC` — standar praktikum RPS), SPSS (`.sav`/`.spv`), Python (`statsmodels`, `scikit-learn`).
