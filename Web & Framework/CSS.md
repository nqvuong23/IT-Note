# Cú pháp CSS

```css
selector {
  property: value;
}
/* Đây là comment */
```

---
# Các loại Selector

- `.class`: chọn theo class
    
- `#id`: chọn theo id
    
- `*`: chọn tất cả phần tử
    
- `h1, p, div`: chọn nhiều phần tử
    
- `element.class`: chọn element có class cụ thể
	
- `div p`: chọn tất cả thẻ `<p>` nằm **bên trong** `<div>`
	
- `div > p`: chọn các thẻ `<p>` là con trực tiếp của `<div>`

---
# Kế thừa thuộc tính

1. **Các thuộc tính tự động kế thừa**

📌 Nhóm **văn bản, font chữ**:

- `color` (màu chữ)
    
- `font`, `font-family`, `font-size`, `font-style`, `font-variant`, `font-weight`
    
- `letter-spacing`, `line-height`, `word-spacing`
    
- `text-align`, `text-indent`, `text-transform`, `visibility`
    
- `white-space`, `direction`

2. **Các thuộc tính không tự động kế thừa 

`margin`, `padding`, `border`, `width`, `height`, `background`, `display`, `position`, `z-index`, `box-shadow`, `flex`, v.v.

3. **Làm sao để ép thuộc tính kế thừa?**

👉 Dùng từ khóa `inherit`

```css
.child {
  border: inherit;
  background-color: inherit;
}
```

---
# Background

1. `background-color`: Màu nền
	
- **Tên màu**: `red`, `blue`, `black`, `white`, ...
    
- **Mã HEX**: `#ff0000`, `#00ff00`, ...
    
- **RGB/RGBA**: `rgb(255, 0, 0)`, `rgba(0, 0, 0, 0.5)` (có độ trong suốt)
    
- **HSL/HSLA**: `hsl(0, 100%, 50%)`, `hsla(0, 0%, 0%, 0.8)`

2.  `opacity`: Độ mờ (0.0 → 1.0)

3.  `background-image`: Đường dẫn ảnh nền
	
- **Dùng URL:** `url('images/bg.jpg')`
	
- **Để trống: ** `none`


4. `background-repeat`: 
	
- **`no-repeat`**: ảnh nền **không lặp lại**.
    
- **`repeat-x`**: ảnh nền **lặp theo chiều ngang (x-axis)**.
    
- **`repeat-y`**: ảnh nền **lặp theo chiều dọc (y-axis)**.


5. `background-position`: Xác định **vị trí bắt đầu hiển thị ảnh nền**
	
- **Từ khóa định hướng**: `left`, `right`, `center`, `top`, `bottom`, `center center`, `top left`, `right bottom`
    
- **Giá trị cụ thể**: `50px 100px` (cách mép trái 50px, cách mép trên 100px)
    
- **Phần trăm**:  `50% 0%` (giữa chiều ngang, sát đỉnh)


6. `background-attachment`: 
	
- **`fixed`**: ảnh nền **cố định** tại chỗ khi cuộn trang (không di chuyển theo nội dung).
    
- **`scroll`**: ảnh nền **cuộn theo nội dung** (mặc định).


7. `background-size`: Xác định **kích thước hiển thị** của ảnh nền.
	
- **`cover`**: Phóng ảnh nền để **phủ kín toàn bộ phần tử**, có thể bị cắt ảnh nếu không tỷ lệ.
    
- **`contain`**: Phóng ảnh để **vừa khít bên trong phần tử**, không bị cắt, có thể còn khoảng trắng.
    
- **Cặp giá trị cụ thể**: như `100px 200px` (rộng 100px, cao 200px).
    
- **Tỷ lệ phần trăm**: như `50% 50%` (bằng một nửa chiều rộng và chiều cao phần tử).
    
- **`auto`**: giữ nguyên kích thước gốc của ảnh.


7. `background`: viết gọn - `color image position / size repeat`

---
# Border

- `border-style`: Kiểu đường viền:
    
    - `dotted`, `dashed`, `solid`, `double`
        
    - `groove`, `ridge`, `inset`, `outset`
        
    - `none`, `hidden`
        
- `border-width`: Độ dày viền từng cạnh 
    
- `border-color`: Màu viền từng cạnh
    
- `border`: viết gọn - `width style color`
    
- `border-radius`: Bo góc

`border-top-style`, `border-right-width`, `border-bottom-color`, `border-left-style`

---
# Margin, Padding

1. `margin`: khoảng cách ngoài
	
- **Số cụ thể**: `px`, `em`, `%`, v.v.  
	
- **`auto`**: thường dùng để **căn giữa phần tử** theo chiều ngang.  
    Ví dụ: `margin: 0 auto;` (canh giữa ngang cho block)
    
- **`inherit`**: kế thừa giá trị margin từ phần tử cha.
    
- **`initial`**: trở về giá trị mặc định (thường là `0`).

2.  Khái niệm `margin-collapse`: 
	
- Khi **hai phần tử block đặt sát nhau theo chiều dọc**, margin trên/dưới của chúng **không cộng lại** mà sẽ **lấy giá trị lớn hơn**.
    
- Áp dụng cho **margin theo chiều dọc (top/bottom)**, **không áp dụng cho trái/phải**.

3. `padding`: khoảng cách trong
	
- Các giá trị giống `margin` nhưng không có `auto`

---
# Lưu ý khi dùng margin

## Hạn chế dùng `margin` khi

1. 🔁 **Tạo khoảng cách giữa các phần tử "bên trong" layout**

- Thay vì dùng `margin`, người ta ưu tiên dùng `padding` bên trong container hoặc sử dụng **flex/grid gap**.

2. 📱 **Responsive phức tạp với margin**

- `margin` đôi khi gây **vỡ bố cục** trên thiết bị nhỏ nếu không được kiểm soát bằng media queries.
    
- Ví dụ: `margin-left: 200px` có thể khiến nội dung bị đẩy khỏi màn hình trên mobile.

3. 🔧 **Gây lỗi khi kết hợp nhiều thành phần**

- Nếu bạn có nhiều component con đều dùng `margin`, việc sắp xếp và kiểm soát khoảng cách **rất khó**, đặc biệt khi dùng layout động.

## Nên dùng khi

| Trường hợp                                      | Ghi chú                                 |
| ----------------------------------------------- | --------------------------------------- |
| Tạo khoảng cách bên ngoài một khối              | Ví dụ: `margin-bottom` giữa các section |
| Căn giữa với `margin: auto`                     | Dùng cho block trong container          |
| Dùng để đẩy phần tử khi không có flex hoặc grid | Cẩn thận khi responsive                 |

## 🚀 Các cách hiện đại thay `margin`

| Mục tiêu                  | Nên dùng                           |
| ------------------------- | ---------------------------------- |
| Khoảng cách giữa các item | `gap` trong `flex` hoặc `grid`     |
| Căn giữa ngang            | `margin: 0 auto` hoặc `flex`       |
| Layout chính              | `padding` trong container          |
| Canh chỉnh linh hoạt      | `flex`, `grid`, `justify`, `align` |

---
# Kích thước

- `width`, `height`:
    
    - `auto`: tự tính toán
        
    - `length`: đơn vị cố định như `px`, `cm`
        
    - `%`: phần trăm so với phần tử cha chứa nó
        
    - `initial`: giá trị mặc định
        
    - `inherit`: kế thừa từ phần tử cha
        
- `max-width`, `min-width`, `max-height`, `min-height`

---
# Thuộc tính vị trí (Position)

|Giá trị|Mô tả|
|---|---|
|`static`|Mặc định, không thay đổi vị trí.|
|`relative`|Dịch chuyển tương đối so với vị trí ban đầu.|
|`absolute`|Vị trí tuyệt đối so với phần tử cha gần nhất có `position` khác `static`.|
|`fixed`|Cố định so với cửa sổ trình duyệt.|
|`sticky`|Dính vào một vị trí khi cuộn đến (kết hợp `top`, `left`,...).|

> 💡 Kết hợp với các thuộc tính `top`, `bottom`, `left`, `right` để điều chỉnh vị trí.

---
# Box modal

![[Pasted image 20260317214922.png]]

🔹 `content-box` (mặc định của CSS)

- `width` và `height` **chỉ tính phần nội dung (content)**.
    
- **`padding` và `border` sẽ cộng thêm vào kích thước thật** của phần tử.

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: content-box;
}
```

👉 Kích thước thật:

- **Chiều rộng thật = 200 + (20 × 2) + (5 × 2) = 250px**

🔹 `border-box` (nên dùng trong responsive)

- `width` và `height` **bao gồm luôn cả `padding` và `border`**.
    
- ✅ Giúp dễ kiểm soát kích thước phần tử khi thiết kế layout.

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  box-sizing: border-box;
}
```

👉 Kích thước thật:

- **Chiều rộng thật vẫn là 200px**, vì `padding` và `border` đã được tính gộp vào.

**🚫 Nhưng `margin` thì sao?**

- `margin` **luôn nằm ngoài** phần tử, **không bị ảnh hưởng bởi `box-sizing`**.
    
- 👉 Vì vậy, khi tính tổng không gian chiếm chỗ thực tế của phần tử, bạn phải **cộng thêm `margin` vào riêng**.

---
# Outline

![[Pasted image 20260317214929.png]]

- `outline-style`: như `border-style`
    
- `outline-color`, `outline-width`
    
- `outline-offset`: tạo khoảng cách giữa border và outline
    
- `outline`: viết tắt `width style color`

---
# Text

- `text-align`: left, right, center, justify
    
- `text-align-last`: căn chỉnh dòng cuối
    
- `direction`: rtl (phải sang trái) — dùng kèm `unicode-bidi`
    
- `vertical-align`: baseline, top, bottom, sub, super

---
# Decoration

- `text-decoration-line`: underline, overline, line-through
    
- `text-decoration-color`, `style`, `thickness`
    
- `text-decoration`: viết tắt của các thuộc tính trên

---
# Transform & Spacing

- `text-transform`: uppercase, lowercase, capitalize
    
- `text-indent`, `letter-spacing`, `word-spacing`, `line-height`, `white-space`
    
- `text-shadow`: offsetX offsetY blur color

---
# Font

- `font-family`, `font-style`, `font-weight`, `font-size`, `font-variant`
    
- `font`: viết tắt theo cú pháp: `style variant weight size/line-height family`

---
# Icons

- Font Awesome:

```css
<script src="https://kit.fontawesome.com/yourcode.js" crossorigin="anonymous"></script>
```

- Bootstrap Icons:

```css
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
```

- Google Icons:

```css
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
```

---
# Links (pseudo-classes)

- `a:link`, `a:visited`, `a:hover`, `a:active`
    
- Thứ tự đúng: `link` → `visited` → `hover` → `active`

---
# Lists

- `list-style-type`: circle, square, roman, alpha
    
- `list-style-image`: url("")
    
- `list-style-position`: inside, outside
    
- `list-style`: viết tắt

---
# Table

- `border`, `border-collapse`, `border-spacing`, `empty-cells`
    
- `caption-side`, `table-layout`, `width`, `height`
    
- `text-align`, `vertical-align`
    
- `:hover`, `:nth-child()`
    
- `overflow-x: auto`

---
# Display

- `display: block`, `inline`, `none`, `inline-block`
    
- `visibility: hidden`

---
# Combinators (Kết hợp selector)

- `div p`: chọn mọi `p` bên trong `div`
    
- `div > p`: chỉ chọn `p` là **con trực tiếp** của `div`
    
- `div + p`: chọn `p` đầu tiên ngay sau `div`
    
- `div ~ p`: chọn **mọi** `**p**` **sau** `div` là anh em
    
- `.class1.class2`: chọn phần tử có đồng thời cả 2 class

---
# Position

- `static` (default): Không bị ảnh hưởng bởi các thuộc tính như `top`, `right`, `bottom`, `left`.
    
- `relative`: Định vị tương đối so với vị trí ban đầu của nó.
    
- `absolute`: Định vị tuyệt đối so với phần tử tổ tiên gần nhất có position khác `static`. Nếu không có, sẽ lấy viewport làm mốc.
    
- `fixed`: Gắn cố định với viewport.
    
- `sticky`: Giống relative, nhưng chuyển sang fixed khi scroll đến vị trí.
    

> Các thuộc tính liên quan: `top`, `right`, `bottom`, `left`

---
# Z-index

- Xác định thứ tự lớp (stacking order) của phần tử. Giá trị càng cao, nằm càng trên.
- Liên quan đến `position` khi thiết lập vị trí có thể đè lên nhau.

---
# Overflow

Thuộc tính `overflow` trong CSS dùng để **xử lý khi nội dung vượt ra ngoài kích thước (chiều rộng hoặc chiều cao) của phần tử** --> Xảy ra khi ta thiết lập `width` và `height` cho 1 thẻ và nội dung nếu quá dài sẽ tràn ra ngoài

- `visible` (mặc định): Nội dung vượt ra ngoài vẫn hiển thị.
    
- `hidden`: Nội dung vượt ra bị ẩn.
    
- `scroll`: Luôn hiện thanh cuộn.
    
- `auto`: Tự động hiện thanh cuộn khi cần.


- `overflow-x`, `overflow-y`: điều khiển riêng theo chiều ngang/dọc.
    
- `overflow-wrap`: xử lý khi từ quá dài không xuống dòng.

---
# Float

Thuộc tính `float` trong CSS dùng để **đẩy phần tử sang trái hoặc phả**

- `left`: Phần tử nổi bên trái.
    
- `right`: Phần tử nổi bên phải.
    
- `none` (mặc định): Không float.
    
- `inherit`: Kế thừa float từ cha.

**Lưu ý:** Khi một phần tử dùng `float`, nó bị loại khỏi luồng bình thường của tài liệu → cha của nó không tự động co theo chiều cao con. --> Dùng `clear`

---
# Clear

- `none` (mặc định): Không đẩy phần tử xuống.
    
- `left`: Đẩy xuống dưới phần tử float left.
    
- `right`: Đẩy xuống dưới phần tử float right.
    
- `both`: Đẩy xuống dưới cả left và right.
    
- `inherit`: Kế thừa từ phần tử cha.

---
# Đơn vị của kích thước

**Đơn vị tuyệt đối:** px, cm ,mm, pt, pc,in

**Đơn vị tượng đối:**

- **Đơn vị liên quan đến font chữ**

![[Pasted image 20260317214939.png]]

- **em** dựa vào kích thước của phần tử cha trực tiếp.
	
- **rem** dựa vào kích thước của phần tử gốc (html).

- **Đơn vị liên quan đến viewport**
![[Pasted image 20260317214946.png]]

---
# Pseudo-classes

```css
selector:pseudo-class {
  property: value;
}
```

- `:link` — liên kết chưa được truy cập
    
- `:visited` — liên kết đã được truy cập
    
- `:hover` — khi di chuột qua
    
- `:active` — khi liên kết đang được click
    
- `:first-child` — phần tử đầu tiên trong cha
    
- `:lang(language)` — chọn phần tử theo ngôn ngữ
    
- `:root` — phần tử gốc (html), dùng để khai báo biến CSS

---
# Pseudo-elements

```css
selector::pseudo-element {
  property: value;
}
```

- `::first-line` — định dạng dòng đầu tiên của text
    
- `::first-letter` — định dạng chữ cái đầu tiên
    
- `::before` — chèn nội dung trước nội dung chính
    
- `::after` — chèn nội dung sau nội dung chính
    
- `::marker` — định dạng ký hiệu của list
    
- `::selection` — phần được chọn bởi người dùng

---
# Opacity

- `opacity`: giá trị từ `0.0` (trong suốt) đến `1.0` (rõ hoàn toàn)

---
# Box-sizing

- `content-box` (mặc định): `width` và `height` chỉ tính cho phần **nội dung**, không bao gồm `padding` và `border` (ví dụ: width = 100px mà padding = 10px thì width phải cộng thêm padding)
    
- `border-box`: `width` và `height` bao gồm cả **nội dung + padding + border**. Dễ kiểm soát kích thước chính xác hơn (width = 100px mà padding = 10px thì width vẫn bằng 100px).

```css
* {
  box-sizing: border-box;
}
```

---
# Các hàm trong CSS

- `var(--variable-name)`: dùng biến CSS
    
- `linear-gradient()`: tạo hiệu ứng chuyển màu
    
- `rgba()` / `rgb()`: định nghĩa màu với độ trong suốt
    
- `calc()`: tính toán giá trị CSS
    
- `attr()`: lấy giá trị thuộc tính HTML đưa vào CSS

---
# Độ ưu tiên trong CSS (Specificity)

1. `!important`: ưu tiên cao nhất
    
2. Internal/External CSS: đoạn được gọi sau sẽ ghi đè đoạn trước
    
3. Inline style: 1000
    
4. ID selector (`#id`): 100
    
5. Class selector (`.class`): 10
    
6. Tag selector (`div`, `p`, ...): 1
    
7. Equal specificity: cái nào viết sau sẽ được áp dụng
    
8. Universal selector (`*`) và các thuộc tính kế thừa có độ ưu tiên thấp nhất

---
# Transform

**Dịch chuyển (Translate)**

- `translateX(px)`: theo trục X
    
- `translateY(px)`: theo trục Y
    
- `translate(x, y)`: theo cả hai trục

**Xoay (Rotate)**

- `rotate(deg)`: xoay theo độ hoặc radian

**Phóng to/thu nhỏ (Scale)**

- `scaleX(number)`: theo trục X
    
- `scaleY(number)`: theo trục Y
    
- `scale(x, y)`: theo cả hai trục

**Nghiêng (Skew)**

- `skewX(angle)`: nghiêng theo trục X
    
- `skewY(angle)`: nghiêng theo trục Y
    
- `skew(x, y)`: nghiêng theo cả hai

---
# Form

**Cấu trúc cơ bản**

```css
<form action="" target="" method="" autocomplete="" novalidate>
  <label for=""></label>
  <input
    name=""
    value=""
    readonly
    required
    placeholder=""
    pattern=""
    autofocus
    disabled
    size=""
    maxlength=""
    step=""
    multiple
    min=""
    max=""
    formnovalidate
    formtarget=""
    formmethod=""
    formenctype=""
    form=""
    formaction=""
  />
</form>
```

**Các thuộc tính quan trọng:**

- `action`: Đường dẫn đến nơi xử lý dữ liệu khi form được submit.
    
- `method`: `get` (gửi qua URL) hoặc `post` (ẩn trong body).
    
- `autocomplete`: `on` / `off` – bật/tắt tự động điền.
    
- `novalidate`: Bỏ qua kiểm tra hợp lệ khi submit.

**Các loại input**

| **Type**                  | **Mô tả**                                                                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `<input type="text">`     | Ô nhập liệu 1 dòng                                                                                                                       |
| `<input type="radio">`    | Nút chọn 1 trong nhiều lựa chọn                                                                                                          |
| `<input type="checkbox">` | Hộp kiểm, chọn nhiều lựa chọn                                                                                                            |
| `<input type="submit">`   | Nút gửi form                                                                                                                             |
| `<input type="button">`   | Nút bấm đơn lẻ, không gửi form                                                                                                           |
| `<input type="password">` | Ô nhập mật khẩu (ẩn ký tự)                                                                                                               |
| Các type khác:            | `reset`, `color`, `date`, `email`, `file`, `month`, `number`, `range`, `search`, `tel`, `time`, `url`, `week`, `image`, `datetime-local` |
**Input đặc biệt: `readonly`**

- `readonly`: không cho người dùng sửa nội dung.
    
- `disabled`: không thể tương tác.

---
# `<textarea>`

```css
<form action="">
  <textarea name="..." rows="..." cols="...">...</textarea>
  <input type="submit">
</form>
```

- `rows`: số dòng hiển thị
    
- `cols`: chiều rộng

---
# `<select>` và `<option>`

```css
<form action="">
  <select id="..." name="cars" size="..." multiple>
    <optgroup label="Nhóm A">
      <option value="a1">Option 1</option>
      <option value="a2" selected>Option 2</option>
    </optgroup>
  </select>
</form>
```

- `select`: danh sách lựa chọn
    
- `option`: một lựa chọn cụ thể
    
- `optgroup`: nhóm các option
    
- `multiple`: cho phép chọn nhiều
    
- `selected`: mặc định được chọn
    
- `size`: số lượng lựa chọn hiển thị

---
# `<button>`

```css
<button type="button" onclick="alert('Hello World!')">Click Me!</button>
```

- Dùng để tạo nút có thể chạy JavaScript, không gửi form.

---
# `<fieldset>` và `<legend>`

```css
<form action="">
  <fieldset>
    <legend>Thông tin cá nhân</legend>
    <label for="name">Tên:</label><br>
    <input type="text" id="name" name="name" value=""><br>
  </fieldset>
</form>
```

- `fieldset`: nhóm các input có liên quan
    
- `legend`: tiêu đề nhóm

---
# `<datalist>` – Gợi ý tự động

```css
<form action="/action_page.php">
  <input list="browsers">
  <datalist id="browsers">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Edge">
    <option value="Safari">
    <option value="Opera">
  </datalist>
</form>
```

- `datalist`: chứa các giá trị gợi ý
    
- `list` (thuộc tính của input): liên kết với `id` của datalist

---
# Flexbox

CSS Flexbox (Flexible Box Layout) giúp tạo **bố cục một chiều (một hàng hoặc một cột)**, hỗ trợ **căn chỉnh, giãn cách, sắp xếp lại phần tử** một cách linh hoạt mà không cần float hoặc positioning phức tạp.

Flexbox gồm 2 thành phần: `flex container` và `flex item`

**Cấu trúc**

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.container {
	display: flex;
}
```

![[Pasted image 20260317214955.png]]

**`main axis (trục chính)`**:
- Là trục chính mà các phần tử con (flex items) được sắp xếp.
	
- Chiều của trục chính phụ thuộc vào giá trị của `flex-direction` (mặc định là `row`).

**`main start & main end:`**
- **Main Start:** điểm bắt đầu của trục chính.
    
- **Main End:** điểm kết thúc của trục chính.
    
- Các flex items được xếp từ main start đến main end.

**`main size`**: Là kích thước của một flex item theo chiều của trục chính

**`cross axis (trục phụ)`**
- Là trục **vuông góc với trục chính**.
	
- Trục này ảnh hưởng đến cách căn chỉnh các item theo chiều dọc (nếu `flex-direction: row`).

**`cross start & cross end`**
- **Cross Start:** điểm bắt đầu của trục phụ.
    
- **Cross End:** điểm kết thúc của trục phụ.
    
- Các item có thể giãn theo trục này nếu dùng `align-items` hoặc `align-self`.

**`cross size`**: Là kích thước của một flex item theo chiều của trục phụ

---
## Các thuộc tính của **Flex Container**

`flex-direction`

> Xác định hướng chính (main axis) của container.


```css
flex-direction: row | row-reverse | column | column-reverse;
```

- `row` _(mặc định)_: trái → phải
    
- `column`: trên → dưới
    
- `row-reverse`: phải → trái
	
- `column-reverse`: dưới → trên

---
`flex-wrap`

> Cho phép item tự động xuống dòng khi không đủ không gian.

```css
flex-wrap: nowrap | wrap | wrap-reverse;
```

- `nowrap` _(mặc định)_: không xuống dòng
    
- `wrap`: xuống dòng khi cần
    
- `wrap-reverse`: xuống dòng ngược (dưới lên)

---
`flex-flow`

> Thuộc tính rút gọn của `flex-direction` và `flex-wrap`

```css
flex-flow: <flex-direction> <flex-wrap>;
```

**Ví dụ:**

`flex-flow: row wrap;`

---
`justify-content`

> Căn chỉnh các item **theo chiều chính (main axis)** – thường là **ngang**


```css
justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly;
```

|Giá trị|Mô tả|
|---|---|
|`flex-start`|Canh trái (mặc định)|
|`flex-end`|Canh phải|
|`center`|Căn giữa|
|`space-between`|Các item cách đều, không có khoảng ở đầu/cuối|
|`space-around`|Các item có khoảng cách đều quanh mỗi item|
|`space-evenly`|Khoảng cách giữa mọi phần tử đều bằng nhau|

---
 `align-items`

> Căn chỉnh các item theo **chiều phụ (cross axis)** – thường là **dọc**


```css
align-items: stretch | flex-start | flex-end | center | baseline;
```

| Giá trị      | Mô tả                         |
| ------------ | ----------------------------- |
| `stretch`    | Giãn đầy chiều phụ (mặc định) |
| `flex-start` | Căn đầu chiều phụ             |
| `flex-end`   | Căn cuối chiều phụ            |
| `center`     | Căn giữa chiều phụ            |
| `baseline`   | Căn theo dòng chữ của phần tử |

---
 `align-content`

> Căn chỉnh toàn bộ hàng của item nếu dùng khi container có nhiều dòng (nhiều hàng do `flex-wrap`) (cross axis)

```css
align-content: flex-start | flex-end | center | stretch | space-between | space-around | space-evenly;
```

🔍 **Không hoạt động** nếu các item nằm trên **một dòng duy nhất**.

---
## Các thuộc tính của Flex Items

 `order`

> Sắp xếp thứ tự hiển thị của item


```css
.item {   order: <number>; /* mặc định: 0 */ }
```

- Giá trị thấp hơn sẽ hiển thị trước.

---
`flex-grow`

> Điều chỉnh khả năng **giãn ra** khi còn không gian


```css
.item {   flex-grow: <number>; /* mặc định: 0 */ }
```

- `0`: không giãn
    
- `1`: giãn đều theo phần trăm không gian còn trống

---
 `flex-shrink`

> Điều chỉnh khả năng **thu nhỏ lại** khi không đủ chỗ


```css
.item {   flex-shrink: <number>; /* mặc định: 1 */ }
```

---
`flex-basis`

> Kích thước cơ bản ban đầu của item (trước khi grow/shrink)

```css
.item {   flex-basis: <length> | auto; }
```

---
 `flex` (shorthand)

> Gộp `flex-grow`, `flex-shrink`, `flex-basis`


```css
.item {   flex: <grow> <shrink> <basis>; }
```

**Ví dụ:**

`flex: 1 0 100px;`

---
 `align-self`

> Căn chỉnh riêng lẻ item theo chiều phụ, **ghi đè** `align-items` của container (cross axis)

```css
.item {   align-self: auto | flex-start | flex-end | center | baseline | stretch; }
```

---
# Grid

**CSS Grid Layout** là một hệ thống layout 2 chiều trong CSS, cho phép chia bố cục **thành hàng (rows) và cột (columns)**, đồng thời kiểm soát vị trí từng phần tử một cách dễ dàng và chính xác.

- 👉 **Flexbox**: tốt cho bố cục **1 chiều**, đơn giản, căn giữa, navbar, hàng/cột linh hoạt.
    
- 👉 **Grid**: tốt cho bố cục **2 chiều**, chính xác, phức tạp như dashboard, layout toàn trang.

| Nhu cầu                                        | Nên dùng gì? |
| ---------------------------------------------- | ------------ |
| Thanh điều hướng (nav bar)                     | Flexbox      |
| Danh sách sản phẩm giãn theo chiều ngang       | Flexbox      |
| Bố cục trang chính có sidebar, content, footer | Grid         |
| Trang dashboard có nhiều ô dữ liệu             | Grid         |
| Muốn điều khiển vị trí chính xác               | Grid         |
| Muốn các phần tử co giãn theo nội dung         | Flexbox      |

**Grid gồm 2 thành phần chính:** `Grid Container` và `Grid Items`

**Các thuật ngữ:**

| Thuật ngữ          | Mô tả                                             |
| ------------------ | ------------------------------------------------- |
| **Grid Container** | Phần tử cha với `display: grid`                   |
| **Grid Items**     | Phần tử con trực tiếp của container               |
| **Grid Lines**     | Đường kẻ chia giữa các cột và hàng (đánh số từ 1) |
| **Grid Tracks**    | Dải giữa 2 grid lines (tức là hàng/cột)           |
| **Grid Cell**      | Ô nhỏ nhất                                        |
| **Grid Area**      | Một vùng gồm nhiều ô                              |

**Đơn vị hay dùng **

| Đơn vị     | Ý nghĩa                                                     |
| ---------- | ----------------------------------------------------------- |
| `px`, `em` | Cố định                                                     |
| `%`        | Tỉ lệ so với phần tử cha                                    |
| `fr`       | Fractional unit (chia phần không gian còn lại theo phân số) |
| `auto`     | Tự động chỉnh kích thước                                    |

**Cấu trúc cơ bản**

```html
<div class="grid-container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 cột bằng nhau */
  gap: 10px;
}
```

---
## Các thuộc tính của Colums/Rows

`column-gap` - `row-gap`

> Specify the gap between the columns/rows in a grid.

```css
.container {  
  display: grid;  
  column-gap: 50px;
  row-gap: 30px;
}
```

---
`gap` 

> Shorthand property for `row-gap` and `column-gap`.


```css
.container {  
  display: grid;  
  gap: 50px 100px; 
  gap: 30px;
}
```

- `row-gap` = 50px, `column-gap` = 100px
- `row-gap` = `column-gap` = 30

---
**Specify where to start and end a grid item (using grid lines)**

![[Pasted image 20260317215002.png]]

`grid-column-start` - `grid-column-end`

> Specify where to start/end a grid item (horizontally).

```css
.item1 {  
  grid-column-start: 1;  
  grid-column-end: 3;
}
```

- Place the first grid item at column-line 1, and let it end on column-line 3

---
`grid-column`

> Shorthand property for the `grid-column-start` and the `grid-column-end`

```css
.item1 {  
  grid-column: 1 / span 2;
}
```

- Place the first grid item at column-line 1, and let it span 2 columns

```css
.item1 {  
  grid-column: 1 / 4;
}
```

- Make "item1" start on column 1 and end before column 4

---
`grid-row-start` - `grid-row-end`

> Specify where to start/end a grid item (vertically).

```css
.item1 {  
  grid-row-start: 1;  
  grid-row-end: 3;
}
```

- Place the first grid item at row line 1, and let it end on row line 3

---
`grid-row`

> Shorthand property for the `grid-row-start` and the `grid-row-end`

```css
.item1 {  
  grid-row: 1 / span 2;
}
```

- Place the first grid item at row-line 1, and let it span 2 rows

```css
.item1 {  
  grid-row: 1 / 4;
}
```

- Make "item1" start on row-line 1 and end before row-line 4

---
## Các thuộc tính của Grid Container

`display: grid` - `display: inline-grid`

> Sử dụng grid layout

```css
.container {
  display: grid;
}
```

---
 `grid-template-columns`

> Xác định số lượng và kích thước **cột**.

```css
.grid-container {   
  display: grid;  
  grid-template-columns: 200px 1fr 2fr;
}
```

📌 `fr` = fraction (tỉ lệ phần còn lại).
📌 Tạo 3 cột với width cột 1 là 200px, cột 2 có width = 1fr, cột 3 = 2fr     

If you want your grid layout to contain 4 columns, specify the width of the 4 columns, or "auto" if all columns should have the same width.

```css
.grid-container {   
  display: grid;  
  grid-template-columns: auto auto auto auto;
}
```

If you have more than 4 grid items in a 4 columns grid, the grid will automatically add a new row to put the items in.

---
`grid-template-rows`

> Xác định kích thước **hàng**.

```css
.grid-container {  
  display: grid;  
  grid-template-rows: 80px 200px;
}
```

Notice that the first row in the grid above is 80px high and the second row is 200px high. The next rows will use auto as default.

---
`justify-content`

> Căn chỉnh toàn bộ lưới theo trục ngang (nếu có dư không gian).

```css
justify-content: center | space-evenly | space-between | space-around | stretch | start | end;
```

---
`align-content`

> Căn chỉnh toàn bộ lưới theo trục dọc (nếu có dư không gian).

```css
align-content: center | space-evenly | space-between | space-around | stretch | start | end;
```

---
`place-content`

> Shorthand property for the `align-content` and the `justify-content`

```css
.grid-container {  
  display: grid;  
  place-content: start center;
}
```

- `align-content` = 'start' and `justify-content` = 'center'

```css
.grid-container {  
  display: grid;  
  place-content: end;
}
```

- both `align-content` and `justify-content` values are 'end'

---
`justify-items`

> Căn chỉnh các item bên trong ô theo **trục ngang**.

```css
.container {
  display: grid;
  justify-items: start | end | center | stretch;
}
```

---
`align-items`

> Căn chỉnh các item bên trong ô theo **trục dọc**.

```css
.container {
  display: grid;
  align-items: start | end | center | stretch;
}
```

---
`place-items`

> Rút gọn của `align-items` và `justify-items`.

---
`grid-template-areas`

> Gán tên cho vùng (area) để dễ bố trí item, giúp bạn tạo layout theo kiểu “gọi tên”.
> You can name grid items by using the `grid-area` property, and then reference to the name in the `grid-template-areas` property.

```css
grid-template-areas:
  "header header"
  "sidebar main"
  "footer footer";
```

- `header` chiếm 2 cột trên cùng,
    
- `sidebar` và `main` nằm cạnh nhau ở hàng giữa,
    
- `footer` chiếm 2 cột ở hàng cuối.

---
`grid-template`

> Rút gọn `grid-template-rows`, `grid-template-columns`, và `grid-template-areas`.

```css
grid-template: 
  "header header" 50px
  "sidebar main" 1fr
  "footer footer" 30px / 150px 1fr;
```

---
`grid-auto-rows`

> Kích thước của **hàng tự động tạo ra** (khi có nhiều item hơn hàng đã định nghĩa).

---
`grid-auto-columns`

> Kích thước của **cột tự động tạo ra**.

---
`grid-auto-flow`

Điều khiển cách các item tự động chảy vào lưới.

---
## Các thuộc tính của Grid Items

`grid-area`

1.   **shorthand property for the `grid-row-start`, `grid-column-start`, `grid-row-end` and the `grid-column-end`**

```css
.item4 {  
  grid-area: 1 / 2 / 3 / 2;
}
```

- Make "item4" start on row-line 1 and column-line 2, and end on row-line 3 and column line 2

```css
.item4 {  
  grid-area: 1 / 1 / span 4 / span 1;
}
```

- Make "item4" start on row-line 1 and column-line 1, and span 4 rows and 1 column

2. 

	**The `grid-area` property can also be used to assign names to grid items.**
	
	**The named grid items can then be referred to by the `grid-template-areas` property of the grid container.**

```css
.item1 {  
  grid-area: myArea;
}  
  
.grid-container {  
  grid-template-areas: 'myArea myArea myArea myArea myArea';
}
```

- Item1 gets the name "myArea" and spans all five columns in a five columns grid layout

```css
.item1 {  
  grid-area: myArea;
}  
  
.grid-container {  
  grid-template-areas: 'myArea myArea myArea . .';
}
```

- Let "myArea" span three columns in a five columns grid layout (two columns left are for grid items with no name)

3. **The `grid-area` property can also be used to define the order of the grid items.**

```css
/* place in row 1 column 3 */  
.item1 {grid-area: 1 / 3;}  
  
/* place in row 2 column 3 */  
.item2 {grid-area: 2 / 3;}  
  
/* place in row 1 column 1 */  
.item3 {grid-area: 1 / 1;}  
  
/* place in row 1 column 2 */  
.item4 {grid-area: 1 / 2;}  
  
/* place in row 2 column 1 */  
.item5 {grid-area: 2 / 1;}  
  
/* place in row 2 column 2 */  
.item6 {grid-area: 2 / 2;}
```

- The first grid item in the HTML code does not have to appear as the first item in the grid.

---
`justify-self`

> Căn chỉnh **từng item riêng lẻ** trong ô theo chiều ngang, ghi đè `justify-items`.

```css
.item {
  justify-self: start | end | center | stretch;
}
```

---
`align-self`

> Căn chỉnh **từng item riêng lẻ** trong ô theo chiều dọc, ghi đè `align-items`.

```css
.item {
  align-self: start | end | center | stretch;
}
```

---
`place-self`

> Rút gọn của `align-self` và `justify-self`.

---
# Responsive with Grid system

## Nguyên tắc chung về responsive

| Nguyên tắc           | Mô tả                                                                                                                                     |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Mobile-first**     | Thiết kế từ màn hình nhỏ nhất rồi mở rộng ra                                                                                              |
| **Breakpoints**      | Dùng các điểm dừng như `768px`, `1024px`, `1280px` để thay đổi layout, font, v.v.                                                         |
| **Fluid layout**     | Dùng đơn vị linh hoạt như `%`, `em`, `rem`, `vw`, `vh` thay vì `px` cứng nhắc, tốt nhất là dùng `em` --> convert `px` to `em`, 16px = 1em |
| **Ẩn/hiện nội dung** | Tùy chỉnh hiển thị thành phần theo thiết bị                                                                                               |
| **Flexbox/Grid**     | Sử dụng layout hiện đại để bố trí khối linh hoạt                                                                                          |

---
## So sánh cách làm responsive giữa các công cụ

| Tiêu chí                 | CSS thuần                                            | Tailwind CSS                         | Bootstrap                            |
| ------------------------ | ---------------------------------------------------- | ------------------------------------ | ------------------------------------ |
| **Tư duy**               | Tự viết hoàn toàn, kiểm soát 100%                    | "Mobile first", viết theo breakpoint | "Mobile first", theo hệ thống grid   |
| **Breakpoint**           | Tự định nghĩa `@media (min-width: 768px)`            | Dùng prefix như `md:`, `lg:`, `xl:`  | Có sẵn class như `d-none d-md-block` |
| **Cú pháp responsive**   | `@media (min-width: 768px) { .box { width: 50%; } }` | `<div class="w-full md:w-1/2">`      | `<div class="col-12 col-md-6">`      |
| **Dễ học**               | Linh hoạt nhưng cần nhớ CSS                          | Nhanh, tiện, hơi khó đọc nếu dài     | Dễ học nếu đã quen với grid          |
| **Tái sử dụng code**     | Cao (nếu tổ chức tốt)                                | Trung bình (utility class-based)     | Trung bình                           |
| **Giao diện mẫu có sẵn** | Không có                                             | Không có, cần build                  | Có (cards, navbar, modal, ...)       |

---
## Viewport

`viewport` là vùng hiển thị nội dung của trình duyệt trên thiết bị. Trên thiết bị di động, mặc định trình duyệt sẽ cố gắng hiển thị toàn bộ nội dung giống như trên desktop, làm cho nội dung bị thu nhỏ và khó đọc.

Để kiểm soát điều này, ta sử dụng thẻ meta `viewport` trong HTML.

```css
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- `width=device-width`: Chiều rộng của viewport sẽ bằng chiều rộng thật của thiết bị (màn hình).
    
- `initial-scale=1.0`: Zoom ban đầu là 100%.

---
## Breakpoint

Là những điểm/vị trí mà bố cục website sẽ thay đổi - thích ứng để tạo nên giao diện responsive

các **breakpoints phổ biến**:

- `max-width: 480px` → Điện thoại nhỏ
    
- `max-width: 768px` → Tablet
    
- `max-width: 1024px` → Laptop
    
- `max-width: 1280px` → Desktop

Hoặc có thể tìm hiểu thêm các breakpont phổ biến:  `media query common breakpoint`

---
## @media

It uses the `@media` rule to include a block of CSS properties only if a certain condition is true.

```css
@media not|only|and|or mediatype and|, (mediafeature and|or|not mediafeature) {
	CSS-Code;
}
```

1. **Mediatypes**
- print
- screen
- speech
- all (default)

2. **media feature**
- min-witdth
- max-width
- min-resolution
- orientation

---
# Phương thức `.toggle()`

`.toggle()` là **phương thức trong JavaScript**, thuộc đối tượng `classList`, dùng để **thêm hoặc xóa một class** khỏi phần tử HTML.

```js
document.body.classList.toggle("show-chatbot");
```

`.toggle("show-chatbot")`: là một phương thức cho phép:

- **Thêm** class `"show-chatbot"` nếu nó **chưa có**.
    
- **Xóa** class `"show-chatbot"` nếu nó **đã có**.

**💡 Thường dùng để:**

- Bật/tắt hiển thị cửa sổ chatbot, menu, sidebar, modal,...
    
- Kết hợp với CSS selector như:

```css
body.show-chatbot .chatbot-popup {
  opacity: 1;
  visibility: visible;
}
```