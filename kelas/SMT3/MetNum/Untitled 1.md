# Bab 1: Meninjau Ulang Turunan dan Integral

Bab pertama ini berfungsi sebagai fondasi sebelum kamu masuk ke algoritma integrasi numerik dan persamaan diferensial di bab-bab berikutnya. Tujuannya adalah memastikan kamu paham batas kemampuan kalkulus biasa (analitik), menguasai kembali aturan dasar turunan dan integral, serta melihat bagaimana sebuah kurva mulus dapat dipotong-potong menjadi bentuk persegi panjang sederhana agar bisa dihitung oleh komputer.

  

## 1.1 Mengapa Metode Numerik Diperlukan

### Konsep Inti Subbab

Subbab ini membahas alasan mendasar mengapa kita membutuhkan pendekatan numerik di samping rumus kalkulus biasa (analitik). Inti utamanya adalah bahwa metode numerik menyelesaikan persoalan matematika melalui operasi aritmetika dasar (penjumlahan, pengurangan, perkalian, dan pembagian) yang diulang-ulang untuk memperoleh solusi hampiran (aproksimasi) ketika solusi eksak mustahil atau terlalu sulit ditemukan.

  

### Penjelasan Mendetail

Dalam mata kuliah Kalkulus dasar, kamu terbiasa menyelesaikan soal secara **analitik** (eksak)—artinya, kamu diberikan sebuah rumus fungsi yang rapi, lalu kamu menurunkan atau mengintegralkannya menggunakan rumus baku hingga mendapat jawaban pasti. Namun, di dunia teknik dan sains nyata, persoalan jarang sekali muncul dalam bentuk rumus yang rapi dan mudah dipecahkan.

  

Modul menjelaskan **tiga alasan utama** mengapa metode numerik menjadi senjata wajib dalam rekayasa:

  

- **Mengatasi keterbatasan metode analitik:** Persoalan nyata sering melibatkan sistem persamaan yang sangat besar, persamaan tak linear (_nonlinear_), atau bentuk geometri yang tidak beraturan. Pada kondisi seperti ini, rumus aljabar dan kalkulus biasa sering kali buntu dan tidak mampu memberikan jawaban eksak.
    
- **Menjamin tersedianya solusi:** Selama sebuah fenomena fisik dapat diterjemahkan menjadi model matematika, metode numerik hampir selalu bisa memberikan solusi hampiran yang cukup akurat untuk dipakai mengambil keputusan teknis, meskipun bukan angka eksak.
    
- **Memanfaatkan kecepatan komputer:** Ciri khas metode numerik adalah mengulang-ulang hitungan aritmetika sederhana ribuan hingga jutaan kali. Pekerjaan ini sangat melelahkan jika dilakukan manusia secara manual, tetapi dapat dieksekusi oleh komputer hanya dalam hitungan milidetik.
    

Untuk memperjelas kapan kalkulus biasa menyerah dan metode numerik mengambil alih, perhatikan **dua ilustrasi persoalan** dari modul:

  

1. **Persoalan Data Diskret dari Sensor:** Bayangkan sebuah mobil melaju dan sensor kecepatannya hanya mencatat angka kecepatan setiap $1\text{ detik}$ selama $6\text{ detik}$, menghasilkan tujuh titik data: $0;\; 2,5;\; 5,5;\; 9;\; 11;\; 12;\; 12,5\text{ m/s}$. Kamu diminta mencari jarak tempuh mobil tersebut. Secara teori, jarak adalah integral dari kecepatan ($\int v(t)\,dt$). Namun, karena yang tersedia hanyalah sekumpulan titik data—bukan rumus $v(t)$—rumus integral kalkulus tidak bisa digunakan sama sekali.
    
2. **Persoalan Integral Tanpa Antiturunan Elementer:** Perhatikan integral $\int_{0}^{1} e^{-x^2}\,dx$ (kurva lonceng Gaussian yang sangat penting dalam statistika dan pemrosesan sinyal). Meskipun fungsi $f(x) = e^{-x^2}$ terlihat singkat, secara matematis fungsi ini **tidak memiliki antiturunan** yang dapat ditulis menggunakan fungsi-fungsi dasar (polinomial, $\sin$, $\cos$, $e^x$, atau $\ln$). Akibatnya, kamu tidak bisa menyelesaikannya dengan Teorema Dasar Kalkulus biasa, sehingga luas daerah di bawah kurva tersebut wajib dihampiri secara numerik.
    

### Contoh Penerapan Subbab 1.1

**Soal:** Merujuk pada data kecepatan mobil dari sensor pada Gambar 1.1a modul (waktu $t = 0, 1, 2, 3, 4, 5, 6\text{ detik}$ dengan kecepatan berturut-turut $v = 0;\; 2,5;\; 5,5;\; 9;\; 11;\; 12;\; 12,5\text{ m/s}$), jelaskan mengapa metode analitik tidak dapat dipakai dan berikan taksiran jarak tempuh mobil selama $6\text{ detik}$ menggunakan operasi aritmetika sederhana.

  

**Penyelesaian:**

  

1. **Identifikasi Kendala Analitik:** Untuk menghitung jarak eksak $s = \int_{0}^{6} v(t)\,dt$, metode analitik membutuhkan rumus kontinu $v(t)$ (misalnya $v(t) = 2t$). Karena sensor hanya merekam angka terpisah tiap selang waktu $\Delta t = 1\text{ detik}$, rumus analitik tidak tersedia.
    
2. **Pendekatan Aritmetika Berulang (Numerik):** Pada setiap selang waktu $1\text{ detik}$, kita dapat menganggap kecepatan mobil konstan sebesar nilai awal pada selang tersebut (jarak $\approx \text{kecepatan} \times \text{waktu}$):
    
    - Detik $0 \to 1$: $s_1 \approx 0 \times 1 = 0\text{ m}$
        
    - Detik $1 \to 2$: $s_2 \approx 2,5 \times 1 = 2,5\text{ m}$
        
    - Detik $2 \to 3$: $s_3 \approx 5,5 \times 1 = 5,5\text{ m}$
        
    - Detik $3 \to 4$: $s_4 \approx 9 \times 1 = 9\text{ m}$
        
    - Detik $4 \to 5$: $s_5 \approx 11 \times 1 = 11\text{ m}$
        
    - Detik $5 \to 6$: $s_6 \approx 12 \times 1 = 12\text{ m}$
        
3. **Hasil Akhir:** Jumlahkan seluruh potongan jarak tersebut:
    
    $$s_{\text{total}} \approx 0 + 2,5 + 5,5 + 9 + 11 + 12 = 40\text{ meter}$$
    
    _(Catatan: Taksiran ini memakai kecepatan di awal tiap detik sehingga hasilnya cenderung lebih kecil dari jarak sebenarnya, tetapi sudah memberikan gambaran nyata tanpa memerlukan rumus $v(t)$)._
    

## 1.2 Turunan

### Konsep Inti Subbab

Subbab ini mengulas kembali konsep turunan sebagai ukuran seberapa cepat suatu besaran berubah terhadap besaran lainnya, baik secara geometris maupun aljabar. Kita akan melihat bagaimana kemiringan garis potong (_secant line_) mendekati kemiringan garis singgung (_tangent line_) ketika jarak langkah $h$ diperkecil—yang melahirkan rumus hampiran numerik _forward difference_—sekaligus meninjau kembali aturan-aturan dasar turunan.

  

### Penjelasan Mendetail

#### 1.2.1 Turunan sebagai Laju Perubahan dan Lahirnya _Forward Difference_

Secara fisis, turunan mengukur **laju perubahan sesaat** (_instantaneous rate of change_). Jika posisi sebuah benda pada waktu $t$ dinyatakan sebagai $s(t)$, maka kecepatan sesaat benda tersebut adalah turunan posisi terhadap waktu, $v(t) = \frac{ds}{dt}$.

  

Secara matematis, turunan fungsi $f$ di titik $x$ didefinisikan melalui limit:

  

$$f'(x) = \frac{df}{dx} = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

asalkan nilai limit tersebut ada. Mari kita bedah makna geometris rumus ini:

  

- **Pembilang $f(x+h) - f(x)$:** Menyatakan perubahan nilai fungsi (selisih vertikal $\Delta y$) saat kita bergeser dari titik $x$ ke titik $x+h$.
    
- **Penyebut $h$:** Menyatakan lebar langkah pergeseran mendatar ($\Delta x$).
    
- **Hasil bagi $\frac{f(x+h) - f(x)}{h}$:** Secara geometris, pecahan ini adalah **kemiringan garis potong** (_secant line_) yang menghubungkan dua titik pada kurva, yaitu $(x, f(x))$ dan $(x+h, f(x+h))$. Nilai ini merupakan kemiringan rata-rata pada selang $[x, x+h]$.
    
- **Saat $h$ diperkecil ($h \to 0$):** Titik kedua $(x+h, f(x+h))$ bergerak semakin mendekati titik pertama $(x, f(x))$. Garis potong tersebut perlahan berputar hingga tepat menyinggung kurva di satu titik saja. Garis inilah yang disebut **garis singgung** (_tangent line_), dan kemiringannya adalah nilai eksak $f'(x)$.
    

**Jembatan ke Metode Numerik (_Forward Difference_):**

Dalam komputasi numerik, komputer tidak bisa melakukan operasi abstrak $\lim_{h \to 0}$ (karena membagi dengan nol akan menghasilkan _error_). Sebagai gantinya, kita membuang tanda limit dan memilih nilai $h$ yang kecil (misalnya $h = 0,5$ atau $h = 0,001$):

  

$$f'(x) \approx \frac{f(x+h) - f(x)}{h}$$

Rumus hampiran ini disebut **_forward difference_** (selisih maju) karena kita melangkah "maju" sejauh $+h$ dari titik $x$ untuk menaksir kemiringan. Semakin kecil nilai $h$ yang dipilih, semakin kecil pula error-nya (error berkurang sebanding dengan $h$). Rumus sederhana inilah yang nantinya menjadi dasar **Metode Euler** pada Bab 4.

  

#### 1.2.2 Aturan Dasar Turunan dan Cara Pemeriksaan Numerik

Jika suatu fungsi memiliki rumus aljabar yang jelas, kita tidak perlu menghitung limit yang panjang; cukup gunakan aturan diferensiasi dasar berikut:

  

|**Bentuk Fungsi**|**Rumus Turunan**|**Nama Aturan**|
|---|---|---|
|$c$ (konstanta)|$0$|Aturan konstanta|
|$x^n$|$n x^{n-1}$|Aturan pangkat|
|$c \cdot f(x)$|$c \cdot f'(x)$|Aturan kelipatan konstanta|
|$f(x) \pm g(x)$|$f'(x) \pm g'(x)$|Aturan jumlah / selisih|
|$u(x) \cdot v(x)$|$u'v + u v'$|Aturan perkalian (_product rule_)|
|$\frac{u(x)}{v(x)}$|$\frac{u'v - u v'}{v^2}$|Aturan pembagian (_quotient rule_)|
|$f(g(x))$|$f'(g(x)) \cdot g'(x)$|Aturan rantai (_chain rule_)|
|$\sin x,\; \cos x,\; e^x,\; \ln x$|$\cos x,\; -\sin x,\; e^x,\; \frac{1}{x}$|Turunan fungsi baku|

**Tips Praktis Ujian (Cara Memeriksa Turunan Secara Numerik):** Saat mengerjakan ujian, kamu bisa mengecek apakah turunan analitikmu sudah benar atau masih salah hitung menggunakan _forward difference_. Caranya: pilih satu titik uji (misalnya $x = 1$), hitung nilai turunan dari rumus analitikmu, lalu bandingkan dengan hitungan kalkulator $\frac{f(1 + 0,001) - f(1)}{0,001}$. Jika kedua angka tersebut sangat berdekatan, berarti rumus turunanmu sudah tepat.

  

### Contoh Soal Subbab 1.2

#### Contoh 1.1 (Modul): Menghampiri Kecepatan dari Posisi

**Soal:** Posisi sebuah bola yang bergerak dinyatakan oleh $s(t) = t^2\text{ meter}$. Hampiri kecepatan bola pada saat $t = 3\text{ detik}$ menggunakan _forward difference_ dengan $h = 1$ dan $h = 0,5$, lalu bandingkan hasilnya dengan nilai eksak.

  

**Penyelesaian:**

  

1. **Hampiran dengan $h = 1$:** Gunakan rumus $s'(3) \approx \frac{s(3 + h) - s(3)}{h}$ dengan $h = 1$:
    
    $$s'(3) \approx \frac{s(4) - s(3)}{1} = \frac{4^2 - 3^2}{1} = \frac{16 - 9}{1} = 7\text{ m/s}$$
    
2. **Hampiran dengan $h = 0,5$:** Gunakan langkah yang lebih kecil, $h = 0,5$:
    
    $$s'(3) \approx \frac{s(3,5) - s(3)}{0,5} = \frac{(3,5)^2 - 3^2}{0,5} = \frac{12,25 - 9}{0,5} = \frac{3,25}{0,5} = 6,5\text{ m/s}$$
    
3. **Nilai Eksak dan Perbandingan Error:** Dengan aturan pangkat, turunan eksaknya adalah $s'(t) = 2t$, sehingga pada $t = 3$ kecepatan eksaknya adalah $s'(3) = 2(3) = 6\text{ m/s}$.
    
    - Saat $h = 1$, error mutlaknya adalah $\vert{}7 - 6\vert{} = 1$.
        
    - Saat $h = 0,5$, error mutlaknya turun menjadi $\vert{}6,5 - 6\vert{} = 0,5$.
        

**Hasil Akhir:** Hampiran berturut-turut adalah $7\text{ m/s}$ dan $6,5\text{ m/s}$. Terlihat bahwa ketika $h$ diperkecil setengahnya, error-nya juga berkurang setengahnya menuju nilai eksak $6\text{ m/s}$.

  

#### Contoh 1.2 (Modul): Aturan Rantai, Aturan Perkalian, dan Verifikasi Numerik

**Soal:** Tentukan turunan dari: (a) $h(x) = (3x^2 - 5x + 1)^4$ (b) $g(x) = x^3 \sin x$

  

**Penyelesaian:**

  

- **Bagian (a) — Menggunakan Aturan Rantai (_Chain Rule_):** Prinsip aturan rantai adalah _"turunan fungsi luar dikali turunan fungsi dalam"_.
    
    1. Misalkan fungsi bagian dalam adalah $u = 3x^2 - 5x + 1$, sehingga fungsi luarnya menjadi $h = u^4$.
        
    2. Turunkan fungsi luar terhadap $u$: $\frac{dh}{du} = 4u^3$.
        
    3. Turunkan fungsi dalam terhadap $x$: $u' = \frac{du}{dx} = 6x - 5$.
        
    4. Kalikan keduanya dan kembalikan $u$ ke bentuk semula:
        
        $$h'(x) = 4(3x^2 - 5x + 1)^3 \cdot (6x - 5)$$
        
        _Verifikasi Numerik di $x = 1$:_ Rumus analitik memberikan $h'(1) = 4(3 - 5 + 1)^3(6 - 5) = 4(-1)^3(1) = -4$. Sementara dengan _forward difference_ ($h = 0,001$): $\frac{h(1,001) - h(1)}{0,001} \approx -4,006$. Karena sangat dekat dengan $-4$, turunan analitik terbukti benar!
        
- **Bagian (b) — Menggunakan Aturan Perkalian (_Product Rule_):**
    
    1. Pisahkan fungsi menjadi dua bagian: $u = x^3$ dan $v = \sin x$.
        
    2. Turunkan masing-masing: $u' = 3x^2$ dan $v' = \cos x$.
        
    3. Masukkan ke rumus $g'(x) = u'v + uv'$:
        
        $$g'(x) = 3x^2 \sin x + x^3 \cos x$$
        

**Hasil Akhir:** $h'(x) = 4(3x^2 - 5x + 1)^3(6x - 5)$ dan $g'(x) = 3x^2 \sin x + x^3 \cos x$.

  

## 1.3 Integral

### Konsep Inti Subbab

Subbab ini membahas integral sebagai operasi kebalikan dari turunan (antiturunan) yang digunakan untuk merekonstruksi fungsi asal atau menghitung luas daerah di bawah kurva. Kita akan membedakan antara integral tak tentu yang menghasilkan keluarga fungsi dengan konstanta sembarang $C$, teknik substitusi untuk menyederhanakan integran majemuk, serta integral tentu yang dihitung menggunakan Teorema Dasar Kalkulus.

  

### Penjelasan Mendetail

#### 1.3.1 Integral Tak Tentu (Antiturunan)

Jika turunan mengubah fungsi posisi $s(t)$ menjadi fungsi kecepatan $v(t)$, maka **integral** bekerja sebaliknya: mencari kembali fungsi asal $F(x)$ dari turunannya $f(x)$. Secara formal, $F(x)$ disebut **antiturunan** (_antiderivative_) dari $f(x)$ apabila $F'(x) = f(x)$.

  

Himpunan semua antiturunan ditulis sebagai **integral tak tentu**:

  

$$\int f(x)\,dx = F(x) + C$$

dengan $C$ adalah konstanta sembarang. **Mengapa konstanta $C$ selalu muncul?** Karena turunan dari konstanta apa pun adalah nol. Misalnya, fungsi $t^2$, $t^2 + 5$, dan $t^2 - 7$ semuanya memiliki turunan yang sama persis, yaitu $2t$. Secara geometris (Gambar 1.3 pada modul), hasil integral tak tentu bukanlah satu kurva tunggal, melainkan **keluarga kurva** yang bentuknya identik tetapi digeser naik-turun secara vertikal sejauh $C$. Untuk memilih satu kurva spesifik dari keluarga tersebut, dibutuhkan satu informasi tambahan—misalnya posisi awal benda pada $t = 0$. Konsep inilah yang menjadi inti dari _Initial Value Problem_ (IVP) pada Bab 4.

  

Berikut adalah daftar rumus dasar integral tak tentu dari modul:

  

|**Fungsi f(x)f(x)f(x)**|**Integral Tak Tentu ∫f(x) dx\int f(x)\,dx∫f(x)dx**|**Keterangan**|
|---|---|---|
|$a$ (konstanta)|$ax + C$|Aturan konstanta|
|$x^n$|$\frac{x^{n+1}}{n+1} + C$|Aturan pangkat, syarat $n \neq -1$|
|$\frac{1}{x}$|$\ln\Vert{}x\Vert{} + C$|Kasus khusus saat $n = -1$|
|$k \cdot f(x)$|$k \int f(x)\,dx$|Kelipatan konstanta bisa dikeluarkan|
|$f(x) \pm g(x)$|$\int f(x)\,dx \pm \int g(x)\,dx$|Aturan jumlah / selisih|
|$\cos x,\; \sin x,\; e^x$|$\sin x + C,\; -\cos x + C,\; e^x + C$|Fungsi trigonometri & eksponensial baku|

#### 1.3.2 Teknik Substitusi ($u$-Substitution)

Tidak semua integral langsung cocok dengan tabel dasar di atas. Apabila integran (fungsi di dalam tanda integral) memuat sebuah fungsi majemuk beserta turunan dari bagian dalamnya, kita dapat menyederhanakannya dengan mengganti variabel (misalkan $u = g(x)$, sehingga $du = g'(x)\,dx$). Teknik substitusi ini merupakan kebalikan dari aturan rantai pada turunan, dan kelak di Bab 3 akan dipakai lagi sebagai trik cerdas untuk menghilangkan titik tak hingga (_singularitas_) sebelum diintegralkan secara numerik.

  

#### 1.3.3 Integral Tentu dan Teorema Dasar Kalkulus

Jika integral tak tentu menghasilkan fungsi $+ C$, maka **integral tentu** (_definite integral_) menghasilkan **sebuah bilangan** yang dihitung dari batas bawah $a$ sampai batas atas $b$:

  

$$\int_{a}^{b} f(x)\,dx = F(b) - F(a)$$

dengan $F(x)$ adalah antiturunan dari $f(x)$. Pernyataan ini disebut **Teorema Dasar Kalkulus**.

  

- **Makna Geometris:** Untuk fungsi $f(x) \ge 0$, integral tentu menyatakan **luas daerah** di bawah kurva $y = f(x)$ dan di atas sumbu-$x$, dibatasi garis tegak $x = a$ di kiri dan $x = b$ di kanan.
    
- **Ke mana hilangnya konstanta $C$?** Pada integral tentu, konstanta $C$ otomatis saling meniadakan: $[F(b) + C] - [F(a) + C] = F(b) - F(a)$.
    

### Contoh Soal Subbab 1.3

#### Contoh 1.3 (Modul): Teknik Substitusi

**Soal:** Hitung integral tak tentu $\int 3x^2(x^3 + 1)^5\,dx$.

  

**Penyelesaian:**

  

1. **Pilih pemisalan $u$:** Perhatikan bagian di dalam kurung berpangkat lima, yaitu $x^3 + 1$. Turunannya adalah $3x^2$, yang kebetulan sudah tersedia di luar kurung. Maka misalkan:
    
    $$u = x^3 + 1$$
    
2. **Cari diferensial $du$:** Turunkan kedua ruas terhadap $x$:
    
    $$\frac{du}{dx} = 3x^2 \implies du = 3x^2\,dx$$
    
3. **Substitusikan ke dalam integral:** Ganti $(x^3+1)$ dengan $u$ dan $3x^2\,dx$ dengan $du$:
    
    $$\int 3x^2(x^3 + 1)^5\,dx = \int u^5\,du$$
    
4. **Integralkan dengan aturan pangkat dan kembalikan variabel $x$:**
    
    $$\int u^5\,du = \frac{u^{5+1}}{5+1} + C = \frac{u^6}{6} + C = \frac{(x^3 + 1)^6}{6} + C$$
    

**Hasil Akhir:** $\frac{(x^3 + 1)^6}{6} + C$. (Pemeriksaan: jika diturunkan menggunakan aturan rantai, $\frac{6(x^3+1)^5 \cdot 3x^2}{6} = 3x^2(x^3+1)^5$, kembali persis ke soal awal).

  

#### Contoh 1.4 (Modul): Integral Tentu sebagai Acuan Numerik

**Soal:** Hitung nilai eksak dari $\int_{0}^{2} x^2\,dx$.

  

**Penyelesaian:**

  

1. **Cari antiturunan $F(x)$:** Dengan aturan pangkat, antiturunan dari $f(x) = x^2$ adalah $F(x) = \frac{x^{2+1}}{2+1} = \frac{x^3}{3}$.
    
2. **Evaluasi pada batas atas $b = 2$ dan batas bawah $a = 0$:**
    
    $$\int_{0}^{2} x^2\,dx = F(2) - F(0) = \frac{2^3}{3} - \frac{0^3}{3} = \frac{8}{3} - 0 = \frac{8}{3}$$
    

**Hasil Akhir:** $\frac{8}{3} \approx 2,666667$. Angka ini akan kita simpan sebagai tolok ukur untuk menguji keakuratan metode Riemann sum di subbab berikutnya.

  

## 1.4 Riemann Sum: Jembatan ke Integrasi Numerik

### Konsep Inti Subbab

Subbab ini menjembatani kalkulus analitik menuju integrasi numerik ketika antiturunan $F(x)$ tidak tersedia. Gagasan utamanya adalah memotong daerah di bawah kurva menjadi $n$ buah persegi panjang berlebar sama $h$, menjumlahkan seluruh luasnya (_Left Riemann Sum_), lalu menganalisis bagaimana error hampiran tersebut menyusut sebanding dengan ukuran langkah $h$.

  

### Penjelasan Mendetail

#### 1.4.1 Tiga Langkah Penyusunan _Left Riemann Sum_

Ketika menghadapi kurva yang rumit atau hanya memiliki titik-titik data, cara paling intuitif untuk menaksir luas di bawah kurva pada selang $[a, b]$ adalah mengganti kurva lengkung tersebut dengan deretan persegi panjang:

  

1. **Potong selang menjadi $n$ bagian sama lebar:** Bagi selang $[a, b]$ menjadi $n$ subselang (segmen) yang masing-masing memiliki lebar seragam $h$ (sering juga ditulis $\Delta x$):
    
    $$h = \Delta x = \frac{b - a}{n}$$
    
    Titik-titik batas partisi dari kiri ke kanan dirumuskan sebagai $x_i = a + i \cdot h$ untuk $i = 0, 1, 2, \dots, n$, sehingga $x_0 = a$ (batas bawah) dan $x_n = b$ (batas atas).
    
2. **Ganti setiap potongan kurva dengan persegi panjang:** Pada setiap subselang ke-$i$, yaitu $[x_i, x_{i+1}]$, kita buat sebuah persegi panjang dengan lebar $h$ dan tinggi yang diambil dari nilai fungsi di **ujung kiri** subselang tersebut, yaitu $f(x_i)$. Luas satu persegi panjang ini adalah $\text{tinggi} \times \text{lebar} = f(x_i) \cdot h$.
    
3. **Jumlahkan seluruh luas persegi panjang:** Luas total di bawah kurva dihampiri dengan menjumlahkan luas ke-$n$ persegi panjang tersebut:
    
    $$\int_{a}^{b} f(x)\,dx \approx L_n = h \sum_{i=0}^{n-1} f(x_i) = h\left[f(x_0) + f(x_1) + \dots + f(x_{n-1})\right]$$
    

**Perhatikan Batas Indeks Sigma ($i = 0$ sampai $n - 1$):** Mengapa penjumlahan berhenti di $f(x_{n-1})$ dan **tidak** mengikutsertakan titik ujung kanan $f(x_n)$? Karena dari $n$ buah subselang, hanya ada $n$ buah ujung kiri (dimulai dari $x_0$ sampai $x_{n-1}$). Titik $x_n = b$ adalah ujung _kanan_ dari persegi panjang terakhir, sehingga tidak pernah dipakai sebagai tinggi pada _Left Riemann Sum_.

  

#### 1.4.2 Sumber Error, _Underestimate_ vs _Overestimate_, dan Orde $\mathcal{O}(h)$

Karena atap persegi panjang selalu datar sementara kurva aslinya melengkung atau miring, pasti muncul selisih antara luas persegi panjang dan luas kurva sebenarnya:

  

- **Jika $f(x)$ adalah fungsi naik** (seperti $f(x) = x^2$ pada $[0, 2]$): Nilai fungsi di ujung kiri selalu lebih rendah daripada nilai fungsi di sebelah kanannya. Akibatnya, seluruh persegi panjang berada di bawah kurva dan menyisakan celah kosong yang tidak ikut terhitung. Hasilnya selalu lebih kecil dari nilai eksak (**_underestimate_**).
    
- **Jika $f(x)$ adalah fungsi turun:** Nilai fungsi di ujung kiri justru merupakan titik tertinggi pada subselang tersebut, sehingga persegi panjang menonjol keluar melewati kurva. Hasilnya selalu lebih besar dari nilai eksak (**_overestimate_**).
    

**Bagaimana perilaku error-nya jika jumlah potongan $n$ diperbanyak?** Perhatikan data eksperimen dari modul untuk $\int_{0}^{2} x^2\,dx = \frac{8}{3} \approx 2,666667$:

  

|**Banyak Potong (nnn)**|**Hasil LnL_nLn​**|**Error Mutlak ∥Ln−8/3∥\Vert{}L_n - 8/3\Vert{}∥Ln​−8/3∥**|**Hasil Kali n×Errorn \times \text{Error}n×Error**|
|---|---|---|---|
|$4$|$1,750000$|$0,916667$|$3,67$|
|$10$|$2,280000$|$0,386667$|$3,87$|
|$100$|$2,626800$|$0,039867$|$3,99$|
|$1000$|$2,662668$|$0,003999$|$4,00$|

Lihat kolom paling kanan: ketika $n$ semakin besar, nilai $n \times \text{error}$ selalu mendekati angka konstan $4$. Artinya:

  

$$\text{Error} \approx \frac{4}{n}$$

Karena lebar subselang pada soal ini adalah $h = \frac{2 - 0}{n} = \frac{2}{n}$ (sehingga $\frac{1}{n} = \frac{h}{2}$), kita dapat menuliskan error tersebut dalam variabel $h$:

  

$$\text{Error} \approx 4\left(\frac{h}{2}\right) = 2h$$

Karena error-nya sebanding dengan $h$ pangkat satu ($h^1$), metode _Left Riemann Sum_ dikatakan memiliki **orde error $\mathcal{O}(h)$** (orde satu). Konsekuensi praktisnya:

  

- Jika kamu mengecilkan $h$ menjadi setengahnya (menggandakan $n$), error-nya hanya berkurang setengahnya.
    
- Untuk mendapatkan ketelitian $3$ angka desimal yang benar (error $< 0,004$), dibutuhkan sekitar $n = 1000$ potongan.
    
- Metode ini secara matematis valid (saat $n \to \infty$, jumlah Riemann tepat sama dengan integral), tetapi **sangat boros komputasi**. Inilah alasan mengapa di Bab 2 nanti atap persegi panjang yang datar akan diganti dengan garis miring (Trapesium) dan kurva parabola (Simpson) agar celah error tertutup jauh lebih cepat.
    

### Contoh Soal Subbab 1.4

#### Contoh 1.5 (Modul): Menghitung _Left Riemann Sum_ dan Error-nya

**Soal:** Hampiri nilai $\int_{0}^{2} x^2\,dx$ menggunakan _Left Riemann Sum_ dengan $n = 4$ subselang, lalu hitung error mutlaknya terhadap nilai eksak $\frac{8}{3} \approx 2,666667$.

  

**Penyelesaian:**

  

1. **Hitung lebar subselang $h$:** Dengan batas bawah $a = 0$, batas atas $b = 2$, dan $n = 4$:
    
    $$h = \frac{b - a}{n} = \frac{2 - 0}{4} = 0,5$$
    
2. **Tentukan titik-titik ujung kiri ($x_0$ sampai $x_3$) dan nilai fungsinya:**
    
    - $i = 0 \implies x_0 = 0 + 0(0,5) = 0 \implies f(0) = 0^2 = 0$
        
    - $i = 1 \implies x_1 = 0 + 1(0,5) = 0,5 \implies f(0,5) = (0,5)^2 = 0,25$
        
    - $i = 2 \implies x_2 = 0 + 2(0,5) = 1,0 \implies f(1,0) = (1,0)^2 = 1$
        
    - $i = 3 \implies x_3 = 0 + 3(0,5) = 1,5 \implies f(1,5) = (1,5)^2 = 2,25$ (Titik $x_4 = 2$ tidak diikutsertakan karena merupakan ujung kanan).
        
3. **Jumlahkan ke dalam rumus $L_4$:**
    
    $$L_4 = 0,5 \times (0 + 0,25 + 1 + 2,25) = 0,5 \times 3,5 = 1,75$$
    
4. **Hitung error mutlak:**
    
    $$\text{Error} = \vert{}L_4 - I_{\text{eksak}}\vert{} = \vert{}1,75 - 2,666667\vert{} = 0,916667$$
    

**Hasil Akhir:** $L_4 = 1,75$. Karena $f(x) = x^2$ merupakan fungsi naik pada $[0, 2]$, hampiran ini lebih kecil (_underestimate_) dari nilai eksak $\frac{8}{3}$ dengan error sebesar $0,916667$.

  

## Latihan Soal Tingkat Menengah (Bab 1) & Pembahasan Runtut

Berikut adalah empat soal latihan tingkat menengah yang menggabungkan beberapa konsep sekaligus dari Bab 1 untuk menguji kesiapan ujianmu.

  

### Soal 1: Turunan Gabungan (Aturan Pembagian & Rantai) + Verifikasi _Forward Difference_

Diketahui sebuah fungsi rasional berakar:

  

$$f(x) = \frac{\sqrt{2x + 1}}{x^2 + 1}$$

1. Tentukan rumus turunan analitik $f'(x)$ menggunakan kombinasi aturan pembagian dan aturan rantai.
    
2. Hitung nilai eksak $f'(0)$, lalu lakukan pemeriksaan numerik menggunakan hampiran _forward difference_ di $x = 0$ dengan ukuran langkah $h = 0,01$ (gunakan pembulatan 6 angka desimal), serta hitung error mutlaknya.
    

#### Pembahasan Runtut Soal 1

1. **Mencari Turunan Analitik $f'(x)$:**
    
    - Bentuk umum fungsi adalah pembagian $f(x) = \frac{u(x)}{v(x)}$, dengan:
        
        - Pembilang: $u(x) = \sqrt{2x + 1} = (2x + 1)^{1/2}$
            
        - Penyebut: $v(x) = x^2 + 1$
            
    - Cari turunan pembilang $u'(x)$ menggunakan **aturan rantai** (turunan luar $\frac{1}{2}(\dots)^{-1/2}$ dikali turunan dalam $2$):
        
        $$u'(x) = \frac{1}{2}(2x + 1)^{-1/2} \cdot 2 = (2x + 1)^{-1/2} = \frac{1}{\sqrt{2x + 1}}$$
        
    - Cari turunan penyebut $v'(x)$ dengan aturan pangkat:
        
        $$v'(x) = 2x$$
        
    - Masukkan ke dalam rumus **aturan pembagian** $f'(x) = \frac{u'v - u v'}{v^2}$:
        
        $$f'(x) = \frac{\left(\frac{1}{\sqrt{2x + 1}}\right)(x^2 + 1) - \left(\sqrt{2x + 1}\right)(2x)}{(x^2 + 1)^2}$$
        
    - Samakan penyebut pada bagian pembilang dengan mengalikan suku kedua dengan $\frac{\sqrt{2x + 1}}{\sqrt{2x + 1}}$:
        
        $$f'(x) = \frac{(x^2 + 1) - 2x(2x + 1)}{(x^2 + 1)^2 \sqrt{2x + 1}} = \frac{x^2 + 1 - 4x^2 - 2x}{(x^2 + 1)^2 \sqrt{2x + 1}} = \frac{1 - 2x - 3x^2}{(x^2 + 1)^2 \sqrt{2x + 1}}$$
        
2. **Evaluasi Nilai Eksak vs _Forward Difference_ di $x = 0$ ($h = 0,01$):**
    
    - **Nilai eksak $f'(0)$:** Substitusikan $x = 0$ ke rumus analitik di atas:
        
        $$f'(0) = \frac{1 - 2(0) - 3(0)^2}{(0^2 + 1)^2 \sqrt{2(0) + 1}} = \frac{1}{1 \cdot 1} = 1$$
        
    - **Hampiran _forward difference_:** Gunakan rumus $f'(0) \approx \frac{f(0 + 0,01) - f(0)}{0,01}$:
        
        - Hitung $f(0) = \frac{\sqrt{2(0) + 1}}{0^2 + 1} = \frac{1}{1} = 1$.
            
        - Hitung $f(0,01) = \frac{\sqrt{2(0,01) + 1}}{(0,01)^2 + 1} = \frac{\sqrt{1,02}}{1,0001} \approx \frac{1,009950}{1,0001} \approx 1,009850$.
            
        - Masukkan ke rumus _forward difference_:
            
            $$f'(0) \approx \frac{1,009850 - 1}{0,01} = \frac{0,009850}{0,01} = 0,985000$$
            
            _(Jika dihitung tanpa pembulatan antara: $0,984951$)._
            
    - **Error mutlak:**
        
        $$\text{Error} = \vert{}0,984951 - 1\vert{} = 0,015049$$
        
        Kedekatan angka $0,985$ dengan $1$ mengonfirmasi bahwa penurunan rumus analitik $f'(x)$ sudah benar.
        

### Soal 2: Integral Tak Tentu dengan Kondisi Awal + Substitusi + Teorema Dasar Kalkulus

Laju perubahan suhu sebuah prosesor komputer (dalam $^{\circ}\text{C}/\text{menit}$) setelah dijalankan dimodelkan oleh persamaan:

  

$$\frac{dT}{dt} = \frac{6t}{\sqrt{t^2 + 9}} - 4e^{-0,5t}$$

Diketahui suhu awal prosesor pada saat $t = 0$ adalah $T(0) = 25^{\circ}\text{C}$.

  

1. Tentukan fungsi suhu $T(t)$ secara lengkap beserta nilai konstanta integrasinya.
    
2. Hitung besar kenaikan suhu prosesor selama selang waktu dari $t = 0$ hingga $t = 4\text{ menit}$ menggunakan Teorema Dasar Kalkulus (bulatkan 4 angka desimal).
    

#### Pembahasan Runtut Soal 2

1. **Menentukan Fungsi Suhu $T(t)$:**
    
    - Integralkan fungsi laju perubahan suhu terhadap $t$:
        
        $$T(t) = \int \left(\frac{6t}{\sqrt{t^2 + 9}} - 4e^{-0,5t}\right) dt = \int \frac{6t}{\sqrt{t^2 + 9}}\,dt - \int 4e^{-0,5t}\,dt$$
        
    - **Selesaikan suku pertama dengan teknik substitusi:**
        
        - Misalkan $u = t^2 + 9$, sehingga turunannya adalah $du = 2t\,dt \implies 6t\,dt = 3\,du$.
            
        - Integral suku pertama berubah menjadi:
            
            $$\int 3 u^{-1/2}\,du = 3 \cdot \frac{u^{1/2}}{1/2} = 6u^{1/2} = 6\sqrt{t^2 + 9}$$
            
    - **Selesaikan suku kedua dengan aturan eksponensial:**
        
        $$\int 4e^{-0,5t}\,dt = \frac{4}{-0,5}e^{-0,5t} = -8e^{-0,5t}$$
        
    - **Gabungkan keduanya dan tambahkan konstanta $C$:**
        
        $$T(t) = 6\sqrt{t^2 + 9} - (-8e^{-0,5t}) + C = 6\sqrt{t^2 + 9} + 8e^{-0,5t} + C$$
        
    - **Gunakan kondisi awal $T(0) = 25$ untuk mengunci nilai $C$:**
        
        $$T(0) = 6\sqrt{0^2 + 9} + 8e^{0} + C = 25$$
        
        $$6(3) + 8(1) + C = 25 \implies 26 + C = 25 \implies C = -1$$
        
    - Jadi, rumus fungsi suhu lengkapnya adalah:
        
        $$T(t) = 6\sqrt{t^2 + 9} + 8e^{-0,5t} - 1$$
        
2. **Menghitung Kenaikan Suhu dari $t = 0$ ke $t = 4$:**
    
    - Berdasarkan Teorema Dasar Kalkulus, total kenaikan suhu adalah $\Delta T = \int_{0}^{4} \frac{dT}{dt}\,dt = T(4) - T(0)$.
        
    - Hitung nilai $T(4)$:
        
        $$T(4) = 6\sqrt{4^2 + 9} + 8e^{-0,5(4)} - 1 = 6\sqrt{25} + 8e^{-2} - 1$$
        
        $$T(4) = 6(5) + 8(0,135335) - 1 = 30 + 1,082682 - 1 = 30,0827^{\circ}\text{C}$$
        
    - Kurangkan dengan suhu awal $T(0) = 25^{\circ}\text{C}$:
        
        $$\Delta T = 30,0827 - 25 = 5,0827^{\circ}\text{C}$$
        

### Soal 3: _Left Riemann Sum_ vs _Right Riemann Sum_ pada Fungsi Turun

Perhatikan integral tentu berikut:

  

$$I = \int_{1}^{3} \frac{1}{x}\,dx$$

1. Hitung nilai eksak $I$ menggunakan Teorema Dasar Kalkulus (bulatkan 6 angka desimal).
    
2. Hampiri nilai $I$ dengan membagi selang $[1, 3]$ menjadi $n = 4$ subselang menggunakan **Left Riemann Sum ($L_4$)** dan **Right Riemann Sum ($R_4$)** (di mana $R_n = h \sum_{i=1}^{n} f(x_i)$ menggunakan titik ujung kanan).
    
3. Jelaskan secara geometris mengapa $L_4$ menghasilkan _overestimate_ sedangkan $R_4$ menghasilkan _underestimate_ pada soal ini, lalu hitung rata-rata $\frac{L_4 + R_4}{2}$ dan bandingkan error-nya dengan error $L_4$.
    

#### Pembahasan Runtut Soal 3

1. **Nilai Eksak Integral:** Antiturunan dari $\frac{1}{x}$ adalah $\ln|x|$. Maka:
    
    $$I = \left[\ln|x|\right]_{1}^{3} = \ln 3 - \ln 1 = 1,098612 - 0 = 1,098612$$
    
2. **Menghitung $L_4$ dan $R_4$ ($n = 4$):**
    
    - **Lebar subselang:** $h = \frac{3 - 1}{4} = \frac{2}{4} = 0,5$.
        
    - **Titik-titik partisi dan nilai fungsi $f(x_i) = \frac{1}{x_i}$:**
        
        - $x_0 = 1,0 \implies f(1,0) = 1,000000$
            
        - $x_1 = 1,5 \implies f(1,5) = \frac{2}{3} \approx 0,666667$
            
        - $x_2 = 2,0 \implies f(2,0) = 0,500000$
            
        - $x_3 = 2,5 \implies f(2,5) = 0,400000$
            
        - $x_4 = 3,0 \implies f(3,0) = \frac{1}{3} \approx 0,333333$
            
    - **Left Riemann Sum ($L_4$ — memakai $x_0$ sampai $x_3$):**
        
        $$L_4 = 0,5 \times (1,000000 + 0,666667 + 0,500000 + 0,400000) = 0,5 \times 2,566667 = 1,283333$$
        
    - **Right Riemann Sum ($R_4$ — memakai $x_1$ sampai $x_4$):**
        
        $$R_4 = 0,5 \times (0,666667 + 0,500000 + 0,400000 + 0,333333) = 0,5 \times 1,900000 = 0,950000$$
        
3. **Analisis Geometris dan Perbandingan Error:**
    
    - **Mengapa $L_4$ _overestimate_ dan $R_4$ _underestimate_?** Fungsi $f(x) = \frac{1}{x}$ adalah **fungsi turun** pada selang $[1, 3]$ (semakin besar $x$, nilai kurvanya semakin rendah). Pada setiap subselang $[x_i, x_{i+1}]$, titik ujung kiri $x_i$ selalu merupakan titik tertinggi, sehingga persegi panjang kiri menonjol keluar di atas kurva (_overestimate_). Sebaliknya, ujung kanan $x_{i+1}$ selalu merupakan titik terendah, sehingga persegi panjang kanan tenggelam di bawah kurva (_underestimate_).
        
    - **Perbandingan Error:**
        
        - Error $L_4$: $\vert{}1,283333 - 1,098612\vert{} = 0,184721$.
            
        - Nilai rata-rata kedua metode:
            
            $$\frac{L_4 + R_4}{2} = \frac{1,283333 + 0,950000}{2} = 1,116667$$
            
        - Error rata-rata: $\vert{}1,116667 - 1,098612\vert{} = 0,018055$ (lebih dari $10\times$ lebih akurat daripada $L_4$ sendirian, karena kelebihan luas pada $R_4$ dan kekurangan luas pada $L_4$ saling menutupi—gagasan inilah yang akan melahirkan **Aturan Trapesium** di Bab 2).
            

### Soal 4: Analisis Orde Error $\mathcal{O}(h)$ dan Penentuan Jumlah Partisi Minimum

Seorang mahasiswa menghampiri nilai integral $\int_{1}^{5} g(x)\,dx$ menggunakan _Left Riemann Sum_. Ketika ia membagi selang menjadi $n = 20$ subselang, diketahui bahwa error mutlak yang dihasilkan adalah $0,16$.

  

1. Berapa ukuran langkah $h$ saat $n = 20$, dan berapa perkiraan error mutlak jika banyaknya subselang dinaikkan menjadi $n = 80$?
    
2. Dengan memanfaatkan sifat orde error $\mathcal{O}(h)$ dari _Left Riemann Sum_, tentukan jumlah subselang minimum $n$ yang harus dipakai agar error hampiran kurang dari $0,005$.
    

#### Pembahasan Runtut Soal 4

1. **Ukuran Langkah $h$ dan Perkiraan Error saat $n = 80$:**
    
    - Saat $n = 20$, lebar subselangnya adalah:
        
        $$h_{20} = \frac{b - a}{n} = \frac{5 - 1}{20} = \frac{4}{20} = 0,2$$
        
    - Saat $n = 80$, banyaknya potongan menjadi $4\times$ lipat lebih banyak (lebar langkah $h_{80} = \frac{4}{80} = 0,05$, yaitu $\frac{1}{4}$ dari langkah semula).
        
    - Karena _Left Riemann Sum_ berorde $\mathcal{O}(h)$, besarnya error berbanding lurus dengan $h$ (atau berbanding terbalik dengan $n$, yaitu $\text{Error} \approx \frac{K}{n}$). Ketika $h$ diperkecil menjadi $\frac{1}{4}$-nya, error juga menyusut menjadi $\frac{1}{4}$-nya:
        
        $$\text{Error}_{80} \approx \frac{0,16}{4} = 0,04$$
        
2. **Menentukan Jumlah Subselang Minimum $n$ untuk $\text{Error} < 0,005$:**
    
    - Gunakan data awal ($n = 20 \implies \text{Error} = 0,16$) untuk mencari konstanta kesebandingan $K$ pada pola $\text{Error} \approx \frac{K}{n}$:
        
        $$K = n \times \text{Error} = 20 \times 0,16 = 3,2$$
        
        Sehingga rumus pola error untuk integral ini adalah $\text{Error} \approx \frac{3,2}{n}$.
        
    - Terapkan syarat batas error yang diminta ($\text{Error} < 0,005$):
        
        $$\frac{3,2}{n} < 0,005 \implies n > \frac{3,2}{0,005} \implies n > 640$$
        
    - Jadi, mahasiswa tersebut harus membagi selang menjadi minimal **$n = 641$ subselang** (sekitar $640$ potongan) agar error-nya dijamin berada di bawah $0,005$.
        

Apakah seluruh penjelasan dan langkah pembahasan di **Bab 1** ini sudah mudah kamu ikuti, atau ada bagian tertentu yang masih mengganjal sebelum kita lanjut ke **Bab 2 (Integrasi Numerik I: Rumus Newton-Cotes)**?