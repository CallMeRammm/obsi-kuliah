# Wireless Technology & Keamanan / Enkripsi Nirkabel

> **Inti Konsep:** Jaringan nirkabel (WLAN / Wi-Fi) menggantikan kabel dengan gelombang radio. Karena udara dipakai bersama-sama (*shared medium*), komunikasi Wi-Fi berjalan **Half-Duplex**, lebih rentan tabrakan sinyal, dan sangat membutuhkan **enkripsi** karena siapa saja di sekitar area pancar bisa menangkap gelombang radionya.

---

## 1. Dasar Jaringan Nirkabel & Pita Frekuensi Bebas Lisensi

### Karakteristik Sinyal Radio
- **Half-Duplex & Shared Medium:** Mirip dengan Hub Ethernet lama (`10BaseT`), perangkat di satu kanal Wi-Fi berbagi media yang sama dan mengirim data secara bergantian.
- **Hubungan Frekuensi, Kecepatan, dan Jangkauan:**
  - Semakin **tinggi frekuensi** $\rightarrow$ **kecepatan data makin tinggi**, tetapi **jangkauan makin pendek** dan lebih mudah terhalang tembok.
  - Semakin **rendah frekuensi** $\rightarrow$ jangkauan lebih jauh dan lebih kuat menembus halangan, tetapi kecepatan lebih rendah.

### 3 Pita Frekuensi Tanpa Lisensi (*Unlicensed Bands*)
1. **900 MHz** $\rightarrow$ **ISM Band** (*Industrial, Scientific, and Medical*)
2. **2.4 GHz** $\rightarrow$ **ISM Band**
3. **5 GHz** $\rightarrow$ **UNII Band** (*Unlicensed National Information Infrastructure*)

> **Lembaga & Standar Terkait:** **IEEE** (pembuat standar teknis 802.11), **FCC** (AS) & **ETSI** (Eropa) pengatur spektrum radio, **Wi-Fi Alliance** (sertifikasi kompatibilitas antar merek), dan **WLANA**.

---

## 2. Perbandingan Standar IEEE 802.11

| Standar | Tahun | Frekuensi | Kecepatan Maks | Modulasi / Teknologi | Catatan Penting |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **802.11** (Asli) | 1997 | 2.4 GHz | 1 – 2 Mbps | IR, FHSS, DSSS | Versi awal (sudah usang) |
| **802.11b** | 1999 | 2.4 GHz | **11 Mbps** | DSSS | Punya **3 kanal non-overlapping** (**Channel 1, 6, 11**), lebar tiap kanal 22 MHz |
| **802.11a** | 1999 | **5 GHz** | **54 Mbps** | **OFDM** | Punya **12 kanal non-overlapping** (indoor & outdoor); tidak cocok langsung dengan 2.4 GHz |
| **802.11g** | 2003 | 2.4 GHz | **54 Mbps** | **OFDM** / DSSS | **Backward compatible** dengan 802.11b (tetapi kecepatan turun bila ada perangkat 11b) |
| **802.11h** | 2003 | 5 GHz | - | **DFS & TPC** | Aturan Eropa di 5 GHz untuk menghindari gangguan radar (**DFS** = pindah kanal otomatis, **TPC** = atur daya pancar) |
| **802.11n** | 2009 | 2.4 & 5 GHz | **100+ Mbps** | **MIMO** (hingga 8 antena) | Memakai banyak antena bersamaan untuk menggandakan kecepatan & jangkauan |

---

## 3. Cara Kerja Akses Media: CSMA/CA (RTS/CTS)

Berbeda dengan kabel yang memakai CSMA/CD, Wi-Fi memakai **CSMA/CA (*Collision Avoidance*)** melalui mekanisme jabat tangan **RTS/CTS**:
1. Pengirim mengirim **RTS (*Request to Send*)** ke Access Point (AP) untuk izin mengirim.
2. AP membalas dengan **CTS (*Clear to Send*)** yang menyertakan informasi **durasi waktu pengiriman** (sehingga perangkat lain di sekitar ikut membaca dan tahu harus diam menunggu sampai durasi selesai).
3. Pengirim mengirimkan **Data**.
4. Penerima membalas **ACK (*Acknowledgment*)** untuk **setiap paket** yang berhasil diterima (karena Wi-Fi rawan gangguan, pengirim butuh kepastian paket sampai).

---

## 4. Komponen & Mode Topologi Wi-Fi

### Komponen Utama:
- **Access Point (AP):** Penghubung antara perangkat nirkabel ke jaringan kabel (Distribution System / Switch).
- **Wireless NIC:** Kartu jaringan Wi-Fi di laptop/HP.
- **Antena:** Menguatkan sinyal; penguatan antena diukur dalam satuan **dBi**.

### 3 Mode Topologi WLAN:
1. **IBSS (*Independent Basic Service Set*) / Ad-Hoc Mode:**
   - Komunikasi **langsung antar Wireless NIC (peer-to-peer)** **tanpa Access Point**.
   - Mudah dibuat mendadak, tetapi **sulit diperluas** (skalabilitas buruk).
2. **BSS (*Basic Service Set*) / Infrastructure Mode:**
   - Semua perangkat terhubung melalui **1 Access Point (AP)** yang tersambung ke *Distribution System* (jaringan kabel).
   - Diidentifikasi oleh nama jaringan bernama **SSID** (*Service Set Identifier*, maksimal **32 karakter**).
3. **ESS (*Extended Service Set*):**
   - Gabungan **dua atau lebih AP** yang terhubung ke jaringan kabel yang sama dan menggunakan **SSID yang sama**, sehingga pengguna bisa berpindah ruangan (**roaming**) tanpa putus koneksi. (Tips: gunakan kanal berbeda yang tidak tumpang tindih seperti 1, 6, 11 agar AP berdekatan tidak saling menginterferensi).

---

## 5. Konsep Dasar Enkripsi & Algoritma RSA

Secara default, data radio dapat disadap siapa saja di udara. Maka data harus diacak (**Enkripsi**: *Plaintext* $\rightarrow$ *Ciphertext*) dan dikembalikan oleh penerima (**Dekripsi**: *Ciphertext* $\rightarrow$ *Plaintext*).

### A. Enkripsi Simetris (*Symmetric*) vs Asimetris (*Asymmetric*)
- **Enkripsi Simetris:** Memakai **1 kunci yang sama** untuk enkripsi dan dekripsi (harus dirahasiakan bersama).
  - *Contoh sederhana:*
    - **Substitusi:** Menggeser/mengganti huruf dengan aturan tertentu (analogi bahasa gaul *"matamu"* / *"dagadu"*).
    - **Aritmetika Mod-10 (Desimal):** Menjumlahkan digit pesan dengan digit kunci lalu ambil sisa bagi 10; dekripsi tinggal dikurangi kunci mod 10.
    - **Mod-2 (XOR) / Scrambling:** Dalam biner, `Plaintext XOR Kunci = Ciphertext`, lalu di penerima `Ciphertext XOR Kunci = Plaintext`! Sangat cepat di komputer.
- **Enkripsi Asimetris (*Public-Key*):** Memakai **sepasang kunci berbeda** yang saling berpasangan secara matematis:
  - **Public Key ($e, n$):** Boleh disebar ke siapa saja.
  - **Private Key ($d, n$):** Wajib dirahasiakan pemiliknya.

### B. Cara Kerja Algoritma RSA (Langkah demi Langkah)

1. **Pembangkitan Kunci (oleh Penerima):**
   - Pilih dua bilangan prima rahasia: **$p$** dan **$q$**.
   - Hitung modulus: **$n = p \times q$**.
   - Hitung fungsi totien: **$v = (p - 1)(q - 1)$**.
   - Pilih kunci publik **$e$** (relatif prima terhadap $v$, yaitu $\text{FPB}(e, v) = 1$).
   - Cari kunci privat **$d$** sehingga memenuhi:
     $$e \cdot d \equiv 1 \pmod{v}$$
   - Publikasikan **Public Key = $(e, n)$**, simpan rahasia **Private Key = $(d, n)$**.

2. **Enkripsi (oleh Pengirim memakai Public Key Penerima):**
   $$c = m^e \bmod n$$

3. **Dekripsi (oleh Penerima memakai Private Key Miliknya Sendiri):**
   $$m = c^d \bmod n$$

#### Contoh Hitungan Mini RSA (Agar Langsung Paham):
Misalkan penerima memilih $p = 3$ dan $q = 11$:
- $n = 3 \times 11 = 33$
- $v = (3-1)(11-1) = 2 \times 10 = 20$
- Pilih $e = 3$ (relatif prima dengan $20$).
- Cari $d$ agar $3 \cdot d \equiv 1 \pmod{20}$ $\implies$ coba $d = 7$, karena $3 \times 7 = 21 = 1 \times 20 + 1 \equiv 1 \pmod{20}$.
- Maka **Public Key = $(3, 33)$** dan **Private Key = $(7, 33)$**.
- Jika pengirim ingin mengirim pesan angka **$m = 4$**:
  - **Enkripsi:** $c = 4^3 \bmod 33 = 64 \bmod 33 = \mathbf{31}$.
  - **Dekripsi:** $m = 31^7 \bmod 33$ (atau $(-2)^7 \bmod 33 = -128 \bmod 33 = \mathbf{4}$ — kembali utuh!).

---

## 6. Keamanan Wireless (Mengapa Pengaturan Dasar Berbahaya?)

Access Point baru umumnya keluar pabrik dalam mode **Open-Access** (siapa saja bisa masuk tanpa password!). Tiga fitur keamanan dasar pada 802.11 **terbukti lemah**:

1. **Menyembunyikan SSID (*Hide SSID*):** Tetap lemah karena SSID dikirim **secara terang-terangan (*in the clear*)** di udara saat perangkat klien mengirim paket *probe/association*, sehingga gampang disadap sniffer.
2. **Static WEP (*Wired Equivalent Privacy* — Open / Shared-Key):** Kunci enkripsinya statis dan algoritma RC4 pada WEP memiliki kelemahan fatal yang dapat dibobol dalam hitungan menit.
3. **MAC Filtering:** Alamat MAC pengirim dan penerima juga dikirim **tanpa enkripsi** di header frame Wi-Fi, sehingga penyerang tinggal menyadap MAC yang diizinkan lalu memalsukan (*spoofing*) MAC-nya.

### Solusi Keamanan Enterprise yang Kuat:
1. **IEEE 802.1X + RADIUS (dengan EAP):**
   - Ada 3 peran utama: **Supplicant** (Perangkat Klien) $\leftrightarrow$ **Authenticator** (Access Point) $\leftrightarrow$ **Authentication Server** (**RADIUS** memakai protokol **EAP**).
   - User wajib login dengan username/password atau sertifikat masing-masing sebelum mendapat akses jaringan dan kunci sesi dinamis.
2. **TKIP / WPA (*Wi-Fi Protected Access*):**
   - Dibuat sebagai perbaikan langsung dari kelemahan WEP dengan mengganti kunci enkripsi secara dinamis per paket (*Temporal Key Integrity Protocol*), dan **bisa dijalankan pada hardware Wi-Fi lama melalui update software/firmware tanpa perlu beli perangkat baru**.

---

## 7. Latihan Soal & Pembahasan

1. **Dalam pemasangan beberapa Access Point pada satu lantai kantor agar user bisa roaming (ESS), aturan apa yang harus diterapkan pada SSID dan Channel?**
   - **Jawaban:** Semua AP menggunakan **SSID yang sama** agar user bisa *roaming* otomatis, tetapi **Channel-nya harus dibuat berbeda dan tidak tumpang tindih** (misalnya Channel **1, 6, dan 11** di 2.4 GHz) supaya sinyal antar-AP tidak saling bertabrakan.

2. **Mengapa menyembunyikan SSID dan mengaktifkan MAC Filtering saja tidak cukup mengamankan Wi-Fi kantor?**
   - **Jawaban:** Karena baik **SSID** maupun **alamat MAC** tetap dikirim dalam bentuk *plaintext* (tidak terenkripsi) di frame manajemen Wi-Fi sehingga mudah dilihat dengan aplikasi *wireless sniffer* dan ditiru (*spoofing*).

3. **Dalam arsitektur keamanan Wi-Fi 802.1X, siapa yang bertindak sebagai Supplicant, Authenticator, dan Authentication Server?**
   - **Jawaban:**
     - **Supplicant:** Laptop / HP user (klien Wi-Fi).
     - **Authenticator:** Access Point (AP).
     - **Authentication Server:** Server **RADIUS**.

