# Meeting 4 (Weeks 12–13) — Menulis Kelas C++ yang Benar (*Rule of 3/5, RAII, Smart Pointers, Rule of Zero*)

> **Fokus Materi:** Menghindari bug memori (*memory leak* dan *double free*) pada kelas pemilik sumber daya melalui **Rule of Three**, **Rule of Five (`noexcept`)**, konsep **RAII & Smart Pointers** (`unique_ptr` vs `shared_ptr`), **Rule of Zero**, serta **Virtual Destructor**.

---

## Gambaran Umum Sederhana

Jika sebuah kelas memiliki sumber daya (memori *heap* dari `new[]`, file terbuka, koneksi database, atau *lock*), aturannya sederhana:
> **Ambil satu kali, kembalikan tepat satu kali.**

- **Tidak pernah dikembalikan** $\rightarrow$ **Memory Leak** (memori habis pelan-pelan).
- **Dikembalikan dua kali** $\rightarrow$ **Double Free** (*Undefined Behaviour* / program crash).
- **Dipakai setelah dikembalikan** $\rightarrow$ **Use-After-Free**.

Di C++, kelas pemilik sumber daya mentah (*raw pointer*) hanya akan benar jika mengendalikan cara ia **dihancurkan, disalin, dan dipindahkan**—atau lebih baik lagi, serahkan ke *smart pointer* & `std::vector` agar kita tidak perlu menulis semuanya!

---

## 1. Dua Bug Klasik: *Leak* dan *Shallow Copy*

Jika Anda tidak menulis 5 *special member functions* berikut, compiler akan membuatkannya secara otomatis **member demi member**:
1. `~T()` (destructor) $\rightarrow$ **TIDAK menghapus** target raw pointer!
2. `T(const T&)` (copy constructor) $\rightarrow$ hanya menyalin **alamat pointer**, bukan isi arraynya!
3. `T& operator=(const T&)` (copy assignment) $\rightarrow$ juga hanya menyalin **alamat pointer**!
4. `T(T&&)` dan `T& operator=(T&&)` (move constructor & assignment, C++11+).

### Bug 1: *The Leak* (Tidak ada Destructor)
```cpp
class Buffer {
    int* data;
public:
    Buffer(std::size_t s) : data(new int[s]{}) {}
    // TIDAK ada destructor -> saat Buffer mati, pointer hilang tapi array di heap tetap hidup (LEAK!)
};
```
Di terminal normal, output tampak baik-baik saja! Namun saat dicek dengan `g++ -fsanitize=address`, **LeakSanitizer** akan langsung mendeteksi kebocoran memori (misal 4000 bytes untuk 1000 int).

### Bug 2: *The Shallow Copy / Double Free* (Ada Destructor, Lupa Copy)
Begitu Anda menambahkan `~Buffer() { delete[] data; }`, lalu melakukan `Buffer b = a;`:
- Copy constructor bawaan compiler hanya menyalin **alamat** `data` (misal `0x5020`). Sekarang `a` dan `b` menunjuk ke **satu array yang sama**.
- Mengubah `b.set(0, 99)` ikut mengubah `a.get(0)`.
- Saat keluar dari *scope*, `~Buffer` milik `b` menghapus `0x5020`, lalu `~Buffer` milik `a` menghapus `0x5020` **lagi** $\rightarrow$ **`double free detected`** (crash!).

---

## 2. The Rule of Three

> **Aturan:** Jika suatu kelas butuh salah satu dari **destructor**, **copy constructor**, atau **copy assignment operator** buatan sendiri, hampir pasti ia membutuhkan **ketiganya** (tulis semua tiga, atau jangan tulis sama sekali).

| Fungsi | Tugasnya pada Kelas Pemilik |
| :--- | :--- |
| **Destructor** `~T()` | Mengembalikan resource (`delete[] data;`) |
| **Copy Constructor** `T(const T&)` | Mengalokasikan resource baru dan menyalin nilainya (**deep copy**). Wajib `const T&` agar tidak terjadi copy tak berujung. |
| **Copy Assignment** `T& operator=(const T&)` | Melepas resource lama milik `*this`, menyalin milik `other`, **aman terhadap `a = a`**, lalu `return *this;`. |

### Kode Baku Rule of Three (`Buffer`)
```cpp
~Buffer() { delete[] data; }

Buffer(const Buffer& other)
    : name(other.name + "'"), size(other.size), data(new int[other.size]) {
    std::copy(other.data, other.data + size, data);
}

Buffer& operator=(const Buffer& other) {
    if (this == &other) return *this;       // (1) Cek self-assignment (penting untuk alias v[i] = v[j]!)
    int* fresh = new int[other.size];       // (2) Alokasi & salin DULU (aman jika new melempar error)
    std::copy(other.data, other.data + other.size, fresh);
    delete[] data;                          // (3) Baru hapus array lama (cegah leak!)
    data = fresh;
    size = other.size;
    return *this;                           // (4) Kembalikan *this agar a = b = c bekerja
}
```
> **Alternatif Elegan (*Copy-and-Swap*):** `Buffer& operator=(Buffer other)` menerima parameter *by value* (otomatis dibuatkan salinan oleh copy constructor), menukar isi dengan `std::swap(...)`, lalu `return *this;` (`other` otomatis mati membawa array lama). Aman dari `a = a` tanpa `if`, meski tetap melakukan salinan saat `a = a`.

---

## 3. The Rule of Five (Move Semantics & `noexcept`)

Menyalin array 1000 elemen padahal objek sumbernya sebentar lagi dibuang sangat boros. Lebih baik **curi pointernya** (*move*) dan tinggalkan objek sumber dalam keadaan **kosong tetapi aman dihancurkan (`nullptr`)**.

> **Catatan Penting:** Begitu Anda menulis destructor atau operasi copy sendiri, **compiler mematikan move bawaan secara diam-diam** (`std::move` akan berubah menjadi copy!). Untuk mengaktifkannya, tambahkan 2 fungsi *move* (total jadi **5 fungsi = Rule of Five**):

```cpp
Buffer(Buffer&& other) noexcept
    : name(other.name + "*"), size(other.size), data(other.data) { // curi
    other.data = nullptr;                   // WAJIB null-kan sumber (delete[] nullptr aman)
    other.size = 0;
}

Buffer& operator=(Buffer&& other) noexcept {
    if (this == &other) return *this;
    delete[] data;                          // lepas milik sendiri dulu
    data = other.data;                      // curi milik other
    size = other.size;
    other.data = nullptr;
    other.size = 0;
    return *this;
}
```
- **`std::move(a)` sendiri tidak memindahkan apa-apa:** ia hanya *cast* yang memberi izin kepada compiler: *"Anda boleh mencuri isi `a`"*. Setelah di-move, jangan membaca isi `a` lagi—hanya boleh diisi ulang atau dihancurkan.
- **Mengapa `noexcept` WAJIB?** Saat `std::vector` penuh dan memperbesar kapasitasnya, ia harus memindahkan semua elemen ke array baru. Jika move constructor **tidak** bertanda `noexcept`, `std::vector` takut move gagal di tengah jalan dan meninggalkan vector rusak, sehingga ia **diam-diam memilih menyalin (*copy*) semua elemen** alih-alih memindahkan! (Dalam demo 5 elemen, tanpa `noexcept` terjadi `7 copies, 0 moves`; dengan `noexcept` menjadi `0 copies, 7 moves`).

---

## 4. RAII & Smart Pointers (`<memory>`)

**RAII (*Resource Acquisition Is Initialization*):** Ikatkan setiap sumber daya ke masa hidup sebuah objek—**ambil di constructor, lepas di destructor**. Karena C++ otomatis memanggil destructor saat keluar dari scope (baik selesai normal, *early return*, maupun *exception*), Anda **tidak perlu lagi menulis `delete` manual**! (`std::vector`, `std::string`, dan `std::ofstream` adalah contoh RAII).

**Smart Pointers** adalah pembungkus RAII khusus untuk objek *heap*:

| Aspek | `std::unique_ptr<T>` | `std::shared_ptr<T>` |
| :--- | :--- | :--- |
| **Jumlah Pemilik** | **Tepat 1 pemilik** (*sole ownership*) | **Banyak pemilik** (*shared ownership*) |
| **Bisa di-copy?** | **TIDAK (`= delete`)** — langsung *compile error*! | **Bisa** — menambah `use_count()` (+1) |
| **Move** | Memindahkan kepemilikan (`std::move`), sumber jadi kosong | Memindahkan satu bagian kepemilikan |
| **Kapan Dihapus?** | Saat satu-satunya pemilik mati | Saat pemilik terakhir mati (`use_count() == 0`) |
| **Cara Membuat** | `std::make_unique<T>(args...)` (C++14) | `std::make_shared<T>(args...)` |
| **Biaya (*Overhead*)** | **Nol** (setara raw pointer) | Butuh *control block* untuk penghitung referensi |
| **Kaitan Meeting 1** | **Composition** lewat pointer | **Aggregation** |

> **Aturan Pakai:** Selalu mulai dari `std::unique_ptr` dan `std::make_unique` (hindari `new` mentah!). Hanya gunakan `std::shared_ptr` jika kepemilikan memang benar-benar dibagi bersama (`unique_ptr` bisa dikonversi ke `shared_ptr`, tidak sebaliknya).

---

## 5. The Rule of Zero

> *"Special member function terbaik adalah yang tidak pernah Anda tulis."*

Jika seluruh member di dalam kelas Anda sudah mengelola memorinya sendiri (`std::string`, `std::vector`, `unique_ptr`, `shared_ptr`), maka destructor, copy, dan move buatan compiler **sudah 100% benar (deep copy & aman)**!

```cpp
class Buffer {
    std::string name;
    std::vector<int> data;                  // vector mengelola array int secara otomatis!
public:
    Buffer(const std::string& n, std::size_t s) : name(n), data(s) {}
    // TANPA destructor, TANPA copy/move ctor, TANPA operator= -> 0 baris boilerplate!
    void set(std::size_t i, int v) { data[i] = v; }
    int get(std::size_t i) const { return data[i]; }
};
```
*(C++ Core Guidelines C.21: Jika Anda mendefinisikan atau `=delete` salah satu dari copy/move/destructor, aturlah semuanya).*

### Panduan Cepat: Zero, Three, atau Five?
1. Bisa dipegang tipe standar (`vector`, `string`, smart pointer)? $\rightarrow$ **Rule of Zero** (jangan tulis apa-apa).
2. Kelas memang khusus mengelola resource mentah (`new[]`, C handle)? $\rightarrow$ Minimal **Rule of Three**.
3. Objek akan dikembalikan dari fungsi / disimpan di `vector` / dipindahkan? $\rightarrow$ **Rule of Five** (+ move `noexcept`).
4. Tidak boleh pernah disalin (misal file/mutex)? $\rightarrow$ **`= delete` fungsi copy**, pertahankan fungsi move.
5. Dipakai lewat pointer kelas induk (polimorfik)? $\rightarrow$ Tambahkan **`virtual ~Base() = default;`**.

---

## 6. Virtual Destructors

Dalam polimorfisme, kita sering menyimpan objek turunan lewat pointer kelas induk (`Shape* s = new Circle(2.0);` atau `std::vector<std::unique_ptr<Shape>>`).
- Jika `~Shape()` **tidak `virtual`**, `delete s;` hanya memanggil `~Shape()` berdasarkan tipe statis pointer, dan **`~Circle()` DILEWATI**! Akibatnya resource milik `Circle` bocor (*Undefined Behaviour* / ASan melaporkan `new-delete-type-mismatch`).
- **Solusi (1 kata kunci):** Jadikan destructor kelas dasar selalu **`virtual`**:
  ```cpp
  class Shape {
  public:
      virtual double area() const = 0;
      virtual ~Shape() = default;           // ~Circle() jalan dulu, baru ~Shape()
  };
  ```

---

## Kesalahan Umum yang Harus Dihindari
- Menulis destructor lalu berhenti di situ (memicu *double free* akibat copy bawaan compiler).
- `operator=` menghapus `data` lama sebelum mengecek `this == &other`.
- Lupa men-set `other.data = nullptr;` di fungsi move.
- Lupa menulis `noexcept` pada move constructor (membuat `std::vector` melakukan copy diam-diam).
- Tetap membaca isi objek setelah di-`std::move`.
- Menggunakan `shared_ptr` di mana-mana "biar aman" padahal cukup `unique_ptr`.
- Kelas induk polimorfik tanpa `virtual` destructor.

---

## Latihan Self-Check & Pembahasan (Dari Slide)

### Bagian A: Special Member Apa yang Harus Ditulis?
1. **`Report` menyimpan `std::string title` dan `std::vector<int> pages`:**
   - **Jawaban:** **Tidak perlu menulis apa pun (Rule of Zero)** — `std::string` dan `std::vector` sudah mengelola memorinya sendiri.
2. **`Image` menyimpan `unsigned char* pixels` yang dialokasikan dengan `new[]`:**
   - **Jawaban:** **Rule of Three** (minimal destructor, copy constructor, copy assignment) atau **Rule of Five** (tambah `noexcept` move constructor & move assignment).
3. **`Session` menyimpan `std::unique_ptr<Connection>`. Bisakah disalin? Dipindahkan?**
   - **Jawaban:** **Tidak bisa disalin** (copy constructor terhapus karena `unique_ptr` hanya punya 1 pemilik), **bisa dipindahkan (*moved*)**.
4. **`Animal` selalu dipakai lewat `std::unique_ptr<Animal>` yang menunjuk ke `Dog` atau `Cat`:**
   - **Jawaban:** `Animal` wajib memiliki **`virtual ~Animal() = default;`**.

### Bagian B: Apa yang Terjadi?
5. `auto p = std::make_unique<Buffer>("P", 2); auto q = p;`
   - **Jawaban:** **Compile error**, karena `std::unique_ptr` tidak bisa disalin (`auto q = std::move(p);` baru valid).
6. `auto a = std::make_shared<int>(1); auto b = a; auto c = b;` Berapa `a.use_count()`?
   - **Jawaban:** **`3`** (`a`, `b`, dan `c` sama-sama memiliki satu `int` tersebut).
7. Sebuah `operator=` dimulai langsung dengan `delete[] data;` lalu menyalin `other.data`. Apa yang terjadi saat `v[i] = v[j]` dengan `i == j`?
   - **Jawaban:** **Self-assignment bug (`heap-use-after-free`)**! Baris pertama menghapus array miliknya sendiri, lalu baris berikutnya mencoba membaca dari array yang baru saja dihapus.

### Bagian C & D: Prediksi Output & Debug
8. `{ Buffer a("A", 3); Buffer b = a; }` — urutkan pesan keluarnya (seperti Demo 3):
   - **Jawaban:**
     1. `acquire A (3 ints)` (constructor `a`)
     2. `copy A' from A` (copy constructor `b`)
     3. `release A'` (destructor `b` keluar scope dulu — urutan terbalik)
     4. `release A` (destructor `a`)
9. `auto p = std::make_unique<Resource>("P"); auto q = std::move(p);` Apa hasil `p ? "owner" : "empty"`, dan kapan `P` dilepas?
   - **Jawaban:** Mencetak **`"empty"`** (karena kepemilikan pindah ke `q`), dan `P` dilepas **saat `q` keluar dari scope** (bukan `p`).
10. **Bug pada kelas `Tags`:**
    ```cpp
    class Tags { std::string* items; std::size_t n;
    public:
        explicit Tags(std::size_t k) : items(new std::string[k]), n(k) {}
        ~Tags() { delete[] items; }
        Tags(const Tags& o) : items(new std::string[o.n]), n(o.n) { std::copy(o.items, o.items + n, items); }
    };
    int main() { Tags a(3), b(5); b = a; }
    ```
    - **Apa yang salah di `main`?** `Tags` memiliki destructor dan copy constructor, tetapi **tidak menulis `operator=`** (melanggar Rule of Three)! Pada `b = a;`, compiler memakai assignment dangkal sehingga `b`'s 5 string bocor (*leak*) dan `a` serta `b` menunjuk ke array yang sama $\rightarrow$ ***double free*** saat keluar dari `main`!
    - **Perbaikan terkecil:** Tambahkan **`Tags& operator=(const Tags& o)`** (dengan cek `this == &o`, alokasi baru, `delete[] items;`, lalu salin) — atau lebih baik lagi ganti `std::string* items` menjadi `std::vector<std::string> items` (Rule of Zero).

