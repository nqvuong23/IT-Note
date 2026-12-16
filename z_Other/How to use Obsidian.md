## 1. Tiêu đề (Headings)

```
# H1 
## H2 
### H3 
#### H4 
##### H5 
###### H6
```

---
## 2. Định dạng văn bản

```
**Bold**
*Italic*
***Bold + Italic***
~~Strikethrough~~
==Highlight==      
```

Kết quả:

- **Bold**
    
- _Italic_
    
- _**Bold + Italic**_
    
- ~~Strikethrough~~
    
- ==Highlight==

---
## 3. Đoạn trích dẫn (Blockquote)

```
> Đây là một blockquote
>> Blockquote lồng nhau
```

---
## 4. Danh sách (Lists)

### 4.1 Unordered list

```
- Item
- Item
  - Sub item
```

### 4.2 Ordered list

```
1. Item
2. Item
   3. Sub item
```

---
## 5. Checklist / Task 

| Syntax  | Description |
| ------- | ----------- |
| `- [ ]` | to-do       |
| `- [/]` | incomplete  |
| `- [x]` | done        |
| `- [-]` | canceled    |
| `- [>]` | forwarded   |
| `- [<]` | scheduling  |
| `- [?]` | question    |
| `- [!]` | important   |
| `- [*]` | star        |
| `- ["]` | quote       |
| `- [l]` | location    |
| `- [b]` | bookmark    |
| `- [i]` | information |
| `- [S]` | savings     |
| `- [I]` | idea        |
| `- [p]` | pros        |
| `- [c]` | cons        |
| `- [f]` | fire        |
| `- [k]` | key         |
| `- [w]` | win         |
| `- [u]` | up          |
| `- [d]` | down        |

---
## 6. Code

### 6.1 Inline code

```
`console.log("Hello")`
```

### 6.2 Code block

```js
function hello() {
  console.log("Hello");
}
```

---
## 7. Liên kết (Links)

### 7.1 Link thường

```
[Google](https://google.com)
```

### 7.2 Internal link 

```
[[Tên note]]
[[Tên note|Alias]]
[[Tên Note#Tên Heading]]
[[Folder/Tên note]]
```

---
## 8. Embed nội dung

```
![[Tên note]]
![[image.png]]
![[file.pdf]]
```

---
## 9. Hình ảnh

```
![Alt text](image.png)
![Alt text|300](image.png)   # Resize (Obsidian)
```

---
## 10. Bảng (Tables)

```
| Cột 1 | Cột 2 |
|------|------|
| A    | B    |
| C    | D    |
```

---
## 11. Gạch ngang (Horizontal rule)

```
---
***
___
```

---
## 12. Callouts / Admonitions

```
> [!note]
> Nội dung note
```

Các loại phổ biến:

```
> [!note]
> [!info]
> [!tip]
> [!success]
> [!question]
> [!warning]
> [!danger]
> [!bug]
> [!example]
> [!quote]
> [!abstract]
> [!todo]
> [!help]
> [!failure]
```

Có thể mở/đóng:

```
> [!warning]- Đóng mặc định
> Nội dung

> [!info]+ Mở mặc định
> Nội dung
```

Thêm title tuỳ ý

```
> [!tip] Mẹo hay
> Dùng IAM Role thay cho Access Key
```

---
## 13. Footnote

```
Đây là footnote[^1]

[^1]: Nội dung footnote
```

---
## 14. Tag 

```
#devops
#aws/ec2
#study/markdown
```

---
## 15. Math (LaTeX)

| Cách viết                        | Cú pháp Markdown | Ví dụ             |
| -------------------------------- | ---------------- | ----------------- |
| Công thức trong dòng (Inline)    | `$...$`          | `$a^2+b^2=c^2$`   |
| Công thức riêng một dòng (Block) | `$$...$$`        | `$$a^2+b^2=c^2$$` |

**Phép toán cơ bản:**

| Ký hiệu   | Mã LaTeX  |
| --------- | --------- |
| +         | `+`       |
| -         | `-`       |
| $\times$  | `\times`  |
| $\div$    | `\div`    |
| $\pm$     | `\pm`     |
| $=$       | `=`       |
| $\equiv$  | `\equiv`  |
| $\neq$    | `\neq`    |
| $\approx$ | `\approx` |
| $\leq$    | `\leq`    |
| $\geq$    | `\geq`    |
| $\infty$  | `\infty`  |
| $\propto$ | `\propto` |

**Lũy thừa và chỉ số:** **Lưu ý:** Dùng `{}` khi số mũ hoặc chỉ số có nhiều ký tự.

| Ký hiệu   | Mã LaTeX  |
| --------- | --------- |
| $x^2$     | `x^2`     |
| $x^{10}$  | `x^{10}`  |
| $a_i$     | `a_i`     |
| $a_{ij}$  | `a_{ij}`  |
| $x_i^2$   | `x_i^2`   |
| $x^{n+1}$ | `x^{n+1}` |

**Phân số và căn thức:**

| Ký hiệu              | Mã LaTeX             |
| -------------------- | -------------------- |
| $\frac{a}{b}$        | `\frac{a}{b}`        |
| $\frac{x+1}{x-1}$    | `\frac{x+1}{x-1}`    |
| $\sqrt{x}$           | `\sqrt{x}`           |
| $\sqrt[3]{x}$        | `\sqrt[3]{x}`        |
| $\frac{1}{\sqrt{x}}$ | `\frac{1}{\sqrt{x}}` |

---
## 16. Heading Link (Link tới tiêu đề)

```
[[Note#Heading]]
[[Note#Heading|Alias]]
```


---
## 17. Comment (Không hiển thị)

```
%% Đây là comment trong Obsidian %%
```

---
## 18. Thêm Properties (metadata của file)

- Bắt buộc phải thêm syntax `---`ở đầu file (dòng 1)

```
---

---
```
