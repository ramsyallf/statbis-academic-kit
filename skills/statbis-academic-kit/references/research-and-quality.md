# Metode Riset Sosial & Bisnis + Manajemen Mutu

Selaras penuh dengan RPS resmi Statistika Bisnis ITS: **Metode Riset Sosial dan Bisnis (`VS231638`)** (*Adams et al., Malhotra, Cooper & Schindler, Bryman*) dan **Manajemen Mutu (`VS231745`)** (*Tukiran, SNI ISO 9001:2015, Vincent Gaspersz, Takashi Osada*).

---

## Bagian A — Metode Riset Sosial & Bisnis (`VS231638`)

### 1. Formulasi Riset, Etika, & Definisi Operasional Variabel
- **Etika Riset:** Sertakan *informed consent* di awal kuesioner, jaminan kerahasiaan/anonimitas responden, kejujuran data (anti-fabrikasi), dan sitasi bebas plagiarisme.
- **Proposal Riset:** Latar belakang masalah sosial/bisnis (berbasis fenomena & data awal), rumusan masalah, tujuan, manfaat, tinjauan pustaka/hipotesis, dan metodologi.
- **Tabel Definisi Operasional Variabel (Wajib Rapi):**
  `| Variabel | Definisi Operasional | Dimensi / Indikator | Skala Pengukuran | Nomor Item Kuesioner |`
  - Pastikan skala pengukuran tepat (*Nominal, Ordinal/Likert, Interval, Rasio*) karena menentukan uji statistik yang sah.

### 2. Perancangan Kuesioner & Desain Sampling
- **Kuesioner:** Urutkan dari pertanyaan *screening* → profil demografi → item variabel inti (Skala Likert 1–5 atau 1–4 konsisten, hindari pertanyaan ganda/*double-barreled* atau mengarahkan/*leading*); uji keterbacaan (*pilot test* minimal 30 responden).
- **Sampling:** Definisikan populasi target, kerangka sampel, teknik sampling (Probabilitas: SRS/Stratified/Cluster vs Non-Probabilitas: Purposive/Convenience/Snowball) beserta justifikasinya, dan hitung ukuran sampel minimum (Slovin, Cochran, Lemeshow, atau rule-of-thumb Hair et al. untuk multivariat/SEM).

### 3. Pengolahan, Validasi Data Survei, & Pelaporan
- **Entry, Cleaning & Validasi:** Cek *missing data*, respons *straight-lining* (pola jawaban identik semua), dan outlier.
- **Uji Instrumen (Wajib untuk Kuesioner Skala):**
  - **Uji Validitas:** Korelasi Item-Total ($r_{hitung} > r_{tabel}$) atau *Convergent/Discriminant Validity* (Outer Loading $\ge 0.70$, AVE $\ge 0.50$, HTMT $< 0.90$ bila memakai SEM-PLS).
  - **Uji Reliabilitas:** **Cronbach's Alpha $\ge 0.70$** (dan Composite Reliability $\ge 0.70$ pada SEM-PLS).
- **Pengolahan Statistik Sesuai RPS:** Statistika Deskriptif (profil responden & distribusi skor), Analisis Regresi, Analisis Multivariat (termasuk SEM-PLS via SmartPLS / R `seminr` / `lavaan`), dan/atau Analisis Data Kualitatif (transkrip wawancara, coding tematik, triangulasi).
- **Deliverable Akhir:** (1) Laporan Penelitian lengkap, (2) Makalah Penelitian format artikel ilmiah ringkas, dan (3) Slide Presentasi Oral siap Q&A.

---

## Bagian B — Manajemen Mutu (`VS231745`)
*Fokus utama RPS: 5R/Kaizen/Genba, Paket Dokumen ISO 9001:2015 (Klausa 4–10), Six Sigma DMAIC, & Lean Six Sigma (7 Waste).*

### 1. Fondasi Mutu: 5R, Kaizen, & Genba (10%)
- Bedakan tegas: **QC** (inspeksi/deteksi cacat produk), **QA** (pencegahan lewat jaminan proses), dan **SMM / Sistem Manajemen Mutu** (tata kelola menyeluruh).
- **5R / 5S:** **Ringkas** (*Seiri*), **Rapi** (*Seiton*), **Resik** (*Seiso*), **Rawat** (*Seiketsu*), **Rajin** (*Shitsuke*) — lengkapi dengan rencana audit 5R & foto/skenario Before–After.
- **Kaizen** (perbaikan berkelanjutan bertahap melibatkan seluruh personel) & **Genba** (turun langsung ke lokasi kerja nyata untuk melihat fakta, bukan asumsi di meja).

### 2. Prinsip & Paket Dokumentasi ISO 9001:2015 (40% Bobot RPS!)
- Selalu rujuk **7 Prinsip Manajemen Mutu ISO 9001:2015**: (1) Fokus pada Pelanggan, (2) Kepemimpinan, (3) Keterlibatan Orang, (4) Pendekatan Proses, (5) Peningkatan, (6) Pengambilan Keputusan Berbasis Bukti, (7) Manajemen Relasi — terintegrasi dalam siklus **PDCA (*Plan–Do–Check–Act*)**.
- **Checklist Dokumen ISO 9001:2015 yang Sering Jadi Tugas Praktikum:**
  1. **Pendekatan Proses:** **Diagram SIPOC** (*Supplier – Input – Process – Output – Customer*), **Process Flow** (flowchart lintas fungsi/swimlane), dan **Business Process Map** (peta interaksi proses inti, manajemen, & pendukung).
  2. **Klausa 4 (Konteks Organisasi):** Analisis **SWOT** (Isu Internal & Eksternal), Matriks Kebutuhan & Harapan Pihak Terkait (*Interested Parties*), dan Pernyataan Ruang Lingkup SMM.
  3. **Klausa 5–6 (Kepemimpinan & Perencanaan):** Kebijakan Mutu, Struktur/Tanggung Jawab, **Register Analisa Risiko & Peluang** (*Risk-Based Thinking*: Risiko, Dampak, Kemungkinan, Tingkat Risiko, Rencana Mitigasi, PIC), serta **Sasaran Mutu (SMART)** + Program Pencapaian & Rencana Perubahan.
  4. **Klausa 7–8 (Dukungan & Operasi):** Matriks Kompetensi SDM, Rencana Komunikasi, **Manual Mutu**, **Prosedur / Instruksi Kerja (IK)** lengkap dengan kode dokumen & kontrol revisi, serta **Quality Plan / Control Plan** (tahap proses, karakteristik mutu, spesifikasi, metode cek, frekuensi, rencana reaksi).
  5. **Klausa 9–10 (Evaluasi & Peningkatan):** Checklist Audit Internal ISO 9001:2015, Agenda Tinjauan Manajemen, dan Formulir Ketidaksesuaian & Tindakan Korektif (NC/CAR).

### 3. Six Sigma — DMAIC (25%)
Susun pemecahan masalah berbasis proyek secara runtut:
- **Define:** Project Charter, *Voice of Customer (VOC)* → **CTQ (*Critical to Quality*)**, dan SIPOC.
- **Measure:** Rencana pengumpulan data, baseline kinerja: **DPU, DPO, DPMO**, konversi ke **Sigma Level**, dan kapabilitas proses ($C_p, C_{pk}$).
- **Analyze:** Identifikasi akar penyebab dominan dengan **Pareto Chart**, **Fishbone (Ishikawa)**, **5 Whys**, dan validasi statistik (uji hipotesis/ANOVA/regresi) agar akar masalah terbukti berbasis data.
- **Improve:** Alternatif solusi perbaikan, prioritas risiko dengan **FMEA** ($\text{RPN} = \text{Severity} \times \text{Occurrence} \times \text{Detection}$), dan hasil uji coba (*pilot*) + bukti kenaikan Sigma Level / penurunan cacat.
- **Control:** **Control Plan**, standardisasi SOP/IK, dan pemantauan berkelanjutan (peta kendali) agar perbaikan bertahan.

### 4. Lean Six Sigma — Eliminasi 7 Waste (25%)
Identifikasi dan selesaikan minimal **6 dari 7 Waste (*TIMWOOD*)** pada proses manufaktur maupun jasa:
1. **Transportation** (pemindahan barang/dokumen tidak perlu)
2. **Inventory** (penumpukan stok/WIP/berkas antrean berlebih)
3. **Motion** (gerakan pekerja mencari alat/bolak-balik tidak ergonomis)
4. **Waiting** (waktu tunggu persetujuan, mesin, antrean pelanggan)
5. **Overproduction** (memproduksi lebih banyak/lebih cepat dari permintaan)
6. **Overprocessing** (tahap kerja/verifikasi berulang yang tidak menambah nilai pelanggan)
7. **Defects** (produk cacat, kesalahan data, *rework*, keluhan berulang)

Sajikan matriks: `Jenis Waste | Bukti di Genba / Data | Dampak (Waktu/Biaya/Mutu) | Akar Penyebab | Usulan Perbaikan Lean | Target Penurunan`.
