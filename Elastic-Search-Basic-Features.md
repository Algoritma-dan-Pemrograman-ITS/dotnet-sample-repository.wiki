# Basic Features di Elasticsearch

## Daftar Isi
1.  [Tipe Data di ES](#tipe-data-di-es)
2.  [Persiapan Data](#persiapan-data)
3.  [Basic Search Query menggunakan Match dan Term](#basic-search-query-menggunakan-match-dan-term)
    -   [Pencarian menggunakan Match](#pencarian-menggunakan-match)
    -   [Pencarian menggunakan Term](#pencarian-menggunakan-term)
4.  [Sort dan Pagination](#sort-dan-pagination)
    -   [Sort](#sort)
    -   [Pagination](#pagination)
5.  [Fleksibel Query menggunakan Boolean Query](#fleksibel-query-menggunakan-boolean-query)
    -   [Must (Wajib Ada)](#must)
    -   [Should (Sebaiknya Ada)](#should)
    -   [Must Not (Tidak Boleh Ada)](#must-not)
    -   [Filter (Filter dengan Caching)](#filter)
    -   [Kombinasi Boolean Query](#kombinasi-boolean-query)
6.  [Full Script Tutorial](#full-script-tutorial)

---

## Tipe Data di ES

Berdasarkan dataset `employees` yang kita gunakan, berikut adalah ilustrasi mapping tipe datanya:

1.  **String Types**:
    -   `text`: Field `job` dan `name`. Cocok untuk pencarian kata (misal: mencari "Engineer" dari "Software Engineer").
    -   `keyword`: Field `location` dan `skills`. Cocok untuk filter eksak (misal: harus persis "Jakarta").
2.  **Numeric Types**: Field `age` (integer).
3.  **Complex Variants**:
    -   `object`: Dokumen JSON bersarang.

---

## Persiapan Data

Sebelum menjalankan contoh-contoh di bawah, pastikan Anda telah melakukan **koneksi** dan **mengisi data (indexing)** berikut ini agar output sesuai.

```python
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk
import time

# 1. Koneksi
es = Elasticsearch("http://localhost:9200")

# 2. Setup Data Dummy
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

---

## Basic Search Query menggunakan Match dan Term

### Pencarian menggunakan Match
Query `match` digunakan untuk mencari teks. Input akan di-analisis (misal: lowercase) sebelum dicocokkan.

**Contoh:** Mencari karyawan yang pekerjaannya mengandung kata "Engineer".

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
    print(f"- {hit['_source']['name']} ({hit['_source']['job']})")
```

**Output:**
```text
Ditemukan 4 dokumen:
- Budi Santoso (Software Engineer)
- Joko Anwar (DevOps Engineer)
- Rian Jombang (Junior Engineer)
- Ahmad Dani (Senior Engineer)
```

### Pencarian menggunakan Term
Query `term` mencari nilai yang **SAMA PERSIS**. Sangat cocok untuk filter lokasi atau skill.

**Contoh:** Mencari karyawan yang berlokasi di "Jakarta".

```python
query = {
    "query": {
        "term": {
            "location.keyword": "Jakarta" 
        }
    }
}

resp = es.search(index="employees", body=query)
print(f"Ditemukan {resp['hits']['total']['value']} dokumen:")
for hit in resp['hits']['hits']:
    print(f"- {hit['_source']['name']} - {hit['_source']['location']}")
```

**Output:**
```text
Ditemukan 3 dokumen:
- Budi Santoso - Jakarta
- Joko Anwar - Jakarta
- Ahmad Dani - Jakarta
```

---

## Sort dan Pagination

### Sort
Mengurutkan hasil pencarian. Defaultnya berdasarkan score relevansi.

**Contoh:** Mengurutkan semua karyawan berdasarkan `age` dari yang termuda (asc).

```python
query = {
    "query": {"match_all": {}},
    "sort": [
        {"age": {"order": "asc"}}
    ]
}

resp = es.search(index="employees", body=query)
print("Urutan Termuda:")
for hit in resp['hits']['hits']:
    print(f"- {hit['_source']['name']} (Umur: {hit['_source']['age']})")
```

**Output:**
```text
Urutan Termuda:
- Rian Jombang (Umur: 22)
- Siti Aminah (Umur: 24)
- Dewi Persik (Umur: 27)
- Budi Santoso (Umur: 28)
- Joko Anwar (Umur: 30)
- Ahmad Dani (Umur: 35)
```

### Pagination
Mengambil sebagian data.

**Contoh:** Mengambil halaman ke-2 (dari total per halaman 2 item).
`from` = 2 (mulai dari data ke-3).

```python
query = {
    "query": {"match_all": {}},
    "sort": [{"age": {"order": "asc"}}], # Kita sort agar urutan konsisten
    "from": 2, 
    "size": 2 
}

resp = es.search(index="employees", body=query)
print("Halaman 2 (Size 2):")
for hit in resp['hits']['hits']:
    print(f"- {hit['_source']['name']}")
```

**Output:**
```text
Halaman 2 (Size 2):
- Dewi Persik
- Budi Santoso
```

---

## Fleksibel Query menggunakan Boolean Query
Menggabungkan logika pencarian.

### Must
Klausa harus muncul (`AND`).

**Contoh:** Pekerjaan mengandung "Engineer".
```python
query = {
    "query": {
        "bool": {
            "must": [
                {"match": { "job": "Engineer" }}
            ]
        }
    }
}
# Output sama dengan Match Query di atas (4 dokumen)
```

### Should
Klausa sebaiknya muncul (`OR`). Menaikkan skor relevansi jika cocok.

**Contoh:** Cari semua data (match_all), tapi beri skor lebih tinggi jika punya skill "Python".

```python
query = {
    "query": {
        "bool": {
            "must": {"match_all": {}},
            "should": [
                {"term": { "skills": "Python" }}
            ]
        }
    }
}

resp = es.search(index="employees", body=query)
print("Skills Python Boosted:")
for hit in resp['hits']['hits']:
    # Perhatikan skor dokumen dengan skill Python akan lebih tinggi
    has_python = "Python" in hit['_source']['skills']
    print(f"- {hit['_source']['name']} | Skor: {hit['_score']:.2f} | Punya Python? {has_python}")
```

**Output:**
```text
Skills Python Boosted:
- Budi Santoso | Skor: 1.69 | Punya Python? True
- Joko Anwar | Skor: 1.69 | Punya Python? True
- Rian Jombang | Skor: 1.69 | Punya Python? True
- Siti Aminah | Skor: 1.00 | Punya Python? False
- Dewi Persik | Skor: 1.00 | Punya Python? False
- Ahmad Dani | Skor: 1.00 | Punya Python? False
```

### Must Not
Klausa tidak boleh muncul (`NOT`).

**Contoh:** Semua karyawan KECUALI yang di lokasi "Jakarta".

```python
query = {
    "query": {
        "bool": {
            "must_not": [
                {"term": { "location": "Jakarta" }}
            ]
        }
    }
}

resp = es.search(index="employees", body=query)
print("Bukan Jakarta:")
for hit in resp['hits']['hits']:
    print(f"- {hit['_source']['name']} ({hit['_source']['location']})")
```

**Output:**
```text
Bukan Jakarta:
- Siti Aminah (Bandung)
- Dewi Persik (Surabaya)
- Rian Jombang (Jogja)
```

### Filter
Klausa harus muncul (seperti `must`), tetapi **TIDAK MENGHITUNG SKOR** (Cepat & Cacheable).

**Contoh:** Umur di atas 25 tahun.

```python
query = {
    "query": {
        "bool": {
            "filter": [
                {"range": { "age": { "gt": 25 } }}
            ]
        }
    }
}

resp = es.search(index="employees", body=query)
print("Umur > 25:")
for hit in resp['hits']['hits']:
    print(f"- {hit['_source']['name']} ({hit['_source']['age']})")
```

**Output:**
```text
Umur > 25:
- Budi Santoso (28)
- Joko Anwar (30)
- Dewi Persik (27)
- Ahmad Dani (35)
```

### Kombinasi Boolean Query
**Contoh:** Mencari karyawan yang:
1.  **Must**: Pekerjaan "Engineer"
2.  **Filter**: Umur > 25
3.  **Must Not**: Lokasi "Bandung"
4.  **Should**: Punya skill "Python" (akan muncul paling atas)

```python
query = {
    "query": {
        "bool": {
            "must": [
                {"match": {"job": "Engineer"}}
            ],
            "filter": [
                {"range": {"age": {"gt": 25}}}
            ],
            "must_not": [
                {"term": {"location": "Bandung"}} # Sebenarnya Bandung umur 24 (terfilter umur), tapi aman ditambahkan
            ],
            "should": [
                {"term": {"skills": "Python"}}
            ]
        }
    }
}

resp = es.search(index="employees", body=query)
print("Kombinasi Query:")
for hit in resp['hits']['hits']:
    print(f"- {hit['_source']['name']} | Skor: {hit['_score']:.2f} | {hit['_source']['job']} | {hit['_source']['age']} th")
```

**Output:**
```text
Kombinasi Query:
- Budi Santoso | Skor: 2.xx | Software Engineer | 28 th
- Joko Anwar | Skor: 2.xx | DevOps Engineer | 30 th
- Ahmad Dani | Skor: 1.xx | Senior Engineer | 35 th
*(Budi & Joko skor lebih tinggi karena punya skill Python)*
```

---