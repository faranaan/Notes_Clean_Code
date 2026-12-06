# Code Smell: Object-Orientation Abusers (OOA)

Ringkasan lengkap 4 faktor **Object-Orientation Abusers** berdasarkan materi `10 - Code Smell - Object Orientation Abusers.pdf`, beserta studi kasus nyata dari [`OOA/Latihan_OOA_Java/src`](../OOA/Latihan_OOA_Java/src) (sebelum *refactoring*) dan [`OOA/src`](../OOA/src) (sesudah *refactoring*).

---

## 1. Alternative Classes with Different Interfaces

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika terdapat **dua atau lebih *class* yang melakukan fungsionalitas yang sama persis**, tetapi memiliki **nama *method*, tanda tangan (*signature*), atau urutan parameter yang berbeda**, sehingga kode klien tidak dapat memperlakukan keduanya secara seragam lewat polimorfisme.
* **Syarat Detail MASUK (Terkena OO Abuser):**
  1. Ada minimal dua *class* berbeda yang tujuan dan perilakunya serupa.
  2. Kedua *class* tidak mengimplementasikan *interface* maupun *superclass* yang sama sehingga pemanggil harus menulis logika terpisah untuk masing-masing *class*.
* **Syarat Detail TIDAK MASUK (Aman / Pengecualian):**
  1. Dua *class* memiliki fungsi yang sama dan **sudah mengimplementasikan satu kontrak *interface* atau *abstract superclass* yang seragam** dengan nama *method* dan parameter yang identik.
  2. Dua *class* memang memiliki tanggung jawab bisnis yang berbeda secara mendasar.
* **Resep Refactoring Utama:** **Rename Methods**, **Move Method / Add Parameter / Parameterize Method**, **Extract Superclass**, atau hapus *class* yang tidak diperlukan.

### B. Contoh Kode Java yang MASUK (`OOA/Latihan_OOA_Java/src`)
```java
// EmailNotifier.java
public final class EmailNotifier {
    String sendEmail(String address, String subject, String body) {
        return "Email ke " + address + " | " + subject + " | " + body;
    }
}

// SmsNotifier.java
public final class SmsNotifier {
    String deliver(String message, String phoneNumber) {
        return "SMS ke " + phoneNumber + " | " + message;
    }
}

// Akibatnya di DispatchService.java harus dipanggil berbeda:
private String notifyRecipient(Order order) {
    if ("EMAIL".equals(order.channel())) {
        return email.sendEmail(order.contact(), "Status pengiriman", trackingMessage);
    }
    return sms.deliver("Status pengiriman | " + trackingMessage, order.contact());
}
```
* **Analisis Pelanggaran:** `EmailNotifier` dan `SmsNotifier` sama-sama mengirim notifikasi, tetapi nama *method*-nya berbeda (`sendEmail` vs `deliver`), jumlah parameternya berbeda (3 vs 2), dan urutan parameternya terbalik.

### C. Kode Pembenarannya (`OOA/src`)
```java
// Notifier.java
public interface Notifier {
    String deliver(String destination, String subject, String message);
}

// EmailNotifier.java
public final class EmailNotifier implements Notifier {
    @Override 
    public String deliver(String destination, String subject, String message) {
        return "Email ke " + destination + " | " + subject + " | " + message;
    }
}

// SmsNotifier.java
public final class SmsNotifier implements Notifier {
    public String deliver(String destination, String subject, String message) {
        return "SMS ke " + destination + " | " + subject + " | " + message;
    }
}

// DispatchService.java (field & constructor ikut berubah memakai tipe interface Notifier)
private final Notifier email;
private final Notifier sms;

DispatchService(RateCalculator rates, DeliveryPromise promises,
                Notifier email, Notifier sms) {
    this.rates = rates;
    this.promises = promises;
    this.email = email;
    this.sms = sms;
}

private String notifyRecipient(Order order, String trackingMessage) {
    Notifier notifier = "EMAIL".equals(order.channel()) ? email : sms;
    return notifier.deliver(order.contact(), "Status pengiriman", trackingMessage);
}
```
* **Penjelasan Perubahan:** Nama *method* dan daftar parameter disamakan menjadi `deliver(String destination, String subject, String message)` di bawah *interface* `Notifier`, sehingga `DispatchService` dapat memanggil keduanya secara polimorfik.

### D. Contoh Kode Java yang TIDAK MASUK (`OOA/src`)
```java
public final class RegulerTypeDelivery implements DeliveryType {
    @Override public String label() { return "REGULAR"; }
    @Override public int calculateFee(Parcel parcel) { return 8_000 + 2_000 * parcel.weightKg(); }
    @Override public int estimateHours() { return 24; }
}

public final class ExpressTypeDelivery implements DeliveryType {
    @Override public String label() { return "EXPRESS"; }
    @Override public int calculateFee(Parcel parcel) { return 15_000 + 4_000 * parcel.weightKg(); }
    @Override public int estimateHours() { return 4; }
}
```
* **Analisis Kenapa Aman:** Keduanya **sudah memakai kontrak yang identik** lewat *interface* `DeliveryType`.

---

## 2. Refused Bequest

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika *subclass* mewarisi *method* atau *field* dari *superclass* yang tidak relevan dengan sifatnya, sehingga terpaksa menolak warisan tersebut (melanggar *Liskov Substitution Principle*).
* **Syarat Detail MASUK:** *Subclass* mewarisi *method* yang tidak sesuai dengan sifat aslinya dan meng-`@Override` hanya untuk mengosongkan atau melempar `UnsupportedOperationException`.
* **Syarat Detail TIDAK MASUK:** *Superclass* hanya mendefinisikan kontrak/perilaku umum yang benar-benar dimiliki oleh seluruh *subclass*-nya.
* **Resep Refactoring Utama:** **Replace Inheritance with Delegation**, **Extract Superclass**, atau **Push Down Method**.

### B. Contoh Kode Java yang MASUK (`OOA/Latihan_OOA_Java/src`)
```java
// DispatchVehicle.java
public abstract class DispatchVehicle {
    abstract void refuel(int liters);
    abstract String dispatch(Parcel parcel);
}

// DeliveryBicycle.java
public final class DeliveryBicycle extends DispatchVehicle {
    @Override
    void refuel(int liters) {
        throw new UnsupportedOperationException("Sepeda tidak menggunakan bahan bakar.");
    }

    @Override
    String dispatch(Parcel parcel) {
        return parcel.id() + " berangkat dengan sepeda";
    }
}

// DeliveryVan.java (memang menggunakan refuel)
public final class DeliveryVan extends DispatchVehicle {
    private int fuelLiters;

    @Override
    void refuel(int liters) {
        if (liters < 1) {
            throw new IllegalArgumentException("Jumlah bahan bakar harus positif.");
        }
        fuelLiters += liters;
    }

    @Override
    String dispatch(Parcel parcel) {
        if (fuelLiters == 0) {
            throw new IllegalStateException("Van kehabisan bahan bakar.");
        }
        fuelLiters--;
        return parcel.id() + " berangkat dengan van";
    }
}
```
* **Analisis Pelanggaran:** `DispatchVehicle` memaksakan kontrak `refuel(int liters)`, sehingga `DeliveryBicycle` terpaksa menolaknya dengan melempar `UnsupportedOperationException`.

### C. Kode Pembenarannya (`OOA/src`)
```java
// DispatchVehicle.java
public abstract class DispatchVehicle {
    abstract String dispatch(Parcel parcel);
}

// DeliveryBicycle.java
public final class DeliveryBicycle extends DispatchVehicle {
    @Override
    String dispatch(Parcel parcel) {
        return parcel.id() + " berangkat dengan sepeda";
    }
}

// DeliveryVan.java (refuel hanya ada di DeliveryVan)
public final class DeliveryVan extends DispatchVehicle {
    private int fuelLiters;

    void refuel(int liters) {
        if (liters < 1) {
            throw new IllegalArgumentException("Jumlah bahan bakar harus positif.");
        }
        fuelLiters += liters;
    }

    @Override
    String dispatch(Parcel parcel) {
        if (fuelLiters == 0) {
            throw new IllegalStateException("Van kehabisan bahan bakar.");
        }
        fuelLiters--;
        return parcel.id() + " berangkat dengan van";
    }
}
```
* **Penjelasan Perubahan:** `refuel(int liters)` dihapus dari `DispatchVehicle` dan hanya dimiliki oleh `DeliveryVan`, sehingga `DeliveryBicycle` tidak lagi mewarisi *method* yang harus ditolak.

### D. Contoh Kode Java yang TIDAK MASUK (`OOA/src`)
```java
public abstract class DispatchVehicle {
    abstract String dispatch(Parcel parcel);
}
```
* **Analisis Kenapa Aman:** Baik `DeliveryBicycle` maupun `DeliveryVan` benar-benar merupakan kendaraan pengiriman (*is-a*) dan sama-sama menjalankan `dispatch(Parcel)` tanpa ada warisan yang ditolak.

---

## 3. Switch Statement

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** Terjadi ketika kode memakai `switch` atau `if-else if` berdasarkan kode tipe/*type code* di beberapa tempat berbeda untuk menentukan perilaku, alih-alih memakai **polimorfisme**.
* **Syarat Detail MASUK:** Blok `switch` berdasarkan konstanta tipe (`"REGULAR"`, `"EXPRESS"`) berulang di beberapa *class*/*method* berbeda.
* **Syarat Detail TIDAK MASUK:** Percabangan `if` sederhana untuk validasi nilai/state biasa (*guard clause*), bukan menggantikan hierarki *class*.
* **Resep Refactoring Utama:** **Replace Type Code with Subclasses / State / Strategy**, **Replace Conditional with Polymorphism**, **Introduce Null Object**.

### B. Contoh Kode Java yang MASUK (`OOA/Latihan_OOA_Java/src`)
```java
// Order.java (masih menggunakan String deliveryType)
public record Order(Parcel parcel, String deliveryType, String contact, String channel) {}

// RateCalculator.java
public final class RateCalculator {
    int calculate(Order order) {
        int weight = order.parcel().weightKg();
        return switch (order.deliveryType()) {
            case "REGULAR" -> 8_000 + 2_000 * weight;
            case "EXPRESS" -> 15_000 + 4_000 * weight;
            default -> throw new IllegalArgumentException("Jenis pengiriman tidak dikenal.");
        };
    }
}

// DeliveryPromise.java
public final class DeliveryPromise {
    int estimateHours(Order order) {
        return switch (order.deliveryType()) {
            case "REGULAR" -> 24;
            case "EXPRESS" -> 4;
            default -> throw new IllegalArgumentException("Jenis pengiriman tidak dikenal.");
        };
    }
}
```
* **Analisis Pelanggaran:** `RateCalculator` dan `DeliveryPromise` sama-sama mengulang `switch (order.deliveryType())` untuk `"REGULAR"` dan `"EXPRESS"`.

### C. Kode Pembenarannya (`OOA/src`)
```java
// DeliveryType.java
public interface DeliveryType {
    String label();
    int calculateFee(Parcel parcel);
    int estimateHours();
}

// RegulerTypeDelivery.java
public final class RegulerTypeDelivery implements DeliveryType {
    @Override
    public String label() {
        return "REGULAR";
    }

    @Override
    public int calculateFee(Parcel parcel) {
        return 8_000 + 2_000 * parcel.weightKg();
    }

    @Override
    public int estimateHours() {
        return 24;
    }
}

// ExpressTypeDelivery.java
public final class ExpressTypeDelivery implements DeliveryType {
    @Override
    public String label() {
        return "EXPRESS";
    }

    @Override
    public int calculateFee(Parcel parcel) {
        return 15_000 + 4_000 * parcel.weightKg();
    }

    @Override
    public int estimateHours() {
        return 4;
    }
}

// Order.java (menggunakan tipe DeliveryType, bukan String)
public record Order(Parcel parcel, DeliveryType deliveryType, String contact, String channel) {}

// Order.java (masih menggunakan String deliveryType)
public record Order(Parcel parcel, String deliveryType, String contact, String channel) {}

// RateCalculator.java
public final class RateCalculator {
    int calculate(Order order) {
        return order.deliveryType().calculateFee(order.parcel());
    }
}

// DeliveryPromise.java
public final class DeliveryPromise {
    int estimateHours(Order order) {
        return order.deliveryType().estimateHours();
    }
}
```
* **Penjelasan Perubahan:** Menggunakan **Replace Conditional with Polymorphism**, kode tipe `String` diganti menjadi *interface* `DeliveryType` (`RegulerTypeDelivery` & `ExpressTypeDelivery`), sehingga blok `switch` di `RateCalculator` dan `DeliveryPromise` hilang total.

### D. Contoh Kode Java yang TIDAK MASUK (`OOA/src/DeliveryVan.java`)
```java
void refuel(int liters) {
    if (liters < 1) {
        throw new IllegalArgumentException("Jumlah bahan bakar harus positif.");
    }
    fuelLiters += liters;
}
```
* **Analisis Kenapa Aman:** `if (liters < 1)` adalah validasi batas angka (*guard clause*), bukan percabangan berbasis tipe objek pengganti polimorfisme.

---

## 4. Temporary Field

### A. Penjelasan Detail & Syarat-Syarat Detail
* **Definisi:** *Field* di level *class* yang **hanya diisi dan dipakai sementara selama satu proses/method berjalan**, sedangkan di luar proses tersebut nilainya kosong (`null` / tidak bermakna).
* **Syarat Detail MASUK:** *Field* di level *class* hanya diisi satu *method* untuk diteruskan ke *method* pembantu lain agar tidak perlu mengoper parameter.
* **Syarat Detail TIDAK MASUK:** *Field* merupakan dependensi atau state permanen objek, atau nilai sementara disimpan sebagai variabel lokal di dalam *method*.
* **Resep Refactoring Utama:** Ubah menjadi variabel lokal + oper sebagai parameter (atau **Extract Class** / **Introduce Null Object** bila kompleks).

### B. Contoh Kode Java yang MASUK (`OOA/Latihan_OOA_Java/src/DispatchService.java`)
```java
public final class DispatchService {
    private final RateCalculator rates;
    private final DeliveryPromise promises;
    private final EmailNotifier email;
    private final SmsNotifier sms;
    private String trackingMessage; // <-- Temporary Field

    void process(Order order, DispatchVehicle vehicle) {
        int fee = rates.calculate(order);
        int hours = promises.estimateHours(order);
        String departure = vehicle.dispatch(order.parcel());

        trackingMessage = order.parcel().id() + " | " + order.deliveryType()
                + " | Rp" + fee + " | estimasi " + hours + " jam";
        System.out.println(departure);
        System.out.println(notifyRecipient(order));
    }

    private String notifyRecipient(Order order) {
        if ("EMAIL".equals(order.channel())) {
            return email.sendEmail(order.contact(), "Status pengiriman", trackingMessage);
        }
        return sms.deliver("Status pengiriman | " + trackingMessage, order.contact());
    }
}
```
* **Analisis Pelanggaran:** `private String trackingMessage;` disimpan sebagai *field* milik `DispatchService`, padahal hanya aktif sesaat selama `process(...)` berjalan.

### C. Kode Pembenarannya (`OOA/src/DispatchService.java`)
```java
public final class DispatchService {
    private final RateCalculator rates;
    private final DeliveryPromise promises;
    private final Notifier email;
    private final Notifier sms;

    DispatchService(RateCalculator rates, DeliveryPromise promises,
                    Notifier email, Notifier sms) {
        this.rates = rates;
        this.promises = promises;
        this.email = email;
        this.sms = sms;
    }

    void process(Order order, DispatchVehicle vehicle) {
        int fee = rates.calculate(order);
        int hours = promises.estimateHours(order);
        String departure = vehicle.dispatch(order.parcel());

        String trackingMessage = order.parcel().id() + " | " + order.deliveryType().label()
                + " | Rp" + fee + " | estimasi " + hours + " jam";
        System.out.println(departure);
        System.out.println(notifyRecipient(order, trackingMessage));
    }

    private String notifyRecipient(Order order, String trackingMessage) {
        Notifier notifier = "EMAIL".equals(order.channel()) ? email : sms;
        return notifier.deliver(order.contact(), "Status pengiriman", trackingMessage);
    }
}
```
* **Penjelasan Perubahan:** *Field* `trackingMessage` dihapus, dijadikan **variabel lokal** di `process(...)`, lalu dikirim sebagai parameter ke `notifyRecipient(Order order, String trackingMessage)`.

### D. Contoh Kode Java yang TIDAK MASUK (`OOA/src/DeliveryVan.java`)
```java
public final class DeliveryVan extends DispatchVehicle {
    private int fuelLiters;

    void refuel(int liters) {
        if (liters < 1) {
            throw new IllegalArgumentException("Jumlah bahan bakar harus positif.");
        }
        fuelLiters += liters;
    }

    @Override
    String dispatch(Parcel parcel) {
        if (fuelLiters == 0) {
            throw new IllegalStateException("Van kehabisan bahan bakar.");
        }
        fuelLiters--;
        return parcel.id() + " berangkat dengan van";
    }
}
```
* **Analisis Kenapa Aman:** `fuelLiters` adalah **state permanen** milik objek van yang terus dipakai lintas pemanggilan `refuel()` dan `dispatch()`.

---

## Lampiran: Alur Pemanggilan Lengkap (`Main` & File Pendukung)

### 1. File Pendukung (`Parcel.java`)
```java
public record Parcel(String id, int weightKg) {
    public Parcel {
        if (weightKg < 1) {
            throw new IllegalArgumentException("Berat paket minimal 1 kg.");
        }
    }
}
```

### 2. `Main.java` Sebelum Refactoring (`OOA/Latihan_OOA_Java/src/Main.java`)
```java
public final class Main {
    public static void main(String[] args) {
        DispatchService service = new DispatchService(new RateCalculator(),
                new DeliveryPromise(), new EmailNotifier(), new SmsNotifier());

        DispatchVehicle bicycle = new DeliveryBicycle();
        DeliveryVan van = new DeliveryVan();
        van.refuel(2);

        Order regular = new Order(new Parcel("PK-101", 2),
                "REGULAR", "nisa@example.com", "EMAIL");
        Order express = new Order(new Parcel("PK-102", 3),
                "EXPRESS", "081234567890", "SMS");

        service.process(regular, bicycle);
        service.process(express, van);
    }
}
```

### 3. `Main.java` Sesudah Refactoring (`OOA/src/Main.java`)
```java
public final class Main {
    public static void main(String[] args) {
        DispatchService service = new DispatchService(new RateCalculator(),
                new DeliveryPromise(), new EmailNotifier(), new SmsNotifier());

        DispatchVehicle bicycle = new DeliveryBicycle();
        DeliveryVan van = new DeliveryVan();
        van.refuel(2);

        Order regular = new Order(new Parcel("PK-101", 2),
                new RegulerTypeDelivery(), "nisa@example.com", "EMAIL");
        Order express = new Order(new Parcel("PK-102", 3),
                new ExpressTypeDelivery(), "081234567890", "SMS");

        service.process(regular, bicycle);
        service.process(express, van);
    }
}
```
