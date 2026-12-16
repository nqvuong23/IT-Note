# Giới thiệu

**Express.js** là một **web framework minimal và linh hoạt** chạy trên nền Node.js, dùng để:

- Xây dựng server web.
    
- Xử lý routing (đường dẫn).
    
- Gửi nhận request/response.
    
- Phục vụ API hoặc trang web tĩnh/động.

> 🔧 Nó cung cấp một bộ công cụ đơn giản để giúp bạn xây dựng ứng dụng backend một cách **nhanh chóng, rõ ràng và mở rộng dễ dàng**.

**⚙️ Đặc điểm chính**

- **Middleware-based**: Xử lý request qua chuỗi middleware.
    
- **Không ràng buộc** (unopinionated): Bạn tự quyết định cách tổ chức project.
    
- **Nhẹ và đơn giản**: Không ép buộc cấu trúc như các framework lớn.

**Ưu điểm**

| Ưu điểm                 | Mô tả                                                |
| ----------------------- | ---------------------------------------------------- |
| Dễ học, cú pháp rõ ràng | Code ngắn gọn, dễ hiểu với người mới bắt đầu         |
| Linh hoạt               | Bạn muốn tổ chức theo MVC, hoặc freestyle đều được   |
| Hệ sinh thái phong phú  | Tích hợp tốt với MongoDB, MySQL, JWT, Passport,...   |
| Nhiều middleware có sẵn | Xử lý request, logging, bảo mật, error,... cực nhanh |
| Cộng đồng lớn           | Tài liệu, tutorial, support phong phú                |

**Nhược điểm**

| Nhược điểm                      | Giải thích                                                  |
| ------------------------------- | ----------------------------------------------------------- |
| Không có cấu trúc project chuẩn | Người mới dễ tổ chức lộn xộn nếu không theo mẫu (MVC)       |
| Không có sẵn công cụ ORM        | Phải cài thêm Sequelize, Mongoose, v.v. nếu cần             |
| Ít tính năng “built-in”         | Không giống như NestJS hay Laravel (tích hợp sẵn nhiều thứ) |

**🛠 Khi nào nên dùng Express.js?**

| Tình huống                      | Lý do chọn Express                               |
| ------------------------------- | ------------------------------------------------ |
| Dự án nhỏ đến trung bình        | Dễ triển khai, không quá phức tạp                |
| Muốn học cơ bản về backend      | Hiểu rõ request/response, routing, middleware    |
| Làm RESTful API                 | Express cực kỳ phù hợp để build các API backend  |
| Dự án cần linh hoạt về cấu trúc | Tự thiết kế theo nhu cầu (MVC, router module...) |

---
# Ý nghĩa và vai trò của các thư mục thường gặp trong backend (Node.js + Express)

| 📂 Thư mục                               | ✅ Vai trò / Chức năng                                                                                | 🧠 Ghi chú                                                                                     |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `config/`                                | Chứa cấu hình hệ thống như DB, port, JWT secret, môi trường, mail,...                                | Tách riêng để dễ quản lý và thay đổi                                                           |
| `models/`                                | Chứa định nghĩa schema của dữ liệu và tương tác với CSDL                                             | Với ORM như Sequelize, Mongoose sẽ đặt các schema/model ở đây                                  |
| `controllers/`                           | Xử lý logic chính khi nhận request, gọi model/service để xử lý và trả response                       | Chỉ nên xử lý logic đơn giản ở đây, logic phức tạp nên đưa qua services                        |
| `routes/`                                | Khai báo các endpoint (đường dẫn API), liên kết tới controller tương ứng                             | Nên tách theo từng module (userRoutes.js, productRoutes.js...)                                 |
| `middleware/`                            | Các hàm trung gian chạy trước khi controller thực thi (auth, validate, log...)                       | Rất mạnh mẽ, giúp xử lý tái sử dụng                                                            |
| `services/`                              | Xử lý nghiệp vụ chính (business logic), kết nối giữa controller và model, được controller gọi        | Tách logic phức tạp khỏi controller  và đưa qua services giúp dễ test, dễ bảo trì              |
| `utils/`                                 | Các hàm hoặc class tiện ích đa năng (format file, logger, validator...)                              | Giống `helpers`, nhưng thường không liên quan nghiệp vụ cụ thể, chỉ là các hàm nhỏ tái sử dụng |
| `helpers/`                               | Hàm tiện ích xử lý đặc thù và dùng lại nhiều nơi (chuyển đổi dữ liệu, mã hóa, định dạng ngày giờ...) | Không phụ thuộc logic nghiệp vụ, có thể gộp chung với `utils/` nếu dự án nhỏ                   |
| `database/`                              | Chứa script migrate, seed hoặc cấu hình ORM (Sequelize, Knex, Prisma...)                             | Đôi khi nằm trong `config/` nếu đơn giản                                                       |
| `validators/` _(tuỳ dự án)_              | Kiểm tra dữ liệu đầu vào theo schema (thường dùng với Joi, Yup, Zod...)                              | Dùng trong middleware để validate body, params                                                 |
| `middlewares/` _(đôi khi viết số nhiều)_ | Cách tổ chức khác của `middleware/`                                                                  | Chỉ khác về naming, nội dung như nhau                                                          |
| `public/`                                | Tài nguyên tĩnh như ảnh, CSS, JS nếu cần phục vụ client                                              | Với web thuần HTML/Express và backend phục vụ cả frontend tĩnh                                 |
| `views/`                                 | Chứa file giao diện nếu dùng template engine (EJS, Handlebars...)                                    | Không cần nếu chỉ làm API thuần                                                                |
| `tests/`                                 | Chứa các file test (unit test, integration test...)                                                  | Nên cấu trúc song song với `controllers`, `services` để dễ test từng phần                      |
| `logs/`                                  | Ghi log hoặc file log hệ thống (nếu không dùng logging service riêng như Winston)                    | Có thể tạo khi cần debug thực tế                                                               |
| `socket/` hoặc `ws/`                     | Nếu có sử dụng WebSocket để giao tiếp thời gian thực                                                 | Tách riêng logic xử lý socket.io hoặc ws                                                       |
| `docs/`                                  | Tài liệu nội bộ, swagger, postman collection…                                                        | Có thể tự động sinh bằng Swagger/OpenAPI                                                       |


```js
project/
│
├── config/          # Cấu hình database, môi trường
├── controllers/     # Logic nhận request, gọi service
├── routes/          # Khai báo API endpoint
├── models/          # Định nghĩa dữ liệu (User, Product,...)
├── services/        # Xử lý nghiệp vụ chính
├── middleware/      # Xác thực JWT, log request, validate,...
├── helpers/         # Hàm tiện ích liên quan logic
├── utils/           # Hàm tiện ích chung (format, logger,...)
├── validators/      # Kiểm tra dữ liệu đầu vào
├── views/           # (tuỳ chọn) Dùng khi render HTML
├── public/          # (tuỳ chọn) Static file
├── app.js           # Khởi tạo app Express
└── server.js        # Khởi động server
```

📌 **Lưu ý phân biệt `services/` và `helpers/ | utils/`:**

- `services/` gắn với **nghiệp vụ**: như `authService.js`, `paymentService.js`
    
- `helpers/` hoặc `utils/` là hàm phụ trợ **không gắn nghiệp vụ**: như `formatDate()`, `hashPassword()`, `generateSlug()`

**Lưu ý về cách tổ chức**

- Bạn **không cần tất cả các thư mục** ngay từ đầu. Tùy vào mức độ phức tạp của dự án mà mở rộng dần.
    
- Với dự án nhỏ/nhanh, chỉ cần: `routes`,`controllers`, `models`, `config`, `middlewares`.
    
- Với dự án lớn, chia thêm `services`, `validators`, `jobs`, `utils`, `tests` là hợp lý.

**Lưu ý về app.js và server.js**

- ✔ Nên tách `app.js` và `server.js` trong dự án thực tế. Vì dễ mở rộng, dễ maintain, dễ test, dễ dùng.
	
- `app.js`: khởi tạo `express()`, `middleware` (body-parser, cors, logger, error handler…), gắn `route`, ..., ko gọi `app.listen()` ở đây.
	
- `server.js`: Import `app` từ `app.js`, gọi `app.listen()` để chạy server và xử lý các logic khác.

---
# Các hàm và phương thức phổ biến trong Express.js

|Hàm / Phương thức|Chức năng|
|---|---|
|`express()`|Khởi tạo ứng dụng Express|
|`app.listen(port, callback)`|Chạy server trên cổng nhất định|
|`app.get(path, callback)`|Xử lý HTTP GET request|
|`app.post(path, callback)`|Xử lý HTTP POST request|
|`app.put(path, callback)`|Xử lý HTTP PUT request (update toàn bộ)|
|`app.patch(path, callback)`|Xử lý HTTP PATCH request (update 1 phần)|
|`app.delete(path, callback)`|Xử lý HTTP DELETE request|
|`app.use(middleware)`|Thêm middleware|
|`app.use(path, router)`|Nhóm route vào theo path|
|`req.params`|Lấy tham số động từ URL `/user/:id`|
|`req.query`|Lấy query string từ URL `/search?key=value`|
|`req.body`|Lấy dữ liệu từ request body (POST, PUT, PATCH)|
|`req.headers`|Lấy thông tin header của request|
|`res.send(data)`|Gửi response về dạng text, HTML hoặc JSON|
|`res.json(object)`|Gửi response về dạng JSON (tự động set content-type)|
|`res.status(code).send(message)`|Trả về HTTP status code kèm message|
|`res.redirect(url)`|Chuyển hướng sang một URL khác|
|`res.render(view, options)`|Render HTML bằng view engine như EJS, Pug, Handlebars|
|`res.download(path)`|Cho phép client tải file về|
|`res.sendFile(path)`|Gửi file về client|
|`res.set(header, value)`|Gán giá trị cho một header|
|`res.cookie(name, value, options)`|Thiết lập cookie cho client|
|`res.clearCookie(name)`|Xóa cookie|
|`app.all(path, callback)`|Bắt tất cả các method (GET, POST, PUT...) tại route|
|`app.route(path).get().post()...`|Chain các method vào cùng một route|
|`app.use((err, req, res, next) => { ... })`|Middleware xử lý lỗi|
|`next()`|Chuyển sang middleware tiếp theo|
|`express.Router()`|Tạo router riêng biệt (modular routes)|

---
# Các tham số trong Express.js Middleware & Route Handler & Controller

| Tham số          | Ý nghĩa & Vai trò                                                                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `req` (request)  | Đại diện cho **yêu cầu từ client**. Chứa các thông tin như: `req.params`, `req.query`, `req.body`, `req.headers`, `req.cookies`, `req.method`, `req.url`...           |
| `res` (response) | Dùng để **trả phản hồi về cho client**. Gồm các phương thức như: `res.send()`, `res.json()`, `res.status()`, `res.render()`, `res.redirect()`...                      |
| `next`           | Là **hàm callback** giúp chuyển sang middleware tiếp theo. Nếu không gọi `next()`, request sẽ bị treo. Đặc biệt: `next(err)` dùng để chuyển tới middleware xử lý lỗi. |
| `err`            | Chỉ xuất hiện trong middleware lỗi. Là **đối tượng lỗi** (Error object) dùng để xử lý khi có sự cố xảy ra trong request lifecycle.                                    |

✔️ **`req`, `res`, `next`, `err` là những tham số mà Express sẽ tự động truyền vào cho callback hoặc middleware** mỗi khi route/middleware đó được khớp và chạy.

---
# Cách sử dụng Route trong Express

- **Cách 1:**

```js
const express = require('express');
const app = express();

app.get('/login', handleLogin);
```

- **Cách 2:**

```js
// File route.js
const express = require('express');
const router = express.Router();

router.get('/login', handleLogin);
module.exports = router;
----------------------------------------------------------------------------
// File server.js
const express = require('express');
const app = express();
const router = require('./route');

app.use('/auth', router)
```

| Tiêu chí             | Sử dụng `app.get(...)` trực tiếp                   | Sử dụng `router.get(...)`                                                               |
| -------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Mục đích**         | Dùng cho các route nhỏ hoặc app đơn giản           | Dùng để tách nhóm route logic, dễ quản lý                                               |
| **Cách tổ chức**     | Mọi route đều viết trong `app.js` hoặc `server.js` | Tách ra từng file, module hóa                                                           |
| **Khả năng mở rộng** | Khó mở rộng khi số lượng route nhiều               | Rất phù hợp với dự án lớn, dễ bảo trì                                                   |
| **Gắn vào app**      | Không cần `use()` thêm                             | Phải gắn vào `app` qua `app.use('/auth', router)`                                       |
| **Ví dụ dùng**       | `app.get('/login', handleLogin)`                   | `router.get('/login', handleLogin)` → `app.use('/auth', router)` sẽ thành `/auth/login` |

---
# Cách áp dụng Middleware trong Express

| Mục đích                | Cách áp dụng                              | Giải thích                                                                |
| ----------------------- | ----------------------------------------- | ------------------------------------------------------------------------- |
| Cho toàn bộ app         | `app.use(middleware)`                     | Áp dụng với mọi request, thường dùng cho logging, body-parser, cors...    |
| Cho nhóm route (Router) | `express.Router().use(middleware)`        | Áp dụng middleware cho tất cả route trong router                          |
| Cho route cụ thể        | `app.get('/route', middleware, handler)`  | Middleware chỉ chạy khi request đúng `/route`                             |
| Middleware lỗi          | `app.use((err, req, res, next) => {...})` | Middleware đặc biệt xử lý lỗi. Phải có đủ 4 tham số `err, req, res, next` |

| **Loại Middleware**        | **Mục đích**                                                                    |
| -------------------------- | ------------------------------------------------------------------------------- |
| **Application-level**      | Áp dụng toàn app bằng `app.use(...)` hoặc từng route bằng `app.get(...)`        |
| **Router-level**           | Áp dụng riêng cho từng `const router = express.Router()` dùng `router.use(...)` |
| **Error-handling**         | Dùng để xử lý lỗi. Luôn có 4 tham số: `(err, req, res, next)`                   |
| **Built-in middleware**    | Middleware có sẵn trong Express như `express.static()`, `express.json()`, v.v.  |
| **Third-party middleware** | Cài qua npm như `cors`, `morgan`, `cookie-parser`, `body-parser`, v.v.          |

---
# Tham số động (route params) và tham số truy vấn (query parameters)

| **Loại tham số** | **Tên tiếng Anh**  | **Dùng để làm gì?**                                                                 |
| ---------------- | ------------------ | ----------------------------------------------------------------------------------- |
| Tham số động     | `Route Parameters` | Truy xuất dữ liệu gắn trực tiếp trong URL (thường để định danh 1 tài nguyên cụ thể) |
| Tham số truy vấn | `Query Parameters` | Gửi thêm thông tin phụ (lọc, tìm kiếm, phân trang, sắp xếp,...) trong URL           |

**Tham số động (Route Parameters)**

**🧠 Đặc điểm**

- Nằm trong đường dẫn URL (path).
    
- Cần được định nghĩa trong route bằng cú pháp `:tênThamSố`.
    
- Truy xuất thông qua `req.params`.

**📌 Cách sử dụng**

```js
// Định nghĩa route có tham số động
app.get('/users/:id', (req, res) => {
  const userId = req.params.id; // lấy giá trị tham số 'id'
  res.send(`Thông tin người dùng có id: ${userId}`);
});
```

**📌 Ví dụ**

| URL truy cập           | `req.params` trả về                                        |
| ---------------------- | ---------------------------------------------------------- |
| `/users/123`           | `{ id: '123' }`                                            |
| `/products/567/detail` | Nếu định nghĩa là `/products/:id/detail` → `{ id: '567' }` |

**Tham số truy vấn (Query Parameters)**

**🧠 Đặc điểm**

- Nằm sau dấu `?` trong URL.
    
- Có dạng `?key=value&key2=value2`.
    
- Truy xuất bằng `req.query`.

**📌 Cách sử dụng**

```js
app.get('/search', (req, res) => {
  const keyword = req.query.q;
  const sortBy = req.query.sort;
  res.send(`Tìm kiếm: ${keyword}, sắp xếp theo: ${sortBy}`);
});
```

**📌 Ví dụ**

| URL truy cập                             | `req.query` trả về                        |
| ---------------------------------------- | ----------------------------------------- |
| `/search?q=nodejs&sort=date`             | `{ q: 'nodejs', sort: 'date' }`           |
| `/products?category=phone&brand=samsung` | `{ category: 'phone', brand: 'samsung' }` |

|Tiêu chí|Tham số động (`params`)|Tham số truy vấn (`query`)|
|---|---|---|
|Vị trí|Trong path URL|Sau dấu `?` trong URL|
|Truy xuất trong Express|`req.params`|`req.query`|
|Dùng cho|Định danh tài nguyên cụ thể|Lọc, tìm kiếm, phân trang,...|
|Có thể có nhiều giá trị?|Có (nhiều route params)|Có (dùng dấu `&`)|
|Có thể bị thiếu không?|Không (nếu định nghĩa route)|Có (có thể bỏ bớt)|

**Gợi ý áp dụng thực tế**

| Tính năng           | Route mẫu                          | Dạng tham số |
| ------------------- | ---------------------------------- | ------------ |
| Chi tiết người dùng | `/users/:userId`                   | Route param  |
| Tìm kiếm sản phẩm   | `/products?keyword=phone`          | Query param  |
| Lọc đơn hàng        | `/orders?status=pending&sort=date` | Query param  |
| Chi tiết bài viết   | `/posts/:postId/comments`          | Route param  |
| Phân trang dữ liệu  | `/posts?page=2&limit=10`           | Query param  |

**Nâng cao:**

- Giả sử nếu khi truyền một chuỗi có **khoảng cách (dấu cách)** vào query parameter (Ví dụ: `hello world`) thì chúng ta sẽ:

- **Encode ở phía client**.
    
- **Decode ở phía server**.
    
- Không cố gắng "thủ công" thay khoảng trắng bằng `%20`, nên dùng hàm chuẩn.

**📌 Tại sao cần encode?**

1. URL không cho phép một số ký tự đặc biệt, bao gồm dấu cách.
    
2. Encode giúp backend **giải mã đúng giá trị thực** mà client gửi lên.
    
3. Tránh lỗi trong quá trình phân tích URL.

---
# Template Engine (Lấy ví dụ của Handlebar)

Template Engine là công cụ giúp bạn **nhúng logic vào HTML** và **tái sử dụng giao diện** dễ dàng trong các dự án web.

✅ Lợi ích khi dùng Template Engine:

| Tính năng                   | Mô tả                                                                      |
| --------------------------- | -------------------------------------------------------------------------- |
| Tái sử dụng giao diện       | Dùng chung các khối HTML (như layout, partials) thay vì viết lại nhiều lần |
| Giảm lặp mã HTML            | Sử dụng `partials` để dùng lại phần giống nhau (như header, footer)        |
| Dễ dàng thêm logic vào HTML | Hỗ trợ cú pháp như `{{#if}}`, `{{#each}}`, vòng lặp, điều kiện,...         |

**Cấu trúc thư mục**

```bash
views/
├── layouts/
│   └── main.hbs
├── partials/
│   ├── header.hbs
│   ├── footer.hbs
│   └── navbar.hbs
├── home.hbs
└── about.hbs
```

Trong một **dự án web hoàn chỉnh thực tế**, việc có **sử dụng Template Engine hay không** còn **phụ thuộc vào loại dự án** và **kiến trúc frontend-backend**.

**✅ Các trường hợp sử dụng:**

| Tình huống                                    | Lý do sử dụng Template Engine                                      |
| --------------------------------------------- | ------------------------------------------------------------------ |
| Web nội bộ, admin panel                       | Không cần frontend phức tạp, chỉ cần hiển thị dữ liệu đơn giản     |
| SSR (Server Side Rendering) đơn giản          | Ví dụ như dùng `EJS`, `Handlebars`, `Pug` trong Express.js         |
| Dự án nhỏ, demo, MVP (Minimum Viable Product) | Nhanh, dễ triển khai, không cần chia tách frontend/backend rõ ràng |
| Trang thông báo, xác nhận, email template     | Dùng template HTML đơn giản để render động nội dung                |

🔧 **Ví dụ tech stack**:

- Node.js + Express + Handlebars
    
- Python Flask + Jinja2
    
- PHP + Blade (Laravel)

**❌ Khi nào KHÔNG dùng Template Engine?**

🔥 Khi dùng **frontend framework hiện đại như React, Vue, Angular**

| Kiến trúc                             | Mô tả                                                                                         |
| ------------------------------------- | --------------------------------------------------------------------------------------------- |
| Frontend tách riêng hoàn toàn         | Giao diện dùng React/Vue/... build ra SPA hoặc CSR, gọi API từ backend                        |
| Backend chỉ đóng vai trò cung cấp API | Không render HTML, chỉ gửi JSON qua REST hoặc GraphQL                                         |
| SEO cần SSR chuyên sâu                | Sẽ dùng framework như Next.js (React) hoặc Nuxt.js (Vue) thay vì template engine truyền thống |
🔧 **Ví dụ tech stack**:

- React + Next.js (SSR, SSG)
    
- Vue + Nuxt
    
- Backend: Node.js (Express, Nest.js), Laravel, Django (REST API)

---
## 📦 PARTIALS

**🔹 Định nghĩa:**

- **Partial** là một đoạn HTML có thể được **tái sử dụng** ở nhiều nơi.
    
- Thường dùng cho những phần **lặp lại trong nhiều trang**, như `header`, `footer`, `navbar`,...

**🗂 Vị trí:**

- Thường được lưu trong thư mục: `views/partials/`

---
## 🧱 LAYOUT

**🔹 Định nghĩa:**

- **Layout** là một **template chính** chứa **khung HTML tổng thể** (ví dụ: `<html>`, `<body>`,...) dùng chung cho tất cả các trang.

**📌 Cách hoạt động:**

- Các trang con chỉ cần "nhét" nội dung vào phần `{{{body}}}` trong layout.
    
- Giúp **giữ giao diện thống nhất** mà không cần copy/paste giữa các file.


```html
<!-- views/layouts/main.hbs -->
<!DOCTYPE html>
<html>
<head>
  <title>My Site</title>
</head>
<body>
  {{> header}}
  {{{body}}}
  {{> footer}}
</body>
</html>
```

|Thành phần|Mục đích chính|Vị trí lưu|
|---|---|---|
|Template Engine|Tách giao diện và logic, hỗ trợ điều kiện, vòng lặp trong HTML|`views/`|
|Partials|Đoạn HTML tái sử dụng nhiều nơi (header, footer, navbar,...)|`views/partials/`|
|Layout|Giao diện tổng thể dùng chung cho các trang (có {{{body}}})|`views/layouts/`|

---
# SCSS (SASS)

| ❌ CSS Thuần                          | ✅ SCSS (SASS)                                                                                             |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Không có biến                        | Có biến (`$main-color`, `$font-size`) giúp dễ chỉnh sửa toàn cục                                          |
| Dễ lặp lại, dài dòng                 | Có `mixin`, `extend` giúp **tái sử dụng** và **code ngắn gọn**                                            |
| Viết selector dài, rối mắt           | Dùng **Nesting** (lồng selector) giúp **dễ đọc** và **có cấu trúc**                                       |
| Không có `import`                    | Dùng `@import`, `@use`, `@forward` để **tách file dễ quản lý**                                            |
| Khó bảo trì dự án lớn                | **Dễ bảo trì và mở rộng** nhờ cấu trúc rõ ràng, module hóa                                                |
| Không có hàm xử lý logic             | Có thể viết **hàm (function)** tùy chỉnh, hỗ trợ xử lý động (ví dụ: tính toán khoảng cách, màu sắc, v.v.) |
| Không hỗ trợ điều kiện hoặc vòng lặp | SCSS hỗ trợ `@if`, `@each`, `@for`, `@while` => giúp **tự động hóa CSS**                                  |

🎯 **Lợi ích thực tế khi dùng SCSS**

| Lợi ích                      | Mô tả                                                                            |
| ---------------------------- | -------------------------------------------------------------------------------- |
| 🔁 **Tái sử dụng code**      | Viết `mixin`, `function`, `extend` để dùng lại nhiều nơi                         |
| 🛠️ **Quản lý theo module**  | Dễ tách nhỏ các phần CSS thành nhiều file SCSS (theo từng component/layout/page) |
| 🎨 **Tùy chỉnh theme nhanh** | Thay đổi màu sắc, font-size chỉ cần sửa biến                                     |
| 🧠 **Giảm lỗi, dễ đọc**      | Nesting và biến giúp dễ hiểu cấu trúc, tránh nhầm lẫn                            |
| 🚀 **Phát triển nhanh hơn**  | Viết ít hơn, có công cụ hỗ trợ tốt hơn                                           |

🔧 **Quy trình sử dụng SCSS:**

1. Viết code bằng `.scss`
    
2. Dùng công cụ biên dịch sang `.css` (dùng `sass`, Webpack, Vite, Gulp,...)
    
3. Link file `.css` vào HTML như bình thường


**📦 Công cụ phổ biến để biên dịch SCSS:**

- CLI: `sass input.scss output.css`
    
- VS Code extension: Live Sass Compiler
    
- Webpack (`sass-loader`)
    
- Vite (`vite-plugin-sass`)
    
- Gulp (`gulp-sass`)

**📌 Kết luận:**

> Dùng SCSS giúp bạn **quản lý CSS một cách chuyên nghiệp**, đặc biệt hữu ích khi dự án ngày càng lớn, có nhiều thành viên và cần dễ bảo trì.

---
# Biến môi trường `.env`

- `.env` là một **file chứa các cặp `key=value`** dùng để lưu trữ **các thông tin cấu hình** quan trọng của ứng dụng.
    
- Giúp **tách biệt thông tin cấu hình khỏi mã nguồn** để dễ quản lý và bảo mật.

**📦 Ví dụ nội dung file `.env`:**

```json
# Thông tin database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASS=secret

# API Key
API_KEY=abcd1234

# JWT secret
JWT_SECRET=mysecretkey

# Cổng chạy server
PORT=3000
```

**❓ Tại sao nên dùng `.env`?**

|✅ Lý do|📋 Mô tả|
|---|---|
|🔐 **Bảo mật**|Không lưu thông tin nhạy cảm (mật khẩu, token, key) trong mã nguồn.|
|⚙️ **Dễ cấu hình**|Thay đổi giá trị nhanh chóng mà không cần sửa code.|
|🧳 **Tính di động**|Mỗi môi trường (dev, test, prod) dùng một file `.env` riêng biệt.|
|🔁 **Tái sử dụng**|Dễ dùng chung trong nhiều dự án, team, server...|

**🛠 Cách sử dụng `.env` trong Node.js:**

1. **Cài đặt thư viện**:

```bash
npm install dotenv
```

2. **Import vào file chính (thường là `app.js` hoặc `index.js`)**:

```js
require('dotenv').config();
```

3. **Sử dụng biến môi trường**:

```js
const port = process.env.PORT; 
const dbUser = process.env.DB_USER;
```

**📁 Lưu ý khi dùng `.env`:**

- **KHÔNG push file `.env` lên Git** 👉 Thêm `.env` vào file `.gitignore`
- Có thể tạo nhiều file:
	- `.env.development`
	    
	- `.env.test`
	    
	- `.env.production`

---
# Work Flow 

- **Routes (`routes/product.routes.js`)**
    
    - Tiếp nhận request (HTTP GET, POST...).
        
    - Gọi đến `Controller`.
        
- **Controllers (`controllers/product.controller.js`)**
    
    - Chịu trách nhiệm về HTTP (validate `req.body`, `req.params`, xử lý `req`, `res`).
        
    - Không chứa logic nghiệp vụ phức tạp.
        
    - Gọi đến `Service` để thực thi nghiệp vụ.
        
- **Services (`services/product.service.js`)**
    
    - Đây là "bộ não" của ứng dụng, chứa **business logic** (logic nghiệp vụ).
        
    - Ví dụ: "Để tạo một đơn hàng, hãy kiểm tra xem sản phẩm có còn tồn kho không, sau đó trừ tồn kho, rồi mới tạo đơn hàng".
        
    - Khi cần dữ liệu, nó sẽ _không_ tự mình gọi `Product.find(...)`. Thay vào đó, nó gọi đến `Repository`.
        
- **Repositories (`repositories/product.repository.js`)** 
    
    - Chứa **data access logic** (logic truy cập dữ liệu).
        
    - Nó cung cấp các hàm như `getDetailedProducts()`, `findProductById()`, `updateStock()`.
        
    - Bên trong các hàm này mới chính là nơi chứa code Mongoose: `Product.aggregate(...)`, `Product.findByIdAndUpdate(...)`.

| Layer      | Vai trò                                 |
| ---------- | --------------------------------------- |
| Controller | nhận request, gọi service, trả response |
| Service    | xử lý logic ghép dữ liệu                |
| Repository | truy vấn database                       |
| Model      | schema                                  |
| Utils      | logic đơn giản tái sử dụng              |
