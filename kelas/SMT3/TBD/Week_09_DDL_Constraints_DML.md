# Week 9: Dari Desain ke Database — DDL, Integrity Constraints, dan DML

Bab ini menjembatani desain konseptual (diagram ER/EER di atas kertas) ke implementasi nyata di dalam **PostgreSQL**. Setiap aturan bisnis yang sebelumnya digambar di ERD (kardinalitas, partisipasi, *key*) kini diterjemahkan menjadi aturan yang **dicek paksa oleh DBMS** agar bug di aplikasi tidak bisa merusak data.

---

## 9.1 Posisi Minggu Ini & Peta Bahasa SQL

### Konsep Inti

Setelah melewati fase *Requirements*, *Conceptual (ER/EER)*, *Logical (Relations)*, dan *Schema Refinement* (Pertemuan 1–7), kita masuk ke tahap **Implementation (SQL DDL)** menggunakan contoh skema **`sakila-lite`** (versi ringkas dari database Sakila dengan 8 tabel inti: `language`, `film`, `film_actor`, `actor`, `inventory`, `rental`, `customer`, `payment`).

### Penjelasan Sederhana

SQL sebenarnya terdiri dari **5 sub-bahasa** sesuai fungsinya:

| Bagian | Kepanjangan | Perintah Utama | Kegunaan |
| :--- | :--- | :--- | :--- |
| **DDL** | *Data Definition Language* | `CREATE`, `ALTER`, `DROP` | Mendefinisikan struktur tabel dan *constraint* |
| **DML** | *Data Manipulation Language* | `INSERT`, `UPDATE`, `DELETE` | Menambah, mengubah, dan menghapus baris data |
| **DQL** | *Data Query Language* | `SELECT` | Membaca dan mengambil data (Week 10–11) |
| **TCL** | *Transaction Control Language* | `BEGIN`, `COMMIT`, `ROLLBACK` | Mengelompokkan perubahan agar atomik (Week 13) |
| **DCL** | *Data Control Language* | `GRANT`, `REVOKE` | Mengatur hak akses pengguna (Week 14) |

**Pengingat Cepat `SELECT`:**
Urutan logis pengeksekusian query `SELECT` adalah **`FROM` → `WHERE` → `SELECT` → `ORDER BY`**. Nanti saat menggunakan `UPDATE` dan `DELETE`, klausa `WHERE`-nya bekerja persis sama—uji dulu kondisi `WHERE` menggunakan `SELECT` sebelum mengubah data sungguhan!

**Perbedaan `sakila-lite` dengan Sakila penuh:**
- Tabel `store`, `staff`, dan `address` disederhanakan/dihapus di Week 9 (sebagian ditambah lagi di Week 10).
- Kolom `rating` memakai `CHECK` (bukan tipe `ENUM`) untuk latihan *constraint*.
- Primary key memakai standar SQL **`GENERATED ALWAYS AS IDENTITY`** (bukan `SERIAL`).
- Kolom `last_update` dihilangkan agar skema mudah dibaca.

---

## 9.2 Memetakan EER (*Supertype/Subtype* & *Weak Entity*) ke Tabel

### Konsep Inti

Dalam *Enhanced ER* (EER), **supertype** menyimpan atribut umum yang dimiliki semua anggota (misalnya `content`: `content_id`, `title`, `release_year`), sedangkan **subtype** menambah atribut khusus (misalnya `movie` punya `runtime_min`; `series` punya `total_seasons`). Sebelum mengubahnya menjadi tabel SQL, jawab dua pertanyaan wajib:
1. **Disjoint atau Overlapping?** Apakah satu entitas hanya boleh masuk **satu** *subtype* (*disjoint*, misal film atau serial, tidak keduanya) atau boleh **lebih dari satu** (*overlapping*, misal seseorang bisa jadi mahasiswa sekaligus pegawai)?
2. **Total atau Partial?** Apakah setiap anggota *supertype* **wajib** masuk ke salah satu *subtype* (*total*, dilambangkan garis ganda) atau boleh tidak masuk *subtype* mana pun (*partial*)?

### Penjelasan Sederhana: Tiga Cara Memetakan Hierarki

Untuk contoh yang sama (`content` bersifat *disjoint* dan *total*, dengan *subtype* `movie` dan `series`), ada **3 opsi desain tabel**:

#### Opsi A: Satu Tabel per Entitas (*Table per Entity*)
Membuat 3 tabel (`content`, `movie`, `series`). Kunci utama (*PK*) di tabel *subtype* **sekaligus menjadi *FK*** yang merujuk ke *supertype*.

```sql
CREATE TABLE content (
    content_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title        VARCHAR(255) NOT NULL,
    release_year SMALLINT
);

CREATE TABLE movie (
    content_id   INTEGER PRIMARY KEY REFERENCES content (content_id) ON DELETE CASCADE,
    runtime_min  SMALLINT NOT NULL CHECK (runtime_min > 0)
);
```

- **Trik agar *Disjoint* benar-benar dipaksa oleh DB:** Versi polos di atas masih membolehkan `content_id = 1` masuk ke `movie` sekaligus `series`. Solusinya, tambahkan kolom diskriminator `content_type` (`'M'`/`'S'`) beserta `UNIQUE (content_id, content_type)` di tabel `content`, lalu buat **composite FK** `(content_id, content_type)` dari `movie` (dengan `CHECK (content_type = 'M')`) dan `series` (`'S'`). Dengan begitu, ID milik serial akan ditolak jika coba dimasukkan ke `movie`.

#### Opsi B: Hanya Tabel *Subtype* (*Subtypes Only*)
Tidak ada tabel `content`; kolom `title` dan `release_year` disalin langsung ke tabel `movie` dan `series`.
- **Syarat wajib:** Hierarki harus **total** (kalau *partial*, data yang bukan movie/series tidak punya rumah).
- **Kelemahan:** *Disjointness* tidak dijaga (ID bisa kembar di dua tabel), dan tabel lain (misalnya `watch_history`) **tidak bisa membuat FK ke "sembarang konten"** karena harus memilih satu tabel induk.

#### Opsi C: Satu Tabel Gabungan (*Single Table*)
Semua kolom digabung ke satu tabel `content` ditambah kolom diskriminator `content_type`, dan kolom milik *subtype* lain dibiarkan `NULL` menggunakan `CHECK`:

```sql
CREATE TABLE content (
    content_id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title         VARCHAR(255) NOT NULL,
    content_type  CHAR(1) NOT NULL CHECK (content_type IN ('M', 'S')),
    runtime_min   SMALLINT,
    total_seasons SMALLINT,
    CHECK ( (content_type = 'M' AND runtime_min IS NOT NULL AND total_seasons IS NULL)
         OR (content_type = 'S' AND total_seasons IS NOT NULL AND runtime_min IS NULL) )
);
```

#### Perbandingan Ketiga Opsi

| Aspek | A: Tabel per Entitas | B: *Subtypes Only* | C: Satu Tabel |
| :--- | :--- | :--- | :--- |
| Kolom menganggur (`NULL`) | Tidak ada | Tidak ada | Banyak |
| Jumlah *join* untuk baca 1 item | 1 *join* | 0 *join* | 0 *join* |
| Bisa punya FK ke "sembarang konten"? | **Ya** | **Tidak** | **Ya** |
| *Disjoint* bisa dipaksa DB? | Ya (dengan *composite FK*) | Tidak | Ya (dengan `CHECK`) |
| *Total* bisa dipaksa DB? | Tidak (perlu *trigger*/app) | Ya (secara struktur) | Ya (dengan `CHECK`) |
| Cocok untuk *Overlapping*? | **Ya** | Merepotkan | Tidak (1 tipe per baris) |
| **Kapan paling ideal?** | Banyak kolom khusus *subtype* | Total, *disjoint*, tidak direferensikan FK | Sedikit kolom khusus *subtype* |

#### Memetakan *Weak Entity*
*Weak entity* (misalnya `episode` yang bergantung pada `series`) tidak bisa berdiri sendiri—*"Episode 3"* tidak bermakna tanpa tahu serialnya. Karena itu, **kunci induk ikut menjadi bagian dari *composite PK***, disertai `ON DELETE CASCADE` (jika serial dihapus, episodenya ikut hilang):

```sql
CREATE TABLE episode (
    series_id  INTEGER REFERENCES series (content_id) ON DELETE CASCADE,
    season_no  SMALLINT CHECK (season_no > 0),
    episode_no SMALLINT CHECK (episode_no > 0),
    title      VARCHAR(255) NOT NULL,
    PRIMARY KEY (series_id, season_no, episode_no)
);
```

---

## 9.3 DDL: Mendefinisikan & Mengubah Tabel

### Konsep Inti

DDL mengatur bentuk fisik tabel, tipe data kolom (yang sebenarnya merupakan **lapisan *constraint* pertama**), aturan relasi antar-tabel, serta perubahan struktur skema setelah aplikasi berjalan.

### Penjelasan Sederhana

#### 1. Anatomi `CREATE TABLE`
Setiap baris kolom berisi: **`nama_kolom` `tipe_data` `column_constraints`**. Aturan yang melibatkan lebih dari satu kolom diletakkan di bagian bawah sebagai **`table constraints`** (contoh: `CONSTRAINT rental_dates_ck CHECK (return_date IS NULL OR return_date >= rental_date)`).

#### 2. Tipe Data Penting di PostgreSQL

| Jenis Data | Tipe PostgreSQL | Catatan Penting |
| :--- | :--- | :--- |
| Bilangan bulat | `SMALLINT`, `INTEGER`, `BIGINT` | 2, 4, dan 8 byte (untuk jumlah, tahun, ID) |
| Desimal presisi pasti | `NUMERIC(p, s)` | Wajib untuk **uang**! `NUMERIC(5,2)` menampung maks `999.99`. **Jangan pernah pakai `REAL`/`FLOAT` untuk uang** karena representasi biner membuat `0.1 + 0.2 ≠ 0.3` |
| Teks | `VARCHAR(n)`, `TEXT` | `VARCHAR(n)` membatasi panjang; pakai `TEXT` jika tidak ada batas alami |
| Tanggal & Waktu | `DATE`, `TIMESTAMP`, `TIMESTAMPTZ` | Gunakan `TIMESTAMPTZ` jika pengguna berada di zona waktu berbeda |
| Logika | `BOOLEAN` | Nilai `TRUE` / `FALSE` (contoh kolom `active`) |
| *Surrogate key* | `INTEGER GENERATED ALWAYS AS IDENTITY` | Standar SQL modern untuk penomoran otomatis |

- **Strict Checking:** PostgreSQL langsung melempar **error** jika teks melebihi `VARCHAR(n)` atau angka melebihi batas `NUMERIC(p, s)` (tidak diam-diam memotong angka seperti mode non-ketat pada sebagian DBMS lain).
- **Identity Key:** Dengan `GENERATED ALWAYS`, pengisian ID secara manual akan ditolak agar tidak bertabrakan dengan urutan otomatis. Jika sebuah `INSERT` gagal, nomor urut yang sudah diambil tetap terpakai—jadi adanya celah (*gap*) seperti ID `4` yang hilang adalah **hal normal**.

#### 3. Urutan Pembuatan, Penghapusan, dan `ALTER TABLE`
- **Urutan `CREATE` vs `DROP`:** Buat tabel **induk (*parent*) terlebih dahulu, baru anak (*child*)** (misal: `language` → `film` → ... → `payment`). Saat menghapus dengan `DROP TABLE`, lakukan urutan **terbalik**.
- **Jebakan `DROP TABLE ... CASCADE`:** Banyak mahasiswa mengira perintah ini menghapus baris anak. Faktanya, `CASCADE` pada `DROP TABLE` hanya **menghapus *constraint* FK** di tabel anak, membiarkan baris anak menyimpan ID yang menunjuk ke kehampaan (*orphan rows*)!
- **`ALTER TABLE`:** Mengubah struktur tabel tanpa menghapus data (`ADD COLUMN`, `RENAME COLUMN`, `ALTER COLUMN ... SET DEFAULT`, `ADD/DROP CONSTRAINT`, `DROP COLUMN`).
  - **Aturan penting:** Saat menambah *constraint* baru (`CHECK` atau `SET NOT NULL`), PostgreSQL langsung mengecek **seluruh baris yang sudah ada**. Jika ada baris yang melanggar, `ALTER` gagal.
  - **Urutan aman mengubah aturan:** (1) Cari baris pelanggar dengan `SELECT`, (2) Perbaiki datanya dengan `UPDATE`, (3) Baru tambahkan *constraint*-nya.

#### 4. Perbandingan `DELETE` vs `TRUNCATE` vs `DROP`

| Perbandingan | `DELETE FROM t WHERE ...` | `TRUNCATE t` | `DROP TABLE t` |
| :--- | :--- | :--- | :--- |
| Yang dihapus | Baris terpilih saja | Semua baris | Semua baris **dan** definisi tabel |
| Jenis perintah | DML | Mirip DDL | DDL |
| Cek aksi FK per baris? | **Ya** | Tidak (ditolak jika direferensikan, kecuali `CASCADE`) | Tidak (ditolak jika direferensikan, kecuali `CASCADE`) |
| Kecepatan pada tabel besar | Lambat (baris per baris) | Sangat cepat | Sangat cepat |

---

## 9.4 *Integrity Constraints* (Penjaga Aturan Bisnis)

### Konsep Inti

*Constraint* adalah aturan bisnis yang dijaga oleh DBMS **setiap kali ada penulisan data** (`INSERT`/`UPDATE`/`DELETE`), sehingga aplikasi yang penuh bug sekalipun tetap terpaksa mematuhinya.

### Penjelasan Sederhana: Empat Jenis Integritas

| Jenis Integritas | Makna | Implementasi SQL |
| :--- | :--- | :--- |
| **Domain** | Nilai harus sesuai tipe dan rentang yang valid | tipe data, `NOT NULL`, `CHECK`, `DEFAULT` |
| **Entity** | Setiap baris dapat diidentifikasi unik & tidak boleh kosong | `PRIMARY KEY` |
| **Key (*Candidate*)** | Atribut pengenal unik lain selain PK | `UNIQUE` |
| **Referential** | Nilai FK harus cocok dengan key induk yang ada | `REFERENCES` / `FOREIGN KEY` |

*(Catatan: Aturan yang melibatkan banyak baris sekaligus—seperti "maksimal 3 pinjaman aktif per pelanggan"—tidak bisa memakai `CHECK`, melainkan butuh **trigger** atau logika transaksi yang dibahas di Week 12–13).*

#### Jebakan Penting pada *Constraint*:
1. **`PRIMARY KEY` vs `UNIQUE`:**
   - Satu tabel hanya boleh punya **1 `PRIMARY KEY`** (`UNIQUE` + `NOT NULL`), bisa berupa gabungan kolom (*composite key* seperti `(actor_id, film_id)` pada tabel jembatan M:N `film_actor`).
   - Satu tabel boleh punya **beberapa `UNIQUE`**. Secara bawaan, **`UNIQUE` membolehkan banyak nilai `NULL`** (karena dua ketidaktahuan dianggap tidak sama, misal 2 pelanggan sama-sama tidak punya email). Jika ingin maksimal satu `NULL` saja, gunakan fitur PostgreSQL 15+: **`UNIQUE NULLS NOT DISTINCT`**.
2. **Jebakan `NULL` di dalam `CHECK`:**
   - Misalkan kolom `length SMALLINT CHECK (length > 0)` tanpa `NOT NULL`. Saat kita memasukkan `length = NULL`, ekspresi `NULL > 0` bernilai **`UNKNOWN`** (bukan `FALSE`).
   - Ingat hukum emas ini:
     - ==🟢**`CHECK` hanya menolak jika hasilnya `FALSE`** (jadi `UNKNOWN` **LOLOS**!).==
     - ==🟢**`WHERE` hanya menerima jika hasilnya `TRUE`** (jadi `UNKNOWN` **TERBUANG**!).==
   - **Solusi:** Jika nilai wajib ada, tambahkan **`NOT NULL`** secara eksplisit.
3. **Menamai *Constraint*:**
   - Nama bawaan PostgreSQL berbentuk `table_column_check`, dsb. Berilah nama yang deskriptif seperti `CONSTRAINT rental_dates_ck CHECK (...)` agar pesan error langsung menjelaskan aturan apa yang dilanggar.
   - Cek daftar *constraint* dengan `\d nama_tabel` di `psql` atau query ke `pg_constraint`.

---

## 9.5 *Foreign Keys* & *Referential Actions*

### Konsep Inti

*Foreign key* melarang adanya anak yatim (*orphan*): nilai pada tabel anak harus ada di kolom `PRIMARY KEY` atau `UNIQUE` tabel induk. Jika FK boleh bernilai `NULL` (tidak diberi `NOT NULL`), itu merepresentasikan **partisipasi opsional** pada ERD.

### Penjelasan Sederhana: Apa yang Terjadi Jika Induk Dihapus?

Saat baris induk dihapus (`ON DELETE ...`) atau diubah PK-nya (`ON UPDATE ...`), ada **5 pilihan aksi**:

| Aksi `ON DELETE ...` | Dampak pada Baris Anak | Contoh Penggunaan di `sakila-lite` |
| :--- | :--- | :--- |
| **`NO ACTION`** *(default)* | Ditolak jika masih ada anak (dicek di akhir statement; bisa di-*defer*) | `film → language` (jangan hapus bahasa yang sedang dipakai film) |
| **`RESTRICT`** | Ditolak segera jika masih ada anak (tidak bisa di-*defer*) | `rental → customer` (riwayat sewa tidak boleh hilang diam-diam) |
| **`CASCADE`** | Baris anak ikut terhapus otomatis | `film_actor → film`, `episode → series` (tidak bermakna tanpa induknya) |
| **`SET NULL`** | Baris anak tetap hidup, kolom FK-nya diubah jadi `NULL` (kolom harus *nullable*) | `payment → rental` (uang tetap tercatat meski record sewanya dihapus) |
| **`SET DEFAULT`** | Baris anak tetap hidup, kolom FK diisi nilai `DEFAULT` (nilai default harus ada di induk) | Jarang dipakai, perlu nilai fallback di induk |

#### *Soft Delete* (`active = FALSE`)
Alih-alih menjalankan `DELETE`, aplikasi sering hanya mengubah status baris (`UPDATE customer SET active = FALSE WHERE ...`).
- **Kelebihan:** Riwayat transaksi dan FK tetap utuh, mudah dikembalikan (*undo*).
- **Kekurangan:** (1) Setiap query harus selalu ingat menulis `WHERE active` (sering lupa dan jadi bug!), dan (2) *Soft delete* **bukan penghapusan nyata**. Berdasarkan **UU Pelindungan Data Pribadi (UU No. 27/2022)** di Indonesia, permintaan hapus data oleh pengguna bisa menuntut penghapusan sungguhan atau anonimisasi data pribadi.

---

## 9.6 DML & Validasi Skema (*Negative Testing*)

### Konsep Inti

DML (`INSERT`, `UPDATE`, `DELETE`) memanipulasi baris data, dan seluruh *constraint* juga diperiksa pada operasi `UPDATE`. Sementara itu, **validasi skema** berarti membuktikan bahwa data yang *buruk* benar-benar ditolak oleh database.

### Penjelasan Sederhana

#### 1. Empat Bentuk `INSERT` Penting & *Upsert* (`ON CONFLICT`)
```sql
-- 1. Selalu sebutkan nama kolom (aman jika nanti ada ALTER TABLE)
INSERT INTO actor (first_name, last_name) VALUES ('CHRISTIAN', 'GABLE');

-- 2. Banyak baris sekaligus
INSERT INTO language (name) VALUES ('Korean'), ('Thai');

-- 3. Mengambil nilai ID yang baru digenerate
INSERT INTO customer (first_name, last_name) VALUES ('BUDI', 'SANTOSO') RETURNING customer_id;

-- 4. Menyalin baris dari hasil query
INSERT INTO film_stat (film_id) SELECT film_id FROM film;

-- 5. Upsert (Insert, atau Update jika key/unique sudah ada)
INSERT INTO film_stat (film_id, plays) VALUES (1, 1)
ON CONFLICT (film_id) DO UPDATE SET plays = film_stat.plays + EXCLUDED.plays;
```
*(Catatan: `EXCLUDED` merujuk pada baris baru yang tadi gagal masuk karena konflik; `ON CONFLICT` mewajibkan kolom target punya `UNIQUE` atau `PRIMARY KEY`. Untuk mengabaikan duplikat tanpa error, gunakan `ON CONFLICT (...) DO NOTHING`).*

#### 2. Aturan Emas `UPDATE` dan `DELETE`
- Pada `UPDATE`, nilai baru boleh dihitung dari nilai lama (`SET rental_rate = rental_rate * 1.10`).
- **Jangan pernah menjalankan `UPDATE` atau `DELETE` tanpa `WHERE` kecuali memang sengaja mengubah seluruh tabel!** Selalu jalankan `WHERE`-nya sebagai `SELECT` terlebih dahulu.

#### 3. Membaca Error `SQLSTATE` & Menguji Skema
Aplikasi membaca kode **`SQLSTATE`**, sedangkan manusia membaca nama *constraint*-nya:

| `SQLSTATE` | Nama Error | Arti Singkat |
| :--- | :--- | :--- |
| **`23502`** | `not_null_violation` | Kolom `NOT NULL` diisi `NULL` |
| **`23505`** | `unique_violation` | Nilai duplikat melanggar `PRIMARY KEY` atau `UNIQUE` |
| **`23503`** | `foreign_key_violation` | Nilai FK tidak ditemukan di induk, atau induk dihapus saat masih punya anak |
| **`23514`** | `check_violation` | Nilai melanggar syarat `CHECK` |

> **"A constraint you have never tried to break is a constraint you have not tested."**

- **Cara melakukan *Negative Test*:** Tulis aturan bisnis, statement uji (data buruk), dan kode error yang diharapkan (`23514`, `23503`, dll.) **sebelum** menjalankannya. Jika perintah yang seharusnya gagal malah berhasil, berarti ada *constraint* yang terlewat!
- **Jebakan saat testing:** Di dalam satu blok transaksi `BEGIN ...`, error pertama akan membatalkan seluruh statement berikutnya (`current transaction is aborted`). Jalankan setiap *negative test* secara terpisah di luar `BEGIN` (atau atur `\set ON_ERROR_STOP off` di `psql`).

#### Checklist Validasi 7 Poin:
1. Setiap tabel punya `PRIMARY KEY`.
2. Setiap relasi ERD menjadi `FOREIGN KEY` dengan `NOT NULL` sesuai partisipasinya.
3. Setiap FK punya aksi `ON DELETE` yang dipilih sadar (bukan asal default).
4. Setiap *candidate key* punya `UNIQUE`; kolom wajib punya `NOT NULL`.
5. Setiap aturan nilai punya `CHECK` (dan perilaku `NULL`-nya sudah dipikirkan).
6. Setiap *constraint* punya minimal satu *negative test* beserta `SQLSTATE`-nya.
7. `\d nama_tabel` menampilkan seluruh *constraint* sesuai rencana.

---

## 9.7 Latihan Soal & Pembahasan

### Soal 1: Memilih Opsi Pemetaan EER
Sebuah sistem kampus memiliki entitas induk `akun` (`akun_id`, `email`, `password_hash`). Setiap akun bisa berupa `mahasiswa` (punya 10 atribut akademik seperti `nim`, `prodi`, `angkatan`, dll.) atau `dosen` (punya 8 atribut seperti `nidn`, `jabatan`, `keahlian`, dll.). Ada juga tabel `log_login` yang harus mencatat `akun_id` setiap pengguna yang masuk (baik mahasiswa maupun dosen). Hierarki ini bersifat *total* dan *disjoint*. Opsi pemetaan mana (A, B, atau C) yang paling tepat? Jelaskan alasan penolakan dua opsi lainnya!

#### Pembahasan Soal 1
- **Pilihan terbaik: Opsi A (Satu tabel per entitas: `akun`, `mahasiswa`, `dosen`)** dengan tambahan kolom `tipe_akun` + *composite FK* untuk memaksa sifat *disjoint*.
- **Mengapa Opsi B (*Subtypes Only*) ditolak?** Karena tabel `log_login` membutuhkan *foreign key* yang bisa merujuk ke **"akun mana saja"** (mahasiswa maupun dosen). Pada Opsi B tidak ada tabel induk `akun`, sehingga `log_login` tidak bisa membuat satu FK tunggal.
- **Mengapa Opsi C (*Single Table*) kurang tepat?** Karena jumlah kolom khusus masing-masing *subtype* sangat banyak (10 + 8 = 18 kolom khusus). Jika digabung ke satu tabel, setiap baris akan dipenuhi belasan kolom `NULL` yang menganggur dan membutuhkan banyak `CHECK` rumit.

---

### Soal 2: Jebakan `NULL` pada `CHECK` dan `UNIQUE`
Perhatikan definisi tabel berikut di PostgreSQL:
```sql
CREATE TABLE produk (
    produk_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kode_sku  VARCHAR(20) UNIQUE,
    harga     NUMERIC(10, 2) CHECK (harga > 0)
);
```
Prediksikan apakah perintah berikut **diterima** atau **ditolak** (sebutkan alasannya jika diterima, atau kode `SQLSTATE`-nya jika ditolak):
1. `INSERT INTO produk (kode_sku, harga) VALUES (NULL, NULL);`
2. `INSERT INTO produk (kode_sku, harga) VALUES (NULL, 5000);`
3. `INSERT INTO produk (kode_sku, harga) VALUES ('SKU-01', -100);`

#### Pembahasan Soal 2
1. **Diterima!** `kode_sku` hanya punya `UNIQUE` tanpa `NOT NULL`, dan `harga` hanya punya `CHECK (harga > 0)` tanpa `NOT NULL`. Saat `harga = NULL`, `NULL > 0` bernilai `UNKNOWN`, dan `CHECK` hanya menolak jika nilainya `FALSE`.
2. **Diterima!** Secara bawaan di SQL/PostgreSQL, `UNIQUE` mengizinkan lebih dari satu `NULL` karena dua `NULL` dianggap tidak sama. (Untuk melarang dua `NULL`, harus ditulis `UNIQUE NULLS NOT DISTINCT`).
3. **Ditolak (`23514` — `check_violation`)!** Karena `-100 > 0` bernilai `FALSE`, maka `CHECK` langsung menolak baris ini.

---

### Soal 3: Memilih `ON DELETE` dan Memperbaiki Tabel Existing
Dalam sebuah sistem toko buku terdapat tabel `pelanggan`, `pesanan` (menyimpan riwayat transaksi), `detail_pesanan` (berisi daftar buku di dalam satu pesanan), dan `ulasan` (berisi rating serta nama akun jika pelanggan masih ada, tapi ulasan tetap ingin disimpan secara anonim jika akun pelanggan dihapus).
1. Tentukan aksi `ON DELETE` terbaik untuk FK `pesanan → pelanggan`, `detail_pesanan → pesanan`, dan `ulasan → pelanggan` (sebutkan syarat kolom pada `ulasan`).
2. Jika tabel `pelanggan` sudah terlanjur berisi data dan ada beberapa baris yang kolom `email`-nya masih `NULL`, apa yang terjadi saat kamu menjalankan `ALTER TABLE pelanggan ALTER COLUMN email SET NOT NULL;`? Bagaimana langkah aman memperbaikinya?

#### Pembahasan Soal 3
1. Pilihan aksi `ON DELETE`:
   - `pesanan → pelanggan`: **`RESTRICT`** (atau `NO ACTION`), karena riwayat pesanan adalah catatan bisnis/keuangan yang tidak boleh hilang saat ada percobaan hapus pelanggan.
   - `detail_pesanan → pesanan`: **`CASCADE`**, karena baris detail pesanan tidak punya arti jika pesanan induknya dihapus.
   - `ulasan → pelanggan`: **`SET NULL`**, agar isi ulasan tetap terjaga tanpa merujuk ke akun yang sudah tiada. **Syarat wajib:** kolom `pelanggan_id` di tabel `ulasan` tidak boleh memiliki constraint `NOT NULL` (*nullable*).
2. Perintah `ALTER TABLE` akan **gagal dengan error** karena PostgreSQL langsung memeriksa seluruh baris yang sudah ada, dan menemukan `NULL` di kolom `email`. **Langkah aman:**
   1. Cari baris bermasalah: `SELECT * FROM pelanggan WHERE email IS NULL;`
   2. Perbaiki atau isi nilainya dengan `UPDATE` (atau hapus baris tidak valid jika memang sampah).
   3. Jalankan kembali `ALTER TABLE pelanggan ALTER COLUMN email SET NOT NULL;`.

