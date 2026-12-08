# Routing Protocols (Protokol Routing Dinamis)

> **Inti Konsep:** Protokol routing menentukan bagaimana router-router saling bertukar informasi jaringan dan memilih **jalur terbaik** ke setiap tujuan. Jika jaringan berubah (misal ada kabel putus), routing dinamis otomatis mencari rute baru.

---

## 1. AS, IGP, dan EGP

- **Autonomous System (AS):** Sekumpulan jaringan dan router di bawah satu kendali administrasi (misalnya milik 1 ISP atau 1 perusahaan besar) yang berbagi informasi routing.
- **IGP (*Interior Gateway Protocol*):** Protokol routing yang bekerja **di dalam satu AS** yang sama.
  - Contoh: **RIPv1, RIPv2, IGRP, EIGRP, OSPF, IS-IS**.
- **EGP (*Exterior Gateway Protocol*):** Protokol routing yang menghubungkan **antar AS yang berbeda** (misalnya antar ISP di Internet).
  - Contoh utama saat ini: **BGP (*Border Gateway Protocol*)**.

---

## 2. Administrative Distance (AD) — Memilih Sumber Rute Paling Dipercaya

Jika seorang router mempelajari jalur menuju jaringan yang **sama** dari dua protokol berbeda (misalnya lewat RIP dan EIGRP sekaligus), bagaimana ia memilih?
Jawabannya: menggunakan **Administrative Distance (AD)**, yaitu tingkat kepercayaan sebuah sumber routing dari skala **0 sampai 255**. **Semakin KECIL angkanya, semakin DIPERCAYA (dipilih).**

### Tabel Default Administrative Distance (Wajib Hafal!)

| Sumber Rute | Nilai AD Default | Keterangan |
| :--- | :---: | :--- |
| **Connected Interface** | **0** | Paling dipercaya (terpasang langsung) |
| **Static Route** | **1** | Dikonfigurasi manual oleh admin |
| **External BGP** | *(20)* | *(Catatan umum standar)* |
| **Internal EIGRP** | **90** | Sangat dipercaya untuk IGP dinamis |
| **IGRP** | **100** | Protokol lawas Cisco |
| **OSPF** | **110** | Link-State IGP standar terbuka |
| **RIP (v1 & v2)** | **120** | Distance Vector dasar |
| **External EIGRP** | **170** | Rute EIGRP dari luar AS |
| **Unknown / Unbelievable** | **255** | **Tidak akan pernah dipakai / diabaikan** |

### Urutan Pengambilan Keputusan Router:
1. Cek **AD terkecil** terlebih dahulu.
2. Jika rute berasal dari protokol yang sama (AD sama), pilih rute dengan **Metric terkecil** (misal hop paling sedikit atau bandwidth terbesar).
3. Jika **AD sama DAN Metric juga sama**, router melakukan **Load Balancing** (membagi lalu lintas secara seimbang lewat kedua jalur).

---

## 3. Tiga Kategori Protokol Routing IGP

| Kategori | Cara Kerja | Contoh |
| :--- | :--- | :--- |
| **1. Distance Vector** | Router mengirim **seluruh isi routing table** ke tetangga secara periodik (*"routing by rumor"*). Penentu jalur terbaik umumnya memakai **jumlah hop**. Jika metric seri, pakai *round-robin load balancing*. | **RIPv1**, **RIPv2**, IGRP |
| **2. Link State** | Router tidak sekadar menyalin tabel tetangga, melainkan membangun peta topologi lengkap seluruh jaringan. Menyimpan **3 tabel**: *Neighbor Table*, *Topology Table*, dan *Routing Table*. | **OSPF**, **IS-IS** |
| **3. Hybrid (Enhanced Distance Vector)** | Menggabungkan kesederhanaan Distance Vector dengan kecepatan konvergensi dan keakuratan Link State (hanya mengirim update perubahan). | **EIGRP** |

---

## 4. Perbandingan RIPv1 vs RIPv2

**RIP (*Routing Information Protocol*)** adalah protokol Distance Vector klasik dengan metrik **Hop Count**:
- **Batas maksimal hop:** **15 hop** (hop ke-16 dianggap *unreachable* / tak terjangkau $\rightarrow$ mencegah loop tak berujung).
- **Update periodik:** Setiap **30 detik**.

| Fitur | RIPv1 | RIPv2 |
| :--- | :--- | :--- |
| **Jenis Pengalamatan** | **Classful** (tidak mengirim subnet mask saat update) | **Classless** (mengirim subnet mask bersama update) |
| **Dukungan VLSM / CIDR** | **Tidak mendukung** | **Mendukung penuh** |
| **Cara Kirim Update** | **Broadcast** (`255.255.255.255`) | **Multicast (`224.0.0.9`)** $\rightarrow$ lebih hemat CPU host lain |
| **Autentikasi** | Tidak ada | Mendukung **MD5 Authentication** |
| **Discontiguous Network** | **Gagal** | **Mendukung (Berjalan lancar)** |

---

## 5. VLSM & Discontiguous Networks

### A. VLSM (*Variable Length Subnet Mask*)
- Memungkinkan satu jaringan besar dibagi menjadi subnet-subnet dengan ukuran berbeda sesuai kebutuhan (misal `192.168.10.0/27`, `/28`, `/29`, dan `/30` untuk link point-to-point).
- Protokol routing **Classless** (RIPv2, EIGRP, OSPF) menyertakan informasi **subnet mask** dalam paket update-nya sehingga VLSM berjalan mulus.

### B. Discontiguous Networks (Jaringan Terpisah)
- **Pengertian:** Dua subnet yang berasal dari satu jaringan kelas utama (classful network) yang sama, tetapi dipisahkan oleh jaringan lain di tengahnya.
  - *Contoh dari slide:* `172.16.10.0/24` di kiri dan `172.16.20.0/24` di kanan, tetapi di tengah-tengah antar router memakai jaringan **`10.3.1.0`**.
- **Dampaknya:**
  - **RIPv1 & IGRP (Classful) GAGAL total**, karena keduanya otomatis meringkas kedua subnet menjadi `172.16.0.0` di kedua sisi sehingga router kebingungan mengirim paket.
  - **RIPv2, EIGRP, dan OSPF** mampu menanganinya dengan benar karena memahami subnet mask spesifik (`/24`).

---

## 6. EIGRP (*Enhanced Interior Gateway Routing Protocol*)

EIGRP awalnya dikembangkan Cisco sebagai protokol **Classless Hybrid / Enhanced Distance Vector** yang sangat cepat dan efisien:
- Mendukung **IP dan IPv6**, serta **VLSM/CIDR**.
- Menggunakan protokol transport andal sendiri bernama **RTP (*Reliable Transport Protocol*)**.
- Menggunakan algoritma **DUAL (*Diffusing Update Algorithm*)** agar bebas loop dan konvergensinya nyaris instan saat link putus.
- Menyimpan **3 Tabel Utama**:
  1. **Neighbor Table:** Daftar router tetangga yang terhubung langsung dan menjalankan EIGRP.
  2. **Topology Table:** Berisi semua rute yang dipelajari, termasuk jalur utama (**Successor**) dan jalur cadangan siap pakai (**Feasible Successor**).
  3. **Routing Table:** Hanya berisi rute terbaik (**Successor**) yang dipakai untuk meneruskan paket.

---

## 7. BGP (*Border Gateway Protocol*)

- Merupakan protokol **EGP** standar yang menjadi **tulang punggung routing Internet global**.
- Digunakan untuk menghubungkan **antar AS (Autonomous System)**, misalnya perusahaan/kampus yang berlangganan ke lebih dari satu ISP (*multi-homing*) untuk redundansi.
- Bersifat **heavyweight** (berat) dibanding IGP karena mengelola ratusan ribu rute prefix Internet di seluruh dunia.

---

## 8. Latihan Soal & Pembahasan

1. **Router menerima info rute menuju jaringan `192.168.50.0/24` dari dua protokol sekaligus: OSPF dan EIGRP internal. Jalur mana yang masuk ke Routing Table?**
   - **Jawaban:** **EIGRP internal**, karena nilai Administrative Distance (AD) **EIGRP = 90**, lebih kecil (lebih dipercaya) daripada **OSPF = 110**.

2. **Mengapa jaringan discontiguous (misalnya dua subnet `172.16.10.0/24` dan `172.16.20.0/24` yang dipisahkan oleh `10.3.1.0/24`) tidak bisa memakai RIPv1?**
   - **Jawaban:** Karena **RIPv1 bersifat classful** (tidak mengirim subnet mask dalam update routing). Akibatnya, router di kedua sisi melakukan *auto-summary* menjadi jaringan utama `172.16.0.0`, sehingga router di tengah bingung ke arah mana paket `172.16.x.x` harus dikirim. Solusinya gunakan protokol **classless** seperti **RIPv2, EIGRP, atau OSPF**.

3. **Pada EIGRP, apa perbedaan antara Successor dan Feasible Successor?**
   - **Jawaban:** **Successor** adalah jalur terbaik (utama) yang dimasukkan ke **Routing Table**, sedangkan **Feasible Successor** adalah jalur cadangan bebas loop yang sudah disiapkan di **Topology Table** agar bisa langsung menggantikan jalur utama jika jalur utama putus.

