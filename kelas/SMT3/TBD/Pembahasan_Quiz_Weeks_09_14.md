# Soal & Pembahasan Lengkap: Pre-Final Exam Quiz (Weeks 9–14)

> **Konteks:** Teknologi Basis Data (TKIF2203) — PostgreSQL. Setiap soal dimulai dari kondisi tabel awal di bawah (perubahan di satu soal tidak memengaruhi soal berikutnya). *"Two sessions"* berarti dua jendela `psql` (A dan B) berjalan bersamaan pada level default `READ COMMITTED`, kecuali disebutkan lain.

---

## Kasus & Data Awal (`Kursus Data Jogja` — Skema `kursus`)

```sql
CREATE TABLE instructor (
    instr_id INTEGER PRIMARY KEY,
    name     VARCHAR(20) NOT NULL,
    city     VARCHAR(20) NOT NULL
);

CREATE TABLE course (
    course_id INTEGER PRIMARY KEY,
    title     VARCHAR(20) NOT NULL UNIQUE,
    level     VARCHAR(8)  NOT NULL CHECK (level IN ('basic', 'advanced')),
    fee       INTEGER NOT NULL CHECK (fee > 0),      -- thousand rupiah
    seats     INTEGER NOT NULL CHECK (seats > 0),
    instr_id  INTEGER REFERENCES instructor (instr_id) ON DELETE SET NULL -- NULL: not assigned yet
);

CREATE TABLE participant (
    part_id INTEGER PRIMARY KEY,
    name    VARCHAR(20) NOT NULL,
    city    VARCHAR(20),
    email   VARCHAR(40) UNIQUE
);

CREATE TABLE enrollment (
    part_id   INTEGER REFERENCES participant (part_id) ON DELETE CASCADE,
    course_id INTEGER REFERENCES course (course_id),
    enrolled  DATE NOT NULL,
    score     INTEGER CHECK (score BETWEEN 0 AND 100), -- NULL: course still running
    PRIMARY KEY (part_id, course_id)
);
```

### Data Tabel Awal

**`instructor`** (3 baris)

| instr_id | name | city |
| :---: | :--- | :--- |
| 1 | Wulan | Sleman |
| 2 | Yoga | Bantul |
| 3 | Zaki | Kota |

**`course`** (5 baris)

| course_id | title | level | fee | seats | instr_id |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 10 | SQL Dasar | basic | 300 | 3 | 1 |
| 11 | SQL Lanjut | advanced | 450 | 2 | 1 |
| 12 | Python Dasar | basic | 300 | 4 | 2 |
| 13 | Data Viz | advanced | 400 | 3 | `NULL` |
| 14 | Excel Kantor | basic | 200 | 5 | 3 |

**`participant`** (6 baris)

| part_id | name | city | email |
| :---: | :--- | :--- | :--- |
| 1 | Arif | Sleman | arif@mail.id |
| 2 | Bunga | Kota | `NULL` |
| 3 | Cahyo | `NULL` | cahyo@mail.id |
| 4 | Dewi | Sleman | dewi@mail.id |
| 5 | Eko | Bantul | `NULL` |
| 6 | Fitri | Kota | fitri@mail.id |

**`enrollment`** (10 baris)

| part_id | course_id | enrolled | score |
| :---: | :---: | :--- | :---: |
| 1 | 10 | 2026-10-01 | 85 |
| 1 | 11 | 2026-10-15 | 70 |
| 2 | 10 | 2026-10-02 | 60 |
| 2 | 12 | 2026-10-03 | 90 |
| 3 | 10 | 2026-10-02 | 85 |
| 3 | 13 | 2026-10-20 | `NULL` |
| 4 | 11 | 2026-10-16 | `NULL` |
| 4 | 12 | 2026-10-05 | 75 |
| 5 | 12 | 2026-10-06 | 90 |
| 5 | 13 | 2026-10-21 | 55 |

---

## Part A: Soal Singkat (A1–A50)

### Week 9: Tables, Constraints, Data (A1–A8)

**A1.** Which kind of constraint rejects this statement?
```sql
INSERT INTO course VALUES (15, 'Java Dasar', 'beginner', 300, 4, 2);
```
- **Jawaban:** **`CHECK`**
- **Penjelasan:** Nilai `'beginner'` melanggar `CHECK (level IN ('basic', 'advanced'))` (`SQLSTATE 23514`).

**A2.** Which kind of constraint rejects this statement?
```sql
INSERT INTO participant VALUES (7, 'Gilang', NULL, 'arif@mail.id');
```
- **Jawaban:** **`UNIQUE`**
- **Penjelasan:** Email `'arif@mail.id'` sudah dipakai `part_id = 1`, melanggar `email VARCHAR(40) UNIQUE` (`SQLSTATE 23505`).

**A3.** Which kind of constraint rejects this statement?
```sql
INSERT INTO enrollment VALUES (1, 10, '2026-11-01', NULL);
```
- **Jawaban:** **`PRIMARY KEY`**
- **Penjelasan:** Pasangan `(1, 10)` sudah ada di `enrollment`, melanggar `PRIMARY KEY (part_id, course_id)` (`SQLSTATE 23505`).

**A4.** How many rows does `enrollment` have afterwards?
```sql
DELETE FROM participant WHERE part_id = 5;
```
- **Jawaban:** **`8`**
- **Penjelasan:** FK `enrollment.part_id` memakai `ON DELETE CASCADE`. Peserta `5` (Eko) punya `2` baris di `enrollment` (`(5,12)` dan `(5,13)`), jadi `10 - 2 = 8` baris tersisa.

**A5.** Afterwards, how many courses have no instructor?
```sql
DELETE FROM instructor WHERE instr_id = 3;
```
- **Jawaban:** **`2`**
- **Penjelasan:** FK `course.instr_id` memakai `ON DELETE SET NULL`. Menghapus instruktur `3` (Zaki) membuat `course 14` menjadi `NULL`. Ditambah `course 13` yang memang sudah `NULL`, totalnya `2` kursus.

**A6.** The centre will run online and offline courses, each with its own extra columns, and maps this hierarchy to one single table (option C). In each row, what do the extra columns of the *other* subtype hold?
- **Jawaban:** **`NULL`**
- **Penjelasan:** Pada pemetaan *single table* (Opsi C), kolom milik subtype yang tidak berlaku pada baris tersebut diisi `NULL`.

**A7.** `psql` answers `UPDATE _____`.
```sql
UPDATE course SET fee = fee + 50 WHERE level = 'advanced';
```
- **Jawaban:** **`UPDATE 2`** (atau **`2`**)
- **Penjelasan:** Ada `2` kursus ber-level `'advanced'` (`course_id` 11 dan 13), jadi `psql` mencetak `UPDATE 2`.

**A8.** This statement fails. Which `course_id` makes it fail?
```sql
ALTER TABLE course ADD CONSTRAINT fee_max CHECK (fee <= 400);
```
- **Jawaban:** **`11`**
- **Penjelasan:** Course `11` (`SQL Lanjut`) memiliki `fee = 450 > 400`, sedangkan course `13` (`400`) masih memenuhi `<= 400`.

---

### Week 10: Joins, `NULL`, Aggregation, Sets (A9–A16)

**A9.** Result:
```sql
SELECT count(*) FROM participant p
LEFT JOIN enrollment e ON e.part_id = p.part_id;
```
- **Jawaban:** **`11`**
- **Penjelasan:** Peserta `1–5` punya `2` enrollment masing-masing (`10` baris). Peserta `6` (Fitri) tidak punya enrollment, tetapi dipertahankan oleh `LEFT JOIN` sebagai `1` baris berisi `NULL`. `count(*)` menghitung seluruh baris = `11`.

**A10.** Result:
```sql
SELECT count(score) FROM enrollment;
```
- **Jawaban:** **`8`**
- **Penjelasan:** Dari `10` baris `enrollment`, ada `2` baris dengan `score = NULL` (`(3,13)` dan `(4,11)`). `count(kolom)` mengabaikan `NULL` = `8`.

**A11.** Result:
```sql
SELECT count(*) FROM participant WHERE city <> 'Sleman';
```
- **Jawaban:** **`3`**
- **Penjelasan:** Yang bukan `'Sleman'` ada Bunga (`Kota`), Eko (`Bantul`), dan Fitri (`Kota`) = `3`. Cahyo (`city = NULL`) **dibuang** karena `NULL <> 'Sleman'` bernilai `UNKNOWN`.

**A12.** Result:
```sql
SELECT c.title FROM course c
LEFT JOIN enrollment e ON e.course_id = c.course_id
WHERE e.part_id IS NULL;
```
- **Jawaban:** **`Excel Kantor`**
- **Penjelasan:** Pola *anti-join* mencari kursus tanpa satu pun pendaftar (`course_id = 14`).

**A13.** Result:
```sql
SELECT course_id FROM enrollment
GROUP BY course_id
HAVING avg(score) >= 80;
```
- **Jawaban:** **`12`**
- **Penjelasan:** `avg()` mengabaikan `NULL`: Course 10 = `(85+60+85)/3 = 76.67`; Course 11 = `70/1 = 70`; **Course 12 = `(90+75+90)/3 = 85`**; Course 13 = `55/1 = 55`.

**A14.** How many rows?
```sql
SELECT city FROM participant
UNION
SELECT city FROM instructor;
```
- **Jawaban:** **`4`**
- **Penjelasan:** `UNION` menghilangkan duplikat dan menyisakan nilai unik termasuk `NULL`: `{Sleman, Kota, Bantul, NULL}` = `4` baris.

**A15.** A query writes `FROM course, instructor` but forgets the join condition. How many rows does it return?
- **Jawaban:** **`15`**
- **Penjelasan:** Menjadi *Cartesian product* (`CROSS JOIN`): `5` baris `course` $\times$ `3` baris `instructor` = `15` baris.

**A16.** Result:
```sql
SELECT sum(c.fee)
FROM course c
JOIN instructor i ON i.instr_id = c.instr_id
JOIN enrollment e ON e.course_id = c.course_id;
```
- **Jawaban:** **`2700`**
- **Penjelasan:** Jebakan `INNER JOIN`: `JOIN instructor` membuang Course 13 (`instr_id = NULL`), dan `JOIN enrollment` membuang Course 14 (`0` peserta). Sisa: Course 10 (`3×300=900`) + Course 11 (`2×450=900`) + Course 12 (`3×300=900`) = `2700`.

---

### Week 11: Subqueries, CTEs, Windows, Views (A17–A25)

**A17.** Which title(s)?
```sql
SELECT title FROM course
WHERE fee > (SELECT avg(fee) FROM course);
```
- **Jawaban:** **`SQL Lanjut`**, **`Data Viz`**
- **Penjelasan:** Rata-rata `fee` = `(300+450+300+400+200)/5 = 330`. Yang `> 330` adalah `SQL Lanjut` (`450`) dan `Data Viz` (`400`).

**A18.** Result:
```sql
SELECT name FROM participant
WHERE part_id NOT IN (SELECT part_id FROM enrollment);
```
- **Jawaban:** **`Fitri`**
- **Penjelasan:** Kolom `enrollment.part_id` adalah bagian dari PK sehingga bebas `NULL`; `NOT IN` aman mengembalikan peserta `6` (`Fitri`).

**A19.** The value of `r` for Bunga:
```sql
SELECT p.name, rank() OVER (ORDER BY e.score DESC) AS r
FROM enrollment e JOIN participant p ON p.part_id = e.part_id
WHERE e.course_id = 10;
```
- **Jawaban:** **`3`**
- **Penjelasan:** Peserta Course 10 urut `score DESC`: Arif (`85` $\rightarrow$ `r=1`), Cahyo (`85` $\rightarrow$ `r=1`), Bunga (`60` $\rightarrow$ `r=3`, karena `rank()` melompati `2` setelah seri).

**A20.** Result:
```sql
WITH r AS (
    SELECT course_id, part_id,
           rank() OVER (PARTITION BY course_id ORDER BY score DESC) AS rk
    FROM enrollment WHERE score IS NOT NULL)
SELECT count(*) FROM r WHERE rk = 1;
```
- **Jawaban:** **`6`**
- **Penjelasan:** Per kursus (nilai non-NULL), jumlah peraih `rk = 1`: Course 10 = `2` (seri `85`), Course 11 = `1` (`70`), Course 12 = `2` (seri `90`), Course 13 = `1` (`55`). Total = `2 + 1 + 2 + 1 = 6`.

**A21.** Result:
```sql
WITH t AS (SELECT part_id, count(*) AS n
           FROM enrollment GROUP BY part_id)
SELECT count(*) FROM t WHERE n = 2;
```
- **Jawaban:** **`5`**
- **Penjelasan:** Peserta `1, 2, 3, 4, 5` masing-masing mengambil tepat `2` kursus (`n = 2`), jadi ada `5` baris.

**A22.** The value of `prev` in the row for course 11:
```sql
SELECT course_id,
       lag(score) OVER (ORDER BY enrolled) AS prev
FROM enrollment WHERE part_id = 1;
```
- **Jawaban:** **`85`**
- **Penjelasan:** Untuk `part_id = 1` urut `enrolled`: baris ke-1 adalah course `10` (`2026-10-01`, `score = 85`), baris ke-2 adalah course `11` (`2026-10-15`, `score = 70`). `lag(score)` mengambil nilai baris sebelumnya = `85`.

**A23.** Result of the last statement:
```sql
CREATE VIEW basic_course AS
SELECT * FROM course WHERE level = 'basic';
UPDATE course SET level = 'basic' WHERE course_id = 13;
SELECT count(*) FROM basic_course;
```
- **Jawaban:** **`4`**
- **Penjelasan:** *View* biasa selalu membaca data terkini (`3` kursus `'basic'` awal + course `13` yang baru diubah menjadi `'basic'` = `4`).

**A24.** The same three statements as A23, but with `CREATE MATERIALIZED VIEW`, and no `REFRESH`. Result of the last statement:
- **Jawaban:** **`3`**
- **Penjelasan:** *Materialized view* menyimpan *snapshot* saat dibuat, sehingga sebelum di-`REFRESH` isinya tetap `3`.

**A25.** To list the participants whose score is above the average of *their own* course, the subquery uses the outer row's `course_id`. What kind of subquery is that?
- **Jawaban:** **Correlated subquery** (*subquery berkorelasi*)
- **Penjelasan:** Karena query di dalam bergantung pada kolom (`course_id`) dari baris query luar yang sedang diproses.

---

### Week 12: Indexes, Plans, Functions, Triggers (A26–A33)

**A26.** On the real system `enrollment` has 2 million rows and an index on `(course_id, part_id)`. Can that index find all enrollments of participant 5 directly? (`yes` / `no`)
- **Jawaban:** **`no`**
- **Penjelasan:** Pada indeks komposit `(course_id, part_id)`, data diurutkan menurut `course_id` dulu. Filter hanya pada kolom kedua (`part_id = 5`) tidak dapat memanfaatkan awal B-tree tersebut.

**A27.** `participant` has 1 million rows; `email` is `UNIQUE`, so it has an index. `WHERE lower(email) = 'arif@mail.id'` still gives a `Seq Scan`. What kind of index is missing?
- **Jawaban:** **Expression index** (*indeks ekspresi*, pada `lower(email)`)
- **Penjelasan:** Indeks biasa pada `email` menyimpan huruf asli sehingga tidak cocok untuk `lower(email)`; perlu `CREATE INDEX ... ON participant (lower(email))`.

**A28.** A `BEFORE UPDATE` row trigger on `course` returns `NULL` when `NEW.fee < OLD.fee`, otherwise `NEW`. `psql` answers `UPDATE _____`.
```sql
UPDATE course SET fee = fee - 50 WHERE course_id IN (10, 11);
```
- **Jawaban:** **`UPDATE 0`** (atau **`0`**)
- **Penjelasan:** Kedua baris (`10` dan `11`) mengalami penurunan harga (`NEW.fee < OLD.fee`), sehingga trigger mengembalikan `NULL` yang membatalkan pembaruan keduanya diam-diam.

**A29.** An `AFTER UPDATE ... FOR EACH ROW` trigger on `course` adds one row to the empty table `course_log`. Afterwards, how many rows does `course_log` have?
```sql
UPDATE course SET fee = fee + 10 WHERE level = 'basic';
```
- **Jawaban:** **`3`**
- **Penjelasan:** Ada `3` kursus `'basic'` (`10, 12, 14`) yang ter-update dan trigger berjalan per baris (`FOR EACH ROW`), jadi menyisipkan `3` baris log.

**A30.** A `BEFORE INSERT` trigger on `enrollment` raises an exception when the course already has as many participants as seats. Each statement below runs on its own, on the printed data. Which succeed? Give the numbers.
```sql
(1) INSERT INTO enrollment VALUES (6, 12, '2026-11-01', NULL);
(2) INSERT INTO enrollment VALUES (6, 11, '2026-11-01', NULL);
(3) INSERT INTO enrollment VALUES (6, 14, '2026-11-01', NULL);
```
- **Jawaban:** **`1, 3`**
- **Penjelasan:** `(1)` Course 12 punya `3` peserta dan `seats = 4` (lolos). `(2)` Course 11 punya `2` peserta dan `seats = 2` (penuh $\rightarrow$ gagal). `(3)` Course 14 punya `0` peserta dan `seats = 5` (lolos).

**A31.** A trigger must stop an `UPDATE` that lowers a course's fee *and tell the user why*. Should it `RETURN NULL` or `RAISE EXCEPTION`?
- **Jawaban:** **`RAISE EXCEPTION`**
- **Penjelasan:** `RETURN NULL` membatalkan operasi secara diam-diam tanpa pesan error, sedangkan `RAISE EXCEPTION` menghentikan statement sekaligus mengirim pesan alasan ke pengguna.

**A32.** Result of `SELECT seats_left(12);`
```sql
CREATE FUNCTION seats_left(c INTEGER) RETURNS BIGINT
LANGUAGE sql STABLE AS $$
    SELECT seats - (SELECT count(*) FROM enrollment
                    WHERE course_id = c)
    FROM course WHERE course_id = c
$$;
```
- **Jawaban:** **`1`**
- **Penjelasan:** Pada Course `12`, `seats = 4` dan jumlah pendaftar = `3`, sehingga `4 - 3 = 1`.

**A33.** A query on a 5-million-row table returns about 50 rows, and an index matches its `WHERE`. Which node do you expect in the plan: `Seq Scan` or an `index scan`?
- **Jawaban:** **`index scan`**
- **Penjelasan:** Mengambil ~50 baris dari 5 juta baris sangat selektif (`0,001%`), sehingga jauh lebih cepat memakai *index scan* (`Index Scan` / `Bitmap Index Scan`) daripada memindai seluruh tabel.

---

### Week 13: Transactions and Concurrency (A34–A42)

**A34.** Afterwards, `seats` of course 10 is `_____`.
```sql
BEGIN;
UPDATE course SET seats = seats + 1 WHERE course_id = 10;
ROLLBACK;
```
- **Jawaban:** **`3`**
- **Penjelasan:** Transaksi ditutup `ROLLBACK`, sehingga perubahan dibatalkan dan `seats` course `10` kembali ke nilai awal `3`.

**A35.** Afterwards, how many enrollments does Fitri (participant 6) have?
```sql
BEGIN;
INSERT INTO enrollment VALUES (6, 14, '2026-11-01', NULL);
INSERT INTO enrollment VALUES (6, 99, '2026-11-01', NULL);
COMMIT;
```
- **Jawaban:** **`0`**
- **Penjelasan:** `INSERT` kedua gagal FK (`course_id = 99` tidak ada), membatalkan seluruh transaksi (atomik), sehingga `INSERT` pertama pun ikut ter-rollback.

**A36.** Afterwards, the `fee` of course 10 is `_____`.
```sql
BEGIN;
UPDATE course SET fee = 350 WHERE course_id = 10;
SAVEPOINT s;
UPDATE course SET fee = 999 WHERE course_id = 10;
ROLLBACK TO SAVEPOINT s;
COMMIT;
```
- **Jawaban:** **`350`**
- **Penjelasan:** `ROLLBACK TO SAVEPOINT s` hanya membatalkan ubahan `999`, lalu `COMMIT` menyimpan `350`.

**A37.** A transfer debits account 1, then the server crashes before account 2 is credited. After the restart, account 1 has its old balance again. Which ACID property is at work?
- **Jawaban:** **`Atomicity`**
- **Penjelasan:** Transaksi berjalan *all-or-nothing*: karena belum selesai `COMMIT` saat *crash*, seluruh perubahan dibatalkan saat pemulihan.

**A38.** Two sessions, in this order. What does A's second `SELECT` return?
```sql
-- A: BEGIN;   -- READ COMMITTED
--    SELECT seats FROM course WHERE course_id = 12;   (4)
-- B: UPDATE course SET seats = 6 WHERE course_id = 12; (autocommit)
-- A: SELECT seats FROM course WHERE course_id = 12;
```
- **Jawaban:** **`6`**
- **Penjelasan:** Di `READ COMMITTED`, setiap query mengambil *snapshot* terbaru yang sudah di-`COMMIT`, sehingga perubahan B langsung terlihat.

**A39.** The same as A38, but A starts with `BEGIN ISOLATION LEVEL REPEATABLE READ`. What does A's second `SELECT` return?
- **Jawaban:** **`4`**
- **Penjelasan:** Di `REPEATABLE READ`, *snapshot* dikunci sejak query pertama A sehingga tetap membaca nilai awal `4`.

**A40.** Two sessions, in this order. Afterwards, `seats` of course 10 is `_____`.
```sql
-- A: BEGIN; UPDATE course SET seats = seats + 1 WHERE course_id = 10;
-- B: BEGIN; UPDATE course SET seats = seats + 1 WHERE course_id = 10;
-- (B waits)
-- A: COMMIT;
-- B: COMMIT;
```
- **Jawaban:** **`5`**
- **Penjelasan:** A mengubah `3 -> 4`, B menunggu kunci baris. Setelah A `COMMIT`, B bangun di `READ COMMITTED`, membaca nilai terbaru `4`, lalu menghitung `4 + 1 = 5`.

**A41.** Two sessions, `READ COMMITTED`. The application reads, adds 1 in Python, and writes back. Afterwards, `seats` of course 10 is `_____`.
```sql
-- A: BEGIN; SELECT seats FROM course WHERE course_id = 10;  (3)
-- B: BEGIN; SELECT seats FROM course WHERE course_id = 10;  (3)
-- A: UPDATE course SET seats = 4 WHERE course_id = 10; COMMIT;
-- B: UPDATE course SET seats = 4 WHERE course_id = 10; COMMIT;
```
- **Jawaban:** **`4`**
- **Penjelasan:** Terjadi *lost update*: kedua aplikasi sama-sama membaca `3` sebelum ada penguncian lalu saling menimpa dengan angka tetap `4`.

**A42.** A report transaction reads the same course twice and must get the same values both times, even if others commit changes in between. What is the lowest isolation level that guarantees this in PostgreSQL?
- **Jawaban:** **`REPEATABLE READ`**
- **Penjelasan:** `REPEATABLE READ` adalah level terendah yang memakai satu *snapshot* tetap sepanjang transaksi (mencegah *non-repeatable read* maupun *phantom read* di PostgreSQL).

---

### Week 14: Client–Server, Security, Data Warehousing (A43–A50)

**A43.** A phone app stores the database password and sends SQL straight to PostgreSQL. Which architecture fixes this: `centralised`, `two-tier` or `three-tier`?
- **Jawaban:** **`three-tier`**
- **Penjelasan:** Menaruh *application server* (API) di tengah agar password DB dan SQL tidak pernah berada di aplikasi ponsel pengguna.

**A44.** A login page pastes the input into the SQL text (below). The input is `' OR '1'='1`. How many rows come back?
```python
sql = "SELECT name FROM participant WHERE email = '" + email + "'"
```
- **Jawaban:** **`6`**
- **Penjelasan:** Query berubah menjadi `WHERE email = '' OR '1'='1'`. Karena `'1'='1'` selalu `TRUE`, seluruh `6` peserta (termasuk yang `email IS NULL`) dikembalikan!

**A45.** `postgres` runs `GRANT SELECT ON kursus.course TO kasir`. Then `kasir` gets `permission denied for schema kursus`. Which privilege is missing?
- **Jawaban:** **`USAGE`** (`USAGE ON SCHEMA kursus`)
- **Penjelasan:** Pengguna harus diberi hak `USAGE` pada skema sebelum boleh mengakses objek di dalamnya.

**A46.** `postgres` creates the view below, then runs `GRANT USAGE ON SCHEMA kursus TO keuangan; GRANT SELECT ON kursus.course_revenue TO keuangan`, and nothing else for `keuangan`. What does `keuangan` get from `SELECT sum(revenue) FROM kursus.course_revenue`?
```sql
CREATE VIEW kursus.course_revenue AS
    SELECT c.course_id, c.title, c.fee * count(e.part_id) AS revenue
    FROM kursus.course c
    LEFT JOIN kursus.enrollment e ON e.course_id = c.course_id
    GROUP BY c.course_id;
```
- **Jawaban:** **`3500`**
- **Penjelasan:** *View* di PostgreSQL berjalan memakai hak milik pembuatnya (`postgres`), bukan pemanggilnya, sehingga berhasil membaca semua data: `900 + 900 + 900 + 800 + 0 = 3500`.

**A47.** A fact table has the grain "one row per enrollment that has a score". How many rows does it get from the case data?
- **Jawaban:** **`8`**
- **Penjelasan:** Dari `10` baris `enrollment`, ada `2` baris dengan `score IS NULL` (`(3,13)` dan `(4,11)`), sehingga tersisa `8` baris.

**A48.** In a star schema for course sales, where does the course `level` go, and where does the `fee` paid per enrollment go: `fact table` or `dimension table`?
- **Jawaban:** `level` $\rightarrow$ **`dimension table`**; `fee` $\rightarrow$ **`fact table`**
- **Penjelasan:** Atribut deskriptif/pengelompokan (`level`) masuk ke tabel dimensi (`dim_course`), sedangkan nilai ukuran transaksi (`fee`) masuk ke tabel fakta.

**A49.** How many rows?
```sql
SELECT level, fee, count(*)
FROM course
GROUP BY ROLLUP (level, fee);
```
- **Jawaban:** **`7`**
- **Penjelasan:** Ada `4` kombinasi unik `(level, fee)` (`('basic',300)`, `('basic',200)`, `('advanced',450)`, `('advanced',400)`), ditambah `2` subtotal `(level)` (`basic`, `advanced`), dan `1` grand total `()` $\implies 4 + 2 + 1 = 7$ baris.

**A50.** A report reads a materialized view that is refreshed every night at `01.00`. Three enrollments are added at `10.00`. When does the report first show them?
- **Jawaban:** **Pukul `01.00` keesokan harinya / malam berikutnya** (*next `01.00` refresh*)
- **Penjelasan:** *Materialized view* baru menampilkan data terbaru setelah dijalankan `REFRESH MATERIALIZED VIEW` pada jadwal `01.00` berikutnya.

---

## Part B: Essay (30 Poin)

*(Pengantar soal untuk bagian (c) & (d): pendaftaran sekarang lewat aplikasi web three-tier dengan connection pool, dan `enrollment` memiliki `BEFORE INSERT` trigger yang menghitung jumlah peserta `NEW.course_id` dan melempar exception jika jumlahnya sudah sama dengan `seats` kursus tersebut.)*

### (a) (7 Poin) Membuat Tabel `payment` & Pengujian Aturan Enrollment
**Soal:** Participants may pay a course fee in several instalments. Write `CREATE TABLE payment` for these rules:
- every payment gets a number generated by the database;
- a payment belongs to exactly one existing *enrollment* (a participant in a course), and an enrollment that has payments cannot be deleted;
- the amount is a positive whole number (thousand rupiah); the payment date is required and is today when not given;
- the method is `'cash'`, `'transfer'` or `'qris'`.

Then write one `INSERT` that your table must reject because of the enrollment rule, and name the kind of constraint that rejects it.

**Jawaban:**
```sql
CREATE TABLE kursus.payment (
    pay_id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    part_id   INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    amount    INTEGER NOT NULL CHECK (amount > 0),
    paid_on   DATE NOT NULL DEFAULT CURRENT_DATE,
    method    VARCHAR(10) NOT NULL CHECK (method IN ('cash', 'transfer', 'qris')),
    CONSTRAINT payment_enrollment_fk
        FOREIGN KEY (part_id, course_id)
        REFERENCES kursus.enrollment (part_id, course_id)
        ON DELETE RESTRICT
);

-- Contoh INSERT yang ditolak oleh aturan enrollment (Fitri part_id=6 tidak terdaftar di course 14):
INSERT INTO kursus.payment (part_id, course_id, amount, method)
VALUES (6, 14, 200, 'cash');
```
- **Jenis *constraint* yang menolak:** **`FOREIGN KEY`** (*referential integrity*, `SQLSTATE 23503`).
- **Penjelasan singkat:** Karena PK `enrollment` bersifat komposit `(part_id, course_id)`, tabel `payment` juga harus menyimpan kedua kolom tersebut sebagai `FOREIGN KEY (part_id, course_id)` dengan `ON DELETE RESTRICT` agar enrollment yang sudah punya pembayaran tidak bisa dihapus.

---

### (b) (8 Poin) Query & Hasil Rekap Kursus
**Soal:** For every course, *including courses without participants*: `title`, instructor name (`'none'` if no instructor is assigned), number of participants, and `revenue` (`fee × participants`). Sort by `revenue`, highest first, then by `title`. Write the query *and* its result.

**Jawaban:**
```sql
SELECT c.title,
       COALESCE(i.name, 'none') AS instructor,
       COUNT(e.part_id)         AS participants,
       c.fee * COUNT(e.part_id) AS revenue
FROM kursus.course c
LEFT JOIN kursus.instructor i ON i.instr_id = c.instr_id
LEFT JOIN kursus.enrollment e ON e.course_id = c.course_id
GROUP BY c.course_id, c.title, c.fee, i.name
ORDER BY revenue DESC, c.title ASC;
```

**Hasil:**

| title | instructor | participants | revenue |
| :--- | :--- | :---: | :---: |
| `Python Dasar` | `Yoga` | `3` | `900` |
| `SQL Dasar` | `Wulan` | `3` | `900` |
| `SQL Lanjut` | `Wulan` | `2` | `900` |
| `Data Viz` | `none` | `2` | `800` |
| `Excel Kantor` | `Zaki` | `0` | `0` |

- **Penjelasan singkat:** `LEFT JOIN` ke `instructor` menjaga `Data Viz` tetap muncul (`COALESCE` mengubah `NULL` menjadi `'none'`), sedangkan `LEFT JOIN` ke `enrollment` + `COUNT(e.part_id)` menjaga `Excel Kantor` tampil dengan `0` peserta.

---

### (c) (7 Poin) Konkurensi Pendaftaran Bersamaan
**Soal:** Concurrency. Data Viz (`course 13`) has 3 seats and 2 participants. Dewi and Fitri register for it at the same moment, through two application servers. Even with the trigger, both registrations can succeed.
**(i)** Explain why. **(ii)** Change the trigger (or write the transaction) so that this cannot happen. **(iii)** With your fix, what does the second registration do? **(iv)** Name the anomaly.

**Jawaban:**
- **(i) Mengapa bisa lolos:** Di level default `READ COMMITTED`, tiap sesi hanya melihat data yang sudah di-`COMMIT`. Karena keduanya mendaftar bersamaan sebelum ada yang `COMMIT`, trigger di kedua sesi sama-sama menghitung `count(*) = 2 < 3`, lolos pengecekan, dan berakhir dengan **4 peserta** pada kursus berkapasitas 3.
- **(ii) Perbaikan Trigger (mengunci baris `course` dengan `FOR UPDATE`):**
  ```sql
  CREATE OR REPLACE FUNCTION kursus.check_seats_safe()
  RETURNS TRIGGER LANGUAGE plpgsql AS $$
  DECLARE
      v_seats INTEGER;
      v_count INTEGER;
  BEGIN
      SELECT seats INTO v_seats
      FROM kursus.course
      WHERE course_id = NEW.course_id
      FOR UPDATE; -- Kunci baris kursus agar pendaftar untuk kursus sama mengantre

      SELECT COUNT(*) INTO v_count
      FROM kursus.enrollment
      WHERE course_id = NEW.course_id;

      IF v_count >= v_seats THEN
          RAISE EXCEPTION 'Course % is full', NEW.course_id
              USING ERRCODE = 'check_violation';
      END IF;
      RETURN NEW;
  END;
  $$;
  ```
  *(Alternatif: jalankan kedua transaksi pada level `SERIALIZABLE` dengan mekanisme retry).*
- **(iii) Perilaku pendaftaran kedua setelah perbaikan:** Pendaftaran kedua **menunggu (*blocked*)** pada `SELECT ... FOR UPDATE` sampai pendaftaran pertama `COMMIT`. Setelah bangun, ia mengambil snapshot baru, melihat `v_count = 3 >= 3`, lalu **melempar exception** (ditolak/*rollback*).
- **(iv) Nama anomali:** **Write skew**.

---

### (d) (8 Poin) *Star Schema* & Laporan `ROLLUP` Oktober 2026
**Soal:** Star schema and report. Head office wants the revenue and the number of participants per month, course level and instructor. Design a star schema in schema `dw`: state the grain; list the fact table and the dimension tables with their columns (mark the keys); say how Data Viz, which has no instructor, is loaded; and give the numbers a load check should show for the printed data. Then write the October 2026 report with `ROLLUP (level, instructor)`, and write its two level-subtotal rows and its grand-total row.

**Jawaban:**
1. **Grain:** Satu baris per pendaftaran (**one row per enrollment**).
2. **Skema Bintang di `dw`:**
   - **Dimension Tables:**
     - `dw.dim_date`: **`date_key` (PK)**, `full_date`, `year_month`, `month_name`, `year`
     - `dw.dim_course`: **`course_key` (PK)**, `course_id`, `title`, `level`
     - `dw.dim_instructor`: **`instr_key` (PK)**, `instr_id`, `name`, `city` *(termasuk baris khusus misal `instr_key = 0`, `name = 'none'`/`'Unknown'`)*
     - *(Opsional untuk hitungan peserta unik)* `dw.dim_participant`: **`part_key` (PK)**, `part_id`, `name`, `city`
   - **Fact Table:**
     - `dw.fact_enrollment`: **`enrollment_key` (PK)**, **`date_key` (FK)**, **`course_key` (FK)**, **`instr_key` (FK)**, **`part_key` (FK)**, `fee` (*measure*)
3. **Cara memuat `Data Viz` (tanpa instruktur):** Gunakan `LEFT JOIN` dari `course` ke `instructor` saat ETL, lalu petakan `instr_id IS NULL` ke baris dimensi khusus **`instr_key = 0` (`name = 'none'` / `'Unknown'`)** di `dw.dim_instructor` agar kedua pendaftarnya (`800`) tetap termuat.
4. **Angka *Load Check* (Rekonsiliasi) pada data cetak:** Jumlah baris fakta = **`10`**; total `SUM(fee)` = **`3500`** (`900 + 900 + 900 + 800`), harus cocok persis dengan OLTP sumber.
5. **Query Laporan Oktober 2026 dengan `ROLLUP (level, instructor)`:**
   ```sql
   SELECT CASE WHEN GROUPING(c.level) = 1 THEN 'ALL LEVELS' ELSE c.level END AS level,
          CASE WHEN GROUPING(i.name)  = 1 THEN 'ALL INSTRUCTORS' ELSE i.name END AS instructor,
          COUNT(*)   AS participants,
          SUM(f.fee) AS revenue
   FROM dw.fact_enrollment f
   JOIN dw.dim_date d       ON d.date_key = f.date_key
   JOIN dw.dim_course c     ON c.course_key = f.course_key
   JOIN dw.dim_instructor i ON i.instr_key = f.instr_key
   WHERE d.year_month = '2026-10'
   GROUP BY ROLLUP (c.level, i.name);
   ```
6. **Dua baris *level-subtotal* dan satu baris *grand-total*:**

   | level | instructor | participants | revenue |
   | :--- | :--- | :---: | :---: |
   | `basic` | `ALL INSTRUCTORS` | `6` *(atau `5` jika `DISTINCT`)* | `1800` |
   | `advanced` | `ALL INSTRUCTORS` | `4` | `1700` |
   | `ALL LEVELS` | `ALL INSTRUCTORS` | `10` *(atau `5` jika `DISTINCT`)* | `3500` |
