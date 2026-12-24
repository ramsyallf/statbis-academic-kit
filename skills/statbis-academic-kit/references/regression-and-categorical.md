# Metode Regresi (MetReg) & Pemodelan Data Kategori (PDK)

Referensi mata kuliah pemodelan regresi linear dan regresi data kategori Program Studi D4 Statistika Bisnis ITS (**Metode Regresi / MetReg** dan **Pemodelan Data Kategori / PDK**).

---

## Bagian A — Metode Regresi (`MetReg`)
*Acuan utama: Douglas C. Montgomery, Elizabeth A. Peck, & G. Geoffrey Vining — Introduction to Linear Regression Analysis.*

### 1. Regresi Linear Sederhana & Berganda (OLS)
- **Eksplorasi Awal:** Scatter plot matrix, matriks korelasi Pearson (deteksi awal hubungan linear & indikasi kolinearitas), dan statistika deskriptif variabel respon $Y$ serta prediktor $X_1, \dots, X_p$.
- **Estimasi & Uji Hipotesis Model:**
  - Tulis persamaan regresi taksiran $\hat{Y} = b_0 + b_1 X_1 + \dots + b_p X_p$ lengkap dengan satuan dan interpretasi setiap koefisien (*ceteris paribus*).
  - **Uji Simultan ($F$-test / Tabel ANOVA Regresi):** Menguji $H_0: \beta_1 = \dots = \beta_p = 0$.
  - **Uji Parsial ($t$-test):** Menguji signifikansi masing-masing prediktor ($H_0: \beta_j = 0$).
  - **Kebaikan Model:** Laporkan **$R^2$**, **$R^2_{adj}$** (wajib untuk membandingkan model berganda berbeda jumlah variabel), dan **Standard Error of Estimate ($S$ / RMSE)**.

### 2. Diagnostik Residual IIDN, Multikolinearitas, & Observasi Berpengaruh
Jangan berhenti di estimasi OLS — wajib jalankan pemeriksaan lengkap:
1. **Normalitas Residual:** Uji Anderson-Darling / Shapiro-Wilk / Kolmogorov-Smirnov + Normal Probability Plot of Residuals.
2. **Homoskedastisitas (Identik):** Plot *Residuals vs Fitted* + uji **Glejser** atau **Breusch-Pagan** ($p \ge \alpha \Rightarrow$ homoskedastis).
3. **Non-Autokorelasi (Independen):** Uji **Durbin-Watson ($DW$)** (bandingkan dengan $d_L, d_U$) dan plot *Residuals vs Order*.
4. **Multikolinearitas:** Cek **VIF** (*Variance Inflation Factor*) dan *Tolerance* ($1/\text{VIF}$) — kriteria umum bebas multikolinearitas serius jika **$\text{VIF} < 10$** (atau ketat $< 5$).
5. **Deteksi Outlier, Leverage, & Titik Berpengaruh:**
   - *Outlier pada $Y$:* Standardized / Deleted Studentized Residuals ($|r_i| > 2$ atau $> 3$).
   - *High Leverage pada $X$:* Nilai hat diagonal $h_{ii} > \frac{2(p+1)}{n}$.
   - *Influential Point:* **Cook's Distance ($D_i > 1$ atau $> \frac{4}{n}$)** dan DFFITS.

### 3. Penanganan Masalah & Seleksi Model Terbaik
- **Variabel Dummy, Interaksi, & Regresi Polinomial:** Gunakan $k - 1$ dummy untuk kategori dengan $k$ taraf; center variabel sebelum polinomial untuk meredam multikolinearitas.
- **Transformasi & Penanganan Pelanggaran:** Transformasi **Box-Cox** pada $Y$, WLS (Weighted Least Squares) untuk heteroskedastisitas, atau Ridge Regression bila multikolinearitas tinggi.
- **Seleksi Variabel:** Bandingkan metode **Forward Selection, Backward Elimination, Stepwise Regression, dan Best Subsets** menggunakan kriteria **$R^2_{adj}$, Mallows' $C_p$** (mendekati $p + 1$), **AIC, BIC, dan PRESS / $R^2_{pred}$**.
- *Tooling:* Minitab (`.mpx`), R (`lm`, `car::vif`, `lmtest`, `MASS::boxcox`, `olsrr`/`leaps`), Python (`statsmodels.api.OLS`), Excel.

---

## Bagian B — Pemodelan Data Kategori (`PDK`)
*Acuan utama: Alan Agresti — An Introduction to Categorical Data Analysis & Hosmer-Lemeshow.*

### 1. Tabel Kontingensi & Ukuran Asosiasi Kategori
- Analisis hubungan dua variabel kategori via tabel kontingensi $r \times c$: Uji **Pearson Chi-Square** & **Likelihood Ratio ($G^2$)**, serta ukuran asosiasi **Relative Risk (RR)** dan **Odds Ratio (OR)** beserta selang kepercayaan 95%.

### 2. Tiga Model Regresi Logistik Utama (MLE)
1. **Regresi Logistik Biner ($Y \in \{0, 1\}$):**
   - Model logit: $\ln\left(\frac{\pi(x)}{1 - \pi(x)}\right) = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p$.
   - Nyatakan tegas kategori `1` (*event/sukses*) vs `0` (*non-event/referensi*) serta kategori referensi untuk setiap prediktor kategori.
2. **Regresi Logistik Ordinal ($Y$ berskala ordinal, mis. Rendah < Sedang < Tinggi):**
   - Gunakan *Cumulative Logit Model* (*Proportional Odds Model*).
   - **Uji Prasyarat Wajib — Test of Parallel Lines (*Brant Test*):** Cek apakah slope $\beta$ identik lintas batas kumulatif ($H_0$: garis paralel terpenuhi, diharapkan $p \ge \alpha$). Jika dilanggar, diskusikan *Partial Proportional Odds* atau beralih ke Multinomial Logit.
3. **Regresi Logistik Multinomial ($Y$ nominal $\ge 3$ kategori, mis. Tunai / E-Wallet / Kartu):**
   - Tetapkan **Reference Category** secara eksplisit sehingga terbentuk $J - 1$ persamaan logit.
   - Laporkan dan interpretasikan koefisien serta **Relative Risk Ratio / Odds Ratio ($\exp(\beta)$)** untuk setiap perbandingan kategori terhadap referensi.

### 3. Rangkaian Evaluasi Wajib Model PDK
1. **Uji Serentak (*Overall Model Significance*):** Uji **Likelihood Ratio ($G$)** / Omnibus Test ($p < \alpha \Rightarrow$ minimal satu prediktor berpengaruh signifikan).
2. **Uji Parsial:** Uji **Wald** ($W = (\hat{\beta}/SE)^2$ atau $z$-stat) untuk masing-masing prediktor (+ seleksi Backward/Forward LR jika diperlukan).
3. **Goodness-of-Fit (Kesesuaian Model):** **Hosmer-Lemeshow Test** (untuk biner, diharapkan **gagal tolak $H_0$ / $p \ge \alpha$** artinya model sesuai data), serta **Deviance & Pearson Chi-Square**.
4. **Pseudo-$R^2$:** Laporkan **Nagelkerke $R^2$**, Cox & Snell $R^2$, atau McFadden $R^2$ (jelaskan bahwa ini bukan proporsi varians seperti OLS, melainkan ukuran kecocokan berbasis likelihood).
5. **Interpretasi Odds Ratio ($\exp(\beta)$):** Wajib terjemahkan ke bahasa bisnis yang jelas (contoh: *"pelanggan dengan fitur X memiliki kecenderungan 2,45 kali lebih besar untuk melakukan Y dibandingkan kategori referensi, ceteris paribus"*).
6. **Evaluasi Klasifikasi (Biner & Multiclass):**
   - *Biner:* Confusion Matrix, **Accuracy**, **Sensitivity (Recall)**, **Specificity**, **Precision**, **F1-Score**, dan **ROC-AUC** (perhatikan ketidakseimbangan kelas / *imbalanced class*).
   - *Multiclass (Ordinal/Multinomial):* Confusion Matrix $J \times J$, Overall Accuracy, **Precision/Recall per kelas**, serta **Macro-F1** & **Weighted-F1**.
- *Tooling:* SPSS (`.sav`/`.spv` — Binary Logistic, PLUM/Ordinal, NOMREG/Multinomial), R (`glm`, `MASS::polr`, `brant::brant`, `nnet::multinom`, `ResourceSelection::hoslem.test`, `pROC`), Python (`statsmodels`, `scikit-learn`).
