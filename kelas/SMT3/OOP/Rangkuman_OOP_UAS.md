# Rangkuman Cepat OOP (Meetings 1–7 / Weeks 9–15) — Persiapan Kuis & UAS

> **Panduan Kilat:** Inti sari seluruh materi paruh kedua OOP C++17: **Class Relationships**, **Operator Overloading**, **Templates**, **Rule of 3/5/0 & RAII**, serta **5 Prinsip SOLID (termasuk ISP & DIP)** + **Strategy Pattern**.

---

## 1. Hubungan Antarkelas & UML (Meeting 1)

**Pertanyaan kunci:** *"Siapa memiliki siapa, dan kapan objeknya mati?"*

| Hubungan | Makna | Lifetime Bagian | C++ Member | UML |
| :--- | :--- | :--- | :--- | :--- |
| **Inheritance** | *is-a* | Induk & anak independen | `class B : public A` | Garis solid + $\triangle$ kosong ke *parent* |
| **Composition** | *strong has-a* | Mati **bersama** pemilik | `T` / `std::vector<T>` (*by value*) | Garis + $\blacklozenge$ **wajik penuh** di pemilik |
| **Aggregation** | *weak has-a* | Hidup **mandiri** (*use_count*) | `std::shared_ptr<T>` | Garis + $\lozenge$ **wajik kosong** di pemilik |
| **Association** | *knows-a* | Independen (hati-hati dangling!) | `T*` / `T&` (*non-owning*) | Garis solid biasa (+ panah jika 1 arah) |
| **Dependency** | *uses-a* | Sesaat (selama 1 method) | Parameter `(const T&)` | **Garis putus-putus** + panah terbuka |

- `std::unique_ptr<T>` = kepemilikan **tunggal** (*sole ownership*) lewat pointer.

---

## 2. Operator Overloading (Meeting 2)

| Operator | Wajib di Mana | Return Type Baku | Catatan Penting |
| :--- | :--- | :--- | :--- |
| `=`, `[]`, `()`, `->` | **Wajib Member** | `T&` untuk `=` | Cek `if (this == &other) return *this;` |
| `<<`, `>>` | **Wajib Non-Member** | `std::ostream&` / `std::istream&` | Jangan return `void` (merusak chaining `cout << a << b`) |
| `+=`, `-=`, `++t` | Biasanya **Member** | `T&` (`return *this;`) | Return copy menghilangkan kerja chaining `(x += 10) += 1` |
| `t++` (Postfix) | Biasanya **Member** | `T` (**by value** nilai lama) | Punya parameter `dummy int`: `T operator++(int)` |
| `+`, `-`, `*`, `/` | Biasanya **Non-Member** | `T` (**by value**) | Dibangun dari `+=`; non-member bikin `1 + t` ikut jalan |
| `==`, `<` | Biasanya **Non-Member** | `bool` | Turunkan `!=`, `>`, `<=`, `>=` dari `==` dan `<`; `std::map` pakai `<` |

- **Favorit Kuis:** Operator `+` *member* punya **1 parameter** (kiri = `*this`).
- **Jangan overload `&&` / `||`:** Menghilangkan *short-circuit*! Pakai **`explicit operator bool() const`**.
- **Tidak bisa di-overload:** `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`, `alignof`, `noexcept`, casts, `#`.
- **Jebakan inisialisasi:** `Badge d = a;` memanggil **copy constructor**, bukan `operator=`.

---

## 3. Generic Programming & Templates (Meeting 3)

- **Instantiation:** Terjadi saat **compile time** — 1 fungsi/class nyata per tipe unik (*lazy instantiation* pada member class template: member yang tidak dipanggil tidak dicompile).
- **Type Deduction:** Semua argumen yang memakai `T` harus cocok **persis tanpa konversi implisit**. `maximum(3, 4.5)` gagal $\rightarrow$ perbaiki dengan `maximum<double>(3, 4.5)`, samakan argumen `(3.0, 4.5)`, atau 2 parameter `template <typename T, typename S> auto maximum2(T a, S b)`. *(Pakai `auto` biasa, jangan `-> decltype((a>b)?a:b)` yang jadi dangling `int&` saat tipe sama!).*
- **Full Specialization:** `template <>` untuk memberi perilaku khusus 1 tipe (contoh `maximum<const char*>` memakai `std::strcmp`, bukan membandingkan alamat pointer).
- **Variadic Templates (C++17):** `typename... Args` + fold expressions `((cout << args << ' '), ...);` atau `(args + ...)`.
- **Wajib di Header (`.h`/`.hpp`):** Definisi template di `.cpp` menyebabkan linker error `undefined reference`.
- **`typename` vs `class`:** Sama di `template <typename T>`, tetapi wajib `typename` untuk dependent type di dalam tubuh template (`typename T::value_type`).

---

## 4. Menulis Kelas C++ yang Benar (Meeting 4)

- **Dua Bug Raw Pointer:** Tidak ada destructor $\rightarrow$ **leak**; ada destructor tapi pakai copy bawaan compiler $\rightarrow$ *shallow copy* $\rightarrow$ **double free**.
- **Rule of Three:** Tulis **Destructor**, **Copy Constructor** (*deep copy*), dan **Copy Assignment** (cek `this == &other`, alokasi dulu baru `delete[]` lama, `return *this;`).
- **Rule of Five:** Tambah **Move Constructor** & **Move Assignment** yang **wajib `noexcept`** (agar `std::vector` mau me-move saat relokasi), mencuri pointer lalu set `other.data = nullptr; other.size = 0;`.
- **RAII & Smart Pointers (`<memory>`):**
  - `std::unique_ptr<T>` (`make_unique`): 1 pemilik, **tidak bisa di-copy**, pindah lewat `std::move`, 0 overhead.
  - `std::shared_ptr<T>` (`make_shared`): banyak pemilik (`use_count()`), hapus saat hitungan 0.
- **Rule of Zero:** Pakai `std::vector`, `std::string`, dan smart pointers sebagai member $\rightarrow$ **0 special members** yang perlu ditulis manual!
- **Virtual Destructor:** Kelas dasar polimorfik **WAJIB** punya `virtual ~Base() = default;`, jika tidak `delete basePtr` melewatkan destructor kelas anak!

---

## 5. Lima Prinsip S-O-L-I-D + Strategy Pattern (Meetings 6–7)

| Huruf | Prinsip | Aturan Inti | Tanda Pelanggaran (*Smell*) | Solusi di C++17 |
| :---: | :--- | :--- | :--- | :--- |
| **S** | **Single Responsibility** | 1 kelas = **1 alasan berubah** (bukan 1 method!) | Nama pakai "And"; campur aturan bisnis + printer/DB | Pecah kelas per alasan (`Order` vs `PaymentProcessor`) |
| **O** | **Open/Closed** | Terbuka untuk ekstensi, tertutup untuk modifikasi | Rantai `if-else` / `switch` tipe/string yang terus tumbuh | Abstract base class + `override` per varian (mulai saat varian ke-2/3) |
| **L** | **Liskov Substitution** | *Subclass* wajib mematuhi kontrak *base class* | Override lempar error / kosong (`DigitalProduct`, `Square`) | Perbaiki hierarki & interface (jangan `try/catch` / `dynamic_cast` di pemanggil) |
| **I** | **Interface Segregation** | Jangan paksa klien bergantung method tak terpakai | *Fat interface* (`Machine` memaksa `SimplePrinter` punya `fax()`) | Pecah jadi interface kecil (`Printable`, `Scannable`, `Shippable`) |
| **D** | **Dependency Inversion** | Modul tinggi & rendah sama-sama bergantung ke **abstraksi** | `Checkout` membuat/menyimpan `CreditCardPayment` langsung | Suntik abstraksi lewat **Constructor / Setter Injection** (`std::unique_ptr<Payment>`) |

- **Strategy Pattern Utuh:** `Checkout` menyimpan `std::unique_ptr<Payment>` yang disuntikkan via *constructor* (DIP) dan bisa diganti saat *runtime* lewat `setPaymentMethod(...)` (OCP + LSP).
- **Ingat Kebijaksanaan Desain:** Selalu tanya *"Perubahan nyata apa yang menjadi lebih murah?"* Jangan memaksakan interface rumit untuk kode sederhana yang hanya punya 1 varian.

