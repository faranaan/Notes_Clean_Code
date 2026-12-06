# Clean Code: Good Comment

Ringkasan materi **Good Comment** — komentar yang dibuat dengan niat dan cara yang tepat untuk membantu programmer lain memahami kode secara lebih mudah.

---

## 1. Pengertian

* **Comments:** Penjelasan atau anotasi yang dapat dibaca oleh programmer dalam *source code* (diabaikan oleh compiler dan interpreter).
* **Good Comments:** Pembuatan komentar untuk niatan maupun cara yang tepat sehingga mendukung keterbacaan kode.

---

## 2. Empat Jenis Good Comments

### 1. Why / Reasoning
Menjelaskan **alasan** di balik keputusan teknis atau optimasi tertentu (bukan menjelaskan apa yang dilakukan sintaks).
* **Contoh pada Slide (`OptimizedPrimeGenerator`):**
  ```java
  // Pengecekan cukup sampai nilai sqrt(i)
  // Alasan dapat dibaca di http://bit.ly/optimized-prime-sqrt-reasoning
  ```

### 2. Complex Algorithm Explanation
Memberi penjelasan ringkas pada langkah-langkah algoritma atau rumus matematika yang kompleks agar mudah diikuti.
* **Contoh pada Slide (`DTWDistance` — *Dynamic Time Warping*):**
  ```text
  DTW[i, j] := cost + minimum(DTW[i-1, j  ],   // insertion
                              DTW[i  , j-1],   // deletion
                              DTW[i-1, j-1])   // match
  ```

### 3. Legal Comments
Informasi hak cipta (*copyright*), lisensi, dan informasi hukum di bagian atas file *source code*.
* **Contoh pada Slide:**
  ```java
  /**
   * Copyright (C) 2019 by Rasyid Institute. All rights reserved.
   * Released under the terms of the GNU General Public License version 2 or later.
   * @author Maulidan Bagus A Rasyid
   */
  ```

### 4. Warning of Consequences
Peringatan mengenai dampak atau risiko serius jika fungsi tertentu dipanggil atau diubah (misalnya kompleksitas waktu yang buruk atau potensi *crash*).
* **Contoh pada Slide:**
  ```java
  /**
   * Warning: This function's algorithm is bad in execution time!
   * Possibly causing app crash when index reach 100.
   */
  public int getFibonacci(int index) { ... }
  ```
