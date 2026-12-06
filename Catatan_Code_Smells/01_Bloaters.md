# Code Smell: Bloaters

Ringkasan lengkap 5 faktor **Bloaters** berdasarkan materi `09 - Code Smell_ Bloaters.pdf`, beserta studi kasus nyata dari [`Bloaters/Latihan_Bloaters_Java/src`](../Bloaters/Latihan_Bloaters_Java/src) (sebelum *refactoring*) dan [`Bloaters/src`](../Bloaters/src) (sesudah *refactoring*).

---

## 1. Long Method

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi & Prinsip yang Dilanggar:** *Long Method* adalah *method* yang memiliki terlalu banyak baris kode (*lines of code*), umumnya lebih dari **10 baris**, karena menumpuk beberapa tugas atau level abstraksi yang berbeda dalam satu blok eksekusi. *Smell* ini melanggar **KISS** (*Keep It Simple, Stupid*) serta **SRP** (*Single Responsibility Principle*).
* **Syarat Detail MASUK (Terkena Bloater):**
  1. Jumlah baris di dalam tubuh *method* lebih dari 10 baris.
  2. Terdapat beberapa langkah logika terpisah (misalnya validasi input, kalkulasi/cek ketersediaan, lalu penyimpanan) yang masing-masing dapat dinamai sebagai sub-tugas tersendiri.
  3. Banyak variabel lokal sementara, percabangan bersarang, atau perulangan yang mencampur berbagai tanggung jawab.
* **Syarat Detail TIDAK MASUK (Aman / Pengecualian):**
  1. Panjang tubuh *method* $\le 10$ baris.
  2. Panjang *method* $> 10$ baris, tetapi berisi satu algoritma utuh yang tidak dapat dipecah tanpa merusak keterbacaan atau alur eksekusinya.
* **Resep Refactoring Utama:** **Extract Method**, **Replace Temp with Query**, **Introduce Parameter Object / Preserve Whole Object**, **Decompose Conditional**, **Replace Method with Method Object**.

### B. Contoh Kode Java yang MASUK (`Bloaters/Latihan_Bloaters_Java/src/LoanRequestService.java`)
```java
LoanRequest submitRequest(Student student, String equipmentCode, LocalDate submittedOn,
                          LocalDate startDate, LocalDate endDate, String purpose) {
    if (student == null || student.id().isBlank()) {
        throw new IllegalArgumentException("Peminjam wajib diisi.");
    }
    if (purpose == null || purpose.isBlank()) {
        throw new IllegalArgumentException("Tujuan peminjaman wajib diisi.");
    }
    if (startDate == null || endDate == null) {
        throw new IllegalArgumentException("Periode peminjaman wajib diisi.");
    }
    if (startDate.isBefore(submittedOn) || endDate.isBefore(startDate)) {
        throw new IllegalArgumentException("Periode peminjaman tidak valid.");
    }
    long loanDays = ChronoUnit.DAYS.between(startDate, endDate) + 1;
    if (loanDays > 7) {
        throw new IllegalArgumentException("Peminjaman maksimal tujuh hari.");
    }
    Equipment equipment = inventory.findEquipment(equipmentCode);
    if (!inventory.isAvailable(equipment, startDate, endDate)) {
        throw new IllegalArgumentException("Alat sudah dipesan pada periode tersebut.");
    }

    int id = repository.nextId();
    LoanRequest request = new LoanRequest(id, student, equipment, submittedOn,
            startDate, endDate, purpose.strip());
    repository.save(request);
    return request;
}
```
* **Analisis Pelanggaran:** `submitRequest` memiliki **26 baris** (di atas batas 10 baris) dan mencampur **3 tanggung jawab berbeda** sekaligus: validasi data pemohon/periode, pencarian & pengecekan ketersediaan alat di `Inventory`, serta pembuatan & penyimpanan `LoanRequest`.

### C. Kode Pembenarannya (`Bloaters/src/LoanRequestService.java`)
```java
LoanRequest submitRequest(String equiepmentCode, DetailLoanRequest detail) {
    validateDetail(detail);
    Equipment equipment = findAvailableEquipment(equiepmentCode, detail.period());

    return saveNewRequest(equipment, detail);
}

private void validateDetail(DetailLoanRequest detail){
    if (detail.student() == null || detail.student().id().isBlank()) {
        throw new IllegalArgumentException("Peminjam wajib diisi.");
    }
    if (detail.purpose() == null || detail.purpose().isBlank()) {
        throw new IllegalArgumentException("Tujuan peminjaman wajib diisi.");
    }
    if (detail.period().starDate().isBefore(detail.submittedOn())) {
        throw new IllegalArgumentException("Periode peminjaman tidak valid");
    }
    long loanDays = detail.period().days();
    if (loanDays > MAX_LOAN_DAYS) {
        throw new IllegalArgumentException("Peminjaman maksimal tujuh hari.");
    }
}

private Equipment findAvailableEquipment(String equipmentCode, DateRange period){
    Equipment equipment = inventory.findEquipment(equipmentCode);
    if (!inventory.isAvailable(equipment, period)) {
        throw new IllegalArgumentException("Alat sudah dipesan pada periode tersebut.");
    }

    return equipment;
}

private LoanRequest saveNewRequest(Equipment equipment, DetailLoanRequest detail){
    int id = repository.nextId();
    DetailLoanRequest cleanDetail = new DetailLoanRequest(detail.student(), detail.submittedOn(), detail.period(), detail.purpose().strip());
    LoanRequest request = new LoanRequest(id, equipment, cleanDetail);
    repository.save(request);
    return request;
}
```
* **Penjelasan Perubahan:** Melalui **Extract Method**, `submitRequest` disederhanakan menjadi **3 baris** pemanggilan sub-tugas (`validateDetail`, `findAvailableEquipment`, `saveNewRequest`). Validasi `null` dan urutan tanggal dipindahkan ke `DateRange`, dan angka `7` diganti konstanta `MAX_LOAN_DAYS`.

### D. Contoh Kode Java yang TIDAK MASUK (`Bloaters/src/Inventory.java`)
```java
boolean isAvailable(Equipment item, DateRange period) {
    for (Reservation reservation : reservations) {
        if (reservation.equipment().equals(item)
                && reservation.period().overlaps(period)) {
            return false;
        }
    }
    return true;
}
```
* **Analisis Kenapa Aman:** *Method* `isAvailable` hanya **8 baris** ($\le 10$ baris) dan fokus pada **satu tugas tunggal** (mengecek bentrok reservasi).

---

## 2. Large Class

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi & Prinsip yang Dilanggar:** *Large Class* (*God Class*) adalah *class* yang menumpuk terlalu banyak *field*, *method*, dan tanggung jawab di luar peran utamanya. Melanggar **KISS** dan **SRP**.
* **Syarat Detail MASUK (Terkena Bloater):**
  1. Terdapat dua atau lebih kelompok *field* dan *method* dalam satu *class* yang melayani peran bisnis berbeda.
  2. Perubahan pada satu aturan bisnis memaksa mengubah *class* yang juga mengurus alur transaksi utama.
* **Syarat Detail TIDAK MASUK (Aman / Pengecualian):**
  1. *Class* memiliki beberapa *method*, tetapi seluruhnya bekerja sama melayani **satu tanggung jawab tunggal yang kohesif**.
* **Resep Refactoring Utama:** **Extract Class**, **Extract Subclass**, **Extract Interface**, **Duplicate Observed Data**.

### B. Contoh Kode Java yang MASUK (`Bloaters/Latihan_Bloaters_Java/src/LoanRequestService.java`)
```java
public final class LoanRequestService {
    private final Inventory inventory;
    private final LoanRequestRepository repository;
    private final NotificationService notifications;

    LoanRequestService(Inventory inventory, LoanRequestRepository repository,
                       NotificationService notifications) {
        this.inventory = inventory;
        this.repository = repository;
        this.notifications = notifications;
    }

    // Kelompok 1: Alur pengajuan & persetujuan peminjaman
    LoanRequest submitRequest(Student student, String equipmentCode, LocalDate submittedOn,
                              LocalDate startDate, LocalDate endDate, String purpose) {
        if (student == null || student.id().isBlank()) {
            throw new IllegalArgumentException("Peminjam wajib diisi.");
        }
        if (purpose == null || purpose.isBlank()) {
            throw new IllegalArgumentException("Tujuan peminjaman wajib diisi.");
        }
        if (startDate == null || endDate == null) {
            throw new IllegalArgumentException("Periode peminjaman wajib diisi.");
        }
        if (startDate.isBefore(submittedOn) || endDate.isBefore(startDate)) {
            throw new IllegalArgumentException("Periode peminjaman tidak valid.");
        }
        long loanDays = ChronoUnit.DAYS.between(startDate, endDate) + 1;
        if (loanDays > 7) {
            throw new IllegalArgumentException("Peminjaman maksimal tujuh hari.");
        }
        Equipment equipment = inventory.findEquipment(equipmentCode);
        if (!inventory.isAvailable(equipment, startDate, endDate)) {
            throw new IllegalArgumentException("Alat sudah dipesan pada periode tersebut.");
        }

        int id = repository.nextId();
        LoanRequest request = new LoanRequest(id, student, equipment, submittedOn,
                startDate, endDate, purpose.strip());
        repository.save(request);
        return request;
    }

    LoanRequest findRequest(int requestId) {
        return repository.find(requestId);
    }

    boolean approveRequest(int requestId, String studentId, Equipment equipment,
                           LocalDate startDate, LocalDate endDate, String staffId) {
        LoanRequest request = repository.find(requestId);
        if (!request.student.id().equals(studentId) || !request.equipment.equals(equipment)
                || !request.startDate.equals(startDate) || !request.endDate.equals(endDate)) {
            throw new IllegalArgumentException("Data pengajuan tidak cocok.");
        }
        if (!"Menunggu Persetujuan".equals(request.status)
                || !inventory.isAvailable(equipment, startDate, endDate)) {
            return false;
        }

        inventory.reserve(requestId, equipment, startDate, endDate);
        request.markApproved(staffId);
        notifications.recordApproval(request);
        return true;
    }

    // Kelompok 2: Pembuatan & pemformatan laporan bulanan
    String generateMonthlySummary(YearMonth month) {
        List<LoanRequest> requests = selectRequestsForMonth(month);
        Map<String, Integer> totals = countRequestsByStatus(requests);
        return formatSummary(month, totals);
    }

    private List<LoanRequest> selectRequestsForMonth(YearMonth month) {
        return repository.all().stream()
                .filter(request -> YearMonth.from(request.submittedOn).equals(month))
                .toList();
    }

    private Map<String, Integer> countRequestsByStatus(List<LoanRequest> requests) {
        Map<String, Integer> totals = new LinkedHashMap<>();
        totals.put("Disetujui", 0);
        totals.put("Menunggu Persetujuan", 0);
        for (LoanRequest request : requests) {
            totals.merge(request.status, 1, Integer::sum);
        }
        return totals;
    }

    private String formatSummary(YearMonth month, Map<String, Integer> totals) {
        StringBuilder summary = new StringBuilder("Ringkasan " + month);
        totals.forEach((status, count) -> summary.append("\n").append(status)
                .append(" = ").append(count));
        return summary.toString();
    }
}

// Di LoanRequestController.java (memanggil laporan lewat LoanRequestService)
void showSummary(YearMonth month) {
    System.out.println(service.generateMonthlySummary(month));
}
```
* **Analisis Pelanggaran:** `LoanRequestService` mencampur **2 tanggung jawab berbeda**: mengelola alur pengajuan/persetujuan peminjaman **dan** menyusun laporan ringkasan bulanan.

### C. Kode Pembenarannya (`Bloaters/src/LoanSummaryReport.java`, `LoanRequestService.java`, `LoanRequestController.java`)
```java
// 1. LoanSummaryReport.java (Extract Class untuk laporan bulanan)
public class LoanSummaryReport {
    String generate(List<LoanRequest> allRequest, YearMonth month) {
        List<LoanRequest> requests = selectRequestsForMonth(allRequest, month);
        Map<LoanStatus, Integer> totals = countRequestsByStatus(requests);
        return formatSummary(month, totals);
    }

    private List<LoanRequest> selectRequestsForMonth(List<LoanRequest> allRequest, YearMonth month) {
        return allRequest.stream()
                .filter(request -> YearMonth.from(request.detail.submittedOn()).equals(month))
                .toList();
    }

    private Map<LoanStatus, Integer> countRequestsByStatus(List<LoanRequest> requests) {
        Map<LoanStatus, Integer> totals = new LinkedHashMap<>();
        totals.put(LoanStatus.APPROVED, 0);
        totals.put(LoanStatus.PENDING, 0);
        for (LoanRequest request : requests) {
            totals.merge(request.status, 1, Integer::sum);
        }
        return totals;
    }

    private String formatSummary(YearMonth month, Map<LoanStatus, Integer> totals) {
        StringBuilder summary = new StringBuilder("Ringkasan " + month);
        totals.forEach((status, count) -> summary.append("\n").append(status.label()));
        return summary.toString();
    }
}

// 2. LoanRequestService.java (bersih, hanya fokus pada transaksi peminjaman)
public final class LoanRequestService {
    private final Inventory inventory;
    private final LoanRequestRepository repository;
    private final NotificationService notifications;
    private static final int MAX_LOAN_DAYS = 7;

    LoanRequestService(Inventory inventory, LoanRequestRepository repository,
                       NotificationService notifications) {
        this.inventory = inventory;
        this.repository = repository;
        this.notifications = notifications;
    }

    LoanRequest submitRequest(String equiepmentCode, DetailLoanRequest detail) {
        validateDetail(detail);
        Equipment equipment = findAvailableEquipment(equiepmentCode, detail.period());

        return saveNewRequest(equipment, detail);
    }

    private void validateDetail(DetailLoanRequest detail){
        if (detail.student() == null || detail.student().id().isBlank()) {
            throw new IllegalArgumentException("Peminjam wajib diisi.");
        }
        if (detail.purpose() == null || detail.purpose().isBlank()) {
            throw new IllegalArgumentException("Tujuan peminjaman wajib diisi.");
        }
        if (detail.period().starDate().isBefore(detail.submittedOn())) {
            throw new IllegalArgumentException("Periode peminjaman tidak valid");
        }
        long loanDays = detail.period().days();
        if (loanDays > MAX_LOAN_DAYS) {
            throw new IllegalArgumentException("Peminjaman maksimal tujuh hari.");
        }
    }

    private Equipment findAvailableEquipment(String equipmentCode, DateRange period){
        Equipment equipment = inventory.findEquipment(equipmentCode);
        if (!inventory.isAvailable(equipment, period)) {
            throw new IllegalArgumentException("Alat sudah dipesan pada periode tersebut.");
        }

        return equipment;
    }

    private LoanRequest saveNewRequest(Equipment equipment, DetailLoanRequest detail){
        int id = repository.nextId();
        DetailLoanRequest cleanDetail = new DetailLoanRequest(detail.student(), detail.submittedOn(), detail.period(), detail.purpose().strip());
        LoanRequest request = new LoanRequest(id, equipment, cleanDetail);
        repository.save(request);
        return request;
    }

    LoanRequest findRequest(int requestId) {
        return repository.find(requestId);
    }

    boolean approveRequest(int requestId, String staffId) {
        LoanRequest request = repository.find(requestId);
        if (!request.isPending()
                || !inventory.isAvailable(request.equipment, request.detail.period())) {
            return false;
        }

        inventory.reserve(requestId, request.equipment, request.detail.period());
        request.markApproved(staffId);
        notifications.recordApproval(request);
        return true;
    }
}

// 3. LoanRequestController.java (memanggil summaryReport.generate)
void showSummary(YearMonth month) {
    System.out.println(summaryReport.generate(repository.all(), month));
}
```
* **Penjelasan Perubahan:** Menggunakan **Extract Class**, seluruh logika laporan bulanan dipindahkan ke `LoanSummaryReport.java`, dan `LoanRequestController` memanggil `summaryReport.generate(repository.all(), month)`.

### D. Contoh Kode Java yang TIDAK MASUK (`Bloaters/src/Inventory.java`)
```java
public final class Inventory {
    private final List<Equipment> equipment;
    private final List<Reservation> reservations = new ArrayList<>();

    Inventory(List<Equipment> equipment) {
        this.equipment = List.copyOf(equipment);
    }

    Equipment findEquipment(String code) {
        return equipment.stream().filter(item -> item.code().equals(code))
                .findFirst().orElseThrow(() -> new IllegalArgumentException("Alat tidak ditemukan."));
    }

    boolean isAvailable(Equipment item, DateRange period) {
        for (Reservation reservation : reservations) {
            if (reservation.equipment().equals(item)
                    && reservation.period().overlaps(period)) {
                return false;
            }
        }
        return true;
    }

    void reserve(int requestId, Equipment item, DateRange period) {
        reservations.add(new Reservation(requestId, item, period));
    }

    int reservationCount() {
        return reservations.size();
    }
}
```
* **Analisis Kenapa Aman:** Seluruh *method* di `Inventory` bekerja sama mengelola **satu domain tunggal yang kohesif** (daftar alat dan jadwal reservasinya).

---

## 3. Long Parameter List

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi & Prinsip yang Dilanggar:** *Long Parameter List* terjadi ketika sebuah *method* atau *constructor* mendeklarasikan **lebih dari 4 parameter** (5 parameter ke atas). Melanggar **KISS** dan **SRP**.
* **Syarat Detail MASUK (Terkena Bloater):** Jumlah parameter $> 4$.
* **Syarat Detail TIDAK MASUK (Aman / Pengecualian):** Jumlah parameter $\le 4$.
* **Resep Refactoring Utama:** **Introduce Parameter Object**, **Preserve Whole Object**, **Replace Parameter with Method Call**.

### B. Contoh Kode Java yang MASUK (`Bloaters/Latihan_Bloaters_Java/src`)
```java
// Di LoanRequestService.java (6 parameter)
LoanRequest submitRequest(Student student, String equipmentCode, LocalDate submittedOn,
                          LocalDate startDate, LocalDate endDate, String purpose) {
    if (student == null || student.id().isBlank()) {
        throw new IllegalArgumentException("Peminjam wajib diisi.");
    }
    if (purpose == null || purpose.isBlank()) {
        throw new IllegalArgumentException("Tujuan peminjaman wajib diisi.");
    }
    if (startDate == null || endDate == null) {
        throw new IllegalArgumentException("Periode peminjaman wajib diisi.");
    }
    if (startDate.isBefore(submittedOn) || endDate.isBefore(startDate)) {
        throw new IllegalArgumentException("Periode peminjaman tidak valid.");
    }
    long loanDays = ChronoUnit.DAYS.between(startDate, endDate) + 1;
    if (loanDays > 7) {
        throw new IllegalArgumentException("Peminjaman maksimal tujuh hari.");
    }
    Equipment equipment = inventory.findEquipment(equipmentCode);
    if (!inventory.isAvailable(equipment, startDate, endDate)) {
        throw new IllegalArgumentException("Alat sudah dipesan pada periode tersebut.");
    }

    int id = repository.nextId();
    LoanRequest request = new LoanRequest(id, student, equipment, submittedOn,
            startDate, endDate, purpose.strip());
    repository.save(request);
    return request;
}

// Di LoanRequestService.java (6 parameter)
boolean approveRequest(int requestId, String studentId, Equipment equipment,
                       LocalDate startDate, LocalDate endDate, String staffId) {
    LoanRequest request = repository.find(requestId);
    if (!request.student.id().equals(studentId) || !request.equipment.equals(equipment)
            || !request.startDate.equals(startDate) || !request.endDate.equals(endDate)) {
        throw new IllegalArgumentException("Data pengajuan tidak cocok.");
    }
    if (!"Menunggu Persetujuan".equals(request.status)
            || !inventory.isAvailable(equipment, startDate, endDate)) {
        return false;
    }
    inventory.reserve(requestId, equipment, startDate, endDate);
    request.markApproved(staffId);
    notifications.recordApproval(request);
    return true;
}

// Di LoanRequest.java (7 parameter)
LoanRequest(int id, Student student, Equipment equipment, LocalDate submittedOn,
            LocalDate startDate, LocalDate endDate, String purpose) {
    this.id = id;
    this.student = student;
    this.equipment = equipment;
    this.submittedOn = submittedOn;
    this.startDate = startDate;
    this.endDate = endDate;
    this.purpose = purpose;
}

// Di LoanRequestController.java (6 parameter)
int submit(Student student, String equipmentCode, LocalDate submittedOn,
           LocalDate startDate, LocalDate endDate, String purpose) {
    LoanRequest request = service.submitRequest(student, equipmentCode, submittedOn,
            startDate, endDate, purpose);
    System.out.printf("Pengajuan #%d (%s): %s%n", request.id, student.name(), request.status);
    return request.id;
}
```
* **Analisis Pelanggaran:** `submitRequest` (6 parameter), `approveRequest` (6 parameter), `LoanRequestController.submit` (6 parameter), dan constructor `LoanRequest` (7 parameter) seluruhnya melebihi batas 4 parameter.

### C. Kode Pembenarannya (`Bloaters/src`)
```java
// 1. Introduce Parameter Object -> DetailLoanRequest.java & DateRange.java
public record DetailLoanRequest(Student student, LocalDate submittedOn, DateRange period, String purpose) {}

// 2. LoanRequestService.java (6 parameter -> 2 parameter)
LoanRequest submitRequest(String equiepmentCode, DetailLoanRequest detail) {
    validateDetail(detail);
    Equipment equipment = findAvailableEquipment(equiepmentCode, detail.period());
    return saveNewRequest(equipment, detail);
}

boolean approveRequest(int requestId, String staffId) {
    LoanRequest request = repository.find(requestId);
    if (!request.isPending()
            || !inventory.isAvailable(request.equipment, request.detail.period())) {
        return false;
    }
    inventory.reserve(requestId, request.equipment, request.detail.period());
    request.markApproved(staffId);
    notifications.recordApproval(request);
    return true;
}

// 3. LoanRequest.java (7 parameter -> 3 parameter)
LoanRequest(int id, Equipment equipment, DetailLoanRequest detail) {
    this.id = id;
    this.equipment = equipment;
    this.detail = detail;
}

// 4. LoanRequestController.java (6 parameter -> 2 parameter)
int submit(String equipmentCode, DetailLoanRequest detail) {
    LoanRequest request = service.submitRequest(equipmentCode, detail);
    System.out.printf("Pengajuan #%d (%s): %s%n", request.id, detail.student().name(), request.status);
    return request.id;
}
```
* **Penjelasan Perubahan:** Melalui **Introduce Parameter Object**, parameter formulir dibungkus ke `DetailLoanRequest` & `DateRange`; pada `approveRequest`, parameter yang sudah ada di `LoanRequest` dihapus sehingga tersisa 2 parameter (`requestId`, `staffId`).

### D. Contoh Kode Java yang TIDAK MASUK (`Bloaters/src/Inventory.java`)
```java
void reserve(int requestId, Equipment item, DateRange period) {
    reservations.add(new Reservation(requestId, item, period));
}
```
* **Analisis Kenapa Aman:** Hanya memiliki **3 parameter** ($\le 4$ parameter).

---

## 4. Primitive Obsession

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi & Prinsip yang Dilanggar:** Penggunaan tipe primitif atau `String` mentah untuk merepresentasikan konsep domain yang seharusnya memiliki tipe, kontrak, atau aturan validasi tersendiri. Melanggar **KISS**, **SRP**, dan **DbC** (*Design by Contract*).
* **Syarat Detail MASUK:** Memakai `String`/`int` mentah untuk *type code*/status bercabang, atau menggabung data terstruktur ke satu `String`.
* **Syarat Detail TIDAK MASUK:** Tipe primitif/`String` dipakai untuk atribut deskriptif sederhana (`id`, `name`, `email`).
* **Resep Refactoring Utama:** **Replace Data Value with Object**, **Replace Type Code with Class / Enum**, **Replace Type Code with Subclasses / State-Strategy**, **Replace Array with Object**.

### B. Contoh Kode Java yang MASUK (`Bloaters/Latihan_Bloaters_Java/src`)
```java
// Di LoanRequest.java
String status = "Menunggu Persetujuan";

void markApproved(String staffId) {
    status = "Disetujui";
    approvedBy = staffId;
}

// Di LoanRequestService.java
if (!"Menunggu Persetujuan".equals(request.status)
        || !inventory.isAvailable(equipment, startDate, endDate)) {
    return false;
}

private Map<String, Integer> countRequestsByStatus(List<LoanRequest> requests) {
    Map<String, Integer> totals = new LinkedHashMap<>();
    totals.put("Disetujui", 0);
    totals.put("Menunggu Persetujuan", 0);
    for (LoanRequest request : requests) {
        totals.merge(request.status, 1, Integer::sum);
    }
    return totals;
}
```
* **Analisis Pelanggaran:** Status peminjaman memakai `String` mentah `"Menunggu Persetujuan"` dan `"Disetujui"` yang rawan *typo* dan tidak *type-safe*.

### C. Kode Pembenarannya (`Bloaters/src/LoanStatus.java`)
```java
public enum LoanStatus {
    PENDING("Menunggu Persetujuan"),
    APPROVED("Disetujui");

    private final String label;

    LoanStatus(String label){
        this.label = label;
    }

    public String label(){
        return label;
    }
}

// Di LoanRequest.java
LoanStatus status = LoanStatus.PENDING;

void markApproved(String staffId) {
    status = LoanStatus.APPROVED;
    approvedBy = staffId;
}

boolean isPending() {
    return status == LoanStatus.PENDING;
}

// Di LoanRequestService.java
if (!request.isPending()
        || !inventory.isAvailable(request.equipment, request.detail.period())) {
    return false;
}

// Di LoanSummaryReport.java
private Map<LoanStatus, Integer> countRequestsByStatus(List<LoanRequest> requests) {
    Map<LoanStatus, Integer> totals = new LinkedHashMap<>();
    totals.put(LoanStatus.APPROVED, 0);
    totals.put(LoanStatus.PENDING, 0);
    for (LoanRequest request : requests) {
        totals.merge(request.status, 1, Integer::sum);
    }
    return totals;
}
```
* **Penjelasan Perubahan:** Melalui **Replace Type Code with Enum**, `String status` diganti menjadi `LoanStatus`, pengecekan menjadi `request.isPending()`, dan laporan memakai `Map<LoanStatus, Integer>`.

### D. Contoh Kode Java yang TIDAK MASUK (`Bloaters/src/Student.java`)
```java
public record Student(String id, String name, String email) {}
```
* **Analisis Kenapa Aman:** `id` dan `name` menggunakan `String` sebagai atribut deskriptif sederhana, bukan *type code* bercabang.

---

## 5. Data Clumps

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi & Prinsip yang Dilanggar:** Sekelompok variabel yang saling terikat secara makna dan selalu muncul berulang bersama-sama di beberapa *class* atau parameter *method*. Melanggar **KISS** dan **SRP**.
* **Syarat Detail MASUK:** Minimal 2 variabel yang berkaitan erat muncul berulang secara bersamaan di lebih dari satu tempat.
* **Syarat Detail TIDAK MASUK:** Atribut hanya mendefinisikan satu entitas tunggal dan tidak diulang-ulang sebagai kelompok di banyak tempat.
* **Resep Refactoring Utama:** **Extract Class**, **Introduce Parameter Object**, **Preserve Whole Object**.

### B. Contoh Kode Java yang MASUK (`Bloaters/Latihan_Bloaters_Java/src`)
```java
// 1. Di LoanRequest.java
final LocalDate startDate;
final LocalDate endDate;

// 2. Di Reservation.java
public record Reservation(int requestId, Equipment equipment,
                          LocalDate startDate, LocalDate endDate) {}

// 3. Di Inventory.java
boolean isAvailable(Equipment item, LocalDate startDate, LocalDate endDate) {
    for (Reservation reservation : reservations) {
        if (reservation.equipment().equals(item)
                && !startDate.isAfter(reservation.endDate())
                && !endDate.isBefore(reservation.startDate())) {
            return false;
        }
    }
    return true;
}

void reserve(int requestId, Equipment item, LocalDate startDate, LocalDate endDate) {
    reservations.add(new Reservation(requestId, item, startDate, endDate));
}

// 4. Di LoanRequestService.java & LoanRequestController.java (juga mengulang startDate, endDate)
LoanRequest submitRequest(Student student, String equipmentCode, LocalDate submittedOn,
                          LocalDate startDate, LocalDate endDate, String purpose)
boolean approveRequest(int requestId, String studentId, Equipment equipment,
                       LocalDate startDate, LocalDate endDate, String staffId)
int submit(Student student, String equipmentCode, LocalDate submittedOn,
           LocalDate startDate, LocalDate endDate, String purpose)
```
* **Analisis Pelanggaran:** Pasangan `LocalDate startDate` dan `LocalDate endDate` selalu muncul berbarengan di `LoanRequest`, `Reservation`, `Inventory`, `LoanRequestService`, dan `LoanRequestController`.

### C. Kode Pembenarannya (`Bloaters/src/DateRange.java`)
```java
public record DateRange(LocalDate starDate, LocalDate endDate) {
    public DateRange{
        if (starDate == null || endDate == null) {
            throw new IllegalArgumentException("Periode peminjaman wajib diisi.");
        }
        if (endDate.isBefore(starDate)) {
            throw new IllegalArgumentException("Periode peminjaman tidak valid.");
        }
    }

    public boolean overlaps(DateRange other) {
        return !starDate.isAfter(other.endDate) && !endDate.isBefore(other.starDate);
    }

    public long days() {
        return ChronoUnit.DAYS.between(starDate, endDate) + 1;
    }
}

// DetailLoanRequest.java, Reservation.java & Inventory.java setelah memakai DateRange
public record DetailLoanRequest(Student student, LocalDate submittedOn, DateRange period, String purpose) {}
public record Reservation(int requestId, Equipment equipment, DateRange period) {}

boolean isAvailable(Equipment item, DateRange period) {
    for (Reservation reservation : reservations) {
        if (reservation.equipment().equals(item)
                && reservation.period().overlaps(period)) {
            return false;
        }
    }
    return true;
}

void reserve(int requestId, Equipment item, DateRange period) {
    reservations.add(new Reservation(requestId, item, period));
}
```
* **Penjelasan Perubahan:** Pasangan `startDate` dan `endDate` diekstrak menjadi `record DateRange` lengkap dengan validasi periode, `overlaps(...)`, dan `days()`.

### D. Contoh Kode Java yang TIDAK MASUK (`Bloaters/src/Student.java`)
```java
public record Student(String id, String name, String email) {}
```
* **Analisis Kenapa Aman:** `id`, `name`, dan `email` sudah langsung dibungkus di dalam satu entitas `Student` dan tidak dipecah-pecah lalu diulang bersama-sama sebagai parameter terpisah di banyak *class* lain.

---

## UML Hasil Refactoring (`Bloaters/src`)

Diagram berikut memodelkan seluruh **14 class/record/enum** hasil refactoring pada folder [`Bloaters/src`](../Bloaters/src) beserta ketergantungannya.

```mermaid
classDiagram
    class Equipment {
        <<record>>
        +String code
        +String name
    }

    class Student {
        <<record>>
        +String id
        +String name
        +String email
    }

    class DateRange {
        <<record>>
        +LocalDate starDate
        +LocalDate endDate
        +overlaps(DateRange other) boolean
        +days() long
    }

    class DetailLoanRequest {
        <<record>>
        +Student student
        +LocalDate submittedOn
        +DateRange period
        +String purpose
    }

    class LoanStatus {
        <<enumeration>>
        PENDING
        APPROVED
        -String label
        +label() String
    }

    class LoanRequest {
        ~int id
        ~Equipment equipment
        ~DetailLoanRequest detail
        ~LoanStatus status
        ~String approvedBy
        ~LoanRequest(int id, Equipment equipment, DetailLoanRequest detail)
        ~markApproved(String staffId) void
        ~isPending() boolean
    }

    class Reservation {
        <<record>>
        +int requestId
        +Equipment equipment
        +DateRange period
    }

    class Inventory {
        -List~Equipment~ equipment
        -List~Reservation~ reservations
        ~Inventory(List~Equipment~ equipment)
        ~findEquipment(String code) Equipment
        ~isAvailable(Equipment item, DateRange period) boolean
        ~reserve(int requestId, Equipment item, DateRange period) void
        ~reservationCount() int
    }

    class LoanRequestRepository {
        -Map~Integer, LoanRequest~ requests
        -int nextId
        ~nextId() int
        ~save(LoanRequest request) void
        ~find(int id) LoanRequest
        ~all() List~LoanRequest~
    }

    class NotificationService {
        -List~String~ outbox
        ~recordApproval(LoanRequest request) void
        ~outbox() List~String~
    }

    class LoanSummaryReport {
        ~generate(List~LoanRequest~ allRequest, YearMonth month) String
        -selectRequestsForMonth(List~LoanRequest~ allRequest, YearMonth month) List~LoanRequest~
        -countRequestsByStatus(List~LoanRequest~ requests) Map~LoanStatus, Integer~
        -formatSummary(YearMonth month, Map~LoanStatus, Integer~ totals) String
    }

    class LoanRequestService {
        -Inventory inventory
        -LoanRequestRepository repository
        -NotificationService notifications
        -int MAX_LOAN_DAYS$
        ~LoanRequestService(Inventory inventory, LoanRequestRepository repository, NotificationService notifications)
        ~submitRequest(String equiepmentCode, DetailLoanRequest detail) LoanRequest
        -validateDetail(DetailLoanRequest detail) void
        -findAvailableEquipment(String equipmentCode, DateRange period) Equipment
        -saveNewRequest(Equipment equipment, DetailLoanRequest detail) LoanRequest
        ~findRequest(int requestId) LoanRequest
        ~approveRequest(int requestId, String staffId) boolean
    }

    class LoanRequestController {
        -LoanRequestService service
        -LoanRequestRepository repository
        -LoanSummaryReport summaryReport
        ~LoanRequestController(LoanRequestService service, LoanRequestRepository repository, LoanSummaryReport summaryReport)
        ~submit(String equipmentCode, DetailLoanRequest detail) int
        ~approve(int requestId, String staffId) void
        ~showSummary(YearMonth month) void
    }

    class Main {
        +main(String[] args)$ void
    }

    DetailLoanRequest o-- Student
    DetailLoanRequest *-- DateRange
    LoanRequest o-- Equipment
    LoanRequest *-- DetailLoanRequest
    LoanRequest --> LoanStatus
    Reservation o-- Equipment
    Reservation *-- DateRange
    Inventory o-- Equipment
    Inventory *-- Reservation
    Inventory ..> DateRange
    LoanRequestRepository o-- LoanRequest
    NotificationService ..> LoanRequest
    LoanSummaryReport ..> LoanRequest
    LoanSummaryReport ..> LoanStatus
    LoanRequestService o-- Inventory
    LoanRequestService o-- LoanRequestRepository
    LoanRequestService o-- NotificationService
    LoanRequestService ..> LoanRequest
    LoanRequestService ..> DetailLoanRequest
    LoanRequestService ..> Equipment
    LoanRequestService ..> DateRange
    LoanRequestController o-- LoanRequestService
    LoanRequestController o-- LoanRequestRepository
    LoanRequestController o-- LoanSummaryReport
    LoanRequestController ..> DetailLoanRequest
    LoanRequestController ..> LoanRequest
    Main ..> Equipment
    Main ..> Inventory
    Main ..> LoanRequestRepository
    Main ..> NotificationService
    Main ..> LoanRequestService
    Main ..> LoanSummaryReport
    Main ..> LoanRequestController
    Main ..> Student
    Main ..> DateRange
    Main ..> DetailLoanRequest
```

### Penjelasan Relasi Antarkelas (`Bloaters/src`)

| Class | Berhubungan dengan | Jenis Relasi | Karena bagian kode |
|---|---|---|---|
| `DetailLoanRequest` | `Student` | Agregasi (`o--`) | Komponen record `DetailLoanRequest(Student student, ...)` membungkus objek `Student`. |
| `DetailLoanRequest` | `DateRange` | Komposisi (`*--`) | Komponen record `DetailLoanRequest(..., DateRange period, ...)` memiliki rentang tanggal `DateRange`. |
| `LoanRequest` | `Equipment` | Agregasi (`o--`) | Field `final Equipment equipment;` menyimpan referensi alat yang dipinjam. |
| `LoanRequest` | `DetailLoanRequest` | Komposisi (`*--`) | Field `final DetailLoanRequest detail;` menyimpan detail pengajuan peminjaman. |
| `LoanRequest` | `LoanStatus` | Asosiasi (`-->`) | Field `LoanStatus status = LoanStatus.PENDING;` serta `markApproved` dan `isPending()` memakai enum `LoanStatus`. |
| `Reservation` | `Equipment` | Agregasi (`o--`) | Komponen record `Reservation(int requestId, Equipment equipment, ...)` merujuk alat yang direservasi. |
| `Reservation` | `DateRange` | Komposisi (`*--`) | Komponen record `Reservation(..., DateRange period)` menyimpan periode reservasi. |
| `Inventory` | `Equipment` | Agregasi (`o--`) | Field `private final List<Equipment> equipment;` menyimpan daftar alat yang tersedia. |
| `Inventory` | `Reservation` | Komposisi (`*--`) | Field `private final List<Reservation> reservations = new ArrayList<>();` dan `reserve(...)` membuat `new Reservation(...)`. |
| `Inventory` | `DateRange` | Dependensi (`..>`) | `isAvailable(Equipment item, DateRange period)` memanggil `reservation.period().overlaps(period)` dan `reserve(...)` meneruskan `period`. |
| `LoanRequestRepository` | `LoanRequest` | Agregasi (`o--`) | Field `private final Map<Integer, LoanRequest> requests` menyimpan seluruh objek `LoanRequest`. |
| `NotificationService` | `LoanRequest` | Dependensi (`..>`) | `recordApproval(LoanRequest request)` membaca `request.detail.student().email()`, `request.id`, dan `request.equipment.name()`. |
| `LoanSummaryReport` | `LoanRequest` | Dependensi (`..>`) | `generate`, `selectRequestsForMonth`, dan `countRequestsByStatus` memproses parameter `List<LoanRequest>`. |
| `LoanSummaryReport` | `LoanStatus` | Dependensi (`..>`) | `countRequestsByStatus` membentuk `Map<LoanStatus, Integer>` dengan kunci `LoanStatus.APPROVED`/`PENDING`, dan `formatSummary` memanggil `status.label()`. |
| `LoanRequestService` | `Inventory` | Agregasi (`o--`) | Field `private final Inventory inventory;` dipakai pada `findAvailableEquipment(...)` dan `approveRequest(...)`. |
| `LoanRequestService` | `LoanRequestRepository` | Agregasi (`o--`) | Field `private final LoanRequestRepository repository;` dipakai pada `saveNewRequest`, `findRequest`, dan `approveRequest`. |
| `LoanRequestService` | `NotificationService` | Agregasi (`o--`) | Field `private final NotificationService notifications;` dipanggil di `approveRequest` melalui `notifications.recordApproval(request)`. |
| `LoanRequestService` | `LoanRequest` | Dependensi (`..>`) | `saveNewRequest` membuat `new LoanRequest(...)`, sedangkan `findRequest` dan `approveRequest` mengembalikan/memperbarui `LoanRequest`. |
| `LoanRequestService` | `DetailLoanRequest` | Dependensi (`..>`) | `submitRequest`, `validateDetail`, dan `saveNewRequest` menerima, memvalidasi, serta membentuk `cleanDetail`. |
| `LoanRequestService` | `Equipment` | Dependensi (`..>`) | `findAvailableEquipment` mengembalikan `Equipment` dan meneruskannya ke `saveNewRequest(equipment, detail)`. |
| `LoanRequestService` | `DateRange` | Dependensi (`..>`) | `findAvailableEquipment` dan `approveRequest` mengambil `detail.period()` (`DateRange`) untuk dicek/direservasi di `Inventory`. |
| `LoanRequestController` | `LoanRequestService` | Agregasi (`o--`) | Field `private final LoanRequestService service;` dipanggil oleh `submit`, `approve`. |
| `LoanRequestController` | `LoanRequestRepository` | Agregasi (`o--`) | Field `private final LoanRequestRepository repository;` dipanggil oleh `showSummary` melalui `repository.all()`. |
| `LoanRequestController` | `LoanSummaryReport` | Agregasi (`o--`) | Field `private final LoanSummaryReport summaryReport;` dipanggil oleh `showSummary` melalui `summaryReport.generate(...)`. |
| `LoanRequestController` | `DetailLoanRequest` | Dependensi (`..>`) | `submit(String equipmentCode, DetailLoanRequest detail)` meneruskan `detail` ke `service` dan membaca `detail.student().name()`. |
| `LoanRequestController` | `LoanRequest` | Dependensi (`..>`) | `submit` dan `approve` membaca `request.id`, `request.status`, dan `request.approvedBy` dari hasil `service`. |
| `Main` | `Equipment` | Dependensi (`..>`) | `main` membuat instance `new Equipment("CAM-01", "Kamera")` dan memanggil `camera.code()`. |
| `Main` | `Inventory` | Dependensi (`..>`) | `main` membuat `new Inventory(List.of(camera))` dan memanggil `inventory.reservationCount()`. |
| `Main` | `LoanRequestRepository` | Dependensi (`..>`) | `main` membuat `new LoanRequestRepository()` untuk diserahkan ke `service` dan `controller`. |
| `Main` | `NotificationService` | Dependensi (`..>`) | `main` membuat `new NotificationService()` dan membaca `notifications.outbox()`. |
| `Main` | `LoanRequestService` | Dependensi (`..>`) | `main` membuat `new LoanRequestService(inventory, repository, notifications)`. |
| `Main` | `LoanSummaryReport` | Dependensi (`..>`) | `main` membuat `new LoanSummaryReport()` untuk `controller`. |
| `Main` | `LoanRequestController` | Dependensi (`..>`) | `main` membuat `new LoanRequestController(...)` serta memanggil `submit`, `approve`, dan `showSummary`. |
| `Main` | `Student` | Dependensi (`..>`) | `main` membuat dua objek `Student` (`nisa` dan `bayu`). |
| `Main` | `DateRange` | Dependensi (`..>`) | `main` membuat `new DateRange(LocalDate.of(2026, 11, 26), LocalDate.of(2026, 11, 27))`. |
| `Main` | `DetailLoanRequest` | Dependensi (`..>`) | `main` membuat `new DetailLoanRequest(...)` sebagai argumen `controller.submit(...)`. |

---

## Lampiran: Alur Pemanggilan Lengkap (`Main` & File Pendukung)

Bagian ini melengkapi seluruh *class* yang ikut dipanggil saat aplikasi dijalankan (di luar bagian yang langsung diubah pada tiap *code smell*).

### 1. File Pendukung (`Equipment`, `Student`, `LoanRequestRepository`, `NotificationService`)
```java
// Equipment.java
public record Equipment(String code, String name) {}

// Student.java
public record Student(String id, String name, String email) {}

// LoanRequestRepository.java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public final class LoanRequestRepository {
    private final Map<Integer, LoanRequest> requests = new LinkedHashMap<>();
    private int nextId = 1;

    int nextId() { return nextId++; }
    void save(LoanRequest request) { requests.put(request.id, request); }

    LoanRequest find(int id) {
        LoanRequest request = requests.get(id);
        if (request == null) {
            throw new IllegalArgumentException("Pengajuan tidak ditemukan.");
        }
        return request;
    }

    List<LoanRequest> all() { return List.copyOf(requests.values()); }
}

// NotificationService.java (sesudah refactoring, membaca request.detail)
import java.util.ArrayList;
import java.util.List;

public final class NotificationService {
    private final List<String> outbox = new ArrayList<>();

    void recordApproval(LoanRequest request) {
        outbox.add(request.detail.student().email() + " | Pengajuan #" + request.id
                + " disetujui untuk " + request.equipment.name()
                + " (" + request.detail.period().starDate() + " s.d. " + request.detail.period().endDate() + ")");
    }

    List<String> outbox() { return List.copyOf(outbox); }
}
```

### 2. `Main.java` Sebelum Refactoring (`Bloaters/Latihan_Bloaters_Java/src/Main.java`)
```java
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.List;

public final class Main {
    public static void main(String[] args) {
        Equipment camera = new Equipment("CAM-01", "Kamera");
        Inventory inventory = new Inventory(List.of(camera));
        LoanRequestRepository repository = new LoanRequestRepository();
        NotificationService notifications = new NotificationService();
        LoanRequestService service = new LoanRequestService(inventory, repository, notifications);
        LoanRequestController controller = new LoanRequestController(service);

        Student nisa = new Student("M001", "Nisa", "nisa@example.com");
        Student bayu = new Student("M002", "Bayu", "bayu@example.com");
        LocalDate submittedOn = LocalDate.of(2026, 11, 23);
        LocalDate startDate = LocalDate.of(2026, 11, 26);
        LocalDate endDate = LocalDate.of(2026, 11, 27);

        int firstId = controller.submit(nisa, camera.code(), submittedOn,
                startDate, endDate, "Dokumentasi proyek");
        int secondId = controller.submit(bayu, camera.code(), submittedOn,
                startDate, endDate, "Praktikum multimedia");

        System.out.println("Reservasi sebelum persetujuan = " + inventory.reservationCount());
        controller.approve(firstId, "PET-01");
        controller.approve(secondId, "PET-01");
        System.out.println("Reservasi setelah persetujuan = " + inventory.reservationCount());
        System.out.println("Notifikasi persetujuan = " + notifications.outbox().size());
        notifications.outbox().forEach(System.out::println);
        controller.showSummary(YearMonth.from(submittedOn));
    }
}
```

### 3. `Main.java` Sesudah Refactoring (`Bloaters/src/Main.java`)
```java
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.List;

public final class Main {
    public static void main(String[] args) {
        Equipment camera = new Equipment("CAM-01", "Kamera");
        Inventory inventory = new Inventory(List.of(camera));
        LoanRequestRepository repository = new LoanRequestRepository();
        NotificationService notifications = new NotificationService();
        LoanRequestService service = new LoanRequestService(inventory, repository, notifications);
        LoanSummaryReport summaryReport = new LoanSummaryReport();
        LoanRequestController controller = new LoanRequestController(service, repository, summaryReport);

        Student nisa = new Student("M001", "Nisa", "nisa@example.com");
        Student bayu = new Student("M002", "Bayu", "bayu@example.com");
        LocalDate submittedOn = LocalDate.of(2026, 11, 23);
        DateRange period = new DateRange(LocalDate.of(2026, 11, 26), LocalDate.of(2026, 11, 27));

        int firstId = controller.submit(camera.code(), new DetailLoanRequest(nisa, submittedOn, period, "Dokumentasi Proyek"));
        int secondId = controller.submit(camera.code(), new DetailLoanRequest(bayu, submittedOn, period, "Praktikum Multimedia"));

        System.out.println("Reservasi sebelum persetujuan = " + inventory.reservationCount());
        controller.approve(firstId, "PET-01");
        controller.approve(secondId, "PET-01");
        System.out.println("Reservasi setelah persetujuan = " + inventory.reservationCount());
        System.out.println("Notifikasi persetujuan = " + notifications.outbox().size());
        notifications.outbox().forEach(System.out::println);
        controller.showSummary(YearMonth.from(submittedOn));
    }
}
```
