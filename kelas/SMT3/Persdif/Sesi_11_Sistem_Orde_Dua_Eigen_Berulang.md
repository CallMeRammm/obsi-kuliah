# Sesi 11 — Sistem Orde Dua & Nilai Eigen Berulang (§5.5–§5.6)

> **Fokus Sesi:** Menyelesaikan sistem mekanis orde dua $M\mathbf{x}'' = K\mathbf{x}$ langsung menggunakan nilai eigen (tanpa mengubah ke sistem orde 1 ukuran $2n$), serta menangani kasus nilai eigen kembar (*complete* vs *defective*) memakai vektor eigen diperumum.

---

## Gambaran Umum Sederhana

Ada dua topik di sesi ini:
1. **Jalan pintas untuk sistem pegas-massa ($M\mathbf{x}'' = K\mathbf{x}$):** Daripada memecah 2 pegas menjadi 4 persamaan orde satu, kita bisa langsung mencari nilai eigen dari matriks $A = M^{-1}K$ ukuran $2 \times 2$ saja!
2. **Bagaimana jika $\det(A - \lambda I) = 0$ menghasilkan akar kembar?** Kalau jumlah vektor eigen yang ditemukan kurang dari kelipatannya (*defective*), kita butuh solusi kedua yang punya faktor $t e^{\lambda t}$ — persis seperti akar kembar di PD orde dua biasa!

---

## Subbab 1: Sistem Orde Dua ($M\mathbf{x}'' = K\mathbf{x}$) (§5.5)

### 1. Model Matriks Pegas-Massa
Untuk dua massa $m_1, m_2$ dengan pegas $k_1, k_2$:

$$M\mathbf{x}'' = K\mathbf{x}$$

dengan matriks massa $M$ (diagonal) dan matriks kekakuan $K$:

$$M = \begin{bmatrix} m_1 & 0 \\ 0 & m_2 \end{bmatrix}, \qquad K = \begin{bmatrix} -(k_1 + k_2) & k_2 \\ k_2 & -k_2 \end{bmatrix}$$

> **Cara cepat membaca matriks $K$:** Kolom ke-$j$ pada $K$ adalah gaya yang bekerja pada masing-masing massa jika massa ke-$j$ digeser $+1$ satuan sementara massa lainnya ditahan diam.

Dengan mengalikan kedua ruas dengan $M^{-1}$, sistem menjadi:

$$\mathbf{x}'' = A\mathbf{x}, \qquad \text{di mana } A = M^{-1}K$$

### 2. Cara Menyelesaikan $\mathbf{x}'' = A\mathbf{x}$
Tebak $\mathbf{x}(t) = \mathbf{v} e^{\alpha t} \implies \mathbf{x}''(t) = \alpha^2 \mathbf{v} e^{\alpha t}$.
Substitusi ke $\mathbf{x}'' = A\mathbf{x}$ menghasilkan:

$$A\mathbf{v} = \alpha^2 \mathbf{v}$$

Misalkan $\lambda = \alpha^2$, artinya $\lambda$ dan $\mathbf{v}$ adalah nilai eigen dan vektor eigen dari $A$!
Pada sistem pegas-massa yang stabil (berosilasi):
- Nilai eigen $A$ selalu **negatif**: $\lambda_i = -\omega_i^2 < 0$.
- Maka $\alpha = \pm \omega_i i$, dengan **frekuensi alami** $\omega_i = \sqrt{-\lambda_i}$.
- Dari rumus Euler, setiap pasangan $\lambda_i = -\omega_i^2$ menghasilkan solusi real:
  $$\mathbf{x}_i(t) = (a_i \cos \omega_i t + b_i \sin \omega_i t)\mathbf{v}_i$$
  *(di sini $a_i$ terkait posisi awal, dan $b_i$ terkait kecepatan awal).*

### 3. Teorema 1: Solusi Umum Sistem Orde Dua
Jika $A$ punya $n$ nilai eigen negatif berbeda $\lambda_1, \dots, \lambda_n$ ($\lambda_i = -\omega_i^2$), solusi umumnya adalah gabungan semua mode getaran:

$$\mathbf{x}(t) = \sum_{i=1}^{n} (a_i \cos \omega_i t + b_i \sin \omega_i t)\mathbf{v}_i$$

- **Kasus khusus $\lambda_0 = 0$ (tanpa pegas penahan ke dinding):** Muncul **mode hanyut (*drift mode*)** berbentuk $\mathbf{x}_0(t) = (a_0 + b_0 t)\mathbf{v}_0$ (benda bergerak bebas dengan kecepatan tetap).

### Contoh 1: Dua Pegas Terkopel
Selesaikan sistem:
$$\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix} \mathbf{x}'' = \begin{bmatrix} -150 & 50 \\ 50 & -50 \end{bmatrix} \mathbf{x}$$

**Langkah 1 — Hitung $A = M^{-1}K$:**
Baris 1 dibagi $m_1 = 2$, baris 2 dibagi $m_2 = 1$:
$$A = \begin{bmatrix} -75 & 25 \\ 50 & -50 \end{bmatrix}$$

**Langkah 2 — Cari nilai eigen dari $A$:**
$$\det(A - \lambda I) = (-75 - \lambda)(-50 - \lambda) - (25)(50) = 0$$
$$\lambda^2 + 125\lambda + 3750 - 1250 = 0 \implies \lambda^2 + 125\lambda + 2500 = 0 \implies (\lambda + 25)(\lambda + 100) = 0$$
Diperoleh $\lambda_1 = -25$ dan $\lambda_2 = -100$.

**Langkah 3 — Frekuensi alami & vektor eigen (mode getaran):**
- **Mode 1 ($\lambda_1 = -25$):**
  $\omega_1 = \sqrt{-(-25)} = 5$.
  $(A + 25I)\mathbf{v}_1 = \begin{bmatrix} -50 & 25 \\ 50 & -25 \end{bmatrix}\mathbf{v}_1 = \mathbf{0} \implies -2v_1 + v_2 = 0 \implies \mathbf{v}_1 = \begin{bmatrix} 1 \\ 2 \end{bmatrix}$.
  *(Kedua massa berayun **searah**, amplitudo massa 2 dua kali massa 1).*

- **Mode 2 ($\lambda_2 = -100$):**
  $\omega_2 = \sqrt{-(-100)} = 10$.
  $(A + 100I)\mathbf{v}_2 = \begin{bmatrix} 25 & 25 \\ 50 & 50 \end{bmatrix}\mathbf{v}_2 = \mathbf{0} \implies v_1 + v_2 = 0 \implies \mathbf{v}_2 = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$.
  *(Kedua massa berayun **berlawanan arah** dengan amplitudo sama).*

**Langkah 4 — Solusi umum:**
$$\mathbf{x}(t) = (a_1 \cos 5t + b_1 \sin 5t)\begin{bmatrix} 1 \\ 2 \end{bmatrix} + (a_2 \cos 10t + b_2 \sin 10t)\begin{bmatrix} 1 \\ -1 \end{bmatrix}$$

---

## Subbab 2: Nilai Eigen Berulang (§5.6)

Misalkan nilai eigen $\lambda$ muncul sebanyak $k$ kali (**multiplisitas = $k$**). Kita harus mengecek berapa banyak vektor eigen bebas linear yang bisa dihasilkan dari $(A - \lambda I)\mathbf{v} = \mathbf{0}$.

$$\text{Defect } (d) = \text{multiplisitas } (k) - \text{jumlah vektor eigen bebas linear}$$

Ada dua kemungkinan:

### Kemungkinan A: *Complete* ($d = 0$) — Vektor Eigen Cukup!
Jika akar kembar $k$ tetap menghasilkan $k$ vektor eigen bebas linear, kita tidak perlu trik tambahan apa pun—tinggal tulis seperti biasa!

#### Contoh 2: Kasus *Complete* ($3 \times 3$)
Diketahui $A = \begin{bmatrix} 9 & 4 & 0 \\ -6 & -1 & 0 \\ 6 & 4 & 3 \end{bmatrix}$.

**Langkah 1 — Mencari Persamaan Karakteristik $\det(A - \lambda I) = 0$:**
$$A - \lambda I = \begin{bmatrix} 9 - \lambda & 4 & 0 \\ -6 & -1 - \lambda & 0 \\ 6 & 4 & 3 - \lambda \end{bmatrix}$$
Lakukan ekspansi kofaktor sepanjang **kolom 3** (paling cepat karena dua entri pertamanya `0`):
$$\det(A - \lambda I) = (3 - \lambda) \begin{vmatrix} 9 - \lambda & 4 \\ -6 & -1 - \lambda \end{vmatrix} = (3 - \lambda)\big[(9 - \lambda)(-1 - \lambda) - (4)(-6)\big]$$
$$= (3 - \lambda)(\lambda^2 - 8\lambda - 9 + 24) = (3 - \lambda)(\lambda^2 - 8\lambda + 15) = (3 - \lambda)(\lambda - 5)(\lambda - 3) = 0$$
Atau bisa ditulis sebagai $(5 - \lambda)(3 - \lambda)^2 = 0$, sehingga nilai eigennya adalah:
- $\lambda_1 = 5$ (multiplisitas 1)
- $\lambda_2 = 3$ (multiplisitas 2 / kembar dua)

**Langkah 2 — Mencari Vektor Eigen untuk $\lambda_1 = 5$ secara Detail:**
Kurangi diagonal utama $A$ dengan $5$, lalu kalikan dengan $\mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix}$:
$$(A - 5I)\mathbf{v} = \begin{bmatrix} 4 & 4 & 0 \\ -6 & -6 & 0 \\ 6 & 4 & -2 \end{bmatrix}\begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

Tuliskan setiap baris menjadi 3 persamaan linear biasa:
1. **Baris 1:** $4v_1 + 4v_2 + 0v_3 = 0 \implies 4v_1 = -4v_2 \implies \mathbf{v_2 = -v_1}$
2. **Baris 2:** $-6v_1 - 6v_2 + 0v_3 = 0 \implies -6v_1 = 6v_2 \implies v_2 = -v_1$ *(persamaan yang sama dengan Baris 1, jadi tidak memberi informasi baru)*
3. **Baris 3:** $6v_1 + 4v_2 - 2v_3 = 0$

Sekarang **substitusikan hasil Baris 1 ($v_2 = -v_1$) ke Baris 3**:
$$6v_1 + 4(-v_1) - 2v_3 = 0$$
$$6v_1 - 4v_1 - 2v_3 = 0$$
$$2v_1 - 2v_3 = 0 \implies 2v_3 = 2v_1 \implies \mathbf{v_3 = v_1}$$

Jadi semua komponen bergantung pada satu variabel bebas $v_1$:
$$\mathbf{v} = \begin{bmatrix} v_1 \\ -v_1 \\ v_1 \end{bmatrix} = v_1 \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}$$
Pilih angka paling sederhana $v_1 = 1$, maka didapat:
$$\mathbf{v}_1 = \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}$$

**Langkah 3 — Mencari Vektor Eigen untuk $\lambda_2 = 3$ (Multiplisitas 2):**
Kurangi diagonal utama $A$ dengan $3$, misalkan $\mathbf{v} = \begin{bmatrix} a \\ b \\ c \end{bmatrix}$:
$$(A - 3I)\mathbf{v} = \begin{bmatrix} 6 & 4 & 0 \\ -6 & -4 & 0 \\ 6 & 4 & 0 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

Jika dijabarkan per baris:
- **Baris 1:** $6a + 4b + 0c = 0 \implies 3a + 2b = 0 \implies b = -\frac{3}{2}a$
- **Baris 2:** $-6a - 4b + 0c = 0$ *(kelipatan Baris 1)*
- **Baris 3:** $6a + 4b + 0c = 0$ *(sama dengan Baris 1)*

Perhatikan:
- Koefisien $c$ di semua baris adalah **`0`**, artinya nilai $c$ **bebas** diisi berapa saja!
- Persamaan $3a + 2b = 0$ memberi $b = -\frac{3}{2}a$, artinya $a$ juga **bebas**.
- Maka bentuk umum vektor eigennya:
  $$\mathbf{v} = \begin{bmatrix} a \\ -\frac{3}{2}a \\ c \end{bmatrix} = a \begin{bmatrix} 1 \\ -3/2 \\ 0 \end{bmatrix} + c \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}$$

Karena ada **2 variabel bebas ($a$ dan $c$)**, kita bisa menghasilkan **2 vektor eigen yang saling bebas linear**:
- **Pilih $a = 0,\; c = 1$** $\implies \mathbf{v}_2 = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}$
- **Pilih $a = 2,\; c = 0$** *(dipilih $a = 2$ agar $-\frac{3}{2}(2) = -3$ tidak menjadi pecahan)* $\implies \mathbf{v}_3 = \begin{bmatrix} 2 \\ -3 \\ 0 \end{bmatrix}$

Karena sudah ada 3 vektor eigen untuk matriks $3 \times 3$, solusi umumnya langsung selesai:
$$\mathbf{x}(t) = c_1 \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix} e^{5t} + c_2 \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} e^{3t} + c_3 \begin{bmatrix} 2 \\ -3 \\ 0 \end{bmatrix} e^{3t}$$

---

### Kemungkinan B: *Defective* ($d > 0$) — Vektor Eigen Kurang!

Bandingkan dua matriks berikut dari syarat awal $\mathbf{x}(0) = [1, 2]^T$:
- Matriks $\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}$ (*complete*): solusinya $\mathbf{x}(t) = \begin{bmatrix} 1 \\ 2 \end{bmatrix} e^{2t}$.
- Matriks $\begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ (*defective*): hanya punya 1 vektor eigen $\begin{bmatrix} 1 \\ 0 \end{bmatrix}$, sehingga muncul suku $t e^{2t}$: $x_1(t) = (1 + 2t)e^{2t}$, $x_2(t) = 2e^{2t}$.

#### Rumus & Algoritma Praktis untuk Kasus Kembar Dua ($k = 2$, $d = 1$)
Untuk mencari solusi kedua, kita tebak bentuk:
$$\mathbf{x}_2(t) = (\mathbf{v}_1 t + \mathbf{v}_2)e^{\lambda t}$$

Jika disubstitusikan ke $\mathbf{x}' = A\mathbf{x}$, didapat dua syarat berantai (**vektor eigen diperumum**):
1. $(A - \lambda I)\mathbf{v}_1 = \mathbf{0}$ ($\mathbf{v}_1$ adalah vektor eigen biasa).
2. $(A - \lambda I)\mathbf{v}_2 = \mathbf{v}_1$ (sehingga $(A - \lambda I)^2 \mathbf{v}_2 = \mathbf{0}$).

**Cara paling cepat anti-salah (Algoritma 3 Langkah untuk $2 \times 2$):**
1. Hitung matriks $B = A - \lambda I$.
2. Pilih sembarang vektor sederhana $\mathbf{v}_2$ yang **memenuhi $B^2 \mathbf{v}_2 = \mathbf{0}$ tetapi $B\mathbf{v}_2 \neq \mathbf{0}$** *(untuk $2 \times 2$ defective, $B^2$ selalu matriks nol $\mathbf{0}$, jadi cukup pilih $\mathbf{v}_2$ sederhana misalnya $[1,0]^T$ atau $[0,1]^T$ asalkan $B\mathbf{v}_2 \neq \mathbf{0}$)*.
3. Hitung $\mathbf{v}_1 = B\mathbf{v}_2 = (A - \lambda I)\mathbf{v}_2$.
4. Tulis dua solusi bebasnya:
   $$\mathbf{x}_1(t) = \mathbf{v}_1 e^{\lambda t}, \qquad \mathbf{x}_2(t) = (\mathbf{v}_1 t + \mathbf{v}_2)e^{\lambda t}$$

#### Contoh 3: Kasus *Defective*
Selesaikan $\mathbf{x}' = \begin{bmatrix} 1 & -3 \\ 3 & 7 \end{bmatrix}\mathbf{x}$.

**Langkah 1 — Nilai eigen:**
$$\det(A - \lambda I) = (1 - \lambda)(7 - \lambda) + 9 = \lambda^2 - 8\lambda + 16 = (\lambda - 4)^2 = 0 \implies \lambda = 4 \text{ (kembar)}$$

**Langkah 2 — Cek $B = A - 4I$:**
$$B = A - 4I = \begin{bmatrix} -3 & -3 \\ 3 & 3 \end{bmatrix}$$
Jika kita cari $(A-4I)\mathbf{v} = \mathbf{0}$, hanya didapat $v_1 + v_2 = 0$ (1 vektor eigen saja $\implies$ *defective*!). Cek $B^2 = \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}$.

**Langkah 3 — Pilih $\mathbf{v}_2$ dan hitung $\mathbf{v}_1 = B\mathbf{v}_2$:**
Pilih vektor paling mudah $\mathbf{v}_2 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$, lalu hitung:
$$\mathbf{v}_1 = B\mathbf{v}_2 = \begin{bmatrix} -3 & -3 \\ 3 & 3 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \begin{bmatrix} -3 \\ 3 \end{bmatrix} \neq \mathbf{0}$$

**Langkah 4 — Solusi umum:**
$$\mathbf{x}(t) = c_1 \begin{bmatrix} -3 \\ 3 \end{bmatrix} e^{4t} + c_2 \left(\begin{bmatrix} -3 \\ 3 \end{bmatrix} t + \begin{bmatrix} 1 \\ 0 \end{bmatrix}\right) e^{4t}$$
*(Catatan: karena $c_1, c_2$ sembarang, hasil akhir tetap ekuivalen dengan vektor eigen $[1, -1]^T$ dan $\mathbf{v}_2 = [-1/3, 0]^T$).*

---

## Penerapan di 3 Bidang Teknik

| Bidang | Aplikasi Sistem Orde Dua & Nilai Eigen Berulang |
| :--- | :--- |
| **Elektro** | Rangkaian LC terkopel dan kasus resonansi kritis pada sistem kendali/filter. |
| **Informasi** | Sinkronisasi *timer*/pewaktu jaringan dan kestabilan penyangga (*buffer*) terhubung. |
| **Biomedis** | Analisis getaran jaringan tubuh dan desain redaman pada kaki/tangan prostetik. |

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1 (§5.5): Sistem Orde Dua
**Soal:** Tentukan solusi umum dari $\mathbf{x}'' = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}\mathbf{x}$.

**Pembahasan:**
1. Cari nilai eigen $A = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$:
   $$\det(A - \lambda I) = (-2 - \lambda)^2 - 1 = \lambda^2 + 4\lambda + 3 = (\lambda + 1)(\lambda + 3) = 0$$
   Diperoleh $\lambda_1 = -1$ dan $\lambda_2 = -3$.
2. Untuk $\lambda_1 = -1 \implies \omega_1 = \sqrt{1} = 1$:
   $(A + I)\mathbf{v}_1 = \begin{bmatrix} -1 & 1 \\ 1 & -1 \end{bmatrix}\mathbf{v}_1 = \mathbf{0} \implies \mathbf{v}_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$.
3. Untuk $\lambda_2 = -3 \implies \omega_2 = \sqrt{3}$:
   $(A + 3I)\mathbf{v}_2 = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}\mathbf{v}_2 = \mathbf{0} \implies \mathbf{v}_2 = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$.
4. **Solusi umum:**
   $$\mathbf{x}(t) = (a_1 \cos t + b_1 \sin t)\begin{bmatrix} 1 \\ 1 \end{bmatrix} + (a_2 \cos \sqrt{3}t + b_2 \sin \sqrt{3}t)\begin{bmatrix} 1 \\ -1 \end{bmatrix}$$

### Latihan 2 (§5.6): Nilai Eigen Berulang *Defective*
**Soal:** Tentukan solusi umum dari $\mathbf{x}' = \begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}\mathbf{x}$.

**Pembahasan:**
1. Nilai eigen: $(3 - \lambda)^2 = 0 \implies \lambda = 3$ (kembar 2).
2. Matriks $B = A - 3I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$. Jelas hanya punya 1 vektor eigen bebas $\begin{bmatrix} 1 \\ 0 \end{bmatrix}$, dan $B^2 = \mathbf{0}$.
3. Pilih $\mathbf{v}_2 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}$ (supaya $B\mathbf{v}_2 \neq \mathbf{0}$), lalu hitung:
   $$\mathbf{v}_1 = (A - 3I)\mathbf{v}_2 = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}\begin{bmatrix} 0 \\ 1 \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$$
4. **Solusi umum:**
   $$\mathbf{x}(t) = c_1 \begin{bmatrix} 1 \\ 0 \end{bmatrix} e^{3t} + c_2 \left(\begin{bmatrix} 1 \\ 0 \end{bmatrix} t + \begin{bmatrix} 0 \\ 1 \end{bmatrix}\right) e^{3t}$$

---

## Ringkasan Cepat Sesi 11
- Sistem orde dua $\mathbf{x}'' = A\mathbf{x}$ dengan $\lambda = -\omega^2 < 0$ memberi solusi $(a\cos\omega t + b\sin\omega t)\mathbf{v}$, di mana $\omega = \sqrt{-\lambda}$.
- Nilai eigen kembar $k$: jika menghasilkan $k$ vektor eigen $\rightarrow$ *complete* (tulis seperti biasa).
- Jika vektor eigen kurang (*defective*, $k=2$) $\rightarrow$ pilih $\mathbf{v}_2$ sehingga $\mathbf{v}_1 = (A - \lambda I)\mathbf{v}_2 \neq \mathbf{0}$ (dan $(A - \lambda I)\mathbf{v}_1 = \mathbf{0}$), lalu pakai $(\mathbf{v}_1 t + \mathbf{v}_2)e^{\lambda t}$.

