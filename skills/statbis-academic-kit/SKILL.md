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
  2. `references/bi-infographic-and-excel.md` (Bagian 4 — Identitas footer infografis)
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

- **Peluang Terapan, PSB, & Statistika Non-Parametrik** (`Deskriptif`, `Distribusi`, `Uji Z/t/F/Proporsi`; `Binomial`, `Runs`, `KS`, `Chi-Square`, `Fisher`, `Mann-Whitney`, `Kruskal-Wallis`, `Wilcoxon`, `Friedman`, `Spearman/Kendall`) → baca [`references/basic-stats-nonpar.md`](references/basic-stats-nonpar.md).
- **Rancangan Percobaan (`RanCob`) & Teknik Pengambilan Sampel (`TPS`)** (`RAL/CRD`, `RAK/RCBD`, `RBSL`, `Faktorial 2^k`, `Fraksional 2^{k-p}`, `ANOVA + IIDN + Tukey/BNT/Duncan`; `SRS`, `Stratified Proporsional/Neyman/Optimum`, `Systematic`, `Cluster 1 & 2-Stage`, `FPC`, `Bound of Error`) → baca [`references/experimental-design-and-sampling.md`](references/experimental-design-and-sampling.md).
- **Metode Regresi (`MetReg`) & Pemodelan Data Kategori (`PDK`)** (`OLS`, `IIDN`, `VIF`, `Cook's Distance`, `Stepwise/Best Subsets`; `Logistik Biner`, `Ordinal + Parallel Lines`, `Multinomial`, `Hosmer-Lemeshow`, `Odds Ratio`, `Multiclass F1`) → baca [`references/regression-and-categorical.md`](references/regression-and-categorical.md).
- **Metode Multivariat (`Multivar`) & Metode Peramalan Bisnis (`Peramalan`)** (`Normal Multivariat`, `Box's M`, `KMO/Bartlett`, `PCA`, `Factor Analysis`, `Cluster Hierarki/K-Means`, `MANOVA`, `Diskriminan`; `Dekomposisi`, `SES/Holt/Holt-Winters`, `Box-Jenkins ARIMA/SARIMA`, `Ljung-Box`, `ARCH/GARCH`) → baca [`references/multivariate-and-forecasting.md`](references/multivariate-and-forecasting.md).
- **Pengendalian Kualitas (`PKS`), Produktivitas (`TPP`), PTSI, & Rantai Pasok** (`7 QC Tools`, `Peta Kendali Variabel/Atribut`, `AnKapro Cp/Cpk/Non-Centering`; `OMAX`, `Work Sampling`; `EOQ/ROP`, `Aggregate Planning`, `MRP`, `KPI SCM`) → baca [`references/industrial-quality-and-ops.md`](references/industrial-quality-and-ops.md).
- **Manajemen Keuangan, MatKeu, & Manajemen Portofolio** (`TVM`, `Amortisasi`, `NPV/IRR`, `Obligasi`, `Forward/Futures`, `Options Binomial Tree`; `Markowitz GMVP/Max Sharpe`, `CAPM/SML`, `APT`, `ARCH/GARCH`) → baca [`references/finance-and-portfolio.md`](references/finance-and-portfolio.md).
- **Statistika Resmi (`Statof`), Komputasi Statistika (`Komstat`), & Basis Data (`MBD`)** (`BPS Demografi/Piramida`, `IHK/Inflasi`, `TPT/TPAK`, `PDRB`; `R/Rmd`, `Excel VBA`, `ERD/Normalisasi`, `SQL`) → baca [`references/statof-komstat-and-mbd.md`](references/statof-komstat-and-mbd.md).
- **Ekonometrika & Metode Data Waktu Hidup (Survival)** (`Dummy/Logit/Probit/Tobit`, `Koyck/Durbin/Almon`, `Panel CEM/FEM/REM`, `Simultan 2SLS/3SLS`, `Spasial Anselin`; `Kaplan-Meier`, `Log-Rank`, `Parametrik`, `Cox PH`, `Stratified Cox`, `Recurrent Event`, `Competing Risks`) → baca [`references/econometrics-and-survival.md`](references/econometrics-and-survival.md).
- **Data Tidak Terstruktur (NLP/Text Mining), Pembelajaran Mesin, & Proyek Analitik (CRISP-DM)** (`Pre-processing teks`, `POS/NER`, `Sentimen`; `Markov`, `SVM/SVR`, `Tree/RF`, `ANN Backpropagation & RBF`, `Deep Learning RNN/LSTM/CNN/DBN/DSN`; `Proposal/Progress/Prototype/Pameran`) → baca [`references/ml-nlp-and-analytics.md`](references/ml-nlp-and-analytics.md).
- **Metode Riset Sosial & Bisnis + Manajemen Mutu** (`Kuesioner`, `Sampling`, `Validitas/Reliabilitas`, `Laporan/Makalah Riset`; `5R/Kaizen/Genba`, `ISO 9001:2015 Klausa 4–10`, `SIPOC`, `SWOT`, `Manual Mutu/IK/Control Plan`, `Six Sigma DMAIC`, `Lean Six Sigma 7 Waste`) → baca [`references/research-and-quality.md`](references/research-and-quality.md).
- **Excel Formula-Driven, BI Dashboards, & Web Infografis A3** (`Excel audit rumus`, `Tableau Public .hyper/.twbx`, `Power BI`, `RShiny + Leaflet`, `GeoDa`, `Infografis A3 -> PDF/PNG penuh`) → baca [`references/bi-infographic-and-excel.md`](references/bi-infographic-and-excel.md).
