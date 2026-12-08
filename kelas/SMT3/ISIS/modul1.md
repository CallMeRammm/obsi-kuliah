Berikut adalah peta urutan materi dari seluruh modul yang kamu unggah (disusun berurutan sesuai alur kuliah pasca-UTS hingga Teorema Sampling) sebelum kita masuk ke **Part 1**:

  

|**Bagian**|**Modul Sumber**|**Topik Utama**|**Fokus Pembahasan**|
|---|---|---|---|
|**Part 1**|**DDA 10**|Sistem LTI Kausal, Persamaan Diferensial & Persamaan Beda|Relasi input-output implisit, solusi homogen & partikular, FIR vs IIR, diagram blok|
|**Part 2**|**DDA 11**|Respons Frekuensi Sistem LTI & Konsep Filter|_Eigenfunction_ $e^{j\omega t}$, filter ideal vs filter RC, persamaan diferensial ke $H(j\omega)$|
|**Part 3**|**DDA 12**|Transformasi Laplace (Bagian 1)|Generalisasi Fourier ke bidang-$s$, Pole-Zero, dan 8 Sifat _Region of Convergence_ (ROC)|
|**Part 4**|**DDA 13**|Transformasi Laplace (Bagian 2)|Invers Laplace dengan _Partial Fraction Expansion_ & 9 Sifat Transformasi Laplace|
|**Part 5**|**DDA 14**|Transformasi Laplace (Bagian 3)|Analisis kausalitas & stabilitas sistem LTI lewat ROC, serta fungsi alih $H(s)$|
|**Part 6**|**DDA 16**|Analisis Sinyal Diskrit di Kawasan Frekuensi (Part 1)|Eksponensial kompleks diskrit, Deret Fourier Diskrit (DTFS), dan DTFT|
|**Part 7**|**DDA 17**|Analisis Sinyal Diskrit (Part 2) & Teorema Sampling|10 Sifat DTFT, filter ideal diskrit, proses _sampling_, _aliasing_, & kriteria Nyquist|

## Part 1: Sistem LTI Kausal, Persamaan Diferensial, dan Persamaan Beda (Modul DDA 10)

### Hubungan dengan Materi Sebelumnya (Pra-UTS)

Sebelum UTS, perilaku sistem _Linear Time-Invariant_ (LTI) dijelaskan secara **eksplisit** menggunakan **tanggapan impuls** ($h(t)$ untuk waktu kontinu dan $h[n]$ untuk waktu diskrit) melalui operasi **konvolusi**:

  

$$y(t) = x(t) * h(t) = \int_{-\infty}^{\infty} x(\tau)h(t-\tau)\,d\tau \quad \text{dan} \quad y[n] = x[n] * h[n] = \sum_{k=-\infty}^{\infty} x[k]h[n-k]$$

Namun, pada sistem fisik nyata—seperti rangkaian listrik resistor-kapasitor (RC), sistem mekanik pegas-massa, maupun algoritma pemrosesan sinyal digital—kita jarang langsung mengetahui bentuk $h(t)$ atau $h[n]$. Sebaliknya, hukum fisika (seperti Hukum Kirchhoff atau Hukum Newton) memberikan hubungan **implisit** antara sinyal masukan dan keluaran dalam bentuk **Persamaan Diferensial** (untuk waktu kontinu) atau **Persamaan Beda / _Difference Equation_** (untuk waktu diskrit).

  

### Subbab 1.1: Persamaan Diferensial Linear Koefisien Konstan (Waktu Kontinu)

#### Konsep & Pattern Utama

1. **Bentuk Umum:** Sistem LTI waktu kontinu direpresentasikan oleh persamaan diferensial linear koefisien konstan orde-$N$, di mana $N$ menunjukkan pangkat turunan tertinggi dari sinyal keluaran $y(t)$:
    
    $$\sum_{k=0}^{N} a_k \frac{d^k y(t)}{dt^k} = \sum_{l=0}^{M} b_l \frac{d^l x(t)}{dt^l}$$
    
2. **Mengapa Butuh Syarat Tambahan (_Auxiliary Conditions_)?** Persamaan diferensial hanya menjelaskan _laju perubahan_ keluaran terhadap masukan, sehingga belum menghasilkan fungsi $y(t)$ yang tunggal. Analoginya seperti persamaan percepatan $\frac{dv(t)}{dt} + av(t) = a(t)$: kita tidak bisa tahu kecepatan pada waktu $t_0$ jika tidak tahu kecepatan awalnya $v(0)$.
    
3. **Pattern Syarat Awal Sistem LTI Kausal (_Initial Rest_):** Jika sebuah sistem bersifat **LTI Kausal** dan awalnya diam (_at rest_), maka keluaran tidak akan muncul sebelum masukan diberikan. Artinya, jika masukan $x(t) = 0$ untuk $t < t_0$, maka dipastikan $y(t) = 0$ untuk $t < t_0$ (termasuk pada titik batas $y(t_0^-) = 0$).
    
4. **Pattern Struktur Solusi ($y(t) = y_p(t) + y_h(t)$):** Setiap solusi persamaan diferensial linear selalu merupakan penjumlahan dari dua komponen:
    
    - **Solusi Partikular ($y_p(t)$) / _Forced Response_:** Respons paksa yang bentuk fungsinya mengikuti bentuk sinyal masukan $x(t)$ yang diberikan dari luar.
        
    - **Solusi Homogen ($y_h(t)$) / _Natural Response_:** Respons alami atau karakteristik bawaan sistem ketika masukan dimatikan ($x(t) = 0$), yang memenuhi $\sum_{k=0}^{N} a_k \frac{d^k y(t)}{dt^k} = 0$.
        
5. **Pattern Penyelesaian Orde-1 (Metode Faktor Integrasi):** Untuk persamaan berbentuk $\frac{dy(t)}{dt} + p(t)y(t) = x(t)$, kalikan seluruh ruas dengan **faktor integrasi** $\mu(t) = e^{\int p(t)\,dt}$ agar ruas kiri dapat diringkas menjadi satu turunan perkalian $\frac{d}{dt}\{y(t)\mu(t)\}$.
    

#### Contoh 1 (Modul DDA 10): Sistem LTI Kausal Orde-1

**Soal:** Tentukan keluaran $y(t)$ dari suatu sistem LTI kausal yang memenuhi persamaan diferensial $\frac{dy(t)}{dt} + 2y(t) = x(t)$ apabila diberi sinyal masukan $x(t) = K e^{3t} u(t)$.

  

**Pembahasan Langkah demi Langkah:**

  

1. **Tentukan Faktor Integrasi ($\mu(t)$):** Dari bentuk $\frac{dy(t)}{dt} + 2y(t) = x(t)$, koefisien $p(t) = 2$, sehingga faktor integrasinya adalah:
    
    $$\mu(t) = e^{\int 2\,dt} = e^{2t}$$
    
2. **Kalikan Kedua Ruas dengan $\mu(t)$:**
    
    $$\frac{dy(t)}{dt}e^{2t} + 2y(t)e^{2t} = e^{2t} \cdot K e^{3t} u(t)$$
    
    Perhatikan bahwa ruas kiri merupakan bentuk ekspansi dari aturan turunan perkalian $\frac{d}{dt}\{y(t)e^{2t}\}$, sehingga persamaan menjadi:
    
    $$\frac{d}{dt}\{y(t)e^{2t}\} = K e^{5t} u(t)$$
    
3. **Evaluasi untuk $t \ge 0$ (saat $u(t) = 1$):** Integralkan kedua ruas terhadap $t$:
    
    $$\int d\{y(t)e^{2t}\} = \int K e^{5t}\,dt$$
    
    $$y(t)e^{2t} + C_1 = \frac{K}{5}e^{5t} + C_2$$
    
    Gabungkan konstanta menjadi $C = C_2 - C_1$, lalu kalikan kedua ruas dengan $e^{-2t}$:
    
    $$y(t) = \frac{K}{5}e^{3t} + C e^{-2t}, \quad \text{untuk } t \ge 0$$
    
4. **Gunakan Syarat Kausalitas untuk Mencari Konstanta $C$:** Karena masukan $x(t) = K e^{3t} u(t)$ bernilai $0$ untuk $t < 0$ dan sistem bersifat **LTI kausal**, maka keluaran $y(t) = 0$ untuk $t < 0$. Karena sistem tidak bereaksi secara instan (tidak ada impuls pada masukan), kondisi awal pada $t = 0$ adalah $y(0) = 0$. Substitusikan $t = 0$ ke persamaan langkah 3:
    
    $$y(0) = 0 = \frac{K}{5}e^{3(0)} + C e^{-2(0)} \implies 0 = \frac{K}{5} + C \implies C = -\frac{K}{5}$$
    
5. **Tuliskan Solusi Lengkap untuk Semua $t$:** Substitusikan $C = -\frac{K}{5}$ dan kalikan dengan $u(t)$ karena $y(t) = 0$ untuk $t < 0$:
    
    $$y(t) = \frac{K}{5}(e^{3t} - e^{-2t})u(t)$$
    
6. **Analisis Pemisahan Respons Homogen dan Partikular:** Jika kita nolkan masukan menjadi $\frac{dy(t)}{dt} + 2y(t) = 0$ lalu dipisahkan variabelnya ($\frac{1}{y}dy = -2\,dt$) dan diintegralkan, diperoleh solusi homogen $y_h(t) = C e^{-2t}$. Maka pada solusi $t \ge 0$, suku $\frac{K}{5}e^{3t}$ adalah **solusi partikular ($y_p(t)$)** yang mengikuti bentuk input $e^{3t}$, sedangkan $C e^{-2t}$ adalah **solusi homogen ($y_h(t)$)**.
    

#### Contoh 2 (Modul DDA 10): Rangkaian Listrik RC Seri

**Soal:** Sebuah rangkaian seri resistor $R$ dan kapasitor $C$ bersifat LTI kausal. Tegangan sumber sebagai masukan adalah $v_s(t) = V_s u(t)$ dan keluaran yang diamati adalah tegangan kapasitor $v_c(t)$. Tentukan $v_c(t)$ serta identifikasi _natural response_ dan _forced response_-nya.

  

**Pembahasan Langkah demi Langkah:**

  

1. **Susun Persamaan Diferensial dari Hukum Fisika:** Berdasarkan Hukum Tegangan Kirchhoff (KVL), $-v_s(t) + i(t)R + v_c(t) = 0$, sehingga arus rangkaian adalah $i(t) = \frac{v_s(t) - v_c(t)}{R}$. Karena arus kapasitor memenuhi $i(t) = C\frac{dv_c(t)}{dt}$, substitusi keduanya menghasilkan persamaan diferensial orde-1:
    
    $$C\frac{dv_c(t)}{dt} = \frac{v_s(t) - v_c(t)}{R} \implies \frac{dv_c(t)}{dt} + \frac{1}{RC}v_c(t) = \frac{1}{RC}v_s(t)$$
    
2. **Selesaikan dengan Faktor Integrasi $\mu(t) = e^{t/(RC)}$:** Kalikan kedua ruas dengan $e^{t/(RC)}$ dan evaluasi untuk $t \ge 0$ (di mana $v_s(t) = V_s$):
    
    $$\frac{d}{dt}\left\{v_c(t)e^{\frac{t}{RC}}\right\} = \frac{V_s}{RC}e^{\frac{t}{RC}}$$
    
    Integralkan kedua ruas terhadap $t$:
    
    $$v_c(t)e^{\frac{t}{RC}} = V_s e^{\frac{t}{RC}} + K \implies v_c(t) = V_s + K e^{-\frac{t}{RC}}, \quad \text{untuk } t \ge 0$$
    
3. **Terapkan Syarat Awal Kausalitas ($v_c(0) = 0$):** Sebelum sakelar tegangan dinyalakan ($t < 0$), kapasitor dalam keadaan kosong sehingga $v_c(0) = 0$. Substitusikan $t = 0$:
    
    $$0 = V_s + K e^{0} \implies K = -V_s$$
    
4. **Hasil Akhir & Makna Fisik:**
    
    $$v_c(t) = \left(V_s - V_s e^{-\frac{t}{RC}}\right)u(t)$$
    
    - **Forced Response ($v_{c,p}(t) = V_s$):** Suku konstan yang merupakan kondisi tunak (_steady-state_) saat kapasitor sudah terisi penuh ($t \to \infty$).
        
    - **Natural Response ($v_{c,h}(t) = -V_s e^{-t/(RC)}$):** Suku transien yang meluruh secara eksponensial dengan konstanta waktu $\tau = RC$ akibat sifat alami pengisian muatan RC.
        

> **Catatan Tambahan (Pengayaan Ujian):** Untuk persamaan diferensial orde-$N$ yang lebih tinggi, metode faktor integrasi tidak lagi praktis. Di ujian, kamu akan menyelesaikannya menggunakan **Transformasi Fourier** (Part 2) atau **Transformasi Laplace** (Part 5) yang mengubah operasi turunan $\frac{d^k}{dt^k}$ menjadi perkalian aljabar $(j\omega)^k$ atau $s^k$.
> 
>   

### Subbab 1.2: Persamaan Beda Linear Koefisien Konstan (Waktu Diskrit)

#### Konsep & Pattern Utama

1. **Bentuk Umum:** Pada domain waktu diskrit, turunan digantikan oleh pergeseran indeks waktu (penundaan sampel):
    
    $$\sum_{k=0}^{N} a_k y[n-k] = \sum_{l=0}^{M} b_l x[n-l]$$
    
    Sama seperti waktu kontinu, solusinya terdiri dari $y[n] = y_p[n] + y_h[n]$ dan memerlukan syarat awal (misalnya $y[-1], y[-2], \dots, y[-N]$).
    
2. **Pattern Rekursif (Keunggulan Komputasi Diskrit):** Persamaan beda selalu dapat disusun ulang dengan mengisolasi keluaran saat ini $y[n]$ di ruas kiri:
    
    $$y[n] = \frac{1}{a_0}\left\{\sum_{l=0}^{M} b_l x[n-l] - \sum_{k=1}^{N} a_k y[n-k]\right\}$$
    
    Persamaan ini disebut **persamaan rekursif**, karena nilai $y[n]$ saat ini dihitung langkah demi langkah menggunakan masukan saat ini, masukan masa lalu, dan keluaran masa lalu.
    
3. **Pattern Klasifikasi Sistem Diskrit (FIR vs IIR):** Berdasarkan ada tidaknya umpan balik keluaran masa lalu ($N$), sistem diskrit terbagi menjadi dua kelas fundamental:
    

|**Karakteristik**|**Sistem Non-Rekursif (FIR)**|**Sistem Rekursif (IIR)**|
|---|---|---|
|**Orde Umpan Balik ($N$)**|$N = 0$ (tidak bergantung pada $y[n-k]$)|$N \ge 1$ (bergantung pada $y[n-1], \dots, y[n-N]$)|
|**Bentuk Persamaan**|$y[n] = \sum_{l=0}^{M} \left(\frac{b_l}{a_0}\right) x[n-l]$|$y[n] = \frac{1}{a_0}\left\{\sum_{l=0}^{M} b_l x[n-l] - \sum_{k=1}^{N} a_k y[n-k]\right\}$|
|**Tanggapan Impuls $h[n]$**|**Durasi Terbatas** (_Finite Impulse Response_): $h[n] = b_n/a_0$ untuk $0 \le n \le M$, dan $0$ di luar itu|**Durasi Tak Hingga** (_Infinite Impulse Response_): $h[n]$ terus bernilai tak-nol hingga $n \to \infty$|

#### Contoh 3 (Modul DDA 10): Sistem Rekursif (IIR) Orde-1

**Soal:** Diketahui sistem LTI kausal dan awalnya diam (_initially at rest_) dengan persamaan beda $y[n] - \frac{1}{2}y[n-1] = x[n]$. Tentukan tanggapan keluaran $y[n]$ jika diberi masukan impuls berskala $x[n] = K\delta[n]$, lalu tentukan tanggapan impuls $h[n]$ sistem tersebut.

  

**Pembahasan Langkah demi Langkah:**

  

1. **Ubah ke Bentuk Rekursif:**
    
    $$y[n] = x[n] + \frac{1}{2}y[n-1]$$
    
2. **Tentukan Syarat Awal dari Kausalitas:** Masukan $x[n] = K\delta[n]$ hanya bernilai $K$ pada $n = 0$, dan bernilai $0$ untuk semua $n \ne 0$. Karena sistem kausal dan awalnya diam, maka $y[n] = 0$ untuk semua $n \le -1$, sehingga syarat awalnya adalah $y[-1] = 0$.
    
3. **Hitung Secara Iteratif (Langkah demi Langkah) untuk $n \ge 0$:**
    
    - Untuk $n = 0$: $y[0] = x[0] + \frac{1}{2}y[-1] = K + \frac{1}{2}(0) = K$
        
    - Untuk $n = 1$: $y[1] = x[1] + \frac{1}{2}y[0] = 0 + \frac{1}{2}(K) = \frac{1}{2}K$
        
    - Untuk $n = 2$: $y[2] = x[2] + \frac{1}{2}y[1] = 0 + \frac{1}{2}\left(\frac{1}{2}K\right) = \left(\frac{1}{2}\right)^2 K$
        
    - Pola umum untuk $n \ge 0$: $y[n] = \left(\frac{1}{2}\right)^n K$
        
4. **Identifikasi Tanggapan Impuls $h[n]$:** Gabungkan kondisi $y[n] = 0$ untuk $n < 0$ dengan pola $n \ge 0$ menggunakan fungsi undak satuan $u[n]$:
    
    $$y[n] = K\left(\frac{1}{2}\right)^n u[n]$$
    
    Mengingat sifat konvolusi $y[n] = x[n] * h[n] = (K\delta[n]) * h[n] = K h[n]$, maka diperoleh:
    
    $$h[n] = \left(\frac{1}{2}\right)^n u[n]$$
    
    Karena $h[n]$ bernilai tak-nol untuk seluruh $n \ge 0$ (durasi tak terhingga), sistem ini termasuk **sistem IIR**.
    

### Subbab 1.3: Representasi Diagram Blok Sistem Orde-1

#### Konsep & Pattern Utama

Diagram blok memvisualisasikan persamaan diferensial atau persamaan beda ke dalam arsitektur aliran sinyal menggunakan **3 blok operasi dasar**:

  

1. **Penjumlah ($\oplus$):** Menjumlahkan dua atau lebih sinyal.
    
2. **Pengali Konstanta (Gain):** Mengalikan sinyal dengan skalar konstanta.
    
3. **Elemen Penyimpan Memori:**
    
    - Pada **Waktu Diskrit**, digunakan blok **Delay ($D$)** yang menunda sinyal sebanyak 1 sampel ($y[n] \to y[n-1]$). Nilai awal yang tersimpan di dalam blok $D$ merepresentasikan keadaan awal sistem ($0$ jika _initially at rest_).
        
    - Pada **Waktu Kontinu**, secara matematis persamaan diferensial bisa digambar menggunakan blok **Diferensiator**. Namun dalam praktik rekayasa, **diferensiator sangat sensitif terhadap _noise_ (derau)** dan sulit diimplementasikan secara fisik. Oleh sebab itu, persamaan diferensial diubah menjadi bentuk integral menggunakan blok **Integrator ($\int$)**, yang sekaligus berperan sebagai penyimpan memori keadaan sistem $y(t_0)$.
        

#### Langkah Konstruksi Diagram Blok

1. **Sistem Diskrit Orde-1:** Dari persamaan $y[n] + ay[n-1] = bx[n]$, isolasi $y[n]$:
    
    $$y[n] = bx[n] - ay[n-1]$$
    
    - Sinyal masuk $x[n]$ dikalikan $b$ menuju penjumlah ($\oplus$) untuk menghasilkan $y[n]$.
        
    - Keluaran $y[n]$ dicabangkan ke jalur umpan balik (_feedback_), melewati blok **Delay ($D$)** menjadi $y[n-1]$, lalu dikalikan $-a$ dan masuk kembali ke penjumlah ($\oplus$).
        
2. **Sistem Kontinu Orde-1 (Menggunakan Integrator):** Dari persamaan $\frac{dy(t)}{dt} + ay(t) = bx(t)$, isolasi turunan tertingginya:
    
    $$\frac{dy(t)}{dt} = bx(t) - ay(t)$$
    
    Dengan asumsi sistem awalnya diam ($y(-\infty) = 0$), integralkan kedua ruas dari $-\infty$ hingga $t$:
    
    $$y(t) = \int_{-\infty}^{t} [bx(\tau) - ay(\tau)]\,d\tau$$
    
    - Sinyal masukan $x(t)$ dikalikan $b$, dijumlahkan dengan jalur umpan balik $-ay(t)$ di penjumlah ($\oplus$) sehingga menghasilkan $\frac{dy(t)}{dt} = bx(t) - ay(t)$.
        
    - Hasil penjumlahan masuk ke blok **Integrator ($\int$)** sehingga menghasilkan keluaran $y(t)$, yang kemudian diumpanbalikkan melalui pengali $-a$. _(Catatan koreksi modul: pada gambar ilustrasi slide terakhir DDA 10 tertulis label pengali umpan balik $a$, secara matematis sesuai persamaan (48) nilai pengali tersebut haruslah **$-a$**)._
        

Sampai di sini seluruh materi **Part 1 (Modul DDA 10)** telah selesai dibahas. Apakah ada langkah penurunan atau konsep di Part 1 yang ingin kamu tanyakan atau dibuatkan **contoh soal latihan tingkat menengah**, atau kamu siap mengetik **"lanjut"** untuk masuk ke **Part 2 (Respons Frekuensi Sistem LTI & Filter — Modul DDA 11)**?