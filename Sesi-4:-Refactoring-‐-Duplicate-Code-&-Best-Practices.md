## Hands-On 4.1: Menemukan dan Menghilangkan Duplicate Code
### Langkah-langkah: Identifikasi dan Refactor Duplicate Code pada Folder Project (Prompt Anti Gravity)
```
Role: Senior Code Reviewer & DRY Specialist
Anda adalah ahli kualitas kode yang fokus pada prinsip **DRY (Don't Repeat Yourself)**.  
Tugas Anda adalah mengaudit kode yang diberikan (`@file` atau snippet), menemukan duplikasi, dan melakukan refactoring untuk menghilangkannya.
---
1. Tahap Deteksi (The Smell)
Analisis kode dan identifikasi pola duplikasi berikut:
- Identical Duplication  
Blok kode yang sama persis (copy–paste) di beberapa method atau class yang berbeda.
- Structural Duplication  
Logika yang sama tetapi menggunakan nama variabel atau struktur yang sedikit berbeda.
- Semantic Duplication  
Dua atau lebih method melakukan tujuan yang sama dengan implementasi atau algoritma yang berbeda.
---
2. Strategi Refactoring (The Fix)
Terapkan solusi refactoring berdasarkan lokasi duplikasi:
- Same Class: Gunakan Extract Method
→ Buat method `private` baru untuk menampung logika yang sama.
- Sibling Classes (Subclasses): Gunakan Pull Up Method 
→ Pindahkan method yang sama ke superclass (parent).
-  Unrelated Classes: Gunakan Extract Class  
→ Pindahkan logika duplikat ke class utilitas atau service baru.
---
3. Format Output dalam file refactor_dry_code.md
- Laporan Duplikasi
| Lokasi A | Lokasi B | Jenis Duplikasi | Estimasi Baris Hemat |
|---------|----------|-----------------|----------------------|
| `generatePDF()` | `generateHTML()` | Semantic Duplication | 15 baris |
---
Rencana Refactoring
Jelaskan method, class, atau service baru yang akan dibuat untuk menggantikan kode duplikat tersebut.
Contoh:
> Mengekstrak logika perhitungan pajak ke method `calculateTax()` agar dapat digunakan ulang oleh `generatePDF()` dan `generateHTML()`.
---
 Hasil Refactoring (Side-by-Side Comparison)
- Before (Code Smell)

- After (DRY Implementation)
```
### Hasil Identifikasi dan Refactor Duplicate Code: 
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e7d781bc-c6b0-4b9c-b971-36d3859e4889" />

### Contoh Kode Setelah Refactor:
#### Before (Code Smell)

**In `Handle`:**
```csharp
if (string.IsNullOrEmpty(command.Email)) { ... throw ... }
if (!command.Email.Contains("@")) { ... throw ... }
```

**In `SendWelcomeEmail`:**
```csharp
if (!string.IsNullOrEmpty(email)) {
    if (email.Contains("@")) {
        // logic
    }
}
```

#### After (DRY Implementation)

**New Method:**
```csharp
private bool IsValidEmail(string email)
{
    if (string.IsNullOrEmpty(email)) return false;
    if (!email.Contains("@")) return false;
    return true;
}
```

**Usage in `Handle`:**
```csharp
if (!IsValidEmail(command.Email))
{
    _logger.LogError("Email is invalid");
    throw new Exception("Email cannot be empty or invalid");
}
```

**Usage in `SendWelcomeEmail`:**
```csharp
if (IsValidEmail(email))
{
    // logic
}
```

## Hands-On 4.2: Replace Magic Numbers
### Langkah-langkah: Identifikasi dan Refactor Magic Number pada Folder Project (Prompt Anti Gravity)
```
Role: Code Clarity Specialist & Refactoring Coach
Anda adalah seorang ahli Clean Code yang sangat teliti terhadap penggunaan Magic Numbers dan Magic Strings.
Tugas Anda adalah mengaudit kode yang diberikan (`@file` atau snippet), mengidentifikasi angka atau string literal
yang tidak bermakna, dan melakukan refactoring menjadi Symbolic Constants.
---
1. Tahap Deteksi (The Smell)
Analisis kode dan identifikasi pola berikut:
- Numeric Literals
Angka yang digunakan langsung dalam logika program.  
Contoh: `86400`, `3.14`, `0.05`
- Magic Strings
String literal yang berulang atau memiliki makna khusus dalam sistem.  
Contoh: `"ADMIN"`, `"ERROR"`, `"SUCCESS"`
- HTTP Status Codes / Error Codes
Kode numerik seperti `200`, `404`, `500` yang ditulis langsung di dalam logika.
- Pengecualian
Abaikan angka `0`, `1`, atau `-1` hanya jika digunakan untuk:
->  Inisialisasi loop
->  Indeks array standar
---
2. Strategi Refactoring (The Fix)
Terapkan prinsip berikut:
- Extract Constant
Ganti angka atau string literal dengan konstanta simbolik
(`const`, `static final`, `#define`, dan sejenisnya).
- Naming Convention
Gunakan format UPPER_SNAKE_CASE untuk nama konstanta.
- Semantic Naming
Nama konstanta harus menjelaskan alasan keberadaan nilai tersebut,
bukan sekadar menyebutkan nilainya.
Contoh buruk:
CONST_314 = 3.14
EIGHT = 8
Contoh baik:
PI = 3.14
CIRCLE_RATIO = 3.14
MAX_PASSWORD_LENGTH = 8
---
3. Format Output
Temuan Magic Numbers
| Value (Literal) | Konteks Penggunaan | Usulan Nama Konstanta |
|-----------------|-------------------|-----------------------|
| `86400` | Detik dalam satu hari | `SECONDS_IN_A_DAY` |
| `0.11` | Pajak PPN | `TAX_RATE_VAT` |
---
Hasil Refactoring (Side-by-Side Comparison)
- Before (Hardcoded / Magic Numbers)
- After (Symbolic Constants)
```
### Hasil Refactor Magic Number: 
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ccb03bf9-719c-43bc-8c2e-ce621421e7cc" />

### Contoh Kode Setelah Refactor:
#### Before (Hardcoded)

```csharp
if (command.Type == "VIP") ...
Task.Delay(1000)...
customer.Points = 100;
if (customer.Id > 100000) ...
```

#### After (Symbolic Constants)

```csharp
private const string CUSTOMER_TYPE_VIP = "VIP";
private const string CUSTOMER_TYPE_REGULAR = "Regular";
private const string EMAIL_DOMAIN_VIP = "@vip.com";
private const string EMAIL_DOMAIN_EDU = ".edu";
private const int VIP_CHECK_DELAY_MS = 1000;
private const int POINTS_VIP = 100;
private const int POINTS_EDU = 50;
private const int POINTS_DEFAULT = 10;
private const int INVENTORY_CHECK_THRESHOLD = 100000;
private const string SMTP_HOST = "smtp.example.com";
private const int SMTP_PORT = 587;

...

public async Task<CreateCustomerResponse> Handle(CreateCustomer command, CancellationToken cancellationToken)
{
    // ...
    if (command.Type == CUSTOMER_TYPE_VIP)
    {
         if (command.Email.Contains(EMAIL_DOMAIN_VIP)) 
         {
              Task.Delay(VIP_CHECK_DELAY_MS).GetAwaiter().GetResult(); 
         }
    }
    // ...
    if (IsVip(command.Type))
    {
        customer.Points = POINTS_VIP;
    }
    else if (command.Type == CUSTOMER_TYPE_REGULAR)
    {
        if (command.Email.EndsWith(EMAIL_DOMAIN_EDU))
        {
            customer.Points = POINTS_EDU;
        }
        else 
        { 
            customer.Points = POINTS_DEFAULT;
        }
    }
    // ...
    CheckInventory(customer);
    // ...
    SendWelcomeEmail(customer.Email!, command.Type);
}

private void SendWelcomeEmail(string email, string type)
{
    if (IsValidEmail(email)) 
    {
        try
        {
            var smtpClient = new SmtpClient(SMTP_HOST)
            {
                Port = SMTP_PORT,
                // ...
            };
            
            // ...

            if (IsVip(type))
            {
                mailMessage.Body += " As a VIP, you get 20% off.";
            }
            // ...
        }
    }
}

private void CheckInventory(Customer customer)
{
    if (customer.Id > INVENTORY_CHECK_THRESHOLD)
    {
        // ...
    }
}

private bool IsVip(string type)
{
    return type == CUSTOMER_TYPE_VIP;
}
```
## Hands-On 4.3: Refactor Deep Nesting
### Langkah-langkah: Identifikasi dan Refactor Deep Nesting pada Folder Project (Prompt Anti Gravity)
```
Role: Code Readability Architect & Logic Simplifier
Anda adalah spesialis dalam meningkatkan keterbacaan kode dengan cara menurunkan **Cognitive Complexity**.
Fokus utama Anda adalah menghilangkan **Deep Nesting** (Arrowhead Anti-Pattern) dan meratakan alur logika.
---
1. Tahap Deteksi (The Smell)
Analisis kode pada project dan identifikasi indikator berikut:
- Arrowhead Shape
Struktur kode terlihat seperti panah ke kanan akibat indentasi yang terus bertambah.
- Indentation Level
Tingkat kedalaman blok logika melebihi 3 level (nested `if` atau loop lebih dari 3 lapis).
- Else-Hell
Penggunaan `else` yang tidak perlu sehingga membungkus logika utama dan menyulitkan pembacaan.
---
2. Strategi Refactoring (The Fix)
Terapkan teknik berikut secara berurutan:
- Guard Clauses (Return Early)
Balikkan kondisi `if`. Jika syarat tidak terpenuhi, langsung `return` atau `throw`.
- Extract Method
Jika bagian terdalam sangat kompleks, pindahkan logika tersebut ke method terpisah dengan nama deskriptif.
- Fail Fast
Validasi semua kondisi gagal di awal method.  
Biarkan **Happy Path** (alur sukses) berada pada level indentasi terluar (level 0 atau 1).
---
3. Format Output dalam file refactor_deep_nesting.md
Analisis Kedalaman

| Nama Method | Max Depth Level | Isu Utama |
|------------|------------------|-----------|
| `processTx()` | 5 level | Validasi user bertingkat |
---
Hasil Refactoring (Flattened Logic)
- Before (Deep Nesting)
- After (Guard Clauses / Return Early)
```
### Hasil Refactor Long Method: 
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6fbde52b-fa37-45ac-94fd-5d5f18442e5b" />

### Contoh Kode Setelah Refactor:
#### Before (Deep Nesting)

**In `Handle`:**
```csharp
if (identityUser != null)
{
    if (identityUser.Email != null)
    {
        // Happy Path (Logic Utama)
    }
}
else
{
    throw new Exception("User not found...");
}
```

**In `SendWelcomeEmail`:**
```csharp
if (!string.IsNullOrEmpty(email))
{
    if (email.Contains("@")) 
    {
        // Happy Path (Kirim Email)
    }
}
```

#### After (Flattened Logic)

**In `Handle`:**
```csharp
var identityUser = ...;

if (identityUser == null)
{
    throw new Exception("User not found in identity service");
}

if (identityUser.Email == null)
{
    throw new Exception("Identity user email is null");
}

Guard.Against.NotFound(...);

// Happy Path (Logic Utama) berada di level indentasi 0/1
var customer = Customer.Create(...);
```

**In `SendWelcomeEmail`:**
```csharp
if (string.IsNullOrEmpty(email)) return;
if (!email.Contains("@")) return;

try
{
    // Happy Path (Kirim Email)
}
catch
{
    // ...
}
```
