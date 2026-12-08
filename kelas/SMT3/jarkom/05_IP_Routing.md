# IP Routing (Layer 3 Packet Forwarding)

> **Inti Konsep:** **IP Routing** adalah proses memindahkan paket data dari satu jaringan (*network*) ke jaringan lain melalui **Router**. Jika Switch mengirim frame di dalam satu jaringan lokal memakai MAC Address, **Router menghubungkan jaringan yang berbeda** memakai **IP Address**.

---

## 1. Routing Protocol vs Routed Protocol (Jangan Tertukar!)

Dua istilah ini sering tertukar saat ujian. Cara mengingatnya mudah:

| Istilah | Fungsi Utama | Contoh | Analogi |
| :--- | :--- | :--- | :--- |
| **Routed Protocol** (*Yang Diantar*) | Protokol yang memberi alamat pada interface/host dan membungkus data user untuk dikirim antar jaringan. | **IPv4**, **IPv6** | **Mobil/Paket** yang berjalan di jalan raya. |
| **Routing Protocol** (*Penunjuk Jalan*) | Protokol yang dipakai sesama router untuk saling bertukar info jaringan dan mengisi/memperbarui **Routing Table**. | **RIP**, **EIGRP**, **OSPF**, BGP | **Peta/GPS** yang memberi tahu jalan tercepat ke tujuan. |

---

## 2. Dasar IP Routing & Sumber Entri Routing Table

### Peran Alamat Logis vs Alamat Fisik
- **Logical Address (IP Address — Layer 3):** Mengarahkan paket melintasi berbagai jaringan dari pengirim awal hingga penerima akhir (**tetap dari awal sampai akhir**).
- **Hardware Address (MAC Address — Layer 2):** Mengantarkan frame di atas kabel fisik lokal dari satu perangkat ke perangkat berikutnya (**berubah di setiap hop router**).

### Bagaimana Router Mengetahui Rute ke Jaringan Tujuan?
1. **Directly Connected (`C`):** Jaringan yang terpasang langsung di interface router tersebut (otomatis masuk routing table begitu interface diberi IP dan statusnya *up*).
2. **Not Directly Connected (Jaringan Jauh):** Router harus diberi tahu lewat salah satu dari dua cara:
   - **Static Routing (`S`):** Admin mengetikkan jalur secara manual satu per satu.
   - **Dynamic Routing (`R` / `D` / `O`):** Router belajar otomatis dari router tetangga menggunakan *routing protocol* (RIP, EIGRP, OSPF).

---

## 3. Cara Membaca Routing Table & Latihan Soal dari Slide

Saat menerima paket IP, router membaca **Destination IP**, lalu mencocokkannya dengan daftar jaringan di **Routing Table** (memilih kecocokan subnet mask yang paling spesifik / *longest prefix match*).

### Contoh 1 (Routing Table Dasar):
```text
C   10.10.10.0/24 is directly connected, FastEthernet0/0
```
- **Pertanyaan:** Jika paket datang menuju IP **`10.10.10.10`**, lewat interface mana paket dikirim?
- **Pembahasan:** Prefix `/24` mencakup alamat `10.10.10.0` sampai `10.10.10.255`. Karena `10.10.10.10` berada di rentang ini, paket keluar melalui **`FastEthernet0/0` (`Fa0/0`)**.

### Contoh 2 (Routing Table dengan VLSM — Perlu Hitung Subnet!):
Misalkan routing table router berisi rute berikut:
```text
10.10.10.16/28  ->  FastEthernet0/0
10.10.10.8/29   ->  FastEthernet0/1
10.10.10.4/30   ->  FastEthernet0/2
10.10.10.0/30   ->  Serial0/0
```
- **Pertanyaan:** Paket datang menuju IP **`10.10.10.14`**. Ke interface mana paket diteruskan?
- **Pembahasan (Cek Blok Ukuran Subnet):**
  - `/28` memiliki ukuran blok $2^{32-28} = 2^4 = 16$: `10.10.10.16/28` mencakup **`16` s.d. `31`**. (Tidak cocok, terlalu besar).
  - `/29` memiliki ukuran blok $2^{32-29} = 2^3 = 8$: `10.10.10.8/29` mencakup **`8` s.d. `15`** (`8` network, `9..14` host, `15` broadcast).
  - `/30` memiliki ukuran blok $2^{32-30} = 2^2 = 4$: `10.10.10.4/30` (`4..7`) dan `10.10.10.0/30` (`0..3`).
- Karena **`10.10.10.14`** jatuh di rentang `8..15` (`10.10.10.8/29`), maka paket dikirim ke **`FastEthernet0/1` (`Fa0/1`)**!

---

## 4. Proses IP Routing Lengkap (36 Langkah `ping` dari Slide)

**Skenario Jaringan:**
- **Host_A** (`172.16.10.2`) ingin melakukan `ping` ke **Host_B** (`172.16.20.2`).
- Di antara keduanya ada router **Lab_A** dengan dua interface:
  - `E0`: `172.16.10.1` (terhubung ke LAN Host_A)
  - `E1`: `172.16.20.1` (terhubung ke LAN Host_B)

Agar mudah dipahami (bukan dihafal kaku), **36 langkah** pada slide dapat diringkas menjadi **4 fase perjalanan**:

### Fase 1: Persiapan & Pengiriman dari Host_A ke Router Lab_A (Langkah 1–8)
1. **ICMP Echo Request** dibuat oleh aplikasi `ping` di Host_A.
2. ICMP diserahkan ke IP untuk dibungkus menjadi **IP Packet**:
   - Source IP = `172.16.10.2`, Destination IP = `172.16.20.2`, Protocol field = **`01h`** (ICMP).
3. Host_A mengecek subnet tujuan: `172.16.20.2` berada di **jaringan berbeda (*remote network*)**, sehingga paket harus dikirim ke **Default Gateway** (`172.16.10.1` = `Lab_A E0`).
4. Host_A mengecek **ARP Cache** (`arp -a`) untuk mencari **MAC Address milik `172.16.10.1`**. (Jika belum ada, Host_A mengirim ARP Request broadcast dulu).
5. Paket dibungkus menjadi **Ethernet Frame** di Layer 2:
   - **Destination MAC:** MAC `Lab_A E0`
   - **Source MAC:** MAC `Host_A`
6. Frame diubah menjadi bit listrik/sinyal dan dikirim melalui kabel ke interface `E0` milik `Lab_A`.

### Fase 2: Router Lab_A Memproses & Meneruskan ke Host_B (Langkah 9–16)
7. `Lab_A` (`E0`) menerima bit, membangun kembali frame, lalu mengecek **CRC/FCS**. Jika valid, header & trailer Layer 2 **dibuang (*de-encapsulate*)** untuk membaca IP Packet di dalamnya.
8. `Lab_A` melihat Destination IP (`172.16.20.2`) dan mencari di **Routing Table**: jaringan `172.16.20.0` terhubung ke interface **`E1`**.
9. Paket dipindahkan ke buffer output interface `E1`.
10. `Lab_A` mengecek tabel **ARP** (`show ip arp`) untuk mencari **MAC Address milik `Host_B` (`172.16.20.2`)**. (Jika belum tahu, `Lab_A` mengirim ARP Request lewat `E1`).
11. `Lab_A` membungkus paket IP tadi ke **Ethernet Frame BARU**:
    - **Destination MAC:** MAC `Host_B`
    - **Source MAC:** MAC `Lab_A E1`
    - *(Perhatikan: Source IP `172.16.10.2` dan Destination IP `172.16.20.2` **TIDAK BERUBAH!**)*
12. Frame dikirim lewat `E1` menuju `Host_B`.

### Fase 3: Host_B Menerima Request & Membuat Reply (Langkah 17–22)
13. `Host_B` menerima frame, cek **CRC**, buang header Layer 2, serahkan ke IP, lalu karena Protocol = `01h`, serahkan ke **ICMP**.
14. `Host_B` melihat bahwa itu adalah **ICMP Echo Request**, lalu membuat paket balasan **ICMP Echo Reply**.
15. IP Packet balasan dibuat dengan IP yang dibalik: Source IP = `172.16.20.2`, Destination IP = `172.16.10.2`.

### Fase 4: Perjalanan Pulang Host_B $\rightarrow$ Lab_A $\rightarrow$ Host_A (Langkah 23–36)
16. Sama persis seperti perjalanan berangkat namun arah terbalik:
    - `Host_B` sadar `172.16.10.2` adalah *remote network* $\rightarrow$ cari MAC **Default Gateway (`Lab_A E1`)** $\rightarrow$ kirim frame ke `Lab_A E1`.
    - `Lab_A` buka frame $\rightarrow$ cek routing table (`172.16.10.0` di `E0`) $\rightarrow$ cari MAC `Host_A` $\rightarrow$ bungkus frame baru (Src MAC=`Lab_A E0`, Dst MAC=`Host_A`) $\rightarrow$ kirim ke `Host_A`.
17. `Host_A` menerima frame, memverifikasi CRC, menyerahkan Echo Reply ke aplikasi `ping`, dan layar menampilkan tanda **`!`** (sukses!).

> **Kesimpulan Emas 36 Langkah:**
> - **IP Address (Layer 3)** = Tetap dari ujung ke ujung (*end-to-end*).
> - **MAC Address (Layer 2)** = Selalu diganti di setiap interface router (*hop-by-hop*).

---

## 5. Latihan Soal & Pembahasan

1. **Pada perintah `ping` dari `Host_A` (`172.16.10.2`) ke `Host_B` (`172.16.20.2`) melewati router `Lab_A`, saat frame baru saja keluar dari interface `Lab_A E1` menuju `Host_B`, tuliskan Source IP, Destination IP, Source MAC, dan Destination MAC-nya!**
   - **Jawaban:**
     - **Source IP:** `172.16.10.2` (IP Host_A, tidak berubah)
     - **Destination IP:** `172.16.20.2` (IP Host_B, tidak berubah)
     - **Source MAC:** MAC milik **`Lab_A E1`**
     - **Destination MAC:** MAC milik **`Host_B`**

2. **Mengapa `Host_A` mencari MAC Address Default Gateway (`172.16.10.1`) di ARP Cache dan bukan MAC Address milik `Host_B`?**
   - **Jawaban:** Karena `Host_B` berada di jaringan/subnet berbeda, sedangkan frame Layer 2 (MAC) hanya bisa melintas di jaringan lokal yang sama. Jadi `Host_A` harus menitipkan paket tersebut ke pintu keluar jaringan lokalnya, yaitu router (Default Gateway).

