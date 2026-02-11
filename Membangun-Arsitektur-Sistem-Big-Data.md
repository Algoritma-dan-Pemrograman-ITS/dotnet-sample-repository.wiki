# Dokumentasi Arsitektur Sistem Big Data

Dokumen ini menjelaskan arsitektur sistem untuk pengolahan data BPJS Kesehatan (Benchmark). Sistem ini dirancang untuk mendemonstrasikan integrasi data *real-time*, pemrosesan data skala besar, dan kemampuan pencarian cepat menggunakan teknologi *cloud-native* modern.

## 1. Diagram Arsitektur

Berikut adalah diagram ekosistem yang menggambarkan komponen sistem dan interaksinya:

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/cf68bd2a-1bf9-4360-b3a2-0897d7d3d1be" />


## 2. Penjelasan Komponen

Arsitektur ini menggunakan pendekatan **CDC (Change Data Capture)** yang dipadukan dengan **Medallion Architecture** untuk manajemen data.

### A. Operational Layer (Sumber Data)
*   **PostgreSQL (Primary)**: Database utama yang melayani operasi **Write/CRUD** (Create, Read, Update, Delete) dari aplikasi.
*   **PostgreSQL (Replica)**: Salinan database *Read-Only*. Aplikasi secara otomatis mengarahkan operasi **Read/Query** ke sini untuk mengurangi beban database utama.

<img width="1000" height="596" alt="A4 - 1" src="https://github.com/user-attachments/assets/d581c529-265c-456a-ac8a-d936d0c35952" />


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
| **Backend API** | FastAPI (Python) | Latest | **High-performance REST API Backend** & Business Logic Layer. |
| **Frontend** | Nginx | Alpine | Web Server dan Reverse Proxy untuk UI. |

## 6. Perbandingan Teknologi & Keputusan Arsitektur

Berikut adalah tabel perbandingan komprehensif untuk setiap komponen teknologi yang dipilih dalam arsitektur ini dibandingkan dengan alternatif populer lainnya, beserta alasan pemilihannya.

### A. Data Ingestion & Streaming Layer

| Komponen | Teknologi Terpilih | Keunggulan Utama (Pros) | Alternatif | Kekurangan / Alasan Tidak Dipilih (Cons) |
| :--- | :--- | :--- | :--- | :--- |
| **Message Broker** | **Apache Kafka** | • **Throughput Tinggi**: Mampu menangani jutaan pesan/detik.<br>• **Persistensi**: Pesan disimpan di disk, aman jika konsumer mati.<br>• **Replayability**: Bisa memproses ulang data lama (rewind).<br>*(Note: Mendukung mode KRaft untuk deployment tanpa Zookeeper di masa depan)* | **RabbitMQ** | • Desain antrian (*queue*) tradisional yang kurang efisien untuk *stream replay* dan *data retention* jangka panjang dibandingkan log-based architecture milik Kafka.<br>• Performa menurun drastis saat antrian penuh. |
| **CDC Connector** | **Debezium** | • **Log-Based**: Membaca log transaksi database langsung tanpa membebani query.<br>• **Real-time**: Menangkap setiap perubahan (create, update, delete) seketika.<br>• **Reliable**: Menjamin urutan data. | **JDBC Polling (Custom Script)** | • **Boros Resource**: Harus terus-menerus query (`SELECT * FROM table WHERE updated_at > ?`) ke database.<br>• **Latency Tinggi**: Tidak real-time (tergantung interval polling).<br>• Sulit menangkap data yang dihapus (*Hard Delete*). |

### B. Storage & Processing Layer

| Komponen | Teknologi Terpilih | Keunggulan Utama (Pros) | Alternatif | Kekurangan / Alasan Tidak Dipilih (Cons) |
| :--- | :--- | :--- | :--- | :--- |
| **Storage** | **MinIO** | • **S3 Compatible**: Standar industri cloud storage.<br>• **Ringan**: Container native, deployment sangat mudah.<br>• **Decoupled**: Compute & storage terpisah. | **HDFS (Hadoop)** | • **Kompleks**: Butuh banyak komponen (NameNode, DataNode, Zookeeper) & resource besar.<br>• **Coupled**: Scaling storage seringkali harus menambah compute node.<br>• Masalah performa dengan *small files*. |
| **Processing Engine** | **Apache Spark** | • **Unified Engine**: Bisa batch & streaming dalam satu framework.<br>• **Ekosistem Luas**: Mendukung SQL, Python, Java, Scala.<br>• **Fault Tolerant**: Mampu memulihkan task gagal otomatis. | **Apache Flink** | • Sebenarnya lebih unggul untuk *Pure Streaming* (latency ultra-rendah), tapi kurva pembelajaran (learning curve) jauh lebih curam dan komunitasnya lebih kecil dibanding Spark. Spark dipilih karena kemudahan penggunaan (Python/PySpark). |

### C. Serving & Application Layer

| Komponen | Teknologi Terpilih | Keunggulan Utama (Pros) | Alternatif | Kekurangan / Alasan Tidak Dipilih (Cons) |
| :--- | :--- | :--- | :--- | :--- |
| **Database OLTP** | **PostgreSQL** | • **Fitur Enterprise**: Mendukung JSONB, Foreign Data Wrappers, & replikasi kuat.<br>• **Extensibility**: Sangat mudah dikustomisasi.<br>• **SQL Standard**: Kepatuhan SQL yang sangat baik. | **MySQL** | • Fitur JSON tidak sekuat PostgreSQL.<br>• Kurang optimal untuk *complex analytical queries* jika dibandingkan PostgreSQL.<br>• Lisensi (Oracle) bisa menjadi pertimbangan di beberapa kasus enterprise. |
| **Search Engine** | **Elasticsearch** | • **Full-Text Search**: Algoritma pencarian teks terbaik.<br>• **Analytics**: Kemampuan agregasi data yang sangat cepat.<br>• **Horizontal Scaling**: Mudah di-scale dengan menambah node. | **Apache Solr** | • Secara fungsional mirip, namun Elasticsearch memiliki API JSON yang lebih modern dan ekosistem (ELK Stack) yang lebih populer untuk monitoring & logging. |
| **Backend API** | **FastAPI** | • **Performa Tinggi**: Asynchronous (async/await) sejak awal, sangat cepat.<br>• **Developer Experience**: Otomatis generate dokumentasi (Swagger/OpenAPI).<br>• **Type Safety**: Berbasis Python Type Hints, mengurangi bug. | **Flask / Django** | • **Flask**: Terlalu minimalis, tidak native async (performa lebih rendah).<br>• **Django**: Terlalu berat ("batteries-included") dan monolith, kurang cocok untuk microservice API yang ringan. |
| **Web Server** | **Nginx** | • **Performa**: Sangat ringan dan stabil di beban tinggi.<br>• **Reverse Proxy**: Fitur load balancing dan caching yang handal.<br>• **Populer**: Dokumentasi dan dukungan komunitas sangat banyak. | **Apache HTTPD** | • Arsitektur *process-based* (pre-fork) lebih boros memori dibanding Nginx yang *event-driven*. Kurang efisien untuk koneksi konkuren tinggi (C10K problem). |