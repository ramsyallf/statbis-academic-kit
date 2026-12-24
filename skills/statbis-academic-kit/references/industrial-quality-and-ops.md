# Pengendalian Kualitas (PKS), Produktivitas (TPP), PTSI, & Rantai Pasok

Referensi mata kuliah statistika industri, operasional, dan manufaktur/jasa Program Studi D4 Statistika Bisnis ITS (**Pengendalian Kualitas Statistika / `PKS`**, **Teknik Pengukuran Produktivitas / `TPP`**, **Pengantar Teknik Sistem Industri / `PTSI`**, dan **Manajemen Rantai Pasok / `Rantai Pasok`**).

---

## Bagian A — Pengendalian Kualitas Statistika (`PKS`)
*Acuan utama: Douglas C. Montgomery — Introduction to Statistical Quality Control.*

### 1. Seven Basic Quality Control Tools (7 QC Tools)
Terapkan secara terpadu untuk pemecahan masalah mutu:
1. **Check Sheet** (lembar pengumpulan data cacat terstruktur)
2. **Histogram** (pola sebaran & perbandingan terhadap USL/LSL)
3. **Pareto Chart** (prinsip 80/20 untuk memprioritaskan jenis cacat dominan — wajib tampilkan batang frekuensi + garis persentase kumulatif)
4. **Cause-and-Effect Diagram / Fishbone (Ishikawa)** (5M+1E: *Man, Machine, Material, Method, Measurement, Environment*)
5. **Scatter Diagram** (korelasi variabel proses vs cacat)
6. **Stratification** (pemilahan data per shift, mesin, operator, atau lini)
7. **Control Chart (Peta Kendali)** (pemantauan stabilitas proses dari waktu ke waktu).

### 2. Pemilihan & Analisis Peta Kendali (Variabel & Atribut)
Pilih peta kendali secara tepat sesuai tipe data dan ukuran subgrup $n$:
- **Peta Kendali Variabel (data kontinu terukur):**
  - **$\bar{X}$-R Chart:** ukuran subgrup konstan kecil ($2 \le n \le 10$, gunakan konstanta $A_2, D_3, D_4$).
  - **$\bar{X}$-S Chart:** ukuran subgrup besar ($n > 10$, gunakan konstanta $A_3, B_3, B_4$) atau subgrup bervariasi.
  - **I-MR (Individuals & Moving Range):** data observasi tunggal ($n = 1$, gunakan $d_2 = 1.128, D_4 = 3.267$).
  - *Urutan Evaluasi Wajib:* Cek peta variabilitas (**R / S / MR**) terlebih dahulu! Jika peta variabilitas belum terkendali (*out-of-control*), batas kendali peta $\bar{X}$ / I belum sah diinterpretasikan.
- **Peta Kendali Atribut (data diskrit / cacat):**
  - **Peta $p$** (proporsi unit cacat, $n$ konstan atau bervariasi — batas kendali bertangga bila $n_i$ berbeda) & **Peta $np$** (jumlah unit cacat, wajib $n$ konstan) → distribusi **Binomial**.
  - **Peta $c$** (jumlah ketidaksesuaian per unit inspeksi konstan) & **Peta $u$** (jumlah ketidaksesuaian per unit, ukuran sampel bervariasi) → distribusi **Poisson**.
- **Deteksi *Out-of-Control* & Revisi Batas Kendali:**
  - Identifikasi titik di luar UCL/LCL serta pola non-acak (Western Electric / Nelson rules: 7–8 titik berurutan di satu sisi CL, tren naik/turun 6 titik berturut-turut).
  - Bila ditemukan penyebab khusus (*assignable cause*), buang subgrup tersebut, hitung ulang CL/UCL/LCL (**Fase I → revisi batas kendali**) hingga proses terkendali secara statistik sebelum masuk ke **Analisis Kapabilitas Proses**.

### 3. Analisis Kapabilitas Proses (AnKapro)
**Prasyarat Wajib:** Proses harus sudah **terkendali secara statistik** dan (untuk data variabel) **berdistribusi normal**.
- **Data Variabel:**
  - $C_p = \frac{\text{USL} - \text{LSL}}{6\hat{\sigma}}$ (potensi kapabilitas bila terpusat) dan $C_{pk} = \min\left(\frac{\text{USL} - \bar{\bar{X}}}{3\hat{\sigma}},\; \frac{\bar{\bar{X}} - \text{LSL}}{3\hat{\sigma}}\right)$ (kapabilitas aktual dengan memperhitungkan pergeseran rata-rata).
  - **Kasus Non-Centering ($C_{pm}$ / Taguchi):** Gunakan saat target $T \ne \frac{\text{USL}+\text{LSL}}{2}$ atau nilai tengah bergeser signifikan dari target $T$: $C_{pm} = \frac{\text{USL} - \text{LSL}}{6\sqrt{\hat{\sigma}^2 + (\bar{\bar{X}} - T)^2}}$.
  - Bedakan **$C_p/C_{pk}$** (variasi jangka pendek / *within-subgroup* $\hat{\sigma} = \bar{R}/d_2$) vs **$P_p/P_{pk}$** (variasi keseluruhan / *overall* $s$).
  - Interpretasi standar: $C_{pk} \ge 1.33$ (kapabel/sangat baik), $1.00 \le C_{pk} < 1.33$ (cukup/perlu pengawasan ketat), $C_{pk} < 1.00$ (tidak kapabel, banyak produk di luar spesifikasi).
- **Data Atribut (AnKapro Binomial & Poisson):** Hitung rata-rata proporsi cacat $\bar{p}$ (atau $\bar{u}$), konversi ke **PPM / DPMO** dan **Process Sigma ($Z_{bench}$)** beserta selang kepercayaannya.
- *Tooling:* Minitab (`.mpx`), R (`qcc`), Python, Excel (rumus peta kendali + tabel konstanta $A_2, D_3, D_4, d_2$).

---

## Bagian B — Teknik Pengukuran Produktivitas (`TPP`)

### 1. Konsep & Pengukuran Produktivitas
- Bedakan tegas **Produktivitas** ($\frac{\text{Output}}{\text{Input}}$), **Efektivitas** (pencapaian target output), dan **Efisiensi** (pemanfaatan sumber daya/input).
- Hitung **Produktivitas Parsial** (tenaga kerja, material, energi, modal) dan **Produktivitas Total (Total Factor Productivity)**, serta produktivitas **Regional / Sektor** (mis. PDRB per tenaga kerja).

### 2. Objectives Matrix (OMAX)
Susun matriks OMAX secara lengkap dan transparan (wajib berbasis rumus di Excel):
1. Tentukan **Kriteria / Rasio Produktivitas** (mis. output/jam kerja, efisiensi bahan baku, persentase produk baik) beserta satuannya.
2. Masukkan **Performance Aktual** periode pengukuran.
3. Susun skala **Skor 0 sampai 10**:
   - **Level 3** = kondisi awal / *baseline* historis.
   - **Level 0** = kondisi terburuk historis.
   - **Level 10** = target ideal / terbaik yang ingin dicapai.
   - Interpolasi linier antar level (0–3 dan 3–10) secara konsisten.
4. Tetapkan **Bobot (*Weight*)** tiap kriteria (total bobot = `100%`), hitung **Value = Skor × Bobot**, lalu jumlahkan menjadi **Current Performance Indicator (PI)**.
5. Hitung **Indeks Perubahan Produktivitas** terhadap periode dasar ($IP = \frac{PI_{\text{skrg}} - PI_{\text{awal}}}{PI_{\text{awal}}} \times 100\%$) dan beri rekomendasi perbaikan terfokus pada kriteria berskor rendah namun berbobot besar.

### 3. Work Sampling, Pendekatan Regresi, & Produktivitas Individu
- **Work Sampling & Regresi:** Tentukan proporsi waktu produktif vs non-produktif (cek kecukupan jumlah pengamatan $N'$ & peta kendali $p$ untuk keseragaman data), dan gunakan regresi untuk memodelkan pengaruh faktor input terhadap produktivitas.
- **Produktivitas Individu:** Bedakan metode **Kuantitatif** (unit output/jam, waktu standar, *rating factor*, *allowance*) vs **Kualitatif** (skala penilaian kompetensi, disiplin, kualitas layanan berbasis survei/rubrik).

---

## Bagian C — PTSI & Manajemen Rantai Pasok (`Rantai Pasok`)
*Acuan utama: Sunil Chopra & Peter Meindl — Supply Chain Management; Jay Heizer & Barry Render — Operations Management.*

### 1. Fondasi Sistem Industri (`PTSI`)
- **Studi Waktu & Ergonomi:** Perhitungan *Waktu Siklus*, *Waktu Normal* ($W_n = W_s \times p$), dan *Waktu Baku* ($W_b = W_n \times (1 + \text{allowance})$ atau $W_n / (1 - \text{allowance})$).
- **Manajemen Persediaan Permintaan Independen:** **EOQ** ($Q^* = \sqrt{\frac{2DS}{H}}$), jumlah pemesanan/tahun, **Reorder Point (ROP)** $= d \times L$ (+ *Safety Stock* $= z \cdot \sigma_d \sqrt{L}$ bila permintaan stokastik), serta model *Quantity Discount*.
- **Strategi Lokasi & Transportasi:** *Factor Rating Method*, *Center of Gravity*, *Break-Even Location*, dan optimasi biaya transportasi (NWC, Least Cost, VAM, Stepping Stone / Excel Solver).

### 2. Aggregate Planning & MRP (`Rantai Pasok`)
- **Aggregate Planning:** Bandingkan strategi **Chase Strategy** (sesuaikan tenaga kerja/kapasitas dengan permintaan), **Level Strategy** (produksi konstan, serap fluktuasi via inventori/backorder), dan **Mixed Strategy** (lembur/subkontrak) — sajikan tabel perbandingan total biaya (biaya reguler, lembur, hire/layoff, simpan, stockout, subkontrak) berbasis rumus Excel.
- **Material Requirements Planning (MRP):**
  - Wajib awali dengan **Bill of Materials (BOM)** (pohon struktur produk + *low-level coding*) dan **Master Production Schedule (MPS)**.
  - Susun tabel MRP rapi untuk setiap komponen (Level 0 → Level 1 → Level 2):
    - **GR** (*Gross Requirements*), **SR** (*Scheduled Receipts*), **POH** (*Projected on Hand*), **NR** (*Net Requirements*), **PORec** (*Planned Order Receipts*), dan **PORel** (*Planned Order Releases* — digeser mundur sebesar *Lead Time*).
  - Terapkan metode *Lot Sizing* sesuai soal (**Lot-for-Lot / L4L**, **FOQ**, **EOQ**, atau **POQ**) dan hitung total biaya pesan + biaya simpan.
- **KPI Supply Chain & Laporan Kuliah Lapangan:** Evaluasi kinerja rantai pasok memakai KPI terukur (**OTIF**, *Order Fill Rate*, *Inventory Turnover*, *Days of Supply*, *Cash-to-Cash Cycle Time*, *Bullwhip Effect*), dan hubungkan temuan observasi lapangan dengan teori SCM Chopra & Meindl.
- *Tooling:* Excel (formula-driven & Solver), Python (`scipy.optimize`/`pulp`), Minitab.
