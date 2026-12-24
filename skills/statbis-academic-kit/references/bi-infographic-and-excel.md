# Excel Formula-Driven, BI Dashboards, Spasial, & Infografis A3

Referensi khusus untuk deliverable visual, spreadsheet, dan aplikasi analitik yang berulang lintas semester (`EVD`, `PDK`, `Peramalan`, `Manajemen Porto`, `Multivar`, `Rantai Pasok`, `Proyek Analitik`).

## 1. Excel Formula-Driven Standard (`.xlsx` / `.xlsm`)
- **Wajib Berbasis Rumus Live:** Semua perhitungan statistik/keuangan (`AVERAGE`, `STDEV.S`, `CORREL`, `SUMPRODUCT`, `MMULT`, `LINEST`, `SLOPE`, `INTERCEPT`, `NPV`, `IRR`, dll.) wajib **terhubung ke cell data sumber** — jangan pernah menempel angka hasil hitung manual (*hardcoded static numbers*).
- **Struktur Sheet Rapi (Siap Diperiksa Dosen):**
  - Pisahkan sheet secara jelas: `Data_Mentah` (sumber + URL/tahun) → `Perhitungan` (langkah perantara transparan + satuan jelas) → `Ringkasan_Interpretasi` (tabel KPI + grafik + narasi kesimpulan).
  - Format angka konsisten (pemisah ribuan, desimal seragam, format mata uang/persen jelas), freeze header, auto-fit kolom agar tidak muncul `###`.
- **Audit Formula Wajib Sebelum Selesai:**
  - Re-import / inspeksi workbook hasil generate menggunakan Python (`openpyxl` / LibreOffice recalc jika tersedia) dan pastikan **0 kemunculan error**: `#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A`, `#NUM!`, `#NULL!`, `#SPILL!`, `#CALC!`.
  - Verifikasi bahwa file output benar-benar tertulis di path tujuan akhir yang diminta user.

## 2. Tableau & Power BI Dashboards
- **Tableau Public (`.twb` / `.twbx`) — Aturan Anti-Frown Error:**
  - Tableau Public **wajib memakai Extract (`.hyper`)**, bukan Live Connection (jika dibuka dengan Live Connection akan error *"Workbooks saved to Tableau Public must use extracts"*).
  - Saat memodifikasi XML `.twb` atau membungkus ulang `.twbx`: **dilarang mengarang tag, atribut, atau nilai enum XML Tableau dari nol** — wajib kloning pola struktur dan nilai atribut valid dari workbook sumber pada versi Tableau yang sama agar tidak memicu error DTD/skema (`D2E8DA72`). Jaga referensi path relatif (`Data/...`) dan nama kolom persis sama dengan sumber data, lalu uji sintaks XML sebelum menyerahkan file.
  - **Anti KPI `####`:** Periksa lebar container/kartu KPI dan gunakan format angka ringkas (`K`, `M`, `%`) agar nilai KPI tidak terpotong menjadi `####` saat dirender di desktop maupun Tableau Public.
- **Power BI (`.pbix` / `.pbip`):**
  - Pisahkan tabel fakta dan tabel dimensi (*Star Schema*), buat *DAX Measures* terpisah dari kolom kalkulasi agar filter slicer konsisten, dan pastikan tipe data tanggal/geografis sudah dikategorikan benar.

## 3. RShiny, Leaflet, & GeoDa
- **RShiny + Leaflet (`.R` / `.Rmd`):**
  - Pisahkan struktur `ui` dan `server` dengan rapi, sediakan daftar `library(...)` lengkap di bagian atas file, gunakan path relatif dataset (hindari hardcode path drive lokal tanpa fallback).
  - **Anti `API KEY REQUIRED`:** Wajib gunakan tile provider gratis tanpa API key (`providers$CartoDB.Positron`, `providers$CartoDB.DarkMatter`, atau `addTiles()` OpenStreetMap); dilarang memakai tile `Stamen.*`, `Stadia.*`, atau `Mapbox` tanpa API key valid.
  - **Revisi Kode Asdos:** Jika diminta merevisi kode R/Leaflet bawaan asdos, pertahankan struktur asli kode asdos dan laporkan secara ringkas bagian mana saja yang diubah.
  - Pastikan kolom latitude/longitude numerik valid, tidak ada `NA` pada koordinat sebelum `addMarkers`/`addCircleMarkers`/`addPolygons`, dan sertakan perintah cara menjalankan (`shiny::runApp(...)`) serta urutan langkah deployment bila diminta.
- **GeoDa & Analisis Spasial:**
  - Pastikan ID unik wilayah antara shapefile/GeoJSON dan tabel atribut 100% cocok (tidak ada perbedaan ejaan/spasi nama kab/kota) sebelum membangun matriks bobot spasial $W$ (Queen/Rook/KNN).

## 4. Web Infografis A3 & Laporan Web → Export PDF / PNG Penuh
- **Alur 2 Tahap (*Web-First → Export PDF After Approval*):** Rancang dan iterasi tampilan *web-native* yang rapi terlebih dahulu (tanpa memaksa frame A3 kaku selama tahap desain); audit whitespace kosong berlebih, konsistensi `font-family` di seluruh section, dan hindari pengulangan label matkul (mis. `PDK`/`Statbis`) di setiap judul/section. Baru lakukan export PDF A3 atau `1 section = 1 page` setelah desain web disetujui user.
- **Guardrail Media Budget (`25 MB`):** Kompres/resize aset gambar referensi/ilustrasi (format `WebP`/PNG optimal) dan hindari mengirim/membuka terlalu banyak screenshot resolusi penuh berulang dalam satu sesi panjang agar tidak memicu error `request inline media budget exceeded`.
- **Struktur & Identitas:** Susun layout terstruktur (mis. pembagian 5 zona untuk infografis tugas analisis) dengan identitas jelas (`<NAMA_LENGKAP> · NRP <NRP> · Statistika Bisnis ITS`), copywriting ringkas berbahasa Indonesia, dan `text-align: justify` untuk paragraf narasi panjang.
- **Responsivitas & Kebersihan Visual:** Cek desktop, tablet, dan mobile (bebas teks menumpuk, tabel terpotong, atau horizontal overflow); hilangkan badge/label meta mubazir (`Slide X/XX`, dll.).
- **Anti-Terpotong Saat Cetak / Export PDF:**
  - Atur `@media print` secara eksplisit: `@page { size: A3 portrait; margin: 10mm; }` (atau `A3 landscape` / `A4` sesuai permintaan), `-webkit-print-color-adjust: exact; print-color-adjust: exact;`.
  - Terapkan `break-inside: avoid; page-break-inside: avoid;` pada setiap kartu/grafik/zona, dan pastikan container utama tidak memakai `overflow: hidden` atau `height: 100vh` saat dicetak agar **seluruh bagian (termasuk hasil/tabel di bawah) tercetak 100% penuh tanpa terpotong**.
