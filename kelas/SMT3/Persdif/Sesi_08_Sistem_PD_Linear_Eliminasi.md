# Sesi 8 — Sistem Persamaan Diferensial Linear & Metode Eliminasi (§5.1–§5.2)

> **Fokus Sesi:** Memahami cara kerja sistem persamaan diferensial yang saling terhubung (*terkopel*), mengubah persamaan orde tinggi menjadi sistem orde satu, membaca grafik bidang fase, dan menyelesaikan sistem dengan metode eliminasi/operator $D$.

---

## Gambaran Umum Sederhana

Sampai sesi sebelum UTS, kita biasanya hanya mencari **satu** fungsi $y(t)$ dari **satu** persamaan. Pada kenyataannya, banyak hal di dunia nyata saling memengaruhi pada saat yang sama:
- Gerakan dua pegas yang saling terhubung.
- Kadar obat di dalam darah dan di dalam organ tubuh.
- Arus listrik pada dua jalur (*loop*) rangkaian yang berbeda.

Karena $x$ bergantung pada $y$ dan $y$ bergantung pada $x$, kedua persamaan ini disebut **terkopel** (*coupled*) dan tidak bisa diselesaikan sendiri-sendiri—harus diselesaikan bersamaan sebagai **sistem persamaan diferensial**.

---

## Info Penilaian Paruh Kedua (Dari Slide)
- **UAS (70%):** Mencakup Sesi 8–14, durasi 90 menit, buku tertutup tanpa kalkulator, lembar rumus disediakan, penilaian dihitung per langkah (*partial credit*).
- **3 Kuis (30%):**
  - Kuis 1: Sesi 8–9
  - Kuis 2: Sesi 10–11
  - Kuis 3: Sesi 12–13

---

## Subbab 1: Sistem Orde Pertama dan Penerapannya (§5.1)

### 1. Bentuk Umum Sistem Orde Pertama

Untuk dua variabel $x(t)$ dan $y(t)$, sistem orde pertama berbentuk:

$$\frac{dx}{dt} = f(t, x, y), \qquad \frac{dy}{dt} = g(t, x, y)$$

Untuk kasus **linear 2×2 berkoefisien konstan** (homogen):

$$\frac{dx}{dt} = a_{11}x + a_{12}y, \qquad \frac{dy}{dt} = a_{21}x + a_{22}y$$

### 2. Contoh Pemodelan di Dunia Nyata

| Bidang | Contoh Sistem | Persamaan Model |
| :--- | :--- | :--- |
| **Mekanik (2 pegas-massa)** | Dua beban bermassa $m_1, m_2$ terhubung pegas $k_1, k_2$ dan gaya luar $f(t)$ | $m_1 x'' = -k_1 x + k_2(y - x)$<br>$m_2 y'' = -k_2(y - x) + f(t)$ |
| **Biomedis (2 kompartemen)** | Perpindahan obat antara darah ($x$) dan organ pembersih ($y$) | $20x' = -6x + y$<br>$20y' = 6x - 3y$ |
| **Elektro (Kirchhoff)** | Arus dua kalang ($I_1, I_2$) pada rangkaian RLC | $I_1' + 25I_1 - 25I_2 = 50$<br>$2I_1' - 3I_2' - 5I_2 = 0$ |
| **Informasi** | Antrean paket data & penerusan rute jaringan | Laju antrean node bergantung laju paket dari node tetangga |

> **Catatan Padanan Listrik-Mekanik:** Pada dua kalang LC yang berbagi kapasitor, induktansi $L$ berperan seperti massa $m$, dan kebalikan kapasitansi $1/C$ berperan seperti konstanta pegas $k$.

### 3. Trik Penting: Menurunkan Persamaan Orde Tinggi ke Sistem Orde Satu

Komputer dan teori matriks paling mudah bekerja dengan **turunan pertama saja** ($x_1', x_2', \dots$). Karena itu, persamaan orde $n$ selalu bisa diubah menjadi $n$ buah persamaan orde satu!

**Aturan praktis:** Misalkan setiap turunan sampai orde $(n-1)$ sebagai variabel baru:

$$x_1 = x, \quad x_2 = x', \quad x_3 = x'', \quad \dots, \quad x_n = x^{(n-1)}$$

Maka secara otomatis:

$$x_1' = x_2, \quad x_2' = x_3, \quad \dots, \quad x_{n-1}' = x_n, \quad x_n' = f(t, x_1, x_2, \dots, x_n)$$

#### Contoh 1 (Orde 3 ke Sistem Orde 1)
Ubah $x^{(3)} + 3x'' + 2x' - 5x = \sin 2t$ menjadi sistem orde satu.

**Langkah:**
1. Misalkan $x_1 = x$, $x_2 = x'$, $x_3 = x''$.
2. Pindahkan semua suku selain $x^{(3)}$ ke ruas kanan: $x^{(3)} = 5x - 2x' - 3x'' + \sin 2t$.
3. Susun menjadi 3 persamaan orde satu:
   $$x_1' = x_2$$
   $$x_2' = x_3$$
   $$x_3' = 5x_1 - 2x_2 - 3x_3 + \sin 2t$$

#### Contoh 2 (Sistem 2 Pegas Orde 2 ke 4 Persamaan Orde 1)
Diketahui $2x'' = -6x + 2y$ dan $y'' = 2x - 2y + 40\sin 3t$.

**Langkah:**
Misalkan $x_1 = x$, $x_2 = x'$, $y_1 = y$, $y_2 = y'$. Maka:
- $x_1' = x_2$
- $x_2' = -3x_1 + y_1$ (setelah kedua ruas dibagi $2$)
- $y_1' = y_2$
- $y_2' = 2x_1 - 2y_1 + 40\sin 3t$

Total ada **4 persamaan orde satu** $\rightarrow$ solusi umumnya punya **4 konstanta sembarang** $\rightarrow$ butuh **4 syarat awal** ($x(0), x'(0), y(0), y'(0)$).

---

## Subbab 2: Bidang Fase (*Phase Plane*) & Teorema Ketunggalan (§5.1)

### 1. Apa itu Bidang Fase?
Biasanya kita menggambar grafik $x(t)$ terhadap waktu $t$. Di **bidang fase**, kita menggambar **$y(t)$ terhadap $x(t)$** secara langsung (waktu $t$ tidak digambar di sumbu, tapi menjadi penentu arah gerak).

Tiga istilah penting:
1. **Lintasan (*Trajectory*):** Kurva $(x(t), y(t))$ yang dilalui sistem seiring waktu berjalan.
2. **Potret Fase (*Phase Portrait*):** Kumpulan beberapa lintasan dari berbagai titik awal, memberi gambaran perilaku sistem secara keseluruhan.
3. **Medan Arah (*Direction Field*):** Panah-panah kecil berarah $(x', y')$ di setiap titik yang menunjukkan ke mana sistem akan bergerak berikutnya.

### 2. Bentuk Lintasan Berdasarkan Jenis Akar

| Contoh Sistem | PD Orde 2 Terkait | Jenis Akar | Bentuk di Bidang Fase |
| :--- | :--- | :--- | :--- |
| $x' = -2y,\; y' = \frac{1}{2}x$ | $x'' + x = 0$ | Imajiner murni ($r = \pm i$) | **Elips tertutup** berlawanan arah jarum jam: $\frac{x^2}{C^2} + \frac{y^2}{(C/2)^2} = 1$ |
| $x' = y,\; y' = 2x + y$ | $x'' - x' - 2x = 0$ | Real berbeda ($r = -1, 2$) | Mengarah sepanjang **garis lurus** (simpul / titik pelana) |
| $x' = -y,\; y' = 1{,}01x - 0{,}2y$ | $x'' + 0{,}2x' + 1{,}01x = 0$ | Kompleks ($r = -0{,}1 \pm i$) | **Spiral masuk** menuju titik asal (berosilasi sambil mengecil) |

### 3. Teorema 1: Eksistensi dan Ketunggalan Sistem Linear
- **Homogen vs Takhomogen:** Sistem disebut **homogen** jika tidak ada fungsi pemaksa bebas $f_i(t)$ (semua suku pemaksa $= 0$); disebut **takhomogen** jika ada suku pemaksa tak nol.
- **Isi Teorema 1:** Jika semua koefisien dan fungsi pemaksa kontinu pada selang $I$ yang memuat $t = a$, maka untuk setiap nilai awal $x_1(a)=b_1, \dots, x_n(a)=b_n$, **ada tepat satu (unik)** solusi pada seluruh selang $I$.
- **Aturan Emas:** $n$ persamaan orde satu $\Longleftrightarrow$ butuh $n$ syarat awal $\Longleftrightarrow$ punya $n$ konstanta bebas.

---

## Subbab 3: Metode Eliminasi (§5.2)

Ide metode eliminasi persis seperti eliminasi aljabar biasa: **buang satu variabel agar tersisa satu persamaan untuk satu variabel saja**, selesaikan, lalu cari variabel satunya.

### 4 Langkah Praktis Metode Eliminasi
1. **Gabungkan:** Gunakan satu persamaan untuk menyatakan satu variabel dalam bentuk variabel lain dan turunannya (atau pakai operator $D$).
2. **Reduksi:** Substitusikan ke persamaan lainnya agar didapat satu PD orde lebih tinggi dalam 1 variabel.
3. **Selesaikan:** Cari solusi PD 1 variabel tersebut seperti biasa (persamaan karakteristik).
4. **Substitusi balik:** Masukkan kembali untuk menemukan variabel yang satu lagi.

### Contoh 1: Metode Substitusi Biasa (Dengan Syarat Awal)
Selesaikan sistem:
$$x' = 4x - 3y, \qquad y' = 6x - 7y, \qquad x(0) = 2,\; y(0) = -1$$

**Langkah 1 (Nyatakan $x$ dari persamaan kedua):**
$$6x = y' + 7y \implies x = \frac{1}{6}(y' + 7y)$$
Turunkan terhadap $t$:
$$x' = \frac{1}{6}(y'' + 7y')$$

**Langkah 2 (Substitusi $x$ dan $x'$ ke persamaan pertama $x' = 4x - 3y$):**
$$\frac{1}{6}(y'' + 7y') = \frac{4}{6}(y' + 7y) - 3y$$
Kalikan kedua ruas dengan $6$:
$$y'' + 7y' = 4y' + 28y - 18y \implies y'' + 3y' - 10y = 0$$

**Langkah 3 (Selesaikan PD untuk $y$):**
Persamaan karakteristik: $r^2 + 3r - 10 = 0 \implies (r - 2)(r + 5) = 0 \implies r_1 = 2,\; r_2 = -5$.
$$y(t) = c_1 e^{2t} + c_2 e^{-5t}$$

**Langkah 4 (Cari $x$ dari rumus Langkah 1):**
$$y'(t) = 2c_1 e^{2t} - 5c_2 e^{-5t}$$
$$x(t) = \frac{1}{6}\big[(2c_1 e^{2t} - 5c_2 e^{-5t}) + 7(c_1 e^{2t} + c_2 e^{-5t})\big] = \frac{3}{2}c_1 e^{2t} + \frac{1}{3}c_2 e^{-5t}$$

**Langkah 5 (Terapkan syarat awal $x(0)=2, y(0)=-1$):**
- $y(0) = c_1 + c_2 = -1$
- $x(0) = \frac{3}{2}c_1 + \frac{1}{3}c_2 = 2 \iff 9c_1 + 2c_2 = 12$

Eliminasi: $(9c_1 + 2c_2) - 2(c_1 + c_2) = 12 - (-2) \implies 7c_1 = 14 \implies c_1 = 2$, dan $c_2 = -3$.

**Solusi Akhir:**
$$x(t) = 3e^{2t} - e^{-5t}, \qquad y(t) = 2e^{2t} - 3e^{-5t}$$

---

### Metode Cepat: Operator $D = \frac{d}{dt}$ dan Determinan Operasional

Daripada substitusi manual yang panjang, kita tulis turunan sebagai simbol aljabar $D$ (di mana $Dx = x'$ dan $D^2x = x''$).

Untuk sistem:
$$L_1 x + L_2 y = f_1(t)$$
$$L_3 x + L_4 y = f_2(t)$$

Dengan determinan operasional $\Delta = L_1 L_4 - L_2 L_3$, maka:
$$\Delta x = L_4 f_1 - L_2 f_2, \qquad \Delta y = L_1 f_2 - L_3 f_1$$

Untuk sistem homogen ($f_1 = f_2 = 0$):
$$\Delta x = 0 \quad \text{dan} \quad \Delta y = 0$$

> **Cek Contoh 1 dengan Operator $D$:**
> $(D - 4)x + 3y = 0$ dan $-6x + (D + 7)y = 0$.
> $\Delta = (D - 4)(D + 7) - (3)(-6) = D^2 + 3D - 28 + 18 = D^2 + 3D - 10$.
> Langsung dapat $(D^2 + 3D - 10)y = 0$! Jauh lebih singkat!

### Kaidah Penting & Jebakan Konstanta Berlebih

1. **Jumlah Konstanta Bebas:** Sama dengan **derajat polinomial $\Delta$ dalam $D$**.
2. **Hati-hati Konstanta Berlebih!** Jika Anda mencari $x$ dan $y$ terpisah dari $\Delta x = 0$ dan $\Delta y = 0$, Anda akan mendapat $2n$ konstanta, padahal aslinya hanya ada $n$ konstanta bebas. **Selalu substitusi kembali** ke salah satu persamaan awal untuk mencari hubungan antarkonstanta (atau cari $x$ dulu lalu hitung $y$ dari persamaan awal jika mudah).
3. **Sistem Merosot (*Degenerate*):** Jika $\Delta \equiv 0$ untuk semua $D$, kedua persamaan saling kelipatan atau bertentangan $\rightarrow$ sistem tidak punya solusi atau punya tak hingga banyak solusi.

### Contoh 2: Kasus Akar Berulang
Selesaikan $x' = x - 2y$ dan $y' = 2x - 3y$.

**Penyelesaian:**
Bentuk operator $D$: $(D - 1)x + 2y = 0$ dan $-2x + (D + 3)y = 0$.
$$\Delta = (D - 1)(D + 3) - (2)(-2) = D^2 + 2D + 1 = (D + 1)^2$$
Persamaan untuk $x$: $(D + 1)^2 x = 0 \implies$ akar kembar $r = -1$.
$$x(t) = (c_1 + c_2 t)e^{-t}$$
Cari $y$ langsung dari persamaan pertama ($2y = x - x'$):
$$x'(t) = c_2 e^{-t} - (c_1 + c_2 t)e^{-t} = (c_2 - c_1 - c_2 t)e^{-t}$$
$$2y(t) = (c_1 + c_2 t)e^{-t} - (c_2 - c_1 - c_2 t)e^{-t} = (2c_1 - c_2 + 2c_2 t)e^{-t}$$
$$y(t) = \left(c_1 - \frac{c_2}{2} + c_2 t\right)e^{-t}$$
*(Perhatikan: hanya ada 2 konstanta bebas $c_1, c_2$, sesuai derajat $\Delta = 2$!)*

---

## Penerapan Lanjut: Mode Getaran Pegas Terkopel (§5.2)

Sistem pegas dua massa menghasilkan:
$$(D^2 + 3)x - y = 0, \qquad -2x + (D^2 + 2)y = 0$$

Hitung determinan operasional:
$$\Delta = (D^2 + 3)(D^2 + 2) - 2 = D^4 + 5D^2 + 4 = (D^2 + 1)(D^2 + 4)$$

Dari $\Delta x = 0 \implies (r^2 + 1)(r^2 + 4) = 0 \implies r = \pm i$ atau $r = \pm 2i$.
Artinya, sistem punya **2 frekuensi alami**: $\omega_1 = 1$ dan $\omega_2 = 2$.

Dari persamaan pertama, $y = (D^2 + 3)x$:
- **Mode 1 ($\omega_1 = 1$, $D^2x = -x$):** $y = (-1 + 3)x = 2x$. Kedua massa bergerak **searah (sefase)** dengan amplitudo massa ke-2 **dua kali lipat** massa ke-1.
- **Mode 2 ($\omega_2 = 2$, $D^2x = -4x$):** $y = (-4 + 3)x = -x$. Kedua massa bergerak **berlawanan arah** dengan amplitudo **sama besar**.

---

## Latihan Soal & Pembahasan (Dari Slide)

### Latihan 1 (§5.1 #1)
**Soal:** Ubah persamaan orde dua $x'' + 3x' + 7x = t^2$ menjadi sistem persamaan diferensial orde satu.

**Pembahasan:**
Misalkan $x_1 = x$ dan $x_2 = x'$. Dari soal, $x'' = -7x - 3x' + t^2$.
Maka sistem orde satunya adalah:
$$x_1' = x_2$$
$$x_2' = -7x_1 - 3x_2 + t^2$$

### Latihan 2 (§5.2 #1)
**Soal:** Selesaikan sistem $x' = -x + 3y$ dan $y' = 2y$ dengan metode eliminasi.

**Pembahasan:**
1. Persamaan kedua tidak mengandung $x$: $y' = 2y \implies y(t) = c_2 e^{2t}$.
2. Substitusikan $y(t)$ ke persamaan pertama:
   $$x' + x = 3c_2 e^{2t}$$
3. Selesaikan PD linear orde 1 ini:
   - Solusi homogen: $x_h = c_1 e^{-t}$.
   - Tebakan khusus: $x_p = A e^{2t} \implies 2A e^{2t} + A e^{2t} = 3c_2 e^{2t} \implies 3A = 3c_2 \implies A = c_2$.
4. Gabungkan:
   $$x(t) = c_1 e^{-t} + c_2 e^{2t}, \qquad y(t) = c_2 e^{2t}$$

---

## Ringkasan Cepat Sesi 8
- Persamaan orde $n$ $\rightarrow$ pecah menjadi $n$ persamaan orde satu dengan $x_1 = x, x_2 = x', \dots, x_n = x^{(n-1)}$.
- Jumlah persamaan orde satu $=$ jumlah konstanta bebas $=$ jumlah syarat awal yang dibutuhkan.
- Bidang fase memplot $y$ vs $x$: elips (imajiner murni), garis/simpul/pelana (akar real), spiral (akar kompleks).
- Operator $D$: $\Delta = L_1 L_4 - L_2 L_3$, derajat $\Delta$ menentukan jumlah konstanta bebas. Selalu cek ulang relasi konstanta!

