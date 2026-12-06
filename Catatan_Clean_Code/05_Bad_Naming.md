# Clean Code: Bad Naming

Ringkasan 6 kategori **Bad Naming** — penamaan buruk yang membuat programmer lain pusing saat membaca kode.

---

## 1. Disinformation / Meaningless Naming
Nama tidak memberi informasi apa pun tentang fungsi atau isi elemennya, atau bahkan menyesatkan.
* **Contoh Buruk:**
  * Nama tidak bermakna: `class MyClass`, `var1`, `var2`, `theList`, `doMethod(int a, int b)`.
  * Parameter `generatePrime(int a, int b)` yang tidak jelas artinya.
* **Perbaikan:** Ubah `a, b` menjadi nama bermakna `generatePrime(int lowerBound, int upperBound)`.

---

## 2. Encoding
Menyelipkan prefiks/kode tipe data (seperti *Hungarian Notation*) ke dalam nama variabel/method.
* **Contoh Buruk:**
  ```java
  private double d_base;
  private double d_height;
  private double A() { return 0.5 * d_base * d_height; }
  ```
  *(IDE modern sudah menampilkan tipe data, sehingga prefiks `d_` hanya mengotori nama).*

---

## 3. Mental Mapping
Memakai nama satu huruf (`b`, `h`, `x`, `y`) yang memaksa pembaca menerjemahkan sendiri di kepala apa maksud huruf tersebut.
* **Contoh Buruk:**
  ```java
  public class Triangle {
      public int b;
      public int h;
      public double getArea() { return 0.5 * b * h; }
  }
  ```

---

## 4. Cute Words & Jokes
Memakai kata-kata lucu, slang, atau lelucon yang tidak profesional dan tidak menjelaskan fungsi kode.
* **Contoh Buruk:**
  * `class MyLovelyCar`
  * `public void wosshhSpeedUp()`
  * `public void doarrr()`

---

## 5. Punning
Menggunakan **satu nama yang sama** untuk **dua konsep yang berbeda** (kebalikan dari *One Word per Concept*).
* **Contoh Buruk:**
  * `MathOperation.add(int number1, int number2)` $\rightarrow$ operasi penjumlahan aritmatika.
  * `Transaction.add(Product product)` $\rightarrow$ operasi memasukkan elemen ke `List`.
  *(Jika konsepnya berbeda, gunakan nama berbeda misalnya `append` / `insert` vs `add`).*

---

## 6. Gratuitous Context
Penamaan yang membingungkan karena menempelkan konteks yang tidak perlu atau terlalu umum/ambigu di luar konteks aslinya.
* **Contoh pada Slide:**
  * `class Account` dengan `Asset extends Account`, `Equity extends Account`, `Expense extends Account`, `Income extends Account`, `Liability extends Account` — tanpa konteks yang jelas, pembaca mengira `Account` adalah akun pengguna, padahal konteksnya adalah *Account* dalam ilmu Akuntansi.
