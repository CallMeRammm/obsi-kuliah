# Rangkuman Cepat Teknologi Basis Data (Week 9–14)

Dokumen ini adalah panduan ringkas (*cheat sheet*) seluruh konsep inti, pola SQL, kode error, serta jebakan ujian/praktikum dari **Week 9 sampai Week 14**.

---

## 1. Week 9 — DDL, *Integrity Constraints*, & DML

- **Pemetaan EER (*Supertype/Subtype*):**
  - **Opsi A (Tabel per entitas):** Pakai jika banyak kolom khusus *subtype*, butuh *overlapping*, atau tabel lain butuh FK ke induk; tambahkan `UNIQUE (id, type)` + *composite FK* untuk memaksa *disjoint*.
  - **Opsi B (*Subtypes only*):** Hanya jika *total*, *disjoint*, dan tidak pernah direferensikan oleh tabel lain.
  - **Opsi C (Satu tabel):** Pakai jika sedikit kolom khusus; jaga aturan kolom dengan `CHECK`.
  - ***Weak entity*:** Kunci induk masuk ke *composite PK* + `ON DELETE CASCADE`.
- **Tipe Data & DDL:**
  - Uang wajib pakai **`NUMERIC(p,s)`** (jangan `REAL/FLOAT` karena `0.1 + 0.2 ≠ 0.3`).
  - *Surrogate key*: `INTEGER GENERATED ALWAYS AS IDENTITY` (ada celah ID jika `INSERT` gagal → normal).
  - Buat tabel **induk dulu, baru anak**; hapus urutan **terbalik**. `DROP ... CASCADE` menghapus *constraint FK*, **bukan** baris anak!
  - `TRUNCATE` cepat tapi tidak cek aksi FK per baris; `DELETE` cek FK per baris.
- **Constraints & Referential Actions:**
  - **Jebakan `CHECK` + `NULL`:** `NULL > 0` = `UNKNOWN`, dan `CHECK` hanya menolak `FALSE`. Tambahkan `NOT NULL` jika wajib diisi.
  - `UNIQUE` bawaan mengizinkan banyak `NULL` (pakai `UNIQUE NULLS NOT DISTINCT` di PG 15+ jika ingin maks 1 `NULL`).
  - `ON DELETE`: `NO ACTION` (default, deferrable), `RESTRICT` (langsung tolak), `CASCADE` (ikut hapus), `SET NULL` (FK jadi `NULL`), `SET DEFAULT`.
  - *Soft delete* (`active = FALSE`) wajib ingat `WHERE active` di semua query, dan belum memenuhi syarat hapus data UU PDP (UU No. 27/2022).
- **Kode Error Penting (`SQLSTATE`):**
  - `23502` = `not_null_violation`
  - `23505` = `unique_violation`
  - `23503` = `foreign_key_violation`
  - `23514` = `check_violation`

---

## 2. Week 10 — *Joins*, Operasi Himpunan, `NULL`, & Agregasi

- ***Joins*:**
  - Selalu pakai **`ON`** atau **`USING (col)`**; **hindari `NATURAL JOIN`** (rentan bug diam-diam saat tabel ditambah kolom bernama sama).
  - *Anti-join*: `LEFT JOIN t ON ... WHERE t.pk IS NULL` (uji PK tabel kanan).
  - **Jebakan `LEFT JOIN`:** Syarat tabel kanan letakkan di **`ON`**, syarat tabel kiri di **`WHERE`**. Menghitung baris kanan pakai `COUNT(t.pk)`, bukan `COUNT(*)`.
- **Semantik `NULL` (*Three-Valued Logic*):**
  - Perbandingan biasa dengan `NULL` menghasilkan **`UNKNOWN`**. `WHERE` hanya meloloskan **`TRUE`**.
  - Pakai `IS [NOT] NULL`, `IS [NOT] DISTINCT FROM`, `COALESCE(a, b)`, `NULLIF(a, 0)` (cegah bagi nol).
  - `ORDER BY ... DESC` di PostgreSQL menaruh `NULL` **pertama** → selalu tulis **`NULLS LAST`**.
  - Agregat (`AVG`, `SUM`, `MIN`, `MAX`, `COUNT(col)`) mengabaikan `NULL`; hanya `COUNT(*)` menghitung semua baris.
- **Operasi Himpunan (`UNION [ALL]`, `INTERSECT`, `EXCEPT`):**
  - Menumpuk baris secara vertikal; jumlah kolom sama, tipe kompatibel, nama kolom ikut query pertama.
  - `UNION`/`DISTINCT`/`GROUP BY` menganggap **dua `NULL` sama**. `UNION ALL` tidak membuang duplikat (lebih cepat).
- **Urutan Logika Query & *Fan-Out*:**
  - Urutan: **`FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`**. (Alias `SELECT` baru dikenal di `ORDER BY`).
  - **Bahaya *Fan-Out*:** Join ke arah sisi `1:N` atau `M:N` menggandakan baris dan **menggelembungkan `SUM`** tanpa error! `SUM(DISTINCT ...)` **bukan solusi**. Cek `COUNT(*) = COUNT(DISTINCT pk)` atau agregasi tiap cabang secara terpisah dulu.

---

## 3. Week 11 — *Subquery*, CTE, *Window Function*, & *View*

- ***Subquery*:**
  - *Scalar subquery* wajib mengembalikan **maksimal 1 baris** (`0` → `NULL`, `>1` → error).
  - **Jebakan `NOT IN` + `NULL`:** Jika hasil *subquery* punya satu saja `NULL`, `NOT IN` mengembalikan **0 baris**. Selalu ganti dengan **`NOT EXISTS`**.
  - *Correlated subquery* merujuk kolom tabel luar (gagal jika dijalankan terpisah).
- **CTE & CTE Rekursif:**
  - `WITH step1 AS (...), step2 AS (...)` memecah query bertahap dari atas ke bawah.
  - `WITH RECURSIVE` = *Anchor* + `UNION ALL` + *Recursive part* + kondisi berhenti (*termination*). Shortcut deret di PostgreSQL: `generate_series(...)`.
- ***Window Functions*:**
  - `fungsi() OVER (PARTITION BY ... ORDER BY ... frame)` → menghitung antar-baris **tanpa menciutkan baris**.
  - `ROW_NUMBER()` (butuh *tie-breaker*), `RANK()` (seri lalu lompat), `DENSE_RANK()` (seri tanpa lompat).
  - Dieksekusi **setelah `HAVING`, sebelum `SELECT`**. Tidak bisa langsung di `WHERE` → hitung di CTE lalu filter di luar (*Top-N per grup*).
  - **Jebakan Frame:** Dengan `ORDER BY`, default-nya `RANGE` (menggabungkan baris seri!). Untuk *running total* ketat, pakai **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**.
  - `LAG` (baris sebelumnya), `LEAD` (baris berikutnya), `OVER ()` (total keseluruhan untuk persentase).
- ***View* & *Materialized View*:**
  - *View* biasa menyimpan **query** (selalu segar; *updatable* hanya jika 1 tabel sederhana; pakai `WITH CHECK OPTION` agar perubahan tetap patuh `WHERE`).
  - *Materialized view* menyimpan **hasil query** (cepat dibaca, bisa di-index, tapi **stale** sampai `REFRESH MATERIALIZED VIEW`; pakai `CONCURRENTLY` jika sudah ada `UNIQUE` index).

---

## 4. Week 12 — *Indexing*, `EXPLAIN`, *Function*, & *Trigger*

- **B-Tree Index & `EXPLAIN`:**
  - Tabel = *heap* tak terurut dalam *pages* `8 kB`. Indeks = kunci terurut + alamat `(page, slot)`.
  - `PRIMARY KEY` & `UNIQUE` otomatis di-index; **`FOREIGN KEY` TIDAK otomatis di-index**.
  - `EXPLAIN (ANALYZE, BUFFERS, COSTS OFF)` benar-benar menjalankan query! **Wajib bungkus `INSERT/UPDATE/DELETE` dengan `BEGIN ... ROLLBACK`**.
  - Baca rencana dari **simpul paling dalam ke luar**. Jika estimasi `rows` meleset ≥10x dari aktual, jalankan **`ANALYZE nama_tabel;`**.
- **Aturan Kapan Indeks Dipakai:**
  - **Selektivitas:** Cocok sedikit baris → indeks dipakai; cocok mayoritas baris → `Seq Scan` lebih cepat.
  - ***Composite* `(a, b)`:** Membantu `a = ...` dan `a = ... AND b ...`, **tidak** membantu `b` sendirian.
  - **Ekspresi & `LIKE`:** `WHERE lower(email) = ...` butuh indeks ekspresi `(lower(email))` (`IMMUTABLE`). `LIKE 'abc%'` di `C.UTF-8` butuh `text_pattern_ops`; `LIKE '%abc'` tidak bisa pakai B-tree.
  - **Biaya:** Indeks makan disk dan memperlambat `INSERT/UPDATE/DELETE`. Hapus indeks redundan; pada *bulk load*, muat data dulu baru buat indeks.
- ***Function*, *Procedure*, & *Trigger*:**
  - Label volatilitas: **`IMMUTABLE`** (murni, wajib untuk indeks ekspresi), **`STABLE`** (baca tabel), **`VOLATILE`** (default).
  - *Procedure* tanpa `RETURNS`, dipanggil lewat **`CALL`**.
  - **`BEFORE` trigger:** Bisa mengubah `NEW` (normalisasi teks) atau menolak (`RAISE EXCEPTION`). **`AFTER` trigger:** Untuk log audit (jangan meng-`UPDATE` tabel yang sama karena memicu rekursi tak terbatas!).

---

## 5. Week 13 — Transaksi & Konkurensi

- **ACID di PostgreSQL:** **A** (`ROLLBACK`/abort saat error), **C** (*constraints* & *triggers*), **I** (MVCC *snapshots* & *row locks*), **D** (*Write-Ahead Log* / WAL sebelum `COMMIT` kembali).
- **Perilaku Transaksi:**
  - `psql` bawaan bersifat *autocommit*. Dalam `BEGIN ...`, 1 error memaksa transaksi ke status gagal (`=!#`) sampai `ROLLBACK` (atau `ROLLBACK TO SAVEPOINT`).
  - **DDL bersifat transaksional** di PostgreSQL (`CREATE`/`ALTER`/`DROP` bisa di-`ROLLBACK`).
- **Anomali & *Isolation Levels*:**
  - ***Dirty read*:** Tidak pernah ada di PostgreSQL (`READ UNCOMMITTED` jalan sebagai `READ COMMITTED`).
  - **`READ COMMITTED`** *(default)*: Tiap perintah lihat snapshot terbaru; masih bisa kena *non-repeatable read*, *phantom*, *lost update*, *write skew*.
  - **`REPEATABLE READ`:** 1 snapshot tetap sejak perintah pertama; mencegah *non-repeatable*, *phantom*, dan *lost update* (`40001`), **tetapi TIDAK mencegah *write skew*** (menulis baris berbeda berdasar bacaan yang sama).
  - **`SERIALIZABLE` (SSI):** Mencegah semua anomali termasuk *write skew* (error `40001` → **aplikasi wajib *retry* seluruh transaksi**).
- **Locking, MVCC, & Perbaikan Trigger:**
  - `UPDATE`/`DELETE`/`SELECT ... FOR UPDATE` mengunci baris sampai `COMMIT`/`ROLLBACK`; `SELECT` biasa tidak pernah menunggu (berkat **MVCC** *multi-version rows*).
  - ***Deadlock* (`40P01`):** Saling tunggu siklik; cegah dengan mengunci **dalam urutan ID yang selalu sama** dan transaksi singkat (+ *retry*).
  - `NOWAIT` langsung gagal (`55P03`); `SKIP LOCKED` lewati baris terkunci (bagus untuk antrean kerja).
  - **Menutup *race condition* trigger Week 12:** Kunci baris induk pelanggan (`PERFORM 1 FROM customer WHERE customer_id = NEW.customer_id FOR UPDATE;`) atau pakai `SERIALIZABLE`.

---

## 6. Week 14 — Arsitektur *Client–Server* & *Data Warehousing*

- **Arsitektur & Koneksi:**
  - *Centralised* (1 mesin) vs *Two-tier* (klien LAN tepercaya) vs *Three-tier* (browser/HP tidak tepercaya → server API + ***connection pool*** seperti `psycopg_pool` / `PgBouncer` karena PostgreSQL memakai 1 proses per koneksi).
  - Aturan bisnis: integritas data di DB, *workflow* di aplikasi, aturan kritis di keduanya.
- **Keamanan Aplikasi & Server:**
  - **Cegah *SQL Injection*:** Jangan pernah pakai f-string/`+` untuk nilai! Wajib pakai *parameterized query* (`%s` di `psycopg 3`). Nama tabel/kolom pakai *whitelist* atau `psycopg.sql`.
  - ***Least Privilege*:** Aplikasi pakai role terbatas (bukan `postgres`). Ingat: wajib `GRANT USAGE ON SCHEMA`; `GRANT ... ON ALL TABLES` tidak mencakup tabel baru; pakai `VIEW` untuk menyembunyikan kolom sensitif.
- **OLTP vs OLAP & *Data Warehouse*:**
  - **OLTP** (operasional harian, 3NF, transaksi kecil cepat, kondisi terkini) vs **OLAP** (analitik, *Star Schema*, pindai jutaan baris, histori bertahun-tahun).
  - *Data Warehouse* (Inmon): ***Subject-oriented, Integrated, Time-variant, Non-volatile***.
  - **ETL vs ELT:** Bersihkan teks (`trim`, `initcap`), petakan `NULL` → `'Unknown'`, cegah duplikasi baris fakta dari `1:N`, dan wajib **rekonsiliasi** jumlah baris & uang setelah load.
- ***Star Schema* & Query OLAP:**
  - Desain Kimball: Proses bisnis → ***Grain*** (pilih butir paling rinci!) → Dimensi (pakai ***surrogate key***) → *Measures* (*additive* seperti `amount`). *Default* ke *Star Schema* (bukan *Snowflake*).
  - Operasi kubus: *Roll-up*, *Drill-down*, *Slice*, *Dice*, *Pivot* (`SUM(...) FILTER (WHERE ...)`).
  - **`ROLLUP (a, b)`** ($n+1$, hierarki) vs **`CUBE (a, b)`** ($2^n$, semua kombinasi) vs **`GROUPING SETS`**. Pakai **`GROUPING(col) = 1`** untuk mengenali baris subtotal (jangan `IS NULL`).
  - Akhiri setiap ETL dengan `REFRESH MATERIALIZED VIEW` untuk tabel ringkasan dashboard. DB analitik sering memakai ***column store*** (cepat baca sedikit kolom dari banyak baris & kompresi tinggi).

