# Programming Principles untuk Code Smells & Refactoring — Bagian 2

Ringkasan **DIKW Pyramid** serta 4 prinsip lanjutan: **Design by Contract (DbC)**, **Liskov Substitution Principle (LSP)**, **Common Closure Principle (CCP)**, dan **Law of Demeter (LoD)**.

---

## 1. DIKW Pyramid

Hierarki pemahaman dalam rekayasa perangkat lunak dari bawah ke atas:
1. **Data** $\rightarrow$ *Experiences*
2. **Information** $\rightarrow$ *Case Studies*
3. **Knowledge** $\rightarrow$ *Theories*
4. **Wisdom** $\rightarrow$ *Principles*

---

## 2. Design by Contract (DbC)

* **Definisi:** Desain sebuah *class*/modul harus mengasumsikan *client programmer* dapat menggunakannya **tanpa harus mengetahui detail internal** modul tersebut.
* **Konsep Inti:**
  * *"Keep calm and don't trust user input"* / *Defensive Programming*: fungsi $f : X \rightarrow Y$ harus memiliki kontrak input yang jelas dan validasi yang aman.
  * **Pelanggaran Umum:**
    * *Method* tanpa validasi kontrak input (misal `MathCalculator.squareRoot(double)` untuk bilangan negatif, atau `divide(dividend, divisor)` ketika `divisor == 0`).
    * *Method* kosong atau menerima `String` bebas tanpa batasan kontrak tipe (misal `ShapeCalculator2DNoob.calculateArea("PENS")` padahal hanya mendukung `RECTANGLE`, `SQUARE`, `TRIANGLE`).

---

## 3. LSP (*Liskov Substitution Principle*)

* **Definisi:** Tiap *subclass* menurunkan setiap elemen *base class*-nya dan **tidak boleh mengganti definisi dasar** dari elemen tersebut.
  > *"If it looks like a duck, quacks like a duck, but needs batteries — you probably have the wrong abstraction."*
* **Contoh Pelanggaran:**
  * Pewarisan yang dipaksakan (seperti `Square extends Rectangle` atau `CarBell extends Bell` / `HouseBell extends Bell` yang mengubah perilaku dasar induknya, atau *subclass* yang menolak method induk).
  * Gunakan kontrak *interface* (misal `IQuadrilateral`) atau hierarki yang benar-benar memenuhi relasi *is-a* secara perilaku.

---

## 4. CCP (*Common Closure Principle*)

* **Definisi & Aturan:**
  1. *Class-class* yang serumpun wajib dimasukkan ke dalam **satu *package*** dan selalu bersama.
  2. Perubahan pada *package* **hanya boleh berpengaruh pada *class-class* dalam *package* tersebut**.
* **Tujuan:** Melokalisasi dampak perubahan agar tidak menyebar lintas *package*.

---

## 5. LoD (*Law of Demeter*)

* **Definisi:** Sebuah *class* **hanya boleh mengakses *class* lain yang berelasi secara langsung** dengan dirinya (jangan menembus `A -> B -> C`).
* **Aturan Formal LoD:** Sebuah fungsi `f` di dalam object `o` **hanya boleh mengakses**:
  1. `o` itu sendiri (`this`).
  2. Parameter dari `f`.
  3. Setiap objek / variabel yang diciptakan di dalam `f`.
  4. Atribut (*field*) dari *class*-nya objek `o`.
* **Contoh pada Slide:**
  ```java
  public class O {
      private int a;
      private int b;

      private void f(int c, int d) {
          b = c + d;       // boleh (atribut o & parameter f)
          int e = this.a;  // boleh (variabel lokal di f & atribut o)
          e = c - d;       // boleh (variabel lokal & parameter)
          e += Math.PI;    // melanggar LoD (mengakses kelas luar Math yang tidak berelasi langsung)
      }
  }
  ```
* **Keterkaitan dengan Code Smell:** Melanggar LoD memicu *Message Chain*.
