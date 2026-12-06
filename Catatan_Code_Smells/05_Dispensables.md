# Code Smell: Dispensables

Ringkasan lengkap 6 faktor **Dispensables** berdasarkan materi `13 - Code Smell_ Dispensables.pdf`, beserta studi kasus nyata dari [`Dispensables/Latihan_Dispensables_Java/src`](../Dispensables/Latihan_Dispensables_Java/src) (sebelum *refactoring*) dan [`Dispensables/src`](../Dispensables/src) (sesudah *refactoring*).

---

## 1. Comments

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika komentar ditulis untuk menjelaskan baris kode atau ekspresi yang berbelit, padahal kode tersebut seharusnya diekstrak atau disederhanakan agar dapat menjelaskan dirinya sendiri (*self-documenting code*).
* **Syarat Detail MASUK (Bad Comments):** Komentar penjelas yang menutupi penamaan yang tidak bermakna atau ekspresi logika rumit (misalnya negasi ganda `!(!...)`), *commented-out code*, *closing brace comments*, *scary noise*, atau *journal comments*.
* **Syarat Detail TIDAK MASUK (Good Comments):** *Legal comments* (hak cipta), *Why / Reasoning* (alasan keputusan bisnis), *Warning of consequences*, dan *Complex algo explanator*.
* **Resep Refactoring Utama:** **Extract Method**, **Extract Variable**, **Rename Variable / Rename Method**, **Introduce Assertion**.

### B. Contoh Kode Java yang MASUK (`Dispensables/Latihan_Dispensables_Java/src`)
```java
// Di Deposit.java (belum punya method isReportable())
public record Deposit(Member member, WasteCategory category, LocalDate date,
                      int weightKg, boolean verified, boolean cancelled) {
    int credit() {
        return weightKg * category.pricePerKg();
    }
}

// Di ReportService.java -> reportRows(ReportPeriod period)
.filter(deposit -> {
    if (deposit.date().isBefore(period.start())
            || deposit.date().isAfter(period.end())) {
        return false;
    }
    // Masukkan hanya setoran terverifikasi, tidak dibatalkan, dan bernilai positif.
    return !(!deposit.verified() || deposit.cancelled()
            || deposit.weightKg() <= 0 || deposit.credit() <= 0);
})
```
* **Analisis Pelanggaran:** Komentar ditulis untuk menerjemahkan ekspresi negasi ganda `!(!deposit.verified() || ...)` yang sulit dibaca sekilas.

### C. Kode Pembenarannya (`Dispensables/src`)
```java
// Di Deposit.java (Extract Method dengan nama dari maksud komentarnya)
boolean isReportable() {
    return verified && !cancelled && weightKg > 0 && credit() > 0;
}

// Di ReportService.java
List<ReportRow> reportRows(ReportPeriod period) {
    return ledger.entries().stream()
            .filter(deposit -> period.contains(deposit.date()) && deposit.isReportable())
            .map(ReportRow::from)
            .toList();
}
```
* **Penjelasan Perubahan:** Melalui **Extract Method**, ekspresi logika tersebut dipindahkan ke `isReportable()` di `Deposit.java` dengan logika positif yang jelas, sehingga `ReportService.java` cukup memanggil `deposit.isReportable()` tanpa komentar.

### D. Contoh Kode Java yang TIDAK MASUK (Aman)
```java
/*
 * Copyright (c) 2026 Bank Sampah Nusantara. All rights reserved.
 */
// Alasan bisnis: setoran yang dibatalkan tetap dicatat di ledger untuk jejak audit,
// tetapi tidak dihitung dalam rekap kredit laporan bulanan.
```
* **Analisis Kenapa Aman:** Komentar menjelaskan **hak cipta (*Legal Comment*)** atau **alasan bisnis (*Why / Reasoning*)**, bukan menambal ekspresi kode yang berbelit.

---

## 2. Duplicate Code

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Munculnya dua atau lebih potongan kode yang identik atau hampir sama di beberapa tempat.
* **Syarat Detail MASUK:** Blok logika yang sama persis muncul di dua *class* berbeda atau di dua *method* dalam *class* yang sama.
* **Syarat Detail TIDAK MASUK:** Sudah diekstrak ke satu *method* / *helper* tunggal, atau dua kode kebetulan mirip secara sintaks pendek tetapi mewakili aturan domain yang independen.
* **Resep Refactoring Utama:** **Extract Method**, **Move Method**, **Pull Up Field / Form Template Method**, **Extract Superclass / Class**.

### B. Contoh Kode Java yang MASUK (`Dispensables/Latihan_Dispensables_Java/src`)
```java
// Di ReportRow.java (belum punya totalCredit)
public record ReportRow(String memberName, String categoryName, int weightKg, int credit) {
    static ReportRow from(Deposit deposit) {
        return new ReportRow(deposit.member().name(), deposit.category().label(),
                deposit.weightKg(), deposit.credit());
    }
}

// Di ReportPeriod.java (belum punya contains)
public record ReportPeriod(LocalDate start, LocalDate end) {}

// 1. Duplikasi totalCredit di CsvExporter.java & ReportService.java:
int totalCredit = 0;
for (ReportRow row : rows) {
    totalCredit += row.credit();
}

// 2. Duplikasi pengecekan rentang tanggal di ReportService.java:
// Di countInPeriod(...)
if (deposit.date().compareTo(period.start()) >= 0
        && deposit.date().compareTo(period.end()) <= 0) { count++; }

// Di reportRows(...)
if (deposit.date().isBefore(period.start())
        || deposit.date().isAfter(period.end())) { return false; }
```
* **Analisis Pelanggaran:** Loop penjumlahan `totalCredit` diulang di `CsvExporter.render(...)` dan `ReportService.dashboard(...)`; pengecekan rentang tanggal juga diulang di dua method `ReportService`.

### C. Kode Pembenarannya (`Dispensables/src`)
```java
// 1. Di ReportRow.java (Extract Method untuk totalCredit)
static int totalCredit(List<ReportRow> rows) {
    int total = 0;
    for (ReportRow row : rows) {
        total += row.credit();
    }
    return total;
}

// Dipanggil di CsvExporter.java:
String render(List<ReportRow> rows) {
    int totalCredit = ReportRow.totalCredit(rows);
    StringBuilder csv = new StringBuilder("Nama,Kategori,BeratKg,Kredit\n");
    for (ReportRow row : rows) {
        csv.append(escape(row.memberName())).append(',')
                .append(escape(row.categoryName())).append(',')
                .append(row.weightKg()).append(',')
                .append(row.credit()).append('\n');
    }
    return csv.append("TOTAL,,,").append(totalCredit).toString();
}

// Dipanggil di ReportService.java:
String dashboard(ReportPeriod period, List<ReportRow> rows) {
    int totalCredit = ReportRow.totalCredit(rows);
    return "Laporan setoran " + period.start() + " s.d. " + period.end() + "\nSetoran tercatat: " + countInPeriod(period)
            + "\nSetoran masuk laporan: " + rows.size()
            + "\nTotal kredit: Rp" + totalCredit;
}

// 2. Di ReportPeriod.java (Move Method untuk pengecekan rentang tanggal)
boolean contains(LocalDate date) {
    return !date.isBefore(start) && !date.isAfter(end);
}

// Dipanggil di ReportService.java (countInPeriod & reportRows):
int countInPeriod(ReportPeriod period) {
    int count = 0;
    for (Deposit deposit : ledger.entries()) {
        if (period.contains(deposit.date())) {
            count++;
        }
    }
    return count;
}

List<ReportRow> reportRows(ReportPeriod period) {
    return ledger.entries().stream()
            .filter(deposit -> period.contains(deposit.date()) && deposit.isReportable())
            .map(ReportRow::from)
            .toList();
}
```
* **Penjelasan Perubahan:** Loop `totalCredit` disatukan ke `ReportRow.totalCredit(rows)`, dan pengecekan tanggal disatukan ke `period.contains(...)`.

### D. Contoh Kode Java yang TIDAK MASUK (`Dispensables/src/CsvExporter.java`)
```java
int totalCredit = ReportRow.totalCredit(rows);
```
* **Analisis Kenapa Aman:** `CsvExporter` dan `ReportService` sama-sama memanggil satu sumber tunggal `ReportRow.totalCredit(rows)` tanpa mengulang loop penjumlahan.

---

## 3. Data Class

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** *Class*/*record* yang **hanya menyimpan data** tanpa memiliki perilaku untuk mengolah datanya sendiri, sehingga logika pemrosesannya tersebar ke *class* lain.
* **Syarat Detail MASUK:** *Class*/*record* domain hanya berisi deklarasi atribut/getter tanpa method perilaku, sementara *class* lain berulang kali memanggil *getter*-nya untuk memvalidasi atau menghitung data tersebut.
* **Syarat Detail TIDAK MASUK:** *Class*/*record* transfer data murni (DTO / *value record* sederhana seperti `Member`) yang memang hanya menyimpan atribut deskriptif tanpa logika yang tercecer di luar.
* **Resep Refactoring Utama:** **Move Method**, **Extract Method**, **Encapsulate Field / Collection**.

### B. Contoh Kode Java yang MASUK (`Dispensables/Latihan_Dispensables_Java/src/ReportPeriod.java`)
```java
public record ReportPeriod(LocalDate start, LocalDate end) {}

// Sementara pengecekan rentangnya dikerjakan di luar (ReportService.java):
int countInPeriod(ReportPeriod period) {
    int count = 0;
    for (Deposit deposit : ledger.entries()) {
        if (deposit.date().compareTo(period.start()) >= 0
                && deposit.date().compareTo(period.end()) <= 0) {
            count++;
        }
    }
    return count;
}
```
* **Analisis Pelanggaran:** `ReportPeriod` hanya menjadi wadah pasif `start` dan `end`, padahal pengecekan apakah suatu tanggal masuk dalam periode tersebut adalah tanggung jawab alami `ReportPeriod`.

### C. Kode Pembenarannya (`Dispensables/src/ReportPeriod.java`)
```java
// ReportPeriod.java
import java.time.LocalDate;

public record ReportPeriod(LocalDate start, LocalDate end) {
    boolean contains(LocalDate date) {
        return !date.isBefore(start) && !date.isAfter(end);
    }
}

// ReportService.java (memakai period.contains)
int countInPeriod(ReportPeriod period) {
    int count = 0;
    for (Deposit deposit : ledger.entries()) {
        if (period.contains(deposit.date())) {
            count++;
        }
    }
    return count;
}

List<ReportRow> reportRows(ReportPeriod period) {
    return ledger.entries().stream()
            .filter(deposit -> period.contains(deposit.date()) && deposit.isReportable())
            .map(ReportRow::from)
            .toList();
}
```
* **Penjelasan Perubahan:** Perilaku `contains(LocalDate date)` ditambahkan ke `ReportPeriod.java`, lalu `countInPeriod` dan `reportRows` di `ReportService.java` cukup memanggil `period.contains(deposit.date())`.

### D. Contoh Kode Java yang TIDAK MASUK (`Dispensables/src/Member.java`)
```java
public record Member(String id, String name) {}
```
* **Analisis Kenapa Aman:** `Member` adalah `record` immutable yang hanya membawa identitas anggota (`id`, `name`) tanpa ada logika bisnis milik `Member` yang tercecer di *class* lain.

---

## 4. Dead Code

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Variabel, parameter, *field*, *method*, atau *class* yang sudah tidak pernah digunakan lagi.
* **Syarat Detail MASUK:** *Method*, *field*, atau *import* yang tidak pernah dipanggil atau dirujuk dari bagian mana pun di proyek.
* **Syarat Detail TIDAK MASUK:** *Entry point* program seperti `public static void main(String[] args)`.
* **Resep Refactoring Utama:** **Delete Unused Code**.

### B. Contoh Kode Java yang MASUK (`Dispensables/Latihan_Dispensables_Java/src/DepositLedger.java`)
```java
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

public final class DepositLedger {
    private final List<Deposit> entries = new ArrayList<>();

    void add(Deposit deposit) {
        entries.add(deposit);
    }

    List<Deposit> entries() {
        return List.copyOf(entries);
    }

    // Method ini tidak pernah dipanggil oleh Main, ReportService, maupun class lain
    int weeklyCount(LocalDate weekStart) {
        return (int) entries.stream()
                .filter(entry -> !entry.date().isBefore(weekStart)
                        && entry.date().isBefore(weekStart.plusDays(7)))
                .count();
    }
}
```
* **Analisis Pelanggaran:** `weeklyCount(LocalDate weekStart)` beserta `import java.time.LocalDate;` tidak pernah digunakan di mana pun dalam aplikasi.

### C. Kode Pembenarannya (`Dispensables/src/DepositLedger.java`)
```java
import java.util.ArrayList;
import java.util.List;

public final class DepositLedger {
    private final List<Deposit> entries = new ArrayList<>();

    void add(Deposit deposit) {
        entries.add(deposit);
    }

    List<Deposit> entries() {
        return List.copyOf(entries);
    }
}
```
* **Penjelasan Perubahan:** Method `weeklyCount(LocalDate)` dan `import java.time.LocalDate;` yang tidak terpakai dihapus dari `DepositLedger.java`.

### D. Contoh Kode Java yang TIDAK MASUK (`Dispensables/src/Main.java`)
```java
public final class Main {
    public static void main(String[] args) {
        Member nisa = new Member("M-01", "Nisa");
        Member bayu = new Member("M-02", "Bayu");
        WasteCategory plastic = new WasteCategory("Plastik", 2_000);
        WasteCategory paper = new WasteCategory("Kertas", 1_000);
        DepositLedger ledger = new DepositLedger();

        ledger.add(new Deposit(nisa, plastic, LocalDate.of(2026, 11, 1), 3, true, false));
        ledger.add(new Deposit(bayu, paper, LocalDate.of(2026, 11, 30), 4, true, false));

        ReportPeriod period = new ReportPeriod(LocalDate.of(2026, 11, 1),
                LocalDate.of(2026, 11, 30));
        ReportService reports = new ReportService(ledger);
        List<ReportRow> rows = reports.reportRows(period);
        System.out.println(reports.dashboard(period, rows));
        System.out.println();
        System.out.println(new CsvExporter().render(rows));
    }
}
```
* **Analisis Kenapa Aman:** `main` tidak dipanggil oleh *class* Java lain, tetapi merupakan titik masuk eksekusi JVM.

---

## 5. Lazy Class

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** *Class* yang memiliki fungsionalitas terlalu sedikit sehingga tidak sepadan dengan biaya pemeliharaan keberadaan *class* tersebut.
* **Syarat Detail MASUK:** *Class* hanya berisi 1 *method* singkat (1 baris) dan hanya dipakai oleh satu *class* lain.
* **Syarat Detail TIDAK MASUK:** *Class* kecil yang tetap dibutuhkan untuk kontrak polimorfisme (*Strategy* / *Null Object*) atau validasi domain penting.
* **Resep Refactoring Utama:** **Inline Class** (atau **Collapse Hierarchy**).

### B. Contoh Kode Java yang MASUK (`Dispensables/Latihan_Dispensables_Java/src/ReportTitleBuilder.java`)
```java
// ReportTitleBuilder.java
public final class ReportTitleBuilder {
    String build(ReportPeriod period) {
        return "Laporan setoran " + period.start() + " s.d. " + period.end();
    }
}

// Dipakai hanya oleh ReportService.java:
private final ReportTitleBuilder titles = new ReportTitleBuilder();

String dashboard(ReportPeriod period, List<ReportRow> rows) {
    int totalCredit = 0;
    for (ReportRow row : rows) {
        totalCredit += row.credit();
    }
    return titles.build(period) + "\nSetoran tercatat: " + countInPeriod(period)
            + "\nSetoran masuk laporan: " + rows.size()
            + "\nTotal kredit: Rp" + totalCredit;
}
```
* **Analisis Pelanggaran:** `ReportTitleBuilder` hanya memiliki 1 *method* berisi 1 baris penyusunan string dan hanya dipakai di `ReportService.dashboard(...)`.

### C. Kode Pembenarannya (`Dispensables/src/ReportService.java`)
```java
String dashboard(ReportPeriod period, List<ReportRow> rows) {
    int totalCredit = ReportRow.totalCredit(rows);
    return "Laporan setoran " + period.start() + " s.d. " + period.end() + "\nSetoran tercatat: " + countInPeriod(period)
            + "\nSetoran masuk laporan: " + rows.size()
            + "\nTotal kredit: Rp" + totalCredit;
}
```
* **Penjelasan Perubahan:** Menggunakan **Inline Class**, penyusunan judul laporan digabungkan langsung ke `dashboard(...)` di `ReportService.java` dan file `ReportTitleBuilder.java` dihapus.

### D. Contoh Kode Java yang TIDAK MASUK (`Dispensables/src/CsvExporter.java`)
```java
public final class CsvExporter {
    String render(List<ReportRow> rows) {
        int totalCredit = ReportRow.totalCredit(rows);
        StringBuilder csv = new StringBuilder("Nama,Kategori,BeratKg,Kredit\n");
        for (ReportRow row : rows) {
            csv.append(escape(row.memberName())).append(',')
                    .append(escape(row.categoryName())).append(',')
                    .append(row.weightKg()).append(',')
                    .append(row.credit()).append('\n');
        }
        return csv.append("TOTAL,,,").append(totalCredit).toString();
    }

    private String escape(String field) {
        if (field.contains(",") || field.contains("\"")
                || field.contains("\n") || field.contains("\r")) {
            return "\"" + field.replace("\"", "\"\"") + "\"";
        }
        return field;
    }
}
```
* **Analisis Kenapa Aman:** `CsvExporter` memiliki tanggung jawab format CSV yang utuh (header, baris, total, dan *escaping* karakter khusus), sehingga layak berdiri sebagai *class* tersendiri.

---

## 6. Speculative Generality

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika programmer membuat abstraksi, *hook method*, atau hierarki yang tidak dipakai saat ini karena berspekulasi akan dibutuhkan di masa depan.
* **Syarat Detail MASUK:** `abstract class` yang hanya punya 1 *subclass* konkret, lengkap dengan *hook method* kosong atau selalu mengembalikan nilai default tanpa pernah di-*override*.
* **Syarat Detail TIDAK MASUK:** Abstraksi yang memang sudah dipakai oleh dua atau lebih implementasi konkret yang aktif saat ini.
* **Resep Refactoring Utama:** **Collapse Hierarchy**, **Inline Class / Method**, **Remove Parameter**.

### B. Contoh Kode Java yang MASUK (`Dispensables/Latihan_Dispensables_Java/src/ExportTemplate.java`)
```java
public abstract class ExportTemplate {
    final String export(List<ReportRow> rows) {
        validateSettings();
        return render(rows) + footer();
    }

    protected void validateSettings() {}

    protected String footer() {
        return "";
    }

    protected abstract String render(List<ReportRow> rows);
}

// CsvExporter.java
public final class CsvExporter extends ExportTemplate {
    @Override
    protected String render(List<ReportRow> rows) {
        int totalCredit = 0;
        for (ReportRow row : rows) {
            totalCredit += row.credit();
        }
        StringBuilder csv = new StringBuilder("Nama,Kategori,BeratKg,Kredit\n");
        for (ReportRow row : rows) {
            csv.append(escape(row.memberName())).append(',')
                    .append(escape(row.categoryName())).append(',')
                    .append(row.weightKg()).append(',')
                    .append(row.credit()).append('\n');
        }
        return csv.append("TOTAL,,,").append(totalCredit).toString();
    }
}

// Di Main.java (memanggil export() milik ExportTemplate)
System.out.println(new CsvExporter().export(rows));
```
* **Analisis Pelanggaran:** `ExportTemplate` menyiapkan *Template Method* dengan `validateSettings()` kosong dan `footer()` selalu `""`, padahal hanya ada satu *subclass* (`CsvExporter`).

### C. Kode Pembenarannya (`Dispensables/src/CsvExporter.java`)
```java
// ExportTemplate.java dihapus; CsvExporter berdiri sendiri tanpa extends
public final class CsvExporter {
    String render(List<ReportRow> rows) {
        int totalCredit = ReportRow.totalCredit(rows);
        StringBuilder csv = new StringBuilder("Nama,Kategori,BeratKg,Kredit\n");
        for (ReportRow row : rows) {
            csv.append(escape(row.memberName())).append(',')
                    .append(escape(row.categoryName())).append(',')
                    .append(row.weightKg()).append(',')
                    .append(row.credit()).append('\n');
        }
        return csv.append("TOTAL,,,").append(totalCredit).toString();
    }

    private String escape(String field) {
        if (field.contains(",") || field.contains("\"")
                || field.contains("\n") || field.contains("\r")) {
            return "\"" + field.replace("\"", "\"\"") + "\"";
        }
        return field;
    }
}

// Di Main.java
System.out.println(new CsvExporter().render(rows));
```
* **Penjelasan Perubahan:** Melalui **Collapse Hierarchy**, `extends ExportTemplate` dan `@Override` dilepas dari `CsvExporter.java`, `Main.java` memanggil `new CsvExporter().render(rows)`, dan `ExportTemplate.java` dihapus.

### D. Contoh Kode Java yang TIDAK MASUK (`OOA/src/DeliveryType.java`)
```java
// Contoh kontras yang sah di proyek lain (OOA/src): punya 2 implementasi nyata
public interface DeliveryType {
    String label();
    int calculateFee(Parcel parcel);
    int estimateHours();
}
// Diimplementasikan oleh RegulerTypeDelivery dan ExpressTypeDelivery
```
* **Analisis Kenapa Aman:** Abstraksi `DeliveryType` di `OOA/src` bukan spekulasi masa depan karena benar-benar dipakai oleh dua implementasi nyata (`RegulerTypeDelivery` dan `ExpressTypeDelivery`).

---

## UML Hasil Refactoring (`Dispensables/src`)

Diagram berikut memodelkan seluruh **9 class/record** hasil refactoring pada folder [`Dispensables/src`](../Dispensables/src) beserta ketergantungannya.

```mermaid
classDiagram
    class Member {
        <<record>>
        +String id
        +String name
    }

    class WasteCategory {
        <<record>>
        +String label
        +int pricePerKg
    }

    class Deposit {
        <<record>>
        +Member member
        +WasteCategory category
        +LocalDate date
        +int weightKg
        +boolean verified
        +boolean cancelled
        ~credit() int
        ~isReportable() boolean
    }

    class DepositLedger {
        -List~Deposit~ entries
        ~add(Deposit deposit) void
        ~entries() List~Deposit~
    }

    class ReportPeriod {
        <<record>>
        +LocalDate start
        +LocalDate end
        ~contains(LocalDate date) boolean
    }

    class ReportRow {
        <<record>>
        +String memberName
        +String categoryName
        +int weightKg
        +int credit
        ~from(Deposit deposit)$ ReportRow
        ~totalCredit(List~ReportRow~ rows)$ int
    }

    class ReportService {
        -DepositLedger ledger
        ~ReportService(DepositLedger ledger)
        ~countInPeriod(ReportPeriod period) int
        ~reportRows(ReportPeriod period) List~ReportRow~
        ~dashboard(ReportPeriod period, List~ReportRow~ rows) String
    }

    class CsvExporter {
        ~render(List~ReportRow~ rows) String
        -escape(String field) String
    }

    class Main {
        +main(String[] args)$ void
    }

    Deposit o-- Member
    Deposit o-- WasteCategory
    DepositLedger o-- Deposit
    ReportRow ..> Deposit
    ReportRow ..> Member
    ReportRow ..> WasteCategory
    ReportService o-- DepositLedger
    ReportService ..> ReportPeriod
    ReportService ..> Deposit
    ReportService ..> ReportRow
    CsvExporter ..> ReportRow
    Main ..> Member
    Main ..> WasteCategory
    Main ..> DepositLedger
    Main ..> Deposit
    Main ..> ReportPeriod
    Main ..> ReportService
    Main ..> ReportRow
    Main ..> CsvExporter
```

### Penjelasan Relasi Antarkelas (`Dispensables/src`)

| Class | Berhubungan dengan | Jenis Relasi | Karena bagian kode |
|---|---|---|---|
| `Deposit` | `Member` | Agregasi (`o--`) | Komponen record `Deposit(Member member, ...)` menyimpan penyetor `Member`. |
| `Deposit` | `WasteCategory` | Agregasi (`o--`) | Komponen record `Deposit(..., WasteCategory category, ...)` dipakai di `credit()` melalui `category.pricePerKg()`. |
| `DepositLedger` | `Deposit` | Agregasi (`o--`) | Field `private final List<Deposit> entries = new ArrayList<>();` menyimpan daftar `Deposit` via `add(...)` dan `entries()`. |
| `ReportRow` | `Deposit` | Dependensi (`..>`) | Method statis `from(Deposit deposit)` membaca `weightKg()` dan `credit()` untuk membentuk `ReportRow`. |
| `ReportRow` | `Member` | Dependensi (`..>`) | Method `from(Deposit deposit)` menelusuri `deposit.member().name()`. |
| `ReportRow` | `WasteCategory` | Dependensi (`..>`) | Method `from(Deposit deposit)` menelusuri `deposit.category().label()`. |
| `ReportService` | `DepositLedger` | Agregasi (`o--`) | Field `private final DepositLedger ledger;` dipanggil oleh `countInPeriod` dan `reportRows` lewat `ledger.entries()`. |
| `ReportService` | `ReportPeriod` | Dependensi (`..>`) | `countInPeriod`, `reportRows`, dan `dashboard` menerima `ReportPeriod period` untuk memanggil `period.contains(...)`, `period.start()`, dan `period.end()`. |
| `ReportService` | `Deposit` | Dependensi (`..>`) | `countInPeriod` dan `reportRows` memproses setiap `Deposit` dari `ledger.entries()` dan memanggil `deposit.date()` serta `deposit.isReportable()`. |
| `ReportService` | `ReportRow` | Dependensi (`..>`) | `reportRows` mengonversi stream lewat `ReportRow::from`, sedangkan `dashboard` memanggil `ReportRow.totalCredit(rows)`. |
| `CsvExporter` | `ReportRow` | Dependensi (`..>`) | Method `render(List<ReportRow> rows)` memanggil `ReportRow.totalCredit(rows)` serta `row.memberName()`, `row.categoryName()`, `row.weightKg()`, dan `row.credit()`. |
| `Main` | `Member` | Dependensi (`..>`) | `main` membuat `Member nisa` dan `Member bayu`. |
| `Main` | `WasteCategory` | Dependensi (`..>`) | `main` membuat `WasteCategory plastic` dan `WasteCategory paper`. |
| `Main` | `DepositLedger` | Dependensi (`..>`) | `main` membuat `new DepositLedger()` dan menambahkan setoran melalui `ledger.add(...)`. |
| `Main` | `Deposit` | Dependensi (`..>`) | `main` membuat 7 record `new Deposit(...)` untuk dimasukkan ke `ledger`. |
| `Main` | `ReportPeriod` | Dependensi (`..>`) | `main` membuat `new ReportPeriod(LocalDate.of(2026, 11, 1), LocalDate.of(2026, 11, 30))`. |
| `Main` | `ReportService` | Dependensi (`..>`) | `main` membuat `new ReportService(ledger)` dan memanggil `reports.reportRows(period)` serta `reports.dashboard(period, rows)`. |
| `Main` | `ReportRow` | Dependensi (`..>`) | `main` menyimpan hasil `List<ReportRow> rows = reports.reportRows(period)` untuk dicetak ke dashboard dan CSV. |
| `Main` | `CsvExporter` | Dependensi (`..>`) | `main` menginstansiasi `new CsvExporter().render(rows)`. |

---

## Lampiran: Alur Pemanggilan Lengkap (`Main` & File Pendukung)

### 1. File Pendukung (`WasteCategory.java`)
```java
public record WasteCategory(String label, int pricePerKg) {}
```

### 2. `Main.java` Sebelum Refactoring (`Dispensables/Latihan_Dispensables_Java/src/Main.java`)
```java
import java.time.LocalDate;
import java.util.List;

public final class Main {
    public static void main(String[] args) {
        Member nisa = new Member("M-01", "Nisa");
        Member bayu = new Member("M-02", "Bayu");
        WasteCategory plastic = new WasteCategory("Plastik", 2_000);
        WasteCategory paper = new WasteCategory("Kertas", 1_000);
        DepositLedger ledger = new DepositLedger();

        ledger.add(new Deposit(nisa, plastic, LocalDate.of(2026, 11, 1), 3, true, false));
        ledger.add(new Deposit(bayu, paper, LocalDate.of(2026, 11, 30), 4, true, false));
        ledger.add(new Deposit(bayu, plastic, LocalDate.of(2026, 11, 10), 2, false, false));
        ledger.add(new Deposit(nisa, paper, LocalDate.of(2026, 11, 15), 5, true, true));
        ledger.add(new Deposit(nisa, paper, LocalDate.of(2026, 11, 20), 0, true, false));
        ledger.add(new Deposit(nisa, plastic, LocalDate.of(2026, 10, 31), 2, true, false));
        ledger.add(new Deposit(bayu, paper, LocalDate.of(2026, 12, 1), 2, true, false));

        ReportPeriod period = new ReportPeriod(LocalDate.of(2026, 11, 1),
                LocalDate.of(2026, 11, 30));
        ReportService reports = new ReportService(ledger);
        List<ReportRow> rows = reports.reportRows(period);
        System.out.println(reports.dashboard(period, rows));
        System.out.println();
        System.out.println(new CsvExporter().export(rows));
    }
}
```

### 3. `Main.java` Sesudah Refactoring (`Dispensables/src/Main.java`)
```java
import java.time.LocalDate;
import java.util.List;

public final class Main {
    public static void main(String[] args) {
        Member nisa = new Member("M-01", "Nisa");
        Member bayu = new Member("M-02", "Bayu");
        WasteCategory plastic = new WasteCategory("Plastik", 2_000);
        WasteCategory paper = new WasteCategory("Kertas", 1_000);
        DepositLedger ledger = new DepositLedger();

        ledger.add(new Deposit(nisa, plastic, LocalDate.of(2026, 11, 1), 3, true, false));
        ledger.add(new Deposit(bayu, paper, LocalDate.of(2026, 11, 30), 4, true, false));
        ledger.add(new Deposit(bayu, plastic, LocalDate.of(2026, 11, 10), 2, false, false));
        ledger.add(new Deposit(nisa, paper, LocalDate.of(2026, 11, 15), 5, true, true));
        ledger.add(new Deposit(nisa, paper, LocalDate.of(2026, 11, 20), 0, true, false));
        ledger.add(new Deposit(nisa, plastic, LocalDate.of(2026, 10, 31), 2, true, false));
        ledger.add(new Deposit(bayu, paper, LocalDate.of(2026, 12, 1), 2, true, false));

        ReportPeriod period = new ReportPeriod(LocalDate.of(2026, 11, 1),
                LocalDate.of(2026, 11, 30));
        ReportService reports = new ReportService(ledger);
        List<ReportRow> rows = reports.reportRows(period);
        System.out.println(reports.dashboard(period, rows));
        System.out.println();
        System.out.println(new CsvExporter().render(rows));
    }
}
```
