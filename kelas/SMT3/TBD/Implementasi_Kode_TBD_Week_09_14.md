# Implementasi Kode Lengkap TBD (Week 9 – Week 14)

> **Catatan Penggunaan:** Kumpulan kode di bawah menggunakan dialek **PostgreSQL** (dengan skema `sakila` / `sakila-lite` dan `dw`) serta **Python (`psycopg 3`)** sesuai materi Week 9–14. Setiap bagian berisi **penjelasan singkat** diikuti **contoh kode siap pakai**.

---

## Week 9: DDL, *Integrity Constraints*, dan DML

### 9.1–9.2 Memetakan EER (*Supertype/Subtype* & *Weak Entity*) ke Tabel
- **Penjelasan:** Hierarki *supertype/subtype* (misal `staff_member` $\rightarrow$ `cashier` & `manager`) paling aman dan rapi dipetakan memakai tabel terpisah untuk induk dan tiap anak (**Class Table Inheritance**), di mana PK anak juga sekaligus menjadi FK ke induk. Sementara itu, **Weak Entity** memakai *composite PK* gabungan `(PK_induk, nomor_urut)` dengan `ON DELETE CASCADE`.

```sql
CREATE SCHEMA IF NOT EXISTS sakila;
SET search_path TO sakila;

-- 1. Pemetaan Supertype / Subtype (1 tabel induk + tabel tiap subtype)
CREATE TABLE person (
    person_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name   TEXT NOT NULL,
    email       TEXT UNIQUE
);

CREATE TABLE employee_detail (
    person_id   INTEGER PRIMARY KEY REFERENCES person(person_id) ON DELETE CASCADE,
    hire_date   DATE NOT NULL DEFAULT CURRENT_DATE,
    salary      NUMERIC(10, 2) NOT NULL CHECK (salary > 0)
);

CREATE TABLE member_detail (
    person_id   INTEGER PRIMARY KEY REFERENCES person(person_id) ON DELETE CASCADE,
    tier        TEXT NOT NULL CHECK (tier IN ('Silver', 'Gold', 'Platinum'))
);

-- 2. Pemetaan Weak Entity (contoh: episode bergantung penuh pada series)
CREATE TABLE series (
    series_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title       TEXT NOT NULL
);

CREATE TABLE episode (
    series_id   INTEGER NOT NULL REFERENCES series(series_id) ON DELETE CASCADE,
    episode_no  SMALLINT NOT NULL CHECK (episode_no > 0),
    ep_title    TEXT NOT NULL,
    PRIMARY KEY (series_id, episode_no) -- Composite PK
);
```

**Kemungkinan Output (`psql`):**
```text
CREATE SCHEMA
SET
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
```

### 9.3–9.5 DDL, *Integrity Constraints*, & *Referential Actions*
- **Penjelasan:** Tipe data wajib presisi (`NUMERIC(5,2)` untuk uang, bukan `FLOAT`). *Constraint* diberi nama eksplisit (`CONSTRAINT ...`). Untuk `CHECK` pada kolom opsional, ingat bahwa `NULL` membuat ekspresi bernilai `UNKNOWN` sehingga **lolos `CHECK`**—tambahkan `NOT NULL` bila wajib terisi. Pilih `ON DELETE` secara sadar sesuai aturan bisnis.

```sql
-- Membuat tabel induk lebih dulu, baru tabel anak
CREATE TABLE language (
    language_id SMALLINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(20) NOT NULL UNIQUE
);

CREATE TABLE film (
    film_id     INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title       VARCHAR(255) NOT NULL,
    language_id SMALLINT NOT NULL,
    length      SMALLINT,
    rental_rate NUMERIC(5, 2) NOT NULL DEFAULT 4.99,
    CONSTRAINT film_length_ck CHECK (length > 0), -- Jika length NULL, tetap lolos CHECK!
    CONSTRAINT film_rate_ck   CHECK (rental_rate >= 0),
    CONSTRAINT film_lang_fk   FOREIGN KEY (language_id)
        REFERENCES language(language_id)
        ON DELETE RESTRICT    -- Tolak hapus bahasa yang masih dipakai film
        ON UPDATE CASCADE
);

-- UNIQUE NULLS NOT DISTINCT (PostgreSQL 15+): hanya boleh ada maks 1 baris bernilai NULL
CREATE TABLE customer (
    customer_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    store_id    SMALLINT NOT NULL,
    first_name  VARCHAR(45) NOT NULL,
    last_name   VARCHAR(45) NOT NULL,
    email       VARCHAR(100),
    active      BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT customer_email_uq UNIQUE NULLS NOT DISTINCT (email)
);

-- Tabel anak dengan contoh berbagai ON DELETE dan Soft Delete
CREATE TABLE rental (
    rental_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customer(customer_id) ON DELETE RESTRICT,
    rental_date TIMESTAMPTZ NOT NULL DEFAULT now(),
    return_date TIMESTAMPTZ,
    CONSTRAINT rental_dates_ck CHECK (return_date IS NULL OR return_date >= rental_date)
);

-- Mengubah skema yang sudah berisi data dengan aman:
-- 1) Cek pelanggar dulu -> 2) Perbaiki datanya -> 3) Pasang constraint
SELECT film_id FROM film WHERE length IS NULL;
UPDATE film SET length = 90 WHERE length IS NULL;
ALTER TABLE film ALTER COLUMN length SET NOT NULL;

-- Pola Soft Delete (nonaktifkan data tanpa menghapus baris & tanpa merusak FK)
UPDATE customer SET active = FALSE WHERE customer_id = 3;
```

**Kemungkinan Output (`psql`):**
```text
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
 film_id
---------
      22
(1 row)

UPDATE 1
ALTER TABLE
UPDATE 1
```

### 9.6 DML (`INSERT`, `Upsert`, `UPDATE`, `DELETE`) & *Negative Testing*
- **Penjelasan:** Selalu sebutkan nama kolom saat `INSERT`, gunakan `RETURNING` untuk mengambil ID baru, gunakan `ON CONFLICT` untuk *upsert*, dan uji aturan skema dengan *negative test* untuk memastikan data buruk ditolak dengan kode `SQLSTATE` yang tepat.

```sql
-- 1. INSERT aman + banyak baris + RETURNING
INSERT INTO language (name) VALUES ('Indonesian'), ('Korean') RETURNING language_id, name;

-- 2. Upsert (Insert baru, atau tambah counter jika film_id sudah ada)
CREATE TABLE film_stat (
    film_id INTEGER PRIMARY KEY REFERENCES film(film_id) ON DELETE CASCADE,
    plays   INTEGER NOT NULL DEFAULT 0
);

INSERT INTO film_stat (film_id, plays) VALUES (1, 1)
ON CONFLICT (film_id) DO UPDATE
SET plays = film_stat.plays + EXCLUDED.plays;

-- 3. UPDATE aman (selalu cek kondisi WHERE pakai SELECT lebih dulu!)
SELECT * FROM film WHERE language_id = 1;
UPDATE film SET rental_rate = rental_rate * 1.10 WHERE language_id = 1;

-- 4. Negative Tests (jalankan satu per satu di luar BEGIN..COMMIT!)
-- Harus gagal SQLSTATE 23502 (not_null_violation):
INSERT INTO customer (store_id, first_name, last_name) VALUES (1, NULL, 'Tes');
-- Harus gagal SQLSTATE 23514 (check_violation):
INSERT INTO film (title, language_id, length, rental_rate) VALUES ('Rusak', 1, -10, 2.99);
-- Harus gagal SQLSTATE 23503 (foreign_key_violation):
INSERT INTO rental (customer_id) VALUES (99999);
```

**Kemungkinan Output (`psql`):**
```text
 language_id |    name
-------------+------------
           4 | Indonesian
           5 | Korean
(2 rows)

INSERT 0 2
CREATE TABLE
INSERT 0 1
UPDATE 10

-- Negative Test 1:
ERROR:  null value in column "first_name" of relation "customer" violates not-null constraint
DETAIL:  Failing row contains (1, 1, null, Tes, null, t).   -- SQLSTATE 23502

-- Negative Test 2:
ERROR:  new row for relation "film" violates check constraint "film_length_ck"  -- SQLSTATE 23514

-- Negative Test 3:
ERROR:  insert or update on table "rental" violates foreign key constraint "rental_customer_id_fkey"
DETAIL:  Key (customer_id)=(99999) is not present in table "customer".        -- SQLSTATE 23503
```

---

## Week 10: *Joins*, Operasi Himpunan, Semantik `NULL`, dan Agregasi

### 10.2 *Cross Join*, *Inner Join*, & *Self-Join*
- **Penjelasan:** Gunakan `JOIN ... ON` atau `USING` (hindari `NATURAL JOIN` karena rawan rusak diam-diam jika ada kolom baru bernama sama). Pada *self-join*, pakai `<` (`a.film_id < b.film_id`) agar setiap pasangan unik hanya muncul satu kali.

```sql
-- 1. CROSS JOIN: semua kombinasi customer x store
SELECT c.first_name, s.store_id
FROM customer c
CROSS JOIN store s;

-- 2. INNER JOIN berantai (pakai ON dan alias)
SELECT r.rental_id, c.first_name, f.title
FROM rental r
JOIN customer c  ON c.customer_id = r.customer_id
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film f      ON f.film_id = i.film_id;

-- 3. SELF-JOIN: pasangan film berbeda dengan rating & harga sewa sama (tanpa duplikat bolak-balik)
SELECT a.title AS film_1, b.title AS film_2, a.rating, a.rental_rate
FROM film a
JOIN film b ON a.rating = b.rating
           AND a.rental_rate = b.rental_rate
           AND a.film_id < b.film_id;
```

**Kemungkinan Output:**
```text
-- 1. CROSS JOIN (12 customer x 2 store = 24 baris)
 first_name | store_id
------------+----------
 MARY       |        1
 MARY       |        2
 ...
(24 rows)

-- 2. INNER JOIN berantai
 rental_id | first_name |     title
-----------+------------+----------------
         1 | MARY       | ACADEMY DINOSAUR
         2 | PATRICIA   | ACE GOLDFINGER
...

-- 3. SELF-JOIN (setiap pasangan unik muncul 1x)
      film_1      |      film_2      | rating | rental_rate
------------------+------------------+--------+-------------
 ACADEMY DINOSAUR | ADAPTATION HOLES | PG     |        0.99
 ...
(12 rows)
```

### 10.3 *Outer Joins* (`LEFT`, `FULL`) dan *Anti-Join*
- **Penjelasan:** `LEFT JOIN` mempertahankan baris tabel kiri yang tidak punya pasangan. Untuk memfilter tabel kanan tanpa mengubah `LEFT JOIN` jadi `INNER JOIN`, letakkan syaratnya di klausa `ON`. Gunakan `COUNT(kolom_pk)` (bukan `COUNT(*)`) agar baris tak berpasangan dihitung `0`.

```sql
-- 1. Anti-Join: pelanggan yang belum pernah menyewa sama sekali
SELECT c.customer_id, c.first_name
FROM customer c
LEFT JOIN rental r ON r.customer_id = c.customer_id
WHERE r.rental_id IS NULL;

-- 2. Filter tabel kanan diletakkan di ON + COUNT(pk) agar yang 0 sewa tetap tampil sebagai 0
SELECT c.customer_id, c.first_name, COUNT(r.rental_id) AS jml_sewa_oktober
FROM customer c
LEFT JOIN rental r
       ON r.customer_id = c.customer_id
      AND r.rental_date >= '2026-10-01'
GROUP BY c.customer_id, c.first_name;

-- 3. FULL JOIN untuk audit data yatim di kedua sisi sekaligus
SELECT f.title, cat.name AS category_name
FROM film f
FULL JOIN film_category fc ON fc.film_id = f.film_id
FULL JOIN category cat     ON cat.category_id = fc.category_id
WHERE f.film_id IS NULL OR cat.category_id IS NULL;
```

**Kemungkinan Output:**
```text
-- 1. Anti-Join
 customer_id | first_name
-------------+------------
          12 | NOVI
(1 row)

-- 2. LEFT JOIN + filter di ON (Novi tetap tampil dengan 0)
 customer_id | first_name | jml_sewa_oktober
-------------+------------+------------------
           1 | MARY       |                3
          12 | NOVI       |                0
...

-- 3. FULL JOIN audit data yatim
        title        | category_name
---------------------+---------------
 AMELIE HELLFIGHTERS | NULL
 NULL                | Music
(2 rows)
```

### 10.4 Semantik `NULL` (*Three-Valued Logic*)
- **Penjelasan:** Jangan pernah menulis `= NULL` atau `<> NULL` (hasilnya `UNKNOWN`). Gunakan `IS NULL`, `COALESCE` untuk nilai pengganti, `NULLIF` untuk mencegah pembagian nol, dan `IS DISTINCT FROM` jika ingin membandingkan dua kolom yang mungkin `NULL`.

```sql
SELECT first_name,
       COALESCE(email, 'Belum Ada Email') AS email_tampil
FROM customer
WHERE email IS NULL;

-- Mencegah division by zero dengan NULLIF
SELECT customer_id,
       SUM(amount) / NULLIF(COUNT(rental_id), 0) AS rata_per_sewa
FROM payment
GROUP BY customer_id;

-- Membandingkan nilai termasuk NULL secara aman
SELECT * FROM film WHERE rating IS DISTINCT FROM 'PG';
```

**Kemungkinan Output:**
```text
-- 1. Pelanggan tanpa email
 first_name |  email_tampil
------------+-----------------
 LINDA      | Belum Ada Email
 BARBARA    | Belum Ada Email
(2 rows)

-- 2. Rata-rata per sewa (aman jika count = 0 -> hasilnya NULL, tidak error divide by zero)
 customer_id | rata_per_sewa
-------------+---------------
           1 |          3.99
          12 |          NULL
```

### 10.5 Operasi Himpunan (`UNION`, `INTERSECT`, `EXCEPT`)
- **Penjelasan:** Kedua `SELECT` harus punya **jumlah kolom sama** dan **tipe data kompatibel**. `UNION ALL` tidak membuang duplikat (jauh lebih cepat). `EXCEPT` berguna untuk mencari selisih (misalnya mencari pelanggan tanpa sewa).

```sql
-- 1. UNION ALL: gabungkan semua catatan tanpa membuang duplikat
SELECT first_name, last_name, 'Customer' AS peran FROM customer
UNION ALL
SELECT first_name, last_name, 'Staff'    AS peran FROM staff;

-- 2. INTERSECT: pelanggan yang pernah menyewa di Toko 1 DAN Toko 2
SELECT c.customer_id FROM rental r JOIN inventory i USING (inventory_id) WHERE i.store_id = 1
INTERSECT
SELECT c.customer_id FROM rental r JOIN inventory i USING (inventory_id) WHERE i.store_id = 2;

-- 3. EXCEPT: ID pelanggan yang tidak pernah melakukan transaksi sewa
SELECT customer_id FROM customer
EXCEPT
SELECT customer_id FROM rental;
```

**Kemungkinan Output:**
```text
-- 1. UNION ALL
 first_name | last_name |  peran
------------+-----------+----------
 MARY       | SMITH     | Customer
 ...
 MIKE       | HILLYER   | Staff

-- 2. INTERSECT (misal pelanggan yang pernah sewa di kedua toko)
 customer_id
-------------
           2
           4

-- 3. EXCEPT (pelanggan tanpa sewa)
 customer_id
-------------
          12
(1 row)
```

### 10.6 Agregasi & Menghindari Jebakan *Fan-Out*
- **Penjelasan:** Urutan eksekusi: `FROM` $\rightarrow$ `WHERE` $\rightarrow$ `GROUP BY` $\rightarrow$ `HAVING` $\rightarrow$ `SELECT` $\rightarrow$ `ORDER BY`. Jika menggabungkan dua relasi 1:N sekaligus (misalnya `payment` dan `film_category` pada satu `rental`), angka `SUM` akan tergandakan (*fan-out*). Solusinya: **agregasi dulu per tabel di CTE** sebelum di-join!

```sql
-- Menghitung statistik per toko + kondisional FILTER
SELECT c.store_id,
       COUNT(DISTINCT r.customer_id) AS pelanggan_aktif,
       SUM(p.amount) AS total_omzet,
       SUM(p.amount) FILTER (WHERE p.amount >= 4.00) AS omzet_premium
FROM customer c
JOIN rental r  ON r.customer_id = c.customer_id
JOIN payment p ON p.rental_id = r.rental_id
GROUP BY c.store_id
HAVING SUM(p.amount) > 20;

-- Mencegah FAN-OUT: agregasi rental & payment terpisah sebelum di-JOIN ke customer
WITH rental_cnt AS (
    SELECT customer_id, COUNT(*) AS total_sewa FROM rental GROUP BY customer_id
),
pay_sum AS (
    SELECT customer_id, SUM(amount) AS total_bayar FROM payment GROUP BY customer_id
)
SELECT c.customer_id, c.first_name,
       COALESCE(rc.total_sewa, 0)  AS total_sewa,
       COALESCE(ps.total_bayar, 0) AS total_bayar
FROM customer c
LEFT JOIN rental_cnt rc USING (customer_id)
LEFT JOIN pay_sum ps    USING (customer_id);
```

**Kemungkinan Output:**
```text
-- 1. Statistik per toko + FILTER
 store_id | pelanggan_aktif | total_omzet | omzet_premium
----------+-----------------+-------------+---------------
        1 |               6 |       74.82 |         34.93
        2 |               5 |       56.74 |         24.95
(2 rows)

-- 2. Hasil bebas fan-out (angka tepat sesuai sumber)
 customer_id | first_name | total_sewa | total_bayar
-------------+------------+------------+-------------
           1 | MARY       |          5 |       19.95
          12 | NOVI       |          0 |        0.00
...
```

---

## Week 11: *Subqueries*, CTE, *Window Functions*, dan *Views*

### 11.1 *Subquery* (`IN`, `EXISTS`, dan Jebakan `NOT IN` + `NULL`)
- **Penjelasan:** **Jangan gunakan `NOT IN`** jika *subquery* berpotensi mengembalikan satu saja nilai `NULL` (karena seluruh hasil menjadi kosong!). Selalu gunakan **`NOT EXISTS`** yang aman terhadap `NULL`.

```sql
-- 1. Scalar subquery: film dengan harga sewa di atas rata-rata semua film
SELECT title, rental_rate
FROM film
WHERE rental_rate > (SELECT AVG(rental_rate) FROM film);

-- 2. Correlated NOT EXISTS (aman terhadap NULL, menggantikan NOT IN)
SELECT f.film_id, f.title
FROM film f
WHERE NOT EXISTS (
    SELECT 1 FROM inventory i WHERE i.film_id = f.film_id
);
```

**Kemungkinan Output:**
```text
-- 1. Film di atas rata-rata rental_rate (misal avg = 2.99)
      title       | rental_rate
------------------+-------------
 ACE GOLDFINGER   |        4.99
 AFRICAN EGG      |        4.99
...

-- 2. Film tanpa salinan di inventory
 film_id |     title
---------+----------------
      22 | PENGABDI SETAN
(1 row)
```

### 11.2 CTE (`WITH`) & CTE Rekursif (`WITH RECURSIVE`)
- **Penjelasan:** CTE membuat query kompleks terbaca rapi dari atas ke bawah. `WITH RECURSIVE` memiliki **3 bagian wajib**: *Anchor* $\rightarrow$ `UNION ALL` $\rightarrow$ *Recursive part* + kondisi berhenti (`WHERE`).

```sql
-- 1. CTE bertahap: pelanggan yang belanjanya di atas rata-rata tokonya
WITH customer_total AS (
    SELECT c.customer_id, c.store_id, c.first_name,
           COALESCE(SUM(p.amount), 0) AS total
    FROM customer c
    LEFT JOIN payment p ON p.customer_id = c.customer_id
    GROUP BY c.customer_id, c.store_id, c.first_name
),
store_avg AS (
    SELECT store_id, AVG(total) AS avg_total
    FROM customer_total
    GROUP BY store_id
)
SELECT ct.store_id, ct.first_name, ct.total, ROUND(sa.avg_total, 2) AS rata_toko
FROM customer_total ct
JOIN store_avg sa ON sa.store_id = ct.store_id
WHERE ct.total > sa.avg_total;

-- 2. CTE Rekursif: membuat deret tanggal 1-30 September (cari hari tanpa sewa)
WITH RECURSIVE calendar (day) AS (
    SELECT DATE '2026-09-01'           -- anchor
    UNION ALL
    SELECT day + 1 FROM calendar       -- recursive part
    WHERE day < DATE '2026-09-30'      -- termination
)
SELECT c.day, COUNT(r.rental_id) AS jml_rental
FROM calendar c
LEFT JOIN rental r ON r.rental_date::date = c.day
GROUP BY c.day
HAVING COUNT(r.rental_id) = 0;

-- 3. CTE Rekursif: menelusuri pohon kategori (category_tree)
WITH RECURSIVE tree_path (node_id, name, depth, path) AS (
    SELECT node_id, name, 0, name::text
    FROM category_tree WHERE parent_id IS NULL
    UNION ALL
    SELECT t.node_id, t.name, tp.depth + 1, tp.path || ' > ' || t.name
    FROM category_tree t
    JOIN tree_path tp ON t.parent_id = tp.node_id
)
SELECT depth, name, path FROM tree_path ORDER BY path;
```

**Kemungkinan Output:**
```text
-- 1. Pelanggan di atas rata-rata tokonya
 store_id | first_name | total | rata_toko
----------+------------+-------+-----------
        1 | MARY       | 19.95 |     11.68
...

-- 2. Hari tanpa sewa (September)
    day     | jml_rental
------------+------------
 2026-09-04 |          0
 2026-09-12 |          0
...

-- 3. Hierarki pohon kategori
 depth |    name    |             path
-------+------------+------------------------------
     0 | Fiction    | Fiction
     1 | Sci-Fi     | Fiction > Sci-Fi
     2 | Cyberpunk  | Fiction > Sci-Fi > Cyberpunk
```

### 11.3 *Window Functions*
- **Penjelasan:** *Window function* tidak menciutkan baris seperti `GROUP BY`. Karena `WHERE` dieksekusi sebelum *window function*, pola **Top-N per grup** wajib membungkus peringkat di dalam CTE dulu baru difilter di luar. Untuk *running total* baris demi baris, pakai `ROWS BETWEEN`, bukan default `RANGE`.

```sql
-- 1. Top-2 film terlama per rating (wajib pakai CTE + NULLS LAST)
WITH ranked_films AS (
    SELECT rating, title, length,
           ROW_NUMBER() OVER (PARTITION BY rating ORDER BY length DESC NULLS LAST, title) AS rn,
           RANK()       OVER (PARTITION BY rating ORDER BY length DESC NULLS LAST) AS rnk,
           DENSE_RANK() OVER (PARTITION BY rating ORDER BY length DESC NULLS LAST) AS dense_rnk
    FROM film
)
SELECT rating, title, length, rn, rnk, dense_rnk
FROM ranked_films
WHERE rn <= 2;

-- 2. Running total ketat per baris (ROWS) + LAG jarak sewa + Share of Total
SELECT customer_id,
       payment_id,
       payment_date,
       amount,
       SUM(amount) OVER (
           PARTITION BY customer_id
           ORDER BY payment_date, payment_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total,
       payment_date::date - LAG(payment_date::date) OVER (
           PARTITION BY customer_id ORDER BY payment_date, payment_id
       ) AS selisih_hari,
       ROUND(100.0 * amount / SUM(amount) OVER (), 2) AS persen_dari_total
FROM payment;
```

**Kemungkinan Output:**
```text
-- 1. Top-2 film terlama per rating (perhatikan beda rn, rnk, dense_rnk saat durasi sama)
 rating |      title       | length | rn | rnk | dense_rnk
--------+------------------+--------+----+-----+-----------
 PG     | FILM A           |    180 |  1 |   1 |         1
 PG     | FILM B           |    180 |  2 |   1 |         1
 G      | FILM C           |    150 |  1 |   1 |         1
 G      | FILM D           |    120 |  2 |   2 |         2

-- 2. Running total ketat (ROWS) + LAG + Share of total
 customer_id | payment_id | payment_date | amount | running_total | selisih_hari | persen_dari_total
-------------+------------+--------------+--------+---------------+--------------+-------------------
           1 |          1 | 2026-09-01   |   2.99 |          2.99 |         NULL |              2.27
           1 |          4 | 2026-09-05   |   4.99 |          7.98 |            4 |              3.79
```

### 11.4 *View* & *Materialized View*
- **Penjelasan:** *View* hanya menyimpan query (selalu *real-time*). `WITH CHECK OPTION` mencegah ubahan lewat *view* melanggar filter `WHERE` *view* tersebut. *Materialized View* menyimpan hasil secara fisik agar sangat cepat dibaca dan diperbarui via `REFRESH`.

```sql
-- 1. View ber-filter dengan WITH CHECK OPTION
CREATE OR REPLACE VIEW store1_customer AS
SELECT customer_id, store_id, first_name, last_name
FROM customer
WHERE store_id = 1
WITH CHECK OPTION; -- Menolak UPDATE store_id = 2 lewat view ini!

-- 2. Materialized View + Refresh Concurrently (wajib punya UNIQUE INDEX)
CREATE MATERIALIZED VIEW mv_customer_summary AS
SELECT c.customer_id, c.first_name, COALESCE(SUM(p.amount), 0) AS total_spent
FROM customer c
LEFT JOIN payment p USING (customer_id)
GROUP BY c.customer_id, c.first_name;

CREATE UNIQUE INDEX mv_cust_sum_pk ON mv_customer_summary (customer_id);

-- Perbarui data tanpa memblokir pembaca:
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_customer_summary;
```

**Kemungkinan Output (`psql`):**
```text
CREATE VIEW
-- Jika mencoba: UPDATE store1_customer SET store_id = 2 WHERE customer_id = 1;
ERROR:  new row violates check option for view "store1_customer"  -- SQLSTATE 44000

SELECT 12   -- CREATE MATERIALIZED VIEW (menyimpan 12 baris secara fisik)
CREATE INDEX
REFRESH MATERIALIZED VIEW
```

### 11.5 Satu Pertanyaan, Empat Cara (Pelanggan yang Belum Pernah Sewa)
- **Penjelasan:** Masalah yang sama bisa ditulis dengan *Anti-Join*, *Correlated Subquery*, *Set Operation*, maupun *Window/CTE*—pilih yang paling jelas dan cepat di `EXPLAIN`.

```sql
-- Cara 1: LEFT JOIN Anti-Join
SELECT c.customer_id, c.first_name FROM customer c
LEFT JOIN rental r USING (customer_id) WHERE r.rental_id IS NULL;

-- Cara 2: NOT EXISTS
SELECT c.customer_id, c.first_name FROM customer c
WHERE NOT EXISTS (SELECT 1 FROM rental r WHERE r.customer_id = c.customer_id);

-- Cara 3: EXCEPT
SELECT customer_id FROM customer EXCEPT SELECT customer_id FROM rental;

-- Cara 4: LEFT JOIN + GROUP BY + HAVING
SELECT c.customer_id, c.first_name FROM customer c
LEFT JOIN rental r USING (customer_id)
GROUP BY c.customer_id, c.first_name HAVING COUNT(r.rental_id) = 0;
```

**Kemungkinan Output (keempat cara memberi hasil sama):**
```text
 customer_id | first_name
-------------+------------
          12 | NOVI
(1 row)
```

---

## Week 12: *Indexing*, `EXPLAIN`, *Function*, dan *Trigger*

### 12.1–12.3 *Indexing* & Membaca `EXPLAIN (ANALYZE, BUFFERS)`
- **Penjelasan:** Foreign key tidak otomatis di-index oleh PostgreSQL. Pada *composite index*, taruh kolom syarat kesamaan (`=`) paling kiri dan rentang/urutan (`>=`, `ORDER BY`) di sebelah kanan. Bungkus `EXPLAIN ANALYZE` untuk perintah ubah data dengan `BEGIN ... ROLLBACK` agar data tidak rusak.

```sql
-- 1. Indeks pada Foreign Key + Composite Index (kolom '=' di kiri, rentang di kanan)
CREATE INDEX rental_cust_date_idx ON rental (customer_id, rental_date);

-- 2. Expression Index (fungsi wajib IMMUTABLE) & Prefix LIKE Index
CREATE INDEX cust_lower_email_idx ON customer (lower(email));
CREATE INDEX cust_name_pattern_idx ON customer (first_name text_pattern_ops);

-- Perbarui statistik planner setelah buat indeks / muat banyak data
ANALYZE rental;
ANALYZE customer;

-- 3. Menguji query dengan EXPLAIN ANALYZE secara aman
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM rental
WHERE customer_id = 5 AND rental_date >= '2026-09-01'
ORDER BY rental_date;
ROLLBACK;
```

**Kemungkinan Output (`EXPLAIN ANALYZE`):**
```text
CREATE INDEX
CREATE INDEX
CREATE INDEX
ANALYZE
ANALYZE
BEGIN
                                QUERY PLAN
---------------------------------------------------------------------------
 Index Scan using rental_cust_date_idx on rental  (cost=0.43..12.85 rows=5 width=36)
   (actual time=0.042..0.058 rows=5 loops=1)
   Index Cond: ((customer_id = 5) AND (rental_date >= '2026-09-01'::timestamptz))
   Buffers: shared hit=4
 Planning Time: 0.185 ms
 Execution Time: 0.089 ms
ROLLBACK
```
*(Bandingkan dengan `Seq Scan` tanpa indeks yang bisa membaca ribuan halaman `Buffers` dan membuang jutaan baris).*

### 12.4 *Function* & *Procedure*
- **Penjelasan:** *Function* mengembalikan nilai (`SELECT fn(...)`) dan wajib jujur soal label volatilitas (`IMMUTABLE` jika murni hitungan tanpa baca tabel, `STABLE` jika baca tabel). *Procedure* menjalankan aksi transaksi dan dipanggil via `CALL`.

```sql
-- 1. Function SQL murni (STABLE karena membaca tabel)
CREATE OR REPLACE FUNCTION customer_total_spent(p_cust_id INTEGER)
RETURNS NUMERIC(10, 2)
LANGUAGE sql
STABLE
AS $$
    SELECT COALESCE(SUM(amount), 0.00)
    FROM payment
    WHERE customer_id = p_cust_id;
$$;

SELECT customer_id, first_name, customer_total_spent(customer_id)
FROM customer;

-- 2. Procedure PL/pgSQL untuk pengembalian film + cek IF NOT FOUND
CREATE OR REPLACE PROCEDURE return_rental(p_rental_id INTEGER)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE rental
    SET return_date = now()
    WHERE rental_id = p_rental_id AND return_date IS NULL;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Rental % tidak ditemukan atau sudah dikembalikan', p_rental_id;
    END IF;
    RAISE NOTICE 'Rental % berhasil dikembalikan', p_rental_id;
END;
$$;

CALL return_rental(1);
```

**Kemungkinan Output (`psql`):**
```text
CREATE FUNCTION
 customer_id | first_name | customer_total_spent
-------------+------------+----------------------
           1 | MARY       |                19.95
          12 | NOVI       |                 0.00
...

CREATE PROCEDURE
NOTICE:  Rental 1 berhasil dikembalikan
CALL
-- Jika dipanggil lagi untuk rental yang sudah kembali:
ERROR:  Rental 1 tidak ditemukan atau sudah dikembalikan
```

### 12.5 *Trigger* (`BEFORE` Normalisasi, `AFTER` Audit, & Validasi Lintas-Baris)
- **Penjelasan:** Gunakan `BEFORE` trigger untuk merapikan isi `NEW` (mencegah *infinite recursion* dari `UPDATE` ulang di dalam `AFTER`), dan `AFTER` trigger untuk *audit log*. Aturan lintas-baris seperti maksimal 3 sewa aktif butuh trigger.

```sql
-- 1. BEFORE Trigger: normalisasi nama & email pelanggan sebelum disimpan
CREATE OR REPLACE FUNCTION customer_normalise()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.first_name := upper(trim(NEW.first_name));
    NEW.last_name  := upper(trim(NEW.last_name));
    IF NEW.email IS NOT NULL THEN
        NEW.email := lower(trim(NEW.email));
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_customer_normalise
BEFORE INSERT OR UPDATE ON customer
FOR EACH ROW EXECUTE FUNCTION customer_normalise();

-- 2. AFTER Trigger: mencatat perubahan nilai payment ke tabel audit
CREATE TABLE payment_audit (
    audit_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    op         TEXT NOT NULL,
    payment_id INTEGER NOT NULL,
    old_amount NUMERIC(5,2),
    new_amount NUMERIC(5,2),
    changed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION log_payment_change()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO payment_audit (op, payment_id, old_amount, new_amount)
    VALUES (TG_OP, COALESCE(NEW.payment_id, OLD.payment_id), OLD.amount, NEW.amount);
    RETURN NULL; -- nilai return AFTER trigger diabaikan
END;
$$;

CREATE TRIGGER trg_payment_audit
AFTER INSERT OR UPDATE OR DELETE ON payment
FOR EACH ROW EXECUTE FUNCTION log_payment_change();
```

**Kemungkinan Output (efek saat `INSERT`/`UPDATE` dijalankan):**
```text
CREATE FUNCTION
CREATE TRIGGER
CREATE TABLE
CREATE FUNCTION
CREATE TRIGGER

-- Jika kita INSERT customer (' budi ', ' santoso ', ' BUDI@MAIL.ID '):
-- BEFORE trigger otomatis merapikannya menjadi ('BUDI', 'SANTOSO', 'budi@mail.id')!

-- Jika kita UPDATE payment SET amount = 5.99 WHERE payment_id = 1 (sebelumnya 2.99):
-- Isi tabel payment_audit otomatis bertambah:
 audit_id |   op   | payment_id | old_amount | new_amount |         changed_at
----------+--------+------------+------------+------------+----------------------------
        1 | UPDATE |          1 |       2.99 |       5.99 | 2026-10-12 09:15:00+07
```

---

## Week 13: *Transactions*, *Isolation Levels*, *Locking*, & MVCC

### 13.1–13.3 Transaksi Dasar, `SAVEPOINT`, & Mengamati Snapshot
- **Penjelasan:** Transaksi menjamin prinsip **ACID** (*all-or-nothing*). `SAVEPOINT` membatalkan sebagian langkah tanpa membatalkan seluruh transaksi. Di SQL, `SET amount = amount + 1` aman dari *lost update* karena dieksekusi atomik di server.

```sql
BEGIN;
    UPDATE account SET balance = balance - 100000 WHERE account_id = 1;
    SAVEPOINT setelah_debit;
    UPDATE account SET balance = balance + 100000 WHERE account_id = 2;
    -- Misal penerima salah, batalkan langkah ke-2 saja:
    -- ROLLBACK TO SAVEPOINT setelah_debit;
COMMIT;
```

**Kemungkinan Output (`psql`):**
```text
BEGIN
UPDATE 1
SAVEPOINT
UPDATE 1
COMMIT
-- Saldo akun 1 berkurang 100.000 dan akun 2 bertambah 100.000 secara atomik.
-- Jika ROLLBACK TO SAVEPOINT setelah_debit dijalankan sebelum COMMIT:
-- akun 1 tetap berkurang 100.000, akun 2 tidak berubah (langkah ke-2 dibatalkan).
```

### 13.4–13.5 *Isolation Levels*, *Row Locking* (`FOR UPDATE`, `SKIP LOCKED`), & *Retry Loop*
- **Penjelasan:** Gunakan `REPEATABLE READ` agar seluruh laporan membaca satu *snapshot* konsisten, atau `SERIALIZABLE` untuk mencegah *write skew*. Saat memakai `READ COMMITTED`, pola baca-lalu-tulis wajib memakai `SELECT ... FOR UPDATE`. Pada antrean (*job queue*), gunakan `FOR UPDATE SKIP LOCKED` agar *worker* paralel tidak saling menunggu atau mengambil baris yang sama.

```sql
-- 1. Mengatur isolation level di awal transaksi (sebelum query pertama!)
BEGIN ISOLATION LEVEL REPEATABLE READ;
    SELECT SUM(amount) FROM payment;
    SELECT COUNT(*)    FROM payment; -- dijamin konsisten dengan query di atasnya
COMMIT;

-- 2. Pola Baca-Lalu-Tulis Aman (cegah Lost Update) & Antrean Paralel (SKIP LOCKED)
BEGIN;
    SELECT inventory_id
    FROM inventory
    WHERE film_id = 1
    ORDER BY inventory_id
    FOR UPDATE SKIP LOCKED
    LIMIT 1;
    -- ... proses penyewaan pada baris yang berhasil dikunci ...
COMMIT;
```

**Pola Wajib Aplikasi Python (`psycopg 3`): *Retry Loop* untuk `40001` (*Serialization Failure*) & `40P01` (*Deadlock*):**
```python
import psycopg
from psycopg import errors

def transfer_aman(conn: psycopg.Connection, from_id: int, to_id: int, nominal: float, tries: int = 5):
    for attempt in range(tries):
        try:
            # Pilih SERIALIZABLE atau REPEATABLE READ sesuai kebutuhan
            with conn.transaction():
                with conn.cursor() as cur:
                    # Selalu kunci baris dalam urutan ID menaik untuk mencegah Deadlock!
                    first_id, second_id = sorted([from_id, to_id])
                    cur.execute(
                        "SELECT account_id FROM account WHERE account_id IN (%s, %s) ORDER BY account_id FOR UPDATE",
                        (first_id, second_id),
                    )
                    cur.execute("UPDATE account SET balance = balance - %s WHERE account_id = %s", (nominal, from_id))
                    cur.execute("UPDATE account SET balance = balance + %s WHERE account_id = %s", (nominal, to_id))
            return attempt + 1
        except (errors.SerializationFailure, errors.DeadlockDetected):
            continue  # transaksi otomatis ter-rollback; ulangi dari awal
    raise RuntimeError("Transaksi gagal setelah batas retry tercapai")
```

**Kemungkinan Output:**
```text
-- SQL 1 (REPEATABLE READ): kedua SELECT membaca snapshot yang sama persis meski ada COMMIT lain di tengah.
-- SQL 2 (SKIP LOCKED): worker paralel langsung mendapat 1 inventory_id bebas tanpa saling tunggu:
 inventory_id
--------------
            1
(1 row)

-- Python transfer_aman():
# Jika tidak ada bentrokan: mengembalikan 1 (sukses pada percobaan pertama).
# Jika sempat kena SQLSTATE 40001 / 40P01 lalu berhasil diulang: mengembalikan 2 (atau lebih).
```

### 13.6 Cek MVCC & Perbaikan *Trigger* Anti-*Race Condition* (Menutup Celah Week 12)
- **Penjelasan:** Di PostgreSQL, `UPDATE` menulis versi baris baru (terlihat dari alamat fisik `ctid` dan ID transaksi `xmin`). Untuk mencegah dua sesi menyisipkan sewa ke-4 secara bersamaan ke pelanggan yang sama, kunci baris induk `customer` memakai `PERFORM ... FOR UPDATE` di dalam fungsi *trigger*!

```sql
-- Cek bukti fisik MVCC (alamat ctid berubah saat UPDATE)
SELECT ctid, xmin, customer_id, first_name FROM customer WHERE customer_id = 1;

-- Trigger anti-race-condition: maksimal 3 sewa aktif per pelanggan
CREATE OR REPLACE FUNCTION rental_check_safe()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    v_open INTEGER;
BEGIN
    IF NEW.return_date IS NULL THEN
        -- Kunci baris induk customer agar dua sesi untuk pelanggan sama mengantre rapi!
        PERFORM 1 FROM customer WHERE customer_id = NEW.customer_id FOR UPDATE;

        SELECT COUNT(*) INTO v_open
        FROM rental
        WHERE customer_id = NEW.customer_id
          AND return_date IS NULL
          AND rental_id IS DISTINCT FROM NEW.rental_id;

        IF v_open >= 3 THEN
            RAISE EXCEPTION 'Pelanggan % sudah mencapai batas 3 sewa aktif', NEW.customer_id
                USING ERRCODE = 'check_violation'; -- SQLSTATE 23514
        END IF;
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_rental_max3
BEFORE INSERT OR UPDATE OF customer_id, return_date ON rental
FOR EACH ROW EXECUTE FUNCTION rental_check_safe();
```

**Kemungkinan Output:**
```text
-- Bukti MVCC sebelum vs sesudah UPDATE pada baris customer_id = 1:
  ctid  | xmin | customer_id | first_name
--------+------+-------------+------------
 (0,1)  |  740 |           1 | MARY       -- sebelum UPDATE
 (0,13) |  755 |           1 | MARY       -- sesudah UPDATE (ctid & xmin berpindah ke versi baru!)

-- Uji Trigger saat 2 sesi bersamaan mendaftarkan sewa ke-3 & ke-4 untuk customer 2:
-- Sesi A (sewa ke-3): INSERT 0 1  (berhasil)
-- Sesi B (sewa ke-4): menunggu Sesi A selesai, lalu ditolak:
ERROR:  Pelanggan 2 sudah mencapai batas 3 sewa aktif  -- SQLSTATE 23514
```

---

## Week 14: Arsitektur *Client–Server*, Keamanan, & *Data Warehousing*

### 14.1–14.2 *Connection Pooling* & Query Aman Anti-*SQL Injection* (`psycopg 3`)
- **Penjelasan:** Buka koneksi via *pool* (bukan buka-tutup koneksi baru tiap *request* HTTP), dan **wajib** pisahkan kode SQL dari nilai input user memakai *placeholder* `%s` (atau `psycopg.sql.Identifier` untuk nama tabel/kolom dinamis dari *whitelist*).

```python
import os
import psycopg
from psycopg import sql
from psycopg_pool import ConnectionPool

# Simpan kredensial di environment variable, bukan hardcoded!
DSN = os.environ["DATABASE_URL"]
pool = ConnectionPool(conninfo=DSN, min_size=2, max_size=10, kwargs={"options": "-c search_path=sakila"})

def cari_pelanggan_aman(email_input: str, sort_col: str = "last_name"):
    # Whitelist wajib jika nama kolom/tabel dipilih dinamis
    allowed_cols = {"first_name", "last_name", "email"}
    if sort_col not in allowed_cols:
        raise ValueError("Kolom pengurutan tidak valid")

    with pool.connection() as conn:
        with conn.cursor() as cur:
            query = sql.SQL(
                "SELECT customer_id, first_name, last_name FROM customer WHERE email = %s ORDER BY {}"
            ).format(sql.Identifier(sort_col))
            # Input user "' OR '1'='1" dikirim terpisah sebagai data murni, aman dari SQL Injection!
            cur.execute(query, (email_input,))
            return cur.fetchall()
```

**Kemungkinan Output (Python):**
```python
# 1. Input normal: cari_pelanggan_aman("mary.smith@sakilacustomer.org")
[(1, 'MARY', 'SMITH')]

# 2. Serangan SQL Injection: cari_pelanggan_aman("' OR '1'='1")
[]   # Aman! Diperlakukan murni sebagai teks pencarian email, bukan logika SQL OR TRUE.

# 3. Nama kolom ilegal: cari_pelanggan_aman("a@b.com", sort_col="1; DROP TABLE customer")
# ValueError: Kolom pengurutan tidak valid
```

### 14.3 Keamanan di Server (*Roles*, *Least Privilege*, & *Default Privileges*)
- **Penjelasan:** Jangan jalankan aplikasi sebagai superuser `postgres`. Beri `USAGE ON SCHEMA` + hak baca/tulis seminimal mungkin, gunakan `VIEW` untuk menyembunyikan kolom sensitif (seperti `email`), dan atur `ALTER DEFAULT PRIVILEGES` agar tabel baru di masa depan ikut ter-`GRANT`.

```sql
CREATE ROLE app_user LOGIN PASSWORD 'rahasia_app_kuat';
CREATE ROLE analyst  LOGIN PASSWORD 'rahasia_analis_kuat';

-- Hak minimal untuk aplikasi kasir (tidak diberi hak DELETE!)
GRANT USAGE ON SCHEMA sakila TO app_user;
GRANT SELECT ON film, category, film_category, inventory, store, customer TO app_user;
GRANT SELECT, INSERT, UPDATE ON rental, payment TO app_user;

-- Hak minimal untuk analis memakai VIEW (tanpa akses ke tabel customer asli yang berisi email)
CREATE OR REPLACE VIEW sakila.customer_directory AS
SELECT customer_id, store_id, first_name, last_name, active FROM sakila.customer;

GRANT USAGE ON SCHEMA dw TO analyst;
GRANT SELECT ON sakila.customer_directory TO analyst;
GRANT SELECT ON ALL TABLES IN SCHEMA dw TO analyst;

-- Pastikan tabel/MV baru di skema dw otomatis terbaca oleh analyst
ALTER DEFAULT PRIVILEGES IN SCHEMA dw GRANT SELECT ON TABLES TO analyst;
```

**Kemungkinan Output (`psql`):**
```text
CREATE ROLE
CREATE ROLE
GRANT
GRANT
GRANT
CREATE VIEW
GRANT
GRANT
GRANT
ALTER DEFAULT PRIVILEGES

-- Jika analyst mencoba SELECT * FROM sakila.customer; (tabel asli):
ERROR:  permission denied for table customer
-- Namun lewat VIEW berhasil: SELECT * FROM sakila.customer_directory; -> (12 rows)
-- Jika app_user mencoba DELETE FROM sakila.payment; -> ERROR: permission denied for table payment
```

### 14.4–14.5 ETL Pembersihan Data & Membangun *Star Schema*
- **Penjelasan:** Pisahkan database laporan ke skema `dw` berbentuk *Star Schema*: **1 Fact Table** di tengah (`fact_rental`) dikelilingi **Dimension Tables** (*surrogate key*, data terdenormalisasi, plus anggota `0 = 'Unknown'`). Saat proses **ETL**, bersihkan teks/NULL, cegah duplikasi kategori (ambil 1 kategori per film), dan lakukan **rekonsiliasi** jumlah baris serta total uang terhadap OLTP sumber.

```sql
CREATE SCHEMA IF NOT EXISTS dw;

-- 1. Dimension Tables (dengan surrogate key + baris 0 untuk 'Unknown')
CREATE TABLE dw.dim_date (
    date_key    INTEGER PRIMARY KEY, -- format YYYYMMDD
    full_date   DATE NOT NULL UNIQUE,
    year_month  CHAR(7) NOT NULL,    -- '2026-09'
    is_weekend  BOOLEAN NOT NULL
);

CREATE TABLE dw.dim_film (
    film_key    INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    film_id     INTEGER NOT NULL,
    title       TEXT NOT NULL,
    category    TEXT NOT NULL,       -- didenormalisasi langsung (Star Schema)
    length_band TEXT NOT NULL        -- nilai turunan: Short / Medium / Long / Unknown
);
INSERT INTO dw.dim_film (film_key, film_id, title, category, length_band)
VALUES (0, -1, 'Unknown', 'Unknown', 'Unknown');

-- 2. Fact Table (grain: 1 baris per transaksi sewa)
CREATE TABLE dw.fact_rental (
    rental_id   INTEGER PRIMARY KEY,
    date_key    INTEGER NOT NULL REFERENCES dw.dim_date(date_key),
    film_key    INTEGER NOT NULL REFERENCES dw.dim_film(film_key),
    store_key   INTEGER NOT NULL,
    amount      NUMERIC(6, 2) NOT NULL, -- additive measure
    rental_days INTEGER,                -- non-additive (lebih tepat pakai AVG)
    is_late     SMALLINT NOT NULL       -- 1 atau 0 (additive)
);

-- 3. Contoh Transformasi ETL ("T" = pembersihan teks, NULL -> Unknown, anti-duplikat M:N)
INSERT INTO dw.dim_film (film_id, title, category, length_band)
SELECT f.film_id,
       COALESCE(initcap(regexp_replace(trim(f.title), '\s+', ' ', 'g')), 'Unknown'),
       COALESCE(MIN(cat.name), 'Unknown') AS primary_category, -- cegah baris ganda film multi-kategori!
       CASE
           WHEN f.length IS NULL THEN 'Unknown'
           WHEN f.length < 60    THEN 'Short'
           WHEN f.length <= 120  THEN 'Medium'
           ELSE 'Long'
       END AS length_band
FROM sakila.film f
LEFT JOIN sakila.film_category fc ON fc.film_id = f.film_id
LEFT JOIN sakila.category cat     ON cat.category_id = fc.category_id
GROUP BY f.film_id, f.title, f.length;

-- 4. Rekonsiliasi Wajib Pasca-Load (jumlah baris & total uang OLTP vs DW harus persis sama!)
SELECT (SELECT COUNT(*) FROM sakila.rental)  AS rows_oltp,
       (SELECT COUNT(*) FROM dw.fact_rental) AS rows_dw,
       (SELECT COALESCE(SUM(amount), 0) FROM sakila.payment) AS uang_oltp,
       (SELECT COALESCE(SUM(amount), 0) FROM dw.fact_rental) AS uang_dw;
```

**Kemungkinan Output:**
```text
-- Hasil ETL dim_film (AFRICAN EGG terhindar dari duplikasi kategori):
INSERT 0 22

-- Hasil Rekonsiliasi (OLTP vs DW wajib identik):
 rows_oltp | rows_dw | uang_oltp | uang_dw
-----------+---------+-----------+---------
        45 |      45 |    131.56 |  131.56
(1 row)
```

### 14.6 Query OLAP (`Pivot`, `ROLLUP`, `CUBE`, `GROUPING()`) & *Materialized View* Ringkasan
- **Penjelasan:** Gunakan `FILTER` untuk mengubah baris bulan menjadi kolom (*Pivot*), `ROLLUP` untuk subtotal hierarkis, `CUBE` untuk semua kombinasi dimensi, serta `GROUPING(col)` agar baris subtotal (`1`) tidak tertukar dengan nilai `NULL` asli dari data.

```sql
-- 1. Pivot OLAP memakai FILTER
SELECT fm.category,
       SUM(f.amount) FILTER (WHERE d.year_month = '2026-09') AS sep_2026,
       SUM(f.amount) FILTER (WHERE d.year_month = '2026-10') AS oct_2026,
       SUM(f.amount) AS total_omzet
FROM dw.fact_rental f
JOIN dw.dim_date d  USING (date_key)
JOIN dw.dim_film fm USING (film_key)
GROUP BY fm.category
ORDER BY total_omzet DESC;

-- 2. ROLLUP + GROUPING() untuk membedakan subtotal dengan NULL asli
SELECT CASE WHEN GROUPING(fm.category) = 1   THEN 'Semua Kategori' ELSE fm.category END AS kategori,
       CASE WHEN GROUPING(d.year_month) = 1  THEN 'Semua Bulan'    ELSE d.year_month END AS bulan,
       SUM(f.amount) AS revenue
FROM dw.fact_rental f
JOIN dw.dim_date d  USING (date_key)
JOIN dw.dim_film fm USING (film_key)
GROUP BY ROLLUP (fm.category, d.year_month);

-- 3. CUBE (menghasilkan seluruh 2^n kombinasi grup: (cat, bln), (cat), (bln), ())
SELECT fm.category, d.year_month, SUM(f.amount) AS revenue
FROM dw.fact_rental f
JOIN dw.dim_date d  USING (date_key)
JOIN dw.dim_film fm USING (film_key)
GROUP BY CUBE (fm.category, d.year_month);

-- 4. Materialized View sebagai tabel ringkasan cepat untuk dashboard (+ langkah akhir ETL)
CREATE MATERIALIZED VIEW dw.mv_revenue_month AS
SELECT d.year_month, fm.category, COUNT(*) AS total_rental, SUM(f.amount) AS revenue
FROM dw.fact_rental f
JOIN dw.dim_date d  USING (date_key)
JOIN dw.dim_film fm USING (film_key)
GROUP BY d.year_month, fm.category;

GRANT SELECT ON dw.mv_revenue_month TO analyst;
-- Jalankan tiap akhir batch ETL:
REFRESH MATERIALIZED VIEW dw.mv_revenue_month;
```

**Kemungkinan Output:**
```text
-- 1. Pivot OLAP
 category | sep_2026 | oct_2026 | total_omzet
----------+----------+----------+-------------
 Action   |    24.95 |    18.96 |       43.91
 Horror   |    14.97 |    12.98 |       27.95
...

-- 2. ROLLUP + GROUPING()
    kategori    |    bulan    | revenue
----------------+-------------+---------
 Action         | 2026-09     |   24.95
 Action         | 2026-10     |   18.96
 Action         | Semua Bulan |   43.91  <-- subtotal per kategori
 ...
 Semua Kategori | Semua Bulan |  131.56  <-- grand total

-- 3. CUBE menghasilkan 4 jenis grup: (category, year_month), (category, NULL), (NULL, year_month), (NULL, NULL)
-- 4. Materialized View:
SELECT 4   -- CREATE MATERIALIZED VIEW (ringkasan siap dibaca cepat)
GRANT
REFRESH MATERIALIZED VIEW
```

