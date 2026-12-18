# GraphQL API

## Định nghĩa

- **GraphQL** là một ngôn ngữ truy vấn dữ liệu dành cho API, được phát triển bởi Facebook
	
- Cho phép **client yêu cầu chính xác dữ liệu cần thiết**, không hơn, không kém.
    
- Không bị ràng buộc bởi mô hình REST truyền thống (nhiều endpoint).
    
- Giao tiếp qua HTTP (thường là POST) với payload dạng JSON.

---
## Cách hoạt động

### **Schema-Driven**

- Mọi API GraphQL đều bắt đầu bằng **schema** định nghĩa các kiểu dữ liệu và truy vấn (query) khả dụng.

```json
type User {
  id: ID!
  name: String
  posts: [Post]
}

type Query {
  user(id: ID!): User
}
```

---
### **Query Request**

Client gửi một **truy vấn (query)** đến endpoint duy nhất (thường là `/graphql`)

```json
{
  user(id: "123") {
    name
    posts {
      title
    }
  }
}
```

---
### **Response**

Server sẽ trả về **JSON chính xác theo cấu trúc yêu cầu**

```json
{
  "data": {
    "user": {
      "name": "Nguyễn Văn A",
      "posts": [
        { "title": "Bài viết 1" },
        { "title": "Bài viết 2" }
      ]
    }
  }
}
```

---
## Ưu - nhược điểm

✅ Ưu điểm:

| Ưu điểm                  | Mô tả                                                             |
| ------------------------ | ----------------------------------------------------------------- |
| 🔍 Truy vấn chính xác    | Lấy đúng dữ liệu cần, giảm băng thông.                            |
| 🔄 Một endpoint duy nhất | Không cần nhiều endpoint như REST.                                |
| 📦 Tích hợp dễ dàng      | Dễ tích hợp với nhiều frontend khác nhau (Web, Mobile...).        |
| 🔧 Schema rõ ràng        | Dễ kiểm thử, có thể tạo tài liệu API tự động.                     |
| 🔁 Realtime dễ dàng      | Hỗ trợ **subscriptions** để cập nhật dữ liệu theo thời gian thực. |

❌ Nhược điểm:

| Nhược điểm                     | Mô tả                                                                |
| ------------------------------ | -------------------------------------------------------------------- |
| 📚 Cần học thêm                | Phức tạp hơn REST cho người mới.                                     |
| ⚠️ Có thể lạm dụng truy vấn    | Truy vấn quá sâu hoặc nhiều gây overload server nếu không kiểm soát. |
| 🛡️ Cần kiểm soát tốt bảo mật  | Truy vấn linh hoạt dễ bị dò thông tin nếu không set permission tốt.  |
| 🐘 Không phù hợp với mọi dự án | Với hệ thống đơn giản, REST có thể dễ triển khai hơn.                |

---
## GraphQL API phù hợp trong trường hợp nào ?

GraphQL API **phù hợp nhất trong các dự án có nhu cầu linh hoạt, phức tạp về dữ liệu và tối ưu hóa hiệu năng truyền tải giữa client-server**.

✅ **1. Ứng dụng có giao diện động, nhiều loại client khác nhau**

- Ví dụ: Web app + mobile app + smartwatch + smart TV cùng truy cập một API.
    
- **Vì sao phù hợp**: mỗi client có thể yêu cầu lượng dữ liệu khác nhau từ cùng 1 API GraphQL (không cần nhiều endpoint như REST).
    

> **Ví dụ:** Một trang e-commerce với admin dashboard, ứng dụng khách hàng, và ứng dụng giao hàng – mỗi phần cần truy xuất dữ liệu khác nhau.

---
✅ **2. Dự án cần tối ưu hóa băng thông**

- Ứng dụng di động, đặc biệt ở khu vực có mạng yếu (3G, chập chờn...).
    
- **GraphQL giúp**: chỉ lấy đúng data cần → nhẹ hơn → phản hồi nhanh hơn.

---
✅ **3. Hệ thống có dữ liệu quan hệ phức tạp**

- Các đối tượng liên quan nhau nhiều cấp như:
    
    - Người dùng → Bài viết → Bình luận → Người bình luận...
        
    - Sản phẩm → Đánh giá → Người đánh giá → Lịch sử mua hàng...

> **GraphQL cho phép bạn lồng truy vấn dữ liệu nhiều cấp** trong một câu query duy nhất, thay vì gọi API lặp đi lặp lại như REST.

---
 ✅ **4. Dự án phát triển nhanh, thay đổi liên tục**

- GraphQL giúp **dễ mở rộng schema**, không cần tạo endpoint mới mỗi lần thêm field.
    
- Giảm rủi ro "breaking change" so với REST.

> Phù hợp với các startup, MVP, sản phẩm đang thử nghiệm.

---
✅ **5. Cần realtime hoặc theo dõi thay đổi dữ liệu**

- Với **GraphQL subscriptions**, bạn có thể cập nhật giao diện theo thời gian thực.
    
    - Chat app, thông báo realtime, dashboard live update...

---
✅ **6. Tích hợp với frontend hiện đại**

- Nếu bạn đang dùng **React, Vue, Angular, Next.js...**, GraphQL kết hợp cực tốt với:
    
    - **Apollo Client**
        
    - **Relay**
        
    - **urql**

---
## ❌ Khi nào KHÔNG NÊN dùng GraphQL?

| Tình huống                                                      | Lý do                             |
| --------------------------------------------------------------- | --------------------------------- |
| Dự án nhỏ, đơn giản (CRUD đơn giản)                             | REST dễ triển khai, đủ dùng.      |
| Backend không hỗ trợ tốt GraphQL (legacy system)                | Tích hợp tốn công.                |
| Không có khả năng kiểm soát truy vấn sâu (no query depth limit) | Dễ bị abuse, DDOS.                |
| Không cần tính linh hoạt cao                                    | REST hoặc gRPC có thể tối ưu hơn. |

---
## Ví dụ thực tế nên dùng GraphQL

- ✅ **Shop bán hàng online** (frontend cần dữ liệu khác nhau cho trang chủ, chi tiết sản phẩm, giỏ hàng...)
    
- ✅ **Ứng dụng mạng xã hội** (truy vấn bài viết, bình luận, người đăng...)
    
- ✅ **Ứng dụng học trực tuyến** (lấy dữ liệu khóa học, giảng viên, bài tập...)
    
- ✅ **CMS hiện đại / Blog system**
    
- ✅ **Dashboard phân tích / báo cáo động**

---
# gRPC API

**gRPC (Google Remote Procedure Call)** là một framework mã nguồn mở dùng để xây dựng hệ thống giao tiếp giữa các ứng dụng và dịch vụ (Service-to-Service Communication).

gRPC cho phép một ứng dụng gọi hàm (function/method) được triển khai trên một ứng dụng khác, thậm chí ứng dụng đó có thể chạy trên một máy chủ hoặc môi trường hoàn toàn khác.

Điểm đặc biệt là ứng dụng gọi hàm không cần biết cách hàm đó được triển khai bên phía server. Nó chỉ cần biết:
- Tên service và method cần gọi.
- Các tham số đầu vào (request).
- Cấu trúc dữ liệu trả về (response).

**Các thành phần và công nghệ cốt lõi của gRPC**:

1. **Remote Procedure Call (RPC)**

RPC là mô hình cho phép một chương trình gọi một procedure hoặc function nằm trên một chương trình khác (thực thi function trên 1 server khác) **thông qua mạng**. Client gửi request qua mạng, server thực thi và gửi kết quả trở lại.

2. **HTTP/2**

gRPC sử dụng HTTP/2 làm giao thức truyền tải mặc định.

HTTP/2 mang lại một số đặc điểm quan trọng:

- **Multiplexing:** Nhiều request có thể truyền đồng thời trên một kết nối TCP.
- **Binary Framing:** Dữ liệu HTTP/2 được chia thành các frame nhị phân.
- **Header Compression:** Sử dụng HPACK để nén HTTP headers.
- **Persistent Connection:** Có thể tái sử dụng kết nối TCP cho nhiều RPC.
- **Bidirectional Streaming:** Cho phép client và server truyền dữ liệu hai chiều đồng thời.

Đây là một trong những lý do gRPC phù hợp với các hệ thống microservices cần giao tiếp thường xuyên và có độ trễ thấp.

3. **Protocol Buffers (Protobuf)**

**Protobuf (Protocol Buffers)** là cơ chế serialization do Google phát triển, được sử dụng phổ biến với gRPC để định nghĩa cấu trúc dữ liệu và chuyển đổi dữ liệu thành định dạng nhị phân.

Thay vì trao đổi JSON dưới dạng văn bản, gRPC thường sử dụng Protobuf để mã hóa dữ liệu thành binary format.

**Lợi ích của Protobuf:**
- Kích thước dữ liệu thường nhỏ hơn JSON.
- Serialization/deserialization nhanh.
- Định nghĩa schema rõ ràng.
- Hỗ trợ nhiều ngôn ngữ lập trình.
- Hỗ trợ phát triển API có cấu trúc và kiểm soát tương thích phiên bản.

==> Lưu ý: gRPC không bắt buộc phải sử dụng Protobuf trong mọi trường hợp. Tuy nhiên, Protobuf là cơ chế mặc định và phổ biến nhất.

**Bốn loại RPC:**

| Loại RPC                | Client gửi | Server trả về | Ví dụ               |
| ----------------------- | ---------- | ------------- | ------------------- |
| Unary                   | 1          | 1             | Lấy thông tin user  |
| Server Streaming        | 1          | N             | Theo dõi trạng thái |
| Client Streaming        | N          | 1             | Upload dữ liệu      |
| Bidirectional Streaming | N          | N             | Chat realtime       |

**So sánh gRPC và REST API**

| Tiêu chí           | REST API                 | gRPC                                               |
| ------------------ | ------------------------ | -------------------------------------------------- |
| Kiến trúc          | Resource-oriented        | RPC-oriented                                       |
| Giao thức phổ biến | HTTP/1.1, HTTP/2         | HTTP/2                                             |
| Data format        | JSON thường dùng         | Protobuf mặc định                                  |
| Serialization      | Text-based thường gặp    | Binary                                             |
| API Definition     | OpenAPI phổ biến         | Protocol Buffers                                   |
| Communication      | Request/Response         | Unary và Streaming                                 |
| Browser support    | Native                   | Cần giải pháp như gRPC-Web                         |
| Độ phức tạp        | Dễ tiếp cận              | Phức tạp hơn                                       |
| Performance        | Phụ thuộc implementation | Thường hiệu quả với payload nhỏ, giao tiếp dày đặc |
| Debugging          | Dễ bằng curl/Postman     | Cần grpcurl, Postman hoặc công cụ tương thích      |

**Ưu điểm:**
- Hiệu năng tốt: Protobuf và HTTP/2 giúp giảm overhead khi trao đổi dữ liệu
- **Hỗ trợ đa ngôn ngữ**: Một service viết bằng Go có thể giao tiếp với client viết bằng Python, Java, C++, Node.js...

**Nhược điểm:** 
- Khó debug hơn REST API
- Browser không hỗ trợ gRPC native theo cách thông thường
- Phức tạp hơn trong việc triển khai
- **Khó quan sát dữ liệu hơn**: Các công cụ giám sát HTTP truyền thống thường dễ đọc request/response JSON hơn. Với gRPC, cần công cụ hỗ trợ decode Protobuf hoặc instrumentation phù hợp.

---
# REST API

## Định nghĩa

### **REST** 

- Là kiến trúc phần mềm phổ biến nhất hiện nay trên internet. 
	
- Nó không phải là 1 giao thức hay tiêu chuẩn, mà đơn giản nó là một bộ các ràng buộc và quy ước.
	
- Nó giúp thiết kế API để  xây dụng các hệ thống phần mềm có thể giao tiếp với nhau qua HTTP theo cách đơn giản, dễ bảo trì, và không rối rắm, nhất quán và mở rộng được.

### **API** (**A**pplication **P**rogramming **I**nterface) 

- Là một tập các quy tắc và cơ chế mà theo đó, một ứng dụng hay một thành phần sẽ tương tác với một ứng dụng hay thành phần khác. 
	
- API có thể trả về dữ liệu mà bạn cần cho ứng dụng của mình ở những kiểu dữ liệu phổ biến như JSON hay XML.

### **RESTful API** 

- Là một tiêu chuẩn dùng trong việc thiết kế API cho các ứng dụng web để quản lý các resource.
	
- Là một API **tuân thủ đầu đủ** các nguyên lý thiết kế của REST (REpresentational State Transfer), cho phép các hệ thống giao tiếp với nhau qua HTTP theo cách rõ ràng, đơn giản và nhất quán.

| REST API                                    | RESTful API                                         |
| ------------------------------------------- | --------------------------------------------------- |
| Chỉ cần sử dụng HTTP methods với API.       | Là REST API **tuân thủ đầy đủ các nguyên lý REST**. |
| Có thể vi phạm một vài nguyên lý REST.      | Không vi phạm các nguyên lý REST.                   |
| Ví dụ: `/getUser?id=1` dùng GET method.     | Ví dụ: `/users/1` rõ ràng là resource-oriented.     |
| Thường là cách gọi phổ biến và chung chung. | Là cách gọi mang tính chất kỹ thuật chính xác hơn.  |

**Tài nguyên (Resources)**: 

- Trong REST, **tài nguyên** là bất kỳ **thực thể dữ liệu** nào bạn muốn quản lý và thao tác thông qua API.
	
- Mỗi **đối tượng** trong hệ thống (người dùng, bài viết, sản phẩm, đơn hàng, bình luận...) đều là **một loại tài nguyên**.
    
- Các tài nguyên này được định danh duy nhất qua **URL (Uniform Resource Identifier – URI)**.

---
## Các nguyên tắc của REST

Để một API được coi là **RESTful**, nó phải tuân theo 6 nguyên tắc sau:

1. **Client-Server**: Tách biệt client (frontend) và server (backend) để đảm bảo tính linh hoạt và mở rộng. Client chỉ cần biết API để tương tác.
    
2. **Stateless**: Mỗi request từ client gửi đến server phải **độc lập** và không phụ thuộc request trước đó, server không lưu trạng thái của client giữa các request.
	
	- Ví dụ: không lưu thông tin người dùng trong session.
	    
3. **Cacheable**: API có thể hỗ trợ caching để giảm tải server và tăng tốc độ phản hồi.
    
4. **Uniform Interface**: API phải có giao diện đồng nhất, bao gồm:
    
    - Sử dụng các **HTTP Method** chuẩn (GET, POST, PUT, DELETE,...).
        
    - Sử dụng **URL rõ ràng** để đại diện cho resource (`/users`, `/products`).
        
    - Sử dụng **HTTP status code chuẩn** (200 OK, 404 Not Found, 500 Internal Server Error...).
        
5. **Layered System**: API có thể được thiết kế theo nhiều lớp (layers) để tăng cường bảo mật và mở rộng. Ví dụ như proxy, gateway,...
    
6. **Code on Demand (Tùy chọn)**: Server có thể gửi code (JavaScript) để client thực thi.

---
## HTTP Method trong RESTful API

| Method | Chức năng                 | Ví dụ URL                                   |
|--------|---------------------------|---------------------------------------------|
| GET    | Lấy dữ liệu               | `/users` (Lấy danh sách users)             |
| POST   | Tạo mới dữ liệu           | `/users` (Tạo user mới)                    |
| PUT    | Cập nhật toàn bộ dữ liệu  | `/users/1` (Cập nhật toàn bộ thông tin user có ID=1) |
| PATCH  | Cập nhật một phần dữ liệu | `/users/1` (Chỉ cập nhật một số trường của user ID=1) |
| DELETE | Xóa dữ liệu               | `/users/1` (Xóa user có ID=1)               |

---
## Thiết kế URL RESTful API chuẩn

- **Dùng danh từ, không dùng động từ**  
    ❌ `/getUsers` → ✅ `/users`  
    ❌ `/deleteUser/1` → ✅ `/users/1`
    
- **Sử dụng dấu gạch ngang (`-`) thay vì gạch dưới (`_`)**  
    ❌ `/user_list` → ✅ `/user-list`
    
- **Dùng số nhiều cho resource**  
    ❌ `/user` → ✅ `/users`
    
- **Sử dụng Query Parameters cho filter, sort, search**  
    ✅ `/users?age=25&sort=name`

```http
GET /api/v1/home       ✅ Trang chủ
GET /api/v1/products   ✅ Danh sách sản phẩm
GET /api/v1/search     ✅ Tìm kiếm
GET /api/v1/profile    ✅ Hồ sơ cá nhân
```

| Method | Có body JSON? | ID nằm ở đâu? | Dùng khi                  |
| ------ | ------------- | ------------- | ------------------------- |
| GET    | ❌ Không       | URL           | Lấy data                  |
| POST   | ✅ Có          | Body          | Tạo mới resource          |
| PUT    | ✅ Có          | URL           | Cập nhật toàn bộ resource |
| PATCH  | ✅ Có          | URL           | Cập nhật 1 phần resource  |
| DELETE | ❌ (hoặc có)   | URL           | Xóa resource              |
📌 **Chỉ POST tạo resource mới nên mới không có id → id tự sinh trong DB**  
📌 Còn UPDATE hoặc DELETE resource **luôn phải xác định ID trong URL**

---
## Bảo mật RESTful API

- **Sử dụng Bearer Token / JWT (JSON Web Token) để xác thực**.
    
- **Giới hạn số lần request bằng Rate Limiting**.
    
- **Bảo vệ CORS (Cross-Origin Resource Sharing)**.
    
- **Dùng HTTPS để mã hóa dữ liệu**.

---
## Triển khai RESTful API lên thực tế

- **Sử dụng cloud** như **Heroku, Vercel, Render, AWS EC2**.
    
- **Sử dụng Docker** để đóng gói API.
    
- **Kết hợp với database MySQL hoặc MongoDB**.

---
## Header

**HTTP Headers** chứa thông tin về request và response giữa client và server. Chúng giúp xác định cách dữ liệu được gửi và nhận, nó mang các thông tin bổ sung như

- Định dạng dữ liệu (`Content-Type`)
    
- Xác thực (`Authorization`)
    
- Caching
    
- Cookies
    
- Thông tin client/server,...

🛠 **Phân loại chính của HTTP Headers:**

- **Request Headers**: Gửi từ client đến server.
    
- **Response Headers**: Server phản hồi về client.
    
- **Entity Headers**: Cung cấp thông tin về nội dung (Content-Type, Content-Length...).
    
- **Security Headers**: Giúp bảo mật request/response (CORS, CSP...).

---
### Request Header

**Cấu trúc**

```json
GET /api/users HTTP/1.1
Host: example.com
Authorization: Bearer <token>
Content-Type: application/json
User-Agent: PostmanRuntime/7.28.0
Accept: application/json
```

| Header             | Vai trò                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------ |
| `Host`             | Tên miền của server (bắt buộc trong HTTP/1.1)                                              |
| `Content-Type`     | Kiểu dữ liệu gửi lên server (`application/json`, `text/html`)                              |
| `Authorization`    | Thông tin xác thực (`Bearer token`, `Basic auth`). Chứa token JWT hoặc API key để xác thực |
| `Accept`           | Kiểu dữ liệu client muốn nhận về (`application/json`, ...)                                 |
| `User-Agent`       | Thông tin về client (trình duyệt, tool, app)                                               |
| `Cookie`           | Gửi cookie từ client → server                                                              |
| `Referer`          | URL trang trước (client đến từ đâu)                                                        |
| `X-Requested-With` | Thường là `XMLHttpRequest` – dùng để phân biệt request từ JS                               |
| `Cache-Control`    | Yêu cầu cách caching cho response (`no-cache`, `max-age=0`)                                |

---
### Response Header

**Cấu trúc:**

```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 123
Cache-Control: no-cache
Set-Cookie: sessionId=abc123; HttpOnly
X-Powered-By: Express
```

| Header             | Vai trò                                                           |
| ------------------ | ----------------------------------------------------------------- |
| `Content-Type`     | Kiểu dữ liệu mà server trả về (thường là `application/json`)      |
| `Content-Length`   | Kích thước response body (byte)                                   |
| `Cache-Control`    | Server hướng dẫn client có nên cache hay không                    |
| `Set-Cookie`       | Gửi cookie về cho client lưu trữ                                  |
| `WWW-Authenticate` | Gợi ý client gửi xác thực (dùng trong 401 Unauthorized)           |
| `Access-Control-*` | Các header phục vụ **CORS** (cho phép domain khác truy cập)       |
| `ETag`             | ID duy nhất để kiểm tra thay đổi tài nguyên (dùng cho cache)      |
| `X-Powered-By`     | Server được build bởi công nghệ nào (Node.js, Express, PHP...)    |
| `Retry-After`      | Thông báo client nên thử lại sau X giây (503 Service Unavailable) |

---

| **Security Header** | `Strict-Transport-Security`   | Buộc sử dụng HTTPS                                              |
| ------------------- | ----------------------------- | --------------------------------------------------------------- |
|                     | `X-Frame-Options`             | Ngăn chặn clickjacking                                          |
|                     | `X-Content-Type-Options`      | Ngăn chặn MIME-type sniffing                                    |

---
## Status code

**Status Code** là mã số phản hồi từ server, giúp client biết trạng thái của request.

| Mã  | Loại         | Ý nghĩa                                         |
| --- | ------------ | ----------------------------------------------- |
| 1xx | Thông tin    | Yêu cầu đang được xử lý                         |
| 2xx | Thành công   | Request thành công                              |
| 3xx | Chuyển hướng | Chỉ ra hành động tiếp theo để thực hiện yêu cầu |
| 4xx | Lỗi client   | Request sai do phía client                      |
| 5xx | Lỗi server   | Server có vấn đề                                |

| Mã                             | Ý nghĩa                  | Chi tiết                                                                               |
| ------------------------------ | ------------------------ | -------------------------------------------------------------------------------------- |
| **100 Continue**               | Tiếp tục                 | Server đã nhận phần header, client có thể gửi tiếp request body                        |
| **200 OK**                     | Thành công               | Request xử lý thành công                                                               |
| **201 Created**                | Tạo mới thành công       | Một resource mới đã được tạo (thường dùng sau 1 yêu cầu POST hoặc PUT)                 |
| **202 Accepted**               | Đã nhận xử lý            | Request được chấp nhận nhưng xử lý bất đồng bộ                                         |
| **204 No Content**             | Thành công không dữ liệu | Thành công nhưng không trả nội dung (thường dùng sau 1 yêu cầu DELETE)                 |
| **301 Moved Permanently**      | Chuyển hướng vĩnh viễn   | Resource được yêu cầu đã được chuyển vĩnh viễn đến một URL mới                         |
| **302 Found**                  | Chuyển hướng tạm thời    | Resource được yêu cầu đã được chuyển tạm thời đến một URL khác                         |
| **304 Not Modified**           | Không thay đổi           | Cho biết Resource không bị thay đổi kể từ lần truy cập trước. Client có thể dùng cache |
| **307 Temporary Redirect**     | Chuyển hướng tạm thời    | Giữ nguyên HTTP method khi redirect                                                    |
| **308 Permanent Redirect**     | Chuyển hướng vĩnh viễn   | Giữ nguyên HTTP method                                                                 |
| **400 Bad Request**            | Request lỗi              | Dữ liệu được gửi từ client không hợp lệ hoặc sai format hoặc thiếu dữ liệu             |
| **401 Unauthorized**           | Chưa xác thực            | Thiếu hoặc token không hợp lệ (chưa xác thực)                                          |
| **403 Forbidden**              | Bị từ chối               | Xác thực rồi nhưng không có **quyền** truy cập Resource, hoặc bị từ chối vì lý do khác |
| **404 Not Found**              | Không tìm thấy           | Resource không tồn tại (vd: gõ sai URL)                                                |
| **405 Method Not Allowed**     | Sai method               | API không hỗ trợ method này                                                            |
| **408 Request Timeout**        | Hết thời gian            | Request quá lâu                                                                        |
| **409 Conflict**               | Xung đột dữ liệu         | Ví dụ: đăng ký email đã tồn tại                                                        |
| **410 Gone**                   | Đã bị xóa                | Resource không có nữa                                                                  |
| **413 Payload Too Large**      | Request quá lớn          | File upload vượt giới hạn                                                              |
| **415 Unsupported Media Type** | Sai Content-Type         | Ví dụ gửi JSON nhưng header sai                                                        |
| **422 Unprocessable Entity**   | Dữ liệu sai              | Valid nhưng không xử lý được (thường dùng trong validation)                            |
| **429 Too Many Requests**      | Quá giới hạn request     | Thường dùng cho rate limiting                                                          |
| **500 Internal Server Error**  | Lỗi hệ thống             | Server gặp lỗi chung chung không rõ (thường là lỗi do lập trình)                       |
| **501 Not Implemented**        | Chưa hỗ trợ              | API chưa được implement                                                                |
| **502 Bad Gateway**            | Gateway lỗi              | Server trung gian nhận phản hồi không hợp lệ                                           |
| **503 Service Unavailable**    | Server tạm thời quá tải  | Hoặc thường dùng khi bảo trì                                                           |
| **504 Gateway Timeout**        | Timeout                  | Server trung gian timeout                                                              |

---
## Version

Trong **RESTful API**, _version (phiên bản API)_ là cách để bạn quản lý các thay đổi theo thời gian mà **không làm ảnh hưởng đến ứng dụng đang sử dụng API cũ**. Khi API phát triển lâu dài, bạn sẽ cần thêm tính năng mới, thay đổi cấu trúc dữ liệu trả về, hoặc tối ưu logic. Nếu không có versioning, client cũ sẽ bị lỗi ngay khi bạn thay đổi API.

✅ Tại sao cần version cho RESTful API?

- **Đảm bảo backward compatibility** (không phá API cũ của client đang dùng).
    
- **Dễ duy trì và nâng cấp hệ thống**.
    
- **Triển khai tính năng mới dễ dàng**.
    
- **Giảm rủi ro khi refactor API**.

✅ Khi nào cần tạo version mới?

Bạn nên tạo version mới nếu có thay đổi **breaking changes**, ví dụ:

- Thay đổi cấu trúc JSON response
    
- Đổi tên field
    
- Xóa endpoint cũ
    
- Thay đổi logic business trả khác dữ liệu
    
- Thay đổi trong format request, validation

Nếu chỉ **thêm field mới hoặc thêm endpoint mới** → _không cần tạo version mới_.

✅ Các cách version phổ biến trong RESTful API

|Cách version|Ví dụ|Ưu điểm|Nhược điểm|
|---|---|---|---|
|**Trong URL**|`GET /api/v1/users`|Dễ hiểu, phổ biến nhất|URL phải đổi khi upgrade|
|**Trong Header**|`Accept: application/vnd.myapi.v2+json`|Gọn URL, chuyên nghiệp|Client phải cấu hình thêm|
|**Query Params**|`/users?version=1`|Đơn giản|Không được khuyến khích|
|**Subdomain**|`v2.api.example.com/users`|Rõ ràng cho microservices|Quản lý hạ tầng phức tạp|
✅ Ví dụ thực tế

Version trong URL (phổ biến nhất)

```http
GET /api/v1/users
POST /api/v1/users
GET /api/v2/users   // version mới
```

Version trong Header

```http
GET /users
Accept: application/vnd.myapp.v2+json
```

✅ Best Practices khi version API

Luôn bắt đầu từ `v1`  
Ghi rõ version trong tài liệu API (Swagger / Postman)  
Luôn hỗ trợ song song ít nhất 2 version (v1 + v2)  
Thông báo trước khi **deprecate** version cũ  
Đặt rule rõ ràng khi nào thì tạo version mới

## Stateless

**Stateless** trong REST nghĩa là **server không lưu trạng thái (state) của client giữa các request**.  
Mỗi request phải **tự chứa đủ thông tin** để server hiểu và xử lý mà **không phụ thuộc vào các request trước đó**.

🎯 Vì sao REST API lại phải stateless?

- Giúp **tăng khả năng mở rộng (scalability)** – có thể dễ dàng load balancing giữa nhiều server.
    
- **Dễ bảo trì & dễ cache**.
    
- Server **không tốn tài nguyên** để lưu session cho client.
    
- Phù hợp với **kiến trúc microservices**.

Ví dụ trường hợp vi phạm tính stateless:
- Request đầu tiên lấy thông tin cơ bản của sách với `id` là `123`

```http
GET /api/book/123
```

- Request thứ hai lấy thông tin chi tiết của sách, ta không chỉ rõ id của sách vì server đang lưu trạng thái của request đầu tiên để biết id là `123`  => Vi phạm tính stateless vì server đang **lưu trạng thái giữa các request** (lưu id của sách ở request đầu tiên).

```http
GET /api/book-details
```

**Lưu ý:** Tính **Stateless** chỉ liên quan đến **trạng thái phiên làm việc (session state) giữa client và server**, chứ **không liên quan đến việc server xử lý nội bộ thế nào** (không liên quan đến việc 1 api query bao nhiêu bảng, gọi bao nhiêu service, logic phức tạp ra sao).

---
# So sánh các API

## So sánh GraphQL với REST API và Graph API

| Tiêu chí                | REST API               | GraphQL API                        | Graph API (Facebook)      |
| ----------------------- | ---------------------- | ---------------------------------- | ------------------------- |
| Mô hình dữ liệu         | Tài nguyên (Resource)  | Đồ thị: schema và truy vấn JSON    | Đồ thị: node - edge       |
| Endpoint                | Nhiều endpoint         | Một endpoint duy nhất (`/graphql`) | Đa endpoint cho từng node |
| Truy vấn dữ liệu        | Cố định, dư/thiếu data | Tùy chỉnh, chính xác theo nhu cầu  | Theo path với fields      |
| Tài liệu (Docs)         | Thủ công               | Tự động tạo từ schema              | Có tài liệu của riêng     |
| Tương tác nhiều cấp     | Gọi nhiều request      | Một truy vấn duy nhất lồng nhau    | Có thể qua edge           |
| Realtime (subscription) | Không có               | Có hỗ trợ mạnh                     | Không hỗ trợ              |

| Tiêu chí / API               | **RESTful API**                  | **GraphQL API**                         | **Graph API**                          |
| ---------------------------- | -------------------------------- | --------------------------------------- | -------------------------------------- |
| 🔥 **Mức độ phổ biến chung** | ⭐⭐⭐⭐⭐ (rất cao)                  | ⭐⭐ đến ⭐⭐⭐⭐ (tăng nhanh)                | ⭐⭐ (giới hạn trong một số nền tảng)    |
| 🧑‍💻 **Được dùng trong**    | Hầu hết các hệ thống backend     | Web/mobile hiện đại, frontend linh hoạt | Facebook, Microsoft, Neo4j...          |
| 🧰 **Hệ sinh thái hỗ trợ**   | Rất rộng (mọi ngôn ngữ, tool)    | Rộng (Apollo, Relay, GraphQL Yoga...)   | Bị giới hạn trong từng nền tảng riêng  |
| 📈 **Xu hướng phát triển**   | Ổn định, vẫn là tiêu chuẩn chính | Đang tăng mạnh, đặc biệt trong frontend | Ít thay đổi, chỉ dùng cho nền tảng gốc |
| 📊 **Khả năng tùy biến**     | Trung bình                       | Rất cao (truy vấn tùy chỉnh)            | Trung bình, theo structure sẵn có      |
| 🔄 **Realtime & dynamic UI** | Cần socket hoặc polling          | Có hỗ trợ Subscriptions                 | Không hỗ trợ realtime                  |

---
### ✅ 1. **RESTful API – Phổ biến nhất**

- **Chiếm hơn 70–80% các API hiện nay**.
    
- Sử dụng rộng rãi trong:
    
    - Website, mobile app, hệ thống nội bộ, IoT, microservices…
        
- Có mặt ở mọi nơi: Laravel, Spring Boot, Django, Express.js, .NET...

> **Thích hợp cho**: Hệ thống đơn giản đến phức tạp, dễ maintain, dễ tích hợp.

---

### ✅ 2. **GraphQL API – Đang tăng nhanh**

- Ngày càng được ưa chuộng, đặc biệt trong:
    
    - **Startup**, **frontend hiện đại**, **ứng dụng có UI động**, **Mobile app**.
        
- Các công ty lớn đã áp dụng: Facebook, GitHub, Shopify, Twitter, Netflix, Pinterest...

> **Thích hợp cho**: Ứng dụng đa nền tảng, yêu cầu hiệu suất cao, cần linh hoạt dữ liệu.

---

### ✅ 3. **Graph API – Dùng cho nền tảng cụ thể**

- Không phải là công nghệ chung chung, mà là **API của Facebook, Microsoft, Neo4j...** theo mô hình đồ thị.
    
- Phổ biến trong:
    
    - Tích hợp Facebook (truy xuất bài viết, bạn bè, bình luận…)
        
    - Microsoft 365 (quản lý lịch, email, user)
        
    - Neo4j – các ứng dụng về **graph database**.


> **Thích hợp cho**: Khi bạn làm việc với nền tảng **Facebook, Microsoft, Neo4j**, không dùng như một API chung cho mọi hệ thống.

---
 **Kết luận nhanh**

- ✅ **REST API**: tiêu chuẩn mặc định → dễ học, dễ triển khai, cực kỳ phổ biến.
    
- 🌱 **GraphQL API**: đang bùng nổ → rất mạnh trong frontend hiện đại.
    
- 🔒 **Graph API**: chỉ phù hợp nếu bạn tích hợp **Facebook, Microsoft**, hoặc làm việc với **graph database như Neo4j**.

---
# Statefull - Stateless

| Tiêu chí               | Stateful                                         | Stateless                                               |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------- |
| **Khái niệm**          | Có **ghi nhớ trạng thái** qua các lần tương tác  | **Không ghi nhớ trạng thái**, mỗi lần gọi đều độc lập   |
| **Trạng thái (State)** | Lưu trữ thông tin phiên làm việc, người dùng,... | Không lưu gì về trạng thái trước đó                     |
| **Ví dụ thực tế**      | Như nhân viên nhớ bạn gọi món gì lần trước       | Như máy bán hàng tự động – mỗi lần mua là mới hoàn toàn |

---
# Account Linking

## Tổng quan
Nguyên tắc cốt lõi là: **Email là định danh duy nhất cho một người dùng (User), còn Google hay Password chỉ là các "phương thức" (methods) để xác thực người dùng đó.**

Cấu trúc bảng users khuyến nghị:

```
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255),
    password_hash VARCHAR(255) NULL,  
    google_id VARCHAR(255) NULL UNIQUE, 
    is_email_verified BOOLEAN DEFAULT FALSE,
    -- Các trường khác như avatar, created_at, ...
);
```

**Điểm mấu chốt:**

- `email` phải là `UNIQUE`. Đây là "mỏ neo" để liên kết.
    
- `password_hash` và `google_id` đều có thể là `NULL`.

## Workflow 1: User đã có tài khoản Email/Password, sau đó Đăng nhập bằng Google.

1. User nhấn "Login with Google", sau khi hoàn tất xác thực sẽ được Google redirect về backend `/google/callback` kèm theo code.
2. Backend dùng code này để gọi API Google, đổi lấy access token và thông tin profile (emai, name,...).
3. Kiểm tra email đã được verified chưa: email_verified trong profile Google trả về có phải là true không. Nếu là false thì ta không nên tin tưởng email này và không nên thực hiện liên kết (tương tự nếu trong database đã tồn tại 1 record có chứa email của google mà is_email_verified).
4. Nếu email_verified trong profile google là true, thực hiện truy vấn db để tìm kiếm tài khoản user:
	- Nếu user không tồn tại: nghĩa là email này chưa được dùng để tạo tài khoản trên app. Tạo user mới trong db như sau:
```
const newUser = await db.users.create({
  data: {
    email: googleProfile.email,
    google_id: googleProfile.google_id,
    name: googleProfile.name,
    is_email_verified: true // Vì Google đã xác thực
  }
});
```
- Nếu user đã tồn tại: có nghĩa là user đã dùng email này để tạo tài khoản trên app và dùng rồi. Thực hiện liên kết tài khoản:
```
if (!user.google_id) {
  // Chỉ cập nhật nếu nó chưa được liên kết
  await db.users.update({
    where: { email: user.email },
    data: { google_id: googleProfile.google_id }
  });
}
```
5. Tạo JWT cho user và response lại cho client.

## Workflow 2: User đã có tài khoản Google, sau đó Đăng ký bằng Email/Password

1. User vào trang đăng ký, nhập thông tin và gửi request tới backend.
2. Backend nhận request và kiểm tra trong db xem email có tồn tại hay chưa:
	- Nếu user không tồn tại: có nghĩa là user chưa đăng nhập bằng tài khoản google, ta chỉ cần tạo record mới:
```
const hashedPassword = await bcrypt.hash(password, 10);
const newUser = await db.users.create({
  data: {
    email: email,
    password_hash: hashedPassword,
    name: name,
    is_email_verified: false // Cần gửi email xác thực
  }
});
```
- Nếu user đã tồn tại: kiểm tra xem nó tồn tại do đăng nhập bằng google (TH1) hay do đã tạo tài khoản với emal trong app rồi (TH2) bằng cách kiểm tra có password_hash hay không. Nếu là TH2, trả về lỗi 409 (Conflict) "Email đã tồn tại". Nếu là TH1, thực hiện liên kết tài khoản:
```
const hashedPassword = await bcrypt.hash(password, 10);
await db.users.update({
  where: { email: user.email },
  data: {
    password_hash: hashedPassword,
    // Cập nhật tên nếu user nhập tên mới
    name: name || user.name
  }
});
```
3. Trả về thông báo thành công.

## Trường hợp phụ cần lưu ý: "Quên mật khẩu"

Ta cũng cần xử lý luồng "Quên mật khẩu" (Forgot Password) một cách cẩn thận.

1. User nhập `email` để reset mật khẩu.
    
2. Backend tìm user bằng `email`.
    
3. **Logic:**
    
    - Nếu `user` tồn tại VÀ `user.password_hash` **LÀ `NULL`**:
        
        - **Ý nghĩa:** User này chỉ mới đăng nhập bằng Google.
            
        - **Hành động:** Gửi email thông báo "Tài khoản của bạn được tạo qua Google. Vui lòng đăng nhập bằng Google." (Bạn không thể cho họ "reset" một mật khẩu không tồn tại).
            
    - Nếu `user` tồn tại VÀ `user.password_hash` **KHÁC `NULL`**:
        
        - **Hành động:** Gửi email chứa link reset mật khẩu như bình thường.

## Cấu trúc profile do google trả về

```json
{
  "id": "116554792041234567890",
  "displayName": "John Doe",
  "name": {
    "familyName": "Doe",
    "givenName": "John"
  },
  "emails": [
    {
      "value": "johndoe@gmail.com",
      "verified": true
    }
  ],
  "photos": [
    {
      "value": "https://lh3.googleusercontent.com/a-/AOh14GhSx..."
    }
  ],
  "provider": "google",
  "_json": {
    "sub": "116554792041234567890",
    "email": "johndoe@gmail.com",
    "email_verified": true,
    "name": "John Doe",
    "picture": "https://lh3.googleusercontent.com/a-/AOh14GhSx...",
    "given_name": "John",
    "family_name": "Doe",
    "locale": "en"
  }
}
```

---
# Authentication - Authorization
### Quy trình hoạt động của đăng ký, đăng nhập, đăng xuất

Trang web lấy api

🔹 Google Login API: https://console.cloud.google.com/

🔹 Facebook Login API: https://developers.facebook.com/

#### **Đăng ký (Register)**

- Người dùng gửi yêu cầu đăng ký với email, mật khẩu và tên người dùng.
- Hệ thống kiểm tra tính hợp lệ của dữ liệu đầu vào (email có đúng định dạng không, mật khẩu có đủ dài không).
- Kiểm tra xem email đã được sử dụng chưa.
- Nếu email chưa tồn tại, mật khẩu sẽ được mã hóa (hash) trước khi lưu vào cơ sở dữ liệu.
- Một mã OTP được tạo và gửi đến email của người dùng để xác thực tài khoản.
- Người dùng được yêu cầu nhập mã OTP để hoàn tất quá trình đăng ký.

#### **Xác thực OTP**

- Người dùng nhập mã OTP.
- Hệ thống kiểm tra xem mã OTP có hợp lệ và chưa hết hạn không.
- Nếu hợp lệ, tài khoản người dùng được kích hoạt.
- Nếu sai hoặc hết hạn, hệ thống thông báo lỗi.

#### **Đăng nhập (Login)**

- Người dùng gửi yêu cầu đăng nhập với email và mật khẩu.
- Hệ thống kiểm tra xem email có tồn tại không.
- Kiểm tra mật khẩu có khớp với mật khẩu đã lưu (bằng cách giải mã hash).
- Kiểm tra tài khoản đã được kích hoạt chưa.
- Nếu hợp lệ, hệ thống tạo một JWT (JSON Web Token) và gửi về cho người dùng (thường lưu trong cookie hoặc header).
- Người dùng có thể sử dụng token này để truy cập các API bảo mật.

#### Các phương thức đăng nhập

- **Local Strategy (email/mật khẩu)**
- **OAuth (Google, Facebook, GitHub, v.v.)**

#### **Kiểm tra trạng thái đăng nhập (/me)**

- Khi người dùng gửi yêu cầu lấy thông tin cá nhân, hệ thống kiểm tra token JWT có hợp lệ không.
- Nếu hợp lệ, hệ thống trích xuất thông tin người dùng từ token và gửi phản hồi.

#### **Đăng xuất (Logout)**

- Hệ thống xóa token khỏi cookie của người dùng.
- Sau khi đăng xuất, người dùng sẽ không thể truy cập các API yêu cầu xác thực cho đến khi đăng nhập lại.

#### Quên mật khẩu

- Hệ thống thường sử dụng email hoặc số điện thoại để gửi mã xác thực (OTP) hoặc đường dẫn đặt lại mật khẩu.
- User nhập email hoặc số điện thoại đã đăng ký. Hệ thống kiểm tra xem email có tồn tại trong cơ sở dữ liệu hay không.
- Nếu tồn tại, hệ thống sẽ tạo một mã OTP hoặc một token đặt lại mật khẩu.
- Nếu OTP hợp lệ hoặc token còn hiệu lực, người dùng nhập mật khẩu mới.
- Hệ thống mã hóa mật khẩu mới và cập nhật vào cơ sở dữ liệu.


Trong ví dụ này, chúng ta đang sử dụng thư viện `passport` để tích hợp Google và Facebook trong kiến trúc này. Quy trình như sau: Để xác thực với Google, chúng tôi chuyển hướng người dùng đến trang đăng nhập `Google OAuth2` và yêu cầu quyền truy cập hồ sơ của người dùng. Sau khi người dùng cấp quyền, Google sẽ chuyển hướng người dùng trở lại ứng dụng của chúng tôi bằng mã thông báo truy cập (accessToken).

Sau đó, chúng tôi có thể sử dụng `accessToken`để lấy `profile` của người dùng và lưu `profile` đó vào cơ sở dữ liệu. Quá trình xác thực với Facebook cũng tương tự. Tôi hy vọng ví dụ này giúp bạn hiểu cách tích hợp với các dịch vụ xác thực của bên thứ ba trong `Node.js`.

---
## Cơ chế phân quyền

### **RBAC (Role-Based Access Control)** – Phân quyền dựa trên vai trò.

- **Admin**: Có toàn quyền.
    
- **Editor**: Chỉ có thể chỉnh sửa nội dung.
    
- **User**: Chỉ có thể xem nội dung.

📌 **Mô hình RBAC hoạt động như sau**:  
✔️ Người dùng **được gán vai trò** (User, Admin, Editor).  
✔️ Mỗi vai trò có **quyền hạn** nhất định.  
✔️ Khi truy cập API, hệ thống **kiểm tra vai trò** của người dùng.

### **ABAC (Attribute-Based Access Control)** – Phân quyền dựa trên thuộc tính.

ABAC linh hoạt hơn RBAC vì nó không chỉ dựa vào vai trò mà còn kiểm tra **các thuộc tính khác của người dùng** như:

- **Quyền sở hữu dữ liệu** (chỉ tác giả được chỉnh sửa bài viết).
    
- **Thời gian, địa điểm** (chỉ cho phép truy cập trong giờ hành chính).
    
- **Loại tài khoản** (tài khoản Premium có thêm quyền).
    

📌 **Mô hình ABAC hoạt động như sau**:  
✔️ Xác thực người dùng.  
✔️ Lấy thông tin **vai trò, quyền sở hữu, điều kiện khác**.  
✔️ Kiểm tra điều kiện trước khi cho phép truy cập.

| Tiêu chí   | RBAC (Role-Based)                  | ABAC (Attribute-Based)                                       |
| ---------- | ---------------------------------- | ------------------------------------------------------------ |
| Phân quyền | Dựa trên vai trò (Admin, User,...) | Dựa trên nhiều yếu tố (Vai trò, quyền sở hữu, thời gian,...) |
| Linh hoạt  | Cố định, ít linh hoạt              | Rất linh hoạt, kiểm tra nhiều điều kiện                      |
| Dễ quản lý | Dễ triển khai                      | Phức tạp hơn                                                 |

📌 **Khi nào dùng RBAC?**  
✔️ Khi hệ thống có **ít vai trò**, dễ quản lý (Admin, User, Editor).

📌 **Khi nào dùng ABAC?**  
✔️ Khi cần kiểm tra **nhiều yếu tố khác ngoài vai trò** (quyền sở hữu, thời gian, vị trí,...).

## Áp dụng authorization

Authorization (phân quyền) là bước **xác định xem user có được phép thực hiện hành động A trên tài nguyên B hay không** sau khi đã **xác thực (Authentication)**.

| Model                                     | Giải thích                               | Áp dụng                                |
| ----------------------------------------- | ---------------------------------------- | -------------------------------------- |
| **Role-Based Access Control (RBAC)**      | Phân quyền theo vai trò (role)           | Hệ thống vừa và lớn                    |
| **Permission-Based (PBAC)**               | Chi tiết từng quyền (CRUD, Access Level) | Quản trị chi tiết                      |
| **Attribute-Based Access Control (ABAC)** | Quyền dựa theo điều kiện (policy)        | Ngân hàng, bảo hiểm, healthcare        |
| **ACL (Access Control List)**             | Mỗi resource lưu list user được phép     | App chia sẻ tài liệu kiểu Google Drive |
Thông dụng nhất: **RBAC + Permission Hybrid**.

✅ Authorization Workflow chuẩn (backend API)

```
Client → API Gateway (optional) → Authentication → Authorization → Business Logic → Response
```

✅ Triển khai Authorization chuẩn trong dự án

| Layer                    | Thực hiện                       | Ví dụ                                 |
| ------------------------ | ------------------------------- | ------------------------------------- |
| **Route Middleware**     | Check role/permission           | `authorize('admin')`                  |
| **Business Logic Layer** | Check ownership + rule nâng cao | User chỉ sửa đơn hàng của họ          |
| **Database Query**       | Filter theo quyền               | Không query dữ liệu không thuộc quyền |

---
## OAuth 2.0

**OAuth 2.0** là một **giao thức ủy quyền (authorization protocol)**. Nó cho phép ứng dụng của bạn **truy cập vào tài nguyên (data) của người dùng** trên một dịch vụ khác (ví dụ: Google, Facebook), **mà không cần lấy mật khẩu** của họ.

👉 Nói cách khác, người dùng đăng nhập Google → cấp quyền → app của bạn nhận thông tin.

| Vai trò                  | Mô tả                                                |
| ------------------------ | ---------------------------------------------------- |
| **Resource Owner**       | Người dùng (user)                                    |
| **Client**               | Ứng dụng của bạn (Node.js backend)                   |
| **Authorization Server** | Dịch vụ xác thực như Google, Facebook                |
| **Resource Server**      | API của Google, Facebook nơi chứa dữ liệu người dùng |

**Luồng hoạt động của Google OAuth với Passport**

1. Người dùng truy cập **`/google`**, được chuyển hướng đến trang đăng nhập của Google.
2. Người dùng đăng nhập thành công → Google chuyển họ về **`/google/callback`** kèm mã xác thực.
3. Passport dùng mã xác thực này để lấy **thông tin user & access token** từ Google.
4. Nếu thành công, **tạo JWT token** và trả về JSON `{ token, user }` cho client và lưu token vào **Local Storage hoặc Cookies** ở bên client.
5. Client dùng token này để xác thực trong các request tiếp theo.
6. Khi đăng xuất, vì **JWT không lưu trên server**, nên không cần xóa gì trên backend. Đăng xuất chỉ cần xóa token trên frontend!

## Quy trình hoạt động OAuth 2.0

Bước 1️⃣: User nhấn “Login with Google”

- App redirect user đến URL Google có dạng:

```
https://accounts.google.com/o/oauth2/auth?
    client_id=...
    redirect_uri=...
    response_type=code
    scope=profile email
```

Bước 2️⃣: Google hiển thị màn hình xác nhận

- Người dùng đăng nhập và cấp quyền truy cập (VD: cho phép lấy email).

Bước 3️⃣: Google redirect về server của bạn

- Google gửi về **authorization code** qua URL redirect:

```
http://localhost:3000/auth/google/callback?code=XYZ123
```

Bước 4️⃣: Backend của bạn dùng `code` để đổi lấy **access_token**

- Gửi POST đến Google:

```
POST https://oauth2.googleapis.com/token
```

- với body gồm:
    
    - `code`
        
    - `client_id`
        
    - `client_secret`
        
    - `redirect_uri`
        
    - `grant_type=authorization_code`

**Google trả về:**

```
{
  "access_token": "ya29.a0AfH6SM...",
  "expires_in": 3599,
  "scope": "email profile",
  "token_type": "Bearer",
  "id_token": "JWT..."
}
```

Bước 5️⃣: Bạn dùng `access_token` để gọi API của Google

- Gọi:

```
GET https://www.googleapis.com/oauth2/v2/userinfo
```

- Với header

```
Authorization: Bearer <access_token>
```

## Khi nào dùng OAuth 2.0?

- Khi bạn muốn người dùng **đăng nhập bằng tài khoản bên ngoài** (Google, Facebook, GitHub,…)
    
- Khi app của bạn cần **truy cập dữ liệu từ các API của bên thứ ba**
    
- Khi muốn có cơ chế đăng nhập hiện đại và bảo mật hơn
	
- Khi đăng ký local: lưu `email`, `password`, đặt `provider = 'local'`.
    
- Khi đăng nhập bằng Google:
    
    - Nếu email **đã có**, thì thêm `googleId`, cập nhật `provider = 'google'` (nếu muốn).
        
    - Nếu email **chưa có**, tạo tài khoản mới với `googleId`, không cần `password`.


---
##  Cơ chế mã hóa phổ biến

1.     **Bcrypt** – Phổ biến cho việc băm mật khẩu (bcryptjs hỗ trợ async tốt hơn bcrypt).

2.     **PBKDF2** – Một thuật toán khác để mã hóa mật khẩu, an toàn nhưng chậm hơn.

3.     **Argon2** – Được đánh giá là an toàn hơn Bcrypt, nhưng ít được dùng do hiệu năng.

4. **Hashing (Băm)** – Chuyển đổi mật khẩu thành chuỗi không thể đảo ngược bằng bcrypt.
---
## Local storage

### Tổng quan

**Local Storage** là một tính năng của **trình duyệt web** cho phép **lưu trữ dữ liệu** dạng `key-value` trên máy người dùng mà **không bị mất khi đóng trình duyệt**.

**Đặc điểm chính:**

- **Lưu trữ dữ liệu trên trình duyệt** (không phải server).
- **Không bị mất** khi refresh trang hoặc đóng trình duyệt.
- **Dung lượng tối đa ~5MB**.
- **Chỉ có thể lưu chuỗi (`string`)**, nếu lưu object phải chuyển thành JSON.
- **Chỉ truy cập được trên cùng domain (same-origin policy)**
- **Không** gửi lên server mỗi lần request (khác cookie).
- **Nếu lưu token, nên dùng Local Storage hoặc Cookies HttpOnly (an toàn hơn).**
- **Local Storage không tự xóa** dữ liệu theo thời gian.
- Nếu bạn muốn dữ liệu tự hết hạn, bạn **phải tự lập trình** logic xóa thủ công.

### Thành phần

Local Storage là một object có sẵn thông qua `window.localStorage`, bao gồm các phương thức chính:

| Phương thức           | Mô tả                  |
| --------------------- | ---------------------- |
| `setItem(key, value)` | Lưu dữ liệu            |
| `getItem(key)`        | Lấy dữ liệu            |
| `removeItem(key)`     | Xóa dữ liệu theo key   |
| `clear()`             | Xóa toàn bộ dữ liệu    |
| `key(index)`          | Lấy tên key theo index |
| `length`              | Số lượng item hiện có  |

🔹 **Lưu ý**: `value` luôn là kiểu chuỗi (`string`), nếu muốn lưu object thì phải dùng `JSON.stringify()` và `JSON.parse()`.

### Local Storage dùng khi nào?

**👉 Phù hợp:**

- Lưu **theme** (Light/Dark).
    
- Lưu **trạng thái đăng nhập (token)** (chỉ khi không quan trọng về bảo mật cao).
    
- Lưu **giỏ hàng** trong website bán hàng.
    
- Lưu **dữ liệu tạm thời** khi người dùng nhập form.
    
- Lưu **ngôn ngữ đã chọn**, layout tùy biến,...


**👉 Không nên dùng:**

- Dữ liệu **nhạy cảm** (mật khẩu, thông tin cá nhân).
    
- Khi cần **đồng bộ giữa nhiều tab hoặc user**.
    
- Khi cần **bảo mật cao** (dữ liệu có thể bị xem/chỉnh sửa từ DevTools).
    
- Khi dữ liệu cần có **thời gian sống (expiry)** => dùng sessionStorage hoặc cookies phù hợp hơn.

So sánh Local Storage, Session Storage và Cookies

| Tính năng              | Local Storage | Session Storage  | Cookies          |
| ---------------------- | ------------- | ---------------- | ---------------- |
| **Dung lượng**         | ~5MB          | ~5MB             | ~4KB             |
| **Thời gian lưu**      | Vĩnh viễn     | Khi đóng tab mất | Tuỳ thuộc server |
| **Có gửi lên server?** | ❌ Không       | ❌ Không          | ✅ Có gửi         |
| **Dữ liệu lưu**        | Chỉ string    | Chỉ string       | string, object   |


| Đặc điểm           | Local Storage                     | Session Storage      | Cookie                |
| ------------------ | --------------------------------- | -------------------- | --------------------- |
| Lưu lâu dài        | ✔                                 | ✖ (xóa khi đóng tab) | ✔ (có thể đặt expiry) |
| Dung lượng         | ~5MB                              | ~5MB                 | ~4KB                  |
| Truy cập từ server | ✖                                 | ✖                    | ✔                     |
| Gửi theo request   | ✖                                 | ✖                    | ✔                     |
| Bảo mật            | Trung bình (Dễ bị đọc nếu bị XSS) | Trung bình           | Kém nếu không mã hóa  |

| Tiêu chí              | Cookie                      | Local Storage | Session Storage |
| --------------------- | --------------------------- | ------------- | --------------- |
| Gửi theo mỗi request? | ✔                           | ✖             | ✖               |
| Truy cập từ JS?       | ✔ (trừ khi `HttpOnly`)      | ✔             | ✔               |
| Dung lượng            | ~4KB                        | ~5–10MB       | ~5MB            |
| Tồn tại bao lâu?      | Tùy cấu hình                | Vĩnh viễn     | Khi đóng tab    |
| Hỗ trợ server-side?   | ✔                           | ✖             | ✖               |
| Bảo mật cao hơn?      | ✔ (với `HttpOnly + Secure`) | ✖             | ✖               |

| Tiêu chí                       | Session Storage  | Local Storage             | Cookie                    | Backend Session                                  |
| ------------------------------ | ---------------- | ------------------------- | ------------------------- | ------------------------------------------------ |
| Lưu ở đâu?                     | Trình duyệt      | Trình duyệt               | Trình duyệt               | Server                                           |
| Thời gian sống                 | Tới khi đóng tab | Vĩnh viễn (nếu không xóa) | Tùy `expires`             | Tùy backend (và cookie)                          |
| Dung lượng                     | ~5-10MB          | ~5-10MB                   | ~4KB                      | Tùy server                                       |
| Có gửi với HTTP request không? | ❌                | ❌                         | ✅                         | Không (nhưng có thể dùng cookie chứa session ID) |
| Có chia sẻ giữa tab không?     | ❌                | ✅                         | ✅                         | ✅                                                |
| Bảo mật?                       | ❌                | ❌                         | Có thể (HttpOnly, Secure) | ✅                                                |
| Truy cập bằng JS?              | ✅                | ✅                         | ✅ (trừ khi có HttpOnly)   | ❌ (dữ liệu trên server)                          |

---
## Cookies

### Tổng quan 

- Cookie là **tệp nhỏ (small text file) do server gửi về và được lưu trữ trong trình duyệt**.
    
- Khi trình duyệt gửi request tiếp theo, cookie sẽ được **gửi ngược lại kèm theo mỗi request** đến cùng domain.

Nó được gửi kèm **mỗi lần client gửi request đến server** — điều này khiến nó khác biệt hoàn toàn so với `localStorage` hay `sessionStorage`.

Cookie là những tập tin một trang web gửi đến máy người dùng và được lưu lại thông qua trình duyệt khi người dùng truy cập trang web đó. Cookie được dùng với mục đích phổ biến là để lưu trữ phiên đăng nhập nhằm phục vụ cho mục đích xác thực với website, duy trì trạng thái đăng nhập.

- **Trình duyệt sẽ tự động xóa** cookie **khi đến thời điểm hết hạn**.
    
- Bạn không cần can thiệp gì thêm.

---

**Cookie** là một đoạn dữ liệu nhỏ được lưu **trực tiếp trên trình duyệt của người dùng**, do **server gửi về thông qua HTTP Header**.

- Mỗi khi user gửi request lên server, cookie sẽ được gửi kèm theo.
    
- Cookie giúp **ghi nhớ thông tin trạng thái giữa các request** của client (vốn là stateless theo HTTP).

---
### Thành phần 

| Trường              | Ý nghĩa                                                       |
| ------------------- | ------------------------------------------------------------- |
| **Name**            | Tên của cookie                                                |
| **Value**           | Giá trị được lưu                                              |
| **Domain**          | Thuộc domain nào                                              |
| **Path**            | Áp dụng cho URL nào                                           |
| **Expires/Max-Age** | Thời gian sống của cookie                                     |
| **Size**            | Dung lượng                                                    |
| **HttpOnly**        | Không thể truy cập qua JavaScript nếu bật                     |
| **Secure**          | Chỉ truyền qua HTTPS                                          |
| **SameSite**        | Quy định cách cookie được gửi kèm theo các request cross-site |

| Thành phần    | Ý nghĩa                                                 |
| ------------- | ------------------------------------------------------- |
| **key=value** | Dữ liệu chính                                           |
| **Expires**   | Hết hạn (tính bằng GMT). Nếu không có => session cookie |
| **Path**      | URL áp dụng                                             |
| **Domain**    | Domain áp dụng                                          |
| **Secure**    | Chỉ gửi qua HTTPS                                       |
| **HttpOnly**  | Không thể truy cập bằng JS                              |
| **SameSite**  | Ngăn CSRF (None / Lax / Strict)                         |


| Thuộc tính               | Ý nghĩa                                                                  | Giá trị hợp lệ                                              | Dùng để làm gì                                                                                      | Mức độ quan tâm                                    |
| ------------------------ | ------------------------------------------------------------------------ | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Name**                 | Tên của cookie                                                           | Bất kỳ chuỗi không chứa ký tự đặc biệt (`=`, `;`, space...) | Định danh cho cookie (ví dụ: `session_id`, `theme`)                                                 | 🔴 **Quan trọng**                                  |
| **Value**                | Giá trị lưu                                                              | Chuỗi ký tự (cần encode nếu có ký tự đặc biệt)              | Dữ liệu bạn lưu trữ: token, ID, trạng thái, v.v.                                                    | 🔴 **Quan trọng**                                  |
| **Domain**               | Cookie áp dụng cho domain nào                                            | `.example.com`, `sub.example.com`                           | Xác định phạm vi mà cookie được gửi kèm                                                             | 🟠 **Nên quan tâm** nếu dùng subdomain             |
| **Path**                 | Cookie áp dụng cho đường dẫn nào                                         | `/`, `/admin`, `/user`...                                   | Giới hạn cookie chỉ gửi với URL có path tương ứng                                                   | 🟡 **Ít quan tâm** nếu không phân quyền theo path  |
| **Expires / Max-Age**    | Thời gian sống                                                           | - `Expires`: Date GMT - `Max-Age`: số giây                  | Kiểm soát khi nào cookie hết hạn (session hay persistent)                                           | 🔴 **Quan trọng**                                  |
| **Size**                 | Kích thước (tự động tính)                                                | Tính theo bytes                                             | Giới hạn dung lượng cookie (max ~4KB)                                                               | 🟢 **Ít quan tâm**, trừ khi bị lỗi                 |
| **HttpOnly**             | Không cho JS truy cập cookie                                             | `true` hoặc bỏ qua                                          | Chống XSS bằng cách ngăn JS đọc cookie, **bắt buộc bật** nếu chứa session, token                    | 🔴 **Cực kỳ quan trọng** với cookie nhạy cảm       |
| **Secure**               | Chỉ gửi cookie qua HTTPS                                                 | `true` hoặc bỏ qua                                          | Bảo mật, tránh bị rò rỉ qua HTTP, **bắt buộc bật** nếu site dùng HTTPS                              | 🔴 **Quan trọng nếu dùng HTTPS**                   |
| **SameSite**             | Điều khiển khi nào cookie được gửi trong cross-site request              | `Strict`, `Lax`, `None`                                     | Chống CSRF, điều chỉnh behavior theo loại request, nên đặt là `Lax` hoặc `Strict` để chống **CSRF** | 🔴 **Rất quan trọng**                              |
| **Partition Key (Site)** | Cách trình duyệt cô lập cookie theo site (đặc biệt trong chế độ privacy) | URL gốc như `https://example.com`                           | Ngăn cookie chia sẻ giữa các site trong chế độ lưu trữ phân vùng                                    | 🟢 **Ít quan tâm**, trừ khi làm extension / iframe |
| **Cross-Site**           | Có được gửi từ site khác không                                           | `true` nếu dùng với `SameSite=None`                         | Thường thấy khi tích hợp dịch vụ bên thứ 3 (analytics, auth...)                                     | 🟠 **Nên hiểu**, nhưng ít chỉnh trực tiếp          |
| **Priority**             | Độ ưu tiên khi cookie bị xóa                                             | `Low`, `Medium`, `High`                                     | Trình duyệt ưu tiên giữ lại cookie `High` nếu đầy bộ nhớ                                            | 🟢 **Không cần quan tâm** trong 99% dự án          |

```js
res.cookie("token", "abc123", {
  httpOnly: true,
  secure: true,
  sameSite: "Strict",
  maxAge: 3600000 // 1 giờ
});
```

---
### Phân loại

Về **phạm vi và nguồn gốc**, cookie được chia thành:

|Loại cookie|Mô tả ngắn gọn|Ai tạo?|Khi nào xuất hiện?|
|---|---|---|---|
|**First-party cookie**|Cookie gốc, được tạo từ **chính website bạn đang truy cập**|Website chính (ví dụ: `example.com`)|Khi server hoặc JS trên trang chính set cookie|
|**Third-party cookie**|Cookie được tạo từ **domain khác với trang bạn đang truy cập**|Dịch vụ bên ngoài như quảng cáo, tracking, iframe,...|Khi có nhúng tài nguyên từ domain khác|

**🧠 Hiểu rõ hơn về Third-party cookies**

🔸 Ví dụ:

- Bạn truy cập `news.com`.
    
- Trang này có nhúng quảng cáo từ `ads.google.com`.
    
- Trình duyệt tải iframe/script từ `ads.google.com` → Google có thể set cookie tại `ads.google.com`.


Cookie đó gọi là **third-party cookie**, dù bạn đang ở `news.com`.

🔐 Dùng để làm gì?

- **Tracking người dùng** xuyên suốt nhiều website (ví dụ: theo dõi sở thích để quảng cáo).
    
- **Cross-site login** (đăng nhập trên site A nhưng được nhận diện cả trên site B).
    
- Phân tích hành vi người dùng (analytics).

❌ Rủi ro:

- Dễ bị **lạm dụng để theo dõi cá nhân**.
    
- Gây lo ngại về quyền riêng tư, vì không phải ai cũng biết cookie đang bị gửi đi đâu.
    
- Là lý do các trình duyệt hiện đại như **Safari, Firefox, và gần đây là Chrome** đang **chặn hoặc giới hạn third-party cookie**.


Ngoài nguồn gốc, cookie còn có thể phân loại theo:

|Loại cookie|Mô tả|Ví dụ sử dụng|
|---|---|---|
|**Session Cookie**|Tự động xóa khi đóng tab/trình duyệt|Giữ đăng nhập tạm thời|
|**Persistent Cookie**|Có `expires` hoặc `max-age`, tồn tại lâu dài|Ghi nhớ login, "Remember Me"|
|**Secure Cookie**|Chỉ gửi qua kết nối HTTPS|Token bảo mật|
|**HttpOnly Cookie**|Không thể truy cập bằng JavaScript|Tránh XSS|
|**SameSite Cookie**|Chặn cookie từ request cross-site|Chống CSRF|


| Loại                       | Theo gì?            | Có thể truy cập từ JS?    | Gửi lên server?    | Dễ bị chặn?                                 |
| -------------------------- | ------------------- | ------------------------- | ------------------ | ------------------------------------------- |
| First-party                | Domain gốc          | ✔ nếu không có `HttpOnly` | ✔                  | Không                                       |
| Third-party                | Domain khác         | ✔ nếu không có `HttpOnly` | ✔                  | ✔ (thường bị chặn bởi trình duyệt hiện đại) |
| Session                    | Không có `expires`  | ✔                         | ✔                  | Không                                       |
| Persistent                 | Có `expires`        | ✔                         | ✔                  | Không                                       |
| Secure                     | Bắt buộc HTTPS      | ✔ nếu không có `HttpOnly` | ✔ (qua HTTPS)      | Không                                       |
| HttpOnly                   | Không cho JS        | ✖                         | ✔                  | Không                                       |
| SameSite (Strict/Lax/None) | Cross-site behavior | ✔                         | Có thể bị giới hạn | Không nếu cấu hình đúng                     |

- Tránh dùng third-party cookie nếu có thể, **trình duyệt ngày càng chặn mạnh tay**.
    
- Nếu cần login giữa nhiều domain → cần dùng **cookie với `SameSite=None; Secure`** hoặc dùng token lưu trong `localStorage`.
    
- Luôn ưu tiên cookie **`HttpOnly`, `Secure`, `SameSite`** khi dùng cho bảo mật (đăng nhập, xác thực,...).

---
### ⚙️ Cách hoạt động:

1. User gửi request đầu tiên.
    
2. Server phản hồi kèm theo Set-Cookie trong header.
    
3. Trình duyệt lưu cookie.
    
4. Ở các request sau, trình duyệt tự động đính kèm cookie trong HTTP header.

---

### 🎯 Cookie thường dùng để:

- Lưu ID phiên đăng nhập (session ID)
    
- Ghi nhớ người dùng (Remember Me)
    
- Lưu trạng thái giỏ hàng, theme, v.v.
---
Cookie:

✅ **Ưu điểm**:

- Đơn giản, không cần lưu trên server.
    
- Hữu ích cho lưu cài đặt người dùng, "remember me", Google Analytics,...
    

❌ **Nhược điểm**:

- Dễ bị chỉnh sửa, cần mã hóa.
    
- Giới hạn dung lượng nhỏ (~4KB).
    
- Có thể bị chặn bởi trình duyệt hoặc user.

---
### **Khi nào nên dùng cookies?**

👉 Phù hợp khi:

- Cần lưu thông tin **gửi lên server mỗi request** (ví dụ: JWT, session id).
    
- Lưu thông tin nhỏ gọn: **ngôn ngữ, tracking ID,...**
    
- Làm **chức năng "Remember Me"** (với `HttpOnly` và `Secure`).
    
- Dùng trong **xác thực**, khi kết hợp với backend như PHP, Node.js.

**👉 Không phù hợp khi:**

- Lưu dữ liệu lớn (cookie bị giới hạn ~4KB).
    
- Cần lưu **dữ liệu không gửi lên server** (dùng `localStorage` sẽ tốt hơn).
    
- Lưu dữ liệu nhạy cảm mà không dùng `HttpOnly + Secure` (dễ bị XSS).

---
## Session storage

### Tổng quan

**Session Storage** là một trong các API lưu trữ dữ liệu trên trình duyệt (giống như Local Storage), thuộc về **Web Storage API**, dùng để **lưu trữ tạm thời các dữ liệu dạng key–value**.

- Được truy cập qua: `window.sessionStorage`
    
- Dữ liệu **chỉ tồn tại trong 1 tab (hoặc cửa sổ) của trình duyệt**
    
- Khi tab đóng → dữ liệu mất hoàn toàn

---
### Thành phần

Session Storage không có nhiều thuộc tính phức tạp như Cookie, mà chỉ gồm:

|Thành phần|Ý nghĩa|Ví dụ|
|---|---|---|
|`Key`|Tên định danh cho dữ liệu|`"theme"`|
|`Value`|Giá trị tương ứng (chỉ lưu dạng **chuỗi**)|`"dark"`|

⚠️ Dữ liệu **không được mã hóa**, **không bảo mật**, chỉ phù hợp cho dữ liệu không nhạy cảm.

---
### Cách hoạt động

- **Khi người dùng mở một tab mới** → một vùng Session Storage mới được tạo.
    
- Session Storage chỉ tồn tại **trong cùng một tab hoặc cửa sổ**. Đóng tab là mất.
    
- Dữ liệu này **không được gửi lên server trong HTTP request** (khác cookie).

```js
// Lưu dữ liệu
sessionStorage.setItem("theme", "dark");

// Lấy dữ liệu
let theme = sessionStorage.getItem("theme");

// Xóa một mục
sessionStorage.removeItem("theme");

// Xóa toàn bộ
sessionStorage.clear();
```

---
### Khi nào nên dùng?

| Dùng khi...                                       | Vì sao                                                            |
| ------------------------------------------------- | ----------------------------------------------------------------- |
| Cần giữ dữ liệu **tạm thời trong 1 tab**          | Dữ liệu sẽ mất khi user đóng tab (ví dụ: form nhập liệu chưa gửi) |
| Không muốn dữ liệu chia sẻ giữa các tab           | Mỗi tab có vùng lưu trữ riêng                                     |
| Dữ liệu không nhạy cảm                            | Vì JS truy cập được, không bảo mật                                |
| Không cần lưu trữ lâu dài (khác với localStorage) | Giống biến tạm trong session                                      |

🔸 **Ví dụ thực tế:**

- Lưu dữ liệu tạm của form khi người dùng chưa gửi.
    
- Ghi nhận bước hiện tại trong quy trình đa bước.
    
- Giao diện hiển thị (filter, theme...) khi đang ở trong 1 tab.

---
## Mô hình xác thực

Ngoài JWT và session truyền thống, còn có các mô hình xác thực khác:

|Cách xác thực|Mô tả|
|---|---|
|✅ JWT|Token tự xác thực, không cần lưu trên server|
|✅ Session ID|Lưu session phía server, client chỉ giữ ID|
|✅ OAuth 2.0|Chuẩn xác thực phân quyền qua các provider (Google, Facebook...)|
|✅ API Key|Token đơn giản cho máy-máy, không xác thực người dùng|
|✅ Mutual TLS|Sử dụng chứng chỉ để xác minh client|

👉 Về cơ bản, xác thực hiện đại đều dựa trên một trong hai mô hình:

- **Stateful** (Session ID → server lưu trạng thái)
    
- **Stateless** (JWT → client giữ thông tin)

---
### Session ID - server

| Cách lưu                                 | Lưu ở đâu?            | Có an toàn không?                  | Khi nào dùng?                         |
| ---------------------------------------- | --------------------- | ---------------------------------- | ------------------------------------- |
| `sessionStorage`                         | Trình duyệt (tab)     | ❌ Không an toàn (dễ bị XSS)        | Tạm thời cho UI nhỏ                   |
| `localStorage`                           | Trình duyệt (bền hơn) | ❌ Không an toàn (dễ bị tấn công)   | Không nên dùng cho thông tin nhạy cảm |
| **Session Server** (vd: Express-session) | **Trên server**       | ✅ An toàn hơn, chỉ server đọc được | ✅ Dùng cho OTP, đăng ký               |
| **Database tạm thời**                    | **Server**            | ✅✅ Rất an toàn & bền               | ✅ Dự án lớn, kiểm soát rõ ràng        |

|Session Storage (frontend)|Session (backend)|
|---|---|
|Lưu trên trình duyệt|Lưu trên server|
|Không liên quan đến xác thực|Thường dùng cho xác thực, theo dõi đăng nhập|
|Không gửi lên server|Gửi thông qua session ID hoặc cookie|
|Không chia sẻ giữa tab|Có thể chia sẻ giữa tab và máy|
|Do client kiểm soát|Do server kiểm soát|

➡️ Vậy nên, nếu bạn từng nghe “session login” thì nó thường là **session backend** – dùng cookie để lưu `session_id`, còn nội dung thật sự thì nằm trong RAM hoặc database trên server.

### 🔐 Tại sao KHÔNG dùng `localStorage`/`sessionStorage` cho OTP, mật khẩu?

- Dữ liệu đó có thể **bị đọc bởi script độc hại** nếu web dính XSS.
    
- Dễ bị **manipulate (sửa đổi)** nếu ai đó muốn fake đăng ký.
    
- Không kiểm soát được thời gian hết hạn hoặc xử lý khi người dùng không hoàn tất quá trình.

Trong khoa học máy tính và mạng nói riêng, một phiên là một liên kết hai chiều được phân định bằng thời gian

- **Session** là dữ liệu lưu **trên server**, liên kết với người dùng qua **một session ID** (lưu trong cookie trên trình duyệt, với tên mặc định là `connect.sid`.).
    
- Khi người dùng đăng nhập, server tạo 1 object session (dạng: `{user_id: 123}`) lưu tạm trên RAM, Redis, hoặc DB.

---
### Session store

**Session Store** là nơi **lưu trữ dữ liệu phiên (session)** trên **server**. Nó giúp bạn **ghi nhớ thông tin người dùng** giữa các request HTTP – thứ mà HTTP mặc định không có (vì HTTP là giao thức "stateless").

Các loại **Session Store** phổ biến:

| Store                    | Mô tả                                                             | Khi nào nên dùng                                 |
| ------------------------ | ----------------------------------------------------------------- | ------------------------------------------------ |
| ❌ MemoryStore (mặc định) | Lưu tạm trong RAM của server hiện tại. Không dùng cho production. | Chỉ dùng cho test/local dev                      |
| ✅ **MongoDB**            | Dùng với `connect-mongo`. Lưu session trong database MongoDB.     | Khi app của bạn đã dùng MongoDB.                 |
| ✅ **Redis**              | Dùng với `connect-redis`. Siêu nhanh, nhẹ, có TTL tự động.        | App cần hiệu năng cao hoặc load balancing.       |
| ✅ **Database khác**      | PostgreSQL, MySQL, ... qua các connector tương ứng.               | Khi bạn đã có hệ thống DB khác cần đồng bộ.      |
| ✅ **Custom**             | Tự viết store hoặc dùng Cloud store (Firebase, DynamoDB,...)      | Khi có yêu cầu đặc biệt về bảo mật, chi phí, ... |

Tại sao cần session store?

- 🧠 Vì cookie chỉ có thể lưu **ít dữ liệu (~4KB)**.
    
- 🔐 Session data thường có thông tin nhạy cảm → cần lưu **ở server để bảo mật**.
    
- ⚙️ Khi bạn deploy app ở nhiều server (load balancer), thì **session phải chia sẻ giữa các server** → cần store chung (Redis, MongoDB, ...).

---
### 🧩 Mối liên hệ Cookie & Session:

1. Cookie lưu `session_id`
    
2. Server dùng `session_id` để lấy dữ liệu session thật

👉 Cookie = key, Session = value (trên server)

👉 **Cookie là nơi lưu `Session ID`**, còn **Session là nơi lưu dữ liệu người dùng tương ứng với `Session ID` đó ở phía server.**

|Bước|Diễn giải|
|---|---|
|1️⃣|User gửi request lần đầu → Server tạo **Session mới** và gán 1 **Session ID ngẫu nhiên**.|
|2️⃣|Server lưu thông tin người dùng (userId, role, ...) vào **Session Store** gắn với Session ID đó.|
|3️⃣|Server gửi Session ID về client và yêu cầu trình duyệt lưu vào **cookie**.|
|4️⃣|Trình duyệt tự động **lưu cookie chứa Session ID**.|
|5️⃣|Các request sau, trình duyệt sẽ **tự gửi cookie (chứa session ID)** đi kèm.|
|6️⃣|Server đọc session ID từ cookie → Tìm thông tin người dùng từ Session Store.|

---
**Session** là thông tin trạng thái được lưu **trên server**, gắn với một ID duy nhất (session ID). Session ID này được lưu trong **cookie** hoặc đôi khi trong URL (ít dùng hơn).

- Server tạo ra session ID -> lưu vào bộ nhớ server (RAM, Redis, DB,...).
    
- Client giữ session ID để server nhận diện user.
    

### ⚙️ Cách hoạt động:

1. User truy cập lần đầu -> server tạo session và trả về session ID.
    
2. Trình duyệt lưu session ID dưới dạng cookie (vd: `connect.sid` trong Express).
    
3. Các lần sau, trình duyệt gửi cookie chứa session ID -> server tìm lại session tương ứng.

---
Session:

✅ **Ưu điểm**:

- Bảo mật hơn, thông tin nhạy cảm không ở client.
    
- Lưu được cấu trúc phức tạp hơn.
    

❌ **Nhược điểm**:

- Tốn tài nguyên server (RAM, DB).
    
- Session bị xóa khi server reset (trừ khi dùng Redis, DB...).
---
## So sánh Cookie, Session, Token và khi nào dùng 

| Tiêu chí                    | Cookie                 | Session                        | Token (JWT)                       |
| --------------------------- | ---------------------- | ------------------------------ | --------------------------------- |
| **Lưu ở đâu**               | Trình duyệt            | Server                         | Client                            |
| **Dữ liệu bên trong**       | Thường là `session_id` | Object (trên server)           | Dữ liệu + chữ ký                  |
| **Bảo mật**                 | Có thể bị đánh cắp     | Tốt hơn nếu lưu server         | Phải ký số (JWT)                  |
| **Tự động gửi mỗi request** | ✅ Có                   | ✅ Có (qua cookie)              | ❌ Phải gắn vào header             |
| **Quy mô lớn (scale)**      | OK                     | Không tốt nếu không dùng Redis | ✅ Rất tốt                         |
| **Cần xóa thủ công không?** | Có thể hết hạn         | Phải clear hoặc hết hạn        | Hết hạn tự động                   |
| **Dễ cấu hình**             | ✅ Dễ                   | ✅ Dễ                           | ❌ Phức tạp hơn (phải ký, giải mã) |

| Tiêu chí                 | Cookie                          | Session                        |
| ------------------------ | ------------------------------- | ------------------------------ |
| Nơi lưu trữ              | Trình duyệt của client          | Server                         |
| Bảo mật                  | Kém hơn (dễ bị sửa bởi client)  | Tốt hơn                        |
| Dung lượng               | Giới hạn ~4KB                   | Lớn hơn tùy theo server        |
| Thời gian sống           | Có thể lâu dài (nếu set expiry) | Thường ngắn (sau khi đóng tab) |
| Hiệu suất                | Tốt hơn (ít gánh nặng server)   | Nặng hơn nếu nhiều session     |
| Có thể lưu file/phức tạp | ❌                               | ✅ Có thể lưu object, file,...  |
| Truy cập được bằng JS    | ✅                               | ❌                              |


| Use Case                                          | Công nghệ phù hợp  |
| ------------------------------------------------- | ------------------ |
| Web app truyền thống (Express, PHP, Django, etc.) | Session + Cookie   |
| SPA (React/Vue) + API backend (Node/Go/etc.)      | JWT Token          |
| Cần scale, lưu phiên ở Redis                      | Session + Redis    |
| Mobile App                                        | JWT hoặc OAuth2    |
| Dự án nhỏ, đơn giản                               | Session là đủ dùng |

|Bạn muốn...|Nên dùng|
|---|---|
|Làm web truyền thống, nhỏ gọn|Session|
|Làm SPA + API, không state|JWT|
|Cần bảo mật cao|Cookie + HttpOnly + Session|
|Cần scale server|JWT hoặc Session lưu ở Redis|


| Tình huống                                | Nên dùng gì?                                       | Lý do                               |
| ----------------------------------------- | -------------------------------------------------- | ----------------------------------- |
| Lưu trạng thái đăng nhập                  | ✅ Session                                          | Bảo mật, thông tin nhạy cảm         |
| Lưu tùy chỉnh theme, ngôn ngữ,...         | ✅ Cookie                                           | Không nhạy cảm, load nhanh          |
| Lưu giỏ hàng (shopping cart)              | ✅ Session (hoặc LocalStorage)                      | Có thể phức tạp, cần bảo mật        |
| Tính năng “ghi nhớ tôi” sau khi đăng nhập | 👉 Kết hợp Session + Cookie (để lưu token lâu dài) |                                     |
| Ứng dụng SPA dùng JWT để xác thực         | ❌ Session, ✅ Token                                 | Token-based auth, không cần session |

| Công nghệ                         | Mô tả / Công dụng                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------ |
| **JWT (JSON Web Token)**          | Dạng token lưu ở cookie hoặc localStorage. Client-side session. Phổ biến cho SPA/API |
| **LocalStorage / SessionStorage** | Lưu trữ trên trình duyệt (chỉ trên client), không gửi kèm mỗi request                |
| **Redis / Memcached**             | Lưu session phía server để scale tốt hơn                                             |
| **OAuth / OpenID Connect**        | Hệ thống xác thực nâng cao, dùng trong SSO                                           |

| Mô hình              | Gợi ý dùng gì                                 |
| -------------------- | --------------------------------------------- |
| Backend truyền thống | Session                                       |
| API backend          | JWT hoặc Cookie-based token                   |
| SPA (React, Vue...)  | JWT (trong cookie HTTPOnly hoặc localStorage) |
| Ứng dụng cần scale   | Session lưu trong Redis                       |

| Đặc điểm   | Cookie                   | Session                                   |
| ---------- | ------------------------ | ----------------------------------------- |
| Lưu ở đâu? | Client (trình duyệt)     | Server (RAM, Redis, MongoDB, ...)         |
| Lưu gì?    | Chỉ chứa `session ID`    | Lưu toàn bộ thông tin phiên (user, quyền) |
| Bảo mật    | Kém hơn (dễ bị đánh cắp) | An toàn hơn (data nằm trên server)        |
| Dung lượng | ~4KB                     | Không giới hạn (tùy cấu hình store)       |

---
## JWT

### Định nghĩa

**JWT (JSON Web Token)** là một chuẩn **mã hóa thông tin dưới dạng JSON** để **xác thực người dùng và trao đổi thông tin an toàn** giữa client & server.

> 🔐 JWT thường dùng để xác thực người dùng **không trạng thái (stateless)** – không lưu session trên server.

---
### Cách hoạt động

🧩 Quy trình:

1. **Client gửi thông tin đăng nhập** (username/password) đến server.
    
2. Server kiểm tra và nếu hợp lệ → **tạo JWT**, ký bằng **secret** hoặc **private key**.
    
3. Server gửi JWT về client → **(thường ở `localStorage`, `sessionStorage`, hoặc `cookie`)**.
    
4. Các request sau → **gửi JWT kèm (thường qua header)**.

```js
// Authorization: Bearer <token>
const token = localStorage.getItem("access_token");

fetch("https://api.example.com/protected", {
  method: "GET",
  headers: {
    "Authorization": `Bearer ${token}`,
    "Content-Type": "application/json"
  }
});
```

🔸 `Authorization: Bearer <token>` là tiêu chuẩn phổ biến để truyền JWT. Nhưng bạn **có thể đổi tên header** tùy ý, ví dụ `x-access-token`, miễn là server đồng bộ theo.

5. Server dùng secret key để **giải mã, xác minh** → kiểm tra chữ ký + thời gian sống (`exp`) --> nếu hợp lệ thì cho truy cập.


| Cách lưu          | Ưu điểm              | Nhược điểm                               |
| ----------------- | -------------------- | ---------------------------------------- |
| `localStorage`    | Dễ dùng              | Dễ bị XSS đánh cắp                       |
| `sessionStorage`  | Tự mất khi đóng tab  | Dễ bị XSS                                |
| `HttpOnly cookie` | Không bị JS truy cập | Có thể bị CSRF nếu không dùng `SameSite` |

| Cách lưu                             | Ưu điểm                                         | Nhược điểm         |
| ------------------------------------ | ----------------------------------------------- | ------------------ |
| 🍪 **Cookie (HttpOnly)**             | Bảo mật tốt hơn (chống XSS), tự gửi mỗi request | Cần xử lý CSRF     |
| 💾 **LocalStorage / SessionStorage** | Dễ dùng, dễ thao tác                            | Dễ bị XSS tấn công |

💡 Best practice: **lưu trong HttpOnly cookie** nếu dùng cho đăng nhập.

✅ **Khuyến nghị an toàn nhất:**

> Lưu JWT trong **HttpOnly cookie + SameSite=Strict/Lax**, tránh XSS + CSRF.

---
### Cấu trúc

JWT gồm **3 phần** nối với nhau bằng dấu `.`:

```css
HEADER.PAYLOAD.SIGNATURE
```

ví dụ:

```css
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJ1c2VySWQiOiIxMjMiLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE2NzI1NTc5NDIsImV4cCI6MTY3MjY0NDM0Mn0
.G4H6Z-n4TZiT8ZQckK2XePvFQ6_BF9UDB7R9sN55CVE
```

**Header (base64)**: Thông tin về thuật toán ký và kiểu token

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload** (base64): Thông tin (claims) bạn muốn lưu: tên người dùng, vai trò, thời gian hết hạn,...

⚠️ **Payload KHÔNG được mã hóa**, ai cũng đọc được nếu có token → **đừng để thông tin nhạy cảm** ở đây.

```json
{
  "userId": "123",
  "role": "admin",
  "iat": 1672557942, // thời gian phát hành
  "exp": 1672644342  // thời gian hết hạn
}
```

**Signature**: Dùng để xác minh token chưa bị chỉnh sửa, Được tạo bằng cách ký phần header + payload với secret key:
Mục đích: đảm bảo **token không bị giả mạo**.

```js
HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
```

---
### JWT liên quan đến gì?

- **Auth Middleware**: xác minh token ở mỗi request.
    
- **Cookie / localStorage**: nơi lưu token.
    
- **CSRF / XSS**: cần xử lý khi lưu token.
    
- **Refresh Token**: dùng kết hợp để làm phiên kéo dài (token ngắn hạn + làm mới).
    
- **Blacklist Token**: dùng khi muốn "thu hồi" token (bình thường JWT không thể thu hồi được).

---
### Ưu và nhược điểm của JWT

| ✅ Ưu điểm                                | ❌ Nhược điểm                                          |
| ---------------------------------------- | ----------------------------------------------------- |
| Stateless – không cần lưu session server | Không thể thu hồi token đã cấp                        |
| Có thể lưu nhiều dữ liệu trong payload   | Payload dễ bị đọc (nên không chứa thông tin nhạy cảm) |
| Dễ mở rộng, phân tán (microservices)     | Token dài hơn session ID                              |
| Tự xử lý xác thực bằng middleware        | Cần xử lý bảo mật đúng cách (secret, cookie, ...)     |

---
### So sánh: **JWT vs Session (Session ID)**

| Tiêu chí        | JWT                               | Session ID (cookie + session store)        |
| --------------- | --------------------------------- | ------------------------------------------ |
| Lưu ở đâu       | Client (cookie hoặc localStorage) | Server (RAM/DB/Redis + sessionID ở cookie) |
| Tăng tải server | ❌ Không                           | ✅ Có (càng nhiều user càng nặng)           |
| Stateless       | ✔️ Có                             | ❌ Không (có trạng thái)                    |
| Thu hồi phiên   | ❌ Khó                             | ✔️ Dễ (xóa session server)                 |
| Bảo mật         | ✔️ Nếu lưu đúng chỗ               | ✔️                                         |
| Dễ mở rộng      | ✔️ Rất phù hợp microservices      | ❌ Khó scale nếu nhiều session              |

| Tiêu chí                     | JWT (Stateless)               | Session ID (Stateful)               |
| ---------------------------- | ----------------------------- | ----------------------------------- |
| Lưu session ở đâu?           | Client giữ token              | Server giữ session (RAM/DB)         |
| Đăng nhập 1 lần / nhiều tab? | Có thể                        | Có thể                              |
| Dễ scale (nhiều server)?     | ✔                             | ❌ (cần chia sẻ session giữa server) |
| Thu hồi token (logout)?      | ❌ (khó, phải dùng blacklist)  | ✔                                   |
| Có tự động hết hạn?          | ✔ (`exp`)                     | ✔ (session timeout)                 |
| Bảo mật cao?                 | Nếu cấu hình tốt              | ✔                                   |
| Truy cập từ JS?              | Có thể (nếu lưu localStorage) | ❌ nếu dùng `HttpOnly` cookie        |
| Gửi lên mỗi request?         | ✔ (trong header)              | ✔ (qua cookie)                      |

---
### Khi nào nên dùng JWT?

| Trường hợp                                | Nên dùng             |
| ----------------------------------------- | -------------------- |
| API REST, frontend tách riêng             | ✔️ Rất hợp lý        |
| App dùng trên nhiều thiết bị              | ✔️                   |
| App cần mở rộng linh hoạt (microservices) | ✔️                   |
| Cần login logout đơn giản                 | ✔️                   |
| Muốn thu hồi hoặc quản lý phiên rõ ràng   | ❌ (nên dùng session) |

| Trường hợp                                  | Dùng JWT khi...                                          |
| ------------------------------------------- | -------------------------------------------------------- |
| Web SPA (React, Vue...)                     | Gửi token trong header (`Authorization`) tiện hơn cookie |
| API đa nền tảng (Web + Mobile)              | JWT độc lập platform                                     |
| Không muốn lưu session ở server             | JWT hoạt động **stateless**                              |
| Cần phân quyền linh hoạt (role, permission) | JWT có thể chứa claims trong payload                     |

**Lưu ý:**

- Đừng lưu **thông tin nhạy cảm** (số thẻ, mật khẩu) trong payload – ai cũng đọc được.
    
- Token nên có **hạn sử dụng ngắn**, kết hợp với **refresh token**.
    
- Luôn dùng **HttpOnly cookie** để lưu token nếu có thể.
    
- Không chia sẻ `secret` cho bất kỳ ai.

---
### Xử lý gửi token từ client đến server

1. Lưu token ở cookie và nó sẽ tự đính kèm với header request.
2. Lưu token ở local storage và cần thiết lập để gửi cùng header request

❌ Không nên dùng `cookie` nếu bạn chọn `Bearer`

Vì:

- Cookie vốn đã **tự động gửi** trong mỗi request → nếu bạn dùng `Bearer`, thì token **không còn là tự động** nữa, bạn cần chèn tay vào header.
    
- Dùng cả `cookie` và `Bearer` song song → dễ **rối** và **lãng phí** tài nguyên. Trừ khi bạn dùng cookie cho **refresh token** và Bearer cho **access token** (mô hình nâng cao, dưới đây).

**Mô hình hiện đại hay dùng: Access Token + Refresh Token**

| Token             | Lưu ở đâu?                   | Gửi như thế nào?                        | Dùng làm gì?                             |
| ----------------- | ---------------------------- | --------------------------------------- | ---------------------------------------- |
| **Access token**  | `localStorage` hoặc `memory` | Gửi qua `Authorization: Bearer <token>` | Gọi API chính                            |
| **Refresh token** | `HttpOnly Cookie`            | Trình duyệt tự gửi                      | Dùng để lấy access token mới khi hết hạn |

👉 Với mô hình này, bạn **giảm thiểu XSS** (refresh token không nằm trong JS) và **tránh CSRF** (do access token không nằm trong cookie).

| #                             | Cookie chứa token                                | Header `Authorization`                |
| ----------------------------- | ------------------------------------------------ | ------------------------------------- |
| Gửi tự động?                  | ✅ Có                                             | ❌ Không                               |
| Dùng cho cross-origin?        | ✅ nhưng phải bật CORS + `credentials: "include"` | ✅                                     |
| Bảo mật cao nếu cấu hình tốt? | ✅ (`HttpOnly`, `SameSite`)                       | ❌ (dễ bị XSS nếu dùng `localStorage`) |
| Ưu tiên dùng khi...?          | Ứng dụng SSR, tránh XSS                          | SPA hiện đại, không lo CSRF           |

| Tiêu chí         | Cookie                                | Header                         |
| ---------------- | ------------------------------------- | ------------------------------ |
| Tự động gửi?     | ✅ Có (nếu cùng domain hoặc CORS đúng) | ❌ Phải thêm thủ công           |
| Bảo vệ khỏi XSS? | ✅ (nếu `HttpOnly`)                    | ❌ nếu dùng `localStorage`      |
| Dễ bị CSRF?      | ✅ nếu không có `SameSite`             | ❌ (vì token không gửi tự động) |
| Dễ dùng với SSR? | ✅                                     | ❌ (cần cấu hình thêm)          |

| Tiêu chí                | Bearer Token trong Header | JWT trong Cookie                |
| ----------------------- | ------------------------- | ------------------------------- |
| Dễ triển khai cho SPA   | ✅                         | ⚠️ Cần cấu hình thêm            |
| Tự động gửi mỗi request | ❌                         | ✅                               |
| Dễ kiểm soát logout     | ✅                         | ❌ (phải xóa cookie server-side) |
| Chống XSS               | ❌ nếu dùng localStorage   | ✅ nếu dùng `HttpOnly`           |
| Chống CSRF              | ✅                         | ❌ nếu không có `SameSite`       |
| Dễ dùng với SSR         | ⚠️                        | ✅                               |

| Loại dự án                                                | Ưu tiên dùng        |
| --------------------------------------------------------- | ------------------- |
| SPA frontend (React/Vue...) + backend riêng (khác domain) | Header Bearer Token |
| Ứng dụng SSR (Next.js, Laravel...) hoặc cùng domain       | Cookie (HttpOnly)   |
| Quan tâm XSS nhiều hơn CSRF                               | Cookie (HttpOnly)   |
| Quan tâm CSRF nhiều hơn XSS                               | Header Bearer Token |

---
## Phiên đăng nhập

### Định nghĩa

**Phiên đăng nhập (login session)** là **thời gian mà người dùng được xem là đã đăng nhập** – từ lúc họ đăng nhập thành công cho đến khi họ đăng xuất (hoặc bị hết hạn / bị hệ thống "kick" ra).

> 🔐 Trong phiên này, hệ thống biết người dùng là ai, và cho phép họ truy cập những tài nguyên yêu cầu xác thực.


- **Phiên đăng nhập = trạng thái đang đăng nhập của người dùng**.
    
- Được quản lý bằng:
    
    - `sessionID` (session-based)
        
    - `token` (token-based – JWT là phổ biến nhất)
        
- Mỗi lần request, client cần gửi lại "chứng cứ" là họ đang đăng nhập.

---
### Có mấy cách phổ biến để quản lý phiên đăng nhập?

1. **Session-based login (truyền thống)**

- Dùng `sessionID` được lưu trong **cookie**.
    
- Dữ liệu đăng nhập thực tế được lưu ở **server (session store)**.

👉 Dùng nhiều trong các web app có backend "truyền thống" (Express.js + EJS, Laravel, Django,...)

---
2. **Token-based login (hiện đại – dùng JWT)**

- Khi đăng nhập thành công, server tạo **JWT token**.
    
- Token này chứa thông tin định danh (vd: userId), **client giữ token**, gửi lại mỗi request.
    
- Server xác thực token → biết user là ai → cấp quyền.

👉 Dùng trong REST API, SPA (React/Vue/Angular), Mobile App...

---
### Phiên đăng nhập là gì trong các cách đó?

| Cách                                    | "Phiên đăng nhập" được quản lý thế nào                                              |
| --------------------------------------- | ----------------------------------------------------------------------------------- |
| 🧠 **Session (cookie + session store)** | `sessionID` lưu ở cookie → tra trong store để biết user là ai                       |
| 🔐 **JWT**                              | Token có thông tin định danh (`userId`, `exp`) → server đọc token để xác định phiên |

---
## express-session

`express-session` là một middleware dùng trong Express.js để **quản lý phiên làm việc (session)** của người dùng – giúp lưu tạm dữ liệu riêng biệt cho từng người dùng khi họ truy cập website, ví dụ như:

- Lưu trạng thái đăng nhập.
    
- Lưu giỏ hàng.
    
- Lưu tạm thông tin đăng ký chưa xác thực.


### Session lưu ở đâu?

Có 2 phần:

|Thành phần|Lưu ở đâu|Vai trò|
|---|---|---|
|**Session ID**|Trình duyệt (cookie)|Xác định người dùng nào|
|**Dữ liệu phiên (session data)**|Server (RAM, file, DB, Redis,...)|Chứa thông tin liên quan đến session đó|

Mặc định, session data được lưu **trong RAM (Memory Store)** → phù hợp khi phát triển (dev), nhưng **không phù hợp cho production** vì sẽ mất khi server restart.

### Quá trình:

1. Người dùng gửi request đầu tiên → server tạo 1 session mới.
    
2. Server lưu session data và gán cho nó 1 **session ID duy nhất**.
    
3. Server gửi session ID này về client thông qua cookie (`connect.sid`).
    
4. Các request sau, trình duyệt sẽ gửi lại cookie đó → server tìm session tương ứng và xử lý tiếp (Gắn vào `req.session`.).

### Lưu ý

Khi triển khai dự án Express.js ở **production**, ta không nên dùng bộ nhớ RAM mặc định (`MemoryStore`) để lưu session, vì:

- Không lưu được lâu (mất khi restart server).
    
- Không chia sẻ được giữa nhiều server khi scale.
    
- Dễ bị quá tải với số lượng lớn người dùng.


Session sẽ **tự động xóa** khi:

- **Cookie hết hạn** (`maxAge` hoặc `expires`)

Mỗi người dùng → **một session ID riêng biệt**.


Khi 1 session hết hạn:

**Client**: Cookie tự động bị **xóa khỏi trình duyệt** sau 15 phút --> Người dùng **không còn gửi cookie** đó trong request tiếp theo. 

**Server:**

- Nếu dùng memory store (không nên dùng trong production):
    
    - Session vẫn nằm trong RAM cho đến khi bị dọn thủ công.
        
- Nếu dùng MongoDB (`connect-mongo`):
    
    - Bạn nên cấu hình `ttl` để session **cũng hết hạn sau 15 phút**.
        
    - Mongo sẽ **tự xóa session document** khỏi database sau khoảng thời gian đó.

| Tình huống                     | Kết quả                                                         |
| ------------------------------ | --------------------------------------------------------------- |
| 🔁 Restart server (hoặc crash) | ❌ **Tất cả session bị xóa** – vì RAM không lưu trữ lâu dài      |
| 🧠 Session đầy                 | ⚠️ Có thể **giảm hiệu suất** nếu quá nhiều session được lưu     |
| 🚀 Triển khai production       | ❌ **Không an toàn** và **không nên dùng** trong môi trường thật |

📦 Giải pháp: Dùng session store thực thụ

Để tránh mất session khi restart, bạn nên dùng:

- `connect-mongo`: lưu session vào MongoDB.
    
- `connect-redis`: lưu vào Redis (cực nhanh và phổ biến).
    
- `connect-pg-simple`: lưu vào PostgreSQL.
    
- `express-mysql-session`: nếu bạn dùng MySQL.

---
# SSR - CSR

Khi xây dựng website, cách trình bày nội dung ra trình duyệt có thể được xử lý theo hai hướng chính: **SSR (Server Side Rendering)** và **CSR (Client Side Rendering)**. Mỗi cách có ưu – nhược điểm riêng, phù hợp với từng loại ứng dụng web cụ thể.

## 1. Server Side Rendering (SSR) – Xử lý nội dung trên server

🔍 SSR là gì?

Là cách render HTML **trên server**. Khi người dùng truy cập trang web:

- Trình duyệt gửi yêu cầu (request) đến server.
    
- Server **xử lý dữ liệu, tạo ra trang HTML hoàn chỉnh**, sau đó gửi về cho trình duyệt.
    
- Trình duyệt chỉ việc hiển thị trang HTML đó, không cần xử lý nhiều JavaScript ban đầu.

📌 Ưu điểm:

✅ **Tốc độ tải lần đầu nhanh**: HTML đã sẵn sàng, không cần đợi JavaScript.  
✅ **Tối ưu SEO**: Bot của Google và các công cụ tìm kiếm dễ dàng đọc nội dung HTML.  
✅ **Tương thích tốt với trình duyệt cũ**: Không phụ thuộc nhiều vào JavaScript.

📌 Nhược điểm:

❌ **Tải lại toàn bộ trang khi chuyển trang**: Mỗi lần click link là một request mới đến server.  
❌ **Tăng tải cho server**: Vì server phải render HTML mỗi lần có yêu cầu mới.  
❌ **Tương tác động kém mượt**: Các hiệu ứng hoặc tương tác phức tạp cần đợi JavaScript tải xong.

---
## 2. Client Side Rendering (CSR) – Render nội dung trên trình duyệt

🔍 CSR là gì?

Là cách xử lý nơi mà server chỉ gửi một file HTML đơn giản (thường là `<div id="app"></div>`), sau đó trình duyệt tải JavaScript để:

- Gọi API lấy dữ liệu.
    
- Tự động tạo nội dung và chèn vào HTML.

Thường được sử dụng trong các ứng dụng web hiện đại, như **SPA (Single Page Application)** với React, Vue, Angular.

📌 Ưu điểm:

✅ **Trải nghiệm mượt mà**: Không cần tải lại trang khi chuyển trang.  
✅ **Tương tác động nhanh**: Phù hợp với ứng dụng có nhiều phần tương tác.  
✅ **Giảm tải cho server**: Server chỉ lo cung cấp API, không cần render HTML mỗi lần.

📌 Nhược điểm:

❌ **Tốc độ tải lần đầu chậm**: Vì phải chờ tải và chạy JavaScript mới có nội dung.  
❌ **SEO không tốt bằng SSR**: Bot có thể không thấy nội dung nếu JavaScript chưa tải xong.  
❌ **Phụ thuộc hoàn toàn vào JavaScript**: Nếu bị chặn JS, trang có thể trắng xóa.

---
# End-to-End Encryption (E2EE)

**End-to-End Encryption (E2EE)** là **phương pháp mã hóa dữ liệu từ thiết bị gửi đến thiết bị nhận** – **chỉ người gửi và người nhận mới giải mã được nội dung**.

**📦 Nói cách khác:**

- Dữ liệu được **mã hóa ngay từ đầu** (thiết bị gửi)
    
- **Truyền đi dưới dạng đã mã hóa**
    
- **Chỉ thiết bị nhận mới giải mã được**
    
- **Không ai ở giữa – kể cả nhà cung cấp dịch vụ – có thể đọc được**


**E2EE khác gì với mã hóa thông thường?**

| Tiêu chí                   | Mã hóa thông thường (ví dụ HTTPS)     | End-to-End Encryption (E2EE)              |
| -------------------------- | ------------------------------------- | ----------------------------------------- |
| Mã hóa từ đâu đến đâu?     | Client → Server (1 chiều)             | Client → Client (đầu cuối ↔ đầu cuối)     |
| Server có thể đọc dữ liệu? | ✅ Có thể                              | ❌ Không thể                               |
| Bảo mật mức nào?           | Chống bị rò rỉ trong quá trình truyền | Chống cả nhà cung cấp, hacker, bên thứ ba |

	HTTPS ≠ E2EE  
	HTTPS bảo vệ _giữa bạn và server_, nhưng server vẫn thấy nội dung.  
	E2EE thì **chính server cũng mù tịt** – không thấy nội dung.

---
## Cách hoạt động của E2EE (ngắn gọn)

- Mỗi người dùng có **public key** và **private key**
    
- Khi bạn gửi tin nhắn cho A:
    
    - Dữ liệu được **mã hóa bằng public key của A**
        
    - Gửi đi qua server
        
    - A nhận và dùng **private key của họ để giải mã**
        
- Trong quá trình đó:
    
    - ✅ Hacker chặn giữa → không giải mã được
        
    - ✅ Server truyền tin → không đọc được nội dung

---
## Các thành phần chính trong E2EE

| Thành phần       | Vai trò                                                                           |
| ---------------- | --------------------------------------------------------------------------------- |
| **Public Key**   | Dùng để mã hóa (ai cũng có thể thấy)                                              |
| **Private Key**  | Dùng để giải mã (chỉ người nhận giữ)                                              |
| **Key Exchange** | Cơ chế trao đổi khóa một cách an toàn (VD: Diffie-Hellman, X3DH, Signal Protocol) |
| **Session Key**  | Khóa dùng tạm thời cho 1 phiên gửi tin                                            |

---
## Ví dụ ứng dụng dùng E2EE

| Ứng dụng        | E2EE mặc định    | Ghi chú                       |
| --------------- | ---------------- | ----------------------------- |
| **Signal**      | ✅ Có             | Mã nguồn mở, bảo mật cao      |
| **WhatsApp**    | ✅ Có             | Dùng Signal Protocol          |
| **Telegram**    | ❌ Không mặc định | Chỉ dùng E2EE ở “Secret Chat” |
| **Messenger**   | ❌ Không mặc định | Phải bật “Chat bí mật”        |
| **Email (PGP)** | ✅ Nếu cấu hình   | Phức tạp hơn, ít người dùng   |

---
## Ưu điểm & Nhược điểm

| Ưu điểm (👍)                         | Nhược điểm (👎)                                 |
| ------------------------------------ | ----------------------------------------------- |
| ✅ Bảo vệ tối đa quyền riêng tư       | ❌ Khó triển khai ở quy mô lớn                   |
| ✅ Ngăn chặn nhà cung cấp đọc dữ liệu | ❌ Không thể khôi phục nếu mất khóa              |
| ✅ Chống rò rỉ thông tin, theo dõi    | ❌ Gây khó khăn cho pháp luật (góc nhìn an ninh) |

---
## So sánh các mô hình mã hóa

| Mô hình                | Ai xem được dữ liệu?       | Ứng dụng                          |
| ---------------------- | -------------------------- | --------------------------------- |
| No encryption          | Ai cũng thấy được          | HTTP, dịch vụ kém bảo mật         |
| Server-side encryption | Server có thể xem          | Gmail, Facebook (tin nhắn thường) |
| End-to-End encryption  | Chỉ người gửi ↔ người nhận | Signal, WhatsApp, PGP Email       |

---
## Mở rộng: Signal Protocol là gì?

- **Signal Protocol** là giao thức mã hóa E2EE hiện đại nhất hiện nay
    
- Được dùng bởi Signal, WhatsApp, Skype, Google Messages, …
    
- Hỗ trợ:
    
    - **Forward secrecy**
        
    - **Asynchronous messaging**
        
    - **Group messaging**

> Nó dùng các kỹ thuật như **X3DH**, **Double Ratchet**, **PreKey** để đảm bảo tính bí mật, an toàn và chống cả bị “record rồi giải mã sau”.

---
## Một số tình huống dễ hiểu

| Tình huống                                      | Có E2EE thì sao?                                |
| ----------------------------------------------- | ----------------------------------------------- |
| Bạn gửi ảnh riêng tư qua WhatsApp               | Chỉ bạn và người nhận thấy, WhatsApp không thấy |
| Server bị hack                                  | Hacker không đọc được nội dung                  |
| Chính phủ yêu cầu nhà cung cấp cung cấp dữ liệu | Không thể (nội dung đã mã hóa)                  |

---
## Triển khai E2EE trong thực tế (Node.js, Frontend…)

Việc tự triển khai rất phức tạp (vì liên quan đến khóa, bảo mật, đồng bộ, forward secrecy…)  
→ Bạn nên dùng thư viện chuyên dụng và công nghệ hỗ trợ bạn triển khai E2EE:

| Công nghệ / thư viện        | Dùng cho                    |
| --------------------------- | --------------------------- |
| **Signal Protocol**         | Chat app (WhatsApp, Signal) |
| **OpenPGP.js / PGP**        | Email, truyền file          |
| **Libsodium / NaCl / Tink** | Mã hóa dữ liệu nói chung    |
| **Web Crypto API**          | Mã hóa trên trình duyệt     |
| **Matrix + Olm/Megolm**     | Mạng chat phân tán E2EE     |

---
## Dự án như thế nào thì nên dùng E2EE?

| Loại dữ liệu cần bảo mật cao  | Ví dụ dự án                                        |
| ----------------------------- | -------------------------------------------------- |
| Tin nhắn cá nhân, nhóm        | Chat app như WhatsApp, Signal, Messenger bí mật    |
| Thông tin y tế, bệnh án       | Hệ thống quản lý hồ sơ y tế điện tử (EHR)          |
| Dữ liệu tài chính, ngân hàng  | App chuyển tiền, ví điện tử                        |
| Giao tiếp nội bộ doanh nghiệp | Slack nội bộ bảo mật, truyền thông doanh nghiệp    |
| Truyền file nhạy cảm          | App chia sẻ tài liệu riêng tư (giống Firefox Send) |

| Quy mô dự án         | Có nên dùng E2EE không?                     | Lý do                                                                     |
| -------------------- | ------------------------------------------- | ------------------------------------------------------------------------- |
| **Dự án nhỏ**        | ✅ Có thể dùng nếu xử lý dữ liệu cá nhân     | Dễ triển khai E2EE với vài người dùng                                     |
| **Dự án trung bình** | ✅ Rất nên nếu có chat, tài khoản người dùng | Bảo vệ người dùng tốt                                                     |
| **Dự án lớn**        | ✅ Nên tích hợp từ đầu hoặc dần dần          | Bắt buộc nếu phục vụ số đông, tuân thủ luật bảo vệ dữ liệu (GDPR, HIPAA…) |

| Tình huống                                | Lời khuyên                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------------- |
| Xây **chat app riêng tư**, số user < 1000 | ✅ Nên dùng E2EE từ đầu                                                        |
| App **truyền thông nội bộ công ty**       | ✅ Nên dùng E2EE                                                               |
| Website đơn giản, form contact            | ❌ Không cần E2EE (chỉ cần HTTPS là đủ)                                        |
| Ứng dụng y tế, pháp lý                    | ✅ Cần có E2EE (để đạt chuẩn HIPAA, GDPR...)                                   |
| App social network (like Facebook)        | 🔄 Cần cân nhắc kỹ, có thể chỉ dùng E2EE cho tính năng nhạy cảm (chat bí mật) |

**❌ Không cần thiết trong:**

| Dự án không xử lý dữ liệu riêng tư | Ví dụ                                  |
| ---------------------------------- | -------------------------------------- |
| Website blog, giới thiệu sản phẩm  | Không chứa dữ liệu người dùng nhạy cảm |
| Hệ thống chỉ lưu dữ liệu public    | App xem tin tức, tra cứu mở            |

 **🔍 Lưu ý:**

- Dự án **càng lớn**, **việc triển khai E2EE càng phức tạp**:
    
    - Quản lý khóa cho hàng triệu user
        
    - Đồng bộ khóa trên nhiều thiết bị
        
    - Forward secrecy, nhóm chat, v.v.

---
## Khó khăn khi triển khai E2EE?

| Khó khăn chính                           | Mô tả                                                                         |
| ---------------------------------------- | ----------------------------------------------------------------------------- |
| 🔐 **Quản lý khóa**                      | Cần generate, lưu trữ, bảo vệ khóa cá nhân cho mỗi user                       |
| 💾 **Không thể backup dễ dàng**          | Vì server không thể đọc dữ liệu, nên cũng không thể backup nội dung “giải mã” |
| 🛠️ **Khó debug, log dữ liệu**           | Dev cũng không thể xem nội dung truyền giữa các user                          |
| 📱 **Đồng bộ nhiều thiết bị**            | Giải quyết việc một user dùng nhiều thiết bị là khá phức tạp                  |
| 👥 **Chat nhóm E2EE khó hơn**            | Cần phân phối khóa nhóm an toàn cho nhiều thành viên                          |
| 🚨 **Không khôi phục được nếu mất khóa** | Người dùng mất khóa = mất dữ liệu mã hóa                                      |

---
# Các thuật ngữ phải biết về backend web

## 0. Thuật ngữ hay gặp

**Deploy (triển khai):** là quá trình đưa một ứng dụng từ môi trường phát triển (**development**) lên một môi trường thực tế (**production**) để người dùng có thể sử dụng.

**Render** là quá trình **chuyển đổi dữ liệu hoặc mã (HTML, template, component...) thành giao diện hiển thị được cho người dùng trên trình duyệt**.

**Mapping** nghĩa là **"ánh xạ"** – tức là **liên kết (kết nối)** giữa **2 thứ khác nhau** để chúng có thể hiểu và dùng lẫn nhau.

Trong backend + cơ sở dữ liệu, mapping thường nói đến việc:

 🔄 **Mapping giữa:**

- **Object trong code** (ví dụ: `User`, `Product`, `Order`)
    
- ↔ **Dữ liệu trong database** (bảng SQL hoặc document MongoDB)

**Tại sao cần mapping?**

Vì trong backend, bạn làm việc với **Object (class, instance)**  
Còn database lại lưu dữ liệu dưới dạng:

- **Bảng + cột** (SQL)
    
- **Document JSON** (MongoDB)

=> Phải có một lớp trung gian giúp bạn **"map" object ↔ dữ liệu** để không phải viết câu lệnh SQL hay MongoDB thủ công mọi lúc.

---
## 1. Kiến trúc và Nguyên lý Backend

| Thuật ngữ                           | Giải thích ngắn                                                |
| ----------------------------------- | -------------------------------------------------------------- |
| **Client-Server**                   | Mô hình giao tiếp giữa máy khách và máy chủ.                   |
| **HTTP / HTTPS**                    | Giao thức truyền tải dữ liệu giữa client và server.            |
| **REST / RESTful API**              | Kiến trúc xây dựng API theo chuẩn HTTP.                        |
| **MVC (Model - View - Controller)** | Mô hình tổ chức mã nguồn backend phổ biến.                     |
| **Stateless**                       | Mỗi request là độc lập, không lưu trạng thái giữa các request. |
| **Session / Cookie**                | Cơ chế lưu trữ dữ liệu người dùng trên client hoặc server.     |
| **Middleware**                      | Hàm trung gian xử lý request/response trong web framework.     |

---
## 2. Cơ sở dữ liệu

|Thuật ngữ|Giải thích ngắn|
|---|---|
|**RDBMS**|Hệ quản trị cơ sở dữ liệu quan hệ (VD: MySQL, PostgreSQL).|
|**SQL / NoSQL**|Ngôn ngữ truy vấn dữ liệu / Cơ sở dữ liệu phi quan hệ.|
|**ORM (Object-Relational Mapping)**|Giao tiếp DB bằng đối tượng, không cần viết SQL thuần (VD: Sequelize, TypeORM).|
|**Schema**|Cấu trúc của bảng dữ liệu trong DB.|
|**Migration**|Quản lý phiên bản thay đổi của database.|
|**Query**|Lệnh truy vấn dữ liệu từ DB.|
|**Transaction**|Giao dịch nhiều bước trong DB đảm bảo tính toàn vẹn.|

---
## 3. Bảo mật

| Thuật ngữ                          | Giải thích ngắn                                                  |
| ---------------------------------- | ---------------------------------------------------------------- |
| **JWT (JSON Web Token)**           | Cơ chế xác thực không trạng thái dùng token.                     |
| **OAuth 2.0**                      | Giao thức ủy quyền cho bên thứ ba (login với Google, Facebook…). |
| **CSRF / XSS**                     | Hai kiểu tấn công phổ biến: giả request / chèn mã độc.           |
| **Hashing**                        | Băm dữ liệu, thường dùng để lưu mật khẩu.                        |
| **Salt**                           | Dữ liệu ngẫu nhiên thêm vào trước khi hash để tăng độ an toàn.   |
| **Authentication / Authorization** | Xác thực người dùng / Phân quyền truy cập.                       |
| **RBAC / ABAC**                    | Phân quyền dựa trên vai trò / thuộc tính.                        |

---
## 4. API và Giao tiếp dữ liệu

| Thuật ngữ         | Giải thích ngắn                                                |
| ----------------- | -------------------------------------------------------------- |
| **JSON / XML**    | Định dạng dữ liệu phổ biến khi truyền tải.                     |
| **Endpoint**      | Đường dẫn API mà client có thể gọi.                            |
| **CRUD**          | Các thao tác cơ bản với dữ liệu: Create, Read, Update, Delete. |
| **Rate Limiting** | Giới hạn số lần gọi API để bảo vệ hệ thống.                    |
| **Pagination**    | Phân trang dữ liệu khi trả về từ API.                          |
| **Throttling**    | Giới hạn tốc độ gửi request của người dùng.                    |
| **CORS**          | Chính sách chia sẻ tài nguyên giữa các domain khác nhau.       |

---
## **5. DevOps & Triển khai**

| Thuật ngữ                        | Giải thích ngắn                                        |
| -------------------------------- | ------------------------------------------------------ |
| **CI/CD**                        | Tích hợp liên tục / Triển khai liên tục.               |
| **Docker**                       | Công cụ đóng gói ứng dụng thành container.             |
| **Container / Image**            | Môi trường ứng dụng chạy / khuôn mẫu để tạo container. |
| **Nginx / Apache**               | Web server để phân phối hoặc reverse proxy request.    |
| **Load Balancer**                | Cân bằng tải giữa nhiều máy chủ backend.               |
| **PM2**                          | Trình quản lý tiến trình cho Node.js.                  |
| **Environment Variables (.env)** | Lưu thông tin cấu hình nhạy cảm (token, DB…).          |

---
## 6. Các khái niệm khác

| Thuật ngữ                           | Giải thích ngắn                                    |
| ----------------------------------- | -------------------------------------------------- |
| **Event Loop**                      | Cơ chế xử lý bất đồng bộ trong Node.js.            |
| **Concurrency / Parallelism**       | Xử lý đồng thời / song song các tác vụ.            |
| **Asynchronous / Await / Promise**  | Kỹ thuật xử lý bất đồng bộ trong JavaScript.       |
| **Cache / Redis**                   | Lưu trữ dữ liệu tạm để tăng hiệu năng.             |
| **WebSocket**                       | Giao tiếp 2 chiều real-time giữa client và server. |
| **Rate Limiting / DDOS protection** | Bảo vệ hệ thống khỏi bị spam request.              |

---
## 7. HTTP nâng cao

| Thuật ngữ        | Giải thích ngắn                                                                                                                               |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **HTTP Methods** | Các phương thức: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`.                                                                  |
| **Status Codes** | Mã phản hồi: `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`... |
| **Headers**      | Thông tin đi kèm mỗi request/response (`Content-Type`, `Authorization`, `Accept`, `Cache-Control`…).                                          |
| **Idempotent**   | Tính chất của HTTP method: gọi nhiều lần vẫn cho kết quả như nhau (ví dụ: `PUT`, `GET`).                                                      |
| **Safe Methods** | Phương thức HTTP không làm thay đổi server (ví dụ: `GET`, `HEAD`).                                                                            |

---
## 8. Tối ưu hiệu suất và mở rộng

| Thuật ngữ                         | Giải thích ngắn                                              |
| --------------------------------- | ------------------------------------------------------------ |
| **Scalability**                   | Khả năng mở rộng hệ thống (scale ngang/dọc).                 |
| **Latency / Throughput**          | Độ trễ / Số lượng request xử lý mỗi giây.                    |
| **Caching Layers**                | Cấp độ cache: memory (Redis), CDN, browser, DB query result. |
| **Horizontal / Vertical Scaling** | Thêm máy chủ mới / tăng sức mạnh máy hiện tại.               |
| **Cluster / Load Sharing**        | Chia request ra nhiều node backend để xử lý.                 |

---
## 9. Quản lý mã nguồn và tổ chức dự án

| Thuật ngữ                            | Giải thích ngắn                                                         |
| ------------------------------------ | ----------------------------------------------------------------------- |
| **Version Control (Git)**            | Quản lý lịch sử thay đổi mã nguồn.                                      |
| **Monolith vs Microservices**        | Ứng dụng nguyên khối vs chia nhỏ theo service độc lập.                  |
| **Repository Layer / Service Layer** | Cách tổ chức code rõ ràng: nơi chứa logic gọi DB / nơi xử lý nghiệp vụ. |
| **Code Convention**                  | Quy ước mã nguồn, đặt tên, format code.                                 |
| **Linter**                           | Công cụ kiểm tra quy tắc code (ví dụ: ESLint).                          |
| **Unit Test / Integration Test**     | Kiểm thử đơn vị / kiểm thử tích hợp hệ thống.                           |

---
## 10. Logging & Monitoring

| Thuật ngữ               | Giải thích ngắn                                                       |
| ----------------------- | --------------------------------------------------------------------- |
| **Logger**              | Ghi log: hoạt động hệ thống, lỗi, debug (ví dụ: `winston`, `morgan`). |
| **Monitoring**          | Theo dõi sức khỏe hệ thống (CPU, RAM, request errors...).             |
| **Tracing**             | Theo dõi hành trình của một request qua nhiều service.                |
| **Rate Error / Uptime** | Tỉ lệ lỗi / thời gian hoạt động liên tục.                             |
| **Alerting**            | Gửi cảnh báo khi hệ thống lỗi hoặc vượt ngưỡng tài nguyên.            |

---
## 11. Giao tiếp giữa các service

| Thuật ngữ                           | Giải thích ngắn                                                      |
| ----------------------------------- | -------------------------------------------------------------------- |
| **API Gateway**                     | Cổng trung gian quản lý và định tuyến các request đến microservices. |
| **Service Discovery**               | Tự động tìm các service trong mạng (ví dụ: Consul, Eureka).          |
| **gRPC / Protocol Buffers**         | Giao tiếp service hiệu suất cao thay vì HTTP + JSON.                 |
| **Message Queue (RabbitMQ, Kafka)** | Giao tiếp bất đồng bộ giữa các service.                              |
| **Event-Driven Architecture**       | Kiến trúc ứng dụng phản ứng lại sự kiện.                             |

---
## 12. Các công nghệ backend phổ biến

| Công nghệ                        | Mô tả ngắn                                          |
| -------------------------------- | --------------------------------------------------- |
| **Node.js / Express.js**         | Nền tảng và framework viết backend bằng JavaScript. |
| **Django / Flask**               | Framework Python cho backend.                       |
| **Spring Boot**                  | Framework Java cho backend web.                     |
| **.NET Core**                    | Framework của Microsoft cho backend.                |
| **Sequelize / TypeORM / Prisma** | ORM trong Node.js để kết nối SQL database.          |

---
## 13. Những khái niệm quan trọng khác

| Thuật ngữ                 | Giải thích ngắn                                                |
| ------------------------- | -------------------------------------------------------------- |
| **Rate Limit**            | Giới hạn số request từ 1 IP.                                   |
| **Retry Mechanism**       | Cơ chế thử lại khi lỗi kết nối đến service khác.               |
| **Circuit Breaker**       | Bảo vệ hệ thống khỏi cascading failure khi một service bị lỗi. |
| **Graceful Shutdown**     | Đóng server an toàn, đảm bảo xử lý xong các request đang chạy. |
| **Health Check Endpoint** | API để kiểm tra xem service còn hoạt động hay không.           |

---
# Chi tiết về các công nghệ backend

## Node.js

**Giới thiệu**

**Node.js** là một **nền tảng (runtime environment)** giúp bạn có thể **chạy JavaScript ở phía server** – tức là không chỉ trên trình duyệt như truyền thống.

Nó được xây dựng dựa trên **V8 JavaScript engine** (giống trình duyệt Chrome) và có thêm các **API riêng của Node** để làm việc với hệ điều hành như:

- Đọc/ghi file (File System)
    
- Gửi nhận HTTP request/response
    
- Xử lý stream, buffer, event, v.v.

📌 **Tóm lại**: Node.js giúp bạn dùng JavaScript để lập trình backend, tạo ra các server, API, ứng dụng web, CLI tool, v.v.

**Cách hoạt động**

Node.js hoạt động theo mô hình **event-driven, non-blocking I/O**:

- **Event-driven**: Sử dụng vòng lặp sự kiện (event loop) để xử lý các yêu cầu theo thứ tự, không chặn tiến trình chính.
    
- **Non-blocking I/O**: Khi có thao tác như đọc file hay gọi API, Node.js **không chờ** mà chuyển sang việc khác, khi có kết quả thì gọi lại (callback, promise, async/await).

👉 Nhờ vậy, Node.js có thể xử lý **hàng ngàn kết nối đồng thời** mà vẫn tiết kiệm tài nguyên.

**Ưu điểm**

- **Hiệu năng cao** nhờ non-blocking I/O.
    
- **Sử dụng chung một ngôn ngữ (JavaScript)** cho cả frontend và backend.
    
- **Hệ sinh thái lớn** với npm (Node Package Manager) – có hơn 1 triệu package.
    
- **Tạo server đơn giản**, có thể tự viết server mà không cần framework.
    
- Phù hợp để tạo:
    
    - RESTful API
        
    - Real-time app (chat, game)
        
    - Microservices

**Nhược điểm**

- **Single-threaded**: Không phù hợp cho các tác vụ nặng về CPU như xử lý hình ảnh, tính toán lớn.
    
- **CallBack Hell**: Nếu không biết cách xử lý bất đồng bộ tốt, mã sẽ rất rối.
    
- **Thiếu chuẩn hóa** khi làm backend thuần Node.js (nên dùng kết hợp với framework như Express, NestJS).

**Khi nào nên dùng Node.js?**

Node.js rất phù hợp khi:

- Cần xử lý nhiều kết nối đồng thời (real-time app, chat, IoT).
    
- Xây dựng RESTful API hoặc microservices.
    
- Làm ứng dụng có tương tác nhanh, ít xử lý nặng (trang thương mại điện tử, mạng xã hội...).
    
- Muốn dùng JavaScript xuyên suốt frontend và backend.

| Tiêu chí      | Node.js                       | PHP                            | Python (Django/Flask)        | Java (Spring Boot)         |
| ------------- | ----------------------------- | ------------------------------ | ---------------------------- | -------------------------- |
| Ngôn ngữ      | JavaScript                    | PHP                            | Python                       | Java                       |
| Tốc độ xử lý  | Rất nhanh (non-blocking I/O)  | Trung bình                     | Tốt, nhưng blocking I/O      | Tốt, có multi-threading    |
| Hệ sinh thái  | Rất lớn (npm)                 | Lâu đời, nhiều CMS (WordPress) | Phát triển mạnh              | Ổn định và chuyên nghiệp   |
| Học dễ không? | Dễ với ai biết JS             | Dễ học                         | Dễ, cú pháp rõ ràng          | Khó hơn, verbose           |
| Phù hợp với   | API, real-time, microservices | Website đơn giản, blog         | API, AI, phân tích dữ liệu   | Doanh nghiệp, hệ thống lớn |
| Ưu điểm       | Gọn nhẹ, realtime tốt         | Dễ học, phổ biến               | Dễ viết, đa năng             | Cứng cáp, hiệu suất cao    |
| Nhược điểm    | Không phù hợp CPU-heavy       | Khó mở rộng quy mô             | I/O blocking nếu không async | Cồng kềnh, cần cấu hình    |

---
### NPM - NPX

**🚀 npm là gì?**

**npm (Node Package Manager)** là **trình quản lý thư viện (package manager)** đi kèm với Node.js.  
Nó giúp bạn:

- Cài đặt, gỡ bỏ thư viện (package) JavaScript.
    
- Quản lý dependencies (phụ thuộc) trong dự án.
    
- Chạy các lệnh script định nghĩa trong file `package.json`.

**Ví dụ** → Cài đặt thư viện `express` và lưu vào `node_modules` + ghi vào `package.json`.

**Các file liên quan khi dùng npm:**

| Tên file/thư mục          | Vai trò                                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `package.json`            | File mô tả thông tin project: tên, version, các thư viện sử dụng, scripts,...                                   |
| `package-lock.json`       | Ghi lại chính xác phiên bản của từng package (đảm bảo reproducibility).                                         |
| `node_modules/`           | Chứa toàn bộ mã nguồn của các thư viện đã cài.                                                                  |
| `server.js` - entry point | File chính của ứng dụng Node.js, nơi chương trình bắt đầu chạy, nằm trong trường `main` của file `package.json` |

**📌 Các lệnh npm thường dùng:**

| Lệnh                               | Mô tả                                          |
| ---------------------------------- | ---------------------------------------------- |
| `npm init`                         | Tạo file `package.json` mới (hỏi từng bước).   |
| `npm init -y`                      | Tạo `package.json` nhanh với giá trị mặc định. |
| `npm install <package>`            | Cài package và lưu vào `dependencies`.         |
| `npm install <package> --save-dev` | Cài vào `devDependencies`.                     |
| `npm uninstall <package>`          | Gỡ bỏ package.                                 |
| `npm run <script>`                 | Chạy một script trong `package.json`.          |

**🚀 npx là gì?**

**npx (npm execute)** là công cụ để:

- **Chạy trực tiếp** một package mà **không cần cài đặt lâu dài**.
    
- Dùng để chạy các **CLI tool tạm thời** hoặc dùng một lần.

**Ví dụ** → Dùng ngay tool `create-react-app` (tạo project React) mà **không cần cài vĩnh viễn**.

| npm                             | npx                                    |
| ------------------------------- | -------------------------------------- |
| Quản lý, cài đặt packages       | Chạy package tạm thời                  |
| Cần cài thư viện trước mới dùng | Có thể dùng ngay mà không cần cài      |
| Dùng cho cài và quản lý project | Dùng để khởi tạo, chạy nhanh CLI tools |

---
### Module và Package trong Node.js

🔹 **Module là gì?**

- Là một **file hoặc thư mục chứa mã JavaScript** có thể được **import (require)** vào file khác.
    
- Node.js tổ chức code thành các module giúp **tái sử dụng, bảo trì, chia nhỏ dự án** hiệu quả hơn.

**Các loại Module:**

| Loại Module             | Mô tả                   | Ví dụ                        |
| ----------------------- | ----------------------- | ---------------------------- |
| **Built-in Modules**    | Có sẵn trong Node.js    | `fs`, `http`, `path`, `os`   |
| **Local Modules**       | Tự tạo trong file riêng | `./math.js`, `./module`      |
| **Third-Party Modules** | Cài từ npm              | `express`, `axios`, `lodash` |

**Cách sử dụng:**

```js
// Dùng require hoặc import
const fs = require('fs');
import myFunc from './myModule.js';
```

**Cách tạo module:**

```js
// Cách 1: CommonJS
module.exports = function() { ... };

// Cách 2: ES6 Modules
export default function() { ... };
```

📦 **Package là gì?**

- Là một **tập hợp nhiều module** được đóng gói lại, có thể cài đặt qua `npm`.
    
- Package thường gồm:
    
    - Mã nguồn JavaScript
        
    - File `package.json` (chứa metadata, dependencies, scripts)
        
    - Dependencies khác

**Ứng dụng:**

- Xây dựng web (VD: `express`)
    
- Kết nối CSDL (VD: `mongoose`, `mysql2`)
    
- Xử lý API (VD: `axios`)
    
- Hỗ trợ lập trình (VD: `nodemon`)
    
- Bảo mật (VD: `helmet`, `jsonwebtoken`)

**Cách sử dụng:**

```bash
npm install package-name
```

```js
const express = require('express');
```

| **Trường**          | **Ý nghĩa**                                              |
| ------------------- | -------------------------------------------------------- |
| `"name"`            | Tên dự án (viết thường, không dấu cách)                  |
| `"version"`         | Phiên bản (chuẩn `major.minor.patch`)                    |
| `"description"`     | Mô tả ngắn về dự án                                      |
| `"main"`            | File chính để chạy (thường là `index.js`)                |
| `"scripts"`         | Định nghĩa các câu lệnh (ví dụ: `npm start`, `npm test`) |
| `"dependencies"`    | Package cần thiết khi chạy ứng dụng                      |
| `"devDependencies"` | Package chỉ dùng khi phát triển (test, build, lint,...)  |
| `"author"`          | Tác giả của dự án                                        |
| `"license"`         | Giấy phép sử dụng mã nguồn                               |

|**Loại**|**Dùng khi nào?**|
|---|---|
|`dependencies`|Dùng khi ứng dụng thực tế cần package đó để chạy|
|`devDependencies`|Chỉ dùng trong quá trình phát triển (test, build, không ảnh hưởng khi chạy)|

| **Tiêu chí**                    | **Module 🧩**                                                           | **Package 📦**                                                   |
| ------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Định nghĩa**                  | File hoặc thư mục chứa code, có thể `require` hoặc `import`.            | Tập hợp các module đóng gói lại, có thể cài qua `npm`.           |
| **Nơi lưu trữ**                 | Nằm trong dự án (local) hoặc là built-in module (có sẵn trong Node.js). | Lưu trên `npm registry`, cài vào thư mục `node_modules`.         |
| **Ví dụ**                       | `fs`, `http`, `./math.js` (module tự tạo)                               | `express`, `axios`, `lodash` (cài bằng npm)                      |
| **Cách sử dụng**                | `require('./module')` hoặc `import`                                     | `require('package-name')` sau khi cài `npm install package-name` |
| **Cách tạo**                    | Dùng `module.exports` hoặc `export` (ES6)                               | Có `package.json` chứa metadata và dependencies                  |
| **Có chứa nhiều module không?** | ❌ Không, chỉ là một file/thư mục đơn lẻ                                 | ✅ Có, thường chứa nhiều module con                               |

---
# Các mô hình kiến trúc phổ biến trong backend

| Mô hình                             | Mô tả                                          | Ưu điểm                  | Nhược điểm                       | Phù hợp với                         |
| ----------------------------------- | ---------------------------------------------- | ------------------------ | -------------------------------- | ----------------------------------- |
| **MVC** (Model - View - Controller) | Phân chia logic thành 3 phần rõ ràng           | Dễ tổ chức, dễ mở rộng   | Có thể rối nếu project lớn       | Web app, REST API                   |
| **MVVM** (Model - View - ViewModel) | ViewModel xử lý logic giữa Model và View       | Tốt cho frontend binding | Ít dùng trong Node.js backend    | App frontend (React, Angular)       |
| **Clean Architecture**              | Tách biệt domain, use case, adapter, framework | Cực kỳ rõ ràng, dễ test  | Cấu trúc phức tạp hơn MVC        | Dự án lớn, cần maintain lâu dài     |
| **Hexagonal (Ports & Adapters)**    | Mọi tương tác đều qua "cổng" (interface)       | Dễ thay đổi hệ thống     | Yêu cầu hiểu sâu về thiết kế     | Microservices, hệ thống phức tạp    |
| **Layered Architecture**            | Chia theo lớp: Controller → Service → DAO      | Phân tách logic dễ test  | Nếu không rõ ràng, dễ bị rối lớp | Dự án có nhiều tầng logic nghiệp vụ |

---
# Các file không nên push lên Git

Dưới đây là **tổng hợp chi tiết các loại file và thư mục KHÔNG nên push lên Git** và cần được đưa vào file `.gitignore` để:

✅ Bảo mật thông tin  
✅ Tránh xung đột môi trường  
✅ Giữ repo sạch và gọn

Luôn **viết file `.gitignore` ngay từ đầu dự án** để:

- Tránh lộ thông tin nhạy cảm
    
- Không upload file nặng/thừa
    
- Giữ repo sạch, dễ chia sẻ cho team

---
## 📁 1. File chứa thông tin nhạy cảm

| Loại file           | Mô tả                                                         | Ví dụ                                   |
| ------------------- | ------------------------------------------------------------- | --------------------------------------- |
| `.env`              | Chứa biến môi trường (API key, DB password, JWT secret, v.v.) | `.env`, `.env.local`, `.env.production` |
| File config cá nhân | Tùy chỉnh cá nhân máy bạn                                     | `config.local.json`, `settings.py`      |

---
## 📦 2. Thư mục phụ thuộc (dependencies)

| Loại           | Mô tả                                                                          | Ví dụ           |
| -------------- | ------------------------------------------------------------------------------ | --------------- |
| `node_modules` | Chứa package cài qua npm/yarn. Rất nặng và có thể cài lại bằng `package.json`. | `node_modules/` |
| `vendor` (PHP) | Tương tự `node_modules` nhưng dành cho Composer trong PHP.                     | `vendor/`       |

---
## 🗃 3. File build, log, cache, tạm thời

| Loại file    | Mô tả                                                          | Ví dụ                                   |
| ------------ | -------------------------------------------------------------- | --------------------------------------- |
| Build output | Các file được tạo tự động khi build, không cần version control | `dist/`, `build/`, `out/`               |
| File log     | Ghi log trong lúc chạy                                         | `*.log`, `logs/`                        |
| Cache        | Tệp bộ nhớ tạm, có thể gây lỗi nếu chia sẻ                     | `.cache/`, `.next/`, `.turbo/`, `*.tmp` |

---
## 🧪 4. File test, debug, hệ điều hành

| Loại            | Mô tả                                | Ví dụ                                                         |
| --------------- | ------------------------------------ | ------------------------------------------------------------- |
| Test temp file  | File sinh ra khi test hoặc debugging | `coverage/`, `.nyc_output/`                                   |
| File tạm của OS | Hệ điều hành tự tạo khi mở/sửa file  | `.DS_Store` (macOS), `Thumbs.db` (Windows), `~$filename.docx` |

---
## 🛠 5. IDE / Editor

| Loại                                 | Mô tả                                   | Ví dụ                          |
| ------------------------------------ | --------------------------------------- | ------------------------------ |
| VSCode                               | Tệp cấu hình cá nhân, không cần chia sẻ | `.vscode/`                     |
| JetBrains (WebStorm, IntelliJ, etc.) | Thư mục cấu hình project cá nhân        | `.idea/`                       |
| Sublime, Notepad++, ...              | Tệp backup tạm thời                     | `*.sublime-workspace`, `*.bak` |

---
## 📄 Mẫu `.gitignore` cho dự án Node.js

```js
# Node modules
node_modules/

# Logs
logs/
*.log

# Environment variables
.env*
!.env.example

# Build output
dist/
build/
out/

# OS
.DS_Store
Thumbs.db

# IDEs
.vscode/
.idea/

# Test
coverage/
*.test.js

# Cache
.cache/
.next/
.nyc_output/
```

---
# Vấn đề xảy ra khi có nhiều người dùng sử dụng web đồng thời.

## ✅ 1. Những thao tác _không gây vấn đề_ khi có nhiều người dùng cùng lúc:

- **Đọc dữ liệu**: ví dụ như xem sản phẩm, bài viết, hình ảnh, thông tin tài khoản, v.v.
    
- **Request GET**: vì chỉ lấy dữ liệu, không thay đổi gì trên server.
    
- **Xử lý backend độc lập từng request**: mỗi người dùng có "bản sao xử lý riêng", không chồng chéo.
    
- **Web server & Database hiện đại** (như Node.js, Nginx, MongoDB, MySQL) đều **hỗ trợ xử lý đồng thời nhiều request song song**.
    
- Backend thường dùng **non-blocking I/O** hoặc **multi-thread** nên có thể tiếp nhận hàng trăm/thậm chí ngàn request cùng lúc.
    

---

## ⚠️ **2. Những thao tác _có thể gây vấn đề_ nếu không xử lý đúng:**

- **Ghi dữ liệu (write)**: ví dụ như đặt hàng, cập nhật tồn kho, thay đổi điểm, cập nhật hồ sơ, v.v.
    
- **Cùng lúc nhiều người ghi vào cùng 1 tài nguyên (record)** → dễ gây xung đột hoặc ghi sai.
    
- **Giao dịch cần tính đúng (tiền, hàng, lượt like...)** → cần:
    
    - **Transaction** (ACID trong SQL, MongoDB v4+)
        
    - **Locking** hoặc kiểm tra trước khi ghi
        
    - **Hàng đợi xử lý (queue)** để đảm bảo thứ tự
        
- **Ví dụ lỗi phổ biến**: hai người cùng đặt mua sản phẩm cuối cùng -> nếu không có kiểm tra tồn kho đúng cách -> hệ thống có thể "bán dư".

---
# Data Handling

## ORM

ORM (Object-Relational Mapping) là một kỹ thuật giúp lập trình viên làm việc với cơ sở dữ liệu bằng cách sử dụng các đối tượng trong ngôn ngữ lập trình thay vì truy vấn SQL thuần. ORM tự động ánh xạ (map) bảng trong database với các class hoặc object trong code, giúp thao tác dữ liệu dễ dàng hơn.

### So sánh khi có ORM và không có ORM

| Tiêu chí          | Không dùng ORM (SQL thuần)                              | Dùng ORM                                      |
|------------------|------------------------------------------------------|---------------------------------------------|
| **Cách viết truy vấn** | Viết SQL trực tiếp (`SELECT * FROM users WHERE id = 1`) | Dùng phương thức của ORM (`User.findByPk(1)`) |
| **Tốc độ**        | Nhanh hơn vì không có lớp trung gian                | Chậm hơn do phải xử lý ánh xạ đối tượng        |
| **Tính bảo mật**  | Dễ bị SQL Injection nếu không kiểm soát tốt         | Hạn chế SQL Injection do tự động escape dữ liệu |
| **Tính linh hoạt** | Phải viết nhiều SQL thủ công khi thay đổi DB         | Dễ bảo trì, có thể đổi DB mà không cần viết lại nhiều code |
| **Khả năng bảo trì** | Phức tạp khi có nhiều bảng                         | Dễ dàng hơn nhờ tổ chức code theo mô hình hướng đối tượng |
| **Học tập & triển khai** | Dễ học nếu biết SQL                          | Cần học cú pháp riêng của ORM                 |
✅ **Nên dùng ORM nếu:**

- Muốn code dễ đọc, dễ bảo trì
    
- Làm việc với hệ thống lớn, có nhiều bảng
    
- Muốn tránh lỗi SQL Injection và tối ưu thời gian phát triển
    

❌ **Không nên dùng ORM nếu:**

- Ứng dụng yêu cầu hiệu suất cực cao
    
- Cần tối ưu truy vấn phức tạp mà ORM khó xử lý
    
- Làm việc với database nhỏ, đơn giản

## **Sequelize ORM**

Sequelize là một ORM mạnh mẽ hỗ trợ MySQL, PostgreSQL, SQLite, và MSSQL. Nó giúp bạn làm việc với cơ sở dữ liệu thông qua mô hình **Object-Relational Mapping (ORM)** thay vì viết truy vấn SQL thủ công.

### Install

```
npm install sequelize mysql2
```

### Setting sequelize

Tạo file `config/database.js` để cấu hình kết nối:

```javascript
const { Sequelize } = require("sequelize");

const sequelize = new Sequelize("dbname", "username", "password", {
  host: "localhost",
  dialect: "mysql", // Hoặc 'postgres', 'sqlite', 'mssql'
});

module.exports = sequelize;
```

Tạo thư mục `models/` và file `models/User.js`:

```javascript
const { DataTypes } = require("sequelize");
const sequelize = require("../config/database");

const User = sequelize.define("User", {
  id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true },
  name: { type: DataTypes.STRING, allowNull: false },
  email: { type: DataTypes.STRING, unique: true, allowNull: false },
});

module.exports = User;
```

Trong file entry point

```javascript
const sequelize = require("./config/database");
const User = require("./models/User");

sequelize.sync({ force: false }) // { force: true } sẽ xóa bảng cũ
  .then(() => console.log("Database & tables created!"))
  .catch(err => console.error("Error syncing database:", err));
```

CRUD API với Sequelize, Tạo `controllers/userController.js`:

```javascript
const User = require("../models/User");

// Lấy danh sách User
exports.getAllUsers = async (req, res) => {
  const users = await User.findAll();
  res.json(users);
};

// Thêm User mới
exports.createUser = async (req, res) => {
  const { name, email } = req.body;
  const user = await User.create({ name, email });
  res.json(user);
};
```

## **Knex.js**

Knex.js là một Query Builder mạnh mẽ, phù hợp nếu bạn muốn linh hoạt hơn và tránh sự phức tạp của ORM.

### Install

```
npm install knex mysql2
npx knex init
```

Lệnh `npx knex init` sẽ tạo file `knexfile.js`, chỉnh sửa nội dung:

```javascript
module.exports = {
  development: {
    client: "mysql2",
    connection: {
      host: "localhost",
      user: "root",
      password: "password",
      database: "dbname",
    },
  },
};
```

### Tạo Migration (Lược đồ Database)

```
npx knex migrate:make create_users_table
```

Sửa file `migrations/{timestamp}_create_users_table.js`:

```javascript
exports.up = function(knex) {
  return knex.schema.createTable("users", (table) => {
    table.increments("id").primary();
    table.string("name").notNullable();
    table.string("email").unique().notNullable();
  });
};

exports.down = function(knex) {
  return knex.schema.dropTable("users");
};
```

Chạy migration:

```
npx knex migrate:latest
```

### **CRUD API với Knex.js**

Tạo `models/userModel.js`:

```javascript
const knex = require("knex")(require("../knexfile").development);

exports.getAllUsers = () => knex("users").select("*");

exports.createUser = (user) => knex("users").insert(user);
```

Tạo `controllers/userController.js`:

```javascript
const User = require("../models/userModel");

exports.getAllUsers = async (req, res) => {
  const users = await User.getAllUsers();
  res.json(users);
};

exports.createUser = async (req, res) => {
  const { name, email } = req.body;
  const user = await User.createUser({ name, email });
  res.json(user);
};
```

## So sánh Sequelize vs. Knex.js

| Tiêu chí            | Sequelize ORM                               | Knex.js                                     |
|--------------------|-------------------------------------------|--------------------------------------------|
| **Cách hoạt động**  | ORM - Tương tác với DB bằng Object        | Query Builder - Viết SQL linh hoạt         |
| **Học dễ hay khó?** | Dễ, code trực quan                        | Cần biết SQL để tận dụng tối đa            |
| **Mức độ kiểm soát** | Tự động xử lý nhiều thứ                   | Kiểm soát cao hơn, tùy chỉnh dễ            |
| **Hiệu năng**       | Tốt nhưng đôi khi nặng                     | Nhẹ và nhanh hơn                           |
| **Dùng khi nào?**   | Nếu muốn code nhanh, dễ bảo trì           | Khi cần tối ưu hiệu năng, linh hoạt        |
## Redis

Redis (Remote Dictionary Server) là một **cơ sở dữ liệu NoSQL dạng key-value** hoạt động trên bộ nhớ (in-memory), giúp lưu trữ và truy xuất dữ liệu với tốc độ cực nhanh. Redis thường được sử dụng để:

- **Lưu cache** nhằm giảm tải cho database chính.
    
- **Lưu session** khi xác thực người dùng.
    
- **Hàng đợi (Queue)** để xử lý công việc bất đồng bộ.
    
- **Pub/Sub** cho các hệ thống thông báo thời gian thực.

### Cài đặt trên Linux (Ubuntu)

```
sudo apt update
sudo apt install redis
```

Kiểm tra Redis đang chạy:

```
redis-server --version
redis-cli ping
```
Nếu nhận được phản hồi `"PONG"`, Redis đã hoạt động.

### Cài đặt trên Windows (WSL hoặc Docker)

Redis không hỗ trợ trực tiếp trên Windows, nhưng có thể chạy bằng Docker:

```
docker run --name redis -d -p 6379:6379 redis
```

## Cách sử dụng Redis trong dự án Backend với Node.js

### Install

```
npm install redis
```

### Kết nối Redis trong Node.js

```javascript
const redis = require('redis');

const client = redis.createClient({
  socket: {
    host: 'localhost',
    port: 6379
  }
});

client.connect()
  .then(() => console.log('Redis connected'))
  .catch(err => console.error('Redis connection error:', err));
```

## Ứng dụng thực tế Redis trong Backend

### Lưu cache để giảm tải database

Giả sử bạn có API lấy danh sách người dùng từ MySQL:

```javascript
const express = require('express');
const mysql = require('mysql2/promise');
const redis = require('redis');

const app = express();
const client = redis.createClient();
client.connect();

// Kết nối MySQL
const db = mysql.createPool({
  host: 'localhost',
  user: 'root',
  password: '',
  database: 'test'
});

app.get('/users', async (req, res) => {
  const cacheData = await client.get('users'); // Kiểm tra cache

  if (cacheData) {
    console.log('Fetching from cache');
    return res.json(JSON.parse(cacheData));
  }

  console.log('Fetching from database');
  const [rows] = await db.query('SELECT * FROM users');
  await client.setEx('users', 300, JSON.stringify(rows)); // Lưu cache trong 5 phút (300s)

  res.json(rows);
});

app.listen(3000, () => console.log('Server is running on port 3000'));
```
👉 **Tăng tốc API vì không phải query MySQL mỗi lần request.**

### **Lưu session người dùng**

Dùng Redis để lưu session thay vì Memory Store mặc định:

```
npm install express-session connect-redis
```

```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default;

app.use(session({
  store: new RedisStore({ client }),
  secret: 'mysecret',
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, maxAge: 60000 }
}));
```

👉 **Giữ session đăng nhập ngay cả khi server restart.**

Bên cạnh các chức năng trên còn có: 

- Pub/Sub để gửi thông báo real-time, thông báo hệ thống và giữa các service.
- Hàng đợi công việc (Queue): **Dùng trong email, xử lý dữ liệu lớn.**


---
## Những lưu ý

- **Không bao giờ "tắt kết nối database" bằng tay trong quá trình server đang chạy.**
    
- Khi **dự án backend dừng lại (như bấm Ctrl+C, hoặc app bị crash, hoặc bị kill)** thì người ta mới **ngắt kết nối database** – lúc đó sẽ gọi hàm `.close()` hoặc `.end()` tùy vào thư viện kết nối.

🧠 **Vậy trong thực tế người ta làm gì?**

1. Kết nối một lần khi khởi động server

2. Giữ kết nối suốt vòng đời server
	- Kết nối **duy trì liên tục**, không đóng lại sau mỗi query.
	    
	- Nếu dùng **connection pool**, hệ thống sẽ tự quản lý mở/tái sử dụng/đóng connection khi cần.

3. Đóng kết nối khi server chuẩn bị tắt

**❓Tại sao không đóng kết nối sau mỗi query?**

- Vì **chi phí mở lại kết nối rất cao** (đặc biệt với các database như MySQL hoặc PostgreSQL).
    
- Thay vào đó, ta sử dụng:
    
    - **Connection Pool** với MySQL (`mysql2`, `knex`, `sequelize`)
        
    - **Singleton Connection** hoặc **Connection Pool** với MongoDB (Mongoose/MongoClient)


❓ **Tóm gọn câu hỏi lại:**

> Khi **tắt server (Node.js)** thì **có cần thiết phải gọi `.close()` / `.end()` để đóng kết nối database không**, hay server tự xử lý luôn rồi?

👉 Không bắt buộc phải gọi hàm đóng kết nối database, vì khi Node.js process kết thúc, hệ điều hành sẽ giải phóng tất cả tài nguyên (RAM, socket, kết nối mạng) – bao gồm luôn kết nối tới database.

👉 Tuy nhiên, trong dự án thực tế (production), người ta vẫn thường chủ động gọi `close()`/`end()` để:

1. Giải phóng tài nguyên một cách gọn gàng, đúng chuẩn.
    
2. Đảm bảo các thao tác chưa hoàn tất được xử lý (như ghi log, flush cache, hoàn tất transaction...).
    
3. Giảm rủi ro "treo process" do các kết nối còn mở.
    
4. Tuân thủ quy tắc "graceful shutdown" trong devops.

| Tình huống               | Có vấn đề gì không?                                                                                             |
| ------------------------ | --------------------------------------------------------------------------------------------------------------- |
| **Dev (local)**          | Không sao cả. Node.js tắt là mọi kết nối bị kill.                                                               |
| **Production (thực tế)** | Có thể xảy ra vấn đề: mất dữ liệu, log chưa được ghi, pool không được giải phóng, Docker container không clean. |
| **Server có load cao**   | Dễ dẫn tới **rò rỉ kết nối (connection leak)** nếu không đóng đúng cách.                                        |

**🔧 Ví dụ "đúng chuẩn" trong thực tế:**

```js
// MongoDB (Mongoose)
process.on('SIGINT', async () => {
  await mongoose.connection.close(); // Chủ động đóng kết nối
  console.log('MongoDB disconnected on app termination');
  process.exit(0);
});

// MySQL (mysql2 pool)
process.on('SIGINT', () => {
  pool.end(err => {
    if (err) return console.error(err);
    console.log('MySQL pool closed');
    process.exit(0);
  });
});
```

---
## Quản lý kết nối MongoDB

## 🔍 **1. Singleton Connection là gì?**

- **Singleton Connection** nghĩa là **tạo kết nối MongoDB chỉ một lần duy nhất**, rồi **tái sử dụng lại** ở bất kỳ nơi nào trong dự án.
    
- Được dùng phổ biến với **Mongoose**, thường dùng khi:
    
    - Dự án **dùng 1 database duy nhất**.
        
    - Đơn giản, dễ triển khai.

### ✅ Ưu điểm:

- Dễ dùng, dễ setup.
    
- Ít rủi ro kết nối dư thừa.
    
- Thích hợp với phần lớn dự án nhỏ - vừa.

### ❌ Nhược điểm:

- Không linh hoạt nếu bạn cần kết nối nhiều database.
    
- Không phù hợp nếu tách `multi-tenant` (nhiều khách hàng với nhiều DB khác nhau).

**🧪 Ví dụ: Singleton Connection với Mongoose**

```js
// db.js
const mongoose = require('mongoose');

const connectMongo = async () => {
  if (mongoose.connection.readyState === 0) {
    await mongoose.connect(process.env.MONGO_URI);
    console.log('✅ MongoDB connected');
  }
};

module.exports = connectMongo;
```

```js
// server.js
const connectMongo = require('./db');
connectMongo(); // kết nối một lần duy nhất
```

---
## 🔄 **2. Connection Pool là gì?**

- Là cách tạo ra **một nhóm (pool) các kết nối sẵn có**, và MongoDB sẽ **tự động quản lý việc tái sử dụng kết nối** mỗi khi bạn query.
    
- Dùng phổ biến với **MongoDB Native Driver (`mongodb`)**, **hoặc khi bạn dùng nhiều DB, hoặc cần custom cao.**

### ✅ Ưu điểm:

- **Hiệu năng cao** khi có nhiều truy vấn đồng thời.
    
- **Dễ scale**, linh hoạt hơn khi dùng nhiều DB (multi-tenant).
    
- Có thể custom pool size, timeout, v.v.

### ❌ Nhược điểm:

- Phức tạp hơn.
    
- Không cần thiết nếu dự án nhỏ chỉ dùng một DB.

**⚙️ Ví dụ: Connection Pool với MongoClient (Native MongoDB)**

```js
// db.js
const { MongoClient } = require('mongodb');

let client;

const connectMongo = async () => {
  if (!client) {
    client = new MongoClient(process.env.MONGO_URI, {
      maxPoolSize: 10, // default là 100
      useUnifiedTopology: true
    });
    await client.connect();
    console.log('✅ MongoDB connected with connection pool');
  }
  return client.db('your_db_name'); // trả về db instance
};

module.exports = connectMongo;
```

```js
// controller.js
const connectMongo = require('./db');

const getUsers = async (req, res) => {
  const db = await connectMongo();
  const users = await db.collection('users').find().toArray();
  res.json(users);
};
```

| Tiêu chí                | Singleton (Mongoose)     | Connection Pool (MongoClient)         |
| ----------------------- | ------------------------ | ------------------------------------- |
| Tạo kết nối             | Một lần duy nhất         | Một pool nhiều kết nối                |
| Thư viện                | `mongoose`               | `mongodb` (MongoClient)               |
| Dễ dùng                 | ✅ Rất dễ                 | ❌ Cần setup kỹ hơn                    |
| Đa DB (multi-tenant)    | ❌ Không phù hợp          | ✅ Dễ quản lý nhiều DB                 |
| Quản lý connection pool | Không cần (ẩn bên trong) | Có thể cấu hình pool size, timeout... |
| Dự án phù hợp           | Nhỏ đến vừa              | Lớn, nhiều truy vấn, cần custom cao   |

---
## Dùng mongoose

1. Nếu bạn cần làm việc với MongoDB dễ dàng và nhanh chóng → Dùng `Mongoose`

Lý do:

- Mongoose hỗ trợ **Schema**, **Model**, **Validation**, **Middleware** rất mạnh.
    
- Cú pháp CRUD gọn gàng như `Model.find()`, `Model.save()`…
    
- Có thể setup Singleton dễ dàng (1 connection duy nhất).
    
- Rất phù hợp với:
    
    - CRUD APIs
        
    - Backend cơ bản đến trung bình
        
    - Dự án học tập, MVP, hoặc web startup giai đoạn đầu

```js
const User = mongoose.model('User', new mongoose.Schema({ name: String }));
await User.find({ name: 'Alice' });
```

2. Nếu bạn cần hiệu năng cao, kiểm soát chi tiết, hoặc multi-tenant → Dùng `MongoClient`

Lý do:

- **Không bị ràng buộc Schema** → linh hoạt nếu bạn lưu dữ liệu dạng dynamic hoặc lạ.
    
- **Connection Pool có thể cấu hình rõ ràng:** `maxPoolSize`, `socketTimeoutMS`, `minPoolSize`, v.v.
    
- **Thích hợp với hệ thống lớn** (gọi hàng nghìn query/phút).
    
- Có thể tạo nhiều kết nối MongoClient (nhiều database khác nhau).
    
- Nhẹ hơn (vì không có layer ODM như Mongoose).

```js
const client = new MongoClient(DB_URI);
await client.connect();
const users = await client.db('yourDB').collection('users').find().toArray();
```


| Trường hợp dự án của bạn là...                       | Nên dùng gì?      |
| ---------------------------------------------------- | ----------------- |
| CRUD đơn giản, cần schema rõ ràng, phát triển nhanh  | ✅ **Mongoose**    |
| Muốn tối ưu kết nối, kiểm soát chi tiết kết nối      | ✅ **MongoClient** |
| Dự án nhỏ hoặc vừa, làm web app đơn giản             | ✅ **Mongoose**    |
| Hệ thống lớn, microservices, nhiều database động     | ✅ **MongoClient** |
| Muốn có model giống ORM như Sequelize/Prisma         | ✅ **Mongoose**    |
| Cần custom sâu connection pool, retry logic, metrics | ✅ **MongoClient** |

---
## ORM - ODM

| Thuật ngữ | Viết tắt của              | Dùng cho                   | Vai trò                                                           |
| --------- | ------------------------- | -------------------------- | ----------------------------------------------------------------- |
| **ORM**   | Object-Relational Mapping | SQL (MySQL, PostgreSQL...) | Map object ↔ bảng (table) trong cơ sở dữ liệu quan hệ             |
| **ODM**   | Object-Document Mapping   | NoSQL (MongoDB)            | Map object ↔ document trong cơ sở dữ liệu dạng tài liệu (MongoDB) |

**Định nghĩa**

| Thuật ngữ | Viết tắt của              | Dùng cho CSDL                                     | Mô hình dữ liệu         | Chức năng chính                              |
| --------- | ------------------------- | ------------------------------------------------- | ----------------------- | -------------------------------------------- |
| **ORM**   | Object-Relational Mapping | Cơ sở dữ liệu quan hệ (SQL) như MySQL, PostgreSQL | Bảng (table), cột, hàng | Map Object (trong code) ↔ bảng dữ liệu       |
| **ODM**   | Object-Document Mapping   | Cơ sở dữ liệu NoSQL (Document-based) như MongoDB  | Document (JSON-like)    | Map Object (trong code) ↔ document (MongoDB) |

**Sự khác biệt chính**

| Tiêu chí                  | ORM                              | ODM                                          |
| ------------------------- | -------------------------------- | -------------------------------------------- |
| Dùng cho CSDL             | SQL (MySQL, PostgreSQL, SQLite…) | NoSQL (MongoDB…)                             |
| Kiểu dữ liệu              | Quan hệ (table-based)            | Document-based (JSON)                        |
| Cấu trúc dữ liệu          | Rất chặt (schema cố định)        | Linh hoạt (schema động/tuỳ chọn)             |
| Hỗ trợ quan hệ (relation) | Rất tốt (1-1, 1-n, n-n)          | Phải xử lý thủ công hoặc bằng cách embed/ref |
| Ngôn ngữ Query            | SQL / abstracted SQL             | MongoDB query language                       |
| Performance khi scale     | Tốt khi dữ liệu quan hệ phức tạp | Tốt khi dữ liệu dạng tài liệu lớn            |
| Dễ thay đổi cấu trúc      | Khó hơn, phải migrate schema     | Dễ hơn, có thể linh hoạt thêm field          |

**Ví dụ cụ thể**

**ORM với Sequelize (MySQL):**

```js
const User = sequelize.define('User', {
  name: Sequelize.STRING,
  age: Sequelize.INTEGER
});

await User.create({ name: 'Alice', age: 22 });
const users = await User.findAll({ where: { age: 22 } });
```


**ODM với Mongoose (MongoDB):**

```js
// Định nghĩa schema
const UserSchema = new mongoose.Schema({
  name: String,
  age: Number
});

// Tạo model
const User = mongoose.model('User', UserSchema);

// Tạo user mới
const user = new User({ name: 'Alice', age: 22 });
await user.save();

// Tìm user
const found = await User.findOne({ name: 'Alice' });
```

**Ưu - nhược điểm:**

|Loại|Ưu điểm|Nhược điểm|
|---|---|---|
|ORM|- Code ngắn gọn, dễ đọc  <br>- Tự động map dữ liệu SQL ↔ object  <br>- Quản lý quan hệ dễ|- Phức tạp khi schema thay đổi  <br>- Có thể gây performance issue nếu dùng sai|
|ODM|- Linh hoạt với schema  <br>- Dễ scale theo chiều ngang  <br>- Phù hợp dữ liệu JSON|- Không hỗ trợ tốt các mối quan hệ phức tạp  <br>- Validation phải custom kỹ hơn|

**Một số thư viện phổ biến**

| Loại | Tên thư viện    | CSDL hỗ trợ                | Ngôn ngữ |
| ---- | --------------- | -------------------------- | -------- |
| ORM  | Sequelize       | MySQL, PostgreSQL          | JS       |
| ORM  | Prisma          | MySQL, PostgreSQL, MongoDB | TS/JS    |
| ORM  | TypeORM         | MySQL, PostgreSQL          | TS       |
| ORM  | Hibernate       | Hầu hết SQL                | Java     |
| ORM  | EntityFramework | SQL Server, SQLite         | C#       |
| ODM  | Mongoose        | MongoDB                    | JS       |
| ODM  | Typegoose       | MongoDB                    | TS       |
| ODM  | Morphia         | MongoDB                    | Java     |

**Khi nào dùng cái nào?**

|Tình huống|Nên dùng gì|
|---|---|
|Dữ liệu có mối quan hệ phức tạp|✅ ORM (SQL)|
|Dữ liệu dạng JSON hoặc không cố định|✅ ODM (NoSQL)|
|Dự án CRUD đơn giản, startup|✅ Mongoose (ODM)|
|Hệ thống kế toán, ngân hàng|✅ ORM|
|Hệ thống thu thập log, IOT, tracking|✅ ODM|

---
## Schema và Model

| Tiêu chí  | Schema                                  | Model                                 |
| --------- | --------------------------------------- | ------------------------------------- |
| Khái niệm | File cấu hình tổng                      | Định nghĩa cấu trúc bảng trong DB     |
| Tên file  | `schema.prisma`                         | Không có file riêng, nằm trong schema |
| Vai trò   | Quản lý datasource + generator + models | Miêu tả dữ liệu/bảng                  |
| Tác dụng  | Điều khiển toàn Prisma, ORM, ODM        | Sinh bảng + sinh API query            |

---
## Vấn đề query tuần tự và query với join khi lấy data từ nhiều bảng

|Cách|Mô tả|Ví dụ|
|---|---|---|
|**JOIN qua tham chiếu** (`populate` hoặc `$lookup`)|Query 1 lần, lấy dữ liệu liên kết từ nhiều collection|`products -> books -> categories`|
|**Query tuần tự** (query lồng nhau)|Query từng cái 1 rồi lấy field để query tiếp|query products → lấy book_id → query books → query category|

**⚡ So sánh hiệu năng – cái nào tối ưu hơn?**

| Tiêu chí                     | JOIN (`populate`, `$lookup`)    | Query tuần tự nhiều lần                  |
| ---------------------------- | ------------------------------- | ---------------------------------------- |
| **Số lần round-trip DB**     | ✅ Ít hơn (1 query)              | ❌ Nhiều lần (N query)                    |
| **Tốc độ tổng**              | ✅ Nhanh hơn                     | ❌ Chậm do chờ từng query                 |
| **Tối ưu code**              | ✅ Gọn gàng                      | ❌ Rối và khó maintain                    |
| **Hiệu năng khi data nhiều** | ✅ $lookup rất mạnh              | ❌ rất chậm                               |
| **Độ phức tạp**              | Cao hơn chút nếu join nhiều cấp | Thấp                                     |
| **Tải mạng**                 | ✅ ít hơn                        | ❌ nhiều request hơn có thể gây tắc nghẽn |

✅ **Kết luận nhanh**: **JOIN bằng `$lookup` hoặc `populate` luôn tối ưu hơn** so với query tuần tự nhiều lần.  
➡️ **Nếu là backend chuẩn: nên dùng `$lookup` trong aggregation** vì **mạnh + nhanh + linh hoạt**.

**🧠 Trường hợp nên chọn mỗi cách**

| Dự án thực tế  | Cách được dùng                                  |
| -------------- | ----------------------------------------------- |
| E-commerce     | `$lookup` để join products + category + reviews |
| Social network | `$lookup` join posts + user info                |
| Booking system | `$lookup` join bookings + user + room           |
| Fintech        | join transactions + accounts                    |
| CMS hoặc Blog  | join bài viết + author                          |

**📌 "N+1 Query Problem" – lý do tránh query tuần tự**

Đây là lỗi phổ biến khi viết backend non-optimized:

> Ví dụ: lấy 100 products → với mỗi product lại query 1 lần lấy book → tổng 101 query ⇒ chậm cực kỳ.

✅ Giải pháp chuẩn backend: **JOIN 1 lần bằng `$lookup`**

```javascript
db.products.aggregate([
  { $lookup: { from: "books", localField: "book_id", foreignField: "_id", as: "book" } }
])
```

---
# Error Handling

## Các loại lỗi phổ biến trong Backend

1. **Lỗi từ client (400 - 499)**: Do dữ liệu đầu vào không hợp lệ hoặc quyền truy cập bị từ chối.
2. **Lỗi từ server (500 - 599)**: Do lỗi logic trong mã nguồn, kết nối database thất bại, hoặc lỗi ngoại lệ.
3. **Lỗi bên thứ ba**: Gọi API bên ngoài thất bại, mất kết nối.

## Cách xử lý lỗi phổ biến trong Express.js

### a) Thêm middleware xử lý lỗi ở file entry point

```javascript
const express = require('express');
const app = express();

// Route cố tình gây lỗi
app.get('/error', (req, res, next) => {
    const err = new Error("Đây là lỗi từ server!");
    err.status = 500;
    next(err); // Chuyển lỗi đến middleware xử lý lỗi
});

// Middleware xử lý lỗi chung
app.use((err, req, res, next) => {
    console.error(err.stack); // Log lỗi ra console
    res.status(err.status || 500).json({
        message: err.message || "Đã xảy ra lỗi trên server!"
    });
});

app.listen(3000, () => {
    console.log("Server chạy trên cổng 3000");
});
```

- Bất kỳ lỗi nào xảy ra trong các route hoặc middleware trước đó sẽ được middleware này bắt lại.
- Dùng `next(err)` để đẩy lỗi sang middleware xử lý lỗi.
- `err.stack` giúp log chi tiết lỗi trong quá trình phát triển.

Gọi `next(err)`: Express sẽ tự động **bỏ qua tất cả middleware không phải middleware xử lý lỗi** và tìm middleware có **4 tham số** (`(err, req, res, next)`) để xử lý.

**Ví dụ đầy đủ**

Luồng xử lý

1. `Route` nhận request và gọi tới `controller`
    
2. `Controller` thực hiện logic → có thể bị lỗi (gọi DB, logic sai, ...)
    
3. Nếu lỗi, gọi `next(err)` để đẩy lỗi vào **error-handling middleware**
    
4. Middleware `errorHandler` bắt lỗi, xử lý và trả response


📄 `routes/user.route.js`

```js
const express = require('express');
const router = express.Router();
const userController = require('../controllers/user.controller');

// Route ví dụ
router.get('/profile/:id', userController.getUserProfile);

module.exports = router;
```

📄 `controllers/user.controller.js`

```js
// Controller có thể bị lỗi khi truy xuất DB
const getUserProfile = async (req, res, next) => {
  try {
    const userId = req.params.id;

    // Ví dụ: logic lỗi hoặc DB lỗi
    if (!userId) {
      const err = new Error("User ID is required");
      err.statusCode = 400;
      throw err;
    }

    // Giả lập DB call
    const user = await fakeDBCall(userId); // giả sử có thể lỗi

    if (!user) {
      const err = new Error("User not found");
      err.statusCode = 404;
      throw err;
    }

    res.status(200).json({ user });
  } catch (err) {
    next(err); // đẩy lỗi sang middleware
  }
};

// Giả lập lỗi khi gọi DB
async function fakeDBCall(id) {
  if (id === "error") throw new Error("Database connection failed");
  return { id, name: "Alice" };
}

module.exports = {
  getUserProfile,
};
```

📄 `middlewares/errorHandler.js`

```js
// Middleware xử lý lỗi chung
const errorHandler = (err, req, res, next) => {
  console.error(err); // log ra server

  const statusCode = err.statusCode || 500;
  const message = err.message || "Internal Server Error";

  res.status(statusCode).json({
    success: false,
    message,
  });
};

module.exports = errorHandler;
```

📄 `app.js`

```js
const express = require('express');
const app = express();
const userRoutes = require('./routes/user.route');
const errorHandler = require('./middlewares/errorHandler');

// Middleware xử lý JSON
app.use(express.json());

// Sử dụng route
app.use('/api/users', userRoutes);

// Cuối cùng: Middleware xử lý lỗi
app.use(errorHandler);

module.exports = app;
```

📄 `server.js`

```js
const app = require('./app');

const PORT = 3000;

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### b) Middleware xử lý lỗi 404 khi client truy cập 1 route không tồn tại 

Middleware xử lý lỗi **404 (Not Found)** nên được đặt **sau tất cả route nhưng trước middleware xử lý lỗi chung** trong file entry point

```javascript
// Middleware xử lý lỗi 404 (Không tìm thấy trang)
app.use((req, res, next) => {
    res.status(404).json({ message: "Không tìm thấy trang!" });
});
```


## Xử lý lỗi bất đồng bộ (Async Error Handling) => Dùng `asyncHandler`

### a) Dùng `try...catch`

```javascript
app.get('/async-error', async (req, res, next) => {
    try {
        const data = await someAsyncFunction();
        res.json(data);
    } catch (error) {
        next(error); // Chuyển lỗi đến middleware xử lý
    }
});
```

### b) Tạo wrapper bắt lỗi tự động

```javascript
const asyncHandler = (fn) => (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
};

app.get('/async-error', asyncHandler(async (req, res) => {
    const data = await someAsyncFunction();
    res.json(data);
}));
```

### c) Tạo lớp Error tùy chỉnh (Custom Error Class)

```javascript
class AppError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
    }
}

app.get('/custom-error', (req, res, next) => {
    next(new AppError("Bạn không có quyền truy cập!", 403));
});

// Middleware xử lý lỗi chung
app.use((err, req, res, next) => {
    res.status(err.statusCode || 500).json({
        message: err.message || "Lỗi hệ thống"
    });
});

```

### Middleware bắt lỗi async

Nếu bạn dùng `async/await` nhiều, thì nên dùng thêm một wrapper để tự động bắt lỗi:

```js
// utils/catchAsync.js
module.exports = function (fn) {
  return function (req, res, next) {
    fn(req, res, next).catch(next);
  };
};
```

- Sử dụng:

```js
const catchAsync = require('../utils/catchAsync');

router.get('/profile', catchAsync(async (req, res) => {
  const profile = await UserModel.findById(req.user.id);
  res.json(profile);
}));
```



---

## Xử lý lỗi khi kết nối database (MySQL)

### a) Kết nối MySQL với `createPool`

```javascript
const mysql = require('mysql2');

const pool = mysql.createPool({
    host: 'localhost',
    user: 'root',
    password: '',
    database: 'test'
}).promise();

// Xử lý lỗi khi kết nối
pool.getConnection()
    .then(() => console.log("Kết nối MySQL thành công!"))
    .catch(err => console.error("Lỗi kết nối MySQL:", err));
```

### b) Xử lý lỗi trong truy vấn MySQL

```javascript
app.get('/users', asyncHandler(async (req, res, next) => {
    try {
        const [rows] = await pool.query("SELECT * FROM users");
        res.json(rows);
    } catch (error) {
        next(new AppError("Không thể lấy dữ liệu người dùng!", 500));
    }
}));
```

## Xử lý lỗi khi gọi API bên thứ ba

```javascript
const axios = require('axios');

app.get('/external-api', asyncHandler(async (req, res, next) => {
    try {
        const response = await axios.get('https://api.example.com/data');
        res.json(response.data);
    } catch (error) {
        next(new AppError("Không thể kết nối API bên ngoài!", 502));
    }
}));
```

## Ghi log lỗi vào file (Dùng `winston`)

Ghi log giúp dễ debug hơn, đặc biệt khi deploy.

```javascript
const winston = require('winston');

const logger = winston.createLogger({
    level: 'error',
    transports: [
        new winston.transports.File({ filename: 'errors.log' })
    ]
});

// Middleware ghi lỗi vào file log
app.use((err, req, res, next) => {
    logger.error(`${new Date().toISOString()} - ${err.message}`);
    res.status(err.statusCode || 500).json({ message: err.message });
});
```

## Xử lý lỗi với Promise

## Xử lý lỗi trong môi trường Production

Trong môi trường production chuyên nghiệp, gần như không ai dùng `console.log()` trực tiếp trong backend Node.js cả
Còn trong quá trình development thì vẫn dùng nhưng chỉ để debug tạm thời rồi bỏ đi.

✅ Lý do không dùng `console.log()` trong production

|Vấn đề|Vì sao không dùng|
|---|---|
|Không có timestamp|Không biết log thuộc thời điểm nào|
|Không phân cấp log|Không phân biệt error/warning/info/debug|
|Không lưu lịch sử log|Tắt terminal là mất hết|
|Không hỗ trợ lưu file|Không thể audit/log theo ngày|
|Không phân môi trường|Không log theo mức độ cần thiết|
|Không dùng được trong hệ thống lớn|Không tích hợp với monitoring như ELK, Datadog, Grafana|

Hầu hết backend Node.js chuyên nghiệp đều dùng:

✅ **Winston** - logger phổ biến nhất  
✅ **Pino** - logger hiệu năng cao  
✅ **Morgan** – chỉ dùng log HTTP request  
✅ Gửi log sang ELK/Graylog/Datadog ở production

---
## Lỗi Document failed validation trong mongoDB khi thao tác từ mongoose tới MongoDB

### ✅ **Vấn đề hiện tại**

Bạn đang sử dụng **Mongoose** để định nghĩa schema (`userSchema`), nhưng **trong MongoDB đã tồn tại một schema validation `$jsonSchema` ở cấp collection**, và nó **không khớp với Mongoose schema bạn định nghĩa**, dẫn đến lỗi khi insert.

### ❗Vì sao MongoDB có sẵn `$jsonSchema`?

Có thể vì **ai đó (hoặc chính bạn trước đây)** đã tạo collection `"users"` bằng tay hoặc qua MongoDB Compass/mongosh với **schema validation**, ví dụ:

```js
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["email"],
      properties: {
        email: { bsonType: "string" },
        ...
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
});
```

Schema này tồn tại **ở tầng MongoDB**, nên Mongoose không thể tự thay đổi được nó. Vì vậy:

- Khi Mongoose insert 1 document có field không đúng với `$jsonSchema`, MongoDB sẽ từ chối.
    
- Mongoose schema của bạn có field `fullname`, `username`, trong khi `$jsonSchema` không có → lỗi.
### tại sao nên dùng optional chaining

Luôn dùng optional chaining khi:

- Truy cập dữ liệu từ API (vì có thể đang `null` trước khi fetch xong).
    
- Truy cập deep object (đặc biệt từ `props`, `state`, hoặc `context`).
    
- Truy cập các object không chắc chắn tồn tại 100%.


### `exports.<name function>`

---
# Fetch - Axios

## Fetch

### JSON

```js
fetch(url)
  .then(res => {
    if (!res.ok) {
      throw new Error('HTTP error: ' + res.status);
    }
    return res.json();
  })
  .then(data => console.log(data))
  .catch(err => console.error('Lỗi:', err));
```

🧠 Giải thích:

- `fetch(url)` trả về một **Promise** chứa `Response` object.
    
- `res.json()` là một hàm **bất đồng bộ**, cũng trả về Promise, nên cần `.then()` tiếp theo.
    
- Kết quả của `res.json()` là dữ liệu JSON đã được **parse** thành **JavaScript object**.

### Plain-text

```js
fetch(url)
  .then(res => res.text()) // dùng text() thay vì json()
  .then(data => {
    console.log('Server trả về:', data);
  })
  .catch(err => console.error('Lỗi:', err));
```
## Axios

Khi xử dụng `axios` thì response trả về của nó sẽ có dạng:

```json
{
  data: { ... },            // Dữ liệu chính (JSON, text, ...)
  status: 200,              // Mã trạng thái HTTP (ví dụ: 200, 404, 500)
  statusText: "OK",         // Văn bản mô tả status
  headers: { ... },         // Header response
  config: { ... },          // Cấu hình axios request
  request: { ... }          // Đối tượng request thực tế
}
```

- Axios **tự động đọc nội dung phản hồi** (dựa trên `Content-Type` của response).
    
- Nếu `Content-Type` là:
    
    - `application/json` → tự parse JSON thành object.
        
    - `text/plain` → để nguyên là chuỗi.
        
    - `text/html` → cũng xử lý như chuỗi.

### JSON

```js
axios.get(url)
  .then(response => {
    console.log(response.data); // dữ liệu JSON đã parse sẵn
  })
  .catch(error => {
    console.error('Lỗi:', error);
  });
```

- Axios đơn giản hơn vì nó **tự động parse JSON** cho bạn.
- `response.data` đã là object vì axios tự parse dữ liệu JSON (nếu server trả về có `Content-Type: application/json`).

### Plain-text

```js
axios.get(url)
  .then(response => {
    console.log('Server trả về:', response.data); // đây là chuỗi
  })
  .catch(err => console.error('Lỗi:', err));
```

- ⚠️ **Lưu ý:** Nếu server **không** đặt header `Content-Type: application/json`, axios sẽ không cố parse thành JSON, nên `response.data` sẽ giữ nguyên là chuỗi (text/plain).

### err

```js
    console.log(error);             // Xem toàn bộ lỗi
    console.log(error.message);     // Thông báo lỗi (chuỗi)
    console.log(error.name);        // Tên lỗi (thường là 'AxiosError')
    console.log(error.response);    // Thông tin phản hồi từ server nếu có
    console.log(error.response?.status);  // Mã lỗi HTTP (nếu có, ví dụ 404)
    console.log(error.response?.data);    // Nội dung lỗi từ server
    console.log(error.config);            // Cấu hình request gây lỗi
    console.log(error.code);        // Mã lỗi mạng (ví dụ: 'ECONNABORTED')
    console.log(error.isAxiosError);      // true nếu là lỗi từ axios
```

---
# Refresh Token và Access Token

Access Token có thời gian sống ngắn --> khi token hết hạn, user phải đăng nhập lại --> ảnh hưởng tới UX --> Refresh token sinh ra để giải quyết vấn đề này.

Ý tưởng: 
- access token chỉ sống trong 15 phút đến 1 giờ, phải dùng access token trong mỗi lần gọi API, server chỉ kiểm tra sơ qua token còn hiệu lực không. Đặc điểm: thời gian sống ngắn, nếu bị lộ thì rủi ro thấp hơn nhiều vì nó hết hạn nhanh chóng.
- refresh token sống lâu hơn từ 7 ngày đến 30 ngày, không dùng token này cho mỗi lần gọi API và giữ token này thật kỹ. Chỉ lấy ra dùng khi Access Token hết hạn.
- Khi access token hết hạn, gọi 1 API đặc biệt `POST /api/auth/refresh` và gửi kèm theo refresh token để yêu cầu server cung cấp lại access token. 
- Nếu ngay cả refresh token cũng hết hạn thì user mới cần phải đăng nhập lại --> tránh làm giảm UX khi phải đăng nhập liên tục nếu chỉ sử dụng access token với thời gian sống ngắn ngủi.

Câu hỏi: tại sao không dùng duy nhất một token?
Trả lời: vì nếu chỉ dùng access token với thời gian ngắn ngủi (15 phút) -> người dùng phải liên tục đăng nhập thường xuyên. Còn nếu dùng token với thời gian sống lâu hơn, làm tăng rủi ro khi bị lộ ra ngoài --> cho phép kẻ xấu có nhiều thời gian hơn để có thể lợi dụng nó cho mục đích xấu như khai thác thông tin cá nhân và riêng tư.

Luồng hoạt động step-by-step:
1. User đăng nhập, gọi API `api/auth/login`
2. Server xác thực thông tin đăng nhập, nếu thành công thì tạo 2 token:
	- `access token`: JWT, thời gian sống ngắn (vd: 15 phút), payload chứa thông tin user (user id, roles, expires_at, v.v.);
	- `refresh token`: một chuỗi ngẫu nhiên, an toàn hoặc có thể là 1 JWT khác, thời gian sống dài hơn (vd: 7 ngày).
	- Lưu ý quan trọng khi lưu trữ refresh token: Server phải lưu lại refresh token được hash này vào database, gắn với userID cùng ngày hết hạn.
3. Client nhận được 2 token:
	- access token được trả lại trong phần body của JSON response. 
	- refresh token được trả lại trong 1 HttpOnly cookie là 1 cách an toàn nhất, chống XSS.
4. Client mỗi lần gọi API (ví dụ: `GET /api/profile`) sẽ gắn kèm access token trong phần Request Header: `Authorization: Bearer <accessToken>`.
5. Server nhận được yêu cầu, kiểm tra access token:
	- Trường hợp A: Token hợp lệ, chưa hết hạn. Server xử lý yêu cầu bình thường.
	- Trường hợp B: Token hết hạn, server không xử lý yêu cầu và trả về lỗi `401 Unauthorized` kèm theo mã lỗi riêng `TOKEN_EXPIRED`.
6. Xử lý access token hết hạn
	- Nếu dùng thư viện Axios của Javascript sẽ được hỗ trợ 1 chức năng gọi là Interceptor.
	- Client (Interceptor): tự động (user ko biết) thực hiện 1 yêu cầu mới thông qua API `POST /api/auth/refresh`
	- Yêu cầu này không cần gửi kèm access token mà sẽ gửi refresh token được lưu trong HttpOnly cookie.
7. Server cấp lại access token mới
	- Nhận được yêu cầu tại `POST /api/auth/refresh`.
	- Server kiểm tra refresh token trong HttpOnly cookie, sau đó truy vấn đến database.
	- Trường hợp A: refresh token hợp lệ, token còn tồn tại, chưa bị revoke, server sẽ tạo 1 access token mới. Nâng cao: Để tăng bảo mật, server có thể tạo luôn một refresh token _mới_, lưu RT mới vào DB, xóa RT cũ đi, và gửi RT mới này về client cũng qua `HttpOnly` cookie. Server trả về response `200 OK` với access token mới nằm trong json body.
	- Trường hợp B: RT không hợp lệ, token hết hạn hoặc đã bị xóa trong DB, lúc này server sẽ trả về lỗi `401 Unauthorized` và xóa HttpOnly cookie bằng cách set giá trị là rỗng. 
	- Nêu rơi vào trường hợp A, client (Interceptor) sẽ cập nhập lại access token mới trong request header và tiếp tục gửi lại yêu cầu `GET /api/profile` 
	- Nếu dính vào trường hợp B, lúc này client (Interceptor) sẽ thực sự sẽ phải đăng nhập lại để lấy 2 token mới.

Logic kiểm tra access token (JWT):
1. Middleware kiểm tra token trước khi request được xử lý, nó sẽ kiểm tra xem token có tồn tại bên trong request header `Authorization: Bearer <token_string>` không. Nếu không sẽ trả về lỗi `401 Authorized`
2. Xác minh tính toàn vẹn (Kiểm tra signature)
	- JWT gồm 3 phần `Header.Payload.Signature`
	- Server dùng `secret key` mà chỉ có server có, server sẽ so sánh secret key này với signature của token, nếu khớp thì xác định được token được cấp bởi chính server và nội dung bên trong payload chưa bị chỉnh sửa.
	- Nếu không khớp, trả về lỗi `401 Authorized` và dừng xử lý request.
3. Kiểm tra hạn sử dụng của token
	- Server lấy thông tin expires_at bên trong payload của token để kiểm tra hạn sử dụng. Nếu hết hạn, trả về lỗi `401 Authorized` (thường kèm một mã lỗi riêng như `TOKEN_EXPIRED` để client biết mà dùng Refresh Token).
4. Sau khi qua 2 bước kiểm tra, middleware giải mã payload của token và gắn thông tin này vào đối tượng request (ví dụ: `req.user = { userId: 123, role: "admin" }`). Sau đó request mới được phép xử lý.

---
# Soft delete

## Tổng quan

**🔸 Mục tiêu:**

- **Không xóa vĩnh viễn dữ liệu** khỏi database.
    
- Có thể **phục hồi (restore)** dữ liệu sau khi “xóa”.
    
- Dữ liệu vẫn có thể dùng cho mục đích thống kê, audit, logs, hoặc kiểm tra bảo mật.

## Lý do nên sử dụng xóa mềm

| Ưu điểm                                | Nhược điểm                               |
| -------------------------------------- | ---------------------------------------- |
| Giảm rủi ro mất dữ liệu                | Tăng độ phức tạp trong xử lý dữ liệu     |
| Hữu ích cho tính năng khôi phục        | Có thể làm database to hơn               |
| Hỗ trợ audit/log/phiên bản hóa dữ liệu | Cần filter thủ công các bản ghi "đã xóa" |
| Tránh lỗi xóa nhầm                     | Dễ gây lỗi nếu quên filter "isDeleted"   |

---
## Các kỹ thuật xóa mềm

### Sử dụng cờ Boolean (ví dụ: `isDeleted: true`)

**Ưu điểm:** Dễ dùng, đơn giản.  
**Nhược điểm:** Không lưu được thời điểm xóa, dễ bị quên lọc dữ liệu.

```json
{
  name: "Sự kiện âm nhạc",
  isDeleted: false
}
```

---
### Chuyển dữ liệu sang một collection khác (archival soft delete)

**Ưu điểm:** Giữ dữ liệu sạch sẽ, logic rõ ràng.  
**Nhược điểm:** Tốn công di chuyển dữ liệu, phức tạp hơn và nặng hơn cho dt.

```js
const deletedEvent = await db.events.findOne({ _id: id });
await db.archivedEvents.insertOne({ ...deletedEvent, deletedAt: new Date() });
await db.events.deleteOne({ _id: id });
```

---
# Tìm hiểu thêm 

replay attacks, nonce and timestamp
RateLimiter

---
# SSO (Single Sign-On)

- là cơ chế xác thực cho phép người dùng đăng nhập một lần vào một hệ thống định danh (Identity Provider), sau đó truy cập nhiều ứng dụng và dịch vụ khác nhau mà không cần đăng nhập lại từng ứng dụng.

Ví dụ, trong một công ty có các hệ thống:

- Jira: Quản lý công việc.
- GitLab: Quản lý source code.
- Grafana: Monitoring.
- Jenkins: CI/CD.
- Kubernetes Dashboard: Quản lý Kubernetes.
- AWS Console: Quản lý Cloud Infrastructure.

--> Nếu không có SSO, mỗi ứng dụng có thể yêu cầu một tài khoản và mật khẩu riêng. Nếu có SSO, người dùng chỉ cần đăng nhập một lần thông qua một hệ thống trung tâm, sau đó có thể truy cập các ứng dụng được cấp quyền.

**Điểm quan trọng**: SSO không có nghĩa là tất cả ứng dụng sử dụng chung một mật khẩu. Thay vào đó, các ứng dụng tin tưởng một hệ thống xác thực trung tâm.

**Các thành phần cốt lõi trong SSO**

1. **Identity Provider (IdP)**: IdP là hệ thống chịu trách nhiệm xác thực danh tính người dùng. Nhiệm vụ chính:

- Quản lý danh tính người dùng.
- Xác thực username/password.
- Hỗ trợ MFA (Multi-Factor Authentication).
- Quản lý session đăng nhập.
- Phát hành token hoặc assertion để chứng minh người dùng đã được xác thực.
- Cung cấp thông tin về người dùng cho các ứng dụng.

Một số IdP phổ biến: Keycloak, Microsoft Entra ID, Okta, Google Cloud Identity

2. **Service Provider (SP) / Relying Party (RP)**: Đây là ứng dụng hoặc dịch vụ mà người dùng muốn truy cập.

Ví dụ:
- GitLab.
- Grafana.
- Jenkins.
- AWS Console.
- Internal Developer Portal.

Ứng dụng không nhất thiết phải tự xác thực mật khẩu. Nó có thể chuyển việc xác thực sang IdP.

3. **User / Principal**: Là người dùng muốn truy cập hệ thống.

Ví dụ:

```
Username: vuong@company.com
Email: vuong@company.com
Groups:
  - platform-engineering
  - devops
```

4. **Identity và Authentication**

Hai khái niệm này cần phân biệt:

- **Identity:** Người dùng là ai?
- **Authentication (AuthN):** Làm thế nào để chứng minh người dùng đó đúng là người mà họ khai báo?

5. **Authorization (AuthZ)**

Sau khi xác thực thành công, hệ thống cần xác định người dùng được phép làm gì.

Ví dụ:

|Người dùng|GitLab|Grafana|
|---|---|---|
|Developer|Developer|Viewer|
|DevOps|Maintainer|Editor|
|Admin|Owner|Admin|

**Lưu ý quan trọng:** SSO giải quyết chủ yếu bài toán Authentication. Authorization vẫn cần được quản lý thông qua ứng dụng, IdP hoặc hệ thống IAM tích hợp.

**Luồng đăng nhập SSO tổng quan**:

**Quy trình**

1. **User truy cập GitLab**
    
    Browser gửi request đến GitLab.
    
2. **GitLab kiểm tra session**
    
    GitLab chưa tìm thấy session hợp lệ nên yêu cầu xác thực.
    
3. **Redirect đến Keycloak**
    
    GitLab chuyển browser đến trang đăng nhập của Keycloak.
    
4. **Keycloak xác thực User**
    
    User nhập username/password và hoàn thành MFA nếu được yêu cầu.
    
5. **Keycloak cấp Authorization Code**
    
    Keycloak chuyển browser trở lại GitLab thông qua callback URL.
    
6. **GitLab trao đổi Authorization Code**
    
    Backend GitLab gửi code đến Keycloak Token Endpoint để nhận các token.
    
7. **GitLab xác minh danh tính**
    
    GitLab xác minh ID Token, kiểm tra thông tin người dùng và tạo session riêng.
    
8. **User truy cập Grafana**
    
    Grafana cũng chuyển browser đến Keycloak. Keycloak nhận ra browser đã có session đăng nhập nên thường không yêu cầu nhập lại mật khẩu.

---
# OIDC

**OIDC (OpenID Connect)** là một giao thức xác thực danh tính (Authentication Protocol), được xây dựng trên nền tảng OAuth 2.0.

OIDC cho phép ứng dụng xác minh người dùng là ai mà không cần tự quản lý username/password.

**OIDC khác OAuth 2.0 như thế nào?**

Đây là điểm thường bị nhầm lẫn nhất.

|Tiêu chí|OAuth 2.0|OIDC|
|---|---|---|
|Mục đích|Authorization|Authentication|
|Xác định user là ai|Không định nghĩa chuẩn|Có|
|ID Token|Không|Có|
|Access Token|Có|Có|
|Xây dựng trên|-|OAuth 2.0|

Ví dụ:

- OAuth 2.0: Cho phép ứng dụng truy cập Google Drive của bạn.
- OIDC: Cho phép ứng dụng xác minh bạn là ai thông qua tài khoản Google.

**Những thuật ngữ cần nhớ**

- **Authorization Endpoint:** Nơi browser chuyển đến để bắt đầu đăng nhập.
    
- **Token Endpoint:** Nơi Client trao đổi Authorization Code lấy token.
    
- **UserInfo Endpoint:** API lấy thông tin người dùng.
    
- **JWKS Endpoint:** Cung cấp public keys để xác minh chữ ký JWT.
    
- **Issuer:** Định danh hệ thống phát hành token.
    
- **Client ID:** Định danh ứng dụng đăng ký với IdP.
    
- **Redirect URI:** Địa chỉ ứng dụng nhận kết quả xác thực.