# Sesi 13 — Kesetimbangan, Kestabilan & Bidang Fase (§7.1–§7.2)

> **Fokus Sesi:** Memahami cara membaca perilaku sistem **taklinear** tanpa harus mencari rumus solusi eksaknya—mulai dari mencari titik kesetimbangan (titik kritis) pada 1 dimensi dan 2 dimensi, hingga mengenali 4 bentuk utama kestabilan di bidang fase.

---

## Gambaran Umum Sederhana

Pada bab-bab sebelumnya, sistem kita bersifat **linear** sehingga selalu ada rumus eksaknya. Di dunia nyata (seperti pertumbuhan populasi atau bandul berayun besar), persamaannya sering **taklinear** dan tidak punya rumus tertutup yang mudah.

Untungnya, kita tetap bisa menjawab pertanyaan terpentingnya secara **kualitatif** (lewat grafik dan arah gerak):
1. Di mana sistem bisa **berhenti diam** (titik setimbang)?
2. Kalau sistem digeser sedikit dari titik diam itu, apakah ia **kembali lagi (stabil)**, **kabur menjauh (takstabil)**, atau **berputar terus-menerus**?

---

## Subbab 1: Kesetimbangan dan Kestabilan 1 Dimensi (§7.1)

### 1. Sistem Otonom & Titik Kritis
Persamaan diferensial 1-D disebut **otonom** jika laju perubahannya hanya bergantung pada keadaan $x$, tidak bergantung langsung pada waktu $t$:

$$\frac{dx}{dt} = f(x)$$

**Titik kritis (*equilibrium*):** Nilai $x = c$ yang membuat laju perubahannya nol ($f(c) = 0$). Jika sistem dimulai tepat di $x = c$, sistem diam di situ selamanya: $x(t) \equiv c$.

### 2. Tiga Jenis Kestabilan
Bayangkan sebuah kelereng diletakkan di suatu titik setimbang $c$, lalu disentil sedikit ($x_0$ dekat dengan $c$):

| Jenis | Makna Sederhana | Definisi Matematis Ringkas |
| :--- | :--- | :--- |
| **Stabil** | Tidak kabur jauh-jauh dari $c$ | Untuk tiap $\epsilon > 0$, ada $\delta > 0$ sehingga $\|x_0 - c\| < \delta \implies \|x(t) - c\| < \epsilon$ ($\forall t > 0$) |
| **Stabil Asimtotik** | Tidak kabur, **dan akhirnya balik lagi ke $c$** | Stabil, **dan** $\lim_{t \to \infty} x(t) = c$ |
| **Takstabil** | Disentil sedikit saja langsung kabur menjauh | Ada solusi di dekat $c$ yang menjauh melampaui batas $\epsilon$ |

### 3. Visualisasi: Corong vs Pancuran
Cara paling gampang mengecek kestabilan titik kritis $c$ di 1-D adalah melihat tanda $f(x)$ di kiri dan kanan $c$ (atau cek turunan $f'(c)$):

- **Corong (*Funnel*) $\rightarrow$ Stabil Asimtotik ($f'(c) < 0$):**
  - Di kiri $c$ ($x < c$), $x' > 0$ (naik menuju $c$).
  - Di kanan $c$ ($x > c$), $x' < 0$ (turun menuju $c$).
  - Semua kurva solusi seolah "disedot" masuk ke garis $x = c$.

- **Pancuran (*Spout*) $\rightarrow$ Takstabil ($f'(c) > 0$):**
  - Di kiri $c$ ($x < c$), $x' < 0$ (turun menjauh).
  - Di kanan $c$ ($x > c$), $x' > 0$ (naik menjauh).
  - Kurva solusi seolah "memancar keluar" meninggalkan $x = c$.

### Contoh 1: Persamaan Populasi Logistik
$$\frac{dx}{dt} = kx(M - x), \qquad k, M > 0$$

1. **Cari titik kritis ($f(x) = 0$):**
   $kx(M - x) = 0 \implies x = 0$ dan $x = M$.
2. **Analisis tanda $x'$:**
   - Untuk $0 < x < M$: $x' > 0$ (populasi tumbuh naik ke $M$, paling cepat saat $x = M/2$).
   - Untuk $x > M$: $x' < 0$ (populasi terlalu padat, turun kembali ke $M$).
3. **Kesimpulan:**
   - $x = M$ (daya dukung lingkungan) adalah **corong $\rightarrow$ stabil asimtotik**.
   - $x = 0$ adalah **pancuran $\rightarrow$ takstabil** (asal ada sedikit individu $x_0 > 0$, populasi langsung tumbuh menjauhi $0$).

---

## Subbab 2: Bidang Fase 2 Dimensi (§7.2)

Sekarang kita naik ke 2 variabel yang saling memengaruhi:

$$\frac{dx}{dt} = F(x, y), \qquad \frac{dy}{dt} = G(x, y)$$

Karena otonom (tidak ada $t$ di $F$ dan $G$), **medan arah dan potret fase tidak pernah berubah sepanjang waktu**. Kemiringan kurva lintasan di setiap titik $(x, y)$ adalah:

$$\frac{dy}{dx} = \frac{G(x, y)}{F(x, y)}$$

### 1. Cara Mencari Titik Kritis 2-D
Titik kritis $(x^*, y^*)$ adalah titik di mana **kecepatan $x$ dan $y$ sama-sama nol** secara bersamaan:

$$F(x^*, y^*) = 0 \quad \text{DAN} \quad G(x^*, y^*) = 0$$

Secara grafik, ini adalah titik potong antara kurva $F(x, y) = 0$ dan kurva $G(x, y) = 0$.

#### Contoh 2: Mencari Titik Kritis (Perpotongan Kurva)
Cari semua titik kritis dari $x' = y - x^2$ dan $y' = x + y - 2$.

**Langkah:**
1. Dari $F = 0$: $y - x^2 = 0 \implies y = x^2$.
2. Dari $G = 0$: $x + y - 2 = 0 \implies y = 2 - x$.
3. Samakan kedua $y$:
   $$x^2 = 2 - x \implies x^2 + x - 2 = 0 \implies (x + 2)(x - 1) = 0$$
   Didapat $x = -2$ atau $x = 1$.
4. Hitung $y$ masing-masing:
   - $x = -2 \implies y = (-2)^2 = 4 \implies (-2, 4)$.
   - $x = 1 \implies y = (1)^2 = 1 \implies (1, 1)$.

Jadi hanya ada **2 titik kritis**: $(-2, 4)$ dan $(1, 1)$.

#### Contoh 3: Populasi Kelinci ($x$) dan Tupai ($y$)
Diketahui $x' = 14x - 2x^2 - xy$ dan $y' = 16y - 2y^2 - xy$.

Faktorkan kedua persamaan:
$$x(14 - 2x - y) = 0 \qquad \text{dan} \qquad y(16 - 2y - x) = 0$$
Kita pasangkan kondisi nol dari keduanya:
1. $x = 0$ dan $y = 0 \implies \mathbf{(0, 0)}$ (keduanya punah).
2. $x = 0$ dan $16 - 2y = 0 \implies \mathbf{(0, 8)}$ (hanya tupai hidup).
3. $14 - 2x = 0$ dan $y = 0 \implies \mathbf{(7, 0)}$ (hanya kelinci hidup).
4. $14 - 2x - y = 0$ dan $16 - 2y - x = 0$:
   Substitusi $x = 16 - 2y \implies 14 - 2(16 - 2y) - y = 0 \implies 3y = 18 \implies y = 6, \; x = 4 \implies \mathbf{(4, 6)}$ (hidup berdampingan).

### 2. Empat Jenis Titik Kritis di Bidang Fase

| Jenis Titik Kritis | Pola Lintasan di Sekitarnya | Kestabilan |
| :--- | :--- | :--- |
| **1. Simpul (*Node*)** | Semua lintasan masuk lurus/melengkung langsung ke titik (**penyerap / *sink***), atau semuanya keluar (**sumber / *source***). | Penyerap: **Stabil asimtotik**<br>Sumber: **Takstabil** |
| **2. Titik Pelana (*Saddle*)** | Lintasan mendekat dari satu arah, lalu berbelok menjauh ke arah lain (seperti pelana kuda). | Selalu **Takstabil** |
| **3. Spiral (*Spiral Point*)** | Lintasan berputar sambil masuk mengecil (**penyerap**) atau berputar sambil membesar keluar (**sumber**). | Penyerap: **Stabil asimtotik**<br>Sumber: **Takstabil** |
| **4. Pusat (*Center*)** | Lintasan berupa kurva tertutup (lingkaran/elips) mengelilingi titik kritis tanpa pernah menyentuhnya. | **Stabil** (tidak menjauh), tapi **TIDAK asimtotik** (tidak pernah masuk ke titik pusat) |

#### Contoh 4: Pegas Tanpa Redaman sebagai "Pusat"
Sistem gerak harmonik sederhana: $x' = y$, $y' = -\omega^2 x$ (di mana $x$ = posisi, $y$ = kecepatan).
Dari $\frac{dy}{dx} = \frac{-\omega^2 x}{y} \implies y\,dy + \omega^2 x\,dx = 0$, integralkan:
$$\frac{x^2}{C^2} + \frac{y^2}{\omega^2 C^2} = 1$$
Lintasannya berupa **elips tertutup** mengelilingi titik kritis $(0, 0)$ $\rightarrow$ titik asal adalah **pusat (*center*)** (stabil, bukan asimtotik).

### 3. Panduan Praktis: Bagaimana Cara Menentukan Jenis Titik Kritis?

Supaya tidak bingung saat ketemu soal ujian, ikuti alur singkat ini:

#### A. Untuk Sistem 1 Dimensi ($\frac{dx}{dt} = f(x)$)
Di 1-D tidak ada istilah Simpul/Pelana/Spiral/Pusat; cukup tentukan **Stabil Asimtotik** atau **Takstabil**:
1. Cari pembuat nol: $f(c) = 0$.
2. **Uji turunan $f'(c)$** (atau cek tanda $+/-$ di garis bilangan kiri & kanan $c$):
   - **$f'(c) < 0$** (kiri `+` kanan `-` $\implies \rightarrow c \leftarrow$) $\rightarrow$ **Stabil Asimtotik (Corong)**.
   - **$f'(c) > 0$** (kiri `-` kanan `+` $\implies \leftarrow c \rightarrow$) $\rightarrow$ **Takstabil (Pancuran)**.
   - **$f'(c) = 0$** $\rightarrow$ Wajib gambar garis bilangan kiri-kanan (bisa jadi *semi-stabil*, misalnya $x'=x^2$ di $x=0$ arahnya $\rightarrow 0 \rightarrow$).

#### B. Untuk Sistem 2 Dimensi ($x' = F(x, y),\; y' = G(x, y)$)
Setelah dapat titik kritis $(x^*, y^*)$ dari $F=0$ dan $G=0$, ada dua cara mengecek apakah titik itu **Simpul, Pelana, Spiral, atau Pusat**:

1. **Cara 1 — Nilai Eigen (Paling Ampuh, dipakai di Sesi 13–14):**
   - Jika sistem sudah linear $\mathbf{x}' = A\mathbf{x}$, langsung cari nilai eigen $\lambda_1, \lambda_2$ dari matriks $A$.
   - Jika sistem taklinear, hitung **Matriks Jacobi** $J(x^*, y^*) = \begin{bmatrix} \partial F/\partial x & \partial F/\partial y \\ \partial G/\partial x & \partial G/\partial y \end{bmatrix}$ lalu cari nilai eigennya:
     - **Real, tanda SAMA** ($-, -$ atau $+, +$) $\implies$ **Simpul (*Node*)** *(stabil asimtotik jika keduanya $<0$, takstabil jika $>0$)*.
     - **Real, BEDA tanda** ($+, -$ atau $\det < 0$) $\implies$ **Titik Pelana (*Saddle*)** *(selalu **takstabil**)*.
     - **Kompleks $p \pm qi$ dengan $p \neq 0$** $\implies$ **Spiral** *(stabil asimtotik jika $p < 0$, takstabil jika $p > 0$)*.
     - **Imajiner murni $\pm qi$ ($p = 0$)** $\implies$ **Pusat (*Center*)** *(stabil, bukan asimtotik; untuk taklinear perlu dicek lagi di Sesi 14)*.

2. **Cara 2 — Rumus Lintasan $\frac{dy}{dx} = \frac{G}{F}$ & Uji Arah Panah (Khusus Kasus Mudah):**
   - Seperti Contoh 4 di atas, integralkan $\frac{dy}{dx}$: kalau hasilnya persamaan **lingkaran/elips tertutup**, pasti **Pusat**.
   - Atau cek tanda $x'$ dan $y'$ di sekitar titik kritis: kalau di satu arah lintasan mendekat lalu di arah lain menjauh $\rightarrow$ **Pelana**.

---

## Penerapan di 3 Bidang Teknik

| Bidang | Makna Titik Kritis & Kestabilan |
| :--- | :--- |
| **Elektro** | Menentukan titik kerja (*operating point*) rangkaian taklinear (misal dioda/transistor) dan apakah titik itu tahan gangguan. |
| **Informasi** | Mencari titik kesetimbangan panjang antrean/kemacetan penyangga (*buffer*) pada jaringan komputer. |
| **Biomedis** | Menentukan tingkat populasi sel atau bakteri yang tunak (*steady*) di dalam tubuh. |

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1 (§7.1): Kestabilan 1-D dan Ledakan Waktu Hingga
**Soal:** Cari titik kritis $\frac{dx}{dt} = x^2 - 4$, tentukan kestabilannya, dan amati perilaku jika dimulai dari $x(0) = 3$.

**Pembahasan:**
1. **Titik kritis:** $x^2 - 4 = (x - 2)(x + 2) = 0 \implies x = -2$ dan $x = +2$.
2. **Uji tanda $f(x) = x^2 - 4$ (atau turunan $f'(x) = 2x$):**
   - Pada $x = -2$: $f'(-2) = -4 < 0$ (di kiri naik, di kanan turun) $\implies$ **corong $\rightarrow$ stabil asimtotik**.
   - Pada $x = +2$: $f'(2) = +4 > 0$ (di kiri turun, di kanan naik) $\implies$ **pancuran $\rightarrow$ takstabil**.
3. **Jika dimulai dari $x(0) = 3$:**
   Karena $3 > 2$, maka $x' > 0$ dan nilainya membesar sangat cepat:
   $$\int_{3}^{x} \frac{du}{u^2 - 4} = \int_{0}^{t} ds \implies \frac{1}{4}\ln\left(\frac{x-2}{x+2}\right) - \frac{1}{4}\ln\left(\frac{1}{5}\right) = t$$
   Saat $x \to \infty$, $\frac{x-2}{x+2} \to 1$ ($\ln 1 = 0$), sehingga $t \to \frac{1}{4}\ln 5 \approx 0{,}40$. Populasi/nilai **meledak menuju $\infty$** hanya dalam waktu sekitar $t \approx 0{,}40$!

### Latihan 2 (§7.2): Titik Kritis Bidang Fase 2-D
**Soal:** Tentukan semua titik kritis dari sistem $x' = x - y$ dan $y' = 1 - x^2$.

**Pembahasan:**
1. Set $x' = 0 \implies x - y = 0 \implies y = x$.
2. Set $y' = 0 \implies 1 - x^2 = 0 \implies x = 1$ atau $x = -1$.
3. Karena wajib memenuhi $y = x$:
   - Jika $x = -1$, maka $y = -1 \implies (-1, -1)$.
   - Jika $x = 1$, maka $y = 1 \implies (1, 1)$.
4. Jadi sistem hanya memiliki **2 titik kritis**: $(-1, -1)$ dan $(1, 1)$. *(Perhatian: jangan salah menuliskan 4 titik seperti $(1, -1)$ karena titik tersebut tidak memenuhi $x - y = 0$).*

### Latihan 3 (Sederhana — 1-D): Garis Bilangan & Uji Turunan
**Soal:** Tentukan titik kritis dan jenis kestabilan dari $\frac{dx}{dt} = x(x - 3)$.

**Pembahasan:**
1. **Cari titik kritis ($f(x) = 0$):**
   $$x(x - 3) = 0 \implies x = 0 \quad \text{atau} \quad x = 3$$
2. **Cek kestabilan (pakai turunan $f(x) = x^2 - 3x \implies f'(x) = 2x - 3$):**
   - Di **$x = 0$**: $f'(0) = 2(0) - 3 = -3 < 0 \implies$ **Stabil Asimtotik (Corong)**.
   - Di **$x = 3$**: $f'(3) = 2(3) - 3 = +3 > 0 \implies$ **Takstabil (Pancuran)**.
3. **Verifikasi cepat dengan garis bilangan:**
   - $x < 0$: $(-)(-)=+$ (panah $\rightarrow$)
   - $0 < x < 3$: $(+)(-)=-$ (panah $\leftarrow$)
   - $x > 3$: $(+)(+)=+$ (panah $\rightarrow$)
   - Arah panah: $\longrightarrow \mathbf{0} \longleftarrow \;\big|\; \longleftarrow \dots \longrightarrow \mathbf{3} \longrightarrow$. Terlihat jelas $0$ menarik panah dari dua sisi (stabil asimtotik) dan $3$ mendorong panah menjauh (takstabil).

### Latihan 4 (Sederhana — 2-D): Menentukan Pelana & Spiral
**Soal:** Cari titik kritis dan tentukan jenis serta kestabilannya untuk dua sistem sederhana berikut:
- **(a)** $x' = -2x,\; y' = 3y$
- **(b)** $x' = -x + 2y,\; y' = -2x - y$

**Pembahasan:**
- **Bagian (a):** $x' = -2x,\; y' = 3y$
  1. **Titik kritis:** $-2x = 0$ dan $3y = 0 \implies \mathbf{(0, 0)}$.
  2. **Matriks koefisien & nilai eigen:** $A = \begin{bmatrix} -2 & 0 \\ 0 & 3 \end{bmatrix}$. Karena matriks diagonal, nilai eigennya langsung terlihat: $\lambda_1 = -2$ dan $\lambda_2 = +3$.
  3. **Jenis & kestabilan:** Dua nilai eigen **real berbeda tanda** (arah $x$ masuk ke $0$, arah $y$ menjauh dari $0$) $\implies$ **Titik Pelana (*Saddle*), Takstabil**.
  *(Cek via kurva lintasan: $\frac{dy}{dx} = \frac{3y}{-2x} \implies y = Cx^{-3/2}$, berupa kurva hiperbola yang melengkung menjauhi titik asal!)*

- **Bagian (b):** $x' = -x + 2y,\; y' = -2x - y$
  1. **Titik kritis:** Dari $-x + 2y = 0 \implies x = 2y$, masuk ke $-2(2y) - y = -5y = 0 \implies y = 0, x = 0$. Titik kritis: **$(0, 0)$**.
  2. **Nilai eigen:** Matriks $A = \begin{bmatrix} -1 & 2 \\ -2 & -1 \end{bmatrix}$.
     $$\det(A - \lambda I) = (-1 - \lambda)^2 - (2)(-2) = (\lambda + 1)^2 + 4 = 0 \implies \lambda = -1 \pm 2i$$
  3. **Jenis & kestabilan:** Akar **kompleks** dengan bagian real $p = -1 < 0$ $\implies$ **Spiral Penyerap, Stabil Asimtotik** (berputar sambil mengecil menuju titik asal).

---

## Ringkasan Cepat Sesi 13
- **1-D ($\frac{dx}{dt}=f(x)$):** Titik kritis $f(c)=0$. Corong ($f'(c)<0$) = stabil asimtotik; Pancuran ($f'(c)>0$) = takstabil.
- **2-D ($x'=F, y'=G$):** Titik kritis adalah solusi serentak $F=0$ dan $G=0$.
- **4 tipe titik kritis:** Simpul, Pelana (selalu takstabil), Spiral, Pusat (stabil tapi tidak asimtotik).

