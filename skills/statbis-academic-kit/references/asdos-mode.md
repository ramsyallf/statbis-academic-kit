# Mode Asisten Dosen (Asdos) — WebPro, MBD, & Praktikum

Gunakan referensi ini ketika mengerjakan materi praktikum, template codebase mahasiswa, soal tugas, atau rekap nilai sebagai **Asisten Dosen** (seperti `Asdos/WebPro` dan `Asdos/MBD`).

## 1. Strict Edit Scope (Krusial untuk Template Codebase)
- Saat diminta merapikan tampilan/UI proyek contoh ajar (mis. proyek web dinamis PHP `roybe`):
  - **Modifikasi hanya file/layer yang diizinkan** (mis. `style.css` saja bila diminta CSS-only).
  - **Pertahankan 100% struktur folder, nama file, routing, skema tabel, dan logika backend** agar tetap selaras dengan modul praktikum mahasiswa.
  - Jaga kode tetap sederhana, mudah dibaca pemula, dan bebas over-engineering (hindari memperkenalkan framework/build tool kompleks jika proyeknya native HTML/CSS/JS/PHP).
  - Ganti favicon default XAMPP dengan ikon yang relevan dengan tema proyek contoh.

## 2. Materi & Skrip Database (`MBD` / SQL / PostgreSQL / MySQL)
- **Kompatibilitas Format Pengajar:** Ikuti format file yang diminta (mis. tulis langsung di `sql.txt` siap copy-paste ke phpMyAdmin/pgAdmin tanpa membuat file baru jika diminta demikian).
- **Urutan Reset Tabel Aman:** Setiap skrip recreate schema wajib memulai dengan:
  1. `DROP TABLE IF EXISTS` pada **child tables** (tabel yang memiliki *foreign key*) terlebih dahulu.
  2. Baru `DROP TABLE IF EXISTS` pada **parent tables** (tabel yang direferensikan).
- **Dataset & Soal Praktikum:** Pastikan seluruh relasi PK/FK konsisten di seluruh tabel Excel/SQL/Access (mis. `Pelanggan`, `Pesanan`, `DetailPesanan`, `Produk`, `Kategori`, `Supplier`, `Kurir`, `Pembayaran`, `Pengiriman`), serta uji setiap query kunci jawaban sebelum diberikan ke mahasiswa.

## 3. Modul, Rubrik, & Rekap Penilaian
- Susun modul praktikum berurutan: Tujuan → Prasyarat → Langkah Praktik (kode ringkas + penjelasan per blok) → Latihan Mandiri.
- Buat spreadsheet rekap nilai & keaktifan berbasis **rumus Excel dinamis** (bobot komponen terpisah di sel parameter, pembulatan/konversi nilai huruf otomatis, dan validasi nol error formula).
