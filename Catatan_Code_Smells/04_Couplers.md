# Code Smell: Couplers

Ringkasan lengkap 4 faktor **Couplers** berdasarkan materi `12 - Code Smell_ Couplers.pdf`, beserta studi kasus nyata dari [`Couplers/Latihan_Couplers_Java/src`](../Couplers/Latihan_Couplers_Java/src) (sebelum *refactoring*) dan [`Couplers/src`](../Couplers/src) (sesudah *refactoring*).

---

## 1. Feature Envy

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika sebuah *method* di suatu *class* **lebih banyak mengakses data milik *class* lain** daripada menggunakan atribut *class*-nya sendiri.
* **Syarat Detail MASUK:** Sebuah *method* berulang kali memanggil *getter* milik *class* lain untuk melakukan kalkulasi atau validasi yang sebenarnya urusan *class* pemilik data tersebut.
* **Syarat Detail TIDAK MASUK:** *Method* memanggil *method* layanan milik *class* lain sebagai koordinasi alur kerja dengan memakai atribut *class*-nya sendiri tanpa menghitung ulang data internal *class* lain.
* **Resep Refactoring Utama:** **Move Method** (atau **Extract Method + Move Method**).

### B. Contoh Kode Java yang MASUK (`Couplers/Latihan_Couplers_Java/src/CheckInService.java`)
```java
boolean checkIn(String bookingId, LocalTime arrival) {
    RoomBooking booking = bookings.find(bookingId);
    if (booking.checkedIn) {
        System.out.println(bookingId + " sudah check-in.");
        return false;
    }
    if (arrival.isBefore(booking.startsAt()) || !arrival.isBefore(booking.endsAt())) {
        System.out.println(bookingId + " di luar jadwal.");
        return false;
    }

    int fee = calculateFee(booking);
    booking.checkedInAt = arrival;
    booking.checkedIn = true;
    printer.print(booking, fee);
    notifier.send(booking);
    return true;
}

private int calculateFee(RoomBooking booking) {
    long minutes = ChronoUnit.MINUTES.between(booking.startsAt(), booking.endsAt());
    long billedHours = (minutes + 59) / 60;
    return Math.toIntExact(billedHours * booking.room().hourlyRate());
}
```
* **Analisis Pelanggaran:** `calculateFee(RoomBooking)` dan pengecekan jadwal di `CheckInService` sama sekali tidak memakai field `CheckInService`, melainkan terus-menerus mengambil data milik `RoomBooking`.

### C. Kode Pembenarannya (`Couplers/src`)
```java
// Di RoomBooking.java (Move Method ke pemilik data)
boolean isWithinSchedule(LocalTime arrival) {
    return !arrival.isBefore(startsAt) && arrival.isBefore(endsAt);
}

int calculateFee() {
    long minutes = ChronoUnit.MINUTES.between(startsAt, endsAt);
    long billedHours = (minutes + 59) / 60;
    return Math.toIntExact(billedHours * room().hourlyRate());
}

// Di CheckInService.java
if (!booking.isWithinSchedule(arrival)) {
    System.out.println(bookingId + " di luar jadwal.");
    return false;
}

int fee = booking.calculateFee();
```
* **Penjelasan Perubahan:** `isWithinSchedule` dan `calculateFee` dipindahkan ke `RoomBooking.java` melalui **Move Method**, sehingga `CheckInService.java` cukup memanggil method milik `booking`.

### D. Contoh Kode Java yang TIDAK MASUK (`Couplers/src/CheckInService.java`)
```java
boolean checkIn(String bookingId, LocalTime arrival) {
    RoomBooking booking = bookings.find(bookingId);
    if (booking.isCheckedIn()) {
        System.out.println(bookingId + " sudah check-in.");
        return false;
    }
    if (!booking.isWithinSchedule(arrival)) {
        System.out.println(bookingId + " di luar jadwal.");
        return false;
    }

    int fee = booking.calculateFee();
    booking.markCheckedIn(arrival);
    printer.print(booking, fee);
    notifier.send(booking);
    return true;
}
```
* **Analisis Kenapa Aman:** `checkIn` bekerja menggunakan atribut miliknya sendiri (`bookings`, `printer`, `notifier`) untuk mengoordinasikan alur check-in tanpa menghitung ulang data internal `RoomBooking`.

---

## 2. Inappropriate Intimacy

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika **satu *class* mengakses atau mengubah langsung *field* internal milik *class* lain**, sehingga melanggar **Encapsulation** dan **Information Hiding**.
* **Syarat Detail MASUK:** *Class* luar membaca atau mengubah langsung atribut non-`private` milik *class* lain.
* **Syarat Detail TIDAK MASUK:** Seluruh *field* dijaga `private` dan interaksi dilakukan melalui *method* resmi milik *class* tersebut.
* **Resep Refactoring Utama:** **Encapsulate Field** (`private`) + **Move Method** / **Hide Delegate**.

### B. Contoh Kode Java yang MASUK (`Couplers/Latihan_Couplers_Java/src`)
```java
// Di RoomBooking.java (tidak private)
boolean checkedIn;
LocalTime checkedInAt;

// Di CheckInService.java (membaca & mengubah field internal langsung)
if (booking.checkedIn) {
    System.out.println(bookingId + " sudah check-in.");
    return false;
}
booking.checkedInAt = arrival;
booking.checkedIn = true;

// Di AccessPassPrinter.java (membaca field internal langsung)
System.out.printf("Akses %s | ruang %s | masuk %s | Rp%d%n",
        booking.id(), booking.room().code(), booking.checkedInAt, fee);
```
* **Analisis Pelanggaran:** `CheckInService` dan `AccessPassPrinter` menerobos batas enkapsulasi `RoomBooking` dengan membaca dan memodifikasi langsung field `checkedIn` dan `checkedInAt`.

### C. Kode Pembenarannya (`Couplers/src`)
```java
// Di RoomBooking.java
private boolean checkedIn;
private LocalTime checkedInAt;

boolean isCheckedIn() { return checkedIn; }
LocalTime checkedInAt() { return checkedInAt; }
void markCheckedIn(LocalTime arrival) {
    this.checkedInAt = arrival;
    this.checkedIn = true;
}

// Di CheckInService.java
if (booking.isCheckedIn()) {
    System.out.println(bookingId + " sudah check-in.");
    return false;
}
booking.markCheckedIn(arrival);

// Di AccessPassPrinter.java
System.out.printf("Akses %s | ruang %s | masuk %s | Rp%d%n",
        booking.id(), booking.roomCode(), booking.checkedInAt(), fee);
```
* **Penjelasan Perubahan:** Field `checkedIn` dan `checkedInAt` dijadikan `private`, lalu dibungkus dengan method `isCheckedIn()`, `checkedInAt()`, dan `markCheckedIn(...)`.

### D. Contoh Kode Java yang TIDAK MASUK (`Couplers/src/NotificationLog.java`)
```java
public final class NotificationLog {
    private final List<String> messages = new ArrayList<>();

    void record(String message) { messages.add(message); }
    List<String> messages() { return List.copyOf(messages); }
}
```
* **Analisis Kenapa Aman:** Field `messages` dijaga `private final` dan `messages()` mengembalikan `List.copyOf(messages)`, sehingga tidak ada *class* luar yang bisa mengutak-atik isi internalnya.

---

## 3. Message Chain

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Rangkaian pemanggilan berantai seperti `a.getB().getC().getD()` yang melanggar **Law of Demeter**.
* **Batasan di Slide:** Maksimal jumlah rantai (*chain*) yang diperbolehkan adalah **2**; jika melewati 2 tingkat (3 rantai atau lebih), maka masuk *Message Chain*.
* **Resep Refactoring Utama:** **Hide Delegate** (atau **Extract Method + Move Method**).

### B. Contoh Kode Java yang MASUK (`Couplers/Latihan_Couplers_Java/src/CheckInNotifier.java`)
```java
// Di Member.java (belum punya method delegasi email())
public record Member(String name, Contact contact) {}

// Di RoomBooking.java (belum punya memberEmail() dan roomCode())
String id() { return id; }
Member member() { return member; }
MeetingRoom room() { return room; }

// Di CheckInNotifier.java (3 rantai: booking -> member -> contact -> email)
void send(RoomBooking booking) {
    String recipient = booking.member().contact().email();
    log.record("Email ke " + recipient + " | Check-in " + booking.id());
}

// Di AccessPassPrinter.java (2 rantai: booking -> room -> code)
void print(RoomBooking booking, int fee) {
    System.out.printf("Akses %s | ruang %s | masuk %s | Rp%d%n",
            booking.id(), booking.room().code(), booking.checkedInAt, fee);
}
```
* **Analisis Pelanggaran:** `CheckInNotifier` melakukan navigasi berantai **3 tingkat** (`booking` $\rightarrow$ `member()` $\rightarrow$ `contact()` $\rightarrow$ `email()`), melebihi batas maksimal 2 rantai.

### C. Kode Pembenarannya (`Couplers/src`)
```java
// Di Member.java
public record Member(String name, Contact contact) {
    String email() {
        return contact.email();
    }
}

// Di RoomBooking.java
String memberEmail() {
    return member.email();
}

String roomCode() {
    return room.code();
}

// Di CheckInNotifier.java
void send(RoomBooking booking) {
    String recipient = booking.memberEmail();
    log.record("Email ke " + recipient + " | Check-in " + booking.id());
}

// Di AccessPassPrinter.java
void print(RoomBooking booking, int fee) {
    System.out.printf("Akses %s | ruang %s | masuk %s | Rp%d%n",
            booking.id(), booking.roomCode(), booking.checkedInAt(), fee);
}
```
* **Penjelasan Perubahan:** Menggunakan **Hide Delegate**, `Member` dan `RoomBooking` menyediakan method delegasi `email()`, `memberEmail()`, dan `roomCode()`, sehingga `CheckInNotifier` cukup memanggil `booking.memberEmail()`.

### D. Contoh Kode Java yang TIDAK MASUK (`Couplers/src/RoomBooking.java`)
```java
int calculateFee() {
    long minutes = ChronoUnit.MINUTES.between(startsAt, endsAt);
    long billedHours = (minutes + 59) / 60;
    return Math.toIntExact(billedHours * room().hourlyRate());
}
```
* **Analisis Kenapa Aman:** Pemanggilan `room().hourlyRate()` hanya terdiri dari **1–2 tingkat** langsung ke objek komponen miliknya sendiri (`room`), memenuhi batas maksimal 2 *chain* pada slide.

---

## 4. Middle Man

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika sebuah *class* hampir seluruh *method*-nya tidak memiliki logika bisnis sendiri, melainkan **hanya meneruskan panggilan ke *class* lain**.
* **Syarat Detail MASUK:** Mayoritas ($> 50\%$) *method* pada sebuah *class* hanya berisi satu baris delegasi langsung ke objek lain tanpa validasi atau aturan tambahan.
* **Syarat Detail TIDAK MASUK:** *Class* koordinator atau *proxy* yang menggabungkan beberapa sub-proses dan memiliki logika/validasi bisnisnya sendiri.
* **Resep Refactoring Utama:** **Remove Middle Man** (atau **Inline Method** / **Replace Delegation with Inheritance**).

### B. Contoh Kode Java yang MASUK (`Couplers/Latihan_Couplers_Java/src/BookingLookup.java`)
```java
// BookingLookup.java
public final class BookingLookup {
    private final BookingRepository repository;

    BookingLookup(BookingRepository repository) {
        this.repository = repository;
    }

    RoomBooking find(String bookingId) {
        return repository.find(bookingId);
    }
}

// CheckInService.java (bergantung pada BookingLookup)
private final BookingLookup bookings;

CheckInService(BookingLookup bookings, AccessPassPrinter printer,
               CheckInNotifier notifier) {
    this.bookings = bookings;
    this.printer = printer;
    this.notifier = notifier;
}

// Main.java (membungkus repository dengan BookingLookup)
CheckInService service = new CheckInService(new BookingLookup(repository),
        new AccessPassPrinter(), new CheckInNotifier(log));
```
* **Analisis Pelanggaran:** 100% isi `BookingLookup` hanyalah satu method `find(bookingId)` yang meneruskan panggilan langsung ke `BookingRepository` tanpa nilai tambah apa pun.

### C. Kode Pembenarannya (`Couplers/src`)
```java
// BookingLookup.java dihapus, lalu CheckInService langsung memakai BookingRepository:
public final class CheckInService {
    private final BookingRepository bookings;
    private final AccessPassPrinter printer;
    private final CheckInNotifier notifier;

    CheckInService(BookingRepository bookings, AccessPassPrinter printer,
                   CheckInNotifier notifier) {
        this.bookings = bookings;
        this.printer = printer;
        this.notifier = notifier;
    }
    boolean checkIn(String bookingId, LocalTime arrival) {
        RoomBooking booking = bookings.find(bookingId);
        if (booking.isCheckedIn()) {
            System.out.println(bookingId + " sudah check-in.");
            return false;
        }
        if (!booking.isWithinSchedule(arrival)) {
            System.out.println(bookingId + " di luar jadwal.");
            return false;
        }

        int fee = booking.calculateFee();
        booking.markCheckedIn(arrival);
        printer.print(booking, fee);
        notifier.send(booking);
        return true;
    }
}

// Di Main.java
CheckInService service = new CheckInService(repository,
        new AccessPassPrinter(), new CheckInNotifier(log));
```
* **Penjelasan Perubahan:** Melalui **Remove Middle Man**, `BookingLookup.java` dihapus dan `CheckInService` serta `Main` langsung terhubung ke `BookingRepository`.

### D. Contoh Kode Java yang TIDAK MASUK (`Couplers/src/CheckInService.java`)
```java
boolean checkIn(String bookingId, LocalTime arrival) {
    RoomBooking booking = bookings.find(bookingId);
    if (booking.isCheckedIn()) {
        System.out.println(bookingId + " sudah check-in.");
        return false;
    }
    if (!booking.isWithinSchedule(arrival)) {
        System.out.println(bookingId + " di luar jadwal.");
        return false;
    }

    int fee = booking.calculateFee();
    booking.markCheckedIn(arrival);
    printer.print(booking, fee);
    notifier.send(booking);
    return true;
}
```
* **Analisis Kenapa Aman:** Meskipun `CheckInService` mendelegasikan pencarian, pencetakan, dan notifikasi ke `bookings`, `printer`, dan `notifier`, ia **bukan Middle Man** karena mengatur alur bisnis lengkap.

---

## UML Hasil Refactoring (`Couplers/src`)

Diagram berikut memodelkan seluruh **10 class/record** hasil refactoring pada folder [`Couplers/src`](../Couplers/src) beserta ketergantungannya.

```mermaid
classDiagram
    class Contact {
        <<record>>
        +String email
    }

    class Member {
        <<record>>
        +String name
        +Contact contact
        ~email() String
    }

    class MeetingRoom {
        <<record>>
        +String code
        +int hourlyRate
    }

    class NotificationLog {
        -List~String~ messages
        ~record(String message) void
        ~messages() List~String~
    }

    class RoomBooking {
        -String id
        -Member member
        -MeetingRoom room
        -LocalTime startsAt
        -LocalTime endsAt
        -boolean checkedIn
        -LocalTime checkedInAt
        ~RoomBooking(String id, Member member, MeetingRoom room, LocalTime startsAt, LocalTime endsAt)
        ~id() String
        ~member() Member
        ~room() MeetingRoom
        ~startsAt() LocalTime
        ~endsAt() LocalTime
        ~isWithinSchedule(LocalTime arrival) boolean
        ~calculateFee() int
        ~isCheckedIn() boolean
        ~checkedInAt() LocalTime
        ~memberEmail() String
        ~roomCode() String
        ~markCheckedIn(LocalTime arrival) void
    }

    class BookingRepository {
        -Map~String, RoomBooking~ bookings
        ~save(RoomBooking booking) void
        ~find(String bookingId) RoomBooking
    }

    class AccessPassPrinter {
        ~print(RoomBooking booking, int fee) void
    }

    class CheckInNotifier {
        -NotificationLog log
        ~CheckInNotifier(NotificationLog log)
        ~send(RoomBooking booking) void
    }

    class CheckInService {
        -BookingRepository bookings
        -AccessPassPrinter printer
        -CheckInNotifier notifier
        ~CheckInService(BookingRepository bookings, AccessPassPrinter printer, CheckInNotifier notifier)
        ~checkIn(String bookingId, LocalTime arrival) boolean
    }

    class Main {
        +main(String[] args)$ void
    }

    Member *-- Contact
    RoomBooking o-- Member
    RoomBooking o-- MeetingRoom
    BookingRepository o-- RoomBooking
    AccessPassPrinter ..> RoomBooking
    CheckInNotifier o-- NotificationLog
    CheckInNotifier ..> RoomBooking
    CheckInService o-- BookingRepository
    CheckInService o-- AccessPassPrinter
    CheckInService o-- CheckInNotifier
    CheckInService ..> RoomBooking
    Main ..> BookingRepository
    Main ..> Member
    Main ..> Contact
    Main ..> MeetingRoom
    Main ..> RoomBooking
    Main ..> NotificationLog
    Main ..> CheckInService
    Main ..> AccessPassPrinter
    Main ..> CheckInNotifier
```

### Penjelasan Relasi Antarkelas (`Couplers/src`)

| Class | Berhubungan dengan | Jenis Relasi | Karena bagian kode |
|---|---|---|---|
| `Member` | `Contact` | Komposisi (`*--`) | Komponen record `Member(String name, Contact contact)` menyimpan `Contact` dan method `email()` memanggil `contact.email()`. |
| `RoomBooking` | `Member` | Agregasi (`o--`) | Field `private final Member member;` dipakai oleh `memberEmail()` lewat delegasi `member.email()`. |
| `RoomBooking` | `MeetingRoom` | Agregasi (`o--`) | Field `private final MeetingRoom room;` dipakai oleh `roomCode()` (`room.code()`) dan `calculateFee()` (`room().hourlyRate()`). |
| `BookingRepository` | `RoomBooking` | Agregasi (`o--`) | Field `private final Map<String, RoomBooking> bookings` menyimpan `RoomBooking` pada `save` dan mencarinya di `find`. |
| `AccessPassPrinter` | `RoomBooking` | Dependensi (`..>`) | Method `print(RoomBooking booking, int fee)` membaca `booking.id()`, `booking.roomCode()`, dan `booking.checkedInAt()`. |
| `CheckInNotifier` | `NotificationLog` | Agregasi (`o--`) | Field `private final NotificationLog log;` dipanggil di `send` melalui `log.record(...)`. |
| `CheckInNotifier` | `RoomBooking` | Dependensi (`..>`) | Method `send(RoomBooking booking)` memanggil `booking.memberEmail()` dan `booking.id()`. |
| `CheckInService` | `BookingRepository` | Agregasi (`o--`) | Field `private final BookingRepository bookings;` dipakai di `checkIn` melalui `bookings.find(bookingId)`. |
| `CheckInService` | `AccessPassPrinter` | Agregasi (`o--`) | Field `private final AccessPassPrinter printer;` dipakai di `checkIn` melalui `printer.print(booking, fee)`. |
| `CheckInService` | `CheckInNotifier` | Agregasi (`o--`) | Field `private final CheckInNotifier notifier;` dipakai di `checkIn` melalui `notifier.send(booking)`. |
| `CheckInService` | `RoomBooking` | Dependensi (`..>`) | `checkIn` berinteraksi resmi lewat `booking.isCheckedIn()`, `isWithinSchedule(arrival)`, `calculateFee()`, dan `markCheckedIn(arrival)`. |
| `Main` | `BookingRepository` | Dependensi (`..>`) | `main` membuat `new BookingRepository()` dan memanggil `repository.save(booking)`. |
| `Main` | `Member` | Dependensi (`..>`) | `main` membuat `new Member("Raka", ...)` untuk diserahkan ke `RoomBooking`. |
| `Main` | `Contact` | Dependensi (`..>`) | `main` membuat `new Contact("raka@example.com")` sebagai komponen `Member`. |
| `Main` | `MeetingRoom` | Dependensi (`..>`) | `main` membuat `new MeetingRoom("R-2", 50_000)` untuk `RoomBooking`. |
| `Main` | `RoomBooking` | Dependensi (`..>`) | `main` membuat `new RoomBooking("BK-101", member, room, ...)` dan menyimpannya ke repository. |
| `Main` | `NotificationLog` | Dependensi (`..>`) | `main` membuat `new NotificationLog()` dan membaca `log.messages()`. |
| `Main` | `CheckInService` | Dependensi (`..>`) | `main` membuat `new CheckInService(...)` dan memanggil `service.checkIn(...)` tiga kali. |
| `Main` | `AccessPassPrinter` | Dependensi (`..>`) | `main` menginstansiasi `new AccessPassPrinter()` sebagai argumen `CheckInService`. |
| `Main` | `CheckInNotifier` | Dependensi (`..>`) | `main` menginstansiasi `new CheckInNotifier(log)` sebagai argumen `CheckInService`. |

---

## Lampiran: Alur Pemanggilan Lengkap (`Main` & File Pendukung)

### 1. File Pendukung (`Contact`, `MeetingRoom`, `BookingRepository`)
```java
// Contact.java
public record Contact(String email) {}

// MeetingRoom.java
public record MeetingRoom(String code, int hourlyRate) {}

// BookingRepository.java
import java.util.HashMap;
import java.util.Map;

public final class BookingRepository {
    private final Map<String, RoomBooking> bookings = new HashMap<>();

    void save(RoomBooking booking) {
        bookings.put(booking.id(), booking);
    }

    RoomBooking find(String bookingId) {
        RoomBooking booking = bookings.get(bookingId);
        if (booking == null) {
            throw new IllegalArgumentException("Reservasi tidak ditemukan.");
        }
        return booking;
    }
}
```

### 2. `Main.java` Sebelum Refactoring (`Couplers/Latihan_Couplers_Java/src/Main.java`)
```java
import java.time.LocalTime;

public final class Main {
    public static void main(String[] args) {
        BookingRepository repository = new BookingRepository();
        Member member = new Member("Raka", new Contact("raka@example.com"));
        MeetingRoom room = new MeetingRoom("R-2", 50_000);
        RoomBooking booking = new RoomBooking("BK-101", member, room,
                LocalTime.of(9, 0), LocalTime.of(10, 30));
        repository.save(booking);

        NotificationLog log = new NotificationLog();
        CheckInService service = new CheckInService(new BookingLookup(repository),
                new AccessPassPrinter(), new CheckInNotifier(log));

        service.checkIn("BK-101", LocalTime.of(8, 50));
        service.checkIn("BK-101", LocalTime.of(9, 5));
        service.checkIn("BK-101", LocalTime.of(9, 10));
        log.messages().forEach(System.out::println);
        System.out.println("Total notifikasi: " + log.messages().size());
    }
}
```

### 3. `Main.java` Sesudah Refactoring (`Couplers/src/Main.java`)
```java
import java.time.LocalTime;

public final class Main {
    public static void main(String[] args) {
        BookingRepository repository = new BookingRepository();
        Member member = new Member("Raka", new Contact("raka@example.com"));
        MeetingRoom room = new MeetingRoom("R-2", 50_000);
        RoomBooking booking = new RoomBooking("BK-101", member, room,
                LocalTime.of(9, 0), LocalTime.of(10, 30));
        repository.save(booking);

        NotificationLog log = new NotificationLog();
        CheckInService service = new CheckInService(repository,
                new AccessPassPrinter(), new CheckInNotifier(log));

        service.checkIn("BK-101", LocalTime.of(8, 50));
        service.checkIn("BK-101", LocalTime.of(9, 5));
        service.checkIn("BK-101", LocalTime.of(9, 10));
        log.messages().forEach(System.out::println);
        System.out.println("Total notifikasi: " + log.messages().size());
    }
}
```
