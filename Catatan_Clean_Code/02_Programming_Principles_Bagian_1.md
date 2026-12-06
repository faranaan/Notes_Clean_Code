# Programming Principles untuk Code Smells & Refactoring — Bagian 1

Ringkasan 5 prinsip dasar pemrograman berorientasi objek (**DRY**, **KISS**, **YAGNI**, **SRP**, dan **OCP**).

---

## 1. DRY (*Don't Repeat Yourself*) Principle

* **Definisi:** Elemen dalam program yang mencapai **3 kali duplikasi** (*Rule of 3*) harus digantikan dengan **iterasi** (perulangan) maupun **abstraksi** (*method* / *class*).
* **Tujuan:** Menghindari penulisan ulang logika yang sama di banyak tempat agar perubahan cukup dilakukan di satu titik (*Single Source of Truth*).
* **Keterkaitan dengan Code Smell:** Melanggar DRY memicu *Duplicate Code* dan *Shotgun Surgery*.

---

## 2. KISS (*Keep It Simple, Stupid!*) Principle

* **Definisi:** Program harus dibuat **semudah mungkin untuk dipahami**.
* **Tujuan:** Menghindari kerumitan yang tidak perlu (*over-complication*) dalam alur logika, struktur *class*, maupun penamaan, sehingga kode mudah dibaca oleh programmer lain.
* **Keterkaitan dengan Code Smell:** Melanggar KISS memicu *Long Method*, *Large Class*, *Long Parameter List*, *Arrow Antipattern*, dan *High Cyclomatic Complexity*.

---

## 3. YAGNI (*You Are not Gonna Need It*) Principle

* **Definisi:** **Buang semua elemen yang tidak dibutuhkan** dalam program saat ini.
* **Tujuan:** Jangan membuat *class*, *method*, *interface*, parameter, atau fitur hanya berdasarkan spekulasi *"siapa tahu nanti dibutuhkan"* (*analysis paralysis*).
* **Keterkaitan dengan Code Smell:** Melanggar YAGNI memicu *Speculative Generality* dan *Dead Code*.

---

## 4. SRP (*Single Responsibility Principle*)

* **Definisi:** Setiap elemen dalam program (*class*, *module*, *method*) **harus fokus pada satu tujuan** (hanya punya satu alasan untuk berubah).
* **Analogi:** Hindari desain seperti *Swiss Army Knife* yang menumpuk terlalu banyak alat/fungsi berbeda dalam satu wadah.
* **Keterkaitan dengan Code Smell:** Melanggar SRP memicu *Large Class*, *Long Method*, dan *Divergent Change*.

---

## 5. OCP (*Open-Closed Principle*)

* **Definisi:** **Penambahan fitur harus melalui ekstensi, bukan modifikasi** (*open for extension, closed for modification*).
* **Tujuan:** Ketika ada kebutuhan/tipe baru, cukup tambahkan implementasi/ekstensi baru (misalnya lewat *interface* atau *subclass*) tanpa mengubah kode lama yang sudah stabil.
* **Keterkaitan dengan Code Smell:** Melanggar OCP memicu *Switch Statements* dan *Parallel Inheritance Hierarchies*.
