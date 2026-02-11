# Building a Modern Big Data Architecture
**From OLTP to Real-time Dashboard**

This guide provides a step-by-step tutorial on how to build a scalable data platform. We will start from a traditional transactional database and evolve it into a real-time analytics system.

---

## 📚 Technology Stack & Layer Deep Dive

Before we build, let's understand the components of our **Medallion Architecture**.

### 1. Ingestion Layer
Moving data from source systems to a central buffer.

*   **PostgreSQL (The Source)**
    *   **What is it?**: An advanced, open-source object-relational database system known for reliability and robustness.
    *   **In this Stack**: Used as the **OLTP (Online Transaction Processing)** engine. It handles high-concurrency writes (patient visits) and maintains the "Source of Truth".
    *   **Official Docs**: [postgresql.org/docs](https://www.postgresql.org/docs/)

*   **Debezium (The Capture)**
    *   **What is it?**: A distributed platform for Change Data Capture (CDC). It turns your existing databases into event streams.
    *   **In this Stack**: It listens to the PostgreSQL **WAL (Write Ahead Log)** and converts every `INSERT`, `UPDATE`, or `DELETE` into a JSON event. This allows us to react to data changes instantly without polling the database.
    *   **Official Docs**: [debezium.io/documentation](https://debezium.io/documentation/)

*   **Apache Kafka (The Buffer)**
    *   **What is it?**: A distributed event store and stream-processing platform.
    *   **In this Stack**: Acts as the central nervous system. It creates a buffer between the high-speed ingestion (DB) and the processing layer (Spark), ensuring no data is lost even if the processor is down.
    *   **Official Docs**: [kafka.apache.org/documentation](https://kafka.apache.org/documentation/)

*   **Apache Zookeeper (The Coordinator)**
    *   **What is it?**: A centralized service for maintaining configuration information, naming, and providing distributed synchronization.
    *   **In this Stack**: It manages the **Kafka Brokers**. It keeps track of which brokers are alive, performs leader election for partitions, and stores topic configurations. (Note: Modern Kafka is moving to KRaft, removing Zookeeper, but Zookeeper is still widely used).
    *   **Official Docs**: [zookeeper.apache.org/doc](https://zookeeper.apache.org/doc/)

### 2. Processing Layer
Transforming raw data into valuable insights.

*   **Apache Spark (The Engine)**
    *   **What is it?**: A unified analytics engine for rapid large-scale data processing.
    *   **In this Stack**: We use **Spark Structured Streaming** to process data in micro-batches. It reads from Kafka, performs aggregations (e.g., counting visits per hospital), and routes data to storage.
    *   **Official Docs**: [spark.apache.org/docs/latest](https://spark.apache.org/docs/latest/)

### 3. Storage Layer
Storing data for different access patterns.

*   **MinIO (The Bronze Lake)**
    *   **What is it?**: High Performance, S3 Compatible Object Storage.
    *   **In this Stack**: It acts as our **Data Lake**. We dump all raw historical data here in **Parquet** format. This is cheap, scalable, and perfect for future data science or re-training AI models.
    *   **Official Docs**: [min.io/docs](https://min.io/docs/minio/linux/index.html)

*   **Elasticsearch (The Gold Mart)**
    *   **What is it?**: A distributed, RESTful search and analytics engine.
    *   **In this Stack**: It serves as our **Data Mart**. It stores aggregated, ready-to-read data. Its inverted index allows for sub-second search queries across millions of records, powering our Dashboard and Search Bar.
    *   **Official Docs**: [elastic.co/guide](https://www.elastic.co/guide/index.html)

### 4. Serving Layer
Delivering data to the end-user.

*   **FastAPI (The Backend)**
    *   **What is it?**: A modern, fast (high-performance) web framework for building APIs with Python.
    *   **In this Stack**: Orchestrates the application. It provides endpoints for the Frontend to send data (to Postgres) and retrieve insights (from Elasticsearch).
    *   **Official Docs**: [fastapi.tiangolo.com](https://fastapi.tiangolo.com/)

---

## 🏗️ Phase 1: The Infrastructure (Docker)
**Goal:** Spin up the necessary services using Docker Compose.

### 1.1. Define Services
We need a `docker-compose.yml` with the following ecosystems:
*   **Database**: Postgres (Primary) + Postgres (Replica)
*   **Streaming**: Zookeeper + Kafka + Kafka Connect (Debezium)
*   **Processing**: Spark Master + Spark Worker
*   **Storage**: MinIO (S3 compatible Object Storage)
*   **Search**: Elasticsearch + Kibana

**Key Configuration:**
*   **Postgres**: Enable WAL Level `logical` for CDC.
    ```yaml
    command: postgres -c wal_level=logical
    ```
*   **Kafka Connect**: Mount the Debezium Postgres connector jar.
*   **MinIO**: Create buckets `bronze` and `gold` on startup.

---

## 💾 Phase 2: The Operational Layer (OLTP & Replication)
**Goal:** Simulate a Hospital System (Faskes) with High Availability.

### 2.1. Database Schema
Create tables in Postgres to represent the business entities.
*   `peserta`: 250M+ records simulation (Partitoned/Indexed).
*   `faskes`: Hospital/Clinic reference data.
*   `kunjungan`: High-velocity transaction table (Visits).

### 2.2. Read Replica Setup
To avoid slowing down the transactional DB with read queries, we configure a **streaming replica**.
*   **Primary (Port 5432)**: Handles `INSERT/UPDATE/DELETE`.
*   **Replica (Port 5433)**: Handles `SELECT` (Reporting/API Reads).
*   *Why?* Segregation of duties. API reads don't block ongoing transactions.

---

## 🔄 Phase 3: Ingestion Layer (CDC)
**Goal:** Stream database changes to Kafka without modifying the app code.

### 3.1. Why CDC?
Instead of doing "Batch Select * from Table" (which is slow and heavy), we listen to the database transaction log.

### 3.2. Register Debezium Connector
Ref: `register_connector.json`
```json
{
    "name": "bpjs-connector",
    "config": {
        "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
        "database.hostname": "postgres-primary",
        "table.include.list": "public.peserta,public.kunjungan",
        "plugin.name": "pgoutput"
    }
}
```
**Effect:**
*   Insert into Postgres -> `bpjs.public.kunjungan` Kafka Topic.
*   Update Postgres -> `bpjs.public.kunjungan` Kafka Topic (Old + New value).

---

## ⚙️ Phase 4: Processing Layer (Spark Structured Streaming)
**Goal:** Process the raw stream, archive it, and aggregate it.

### 4.1. The Bronze Layer (Archival)
We read from Kafka and write raw events to **MinIO** as Parquet files.
*   **Mode**: Append.
*   **Format**: Parquet (Columnar, compressed).
*   **Purpose**: Audit trail, replayability, Data Science.

### 4.2. The Gold Layer (Aggregation)
We aggregate the stream in real-time.
*   **Logic**: Group by `Faskes` & `Poli` -> `Count(Visits)`.
*   **Output**: Upsert into **Elasticsearch**.
*   **Mode**: Update.

**Code Snippet (PySpark):**
```python
df.readStream.format("kafka").load() \
  .groupBy("id_faskes") \
  .agg(count("*").alias("total")) \
  .writeStream \
  .format("es") \
  .start()
```

---

## 🌐 Phase 5: The Serving & App Layer
**Goal:** Expose data to users via a robust API and Frontend.

### 5.1. FastAPI Backend (`faskes_api.py`)
Central orchestrator that:
1.  **Writes**: Sends `POST /kunjungan` to Postgres Primary.
2.  **Reads**: Fetches `GET /peserta` from Postgres Replica.
3.  **Search**: Act as a proxy to Elasticsearch for `GET /search`.

### 5.2. Custom Monitoring FE (`monitor.html`)
A dashboard to visualize the pipeline health.
*   **Postgres**: Connects to DB to check `SELECT 1`.
*   **CDC**: Queries Kafka Connect API for status.
*   **Bronze**: Lists file counts in MinIO bucket.
*   **Gold**: Queries Elasticsearch index counts.

**Visuals**:
*   Uses HTML/CSS Flexbox for "Cards".
*   Auto-refresh via JS `setInterval`.

---

## 🎨 Phase 6: Executive Dashboard
**Goal:** Business Intelligence.

### 6.1. Real-time Charts
*   **Top 20 Faskes**: Horizontal Bar Chart.
    *   *Source*: Elasticsearch Aggregation.
*   **Diagnosis Word Cloud**:
    *   *Source*: Tokenize diagnosis text from ES.
    *   *Lib*: `wordcloud2.js`.

---

## 🚀 Summary of Flows

| Action | Path | Latency |
| :--- | :--- | :--- |
| **New Visit** | User -> API -> Postgres | < 100ms |
| **Replication** | Postgres Primary -> Replica | < 500ms |
| **Ingestion** | Postgres -> Debezium -> Kafka | < 1s |
| **Processing** | Kafka -> Spark -> MinIO/ES | 10-30s |
| **Dashboard** | User -> API -> ES -> UI | < 200ms |
