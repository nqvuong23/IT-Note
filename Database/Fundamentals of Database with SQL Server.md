# I. Hệ Quản Trị Cơ Sở Dữ Liệu (DBMS)

## 1. DBMS là gì?

Một hệ quản trị cơ sở dữ liệu (**Database Management System - DBMS**) như **SQL Server, MySQL** hoạt động như một **dịch vụ chạy nền** trên thiết bị, lắng nghe kết nối từ client, xử lý truy vấn và trả về dữ liệu.

---

## 2. Cách hoạt động của DBMS

### a. Chạy ngầm dưới dạng dịch vụ

- DBMS hoạt động như một **tiến trình nền** (**background process/service**).
    
- Mở **cổng mạng** (port) để lắng nghe kết nối từ client.

### b. Quy trình xử lý truy vấn

1. **Lắng nghe kết nối** từ client (ứng dụng, trình duyệt, terminal, v.v.).
    
2. **Nhận & xử lý truy vấn SQL** (`SELECT, INSERT, UPDATE, DELETE`).
    
3. **Truy xuất dữ liệu** từ file hệ thống hoặc bộ nhớ.
    
4. **Trả kết quả** về cho client.

---

## 3. Mô hình Client-Server của DBMS

- **Server**: Dịch vụ cơ sở dữ liệu chạy trên máy chủ.
    
- **Client**: Ứng dụng hoặc người dùng gửi truy vấn (VD: Node.js, C#, Python, MySQL Workbench, SSMS).
    

Ví dụ:

- **SQL Server** chạy dịch vụ `MSSQLSERVER`, mở cổng **1433**.
    
- Khi dùng **SSMS**, truy vấn được gửi đến SQL Server qua cổng này.
    

---

## 4. Cách DBMS lưu trữ dữ liệu

### a. File hệ thống

- **SQL Server**: Lưu dữ liệu trong file **`.mdf` (Primary Data File) và `.ldf` (Log File)**.
    
- **MySQL**:
    
    - **Linux**: `/var/lib/mysql/`
        
    - **Windows**: `C:\ProgramData\MySQL\MySQL Server\Data\`
        

### b. Cách DBMS lấy dữ liệu

- **Bộ nhớ cache (Buffer Pool)**: Dữ liệu truy vấn trước đó có thể được lưu tạm ở đây.
    
- **Ổ đĩa (Storage Engine)**: Nếu dữ liệu chưa có trong cache, DBMS đọc từ file lưu trữ.
    

---

## 5. Kiểm soát quyền truy cập trong DBMS

DBMS có cơ chế **phân quyền** để bảo vệ dữ liệu:

- **User**: Người dùng.
    
- **Role**: Nhóm quyền hạn.
    
- **Privileges**: Các quyền (`SELECT, INSERT, UPDATE, DELETE`).

# II. Câu lệnh query trong SQL Server

![[Pasted image 20260317154255.png]]

![[Pasted image 20260317154312.png]]

## 1. Cấu trúc cơ bản

### Chọn cơ sở dữ liệu đang sử dụng:  `USE database_name;`

### Batch và Transaction:

- **Batch**: Tập hợp nhiều câu lệnh SQL thực thi cùng nhau.
    
- **Transaction**: Đảm bảo tính **ACID** khi thay đổi dữ liệu.

### Xuất thông tin lên màn hình:

```
PRINT 'Thông báo hiển thị!';
RAISERROR ('Có lỗi xảy ra!', 16, 1);
```

### Ngăn SQL Server hiển thị số dòng bị ảnh hưởng:  `SET NOCOUNT ON;`

### Quy tắc đặt tên:

- **Tên bảng/cột có khoảng trắng**: Đặt trong `[ ]` hoặc `" "`.
    
- **Giá trị văn bản**: Đặt trong `' '`.

---
## 2. Thứ tự thực thi trong SQL:

```
SELECT → FROM → JOIN → WHERE → GROUP BY → HAVING → ORDER BY
```

---
## 3. Câu lệnh truy vấn dữ liệu (SELECT)

### Chọn cột từ bảng:

```
SELECT column_name1, column_name2 FROM table_name;
```

### Lấy giá trị duy nhất (không trùng lặp):

```
SELECT DISTINCT column_name FROM table_name;
```

### Lọc dữ liệu (`WHERE` + toán tử):

```
SELECT column_name FROM table_name WHERE condition;
```

- **Toán tử**: `AND`, `OR`, `NOT`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`.

### Sắp xếp dữ liệu (`ORDER BY`):

```
SELECT column_name FROM table_name ORDER BY column_name ASC/DESC;
```

---
## 4. Thao tác với dữ liệu

### Chèn dữ liệu (`INSERT INTO`):

```
INSERT INTO table_name (column1, column2, ...) VALUES ('value1', 'value2', ...);
```
### Kiểm tra giá trị `NULL`:

```
SELECT column_name FROM table_name WHERE column_name IS NULL/NOT NULL;
```

### Cập nhật dữ liệu (`UPDATE`):

```
UPDATE table_name SET column1 = value1, column2 = value2 FROM other_table WHERE condition;
```

⚠ **Cần có `WHERE` để tránh cập nhật toàn bộ bảng**.

### Xóa dữ liệu (`DELETE`):

```
DELETE FROM table_name WHERE condition;
```

⚠ **Cần có `WHERE` để tránh xóa toàn bộ bảng**.

---
## 5. Truy vấn nâng cao

### Giới hạn số bản ghi (`SELECT TOP`):

```
SELECT TOP (number|percent) column_name(s) FROM table_name WHERE condition;
```

- **`WITH TIES`**: Trả về các bản ghi có giá trị tương đương với bản ghi cuối cùng trong tập kết quả.

### Hàm tổng hợp:

```
SELECT MIN(column_name), MAX(column_name) FROM table_name WHERE condition; SELECT COUNT(column_name) FROM table_name WHERE condition; 
SELECT SUM(column_name) FROM table_name WHERE condition; 
SELECT AVG(column_name) FROM table_name WHERE condition;
```

### Tìm kiếm mẫu dữ liệu (`LIKE` + `WILDCARD`):

```
SELECT * FROM Customers WHERE Country LIKE 'Spain';  -- Chính xác 
SELECT * FROM Customers WHERE Country LIKE '_p%';  -- Chữ thứ 2 là 'p'
```

- `%` = Bất kỳ chuỗi nào.
    
- `_` = Một ký tự bất kỳ.

| SYMBOL | DESCRIPTION |
|--------|----------------------------------------------|
| `%`    | Đại diện cho không hoặc nhiều ký tự        |
| `_`    | Đại diện cho 1 ký tự duy nhất               |
| `[ ]`  | Đại diện cho 1 ký tự bất kỳ trong dấu ngoặc, vd: `[bsp]` |
| `^`    | Đại diện cho 1 ký tự bất kỳ **không** trong dấu ngoặc, vd: `[^af]` |
| `-`    | Đại diện cho bất kỳ ký tự đơn nào trong phạm vi, vd: `[a-f]` (a, b, c, d, e, f) |

### Chọn trong danh sách (`IN`):

```
SELECT column_name FROM table_name WHERE column_name IN (value1, value2, ...);
```

### Chọn trong khoảng (`BETWEEN`):

```
SELECT column_name FROM table_name WHERE column_name BETWEEN value1 AND value2;
```

---
## 6. Đặt tên thay thế (`ALIASES`):

```
SELECT column_name AS alias_name FROM table_name; 
SELECT table_name.column_name AS alias_name FROM table_name;
```

Ví dụ kết hợp nhiều cột:

```
SELECT CustomerName, Address + ', ' + City + ', ' + Country AS FullAddress FROM Customers;
```

---
## 7. Nhóm dữ liệu (`GROUP BY`)

### Cấu trúc:

```
SELECT column_name(s), aggregate_function(column_name) FROM table_name WHERE condition GROUP BY column_name(s) ORDER BY column_name(s);
```

⚠ **Các cột không thuộc hàm tổng hợp phải có trong `GROUP BY`**.

Ví dụ:

```
SELECT Country, COUNT(CustomerID) FROM Customers GROUP BY Country ORDER BY COUNT(CustomerID) DESC;
```

---
## **8. Lệnh JOIN 

Lệnh `JOIN` được sử dụng để kết hợp các bản ghi từ hai hoặc nhiều bảng dựa trên mối quan hệ giữa các cột (khóa chính - khóa ngoại).

![[Pasted image 20260317154337.png]]

### **a. INNER JOIN (JOIN)**

- Chỉ trả về các bản ghi có giá trị trùng khớp ở cả hai bảng.
    
- Khi dùng `JOIN`, mặc định là `INNER JOIN`.

📌 **Cú pháp:**

```
SELECT column_name(s)   FROM table1   INNER JOIN table2 ON table1.column_name = table2.column_name;
```

---
### **b. LEFT JOIN (LEFT OUTER JOIN)**

- Trả về tất cả các bản ghi từ bảng bên trái (`table1`), và các bản ghi khớp từ bảng bên phải (`table2`).
    
- Nếu không có bản ghi khớp ở bảng bên phải, giá trị sẽ là `NULL`.

📌 **Cú pháp:

```
SELECT column_name(s)   FROM table1   LEFT JOIN table2 ON table1.column_name = table2.column_name;
```

---
### **c. RIGHT JOIN (RIGHT OUTER JOIN)**

- Trả về tất cả các bản ghi từ bảng bên phải (`table2`), và các bản ghi khớp từ bảng bên trái (`table1`).
    
- Nếu không có bản ghi khớp ở bảng bên trái, giá trị sẽ là `NULL`.

📌 **Cú pháp:

```
SELECT column_name(s)   FROM table1   RIGHT JOIN table2 ON table1.column_name = table2.column_name;
```

---
### **d. FULL JOIN (FULL OUTER JOIN)**

- Trả về tất cả các bản ghi từ cả hai bảng, khi có sự trùng khớp ở một trong hai bảng.
    
- Nếu không có giá trị khớp, giá trị sẽ là `NULL` ở bảng còn lại.

📌 **Cú pháp:

```
SELECT column_name(s)   FROM table1   FULL OUTER JOIN table2 ON table1.column_name = table2.column_name;
```

---
### **e. CROSS JOIN**

- Trả về **tích Descartes** của hai bảng, tức là kết hợp **tất cả** bản ghi từ bảng này với **tất cả** bản ghi từ bảng kia.

📌 **Cú pháp:

```
SELECT column_name(s)   FROM table1   CROSS JOIN table2;
```

---
## **9. Phép toán tập hợp**

### **a. HỘI: UNION (HOẶC)**

Lệnh `UNION` được sử dụng để kết hợp các tập kết quả của hai hoặc nhiều câu lệnh `SELECT`.

**Cú pháp:**

```
SELECT column_name(s) FROM table1 … 
UNION  
SELECT column_name(s) FROM table2…;
```

**Lưu ý:**

- Số lượng cột, kiểu dữ liệu và thứ tự sắp xếp của mỗi `SELECT` phải khớp.
    
- `UNION` sẽ loại bỏ các bản ghi trùng lặp, nếu muốn giữ lại bản ghi trùng lặp thì dùng `UNION ALL`.

---
### **b. GIAO: INTERSECT (VÀ)**

`INTERSECT` lấy các bản ghi chung giữa hai truy vấn. Kết quả tự động loại bỏ bản ghi trùng lặp.

**Cú pháp:**

```
SELECT column_name(s) FROM table1 … 
INTERSECT 
SELECT column_name(s) FROM table2 …;
```

---
### **c. TRỪ: EXCEPT**

`EXCEPT` trả về các bản ghi từ truy vấn đầu tiên **mà không xuất hiện** trong truy vấn thứ hai.

**Cú pháp:**

```
SELECT column_name(s) FROM table1 … 
EXCEPT 
SELECT column_name(s) FROM table2 …;
```

---
## **10. Lệnh HAVING**

`HAVING` dùng để lọc kết quả sau khi đã nhóm (`GROUP BY`), khác với `WHERE` là lọc trước khi nhóm.

**Cú pháp:**

```
SELECT column_name(s) 
FROM table_name 
WHERE condition 
GROUP BY column_name(s) 
HAVING condition 
ORDER BY column_name(s);
```

> **Khi nào dùng?**  
> Khi cần lọc kết quả sau khi thực hiện phép tính tổng hợp như `SUM()`, `COUNT()`, `AVG()`, `MIN()`, `MAX()`.

---
## **11. Lệnh EXISTS / NOT EXISTS**

Kiểm tra sự tồn tại của bản ghi trong một truy vấn con (`subquery`).

- `EXISTS`: Trả về `TRUE` nếu truy vấn con có ít nhất một bản ghi.
    
- `NOT EXISTS`: Trả về `TRUE` nếu truy vấn con không có bản ghi nào.

**Cú pháp:**

```
SELECT column_name(s)  FROM table_name  WHERE EXISTS (subquery);
```

---
## **12. ANY và ALL**

### **ANY**

- So sánh một giá trị với **bất kỳ giá trị nào** trong tập hợp dữ liệu.
    
- Điều kiện đúng nếu **có ít nhất một** giá trị thỏa mãn.

**Cú pháp:**

```
SELECT column_name  
FROM table_name  
WHERE column_name operator ANY (subquery);
```

### **ALL**

- So sánh một giá trị với **tất cả giá trị** trong tập hợp dữ liệu.
    
- Điều kiện đúng nếu **tất cả** giá trị thỏa mãn.

**Cú pháp:**

```
SELECT column_name  
FROM table_name  
WHERE column_name operator ALL (subquery);
```

---
## **13. SELECT INTO**

Dùng để **sao chép dữ liệu** từ một bảng (hoặc truy vấn) sang một bảng mới.

**Cú pháp:**

```
SELECT column1, column2, ...  INTO new_table [IN externaldb]  FROM existing_table  
WHERE condition;
```

> **Ghi chú:** Nếu `new_table` thuộc **database khác**, cần dùng `IN externaldb`.

---
## **14. INSERT INTO - SELECT**

Dùng để **sao chép dữ liệu** từ một bảng sang một bảng **đã tồn tại**.

**Cú pháp:**

```
INSERT INTO target_table (column1, column2, ...)  SELECT column1, column2, ...  
FROM source_table  
WHERE condition;
```

> **Lưu ý:** Số lượng và kiểu dữ liệu của các cột trong `INSERT INTO` phải khớp với `SELECT`.

---
## **15. Lệnh CASE**

Dùng để thực hiện các phép so sánh điều kiện và trả về giá trị tương ứng.

**Cú pháp:**

```
CASE     
	WHEN condition1 THEN result1     
	WHEN condition2 THEN result2     
	WHEN conditionN THEN resultN     
	ELSE default_result 
END AS column_name;
```

> **Ví dụ:** Phân loại điểm số thành "Giỏi", "Khá", "Trung bình"

```
SELECT student_name,     
	CASE          
		WHEN score >= 85 THEN 'Giỏi'         
		WHEN score >= 70 THEN 'Khá'         
		ELSE 'Trung bình'     
	END AS rank 
FROM students;
```

---
# **III. Tạo và xóa Database/Table**

## **Tạo database mới**

```
CREATE DATABASE <database_name> 
ON 
(NAME = '<File.mdf_name>',  
FILENAME = '<Path>',  
SIZE = ,  
MAXSIZE = ,  
FILEGROWTH = ) -- Tự động tăng kích thước tệp khi đầy 
LOG ON 
(NAME = '<File.ldf_name>',  
FILENAME = '<Path>',  
SIZE = ,  
MAXSIZE = ,  
FILEGROWTH = );
```

- **File .mdf**: Tệp dữ liệu chính trong SQL Server, chứa toàn bộ dữ liệu của CSDL.
    
- **File .ldf**: Tệp nhật ký giao dịch, lưu trữ các thay đổi (thêm, xóa, sửa), giúp phục hồi dữ liệu khi xảy ra sự cố.

## **Xóa database**

```
DROP DATABASE <database_name>;
```

## **Tạo bảng**

```
CREATE TABLE table_name (     
	column1 datatype,     
	column2 datatype,     
	column3 datatype,     
... );
```

## **Xóa bảng**

```
DROP TABLE table_name;
```

## **Xóa dữ liệu trong bảng (không xóa bảng)

```
TRUNCATE TABLE table_name;
```

---
# **IV. Chỉnh sửa bảng (ALTER TABLE)**

## **Thêm cột mới**

```
ALTER TABLE table_name ADD column_name datatype;
```

## **Xóa cột**

```
ALTER TABLE table_name DROP COLUMN column_name;
```

## **Đổi tên cột**

```
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;
```

## **Thay đổi kiểu dữ liệu của cột**

```
ALTER TABLE table_name ALTER COLUMN column_name datatype;
```

---
# **V. Ràng buộc (CONSTRAINTS)**

Ràng buộc giúp kiểm soát tính toàn vẹn của dữ liệu trong bảng.

## **NOT NULL** (Không cho phép giá trị NULL)

```
ALTER TABLE table_name  

ALTER COLUMN column_name datatype NOT NULL;
```

## **UNIQUE** (Đảm bảo dữ liệu không trùng lặp)

```
ALTER TABLE table_name ADD UNIQUE (column_name); 

ALTER TABLE table_name ADD CONSTRAINT constraint_name UNIQUE (column1, column2); -- Xóa ràng buộc 

ALTER TABLE table_name DROP CONSTRAINT constraint_name;
```

## **PRIMARY KEY** (Khóa chính, duy nhất trong bảng)

```
ALTER TABLE table_name ADD PRIMARY KEY (column_name); 

ALTER TABLE table_name ADD CONSTRAINT constraint_name PRIMARY KEY (column1, column2); -- Xóa ràng buộc 

ALTER TABLE table_name DROP CONSTRAINT constraint_name;
```

## **FOREIGN KEY** (Khóa ngoại, liên kết với bảng khác)

```
ALTER TABLE table_name ADD FOREIGN KEY (column_name) REFERENCES other_table(other_column); 

ALTER TABLE table_name ADD CONSTRAINT constraint_name FOREIGN KEY (column_name) REFERENCES other_table(other_column); -- Xóa ràng buộc 

ALTER TABLE table_name DROP CONSTRAINT constraint_name;
```

## **CHECK** (Giới hạn giá trị của cột theo điều kiện)

```
ALTER TABLE table_name ADD CHECK (condition); 

ALTER TABLE table_name ADD CONSTRAINT constraint_name CHECK (condition); -- Xóa ràng buộc 

ALTER TABLE table_name DROP CONSTRAINT constraint_name;
```

## **DEFAULT** (Giá trị mặc định nếu không nhập dữ liệu)

```
ALTER TABLE table_name ADD CONSTRAINT constraint_name DEFAULT default_value FOR column_name; -- Xóa ràng buộc 

ALTER TABLE table_name ALTER COLUMN column_name DROP DEFAULT;
```

---
# **VI. Chỉ mục (INDEX)**

Chỉ mục giúp tăng tốc độ truy vấn nhưng có thể làm giảm hiệu suất khi thêm, xóa, cập nhật dữ liệu.

## **Tạo INDEX**

```
CREATE INDEX index_name 
ON table_name (column1, column2, ...); 

CREATE UNIQUE INDEX index_name ON table_name (column1, column2, ...);
```

## **Xóa INDEX**

```
DROP INDEX index_name ON table_name;
```

---

# **VII. AUTO_INCREMENT**

Tự động tăng giá trị của cột (thường dùng cho khóa chính).

```
CREATE TABLE table_name (      
	column_name INT IDENTITY(start_value, increment_value) 
);
```

# VIII. Kiểu Dữ Liệu trong SQL Server

## 1️⃣ **Kiểu Dữ Liệu Cơ Bản**

 **Số Nguyên**

- `BIGINT`, `INT`, `SMALLINT`, `TINYINT`, `BIT`

🔹 **Số Thập Phân**

- `DECIMAL`, `NUMERIC`

🔹 **Kiểu Tiền Tệ**

- `MONEY`, `SMALLMONEY`

🔹 **Số Xấp Xỉ**

- `FLOAT`, `REAL`

🔹 **Kiểu Ngày Tháng**

- `DATETIME`, `SMALLDATETIME`  --> _Định dạng_: `YYYY-MM-DD HH:MI:SS`

🔹 **Kiểu Chuỗi**

- **Không có ký tự Unicode**: `CHAR`, `VARCHAR`, `TEXT`
    
- **Có ký tự Unicode**: `NCHAR`, `NVARCHAR`, `NTEXT`
	
- **Chuỗi nhị phân**: `BINARY`, `VARBINARY`, `IMAGE`
	
- Khi sử dụng `NVARCHAR` với giá trị Unicode, cần thêm `N` phía trước: 

```sql
WHERE HoTen = N'Nguyễn Văn A'
```

🔹**Kiểu ENUM**

- Định nghĩa 1 trường chứa các giá trị trong phạm vi được liệt kê

```sql
week ENUM('Monday', 'Tuesday', 'Friday') DEFAULT 'Monday'
```

## 2️⃣ **Kiểu Dữ Liệu Tự Định Nghĩa**

🔸 **User-Defined Data Types (UDTs)**

📌 _Tạo kiểu dữ liệu mới `PhoneNumber`_

```sql
EXEC sp_addtype PhoneNumber, 'VARCHAR(15)', 'NOT NULL';

CREATE TYPE PhoneNumber FROM VARCHAR(15) NOT NULL;

CREATE TABLE table1 
(
    SĐT PhoneNumber 
);

EXEC sp_droptype 'PhoneNumber';
```

## 3️⃣ **Kiểu Dữ Liệu Bảng (Table Type)**

🔸 **Khai báo Table Type**

```sql
CREATE TYPE CustomerTableType AS TABLE (
    CustomerID INT PRIMARY KEY,
    Name NVARCHAR(50),
    Email NVARCHAR(100)
);
```

🔸 **Sử dụng Table Type trong Stored Procedure**

```sql
-- Tạo Stored Procedure với tham số kiểu bảng
CREATE PROCEDURE InsertCustomers
    @Customers CustomerTableType READONLY -- Bảng chỉ đọc
AS
BEGIN
    INSERT INTO Customers (CustomerID, Name, Email)
    SELECT CustomerID, Name, Email
    FROM @Customers;
END;
```

🔸 **Gọi Stored Procedure**

```sql
-- Khởi tạo bảng tạm kiểu dữ liệu bảng
DECLARE @CustomerList CustomerTableType;

-- Thêm dữ liệu vào bảng
INSERT INTO @CustomerList (CustomerID, Name, Email)
VALUES (1, 'Alice', 'alice@example.com'),
       (2, 'Bob', 'bob@example.com');

-- Gọi Stored Procedure
EXEC InsertCustomers @CustomerList;

-- Xóa kiểu dữ liệu bảng khi không cần dùng nữa
DROP TYPE CustomerTableType;
```

# IX. **Các Hàm Về Ngày Tháng Năm**

🔹 **Lấy giá trị ngày, tháng, năm**

`SELECT YEAR(GETDATE()), MONTH(GETDATE()), DAY(GETDATE());`

🔹 **Lấy ngày giờ hiện tại của hệ thống**

`SELECT GETDATE();`

🔹 **Chuyển đổi định dạng ngày tháng**

`SELECT CONVERT(VARCHAR, GETDATE(), 103); -- Định dạng DD/MM/YYYY SELECT FORMAT(GETDATE(), 'dd/MM/yyyy HH:mm:ss');`

🔹 **Định dạng ngày tháng theo DMY (Ngày-Tháng-Năm)**

`SET DATEFORMAT DMY;`

🔹 **Hàm so sánh ngày**

`SELECT DATEDIFF(DAY, '2024-01-01', '2025-01-01'); -- Trả về số ngày giữa hai mốc thời gian`

# X. **Sao Chép Dữ Liệu Giữa Các Bảng trong SQL Server**

## 1️⃣ **Sao Chép Tất Cả Dữ Liệu Sang Bảng Mới**

📌 _Tạo bảng mới và sao chép toàn bộ dữ liệu từ bảng cũ_

```sql
SELECT *  INTO TenBangMoi  FROM TenBangCu;
```

---
## 2️⃣ **Sao Chép Một Số Cột Sang Bảng Mới**

📌 _Chỉ chọn một số cột cần sao chép_

```sql
SELECT Cot1, Cot2, Cot3 INTO TenBangMoi  
FROM TenBangCu;
```

---
## 3️⃣ **Sao Chép Dữ Liệu Sang Bảng Đã Tồn Tại**

📌 _Chèn dữ liệu từ bảng cũ vào bảng đã có sẵn_

```sql
INSERT INTO TenBangDaTonTai (Cot1, Cot2, Cot3)  
SELECT Cot1, Cot2, Cot3  FROM TenBangCu;
```

---
## 4️⃣ **Tạo Bảng Mới Không Sao Chép Dữ Liệu**

📌 _Tạo bảng mới với cùng cấu trúc bảng cũ nhưng không có dữ liệu_

```sql
SELECT *  INTO TenBangMoi  
FROM TenBangCu  
WHERE 1 = 0; -- Chỉ sao chép cấu trúc, không sao chép dữ liệu
```

# XI. Các Câu Lệnh và Hàm Quan Trọng trong SQL Server

## 1️⃣ **Hàm Xếp Hạng (`RANK()`)**

📌 _Xếp hạng dữ liệu trong một tập hợp_

```sql
SELECT column_name, 
       RANK() OVER (PARTITION BY column_name ORDER BY column_name ASC) AS Rank
FROM table_name;
```

- `PARTITION BY`: Chia nhóm dữ liệu trước khi xếp hạng
    
- `ORDER BY`: Sắp xếp trong nhóm

---
## 2️⃣ **Hàm `CAST()` - Chuyển Đổi Kiểu Dữ Liệu**

📌 _Chuyển đổi kiểu dữ liệu từ kiểu này sang kiểu khác_

```sql
SELECT CAST(expression AS target_data_type);
```

Ví dụ:

```sql
SELECT CAST(123.45 AS INT); -- Kết quả: 123
```

---
## 3️⃣ **Câu Lệnh `WITH` - Common Table Expression (CTE)**

📌 _Tạo một tập hợp kết quả tạm thời để sử dụng nhiều lần trong câu truy vấn_

```sql
WITH CTE_name (column1, column2) 
AS (     
SELECT column1, column2     
FROM table_name     
WHERE condition ) 
SELECT * FROM CTE_name WHERE another_condition;
```

---
## 4️⃣ **Stored Procedure - Thủ Tục Lưu Trữ**

📌 _Lưu trữ một tập hợp các câu lệnh SQL để sử dụng lại nhiều lần_

```sql
CREATE PROCEDURE procedure_name @parameter1 INT, @parameter2 NVARCHAR(50) AS BEGIN     
SELECT * FROM table_name WHERE column1 = @parameter1 AND column2 = @parameter2; 
END;
```

📌 _Gọi Stored Procedure_

```sql
EXEC procedure_name @parameter1 = 10, @parameter2 = 'example';
```

- Nếu chỉ có một câu lệnh, `BEGIN ... END` có thể bỏ qua.
    
- Khi có nhiều câu lệnh, chúng phải được bao trong `BEGIN ... END`.

---
## 5️⃣ **Lệnh `GO` - Phân Tách Batch**

📌 _Dùng để tách nhóm lệnh SQL thành các batch riêng biệt_

```sql
CREATE TABLE TestTable (Id INT, Name NVARCHAR(100)); 
GO 
INSERT INTO TestTable (Id, Name) VALUES (1, 'Alice'); 
GO 
SELECT * FROM TestTable;
```

- `GO` đảm bảo bảng được tạo trước khi thực hiện các lệnh `INSERT` và `SELECT`.

---
## 6️⃣ **VIEW - Bảng Ảo trong SQL Server**

📌 _Lưu trữ một truy vấn dưới dạng bảng ảo_

```sql
CREATE VIEW view_name AS SELECT column1, column2 FROM table_name WHERE condition;
```

📌 _Cập nhật và xóa VIEW_

```sql
ALTER VIEW view_name AS ... DROP VIEW view_name;
```

⚠ **Lưu ý:**

- Nếu `VIEW` đơn giản (_không JOIN, GROUP BY, DISTINCT..._), có thể cập nhật dữ liệu qua `VIEW`.
    
- Nếu `VIEW` phức tạp, chỉ có thể thực hiện `SELECT`.

---
## 7️⃣ **Biến (`VARIABLES`) trong SQL Server**

📌 _Khai báo biến_

`DECLARE @VariableName DataType; SET @VariableName = Value;`

📌 _Khai báo biến bảng_

`DECLARE @VariableName TABLE (     Column1 DataType,     Column2 DataType );`

📌 _Gán giá trị từ bảng vào biến_

`SELECT @VariableName = ColumnName FROM TableName WHERE Condition;`

---

## 8️⃣ **Cấu Trúc Điều Kiện `IF ... ELSE`**

📌 _Thực thi khối lệnh dựa trên điều kiện_

```sql
IF (condition)     
BEGIN         -- Khối lệnh thực thi nếu điều kiện đúng     
END 
ELSE     
BEGIN         -- Khối lệnh thực thi nếu điều kiện sai     
END
```

## 9. Vòng lặp `WHILE`

Vòng lặp `WHILE` giúp lặp lại một khối lệnh khi điều kiện vẫn còn đúng.

```sql
WHILE (condition) 
BEGIN     -- Các câu lệnh cần thực thi khi điều kiện đúng 
END
```

🎯 Kết hợp với `BREAK` và `CONTINUE`

- `BREAK`: Thoát khỏi vòng lặp ngay lập tức.
    
- `CONTINUE`: Bỏ qua các lệnh còn lại trong vòng lặp và bắt đầu vòng lặp mới.

Ví dụ:

```sql
DECLARE @i INT = 1;  
WHILE (@i <= 5) 
BEGIN     
PRINT 'Giá trị của i: ' + CAST(@i AS NVARCHAR);          
SET @i = @i + 1;      
IF @i = 3           
CONTINUE; -- Bỏ qua khi i = 3      
IF @i = 5           
BREAK; -- Dừng vòng lặp khi i = 5 
END
```

---

## 10. `CURSOR` - Duyệt dữ liệu từng dòng

`CURSOR` giúp duyệt qua từng dòng dữ liệu trong một bảng hoặc truy vấn.

🔹 Cú pháp đầy đủ

```sql
DECLARE cursor_name CURSOR FOR       
SELECT column1, column2       FROM table_name       WHERE condition;
OPEN cursor_name;  
FETCH NEXT FROM cursor_name INTO @variable1, @variable2;  
WHILE @@FETCH_STATUS = 0   
BEGIN       -- Xử lý dữ liệu từng dòng  
PRINT @variable1        
FETCH NEXT FROM cursor_name INTO @variable1, @variable2;
END    
CLOSE cursor_name;   
DEALLOCATE cursor_name;
```

📌 Ý nghĩa từng lệnh

|Lệnh|Chức năng|
|---|---|
|`DECLARE cursor_name CURSOR FOR`|Khai báo cursor và chỉ định truy vấn.|
|`OPEN cursor_name`|Mở cursor để bắt đầu lấy dữ liệu.|
|`FETCH NEXT FROM cursor_name INTO`|Lấy dữ liệu từng dòng vào biến.|
|`@@FETCH_STATUS`|Trả về trạng thái cursor: `0` (có dữ liệu), `-1` (hết dữ liệu).|
|`CLOSE cursor_name`|Đóng cursor sau khi sử dụng.|
|`DEALLOCATE cursor_name`|Giải phóng bộ nhớ của cursor.|


> 🚀 **Lưu ý:** Hạn chế dùng `CURSOR` trong các truy vấn lớn vì hiệu suất kém hơn so với `SET-based` operations như `JOIN`, `CTE`, v.v.

---
## 11. Functions (Hàm trong SQL Server)

Scalar Function (Hàm trả về giá trị đơn)

```sql
CREATE FUNCTION dbo.<FunctionName> (@param1 datatype, @param2 datatype)
RETURNS datatype
AS
BEGIN
    -- Logic function
    RETURN value
END;
```

- Sử dụng trong `SELECT`, `WHERE`, `ORDER BY`:

```sql
SELECT dbo.<FunctionName>(@param1, @param2) AS Result;
```

Table-Valued Functions (TVFs) (Hàm trả về bảng)

```sql
CREATE FUNCTION dbo.<FunctionName> (@param1 datatype)
RETURNS TABLE
AS
RETURN
(
    SELECT column1, column2
    FROM table_name
    WHERE condition
);
```

- Sử dụng trong `FROM`:

```sql
SELECT * FROM dbo.<FunctionName>(@param1);
```

---
# XII. Truy vấn lồng (Subquery)

Truy vấn con trả về tập hợp:

```sql
<biểu thức> [NOT] IN (<truy vấn con>)
<biểu thức> <phép toán so sánh> ANY (<truy vấn con>)
<biểu thức> <phép toán so sánh> ALL (<truy vấn con>)
```

Kiểm tra sự tồn tại trong kết quả truy vấn con:

```sql
[NOT] EXISTS (<truy vấn con>)
```

- Trả về `TRUE` nếu có ít nhất một bản ghi thỏa điều kiện.
    
- Trả về `FALSE` nếu không có bản ghi nào.

---
# XIII. Ràng buộc toàn vẹn (Integrity Constraints)

- Quy tắc giúp duy trì tính đúng đắn và nhất quán của dữ liệu.
    
- Ngăn ngừa việc nhập liệu không hợp lệ vào cơ sở dữ liệu.

## Trigger trong SQL Server

Khái niệm

- Trigger là một loại stored procedure đặc biệt, tự động kích hoạt khi có sự kiện trên bảng/view (INSERT, UPDATE, DELETE).
    
- Không thể gọi trực tiếp, không có tham số và không trả về giá trị.

Cú pháp tạo Trigger

```sql
CREATE | ALTER TRIGGER [Tên_Trigger] ON [Tên_Bảng]
[WITH ENCRYPTION]
[AFTER | INSTEAD OF | FOR] [INSERT, UPDATE, DELETE]
AS
BEGIN
    -- Xử lý khi trigger được kích hoạt
END;
```

Vô hiệu hóa và xóa Trigger

```sql
ALTER TABLE table [ENABLE | DISABLE] TRIGGER [ALL | trigger_name[,…n]];
DROP TRIGGER TriggerName;
```

Các loại Trigger trong SQL Server

**DML Triggers** (Data Manipulation Language Triggers)

- `AFTER TRIGGER`: Kích hoạt sau khi lệnh DML hoàn tất.
    
- `INSTEAD OF TRIGGER`: Thực thi thay thế câu lệnh DML.

**DDL Triggers** (Data Definition Language Triggers)

- Giám sát lệnh thay đổi cấu trúc dữ liệu như `CREATE`, `ALTER`, `DROP`.

**Logon và Logoff Triggers**

- `LOGON Trigger`: Kích hoạt khi người dùng đăng nhập.
    
- `LOGOFF Trigger`: Kích hoạt khi người dùng đăng xuất.

**CLR Triggers** (Common Language Runtime Triggers)

- Viết bằng các ngôn ngữ .NET như C# thay vì T-SQL.

## Bảng hệ thống `INSERTED` và `DELETED`

|Hành động|Bảng `INSERTED`|Bảng `DELETED`|
|---|---|---|
|INSERT|Chứa dữ liệu mới|Không có dữ liệu|
|DELETE|Không có dữ liệu|Chứa dữ liệu bị xóa|
|UPDATE|Chứa dữ liệu mới|Chứa dữ liệu cũ|

---
# XIV. Transaction (Giao dịch trong SQL Server)

Cấu trúc giao dịch

```sql
BEGIN TRANSACTION;
-- Các câu lệnh SQL
COMMIT TRANSACTION; -- Lưu thay đổi
ROLLBACK TRANSACTION; -- Hoàn tác thay đổi
```

Lưu ý quan trọng

- **`COMMIT TRANSACTION`**: Xác nhận và lưu thay đổi.
    
- **`ROLLBACK TRANSACTION`**: Hủy bỏ tất cả thay đổi.
    
- Sau khi `COMMIT`, không thể `ROLLBACK` được nữa.

---
# Tính nhất quán (Consistency)

**Định nghĩa dễ hiểu:**  
Tính nhất quán nghĩa là **dữ liệu luôn ở trạng thái hợp lệ, đúng quy tắc** mà hệ thống đặt ra — _trước và sau mỗi giao dịch (transaction)_.  
Khi một giao dịch xảy ra, **nếu nó thành công**, dữ liệu phải **vẫn tuân thủ tất cả ràng buộc logic** (ràng buộc khóa chính, khóa ngoại, quy tắc nghiệp vụ, v.v...).

**Ví dụ minh họa:**  
Giả sử có 2 bảng:
- `accounts` (tài khoản ngân hàng):

```
| id  | name | balance |
| --- | ---- | ------- |
| 1   | Nam  | 1000    |
| 2   | Hùng | 500     |
```

- Quy tắc (ràng buộc nhất quán): tổng tiền trong hệ thống luôn ≥ 0, và không có tài khoản nào có `balance < 0`.

➡️ Khi Nam chuyển 200 cho Hùng:
- Trừ Nam 200
- Cộng Hùng 200
- Nếu giao dịch hoàn tất, dữ liệu vẫn hợp lệ (tổng tiền = 1500, không ai âm tiền).  
    👉 **Nhất quán.**

❌ Nếu vì lỗi nào đó, chỉ trừ Nam 200 mà chưa cộng cho Hùng, dữ liệu trở thành:

```
Nam: 800
Hùng: 500
Tổng: 1300
```

→ Mất **tính nhất quán**, vì vi phạm quy tắc tổng tiền không đổi.

# Tính toàn vẹn (Integrity)

**Định nghĩa dễ hiểu:**  
Tính toàn vẹn nghĩa là **dữ liệu phải chính xác, đầy đủ, và có mối quan hệ đúng đắn giữa các bảng**.  
Nó giúp ngăn lỗi dữ liệu sai, dư thừa, hoặc mất liên kết.

Có nhiều **loại toàn vẹn dữ liệu**, gồm:

| Loại                                            | Ý nghĩa                                               | Ví dụ                                                                           |
| ----------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Toàn vẹn thực thể (Entity integrity)**        | Mỗi hàng (record) phải có định danh duy nhất.         | Mỗi người dùng có `id` riêng, không được `NULL` hoặc trùng.                     |
| **Toàn vẹn tham chiếu (Referential integrity)** | Quan hệ giữa các bảng phải đúng (khóa ngoại tồn tại). | Trong bảng `orders`, `user_id` phải trỏ đến một `id` hợp lệ trong bảng `users`. |
| **Toàn vẹn miền giá trị (Domain integrity)**    | Dữ liệu trong cột phải nằm trong miền giá trị hợp lệ. | Cột `age` không thể có giá trị âm.                                              |
| **Toàn vẹn nghiệp vụ (Business integrity)**     | Dữ liệu tuân theo quy tắc nghiệp vụ cụ thể.           | Không thể đặt hàng nếu `stock = 0`.                                             |

Giả sử bạn có hệ thống **quản lý đơn hàng**:
- Bảng `users` (người dùng)
    
- Bảng `orders` (đơn hàng)

1️⃣ Nếu bạn xóa 1 user, mà `orders` vẫn còn dòng tham chiếu đến user đó → **vi phạm toàn vẹn tham chiếu**.  
2️⃣ Nếu bạn cập nhật đơn hàng mà chỉ trừ tồn kho chứ chưa ghi đơn hàng → **mất tính nhất quán** vì dữ liệu “nửa chừng”.

---
# MySQL

- `VARCHAR` hoặc `TEXT` cho các mô tả ngắn (tên thuốc, thành phần,...)
    
- `LONGTEXT` nếu có mô tả dài như hướng dẫn sử dụng.

### ✅ **Ưu điểm:**

- Dữ liệu có cấu trúc rõ ràng, dễ quản lý.
    
- Có thể kết hợp với các bảng khác (liên quan đến bệnh lý, bác sĩ kê đơn,...).
    
- Hỗ trợ truy vấn mạnh mẽ.
    

### ❌ **Nhược điểm:**

- **Không tối ưu** cho tìm kiếm văn bản nâng cao.
    
- Truy vấn tìm kiếm nội dung văn bản có thể chậm khi dữ liệu lớn.
    
- Không phù hợp nếu có dữ liệu phi cấu trúc hoặc nhiều phiên bản khác nhau của nội dung.

# Lưu trữ bằng Elasticsearch (Tối ưu cho tìm kiếm)

- có khả năng tìm kiếm mạnh mẽ như Google (gợi ý, phân tích từ khóa, tìm kiếm chính xác)
- Elasticsearch sử dụng **document-based storage** với JSON.
- Dữ liệu được lưu trong **index**, tương tự như một bảng trong MySQL.

```JSON
{
  "name": "Paracetamol",
  "description": "Paracetamol là thuốc giảm đau, hạ sốt...",
  "usage_instructions": "Dùng 500mg mỗi 6 giờ...",
  "side_effects": "Buồn nôn, chóng mặt..."
}
```

Tìm kiếm nhanh bằng API:

```
GET /medications/_search
{
  "query": {
    "match": {
      "name": "paracetamol"
    }
  }
}
```

Hỗ trợ tìm kiếm gần đúng (fuzzy search), lọc kết quả theo mức độ liên quan.

### ✅ **Ưu điểm:**

- **Tìm kiếm cực kỳ nhanh** và mạnh mẽ, hỗ trợ fuzzy search.
    
- Có thể phân tích cú pháp nội dung văn bản thông minh.
    
- Tối ưu cho lượng dữ liệu lớn.
    

### ❌ **Nhược điểm:**

- Cần cài đặt và cấu hình riêng (không đơn giản như MySQL).
    
- Yêu cầu tài nguyên hệ thống cao hơn
- Không tốt cho lưu trữ chính vì Elasticsearch không phải là một database hoàn chỉnh.
- Không hỗ trợ quan hệ dữ liệu

# MongoDB

Dữ liệu được lưu dưới dạng JSON (document-based).

```JSON
{
  "_id": "651f6a7c29b0",
  "name": "Paracetamol",
  "description": "Thuốc giảm đau, hạ sốt...",
  "usage_instructions": ["500mg mỗi 6 giờ", "Không dùng quá 4g/ngày"],
  "side_effects": ["Buồn nôn", "Mệt mỏi"]
}
```

Truy vấn bằng MongoDB Query Language

```
db.medications.find({ name: "Paracetamol" })
```

Hỗ trợ tìm kiếm nâng cao với **text index**:

```
db.medications.createIndex({ name: "text", description: "text" });
db.medications.find({ $text: { $search: "paracetamol" } });
```

### ✅ **Ưu điểm:**

- Không cần schema cứng nhắc như MySQL, dễ mở rộng.
    
- Hỗ trợ lưu dữ liệu lồng nhau (nested objects).
    
- Truy vấn nhanh với text index.
- **lưu trữ linh hoạt** vì mỗi loại thuốc có thể có thông tin khác nhau
- **quản lý dữ liệu dễ dàng** mà không cần ràng buộc như MySQL.

### ❌ **Nhược điểm:**

- Không mạnh về liên kết dữ liệu (không có `JOIN` như MySQL).
    
- Không tối ưu nếu dữ liệu quá lớn.

| Tiêu chí               | MySQL       | Elasticsearch | MongoDB     | Firebase Firestore |
|------------------------|------------|--------------|------------|--------------------|
| **Cấu trúc dữ liệu**   | Cấu trúc cứng | Linh hoạt    | Linh hoạt  | Linh hoạt         |
| **Tìm kiếm nâng cao**  | Chậm       | Rất nhanh    | Trung bình | Trung bình        |
| **Mở rộng (scalability)** | Hạn chế | Cao          | Cao        | Cao               |
| **Dễ sử dụng**        | Dễ         | Trung bình   | Dễ        | Dễ                |
| **Dữ liệu lớn**       | Trung bình | Rất tốt      | Tốt       | Hạn chế           |

👉 **Cách triển khai hợp lý:**

- Dùng **MySQL hoặc MongoDB làm database chính**.
    
- Dùng **Elasticsearch chỉ để tìm kiếm** bằng cách đồng bộ dữ liệu từ MySQL/MongoDB vào Elasticsearch.

👉 **Cách triển khai hợp lý:**

- Dùng **MongoDB làm database chính**, lưu thông tin thuốc, bệnh, đơn thuốc dưới dạng JSON.
    
- Nếu cần tìm kiếm nâng cao, có thể **kết hợp thêm Elasticsearch**.

💡 **Tóm lại:**  
1️⃣ **MongoDB** = "Kho dữ liệu gốc" 📦  
2️⃣ **Elasticsearch** = "Công cụ tìm kiếm nhanh" 🔍  
3️⃣ **Đồng bộ dữ liệu** giữa MongoDB và Elasticsearch để đảm bảo dữ liệu luôn mới nhất.

## **MongoDB làm database chính**

MongoDB lưu trữ toàn bộ dữ liệu thuốc dưới dạng JSON.

### **📌 Dữ liệu mẫu trong MongoDB:**

- **Tên thuốc**: Paracetamol
    
- **Công dụng**: Giảm đau, hạ sốt
    
- **Hướng dẫn sử dụng**: Uống 500mg mỗi 6 giờ
    
- **Tác dụng phụ**: Buồn nôn, chóng mặt

**🔹 MongoDB đóng vai trò như một database chính để lưu trữ dữ liệu**.  
**🔹 Khi bạn cần hiển thị danh sách thuốc, bạn chỉ cần truy vấn MongoDB**.

## **Đồng bộ dữ liệu từ MongoDB sang Elasticsearch**

- Khi bạn **thêm/sửa/xóa** thuốc trong MongoDB, dữ liệu cũng sẽ được **đồng bộ** sang Elasticsearch.
    
- Elasticsearch sẽ giúp **tìm kiếm nâng cao** nhanh hơn và thông minh hơn MongoDB.
    

📌 **Ví dụ:**  
🔹 Khi admin **thêm mới một loại thuốc** vào MongoDB, dữ liệu đó sẽ được tự động gửi sang Elasticsearch để phục vụ tìm kiếm.

🔹 Khi admin **cập nhật mô tả thuốc**, Elasticsearch cũng sẽ cập nhật thông tin tương ứng.

🔹 Khi admin **xóa thuốc**, dữ liệu cũng bị xóa khỏi Elasticsearch để tránh kết quả tìm kiếm sai.

## **Tìm kiếm nâng cao bằng Elasticsearch**

Khi người dùng muốn tìm kiếm thuốc, thay vì truy vấn MongoDB, hệ thống sẽ gửi yêu cầu đến Elasticsearch để:  
✔ **Tìm kiếm theo từ khóa gần đúng (fuzzy search)** → Gõ sai chữ vẫn tìm được.  
✔ **Tìm theo công dụng, hướng dẫn sử dụng** → Tìm "thuốc giảm đau" sẽ hiển thị Paracetamol.  
✔ **Gợi ý từ khóa khi nhập tìm kiếm** → Nhập "Parac" sẽ gợi ý "Paracetamol".

📌 **Ví dụ thực tế:**  
🛑 **Người dùng nhập sai chính tả**: "Paracitamol" → Elasticsearch vẫn tìm được "Paracetamol".  
🛑 **Người dùng tìm kiếm theo công dụng**: Gõ "thuốc hạ sốt" → Elasticsearch trả về Paracetamol.  
🛑 **Người dùng muốn gợi ý**: Gõ "Ib" → Elasticsearch gợi ý "Ibuprofen".


## **Hiển thị kết quả**

- Nếu người dùng tìm kiếm thuốc, kết quả sẽ được **lấy từ Elasticsearch** để **tải nhanh hơn**.
    
- Nếu người dùng xem **chi tiết một loại thuốc**, hệ thống sẽ lấy **dữ liệu đầy đủ từ MongoDB**.
    

📌 **Ví dụ:**  
✔ Tìm "giảm đau" → Kết quả từ Elasticsearch.  
✔ Nhấp vào thuốc Paracetamol → Dữ liệu từ MongoDB (đầy đủ hơn).


## **Khi nào nên chọn MySQL làm database chính?**

**✔ Phù hợp nếu:**  
✅ Dữ liệu có **cấu trúc rõ ràng, có quan hệ chặt chẽ** (thuốc - bệnh - đơn thuốc - bệnh nhân - bác sĩ).  
✅ Bạn cần **kiểm soát tính toàn vẹn dữ liệu** bằng ràng buộc (`FOREIGN KEY`, `UNIQUE`,...).  
✅ Cần hỗ trợ **truy vấn phức tạp** (JOIN nhiều bảng, GROUP BY, SUM, COUNT, v.v.).  
✅ Bạn muốn **tuân theo mô hình MVC chặt chẽ**.

📌 **Ví dụ hệ thống y tế cần dùng MySQL:**

- Lưu thông tin bệnh nhân, bác sĩ, đơn thuốc, lịch sử khám bệnh.
    
- Đơn thuốc có thể liên kết với **bệnh nhân** (1 bệnh nhân có nhiều đơn thuốc).
    
- Truy vấn: **"Lấy danh sách thuốc trong đơn của bệnh nhân A"** → cần `JOIN` bảng.
    

**❌ Nhược điểm của MySQL:**

- **Cứng nhắc** (cần schema cố định, khó thay đổi khi có dữ liệu mới).
    
- **Không tối ưu cho dữ liệu phi cấu trúc** (ví dụ, mỗi loại thuốc có thông tin khác nhau).
    
- **Tìm kiếm chậm** khi làm việc với dữ liệu văn bản dài (mô tả thuốc, hướng dẫn sử dụng).

## **Khi nào nên chọn MongoDB làm database chính?**

**✔ Phù hợp nếu:**  
✅ Dữ liệu **linh hoạt, không có cấu trúc cố định** (thuốc có thể có nhiều hoặc ít thông tin khác nhau).  
✅ Bạn cần **lưu trữ nội dung văn bản dài** (mô tả thuốc, hướng dẫn sử dụng, tác dụng phụ).  
✅ Bạn muốn **mở rộng nhanh chóng** mà không cần sửa schema database.  
✅ Dữ liệu của bạn **không có nhiều quan hệ phức tạp** (thuốc là dữ liệu chính, không liên quan nhiều đến đơn thuốc, bệnh nhân).

📌 **Ví dụ hệ thống y tế cần dùng MongoDB:**

- Lưu thông tin thuốc (tên, công dụng, liều dùng, tác dụng phụ).
    
- Mỗi loại thuốc có thể có **các thuộc tính khác nhau** (thuốc A có tác dụng phụ, thuốc B không có).
    
- Truy vấn: **"Lấy danh sách thuốc có chứa thành phần Paracetamol"** → MongoDB hỗ trợ tìm kiếm tốt hơn.
    

**❌ Nhược điểm của MongoDB:**

- **Không hỗ trợ tốt truy vấn phức tạp giữa các bảng** (không có `JOIN`).
    
- **Không có ràng buộc toàn vẹn dữ liệu** như MySQL (`FOREIGN KEY`, `TRANSACTION`).
    
- **Không phù hợp nếu hệ thống cần đảm bảo tính nhất quán chặt chẽ**.



### **Gợi ý tối ưu cho dự án của bạn**

🔹 **Nếu hệ thống chủ yếu là lưu trữ thông tin thuốc** → **MongoDB** (vì linh hoạt, dễ mở rộng, tìm kiếm tốt).  
🔹 **Nếu hệ thống có nhiều quan hệ chặt chẽ (bệnh nhân, bác sĩ, đơn thuốc,...)** → **MySQL** (vì có ràng buộc dữ liệu tốt hơn).

## **Tóm lại, nên chọn cái nào?**

✔ Nếu chỉ lưu thông tin thuốc (không có quan hệ phức tạp) → **MongoDB** là lựa chọn tốt hơn.  
✔ Nếu hệ thống có bệnh nhân, bác sĩ, đơn thuốc, lịch sử khám bệnh → **MySQL** là lựa chọn tối ưu.  
✔ Nếu bạn cần **cả hai** → Có thể kết hợp MongoDB (lưu thuốc) và MySQL (quản lý hệ thống).

| Tiêu chí                                      | MySQL      | MongoDB     |
|-----------------------------------------------|-----------|------------|
| **Dữ liệu có quan hệ chặt chẽ?**              | ✅ Tốt    | ❌ Hạn chế  |
| **Lưu trữ văn bản dài (hướng dẫn, công dụng)?** | ❌ Chậm   | ✅ Tốt      |
| **Linh hoạt (thay đổi schema dễ dàng)?**      | ❌ Khó    | ✅ Dễ       |
| **Tìm kiếm nâng cao (gợi ý từ khóa, fuzzy search)?** | ❌ Hạn chế | ✅ Tốt      |
| **Hiệu suất truy vấn với nhiều bảng?**        | ✅ Tốt    | ❌ Kém      |
| **Tích hợp với Elasticsearch để tìm kiếm nhanh?** | ⚠️ Có thể | ✅ Dễ dàng  |
| **Dễ mở rộng khi dữ liệu lớn?**               | ⚠️ Hạn chế | ✅ Tốt      |

**Elasticsearch không phải là một database truyền thống**, mà nó là một công cụ **search engine** và **NoSQL document store** dựa trên **Lucene**.

### 🔍 Elasticsearch là gì?

- **Elasticsearch** là một công cụ tìm kiếm và phân tích dữ liệu mạnh mẽ, hoạt động với mô hình **document-oriented** (lưu dữ liệu dưới dạng JSON).
    
- Nó được thiết kế để **tìm kiếm nhanh, xử lý dữ liệu lớn và hỗ trợ phân tích theo thời gian thực**.
    
- Là một hệ thống **NoSQL**, nhưng không thay thế hoàn toàn các database truyền thống như MySQL hay PostgreSQL.

### **3️⃣ Kiến trúc hệ thống**

📌 **Luồng dữ liệu:**

1. **User gửi yêu cầu tìm kiếm** → Gửi query đến **Elasticsearch**.
    
2. **Elasticsearch trả về danh sách kết quả (IDs, metadata, etc.)**.
    
3. **Lấy ObjectID từ Elasticsearch, truy vấn MongoDB để lấy dữ liệu đầy đủ**.
    
4. **Trả về dữ liệu hoàn chỉnh cho người dùng**.
    

📌 **Luồng cập nhật dữ liệu:**

1. **Dữ liệu được thêm/sửa/xóa trong MongoDB**.
    
2. **Hệ thống tự động cập nhật dữ liệu tương ứng trong Elasticsearch**.


**Nhược điểm:**

- Độ trễ trong việc đồng bộ dữ liệu: **Dữ liệu giữa MongoDB và Elasticsearch không được đồng bộ ngay lập tức**. => tìm kiếm ra dữ liệu cũ hoặc chưa cập nhật

**🔹 Giải pháp:**

- Sử dụng **Change Streams của MongoDB** để phát hiện thay đổi và cập nhật Elasticsearch ngay khi có thay đổi.
    
- Hoặc dùng **Batch Processing** để cập nhật dữ liệu theo từng khoảng thời gian (ví dụ: mỗi 5 giây).


Khi có lỗi đồng bộ, có thể gây ra **inconsistency** (không nhất quán giữa MongoDB và Elasticsearch).
**🔹 Giải pháp:**

- Xây dựng **cơ chế kiểm tra tính nhất quán** định kỳ, như so sánh tổng số bản ghi giữa MongoDB và Elasticsearch.
    
- Nếu phát hiện mất đồng bộ, có thể **tái lập chỉ mục (reindexing)** dữ liệu từ MongoDB.


Elasticsearch không phải là nơi lưu trữ chính

**🔹 Giải pháp:**

- Chỉ sử dụng Elasticsearch để **lưu chỉ mục** (index) phục vụ tìm kiếm
- Nếu Elasticsearch bị mất dữ liệu, có thể **tái lập chỉ mục từ MongoDB**.

Chạy đồng thời **MongoDB + Elasticsearch** tiêu tốn nhiều CPU, RAM và dung lượng ổ đĩa.

**🔹 Giải pháp:**

- Dùng **các shard và replica trong Elasticsearch** để phân tán tải.
    
- Chỉ index các **trường cần thiết** thay vì toàn bộ dữ liệu từ MongoDB để tiết kiệm tài nguyên.
    
- Dùng **caching layer (Redis, Memcached)** để giảm tải cho Elasticsearch.




- Phải bảo vệ **cả MongoDB và Elasticsearch** khỏi các rủi ro bảo mật như **injection, unauthorized access**.
    
- Elasticsearch thường **mặc định không có authentication**, nếu không cấu hình có thể bị tấn công.
Giải pháp: Kích hoạt **xác thực (Authentication)** trong Elasticsearch.

---
# Nên dùng MongoDB (NoSQL) / MySQL (SQL) khi nào?
NoSQL: tối ưu đọc, lưu trữ dữ liệu có schema thay đổi, log/analytics, hoặc các truy vấn tra cứu nhanh.
SQL: yêu cầu **ACID / transaction / referential integrity**.

---
# Replica và Migration

## Replica (Bản sao / Nhân bản)

**Replica** là một **bản sao của database** được đồng bộ liên tục từ database gốc (primary/master), dùng để tăng độ sẵn sàng, hiệu năng đọc, hoặc backup dự phòng.

Mục đích chính:

|Mục đích|Giải thích|
|---|---|
|**High Availability**|Nếu primary bị sập, replica có thể thay thế (failover)|
|**Read scaling**|Phân tải các truy vấn SELECT sang replica, giảm tải cho primary|
|**Backup/Disaster Recovery**|Có bản sao dữ liệu ở nơi khác phòng khi mất dữ liệu|
|**Phân vùng địa lý**|Đặt replica gần người dùng ở khu vực khác để giảm độ trễ|

Các kiểu replication phổ biến

- **Master-Replica (Primary-Replica)**: một primary ghi, nhiều replica chỉ đọc
- **Master-Master**: nhiều node đều có thể ghi, đồng bộ hai chiều (phức tạp hơn, dễ xung đột)
- **Synchronous replication**: primary chờ replica xác nhận đã ghi xong mới coi là hoàn tất → an toàn hơn nhưng chậm hơn
- **Asynchronous replication**: primary không chờ, ghi xong là xong → nhanh hơn nhưng có độ trễ (replication lag), có thể mất dữ liệu nếu primary sập trước khi kịp đồng bộ

## Migrate / Migration (Di chuyển / Thay đổi cấu trúc)

**Migration** trong database có 2 nghĩa phổ biến, tùy ngữ cảnh:

**a) Schema Migration (phổ biến nhất trong lập trình)**
Là quá trình **thay đổi cấu trúc database** (tạo bảng, thêm cột, sửa kiểu dữ liệu...) một cách có kiểm soát, có version, có thể rollback. Công cụ hỗ trợ: Laravel Migrations, Django Migrations, Flyway, Liquibase, Prisma Migrate, Alembic (Python)...

```
migration_001_create_users_table.sql
migration_002_add_email_column.sql
migration_003_add_index_on_email.sql
```

**b) Data Migration (di chuyển dữ liệu)**

Là quá trình **chuyển dữ liệu** từ hệ thống/database này sang hệ thống/database khác — ví dụ:
- Chuyển từ MySQL sang PostgreSQL
- Chuyển từ server on-premise lên cloud (AWS RDS, Google Cloud SQL...)
- Gộp (merge) dữ liệu từ nhiều database cũ vào một hệ thống mới