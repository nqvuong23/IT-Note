# Get started

| Bước | Lệnh dùng                                | Mục đích                                              |
| ---- | ---------------------------------------- | ----------------------------------------------------- |
| 1    | `npm install prisma --save-dev`          | Cài Prisma CLI                                        |
| 2    | `npm install @prisma/client`             | Cài Prisma Client dùng trong code                     |
| 3    | `npx prisma init`                        | Khởi tạo Prisma + tạo thư mục `prisma/` + file `.env` |
| 4    | Cấu hình `DATABASE_URL` trong `.env`     | Kết nối đến MySQL                                     |
| 5    | Viết schema trong `prisma/schema.prisma` | Định nghĩa bảng                                       |
| 6    | `npx prisma migrate dev --name init`     | Tạo migration + push lên database                     |
| 7    | Import Prisma vào backend                | Kết nối và chạy query                                 |

---
# Cơ bản về Prisma (Foundation)

## Prisma là gì? 

- **Prisma** là một **open-source next generation ORM** dành cho Node.js và TypeScript, giúp làm việc với database như MySQL, PostgreSQL, SQL Server, MongoDB… theo cách **dễ hiểu – an toàn – tốc độ cao**.

- Nó bao gồm các thành phần sau:
	- **Prisma Client**: Auto-generated and type-safe query builder for Node.js & TypeScript
	    
	- **Prisma Migrate**: Migration system
	    
	- **Prisma Studio**: GUI (web) to view and edit data **locally** in your database.

**Tại sao nên dùng?**

| Lợi ích                    | Ý nghĩa                                    | So với MySQL thuần                   |
| -------------------------- | ------------------------------------------ | ------------------------------------ |
| ✅ Dễ dùng                  | Code rõ ràng, dễ đọc                       | Không cần viết SQL thủ công          |
| ✅ Tốc độ phát triển nhanh  | Tạo bảng & update schema bằng lệnh migrate | Không cần nhớ câu SQL ALTER TABLE    |
| ✅ Hạn chế lỗi runtime      | Prisma validate dữ liệu trước khi query    | SQL thuần dễ sai cú pháp/thiếu field |
| ✅ Hỗ trợ quan hệ           | Định nghĩa quan hệ 1-1, 1-n, n-n dễ dàng   | JOIN thủ công phức tạp               |
| ✅ Type-safety              | Hint code thông minh trong VSCode          | SQL thuần không có gợi ý             |
| ✅ Migrate chuẩn production | Theo dõi lịch sử database thay đổi         | Tránh lỗi khi làm teamwork           |
| ✅ Hỗ trợ Node.js tốt       | Tích hợp Express.js cực dễ                 | Gắn chuẩn backend hiện đại           |

---
## Cấu trúc dự án với Prisma

```
project-backend/
│
├── node_modules/
├── prisma/
│   ├── schema.prisma # File định nghĩa database models+cấu hình kết nối DB
│   └── migrations/   # Lưu lịch sử thay đổi DB (tự tạo khi migrate)
│
├── src/
│   ├── config/
│   │   └── db.js              # Kết nối prisma client
│   ├── repositories/
│       └── user.repository.js # Prisma query tới DB
│
├── package.json
├── .env                       
└── README.md
```

| Thành phần              | Ý nghĩa                                                |
| ----------------------- | ------------------------------------------------------ |
| `/prisma/schema.prisma` | Nơi khai báo các bảng, ví dụ: User, Product, Order...  |
| `/prisma/migrations/`   | Lưu lịch sử thay đổi cấu trúc DB — hỗ trợ teamwork     |
| `config/db.js`          | Tạo prisma client để dùng trong toàn dự án             |
| `repositories/`         | Nơi viết query DB bằng Prisma (separation of concerns) |
| `.env`                  | Lưu MySQL connection URL hoặc database connection khác |
| `Prisma Studio`         | Xem/sửa dữ liệu DB bằng UI (`npx prisma studio`)       |

---
## Cài đặt và khởi tạo Prisma

1. **Cài đặt và khởi tạo Prisma**

```
npm install prisma --save-dev # Cài Prisma CLI
npm install @prisma/client    # Cài Prisma Client dùng trong code
npx prisma init     # Khởi tạo Prisma + tạo thư mục `prisma/` + file `.env`
```

- Chỉ định rõ data source provider và output
```
npx prisma init --datasource-provider postgresql --output ../generated/prisma
```

2. **Tạo migration và push schema lên DB**

```
npx prisma migrate dev --name init
```

3. **Tùy chọn: gọi Prisma CLI:**

```
npx prisma
```

4. Lệnh `prisma generate`

- Lệnh `npx prisma generate` dùng để **tạo hoặc cập nhật Prisma Client** – là thư viện dùng trong code để truy vấn database (CRUD).
- `prisma generate` sẽ đọc file `schema.prisma` và tạo thư mục `.prisma` trong `node_modules`, sau đó sinh ra Prisma Client để dùng trong code. Ví dụ sau khi generate xong bạn có thể làm:

```javascript
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

const users = await prisma.user.findMany();
```

✅ Khi nào cần dùng `prisma generate`?

| Trường hợp                                                         | Có cần chạy `prisma generate` không? |
| ------------------------------------------------------------------ | ------------------------------------ |
| Sau khi chạy `npx prisma init`                                     | ✅ Có                                 |
| Sau khi chỉnh sửa file `schema.prisma` nhưng **chưa migrate**      | ✅ Có                                 |
| Sau khi chạy `npx prisma migrate dev`                              | ❌ Không cần (tự generate luôn rồi)   |
| Khi clone code từ GitHub về                                        | ✅ Có                                 |
| Khi cài lại `node_modules` (xoá rồi install lại)                   | ✅ Có                                 |
| Trước khi deploy backend lên server (Render, Railway...)           | ✅ Có                                 |
| Khi dùng generator khác như `prisma-zod-generator`, `nexus-prisma` | ✅ Có                                 |

🎯 Tóm lại

- **Không dùng để push database**
    
- **Không dùng để migrate**
    
- **Nó chỉ sinh ra Prisma Client từ schema sau khi chỉnh sửa và dùng để query với model mới nhất**

---
## Kiểu dữ liệu và attribute Prisma

- **Kiểu dữ liệu**

| Kiểu dữ liệu  | Dùng cho                     | Ví dụ           |
| ------------- | ---------------------------- | --------------- |
| `String`      | Chuỗi ký tự                  | `"hello"`       |
| `Int`         | Số nguyên 32-bit             | `25`            |
| `BigInt`      | Số nguyên lớn (64-bit)       | `1234567890123` |
| `Float`       | Số thực                      | `3.14`          |
| `Decimal`     | Số chính xác cao (tài chính) | `123.45`        |
| `Boolean`     | true/false                   | `true`          |
| `DateTime`    | Ngày giờ                     | `now()`         |
| `Json`        | Lưu object JSON              | `{ "a": 1 }`    |
| `Bytes`       | Nhị phân (file, buffer)      | `Buffer`        |
| `Unsupported` | Kiểu DB không hỗ trợ         | ---             |

- **Field Attribute (thuộc tính cột)**

| Attribute          | Ý nghĩa                | Ví dụ                                                     |
| ------------------ | ---------------------- | --------------------------------------------------------- |
| `@id`              | Khóa chính             | `id Int @id`                                              |
| `@default()`       | Giá trị mặc định       | `@default(now())`                                         |
| `@unique`          | Duy nhất               | `email String @unique`                                    |
| `@updatedAt`       | Tự update timestamp    | `updatedAt DateTime @updatedAt`                           |
| `@relation()`      | Liên kết giữa bảng     | `user User @relation(fields: [userId], references: [id])` |
| `@map()`           | Đổi tên field trong DB | `fullName String @map("full_name")`                       |
| `@db.*`            | Custom kiểu DB         | `price Decimal @db.Decimal(10,2)`                         |
| `@default(uuid())` | UUID tự sinh           | `id String @id @default(uuid())`                          |
| `@default(cuid())` | ID ngẫu nhiên          | `id String @id @default(cuid())`                          |

- **Model Attribute (thuộc tính cấp bảng)**

| Attribute    | Ý nghĩa               | Ví dụ                       |
| ------------ | --------------------- | --------------------------- |
| `@@map()`    | Đổi tên bảng trong DB | `@@map("user_table")`       |
| `@@unique()` | Unique nhiều cột      | `@@unique([email, phone])`  |
| `@@id()`     | Khóa chính phức hợp   | `@@id([userId, productId])` |
| `@@index()`  | Tạo index             | `@@index([email])`          |

- **Default values - dùng trong `@default()`**

| Default           | Ý nghĩa                  |
| ----------------- | ------------------------ |
| `now()`           | Thời gian hiện tại       |
| `uuid()`          | Sinh UUID                |
| `cuid()`          | Sinh ID ngẫu nhiên       |
| `autoincrement()` | Tự tăng (MySQL/Postgres) |
| `dbgenerated()`   | Dùng default DB          |

---
## Model & Schema Design

1. **Data source**: xác định cách Prisma ORM kết nối tới database. Một Prisma Schema chỉ có thể có 1 data source, tuy nhiên ta có thể override url thông qua Prisma Client

```
datasource db {
  provider = "postgresql"
  url      = "postgresql://johndoe:mypassword@localhost:5432/mydb"
}
```

2. **Generator**: Một Prisma Client có 1 hoặc nhiều Generator, cấu hình cách Prisma sinh ra code hoặc công cụ hỗ trợ.

```
generator client {
  # Prisma dùng generator này để sinh Prisma Client
  provider = "prisma-client"       
  # (Không bắt buộc) Chỉ định thư mục xuất Prisma Client
  output   = "../generated/prisma"
}
```

**✅ Prisma Client là gì?**

Là thư viện được Prisma tự sinh ra từ schema của bạn.  
Nhờ Prisma Client, ta có thể query database như sau:

```javascript
const users = await prisma.user.findMany();
```

✅ Khi nào cần `output`?

Ta sẽ chỉ dùng `output` khi:  
✅ Muốn **di chuyển Prisma Client ra ngoài node_modules**  
✅ Dùng trong **monorepo**  
✅ Build API trong **serverless functions** (Vercel, AWS Lambda)  
✅ Custom build phức tạp

```
project/
├── backend/
│   ├── src/
│   ├── prisma/
│   └── generated/prisma/  <--- prisma client sinh ra ở đây
```

**Ví dụ hoàn chỉnh của 1 file `schema.prisma`**: 

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mysql"
  url      = env("MYSQL_DATABASE_URL")
}

enum Role {
  admin
  user
  seller
}

enum Gender {
  male
  female
  others
}

enum StockStatus {
  in_stock
  out_of_stock
}

model User {
  id             String        @id @default(uuid()) @db.VarChar(255)
  email          String?       @unique @db.VarChar(255)
  user_name      String?       @db.VarChar(255)
  password_hash  String?       @db.VarChar(255)
  role           Role?         @default(user)
  is_veryfied    Boolean?
  created_at     DateTime?     @db.Timestamp(6)
  updated_at     DateTime?     @db.Timestamp(6)
  deleted_at     DateTime?     @db.Timestamp(6)

  profile        UserProfile?   
  addresses      Address[]
  stocks         Stock[]
  carts          Cart[]
  orders         Order[]

  @@map("users")
}

model UserProfile {
  id         String   @id @default(uuid()) @db.VarChar(255)
  user_id    String   @unique @db.VarChar(255)   
  full_name  String?  @db.VarChar(255)
  dob        DateTime? @db.Date
  gender     Gender?   @default(male)
  avatar_url String?   @db.VarChar(255)

  user       User     @relation(fields: [user_id], references: [id])

  @@map("user_profiles")
}

model Stock {
  id             String       @id @default(uuid()) @db.VarChar(255)
  book_id        String?      @db.VarChar(255)
  user_id        String?      @db.VarChar(255)
  stock_quantity Int?
  stock_status   StockStatus? @default(in_stock)
  created_at     DateTime?    @db.Timestamp(6)
  updated_at     DateTime?    @db.Timestamp(6)
  deleted_at     DateTime?    @db.Timestamp(6)

  user           User?        @relation(fields: [user_id], references: [id])

  @@map("stocks")
}
```

✅ Nếu chỉnh sửa file `schema.prisma` thì phải làm gì?

Tùy bạn **chỉnh sửa cái gì** trong schema mà hành động sẽ khác nhau.

| Bạn chỉnh sửa gì trong `schema.prisma`?                 | Cần `migrate` DB không? | Cần `prisma generate` không? |
| ------------------------------------------------------- | ----------------------- | ---------------------------- |
| Chỉ đổi **generator** (ví dụ đổi output thư mục client) | ❌ Không                 | ✅ Có                         |
| Chỉ đổi **datasource** (MySQL URL, schema name...)      | ❌ Không                 | ❌ Không                      |
| Thêm **model mới**                                      | ✅ Cần `migrate dev`     | ✅ Tự generate sau migrate    |
| Thêm **field mới**                                      | ✅ Cần `migrate dev`     | ✅ Tự generate sau migrate    |
| Đổi **field name**                                      | ✅ Cần `migrate dev`     | ✅ Tự generate                |
| Đổi **enum**                                            | ✅ Cần `migrate dev`     | ✅ Tự generate                |
| Chỉ thêm **comment** (`///`)                            | ❌ Không                 | ❌ Không                      |

**Các lệnh kiểm tra file schema:**

| Lệnh                  | Mục đích                         |
| --------------------- | -------------------------------- |
| `npx prisma validate` | Kiểm tra schema xem có lỗi       |
| `npx prisma format`   | Format lại schema.prisma cho đẹp |
| `npx prisma studio`   | Mở giao diện quản lý DB          |

---
## Migration - Prisma Migrate

**Migration là lịch sử quá trình thay đổi cấu trúc database một cách có kiểm soát theo từng version** – mỗi lần bạn thêm bảng, sửa cột, đổi kiểu dữ liệu… thì một **file migration sẽ ghi lại thay đổi đó**, dùng để quản lý và đồng bộ schema giữa các môi trường (dev, test, production).

**Prisma Migrate** là công cụ giúp **quản lý thay đổi cấu trúc database (schema) theo từng phiên bản** giống như Git quản lý phiên bản code.

✅ Ví dụ dễ hình dung

Giả sử ban đầu bạn có database trống.  
Bạn bắt đầu phát triển ứng dụng:

| Lần thay đổi | Thao tác                       | File Migration sinh ra              |
| ------------ | ------------------------------ | ----------------------------------- |
| Lần 1        | Tạo bảng `User`                | `20250101_create_user_table.sql`    |
| Lần 2        | Thêm bảng `Product`            | `20250103_create_product_table.sql` |
| Lần 3        | Thêm cột `age` vào bảng `User` | `20250105_add_age_to_user.sql`      |

Nhờ vậy, dù 1 tuần sau hay 6 tháng sau, bạn vẫn có thể **dựng lại database đúng cấu trúc theo từng version** bằng cách chạy migrations theo thứ tự.

✅ Tại sao cần migration?

| Lý do                             | Lợi ích                                         |
| --------------------------------- | ----------------------------------------------- |
| Quản lý lịch sử thay đổi database | Giống như Git cho database                      |
| Dễ teamwork                       | Ai cũng sync database giống nhau                |
| Tự động hóa deploy                | Server production tự cập nhật DB theo migration |
| An toàn                           | Có thể rollback khi lỗi                         |
| Tái sử dụng                       | Dựng lại database dễ dàng từ đầu                |

**Work Flow của Prisma Migrate khi teamwork**

| Bước                                        | Lệnh dùng                                        | Ý nghĩa                                                           |
| ------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------- |
| 1. Thay đổi `schema.prisma`                 | (tự sửa file)                                    | Ví dụ: thêm model User                                            |
| 2. Tạo migration mới                        | `npx prisma migrate dev --name <migration_name>` | Prisma tạo folder migration mới chứa SQL trong `/scr/migrations/` |
| 3. Apply vào DB dev/production              | Tự động trong lệnh trên                          | Cập nhật database                                                 |
| 4. Sinh Prisma Client                       | Tự động trong lệnh trên                          | Có model mới trong code JS/TS                                     |
| 5. Push lên github và người khác sẽ pull về | `git push`, `git pull`                           | Giúp các teamate khác cập nhập schema mới nhất                    |
| 6. Thành viên khác trong team               | `npx prisma migrate dev --name <migration_name>` | Cập nhập và apply migration mới                                   |

![[Pasted image 20260317222340.png]]
**📦 Các lệnh migrate phổ biến**

| Lệnh                                                | Dùng khi nào                                               | Ảnh hưởng lên Database | Ghi chú                              |
| --------------------------------------------------- | ---------------------------------------------------------- | ---------------------- | ------------------------------------ |
| `npx prisma migrate dev --name <tên>`               | Dev thay đổi schema, muốn cập nhật DB local hoặc DB dev    | ✅ Có                   | Sinh migration + apply changes       |
| `npx prisma migrate dev --create-only --name <tên>` | Muốn **chỉ tạo file migration nhưng chưa apply DB**        | ❌ Không                | Dùng khi review migration trong team |
| `npx prisma migrate deploy`                         | Deploy **production database**                             | ✅ Có                   | Apply tất cả migration chưa chạy     |
| `npx prisma migrate resolve --applied <id>`         | Đánh dấu migration **đã apply thủ công**                   | ✅ Có                   | Dùng khi sửa DB trực tiếp bằng SQL   |
| `npx prisma migrate resolve --rolled-back <id>`     | Đánh dấu migration **đã rollback thủ công**                | ✅ Có                   | Hiếm dùng                            |
| `npx prisma db push`                                | Cập nhật schema **NHANH** mà không tạo migration (chỉ dev) | ✅ Có                   | Không dùng cho production            |
| `npx prisma migrate reset`                          | Xóa hết data DB Dev + chạy lại migration                   | ✅ Có                   | Cẩn thận – **mất dữ liệu**           |
| `npx prisma db pull`                                | Lấy schema từ DB về file `schema.prisma`                   | ❌ Không                | Dùng khi DB có sẵn                   |
| `npx prisma db seed`                                | Chạy file seed data                                        | ✅ Có                   | Import data mẫu                      |
| `npx prisma generate`                               | Generate Prisma Client sau khi thay đổi schema             | ❌ Không                | Không liên quan migrate              |

**🛑 Lưu ý quan trọng**

✔️ Migration **phải được commit lên Git**  
✔️ Mỗi thay đổi schema = 1 migration mới  
✔️ **Không tự sửa DB thủ công (vd: MySQL Workbench)** → phải chỉnh trong Prisma  
✔️ Không xóa/đụng vào thư mục `/prisma/migrations` thủ công  
✔️ Nếu hai người chỉnh schema cùng lúc → dễ conflict → cần sync với team

**🚫 Tại sao không dùng `migrate dev` với MySQL Aiven trên production?**

Vì `migrate dev`:

- Có thể **reset database** nếu có thay đổi nặng → **mất sạch dữ liệu production**
    
- Tạo migration **tự động** → nguy hiểm vì không được review
    
- Không phù hợp khi deploy nhiều backend cùng một lúc

| So sánh                             | `migrate dev`                                  | `migrate deploy`                      |
| ----------------------------------- | ---------------------------------------------- | ------------------------------------- |
| Dành cho                            | **Developers** làm local                       | **Production/Cloud environment**      |
| Tác động DB                         | ✅ Thay đổi schema DB                           | ✅ Áp dụng migration lên DB production |
| Tạo migration file                  | ✅ Có (tạo file trong `prisma/migrations`)      | ❌ Không                               |
| Safe cho production                 | ❌ Không an toàn                                | ✅ Chuẩn production                    |
| Có tự generate Prisma Client không? | ✅ Có                                           | ❌ Không                               |
| Có reset DB khi lỗi schema không?   | ❗ Có thể reset (nguy hiểm nếu chạy trên cloud) | ❌ Không reset dữ liệu                 |
| Khi dùng trong CI/CD                | ❌ Không                                        | ✅ Bắt buộc                            |

✅ Khi nào dùng `migrate deploy`?

Khi bạn đã có migration file trong thư mục `prisma/migrations` (được tạo từ `migrate dev` trong local), và muốn **áp dụng nó lên database cloud (ví dụ Aiven)**.

Dùng khi:  
✅ Deploy backend lên Render, Railway, Vercel, VPS…  
✅ Backend chạy trong Docker/CI/CD  
✅ Làm việc nhóm – người khác đã tạo migration rồi, bạn chỉ cần apply

---
## Introspection

**Introspection dùng khi bạn đã CÓ database sẵn**, và muốn Prisma **tự sinh schema.prisma dựa vào database đó**.

Ví dụ bạn có database MySQL đã có sẵn bảng `users`, `orders`, `products`...
Và ta chỉ cần chạy lệnh: 

```bash
npx prisma db pull
```

✅ Prisma sẽ đọc cấu trúc DB hiện có  
✅ Sinh ra file `schema.prisma` tương ứng  
✅ Không làm thay đổi database

| Tiêu chí      | SQL Migrations           | Introspection               |
| ------------- | ------------------------ | --------------------------- |
| Hướng sử dụng | Prisma → DB              | DB → Prisma                 |
| Khi nào dùng  | Dự án mới                | Dự án có DB sẵn             |
| Lệnh chính    | `npx prisma migrate dev` | `npx prisma db pull`        |
| Sinh file SQL | ✅ Có file migration      | ❌ Không                     |
| Mục tiêu      | Tạo/Sửa database         | Đồng bộ schema.prisma từ DB |

**Workflow của SQL Introspection**

1. Điều chỉnh thủ công database thông qua các công cụ như MySQL Workbench
2. Khi ta có sẵn database schema trên db gốc, dùng lệnh `npx prisma db pull` để tạo file `schema.prisma` tương ứng.
3. Tạo hoặc update lại **Prisma Client** `npx prisma generate`

![[Pasted image 20260317222351.png]]

---
## Connection to database

```javascript
const prisma = new PrismaClient();

async function testConnectionPrisma() {
  try {
    await prisma.$connect();
    console.log('✅ Prisma connected successfully!')
  } catch (error) {
    console.error('❌ Prisma connection failed:', error.message);
  } finally {
    await prisma.$disconnect();
  }
}

export { prisma, testConnectionPrisma};
```

---
## CRUD cơ bản

1. **CREATE**

| Mục đích                                | Câu lệnh Prisma                                                 | Ghi chú                           |
| --------------------------------------- | --------------------------------------------------------------- | --------------------------------- |
| Tạo 1 bản ghi                           | `prisma.user.create({ data })`                                  | Dùng nhiều nhất                   |
| Tạo + trả về field chỉ định             | `prisma.user.create({ data, select })`                          | Query tối ưu                      |
| Tạo kèm relation (khi relation chưa có) | `prisma.user.create({ data: { posts: { create: {...} } } })`    | Insert bảng con                   |
| Tạo kèm relation (khi relation đã có)   | `prisma.user.create({ data: { posts: connect:{ {...} } })`      | Tạo bảng và liên kết tới relation |
| Tạo nhiều bản ghi                       | `prisma.user.createMany({ data: [...] })`                       | Bulk insert                       |
| Tạo và bỏ qua bản ghi trùng             | `prisma.user.createMany({ data: [...], skipDuplicates: true })` | Tối ưu performance                |

2. **READ**

| Mục đích               | Câu lệnh Prisma                        | Ghi chú                     |
| ---------------------- | -------------------------------------- | --------------------------- |
| Lấy danh sách          | `prisma.user.findMany()`               | Query cơ bản                |
| Lọc dữ liệu            | `prisma.user.findMany({ where })`      | Filter bằng toán tử         |
| Lấy theo khóa duy nhất | `prisma.user.findUnique({ where })`    | Dùng với `id`, `email`, ... |
| Lấy bản ghi đầu tiên   | `prisma.user.findFirst({ where })`     | Flexible hơn `findUnique`   |
| Lấy 1 + join bảng khác | `prisma.user.findUnique({ include })`  | Join bảng quan hệ           |
| Chọn field cụ thể      | `prisma.user.findMany({ select })`     | Tối ưu và bảo mật           |
| Sắp xếp                | `prisma.user.findMany({ orderBy })`    | Sort tăng/giảm              |
| Phân trang             | `prisma.user.findMany({ skip, take })` | Cơ bản                      |
| Đếm số bản ghi         | `prisma.user.count({ where })`         | Thường dùng API pagination  |
| Group dữ liệu          | `prisma.user.groupBy(...)`             | Thống kê                    |

3. **UPDATE**

| Mục đích                                  | Câu lệnh Prisma                                                     | Ghi chú          |
| ----------------------------------------- | ------------------------------------------------------------------- | ---------------- |
| Update theo id                            | `prisma.user.update({ where, data })`                               | Phổ biến         |
| Update nhiều bản ghi                      | `prisma.user.updateMany({ where, data })`                           | Bulk update      |
| Update + join relation                    | `prisma.user.update({ where, data: { posts: { update: {...} } } })` | Cập nhật quan hệ |
| Increment giá trị số                      | `prisma.user.update({ data: { age: { increment: 1 } } })`           | Hữu ích          |
| Upsert (update nếu có, tạo mới nếu không) | `prisma.user.upsert({ where, update, create })`                     | Tối ưu           |
4. **DELETE**

| Mục đích                    | Câu lệnh Prisma                                                      | Ghi chú      |
| --------------------------- | -------------------------------------------------------------------- | ------------ |
| Xóa theo id                 | `prisma.user.delete({ where })`                                      | Basic        |
| Xóa theo điều kiện          | `prisma.user.deleteMany({ where })`                                  | Bulk delete  |
| Xóa quan hệ (nested delete) | `prisma.user.update({ where, data: { posts: { deleteMany: {} } } })` | Xóa bảng con |
| Xóa tất cả                  | `prisma.user.deleteMany()`                                           | Cẩn thận ⚠️  |
5. **Trường select**

- Chọn trường: `{ select: { name: true } }`
- Bỏ trường: `{ select: { password: false } }`

5. **Trường `where`**

- Ví dụ nhiều điều kiện where

```javascript
const users = await prisma.user.findMany({
  where: {
    status: "ACTIVE",              // điều kiện 1: trạng thái
    role: "USER",                  // điều kiện 2: vai trò
    age: { gte: 18, lte: 30 },     // điều kiện 3: khoảng tuổi
    name: { contains: "nguyen" },  // điều kiện 4: tìm gần đúng
    createdAt: { gte: new Date("2025-01-01") } // điều kiện 5: theo ngày
  },
  orderBy: { createdAt: "desc" },
});
```

- Toán tử so sánh cơ bản (số, ngày, chuỗi)

| Toán tử  | Ví dụ                     | Ý nghĩa           |
| -------- | ------------------------- | ----------------- |
| `equals` | `{ age: { equals: 18 } }` | Bằng              |
| `not`    | `{ age: { not: 18 } }`    | Khác              |
| `lt`     | `{ age: { lt: 18 } }`     | Nhỏ hơn           |
| `lte`    | `{ age: { lte: 18 } }`    | Nhỏ hơn hoặc bằng |
| `gt`     | `{ age: { gt: 18 } }`     | Lớn hơn           |
| `gte`    | `{ age: { gte: 18 } }`    | Lớn hơn hoặc bằng |

- Toán tử xử lý chuỗi (string)

| Toán tử               | Ví dụ                                                 | Ý nghĩa                    |
| --------------------- | ----------------------------------------------------- | -------------------------- |
| `contains`            | `{ name: { contains: "john" } }`                      | Chứa                       |
| `startsWith`          | `{ email: { startsWith: "admin" } }`                  | Bắt đầu với                |
| `endsWith`            | `{ email: { endsWith: ".com" } }`                     | Kết thúc với               |
| `mode: "insensitive"` | `{ name: { contains: "john", mode: "insensitive" } }` | Không phân biệt hoa thường |

- Toán tử logic

| Toán tử | Ví dụ                                               | Ý nghĩa  |
| ------- | --------------------------------------------------- | -------- |
| `AND`   | `{ AND: [{ age: { gt: 18 }}, { isActive: true }] }` | Và       |
| `OR`    | `{ OR: [{ role: "ADMIN" }, { role: "MOD" }] }`      | Hoặc     |
| `NOT`   | `{ NOT: { email: null } }`                          | Phủ định |

- Toán tử mảng

| Toán tử | Ví dụ                                | Ý nghĩa               |
| ------- | ------------------------------------ | --------------------- |
| `in`    | `{ role: { in: ["USER","ADMIN"] } }` | Thuộc danh sách       |
| `notIn` | `{ id: { notIn: [1,2,3] } }`         | Không thuộc danh sách |

- Toán tử quan hệ (relation)

| Toán tử | Ví dụ                                       | Ý nghĩa                |
| ------- | ------------------------------------------- | ---------------------- |
| `some`  | `{ posts: { some: { published: true } } }`  | Có ít nhất 1 match     |
| `every` | `{ posts: { every: { published: true } } }` | Tất cả match           |
| `none`  | `{ posts: { none: { published: true } } }`  | Không có cái nào match |

- Toán tử null

| Toán tử        | Ví dụ                       | Ý nghĩa    |
| -------------- | --------------------------- | ---------- |
| `equals: null` | `{ bio: { equals: null } }` | Là null    |
| `not: null`    | `{ bio: { not: null } }`    | Không null |

7. **OrderBy, skip, take**

```javascript
await prisma.user.findMany({
  where: {
    role: 'USER'
  },
  orderBy: { createdAt: 'desc' },
  orderBy: [
	{ age: 'desc' },
	{ name: 'asc' }
  ]
  skip: 20,
  take: 10
})
```

---
# Quan hệ và truy vấn nâng cao

## Relationships trong Prisma

## Join bằng `include` & `select`

| Tiêu chí                 | `include`                 | `select`       |
| ------------------------ | ------------------------- | -------------- |
| Lấy toàn bộ data quan hệ | ✅ Có                      | ❌ Không        |
| Lấy field cụ thể         | ⚠️ Không tối ưu           | ✅ Có           |
| Performance              | ❌ Nặng nếu bảng lớn       | ✅ Tốt          |
| Dùng khi nào             | Debug, load object đầy đủ | API production |

- **JOIN bằng `include`**

```json
include: {
    tableName: true // "tableName" là tên relation trong prisma schema
}
```

```json
include: {
    tableName1: {
	    include: {
		    tableName2: true
	    }
    }
}
```

```javascript
const carts = await prisma.cart.findMany({
  where: {
    user_id: userId
  },
  include: {
    details: {
      include: {
        stock: true 
      }
    }
  }
});
```

- **JOIN bằng `select`**

```javascript
prisma.modelName.findMany({
  where: {...},
  select: {
    field1: true,
    field2: true,
    relationName: { // "relationName" là tên relation trong prisma schema
      select: {
        subField1: true,
        subField2: true,
        nestedRelation: {       // join sâu cấp tiếp theo
          select: {
            field: true
          }
        }
      }
    }
  }
});
```

```javascript
const carts = await prisma.cart.findMany({
  where: {
    user_id: userId
  },
  select: {
    id: true,
    cart_name: true,
    details: {
      select: {
        quantity: true,
        stock: {
          select: {
            product_id: true,
            price: true
          }
        }
      }
    }
  }
});
```
## Query nâng cao

## Nested Write

Ví dụ: gồm bảng carts và cart_details, tạo record cho cart_details thông qua nested write, cart_id sẽ tự động chèn vào bảng cart_details vì prisma hiểu quan hệ giữa 2 bảng

```
await prisma.cart.update({
  where: { id: "cart-id-abc" }, // id giỏ hàng
  data: {
    cartItems: {
      create: {
        stock_id: "stock-123",
        quantity: 2,
        price_at_add: 150000,
        product_name: "Lập Trình Node.js",
        author_name: "Nguyễn Văn A",
        cover_image: "https://image.jpg",
        category: "Programming"
      }
    }
  },
  include: {
    cartItems: true
  }
})
```