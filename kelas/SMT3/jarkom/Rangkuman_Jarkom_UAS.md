# Rangkuman Cepat Jaringan Komputer (UAS Cheat Sheet)

> Lembar ringkas berisi poin-poin paling sering keluar di ujian dari **7 topik inti**: Data Link Layer, Error Detection, Ethernet Switching, VLAN, IP Routing, Routing Protocols, dan Wireless Technology.

---

## 1. Data Link Layer (Layer 2)
- **Tugas utama:** Mengantarkan frame secara fisik antar-tetangga (*NIC-to-NIC*) melalui media kabel/udara dan mendeteksi error (membuang frame rusak).
- **2 Sublayer IEEE 802:**
  - **LLC (802.2):** Berkomunikasi ke Layer 3 (identifikasi protokol seperti IPv4/IPv6).
  - **MAC (802.3 Ethernet / 802.11 WLAN / 802.15 WPAN):** Enkapsulasi frame & kontrol akses media.
- **4 Tugas Router di Layer 2:** Terima frame $\rightarrow$ De-enkapsulasi (buka L2) $\rightarrow$ Re-enkapsulasi ke frame baru $\rightarrow$ Teruskan ke segmen baru.
- **Akses Media:**
  - **Half-Duplex:** Kirim atau terima bergantian (WLAN, Hub lama). Memakai **CSMA/CD** (deteksi tabrakan di kabel bus/hub) atau **CSMA/CA** (hindari tabrakan di Wi-Fi dengan durasi/RTS-CTS).
  - **Full-Duplex:** Kirim & terima bersamaan (Ethernet Switch modern $\rightarrow$ **tanpa CSMA/CD**).
- **Aturan Alamat:** **IP Address (L3)** tetap dari awal sampai akhir; **MAC Address (L2)** selalu berubah setiap melewati router!

---

## 2. Error Detection (Parity, Checksum, CRC, FEC)
- **Single-bit vs Burst Error:** Panjang *burst* ($B$) dihitung dari bit rusak pertama sampai terakhir.
- **FEC vs ARQ:** **FEC** memperbaiki bit langsung di penerima (cocok untuk **wireless** dan **satelit** yang *delay*-nya tinggi); **ARQ** meminta kirim ulang jika CRC gagal.
- **1-D Parity:** *Even* (jumlah bit `1` genap) vs *Odd* (jumlah bit `1` ganjil). Hanya mendeteksi error **ganjil**; error genap (2, 4 bit) lolos!
- **2-D Parity:** Paritas baris + kolom. Bisa mengoreksi error 1-bit, masih gagal pada pola error persegi panjang (4 sudut).
- **Internet Checksum (IP/TCP/UDP):** Menjumlahkan blok 16-bit memakai **ones-complement** (jika ada *carry* di depan, tambahkan lagi ke bit paling kanan), lalu dibalik semua bitnya (`FFFF - jumlah`). Di penerima, jumlah total + checksum harus **`FFFF`**.
- **CRC (Modulo-2 / XOR):** Tambah $(n-k)$ angka `0` di belakang data $D$, bagi dengan $P$ memakai **XOR** (sama=`0`, beda=`1`). Sisa bagi $R$ menjadi **FCS** yang ditempel di akhir frame. Di penerima, frame dibagi $P$: sisa `0` = valid, sisa $\neq 0$ = rusak!

---

## 3. Ethernet Switching & MAC Address
- **Ukuran Ethernet Frame:** **64 – 1518 bytes** (tidak termasuk Preamble & SFD 8 byte).
  - $< 64\text{B}$ = *Runt / Collision fragment* (dibuang). Payload $> 1500\text{B}$ = *Jumbo frame*.
- **MAC Address:** **48 bit** (12 digit hex = 6 byte). **24 bit awal = OUI** (kode vendor dari IEEE), **24 bit akhir = Vendor Assigned**.
  - **Unicast:** 1-ke-1 (Source MAC selalu unicast). Dicari lewat **ARP** (IPv4) / **ND** (IPv6).
  - **Broadcast:** `FF-FF-FF-FF-FF-FF` (di-*flood* switch, dihentikan oleh router).
  - **Multicast:** Prefix IPv4 `01-00-5E`, IPv6 `33-33`.
- **Cara Kerja Switch (MAC/CAM Table — aging timer 5 menit):**
  - **Learn:** Catat **Source MAC + Port masuk**.
  - **Forward / Filter:** Jika **Dest MAC** sudah ada di tabel $\rightarrow$ kirim ke 1 port saja (**Filter**). Jika belum ada / Broadcast / Multicast $\rightarrow$ kirim ke semua port lain kecuali port asal (**Flood**).
- **Forwarding Method:**
  - **Store-and-Forward:** Tampung seluruh frame, cek **CRC**, wajib untuk **QoS**.
  - **Cut-Through:** Tanpa cek CRC (latency rendah) $\rightarrow$ *Fast-Forward* (6B pertama) & *Fragment-Free* (**64B pertama** untuk buang collision fragment).
- **Duplex Mismatch:** Satu ujung Full, ujung lain Half $\rightarrow$ banyak *collision* dan lambat! **Auto-MDIX** (`mdix auto`) otomatis mengenali kabel straight/crossover.

---

## 4. Virtual LAN (VLAN) & Keamanan Switch
- **Switch Biasa:** Memecah **Collision Domain** per port (chip ASIC), tetapi **TIDAK memecah Broadcast Domain**.
- **3 Fungsi Switch:** Address Learning (`show mac address-table`), Forward/Filter, dan Loop Avoidance (**STP**).
  - **STP IEEE 802.1D** (standar lama) & **802.1w** (RSTP cepat). Atur **Core Switch** sebagai **Root Bridge** dengan priority lebih kecil (misal `4096` vs `8192`). Selama konvergensi STP, tidak ada data lewat!
- **VLAN:** Mengelompokkan port switch secara logis untuk **memecah Broadcast Domain di Layer 2**. Komunikasi **antar-VLAN wajib lewat Router (Layer 3)**.
  - **Static VLAN:** Admin pilih port secara manual (paling aman & stabil).
  - **Dynamic VLAN (VMPS):** Otomatis berdasarkan MAC Address di server VMPS.
- **Keamanan & Monitoring:** **Port Security** (batasi MAC per port, cocok untuk jaringan kecil), **IEEE 802.1X** (`Client <-> Switch <-> Auth Server`), dan **Port Mirroring** (salin trafik ke port *Sniffer* tanpa memutus kabel).

---

## 5. IP Routing
- **Routed Protocol:** Pembawa data & alamat (IPv4, IPv6). **Routing Protocol:** Penukar rute antar-router (RIP, EIGRP, OSPF, BGP).
- **Membaca Routing Table:** Cocokkan Destination IP dengan prefix paling spesifik (*longest prefix match*). Cek ukuran blok subnet: `/28` = 16, `/29` = 8, `/30` = 4.
- **Inti 36 Langkah Routing (`ping` lewat router):**
  1. Host cek tujuan: kalau beda subnet $\rightarrow$ kirim frame ke MAC **Default Gateway** (didapat via `arp -a`), tapi **Destination IP tetap milik Host tujuan akhir**.
  2. Router buka frame, cek CRC, lihat Destination IP di routing table, cari MAC tujuan berikutnya (`show ip arp`), lalu **bungkus dengan Frame Layer 2 BARU** (`Src MAC` = port keluar router, `Dst MAC` = host tujuan / next-hop).

---

## 6. Routing Protocols
- **AS, IGP, EGP:** IGP bekerja di dalam 1 AS (RIP, IGRP, EIGRP, OSPF, IS-IS); **BGP** adalah EGP antar-AS (tulang punggung Internet).
- **Administrative Distance (AD — Makin Kecil Makin Dipilih):**
  - Connected = **`0`**, Static = **`1`**, Internal EIGRP = **`90`**, IGRP = **`100`**, OSPF = **`110`**, RIP = **`120`**, External EIGRP = **`170`**, Unknown = **`255`**.
  - Urutan pilih rute: **AD terkecil $\rightarrow$ Metric terkecil $\rightarrow$ Load Balancing**.
- **RIPv1 vs RIPv2:** Keduanya max **15 hop**, update tiap **30 detik**.
  - **RIPv1:** Classful, Broadcast, tidak dukung VLSM/discontiguous, tanpa auth.
  - **RIPv2:** **Classless**, **Multicast `224.0.0.9`**, dukung **VLSM**, dukung **discontiguous networks**, ada **MD5 auth**.
- **EIGRP:** Hybrid / Enhanced Distance Vector (Cisco), protokol transport **RTP**, algoritma **DUAL**, 3 tabel (*Neighbor*, *Topology* [Successor & Feasible Successor], *Routing* [Successor]).

---

## 7. Wireless Technology & Enkripsi
- **3 Pita Unlicensed:** 900 MHz (**ISM**), 2.4 GHz (**ISM**), 5 GHz (**UNII**). Frekuensi lebih tinggi = lebih cepat, tapi jangkauan lebih pendek.
- **Standar 802.11:**
  - **802.11b:** 2.4 GHz, 11 Mbps, DSSS, **3 kanal non-overlapping (`1, 6, 11`)** lebar 22 MHz.
  - **802.11a:** 5 GHz, 54 Mbps, OFDM, **12 kanal non-overlapping**.
  - **802.11g:** 2.4 GHz, 54 Mbps, OFDM, kompatibel mundur ke 11b.
  - **802.11h:** 5 GHz, **DFS & TPC** (hindari radar).
  - **802.11n:** 2.4/5 GHz, 100+ Mbps, **MIMO** (hingga 8 antena).
- **CSMA/CA:** **RTS $\rightarrow$ CTS (isi durasi) $\rightarrow$ Data $\rightarrow$ ACK**.
- **Topologi:** **IBSS** (Ad-Hoc tanpa AP), **BSS** (1 AP, 1 **SSID** maks 32 karakter), **ESS** (banyak AP dengan SSID sama untuk *roaming*).
- **Enkripsi & RSA:**
  - Simetris (1 kunci rahasia: substitusi, mod-10, XOR mod-2) vs Asimetris (Public & Private Key).
  - **RSA:** $n = pq$, $v = (p-1)(q-1)$, $ed \equiv 1 \pmod v$; Enkripsi $c = m^e \bmod n$, Dekripsi $m = c^d \bmod n$.
- **Keamanan Wireless:** Hide SSID, Static WEP, dan MAC Filtering **lemah** (SSID & MAC dikirim terbuka di udara). Solusi kuat: **802.1X + RADIUS (EAP)** dan **TKIP / WPA**.

