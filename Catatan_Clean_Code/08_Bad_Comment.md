# Clean Code: Bad Comment

Ringkasan 9 jenis **Bad Comment** — komentar yang dibuat dengan niat atau cara yang tidak tepat sehingga justru memperburuk kualitas dan keterbacaan kode.

---

## 1. Mumbling
Komentar asal tulis yang tidak memberi informasi baru dan hanya mengulang hal yang sudah jelas di kode.
* **Contoh Buruk:**
  ```java
  } catch (Exception e) {
      //if error happened
  }

  } else { //if score < 10
  ```

## 2. Mandated Comment
Komentar wajib (misalnya Javadoc yang dipaksakan) yang hanya mengulang nama parameter/method tanpa nilai tambah.
* **Contoh Buruk:**
  ```java
  /**
   * @param username The username of user
   * @param email The email of username
   * @param password The password of user
   */
  public void addUser(String username, String email, String password) { }
  ```

## 3. Journal Comment
Catatan riwayat perubahan bertanggal di atas *class* (pekerjaan ini seharusnya ditangani oleh Version Control seperti **Git**).
* **Contoh Buruk:**
  ```java
  /**
   * 01-11-2019: Define class name
   * 03-11-2019: Define methods abstraction
   ...
   */
  ```

## 4. Scary Noise
Komentar berulang pada setiap atribut/method yang sudah jelas dari namanya sendiri.
* **Contoh Buruk:**
  ```java
  /* The score of player */
  private int score = 0;
  /* The username of player */
  private String username = "";
  ```

## 5. Position Markers
Garis pemisah panjang yang hanya memenuhi layar.
* **Contoh Buruk:**
  ```java
  ////////////////////////////////////////////////////////////////////
  public void addUser(...) { }
  ////////////////////////////////////////////////////////////////////
  ```

## 6. Closing Brace Comments
Komentar penanda kurung tutup (`} //end of if`, `} //end of while`) — pertanda *method* terlalu panjang/bersarang dan perlu dipecah (*Extract Method*).

## 7. Commented-Out Code
Kode lama yang dinonaktifkan dengan `//` dan dibiarkan menumpuk; sebaiknya langsung dihapus karena riwayatnya tersimpan di Git.
* **Contoh Buruk:**
  ```java
  //System.out.println(myNumbers[0]);
  //System.out.println(myNumbers[1]);
  ```

## 8. Attribution & Bylines
Komentar penanda siapa yang menambahkan baris/method (`//Added by Aisha`, `/*Added by Liana*/`) — cukup gunakan `git blame`.

## 9. Unobvious Connection
Komentar yang panjang atau hubungannya dengan baris kode di bawahnya tidak langsung jelas atau malah membingungkan pembaca.
