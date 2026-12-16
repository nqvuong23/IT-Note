
- **Elasticsearch**: [http://localhost:9200](http://localhost:9200/)
- **Kibana**: [http://localhost:5601](http://localhost:5601/)

# Elasticsearch

Elasticsearch là một **search engine** dựa trên **Lucene**, hoạt động như một **NoSQL document database** với khả năng tìm kiếm cực nhanh và mạnh mẽ.

## **Khái niệm**

`Index` tương đương với `Table`

`Document` tương đương với `Row`

`Fields` tương đương với `Column`


| Thành phần   | Giải thích ngắn                                                                                     |
| ------------ | --------------------------------------------------------------------------------------------------- |
| **Cluster**  | Một tập hợp các node làm việc cùng nhau để lưu trữ dữ liệu và cung cấp khả năng tìm kiếm            |
| **Node**     | Một instance Elasticsearch, là một máy chủ tham gia vào cluster                                     |
| **Index**    | Tương tự như **database** trong RDBMS – nơi chứa các **document**                                   |
| **Document** | Đơn vị dữ liệu – tương tự như **một row** trong bảng SQL, được lưu dưới dạng **JSON**               |
| **Field**    | Tương tự **column** trong SQL – key trong document                                                  |
| **Shard**    | Elasticsearch chia index thành các phần nhỏ hơn gọi là shard để phân tán và xử lý dữ liệu song song |
| **Replica**  | Bản sao của các shard để đảm bảo tính sẵn sàng và dự phòng khi có lỗi xảy ra                        |


```
Cluster
├── Node 1
│   ├── Shard 1 (Index: medicines)
│   └── Shard 2 (Index: logs)
├── Node 2
│   ├── Shard 3 (Index: medicines) [Replica of Shard 1]
│   └── Shard 4 (Index: logs) [Replica of Shard 2]
└── ...
```

**Mapping** (Ánh xạ)

- Giống như **schema**: xác định kiểu dữ liệu của các field (`text`, `keyword`, `date`, `integer`,...).

**Analyzer** (Bộ phân tích từ)

- Dùng để **phân tích và tách từ khóa** khi index và tìm kiếm.
    
- Ví dụ: `"pain relief"` sẽ được tách thành `["pain", "relief"]`.
    
- Có nhiều loại analyzer: `standard`, `whitespace`, `ngram`, `custom`,...

---
## Cách hoạt động tổng quát

### 🏗 Khi dữ liệu được ghi (indexing)

1. Người dùng gửi dữ liệu dạng JSON đến Elasticsearch.
    
2. Elasticsearch **index** (phân tích và lưu trữ) document đó vào **shard** thích hợp.
    
3. Dữ liệu được ghi vào **primary shard**, sau đó sao chép ra **replica shard** (nếu có).


### 🔍 Khi thực hiện tìm kiếm (search)

1. Truy vấn được gửi đến một **coordinating node**.
    
2. Node này phân phối truy vấn tới các shard liên quan (primary hoặc replica).
    
3. Các shard tìm kiếm dữ liệu phù hợp và trả kết quả về cho node điều phối.
    
4. Kết quả được gom lại, sắp xếp và gửi trả về cho client.

---
## **Các thao tác thường dùng trong Elasticsearch**

### ✅ a. **Indexing (Thêm hoặc cập nhật document)**

- Dùng Kibana Dev Tools

```json
PUT /products/_doc/1
{
  "name": "iPhone 15",
  "price": 999,
  "category": "smartphone"
}
```

- hoặc dùng cURL trong terminal (Linux, macOS, hoặc Git Bash/PowerShell trên Windows) (có xác thực basic auth)

```bash
curl -X PUT "http://localhost:9200/products/_doc/1" -H "Content-Type: application/json" -d '{
  "name": "iPhone 15",
  "price": 999,
  "category": "smartphone"
}'
```

- **`products`** là tên index, nếu chưa có sẽ tự tạo 
    
- **`_doc`** là type (từ ES 7.x trở đi gần như bỏ type, nhưng `_doc`  vẫn cần phải có trong url, `_doc` không phải tên của document).
    
- **`1`** là ID của document, nếu không ghi sẽ tự động tạo id ngẫu nhiên
    
- Elasticsearch sẽ phân tích dữ liệu và lưu trữ nó.
	
- Nếu document đã tồn tại, sẽ bị ghi đè

---
### 🔎 b. **Searching (Tìm kiếm dữ liệu)**

| Thành phần          | Mô tả                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| `query`             | Truy vấn chính để tìm document                                          |
| `sort`              | Mảng các tiêu chí sắp xếp (theo field, mặc định là `relevance score`)   |
| `size`              | Số lượng document muốn lấy (mặc định là 10 nếu không khai báo)          |
| `from` _(tuỳ chọn)_ | Chỉ định offset, dùng cho phân trang (`from: 10` để bỏ qua 10 dòng đầu) |

```json
GET /products/_search
{
  "query": {
    "match": {
      "name": "iPhone"
    }
  },
  "sort": [
    { "price": "asc" }   // sắp xếp tăng dần theo price
  ],
  "size": 10            //  lấy 10 document đầu tiên
}
```

```bash
curl -u username:password -X GET "http://localhost:9200/products/_search" -H "Content-Type: application/json" -d '
{
  "query": {
    "match": {
      "name": "iPhone"
    }
  },
  "sort": [
    { "price": "asc" }   // sắp xếp tăng dần theo price
  ],
  "size": 10            //  lấy 10 document đầu tiên
}'
```

- Dùng **`match`** query để tìm các document có chứa từ "iPhone" trong trường `name`.

---
### 📌 c. **Filtering (Lọc dữ liệu)**

| Thành phần | Mục đích / Chức năng chính                                                       | Có tính `_score`? | Dữ liệu phải khớp?                         | Dùng khi nào?                                                                           | Chú thích                           |
| ---------- | -------------------------------------------------------------------------------- | ----------------- | ------------------------------------------ | --------------------------------------------------------------------------------------- | ----------------------------------- |
| `must`     | **Bắt buộc khớp** điều kiện, có ảnh hưởng đến điểm phù hợp `_score`              | ✅ Có              | ✅ Phải khớp                                | Dùng với truy vấn tìm kiếm văn bản (`match`, `multi_match`) cần sắp xếp theo độ phù hợp | Giống `if (A && B)`                 |
| `filter`   | **Bắt buộc khớp**, **không ảnh hưởng đến _score_**, tối ưu hiệu năng (nhanh hơn) | ❌ Không           | ✅ Phải khớp                                | Dùng để lọc kết quả theo các tiêu chí cụ thể như `term`, `range`, `keyword`             | Giống `must` nhưng ko tính `_score` |
| `should`   | **Khuyến khích khớp** (có thể khớp hoặc không), làm tăng `_score` nếu khớp       | ✅ Có              | ❌ Không bắt buộc (trừ khi không có `must`) | Dùng để tăng điểm hoặc mở rộng tìm kiếm (giống OR)                                      |                                     |
| `must_not` | **Không được khớp**, loại bỏ kết quả nào khớp điều kiện này                      | ❌ Không           | ❌ Không được khớp                          | Dùng để loại trừ dữ liệu không mong muốn                                                | Giống `if (!(A && B))`              |

📌 Lưu ý: 
- Khi dùng `should` **một mình** (không có must/filter/must_not), thì cần thêm `"minimum_should_match": 1` để bắt buộc ít nhất 1 điều kiện đúng.
	
- Vì `should` chỉ nên dùng để gợi ý tăng `_score` nếu khớp, nên `should` ko xét match hay không (must/filter/must_not sẽ đảm nhận việc này).

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "laptop" } }
      ],
      "filter": [
        { "term": { "status": "active" } },
        { "range": { "price": { "lte": 1500 } } }
      ],
      "should": [
        { "match": { "brand": "dell" } },
        { "match": { "brand": "asus" } }
      ],
      "must_not": [
        { "term": { "category": "refurbished" } }
      ]
    }
  }
}
```

```bash
curl -u username:password -X GET "http://localhost:9200/products/_search" -H "Content-Type: application/json" -d '
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "laptop" } }
      ],
      "filter": [
        { "term": { "status": "active" } },
        { "range": { "price": { "lte": 1500 } } }
      ],
      "should": [
        { "match": { "brand": "dell" } },
        { "match": { "brand": "asus" } }
      ],
      "must_not": [
        { "term": { "category": "refurbished" } }
      ]
    }
  }
}'
```

**👉 Ý nghĩa:**

- `must`: sản phẩm phải chứa từ "laptop" trong `title`.
    
- `filter`: chỉ sản phẩm có `status: active` và `price <= 1500`.
    
- `should`: nếu là thương hiệu "dell" hoặc "asus" thì được ưu tiên điểm cao hơn.
    
- `must_not`: loại trừ sản phẩm thuộc `category: refurbished`.

---
### 🗑 d. **Delete document**

- Xóa 1 document 

```json
DELETE /products/_doc/1
```

- Xóa 1 index

```json
curl -X DELETE "http://localhost:9200/products"
```

- Xóa toàn bộ document trong 1 index, ko xóa index đó

```json
curl -X POST "http://localhost:9200/<index_name>/_delete_by_query" -H 'Content-Type: application/json' -d '
{
  "query": {
    "match_all": {}
  }
}'
```

---
### 📝 e. **Update document**

```json
POST /products/_doc/1/_update
{
  "doc": {
    "price": 899
  }
}
```

---

### 📊 f. **Aggregation (Tổng hợp dữ liệu)**

```json
GET /products/_search
{
  "size": 0,
  "aggs": {
    "avg_price": {
      "avg": { "field": "price" }
    }
  }
}
```

- Tính trung bình giá sản phẩm (`avg` aggregation).

---
### g. Xem dữ liệu

`cluster health`: một api quản lý (management API) trong Elasticsearch

- Xem danh sách tất cả các index với health, docs, count,...

```bash
curl -u username:password -X GET "http://localhost:9200/_cat/indices?v"
```

| Trạng thái | Ý nghĩa                                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------- |
| `green`    | Tốt! Tất cả các shard (primary + replica) đều hoạt động bình thường                                                 |
| `yellow`   | Tạm ổn – tất cả primary shard đã được gán, **nhưng một số replica chưa được gán** (thường xảy ra khi chỉ có 1 node) |
| `red`      | Lỗi nghiêm trọng – **có primary shard chưa được gán** => mất dữ liệu hoặc không thể truy vấn                        |

| Cột                | Ý nghĩa                                                            |
| ------------------ | ------------------------------------------------------------------ |
| **health**         | Tình trạng **cluster health** của index: `green`, `yellow`, `red`. |
| **status**         | Trạng thái của index (`open` hoặc `closed`).                       |
| **index**          | Tên của index.                                                     |
| **uuid**           | ID nội bộ dùng để định danh index.                                 |
| **pri**            | Số lượng **primary shards** (mảnh dữ liệu chính).                  |
| **rep**            | Số lượng **replica shards** (bản sao).                             |
| **docs.count**     | Số lượng **document** (dữ liệu) hiện có trong index.               |
| **docs.deleted**   | Số lượng document đã bị xóa (nhưng chưa giải phóng bộ nhớ).        |
| **store.size**     | Tổng dung lượng của index (cả primary và replica).                 |
| **pri.store.size** | Dung lượng chỉ của **primary shards**.                             |
| **dataset.size**   | Tổng dung lượng thực tế đã lưu. (Tương tự `store.size`, mới hơn).  |

---
#### **Kiểm tra trạng thái cluster và node**

| Lệnh                               | Mô tả                                                           | Ví dụ                                                              |
| ---------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------ |
| `GET _cluster/health`              | Trạng thái sức khỏe của toàn cluster (`green`, `yellow`, `red`) | `curl -X GET "localhost:9200/_cluster/health?pretty"`              |
| `GET _cluster/health/<index_name>` | Trạng thái sức khỏe của index (`green`, `yellow`, `red`)        | `curl -X GET "localhost:9200/_cluster/health/<index_name>?pretty"` |
| `GET _cluster/stats`               | Thống kê tổng quan về cluster (shards, docs, storage, ...)      | `curl -X GET "localhost:9200/_cluster/stats?pretty"`               |
| `GET _nodes`                       | Thông tin các node trong cluster (ID, role, IP, ...)            | `curl -X GET "localhost:9200/_nodes?pretty"`                       |
| `GET _nodes/stats`                 | Thống kê tài nguyên (CPU, RAM, disk, ... của từng node)         | `curl -X GET "localhost:9200/_nodes/stats?pretty"`                 |

---
#### **Quản lý index và trạng thái index**

| Lệnh                          | Mô tả                                                 | Ví dụ                                             |
| ----------------------------- | ----------------------------------------------------- | ------------------------------------------------- |
| `GET _cat/indices?v`          | Danh sách tất cả các index với health, docs count,... | `curl -X GET "localhost:9200/_cat/indices?v"`     |
| `GET /<index_name>`           | Xem thông tin 1 index cụ thể                          | `curl -X GET "localhost:9200/products"`           |
| `GET /<index_name>/_settings` | Xem cài đặt của index                                 | `curl -X GET "localhost:9200/products/_settings"` |
| `GET /<index_name>/_mapping`  | Xem cấu trúc trường dữ liệu (mapping)                 | `curl -X GET "localhost:9200/products/_mapping"`  |
| `GET /_alias`                 | Xem các alias được định nghĩa                         | `curl -X GET "localhost:9200/_alias"`             |

**Các API `/_cat` hiển thị đơn giản (CLI friendly)**

| Lệnh             | Mô tả                               |
| ---------------- | ----------------------------------- |
| `_cat/indices?v` | Danh sách index                     |
| `_cat/health?v`  | Health cluster nhanh                |
| `_cat/nodes?v`   | Trạng thái node                     |
| `_cat/shards?v`  | Trạng thái shard                    |
| `_cat/aliases?v` | Danh sách alias                     |
| `_cat/count?v`   | Số lượng doc trong từng index       |
| `_cat/plugins?v` | Plugin được cài trong Elasticsearch |

---
#### **Kiểm tra dữ liệu (documents)**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`GET /<index_name>/_search`|Tìm kiếm dữ liệu (truy vấn)|`curl -X GET "localhost:9200/products/_search"`|
|`GET /<index>/_doc/<id>`|Lấy 1 document theo ID|`curl -X GET "localhost:9200/products/_doc/1"`|
|`GET /<index>/_count`|Đếm số lượng document trong index|`curl -X GET "localhost:9200/products/_count"`|
|`GET /<index>/_search?size=0`|Đếm & thống kê không lấy dữ liệu|`curl -X GET "localhost:9200/products/_search?size=0"`|

---
#### **Thống kê – Aggregation**

| Lệnh                               | Mô tả                                         | Ví dụ                |
| ---------------------------------- | --------------------------------------------- | -------------------- |
| `POST /<index>/_search` với `aggs` | Thực hiện các truy vấn thống kê, nhóm dữ liệu | (xem ví dụ dưới đây) |

**Ví dụ: đếm số lượng sản phẩm theo category**

```json
POST /products/_search
{
  "size": 0,
  "aggs": {
    "by_category": {
      "terms": {
        "field": "category.keyword"
      }
    }
  }
}
```

---
## Elasticsearch Query Data

### Elasticsearch Query DSL

Elasticsearch sử dụng **Query DSL (Domain Specific Language)** — một dạng JSON để mô tả các truy vấn tìm kiếm. Có 2 loại truy vấn chính:

|Loại Truy vấn|Mục đích|
|---|---|
|**Query**|Tìm kiếm dựa trên điểm số phù hợp (relevance score) — dùng cho full-text search|
|**Filter**|Lọc chính xác không tính điểm số — dùng cho điều kiện logic, range, v.v.|

**Relevance Score là gì?**

Khi bạn gửi một truy vấn tìm kiếm (ví dụ: `match`, `multi_match`, `match_phrase`...), Elasticsearch không chỉ **kiểm tra có hay không**, mà còn **đánh giá mức độ phù hợp** của từng document với truy vấn bạn nhập.

➡️ Kết quả tìm kiếm được **xếp hạng** dựa trên **điểm số phù hợp (relevance score)** – hay còn gọi là `_score`.

Elasticsearch sử dụng mô hình tính điểm dựa trên **BM25** (một thuật toán hiện đại hơn TF-IDF).

Điểm số `_score` cao hơn nghĩa là document đó **phù hợp hơn với truy vấn**.

```json
_score = TF * IDF * Field Normalization
```

| Thành phần                           | Ý nghĩa                                                                |
| ------------------------------------ | ---------------------------------------------------------------------- |
| **TF** (Term Frequency)              | Tần suất xuất hiện của từ khóa trong document                          |
| **IDF** (Inverse Document Frequency) | Độ hiếm của từ khóa (ít xuất hiện trong nhiều document → điểm cao hơn) |
| **Field Norm**                       | Làm giảm ảnh hưởng của văn bản dài                                     |

**Ví dụ minh họa**

- Dữ liệu:

```json
{ "name": "Wireless Headphones with Noise Cancellation" }
{ "name": "Headphones" }
{ "name": "Bluetooth Wireless Earbuds" }
```

- Truy vấn:

```json
{
  "query": {
    "match": {
      "name": "wireless headphones"
    }
  }
}
```

**Kết quả:**

- Document 1: `_score = 2.5` (chứa cả "wireless" và "headphones" → điểm cao)
    
- Document 2: `_score = 1.0` (chỉ có "headphones")
    
- Document 3: `_score = 1.8` (có "wireless", gần đúng)

➡️ Elasticsearch **xếp hạng** theo `_score`, ưu tiên kết quả phù hợp nhất.

---
### Truy vấn cơ bản (Basic Queries)

#### 1. **Match Query**

- Tìm kiếm **full-text** gần đúng
- Phân tích văn bản và so khớp theo độ phù hợp (`_score`)
- Tốt cho tìm kiếm nội dung từ người dùng.
- Khi tìm kiếm cụm từ có khoảng trắng ở giữa --> `match` sẽ tách ra từng từ riêng lẻ

```json
{
  "query": {
    "match": {
      "title": "smartphone"
    }
  }
}
```

---
#### 2. **Term Query** 

- Tìm **chính xác** (không phân tích văn bản)
- So sánh đúng 100%, thường dùng với `keyword`
- Dùng cho slug, id, trạng thái...

```json
{
  "query": {
    "term": {
      "status": "active"
    }
  }
}
```

---
#### **Match Phrase** 

- Tìm **đúng cụm từ** theo thứ tự
- Yêu cầu từ đúng vị trí và thứ tự
- Giống tìm câu/cụm chính xác

```json
{
  "query": {
    "match_phrase": {
      "description": "wireless headphones"
    }
  }
}
```

---
#### 4. **Range Query** 

- Tìm theo khoảng số/ngày
- So sánh >=, <=, >, <
- Dùng với giá, ngày, tuổi, số lượng

```json
{
  "query": {
    "range": {
      "price": {
        "gte": 100,
        "lte": 500
      }
    }
  }
}
```

---
#### 5. **Bool Query** 

- Kết hợp nhiều điều kiện
- `must`, `should`, `must_not`, `filter`
- Cấu trúc đa điều kiện linh hoạt nhất

```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "headphones" }},
        { "range": { "price": { "lte": 300 }}}
      ],
      "filter": [
        { "term": { "status": "active" }}
      ]
    }
  }
}
```

---
### Truy vấn nâng cao (Advanced Queries)

#### 1. **Fuzzy Query** 

- Tìm gần đúng (sai chính tả)
- Cho phép sai ký tự (Levenshtein distance)
- Tốt khi tìm tên người, sản phẩm gõ sai

```json
{
  "query": {
    "match": {
      "name": {
        "query": "iphine",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

| Truy vấn              | Có tính `_score`?                    | Có hỗ trợ `fuzziness`? | Ghi chú                                                                   |
| --------------------- | ------------------------------------ | ---------------------- | ------------------------------------------------------------------------- |
| `match`               | ✅ Có                                 | ✅ Có                   | Phân tích text, hỗ trợ fuzzy (`fuzziness: "AUTO"` hoặc số cụ thể)         |
| `multi_match`         | ✅ Có                                 | ✅ Có                   | Dùng cho nhiều trường, hỗ trợ fuzzy                                       |
| `match_phrase`        | ✅ Có                                 | ❌ Không                | So khớp cụm từ chính xác (có `slop`, nhưng không có `fuzziness`)          |
| `match_phrase_prefix` | ✅ Có                                 | ❌ Không                | Tìm cụm từ theo tiền tố                                                   |
| `term`                | ✅ Có                                 | ❌ Không                | So khớp chính xác (không phân tích, không fuzzy)                          |
| `terms`               | ✅ Có                                 | ❌ Không                | So khớp 1 trong nhiều giá trị (giống `IN`)                                |
| `wildcard`            | ✅ Có                                 | ❌ Không                | Cho phép `*` và `?`, nhưng không phải là `fuzziness`                      |
| `prefix`              | ✅ Có                                 | ❌ Không                | Tìm theo tiền tố                                                          |
| `range`               | ✅ Có                                 | ❌ Không                | So sánh số, ngày (gt, lt, gte, lte)                                       |
| `exists`              | ❌ Không                              | ❌ Không                | Chỉ kiểm tra trường có tồn tại hay không                                  |
| `ids`                 | ❌ Không                              | ❌ Không                | Tìm theo danh sách `_id`                                                  |
| `bool`                | ✅ Có (nếu chứa truy vấn có `_score`) | ❌ Không                | Bản thân `bool` không có `_score`, nhưng sẽ tổng hợp từ các truy vấn con  |
| `constant_score`      | ❌ Không                              | ✅ Có nếu chứa `match`  | Dùng để loại bỏ scoring, nhưng vẫn hỗ trợ fuzzy nếu có truy vấn bên trong |
| `script_score`        | ✅ Có                                 | ✅ Tuỳ bạn viết script  | Dùng để tính `_score` bằng công thức riêng                                |

---
#### 2. **Wildcard / Regexp Query**

- Tìm kiếm với ký tự đại diện (`*`, `?`)
- Hoạt động như LIKE trong SQL
- Không dùng được với `text`, phải là `keyword`

```json
{
  "query": {
    "wildcard": {
      "name": "sams*"
    }
  }
}
```

---
#### 3. **Multi-match Query** 

- Tìm trên nhiều field cùng lúc
- Dùng `match` nhưng với nhiều trường
- Tốt cho ô tìm kiếm toàn văn
- Nếu muốn tìm kiếm cụm từ có khoảng trắng ở giữa --> dùng `"type": "phrase"` (có thể nhưng ko chính xác tuyệt đối) hoặc tốt nhất nên chuyển qua `match-phrase`

```json
{
  "query": {
    "multi_match": {
      "query": "wireless",
      "fields": ["title", "description"]
    }
  }
}
```

**Tổng hợp các trường bên trong multi-match hoặc match**

| Trường                 | Áp dụng cho            | Kiểu dữ liệu        | Ý nghĩa / Tác dụng                                                                                                 |
| ---------------------- | ---------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `query`                | `match`, `multi_match` | `string`            | Cụm từ hoặc từ khóa cần tìm                                                                                        |
| `fields`               | `multi_match`          | `array of strings`  | Danh sách các trường tìm kiếm, có thể gán trọng số (ví dụ: `"name^3"`)                                             |
| `type`                 | `multi_match`          | `string`            | Cách tìm trên nhiều field:  <br>`best_fields` (mặc định), `most_fields`, `phrase`, `cross_fields`, `phrase_prefix` |
| `operator`             | `match`, `multi_match` | `string`            | `"or"` (mặc định) hoặc `"and"` – tất cả từ phải khớp                                                               |
| `fuzziness`            | `match`, `multi_match` | `"AUTO"` \| `int`   | Cho phép sai ký tự – tìm gần đúng                                                                                  |
| `minimum_should_match` | `match`, `multi_match` | `string` \| `int`   | Tỷ lệ/số từ phải khớp, ví dụ `"70%"` hoặc `"2"`                                                                    |
| `analyzer`             | `match`, `multi_match` | `string`            | Analyzer cụ thể để phân tích text trước khi tìm kiếm                                                               |
| `boost`                | `match`, `multi_match` | `float`             | Trọng số của query (ảnh hưởng đến `_score`)                                                                        |
| `zero_terms_query`     | `match`                | `"none"` \| `"all"` | Nếu `query` rỗng → `"none"` (mặc định) hoặc `"all"` để trả toàn bộ dữ liệu                                         |
| `tie_breaker`          | `multi_match`          | `float` (0.0–1.0)   | Với `best_fields`, ảnh hưởng cách điểm từ các field khác nhau được gộp lại                                         |

---
#### 4. **Prefix Query**

- Tìm các từ bắt đầu bằng chuỗi
- Giống `title LIKE 'sam%'`
- Tốt cho autocomplete cơ bản

```json
{
  "query": {
    "prefix": {
      "name": "iph"
    }
  }
}
```

---
#### 5. **Highlighting**

- Tô đậm phần phù hợp trong kết quả
- Thêm `highlight` vào truy vấn
- Dùng để gợi ý UI tìm kiếm, highlight từ tìm thấy

```json
{
  "query": {
    "match": {
      "description": "wireless"
    }
  },
  "highlight": {
    "fields": {
      "description": {}
    }
  }
}
```

---
### Truy vấn phân tích (Aggregation)

#### 1. **Group by Field (Terms Aggregation)**

```json
{
  "aggs": {
    "by_status": {
      "terms": {
        "field": "status"
      }
    }
  }
}
```

---
#### 2. **Avg, Min, Max, Sum Aggregation**

```json
{
  "aggs": {
    "avg_price": {
      "avg": {
        "field": "price"
      }
    }
  }
}
```

---
## Set up

### User

User: `elastic`
Passoword: `nguyenquocvuong160705`

### Run 

Mở dịch vụ elasticsearch-service

```
~\elasticsearch-8.17.4\bin>\bin\elasticsearch-service.bat start
```

### Show Password

```
~\elasticsearch-8.17.4\bin>\bin\elasticsearch-reset-password -u elastic
```
### Reset Password

```
~\elasticsearch-8.17.4\bin>\bin\elasticsearch-reset-password -i -u elastic
```

### Manage elasticsearch-service as a service on Windows

```
~\elasticsearch-8.17.4\bin>elasticsearch-service.bat [options]
```

| **option** | description                                                                  |
| ---------- | ---------------------------------------------------------------------------- |
| `install`  | Install Elasticsearch as a service                                           |
| `remove`   | Remove the installed Elasticsearch service (and stop the service if started) |
| `start`    | Start the Elasticsearch service (if installed)                               |
| `stop`     | Stop the Elasticsearch service (if started)                                  |
| `manager`  | Start a GUI for managing the installed service                               |
|            |                                                                              |
### Disable HTTPS on elasticsearch

Acseess:

```
~\elasticsearch-8.17.4\config\elasticsearch.yml
```

Edit:

```
xpack.security.http.ssl:
  enabled: true // chuyển thành false
  keystore.path: certs/http.p12
```

### Generate a new enrollment token

```
~\bin\elasticsearch-create-enrollment-token.bat --scope kibana
```

### Cấu hình để express.js kết nối tới elasticsearch

```yml
# Mở kết nối trên tất cả các IP
http.host: 0.0.0.0
http.port: 9200

# Bật CORS để Express.js có thể truy cập
http.cors.enabled: true
http.cors.allow-origin: "http://localhost:3000"

# Bật bảo mật (hoặc tắt nếu không cần)
xpack.security.enabled: true
xpack.security.http.ssl.enabled: false
xpack.security.transport.ssl.enabled: false
```

---
# Kibana

## Config

Go to file `kibana.yml` and edit (the same of elasticsearch)

## Set Kibana as window background service with nssm


## Kiểm tra dữ liệu trong Elasticsearch

Bật CMD

```
curl -XGET -u "elastic:nguyenquocvuong160705" "http://localhost:9200/drugs/_count?pretty"
```

```
curl -XGET -u "elastic:nguyenquocvuong160705" "http://localhost:9200/drugs/_search?pretty"
```

```
curl -XGET -u "elastic:nguyenquocvuong160705" "http://localhost:9200/drugs/_mapping?pretty"
```

---
# Logstash

## Vì sao dùng Logstash

1. **Elasticsearch**
	
	- Là nơi **lưu trữ và lập chỉ mục dữ liệu log**.
	    
	- Nhận dữ liệu **đã được định dạng sẵn** (JSON, v.v).
	    
	- **Không tự xử lý log raw** (thô) hoặc các định dạng lạ

2. **Kibana**
	
	- Là **giao diện web** để **hiển thị dữ liệu từ Elasticsearch**.
	    
	- Không xử lý dữ liệu đầu vào, chỉ lấy và hiển thị thôi.

3. **Logstash**

| Tính năng của Logstash | Giải thích ngắn                                       |
| ---------------------- | ----------------------------------------------------- |
| 📥 **Thu thập**        | Nhận log từ file, TCP, UDP, Kafka, ...                |
| 🔧 **Xử lý / Parse**   | Tách các trường (fields), đổi định dạng, lọc, gắn thẻ |
| 📤 **Gửi dữ liệu đi**  | Đẩy log đã xử lý đến Elasticsearch                    |

**Tóm gọn:** Logstash giống như **máy lọc nước** → lọc log thô thành log sạch dễ hiểu cho Elasticsearch và Kibana.

## Ví dụ thực tế: 

- Suricata sinh ra file `eve.json` như vầy:

```json
{
  "timestamp": "2024-04-25T10:20:30.000Z",
  "src_ip": "192.168.1.5",
  "dest_ip": "192.168.2.10",
  "event_type": "alert",
  "alert": {
    "signature": "ET MALWARE Possible Malicious Traffic",
    "severity": 2
  }
}
```

- Elasticsearch sẽ hiểu được nếu bạn **gửi đúng định dạng** như trên.
    
- Nhưng nếu log bị lộn xộn, xuống dòng lung tung, hoặc cần **chuyển đổi, lọc bớt**, thì **Logstash là lựa chọn hợp lý**.

---
## ✅ Khi nào **KHÔNG cần Logstash?**

- Khi Suricata đã sinh log JSON chuẩn.
    
- Và bạn dùng **Filebeat** hoặc trực tiếp gửi log vào Elasticsearch.

---

## ✅ Khi nào **NÊN dùng Logstash?**

- Cần phân tích sâu, gắn thêm thông tin (geo-IP, domain name, v.v).
    
- Cần lọc log, bỏ bớt noise.
    
- Có nhiều nguồn log khác nhau muốn gom chung.