# Rangkuman Rumus Metode Numerik (Materi Bab 1–6)

Dokumen ini merangkum seluruh rumus utama yang digunakan dari **Bab 1 sampai Bab 6**, lengkap dengan penjelasan singkat masing-masing rumus dalam **3 kalimat**.

---

## Bab 1: Meninjau Ulang Turunan dan Integral

### 1.1 Hampiran Turunan (_Forward Difference_)
$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} \qquad \Longrightarrow \qquad f'(x) \approx \frac{f(x+h) - f(x)}{h}$$

Rumus ini menghampiri laju perubahan sesaat (kemiringan garis singgung) dengan kemiringan garis potong menggunakan jarak langkah $h$ yang kecil. Metode ini dipakai ketika kita membutuhkan nilai turunan secara numerik tanpa melakukan operasi limit secara analitik. Semakin kecil nilai $h$ yang dipilih, semakin akurat hasilnya dengan orde error $\mathcal{O}(h)$, dan rumus ini menjadi dasar Metode Euler.

### 1.2 Aturan Dasar Turunan dan Integral Tentu
- **Aturan Perkalian & Pembagian:** $(uv)' = u'v + uv'$, $\qquad \left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$
- **Aturan Rantai:** $\frac{d}{dx}[f(g(x))] = f'(g(x)) \cdot g'(x)$
- **Integral Tak Tentu & Teorema Dasar Kalkulus:**
  $$\int f(x)\,dx = F(x) + C, \qquad \int_{a}^{b} f(x)\,dx = F(b) - F(a)$$

Aturan-aturan ini digunakan untuk mencari turunan maupun antiturunan fungsi secara eksak apabila bentuk aljabarnya diketahui. Konstanta $C$ muncul pada integral tak tentu untuk mewakili keluarga kurva, tetapi langsung saling menghilangkan saat dihitung pada selang $[a, b]$. Dalam metode numerik, hasil analitik dari Teorema Dasar Kalkulus ini sering dijadikan tolok ukur pembanding untuk menghitung error hampiran.

### 1.3 Partisi Selang & _Left Riemann Sum_
$$h = \Delta x = \frac{b - a}{n}, \qquad x_i = a + ih$$
$$\int_{a}^{b} f(x)\,dx \approx L_n = h \sum_{i=0}^{n-1} f(x_i) = h\left[f(x_0) + f(x_1) + \dots + f(x_{n-1})\right]$$

Rumus ini membagi daerah di bawah kurva pada selang $[a, b]$ menjadi $n$ buah persegi panjang berlebar sama $h$ dengan tinggi diambil dari ujung kiri setiap subselang. Titik ujung paling kanan $f(x_n)$ tidak ikut dijumlahkan karena hanya terdapat $n$ titik ujung kiri dari $i = 0$ sampai $n - 1$. Metode ini memiliki orde error $\mathcal{O}(h)$, sehingga sangat boros hitungan jika menginginkan ketelitian tinggi.

---

## Bab 2: Integrasi Numerik I — Rumus Newton-Cotes

### 2.1 Riemann Sum Kiri, Kanan, dan Tengah (_Midpoint Rule_)
$$L_n = h\sum_{i=0}^{n-1} f(x_i), \qquad R_n = h\sum_{i=1}^{n} f(x_i), \qquad M_n = h \sum_{i=0}^{n-1} f\left(x_i + \frac{h}{2}\right)$$

Ketiga rumus ini membedakan lokasi pengambilan tinggi persegi panjang pada setiap subselang $[x_i, x_{i+1}]$: ujung kiri, ujung kanan, atau titik tengah. Pada fungsi monoton, $L_n$ dan $R_n$ menghasilkan error yang berlawanan arah sehingga rata-ratanya saling meniadakan kesalahan. Sementara itu, _Midpoint Rule_ jauh lebih teliti karena kelebihan dan kekurangan luas di kiri dan kanan titik tengah saling menutupi di dalam satu potongan.

### 2.2 Aturan Trapesium (_Trapezoidal Rule_) & Error-nya
$$\int_{a}^{b} f(x)\,dx \approx T(h) = \frac{h}{2}\left[f_0 + 2f_1 + 2f_2 + \dots + 2f_{n-1} + f_n\right], \qquad h = \frac{b - a}{n}$$
$$E_T = I - T(h) = -\frac{(b - a)}{12} h^2 f''(\xi), \qquad \text{orde } \mathcal{O}(h^2)$$

Aturan Trapesium mengganti atap persegi panjang dengan garis lurus miring yang menghubungkan dua titik berurutan, sehingga bobot titik ujung bernilai $1$ dan titik dalam bernilai $2$. Metode ini dapat diterapkan untuk jumlah subselang $n$ bebas (baik genap maupun ganjil) serta secara aljabar sama dengan rata-rata $L_n$ dan $R_n$. Karena berorde $\mathcal{O}(h^2)$, memperkecil $h$ menjadi setengahnya akan menurunkan error menjadi seperempatnya, dan hasilnya _overestimate_ jika kurva cekung ke atas ($f'' > 0$).

### 2.3 Aturan Simpson $1/3$ & Error-nya
$$\int_{x_0}^{x_2} f(x)\,dx \approx \frac{h}{3}\left(f_0 + 4f_1 + f_2\right)$$
$$\int_{a}^{b} f(x)\,dx \approx S(h) = \frac{h}{3}\left[f_0 + 4\sum_{i\text{ ganjil}} f_i + 2\sum_{i\text{ genap},\; 0 < i < n} f_i + f_n\right]$$
$$E_S = I - S(h) = -\frac{(b - a)}{180} h^4 f^{(4)}(\xi), \qquad \text{orde } \mathcal{O}(h^4)$$

Aturan Simpson $1/3$ mencocokkan kurva parabola melalui tiga titik berurutan (dua subselang sekaligus) dengan pola bobot $1, 4, 2, 4, \dots, 4, 1$. Metode ini mewajibkan jumlah subselang $n$ bernilai genap agar seluruh selang terbagi habis menjadi pasangan-pasangan parabola. Berkat simetri titiknya, rumus ini memiliki orde $\mathcal{O}(h^4)$ dan langsung eksak hingga polinomial derajat tiga.

### 2.4 Aturan Simpson $3/8$
$$\int_{x_0}^{x_3} f(x)\,dx \approx \frac{3h}{8}\left(f_0 + 3f_1 + 3f_2 + f_3\right), \qquad E = -\frac{(b - a)}{80} h^4 f^{(4)}(\xi)$$

Aturan Simpson $3/8$ menggunakan polinomial kubik melalui empat titik sekaligus untuk menghitung tiga subselang dalam satu blok (syarat komposit $n$ kelipatan $3$ dengan pola bobot $1, 3, 3, 2, \dots, 3, 3, 1$). Meskipun sama-sama berorde $\mathcal{O}(h^4)$ seperti Simpson $1/3$, metode ini tidak lebih teliti melainkan dipakai untuk fleksibilitas membagi jumlah subselang. Dalam praktik ujian, Simpson $3/8$ biasanya digabungkan dengan Simpson $1/3$ untuk menangani jumlah subselang $n$ ganjil (seperti $n = 5$ atau $n = 7$).

### 2.5 Aturan Boole (_Boole's Rule_)
$$\int_{x_0}^{x_4} f(x)\,dx \approx \frac{2h}{45}\left(7f_0 + 32f_1 + 12f_2 + 32f_3 + 7f_4\right), \qquad E = -\frac{2(b - a)}{945} h^6 f^{(6)}(\xi)$$

Aturan Boole mencocokkan polinomial derajat empat melalui lima titik berjarak sama sehingga mewajibkan jumlah subselang $n$ kelipatan $4$. Metode ini mencapai akurasi sangat tinggi berorde $\mathcal{O}(h^6)$ dan eksak untuk polinomial hingga derajat lima. Namun, koefisien pengali $32$ yang besar membuatnya kurang cocok untuk data sensor ber-_noise_ karena ikut memperbesar error pengukuran.

### 2.6 Analisis Penurunan Error Orde $\mathcal{O}(h^p)$
$$\text{Error}(h/2) \approx \frac{\text{Error}(h)}{2^p}$$

Rumus ini dipakai untuk memprediksi seberapa besar penyusutan error saat ukuran langkah $h$ diperkecil setengahnya (atau jumlah subselang $n$ digandakan). Pada metode orde $p = 2$ (Trapesium) error turun $4$ kali lipat, sedangkan pada orde $p = 4$ (Simpson) error turun $16$ kali lipat. Hubungan inilah yang juga menjadi dasar teknik Ekstrapolasi Richardson untuk menghapus suku error dominan.

---

## Bab 3: Integrasi Numerik II — Ekstrapolasi, Romberg, Adaptif, dan Kuadratur Gauss

### 3.1 Ekstrapolasi Richardson (Integrasi)
$$I \approx \frac{2^p I(h/2) - I(h)}{2^p - 1}$$
- **Khusus Trapesium ($p = 2$):** $\displaystyle I \approx \frac{4\,T(h/2) - T(h)}{3}$
- **Khusus Simpson ($p = 4$):** $\displaystyle I \approx \frac{16\,S(h/2) - S(h)}{15}$

Ekstrapolasi Richardson menggabungkan dua hasil hampiran dari langkah $h$ dan $h/2$ pada fungsi mulus untuk saling menghapus suku error utamanya. Faktor pengali $2^p$ dipilih sesuai orde metode yang digunakan agar error berorde $h^p$ tereliminasi sempurna. Dengan rumus ini, ketelitian melonjak tajam hanya dengan menggabungkan dua hasil hitungan yang sudah ada.

### 3.2 Integrasi Romberg
$$T(h/2) = \frac{1}{2}T(h) + \frac{h}{2}\sum f(\text{titik tengah baru})$$
$$R_{k,j} = \frac{4^j R_{k, j-1} - R_{k-1, j-1}}{4^j - 1}, \qquad \text{berhenti jika } \vert{}R_{k,k} - R_{k-1, k-1}\vert{} < \epsilon$$

Integrasi Romberg menyusun tabel segitiga dari hasil Aturan Trapesium ($R_{k,0}$) lalu menerapkan Ekstrapolasi Richardson secara berulang ke kolom kanan. Rumus daur ulang di kolom pertama menghemat perhitungan karena titik evaluasi dari baris sebelumnya dipakai kembali tanpa dihitung ulang. Pengali $4^j$ digunakan karena error Trapesium hanya memuat pangkat genap ($h^2, h^4, h^6, \dots$), dan akan bergeser menjadi $4^{j+1}$ apabila kolom awal diisi dengan Simpson $1/3$.

### 3.3 Integrasi Adaptif (Berbasis Simpson $1/3$)
$$S(a, b) = \frac{b - a}{6}\left[f(a) + 4f(m) + f(b)\right], \qquad m = \frac{a + b}{2}$$
$$\text{Syarat terima: } \vert{}S_1 + S_2 - S\vert{} < 15\epsilon \implies I \approx S_1 + S_2 + \frac{S_1 + S_2 - S}{15}$$

Integrasi Adaptif membandingkan hasil Simpson satu segmen ($S$) dengan gabungan dua paruhnya ($S_1 + S_2$) untuk memperkirakan apakah error lokal sudah di bawah batas toleransi $\epsilon$ yang ditentukan. Jika syarat terpenuhi, selang diterima dengan tambahan koreksi Richardson; angka $15$ berasal dari $2^4 - 1$ milik orde Simpson $p = 4$. Jika syarat belum terpenuhi, selang ditolak dan dibelah menjadi $[a, m]$ serta $[m, b]$ secara rekursif dengan masing-masing jatah toleransi diperkecil menjadi $\epsilon / 2$.

### 3.4 Kuadratur Gauss (Gauss-Legendre)
$$\int_{-1}^{1} f(t)\,dt \approx \sum_{i=1}^{n} w_i f(t_i)$$
$$x = \frac{b - a}{2}t + \frac{a + b}{2}, \qquad dx = \frac{b - a}{2}\,dt \qquad \Longrightarrow \qquad \int_{a}^{b} f(x)\,dx \approx \frac{b - a}{2}\sum_{i=1}^{n} w_i f(x_i)$$
- **Nilai baku:** $n = 2 \implies t = \pm 0,577350,\; w = 1$; $\quad n = 3 \implies t = 0;\; \pm 0,774597,\; w = 0,888889;\; 0,555556$.

Kuadratur Gauss memilih lokasi titik $t_i$ (akar polinomial Legendre) dan bobot $w_i$ secara optimal sehingga rumus dengan $n$ titik sudah eksak hingga polinomial derajat $2n - 1$. Jika batas integral bukan $[-1, 1]$, selang $[a, b]$ wajib ditransformasikan terlebih dahulu ke variabel $t$ menggunakan pemetaan linear di atas. Metode ini sangat hemat titik dan aman untuk singularitas di ujung selang, tetapi tidak bisa dipakai untuk data tabel berjarak seragam.

---

## Bab 4: Persamaan Diferensial Biasa I — Euler, Heun, Taylor, dan Runge-Kutta

### 4.1 Bentuk Umum IVP, Metode Euler, dan Kestabilan
$$\frac{dy}{dt} = f(t, y), \qquad y(t_0) = y_0$$
$$y_{i+1} = y_i + h\,f(t_i, y_i), \qquad t_{i+1} = t_i + h$$
$$\text{Syarat stabil } (y' = -\lambda y): \quad \vert{}1 - \lambda h\vert{} \le 1 \iff h \le \frac{2}{\lambda}$$

Metode Euler menyelesaikan _Initial Value Problem_ (IVP) langkah demi langkah dengan menganggap kemiringan kurva konstan mengikuti nilai kemiringan di awal langkah. Meskipun sangat sederhana, Metode Euler hanya memiliki orde error global $\mathcal{O}(h)$ sehingga tidak akurat apabila ukuran langkah $h$ terlalu besar. Selain itu, metode ini bersifat stabil bersyarat karena akan berayun meledak jika langkah $h$ melanggar batas $2/\lambda$.

### 4.2 Metode Heun (_Modified Euler_)
$$\tilde{y}_{i+1} = y_i + h\,f(t_i, y_i), \qquad y_{i+1} = y_i + \frac{h}{2}\left[f(t_i, y_i) + f(t_{i+1}, \tilde{y}_{i+1})\right]$$

Metode Heun memperbaiki Metode Euler melalui dua tahap: menebak nilai akhir sementara menggunakan Euler (_predictor_), lalu memperbaikinya dengan rata-rata kemiringan awal dan akhir (_corrector_). Gagasan perata-rataan ini meniru Aturan Trapesium sehingga menaikkan orde akurasi global menjadi $\mathcal{O}(h^2)$. Akibatnya, ketelitian meningkat jauh lebih cepat dengan biaya hanya dua kali evaluasi fungsi per langkah.

### 4.3 Metode Deret Taylor Orde Dua
$$y_{i+1} = y_i + h\,y'_i + \frac{h^2}{2}\,y''_i, \qquad y'' = \frac{d}{dt}f(t, y) = \frac{\partial f}{\partial t} + \frac{\partial f}{\partial y} \cdot f(t, y)$$

Metode ini menurunkan rumus pembaruan langsung dari ekspansi deret Taylor hingga suku turunan kedua $y''$ untuk mencapai ketelitian orde $\mathcal{O}(h^2)$. Karena $y' = f(t, y)$ bergantung pada $t$ dan $y$ sekaligus, turunan kedua $y''$ wajib dihitung menggunakan aturan rantai turunan total. Metode ini akurat tetapi menjadi tidak praktis ketika fungsi $f(t, y)$ rumit diturunkan secara analitik.

### 4.4 Metode _Finite Difference_ (ODE & Turunan Orde Tinggi)
$$\text{Forward: } \frac{y_{i+1} - y_i}{h}, \qquad \text{Backward: } \frac{y_i - y_{i-1}}{h}, \qquad \text{Central: } \frac{y_{i+1} - y_{i-1}}{2h}$$
$$\text{Skema Leapfrog: } y_{i+1} = y_{i-1} + 2h\,f(t_i, y_i) \quad (\text{orde } \mathcal{O}(h^2))$$
$$\frac{d^2y}{dt^2} \approx \frac{y_{i+1} - 2y_i + y_{i-1}}{h^2}, \qquad \left.\frac{d^3y}{dx^3}\right\vert{}_i \approx \frac{-y_{i+2} + 2y_{i+1} - 2y_{i-1} + y_{i-2}}{2h^3}$$

Rumus _central difference_ menghampiri turunan secara simetris memakai titik sebelum dan sesudah $t_i$, menghasilkan skema _leapfrog_ untuk ODE berorde $\mathcal{O}(h^2)$. Karena membutuhkan dua nilai awal ($y_0$ dan $y_1$), titik $y_1$ harus dicari terlebih dahulu dengan Euler, serta skema ini tidak stabil untuk persamaan peluruhan. Sementara itu, hampiran selisih tengah untuk turunan kedua dan ketiga menjadi jembatan utama menuju diskretisasi Persamaan Diferensial Parsial.

### 4.5 Metode Runge-Kutta Orde Empat (RK4)
$$k_1 = f(t_i,\; y_i), \qquad k_2 = f\left(t_i + \frac{h}{2},\; y_i + \frac{h}{2}k_1\right)$$
$$k_3 = f\left(t_i + \frac{h}{2},\; y_i + \frac{h}{2}k_2\right), \qquad k_4 = f(t_i + h,\; y_i + h\,k_3)$$
$$y_{i+1} = y_i + \frac{h}{6}\left(k_1 + 2k_2 + 2k_3 + k_4\right)$$

RK4 mencapai akurasi tinggi berorde $\mathcal{O}(h^4)$ tanpa perlu menghitung turunan parsial analitik seperti pada Metode Taylor. Rumus ini menghitung empat kemiringan di dalam satu selang—awal ($k_1$), dua taksiran di tengah waktu ($k_2, k_3$), dan akhir ($k_4$)—lalu merata-ratakannya dengan bobot $1 : 2 : 2 : 1$ seperti Aturan Simpson. Berkat keseimbangan akurasi dan efisiensi evaluasinya, RK4 menjadi metode standar untuk mayoritas ODE non-_stiff_.

---

## Bab 5: Persamaan Diferensial Biasa II — Ekstrapolasi, Sistem, dan Stiff ODE

### 5.1 Ekstrapolasi Richardson untuk ODE
$$y_{\text{ext}} \approx \frac{2^p y(h/2) - y(h)}{2^p - 1}, \qquad R_{k,j} = \frac{2^j R_{k, j-1} - R_{k-1, j-1}}{2^j - 1} \text{ (Euler)}$$

Rumus pertama menggabungkan dua hasil ODE di titik waktu $t$ yang sama dari langkah $h$ dan $h/2$ sesuai orde global metodenya (Euler $p = 1$, Heun $p = 2$, RK4 $p = 4$). Apabila disusun menjadi tabel ekstrapolasi berulang berbasis Metode Euler, faktor pengali tiap kolom wajib memakai $2^j$ ($2, 4, 8, \dots$) bukan $4^j$. Hal ini terjadi karena deret error Metode Euler memuat seluruh pangkat $h$ ($h, h^2, h^3, \dots$), bukan pangkat genap saja seperti Trapesium.

### 5.2 Konversi ODE Orde Tinggi & Sistem ODE Orde Satu
$$y_1 = y, \quad y_2 = y' \qquad \Longrightarrow \qquad \frac{dy_1}{dt} = y_2, \quad \frac{dy_2}{dt} = f(t, y_1, y_2), \qquad \frac{d\mathbf{y}}{dt} = \mathbf{f}(t, \mathbf{y})$$

Satu ODE orde-$n$ diubah menjadi sistem berisi $n$ buah ODE orde satu dengan mendefinisikan variabel baru untuk setiap turunan kecuali yang tertinggi, lengkap dengan $n$ kondisi awal. Metode Euler maupun RK4 kemudian dapat langsung dijalankan pada sistem vektor tersebut untuk memodelkan persamaan yang saling bergantung seperti osilator maupun Lotka-Volterra. Aturan wajibnya, seluruh kemiringan atau turunan harus dihitung pada titik waktu yang sama sebelum nilai variabel diperbarui secara serentak.

### 5.3 Metode Implisit untuk _Stiff ODE_
- **_Backward Euler_ (BDF1):** $\displaystyle y_{n+1} = y_n + h\,f(t_{n+1}, y_{n+1}) \qquad \left(\text{jika } y' = ay + b \implies y_{n+1} = \frac{y_n + hb}{1 - ha}\right)$
- **Trapesium Implisit:** $\displaystyle y_{n+1} = y_n + \frac{h}{2}\left[f(t_n, y_n) + f(t_{n+1}, y_{n+1})\right]$
- **BDF2:** $\displaystyle y_{n+1} = \frac{4}{3}y_n - \frac{1}{3}y_{n-1} + \frac{2h}{3}f(t_{n+1}, y_{n+1})$

Metode implisit mengevaluasi kemiringan pada titik baru $(t_{n+1}, y_{n+1})$ sehingga tetap stabil meskipun memakai langkah $h$ besar pada _stiff ODE_. Karena $y_{n+1}$ muncul di kedua ruas, persamaannya harus diselesaikan secara aljabar (jika linear) atau iterasi Newton-Raphson (jika tak linear). _Backward Euler_ dan _BDF2_ bersifat A-stabil sekaligus L-stabil sehingga meredam komponen cepat dengan mulus, sedangkan Trapesium Implisit tidak L-stabil sehingga dapat berosilasi jika $h$ terlalu besar.

---

## Bab 6: Persamaan Diferensial Parsial (PDE)

### 6.1 Klasifikasi PDE Linear Orde Dua
$$A\frac{\partial^2 u}{\partial x^2} + B\frac{\partial^2 u}{\partial x \partial y} + C\frac{\partial^2 u}{\partial y^2} + D = 0, \qquad \Delta = B^2 - 4AC$$

Tanda nilai diskriminan $\Delta$ mengelompokkan PDE linear orde dua menjadi tiga jenis: **eliptik** ($\Delta < 0$, contohnya Laplace), **parabolik** ($\Delta = 0$, contohnya persamaan panas), dan **hiperbolik** ($\Delta > 0$, contohnya gelombang). Klasifikasi ini menentukan sifat fisis solusi apakah menggambarkan keseimbangan tunak, proses difusi, atau perambatan getaran. Selain itu, jenis PDE langsung menentukan kebutuhan syarat awal serta metode numerik yang sesuai.

### 6.2 _Initial Value_ dan _Boundary Value_
- **_Initial Value_:** $u(x, 0) = f(x)$ _(dan $u_t(x, 0) = g(x)$ khusus hiperbolik)_
- **_Boundary Value_:** $\text{Dirichlet: } u(0, t) = A, \qquad \text{Neumann: } u_x(0, t) = 0, \qquad \text{Robin: } au + b u_x = c$

Syarat awal menetapkan profil sistem di seluruh ruang pada $t = 0$ (tidak dipakai pada eliptik, butuh $1$ syarat pada parabolik, dan $2$ syarat pada hiperbolik). Syarat batas selalu diperlukan pada setiap jenis PDE untuk mengunci nilai atau gradien fungsi di ujung-ujung domain ruang agar solusinya tunggal. Kondisi Dirichlet mengunci nilai fungsi secara langsung, Neumann mengunci laju/fluks di batas, sedangkan Robin menggabungkan keduanya.

### 6.3 _Finite Difference_ Turunan Kedua Ruang
$$\frac{\partial^2 u}{\partial x^2} \approx \frac{u_{i+1} - 2u_i + u_{i-1}}{\Delta x^2}, \qquad \text{error } \mathcal{O}(\Delta x^2)$$

Rumus selisih tengah orde dua ini mengubah turunan ruang kedua pada PDE menjadi operasi aritmetika berkoefisien $1, -2, 1$ menggunakan dua titik tetangga kiri dan kanan. Secara fisis, pembilangnya membandingkan suhu titik tengah terhadap rata-rata suhu kedua tetangganya untuk menentukan apakah titik tersebut akan mendingin atau menghangat. Keakuratannya berorde $\mathcal{O}(\Delta x^2)$, sehingga memperkecil jarak grid $\Delta x$ setengahnya akan memangkas error menjadi seperempatnya.

### 6.4 Persamaan Panas 1D Eksplisit (_1D Heat Equation_) & Kestabilan
$$\frac{\partial u}{\partial t} = \alpha \frac{\partial^2 u}{\partial x^2} \qquad \Longrightarrow \qquad u_i^{n+1} = u_i^n + r\left(u_{i+1}^n - 2u_i^n + u_{i-1}^n\right)$$
$$r = \frac{\alpha \Delta t}{\Delta x^2} \le \frac{1}{2} \iff \Delta t \le \frac{\Delta x^2}{2\alpha}$$

Skema eksplisit ini menggabungkan _forward difference_ untuk waktu dan _central difference_ untuk ruang guna menghitung suhu di langkah waktu berikutnya ($n+1$) dari tiga titik tetangga pada waktu sebelumnya ($n$). Agar bobot titik tengah $(1 - 2r)$ tidak bernilai negatif dan memicu osilasi meledak, bilangan difusi $r$ wajib memenuhi syarat kestabilan $r \le 0,5$. Konsekuensinya, memperkecil $\Delta x$ setengahnya memaksa $\Delta t$ maksimum menyusut menjadi seperempatnya sehingga biaya komputasi meningkat delapan kali lipat.
