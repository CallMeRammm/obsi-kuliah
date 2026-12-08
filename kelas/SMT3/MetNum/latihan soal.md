# Latihan Soal & Panduan Anti-Bingung: Kuadratur Gauss (Gauss-Legendre)

---

## Menjawab Kebingungan Utama: Pakai **Sigma ($\sum$)** atau **Integral ($\int$)**?

**Jawaban singkatnya:**
Untuk **menghitung soal integral**, Anda **SELALU memakai rumus SIGMA ($\sum$)**, **TIDAK PERLU menghitung integral ($\int$) secara manual lagi!**

Mengapa di catatan/buku ada dua rumus yang terlihat memakai $\int$ dan $\sum$? Karena fungsinya berbeda:

| Rumus yang Mana? | Bentuknya | Dipakai Kapan? |
| :--- | :--- | :--- |
| **1. Rumus SIGMA ($\sum$)** *(Alat Hitung Soal)* | $\displaystyle \int_{a}^{b} f(x)\,dx \approx \frac{b-a}{2}\sum_{i=1}^{n} w_i f(x_i)$ | **99% soal hitungan/ujian:** Saat soal menyuruh *"Hampiri/hitung nilai integral berikut dengan Kuadratur Gauss $n$ titik"*. Di sini Anda **cuma substitusi angka** $t_i, w_i$ dari tabel, hitung $f(x_i)$, lalu jumlahkan ($\sum$)! |
| **2. Persamaan INTEGRAL ($\int$)** *(Cara Menurunkan Tabel)* | $\displaystyle \int_{-1}^{1} t^k\,dt = \sum_{i=1}^{n} w_i t_i^k$ | **HANYA jika soal menyuruh membuktikan/menurunkan** dari mana angka tabel $t_i$ dan $w_i$ berasal (misal: *"Turunkan nilai titik $t_i$ dan bobot $w_i$ untuk Gauss $n = 2$"*). |

> **Analogi Sederhana:**
> - **$\int_{-1}^{1} t^k\,dt$** itu seperti proses **pabrik membuat kalkulator** (mencari nilai $t_i$ dan $w_i$ supaya rumus jadi akurat). Sekali ketemu, angkanya dicatat di tabel!
> - **$\sum w_i f(x_i)$** itu adalah **memakai kalkulatornya** untuk mengerjakan soal ujian dengan cepat tanpa perlu mengintegralkan fungsi rumitnya.

---

## Panduan Kilat 3 Langkah Mengerjakan Soal Hitungan (Pakai Sigma)

### Tabel Referensi Baku Gauss-Legendre (Selang $[-1, 1]$)

| Jumlah Titik ($n$) | Lokasi Titik ($t_i$) | Bobot ($w_i$) | Eksak Hingga Polinomial Derajat |
| :---: | :--- | :--- | :---: |
| **$1$** | $0$ | $2$ | $1$ (fungsi linear) |
| **$2$** | $-\frac{1}{\sqrt{3}} \approx -0{,}577350$<br>$+\frac{1}{\sqrt{3}} \approx +0{,}577350$ | $1$<br>$1$ | $3$ (fungsi kubik) |
| **$3$** | $-\sqrt{\frac{3}{5}} \approx -0{,}774597$<br>$0$<br>$+\sqrt{\frac{3}{5}} \approx +0{,}774597$ | $\frac{5}{9} \approx 0{,}555556$<br>$\frac{8}{9} \approx 0{,}888889$<br>$\frac{5}{9} \approx 0{,}555556$ | $5$ |

### Cek Batas Integralnya Terlebih Dahulu:
- **Kasus A — Batas sudah $[-1, 1]$:** Tidak usah ubah apa-apa! Langsung pakai rumus sigma:
  $$I \approx \sum_{i=1}^{n} w_i f(t_i) = w_1 f(t_1) + w_2 f(t_2) + \dots + w_n f(t_n)$$
- **Kasus B — Batas $[a, b]$ selain $[-1, 1]$ (misal $[0, 2]$ atau $[1, 3]$):** Wajib geser dulu titik $t_i$ menjadi $x_i$ dengan pemetaan:
  $$x_i = \frac{b - a}{2} t_i + \frac{a + b}{2}$$
  Lalu hitung hasilnya dengan rumus sigma dikali faktor lebar $\frac{b-a}{2}$:
  $$I \approx \frac{b - a}{2} \sum_{i=1}^{n} w_i f(x_i) = \frac{b - a}{2}\big[w_1 f(x_1) + w_2 f(x_2) + \dots + w_n f(x_n)\big]$$

---

## Latihan Soal Kuadratur Gauss & Pembahasan Lengkap

### Soal 1 (Level Dasar — Selang Baku $[-1, 1]$, Pakai Sigma Langsung)
Hitung nilai integral polinomial derajat 3 berikut menggunakan **Kuadratur Gauss-Legendre $2$ titik ($n = 2$)**:
$$I = \int_{-1}^{1} (2t^3 + 3t^2 + 4t + 1)\,dt$$
Bandingkan hasilnya dengan nilai eksak!

#### Pembahasan Soal 1
Karena batas integral **sudah $[-1, 1]$**, kita tidak perlu melakukan transformasi selang—langsung pakai **rumus sigma** dengan $t_1 = -0{,}577350$, $t_2 = +0{,}577350$, dan $w_1 = w_2 = 1$.

1. **Hitung nilai fungsi $f(t) = 2t^3 + 3t^2 + 4t + 1$ di masing-masing titik:**
   - Untuk $t_1 = -0{,}577350$:
     $$f(-0{,}577350) = 2(-0{,}577350)^3 + 3(-0{,}577350)^2 + 4(-0{,}577350) + 1$$
     $$= 2(-0{,}192450) + 3(0{,}333333) - 2{,}309401 + 1 = -0{,}694301$$
   - Untuk $t_2 = +0{,}577350$:
     $$f(+0{,}577350) = 2(0{,}192450) + 3(0{,}333333) + 2{,}309401 + 1 = 4{,}694301$$

2. **Jumlahkan dengan rumus sigma ($\sum_{i=1}^{2} w_i f(t_i)$):**
   $$I_{\text{Gauss}} \approx w_1 f(t_1) + w_2 f(t_2) = 1(-0{,}694301) + 1(4{,}694301) = \mathbf{4{,}000000}$$

3. **Bandingkan dengan nilai eksak:**
   $$I_{\text{eksak}} = \left[\frac{1}{2}t^4 + t^3 + 2t^2 + t\right]_{-1}^{1} = \left(\frac{1}{2}+1+2+1\right) - \left(\frac{1}{2}-1+2-1\right) = 4{,}5 - 0{,}5 = \mathbf{4}$$

**Kesimpulan:** Error = $0$ (**eksak!**), membuktikan bahwa Kuadratur Gauss $n = 2$ selalu eksak hingga polinomial derajat $2(2) - 1 = 3$.

---

### Soal 2 (Level Menengah — Selang Umum $[0, 2]$, Wajib Transformasi)
Hampiri nilai integral berikut menggunakan **Kuadratur Gauss $2$ titik ($n = 2$)**:
$$I = \int_{0}^{2} \frac{1}{1 + x^2}\,dx$$
Hitung error mutlaknya terhadap nilai eksak $\arctan(2) \approx 1{,}107149$.

#### Pembahasan Soal 2
Karena batasnya $[0, 2]$ (bukan $[-1, 1]$), kita transformasi terlebih dahulu dengan $a = 0$ dan $b = 2$.

1. **Siapkan rumus transformasi $x$ dan faktor pengali $\frac{b-a}{2}$:**
   $$\frac{b - a}{2} = \frac{2 - 0}{2} = 1, \qquad \frac{a + b}{2} = \frac{0 + 2}{2} = 1$$
   Jadi pemetaannya:
   $$x_i = 1 \cdot t_i + 1 = t_i + 1$$

2. **Petakan titik $t_i = \pm 0{,}577350$ menjadi $x_i$, lalu evaluasi $f(x) = \frac{1}{1 + x^2}$:**
   - $x_1 = -0{,}577350 + 1 = 0{,}422650 \implies f(x_1) = \dfrac{1}{1 + (0{,}422650)^2} = \dfrac{1}{1{,}178633} = 0{,}848441$
   - $x_2 = +0{,}577350 + 1 = 1{,}577350 \implies f(x_2) = \dfrac{1}{1 + (1{,}577350)^2} = \dfrac{1}{3{,}488033} = 0{,}286694$

3. **Masukkan ke rumus sigma Kuadratur Gauss ($w_1 = w_2 = 1$):**
   $$I_{\text{Gauss}} \approx \frac{b - a}{2}\big[w_1 f(x_1) + w_2 f(x_2)\big] = 1 \cdot \big[1(0{,}848441) + 1(0{,}286694)\big] = \mathbf{1{,}135135}$$

4. **Hitung error mutlak:**
   $$\text{Error} = |1{,}135135 - 1{,}107149| = \mathbf{0{,}027986}$$

---

### Soal 3 (Level Ujian — Kuadratur Gauss $3$ Titik pada Fungsi Trigonometri)
Hampiri nilai integral berikut menggunakan **Kuadratur Gauss $3$ titik ($n = 3$)** (ingat sudut dalam **radian**!):
$$I = \int_{0}^{\pi/2} \sin x\,dx$$
Bandingkan dengan nilai eksaknya ($I_{\text{eksak}} = 1$).

#### Pembahasan Soal 3
Diketahui $a = 0$, $b = \frac{\pi}{2} \approx 1{,}570796$.
Dari tabel untuk $n = 3$:
- $t_1 = -0{,}774597,\; w_1 = \frac{5}{9} \approx 0{,}555556$
- $t_2 = 0,\; w_2 = \frac{8}{9} \approx 0{,}888889$
- $t_3 = +0{,}774597,\; w_3 = \frac{5}{9} \approx 0{,}555556$

1. **Rumus transformasi selang:**
   $$\frac{b - a}{2} = \frac{\pi/2 - 0}{2} = \frac{\pi}{4} \approx 0{,}785398, \qquad \frac{a + b}{2} = \frac{\pi}{4} \approx 0{,}785398$$
   $$x_i = 0{,}785398\,t_i + 0{,}785398$$

2. **Hitung ketiga titik $x_i$ dan nilai $\sin(x_i)$ (mode radian):**
   - $x_1 = 0{,}785398(-0{,}774597) + 0{,}785398 = 0{,}177031 \implies \sin(x_1) = 0{,}176108$
   - $x_2 = 0{,}785398(0) + 0{,}785398 = 0{,}785398 \implies \sin(x_2) = 0{,}707107$
   - $x_3 = 0{,}785398(+0{,}774597) + 0{,}785398 = 1{,}393765 \implies \sin(x_3) = 0{,}984371$

3. **Masukkan ke rumus sigma Kuadratur Gauss:**
   $$I_{\text{Gauss}} \approx 0{,}785398\Big[0{,}555556(0{,}176108) + 0{,}888889(0{,}707107) + 0{,}555556(0{,}984371)\Big]$$
   $$= 0{,}785398\big[0{,}097838 + 0{,}628540 + 0{,}546873\big] = 0{,}785398(1{,}273251) = \mathbf{1{,}000008}$$

4. **Hitung error mutlak:**
   $$\text{Error} = |1{,}000008 - 1| = \mathbf{0{,}000008} \quad (8{,}1 \times 10^{-6})$$
   Hanya dengan $3$ evaluasi fungsi saja, hasilnya sudah akurat hingga 5 angka di belakang koma!

---

### Soal 4 (Kasus Khusus — Fungsi Tak Terdefinisi di Ujung Selang)
Perhatikan integral tak wajar berikut yang bernilai $\infty$ di $x = 0$ (nilai eksaknya $= 2$):
$$I = \int_{0}^{1} \frac{1}{\sqrt{x}}\,dx$$
Mengapa Aturan Trapesium dan Simpson gagal langsung menghitung integral ini, tetapi **Kuadratur Gauss $2$ titik** tetap bisa menghitungnya? Hitung hampiran Kuadratur Gauss $2$ titiknya!

#### Pembahasan Soal 4
- **Mengapa Trapesium/Simpson gagal?** Karena keduanya memakai titik ujung $x = 0$, padahal $f(0) = \frac{1}{\sqrt{0}}$ **tak terdefinisi (pembagian dengan nol)**!
- **Mengapa Kuadratur Gauss bisa?** Karena seluruh titik Gauss ($t_i$) selalu berada **di dalam** selang $(-1, 1)$, sehingga titik ujung $x = 0$ dan $x = 1$ **tidak pernah disentuh**.

1. **Transformasi selang $[0, 1]$ ($a = 0, b = 1$):**
   $$\frac{b - a}{2} = 0{,}5, \qquad \frac{a + b}{2} = 0{,}5 \implies x_i = 0{,}5t_i + 0{,}5$$

2. **Hitung $x_i$ dan $f(x_i) = \frac{1}{\sqrt{x_i}}$:**
   - $x_1 = 0{,}5(-0{,}577350) + 0{,}5 = 0{,}211325 \implies f(x_1) = \dfrac{1}{\sqrt{0{,}211325}} = 2{,}175328$
   - $x_2 = 0{,}5(+0{,}577350) + 0{,}5 = 0{,}788675 \implies f(x_2) = \dfrac{1}{\sqrt{0{,}788675}} = 1{,}126033$

3. **Hitung dengan rumus sigma:**
   $$I_{\text{Gauss}} \approx 0{,}5\big[1(2{,}175328) + 1(1{,}126033)\big] = 0{,}5(3{,}301361) = \mathbf{1{,}650680}$$
   *(Catatan: Errornya cukup besar yaitu $0{,}349320$ karena grafik $1/\sqrt{x}$ melengkung sangat tajam dekat $0$. Seperti di Contoh 3.5 Bab 3, cara terbaik untuk singularitas ini tetap mengganti variabel $x = u^2$ agar fungsinya mulus).*

---

### Soal 5 (Tipe Pembuktian — Kapan Kita Memakai Tanda Integral $\int$?)
Di sinilah peran tanda **integral ($\int$)** digunakan, yaitu saat **menurunkan titik/bobot** atau **menguji derajat keeksakan** suatu rumus Kuadratur Gauss:

1. Turunkan titik $t_1$ dan bobot $w_1$ untuk **Kuadratur Gauss $1$ titik ($n = 1$)** pada selang $[-1, 1]$ dengan memaksa rumus eksak untuk $f(t) = 1$ dan $f(t) = t$.
2. Untuk Kuadratur Gauss $2$ titik ($t = \pm 1/\sqrt{3}$, $w_1 = w_2 = 1$), buktikan bahwa rumus ini **tidak lagi eksak** pada polinomial derajat $4$, yaitu $f(t) = t^4$ pada $[-1, 1]$.

#### Pembahasan Soal 5
1. **Menurunkan Kuadratur Gauss $1$ titik ($2$ variabel tak diketahui: $w_1$ dan $t_1$):**
   Kita samakan integral eksak ($\int$) dengan rumus kuadratur ($\sum$) untuk $f(t) = 1$ dan $f(t) = t$:
   - Untuk $f(t) = 1$:
     $$\int_{-1}^{1} 1\,dt = w_1 \cdot 1 \implies \mathbf{w_1 = 2}$$
   - Untuk $f(t) = t$:
     $$\int_{-1}^{1} t\,dt = w_1 \cdot t_1 \implies 0 = 2 \cdot t_1 \implies \mathbf{t_1 = 0}$$
   *(Jadi rumus Gauss 1 titik adalah $I \approx 2f(0)$ — inilah Aturan Titik Tengah / Midpoint!)*

2. **Menguji batas derajat keeksakan Gauss $2$ titik pada $f(t) = t^4$:**
   - **Nilai integral eksak:**
     $$\int_{-1}^{1} t^4\,dt = \left[\frac{t^5}{5}\right]_{-1}^{1} = \frac{1}{5} - \left(-\frac{1}{5}\right) = \frac{2}{5} = \mathbf{0{,}400000}$$
   - **Nilai Kuadratur Gauss $2$ titik (pakai sigma):**
     $$I_{\text{Gauss}} = 1 \cdot \left(-\frac{1}{\sqrt{3}}\right)^4 + 1 \cdot \left(+\frac{1}{\sqrt{3}}\right)^4 = \frac{1}{9} + \frac{1}{9} = \frac{2}{9} \approx \mathbf{0{,}222222}$$
   - **Selisih (Error):** $|0{,}222222 - 0{,}400000| = 0{,}177778 \neq 0$.
   Terbukti bahwa Kuadratur Gauss $n = 2$ hanya eksak sampai derajat $2(2) - 1 = 3$, dan mulai memiliki error pada derajat $4$.
