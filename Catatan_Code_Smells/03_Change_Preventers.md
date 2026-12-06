# Code Smell: Change Preventers

Ringkasan lengkap 3 faktor **Change Preventers** berdasarkan materi `11 - Code Smell - Change Preventers.pdf`, beserta studi kasus nyata dari [`Change_Preventers/Latihan_Change_Preventers_Java/src`](../Change_Preventers/Latihan_Change_Preventers_Java/src) (sebelum *refactoring*) dan [`Change_Preventers/src`](../Change_Preventers/src) (sesudah *refactoring*).

---

## 1. Divergent Change

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika **satu *class* harus sering dimodifikasi untuk berbagai alasan yang tidak saling berkaitan**.
* **Perbedaan Kunci dengan Shotgun Surgery:** *Divergent Change* adalah **1 *class* $\rightarrow$ banyak alasan perubahan**, sedangkan *Shotgun Surgery* adalah **1 perubahan kecil $\rightarrow$ banyak *class* ikut diubah**.
* **Syarat Detail MASUK:** Satu *class* menangani dua atau lebih tanggung jawab berbeda (melanggar *SRP*) sehingga perubahan di domain berbeda selalu memaksa mengedit *class* yang sama.
* **Syarat Detail TIDAK MASUK:** *Class* hanya berubah apabila **satu tanggung jawab spesifik** miliknya mengalami pembaruan aturan.
* **Resep Refactoring Utama:** **Extract Class** (atau **Extract Superclass / Subclass**).

### B. Contoh Kode Java yang MASUK (`Change_Preventers/Latihan_Change_Preventers_Java/src/RegistrationDesk.java`)
```java
public final class RegistrationDesk {
    private final PaymentLedger ledger;

    RegistrationDesk(PaymentLedger ledger) {
        this.ledger = ledger;
    }

    // Alasan ubah 1: Alur pendaftaran & validasi kelayakan peserta
    AdmissionPass register(Workshop workshop, Attendee attendee) {
        checkEligibility(attendee);
        int chargedFee = ledger.recordPayment(workshop, attendee);
        System.out.println("Pembayaran " + attendee.name() + " | Rp" + chargedFee);
        return workshop.issuePass(attendee);
    }

    private void checkEligibility(Attendee attendee) {
        if (attendee.age() < 16) {
            throw new IllegalArgumentException("Usia minimal 16 tahun.");
        }
    }

    // Alasan ubah 2: Penyusunan & pemformatan rekap laporan harian
    String buildDailyReport(LocalDate date) {
        String heading = formatReportHeading(date);
        return heading + "\n" + formatReportTotals();
    }

    private String formatReportHeading(LocalDate date) {
        String label = date.format(DateTimeFormatter.ofPattern("dd/MM/uuuu"));
        return "Rekap harian " + label;
    }

    private String formatReportTotals() {
        return "Jumlah pembayaran: " + ledger.count() + "\n"
                + "Total penerimaan: Rp" + ledger.total();
    }
}

// Di Main.java (memanggil laporan lewat RegistrationDesk)
System.out.println(desk.buildDailyReport(LocalDate.of(2026, 11, 23)));
```
* **Analisis Pelanggaran:** `RegistrationDesk` menanggung **2 alasan perubahan berbeda**: aturan pendaftaran peserta dan format rekap laporan harian.

### C. Kode Pembenarannya (`Change_Preventers/src`)
```java
// DailyReport.java (Extract Class untuk tanggung jawab laporan)
public class DailyReport {
    private final PaymentLedger ledger;

    DailyReport(PaymentLedger ledger){
        this.ledger = ledger;
    }

    String buildDailyReport(LocalDate date) {
        String heading = formatReportHeading(date);
        return heading + "\n" + formatReportTotals();
    }

    private String formatReportHeading(LocalDate date) {
        String label = date.format(DateTimeFormatter.ofPattern("dd/MM/uuuu"));
        return "Rekap harian " + label;
    }

    private String formatReportTotals() {
        return "Jumlah pembayaran: " + ledger.count() + "\n"
                + "Total penerimaan: Rp" + ledger.total();
    }
}

// RegistrationDesk.java (kini hanya fokus pada registrasi)
public final class RegistrationDesk {
    private final PaymentLedger ledger;

    RegistrationDesk(PaymentLedger ledger) { this.ledger = ledger; }

    AdmissionPass register(Workshop workshop, Attendee attendee) {
        checkEligibility(attendee);
        int chargedFee = ledger.recordPayment(workshop, attendee);
        System.out.println("Pembayaran " + attendee.name() + " | Rp" + chargedFee);
        return workshop.issuePass(attendee);
    }

    private void checkEligibility(Attendee attendee) {
        if (attendee.age() < 16) {
            throw new IllegalArgumentException("Usia minimal 16 tahun.");
        }
    }
}

// Main.java (memanggil DailyReport untuk laporan, bukan RegistrationDesk)
DailyReport report = new DailyReport(ledger);
System.out.println(report.buildDailyReport(LocalDate.of(2026, 11, 23)));
```
* **Penjelasan Perubahan:** Melalui **Extract Class**, seluruh logika laporan harian dipindahkan ke `DailyReport.java`, sehingga `RegistrationDesk.java` hanya punya satu alasan untuk berubah.

### D. Contoh Kode Java yang TIDAK MASUK (`Change_Preventers/src/DailyReport.java`)
```java
public class DailyReport {
    private final PaymentLedger ledger;

    DailyReport(PaymentLedger ledger){ this.ledger = ledger; }
    String buildDailyReport(LocalDate date) {
        String heading = formatReportHeading(date);
        return heading + "\n" + formatReportTotals();
    }

    private String formatReportHeading(LocalDate date) {
        String label = date.format(DateTimeFormatter.ofPattern("dd/MM/uuuu"));
        return "Rekap harian " + label;
    }

    private String formatReportTotals() {
        return "Jumlah pembayaran: " + ledger.count() + "\n"
                + "Total penerimaan: Rp" + ledger.total();
    }
}
```
* **Analisis Kenapa Aman:** `DailyReport` hanya memiliki **satu tanggung jawab tunggal** (laporan harian) dan tidak ikut berubah saat aturan registrasi atau diskon berubah.

---

## 2. Shotgun Surgery

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika **satu perubahan kecil pada satu aturan bisnis memaksa kita memodifikasi banyak *class* atau file berbeda secara bersamaan** karena rumus atau konstanta yang sama tersebar di berbagai tempat.
* **Syarat Detail MASUK:** Satu aturan perhitungan atau konstanta bisnis ditulis ulang di beberapa *class* berbeda.
* **Syarat Detail TIDAK MASUK:** Aturan tersebut **dipusatkan di satu *class* tunggal**, lalu *class* lain mendelegasikan perhitungannya ke *class* pusat tersebut.
* **Resep Refactoring Utama:** **Move Method** dan **Move Field** (serta **Inline Class** bila *class* asal menjadi kosong).

### B. Contoh Kode Java yang MASUK (`Change_Preventers/Latihan_Change_Preventers_Java/src`)
```java
// 1. Di PricePreview.java
public final class PricePreview {
    String quote(Workshop workshop, Attendee attendee) {
        int discount = attendee.campusMember() ? 10_000 : 0;
        return "Estimasi " + attendee.name() + " | Rp" + (workshop.baseFee() - discount);
    }
}

// 2. Di PaymentLedger.java
public final class PaymentLedger {
    private final List<Integer> payments = new ArrayList<>();

    int recordPayment(Workshop workshop, Attendee attendee) {
        int discount = attendee.campusMember() ? 10_000 : 0;
        int chargedFee = workshop.baseFee() - discount;
        payments.add(chargedFee);
        return chargedFee;
    }

    int count() { return payments.size(); }
    int total() { return payments.stream().mapToInt(Integer::intValue).sum(); }
}

// 3. Di AdmissionPass.java
@Override
public String toString() {
    int discount = attendee.campusMember() ? 10_000 : 0;
    int displayedFee = workshop.baseFee() - discount;
    return "Tiket " + accessCode() + " | " + workshop.title() + " | "
            + attendee.name() + " | ruang " + room() + " | Rp" + displayedFee;
}
```
* **Analisis Pelanggaran:** Rumus dan nominal diskon member kampus (`10_000`) tersebar di **3 file berbeda**. Jika diskon berubah, ketiga file harus diubah bersamaan.

### C. Kode Pembenarannya (`Change_Preventers/src/DiscountMember.java`)
```java
// 1. DiscountMember.java (satu sumber tunggal aturan diskon)
public class DiscountMember {
    public static final int CAMPUS_DISCOUNT_MEMBER = 10000;

    public int calculateFee(Workshop workshop, Attendee attendee) {
        int discount = attendee.campusMember() ? CAMPUS_DISCOUNT_MEMBER : 0;
        return workshop.baseFee() - discount;
    }
}

// 2. PricePreview.java
public final class PricePreview {
    private final DiscountMember discountMember = new DiscountMember();

    String quote(Workshop workshop, Attendee attendee) {
        int fee = discountMember.calculateFee(workshop, attendee);
        return "Estimasi " + attendee.name() + " | Rp" + fee;
    }
}

// 3. PaymentLedger.java
public final class PaymentLedger {
    private final List<Integer> payments = new ArrayList<>();
    private final DiscountMember discountMember = new DiscountMember();

    int recordPayment(Workshop workshop, Attendee attendee) {
        int chargedFee = discountMember.calculateFee(workshop, attendee);
        payments.add(chargedFee);
        return chargedFee;
    }

    int count() { return payments.size(); }
    int total() { return payments.stream().mapToInt(Integer::intValue).sum(); }
}

// 4. AdmissionPass.java
public final class AdmissionPass {
    private final Workshop workshop;
    private final Attendee attendee;
    private final DiscountMember discountMember = new DiscountMember();

    AdmissionPass(Workshop workshop, Attendee attendee) {
        this.workshop = workshop;
        this.attendee = attendee;
    }

    @Override
    public String toString() {
        int displayedFee = discountMember.calculateFee(workshop, attendee);
        return "Tiket " + workshop.accessCode() + " | " + workshop.title() + " | "
                + attendee.name() + " | ruang " + workshop.room() + " | Rp" + displayedFee;
    }
}
```
* **Penjelasan Perubahan:** Melalui **Move Method** dan **Move Field**, konstanta `CAMPUS_DISCOUNT_MEMBER` serta rumus `calculateFee` dipusatkan di `DiscountMember.java`.

### D. Contoh Kode Java yang TIDAK MASUK (`Change_Preventers/src/PricePreview.java`)
```java
public final class PricePreview {
    private final DiscountMember discountMember = new DiscountMember();

    String quote(Workshop workshop, Attendee attendee) {
        int fee = discountMember.calculateFee(workshop, attendee);
        return "Estimasi " + attendee.name() + " | Rp" + fee;
    }
}
```
* **Analisis Kenapa Aman:** `PricePreview` dan `PaymentLedger` **mendelegasikan ke satu sumber tunggal (`DiscountMember`)** tanpa menduplikasi rumus diskon.

---

## 3. Parallel Inheritance Hierarchies

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika **penambahan satu *subclass* baru pada satu hierarki pewarisan memaksa kita membuat *subclass* pasangan baru pada hierarki pewarisan lain** secara sejajar.
* **Syarat Detail MASUK:** Dua pohon pewarisan (`extends`) tumbuh paralel dengan *subclass* berpasangan satu-lawan-satu.
* **Syarat Detail TIDAK MASUK:** Hanya ada **satu hierarki pewarisan utama**, sedangkan *class* pendukung lainnya dihubungkan lewat komposisi/referensi.
* **Resep Refactoring Utama:** Hubungkan kedua hierarki lewat komposisi, pindahkan *field/method* dari hierarki duplikat ke *class* utama (**Move Method & Move Field**), lalu hapus *subclass-subclass* paralelnya.

### B. Contoh Kode Java yang MASUK (`Change_Preventers/Latihan_Change_Preventers_Java/src`)
```java
// Hierarki 1: Workshop
public abstract class Workshop {
    private final String title;
    private final int baseFee;

    Workshop(String title, int baseFee) {
        this.title = title;
        this.baseFee = baseFee;
    }

    String title() { return title; }
    int baseFee() { return baseFee; }
    abstract AdmissionPass issuePass(Attendee attendee);
}
public final class CodingWorkshop extends Workshop {
    CodingWorkshop() { super("Coding Dasar", 100_000); }
    @Override AdmissionPass issuePass(Attendee attendee) { return new CodingPass(this, attendee); }
}
public final class DesignWorkshop extends Workshop {
    DesignWorkshop() { super("Desain Poster", 80_000); }
    @Override AdmissionPass issuePass(Attendee attendee) { return new DesignPass(this, attendee); }
}

// Hierarki 2 (Paralel): AdmissionPass
public abstract class AdmissionPass {
    private final Workshop workshop;
    private final Attendee attendee;

    AdmissionPass(Workshop workshop, Attendee attendee) {
        this.workshop = workshop;
        this.attendee = attendee;
    }

    abstract String accessCode();
    abstract String room();

    @Override
    public String toString() {
        int discount = attendee.campusMember() ? 10_000 : 0;
        int displayedFee = workshop.baseFee() - discount;
        return "Tiket " + accessCode() + " | " + workshop.title() + " | "
                + attendee.name() + " | ruang " + room() + " | Rp" + displayedFee;
    }
}
public final class CodingPass extends AdmissionPass {
    CodingPass(CodingWorkshop workshop, Attendee attendee) { super(workshop, attendee); }
    @Override String accessCode() { return "COD"; }
    @Override String room() { return "Lab A"; }
}
public final class DesignPass extends AdmissionPass {
    DesignPass(DesignWorkshop workshop, Attendee attendee) { super(workshop, attendee); }
    @Override String accessCode() { return "DSN"; }
    @Override String room() { return "Studio B"; }
}
```
* **Analisis Pelanggaran:** Menambah workshop baru memaksa membuat *subclass* `Pass` pasangannya hanya untuk mengembalikan `accessCode()` dan `room()`.

### C. Kode Pembenarannya (`Change_Preventers/src`)
```java
// Workshop.java (menampung accessCode dan room secara langsung)
public abstract class Workshop {
    private final String title;
    private final int baseFee;
    private final String accessCode;
    private final String room;

    Workshop(String title, int baseFee, String accessCode, String room) {
        this.title = title;
        this.baseFee = baseFee;
        this.accessCode = accessCode;
        this.room = room;
    }

    String title() { return title; }
    int baseFee() { return baseFee; }
    String accessCode() { return accessCode; }
    String room() { return room; }

    AdmissionPass issuePass(Attendee attendee) {
        return new AdmissionPass(this, attendee);
    }
}

// CodingWorkshop.java & DesignWorkshop.java
public final class CodingWorkshop extends Workshop {
    CodingWorkshop() {
        super("Coding Dasar", 100_000, "COD", "Lab A");
    }
}

public final class DesignWorkshop extends Workshop {
    DesignWorkshop() {
        super("Desain Poster", 80_000, "DSN", "Studio B");
    }
}

// AdmissionPass.java (menjadi 1 class konkret, CodingPass & DesignPass dihapus)
public final class AdmissionPass {
    private final Workshop workshop;
    private final Attendee attendee;
    private final DiscountMember discountMember = new DiscountMember();

    AdmissionPass(Workshop workshop, Attendee attendee) {
        this.workshop = workshop;
        this.attendee = attendee;
    }

    @Override
    public String toString() {
        int displayedFee = discountMember.calculateFee(workshop, attendee);
        return "Tiket " + workshop.accessCode() + " | " + workshop.title() + " | "
                + attendee.name() + " | ruang " + workshop.room() + " | Rp" + displayedFee;
    }
}
```
* **Penjelasan Perubahan:** `accessCode` dan `room` dipindahkan ke `Workshop.java`, `AdmissionPass.java` menjadi satu *class* konkret tunggal, dan `CodingPass.java` serta `DesignPass.java` dihapus.

### D. Contoh Kode Java yang TIDAK MASUK (`Change_Preventers/src`)
```java
public final class CodingWorkshop extends Workshop {
    CodingWorkshop() {
        super("Coding Dasar", 100_000, "COD", "Lab A");
    }
}

public final class DesignWorkshop extends Workshop {
    DesignWorkshop() {
        super("Desain Poster", 80_000, "DSN", "Studio B");
    }
}
```
* **Analisis Kenapa Aman:** Hanya ada **satu hierarki pewarisan** (`Workshop` $\rightarrow$ `CodingWorkshop`, `DesignWorkshop`), sedangkan `AdmissionPass` cukup menjadi satu *class* konkret.

---

## UML Hasil Refactoring (`Change_Preventers/src`)

Diagram berikut memodelkan seluruh **11 class/record** hasil refactoring pada folder [`Change_Preventers/src`](../Change_Preventers/src) beserta ketergantungannya.

```mermaid
classDiagram
    class Attendee {
        <<record>>
        +String name
        +boolean campusMember
        +int age
    }

    class Workshop {
        <<abstract>>
        -String title
        -int baseFee
        -String accessCode
        -String room
        ~Workshop(String title, int baseFee, String accessCode, String room)
        ~title() String
        ~baseFee() int
        ~accessCode() String
        ~room() String
        ~issuePass(Attendee attendee) AdmissionPass
    }

    class CodingWorkshop {
        ~CodingWorkshop()
    }

    class DesignWorkshop {
        ~DesignWorkshop()
    }

    class DiscountMember {
        +int CAMPUS_DISCOUNT_MEMBER$
        +calculateFee(Workshop workshop, Attendee attendee) int
    }

    class AdmissionPass {
        -Workshop workshop
        -Attendee attendee
        -DiscountMember discountMember
        ~AdmissionPass(Workshop workshop, Attendee attendee)
        +toString() String
    }

    class PaymentLedger {
        -List~Integer~ payments
        -DiscountMember discountMember
        ~recordPayment(Workshop workshop, Attendee attendee) int
        ~count() int
        ~total() int
    }

    class PricePreview {
        -DiscountMember discountMember
        ~quote(Workshop workshop, Attendee attendee) String
    }

    class RegistrationDesk {
        -PaymentLedger ledger
        ~RegistrationDesk(PaymentLedger ledger)
        ~register(Workshop workshop, Attendee attendee) AdmissionPass
        -checkEligibility(Attendee attendee) void
    }

    class DailyReport {
        -PaymentLedger ledger
        ~DailyReport(PaymentLedger ledger)
        ~buildDailyReport(LocalDate date) String
        -formatReportHeading(LocalDate date) String
        -formatReportTotals() String
    }

    class Main {
        +main(String[] args)$ void
        -process(PricePreview preview, RegistrationDesk desk, Workshop workshop, Attendee attendee)$ void
    }

    Workshop <|-- CodingWorkshop
    Workshop <|-- DesignWorkshop
    Workshop ..> AdmissionPass
    Workshop ..> Attendee
    DiscountMember ..> Workshop
    DiscountMember ..> Attendee
    AdmissionPass o-- Workshop
    AdmissionPass o-- Attendee
    AdmissionPass *-- DiscountMember
    PaymentLedger *-- DiscountMember
    PaymentLedger ..> Workshop
    PaymentLedger ..> Attendee
    PricePreview *-- DiscountMember
    PricePreview ..> Workshop
    PricePreview ..> Attendee
    RegistrationDesk o-- PaymentLedger
    RegistrationDesk ..> Workshop
    RegistrationDesk ..> Attendee
    RegistrationDesk ..> AdmissionPass
    DailyReport o-- PaymentLedger
    Main ..> PricePreview
    Main ..> PaymentLedger
    Main ..> RegistrationDesk
    Main ..> DailyReport
    Main ..> CodingWorkshop
    Main ..> DesignWorkshop
    Main ..> Workshop
    Main ..> Attendee
    Main ..> AdmissionPass
```

### Penjelasan Relasi Antarkelas (`Change_Preventers/src`)

| Class | Berhubungan dengan | Jenis Relasi | Karena bagian kode |
|---|---|---|---|
| `CodingWorkshop` | `Workshop` | Pewarisan (`<\|--`) | Deklarasi `public final class CodingWorkshop extends Workshop` dan pemanggilan `super(...)`. |
| `DesignWorkshop` | `Workshop` | Pewarisan (`<\|--`) | Deklarasi `public final class DesignWorkshop extends Workshop` dan pemanggilan `super(...)`. |
| `Workshop` | `AdmissionPass` | Dependensi (`..>`) | Method `issuePass(Attendee attendee)` membuat dan mengembalikan `new AdmissionPass(this, attendee)`. |
| `Workshop` | `Attendee` | Dependensi (`..>`) | Method `issuePass(Attendee attendee)` menerima parameter `Attendee`. |
| `DiscountMember` | `Workshop` | Dependensi (`..>`) | Method `calculateFee(Workshop workshop, Attendee attendee)` memanggil `workshop.baseFee()`. |
| `DiscountMember` | `Attendee` | Dependensi (`..>`) | Method `calculateFee(Workshop workshop, Attendee attendee)` memanggil `attendee.campusMember()`. |
| `AdmissionPass` | `Workshop` | Agregasi (`o--`) | Field `private final Workshop workshop;` dipakai di `toString()` untuk mengambil `accessCode()`, `title()`, dan `room()`. |
| `AdmissionPass` | `Attendee` | Agregasi (`o--`) | Field `private final Attendee attendee;` dipakai di `toString()` (`attendee.name()`) dan diteruskan ke `discountMember`. |
| `AdmissionPass` | `DiscountMember` | Komposisi (`*--`) | Field `private final DiscountMember discountMember = new DiscountMember();` dipakai menghitung `displayedFee` di `toString()`. |
| `PaymentLedger` | `DiscountMember` | Komposisi (`*--`) | Field `private final DiscountMember discountMember = new DiscountMember();` dipakai di `recordPayment(...)`. |
| `PaymentLedger` | `Workshop` | Dependensi (`..>`) | `recordPayment(Workshop workshop, Attendee attendee)` meneruskan `workshop` ke `discountMember.calculateFee(...)`. |
| `PaymentLedger` | `Attendee` | Dependensi (`..>`) | `recordPayment(Workshop workshop, Attendee attendee)` meneruskan `attendee` ke `discountMember.calculateFee(...)`. |
| `PricePreview` | `DiscountMember` | Komposisi (`*--`) | Field `private final DiscountMember discountMember = new DiscountMember();` dipakai di `quote(...)`. |
| `PricePreview` | `Workshop` | Dependensi (`..>`) | `quote(Workshop workshop, Attendee attendee)` meneruskan `workshop` ke `discountMember.calculateFee(...)`. |
| `PricePreview` | `Attendee` | Dependensi (`..>`) | `quote(Workshop workshop, Attendee attendee)` membaca `attendee.name()` dan meneruskan `attendee` ke `discountMember`. |
| `RegistrationDesk` | `PaymentLedger` | Agregasi (`o--`) | Field `private final PaymentLedger ledger;` dipanggil oleh `register(...)` via `ledger.recordPayment(workshop, attendee)`. |
| `RegistrationDesk` | `Workshop` | Dependensi (`..>`) | `register(...)` meneruskan `workshop` ke `ledger` dan memanggil `workshop.issuePass(attendee)`. |
| `RegistrationDesk` | `Attendee` | Dependensi (`..>`) | `checkEligibility(Attendee attendee)` mengecek `attendee.age()` dan `register` membaca `attendee.name()`. |
| `RegistrationDesk` | `AdmissionPass` | Dependensi (`..>`) | `register(...)` mengembalikan objek `AdmissionPass` hasil `workshop.issuePass(attendee)`. |
| `DailyReport` | `PaymentLedger` | Agregasi (`o--`) | Field `private final PaymentLedger ledger;` dipakai di `formatReportTotals()` (`ledger.count()` dan `ledger.total()`). |
| `Main` | `PricePreview` | Dependensi (`..>`) | `main` membuat `new PricePreview()` dan `process` memanggil `preview.quote(...)`. |
| `Main` | `PaymentLedger` | Dependensi (`..>`) | `main` membuat `new PaymentLedger()` untuk diserahkan ke `RegistrationDesk` dan `DailyReport`. |
| `Main` | `RegistrationDesk` | Dependensi (`..>`) | `main` membuat `new RegistrationDesk(ledger)` dan `process` memanggil `desk.register(...)`. |
| `Main` | `DailyReport` | Dependensi (`..>`) | `main` membuat `new DailyReport(ledger)` dan memanggil `report.buildDailyReport(...)`. |
| `Main` | `CodingWorkshop` | Dependensi (`..>`) | `main` menginstansiasi `Workshop coding = new CodingWorkshop();`. |
| `Main` | `DesignWorkshop` | Dependensi (`..>`) | `main` menginstansiasi `Workshop design = new DesignWorkshop();`. |
| `Main` | `Workshop` | Dependensi (`..>`) | Method helper `process(..., Workshop workshop, ...)` bertipe parameter abstrak `Workshop`. |
| `Main` | `Attendee` | Dependensi (`..>`) | `main` membuat 3 record `Attendee` dan `process` membaca `attendee.name()`. |
| `Main` | `AdmissionPass` | Dependensi (`..>`) | `process` menerima `AdmissionPass pass = desk.register(workshop, attendee);` untuk dicetak. |

---

## Lampiran: Alur Pemanggilan Lengkap (`Main` & File Pendukung)

### 1. File Pendukung (`Attendee.java`)
```java
public record Attendee(String name, boolean campusMember, int age) {}
```

### 2. `Main.java` Sebelum Refactoring (`Change_Preventers/Latihan_Change_Preventers_Java/src/Main.java`)
```java
import java.time.LocalDate;

public final class Main {
    public static void main(String[] args) {
        PricePreview preview = new PricePreview();
        RegistrationDesk desk = new RegistrationDesk(new PaymentLedger());
        Workshop coding = new CodingWorkshop();
        Workshop design = new DesignWorkshop();

        process(preview, desk, coding, new Attendee("Rani", true, 19));
        process(preview, desk, design, new Attendee("Bima", false, 20));
        process(preview, desk, coding, new Attendee("Dita", true, 15));

        System.out.println(desk.buildDailyReport(LocalDate.of(2026, 11, 23)));
    }

    private static void process(PricePreview preview, RegistrationDesk desk,
                                Workshop workshop, Attendee attendee) {
        System.out.println(preview.quote(workshop, attendee));
        try {
            AdmissionPass pass = desk.register(workshop, attendee);
            System.out.println(pass);
        } catch (IllegalArgumentException error) {
            System.out.println("Pendaftaran " + attendee.name() + " ditolak | "
                    + error.getMessage());
        }
    }
}
```

### 3. `Main.java` Sesudah Refactoring (`Change_Preventers/src/Main.java`)
```java
import java.time.LocalDate;

public final class Main {
    public static void main(String[] args) {
        PricePreview preview = new PricePreview();
        PaymentLedger ledger = new PaymentLedger();
        RegistrationDesk desk = new RegistrationDesk(ledger);
        DailyReport report = new DailyReport(ledger);
        Workshop coding = new CodingWorkshop();
        Workshop design = new DesignWorkshop();

        process(preview, desk, coding, new Attendee("Rani", true, 19));
        process(preview, desk, design, new Attendee("Bima", false, 20));
        process(preview, desk, coding, new Attendee("Dita", true, 15));

        System.out.println(report.buildDailyReport(LocalDate.of(2026, 11, 23)));
    }

    private static void process(PricePreview preview, RegistrationDesk desk,
                                Workshop workshop, Attendee attendee) {
        System.out.println(preview.quote(workshop, attendee));
        try {
            AdmissionPass pass = desk.register(workshop, attendee);
            System.out.println(pass);
        } catch (IllegalArgumentException error) {
            System.out.println("Pendaftaran " + attendee.name() + " ditolak | "
                    + error.getMessage());
        }
    }
}
```
