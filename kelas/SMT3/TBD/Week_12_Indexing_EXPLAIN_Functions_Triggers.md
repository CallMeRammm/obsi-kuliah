# Week 12: Efisiensi — *Indexing*, `EXPLAIN`, *Function*, dan *Trigger*

Bab ini membahas dua pertanyaan besar setelah query kita sudah benar secara logika: **(1) Apakah query tersebut cepat pada data jutaan baris?** (dijawab dengan *Index* dan `EXPLAIN`), dan **(2) Logika bisnis apa yang sebaiknya hidup *di dalam* database?** (dijawab dengan *Function*, *Procedure*, dan *Trigger*).

---

## 12.1 Mengapa Query Lambat & Cara Kerja *B-Tree Index*

### Konsep Inti

PostgreSQL menyimpan tabel sebagai ***heap***: tumpukan baris **tidak terurut** yang dipecah ke dalam halaman-halaman (*pages*) berukuran **8 kB** (contoh: tabel `rental_big` berisi 1,5 juta baris memakan `11.027` halaman / `86 MB`). Tanpa indeks, mencari 75 baris milik `customer_id = 4242` memaksa PostgreSQL melakukan **`Seq Scan`** (membaca seluruh `11.027` halaman dari awal sampai akhir). Pekerjaan tumbuh seiring **ukuran tabel**, bukan ukuran jawaban.

### Penjelasan Sederhana

1. **Indeks = Struktur Pencarian Terurut Terpisah:**
   Bayangkan buku telepon 5.000 halaman yang diurutkan menurut nama:
   - Untuk mencari `"Rahayu"`, kita buka tengah, lompat kiri/kanan, ketemu dalam beberapa langkah.
   - Namun buku telepon tidak berguna untuk mencari *"nomor yang berakhiran 1234"* karena tidak diurutkan berdasarkan akhiran nomor.
   - Begitu pula indeks pada `customer_id`: tabel aslinya tetap tidak terurut, sementara indeks menyimpan **nilai kunci terurut + alamat baris (`page, slot`)**, dan PostgreSQL otomatis memperbaruinya setiap kali ada `INSERT`, `UPDATE`, atau `DELETE`.

2. **B-Tree (Tipe Indeks Bawaan PostgreSQL):**
   - **`CREATE INDEX` tanpa `USING` otomatis membuat B-tree** (tipe lain ada: *hash*, *GIN*, *GiST*, *BRIN*).
   - **Seimbang (*Balanced*):** Setiap daun (*leaf*) berada di kedalaman yang sama. Untuk `1,5 juta` baris, B-tree hanya setinggi **3 level** (`root` → `inner` → `leaves`), sehingga cukup membaca **3 halaman indeks** untuk menemukan alamat baris!
   - **Daun terurut dan saling tertaut:** Mendukung operator **`=`**, **`<`**, **`>`**, **`BETWEEN`**, **`ORDER BY`**, serta pencarian awalan (*prefix*).

3. **Apa yang Otomatis Di-index oleh PostgreSQL?**
   - **`PRIMARY KEY` dan `UNIQUE`** otomatis dibuatkan indeks B-tree (karena begitulah cara DB menegakkan keunikan secara cepat).
   - **`FOREIGN KEY` TIDAK otomatis dibuatkan indeks!** Kolom seperti `rental.customer_id` tidak punya indeks kecuali kamu membuatnya sendiri.

---

## 12.2 Membaca Rencana Eksekusi dengan `EXPLAIN`

### Konsep Inti

*Planner* (*optimizer*) mempertimbangkan beberapa rencana eksekusi lalu memilih rencana dengan estimasi biaya termurah. Kita membaca rencana tersebut menggunakan `EXPLAIN`.

### Penjelasan Sederhana

#### 1. `EXPLAIN` vs `EXPLAIN ANALYZE`

| Perbandingan | `EXPLAIN` | `EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)` |
| :--- | :--- | :--- |
| Apakah query dijalankan? | **Tidak** (hanya perkiraan) | **Ya, benar-benar dijalankan!** |
| Apa yang ditampilkan? | Estimasi `cost` dan `rows` | Estimasi **dan** `actual time`, `rows`, `loops` |
| Opsi berguna | `COSTS OFF` (output ringkas) | `BUFFERS` (jumlah halaman dibaca), `COSTS OFF` |

> **ATURAN WAJIB:** Karena `EXPLAIN ANALYZE` benar-benar mengeksekusi perintah, **selalu bungkus `INSERT`, `UPDATE`, atau `DELETE` di dalam `BEGIN; ... ROLLBACK;`** agar data aslimu tidak benar-benar berubah atau terhapus!

*(Catatan: Untuk menyederhanakan tampilan rencana di sesi latihan agar tidak muncul `Gather / Parallel Seq Scan`, demo mematikan worker paralel dengan `SET max_parallel_workers_per_gather = 0;`).*

#### 2. Cara Membaca Output `EXPLAIN`
- **Baca dari simpul paling dalam (paling menjorok) ke luar:** Simpul anak di bawah menyuplai baris ke simpul induk di atasnya.
- **`cost=0.00..29777.00`:** Satuan sembarang (*arbitrary units*) untuk biaya menuju baris pertama `..` seluruh baris. Pakai untuk membandingkan rencana, **jangan pernah dibaca sebagai detik!**
- **`actual time=0.516..44.163`:** Waktu nyata dalam **milidetik** (per *loop*).
- **`loops`:** Berapa kali simpul tersebut dijalankan.
- **`Rows Removed by Filter`:** Jumlah baris yang telanjur dibaca lalu dibuang—tanda pemborosan kerja (`1.499.925` baris terbuang pada `Seq Scan`).
- **`Buffers: shared hit=... read=...`:** Berapa halaman 8 kB yang diambil dari cache memori (`hit`) atau disk (`read`).

#### 3. Simpul (*Plan Nodes*) yang Paling Sering Dijumpai

| Simpul | Apa yang Dilakukannya? |
| :--- | :--- |
| **`Seq Scan`** | Membaca seluruh halaman tabel satu per satu dan mengecek `Filter` tiap baris |
| **`Index Scan`** | Menelusuri indeks, langsung mengambil tiap baris yang cocok dari tabel (bagus untuk **sedikit baris**) |
| **`Bitmap Index Scan` + `Bitmap Heap Scan`** | Mengumpulkan semua alamat baris dari indeks lebih dulu, lalu membaca tiap halaman tabel yang dibutuhkan **sekali saja** (bagus untuk **jumlah baris menengah**) |
| **`Index Only Scan`** | Semua kolom yang diminta sudah ada di dalam indeks; tabel asli tidak disentuh (`Heap Fetches: 0`, butuh `VACUUM` terbaru) |
| **`Nested Loop`** | Untuk tiap baris luar, cari pasangannya di tabel dalam (bagus jika baris luar sedikit & tabel dalam punya indeks) |
| **`Hash Join`** | Membangun *hash table* dari tabel lebih kecil, lalu menembaknya dengan baris tabel besar (bagus untuk join besar tanpa indeks) |
| **`Merge Join`** | Menggabungkan dua input yang sudah terurut pada *join key* |
| **`Sort`, `Aggregate`, `HashAggregate`, `Limit`** | Menjalankan `ORDER BY`, fungsi agregat/`GROUP BY`, dan `LIMIT` |

#### 4. Estimasi vs Aktual (`ANALYZE`)
Bandingkan `rows=` pada estimasi *planner* dengan `rows=` pada hasil `ANALYZE`. Jika selisihnya sangat jauh (**10 kali lipat atau lebih**), *planner* salah informasi dan bisa memilih jenis scan atau join yang keliru.
- **Penyebab umum:** Statistik tabel belum ada atau usang (misal habis memuat banyak data baru), atau kondisi filter rumit (ekspresi/kolom berkorelasi).
- **Solusi:** Jalankan **`ANALYZE nama_tabel;`** (atau biarkan `autovacuum` berjalan) agar *planner* mengambil sampel statistik kolom terbaru.

---

## 12.3 Kapan Indeks Membantu, Kapan Tidak, dan Biayanya

### Konsep Inti

Membuat indeks bukan sihir yang otomatis mempercepat segalanya. Indeks hanya dipakai jika **selektif**, **cocok dengan urutan kolom/ekspresi di `WHERE`**, dan harus dibayar dengan **ruang disk serta perlambatan operasi tulis**.

### Penjelasan Sederhana

1. **Selektivitas (*Selectivity*):**
   - Jika kondisi `WHERE customer_id > 19900` hanya cocok ~`0,5%` baris, indeks dipakai (`Bitmap Heap Scan`).
   - Jika kondisi `WHERE customer_id > 100` cocok `99,5%` baris, *planner* **mengabaikan indeks dan memilih `Seq Scan`** (bahkan saat dipaksa dengan `SET enable_seqscan = off`, indeks justru lebih lambat: `169 ms` vs `125 ms`) karena hampir semua halaman tabel tetap harus dibaca.
   - Kolom dengan sedikit nilai unik (`active`, `store_id`, `rating`) jarang layak di-index sendirian.

2. ***Composite Index* `(a, b)` — Urutan Kolom Menentukan:**
   Indeks pada `(customer_id, rental_date)` seperti buku telepon yang diurutkan menurut `(Nama Belakang, Nama Depan)`:
   - Membantu query `WHERE customer_id = 4242` (kolom pertama saja) **DAN** `WHERE customer_id = 4242 AND rental_date >= '2025-12-01'`.
   - **TIDAK membantu** `WHERE rental_date = '2025-12-01'` sendirian (`Seq Scan`), karena tanggal tersebar di dalam masing-masing pelanggan!
   - **Aturan urutan:** Letakkan kolom kesamaan (`=`) di paling kiri, baru kolom rentang (`>`, `<`) atau `ORDER BY`.

3. ***Expression Index* (`lower(email)`):**
   Indeks pada `email` **tidak berguna** untuk `WHERE lower(email) = 'siti...'`, karena nilai terurut di indeks adalah huruf asli (`'Siti...'`), bukan huruf kecilnya.
   - **Solusi:** Buat indeks pada ekspresi persisnya: `CREATE INDEX cb_lower_email_idx ON customer_big (lower(email));` (lalu jalankan `ANALYZE`). Fungsi di dalam ekspresi wajib bertipe `IMMUTABLE`.

4. **`LIKE 'abc%'` vs `LIKE '%abc'`:**
   - Awalan `'081234%'` sebenarnya adalah rentang (`'081234' <= phone < '081235'`), sehingga bisa memakai B-tree. **Perhatian:** di database ber-*collation* `C.UTF-8`, B-tree biasa tidak dipakai untuk `LIKE`; buatlah indeks dengan **`text_pattern_ops`**: `ON customer_big (phone text_pattern_ops)`.
   - Pola berawalan `%` (`LIKE '%1234'` atau `'%123%'`) **tidak bisa** dibantu B-tree (butuh indeks lain seperti *trigram*, di luar materi dasar ini).

5. **Indeks pada *Foreign Key* (`ON DELETE` dan Join):**
   Saat kamu menghapus 1 baris `customer` yang tidak punya rental, PostgreSQL tetap harus memeriksa apakah `customer_id` itu dipakai di `rental_big`. Tanpa indeks di `rental_big(customer_id)`, 1 kali `DELETE customer` memicu 1 kali *full scan* `47 ms` pada 1,5 juta baris (kalau hapus 1.000 pelanggan = 47 detik!). Dengan indeks di FK, waktunya turun menjadi `0.15 ms`—dan indeks yang sama juga mempercepat `JOIN`.

6. **Biaya Indeks (Ruang & Penulisan):**
   - **Ruang:** 2 indeks pada `rental_big` (`86 MB`) memakan `45 MB + 32 MB = 77 MB`—hampir menyamai ukuran tabelnya sendiri!
   - **Kecepatan Tulis:** Setiap `INSERT` (dan banyak `UPDATE`) wajib memperbarui seluruh indeks yang ada. Menyisipkan 300.000 baris ke tabel dengan 3 indeks bisa **~7 kali lebih lambat** (`1093 ms` vs `155 ms`).
   - **Praktik baik:** Hapus indeks yang tidak pernah muncul di `EXPLAIN` dan indeks redundan (misal indeks `(a)` tidak perlu jika sudah ada `(a, b)`). Saat memuat data massal (*bulk load*), **muat datanya dulu, baru buat indeks**, lalu jalankan `ANALYZE`.

#### Panduan Cepat Memilih Indeks

| Situasi | Keputusan |
| :--- | :--- |
| Sering `WHERE col = ...` dengan hasil sedikit | B-tree pada `col` |
| Kolom FK sering dipakai join atau parent sering di-delete | B-tree pada kolom FK |
| Filter `a = ... AND b > ...` atau `a = ... ORDER BY b` | *Composite* `(a, b)`, kolom `=` di depan |
| `WHERE lower(col) = ...` | *Expression index* pada `lower(col)` |
| `LIKE 'abc%'` | Indeks dengan `text_pattern_ops` (atau collation `"C"`) |
| Kondisi cocok untuk sebagian besar isi tabel / tabel kecil | Tidak perlu indeks (`Seq Scan` terbaik) |
| Tabel sangat sering di-write, jarang dibaca dengan kondisi itu | Pikir dua kali: tiap indeks memperlambat write |

---

## 12.4 *Function* dan *Procedure*

### Konsep Inti

Menaruh logika di dalam database membuat aturan cukup didefinisikan sekali (dipakai seragam oleh Python, Java, PHP, maupun alat laporan) dan berjalan tepat di sebelah data tanpa mengirim baris bolak-balik lewat jaringan. Namun kekurangannya: logika lebih tersembunyi (sering terlupakan), lebih sulit di-*versioning*/debug dibanding kode aplikasi, dan fungsi yang dipanggil tiap baris bisa memperlambat query.

### Penjelasan Sederhana

1. ***Function* (`CREATE OR REPLACE FUNCTION`):**
   Mengembalikan nilai dan bisa dipanggil di dalam `SELECT` atau `WHERE`. Dapat ditulis dengan `LANGUAGE sql` (satu query SQL biasa) atau `LANGUAGE plpgsql` (punya variabel lokal `DECLARE`, `SELECT ... INTO`, serta percabangan `IF / ELSIF / ELSE`). Badan fungsi diapit tanda `$$ ... $$`.

2. **Label Volatilitas (*Volatility* — Wajib Jujur ke Planner!):**

| Label | Janji ke *Planner* | Contoh |
| :--- | :--- | :--- |
| **`IMMUTABLE`** | Argumen sama → hasil selalu sama selamanya; **tidak membaca tabel** | `lower()` |
| **`STABLE`** | Hasil sama di dalam satu statement; **boleh membaca tabel** | `now()`, `customer_tier()` |
| **`VOLATILE`** *(default)* | Hasil bisa berubah tiap panggilan atau mengubah data | `random()` |

   *Penting:* **Indeks ekspresi hanya menerima fungsi `IMMUTABLE`** (karena nilai hasil hitungan disimpan di indeks). Jangan pernah menipu planner dengan memberi label `IMMUTABLE` pada fungsi yang sebenarnya membaca tabel!

3. ***Procedure* (`CREATE OR REPLACE PROCEDURE`):**
   Tidak memiliki klausa `RETURNS`—bertugas melakukan suatu aksi (seperti `return_rental`). Dipanggil tersendiri menggunakan perintah **`CALL nama_prosedur(...)`**, bukan `SELECT`. Di dalam `plpgsql`, kita bisa memeriksa **`IF NOT FOUND`** untuk mengecek apakah statement `UPDATE`/`DELETE` sebelumnya mengenai baris atau tidak, serta memakai `RAISE NOTICE` untuk mencetak pesan atau `RAISE EXCEPTION` untuk menggagalkan proses.

---

## 12.5 *Trigger* & Validasi Efisiensi

### Konsep Inti

*Trigger* adalah mekanisme yang **menjalankan fungsi secara otomatis** ketika suatu tabel mengalami `INSERT`, `UPDATE`, atau `DELETE`. Pembuatannya selalu terdiri dari 2 langkah: (1) `CREATE FUNCTION ... RETURNS TRIGGER`, lalu (2) `CREATE TRIGGER ... EXECUTE FUNCTION ...`.

### Penjelasan Sederhana

#### 1. Pilihan Komponen *Trigger*
- **Event:** `INSERT`, `UPDATE` (bisa spesifik `UPDATE OF kolom1, kolom2`), atau `DELETE`.
- **Timing:**
  - **`BEFORE`:** Berjalan *sebelum* baris disimpan; bisa memodifikasi nilai `NEW` (misal merapikan huruf besar/kecil & `trim` pada `customer_normalise()`), menolak baris dengan `RAISE EXCEPTION`, atau membatalkan baris diam-diam dengan `RETURN NULL`.
  - **`AFTER`:** Berjalan *setelah* baris jadi; cocok untuk mencatat jejak audit (*audit log*, misal mencatat perubahan `OLD.amount` dan `NEW.amount` beserta `TG_OP` ke tabel `payment_audit`). Nilai pengembaliannya diabaikan (`RETURN NULL;`). Catatan: baris audit ikut terhapus jika transaksi di-`ROLLBACK`.
- **Level:** `FOR EACH ROW` (sekali per baris yang berubah) vs `FOR EACH STATEMENT` (sekali per perintah).
- **Variabel bawaan:** `NEW` (baris baru; bernilai `NULL` saat `DELETE`), `OLD` (baris lama; bernilai `NULL` saat `INSERT`), `TG_OP` (nama operasi).

#### 2. Aturan Lintas-Baris yang Tidak Bisa Pakai `CHECK`
Di Week 9 kita tahu `CHECK` hanya melihat **1 baris**. Aturan seperti **"pelanggan maksimal punya 3 sewa aktif (`return_date IS NULL`)"** harus memakai *trigger* `BEFORE INSERT OR UPDATE OF customer_id, return_date ON rental`:
- Hanya cek jika `NEW.return_date IS NULL`.
- Saat menghitung `count(*)` sewa aktif, kecualikan baris itu sendiri (`AND rental_id <> NEW.rental_id`) agar `UPDATE` tidak salah menghitung dirinya dua kali.
- Jika `v_open >= 3`, lempar `RAISE EXCEPTION ... USING ERRCODE = 'check_violation'` (kode `23514`, sama seperti `CHECK` biasa).
- **Peringatan Konkurensi (Jembatan ke Week 13):** Trigger ini bekerja baik jika hanya ada 1 pengguna, tetapi **masih bisa kebobolan sewa ke-4** bila 2 sesi menyisipkan data di saat bersamaan! (Dibahas tuntas dan diperbaiki di Week 13).

#### 3. Tiga Jebakan Berbahaya pada *Trigger*
1. **Biaya Tersembunyi:** *Row trigger* berjalan sekali per baris. Jika kamu menjalankan `UPDATE` pada 1 juta baris, trigger berjalan 1 juta kali dan menulis 1 juta baris audit! Gunakan `EXPLAIN ANALYZE` untuk melihat waktu yang dihabiskan oleh setiap trigger (`Trigger ...: time=... calls=...`).
2. **Rekursi Tak Terbatas (*Infinite Recursion*):** Sebuah `AFTER UPDATE` trigger pada tabel `loop_demo` yang di dalamnya kembali menjalankan `UPDATE loop_demo` akan memicu dirinya sendiri ratusan kali hingga error `stack depth limit exceeded`. **Solusi:** Ubah nilai langsung pada `NEW` di dalam **`BEFORE`** trigger, bukan menjalankan `UPDATE` lagi.
3. **Logika Tersembunyi:** `INSERT` mendadak gagal atau mengubah angka tanpa terlihat di kode aplikasi. Selalu beri nama jelas dan cek dengan `\d nama_tabel`. Jika aturan cukup ditulis dengan `CHECK`, `UNIQUE`, atau `FK`, **selalu utamakan constraint deklaratif**.

#### 4. Validasi Efisiensi & *Negative Tests*
> **"An index you have never seen in a plan is an index you have not tested."**

- Sama seperti *constraint* di Week 9, buktikan *trigger* bekerja dengan ***negative test***: uji batas (*boundary*, misal sewa ke-3 diterima, ke-4 ditolak `23514`), uji `UPDATE` (`SET return_date = NULL` ditolak), uji kasus yang harus lolos (sewa tertutup selalu diterima), serta uji hasil normalisasi huruf dan log audit.

---

## 12.6 Latihan Soal & Pembahasan

### Soal 1: Membaca Rencana `EXPLAIN` & Memilih Indeks
Tabel `transaksi (trx_id PK, akun_id FK, tgl_trx, nominal)` memiliki 2 juta baris. Kamu menjalankan query berikut:
```sql
SELECT * FROM transaksi
WHERE  akun_id = 105 AND tgl_trx >= '2026-10-01'
ORDER  BY tgl_trx;
```
1. Tanpa indeks tambahan, jenis *scan* apa yang muncul di `EXPLAIN` dan mengapa lambat?
2. Jika tersedia dua pilihan indeks: `(tgl_trx, akun_id)` vs `(akun_id, tgl_trx)`, mana yang jauh lebih optimal? Jelaskan dengan analogi buku telepon!
3. Apa bahayanya jika query diubah menjadi `WHERE EXTRACT(YEAR FROM tgl_trx) = 2026`, meski sudah ada indeks pada `tgl_trx`?

#### Pembahasan Soal 1
1. Akan muncul **`Seq Scan on transaksi`** karena *Foreign Key* `akun_id` tidak di-index otomatis oleh PostgreSQL, sehingga seluruh 2 juta baris (ribuan halaman 8 kB) harus dibaca dan disaring satu per satu.
2. Pilihan paling optimal adalah **`(akun_id, tgl_trx)`**. Alasannya, `akun_id = 105` adalah syarat kesamaan (`=`) yang langsung menyaring ke satu blok kecil milik akun 105, lalu di dalamnya `tgl_trx` sudah terurut sehingga kondisi `>=` dan `ORDER BY tgl_trx` ikut terbantu sekaligus. Sebaliknya, pada `(tgl_trx, akun_id)`, seluruh transaksi berbagai akun sejak 1 Oktober tersebar di banyak tempat sehingga kurang efektif untuk mencari satu `akun_id`.
3. Indeks biasa pada `tgl_trx` **tidak akan dipakai** karena query memfilter hasil fungsi `EXTRACT(YEAR FROM tgl_trx)`, bukan kolom `tgl_trx` itu sendiri. Solusinya adalah menulis ulang kondisi menjadi rentang tanggal asli (`tgl_trx >= '2026-01-01' AND tgl_trx < '2027-01-01'`) atau membuat *expression index*.

---

### Soal 2: *Volatility* dan *Trigger* `BEFORE` vs `AFTER`
1. Seorang mahasiswa membuat fungsi `hitung_diskon(p_customer_id)` yang melakukan `SELECT SUM(amount) FROM payment ...`, lalu menandainya `IMMUTABLE` agar bisa dibuatkan *expression index* pada tabel `customer`. Mengapa hal ini sangat berbahaya?
2. Untuk fitur *"setiap kali nama pelanggan dimasukkan atau diubah, ubah otomatis menjadi huruf kapital dan hapus spasi berlebih di pinggir"*, lebih tepat memakai **`BEFORE`** atau **`AFTER`** trigger? Mengapa?

#### Pembahasan Soal 2
1. Fungsi tersebut membaca isi tabel `payment` yang nilainya bisa berubah sewaktu-waktu saat ada pembayaran baru. Menandainya `IMMUTABLE` **berbohong kepada *planner*** dan berujung pada indeks yang menyimpan hasil hitungan usang/salah, atau planner menganggap hasil fungsi konstan padahal data sudah berubah. Label yang benar untuk fungsi yang membaca tabel adalah **`STABLE`**.
2. Wajib memakai **`BEFORE INSERT OR UPDATE`** trigger! Alasannya, di dalam `BEFORE` trigger kita cukup mengubah `NEW.nama := upper(trim(NEW.nama));` dan mengembalikan `RETURN NEW;` sebelum baris ditulis ke disk. Jika memakai `AFTER` trigger lalu menjalankan perintah `UPDATE` di dalamnya, akan terjadi **rekursi tak terbatas** (*stack depth limit exceeded*) sekaligus boros penulisan ulang.

---

### Soal 3: Keamanan Menjalankan `EXPLAIN ANALYZE` pada `DELETE`
Kamu ingin mengukur waktu eksekusi penghapusan data lama:
`DELETE FROM log_aktivitas WHERE dibuat_sebelum < '2025-01-01';`
Apa kesalahan fatal jika langsung menjalankan `EXPLAIN ANALYZE DELETE FROM ...;` begitu saja, dan bagaimana cara aman melakukannya?

#### Pembahasan Soal 3
- **Kesalahan fatal:** `EXPLAIN ANALYZE` **benar-benar mengeksekusi** perintah SQL tersebut, sehingga seluruh baris `log_aktivitas` sebelum 2025 akan **terhapus permanen** dari database!
- **Cara aman:** Bungkus di dalam transaksi dan akhiri dengan `ROLLBACK`:
  ```sql
  BEGIN;
  EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)
  DELETE FROM log_aktivitas WHERE dibuat_sebelum < '2025-01-01';
  ROLLBACK;
  ```

