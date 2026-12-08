Python

```
import math

# Soal 1: Ekstrapolasi Richardson pada ODE dengan Metode Heun (p = 2)
# dy/dt = -2y + t, y(0) = 1, cari y(0.4)
# Exact: y(t) = 0.5*t - 0.25 + 1.25*e^(-2t)
def f1(t, y):
    return -2*y + t

def exact1(t):
    return 0.5*t - 0.25 + 1.25*math.exp(-2*t)

def heun(f, t0, y0, h, steps):
    t, y = t0, y0
    for _ in range(steps):
        k1 = f(t, y)
        y_pred = y + h*k1
        k2 = f(t + h, y_pred)
        y = y + (h/2)*(k1 + k2)
        t += h
    return y

y_h = heun(f1, 0, 1, 0.4, 1)
y_h2 = heun(f1, 0, 1, 0.2, 2)
y_ext = (4*y_h2 - y_h) / 3
ex1 = exact1(0.4)

print("Soal 1:")
print(f"y(h=0.4) = {y_h:.6f}, err = {abs(y_h - ex1):.6f}")
print(f"y(h=0.2) = {y_h2:.6f}, err = {abs(y_h2 - ex1):.6f}")
print(f"y_ext    = {y_ext:.6f}, err = {abs(y_ext - ex1):.6f}")
print(f"exact    = {ex1:.6f}")

# Soal 2: ODE Orde 2 (Osilator Teredam) -> Sistem Orde 1 dengan Euler
# y'' + 2y' + 5y = 0, y(0) = 2, y'(0) = 0, h = 0.1, cari y(0.2)
# Exact: y(t) = e^(-t) * (2 cos(2t) + sin(2t))
y1, y2 = 2.0, 0.0
h = 0.1
for step in range(1, 3):
    dy1 = y2
    dy2 = -2*y2 - 5*y1
    y1_new = y1 + h*dy1
    y2_new = y2 + h*dy2
    print(f"Soal 2 Step {step}: dy1={dy1:.4f}, dy2={dy2:.4f} -> y1={y1_new:.4f}, y2={y2_new:.4f}")
    y1, y2 = y1_new, y2_new
ex2 = math.exp(-0.2) * (2*math.cos(0.4) + math.sin(0.4))
print(f"Soal 2 Exact y(0.2) = {ex2:.6f}, err = {abs(y1 - ex2):.6f}")

# Soal 3: Stiff ODE dengan Backward Euler & Trapesium Implisit
# dy/dt = -50y + 100, y(0) = 0, h = 0.1 (batas Euler maju h <= 2/50 = 0.04)
# Hitung 2 langkah dengan Backward Euler dan Trapesium Implisit
# Exact: y(t) = 2*(1 - e^(-50t))
# Backward Euler: y_{n+1} = (y_n + 100h) / (1 + 50h) = (y_n + 10) / 6
y_be = 0.0
for step in range(1, 3):
    y_be = (y_be + 100*0.1) / (1 + 50*0.1)
    print(f"Soal 3 BE Step {step}: y = {y_be:.6f}")

# Trapesium Implisit: y_{n+1} = y_n + 0.05 * [(-50 y_n + 100) + (-50 y_{n+1} + 100)]
# y_{n+1} (1 + 2.5) = y_n (1 - 2.5) + 10 => 3.5 y_{n+1} = -1.5 y_n + 10
y_ti = 0.0
for step in range(1, 3):
    y_ti = (-1.5*y_ti + 10.0) / 3.5
    print(f"Soal 3 TI Step {step}: y = {y_ti:.6f}")

print(f"Soal 3 Exact t=0.1: {2*(1 - math.exp(-5)):.6f}, t=0.2: {2*(1 - math.exp(-10)):.6f}")

```

Output kode

```
Soal 1:
y(h=0.4) = 0.600000, err = 0.088339
y(h=0.2) = 0.528000, err = 0.016339
y_ext    = 0.504000, err = 0.007661
exact    = 0.511661
Soal 2 Step 1: dy1=0.0000, dy2=-10.0000 -> y1=2.0000, y2=-1.0000
Soal 2 Step 2: dy1=-1.0000, dy2=-8.0000 -> y1=1.9000, y2=-1.8000
Soal 2 Exact y(0.2) = 1.827031, err = 0.072969
Soal 3 BE Step 1: y = 1.666667
Soal 3 BE Step 2: y = 1.944444
Soal 3 TI Step 1: y = 2.857143
Soal 3 TI Step 2: y = 1.632653
Soal 3 Exact t=0.1: 1.986524, t=0.2: 1.999909

```

# Bab 5: Persamaan Diferensial Biasa II — Ekstrapolasi, Sistem, dan Stiff ODE

Bab ini membahas cara meningkatkan akurasi penyelesaian ODE melalui ekstrapolasi, cara mengubah ODE orde tinggi menjadi sistem persamaan orde satu, serta penggunaan metode implisit untuk menangani persamaan diferensial yang kaku (_stiff ODE_).

  

## 5.1 Ekstrapolasi untuk ODE

### Konsep Subbab

Ekstrapolasi Richardson juga dapat diterapkan pada Persamaan Diferensial Biasa (ODE) untuk meningkatkan ketelitian metode sederhana seperti Euler, Heun, atau RK4. Caranya sama seperti pada integrasi numerik: kita menghitung solusi di waktu yang sama menggunakan langkah besar $h$ dan langkah kecil $h/2$, lalu menggabungkannya untuk menghapus error dominan. Namun, karena struktur deret error pada ODE berbeda dengan Aturan Trapesium, faktor pengali pada tabel ekstrapolasi berulangnya wajib disesuaikan.

  

### Penjelasan Sederhana

- **Rumus Ekstrapolasi Satu Tahap:**
    
    $$y_{\text{ext}} \approx \frac{2^p y(h/2) - y(h)}{2^p - 1}$$
    
    di mana $y(h)$ dan $y(h/2)$ dievaluasi pada waktu $t$ yang sama, serta $p$ adalah **orde global error** metodenya: **Euler $p = 1$**, **Heun $p = 2$**, dan **RK4 $p = 4$**.
    
- **Jebakan Faktor $2^j$ vs $4^j$:** Error Aturan Trapesium hanya memuat pangkat genap ($h^2, h^4, \dots$), sehingga memakai faktor $4^j$. Sebaliknya, error Metode Euler memuat **semua pangkat** ($h, h^2, h^3, \dots$), sehingga setiap kolom tabel ekstrapolasi berulang hanya menghapus satu pangkat dan wajib memakai faktor **$2^j$** ($2, 4, 8, \dots$):
    
    $$R_{k,j} = \frac{2^j R_{k, j-1} - R_{k-1, j-1}}{2^j - 1}$$
    

### Contoh Soal (Contoh 5.1 Modul)

**Soal:** Untuk $y' = y$, $y(0) = 1$, hitung $y(1)$ dengan Metode Euler untuk $h = 1$ dan $h = 0,5$, lalu lakukan ekstrapolasi Richardson (nilai eksak $e \approx 2,7183$).

  

**Penyelesaian:**

  

1. **Euler $h = 1$ ($1$ langkah):** $y(1) = 1 + 1(1) = 2,0$.
    
2. **Euler $h = 0,5$ ($2$ langkah):**
    
    - $y(0,5) = 1 + 0,5(1) = 1,5$
        
    - $y(1) = 1,5 + 0,5(1,5) = 2,25$
        
3. **Ekstrapolasi Richardson (Euler berorde global $p = 1$):**
    
    $$y_{\text{ext}} = \frac{2^1(2,25) - 2,0}{2^1 - 1} = \frac{4,5 - 2,0}{1} = 2,5$$
    

**Hasil Akhir:** $y_{\text{ext}} = 2,5$ (error turun dari $0,4683$ menjadi $0,2183$ tanpa langkah tambahan).

  

## 5.2 ODE Orde Tinggi

### Konsep Subbab

Banyak persoalan fisika dan teknik, seperti gerak benda di ujung pegas atau rangkaian listrik, melibatkan turunan kedua atau lebih tinggi (ODE orde-$n$). Karena metode Euler dan RK4 hanya dirancang untuk ODE orde satu, strategi utamanya adalah mengubah satu ODE orde-$n$ menjadi sebuah sistem berisi $n$ buah ODE orde satu. Untuk menyelesaikannya secara tunggal, ODE orde-$n$ wajib dilengkapi dengan $n$ buah kondisi awal.

  

### Penjelasan Sederhana

- **Cara Konversi ODE Orde Dua ($y'' = f(t, y, y')$):** Beri nama variabel baru untuk setiap turunan kecuali yang tertinggi:
    
    - Misalkan $y_1 = y$ (posisi) dan $y_2 = y'$ (kecepatan).
        
    - Terbentuk sistem dua persamaan orde satu:
        
        $$\frac{dy_1}{dt} = y_2, \qquad \frac{dy_2}{dt} = f(t, y_1, y_2)$$
        
        dengan dua kondisi awal $y_1(0) = y_0$ dan $y_2(0) = v_0$.
        
- **Dua Aturan Emas Sistem:** (1) Hitung semua turunan/kemiringan pada titik lama ($k_1$) untuk seluruh variabel terlebih dahulu sebelum memperbarui nilai; (2) selalu gunakan nilai variabel dari waktu yang sama.
    
- **Simulasi Jangka Panjang:** Pada sistem pegas tanpa gesekan ($y'' = -y$), Metode Euler membuat energi $(y_1^2 + y_2^2)$ bertambah sebesar $(1 + h^2)$ setiap langkah sehingga ayunannya membesar secara palsu, sedangkan RK4 menjaga lintasan tetap akurat.
    

### Contoh Soal (Contoh 5.2 Modul)

**Soal:** Selesaikan osilator harmonik $y'' = -y$ dengan kondisi awal $y(0) = 1$ dan $y'(0) = 0$ menggunakan Metode Euler ($h = 0,1$) untuk mencari $y(0,2)$ (nilai eksak $\cos(0,2) \approx 0,9801$).

  

**Penyelesaian:**

  

1. **Ubah ke sistem orde satu:** $y_1' = y_2$ dan $y_2' = -y_1$, dengan $y_1(0) = 1$ dan $y_2(0) = 0$.
    
2. **Langkah 1 ($t = 0 \to 0,1$):**
    
    - Hitung kedua turunan dari titik awal: $y_1' = y_2 = 0$ dan $y_2' = -y_1 = -1$.
        
    - Perbarui bersamaan: $y_1 = 1 + 0,1(0) = 1,0$ dan $y_2 = 0 + 0,1(-1) = -0,1$.
        
3. **Langkah 2 ($t = 0,1 \to 0,2$):**
    
    - Hitung kedua turunan dari titik baru: $y_1' = -0,1$ dan $y_2' = -1,0$.
        
    - Perbarui bersamaan: $y_1 = 1,0 + 0,1(-0,1) = 0,99$ dan $y_2 = -0,1 + 0,1(-1,0) = -0,2$.
        

**Hasil Akhir:** $y(0,2) \approx 0,99$ dengan error $0,0099$.

  

## 5.3 Sistem ODE Orde Satu

### Konsep Subbab

Sistem ODE orde satu memodelkan beberapa variabel yang berubah secara bersamaan dan saling memengaruhi satu sama lain, seperti populasi pemangsa dan mangsa atau penyebaran wabah penyakit. Secara matematis, sistem ini dapat ditulis ringkas dalam bentuk vektor $\frac{d\mathbf{y}}{dt} = \mathbf{f}(t, \mathbf{y})$. Seluruh metode ODE tunggal seperti Euler dan RK4 dapat langsung diterapkan pada sistem dengan menghitung kemiringan tiap variabel lalu memperbarui semuanya secara serentak.

  

### Penjelasan Sederhana

- **Contoh Aplikasi Nyata:** Model pemangsa-mangsa **Lotka-Volterra** ($\frac{dx}{dt} = ax - bxy$, $\frac{dy}{dt} = -cy + dxy$), model epidemi **SIR**, reaksi kimia bolak-balik, dan rangkaian listrik **RLC**.
    
- **Aturan Perhitungan:** Pada setiap langkah waktu, evaluasi seluruh rumus turunan ($f_1, f_2, \dots$) memakai nilai variabel dari **langkah waktu yang sama**, baru kemudian lakukan pembaruan secara serempak.
    

### Contoh Soal (Contoh 5.4 Modul)

**Soal:** Selesaikan model Lotka-Volterra $\frac{dx}{dt} = 0,1x - 0,02xy$ dan $\frac{dy}{dt} = -0,3y + 0,01xy$ dengan kondisi awal $x(0) = 40$ (kelinci) dan $y(0) = 9$ (rubah) memakai RK4 ($h = 0,5$, $1$ langkah, pembulatan dua desimal).

  

**Penyelesaian:**

  

1. **Kemiringan awal ($k_1$):**
    
    $$k_{1,x} = 0,1(40) - 0,02(40)(9) = -3,2, \qquad k_{1,y} = -0,3(9) + 0,01(40)(9) = 0,9$$
    
2. **Kemiringan tengah ($k_2$ di $x = 40 + 0,25(-3,2) = 39,2$ dan $y = 9 + 0,25(0,9) = 9,225$):**
    
    $$k_{2,x} = -3,31, \qquad k_{2,y} = 0,85$$
    
3. **Kemiringan tengah diperbaiki ($k_3$ di $x = 39,17$ dan $y = 9,21$):**
    
    $$k_{3,x} = -3,29, \qquad k_{3,y} = 0,85$$
    
4. **Kemiringan akhir ($k_4$ di $x = 38,36$ dan $y = 9,42$):**
    
    $$k_{4,x} = -3,39, \qquad k_{4,y} = 0,78$$
    
5. **Pembaruan nilai akhir:**
    
    $$x(0,5) = 40 + \frac{0,5}{6}\left[-3,2 + 2(-3,31) + 2(-3,29) - 3,39\right] = 38,35$$
    
    $$y(0,5) = 9 + \frac{0,5}{6}\left[0,9 + 2(0,85) + 2(0,85) + 0,78\right] = 9,42$$
    

**Hasil Akhir:** $x(0,5) \approx 38,35$ kelinci dan $y(0,5) \approx 9,42$ rubah.

#### Penjelasan Tambahan: Darimana Asalnya "Kemiringan Tengah" ($k_2$ dan $k_3$)?

Pada metode **Runge-Kutta Orde 4 (RK4)**, kita tidak hanya memakai kemiringan di awal selang ($t = 0$) seperti pada metode Euler, melainkan mengambil rata-rata terbobot dari $4$ kemiringan: di **awal** ($k_1$), di **tengah waktu** ($k_2$ dan $k_3$), dan di **akhir** ($k_4$).

Karena panjang langkah pada soal adalah $h = 0,5$, posisi **tengah selang waktu** berada di $t = 0 + \frac{h}{2} = 0,25$ (itulah asal munculnya faktor pengali **$0,25$**). Masalahnya, nilai $x$ dan $y$ saat $t = 0,25$ belum diketahui, sehingga harus **ditaksir lebih dulu** dari titik awal $(x_0, y_0) = (40, 9)$:

1. **Asal Kemiringan Tengah Pertama ($k_2$):**
   - **Taksir nilai $(x, y)$ di tengah langkah ($t = 0,25$)** dengan melangkah setengah langkah ($\frac{h}{2} = 0,25$) memakai kemiringan awal $k_1$:
     $$x_{\text{tengah},1} = x_0 + \frac{h}{2}\,k_{1,x} = 40 + 0,25(-3,2) = 39,2$$
     $$y_{\text{tengah},1} = y_0 + \frac{h}{2}\,k_{1,y} = 9 + 0,25(0,9) = 9,225$$
   - **Hitung kemiringannya** dengan memasukkan $(39,2;\; 9,225)$ ke persamaan ODE $\frac{dx}{dt} = 0,1x - 0,02xy$ dan $\frac{dy}{dt} = -0,3y + 0,01xy$:
     $$k_{2,x} = 0,1(39,2) - 0,02(39,2)(9,225) = 3,92 - 7,2324 = -3,3124 \approx -3,31$$
     $$k_{2,y} = -0,3(9,225) + 0,01(39,2)(9,225) = -2,7675 + 3,6162 = 0,8487 \approx 0,85$$

2. **Asal Kemiringan Tengah Diperbaiki ($k_3$):**
   - Karena $k_2$ sudah dihitung di tengah selang, $k_2$ lebih mencerminkan laju perubahan di daerah tengah dibandingkan $k_1$. Maka kita **perbaiki taksiran titik tengahnya** dengan melangkah ulang dari titik awal $(40, 9)$ sejauh $\frac{h}{2} = 0,25$, kali ini memakai kemiringan $k_2$:
     $$x_{\text{tengah},2} = x_0 + \frac{h}{2}\,k_{2,x} = 40 + 0,25(-3,31) = 39,1725 \approx 39,17$$
     $$y_{\text{tengah},2} = y_0 + \frac{h}{2}\,k_{2,y} = 9 + 0,25(0,85) = 9,2125 \approx 9,21$$
   - **Hitung ulang kemiringannya** di titik $(39,17;\; 9,21)$ menggunakan rumus ODE yang sama:
     $$k_{3,x} = 0,1(39,17) - 0,02(39,17)(9,21) \approx -3,30 \quad (\text{pada modul dibulatkan/ditulis } -3,29)$$
     $$k_{3,y} = -0,3(9,21) + 0,01(39,17)(9,21) \approx 0,845 \approx 0,85$$
   *(Perbedaan kecil pada digit terakhir $k_{3,x}$ berasal dari pembulatan angka di modul selama hitungan manual.)*

3. **Mengapa $k_2$ dan $k_3$ dikalikan $2$ pada rumus akhir?**
   Prinsip RK4 mirip dengan **Aturan Simpson $1/3$** pada integral ($1 : 4 : 1$): kemiringan di titik tengah adalah wakil paling baik untuk menggambarkan perilaku kurva sepanjang selang $[0;\; 0,5]$. Bobot $4$ di titik tengah tersebut dibagi rata menjadi $2k_2 + 2k_3$, sehingga rumus akhirnya menjadi $\frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$.

  

## 5.4 Stiff ODE

### Konsep Subbab

_Stiff ODE_ (persamaan diferensial kaku) adalah persamaan yang memiliki komponen berubah sangat cepat sekaligus komponen berubah sangat lambat dalam satu waktu. Metode eksplisit seperti Euler maju dan RK4 dipaksa memakai langkah $h$ yang sangat kecil demi menjaga kestabilan sehingga menjadi sangat lambat dan tidak efisien. Solusi terbaiknya adalah beralih ke **metode implisit** (seperti _Backward Euler_, Trapesium implisit, dan BDF) yang tetap stabil meskipun memakai langkah $h$ besar.

  

### Penjelasan Sederhana

- **Cara Mendeteksi _Stiff ODE_:** Terdapat konstanta peluruhan sangat besar (misalnya $y' = -1000y + 1000$), atau metode eksplisit meledak kecuali $h$ diturunkan hingga $10^{-4}$ atau lebih kecil.
    
- **Perbandingan Metode Eksplisit vs Implisit:**
    

|**Metode**|**Rumus Pembaruan**|**Karakteristik Kestabilan & Perilaku**|
|---|---|---|
|**Forward Euler** (Eksplisit)|$y_{n+1} = y_n + h\,f(t_n, y_n)$|Langsung dihitung, tetapi meledak jika $h > 2/\lambda$|
|**Backward Euler** (Implisit / BDF1)|$y_{n+1} = y_n + h\,f(t_{n+1}, y_{n+1})$|**A-stabil & L-stabil** (faktor penguat $\frac{1}{1+\lambda h}$ selalu di antara $0$ dan $1$; stabil tanpa syarat dan meredam komponen cepat)|
|**Trapesium Implisit**|$y_{n+1} = y_n + \frac{h}{2}[f(t_n, y_n) + f(t_{n+1}, y_{n+1})]$|Orde $2$ dan **A-stabil**, tetapi **tidak L-stabil** (faktor penguat $\frac{1-\lambda h/2}{1+\lambda h/2} \to -1$ sehingga berayun lama)|
|**BDF2**|$y_{n+1} = \frac{4}{3}y_n - \frac{1}{3}y_{n-1} + \frac{2h}{3}f(t_{n+1}, y_{n+1})$|Orde $2$, **A-stabil & L-stabil** (pilihan utama perangkat lunak profesional)|

- **Cara Menyelesaikan Persamaan Implisit:** Karena $y_{n+1}$ muncul di kedua ruas, selesaikan secara **analitik** jika persamaannya linear ($y' = ay + b \implies y_{n+1} = \frac{y_n + hb}{1 - ha}$), atau gunakan **Metode Newton-Raphson** jika tak linear.
    

### Contoh Soal (Contoh 5.5 Modul)

**Soal:** Selesaikan $y' = -1000y + 1000$, $y(0) = 0$ dengan $h = 0,005$ ($2,5\times$ batas stabil Euler maju $h \le 0,002$) memakai _Forward Euler_ dan _Backward Euler_ selama $3$ langkah.

  

**Penyelesaian:**

  

1. **Backward Euler:** Substitusikan $f(t_{n+1}, y_{n+1}) = -1000y_{n+1} + 1000$:
    
    $$y_{n+1} = y_n + 0,005(-1000y_{n+1} + 1000) = y_n - 5y_{n+1} + 5 \implies y_{n+1} = \frac{y_n + 5}{6}$$
    
    - $y_1 = \frac{0 + 5}{6} = 0,8333$
        
    - $y_2 = \frac{0,8333 + 5}{6} = 0,9722$
        
    - $y_3 = \frac{0,9722 + 5}{6} = 0,9954$
        
2. **Forward Euler:** $y_{n+1} = y_n + 0,005(-1000y_n + 1000) = -4y_n + 5$, sehingga menghasilkan $y_1 = 5$, $y_2 = -15$, dan $y_3 = 65$ (meledak).
    

**Hasil Akhir:** _Backward Euler_ konvergen stabil menuju solusi eksak $1,0000$, sedangkan _Forward Euler_ langsung meledak.

  

## Latihan Soal Tingkat Menengah (Bab 5) & Pembahasan Runtut

### Soal 1: Ekstrapolasi Richardson pada ODE dengan Metode Heun

Diberikan _Initial Value Problem_ berikut:

  

$$\frac{dy}{dt} = -2y + t, \qquad y(0) = 1$$

1. Hitung hampiran $y(0,4)$ menggunakan **Metode Heun** dengan ukuran langkah besar $h = 0,4$ ($1$ langkah) dan ukuran langkah kecil $h/2 = 0,2$ ($2$ langkah).
    
2. Gabungkan kedua hasil tersebut menggunakan **Ekstrapolasi Richardson** (ingat orde global Metode Heun adalah $p = 2$), lalu hitung error mutlaknya terhadap nilai eksak $y(0,4) = 0,5(0,4) - 0,25 + 1,25e^{-0,8} \approx 0,511661$.
    

#### Pembahasan Runtut Soal 1

1. **Menghitung $y(0,4)$ dengan Metode Heun:**
    
    - **Dengan $h = 0,4$ ($1$ langkah dari $t = 0 \to 0,4$):**
        
        - $k_1 = f(0,\; 1) = -2(1) + 0 = -2$
            
        - $\tilde{y}_1 = 1 + 0,4(-2) = 0,2$
            
        - $k_2 = f(0,4;\; 0,2) = -2(0,2) + 0,4 = 0$
            
        - $y(h=0,4) = 1 + \frac{0,4}{2}(-2 + 0) = 0,600000$
            
    - **Dengan $h = 0,2$ ($2$ langkah):**
        
        - _Langkah 1 ($t = 0 \to 0,2$):_
            
            - $k_1 = f(0,\; 1) = -2$
                
            - $\tilde{y}_1 = 1 + 0,2(-2) = 0,6$
                
            - $k_2 = f(0,2;\; 0,6) = -2(0,6) + 0,2 = -1,0$
                
            - $y_1 = 1 + \frac{0,2}{2}(-2 - 1,0) = 0,700000$
                
        - _Langkah 2 ($t = 0,2 \to 0,4$):_
            
            - $k_1 = f(0,2;\; 0,7) = -2(0,7) + 0,2 = -1,2$
                
            - $\tilde{y}_2 = 0,7 + 0,2(-1,2) = 0,46$
                
            - $k_2 = f(0,4;\; 0,46) = -2(0,46) + 0,4 = -0,52$
                
            - $y(h=0,2) = 0,7 + \frac{0,2}{2}(-1,2 - 0,52) = 0,528000$
                
2. **Ekstrapolasi Richardson ($p = 2 \implies 2^2 = 4$):**
    
    $$y_{\text{ext}} = \frac{4\,y(0,2) - y(0,4)}{4 - 1} = \frac{4(0,528000) - 0,600000}{3} = \frac{2,112000 - 0,600000}{3} = 0,504000$$
    
    - **Error Mutlak:** $\vert{}0,504000 - 0,511661\vert{} = 0,007661$ (turun lebih dari $2\times$ dibandingkan hasil Heun $h = 0,2$ yang error-nya $0,016339$).
        

### Soal 2: Konversi ODE Orde Dua (Osilator Teredam) ke Sistem Orde Satu

Sebuah sistem pegas teredam memenuhi persamaan diferensial orde dua:

  

$$y'' + 2y' + 5y = 0, \qquad y(0) = 2, \qquad y'(0) = 0$$

1. Ubahlah persamaan diferensial orde dua tersebut menjadi **sistem ODE orde satu** beserta kondisi awalnya.
    
2. Selesaikan sistem tersebut menggunakan **Metode Euler** dengan $h = 0,1$ selama $2$ langkah untuk menaksir posisi $y(0,2)$ dan kecepatan $y'(0,2)$.
    

#### Pembahasan Runtut Soal 2

1. **Konversi ke Sistem Orde Satu:**
    
    - Definisikan $y_1 = y$ (posisi) dan $y_2 = y'$ (kecepatan).
        
    - Isolasi turunan tertinggi $y'' = -2y' - 5y$, sehingga sistemnya adalah:
        
        $$\frac{dy_1}{dt} = y_2, \qquad \frac{dy_2}{dt} = -5y_1 - 2y_2$$
        
    - Kondisi awal: $y_1(0) = 2$ dan $y_2(0) = 0$.
        
2. **Penyelesaian dengan Metode Euler ($h = 0,1$):**
    
    - **Langkah 1 ($t = 0 \to 0,1$):**
        
        - Hitung turunan pada titik awal $(2,\; 0)$:
            
            $$y_1' = 0, \qquad y_2' = -5(2) - 2(0) = -10$$
            
        - Perbarui kedua variabel bersamaan:
            
            $$y_1(0,1) = 2 + 0,1(0) = 2,0000, \qquad y_2(0,1) = 0 + 0,1(-10) = -1,0000$$
            
    - **Langkah 2 ($t = 0,1 \to 0,2$):**
        
        - Hitung turunan pada titik baru $(2,0;\; -1,0)$:
            
            $$y_1' = -1,0, \qquad y_2' = -5(2,0) - 2(-1,0) = -10 + 2 = -8,0$$
            
        - Perbarui kedua variabel bersamaan:
            
            $$y_1(0,2) = 2,0 + 0,1(-1,0) = 1,9000, \qquad y_2(0,2) = -1,0 + 0,1(-8,0) = -1,8000$$
            

**Hasil Akhir:** Posisi $y(0,2) \approx 1,9000$ dan kecepatan $y'(0,2) \approx -1,8000$.

  

### Soal 3: Perbandingan _Backward Euler_ dan Trapesium Implisit pada _Stiff ODE_

Diberikan persamaan diferensial kaku (_stiff ODE_):

  

$$\frac{dy}{dt} = -50y + 100, \qquad y(0) = 0$$

Jika digunakan langkah waktu $h = 0,1$ (yang melanggar syarat stabilitas _Forward Euler_ $h \le \frac{2}{50} = 0,04$), hitunglah $2$ langkah pertama ($t = 0,1$ dan $t = 0,2$) menggunakan:

  

1. **Metode _Backward Euler_**
    
2. **Metode Trapesium Implisit**, lalu jelaskan mengapa nilai pada metode Trapesium Implisit sempat melampaui nilai tunak $y = 2$.
    

#### Pembahasan Runtut Soal 3

1. **Metode _Backward Euler_ ($h = 0,1$):**
    
    - Susun persamaan implisit:
        
        $$y_{n+1} = y_n + 0,1(-50y_{n+1} + 100) = y_n - 5y_{n+1} + 10$$
        
    - Isolasi $y_{n+1}$:
        
        $$6y_{n+1} = y_n + 10 \implies y_{n+1} = \frac{y_n + 10}{6}$$
        
    - Hitung $2$ langkah dari $y_0 = 0$:
        
        - $y_1 = \frac{0 + 10}{6} = \frac{10}{6} \approx 1,666667$
            
        - $y_2 = \frac{1,666667 + 10}{6} = \frac{11,666667}{6} \approx 1,944444$
            
2. **Metode Trapesium Implisit ($h = 0,1$):**
    
    - Susun persamaan implisit:
        
        $$y_{n+1} = y_n + \frac{0,1}{2}\left[(-50y_n + 100) + (-50y_{n+1} + 100)\right]$$
        
        $$y_{n+1} = y_n - 2,5y_n - 2,5y_{n+1} + 10$$
        
    - Isolasi $y_{n+1}$:
        
        $$3,5y_{n+1} = -1,5y_n + 10 \implies y_{n+1} = \frac{-1,5y_n + 10}{3,5}$$
        
    - Hitung $2$ langkah dari $y_0 = 0$:
        
        - $y_1 = \frac{-1,5(0) + 10}{3,5} = \frac{10}{3,5} \approx 2,857143$
            
        - $y_2 = \frac{-1,5(2,857143) + 10}{3,5} = \frac{5,714286}{3,5} \approx 1,632653$
            
    - **Penjelasan Perilaku:** Untuk $\lambda h = 50(0,1) = 5$, faktor penguat metode Trapesium Implisit bernilai negatif, yaitu $\frac{1 - 5/2}{1 + 5/2} = -\frac{1,5}{3,5} \approx -0,429$. Karena metode Trapesium Implisit **tidak bersifat _L-stabil_**, ia tidak langsung memadamkan komponen cepat, melainkan memantulkan nilai $y$ naik-turun di sekitar solusi tunak $y = 2$ ($2,86 \to 1,63 \to \dots$).
        

Apakah penjelasan sederhana untuk **Bab 5** ini sudah mudah kamu pahami, dan apakah kamu siap melanjutkan ke bab terakhir yaitu **Bab 6 (Persamaan Diferensial Parsial)**?