# Meeting 2 (Week 10) — Operator Overloading

> **Fokus Materi:** Membuat tipe buatan sendiri terasa alami seperti tipe bawaan (`t1 + t2`, `a < b`, `std::cout << t`), memahami perbedaan operator *member* vs *non-member* (`friend`), aturan baku setiap jenis operator, serta `operator=` sebagai jembatan ke Rule of 3.

---

## Gambaran Umum Sederhana

Untuk tipe `int`, kita terbiasa menulis `a + b` atau `cout << a`. Tetapi untuk class buatan sendiri seperti `Time`, compiler tidak tahu arti `+` atau `<` kecuali kita mendefinisikannya.

Di C++, **operator sebenarnya hanyalah fungsi** dengan nama khusus `operator@` (contoh: `a + b` diterjemahkan compiler menjadi `a.operator+(b)` atau `operator+(a, b)`).

> **Prinsip Emas:** Hanya *overload* operator jika artinya **jelas dan sesuai kebiasaan umum**. Jika pembaca harus menebak-nebak apa yang dilakukan `+` Anda, lebih baik buat fungsi bernama biasa seperti `merge()`.

---

## 1. Operator Aritmetika (`+`, `-`, `+=`)

### Cara Menulis `operator+` yang Benar
Operator `+` harus menghasilkan **objek baru** tanpa mengubah kedua operandnya.
```cpp
class Time {
    int secs;                               // detik sejak 00:00:00
    static int wrap(int s) {
        const int day = 24 * 3600;
        return ((s % day) + day) % day;
    }
public:
    Time(int h = 0, int m = 0, int s = 0) : secs(wrap(h * 3600 + m * 60 + s)) {}

    Time operator+(const Time& other) const {
        return Time(0, 0, secs + other.secs); // return BY VALUE
    }
};
```
- **`const Time& other`:** Mengirim operand kanan lewat referensi konstan (tanpa menyalin, dan tidak diubah).
- **`const` di akhir (*trailing const*):** Menjamin fungsi tidak mengubah `*this`, sehingga bisa dipanggil pada objek `const` (misal `noon + t1`).
- **Return *by value*, BUKAN referensi (`Time&`):** Jika Anda mengembalikan referensi ke variabel lokal `result`, variabel itu langsung hancur saat fungsi selesai $\rightarrow$ *dangling reference*!

### Pasangan Baku (*Canonical Pair*): Tulis `+=` Dulu, Baru `+`
Agar tidak menulis logika penjumlahan dua kali:
1. Tulis **`+=` sebagai member** yang mengubah `*this` dan mengembalikan **`Time&` (`*this`)**.
   *(Jika `+=` mengembalikan salinan `Time` bukan `Time&`, ekspresi berantai `(x += 10) += 1` akan kehilangan tambahan `1` karena ditambah ke objek sementara!)*
2. Tulis **`+` sebagai non-member** yang menerima `lhs` *by value* (otomatis jadi salinan), lalu memanggil `lhs += rhs`:

```cpp
class Time {
    int secs;
public:
    Time& operator+=(const Time& rhs) {     // member, ubah *this, return *this
        secs = wrap(secs + rhs.secs);
        return *this;
    }
};

Time operator+(Time lhs, const Time& rhs) { // non-member, tanpa duplikasi logika
    lhs += rhs;
    return lhs;
}
```

---

## 2. Member atau Non-Member (`friend`)?

### Menghitung Jumlah Parameter
Pada operator *member*, operand kiri selalu tersembunyi sebagai `*this`:

| Jenis Operator | Sebagai *Member* | Sebagai *Non-Member* | Panggilan Compiler |
| :--- | :--- | :--- | :--- |
| **Binary** (`a + b`) | **1** parameter | **2** parameter | `a.operator+(b)` / `operator+(a, b)` |
| **Unary** (`-a`) | **0** parameter | **1** parameter | `a.operator-()` / `operator-(a)` |
| **Postfix** (`a++`) | **1** (`dummy int`) | **2** (`a, dummy int`) | `a.operator++(0)` |

### Mengapa `1 + t` Gagal pada Member `operator+`?
Misalkan `Time` punya constructor `Time(int h, ...)` yang tidak `explicit`:
- `m + 1` **berhasil** karena `1` adalah parameter fungsi, sehingga compiler bisa mengonversinya menjadi `Time(1, 0, 0)`.
- `1 + m` **GAGAL compile** jika `+` adalah *member*, karena konversi implisit **tidak pernah berlaku untuk `*this`** (`1` bertipe `int`, dan `int` tidak punya method `operator+(Time)`!).
- Dengan menjadikan `+` sebagai **non-member**, baik operand kiri maupun kanan sama-sama berupa parameter biasa, sehingga `1 + m` maupun `m + 1` keduanya berhasil!

> **Catatan `friend` dan `explicit`:**
> - `friend` hanya memberi izin akses ke member `private`, **bukan** menjadikannya member function! Jika getter publik sudah cukup (atau lewat `+=`), tidak perlu `friend`.
> - Hati-hati konversi implisit diam-diam: jika constructor tidak diberi `explicit`, `t + 90` diam-diam mengubah `90` menjadi **90 jam**! Gunakan **`explicit`** pada constructor dan sediakan fungsi statis yang jelas seperti `Time::fromSeconds(90)`.

### Panduan Penempatan Setiap Operator
| Operator | Penempatan Baku | Alasan |
| :--- | :--- | :--- |
| `=`, `[]`, `()`, `->` | **Wajib Member** | Syarat mutlak bahasa C++ |
| `<<`, `>>` (stream) | **Wajib Non-Member** | Operand kirinya `std::ostream` / `std::istream` (milik library standar) |
| `+=`, `-=`, `*=`, `/=`, `++`, `--` | Biasanya **Member** | Mengubah operand kiri dan mengembalikan `*this` |
| `+`, `-`, `*`, `/`, `==`, `!=`, `<`, `>` | Biasanya **Non-Member** | Simetris: kedua sisi boleh menerima konversi tipe |

---

## 3. Operator Stream (`<<` dan `>>`)

Mengapa `operator<<` tidak boleh jadi member `Time`? Karena jika jadi member, pemanggilannya terbalik menjadi `t << std::cout;`!

Bentuk bakunya **wajib non-member** (biasanya `friend`) yang menerima dan mengembalikan stream **by reference** (karena stream tidak bisa disalin):

```cpp
friend std::ostream& operator<<(std::ostream& out, const Time& t) {
    out << std::setfill('0')
        << std::setw(2) << t.secs / 3600 << ':'
        << std::setw(2) << t.secs / 60 % 60 << ':'
        << std::setw(2) << t.secs % 60;
    return out; // kembalikan out agar bisa chaining: cout << a << b
}
```
- **Jangan return `void`:** Jika return `void`, pemanggilan berantai `std::cout << a << b` akan error saat kompilasi.
- **Jangan cetak `\n` di dalam `operator<<`:** Biarkan pemanggil yang menentukan baris barunya.
- **`operator>>` untuk membaca input:** Parameter kedua adalah referensi **non-const** (`Time& t`) karena akan diisi nilai baru. Jika format salah, set `in.setstate(std::ios::failbit);` lalu `return in;` agar loop `while (input >> t)` berhenti otomatis.

---

## 4. Operator Relasional (`==`, `!=`, `<`, `>`, `<=`, `>=`)

### Jaga Konsistensi Keluarga Relasional
Di C++17 (yang dipakai di kuliah ini; belum ada `<=>` C++20), cukup tulis **`==` dan `<`**, lalu turunkan 4 sisanya dari keduanya agar tidak pernah saling bertentangan:
```cpp
bool operator!=(const Student& a, const Student& b) { return !(a == b); }
bool operator> (const Student& a, const Student& b) { return b < a; }
bool operator<=(const Student& a, const Student& b) { return !(b < a); }
bool operator>=(const Student& a, const Student& b) { return !(a < b); }
```

### Penting: `std::sort`, `std::map`, dan `std::set` Menggunakan `<`
- Library standar memakai `operator<` (bukan `==`) untuk mengurutkan dan menentukan kesamaan kunci (*key*)!
- Dua objek dianggap **kunci yang sama** di `std::map`/`std::set` jika `!(a < b) && !(b < a)`.
- **Jebakan:** Jika `operator<` untuk `Student` hanya membandingkan `score`, maka Andi (nilai 85) dan Citra (nilai 85) dianggap sama oleh `std::map`, sehingga kursi Citra akan menimpa Andi! Solusi: bandingkan `score`, lalu jika sama lanjutkan bandingkan `name`.

---

## 5. Operator Unary (`-`, `++`, `--`) dan Logika (`&&`, `||`)

### Unary & Prefix vs Postfix `++`
```cpp
Coord operator-() const { return Coord(-x, -y); }   // unary minus: 0 param

Time& operator++() {                                // PREFIX (++t)
    secs = wrap(secs + 1);
    return *this;                                   // kembalikan objek yang sudah berubah
}

Time operator++(int) {                              // POSTFIX (t++): dummy int penanda
    Time old = *this;                               // simpan nilai lama
    ++*this;                                        // pakai ulang logika prefix
    return old;                                     // kembalikan salinan nilai LAMA
}
```

### Mengapa Jangan Overload `&&` dan `||`?
- **Hilangnya *short-circuit evaluation*:** Operator `&&` bawaan berhenti mengevaluasi sisi kanan jika sisi kiri sudah `false`. Tetapi **overloaded `operator&&` adalah pemanggilan fungsi biasa**, sehingga **kedua argumen selalu dievaluasi lebih dulu**! Penjaga aman seperti `r.hasValue() && r.get() > 10` bisa meledak karena `r.get()` tetap dipanggil saat kosong.
- **Solusi benar:** Gunakan **`explicit operator bool() const`**! Ini membuat tipe Anda boleh dipakai di `if`, `while`, `&&`, `||`, `!` dengan *short-circuit* bawaan tetap aman, sementara penugasan tak sengaja `bool x = obj;` tetap ditolak compiler.

---

## 6. Aturan, Batasan & `operator=`

### Yang Tidak Bisa Diubah Saat Overloading
- **Precedence & Associativity tetap:** `a + b * c` tetap mengalikan dulu.
- **Arity tetap:** Operator binary tetap 2 operand, unary tetap 1 operand.
- **Tidak bisa membuat simbol baru:** Tidak ada `**` atau `<>`.
- **Tidak ada *default argument*:** Kecuali untuk `operator()`.
- Minimal satu operand harus bertipe `class` atau `enum` (tidak bisa mengubah arti `int + int`).

| Kategori | Daftar Operator |
| :--- | :--- |
| **TIDAK BISA di-overload** | `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`, `alignof`, `noexcept`, operator cast, `#` |
| **BISA, tapi WAJIB Member** | `=`, `()`, `[]`, `->` *(Catatan: di buku Tabel 10.1 tertulis tidak bisa, namun sebenarnya bisa sebagai member seperti di §10.7)* |

### `operator=` sebagai Special Member (Jembatan ke Rule of 3)
Jika Anda tidak menulis `operator=`, compiler otomatis membuatkannya dengan menyalin **member demi member**. Ini aman untuk `std::string` dan `std::vector`, tetapi **berbahaya untuk raw pointer pemilik memori** (kedua objek akan menunjuk array yang sama $\rightarrow$ *double free*).

Bentuk baku `operator=`:
```cpp
T& operator=(const T& other) {
    if (this == &other) return *this;       // (1) lindungi dari a = a (self-assignment)
    // (2) salin state other ke *this
    return *this;                           // (3) return *this agar c = b = a bekerja
}
```
- **Bedakan inisialisasi vs assignment:** `Badge d = a;` memanggil **copy constructor**, sedangkan `d = a;` memanggil **`operator=`**.
- Menulis `operator=` sendirian tanpa copy constructor akan memicu peringatan `-Wdeprecated-copy` $\rightarrow$ dibahas tuntas sebagai **Rule of 3** di Meeting 4.

---

## Latihan Self-Check & Pembahasan (Dari Slide)

### Bagian A: Member atau Non-Member & Alasannya
1. `operator<<` untuk mencetak `Time` ke `std::cout`: **Non-member** (operand kiri adalah `std::ostream`, bukan kelas kita).
2. `operator+=` untuk `Time`: **Member** (mengubah operand kiri `*this` dan mengembalikan `*this`).
3. `operator==` untuk `Student` agar bekerja dua arah: **Non-member** (simetris; memungkinkan konversi tipe di kedua sisi).
4. `operator[]` untuk mengembalikan lagu ke-$i$ dari `Playlist`: **Member** (aturan bahasa C++ mewajibkan `[]` sebagai member).

### Bagian B: Membaca Kode
5. `Time operator+(const Time& r) const;`: Ada **2 operand** (karena `+` adalah binary), dan operand **kiri** adalah `*this` (parameternya hanya 1 yaitu `r`).
6. `Time& operator++();` vs `Time operator++(int);`: Yang **kedua (`int`)** adalah **postfix (`t++`)**, dan ia mengembalikan **salinan nilai lama (*by value*)**.
7. `bool operator<(const Time&, const Time&);`: Mengaktifkan penggunaan **`std::sort` / `std::stable_sort`**, **`std::set`**, dan **`std::map`** (sebagai key).

### Bagian C & D: Prediksi Output & Debug
8. **`x` menyimpan 100 detik dan `+=` mengembalikan *copy* (bukan referensi). Nilai `x` setelah `(x += 10) += 1;`?**
   - **Jawaban:** **110 detik**! `x += 10` mengubah `x` menjadi 110 lalu mengembalikan salinan sementara bernilai 110; `+= 1` hanya mengubah salinan sementara tersebut yang langsung dibuang.
9. **`f()` mengembalikan `Gate` tertutup (`false`) dan `Gate` meng-overload `&&`. Pada `f() && g()`, apakah `g()` berjalan?**
   - **Jawaban:** **Ya, `g()` tetap berjalan**, karena overloaded `&&` adalah pemanggilan fungsi biasa sehingga *short-circuit* hilang!
10. **Bug pada kode:**
    ```cpp
    Time& operator+(const Time& other) const {
        Time result(0, 0, secs + other.secs);
        return result;
    }
    ```
    - **Kesalahan:** Mengembalikan referensi (`Time&`) ke variabel lokal `result` yang hancur saat fungsi selesai (*dangling reference* / UB).
    - **Perbaikan:** Ubah tipe kembalian menjadi **by value**: `Time operator+(const Time& other) const`.

