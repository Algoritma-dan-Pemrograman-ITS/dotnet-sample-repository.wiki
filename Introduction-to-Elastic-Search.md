# Modul Pembelajaran Elasticsearch

## Daftar Isi
1. [Perkenalan Elasticsearch](#perkenalan-elasticsearch)
    - [Apa itu Elasticsearch?](#apa-itu-elasticsearch)
    - [Fungsi dari Elasticsearch](#fungsi-dari-elasticsearch)
2. [Basic Tutorial Elasticsearch](#basic-tutorial-elasticsearch)
    - [Instalasi Elasticsearch di Local Machine (Windows)](#instalasi-elasticsearch-di-local-machine)
    - [Interaksi Elasticsearch dengan Python Client](#interaksi-elasticsearch-dengan-python-client)
    - [Insert Data ke Elasticsearch](#insert-data-ke-elasticsearch)
    - [Query Data dari Elasticsearch](#query-data-dari-elasticsearch)

---

## Perkenalan Elasticsearch

### Apa itu Elasticsearch?
**Elasticsearch** adalah mesin pencari dan analitik terdistribusi, open-source (di bawah lisensi Elastic), yang dibangun di atas Apache Lucene. Elasticsearch dikembangkan dengan bahasa Java dan mampu menangani pencarian teks penuh (full-text search), pencarian terstruktur, hingga analitik data secara *real-time*.

Elasticsearch menyimpan data dalam format dokumen JSON tanpa skema (schema-free), yang membuatnya sangat fleksibel. Ia sering digunakan sebagai komponen utama dalam **ELK Stack** (Elasticsearch, Logstash, Kibana).

### Fungsi dari Elasticsearch
Elasticsearch memiliki berbagai kegunaan utama, antara lain:
1.  **Full-Text Search**: Mencari kata atau frasa dalam dokumen teks besar dengan sangat cepat dan relevan (berdasarkan skor relevansi).
2.  **Analyics & Aggregations**: Melakukan agregasi data kompleks (seperti GROUP BY di SQL) secara instan untuk dashboard monitoring.
3.  **Log Analysis**: Menyimpan dan menganalisis log aplikasi atau server dalam jumlah besar (sering digabung dengan Logstash/Beats dan Kibana).
4.  **Auto-complete**: Menyediakan saran pencarian (suggestion) saat pengguna mengetik.
5.  **Geospatial Search**: Mencari data berdasarkan lokasi geografis.

---

## Basic Tutorial Elasticsearch

### Instalasi Elasticsearch di Local Machine
Berikut adalah langkah-langkah instalasi Elasticsearch di Windows (menggunakan file ZIP).

1.  **Download Elasticsearch**:
    - Kunjungi halaman download resmi: [Download Elasticsearch](https://www.elastic.co/downloads/elasticsearch).
    - Pilih platform **Windows** dan download file ZIP.

2.  **Ekstrak File**:
    - Ekstrak file ZIP yang telah didownload ke direktori yang diinginkan, misal `C:\elasticsearch`.

3.  **Jalankan Elasticsearch**:
    - Buka **Command Prompt (CMD)** atau **PowerShell**.
    - Masuk ke direktori `bin` di dalam folder ekstraksi:
      ```powershell
      cd C:\elasticsearch\bin
      ```
    - Jalankan file `elasticsearch.bat`:
      ```powershell
      .\elasticsearch.bat
      ```

4.  **Verifikasi Instalasi**:
    - Tunggu hingga proses startup selesai.
    - Secara default, Elasticsearch 8.x mengaktifkan keamanan (security) secara otomatis. Anda akan melihat password untuk user `elastic` dan token untuk Kibana di terminal saat pertama kali dijalankan. **Simpan informasi ini!**
    - Untuk pengujian lokal tanpa HTTPS/Security (opsional, untuk kemudahan belajar), Anda bisa mematikan security di `config/elasticsearch.yml` dengan mengubah `xpack.security.enabled: false`. *Hanya lakukan ini untuk development lokal.*
    - Buka browser atau gunakan data curl ke `http://localhost:9200`. Jika berhasil, akan muncul respon JSON seperti ini:
      ```json
      {
        "name" : "DESKTOP-XXX",
        "cluster_name" : "elasticsearch",
        "version" : { ... },
        "tagline" : "You Know, for Search"
      }
      ```

### Interaksi Elasticsearch dengan Python Client

Untuk berinteraksi dengan Elasticsearch menggunakan Python, kita memerlukan library resmi `elasticsearch`.

#### 1. Instalasi Library
Jalankan perintah berikut di terminal:
```bash
pip install elasticsearch
```

#### 2. Membuat Koneksi (Connect)
Buat file Python baru, misalnya `es_tutorial.py`.

```python
from elasticsearch import Elasticsearch

# Ganti dengan password yang digenerate saat instalasi jika security aktif
# Jika security dimatikan (http), gunakan scheme="http"
es = Elasticsearch(
    "http://localhost:9200",
    basic_auth=("elastic", "PASSWORD_ANDA"),
    verify_certs=False # Hanya untuk dev environment self-signed certs
)

# Atau jika tanpa security (HTTP biasa):
# es = Elasticsearch("http://localhost:9200")

# Cek koneksi
if es.ping():
    print("Berhasil terhubung ke Elasticsearch!")
else:
    print("Gagal terhubung.")
```

### Insert Data ke Elasticsearch
Di Elasticsearch, data disimpan sebagai **dokumen** JSON di dalam sebuah **index** (mirip dengan tabel di database relasional).

#### Menambahkan Satu Dokumen
```python
# Data yang akan dimasukkan
doc = {
    "name": "Budi Santoso",
    "age": 28,
    "job": "Software Engineer",
    "skills": ["Python", "Java", "SQL"],
    "location": "Jakarta"
}

# Insert data ke index bernama 'employees'
resp = es.index(index="employees", id=1, document=doc)
print(f"Result: {resp['result']}") 
```

#### Menambahkan Banyak Data (Bulk Insert)
Untuk performa lebih baik saat memasukkan banyak data, gunakan helper `bulk`.

```python
from elasticsearch.helpers import bulk

INDEX_NAME = "employees"
if es.indices.exists(index=INDEX_NAME):
    es.indices.delete(index=INDEX_NAME)

# Mapping explicit (agar 'location' & 'skills' jadi keyword)
mapping = {
    "mappings": {
        "properties": {
            "name": {"type": "text"},
            "age": {"type": "integer"},
            "job": {"type": "text"},
            "skills": {"type": "keyword"}, 
            "location": {"type": "keyword"}
        }
    }
}
es.indices.create(index=INDEX_NAME, body=mapping)

# Data Sampel
data = [
    {"_index": INDEX_NAME, "_id": 1, "_source": {"name": "Budi Santoso", "age": 28, "job": "Software Engineer", "skills": ["Python", "Java"], "location": "Jakarta"}},
    {"_index": INDEX_NAME, "_id": 2, "_source": {"name": "Siti Aminah", "age": 24, "job": "Data Analyst", "skills": ["SQL", "Tableau"], "location": "Bandung"}},
    {"_index": INDEX_NAME, "_id": 3, "_source": {"name": "Joko Anwar", "age": 30, "job": "DevOps Engineer", "skills": ["Docker", "K8s", "Python"], "location": "Jakarta"}},
    {"_index": INDEX_NAME, "_id": 4, "_source": {"name": "Dewi Persik", "age": 27, "job": "Product Manager", "skills": ["Agile", "Scrum"], "location": "Surabaya"}},
    {"_index": INDEX_NAME, "_id": 5, "_source": {"name": "Rian Jombang", "age": 22, "job": "Junior Engineer", "skills": ["Python"], "location": "Jogja"}},
    {"_index": INDEX_NAME, "_id": 6, "_source": {"name": "Ahmad Dani", "age": 35, "job": "Senior Engineer", "skills": ["Java", "Go"], "location": "Jakarta"}}
]
bulk(es, data)
es.indices.refresh(index=INDEX_NAME)
print("Data siap!")
```

### Query ke Elasticsearch
Setelah data masuk, kita bisa melakukan pencarian.

#### 1. Mengambil Dokumen berdasarkan ID
```python
resp = es.get(index="employees", id=1)
print(resp['_source'])
```

#### 2. Pencarian Sederhana (Match Query)
Mencari dokumen yang memiliki field `job` berisi kata "Engineer".

```python
query = {
    "query": {
        "match": {
            "job": "Engineer"
        }
    }
}

resp = es.search(index="employees", body=query)
print(f"Ditemukan {resp['hits']['total']['value']} dokumen:")
for hit in resp['hits']['hits']:
    print(hit['_source'])
```

#### 3. Pencarian Kompleks (Boolean Query)
Mencari karyawan yang berada di "Jakarta" DAN berumur di atas 25 tahun.

```python
query = {
    "query": {
        "bool": {
            "must": [
                {"match": {"location": "Jakarta"}}
            ],
            "filter": [
                {"range": {"age": {"gt": 25}}}
            ]
        }
    }
}

resp = es.search(index="employees", body=query)
for hit in resp['hits']['hits']:
    print(f"Nama: {hit['_source']['name']}, Umur: {hit['_source']['age']}")
```
