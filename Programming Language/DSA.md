# Search Algorithms

## Linear Search (Tìm kiếm tuyến tính)

- Ý tưởng: duyệt từng phần tử trong mảng → so sánh với key.
- Độ phức tạp:
    - Worst: O(n)
    - Best: O(1) (nếu phần tử ở đầu).
- Ưu điểm: đơn giản, áp dụng cho mọi dữ liệu.
- Nhược: chậm với dữ liệu lớn.

```java
public class LinearSearchExample {
    // Hàm linear search
    public static int linearSearch(int[] arr, int key) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == key) { // nếu tìm thấy
                return i; // trả về vị trí
            }
        }
        return -1; // không tìm thấy
    }

    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};
        int key = 30;

        int result = linearSearch(numbers, key);

        if (result == -1) {
            System.out.println("Không tìm thấy " + key);
        } else {
            System.out.println("Tìm thấy " + key + " tại vị trí: " + result);
        }
    }
}
```

## Binary Search (Tìm kiếm nhị phân)

- Điều kiện: mảng **đã sắp xếp**.
- Ý tưởng:
    - So sánh `key` với phần tử giữa.
    - Nếu key < mid → tìm bên trái; nếu > → tìm bên phải.
    - Chia đôi cho đến khi tìm thấy hoặc hết mảng.
- Độ phức tạp: O(log n).
- Ưu: nhanh với dữ liệu lớn.
- Nhược: chỉ áp dụng cho dữ liệu có thứ tự.

```java
public class BinarySearchExample {
    // Hàm binary search (iterative)
    public static int binarySearch(int[] arr, int key) {
        int left = 0;                // index of first element
        int right = arr.length - 1;  // index of last element

        while (left <= right) {
            int mid = left + (right - left) / 2; // tránh tràn số, index of mid element

            if (arr[mid] == key) {
                return mid; // tìm thấy
            }
            if (arr[mid] < key) {
                left = mid + 1; // tìm bên phải
            } else {
                right = mid - 1; // tìm bên trái
            }
        }
        return -1; // không tìm thấy
    }

    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50}; // mảng đã sắp xếp
        int key = 40;

        int result = binarySearch(numbers, key);

        if (result == -1) {
            System.out.println("Không tìm thấy " + key);
        } else {
            System.out.println("Tìm thấy " + key + " tại vị trí: " + result);
        }
    }
}
```

# Sort Algorithms

**Phân loại sắp xếp**:

- `Online`: 1 thuật toán online sẽ xử lý dữ liệu đầu vào 1 cách tuần tự.
- `Offline`: 1 thuật toán offline là chương trình được cung cấp toàn bộ dữ liệu đầu vào cần thiết để giải quyết vấn đề được đặt ra.
- `Stable`: 1 thuật toán được gọi là **Stable** nếu 2 phần tử có giá trị bằng nhau giữ nguyên thứ tự trước và sau khi sắp xếp. Không hữu dụng nếu data type là integer, hiệu quả với data type khác.
- `Unstable`: khi dùng Unstable sort thì lần sort thứ 2 đã không đảm bảo thứ tự. Với dữ liệu lớn, Unstable sort hoạt động hiệu quả hơn vì không cần giữ nguyên các thứ tự của các phần tử .
- **`External`**: là kỹ thuật sắp xếp dữ liệu dung lượng lớn, vượt quá khả năng lưu trữ của bộ nhớ chính (RAM) máy tính, đòi hỏi sử dụng bộ nhớ ngoại vi như ổ đĩa cứng.
- **`Internal`**: là quá trình sắp xếp dữ liệu trong RAM hoặc bộ nhớ nội vi của máy tính. Nó bao gồm việc sắp xếp lại các phần tử của tập dữ liệu thành 1 thứ tự cụ thể.

## Selection Sort

- Ý tưởng:
    - Tại vị trí `i` (từ trái sang phải), tìm phần tử nhỏ nhất trong đoạn `[i..n-1]` rồi **swap** nó vào vị trí `i`.
    - Lặp cho đến khi mảng sắp xếp.
- Time complexity: **O(n²)** cho best/average/worst (vì luôn phải tìm min trong phần còn lại).
- Stable: Không ổn định.
- Số lần swap: tối đa `n-1` .
- Thích hợp: hiếm dùng trong thực tế; dễ hiểu, dùng cho học thuật hoặc khi số swap thật sự quan trọng hơn số phép so sánh.

```java
public class SelectionSort {
    public static void selectionSort(int[] arr) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            int minIndex = i;
            // tìm phần tử nhỏ nhất trong [i..n-1]
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }
            // swap arr[i] và arr[minIndex] (nếu cần)
            if (minIndex != i) {
                int tmp = arr[i];
                arr[i] = arr[minIndex];
                arr[minIndex] = tmp;
            }
        }
    }

    // demo
    public static void main(String[] args) {
        int[] a = {5, 2, 4, 6, 1, 3};
        System.out.println("Before: " + java.util.Arrays.toString(a));
        selectionSort(a);
        System.out.println("After:  " + java.util.Arrays.toString(a));
    }
}
```

## Insertion Sort

- ## Ý tưởng:

---
# Compiler và Interpreter

# Compiler

- **Compiler** là một chương trình **dịch toàn bộ mã nguồn (source code)** sang mã máy hoặc một định dạng trung gian **trước khi chương trình được chạy**.

> 🛠 Ví dụ: C, C++, Go, Rust dùng compiler.  
> 📄 File `.cpp` → compiler → file `.exe` (Windows) hoặc file nhị phân (Linux)

---
# Interpreter

- **Interpreter** là chương trình **thực thi mã nguồn trực tiếp dòng theo dòng**, **không tạo ra file biên dịch sẵn**.

> 🧠 Ví dụ: Python, JavaScript thuần, PHP…  
> 📄 File `.py` được interpreter (Python) đọc và chạy **ngay lập tức**.

---
# Runtime

- **Runtime** là **môi trường thực thi chương trình** đã biên dịch/thông dịch.
    
- Nó cung cấp các thành phần cần thiết khi chương trình **đang chạy**, ví dụ:
    
    - Quản lý bộ nhớ
        
    - Xử lý lỗi (exception)
        
    - Chạy mã đã biên dịch (runtime engine)


> ⚙️ Node.js là runtime cho JavaScript, JVM là runtime cho Java/Kotlin

---
# So sánh Compiler vs Interpreter

| Đặc điểm        | Compiler                                 | Interpreter                        |
| --------------- | ---------------------------------------- | ---------------------------------- |
| Cách hoạt động  | Dịch **toàn bộ** mã nguồn trước khi chạy | **Chạy trực tiếp** dòng theo dòng  |
| Thời gian chạy  | Nhanh hơn (đã dịch sẵn)                  | Chậm hơn (dịch tại thời điểm chạy) |
| Phát hiện lỗi   | Tại thời điểm **biên dịch**              | Trong **khi chạy chương trình**    |
| Tạo file đầu ra | Có (file `.exe`, `.class`,...)           | Không (chạy trực tiếp từ mã nguồn) |
| Khả năng debug  | Khó hơn nếu lỗi runtime                  | Dễ debug vì biết dòng gây lỗi ngay |
| Ví dụ ngôn ngữ  | C, C++, Go, Rust                         | Python, Ruby, JavaScript, PHP      |

**Vì sao cần hiểu sự khác biệt?**

- Biết ngôn ngữ bạn đang học sử dụng **cách nào để thực thi code** sẽ giúp bạn:
    
    - **Tối ưu tốc độ chạy**
        
    - **Viết code dễ debug hơn**
        
    - **Chọn công cụ phù hợp (debugger, linter, formatter...)**

---
# Ngôn ngữ hỗn hợp (Compile + Interpret)

Một số ngôn ngữ kết hợp cả hai cách:

| Ngôn ngữ       | Cách xử lý                                                               | Ứng dụng thực tế                  |
| -------------- | ------------------------------------------------------------------------ | --------------------------------- |
| **Java**       | Biên dịch sang bytecode (`.class`) → chạy bằng JVM (interpreter/runtime) | Android app, hệ thống backend lớn |
| **TypeScript** | Dịch sang JavaScript (compiler) → JS được interpreter chạy               | Web frontend hiện đại             |
| **C#**         | Biên dịch sang IL (.dll/.exe) → CLR runtime xử lý                        | Ứng dụng desktop, web enterprise  |

---
# Ưu điểm và nhược điểm

### ✅ Compiler:

|Ưu điểm|Nhược điểm|
|---|---|
|Chạy nhanh (vì đã biên dịch sẵn)|Thời gian compile lâu hơn|
|Phát hiện lỗi trước khi chạy|Ít linh hoạt khi cần sửa đổi nhanh|
|Tối ưu hiệu năng tốt|Không chạy từng dòng (khó debug)|

---

### ✅ Interpreter:

|Ưu điểm|Nhược điểm|
|---|---|
|Dễ thử nghiệm, debug|Chạy chậm hơn|
|Không cần compile lại khi sửa|Lỗi chỉ xuất hiện khi chạy|
|Phù hợp cho scripting, logic đơn giản|Không tối ưu tốc độ cho chương trình lớn|

---
# Khi nào nên dùng Compiler (Trình biên dịch)?

## 🔧 Ứng dụng thực tế

- **Phát triển phần mềm desktop** cần hiệu năng cao:  
    → C, C++, Rust, Go (ví dụ: Photoshop, phần mềm game, hệ điều hành)
    
- **Phần mềm nhúng / điều khiển thiết bị**:  
    → Dùng C/C++ để biên dịch ra mã máy, chạy trực tiếp trên phần cứng
    
- **Ứng dụng backend yêu cầu hiệu suất cao**:  
    → Golang, Rust (các API lớn, hệ thống ngân hàng, hệ thống phân tán)
    
- **Xây dựng trình biên dịch, hệ điều hành, drivers,...**  
    → C, C++

## 🎯 Khi nên chọn compiler

|Trường hợp|Lý do|
|---|---|
|Cần **hiệu năng tối đa**|Code được biên dịch tối ưu → chạy rất nhanh|
|Cần **bảo vệ mã nguồn**|Mã máy khó đảo ngược → an toàn hơn khi phân phối|
|Ứng dụng **lớn, ổn định, ít thay đổi**|Không cần chỉnh sửa thường xuyên → build một lần chạy nhiều lần|
|Phát hành ứng dụng **trên nhiều nền tảng**|Có thể biên dịch riêng cho từng OS/hardware|

---
# Khi nào nên dùng Interpreter (Trình thông dịch)?

## 🔧 Ứng dụng thực tế

- **Web Development**:  
    → JavaScript chạy trên trình duyệt (dễ thử, dễ chỉnh sửa)
    
- **Scripting, Automation, DevOps**:  
    → Python dùng cho script xử lý file, tự động hóa server, AI/ML...
    
- **Phát triển nhanh, làm prototyping**:  
    → Viết thử code, kiểm tra ý tưởng → không cần build, chạy liền
    
- **Học lập trình, dạy học**:  
    → Python, Ruby,... dễ đọc, dễ hiểu, không cần setup phức tạp

## 🎯 Khi nên chọn interpreter

| Trường hợp                                      | Lý do                                              |
| ----------------------------------------------- | -------------------------------------------------- |
| Cần **phát triển nhanh, thay đổi thường xuyên** | Không cần biên dịch lại sau mỗi thay đổi           |
| Cần **debug dễ, thấy lỗi ngay**                 | Lỗi xuất hiện theo dòng khi chạy                   |
| Ứng dụng nhỏ, không đòi hỏi hiệu năng cao       | Không tốn công tối ưu hay build phức tạp           |
| Chạy **script tự động**                         | Viết xong chạy ngay, tiện cho automation và DevOps |

| Tiêu chí                | Interpreter (Python) | Compiler (C, C++)            |
| ----------------------- | -------------------- | ---------------------------- |
| Thời điểm phát hiện lỗi | Khi chạy (runtime)   | Khi biên dịch (compile time) |
| Tốc độ chạy             | Chậm hơn một chút    | Nhanh hơn vì chạy file máy   |
| Đầu ra                  | Không có file máy    | Có file .exe / nhị phân      |
| Linh hoạt               | Dễ debug, dễ thử     | Mạnh về hiệu suất            |
