# Sesi 9 — Matriks dan Sistem Persamaan Diferensial Linear (§5.3)

> **Fokus Sesi:** Menuliskan sistem PD dalam bahasa matriks yang ringkas, mengulang operasi dasar matriks & turunan matriks, memahami prinsip superposisi, menguji kebebasan linear dengan Wronskian, serta menggunakan matriks fundamental untuk mencari solusi umum dan masalah nilai awal.

---

## Gambaran Umum Sederhana

Kalau sistem punya 2 persamaan, metode eliminasi masih terasa ringan. Bagaimana kalau ada 4, 10, atau 100 persamaan? Menulisnya satu per satu pasti melelahkan.

Solusinya adalah **notasi matriks**: seluruh sistem $n$ persamaan diringkas menjadi **satu baris saja**:

$$\mathbf{x}' = P(t)\mathbf{x} + \mathbf{f}(t)$$

Dengan bentuk ini, sifat-sifatnya hampir identik dengan PD orde 1 biasa, hanya saja angkanya diganti dengan vektor dan matriks!

---

## Subbab 1: Bahasa dan Operasi Dasar Matriks

### 1. Notasi Dasar
- **Matriks $A = [a_{ij}]$ berukuran $m \times n$:** Memiliki $m$ baris dan $n$ kolom.
- **Vektor kolom:** Matriks yang hanya punya 1 kolom ($n \times 1$), ditulis tebal seperti $\mathbf{x} = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}$.
- **Transpos ($A^T$):** Menukar baris menjadi kolom, dan kolom menjadi baris.

### 2. Operasi Matriks yang Sering Dipakai
1. **Penjumlahan & Pengurangan:** Syarat ukuran sama, jumlahkan elemen seletak.
2. **Perkalian Skalar:** $kA$ artinya mengalikan setiap elemen matriks $A$ dengan bilangan $k$.
3. **Perkalian Matriks ($C = AB$):**
   - **Syarat wajib:** Jumlah **kolom $A$** harus sama dengan jumlah **baris $B$**. Jika $A$ berukuran $m \times p$ dan $B$ berukuran $p \times n$, hasilnya $C$ berukuran $m \times n$.
   - **Rumus elemen:** $c_{ij} = \sum_{k=1}^{p} a_{ik} b_{kj}$ (baris ke-$i$ dari $A$ dikalikan kolom ke-$j$ dari $B$).
   - **Penting:** Secara umum, perkalian matriks **tidak komutatif** ($AB \neq BA$). Urutan jangan pernah ditukar sembarangan!

**Contoh Perkalian Matriks:**
$$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix} = \begin{bmatrix} 1(5)+2(7) & 1(6)+2(8) \\ 3(5)+4(7) & 3(6)+4(8) \end{bmatrix} = \begin{bmatrix} 19 & 22 \\ 43 & 50 \end{bmatrix}$$

### 3. Determinan & Invers Matriks $2 \times 2$
Untuk matriks $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$:
- **Determinan:** $\det(A) = |A| = ad - bc$.
- **Invers ($A^{-1}$):** Ada jika dan hanya jika $|A| \neq 0$ (*nonsingular*), dengan rumus cepat:

$$A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$$

*(Trik ingat: tukar diagonal utama $a \leftrightarrow d$, beri tanda minus pada diagonal samping $b, c$, lalu bagi dengan determinan.)*

**Contoh Invers:**
Diketahui $A = \begin{bmatrix} 6 & 8 \\ 5 & 7 \end{bmatrix}$.
1. $|A| = 6(7) - 8(5) = 42 - 40 = 2 \neq 0$.
2. $A^{-1} = \frac{1}{2} \begin{bmatrix} 7 & -8 \\ -5 & 6 \end{bmatrix} = \begin{bmatrix} 7/2 & -4 \\ -5/2 & 3 \end{bmatrix}$.

### 4. Turunan Matriks dan Vektor
Menurunkan matriks fungsi $A(t)$ dilakukan **elemen demi elemen**:
$$A'(t) = \frac{dA}{dt} = \left[ \frac{da_{ij}}{dt} \right]$$

Aturan hasil kali turunan tetap berlaku, **asal urutan matriks dijaga**:
$$\frac{d}{dt}(AB) = A'B + AB'$$

---

## Subbab 2: Sistem PD Linear dalam Bentuk Matriks

Bentuk umum sistem linear orde pertama:

$$\frac{d\mathbf{x}}{dt} = P(t)\mathbf{x} + \mathbf{f}(t)$$

- Jika $\mathbf{f}(t) \equiv \mathbf{0}$, disebut sistem **homogen**: $\mathbf{x}' = P(t)\mathbf{x}$.
- Jika $\mathbf{f}(t) \neq \mathbf{0}$, disebut sistem **takhomogen**.

**Contoh Penulisan Bentuk Matriks:**
Sistem dari Sesi 8:
$$x_1' = 4x_1 - 3x_2$$
$$x_2' = 6x_1 - 7x_2$$

Ditulis dalam matriks sebagai:
$$\mathbf{x}' = \begin{bmatrix} 4 & -3 \\ 6 & -7 \end{bmatrix} \mathbf{x}, \qquad \mathbf{x}(t) = \begin{bmatrix} x_1(t) \\ x_2(t) \end{bmatrix}$$

Dua solusi bebasnya adalah:
$$\mathbf{x}_1(t) = \begin{bmatrix} 3e^{2t} \\ 2e^{2t} \end{bmatrix}, \qquad \mathbf{x}_2(t) = \begin{bmatrix} e^{-5t} \\ 3e^{-5t} \end{bmatrix}$$

---

## Subbab 3: Prinsip Superposisi, Wronskian & Matriks Fundamental

### 1. Teorema 1: Prinsip Superposisi (Untuk Sistem Homogen)
Jika $\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_n$ adalah solusi-solusi dari sistem homogen $\mathbf{x}' = P(t)\mathbf{x}$, maka **kombinasi linearnya** juga pasti solusi:

$$\mathbf{x}(t) = c_1 \mathbf{x}_1(t) + c_2 \mathbf{x}_2(t) + \dots + c_n \mathbf{x}_n(t)$$

Secara geometri/aljabar, himpunan semua solusi sistem homogen $n \times n$ membentuk **ruang vektor berdimensi $n$**. Artinya, kita cukup mencari $n$ solusi yang **bebas linear** (*tidak saling kelipatan/kombinasi*).

### 2. Kebebasan Linear & Uji Wronskian (Teorema 2)
Bagaimana cara memastikan $n$ vektor solusi benar-benar berbeda (bebas linear)? Susun semua vektor solusi sebagai kolom sebuah matriks bujur sangkar, lalu hitung determinannya—inilah **Wronskian**:

$$W(t) = \det\big[\mathbf{x}_1(t) \;\; \mathbf{x}_2(t) \;\; \dots \;\; \mathbf{x}_n(t)\big]$$

**Sifat Ajaib "Semua atau Tidak Sama Sekali" (Teorema 2):**
Pada selang $I$ di mana $P(t)$ kontinu, hanya ada dua kemungkinan bagi Wronskian dari $n$ solusi:
- $W(t) = 0$ untuk **semua** $t \in I$ $\implies$ **bergantung linear** (gagal jadi basis).
- $W(t) \neq 0$ untuk **semua** $t \in I$ $\implies$ **bebas linear** (sah jadi basis solusi!).

> **Trik Ujian:** Anda **cukup menghitung Wronskian di 1 titik saja** (misalnya di $t = 0$)! Jika $W(0) \neq 0$, otomatis bebas linear di seluruh selang.

### 3. Teorema 3: Solusi Umum & Matriks Fundamental
Jika $\mathbf{x}_1, \dots, \mathbf{x}_n$ bebas linear, susun mereka menjadi **Matriks Fundamental** $X(t)$:

$$X(t) = \begin{bmatrix} \mathbf{x}_1(t) & \mathbf{x}_2(t) & \dots & \mathbf{x}_n(t) \end{bmatrix}$$

Maka:
1. **Solusi umum** sistem homogen cukup ditulis singkat:
   $$\mathbf{x}(t) = X(t)\mathbf{c}, \qquad \text{dengan } \mathbf{c} = \begin{bmatrix} c_1 \\ \vdots \\ c_n \end{bmatrix}$$
2. **Menyelesaikan Masalah Nilai Awal** $\mathbf{x}(a) = \mathbf{b}$:
   Karena $X(a)\mathbf{c} = \mathbf{b}$ dan $\det X(a) = W(a) \neq 0$, kita langsung peroleh:
   $$\mathbf{c} = X(a)^{-1}\mathbf{b} \implies \mathbf{x}(t) = X(t) X(a)^{-1}\mathbf{b}$$

---

## Penerapan Matriks Sistem di 3 Bidang Teknik

| Bidang | Makna Matriks $P(t)$ | Makna Vektor $\mathbf{f}(t)$ |
| :--- | :--- | :--- |
| **Elektro** | Parameter komponen pasif ($R, L, C$) pada kalang rangkaian | Sumber tegangan atau sumber arus luar |
| **Informasi** | Matriks probabilitas/laju penerusan paket antar-rute jaringan | Beban trafik baru yang masuk dari luar |
| **Biomedis** | Laju perpindahan & eliminasi obat antarkompartemen organ | Dosis infus atau suntikan obat dari luar |

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1: Aritmetika & Invers Matriks
**Soal:** Diketahui $A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$ dan $B = \begin{bmatrix} 1 & -1 \\ 0 & 2 \end{bmatrix}$. Hitunglah $AB$ dan $A^{-1}$.

**Pembahasan:**
1. Hitung $AB$:
   $$AB = \begin{bmatrix} 2(1)+1(0) & 2(-1)+1(2) \\ 1(1)+3(0) & 1(-1)+3(2) \end{bmatrix} = \begin{bmatrix} 2 & 0 \\ 1 & 5 \end{bmatrix}$$
2. Hitung $A^{-1}$:
   $$\det(A) = 2(3) - 1(1) = 5$$
   $$A^{-1} = \frac{1}{5} \begin{bmatrix} 3 & -1 \\ -1 & 2 \end{bmatrix}$$

### Latihan 2: Uji Wronskian
**Soal:** Periksa kebebasan linear dari vektor fungsi $\mathbf{x}_1(t) = \begin{bmatrix} e^{2t} \\ 2e^{2t} \end{bmatrix}$ dan $\mathbf{x}_2(t) = \begin{bmatrix} e^{-5t} \\ 3e^{-5t} \end{bmatrix}$ menggunakan Wronskian.

**Pembahasan:**
Susun keduanya menjadi matriks lalu hitung determinannya:
$$W(t) = \det \begin{bmatrix} e^{2t} & e^{-5t} \\ 2e^{2t} & 3e^{-5t} \end{bmatrix} = (e^{2t})(3e^{-5t}) - (e^{-5t})(2e^{2t}) = 3e^{-3t} - 2e^{-3t} = e^{-3t}$$
Karena $e^{-3t} \neq 0$ untuk semua $t$, maka $\mathbf{x}_1(t)$ dan $\mathbf{x}_2(t)$ **bebas linear**.

---

## Ringkasan Cepat Sesi 9
- Sistem linear $n \times n$: $\mathbf{x}' = P(t)\mathbf{x} + \mathbf{f}(t)$.
- Syarat perkalian matriks $AB$: kolom $A$ $=$ baris $B$; ingat $AB \neq BA$.
- Invers $2\times 2$: $\frac{1}{ad-bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$.
- Prinsip superposisi hanya berlaku untuk sistem **homogen**.
- Wronskian $W(t) = \det[\mathbf{x}_1 \;\dots\; \mathbf{x}_n]$: cukup cek $W(t_0) \neq 0$ di satu titik untuk membuktikan kebebasan linear.
- Matriks fundamental $X(t)$ membuat solusi IVP $\mathbf{x}(a)=\mathbf{b}$ menjadi $\mathbf{x}(t) = X(t)X(a)^{-1}\mathbf{b}$.

