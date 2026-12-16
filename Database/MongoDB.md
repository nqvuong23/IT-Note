# Các khái niệm

## Cluster

- Là 1 `Cụm cơ sở dữ liệu`, là **một cái server (hoặc nhóm server)** để lưu trữ và quản lý dữ liệu MongoDB.
	
- - Khi dùng **MongoDB Atlas (cloud)**, một **Cluster** giống như một cái "ổ cứng online" chứa nhiều **database**.
    
- Mỗi Cluster có thể có **nhiều database**, như trong MySQL có thể có nhiều database trong cùng 1 server.

🧠 **Tưởng tượng:** Cluster = "máy chủ MongoDB", giống như một căn chung cư, mỗi phòng là một database.

## Collection

- Trong MongoDB, **collection giống như một bảng (table)** trong MySQL.
	
- Một database có thể có nhiều **collection**: ví dụ `users`, `products`, `orders`.
    
- Tuy nhiên, collection **không ràng buộc cứng cấu trúc** như bảng SQL

🧠 **Tưởng tượng:** Collection = "một bảng lưu thông tin người dùng, sản phẩm,...", như bảng Excel.

## Document

Đây là **đơn vị dữ liệu nhỏ nhất**, giống như một **record (bản ghi)** trong SQL, nhưng ở dạng **JSON**.

Ví dụ, document trong collection `users` có thể là:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "age": 25
}
```

🧠 **Tưởng tượng:** Document = "một dòng trong bảng", nhưng dạng **JSON mềm dẻo**, không cần tuân theo cấu trúc cứng.

Vì MongoDB là **NoSQL**, nên **có thể lưu các document với cấu trúc khác nhau (các fields khác nhau)** trong cùng một collection – nó không ép buộc như MySQL.

## **Schema** & **Model** – (Khi dùng Mongoose)

**Schema:** Dùng để **định nghĩa cấu trúc** của document trong collection: field nào có kiểu gì, có bắt buộc không, có validate không,... hữu ích khi thực hiện các thao tác CRUD với database

```js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: String,
  email: { type: String, required: true },
  age: Number
});
```

| Không dùng schema (MongoDB thuần) | Dùng schema (Mongoose)     |
| --------------------------------- | -------------------------- |
| Thoải mái, nhanh test             | Chặt chẽ, chuyên nghiệp    |
| Dễ nhầm dữ liệu                   | Có kiểm tra kiểu, validate |
| Không cần định nghĩa trước        | Phải định nghĩa rõ ràng    |
| Dễ sinh lỗi lúc chạy              | Bắt lỗi ngay lúc lưu       |

**Model**

- Là **phiên bản hoạt động của schema**.
    
- Dùng để tạo, đọc, cập nhật, xóa dữ liệu (CRUD).



# Các phương pháp đồng bộ dữ liệu giữa MongoDB và Elasticsearch

- Sử dụng Change Streams của MongoDB:
- Thư viện `mongosync`
- Đồng bộ theo lịch trình (Batch Processing)

### 🔄 Đồng bộ bằng cách nào?

Bạn có thể dùng:

- **MongoDB Change Streams** → realtime sync với Elasticsearch.
    
- Dùng công cụ như:
    
    - [Mongo Connector (khá cũ)](https://github.com/yougov/mongo-connector)
        
    - [Monstache (dành cho MongoDB → Elasticsearch)](https://github.com/rwynn/monstache)
        
- Hoặc tự viết script để sync định kỳ hoặc realtime.