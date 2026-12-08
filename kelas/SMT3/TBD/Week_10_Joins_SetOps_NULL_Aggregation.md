# Week 10: *Joins*, Operasi Himpunan, Semantik `NULL`, dan Agregasi

Setelah tabel dipecah oleh normalisasi di Week 9, Week 10 membahas cara **membaca dan menggabungkan kembali data** secara akurat. Fokus utamanya adalah jenis-jenis *join*, jebakan nilai `NULL` (logika tiga nilai), operasi himpunan, agregasi `GROUP BY`, serta bahaya *fan-out* yang diam-diam menggelembungkan laporan angka.

---

## 10.1 Dataset `sakila-lite` & *Edge Cases* Bawaan

### Konsep Inti

Mulai Week 10–15, `sakila-lite` berkembang menjadi **11 tabel** (ditambah `category`, `film_category` untuk relasi M:N, dan `store` untuk Yogyakarta & Jakarta). Seluruh tabel hidup di dalam skema `sakila`, sehingga setiap sesi baru dimulai dengan `SET search_path TO sakila;`.

### Kasus Pinggiran (*Edge Cases*) yang Sengaja Ditanam

Kasus-kasus ini ditanam khusus untuk menguji apakah query kita sudah benar atau masih rapuh:

| *Edge Case* | Data Spesifik di `sakila-lite` | Muncul / Menjebak di Topik |
| :--- | :--- | :--- |
| Film tanpa salinan di `inventory` | Film 22 (`PENGABDI SETAN`) | *Outer joins*, *anti-joins* |
| Film dengan `length = NULL` | Film 22 (`PENGABDI SETAN`) | `AVG`, `ORDER BY` |
| Film tanpa kategori | Film 20 (`AMELIE HELLFIGHTERS`) | *Inner vs outer join* |
| Film dengan **2 kategori** | Film 5 (`AFRICAN EGG`: Documentary & Family) | Baris berulang saat *join* |
| Kategori tanpa film | `Music` | `FULL JOIN` |
| Pelanggan tanpa riwayat sewa | Customer 12 (`NOVI KURNIA`) | Menghitung dengan `LEFT JOIN` |
| Sewa belum dibayar | Rental 7 (tanpa baris di `payment`) | `rental LEFT JOIN payment` |
| Sewa belum dikembalikan | 5 rental dengan `return_date IS NULL` | `NULL` pada aritmetika |
| Pelanggan tanpa email | Customer 3 dan 9 (Catatan: di slide lain kadang disebut 3 & 5) | `= NULL` vs `IS NULL` |

---

## 10.2 Menggabungkan Tabel (*Cross*, *Inner*, dan *Self Join*)

### Konsep Inti

Normalisasi menyimpan setiap fakta sekali saja (tabel `rental` hanya berisi `inventory_id` dan `customer_id`). **Join** menyandingkan kembali baris-baris dari tabel berbeda berdasarkan kecocokan *foreign key* dan *primary key*.

### Penjelasan Sederhana

1. **`CROSS JOIN` (Perkalian Kartesian):**
   Memasangkan **setiap baris** tabel A dengan **setiap baris** tabel B (`12 customer × 2 store = 24 baris`). Menulis `FROM customer, store` (pakai koma tanpa syarat join) menghasilkan *Cartesian product* yang sama. Secara konseptual, setiap join adalah `CROSS JOIN` yang disaring oleh syarat kecocokan.

2. **`INNER JOIN` (`JOIN`):**
   Hanya menyimpan pasangan yang cocok (`ON s.store_id = c.store_id`).
   - Gunakan **alias tabel** (`customer c`, `store s`) agar ringkas. *Ingat: setelah memberi alias `c`, kamu wajib memakai `c.first_name`, bukan `customer.first_name` lagi.*
   - Jika ada kolom bernama sama di kedua tabel (misal `store_id`), **wajib beri awalan alias** (`c.store_id`), atau akan error `column reference "store_id" is ambiguous`.
   - **`USING (store_id)`:** Cara singkat jika nama kolom di kedua tabel sama persis; kolomnya otomatis hanya muncul **satu kali** di hasil sehingga tidak ambigu.

3. **Mengapa `NATURAL JOIN` Berbahaya?**
   `NATURAL JOIN` otomatis mencocokkan **semua kolom yang kebetulan bernama sama** di kedua tabel.
   - Awalnya `film_category NATURAL JOIN category` cocok (22 baris) karena hanya `category_id` yang sama.
   - Begitu nanti ada `ALTER TABLE` yang menambah kolom `last_update` di kedua tabel dengan nilai default berbeda, `NATURAL JOIN` diam-diam ikut mencocokkan `last_update` → menghasilkan **0 baris tanpa pesan error**!
   - **Aturan:** Selalu pakai **`ON`** atau **`USING`** di kode sungguhan.

4. **Rantai *Foreign Key* & Menggandanya Baris:**
   - Untuk menggabungkan `n` tabel yang saling terhubung, kita butuh **`n - 1` syarat join** mengikuti panah FK.
   - **Hati-hati:** Melakukan join ke arah sisi **"many" (1:N atau M:N)** bisa membuat jumlah baris bertambah! Contoh: ada `45` rental, tetapi setelah di-join ke `film_category`, jumlahnya menjadi **`48` baris** karena 3 rental milik `AFRICAN EGG` masing-masing terduplikasi menjadi 2 baris (Documentary dan Family).

5. **`SELF-JOIN` (Tabel Di-join dengan Dirinya Sendiri):**
   Digunakan untuk membandingkan baris dalam tabel yang sama (misal mencari pasangan film ber-rating dan harga sewa sama) dengan membuat dua alias (`film a` dan `film b`).
   - Tanpa syarat ID: muncul 46 baris (film dipasangkan dengan dirinya sendiri + tiap pasangan muncul 2x).
   - Pakai `a.film_id <> b.film_id`: 24 baris (masih ada pasangan bolak-balik: A-B dan B-A).
   - Pakai **`a.film_id < b.film_id`**: **12 baris** (setiap pasangan unik muncul tepat sekali!).

---

## 10.3 *Outer Joins* (`LEFT`, `RIGHT`, `FULL`) dan *Anti-Join*

### Konsep Inti

*Inner join* membuang baris yang tidak punya pasangan (misalnya Novi Kurnia yang belum pernah menyewa langsung lenyap). *Outer join* mempertahankan baris tak berpasangan tersebut dengan mengisi kolom tabel pasangannya memakai **`NULL`**.

### Penjelasan Sederhana

| Jenis Join (`A ... JOIN B`) | Baris yang Dipertahankan |
| :--- | :--- |
| `[INNER] JOIN` | Hanya pasangan yang cocok di A dan B |
| `LEFT [OUTER] JOIN` | Semua cocok + sisa baris **A** yang tak punya pasangan |
| `RIGHT [OUTER] JOIN` | Semua cocok + sisa baris **B** yang tak punya pasangan |
| `FULL [OUTER] JOIN` | Semua cocok + sisa baris **A dan B** yang tak punya pasangan |

*(Catatan: `rental RIGHT JOIN customer` sama persis dengan `customer LEFT JOIN rental`. Kebanyakan developer selalu memakai `LEFT JOIN` dengan menaruh tabel utama di sebelah kiri).*

#### 3 Pola Penting *Outer Join*:

1. **`FULL JOIN` untuk Cek Kualitas Data:**
   Mencari kedua ujung yang terputus sekaligus (film tanpa kategori DAN kategori tanpa film):
   ```sql
   SELECT f.title, cat.name
   FROM film f
   FULL JOIN film_category fc ON fc.film_id = f.film_id
   FULL JOIN category cat ON cat.category_id = fc.category_id
   WHERE f.film_id IS NULL OR cat.category_id IS NULL;
   ```

2. ***Anti-Join* (Mencari Baris yang TIDAK Punya Pasangan):**
   Pola: **`LEFT JOIN` + `WHERE right_table.pk IS NULL`**.
   ```sql
   -- Pelanggan yang belum pernah menyewa sama sekali (NOVI)
   SELECT c.customer_id, c.first_name
   FROM customer c
   LEFT JOIN rental r ON r.customer_id = c.customer_id
   WHERE r.rental_id IS NULL;
   ```
   *Penting:* Selalu uji **Primary Key** tabel kanan (`r.rental_id`), karena PK tidak pernah bernilai `NULL` pada baris yang benar-benar cocok.

3. **Jebakan Klasik `LEFT JOIN` (Filter Tabel Kanan di `WHERE`):**
   - Jika ingin menampilkan *"semua pelanggan beserta sewa mereka sejak 15 Oktober"*, lalu menulis `WHERE r.rental_date >= '2026-10-15'`, maka pelanggan tanpa sewa Oktober memiliki `r.rental_date = NULL`. Karena `NULL >= '2026-10-15'` bernilai `UNKNOWN`, `WHERE` membuang mereka—**`LEFT JOIN` berubah diam-diam menjadi `INNER JOIN`!**
   - **Aturan Emas:** Syarat untuk **tabel kanan** pada `LEFT JOIN` letakkan di **`ON`** (`... AND r.rental_date >= '2026-10-15'`); syarat untuk **tabel kiri** letakkan di **`WHERE`**.

4. **Menghitung dengan `LEFT JOIN` (`COUNT(*)` vs `COUNT(col)`):**
   - `COUNT(*)` menghitung jumlah baris hasil join, sehingga Novi yang punya 1 baris *NULL-padded* tetap terhitung **`1`**.
   - **`COUNT(r.rental_id)`** hanya menghitung nilai non-`NULL`, sehingga Novi terhitung **`0`** (jumlah sewa sebenarnya).

---

## 10.4 Semantik `NULL` (*Three-Valued Logic*)

### Konsep Inti

Di SQL, `NULL` bukan angka nol atau string kosong—`NULL` berarti **tidak diketahui (*unknown*) atau hilang**. Setiap perbandingan biasa (`=`, `<>`, `<`, `>`) yang melibatkan `NULL` tidak menghasilkan `TRUE` maupun `FALSE`, melainkan **`UNKNOWN`**.

### Penjelasan Sederhana

1. **Logika Tiga Nilai (*Three-Valued Logic*):**
   - `TRUE AND UNKNOWN` = **`UNKNOWN`**
   - `FALSE AND UNKNOWN` = **`FALSE`**
   - `TRUE OR UNKNOWN` = **`TRUE`**
   - `FALSE OR UNKNOWN` = **`UNKNOWN`**
   - `NOT UNKNOWN` = **`UNKNOWN`**
   - Ingat: **`WHERE` hanya meloloskan baris jika kondisinya `TRUE`**.

2. **Cara Aman Membandingkan `NULL`:**
   - `email = NULL` selalu `UNKNOWN` (0 baris). Gunakan **`IS NULL`** atau **`IS NOT NULL`**.
   - `email <> 'mary.smith@example.com'` diam-diam membuang baris yang email-nya `NULL`! Untuk memperlakukan `NULL` seperti nilai biasa, gunakan **`IS DISTINCT FROM`** (tidak sama, aman dari `NULL`) dan **`IS NOT DISTINCT FROM`** (sama, aman dari `NULL`).

3. **Jebakan `NOT IN` dengan `NULL`:**
   `rating NOT IN ('G', 'PG', NULL)` diterjemahkan menjadi:
   `rating <> 'G' AND rating <> 'PG' AND rating <> NULL` → bagian terakhir selalu `UNKNOWN`, sehingga seluruh ekspresi tidak pernah `TRUE` dan mengembalikan **0 baris tanpa error**! (Di Week 11 kita akan melihat bahwa jebakan ini sering datang dari *subquery*, dan solusinya adalah `NOT EXISTS`).

4. **Fungsi Pembantu, Aritmetika, *Sorting*, & Agregat:**
   - **`COALESCE(a, b, ...)`:** Mengembalikan argumen pertama yang **tidak `NULL`** (misal `COALESCE(email, '(no email)')`).
   - **`NULLIF(a, b)`:** Mengembalikan `NULL` jika `a = b`, selain itu mengembalikan `a`. Sangat berguna mencegah error pembagian nol: `10 / NULLIF(x, 0)`.
   - **Aritmetika:** Operasi apa pun dengan `NULL` menghasilkan `NULL` (misal `length + 10` atau `return_date - rental_date` untuk film yang belum kembali).
   - **Sorting (`ORDER BY`):** PostgreSQL menganggap `NULL` **lebih besar dari semua nilai lain** → `NULL` berada di **akhir** saat `ASC`, dan di **awal** saat `DESC`. Selalu tulis eksplisit **`NULLS LAST`** (misal `ORDER BY length DESC NULLS LAST`).
   - **Agregat:** `AVG`, `SUM`, `MIN`, `MAX`, dan `COUNT(col)` **mengabaikan `NULL`**. Hanya `COUNT(*)` yang menghitung seluruh baris. Contoh: rata-rata `AVG(length)` = `99.10` (dari 21 film berdurasi), berbeda dengan `AVG(COALESCE(length, 0))` = `94.59` (yang menganggap film tanpa durasi panjangnya 0 menit!).

---

## 10.5 Operasi Himpunan (*Set Operations*)

### Konsep Inti

Jika *join* meletakkan kolom dari dua tabel **bersebelahan (horizontal)**, operasi himpunan menumpuk baris dari dua hasil query **ke atas-bawah (vertikal)**.

### Penjelasan Sederhana

1. **Tiga Operator Utama:**
   - **`UNION`:** Gabungan A atau B (menghapus duplikat). **`UNION ALL`** mempertahankan semua baris tanpa menghapus duplikat (jauh lebih cepat karena tidak butuh proses *sort*/*hash* untuk deduplikasi—pakai `UNION ALL` jika duplikat memang ingin disimpan atau tidak mungkin terjadi).
   - **`INTERSECT`:** Irisan (muncul di A **dan** B).
   - **`EXCEPT`:** Selisih (muncul di A **tetapi tidak** di B). **Tidak simetris:** `A EXCEPT B ≠ B EXCEPT A`. Cocok misalnya untuk daftar *win-back* pemasaran (pelanggan aktif September yang tidak menyewa lagi di Oktober).

2. **Aturan Wajib & Perlakuan `NULL`:**
   - Kedua query harus punya **jumlah kolom sama** dan **tipe data kompatibel**, dicocokkan berdasarkan **posisi** (bukan nama).
   - Nama kolom hasil mengikuti **query pertama**.
   - `ORDER BY` dan `LIMIT` ditulis di **paling akhir** dan berlaku untuk keseluruhan hasil gabungan.
   - **Perbedaan penting dengan `=`:** Operasi himpunan (`UNION`, `INTERSECT`, `EXCEPT`), `DISTINCT`, dan `GROUP BY` menganggap **dua `NULL` sebagai sama/duplikat** (seperti `IS NOT DISTINCT FROM`), sehingga `UNION` hanya menyisakan satu `NULL`.

3. **Kapan Pakai Operasi Himpunan vs *Join*?**

| Kebutuhan | Operasi Himpunan | Padanan *Join* |
| :--- | :--- | :--- |
| Di A **dan** di B | `INTERSECT` | Inner join semua kolom + `DISTINCT` |
| Di A **tapi bukan** di B | `EXCEPT` | *Anti-join* (`LEFT JOIN ... WHERE b.key IS NULL`) |
| Di A **atau** di B | `UNION` | Tidak ada (baris ditumpuk) |
| Mengambil kolom dari kedua tabel | Tidak bisa | `JOIN` |

*(Catatan: Saat ada `NULL`, `EXCEPT` dan *anti-join* bisa memberi hasil berbeda karena `EXCEPT` menganggap dua `NULL` sama).*

---

## 10.6 Agregasi, Urutan Logika Query, & Jebakan *Fan-Out*

### Konsep Inti

Fungsi agregat (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) meringkas banyak baris menjadi satu nilai. Tanpa `GROUP BY`, seluruh tabel dianggap satu grup (1 baris hasil).

### Penjelasan Sederhana

1. **Aturan `GROUP BY`:**
   Setiap kolom di klausa `SELECT` **harus** ada di dalam `GROUP BY` atau di dalam fungsi agregat.
   - *Pengecualian di PostgreSQL:* Jika kamu melakukan `GROUP BY c.customer_id` (Primary Key dari `customer`), PostgreSQL mengizinkan kamu memilih `c.first_name, c.last_name` tanpa menuliskannya di `GROUP BY` karena PK secara fungsional menentukan kolom lain di tabel tersebut. (Namun jika kolom berasal dari tabel lain seperti `s.city`, tetap wajib dimasukkan ke `GROUP BY`).

2. **Urutan Logika Eksekusi Query:**
   $$\text{FROM/JOIN} \rightarrow \text{WHERE} \rightarrow \text{GROUP BY} \rightarrow \text{HAVING} \rightarrow \text{SELECT} \rightarrow \text{ORDER BY} \rightarrow \text{LIMIT}$$
   - Karena `SELECT` dievaluasi **setelah** `WHERE`, `GROUP BY`, dan `HAVING`, **alias yang dibuat di `SELECT` tidak dikenal di `WHERE` maupun `HAVING`**, tetapi **bisa dipakai di `ORDER BY`**.
   - **`WHERE`** menyaring **baris** *sebelum* pengelompokan (tidak boleh ada fungsi agregat di `WHERE`).
   - **`HAVING`** menyaring **grup** *setelah* pengelompokan.

3. **Agregasi Bersyarat (`FILTER` vs `CASE`):**
   ```sql
   SELECT i.store_id,
          COUNT(*) AS rentals,
          COUNT(*) FILTER (WHERE r.return_date IS NULL) AS still_out,
          SUM(CASE WHEN r.return_date IS NULL THEN 1 ELSE 0 END) AS still_out_case
   FROM rental r JOIN inventory i USING (inventory_id)
   GROUP BY i.store_id;
   ```
   `FILTER (WHERE ...)` lebih ringkas (khas standar SQL/PostgreSQL), sedangkan `CASE` lebih portabel di DBMS lain.

4. **Top-N & Nilai Seri (*Ties*):**
   Jika 3 film seri di peringkat ke-2 dengan 4 kali sewa, `ORDER BY rentals DESC LIMIT 3` akan memotong secara acak salah satunya. Gunakan **`FETCH FIRST 3 ROWS WITH TIES`** atau tambahkan kolom pemecah seri (*tie-breaker*) di `ORDER BY`.

5. **Jebakan Paling Berbahaya: *Fan-Out* Menggelembungkan `SUM`!**
   Misalnya total pendapatan asli tabel `payment` adalah **`131.56`**. Jika kamu me-join `payment → rental → inventory → film_actor` lalu menghitung `SUM(p.amount)`, hasilnya melonjak menjadi **`389.69`** (padahal tidak ada error sama sekali!).
   - **Mengapa?** Karena setiap film rata-rata punya 3 aktor di `film_actor`, sehingga setiap baris pembayaran berlipat 3 kali dan dijumlahkan 3 kali! Hal serupa terjadi pada `revenue per category` (`143.53` vs `131.56`) karena `AFRICAN EGG` ada di 2 kategori.
   - **PERINGATAN:** `SUM(DISTINCT amount)` **BUKAN solusi!** Jika pelanggan membayar `4.99` dua kali untuk 2 film berbeda, `DISTINCT` akan menghapus salah satunya sehingga totalnya malah berkurang (`14.96` bukannya `22.94`).
   - **3 Cara Menghindari *Fan-Out*:**
     1. Hanya *join* tabel yang benar-benar dibutuhkan oleh pertanyaan.
     2. Cek jumlah baris sebelum percaya pada `SUM`: bandingkan `COUNT(*)` dengan `COUNT(DISTINCT p.payment_id)`.
     3. Agregasi setiap cabang `1:N` secara terpisah terlebih dahulu (pakai *subquery* / CTE di Week 11), baru di-*join*.

---

## 10.7 Latihan Soal & Pembahasan

### Soal 1: `LEFT JOIN` yang Diam-Diam Rusak
Seorang analis ingin menampilkan **semua kategori film** yang ada di tabel `category`, beserta jumlah film ber-rating `'PG'` di masing-masing kategori (kategori yang tidak punya film `'PG'` harus tetap muncul dengan angka `0`). Ia menulis query berikut:
```sql
SELECT cat.name, COUNT(*) AS pg_films
FROM category cat
LEFT JOIN film_category fc ON fc.category_id = cat.category_id
LEFT JOIN film f ON f.film_id = fc.film_id
WHERE f.rating = 'PG'
GROUP BY cat.category_id, cat.name;
```
Temukan **dua kesalahan fatal** pada query tersebut dan tuliskan versi yang benar!

#### Pembahasan Soal 1
- **Kesalahan 1 (`WHERE f.rating = 'PG'`):** Kondisi filter untuk tabel sebelah kanan (`film`) diletakkan di `WHERE`. Akibatnya, kategori tanpa film (seperti `Music`) atau tanpa film `'PG'` memiliki `f.rating = NULL`. Karena `NULL = 'PG'` adalah `UNKNOWN`, `WHERE` membuang seluruh baris tersebut—merusak `LEFT JOIN` menjadi `INNER JOIN`!
- **Kesalahan 2 (`COUNT(*)`):** `COUNT(*)` menghitung baris *NULL-padded*, sehingga kategori yang tidak punya film `'PG'` tetap akan terhitung `1` alih-alih `0`.
- **Perbaikan yang benar:** Pindahkan syarat tabel kanan ke klausa `ON` (atau hitung di dalam `COUNT(*) FILTER`) dan hitung `f.film_id`:
  ```sql
  SELECT cat.name, COUNT(f.film_id) AS pg_films
  FROM category cat
  LEFT JOIN film_category fc ON fc.category_id = cat.category_id
  LEFT JOIN film f ON f.film_id = fc.film_id AND f.rating = 'PG'
  GROUP BY cat.category_id, cat.name
  ORDER BY cat.name;
  ```

---

### Soal 2: Jebakan `NULL` dan Operasi Himpunan
Tabel `customer` memiliki 12 baris: 10 pelanggan punya email unik, dan 2 pelanggan (ID 3 & 9) kolom `email`-nya `NULL`.
1. Berapa baris yang dihasilkan oleh `SELECT COUNT(*) FROM customer WHERE email <> 'mary.smith@example.com';`? Bagaimana agar pelanggan tanpa email juga ikut terhitung?
2. Berapa baris yang dihasilkan oleh query berikut?
   ```sql
   SELECT email FROM customer WHERE email IS NULL
   UNION
   SELECT email FROM customer WHERE email IS NULL;
   ```

#### Pembahasan Soal 2
1. Query pertama hanya menghasilkan **`9`** (bukan `11`), karena untuk 2 pelanggan tanpa email, `NULL <> 'mary.smith@example.com'` bernilai `UNKNOWN` sehingga dibuang oleh `WHERE`. Agar keduanya ikut terhitung, gunakan operator aman-NULL:
   `WHERE email IS DISTINCT FROM 'mary.smith@example.com'` → menghasilkan **`11`**.
2. Menghasilkan **`1` baris** (bernilai `NULL`). Berbeda dengan operator `=`, operasi himpunan `UNION` menganggap dua nilai `NULL` sebagai duplikat sehingga menyatukannya menjadi satu baris (kecuali jika memakai `UNION ALL` yang akan menghasilkan `4` baris).

---

### Soal 3: Mendeteksi dan Mencegah *Fan-Out*
Manajer ingin melihat total uang yang dibayar tiap pelanggan (`customer`), sekaligus berapa kali mereka menyewa (`rental`). Seseorang menggabungkan `customer`, `rental`, dan `payment` dalam satu query:
```sql
SELECT c.customer_id, COUNT(r.rental_id) AS jml_sewa, SUM(p.amount) AS total_bayar
FROM customer c
LEFT JOIN rental r ON r.customer_id = c.customer_id
LEFT JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id;
```
Jika Pelanggan 1 punya **6 rental** dan **6 pembayaran** (masing-masing senilai total `22.94`), berapa angka `jml_sewa` dan `total_bayar` yang keluar dari query di atas, dan mengapa query itu salah?

#### Pembahasan Soal 3
- **Mengapa salah:** `rental` dan `payment` sama-sama berelasi **1:N** terhadap `customer`, tetapi di-join langsung secara paralel lewat `customer_id`! Terjadi perkalian silang (*Cartesian fan-out*) per pelanggan: setiap dari 6 rental dipasangkan dengan setiap dari 6 pembayaran → **`6 × 6 = 36` baris** untuk Pelanggan 1!
- **Hasil yang keluar:**
  - `jml_sewa` (`COUNT(r.rental_id)`) menjadi **`36`** (padahal aslinya 6).
  - `total_bayar` (`SUM(p.amount)`) menjadi **`6 × 22.94 = 137.64`** (menggelembung 6 kali lipat!).
- **Cara mencegah:** Selalu cek `COUNT(*)` vs `COUNT(DISTINCT id)`, dan hitung masing-masing cabang `1:N` secara terpisah (misalnya menggunakan CTE/subquery di Week 11, atau join `payment` ke `rental` jika setiap payment memang merujuk satu `rental_id` spesifik dan sudah dicek kardinalitasnya).

