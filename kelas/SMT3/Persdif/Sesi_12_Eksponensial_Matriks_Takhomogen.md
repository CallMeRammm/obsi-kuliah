# Sesi 12 — Eksponensial Matriks & Sistem Takhomogen (§5.7–§5.8)

> **Fokus Sesi:** Memahami eksponensial matriks $e^{At}$ sebagai solusi langsung masalah nilai awal $\mathbf{x}' = A\mathbf{x}$, serta menyelesaikan sistem takhomogen $\mathbf{x}' = P(t)\mathbf{x} + \mathbf{f}(t)$ dengan metode koefisien tak tentu dan variasi parameter.

---

## Gambaran Umum Sederhana

1. **Eksponensial Matriks ($e^{At}$):** Pada PD biasa $x' = ax$ dengan $x(0) = x_0$, jawabannya langsung $x(t) = e^{at}x_0$. Ternyata untuk sistem matriks $\mathbf{x}' = A\mathbf{x}$ dengan $\mathbf{x}(0) = \mathbf{x}_0$, jawabannya juga cukup ditulis satu baris: $\mathbf{x}(t) = e^{At}\mathbf{x}_0$!
2. **Sistem Takhomogen:** Jika ada gaya/masukan luar $\mathbf{f}(t)$, solusinya tetap terdiri dari dua bagian:
   $$\mathbf{x}(t) = \mathbf{x}_c(t) + \mathbf{x}_p(t)$$
   di mana $\mathbf{x}_c$ adalah solusi sistem homogen (komplementer), dan $\mathbf{x}_p$ adalah satu solusi khusus yang menanggung masukan luar $\mathbf{f}(t)$.

---

## Subbab 1: Eksponensial Matriks ($e^{At}$) (§5.7)

### 1. Definisi dari Deret Maclaurin
Ingat deret eksponensial bilangan biasa: $e^a = 1 + a + \frac{a^2}{2!} + \frac{a^3}{3!} + \dots$.
Kita ganti bilangan $a$ dengan matriks bujur sangkar $A$:

$$e^{A} = \sum_{n=0}^{\infty} \frac{A^n}{n!} = I + A + \frac{A^2}{2!} + \frac{A^3}{3!} + \dots$$

Jika dikalikan waktu $t$:

$$e^{At} = I + At + \frac{A^2 t^2}{2!} + \frac{A^3 t^3}{3!} + \dots$$

Deret ini **selalu konvergen** untuk matriks $A$ ukuran berapa pun dan semua nilai $t$.

### 2. Sifat-Sifat Penting $e^A$
- $e^{\mathbf{0}} = I$ (matriks identitas).
- $(e^A)^{-1} = e^{-A}$ (selalu punya invers!).
- **Peringatan Penting:** $e^{A+B} = e^A e^B$ **HANYA dijamin benar jika $AB = BA$** (kedua matriks saling komutatif).
- **Matriks Diagonal:** Jika $A = \text{diag}(a, b) = \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix}$, tinggal eksponensialkan elemen diagonalnya:
  $$e^{At} = \begin{bmatrix} e^{at} & 0 \\ 0 & e^{bt} \end{bmatrix}$$
- Turunannya persis seperti eksponensial biasa: $\frac{d}{dt}(e^{At}) = A e^{At}$, dan saat $t = 0$ nilainya $e^{A\cdot 0} = I$. Artinya, **$e^{At}$ adalah matriks fundamental** (khusus yang bernilai $I$ di $t = 0$).

### 3. Teorema 2: Solusi Satu Baris
Untuk masalah nilai awal $\mathbf{x}' = A\mathbf{x}$ dengan $\mathbf{x}(0) = \mathbf{x}_0$, solusi tunggalnya adalah:

$$\mathbf{x}(t) = e^{At}\mathbf{x}_0$$

*(Jika sudah punya sembarang matriks fundamental $\Phi(t)$, maka $e^{At} = \Phi(t)\Phi(0)^{-1}$).*

### 4. Trik Menghitung $e^{At}$ untuk Kasus *Defective* / Nilpoten
Bagaimana kalau $A$ punya nilai eigen kembar $\lambda$? Pecah $A$ menjadi:
$$A = \lambda I + (A - \lambda I) = \lambda I + N$$
Karena $\lambda I$ selalu komutatif dengan matriks apa pun ($(\lambda I)N = N(\lambda I)$), hukum eksponensial berlaku:

$$e^{At} = e^{\lambda t I} e^{Nt} = e^{\lambda t} \, e^{(A - \lambda I)t}$$

Jika $(A - \lambda I)^k = \mathbf{0}$ (matriks **nilpoten**), deret $e^{(A-\lambda I)t}$ **berhenti sendiri** menjadi penjumlahan berhingga!

#### Contoh 1: Matriks $3 \times 3$ dengan $\lambda = 2$ Rangkap Tiga
Hitung $e^{At}$ untuk $A = \begin{bmatrix} 2 & 3 & 4 \\ 0 & 2 & 6 \\ 0 & 0 & 2 \end{bmatrix}$.

**Langkah 1:** Pecah $A = 2I + N$, dengan $N = A - 2I = \begin{bmatrix} 0 & 3 & 4 \\ 0 & 0 & 6 \\ 0 & 0 & 0 \end{bmatrix}$.

**Langkah 2:** Hitung pangkat-pangkat $N$:
$$N^2 = \begin{bmatrix} 0 & 3 & 4 \\ 0 & 0 & 6 \\ 0 & 0 & 0 \end{bmatrix} \begin{bmatrix} 0 & 3 & 4 \\ 0 & 0 & 6 \\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 0 & 18 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \qquad N^3 = \mathbf{0}$$

**Langkah 3:** Hitung $e^{Nt}$ (berhenti di suku $N^2$):
$$e^{Nt} = I + Nt + \frac{N^2 t^2}{2!} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} + \begin{bmatrix} 0 & 3t & 4t \\ 0 & 0 & 6t \\ 0 & 0 & 0 \end{bmatrix} + \begin{bmatrix} 0 & 0 & 9t^2 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} 1 & 3t & 4t + 9t^2 \\ 0 & 1 & 6t \\ 0 & 0 & 1 \end{bmatrix}$$

**Langkah 4:** Kalikan dengan $e^{2t}$:
$$e^{At} = e^{2t} e^{Nt} = \begin{bmatrix} e^{2t} & 3t e^{2t} & (4t + 9t^2)e^{2t} \\ 0 & e^{2t} & 6t e^{2t} \\ 0 & 0 & e^{2t} \end{bmatrix}$$

---

## Subbab 2: Sistem Takhomogen ($\mathbf{x}' = P(t)\mathbf{x} + \mathbf{f}(t)$) (§5.8)

Solusi umum selalu berbentuk $\mathbf{x}(t) = \mathbf{x}_c(t) + \mathbf{x}_p(t)$. Ada dua cara mencari $\mathbf{x}_p(t)$:

### Metode 1: Koefisien Tak Tentu
Cocok jika $P(t) = A$ konstan dan $\mathbf{f}(t)$ berupa kombinasi **polinomial, eksponensial, $\sin$, atau $\cos$**.

**Prinsipnya sama persis seperti PD tunggal:** tebak $\mathbf{x}_p(t)$ mengikuti bentuk $\mathbf{f}(t)$ dengan koefisien vektor yang belum diketahui ($\mathbf{a}, \mathbf{b}, \dots$), lalu substitusikan ke persamaan!

> **Peringatan Resonansi:** Jika bentuk tebakan ternyata bertabrakan/memuat bagian dari solusi homogen $\mathbf{x}_c(t)$, kalikan tebakan dengan $t$ **beserta semua pangkat lebih rendahnya** (misal untuk $e^{\lambda t}$, tebak $(\mathbf{a}t + \mathbf{b})e^{\lambda t}$).

#### Contoh 2: Masukan Linear $\mathbf{f}(t)$
Cari solusi khusus $\mathbf{x}_p(t)$ dari $\mathbf{x}' = \begin{bmatrix} 3 & 2 \\ 7 & 5 \end{bmatrix}\mathbf{x} + \begin{bmatrix} 3 \\ 2t \end{bmatrix}$.

**Langkah 1:** Karena $\mathbf{f}(t) = \begin{bmatrix} 0 \\ 2 \end{bmatrix}t + \begin{bmatrix} 3 \\ 0 \end{bmatrix}$ berderajat 1 (linear), tebak:
$$\mathbf{x}_p(t) = \mathbf{a}t + \mathbf{b} \implies \mathbf{x}_p'(t) = \mathbf{a}$$

**Langkah 2:** Masukkan ke $\mathbf{x}_p' = A\mathbf{x}_p + \mathbf{f}(t)$:
$$\mathbf{a} = A(\mathbf{a}t + \mathbf{b}) + \begin{bmatrix} 0 \\ 2 \end{bmatrix}t + \begin{bmatrix} 3 \\ 0 \end{bmatrix}$$

**Langkah 3:** Samakan koefisien pangkat $t$ yang seletak:
- **Koefisien $t^1$:** $A\mathbf{a} + \begin{bmatrix} 0 \\ 2 \end{bmatrix} = \mathbf{0} \implies A\mathbf{a} = \begin{bmatrix} 0 \\ -2 \end{bmatrix}$.
  Dengan $\det A = 3(5) - 2(7) = 1$, maka $A^{-1} = \begin{bmatrix} 5 & -2 \\ -7 & 3 \end{bmatrix}$.
  $$\mathbf{a} = \begin{bmatrix} 5 & -2 \\ -7 & 3 \end{bmatrix}\begin{bmatrix} 0 \\ -2 \end{bmatrix} = \begin{bmatrix} 4 \\ -6 \end{bmatrix}$$

- **Suku konstanta ($t^0$):** $\mathbf{a} = A\mathbf{b} + \begin{bmatrix} 3 \\ 0 \end{bmatrix} \implies A\mathbf{b} = \mathbf{a} - \begin{bmatrix} 3 \\ 0 \end{bmatrix} = \begin{bmatrix} 1 \\ -6 \end{bmatrix}$.
  $$\mathbf{b} = \begin{bmatrix} 5 & -2 \\ -7 & 3 \end{bmatrix}\begin{bmatrix} 1 \\ -6 \end{bmatrix} = \begin{bmatrix} 17 \\ -25 \end{bmatrix}$$

**Hasil:**
$$\mathbf{x}_p(t) = \begin{bmatrix} 4 \\ -6 \end{bmatrix}t + \begin{bmatrix} 17 \\ -25 \end{bmatrix}$$

#### Contoh 3: Keadaan Tunak (*Steady State*) pada 3 Tangki Air Garam
Jika aliran masuk konstan $\mathbf{f} = [20, 0, 0]^T$ dengan matriks sistem:
$$A = \begin{bmatrix} -0{,}5 & 0 & 0 \\ 0{,}5 & -0{,}25 & 0 \\ 0 & 0{,}25 & -0{,}2 \end{bmatrix}$$
Karena $\mathbf{f}$ konstan, solusi khusus keadaan tunak juga konstan ($\mathbf{x}_p' = \mathbf{0}$), sehingga:
$$A\mathbf{x}_p = -\mathbf{f} = \begin{bmatrix} -20 \\ 0 \\ 0 \end{bmatrix}$$
- Baris 1: $-0{,}5 x_1 = -20 \implies x_1 = 40\text{ lb}$.
- Baris 2: $0{,}5(40) - 0{,}25 x_2 = 0 \implies x_2 = 80\text{ lb}$.
- Baris 3: $0{,}25(80) - 0{,}2 x_3 = 0 \implies x_3 = 100\text{ lb}$.
Jadi $\mathbf{x}_p = [40, 80, 100]^T\text{ lb}$.

---

### Metode 2: Variasi Parameter
Berlaku umum untuk **sembarang $\mathbf{f}(t)$** dan **sembarang $P(t)$** (tidak harus konstan), asalkan matriks fundamental $\Phi(t)$ dari sistem homogennya sudah diketahui.

**Rumus Variasi Parameter:**
$$\mathbf{x}_p(t) = \Phi(t) \int \Phi(t)^{-1} \mathbf{f}(t)\, dt$$

Sehingga solusi umumnya:
$$\mathbf{x}(t) = \Phi(t)\mathbf{c} + \Phi(t) \int \Phi(t)^{-1} \mathbf{f}(t)\, dt$$

**3 Langkah Pengerjaan:**
1. Cari matriks fundamental $\Phi(t)$ dari sistem homogen.
2. Hitung vektor integral $\mathbf{u}(t) = \int \Phi(t)^{-1} \mathbf{f}(t)\, dt$. *(Jika memakai $\Phi(t) = e^{At}$, maka $\Phi(t)^{-1} = e^{-At}$)*.
3. Rangkai $\mathbf{x}_p(t) = \Phi(t)\mathbf{u}(t)$.

---

## Penerapan di 3 Bidang Teknik

| Bidang | Aplikasi Eksponensial Matriks & Sistem Takhomogen |
| :--- | :--- |
| **Elektro** | $e^{At}$ berfungsi sebagai *state transition matrix* (matriks transisi keadaan) pada kendali linear dengan sinyal masukan $\mathbf{f}(t)$. |
| **Informasi** | Rantai Markov waktu kontinu ($P(t) = e^{Qt}$) untuk memodelkan transisi status jaringan/antrean. |
| **Biomedis** | Menghitung kadar obat antarwaktu dengan dosis infus tetap atau berkala sebagai suku pemaksa $\mathbf{f}(t)$. |

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1 (§5.7): Eksponensial Matriks Nilpoten
**Soal:** Hitung $e^{At}$ untuk $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$.

**Pembahasan:**
1. Cek pangkat matriks $A$:
   $$A^2 = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} = \mathbf{0}$$
2. Karena $A^2 = A^3 = \dots = \mathbf{0}$, deret eksponensial matriks hanya terdiri dari dua suku pertama:
   $$e^{At} = I + At = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} + \begin{bmatrix} 0 & t \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$$

### Latihan 2 (§5.8): Solusi Khusus Keadaan Tunak
**Soal:** Tentukan solusi khusus konstan ($\mathbf{x}_p$) dari $\mathbf{x}' = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}\mathbf{x} + \begin{bmatrix} 0 \\ -3 \end{bmatrix}$.

**Pembahasan:**
Karena $\mathbf{f} = \begin{bmatrix} 0 \\ -3 \end{bmatrix}$ konstan, coba tebakan konstan $\mathbf{x}_p = \begin{bmatrix} a \\ b \end{bmatrix}$ sehingga $\mathbf{x}_p' = \mathbf{0}$.
Substitusi ke sistem:
$$\mathbf{0} = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}\begin{bmatrix} a \\ b \end{bmatrix} + \begin{bmatrix} 0 \\ -3 \end{bmatrix} \implies \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}\begin{bmatrix} a \\ b \end{bmatrix} = \begin{bmatrix} 0 \\ 3 \end{bmatrix}$$
Dari baris 1: $a + 2b = 0 \implies a = -2b$.
Substitusi ke baris 2: $2(-2b) + b = 3 \implies -3b = 3 \implies b = -1$, sehingga $a = 2$.
Jadi solusi khususnya:
$$\mathbf{x}_p = \begin{bmatrix} 2 \\ -1 \end{bmatrix}$$

---

## Ringkasan Cepat Sesi 12
- $e^{At} = I + At + \frac{A^2 t^2}{2!} + \dots$; solusi IVP $\mathbf{x}' = A\mathbf{x}, \mathbf{x}(0) = \mathbf{x}_0$ adalah $\mathbf{x}(t) = e^{At}\mathbf{x}_0$.
- Trik matriks atas/kembar: $e^{At} = e^{\lambda t} e^{(A-\lambda I)t}$. Jika $N^k = \mathbf{0}$, deret berhenti di $t^{k-1}$.
- Sistem takhomogen: $\mathbf{x} = \mathbf{x}_c + \mathbf{x}_p$.
- Koefisien tak tentu: cocok untuk polinomial/eksponensial/trig; untuk masukan konstan & tunak, cukup selesaikan $A\mathbf{x}_p = -\mathbf{f}$.
- Variasi parameter (paling umum): $\mathbf{x}_p(t) = \Phi(t)\int \Phi(t)^{-1}\mathbf{f}(t)\,dt$.

