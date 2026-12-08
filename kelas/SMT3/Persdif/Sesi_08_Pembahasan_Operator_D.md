# Pembahasan Mendalam: Metode Operator $D$ & Eliminasi Sistem PD

> **Tujuan Dokumen Ini:** Menjawab kebingungan utama saat memakai metode operator $D$ (khususnya: *kenapa setelah dapat determinan $\Delta$, kita menulis $\Delta x = \dots$ dan $\Delta y = \dots$? Apakah itu tidak membuat $x$ dan $y$ bernilai sama?*), dilengkapi **4 contoh soal lengkap** dari berbagai variasi (akar real, kompleks, takhomogen, dan orde 2).

---

## Bagian 1: Menjawab Kebingungan Utama Kamu

Pertanyaanmu sangat bagus dan **wajar banget** muncul kalau baru belajar metode ini:
> *"Setelah mendapatkan determinannya ($\Delta$), kenapa bisa langsung dikalikan dengan $x$ atau $y$? Bukankah tindakan seperti ini bisa membuat nilai $x$ dan $y$ menjadi sama?"*

Ada **3 kesalahpahaman kecil** yang kalau diluruskan akan membuat metode operator $D$ terasa 100% masuk akal:

---

### 1. $\Delta x$ dan $\Delta y$ BUKAN "asal mengalikan determinan dengan $x$ dan $y$"

Notasi $\Delta x = \dots$ sebenarnya adalah **hasil eliminasi aljabar biasa**, persis seperti eliminasi SPLDV waktu SMA!

Misalkan kita punya sistem:
$$L_1 x + L_2 y = f_1(t) \qquad \text{--- (Persamaan 1)}$$
$$L_3 x + L_4 y = f_2(t) \qquad \text{--- (Persamaan 2)}$$

*(Di sini $L_1, L_2, L_3, L_4$ adalah operator dalam $D = \frac{d}{dt}$, misalnya $D - 4$ atau $D^2 + 3$.)*

Untuk **menghilangkan $y$** (eliminasi $y$):
1. Terapkan operator $L_4$ ke seluruh Persamaan 1:
   $$L_4 L_1 x + L_4 L_2 y = L_4 f_1(t)$$
2. Terapkan operator $L_2$ ke seluruh Persamaan 2:
   $$L_2 L_3 x + L_2 L_4 y = L_2 f_2(t)$$
3. Kurangkan kedua hasil di atas! Karena koefisiennya konstan, urutan kerja operator bisa ditukar ($L_4 L_2 = L_2 L_4$), sehingga **suku $y$ habis saling meniadakan**:
   $$(L_1 L_4 - L_2 L_3)x = L_4 f_1(t) - L_2 f_2(t)$$

Bentuk $(L_1 L_4 - L_2 L_3)$ itu kebetulan **sama persis dengan rumus determinan matriks $2\times 2$**, sehingga diberi nama singkat **$\Delta$**!

Jika kamu melakukan hal yang sama untuk **menghilangkan $x$**, maka yang tersisa adalah persamaan untuk $y$:
$$(L_1 L_4 - L_2 L_3)y = L_1 f_2(t) - L_3 f_1(t) \implies \Delta y = L_1 f_2(t) - L_3 f_1(t)$$

Jadi:
- **$\Delta x = \dots$** bukan berarti "$\Delta$ dikali $x$ sesuka hati", melainkan **persamaan tunggal hasil eliminasi $y$**.
- **$\Delta y = \dots$** bukan berarti "$\Delta$ dikali $y$ sesuka hati", melainkan **persamaan tunggal hasil eliminasi $x$**.

#### Bukti Nyata pada Contoh 1 (`(D - 4)x + 3y = 0` dan `-6x + (D + 7)y = 0`)
Kenapa di slide bisa tiba-tiba muncul $(D^2 + 3D - 10)y = 0$ — dan kadang di soal lain muncul $(D^2 + 3D - 10)x = 0$? Ini proses yang sebenarnya terjadi di balik layar:

- **Kalau kita mau menyisakan $y$ (eliminasi $x$):**
  - Kalikan Pers. 1 dengan $6$: $\quad 6(D - 4)x + 18y = 0$
  - Kalikan Pers. 2 dengan $(D - 4)$: $\quad -6(D - 4)x + (D - 4)(D + 7)y = 0$
  - Jumlahkan keduanya $\rightarrow$ suku $x$ **habis**:
    $$\big[(D - 4)(D + 7) + 18\big]y = 0 \implies \underbrace{(D^2 + 3D - 10)}_{\Delta}y = 0$$
- **Kalau kita mau menyisakan $x$ (eliminasi $y$):**
  - Kalikan Pers. 1 dengan $(D + 7)$: $\quad (D + 7)(D - 4)x + 3(D + 7)y = 0$
  - Kalikan Pers. 2 dengan $3$: $\quad -18x + 3(D + 7)y = 0$
  - Kurangkan $\rightarrow$ suku $y$ **habis**:
    $$\big[(D + 7)(D - 4) + 18\big]x = 0 \implies \underbrace{(D^2 + 3D - 10)}_{\Delta}x = 0$$

**Kenapa di Contoh 1 dipilih $\Delta y = 0$, sedangkan di Contoh 2 dipilih $\Delta x = 0$?**
Karena pada **sistem homogen** ($= 0$), **$\Delta x = 0$ dan $\Delta y = 0$ DUA-DUANYA BENAR!** Jadi kamu bebas memilih **salah satu saja** yang paling gampang dicari pasangannya setelahnya:
- Di **Contoh 1**, Pers. 2 adalah $6x = y' + 7y$ $\rightarrow$ mencari $x$ dari $y$ sangat mudah, jadi dipilih **$\Delta y = 0$** dulu.
- Di **Contoh 2**, Pers. 1 adalah $2y = x - x'$ $\rightarrow$ mencari $y$ dari $x$ sangat mudah, jadi dipilih **$\Delta x = 0$** dulu.

---

### 2. Kenapa $\Delta x = 0$ dan $\Delta y = 0$ TIDAK Membuat $x(t) = y(t)$?

Di sistem homogen ($f_1 = f_2 = 0$), kita memang mendapat dua persamaan yang bentuk operatornya identik:
$$\Delta x = 0 \qquad \text{dan} \qquad \Delta y = 0$$

Sekilas kelihatan seperti: *"Lah, persamaannya sama persis! Berarti $x$ dan $y$ sama dong?!"*

**TIDAK!** Ingat perbedaan besar antara **persamaan aljabar** dan **persamaan diferensial**:
- Dalam persamaan diferensial, $\Delta x = 0$ **bukan** memberi satu nilai tunggal, melainkan **sebuah "cetakan" keluarga fungsi** dengan konstanta sembarang!
- Analoginya begini:
  Misalkan ada Mobil A dan Mobil B yang sama-sama tidak mengalami percepatan:
  $$\frac{d^2 x}{dt^2} = 0 \qquad \text{dan} \qquad \frac{d^2 y}{dt^2} = 0$$
  Keduanya memenuhi persamaan diferensial yang **sama persis**, tetapi:
  - Posisi Mobil A: $x(t) = \mathbf{2}t + \mathbf{5}$
  - Posisi Mobil B: $y(t) = \mathbf{10}t - \mathbf{3}$
  Apakah $x(t) = y(t)$? **Tentu tidak!** Karena konstanta integrasinya berbeda!

Sama halnya pada Contoh 1 di `Sesi_08` ($\Delta = D^2 + 3D - 10$):
- Dari $\Delta x = 0$: $\quad x(t) = \mathbf{c_1} e^{2t} + \mathbf{c_2} e^{-5t}$
- Dari $\Delta y = 0$: $\quad y(t) = \mathbf{d_1} e^{2t} + \mathbf{d_2} e^{-5t}$

**Artinya:** $x(t)$ dan $y(t)$ hanya punya **bentuk dasar (eksponensial $e^{2t}$ dan $e^{-5t}$) yang sama**, tetapi **koefisien $(c_1, c_2)$ dan $(d_1, d_2)$-nya BERBEDA!**

---

### 3. Bagaimana Agar Konstanta $(d_1, d_2)$ Tidak Bebas Sesukanya?

Kalau kamu pakai $(c_1, c_2)$ dan $(d_1, d_2)$ sekaligus tanpa menghubungkannya, totalnya jadi **4 konstanta bebas**, padahal sistem $2\times 2$ orde satu hanya boleh punya **2 konstanta bebas** (sesuai derajat $\Delta$)!

Kenapa bisa terhubung? Karena kita masih punya **Persamaan 1 dan Persamaan 2 awal** yang belum dipakai lagi!

Di sinilah ada **2 cara kerja** yang boleh kamu pilih di ujian:
1. **Cara A (Paling Cepat & Anti-Ribet — Direkomendasikan!):**
   - Cukup selesaikan **SATU variabel saja**, misalnya $\Delta x = L_4 f_1 - L_2 f_2 \rightarrow$ dapat $x(t)$ dengan 2 konstanta $(c_1, c_2)$.
   - Setelah itu, **JANGAN hitung $\Delta y$**, tapi langsung **masukkan $x(t)$ ke salah satu persamaan awal** yang paling mudah diisolasi $y$-nya! Otomatis $y(t)$ langsung memakai $(c_1, c_2)$ yang sama, tanpa muncul konstanta baru $(d_1, d_2)$.
2. **Cara B (Hitung $\Delta x$ dan $\Delta y$ dua-duanya, lalu ikat konstantanya):**
   - Selesaikan $\Delta x \rightarrow$ dapat $x(t)$ dengan $(c_1, c_2)$.
   - Selesaikan $\Delta y \rightarrow$ dapat $y(t)$ dengan $(d_1, d_2)$.
   - **Substitusikan $x(t)$ dan $y(t)$ ke salah satu persamaan awal** untuk mencari hubungan $d_1, d_2$ dalam $c_1, c_2$.

> **Bonus untuk Sistem Takhomogen ($f_1 \neq 0$ atau $f_2 \neq 0$):**
> Saat ada suku pemaksa, ruas kanan $\Delta x = L_4 f_1 - L_2 f_2$ dan $\Delta y = L_1 f_2 - L_3 f_1$ biasanya **berbeda total**, sehingga bahkan solusi khususnya $x_p(t)$ dan $y_p(t)$ pun langsung berbeda! (Lihat Soal 3 di bawah).

---

## Bagian 2: Pembahasan Soal Lengkap Metode Operator $D$

### Soal 1: Sistem Homogen dengan Akar Real Berbeda + Syarat Awal (Bandingkan Cara A vs Cara B)

Selesaikan sistem berikut dengan metode operator $D$:
$$x' = 2x + 3y, \qquad y' = 2x + y, \qquad x(0) = 5,\; y(0) = 0$$

#### Langkah 1: Ubah ke bentuk operator $D$ (kumpulkan $x$ dan $y$ di ruas kiri)
Ingat $x' = Dx$ dan $y' = Dy$:
$$(D - 2)x - 3y = 0 \qquad \text{--- (Pers. 1)}$$
$$-2x + (D - 1)y = 0 \qquad \text{--- (Pers. 2)}$$

#### Langkah 2: Hitung Determinan Operasional $\Delta$
Susun koefisien operator seperti matriks:
$$\Delta = \begin{vmatrix} D - 2 & -3 \\ -2 & D - 1 \end{vmatrix} = (D - 2)(D - 1) - (-3)(-2)$$
$$\Delta = (D^2 - 3D + 2) - 6 = D^2 - 3D - 4 = (D - 4)(D + 1)$$

Derajat $\Delta$ adalah $2$ $\implies$ nanti harus ada **tepat 2 konstanta bebas**.

#### Langkah 3 (Cara A — Cepat: Cari $x$ dulu, lalu $y$ dari Persamaan 1)
1. Dari $\Delta x = 0$:
   $$(D - 4)(D + 1)x = 0 \implies r_1 = 4,\; r_2 = -1$$
   $$x(t) = c_1 e^{4t} + c_2 e^{-t}$$
2. Cari $y(t)$ langsung dari **Pers. 1** ($3y = x' - 2x$):
   - Hitung $x'(t) = 4c_1 e^{4t} - c_2 e^{-t}$.
   - Masukkan ke $3y = x' - 2x$:
     $$3y(t) = (4c_1 e^{4t} - c_2 e^{-t}) - 2(c_1 e^{4t} + c_2 e^{-t}) = 2c_1 e^{4t} - 3c_2 e^{-t}$$
     $$y(t) = \frac{2}{3}c_1 e^{4t} - c_2 e^{-t}$$

#### Langkah 3 Alternatif (Cara B — Jika ingin membuktikan $\Delta y = 0$ hasilnya sama)
1. Dari $\Delta x = 0$: $\quad x(t) = c_1 e^{4t} + c_2 e^{-t}$
2. Dari $\Delta y = 0$: $\quad y(t) = d_1 e^{4t} + d_2 e^{-t}$ *(perhatikan: pakai $d_1, d_2$, BUKAN $c_1, c_2$!)*
3. Substitusi keduanya ke **Pers. 1** $(x' - 2x - 3y = 0)$:
   $$(4c_1 e^{4t} - c_2 e^{-t}) - 2(c_1 e^{4t} + c_2 e^{-t}) - 3(d_1 e^{4t} + d_2 e^{-t}) = 0$$
   $$(2c_1 - 3d_1)e^{4t} + (-3c_2 - 3d_2)e^{-t} = 0$$
   Karena $e^{4t}$ dan $e^{-t}$ bebas linear, koefisien masing-masing harus $0$:
   - $2c_1 - 3d_1 = 0 \implies d_1 = \frac{2}{3}c_1$
   - $-3c_2 - 3d_2 = 0 \implies d_2 = -c_2$
   Jadi $y(t) = \frac{2}{3}c_1 e^{4t} - c_2 e^{-t}$ — **sama persis dengan Cara A!**

#### Langkah 4: Masukkan Syarat Awal $x(0) = 5$ dan $y(0) = 0$
- $x(0) = c_1 + c_2 = 5$
- $y(0) = \frac{2}{3}c_1 - c_2 = 0 \implies c_2 = \frac{2}{3}c_1$

Substitusi: $c_1 + \frac{2}{3}c_1 = 5 \implies \frac{5}{3}c_1 = 5 \implies c_1 = 3$, lalu $c_2 = 2$.

**Solusi Akhir:**
$$x(t) = 3e^{4t} + 2e^{-t}, \qquad y(t) = 2e^{4t} - 2e^{-t}$$
*(Terlihat jelas: $x(t)$ dan $y(t)$ berbeda jauh nilainya!)*

---

### Soal 2: Sistem Homogen dengan Akar Kompleks (Sinus & Cosinus)

Selesaikan sistem berikut:
$$x' = x - 2y, \qquad y' = 4x - 3y$$

#### Langkah 1: Bentuk Operator $D$
$$(D - 1)x + 2y = 0 \qquad \text{--- (Pers. 1)}$$
$$-4x + (D + 3)y = 0 \qquad \text{--- (Pers. 2)}$$

#### Langkah 2: Hitung $\Delta$
$$\Delta = (D - 1)(D + 3) - (2)(-4) = (D^2 + 2D - 3) + 8 = D^2 + 2D + 5$$

#### Langkah 3: Selesaikan $\Delta x = 0$
Persamaan karakteristik: $r^2 + 2r + 5 = 0$.
Dengan rumus ABC:
$$r = \frac{-2 \pm \sqrt{2^2 - 4(1)(5)}}{2} = \frac{-2 \pm \sqrt{-16}}{2} = -1 \pm 2i$$

Didapat $\alpha = -1$ dan $\beta = 2$, maka:
$$x(t) = e^{-t}(c_1 \cos 2t + c_2 \sin 2t)$$

#### Langkah 4: Cari $y(t)$ dari Persamaan 1 ($2y = x - x'$)
Turunkan $x(t)$ dengan aturan perkalian $(uv)' = u'v + uv'$:
$$x'(t) = -e^{-t}(c_1 \cos 2t + c_2 \sin 2t) + e^{-t}(-2c_1 \sin 2t + 2c_2 \cos 2t)$$
$$x'(t) = e^{-t}\big[(2c_2 - c_1)\cos 2t + (-2c_1 - c_2)\sin 2t\big]$$

Sekarang hitung $2y = x - x'$:
$$2y(t) = e^{-t}\Big[\big(c_1 - (2c_2 - c_1)\big)\cos 2t + \big(c_2 - (-2c_1 - c_2)\big)\sin 2t\Big]$$
$$2y(t) = e^{-t}\big[(2c_1 - 2c_2)\cos 2t + (2c_1 + 2c_2)\sin 2t\big]$$

Bagi $2$:
$$y(t) = e^{-t}\big[(c_1 - c_2)\cos 2t + (c_1 + c_2)\sin 2t\big]$$

*(Hanya ada 2 konstanta bebas $c_1, c_2$, sesuai derajat $\Delta = 2$!)*

---

### Soal 3: Sistem Takhomogen (Bukti Nyata Ruas Kanan $\Delta x$ dan $\Delta y$ Berbeda)

Selesaikan sistem takhomogen berikut:
$$x' = 2x - y + e^t, \qquad y' = x + 4y - 2e^t$$

#### Langkah 1: Bentuk Operator $D$
$$(D - 2)x + y = e^t \qquad \text{--- (Pers. 1)}$$
$$-x + (D - 4)y = -2e^t \qquad \text{--- (Pers. 2)}$$

Di sini $L_1 = D-2$, $L_2 = 1$, $L_3 = -1$, $L_4 = D-4$, serta $f_1(t) = e^t$ dan $f_2(t) = -2e^t$.

#### Langkah 2: Hitung $\Delta$
$$\Delta = (D - 2)(D - 4) - (1)(-1) = D^2 - 6D + 8 + 1 = D^2 - 6D + 9 = (D - 3)^2$$

#### Langkah 3: Terapkan Rumus Eliminasi ($\Delta x$ dan $\Delta y$)
Lihat bagaimana ruas kanannya dihitung oleh operator:
- **Untuk $x$ ($\Delta x = L_4 f_1 - L_2 f_2$):**
  $$\Delta x = (D - 4)(e^t) - (1)(-2e^t) = (e^t - 4e^t) + 2e^t = -3e^t + 2e^t = -e^t$$
  Jadi kita punya: $(D - 3)^2 x = -e^t$.

- **Untuk $y$ ($\Delta y = L_1 f_2 - L_3 f_1$):**
  $$\Delta y = (D - 2)(-2e^t) - (-1)(e^t) = (-2e^t + 4e^t) + e^t = 2e^t + e^t = 3e^t$$
  Jadi kita punya: $(D - 3)^2 y = 3e^t$.

> **Perhatikan:** Ruas kanan untuk $x$ adalah **$-e^t$**, sedangkan untuk $y$ adalah **$+3e^t$**! Jadi tidak ada ceritanya $x$ dan $y$ menjadi sama!

#### Langkah 4: Selesaikan $x(t)$ dari $(D - 3)^2 x = -e^t$
1. **Solusi homogen ($x_h$):** Akar kembar $r = 3$ $\implies x_h(t) = (c_1 + c_2 t)e^{3t}$.
2. **Solusi khusus ($x_p$):** Tebak $x_p = A e^t$.
   Masukkan ke $(D^2 - 6D + 9)x_p = -e^t$:
   $$(1 - 6 + 9)A e^t = -e^t \implies 4A = -1 \implies A = -\frac{1}{4}$$
3. Gabungkan:
   $$x(t) = (c_1 + c_2 t)e^{3t} - \frac{1}{4}e^t$$

#### Langkah 5: Cari $y(t)$ dari Persamaan 1 ($y = e^t - x' + 2x$)
- Turunkan $x(t)$:
  $$x'(t) = (3c_1 + c_2 + 3c_2 t)e^{3t} - \frac{1}{4}e^t$$
- Hitung $x' - 2x$:
  $$x' - 2x = (c_1 + c_2 + c_2 t)e^{3t} - \frac{1}{4}e^t + \frac{2}{4}e^t = (c_1 + c_2 + c_2 t)e^{3t} + \frac{1}{4}e^t$$
- Masukkan ke $y = e^t - (x' - 2x)$:
  $$y(t) = e^t - (c_1 + c_2 + c_2 t)e^{3t} - \frac{1}{4}e^t = -(c_1 + c_2 + c_2 t)e^{3t} + \frac{3}{4}e^t$$

*(Cek cepat: bagian khusus $y_p = \frac{3}{4}e^t$ cocok persis dengan $(D-3)^2 y_p = 4(\frac{3}{4}e^t) = 3e^t$!)*

---

### Soal 4: Sistem PD Orde 2 (Contoh Tipe Kuis / Fisika)

Selesaikan sistem berikut:
$$x'' = -5x + 2y, \qquad y'' = 2x - 2y$$

#### Langkah 1: Bentuk Operator $D$
$$(D^2 + 5)x - 2y = 0 \qquad \text{--- (Pers. 1)}$$
$$-2x + (D^2 + 2)y = 0 \qquad \text{--- (Pers. 2)}$$

#### Langkah 2: Hitung $\Delta$
$$\Delta = (D^2 + 5)(D^2 + 2) - (-2)(-2) = D^4 + 7D^2 + 10 - 4 = D^4 + 7D^2 + 6$$
Faktorkan sebagai kuadrat dalam $D^2$:
$$\Delta = (D^2 + 1)(D^2 + 6)$$

Derajat $\Delta$ adalah $4$ $\implies$ harus ada **4 konstanta bebas**.

#### Langkah 3: Selesaikan $\Delta x = 0$
$$(r^2 + 1)(r^2 + 6) = 0 \implies r = \pm i \quad \text{atau} \quad r = \pm \sqrt{6}\,i$$
$$x(t) = c_1 \cos t + c_2 \sin t + c_3 \cos(\sqrt{6}\,t) + c_4 \sin(\sqrt{6}\,t)$$

#### Langkah 4: Cari $y(t)$ dari Persamaan 1 ($2y = x'' + 5x$)
Ingat sifat turunan kedua fungsi trigonometri:
- $D^2(\cos \omega t) = -\omega^2 \cos \omega t$
- $D^2(\sin \omega t) = -\omega^2 \sin \omega t$

Maka:
$$x''(t) = -(c_1 \cos t + c_2 \sin t) - 6\big(c_3 \cos(\sqrt{6}\,t) + c_4 \sin(\sqrt{6}\,t)\big)$$

Tambahkan $5x(t)$:
$$2y(t) = (-1 + 5)(c_1 \cos t + c_2 \sin t) + (-6 + 5)\big(c_3 \cos(\sqrt{6}\,t) + c_4 \sin(\sqrt{6}\,t)\big)$$
$$2y(t) = 4(c_1 \cos t + c_2 \sin t) - \big(c_3 \cos(\sqrt{6}\,t) + c_4 \sin(\sqrt{6}\,t)\big)$$

Bagi $2$:
$$y(t) = 2c_1 \cos t + 2c_2 \sin t - \frac{1}{2}c_3 \cos(\sqrt{6}\,t) - \frac{1}{2}c_4 \sin(\sqrt{6}\,t)$$

---

## Ringkasan Anti-Salah Saat Mengerjakan Metode Operator $D$

1. **Jangan bingung arti $\Delta x$ dan $\Delta y$:** Itu adalah **hasil eliminasi aljabar**, bukan asal mengalikan determinan dengan variabel.
2. **Jangan takut $x$ dan $y$ jadi sama:** Meskipun $\Delta x = 0$ dan $\Delta y = 0$ kelihatan mirip, **konstantanya berbeda** dan langsung terhubung lewat persamaan awal!
3. **Tips tercepat di ujian:** Setelah dapat $\Delta x = \dots$ dan menemukan $x(t)$, **langsung substitusi $x(t)$ ke salah satu persamaan awal yang paling gampang untuk mencari $y(t)$** — jadi konstanta berlebih tidak pernah muncul sejak awal!
4. **Cek jumlah konstanta:** Pastikan jumlah konstanta bebas pada solusi akhir **sama persis dengan pangkat tertinggi $D$ di dalam $\Delta$**.

