# Week 14: Arsitektur *Client–Server* dan *Data Warehousing*

Bab ini membahas gambaran besar bagaimana database berinteraksi dengan dunia luar: **(1) Bagaimana aplikasi terhubung ke database** (arsitektur 1/2/3-*tier*, *connection pool*, *SQL injection*, hak akses *role*), dan **(2) Di mana laporan analitik berat harus dijalankan** (OLTP vs OLAP, *Data Warehouse*, ETL, *Star Schema*, dan query OLAP).

---

## 14.1 Arsitektur *Client–Server* & *Connection Pooling*

### Konsep Inti

Ada **3 cara** menempatkan aplikasi dan DBMS:
1. ***Centralised* (1 komputer):** Aplikasi *dan* DBMS berada di satu mesin yang sama (misal aplikasi desktop dengan file database tertanam).
2. ***Two-tier* (2 lapis):** PC Klien (UI + logika bisnis) berbicara langsung lewat SQL (LAN) ke Server Database (PostgreSQL).
3. ***Three-tier* (3 lapis):**
   - ***Presentation tier* (Browser/HP):** Menampilkan data & menerima input, bicara lewat HTTPS.
   - ***Application tier* (Server Aplikasi/API):** Memvalidasi request, menjalankan logika bisnis, memegang *connection pool*, lalu bicara SQL ke database.
   - ***Data tier* (Server Database):** Menyimpan data, menjaga *constraint*, menjalankan transaksi, dan mengecek hak akses.

### Penjelasan Sederhana

#### 1. Perbandingan Ketiga Arsitektur & Cara Memilih

| Aspek | *Centralised* | *Two-tier* | *Three-tier* |
| :--- | :--- | :--- | :--- |
| Pengguna | 1 orang (1 mesin) | Puluhan, di jaringan lokal tepercaya | Ribuan, di mana saja |
| Logika bisnis | Di satu program | Di setiap PC klien | Di server aplikasi |
| Password DB disimpan di | Mesin tersebut | **Setiap PC klien** | **Hanya di server aplikasi** |
| Pembaruan aplikasi | 1 kali instal | Instal ulang di tiap klien | Cukup *redeploy* server |
| Koneksi ke DB | 0 / 1 koneksi | 1 koneksi per klien | Sedikit, lewat *connection pool* |
| Kompleksitas | Paling rendah | Rendah | Paling tinggi (ada server ekstra) |

> **Three-tier tidak selalu "lebih baik"**: ia menambah server yang harus dibangun, diamankan, dan dioperasikan.

**Contoh Skenario Pilihan:**
- Aplikasi nilai dosen di 1 laptop pribadi → ***Centralised***.
- Program kasir di 4 PC dalam satu toko (LAN tepercaya) → ***Two-tier***.
- Web skripsi kampus (3.000 mahasiswa) / Aplikasi mobile (100.000 pengguna) → ***Three-tier (API)***, karena browser dan HP **tidak boleh dipercaya** dan **tidak pernah boleh menyimpan password DB**!

#### 2. Di Mana Aturan Bisnis Sebaiknya Tinggal?

| Aspek | Di Database (*Constraints*, *Triggers*) | Di Kode Aplikasi |
| :--- | :--- | :--- |
| Berlaku untuk | **Semua klien**, termasuk skrip & pgAdmin | Hanya klien yang menjalankan kode itu |
| Paling jago menangani | Keys, FK, `CHECK`, `NOT NULL`, aturan lintas-baris (*trigger*) | Alur kerja (*workflow*), panggil sistem luar (pembayaran, email) |
| Pesan error | Teknis (nama *constraint*, `SQLSTATE`) | Ramah pengguna, sesuai bahasa aplikasi |
| Mengubah aturan | Migrasi DDL di server | *Redeploy* aplikasi |

**Aturan Emas:** Integritas data **selalu di database**. Alur kerja (*workflow*) **di aplikasi**. Aturan krusial ditaruh **di keduanya** (aplikasi untuk pesan ramah, database sebagai benteng pertahanan terakhir).

#### 3. Koneksi Itu Mahal: Gunakan *Connection Pool*
- PostgreSQL memakai model ***"process per user"***: setiap koneksi klien dibuatkan satu proses OS (*backend process*) tersendiri (bisa dilihat via `SELECT pid, usename, application_name, backend_type FROM pg_stat_activity;` atau `SELECT pg_backend_pid();` dan `ps -ef`).
- Membuka koneksi butuh perjalanan jaringan, autentikasi, dan pembuatan proses baru—dan server dibatasi oleh `max_connections` (default **100**).
- ***Connection Pool*** (seperti `psycopg_pool` di dalam aplikasi atau `PgBouncer` sebagai perantara terpisah) membuka sedikit koneksi sekali saja dan meminjamkannya bergantian kepada request yang datang.

---

## 14.2 Berbicara ke Database dari Program & *SQL Injection*

### Konsep Inti

Program (seperti Python dengan driver **`psycopg 3`**) berkomunikasi lewat siklus: **Connect → Execute → Fetch → Commit**. Kesalahan paling fatal saat membangun query dari input pengguna adalah **menggabungkan string input langsung ke teks SQL**, yang membuka celah serangan ***SQL Injection***.

### Penjelasan Sederhana

1. **Contoh Aman Memakai Parameter (`psycopg 3`):**
   ```python
   with psycopg.connect(host=DB_HOST, ..., options="-c search_path=sakila") as conn:
       with conn.cursor() as cur:
           cur.execute("""SELECT first_name, last_name, COUNT(rental_id)
                          FROM customer LEFT JOIN rental USING (customer_id)
                          WHERE store_id = %s GROUP BY customer_id""", (1,))
           rows = cur.fetchall()
       # Untuk INSERT/UPDATE/DELETE, transaksi mulai otomatis dan butuh:
       conn.commit()
   ```
   *(Catatan: keluar dari blok `with conn:` akan otomatis commit—atau rollback jika terjadi exception—lalu menutup koneksi).*

2. **Bagaimana *SQL Injection* Terjadi:**
   - **Kode BERBAHAYA (f-string):**
     `sql = f"SELECT customer_id, email FROM customer WHERE email = '{email}'"`
   - Penyerang mengetik di kotak input: **`' OR '1'='1`**.
   - Tanda kutip `'` menutup string lebih awal, sisanya menjadi perintah SQL:
     `SELECT ... WHERE email = '' OR '1'='1'` → selalu `TRUE` → **membocorkan seluruh data pelanggan** tanpa password! Bahkan di `psycopg` tanpa parameter, input seperti `x'; DELETE FROM payment; --` dapat mengeksekusi perintah kedua sekaligus!
   - **Kode AMAN (Parameterized Query):**
     `cur.execute("SELECT customer_id, email FROM customer WHERE email = %s", (email,))`
     Di server (`pg_stat_activity`), PostgreSQL menerima `... WHERE email = $1` dan nilainya dikirim **terpisah**. Input `' OR '1'='1` diperlakukan murni sebagai teks alamat email biasa (mengembalikan 0 baris), tidak pernah bisa berubah menjadi kode SQL!

#### 5 Aturan Wajib Kode Database yang Aman
1. Jangan pernah menempelkan input user ke teks SQL (`+`, f-string, `%` formatting).
2. Selalu gunakan *placeholder* (`%s` di `psycopg`) untuk setiap nilai, dan kirim nilainya terpisah.
3. **Nama tabel atau kolom tidak bisa menjadi parameter:** pilih dari daftar tetap (*whitelist*) di kode, atau gunakan modul `psycopg.sql`.
4. Hubungkan aplikasi memakai *role* dengan hak akses terbatas, **jangan pernah sebagai superuser `postgres`**.
5. Simpan password di *environment variable* (`PGHOST`, dll.) atau file konfigurasi terpisah, **bukan di source code**.

---

## 14.3 Keamanan di Server (*Roles*, *Privileges*, dan *Least Privilege*)

### Konsep Inti

Prinsip ***Least Privilege*** (hak akses seminimal mungkin): setiap *role* hanya diberi izin yang mutlak dibutuhkan oleh tugasnya, sehingga jika aplikasi terkena bug atau *SQL injection*, kerusakannya tetap terbatas.

### Penjelasan Sederhana

1. **Membuat *Role* & Memberi/Mencabut Izin (`GRANT` / `REVOKE`):**
   - Hanya `ROLE` dengan `LOGIN` yang bisa terhubung. Superuser (`postgres`) melewati semua pengecekan izin.
   - Pemilik tabel bisa melakukan segalanya; *role* lain hanya mendapat apa yang di-`GRANT`:
     ```sql
     CREATE ROLE app_user LOGIN PASSWORD '...';
     CREATE ROLE analyst  LOGIN PASSWORD '...';

     GRANT USAGE ON SCHEMA sakila TO app_user, analyst;
     GRANT SELECT ON film, category, film_category, inventory, store, customer TO app_user;
     GRANT SELECT, INSERT, UPDATE ON rental, payment TO app_user; -- tidak diberi DELETE!

     -- Mencabut hak:
     REVOKE UPDATE ON payment FROM app_user;
     ```
   - Untuk menguji hak akses sebuah role saat kita masuk sebagai superuser, gunakan `SET ROLE app_user;` lalu `RESET ROLE;`. Daftar izin tabel dapat dilihat di `information_schema.role_table_grants`.

2. **Memakai `VIEW` untuk Membatasi Kolom:**
   Buat `VIEW customer_directory` (tanpa kolom `email`), lalu `GRANT SELECT ON customer_directory TO analyst;`. Karena ***view* berjalan dengan hak milik pembuatnya (*owner*)**, `analyst` bisa membaca direktori pelanggan lewat *view* tanpa perlu punya izin apa pun pada tabel `customer` asli!

3. **Tiga Jebakan Hak Akses di PostgreSQL:**
   1. **Lupa `GRANT USAGE ON SCHEMA`:**
      - Jika memanggil nama tanpa awalan skema (`SELECT * FROM customer`), error-nya menyesatkan: `relation "customer" does not exist` (bukan *"permission denied"*!).
      - Baru terlihat saat memakai nama lengkap (`sakila.customer`): `permission denied for schema sakila`.
   2. **`GRANT ... ON ALL TABLES IN SCHEMA` hanya mencakup tabel yang SUDAH ada saat itu:**
      Objek baru yang dibuat sesudahnya (misal `dw.mv_t`) akan ditolak (`permission denied`) kecuali di-`GRANT` ulang atau diatur dengan **`ALTER DEFAULT PRIVILEGES`**.
   3. **Hak akses per kolom (`Column privileges`):** Alternatif selain *view*: `GRANT SELECT (customer_id, first_name) ON customer TO ...;`. Jika memakai ini, **`SELECT *` akan ditolak**; pengguna harus menyebut nama kolom yang diizinkan saja.

---

## 14.4 OLTP, OLAP, *Data Warehouse*, & ETL

### Konsep Inti

Database untuk menjalankan operasional harian (**OLTP**) punya beban kerja yang bertolak belakang dengan database untuk analisis & laporan manajemen (**OLAP**).

### Penjelasan Sederhana

#### 1. Perbandingan OLTP vs OLAP

| Aspek | **OLTP** (*Online Transaction Processing*) | **OLAP** (*Online Analytical Processing*) |
| :--- | :--- | :--- |
| Tujuan | **Menjalankan** bisnis (sewa film, terima bayaran) | **Memahami** bisnis (tren, total omzet) |
| Pengguna | Banyak pelanggan & staf bersamaan | Sedikit analis & manajer |
| Query khas | Baca/ubah sedikit baris berdasarkan *key* | Pindai (*scan*) & agregasi jutaan baris |
| Penulisan | `INSERT`/`UPDATE` kecil terus-menerus | *Bulk load* berkala (misal tiap malam); tanpa update user |
| Data | Kondisi **saat ini** (*current state*) | **Histori**, sering kali bertahun-tahun |
| Desain | **Normalisasi (3NF)** — tanpa redundansi | **Denormalisasi *Star Schema*** — sedikit *join* |
| Dioptimalkan untuk | Transaksi singkat & konkurensi tinggi | Pembacaan cepat melintasi rentang data besar |

#### 2. Mengapa Tidak Menjalankan Laporan Berat di Database *Live* (OLTP)?
1. ***Contention*:** Laporan yang memindai dan mengurutkan jutaan baris menyedot CPU, disk, dan memori yang dibutuhkan kasir saat *checkout*.
2. **Versi baris lama (MVCC):** Query laporan yang berjalan lama menahan proses `VACUUM` agar tidak bisa membersihkan versi baris mati.
3. **Tidak ada histori:** OLTP hanya menyimpan kondisi terkini; saat pelanggan pindah toko, data toko lamanya hilang tertimpa.
4. **Data tersebar:** Rental ada di PostgreSQL, log kunjungan ada di web, anggaran ada di spreadsheet.
5. **Skema canggung:** Skema 3NF butuh terlalu banyak `JOIN` untuk menjawab satu pertanyaan bisnis.

#### 3. Apa Itu *Data Warehouse*? (Definisi W. H. Inmon)
*"Sekumpulan data yang bersifat **subject-oriented, integrated, time-variant, dan non-volatile** untuk mendukung pengambilan keputusan manajemen."*
- ***Subject-oriented*:** Disusun berdasarkan subjek bisnis (rental, pelanggan), bukan berdasarkan layar aplikasi.
- ***Integrated*:** Data dari berbagai sumber disatukan dengan satu nama, satu kode, dan satu satuan.
- ***Time-variant*:** Menyimpan histori; setiap fakta terikat pada tanggal.
- ***Non-volatile*:** Dimuat secara *batch* lalu hanya dibaca; pengguna tidak meng-`UPDATE` isinya.

#### 4. ETL vs ELT & Kualitas Data (Huruf "T" di ETL)
- **ETL (*Extract, Transform, Load*):** Transformasi dijalankan di skrip/alat terpisah sebelum dimuat; warehouse hanya menyimpan data bersih (aman jika warehouse kecil atau tidak boleh menyentuh data mentah sensitif, tetapi harus *re-extract* jika aturan salah).
- **ELT (*Extract, Load, Transform*):** Data mentah dimuat dulu ke warehouse lalu dibersihkan di dalam dengan SQL (`INSERT ... SELECT`). Cocok jika warehouse bertenaga besar dan aturan sering berubah, tetapi perlu tata kelola data pribadi karena salinan mentah tersimpan lebih lama.

**6 Aturan Pembersihan Data ("T" di ETL — harus didokumentasikan sebagai keputusan bisnis!):**
1. **Standardisasi teks:** Hapus spasi & seragamkan huruf (`COALESCE(initcap(regexp_replace(trim(raw), '\s+', ' ', 'g')), 'Unknown')`).
2. **Nilai hilang:** Petakan `NULL` menjadi `'Unknown'` agar grup tidak lenyap diam-diam.
3. **Tautan hilang:** Fakta tanpa baris dimensi diarahkan ke anggota dimensi `"Unknown"` (misal key `0`).
4. **Nilai ganda saat diharapkan satu:** Film dengan 2 kategori (`AFRICAN EGG`) jangan sampai menggandakan baris fakta! (Aturan di demo: ambil `category_id` terkecil).
5. **Nilai turunan:** `length` → `length_band` (`Short`/`Medium`/`Long`/`Unknown`); tanggal → bulan, hari kerja, `is_weekend`.
6. **Rekonsiliasi (*Reconcile*) setelah tiap load:** Jumlah baris (`45 = 45`) dan total uang (`131.56 = 131.56`) **wajib cocok persis** dengan sumber! (Jika join langsung ke `film_category`, jumlahnya meleset jadi `48`).

---

## 14.5 Membangun *Star Schema*

### Konsep Inti

*Star schema* (pemodelan dimensional Kimball) membagi tabel menjadi **1 Tabel Fakta (*Fact Table*) di tengah** dan beberapa **Tabel Dimensi (*Dimension Tables*) di sekelilingnya**—membentuk bintang.

### Penjelasan Sederhana

1. **Komponen Utama & 4 Langkah Desain Kimball:**
   - ***Fact Table* (`dw.fact_rental`):** Mencatat peristiwa bisnis; berisi **FK ke dimensi** dan ***measures*** (angka yang diukur/dijumlahkan: `amount`, `rental_days`, `is_late`).
   - ***Dimension Table* (`dim_date`, `dim_film`, `dim_customer`, `dim_store`):** Menjelaskan konteks peristiwa (*kapan, apa, siapa, di mana*); kolomnya dipakai untuk `WHERE` dan `GROUP BY`.
   - ***Grain*:** Menyatakan arti tepat **satu baris fakta** (contoh: *satu baris per transaksi sewa*).
   - **4 Langkah Desain:** (1) Proses bisnis (*film rentals*) → (2) ***Grain*** (*one row per rental*) → (3) Dimensi (*date, film, customer, store*) → (4) *Measures* (*amount, rental_days, is_late*).

2. **Memilih *Grain* & Jenis *Measure*:**
   - Selalu pilih ***finest grain* (butir paling rinci)** yang didukung data sumber (1 baris per rental → bisa menjawab semua pertanyaan termasuk per pelanggan per hari). Ringkasan yang lebih kasar bisa dibuat belakangan memakai *materialized view*.
   - Setiap *measure* harus sesuai dengan *grain*-nya. ***Additive measures*** (`amount`, `is_late` bernilai `1`/`0`) bisa dijumlahkan (`SUM`) melintasi semua dimensi, sedangkan `rental_days` lebih tepat dirata-ratakan (`AVG`) dan bernilai `NULL` jika film belum kembali.

3. ***Surrogate Keys* di Tabel Dimensi:**
   Setiap dimensi membuat kunci pengganti sendiri oleh warehouse (`film_key`, `customer_key`), sambil tetap menyimpan kunci asli dari sistem sumber (`film_id`, `customer_id`) sebagai kolom biasa. **Mengapa?**
   - **Independen dari sumber:** Dua sistem sumber berbeda bisa sama-sama punya `customer_id = 5`.
   - **Menjaga histori (*Slowly Changing Dimension*):** Jika pelanggan pindah toko, tambahkan baris dimensi baru dengan `customer_key` baru; fakta lama tetap menunjuk `customer_key` yang lama.
   - **Menampung anggota `Unknown`:** Baris khusus (misal key `0`) untuk fakta yang kehilangan referensi.
   - **Join integer kecil** yang cepat dengan tabel fakta raksasa.
   *(Pengecualian umum: `dim_date` sering memakai integer terbaca seperti `20260901` karena tanggal tidak pernah berubah).*

4. ***Star* vs *Snowflake Schema*:**
   Pada *Star*, tiap dimensi berupa **1 tabel terdenormalisasi** (teks `'Horror'` diulang di banyak baris dimensi, murah karena dimensi kecil → **1 join per dimensi, cepat & mudah dibaca**). Pada *Snowflake*, dimensi dinormalisasi lagi (`dim_film → dim_category`) sehingga butuh lebih banyak join. **Aturan praktis: selalu *default* ke *Star Schema*** kecuali ada alasan kuat menormalisasinya.

---

## 14.6 Query OLAP, *Row* vs *Column Store*, & Memilih Arsitektur

### Konsep Inti

Setelah *Star Schema* terisi di skema `dw` dan *role* `analyst` diberi `GRANT USAGE` + `GRANT SELECT`, analis melakukan query multi-dimensi (*cube*) untuk melihat angka dari berbagai sudut pandang.

### Penjelasan Sederhana

#### 1. Lima Operasi Kubus (*Cube*) dalam SQL
Bayangkan kubus 3 dimensi: `store × category × month`:
- ***Roll-up*:** Mengurangi kolom `GROUP BY` atau naik ke level lebih kasar (hari → bulan); memakai `ROLLUP`.
- ***Drill-down*:** Kebalikannya—menambah kolom atau turun ke level lebih rinci (misal menambah `is_weekend`).
- ***Slice*:** Mengunci satu dimensi (`WHERE s.city = 'Jakarta'`).
- ***Dice*:** Membatasi dua dimensi atau lebih (`Yogyakarta AND category IN ('Horror', 'Action')`).
- ***Pivot*:** Mengubah nilai baris (misal bulan `'2026-09'` dan `'2026-10'`) menjadi **kolom**:
  ```sql
  SELECT fm.category,
         SUM(f.amount) FILTER (WHERE d.year_month = '2026-09') AS sep_2026,
         SUM(f.amount) FILTER (WHERE d.year_month = '2026-10') AS oct_2026,
         SUM(f.amount) AS total
  FROM dw.fact_rental f ...
  GROUP BY fm.category;
  ```

#### 2. `ROLLUP`, `CUBE`, `GROUPING SETS`, & Fungsi `GROUPING()`

| Klausa | Grup yang Dihasilkan (contoh 2 kolom `a, b`) | Jumlah Grup | Cocok untuk |
| :--- | :--- | :--- | :--- |
| `ROLLUP (a, b)` | `(a, b)`, `(a)`, `()` | $n + 1$ | **Hierarki** (tahun → bulan → hari) |
| `CUBE (a, b)` | `(a, b)`, `(a)`, `(b)`, `()` | $2^n$ | **Semua kombinasi** dimensi independen |
| `GROUPING SETS ((a), (b), ())` | Persis himpunan yang ditulis saja | Sesuai daftar | Hanya pengelompokan tertentu yang diminta |

- **Mengapa butuh `GROUPING(col)`?**
  Pada baris subtotal dan *grand total* `()`, kolom yang diringkas muncul sebagai `NULL`. Jangan menguji subtotal dengan `IS NULL` karena nilai **`NULL` asli** (misal kategori tak diketahui) akan tertukar dengan baris subtotal!
  Fungsi **`GROUPING(col)` mengembalikan `1`** jika `col` diagregasikan (*diringkas habis*) pada baris tersebut, dan `0` jika tidak:
  ```sql
  SELECT CASE WHEN GROUPING(s.city) = 1 THEN 'All stores' ELSE s.city END AS store,
         CASE WHEN GROUPING(d.year_month) = 1 THEN 'All months' ELSE d.year_month END AS month,
         SUM(f.amount) AS revenue
  FROM   dw.fact_rental f ...
  GROUP  BY ROLLUP (s.city, d.year_month);
  ```

#### 3. *Materialized View* sebagai Tabel Ringkasan & Penyimpanan Kolom (*Column Store*)
- Membuat `CREATE MATERIALIZED VIEW dw.mv_revenue_month` membuat dashboard cukup membaca **4 baris** alih-alih memindai seluruh tabel fakta. Jangan lupa: jadikan **`REFRESH MATERIALIZED VIEW`** sebagai **langkah terakhir setiap proses ETL** (dan beri `GRANT SELECT` lagi karena ini objek baru).
- ***Row Store* vs *Column Store*:**
  - **Row store** (tabel standar PostgreSQL): menyimpan data baris demi baris (`1 | Mary | Yogya | 4.99`). Cocok untuk **OLTP** (insert/update 1 baris utuh cepat).
  - **Column store** (banyak DBMS analitik): menyimpan data **kolom demi kolom** (`[1, 2, 3]`, `[Mary, Patr, Linda]`, `[4.99, 2.99, 0.99]`). Untuk query analitik seperti `SUM(amount)` yang hanya butuh sedikit kolom dari jutaan baris, *column store* hanya membaca kolom itu saja dan kompresinya sangat tinggi (karena tipe sama dan nilai berulang), meskipun lambat untuk `INSERT`/`UPDATE` per baris.

#### 4. Memilih: OLTP Saja, *Data Warehouse*, atau Keduanya?
- **1 aplikasi, data kecil, beberapa laporan tetap:** Cukup OLTP saja + *view* atau *materialized view* malam hari.
- **Laporan memperlambat kasir, butuh histori bertahun-tahun, atau menggabungkan banyak sistem:** Gunakan **OLTP + *Data Warehouse*** (dimuat lewat ETL).
- **Belum ada pertanyaan analitik:** Cukup OLTP dulu, namun tetap simpan tanggal & histori dengan rapi agar mudah dibangun saat dibutuhkan.

---

## 14.7 Latihan Soal & Pembahasan

### Soal 1: Memilih Arsitektur & Menangani *SQL Injection*
Sebuah jaringan kafe dengan 50 cabang meluncurkan aplikasi mobile bagi ratusan ribu pelanggannya untuk memesan kopi dan melihat poin loyalitas.
1. Arsitektur mana yang wajib dipilih (*centralised*, *two-tier*, atau *three-tier*)? Berikan dua alasan utamanya!
2. Di server API (Python + `psycopg`), seorang programmer menulis fungsi pencarian menu:
   ```python
   cur.execute(f"SELECT nama, harga FROM menu WHERE nama = '{kata}'")
   ```
   Tunjukkan apa yang terjadi jika pengguna mengirim teks `' OR '1'='1`, dan tuliskan perbaikannya!

#### Pembahasan Soal 1
1. Wajib memilih ***Three-tier* (API)**. Dua alasan utamanya: (1) Perangkat HP milik ratusan ribu pengguna **tidak tepercaya** dan **tidak boleh menyimpan password database**; dan (2) ratusan ribu pengguna tidak mungkin membuka koneksi langsung ke PostgreSQL—dibutuhkan server API dengan ***connection pool*** serta validasi setiap request.
2. Dengan *f-string*, query berubah menjadi `SELECT nama, harga FROM menu WHERE nama = '' OR '1'='1'`. Karena `'1'='1'` selalu benar, query mengembalikan **seluruh isi tabel `menu`** (dan pada tabel sensitif seperti `user`, ini membocorkan data semua akun, atau memungkinkan perintah kedua lewat `;`).
   **Perbaikan (Parameterized Query):**
   ```python
   cur.execute("SELECT nama, harga FROM menu WHERE nama = %s", (kata,))
   ```

---

### Soal 2: Jebakan Hak Akses PostgreSQL
Sebagai superuser `postgres`, kamu menjalankan perintah berikut:
```sql
CREATE ROLE staf_laporan LOGIN PASSWORD 'rahasia';
GRANT SELECT ON ALL TABLES IN SCHEMA dw TO staf_laporan;
```
Keesokan harinya:
1. Saat `staf_laporan` menjalankan `SELECT * FROM dw.dim_film;`, muncul `ERROR: permission denied for schema dw`. Apa yang terlupa?
2. Setelah kesalahan nomor 1 diperbaiki, dibuatlah *materialized view* baru `dw.mv_harian`. Saat `staf_laporan` membacanya, muncul error izin lagi! Mengapa, dan bagaimana memperbaikinya?

#### Pembahasan Soal 2
1. Terlupa memberikan izin **`USAGE` pada skema `dw`**: `GRANT USAGE ON SCHEMA dw TO staf_laporan;`. Tanpa `USAGE` pada skema, hak `SELECT` pada tabel di dalamnya tetap ditolak.
2. Perintah `GRANT ... ON ALL TABLES IN SCHEMA dw` hanya berlaku untuk objek yang **sudah ada pada saat perintah dijalankan**, tidak otomatis mencakup objek yang dibuat belakangan. Solusinya: jalankan `GRANT SELECT ON dw.mv_harian TO staf_laporan;` (dan atur `ALTER DEFAULT PRIVILEGES IN SCHEMA dw GRANT SELECT ON TABLES TO staf_laporan;` agar tabel baru di masa depan otomatis terbaca).

---

### Soal 3: Mendesain *Star Schema* & Query `ROLLUP` vs `CUBE`
Sebuah rumah sakit ingin membangun *data warehouse* untuk menganalisis biaya kunjungan pasien berdasarkan **tanggal kunjungan**, **poli/klinik**, dan **dokter**.
1. Jika satu kunjungan dapat terdiri dari beberapa tindakan medis dengan biaya masing-masing, dan manajemen ingin bisa menganalisis biaya hingga tingkat tindakan spesifik, apakah *grain* paling tepat: *satu baris per pasien per hari* atau *satu baris per tindakan medis dalam kunjungan*? Mengapa?
2. Jelaskan perbedaan hasil antara `GROUP BY ROLLUP (poli, tahun)` dengan `GROUP BY CUBE (poli, tahun)`, serta mengapa fungsi `GROUPING(poli)` lebih aman daripada `poli IS NULL` untuk memberi label `'Semua Poli'`!

#### Pembahasan Soal 3
1. Pilih *finest grain*: **satu baris per tindakan medis dalam kunjungan**. Jika kita menggabungkan menjadi per pasien per hari sejak awal, detail dokter atau rincian tindakan medisnya akan hilang dan tidak bisa dianalisis lagi; sedangkan dari butir paling rinci, ringkasan harian atau per pasien selalu bisa dihitung.
2. - `ROLLUP (poli, tahun)` hanya menghasilkan **3** kelompok (`n + 1`): `(poli, tahun)`, `(poli)` *(subtotal per poli)*, dan `()` *(grand total)*. Ia **tidak** menghasilkan subtotal per tahun lintas semua poli.
   - `CUBE (poli, tahun)` menghasilkan **4** kelompok (`2^n`): `(poli, tahun)`, `(poli)`, `(tahun)` *(subtotal per tahun untuk semua poli)*, dan `()`.
   - `GROUPING(poli) = 1` secara pasti menandakan bahwa kolom `poli` sedang diagregasikan menjadi baris subtotal/total; sedangkan `poli IS NULL` bisa keliru menangkap baris data asli yang nilai `poli`-nya memang `NULL` (tidak diketahui).

