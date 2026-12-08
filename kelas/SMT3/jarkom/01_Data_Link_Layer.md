# Pertemuan / Modul 6: Data Link Layer (Layer 2)

> **Inti Konsep:** Kalau Layer 3 (Network / IP) bertugas menentukan alamat tujuan akhir di seluruh jaringan dunia, **Layer 2 (Data Link)** bertugas mengantarkan data **secara fisik dari satu perangkat ke perangkat tetangga langsung** (*node-to-node* / *NIC-to-NIC*) melalui kabel atau sinyal nirkabel.

---

## 1. Tujuan & Peran Data Link Layer

**Analogi Sederhana:**
Bayangkan kamu mengirim surat dari Jakarta ke Surabaya lewat kurir berantai:
- **Layer 3 (IP):** Alamat pengirim (Jakarta) dan penerima akhir (Surabaya) di amplop surat — **tidak berubah** sepanjang jalan.
- **Layer 2 (Data Link):** Tiket perjalanan setiap segmen kurir (Jakarta $\rightarrow$ Bandung, lalu Bandung $\rightarrow$ Semarang, lalu Semarang $\rightarrow$ Surabaya) — **selalu diperbarui** di setiap titik transit (router).

### Fungsi Utama Layer 2:
1. **Menghubungkan Upper Layer ke Media Fisik:** Mengizinkan protokol layer atas (IPv4/IPv6) mengakses media kabel/udara tanpa perlu tahu detail teknis kabelnya.
2. **Enkapsulasi Paket menjadi Frame:** Membungkus *packet* Layer 3 menjadi **Frame** Layer 2.
3. **Media Access Control (MAC):** Mengatur siapa yang boleh mengirim data ke media fisik pada satu waktu agar tidak tabrakan (*collision*).
4. **Error Detection:** Mendeteksi kerusakan bit pada frame saat pengiriman dan **membuang frame yang rusak** (umumnya via FCS/CRC).

### Dua Sublayer Data Link (Standar IEEE 802 LAN/MAN)
Layer 2 dibagi menjadi dua sublapisan agar fleksibel menghadapi berbagai jenis media fisik:

| Sublayer | Nama Panjang | Standar | Tugas Utama |
| :--- | :--- | :--- | :--- |
| **LLC** (Atas) | *Logical Link Control* | **IEEE 802.2** | Berkomunikasi dengan software layer atas (Network Layer). Memberi tahu protokol Layer 3 apa yang ada di dalam frame (misal: IPv4 atau IPv6). |
| **MAC** (Bawah) | *Media Access Control* | **IEEE 802.3** (Ethernet)<br>**IEEE 802.11** (WLAN/Wi-Fi)<br>**IEEE 802.15** (WPAN/Bluetooth) | Enkapsulasi data (memberi header/trailer + alamat MAC) dan mengatur akses langsung ke media fisik. |

### 4 Langkah Kerja Router di Layer 2 (Saat Melintasi Hop)
Setiap kali *packet* melewati sebuah router (dari satu jaringan ke jaringan lain), router melakukan 4 langkah Layer 2:
1. **Menerima frame** dari media fisik jaringan asal.
2. **De-enkapsulasi** frame (membuka bungkus Layer 2) untuk melihat paket Layer 3 (IP).
3. **Re-enkapsulasi** paket Layer 3 tersebut ke dalam **frame baru** (dengan alamat MAC asal & tujuan yang baru, sesuai jenis media berikutnya).
4. **Meneruskan frame baru** ke media fisik menuju segmen/hop berikutnya.

> **Organisasi Pembuat Standar Layer 2:** **IEEE**, **ITU**, **ISO**, dan **ANSI**.

---

## 2. Topologi Jaringan (Physical vs Logical)

| Jenis Topologi | Pengertian | Contoh |
| :--- | :--- | :--- |
| **Physical Topology** | Susunan nyata kabel, perangkat, dan colokan fisik di ruangan/gedung. | Kabel UTP terhubung dari PC ke port switch di rak server. |
| **Logical Topology** | Jalur virtual aliran data antar perangkat (interface, pengalamatan IP, VLAN). | Cara data berpindah dari satu subnet IP ke subnet IP lain meskipun lewat switch yang sama. |

### A. Topologi WAN (Wide Area Network)
1. **Point-to-Point:** Koneksi permanen langsung antara tepat **2 titik** (*node*). Protokolnya paling sederhana (tidak perlu alamat rumit karena tujuannya cuma lawan di ujung sana).
2. **Hub and Spoke:** Satu situs pusat (**Hub**) terhubung ke banyak cabang (**Spoke**) memakai link point-to-point (mirip topologi Star di LAN).
3. **Mesh:** Setiap perangkat terhubung ke **setiap perangkat lain** (*full mesh*) atau sebagian besar (*partial mesh*). Ketersediaan (*high availability*) sangat tinggi, tetapi mahal dan kompleks kabel/konfigurasinya.

### B. Topologi LAN (Local Area Network)
1. **Star & Extended Star (Modern):** Semua perangkat terhubung ke satu perangkat pusat (Switch). **Kelebihan:** mudah dipasang, mudah dicari kerusakannya (*troubleshooting*), dan mudah diperluas (*scalable*).
2. **Bus (Legacy Ethernet):** Semua perangkat menempel pada satu kabel utama (*backbone*) dengan terminator di kedua ujung. Jika kabel putus, seluruh jaringan mati.
3. **Ring (Legacy Token Ring / FDDI):** Setiap perangkat terhubung membentuk cincin tertutup; frame berputar satu arah.

---

## 3. Mode Duplex & Kontrol Akses Media

### Half-Duplex vs Full-Duplex
- **Half-Duplex:** Perangkat hanya bisa **kirim ATAU terima** secara bergantian pada satu waktu (seperti *walkie-talkie*). Dipakai pada **WLAN (Wi-Fi)** dan jaringan kabel lama berbasis **Hub/Bus**.
- **Full-Duplex:** Perangkat bisa **kirim DAN terima secara bersamaan** (seperti telepon). Dipakai pada **Ethernet Switch modern** $\rightarrow$ tidak ada tabrakan data.

### Metode Akses Media (Bagaimana Mengatur Giliran Kirim?)

#### 1. Contention-Based Access (Rebutan Media — Half-Duplex)
Semua perangkat boleh mencoba mengirim kapan saja, tetapi harus punya aturan untuk menghindari atau menangani tabrakan:
- **CSMA/CD (*Carrier Sense Multiple Access with Collision Detection*):**
  - Dipakai pada **Ethernet lama (Hub / kabel Bus)**.
  - Cara kerja: Dengarkan kabel dulu $\rightarrow$ kalau kosong, kirim $\rightarrow$ kalau ada dua perangkat kirim bersamaan terjadi **collision (tabrakan)** $\rightarrow$ keduanya mendeteksi tabrakan, berhenti, menunggu waktu acak (*backoff*), lalu kirim ulang.
- **CSMA/CA (*Carrier Sense Multiple Access with Collision Avoidance*):**
  - Dipakai pada **IEEE 802.11 WLAN (Wi-Fi)** karena perangkat nirkabel sulit mendeteksi tabrakan saat sedang memancarkan sinyal.
  - Cara kerja: Sebelum kirim, perangkat mengirim sinyal izin/reservasi yang menyertakan **durasi waktu pengiriman**, sehingga perangkat lain tahu harus diam menunggu sampai selesai.

#### 2. Controlled Access (Giliran Terjadwal — Deterministik)
- Setiap perangkat mendapat giliran tetap secara bergiliran sehingga **tidak pernah ada collision**, contohnya **Token Ring** dan **ARCNET**.
- Kekurangan: Kurang efisien karena perangkat yang tidak punya data tetap harus menunggu/melewatkan giliran *token*.

---

## 4. Struktur Data Link Frame & Pengalamatan

Setiap frame Layer 2 memiliki **3 bagian utama**:

```text
+-----------------------------------+-------------------+-------------------------+
|              HEADER               |       DATA        |         TRAILER         |
+--------+------------+------+------+-------------------+-----------------+-------+
| Frame  | Addressing | Type | Ctrl |  Layer 3 Packet   | Error Detection | Frame |
| Start  | (Src/Dst)  |      |      | (IPv4 / IPv6 dll) |   (FCS / CRC)   | Stop  |
+--------+------------+------+------+-------------------+-----------------+-------+
```

1. **Header:**
   - *Frame Start:* Penanda awal frame agar penerima sinkron.
   - *Addressing:* Alamat fisik (MAC) pengirim dan penerima di segmen lokal.
   - *Type:* Identifikasi protokol Layer 3 di dalam payload (tugas sublayer LLC).
   - *Control:* Mengatur aliran data (*flow control*) atau QoS.
2. **Data (Payload):** Paket Layer 3 utuh (misal paket IPv4/IPv6).
3. **Trailer:**
   - *Error Detection (FCS):* Mengecek apakah frame rusak selama di perjalanan.
   - *Frame Stop:* Penanda akhir frame.

### Kunci Pengalamatan Layer 2 vs Layer 3
- **Alamat Layer 2 (MAC Address)** hanya berlaku untuk pengiriman di **segmen jaringan lokal yang sama**.
- Setiap melewati **router**, frame lama dibuang dan diganti frame baru dengan **MAC Source & MAC Destination yang baru**.
- Sebaliknya, **IP Source & IP Destination (Layer 3)** tetap **sama dari pengirim awal hingga tujuan akhir**.

### Contoh Protokol Frame Layer 2
- **LAN:** Ethernet (IEEE 802.3), Wireless LAN (IEEE 802.11).
- **WAN:** **PPP** (*Point-to-Point Protocol*), **HDLC** (*High-Level Data Link Control*), **Frame-Relay**.

---

## 5. Latihan Soal & Pembahasan

1. **Mengapa router harus mengganti Header dan Trailer Layer 2 setiap kali meneruskan paket?**
   - **Jawaban:** Karena alamat Layer 2 (MAC) hanya dipahami di jaringan lokal tempat perangkat berada, dan media fisik di sisi sebelah router bisa berbeda jenisnya (misalnya dari Ethernet LAN masuk ke kabel WAN PPP/HDLC). Oleh karena itu, router melepas frame lama dan membungkus paket IP ke frame baru yang sesuai dengan hop berikutnya.

2. **Apa perbedaan mendasar CSMA/CD dan CSMA/CA?**
   - **Jawaban:** **CSMA/CD** mendeteksi tabrakan (*detection*) setelah terjadi lalu menunggu acak untuk kirim ulang (dipakai Ethernet Hub lama). **CSMA/CA** mencegah tabrakan (*avoidance*) sebelum terjadi dengan mengumumkan durasi pengiriman terlebih dahulu (dipakai Wi-Fi/WLAN 802.11).

3. **Sebuah switch modern terhubung ke PC secara Full-Duplex. Apakah CSMA/CD masih aktif dipakai?**
   - **Jawaban:** **Tidak perlu.** Pada koneksi *full-duplex*, jalur kirim dan jalur terima terpisah sehingga tidak mungkin terjadi tabrakan (*collision*) antar frame.

