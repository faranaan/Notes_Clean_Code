# Clean Code: Letter Case / Capitalization Rules

Ringkasan aturan penulisan elemen kode (**Letter Case**) yang dibagi menjadi 2 aspek: **Word Splitter** (pemisah antar kata) dan **Capitalization** (besar-kecilnya huruf).

---

## 1. Word Splitter (Pemisah Antar Kata)

### A. Bumpy Case
Antar kata tidak dipisah karakter apa pun, melainkan dipisahkan oleh **kapitalisasi huruf pertama** tiap kata.
1. **`PascalCase`:** Huruf pertama pada **seluruh kata** dikapitalisasi.
   * **Penggunaan:** Nama *class*, *interface*, *package* / *method* (khusus bahasa C++, C#, dan variannya).
   * **Contoh:** `ItemManager`, `PlayerManager`, `Address`.
2. **`camelCase`:** Kapitalisasi hanya dilakukan pada **kata ke-2 dan seterusnya**.
   * **Penggunaan:** Nama variabel, *attribute*, *object*, dan *method* (khusus bahasa Java, JavaScript, dan variannya).
   * **Contoh:** `killedEnemy`, `highestScore`, `getFullAddress()`.

### B. Snake Case
Antar kata dipisahkan oleh karakter underscore (`_`).
1. **`SCREAMING_SNAKE`:** Seluruh kata menggunakan huruf kapital.
   * **Penggunaan:** Nama entitas query SQL, nama *constant*, dan variabel `final`.
   * **Contoh:** `MONDAY`, `TUESDAY`, `PLAYER`.
2. **`pothole_case`:** Seluruh kata menggunakan huruf kecil (*lowercase*).
   * **Penggunaan:** Nama *attribute* pada query SQL, nama variabel di Python, dan nama *package* pada varian Java.
   * **Contoh:** `player_score`, `number_of_member`, `id_player`.

### C. Hyphen Case
Antar kata dipisahkan oleh karakter hyphen (`-`).
1. **`TRAIN-CASE`:** Seluruh kata menggunakan huruf kapital (*UPPERCASE*).
   * **Contoh:** `LEARN-CLEAN-CODE`.
2. **`kebab-case`:** Seluruh kata menggunakan huruf kecil (*lowercase*).
   * **Penggunaan:** Umumnya digunakan untuk alamat URL.
   * **Contoh:** `object-oriented-programming`, `the-10-most-popular-programming-languages`.

### D. Space Case
Antar kata dipisahkan oleh karakter spasi (` `).
1. **`Title Case`:** Kapitalisasi pada huruf pertama seluruh kata.
   * **Penggunaan:** Judul karya ilmiah, nama orang, nama *brand*, dll.
2. **`Sentence case`:** Kapitalisasi hanya pada huruf pertama kata pertamanya saja.
   * **Penggunaan:** Menulis kalimat biasa.

---

## 2. Capitalization (Besar-Kecilnya Huruf)

1. **`UPPER CASE / ALL CAPS`:** Semua huruf kapital (`OBJECT`, `PROGRAMMING`). Dipakai pada `TRAIN-CASE` dan `SCREAMING_SNAKE`.
2. **`lower case`:** Semua huruf kecil (`name`, `score`, `speed`). Dipakai pada `kebab-case` dan `pothole_case`.
3. **`Alternating Case`:** Huruf tiap kata dikapitalisasi bergantian sesuai urutan ganjil-genap (`aKuLaGiNgAnGgUr`). Manfaat: latihan koding.
4. **`Mixed Case / Studly Caps`:** Huruf tiap kata diformat kapital dan non-kapital secara tidak beraturan (`SiaPAsiHYaNGbikiNGinIAN`).
