# Cấu trúc file HTML cơ bản

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Tiêu đề trang</title>
    <link rel="stylesheet" href="mystyle.css"> <!-- Liên kết file CSS -->
    <link rel="icon" type="image/x-icon" href="favicon.ico"> <!-- Biểu tượng trang -->
    
    <meta charset="UTF-8"> <!-- Bộ mã ký tự -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- Responsive -->
    
    <base href="https://www.w3schools.com/" target="_blank"> <!-- Thiết lập đường dẫn cơ sở -->
  </head>
  <body>
    <!-- Nội dung trang web -->
  </body>
</html>
```

- `<!DOCTYPE html>`: Khai báo loại tài liệu, dùng để trình duyệt hiểu đây là HTML5.
    
- `<html>`: Thẻ gốc bao bọc toàn bộ nội dung HTML.
    
- `<head>`: Chứa các siêu dữ liệu (metadata) như tiêu đề, CSS, favicon, v.v.
    
- `<body>`: Nơi chứa nội dung chính hiển thị lên trang web.

---
# Các thẻ định dạng văn bản trong HTML (Formatting Elements)

|Thẻ HTML|Ý nghĩa|
|---|---|
|`<b>`|In đậm văn bản (bold text)|
|`<strong>`|Văn bản quan trọng (semantically bold)|
|`<i>`|In nghiêng văn bản (italic text)|
|`<em>`|Nhấn mạnh văn bản (semantically italic)|
|`<mark>`|Đánh dấu văn bản (highlight)|
|`<small>`|Hiển thị văn bản nhỏ hơn|
|`<del>`|Gạch bỏ văn bản (deleted text)|
|`<ins>`|Thêm mới văn bản (inserted text)|
|`<sub>`|Chỉ số dưới (subscript)|
|`<sup>`|Chỉ số trên (superscript)|

---
# Các thẻ cơ bản trong HTML

## 1. Tiêu đề & đoạn văn

| Thẻ | Mô tả |
|-----|------|
| `<h1>` đến `<h6>` | Tiêu đề, từ lớn nhất `<h1>` đến nhỏ nhất `<h6>` |
| `<p>` | Đoạn văn |
| `<span>` | Dùng để định dạng một phần nhỏ trong đoạn văn (inline) |

---
## 2. Hình ảnh

```html
<img src="duong-dan-anh.jpg" alt="Mô tả hình ảnh">
```

**2 thẻ liên quan**

- **`<map>`**: Dùng để tạo bản đồ hình ảnh.
    
- **`<picture>`**: Dùng để hiển thị hình ảnh phù hợp theo điều kiện (responsive images).

---
## 3. Liên kết (Links)

```html
<a href="https://example.com" target="_blank">Đi đến trang</a>
```

- `target="_self"`: Mặc định, mở trong cùng tab.
    
- `target="_blank"`: Mở trong tab mới.
    
- `target="_parent"` và `_top`: Dùng trong khung (frames).

---
## 4. Dòng mới & đường kẻ

- `<br>`: Xuống dòng
    
- `<hr>`: Kẻ ngang phân cách nội dung

---
## 5. Định dạng đặc biệt

|Thẻ|Mô tả|
|---|---|
|`<pre>`|Hiển thị nội dung giữ nguyên định dạng gốc|
|`<blockquote cite="">`|Trích dẫn đoạn văn dài|
|`<q>`|Trích dẫn ngắn|
|`<abbr title="">`|Viết tắt có ghi chú|
|`<address>`|Thông tin liên hệ|
|`<cite>`|Tên tác phẩm|
|`<bdo dir="rtl">`|Đảo hướng văn bản (ltr/rtl)|
|`<!-- comment -->`|Ghi chú trong code, không hiển thị|

---
## 6. Bảng (Table)

```html
<table>
  <caption>Bảng ví dụ</caption>
  <colgroup>
    <col span="2">
  </colgroup>

  <thead>
    <tr>
      <th colspan="2">Tiêu đề cột</th>
      <th rowspan="2">Tiêu đề cột</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Cột 1</td>
      <td>Cột 2</td>
    </tr>
  </tbody>
</table>
```

- `colspan="2"`: gộp 2 cột thành 1 ô
- `rowspan="2"`: gộp 2 hàng thành 1 ô

---
## 7. Danh sách (Lists)

### Danh sách không thứ tự (unordered list)

```html
<ul type="circle">
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

### Danh sách có thứ tự (ordered list)

```html
<ol type="A">
  <li>Item A</li>
  <li>Item B</li>
</ol>
```

### Danh sách mô tả (definition list)

```html
<dl>
  <dt>HTML</dt>
  <dd>Ngôn ngữ đánh dấu siêu văn bản</dd>
  <dt>CSS</dt>
  <dd>Ngôn ngữ định kiểu</dd>
</dl>
```

---
## 8. Khối nội dung (div)

```html
<div>
  <h2>Tiêu đề</h2>
  <p>Đoạn văn thứ nhất</p>
  <p>Đoạn văn thứ hai</p>
</div>
```

---
## 9. Iframe

```html
<iframe src="https://example.com" name="myFrame" title="Trang web nhúng"></iframe>
```

---
## 10. Block-level và Inline-level Elements

### 📌 Block level elements:

- Chiếm **toàn bộ chiều ngang (width)** của thẻ chứa (parent).
    
- Bắt đầu ở **dòng mới**.
    
- Có thể set được các thuộc tính về **chiều rộng (width)**, **chiều cao (height)**, **margin**, **padding**, v.v.


![[Pasted image 20260317214839.png]]

### 📌 Inline level elements:

- Chỉ chiếm **kích thước nội dung** của chính nó (không xuống dòng).
    
- Nằm **trên cùng 1 dòng với phần tử khác** (nếu còn chỗ).
    
- **Không thể set width, height**.
    
- Có thể set `padding` và `margin` ngang (left/right), nhưng dọc (top/bottom) thường không hoạt động như mong muốn như ghi đè lên phần tử khác.


![[Pasted image 20260317214846.png]]

### 📌 Inline-block level elements:

- Hiển thị **trên cùng một dòng như inline**, **nhưng**:
    
- Có thể set được **width, height, padding, margin** đầy đủ như block.
    
- Là sự kết hợp của block và inline.

---
# HTML layout Element (Phần tử bố cục trang)

| Thẻ         | Mô tả                         |
| ----------- | ----------------------------- |
| `<header>`  | Phần đầu trang hoặc khu vực   |
| `<nav>`     | Thanh điều hướng (navigation) |
| `<main>`    | Nội dung chính                |
| `<section>` | Khu vực nội dung              |
| `<article>` | Bài viết độc lập              |
| `<aside>`   | Nội dung phụ, thanh bên       |
| `<footer>`  | Chân trang                    |

> ✅ Ghi nhớ: Những thẻ này dùng kèm CSS để dàn trang rõ ràng, định hướng cấu trúc logic.

---
# File Path trong HTML

| Loại đường dẫn      | Ví dụ                         | Mô tả                      |
| ------------------- | ----------------------------- | -------------------------- |
| Đường dẫn tương đối | `images/pic.jpg`              | Tính từ file HTML hiện tại |
| Đường dẫn tuyệt đối | `/images/pic.jpg`             | Tính từ thư mục gốc web    |
| URL                 | `https://example.com/pic.jpg` | Liên kết ngoại trang       |

> 📢 Lời khuyên: Nên sử dụng đường dẫn tương đối cho các tài nguyên trong cùng dự án.