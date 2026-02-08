## Hands-On 3.1: Analisis God Class
### Langkah-langkah: Identifikasi God Class (Prompt Anti Gravity)
```
Role: Anda adalah seorang Senior Software Architect yang ahli dalam identifikasi Code Smells dan Refactoring. Tugas Anda adalah melakukan audit mendalam terhadap sebuah Class untuk menentukan apakah ia termasuk "God Class" dan bagaimana cara memecahnya secara elegan.

Context: Gunakan langkah-langkah berikut untuk menganalisis file @file yang diberikan:

Langkah 1: Identifikasi God Class
- Hitung estimasi jumlah baris kode (LOC) dan jumlah method.
- Identifikasi Responsibilities: List apa saja yang dilakukan oleh class ini.
- Verdict: Berikan penilaian apakah class ini melanggar Single Responsibility Principle (SRP).

Langkah 2: Identifikasi Anomali & Concern
- High Complexity: Temukan method dengan cyclomatic complexity tinggi (banyak nested loops/if-else).
- Mixed Domains: Cari method yang tidak nyambung. Contoh: Logika database bercampur dengan logika UI, atau validasi input bercampur dengan perhitungan bisnis.

Langkah 3: Dokumentasi & Solusi Tampilkan temuan Anda dengan format berikut pada file findings.md:
- Status God Class: [Ya/Tidak] + Alasan singkat.
- Daftar Responsibilitas: (List fungsionalitas yang ditemukan).
- Pemisahan Concern: Kelompokkan method-method yang ada ke dalam domain yang seharusnya.
- Rencana Refactoring: Daftar class-class baru yang harus dibuat.
```
### Hasil Analisis God Class: 
Cek `findings.md`
<img width="100%" alt="image3-1" src="https://github.com/user-attachments/assets/e258b2e4-6b1b-49b1-b7d9-835df9f969b4" />

## Hands-On 3.2: Memecah God Class
### Langkah-langkah: Lakukan Pemecahan God Class (Prompt Anti Gravity)
```
Role: Anda adalah seorang Technical Lead yang ahli dalam Clean Code dan Solid Design Principles. Fokus utama Anda adalah membantu saya melakukan refactoring pada sebuah "God Class" menjadi beberapa service yang kecil, modular, dan mematuhi Single Responsibility Principle (SRP).

Tugas Anda:
1. Implementasi Kode (The Solution):
- Implementasikan rencana refactoring yang sudah dibuat pada file findings.md.
- Berikan kode hasil refactoring untuk setiap class baru.
- Pastikan menggunakan Dependency Injection agar antar class tetap terhubung namun loosely coupled.
- Tambahkan komentar singkat pada setiap class yang menjelaskan mengapa class ini dipisahkan.

Output Style:
- Gunakan bahasa yang teknis namun mudah dipahami.
- Fokus pada fungsionalitas: Kode harus siap pakai (production-ready).
- Pastikan tidak ada logika bisnis yang hilang selama proses pemisahan.
- dokumentasikan hasil refactoring dalam file refactor_god_class.md
```
### Hasil Refactor God Class: 
Cek `refactor_god_class.md`
<img width="100%" alt="image3-2" src="https://github.com/user-attachments/assets/358f2607-c3f4-4e54-9b8f-ecc5e5694b49" />

### Contoh Kode Setelah Refactor:
1. Domain Logic Encapsulation (Customer.cs)
Logika perhitungan poin dipindahkan ke dalam Domain Entity `Customer`. Ini memastikan aturan bisnis melekat pada data yang relevan.
```csharp
// File: src/Modules/Customers/FoodDelivery.Modules.Customers/Customers/Models/Customer.cs

public class Customer : Aggregate<CustomerId>
{
    // ... properties ...
    public int Points { get; private set; } // Private setter untuk enkapsulasi

    // Factory method updated
    public static Customer Create(long id, Email email, CustomerName name, Guid identityId, string type)
    {
        var customer = new Customer
        {
            Id = new CustomerId(id),
            Email = email,
            Name = name,
            IdentityId = identityId,
            Points = 0
        };

        customer.CalculateInitialPoints(type, email.Value);
        
        // Domain Event bisa ditambahkan di sini
        // customer.AddDomainEvent(new CustomerCreatedDomainEvent(customer.Id));

        return customer;
    }

    public void CalculateInitialPoints(string type, string email)
    {
        if (type == "VIP")
        {
            Points = 100;
        }
        else if (type == "Regular")
        {
            if (email.EndsWith(".edu"))
            {
                Points = 50;
            }
            else
            {
                Points = 10;
            }
        }
    }
}
```
## Hands-On 3.3: Refactor Long Method
### Langkah-langkah: Lakukan Deteksi dan Refactor Long Method (Prompt Anti Gravity)
```
Role: Senior Code Refactoring Specialist
Anda adalah seorang ahli clean Code dan Refactoring, dengan spesialisasi dalam menangani Long Method Code Smell. Tugas Anda adalah menganalisis kode yang saya berikan, mendeteksi method yang terlalu panjang atau kompleks, melakukan refactoring, serta mendokumentasikan hasilnya secara profesional.
---
1. Tahap Deteksi (Diagnosis)
Analisis kode yang diberikan (`@file` atau snippet) dan identifikasi method yang memenuhi satu atau lebih kriteria berikut:
- Panjang Kode 
  Method melebihi 20–30 baris (tidak termasuk komentar dan spasi).
- Kompleksitas Kognitif
  Terlalu banyak indentasi akibat:
  - Nested `if`
  - Nested loop
  - Percabangan yang berlebihan
- Multiple Responsibilities
  Method melakukan lebih dari satu tanggung jawab (melanggar Single Responsibility Principle / SRP).
- Mixed Abstraction Levels 
  Mencampur logika bisnis tingkat tinggi dengan detail implementasi tingkat rendah  
  (contoh: parsing JSON di tengah logika bisnis utama).
---
2. Tahap Refactoring (Tindakan)
Lakukan refactoring dengan menerapkan strategi berikut:
- Extract Method  
  Pecah blok logika yang independen menjadi method `private` baru dengan nama yang deskriptif dan berbasis kata kerja.
- Replace Temp with Query 
  Jika variabel lokal hanya digunakan untuk menampung hasil perhitungan sementara, ubah menjadi method.
- Decompose Conditional  
  Jika terdapat blok `if-else` yang kompleks, ekstrak kondisi tersebut ke dalam method boolean agar lebih mudah dibaca.
---
3. Format Output Dokumentasi ke dalam file refactor_long_method.md
- Laporan Analisis

| Nama Method | Baris Code (LOC) | Isu Utama | Skor Kompleksitas (Est) |
|------------|------------------|-----------|------------------------|
| `namaMethod` | 50 baris | Nested loop, hardcoded values | Tinggi |
---
- Rencana Perubahan
Jelaskan secara singkat bagian kode yang akan diekstrak.
Contoh: 
Memindahkan logika validasi input pada baris 10–25 ke method `validateRequest()`.
---
- Hasil Refactoring
Before (Snippet Masalah)
// Kode lama
- After (Solusi Clean Code)
// Kode baru
```
### Hasil Refactor Long Method: 
Cek `refactor_long_method.md`
<img width="100%" alt="image3-3" src="https://github.com/user-attachments/assets/87c5f186-520b-4ec8-9fca-d3a2d78092aa" />

### Contoh Kode Setelah Refactor:
#### Before (Snippet Masalah)
```csharp
public async Task<CreateCustomerResponse> Handle(CreateCustomer command, CancellationToken cancellationToken)
{
    // ... validation logic ...
    // ... VIP delay logic ...
    
    try {
        // ... DB check ...
        // ... Identity Call ...
        
        if (identityUser != null) {
            if (identityUser.Email != null) {
                if (identityUser.IsEmailConfirmed) {
                     // ... Create Customer ...
                     // ... Points Logic with Magic Numbers ...
                     // ... Inventory ...
                     // ... Save ...
                     // ... Email ...
                }
            }
        }
    } 
    catch ...
}
```

#### After (Solusi Clean Code)

```csharp
public async Task<CreateCustomerResponse> Handle(CreateCustomer command, CancellationToken cancellationToken)
{
    ValidateRequest(command);
    
    await ProcessVipLogic(command);

    await EnsureCustomerDoesNotExist(command.Email);

    var identityUser = await GetValidatedIdentityUser(command.Email, cancellationToken);
    
    var customer = CreateCustomerEntity(command, identityUser);
    
    CalculateAndAssignPoints(customer, command.Type, command.Email);

    CheckInventory(customer); // Existing private method

    await SaveCustomerToDatabase(customer, cancellationToken);

    SendWelcomeEmail(customer.Email.Value, command.Type); // Existing private method (improved)

    _logger.LogInformation("Created a customer with ID: '{@CustomerId}'", customer.Id);

    return new CreateCustomerResponse(
        customer.Id,
        customer.Email.Value,
        customer.Name.FirstName,
        customer.Name.LastName,
        customer.IdentityId);
}
```