Python

```
# Verifikasi Soal Latihan Tingkat Menengah Bab 6

# Soal 1: Klasifikasi PDE Linear Orde 2
# (a) 3 u_xx - 4 u_xy + 2 u_yy + u_x = 0 -> A=3, B=-4, C=2 -> Delta = 16 - 24 = -8 < 0 (Eliptik)
# (b) 2 u_xx + 6 u_xy + 4.5 u_yy - u = 0 -> A=2, B=6, C=4.5 -> Delta = 36 - 36 = 0 (Parabolik)
# (c) u_tt - 9 u_xx + 2 u_t = 0 -> 9 u_xx - u_tt - 2 u_t = 0 -> A=9, B=0, C=-1 -> Delta = 0 - 4(9)(-1) = 36 > 0 (Hiperbolik)

# Soal 2: Finite Difference Turunan Kedua & Error O(dx^2)
# u(x) = e^(2x) di x = 0.5, dx = 0.1
import math
x0 = 0.5
dx = 0.1
u_exact_pp = 4 * math.exp(2 * x0)
u_plus = math.exp(2 * (x0 + dx))
u_mid = math.exp(2 * x0)
u_minus = math.exp(2 * (x0 - dx))
u_approx_pp = (u_plus - 2*u_mid + u_minus) / (dx**2)
err_pp = abs(u_approx_pp - u_exact_pp)
# Jika dx diperkecil setengahnya menjadi dx = 0.05:
dx_half = 0.05
u_approx_half = (math.exp(2*(x0+dx_half)) - 2*u_mid + math.exp(2*(x0-dx_half))) / (dx_half**2)
err_half = abs(u_approx_half - u_exact_pp)

print("Soal 2:")
print(f"u(0.4)={u_minus:.6f}, u(0.5)={u_mid:.6f}, u(0.6)={u_plus:.6f}")
print(f"u_approx_pp={u_approx_pp:.6f}, u_exact_pp={u_exact_pp:.6f}, err={err_pp:.6f}")
print(f"u_approx_half={u_approx_half:.6f}, err_half={err_half:.6f}, ratio={err_pp/err_half:.2f}")

# Soal 3: Persamaan Panas 1D Eksplisit + Cek Kestabilan
# Batang panjang L = 4 m dibagi menjadi 4 subselang (5 titik: x_0=0, x_1=1, x_2=2, x_3=3, x_4=4 -> dx = 1)
# Difusivitas alpha = 0.4, dt = 0.5 -> r = 0.4 * 0.5 / 1^2 = 0.2 <= 0.5 (Stabil!)
# Kondisi awal: u(x, 0) = [10, 20, 50, 20, 10]
# Batas Dirichlet tetap: u_0 = 10, u_4 = 10
# Hitung 2 langkah waktu (t = 0.5 dan t = 1.0)
u = [10.0, 20.0, 50.0, 20.0, 10.0]
r = 0.4 * 0.5 / (1.0**2)
print("\nSoal 3:")
print(f"r = {r}")
for step in range(1, 3):
    u_new = u.copy()
    for i in range(1, 4):
        u_new[i] = u[i] + r * (u[i+1] - 2*u[i] + u[i-1])
    u = u_new
    print(f"Step {step} (t={step*0.5}): {[round(val, 4) for val in u]}")

```

Output kode

```
Soal 2:
u(0.4)=2.225541, u(0.5)=2.718282, u(0.6)=3.320117
u_approx_pp=10.909419, u_exact_pp=10.873127, err=0.036292
u_approx_half=10.882191, err_half=0.009064, ratio=4.00

Soal 3:
r = 0.2
Step 1 (t=0.5): [10.0, 24.0, 38.0, 24.0, 10.0]
Step 2 (t=1.0): [10.0, 24.0, 32.4, 24.0, 10.0]

```

# Bab 6: Persamaan Diferensial Parsial

Bab penutup ini membahas cara menyelesaikan Persamaan Diferensial Parsial (_Partial Differential Equation_, PDE) yang melibatkan lebih dari satu variabel bebas (misalnya posisi $x$ dan waktu $t$) dengan mengubah turunan parsial menjadi hitungan aritmetika menggunakan metode _finite difference_.

  

## 6.1 Dari ODE ke PDE

### Konsep Subbab

Berbeda dengan Persamaan Diferensial Biasa (ODE) yang hanya bergantung pada satu variabel bebas, Persamaan Diferensial Parsial (PDE) memuat turunan terhadap dua atau lebih variabel bebas sekaligus. Contoh paling nyata adalah perambatan suhu pada sebatang besi $u(x, t)$, yang nilainya berubah menurut posisi $x$ di sepanjang batang sekaligus menurut waktu $t$. Karena metode ODE hanya menangani satu variabel bebas, diperlukan pendekatan turunan parsial untuk memodelkan fenomena ruang-waktu seperti ini.

  

### Penjelasan Sederhana

- **Perbedaan Variabel:**
    
    - **Variabel bebas:** Besaran yang nilainya kita tentukan atau pilih (misalnya posisi $x$, posisi $y$, waktu $t$).
        
    - **Variabel terikat:** Besaran yang dicari nilainya (misalnya suhu $u$, simpangan gelombang).
        
- **Notasi Singkat Turunan Parsial:** Agar lebih ringkas, turunan parsial sering ditulis menggunakan subskrip variabelnya:
    
    - $u_t = \frac{\partial u}{\partial t}$ (laju perubahan suhu terhadap waktu)
        
    - $u_x = \frac{\partial u}{\partial x}$ (kemiringan suhu sepanjang ruang)
        
    - $u_{xx} = \frac{\partial^2 u}{\partial x^2}$ (kelengkungan profil suhu di ruang)
        
- **Cara Membayangkan Turunan Parsial:** Saat menghitung $\frac{\partial u}{\partial x}$, anggap saja waktu $t$ sedang "dibekukan" (konstan), lalu amati perubahan suhu sepanjang posisi $x$. PDE banyak dipakai pada perpindahan panas, mekanika fluida, gelombang elektromagnetik, harga opsi keuangan (_Black-Scholes_), hingga efek _blur_ pada pengolahan citra.
    

### Contoh Penerapan Subbab 6.1

**Soal:** Diberikan fungsi distribusi suhu dua variabel $u(x, t) = 100\,e^{-2t}\sin(\pi x)$. Tentukan bentuk turunan parsial $u_t$ dan $u_{xx}$, lalu periksa apakah fungsi tersebut memenuhi persamaan panas $u_t = \alpha u_{xx}$ untuk suatu konstanta $\alpha$.

  

**Penyelesaian:**

  

1. **Hitung $u_t$ (turunkan terhadap $t$, anggap $\sin(\pi x)$ sebagai konstanta):**
    
    $$u_t = \frac{\partial}{\partial t}\left[100\,e^{-2t}\sin(\pi x)\right] = -200\,e^{-2t}\sin(\pi x)$$
    
2. **Hitung $u_{xx}$ (turunkan dua kali terhadap $x$, anggap $100\,e^{-2t}$ sebagai konstanta):**
    
    - Turunan pertama: $u_x = 100\,e^{-2t} \cdot \pi\cos(\pi x)$
        
    - Turunan kedua: $u_{xx} = 100\,e^{-2t} \cdot (-\pi^2\sin(\pi x)) = -100\pi^2\,e^{-2t}\sin(\pi x)$
        
3. **Bandingkan $u_t$ dan $u_{xx}$:** Terlihat bahwa $u_t = \frac{2}{\pi^2} u_{xx}$, sehingga fungsi tersebut memenuhi persamaan panas dengan nilai difusivitas $\alpha = \frac{2}{\pi^2}$.
    

## 6.2 Klasifikasi PDE Linear Orde Dua

### Konsep Subbab

PDE linear orde dua dikelompokkan menjadi tiga jenis utama—**eliptik**, **parabolik**, dan **hiperbolik**—berdasarkan tanda nilai diskriminannya $\Delta = B^2 - 4AC$. Setiap jenis PDE mewakili fenomena fisik yang berbeda, seperti kondisi keseimbangan tunak, penyebaran panas, atau perambatan gelombang. Mengenali jenis PDE sangat penting karena menentukan syarat awal/batas yang dibutuhkan serta algoritma numerik yang tepat.

  

### Penjelasan Sederhana

Bentuk umum PDE linear orde dua dengan dua variabel bebas adalah:

  

$$A\frac{\partial^2 u}{\partial x^2} + B\frac{\partial^2 u}{\partial x \partial y} + C\frac{\partial^2 u}{\partial y^2} + D = 0$$

_(Catatan: Jika persamaan memuat waktu $t$, maka variabel $t$ berperan menggantikan $y$)_.

  

Jenis PDE ditentukan dari nilai diskriminan **$\Delta = B^2 - 4AC$**:

  

|**Jenis PDE**|**Syarat Diskriminan**|**Contoh Persamaan & Arti Fisis**|**Kebutuhan Syarat & Cara Numerik**|
|---|---|---|---|
|**Eliptik**|$\Delta < 0$|**Laplace** ($T_{xx} + T_{yy} = 0$), **Poisson** ($T_{xx} + T_{yy} = f$) — keseimbangan tunak (tanpa waktu)|Hanya butuh _boundary value_; diselesaikan serentak (Jacobi / Gauss-Seidel)|
|**Parabolik**|$\Delta = 0$|**Persamaan Panas** ($T_t = k T_{xx}$) — difusi panas yang menyebar dan melandai seiring waktu|Butuh _initial value_ + _boundary value_; maju langkah demi langkah dalam waktu|
|**Hiperbolik**|$\Delta > 0$|**Persamaan Gelombang** ($y_{xx} = \frac{1}{c^2} y_{tt}$) — getaran yang merambat tanpa melandai|Butuh posisi awal, kecepatan awal, + _boundary value_; maju dalam waktu|

### Contoh Soal (Contoh 6.1 Modul)

**Soal:** Tentukan jenis PDE berikut: (a) $u_{xx} + u_{yy} = 0$ (b) $u_t = 0,5u_{xx}$ (c) $u_{tt} = 4u_{xx}$ (d) $u_{xx} + 2u_{xy} + u_{yy} = 0$

  

**Penyelesaian:**

  

- **(a)** Koefisien turunan kedua: $A = 1, B = 0, C = 1 \implies \Delta = 0^2 - 4(1)(1) = -4 < 0 \implies$ **Eliptik**.
    
- **(b)** Susun menjadi $0,5u_{xx} - u_t = 0$. Karena $u_t$ hanya turunan pertama, maka $A = 0,5, B = 0, C = 0 \implies \Delta = 0^2 - 4(0,5)(0) = 0 \implies$ **Parabolik**.
    
- **(c)** Susun menjadi $4u_{xx} - u_{tt} = 0$. Diperoleh $A = 4, B = 0, C = -1 \implies \Delta = 0^2 - 4(4)(-1) = 16 > 0 \implies$ **Hiperbolik**.
    
- **(d)** Koefisiennya $A = 1, B = 2, C = 1 \implies \Delta = 2^2 - 4(1)(1) = 0 \implies$ **Parabolik** _(jebakan umum: sering dikira eliptik karena mirip Laplace, padahal ada suku campuran $2u_{xy}$)_.
    

## 6.3 _Initial Value_ dan _Boundary Value_

### Konsep Subbab

Agar sebuah PDE memiliki solusi yang tunggal dan dapat dihitung secara numerik, persamaan tersebut wajib dilengkapi dengan informasi tambahan berupa nilai awal (_initial value_) dan/atau nilai batas (_boundary value_). _Initial value_ mendeskripsikan kondisi sistem di seluruh ruang pada waktu awal $t = 0$, sedangkan _boundary value_ mengunci perilaku sistem di ujung-ujung batas ruang. Kebutuhan kedua syarat ini bergantung langsung pada apakah PDE tersebut memuat variabel waktu atau tidak.

  

### Penjelasan Sederhana

- **_Initial Value_ (Nilai Awal):**
    
    - Berbentuk profil fungsi di seluruh ruang pada $t = 0$, yaitu $u(x, 0) = f(x)$ (misalnya distribusi suhu awal sepanjang batang besi).
        
    - **Aturan Penting:** PDE **eliptik** tidak melibatkan waktu sehingga **tidak boleh** diberi _initial value_. PDE **parabolik** butuh 1 _initial value_ ($u(x, 0)$), sedangkan PDE **hiperbolik** butuh 2 _initial value_ (posisi awal $u(x, 0)$ dan kecepatan awal $u_t(x, 0)$ karena memuat turunan kedua terhadap waktu $u_{tt}$).
        
- **_Boundary Value_ (Nilai Batas):**
    
    - **Selalu diperlukan** pada setiap jenis PDE untuk "mengunci" ujung domain ruang (misalnya di $x = 0$ dan $x = L$) agar titik ujung memiliki nilai acuan dan solusinya tunggal.
        
    - **Tiga Tipe Kondisi Batas:**
        
        1. **Dirichlet:** Nilai fungsi di ujung diketahui secara langsung, misalnya $u(0, t) = A$ dan $u(L, t) = B$ (ujung batang dijaga pada suhu tetap).
            
        2. **Neumann:** Nilai gradien/turunan ruang di ujung diketahui, misalnya $u_x(0, t) = 0$ (ujung disekat/diisolasi sehingga tidak ada panas yang mengalir keluar).
            
        3. **Robin:** Kombinasi nilai fungsi dan turunannya, $au + b u_x = c$ (misalnya perpindahan panas konvektif ke udara sekitar).
            

### Contoh Penerapan Subbab 6.3

**Soal:** Sebuah batang logam sepanjang $L = 1\text{ m}$ awalnya bersuhu seragam $20^{\circ}\text{C}$. Pada $t = 0$, ujung kiri ($x = 0$) dipanaskan dan dijaga tetap pada suhu $100^{\circ}\text{C}$, sedangkan ujung kanan ($x = 1$) dibungkus bahan isolator sempurna agar tidak ada panas yang keluar. Tuliskan _initial value_ dan kedua _boundary value_-nya secara matematis!

  

**Penyelesaian:**

  

1. **_Initial Value_ ($t = 0$):** Suhu awal di seluruh posisi batang adalah $20^{\circ}\text{C} \implies u(x, 0) = 20$ untuk $0 \le x \le 1$.
    
2. **_Boundary Value_ di Ujung Kiri ($x = 0$):** Suhu ditahan tetap pada nilai tertentu $\implies$ **Kondisi Dirichlet**: $u(0, t) = 100$.
    
3. **_Boundary Value_ di Ujung Kanan ($x = 1$):** Diisolasi sempurna sehingga tidak ada fluks panas keluar $\implies$ **Kondisi Neumann**: $u_x(1, t) = 0$.
    

## 6.4 _Finite Difference_ untuk Turunan Kedua

### Konsep Subbab

Untuk mengubah PDE menjadi hitungan aritmetika komputer, turunan ruang orde dua ($\frac{\partial^2 u}{\partial x^2}$) dihampiri menggunakan rumus _central difference_ orde dua. Secara fisik, rumus ini membandingkan suhu di suatu titik terhadap rata-rata suhu kedua tetangga di kiri dan kanannya. Perbandingan inilah yang menjelaskan mekanisme alami difusi, di mana bagian yang panas akan mendingin dan bagian yang dingin akan menghangat.

  

### Penjelasan Sederhana

- **Rumus Turunan Kedua dengan Selisih Tengah:**
    
    $$\frac{\partial^2 u}{\partial x^2} \approx \frac{u_{i+1} - 2u_i + u_{i-1}}{\Delta x^2}, \qquad \text{error } \mathcal{O}(\Delta x^2)$$
    
    Pola koefisien pembilangnya adalah **$1,\; -2,\; 1$** (untuk titik kiri $u_{i-1}$, tengah $u_i$, dan kanan $u_{i+1}$).
    
- **Arti Fisis Difusi:** Pembilang rumus di atas dapat ditulis ulang menjadi:
    
    $$u_{i+1} - 2u_i + u_{i-1} = 2\left[\frac{u_{i-1} + u_{i+1}}{2} - u_i\right]$$
    
    - Jika titik $u_i$ **lebih panas** dari rata-rata kedua tetangganya (membentuk puncak), selisihnya negatif sehingga suhu titik $i$ akan **turun (mendingin)**.
        
    - Jika titik $u_i$ **lebih dingin** dari rata-rata kedua tetangganya (membentuk lembah), selisihnya positif sehingga suhu titik $i$ akan **naik (menghangat)**.
        

### Contoh Penerapan Subbab 6.4

**Soal:** Diketahui suhu pada tiga titik berjarak $\Delta x = 0,5\text{ m}$ adalah $u_{i-1} = 30^{\circ}\text{C}$, $u_i = 50^{\circ}\text{C}$, dan $u_{i+1} = 40^{\circ}\text{C}$. Hampiri nilai kelengkungan $\frac{\partial^2 u}{\partial x^2}$ di titik $i$ dan tentukan apakah titik $i$ akan memanas atau mendingin!

  

**Penyelesaian:**

  

1. **Masukkan ke rumus _central difference_ turunan kedua:**
    
    $$\frac{\partial^2 u}{\partial x^2} \approx \frac{40 - 2(50) + 30}{(0,5)^2} = \frac{40 - 100 + 30}{0,25} = \frac{-30}{0,25} = -120\text{ }^{\circ}\text{C/m}^2$$
    
2. **Analisis Arah Perubahan Suhu:** Karena nilai $\frac{\partial^2 u}{\partial x^2} = -120 < 0$ (suhu titik $i = 50^{\circ}\text{C}$ lebih tinggi daripada rata-rata tetangganya $\frac{30+40}{2} = 35^{\circ}\text{C}$), maka titik $i$ akan **mendingin**.
    

## 6.5 Persamaan Panas Satu Dimensi (_1D Heat Equation_)

### Konsep Subbab

Persamaan panas satu dimensi $\frac{\partial u}{\partial t} = \alpha \frac{\partial^2 u}{\partial x^2}$ memodelkan penyebaran suhu di sepanjang batang dari waktu ke waktu. Dengan menggabungkan _forward difference_ pada waktu dan _central difference_ pada ruang, kita memperoleh **skema eksplisit** yang menghitung suhu baru langsung dari nilai suhu di tiga titik tetangga sebelumnya. Namun, skema eksplisit ini hanya **stabil** apabila bilangan difusi memenuhi syarat **$r \le 0,5$**.

  

### Penjelasan Sederhana

- **Diskretisasi Grid dan Skema Eksplisit:** Bagi ruang menjadi grid $x_i = i\Delta x$ dan waktu menjadi langkah $t_n = n\Delta t$, dengan $u_i^n \approx u(x_i, t_n)$ (_catatan: superskrip $n$ adalah indeks waktu, bukan pangkat_):
    
    $$u_i^{n+1} = u_i^n + r\left(u_{i+1}^n - 2u_i^n + u_{i-1}^n\right), \qquad \text{dengan } r = \frac{\alpha \Delta t}{\Delta x^2}$$
    
    _(Pola perhitungan 3 titik bawah untuk menghasilkan 1 titik baru di atasnya disebut **stencil**)_.
    
- **Syarat Kestabilan Skema Eksplisit:** Rumus di atas dapat ditulis sebagai rata-rata berbobot: $u_i^{n+1} = r\,u_{i-1}^n + (1 - 2r)u_i^n + r\,u_{i+1}^n$. Agar bobot tengah $(1 - 2r)$ tidak menjadi negatif (yang memicu suhu negatif palsu dan osilasi meledak berpola gigi gergaji), wajib dipenuhi:
    
    $$r = \frac{\alpha \Delta t}{\Delta x^2} \le \frac{1}{2} \iff \Delta t \le \frac{\Delta x^2}{2\alpha}$$
    
- **Harga Kestabilan (Konsekuensi Komputasi):** Jika $\Delta x$ diperkecil setengahnya demi ketelitian (titik ruang menjadi $2\times$ lebih banyak), maka $\Delta t$ maksimum menyusut menjadi seperempatnya (langkah waktu menjadi $4\times$ lebih banyak), sehingga total biaya hitungan melonjak **$2 \times 4 = 8\text{ kali lipat}$**.
    

### Contoh Soal (Contoh 6.2 & 6.3 Modul)

**Soal:** Diberikan persamaan panas dengan $\alpha = 1$, $\Delta x = 1$, dan $\Delta t = 0,4$ (sehingga $r = \frac{1(0,4)}{1^2} = 0,4 \le 0,5$). Batang terdiri dari $5$ titik dengan distribusi suhu awal $[0,\; 0,\; 10,\; 0,\; 0]$ dan ujung dijaga tetap $u_0 = u_4 = 0$ (Dirichlet). Hitung distribusi suhu untuk $2$ langkah waktu pertama!

  

**Penyelesaian:**

Gunakan rumus $u_i^{n+1} = u_i^n + 0,4(u_{i+1}^n - 2u_i^n + u_{i-1}^n)$ untuk titik dalam ($i = 1, 2, 3$), sementara ujung $u_0 = 0$ dan $u_4 = 0$ tetap:

  

1. **Langkah 1 ($n = 0 \to 1$, dari $[0,\; 0,\; 10,\; 0,\; 0]$):**
    
    - $u_1^1 = 0 + 0,4(10 - 2(0) + 0) = 4$
        
    - $u_2^1 = 10 + 0,4(0 - 2(10) + 0) = 10 - 8 = 2$
        
    - $u_3^1 = 0 + 0,4(0 - 2(0) + 10) = 4$
        
    - Hasil Langkah 1: **$[0,\; 4,\; 2,\; 4,\; 0]$**.
        
2. **Langkah 2 ($n = 1 \to 2$, dari $[0,\; 4,\; 2,\; 4,\; 0]$):**
    
    - $u_1^2 = 4 + 0,4(2 - 2(4) + 0) = 4 + 0,4(-6) = 1,6$
        
    - $u_2^2 = 2 + 0,4(4 - 2(2) + 4) = 2 + 0,4(4) = 3,6$
        
    - $u_3^2 = 4 + 0,4(0 - 2(4) + 2) = 4 + 0,4(-6) = 1,6$
        
    - Hasil Langkah 2: **$[0,\; 1,6;\; 3,6;\; 1,6;\; 0]$** _(panas menyebar keluar secara stabil tanpa meledak)_.
        

## Latihan Soal Tingkat Menengah (Bab 6) & Pembahasan Runtut

### Soal 1: Klasifikasi PDE Linear Orde Dua & Kebutuhan Syarat Awal/Batas

Klasifikasikan ketiga Persamaan Diferensial Parsial linear orde dua berikut (eliptik, parabolik, atau hiperbolik) menggunakan nilai diskriminan $\Delta = B^2 - 4AC$, lalu sebutkan apakah masing-masing persamaan memerlukan _initial value_ (jika ya, berapa banyak) dan _boundary value_:

  

1. $3u_{xx} - 4u_{xy} + 2u_{yy} + u_x = 0$
    
2. $2u_{xx} + 6u_{xy} + 4,5u_{yy} - u = 0$
    
3. $u_{tt} - 9u_{xx} + 2u_t = 0$
    

#### Pembahasan Runtut Soal 1

1. **Persamaan (1): $3u_{xx} - 4u_{xy} + 2u_{yy} + u_x = 0$**
    
    - Identifikasi koefisien turunan kedua: $A = 3$, $B = -4$, dan $C = 2$.
        
    - Hitung diskriminan:
        
        $$\Delta = B^2 - 4AC = (-4)^2 - 4(3)(2) = 16 - 24 = -8 < 0$$
        
    - **Klasifikasi & Syarat:** Karena $\Delta < 0$, persamaan ini adalah **PDE Eliptik**. Karena tidak melibatkan variabel waktu, persamaan ini **tidak memerlukan _initial value_** dan hanya memerlukan **_boundary value_** di seluruh batas domain.
        
2. **Persamaan (2): $2u_{xx} + 6u_{xy} + 4,5u_{yy} - u = 0$**
    
    - Identifikasi koefisien turunan kedua: $A = 2$, $B = 6$, dan $C = 4,5$.
        
    - Hitung diskriminan:
        
        $$\Delta = B^2 - 4AC = 6^2 - 4(2)(4,5) = 36 - 36 = 0$$
        
    - **Klasifikasi & Syarat:** Karena $\Delta = 0$, persamaan ini adalah **PDE Parabolik**. Persamaan ini memerlukan **1 _initial value_** (profil awal sistem) dan **_boundary value_** di ujung-ujung domain.
        
3. **Persamaan (3): $u_{tt} - 9u_{xx} + 2u_t = 0$**
    
    - Susun ulang sesuai urutan standar $A u_{xx} + B u_{xt} + C u_{tt} + D = 0$:
        
        $$9u_{xx} - u_{tt} - 2u_t = 0$$
        
    - Identifikasi koefisien turunan kedua: $A = 9$, $B = 0$, dan $C = -1$.
        
    - Hitung diskriminan:
        
        $$\Delta = B^2 - 4AC = 0^2 - 4(9)(-1) = +36 > 0$$
        
    - **Klasifikasi & Syarat:** Karena $\Delta > 0$, persamaan ini adalah **PDE Hiperbolik**. Karena memuat turunan kedua terhadap waktu ($u_{tt}$), persamaan ini memerlukan **2 _initial value_** (posisi awal dan kecepatan awal) serta **_boundary value_**.
        

### Soal 2: Hampiran _Finite Difference_ Turunan Kedua dan Analisis Orde Error $\mathcal{O}(\Delta x^2)$

Diketahui fungsi $u(x) = e^{2x}$.

  

1. Hampiri nilai turunan kedua $u''(0,5)$ menggunakan rumus _central difference_ orde dua dengan jarak grid $\Delta x = 0,1$ (bulatkan $6$ angka desimal), lalu hitung error mutlaknya terhadap nilai eksak $u''(0,5) = 4e^{1} \approx 10,873127$.
    
2. Tanpa menghitung dari awal, perkirakan besarnya error mutlak apabila ukuran langkah ruang diperkecil setengahnya menjadi $\Delta x = 0,05$, lalu buktikan perkiraan tersebut dengan perhitungan langsung!
    

#### Pembahasan Runtut Soal 2

1. **Hampiran Turunan Kedua dengan $\Delta x = 0,1$ di $x_i = 0,5$:**
    
    - Evaluasi nilai fungsi di tiga titik ($x_{i-1} = 0,4$, $x_i = 0,5$, dan $x_{i+1} = 0,6$):
        
        - $u(0,4) = e^{2(0,4)} = e^{0,8} \approx 2,225541$
            
        - $u(0,5) = e^{2(0,5)} = e^{1,0} \approx 2,718282$
            
        - $u(0,6) = e^{2(0,6)} = e^{1,2} \approx 3,320117$
            
    - Masukkan ke rumus _central difference_ turunan kedua:
        
        $$u''(0,5) \approx \frac{u(0,6) - 2u(0,5) + u(0,4)}{\Delta x^2} = \frac{3,320117 - 2(2,718282) + 2,225541}{(0,1)^2}$$
        
        $$u''(0,5) \approx \frac{0,109094}{0,01} = 10,909419$$
        
    - **Error Mutlak ($\Delta x = 0,1$):**
        
        $$\text{Error}_{0,1} = \vert{}10,909419 - 10,873127\vert{} = 0,036292$$
        
2. **Perkiraan Error dan Pembuktian pada $\Delta x = 0,05$:**
    
    - **Perkiraan Teoretis:** Rumus _central difference_ turunan kedua memiliki orde error **$\mathcal{O}(\Delta x^2)$**. Ketika $\Delta x$ diperkecil setengahnya ($0,1 \to 0,05$), error akan berkurang sebesar faktor $\left(\frac{1}{2}\right)^2 = \frac{1}{4}$:
        
        $$\text{Perkiraan Error}_{0,05} \approx \frac{0,036292}{4} = 0,009073$$
        
    - **Pembuktian Hitungan Langsung ($\Delta x = 0,05$):**
        
        - $u(0,45) = e^{0,9} \approx 2,459603$ dan $u(0,55) = e^{1,1} \approx 3,004166$
            
        - $u''(0,5) \approx \frac{3,004166 - 2(2,718282) + 2,459603}{(0,05)^2} = \frac{0,027205}{0,0025} = 10,882191$
            
        - $\text{Error Nyata}_{0,05} = \vert{}10,882191 - 10,873127\vert{} = 0,009064$ (cocok dengan perkiraan teoretis $0,009073$).
            

### Soal 3: Simulasi Persamaan Panas 1D Eksplisit dan Analisis Kestabilan

Sebatang logam sepanjang $L = 4\text{ m}$ dengan difusivitas termal $\alpha = 0,4\text{ m}^2/\text{detik}$ dibagi menjadi $4$ subselang sama panjang ($\Delta x = 1\text{ m}$, terdiri dari titik $x_0, x_1, x_2, x_3, x_4$). Distribusi suhu awal pada $t = 0$ adalah $[10,\; 20,\; 50,\; 20,\; 10]^{\circ}\text{C}$, dengan kedua ujung dijaga tetap pada suhu $10^{\circ}\text{C}$ ($u_0^n = u_4^n = 10$).

  

1. Tentukan langkah waktu maksimum $\Delta t_{\text{maks}}$ agar skema eksplisit persamaan panas tetap stabil.
    
2. Jika dipilih $\Delta t = 0,5\text{ detik}$, hitung nilai bilangan difusi $r$ dan tentukan profil suhu batang setelah $2$ langkah waktu ($t = 0,5\text{ detik}$ dan $t = 1,0\text{ detik}$).
    

#### Pembahasan Runtut Soal 3

1. **Menentukan Batas Kestabilan $\Delta t_{\text{maks}}$:** Gunakan syarat stabil skema eksplisit $r = \frac{\alpha \Delta t}{\Delta x^2} \le \frac{1}{2}$:
    
    $$\Delta t_{\text{maks}} = \frac{\Delta x^2}{2\alpha} = \frac{1^2}{2(0,4)} = \frac{1}{0,8} = 1,25\text{ detik}$$
    
    Karena $\Delta t = 0,5\text{ detik} \le 1,25\text{ detik}$, simulasi dijamin **stabil**.
    
2. **Simulasi $2$ Langkah Waktu dengan $\Delta t = 0,5\text{ detik}$:**
    
    - **Hitung bilangan difusi $r$:**
        
        $$r = \frac{\alpha \Delta t}{\Delta x^2} = \frac{0,4 \times 0,5}{1^2} = 0,2$$
        
    - **Rumus pembaruan untuk titik dalam ($i = 1, 2, 3$):**
        
        $$u_i^{n+1} = u_i^n + 0,2\left(u_{i+1}^n - 2u_i^n + u_{i-1}^n\right)$$
        
    - **Langkah Waktu 1 ($t = 0,5\text{ detik}$, dari $[10,\; 20,\; 50,\; 20,\; 10]$):**
        
        - $u_1^1 = 20 + 0,2(50 - 2(20) + 10) = 20 + 0,2(20) = 24,0^{\circ}\text{C}$
            
        - $u_2^1 = 50 + 0,2(20 - 2(50) + 20) = 50 + 0,2(-60) = 38,0^{\circ}\text{C}$
            
        - $u_3^1 = 20 + 0,2(10 - 2(20) + 50) = 20 + 0,2(20) = 24,0^{\circ}\text{C}$
            
        - Profil suhu pada $t = 0,5\text{ detik}$: **$[10,0;\; 24,0;\; 38,0;\; 24,0;\; 10,0]^{\circ}\text{C}$**.
            
    - **Langkah Waktu 2 ($t = 1,0\text{ detik}$, dari $[10,0;\; 24,0;\; 38,0;\; 24,0;\; 10,0]$):**
        
        - $u_1^2 = 24,0 + 0,2(38,0 - 2(24,0) + 10,0) = 24,0 + 0,2(0) = 24,0^{\circ}\text{C}$
            
        - $u_2^2 = 38,0 + 0,2(24,0 - 2(38,0) + 24,0) = 38,0 + 0,2(-28,0) = 32,4^{\circ}\text{C}$
            
        - $u_3^2 = 24,0 + 0,2(10,0 - 2(24,0) + 38,0) = 24,0 + 0,2(0) = 24,0^{\circ}\text{C}$
            
        - Profil suhu pada $t = 1,0\text{ detik}$: **$[10,0;\; 24,0;\; 32,4;\; 24,0;\; 10,0]^{\circ}\text{C}$**.
            

Selamat! Seluruh materi dari **Bab 1 hingga Bab 6** pada modul _Metode Numerik (TKU212101)_ telah selesai kita bahas tuntas. Apakah ada bagian tertentu dari Bab 6 atau bab-bab sebelumnya yang ingin kamu tanyakan ulang, atau kamu ingin mencoba simulasi latihan soal campuran mirip UAS sebelum ujian?