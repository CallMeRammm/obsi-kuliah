# Bab 3: Integrasi Numerik II — Ekstrapolasi, Romberg, Adaptif, dan Kuadratur Gauss

Bab ini membahas cara meningkatkan ketelitian integrasi numerik secara drastis tanpa harus memotong kurva menjadi ribuan bagian seperti pada Bab 1 dan Bab 2.

## 3.1 Kelemahan Metode Sebelumnya

### Konsep Subbab

Metode _Riemann sum_ dan rumus Newton-Cotes membagi selang integrasi menggunakan titik-titik yang berjarak sama. Pembagian jarak yang seragam ini menjadi boros hitungan dan tidak akurat saat menghadapi fungsi yang perilakunya ekstrem. Oleh karena itu, diperlukan metode baru yang jauh lebih efisien.

### Penjelasan Sederhana

Ada tiga jenis persoalan yang membuat metode jarak seragam kewalahan:

- **Selang terlalu panjang** ($\int_{0}^{1000} e^{-x^2}\,dx$): Hampir sepanjang selang nilai fungsinya $0$, tetapi titik seragam tetap menghitung area kosong tersebut.
- **Fungsi berayun cepat** ($\int_{0}^{100} \sin(x^2)\,dx$): Gelombang semakin rapat di bagian kanan sehingga titik yang terlalu jarang akan melewatkan puncak dan lembah kurva.
- **Titik singularitas** ($\int_{0}^{1} \frac{1}{\sqrt{x}}\,dx$): Di ujung $x = 0$, nilai fungsi menjadi tak hingga ($\infty$), sehingga Trapesium dan Simpson langsung gagal karena pembagian dengan nol.

### Contoh Penerapan

**Soal:** Mengapa $\int_{0}^{1} \frac{1}{\sqrt{x}}\,dx$ tidak bisa langsung dihitung memakai Aturan Trapesium?

**Penyelesaian:** Rumus Trapesium wajib menghitung nilai fungsi di kedua titik ujung, termasuk $f(0)$. Saat $x = 0$ dimasukkan, muncul $\frac{1}{\sqrt{0}} = \infty$, sehingga perhitungan komputer langsung terhenti (_error_ pembagian dengan nol).

## 3.2 Ekstrapolasi Richardson

### Konsep Subbab

Ekstrapolasi Richardson adalah teknik menggabungkan dua hasil hampiran yang memiliki ukuran langkah berbeda ($h$ dan $h/2$) untuk saling menghapus error utamanya. Karena pola penyusutan error suatu metode sudah diketahui ($\mathcal{O}(h^p)$), kita dapat menaksir nilai limit saat $h \to 0$. Hasilnya, ketelitian melonjak tajam hanya dengan satu baris hitungan tambahan.

### Penjelasan Sederhana

Jika suatu metode memiliki orde error $p$, rumus umum Ekstrapolasi Richardson adalah:

$$I \approx \frac{2^p I(h/2) - I(h)}{2^p - 1}$$

Untuk ujian, cukup ingat dua bentuk yang paling sering dipakai:

- **Untuk Aturan Trapesium ($p = 2 \implies 2^2 = 4$):**
  $$I \approx \frac{4\,T(h/2) - T(h)}{3}$$
- **Untuk Aturan Simpson ($p = 4 \implies 2^4 = 16$):**
  $$I \approx \frac{16\,S(h/2) - S(h)}{15}$$

**Syarat wajib:** Fungsi harus mulus (tidak ada nilai tak hingga), orde $p$ harus sesuai metodenya, dan langkah $h$ sudah cukup kecil.

### Contoh Soal (Contoh 3.1 Modul)

**Soal:** Untuk $\int_{0}^{1} e^x\,dx$ (nilai eksak $1,718282$), diketahui hasil Trapesium $T(0,25) = 1,727222$ dan $T(0,125) = 1,720519$. Lakukan Ekstrapolasi Richardson.

**Penyelesaian:**

1. Karena memakai Trapesium, ordenya adalah $p = 2$ (faktor pengali $4$).
2. Masukkan ke rumus:

   $$I \approx \frac{4(1,720519) - 1,727222}{4 - 1} = \frac{6,882076 - 1,727222}{3} = 1,718284$$

**Hasil Akhir:** $1,718284$ (error langsung menyusut sekitar $1000$ kali lipat menjadi $2,3 \times 10^{-6}$).

## 3.3 Integrasi Romberg

### Konsep Subbab

Integrasi Romberg adalah penerapan Ekstrapolasi Richardson secara berulang pada hasil Aturan Trapesium yang disusun dalam tabel segitiga. Setiap kolom baru menaikkan orde akurasi sebesar dua tingkat ($\mathcal{O}(h^2) \to \mathcal{O}(h^4) \to \mathcal{O}(h^6)$) dengan faktor pengali $4^j$. Metode ini juga sangat hemat karena mendaur ulang titik evaluasi dari baris sebelumnya.

### Penjelasan Sederhana

- **Mengapa pengalinya $4^j$?** Error Aturan Trapesium hanya memuat pangkat genap ($h^2, h^4, h^6, \dots$). Setiap langkah ekstrapolasi menaikkan pangkat error sebesar $2$, sehingga faktor pengalinya adalah $2^{2j} = 4^j$ ($4, 16, 64, \dots$).
- **Cara mengisi tabel Romberg:**
  1. **Kolom pertama ($R_{k,0}$):** Isi dengan hasil Trapesium untuk $n = 1, 2, 4, 8, \dots$ segmen. Untuk menghemat hitungan, pakai ulang hasil baris atasnya:

     $$T(h/2) = \frac{1}{2}T(h) + \frac{h}{2}\sum f(\text{titik tengah baru})$$

  2. **Kolom berikutnya ($R_{k,j}$):** Hitung dari angka di kiri ($R_{k, j-1}$) dan kiri-atas ($R_{k-1, j-1}$):

     $$R_{k,j} = \frac{4^j R_{k, j-1} - R_{k-1, j-1}}{4^j - 1}$$
- **Kapan berhenti?** Saat selisih dua angka diagonal berurutan $\vert{}R_{k,k} - R_{k-1, k-1}\vert{} < \epsilon$.

### Contoh Soal (Contoh 3.2 Modul)

**Soal:** Susun tabel Romberg untuk $\int_{0}^{1} e^x\,dx$ hingga $R_{2,2}$.

**Penyelesaian:**

1. **Kolom 0 (Trapesium):** $R_{0,0} = 1,859141$ ($n=1$), $R_{1,0} = 1,753931$ ($n=2$), dan $R_{2,0} = 1,727222$ ($n=4$).
2. **Kolom 1 ($j = 1 \implies$ pengali $4$, pembagi $3$):**

   $$R_{1,1} = \frac{4(1,753931) - 1,859141}{3} = 1,718861, \qquad R_{2,1} = \frac{4(1,727222) - 1,753931}{3} = 1,718319$$

3. **Kolom 2 ($j = 2 \implies$ pengali $16$, pembagi $15$):**

   $$R_{2,2} = \frac{16(1,718319) - 1,718861}{15} = 1,718283$$

| **kkk** | **nnn** | **Rk,0R\_{k,0}Rk,0​** | **Rk,1R\_{k,1}Rk,1​** | **Rk,2R\_{k,2}Rk,2​** |
| ------- | ------- | --------------------- | --------------------- | --------------------- |
| $0$     | $1$     | $1,859141$            | —                     | —                     |
| $1$     | $2$     | $1,753931$            | $1,718861$            | —                     |
| $2$     | $4$     | $1,727222$            | $1,718319$            | **$1,718283$**        |

**Hasil Akhir:** $R_{2,2} = 1,718283$ (error sangat kecil $8,6 \times 10^{-7}$ hanya dengan $5$ titik).

## 3.4 Integrasi Adaptif

### Konsep Subbab

Integrasi Adaptif membagi selang integrasi secara dinamis menyesuaikan bentuk kurva fungsi. Bagian kurva yang curam atau berubah cepat akan dipotong sangat rapat, sedangkan bagian yang landai cukup dipotong secara kasar. Dengan cara ini, akurasi tinggi tercapai tanpa membuang perhitungan di area yang datar.

### Penjelasan Sederhana

Langkah-langkah algoritma Integrasi Adaptif berbasis Simpson $1/3$:

1. Hitung Simpson $1$ segmen pada selang penuh $[a, b]$ dengan titik tengah $m = \frac{a+b}{2}$:

   $$S(a, b) = \frac{b - a}{6}\left[f(a) + 4f(m) + f(b)\right]$$

2. Bagi dua selang menjadi $[a, m]$ dan $[m, b]$, lalu hitung Simpson masing-masing ($S_1$ dan $S_2$).
3. Cek toleransi: jika $\vert{}S_1 + S_2 - S\vert{} < 15\epsilon$, **terima** hasilnya dengan tambahan koreksi:

   $$I \approx S_1 + S_2 + \frac{S_1 + S_2 - S}{15}$$

4. Jika belum memenuhi syarat, ulangi langkah 1–3 untuk masing-masing paruh dengan toleransi $\epsilon / 2$.

_(Catatan: Angka $15$ berasal dari orde Simpson $p = 4$, yaitu $2^4 - 1 = 15$)_.

### Contoh Soal (Contoh 3.3 Modul)

**Soal:** Lakukan langkah pengecekan pertama integrasi adaptif untuk $\int_{-1}^{1} \frac{1}{1 + 25x^2}\,dx$.

**Penyelesaian:**

1. Hitung selang penuh $[-1, 1]$ ($m = 0$):

   $$S(-1, 1) = \frac{2}{6}\left[\frac{1}{26} + 4(1) + \frac{1}{26}\right] = 1,358974$$

2. Bagi dua menjadi $[-1, 0]$ dan $[0, 1]$, diperoleh jumlah kedua paruh $S_1 + S_2 = 0,530062$.
3. Cek selisihnya: $\vert{}0,530062 - 1,358974\vert{} = 0,828912$.

**Hasil Akhir:** Karena selisih $0,828912$ jauh lebih besar dari $15\epsilon$, selang **ditolak** dan wajib dibagi lagi.

## 3.5 Kuadratur Gauss

### Konsep Subbab

Berbeda dengan metode sebelumnya yang menggunakan titik berjarak sama, Kuadratur Gauss memilih lokasi titik dan bobotnya secara optimal di dalam selang. Hanya dengan $n$ titik, rumus ini sudah eksak untuk polinomial hingga derajat $2n - 1$. Karena tidak memakai titik ujung, metode ini juga aman untuk fungsi yang bernilai tak hingga di ujung selang.

### Penjelasan Sederhana

- **Rumus Baku pada Selang $[-1, 1]$:**
  $$\int_{-1}^{1} f(t)\,dt \approx \sum_{i=1}^{n} w_i f(t_i)$$
- **Tabel Titik & Bobot Gauss-Legendre:**
  | **Jumlah Titik (nnn)** | **Lokasi Titik (tit_iti​)**       | **Bobot (wiw_iwi​)**   | **Eksak Hingga Derajat** |
  | ---------------------- | --------------------------------- | ---------------------- | ------------------------ |
  | $2$                    | $\pm 0,577350$ ($\pm 1/\sqrt{3}$) | $1;\; 1$               | $3$                      |
  | $3$                    | $0;\; \pm 0,774597$               | $0,888889;\; 0,555556$ | $5$                      |
- **Wajib Ubah Selang $[a, b]$ ke $[-1, 1]$:** Jika batas integral bukan $[-1, 1]$, ubah variabelnya dulu dengan:
  $$x = \frac{b - a}{2}t + \frac{a + b}{2} \qquad \text{dan} \qquad dx = \frac{b - a}{2}\,dt$$
  lalu masukkan ke rumus:
  $$\int_{a}^{b} f(x)\,dx \approx \frac{b - a}{2}\sum_{i=1}^{n} w_i f(x_i)$$

### Contoh Soal (Contoh 3.4 Modul)

**Soal:** Hitung $\int_{0}^{1} e^x\,dx$ dengan Kuadratur Gauss $2$ titik ($n = 2$).

**Penyelesaian:**

1. **Transformasi selang $[0, 1]$ ($a = 0, b = 1$):**

   $$x = \frac{1 - 0}{2}t + \frac{0 + 1}{2} = 0,5t + 0,5 \qquad \text{dan} \qquad dx = 0,5\,dt$$

2. **Petakan titik $t = \pm 0,577350$ ke variabel $x$:**
   - $x_1 = 0,5(-0,577350) + 0,5 = 0,211325$
   - $x_2 = 0,5(+0,577350) + 0,5 = 0,788675$

3. **Evaluasi dan jumlahkan ($w_1 = w_2 = 1$):**

   $$I \approx 0,5\left[1(e^{0,211325}) + 1(e^{0,788675})\right] = 0,5(1,235314 + 2,200479) = 1,717896$$

**Hasil Akhir:** $1,717896$ (error hanya $3,9 \times 10^{-4}$ dari $2$ evaluasi fungsi saja).

## 3.6 Perbandingan dan Pemilihan Metode

### Konsep Subbab

Setiap metode integrasi memiliki kelebihan dan batasan masing-masing bergantung pada bentuk fungsi serta jenis datanya. Memilih metode yang tepat akan menghemat jumlah evaluasi fungsi sekaligus menjaga akurasi. Selain itu, menyederhanakan soal secara aljabar sering kali jauh lebih ampuh daripada langsung memakai rumus numerik.

### Penjelasan Sederhana

Panduan cepat memilih metode saat ujian:

- **Ekstrapolasi Richardson:** Dipakai jika sudah ada dua hasil ($h$ dan $h/2$) pada fungsi mulus.
- **Integrasi Romberg:** Terbaik untuk fungsi mulus yang rumusnya diketahui.
- **Integrasi Adaptif:** Terbaik untuk fungsi yang melonjak tajam di sebagian kecil selang saja.
- **Kuadratur Gauss:** Paling hemat titik dan aman untuk singularitas di ujung selang, tetapi **tidak bisa dipakai untuk data tabel/sensor** karena titiknya tidak berjarak sama.

### Contoh Soal (Contoh 3.5 Modul)

**Soal:** Sederhanakan $\int_{0}^{1} \frac{1}{\sqrt{x}}\,dx$ agar bebas dari singularitas di $x = 0$.

**Penyelesaian:** Substitusikan $x = u^2$ sehingga $\sqrt{x} = u$ dan $dx = 2u\,du$ (batas tetap $0$ sampai $1$):

$$\int_{0}^{1} \frac{1}{u} \cdot 2u\,du = \int_{0}^{1} 2\,du = 2$$

**Hasil Akhir:** Fungsi barunya menjadi konstanta mulus $2$ yang langsung eksak dengan metode apa pun.

## Latihan Soal Tingkat Menengah (Bab 3) & Pembahasan Runtut

### Soal 1: Menyusun Tabel Romberg

Susunlah tabel Integrasi Romberg hingga tingkat $R_{2,2}$ untuk integral berikut (nilai eksak $= 2$):

$$I = \int_{0}^{\pi} \sin x\,dx$$

Gunakan rumus daur ulang titik $T(h/2) = \frac{1}{2}T(h) + \frac{h}{2}\sum f(\text{titik baru})$ untuk mengisi kolom pertama.

#### Pembahasan Runtut Soal 1

1. **Isi Kolom Pertama ($j = 0$):**
   - $k = 0$ ($n = 1, h = \pi$): $R_{0,0} = \frac{\pi}{2}[\sin(0) + \sin(\pi)] = 0,000000$.
   - $k = 1$ ($n = 2, h = \frac{\pi}{2}$, titik baru $x = \frac{\pi}{2}$):
     $$R_{1,0} = \frac{1}{2}(0) + \frac{\pi}{2}\sin\left(\frac{\pi}{2}\right) = 1,570796$$
   - $k = 2$ ($n = 4, h = \frac{\pi}{4}$, titik baru $x = \frac{\pi}{4}$ dan $\frac{3\pi}{4}$):
     $$R_{2,0} = \frac{1}{2}(1,570796) + \frac{\pi}{4}\left[\sin\left(\frac{\pi}{4}\right) + \sin\left(\frac{3\pi}{4}\right)\right] = 0,785398 + 0,785398(1,414214) = 1,896119$$

2. **Isi Kolom Kedua ($j = 1$, pengali $4$, pembagi $3$):**
   - $R_{1,1} = \frac{4(1,570796) - 0}{3} = 2,094395$
   - $R_{2,1} = \frac{4(1,896119) - 1,570796}{3} = 2,004560$

3. **Isi Kolom Ketiga ($j = 2$, pengali $16$, pembagi $15$):**
   - $R_{2,2} = \frac{16(2,004560) - 2,094395}{15} = 1,998571$

**Hasil Akhir:** $R_{2,2} = 1,998571$ (error hanya $\vert{}1,998571 - 2\vert{} = 0,001429$).

### Soal 2: Uji Toleransi Integrasi Adaptif

Diberikan integral $I = \int_{0}^{2} \frac{1}{1 + x^2}\,dx$ dengan target toleransi $\epsilon = 0,001$.

1. Lakukan langkah pertama integrasi adaptif pada $[0, 2]$ (hitung $S(0, 2)$, $S_1 = S(0, 1)$, dan $S_2 = S(1, 2)$). Apakah selang $[0, 2]$ langsung diterima?
2. Pada pembagian berikutnya untuk paruh kiri $[0, 1]$ (toleransi menjadi $\epsilon/2 = 0,0005$), diketahui $S(0;\; 0,5) = 0,463725$ dan $S(0,5;\; 1) = 0,321667$. Buktikan apakah paruh kiri $[0, 1]$ diterima, lalu hitung nilai akhirnya dengan koreksi Richardson!

#### Pembahasan Runtut Soal 2

1. **Pengecekan Tingkat Pertama pada $[0, 2]$ (Batas $15\epsilon = 0,015$):**
   - $S(0, 2) = \frac{2 - 0}{6}[f(0) + 4f(1) + f(2)] = \frac{1}{3}[1 + 4(0,5) + 0,2] = 1,066667$.
   - $S_1 = S(0, 1) = \frac{1 - 0}{6}[f(0) + 4f(0,5) + f(1)] = \frac{1}{6}[1 + 4(0,8) + 0,5] = 0,783333$.
   - $S_2 = S(1, 2) = \frac{2 - 1}{6}[f(1) + 4f(1,5) + f(2)] = \frac{1}{6}[0,5 + 4(0,307692) + 0,2] = 0,321795$.
   - Selisih: $\vert{}(0,783333 + 0,321795) - 1,066667\vert{} = \vert{}1,105128 - 1,066667\vert{} = 0,038462$.
   - Karena $0,038462 > 0,015$, selang $[0, 2]$ **ditolak** dan harus dibagi dua.

2. **Pengecekan Paruh Kiri $[0, 1]$ (Batas $15(\epsilon/2) = 15 \times 0,0005 = 0,0075$):**
   - Jumlah dua sub-paruh: $0,463725 + 0,321667 = 0,785392$.
   - Selisih terhadap $S_1 = 0,783333$: $\vert{}0,785392 - 0,783333\vert{} = 0,002059$.
   - Karena $0,002059 < 0,0075$, paruh kiri $[0, 1]$ **diterima**.
   - Nilai akhir dengan koreksi Richardson:
     $$I_{[0,1]} \approx 0,785392 + \frac{0,002059}{15} = 0,785529$$

### Soal 3: Kuadratur Gauss dengan Transformasi Selang

Hampiri nilai integral $I = \int_{1}^{3} \ln x\,dx$ menggunakan **Kuadratur Gauss-Legendre dua titik** ($t = \pm 0,577350$ dan $w = 1$), lalu hitung error mutlaknya terhadap nilai eksak $3\ln 3 - 2 \approx 1,295837$.

#### Pembahasan Runtut Soal 3

1. **Ubah selang $[1, 3]$ ($a = 1, b = 3$) ke $[-1, 1]$:**

   $$x = \frac{3 - 1}{2}t + \frac{1 + 3}{2} = t + 2 \qquad \text{dan} \qquad dx = \frac{3 - 1}{2}\,dt = 1\,dt$$

2. **Hitung titik $x_1$ dan $x_2$:**
   - $x_1 = -0,577350 + 2 = 1,422650 \implies f(x_1) = \ln(1,422650) = 0,352521$
   - $x_2 = +0,577350 + 2 = 2,577350 \implies f(x_2) = \ln(2,577350) = 0,946762$

3. **Masukkan ke rumus Kuadratur Gauss ($w_1 = w_2 = 1$):**

   $$I \approx 1 \cdot \left[1(0,352521) + 1(0,946762)\right] = 1,299283$$

4. **Hitung error mutlak:**

   $$\text{Error} = \vert{}1,299283 - 1,295837\vert{} = 0,003446$$

Apakah format ringkas dan langsung ke inti pada **Bab 3** ini sudah jauh lebih nyaman untuk kamu pelajari, dan apakah kamu siap lanjut ke **Bab 4 (Persamaan Diferensial Biasa I)** dengan gaya penjelasan sederhana seperti ini?

## Penjelasan tambahan

### 1. Asal Nilai Titik ($t_i$) dan Bobot / *Weight* ($w_i$) pada Kuadratur Gauss

#### Apakah nilainya baku atau bisa dicari sendiri?
Nilai titik ($t_i$) dan bobot ($w_i$) pada Kuadratur Gauss-Legendre **bukan angka tebakan yang ditetapkan sepihak**, melainkan **bisa dicari (diturunkan) sendiri** secara matematis. Namun, karena hasil penurunan untuk selang standar $[-1, 1]$ selalu sama untuk setiap jumlah titik $n$, nilai-nilai tersebut **sudah dibakukan menjadi tabel referensi** agar kita tidak perlu mengulang penurunan aljabar yang panjang setiap kali menghitung integral.

#### Cara 1: Metode Koefisien Tak Tentu (Memaksa Eksak untuk Polinomial)
Prinsip Kuadratur Gauss $n$-titik pada $[-1, 1]$ adalah memilih $n$ buah titik $t_i$ dan $n$ buah bobot $w_i$ (total ada $2n$ variabel tak diketahui) agar rumus:

$$\int_{-1}^{1} f(t)\,dt \approx \sum_{i=1}^{n} w_i f(t_i)$$

bernilai **eksak (error $= 0$)** untuk semua fungsi basis polinomial $f(t) = 1, t, t^2, \dots, t^{2n-1}$ (sebanyak $2n$ persamaan).

**Contoh penurunan untuk $n = 2$** ($4$ variabel: $w_1, w_2, t_1, t_2$, harus eksak hingga derajat $2(2)-1 = 3$):

1. Untuk $f(t) = 1$: $\displaystyle \int_{-1}^{1} 1\,dt = 2 \implies w_1 + w_2 = 2$
2. Untuk $f(t) = t$: $\displaystyle \int_{-1}^{1} t\,dt = 0 \implies w_1 t_1 + w_2 t_2 = 0$
3. Untuk $f(t) = t^2$: $\displaystyle \int_{-1}^{1} t^2\,dt = \frac{2}{3} \implies w_1 t_1^2 + w_2 t_2^2 = \frac{2}{3}$
4. Untuk $f(t) = t^3$: $\displaystyle \int_{-1}^{1} t^3\,dt = 0 \implies w_1 t_1^3 + w_2 t_2^3 = 0$

**Menyelesaikan sistem persamaan tersebut:**
- Dari persamaan (2) diperoleh $w_1 t_1 = -w_2 t_2$. Substitusikan ke persamaan (4):
  $$(-w_2 t_2)t_1^2 + w_2 t_2^3 = 0 \implies w_2 t_2 (t_2^2 - t_1^2) = 0$$
  Karena $w_2 \neq 0$ dan $t_1 \neq t_2$ (serta tidak mungkin keduanya $0$ karena melanggar persamaan 3), maka $t_2^2 = t_1^2 \implies t_1 = -t_2$ (letaknya simetris terhadap $0$).
- Masukkan $t_1 = -t_2$ ke persamaan (2): $w_1(-t_2) + w_2 t_2 = 0 \implies w_1 = w_2$.
- Masukkan ke persamaan (1): $w_1 + w_2 = 2 \implies \mathbf{w_1 = w_2 = 1}$.
- Masukkan ke persamaan (3): $1 \cdot t_1^2 + 1 \cdot t_2^2 = \frac{2}{3} \implies 2t_2^2 = \frac{2}{3} \implies \mathbf{t = \pm \frac{1}{\sqrt{3}} \approx \pm 0,577350}$.

#### Cara 2: Menggunakan Polinomial Legendre (Lebih Praktis untuk $n \ge 3$)
Untuk $n$ yang lebih besar, menyelesaikan sistem persamaan nonlinear secara langsung cukup rumit. Secara teori, titik dan bobot Gauss-Legendre dapat dicari dalam dua tahap terpisah:

1. **Cari titik $t_i$ dari akar Polinomial Legendre $P_n(t) = 0$:**
   - Untuk $n = 2$: $P_2(t) = \frac{1}{2}(3t^2 - 1) = 0 \implies t = \pm \frac{1}{\sqrt{3}} \approx \pm 0,577350$.
   - Untuk $n = 3$: $P_3(t) = \frac{1}{2}(5t^3 - 3t) = 0 \implies t = 0$ dan $t = \pm \sqrt{\frac{3}{5}} \approx \pm 0,774597$.

2. **Cari bobot $w_i$ setelah $t_i$ diketahui** (bisa dengan rumus turunan Legendre $w_i = \frac{2}{(1 - t_i^2)[P_n'(t_i)]^2}$, integral basis Lagrange $\int_{-1}^{1} L_i(t)\,dt$, atau cukup memasukkan nilai $t_i$ ke persamaan linear momen $f(t) = 1, t, \dots, t^{n-1}$).
   Contoh untuk $n = 3$ ($t_1 = -\sqrt{3/5},\; t_2 = 0,\; t_3 = +\sqrt{3/5}$, dan karena simetris maka $w_1 = w_3$):
   - Dari $f(t) = 1$: $w_1 + w_2 + w_3 = 2 \implies 2w_1 + w_2 = 2$
   - Dari $f(t) = t^2$: $w_1\left(\frac{3}{5}\right) + w_2(0) + w_3\left(\frac{3}{5}\right) = \frac{2}{3} \implies \frac{6}{5}w_1 = \frac{2}{3} \implies \mathbf{w_1 = w_3 = \frac{5}{9} \approx 0,555556}$
   - Substitusi kembali: $\mathbf{w_2 = 2 - 2\left(\frac{5}{9}\right) = \frac{8}{9} \approx 0,888889}$

*(Catatan: Untuk Kuadratur Gauss-Legendre pada selang baku $[-1, 1]$, jumlah seluruh bobot selalu $\sum_{i=1}^{n} w_i = 2$, sesuai dengan integral $f(t) = 1$.)*

---

### 2. Penjelasan Mendalam Integrasi Adaptif: Asal $15\epsilon$, Nilai $\epsilon$, dan Langkah Jika Ditolak

#### Darimana datangnya nilai $15\epsilon$?
Angka **$15$** berasal dari **perbandingan error Aturan Simpson $1/3$** antara perhitungan $1$ segmen pada selang penuh ($S$) dan gabungan $2$ paruh selang ($S_1 + S_2$), menggunakan prinsip yang sama dengan Ekstrapolasi Richardson:

1. Misalkan nilai integral eksak pada $[a, b]$ adalah $I$, dan error dari gabungan dua paruh adalah $E_2 = I - (S_1 + S_2)$.
2. Aturan Simpson $1/3$ memiliki orde error global $p = 4$ (secara lokal untuk lebar selang $H = b - a$, errornya sebanding dengan $H^5$; ketika selang dibelah dua menjadi $2$ buah selang selebar $H/2$, total errornya menyusut menjadi $2 \cdot (1/2)^5 = (1/2)^4 = \frac{1}{16}$ kali semula).
3. Artinya, error pada selang penuh $S$ sekitar $2^4 = 16$ kali lebih besar daripada $E_2$:
   $$I - S \approx 16\,E_2 \qquad \text{dan} \qquad I - (S_1 + S_2) \approx E_2$$
4. Kurangkan kedua persamaan untuk mengeliminasi nilai eksak $I$ yang tidak kita ketahui:
   $$(I - S) - \big(I - (S_1 + S_2)\big) \approx 16\,E_2 - E_2 \implies S_1 + S_2 - S \approx 15\,E_2$$
5. Dari sini kita memperoleh taksiran besar error dari hampiran yang lebih teliti ($S_1 + S_2$):
   $$\vert{}E_2\vert{} \approx \frac{\vert{}S_1 + S_2 - S\vert{}}{15}$$
   *(Itulah pula sebabnya suku $\frac{S_1 + S_2 - S}{15}$ ditambahkan sebagai koreksi pada rumus akhir!)*
6. Agar besar error $\vert{}E_2\vert{}$ berada di bawah batas toleransi $\epsilon$ yang ditargetkan pada selang tersebut:
   $$\frac{\vert{}S_1 + S_2 - S\vert{}}{15} < \epsilon \iff \vert{}S_1 + S_2 - S\vert{} < 15\epsilon$$

Jadi, syarat $15\epsilon$ hanyalah penulisan ulang dari $\frac{\vert{}S_1 + S_2 - S\vert{}}{15} < \epsilon$ agar kita tidak perlu membagi $15$ setiap kali melakukan pengecekan.

#### Darimana nilai $\epsilon$ (epsilon) didapatkan?
- Nilai $\epsilon$ **tidak dihitung dari fungsi**, melainkan **ditetapkan di awal oleh pengguna atau soal** sebagai batas error maksimum yang dapat diterima untuk keseluruhan integral pada $[a, b]$ (misalnya $\epsilon = 0,001$ atau $\epsilon = 10^{-6}$).
- **Mengapa toleransi menjadi $\epsilon / 2$ saat selang dibelah dua?**
  Agar jumlah error dari seluruh potongan selang tidak melebihi target $\epsilon$ awal. Ketika $[a, b]$ dibagi menjadi $[a, m]$ dan $[m, b]$, masing-masing paruh diberi "jatah" error maksimal $\epsilon/2$, sehingga saat dijumlahkan:
  $$\text{Total Error} \le \vert{}E_{[a,m]}\vert{} + \vert{}E_{[m,b]}\vert{} < \frac{\epsilon}{2} + \frac{\epsilon}{2} = \epsilon$$
  Prinsip pembagian dua ini terus berlaku di level berikutnya ($\epsilon/4, \epsilon/8, \dots$).

#### Jika syarat $\vert{}S_1 + S_2 - S\vert{} < 15\epsilon$ tidak terpenuhi, apa yang harus dilakukan?
Jika syarat gagal dipenuhi, artinya lengkungan kurva pada selang $[a, b]$ masih terlalu tajam untuk dihampiri dengan satu pasang Simpson saja. Langkah yang harus dilakukan adalah:

1. **Tolak hasil selang tersebut:** Jangan menggunakan $S$, $S_1 + S_2$, maupun koreksinya sebagai hasil akhir selang $[a, b]$.
2. **Belah selang menjadi dua sub-selang:** Pisahkan menjadi paruh kiri $[a, m]$ dan paruh kanan $[m, b]$ dengan $m = \frac{a+b}{2}$.
3. **Turunkan jatah toleransi:** Masing-masing paruh kini menggunakan batas toleransi baru $\epsilon_{\text{baru}} = \frac{\epsilon}{2}$ (sehingga batas ujinya menjadi $15 \cdot \frac{\epsilon}{2}$).
4. **Ulangi proses secara terpisah (rekursif) pada tiap paruh:**
   - Pada paruh kiri $[a, m]$, gunakan kembali nilai $S_1$ yang sudah dihitung sebagai nilai selang penuh barunya, lalu bagi dua lagi untuk menghitung dua sub-paruh kiri dan uji terhadap $15(\epsilon/2)$.
   - Lakukan hal yang sama pada paruh kanan $[m, b]$ dengan menggunakan $S_2$ sebagai nilai selang penuh barunya.
5. **Berhenti per cabang secara independen:** Cabang yang kurvanya sudah cukup datar akan memenuhi syarat (*diterima*) dan berhenti membelah lebih dulu, sementara cabang yang masih curam atau berayun cepat akan terus membelah lagi hingga syarat terpenuhi (atau mencapai batas kedalaman rekursi maksimum pada program komputer untuk mencegah pengulangan tak hingga jika ada singularitas).
6. **Jumlahkan seluruh cabang yang diterima:** Nilai integral akhir $\int_{a}^{b} f(x)\,dx$ adalah jumlah dari hasil koreksi $S_{\text{kiri}} + S_{\text{kanan}} + \frac{S_{\text{kiri}} + S_{\text{kanan}} - S_{\text{induk}}}{15}$ dari semua sub-selang yang sudah diterima.

---

### 3. Bagaimana Jika Romberg Dimulai dari Simpson $1/3$ (Bukan Trapesium): Apakah Tetap Pakai $4^j$?

**Jawabannya: TIDAK.** Jika kolom awal ($j = 0$) diisi menggunakan **Aturan Simpson $1/3$** alih-alih Trapesium, faktor pengalinya **bukan $4^j$** ($4, 16, 64, \dots$), melainkan **bergeser satu tingkat menjadi $4^{j+1}$** ($16, 64, 256, \dots$).

#### Mengapa pengalinya berubah menjadi $4^{j+1}$?
Faktor pengali pada Ekstrapolasi Richardson/Romberg selalu ditentukan oleh **orde error suku terdepan ($p$)** yang ingin dihapus, yaitu $2^p$:

1. **Pada Aturan Trapesium (Romberg standar):**
   Deret error-nya dimulai dari pangkat $2$:
   $$I - T(h) = c_1 h^2 + c_2 h^4 + c_3 h^6 + c_4 h^8 + \dots$$
   - Kolom $j = 1$ menghapus $h^2 \implies$ pengalinya $2^2 = \mathbf{4^1 = 4}$.
   - Kolom $j = 2$ menghapus $h^4 \implies$ pengalinya $2^4 = \mathbf{4^2 = 16}$.
   - Kolom $j = 3$ menghapus $h^6 \implies$ pengalinya $2^6 = \mathbf{4^3 = 64}$.

2. **Pada Aturan Simpson $1/3$:**
   Suku $h^2$ sudah **tidak ada**, sehingga deret error-nya langsung dimulai dari pangkat $4$ (tetap melompat $2$ tingkat per kolom karena hanya memuat pangkat genap):
   $$I - S(h) = d_1 h^4 + d_2 h^6 + d_3 h^8 + d_4 h^{10} + \dots$$
   - Kolom $j = 1$ harus menghapus $h^4 \implies$ pengalinya $2^4 = \mathbf{16 = 4^2}$, bukan $4$:
     $$R_{k,1} = \frac{16\,R_{k,0} - R_{k-1,0}}{15}$$
   - Kolom $j = 2$ harus menghapus $h^6 \implies$ pengalinya $2^6 = \mathbf{64 = 4^3}$:
     $$R_{k,2} = \frac{64\,R_{k,1} - R_{k-1,1}}{63}$$
   - Secara umum, untuk kolom ke-$j$ ($j \ge 1$) jika memulai dari Simpson $1/3$, rumusnya menjadi:
     $$R_{k,j} = \frac{4^{j+1}\,R_{k, j-1} - R_{k-1, j-1}}{4^{j+1} - 1}$$

#### Apa akibatnya jika tetap memaksa memakai $4^1 = 4$ pada Simpson $1/3$?
Suku error utama $d_1 h^4$ **gagal terhapus**. Jika kita menghitung $\frac{4 S(h/2) - S(h)}{3}$, sisa error-nya masih tetap $\mathcal{O}(h^4)$ (yaitu $\frac{1}{4}d_1 h^4$), sehingga akurasinya tidak melonjak ke $\mathcal{O}(h^6)$ seperti yang seharusnya.

#### Hubungan dengan Tabel Romberg Standar
Sebenarnya, **kolom $j = 1$ pada Tabel Romberg Trapesium secara matematis sudah identik dengan Aturan Simpson $1/3$** ($\frac{4T(h/2) - T(h)}{3} = S(h/2)$). Jadi, memulai tabel dari Simpson $1/3$ (dengan jumlah segmen genap $n = 2, 4, 8, \dots$) sama saja dengan **membuang Kolom $0$ (Trapesium)** dan langsung mulai dari **Kolom $1$**:

| **Mulai dari Trapesium ($R_{k,0} = T$)** | **Mulai dari Simpson $1/3$ ($R_{k,0} = S$)** | **Orde Akurasi** | **Faktor Pengali** |
| ---------------------------------------- | -------------------------------------------- | ---------------- | ------------------ |
| Kolom $0$ ($T$)                          | *(dilewati)*                                 | $\mathcal{O}(h^2)$ | — |
| Kolom $1$ ($j = 1$)                      | Kolom $0$ ($S$)                              | $\mathcal{O}(h^4)$ | $4^1 = 4$ (dari $T$) |
| Kolom $2$ ($j = 2$)                      | Kolom $1$ ($j = 1$)                          | $\mathcal{O}(h^6)$ | **$4^2 = 16$** (pembagi $15$) |
| Kolom $3$ ($j = 3$)                      | Kolom $2$ ($j = 2$)                          | $\mathcal{O}(h^8)$ | **$4^3 = 64$** (pembagi $63$) |
