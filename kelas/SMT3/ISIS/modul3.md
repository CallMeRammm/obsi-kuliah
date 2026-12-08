## Part 3: Transformasi Laplace Bagian 1 & _Region of Convergence_ (Modul DDA 12)

### Hubungan dengan Materi Sebelumnya (Part 2)

Pada **Part 2 (DDA 11)**, kita menggunakan Transformasi Fourier ($X(j\omega)$) untuk menganalisis sinyal dan sistem LTI di domain frekuensi. Namun, Transformasi Fourier memiliki kelemahan besar: banyak sinyal penting dalam rekayasa—seperti sinyal yang tumbuh eksponensial ($e^{2t}u(t)$) atau sinyal _ramp_ ($tu(t)$)—tidak memenuhi Kondisi Dirichlet karena integralnya tidak konvergen (meledak menuju tak hingga).

  

Di **Part 3 (DDA 12)** ini, kita mempelajari **Transformasi Laplace**, yang merupakan **generalisasi** dari Transformasi Fourier. Ide dasarnya sangat cerdik: jika sebuah sinyal $x(t)$ tidak konvergen saat diintegralkan langsung, kita kalikan dulu sinyal tersebut dengan faktor peredam eksponensial real $e^{-\sigma t}$ sebelum dikenai Transformasi Fourier. Dengan langkah ini, jangkauan analisis sistem LTI menjadi jauh lebih luas.

  

### Subbab 3.1: Filosofi Transformasi Laplace & _Eigenfunction_ $e^{st}$

#### Konsep & Pattern Utama

1. **Pola Perluasan dari Sumbu Imajiner ($j\omega$) ke Bidang Kompleks ($s$):**
    
    - Pada Transformasi Fourier, sinyal diuraikan menggunakan basis eksponensial kompleks berpangkat imajiner murni $e^{j\omega t}$.
        
    - Pada Transformasi Laplace, sinyal $x(t)$ dikalikan terlebih dahulu dengan $e^{-\sigma t}$ ($\sigma \in \mathbb{R}$) lalu dikenai Transformasi Fourier:
        
        $$\mathcal{F}\{x(t)e^{-\sigma t}\} = \int_{-\infty}^{\infty} \left[x(t)e^{-\sigma t}\right]e^{-j\omega t}\,dt = \int_{-\infty}^{\infty} x(t)e^{-(\sigma + j\omega)t}\,dt$$
        
    - Dengan mendefinisikan variabel frekuensi kompleks $s = \sigma + j\omega$, diperoleh rumus **Transformasi Laplace (Persamaan Analisis)**:
        
        $$X(s) = \int_{-\infty}^{\infty} x(t)e^{-st}\,dt$$
        
2. **Pola Peleburan ke Transformasi Fourier:** Saat kita mengambil nilai $\sigma = 0$ (artinya $s = 0 + j\omega = j\omega$), Transformasi Laplace otomatis menyusut dan berubah menjadi Transformasi Fourier ($X(s)\big\vert{}_{s=j\omega} = X(j\omega)$).
    
3. **Pola _Eigenfunction_ dan _Eigenvalue_ Umum:** Sama seperti $e^{j\omega t}$ di Part 2, sinyal eksponensial kompleks umum $e^{st}$ merupakan **_eigenfunction_** bagi sistem LTI waktu kontinu:
    
    $$e^{st} \xrightarrow{\text{Sistem LTI}} H(s)e^{st}$$
    
    Di sini, $H(s) = \int_{-\infty}^{\infty} h(\tau)e^{-s\tau}\,d\tau$ berperan sebagai **_eigenvalue_** sekaligus **Fungsi Alih (_Transfer Function_ / _System Function_)**. Jika masukan berupa kombinasi linear $\sum_k a_k e^{s_k t}$, keluarannya menjadi $\sum_k a_k H(s_k) e^{s_k t}$.
    

### Subbab 3.2: Konsep _Region of Convergence_ (ROC)

#### Konsep & Pattern Utama

1. **Apa itu ROC?** _Region of Convergence_ (Daerah Konvergensi) adalah himpunan nilai bilangan kompleks $s = \sigma + j\omega$ di bidang-$s$ (bidang 2 dimensi dengan sumbu horizontal $\sigma = \text{Re}\{s\}$ dan sumbu vertikal $\omega = \text{Im}\{s\}$) yang membuat integral Transformasi Laplace $X(s)$ bernilai berhingga (konvergen).
    
2. **Pattern Wajib Ujian (Aljabar Saja Tidak Cukup!):** Dua sinyal yang sangat berbeda di domain waktu bisa menghasilkan **ekspresi aljabar $X(s)$ yang sama persis**, tetapi memiliki **ROC yang berbeda**. Oleh karena itu, menuliskan hasil Transformasi Laplace tanpa menyertakan ROC dianggap salah atau tidak lengkap.
    

#### Contoh 1 & Contoh 2 (Modul DDA 12): Sinyal _Right-Sided_ vs _Left-Sided_

Perhatikan bagaimana dua sinyal berbeda di bawah ini menghasilkan rumus pecahan yang identik, namun ROC-nya berlawanan arah:

  

- **Contoh 1 — Sinyal _Right-Sided_ ($x(t) = e^{-at}u(t)$):**
    
    - Karena $u(t) = 1$ untuk $t \ge 0$ dan $0$ untuk $t < 0$, batas bawah integral dimulai dari $0$:
        
        $$X(s) = \int_{0}^{\infty} e^{-at}e^{-(\sigma + j\omega)t}\,dt = \int_{0}^{\infty} e^{-(a+\sigma)t}e^{-j\omega t}\,dt$$
        
    - Agar integral menuju $t \to \infty$ tidak meledak menjadi tak hingga, pangkat realnya harus negatif, yaitu $-(a + \sigma) < 0$ atau $a + \sigma > 0 \iff \sigma > -a$.
        
    - Hasil evaluasinya adalah:
        
        $$e^{-at}u(t) \xleftrightarrow{\mathcal{L}} X(s) = \frac{1}{s+a}, \quad \text{dengan ROC: } \text{Re}\{s\} > -a$$
        
    - **Kasus Khusus ($a = 0$):** Untuk fungsi undak satuan $x(t) = u(t)$, diperoleh pasangan dasar $u(t) \xleftrightarrow{\mathcal{L}} \frac{1}{s}$ dengan ROC $\text{Re}\{s\} > 0$.
        
- **Contoh 2 — Sinyal _Left-Sided_ ($x(t) = -e^{-at}u(-t)$):**
    
    - Karena $u(-t) = 1$ untuk $t \le 0$ dan $0$ untuk $t > 0$, integral dievaluasi dari $-\infty$ hingga $0$:
        
        $$X(s) = -\int_{-\infty}^{0} e^{-at}e^{-(\sigma + j\omega)t}\,dt = -\int_{-\infty}^{0} e^{-(a+\sigma)t}e^{-j\omega t}\,dt$$
        
    - Karena batas bawahnya $t \to -\infty$ (bernilai negatif besar), agar suku $e^{-(a+\sigma)t}$ meluruh menjadi $0$ saat $t \to -\infty$, koefisien $(a + \sigma)$ harus bernilai **negatif**: $a + \sigma < 0 \iff \sigma < -a$.
        
    - Setelah batas $t=0$ dan $t=-\infty$ dimasukkan, tanda negatif di depan saling meniadakan sehingga diperoleh:
        
        $$-e^{-at}u(-t) \xleftrightarrow{\mathcal{L}} X(s) = \frac{1}{s+a}, \quad \text{dengan ROC: } \text{Re}\{s\} < -a$$
        

> **Pattern Praktis untuk Hafalan Ujian:**
> 
>   
> 
> - Bentuk $e^{-at}u(t)$ (_right-sided_) $\implies \frac{1}{s+a}$ dengan ROC di **kanan** $-a$ ($\text{Re}\{s\} > -a$).
>     
> - Bentuk $-e^{-at}u(-t)$ (_left-sided_) $\implies \frac{1}{s+a}$ dengan ROC di **kiri** $-a$ ($\text{Re}\{s\} < -a$).
>     

### Subbab 3.3: Fungsi Rasional dan Plot _Pole-Zero_ pada Bidang-$s$

#### Konsep & Pattern Utama

1. **Fungsi Rasional:** Sebagian besar sinyal dalam analisis sistem LTI menghasilkan Transformasi Laplace berbentuk rasio dua polinomial $X(s) = \frac{N(s)}{D(s)}$.
    
2. **Definisi _Pole_ dan _Zero_:** Untuk fungsi rasional $X(s) = \frac{N(s)}{D(s)}$, titik-titik kritis pada bidang-$s$ dibedakan menjadi dua jenis:
    

|**Elemen**|**Definisi Matematis**|**Nilai X(s)**|**Simbol Plot Bidang-s**|
|---|---|---|---|
|**Pole**|Akar-akar polinomial penyebut: $D(s) = 0$|$X(s) \to \infty$|Tanda silang (**X**)|
|**Zero**|Akar-akar polinomial pembilang: $N(s) = 0$|$X(s) = 0$|Lingkaran kecil (**O**)|

3. **Pola Irisan ROC pada Kombinasi Linear:** Jika suatu sinyal merupakan penjumlahan beberapa komponen sinyal ($x(t) = x_1(t) + x_2(t)$), maka ROC totalnya adalah **irisan ($\cap$)** dari masing-masing ROC komponennya.
    

#### Rangkuman Contoh 3, 4, dan 5 (Modul DDA 12)

- **Contoh 3 (Kombinasi Eksponensial Real):** Untuk $x(t) = 3e^{-2t}u(t) - 2e^{-t}u(t)$, masing-masing suku memiliki transformasi $\frac{3}{s+2}$ ($\text{Re}\{s\} > -2$) dan $-\frac{2}{s+1}$ ($\text{Re}\{s\} > -1$). Dengan menyamakan penyebut, diperoleh $X(s) = \frac{s-1}{(s+1)(s+2)}$ dengan irisan ROC $\text{Re}\{s\} > -1$. Plot bidang-$s$ memiliki _pole_ (**X**) di $s = -1$ dan $s = -2$, serta _zero_ (**O**) di $s = 1$.
    
- **Contoh 4 (Sinyal Teredam Kosinus):** Untuk $x(t) = e^{-2t}u(t) + e^{-t}\cos(3t)u(t)$, gunakan identitas Euler $\cos(3t) = \frac{e^{j3t} + e^{-j3t}}{2}$ sehingga sinyal terpecah menjadi $e^{-2t}u(t) + \frac{1}{2}e^{-(1-3j)t}u(t) + \frac{1}{2}e^{-(1+3j)t}u(t)$. Transformasi masing-masing suku memberikan:
    
    $$X(s) = \frac{1}{s+2} + \frac{0.5}{s+1-3j} + \frac{0.5}{s+1+3j} = \frac{2s^2+5s+12}{(s^2+2s+10)(s+2)}$$
    
    Irisan dari $\text{Re}\{s\} > -2$ dan $\text{Re}\{s\} > -1$ menghasilkan ROC: $\text{Re}\{s\} > -1$, dengan pasangan _pole_ kompleks konjugat di $s = -1 \pm 3j$ serta satu _pole_ real di $s = -2$.
    
- **Contoh 5 (Melibatkan Impuls Satuan $\delta(t)$):** Untuk $x(t) = \delta(t) - \frac{4}{3}e^{-t}u(t) + \frac{1}{3}e^{2t}u(t)$, gunakan pasangan dasar $\delta(t) \xleftrightarrow{\mathcal{L}} 1$ yang konvergen untuk **seluruh bidang-$s$**. Maka diperoleh:
    
    $$X(s) = 1 - \frac{4/3}{s+1} + \frac{1/3}{s-2} = \frac{(s-1)^2}{(s+1)(s-2)}$$
    
    Irisan dari seluruh bidang-$s$, $\text{Re}\{s\} > -1$, dan $\text{Re}\{s\} > 2$ menghasilkan ROC: $\text{Re}\{s\} > 2$, dengan _zero_ kembar dua di $s = 1$.
    

### Subbab 3.4: Delapan (8) Sifat _Region of Convergence_ (ROC)

Delapan sifat berikut adalah senjata utama untuk mengerjakan soal pilihan ganda maupun esai analisis bidang-$s$ tanpa perlu menghitung integral yang panjang:

  

1. **Sifat 1 (Bentuk Pita Vertikal):** ROC dari $X(s)$ selalu berbentuk pita (_strip_) atau bidang yang sejajar dengan sumbu-$j\omega$. Alasannya, syarat konvergensi mutlak $\int_{-\infty}^{\infty} \vert{}x(t)\vert{}e^{-\sigma t}\,dt < \infty$ hanya bergantung pada bagian real $\sigma = \text{Re}\{s\}$, bukan pada frekuensi $\omega$.
    
2. **Sifat 2 (Bebas dari _Pole_):** Untuk $X(s)$ yang berbentuk fungsi rasional, ROC **tidak pernah mengandung _pole_**, karena pada titik _pole_ nilai $X(s) = \infty$ (tidak konvergen).
    
3. **Sifat 3 (Sinyal Berdurasi Terbatas):** Jika $x(t)$ hanya bernilai tak-nol pada selang waktu berhingga $T_1 \le t \le T_2$ dan bersifat _absolutely integrable_ ($\int_{T_1}^{T_2} \vert{}x(t)\vert{}\,dt < \infty$), maka ROC-nya meliputi **seluruh bidang-$s$**. Perkalian dengan $e^{-\sigma t}$ tetap menghasilkan luas yang berhingga untuk nilai $\sigma$ berapa pun.
    
4. **Sifat 4 (Sinyal _Right-Sided_ $\implies$ _Right-Half Plane_):** Jika $x(t)$ bersifat _right-sided_ ($x(t) = 0$ untuk $t < T_1$) dan diketahui ada garis $\text{Re}\{s\} = \sigma_0$ di dalam ROC, maka seluruh area di sebelah kanannya ($\text{Re}\{s\} > \sigma_0$) pasti termasuk dalam ROC. Secara intuitif, untuk $\sigma_1 > \sigma_0$, faktor $e^{-\sigma_1 t}$ meluruh lebih cepat saat $t \to \infty$ sehingga menjamin konvergensi.
    
5. **Sifat 5 (Sinyal _Left-Sided_ $\implies$ _Left-Half Plane_):** Jika $x(t)$ bersifat _left-sided_ ($x(t) = 0$ untuk $t > T_2$) dan diketahui garis $\text{Re}\{s\} = \sigma_0$ masuk ke dalam ROC, maka seluruh area di sebelah kirinya ($\text{Re}\{s\} < \sigma_0$) pasti termasuk dalam ROC.
    
6. **Sifat 6 (Sinyal _Two-Sided_ $\implies$ Bentuk Pita / _Strip_):** Jika $x(t)$ bernilai tak-nol dari $-\infty$ hingga $+\infty$ (_two-sided_), sinyal dapat dipecah menjadi komponen kanan $x_R(t)$ (ROC: $\text{Re}\{s\} > \sigma_R$) dan komponen kiri $x_L(t)$ (ROC: $\text{Re}\{s\} < \sigma_L$). ROC totalnya adalah irisan keduanya berupa pita $\sigma_R < \text{Re}\{s\} < \sigma_L$ (dengan syarat $\sigma_R < \sigma_L$; jika tidak beririsan, sinyal tidak memiliki Transformasi Laplace).
    
7. **Sifat 7 (Batas ROC Fungsi Rasional):** Untuk $X(s)$ rasional, batas-batas ROC selalu berupa garis vertikal yang tepat melewati lokasi _pole-pole_ atau melebar hingga $\text{Re}\{s\} = \pm\infty$.
    
8. **Sifat 8 (Aturan Praktis _Pole_ Terluar untuk Fungsi Rasional):**
    
    - Jika $x(t)$ _right-sided_ dan $X(s)$ rasional, ROC adalah bidang setengah kanan persis di sebelah kanan **_pole_ paling kanan**.
        
    - Jika $x(t)$ _left-sided_ dan $X(s)$ rasional, ROC adalah bidang setengah kiri persis di sebelah kiri **_pole_ paling kiri**.
        

#### Contoh 6 & Contoh 7 (Modul DDA 12): Kasus Jebakan _Pole_ Semu & Sinyal _Two-Sided_

- **Contoh 6 — Jebakan _Pole_ pada Sinyal Durasi Terbatas:**
    
    - **Soal:** Tentukan Transformasi Laplace dan ROC dari $x(t) = e^{-at}$ untuk $0 < t < T$, dan $0$ untuk $t$ lainnya.
        
    - **Pembahasan:**
        
        1. Hitung integralnya:
            
            $$X(s) = \int_{0}^{T} e^{-at}e^{-st}\,dt = \int_{0}^{T} e^{-(s+a)t}\,dt = \frac{1}{s+a}\left[1 - e^{-(s+a)T}\right]$$
            
        2. **Analisis Jebakan:** Sekilas penyebut $(s+a)$ membuat $s = -a$ tampak seperti _pole_. Namun saat $s = -a$, pembilangnya $1 - e^{0} = 0$, sehingga muncul bentuk tak tentu $0/0$.
            
        3. Gunakan Aturan L'Hôpital untuk mengevaluasi limit saat $s \to -a$:
            
            $$\lim_{s \to -a} X(s) = \lim_{s \to -a} \frac{\frac{d}{ds}\left(1 - e^{-(s+a)T}\right)}{\frac{d}{ds}(s+a)} = \lim_{s \to -a} T e^{-(s+a)T} = T$$
            
        4. Karena nilainya berhingga ($T$), titik $s = -a$ **bukan _pole_** (_pole-zero cancellation_), sehingga ROC benar-benar meliputi **seluruh bidang-$s$** sesuai Sifat 3.
            
- **Contoh 7 — Sinyal _Two-Sided_ ($x(t) = e^{-b\vert{}t\vert{}}$):**
    
    - **Soal:** Tentukan Transformasi Laplace dan ROC dari $x(t) = e^{-b\vert{}t\vert{}}$ untuk kasus $b > 0$ dan $b \le 0$.
        
    - **Pembahasan:**
        
        1. Pecah nilai mutlak menjadi bagian kanan dan kiri: $x(t) = e^{-bt}u(t) + e^{bt}u(-t)$.
            
        2. Transformasi masing-masing bagian berdasarkan Contoh 1 dan Contoh 2:
            
            $$e^{-bt}u(t) \xleftrightarrow{\mathcal{L}} \frac{1}{s+b}, \quad \text{Re}\{s\} > -b$$
            
            $$e^{bt}u(-t) \xleftrightarrow{\mathcal{L}} \frac{-1}{s-b}, \quad \text{Re}\{s\} < b$$
            
        3. **Evaluasi Irisan ROC:**
            
            - Jika **$b > 0$**, interval $\text{Re}\{s\} > -b$ dan $\text{Re}\{s\} < b$ saling beririsan membentuk pita vertikal **$-b < \text{Re}\{s\} < b$**, dengan hasil:
                
                $$X(s) = \frac{1}{s+b} - \frac{1}{s-b} = \frac{-2b}{s^2 - b^2}, \quad -b < \text{Re}\{s\} < b$$
                
            - Jika **$b \le 0$**, tidak ada nilai $\text{Re}\{s\}$ yang sekaligus lebih besar dari $-b$ dan lebih kecil dari $b$ (irisan kosong), sehingga sinyal ini **tidak memiliki Transformasi Laplace**.
                

Semua materi **Part 3 (Modul DDA 12)** sudah selesai dibahas dengan lengkap. Apakah ada bagian yang ingin kamu tanyakan atau dibuatkan **soal latihan tingkat menengah**, atau kamu siap mengetik **"lanjut"** untuk masuk ke **Part 4 (Transformasi Laplace Bagian 2: Invers Laplace dengan _Partial Fraction Expansion_ & 9 Sifat Transformasi Laplace — Modul DDA 13)**?