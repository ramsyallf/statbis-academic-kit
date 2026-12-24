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

| Modul & Kode MK Resmi | File Referensi | Cakupan Topik RPS |
| :--- | :--- | :--- |
| **Matematika (`VW231901`) & Vektor-Matriks** | `references/math-and-linear-algebra.md` | Himpunan, Fungsi/Limit, Turunan (MLE/MGF), Integral (PDF/Ekspektasi); Vektor Random, SPL, Gram-Schmidt, Eigen/Diagonalisasi, Spectral/SVD/Jordan, Bentuk Kuadratik, Turunan Matriks & Lagrange |
| **Alpro (`VS191102`), Web (`VS191303`), MBD (`VS191303`) & Komstat (`VS191403`)** | `references/programming-web-and-db.md` | Python/OOP/NumPy; HTML5/CSS3, Web Dinamis CRUD, Web Crawling/API, Streamlit; MS Access, ERD/Normalisasi, PostgreSQL/Index/Materialized View/`EXPLAIN ANALYZE`, XLSForm; R/Rmd, Optimasi R (`nlminb`/`uniroot`), Simulasi Distribusi, VBA |
| **Ekonomi Bisnis (`VS231103`), ILK (`VS231210`) & Statof (`VS231319`)** | `references/economics-and-statof.md` | Utilitas, Permintaan/Penawaran/Elastisitas, Biaya & Struktur Pasar; Pasar Uang/Modal/Derivatif, Bank Sentral, IKNB/Fintech; BPS (DDA, Demografi/Piramida, TPAK/TPT, IHK/Inflasi, IPM/Kemiskinan, PDRB) |
| **Peluang (`VS231101`), PSB (`VS231207`) & NonPar (`VS231422`)** | `references/basic-stats-nonpar.md` | Deskriptif, Bayes, Joint RV, Distribusi Diskrit & Kontinu, Uji $Z/t/F$/Proporsi/ANOVA; Runs, Binomial, Median, Mann-Whitney, Fisher, Chi-Square, Kruskal-Wallis, Jonckheere-Terpstra, Wilcoxon, McNemar, Friedman, Page, Durbin, Cochran's $Q$, KS/Lilliefors, Spearman/Kendall |
| **RanCob (`VS231314`) & TPS (`VS231315`)** | `references/experimental-design-and-sampling.md` | Fixed/Random Model, RAL, RBAL/BIBD, RBSL/GLS, Faktorial $A \times B \times C$ & $2^k$, Fraksional $2^{k-p}$, ANOVA + IIDN + LSD/Tukey/Duncan/Dunnett; SRS, Systematic, Stratified, Cluster 1 & 2-Stage (+ Kombinasi), FPC, Pemetaan Lokasi |
| **MetReg (`VS231421`) & PDK** | `references/regression-and-categorical.md` | OLS & Matriks, IIDN, VIF, Cook's Distance, PCR/WLS/GLS, Regresi Poisson, All Possible/Best Subsets/Stepwise; Kontingensi 2D/3D, RR/OR, Logistik Biner, Multinomial, Ordinal (Parallel Lines), Hosmer-Lemeshow, Multiclass F1 |
| **Multivariat (`VS231528`) & Peramalan (`MPB`)** | `references/multivariate-and-forecasting.md` | Normal Multivariat, Box's M, Hotelling's $T^2$, MANOVA, PCA, Factor Analysis, Cluster, Diskriminan, Analisis Korespondensi; Tren/Dummy/Variasi Kalender, Dekomposisi, SES/Holt/Holt-Winters, ARIMA/SARIMA, Intervensi, Outlier, Fungsi Transfer, VAR, ARCH/GARCH |
| **Riset Operasi, PTSI (`VS231319`) & Rantai Pasok** | `references/operations-research-and-scm.md` | LP (Grafis/Simpleks/Big-M/Two-Phase), Sensitivitas, Transportasi (NWC/VAM), Penugasan (Hungarian), Antrian ($M/M/1$ & $M/M/S$), CPM/PERT; BEP/Decision Tree, Ergonomi/Waktu Baku, Penjadwalan Johnson, EOQ/EPQ, Line Balancing; S&OP, Aggregate Planning, MRP I/II, Supplier/Logistik, SCOR |
| **PKS (`VS231425`), TPP (`VS231426`) & Manajemen Risiko (`VS231640`)** | `references/quality-productivity-and-risk.md` | 7 QC Tools, Peta Variabel/Standar/Atribut/Demerit, Peta Multivariat GV & Hotelling's $T^2$, AnKapro ($C_p/C_{pk}/C_{pm}$/Binomial/Poisson), Acceptance Sampling (MIL-STD-105E & 414); Produktivitas Makro/Nilai Tambah/OMAX/Individu/Regresi; Risiko Murni, Durasi, VaR (Historis/Analitis/Monte Carlo), Credit Scoring, ISO 31000:2018 & Risk Register |
| **MatKeu (`VS231317`), Mankeu (`VS231424`) & Portofolio (`VS231532`)** | `references/finance-and-portfolio.md` | TVM, Continuous Compounding, Anuitas/Amortisasi, Forward/Futures, Options (Binomial Tree & Black-Scholes), NPV/IRR/ARR; Laporan Bank vs Non-Bank, 5 Rasio, Obligasi, NAB Reksa Dana; Fundamental & Teknikal (MA/MACD), Markowitz, CAPM (CML/SML), APT, Sharpe/Treynor/Jensen |
| **Ekonometrika & Survival** | `references/econometrics-and-survival.md` | Dummy/Logit/Probit/Tobit, Koyck/Durbin/Almon, Panel (CEM/FEM/REM), Simultan (2SLS/3SLS), Spasial Anselin, Kaplan-Meier, Log-Rank, Parametrik, Cox PH, Recurrent Event, Competing Risks |
| **NLP (`VS231635`), ML (`VS231742`) & Proyek Analitik (`VS231636`)** | `references/ml-nlp-and-analytics.md` | Pre-processing teks, POS/NER, Analisis Sentimen, Markov, SVM/SVR, Tree/RF, ANN (BP & RBF), Deep Learning (RNN/LSTM/CNN/DBN/DSN), CRISP-DM, Proposal–Pameran |
| **Riset Sosial-Bisnis (`VS231638`) & Manajemen Mutu (`VS231745`)** | `references/research-and-quality.md` | Kuesioner, Sampling, Validitas/Reliabilitas, 5R/Kaizen/Genba, ISO 9001:2015 (Klausa 4–10), SIPOC, SWOT, Manual Mutu/IK/Control Plan, Six Sigma DMAIC, Lean 7 Waste |
| **EVD (`VS231530`), Excel, BI & Infografis A3** | `references/bi-infographic-and-excel.md` | Cleaning Missing/Outlier/Binning, Excel audit rumus live (0 error), Google Data Studio (Looker), Power BI, Tableau Public (`.hyper`/anti-error), RShiny + Leaflet, GeoDa, Web Infografis A3 siap cetak PDF/PNG penuh |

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
            ├── economics-and-statof.md
            ├── experimental-design-and-sampling.md
            ├── finance-and-portfolio.md
            ├── math-and-linear-algebra.md
            ├── ml-nlp-and-analytics.md
            ├── multivariate-and-forecasting.md
            ├── operations-research-and-scm.md
            ├── programming-web-and-db.md
            ├── quality-productivity-and-risk.md
            ├── regression-and-categorical.md
            └── research-and-quality.md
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

- **Google Gemini (Gem):** Buka **Gem Manager** → **New Gem** → *copy-paste* isi `skills/statbis-academic-kit/SKILL.md` ke kolom **Instructions** (ganti `<NAMA_LENGKAP>`, `<NRP>`, dan `<3_DIGIT_NRP>` dengan data dirimu) → unggah ke-14 file di folder `references/` ke bagian **Knowledge**.
- **ChatGPT (Custom GPT / Projects):** Buat Custom GPT atau Project baru → masukkan isi `SKILL.md` ke **Instructions** → unggah ke-14 file `references/` ke **Knowledge / Project Files**.
- **Claude Web (Projects):** Buat Project baru → masukkan isi `SKILL.md` ke **Project Instructions** → unggah ke-14 file `references/` ke **Project Knowledge**.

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
2. `skills/statbis-academic-kit/references/bi-infographic-and-excel.md` (Bagian **5. Web Infografis A3** — baris *Struktur & Identitas*)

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
