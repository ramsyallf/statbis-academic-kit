# Ekonometrika & Metode Data Waktu Hidup (Survival Analysis)

Selaras penuh dengan RPS resmi Statistika Bisnis ITS: **Ekonometrika** (*Setiawan & Dwi Endah Kusrini, Gujarati, Anselin, LeSage & Pace*) dan **Metode Data Waktu Hidup / Analisis Survival** (*Kleinbaum & Klein 3rd ed., Hosmer-Lemeshow*).

---

## Bagian A — Ekonometrika (6 Pilar RPS ITS)

### 1. Spesifikasi Linear & Non-Linear
- Tahapan wajib: **Identifikasi teori/fenomena ekonomi → Spesifikasi model → Estimasi → Evaluasi (uji ekonomi/tanda koefisien, uji statistik $t/F/R^2$, uji ekonometrika/asumsi klasik)**.
- Bentuk fungsional non-linear: **Log-Log** (koefisien = elastisitas konstan), **Lin-Log**, **Log-Lin** (laju pertumbuhan semi-elastisitas), polinomial.
- Jika heteroskedastisitas atau autokorelasi terdeteksi (uji Breusch-Pagan/White, Durbin-Watson/Breusch-Godfrey), gunakan **Robust Standard Errors** (HC3 / Newey-West HAC) atau transformasi GLS.

### 2. Variabel Kategori: Dummy, Logit, Probit, & Tobit
- **Variabel Dummy (prediktor kategori):** Gunakan $k - 1$ dummy untuk mencegah *dummy variable trap*; nyatakan kategori referensi (*base category*) secara eksplisit; interpretasikan perbedaan intersep maupun slope (interaksi).
- **Logit & Probit (respon biner):** Estimasi via MLE; laporkan koefisien, **Odds Ratio** (untuk Logit), **Marginal Effects** (AME / MEM), Log-Likelihood, Pseudo-$R^2$ (McFadden), dan akurasi klasifikasi.
- **Tobit (respon tersensor, mis. pengeluaran/jam kerja $\ge 0$):** Jelaskan batas sensor kiri/kanan, estimasi MLE, bedakan efek pada variabel laten $y^*$ vs nilai ekspektasi teramati $E(y|X)$.
- *Tooling:* R (`stats::glm`, `AER::tobit`, `margins`), Python (`statsmodels.api.Logit/Probit`, custom MLE/`py4etrics`), EViews/Gretl.

### 3. Model Data Dinamis (Distributed Lag)
- **Model Koyck:** Transformasi geometrik dari infinite distributed lag menjadi model autoregresif $Y_t = \alpha + \beta_0 X_t + \lambda Y_{t-1} + v_t$. Hitung **short-run multiplier ($\beta_0$)**, **long-run multiplier ($\frac{\beta_0}{1-\lambda}$)**, serta median/mean lag. Perhatikan bias OLS akibat korelasi $Y_{t-1}$ dengan $v_t$ dan cek **Durbin's $h$** (bukan DW biasa).
- **Model Durbin (Autoregressive / Partial Adjustment / Adaptive Expectations):** Tuliskan spesifikasi dinamis, identifikasi apakah ada lag variabel dependen/independen, estimasi dan evaluasi autokorelasi residual.
- **Model Almon (Polynomial Distributed Lag):** Tentukan panjang lag $k$ dan derajat polinomial $r$ ($r < k$), susun variabel transformasi $Z_{0t}, Z_{1t}, \dots, Z_{rt}$, estimasi via OLS, lalu pulihkan kembali bobot lag asli $\hat{\beta}_i$ beserta standard error-nya.

### 4. Regresi Data Panel (CEM, FEM, REM)
- Identifikasi struktur data (*balanced* vs *unbalanced*, dimensi $N$ cross-section dan $T$ time-series).
- Estimasi ketiga kandidat model: **Common Effect Model (CEM / Pooled OLS)**, **Fixed Effects Model (FEM — Within/LSDV)**, dan **Random Effects Model (REM — GLS)**.
- **Alur Uji Pemilihan Model Terbaik (Wajib Lengkap):**
  1. **Uji Chow (F-test / Poolability):** CEM vs FEM ($p < \alpha \Rightarrow$ pilih FEM).
  2. **Uji Hausman:** FEM vs REM ($p < \alpha \Rightarrow$ pilih FEM; $p \ge \alpha \Rightarrow$ pilih REM).
  3. **Uji Breusch-Pagan LM:** CEM vs REM (bila Chow memilih CEM atau untuk konfirmasi REM vs CEM).
- Evaluasi diagnostik panel terpilih: heteroskedastisitas antar-unit, autokorelasi panel (Wooldridge/Breusch-Godfrey), dan *cross-sectional dependence* (Pesaran CD); gunakan *clustered/Driscoll-Kraay SE* jika dilanggar.
- *Tooling:* R (`plm::plm`, `pooltest`, `phtest`, `plmtest`), Python (`linearmodels.panel`), EViews.

### 5. Model Persamaan Simultan (2SLS & 3SLS)
- Bedakan tegas **variabel endogen** (ditentukan di dalam sistem) vs **variabel eksogen / predetermined** (ditentukan di luar sistem).
- Tulis **Persamaan Struktural** dan turunkan **Reduced Form**.
- **Wajib Uji Identifikasi sebelum estimasi:**
  - **Order Condition** (syarat perlu: $K - k \ge m - 1$: *under-identified*, *exact-identified*, atau *over-identified*).
  - **Rank Condition** (syarat cukup: determinan submatriks koefisien variabel yang tidak masuk persamaan $\ne 0$).
- Estimasi: **ILS** (hanya *exact-identified*), **2SLS (Two-Stage Least Squares)** untuk *exact/over-identified* per persamaan, dan **3SLS (Three-Stage Least Squares)** untuk estimasi sistem penuh dengan memperhitungkan korelasi error antar-persamaan.
- *Tooling:* R (`systemfit::systemfit` dengan `method="2SLS"`/`"3SLS"`, `AER::ivreg`), Python (`linearmodels.system.IV3SLS`, `IV2SLS`), EViews.

### 6. Regresi Spasial (Anselin / LeSage & Pace)
- Bangun **Matriks Pembobot Spasial ($W$)** terstandarisasi baris (*row-standardized*): Queen contiguity, Rook contiguity, $k$-Nearest Neighbors, atau Inverse Distance.
- **Uji Dependensi Spasial (Wajib Sebelum Pemodelan):**
  - **Moran's I** (global & lokal LISA) pada variabel respon / residual OLS.
  - **Lagrange Multiplier (LM) Test** pada residual OLS: **LM-Lag**, **LM-Error**, serta **Robust LM-Lag** dan **Robust LM-Error** untuk memutuskan SAR vs SEM.
- Model & Evaluasi: **SAR (Spatial Autoregressive / Lag)**, **SEM (Spatial Error Model)**, dan **SDM (Spatial Durbin Model)** — bandingkan dengan **AIC, Log-Likelihood, dan $R^2$**, lalu interpretasikan *direct, indirect (spillover), dan total effects* untuk SAR/SDM.
- *Tooling:* GeoDa, R (`sf`, `spdep`, `spatialreg`), Python (`libpysal`, `esda`, `spreg`).

---

## Bagian B — Metode Data Waktu Hidup / Analisis Survival (10 Topik RPS ITS)

### 1. Struktur Data & Sensor (*Censoring*)
- Pastikan kolom waktu survival `time` ($T > 0$) dan indikator kejadian `status`/`event` (`1` = event terjadi, `0` = *censored*).
- Identifikasi tipe sensor (*right-censored*, *left-censored*, *interval-censored*) dan definisi *time origin* serta *event of interest* secara eksplisit.

### 2. Fungsi Survival & Kurva Kaplan-Meier
- Estimasi non-parametrik **Kaplan-Meier ($\hat{S}(t)$)** beserta **median survival time** (+ 95% CI) dan hazard rate.
- Setiap grafik kurva KM wajib rapi: sumbu waktu jelas dengan satuan, legenda grup, tanda *censoring tick*, dan **Risk Table (Number at Risk)** di bawah plot.

### 3. Uji Perbandingan Kurva: Log-Rank Test
- Jalankan **Log-Rank Test** untuk membandingkan **2 grup** maupun **$> 2$ grup** ($H_0: S_1(t) = S_2(t) = \dots = S_k(t)$).
- Laporkan statistik $\chi^2$, $df = k - 1$, $p$-value, keputusan, dan interpretasi perbedaan ketahanan antar-grup (bila $> 2$ grup signifikan, sertakan perbandingan *pairwise* terkoreksi Bonferroni/BH).

### 4. Regresi Survival Parametrik (MLE)
- Estimasi via Maximum Likelihood Estimation (MLE) untuk distribusi **Eksponensial**, **Weibull**, dan **Log-logistik** (baik data lengkap maupun tersensor).
- Pilih distribusi terbaik menggunakan **AIC / BIC**, Log-Likelihood, dan grafik diagnostik hazard/probabilitas; interpretasikan parameter dalam bentuk **Time Ratio / Acceleration Factor (AFT)** atau **Hazard Ratio** sesuai parametrisasi software.

### 5. Model Cox Proportional Hazards (PH)
- Rumuskan bentuk umum $h(t|X) = h_0(t) \exp(\beta_1 X_1 + \dots + \beta_p X_p)$.
- Laporkan estimasi $\hat{\beta}$, SE, uji Wald/Likelihood Ratio, **Hazard Ratio ($\text{HR} = e^{\hat{\beta}}$)**, dan **95% Confidence Interval HR** (signifikan bila CI tidak memuat 1).
- Interpretasi bisnis/klinis: $\text{HR} > 1$ meningkatkan laju kejadian (memperpendek waktu bertahan); $\text{HR} < 1$ bersifat protektif (memperpanjang waktu bertahan).

### 6. Evaluasi Asumsi Proportional Hazards (3 Pendekatan Wajib)
Jangan pernah berhenti pada estimasi Cox PH tanpa menguji asumsi PH melalui:
1. **Pendekatan Grafik:** **Log-Log Plots** ($\ln(-\ln \hat{S}(t))$ vs $t$ atau $\ln t$ — kurva antar-kategori harus sejajar/tidak berpotongan) dan perbandingan kurva **Aktual (KM) vs Prediksi (Cox)**.
2. **Uji Goodness-of-Fit (GOF):** Korelasi Schoenfeld residuals terhadap waktu (`survival::cox.zph` di R / `proportional_hazard_test` di `lifelines`) — asumsi PH terpenuhi jika $p\text{-value} \ge \alpha$.
3. **Time-Dependent Covariate:** Tambahkan interaksi kovariat dengan fungsi waktu $X \times g(t)$ (mis. $X \times t$ atau $X \times \ln t$) ke dalam model Cox; jika koefisien interaksi signifikan ($p < \alpha$), asumsi PH dilanggar.

### 7. Prosedur Stratified Cox (Solusi Saat Asumsi PH Dilanggar)
- Variabel kategori yang melanggar asumsi PH dijadikan **strata** ($h_g(t|X) = h_{0g}(t)\exp(\beta'X)$) sehingga masing-masing strata memiliki baseline hazard berbeda namun koefisien $\beta$ tetap terestimasi.
- Uji apakah diperlukan **interaksi antara strata dan kovariat** (*no-interaction* vs *interaction model*) menggunakan **Likelihood Ratio Test**.

### 8. Data Survival Lanjutan: Recurrent Event & Competing Risks
- **Recurrent Event Data** (subjek bisa mengalami event berulang, mis. *repeat purchase*, kerusakan mesin berulang, rawat inap ulang): susun format data *counting process* `(start, stop, event, cluster_id)` dan gunakan **Andersen-Gill (AG)**, **PWP (Prentice-Williams-Peterson)**, atau **WLW** dengan *robust/clustered SE*.
- **Competing Risks** (event lain menghalangi event utama terjadi): jelaskan mengapa Kaplan-Meier standar bias (overestimate kejadian), gunakan **Cumulative Incidence Function (CIF)**, **Gray's Test** untuk perbandingan grup, dan regresi **Cause-Specific Hazard** atau **Fine-Gray Subdistribution Hazard**.

### Tooling Survival (Dual R & Python + SPSS/SAS)
- **R:** `survival` (`Surv`, `survfit`, `survdiff`, `survreg`, `coxph`, `cox.zph`, `strata`), `survminer` (`ggsurvplot`), `flexsurv`, `cmprsk`.
- **Python:** `lifelines` (`KaplanMeierFitter`, `logrank_test`, `CoxPHFitter`, `WeibullAFTFitter`, `LogLogisticAFTFitter`), `scikit-survival`.
- **SPSS / SAS:** Sertakan panduan menu/sintaks (`KM`, `COXREG`, `PROC LIFETEST`, `PROC PHREG`) bila tugas meminta output SPSS/SAS.
