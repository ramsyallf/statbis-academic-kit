# Statbis Academic Kit — D4 Statistika Bisnis ITS

Agent Skill standar akademik untuk seluruh perkuliahan, praktikum, Lapsem/Lapres, makalah, Kuis/ETS/EAS, hingga Final Project di **Program Studi D4 Statistika Bisnis — Fakultas Vokasi, Institut Teknologi Sepuluh Nopember (ITS)** (Semester 1–6).

Repository ini dirancang agar mahasiswa D4 Statistika Bisnis ITS dapat memasang skill ini di laptop masing-masing dan **otomatis mengkustomisasi Nama & NRP sendiri** melalui fitur *Auto-Onboarding* saat pertama kali dipakai.

---

## Fitur Utama

- **Auto-Onboarding Identitas:** Cukup masukkan Nama & NRP saat pertama kali memanggil skill, agen AI akan otomatis menyimpan identitasmu ke dalam file skill.
- **Anti-Halusinasi Akademik:** Mewajibkan semua perhitungan, output statistik, dan *p-value* berasal dari data & kode asli yang dapat direproduksi (`seed = 42`).
- **Standar Laporan & Uji Hipotesis ITS:** Struktur Lapsem/Lapres/Makalah baku (Bab I–IV + Lampiran sintaks/output) dan format **6 komponen wajib** untuk setiap uji hipotesis lengkap dengan interpretasi substantif/bisnis.
- **Dukungan Multi-Software:** Python, R, Excel *formula-driven* (`.xlsx`/`.xlsm`), SPSS, Minitab, EViews/Gretl, Tableau Public (`.twb`/`.twbx`), Power BI, RShiny + Leaflet, GeoDa, dan SQL/MS Access.
- **Arsitektur Modular (*Progressive Disclosure*):** Agen hanya membaca file referensi sesuai mata kuliah yang sedang dikerjakan sehingga tetap hemat token dan fokus.

---

## Cakupan Modul Referensi

| Modul | File Referensi | Cakupan Mata Kuliah / Topik |
| :--- | :--- | :--- |
| **Peluang, PSB & Non-Parametrik** | `references/basic-stats-nonpar.md` | Deskriptif, Distribusi Peluang, Uji $Z/t/F$/Proporsi, Binomial, Runs, KS, Chi-Square, Fisher's Exact, Mann-Whitney, Kruskal-Wallis + Dunn, Wilcoxon, Friedman, Spearman/Kendall |
| **RanCob & Sampling (`TPS`)** | `references/experimental-design-and-sampling.md` | RAL/CRD, RAK/RCBD, RBSL, Faktorial $2^k$, Fraksional $2^{k-p}$, ANOVA + IIDN + Tukey/BNT/Duncan; SRS, Stratified (Proporsional/Neyman/Optimum), Systematic, Cluster 1 & 2-Stage, FPC, Bound of Error |
| **Regresi (`MetReg`) & Data Kategori (`PDK`)** | `references/regression-and-categorical.md` | OLS, Diagnostik IIDN, VIF, Cook's Distance, Stepwise/Best Subsets; Regresi Logistik Biner, Ordinal (Parallel Lines), Multinomial, Hosmer-Lemeshow, Odds Ratio, Evaluasi Multiclass |
| **Multivariat & Peramalan Bisnis** | `references/multivariate-and-forecasting.md` | Normal Multivariat, Box's M, KMO/Bartlett, PCA, Factor Analysis, Cluster (Hierarki & K-Means), MANOVA, Diskriminan; Dekomposisi, SES/Holt/Holt-Winters, Box-Jenkins ARIMA/SARIMA, Ljung-Box, ARCH/GARCH |
| **PKS, Produktivitas (`TPP`), PTSI & Rantai Pasok** | `references/industrial-quality-and-ops.md` | 7 QC Tools, Peta Kendali Variabel/Atribut, AnKapro ($C_p, C_{pk}, C_{pm}$ Non-Centering, Binomial/Poisson); OMAX, Work Sampling; EOQ/ROP, Aggregate Planning, MRP, KPI Supply Chain |
| **Keuangan, MatKeu & Manajemen Portofolio** | `references/finance-and-portfolio.md` | TVM, Amortisasi, NPV/IRR, Obligasi, Forward/Futures, Options Binomial Tree; Markowitz GMVP/Max Sharpe, CAPM/SML, APT, Volatilitas |
| **Statof (BPS), Komstat & Basis Data (`MBD`)** | `references/statof-komstat-and-mbd.md` | BPS (Demografi/Piramida, IHK/Inflasi, TPT/TPAK, PDRB); R/Rmd, Excel VBA, ERD/Normalisasi 1NF–3NF & SQL |
| **Ekonometrika & Survival** | `references/econometrics-and-survival.md` | Dummy/Logit/Probit/Tobit, Koyck/Durbin/Almon, Panel (CEM/FEM/REM), Simultan (2SLS/3SLS), Spasial Anselin, Kaplan-Meier, Log-Rank, Parametrik, Cox PH, Recurrent Event, Competing Risks |
| **ML, NLP & Proyek Analitik** | `references/ml-nlp-and-analytics.md` | Pre-processing teks, POS/NER, Analisis Sentimen, Markov, SVM/SVR, Tree/RF, ANN, Deep Learning (RNN/LSTM/CNN/DBN/DSN), CRISP-DM, Proposal–Pameran |
| **Riset Sosial-Bisnis & Mutu** | `references/research-and-quality.md` | Kuesioner, Sampling, Validitas/Reliabilitas, 5R/Kaizen/Genba, ISO 9001:2015 (Klausa 4–10), SIPOC, SWOT, Manual Mutu/IK/Control Plan, Six Sigma DMAIC, Lean 7 Waste |
| **Excel, BI & Infografis A3** | `references/bi-infographic-and-excel.md` | Excel audit rumus live (0 error), Tableau Public (`.hyper`/anti-error), Power BI, RShiny + Leaflet (tanpa API key), GeoDa, Web Infografis A3 siap cetak PDF/PNG penuh |

---

## Struktur Repositori

```text
statbis-academic-kit/
├── README.md
├── LICENSE
└── skills/
    └── statbis-academic-kit/
        ├── SKILL.md
        └── references/
            ├── basic-stats-nonpar.md
            ├── bi-infographic-and-excel.md
            ├── econometrics-and-survival.md
            ├── experimental-design-and-sampling.md
            ├── finance-and-portfolio.md
            ├── industrial-quality-and-ops.md
            ├── ml-nlp-and-analytics.md
            ├── multivariate-and-forecasting.md
            ├── regression-and-categorical.md
            ├── research-and-quality.md
            └── statof-komstat-and-mbd.md
```

---

## Cara Memasang di Laptop Masing-Masing

Pilih salah satu metode sesuai *AI tool* yang kamu gunakan:

### Opsi 1 — Instalasi 1 Perintah via CLI (Direkomendasikan)
Cocok untuk **Antigravity, Claude Code, Cursor, Codex, Gemini CLI, Windsurf**, dan agen lain yang mendukung standar *Agent Skills* (membutuhkan [Node.js](https://nodejs.org/)).

Jalankan perintah berikut di terminal (PowerShell / Command Prompt / Bash):

```bash
npx skills add ramsyallf/statbis-academic-kit
```

Ikuti pilihan di layar untuk memasang skill secara **Global** (aktif di semua folder) atau **Project** (khusus folder kuliah tertentu).

---

### Opsi 2 — Instalasi Manual (Tanpa Node.js / Download ZIP)

1. Buka halaman repositori ini: https://github.com/ramsyallf/statbis-academic-kit
2. Klik tombol hijau **Code** → pilih **Download ZIP**, lalu ekstrak file ZIP tersebut (atau jalankan `git clone https://github.com/ramsyallf/statbis-academic-kit.git`).
3. Salin folder `skills/statbis-academic-kit` ke direktori skill milik *AI agent* kamu:

| Platform / AI Tool | Lokasi Folder Global (Aktif di Semua Proyek) | Lokasi Khusus Per-Folder Kuliah |
| :--- | :--- | :--- |
| **Antigravity** (Windows) | `C:\Users\<NamaUser>\.gemini\config\skills\statbis-academic-kit\` | `<FolderKuliah>\.agents\skills\statbis-academic-kit\` |
| **Antigravity** (macOS/Linux) | `~/.gemini/config/skills/statbis-academic-kit/` | `<FolderKuliah>/.agents/skills/statbis-academic-kit/` |
| **Claude Code** | `~/.claude/skills/statbis-academic-kit/` | `<FolderKuliah>/.claude/skills/statbis-academic-kit/` |
| **Codex** | `~/.codex/skills/statbis-academic-kit/` | `<FolderKuliah>/.agents/skills/statbis-academic-kit/` |
| **Cursor / Agent Umum** | `~/.agents/skills/statbis-academic-kit/` | `<FolderKuliah>/.agents/skills/statbis-academic-kit/` |

> **Tips:** Jika folder `skills/` belum ada di lokasi tersebut, buat foldernya terlebih dahulu secara manual lalu tempel folder `statbis-academic-kit` di dalamnya. Pastikan struktur akhirnya adalah `.../skills/statbis-academic-kit/SKILL.md`.

---

### Opsi 3 — Pengguna Gemini Web / ChatGPT / Claude Web (Tanpa IDE)

Jika kamu tidak memakai *coding agent* di laptop, kamu tetap bisa menggunakan skill ini langsung di browser:

- **Google Gemini (Gem):** Buka **Gem Manager** → **New Gem** → *copy-paste* isi `skills/statbis-academic-kit/SKILL.md` ke kolom **Instructions** (ganti `<NAMA_LENGKAP>`, `<NRP>`, dan `<3_DIGIT_NRP>` dengan data dirimu) → unggah ke-11 file di folder `references/` ke bagian **Knowledge**.
- **ChatGPT (Custom GPT / Projects):** Buat Custom GPT atau Project baru → masukkan isi `SKILL.md` ke **Instructions** → unggah ke-11 file `references/` ke **Knowledge / Project Files**.
- **Claude Web (Projects):** Buat Project baru → masukkan isi `SKILL.md` ke **Project Instructions** → unggah ke-11 file `references/` ke **Project Knowledge**.

---

## Cara Kustomisasi Identitas (Nama & NRP)

### Cara A — Otomatis (*Auto-Onboarding* via Chat) — Paling Mudah!

Setelah skill terpasang di Antigravity / Claude Code / Cursor / Codex:

1. Mulai chat baru lalu panggil skill dengan mengetik:
   ```text
   /statbis-academic-kit Halo, bantu setup identitas saya:
   Nama: Budi Santoso
   NRP: 2043241099
   ```
   *(Atau cukup panggil `/statbis-academic-kit` saat pertama kali mengerjakan tugas — agen akan otomatis menanyakan Nama dan NRP kamu terlebih dahulu.)*
2. Agen akan secara otomatis memperbarui seluruh *placeholder* pada `SKILL.md` dan `references/bi-infographic-and-excel.md` di laptopmu secara permanen.
3. Selesai! Mulai percakapan berikutnya, identitasmu akan langsung dipakai otomatis.

### Cara B — Kustomisasi Manual

Jika ingin mengedit sendiri lewat Notepad / VS Code, cukup ganti 3 *placeholder* berikut:

| Placeholder | Contoh Isi | Keterangan |
| :--- | :--- | :--- |
| `<NAMA_LENGKAP>` | `Budi Santoso` | Nama lengkap mahasiswa |
| `<NRP>` | `2043241099` | NRP 10 digit ITS |
| `<3_DIGIT_NRP>` | `099` | 3 digit terakhir NRP untuk penamaan file kelompok/modul |

Lokasi yang perlu diubah hanya **2 file**:
1. `skills/statbis-academic-kit/SKILL.md` (Bagian **1. Identitas Akademik & Konvensi File**)
2. `skills/statbis-academic-kit/references/bi-infographic-and-excel.md` (Bagian **4. Web Infografis A3** — baris *Struktur & Identitas*)

---

## Contoh Pemakaian

Setelah setup identitas selesai, kamu bisa langsung memakainya untuk berbagai tugas kuliah:

- **Praktikum & Laporan:**
  > `/statbis-academic-kit Bantu olah data praktikum Regresi Logistik ini di R, tampilkan 6 komponen uji hipotesis lengkap, lalu susun draft LAPRES-nya.`
- **Excel Formula-Driven:**
  > `/statbis-academic-kit Buat workbook Excel untuk perhitungan portofolio optimal dari data saham ini, wajib rumus live tanpa hardcode dan pastikan 0 error formula.`
- **Dashboard & Infografis:**
  > `/statbis-academic-kit Buat web infografis A3 hasil analisis klaster dari data ini, lalu siapkan mode cetak PDF A3 yang tidak terpotong.`
- **Analisis Ekonometrika / Survival / ML:**
  > `/statbis-academic-kit Bantu bandingkan model regresi data panel CEM, FEM, dan REM (uji Chow, Hausman, LM) pakai Python/R dari dataset ini.`

---

## Kontribusi & Lisensi

Skill ini dibuat dan dipelihara oleh **Ramsy Al Farras** (D4 Statistika Bisnis — Fakultas Vokasi ITS) dan dibagikan untuk membantu sesama mahasiswa Statistika Bisnis ITS.

Jika menemukan *typo*, ingin menambahkan catatan mata kuliah baru, atau memperbaiki referensi praktikum, silakan buka *Issue* atau *Pull Request* di repositori ini.

Dirilis di bawah lisensi [MIT](LICENSE).
