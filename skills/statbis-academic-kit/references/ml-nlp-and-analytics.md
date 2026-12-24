# Data Tidak Terstruktur (NLP), Pembelajaran Mesin, & Proyek Analitik

Selaras penuh dengan RPS resmi Statistika Bisnis ITS: **Metode Data Tidak Terstruktur (`VS231635`)**, **Pembelajaran Mesin (`VS231742`)**, dan **Proyek Analitik (`VS231636`)**.

---

## Bagian A — Metode Data Tidak Terstruktur / Text Analytics (`VS231635`)
*Acuan RPS: Dipanjan Sarkar — Text Analytics with Python (APress) & Steven Struhl.*

### 1. Pipeline Pengumpulan & Pre-processing Teks (Wajib Berurutan)
1. **Pengumpulan Data:** Jelaskan sumber data teks (media sosial Twitter/X, Facebook, ulasan e-commerce/Play Store, berita), jumlah dokumen mentah, periode pengambilan, dan kepatuhan privasi/scraping.
2. **Pre-processing Teks (Dokumentasikan Contoh Before → After per Tahap):**
   - **Parsing & Cleaning:** hapus HTML tag, URL, mention (`@user`), RT, simbol/emoji non-relevan (kecuali sentimen berbasis emoji), angka, dan whitespace berlebih.
   - **Case-folding & Lexical Normalization:** ubah ke huruf kecil dan normalisasi bahasa gaul/singkatan Bahasa Indonesia menggunakan kamus slang (mis. `gk/ga/tdk` → `tidak`, `bgt` → `banget`).
   - **Tokenization:** pecah teks menjadi token kata/n-gram.
   - **Stop-word Removal:** hapus kata umum (sesuaikan daftar stopword agar kata negasi seperti `tidak`, `bukan`, `kurang` **tidak terhapus** pada analisis sentimen!).
   - **Stemming / Lemmatization:** gunakan **`Sastrawi`** untuk teks Bahasa Indonesia atau `WordNetLemmatizer` / `SnowballStemmer` untuk teks Inggris.
   - **Indexing & Vectorization:** representasi numerik menggunakan **Bag of Words (CountVectorizer)**, **TF-IDF**, atau **Word Embeddings** (Word2Vec / FastText / IndoBERT).

### 2. Morphology, POS Tagging, & Named Entity Recognition (NER)
- Jelaskan konsep morfologi (kata dasar, imbuhan/afiksasi) sebelum menerapkan tagging.
- **POS Tagging:** beri label kelas kata (*Noun, Verb, Adjective, Adverb*, dll.) — gunakan `NLTK`/`spaCy` (Inggris) atau `stanza` / model POS Indonesia / `flair`.
- **Named Entity Recognition (NER):** ekstraksi entitas (`PERSON`, `ORG`, `LOC`, `PRODUCT`, `DATE`, `MONEY`) untuk ringkasan entitas dominan dalam korpus bisnis/berita.

### 3. Klasifikasi Teks, Klustering Teks, & Analisis Sentimen Media Sosial
- **Klasifikasi Teks (Supervised):** Naive Bayes (MultinomialNB), Linear SVM, Logistic Regression, Random Forest, atau IndoBERT — selalu split data **sebelum** `fit_transform` TF-IDF agar bebas *data leakage*.
- **Klustering Teks & Topic Modeling (Unsupervised):** K-Means (cosine/TF-IDF), Hierarchical Clustering, atau **LDA** — evaluasi dengan **Silhouette Score** / **Coherence Score** dan tampilkan *top keywords* + label interpretatif tiap kluster/topik.
- **Analisis Sentimen Media Sosial (Bobot 20% RPS):**
  - Bedakan pendekatan **Lexicon-based** (InSet Lexicon Indonesia / VADER) vs **Supervised ML**.
  - Wajib sajikan: distribusi proporsi sentimen (Positif / Netral / Negatif), **Confusion Matrix, Accuracy, Precision, Recall, Macro-F1**, *top n-grams*/word cloud per kelas sentimen, serta **insight bisnis konkret** bagi perusahaan.

---

## Bagian B — Pembelajaran Mesin (`VS231742`)
*Acuan RPS: Dr. Brodjol Sutijo — 40% bobot di Neural Network (BP & RBF) + 15% Deep Learning.*

### 1. Guardrails Eksperimen ML (Wajib di Setiap Tugas/Praktikum)
- **Zero Data Leakage:** Split `train / validation / test` (atau K-Fold / Stratified K-Fold CV) **terlebih dahulu**, lalu lakukan imputasi, scaling (`StandardScaler`/`MinMaxScaler`), encoding, dan resampling imbalance (`SMOTE`/`class_weight`) di dalam `Pipeline` hanya pada data latih.
- **Reproducibility:** Tetapkan seed tetap (`random_state=42` / `set.seed(42)`).
- **Metrik Sesuai Tujuan:**
  - *Estimasi / Regresi:* RMSE, MAE, MAPE, $R^2$ (bandingkan train vs test untuk cek overfitting).
  - *Klasifikasi (Biner & Multiclass):* Confusion Matrix, Accuracy, Precision, Recall, **F1-Score (Macro/Weighted)**, dan **ROC-AUC / PR-AUC**.

### 2. Cakupan Algoritma Wajib Sesuai Silabus RPS
1. **Fondasi & Proses Markov (15%):** Identifikasi supervised vs unsupervised vs **Proses Markov** (susun matriks probabilitas transisi $P$, cek sifat stokastik jumlah baris = 1, hitung distribusi state $n$-langkah $P^n$ dan *steady-state* $\pi P = \pi$).
2. **Regresi & Klasifikasi Klasik/Non-Linear (30%):**
   - Regresi Linear Berganda (baseline estimasi) & Regresi Logistik (2 & 3 kategori / multiclass).
   - **SVM & SVR:** wajib lakukan *feature scaling*, bandingkan kernel (`linear`, `rbf`, `poly`) dan tuning parameter `C`, `gamma`, `epsilon` (SVR).
   - **Decision Tree & Regression Tree:** tampilkan visualisasi pohon keputusan, kedalaman maksimum (`max_depth`), dan interpretasi aturan (*if-then rules*).
   - **Random Forest:** laporkan `n_estimators`, OOB error / CV score, dan **Feature Importance** (atau SHAP).
3. **Artificial Neural Network — ANN (40% Bobot Utama RPS!):**
   - **ANN Klasifikasi Biner:** arsitektur input–hidden–output, bobot, bias, fungsi aktivasi (sigmoid/ReLU/tanh).
   - **Backpropagation (BP) untuk Klasifikasi & Estimasi:** laporkan arsitektur layer & jumlah neuron, fungsi aktivasi, *loss function* (BCE/CCE vs MSE), *learning rate*, epoch, *training vs validation loss curve* (deteksi overfitting), dan perbandingan hasil aktual vs prediksi.
   - **Radial Basis Function (RBF) Network untuk Klasifikasi & Estimasi:** jelaskan 3 lapisan (input → hidden dengan fungsi basis Gaussian $\phi_j(x) = \exp(-\frac{\|x - c_j\|^2}{2\sigma_j^2})$ dari pusat K-Means → output linear), tentukan jumlah pusat $k$ dan *spread* $\sigma$, lalu evaluasi baik untuk klasifikasi maupun estimasi.
4. **Deep Learning (15%):**
   - **RNN & LSTM / GRU:** untuk data sekuensial / deret waktu (susun *sliding window* `(samples, timesteps, features)`, jangan acak urutan waktu saat split train/test!).
   - **CNN (1D/2D):** ekstraksi fitur spasial/citra atau sinyal 1D (jelaskan Conv → Activation → Pooling → Flatten → Dense).
   - **DBN (Deep Belief Network)** *(stacked RBM — pre-training unsupervised + fine-tuning)* dan **DSN (Deep Stacking Network)** *(modul bertingkat yang menggabungkan prediksi modul sebelumnya ke input modul berikutnya)*: jelaskan arsitektur konsep & implementasi/simulasi ringkasnya sesuai studi kasus.

### Tooling ML (Fleksibel Python & R)
- **Python:** `scikit-learn`, `xgboost`/`lightgbm`, `tensorflow`/`keras` atau `pytorch`, `shap`, `scipy` (untuk RBF custom / `RBFSampler` / `RBFInterpolator`).
- **R:** `caret` / `tidymodels`, `e1071` (SVM), `rpart`/`randomForest`, `neuralnet`/`nnet`, `RSNNS` (mendukung langsung **MLP Backpropagation** & **RBF**!), `keras3`/`torch`, `markovchain`.

---

## Bagian C — Proyek Analitik (`VS231636` — CRISP-DM Industri)
*Mata kuliah praktikum penuh (`T=0 P=2`) berbasis problem seeking industri.*

Ikuti **4 Milestone Deliverable CRISP-DM** sesuai bobot penilaian RPS:
1. **Mg 1–3 — Proposal Rencana Proyek (15% | *Business Understanding*):**
   - Profil masalah bisnis nyata, tujuan bisnis terukur (KPI), terjemahan ke tujuan *data analytics*, asesmen ketersediaan data & SDM tim, serta *timeline* kerja.
2. **Mg 4–10 — Laporan Kemajuan & Prototype Awal (30% | *Data Understanding, Data Preparation, Modelling*):**
   - Profil & audit kualitas data (*missing values*, duplikat, outlier, inkonsistensi), dokumentasi *cleaning*, integrasi multi-sumber, *feature engineering*, dan **perbandingan beberapa teknik pemodelan** (jangan hanya 1 model).
3. **Mg 11–13 — Evaluasi & Luaran Produk Nyata (30% | *Evaluation & Deployment*):**
   - Matriks pemilihan model terbaik (kinerja statistik + kelayakan bisnis) dan pengembangan luaran produk nyata sesuai konteks proyek: **Dashboard Pendukung Keputusan** (Tableau/Power BI/RShiny/Next.js), **Infografis**, **Video**, atau **Website Interaktif**.
4. **Mg 14–15 — Laporan Akhir & Pameran Produk (25%):**
   - Laporan akhir lengkap (Executive Summary 1 halaman + metodologi + hasil + rekomendasi bisnis terukur + rencana monitoring) dan materi presentasi/demo pameran di hadapan dosen & praktisi.
