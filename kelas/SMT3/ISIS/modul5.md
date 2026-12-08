## Part 5: Analisis Sistem LTI dengan Transformasi Laplace (Modul DDA 14)

### Hubungan dengan Materi Sebelumnya (Part 3 & Part 4)

Pada **Part 3** dan **Part 4**, fokus utama kita adalah **sinyal**: bagaimana mengubah sinyal $x(t)$ menjadi $X(s)$ dan membaca bentuk waktu sinyal tersebut dari peta _Region of Convergence_ (ROC)-nya.

  

Sekarang di **Part 5**, kita menggeser fokus dari _sinyal_ ke **sistem**. Jika tanggapan impuls $h(t)$ ditransformasikan ke kawasan-$s$, kita mendapatkan **Fungsi Alih (_Transfer Function_) $H(s)$**. Keajaiban utama Transformasi Laplace terletak di sini: tanpa perlu menghitung integral konvolusi atau mencari invers Laplace yang panjang, kita cukup melihat **lokasi _pole_ dan posisi arsiran ROC dari $H(s)$** pada bidang-$s$ untuk langsung mengetahui apakah sebuah sistem bersifat **kausal** dan apakah sistem tersebut **stabil**.

  

### Subbab 5.1: Fungsi Alih (_Transfer Function_) $H(s)$ sebagai Identitas Sistem

#### Konsep & Pattern Utama

1. **Dari Konvolusi ke Perkalian Aljabar:** Hubungan masukan $x(t)$ dan keluaran $y(t)$ pada sistem LTI waktu kontinu yang awalnya berupa konvolusi berubah menjadi perkalian sederhana di kawasan-$s$:
    
    $$y(t) = x(t) * h(t) \iff Y(s) = X(s)H(s)$$
    
2. **Makna Fisik $H(s)$:** Fungsi alih $H(s) = \frac{Y(s)}{X(s)}$ merupakan "identitas" atau karakteristik bawaan dari sistem itu sendiri, tidak bergantung pada sinyal masukan apa yang diberikan. Semua sifat fisik sistem—seperti apakah sistem bereaksi sebelum diberi masukan (kausalitas) atau apakah keluaran sistem akan meledak tak terkendali (stabilitas)—terekam di dalam bentuk aljabar $H(s)$ dan daerah ROC-nya.
    

### Subbab 5.2: Membaca Sifat Kausalitas Sistem dari Bidang-$s$

#### Konsep & Intuisi Geometris

1. **Akar Konsep di Domain Waktu:** Sistem dikatakan **kausal** apabila keluarannya saat ini hanya bergantung pada masukan saat ini dan masa lalu, bukan masa depan. Secara matematis, artinya sistem tidak boleh bereaksi sebelum impuls datang pada $t = 0$, sehingga tanggapan impulsnya wajib bernilai nol untuk waktu negatif ($h(t) = 0$ untuk $t < 0$). Dengan kata lain, $h(t)$ pasti merupakan sinyal **_right-sided_**.
    
2. **Dampaknya pada ROC:** Karena $h(t)$ bersifat _right-sided_, maka berdasarkan Sifat 4 ROC (Part 3), daerah konvergensi $H(s)$ dari sistem kausal pasti berupa **bidang setengah kanan (_Right-Half Plane_ / RHP)**.
    
3. **Jebakan Konseptual yang Sering Muncul di Ujian:**
    
    - **Benar:** Jika sistem LTI **kausal** $\implies$ ROC dari $H(s)$ pasti berupa _Right-Half Plane_.
        
    - **Salah (Tidak Selalu Berlaku Sebaliknya):** Jika ROC dari $H(s)$ berupa _Right-Half Plane_ $\not\implies$ sistem otomatis kausal! Mengapa? Karena ROC berbentuk _Right-Half Plane_ hanya menjamin bahwa $h(t)$ bersifat _right-sided_ (mulai dari suatu waktu $T_1$), padahal $T_1$ bisa saja bernilai negatif (misalnya sistem sudah merespons sejak $t = -1$ detik).
        
4. **Aturan Emas untuk Fungsi Alih Rasional:** Pengecualian berlaku apabila $H(s)$ berbentuk **fungsi rasional** (rasio dua polinomial, tanpa suku eksponensial seperti $e^s$). Untuk $H(s)$ rasional, sinyal _right-sided_ selalu dimulai tepat pada $t = 0$. Oleh karena itu, **jika $H(s)$ rasional, ROC yang berada di sebelah kanan _pole_ paling kanan menjamin 100% bahwa sistem tersebut kausal**.
    

|**Sifat Sistem**|**Syarat di Domain Waktu**|**Syarat Umum pada ROC H(s)**|**Syarat Khusus Jika H(s) Rasional**|
|---|---|---|---|
|**Kausal**|$h(t) = 0$ untuk $t < 0$ (_right-sided_)|Berupa _Right-Half Plane_ (perlu cek titik awal $t$)|ROC tepat di **sebelah kanan _pole_ paling kanan**|
|**Antikausal**|$h(t) = 0$ untuk $t > 0$ (_left-sided_)|Berupa _Left-Half Plane_ (perlu cek titik akhir $t$)|ROC tepat di **sebelah kiri _pole_ paling kiri**|

#### Inti Konseptual dari Contoh 1, 2, dan 3 (Modul DDA 14)

- **Contoh 1 ($h(t) = e^{-t}u(t)$):** Sinyal nol untuk $t < 0$ (kausal). Fungsi alihnya rasional $H(s) = \frac{1}{s+1}$ dengan ROC $\text{Re}\{s\} > -1$ (di kanan _pole_ tunggal $s = -1$).
    
- **Contoh 2 ($h(t) = e^{-\vert{}t\vert{}}$):** Sinyal bernilai tak-nol baik untuk $t < 0$ maupun $t > 0$ (_two-sided_ / tak kausal). Fungsi alihnya rasional $H(s) = \frac{-2}{s^2 - 1}$ dengan ROC berbentuk pita $-1 < \text{Re}\{s\} < 1$ (bukan _Right-Half Plane_).
    
- **Contoh 3 ($H(s) = \frac{e^s}{s+1}$, $\text{Re}\{s\} > -1$):** Ini contoh jebakan klasik! Meskipun ROC-nya berada di kanan _pole_ paling kanan ($\text{Re}\{s\} > -1$), faktor pembilang $e^s$ membuat $H(s)$ **bukan fungsi rasional** dan menggeser sinyal maju 1 detik menjadi $h(t) = e^{-(t+1)}u(t+1)$. Karena $h(t) \ne 0$ pada selang $-1 < t < 0$, sistem ini **tidak kausal**.
    

### Subbab 5.3: Membaca Sifat Stabilitas Sistem dari Bidang-$s$

#### Konsep & Intuisi Geometris

1. **Jembatan antara Stabilitas BIBO dan Transformasi Fourier:**
    
    - Dari materi pra-UTS, sistem LTI waktu kontinu dikatakan stabil BIBO (_Bounded-Input Bounded-Output_) jika dan hanya jika tanggapan impulsnya terintegralkan secara mutlak: $\int_{-\infty}^{\infty} \vert{}h(t)\vert{}\,dt < \infty$.
        
    - Sekarang lihat rumus Transformasi Laplace $H(s) = \int_{-\infty}^{\infty} h(t)e^{-\sigma t}e^{-j\omega t}\,dt$ tepat pada garis vertikal **$\sigma = 0$** (yaitu sepanjang **sumbu imajiner $j\omega$**). Saat $\sigma = 0$, faktor $e^{-\sigma t}$ menjadi $1$, sehingga syarat konvergensi $H(s)$ pada garis $\sigma = 0$ berubah menjadi syarat yang sama persis dengan syarat kestabilan BIBO.
        
2. **Aturan Emas Stabilitas:** Sebuah sistem LTI bersifat **stabil BIBO jika dan hanya jika ROC dari fungsi alih $H(s)$ mencakup seluruh sumbu imajiner $j\omega$** (garis $\text{Re}\{s\} = 0$).
    
3. **Teorema Utama Sistem Kendali & Sinyal (Kausal + Rasional + Stabil):** Bagaimana jika kita menginginkan sistem nyata (kausal dengan $H(s)$ rasional) yang sekaligus stabil?
    
    - Karena **kausal & rasional**, ROC harus berada di **sebelah kanan _pole_ paling kanan**.
        
    - Karena **stabil**, ROC tersebut harus **mencakup sumbu-$j\omega$** ($\text{Re}\{s\} = 0$).
        
    - Secara geometris pada bidang-$s$, kedua syarat ini hanya bisa terpenuhi secara bersamaan jika **seluruh _pole_ sistem terletak di sebelah kiri sumbu-$j\omega$** (semua _pole_ memiliki bagian real negatif, $\text{Re}\{\text{pole}\} < 0$). Jika ada satu saja _pole_ berada di sumbu-$j\omega$ atau di sebelah kanannya, sistem kausal tersebut dipastikan **tidak stabil**.
        

#### Inti Konseptual dari Contoh 4 & Contoh 5 (Modul DDA 14)

Pada **Contoh 4**, diberikan fungsi alih rasional $H(s) = \frac{s-1}{(s+1)(s-2)}$ yang memiliki dua _pole_, yaitu di $s = -1$ (kiri sumbu-$j\omega$) dan $s = 2$ (kanan sumbu-$j\omega$). Tanpa informasi ROC, ada 3 kemungkinan sistem fisik yang berbeda dari rumus aljabar yang sama:

  

- **Pilihan 1 — Jika sistem dipaksa Kausal:** ROC harus di kanan _pole_ paling kanan ($\text{Re}\{s\} > 2$). Karena area $\text{Re}\{s\} > 2$ tidak melewati garis $\text{Re}\{s\} = 0$ (sumbu-$j\omega$), sistem ini **kausal tetapi tidak stabil** (tanggapan impulsnya mengandung suku tumbuh $e^{2t}u(t)$).
    
- **Pilihan 2 — Jika sistem dipaksa Stabil:** ROC harus mencakup sumbu-$j\omega$, sehingga satu-satunya pilihan adalah pita tengah ($-1 < \text{Re}\{s\} < 2$). Karena berbentuk pita (bukan _Right-Half Plane_), sistem ini **stabil tetapi tidak kausal** ($h(t)$ memiliki komponen _left-sided_ $-\frac{1}{3}e^{2t}u(-t)$).
    
- **Pilihan 3 — Jika sistem dipaksa Antikausal:** ROC berada di kiri _pole_ paling kiri ($\text{Re}\{s\} < -1$). Area ini juga tidak mencakup sumbu-$j\omega$, sehingga sistem **antikausal dan tidak stabil**.
    

Sementara pada **Contoh 5** ($h(t) = e^{-t}u(t)$), satu-satunya _pole_ berada di $s = -1$ (di sebelah kiri sumbu-$j\omega$) dengan ROC $\text{Re}\{s\} > -1$. Karena ROC berada di kanan _pole_ terkanan sekaligus mencakup sumbu-$j\omega$, sistem ini **kausal sekaligus stabil**.

  

### Subbab 5.4: Dari Persamaan Diferensial & Rangkaian Fisik ke Fungsi Alih $H(s)$

#### Konsep & Pattern Utama

1. **Transformasi Persamaan Diferensial LKK:** Untuk sistem LTI yang dijelaskan oleh persamaan diferensial linear koefisien konstan umum:
    
    $$\sum_{k=0}^{N} a_k \frac{d^k y(t)}{dt^k} = \sum_{l=0}^{M} b_l \frac{d^l x(t)}{dt^l}$$
    
    Dengan mengenakan Transformasi Laplace menggunakan sifat diferensiasi ($\frac{d^k}{dt^k} \leftrightarrow s^k$), operasi kalkulus berubah menjadi aljabar polinomial rasional:
    
    $$H(s) = \frac{Y(s)}{X(s)} = \frac{\sum_{l=0}^{M} b_l s^l}{\sum_{k=0}^{N} a_k s^k}$$
    
2. **Makna Pembilang dan Penyebut:**
    
    - Akar-akar pembilang ($\sum b_l s^l = 0$) menentukan **_zero_** dari sistem.
        
    - Akar-akar penyebut ($\sum a_k s^k = 0$) menentukan **_pole_** dari sistem—yang merupakan karakteristik alami/internal sistem tersebut.
        
3. **Pesan Konseptual Penting:** Persamaan diferensial saja **belum mendefinisikan sistem secara utuh** karena hanya menghasilkan bentuk aljabar $H(s)$ tanpa ROC. Untuk menentukan tanggapan impuls $h(t)$ yang tunggal, selalu dibutuhkan **satu informasi tambahan** mengenai sifat sistem (misalnya keterangan bahwa sistem kausal, antikausal, atau stabil).
    

#### Inti Konseptual dari Contoh 6 & Contoh 7 (Modul DDA 14)

- **Contoh 6 (Rangkaian RLC Seri):** Dengan menerapkan Hukum Kirchhoff pada rangkaian seri $R$, $L$, dan $C$ (keluaran di tegangan kapasitor $y(t)$), diperoleh persamaan diferensial orde-2: $LC\frac{d^2y(t)}{dt^2} + RC\frac{dy(t)}{dt} + y(t) = x(t)$. Transformasi Laplace langsung memberikan fungsi alih $H(s) = \frac{1/(LC)}{s^2 + (R/L)s + 1/(LC)}$.
    
- **Contoh 7 (Identifikasi Sistem dari Data Masukan & Keluaran):** Jika diketahui masukan $x(t) = e^{-3t}u(t)$ ($\text{Re}\{s\} > -3$) menghasilkan keluaran $y(t) = [e^{-t} - e^{-2t}]u(t)$ ($\text{Re}\{s\} > -1$), kita bisa membagi $H(s) = \frac{Y(s)}{X(s)} = \frac{s+3}{(s+1)(s+2)}$. Untuk menentukan ROC dari $H(s)$ di antara 3 pilihan ($\text{Re}\{s\} < -2$, $-2 < \text{Re}\{s\} < -1$, atau $\text{Re}\{s\} > -1$), kita gunakan aturan irisan konvolusi $R_Y \supseteq R_X \cap R_H$. Hanya **$\text{Re}\{s\} > -1$** yang irisannya dengan $\text{Re}\{s\} > -3$ menghasilkan ROC milik $Y(s)$. Dari ROC $\text{Re}\{s\} > -1$ ini, kita langsung menyimpulkan sistem bersifat **kausal** (RHP) sekaligus **stabil** (mencakup sumbu-$j\omega$).
    

Seluruh konsep utama **Part 5 (Modul DDA 14)** telah selesai dibahas. Apakah ada konsep di atas—seperti perbedaan _right-sided_ vs kausal atau cara menentukan ROC dari irisan $X(s)$ dan $Y(s)$—yang ingin didiskusikan lebih dalam, atau kamu siap ketik **"lanjut"** untuk masuk ke **Part 6 (Analisis Sinyal Diskrit di Kawasan Frekuensi: DTFS & DTFT — Modul DDA 16)**?