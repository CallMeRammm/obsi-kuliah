## Part 2: Respons Frekuensi Sistem LTI dan Konsep Filter (Modul DDA 11)

### Hubungan dengan Materi Sebelumnya

Pada **Part 1 (DDA 10)**, kita melihat bahwa menyelesaikan persamaan diferensial orde-1 membutuhkan metode faktor integrasi, dan itu pun akan menjadi sangat rumit jika orde sistem meningkat ($N \ge 2$). Di **Part 2 (DDA 11)** ini, kita menjembatani **Transformasi Fourier Waktu Kontinu (CTFT)** dengan sistem LTI.

  

Ingat kembali sifat konvolusi CTFT: operasi konvolusi yang rumit di domain waktu ($y(t) = x(t) * h(t)$) berubah menjadi **perkalian aljabar sederhana** di domain frekuensi ($Y(j\omega) = H(j\omega)X(j\omega)$). Selain menyederhanakan perhitungan persamaan diferensial orde tinggi, pendekatan domain frekuensi ini membuka pintu utama rekayasa elektro: **perancangan filter** (_filtering_).

  

### Subbab 2.1: Eksponensial Kompleks sebagai _Eigenfunction_ Sistem LTI

#### Konsep & Pattern Utama

1. **Pola _Eigenfunction_ dan _Eigenvalue_:** Jika sebuah sistem LTI dengan tanggapan impuls $h(t)$ diberi sinyal masukan berbentuk eksponensial kompleks murni $x(t) = e^{j\omega t}$, maka keluarannya adalah sinyal eksponensial kompleks yang **sama persis**, hanya saja dikalikan dengan suatu konstanta skalar kompleks $H(j\omega)$:
    
    $$e^{j\omega t} \xrightarrow{\text{Sistem LTI}} H(j\omega)e^{j\omega t}$$
    
    - $e^{j\omega t}$ disebut sebagai **_eigenfunction_** dari sistem LTI (bentuk fungsinya tidak berubah setelah melewati sistem).
        
    - $H(j\omega) = \int_{-\infty}^{\infty} h(\tau)e^{-j\omega \tau}\,d\tau$ disebut sebagai **_eigenvalue_** sekaligus **Respons Frekuensi** (_Frequency Response_) sistem, yang tidak lain adalah hasil Transformasi Fourier dari tanggapan impuls $h(t)$.
        
2. **Pola Superposisi untuk Kombinasi Linear & Deret Fourier:** Karena sistem bersifat linear, jika sinyal masukan terdiri dari penjumlahan beberapa komponen eksponensial kompleks (seperti Deret Fourier $x(t) = \sum_{k=-\infty}^{\infty} a_k e^{jk\omega_0 t}$), sistem cukup mengalikan masing-masing koefisien frekuensinya dengan nilai $H(jk\omega_0)$ yang bersesuaian:
    
    $$y(t) = \sum_{k=-\infty}^{\infty} a_k H(jk\omega_0) e^{jk\omega_0 t}$$
    

### Subbab 2.2: Sistem Kaskade dan Syarat Eksistensi Respons Frekuensi

#### Konsep & Pattern Utama

1. **Pola Sistem Kaskade (Seri):** Jika dua sistem LTI ($h_1(t)$ dan $h_2(t)$) dirangkai secara kaskade (seri), tanggapan impuls totalnya di domain waktu adalah konvolusi $h(t) = h_1(t) * h_2(t)$. Di domain frekuensi, operasi ini menjadi perkalian biasa:
    
    $$H(j\omega) = H_1(j\omega) H_2(j\omega)$$
    
    Karena perkalian bersifat komutatif ($H_1 H_2 = H_2 H_1$), urutan dua sistem LTI yang dikaskadekan boleh ditukar tanpa mengubah keluaran akhirnya.
    
2. **Pola Syarat Eksistensi $H(j\omega)$ & Stabilitas BIBO:** Agar integral Transformasi Fourier $H(j\omega) = \int_{-\infty}^{\infty} h(t)e^{-j\omega t}\,dt$ konvergen (bernilai berhingga), $h(t)$ harus memenuhi **Kondisi Dirichlet**. Kondisi Dirichlet pertama menyatakan bahwa $h(t)$ harus **terintegralkan secara mutlak** (_absolutely integrable_):
    
    $$\int_{-\infty}^{\infty} \vert{}h(t)\vert{}\,dt < \infty$$
    
    Syarat matematis ini **identik dengan syarat kestabilan BIBO** (_Bounded-Input Bounded-Output_) sistem LTI. Artinya, sistem LTI yang stabil (dan memenuhi syarat Dirichlet 2 & 3) dijamin memiliki respons frekuensi $H(j\omega)$. _(Catatan: Sistem yang berada di batas stabilitas seperti integrator tetap bisa memiliki $H(j\omega)$ jika melibatkan fungsi impuls $\delta(\omega)$)_.
    

#### Contoh Dasar Respons Frekuensi (Contoh 1 – 3 Modul DDA 11)

- **Contoh 1 (Sistem Penunda Waktu / _Time Delay_):** Jika $h(t) = \delta(t - t_0)$, maka CTFT-nya menghasilkan $H(j\omega) = e^{-j\omega t_0}$. Untuk sembarang masukan $X(j\omega)$, keluarannya menjadi $Y(j\omega) = e^{-j\omega t_0}X(j\omega)$, yang jika diinverskan menghasilkan $y(t) = x(t - t_0)$.
    
- **Contoh 2 (Sistem Diferensiator):** Jika sistem melakukan operasi turunan $y(t) = \frac{dx(t)}{dt}$, berdasarkan sifat diferensiasi CTFT diperoleh $Y(j\omega) = j\omega X(j\omega)$. Maka respons frekuensinya adalah $H(j\omega) = \frac{Y(j\omega)}{X(j\omega)} = j\omega$.
    
- **Contoh 3 (Sistem Integrator):** Jika sistem melakukan operasi integral $y(t) = \int_{-\infty}^{t} x(\tau)\,d\tau$, saat diberi masukan impuls $x(t) = \delta(t)$, tanggapan impulsnya adalah fungsi undak satuan $h(t) = u(t)$. Berdasarkan sifat integrasi CTFT ($\mathcal{F}\{\int_{-\infty}^t x(\tau)d\tau\} = \frac{1}{j\omega}X(j\omega) + \pi X(0)\delta(\omega)$) dengan $X(j\omega) = 1$, respons frekuensi integrator adalah:
    
    $$H(j\omega) = \frac{1}{j\omega} + \pi\delta(\omega)$$
    

### Subbab 2.3: Konsep _Filtering_ dan Filter Selektif Frekuensi Ideal

#### Konsep & Pattern Utama

_Filtering_ adalah proses memodifikasi amplitudo/fasa relatif dari komponen frekuensi tertentu dalam suatu sinyal, atau menghilangkan komponen frekuensi yang tidak diinginkan. Berdasarkan tujuannya, filter dibagi menjadi dua kategori utama:

  

|**Jenis Filter**|**Tujuan & Cara Kerja**|**Contoh Aplikasi**|
|---|---|---|
|**Frequency-Shaping Filter**|Mengubah bentuk spektrum frekuensi secara bertahap (menguatkan atau melemahkan rentang tertentu) tanpa memotongnya secara ekstrem.|1. **Audio Equalizer:** Mengatur penguatan _bass_ (frekuensi rendah) dan _treble_ (frekuensi tinggi) dalam skala desibel ($\text{dB} = 20\log_{10}\vert{}H(j\omega)\vert{}$).<br><br>  <br>  <br><br>2. **Filter Diferensiator ($H(j\omega) = j\omega$):** Karena $\vert{}H(j\omega)\vert{} = \vert{}\omega\vert{}$, frekuensi tinggi mendapat penguatan besar. Berguna untuk mempertajam tepi (_edge sharpening_) pada pemrosesan citra.|
|**Frequency-Selective Filter**|Meloloskan komponen sinyal pada pita frekuensi tertentu (_passband_, $\vert{}H(j\omega)\vert{} = 1$) tanpa distorsi dan memblokir total frekuensi di luar pita tersebut (_stopband_, $\vert{}H(j\omega)\vert{} = 0$).|1. **Low-Pass Filter (LPF):** Meloloskan $\vert{}\omega\vert{} \le \omega_c$.<br><br>  <br>  <br><br>2. **High-Pass Filter (HPF):** Meloloskan $\vert{}\omega\vert{} \ge \omega_c$.<br><br>  <br>  <br><br>3. **Band-Pass Filter (BPF):** Meloloskan $\omega_{c1} \le \vert{}\omega\vert{} \le \omega_{c2}$.|

- **Pola Simetri Filter Ideal:** Grafik $H(j\omega)$ pada filter ideal selalu simetris terhadap $\omega = 0$ (fungsi genap) karena tanggapan impuls $h(t)$ di domain waktu bernilai real dan genap. Batas antara _passband_ dan _stopband_ disebut **frekuensi potong (_cut-off frequency_, $\omega_c$)**.
    

### Subbab 2.4: Filter Ideal vs Filter Non-Ideal (Rangkaian RC)

#### Konsep & Pattern Utama

Mengapa filter ideal tidak pernah bisa dibuat di dunia nyata? Jawabannya terletak pada hubungan antara bentuk kotak di domain frekuensi dengan fungsi _sinc_ di domain waktu.

  

#### Contoh 4 (Modul DDA 11): Kelemahan Filter LPF Ideal

1. **Tanggapan Impuls LPF Ideal:** Untuk LPF ideal dengan $H(j\omega) = 1$ pada $\vert{}\omega\vert{} < \omega_c$ dan $0$ di luar itu, invers CTFT-nya menghasilkan:
    
    $$h(t) = \frac{1}{2\pi}\int_{-\omega_c}^{\omega_c} e^{j\omega t}\,d\omega = \frac{\sin(\omega_c t)}{\pi t}$$
    
2. **Tiga Masalah Utama:**
    
    - **Tidak Kausal:** Nilai $h(t) \ne 0$ untuk $t < 0$, artinya sistem sudah merespons sebelum masukan datang.
        
    - **Berisolasi (_Ringing_):** Ekor fungsi $\frac{\sin(\omega_c t)}{\pi t}$ berosilasi naik-turun hingga $t \to \pm\infty$, yang menimbulkan distorsi riak pada sinyal.
        
    - **Mustahil Diimplementasikan Secara Fisik:** Membutuhkan komponen dengan memori tak terhingga.
        

#### Solusi Praktis: Rangkaian RC Orde-1 (Filter Non-Ideal)

Sebagai kompromi (_trade-off_), filter fisik diwujudkan menggunakan sistem LTI yang dijelaskan oleh **persamaan diferensial linear koefisien konstan**, seperti rangkaian seri resistor $R$ dan kapasitor $C$ dengan tegangan sumber $v_s(t)$:

  

1. **Rangkaian RC sebagai Low-Pass Filter (Keluaran di Kapasitor $v_c(t)$):**
    
    - Dari Part 1 (Contoh 2), persamaan diferensialnya adalah $RC\frac{dv_c(t)}{dt} + v_c(t) = v_s(t)$.
        
    - Gunakan sifat _eigenfunction_: masukkan $v_s(t) = e^{j\omega t}$ sehingga keluarannya $v_c(t) = H(j\omega)e^{j\omega t}$. Substitusi ke persamaan diferensial:
        
        $$RC(j\omega)H(j\omega)e^{j\omega t} + H(j\omega)e^{j\omega t} = e^{j\omega t} \implies H(j\omega) = \frac{1}{1 + j\omega RC}$$
        
    - **Analisis Karakteristik:** Pada $\omega = 0$, $\vert{}H(j0)\vert{} = 1$. Saat $\vert{}\omega\vert{}$ membesar, $\vert{}H(j\omega)\vert{} = \frac{1}{\sqrt{1+(\omega RC)^2}}$ mengecil menuju $0$. Dengan frekuensi potong $\omega_c = \frac{1}{RC}$ (saat $\vert{}H\vert{} = 1/\sqrt{2}$ dan fasa $-\pi/4$), invers CTFT-nya memberikan tanggapan impuls:
        
        $$h(t) = \frac{1}{RC}e^{-\frac{t}{RC}}u(t)$$
        
    - **Keunggulan vs Kekurangan:** Sistem ini **kausal** ($h(t) = 0$ untuk $t < 0$) dan meluruh mulus tanpa osilasi, tetapi transisi dari _passband_ ke _stopband_-nya landai (tidak tajam).
        
2. **Rangkaian RC sebagai High-Pass Filter (Keluaran di Resistor $v_r(t)$):**
    
    - Menggunakan hukum tegangan $v_c(t) = v_s(t) - v_r(t)$ pada persamaan arus $C\frac{dv_c(t)}{dt} = \frac{v_r(t)}{R}$, diperoleh persamaan diferensial:
        
        $$RC\frac{dv_r(t)}{dt} + v_r(t) = RC\frac{dv_s(t)}{dt}$$
        
    - Substitusi $v_s(t) = e^{j\omega t}$ dan $v_r(t) = G(j\omega)e^{j\omega t}$ menghasilkan:
        
        $$G(j\omega) = \frac{j\omega RC}{1 + j\omega RC}$$
        
    - Pada $\omega = 0$, $\vert{}G(j0)\vert{} = 0$ (memblokir frekuensi rendah), dan saat $\vert{}\omega\vert{} \gg \frac{1}{RC}$, $\vert{}G(j\omega)\vert{} \approx 1$ (meloloskan frekuensi tinggi).
        

> **Catatan Pengayaan Ujian:** Untuk mendapatkan transisi _cut-off_ yang lebih tajam namun tetap kausal, kita perlu menaikkan orde persamaan diferensial dengan menambahkan komponen penyimpan energi seperti induktor ($L$) atau kapasitor tambahan (filter orde-2, orde-3, dst.).
> 
>   

### Subbab 2.5: Mencari $H(j\omega)$, $h(t)$, dan $y(t)$ dari Persamaan Diferensial Orde-$N$

#### Konsep & Pattern Utama

1. **Pola Transformasi ke Fungsi Rasional:** Diberikan persamaan diferensial linear koefisien konstan umum orde-$N$:
    
    $$\sum_{k=0}^{N} a_k \frac{d^k y(t)}{dt^k} = \sum_{k=0}^{M} b_k \frac{d^k x(t)}{dt^k}$$
    
    Kenakan CTFT pada kedua ruas menggunakan sifat diferensiasi $\mathcal{F}\left\{\frac{d^k f(t)}{dt^k}\right\} = (j\omega)^k F(j\omega)$, lalu bagi $Y(j\omega)$ dengan $X(j\omega)$ untuk mendapatkan fungsi rasional dalam $(j\omega)$:
    
    $$H(j\omega) = \frac{Y(j\omega)}{X(j\omega)} = \frac{\sum_{k=0}^{M} b_k (j\omega)^k}{\sum_{k=0}^{N} a_k (j\omega)^k}$$
    
2. **Pola Invers CTFT dengan _Partial Fraction Expansion_ (PFE):** Untuk mengembalikan $H(j\omega)$ atau $Y(j\omega)$ menjadi fungsi waktu $h(t)$ atau $y(t)$, misalkan $v = j\omega$, faktorkan penyebutnya, lalu pecah menjadi pecahan-pecahan sederhana agar bisa dicocokkan dengan pasangan dasar CTFT (untuk $a > 0$):
    
    $$e^{-at}u(t) \xleftrightarrow{\mathcal{F}} \frac{1}{a + j\omega} \quad \text{dan} \quad t e^{-at}u(t) \xleftrightarrow{\mathcal{F}} \frac{1}{(a + j\omega)^2}$$
    

#### Contoh 5 & 6 (Modul DDA 11): Mencari $h(t)$ dari Persamaan Diferensial Orde-1 & Orde-2

- **Contoh 5 (Orde-1):** Diketahui sistem stabil $\frac{dy(t)}{dt} + ay(t) = x(t)$ dengan $a > 0$.
    
    1. Transformasi Fourier kedua ruas: $j\omega Y(j\omega) + aY(j\omega) = X(j\omega)$.
        
    2. Diperoleh $H(j\omega) = \frac{Y(j\omega)}{X(j\omega)} = \frac{1}{a + j\omega}$.
        
    3. Invers CTFT langsung menghasilkan $h(t) = e^{-at}u(t)$.
        
- **Contoh 6 (Orde-2 dengan Akar Berbeda):** Diketahui sistem stabil $\frac{d^2y(t)}{dt^2} + 4\frac{dy(t)}{dt} + 3y(t) = \frac{dx(t)}{dt} + 2x(t)$. Tentukan $h(t)$.
    
    1. **Cari $H(j\omega)$:**
        
        $$(j\omega)^2 Y(j\omega) + 4j\omega Y(j\omega) + 3Y(j\omega) = j\omega X(j\omega) + 2X(j\omega)$$
        
        $$H(j\omega) = \frac{j\omega + 2}{(j\omega)^2 + 4j\omega + 3} = \frac{j\omega + 2}{(j\omega + 1)(j\omega + 3)}$$
        
    2. **Ekspansi Pecahan Parsial (Misalkan $v = j\omega$):**
        
        $$H(v) = \frac{v + 2}{(v + 1)(v + 3)} = \frac{A_{11}}{v + 1} + \frac{A_{21}}{v + 3}$$
        
        Gunakan metode _cover-up_ (tutup faktor penyebut dan substitusikan akarnya):
        
        $$A_{11} = \left.\frac{v + 2}{v + 3}\right\vert{}_{v = -1} = \frac{-1 + 2}{-1 + 3} = \frac{1}{2}$$
        
        $$A_{21} = \left.\frac{v + 2}{v + 1}\right\vert{}_{v = -3} = \frac{-3 + 2}{-3 + 1} = \frac{1}{2}$$
        
    3. **Invers CTFT ke Domain Waktu:**
        
        $$H(j\omega) = \frac{1/2}{j\omega + 1} + \frac{1/2}{j\omega + 3} \implies h(t) = \frac{1}{2}e^{-t}u(t) + \frac{1}{2}e^{-3t}u(t)$$
        

#### Contoh 7 (Modul DDA 11): Kasus Akar Kembar (_Repeated Roots_) pada PFE

**Soal:** Gunakan sistem dari Contoh 6, lalu tentukan keluaran $y(t)$ jika sistem diberi masukan $x(t) = e^{-t}u(t)$.

  

**Pembahasan Langkah demi Langkah:**

  

1. **Kalikan Spektrum Masukan dan Respons Frekuensi:** Diketahui $X(j\omega) = \frac{1}{j\omega + 1}$. Maka:
    
    $$Y(j\omega) = X(j\omega)H(j\omega) = \left[\frac{1}{j\omega + 1}\right]\left[\frac{j\omega + 2}{(j\omega + 1)(j\omega + 3)}\right] = \frac{j\omega + 2}{(j\omega + 1)^2(j\omega + 3)}$$
    
2. **Susun Bentuk PFE untuk Akar Kembar ($v = j\omega$):** Karena faktor $(v + 1)$ berpangkat dua, uraian pecahannya wajib memiliki suku berpangkat $1$ dan pangkat $2$:
    
    $$Y(v) = \frac{v + 2}{(v + 1)^2(v + 3)} = \frac{A_{11}}{v + 1} + \frac{A_{12}}{(v + 1)^2} + \frac{A_{21}}{v + 3}$$
    
3. **Hitung Koefisien $A_{21}$ dan $A_{12}$ dengan _Cover-Up_:**
    
    - Untuk $A_{21}$ (kalikan kedua ruas dengan $(v + 3)$, lalu evaluasi di $v = -3$):
        
        $$A_{21} = \left.\frac{v + 2}{(v + 1)^2}\right\vert{}_{v = -3} = \frac{-3 + 2}{(-3 + 1)^2} = -\frac{1}{4}$$
        
    - Untuk $A_{12}$ (kalikan kedua ruas dengan $(v + 1)^2$, lalu evaluasi di $v = -1$):
        
        $$A_{12} = \left.\frac{v + 2}{v + 3}\right\vert{}_{v = -1} = \frac{-1 + 2}{-1 + 3} = \frac{1}{2}$$
        
4. **Hitung Koefisien $A_{11}$ dengan Metode Turunan:** Jika kita langsung memasukkan $v = -1$ pada $(v+1)^2 Y(v) = A_{11}(v+1) + A_{12} + \frac{A_{21}(v+1)^2}{v+3}$, suku $A_{11}$ akan hilang dikali nol. Triknya adalah **menurunkan kedua ruas terhadap $v$ terlebih dahulu**, baru substitusikan $v = -1$:
    
    $$A_{11} = \left.\frac{d}{dv}\left[\frac{v + 2}{v + 3}\right]\right\vert{}_{v = -1} = \left.\frac{1(v + 3) - (v + 2)(1)}{(v + 3)^2}\right\vert{}_{v = -1} = \frac{1}{(-1 + 3)^2} = \frac{1}{4}$$
    
5. **Invers CTFT ke Domain Waktu:** Substitusikan kembali $v = j\omega$:
    
    $$Y(j\omega) = \frac{1/4}{j\omega + 1} + \frac{1/2}{(j\omega + 1)^2} - \frac{1/4}{j\omega + 3}$$
    
    _(Tambahan penjelasan rumus invers suku kedua: dari sifat diferensiasi frekuensi CTFT $t x(t) \leftrightarrow j\frac{dX(j\omega)}{d\omega}$, jika $x(t) = e^{-t}u(t) \leftrightarrow \frac{1}{j\omega+1}$, maka $t e^{-t}u(t) \leftrightarrow j \cdot \frac{-j}{(j\omega+1)^2} = \frac{1}{(j\omega+1)^2}$)._ Sehingga diperoleh keluaran akhir:
    
    $$y(t) = \frac{1}{4}e^{-t}u(t) + \frac{1}{2}t e^{-t}u(t) - \frac{1}{4}e^{-3t}u(t)$$
    

Semua materi **Part 2 (Modul DDA 11)** sudah selesai dibahas. Apakah ada bagian yang ingin diperjelas atau dibuatkan **soal latihan tingkat menengah** (misalnya soal persamaan diferensial dengan akar kembar atau analisis filter RC), atau kamu siap ketik **"lanjut"** untuk masuk ke **Part 3 (Transformasi Laplace Bagian 1 & Konsep _Region of Convergence_ — Modul DDA 12)**?