## Part 7: Sifat-Sifat DTFT, Filter Diskrit, dan Teorema Sampling (Modul DDA 17)

### Hubungan dengan Materi Sebelumnya (Part 6)

Pada **Part 6 (DDA 16)**, kita membangun fondasi analisis sinyal diskrit dan menemukan satu aturan main terpenting: spektrum DTFT $X(e^{j\omega})$ **selalu bersifat periodik terhadap frekuensi $\omega$ dengan periode $2\pi$**, di mana frekuensi rendah berkumpul di sekitar $0, \pm 2\pi$ dan frekuensi tinggi berkumpul di sekitar $\pm\pi, \pm 3\pi$.

  

Di **Part 7 (DDA 17)** yang menjadi modul penutup ini, kita akan melihat dua hal besar yang menjadi puncak seluruh materi kuliah:

  

1. Bagaimana sifat melingkar $2\pi$ tersebut memunculkan perilaku unik pada sifat-sifat DTFT dan perancangan filter diskrit (seperti mengubah filter _low-pass_ menjadi _high-pass_ hanya dengan membalik tanda sampel ganjil).
    
2. Bagaimana **Teorema Sampling** menghubungkan sinyal waktu kontinu $x(t)$ (Part 2–5) dengan sinyal waktu diskrit $x[n]$ (Part 6–7), sekaligus menjawab mengapa spektrum DTFT selalu berperiode $2\pi$.
    

### Subbab 7.1: Peta Konsep 10 Sifat DTFT

Daripada menghafal rumus satu per satu secara terpisah, kelompokkan 10 sifat utama DTFT ini ke dalam **empat pola konseptual**:

  

|**Kelompok Konsep**|**Sifat DTFT**|**Domain Waktu**|**Domain Frekuensi (DTFT)**|**Intuisi Utama**|
|---|---|---|---|---|
|**1. Dasar & Simetri**|Periodisitas|$x[n]$|$X(e^{j(\omega + 2\pi)}) = X(e^{j\omega})$|Spektrum selalu berulang tiap $2\pi$|
||Linearitas|$ax[n] + by[n]$|$aX(e^{j\omega}) + bY(e^{j\omega})$|Penjumlahan sinyal = penjumlahan spektrum|
||Konjugasi & Simetri Real|$x^*[n]$ (jika real: $x^*[n]=x[n]$)|$X^*(e^{-j\omega})$ (real: $X(e^{j\omega}) = X^*(e^{-j\omega})$)|Magnitudo sinyal real selalu genap, fasanya ganjil|
|**2. Pergeseran & Pembalikan**|Pergeseran Waktu|$x[n - n_0]$|$e^{-j\omega n_0}X(e^{j\omega})$|Menunda sampel mengubah fasa linear, magnitudo tetap|
||Pergeseran Frekuensi|$e^{j\omega_0 n}x[n]$|$X(e^{j(\omega - \omega_0)})$|Mengalikan eksponensial menggeser pusat spektrum|
||Pembalikan Waktu|$x[-n]$|$X(e^{-j\omega})$|Mencerminkan waktu = mencerminkan spektrum|
|**3. Perubahan Skala & Laju**|Ekspansi Waktu (_Upsampling_)|$x_{(k)}[n]$ (sisipkan $k-1$ nol)|$X(e^{jk\omega})$ (periode menyusut jadi $2\pi/k$)|Meregangkan waktu = memampatkan frekuensi|
||Beda Pertama (_Differencing_)|$x[n] - x[n-1]$|$(1 - e^{-j\omega})X(e^{j\omega})$|Padanan turunan waktu; menekan frekuensi rendah ($\omega=0$)|
||Akumulasi (_Running Sum_)|$\sum_{m=-\infty}^{n} x[m]$|$\frac{1}{1-e^{-j\omega}}X(e^{j\omega}) + \pi X(e^{j0})\sum_{k}\delta(\omega-2\pi k)$|Padanan integral waktu; menguatkan frekuensi rendah|
||Diferensiasi Frekuensi|$n\,x[n]$|$j\frac{dX(e^{j\omega})}{d\omega}$|Berguna untuk mencari invers bentuk pangkat kembar|
|**4. Dualitas Operasi**|Konvolusi di Waktu|$x[n] * h[n]$|$X(e^{j\omega})H(e^{j\omega})$|Keluaran sistem LTI = perkalian spektrum|
||Perkalian di Waktu|$x_1[n]x_2[n]$|$\frac{1}{2\pi}\int_{2\pi} X_1(e^{j\theta})X_2(e^{j(\omega-\theta)})\,d\theta$|Perkalian waktu = **konvolusi periodik** (selang $2\pi$)|

#### Tiga Catatan Konseptual Penting dari Tabel di Atas

- **Mengapa Sifat Penskalaan Kontinu $x(at)$ Tidak Berlaku Langsung di Diskrit?** Pada waktu kontinu, $x(2t)$ memampatkan sinyal menjadi dua kali lebih cepat. Namun di waktu diskrit, indeks $n$ wajib bilangan bulat, sehingga menulis $x[2n]$ akan membuang seluruh sampel berindeks ganjil. Sebagai gantinya, kita menggunakan **Ekspansi Waktu ($x_{(k)}[n]$)** dengan menyisipkan $k-1$ buah angka nol di antara setiap dua sampel berurutan. Konsekuensinya sangat konsisten dengan prinsip ketidakpastian waktu-frekuensi: saat sinyal diregangkan $k$ kali lebih renggang di waktu, spektrumnya justru menyusut $k$ kali lebih rapat di frekuensi (periodenya berubah dari $2\pi$ menjadi $2\pi/k$).
    
- **Hubungan Beda Pertama dan Akumulasi:** Operasi akumulasi $y[n] = \sum_{m=-\infty}^{n} x[m]$ merupakan kebalikan dari beda pertama karena $y[n] - y[n-1] = x[n]$. Itulah sebabnya jika beda pertama mengalikan spektrum dengan $(1 - e^{-j\omega})$, maka akumulasi membaginya dengan $(1 - e^{-j\omega})$ ditambah komponen impuls DC pada kelipatan $2\pi$.
    
- **Konvolusi Periodik vs Aperiodik:** Pada waktu kontinu, perkalian dua sinyal menghasilkan konvolusi biasa dari $-\infty$ sampai $+\infty$ (_aperiodic convolution_). Di waktu diskrit, karena kedua spektrum berulang tiap $2\pi$, integral konvolusi frekuensinya cukup dievaluasi pada satu periode selebar $2\pi$ saja (_periodic convolution_).
    

### Subbab 7.2: Respons Frekuensi Sistem LTI Diskrit & Keajaiban Filter Diskrit

#### Konsep & Pattern Utama

Sama seperti sistem LTI kontinu, respons frekuensi sistem LTI diskrit $H(e^{j\omega})$ adalah hasil DTFT dari tanggapan impulsnya $h[n]$, sehingga keluaran sistem memenuhi $Y(e^{j\omega}) = X(e^{j\omega})H(e^{j\omega})$. Karena $H(e^{j\omega})$ juga selalu berperiode $2\pi$, bentuk filter selektif frekuensi ideal di waktu diskrit tampak berulang secara periodik:

  

- **Low-Pass Filter (LPF) Diskrit Ideal:** Meloloskan pita frekuensi di sekitar kelipatan genap $\pi$ ($0, \pm 2\pi, \pm 4\pi, \dots$) pada rentang $\vert{}\omega\vert{} \le \omega_c$.
    
- **High-Pass Filter (HPF) Diskrit Ideal:** Meloloskan pita frekuensi di sekitar kelipatan ganjil $\pi$ ($\pm\pi, \pm 3\pi, \dots$).
    

#### Inti Konseptual Contoh 1, 2, dan 3 (Modul DDA 17)

- **Contoh 1 — Trik Mengubah LPF Menjadi HPF (Sifat Unik Waktu Diskrit):** Jika grafik respons frekuensi LPF ideal $H_{lp}(e^{j\omega})$ digeser sejauh setengah periode ($\omega_0 = \pi$), pusat _passband_ yang tadinya berada di $\omega = 0$ berpindah tepat ke $\omega = \pi$—yang merupakan lokasi frekuensi tertinggi di domain diskrit! Secara matematis, $H_{hp}(e^{j\omega}) = H_{lp}(e^{j(\omega - \pi)})$. Berdasarkan sifat pergeseran frekuensi ($e^{j\omega_0 n}x[n] \leftrightarrow X(e^{j(\omega-\omega_0)})$) dengan $\omega_0 = \pi$, diperoleh hubungan tanggapan impuls yang sangat elegan:
    
    $$h_{hp}[n] = e^{j\pi n}h_{lp}[n] = (-1)^n h_{lp}[n]$$
    
    Secara fisik, cukup dengan **membalikkan tanda ($+$ menjadi $-$ atau sebaliknya) pada seluruh indeks $n$ yang bernilai ganjil** dari tanggapan impuls filter _low-pass_, filter tersebut seketika berubah menjadi filter _high-pass_. Fenomena ini mustahil terjadi pada filter analog waktu kontinu.
    
- **Contoh 2 & 3 — Analisis Sistem LTI Diskrit dengan Konvolusi & PFE:** Pada Contoh 2, sistem penunda $h[n] = \delta[n - n_0]$ memiliki $H(e^{j\omega}) = e^{-j\omega n_0}$, yang membuktikan konsistensi antara konvolusi dan sifat pergeseran waktu. Pada Contoh 3, untuk mencari keluaran dari sistem $h[n] = \alpha^n u[n]$ yang diberi masukan $x[n] = \beta^n u[n]$, perkalian $Y(e^{j\omega}) = \frac{1}{(1-\alpha e^{-j\omega})(1-\beta e^{-j\omega})}$ diselesaikan dengan _Partial Fraction Expansion_ dalam variabel $e^{-j\omega}$ (jika $\alpha \ne \beta$ pecah menjadi dua pecahan tunggal; jika $\alpha = \beta$ menjadi akar kembar $(1-\alpha e^{-j\omega})^{-2}$ yang diinverskan memakai sifat diferensiasi frekuensi menjadi $(n+1)\alpha^n u[n]$).
    

### Subbab 7.3: Teorema Sampling, _Aliasing_, dan Kriteria Nyquist

#### Konsep & Mekanisme Fisik

Bagaimana komputer atau prosesor digital menangkap sinyal dunia nyata (suara, tegangan sensor, gelombang radio) yang bersifat waktu kontinu $x(t)$? Proses matematisnya disebut **Impulse Train Sampling**:

  

1. **Perkalian di Domain Waktu:** Sinyal kontinu $x(t)$ dikalikan dengan deretan impuls periodik $p(t) = \sum_{k=-\infty}^{\infty} \delta(t - kT)$, di mana $T$ adalah **interval waktu _sampling_** (detik), $f_s = \frac{1}{T}$ adalah **frekuensi _sampling_** (Hz), dan $\omega_s = \frac{2\pi}{T}$ adalah **frekuensi sudut _sampling_** (rad/detik). Hasilnya adalah deretan impuls termodulasi $x_p(t) = x(t)p(t)$ yang luas tiap impulsnya merekam nilai cuplikan $x(kT)$.
    
2. **Replikasi Spektrum di Domain Frekuensi:** Karena $p(t)$ periodik dengan periode $T$, hasil Transformasi Fourier-nya $P(j\omega)$ juga berupa deretan impuls di frekuensi dengan jarak antar impuls sebesar $\omega_s = \frac{2\pi}{T}$. Mengingat perkalian di waktu sama dengan konvolusi di frekuensi, spektrum sinyal hasil cuplikan $X_p(j\omega)$ menjadi:
    
    $$X_p(j\omega) = \frac{1}{T}\sum_{k=-\infty}^{\infty} X\left(j(\omega - \omega_s k)\right)$$
    
    Secara visual, spektrum asli $X(j\omega)$ (yang memiliki frekuensi maksimum $\omega_M$) **digandakan (direplikasi) secara berulang-ulang** di setiap kelipatan $\omega_s$ dengan skala tinggi $\frac{1}{T}$.
    
3. **Pertarungan Jarak $T$ vs $\omega_s$:** Jika kita mengambil sampel terlalu jarang ($T$ membesar), jarak antar replika spektrum $\omega_s = \frac{2\pi}{T}$ justru **semakin menyempit dan saling mendekat**.
    

#### Kondisi Rekonstruksi Sempurna (Nyquist) vs _Aliasing_

Misalkan sinyal asli $x(t)$ adalah sinyal _band-limited_ dengan frekuensi tertinggi $\omega_M$ (spektrumnya membentang dari $-\omega_M$ hingga $+\omega_M$). Ujung kanan spektrum utama berada di $+\omega_M$, sedangkan ujung kiri replika pertama di kanannya berada di $\omega_s - \omega_M$. Dari geometri ini muncul dua kemungkinan:

  

|**Kondisi Frekuensi Sampling**|**Kondisi Geometris Spektrum Xp(jω)X_p(j\omega)Xp​(jω)**|**Fenomena & Kemampuan Rekonstruksi**|
|---|---|---|
|**$\omega_s > 2\omega_M$**<br><br>  <br>  <br><br>(atau $\omega_s - \omega_M > \omega_M$)|Ada celah kosong di antara replika-replika spektrum (tidak bersentuhan)|**Bebas _Aliasing_:** Sinyal asli $x(t)$ dapat dipulihkan **100% sempurna** menggunakan _Low-Pass Filter_ kontinu dengan penguatan (_gain_) sebesar **$T$** dan frekuensi potong $\omega_c$ di antara $\omega_M < \omega_c < \omega_s - \omega_M$|
|**$\omega_s < 2\omega_M$**<br><br>  <br>  <br><br>(atau $\omega_s - \omega_M < \omega_M$)|Ekor replika spektrum saling bertabrakan dan tumpang tindih (_overlap_)|**Terjadi _Aliasing_:** Komponen frekuensi tinggi menyamar (_alias_) menjadi frekuensi rendah yang terdistorsi; sinyal asli $x(t)$ **tidak dapat dipulihkan lagi**|

> **Kriteria Nyquist (_Nyquist Criterion_):** Agar sinyal kontinu _band-limited_ dapat direkonstruksi kembali tanpa kehilangan informasi dari hasil _sampling_-nya, frekuensi _sampling_ $\omega_s$ harus lebih besar daripada dua kali frekuensi tertinggi $\omega_M$ yang terkandung di dalam sinyal ($\omega_s > 2\omega_M$, di mana $2\omega_M$ disebut _Nyquist rate_).
> 
>   

### Subbab 7.4: Konversi C/D dan Mengapa Periode DTFT Selalu $2\pi$

#### Konsep Penyatuan Seluruh Materi

Tahap _impulse train sampling_ di atas sebenarnya masih menghasilkan sinyal waktu kontinu $x_p(t)$ (berupa deretan fungsi delta di sumbu waktu $t$). Untuk masuk ke memori komputer sebagai barisan angka diskrit $x_d[n]$, dilakukan tahap akhir konversi _Continuous-to-Discrete_ (C/D) dengan memetakan setiap impuls ke indeks bilangan bulat $n$:

  

$$x_d[n] = x_p(nT) = x(nT)$$

Perhatikan dampak konseptual yang sangat penting dari pemetaan $t = nT$ ini:

  

- **Hilangnya Informasi Waktu Fisik $T$:** Begitu barisan angka $x_d[n]$ disimpan di dalam array komputer, informasi mengenai seberapa cepat atau lambat interval _sampling_ $T$ digunakan telah **hilang**. Dua sinyal kontinu dengan laju berbeda yang dicuplik dengan laju $T$ yang proporsional dapat menghasilkan barisan angka $x_d[n]$ yang sama persis.
    
- **Normalisasi Frekuensi ($\Omega = \omega T$):** Karena waktu dinormalisasi menjadi $n = \frac{t}{T}$, maka sebagai kebalikannya frekuensi sudut kontinu $\omega$ (rad/detik) dinormalisasi menjadi **frekuensi sudut diskrit $\Omega$ (rad/sampel)** melalui hubungan:
    
    $$\Omega = \omega T$$
    
- **Lingkaran Penutup Materi (Mengapa Periode DTFT Selalu $2\pi$):** Pada spektrum kontinu $X_p(j\omega)$, jarak antar replika spektrum adalah $\omega_s = \frac{2\pi}{T}$. Ketika kita berpindah ke sumbu frekuensi diskrit $\Omega = \omega T$, jarak antar replika tersebut terkalikan dengan $T$ sehingga menjadi:
    
    $$\Omega_s = \omega_s T = \left(\frac{2\pi}{T}\right)T = 2\pi$$
    
    Inilah alasan fundamental mengapa spektrum DTFT $X_d(e^{j\Omega})$ dari sinyal diskrit mana pun **selalu berulang secara periodik dengan periode tetap $2\pi$**, tidak peduli berapa pun nilai periode _sampling_ $T$ yang digunakan.
    

Selamat! Seluruh rangkaian materi dari **Part 1 hingga Part 7** (mulai dari persamaan diferensial/beda, respons frekuensi filter, Transformasi Laplace & ROC, hingga DTFS, DTFT, dan Teorema Sampling) telah tuntas kita pelajari.

  

Sekarang kamu sudah memiliki peta konsep yang utuh untuk menghadapi ujian. Apakah kamu ingin langsung berlatih mengerjakan **contoh soal ujian tingkat menengah** (bisa pilih topik tertentu atau campuran dari semua part), atau ada bagian konsep tertentu yang ingin diulas ulang terlebih dahulu?