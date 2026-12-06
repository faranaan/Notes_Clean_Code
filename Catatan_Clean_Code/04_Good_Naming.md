# Clean Code: Good Naming

Ringkasan aturan penamaan yang baik (**Good Naming**) agar kode menjadi **Self-Documenting Code** dan meningkatkan **Bus Factor**.

---

## 1. Pengertian & Tujuan Naming

* **Naming** adalah aturan penamaan pada:
  1. *Class*
  2. *Field* & Variabel
  3. Fungsi / *Method*
  4. *Interface*
* **Tujuan:** Membuat penamaan elemen kode mudah dipahami oleh programmer lain sehingga menghasilkan **Self-Documenting Code** (kode yang dapat dipahami tanpa dokumentasi berjilid-jilid) dan meningkatkan **Bus Factor**.

---

## 2. Enam Kriteria Good Naming

### 1. Intention-Revealing
Nama harus langsung mengungkapkan **maksud dan tujuannya** secara jelas.
* **Contoh:**
  * `Address` memiliki `street`, `houseNumbers`, `phoneNumber`, `postalCode`, `city`, `state`, `country`, dan `getFullAddress()`.
  * Mengekstrak kondisi `if (balance <= 0)` menjadi `if (isBankrupt())` dengan method `public boolean isBankrupt()`.

### 2. One Word per Concept
Gunakan **satu kata yang konsisten** untuk konsep yang sama di seluruh kode program.
* **Contoh:** Jika `MemberManager` menggunakan `addMember(...)` dan `removeMember(...)`, maka `ItemManager` juga harus konsisten menggunakan `addItem(...)` dan `removeItem(...)` — bukan `insertItem(...)` dan `deleteItem(...)`.

### 3. Pronounceable
Nama harus **mudah diucapkan** saat diskusi antar-developer, hindari singkatan yang aneh.
* **Contoh Perbaikan:**
  * `playerscr` $\rightarrow$ `playerScore`
  * `nofenmy` $\rightarrow$ `numberOfEnemy`
  * `itm` $\rightarrow$ `item`
  * `getItmLst()` $\rightarrow$ `getItemList()`

### 4. Searchable
Hindari angka/nilai mentah (*magic numbers*) yang sulit dicari dengan fitur *search*; ganti dengan konstanta bernama jelas.
* **Contoh Perbaikan pada `UXQualityTester`:**
  * Angka `9` dan `6` diekstrak menjadi:
    * `public static final int LOWER_BOUND_PROMOTER_SCORE = 9;`
    * `public static final int UPPER_BOUND_DETRACTOR_SCORE = 6;`
    * `public static final int UPPER_BOUND_MILLERS_LAW = 9;`

### 5. Problem Domain Name
Jika tidak ada istilah teknis pemrograman yang pas, gunakan **nama dari domain masalah** bisnis/kasus yang dikerjakan.
* **Contoh:** Kasus *Closest Pair Problem* diberi nama `ClosestPairFinder` dengan method `getPair(List<Point> points)`.

### 6. Solution Domain Name
Gunakan istilah dari **domain solusi teknis/ilmu komputer** (nama algoritma, *design pattern*, struktur data) agar langsung dipahami sesama programmer.
* **Contoh:**
  * `AStarPathFinder` (`findPath(...)`)
  * `Base64Encoder` (`encode(...)`, `decode(...)`)
  * `RecursiveFibonacci` dan `DynamicProgrammingFibonacci` (`implements IFibonacciGenerator`)
