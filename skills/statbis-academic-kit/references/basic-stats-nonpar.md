# Peluang Terapan, Pengantar Statistika Bisnis (PSB), & Statistika Non-Parametrik

Referensi mata kuliah fondasi statistika inferensia parametrik dan non-parametrik Program Studi D4 Statistika Bisnis ITS (**Peluang Terapan**, **Pengantar Statistika Bisnis / PSB**, dan **Statistika Non-Parametrik / NonPar**).

---

## Bagian A — Peluang Terapan & Pengantar Statistika Bisnis (`PSB`)

### 1. Eksplorasi & Statistika Deskriptif Lengkap
- **Ukuran Pemusatan & Lokasi:** Mean, Median, Modus, Kuartil ($Q_1, Q_2, Q_3$), Persentil.
- **Ukuran Penyebaran & Bentuk Distribusi:** Varians ($s^2$), Simpangan Baku ($s$), Rentang, IQR ($Q_3 - Q_1$), Koefisien Variasi (CV), *Skewness*, dan *Kurtosis*.
- **Visualisasi Wajib Sesuai Skala Data:**
  - *Numerik:* Histogram (+ kurva normal), Boxplot (identifikasi pencilan di luar $Q_1 - 1.5\,\text{IQR}$ dan $Q_3 + 1.5\,\text{IQR}$), Dotplot/Stem-and-Leaf, Scatter Plot (hubungan 2 variabel numerik).
  - *Kategori:* Bar Chart, Pie/Donut Chart (maksimal 5 kategori), Tabel Kontingensi & Clustered Bar Chart.
- **Interpretasi:** Jangan hanya menempel tabel deskriptif; jelaskan kecenderungan sebaran (simetris vs *right/left-skewed*), keberadaan outlier, dan konteks bisnisnya.

### 2. Peluang & Distribusi Peluang
- **Aturan Peluang:** Ruang sampel, permutasi/kombinasi, peluang bersyarat $P(A|B)$, independensi kejadian, dan **Teorema Bayes**.
- **Distribusi Diskrit:** Seragam Diskrit, Bernoulli, **Binomial** ($n, p$), **Poisson** ($\lambda$, pendekatan Binomial bila $n$ besar & $p$ kecil), Hipergeometrik (sampling tanpa pengembalian), Geometrik / Binomial Negatif.
- **Distribusi Kontinu:** Seragam Kontinu, **Normal** ($N(\mu, \sigma^2)$ & standarisasi $Z$), **Eksponensial** (waktu tunggu), serta distribusi penarikan sampel ($t$-Student, $\chi^2$, dan $F$).
- **Teorema Limit Pusat (CLT):** Jelaskan syarat pendekatan normal untuk distribusi rata-rata sampel $\bar{X} \sim N(\mu, \sigma^2/n)$ saat $n \ge 30$.

### 3. Estimasi (Selang Kepercayaan) & Uji Hipotesis Parametrik
Selalu terapkan **6 komponen wajib uji hipotesis ITS** ($H_0/H_1$, $\alpha$, statistik uji, daerah kritis/$p$-value, keputusan, interpretasi substantif):
- **1 Populasi:**
  - Rata-rata: **Uji $Z$** ($\sigma$ diketahui atau $n \ge 30$) vs **Uji $t$** ($\sigma$ tidak diketahui, cek normalitas data).
  - Proporsi: **Uji $Z$ Proporsi** (cek syarat $np_0 \ge 5$ dan $n(1-p_0) \ge 5$).
  - Varians: **Uji $\chi^2$ Varians**.
- **2 Populasi:**
  - **2 Sampel Independen:** Awali dengan **Uji Kesamaan Varians ($F$-test / Levene)** terlebih dahulu untuk menentukan apakah memakai *Pooled $t$-test* (varians sama) atau *Welch's $t$-test* (varians berbeda).
  - **2 Sampel Berpasangan (*Paired $t$-test*):** Analisis selisih $d_i = x_{1i} - x_{2i}$ (kasus *before–after* / perlakuan pada subjek sama), cek normalitas pada $d_i$.
  - **2 Proporsi:** Uji $Z$ selisih dua proporsi.
- **Cek Normalitas Sebelum Uji Parametrik:** Gunakan **Anderson-Darling** (standar Minitab), **Shapiro-Wilk** ($n < 50$), atau **Kolmogorov-Smirnov** + Probability Plot. Jika asumsi normalitas dilanggar dan $n$ kecil, arahkan ke **Statistika Non-Parametrik**.
- *Tooling:* Minitab (`.mpx`), R (`stats::t.test`, `prop.test`, `var.test`, `nortest::ad.test`), Python (`scipy.stats`), Excel.

---

## Bagian B — Statistika Non-Parametrik (`NonPar`)

Gunakan metode non-parametrik saat data berskala **Nominal/Ordinal**, ukuran sampel kecil, atau asumsi normalitas/homogenitas uji parametrik tidak terpenuhi.

### 1. Uji 1 Sampel & Keselarasan Distribusi (*Goodness-of-Fit*)
- **Uji Binomial:** Menguji proporsi 2 kategori pada sampel kecil (exact probability).
- **Uji Runs (*Wald-Wolfowitz*):** Menguji keacakan (*randomness*) urutan observasi biner atau di atas/bawah median.
- **Uji Chi-Square Goodness-of-Fit:** Menguji kesesuaian frekuensi amatan ($O_i$) terhadap frekuensi harapan ($E_i$) suatu distribusi kategori/diskrit (syarat: tidak lebih dari 20% sel memiliki $E_i < 5$ dan tidak ada $E_i < 1$; lakukan penggabungan kategori bila dilanggar).
- **Uji Kolmogorov-Smirnov (KS) 1 Sampel / Lilliefors:** Menguji keselarasan distribusi kontinu empiris $F_n(x)$ terhadap distribusi teoritis $F_0(x)$ via jarak maksimum $D = \sup |F_n(x) - F_0(x)|$.

### 2. Tabel Kontingensi & Uji Asosiasi Kategori
- **Uji Chi-Square Independensi & Homogenitas:** Tabel kontingensi $r \times c$; tampilkan tabel frekuensi amatan vs harapan ($E_{ij} = \frac{R_i C_j}{N}$).
- **Fisher's Exact Test:** Wajib digunakan untuk tabel $2 \times 2$ jika terdapat sel dengan $E_{ij} < 5$.
- **Ukuran Kekuatan Asosiasi:** Lengkapi dengan Koefisien Kontingensi $C$, Phi ($\phi$ untuk $2 \times 2$), atau **Cramér's $V$** agar pembaca tahu seberapa kuat hubungannya.

### 3. Uji 2 Sampel & $k$ Sampel Independen
- **2 Sampel Independen — Mann-Whitney U (Wilcoxon Rank-Sum):** Alternatif non-parametrik *independent $t$-test*. Laporkan median tiap grup, jumlah peringkat, statistik $U/W$, koreksi *ties* (angka kembar), dan $p$-value.
- **$k$ Sampel Independen ($k \ge 3$) — Kruskal-Wallis ($H$):** Alternatif non-parametrik One-Way ANOVA.
  - Jika $H_0$ ditolak ($p < \alpha$), **wajib lanjutkan dengan uji post-hoc** (**Dunn's Test** atau pairwise Mann-Whitney terkoreksi Bonferroni/Holm) untuk mengetahui pasangan grup mana yang berbeda signifikan.

### 4. Uji 2 Sampel & $k$ Sampel Dependen (Berpasangan / Blok)
- **2 Sampel Dependen:**
  - **Sign Test (Uji Tanda):** Hanya melihat arah tanda ($+$/$-$) selisih (mengabaikan selisih nol).
  - **Wilcoxon Signed-Rank Test:** Lebih kuat dari Sign Test karena memperhitungkan besar peringkat selisih $|d_i|$; alternatif non-parametrik *paired $t$-test*.
  - **McNemar Test:** Untuk data biner berpasangan (*before–after* skala nominal, mis. setuju/tidak setuju sebelum vs sesudah kampanye).
- **$k$ Sampel Dependen ($k \ge 3$):**
  - **Friedman Test:** Alternatif non-parametrik RAK / Repeated Measures ANOVA untuk data ordinal/numerik tak-normal. Jika $H_0$ ditolak, lanjutkan dengan **post-hoc Nemenyi / Conover / pairwise Wilcoxon terkoreksi Bonferroni**.
  - **Cochran's $Q$ Test:** Untuk $k \ge 3$ perlakuan berpasangan dengan respon biner ($0/1$).

### 5. Korelasi Peringkat (*Rank Correlation*)
- **Spearman's Rank Correlation ($\rho$)** dan **Kendall's Tau ($\tau_b$ / $\tau_c$):** Untuk mengukur kekuatan & arah hubungan monotonik dua variabel ordinal atau numerik tak-normal; selalu sertakan uji signifikansi korelasi dan interpretasi arah serta kekuatannya.
- *Tooling:* Minitab (`.mpx`), SPSS (`.sav`), R (`wilcox.test`, `kruskal.test`, `friedman.test`, `FSA::dunnTest`, `DescTools`, `cor.test(..., method="spearman")`), Python (`scipy.stats`, `scikit-posthocs`).
