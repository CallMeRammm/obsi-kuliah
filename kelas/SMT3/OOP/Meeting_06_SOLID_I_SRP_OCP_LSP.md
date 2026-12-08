# Meeting 6 (Week 14) — Prinsip Desain SOLID Bagian I: SRP, OCP, LSP

> **Fokus Materi:** Merancang kode berorientasi objek agar **mudah diubah di masa depan (*localising change*)** — satu kebutuhan baru cukup menyentuh satu tempat saja, bukan sepuluh file. Mencakup **SRP**, **OCP**, **LSP**, dan cara memakainya secara bijak tanpa *over-engineering*.

---

## Gambaran Umum Sederhana

Kode yang sudah berjalan benar hari ini tetap bisa menyiksa programmer besok jika desainnya buruk:
- **Satu perubahan menyentuh banyak file** (tambah 1 metode bayar $\rightarrow$ edit 5 file).
- **Kode rapuh (*fragile*):** Memperbaiki struk belanja malah merusak pembayaran.
- **Takut menyentuh kode:** Fungsi raksasa terus ditempeli fitur baru.
- **Susah dites:** Mau tes aturan pajak harus menyalakan database dan printer dulu.

**SOLID** (dipopulerkan Robert C. Martin) adalah 5 prinsip untuk menjaga agar perubahan tetap **lokal**:

| Huruf | Prinsip | Ringkasan 1 Kalimat | Bahasan |
| :---: | :--- | :--- | :--- |
| **S** | **Single Responsibility** | Satu kelas hanya punya **satu alasan untuk berubah**. | Meeting 6 |
| **O** | **Open/Closed** | Tambah perilaku dengan **menambah kode baru**, bukan mengedit kode teruji. | Meeting 6 |
| **L** | **Liskov Substitution** | *Subtype* harus **tetap bekerja** di mana pun *base type*-nya dipakai. | Meeting 6 |
| **I** | **Interface Segregation** | Klien tidak boleh dipaksa bergantung pada method yang tidak ia pakai. | Meeting 7 |
| **D** | **Dependency Inversion** | Bergantunglah pada **abstraksi**, bukan pada detail konkret. | Meeting 7 |

---

## 1. Single Responsibility Principle (SRP) (§12.1)

> **"Satu kelas sebaiknya hanya punya satu alasan untuk berubah."**

### Konsep Sederhana
"Alasan untuk berubah" bukan berarti satu fungsi, melainkan **satu kelompok aturan/kepentingan bisnis** (misal: aturan gudang/item, aturan pembayaran/pajak, aturan format cetak).

### Pelanggaran vs Perbaikan
- **Salah (Melanggar SRP):** Kelas `Order` menyimpan daftar barang + total harga **DAN** memproses pembayaran (`processPayment()`). Akibatnya, orang Keuangan (ubah pajak/payment gateway), orang Gudang (ubah jumlah barang), dan Customer Service (ubah struk) semuanya mengedit kelas `Order` yang sama!
- **Benar (Memenuhi SRP):** Pisahkan berdasarkan alasannya:
  ```cpp
  class Order {                             // Alasan berubah: data pesanan & item
      std::vector<std::string> items;
      long long total = 0;
  public:
      void addProduct(const std::string& name, long long price);
      long long getTotal() const { return total; }
      std::size_t itemCount() const;
      void printReceipt() const;
  };

  class PaymentProcessor {                  // Alasan berubah: aturan pembayaran/pajak
  public:
      static void process(const Order& order) {
          std::cout << "Processing payment of Rp " << order.getTotal()
                    << " for " << order.itemCount() << " items\n";
      }
  };
  ```

### Kesalahpahaman Umum & Tanda Peringatan
- **SRP BUKAN "satu fungsi per kelas"!** `Order` punya 4 fungsi (`addProduct`, `getTotal`, `itemCount`, `printReceipt`), tetapi semuanya masih membahas satu hal yang sama: data pesanan.
- **Tes Cepat SRP:** Jelaskan tugas kelas tersebut dalam satu kalimat **tanpa kata "dan"**. Jika tidak bisa, kemungkinan tanggung jawabnya lebih dari satu!
- **Tanda Bahaya (*Smell*):** Nama kelas memakai "And" atau terlalu umum (`OrderAndPayment`, `Manager`, `Utils`), setengah method menyentuh printer sementara setengahnya menyentuh list barang, atau mengetes 1 method butuh setup objek yang tidak relevan.

---

## 2. Open/Closed Principle (OCP) (§12.2)

> **"Entitas perangkat lunak harus *terbuka untuk ekstensi* (open for extension), tetapi *tertutup untuk modifikasi* (closed for modification)."** *(Bertrand Meyer, 1988)*

### Pelanggaran: Rantai `if-else` yang Terus Membengkak
```cpp
class Checkout {
public:
    void pay(const std::string& method, long long amount) const {
        if (method == "credit") { /* ... */ }
        else if (method == "debit") { /* ... */ }
        else if (method == "paypal") { /* ... */ }
        else { std::cout << "Unknown payment method\n"; }
    }
};
```
Masalahnya: setiap kali muncul metode bayar baru (`ewallet`, `QRIS`), Anda harus membongkar fungsi `Checkout::pay()` yang sudah stabil & teruji, mengetik string mentah rawan salah ketik (`"Paypal"`), lalu mengetes ulang seluruh cabang lainnya.

### Solusi 5 Langkah: Refactor ke Polimorfisme (Kerangka *Strategy Pattern*)
1. **Cari bagian yang berubah-ubah:** Isi tiap cabang `if-else` (cara membayar).
2. **Buat abstraksi:** Abstract base class `Payment` dengan *pure virtual* `pay()` dan **`virtual ~Payment() = default;`**.
3. **Satu kelas per cabang:** `CreditCardPayment`, `DebitCardPayment`, `PayPalPayment` memakai **`override`** (agar compiler langsung menangkap salah tulis signature seperti `pay(int)` vs `pay(long long)`).
4. **Bergantung pada abstraksi:** `Checkout` menerima **`const Payment&`**, bukan string atau kelas konkret! *(Ingat: terima by reference/pointer; passing abstract class by value tidak bisa dicompile & menyebabkan slicing).*
5. **Hasil:** Untuk menambah `EWalletPayment` (disimpan dalam `std::vector<std::unique_ptr<Payment>>`), kita **cukup membuat 1 kelas baru** tanpa menyentuh `Payment` maupun `Checkout` sama sekali!

```cpp
class Payment {
public:
    virtual void pay(long long amount) const = 0;
    virtual ~Payment() = default;
};

class EWalletPayment : public Payment {     // kelas BARU: 0 edit ke kode lama!
    std::string wallet;
public:
    explicit EWalletPayment(const std::string& w) : wallet(w) {}
    void pay(long long amount) const override {
        std::cout << "Paid Rp " << amount << " with e-wallet " << wallet << '\n';
    }
};

class Checkout {
public:
    void processOrder(const Payment& payment, long long amount) const {
        payment.pay(amount);                // dynamic dispatch saat runtime
    }
};
```

### Tiga Cara Menerapkan OCP (Tabel 12.1 Buku)
1. **Inheritance:** Turunan mewarisi kelas induk yang sudah punya perilaku default.
2. **Interface (Abstract Class):** Implementasi kontrak *pure-virtual* (seperti contoh di atas).
3. **Strategy Pattern:** Menyimpan perilaku sebagai objek yang bisa **ditukar saat runtime** (misal `setPaymentMethod()`, dibahas tuntas di Meeting 7).

> **Apa yang BUKAN arti OCP?** Bukan berarti "jangan pernah edit kode untuk memperbaiki bug", dan jangan memaksakan *interface* kalau hanya ada 1–2 cabang stabil. Tunggu sampai varian ke-2 atau ke-3 muncul sebelum melakukan abstraksi!

---

## 3. Liskov Substitution Principle (LSP) (§12.3)

> **"Kode yang ditulis untuk kelas induk (*base class*) harus tetap berjalan tanpa diubah ketika diberi objek kelas turunan (*subclass*) mana pun."**

### Konsep Sederhana: Menjaga Kontrak Induk
Inheritance bukan sekadar hubungan *"adalah-sejenis"* (*is-a*) di dunia nyata, melainkan **janji perilaku (*contract*)** yang diandalkan pemanggil:
1. **Input:** Terima minimal semua input yang diterima induk (jangan lebih ketat).
2. **Hasil (*Result*):** Berikan hasil sesuai janji induk.
3. **Tanpa Kejutan:** Jangan melempar exception baru ("tidak didukung") atau diam-diam tidak melakukan apa-apa (*no-op*).
4. **Invarian:** Jaga aturan dasar induk tetap utuh.

### Contoh Pelanggaran 1: Produk Digital Tidak Bisa Dikirim
```cpp
class Product {
public:
    virtual long long shippingCost() const { return 10000; } // janji: setiap produk punya ongkir
    virtual ~Product() = default;
};
class DigitalProduct : public Product {
public:
    long long shippingCost() const override {
        throw std::logic_error("digital products have no shipping cost"); // MELANGGAR LSP!
    }
};
```
Ketika `processOrder(const Product& p)` memanggil `p.shippingCost()`, program sudah terlanjur mencetak `"Shipping: Rp "` lalu tiba-tiba crash!
- **Perbaikan SALAH:** Menambah `try/catch` atau `if (dynamic_cast<DigitalProduct*>(&p))` di dalam `processOrder` (ini malah melanggar OCP juga!).
- **Perbaikan BENAR (Ubah Hierarkinya!):** Pisahkan janji pengiriman ke interface kecil `Shippable`:
  ```cpp
  class Product { public: virtual void showInfo() const = 0; virtual ~Product() = default; };
  class Shippable { public: virtual long long shippingCost() const = 0; virtual ~Shippable() = default; };

  class PhysicalProduct : public Product, public Shippable { /* ... */ };
  class DigitalProduct : public Product { /* hanya showInfo() */ };

  void shipOrder(const Shippable& item);    // memanggil shipOrder(ebook) -> COMPILE ERROR (aman!)
  ```

### Contoh Pelanggaran 2: Masalah klasik `Rectangle` / `Square`
Secara matematika, persegi *is-a* persegi panjang. Tetapi jika fungsi `stretch(Rectangle& r)` memanggil `r.setWidth(5); r.setHeight(4);` lalu mengharapkan luasnya `20`, `Square` akan mengubah lebar ikut menjadi `4` agar tetap persegi dan menghasilkan luas **`16`** (**LSP rusak!**).
- **Solusi:** Jangan turunkan `Square` dari `Rectangle` yang *mutable* (punya setter); jadikan keduanya kelas terpisah di bawah `Shape` (hanya punya `area()`), atau buat keduanya *immutable* (tanpa setter).

> **Aturan Praktis:** Sebelum menulis `class B : public A`, tanya: *"Bisakah setiap fungsi yang ditulis untuk `A` memakai `B` tanpa perlu tahu itu `B`?"* Jika tidak, jangan lakukan *inheritance*!

---

## 4. Menggunakan SOLID Secara Bijak (*With Judgement*)

Abstraksi menambah jumlah kelas. Jangan menerapkan SOLID secara berlebihan pada kode sepele!
- **Contoh *Over-engineering*:** Untuk mencetak tabel konversi Celcius-Fahrenheit 3 baris, versi sederhana cukup 4 baris kode. Memecahnya menjadi `TemperatureConverter`, `FahrenheitConverter`, `RowFormatter`, dan `ConverterFactory` hanya menyulitkan pembaca.
- **Pertanyaan Penentu:** *"Perubahan nyata apa yang menjadi lebih murah dengan menambah kelas/interface ini?"* Jika Anda belum bisa menyebutkannya (belum ada varian ke-2/ke-3), tunda dulu abstraksinya.

### Ringkasan Perbandingan SRP, OCP, dan LSP
| Aspek | SRP | OCP | LSP |
| :--- | :--- | :--- | :--- |
| **Pertanyaan Inti** | Berapa alasan kelas ini berubah? | Bisakah tambah varian tanpa edit kode lama? | Bisakah semua pemanggil *base* memakai *subclass*? |
| **Bau Kode (*Smell*)** | Nama kelas pakai "And"; member tak berkaitan | `if-else` / `switch` tipe/string yang membesar | Override melempar error/kosong; `dynamic_cast` di pemanggil |
| **Solusi** | Pisahkan berdasarkan alasan | Base abstrak + 1 kelas per varian | Perbaiki hierarki; pecah ke interface kecil |

---

## Latihan Self-Check & Pembahasan (Dari Slide)

### Bagian A: Prinsip Apa yang Dilanggar (Jika Ada)?
1. `Invoice` menghitung pajak, membuat PDF, dan mengirim email ke pelanggan. $\rightarrow$ **Melanggar SRP** (3 alasan berubah: aturan pajak, format PDF, sistem email).
2. Setiap jenis diskon baru menambah cabang `else if` di dalam `PriceCalculator::price()`. $\rightarrow$ **Melanggar OCP**.
3. `ReadOnlyFile` meng-override `File::write()` untuk melempar exception. $\rightarrow$ **Melanggar LSP**.
4. `Logger` memiliki method `log()`, `setLevel()`, dan `flush()`. $\rightarrow$ **Tidak melanggar apa pun** (ketiganya masih satu tanggung jawab logging!).

### Bagian B: Membaca Kode
5. Fungsi `area(const Shape& s)` menggunakan `if (dynamic_cast<const Circle*>(&s)) ... else if (dynamic_cast<const Square*>(&s)) ...`. Prinsip apa yang dilanggar & solusinya?
   - **Jawaban:** Melanggar **OCP** (dan menandakan masalah desain **LSP**). Solusi: jadikan `virtual double area() const = 0;` di `Shape`, lalu setiap bentuk meng-override `area()` sendiri.
6. `price()` menjanjikan nilai $\ge 0$; `FreeSample` mengembalikan `0`. Apakah melanggar LSP?
   - **Jawaban:** **Tidak melanggar**, karena `0` memenuhi kontrak $\ge 0$.
7. `Report` punya `build()`, `saveToDisk()`, `sendEmail()`. Berapa alasan berubahnya?
   - **Jawaban:** **3 alasan berubah** (struktur laporan, penyimpanan disk, pengiriman email).

### Bagian C & D: Prediksi Output & Debug
8. **Prediksi output:**
   ```cpp
   class Payment { public: virtual void pay(long a) const { std::cout << "generic " << a << '\n'; } };
   class CardPayment : public Payment { public: void pay(int a) const { std::cout << "card " << a << '\n'; } };
   CardPayment c; const Payment& p = c;
   p.pay(5); c.pay(5);
   ```
   - **Jawaban:**
     - `p.pay(5);` mencetak **`generic 5`**! Karena `CardPayment::pay(int)` parameternya **`int`**, bukan **`long`** seperti di `Payment`, sehingga ia **tidak meng-override** fungsi virtual `Payment` (dan karena tidak pakai keyword `override`, compiler diam saja!).
     - `c.pay(5);` mencetak **`card 5`** (memanggil overload `pay(int)` langsung pada tipe statis `CardPayment`).
9. **Dengan `stretch()` (`setWidth(5); setHeight(4);`): `Rectangle r(1,1); Square s(3); stretch(r); stretch(s);`. Berapa `r.area()` dan `s.area()`?**
   - **Jawaban:** `r.area()` = **`20`**, `s.area()` = **`16`** (karena `setHeight(4)` di `Square` ikut mengubah lebarnya menjadi `4`).
10. **Bug:** `~CardPayment` tidak pernah tercetak saat `std::vector<std::unique_ptr<Payment>> v` hancur! Mengapa, dan satu baris apa yang memperbaikinya?
    - **Jawaban:** Karena `Payment` **tidak punya destructor virtual**. Tambahkan satu baris ini di dalam kelas `Payment`:
      `virtual ~Payment() = default;`

