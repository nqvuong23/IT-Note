# Khởi tạo 1 project node.js & express.js

1. Kiểm tra đã cài `node.js` và trình quản lý gói `npm` chưa.

```bash
node -v
npm -v
```

1. Tạo thư mục dự án và di chuyển vào thư mục đó

```bash
mkdir my-express-app
cd my-express-app
```

1. Khởi tạo file `package.json` chứa thông tin dự án

```bash
npm init -y
// or
npm init
```

- Nếu đã có file package.json trong 1 dự án chứa đầy đủ thông tin thì chỉ cần gõ lệnh sau để cài đặt các library và dependency cần thiết.
```
npm install
// or
npm i
```

1. Cài đặt `express.js` - làm tương tự với các gói khác

```bash
npm install express
```

1. Tạo 1 file entry point - `index.js`
2. Chạy chương trình bằng cách chạy file entry point

```bash
node index.js
```

1. Cài `nodemon` để không cần restart server khi thay đổi code (phục vụ cho dev).

```bash
npm install nodemon --save-dev
```

- Thêm nội dung sau vào file `package.json` để gõ lệnh chạy server gọn hơn

```json
"scripts": {
  "start": "nodemon --inspect index.js"
}
```

- Khi muốn chạy server + nodemon thì gõ lệnh

```bash
npm start
```

1. Cài `morgan` xem log request và response HTTP (dành cho dev).

```bash
npm install morgan --save-dev
```

# Cấu trúc thư mục chuẩn

```
project-name/
│── .env                 # Biến môi trường (PORT, DB_URI, JWT_SECRET,...)
│── .gitignore           # Ignore node_modules, logs, env,...
│── package.json         # Thông tin dependencies, scripts
│── server.js            # File khởi động server (hoặc app.js)
│
├── src/                 # Source code chính
│   ├── config/          # Cấu hình (DB, logger, third-party service)
│   │   └── db.js
│   │
│   ├── routes/          # Định nghĩa API routes
│   │   └── user.routes.js
│   │   └── auth.routes.js
│   │
│   ├── controllers/     # Xử lý logic request/response
│   │   └── user.controller.js
│   │   └── auth.controller.js
│   │
│   ├── models/          # Mô hình dữ liệu (MongoDB Schema hoặc Sequelize Models)
│   │   └── user.model.js
│   │
│   ├── middlewares/     # Middleware (auth, error handler, validation)
│   │   └── auth.middleware.js
│   │   └── error.middleware.js
│   │
│   ├── services/        # Business logic, tách biệt khỏi controller
│   │   └── user.service.js
│   │
│   ├── utils/           # Helper functions (JWT, hash password, email,...)
│   │   └── jwt.js
│   │   └── hash.js
│   │
│   ├── validations/     # Validate dữ liệu đầu vào (Joi, Yup, express-validator)
│   │   └── user.validation.js
│   │
│   └── app.js           # Setup Express app, middleware, routes
│
├── tests/               # Unit test / Integration test
│   └── user.test.js
│
└── logs/                # Log files (nếu có)
```

# Quy tắc đặt tên hàm chuẩn

1. **Controller:**
**Trách nhiệm:** Nhận `req`, `res`, `next`. Validate input cơ bản. Gọi **Service** tương ứng. Xử lý response (trả JSON, status code).

**Quy tắc đặt tên:** Động từ chỉ hành động HTTP hoặc sự kiện mà nó xử lý.

- **Ví dụ:** `handle...`, `get...`, `create...`, `update...`

2. **Service**
**Trách nhiệm:** Chứa **business logic** cốt lõi. Nó có thể gọi nhiều **Repository** khác nhau để hoàn thành một tác vụ.

**Quy tắc đặt tên:** Động từ mô tả **quy trình nghiệp vụ**.

- **Ví dụ:** `signInOrSignUp...`, `register...`, `login...`, `process...`, `authenticate...`

3. **Repository**
**Trách nhiệm:** Trừu tượng hóa việc truy cập database. Chỉ chứa các câu lệnh query (ví dụ: dùng Prisma, Sequelize, hoặc `mysql2`). **Không chứa business logic**.

**Quy tắc đặt tên:** Động từ CRUD mô tả **hành động dữ liệu**.

- **Ví dụ:** `find...`, `get...`, `create...`, `update...`, `delete...`
    
- Thường đi kèm với `...ById`, `...ByEmail`, `...All`.