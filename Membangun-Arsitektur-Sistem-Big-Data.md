# Dokumentasi Arsitektur Sistem Big Data

Dokumen ini menjelaskan arsitektur sistem untuk pengolahan data BPJS Kesehatan (Benchmark). Sistem ini dirancang untuk mendemonstrasikan integrasi data *real-time*, pemrosesan data skala besar, dan kemampuan pencarian cepat menggunakan teknologi *cloud-native* modern.

## 1. Diagram Arsitektur

Berikut adalah diagram ekosistem yang menggambarkan komponen sistem dan interaksinya:

```mermaid
flowchart TD
    %% Nodes
    subgraph Operational ["Operational Layer (Transactional)"]
        PG_P[("PostgreSQL\n(Primary)\nport: 5432")]
        PG_R[("PostgreSQL\n(Replica)\nport: 5432")]
        PG_P -.->|Replication| PG_R
    end

    subgraph Ingestion ["Ingestion Layer (Streaming)"]
        DBZ[["Debezium\n(Kafka Connect)"]]
        KFK[("Kafka + Zookeeper\nport: 9092")]
        DBZ -->|CDC Capture| PG_P
        DBZ -->|Produces Events| KFK
    end

    subgraph Processing ["Data Lakehouse (Processing)"]
        SPARK[["Apache Spark Cluster\n(Master/Worker)"]]
        
        subgraph Storage ["MinIO (Object Storage)"]
            BRONZE[("Bronze Bucket\n(Raw Events)")]
            SILVER[("Silver Bucket\n(Cleaned/Dedup)")]
            GOLD[("Gold Bucket\n(Denormalized)")]
        end

        KFK -->|Spark Streaming| SPARK
        SPARK -->|Write Parquet| BRONZE
        BRONZE -->|Read| SPARK
        SPARK -->|Transform| SILVER
        SILVER -->|Read| SPARK
        SPARK -->|Join & Aggregate| GOLD
    end

    subgraph Serving ["Serving Layer (Application)"]
        ES[("Elasticsearch\nport: 9200")]
        API[["FastAPI Backend\nport: 8000"]]
        DASH[["Dashboard UI\n(Frontend)"]]
        
        SPARK -->|"Index Gold Data"| ES
        
        API -->|"Write CRUD"| PG_P
        API -->|"Read Query"| PG_R
        API -->|"Search Full-Text"| ES
        DASH -->|HTTP Requests| API
    end

    %% Styling
    classDef db fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef svc fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef kfk fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    
    class PG_P,PG_R,BRONZE,SILVER,GOLD,ES db;
    class DBZ,SPARK,API,DASH svc;
    class KFK kfk;
```

## 2. Penjelasan Komponen

Arsitektur ini menggunakan pendekatan **CDC (Change Data Capture)** yang dipadukan dengan **Medallion Architecture** untuk manajemen data.

### A. Operational Layer (Sumber Data)
*   **PostgreSQL (Primary)**: Database utama yang melayani operasi **Write/CRUD** (Create, Read, Update, Delete) dari aplikasi.
*   **PostgreSQL (Replica)**: Salinan database *Read-Only*. Aplikasi secara otomatis mengarahkan operasi **Read/Query** ke sini untuk mengurangi beban database utama.

### B. Ingestion Layer (Pengambilan Data)
*   **Debezium (Kafka Connect)**: Komponen ini "mendengarkan" perubahan data di database utama secara *real-time* dengan membaca log transaksi (*Write-Ahead Log*). Setiap ada `INSERT`, `UPDATE`, atau `DELETE`, Debezium mengirimkan *event* tersebut ke Kafka.
*   **Kafka**: *Message broker* yang berfungsi sebagai penyangga (*buffer*) data berkecepatan tinggi sebelum diproses lebih lanjut. Memastikan tidak ada data yang hilang jika sistem pemroses sedang sibuk atau mati.

### C. Processing Layer (Data Lakehouse)
Menggunakan **Apache Spark** untuk pemrosesan data, dengan **MinIO** sebagai penyimpanan objek (mirip Amazon S3). Data diproses dalam 3 tahap:

1.  **Bronze Layer**: Menyimpan data mentah dari Kafka persis "apa adanya". Ini adalah *history* lengkap dari semua perubahan data.
2.  **Silver Layer**: Hasil pembersihan data. Di tahap ini, duplikasi dihapus (deduplikasi), format JSON di-parsing menjadi kolom tabel, dan data yang rusak difilter.
3.  **Gold Layer**: Data siap pakai untuk bisnis. Di sini, data dari berbagai tabel (Peserta, Faskes, Kunjungan) digabungkan (*JOIN*) menjadi satu tampilan utuh (denormalisasi) yang kaya informasi.

### D. Serving Layer (Aplikasi)
*   **Elasticsearch**: Mesin pencari yang sangat cepat. Hasil akhir pemrosesan Spark (Gold Layer) di-indeks ke sini agar aplikasi bisa melakukan pencarian kompleks.
*   **FastAPI Backend**: API yang melayani aplikasi frontend. Ia menggunakan pola **CQRS** (Command Query Responsibility Segregation) sederhana:
    *   **Write (Command)**: Operasi simpan/ubah data dikirim ke **PostgreSQL Primary**.
    *   **Read (Query)**: Operasi baca detail data diambil dari **PostgreSQL Replica**.
    *   **Search**: Pencarian teks dan agregasi data diambil dari **Elasticsearch**.
*   **Dashboard UI (Frontend)**: Antarmuka pengguna berbasis Web yang menyajikan visualisasi data dan fitur pencarian kepada pengguna akhir. Implementasi menggunakan Nginx.

## 3. Workflow Kerja Sistem

Alur kerja data dalam sistem ini berjalan sebagai berikut:

1.  **Input Data**: Admin memasukkan data kunjungan baru di aplikasi web. Data tersimpan di **PostgreSQL Primary**.
2.  **Capture**: **Debezium** menangkap perubahan tersebut detik itu juga dan mengirim pesan ke topik **Kafka** (`bpjs.public.kunjungan`).
3.  **Ingestion (Bronze)**: **Spark Job (Bronze)** membaca pesan Kafka dan menyimpannya ke **MinIO (Bronze Bucket)** sebagai arsip mentah.
4.  **Transformation (Silver)**: **Spark Job (Silver)** secara berkala (atau streaming) membaca data Bronze, membuang data ganda, dan menyusunnya menjadi format tabel yang bersih di **MinIO (Silver Bucket)**.
5.  **Aggregation (Gold - Join & Aggregate)**: **Spark Job (Gold)** melakukan proses **Join** antara tabel `kunjungan` dengan dimensi `peserta` dan `faskes`.
    *   Tujuannya adalah membentuk tabel **denormalisasi** (satu baris data kunjungan sudah lengkap dengan nama pasien, nama RS, diagnosis, dll).
    *   Proses ini penting karena **Elasticsearch** (NoSQL) tidak efisien dalam melakukan *join* saat runtime. Data harus sudah "matang" dan *flat* sebelum di-index.
6.  **Indexing**: Hasil gabungan (*aggregated data*) tersebut dikirim ke **Elasticsearch** untuk di-indeks.
7.  **Dashboard Visualization**: Frontend (Dashboard) mengakses data ini via API untuk menampilkan grafik statistik dan pencarian multidimensi yang cepat.
    *   Dashboard dapat melakukan filter kompleks (misal: "Kunjungan poli Mata di RSUD X bulan ini") dalam hitungan milidetik tanpa membebani database transaksional.

## 4. Kenapa Menggunakan Arsitektur Ini?

Pemilihan arsitektur ini didasarkan pada kebutuhan sistem *Enterprise* modern:

1.  **Pemisahan Beban Kerja (Load Separation)**:
    *   Database transaksional (OLTP) tidak terbebani oleh *query* pelaporan atau pencarian berat. Pencarian berat dialihkan ke Elasticsearch.
    *   Analitik berat dilakukan di Spark/MinIO, bukan di database utama.
2.  **Skalabilitas (Scalability)**:
    *   Setiap komponen (Kafka, Spark, MinIO, Elasticsearch) bisa diperbesar (*scale out*) secara independen sesuai kebutuhan. Jika data makin besar, cukup tambah storage MinIO atau node Elasticsearch.
3.  **Keandalan Data (Reliability)**:
    *   Pola Bronze-Silver-Gold menjamin kita selalu punya data asli (Bronze). Jika ada kesalahan logika program di Silver/Gold, kita bisa "memutar ulang" proses dari Bronze tanpa kehilangan data.
4.  **Real-time Capabilities**:
    *   Penggunaan CDC dan Kafka memungkinkan data tersedia untuk dianalisis dalam hitungan detik setelah transaksi terjadi, berbeda dengan metode *batch* tradisional yang harus menunggu semalaman.

## 5. Ringkasan Teknologi

Berikut adalah tabel ringkasan teknologi yang digunakan dalam arsitektur ini beserta fungsinya:

| Komponen | Teknologi | Versi | Peran Utama |
| :--- | :--- | :--- | :--- |
| **Database** | PostgreSQL | 15 | Menyimpan data transaksi operasional (OLTP). |
| **Message Broker** | Kafka & Zookeeper | 7.5.0 (Confluent) | Menangani aliran data *real-time* antar sistem. |
| **CDC Connector** | Debezium | 2.4 | Menangkap perubahan data dari PostgreSQL ke Kafka. |
| **Data Processing** | Apache Spark | 3.5.3 | Memproses dan mentransformasi data (ETL) dalam skala besar. |
| **Storage** | MinIO | Latest | Penyimpanan objek (S3-compatible) untuk Data Lake. |
| **Search Engine** | Elasticsearch | 8.11.0 | Mesin pencari cepat untuk data denormalisasi. |
| **Backend API** | FastAPI (Python) | Latest | API *Gateway* untuk aplikasi. |
| **Frontend** | Nginx | Alpine | Web Server dan Reverse Proxy untuk UI. |
