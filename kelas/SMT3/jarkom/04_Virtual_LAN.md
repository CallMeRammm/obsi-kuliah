# Virtual LAN (VLAN) & Layer 2 Switching

> **Inti Konsep:** Switch biasa memang mampu membagi *collision domain* di setiap port, tetapi **tidak membagi *broadcast domain***. Jika jaringan terlalu besar, lalu lintas *broadcast* dari semua komputer akan membanjiri seluruh switch. **VLAN** hadir sebagai solusi untuk memecah satu switch fisik menjadi beberapa jaringan logis yang terpisah!

---

## 1. Masalah Jaringan Sebelum Switching & Keterbatasan Switch Biasa

### A. Era Sebelum Layer 2 Switching (*Collapsed Backbone*)
- Dulu jaringan kantor memakai **Hub** (yang meneruskan sinyal ke semua port) digabung dengan **Router** dan **Token Ring**.
- Masalahnya: semakin banyak user, kemacetan (*congestion*) makin parah karena semua user di hub saling berebut jalur (*collision domain* raksasa).

### B. Keunggulan Layer 2 Switch (ASIC)
Switch modern bekerja menggunakan chip khusus bernama **ASIC** (*Application-Specific Integrated Circuit*), yaitu hardware yang dirancang khusus untuk meneruskan frame:
- Kecepatan **wire speed** (secepat kabel), **latency sangat rendah**, biaya per port murah.
- **Setiap port switch menjadi *collision domain* terpisah** (tidak ada lagi tabrakan antar-port).

### C. Keterbatasan Switch Tanpa VLAN
Meskipun collision sudah hilang, **Switch tetap memiliki kelemahan besar:**
1. **Tidak memecah *Broadcast Domain*:** Secara default, 1 switch (bahkan beberapa switch yang disambung kabel) membentuk **1 *broadcast domain* besar**. Semua pesan *broadcast* (seperti ARP) dikirim ke **semua port di semua switch**.
2. **Konvergensi STP Lambat:** Jika jaringan Layer 2 terlalu luas dan padat, protokol pencegah loop (**STP**) butuh waktu lama untuk memulihkan jalur saat ada kabel putus.

---

## 2. Tiga Fungsi Utama Switch & Spanning Tree Protocol (STP)

Switch menjalankan **3 fungsi utama**:
1. **Address Learning:** Mempelajari Source MAC tiap perangkat dan menyimpannya di MAC Table (cek di Cisco IOS dengan perintah `show mac address-table`).
2. **Forward / Filter Decision:** Meneruskan frame hanya ke port tujuan jika MAC tujuan ada di tabel, atau *flood* jika belum dikenal/broadcast.
3. **Loop Avoidance (Pencegahan Loop) dengan STP:**
   - **Mengapa butuh STP?** Jika dua switch dihubungkan dengan 2 kabel cadangan (redundan), pesan *broadcast* akan berputar terus-menerus tanpa henti (*broadcast storm*), menghabiskan CPU switch dan melumpuhkan jaringan.
   - **Solusi STP (IEEE 802.1D):** Secara otomatis memblokir salah satu jalur redundan sehingga topologi logis menjadi bebas loop (jalur cadangan baru dibuka kalau jalur utama putus).
   - **Standar STP:**
     - **IEEE 802.1D:** Standar STP klasik.
     - **DEC STP:** Versi lama dari DEC (*incompatible* / tidak cocok dengan IEEE 802.1D).
     - **IEEE 802.1w (RSTP):** Versi lebih baru yang konvergensinya jauh lebih cepat.
   - **Convergence (Konvergensi) STP:** Kondisi ketika semua port switch sudah selesai berhitung dan berada di status final (*Forwarding* atau *Blocking*). **Selama proses konvergensi berlangsung, tidak ada data user yang diteruskan!**
   - **Tip Desain STP:** Selalu atur **Core Switch** (switch inti) sebagai **Root Bridge** dengan memberi nilai prioritas lebih kecil (misalnya priority `4096` di Core, sedangkan switch akses `8192`).

---

## 3. Apa Itu VLAN & Mengapa Penting?

**VLAN (*Virtual Local Area Network*)** adalah pengelompokan logis user dan sumber daya jaringan berdasarkan **port switch yang ditentukan secara administratif**.

### Masalah Nyata yang Diselesaikan VLAN
1. **Memecah *Broadcast Domain* di Layer 2:** Broadcast dari VLAN 2 (misal Marketing) **tidak akan masuk** ke VLAN 7 (misal Sales), walaupun keduanya mencolok di **switch fisik yang sama**!
2. **Mengatasi Keterbatasan Port Fisik (Masalah Hub Penuh):**
   - Dulu: jika port hub tim Sales penuh, lalu ingin menambah karyawan Sales baru yang duduk di sebelah ruang Marketing, tidak bisa langsung colok ke hub Marketing karena beda jaringan/subnet.
   - Dengan VLAN: cukup colok ke port kosong di switch terdekat, lalu admin tinggal memasukkan port tersebut ke **VLAN Sales**.
3. **Keamanan & Fleksibilitas:** User dikelompokkan berdasarkan fungsi/departemen (bukan lokasi meja), sehingga lebih aman dan mudah dipindahkan.

### Contoh Pembagian VLAN & Kebutuhan Router (Inter-VLAN Routing)
Misalkan dalam satu jaringan kantor dibagi menjadi beberapa VLAN dengan subnet IP masing-masing:
- **VLAN 2 (Marketing):** `172.16.20.0/24`
- **VLAN 7 (Sales):** `172.16.70.0/24`

> **Aturan Penting:** Perangkat di VLAN berbeda **TIDAK BISA** saling berkomunikasi langsung melalui Layer 2 saja (karena terisolasi dalam broadcast domain dan subnet berbeda). Komunikasi **antar-VLAN (*Inter-VLAN Communication*) WAJIB melewati Router (Layer 3)** atau Layer 3 Switch!

---

## 4. Jenis Keanggotaan VLAN (*VLAN Memberships*)

| Jenis VLAN | Cara Penentuan | Kelebihan & Kekurangan |
| :--- | :--- | :--- |
| **Static VLAN** (*Port-Based*) | Admin secara manual menetapkan setiap port switch masuk ke VLAN tertentu. | **Paling aman dan paling umum dipakai**. Admin mengontrol penuh perpindahan user. Kekurangan: jika user pindah colokan port, port tujuan harus disetel ulang (dan IP perangkat harus sesuai dengan subnet VLAN tersebut). |
| **Dynamic VLAN** (*VMPS*) | Switch memeriksa MAC Address PC yang mencolok ke **database VMPS** (*VLAN Membership Policy Server*), lalu otomatis memasukkan port ke VLAN milik MAC tersebut. | Memudahkan jika user sering berpindah tempat duduk, tetapi butuh konfigurasi server VMPS tambahan dan keamanan MAC lebih lemah dibanding Static VLAN. |

---

## 5. Keamanan & Pemantauan Switch (*Switch Security & Monitoring*)

### 1. Port Security
- Membatasi akses port switch agar hanya menerima **MAC address tertentu** (dikonfigurasi manual/statik atau dibatasi jumlah maksimalnya).
- **Cocok untuk:** Jaringan dengan jumlah switch yang masih sedikit (karena kalau switch sangat banyak, mengelola ribuan MAC address satu per satu sangat merepotkan).

### 2. Autentikasi IEEE 802.1X
- Solusi keamanan skala besar berbasis user/perangkat sebelum boleh mengakses jaringan:
  - Melibatkan 3 pihak: **Client (Supplicant)** $\leftrightarrow$ **Switch (Authenticator)** $\leftrightarrow$ **Authentication Server (RADIUS)**.
  - Port switch diblokir sampai user/PC berhasil login dan diverifikasi oleh Authentication Server.

### 3. Port Mirroring (SPAN)
- Fitur untuk menyalin (*mirror*) seluruh lalu lintas frame dari satu atau beberapa port (atau satu VLAN) ke satu port khusus yang terhubung ke perangkat penganalisis trafik (**Sniffer / IDS**).
- **Manfaat besar:** Admin bisa memantau trafik jaringan **tanpa perlu memutus kabel** atau menyelipkan *hub* sementara di tengah jaringan.

---

## 6. Latihan Soal & Pembahasan

1. **Mengapa menambahkan VLAN tetap membutuhkan Router jika departemen Sales dan Marketing harus saling bertukar file?**
   - **Jawaban:** Karena setiap VLAN membentuk *broadcast domain* dan *subnet IP* sendiri yang terpisah di Layer 2. Untuk menyeberangkan paket antar-subnet/antar-VLAN, dibutuhkan proses routing di **Layer 3 (Router)**.

2. **Dalam desain STP, Core Switch diberi priority `4096` sementara switch akses dibiarkan `8192`. Apa tujuannya?**
   - **Jawaban:** Agar **Core Switch terpilih menjadi Root Bridge** (karena nilai prioritas yang lebih **kecil** menang dalam pemilihan Root Bridge), sehingga jalur lalu lintas utama terpusat rapi melewati switch inti yang paling kuat.

3. **Apa fungsi Port Mirroring di switch?**
   - **Jawaban:** Menyalin seluruh frame yang lewat di port target menuju port pemantau (*Sniffer*) untuk analisis atau troubleshooting, tanpa mengganggu koneksi aktif dan tanpa memasang hub tambahan.

