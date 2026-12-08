# Modul 7: Ethernet Switching

> **Inti Konsep:** Ethernet adalah teknologi LAN paling populer di dunia yang bekerja di Layer 1 dan Layer 2 (IEEE 802.2 LLC & IEEE 802.3 MAC). **Switch** adalah perangkat pintar Layer 2 yang membaca **alamat MAC** pada setiap frame lalu meneruskannya hanya ke port tujuan, bukan menyebarkannya secara membabi buta seperti Hub.

---

## 1. Struktur Ethernet Frame

Pada LAN modern yang memakai **Switch**, koneksi berjalan **Full-Duplex**, sehingga protokol anti-tabrakan **CSMA/CD tidak lagi dibutuhkan**.

Ukuran standar Ethernet Frame adalah **64 hingga 1518 byte** (tidak termasuk Preamble & SFD):

```text
+----------------+----------+----------+--------+--------------------+-------+
| Preamble & SFD | Dest MAC | Src MAC  | Type / |     Data (L3)      |  FCS  |
|    8 Bytes     | 6 Bytes  | 6 Bytes  | Length |  45 - 1500 Bytes   | 4 B   |
| (tidak dihitung|          |          | 2 Bytes| (min 64B frame)    |       |
+----------------+----------+----------+--------+--------------------+-------+
```

### Penjelasan Setiap Field:
1. **Preamble & SFD (7 + 1 = 8 Bytes):** Sinkronisasi detak sinyal antara pengirim dan penerima agar tahu frame segera dimulai.
2. **Destination MAC Address (6 Bytes):** Alamat MAC perangkat penerima berikutnya (bisa Unicast, Multicast, atau Broadcast).
3. **Source MAC Address (6 Bytes):** Alamat MAC pengirim (selalu berupa **Unicast**).
4. **Type / Length (2 Bytes):** Menunjukkan protokol Layer 3 di dalam payload (misal IPv4, IPv6, ARP) atau panjang data.
5. **Data (Payload, 45–1500 Bytes):** Berisi paket Layer 3. Jika data kurang dari batas minimum sehingga total frame $< 64$ byte, ditambahkan **padding** agar mencapai minimal **64 byte**.
6. **FCS (*Frame Check Sequence*, 4 Bytes):** Berisi nilai **CRC** untuk mengecek apakah frame rusak di perjalanan.

### Frame Abnormal (Error / Non-Standar):
- **Runt Frame / Collision Fragment ($< 64\text{ bytes}$):** Frame terlalu pendek (biasanya sisa tabrakan atau kabel bermasalah) $\rightarrow$ **langsung dibuang** oleh penerima/switch.
- **Jumbo Frame / Baby Giant Frame ($> 1500\text{ bytes}$ payload):** Frame berukuran ekstra besar (sering dipakai di jaringan data center/storage khusus).

---

## 2. Alamat MAC (Ethernet MAC Address)

### Karakteristik Dasar
- Panjang **48 bit** = **12 digit heksadesimal** = **6 byte** (sering ditulis `0x73`, `73H`, atau memakai angka nol di depan seperti `0A`).
- Terbagi menjadi dua bagian:
  - **24 bit pertama (6 digit hex awal) = OUI (*Organizationally Unique Identifier*):** Kode unik pabrikan pembuat kartu jaringan yang diberikan oleh **IEEE**.
  - **24 bit terakhir (6 digit hex akhir) = Vendor Assigned:** Nomor seri unik kartu jaringan tersebut dari pabrikannya.

### Bagaimana NIC Memproses Frame?
Saat frame masuk ke kartu jaringan (NIC), NIC memeriksa **Destination MAC** di memori:
- Jika **tidak cocok** dengan MAC miliknya (dan bukan broadcast/multicast yang diikuti) $\rightarrow$ **dibuang** (*drop*) tanpa mengganggu CPU.
- Jika **cocok** $\rightarrow$ diteruskan ke layer di atasnya.

### 3 Jenis Alamat MAC Berdasarkan Tujuan Pengiriman:

| Jenis | Cara Pengiriman | Alamat / Prefix MAC | Catatan Penting |
| :--- | :--- | :--- | :--- |
| **Unicast** | **1-ke-1** (satu pengirim ke satu penerima spesifik) | MAC unik perangkat tujuan (didapat lewat **ARP** untuk IPv4, atau **ND** untuk IPv6) | **Source MAC selalu Unicast.** |
| **Broadcast** | **1-ke-Semua** dalam satu jaringan lokal (subnet) | **`FF-FF-FF-FF-FF-FF`** | Di-**flood** ke semua port switch (kecuali port asal); **TIDAK diteruskan oleh Router**. Pada IPv4, host bits bernilai `1` semua. |
| **Multicast** | **1-ke-Grup** tertentu yang berlangganan | Prefix IPv4: **`01-00-5E`**<br>Prefix IPv6: **`33-33`** | Hanya boleh jadi Destination MAC; di-flood switch kecuali fitur *multicast snooping* aktif. |

---

## 3. Cara Kerja MAC Address Table (CAM Table)

Switch **tidak membaca alamat IP (Layer 3)**. Switch memutuskan pengiriman 100% berdasarkan **MAC Address Table** (disebut juga **CAM Table**). Saat baru menyala, tabel ini **kosong**.

Switch selalu menjalankan **2 langkah utama** pada setiap frame yang masuk:

### Langkah 1: LEARN (Belajar dari Source MAC)
- Switch melihat **Source MAC** frame yang masuk dan mencatat **port masuknya** ke dalam MAC Table.
- Setiap entri diberi timer kadaluarsa (*aging/refresh timer*) default **5 menit**. Jika perangkat berpindah port, switch otomatis memperbarui nomor portnya.

### Langkah 2: FORWARD / FILTER (Meneruskan berdasarkan Destination MAC)
- **Jika Destination MAC SUDAH ADA di tabel (Unicast Hit):** Switch meneruskan frame **hanya ke 1 port tujuan** tersebut $\rightarrow$ disebut **Filter** (port lain tidak terganggu).
- **Jika Destination MAC BELUM ADA di tabel (*Unknown Unicast*), Broadcast (`FF-FF-...`), atau Multicast:** Switch menyebarkan frame ke **semua port aktif KECUALI port asal frame masuk** $\rightarrow$ disebut **Flood**.

> **Contoh Alur Sederhana:**
> PC-A (Port 1) ping ke PC-D (Port 4), tabel masih kosong:
> 1. Frame dari PC-A masuk Port 1 $\rightarrow$ Switch **Learn**: `MAC-A = Port 1`.
> 2. Destination `MAC-D` belum dikenal $\rightarrow$ Switch **Flood** ke Port 2, 3, 4.
> 3. PC-D membalas dari Port 4 $\rightarrow$ Switch **Learn**: `MAC-D = Port 4`.
> 4. Balasan ke `MAC-A` sudah ada di tabel $\rightarrow$ Switch langsung **Forward (Filter)** hanya ke Port 1!

---

## 4. Metode Forwarding, Buffering, & Konfigurasi Port Switch

### A. 2 Metode Forwarding Switch

| Metode | Cara Kerja | Kelebihan & Kekurangan |
| :--- | :--- | :--- |
| **Store-and-Forward** | Switch menampung **seluruh frame** ke buffer, mengecek **FCS/CRC**, lalu baru meneruskan jika valid. | **Wajib untuk QoS** (prioritas trafik seperti VoIP) dan **mencegah frame rusak masuk jaringan** (hemat bandwidth). Sedikit lebih lambat (latency lebih tinggi). |
| **Cut-Through** | Switch langsung meneruskan frame begitu membaca **Destination MAC**, tanpa menunggu frame selesai masuk dan **tanpa cek error**. | **Latency sangat rendah (paling cepat)**, tapi frame rusak ikut diteruskan ke NIC tujuan (baru di-drop di tujuan). |

**2 Varian Cut-Through:**
1. **Fast-Forward:** Langsung meneruskan setelah membaca **6 byte Destination MAC** (latency terendah).
2. **Fragment-Free:** Membaca **64 byte pertama** sebelum meneruskan, agar **collision fragment ($<64$ byte)** bisa tersaring dan dibuang.

### B. Memory Buffering pada Switch
1. **Port-Based Memory:** Setiap port punya antrean memori masing-masing. *Kelemahan:* jika satu port tujuan sedang sibuk/macet, frame lain di antrean bisa ikut tertahan meski port tujuan lainnya sedang kosong (*head-of-line blocking*).
2. **Shared Memory:** Semua port berbagi satu kolam memori bersama yang dialokasikan dinamis sesuai kebutuhan. *Kelebihan:* mendukung **Asymmetric Switching** (port berkecepatan beda, misal server 10 Gbps ke PC 1 Gbps, bisa saling komunikasi mulus karena frame bisa ditampung dulu di memori).

### C. Pengaturan Kecepatan, Duplex, & Auto-MDIX
- **Duplex & Speed:** Bisa diatur manual atau **Autonegotiation** (Gigabit Ethernet ke atas selalu beroperasi **Full-Duplex**).
- **Bahaya Duplex Mismatch:** Jika satu ujung diset **Full-Duplex** dan ujung satunya **Half-Duplex**, akan muncul banyak **collision**, error, dan koneksi menjadi sangat lambat!
- **Auto-MDIX:** Fitur otomatis switch untuk mendeteksi jenis kabel (*straight-through* vs *crossover*) dan menyesuaikan jalur kirim/terimanya secara internal (perintah Cisco IOS: `mdix auto`, aktif default sejak IOS 12.2(18)SE). Tanpa Auto-MDIX, koneksi langsung **Router-ke-PC** biasanya membutuhkan kabel **crossover**.

---

## 5. Latihan Soal & Pembahasan

1. **Saat Switch baru dinyalakan dan menerima frame Broadcast (`FF-FF-FF-FF-FF-FF`) dari PC-1 di port `Fa0/1`, apa saja yang dicatat dan dilakukan oleh Switch?**
   - **Jawaban:**
     - **Learn:** Switch tetap mencatat `Source MAC milik PC-1` berada di port `Fa0/1`.
     - **Flood:** Karena tujuannya Broadcast, frame diteruskan ke **seluruh port aktif lainnya kecuali `Fa0/1`**.

2. **Mengapa Store-and-Forward lebih disarankan dibanding Cut-Through pada jaringan yang memakai telepon VoIP atau konferensi video?**
   - **Jawaban:** Karena **Store-and-Forward** mendukung **QoS (Quality of Service)** untuk memprioritaskan paket suara/video serta mengecek **CRC** terlebih dahulu agar frame rusak tidak membuang-buang bandwidth jaringan.

3. **Sebuah port switch dihubungkan ke PC dengan pengaturan Switch = Full-Duplex dan PC = Half-Duplex. Apa yang terjadi?**
   - **Jawaban:** Terjadi **Duplex Mismatch**, yang menyebabkan *late collisions* dan performa jaringan turun drastis / sangat lambat.

