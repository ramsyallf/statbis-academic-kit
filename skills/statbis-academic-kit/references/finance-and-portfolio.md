# MatKeu (`VS231317`), Manajemen Keuangan (`VS231424`), & Portofolio (`VS231532`)

Selaras penuh dengan RPS resmi rumpun keuangan & investasi D4 Statistika Bisnis ITS: **Matematika Keuangan (`VS231317`, Sem 3/4, T=3)** (*Lovelock-Mendel-Wright, Saari*), **Manajemen Keuangan (`VS231424`, Sem 3/4, T=3)** (*Brigham & Houston, Melicher & Norton*), dan **Manajemen Investasi dan Portofolio (`VS231532`, Sem 5, T=2)** (*Charles P. Jones, Prasanna Chandra, Fabozzi & Markowitz*).

---

## Bagian A — Matematika Keuangan (`VS231317` / `MatKeu`)

### 1. Time Value of Money (TVM), Anuitas, & Amortisasi
- **Bunga & Nilai Waktu Uang:** **Simple Interest** (bunga sederhana), **Periodic Compounding** (bunga majemuk berkala), **Continuous Compounding** ($FV = PV \cdot e^{rT}$), Present Value & Future Value, serta **Discounting & Effective Interest Rate** ($i_{eff} = (1 + r/m)^m - 1$ atau $e^r - 1$).
- **Anuitas:** **Ordinary Annuity** (anuitas biasa akhir periode), **Annuity Due** (anuitas di muka awal periode), PV & FV Anuitas, dan **Perpetuity** (anuitas tak hingga $PV = PMT / r$).
- **Amortisasi (*Amortization Schedule*):** Bedakan **Metode Garis Lurus (*Straight Line Method*)** vs **Metode Bunga Efektif (*Effective Interest Method*)**, hitung *Periodic Payments*, **Interpolasi Linier** untuk mencari suku bunga/periode dalam amortisasi, dan pastikan tabel amortisasi berujung **Saldo Akhir = 0**.

### 2. Instrumen Derivatif, Option Pricing, & Project Evaluation
- **Forward & Futures Contract:** Penentuan harga forward ($F_0 = S_0 e^{rT}$ atau $S_0(1+r)^T$ dengan penyesuaian dividen/biaya simpan), *mark-to-market* harian Futures, dan *hedging*.
- **Options Contract (Call & Put):** Payoff & Profit/Loss (*Long/Short Call & Put*), titik impas, dan **Put-Call Parity Theorem** ($C + K e^{-rT} = P + S_0$).
- **Pricing of Options (2 Metode Wajib):**
  1. **Binomial Tree (1-Step & Multi-Step):** Faktor naik $u$, turun $d = 1/u$, probabilitas *risk-neutral* $p = \frac{e^{r\Delta t} - d}{u - d}$, lalu *backward induction* ke $t = 0$.
  2. **The Black-Scholes Option Pricing Model:** Hitung $d_1 = \frac{\ln(S_0/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}$, $d_2 = d_1 - \sigma\sqrt{T}$, harga Call $C = S_0 N(d_1) - K e^{-rT} N(d_2)$ dan Put $P = K e^{-rT} N(-d_2) - S_0 N(-d_1)$.
- **Project Evaluation:** Hitung & interpretasikan **NPV**, **Profitability Index (PI)**, **Payback Period (PP)**, **Internal Rate of Return (IRR)**, dan **Average Rate of Return (ARR)**.

---

## Bagian B — Manajemen Keuangan (`VS231424`)

- **Dasar & Laporan Keuangan:** Tujuan manajemen keuangan, bentuk organisasi bisnis, konflik keagenan, serta analisis **Neraca, Laporan Laba Rugi, dan Arus Kas** — bedakan karakteristik struktur laporan **perusahaan sektor keuangan (perbankan)** vs **non-keuangan (manufaktur/dagang)**.
- **5 Kelompok Rasio Keuangan (Wajib Bandingkan Lintas Tahun / Industri):**
  1. **Likuiditas** (Current Ratio, Quick Ratio, Cash Ratio)
  2. **Profitabilitas** (GPM, OPM, NPM, ROA, ROE)
  3. **Solvabilitas / Leverage** (DAR, DER, TIE / Interest Coverage)
  4. **Aktivitas** (TATO, Inventory Turnover, Receivable Turnover)
  5. **Nilai Pasar** (EPS, PER, PBV, Dividend Yield).
- **Valuasi Obligasi & Sekuritas:** Valuasi obligasi (harga kupon, Current Yield, YTM, *par/premium/discount*) dan valuasi saham (*Dividend Discount Model / Gordon Growth* $P_0 = \frac{D_1}{k_s - g}$).
- **Nilai Aktiva Bersih (NAB) Reksa Dana (CPMK 5 RPS!):** Hitung **NAB per Unit Penyertaan** ($\text{NAB/UP} = \frac{\text{Total Aset Portofolio} - \text{Total Kewajiban/Biaya}}{\text{Jumlah Unit Penyertaan}}$) dan analisis **dampak perubahan harga instrumen keuangan** (saham/obligasi/pasar uang) terhadap perubahan NAB reksa dana.
- **Penganggaran Modal (*Capital Budgeting*):** Analisis risiko, pengembalian, NPV, Payback Period, dan kelayakan proyek investasi perusahaan.

---

## Bagian C — Manajemen Investasi & Portofolio (`VS231532` / `MIP`)

### 1. Instrumen, Analisis Fundamental, & Analisis Teknikal
- **Instrumen Pasar Modal:** Saham, obligasi, reksa dana, serta mekanisme **Right Issue, Dividen, dan Warrant**.
- **Analisis Fundamental (Top-Down — 3 Tahap):** (1) **Fundamental Makro** (PDB, inflasi, suku bunga, kurs), (2) **Fundamental Sektoral** (siklus & prospek industri), dan (3) **Fundamental Perusahaan** (rasio keuangan, pertumbuhan laba, valuasi intrinsik).
- **Analisis Teknikal:** Identifikasi pola & tren harga (*uptrend, downtrend, sideways*, support/resistance) serta sinyal keputusan trading memakai **Moving Average (SMA/EMA)** dan **MACD (*Moving Average Convergence Divergence* — garis MACD, Signal Line, Histogram)**.

### 2. Portofolio Markowitz, CAPM, APT, & Evaluasi Kinerja Portofolio
- **Return & Risiko:** *Simple Return* atau *Log Return* konsisten (annualisasi bila harian: $\mu \times 252$, $\sigma \times \sqrt{252}$); susun vektor $\mathbf{E(R)}$ dan **Matriks Varians-Kovarians ($\mathbf{\Sigma}$)**.
- **Model Markowitz:** $E(R_p) = \mathbf{w}^T \mathbf{E(R)}$, $\sigma_p = \sqrt{\mathbf{w}^T \mathbf{\Sigma} \mathbf{w}}$; optimasi bobot ($\sum w_i = 1$, nyatakan apakah $w_i \ge 0$ *no short-selling*) untuk **Global Minimum Variance (GMVP)** & **Tangency / Max Sharpe Ratio** + plot **Efficient Frontier**.
- **Model CAPM:** Ekuilibrium pasar modal, *Risk-Free Rate ($R_f$)* (mis. SUN 10Y / BI Rate), *Market Return ($R_m$)* (IHSG/IDX), bedakan **CML (*Capital Market Line* — risiko total $\sigma$)** vs **SML (*Security Market Line* — risiko sistematis $\beta$)**, estimasi $(R_i - R_f) = \alpha_i + \beta_i(R_m - R_f) + \varepsilon_i$, dan penilaian saham *undervalued/overvalued*.
- **Model APT (*Arbitrage Pricing Theory*):** Konsep **Announcement, Surprise, & Expected Return**, *Law of One Price* (bebas arbitrase), model faktor makro/komoditas $R_i = \alpha_i + \sum \beta_{ik} F_k + \varepsilon_i$, serta perbedaan konseptual APT vs CAPM.
- **Evaluasi Kinerja Portofolio & Volatilitas:** Hitung **Sharpe Ratio**, **Treynor Ratio**, dan **Jensen's Alpha ($\alpha$)**; gunakan **ARIMA–ARCH/GARCH** jika terdapat *volatility clustering*.
- *Tooling:* Excel (formula matriks `MMULT`, `TRANSPOSE`, Solver — zero hardcode), Python (`pandas`, `numpy`, `scipy.optimize`, `statsmodels`, `arch`), R (`PerformanceAnalytics`, `PortfolioAnalytics`, `rugarch`).
