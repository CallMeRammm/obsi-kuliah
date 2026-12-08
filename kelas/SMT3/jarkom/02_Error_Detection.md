# Error Detection (Deteksi & Koreksi Kesalahan)

> **Inti Konsep:** Sinyal di kabel maupun udara selalu rentan terhadap gangguan (*noise*), sehingga bit `0` bisa berubah menjadi `1` atau sebaliknya. Supaya penerima tahu apakah data yang diterima masih utuh atau rusak, pengirim menambahkan **bit cadangan (redundansi)** di ujung data.

---

## 1. Jenis Kesalahan & Pendekatan Penanganan

### A. Dua Jenis Kesalahan Transmisi
1. **Single-Bit Error:** Hanya **1 bit** yang berubah (misal `0` jadi `1`) di dalam satu unit data; bit sebelum dan sesudahnya normal.
2. **Burst Error:** Sekelompok bit mengalami gangguan. **Panjang burst ($B$)** diukur dari **bit rusak pertama sampai bit rusak terakhir**, meskipun ada beberapa bit di tengahnya yang kebetulan tidak berubah (contoh: dari bit rusak pertama ke terakhir berjarak 10 bit $\implies$ panjang burst $B = 10$).

### B. 3 Pendekatan Menangani Kesalahan
1. **Error-Detection Codes:** Menambahkan bit deteksi agar penerima sadar ada error (lalu frame dibuang atau minta kirim ulang).
2. **Error-Correction Codes / FEC (*Forward Error Correction*):** Menambahkan bit redundansi yang cukup banyak agar penerima **bisa langsung memperbaiki bit yang rusak tanpa perlu minta kirim ulang**.
   - **Kapan FEC wajib dipakai?** Pada jaringan nirkabel (*wireless*, tingkat error tinggi) dan **komunikasi satelit** (waktu tempuh sinyal sangat lama sehingga kalau minta kirim ulang akan memakan waktu terlalu lama).
3. **ARQ (*Automatic Repeat Request*):** Jika penerima mendeteksi error (biasanya lewat CRC), penerima meminta pengirim mengirim ulang frame tersebut.

> **Konsep Redundansi:** Data asli sepanjang **$k$ bit** ditambah bit redundansi sebanyak **$(n - k)$ bit**, sehingga total panjang blok yang dikirim adalah **$n$ bit**.

---

## 2. Probabilitas Error & Contoh Kasus ISDN

Misalkan:
- **$P_b$** = *Bit Error Rate* (**BER**), yaitu peluang 1 bit mengalami error.
- **$F$** = Jumlah bit dalam 1 frame.
- **$P_1$** = Peluang frame tiba **tanpa error sama sekali**.
- **$P_2$** = Peluang frame tiba dengan **error yang tidak terdeteksi** (paling berbahaya!).
- **$P_3$** = Peluang frame tiba dengan **error yang berhasil terdeteksi** (dan tidak ada error tersembunyi).

Jika **tidak ada deteksi error sama sekali** ($P_3 = 0$), maka:
$$P_1 = (1 - P_b)^F$$
$$P_2 = 1 - P_1$$

### Contoh Hitungan ISDN (dari Slide):
Sebuah saluran ISDN **64 kbps** mengirim frame berukuran $F = 1000\text{ bit}$, dengan total sekitar **$5{,}529 \times 10^6$ frame per hari**.
- Target: maksimal hanya boleh ada **1 error tak terdeteksi per hari**, artinya:
  $$P_2 \text{ target} = \frac{1}{5{,}529 \times 10^6} = 0{,}18 \times 10^{-6}$$
- Jika jalur punya kualitas $P_b = 10^{-6}$ dan **tanpa error detection**:
  $$P_1 = (1 - 10^{-6})^{1000} = (0{,}999999)^{1000} \approx 0{,}999$$
  $$P_2 = 1 - 0{,}999 = 10^{-3}$$
- **Kesimpulan:** Peluang error aktual ($10^{-3}$) masih **1000 kali lebih besar (3 orde magnitudo)** daripada batas aman yang diinginkan ($0{,}18 \times 10^{-6}$). Oleh sebab itu, deteksi error mutlak dibutuhkan!

---

## 3. Alur Umum Deteksi Error

```text
Pengirim: Data (k bit) ---> Hitung E = f(Data) ---> Kirim [ Data | E ] (total n bit)
                                                               |
                                                        (Media Transmisi)
                                                               |
Penerima: Terima [ Data' | E ] ---> Hitung E' = f(Data') ---> Bandingkan E' dengan E
                                                                - Sama    = Terima (Valid)
                                                                - Berbeda = Error terdeteksi!
```

---

## 4. Metode 1: Parity Check (Bit Paritas)

Metode paling sederhana: menambahkan **1 bit** agar jumlah angka `1` selalu genap atau selalu ganjil.

### A. 1-D Parity (Paritas 1 Dimensi)
- **Even Parity (Genap):** Total angka `1` (data + bit paritas) harus **genap**.
- **Odd Parity (Ganjil):** Total angka `1` (data + bit paritas) harus **ganjil**.
- **Contoh:** Karakter IRA `'G'` dalam 7-bit biner adalah `1110001` (ada empat angka `1`).
  - Jika memakai **Odd Parity**, tambahkan bit paritas **`1`** $\rightarrow$ `11110001` (total lima angka `1` = ganjil).
  - Jika memakai **Even Parity**, tambahkan bit paritas **`0`** $\rightarrow$ `01110001` (total empat angka `1` = genap).
- **Kelemahan 1-D Parity:** Hanya bisa mendeteksi error berjumlah **ganjil** (1, 3, 5 bit rusak). Jika **2 bit** (atau kelipatan genap) berubah bersamaan, jumlah angka `1` tetap memenuhi aturan paritas sehingga **error lolos tidak terdeteksi**.

### B. 2-D Parity (Paritas 2 Dimensi)
Data disusun dalam bentuk baris dan kolom (matriks), lalu dihitung bit paritas untuk **setiap baris**, **setiap kolom**, serta **bit pojok**.
- **Kelebihan:** Jika terjadi **1-bit error**, perpotongan baris yang salah dan kolom yang salah langsung menunjukkan posisi tepat bit tersebut $\rightarrow$ bisa **dideteksi sekaligus dikoreksi**.
- **Kelemahan:** Tetap tidak bisa mendeteksi pola error genap yang simetris (misalnya **4 bit error** yang membentuk sudut persegi panjang pada baris & kolom yang sama).

---

## 5. Metode 2: Internet Checksum (IP, TCP, UDP)

Dipakai pada protokol **IP, TCP, dan UDP**. Caranya menjumlahkan seluruh potongan data 16-bit menggunakan **aritmetika ones-complement**.

### Aturan Aritmetika Ones-Complement (End-Around Carry)
Jika hasil penjumlahan menghasilkan **carry** (kelebihan bit di paling kiri), bit carry tersebut **diambil dan ditambahkan kembali ke bit paling kanan**.
- **Contoh Biner 4-bit:** `1101 + 1011 = 11000`. Ada carry `1` di depan $\rightarrow$ ambil `1000 + 1 = 1001`.
- **Ones-Complement (Membalik bit):** Ubah semua `0` menjadi `1` dan `1` menjadi `0` (dalam heksadesimal, cukup kurangi setiap digit hex dari `F`, karena $F_{16} = 15_{10}$).

### Langkah-Langkah & Contoh Soal Lengkap (10 Oktet Hex)
Misalkan kita ingin mengirim 10 oktet data hex (dibagi menjadi 5 kata 16-bit), dengan field checksum awalnya diisi `0000`:
`00 01` | `F2 03` | `F4 F5` | `F6 F7` | `00 00`

1. **Di Sisi Pengirim (Menghitung Checksum):**
   - `0001 + F203 = F204`
   - `F204 + F4F5 = 1E6F9` $\rightarrow$ ada carry `1`, tambahkan ke kanan: `E6F9 + 1 = E6FA`
   - `E6FA + F6F7 = 1DDF1` $\rightarrow$ ada carry `1`, tambahkan ke kanan: `DDF1 + 1 = DDF2`
   - Tambahkan checksum awal (`0000`): `DDF2 + 0000 = DDF2`
   - **Ones-Complement** dari `DDF2` (kurangi setiap digit dari `F`):
     - `F - D = 2`, `F - D = 2`, `F - F = 0`, `F - 2 = D`
     - Jadi **Checksum = `220D`**!
   - Data yang dikirim menjadi: `0001`, `F203`, `F4F5`, `F6F7`, **`220D`**.

2. **Di Sisi Penerima (Verifikasi):**
   - Jumlahkan semua kata 16-bit **termasuk** nilai checksum yang diterima:
   - `(0001 + F203 + F4F5 + F6F7) + 220D = DDF2 + 220D = FFFF`
   - Karena hasilnya semua bit `1` (`FFFF`), atau komplemennya `0000`, maka data dinyatakan **VALID (bebas error)**.

---

## 6. Metode 3: Cyclic Redundancy Check (CRC)

**CRC** adalah metode deteksi error paling kuat dan paling banyak dipakai di Layer 2 (Ethernet FCS, Wi-Fi, HDLC). Prinsipnya menggunakan **pembagian biner modulo-2 (XOR)**.

### Istilah Penting:
- **$D$:** Data asli sepanjang **$k$ bit**.
- **$F$:** **FCS** (*Frame Check Sequence*) sepanjang **$(n - k)$ bit** yang akan ditempel di belakang $D$.
- **$P$:** Pembagi (*Divisor / Generator*) yang sudah disepakati pengirim & penerima, panjangnya **$(n - k + 1)$ bit** (1 bit lebih panjang dari FCS).
- **$T$:** Frame lengkap yang dikirim ($n$ bit) $= 2^{n-k}D + F$ (artinya data $D$ digeser ke kiri sebanyak $(n-k)$ bit atau ditambah $(n-k)$ angka `0` di belakangnya, lalu diisi $F$).

### Aturan Aritmetika Modulo-2 (Sangat Mudah!)
Penjumlahan **dan** pengurangan dalam modulo-2 **sama persis dengan gerbang XOR** (tanpa ada *carry* maupun *borrow*):
- Bit sama $\rightarrow$ `0` (`0 XOR 0 = 0`, `1 XOR 1 = 0`)
- Bit beda $\rightarrow$ `1` (`1 XOR 0 = 1`, `0 XOR 1 = 1`)
- Contoh dari slide:
  - `1111 + 1010 = 0101`
  - `1111 - 0101 = 1010`
  - Perkalian `11001 * 11`: geser dan XOR seperti perkalian biasa $\rightarrow$ `101011`.

### Cara Kerja CRC (Pengirim & Penerima)
1. **Pengirim:**
   - Tambahkan **$(n-k)$ buah bit `0`** di belakang data $D$ (membentuk $2^{n-k}D$).
   - Bagi $2^{n-k}D$ dengan pembagi $P$ memakai pembagian XOR $\rightarrow$ didapat hasil bagi $Q$ dan **sisa bagi $R$** (panjang $(n-k)$ bit).
   - Jadikan sisa bagi $R$ sebagai **FCS ($F = R$)** dan tempelkan menggantikan nol-nol tadi: $T = 2^{n-k}D + R$.
   - Karena $R \oplus R = 0$ dalam modulo-2, maka frame $T$ sekarang **habis dibagi $P$** (sisa = `0`).
2. **Penerima:**
   - Bagi frame $T$ yang diterima dengan pembagi $P$ yang sama.
   - Jika sisa bagi **$= 0$** $\rightarrow$ Frame dianggap **benar**.
   - Jika sisa bagi **$\neq 0$** $\rightarrow$ Terjadi **error**, frame dibuang!

### Contoh Hitungan CRC Step-by-Step (dari Slide)
Diketahui:
- Data $D = 1010001101$ ($k = 10$ bit)
- Divisor $P = 110101$ ($6$ bit $\implies$ panjang FCS $n - k = 5$ bit, total frame $n = 15$ bit)

**Langkah 1:** Tambah 5 buah bit `0` di belakang $D$:
$$2^5 D = 101000110100000$$

**Langkah 2:** Bagi $101000110100000$ dengan $110101$ menggunakan XOR:
- Mulai dari 6 bit pertama: `101000` $\oplus$ `110101` = `011101` (buang `0` di depan $\rightarrow$ `11101`, turunkan `1` $\rightarrow$ `111011`)
- `111011` $\oplus$ `110101` = `001110` (buang dua `0` di depan $\rightarrow$ `1110`, turunkan `10` $\rightarrow$ `111010`)
- `111010` $\oplus$ `110101` = `001111` (buang dua `0` di depan $\rightarrow$ `1111`, turunkan `00` $\rightarrow$ `111100`)
- `111100` $\oplus$ `110101` = `001001` (buang dua `0` di depan $\rightarrow$ `1001`, turunkan `00` $\rightarrow$ `100100`)
- `100100` $\oplus$ `110101` = `010001` (buang `0` di depan $\rightarrow$ `10001`, turunkan `0` terakhir $\rightarrow$ `100010`)
- `100010` $\oplus$ `110101` = `010111` (bit habis, sisa tinggal 5 bit jika digeser... tunggu: mari cek ulang turunan bit dari `101000110100000` panjang 15 bit!)

Mari teliti posisi ke-1 sampai ke-15: `1 0 1 0 0 0 | 1 1 0 1 0 0 0 0 0`
1. Bit 1–6: `101000` $\oplus$ `110101` = `011101` (sisa `11101`)
2. Turun bit 7 (`1`): `111011` $\oplus$ `110101` = `001110` (sisa `1110`)
3. Turun bit 8 (`1`) & bit 9 (`0`): `111010` $\oplus$ `110101` = `001111` (sisa `1111`)
4. Turun bit 10 (`1`) & bit 11 (`0`): `111110` $\oplus$ `110101` = `001011` (sisa `1011`)
5. Turun bit 12 (`0`) & bit 13 (`0`): `101100` $\oplus$ `110101` = `011001` (sisa `11001`)
6. Turun bit 14 (`0`): `110010` $\oplus$ `110101` = `000111` (sisa `111`)
7. Turun bit 15 (`0`): `1110` (hanya 4 bit, kurang dari 6 bit, maka tidak dibagi lagi / hasil bagi 0) $\rightarrow$ pad 5 bit di depan dengan `0` $\implies$ **`01110`**!

Jadi **FCS ($R$) = `01110`**, dan frame yang dikirim:
$$T = 1010001101\mathbf{01110}$$

### Representasi Polinomial CRC
Bilangan biner juga bisa ditulis sebagai polinomial $X$ (koefisien 1 berarti pangkat tersebut ada):
- $D = 1010001101 \iff D(X) = X^9 + X^7 + X^3 + X^2 + 1$
- $P = 110101 \iff P(X) = X^5 + X^4 + X^2 + 1$
- $R = 01110 \iff R(X) = X^3 + X^2 + X$

> **Kapan Error Lolos dari CRC?**
> Jika terjadi pola error $E(X)$, error tersebut hanya akan tidak terdeteksi apabila **$P(X)$ habis membagi $E(X)$**. Karena itu dipilih polinomial standar yang sangat kuat seperti: **CRC-12**, **CRC-ANSI**, **CRC-CCITT**, dan **IEEE-802 (CRC-32)**.

### Implementasi Hardware (Shift Register + Gerbang XOR)
Di perangkat keras (NIC), pembagian CRC dilakukan super cepat tanpa CPU dengan rangkaian **Shift Register 1-bit** sebanyak $(n-k)$ buah ($C_4, C_3, C_2, C_1, C_0$) dan **gerbang XOR** yang diletakkan sesuai posisi koefisien `1` pada $P(X)$ ($X^5 + X^4 + X^2 + 1$). Setelah seluruh 10 bit data $D$ digeser masuk (*10 step*), isi register langsung menunjukkan nilai FCS **`01110`**.

---

## 7. Latihan Soal & Pembahasan

1. **Karakter `A` dalam ASCII 7-bit adalah `1000001`. Tentukan byte 8-bitnya jika memakai Even Parity dan Odd Parity!**
   - **Jawaban:** Pada `1000001`, terdapat **2** buah angka `1` (sudah genap).
     - **Even Parity:** Tambahkan bit `0` $\rightarrow$ **`01000001`** (total dua angka `1` = genap).
     - **Odd Parity:** Tambahkan bit `1` $\rightarrow$ **`11000001`** (total tiga angka `1` = ganjil).

2. **Mengapa transmisi satelit lebih memilih FEC dibanding ARQ?**
   - **Jawaban:** Karena jarak ke satelit sangat jauh sehingga waktu tunda propagasi (*propagation delay*) sangat besar. Meminta pengiriman ulang (ARQ) akan membuat komunikasi sangat lambat, sedangkan **FEC** memungkinkan penerima langsung memperbaiki bit yang rusak di tempat.

3. **Hitung Internet Checksum dari dua kata 16-bit berikut: `A123` dan `7EF0`!**
   - **Pembahasan:**
     - `A123 + 7EF0 = 12013` (dalam hex: `3+0=3`, `2+F=11` $\rightarrow$ tulis `1` simpan `1`, `1+E+1=10` $\rightarrow$ tulis `0` simpan `1`, `A+7+1=12` $\rightarrow$ tulis `2` carry `1`).
     - Ada *end-around carry* `1`: `2013 + 1 = 2014`.
     - Ambil *ones-complement* (`FFFF - 2014`): `F-2=D`, `F-0=F`, `F-1=E`, `F-4=B` $\implies$ Checksum = **`DFEB`**.
     - Cek penerima: `2014 + DFEB = FFFF` (Valid!).

