# Pengenalan Clean Code

Ringkasan materi **Clean Code: Pengenalan Clean Code** mencakup definisi, referensi utama, siklus TDD + Refactoring, kualitas perangkat lunak (McCall), serta dampaknya terhadap **Bus Factor**.

---

## 1. Apa Itu Clean Code?

> *"Yang berhak menilai **kualitas code** sebuah program adalah programmer lain yang membacanya."*

* **Dirty Code / Bad Smell Code:** Kode yang berantakan, sulit dibaca, dan rawan memunculkan bug baru saat diubah.
* **Clean Code:** Kode yang rapi, terstruktur, mudah dipahami oleh manusia, dan mudah dirawat, dicapai melalui proses **Refactoring**.

### Kutipan Referensi Utama
1. **Robert C. Martin (Uncle Bob) — *Clean Code*:**
   > *"Writing clean code is what you must do in order to call yourself a professional. There is no reasonable excuse for doing anything less than your best."*
2. **Martin Fowler — *Refactoring*:**
   > *"Any fool can write code that a computer can understand. Good programmers write code that humans can understand."*
3. **Joshua Kerievsky — *Refactoring to Patterns*.**

---

## 2. Refactoring dalam Siklus Development (TDD)

Dalam siklus **Test-Driven Development (TDD)**:
1. **RED:** Tulis *failing test* terlebih dahulu.
2. **GREEN:** Tulis kode secukupnya agar test lolos.
3. **REFACTOR:** Optimalkan dan bersihkan kode tanpa menambah fungsionalitas baru, dengan rasa percaya diri karena sudah dilindungi oleh *test*.

---

## 3. Contoh Bad Smells Code dalam Programming

1. **Penamaan tidak bermakna & tidak konsisten:**
   ```java
   public class Triangle {
       private double a;
       private double b;
       public Triangle(double a, double b) { this.a = a; this.b = b; }
       private double A() { return 0.5 * a * b; }
   }
   ```
2. **Penamaan class/variabel buruk, `switch` bertipe `String`, dan *Magic Number*:**
   ```java
   public class mathCalculatorrr {
       public double calculateArea(String id_shape, double factor1, double factor2) {
           double AREA = 0;
           switch(id_shape) {
               case "rectangle": AREA = factor1 * factor2; break;
               case "square":    AREA = factor1 * factor1; break;
               case "circle":    AREA = 3.14 * factor1 * factor1; break;
           }
           return AREA;
       }
   }
   ```

---

## 4. Koneksi Clean Code dengan Bidang Lain & McCall Software Quality

Clean Code terhubung langsung dengan:
* **Object-Oriented Programming (OOP)**
* **Agile Methodology** (*Individuals and interactions over process and tools*, *Working software over comprehensive documentation*, *Customer collaboration over contract negotiation*, *Responding to change over following a plan*)
* **Project Management**
* **Software Quality Assurance (SQA)**

### Faktor Kualitas McCall untuk Evolusi Software
* **Product Operation:** *Correctness*, *Reliability*, *Usability*, *Integrity*, *Efficiency*.
* **Product Revision (dampak utama Clean Code):** *Maintainability*, *Flexibility*, *Testability*.
* **Product Transition:** *Portability*, *Reusability*, *Interoperability*.

---

## 5. Bus Factor

> *"Bila ada developer dalam tim yang tertabrak bus, mampukah tim tetap men-deliver produk secara on time?"*

* **Definisi:** Ukuran risiko proyek berdasarkan jumlah developer yang mampu (*capable*) mengerjakan tiap *task*:
  $$\text{Bus Factor (task)} = \text{jumlah orang yang mampu mengerjakan task}$$
* **Pengaruh Bad Smell Code:** Ketika *Main Programmer* berhalangan (*Bus Incident*), *Backup Programmer* kesulitan memahami kode (*404 / error / stres*), sehingga *Bus Factor* rendah dan risiko proyek tinggi.
* **Pengaruh Clean Code:** *Backup Programmer* dapat langsung membaca dan melanjutkan pekerjaan dengan cepat karena kode bersih dan jelas.

---

## 6. Peta Besar (Mind Map Clean Code)
1. **Part 1/3 — Clean Code:** *Naming* (*Good* vs *Bad*), *Letter Case* (*Word Splitter* & *Capitalization*), *Comment* (*Good* vs *Bad*).
2. **Part 2/3 — Code Smells:** *Bloaters*, *Object-Orientation Abusers*, *Change Preventers*, *Dispensables*, *Couplers*, *Other Code Smells* (*High Cyclomatic Complexity*, *Magic Number*, *Arrow Antipattern*).
3. **Part 3/3 — Refactoring:** *Composing Method*, *Moving Features Between Objects*, *Organizing Data*, *Simplifying Conditional Expressions*, *Simplifying Method Calls*, *Dealing with Generalization*, *Other Refactoring*.
