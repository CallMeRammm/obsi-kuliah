# Week 13: Transaksi dan Konkurensi di PostgreSQL

Bab ini menjawab dua masalah kritis saat database dipakai oleh banyak pengguna sekaligus: **(1) Bagaimana mencegah data setengah-jadi saat terjadi error atau mati listrik?** (Transaksi & *Recovery*), dan **(2) Mengapa beberapa transaksi yang berjalan bersamaan bisa saling merusak—termasuk celah pada *trigger* Week 12—serta bagaimana cara mengatasinya?** (*Concurrency Control*, *Isolation Levels*, *Locking*, & MVCC).

---

## 13.1 Mengapa Transaksi Diperlukan & Sifat ACID

### Konsep Inti

Satu aksi bisnis sering kali membutuhkan lebih dari satu penulisan ke tabel berbeda. Contoh: mencatat penyewaan film butuh **`INSERT INTO rental`** lalu **`INSERT INTO payment`**. Jika komputer crash atau nominal bayar salah ketik setelah `INSERT` pertama, tercipta **rental tanpa pembayaran**—aturan *"simpan keduanya atau tidak sama sekali"* pun dilanggar.

**Transaksi** adalah sekumpulan operasi baca dan tulis yang diperlakukan oleh DBMS sebagai **satu unit kerja logis**. Sebuah transaksi hanya berakhir dengan salah satu dari dua cara:
- **`COMMIT`:** Seluruh perubahan menjadi permanen dan terlihat oleh sesi lain.
- **`ROLLBACK` (atau kegagalan):** Tidak ada satu pun perubahan yang tersisa.

### Penjelasan Sederhana: ACID dan Bagaimana PostgreSQL Menyediakannya

| Sifat | Makna Sederhana | Cara PostgreSQL Mewujudkannya |
| :--- | :--- | :--- |
| **A — Atomicity** | Semua sukses, atau batal semuanya (*all or nothing*) | `ROLLBACK`; setiap error membatalkan seluruh transaksi |
| **C — Consistency** | Membawa database dari satu keadaan valid ke keadaan valid lain | *Constraint* (Week 9) & *trigger* dicek di tiap write; sisanya logika aplikasi |
| **I — Isolation** | Transaksi bersamaan tidak melihat kerja setengah jadi milik transaksi lain | *Snapshot* MVCC & *row locks* sesuai tingkat isolasi yang dipilih |
| **D — Durability** | Begitu ter-`COMMIT`, data bertahan walau server mati mendadak | *Write-Ahead Log* (WAL) ditulis ke disk sebelum `COMMIT` selesai |

Untuk menjaga hal ini saat ribuan orang mengakses database bersamaan, DBMS menjalankan dua tugas utama: ***concurrency control*** (agar tidak saling mengganggu) dan ***recovery*** (agar crash tidak menyisakan kerja setengah jadi).

---

## 13.2 Menggunakan Transaksi di PostgreSQL

### Konsep Inti

Secara bawaan di `psql`, mode ***autocommit*** aktif: tanpa `BEGIN`, setiap perintah tunggal langsung menjadi transaksinya sendiri dan langsung permanen begitu selesai. Untuk mengelompokkan beberapa perintah menjadi satu unit atomik, kita memakai blok transaksi eksplisit.

### Penjelasan Sederhana

#### 1. Perintah Kontrol Transaksi & Prompt `psql`

| Perintah | Fungsi |
| :--- | :--- |
| `BEGIN` / `START TRANSACTION` | Memulai blok transaksi (bisa diikuti `ISOLATION LEVEL ...`) |
| `COMMIT` | Menyimpan permanen semua perubahan sejak `BEGIN` |
| `ROLLBACK` | Membatalkan semua perubahan sejak `BEGIN` |
| `SAVEPOINT s` | Menandai titik aman sementara di dalam transaksi |
| `ROLLBACK TO SAVEPOINT s` | Membatalkan hanya perubahan setelah titik `s` |
| `RELEASE SAVEPOINT s` | Menghapus tanda *savepoint* yang sudah tidak dipakai |
| `SET TRANSACTION ...` | Mengatur level isolasi (wajib sebagai perintah pertama transaksi) |

Prompt `psql` memberi petunjuk status transaksimu saat ini:
- `w13=#` → di luar transaksi (*idle*)
- `w13=*#` → di dalam transaksi yang aktif (`active`)
- `w13=!#` → di dalam transaksi yang gagal (`failed`)

#### 2. Perilaku Penting Transaksi di PostgreSQL
1. **Satu Error Membatalkan Seluruh Transaksi:**
   Begitu ada satu perintah yang error di dalam `BEGIN ...`, transaksi masuk ke status **`failed` (`=!#`)**. PostgreSQL menolak semua perintah berikutnya (`ERROR: current transaction is aborted, commands ignored until end of transaction block`). Bahkan jika kamu mengetik `COMMIT;`, `psql` tetap menjawab **`ROLLBACK`**! Satu-satunya jalan keluar adalah `ROLLBACK` (atau `ROLLBACK TO SAVEPOINT` yang menghapus status error tadi sehingga transaksi bisa lanjut lagi).
2. **Lima Status Transaksi (Silberschatz Ch. 17):**
   `active` → (perintah terakhir selesai) → `partially committed` → (`COMMIT` masuk WAL) → **`committed`**.
   Jika ada error di `active` atau gagal saat `partially committed` → **`failed`** → (`ROLLBACK`) → **`aborted`** (lalu bisa diulang sebagai transaksi baru).
3. **DDL Bersifat Transaksional di PostgreSQL:**
   Di PostgreSQL, perintah `CREATE TABLE`, `ALTER TABLE`, bahkan `DROP TABLE` di dalam `BEGIN ...` **bisa di-`ROLLBACK`** dengan bersih! (Berbeda dengan beberapa DBMS lain yang otomatis melakukan *commit* sebelum setiap perintah DDL). Ini sangat berguna agar migrasi skema bisa diterapkan semua atau batal semua.
4. **Transaksi di Kode Aplikasi (Python `psycopg 3`):**
   ```python
   with conn.transaction():   # otomatis BEGIN; COMMIT jika normal; ROLLBACK jika exception
       conn.execute("INSERT INTO rental ...")
       conn.execute("INSERT INTO payment ...")
   ```
   **Aturan penting:** Selalu jaga blok transaksi tetap **singkat**—jangan pernah menunggu input pengguna atau melakukan panggilan jaringan lambat di dalamnya, karena *lock* akan tertahan selama blok masih terbuka!

---

## 13.3 Anomali Konkurensi (*Concurrency Anomalies*)

### Konsep Inti

Menjalankan transaksi secara berurutan satu per satu (**serial**) selalu benar tetapi lambat. Menjalankannya saling berselang-seling (**concurrent**) jauh lebih cepat. Suatu jadwal eksekusi (*schedule*) dikatakan ***serializable*** jika hasil akhirnya sama dengan salah satu urutan eksekusi serial. **Anomali** adalah hasil *non-serializable* (tidak masuk akal/salah) yang terlihat oleh pengguna.

### Penjelasan Sederhana: Lima Anomali Konkurensi Utama

*(Dalam penjelasan di bawah, bayangkan Sesi A dan Sesi B berjalan bersamaan pada dua jendela `psql`.)*

1. ***Dirty Read* (Membaca Data Belum Ter-`COMMIT`):**
   - Sesi A mengubah `rental_rate` jadi `0.49` (belum `COMMIT`), Sesi B membacanya, lalu Sesi A melakukan `ROLLBACK`.
   - **Di PostgreSQL: TIDAK PERNAH TERJADI!** Bahkan jika kamu meminta `READ UNCOMMITTED`, PostgreSQL tetap menjalankannya sebagai `READ COMMITTED`, sehingga Sesi B hanya melihat nilai lama yang sudah ter-`COMMIT` (`0.99`) tanpa perlu menunggu A.

2. ***Non-Repeatable Read* (Satu Baris Dibaca 2x, Nilainya Berubah):**
   - Di level bawaan (`READ COMMITTED`), **setiap perintah `SELECT` melihat data terbaru yang sudah di-`COMMIT` sebelum perintah tersebut dimulai**.
   - Jadi jika Sesi A membaca `4.99`, lalu Sesi B menjalankan `UPDATE ... SET rental_rate = 5.99` (dan commit), maka saat Sesi A membaca baris yang sama kedua kalinya di transaksi yang sama, hasilnya berubah jadi `5.99`.

3. ***Phantom Read* (Kondisi Sama Memunculkan Baris Baru):**
   - Sesi A menghitung sewa aktif (`SELECT count(*) ...` → `5`). Lalu Sesi B menyisipkan 1 sewa aktif baru dan commit. Saat Sesi A menghitung lagi dengan syarat `WHERE` yang persis sama, hasilnya jadi `6`! Baris baru tersebut disebut *phantom*. Laporan yang menghitung total lalu mencetak daftarnya bisa bertentangan dengan dirinya sendiri.

4. ***Lost Update* (Pembaruan Saling Menimpa):**
   - Denda `1.00` ditambahkan ke pembayaran awal `0.99` oleh dua petugas bersamaan secara pola *"baca ke aplikasi → hitung → tulis balik"*:
     - A baca `0.99`, B baca `0.99`.
     - A tulis `1.99` (commit). B tulis `1.99` (commit).
     - Hasil akhir: **`1.99`**, padahal seharusnya **`2.99`**! Tambahan dari A hilang ditimpa oleh B.
   - **Perbaikan paling sederhana:** Biarkan SQL melakukan perhitungannya secara atomik dalam satu perintah:
     `UPDATE payment SET amount = amount + 1.00 WHERE payment_id = 40;`
     Karena `UPDATE` mengunci baris, B akan menunggu A selesai `COMMIT`, lalu pada `READ COMMITTED` B otomatis membaca versi terbaru `1.99` dan menjumlahkannya menjadi `2.99`.

5. ***Write Skew* (Cek Benar, Menulis Baris Berbeda, Hasil Salah):**
   - Aturan bisnis: **1 salinan film (`inventory_id = 4`) hanya boleh berada di maksimal 1 sewa aktif**.
   - Sesi A mengecek jumlah sewa aktif salinan 4 → `0` (kosong). Sesi B mengecek hal yang sama → `0` (kosong).
   - Sesi A menyisipkan baris sewa baru untuk Pelanggan 3 dan `COMMIT`. Sesi B menyisipkan baris sewa baru untuk Pelanggan 8 dan `COMMIT`.
   - **Perbedaan dengan *Lost Update*:** Pada *lost update*, keduanya mengubah **baris yang sama**. Pada *write skew*, masing-masing menyisipkan/mengubah **baris yang berbeda**, sehingga tidak ada bentrokan *row lock*! **Bahkan `REPEATABLE READ` TIDAK mencegah *write skew*—hanya `SERIALIZABLE` (atau kunci eksplisit) yang bisa menghentikannya!**

---

## 13.4 *Isolation Levels* di PostgreSQL

### Konsep Inti

*Isolation level* menentukan seberapa ketat DBMS membatasi penyisipan antar-transaksi. Standar SQL memiliki 4 level, tetapi di PostgreSQL secara nyata hanya ada **3 level** (karena `READ UNCOMMITTED` identik dengan `READ COMMITTED`).

### Penjelasan Sederhana

| *Isolation Level* | *Dirty Read* | *Non-Repeatable Read* | *Phantom Read* | Anomali Serialisasi (*Lost Update* & *Write Skew*) |
| :--- | :--- | :--- | :--- | :--- |
| `READ UNCOMMITTED` | Tidak\* | Mungkin | Mungkin | Mungkin |
| **`READ COMMITTED`** *(default)* | Tidak | Mungkin | Mungkin | Mungkin |
| **`REPEATABLE READ`** | Tidak | Tidak | Tidak\* | Mungkin (*Lost update* dicegah, *write skew* masih lolos!) |
| **`SERIALIZABLE`** | Tidak | Tidak | Tidak | **Tidak** |

*(\* Di standar SQL dua hal ini dibolehkan, tetapi di PostgreSQL tidak pernah terjadi berkat arsitektur snapshot-nya).*

#### Cara Kerja Masing-Masing Level di PostgreSQL:
1. **`READ COMMITTED` (Default):** Setiap perintah mengambil *snapshot* baru sebelum dijalankan. Cocok untuk transaksi perintah tunggal atau `SET x = x + 1`.
2. **`REPEATABLE READ`:** Seluruh transaksi bekerja di atas **satu *snapshot* yang diambil pada perintah pertama setelah `BEGIN`** (bukan saat `BEGIN` itu sendiri).
   - Mencegah *non-repeatable read* dan *phantom read*.
   - **Menghentikan *lost update*:** Jika B mencoba meng-`UPDATE` baris yang sudah diubah dan di-`COMMIT` oleh A sejak snapshot B dibuat, PostgreSQL langsung menolak B dengan error **`SQLSTATE 40001`**: `could not serialize access due to concurrent update`.
   - **TIDAK menghentikan *write skew*:** Karena masing-masing menyisipkan baris baru yang berbeda, tidak ada konflik baris yang sama.
3. **`SERIALIZABLE` (*Serializable Snapshot Isolation* / SSI):** Melacak ketergantungan baca/tulis antar-transaksi (*siapa membaca apa yang ditulis pihak lain*). Begitu tidak ada urutan serial yang cocok (*write skew* terdeteksi), satu transaksi dibatalkan dengan **`SQLSTATE 40001`** (`Canceled on identification as a pivot...`).

#### Pola Wajib Aplikasi: *Retry Loop* untuk `40001` & `40P01`
Level isolasi lebih kuat bukan berarti "gratis"—transaksi bisa gagal dan wajib diulang dari awal (**termasuk langkah bacanya!**):
```python
for attempt in range(tries):
    try:
        with conn.transaction():
            # ... baca dan tulis ulang dari awal ...
        return attempt + 1
    except (errors.SerializationFailure, errors.DeadlockDetected):
        continue   # sudah otomatis rollback, ulangi transaksi
```

#### Panduan Memilih *Isolation Level*

| Situasi | Pilihan Tepat |
| :--- | :--- |
| Perintah tunggal; atau ubahan relatif `SET x = x + 1` | `READ COMMITTED` *(default)* |
| Laporan multi-query yang angkanya harus saling konsisten | `REPEATABLE READ` |
| Baca-lalu-ubah baris yang sama berdasar nilai bacaan | `SELECT ... FOR UPDATE`, atau `REPEATABLE READ` + *retry* |
| Aturan lintas beberapa baris ("1 sewa aktif per salinan") | `SERIALIZABLE` + *retry*, atau kunci eksplisit |
| Aturan muat dalam *constraint* (`UNIQUE`, `CHECK`, `FK`) | **Gunakan constraint-nya langsung!** |

*(Catatan Penting: Semua transaksi yang menyentuh aturan yang sama harus memakai teknik pelindung yang sama, bukan hanya sebagian saja).*

---

## 13.5 *Locking* (Kunci Baris), *Deadlock*, `NOWAIT`, & `SKIP LOCKED`

### Konsep Inti

Perintah `UPDATE`, `DELETE`, dan `SELECT ... FOR UPDATE` memasang **row lock** pada baris yang disentuh dan **menahannya hingga transaksi berakhir (`COMMIT` atau `ROLLBACK`)**—mengikuti *strict two-phase locking*.

### Penjelasan Sederhana

1. **Siapa Menunggu Siapa?**
   Jika Sesi A memegang *row lock* pada baris `r`, lalu Sesi B menjalankan:
   - **`SELECT` biasa:** Tidak mengambil lock dan **tidak menunggu**—langsung menjawab versi terakhir yang sudah di-`COMMIT`.
   - **`UPDATE` / `SELECT ... FOR UPDATE` pada `r`:** **Menunggu** sampai A melakukan `COMMIT` atau `ROLLBACK`.
   - **Mengatasi *Lost Update* dengan `SELECT ... FOR UPDATE`:** Di `READ COMMITTED`, jika A membaca dengan `SELECT ... FOR UPDATE` lebih dulu, B yang juga memakai `FOR UPDATE` akan menunggu hingga A `COMMIT`, lalu B menerima nilai terbaru `1.99`—sehingga hasilnya benar `2.99` tanpa perlu *retry*!

2. ***Deadlock* (`SQLSTATE 40P01`):**
   Terjadi saat ada siklus tunggu (*wait-for graph* melingkar):
   - A mengunci `payment_id = 1`, B mengunci `payment_id = 2`.
   - Lalu A ingin mengunci `payment_id = 2` (menunggu B), dan B ingin mengunci `payment_id = 1` (menunggu A).
   - Setelah menunggu selama `deadlock_timeout` (**1 detik**), PostgreSQL mendeteksi siklusnya dan **menggugurkan salah satu transaksi (`40P01`)**, lalu keduanya melakukan `ROLLBACK`.
   - **4 Cara Menghindari *Deadlock*:**
     1. Selalu kunci baris dalam **urutan yang sama** di seluruh kode (misal selalu menurut `payment_id` menaik).
     2. Jaga transaksi tetap **singkat** (sedikit lock, ditahan sebentar).
     3. Kunci semua baris yang akan diubah sekaligus di awal (`SELECT ... FOR UPDATE ... ORDER BY ...`).
     4. Siapkan *retry* di aplikasi untuk `40P01` (sama seperti `40001`).

3. **`NOWAIT` dan `SKIP LOCKED`:**
   - **`FOR UPDATE NOWAIT`:** Jika baris sudah dikunci sesi lain, **jangan menunggu—langsung gagal seketika** (`SQLSTATE 55P03`).
   - **`FOR UPDATE SKIP LOCKED`:** Lewati baris yang sedang terkunci dan **ambil baris bebas berikutnya**. Sangat ideal untuk antrean pekerjaan (*job queue*) atau mengambil salinan film berikutnya yang tersedia!

---

## 13.6 MVCC, WAL *Recovery*, & Perbaikan *Trigger* Week 12

### Konsep Inti

Bagaimana PostgreSQL membuat pembaca tidak pernah diblokir oleh penulis, bagaimana data selamat dari listrik mati, dan bagaimana menutup lubang *race condition* pada *trigger* Week 12?

### Penjelasan Sederhana

#### 1. MVCC (*Multiversion Concurrency Control*)
- Di PostgreSQL, perintah `UPDATE` **tidak menimpa** baris lama di tempatnya, melainkan **menulis versi baris baru** (dapat dilihat dari kolom sistem `ctid` yang berpindah alamat dan `xmin` yang menyimpan ID transaksi pembuatnya).
- Transaksi lain tetap bisa membaca versi lama yang sudah ter-`COMMIT` tanpa menunggu, sementara versi baru hanya terlihat oleh pembuatnya sampai di-`COMMIT`. Jika di-`ROLLBACK`, versi lama tetap utuh.
- **Kesimpulan MVCC:** ***Readers do not block writers, and writers do not block readers***; hanya dua penulis pada baris yang **sama** yang saling menunggu.
- Nantinya, proses **`VACUUM`** membersihkan versi baris mati yang tidak lagi bisa dilihat oleh transaksi mana pun.

#### 2. *Durability* & *Write-Ahead Log* (WAL)
- **Aturan WAL:** Catatan log perubahan wajib sampai ke **WAL di disk** *sebelum* halaman data aslinya ditulis ke file data.
- Saat `COMMIT` dipanggil, PostgreSQL memastikan catatan WAL sudah aman di disk (`synchronous_commit = on`, default) baru mengembalikan sukses. Halaman data di memori baru disalin ke disk secara berkala saat **`checkpoint`**.
- **Saat Crash:** PostgreSQL cukup memutar ulang (*redo*) catatan WAL sejak *checkpoint* terakhir; perubahan dari transaksi yang belum `COMMIT` tetap tidak terlihat.

#### 3. Menjawab Misteri Week 12: Mengapa *Trigger* Kebobolan Sewa ke-4 & Solusinya
- **Masalahnya:** Dua sesi sama-sama menyisipkan sewa untuk Pelanggan 2 (yang sudah punya 2 sewa aktif). Karena *trigger* `rental_check()` hanya menghitung baris yang *sudah ter-COMMIT*, keduanya sama-sama menghitung `2` sewa → keduanya lolos dan pelanggan berakhir dengan **4 sewa aktif**! Ini adalah ***write skew* di dalam *trigger***.
- **Solusi dengan *Lock* pada Baris Induk (`customer`):**
  Tambahkan satu baris pengunci di awal fungsi *trigger* `rental_check()`:
  ```sql
  PERFORM 1 FROM customer WHERE customer_id = NEW.customer_id FOR UPDATE;
  ```
  - Dua transaksi untuk **pelanggan yang sama** kini **mengantre rapi** pada baris `customer` tersebut! Sesi B baru menjalankan hitungannya setelah Sesi A `COMMIT` (dan karena hitungan itu perintah baru di `READ COMMITTED`, Sesi B langsung melihat sewa ke-3 milik A dan menolak sewa ke-4).
  - Transaksi untuk **pelanggan yang berbeda** tetap berjalan paralel tanpa saling menunggu!
  - *(Alternatif lain: jalankan kedua sesi di level `SERIALIZABLE`, sehingga Sesi B akan gagal `40001` saat `COMMIT`).*

#### 8 Aturan Praktis Transaksi
1. Kelompokkan hanya operasi yang memang satu kesatuan ke dalam transaksi; jangan lebih.
2. Jaga transaksi tetap singkat; jangan menunggu input user di dalamnya.
3. Biarkan SQL menghitung perubahan relatif: `SET amount = amount + 1.00`.
4. Pola baca-lalu-tulis? Gunakan `SELECT ... FOR UPDATE`, atau level isolasi lebih tinggi.
5. Pilih *isolation level* secara sadar per transaksi.
6. *Retry* seluruh transaksi dari awal jika mendapat error `40001` atau `40P01`.
7. Kunci baris dalam urutan yang sama di mana-mana.
8. Utamakan *constraint* (`UNIQUE`, `CHECK`, `FK`) jika aturan bisa dinyatakan olehnya.

---

## 13.7 Latihan Soal & Pembahasan

### Soal 1: Memprediksi Hasil Dua Sesi (`READ COMMITTED` vs `REPEATABLE READ`)
Di awal, produk ID 10 memiliki `stok = 5`. Perhatikan urutan langkah dua sesi berikut:
- **Langkah 1 (A):** `BEGIN;` (atau `BEGIN ISOLATION LEVEL ...`) lalu `SELECT stok FROM produk WHERE id = 10;` → melihat `5`.
- **Langkah 2 (B):** `UPDATE produk SET stok = 3 WHERE id = 10;` (autocommit).
- **Langkah 3 (A):** `SELECT stok FROM produk WHERE id = 10;` lalu `COMMIT;`.

Berapa angka yang dilihat Sesi A pada **Langkah 3** jika Sesi A berjalan pada level:
1. `READ COMMITTED`?
2. `REPEATABLE READ`?

#### Pembahasan Soal 1
1. Pada **`READ COMMITTED`**: Sesi A melihat **`3`**. Alasannya, setiap perintah di `READ COMMITTED` mengambil snapshot terbaru yang sudah di-`COMMIT` sebelum perintah tersebut dimulai (dan Langkah 2 oleh B sudah commit sebelum Langkah 3). Inilah contoh *non-repeatable read*.
2. Pada **`REPEATABLE READ`**: Sesi A tetap melihat **`5`**. Alasannya, di `REPEATABLE READ` seluruh transaksi memakai **satu snapshot tunggal** yang diambil saat perintah `SELECT` pertama pada Langkah 1 dijalankan, sehingga perubahan oleh B tidak terlihat sampai A selesai.

---

### Soal 2: Membedakan *Lost Update* vs *Write Skew* & Cara Mengatasinya
Tentukan apakah skenario berikut termasuk *Lost Update* atau *Write Skew*, dan sebutkan solusi yang tepat:
- **Skenario 1:** Dua kasir bersamaan memotong `saldo` dompet milik akun yang sama (`akun_id = 7`) dengan cara membaca `saldo` ke kode Python (`100.000`), mengurangi masing-masing `20.000` di Python, lalu menjalankan `UPDATE dompet SET saldo = 80000 WHERE akun_id = 7;`.
- **Skenario 2:** Aturan rumah sakit mewajibkan *"minimal 1 dokter harus berjaga (on_call = TRUE)"*. Saat ini Dokter Andi dan Dokter Budi sama-sama berjaga (`TRUE`). Keduanya bersamaan membuka transaksi `REPEATABLE READ`, mengecek `SELECT count(*) FROM jadwal WHERE on_call = TRUE;` (keduanya dapat `2`), lalu Andi mengubah barisnya sendiri (`WHERE dokter = 'Andi'`) menjadi `FALSE` dan Budi mengubah barisnya sendiri (`WHERE dokter = 'Budi'`) menjadi `FALSE`.

#### Pembahasan Soal 2
- **Skenario 1 = *Lost Update*** (karena keduanya mengubah **baris yang sama**: `akun_id = 7`).
  - **Solusi:** Gunakan pembaruan atomik langsung di SQL (`UPDATE dompet SET saldo = saldo - 20000 WHERE akun_id = 7;`), atau kunci baris saat membaca dengan `SELECT ... FOR UPDATE`, atau gunakan `REPEATABLE READ` + mekanisme *retry* saat error `40001`.
- **Skenario 2 = *Write Skew*** (karena keduanya membaca kondisi yang sama, lalu mengubah **baris yang berbeda**: baris Andi vs baris Budi). `REPEATABLE READ` tidak bisa mencegahnya!
  - **Solusi:** Gunakan level isolasi **`SERIALIZABLE`** (+ *retry* saat `40001`), sehingga salah satu transaksi akan dibatalkan oleh PostgreSQL karena ketergantungan baca/tulis; atau kunci baris induk bersama (misal `jadwal_shift` hari tersebut) dengan `FOR UPDATE` sebelum mengecek.

---

### Soal 3: Menghindari *Deadlock*
Dalam aplikasi transfer antar-rekening, fungsi `transfer(dari_id, ke_id, jumlah)` menjalankan dua perintah berurutan di satu transaksi:
1. `UPDATE rekening SET saldo = saldo - jumlah WHERE id = dari_id;`
2. `UPDATE rekening SET saldo = saldo + jumlah WHERE id = ke_id;`
Jika di saat bersamaan Pengguna 1 memanggil `transfer(10, 20, 500)` dan Pengguna 2 memanggil `transfer(20, 10, 300)`, apa yang terjadi dan bagaimana cara paling bersih memperbaiki fungsi `transfer` tersebut agar bebas *deadlock*?

#### Pembahasan Soal 3
- **Yang terjadi:** ***Deadlock* (`SQLSTATE 40P01`)**. Transaksi 1 mengunci `id = 10` lalu menunggu `id = 20`, sementara Transaksi 2 mengunci `id = 20` lalu menunggu `id = 10`. Setelah ~1 detik, PostgreSQL membatalkan salah satunya.
- **Cara memperbaiki:** Terapkan aturan **kunci dalam urutan yang selalu sama** (misal urutkan `id` menaik) di awal transaksi sebelum `UPDATE`:
  ```sql
  SELECT id FROM rekening
  WHERE  id IN (dari_id, ke_id)
  ORDER  BY id
  FOR UPDATE;
  ```
  Dengan mengunci `id = 10` lalu `id = 20` secara konsisten di **kedua** transaksi, siapa pun yang berhasil mengunci `10` lebih dulu akan maju mengunci `20` dan menyelesaikan transfernya tanpa pernah berputar saling tunggu.

