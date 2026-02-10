# Basic Features di Elasticsearch

## Daftar Isi
1.  [Tipe Data di ES](#tipe-data-di-es)
2.  [Basic Search Query menggunakan Match dan Term](#basic-search-query-menggunakan-match-dan-term)
    -   [Pencarian menggunakan Match](#pencarian-menggunakan-match)
    -   [Pencarian menggunakan Term](#pencarian-menggunakan-term)
3.  [Sort dan Pagination](#sort-dan-pagination)
    -   [Sort](#sort)
    -   [Pagination](#pagination)
4.  [Fleksibel Query menggunakan Boolean Query](#fleksibel-query-menggunakan-boolean-query)
    -   [Must (Wajib Ada)](#must)
    -   [Should (Sebaiknya Ada)](#should)
    -   [Must Not (Tidak Boleh Ada)](#must-not)
    -   [Filter (Filter dengan Caching)](#filter)
    -   [Kombinasi Boolean Query](#kombinasi-boolean-query)

---

## Tipe Data di ES

Elasticsearch memiliki mapping (schema) untuk setiap field. Tipe data yang paling umum digunakan adalah:

1.  **String Types**:
    -   `text`: Digunakan untuk **full-text search** (seperti isi artikel). Data dianalisis (tokenized) menjadi kata-kata dasar.
    -   `keyword`: Digunakan untuk **pencarian eksak** (exact match), sorting, dan aggregations. Data disimpan apa adanya (seperti ID, status, email, kategori).
2.  **Numeric Types**: `long`, `integer`, `short`, `byte`, `double`, `float`, `half_float`, `scaled_float`.
3.  **Date**: Tipe khusus untuk tanggal/waktu. Bisa berupa string ("2023-01-01") atau long (epoch millis).
4.  **Boolean**: `true` dan `false`.
5.  **Binary**: Menyimpan data Base64 encoded string.
6.  **Complex Variants**:
    -   `object`: Dokumen JSON bersarang.
    -   `nested`: Array objek yang di-indeks secara independen (memungkinkan query yang lebih akurat pada array objek).

---

## Basic Search Query menggunakan Match dan Term

### Pencarian menggunakan Match
Query `match` adalah standar untuk pencarian teks penuh. Elasticsearch akan menganalisis input pencarian (misalnya mengubah ke huruf kecil) sebelum mencocokkannya dengan inverted index.

**Python Snippet:**
```python
# Mencari dokumen dimana field 'judul' mengandung kata "belajar" ata "elasticsearch"
# Input "Belajar ELASTICSEARCH" akan di-lowercase menjadi "belajar" dan "elasticsearch"
response = es.search(
    index="produk",
    body={
        "query": {
            "match": {
                "judul": "Belajar Elasticsearch"
            }
        }
    }
)
```

### Pencarian menggunakan Term
Query `term` mencari nilai yang **SAMA PERSIS** (exact match). Input pencarian **TIDAK** dianalisis. Sangat cocok untuk field bertipe `keyword`, angka, boolean, atau tanggal. Jangan gunakan `term` untuk field `text`.

**Python Snippet:**
```python
# Mencari dokumen yang memiliki status SAMA PERSIS dengan "active"
# Jika di index tersimpan "Active", pencarian ini tidak akan cocok (case sensitive pada keyword)
response = es.search(
    index="users",
    body={
        "query": {
            "term": {
                "status": "active"
            }
        }
    }
)
```

---

## Sort dan Pagination

### Sort
Secara default, hasil pencarian diurutkan berdasarkan skor relevansi (`_score`). Anda bisa mengurutkan berdasarkan field tertentu (misal: harga, tanggal).

**Python Snippet:**
```python
# Mengurutkan berdasarkan 'harga' dari termurah (asc) ke termahal
response = es.search(
    index="produk",
    body={
        "query": {"match_all": {}}, # Ambil semua data
        "sort": [
            {"harga": {"order": "asc"}},
            {"created_at": {"order": "desc"}} # Sorting kedua jika harga sama
        ]
    }
)
```

### Pagination
Untuk mengambil sebagian data (halaman demi halaman), gunakan parameter `from` (mulai dari data ke-berapa) dan `size` (berapa banyak data).

**Python Snippet:**
```python
# Halaman 3 (jika per halaman 10 item)
# from = (page_number - 1) * page_size
# from = (3 - 1) * 10 = 20

response = es.search(
    index="produk",
    body={
        "query": {"match_all": {}},
        "from": 20, # Mulai dari data ke-21
        "size": 10  # Ambil 10 data
    }
)
```

---

## Fleksibel Query menggunakan Boolean Query
Query `bool` (Boolean) adalah query yang paling fleksibel dan sering digunakan. Ia memungkinkan Anda menggabungkan logika `AND`, `OR`, `NOT`, dan `FILTER`.

### Must
Klausa harus muncul (`AND`). Berkontribusi pada perhitungan skor relevansi.

**Contoh:** Judul harus mengandung "Python".
```json
"must": [
    { "match": { "judul": "Python" } }
]
```

### Should
Klausa sebaiknya muncul (`OR`). Jika tidak ada klausa `must`, minimal satu `should` harus cocok. Jika cocok, skor relevansi akan naik.

**Contoh:** Sebaiknya (tidak wajib jika ada 'must') tagged "pemula".
```json
"should": [
    { "term": { "tags": "pemula" } }
]
```

### Must Not
Klausa tidak boleh muncul (`NOT`). Dokumen akan di-filter keluar. Tidak mempengaruhi skor.

**Contoh:** Status tidak boleh "hapus".
```json
"must_not": [
    { "term": { "status": "hapus" } }
]
```

### Filter
Klausa harus muncul (seperti `must`), tetapi **TIDAK MENGHITUNG SKOR**. Lebih cepat dan efisien karena hasilnya bisa di-cache.

**Contoh:** Harga harus di atas 10.000 (range) atau kategori harus "Elektronik" (term).
```json
"filter": [
    { "range": { "harga": { "gte": 10000 } } },
    { "term":  { "kategori": "Elektronik" } }
]
```

### Kombinasi Boolean Query
Contoh Python lengkap menggabungkan semua logika di atas.

**Python Snippet:**
Mencari produk yang:
1.  **HARUS** mengandung kata "Laptop" di nama produk.
2.  **JANGAN** yang merk-nya "BrandX".
3.  **FILTER** harganya di atas 5 juta dan stok tersedia > 0.
4.  **SEBAIKNYA** (boost score) yang warnanya "Hitam".

```python
query = {
    "bool": {
        "must": [
            {"match": {"nama_produk": "Laptop"}}
        ],
        "must_not": [
            {"term": {"merk": "BrandX"}}
        ],
        "filter": [
            {"range": {"harga": {"gt": 5000000}}},
            {"range": {"stok": {"gt": 0}}}
        ],
        "should": [
            {"term": {"warna": "Hitam"}}
        ]
    }
}

response = es.search(index="produk", query=query)

for hit in response['hits']['hits']:
    print(f"Produk: {hit['_source']['nama_produk']}, Skor: {hit['_score']}")
```
