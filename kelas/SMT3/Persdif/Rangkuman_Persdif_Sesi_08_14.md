# Rangkuman Cepat Persamaan Diferensial (Sesi 8–14) — Persiapan Kuis & UAS

> **Ringkasan Eksekutif:** Lembar contekan belajar berisi semua rumus inti, alur penyelesaian soal per tipe, tabel klasifikasi, dan jebakan ujian dari **Sesi 8 hingga Sesi 14** (§5.1–§5.8 & §7.1–§7.4).

---

## Peta Materi & Kuis/UAS
- **Kuis 1 (Sesi 8–9):** Reduksi ke sistem orde 1, eliminasi/operator $D$, matriks, Wronskian, matriks fundamental.
- **Kuis 2 (Sesi 10–11):** Metode nilai eigen (real berbeda & kompleks), sistem orde 2 ($M\mathbf{x}'' = K\mathbf{x}$), nilai eigen berulang (*complete* vs *defective*).
- **Kuis 3 (Sesi 12–13):** Eksponensial matriks ($e^{At}$), sistem takhomogen (koefisien tak tentu & variasi parameter), kesetimbangan 1-D & bidang fase 2-D.
- **UAS (70%, 90 menit, Sesi 8–14):** Tambah **Sesi 14** (Matriks Jacobi, sistem hampir linear, Pemangsa–Mangsa & Kompetitor). Buku tertutup, tanpa kalkulator, penilaian per langkah.

---

## 1. Mengubah Bentuk & Metode Eliminasi (Sesi 8)

### Reduksi Orde Tinggi $\rightarrow$ Sistem Orde Satu
Untuk $x^{(n)} = f(t, x, x', \dots, x^{(n-1)})$, misalkan:
$$x_1 = x,\; x_2 = x',\; \dots,\; x_n = x^{(n-1)} \implies x_1' = x_2,\; \dots,\; x_n' = f(t, x_1, \dots, x_n)$$
- **Aturan Emas:** $n$ persamaan orde satu $=$ $n$ konstanta bebas $=$ butuh $n$ syarat awal.

### Metode Operator $D = \frac{d}{dt}$ (§5.2)
Untuk $L_1 x + L_2 y = f_1$ dan $L_3 x + L_4 y = f_2$, hitung $\Delta = L_1 L_4 - L_2 L_3$:
$$\Delta x = L_4 f_1 - L_2 f_2, \qquad \Delta y = L_1 f_2 - L_3 f_1$$
- Jumlah konstanta bebas $=$ **derajat $\Delta$ dalam $D$**.
- **Jangan kena jebakan:** Setelah dapat $x$, cari $y$ dengan substitusi ke salah satu persamaan awal (bukan dari $\Delta y = 0$ terpisah) supaya tidak muncul konstanta berlebih!

---

## 2. Bahasa Matriks, Wronskian & Matriks Fundamental (Sesi 9)

- **Invers $2 \times 2$:** Untuk $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ dengan $|A| = ad - bc \neq 0$:
  $$A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$$
- **Turunan Hasil Kali:** $(AB)' = A'B + AB'$ (urutan jangan dibalik!).
- **Uji Wronskian:** $W(t) = \det\big[\mathbf{x}_1(t) \;\dots\; \mathbf{x}_n(t)\big]$.
  Cukup cek **1 titik** (biasanya $t = 0$): jika $W(0) \neq 0 \implies$ **bebas linear**.
- **Matriks Fundamental $X(t)$:** Solusi umum $\mathbf{x}(t) = X(t)\mathbf{c}$. Untuk nilai awal $\mathbf{x}(a) = \mathbf{b}$:
  $$\mathbf{x}(t) = X(t) X(a)^{-1} \mathbf{b}$$

---

## 3. Panduan Memilih Metode Solusi $\mathbf{x}' = A\mathbf{x}$ (Sesi 10–11)

Langkah awal selalu sama: cari nilai eigen dari $\det(A - \lambda I) = 0$ dan vektor eigen dari $(A - \lambda I)\mathbf{v} = \mathbf{0}$.

| Kasus Nilai Eigen ($\lambda$) | Bentuk Solusi | Catatan Penting |
| :--- | :--- | :--- |
| **Real berbeda** ($\lambda_1 \neq \lambda_2$) | $\mathbf{x}(t) = c_1 \mathbf{v}_1 e^{\lambda_1 t} + c_2 \mathbf{v}_2 e^{\lambda_2 t}$ | Vektor eigen otomatis bebas linear. |
| **Kompleks sekawan** ($\lambda = p \pm qi$) | Ambil 1 $\lambda$, hitung $\mathbf{z}(t) = \mathbf{v} e^{(p+qi)t}$, lalu pisah:<br>$\mathbf{x}_1 = \text{Re}(\mathbf{z}),\quad \mathbf{x}_2 = \text{Im}(\mathbf{z})$ | Pakai Euler: $e^{(p+qi)t} = e^{pt}(\cos qt + i\sin qt)$ dan $i^2 = -1$. |
| **Kembar — *Complete*** ($d = 0$) | $\mathbf{x}(t) = c_1 \mathbf{v}_1 e^{\lambda t} + c_2 \mathbf{v}_2 e^{\lambda t} + \dots$ | Punya $k$ vektor eigen bebas untuk multiplisitas $k$. |
| **Kembar — *Defective*** ($k = 2, d = 1$) | $\mathbf{x}_1 = \mathbf{v}_1 e^{\lambda t}$<br>$\mathbf{x}_2 = (\mathbf{v}_1 t + \mathbf{v}_2)e^{\lambda t}$ | Pilih $\mathbf{v}_2$ sehingga $(A - \lambda I)\mathbf{v}_2 = \mathbf{v}_1 \neq \mathbf{0}$ (dan $(A-\lambda I)\mathbf{v}_1 = \mathbf{0}$). |

### Jalan Pintas Sistem Orde Dua ($M\mathbf{x}'' = K\mathbf{x}$) (§5.5)
1. Hitung $A = M^{-1}K$.
2. Cari nilai eigen $\lambda$ dari $A$. Jika $\lambda_i = -\omega_i^2 < 0$, frekuensi alaminya $\omega_i = \sqrt{-\lambda_i}$.
3. Tulis langsung solusi real:
   $$\mathbf{x}(t) = \sum_{i=1}^{n} (a_i \cos\omega_i t + b_i \sin\omega_i t)\mathbf{v}_i$$
   *(Jika ada $\lambda_0 = 0$: tambahkan mode hanyut $(a_0 + b_0 t)\mathbf{v}_0$).*

---

## 4. Eksponensial Matriks & Sistem Takhomogen (Sesi 12)

### Eksponensial Matriks $e^{At}$ (§5.7)
- Definisi: $e^{At} = I + At + \frac{A^2 t^2}{2!} + \dots$
- **Solusi IVP $\mathbf{x}' = A\mathbf{x}, \mathbf{x}(0) = \mathbf{x}_0$:** $\mathbf{x}(t) = e^{At}\mathbf{x}_0$.
- Jika $A$ diagonal $\text{diag}(a,b) \implies e^{At} = \text{diag}(e^{at}, e^{bt})$.
- Jika punya sembarang matriks fundamental $\Phi(t)$: $e^{At} = \Phi(t)\Phi(0)^{-1}$.
- **Trik matriks *defective*/nilpoten:** $e^{At} = e^{\lambda t} e^{(A-\lambda I)t}$. Jika $(A - \lambda I)^k = \mathbf{0}$, deret berhenti pada suku $t^{k-1}$.
- **Ingat:** $e^{A+B} = e^A e^B$ hanya pasti benar kalau $AB = BA$!

### Sistem Takhomogen $\mathbf{x}' = P(t)\mathbf{x} + \mathbf{f}(t)$ (§5.8)
Solusi umum: $\mathbf{x}(t) = \mathbf{x}_c(t) + \mathbf{x}_p(t)$.

1. **Koefisien Tak Tentu** (untuk $\mathbf{f}(t)$ polinomial / $e^{rt}$ / $\sin,\cos$):
   - Tebak $\mathbf{x}_p$ sesuai bentuk $\mathbf{f}(t)$ dengan koefisien vektor $\mathbf{a}, \mathbf{b}, \dots$
   - **Kasus tunak ($\mathbf{f}$ konstan):** $\mathbf{x}_p' = \mathbf{0} \implies A\mathbf{x}_p = -\mathbf{f}$.
   - **Jika tebakan beresonansi dengan $\mathbf{x}_c$:** kalikan dengan $t$ beserta pangkat di bawahnya (misal $(\mathbf{a}t + \mathbf{b})e^{\lambda t}$).
2. **Variasi Parameter** (berlaku untuk semua $\mathbf{f}(t)$):
   $$\mathbf{x}_p(t) = \Phi(t) \int \Phi(t)^{-1}\mathbf{f}(t)\,dt$$

---

## 5. Kestabilan, Linearisasi & Ekologi (Sesi 13–14)

### 1-D Otonom: $\frac{dx}{dt} = f(x)$ (§7.1)
- **Titik kritis:** $f(c) = 0$.
- **Corong ($f'(c) < 0$):** Stabil asimtotik.
- **Pancuran ($f'(c) > 0$):** Takstabil.

### 2-D Taklinear: $x' = f(x,y),\; y' = g(x,y)$ (§7.2–§7.3)
1. **Cari semua titik kritis:** selesaikan $f(x,y) = 0$ dan $g(x,y) = 0$ bersamaan.
2. **Hitung Matriks Jacobi** di setiap titik kritis $(x_0, y_0)$:
   $$J(x_0, y_0) = \begin{bmatrix} f_x & f_y \\ g_x & g_y \end{bmatrix}\Bigg|_{(x_0, y_0)}$$
3. **Cari nilai eigen $\lambda_1, \lambda_2$ dari $J$** lalu klasifikasikan:

| Nilai Eigen $J$ | Jenis Titik Kritis | Kestabilan |
| :--- | :--- | :--- |
| Real, keduanya $< 0$ | Simpul Penyerap (*Sink*) | **Stabil asimtotik** |
| Real, keduanya $> 0$ | Simpul Sumber (*Source*) | **Takstabil** |
| Real, beda tanda ($\det J < 0$) | Titik Pelana (*Saddle*) | **Takstabil** |
| Kompleks $p \pm qi$, $p < 0$ | Spiral Penyerap | **Stabil asimtotik** |
| Kompleks $p \pm qi$, $p > 0$ | Spiral Sumber | **Takstabil** |
| Imajiner murni ($\pm qi$, $p = 0$) | **Pusat (*Borderline!*)** | **Stabil (linear)** — cek suku taklinear / energi kekekalan! |

### Model Ekologi (§7.4)
- **Pemangsa–Mangsa (Lotka–Volterra):**
  $x' = x(a - py),\; y' = y(-b + qx)$ ($x$ mangsa, $y$ pemangsa).
  - $(0, 0)$: **Titik pelana** ($\lambda = a, -b$).
  - $(b/q, a/p)$: **Pusat** ($\lambda = \pm i\sqrt{ab}$), osilasi periodik; **mangsa memuncak lebih dulu**.
- **Persaingan 2 Spesies:**
  $x' = x(a_1 - b_1 x - c_1 y),\; y' = y(a_2 - b_2 y - c_2 x)$.
  - **$b_1 b_2 > c_1 c_2$:** titik berdampingan = **Simpul penyerap** $\rightarrow$ keduanya **hidup berdampingan**.
  - **$b_1 b_2 < c_1 c_2$:** titik berdampingan = **Titik pelana** $\rightarrow$ **satu menang, satu punah** (bergantung posisi awal).

