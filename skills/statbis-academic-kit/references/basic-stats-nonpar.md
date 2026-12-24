# Peluang Terapan (`VS231101`), PSB (`VS231207`), & Non-Parametrik (`VS231422`)

Selaras penuh dengan RPS resmi D4 Statistika Bisnis ITS: **Peluang Terapan (`VS231101`, Sem 1, T=3 P=1)**, **Pengantar Statistika Bisnis (`VS231207`, Sem 2, T=3 P=1)** (*Walpole 9th ed., Montgomery & Runger 7th ed., Ross 6th ed.*), dan **Statistika Non-Parametrik (`VS231422`, Sem 4, T=2 P=1)** (*Daniel, Siegel, Conover, Modul Praktikum Susilaningrum & Salamah*).

---

## Bagian A — Peluang Terapan (`VS231101`)

### 1. Terminologi & Statistika Deskriptif Lengkap
- Bedakan tegas: **Populasi vs Sampel**, **Parameter vs Statistik**, jenis data (sumber, sifat diskrit/kontinu, waktu pengumpulan), dan **4 Skala Pengukuran** (*Nominal, Ordinal, Interval, Rasio*).
- **Ukuran Pemusatan & Lokasi:** Mean, Median, Modus, Kuartil ($Q_1, Q_2, Q_3$), Desil, Persentil.
- **Ukuran Penyebaran & Visualisasi:** Rentang, IQR, Varians ($s^2$), Standar Deviasi ($s$), CV, *Skewness/Kurtosis*; tabel frekuensi, Histogram, Boxplot (deteksi pencilan $Q_1 - 1.5\,\text{IQR}$ / $Q_3 + 1.5\,\text{IQR}$), Bar Chart, dan Scatter Plot + interpretasi substantif.

### 2. Konsep Peluang & Variabel Random
- **Ruang Sampel & Peluang:** Permutasi, kombinasi, peluang kejadian majemuk, kejadian independen, peluang bersyarat $P(A|B)$, hukum peluang total, dan **Teorema Bayes**.
- **Variabel Random (Diskrit, Kontinu, & Joint):** Fungsi massa/kepadatan peluang ($p(x), f(x)$), fungsi distribusi kumulatif ($F(x)$), **Distribusi Peluang Bersama (*Joint Probability*)**, marginal & bersyarat, serta harapan matematis: **Ekspektasi $E(X)$, Varians $\text{Var}(X)$, Kovarians $\text{Cov}(X,Y)$, dan Korelasi $\rho_{XY}$**.

### 3. Distribusi Peluang Diskrit & Kontinu
- **Distribusi Diskrit (Wajib Kuasai Semua Sesuai RPS):** Seragam Diskrit, **Bernoulli**, **Binomial**, **Geometrik**, **Binomial Negatif**, **Multinomial**, **Poisson**, dan **Hipergeometrik** — pastikan identifikasi ciri percobaan sebelum memilih distribusi!
- **Distribusi Kontinu (Wajib Kuasai Semua Sesuai RPS):** Seragam Kontinu, **Normal** ($N(\mu, \sigma^2)$ & standarisasi $Z$), **Gamma**, **Eksponensial**, serta distribusi sampling (**Chi-Square $\chi^2$, $t$-Student, dan $F$**).

---

## Bagian B — Pengantar Statistika Bisnis (`VS231207` / `PSB`)

### 1. Distribusi Sampling & Estimasi Parameter (1 & 2 Populasi)
- **Distribusi Sampling:** Distribusi $\bar{X}$ (Teorema Limit Pusat saat $n \ge 30$), distribusi $t$, $\chi^2$, dan $F$.
- **Selang Kepercayaan (*Confidence Interval*):** Taksiran titik & interval $(1-\alpha)100\%$ untuk:
  - Rata-rata 1 populasi & selisih rata-rata 2 populasi (independen varians sama/beda & berpasangan).
  - Varians 1 populasi ($\chi^2$) & rasio 2 varians ($F$).
  - Proporsi 1 populasi & selisih 2 proporsi ($Z$).

### 2. Pengujian Hipotesis Parametrik (1, 2, & $>2$ Populasi) + Regresi Awal
Selalu gunakan **6 komponen wajib uji hipotesis ITS** ($H_0/H_1$, $\alpha$, statistik uji, daerah kritis/$p$-value, keputusan, interpretasi bisnis):
- **1 Populasi:** Uji rata-rata ($Z$ vs $t$), uji varians ($\chi^2$), uji proporsi ($Z$).
- **2 Populasi:**
  - Uji kesamaan varians ($F$-test / Levene) **terlebih dahulu** sebelum memilih *Pooled $t$-test* vs *Welch's $t$-test* pada 2 sampel independen.
  - **2 Sampel Berpasangan (*Paired $t$-test*):** Analisis selisih $d_i = x_{1i} - x_{2i}$ (cek normalitas $d_i$).
  - Uji kesamaan 2 proporsi ($Z$).
- **$>2$ Populasi (One-Way ANOVA):** Susun tabel ANOVA lengkap (SK, DB, JK, KT, $F$, $p$-value) untuk menguji kesamaan rata-rata $k$ populasi.
- **Hubungan 2 Variabel:** Analisis **Korelasi Pearson ($r$)** dan **Regresi Linear Sederhana** (estimasi OLS, uji signifikansi parameter, dan kebaikan model $R^2$).
- *Tooling:* Minitab (`.mpx`), R (`t.test`, `prop.test`, `var.test`, `aov`, `lm`, `nortest::ad.test`), Python (`scipy.stats`), Excel.

---

## Bagian C — Statistika Non-Parametrik (`VS231422` / `NonPar`)

Gunakan metode non-parametrik bila skala data Nominal/Ordinal, sampel kecil, atau asumsi normalitas/homogenitas uji parametrik dilanggar.

### 1. Uji 1 Sampel (Keacakan & Parameter Lokasi)
- **Uji Runs (*Wald-Wolfowitz*):** Menguji keacakan sebaran/urutan data sampel.
- **Uji Parameter Lokasi (Median):** **Uji Tanda (*Sign Test*)** dan **Uji Wilcoxon Signed-Rank** 1 sampel.
- **Uji Proporsi:** **Uji Binomial** (*exact probability*).

### 2. Uji 2 Sampel (Independen & Dependen) & Tabel Kontingensi
- **2 Sampel Independen:**
  - Lokasi (median): **Uji Median** & **Uji Mann-Whitney U** (*Wilcoxon Rank-Sum*).
  - Keidentikan distribusi asal: **Uji Runs Wald-Wolfowitz 2 Sampel**.
  - Perbedaan 2 proporsi (tabel $2 \times 2$, terutama bila $E_{ij} < 5$): **Uji Eksak Fisher (*Fisher's Exact Test*)**.
- **2 Sampel Dependen (Berpasangan):**
  - Lokasi: **Uji Tanda** & **Uji Wilcoxon Signed-Rank** berpasangan.
  - Proporsi biner berpasangan: **Uji McNemar**.
- **Uji Chi-Square Independensi & Homogenitas:** Tabel kontingensi $r \times c$ (tampilkan $O_{ij}$ vs $E_{ij}$; cek syarat sel $E_{ij} < 5$ maksimal 20%, gabung kategori bila perlu) + ukuran kekuatan asosiasi (Koefisien Kontingensi $C$, $\phi$, atau **Cramér's $V$**).

### 3. Uji $k$ Sampel ($k \ge 3$ — Independen & Dependen)
- **$k$ Sampel Independen (Analogi RAL):**
  - **Uji Kruskal-Wallis ($H$)** — jika $H_0$ ditolak, **wajib lanjutkan dengan Uji Perbandingan Berganda** (*Dunn's Test* / pairwise Mann-Whitney terkoreksi Bonferroni).
  - **Uji Jonckheere-Terpstra:** Khusus saat alternatif memiliki arah terurut (*ordered alternatives*: $\theta_1 \le \theta_2 \le \dots \le \theta_k$).
- **$k$ Sampel Dependen (Analogi RBAL / BIBD):**
  - **Uji Friedman** (RBAL) + **Uji Perbandingan Berganda** (Nemenyi/Conover) bila signifikan.
  - **Uji Page:** Khusus RBAL dengan alternatif terurut (*ordered treatments*).
  - **Uji Durbin:** Khusus **Rancangan Blok Acak Tak Lengkap (BIBD)** non-parametrik!
  - **Uji Cochran's $Q$:** Khusus RBAL dengan respon **data biner** ($0/1$).

### 4. Uji Keselarasan Distribusi (*Goodness-of-Fit*) & Korelasi Peringkat
- **Goodness-of-Fit:** **Uji Chi-Square** (Uniform, Normal, Binomial, Poisson), **Kolmogorov-Smirnov (KS)**, dan **Uji Lilliefors** (khusus uji normalitas saat $\mu, \sigma$ ditaksir dari sampel).
- **Uji Asosiasi / Korelasi Peringkat:** **Korelasi Rank Spearman ($\rho$)** dan **Korelasi Tau Kendall ($\tau$)** lengkap dengan uji signifikansi dan interpretasi arah serta kekuatan hubungan.
- *Tooling:* Minitab (`.mpx` — standar praktikum RPS), SPSS (`.sav`), R (`wilcox.test`, `kruskal.test`, `friedman.test`, `FSA::dunnTest`, `DescTools::JonckheereTerpstraTest`, `PMCMRplus`), Python (`scipy.stats`, `scikit-posthocs`).
