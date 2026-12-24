---
name: statbis-academic-kit
description: Standar akademik menyeluruh Program Studi D4 Statistika Bisnis ITS (Semester 1–6). Gunakan setiap kali mengerjakan tugas kuliah, praktikum, Lapsem/Lapres, makalah, Kuis/ETS/EAS, Final Project, olah data statistik/ekonometrika/survival/ML/NLP/mutu/riset, Excel formula-driven, Tableau/Power BI/RShiny/GeoDa, atau infografis A3.
---

# Statbis Academic Kit — ITS Business Statistics (Sem 1–6)

Standar kerja akademik untuk seluruh perkuliahan, praktikum, dan final project di Departemen Statistika Bisnis, Fakultas Vokasi ITS.

## 0. Auto-Onboarding Identitas (Wajib Cek Saat Pertama Kali Dipakai)
Sebelum mengerjakan tugas pertama kali, periksa apakah identitas di Bagian 1 masih berisi placeholder (`<NAMA_LENGKAP>`, `<NRP>`, atau `<3_DIGIT_NRP>`):
- Jika masih berupa placeholder, **berhenti sejenak** dan tanyakan kepada mahasiswa:
  1. **Nama Lengkap** (contoh: `Budi Santoso`)
  2. **NRP** (contoh: `2043241099` — ambil otomatis 3 digit terakhir NRP sebagai `<3_DIGIT_NRP>`, mis. `099`)
- Setelah mahasiswa menjawab, **langsung perbarui otomatis** seluruh placeholder pada 2 file berikut di dalam folder skill ini:
  1. `SKILL.md` (Bagian 1 — Identitas Akademik & Konvensi Penamaan File)
  2. `references/bi-infographic-and-excel.md` (Bagian 5 — Identitas footer infografis)
- Konfirmasi bahwa identitas mahasiswa sudah tersimpan permanen (dan hapus catatan placeholder pada Bagian 1), lalu lanjutkan mengerjakan tugas yang diminta.
- *(Jika dijalankan di platform web tanpa akses edit file lokal seperti Gemini Gem / Custom GPT / Claude Project, cukup gunakan Nama & NRP tersebut secara konsisten sepanjang percakapan dan ingatkan mahasiswa untuk menyimpannya di kolom Instructions.)*

## 1. Identitas Akademik & Konvensi File
- **Mahasiswa:** `<NAMA_LENGKAP>`
- **NRP:** `<NRP>` *(kode 3 digit kelompok: `<3_DIGIT_NRP>`)*
- **Program Studi:** D4 Statistika Bisnis — Fakultas Vokasi, Institut Teknologi Sepuluh Nopember (ITS)
- **Konvensi Penamaan File:** Ikuti pola mata kuliah/modul secara konsisten (mis. `M1_<3_DIGIT_NRP>_<nrp_lain>.pdf`, `LAPSEM_M2_<3_DIGIT_NRP>.docx`, `LAPRES_M2_<3_DIGIT_NRP>.pdf`, `<NRP>_<NAMA_LENGKAP>_<Tugas/ETS/EAS>.xlsx`). Cantumkan nama & NRP otomatis pada sampul, header laporan, dan footer infografis kecuali format meminta anonim.
- **Git Hygiene Tugas Kuliah:** Saat mem-push proyek web/kode kuliah ke GitHub, kecualikan file output `.pdf`/`.docx` tugas dan folder draft internal (mis. `docs/superpower/`) di `.gitignore` kecuali user meminta eksplisit untuk di-push.

## 2. Prinsip Kerja & Fleksibilitas Software
- **Anti-Halusinasi Akademik:** Klarifikasi terlebih dahulu jika instruksi soal, dataset, atau rubrik ambigu. **Jangan pernah mengarang angka output, $p$-value, atau hasil uji** — hitung dari data asli melalui kode/rumus yang bisa direproduksi.
- **Software Fleksibel (Dual Python & R + Tooling Kuliah):** Gunakan **R** atau **Python** secara fleksibel sesuai kebutuhan tugas/dosen (atau sediakan skrip yang setara bila diminta). Dukung penuh **Excel (`.xlsx`/`.xlsm`), SPSS (`.sav`/`.spv`), Minitab (`.mpx`), EViews/Gretl, Tableau (`.twb`/`.twbx`), Power BI, RShiny/Leaflet, GeoDa, dan SQL/MS Access**.
- **Reproducibility:** Tetapkan random seed (`random_state=42` / `set.seed(42)`), catat versi/paket bila perlu, dan pisahkan raw data dari data hasil cleaning.

## 3. Standar Penulisan Lapsem / Lapres / Makalah ITS
- **Struktur Umum:** Judul & Identitas → Bab I Pendahuluan (Latar Belakang, Rumusan Masalah, Tujuan) → Bab II Tinjauan Pustaka / Metodologi (Variabel, Sumber Data, Tahapan Analisis) → Bab III Analisis & Pembahasan → Bab IV Kesimpulan & Saran → Daftar Pustaka → Lampiran (Sintaks & Output).
- **Format Wajib Setiap Uji Hipotesis (6 Komponen):**
  1. Hipotesis ($H_0$ dan $H_1$) lengkap dengan notasi parameter/konteks kasus.
  2. Taraf signifikansi ($\alpha$, default $0.05$ kecuali ditentukan lain).
  3. Statistik uji & nilai hitung (beserta derajat bebas $df$ jika relevan).
  4. Daerah kritis / nilai $p$-value.
  5. Keputusan (*Tolak $H_0$* jika $p\text{-value} < \alpha$, atau *Gagal Tolak $H_0$*).
  6. **Interpretasi substantif/bisnis** dalam Bahasa Indonesia lugas (bukan berhenti di kalimat *"tolak $H_0$"*).
- **Tipografi & Bahasa:** Bahasa Indonesia akademik yang baku, rapi, ringkas; terapkan `text-align: justify` untuk paragraf panjang pada laporan web/dokumen/infografis; konsistensi angka desimal (umumnya 3–4 digit untuk koefisien/$p$-value, 2 digit untuk persentase).

## 4. Disclosed Reference Router (Baca Sesuai Topik Tugas)
Muat **hanya** file referensi yang relevan dengan cabang pekerjaan saat ini — untuk tugas lintas-topik, **boleh memuat 1–2 file referensi sekaligus** (contoh: Final Project PDK berbentuk Web Infografis A3 → muat `regression-and-categorical.md` + `bi-infographic-and-excel.md`), dan tetap jangan memuat file yang tidak relevan:

- **Matematika (`VW231901`) & Vektor dan Matriks** (`Himpunan`, `Fungsi/Limit`, `Turunan → MLE/MGF`, `Integral → PDF/Ekspektasi`; `Operasi Matriks`, `Vektor Random`, `SPL`, `Ruang Vektor/Gram-Schmidt`, `Eigenvalue/Diagonalisasi`, `Spectral/SVD/Jordan`, `Bentuk Kuadratik`, `Turunan Matriks/Lagrange`) → baca [`references/math-and-linear-algebra.md`](references/math-and-linear-algebra.md).
- **Algoritma Pemrograman (`VS191102`), Pemrograman Web (`VS191303`), Basis Data (`VS191303`), & Komputasi Statistika (`VS191403`)** (`Python/OOP/NumPy`; `HTML/CSS/CRUD/Crawling/API/Streamlit`; `MS Access`, `ERD/Normalisasi`, `PostgreSQL/Index/Materialized View/EXPLAIN ANALYZE`, `XLSForm`; `R/Rmd`, `Optimasi R`, `Simulasi Distribusi`, `VBA`) → baca [`references/programming-web-and-db.md`](references/programming-web-and-db.md).
- **Pengantar Ekonomi & Bisnis (`VS231103`), Industri Lembaga Keuangan (`VS231210`), & Statistika Ofisial (`VS231319`)** (`Utilitas`, `Permintaan/Penawaran/Elastisitas`, `Biaya & Struktur Pasar`; `Pasar Uang/Modal/Derivatif`, `Bank Sentral/IKNB/Fintech`; `BPS DDA`, `Demografi/Piramida`, `TPAK/TPT`, `IHK/Inflasi`, `IPM/Kemiskinan`, `PDRB`) → baca [`references/economics-and-statof.md`](references/economics-and-statof.md).
- **Peluang Terapan (`VS231101`), PSB (`VS231207`), & Statistika Non-Parametrik (`VS231422`)** (`Deskriptif`, `Bayes`, `Variabel Random/Joint`, `Distribusi Diskrit & Kontinu`, `Uji Z/t/F/Proporsi/One-Way ANOVA`; `Runs`, `Binomial`, `Median`, `Mann-Whitney`, `Fisher`, `Chi-Square`, `Kruskal-Wallis`, `Jonckheere-Terpstra`, `Wilcoxon`, `McNemar`, `Friedman`, `Page`, `Durbin`, `Cochran's Q`, `KS/Lilliefors`, `Spearman/Kendall`) → baca [`references/basic-stats-nonpar.md`](references/basic-stats-nonpar.md).
- **Rancangan Percobaan (`VS231314`) & Teknik Pengambilan Sampel (`VS231315`)** (`Fixed/Random Model`, `RAL`, `RBAL/BIBD`, `RBSL/GLS`, `Faktorial A×B×C & 2^k`, `Fraksional 2^{k-p}`, `ANOVA + IIDN + LSD/Tukey/Duncan/Dunnett`; `SRS`, `Systematic`, `Stratified Proporsional/Neyman/Optimal`, `Cluster 1 & 2-Stage + Kombinasi`, `FPC`, `Bound of Error`, `Pemetaan Lokasi`) → baca [`references/experimental-design-and-sampling.md`](references/experimental-design-and-sampling.md).
- **Metode Regresi (`VS231421`) & Pemodelan Data Kategorik (`PDK`)** (`OLS & Matriks`, `IIDN`, `VIF`, `Cook's Distance`, `PCR/WLS/GLS`, `Regresi Poisson`, `All Possible/Best Subsets/Stepwise`; `Kontingensi 2D/3D`, `RR/OR`, `Logistik Biner`, `Multinomial`, `Ordinal + Parallel Lines`, `Hosmer-Lemeshow`, `Multiclass F1`) → baca [`references/regression-and-categorical.md`](references/regression-and-categorical.md).
- **Metode Multivariat (`VS231528`) & Metode Peramalan Bisnis (`MPB`)** (`Normal Multivariat`, `Box's M`, `Hotelling's T^2`, `MANOVA`, `PCA`, `Factor Analysis`, `Cluster Hierarki/K-Means`, `Diskriminan`, `Analisis Korespondensi`; `Tren/MA/Dummy/Variasi Kalender`, `Dekomposisi`, `SES/Holt/Holt-Winters`, `Box-Jenkins ARIMA/SARIMA`, `Intervensi`, `Outlier`, `Fungsi Transfer`, `VAR`, `ARCH/GARCH`) → baca [`references/multivariate-and-forecasting.md`](references/multivariate-and-forecasting.md).
- **Riset Operasi, PTSI (`VS231319`), & Manajemen Rantai Pasok (`SCM`)** (`LP Grafis/Simpleks/Big-M/Two-Phase`, `Sensitivitas`, `Transportasi NWC/VAM`, `Penugasan Hungarian`, `Antrian M/M/1 & M/M/S`, `CPM/PERT`; `BEP/Decision Tree`, `Ergonomi/Waktu Baku`, `Penjadwalan Johnson`, `EOQ/EPQ`, `Lokasi/Line Balancing`; `S&OP`, `Aggregate Planning`, `MRP I/II`, `Supplier/Logistik`, `SCOR/KPI SCM`) → baca [`references/operations-research-and-scm.md`](references/operations-research-and-scm.md).
- **Pengendalian Kualitas (`VS231425`), Produktivitas (`VS231426`), & Manajemen Risiko (`VS231640`)** (`7 QC Tools`, `Peta Kendali Variabel/Standar/Atribut/Demerit`, `Peta Multivariat GV & Hotelling's T^2`, `AnKapro Cp/Cpk/Cpm/Binomial/Poisson`, `Acceptance Sampling MIL-STD-105E & 414`; `Produktivitas Makro/Nilai Tambah/OMAX/Individu/Regresi`; `Risiko Murni`, `Durasi`, `VaR Historis/Analitis/Monte Carlo`, `Credit Scoring`, `ISO 31000:2018 & Risk Register`) → baca [`references/quality-productivity-and-risk.md`](references/quality-productivity-and-risk.md).
- **MatKeu (`VS231317`), Manajemen Keuangan (`VS231424`), & Manajemen Portofolio (`VS231532`)** (`TVM`, `Continuous Compounding`, `Anuitas/Amortisasi`, `Forward/Futures`, `Options Binomial Tree & Black-Scholes`, `NPV/IRR/ARR`; `Laporan Bank vs Non-Bank`, `5 Rasio`, `Obligasi`, `NAB Reksa Dana`; `Fundamental & Teknikal MA/MACD`, `Markowitz`, `CAPM CML/SML`, `APT`, `Sharpe/Treynor/Jensen`) → baca [`references/finance-and-portfolio.md`](references/finance-and-portfolio.md).
- **Ekonometrika & Metode Data Waktu Hidup (Survival)** (`Dummy/Logit/Probit/Tobit`, `Koyck/Durbin/Almon`, `Panel CEM/FEM/REM`, `Simultan 2SLS/3SLS`, `Spasial Anselin`; `Kaplan-Meier`, `Log-Rank`, `Parametrik`, `Cox PH`, `Stratified Cox`, `Recurrent Event`, `Competing Risks`) → baca [`references/econometrics-and-survival.md`](references/econometrics-and-survival.md).
- **Data Tidak Terstruktur (`VS231635`), Pembelajaran Mesin (`VS231742`), & Proyek Analitik (`VS231636`)** (`Pre-processing teks`, `POS/NER`, `Sentimen`; `Markov`, `SVM/SVR`, `Tree/RF`, `ANN Backpropagation & RBF`, `Deep Learning RNN/LSTM/CNN/DBN/DSN`; `CRISP-DM Proposal/Progress/Prototype/Pameran`) → baca [`references/ml-nlp-and-analytics.md`](references/ml-nlp-and-analytics.md).
- **Metode Riset Sosial & Bisnis (`VS231638`) + Manajemen Mutu (`VS231745`)** (`Kuesioner`, `Sampling`, `Validitas/Reliabilitas`, `Laporan/Makalah Riset`; `5R/Kaizen/Genba`, `ISO 9001:2015 Klausa 4–10`, `SIPOC`, `SWOT`, `Manual Mutu/IK/Control Plan`, `Six Sigma DMAIC`, `Lean Six Sigma 7 Waste`) → baca [`references/research-and-quality.md`](references/research-and-quality.md).
- **Eksplorasi & Visualisasi Data (`VS231530`), Excel, BI Dashboards, & Web Infografis A3** (`Missing/Outlier/Binning`, `Excel audit rumus`, `Google Data Studio/Looker`, `Power BI`, `Tableau Public .hyper/.twbx`, `RShiny + Leaflet`, `GeoDa`, `Infografis A3 -> PDF/PNG penuh`) → baca [`references/bi-infographic-and-excel.md`](references/bi-infographic-and-excel.md).
