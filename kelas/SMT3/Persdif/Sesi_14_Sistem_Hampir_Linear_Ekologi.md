# Sesi 14 — Sistem Hampir Linear, Pemangsa–Mangsa & Kompetitor (§7.3–§7.4)

> **Fokus Sesi:** Menentukan jenis & kestabilan titik kritis sistem **taklinear** dengan cara **linearisasi** menggunakan **Matriks Jacobi**, mengetahui kapan linearisasi bisa menipu (*borderline*), serta menerapkannya pada model ekologi Pemangsa–Mangsa (Lotka–Volterra) dan Persaingan dua spesies.

---

## Gambaran Umum Sederhana

Kalau kita melihat kurva melengkung dari jarak sangat dekat (*zoom in*), kurva itu tampak seperti **garis lurus**!
Sama halnya pada sistem taklinear $x' = f(x, y),\; y' = g(x, y)$: jika kita *zoom in* tepat di sekitar sebuah titik kritis $(x_0, y_0)$, perilaku sistem taklinear hampir sama persis dengan **sistem linear** yang dibentuk oleh turunan parsialnya (**Matriks Jacobi**).

Jadi, kita cukup:
1. Cari titik kritis $(x_0, y_0)$.
2. Hitung Matriks Jacobi $J(x_0, y_0)$.
3. Cari nilai eigen $\lambda$ dari $J(x_0, y_0)$ — langsung ketahuan jenis titik kritis & kestabilannya!

---

## Subbab 1: Sistem Hampir Linear & Matriks Jacobi (§7.3)

### 1. Proses Linearisasi
Misalkan $(x_0, y_0)$ adalah titik kritis ($f(x_0, y_0) = g(x_0, y_0) = 0$). Geser titik koordinat ke pusat dengan $u = x - x_0$ dan $v = y - y_0$.

Pendekatan linear di dekat $(x_0, y_0)$ adalah:

$$\begin{bmatrix} u' \\ v' \end{bmatrix} = J(x_0, y_0) \begin{bmatrix} u \\ v \end{bmatrix}$$

dengan **Matriks Jacobi**:

$$J(x, y) = \begin{bmatrix} \dfrac{\partial f}{\partial x} & \dfrac{\partial f}{\partial y} \\[8pt] \dfrac{\partial g}{\partial x} & \dfrac{\partial g}{\partial y} \end{bmatrix}$$

### 2. Tabel Klasifikasi dari Nilai Eigen $J(x_0, y_0)$

| Nilai Eigen $\lambda_1, \lambda_2$ | Jenis Titik Kritis | Kestabilan | Berlaku untuk Taklinear? |
| :--- | :--- | :--- | :--- |
| Real, tanda **sama**, keduanya $< 0$ | **Simpul Penyerap** | Stabil asimtotik | **Ya** (kecuali kasus kembar batas) |
| Real, tanda **sama**, keduanya $> 0$ | **Simpul Sumber** | Takstabil | **Ya** |
| Real, **beda tanda** ($\det J = \lambda_1\lambda_2 < 0$) | **Titik Pelana** | Takstabil | **Ya, pasti!** |
| Kompleks $p \pm qi$, $p < 0$ | **Spiral Penyerap** | Stabil asimtotik | **Ya, pasti!** |
| Kompleks $p \pm qi$, $p > 0$ | **Spiral Sumber** | Takstabil | **Ya, pasti!** |
| **Imajiner murni** ($\pm qi$, $p = 0$) | **Pusat (*Borderline*)** | Stabil (linear) | **HATI-HATI!** Bisa berubah! |

### 3. Peringatan Penting Kasus *Borderline* (Pusat / Eigen Kembar)
Untuk **Pusat ($\text{Re}(\lambda) = 0$)** atau **nilai eigen berulang**, suku taklinear kecil bisa mengalahkan bagian linear dan mengubah orbit tertutup menjadi spiral masuk atau spiral keluar!

**Contoh di Slide:**
$$x' = -y \mp x(x^2 + y^2), \qquad y' = x \mp y(x^2 + y^2)$$
Jika dilinearisasi di $(0, 0)$, suku berpangkat tiga hilang sehingga $J(0,0) = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} \implies \lambda = \pm i$ (**pusat**).
Padahal jika dicek dengan $r^2 = x^2 + y^2$:
$$\frac{d}{dt}(r^2) = 2(xx' + yy') = \mp 2r^4$$
- Pakai tanda **minus ($-$)**: $r$ mengecil $\rightarrow$ sebenarnya **spiral masuk (stabil asimtotik)**!
- Pakai tanda **plus ($+$)**: $r$ membesar $\rightarrow$ sebenarnya **spiral keluar (takstabil)**!

### Contoh 1: Klasifikasi 4 Titik Kritis dengan Matriks Jacobi
Analisis semua titik kritis sistem:
$$x' = 3x - x^2 - xy, \qquad y' = y + y^2 - 3xy$$

**Langkah 1 — Hitung Matriks Jacobi umum $J(x,y)$:**
- $f_x = 3 - 2x - y$, $\quad f_y = -x$
- $g_x = -3y$, $\quad g_y = 1 + 2y - 3x$

$$J(x, y) = \begin{bmatrix} 3 - 2x - y & -x \\ -3y & 1 + 2y - 3x \end{bmatrix}$$

**Langkah 2 — Evaluasi di tiap titik kritis:**
1. **Di $(0, 0)$:**
   $J(0, 0) = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix} \implies \lambda = 3,\; 1$ (keduanya $> 0$) $\implies$ **Simpul sumber (takstabil)**.
2. **Di $(0, -1)$:**
   $J(0, -1) = \begin{bmatrix} 4 & 0 \\ 3 & -1 \end{bmatrix} \implies \lambda = 4,\; -1$ (beda tanda) $\implies$ **Titik pelana (takstabil)**.
3. **Di $(3, 0)$:**
   $J(3, 0) = \begin{bmatrix} -3 & -3 \\ 0 & -8 \end{bmatrix} \implies \lambda = -3,\; -8$ (keduanya $< 0$) $\implies$ **Simpul penyerap (stabil asimtotik)**.
4. **Di $(1, 2)$:**
   $J(1, 2) = \begin{bmatrix} -1 & -1 \\ -6 & 2 \end{bmatrix}$.
   Cek cepat determinan: $\det J = (-1)(2) - (-1)(-6) = -8 < 0$. Karena $\lambda_1 \lambda_2 = \det J < 0$, pasti satu positif satu negatif $\implies$ **Titik pelana (takstabil)**.

---

## Subbab 2: Model Ekologi — Pemangsa–Mangsa & Kompetitor (§7.4)

### 1. Sistem Pemangsa–Mangsa (Lotka–Volterra)
Misalkan $x(t)$ = jumlah **mangsa** (misal kelinci), dan $y(t)$ = jumlah **pemangsa** (misal rubah):

$$\frac{dx}{dt} = x(a - py), \qquad \frac{dy}{dt} = y(-b + qx) \qquad (a, b, p, q > 0)$$

*(Arti fisis: tanpa pemangsa, mangsa tumbuh alami dengan laju $a$; tanpa mangsa, pemangsa mati kelaparan dengan laju $b$. Interaksi $xy$ merugikan mangsa $-pxy$ dan menguntungkan pemangsa $+qxy$).*

**Dua Titik Kritis & Sifatnya:**
1. **Kepunahan total $(0, 0)$:** $J(0,0) = \begin{bmatrix} a & 0 \\ 0 & -b \end{bmatrix} \implies \lambda = a,\; -b \implies$ **Titik pelana** (takstabil).
2. **Hidup berdampingan $\left(\dfrac{b}{q}, \dfrac{a}{p}\right)$:**
   $$J\left(\frac{b}{q}, \frac{a}{p}\right) = \begin{bmatrix} 0 & -pb/q \\ qa/p & 0 \end{bmatrix} \implies \lambda^2 + ab = 0 \implies \lambda = \pm i\sqrt{ab}$$
   Ini adalah **Pusat (*center*)**! Secara taklinear sistem ini bersifat **konservatif** (punya kurva tertutup eksak), sehingga populasi mangsa dan pemangsa terus **berosilasi secara periodik**:
   - **Mangsa ($x$) memuncak lebih dulu**, kemudian disusul oleh puncak populasi **pemangsa ($y$)**!

*Contoh angka di slide:* $x' = 0{,}005x(40 - y)$, $y' = 0{,}01y(x - 50) \implies$ titik pusat keseimbangan berada di $(50, 40)$.

---

### 2. Sistem Persaingan Dua Spesies (Kompetitor)
Dua spesies $x$ dan $y$ memperebutkan sumber daya yang sama (persaingan logistik terkopel):

$$\frac{dx}{dt} = x(a_1 - b_1 x - c_1 y), \qquad \frac{dy}{dt} = y(a_2 - b_2 y - c_2 x)$$

- $b_1, b_2$: hambatan **sesama jenis** (kepadatan populasi sendiri).
- $c_1, c_2$: hambatan **antarspesies** (persaingan dengan spesies lawan).

**Aturan Penentu Nasib Kedua Spesies (pada titik kritis hidup berdampingan):**

| Kondisi | Jenis Titik Berdampingan | Nasib Ekologi |
| :--- | :--- | :--- |
| **$b_1 b_2 > c_1 c_2$**<br>*(Persaingan sesama jenis lebih dominan daripada antarspesies)* | **Simpul Penyerap** (stabil asimtotik) | **Koeksistensi stabil:** Kedua spesies hidup berdampingan selamanya di titik kesetimbangan! |
| **$b_1 b_2 < c_1 c_2$**<br>*(Persaingan antarspesies lebih sengit daripada sesama jenis)* | **Titik Pelana** (takstabil) | **Pengecualian kompetitif:** Salah satu pasti menang dan yang lain punah, bergantung pada jumlah populasi awal! |

#### Contoh Perbandingan Dua Kasus dari Slide
1. **Kasus Damai ($b_1 b_2 > c_1 c_2$):**
   $x' = x(14 - 2x - y),\; y' = y(16 - 2y - x)$.
   Di sini $b_1 b_2 = (2)(2) = 4 > c_1 c_2 = (1)(1) = 1$.
   Titik kritis $(4, 6)$ adalah **simpul penyerap** $\rightarrow$ kedua spesies bertahan hidup bersama.

2. **Kasus Sengit ($b_1 b_2 < c_1 c_2$):**
   $x' = 14x - \frac{1}{2}x^2 - xy,\; y' = 16y - \frac{1}{2}y^2 - xy$.
   Di sini $b_1 b_2 = \left(\frac{1}{2}\right)\left(\frac{1}{2}\right) = \frac{1}{4} < c_1 c_2 = (1)(1) = 1$.
   Empat titik kritisnya:
   - $(0, 0)$: **Simpul sumber** (takstabil).
   - $(0, 32)$: **Simpul penyerap** (hanya $y$ hidup, $x$ punah).
   - $(28, 0)$: **Simpul penyerap** (hanya $x$ hidup, $y$ punah).
   - $(12, 8)$: **Titik pelana** (garis batas pemisah nasib kedua spesies).

---

## Penerapan di 3 Bidang Teknik

| Bidang | Aplikasi Sistem Hampir Linear |
| :--- | :--- |
| **Elektro** | Analisis sinyal kecil (*small-signal linearization*) di sekitar titik bias komponen taklinear. |
| **Informasi** | Model penyebaran *malware* atau persaingan paket/protokol dalam jaringan. |
| **Biomedis** | Dinamika sel imun vs patogen (mirip pemangsa–mangsa) atau persaingan antarsel. |

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1 (§7.3): Linearisasi & Uji *Borderline*
**Soal:** Tentukan semua titik kritis dan klasifikasinya untuk sistem $x' = y$, $y' = x^2 - 1$.

**Pembahasan:**
1. **Titik kritis:** $y = 0$ dan $x^2 - 1 = 0 \implies (-1, 0)$ dan $(1, 0)$.
2. **Matriks Jacobi:**
   $$J(x, y) = \begin{bmatrix} 0 & 1 \\ 2x & 0 \end{bmatrix}$$
3. **Evaluasi di $(1, 0)$:**
   $J(1, 0) = \begin{bmatrix} 0 & 1 \\ 2 & 0 \end{bmatrix} \implies \lambda^2 - 2 = 0 \implies \lambda = \pm\sqrt{2}$ (real beda tanda) $\implies$ **Titik pelana** (takstabil).
4. **Evaluasi di $(-1, 0)$:**
   $J(-1, 0) = \begin{bmatrix} 0 & 1 \\ -2 & 0 \end{bmatrix} \implies \lambda^2 + 2 = 0 \implies \lambda = \pm i\sqrt{2}$ (imajiner murni) $\implies$ **Pusat (*borderline*)** menurut linearisasi.
   *Cek kebenarannya pada sistem taklinear:* Sistem ini berasal dari $x'' = x^2 - 1$, yang punya fungsi energi kekekalan $\frac{1}{2}y^2 + V(x) = E$ dengan $V(x) = x - \frac{x^3}{3}$. Karena $V(x)$ mencapai minimum lokal di $x = -1$ ($V''(-1) = 2 > 0$), kontur energinya membentuk kurva tertutup sehingga $(-1, 0)$ **memang benar pusat**.

### Latihan 2 (§7.4): Lotka–Volterra
**Soal:** Tentukan titik kritis dan jenis kestabilannya untuk model pemangsa–mangsa $x' = 200x - 4xy$ dan $y' = -150y + 2xy$.

**Pembahasan:**
1. Faktorkan: $x(200 - 4y) = 0$ dan $y(-150 + 2x) = 0$.
   Didapat dua titik kritis: $(0, 0)$ dan $(75, 50)$ (karena $200/4 = 50$ dan $150/2 = 75$).
2. Matriks Jacobi:
   $$J(x, y) = \begin{bmatrix} 200 - 4y & -4x \\ 2y & -150 + 2x \end{bmatrix}$$
3. **Di $(0, 0)$:** $J(0, 0) = \begin{bmatrix} 200 & 0 \\ 0 & -150 \end{bmatrix} \implies \lambda = 200,\; -150$ $\implies$ **Titik pelana** (takstabil).
4. **Di $(75, 50)$:**
   $$J(75, 50) = \begin{bmatrix} 0 & -300 \\ 100 & 0 \end{bmatrix} \implies \lambda^2 + 30000 = 0 \implies \lambda = \pm 100\sqrt{3}\,i$$
   $\implies$ **Pusat** (kedua populasi berosilasi periodik saling susul).

---

## Ringkasan Cepat Sesi 14
- Linearisasi di $(x_0, y_0)$ memakai Matriks Jacobi $J = \begin{bmatrix} f_x & f_y \\ g_x & g_y \end{bmatrix}$.
- Cek tanda/jenis $\lambda$ dari $J$: Simpul ($\lambda$ real sama tanda), Pelana ($\lambda$ real beda tanda / $\det J < 0$), Spiral ($\text{Re}(\lambda)\neq 0$).
- **Pusat ($\text{Re}(\lambda)=0$)** bersifat *borderline*: linearisasi saja belum menjamin sistem taklinearnya tidak berubah menjadi spiral!
- **Lotka–Volterra:** $(0,0)$ pelana, $(b/q, a/p)$ pusat ($\lambda = \pm i\sqrt{ab}$), mangsa memuncak dulu baru pemangsa.
- **Kompetitor:** $b_1 b_2 > c_1 c_2 \rightarrow$ hidup berdampingan (simpul penyerap); $b_1 b_2 < c_1 c_2 \rightarrow$ satu punah (titik pelana).

---

## Tambahan: Contoh Soal Linearisasi Selain Menentukan Jenis Titik Kritis

Linearisasi tidak hanya dipakai untuk memberi label *simpul/pelana/spiral/pusat*, tetapi juga dipakai untuk **mendapatkan rumus pendekatan fungsi waktu $x(t), y(t)$**, **menghitung periode gerak**, dan **menganalisis perubahan di sekitar titik operasi**.

### Contoh Tambahan 1: Mencari Rumus Solusi & Periode Gerak (Bandul Sederhana)
**Soal:** Persamaan gerak bandul taklinear adalah:
$$\frac{d^2\theta}{dt^2} + \frac{g}{L}\sin\theta = 0$$
Jika bandul dilepas dari sudut kecil $\theta(0) = \theta_0$ dengan $\theta'(0) = 0$, tentukan rumus pendekatan sudut $\theta(t)$ dan periode ayunannya $T$.

**Pembahasan:**
1. Linearisasi $f(\theta) = \sin\theta$ di sekitar $\theta = 0$ (deret Taylor orde 1):
   $$\sin\theta \approx \sin(0) + \cos(0)\cdot\theta = \theta$$
2. Ganti $\sin\theta$ dengan $\theta$ sehingga menjadi PD linear berkoefisien konstan:
   $$\theta'' + \frac{g}{L}\theta = 0$$
3. Persamaan karakteristik $r^2 + \frac{g}{L} = 0 \implies r = \pm i\sqrt{\frac{g}{L}}$, sehingga solusi pendekatannya:
   $$\theta(t) \approx \theta_0 \cos\!\left(\sqrt{\frac{g}{L}}\,t\right)$$
4. Dari frekuensi sudut $\omega = \sqrt{\frac{g}{L}}$, langsung diperoleh **periode ayunan**:
   $$T = \frac{2\pi}{\omega} = 2\pi\sqrt{\frac{L}{g}}$$

---

### Contoh Tambahan 2: Memperkirakan Rumus Fungsi Waktu $x(t), y(t)$ dari Kondisi Awal
**Soal:** Diketahui sistem taklinear (tidak punya solusi tertutup):
$$x' = -x + y^2, \qquad y' = x - 2y + xy$$
Dengan syarat awal di dekat titik setimbang $(0, 0)$, yaitu $x(0) = 0{,}1$ dan $y(0) = 0$, perkirakan rumus hampiran $x(t)$ dan $y(t)$ untuk $t > 0$.

**Pembahasan:**
1. Hitung Matriks Jacobi:
   $$J(x, y) = \begin{bmatrix} -1 & 2y \\ 1 + y & -2 + x \end{bmatrix} \implies J(0, 0) = \begin{bmatrix} -1 & 0 \\ 1 & -2 \end{bmatrix}$$
2. Sistem linear pendekatannya di sekitar $(0, 0)$ adalah:
   $$x' \approx -x, \qquad y' \approx x - 2y$$
3. Selesaikan satu per satu dengan syarat awal $x(0) = 0{,}1,\; y(0) = 0$:
   - Dari $x' = -x \implies x(t) \approx 0{,}1e^{-t}$.
   - Masukkan ke $y' + 2y = 0{,}1e^{-t}$ (faktor integrasi $e^{2t}$):
     $$(e^{2t}y)' = 0{,}1e^t \implies e^{2t}y = 0{,}1e^t + C \implies y(t) = 0{,}1e^{-t} + Ce^{-2t}$$
   - Dari $y(0) = 0$: $0{,}1 + C = 0 \implies C = -0{,}1$.
4. **Hasil perkiraan solusi:**
   $$x(t) \approx 0{,}1e^{-t}, \qquad y(t) \approx 0{,}1(e^{-t} - e^{-2t})$$
   Misalnya saat $t = 1$, kita dapat langsung menaksir $x(1) \approx 0{,}1e^{-1}$ dan $y(1) \approx 0{,}1(e^{-1} - e^{-2})$.

---

### Contoh Tambahan 3: Menganalisis Respons Saat Masukan Dinaikkan Sedikit (Kendali / Teknik)
**Soal:** Ketinggian air $h(t)$ pada tangki bocor memenuhi:
$$\frac{dh}{dt} = f(h, u) = u - 2\sqrt{h}$$
di mana $u$ adalah debit aliran masuk. Pada kondisi normal $u_0 = 4$, tinggi air stabil di $h_0 = 4$ (karena $4 - 2\sqrt{4} = 0$). Jika debit masuk dinaikkan sedikit sebesar $\Delta u = 0{,}2$ (menjadi $u = 4{,}2$), berapa perkiraan tinggi air yang baru?

**Pembahasan:**
1. Gunakan penyimpangan kecil $\Delta h = h - 4$ dan $\Delta u = u - 4$, lalu hitung turunan parsial $f(h, u) = u - 2h^{1/2}$ di titik kerja $(h_0, u_0) = (4, 4)$:
   $$\frac{\partial f}{\partial h}\bigg|_{(4,4)} = -\frac{1}{\sqrt{h}}\bigg|_{h=4} = -\frac{1}{2}, \qquad \frac{\partial f}{\partial u}\bigg|_{(4,4)} = 1$$
2. Didapat PD linear untuk perubahan kecil $\Delta h$:
   $$\frac{d(\Delta h)}{dt} \approx -\frac{1}{2}\Delta h + \Delta u$$
3. Masukkan $\Delta u = 0{,}2$:
   $$\frac{d(\Delta h)}{dt} = -\frac{1}{2}\Delta h + 0{,}2$$
   Pada keadaan tunak baru ($\frac{d(\Delta h)}{dt} = 0$):
   $$-\frac{1}{2}\Delta h + 0{,}2 = 0 \implies \Delta h = 0{,}4$$
4. **Hasil:** Tinggi air baru naik sekitar $0{,}4$ satuan menjadi **$h \approx 4{,}4$**. *(Model linear inilah yang dipakai untuk merancang sistem kendali / PID pada proses taklinear).*

