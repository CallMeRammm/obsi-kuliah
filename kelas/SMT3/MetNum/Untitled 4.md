Python

```
import math

# Soal 1: dy/dt = t + y, y(0) = 1, h = 0.2, cari y(0.4) dengan Euler dan Heun, dan y(0.4) dengan RK4 (2 langkah atau 1 langkah h=0.4? Mari cek h=0.2 untuk 2 langkah Euler & Heun, dan 1 langkah h=0.4 untuk RK4!)
def f1(t, y):
    return t + y

exact_02 = 2 * math.exp(0.2) - 0.2 - 1
exact_04 = 2 * math.exp(0.4) - 0.4 - 1

# Euler h=0.2, 2 steps
y_e1 = 1 + 0.2 * f1(0, 1)
y_e2 = y_e1 + 0.2 * f1(0.2, y_e1)

# Heun h=0.2, 2 steps
k1_1 = f1(0, 1)
y_pred1 = 1 + 0.2 * k1_1
k2_1 = f1(0.2, y_pred1)
y_h1 = 1 + 0.1 * (k1_1 + k2_1)

k1_2 = f1(0.2, y_h1)
y_pred2 = y_h1 + 0.2 * k1_2
k2_2 = f1(0.4, y_pred2)
y_h2 = y_h1 + 0.1 * (k1_2 + k2_2)

# RK4 h=0.4, 1 step
h = 0.4
rk1 = f1(0, 1)
rk2 = f1(0 + h/2, 1 + (h/2)*rk1)
rk3 = f1(0 + h/2, 1 + (h/2)*rk2)
rk4 = f1(0 + h, 1 + h*rk3)
y_rk4 = 1 + (h/6)*(rk1 + 2*rk2 + 2*rk3 + rk4)

print("Soal 1:")
print(f"Exact(0.2)={exact_02:.6f}, Exact(0.4)={exact_04:.6f}")
print(f"Euler: y1={y_e1:.6f}, y2={y_e2:.6f}, err={abs(y_e2 - exact_04):.6f}")
print(f"Heun: k1_1={k1_1:.6f}, y_pred1={y_pred1:.6f}, k2_1={k2_1:.6f}, y1={y_h1:.6f}")
print(f"      k1_2={k1_2:.6f}, y_pred2={y_pred2:.6f}, k2_2={k2_2:.6f}, y2={y_h2:.6f}, err={abs(y_h2 - exact_04):.6f}")
print(f"RK4 (h=0.4): k1={rk1:.6f}, k2={rk2:.6f}, k3={rk3:.6f}, k4={rk4:.6f}, y(0.4)={y_rk4:.6f}, err={abs(y_rk4 - exact_04):.6f}")

# Soal 2: Taylor Orde 2 pada dy/dt = t^2 - y, y(0) = 1, h = 0.1, sampai t = 0.2
# f(t,y) = t^2 - y -> df/dt = 2t, df/dy = -1 -> y'' = 2t + (-1)(t^2 - y) = 2t - t^2 + y
# Exact: y(t) = t^2 - 2t + 2 - e^(-t)
def exact2(t):
    return t**2 - 2*t + 2 - math.exp(-t)

t0, y0 = 0.0, 1.0
h2 = 0.1
yp0 = t0**2 - y0
ypp0 = 2*t0 - t0**2 + y0
y_t1 = y0 + h2*yp0 + 0.5*(h2**2)*ypp0

t1 = 0.1
yp1 = t1**2 - y_t1
ypp1 = 2*t1 - t1**2 + y_t1
y_t2 = y_t1 + h2*yp1 + 0.5*(h2**2)*ypp1

print("\nSoal 2:")
print(f"t=0: yp={yp0:.6f}, ypp={ypp0:.6f} -> y1={y_t1:.6f}")
print(f"t=0.1: yp={yp1:.6f}, ypp={ypp1:.6f} -> y2={y_t2:.6f}")
print(f"Exact(0.2)={exact2(0.2):.6f}, err={abs(y_t2 - exact2(0.2)):.6f}")

# Soal 3: Kestabilan Euler pada y' = -25y + 50, y(0) = 0 (Eksak: y(t) = 2(1 - e^(-25t)))
# lambda = 25 -> h_max = 2/25 = 0.08
# Test h = 0.1 (tidak stabil) vs h = 0.05 (stabil) untuk 3 langkah
def euler_stiff(h_val, steps=3):
    y = 0.0
    res = []
    for _ in range(steps):
        y = y + h_val * (-25*y + 50)
        res.append(y)
    return res

print("\nSoal 3:")
print("h=0.1:", euler_stiff(0.1))
print("h=0.05:", euler_stiff(0.05))
print("Exact at t=0.15:", 2*(1 - math.exp(-25*0.15)))

```

Output kode

```
Soal 1:
Exact(0.2)=1.242806, Exact(0.4)=1.583649
Euler: y1=1.200000, y2=1.480000, err=0.103649
Heun: k1_1=1.000000, y_pred1=1.200000, k2_1=1.400000, y1=1.240000
      k1_2=1.440000, y_pred2=1.528000, k2_2=1.928000, y2=1.576800, err=0.006849
RK4 (h=0.4): k1=1.000000, k2=1.400000, k3=1.480000, k4=1.992000, y(0.4)=1.583467, err=0.000183

Soal 2:
t=0: yp=-1.000000, ypp=1.000000 -> y1=0.905000
t=0.1: yp=-0.895000, ypp=1.095000 -> y2=0.820975
Exact(0.2)=0.821269, err=0.000294

Soal 3:
h=0.1: [5.0, -2.5, 8.75]
h=0.05: [2.5, 1.875, 2.03125]
Exact at t=0.15: 1.9529645082879818

```

# Bab 4: Persamaan Diferensial Biasa I — Euler, Heun, Taylor, dan Runge-Kutta

Bab ini membahas cara menyelesaikan Persamaan Diferensial Biasa (ODE) secara numerik langkah demi langkah ketika rumus solusi eksaknya sulit atau mustahil ditemukan.

  

## 4.1 Dari Turunan dan Integral ke ODE

### Konsep Subbab

Persamaan Diferensial Biasa (_Ordinary Differential Equation_, ODE) adalah persamaan yang memuat turunan fungsi terhadap satu variabel bebas, misalnya waktu $t$. Jika persamaan tersebut dilengkapi dengan satu nilai awal $y(t_0) = y_0$, persoalannya disebut _Initial Value Problem_ (IVP) yang memiliki satu solusi tunggal. Karena banyak ODE tidak bisa dipecahkan dengan rumus kalkulus biasa, kita menyelesaikannya secara numerik dengan mengikuti arah kemiringan kurva langkah demi langkah.

  

### Penjelasan Sederhana

Perbedaan mendasar antara soal turunan, integral, dan ODE dengan kondisi awal dapat dilihat pada perbandingan berikut:

  

|**Aspek**|**Soal Turunan**|**Soal Integral**|**Soal ODE + Kondisi Awal (IVP)**|
|---|---|---|---|
|**Yang diketahui**|Posisi $s(t)$|Kecepatan $v(t)$|Laju $\frac{dy}{dt} = f(t, y)$ dan nilai awal $y(t_0) = y_0$|
|**Yang dicari**|Kecepatan $v(t) = \frac{ds}{dt}$|Keluarga fungsi $s(t) + C$|Satu kurva solusi tunggal $y(t)$|
|**Konstanta $C$**|Hilang|Muncul ($C$ bebas)|Terkunci oleh kondisi awal|

- **Bentuk Umum IVP Orde Satu:**
    
    $$\frac{dy}{dt} = f(t, y), \qquad y(t_0) = y_0$$
    
    Fungsi $f(t, y)$ berperan sebagai **aturan kemiringan** yang memberi tahu arah gerak solusi di setiap titik $(t, y)$.
    
- **Mengapa perlu cara numerik?** Persamaan seperti $\frac{dy}{dt} = t^2 + y^2$ tidak memiliki solusi dalam bentuk fungsi dasar, sehingga solusinya harus ditelusuri langkah demi langkah dengan ukuran langkah $h$ (_step size_).
    

### Contoh Soal (Contoh 4.3 Modul)

**Soal:** Kecepatan mobil adalah $\frac{ds}{dt} = 6t + 2\text{ m/s}$ dengan posisi awal $s(0) = 5\text{ meter}$. Tentukan $s(t)$ dan posisi pada $t = 2\text{ detik}$.

  

**Penyelesaian:**

  

1. Integralkan persamaan kecepatan: $s(t) = \int (6t + 2)\,dt = 3t^2 + 2t + C$.
    
2. Masukkan kondisi awal $s(0) = 5$: $3(0)^2 + 2(0) + C = 5 \implies C = 5$.
    
3. Substitusikan $t = 2$: $s(2) = 3(2)^2 + 2(2) + 5 = 21\text{ meter}$.
    

**Hasil Akhir:** $s(t) = 3t^2 + 2t + 5$ dan $s(2) = 21\text{ meter}$.

  

## 4.2 Metode Euler

### Konsep Subbab

Metode Euler adalah metode numerik paling sederhana untuk menyelesaikan ODE dengan cara menaksir titik berikutnya menggunakan garis lurus searah kemiringan di titik saat ini. Rumusnya diturunkan langsung dari hampiran _forward difference_ pada Bab 1. Meskipun sangat mudah dihitung, metode ini hanya memakai kemiringan di awal langkah sehingga kurang teliti jika ukuran langkah $h$ besar.

  

### Penjelasan Sederhana

Bayangkan kamu berjalan di dalam kabut: kamu melihat arah kemiringan tanah tepat di bawah kakimu saat ini, lalu melangkah lurus sejauh $h$ mengikuti arah tersebut.

  

- **Rumus Metode Euler:**
    
    $$y_{i+1} = y_i + h \cdot f(t_i, y_i), \qquad t_{i+1} = t_i + h$$
    
    _(Artinya: $\text{nilai baru} = \text{nilai sekarang} + \text{langkah} \times \text{kemiringan sekarang}$)_.
    

### Contoh Soal (Contoh 4.5 Modul)

**Soal:** Selesaikan $\frac{dy}{dt} = y$, dengan kondisi awal $y(0) = 1$, menggunakan Metode Euler ($h = 0,1$) untuk mencari $y(0,2)$. Bandingkan dengan nilai eksak $y = e^{0,2} \approx 1,221403$.

  

**Penyelesaian:**

  

1. **Langkah 1 ($t = 0 \to 0,1$):** Kemiringan awal $f(0, 1) = 1$, sehingga:
    
    $$y_1 = 1 + 0,1(1) = 1,1$$
    
2. **Langkah 2 ($t = 0,1 \to 0,2$):** Kemiringan baru $f(0,1;\; 1,1) = 1,1$, sehingga:
    
    $$y_2 = 1,1 + 0,1(1,1) = 1,21$$
    
3. **Hitung error:** $\vert{}1,21 - 1,221403\vert{} = 0,0114$.
    

**Hasil Akhir:** $y(0,2) \approx 1,21$ (error $0,0114$).

  

## 4.3 Metode Heun (_Modified Euler_)

### Konsep Subbab

Metode Heun memperbaiki kelemahan Metode Euler dengan cara merata-ratakan kemiringan di awal langkah dan kemiringan di akhir langkah, meniru gagasan Aturan Trapesium. Karena nilai titik akhir belum diketahui, metode ini menggunakan dua tahap: menebak nilai akhir dengan Euler (_predictor_), lalu mengoreksinya dengan rata-rata dua kemiringan (_corrector_). Akurasinya jauh lebih tinggi daripada Euler dengan biaya dua kali evaluasi fungsi per langkah.

  

### Penjelasan Sederhana

Dalam setiap satu langkah dari $t_i$ ke $t_{i+1} = t_i + h$, lakukan dua tahap berurutan:

  

1. **Tahap Prediksi (_Predictor_):** Tebak nilai sementara $\tilde{y}_{i+1}$ menggunakan rumus Euler biasa:
    
    $$\tilde{y}_{i+1} = y_i + h \cdot f(t_i, y_i)$$
    
2. **Tahap Koreksi (_Corrector_):** Hitung kemiringan di titik tebakan tersebut, lalu ambil rata-rata kemiringan awal ($k_1$) dan akhir ($k_2$):
    
    $$y_{i+1} = y_i + \frac{h}{2}\left[f(t_i, y_i) + f(t_{i+1}, \tilde{y}_{i+1})\right]$$
    

### Contoh Soal (Contoh 4.6 Modul)

**Soal:** Selesaikan soal yang sama ($y' = y$, $y(0) = 1$, $h = 0,1$) untuk mencari $y(0,2)$ menggunakan Metode Heun.

  

**Penyelesaian:**

  

1. **Langkah 1 ($t = 0 \to 0,1$):**
    
    - Kemiringan awal: $k_1 = f(0, 1) = 1$
        
    - Tebakan Euler: $\tilde{y}_1 = 1 + 0,1(1) = 1,1$
        
    - Kemiringan akhir: $k_2 = f(0,1;\; 1,1) = 1,1$
        
    - Koreksi nilai $y_1$: $y_1 = 1 + \frac{0,1}{2}(1 + 1,1) = 1 + 0,05(2,1) = 1,105$
        
2. **Langkah 2 ($t = 0,1 \to 0,2$):**
    
    - Kemiringan awal: $k_1 = f(0,1;\; 1,105) = 1,105$
        
    - Tebakan Euler: $\tilde{y}_2 = 1,105 + 0,1(1,105) = 1,2155$
        
    - Kemiringan akhir: $k_2 = f(0,2;\; 1,2155) = 1,2155$
        
    - Koreksi nilai $y_2$: $y_2 = 1,105 + \frac{0,1}{2}(1,105 + 1,2155) = 1,221025$
        

**Hasil Akhir:** $y(0,2) \approx 1,221025$ dengan error hanya $0,000378$ (sekitar $30$ kali lebih kecil daripada Metode Euler).

  

## 4.4 Error dan Kestabilan

### Konsep Subbab

Subbab ini membedakan antara kesalahan pada satu langkah tunggal (_local error_) dan akumulasi kesalahan setelah banyak langkah (_global error_). Selain akurasi, suatu metode numerik juga harus **stabil** agar error tidak membesar tak terkendali. Untuk Metode Euler maju, kestabilan hanya terjamin jika ukuran langkah $h$ dipilih cukup kecil.

  

### Penjelasan Sederhana

- **Local Error vs Global Error:**
    
    - _Local error_ adalah kesalahan dalam **satu langkah** saja (dengan anggapan titik awalnya eksak).
        
    - _Global error_ adalah **total kesalahan yang menumpuk** setelah $\sim 1/h$ langkah, sehingga ordenya turun satu tingkat dari _local error_:
        
    
    |**Metode**|**Local Error**|**Global Error**|**Efek Jika h→h/2h \to h/2h→h/2**|
    |---|---|---|---|
    |**Euler**|$\mathcal{O}(h^2)$|$\mathcal{O}(h)$|Error turun menjadi $\frac{1}{2}$ kali|
    |**Heun**|$\mathcal{O}(h^3)$|$\mathcal{O}(h^2)$|Error turun menjadi $\frac{1}{4}$ kali|
    
- **Syarat Kestabilan Metode Euler:** Untuk persamaan peluruhan $y' = -\lambda y$ (dengan $\lambda > 0$), satu langkah Euler mengalikan nilai $y$ dengan faktor $(1 - \lambda h)$. Agar tidak meledak (berayun makin besar), nilai mutlak faktor pengali ini harus $\le 1$:
    
    $$\vert{}1 - \lambda h\vert{} \le 1 \iff h \le \frac{2}{\lambda}$$
    
    Metode Euler maju bersifat **stabil bersyarat** (_conditional stability_): hanya stabil bila $h \le 2/\lambda$. Ingat juga prinsip penting: **stabil tidak selalu berarti akurat**.
    

### Contoh Soal (Contoh 4.7 Modul)

**Soal:** Selesaikan $y' = -10y$, $y(0) = 1$ (solusi eksak $y = e^{-10t}$) dengan Metode Euler untuk $h = 0,3$ dan $h = 0,1$.

  

**Penyelesaian:**

  

1. **Batas syarat stabil:** Dengan $\lambda = 10$, syarat stabilnya adalah $h \le \frac{2}{10} = 0,2$.
    
2. **Uji $h = 0,3$ (melanggar batas stabil):** Faktor pengali $1 - 10(0,3) = -2$, sehingga nilai $y$ berturut-turut menjadi $1,\; -2,\; 4,\; -8$ (berayun dan meledak menjauhi $0$).
    
3. **Uji $h = 0,1$ (memenuhi batas stabil):** Faktor pengali $1 - 10(0,1) = 0$, sehingga nilai $y$ berturut-turut menjadi $1,\; 0,\; 0,\; 0$ (tidak meledak, tetapi langsung nol padahal eksaknya $0,3679;\; 0,1353;\; 0,0498$).
    

**Hasil Akhir:** $h = 0,3$ tidak stabil (meledak), sedangkan $h = 0,1$ stabil tetapi tidak akurat.

  

## 4.5 Metode Deret Taylor

### Konsep Subbab

Metode Deret Taylor membangun rumus ODE dari ekspansi polinomial Taylor di sekitar titik saat ini, yang membuktikan bahwa Metode Euler hanyalah deret Taylor yang dipotong pada turunan pertama. Menambahkan suku turunan kedua menghasilkan **Metode Taylor Orde Dua** yang jauh lebih teliti. Namun, metode ini memerlukan perhitungan turunan parsial secara analitik yang menjadi rumit apabila fungsi $f(t, y)$ kompleks.

  

### Penjelasan Sederhana

- **Rumus Metode Taylor Orde Dua:**
    
    $$y_{i+1} = y_i + h\,y'_i + \frac{h^2}{2}\,y''_i$$
    
- **Cara Mencari Turunan Kedua ($y''$):** Karena $y' = f(t, y)$ bergantung pada $t$ sekaligus $y$, gunakan aturan rantai (turunan total):
    
    $$y'' = \frac{d}{dt}f(t, y) = \frac{\partial f}{\partial t} + \frac{\partial f}{\partial y} \cdot f(t, y)$$
    
    _(Turunan parsial $\partial f/\partial t$ menurunkan terhadap $t$ dengan menganggap $y$ konstanta, dan sebaliknya)_.
    

### Contoh Soal (Contoh 4.8 Modul)

**Soal:** Selesaikan $y' = y$, $y(0) = 1$ dengan Metode Taylor orde dua ($h = 0,1$) sampai $t = 0,2$.

  

**Penyelesaian:**

  

1. Diketahui $f(t, y) = y$. Hitung turunan parsialnya: $\frac{\partial f}{\partial t} = 0$ dan $\frac{\partial f}{\partial y} = 1$.
    
2. Substitusikan ke rumus $y''$: $y'' = 0 + 1 \cdot y = y$.
    
3. Susun rumus pembaruan untuk $h = 0,1$:
    
    $$y_{i+1} = y_i + 0,1y_i + \frac{(0,1)^2}{2}y_i = 1,105\,y_i$$
    
4. Hitung dua langkah:
    
    - $y_1 = 1,105(1) = 1,105$
        
    - $y_2 = 1,105(1,105) = 1,221025$
        

**Hasil Akhir:** $y(0,2) \approx 1,221025$ (identik dengan hasil Metode Heun pada Contoh 4.6).

  

## 4.6 Metode _Finite Difference_

### Konsep Subbab

Metode _Finite Difference_ (beda hingga) menghampiri turunan fungsi menggunakan selisih nilai di titik-titik diskret tanpa memakai limit. Penggunaan titik di kiri dan kanan secara simetris (_central difference_) menghasilkan hampiran yang lebih akurat ($\mathcal{O}(h^2)$) daripada hanya satu sisi. Selain untuk turunan pertama, rumus selisih tengah juga dipakai untuk menghampiri turunan kedua dan ketiga yang menjadi kunci penyelesaian Persamaan Diferensial Parsial (Bab 6).

  

### Penjelasan Sederhana

- **Tiga Jenis Hampiran Turunan Pertama ($\frac{dy}{dt}$):**
    

|**Jenis**|**Rumus Hampiran**|**Orde Error**|**Bentuk Skema ODE**|
|---|---|---|---|
|**Forward** (Maju)|$\frac{y_{i+1} - y_i}{h}$|$\mathcal{O}(h)$|$y_{i+1} = y_i + h\,f(t_i, y_i)$ (Euler maju)|
|**Backward** (Mundur)|$\frac{y_i - y_{i-1}}{h}$|$\mathcal{O}(h)$|$y_{i+1} = y_i + h\,f(t_{i+1}, y_{i+1})$ (Euler mundur)|
|**Central** (Tengah)|$\frac{y_{i+1} - y_{i-1}}{2h}$|$\mathcal{O}(h^2)$|$y_{i+1} = y_{i-1} + 2h\,f(t_i, y_i)$ (_Leapfrog_)|

_(Catatan: Skema leapfrog membutuhkan 2 titik awal, sehingga $y_1$ harus dicari dulu dengan Euler. Selain itu, leapfrog **tidak stabil** untuk persamaan peluruhan seperti $y' = -2y$)_.

  

- **Hampiran Selisih Tengah untuk Turunan Orde Tinggi:**
    
    - **Turunan kedua:** $\frac{d^2y}{dt^2} \approx \frac{y_{i+1} - 2y_i + y_{i-1}}{h^2}$
        
    - **Turunan ketiga:** $\left.\frac{d^3y}{dx^3}\right\vert{}_i \approx \frac{-y_{i+2} + 2y_{i+1} - 2y_{i-1} + y_{i-2}}{2h^3}$
        

### Contoh Soal (Contoh 4.9 Modul)

**Soal:** Selesaikan $y' = y$, $y(0) = 1$ dengan _central difference_ (_leapfrog_), $h = 0,1$, untuk mencari $y(0,2)$.

  

**Penyelesaian:**

  

1. Cari $y_1$ terlebih dahulu dengan Euler karena di awal hanya diketahui $y_0 = 1$:
    
    $$y_1 = 1 + 0,1(1) = 1,1$$
    
2. Gunakan rumus _central difference_ ($y_2 = y_0 + 2h\,f(t_1, y_1)$):
    
    $$y_2 = 1 + 2(0,1)(1,1) = 1 + 0,22 = 1,22$$
    

**Hasil Akhir:** $y(0,2) \approx 1,22$ (error $0,0014$, jauh lebih kecil daripada Euler yang menghasilkan $1,21$).

  

## 4.7 Metode Runge-Kutta

### Konsep Subbab

Metode Runge-Kutta (RK) dirancang untuk menyamai ketelitian Metode Taylor orde tinggi tanpa perlu menghitung turunan parsial yang rumit. Caranya adalah menghitung beberapa nilai kemiringan antara di dalam satu selang langkah, lalu mengambil rata-rata berbobotnya. **Runge-Kutta Orde Empat (RK4)** adalah standar paling populer dalam praktik rekayasa karena memberikan keseimbangan terbaik antara akurasi sangat tinggi ($\mathcal{O}(h^4)$) dan biaya komputasi.

  

### Penjelasan Sederhana

- **Keluarga Runge-Kutta:** RK1 identik dengan Euler ($1$ evaluasi/langkah), RK2 identik dengan Heun ($2$ evaluasi/langkah), dan **RK4** adalah _sweet spot_ berorde global $\mathcal{O}(h^4)$ ($4$ evaluasi/langkah).
    
- **Rumus Runge-Kutta Orde Empat (RK4):** Meniru pola bobot Aturan Simpson ($1 : 4 : 1$, dengan titik tengah ditebak dua kali sehingga bobotnya $1 : 2 : 2 : 1$):
    
    1. $k_1 = f(t_i,\; y_i)$ _(kemiringan di awal)_
        
    2. $k_2 = f\left(t_i + \frac{h}{2},\; y_i + \frac{h}{2}k_1\right)$ _(kemiringan di tengah memakai $k_1$)_
        
    3. $k_3 = f\left(t_i + \frac{h}{2},\; y_i + \frac{h}{2}k_2\right)$ _(kemiringan di tengah diperbaiki memakai $k_2$)_
        
    4. $k_4 = f(t_i + h,\; y_i + h\,k_3)$ _(kemiringan di akhir memakai $k_3$)_
        
    5. **Pembaruan nilai:**
        
        $$y_{i+1} = y_i + \frac{h}{6}\left(k_1 + 2k_2 + 2k_3 + k_4\right)$$
        

### Contoh Soal (Contoh 4.10 Modul)

**Soal:** Selesaikan $y' = y$, $y(0) = 1$ dengan RK4 menggunakan $h = 0,2$ dalam **satu langkah** saja.

  

**Penyelesaian:**

Diketahui $t_0 = 0$, $y_0 = 1$, $h = 0,2$, dan $f(t, y) = y$:

  

1. $k_1 = f(0,\; 1) = 1$
    
2. $k_2 = f(0,1;\; 1 + 0,1 \cdot 1) = f(0,1;\; 1,1) = 1,1$
    
3. $k_3 = f(0,1;\; 1 + 0,1 \cdot 1,1) = f(0,1;\; 1,11) = 1,11$
    
4. $k_4 = f(0,2;\; 1 + 0,2 \cdot 1,11) = f(0,2;\; 1,222) = 1,222$
    
5. Hitung $y_1$:
    
    $$y_1 = 1 + \frac{0,2}{6}\left[1 + 2(1,1) + 2(1,11) + 1,222\right] = 1 + \frac{0,2}{6}(6,642) = 1,2214$$
    

**Hasil Akhir:** $y(0,2) \approx 1,221400$ dengan error super kecil $2,8 \times 10^{-6}$ hanya dalam satu langkah (untuk menyaingi akurasi ini, Metode Euler butuh sekitar $650.000$ langkah!).

  

## Latihan Soal Tingkat Menengah (Bab 4) & Pembahasan Runtut

### Soal 1: Perbandingan Euler, Heun, dan RK4 pada ODE Tak-Otonom

Diberikan _Initial Value Problem_ berikut:

  

$$\frac{dy}{dt} = t + y, \qquad y(0) = 1$$

Diketahui nilai eksaknya pada $t = 0,4$ adalah $y(0,4) = 2e^{0,4} - 1,4 \approx 1,583649$.

  

1. Hitung hampiran $y(0,4)$ menggunakan **Metode Euler** dengan $h = 0,2$ ($2$ langkah).
    
2. Hitung hampiran $y(0,4)$ menggunakan **Metode Heun** dengan $h = 0,2$ ($2$ langkah).
    
3. Hitung hampiran $y(0,4)$ menggunakan **Metode RK4** dengan $h = 0,4$ ($1$ langkah), lalu bandingkan error ketiganya!
    

#### Pembahasan Runtut Soal 1

1. **Metode Euler ($h = 0,2$, 2 langkah):**
    
    - **Langkah 1 ($t_0 = 0 \to t_1 = 0,2$):**
        
        $$y_1 = 1 + 0,2 \cdot f(0,\; 1) = 1 + 0,2(0 + 1) = 1,200000$$
        
    - **Langkah 2 ($t_1 = 0,2 \to t_2 = 0,4$):**
        
        $$y_2 = 1,2 + 0,2 \cdot f(0,2;\; 1,2) = 1,2 + 0,2(0,2 + 1,2) = 1,2 + 0,28 = 1,480000$$
        
    - Error Euler: $\vert{}1,480000 - 1,583649\vert{} = 0,103649$.
        
2. **Metode Heun ($h = 0,2$, 2 langkah):**
    
    - **Langkah 1 ($t_0 = 0 \to t_1 = 0,2$):**
        
        - $k_1 = f(0,\; 1) = 0 + 1 = 1$
            
        - $\tilde{y}_1 = 1 + 0,2(1) = 1,2$
            
        - $k_2 = f(0,2;\; 1,2) = 0,2 + 1,2 = 1,4$
            
        - $y_1 = 1 + \frac{0,2}{2}(1 + 1,4) = 1 + 0,1(2,4) = 1,240000$
            
    - **Langkah 2 ($t_1 = 0,2 \to t_2 = 0,4$):**
        
        - $k_1 = f(0,2;\; 1,24) = 0,2 + 1,24 = 1,44$
            
        - $\tilde{y}_2 = 1,24 + 0,2(1,44) = 1,528$
            
        - $k_2 = f(0,4;\; 1,528) = 0,4 + 1,528 = 1,928$
            
        - $y_2 = 1,24 + \frac{0,2}{2}(1,44 + 1,928) = 1,24 + 0,1(3,368) = 1,576800$
            
    - Error Heun: $\vert{}1,576800 - 1,583649\vert{} = 0,006849$ ($15\times$ lebih teliti dari Euler).
        
3. **Metode RK4 ($h = 0,4$, 1 langkah tunggal dari $t_0 = 0, y_0 = 1$):**
    
    - $k_1 = f(0,\; 1) = 0 + 1 = 1,000000$
        
    - $k_2 = f(0 + 0,2;\; 1 + 0,2(1)) = f(0,2;\; 1,2) = 0,2 + 1,2 = 1,400000$
        
    - $k_3 = f(0 + 0,2;\; 1 + 0,2(1,4)) = f(0,2;\; 1,28) = 0,2 + 1,28 = 1,480000$
        
    - $k_4 = f(0 + 0,4;\; 1 + 0,4(1,48)) = f(0,4;\; 1,592) = 0,4 + 1,592 = 1,992000$
        
    - Pembaruan akhir:
        
        $$y(0,4) \approx 1 + \frac{0,4}{6}\left[1 + 2(1,4) + 2(1,48) + 1,992\right] = 1 + \frac{0,4}{6}(8,752) = 1,583467$$
        
    - Error RK4: $\vert{}1,583467 - 1,583649\vert{} = 0,000183$ (paling akurat meskipun hanya memakai $1$ langkah dengan total $4$ evaluasi fungsi, sama dengan total evaluasi Heun $2$ langkah).
        

### Soal 2: Metode Deret Taylor Orde Dua dengan Turunan Parsial

Selesaikan masalah nilai awal berikut menggunakan **Metode Deret Taylor Orde Dua** dengan ukuran langkah $h = 0,1$ untuk mencari hampiran $y(0,2)$:

  

$$\frac{dy}{dt} = t^2 - y, \qquad y(0) = 1$$

Bandingkan hasilnya dengan nilai eksak $y(0,2) = (0,2)^2 - 2(0,2) + 2 - e^{-0,2} \approx 0,821269$.

  

#### Pembahasan Runtut Soal 2

1. **Turunkan rumus $y''$ menggunakan turunan total:** Diketahui $y' = f(t, y) = t^2 - y$. Hitung turunan parsialnya:
    
    $$\frac{\partial f}{\partial t} = 2t \qquad \text{dan} \qquad \frac{\partial f}{\partial y} = -1$$
    
    Masukkan ke dalam rumus $y'' = \frac{\partial f}{\partial t} + \frac{\partial f}{\partial y} \cdot f(t, y)$:
    
    $$y'' = 2t + (-1)(t^2 - y) = 2t - t^2 + y$$
    
2. **Langkah 1 ($t_0 = 0 \to t_1 = 0,1$, dengan $y_0 = 1$):**
    
    - $y'_0 = 0^2 - 1 = -1$
        
    - $y''_0 = 2(0) - 0^2 + 1 = 1$
        
    - $y_1 = 1 + 0,1(-1) + \frac{(0,1)^2}{2}(1) = 1 - 0,1 + 0,005 = 0,905000$
        
3. **Langkah 2 ($t_1 = 0,1 \to t_2 = 0,2$, dengan $y_1 = 0,905$):**
    
    - $y'_1 = (0,1)^2 - 0,905 = 0,01 - 0,905 = -0,895000$
        
    - $y''_1 = 2(0,1) - (0,1)^2 + 0,905 = 0,2 - 0,01 + 0,905 = 1,095000$
        
    - $y_2 = 0,905 + 0,1(-0,895) + \frac{(0,1)^2}{2}(1,095) = 0,905 - 0,0895 + 0,005475 = 0,820975$
        
4. **Error Mutlak:** $\vert{}0,820975 - 0,821269\vert{} = 0,000294$.
    

### Soal 3: Analisis Kestabilan Metode Euler

Sebuah rangkaian listrik memenuhi persamaan diferensial:

  

$$\frac{dy}{dt} = -25y + 50, \qquad y(0) = 0$$

1. Tentukan ukuran langkah maksimum $h_{\text{maks}}$ agar **Metode Euler maju** stabil pada persamaan tersebut.
    
2. Hitung $3$ langkah pertama Metode Euler apabila dipilih $h = 0,1$ dan bandingkan perilakunya jika dipilih $h = 0,05$.
    

#### Pembahasan Runtut Soal 3

1. **Menentukan Batas Kestabilan ($h_{\text{maks}}$):** Koefisien peluruhan pada suku $-25y$ adalah $\lambda = 25$. Berdasarkan syarat kestabilan Euler $h \le \frac{2}{\lambda}$:
    
    $$h_{\text{maks}} = \frac{2}{25} = 0,08$$
    
2. **Simulasi $3$ Langkah untuk $h = 0,1$ vs $h = 0,05$:** Rumus Euler: $y_{i+1} = y_i + h(-25y_i + 50)$.
    
    - **Jika $h = 0,1$ ($h > 0,08 \implies$ Tidak Stabil):**
        
        - $y_1 = 0 + 0,1(-25(0) + 50) = 5,0$
            
        - $y_2 = 5,0 + 0,1(-25(5,0) + 50) = 5,0 - 7,5 = -2,5$
            
        - $y_3 = -2,5 + 0,1(-25(-2,5) + 50) = -2,5 + 11,25 = 8,75$ _(Nilai $y$ berayun positif-negatif dan terus membesar/meledak)._
            
    - **Jika $h = 0,05$ ($h \le 0,08 \implies$ Stabil):**
        
        - $y_1 = 0 + 0,05(-25(0) + 50) = 2,500000$
            
        - $y_2 = 2,5 + 0,05(-25(2,5) + 50) = 2,5 - 0,625 = 1,875000$
            
        - $y_3 = 1,875 + 0,05(-25(1,875) + 50) = 1,875 + 0,15625 = 2,031250$ _(Ayunan meredam dan konvergen stabil menuju nilai tunak $y = 2$)._
            

Apakah penjelasan dan contoh soal pada **Bab 4** ini sudah cukup ringkas dan mudah kamu pahami, dan apakah kamu siap lanjut ke **Bab 5 (Persamaan Diferensial Biasa II: Ekstrapolasi, Sistem, dan Stiff ODE)**?