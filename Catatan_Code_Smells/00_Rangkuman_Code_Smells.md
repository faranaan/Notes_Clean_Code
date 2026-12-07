# Rangkuman Lengkap Code Smells (1–5) & Teknik Refactoring

Dokumen ini merangkum seluruh **5 kategori Code Smells** (total **22 faktor**) beserta penjelasan, gejala, dan teknik refactoring-nya **tanpa contoh kode**. Untuk melihat studi kasus kode sebelum/sesudah (*before & after*) dan diagram UML hasil refactoring pada repository ini, buka masing-masing catatan detailnya (`01` s.d. `05`).

> [!NOTE]
> **Apa itu Code Smell?**  
> *Code smell* adalah indikasi atau gejala pada struktur kode yang menandakan adanya kelemahan desain (*design flaw*). Kode yang memiliki *smell* tetap bisa dikompilasi dan berjalan dengan benar, tetapi sulit dibaca, sulit dirawat, rentan menimbulkan *bug* saat dimodifikasi, serta memperlambat pengembangan jangka panjang.

---

## Ringkasan 5 Kategori Code Smells

| No | Kategori | Fokus Masalah Utama | Jumlah Faktor | Catatan Detail |
|---|---|---|---|---|
| 1 | **Bloaters** | Kode, method, class, atau parameter tumbuh terlalu besar dan gemuk | 5 | [01_Bloaters.md](01_Bloaters.md) |
| 2 | **Object-Orientation Abusers (OOA)** | Penerapan prinsip Pemrograman Berorientasi Objek (OOP) yang keliru atau tidak lengkap | 4 | [02_Object_Orientation_Abusers.md](02_Object_Orientation_Abusers.md) |
| 3 | **Change Preventers** | Satu perubahan kebutuhan memicu efek domino ke banyak tempat atau memecah fokus satu class | 3 | [03_Change_Preventers.md](03_Change_Preventers.md) |
| 4 | **Couplers** | Ketergantungan antarkelas terlalu erat (*tight coupling*) atau delegasi berlebihan | 4 | [04_Couplers.md](04_Couplers.md) |
| 5 | **Dispensables** | Elemen kode yang tidak perlu, mubazir, atau hanya menambah beban pemeliharaan | 6 | [05_Dispensables.md](05_Dispensables.md) |

---

## 1. Bloaters

**Penjelasan Kategori:**  
*Bloaters* muncul ketika kode, *method*, *class*, atau daftar parameter terus membengkak seiring berjalannya waktu karena fitur baru terus ditambahkan ke tempat yang sama tanpa dipecah atau dimodelkan sebagai konsep domain tersendiri.

| Faktor Code Smell | Penjelasan & Gejala | Cara Refactoring |
|---|---|---|
| **Long Method** | Satu *method* terlalu panjang karena menangani terlalu banyak tanggung jawab sekaligus (validasi, pencarian, perhitungan, pembaruan status, hingga penyimpanan) dengan tingkat abstraksi yang bercampur aduk. | **Extract Method**, *Replace Temp with Query*, *Introduce Parameter Object*, *Preserve Whole Object*, *Decompose Conditional*. |
| **Large Class** | Satu *class* menumpuk terlalu banyak *field* dan *method* yang berasal dari tanggung jawab berbeda (tidak kohesif). Perubahan satu fitur berisiko merusak fitur lain di *class* yang sama. | **Extract Class**, *Extract Subclass*, *Extract Interface*, *Duplicate Observed Data*. |
| **Primitive Obsession** | Menggunakan tipe primitif atau `String`/`int` mentah untuk mewakili konsep domain yang punya aturan bisnis sendiri (misalnya kode status, rentang tanggal, mata uang, atau nomor identitas). | **Replace Data Value with Object** / **Replace Type Code with Class/Enum**, *Replace Type Code with Subclasses*, *Replace Type Code with State/Strategy*, *Introduce Parameter Object*, *Replace Array with Object*. |
| **Long Parameter List** | Daftar parameter pada *method* atau konstruktor terlalu panjang (umumnya lebih dari 3–4 parameter) sehingga pemanggilan rawan tertukar urutan dan sulit diperluas. | **Introduce Parameter Object**, **Preserve Whole Object**, *Replace Parameter with Method Call*. |
| **Data Clumps** | Sekelompok data atau parameter yang selalu muncul bersama-sama di berbagai *field* atau tanda tangan *method*, menandakan data tersebut sebenarnya merupakan satu objek utuh. | **Extract Class**, **Introduce Parameter Object**, *Preserve Whole Object*. |

---

## 2. Object-Orientation Abusers (OOA)

**Penjelasan Kategori:**  
*Object-Orientation Abusers* terjadi ketika kode sebenarnya ditulis dalam bahasa berorientasi objek, tetapi tidak memanfaatkan mekanisme OOP (seperti *encapsulation*, *inheritance*, dan *polymorphism*) secara tepat, atau justru memaksakan hierarki pewarisan yang tidak cocok.

| Faktor Code Smell | Penjelasan & Gejala | Cara Refactoring |
|---|---|---|
| **Alternative Classes with Different Interfaces** | Dua *class* atau lebih menjalankan fungsi dan konsep yang sama, tetapi memiliki nama *method* atau tanda tangan (*signature*) yang berbeda sehingga tidak bisa dipakai secara polimorfik dan memaksa kode pemanggil menulis cabang `if/else` terpisah. | **Rename Method**, **Move Method**, **Add Parameter**, **Parameterize Method**, **Extract Superclass / Extract Interface** (menyatukan kontrak *interface* bersama). |
| **Refused Bequest** | *Subclass* mewarisi *method* atau *property* dari *superclass*, tetapi sebagian di antaranya tidak relevan atau tidak digunakan (sering kali di-*override* hanya untuk melempar *exception* atau dibiarkan kosong). | **Push Down Method**, **Push Down Field**, atau **Replace Inheritance with Delegation** (mengganti pewarisan dengan komposisi/delegasi atau memisahkan *subclass* yang sebenarnya tidak termasuk keluarga perilaku tersebut). |
| **Switch Statement** | Penggunaan percabangan `switch` atau `if-else` berantai yang panjang berdasarkan tipe objek atau kode tertentu dan sering berulang di banyak *class* (misalnya menghitung tarif di satu tempat dan estimasi di tempat lain). | **Replace Conditional with Polymorphism**, **Replace Type Code with Subclasses**, **Replace Type Code with State/Strategy**, *Introduce Null Object*, *Replace Parameter with Explicit Methods*. |
| **Temporary Field** | *Field* pada suatu *class* hanya diisi dan dipakai dalam kondisi atau skenario tertentu saja, sementara di luar skenario itu nilainya kosong/`null` sehingga membingungkan pembaca kode. | **Extract Class** (memindahkan *field* sementara dan perilakunya ke *class* khusus) dan **Introduce Null Object**. |

---

## 3. Change Preventers

**Penjelasan Kategori:**  
*Change Preventers* adalah kondisi desain yang membuat setiap modifikasi terasa berat dan berisiko karena struktur tanggung jawab tidak selaras dengan arah perubahan kebutuhan sistem. Satu perubahan bisa menyebar ke banyak *class*, atau satu *class* justru terus berubah untuk banyak alasan yang berbeda.

| Faktor Code Smell | Penjelasan & Gejala | Cara Refactoring |
|---|---|---|
| **Divergent Change** | Satu *class* terus-menerus harus diubah untuk banyak alasan atau sumbu perubahan yang tidak saling berkaitan (misalnya logika pendaftaran, pencatatan transaksi, dan format laporan harian menumpuk di satu *class*). | **Extract Class** (memisahkan tiap tanggung jawab ke *class* tersendiri agar setiap *class* hanya punya satu alasan untuk berubah), *Extract Superclass*, *Extract Subclass*. |
| **Shotgun Surgery** | Kebalikan dari *Divergent Change*: satu perubahan kecil di satu aturan bisnis memaksa pengembang mengedit banyak *class* berbeda secara bersamaan. Jika ada satu tempat yang terlewat, muncul *bug* inkonsistensi. | **Move Method**, **Move Field**, dan **Inline Class** / **Extract Class** baru untuk menyatukan perilaku dan data yang selalu berubah bersama ke satu lokasi tunggal. |
| **Parallel Inheritance Hierarchies** | Kondisi khusus dari *Shotgun Surgery*: setiap kali membuat *subclass* baru di satu hierarki pewarisan, kita terpaksa membuat *subclass* pasangan di hierarki pewarisan lain dengan struktur sejajar. | **Move Method** dan **Move Field** untuk memindahkan perilaku dan data dari salah satu hierarki ke hierarki utama, sehingga hierarki bayangan dapat dihapus. |

---

## 4. Couplers

**Penjelasan Kategori:**  
*Couplers* mencakup *code smell* yang menciptakan ketergantungan (*coupling*) berlebihan antar-class atau justru delegasi berlebih tanpa nilai tambah. Akibatnya, *class* sulit diuji secara terisolasi dan sensitif terhadap perubahan struktur internal *class* lain.

| Faktor Code Smell | Penjelasan & Gejala | Cara Refactoring |
|---|---|---|
| **Feature Envy** | Sebuah *method* di suatu *class* tampak jauh lebih tertarik mengakses data dan *getter* milik *class* lain dibandingkan *field* miliknya sendiri. | **Move Method** (memindahkan *method* ke *class* pemilik data) dan **Extract Method** (bila hanya sebagian blok kode yang "iri"). |
| **Inappropriate Intimacy** | Dua *class* saling mengintip atau mengakses detail internal secara langsung (misalnya menyentuh *field* internal non-publik atau ketergantungan dua arah yang terlalu rapat). | **Move Method**, **Move Field**, **Hide Delegate**, **Change Bidirectional Association to Unidirectional**, **Extract Class**, atau **Replace Inheritance with Delegation**. |
| **Message Chains** | Kode pemanggil melakukan pemanggilan berantai panjang untuk menjangkau objek atau nilai yang ada jauh di dalam struktur objek lain, sehingga bergantung pada seluruh jalur navigasi objek perantara. | **Hide Delegate** (menyediakan *method* pembungkus di objek perantara), **Extract Method**, dan **Move Method**. |
| **Middle Man** | Sebuah *class* tidak melakukan logika nyata dan hampir seluruh *method*-nya hanya meneruskan panggilan secara langsung ke satu *class* delegasi lain. | **Remove Middle Man** (membuat klien memanggil objek tujuan secara langsung), **Inline Method**, atau **Replace Delegation with Inheritance**. |

---

## 5. Dispensables

**Penjelasan Kategori:**  
*Dispensables* adalah bagian kode yang keberadaannya tidak diperlukan (*mubazir*), membebani pembacaan, dan tidak membawa nilai fungsional baru. Menghapus atau menyederhanakannya membuat kode lebih bersih, ringan, dan mudah dipahami.

| Faktor Code Smell | Penjelasan & Gejala | Cara Refactoring |
|---|---|---|
| **Comments** | Komentar panjang digunakan untuk menutupi kode yang rumit, nama variabel/method yang tidak jelas, atau blok logika yang berbelit-belit (*deodorant* untuk kode berbau). | **Extract Method**, **Rename Method / Rename Variable**, **Introduce Assertion** (membuat kode mampu menjelaskan dirinya sendiri sehingga komentar penjelas tak lagi diperlukan). |
| **Duplicate Code** | Potongan logika, perhitungan, atau struktur kode yang sama atau sangat mirip muncul berulang kali di dua atau lebih tempat berbeda, membuat perbaikan *bug* harus dilakukan berkali-kali. | **Extract Method**, **Pull Up Method / Field** (jika di *subclass* bersaudara), **Extract Class / Form Template Method**, atau **Substitute Algorithm**. |
| **Lazy Class** | Sebuah *class* melakukan terlalu sedikit pekerjaan (misalnya hanya membungkus satu operasi sederhana atau hanya sebagai sisa hasil refactoring lain) sehingga tidak sebanding dengan biaya pemeliharaannya. | **Inline Class** (menggabungkan isinya ke *class* lain yang relevan) dan **Collapse Hierarchy**. |
| **Data Class** | *Class* atau struktur data yang hanya berisi *field*, *getter*, dan *setter* tanpa perilaku (*behavior*) bisnis apa pun, sementara *class* lain yang memanipulasi datanya dari luar. | **Encapsulate Field / Encapsulate Collection**, **Move Method** dan **Extract Method** (memindahkan logika domain yang memproses data tersebut masuk ke *Data Class*), serta menghapus *setter* yang tidak perlu. |
| **Dead Code** | Variabel, parameter, *field*, *method*, atau bahkan *class* yang sudah tidak pernah dipanggil atau dieksekusi lagi di alur program mana pun. | **Delete / Remove Unused Code** (hapus *method*, *class*, *field*, parameter, atau cabang kode yang tidak terpakai), dan **Collapse Hierarchy**. |
| **Speculative Generality** | Abstraksi, *interface*, parameter, *hook*, atau *template* yang dibuat secara berlebihan untuk mengantisipasi kebutuhan masa depan yang belum tentu pernah terjadi ("berjaga-jaga"). | **Collapse Hierarchy**, **Inline Class**, **Inline Method**, **Remove Parameter**, dan **Rename Method**. |

---

## Ringkasan Teknik Refactoring yang Digunakan

| Teknik Refactoring | Fungsi Utama | Digunakan untuk Mengatasi Code Smell |
|---|---|---|
| **Extract Method** | Memecah blok kode panjang atau berulang menjadi *method* kecil bermakna jelas | Long Method, Comments, Duplicate Code, Feature Envy, Data Class |
| **Extract Class** | Memisahkan tanggung jawab atau kelompok data terkait ke *class* baru yang kohesif | Large Class, Data Clumps, Temporary Field, Divergent Change, Inappropriate Intimacy |
| **Move Method / Move Field** | Memindahkan *method* atau *field* ke *class* pemilik data/tanggung jawab sebenarnya | Alternative Classes, Shotgun Surgery, Parallel Inheritance Hierarchies, Feature Envy, Inappropriate Intimacy, Data Class |
| **Introduce Parameter Object** | Menggabungkan parameter yang selalu bersama menjadi satu objek/record bernilai | Long Method, Primitive Obsession, Long Parameter List, Data Clumps |
| **Preserve Whole Object** | Mengirimkan satu objek utuh sebagai parameter alih-alih memecah beberapa nilai darinya | Long Method, Long Parameter List, Data Clumps |
| **Replace Data Value / Type Code with Object / Enum** | Mengubah nilai primitif/string status menjadi objek domain atau `enum` dengan aturan sendiri | Primitive Obsession |
| **Replace Conditional with Polymorphism** | Mengganti percabangan `switch`/`if-else` berbasis tipe dengan *interface*/*abstract method* polimorfik | Switch Statement |
| **Extract Interface / Superclass & Rename Method** | Menyamakan nama dan kontrak *method* agar class setara dapat diperlakukan polimorfik | Alternative Classes with Different Interfaces |
| **Push Down Method / Field** | Memindahkan fitur milik *superclass* yang hanya dipakai sebagian turunan ke *subclass* relevan | Refused Bequest |
| **Replace Inheritance with Delegation** | Mengubah pewarisan yang tidak cocok menjadi hubungan komposisi/delegasi | Refused Bequest, Inappropriate Intimacy |
| **Hide Delegate** | Menyembunyikan rantai pemanggilan panjang dengan menyediakan *method* delegasi di perantara | Inappropriate Intimacy, Message Chains |
| **Remove Middle Man** | Menghapus lapisan delegasi pasif agar klien memanggil objek tujuan secara langsung | Middle Man |
| **Inline Class / Collapse Hierarchy** | Melebur *class* atau hierarki yang terlalu kecil/spekulatif ke *class* yang lebih tepat | Lazy Class, Shotgun Surgery, Speculative Generality |
| **Delete Unused Code / Remove Parameter** | Menghapus variabel, *field*, parameter, *method*, atau *class* yang tidak terpakai | Dead Code, Speculative Generality |
| **Encapsulate Field / Remove Setting Method** | Melindungi akses internal data dan membatasi perubahan nilai yang tak semestinya | Data Class, Inappropriate Intimacy |

---

## Panduan Relasi UML Class Diagram (Untuk Membaca Diagram `01`–`05`)

Bagian ini merangkum perbedaan **6 jenis relasi antarkelas** yang dipakai pada diagram UML di catatan `01` s.d. `05`, diurutkan dari ikatan paling **longgar** ke paling **kuat**, lengkap dengan contoh sederhana `ClassA` dan `ClassB`.

### 1. Dependency (`..>` — Garis putus-putus panah terbuka)
* **Makna:** *"Memakai sesaat"* (*uses-a*). `ClassA` hanya membutuhkan `ClassB` sementara di dalam sebuah *method*, tanpa menyimpannya sebagai atribut/*field*.
```java
class ClassB {
    void cetak() {}
}

class ClassA {
    void proses(ClassB b) {
        b.cetak();
    }
}
```
* **Karena bagian ini:** `ClassB` hanya muncul sebagai **parameter *method*** `proses(ClassB b)` (bukan *field* milik `ClassA`), maka hubungannya adalah **Dependency (`ClassA ..> ClassB`)**.

### 2. Association (`-->` — Garis solid panah terbuka)
* **Makna:** *"Mengenal / terhubung"* (*knows-a* / *has-a* umum). `ClassA` menyimpan referensi ke `ClassB` sebagai data/status miliknya.
```java
enum ClassB {
    AKTIF, NONAKTIF
}

class ClassA {
    private ClassB status = ClassB.AKTIF;
}
```
* **Karena bagian ini:** `ClassB` disimpan sebagai ***field* di level class** (`private ClassB status`), sehingga `ClassA` memiliki referensi permanen ke `ClassB` (**Association `ClassA --> ClassB`**).

### 3. Aggregation (`o--` — Garis solid dengan wajik kosong)
* **Makna:** *"Memiliki bagian secara longgar"* (*whole–part* lemah). `ClassA` menampung/memakai `ClassB`, tetapi **`ClassB` dibuat di luar `ClassA`** sehingga jika objek `ClassA` dihapus, objek `ClassB` tetap bisa hidup sendiri.
```java
class ClassB {}

class ClassA {
    private final ClassB b;

    ClassA(ClassB b) {
        this.b = b;
    }
}
```
* **Karena bagian ini:** `ClassB` disimpan sebagai *field* (`private final ClassB b;`), tetapi objeknya **dikirim dari luar lewat *constructor*** `ClassA(ClassB b)`, bukan dibuat di dalam `ClassA` (**Aggregation `ClassA o-- ClassB`**).

### 4. Composition (`*--` — Garis solid dengan wajik penuh)
* **Makna:** *"Memiliki bagian secara penuh"* (*part-of* kuat). Siklus hidup `ClassB` terikat penuh pada `ClassA`—jika `ClassA` dihancurkan, `ClassB` ikut hilang.
```java
class ClassB {}

class ClassA {
    private final ClassB b = new ClassB();
}
```
* **Karena bagian ini:** `ClassB` disimpan sebagai *field* **dan dibuat langsung di dalam `ClassA`** (`new ClassB()`), sehingga kepemilikannya mutlak (**Composition `ClassA *-- ClassB`**).

### 5. Inheritance / Generalization (`<|--` — Garis solid panah segitiga kosong)
* **Makna:** *"Adalah jenis dari"* (*is-a*). `ClassA` mewarisi atribut dan *method* dari `ClassB` sebagai induknya.
```java
abstract class ClassB {
    abstract void jalan();
}

class ClassA extends ClassB {
    @Override
    void jalan() {}
}
```
* **Karena bagian ini:** `ClassA` memakai kata kunci **`extends ClassB`** (**Inheritance `ClassB <|-- ClassA`**).

### 6. Realization / Implementation (`<|..` — Garis putus-putus panah segitiga kosong)
* **Makna:** *"Memenuhi kontrak"* (*can-do*). `ClassA` mengimplementasikan seluruh kontrak *method* yang didefinisikan oleh `InterfaceB`.
```java
interface InterfaceB {
    void kirim();
}

class ClassA implements InterfaceB {
    @Override
    public void kirim() {}
}
```
* **Karena bagian ini:** `ClassA` memakai kata kunci **`implements InterfaceB`** (**Realization `InterfaceB <|.. ClassA`**).

### Aturan Posisi Panah & Simbol (Menempel di `ClassA` atau `ClassB`?)

Agar tidak terbalik saat menggambar atau membaca diagram:

1. **Dependency (`ClassA ..> ClassB`) & Association (`ClassA --> ClassB`):**  
   **Panah terbuka (`>`) menempel di `ClassB`** (pihak yang dipakai/dirujuk).  
   *Cara ingat:* Panah selalu **menunjuk ke yang dibutuhkan** oleh `ClassA`.
2. **Aggregation (`ClassA o-- ClassB`) & Composition (`ClassA *-- ClassB`):**  
   **Wajik (`o` atau `*`) menempel di `ClassA`** (sang pemilik/wadah), **bukan** di `ClassB`.  
   *Cara ingat:* Wajik selalu menempel di **"induk wadah/pemilik"** (*whole*), sedangkan garis polosnya mengarah ke **isi/bagian** (*part*).
3. **Inheritance (`ClassB <|-- ClassA`) & Realization (`InterfaceB <|.. ClassA`):**  
   **Segitiga kosong (`<|`) menempel di `ClassB` / `InterfaceB`** (sang induk/*superclass*/*interface*), **bukan** di `ClassA`.  
   *Cara ingat:* Anak (`ClassA`) selalu **"menunjuk ke atas/ke induknya"**.

### Ringkasan Cepat Membedakan Relasi dari Kode Java

| Ciri yang Terlihat di Kode Java | Relasi UML | Penulisan Mermaid | Simbol Menempel di |
|---|---|---|---|
| `ClassB` hanya jadi parameter, return type, atau variabel lokal *method* di `ClassA` | **Dependency** | `ClassA ..> ClassB` | Panah `>` di **`ClassB`** (yang dipakai) |
| `ClassB` disimpan sebagai *field* referensi umum/status di `ClassA` | **Association** | `ClassA --> ClassB` | Panah `>` di **`ClassB`** (yang dirujuk) |
| `ClassB` jadi *field* di `ClassA` dan dikirim dari luar (*constructor*/*setter*) | **Aggregation** | `ClassA o-- ClassB` | Wajik `o` di **`ClassA`** (pemilik/wadah) |
| `ClassB` jadi *field* di `ClassA` dan dibuat sendiri (`new`) di dalam `ClassA` | **Composition** | `ClassA *-- ClassB` | Wajik `*` di **`ClassA`** (pemilik penuh) |
| `class ClassA extends ClassB` | **Inheritance** | `ClassB <\|-- ClassA` | Segitiga `<\|` di **`ClassB`** (induk) |
| `class ClassA implements InterfaceB` | **Realization** | `InterfaceB <\|.. ClassA` | Segitiga `<\|` di **`InterfaceB`** (*interface*) |
