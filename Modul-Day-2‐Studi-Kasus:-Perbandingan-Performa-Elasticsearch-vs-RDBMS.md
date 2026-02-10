# Panduan Hands-on Step-by-Step dengan Antigravity AI

## Studi Kasus: Perbandingan Performa Elasticsearch vs RDBMS

---

## Tujuan

Panduan ini dirancang untuk membantu melakukan eksperimen komparatif performa pembacaan dan penulisan data antara:

- Elasticsearch (NoSQL search engine)
- PostgreSQL (RDBMS)

Menggunakan:

- Backend: Python + FastAPI
- Frontend: HTML sederhana

---
## Langkah 1: Setup Lingkungan & Docker
Langkah pertama adalah menyiapkan infrastruktur agar PostgreSQL dan Elasticsearch berjalan secara kontainerisasi. 
[Panduan Instalasi Docker](https://github.com/Algoritma-dan-Pemrograman-ITS/dotnet-sample-repository/wiki)

## Langkah 2: Prompt Antigravity AI
Gunakan prompt berikut di Antigravity AI:
```
Anda adalah seorang Big Data Specialist dan System Architect.

Saya ingin membuat eksperimen komparatif performa antara Elasticsearch dan RDBMS (PostgreSQL) untuk operasi:

- Read (query/search)
- Write (insert bulk data)

Tugas Anda:

1. Buat struktur project baru bernama: pgsql-elasticsearch-compare

2. Definisikan satu skenario use case: Produk Data: Product Catalog

   - name: nama produk
   - description: deskripsi produk

3. Buat dua project backend terpisah: A. Backend Elasticsearch B. Backend PostgreSQL

   Spesifikasi:

   - Bahasa: Python
   - Framework: FastAPI
   - Endpoint:
     - generate data
     - bulk insert
     - search data
     - get top 50 data
     - benchmark read/write time

4. Buat Frontend sederhana (HTML): Fitur:

   - Generate data
   - Insert data
   - Search data
   - Bandingkan performa ES vs PostgreSQL
   - Tampilkan Top 50 data
   - Tampilkan waktu eksekusi (ms)

5. Integrasi:

   - Tambahkan link ke:
     - pgAdmin UI (PostgreSQL)
     - Kibana (Elasticsearch)

6. Output:

   - Struktur folder lengkap
   - Source code backend + frontend
   - Script setup environment
   - Petunjuk menjalankan project 

```

## Langkah 3: Eksperimen & Analisis
Setelah project berhasil dibuat, lakukan analisis berikut berikut:

### Analisis Perbandingan Database Schema
Prompt:
```
@workspace Jelaskan perbedaan antara schema PostgreSQL dan Elasticsearch.
```

### Analisis Arsitektur PostgreSQL and Elasticsearch Backend Implementation
Prompt:
```
@workspace Jelaskan arsitektur backend PostgreSQL dan Elasticsearch.

Analisis:
- Apa yang membuat PostgreSQL lebih cepat untuk insert data?
- Apa yang membuat Elasticsearch lebih cepat untuk pencarian data?
- Apa yang membuat PostgreSQL lebih cepat untuk read data?
- Apa yang membuat Elasticsearch lebih cepat untuk read data?
- Bagaimana Database Connection Setup dan Schema Creation, dan Data Synchronization?
```








