# Meeting 3 (Week 11) — Generic Programming & Templates

> **Fokus Materi:** Menulis satu algoritma atau struktur data sebagai "cetakan" (*stencil*) agar compiler mencetak versi nyatanya untuk tiap tipe saat kompilasi—meliputi *function template*, *type deduction*, *class template*, *specialization*, *variadic template*, dan praktik penempatannya di file header.

---

## Gambaran Umum Sederhana

Bayangkan Anda butuh fungsi `maxInt(int, int)`, `maxDouble(double, double)`, dan `maxString(string, string)`. Logikanya sama persis (`(a > b) ? a : b`), yang berubah hanya **tipe datanya**. Menulisnya berkali-kali rawan bug jika salah satu lupa diperbarui.

**Generic Programming dengan Template** solusinya: jadikan **tipe data sebagai parameter** (`T`). Anda menulis cetakannya satu kali, lalu **compiler** yang mencetak fungsi/kelas nyatanya untuk setiap tipe yang Anda pakai pada saat **compile time** (*instantiation*). Saat program dijalankan (*runtime*), tidak ada lagi sisa template—semuanya sudah menjadi kode mesin biasa secepat tulisan tangan.

---

## 1. Function Templates & Instantiation

```cpp
template <typename T>                       // T adalah placeholder tipe
T maximum(T a, T b) {
    return (a > b) ? a : b;
}
```
- `maximum` sendiri belum menjadi fungsi nyata; ia baru menjadi **resep** (*recipe*).
- Begitu Anda memanggil `maximum(5, 10)`, compiler menghasilkan `int maximum(int, int)`. Jika memanggil `maximum(3.14, 2.71)`, compiler mencetak fungsi terpisah `double maximum(double, double)`.
- **Bukti tiap tipe punya fungsi terpisah:** Jika ada variabel `static int calls = 0;` di dalam `maximum`, memanggil `maximum(1, 2)` $\rightarrow$ `maximum(3, 4)` $\rightarrow$ `maximum(1.5, 2.5)` $\rightarrow$ `maximum(5, 6)` akan mencetak hitungan **`1, 2, 1, 3`** (versi `double` punya counter sendiri!).

---

## 2. Type Deduction: Bagaimana Compiler Menebak `T`

Ada dua cara memanggil template fungsi:
1. **Explicit:** `maximum<double>(3, 4.5);` — Anda menentukan `T = double`, lalu `3` dikonversi normal menjadi `3.0`.
2. **Deduced:** `maximum(5, 10);` — compiler membaca tipe argumen untuk menebak `T`.

### Aturan Ketat Deduction & Kegagalan Klasik
Setiap argumen yang memakai `T` ikut "memilih" tipe `T`. **Semua pilihan harus identik**, dan **deduction TIDAK melakukan konversi implisit**!
- `maximum(3, 4.5)` $\rightarrow$ argumen 1 memilih `int`, argumen 2 memilih `double` $\rightarrow$ **COMPILE ERROR** (`deduced conflicting types for parameter 'T'`).

### 3 Cara Memperbaiki Kegagalan Deduction
```cpp
// Fix 1: Sebutkan T secara eksplisit
maximum<double>(3, 4.5);

// Fix 2: Samakan tipe argumen di pemanggil
maximum(3.0, 4.5);

// Fix 3: Gunakan 2 parameter tipe berbeda + plain auto (C++14+)
template <typename T, typename S>
auto maximum2(T a, S b) {
    return (a > b) ? a : b;                 // hasil otomatis bertipe umum (int + double -> double)
}
```

> **Jebakan `decltype` (Contoh Kode 11.3):** Jangan menulis `-> decltype((a > b) ? a : b)` jika `T` dan `S` bisa bertipe sama! Saat keduanya `int`, operator `?:` pada dua variabel menghasilkan **referensi `int&`** ke parameter lokal yang hancur saat `return` (*dangling reference* $\rightarrow$ bisa mencetak `0` dengan `-O2`). Cukup tulis **`auto`** saja!

---

## 3. Class Templates & Lazy Instantiation

Kita juga bisa membungkus seluruh class menjadi template, misalnya `Queue<T>`:
```cpp
template <typename T>
class Queue {
    std::vector<T> data;
    std::size_t capacity;
public:
    explicit Queue(std::size_t cap) : capacity(cap) {}
    void enqueue(const T& item) {
        if (data.size() < capacity) data.push_back(item);
        else std::cout << "Queue full!\n";
    }
    T dequeue() {
        if (data.empty()) return T();       // T() = nilai default (0 utk int, "" utk string)
        T item = data.front();
        data.erase(data.begin());
        return item;
    }
    void print() const;
};

// Jika didefinisikan di LUAR class, ulangi template<typename T> dan pakai Queue<T>::
template <typename T>
void Queue<T>::print() const {
    for (const T& item : data) std::cout << item << ", ";
    std::cout << '\n';
}
```
- **`Queue` adalah template; `Queue<int>` adalah tipe.** `Queue<int>` dan `Queue<std::string>` adalah dua tipe yang sama sekali berbeda dan tidak bisa saling di-assign.
- `Queue q(5);` gagal di C++17 karena constructor hanya menerima `std::size_t`, sehingga `T` tidak bisa ditebak dari argumen constructor.
- **Lazy Instantiation (Sifat Malas Compiler):** Compiler hanya mencetak kode member function dari class template **jika member itu benar-benar dipanggil**!
  Misalkan `struct Ticket` tidak punya `operator<<`. Kode `Queue<Ticket> q(5); q.enqueue(...);` **tetap sukses dicompile** selama Anda **tidak memanggil `q.print()`**!

---

## 4. Template Bertemu Operator (Jembatan dari Meeting 2)

Isi tubuh template diam-diam menjadi **daftar syarat operasi** bagi tipe `T`:
- `maximum(a, b)` butuh `T > T` dan salinan; mencetak hasilnya butuh `<<`.
- Karena di Meeting 2 kita sudah membuat `Time::operator>` dan `operator<<`, `maximum(Time(9,30), Time(13,5))` langsung bekerja otomatis!
- Contoh lain: `Matrix<T>` memakai `std::vector<std::vector<T>>` dengan `operator+` dan `operator-` sehingga bisa dipakai untuk `Matrix<int>` maupun `Matrix<double>`. *(Catatan: di dalam definisi class template `Matrix`, menulis `Matrix` saja otomatis berarti `Matrix<T>`).*

---

## 5. Template Specialization (`template <>`)

Terkadang satu aturan generik cocok untuk hampir semua tipe, tetapi **salah untuk satu tipe khusus**. Contoh klasiknya:
1. **Logika berbeda:** `serialize(42)` cukup `std::to_string(42)`, tetapi `std::string` perlu tanda kutip `"..."` di JSON.
2. **Validasi khusus:** `Validator<int>` selalu mengembalikan `true`, sedangkan `Validator<std::string>` mengecek tanda `@`.
3. **Performa:** `std::vector<bool>` mengemas data per bit.
4. **C-string (`const char*`):** `maximum("apple", "banana")` membuat `T = const char*`, sehingga `(a > b)` di template generik malah **membandingkan alamat memori pointer**, bukan isi teksnya!

### Sintaks Full Specialization
`template <>` (kurung sudut kosong) menandakan semua parameter tipe sudah ditentukan:
```cpp
// Function specialization (untuk C-string agar membandingkan teks, bukan alamat!)
template <>
const char* maximum<const char*>(const char* a, const char* b) {
    return (std::strcmp(a, b) > 0) ? a : b;
}

// Class specialization: isi class BARU sepenuhnya, tidak mewarisi isi template generik!
template <>
class Validator<std::string> {
public:
    bool validate(const std::string& s) const {
        return s.find('@') != std::string::npos;
    }
};
```

---

## 6. Variadic Templates & C++17 Fold Expressions

Digunakan saat fungsi harus menerima **jumlah argumen bebas** dengan **tipe campuran** (seperti `Logger`):

```cpp
// Cara Rekursif (C++11+)
class Logger {
public:
    void printLog() const { std::cout << "End of log.\n"; } // base case
    template <typename T, typename... Rest>
    void printLog(T first, Rest... rest) const {
        std::cout << "  " << first << '\n';
        printLog(rest...);                  // ekspansi pack (berkurang 1 argumen)
    }
};

// Cara Modern C++17: Fold Expressions (tanpa rekursi!)
template <typename... Args>
void printAll(const Args&... args) {
    ((std::cout << args << ' '), ...);      // fold memakai operator koma
    std::cout << '\n';
}

template <typename... Args>
auto sum(Args... args) { return (args + ...); } // fold memakai + (butuh minimal 1 argumen)

template <typename... Args>
std::size_t countArgs(const Args&...) { return sizeof...(Args); }
```

---

## 7. Praktik Lapangan: Header, Trade-off & `typename` vs `class`

### Mengapa Definisi Template Wajib di File Header (`.h` / `.hpp`)?
Setiap file `.cpp` dicompile **terpisah**. Jika deklarasi `maximum` ada di `maxlib.h` dan isinya ditaruh di `maxlib.cpp`:
- `main.cpp` memanggil `maximum(3, 7)` $\rightarrow$ hanya lihat deklarasi, mengira `maxlib.cpp` sudah menyediakannya.
- `maxlib.cpp` punya tubuh fungsinya, tetapi tidak pernah memanggilnya dengan `int`, jadi **tidak mencetak apa-apa**.
- Akibatnya saat linking muncul error: **`undefined reference to 'int maximum<int>(int, int)'`**.
- **Solusi:** Tulis deklarasi **dan definisi** template seluruhnya di dalam file **header**.

### Untung Rugi Template
- **Keuntungan:** 1 sumber kebenaran (*single source of truth*), pengecekan tipe penuh (tanpa `void*`), kecepatan setara fungsi tulis tangan.
- **Biaya (*Trade-off*):**
  - **Code bloat:** Setiap tipe berbeda menghasilkan salinan kode mesin baru sehingga ukuran binary membesar.
  - **Waktu kompilasi lebih lama** dan pesan error compiler panjang (menunjuk ke dalam tubuh template).

### `typename` vs `class`
- Di daftar parameter template (`template <typename T>` vs `template <class T>`), **keduanya persis sama** (`class T` tetap menerima `int`).
- Di **dalam** tubuh template, jika merujuk ke tipe turunan dari `T` (*dependent type*), Anda **wajib memakai `typename`** (contoh: `typename T::value_type x;`), tidak boleh memakai `class`.

### Panduan Cepat Memilih Teknik
| Situasi | Pilihan Terbaik |
| :--- | :--- |
| Langkah sama, hanya tipe berubah | **Function / Class Template** |
| Langkah berbeda untuk tiap tipe (luas lingkaran vs persegi) | **Function Overload** atau **Virtual Function** |
| Satu template cocok untuk semua tipe kecuali satu | **Template + Full Specialization** |
| Tipe baru dipilih saat *runtime* (input user) | **Virtual Function** (*runtime polymorphism*) |
| Jumlah argumen bebas dengan tipe campuran | **Variadic Template** |

---

## Latihan Self-Check & Pembahasan (Dari Slide)

1. **Program memanggil `maximum(1, 2)`, `maximum(3, 4)`, dan `maximum(1.5, 2.5)`. Berapa fungsi yang dibuat compiler?**
   - **Jawaban:** **2 fungsi** (`int` dan `double`). Pemanggilan kedua untuk `int` memakai ulang fungsi yang sudah dibuat.
2. **Manakah yang merupakan *full specialization*?** `(a) template <typename T> T f(T x);`, `(b) template <> int f<int>(int x);`, `(c) int f(int x);`.
   - **Jawaban:** **(b)** (ditandai dengan `template <>`). *(c) adalah fungsi overload biasa.*
3. **`template <typename T> T twice(T x) { return x + x; }`. Apa hasil `twice(std::string("ab"))`?**
   - **Jawaban:** **`"abab"`** (menggunakan `operator+` penggabungan `std::string`).
4. **Apakah `Queue q(5);` berhasil dicompile di C++17 dengan constructor `explicit Queue(std::size_t cap)`?**
   - **Jawaban:** **Tidak**, karena tidak ada argumen constructor yang menyebutkan `T`, sehingga *class template argument deduction* gagal.
5. **`Queue<Ticket>` di mana `Ticket` tidak punya `<<`. Apakah berhasil dicompile jika `print()` tidak dipanggil?**
   - **Jawaban:** **Ya, berhasil**, karena member template hanya di-instantiate secara *lazy* saat dipanggil.
6. **Urutan angka yang tercetak pada `maximum` penghitung `static` untuk `maximum(1, 2); maximum(1.5, 2.5); maximum(3, 4);`?**
   - **Jawaban:** **`1, 1, 2`** (`int` ke-1, `double` ke-1, `int` ke-2).
7. **Output `printAll(1, "two", 3.5);` dengan fold expression `((std::cout << args << ' '), ...);`?**
   - **Jawaban:** **`1 two 3.5 `** (diikuti spasi di akhir sebelum newline).
8. **Hasil `maximum(std::string("Zebra"), std::string("apple"))`?**
   - **Jawaban:** **`"apple"`** (dalam urutan ASCII, huruf kecil `'a'` = 97 lebih besar daripada huruf besar `'Z'` = 90!).
9. **Apa yang gagal pada `maximum(3, 4.5)` dan sebutkan 2 perbaikannya?**
   - **Jawaban:** Gagal karena konflik *type deduction* (`int` vs `double`). Perbaikan: `maximum<double>(3, 4.5)`, atau `maximum(3.0, 4.5)`, atau buat versi 2 parameter `template <typename T, typename S>`.
10. **Deklarasi di `maxlib.h`, definisi di `maxlib.cpp`, `main.cpp` memanggil `maximum(3, 7)` $\rightarrow$ tiap file berhasil compile tapi build gagal. Mengapa & bagaimana memperbaikinya?**
    - **Jawaban:** Linker error `undefined reference` karena `maxlib.cpp` tidak pernah meng-instantiate `maximum<int>`, dan `main.cpp` tidak melihat tubuh template. Perbaikan: pindahkan seluruh definisi template ke dalam `maxlib.h`.

