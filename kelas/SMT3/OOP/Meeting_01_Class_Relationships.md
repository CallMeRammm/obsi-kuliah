# Meeting 1 (Week 9) — Hubungan Antarkelas (*Class Relationships*)

> **Fokus Materi:** Memahami 5 jenis hubungan antarkelas di OOP & C++ berdasarkan satu pertanyaan kunci: **"Siapa memiliki siapa (*ownership*), dan kapan objek itu dihancurkan (*lifetime*)?"**

---

## Gambaran Umum Sederhana

Sebelum UTS kita belajar membuat **satu kelas** yang benar. Mulai paruh kedua ini, kita menghubungkan **banyak kelas** menjadi satu sistem.

Cara paling mudah membedakan hubungan antarkelas adalah membayangkan **kehidupan nyata**:
- **Inheritance (*is-a*):** Kucing *adalah jenis* Hewan.
- **Composition (*strong has-a*):** Mobil *punya* Mesin yang dibuat di dalamnya dan hancur bersamanya.
- **Aggregation (*weak has-a*):** Jurusan *punya* Dosen, tapi kalau jurusan tutup, dosen tetap hidup dan bisa pindah ke jurusan lain.
- **Association (*knows-a*):** Dokter dan Pasien saling kenal & berinteraksi, tidak ada yang memiliki siapa pun.
- **Dependency (*uses-a*):** Kurir *memakai* Paket hanya saat mengantar, setelah itu tidak menyimpannya.

---

## Peta Besar: 5 Hubungan & Cara Menyimpannya di C++

Di C++17, jenis anggota kelas (*member variable*) langsung menunjukkan siapa pemilik objeknya:

| Tipe Anggota di C++ | Kepemilikan (*Ownership*) | Hubungan OOP | Simbol UML |
| :--- | :--- | :--- | :--- |
| `class B : public A` | Mewarisi (*is-a*) | **Inheritance** | Garis solid + **segitiga kosong** $\triangle$ menunjuk ke *parent* |
| `T` / `std::vector<T>` (*by value*) | **Penuh (*Full*)** — mati bersama pemilik | **Composition** | Garis + **wajik penuh/hitam** $\blacklozenge$ di sisi pemilik |
| `std::shared_ptr<T>` | **Berbagi (*Shared*)** — hidup selama masih ada pemilik | **Aggregation** | Garis + **wajik kosong** $\lozenge$ di sisi pemilik |
| `T*` / `T&` (*non-owning*) | **Meminjam (*Borrowed*)** — tidak memiliki | **Association** | Garis solid biasa (panah terbuka jika 1 arah) |
| Parameter fungsi `(const T&)` | **Tidak menyimpan sama sekali** | **Dependency** | **Garis putus-putus** + panah terbuka menunjuk ke yang dipakai |

> **Catatan:** `std::unique_ptr<T>` menyatakan **kepemilikan tunggal (*sole ownership*)** lewat pointer (dibahas tuntas di Meeting 4).

---

## 1. Inheritance (*is-a*)

### Konsep Sederhana
Satu kelas adalah **versi khusus** dari kelas induknya (*parent*). Subclass mewarisi atribut dan perilaku *parent*, lalu bisa mengubah atau menambah perilaku baru.

- **Kapan dipakai:** Hanya jika $B$ benar-benar *sejenis* $A$ (contoh: `PhotoPost` adalah `Post`). Jangan pakai *inheritance* kalau sebenarnya cuma "punya" (*has-a*).
- **Aturan wajib di C++:** Jika kelas dasar dipakai secara polimorfik, beri **`virtual ~NamaKelas() = default;`**, dan gunakan `override` di kelas anak.

### Contoh Kode C++ & UML
```cpp
class Post {
protected:
    std::string author;
public:
    Post(std::string a) : author(a) {}
    virtual ~Post() = default;              // wajib virtual pada base class
    virtual void show() const {
        std::cout << "Post by " << author << "\n";
    }
};

class PhotoPost : public Post {             // PhotoPost IS-A Post
    std::string caption;
public:
    PhotoPost(std::string a, std::string c) : Post(a), caption(c) {}
    void show() const override {
        std::cout << "Photo by " << author << ": " << caption << "\n";
    }
};
```
- **UML:** `PhotoPost ──────▷ Post` (garis solid + segitiga kosong mengarah ke `Post`). *(Jika garisnya putus-putus + segitiga kosong, artinya "mengimplementasikan interface").*

---

## 2. Aggregation (*weak has-a*)

### Konsep Sederhana
Kelas utama (*whole*) menyimpan referensi ke bagian (*part*), **tetapi bagian tersebut hidup mandiri**. Satu bagian bisa dimiliki banyak kelas sekaligus (contoh: satu `Lecturer` mengajar di dua `Department`, satu `Song` masuk ke banyak `Playlist`).

- **Lifetime:** Bagian dibuat **di luar** dengan `std::make_shared`, lalu dibagikan masuk. Jika `Department` dihancurkan, `Lecturer` tetap hidup selama `use_count()` belum 0.
- **Penyimpanan C++:** `std::shared_ptr<T>`.

### Contoh Kode C++ & UML
```cpp
class Lecturer {
    std::string name;
public:
    Lecturer(std::string n) : name(n) {}
    void print() const { std::cout << name << "\n"; }
};

class Department {                          // Aggregation
    std::vector<std::shared_ptr<Lecturer>> staff;
public:
    void add(std::shared_ptr<Lecturer> l) { staff.push_back(l); }
};

int main() {
    auto ahmad = std::make_shared<Lecturer>("Ahmad"); // hidup mandiri (use_count = 1)
    {
        Department cs, math;
        cs.add(ahmad);                      // use_count = 2
        math.add(ahmad);                    // use_count = 3
    }                                       // cs & math hancur -> use_count kembali 1
    ahmad->print();                         // Ahmad MASIH HIDUP!
}
```
- **UML:** `Department ◇────── Lecturer` (**wajik kosong** menempel di sisi `Department`).

---

## 3. Composition (*strong has-a*)

### Konsep Sederhana
Pemilik (**whole**) memiliki bagian (**part**) secara **penuh dan eksklusif**. Bagian diciptakan di dalam pemilik dan **mati bersamaan** ketika pemilik hancur. Satu daun (`Leaf`) hanya milik satu pohon (`Tree`).

- **Lifetime:** Saat pemilik dihancurkan, **body destructor pemilik berjalan dulu**, baru seluruh member di dalamnya dihancurkan.
- **Penyimpanan C++:** Disimpan **by value** (`std::vector<Leaf>` atau `Leaf`), bukan pointer.
- **Value semantics:** Jika `Tree b = a;` disalin, `b` otomatis punya salinan daunnya sendiri yang terpisah.
- **Cara memaksa aturan composition oleh compiler:** Buat constructor `Leaf` menjadi `private` dan jadikan `friend class Tree;`, sehingga tidak ada yang bisa membuat `Leaf` liar di luar `Tree`!

### Contoh Kode C++ & UML
```cpp
class Leaf {
    std::string color;
public:
    Leaf(std::string c) : color(c) {}
    ~Leaf() { std::cout << "  ~Leaf(" << color << ")\n"; }
};

class Tree {                                // Composition (by value)
    std::vector<Leaf> leaves;
public:
    Tree(int n, std::string c) {
        leaves.reserve(n);                  // mencegah realokasi berlebih saat emplace
        for (int i = 0; i < n; ++i) leaves.emplace_back(c);
    }
    ~Tree() { std::cout << "~Tree\n"; }
};

int main() {
    { Tree t(3, "Green"); }
    // Urutan output: "~Tree", lalu 3x "~Leaf(Green)"
}
```
- **UML:** `Tree ◆────── Leaf` (**wajik penuh/hitam** menempel di sisi `Tree`).

### Ringkas: Perbedaan Aggregation vs Composition
| Aspek | Aggregation (*Weak has-a*) | Composition (*Strong has-a*) |
| :--- | :--- | :--- |
| **Tipe Member** | `std::vector<std::shared_ptr<T>>` | `std::vector<T>` (*by value*) |
| **Tempat Dibuat** | Di luar pemilik | Di dalam pemilik |
| **Jika Pemilik Mati** | Bagian tetap hidup | Bagian ikut mati |
| **Simbol UML** | Wajik kosong ($\lozenge$) | Wajik penuh ($\blacklozenge$) |

---

## 4. Association (*knows-a*)

### Konsep Sederhana
Dua kelas sejajar saling mengenal dan berinteraksi (contoh: `Doctor` dan `Patient`, atau `User` mengikuti `User`). **Tidak ada kepemilikan sama sekali.** Hubungannya bisa 1 arah (`Doctor -> Patient`) atau 2 arah (keduanya saling menyimpan pointer).

- **Penyimpanan C++:** Pointer mentah non-pemilik `T*` atau referensi `T&` (*borrowed*).
- **Jebakan Dangling Pointer:** Karena hanya meminjam alamat, objek target **tidak boleh mati lebih dulu** daripada pemegangnya! Jika `Patient` lokal keluar dari scope sementara `Doctor` masih menyimpan alamatnya, mengaksesnya adalah **Undefined Behaviour** (`stack-use-after-scope` saat dicek dengan `-fsanitize=address`).

### Contoh Kode C++ & UML
```cpp
class Patient {
    std::string name;
public:
    Patient(std::string n) : name(n) {}
    const std::string& getName() const { return name; }
};

class Doctor {                              // Association (non-owning)
    std::vector<Patient*> patients;
public:
    void addPatient(Patient* p) { patients.push_back(p); }
    void show() const {
        for (auto* p : patients) std::cout << p->getName() << " ";
    }
};
```
- **UML:** `Doctor ──────> Patient` (garis solid biasa dengan panah terbuka untuk 1 arah; tanpa panah jika 2 arah).

---

## 5. Dependency (*uses-a*)

### Konsep Sederhana
Hubungan **paling longgar**. Kelas A hanya memakai kelas B sebentar di dalam **satu pemanggilan method** (lewat parameter), tidak menyimpannya sebagai *field*.

- **Keuntungan:** Satu objek `Notification` bisa dipakai ulang untuk mengirim ke banyak `UserAccount`, bahkan bisa di-*overload* untuk menerima `Invoice`!
- **Penyimpanan C++:** Hanya muncul sebagai **parameter fungsi** (`const UserAccount& u`).

### Contoh Kode C++ & UML
```cpp
class Notification {                        // Dependency: tidak ada member UserAccount
public:
    void send(const UserAccount& u) const {
        std::cout << "Hello " << u.name << ", balance " << u.balance << "\n";
    }
};
```
- **UML:** `Notification - - - -> UserAccount` (**garis putus-putus** + panah terbuka ke kelas yang dipakai).

---

## Panduan Memilih Hubungan (Tanya Berurutan 1–5)

1. Apakah $B$ adalah *sejenis* $A$? $\rightarrow$ **Inheritance** (*is-a*)
2. Apakah $A$ hanya memakai $B$ sekali sebagai parameter method? $\rightarrow$ **Dependency** (*uses-a*)
3. Apakah $A$ menyimpan $B$, dan $B$ harus mati bersama $A$? $\rightarrow$ **Composition** (*by value*)
4. Apakah $A$ menyimpan $B$, tetapi $B$ hidup mandiri / dibagi bersama? $\rightarrow$ **Aggregation** (`shared_ptr`)
5. Apakah $A$ dan $B$ hanya rekan sejajar yang saling kenal? $\rightarrow$ **Association** (`T*` / `T&`)

---

## Kesalahan Umum yang Harus Dihindari
- Menggunakan `new`/`delete` manual untuk kepemilikan, padahal bisa memakai *by value* atau `shared_ptr`/`unique_ptr`.
- Menyimpan pointer non-pemilik ke objek lokal yang mati lebih dulu (*dangling pointer*).
- Menyimpan objek parameter menjadi member kelas tanpa sengaja (mengubah *dependency* menjadi *association*, sehingga kelas kehilangan fleksibilitasnya).
- Lupa memberi `virtual` destructor pada kelas induk (*base class*) polimorfik.

---

## Latihan Self-Check & Pembahasan (Dari Slide)

### Bagian A: Tentukan Hubungan & Tipe Member C++
1. **Car — Engine** (*dibangun bersama mobil, mati bersama mobil*): **Composition** $\rightarrow$ `Engine engine;` (*by value*).
2. **Playlist — Song** (*lagu yang sama bisa ada di banyak playlist*): **Aggregation** $\rightarrow$ `std::vector<std::shared_ptr<Song>> songs;`.
3. **Teacher — Student** (*berinteraksi, tidak ada yang memiliki*): **Association** $\rightarrow$ `std::vector<Student*> students;`.
4. **Printer — Document** (*dipakai hanya saat `print()`*): **Dependency** $\rightarrow$ `void print(const Document& doc);` (parameter).

### Bagian B: Baca Kode & Sebutkan Hubungannya
5. `std::vector<std::shared_ptr<Track>> tracks;` $\rightarrow$ **Aggregation**.
6. `Address address;` (member di dalam `User`) $\rightarrow$ **Composition**.
7. `void render(const Canvas& c);` (`c` tidak disimpan) $\rightarrow$ **Dependency**.

### Bagian C & D: Prediksi Output & Debug
8. **Sebuah `Post` memiliki dua `Comment` (by value). Saat `Post` hancur, urutan destructor yang tercetak?**
   - **Jawaban:** Body destructor `~Post()` berjalan **lebih dulu**, baru diikuti oleh destructor member `Comment` (biasanya dalam urutan terbalik dari deklarasi/konstruksi).
9. **Sebuah `User` dimasukkan ke dua `Group` (`shared_ptr<User>`), dan masih ada variabel lokal `u` di `main` (total `use_count = 3`). Jika 1 `Group` hancur, apakah `~User` jalan? Berapa `use_count` sekarang?**
   - **Jawaban:** Jika awalnya dipegang oleh 2 Group saja (`use_count = 2`), maka setelah 1 Group hancur, `~User` **belum berjalan** karena `use_count` turun menjadi **1** (masih dipegang Group kedua). Jika masih ada variabel di `main`, turun dari `3` menjadi `2`.
10. **Bug pada fungsi `makeTeam()`:**
    ```cpp
    Team makeTeam() {
        Player a("A"), b("B");              // variabel LOKAL
        Team t; t.add(&a); t.add(&b);
        return t;                           // a dan b mati saat fungsi selesai!
    }
    ```
    - **Apa yang rusak?** `Team` menyimpan alamat `&a` dan `&b` yang berada di *stack* lokal `makeTeam()`. Begitu fungsi `return`, `a` dan `b` hancur, sehingga `Team` berisi **dangling pointer**!
    - **Perbaikan termudah:** Buat `Player` menggunakan `std::make_shared<Player>(...)` (Aggregation, jika `Player` hidup di luar `Team`) **atau** simpan `Player` *by value* di dalam `Team` (Composition, `t.add(Player("A"))`).

