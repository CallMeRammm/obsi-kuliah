# Week 11: *Subquery*, CTE, *Window Function*, dan *View*

Bab ini membahas empat alat SQL tingkat menengah–lanjut untuk memecah pertanyaan bisnis yang rumit menjadi langkah-langkah yang rapi, melakukan pemeringkatan atau total berjalan tanpa menghilangkan baris, serta membungkus query agar bisa dipakai ulang dan aman.

---

## 11.1 *Subquery* (Query di Dalam Query)

### Konsep Inti

*Subquery* adalah perintah `SELECT` yang diletakkan di dalam tanda kurung `(...)` di dalam query lain. Saat membaca *subquery*, selalu **baca query dalamnya terlebih dahulu**: nilai apa yang dikembalikannya, dan bagaimana bentuk (*shape*) hasilnya?

### Penjelasan Sederhana

Ada **5 lokasi** tempat *subquery* biasa diletakkan:

| Lokasi | Bentuk Hasil *Subquery* | Contoh Penggunaan |
| :--- | :--- | :--- |
| Daftar `SELECT` | 1 nilai (*scalar*) | `length - (SELECT AVG(length) FROM film)` |
| `WHERE` / `HAVING` | 1 nilai (*scalar*) | `length > (SELECT AVG(length) FROM film)` |
| `IN`, `ANY`, `ALL` | 1 kolom, banyak baris | `film_id IN (SELECT film_id FROM inventory)` |
| `EXISTS` | Ada baris atau tidak? | `EXISTS (SELECT 1 FROM rental r WHERE ...)` |
| `FROM` | Sebuah tabel (*derived table*) | `FROM (SELECT ...) AS t` |

#### 1. *Scalar Subquery* (Wajib Maksimal 1 Baris)
- Jika mengembalikan **1 baris 1 kolom**, nilainya dipakai langsung (contoh: membandingkan durasi film dengan rata-rata seluruh film `99.095...`; ingat `AVG` mengabaikan `NULL` milik *PENGABDI SETAN*).
- Jika mengembalikan **0 baris**, nilainya menjadi `NULL`.
- Jika mengembalikan **lebih dari 1 baris**, PostgreSQL langsung menolak dengan **error**: `more than one row returned by a subquery used as an expression`.

#### 2. `IN`, `NOT IN`, dan Jebakan `NULL`
- `x IN (subquery)` bernilai `TRUE` jika `x` sama dengan **minimal satu** nilai.
- `x NOT IN (subquery)` bernilai `TRUE` jika `x` berbeda dari **semua** nilai.
- **Jebakan `NOT IN` + `NULL`:** Misalnya kita mencari sewa yang belum dibayar: `WHERE rental_id NOT IN (SELECT rental_id FROM payment)`. Selama semua baris `payment` punya `rental_id`, hasilnya benar (rental 7). Namun, begitu ada **satu saja** baris `payment` dengan `rental_id = NULL` (misalnya denda yang tidak terikat ke rental mana pun), maka `7 NOT IN (1, 2, ..., NULL)` berarti `7 <> 1 AND 7 <> 2 AND ... AND 7 <> NULL` = **`UNKNOWN`**! Akibatnya `WHERE` membuang **semua baris** dan mengembalikan **0 baris tanpa error**.
- **Solusi:** Gunakan **`NOT EXISTS`** (atau tambahkan `WHERE rental_id IS NOT NULL` di dalam *subquery*). Kolom yang bisa `NULL` di `sakila-lite` antara lain `payment.rental_id`, `film.length`, `customer.email`, dan `rental.return_date`.

#### 3. `EXISTS` dan `NOT EXISTS`
- `EXISTS` bernilai `TRUE` jika *subquery* mengembalikan **minimal satu baris**. Isi kolomnya tidak penting, sehingga biasanya cukup ditulis `SELECT 1`.
- Hasilnya **selalu `TRUE` atau `FALSE`**, tidak pernah `UNKNOWN`—sehingga **100% aman dari `NULL`**! Selalu utamakan `NOT EXISTS` untuk pertanyaan *"yang tidak memiliki ..."*.

#### 4. *Correlated* vs *Uncorrelated Subquery*
- ***Uncorrelated*:** Query dalam tidak menyebut tabel dari query luar; ia bisa berdiri sendiri dan cukup dijalankan satu kali (`WHERE length > (SELECT AVG(length) FROM film)`).
- ***Correlated*:** Query dalam menggunakan kolom dari baris query luar (misal `WHERE f2.rating = f.rating` untuk membandingkan durasi film dengan rata-rata **rating-nya sendiri**). Secara logis, query dalam dievaluasi ulang untuk setiap baris query luar.
- **Cara mengeceknya:** Salin query bagian dalam dan coba jalankan sendirian. Jika error `missing FROM-clause entry for table "f"`, berarti itu *correlated subquery*.

#### 5. `ANY` dan `ALL`
- `x > ALL (S)`: lebih besar dari **semua** nilai di `S` (sama dengan `x > MAX(S)`; bernilai `TRUE` jika `S` kosong).
- `x > ANY (S)`: lebih besar dari **minimal satu** nilai di `S` (sama dengan `x > MIN(S)`).
- `x = ANY (S)`: sama dengan `x IN (S)`.
- `x <> ALL (S)`: sama dengan `x NOT IN (S)` (punya **jebakan `NULL` yang sama**!).

#### 6. *Derived Table* (*Subquery* di `FROM`) & Perbedaan *Subquery* vs *Join*
- **Dua tingkat agregasi:** Untuk mencari *"rata-rata total belanja per pelanggan di setiap toko"*, kita harus menjumlahkan dulu per pelanggan (`SUM`) di dalam *subquery* `FROM (...) AS t`, baru merata-ratakannya (`AVG`) per toko di query luar. *Tips: Selalu beri alias `AS t`! PostgreSQL 16 memang membolehkan tanpa alias, tetapi PostgreSQL 15 ke bawah dan MySQL menolaknya.*
- ***Subquery* (`IN`/`EXISTS`) vs `JOIN`:** `IN`/`EXISTS` mengembalikan setiap baris tabel luar **maksimal 1 kali** (`11` pelanggan yang pernah menyewa), sedangkan `JOIN` mengulang baris sebanyak jumlah kecocokannya (`45` baris sewa). Hasilnya baru sama jika tiap baris luar punya paling banyak 1 pasangan, atau memakai `COUNT(DISTINCT ...)`.

---

## 11.2 *Common Table Expressions* (CTE) & CTE Rekursif

### Konsep Inti

CTE (`WITH nama AS (...)`) adalah *subquery* bernama yang diletakkan di bagian **paling atas** perintah SQL. Tujuannya agar query bertahap dapat dibaca dari **atas ke bawah seperti resep masakan**, dan setiap tahapnya bisa diuji terpisah. CTE hanya hidup selama satu perintah saja (tidak disimpan permanen di database).

### Penjelasan Sederhana

```sql
WITH customer_total AS (
    SELECT c.customer_id, c.store_id, c.first_name, SUM(p.amount) AS total
    FROM   customer c JOIN payment p ON p.customer_id = c.customer_id
    GROUP  BY c.customer_id, c.store_id, c.first_name
),
store_avg AS (
    SELECT store_id, AVG(total) AS avg_total
    FROM   customer_total   -- boleh memakai CTE di atasnya
    GROUP  BY store_id
)
SELECT ct.store_id, ct.first_name, ct.total, ROUND(sa.avg_total, 2) AS store_avg
FROM   customer_total ct JOIN store_avg sa ON sa.store_id = ct.store_id
WHERE  ct.total > sa.avg_total;
```
*(Catatan detail bisnis: di Toko 1 ada 7 pelanggan tetapi Novi tidak punya pembayaran; `JOIN` biasa membuangnya sehingga rata-rata dihitung dari 6 orang menjadi `13.62`. Jika bisnis ingin Novi ikut dihitung sebagai `0`, gunakan `LEFT JOIN` dan `COALESCE(SUM(p.amount), 0)` sehingga rata-rata turun ke `11.68`.)*

#### Perbandingan *Derived Table*, CTE, dan *View*

| Aspek | *Derived Table* | CTE (`WITH`) | *View* (`CREATE VIEW`) |
| :--- | :--- | :--- | :--- |
| Lokasi penulisan | Di dalam `FROM` | Di bagian atas dengan `WITH` | Dibuat sekali dengan `CREATE VIEW` |
| Masa hidup | 1 perintah saja | 1 perintah saja | Sampai `DROP VIEW` |
| Bisa dipakai ulang? | Tidak (harus tulis ulang) | Ya, dalam perintah yang sama | Ya, oleh semua query & user |
| Bisa rekursif? | Tidak | Ya (`WITH RECURSIVE`) | — |
| Paling cocok untuk | 1 langkah kecil | Pertanyaan bertahap | Query yang sering dipakai banyak orang |

*(Catatan Performa: Sejak PostgreSQL 12, CTE yang dipakai sekali biasanya di-inline oleh optimizer sehingga kecepatannya sama dengan derived table. Jika ingin memaksa CTE dihitung sekali dan disimpan sementara, tulis `WITH t AS MATERIALIZED (...)`.)*

#### CTE Rekursif (`WITH RECURSIVE`)
Digunakan untuk membuat deret (misalnya kalender tanggal) atau menelusuri data pohon/hierarki (misal kategori induk → subkategori). Wajib memiliki **3 bagian**:
1. ***Anchor*:** Query awal yang dijalankan **satu kali** di ronde pertama.
2. ***Recursive part* (setelah `UNION ALL`):** Memanggil nama CTE-nya sendiri, dan **hanya melihat baris hasil ronde sebelumnya**.
3. ***Termination* (kondisi berhenti):** Syarat yang membuat satu ronde tidak menghasilkan baris baru lagi, sehingga pengulangan berhenti.

**Contoh 1 — Membuat Kalender 1–30 September (mencari hari tanpa rental):**
```sql
WITH RECURSIVE calendar (day) AS (
    SELECT DATE '2026-09-01'             -- anchor
    UNION ALL
    SELECT day + 1 FROM calendar         -- recursive part
    WHERE  day < DATE '2026-09-30'       -- termination
)
SELECT c.day, COUNT(r.rental_id) AS rentals
FROM   calendar c
LEFT JOIN rental r ON r.rental_date::date = c.day
GROUP  BY c.day
HAVING COUNT(r.rental_id) = 0;
```
- **Bahaya *infinite loop*:** Jika lupa menulis kondisi `WHERE` berhenti, query akan berjalan selamanya sampai dibunuh oleh `statement_timeout`. Memakai `UNION` (tanpa `ALL`) membuang baris yang sudah pernah muncul sehingga bisa menghentikan siklus sederhana.
- **Jalan pintas di PostgreSQL:** Untuk deret tanggal/angka, PostgreSQL punya fungsi bawaan **`generate_series(DATE '2026-09-01', DATE '2026-09-30', INTERVAL '1 day')`**.

**Contoh 2 — Menelusuri Hierarki Pohon (`category_tree`):**
```sql
WITH RECURSIVE sub (node_id, name, depth, path) AS (
    SELECT node_id, name, 0, name::text
    FROM   category_tree WHERE name = 'Fiction'              -- anchor
    UNION ALL
    SELECT t.node_id, t.name, s.depth + 1, s.path || ' > ' || t.name
    FROM   category_tree t JOIN sub s ON t.parent_id = s.node_id -- recursive part
)
SELECT depth, name, path FROM sub ORDER BY path;
```
Setiap ronde mencari anak dari ronde sebelumnya. Saat mencapai simpul daun (*leaf*) yang tidak punya anak, `JOIN` menghasilkan 0 baris sehingga rekursi berhenti otomatis.

---

## 11.3 *Window Functions*

### Konsep Inti

`GROUP BY` **menciutkan banyak baris** menjadi satu baris per grup. Sebaliknya, ***window function* menghitung nilai melintasi sekumpulan baris terkait, tetapi tetap mempertahankan setiap baris asli** beserta seluruh kolomnya.

### Penjelasan Sederhana

#### 1. Anatomi `OVER (...)`
```sql
fungsi(...) OVER (PARTITION BY ... ORDER BY ... frame)
```
- **`PARTITION BY`:** Membagi baris ke dalam kelompok-kelompok; fungsi dimulai ulang dari awal di tiap partisi (jika dihilangkan, seluruh tabel dianggap satu partisi besar, seperti `OVER ()`).
- **`ORDER BY`:** Mengurutkan baris di dalam partisi; wajib ada untuk pemeringkatan, `LAG`/`LEAD`, dan total berjalan (*running total*).
- **`frame`:** Menentukan baris mana saja di sekitar baris saat ini yang ikut dihitung oleh fungsi agregat.
- **Klausa `WINDOW w AS (...)`:** Bisa ditulis di bawah `WHERE` untuk memberi nama definisi jendela yang dipakai berulang kali di `SELECT`.

#### 2. Tiga Cara Memberi Nomor / Peringkat
Misal nilai `rental_rate` berurutan: `4.99, 4.99, 2.99, 0.99`:

| Fungsi | Hasil | Aturan |
| :--- | :--- | :--- |
| **`ROW_NUMBER()`** | `1, 2, 3, 4` | Selalu unik; seri dipecah acak (wajib tambah *tie-breaker* di `ORDER BY`, misal `title`) |
| **`RANK()`** | `1, 1, 3, 4` | Seri berbagi peringkat sama, **lalu ada celah** (*"berapa baris di atasku + 1"*) |
| **`DENSE_RANK()`** | `1, 1, 2, 3` | Seri berbagi peringkat sama, **tanpa celah** (*"berapa nilai unik di atasku + 1"*) |

- **Jebakan `NULL` saat `DESC`:** Di PostgreSQL, `NULL` dianggap lebih besar dari semua angka. Jika memeringkatkan kolom yang bisa `NULL` seperti `ORDER BY length DESC`, film dengan durasi `NULL` akan jadi **peringkat 1**! Selalu tambahkan **`NULLS LAST`**.

#### 3. Urutan Eksekusi & Pola *Top-N per Grup*
Urutan logis baru dengan hadirnya *window function*:
$$\text{FROM} \rightarrow \text{WHERE} \rightarrow \text{GROUP BY} \rightarrow \text{HAVING} \rightarrow \mathbf{\text{window functions}} \rightarrow \text{SELECT} \rightarrow \text{ORDER BY} \rightarrow \text{LIMIT}$$
- Karena `WHERE` dan `HAVING` berjalan **sebelum** *window function*, **kita TIDAK BISA menulis `WHERE RANK() OVER (...) <= 3`** (langsung error!). `ORDER BY` berjalan sesudahnya sehingga di sana boleh.
- **Solusi pola Top-N per grup (misal 2 film terlaris per kategori):** Hitung peringkatnya terlebih dahulu di dalam **CTE** (atau *derived table*), lalu saring `WHERE rnk <= 2` di query luar! *(Jika memakai `RANK()`, seri akan ikut masuk semua; jika ingin tepat 2 baris per kategori, pakai `ROW_NUMBER()` + tie-breaker).*

#### 4. Total Berjalan (*Running Total*) & Jebakan *Default Frame* `RANGE`
```sql
SUM(amount) OVER (ORDER BY payment_date) AS running_total
```
- **Jebakan Halus:** Saat kamu menulis `ORDER BY` di dalam `OVER`, *frame* bawaannya adalah **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**. Artinya, semua baris yang memiliki nilai urutan **sama (seri)** (misal 7 film sama-sama seharga `0.99`) **digabungkan sekaligus** dan semuanya mendapat nilai jumlah yang sama (`6.93`)!
- **Solusi total berjalan ketat baris demi baris:** Gunakan **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** dan pastikan pengurutannya unik (misal `ORDER BY rental_rate, title`).

#### 5. `LAG`, `LEAD`, dan Persentase Total (`OVER ()`)
- **`LAG(kolom)`:** Mengambil nilai dari baris **sebelumnya** dalam partisi (`NULL` pada baris pertama). Cocok untuk menghitung jarak hari antar-sewa pelanggan.
- **`LEAD(kolom)`:** Mengambil nilai dari baris **berikutnya** dalam partisi.
- **Porsi terhadap total (`Share of total`):** Dengan `SUM(total) OVER ()` (jendela kosong mencakup seluruh baris hasil), kita bisa menghitung persentase `ROUND(100 * total / SUM(total) OVER (), 1)` dalam satu query tanpa *subquery* atau *join* kedua.

---

## 11.4 *View* dan *Materialized View*

### Konsep Inti

*View* (`CREATE VIEW`) adalah **query yang diberi nama dan disimpan definisinya** (bukan baris datanya). Setiap kali *view* dibaca, query di dalamnya dijalankan ulang sehingga datanya selalu segar.

### Penjelasan Sederhana

1. **Kegunaan *View*:**
   - **Menyembunyikan kerumitan join** (`rental_detail`). DBMS juga melindungi *view*: kolom tabel asli yang dipakai oleh *view* tidak bisa di-`DROP` begitu saja sebelum *view*-nya disesuaikan.
   - **Keamanan (*Least Privilege*):** Pengelola bisa memberi akses baca *view* (yang menyembunyikan kolom sensitif seperti `email` atau menyaring hanya baris toko tertentu) **tanpa** memberi hak akses langsung ke tabel aslinya.
   - **Antarmuka stabil:** Jika tabel asli dirombak, cukup perbaiki definisi *view*-nya agar aplikasi/laporan tidak rusak.

2. **Kapan *View* Bisa Di-`UPDATE` / `INSERT`?**
   - *View* otomatis bisa diubah (*updatable*) **hanya jika** ia membaca dari **satu tabel** (atau satu *updatable view*) dan **tidak** mengandung `DISTINCT`, `GROUP BY`, `HAVING`, fungsi agregat, *window function*, operasi himpunan, `LIMIT`, maupun `OFFSET`.
   - *View* yang berisi `JOIN` atau `GROUP BY` bersifat **read-only** (PostgreSQL menolak menebak tabel mana yang harus diubah; butuh *trigger* `INSTEAD OF` untuk membolehkannya).
   - **`WITH CHECK OPTION`:** Menjaga agar baris yang diubah atau dimasukkan lewat *view* tetap memenuhi syarat `WHERE` milik *view* tersebut (misalnya mencegah staf Toko 1 memindahkan pelanggannya ke Toko 2 lewat *view* `store1_customer`, yang tanpa opsi ini akan membuat baris itu "lenyap" dari *view*). *Catatan: pesan `DETAIL` error tetap dapat menampilkan seluruh isi baris asli.*

3. ***Materialized View* (`CREATE MATERIALIZED VIEW`):**
   Berbeda dengan *view* biasa, *materialized view* **menyimpan query sekaligus baris hasilnya secara fisik** seperti tabel.

| Perbandingan | *View* Biasa | *Materialized View* |
| :--- | :--- | :--- |
| Yang disimpan | Hanya definisi query | Query **dan** baris hasilnya |
| Saat dibaca | Query dijalankan ulang | Membaca baris tersimpan (**sangat cepat**) |
| Kesegaran data | Selalu terkini (*real-time*) | Usang (*stale*) sampai di-`REFRESH` |
| Bisa diubah (`UPDATE`)? | Bisa (jika sederhana) | **Tidak pernah** (read-only) |
| Bisa diberi `INDEX`? | Tidak (pakai indeks tabel asli) | **Ya**, bisa di-index seperti tabel |

- **Cara memperbarui data:** `REFRESH MATERIALIZED VIEW nama_mv;` (menjalankan ulang seluruh query-nya). Selama refresh biasa berjalan, pembaca diblokir. Gunakan **`REFRESH MATERIALIZED VIEW CONCURRENTLY nama_mv;`** agar pembaca tetap bisa mengakses data lama selama pembaruan, dengan syarat MV tersebut sudah memiliki **indeks `UNIQUE`**.

---

## 11.5 Satu Pertanyaan, Empat Cara Penyelesaian

Untuk menjawab *"sewa paling terbaru milik setiap pelanggan"*, keempat cara berikut menghasilkan jawaban yang sama:
- **(a) *Self-Join* (`LEFT JOIN`):** *"Simpan sewa `r` jika tidak ada sewa `later` yang lebih baru"* → jika ada dua sewa di waktu persis sama, keduanya muncul. Sulit diubah jadi Top-3.
- **(b) *Correlated Subquery*:** *"Tanggal sewa = `MAX(tanggal)` pelanggan tersebut"* → mudah dibaca, tetapi sulit diubah jadi Top-3.
- **(c) CTE:** Langkah 1 cari `MAX` per pelanggan, Langkah 2 join kembali ke `rental` → jelas bertahap, tetapi tetap sulit diubah jadi Top-3.
- **(d) *Window Function* (`ROW_NUMBER()`/`RANK()`):** *"Beri nomor dari terbaru ke terlama, ambil nomor 1"* → **paling fleksibel**: mengubah ke *"3 sewa terbaru per pelanggan"* cukup mengganti `rn = 1` menjadi `rn <= 3`!

**Aturan Praktis Memilih:**
- Pakai *subquery* untuk filter sederhana.
- Pakai CTE jika pertanyaan terdiri dari beberapa langkah berurutan.
- Pakai *window function* untuk kasus *first / last / top-N per group* serta membandingkan antar-baris.
- Pilih pendekatan yang **paling cepat dipahami oleh orang yang membaca kodemu**.

---

## 11.6 Latihan Soal & Pembahasan

### Soal 1: Mengatasi Jebakan `NOT IN` dan `NULL`
Kamu diminta mencari daftar film (`film_id`, `title`) yang **belum pernah disewa sama sekali** menggunakan *subquery*. Mengapa query di bawah ini sangat berisiko menghasilkan 0 baris jika suatu saat ada baris korup, dan bagaimana penulisan yang aman?
```sql
SELECT film_id, title
FROM   film
WHERE  film_id NOT IN (
    SELECT i.film_id
    FROM   rental r JOIN inventory i ON i.inventory_id = r.inventory_id
);
```

#### Pembahasan Soal 1
- **Risiko:** Jika `inventory.film_id` boleh bernilai `NULL` dan terdapat satu saja baris dengan `film_id = NULL`, maka `NOT IN` akan berubah menjadi perbandingan `... AND film_id <> NULL` yang menghasilkan `UNKNOWN` untuk seluruh film. Akibatnya, query mengembalikan **0 baris tanpa pesan error**.
- **Versi aman dengan `NOT EXISTS`:**
  ```sql
  SELECT f.film_id, f.title
  FROM   film f
  WHERE  NOT EXISTS (
      SELECT 1
      FROM   rental r
      JOIN   inventory i ON i.inventory_id = r.inventory_id
      WHERE  i.film_id = f.film_id
  );
  ```

---

### Soal 2: *Window Function* — Peringkat dan *Top-N per Grup*
Dari tabel `payment (payment_id, customer_id, amount, payment_date)`, tuliskan query untuk mengambil **2 pembayaran terbesar untuk setiap `customer_id`**. Jika ada nominal yang sama, urutkan berdasarkan `payment_date` terbaru. Jelaskan mengapa filter `<= 2` tidak boleh ditaruh di `WHERE` yang sama dengan `ROW_NUMBER()`.

#### Pembahasan Soal 2
- **Alasan:** Klausa `WHERE` dieksekusi **sebelum** *window function* dihitung, sehingga nilai `ROW_NUMBER()` belum tersedia saat `WHERE` berjalan.
- **Query yang benar (memakai CTE):**
  ```sql
  WITH ranked_payments AS (
      SELECT payment_id, customer_id, amount, payment_date,
             ROW_NUMBER() OVER (
                 PARTITION BY customer_id
                 ORDER BY amount DESC, payment_date DESC, payment_id DESC
             ) AS rn
      FROM   payment
  )
  SELECT payment_id, customer_id, amount, payment_date
  FROM   ranked_payments
  WHERE  rn <= 2
  ORDER  BY customer_id, rn;
  ```
  *(Penambahan `payment_id DESC` berfungsi sebagai tie-breaker akhir agar hasil selalu deterministik jika ada dua pembayaran di tanggal dan nominal yang persis sama).*

---

### Soal 3: *View* vs *Materialized View*
Sebuah dashboard manajemen menampilkan ringkasan omzet bulanan dari jutaan baris transaksi.
1. Jika tim membuat *Materialized View* `mv_omzet_bulanan`, apa yang terjadi sesaat setelah ada 100 pembayaran baru masuk ke tabel `payment`?
2. Mengapa perintah `REFRESH MATERIALIZED VIEW CONCURRENTLY mv_omzet_bulanan;` bisa gagal dengan error, dan apa syarat yang harus ditambahkan?

#### Pembahasan Soal 3
1. Angka di `mv_omzet_bulanan` **tidak langsung berubah (menjadi *stale*/usang)** dan masih menampilkan data sebelum 100 pembayaran baru masuk, karena *materialized view* menyimpan hasil snapshot lama sampai perintah `REFRESH MATERIALIZED VIEW` dijalankan.
2. Perintah `CONCURRENTLY` (yang mengizinkan pembaca tetap membaca saat *refresh* berlangsung) akan **gagal jika *materialized view* belum memiliki indeks `UNIQUE`** (tanpa klausa `WHERE`). Syaratnya, buat dulu `CREATE UNIQUE INDEX ... ON mv_omzet_bulanan (bulan);`.

