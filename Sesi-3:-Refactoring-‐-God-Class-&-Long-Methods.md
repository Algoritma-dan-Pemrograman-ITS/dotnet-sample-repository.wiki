# Sesi 3: Refactoring - God Class & Long Methods
## Hands-On 3.1: Analisis God Class
* Langkah-langkah: Identifikasi God Class (Prompt Anti Gravity)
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
Hasil Analisis God Class: 
Cek `findings.md`
<img width="1920" height="1080" alt="image3-1" src="https://github.com/user-attachments/assets/e258b2e4-6b1b-49b1-b7d9-835df9f969b4" />

## Hands-On 3.2: Memecah God Class
* Langkah-langkah: Lakukan Pemecahan God Class (Prompt Anti Gravity)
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
Hasil Refactor God Class: 
Cek `refactor_god_class.md`
<img width="1919" height="1031" alt="image3-2" src="https://github.com/user-attachments/assets/358f2607-c3f4-4e54-9b8f-ecc5e5694b49" />

Contoh Kode Setelah Refactor:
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
