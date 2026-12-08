# Bab 2: Integrasi Numerik I — Rumus Newton-Cotes

Di Bab 1, kita sudah melihat bahwa _Left Riemann Sum_ mampu menghampiri integral dengan memotong area di bawah kurva menjadi persegi panjang datar, tetapi error-nya turun sangat lambat ($\mathcal{O}(h)$) sehingga membutuhkan ribuan potongan untuk mencapai ketelitian tinggi. Di **Bab 2** ini, kita akan menutup celah error tersebut secara drastis tanpa harus memperbanyak potongan, caranya dengan mengganti atap persegi panjang yang datar menjadi **garis miring (Aturan Trapesium)** dan **kurva polinomial melengkung (Aturan Simpson $1/3$, Simpson $3/8$, dan Boole)**—yang semuanya tergabung dalam keluarga besar **Rumus Newton-Cotes**.

  

## 2.1 Persoalan dan Soal Uji

### Konsep Inti Subbab

Subbab ini memperkenalkan motivasi nyata integrasi numerik pada data diskret hasil pengukuran lapangan yang tidak memiliki rumus fungsi analitik. Karena jawaban eksak dari data lapangan tidak diketahui, kita memerlukan sebuah **soal uji (_benchmark problem_)** yang jawaban eksaknya sudah pasti untuk menguji dan membandingkan seberapa akurat setiap metode numerik bekerja.

  

### Penjelasan Mendetail

Bayangkan kamu menjadi seorang petugas atau insinyur yang diminta menghitung luas sebidang lahan di antara jalan desa yang lurus dan tepi sungai yang berkelok-kelok sepanjang $80\text{ meter}$. Karena tepi sungai berkelok secara alami, tidak ada persamaan matematika $f(x)$ yang bisa menggambarkan bentuk tepi sungai tersebut. Yang bisa kamu lakukan hanyalah mengukur lebar lahan (jarak tegak lurus dari jalan ke tepi sungai) setiap selang $10\text{ meter}$, sehingga diperoleh **sembilan titik data diskret**:

  

$$0,\; 12,\; 18,\; 21,\; 22,\; 20,\; 17,\; 11,\; 0\text{ meter}$$

  

Jika kita langsung menerapkan berbagai rumus integrasi numerik pada data lahan ini, kita akan mendapat angka hasil yang sedikit berbeda-beda, tetapi kita **tidak tahu mana yang paling benar** karena luas eksak lahan tersebut memang tidak pernah diketahui.

  

Oleh sebab itu, dalam komputasi numerik berlaku standar pengujian: **uji dulu setiap metode pada sebuah "soal uji" yang nilai eksaknya sudah diketahui secara analitik**. Sepanjang Bab 2 ini, modul menggunakan satu soal uji utama sebagai tolok ukur bersama:

  

$$I = \int_{0}^{1} e^x\,dx = \left[e^x\right]_{0}^{1} = e^1 - e^0 = e - 1 \approx 1,718282$$

Untuk menguji metode-metode di bab ini secara adil, selang $[0, 1]$ dibagi menjadi **$n = 4$ subselang** dengan lebar langkah seragam $h = \frac{1 - 0}{4} = 0,25$, sehingga titik-titik evaluasi dan nilai fungsinya adalah:

  

- $x_0 = 0,00 \implies f_0 = e^{0} = 1,000000$
    
- $x_1 = 0,25 \implies f_1 = e^{0,25} \approx 1,284025$
    
- $x_2 = 0,50 \implies f_2 = e^{0,50} \approx 1,648721$
    
- $x_3 = 0,75 \implies f_3 = e^{0,75} \approx 2,117000$
    
- $x_4 = 1,00 \implies f_4 = e^{1,00} \approx 2,718282$
    

### Contoh Penerapan Subbab 2.1

**Soal:** Sebuah sensor mengukur debit air sungai (dalam $\text{m}^3/\text{detik}$) setiap selang waktu $2\text{ detik}$ selama $8\text{ detik}$, menghasilkan data: $4,0;\; 5,2;\; 6,8;\; 7,5;\; 6,0$. Tentukan parameter partisi ($a, b, n, h$) serta identifikasi indeks titik $x_i$ dan nilai fungsi $f_i$ yang siap dimasukkan ke rumus integrasi numerik.

  

**Penyelesaian:**

  

1. **Tentukan batas selang $[a, b]$:** Pengukuran dimulai pada $t = 0\text{ detik}$ ($a = 0$) dan berakhir pada $t = 8\text{ detik}$ ($b = 8$).
    
2. **Tentukan jumlah subselang $n$ dan lebar langkah $h$:** Terdapat $5$ titik data pengukuran. Ingat bahwa $5$ titik membatasi **$n = 4$ subselang** (selalu berlaku $n = \text{jumlah titik} - 1$). Lebar langkahnya adalah:
    
    $$h = \frac{b - a}{n} = \frac{8 - 0}{4} = 2\text{ detik}$$
    
3. **Petakan pasangan titik $(x_i, f_i)$:**
    
    - $i = 0: x_0 = 0 \implies f_0 = 4,0$
        
    - $i = 1: x_1 = 2 \implies f_1 = 5,2$
        
    - $i = 2: x_2 = 4 \implies f_2 = 6,8$
        
    - $i = 3: x_3 = 6 \implies f_3 = 7,5$
        
    - $i = 4: x_4 = 8 \implies f_4 = 6,0$ _(Susunan tabel $(x_i, f_i)$ seperti ini adalah langkah pertama yang wajib kamu buat saat mengerjakan soal data diskret)._
        

## 2.2 Gagasan Dasar: _Direct Fit Polynomial_

### Konsep Inti Subbab

Subbab ini menjelaskan prinsip fundamental yang mendasari hampir seluruh metode integrasi numerik, yaitu mengganti fungsi asli $f(x)$ yang rumit dengan fungsi polinomial sederhana $P(x)$ yang dicocokkan melalui titik-titik data yang diketahui. Polinomial dipilih karena sangat mudah diintegralkan secara analitik menggunakan aturan pangkat, mulus tanpa diskontinuitas, dan mampu menghampiri fungsi rumit hingga ketelitian yang diinginkan.

  

### Penjelasan Mendetail

Polinomial berderajat $n$ dalam variabel $x$ berbentuk:

  

$$P(x) = a_0 + a_1 x + a_2 x^2 + \dots + a_n x^n$$

dengan $a_0, a_1, \dots, a_n$ adalah koefisien konstan dan $n$ adalah pangkat tertinggi variabel $x$.

  

**Mengapa polinomial menjadi pilihan utama dalam metode numerik?** Modul merangkum **tiga keunggulan polinomial**:

  

1. **Mudah dioperasikan:** Polinomial dapat dijumlahkan, dikalikan, diturunkan, dan diintegralkan dengan sangat mudah cukup menggunakan aturan pangkat dasar (misalnya $\int (3x^2 + 2x + 1)\,dx = x^3 + x^2 + x + C$).
    
2. **Baik untuk hampiran:** Fungsi transenden yang rumit (eksponensial $e^x$, logaritma $\ln x$, trigonometri $\sin x$) dapat didekati oleh polinomial hingga ketelitian berapa pun yang diinginkan (seperti melalui deret Taylor atau interpolasi).
    
3. **Kontinu dan mulus:** Polinomial tidak memiliki patahan (_diskontinuitas_) ataupun lonjakan tak hingga (_singularitas_), sehingga sangat aman dan stabil untuk komputasi komputer.
    

Dari ketiga sifat tersebut lahirlah **Prinsip _Direct Fit Polynomial_**:

  

> _Daripada mengintegralkan fungsi $f(x)$ yang sulit secara langsung, paksakan sebuah polinomial sederhana $p(x)$ melewati titik-titik data $(x_i, f_i)$ yang diketahui, lalu integralkan polinomial $p(x)$ tersebut secara eksak._
> 
>   

**Mengapa kita masih butuh rumus siap pakai (Newton-Cotes)?** Meskipun prinsip _direct fit_ benar, jika setiap kali menghitung integral kita harus menyusun dan menyelesaikan sistem persamaan linear untuk mencari koefisien $a_0, a_1, a_2, \dots$ terlebih dahulu, perhitungannya akan sangat melelahkan. Rumus Newton-Cotes mengatasi masalah ini dengan mengintegralkan polinomial tersebut **satu kali secara simbolik**, sehingga kita tinggal menggunakan rumus jumlah berbobot secara langsung.

  

### Contoh Soal Subbab 2.2

#### Contoh 2.1 (Modul): _Direct Fit_ Melalui Tiga Titik

**Soal:** Tariklah sebuah polinomial derajat dua (parabola) melalui tiga titik pada kurva $f(x) = e^x$, yaitu $(0;\; 1)$, $(0,5;\; 1,648721)$, dan $(1;\; 2,718282)$, lalu gunakan polinomial tersebut untuk menghampiri $\int_{0}^{1} e^x\,dx$.

  

**Penyelesaian:**

  

1. **Susun bentuk polinomial derajat dua:**
    
    $$p(x) = a_0 + a_1 x + a_2 x^2$$
    
2. **Substitusikan ketiga titik untuk menyusun sistem persamaan linear:**
    
    - Titik $(0;\; 1)$: $a_0 + a_1(0) + a_2(0)^2 = 1 \implies a_0 = 1$
        
    - Titik $(0,5;\; 1,648721)$: $1 + 0,5a_1 + 0,25a_2 = 1,648721 \implies 0,5a_1 + 0,25a_2 = 0,648721$ (kalikan $4$: $2a_1 + a_2 = 2,594885$)
        
    - Titik $(1;\; 2,718282)$: $1 + a_1 + a_2 = 2,718282 \implies a_1 + a_2 = 1,718282$
        
3. **Eliminasi untuk mencari koefisien $a_1$ dan $a_2$:** Kurangkan persamaan kedua dengan persamaan ketiga:
    
    $$(2a_1 + a_2) - (a_1 + a_2) = 2,594885 - 1,718282 \implies a_1 = 0,876603$$
    
    Substitusikan kembali ke $a_1 + a_2 = 1,718282$:
    
    $$a_2 = 1,718282 - 0,876603 = 0,841679$$
    
    Jadi, polinomial penggantinya adalah $p(x) = 1 + 0,876603x + 0,841679x^2$.
    
4. **Integralkan $p(x)$ secara eksak pada $[0, 1]$:**
    
    $$\int_{0}^{1} p(x)\,dx = \left[a_0 x + \frac{a_1}{2}x^2 + \frac{a_2}{3}x^3\right]_{0}^{1} = a_0 + \frac{a_1}{2} + \frac{a_2}{3}$$
    
    $$\int_{0}^{1} p(x)\,dx = 1 + \frac{0,876603}{2} + \frac{0,841679}{3} = 1 + 0,438302 + 0,280560 = 1,718861$$
    

**Hasil Akhir:** $1,718861$, dengan error $\vert{}1,718861 - 1,718282\vert{} = 5,8 \times 10^{-4}$. Perhatikan bahwa angka ini akan muncul kembali secara instan tanpa perlu menyusun persamaan linear saat kita menggunakan **Aturan Simpson $1/3$** dengan $n = 2$.

  

## 2.3 Riemann Sum Kiri, Kanan, dan Tengah

### Konsep Inti Subbab

Subbab ini membandingkan tiga pilihan pengambilan tinggi persegi panjang pada metode Riemann Sum: ujung kiri, ujung kanan, dan titik tengah subselang. Perbandingan ini mengungkap dua wawasan penting: titik kiri dan kanan meleset ke arah berlawanan (sehingga rata-ratanya saling meniadakan error), sementara titik tengah jauh lebih akurat karena kelebihan dan kekurangan luas di dalam satu potong saling menutup.

  

### Penjelasan Mendetail

Pada Bab 1, kita hanya mengambil tinggi persegi panjang dari titik ujung kiri $f(x_i)$. Sebenarnya, pada setiap subselang $[x_i, x_{i+1}]$ yang berlebar $h$, kita punya tiga opsi pemilihan tinggi:

  

1. **Riemann Sum Kiri (_Left Riemann Sum_):** Menggunakan ujung kiri $f(x_i)$:
    
    $$L_n = h\left(f_0 + f_1 + f_2 + \dots + f_{n-1}\right)$$
    
2. **Riemann Sum Kanan (_Right Riemann Sum_):** Menggunakan ujung kanan $f(x_{i+1})$:
    
    $$R_n = h\left(f_1 + f_2 + f_3 + \dots + f_n\right)$$
    
3. **Riemann Sum Tengah (_Midpoint Rule_):** Menggunakan nilai fungsi tepat di tengah-tengah subselang $x_{i + 1/2} = x_i + \frac{h}{2}$:
    
    $$M_n = h \sum_{i=0}^{n-1} f\left(x_i + \frac{h}{2}\right)$$
    

Perhatikan hasil perbandingan ketiganya pada soal uji $\int_{0}^{1} e^x\,dx \approx 1,718282$ dengan $n = 4$ ($h = 0,25$) dari Tabel 2.1 modul:

  

|**Titik Tinggi**|**Rumus untuk n=4n = 4n=4**|**Hasil**|**Error Mutlak**|**Keterangan Perilaku**|
|---|---|---|---|---|
|**Kiri**|$h(f_0 + f_1 + f_2 + f_3)$|$1,512437$|$0,205845$|_Underestimate_ (terlalu kecil)|
|**Kanan**|$h(f_1 + f_2 + f_3 + f_4)$|$1,942007$|$0,223725$|_Overestimate_ (terlalu besar)|
|**Tengah**|$h \sum_{i=0}^{3} f\left(x_i + \frac{h}{2}\right)$|$1,713815$|$0,004467$|Jauh lebih akurat ($46\times$ lebih teliti!)|

**Dua pelajaran krusial dari tabel ini:**

  

- **Kiri dan kanan saling berlawanan:** Karena $e^x$ fungsi naik, $L_4$ kurang sebesar $0,2058$ sedangkan $R_4$ berlebih sebesar $0,2237$. Jika keduanya dirata-ratakan, error besar yang berlawanan arah tersebut akan saling menghapus—inilah cikal bakal **Aturan Trapesium**.
    
- **Keajaiban titik tengah:** Pada satu subselang, bagian kiri persegi panjang menonjol di atas kurva (kelebihan luas), sedangkan bagian kanannya berada di bawah kurva (kekurangan luas). Keduanya hampir sama besar sehingga saling menutupi di dalam satu potongan.
    

### Contoh Penerapan Subbab 2.3

**Soal:** Buktikan hasil $M_4 = 1,713815$ pada Tabel 2.1 modul dengan menghitung langkah demi langkah _Midpoint Riemann Sum_ untuk $\int_{0}^{1} e^x\,dx$ dengan $n = 4$ ($h = 0,25$).

  

**Penyelesaian:**

  

1. **Tentukan keempat subselang dan titik tengah masing-masing ($x_i + \frac{h}{2} = x_i + 0,125$):**
    
    - Subselang 1 $[0;\; 0,25] \implies x_{\text{tengah},0} = 0,125 \implies f(0,125) = e^{0,125} \approx 1,133148$
        
    - Subselang 2 $[0,25;\; 0,50] \implies x_{\text{tengah},1} = 0,375 \implies f(0,375) = e^{0,375} \approx 1,454991$
        
    - Subselang 3 $[0,50;\; 0,75] \implies x_{\text{tengah},2} = 0,625 \implies f(0,625) = e^{0,625} \approx 1,868246$
        
    - Subselang 4 $[0,75;\; 1,00] \implies x_{\text{tengah},3} = 0,875 \implies f(0,875) = e^{0,875} \approx 2,398875$
        
2. **Jumlahkan semua tinggi dan kalikan dengan lebar $h = 0,25$:**
    
    $$M_4 = 0,25 \times (1,133148 + 1,454991 + 1,868246 + 2,398875) = 0,25 \times 6,855260 = 1,713815$$
    
3. **Bandingkan dengan nilai eksak $1,718282$:**
    
    $$\text{Error} = \vert{}1,713815 - 1,718282\vert{} = 0,004467$$
    
    _(Catatan: Meski sangat akurat, Midpoint Rule membutuhkan evaluasi di titik tengah yang sering kali tidak tersedia jika soal berupa tabel data pengukuran lapangan)._
    

## 2.4 Aturan Trapesium (_Trapezoidal Rule_)

### Konsep Inti Subbab

Subbab ini membahas **Aturan Trapesium**, yang mengganti atap persegi panjang datar dengan garis lurus miring yang menghubungkan dua titik berurutan $(x_i, f_i)$ dan $(x_{i+1}, f_{i+1})$ (polinomial derajat satu). Metode ini berlaku untuk sembarang jumlah subselang $n$ (baik genap maupun ganjil) dan memiliki orde error $\mathcal{O}(h^2)$, artinya mengecilkan langkah $h$ menjadi setengahnya akan memangkas error menjadi seperempatnya.

  

### Penjelasan Mendetail

#### 2.4.1 Penurunan Rumus Trapesium Tunggal dan Komposit

Alih-alih menganggap fungsi konstan datar pada subselang $[x_i, x_{i+1}]$, Aturan Trapesium menghampiri kurva dengan garis lurus yang menghubungkan ujung kiri $(x_i, f_i)$ dan ujung kanan $(x_{i+1}, f_{i+1})$. Bangun datar yang terbentuk di bawah garis miring tersebut adalah sebuah **trapesium siku-siku** dengan dua sisi sejajar vertikal setinggi $f_i$ dan $f_{i+1}$, serta lebar alas $h$.

  

- **Luas Satu Trapesium:**
    
    $$A_i = \frac{h}{2}(f_i + f_{i+1})$$
    
- **Menggabungkan $n$ Trapesium (Bentuk Komposit):** Jika selang $[a, b]$ dibagi menjadi $n$ trapesium dan seluruh luasnya dijumlahkan:
    
    $$T(h) = \frac{h}{2}(f_0 + f_1) + \frac{h}{2}(f_1 + f_2) + \frac{h}{2}(f_2 + f_3) + \dots + \frac{h}{2}(f_{n-1} + f_n)$$
    
    Perhatikan pola kemunculan setiap titik:
    
    - Titik ujung paling kiri ($f_0$) dan paling kanan ($f_n$) hanya muncul **1 kali**.
        
    - Seluruh titik bagian dalam ($f_1, f_2, \dots, f_{n-1}$) menjadi sisi kanan satu trapesium sekaligus sisi kiri trapesium berikutnya, sehingga terhitung **2 kali**.
        

Dengan demikian, diperoleh rumus **Aturan Trapesium Komposit**:

  

$$\int_{a}^{b} f(x)\,dx \approx T(h) = \frac{h}{2}\left[f_0 + 2f_1 + 2f_2 + \dots + 2f_{n-1} + f_n\right], \quad h = \frac{b - a}{n}$$

  

- **Catatan Penting:** Aturan Trapesium **tidak membatasi nilai $n$**—jumlah segmen $n$ boleh genap maupun ganjil. Selain itu, secara aljabar rumus ini identik dengan rata-rata Riemann Sum Kiri dan Kanan: $T(h) = \frac{L_n + R_n}{2}$.
    

#### 2.4.2 Rumus Error Aturan Trapesium ($\mathcal{O}(h^2)$)

Jika turunan kedua $f''(x)$ kontinu pada $[a, b]$, error eksak dari Aturan Trapesium Komposit diberikan oleh:

  

$$E_T = I - T(h) = -\frac{(b - a)}{12} h^2 f''(\xi)$$

untuk suatu titik $\xi \in [a, b]$. Dua hal penting dari rumus error ini:

  

1. **Orde $\mathcal{O}(h^2)$:** Error berbanding lurus dengan $h^2$. Jika kamu memperkecil $h$ menjadi $\frac{1}{2}$-nya (menggandakan $n$), error akan turun sekitar $\left(\frac{1}{2}\right)^2 = \frac{1}{4}$ kali lipat.
    
2. **Prediksi _Overestimate_ vs _Underestimate_:** Karena ada tanda minus di depan rumus, jika kurva **cekung ke atas** ($f''(x) > 0$, seperti $x^2$ atau $e^x$), maka $E_T = I - T(h) < 0 \implies T(h) > I$. Artinya, garis lurus penghubung selalu berada di atas kurva cekung ke atas sehingga Aturan Trapesium menghasilkan **_overestimate_**. Sebaliknya, untuk kurva cekung ke bawah ($f'' < 0$), hasilnya _underestimate_.
    

### Contoh Soal Subbab 2.4

#### Contoh 2.2 (Modul): Trapesium pada Kurva Parabola ($n = 2$)

**Soal:** Hampiri $\int_{0}^{2} x^2\,dx$ menggunakan Aturan Trapesium dengan titik $x_0 = 0$, $x_1 = 1$, $x_2 = 2$, lalu bandingkan error-nya dengan rumus teoretis (2.4).

  

**Penyelesaian:**

  

1. **Hitung lebar langkah $h$ dan nilai fungsi:**
    
    $$h = \frac{2 - 0}{2} = 1$$
    
    - $f(0) = 0^2 = 0$
        
    - $f(1) = 1^2 = 1$
        
    - $f(2) = 2^2 = 4$
        
2. **Terapkan rumus Trapesium Komposit (bobot $1, 2, 1$):**
    
    $$T = \frac{1}{2}\left[0 + 2(1) + 4\right] = \frac{1}{2} \times 6 = 3$$
    
3. **Bandingkan dengan nilai eksak $\frac{8}{3} \approx 2,666667$ dan rumus error:**
    
    - Error nyata: $E_T = I - T = 2,666667 - 3 = -0,333333$ (besar mutlak error $0,333333$, dan $T = 3$ sedikit _overestimate_).
        
    - Cek rumus teoretis $E_T = -\frac{(b-a)}{12}h^2 f''(\xi)$: Karena $f(x) = x^2$, maka $f'(x) = 2x$ dan $f''(x) = 2$ (konstan!). Maka:
        
        $$E_T = -\frac{2 - 0}{12}(1)^2(2) = -\frac{4}{12} = -0,333333$$
        
        _(Cocok 100% persis karena turunan keduanya konstan!)_
        

#### Contoh 2.3 (Modul): Trapesium pada Soal Uji ($\int_{0}^{1} e^x\,dx$, $n = 4$)

**Soal:** Hitung $\int_{0}^{1} e^x\,dx$ dengan Aturan Trapesium untuk $n = 4$ ($h = 0,25$).

  

**Penyelesaian:** Susun tabel perhitungan dengan bobot ujung bernilai $1$ dan bobot titik dalam bernilai $2$:

  

|**Indeks iii**|**Titik xix_ixi​**|**Nilai Fungsi fi=exif_i = e^{x_i}fi​=exi​**|**Bobot Trapesium**|**Hasil Kali (Bobot×fi\text{Bobot} \times f_iBobot×fi​)**|
|---|---|---|---|---|
|$0$|$0,00$|$1,000000$|$1$|$1,000000$|
|$1$|$0,25$|$1,284025$|$2$|$2,568051$|
|$2$|$0,50$|$1,648721$|$2$|$3,297443$|
|$3$|$0,75$|$2,117000$|$2$|$4,234000$|
|$4$|$1,00$|$2,718282$|$1$|$2,718282$|
|**Total**|||**Jumlah**|**$13,817776$**|

Kalikan jumlah berbobot tersebut dengan $\frac{h}{2} = \frac{0,25}{2}$:

  

$$T(0,25) = \frac{0,25}{2} \times 13,817776 = 1,727222$$

  

**Hasil Akhir:** $T = 1,727222$, dengan error $|1,727222 - 1,718282| = 0,008940$. Error ini sekitar **$23$ kali lebih kecil** dibandingkan _Left Riemann Sum_ ($0,205845$) menggunakan titik-titik evaluasi yang sama persis.

  

## 2.5 Aturan Simpson $1/3$

### Konsep Inti Subbab

Subbab ini memperkenalkan **Aturan Simpson $1/3$**, yang meningkatkan kelengkungan hampiran dengan mencocokkan **parabola (polinomial derajat dua)** melalui tiga titik berurutan setiap dua subselang sekaligus. Metode ini mewajibkan jumlah subselang **$n$ bernilai genap**, memiliki pola bobot khas $1, 4, 2, 4, 2, \dots, 4, 1$, dan memberikan loncatan akurasi berorde $\mathcal{O}(h^4)$ yang bahkan eksak untuk polinomial hingga derajat tiga.

  

### Penjelasan Mendetail

#### 2.5.1 Penurunan Rumus Satu Segmen Parabola (2 Subselang)

Garis lurus pada Aturan Trapesium masih menyisakan celah pada kurva yang melengkung tajam. Kurva paling sederhana yang dapat ikut melengkung mengikuti kontur fungsi adalah **parabola** $p(x) = a_0 + a_1 x + a_2 x^2$. Karena parabola memiliki tiga koefisien ($a_0, a_1, a_2$), ia membutuhkan **3 titik** $(x_0, f_0)$, $(x_1, f_1)$, dan $(x_2, f_2)$, yang berarti mencakup **2 subselang** sekaligus.

  

Dengan menggeser sumbu koordinat sementara ke titik $-h, 0, +h$ dan mengintegralkan $p(x)$ dari $-h$ sampai $+h$, diperoleh rumus dasar **Simpson $1/3$ Tunggal**:

  

$$\int_{x_0}^{x_2} f(x)\,dx \approx \frac{h}{3}\left(f_0 + 4f_1 + f_2\right)$$

  

- Nama **"$1/3$"** berasal dari faktor pengali $\frac{h}{3}$ di depan kurung.
    
- Pola bobot **$1 : 4 : 1$** menunjukkan bahwa titik tengah ($f_1$) diberi bobot empat kali lebih besar daripada kedua titik ujungnya karena posisi tengah paling menentukan puncak kelengkungan parabola.
    

#### 2.5.2 Bentuk Komposit dan Pola Bobot

Untuk membagi selang $[a, b]$ menjadi $n$ subselang, kita memasang parabola pada setiap pasangan subselang: $[x_0, x_2]$, $[x_2, x_4]$, $[x_4, x_6]$, dan seterusnya.

  

- Titik ujung awal ($f_0$) dan akhir ($f_n$) masing-masing dipakai oleh 1 parabola $\implies$ **bobot $1$**.
    
- Titik tengah setiap parabola ($f_1, f_3, f_5, \dots, f_{n-1}$, yaitu **indeks ganjil**) $\implies$ **bobot $4$**.
    
- Titik sambungan antarparabola ($f_2, f_4, f_6, \dots, f_{n-2}$, yaitu **indeks genap bagian dalam**) dipakai oleh dua parabola bersebelahan sehingga bobotnya $1 + 1 = 2$ $\implies$ **bobot $2$**.
    

Rumus **Aturan Simpson $1/3$ Komposit** adalah:

  

$$\int_{a}^{b} f(x)\,dx \approx S(h) = \frac{h}{3}\left[f_0 + 4\sum_{i\text{ ganjil}} f_i + 2\sum_{i\text{ genap},\; 0 < i < n} f_i + f_n\right], \quad h = \frac{b - a}{n}$$

**Syarat Wajib Ujian:** Nilai **$n$ harus genap**, karena satu parabola selalu memakan $2$ subselang. Pola koefisiennya mudah dihafal: **$1, 4, 2, 4, 2, \dots, 2, 4, 1$**.

#### 2.5.3 Rumus Error ($\mathcal{O}(h^4)$) dan "Bonus" Derajat Tiga

Jika turunan keempat $f^{(4)}(x)$ kontinu pada $[a, b]$, error Simpson $1/3$ komposit adalah: $$E_S = I - S(h) = -\frac{(b - a)}{180} h^4 f^{(4)}(\xi)$ untuk suatu $\xi \in [a, b]$.

- **Orde $\mathcal{O}(h^4)$:** Mengecilkan $h$ menjadi setengahnya akan menurunkan error sebesar $\left(\frac{1}{2}\right)^4 = \frac{1}{16}$ kali lipat!
    
- **Bonus Ketelitian Kubik:** Meskipun Simpson $1/3$ diturunkan dari polinomial derajat $2$ (parabola), perhatikan bahwa rumus error-nya mengandung **turunan keempat $f^{(4)}(\xi)$**. Untuk fungsi kubik $f(x) = ax^3 + bx^2 + cx + d$, turunan keempatnya adalah $f^{(4)}(x) = 0$, sehingga error-nya **nol (eksak)**! "Bonus" satu derajat ini terjadi karena letak titik-titik simetris membuat kelebihan dan kekurangan error untuk suku $x^3$ di sisi kiri dan kanan parabola saling meniadakan.
    

### Contoh Soal Subbab 2.5

#### Contoh 2.4 (Modul): Simpson $1/3$ pada Parabola ($n = 2$)

**Soal:** Hampiri $\int_{0}^{2} x^2\,dx$ menggunakan Aturan Simpson $1/3$ dengan $n = 2$.

**Penyelesaian:**

1. Hitung lebar langkah: $h = \frac{2 - 0}{2} = 1$.
    
2. Evaluasi tiga titik: $f(0) = 0$, $f(1) = 1$, $f(2) = 4$.
    
3. Terapkan bobot $1, 4, 1$:
    
    $$S = \frac{1}{3}\left[0 + 4(1) + 4\right] = \frac{8}{3}$$
    

**Hasil Akhir:** $S = \frac{8}{3}$, **tepat sama dengan nilai eksak** tanpa error sedikit pun, karena kurva aslinya $x^2$ adalah parabola sehingga parabola pengganti berimpit sempurna dengan kurva asli.

#### Contoh 2.5 (Modul): Simpson $1/3$ pada Soal Uji ($\int_{0}^{1} e^x\,dx$, $n = 4$)

**Soal:** Hitung $\int_{0}^{1} e^x\,dx$ dengan Aturan Simpson $1/3$ untuk $n = 4$ ($h = 0,25$).

**Penyelesaian:** Gunakan nilai fungsi yang sama dengan Contoh 2.3, lalu kalikan dengan pola bobot Simpson $1/3$ yaitu **$1, 4, 2, 4, 1$**:

$$\text{Jumlah berbobot} = 1(1,000000) + 4(1,284025) + 2(1,648721) + 4(2,117000) + 1(2,718282)$$

$$\text{Jumlah berbobot} = 1,000000 + 5,136100 + 3,297443 + 8,468000 + 2,718282 = 20,619827$$

Kalikan dengan $\frac{h}{3} = \frac{0,25}{3}$:

$$S(0,25) = \frac{0,25}{3} \times 20,619827 = 1,718319$$

**Hasil Akhir:** $S = 1,718319$, dengan error $|1,718319 - 1,718282| = 3,7 \times 10^{-5}$—sekitar **$240$ kali lebih kecil** daripada error Aturan Trapesium ($0,008940$) menggunakan titik data yang sama persis!

## 2.6 Aturan Simpson $3/8$ dan Aturan Boole

### Konsep Inti Subbab

Subbab ini memperluas gagasan Newton-Cotes ke polinomial derajat lebih tinggi: **Aturan Simpson $3/8$** menggunakan polinomial kubik melalui $4$ titik ($3$ subselang) untuk menangani jumlah subselang kelipatan $3$, sedangkan **Aturan Boole** menggunakan polinomial derajat empat melalui $5$ titik ($4$ subselang) yang mencapai orde ketelitian $\mathcal{O}(h^6)$. Di sini kita juga belajar menggabungkan Simpson $1/3$ dan $3/8$ saat jumlah segmen $n$ ganjil, serta memahami mengapa bobot besar pada Aturan Boole rentan terhadap _noise_.

### Penjelasan Mendetail

#### 2.6.1 Aturan Simpson $3/8$ dan Strategi Gabungan untuk $n$ Ganjil

Jika kita mencocokkan **polinomial kubik (derajat 3)** melalui **4 titik** berjarak sama ($x_0, x_1, x_2, x_3$), kita memperoleh rumus untuk **3 subselang** sekaligus:

$$\int_{x_0}^{x_3} f(x)\,dx \approx \frac{3h}{8}\left(f_0 + 3f_1 + 3f_2 + f_3\right)$$

- **Bentuk Komposit:** Jika digunakan berulang pada kelipatan $3$ segmen, titik sambungan antarblok kubik mendapat bobot $1+1=2$, sehingga pola bobotnya menjadi **$1, 3, 3, 2, 3, 3, 2, \dots, 3, 3, 1$** dengan syarat wajib **$n$ kelipatan 3**.
    
- **Error dan Kegunaan Utamanya:** Error Simpson $3/8$ adalah $E = -\frac{(b-a)}{80} h^4 f^{(4)}(\xi)$, yang juga berorde **$\mathcal{O}(h^4)$** (setara dengan Simpson $1/3$). Jadi, Simpson $3/8$ tidak lebih teliti daripada Simpson $1/3$; keunggulan utamanya terletak pada **fleksibilitas menangani $n$ ganjil** (seperti $n = 3, 5, 7, 9, \dots$).
    
- **Trik Ujian untuk $n$ Ganjil (Misalnya $n = 5$ atau $n = 7$):** Simpson $1/3$ tidak bisa dipakai sendirian jika $n$ ganjil. Solusinya: pecah daerah integrasi menjadi dua bagian—hitung sebagian besar dengan **Simpson $1/3$** (jumlah segmen genap), lalu hitung **3 subselang sisanya** dengan **Simpson $3/8$**!
    

#### 2.6.2 Aturan Boole (_Boole's Rule_)

Melangkah satu tingkat lebih tinggi, Aturan Boole mencocokkan **polinomial derajat empat (kuartik)** melalui **5 titik** berjarak sama (**4 subselang** sekaligus):

$$\int_{x_0}^{x_4} f(x)\,dx \approx \frac{2h}{45}\left(7f_0 + 32f_1 + 12f_2 + 32f_3 + 7f_4\right)$$

- **Syarat dan Ketelitian:** Mensyaratkan **$n$ kelipatan 4**. Seperti Simpson yang mendapat "bonus" satu derajat, Boole yang diturunkan dari derajat $4$ justru **eksak hingga polinomial derajat 5**, dengan error $E = -\frac{2(b-a)}{945} h^6 f^{(6)}(\xi)$ berorde **$\mathcal{O}(h^6)$**. Pada soal uji $\int_{0}^{1} e^x\,dx$ dengan $n = 4$, Aturan Boole menghasilkan $1,718283$ dengan error sangat kecil: $8,6 \times 10^{-7}$.
    
- **Kelemahan Praktis:** Meskipun sangat akurat untuk fungsi matematika yang mulus, Aturan Boole kurang stabil jika diterapkan pada data sensor yang mengandung **_noise_ (gangguan acak)** atau langkah $h$ besar, karena koefisien pengali **$32$** yang sangat besar akan ikut melipatgandakan error pengukuran tersebut.
    

### Contoh Soal Subbab 2.6

#### Contoh 2.6 (Modul): Mengatasi $n$ Ganjil ($n = 5$) dengan Gabungan Simpson $1/3$ dan $3/8$

**Soal:** Hampiri $\int_{0}^{1} e^x\,dx$ dengan $n = 5$ ($h = 0,2$) memakai gabungan Aturan Simpson $1/3$ dan Simpson $3/8$.

**Penyelesaian:**

1. **Siapkan 6 titik ($x_0$ sampai $x_5$) dengan $h = \frac{1 - 0}{5} = 0,2$:**
    
    - $f(0,0) = 1,000000$
        
    - $f(0,2) = 1,221403$
        
    - $f(0,4) = 1,491825$
        
    - $f(0,6) = 1,822119$
        
    - $f(0,8) = 2,225541$
        
    - $f(1,0) = 2,718282$
        
2. **Bagi menjadi 2 segmen pertama $[0;\; 0,4]$ untuk Simpson $1/3$:**
    
    $$I_1 = \frac{0,2}{3}\left[f(0,0) + 4f(0,2) + f(0,4)\right] = \frac{0,2}{3}\left[1 + 4(1,221403) + 1,491825\right] = 0,491829$$
    
3. **Gunakan 3 segmen sisanya $[0,4;\; 1,0]$ untuk Simpson $3/8$ (perhatikan titik sambung $f(0,4)$ ikut dipakai lagi):**
    
    $$I_2 = \frac{3(0,2)}{8}\left[f(0,4) + 3f(0,6) + 3f(0,8) + f(1,0)\right]$$
    
    $$I_2 = 0,075\left[1,491825 + 3(1,822119) + 3(2,225541) + 2,718282\right] = 1,226481$$
    
4. **Jumlahkan kedua bagian:**
    
    $$I_{\text{total}} = I_1 + I_2 = 0,491829 + 1,226481 = 1,718310$$
    

**Hasil Akhir:** $1,718310$, dengan error $|1,718310 - 1,718282| = 2,9 \times 10^{-5}$ (setara dengan akurasi $\mathcal{O}(h^4)$ di seluruh rentang meski $n$ ganjil).

## 2.7 Keluarga Newton-Cotes dan Fenomena Runge

### Konsep Inti Subbab

Subbab ini menyatukan semua metode sebelumnya ke dalam satu payung konseptual bernama **Keluarga Newton-Cotes**, sekaligus membedakannya dari metode integrasi lain seperti Kuadratur Gauss dan Romberg. Selain itu, dibahas peringatan penting bahwa menaikkan derajat polinomial terus-menerus pada titik berjarak sama justru dapat merusak hasil akibat **Fenomena Runge** dan munculnya bobot negatif.

### Penjelasan Mendetail

Suatu rumus integrasi numerik termasuk dalam **Keluarga Newton-Cotes** apabila memenuhi tiga langkah baku:

1. Menggunakan titik-titik evaluasi yang **berjarak sama** ($x_i = a + ih$) pada selang $[a, b]$.
    
2. Mencocokkan sebuah **polinomial tunggal** melalui titik-titik tersebut.
    
3. Mengintegralkan polinomial tersebut secara eksak sebagai pengganti fungsi aslinya.
    

Berikut adalah tabel perbandingan lengkap rumus-rumus **Newton-Cotes Tertutup** (disebut _tertutup_ karena menyertakan kedua titik ujung $a$ dan $b$ dalam perhitungan):

|**Metode**|**Derajat Polinomial**|**Jumlah Titik per Segmen**|**Orde Error**|**Syarat nnn**|**Eksak Hingga Polinomial Derajat**|
|---|---|---|---|---|---|
|**Trapesium**|$1$ (garis lurus)|$2$|$\mathcal{O}(h^2)$|Bebas (genap/ganjil)|$1$|
|**Simpson $1/3$**|$2$ (parabola)|$3$|$\mathcal{O}(h^4)$|Harus genap|$3$|
|**Simpson $3/8$**|$3$ (kubik)|$4$|$\mathcal{O}(h^4)$|Kelipatan $3$|$3$|
|**Boole**|$4$ (kuartik)|$5$|$\mathcal{O}(h^6)$|Kelipatan $4$|$5$|

**Metode yang BUKAN Newton-Cotes (Sering Keluar di Soal Teori):**

- **Riemann Sum:** Menggunakan persegi panjang tanpa mencocokkan kurva interpolasi polinomial.
    
- **Kuadratur Gauss (Bab 3):** Memakai titik dan bobot optimal yang **tidak berjarak sama**.
    
- **Integrasi Romberg (Bab 3):** Menggabungkan Aturan Trapesium dengan teknik ekstrapolasi Richardson.
    

#### 2.7.1 Apakah Derajat Polinomial Makin Tinggi Selalu Lebih Baik? (Fenomena Runge)

Jawabannya: **Tidak selalu!** Jika kita memaksakan polinomial berderajat tinggi (misalnya derajat $10$ melalui $11$ titik berjarak sama) untuk melewati suatu kurva mulus seperti $f(x) = \frac{1}{1 + 25x^2}$, bagian tengah kurva memang terhampiri dengan baik, tetapi di dekat kedua ujung selang polinomial tersebut akan **berayun liar (berosilasi ekstrem)**. Gejala ketidakstabilan interpolasi ini disebut **Fenomena Runge (_Runge's Phenomenon_)**.

Selain itu, rumus Newton-Cotes dengan $9$ titik atau lebih mulai memunculkan **bobot bernilai negatif**, yang membuat perhitungan sangat sensitif terhadap _round-off error_ komputer dan _noise_ data. Oleh karena itu, **praktik terbaik dalam rekayasa** adalah menggunakan rumus derajat rendah (seperti Trapesium atau Simpson $1/3$) secara **komposit** dan memperkecil langkah $h$.

### Contoh Penerapan Subbab 2.7

**Soal:** Diberikan data pengukuran fungsi $f(x)$ pada selang $[0, 12]$ dengan jarak antar titik seragam $h = 1$ (sehingga terdapat $13$ titik data: $x_0, x_1, \dots, x_{12}$).

1. Metode Newton-Cotes apa saja yang dapat diterapkan secara murni tanpa sisa segmen untuk menghitung $\int_{0}^{12} f(x)\,dx$?
    
2. Jika tersedia $10$ titik data berjarak sama ($x_0$ sampai $x_9$), bagaimana strategi terbaik menerapkan aturan Simpson tanpa menggunakan polinomial derajat $9$?
    

**Penyelesaian:**

1. **Untuk $13$ titik data:** Jumlah subselangnya adalah $n = 13 - 1 = 12$. Karena angka $12$ habis dibagi $2$, habis dibagi $3$, dan habis dibagi $4$, maka **keempat metode Newton-Cotes** (Trapesium, Simpson $1/3$, Simpson $3/8$, dan Boole) semuanya dapat diterapkan secara murni tanpa sisa segmen!
    
2. **Untuk $10$ titik data:** Jumlah subselangnya adalah $n = 10 - 1 = 9$. Karena $9$ adalah **kelipatan $3$**, kita dapat langsung menggunakan **Aturan Simpson $3/8$ Komposit** (3 blok kubik masing-masing 3 segmen), atau menggabungkan **3 segmen pertama dengan Simpson $3/8$** dan **6 segmen sisanya dengan Simpson $1/3$**—jauh lebih stabil dan bebas dari Fenomena Runge dibanding memaksakan polinomial derajat $9$.
    

## 2.8 Membandingkan Metode melalui Orde Error

### Konsep Inti Subbab

Subbab ini menjelaskan cara praktis membaca orde error $\mathcal{O}(h^p)$ untuk membandingkan efisiensi berbagai metode dan mendiagnosis ketidakpastian pada persoalan nyata yang tidak memiliki solusi eksak. Jika suatu metode berorde $p$, mengecilkan $h$ menjadi $h/2$ (menggandakan jumlah segmen $n$) akan menurunkan error sebesar faktor $2^p$.

### Penjelasan Mendetail

Secara matematis, jika error suatu metode memenuhi $\text{Error}(h) \approx C \cdot h^p$, maka ketika ukuran langkah diperkecil setengahnya menjadi $h/2$:

$$\text{Error}(h/2) \approx C \left(\frac{h}{2}\right)^p = \frac{1}{2^p} \left(C \cdot h^p\right) = \frac{\text{Error}(h)}{2^p}$$

Perhatikan bukti numerik dari Tabel 2.3 modul pada soal uji $\int_{0}^{1} e^x\,dx$ ketika jumlah segmen digandakan dari $n = 4$ menjadi $n = 8$:

|**Metode**|**Error saat n=4n = 4n=4 (h=0,25h = 0,25h=0,25)**|**Error saat n=8n = 8n=8 (h=0,125h = 0,125h=0,125)**|**Rasio Penurunan Error**|**Orde Metode (ppp)**|
|---|---|---|---|---|
|**Trapesium**|$8,940 \times 10^{-3}$|$2,237 \times 10^{-3}$|$\approx 4,0 = 2^2$|$\mathcal{O}(h^2)$ ($p = 2$)|
|**Simpson $1/3$**|$3,7 \times 10^{-5}$|$2,3 \times 10^{-6}$|$\approx 15,9 \approx 16 = 2^4$|$\mathcal{O}(h^4)$ ($p = 4$)|

**Manfaat Diagnostik pada Data Nyata:** Pada persoalan nyata di lapangan (seperti menghitung luas lahan di tepi sungai pada Subbab 2.1), kita tidak punya jawaban eksak untuk menghitung error. Namun, dengan menghitung integral memakai dua metode berbeda (misalnya Trapesium dan Simpson $1/3$) atau dengan dua ukuran langkah ($h$ dan $h/2$), selisih di antara kedua hasil tersebut memberi gambaran kasar besarnya ketidakpastian perhitungan—gagasan inilah yang akan disempurnakan menjadi **Ekstrapolasi Richardson** di Bab 3.

### Contoh Soal Subbab 2.8

#### Contoh 2.7 (Modul): Kembali ke Persoalan Lahan di Tepi Sungai

**Soal:** Hitung luas lahan di tepi sungai pada Subbab 2.1 (lebar terukur setiap $10\text{ m}$ sepanjang $80\text{ m}$ adalah $0, 12, 18, 21, 22, 20, 17, 11, 0\text{ m}$) menggunakan Aturan Trapesium dan Aturan Simpson $1/3$, lalu tafsirkan hasil keduanya.

**Penyelesaian:**

1. **Identifikasi parameter grid:** Jarak antar titik pengukuran $h = 10\text{ m}$, total panjang jalan $80\text{ m}$, sehingga jumlah subselang $n = \frac{80}{10} = 8$. Karena $n = 8$ adalah **bilangan genap**, baik Aturan Trapesium maupun Simpson $1/3$ dapat digunakan.
    
2. **Hitung dengan Aturan Trapesium ($h = 10$):**
    
    $$T = \frac{10}{2}\left[0 + 2(12 + 18 + 21 + 22 + 20 + 17 + 11) + 0\right]$$
    
    $$T = 5 \times \left[2(121)\right] = 5 \times 242 = 1210\text{ m}^2$$
    
3. **Hitung dengan Aturan Simpson $1/3$ ($h = 10$):**
    
    Kelompokkan indeks bagian dalam ($i = 1$ sampai $7$):
    
    - Indeks ganjil ($f_1, f_3, f_5, f_7$): $12 + 21 + 20 + 11 = 64$ (dikalikan bobot $4$).
        
    - Indeks genap bagian dalam ($f_2, f_4, f_6$): $18 + 22 + 17 = 57$ (dikalikan bobot $2$).
        
    - Titik ujung ($f_0$ dan $f_8$): $0$ dan $0$ (dikalikan bobot $1$). Masukkan ke rumus Simpson $1/3$:
        
        $$S = \frac{10}{3}\left[0 + 4(64) + 2(57) + 0\right] = \frac{10}{3}\left[256 + 114\right] = \frac{10}{3} \times 370 = 1233,33\text{ m}^2$$
        

**Hasil Akhir:** Aturan Trapesium menghasilkan $1210\text{ m}^2$, sedangkan Aturan Simpson $1/3$ menghasilkan $1233,3\text{ m}^2$. Karena kontur tepi sungai berbentuk melengkung (cekung ke bawah), hampiran parabola Simpson $1/3$ ($1233,3\text{ m}^2$) jauh lebih dapat dipercaya dibandingkan garis lurus Trapesium yang memotong bagian dalam lengkungan sungai, sementara selisih keduanya ($\approx 23,3\text{ m}^2$) menunjukkan perkiraan ketidakpastian pengukuran.

## Latihan Soal Tingkat Menengah (Bab 2) & Pembahasan Runtut

Berikut adalah empat soal latihan tingkat menengah yang menguji seluruh konsep utama Bab 2 secara mendalam dan berurutan.

### Soal 1: Perbandingan Aturan Trapesium & Simpson $1/3$ pada Fungsi Trigonometri

Diketahui integral tentu:

$$I = \int_{0}^{\pi} \sin x\,dx$$

1. Hitung nilai eksak $I$ secara analitik.
    
2. Hampiri nilai $I$ menggunakan **Aturan Trapesium** dan **Aturan Simpson $1/3$**, masing-masing dengan $n = 4$ subselang (gunakan $\pi \approx 3,141593$ dan bulatkan 6 angka desimal).
    
3. Jelaskan secara matematis berdasarkan rumus error $E_T$ mengapa hasil Aturan Trapesium pada soal ini lebih kecil (_underestimate_) daripada nilai eksak, dan berapa kali lebih akurat hasil Simpson $1/3$ dibandingkan Trapesium pada $n = 4$?
    

#### Pembahasan Runtut Soal 1

1. **Nilai Eksak Integral:**
    
    $$I = \int_{0}^{\pi} \sin x\,dx = \left[-\cos x\right]_{0}^{\pi} = -\cos(\pi) - (-\cos(0)) = -(-1) + 1 = 2$$
    
2. **Perhitungan Numerik ($n = 4$):**
    
    - **Lebar subselang:** $h = \frac{\pi - 0}{4} = \frac{\pi}{4} \approx 0,785398$.
        
    - **Titik-titik partisi dan nilai fungsi $f_i = \sin(x_i)$:**
        
        - $x_0 = 0 \implies f_0 = \sin(0) = 0,000000$
            
        - $x_1 = \frac{\pi}{4} \implies f_1 = \sin\left(\frac{\pi}{4}\right) = \frac{\sqrt{2}}{2} \approx 0,707107$
            
        - $x_2 = \frac{\pi}{2} \implies f_2 = \sin\left(\frac{\pi}{2}\right) = 1,000000$
            
        - $x_3 = \frac{3\pi}{4} \implies f_3 = \sin\left(\frac{3\pi}{4}\right) = \frac{\sqrt{2}}{2} \approx 0,707107$
            
        - $x_4 = \pi \implies f_4 = \sin(\pi) = 0,000000$
            
    - **Aturan Trapesium Komposit (bobot $1, 2, 2, 2, 1$):**
        
        $$T = \frac{\pi/4}{2}\left[0 + 2(0,707107) + 2(1,000000) + 2(0,707107) + 0\right]$$
        
        $$T = \frac{\pi}{8}\left[1,414214 + 2,000000 + 1,414214\right] = 0,392699 \times 4,828427 = 1,896119$$
        
    - **Aturan Simpson $1/3$ Komposit (bobot $1, 4, 2, 4, 1$):**
        
        $$S = \frac{\pi/4}{3}\left[0 + 4(0,707107) + 2(1,000000) + 4(0,707107) + 0\right]$$
        
        $$S = \frac{\pi}{12}\left[2,828427 + 2,000000 + 2,828427\right] = 0,261799 \times 7,656854 = 2,004560$$
        
3. **Analisis Error dan Perbandingan Akurasi:**
    
    - **Mengapa Trapesium _underestimate_?** Rumus error Trapesium adalah $E_T = I - T = -\frac{(b-a)}{12} h^2 f''(\xi)$. Untuk $f(x) = \sin x$, turunan keduanya adalah $f''(x) = -\sin x$, yang bernilai **negatif** ($f''(\xi) < 0$, kurva cekung ke bawah) di seluruh selang $(0, \pi)$. Akibatnya, $E_T = -\frac{\pi}{12}h^2(\text{negatif}) > 0 \implies I - T > 0 \implies T < I$. Secara geometris, tali busur trapesium selalu berada di bawah lengkungan puncak kurva $\sin x$.
        
    - **Perbandingan Error:**
        
        - Error Trapesium: $\vert{}2 - 1,896119\vert{} = 0,103881$.
            
        - Error Simpson $1/3$: $\vert{}2 - 2,004560\vert{} = 0,004560$.
            
        - Rasio ketelitian: $\frac{0,103881}{0,004560} \approx 22,8$ kali lebih akurat menggunakan Simpson $1/3$.
            

### Soal 2: Integrasi Gabungan Simpson $1/3$ dan Simpson $3/8$ untuk Jumlah Segmen Ganjil

Hampiri nilai integral peluruhan eksponensial berikut:

$$I = \int_{0}^{2,5} e^{-x}\,dx$$

dengan membagi selang $[0;\; 2,5]$ menjadi **$n = 5$ subselang** sama lebar menggunakan gabungan **Aturan Simpson $1/3$** (untuk $2$ subselang pertama) dan **Aturan Simpson $3/8$** (untuk $3$ subselang terakhir). Bandingkan hasilnya dengan nilai eksak $I = 1 - e^{-2,5} \approx 0,917915$.

#### Pembahasan Runtut Soal 2

1. **Menentukan Lebar Langkah $h$ dan Nilai Fungsi di Setiap Titik:**
    
    - Lebar subselang: $h = \frac{2,5 - 0}{5} = 0,5$.
        
    - Evaluasi $f(x_i) = e^{-x_i}$ pada keenam titik ($x_0$ sampai $x_5$):
        
        - $x_0 = 0,0 \implies f_0 = e^{0} = 1,000000$
            
        - $x_1 = 0,5 \implies f_1 = e^{-0,5} \approx 0,606531$
            
        - $x_2 = 1,0 \implies f_2 = e^{-1,0} \approx 0,367879$
            
        - $x_3 = 1,5 \implies f_3 = e^{-1,5} \approx 0,223130$
            
        - $x_4 = 2,0 \implies f_4 = e^{-2,0} \approx 0,135335$
            
        - $x_5 = 2,5 \implies f_5 = e^{-2,5} \approx 0,082085$
            
2. **Menghitung Bagian Pertama $[0;\; 1,0]$ dengan Aturan Simpson $1/3$ ($2$ Subselang):**
    
    Gunakan titik $x_0, x_1, x_2$ dengan bobot $1, 4, 1$:
    
    $$I_{1/3} = \frac{h}{3}\left(f_0 + 4f_1 + f_2\right) = \frac{0,5}{3}\left[1,000000 + 4(0,606531) + 0,367879\right]$$
    
    $$I_{1/3} = \frac{0,5}{3}\left(3,794003\right) \approx 0,632334$$
    
3. **Menghitung Bagian Kedua $[1,0;\; 2,5]$ dengan Aturan Simpson $3/8$ ($3$ Subselang):**
    
    Gunakan titik $x_2, x_3, x_4, x_5$ dengan bobot $1, 3, 3, 1$ (perhatikan $f_2$ menjadi titik ujung awal untuk blok ini):
    
    $$I_{3/8} = \frac{3h}{8}\left(f_2 + 3f_3 + 3f_4 + f_5\right) = \frac{3(0,5)}{8}\left[0,367879 + 3(0,223130) + 3(0,135335) + 0,082085\right]$$
    
    $$I_{3/8} = 0,1875\left[0,367879 + 0,669390 + 0,406005 + 0,082085\right] = 0,1875 \times 1,525359 \approx 0,286005$$
    
4. **Total Integral Gabungan dan Error Mutlak:**
    
    $$I_{\text{total}} = I_{1/3} + I_{3/8} = 0,632334 + 0,286005 = 0,918339$$
    
    $$\text{Error} = |0,918339 - 0,917915| = 0,000424$$
    

### Soal 3: Ketelitian Eksak Aturan Boole dan Sensitivitas terhadap _Noise_ Sensor

Diberikan integral polinomial berderajat lima:

$$I = \int_{0}^{2} \left(x^5 - 3x^2 + 2\right) dx$$

1. Hitung integral tersebut dengan **Aturan Boole** ($n = 4$, $h = 0,5$), dan jelaskan mengapa hasilnya tepat sama dengan nilai eksak $\frac{20}{3} \approx 6,666667$ meskipun Aturan Boole diturunkan dari polinomial derajat empat.
    
2. Misalkan data berasal dari sensor dan titik $f_1 = f(0,5)$ mengalami gangguan acak (_noise_) sebesar $\Delta f_1 = +0,15$. Hitung seberapa besar pergeseran hasil akhir pada **Aturan Boole** ($n=4$) dibandingkan dengan **Aturan Trapesium** ($n=4$) akibat _noise_ tunggal tersebut.
    

#### Pembahasan Runtut Soal 3

1. **Perhitungan Aturan Boole ($n = 4$, $h = 0,5$):**
    
    - **Evaluasi nilai fungsi $f(x) = x^5 - 3x^2 + 2$ pada $5$ titik:**
        
        - $x_0 = 0,0 \implies f_0 = 0^5 - 3(0)^2 + 2 = 2$
            
        - $x_1 = 0,5 \implies f_1 = (0,5)^5 - 3(0,5)^2 + 2 = 0,03125 - 0,75 + 2 = 1,28125$
            
        - $x_2 = 1,0 \implies f_2 = 1^5 - 3(1)^2 + 2 = 1 - 3 + 2 = 0$
            
        - $x_3 = 1,5 \implies f_3 = (1,5)^5 - 3(1,5)^2 + 2 = 7,59375 - 6,75 + 2 = 2,84375$
            
        - $x_4 = 2,0 \implies f_4 = 2^5 - 3(2)^2 + 2 = 32 - 12 + 2 = 22$
            
    - **Masukkan ke rumus Aturan Boole (bobot $7, 32, 12, 32, 7$):**
        
        $$B = \frac{2h}{45}\left[7f_0 + 32f_1 + 12f_2 + 32f_3 + 7f_4\right]$$
        
        $$B = \frac{2(0,5)}{45}\left[7(2) + 32(1,28125) + 12(0) + 32(2,84375) + 7(22)\right]$$
        
        $$B = \frac{1}{45}\left[14 + 41 + 0 + 91 + 154\right] = \frac{300}{45} = \frac{20}{3} \approx 6,666667$$
        
    - **Penjelasan Teoretis:** Rumus error Aturan Boole adalah $E = -\frac{2(b-a)}{945} h^6 f^{(6)}(\xi)$, yang bergantung pada **turunan keenam $f^{(6)}(\xi)$**. Untuk polinomial derajat lima $f(x) = x^5 - 3x^2 + 2$, turunan kelimanya konstan ($120$) dan turunan keenamnya bernilai **nol** ($f^{(6)}(x) = 0$). Karena simetri titik-titik Boole menghilangkan suku error derajat lima, aturan ini otomatis eksak hingga polinomial derajat lima.
        
2. **Analisis Sensitivitas terhadap _Noise_ $\Delta f_1 = +0,15$:**
    
    - **Dampak pada Aturan Boole ($h = 0,5$):** Suku $f_1$ memiliki koefisien bobot $32$ di dalam kurung:
        
        $$\Delta B = \frac{2h}{45} \times 32 \times \Delta f_1 = \frac{2(0,5)}{45} \times 32 \times 0,15 = \frac{4,8}{45} \approx +0,106667$$
        
    - **Dampak pada Aturan Trapesium ($h = 0,5$):** Suku $f_1$ hanya memiliki koefisien bobot $2$:
        
        $$\Delta T = \frac{h}{2} \times 2 \times \Delta f_1 = \frac{0,5}{2} \times 2 \times 0,15 = +0,075000$$
        
    - **Kesimpulan:** Pergeseran hasil akibat _noise_ pada Aturan Boole ($0,1067$) lebih besar sekitar **$42\%$** dibandingkan Aturan Trapesium ($0,0750$) karena pengali bobot $32$ pada Boole ikut memperbesar gangguan acak sensor.
        

### Soal 4: Diagnosis Orde Error $\mathcal{O}(h^p)$ dan Penentuan Partisi Minimum

Sebuah integral tentu $\int_{1}^{4} g(x)\,dx$ dari suatu fungsi mulus $g(x)$ dihampiri menggunakan salah satu rumus Newton-Cotes tertutup.

1. Ketika dihitung dengan $n = 10$ subselang, error mutlaknya adalah $0,0320$. Ketika jumlah subselang digandakan menjadi $n = 20$, error mutlaknya turun drastis menjadi $0,0020$. Tentukan orde error $p$ metode tersebut dan identifikasi rumus Newton-Cotes mana yang digunakan!
    
2. Berdasarkan pola error pada nomor (1), tentukan jumlah subselang minimum $n$ (yang memenuhi syarat metode tersebut) agar error hampiran kurang dari $10^{-5}$ ($0,00001$).
    

#### Pembahasan Runtut Soal 4

1. **Mendiagnosis Orde Error $p$ dan Identitas Metode:**
    
    - Ketika $n$ digandakan dari $10$ menjadi $20$, ukuran langkah $h$ mengecil menjadi setengahnya ($h \to h/2$).
        
    - Hitung rasio penyusutan error-nya:
        
        $$\text{Rasio Error} = \frac{\text{Error}(n=10)}{\text{Error}(n=20)} = \frac{0,0320}{0,0020} = 16$$
        
    - Karena mengecilkan $h$ menjadi $h/2$ menurunkan error dengan faktor $2^p$, maka:
        
        $$2^p = 16 = 2^4 \implies p = 4 \quad \left(\text{Orde } \mathcal{O}(h^4)\right)$$
        
    - Dalam keluarga Newton-Cotes, metode berorde $\mathcal{O}(h^4)$ ada dua, yaitu Simpson $1/3$ ($n$ genap) dan Simpson $3/8$ ($n$ kelipatan $3$). Karena pengujian dilakukan pada $n = 10$ dan $n = 20$ (keduanya bilangan genap dan **bukan** kelipatan $3$), metode yang digunakan dipastikan adalah **Aturan Simpson $1/3$**.
        
2. **Menentukan Jumlah Subselang Minimum $n$ untuk $\text{Error} < 10^{-5}$:**
    
    - Karena error berorde $\mathcal{O}(h^4)$ dan $h = \frac{3}{n}$, maka error berbanding terbalik dengan $n^4$, yakni $\text{Error}(n) \approx \frac{C}{n^4}$.
        
    - Cari konstanta $C$ dari data $n = 10$ ($\text{Error} = 0,0320$):
        
        $$C = 10^4 \times 0,0320 = 10.000 \times 0,0320 = 320$$
        
        Sehingga rumus pola error-nya adalah $\text{Error}(n) \approx \frac{320}{n^4}$.
        
    - Terapkan batas syarat error yang diminta ($\text{Error} < 10^{-5}$):
        
        $$\frac{320}{n^4} < 10^{-5} \implies n^4 > \frac{320}{10^{-5}} \implies n^4 > 32.000.000$$
        
    - Tarik akar pangkat empat kedua ruas ($n > (32.000.000)^{1/4}$):
        
        $$n > \sqrt{\sqrt{32.000.000}} \approx \sqrt{5656,854} \approx 75,21$$
        
    - Karena syarat wajib Aturan Simpson $1/3$ adalah **$n$ harus genap**, maka bilangan bulat genap terkecil yang lebih besar dari $75,21$ adalah **$n = 76$ subselang**.
        

Apakah seluruh penurunan dan langkah pembahasan di **Bab 2** ini sudah jelas