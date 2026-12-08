# Meeting 7 (Tambahan SOLID II) — Interface Segregation (ISP), Dependency Inversion (DIP) & Strategy Pattern

> **Catatan:** Materi ini melengkapi **SOLID Bagian II (Ch. 12 §12.4–12.5)** dan penyelesaian **Strategy Pattern** yang menjadi kelanjutan langsung dari Meeting 6 (seperti yang tercantum di silabus Meeting 6 slide 3, 8, 29, 30, 38, dan 49) karena slide terbarunya belum masuk ke PDF.

---

## Gambaran Umum Sederhana

Pada Meeting 6 kita sudah membahas **S, O, L**. Sekarang kita melengkapinya dengan **I** dan **D**:
- **I (Interface Segregation Principle):** Jangan memaksa orang membeli "paket komplit" berisi fitur yang tidak ia pakai. Lebih baik buat antarmuka kecil-kecil dan spesifik.
- **D (Dependency Inversion Principle):** Jangan menyolder mati komponen tingkat tinggi ke satu alat konkret tertentu—hubungkan lewat "colokan standar" (**abstraksi / interface**), lalu pasang alat konkretnya dari luar (**Dependency Injection**).

---

## 1. Interface Segregation Principle (ISP)

> **"Klien tidak boleh dipaksa untuk bergantung pada method yang tidak mereka gunakan."**

### Konsep Sederhana
Bayangkan sebuah kelas antarmuka gemuk (*fat interface*) bernama `MultiFunctionMachine` yang memaksa semua turunannya mengimplementasikan `print()`, `scan()`, dan `fax()`.
- Bagaimana jika kita hanya punya **printer biasa** (`SimplePrinter`) yang cuma bisa mencetak?
- Ia **terpaksa** mengimplementasikan `scan()` dan `fax()`—entah dikosongkan atau melempar exception `std::logic_error("Not supported")`.
- Efek domino: Memaksa implementasi kosong/error seperti ini akhirnya **melanggar LSP** juga!

*(Ingat di Meeting 6: kita sudah melihat cikal bakal ISP saat memisahkan `Shippable` dari `Product` agar `DigitalProduct` tidak dipaksa punya `shippingCost()`).*

### Contoh Pelanggaran vs Perbaikan di C++17

#### Pelanggaran (*Fat Interface*)
```cpp
class Machine {                             // terlalu gemuk!
public:
    virtual void print() = 0;
    virtual void scan() = 0;
    virtual void fax() = 0;
    virtual ~Machine() = default;
};

class SimplePrinter : public Machine {
public:
    void print() override { std::cout << "Printing...\n"; }
    void scan() override { throw std::logic_error("Cannot scan!"); } // DIPAKSA!
    void fax() override  { throw std::logic_error("Cannot fax!"); }  // DIPAKSA!
};
```

#### Perbaikan (Pecah Jadi Interface Kecil yang Fokus)
Di C++, mewarisi beberapa *pure abstract interface* (kelas yang hanya berisi *pure virtual function* dan `virtual` destructor, tanpa data member) **aman dan dianjurkan**:

```cpp
class Printable {
public:
    virtual void print() = 0;
    virtual ~Printable() = default;
};

class Scannable {
public:
    virtual void scan() = 0;
    virtual ~Scannable() = default;
};

class Faxable {
public:
    virtual void fax() = 0;
    virtual ~Faxable() = default;
};

// SimplePrinter hanya ambil yang ia butuhkan
class SimplePrinter : public Printable {
public:
    void print() override { std::cout << "Printing...\n"; }
};

// Mesin fotokopi kantor mengambil ketiganya
class AllInOnePrinter : public Printable, public Scannable, public Faxable {
public:
    void print() override { std::cout << "Printing...\n"; }
    void scan() override  { std::cout << "Scanning...\n"; }
    void fax() override   { std::cout << "Faxing...\n"; }
};

// Fungsi pemanggil cukup meminta kemampuan yang benar-benar dibutuhkan
void printReport(Printable& printer) {
    printer.print();
}
```

### Tanda Pelanggaran ISP (*Smell*)
- Interface punya banyak method yang tidak berhubungan.
- Banyak kelas turunan mengisi method dengan `return;` kosong atau `throw std::runtime_error("Not implemented")`.
- Perubahan pada method `fax()` memaksa `SimplePrinter` ikut dikompilasi ulang padahal tidak pernah memakai `fax()`.

---

## 2. Dependency Inversion Principle (DIP)

> **1. Modul tingkat tinggi (*high-level*) tidak boleh bergantung pada modul tingkat rendah (*low-level*). Keduanya harus bergantung pada abstraksi.**
> **2. Abstraksi tidak boleh bergantung pada detail. Detail harus bergantung pada abstraksi.**

### Analogi Sederhana: Stopkontak Listrik
Bayangkan lampu meja di rumah Anda kabelnya disolder langsung ke tembaga di dalam tembok. Kalau lampu rusak atau Anda ingin ganti ke kipas angin, Anda harus membongkar tembok!
Solusinya adalah **stopkontak standar** (**abstraksi**):
- Rumah (modul *high-level*) menyediakan aturan colokan standar.
- Lampu, kipas, dan charger (modul *low-level* / detail) harus mengikuti bentuk colokan standar tersebut.

### Pelanggaran: Bergantung Langsung ke Kelas Konkret
Perhatikan versi `Checkout` yang melanggar DIP berikut:
```cpp
class CreditCardPayment {
public:
    void pay(long long amount) const {
        std::cout << "Paid Rp " << amount << " via Credit Card\n";
    }
};

class Checkout {                            // High-level module
    CreditCardPayment payment;              // TERIKAT MATI ke detail konkret!
public:
    void processOrder(long long amount) const {
        payment.pay(amount);
    }
};
```
**Mengapa desain ini buruk?**
1. **Susah berubah:** Jika besok harus mendukung `PayPalPayment` atau `EWalletPayment`, kelas `Checkout` harus diedit.
2. **Susah dites (*Hard to test*):** Untuk mengetes `Checkout`, ia akan selalu memanggil gateway kartu kredit asli karena dibuat sendiri di dalam `Checkout`.

### Perbaikan: *Dependency Injection* (DI) + Melengkapi *Strategy Pattern*
Alih-alih `Checkout` membuat sendiri `CreditCardPayment` di dalamnya, kita **"balikkan" ketergantungannya**:
- Buat abstraksi `Payment`.
- `Checkout` **hanya menyimpan/menerima `Payment`** lewat **constructor** (*Constructor Injection*) — dan jika ingin bisa diganti saat program berjalan (*runtime*), tambahkan `setPaymentMethod()` (**Strategy Pattern** penuh, sesuai Meeting 6 slide 29–30 & 49!).

```cpp
// 1. Abstraksi (milik aturan bisnis tingkat tinggi)
class Payment {
public:
    virtual void pay(long long amount) const = 0;
    virtual ~Payment() = default;
};

// 2. Detail tingkat rendah bergantung pada abstraksi Payment
class CreditCardPayment : public Payment {
public:
    void pay(long long amount) const override {
        std::cout << "Paid Rp " << amount << " by credit card\n";
    }
};

class EWalletPayment : public Payment {
public:
    void pay(long long amount) const override {
        std::cout << "Paid Rp " << amount << " with e-wallet\n";
    }
};

// Untuk Unit Testing: kita bisa menyuntikkan MockPayment tanpa menyentuh server bank asli!
class MockPayment : public Payment {
public:
    mutable long long lastAmount = 0;
    void pay(long long amount) const override { lastAmount = amount; }
};

// 3. Modul tingkat tinggi bergantung HANYA pada abstraksi Payment
class Checkout {
    std::unique_ptr<Payment> strategy;      // sole ownership (Meeting 4!)
public:
    // Dependency Injection lewat constructor
    explicit Checkout(std::unique_ptr<Payment> initialPayment)
        : strategy(std::move(initialPayment)) {}

    // Strategy Pattern lengkap: perilaku bisa ditukar saat RUNTIME!
    void setPaymentMethod(std::unique_ptr<Payment> newPayment) {
        strategy = std::move(newPayment);
    }

    void processOrder(long long amount) const {
        if (strategy) strategy->pay(amount);
    }
};

int main() {
    Checkout checkout(std::make_unique<CreditCardPayment>());
    checkout.processOrder(100000);          // bayar pakai kartu kredit

    // Tukar metode bayar di tengah jalan tanpa membuat Checkout baru
    checkout.setPaymentMethod(std::make_unique<EWalletPayment>());
    checkout.processOrder(50000);           // bayar pakai e-wallet
}
```

### Tiga Bentuk *Dependency Injection*
1. **Constructor Injection (Paling disarankan untuk dependensi wajib):** `Checkout(std::unique_ptr<Payment> p)` — menjamin objek langsung valid sejak dibuat.
2. **Setter Injection:** `setPaymentMethod(...)` — cocok untuk **Strategy Pattern** ketika perilaku harus bisa diganti saat *runtime*.
3. **Parameter / Method Injection:** `processOrder(const Payment& p, ...)` — cocok jika dependensi hanya dipakai sekali (hubungan *Dependency* dari Meeting 1).

---

## 3. Bagaimana Kelima Prinsip SOLID Saling Melengkapi?

| Prinsip | Fokus Utama | Hubungannya dengan Prinsip Lain |
| :--- | :--- | :--- |
| **S — SRP** | Pecah kelas berdasarkan **alasan berubah** | Menjaga setiap kelas dan abstraksi tetap kecil dan fokus |
| **O — OCP** | Tambah fitur dengan **kelas baru**, bukan edit kode lama | Bergantung pada **abstraksi (DIP)** agar varian baru bisa dipasang |
| **L — LSP** | *Subclass* harus **mematuhi kontrak** induknya | Tanpa LSP, abstraksi di OCP dan DIP tidak bisa dipercaya! |
| **I — ISP** | Pecah interface gemuk menjadi **interface kecil** | Mencegah *subclass* dipaksa melanggar LSP dengan method palsu/kosong |
| **D — DIP** | Modul tinggi & rendah **sama-sama bergantung ke abstraksi** | Mewujudkan OCP secara utuh dan mempermudah unit test dengan *Mock* |

> **Ingat Prinsip Bijak (Meeting 6):** Jangan memaksakan ISP dan DIP untuk program kecil yang cuma punya 1 implementasi dan tidak akan berubah. Terapkan saat ada varian ke-2/ke-3, atau saat butuh memisahkan kode bisnis dari I/O/database agar bisa di-unit-test.

---

## Latihan Soal & Pembahasan (ISP & DIP)

### Soal 1: Identifikasi Pelanggaran ISP
Perhatikan interface berikut:
```cpp
class SmartDevice {
public:
    virtual void playMusic() = 0;
    virtual void takePhoto() = 0;
    virtual void makeCall() = 0;
    virtual ~SmartDevice() = default;
};
```
Jika kita ingin membuat kelas `BluetoothSpeaker` dan `Smartphone`, prinsip apa yang dilanggar dan bagaimana memperbaikinya?

**Pembahasan:**
- **Pelanggaran:** **ISP** (dan berpotensi merusak **LSP**). `BluetoothSpeaker` hanya bisa `playMusic()`, tetapi dipaksa mengimplementasikan `takePhoto()` dan `makeCall()`.
- **Perbaikan:** Pecah `SmartDevice` menjadi 3 interface kecil: `MusicPlayer` (`playMusic()`), `Camera` (`takePhoto()`), dan `Phone` (`makeCall()`). `BluetoothSpeaker` hanya mewarisi `MusicPlayer`, sedangkan `Smartphone` mewarisi ketiganya.

### Soal 2: Identifikasi Pelanggaran DIP & Cara Refactor
```cpp
class FileLogger {
public:
    void write(const std::string& msg) { /* tulis ke file log.txt */ }
};

class AuthService {
    FileLogger logger;
public:
    void login(const std::string& user) {
        logger.write(user + " logged in");
    }
};
```
Mengapa kode di atas menyulitkan unit testing dan perubahan penyimpanan log (misal ingin ke console atau cloud), dan bagaimana memperbaikinya dengan DIP?

**Pembahasan:**
- **Masalah:** `AuthService` (modul *high-level*) bergantung langsung pada kelas konkret `FileLogger` (modul *low-level*). Akibatnya, tes `AuthService` selalu menulis file sungguhan ke disk, dan mengganti tujuan log memaksa kita mengedit `AuthService`.
- **Perbaikan dengan DIP:**
  1. Buat abstraksi `class Logger { public: virtual void write(const std::string& msg) = 0; virtual ~Logger() = default; };`.
  2. Jadikan `FileLogger : public Logger` (dan nanti bisa tambah `ConsoleLogger` atau `FakeLogger` untuk tes).
  3. Ubah `AuthService` agar menyimpan referensi/smart pointer ke `Logger` yang dikirim lewat **constructor** (`explicit AuthService(Logger& l) : logger(l) {}`).

### Soal 3: Kaitan DIP, OCP, dan Strategy Pattern
Mengapa `Checkout` yang menyimpan `std::unique_ptr<Payment>` dan menerima *constructor* + `setPaymentMethod()` dianggap lebih fleksibel daripada `Checkout::processOrder(const Payment& p, ...)`?

**Pembahasan:**
- Pada `processOrder(const Payment& p, ...)`, pemanggil harus selalu mengirim objek `Payment` setiap kali memanggil `processOrder`.
- Dengan menyimpan `std::unique_ptr<Payment>` di dalam `Checkout` dan menyuntikkannya lewat *constructor* (DIP), pemanggil cukup berurusan dengan `checkout.processOrder(amount)`, sekaligus perilaku pembayaran dapat **diganti kapan saja saat *runtime*** lewat `setPaymentMethod(...)` (**Strategy Pattern** penuh).

