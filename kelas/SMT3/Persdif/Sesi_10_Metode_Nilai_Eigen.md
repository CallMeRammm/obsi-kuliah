# Sesi 10 — Metode Nilai Eigen untuk Sistem Linear Homogen (§5.4)

> **Fokus Sesi:** Menyelesaikan sistem homogen berkoefisien konstan $\mathbf{x}' = A\mathbf{x}$ menggunakan nilai eigen ($\lambda$) dan vektor eigen ($\mathbf{v}$), untuk kasus akar real berbeda maupun akar kompleks sekawan.

---

## Gambaran Umum Sederhana

Pada PD tunggal $x' = ax$, solusinya berbentuk eksponensial $x(t) = c e^{at}$.
Untuk sistem matriks $\mathbf{x}' = A\mathbf{x}$, kita tebak bentuk yang persis sama, hanya saja koefisien pengalinya berupa vektor tetap $\mathbf{v}$:

$$\mathbf{x}(t) = \mathbf{v} e^{\lambda t}$$

Jika kita turunkan: $\mathbf{x}'(t) = \lambda \mathbf{v} e^{\lambda t}$.
Masukkan ke $\mathbf{x}' = A\mathbf{x}$:

$$\lambda \mathbf{v} e^{\lambda t} = A \mathbf{v} e^{\lambda t} \implies A\mathbf{v} = \lambda \mathbf{v} \iff (A - \lambda I)\mathbf{v} = \mathbf{0}$$

Supaya $\mathbf{v}$ bukan vektor nol ($\mathbf{v} \neq \mathbf{0}$), determinan matriks $(A - \lambda I)$ **harus nol**:

$$\det(A - \lambda I) = 0$$

Persamaan ini disebut **persamaan karakteristik**.

---

## 3 Langkah Praktis Metode Nilai Eigen (Teorema 1)

1. **Cari semua nilai eigen ($\lambda$):** Selesaikan $\det(A - \lambda I) = 0$.
2. **Cari vektor eigen ($\mathbf{v}$) untuk tiap $\lambda$:** Selesaikan $(A - \lambda I)\mathbf{v} = \mathbf{0}$. *(Tips: pilih angka bulat paling sederhana yang memenuhi persamaan, karena kelipatan vektor eigen tetap vektor eigen).*
3. **Gabungkan menjadi solusi umum:**
   $$\mathbf{x}(t) = c_1 \mathbf{v}_1 e^{\lambda_1 t} + c_2 \mathbf{v}_2 e^{\lambda_2 t} + \dots + c_n \mathbf{v}_n e^{\lambda_n t}$$

> **Catatan Teorema 1:** Jika semua $n$ nilai eigen $\lambda_1, \dots, \lambda_n$ **real dan berbeda**, maka vektor eigennya dijamin **bebas linear**! Anda tidak perlu pusing mengecek Wronskian lagi.

---

## Kasus 1: Nilai Eigen Real Berbeda

### Contoh 1: Langkah demi Langkah
Selesaikan sistem $\mathbf{x}' = \begin{bmatrix} 4 & 2 \\ 3 & -1 \end{bmatrix} \mathbf{x}$.

**Langkah 1 — Persamaan karakteristik:**
$$\det(A - \lambda I) = \det \begin{bmatrix} 4 - \lambda & 2 \\ 3 & -1 - \lambda \end{bmatrix} = (4 - \lambda)(-1 - \lambda) - (2)(3) = 0$$
$$\lambda^2 - 3\lambda - 4 - 6 = 0 \implies \lambda^2 - 3\lambda - 10 = 0 \implies (\lambda + 2)(\lambda - 5) = 0$$
Didapat dua nilai eigen real berbeda: $\lambda_1 = -2$ dan $\lambda_2 = 5$.

**Langkah 2 — Cari vektor eigen untuk masing-masing $\lambda$:**
- **Untuk $\lambda_1 = -2$:**
  $$(A - (-2)I)\mathbf{v} = \begin{bmatrix} 6 & 2 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$
  Kedua baris memberi persamaan yang sama: $3v_1 + v_2 = 0 \implies v_2 = -3v_1$.
  Pilih $v_1 = 1$, maka $v_2 = -3 \implies \mathbf{v}_1 = \begin{bmatrix} 1 \\ -3 \end{bmatrix}$.

- **Untuk $\lambda_2 = 5$:**
  $$(A - 5I)\mathbf{v} = \begin{bmatrix} -1 & 2 \\ 3 & -6 \end{bmatrix} \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$
  Dari baris pertama: $-v_1 + 2v_2 = 0 \implies v_1 = 2v_2$.
  Pilih $v_2 = 1$, maka $v_1 = 2 \implies \mathbf{v}_2 = \begin{bmatrix} 2 \\ 1 \end{bmatrix}$.

**Langkah 3 — Tulis solusi umum:**
$$\mathbf{x}(t) = c_1 \begin{bmatrix} 1 \\ -3 \end{bmatrix} e^{-2t} + c_2 \begin{bmatrix} 2 \\ 1 \end{bmatrix} e^{5t}$$

### Arti Geometri di Bidang Fase (Real Berbeda)
- Arah vektor eigen $\mathbf{v}_i$ adalah **lintasan garis lurus** di bidang fase.
- Jika $\lambda_i < 0$: faktor $e^{\lambda_i t} \to 0$, gerak **meluruh masuk** menuju titik asal $(0,0)$.
- Jika $\lambda_i > 0$: faktor $e^{\lambda_i t} \to \infty$, gerak **tumbuh menjauh** dari titik asal.
- **Tanda berbeda** (satu positif, satu negatif, seperti contoh di atas) $\implies$ **Titik Pelana (*Saddle Point*)**: lintasan masuk mendekat sepanjang arah negatif lalu berbelok menjauh mengikuti arah positif.
- **Tanda sama** (keduanya negatif atau keduanya positif) $\implies$ **Simpul (*Node*)**: semua lintasan menuju asal (stabil) atau menjauh dari asal (takstabil).

---

## Kasus 2: Nilai Eigen Kompleks Sekawan

Karena matriks $A$ berisi bilangan real, jika muncul akar kompleks, akarnya **selalu berpasangan sekawan**:
$$\lambda = p \pm qi \qquad (q \neq 0)$$

Kita tetap ingin **solusi akhir yang real** (tanpa huruf $i$). Caranya mudah sekali:
1. Ambil **satu saja** nilai eigen kompleks (misal $\lambda = p + qi$ atau $p - qi$) dan cari satu vektor eigen kompleksnya $\mathbf{v}$.
2. Bentuk solusi kompleks $\mathbf{z}(t) = \mathbf{v} e^{(p + qi)t}$ menggunakan rumus Euler:
   $$e^{(p + qi)t} = e^{pt}(\cos qt + i\sin qt)$$
3. Pisahkan bagian **Real** dan bagian **Imajiner** dari $\mathbf{z}(t)$:
   $$\mathbf{x}_1(t) = \text{Re}\big[\mathbf{z}(t)\big], \qquad \mathbf{x}_2(t) = \text{Im}\big[\mathbf{z}(t)\big]$$
4. Keduanya otomatis menjadi dua solusi real yang bebas linear! Gabungkan:
   $$\mathbf{x}(t) = c_1 \mathbf{x}_1(t) + c_2 \mathbf{x}_2(t)$$

### Arti Geometri Nilai Eigen Kompleks
- Bagian imajiner $q$ ($\cos qt, \sin qt$) membuat lintasan **berputar**.
- Bagian real $p$ ($e^{pt}$) mengatur ukuran jari-jari:
  - $p < 0$: mengecil $\implies$ **Spiral masuk** (stabil).
  - $p > 0$: membesar $\implies$ **Spiral keluar** (takstabil).
  - $p = 0$: ukuran tetap $\implies$ **Pusat (*Center*)**, berupa elips/lingkaran tertutup.

### Contoh 2: Nilai Eigen Kompleks (Contoh 3 di Slide)
Selesaikan sistem $\mathbf{x}' = \begin{bmatrix} 4 & -3 \\ 3 & 4 \end{bmatrix} \mathbf{x}$.

**Langkah 1 — Nilai eigen:**
$$\det \begin{bmatrix} 4 - \lambda & -3 \\ 3 & 4 - \lambda \end{bmatrix} = (4 - \lambda)^2 + 9 = 0 \implies (4 - \lambda)^2 = -9 \implies 4 - \lambda = \pm 3i$$
$$\lambda = 4 \pm 3i$$

**Langkah 2 — Pilih $\lambda = 4 - 3i$, cari $\mathbf{v}$:**
$$(A - (4 - 3i)I)\mathbf{v} = \begin{bmatrix} 3i & -3 \\ 3 & 3i \end{bmatrix} \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}$$
Baris pertama: $3i v_1 - 3 v_2 = 0 \implies v_2 = i v_1$.
Pilih $v_1 = 1$, maka $\mathbf{v} = \begin{bmatrix} 1 \\ i \end{bmatrix}$.

**Langkah 3 — Uraikan $\mathbf{v}e^{(4-3i)t}$ menjadi Real dan Imajiner:**
$$\mathbf{z}(t) = \begin{bmatrix} 1 \\ i \end{bmatrix} e^{4t}(\cos 3t - i\sin 3t) = e^{4t} \begin{bmatrix} \cos 3t - i\sin 3t \\ i\cos 3t - i^2\sin 3t \end{bmatrix}$$
Ingat $i^2 = -1$, sehingga $-i^2 \sin 3t = +\sin 3t$:
$$\mathbf{z}(t) = e^{4t} \begin{bmatrix} \cos 3t - i\sin 3t \\ \sin 3t + i\cos 3t \end{bmatrix} = e^{4t}\begin{bmatrix} \cos 3t \\ \sin 3t \end{bmatrix} + i \, e^{4t}\begin{bmatrix} -\sin 3t \\ \cos 3t \end{bmatrix}$$

Jadi dua solusi realnya:
$$\mathbf{x}_1(t) = e^{4t}\begin{bmatrix} \cos 3t \\ \sin 3t \end{bmatrix}, \qquad \mathbf{x}_2(t) = e^{4t}\begin{bmatrix} -\sin 3t \\ \cos 3t \end{bmatrix}$$

**Langkah 4 — Solusi umum:**
$$\mathbf{x}(t) = e^{4t} \begin{bmatrix} c_1 \cos 3t - c_2 \sin 3t \\ c_1 \sin 3t + c_2 \cos 3t \end{bmatrix}$$
*(Karena $p = 4 > 0$, potret fasenya berupa spiral keluar berlawanan arah jarum jam).*

---

## Penerapan Nilai Eigen di 3 Bidang Teknik

| Bidang | Peran Nilai Eigen ($\lambda$) & Vektor Eigen ($\mathbf{v}$) |
| :--- | :--- |
| **Elektro** | Menentukan frekuensi alami osilasi rangkaian ($\text{Im}(\lambda)$) dan laju redaman/peluruhan ($\text{Re}(\lambda)$). |
| **Informasi** | Menentukan kecepatan konvergensi algoritme iteratif (dikendalikan oleh nilai eigen dominan). |
| **Biomedis** | Menentukan laju pembersihan obat dari kompartemen tubuh dalam jangka waktu tertentu. |

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1: Nilai Eigen Real Berbeda
**Soal:** Selesaikan $\mathbf{x}' = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}\mathbf{x}$ dan tentukan jenis titik kritisnya.

**Pembahasan:**
1. $\det(A - \lambda I) = (1 - \lambda)^2 - 4 = \lambda^2 - 2\lambda - 3 = (\lambda - 3)(\lambda + 1) = 0 \implies \lambda_1 = 3,\; \lambda_2 = -1$.
2. Untuk $\lambda_1 = 3$: $\begin{bmatrix} -2 & 2 \\ 2 & -2 \end{bmatrix}\mathbf{v}_1 = \mathbf{0} \implies v_1 = v_2 \implies \mathbf{v}_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$.
3. Untuk $\lambda_2 = -1$: $\begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}\mathbf{v}_2 = \mathbf{0} \implies v_1 = -v_2 \implies \mathbf{v}_2 = \begin{bmatrix} 1 \\ -1 \end{bmatrix}$.
4. **Solusi umum:**
   $$\mathbf{x}(t) = c_1 \begin{bmatrix} 1 \\ 1 \end{bmatrix} e^{3t} + c_2 \begin{bmatrix} 1 \\ -1 \end{bmatrix} e^{-t}$$
   Karena kedua nilai eigen berbeda tanda ($3 > 0$ dan $-1 < 0$), titik asalnya adalah **titik pelana (*saddle*)** (takstabil).

### Latihan 2: Nilai Eigen Imajiner Murni
**Soal:** Selesaikan $\mathbf{x}' = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}\mathbf{x}$.

**Pembahasan:**
1. $\det\begin{bmatrix} -\lambda & -1 \\ 1 & -\lambda \end{bmatrix} = \lambda^2 + 1 = 0 \implies \lambda = \pm i$ ($p = 0, q = 1$).
2. Ambil $\lambda = i$: $\begin{bmatrix} -i & -1 \\ 1 & -i \end{bmatrix}\mathbf{v} = \mathbf{0} \implies v_1 - iv_2 = 0$. Pilih $v_1 = 1 \implies v_2 = \frac{1}{i} = -i$, jadi $\mathbf{v} = \begin{bmatrix} 1 \\ -i \end{bmatrix}$.
3. Uraikan $\mathbf{v}e^{it}$:
   $$\begin{bmatrix} 1 \\ -i \end{bmatrix}(\cos t + i\sin t) = \begin{bmatrix} \cos t + i\sin t \\ -i\cos t + \sin t \end{bmatrix} = \begin{bmatrix} \cos t \\ \sin t \end{bmatrix} + i\begin{bmatrix} \sin t \\ -\cos t \end{bmatrix}$$
4. **Solusi umum:**
   $$\mathbf{x}(t) = c_1 \begin{bmatrix} \cos t \\ \sin t \end{bmatrix} + c_2 \begin{bmatrix} \sin t \\ -\cos t \end{bmatrix}$$
   Lintasannya berbentuk **lingkaran tertutup (pusat / *center*)**.

---

## Ringkasan Cepat Sesi 10
- Cari $\lambda$ dari $\det(A - \lambda I) = 0$, lalu cari $\mathbf{v}$ dari $(A - \lambda I)\mathbf{v} = \mathbf{0}$.
- $\lambda$ real beda tanda $\rightarrow$ titik pelana; tanda sama $\rightarrow$ simpul.
- $\lambda = p \pm qi$ kompleks $\rightarrow$ ambil 1 $\lambda$, hitung $\text{Re}(\mathbf{v}e^{\lambda t})$ dan $\text{Im}(\mathbf{v}e^{\lambda t})$.
- $p < 0$ spiral masuk; $p > 0$ spiral keluar; $p = 0$ pusat (lingkaran/elips tertutup).

---

## Penjelasan Tambahan (FAQ): Mengapa Eigen Kompleks Sekawan Cukup Pakai Satu Nilai Eigen Saja?

Pertanyaan yang sangat bagus: *"Matriks $2 \times 2$ punya **2 nilai eigen** ($\lambda_1 = p + qi$ dan $\lambda_2 = p - qi$), tapi kenapa saat mencari solusi kita cuma memakai satu saja (misal yang $+qi$ saja atau $-qi$ saja)?"*

Singkatnya: **nilai eigen yang kedua tidak dibuang, melainkan informasinya sudah otomatis masuk ke bagian Real ($\text{Re}$) dan Imajiner ($\text{Im}$).** Berikut alasan lengkapnya secara sederhana:

### 1. Solusi Umum Sistem $2 \times 2$ Hanya Butuh 2 Solusi Real
Sistem $2 \times 2$ hanya memiliki **2 konstanta bebas** ($c_1$ dan $c_2$). Ketika kita memisahkan satu solusi kompleks $\mathbf{z}_1(t)$ menjadi bagian **Real** dan **Imajiner**:
$$\mathbf{z}_1(t) = \mathbf{x}_1(t) + i\,\mathbf{x}_2(t)$$
kita **sudah langsung mendapatkan 2 vektor solusi real** ($\mathbf{x}_1$ dan $\mathbf{x}_2$) yang bebas linear! Kalau kita hitung yang kedua lagi lalu ambil Real dan Imajinernya juga, nanti malah dapat 4 vektor (padahal 2 sudah cukup, sisanya pasti duplikat/kelipatan).

### 2. Mengapa Memisahkan $\text{Re}$ dan $\text{Im}$ Itu Sah Secara Matematis?
Karena matriks $A$ hanya berisi **bilangan real**:
- Jika $\mathbf{z}_1(t) = \mathbf{v}e^{(p+qi)t} = \mathbf{x}_1(t) + i\,\mathbf{x}_2(t)$ memenuhi $\mathbf{z}_1' = A\mathbf{z}_1$, masukkan ke persamaan:
  $$\mathbf{x}_1'(t) + i\,\mathbf{x}_2'(t) = A\mathbf{x}_1(t) + i\,A\mathbf{x}_2(t)$$
- Samakan sisi kiri dan kanan (bagian tanpa $i$ = tanpa $i$; bagian ber-$i$ = ber-$i$):
  $$\mathbf{x}_1'(t) = A\mathbf{x}_1(t) \quad \text{dan} \quad \mathbf{x}_2'(t) = A\mathbf{x}_2(t)$$
Artinya, **$\mathbf{x}_1(t)$ dan $\mathbf{x}_2(t)$ masing-masing otomatis adalah solusi real yang sah!**

### 3. Apa Hubungannya dengan Nilai Eigen Kedua ($\lambda_2 = p - qi$)?
Karena matriks $A$ real, nilai eigen kedua selalu **konjugat sekawan** dari yang pertama ($\lambda_2 = \overline{\lambda_1} = p - qi$), sehingga vektor eigen dan solusi kompleksnya pun pasti sekawannya:
$$\mathbf{z}_1(t) = \mathbf{x}_1(t) + i\,\mathbf{x}_2(t) \qquad \text{(dari } p + qi\text{)}$$
$$\mathbf{z}_2(t) = \mathbf{x}_1(t) - i\,\mathbf{x}_2(t) \qquad \text{(dari } p - qi\text{)}$$
Dari sifat superposisi (penjumlahan & pengurangan solusi tetap solusi):
- $\mathbf{x}_1(t) = \dfrac{\mathbf{z}_1(t) + \mathbf{z}_2(t)}{2}$
- $\mathbf{x}_2(t) = \dfrac{\mathbf{z}_1(t) - \mathbf{z}_2(t)}{2i}$

Terlihat jelas bahwa **$\mathbf{x}_1$ dan $\mathbf{x}_2$ sebenarnya adalah gabungan $\mathbf{z}_1$ (dari $+qi$) dan $\mathbf{z}_2$ (dari $-qi$)** yang sudah dihilangkan huruf $i$-nya!

### 4. Bolehkah Memilih yang Minus ($p - qi$) daripada yang Plus ($p + qi$)?
**Boleh banget — hasilnya sama persis!** Mengganti $+qi$ menjadi $-qi$ hanya membalik tanda pada bagian imajiner ($\mathbf{x}_2$ menjadi $-\mathbf{x}_2$), dan tanda minus itu langsung terserap ke dalam konstanta sembarang $c_2$.

**Bukti langsung pada Latihan 2** ($A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, $\lambda = \pm i$):
- Jika pakai $\lambda_1 = +i$: $\mathbf{v}_1 = \begin{bmatrix} 1 \\ -i \end{bmatrix} \implies \mathbf{z}_1(t) = \begin{bmatrix} \cos t \\ \sin t \end{bmatrix} + i\begin{bmatrix} \sin t \\ -\cos t \end{bmatrix}$
  $\implies \mathbf{x}(t) = c_1\begin{bmatrix} \cos t \\ \sin t \end{bmatrix} + c_2\begin{bmatrix} \sin t \\ -\cos t \end{bmatrix}$.
- Jika pakai $\lambda_2 = -i$: $(A+iI)\mathbf{v}_2 = \mathbf{0} \implies \mathbf{v}_2 = \begin{bmatrix} 1 \\ i \end{bmatrix}$, maka:
  $$\mathbf{z}_2(t) = \begin{bmatrix} 1 \\ i \end{bmatrix}(\cos t - i\sin t) = \begin{bmatrix} \cos t \\ \sin t \end{bmatrix} - i\begin{bmatrix} \sin t \\ -\cos t \end{bmatrix}$$
  $\implies \mathbf{x}(t) = c_1\begin{bmatrix} \cos t \\ \sin t \end{bmatrix} + c_2'\left(-\begin{bmatrix} \sin t \\ -\cos t \end{bmatrix}\right)$, yang **identik** dengan hasil $\lambda_1 = +i$ (cukup set $c_2 = -c_2'$)!

*(Itu juga sebabnya di **Contoh 2** di atas kita memilih $\lambda = 4 - 3i$, sedangkan di **Latihan 2** kita memilih $\lambda = +i$ — keduanya sama-sama benar, pilih saja yang hitungannya paling nyaman buat Anda!)*


