## Part 6: Analisis Sinyal Diskrit di Kawasan Frekuensi — DTFS & DTFT (Modul DDA 16)

### Hubungan dengan Materi Sebelumnya

Pada **Part 2 hingga Part 5**, kita menganalisis sinyal dan sistem **waktu kontinu** menggunakan Transformasi Fourier ($X(j\omega)$) dan Transformasi Laplace ($X(s)$). Di waktu kontinu, variabel waktu $t$ dapat bernilai bilangan real apa saja, sehingga rentang frekuensi $\omega$ membentang lurus tanpa batas dari $-\infty$ hingga $+\infty$.

  

Sekarang pada **Part 6**, kita beralih ke domain **waktu diskrit** di mana indeks waktu $n$ wajib berupa **bilangan bulat** ($n \in \mathbb{Z}$). Satu batasan sederhana ini ($n$ harus bulat) mengubah seluruh geometri kawasan frekuensi: alih-alih membentang lurus tak terbatas, **sumbu frekuensi diskrit $\omega$ melingkar dan berulang secara periodik setiap $2\pi$**. Memahami konsekuensi dari sifat melingkar $2\pi$ inilah kunci utama untuk menguasai seluruh bab sinyal diskrit.

  

### Subbab 6.1: Eksponensial Kompleks Diskrit & Paradoks Frekuensi Tinggi-Rendah

#### Konsep & Pattern Utama

Bentuk umum sinyal eksponensial kompleks diskrit adalah $x[n] = C\alpha^n = Ce^{\beta n}$, dengan bentuk terpentingnya berupa osilasi murni $x[n] = e^{j\omega_x n} = \cos(\omega_x n) + j\sin(\omega_x n)$ (saat $\vert{}\alpha\vert{} = 1$; jika $\vert{}\alpha\vert{} > 1$ amplitudonya tumbuh membesar dan jika $\vert{}\alpha\vert{} < 1$ amplitudonya meluruh). Ketika membandingkan sinyal diskrit $e^{j\omega_x n}$ dengan sinyal kontinu $e^{j\omega_x t}$, terdapat empat perbedaan konseptual yang sangat krusial:

  

- **Identik Setiap Kelipatan $2\pi$:** Karena $n$ selalu bilangan bulat, berlaku $e^{j2\pi n} = \cos(2\pi n) + j\sin(2\pi n) = 1$. Akibatnya, $e^{j(\omega_x + 2\pi)n} = e^{j\omega_x n}e^{j2\pi n} = e^{j\omega_x n}$. Artinya, dua sinyal diskrit dengan frekuensi yang berselisih kelipatan $2\pi$ adalah **sinyal yang sama persis**, sehingga kita cukup mengamati interval frekuensi selebar $2\pi$ (biasanya $-\pi \le \omega_x < \pi$ atau $0 \le \omega_x < 2\pi$).
    
- **Paradoks Laju Osilasi (Frekuensi Rendah vs Tinggi):** Di waktu kontinu, semakin besar $\omega_x$, osilasi semakin cepat tanpa henti. Di waktu diskrit, laju osilasi meningkat dari $\omega_x = 0$ (sinyal konstan $1$) hingga mencapai kecepatan maksimum di **$\omega_x = \pm\pi$** (di mana $e^{j\pi n} = (-1)^n$, nilainya melompat $+1, -1, +1, -1$ di setiap sampel). Jika $\omega_x$ dinaikkan lagi melewati $\pi$ menuju $2\pi$, osilasinya justru **melambat kembali** hingga diam lagi seperti sinyal konstan saat $\omega_x = 2\pi$.
    
    - **Pattern Hafalan Ujian:** Komponen **frekuensi rendah** (berubah lambat) terletak di sekitar **$0, \pm 2\pi, \pm 4\pi$** (kelipatan genap $\pi$), sedangkan komponen **frekuensi tinggi** (berubah cepat) terletak di sekitar **$\pm\pi, \pm 3\pi, \pm 5\pi$** (kelipatan ganjil $\pi$).
        
- **Syarat Periodisitas dalam Waktu ($n$):** Sinyal kontinu $e^{j\omega_x t}$ selalu periodik untuk nilai $\omega_x$ berapa pun. Sebaliknya, sinyal diskrit $e^{j\omega_x n}$ periodik terhadap indeks $n$ ($e^{j\omega_x(n+N)} = e^{j\omega_x n}$) **jika dan hanya jika** rasio $\frac{\omega_x}{2\pi} = \frac{m}{N}$ merupakan **bilangan rasional** ($m, N$ bilangan bulat, $N > 0$). Jika $m$ dan $N$ tidak memiliki faktor persekutuan, periode fundamentalnya adalah $N = m\left(\frac{2\pi}{\omega_x}\right)$ dan frekuensi fundamentalnya $\frac{2\pi}{N} = \frac{\omega_x}{m}$.
    
- **Implikasi untuk Sinus dan Kosinus:** Karena $\cos(\omega_x n)$ dan $\sin(\omega_x n)$ adalah bagian real dan imajiner dari $e^{j\omega_x n}$, keduanya juga hanya periodik jika $\frac{\omega_x}{2\pi}$ merupakan bilangan rasional.
    

#### Inti Konseptual Contoh Periodisitas (Gambar 1.25 Modul DDA 16)

- $x[n] = \cos\left(\frac{2\pi}{12}n\right)$: Rasio $\frac{\omega_x}{2\pi} = \frac{1}{12}$ adalah bilangan rasional $\implies$ **periodik** dengan periode fundamental $N = 12$ sampel.
    
- $x[n] = \cos\left(\frac{8\pi}{31}n\right)$: Rasio $\frac{\omega_x}{2\pi} = \frac{4}{31}$ adalah bilangan rasional (angka $4$ dan $31$ tidak bisa disederhanakan lagi) $\implies$ **periodik** dengan periode fundamental $N = 31$ sampel.
    
- $x[n] = \cos\left(\frac{1}{6}n\right)$: Rasio $\frac{\omega_x}{2\pi} = \frac{1}{12\pi}$ adalah **bilangan irasional** karena faktor $\pi$ tidak saling meniadakan $\implies$ sinyal ini **tidak periodik** (pola sampelnya tidak pernah berulang secara identik).
    

### Subbab 6.2: Deret Fourier Waktu Diskrit (DTFS) untuk Sinyal Periodik

#### Konsep & Pattern Utama

Untuk menguraikan sinyal diskrit periodik $x[n]$ (dengan periode fundamental $N$ dan frekuensi dasar $\omega_0 = \frac{2\pi}{N}$) menjadi kombinasi linear harmonik-harmoniknya $\phi_k[n] = e^{jk\left(\frac{2\pi}{N}\right)n}$, konsep penting berikut berlaku:

  

- **Hanya Ada $N$ Buah Harmonik yang Unik:** Karena pergeseran frekuensi sebesar $2\pi$ menghasilkan sinyal diskrit yang identik, maka untuk harmonik ke-$(k+N)$ berlaku $\phi_{k+N}[n] = e^{j(k+N)\frac{2\pi}{N}n} = e^{jk\frac{2\pi}{N}n}e^{j2\pi n} = \phi_k[n]$. Artinya, dari tak hingga nilai indeks $k$, **hanya ada $N$ sinyal harmonik yang benar-benar berbeda** (misalnya untuk $k = 0, 1, \dots, N-1$).
    
- **Penjumlahan Berhingga (Bukan Tak Hingga):** Berbeda dengan Deret Fourier waktu kontinu yang menjumlahkan $k$ dari $-\infty$ hingga $+\infty$, persamaan DTFS hanya menjumlahkan sebanyak **$N$ suku berurutan** (ditulis dengan notasi $k = \langle N \rangle$):
    
    $$\text{Persamaan Sintesis: } x[n] = \sum_{k=\langle N \rangle} a_k e^{jk\left(\frac{2\pi}{N}\right)n} \qquad \text{Persamaan Analisis: } a_k = \frac{1}{N} \sum_{n=\langle N \rangle} x[n] e^{-jk\left(\frac{2\pi}{N}\right)n}$$
    
- **Koefisien Spektral $a_k$ Juga Periodik:** Karena $\phi_{k+N}[n] = \phi_k[n]$, koefisien deret Fourier $a_k$ juga **selalu berulang secara periodik terhadap indeks $k$ dengan periode $N$** ($a_{k+N} = a_k$).
    
- **Sifat-Sifat Khusus DTFS:** Perkalian dua sinyal periodik di domain waktu ($x[n]y[n]$) berkorespondensi dengan **konvolusi periodik** koefisien spektralnya ($d_k = \sum_{l=\langle N \rangle} a_l b_{k-l}$) pada selang $N$ sampel. Sementara operasi beda pertama ($x[n] - x[n-1]$) mengalikan $a_k$ dengan faktor $(1 - e^{-jk(2\pi/N)})$.
    

#### Inti Konseptual Contoh 1 – 4 (Modul DDA 16)

- **Contoh 1 & 2 — Trik Dekomposisi Euler (Tanpa Perlu Rumus Sigma):** Jika diberikan sinyal periodik berupa penjumlahan sinus/kosinus seperti $x[n] = 1 + \sin\left(\frac{2\pi}{N}n\right) + 3\cos\left(\frac{2\pi}{N}n\right) + \cos\left(\frac{4\pi}{N}n + \frac{\pi}{2}\right)$, **jangan menghitung rumus analisis $\frac{1}{N}\sum x[n]e^{-jk\omega_0 n}$**. Cukup pecah setiap sinus dan kosinus memakai identitas Euler menjadi suku-suku $e^{\pm jk\left(\frac{2\pi}{N}\right)n}$, lalu langsung baca bobot pengalinya sebagai koefisien $a_k$ (dengan $a_k = 0$ untuk indeks $k$ lain dalam satu periode $N$, dan nilai $a_k$ tersebut berulang setiap kelipatan $N$, misalnya $a_N = a_0$ atau $a_{2-N} = a_2$).
    
- **Contoh 3 & 4 — Gelombang Kotak Periodik & Sifat Linearitas:** Untuk gelombang kotak diskrit periodik ($x[n] = 1$ pada $-N_1 \le n \le N_1$ dalam satu periode $N$), penjumlahan analisis DTFS diselesaikan dengan rumus deret geometri hingga menghasilkan rasio sinus diskrit:
    
    $$a_k = \begin{cases} \frac{2N_1 + 1}{N}, & k = 0, \pm N, \pm 2N, \dots \\ \frac{1}{N}\frac{\sin\left(2\pi k \left(N_1 + \frac{1}{2}\right)/N\right)}{\sin(k\pi/N)}, & k \ne 0, \pm N, \pm 2N, \dots \end{cases}$$
    
    Pada Contoh 4, jika sinyal kotak tersebut digeser vertikal ke atas dengan menambahkan sinyal DC konstan $+1$, cukup gunakan **sifat linearitas** ($a_k = b_k + c_k$) dengan menyamakan periode referensi $N$ keduanya.
    

### Subbab 6.3: Dari DTFS ke Transformasi Fourier Waktu Diskrit (DTFT)

#### Konsep & Pattern Utama

Untuk menganalisis sinyal diskrit **aperiodik** $x[n]$ (yang tidak berulang), kita menurunkan DTFT dari DTFS melalui mekanisme limit yang sejalan dengan penurunan Transformasi Fourier kontinu:

  

- **Ide Jembatan ($N \to \infty$):** Bayangkan sebuah sinyal aperiodik berdurasi terbatas $x[n]$ dijadikan satu periode dari sinyal periodik imajiner $\tilde{x}[n]$ berperiode $N$, lalu kita tarik jarak pengulangannya hingga tak terhingga ($N \to \infty$). Saat $N \to \infty$, jarak antar sampel frekuensi $\omega_0 = \frac{2\pi}{N}$ menyusut menjadi $d\omega \to 0$, sehingga deret koefisien diskrit $Na_k$ berubah menjadi selubung fungsi kontinu $X(e^{j\omega})$.
    
- **Pasangan Persamaan DTFT:**
    
    $$\text{Persamaan Analisis (DTFT): } X(e^{j\omega}) = \sum_{n=-\infty}^{\infty} x[n]e^{-j\omega n}$$
    
    $$\text{Persamaan Sintesis (Invers DTFT): } x[n] = \frac{1}{2\pi}\int_{2\pi} X(e^{j\omega})e^{j\omega n}\,d\omega$$
    
- **Dua Perbedaan Fundamental antara DTFT dan CTFT (Waktu Kontinu):**
    
    1. **Spektrum Selalu Periodik:** Hasil DTFT $X(e^{j\omega})$ **selalu periodik terhadap frekuensi $\omega$ dengan periode $2\pi$**, sedangkan spektrum waktu kontinu $X(j\omega)$ umumnya tidak periodik.
        
    2. **Batas Integral Sintesis Terbatas:** Invers DTFT hanya diintegralkan pada sembarang selang frekuensi selebar $2\pi$ (misalnya $-\pi$ hingga $\pi$), bukan dari $-\infty$ hingga $+\infty$.
        
- **Membaca Karakteristik Sinyal dari Bentuk Spektrumnya:** Sinyal diskrit yang berubah mulus/lambat memiliki puncak spektrum $X(e^{j\omega})$ di sekitar $\omega = 0, \pm 2\pi$ (frekuensi rendah); sebaliknya, sinyal yang berosilasi cepat naik-turun memiliki puncak spektrum di sekitar $\omega = \pm\pi, \pm 3\pi$ (frekuensi tinggi).
    
- **Syarat Konvergensi:** Deret analisis DTFT konvergen apabila $x[n]$ terjumlahkan secara mutlak ($\sum_{n=-\infty}^{\infty} \vert{}x[n]\vert{} < \infty$) atau memiliki energi berhingga ($\sum_{n=-\infty}^{\infty} \vert{}x[n]\vert{}^2 < \infty$).
    

#### Inti Konseptual Contoh 5 & 6 (Modul DDA 16)

- **Contoh 5 — Sinyal Eksponensial Meluruh ($x[n] = a^n u[n]$ dengan $\vert{}a\vert{} < 1$):** Dengan menggunakan rumus deret geometri tak hingga ($\sum_{n=0}^{\infty} r^n = \frac{1}{1-r}$), diperoleh pasangan dasar terpenting dalam DTFT:
    
    $$a^n u[n] \xleftrightarrow{\mathcal{F}} X(e^{j\omega}) = \frac{1}{1 - ae^{-j\omega}}$$
    
    - **Makna Visual Spektrum (Gambar 5.4):** Jika **$a > 0$** (misalnya $(0.5)^n u[n]$, sinyal meluruh mulus tanpa berganti tanda), puncak magnitudo $\vert{}X(e^{j\omega})\vert{}$ berada di **$\omega = 0, \pm 2\pi$** (karakter _low-pass_). Sebaliknya, jika **$a < 0$** (misalnya $(-0.5)^n u[n]$, sinyal berganti tanda positif-negatif di setiap sampel), puncak magnitudo bergeser ke **$\omega = \pm\pi, \pm 3\pi$** (karakter _high-pass_)!
        
- **Contoh 6 — Pulsa Kotak Diskrit ($x[n] = 1$ untuk $\vert{}n\vert{} \le N_1$ dan $0$ di luar itu):** DTFT dari pulsa kotak simetris menghasilkan fungsi **_periodic sinc_** (sering disebut kernel Dirichlet):
    
    $$X(e^{j\omega}) = \begin{cases} \frac{\sin\left(\omega\left[N_1 + \frac{1}{2}\right]\right)}{\sin(\omega/2)}, & \omega \ne 0, \pm 2\pi, \dots \\ 2N_1 + 1, & \omega = 0, \pm 2\pi, \dots \end{cases}$$
    
    Sama seperti pasangan kotak $\leftrightarrow$ _sinc_ pada waktu kontinu, kotak di domain waktu menghasilkan kurva berosilasi mirip _sinc_ di domain frekuensi—bedanya pada waktu diskrit kurva tersebut berulang setiap periode $2\pi$.
    

### Subbab 6.4: Menyatukan Sinyal Periodik ke dalam Kerangka DTFT

#### Konsep & Pattern Utama

Agar sinyal periodik dan aperiodik dapat dianalisis secara seragam dalam satu kerangka matematika yang sama (DTFT), kita merumuskan DTFT untuk sinyal periodik menggunakan fungsi impuls Dirac $\delta(\omega)$:

  

- **Spektrum Eksponensial Kompleks Murni ($e^{j\omega_0 n}$):** Pada waktu kontinu, $e^{j\omega_0 t}$ menghasilkan satu impuls tunggal $2\pi\delta(\omega - \omega_0)$. Karena spektrum DTFT **wajib bersifat periodik dengan periode $2\pi$**, impuls di $\omega_0$ tersebut harus ikut berulang setiap kelipatan $2\pi$ menjadi deretan impuls (_impulse train_):
    
    $$e^{j\omega_0 n} \xleftrightarrow{\mathcal{F}} \sum_{l=-\infty}^{\infty} 2\pi\delta(\omega - \omega_0 - 2\pi l)$$
    
- **Jembatan Langsung dari Koefisien DTFS ke DTFT:** Jika suatu sinyal periodik $y[n]$ berperiode $N$ sudah diketahui koefisien deret Fouriernya ($a_k$), kita tidak perlu menghitung ulang dari awal. Spektrum DTFT-nya langsung berupa deretan impuls pada frekuensi-frekuensi harmonik $\omega = k\frac{2\pi}{N}$ dengan masing-masing impuls memiliki bobot $2\pi a_k$:
    
    $$y[n] = \sum_{k=\langle N \rangle} a_k e^{jk\left(\frac{2\pi}{N}\right)n} \xleftrightarrow{\mathcal{F}} Y(e^{j\omega}) = \sum_{k=-\infty}^{\infty} 2\pi a_k \delta\left(\omega - k\frac{2\pi}{N}\right)$$
    

#### Inti Konseptual Contoh 7 (Modul DDA 16)

- Untuk sinyal periodik $x[n] = \cos(\omega_0 n) = \frac{1}{2}e^{j\omega_0 n} + \frac{1}{2}e^{-j\omega_0 n}$ dengan $\omega_0 = \frac{2\pi}{5}$, spektrum DTFT-nya pada rentang frekuensi utama $-\pi \le \omega < \pi$ terdiri dari dua impuls berbobot $\pi$ di lokasi $\omega = +\frac{2\pi}{5}$ dan $\omega = -\frac{2\pi}{5}$, yang kemudian berulang secara identik setiap kelipatan $2\pi$ di sepanjang sumbu frekuensi.
    

Seluruh konsep utama **Part 6 (Modul DDA 16)** telah selesai dibahas. Apakah ada bagian yang ingin kamu tanyakan atau dibuatkan latihan soal konseptual, atau kamu siap mengetik **"lanjut"** untuk masuk ke **Part 7 (Bagian Terakhir: Sifat-Sifat DTFT, Filter Diskrit, & Teorema Sampling — Modul DDA 17)**?