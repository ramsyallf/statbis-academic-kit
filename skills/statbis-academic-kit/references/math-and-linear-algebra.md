# Matematika (`VW231901`) & Vektor dan Matriks

Selaras dengan RPS resmi D4 Statistika Bisnis ITS: **Matematika (`VW231901`, Sem 1, T=3)** (*Stewart 8th ed., Thomas' Calculus 14th ed.*) dan **Vektor dan Matriks (Sem 2, T=3)** (*James R. Schott — Matrix Analysis for Statistics, Lipschutz & Lipson, Johnston*).

---

## Bagian A — Matematika (`VW231901`)

### 1. Himpunan, Sistem Bilangan Riil, Fungsi, & Limit
- **Himpunan & Bilangan Riil:** Operasi himpunan (irisan, gabungan, komplemen, hukum De Morgan), pertidaksamaan, nilai mutlak, dan interval — kaitkan dengan definisi ruang sampel & kejadian peluang.
- **Fungsi & Grafik:** Domain, kodomain, range; identifikasi & sketsa grafik fungsi linear, kuadratik, eksponensial, logaritma, dan trigonometri serta aplikasinya pada fungsi distribusi statistika.
- **Limit & Kontinuitas:** Evaluasi limit (substitusi, pemfaktoran, aturan L'Hôpital, limit tak hingga), syarat kekontinuan fungsi, dan konvergensi barisan/deret.

### 2. Diferensial / Turunan & Aplikasi Statistika
- **Teknik Turunan:** Definisi turunan, aturan pangkat/perkalian/pembagian, turunan trigonometri/eksponensial/logaritma, **Aturan Rantai (*Chain Rule*)**, dan **Turunan Fungsi Implisit**.
- **Aplikasi Wajib dalam Statistika:**
  - Optimasi (maksimum/minimum lokal & global) untuk menurunkan **Maximum Likelihood Estimator (MLE)** dari fungsi *log-likelihood* ($\frac{d \ln L(\theta)}{d\theta} = 0$ + cek turunan kedua $< 0$).
  - Menurunkan momen pertama/kedua menggunakan **Moment Generating Function (MGF)**: $E(X^k) = M_X^{(k)}(0)$.

### 3. Integral & Aplikasi Statistika
- **Teknik Integrasi:** Integral tak tentu & integral tertentu (Teorema Dasar Kalkulus), substitusi, integral parsial, pecahan parsial, serta integral tak wajar (*improper integrals*).
- **Aplikasi Wajib dalam Statistika:**
  - Menghitung luas di bawah kurva fungsi kepadatan peluang (PDF) kontinu: $\int_{-\infty}^{\infty} f(x)\,dx = 1$ dan $P(a \le X \le b) = \int_a^b f(x)\,dx$.
  - Menghitung **Nilai Harapan ($E(X) = \int x f(x)\,dx$)**, varians, dan **Fungsi Pembangkit Momen ($M_X(t) = \int e^{tx} f(x)\,dx$)**.

---

## Bagian B — Vektor dan Matriks (Aljabar Linear untuk Statistika)

### 1. Operasi Matriks, Determinan, Invers, & Vektor Random
- **Dasar Matriks:** Definisi vektor & jenis matriks (simetri, diagonal, identitas, ortogonal, idempoten, definit positif), operasi matriks, **Transpose**, **Trace ($\text{tr}(A)$)**, **Determinan ($\det(A)$)**, dan **Invers ($A^{-1}$)**.
- **Vektor Random dalam Statistika:** Rumuskan dan hitung **Vektor Mean ($\boldsymbol{\mu} = E(\mathbf{X})$)**, **Matriks Varians-Kovarians ($\boldsymbol{\Sigma}$)**, dan **Matriks Korelasi ($\mathbf{R}$)** untuk transformasi linear $\mathbf{Y} = \mathbf{A}\mathbf{X} + \mathbf{b}$ ($\boldsymbol{\mu}_Y = \mathbf{A}\boldsymbol{\mu}_X + \mathbf{b}$, $\boldsymbol{\Sigma}_Y = \mathbf{A}\boldsymbol{\Sigma}_X\mathbf{A}^T$).

### 2. Sistem Persamaan Linear (SPL) & Ruang Vektor
- **SPL Homogen & Non-Homogen:** Uji konsistensi (rank matriks koefisien vs augmented), lalu selesaikan secara runtut dengan **Eliminasi Gauss**, **Gauss-Jordan**, **Aturan Cramer**, atau **Metode Invers**.
- **Ruang Vektor:** Kombinasi linear, kebebasan linear (*linear independence*), **Span**, **Basis**, **Dimensi**, **Rank Matriks**, dan **Ortogonalisasi Gram-Schmidt**.

### 3. Nilai Eigen, Diagonalisasi, & Dekomposisi Matriks
- **Eigenvalues & Eigenvectors:** Selesaikan persamaan karakteristik $\det(\mathbf{A} - \lambda \mathbf{I}) = 0$, temukan *eigenvectors* & *eigenspaces*, lalu lakukan **Diagonalisasi Matriks** ($\mathbf{A} = \mathbf{P}\mathbf{D}\mathbf{P}^{-1}$).
- **Faktorisasi / Dekomposisi Matriks & Aplikasi Statistika:**
  - **Spectral Decomposition** (untuk matriks simetri $\mathbf{A} = \sum \lambda_i \mathbf{e}_i \mathbf{e}_i^T$, fondasi PCA!).
  - **Singular Value Decomposition (SVD)** ($\mathbf{A} = \mathbf{U}\mathbf{\Sigma}\mathbf{V}^T$ untuk matriks persegi panjang).
  - **Jordan Decomposition**, diagonalisasi simultan dua matriks simetri, serta **Matrix Norms** (Frobenius, Euclidean/$L_2$).

### 4. Bentuk Kuadratik & Turunan Matriks
- **Bentuk Kuadratik ($\mathbf{x}^T \mathbf{A} \mathbf{x}$):** Uji kedefinitan (positif/negatif/semi-definit via eigenvalue atau minor utama), sifat **Matriks Idempoten** ($\mathbf{A}^2 = \mathbf{A}$), nilai ekspektasi $E(\mathbf{x}^T\mathbf{A}\mathbf{x}) = \text{tr}(\mathbf{A}\boldsymbol{\Sigma}) + \boldsymbol{\mu}^T\mathbf{A}\boldsymbol{\mu}$, distribusi $\chi^2$ bentuk kuadratik variabel normal, dan **Independensi dua bentuk kuadratik** (Teorema Craig / $\mathbf{A}\boldsymbol{\Sigma}\mathbf{B} = \mathbf{0}$).
- **Turunan Matriks & Optimasi Terkendala:** Kalkulus turunan fungsi vektor & matriks ($\frac{\partial \mathbf{a}^T\mathbf{x}}{\partial \mathbf{x}} = \mathbf{a}$, $\frac{\partial \mathbf{x}^T\mathbf{A}\mathbf{x}}{\partial \mathbf{x}} = 2\mathbf{A}\mathbf{x}$ untuk $\mathbf{A}$ simetri), identifikasi fungsi *convex/concave*, **Metode Lagrange Multipliers**, dan aplikasinya dalam penurunan rumus OLS $\hat{\boldsymbol{\beta}} = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}$ serta bobot PCA/Markowitz.
- *Tooling:* Perhitungan analitik langkah demi langkah + verifikasi numerik via Python (`numpy.linalg`, `sympy`) atau R (`solve`, `eigen`, `svd`, `MASS::ginv`).
