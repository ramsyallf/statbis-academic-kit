# Manajemen Keuangan, Matematika Keuangan (MatKeu), & Manajemen Portofolio

Referensi mata kuliah rumpun keuangan, aktuaria/derivatif, dan investasi Program Studi D4 Statistika Bisnis ITS (**Manajemen Keuangan**, **Matematika Keuangan / `MatKeu`**, dan **Manajemen Investasi & Portofolio / `Manajemen Porto` / `MIP`**).

---

## Bagian A — Manajemen Keuangan & Matematika Keuangan (`MatKeu`)

### 1. Time Value of Money (TVM), Capital Budgeting, & Obligasi
- **TVM:** Perhitungan *Future Value (FV)*, *Present Value (PV)*, suku bunga nominal vs efektif ($i_{eff} = (1 + r/m)^m - 1$), **Anuitas Biasa** (*ordinary annuity*) vs **Anuitas Jatuh Tempo** (*annuity due*), perpetuitas, dan **Tabel Amortisasi Pinjaman** (kolom: Periode, Saldo Awal, Angsuran, Bunga, Pokok, Saldo Akhir = 0 di periode terakhir).
- **Capital Budgeting (Kelayakan Investasi):**
  - Hitung lengkap: **NPV** (terima bila $\text{NPV} > 0$), **IRR** (terima bila $\text{IRR} > \text{WACC}/\text{MARR}$), **Payback Period (PP)**, **Discounted Payback Period**, dan **Profitability Index (PI)**.
  - Saat membandingkan proyek *mutually exclusive*, utamakan **NPV** (jelaskan konflik NPV vs IRR bila terjadi perbedaan skala atau waktu arus kas).
- **Valuasi Obligasi (*Bond Basic*):** Harga obligasi ($P = \sum \frac{C}{(1+y)^t} + \frac{F}{(1+y)^n}$), **Current Yield**, **Yield to Maturity (YTM)**, posisi *at par / premium / discount*, serta Macaulay & Modified Duration.
- **Analisis Rasio Keuangan:** Likuiditas (Current/Quick Ratio), Solvabilitas (DER/DAR), Aktivitas (TATO/ITO), Profitabilitas (NPM, ROA, ROE), dan Rasio Pasar (PER, PBV, EPS).

### 2. Instrumen Derivatif & Option Pricing (`MatKeu`)
- **Forward & Futures Contract:** Penentuan harga forward tanpa/dengan dividen atau biaya simpan ($F_0 = S_0 e^{rT}$ atau $F_0 = S_0 (1+r)^T$), valuasi kontrak selama masa berlaku, *mark-to-market* harian (margin awal & *maintenance margin* pada Futures), serta strategi *hedging*.
- **Options (Call & Put — European vs American):**
  - Hitung **Payoff** & **Profit/Loss** untuk posisi *Long Call, Short Call, Long Put, Short Put* serta titik impas (*break-even point*) dan **Put-Call Parity** ($C + K e^{-rT} = P + S_0$).
  - **Binomial Tree Option Pricing (1-Step & Multi-Step):** Tentukan faktor naik $u$, faktor turun $d = 1/u$, probabilitas *risk-neutral* $p = \frac{e^{r\Delta t} - d}{u - d}$ (atau $\frac{(1+r) - d}{u - d}$ untuk diskrit), hitung nilai terminal di daun, lalu lakukan **backward induction** hingga $t = 0$ (untuk American Option, bandingkan nilai *continuation* vs *immediate exercise* di setiap simpul).

---

## Bagian B — Manajemen Investasi & Portofolio (`Manajemen Porto` / `MIP`)

### 1. Return, Risiko, & Teori Portofolio Markowitz
- **Return & Risiko Aset:** Gunakan *Simple Return* $R_t = \frac{P_t - P_{t-1}}{P_{t-1}}$ atau *Log Return* $r_t = \ln(P_t / P_{t-1})$ secara konsisten (lakukan tahunanisasi/annualization bila perlu: $\mu_{ann} = \mu_{daily} \times 252$, $\sigma_{ann} = \sigma_{daily} \times \sqrt{252}$).
- **Portofolio Markowitz:**
  - Susun vektor *expected return* $\mathbf{E(R)}$ dan **Matriks Varians-Kovarians ($\mathbf{\Sigma}$)**.
  - Return portofolio: $E(R_p) = \mathbf{w}^T \mathbf{E(R)}$; Risiko portofolio: $\sigma_p = \sqrt{\mathbf{w}^T \mathbf{\Sigma} \mathbf{w}}$.
  - Optimasi bobot (Excel Solver / `MMULT` / Python `scipy.optimize` / R `quadprog`) dengan kendala $\sum w_i = 1$ (nyatakan tegas apakah $w_i \ge 0$ *no short-selling* atau bebas):
    1. **Global Minimum Variance Portfolio (GMVP)** — meminimumkan $\sigma_p$.
    2. **Tangency / Max Sharpe Ratio Portfolio** — memaksimumkan $\text{Sharpe} = \frac{E(R_p) - R_f}{\sigma_p}$.
  - Plot **Efficient Frontier** lengkap dengan posisi aset individual, GMVP, dan Max Sharpe.

### 2. Model Keseimbangan: CAPM, APT, & Volatilitas
- **CAPM (Capital Asset Pricing Model):**
  - Tentukan **Risk-Free Rate ($R_f$)** sesuai periode data (mis. BI Rate / Imbal Hasil SUN 10 Tahun / US Treasury) dan **Market Return ($R_m$)** (mis. IHSG / IDXENERGY / S&P 500).
  - Estimasi regresi *excess return*: $(R_i - R_f) = \alpha_i + \beta_i (R_m - R_f) + \varepsilon_i$.
  - Interpretasikan **$\beta_i$** (risiko sistematis: $\beta > 1$ agresif, $\beta < 1$ defensif), **Jensen's Alpha ($\alpha_i$)**, serta plot **Security Market Line (SML)** untuk menilai apakah saham *undervalued* (di atas SML) atau *overvalued* (di bawah SML).
- **APT (Arbitrage Pricing Theory):**
  - Model regresi multi-faktor: $R_i = \alpha_i + \beta_{i1} F_1 + \beta_{i2} F_2 + \dots + \beta_{ik} F_k + \varepsilon_i$ menggunakan faktor makro/komoditas (mis. inflasi, suku bunga, kurs USD/IDR, harga batu bara Newcastle / minyak mentah) — pastikan cek stasioneritas/differencing faktor makro & asumsi klasik regresi!
- **Pemodelan Volatilitas Return:** Terapkan **ARIMA–ARCH/GARCH** bila ditemukan *volatility clustering* pada return saham/indeks.
- *Tooling:* Excel (formula matriks `MMULT`, `TRANSPOSE`, Solver — zero hardcode), Python (`pandas`, `numpy`, `scipy.optimize`, `statsmodels`, `arch`), R (`PerformanceAnalytics`, `PortfolioAnalytics`, `rugarch`).
