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

> **Catatan Penting: Cara Memangkatkan Matriks ($A^2, A^3, \dots$) — Yang Berpangkat di Depan atau di Belakang?**
> 1. **Cara mengalikannya:** $A^2$ berarti **perkalian matriks $A \times A$** (aturan **baris $\times$ kolom**), **BUKAN** memangkatkan masing-masing angka di dalam matriks.
>    - Contoh jebakan: $\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}^2 \neq \begin{bmatrix} 1^2 & 2^2 \\ 0^2 & 3^2 \end{bmatrix}$. Yang benar adalah $\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 8 \\ 0 & 9 \end{bmatrix}$.
> 2. **Yang berpangkat di depan atau di belakang? BOLEH DUA-DUANYA (HASILNYA PASTI SAMA)!**
>    Meskipun perkalian dua matriks **berbeda** tidak selalu komutatif ($AB \neq BA$), kalau yang dikalikan adalah **matriks yang sama**, sifat asosiatif $(A\cdot A)\cdot A = A\cdot(A\cdot A)$ membuat urutannya **selalu sama**:
>    $$A^3 = \underbrace{A^2 \cdot A}_{\text{pangkat di depan}} = \underbrace{A \cdot A^2}_{\text{pangkat di belakang}}$$
>    Secara umum, $A^m \cdot A^n = A^n \cdot A^m = A^{m+n}$.
>    - **Bukti cepat** pada $A = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ dengan $A^2 = \begin{bmatrix} 1 & 8 \\ 0 & 9 \end{bmatrix}$:
>      - $A^2 \cdot A = \begin{bmatrix} 1 & 8 \\ 0 & 9 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 1(1)+8(0) & 1(2)+8(3) \\ 0(1)+9(0) & 0(2)+9(3) \end{bmatrix} = \begin{bmatrix} 1 & 26 \\ 0 & 27 \end{bmatrix}$
>      - $A \cdot A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}\begin{bmatrix} 1 & 8 \\ 0 & 9 \end{bmatrix} = \begin{bmatrix} 1(1)+2(0) & 1(8)+2(9) \\ 0(1)+3(0) & 0(8)+3(9) \end{bmatrix} = \begin{bmatrix} 1 & 26 \\ 0 & 27 \end{bmatrix}$
> 3. **Kapan urutan depan/belakang TIDAK boleh ditukar?**
>    - Saat mengalikan dengan **matriks atau vektor yang berbeda**, misalnya $\mathbf{x}(t) = e^{At}\mathbf{x}_0$ ($e^{At}$ ukuran $n\times n$ wajib di depan, vektor $\mathbf{x}_0$ ukuran $n\times 1$ di belakang), atau $\Phi(t)\Phi(0)^{-1}$.
>    - Untuk **skalar** (seperti $t^2$ atau $e^{2t}$), boleh ditaruh di depan maupun di belakang matriks: $A^2 t^2 = t^2 A^2$.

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

**Langkah 2:** Hitung pangkat-pangkat $N$ (pakai aturan **baris $\times$ kolom**):
$$N^2 = N \cdot N = \begin{bmatrix} 0 & 3 & 4 \\ 0 & 0 & 6 \\ 0 & 0 & 0 \end{bmatrix} \begin{bmatrix} 0 & 3 & 4 \\ 0 & 0 & 6 \\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 0 & 3\cdot 6 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 0 & 18 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$$
Lalu untuk $N^3$, mau dihitung sebagai $N^2 \cdot N$ atau $N \cdot N^2$ hasilnya tetap nol:
$$N^3 = N^2 \cdot N = \begin{bmatrix} 0 & 0 & 18 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}\begin{bmatrix} 0 & 3 & 4 \\ 0 & 0 & 6 \\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} = \mathbf{0}$$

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
Berlaku umum untuk **sembarang $\mathbf{f}(t)$** dan **sembarang $P(t)$** (tidak harus konstan, dan bisa dipakai untuk fungsi seperti $\sec t$, $\tan t$, atau $\ln t$ yang tidak bisa ditebak dengan koefisien tak tentu), asalkan **matriks fundamental $\Phi(t)$** dari sistem homogennya sudah diketahui.

#### Apa Itu Matriks Fundamental $\Phi(t)$?
*(Catatan: di Sesi 9 matriks ini ditulis sebagai $X(t)$, di Sesi 12 ditulis sebagai $\Phi(t)$ — keduanya benda yang sama persis!)*

**Matriks Fundamental $\Phi(t)$** adalah matriks ukuran $n \times n$ yang **kolom-kolomnya diisi oleh $n$ buah vektor solusi sistem homogen $\mathbf{x}' = P(t)\mathbf{x}$ yang saling bebas linear**:

$$\Phi(t) = \begin{bmatrix} \mathbf{x}_1(t) & \mathbf{x}_2(t) & \dots & \mathbf{x}_n(t) \end{bmatrix}$$

**Cara membayangkan dan menyusunnya (contoh $2 \times 2$):**
Misalkan dari sistem homogen $\mathbf{x}' = A\mathbf{x}$ (memakai nilai eigen Sesi 10) kamu menemukan solusi umum:
$$\mathbf{x}_c(t) = c_1 \mathbf{x}_1(t) + c_2 \mathbf{x}_2(t)$$
Contoh konkret: jika $\mathbf{x}_1(t) = \begin{bmatrix} e^{2t} \\ 3e^{2t} \end{bmatrix}$ dan $\mathbf{x}_2(t) = \begin{bmatrix} e^{-t} \\ -e^{-t} \end{bmatrix}$, tinggal **tempelkan keduanya bersebelahan sebagai kolom 1 dan kolom 2**:
$$\Phi(t) = \begin{bmatrix} e^{2t} & e^{-t} \\ 3e^{2t} & -e^{-t} \end{bmatrix}$$
Perhatikan bahwa $\mathbf{x}_c(t) = \Phi(t)\mathbf{c}$ (tinggal kalikan dengan vektor konstanta $\mathbf{c} = [c_1, c_2]^T$). Karena $\mathbf{x}_1$ dan $\mathbf{x}_2$ bebas linear, $\det \Phi(t) \neq 0$, sehingga **$\Phi(t)$ selalu punya invers $\Phi(t)^{-1}$**.

> **Apakah $\Phi(t)$ harus sama dengan $e^{At}$?**
> **Tidak!** Matriks fundamental apa saja yang kolom-kolomnya adalah $n$ solusi homogen bebas linear boleh dipakai di variasi parameter. Matriks $e^{At}$ hanyalah *satu jenis matriks fundamental khusus* (yang di $t = 0$ bernilai matriks identitas $I$), dengan bonus inversnya sangat gampang: $(e^{At})^{-1} = e^{-At}$.

**Rumus Variasi Parameter:**
Idenya mengganti vektor konstanta $\mathbf{c}$ dengan vektor fungsi $\mathbf{u}(t)$, sehingga $\mathbf{x}_p(t) = \Phi(t)\mathbf{u}(t)$:
$$\mathbf{x}_p(t) = \Phi(t) \int \Phi(t)^{-1} \mathbf{f}(t)\, dt$$

Sehingga solusi umumnya:
$$\mathbf{x}(t) = \Phi(t)\mathbf{c} + \Phi(t) \int \Phi(t)^{-1} \mathbf{f}(t)\, dt$$

**3 Langkah Pengerjaan:**
1. Cari solusi homogen, lalu susun kolom-kolomnya menjadi matriks fundamental $\Phi(t)$ dan cari inversnya $\Phi(t)^{-1}$.
2. Hitung vektor integral $\mathbf{u}(t) = \int \Phi(t)^{-1} \mathbf{f}(t)\, dt$ (integralkan elemen per elemen).
3. Kalikan kembali di depan dengan $\Phi(t)$ untuk mendapat $\mathbf{x}_p(t) = \Phi(t)\mathbf{u}(t)$.

#### Contoh 4: Penerapan Lengkap Variasi Parameter (Dengan $\mathbf{f}(t)$ Mengandung $\sec t$)
Selesaikan $\mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}\mathbf{x} + \begin{bmatrix} 0 \\ \sec t \end{bmatrix}$.

1. **Susun matriks fundamental $\Phi(t)$ dari bagian homogen $\mathbf{x}' = A\mathbf{x}$:**
   Nilai eigen $A$: $\det(A - \lambda I) = \lambda^2 + 1 = 0 \implies \lambda = \pm i$, dengan vektor eigen $\begin{bmatrix} 1 \\ i \end{bmatrix}$.
   Dari $\begin{bmatrix} 1 \\ i \end{bmatrix}(\cos t + i\sin t)$, ambil bagian real dan imajiner sebagai dua solusi homogen bebas:
   $$\mathbf{x}_1(t) = \begin{bmatrix} \cos t \\ -\sin t \end{bmatrix}, \qquad \mathbf{x}_2(t) = \begin{bmatrix} \sin t \\ \cos t \end{bmatrix}$$
   Jejerkan menjadi **matriks fundamental**:
   $$\Phi(t) = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$$
2. **Hitung $\Phi(t)^{-1}$:**
   $\det \Phi(t) = \cos^2 t - (-\sin^2 t) = 1$, maka:
   $$\Phi(t)^{-1} = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$$
3. **Hitung $\mathbf{u}(t) = \int \Phi(t)^{-1}\mathbf{f}(t)\,dt$:**
   $$\Phi(t)^{-1}\mathbf{f}(t) = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}\begin{bmatrix} 0 \\ \sec t \end{bmatrix} = \begin{bmatrix} -\sin t \sec t \\ \cos t \sec t \end{bmatrix} = \begin{bmatrix} -\tan t \\ 1 \end{bmatrix}$$
   Integralkan tiap baris:
   $$\mathbf{u}(t) = \int \begin{bmatrix} -\tan t \\ 1 \end{bmatrix}\, dt = \begin{bmatrix} \ln|\cos t| \\ t \end{bmatrix}$$
4. **Rangkai solusi khusus $\mathbf{x}_p(t) = \Phi(t)\mathbf{u}(t)$ dan solusi umum:**
   $$\mathbf{x}_p(t) = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}\begin{bmatrix} \ln|\cos t| \\ t \end{bmatrix} = \begin{bmatrix} \cos t \ln|\cos t| + t\sin t \\ -\sin t \ln|\cos t| + t\cos t \end{bmatrix}$$
   $$\mathbf{x}(t) = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}\begin{bmatrix} c_1 \\ c_2 \end{bmatrix} + \begin{bmatrix} \cos t \ln|\cos t| + t\sin t \\ -\sin t \ln|\cos t| + t\cos t \end{bmatrix}$$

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

