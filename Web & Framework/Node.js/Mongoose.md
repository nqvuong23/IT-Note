# Mongoose : object modal driver

**Mongoose** là một **Object Data Modeling (ODM) library** cho MongoDB và Node.js.

Nói đơn giản:

- Nó là **công cụ giúp bạn thao tác với MongoDB dễ hơn, sạch hơn, an toàn hơn**, theo kiểu hướng đối tượng.
    
- Giống như bạn viết code với MySQL thì hay dùng **ORM như Sequelize**, thì MongoDB có **Mongoose**.

---
## 🧠 So sánh khi có và không có Mongoose:

| Tính năng                   | MongoDB thuần        | Dùng Mongoose       |
| --------------------------- | -------------------- | ------------------- |
| Cần schema                  | ❌ Không bắt buộc     | ✅ Có thể định nghĩa |
| Có validate dữ liệu         | ❌ Không sẵn          | ✅ Có sẵn, mạnh mẽ   |
| Viết code CRUD dễ, sạch hơn | ❌ Viết dài, thủ công | ✅ Code ngắn gọn     |
| Hỗ trợ middleware (hooks)   | ❌ Không có           | ✅ Có                |
| Hỗ trợ OOP với Model        | ❌ Không              | ✅ Có                |

---
## Install

```
npm install mongoose
```

```
// Using Node.js `require()`
const mongoose = require('mongoose');

// Using ES6 imports
import mongoose from 'mongoose';
```

---
## Connection 

```
await mongoose.connect('mongodb://127.0.0.1/my_database');
```

```
.connect()

.createConneciton()
```

**`mongoose.connect()`:**

- **Tạo và sử dụng kết nối mặc định:** Đây là phương thức phổ biến nhất được sử dụng khi bạn chỉ cần một kết nối duy nhất đến một cơ sở dữ liệu MongoDB.
- Khi bạn gọi `mongoose.connect()`, nó sẽ tạo ra một kết nối mặc định. Tất cả các models bạn định nghĩa sau đó bằng `mongoose.model()` sẽ tự động được liên kết với kết nối mặc định này.
- Bạn có thể truy cập kết nối mặc định này thông qua `mongoose.connection`.
- `mongoose.connect()` thường được gọi một lần duy nhất trong ứng dụng của bạn, thường là ở điểm khởi đầu.
- Nó trả về một promise (kể từ Mongoose 5.x) hoặc chấp nhận một callback để xử lý kết quả kết nối hoặc lỗi ban đầu.


**`mongoose.createConnection()`:**

- **Tạo một kết nối mới và độc lập:** Phương thức này cho phép bạn tạo nhiều kết nối khác nhau đến cùng một hoặc nhiều cơ sở dữ liệu MongoDB.
- Khi bạn gọi `mongoose.createConnection()`, nó sẽ trả về một đối tượng `Connection` mới. Các models được tạo bằng phương thức `model()` **trên đối tượng `Connection` cụ thể này** sẽ được liên kết với kết nối đó, chứ không phải kết nối mặc định.
- Điều này hữu ích trong các tình huống:
    - **Kết nối đến nhiều cơ sở dữ liệu:** Ứng dụng của bạn cần tương tác với nhiều cơ sở dữ liệu khác nhau.
    - **Quản lý kết nối riêng biệt:** Bạn muốn có sự kiểm soát tốt hơn đối với vòng đời và cấu hình của từng kết nối (ví dụ: thiết lập pooling khác nhau, xử lý lỗi kết nối riêng biệt).
    - **Ứng dụng đa tenant:** Mỗi tenant có thể có cơ sở dữ liệu riêng.
    - **Testing:** Bạn có thể tạo một kết nối riêng cho mục đích kiểm thử để tránh ảnh hưởng đến kết nối chính.


---
## Create model

```js
mongoose.model(modelName, schema, collectionName);
```

| Tham số          | Kiểu dữ liệu      | Bắt buộc | Ý nghĩa                                                                            |
| ---------------- | ----------------- | -------- | ---------------------------------------------------------------------------------- |
| `modelName`      | `String`          | ✅ Có     | Tên model – thường viết hoa, số ít. VD: `'User'`, `'Product'`                      |
| `schema`         | `mongoose.Schema` | ✅ Có     | Schema định nghĩa cấu trúc dữ liệu                                                 |
| `collectionName` | `String`          | ❌ Không  | Tên collection trong MongoDB (nếu không ghi sẽ tự tạo và đặt tên theo `modelName`) |
Mongoose sẽ kiểm tra xem model có tồn tại chưa, nếu chưa có thì mongoose mới tạo thêm 1 collection.

Quy tắc đặt tên collection của Mongoose: **Book** (model name) -> **books** (collection name), **User** (model name) -> **users** (collection name).

Khi có model, bạn có thể:

- Tạo document mới → `User.create({...})`
    
- Tìm kiếm → `User.find({})`
    
- Cập nhật → `User.updateOne()`
    
- Xóa → `User.deleteOne()`

---
## Các `type` và `validator` trong mongoose

| Kiểu dữ liệu | Mô tả                                             |
| ------------ | ------------------------------------------------- |
| `String`     | Chuỗi văn bản                                     |
| `Number`     | Số (integer, float)                               |
| `Date`       | Ngày giờ                                          |
| `Boolean`    | Đúng / Sai                                        |
| `Buffer`     | Dữ liệu nhị phân                                  |
| `ObjectId`   | Tham chiếu đến document khác (đặc biệt với `ref`) |
| `Array`      | Mảng                                              |
| `Mixed`      | Dữ liệu không xác định trước (bất kỳ kiểu nào)    |
| `Map`        | Tập hợp key-value                                 |
| `Decimal128` | Số chính xác cao (dùng cho tiền tệ)               |

| Option                    | Mô tả                                                                      |
| ------------------------- | -------------------------------------------------------------------------- |
| `required: true`          | Bắt buộc phải có                                                           |
| `unique: true`            | Không trùng lặp (Lưu ý: không phải validator thật, chỉ tạo chỉ mục unique) |
| `default: ...`            | Giá trị mặc định                                                           |
| `enum: [...]`             | Chỉ chấp nhận một trong các giá trị đã định trong mảng                     |
| `min` / `max`             | Giới hạn số hoặc ngày                                                      |
| `minlength` / `maxlength` | Giới hạn độ dài chuỗi                                                      |
| `match: regex`            | Regex để xác thực chuỗi (VD: email, số điện thoại)                         |
| `validate: fn`            | Custom validator function                                                  |
| `trim: true`              | Cắt khoảng trắng đầu/cuối chuỗi                                            |
| `lowercase: true`         | Tự chuyển thành chữ thường                                                 |
| `uppercase: true`         | Tự chuyển thành chữ hoa                                                    |
| `select: false`           | Không lấy trường này khi `.find()` mặc định                                |
| `immutable: true`         | Không thể thay đổi sau khi tạo document                                    |

---
## CRUD cơ bản với Model

| Nhóm     | Hàm                                                                               |
| -------- | --------------------------------------------------------------------------------- |
| Create   | `create()`, `save()`, `insertMany()`                                              |
| Read     | `find()`, `findOne()`, `findById()`, `select()`, `countDocuments()`, `exists()`   |
| Update   | `updateOne()`, `updateMany()`, `findByIdAndUpdate()`, `findOneAndUpdate()`        |
| Delete   | `deleteOne()`, `deleteMany()`, `findByIdAndDelete()`, `findOneAndDelete()`        |
| Nâng cao | `populate()`, `virtuals`, `middleware`, `validate`, `sort()`, `limit()`, `skip()` |

### Tạo document mới (Create)

| Đặc điểm               | `.create()`                                         | `.save()`                                                               |
| ---------------------- | --------------------------------------------------- | ----------------------------------------------------------------------- |
| **Loại hàm**           | Phương thức tĩnh (static method) của Model          | Phương thức thực thể (instance method) của document                     |
| **Tạo & lưu**          | Tạo **và lưu** tài liệu vào DB chỉ trong **1 bước** | Phải **tạo document trước**, sau đó mới gọi `.save()` để lưu            |
| **Tốc độ**             | Nhanh, ngắn gọn hơn                                 | Linh hoạt hơn khi xử lý logic trước khi lưu                             |
| **Sử dụng thường khi** | Tạo và lưu nhanh một tài liệu mới                   | Cần xử lý thêm (validate, hash password, logic tùy chỉnh) trước khi lưu |

```js
Model.create(doc, [callback])
```

- `doc`: là object chứa dữ liệu của document cần tạo.
    
- `callback`: không bắt buộc (nếu không dùng thì bạn nên `await`).

```js
await User.create({ name: 'Alice', email: 'alice@example.com', age: 25 });
```

- `create()` sẽ **tự động tạo một document và lưu vào database ngay lập tức**.

---
```js
const doc = new Model(data);
await doc.save([options]);
```

```js
const user = new User({
  name: "An",
  email: "an@example.com",
  password: "123456"
});

// Có thể xử lý gì đó ở đây trước khi lưu
user.password = await bcrypt.hash(user.password, 10);

await user.save();
```

---
### Tìm kiếm (Read)

`findOne()`

Tìm **một document đầu tiên phù hợp** với điều kiện truy vấn.

```js
Model.findOne(query, [projection], [options])
```

| Tham số      | Ý nghĩa                                                 |
| ------------ | ------------------------------------------------------- |
| `query`      | Điều kiện lọc, ví dụ `{ email: "abc@gmail.com" }`       |
| `projection` | Các trường muốn lấy (`{ name: 1, _id: 0 }`)             |
| `options`    | Các tùy chọn nâng cao như `sort`, `limit`, `skip`, v.v. |

---
`find()`

Tìm **nhiều documents** phù hợp với điều kiện truy vấn.

```js
Model.find(query, [projection], [options])
```

```js
const emailsOnly = await User.find({}, { email: 1, _id: 0 });
// Trả về tất cả user, chỉ hiện trường email
```

---
`findById()`

Tìm document theo **_id** (ID mặc định MongoDB gán).

```js
Model.findById(id, [projection], [options])
```

- `id` phải là một **ObjectId hợp lệ**

```js
const user = await User.findById("661d205ed3a9467cd8aaf189");
// Trả về user có _id tương ứng
```

---
### Cập nhật (Update)

`updateOne()`

- Cập nhật **một document đầu tiên khớp với điều kiện**.

```js
updateOne(filter, update, options)
```

```js
await User.updateOne(
  { email: "user@example.com" },
  { $set: { isVerified: true } }
);
```

---
`updateMany()`

- Cập nhật **tất cả các document khớp điều kiện**.

```js
updateMany(filter, update, options)
```

```js
await User.updateMany(
  { isVerified: false },
  { $set: { status: "inactive" } }
);
```

---
`findByIdAndUpdate()`

```js
findByIdAndUpdate(id, update, options)
```

```js
await User.findByIdAndUpdate(
  "661e888e9e0c3d001f6c1234",
  { $set: { name: "Updated Name" } },
  { new: true, runValidators: true }
);
```

---

| Option                | Mô tả                                                                                                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `new: true`           | Trả về document **sau khi cập nhật** (mặc định là trước)                                                                                                                |
| `runValidators: true` | Áp dụng các validator trong schema                                                                                                                                      |
| `upsert: true`        | Tạo mới nếu không tìm thấy                                                                                                                                              |
| `timestamps: true`    | Tự cập nhật `updatedAt` nếu schema có timestamps                                                                                                                        |
| `setDefaultsOnInsert` | khi document mới được tạo bởi `upsert: true`, **các giá trị mặc định (`default`) trong schema** cũng sẽ được áp dụng cho các trường không được chỉ định trong `update`. |

⚠️ Lưu ý chung khi cập nhật:

- Luôn dùng `{ $set: { ... } }` để tránh ghi đè toàn bộ document.
    
- Nếu cập nhật có điều kiện, nhớ dùng `runValidators: true` để kiểm tra dữ liệu đầu vào.
    
- Không nên dùng `updateOne()` hoặc `findByIdAndUpdate()` để thay đổi dữ liệu nhạy cảm (ví dụ: mật khẩu) mà không có xác thực đi kèm.

---
### Xóa (Delete)

```js
await User.deleteOne({ email: 'alice@example.com' });
await User.findByIdAndDelete(id);
```

## Một số hàm hữu ích

`.countDocuments()`

- **Đếm số lượng document** phù hợp với điều kiện nào đó.

```js
await User.countDocuments({ isVerified: true });
```

`.exists()`

- Kiểm tra xem **có document nào thỏa điều kiện hay không**, trả về `true/false`

```js
const exists = await User.exists({ email: 'test@example.com' });
```

`.select()` – chỉ lấy một vài trường

- Giúp **giảm số lượng trường (field)** được trả về từ MongoDB → tối ưu tốc độ truy vấn và bảo mật (ẩn password, v.v.)

```js
await User.find().select('name age'); // Chỉ trả về name, age
```

---
## **Query nâng cao**

### 🔍 Lọc nâng cao

```js
await User.find({ age: { $gte: 18, $lte: 30 } });
```

### 📄 Phân trang, giới hạn, sắp xếp

```js
await User.find().skip(10).limit(5).sort({ name: 1 }); // Tăng dần, lấy 5 document từ document thứ 11, vì skip 10 document đầu tiên.
```

### 🔎 Tìm gần đúng (Regex)

```js
await User.find({ name: /alice/i }); // Không phân biệt hoa thường
```

### 📄Truy vấn để read data nhanh hơn

Khi bạn truy vấn bằng Mongoose (ví dụ `Model.find()`), mặc định Mongoose sẽ **trả về các document là các đối tượng Mongoose**, gọi là _Mongoose Documents_. Những đối tượng này có rất nhiều "đặc quyền", như:

- `.save()`
    
- `.validate()`
    
- `.populate()`
    
- Tự động mapping field (getter/setter)
    
- Gắn middleware / virtual / method...

Tuy nhiên, **nếu bạn chỉ cần đọc dữ liệu (ví dụ để export, chuyển sang nơi khác)** thì việc giữ lại những tính năng đó là không cần thiết và gây tốn tài nguyên.

`lean()`: **bỏ qua toàn bộ các lớp Mongoose Document**, và trả về **Plain JavaScript Object** (đối tượng thường)

```js
await User.find().lean()
```

| Mục                | Có `.lean()` | Không có `.lean()` |
| ------------------ | ------------ | ------------------ |
| Tốc độ             | ✅ Nhanh hơn  | ❌ Chậm hơn         |
| Dung lượng RAM     | ✅ Ít hơn     | ❌ Nặng hơn         |
| Kết quả trả về     | Plain object | Mongoose Document  |
| Dùng `.save()` lại | ❌ Không được | ✅ Được             |

| Tình huống                            | Dùng `.lean()`? |
| ------------------------------------- | --------------- |
| Chỉ đọc dữ liệu và chuyển đi nơi khác | ✅ Có            |
| Gửi dữ liệu trả về client (API)       | ✅ Có            |
| Cần sửa đổi rồi `.save()` lại         | ❌ Không         |
| Cần xử lý `.populate()`, hook, method | ❌ Không         |

### Join dữ liệu nhiều bảng

- **JOIN bằng `populate`**

```javascript
const products = await Product.find()
  .populate({
    path: "book_id",
    populate: {
      path: "category_id",
      model: "Category",
      select: "name slug"
    },
    select: "title author"
  })
  .select("price soldQuantity");
```

✅ Dễ dùng, code gọn.  
⚠️ Nhưng hơi chậm nếu join nhiều hoặc nhiều dữ liệu.

- **JOIN mạnh bằng `aggregate + $lookup`**

```json
{
  $lookup: {
    from: "<tên_collection_tham_chiếu>",
    localField: "<field_trong_collection_hiện_tại>",
    foreignField: "<field_trong_collection_tham_chiếu>",
    as: "<tên_field_mới_chứa_kết_quả_join>"
  }
}
```

```javascript
Product.aggregate([
  // Join products với books
  {
    $lookup: {
      from: "books",
      localField: "book_id",
      foreignField: "_id",
      as: "book"
    }
  },
  { $unwind: "$book" },

  // Join books với categories
  {
    $lookup: {
      from: "categories",
      localField: "book.category_id",
      foreignField: "_id",
      as: "category"
    }
  },
  { $unwind: "$category" },
  
  // Chỉ giữ field cần cho UI
  {
    $project: {
      _id: 1,    // field của products
      price: 1,  // field của products
      "book.title": 1,
      "book.author": 1,
      "category.name": 1
    }
  }
]);
```

✅ Mạnh mẽ, join phức tạp, sort/filter/group được  
✅ Tối ưu giải quyết dashboard, report  
⚠️ Code dài hơn, phải cẩn thận pipeline

```js
{ $unwind: "$book" }
// tránh lỗi khi mảng rỗng
{ $unwind: { path: "$book", preserveNullAndEmptyArrays: true } }
```

**Lưu ý:** Sau khi dùng `$lookup`, kết quả join luôn trả về **một mảng** (array), ngay cả khi chỉ có **một phần tử**. Ví dụ:

```json
{
  _id: "product123",
  name: "Headphone",
  book: [
    {
      _id: "book567",
      title: "Learn Node.js"
    }
  ]
}
```

Nếu bạn muốn truy cập trực tiếp dữ liệu bên trong `book` (không nằm trong mảng), bạn cần dùng `$unwind`. Sau `$unwind: "$book"` → document được chuyển thành:

```json
{
  _id: "product123",
  name: "Headphone",
  book: {
    _id: "book567",
    title: "Learn Node.js"
  }
}
```

**Lưu ý:** Nếu mảng có **nhiều phần tử**, `$unwind` sẽ **nhân bản document** tương ứng từng phần tử.

**Nếu cần join phức tạp (thêm filter, sort, limit trong join), dùng cú pháp `$lookup` pipeline:**

```json
{
  $lookup: {
    from: "collection_join",
    let: { localFieldVar: "$localField" },
    pipeline: [
      // điều kiện join
      { $match: { $expr: { $eq: ["$foreignField", "$$localFieldVar"] } } },

      // filter bên trong join
      { $match: { status: "active" } },

      // sort trong join
      { $sort: { createdAt: -1 } },

      // limit số document join
      { $limit: 5 },

      // chọn field trả về (1: giữ lại, 0: loại bỏ-ko lấy)
      { $project: { password: 1, __id: 0 } } // Lưu ý: Không được trộn chung 1 và 0 trừ khi có `_id`
    ],
    as: "joinResult"
  }
}
```

**💡 Ví dụ thực tế:**  product → book → category
Giả sử xuất phát từ collection `products`:

- Join `books` theo `book_id`
    
- Chỉ lấy **book đang public**
    
- Sort theo ngày xuất bản mới nhất
    
- Chỉ lấy **1 book** gần nhất
    
- Rồi join tiếp sang `categories`
    
- Filter chỉ lấy **category active**

```javascript
db.products.aggregate([
  {
    $lookup: {
      from: "books",
      let: { bookId: "$book_id" },
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$bookId"] } } },
        { $match: { status: "public" } },
        { $sort: { publishedAt: -1 } },
        { $limit: 1 },
        {
          $lookup: {
            from: "categories",
            let: { categoryId: "$category_id" },
            pipeline: [
              { $match: { $expr: { $eq: ["$_id", "$$categoryId"] } } },
              { $match: { status: "active" } }
            ],
            as: "category"
          }
        },
        { $unwind: "$category" }
      ],
      as: "book"
    }
  },
  { $unwind: "$book" }
])
```