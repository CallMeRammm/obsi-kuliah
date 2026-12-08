## Part 4: Transformasi Laplace Bagian 2 — Invers Laplace & Sifat-Sifatnya (Modul DDA 13)

### Hubungan dengan Materi Sebelumnya (Part 3)

Pada **Part 3 (DDA 12)**, kita telah mempelajari cara mengubah sinyal domain waktu $x(t)$ menjadi representasi bidang kompleks $X(s)$ beserta cara menentukan _Region of Convergence_ (ROC)-nya melalui 8 sifat dasar. Sekarang di **Part 4 (DDA 13)**, kita menjawab dua pertanyaan praktis berikutnya:

  

1. Bagaimana cara mengembalikan fungsi $X(s)$ dan ROC-nya kembali ke sinyal domain waktu $x(t)$ (**Invers Transformasi Laplace**)?
    
2. Bagaimana perubahan bentuk aljabar $X(s)$ dan pergeseran daerah ROC-nya jika sinyal $x(t)$ mengalami operasi matematis seperti pergeseran waktu, turunan, integral, atau konvolusi (**9 Sifat Transformasi Laplace**)?
    

### Subbab 4.1: Konsep & Rumus Invers Transformasi Laplace

#### Konsep & Pattern Utama

1. **Pola Penurunan dari Invers Fourier:** Karena $X(\sigma + j\omega)$ adalah Transformasi Fourier dari $x(t)e^{-\sigma t}$, kita bisa menerapkan rumus invers Fourier pada $X(\sigma + j\omega)$ lalu mengalikan kedua ruas dengan $e^{+\sigma t}$. Dengan menyubstitusikan $s = \sigma + j\omega$ dan $ds = j\,d\omega$, diperoleh pasangan lengkap **Persamaan Sintesis** dan **Persamaan Analisis** Transformasi Laplace:
    
    - **Persamaan Sintesis (Invers Laplace):** $x(t) = \frac{1}{2\pi j}\int_{\sigma - j\infty}^{\sigma + j\infty} X(s)e^{st}\,ds$
        
    - **Persamaan Analisis (Transformasi Laplace):** $X(s) = \int_{-\infty}^{\infty} x(t)e^{-st}\,dt$
        
2. **Makna Geometri pada Bidang-$s$:** Integral invers Laplace dievaluasi sepanjang garis vertikal $\text{Re}\{s\} = \sigma$ (dari $\omega = -\infty$ sampai $+\infty$) yang **wajib berada di dalam ROC**. Nilai $\sigma$ bebas dipilih selama garis vertikal tersebut masih berada di dalam area arsiran ROC.
    
3. **Pattern Praktis untuk Ujian (Hindari Integral Kontur!):** Menghitung integral kontur di bidang kompleks terlalu rumit untuk dikerjakan manual. Untuk fungsi rasional $X(s) = \frac{N(s)}{D(s)}$ (dengan derajat penyebut $D(s)$ lebih tinggi daripada pembilang $N(s)$), kita selalu menggunakan teknik **_Partial Fraction Expansion_ (PFE)** yang dipasangkan dengan informasi ROC.
    

### Subbab 4.2: Teknik _Partial Fraction Expansion_ (PFE) & Penentuan Arah Sinyal dari ROC

#### Pattern 5 Langkah Mengerjakan Invers Laplace Fungsi Rasional

1. **Cek Derajat Polinomial:** Pastikan pecahan bersifat _strictly proper_ ($\text{pangkat tertinggi } N(s) < \text{pangkat tertinggi } D(s)$). _(Catatan pengayaan ujian: jika pangkat $N(s) \ge D(s)$, lakukan pembagian polinomial bersusun terlebih dahulu sehingga muncul konstanta $C$ yang inversnya adalah $C\delta(t)$)._
    
2. **Faktorkan Penyebut $D(s)$:** Temukan seluruh lokasi _pole_ ($s = -a_i$).
    
3. **Uraikan Menjadi Pecahan Sederhana:**
    
    - Jika semua _pole_ berbeda (tunggal): $X(s) = \sum_{i=1}^{m} \frac{A_i}{s+a_i}$ (gunakan metode _cover-up_).
        
    - Jika ada _pole_ kembar orde-$r$: uraikan menjadi $\frac{A_1}{(s+a)^r} + \frac{A_2}{(s+a)^{r-1}} + \dots + \frac{A_r}{s+a}$ (gunakan _cover-up_ untuk pangkat tertinggi, lalu turunkan terhadap $s$ untuk koefisien berikutnya).
        
4. **Tentukan ROC Tiap Suku:** ROC masing-masing suku pecahan harus memuat (melingkupi) ROC total $X(s)$ yang diketahui di soal, dengan batas garis vertikal tepat di _pole_-nya masing-masing.
    
5. **Inverskan Tiap Suku Berdasarkan Arah ROC terhadap _Pole_-nya:**
    
    - Jika ROC berada di **sebelah kanan** _pole_ ($\text{Re}\{s\} > -a_i$) $\implies$ sinyal **_right-sided_**:
        
        $$\frac{A_i}{s+a_i} \xleftrightarrow{\mathcal{L}^{-1}} A_i e^{-a_i t}u(t)$$
        
    - Jika ROC berada di **sebelah kiri** _pole_ ($\text{Re}\{s\} < -a_i$) $\implies$ sinyal **_left-sided_** (perhatikan tanda minusnya!):
        
        $$\frac{A_i}{s+a_i} \xleftrightarrow{\mathcal{L}^{-1}} -A_i e^{-a_i t}u(-t)$$
        

#### Contoh A, B, dan C (Modul DDA 13): Satu Bentuk Aljabar, Tiga ROC Berbeda

Perhatikan bagaimana ekspresi aljabar yang sama persis yaitu $X(s) = \frac{1}{(s+1)(s+2)}$ menghasilkan tiga sinyal waktu yang sama sekali berbeda tergantung ROC-nya:

  

- **Langkah Awal (Berlaku untuk Contoh A, B, dan C):** Uraikan $X(s)$ menggunakan metode _cover-up_:
    
    $$X(s) = \frac{1}{(s+1)(s+2)} = \frac{A}{s+1} + \frac{B}{s+2}$$
    
    $$A = \left.\frac{1}{s+2}\right\vert{}_{s=-1} = \frac{1}{-1+2} = 1, \qquad B = \left.\frac{1}{s+1}\right\vert{}_{s=-2} = \frac{1}{-2+1} = -1$$
    
    Sehingga diperoleh bentuk pecahan parsial: $X(s) = \frac{1}{s+1} - \frac{1}{s+2}$ dengan _pole_ di $s = -1$ dan $s = -2$.
    
- **Contoh A — Jika diketahui ROC: $\text{Re}\{s\} > -1$**
    
    - Agar melingkupi $\text{Re}\{s\} > -1$, ROC untuk suku $\frac{1}{s+1}$ wajib $\text{Re}\{s\} > -1$ (di kanan _pole_ $-1$), dan ROC untuk suku $-\frac{1}{s+2}$ wajib $\text{Re}\{s\} > -2$ (di kanan _pole_ $-2$).
        
    - Karena keduanya berada di **kanan _pole_**, kedua suku adalah sinyal _right-sided_:
        
        $$x(t) = e^{-t}u(t) - e^{-2t}u(t) = \left[e^{-t} - e^{-2t}\right]u(t)$$
        
- **Contoh B — Jika diketahui ROC: $\text{Re}\{s\} < -2$**
    
    - Agar melingkupi $\text{Re}\{s\} < -2$, ROC untuk suku $\frac{1}{s+1}$ wajib $\text{Re}\{s\} < -1$ (di kiri _pole_ $-1$), dan ROC untuk suku $-\frac{1}{s+2}$ wajib $\text{Re}\{s\} < -2$ (di kiri _pole_ $-2$).
        
    - Karena keduanya berada di **kiri _pole_**, kedua suku adalah sinyal _left-sided_ (ingat muncul tanda negatif tambahan!):
        
        - $\frac{1}{s+1}$ ($\text{Re}\{s\} < -1$) $\implies -e^{-t}u(-t)$
            
        - $-\frac{1}{s+2}$ ($\text{Re}\{s\} < -2$) $\implies -\left(-e^{-2t}u(-t)\right) = +e^{-2t}u(-t)$
            
    - Hasil akhirnya adalah:
        
        $$x(t) = \left[-e^{-t} + e^{-2t}\right]u(-t)$$
        
- **Contoh C — Jika diketahui ROC: $-2 < \text{Re}\{s\} < -1$ (Bentuk Pita / _Two-Sided_)**
    
    - Agar melingkupi pita $-2 < \text{Re}\{s\} < -1$, suku $\frac{1}{s+1}$ harus memiliki ROC di kiri $-1$ ($\text{Re}\{s\} < -1 \implies$ _left-sided_), sedangkan suku $-\frac{1}{s+2}$ harus memiliki ROC di kanan $-2$ ($\text{Re}\{s\} > -2 \implies$ _right-sided_).
        
    - Hasil akhirnya merupakan gabungan sinyal kiri dan sinyal kanan (_two-sided_):
        
        $$x(t) = -e^{-t}u(-t) - e^{-2t}u(t)$$
        

### Subbab 4.3: Sembilan (9) Sifat Transformasi Laplace & Dampaknya pada ROC

Tabel berikut merangkum 9 sifat utama Transformasi Laplace dari modul beserta aturan perubahan ROC-nya (asumsikan $x(t) \leftrightarrow X(s)$ dengan ROC $R$):

  

|**No**|**Sifat**|**Domain Waktu**|**Domain-s**|**Perubahan ROC**|
|---|---|---|---|---|
|**1**|**Linearitas**|$ax_1(t) + bx_2(t)$|$aX_1(s) + bX_2(s)$|Minimal $R_1 \cap R_2$ (bisa meluas jika ada _pole-zero cancellation_)|
|**2**|**Pergeseran Waktu** (_Time Shifting_)|$x(t - t_0)$|$e^{-st_0}X(s)$|Tetap $R$ (tidak mengubah susunan _pole_/_zero_)|
|**3**|**Pergeseran di Kawasan-$s$**|$e^{s_0 t}x(t)$|$X(s - s_0)$|ROC bergeser ke kanan sebesar $\text{Re}\{s_0\}$ ($R + \text{Re}\{s_0\}$)|
|**4**|**Penskalaan Waktu** (_Time Scaling_)|$x(at)$|$\frac{1}{\Vert{}a\Vert{}}X\left(\frac{s}{a}\right)$|ROC diskalakan faktor $a$ ($R_1 = aR$)|
|**5**|**Konjugasi**|$x^*(t)$|$X^*(s^*)$|Tetap $R$ (jika $x(t)$ real, maka $X(s) = X^*(s^*)$)|
|**6**|**Konvolusi**|$x_1(t) * x_2(t)$|$X_1(s)X_2(s)$|Minimal $R_1 \cap R_2$ (bisa meluas jika ada _pole-zero cancellation_)|
|**7**|**Diferensiasi di Waktu**|$\frac{dx(t)}{dt}$|$sX(s)$|Minimal $R$ (bisa meluas jika _pole_ di $s=0$ terhapus oleh faktor $s$)|
|**8**|**Diferensiasi di Kawasan-$s$**|$-t\,x(t)$|$\frac{dX(s)}{ds}$|Tetap $R$|
|**9**|**Integrasi di Waktu**|$\int_{-\infty}^{t} x(\tau)\,d\tau$|$\frac{1}{s}X(s)$|Minimal $R \cap \{\text{Re}\{s\} > 0\}$|

#### Detail Penting & Contoh Penerapan Sifat (Contoh D, E, dan F Modul DDA 13)

1. **Fenomena _Pole-Zero Cancellation_ pada Linearitas & Konvolusi (Contoh D):**
    
    - **Soal:** Diketahui $x(t) = x_1(t) - x_2(t)$, dengan $X_1(s) = \frac{1}{s+1}$ ($\text{Re}\{s\} > -1$) dan $X_2(s) = \frac{1}{(s+1)(s+2)}$ ($\text{Re}\{s\} > -1$). Tentukan $X(s)$ dan ROC-nya.
        
    - **Pembahasan:** Secara irisan awal, $R_1 \cap R_2$ adalah $\text{Re}\{s\} > -1$. Namun saat dikurangkan:
        
        $$X(s) = \frac{1}{s+1} - \frac{1}{(s+1)(s+2)} = \frac{(s+2) - 1}{(s+1)(s+2)} = \frac{s+1}{(s+1)(s+2)} = \frac{1}{s+2}$$
        
        Faktor $(s+1)$ pada pembilang (_zero_ di $s=-1$) saling meniadakan dengan $(s+1)$ pada penyebut (_pole_ di $s=-1$). Karena _pole_ $s=-1$ hilang dan ROC harus dibatasi oleh _pole_ tersisa ($s=-2$), maka **ROC meluas ke kiri menjadi $\text{Re}\{s\} > -2$**.
        
2. **Diferensiasi di Kawasan-$s$ untuk Suku Berpangkat $t^n$ (Contoh E):**
    
    - Dari pasangan dasar $e^{-at}u(t) \leftrightarrow \frac{1}{s+a}$ ($\text{Re}\{s\} > -a$), terapkan Sifat 8 ($t\,x(t) \leftrightarrow -\frac{dX(s)}{ds}$):
        
        $$t e^{-at}u(t) \xleftrightarrow{\mathcal{L}} -\frac{d}{ds}\left[\frac{1}{s+a}\right] = \frac{1}{(s+a)^2}, \quad \text{Re}\{s\} > -a$$
        
    - Jika perkalian dengan $t$ diulang berkali-kali, diperoleh rumus umum yang sangat sering keluar di ujian:
        
        $$\frac{t^{n-1}}{(n-1)!}e^{-at}u(t) \xleftrightarrow{\mathcal{L}} \frac{1}{(s+a)^n}, \quad \text{Re}\{s\} > -a$$
        
3. **Invers Laplace dengan _Pole_ Kembar (Contoh F):**
    
    - **Soal:** Tentukan invers Transformasi Laplace dari $X(s) = \frac{2s^2+5s+5}{(s+1)^2(s+2)}$ untuk $\text{Re}\{s\} > -1$.
        
    - **Pembahasan Langkah demi Langkah:**
        
        1. **Bentuk PFE Akar Kembar:** Karena $(s+1)$ berpangkat dua, pecah menjadi tiga suku:
            
            $$X(s) = \frac{2s^2+5s+5}{(s+1)^2(s+2)} = \frac{A_1}{(s+1)^2} + \frac{A_2}{s+1} + \frac{B}{s+2}$$
            
        2. **Cari $B$ dan $A_1$ dengan _Cover-Up_:**
            
            $$B = \left.\frac{2s^2+5s+5}{(s+1)^2}\right\vert{}_{s=-2} = \frac{2(-2)^2 + 5(-2) + 5}{(-2+1)^2} = \frac{8 - 10 + 5}{1} = 3$$
            
            $$A_1 = \left.\frac{2s^2+5s+5}{s+2}\right\vert{}_{s=-1} = \frac{2(-1)^2 + 5(-1) + 5}{-1+2} = \frac{2 - 5 + 5}{1} = 2$$
            
        3. **Cari $A_2$ dengan Turunan terhadap $s$:** Kalikan kedua ruas dengan $(s+1)^2$, lalu turunkan terhadap $s$ sebelum menyubstitusikan $s = -1$:
            
            $$A_2 = \left.\frac{d}{ds}\left[\frac{2s^2+5s+5}{s+2}\right]\right\vert{}_{s=-1} = \left.\frac{(4s+5)(s+2) - (2s^2+5s+5)(1)}{(s+2)^2}\right\vert{}_{s=-1} = \frac{(1)(1) - (2)(1)}{1^2} = -1$$
            
        4. **Inverskan Tiap Suku:** Karena ROC $\text{Re}\{s\} > -1$ berada di sebelah kanan _pole_ $s=-1$ dan $s=-2$, semua suku bersifat _right-sided_:
            
            $$X(s) = \frac{2}{(s+1)^2} - \frac{1}{s+1} + \frac{3}{s+2} \implies x(t) = \left[2t e^{-t} - e^{-t} + 3e^{-2t}\right]u(t)$$
            
4. **Bukti Sifat Integrasi di Waktu (Sifat 9):** Mengintegralkan $x(t)$ dari $-\infty$ ke $t$ sama saja dengan mengonvolusikan $x(t)$ dengan fungsi undak satuan $u(t)$: $\int_{-\infty}^{t} x(\tau)\,d\tau = x(t) * u(t)$. Berdasarkan Sifat Konvolusi (Sifat 6) dan fakta bahwa $u(t) \leftrightarrow \frac{1}{s}$ dengan ROC $\text{Re}\{s\} > 0$, hasilnya langsung menjadi $\frac{1}{s}X(s)$ dengan ROC minimal $R \cap \{\text{Re}\{s\} > 0\}$.
    

### Subbab 4.4: Teorema Nilai Awal & Akhir serta Pasangan Dasar Penting

Sebagai pelengkap dari Tabel 9.1 dan Tabel 9.2 di akhir modul DDA 13, berikut adalah rumus siap pakai yang wajib kamu kuasai untuk sinyal kausal ($x(t) = 0$ untuk $t < 0$) tanpa impuls di $t = 0$:

  

- **Teorema Nilai Awal (_Initial-Value Theorem_):** $x(0^+) = \lim_{s \to \infty} sX(s)$
    
- **Teorema Nilai Akhir (_Final-Value Theorem_):** $\lim_{t \to \infty} x(t) = \lim_{s \to 0} sX(s)$ _(Catatan koreksi modul: pada slide Tabel 9.1 tertulis $\lim_{s\to\infty} sX(s)$, yang benar secara matematis untuk nilai akhir $t \to \infty$ adalah limit menuju **$s \to 0$** dengan syarat seluruh pole $sX(s)$ berada di setengah bidang kiri)_.
    
- **Pasangan Dasar Tambahan dari Tabel 9.2 (untuk $\text{Re}\{s\} > 0$ atau $\text{Re}\{s\} > -\alpha$):**
    
    - $[\cos(\omega_0 t)]u(t) \xleftrightarrow{\mathcal{L}} \frac{s}{s^2 + \omega_0^2}, \quad \text{Re}\{s\} > 0$
        
    - $[\sin(\omega_0 t)]u(t) \xleftrightarrow{\mathcal{L}} \frac{\omega_0}{s^2 + \omega_0^2}, \quad \text{Re}\{s\} > 0$
        
    - $[e^{-\alpha t}\cos(\omega_0 t)]u(t) \xleftrightarrow{\mathcal{L}} \frac{s+\alpha}{(s+\alpha)^2 + \omega_0^2}, \quad \text{Re}\{s\} > -\alpha$
        
    - $[e^{-\alpha t}\sin(\omega_0 t)]u(t) \xleftrightarrow{\mathcal{L}} \frac{\omega_0}{(s+\alpha)^2 + \omega_0^2}, \quad \text{Re}\{s\} > -\alpha$
        

Seluruh materi **Part 4 (Modul DDA 13)** telah selesai dibahas. Apakah ada bagian yang ingin kamu tanyakan atau dibuatkan **soal latihan tingkat menengah** (seperti soal PFE dengan _pole_ kembar atau pembagian polinomial _improper_), atau kamu siap mengetik **"lanjut"** untuk masuk ke **Part 5 (Transformasi Laplace Bagian 3: Analisis Kausalitas, Stabilitas, & Fungsi Alih Sistem LTI — Modul DDA 14)**?