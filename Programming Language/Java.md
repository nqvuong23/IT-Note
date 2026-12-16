# Syntax

- Mỗi dòng code trong Java phải ở trong 1 `class`.
- Quy tắc đặt tên `class`:
    - Tên `class` luôn luôn bắt đầu bằng 1 chữ cái in hoa (kiểu `PascalCase`). Ví dụ: “**Main”, “MyApplication”.**
    - Không dùng dấu cách, ký tự đặc biệt (ngoại trừ `_`), không bắt đầu bằng số.
- Trong `Java` có phân biệt **case-sensitive**. “**MyClass”** và “**myclass**” là 2 cái khác nhau.
- Nếu trong file có một `class` được khai báo **`public`**, thì tên file phải trùng chính xác với tên `class` đó (kể cả chữ hoa/chữ thường).
- Một file `.java` có thể chứa nhiều `class`, nhưng chỉ duy nhất một `class` được khai báo `public`, và tên file phải trùng với tên `class` đó.
- Mỗi dòng code sẽ kết thúc bằng dấu `;`.

```java
// File: HelloWorld.java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello Java!");
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
    }
}
```

1. **class Main**

- Tên `Main` chỉ là **convention** (thường dùng trong ví dụ). Bạn có thể đặt tên lớp bất kỳ: `class App`, `class HelloWorld`, v.v.
- Nếu lớp là `public class Main` thì file **phải** đặt tên `Main.java`. Nếu không `public`, file tên khác vẫn được (nhưng tốt nhất tuân theo convention).
- Khi chạy: bạn chỉ định lớp chứa `main` (ví dụ `java Main` hoặc `java com.example.App`).

2. **public static void main(String[] args)**

- `public` — phải là public để **JVM có thể truy cập** và gọi phương thức từ bên ngoài.
- `static` — JVM gọi `main` **không cần khởi tạo (new)** một đối tượng; nó gọi trực tiếp trên lớp.
- `void` — không trả về giá trị cho JVM. (Nếu cần mã thoát bạn dùng `System.exit(status)`).
- `main` — tên phương thức mà JVM tìm.
- `(String[] args)` — tham số mảng chuỗi chứa **đối số dòng lệnh** (command-line arguments). Có thể viết `String args[]` hoặc `String... args` (varargs) — cả đều hợp lệ.

3. **Trình tự JVM khi bạn chạy `java` (tóm tắt)**

- `javac Main.java` → tạo `Main.class` (bytecode).
- `java Main` → Launcher/Bootstrap loader tìm và tải lớp `Main`.
- **Khi lớp được khởi tạo**, mọi `static` field initializer và `static` block sẽ chạy **trước** khi `main` được gọi.
- JVM tìm `public static void main(String[])` và gọi nó trên **main thread**.
- Khi `main` kết thúc, JVM **không** tự động dừng nếu còn các **non-daemon threads** đang chạy. JVM chỉ dừng khi không còn non-daemon threads (hoặc khi `System.exit` được gọi).

Ví dụ static block chạy trước main:

```java
public class Main {
    static { System.out.println("Static init chạy trước main"); }
    public static void main(String[] args) {
        System.out.println("Trong main");
    }
}
```

# Output

```java
System.out.println("Hello World!"); // insert a new line
System.out.print("I will print on the same line."); // not insert a new line
System.out.println(50000);
System.out.println(myNum); // print a variable
```

# Comments

```java
// This is a comment
/* The code below will print the words Hello World
to the screen, and it is amazing */
System.out.println("Hello World");
```

# Variables

Trong Java có hai nhóm biến chính: **primitive types** (kiểu dữ liệu nguyên thủy) và **reference types** (kiểu tham chiếu).

Dưới đây là bảng cho **các kiểu dữ liệu nguyên thủy (primitive types)** – thường được gọi là các loại biến cơ bản trong Java:

|Loại biến|Giải thích|Ví dụ|
|---|---|---|
|`byte`|Kiểu số nguyên nhỏ, 8-bit, từ -128 đến 127. Tiết kiệm bộ nhớ.|`byte age = 20;`|
|`short`|Kiểu số nguyên 16-bit, từ -32,768 đến 32,767.|`short year = 2025;`|
|`int`|Kiểu số nguyên phổ biến nhất, 32-bit, từ -2,147,483,648 đến 2,147,483,647.|`int population = 1000000;`|
|`long`|Kiểu số nguyên lớn, 64-bit, từ -2^63 đến 2^63-1. Thêm `L` khi gán số lớn.|`long distance = 12345678900L;`|
|`float`|Kiểu số thực dấu chấm động, 32-bit, độ chính xác ~6–7 chữ số thập phân. Thêm `f` khi gán.|`float pi = 3.14f;`|
|`double`|Kiểu số thực dấu chấm động chính xác hơn, 64-bit, độ chính xác ~15 chữ số thập phân.|`double g = 9.80665;`|
|`char`|Lưu 1 ký tự Unicode (16-bit). Dùng dấu nháy đơn `' '`.|`char grade = 'A';`|
|`boolean`|Lưu giá trị logic `true` hoặc `false`.|`boolean isJavaFun = true;`|

Các loại **biến tham chiếu (reference types)**:

- `String`: Chuỗi ký tự. → `String name = "Java";`
- Đối tượng do bạn định nghĩa (class). → `Student s = new Student();`
- Mảng. → `int[] numbers = {1,2,3};`

Quy tắc đặt tên biến:

- Tên biến chỉ được chứa chữ cái (`a-z`, `A-Z`), số (`0-9`), ký tự `_` (underscore) hoặc `$` (dấu đô la).
- Không được bắt đầu bằng số.
- Không được trùng với **keyword** (từ khóa Java như `class`, `int`, `if`, `for`...).
- Java **phân biệt chữ hoa và chữ thường** (`age` và `Age` là hai biến khác nhau).
- Nên sử dụng quy tắc camelCase để đặt tên biến.

```java
int studentAge;
String fullName;
```

- **Tên hằng số (constant)** dùng `static final` thì viết IN HOA toàn bộ, ngăn cách bằng `_`.

```java
static final double PI = 3.14159;
static final int MAX_USERS = 100;
```

- **Tránh dùng `$` và `_`** trong tên biến, trừ khi làm việc với code sinh tự động (ví dụ trong compiler, tool).

# Constant

```java
final int MINUTES_PER_HOUR = 60;
final int BIRTHYEAR = 1980;
```

# var keyword

Từ Java **10** trở đi, Java hỗ trợ **Local Variable Type Inference** với từ khóa `var`.

```java
var number = 10;       // Compiler hiểu đây là int
var name = "Java";     // Compiler hiểu đây là String
var list = new ArrayList<String>(); // Compiler hiểu đây là ArrayList<String>
```

Chỉ dùng được cho **local variables** (biến cục bộ trong method, vòng lặp, lambda).

Không dùng được cho field, parameter, return type.

**Nên dùng `var`**:

- Khi kiểu quá dài/dễ đoán, code gọn hơn mà vẫn rõ nghĩa.

```java
var list = new ArrayList<String>();  // rõ ràng là ArrayList<String>
```

- Trong vòng lặp hoặc stream.

```java
for (var item : list) { ... }
```

**Không nên lạm dụng**:

- Khi kiểu không rõ ràng từ bên phải → gây mơ hồ.
- Khi muốn code dễ đọc cho người mới hoặc khi viết API công khai (nên giữ explicit type).

# data type casting

Trong Java có 2 kiểu casting:

- **Widening Casting** (automatically) - converting a smaller type to a larger type size`byte` -> `short` -> `char` -> `int` -> `long` -> `float` -> `double`

```java
int myInt = 9;
double myDouble = myInt; // Automatic casting: int to double
```

- **Narrowing Casting** (manually) - converting a larger type to a smaller size type`double` -> `float` -> `long` -> `int` -> `char` -> `short` -> `byte`

```java
double myDouble = 9.78d;
int myInt = (int) myDouble; // Manual casting: double to int
```

# Operators

|Nhóm|Toán tử|Ví dụ|
|---|---|---|
|**Số học**|`+`|`a + b`|
||`-`|`a - b`|
||`*`|`a * b`|
||`/`|`a / b`|
||`%`|`a % b`|
|**Gán**|`=`|`x = 5`|
||`+=`|`x += 3`|
||`-=`|`x -= 2`|
||`*=`|`x *= 4`|
||`/=`|`x /= 2`|
||`%=`|`x %= 3`|
|**So sánh**|`==`|`a == b`|
||`!=`|`a != b`|
||`>`|`a > b`|
||`<`|`a < b`|
||`>=`|`a >= b`|
||`<=`|`a <= b`|
|**Logic**|`&&`|`(a > 0 && b > 0)`|
||`||
||`!`|`!(a > b)`|
|**Tăng/giảm**|`++`|`x++` hoặc `++x`|
||`--`|`x--` hoặc `--x`|
|**Bitwise**|`&`|`a & b`|
||`|`|
||`^`|`a ^ b`|
||`~`|`~a`|
||`<<`|`a << 2`|
||`>>`|`a >> 2`|
||`>>>`|`a >>> 2`|
|**Khác**|`?:` (ternary)|`(a > b ? a : b)`|
||`instanceof`|`obj instanceof String`|
||`new`|`new Student()`|

# String

|Tên hàm|Chức năng|Ví dụ|
|---|---|---|
|`length()`|Lấy độ dài chuỗi|`"Java".length()` → `4`|
|`charAt(i)`|Lấy ký tự tại vị trí `i`|`"Java".charAt(0)` → `'J'`|
|`substring(a, b)`|Cắt chuỗi con từ `a` đến `b-1`|`"Hello".substring(1,4)` → `"ell"`|
|`contains(s)`|Kiểm tra có chứa chuỗi con|`"Java".contains("va")` → `true`|
|`startsWith(s)`|Kiểm tra bắt đầu bằng chuỗi con|`"Java".startsWith("Ja")` → `true`|
|`endsWith(s)`|Kiểm tra kết thúc bằng chuỗi con|`"Java".endsWith("va")` → `true`|
|`indexOf(s)`|Vị trí xuất hiện đầu tiên|`"banana".indexOf("na")` → `2`|
|`lastIndexOf(s)`|Vị trí xuất hiện cuối cùng|`"banana".lastIndexOf("na")` → `4`|
|`equals(s)`|So sánh chính xác (hoa/thường)|`"Java".equals("java")` → `false`|
|`equalsIgnoreCase(s)`|So sánh không phân biệt hoa/thường|`"Java".equalsIgnoreCase("java")` → `true`|
|`compareTo(s)`|So sánh thứ tự từ điển|`"a".compareTo("b")` → `-1`|
|`toLowerCase()`|Chuyển thành chữ thường|`"JAVA".toLowerCase()` → `"java"`|
|`toUpperCase()`|Chuyển thành chữ hoa|`"java".toUpperCase()` → `"JAVA"`|
|`trim()`|Xóa khoảng trắng đầu/cuối|`" hi ".trim()` → `"hi"`|
|`replace(x, y)`|Thay ký tự/chuỗi|`"Java".replace("a","o")` → `"Jovo"`|
|`split(regex)`|Tách chuỗi thành mảng|`"a,b,c".split(",")` → `["a","b","c"]`|
|`isEmpty()`|Kiểm tra chuỗi rỗng|`"".isEmpty()` → `true`|
|`isBlank()` _(Java 11+)_|Kiểm tra rỗng hoặc toàn khoảng trắng|`" ".isBlank()` → `true`|
|`join(delim, …)`|Nối nhiều chuỗi có dấu phân cách|`String.join("-", "a","b")` → `"a-b"`|
|`repeat(n)` _(Java 11+)_|Lặp lại chuỗi n lần|`"ha".repeat(3)` → `"hahaha"`|
|`format(fmt, args…)`|Định dạng chuỗi|`String.format("Hi %s", "Java")` → `"Hi Java"`|
|`valueOf(x)`|Chuyển kiểu khác thành chuỗi|`String.valueOf(123)` → `"123"`|

- `\\n` → New Line
- `\\t` → Tab
- `\\b` → Backspace
- `\\r` → Carriage Return
- `\\f` → Form Feed
- `\\'` → Single Quote
- `\\"` → Double Quote
- `\\\\` → Backslash

```java
char c = '\\'';   // biến c lưu ký tự '
System.out.println(c);  // in ra: '

String s = "He said: \\"Hello\\"";
System.out.println(s);  // in ra: He said: "Hello"

String path = "C:\\\\Users\\\\Admin\\\\Documents";
System.out.println(path);  
// in ra: C:\\Users\\Admin\\Documents
```

# Maths

|Hàm|Chức năng|Ví dụ|
|---|---|---|
|`Math.abs(x)`|Trị tuyệt đối|`Math.abs(-5)` → `5`|
|`Math.max(a, b)`|Giá trị lớn nhất|`Math.max(3,7)` → `7`|
|`Math.min(a, b)`|Giá trị nhỏ nhất|`Math.min(3,7)` → `3`|
|`Math.pow(a, b)`|Lũy thừa `a^b`|`Math.pow(2,3)` → `8.0`|
|`Math.sqrt(x)`|Căn bậc hai|`Math.sqrt(16)` → `4.0`|
|`Math.cbrt(x)`|Căn bậc ba|`Math.cbrt(27)` → `3.0`|
|`Math.round(x)`|Làm tròn (long/int)|`Math.round(4.6)` → `5`|
|`Math.ceil(x)`|Làm tròn lên|`Math.ceil(4.2)` → `5.0`|
|`Math.floor(x)`|Làm tròn xuống|`Math.floor(4.8)` → `4.0`|
|`Math.random()`|Số ngẫu nhiên [0.0, 1.0)|`Math.random()` → vd: `0.72`|
|`Math.sin(x)`|Sin (radian)|`Math.sin(Math.PI/2)` → `1.0`|
|`Math.cos(x)`|Cos (radian)|`Math.cos(0)` → `1.0`|
|`Math.tan(x)`|Tang (radian)|`Math.tan(Math.PI/4)` → `1.0`|
|`Math.asin(x)`|Arcsin (radian)|`Math.asin(1)` → `1.5707...`|
|`Math.acos(x)`|Arccos (radian)|`Math.acos(0)` → `1.5707...`|
|`Math.atan(x)`|Arctan (radian)|`Math.atan(1)` → `0.7853...`|
|`Math.toRadians(x)`|Đổi độ → radian|`Math.toRadians(180)` → `3.14159`|
|`Math.toDegrees(x)`|Đổi radian → độ|`Math.toDegrees(Math.PI)` → `180.0`|
|`Math.log(x)`|Logarit tự nhiên (ln)|`Math.log(Math.E)` → `1.0`|
|`Math.log10(x)`|Logarit cơ số 10|`Math.log10(1000)` → `3.0`|
|`Math.exp(x)`|e^x|`Math.exp(1)` → `2.718...`|
|`Math.signum(x)`|Trả về -1, 0, 1 theo dấu|`Math.signum(-5)` → `-1.0`|

# Condition statements

```java
boolean isRaining = false;

if (isRaining) {
  System.out.println("Bring an umbrella!");
} else {
  System.out.println("No rain today, no need for an umbrella!");
}
```

```java
// If an if statement has only one line of code, you can write it without curly braces { }:
if (20 > 18)
  System.out.println("20 is greater than 18");
```

```java
// Short hand
int time = 20;
String result = (time < 18) ? "Good day." : "Good evening.";
System.out.println(result);
```

# **Switch Statements**

```java
int day = 4;
switch (day) {
  case 1:
    System.out.println("Monday");
    break;
  case 2:
    System.out.println("Tuesday");
    break;
  case 3:
    System.out.println("Wednesday");
    break;
  case 4:
    System.out.println("Thursday");
    break;
  case 5:
    System.out.println("Friday");
    break;
  case 6:
    System.out.println("Saturday");
    break;
  case 7:
    System.out.println("Sunday");
    break;
  default:
    System.out.println("Looking forward to the Weekend");
}
// Outputs "Thursday" (day 4)
```

# Loop

```java
int i = 0;
while (i < 5) {
  System.out.println(i);
  i++;
}
```

```java
int i = 0;
do {
  System.out.println(i);
  i++;
}
while (i < 5);
```

```java
for (int i = 0; i < 5; i++) {
  System.out.println(i);
}
```

```java
int[] numbers = {10, 20, 30, 40};

for (int num : numbers) {
  System.out.println(num);
}
```

# break/continue

- `break` = stop the loop completely.
- `continue` = skip this round, but keep looping.

```java
for (int i = 0; i < 10; i++) {
  if (i == 4) {
    continue;
    break;
  }
  System.out.println(i);
}
```

# Arrays

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
int[] myNum = {10, 20, 30, 40};
String[] cars = new String[4]; // size is 4
String[] cars = new String[] {"Volvo", "BMW", "Ford", "Mazda"}; // without specifying the number of elements
int[][] myNumbers = { {1, 4, 2}, {3, 6, 8} };
```

# Function

- Một `function` phải được khai báo trong 1 `class`

```java
public class Main {
  static void myMethod() {
    System.out.println("I just got executed!");
  }
  
  static void myMethod(String fname) {
    System.out.println(fname + " Refsnes");
  }
  
  static void myMethod(String fname, int age) {
    System.out.println(fname + " is " + age);
  }
  
  static int myMethod(int x) {
    return 5 + x;
  }

  public static void main(String[] args) {
    myMethod();
    myMethod("Jenny");
    myMethod("Liam", 5);
    System.out.println(myMethod(3));
  }
}
```

# Class - OOP

Trong Java, một file `.java` hoàn toàn có thể chứa nhiều class. Tuy nhiên, có một **quy tắc quan trọng**:

- Trong một file `.java`, **chỉ được phép có duy nhất một `public class`**.
- Tên file **phải trùng tên với class được khai báo là `public`**.

## this keyword - this()

- Gọi constructor khác trong cùng một class.
- Thường dùng để tránh trùng lặp code khi có nhiều **constructor overload**.
- The call to `this()` must be the **first statement** inside the constructor.

Trường hợp dùng `this()`

```java
class User {
    String username;
    String email;
    String password;
    int age;

    // Constructor mặc định
    User() {
        this("guest", "guest@example.com", "123456", 0);
    }

    // Constructor khi chỉ biết username và email
    User(String username, String email) {
        this(username, email, "123456", 0); 
    }

    // Constructor khi biết username, email, password
    User(String username, String email, String password) {
        this(username, email, password, 0);
    }

    // Constructor đầy đủ
    User(String username, String email, String password, int age) {
        this.username = username;
        this.email = email;
        this.password = password;
        this.age = age;
    }
}
```

Trường hợp nếu không dùng `this()`

```java
class User {
    String username;
    String email;
    String password;
    int age;

    // Constructor mặc định
    User() {
        this.username = "guest";
        this.email = "guest@example.com";
        this.password = "123456";
        this.age = 0;
    }

    // Constructor khi chỉ biết username và email
    User(String username, String email) {
        this.username = username;
        this.email = email;
        this.password = "123456";
        this.age = 0;
    }

    // Constructor khi biết username, email, password
    User(String username, String email, String password) {
        this.username = username;
        this.email = email;
        this.password = password;
        this.age = 0;
    }

    // Constructor đầy đủ
    User(String username, String email, String password, int age) {
        this.username = username;
        this.email = email;
        this.password = password;
        this.age = age;
    }
}
```

## **Access Modifiers**

Đối với **class:**

- `public`: **class** có thể được truy cập bởi bất kỳ **class** khác.
- `default`: chỉ có các class trong cùng 1 **package** mới có thể truy cập, dùng trong trường hợp không chỉ định **access modifiers.**

Đối với **attributes, methods** và **constructors:**

- `public`: có thể được truy cập bởi bất kỳ **class** khác.
- `private`: chỉ có thể được truy cập bởi chính **class** chứa nó.
- `protected`: có thể được truy cập trong cùng 1 **package** và class con/class dẫn xuất.
- `default`: chỉ có thể được truy cập trong cùng 1 **package**.

## Non-Access Modifiers

1. `final`: dùng khi bạn muốn **đảm bảo tính bất biến** (immutability) hoặc giữ nguyên logic quan trọng, tránh override sai mục đích.
2. `static`: dùng khi một biến hoặc phương thức thuộc về **class** chứ không riêng từng đối tượng.
3. `abstract`: dùng để thể hiện **tính trừu tượng** và **đa hình**, đảm bảo subclass triển khai những hành vi bắt buộc.

Đối với **class**:

- `final`: **class** không thể được kế thừa bởi **class** khác.
- `abstract`: không thể tạo **object** từ **class**, chỉ để kế thừa.

Đối với **attributes, methods** và **constructors:**

- `final`: method không thể bị **override**, attribute không thể bị thay đổi giá trị sau khi gán lần đầu.
- `static`: thuộc về **class**, không thuộc về **object** có nghĩa là tất cả các **object** cùng **class** sẽ dùng và chia sẻ cùng 1 **static attribute**, **static method** có thể được gọi mà không cần phải khởi tạo **object**.
- `abstract`: chỉ dùng trong **abstract class**, **method** không có nội dung bên trong và **subclass** bắt buộc phải **override** **method** đó.

## Encapsulation

**Encapsulation** là việc **gói dữ liệu (fields/attributes) và hành vi (methods)** của đối tượng vào chung một class, và **kiểm soát quyền truy cập** đến dữ liệu đó. **Encapsulation = Data hiding + Controlled access**.

Cung cấp **getter/setter** hoặc các method để truy cập / thay đổi giá trị biến `private` cách an toàn.

Lợi ích của encapsulation:

- **Bảo mật dữ liệu**: tránh cho code bên ngoài thay đổi trực tiếp thuộc tính quan trọng.
- **Kiểm soát cách dữ liệu được sửa đổi**: chỉ cho phép thay đổi theo logic định sẵn (như rút tiền không thể âm).
- **Dễ bảo trì, thay đổi code bên trong mà không ảnh hưởng bên ngoài**.
- **Tăng tính module**: mỗi class là một khối độc lập, dễ quản lý.

## Inheritance

**Kế thừa (Inheritance)** là cơ chế cho phép một class (gọi là **subclass / child class**) kế thừa **thuộc tính (fields)** và **hành vi (methods)** của một class khác (gọi là **superclass / parent class**).

👉 Giúp **tái sử dụng code**, mở rộng hoặc thay đổi hành vi mà không cần viết lại từ đầu.

Một class **chỉ kế thừa trực tiếp 1 class** (_single inheritance_), nhưng có thể kế thừa gián tiếp (đa tầng).

Java **không hỗ trợ đa kế thừa class** để tránh “diamond problem”.

```java
class Parent {
    void speak() {
        System.out.println("I am parent");
    }
}

class Child extends Parent {
    void play() {
        System.out.println("I am playing");
    }
}

public class Main {
    public static void main(String[] args) {
        Child c = new Child();
        c.speak(); // kế thừa từ Parent
        c.play();  // riêng của Child
    }
}
```

## Polymorphism

- **Tái sử dụng code**: superclass định nghĩa method chung, subclass tùy biến theo nhu cầu.
- **Mở rộng dễ dàng**: thêm subclass mới mà không phải thay đổi code cũ.
- **Tăng tính linh hoạt**: code có thể làm việc với “kiểu cha” nhưng thực tế xử lý theo “kiểu con”.

```java
class Animal {
    void makeSound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Woof!");
    }
}

class Cat extends Animal {
    @Override
    void makeSound() {
        System.out.println("Meow!");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal a1 = new Dog(); // upcasting
        Animal a2 = new Cat();

        a1.makeSound(); // Woof!
        a2.makeSound(); // Meow!
    }
}
```

## Abstraction

- **Abstraction** = Ẩn đi chi tiết cài đặt, chỉ **lộ ra những gì cần thiết** để sử dụng.
    
- Giúp lập trình viên tập trung vào **"cái gì"** thay vì **"như thế nào"**.
    
- **Giảm phức tạp**: chỉ quan tâm “làm gì” chứ không cần biết “làm thế nào”.
    
- **Tăng tính mở rộng**: dễ thay đổi cài đặt bên trong mà không ảnh hưởng code sử dụng.
    
- **Chuẩn hóa hành vi**: giúp định nghĩa các hành vi chung (vd: mọi `Vehicle` đều phải `move()` nhưng cách move thì khác nhau).
    
- Trong Java, có 2 cách chính để thực hiện trừu tượng:
    
    1. **Abstract class**
    
    ```java
    abstract class Animal {
        abstract void sound(); // method trừu tượng (không có thân)
        
        void sleep() { // method bình thường
            System.out.println("Sleeping...");
        }
    }
    
    class Dog extends Animal {
        @Override
        void sound() {
            System.out.println("Dog barks");
        }
    }
    
    public class Main {
    		public static void main(String[] args) {
    		    Dog myDog = new Dog(); 
    		    myDog.sound(); // Dog barks
    		    myPig.sleep(); // Sleeping...
    	  }
    }
    ```
    
    2. **Interface**
    
    - Trong interface class chỉ có abstraction method (trước Java 8) khác với abstraction class có cả non-abstraction method, interface method cũng không có body → mặc định method interface là abstract.
    - Giống với abstraction class, không thể tạo object từ interface.
    - Phải override các method interface ở subclass.
    - Interface không có constructor, còn abstract class thì vẫn có.
    - Interface attribute mặc định sẽ là public, static và final (hằng số). Còn abstract class có thể có biến thường và hằng số.
    - Interface chỉ chứa phương thức public, còn abstract class có thể có phương thức public, private, protected.
    - Dùng từ khóa `implements` để triển khai interface, còn abstract class dùng `extends` để kế thừa.
    - Một class có thể implement nhiều interface (đa kế thừa), nhưng chỉ có thể extends 1 abstract class

```java
interface Vehicle {
    void move();
}

class Car implements Vehicle {
    public void move() {
        System.out.println("Car is moving");
    }
}
```

✅ **Tóm lại**:

- **Abstract class** → dùng khi các lớp con có **bản chất chung** và cần chia sẻ **thuộc tính + logic**. Ví dụ: `Animal` (trừu tượng) → `Dog`, `Cat` (cụ thể).
- **Interface** → dùng khi muốn định nghĩa **hành vi** để nhiều class khác nhau có thể “cam kết” thực hiện, thường dùng để tách **API** và **Implementation**. Ví dụ: `Flyable`, `Serializable`, `Comparable`.

## super keyword

- `super` là **từ khóa** trong Java, dùng để **tham chiếu đến class cha (superclass)** trực tiếp của một class.
- Nó thường xuất hiện trong bối cảnh kế thừa (inheritance).
- `super` chỉ trỏ đến **lớp cha trực tiếp**, không nhảy lên nhiều tầng một lúc.

**(a) Gọi constructor của class cha**

- Dùng `super(...)` để gọi constructor của superclass.
- Luôn phải là **dòng đầu tiên** trong constructor con.

```java
class Animal {
    Animal(String name) {
        System.out.println("Animal constructor: " + name);
    }
}

class Dog extends Animal {
    Dog(String name) {
        super(name); // gọi constructor của Animal
        System.out.println("Dog constructor: " + name);
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog("Buddy");
    }
}
/* Output: 
Animal constructor: Buddy
Dog constructor: Buddy
*/
```

**(b) Gọi method của class cha**

- Nếu subclass **override method** của superclass, bạn có thể gọi lại method gốc của cha bằng `super.methodName()`.

```java
class Animal {
    void makeSound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        super.makeSound(); // gọi method từ Animal
        System.out.println("Woof!");
    }
}
/*
Some sound
Woof!
*/
```

**(c) Truy cập biến/field của class cha**

- Nếu subclass có **field trùng tên** với superclass, dùng `super.fieldName` để phân biệt.

```java
class Animal {
    String type = "Animal";
}

class Dog extends Animal {
    String type = "Dog";

    void printTypes() {
        System.out.println(type);        // Dog
        System.out.println(super.type);  // Animal
    }
}
```

## Inner class

- **Inner class** = class được khai báo **bên trong một class khác**.
- Dùng để **nhóm chặt chẽ** các class có quan hệ mật thiết, tránh để lộ ra bên ngoài.
- **Có nên sử dụng Inner Class không?**

👉 **Có, nếu đúng tình huống**:

- Khi một class chỉ **phục vụ riêng cho outer class** → không cần “lộ mặt” ra ngoài.
- Khi cần code ngắn gọn (ví dụ anonymous inner class cho event handler, thread runnable).
- Khi muốn tăng **tính đóng gói** (Encapsulation) và giảm “rác” trong package.

👉 **Không nên, nếu**:

- Inner class quá phức tạp, có nhiều logic → nên tách ra file riêng cho rõ ràng.
- Lạm dụng anonymous inner class → code khó đọc (Java 8+ thì nên dùng **lambda expressions** thay thế).
- Static nested class chứa nhiều logic lớn → dễ biến thành “God class” khó bảo trì.

```java
class OuterClass {
  int x = 10;

  class InnerClass {
    int y = 5;
  }
}

public class Main {
  public static void main(String[] args) {
    OuterClass myOuter = new OuterClass();
    OuterClass.InnerClass myInner = myOuter.new InnerClass();
    System.out.println(myInner.y + myOuter.x);
  }
}
```

## Anonymous class

- Là một **class không tên**, được khai báo và khởi tạo **ngay tại chỗ** để **override nhanh** method từ abstract class hoặc interface.
- Nó **mở rộng một class** hoặc **implements một interface** mà không cần tạo một class riêng biệt.
- Thường dùng để viết code ngắn gọn khi chỉ cần **dùng 1 lần**.

```java
// Anonymous class từ interface

Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("Chạy bằng anonymous class");
    }
};
r.run();

// Anonymous class từ abstract class
abstract class Animal {
    abstract void sound();
}

Animal dog = new Animal() {
    @Override
    void sound() {
        System.out.println("Woof woof!");
    }
};
dog.sound();
```

```java
// Anonymous class từ interface
interface Greeting {
		void run();
}

Greeting r = new Greeting() {
    @Override
    public void run() {
        System.out.println("Chạy bằng anonymous class");
    }
};
r.run();

// Anonymous class từ abstract class
abstract class Animal {
    abstract void sound();
}

Animal dog = new Animal() {
    @Override
    void sound() {
        System.out.println("Woof woof!");
    }
};
dog.sound();
```

# Java package

Được dùng để nhóm các class, interface, sub-package có liên quan. Tránh name conflicts, quản lý code tốt hơn, tái sử dụng code dễ dàng. Package được chia thành 2 loại:

1. **Built-in Packages (packages from the Java API)**

Ví dụ:

- `java.util` (ArrayList, HashMap, Date, Scanner, …)
- `java.io` (File, InputStream, OutputStream, …)
- `java.sql` (Connection, ResultSet, …)

1. **User-defined Packages (create your own packages)**

Tạo package (file này nằm trong `src/myapp/models/User.java`)

```java
package myapp.models;   // khai báo package ở dòng đầu tiên

public class User {
    private String name;

    public User(String name) {
        this.name = name;
    }

    public void printName() {
        System.out.println("Name: " + name);
    }
}
```

Dùng package

```java
package myapp.services;

import myapp.models.User;   // import class từ package khác

public class UserService {
    public static void main(String[] args) {
        User u = new User("Alice");
        u.printName();
    }
}
```

# Enums

- `enum` (enumeration) là một **kiểu dữ liệu đặc biệt trong Java - public, static và final**.
- Dùng để định nghĩa một **tập hợp hằng số cố định** (constants).
- Thường dùng trong các **trạng thái, quyền, lựa chọn cố định**.
- Nó có thể chứa:
    - Thuộc tính (fields).
    - Constructor.
    - Phương thức.

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}
Day today = Day.MONDAY;

if (today == Day.MONDAY) {
    System.out.println("Hôm nay là thứ Hai");
}
```

**Enum Constructor**

- Enum Constructor được gọi tự động khi constant được khởi tạo, không thể tự gọi nó.
- Enum Constructor phải là **private.**

Ví dụ sau đây: mỗi constant trong enum có 1 giá trị string được thiết lập thông qua constructor.

```java
enum Level {
  // Enum constants (each has its own description)
  LOW("Low level"),
  MEDIUM("Medium level"),
  HIGH("High level");

  // Field (variable) to store the description text
  private String description;

  // Constructor (runs once for each constant above)
  private Level(String description) {
    this.description = description;
  }

  // Getter method to read the description
  public String getDescription() {
    return description;
  }
}

public class Main {
  public static void main(String[] args) {
    Level myVar = Level.MEDIUM; // Pick one enum constant
    System.out.println(myVar.getDescription()); // Prints "Medium level"
  }
}
```

Các method có sẵn trong enum:

```java
Day today = Day.FRIDAY;

// Trả về chuỗi tên hằng số
System.out.println(today.name());   // "FRIDAY"

// Trả về vị trí (index, bắt đầu từ 0)
System.out.println(today.ordinal()); // 4

// Lấy toàn bộ các giá trị
for (Day d : Day.values()) {
    System.out.println(d);
}
```

Ví dụ thực tế:

```java
enum Planet {
    EARTH(5.97, 6371),
    MARS(0.642, 3389),
    JUPITER(1898, 69911);

    private double mass;    // khối lượng (10^24 kg)
    private double radius;  // bán kính (km)

    // Constructor của enum luôn là private
    private Planet(double mass, double radius) {
        this.mass = mass;
        this.radius = radius;
    }

    public double getMass() {
        return mass;
    }

    public double getRadius() {
        return radius;
    }
}

public class Main {
    public static void main(String[] args) {
        Planet p = Planet.EARTH;
        System.out.println("Trái đất có khối lượng: " + p.getMass());
    }
}
```

# User Input

`Scanner` là class trong gói `java.util` dùng phổ biến nhất để đọc input.

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Nhập tên: ");
        String name = sc.nextLine();   // đọc chuỗi

        System.out.print("Nhập tuổi: ");
        int age = sc.nextInt();        // đọc số nguyên

        System.out.println("Xin chào " + name + ", bạn " + age + " tuổi.");
    }
}
```

|Method|Description|
|---|---|
|`nextBoolean()`|Reads a `boolean` value from the user|
|`nextByte()`|Reads a `byte` value from the user|
|`nextDouble()`|Reads a `double` value from the user|
|`nextFloat()`|Reads a `float` value from the user|
|`nextInt()`|Reads a `int` value from the user|
|`nextLine()`|Reads a `String` value from the user|
|`nextLong()`|Reads a `long` value from the user|
|`nextShort()`|Reads a `short` value from the user|

⚠️ **Lưu ý**: Sau khi dùng `nextInt()` hoặc `nextDouble()`, cần gọi thêm `nextLine()` để bỏ ký tự xuống dòng `\\n`. Vì ký tự **Enter (`\\n`)** vẫn còn trong bộ đệm.

Ví dụ:

```java
int age = sc.nextInt();
sc.nextLine(); // bỏ dòng thừa
String name = sc.nextLine();
```

# Java Error

Các loại **Error** trong Java:

- `Compile-Time Error`: được phát hiện bởi compiler, ngăn code chạy chương trình. Ví dụ: thiếu `;` ,không khai báo biến, …
- `Runtime Error`:xảy ra khi chương trình đang chạy, thường gây crashes. Ví dụ: chia cho 0, array index vượt ngoài phạm vi, …
- `Logical Error`: code chạy nhưng cho ra output sai, khó phát hiện nhất.

**Debugging:** quá trình xác định và sửa lỗi bằng cách thông thường sau:

- Đọc error message.
- Kiểm tra các đoạn code nhỏ 1 cách độc lập.
- Từng bước theo dõi giá trị biến.

**Exception Handling:**

```java
public class Main {
  public static void main(String[] args) {
    try {
      int[] myNumbers = {1, 2, 3};
      System.out.println(myNumbers[10]);
    } 
    catch (ArithmeticException e) {
      System.out.println("Cannot divide by zero.");
    }
    catch (ArithmeticException | ArrayIndexOutOfBoundsException e) {
		  System.out.println("Math error or array error occurred.");
		}
    catch (Exception e) { // 
      System.out.println("Something went wrong.");
    } 
    finally {
      System.out.println("The 'try catch' is finished.");
    }
  }
}
```

**throw keyword**: tạo 1 custom error

```java
public class Main {
  static void checkAge(int age) {
    if (age < 18) {
      throw new ArithmeticException("Access denied - You must be at least 18 years old.");
    }
    else {
      System.out.println("Access granted - You are old enough!");
    }
  }

  public static void main(String[] args) {
    checkAge(15); // Set age to 15 (which is below 18...)
  }
}
```

---
# Java File Handling
File Handling trong Java là cách làm việc với **tệp tin** và **thư mục** (files & directories), bao gồm các thao tác:

- Tạo file/thư mục
    
- Đọc file
    
- Ghi file
    
- Cập nhật (append)
    
- Xóa file
    
- Kiểm tra thông tin (tên, kích thước, quyền truy cập, …)

Java hỗ trợ xử lý file qua các **class** trong package `java.io` và `java.nio`.

class `File` cung cấp nhiều phương thức trong việc tạo/xóa và lấy thông tin về file:

| Method              | Type     | Description                                    |
| ------------------- | -------- | ---------------------------------------------- |
| `canRead()`         | Boolean  | Tests whether the file is readable or not      |
| `canWrite()`        | Boolean  | Tests whether the file is writable or not      |
| `createNewFile()`   | Boolean  | Creates an empty file                          |
| `delete()`          | Boolean  | Deletes a file                                 |
| `exists()`          | Boolean  | Tests whether the file exists                  |
| `getName()`         | String   | Returns the name of the file                   |
| `getAbsolutePath()` | String   | Returns the absolute pathname of the file      |
| `length()`          | Long     | Returns the size of the file in bytes          |
| `list()`            | String[] | Returns an array of the files in the directory |
| `mkdir()`           | Boolean  | Creates a directory                            |

---
## Create File

Sử dụng phương thức `createNewFile()` từ class `File`:
- trả về `true` nếu file được tạo thành công.
- trả về `false` nếu file đã tồn tại.

```java
import java.io.File;       // Import the File class
import java.io.IOException; // Import IOException to handle errors

public class CreateFile {
  public static void main(String[] args) {
    try {
      File myObj = new File("filename.txt"); // Create File object
      if (myObj.createNewFile()) {           // Try to create the file
        System.out.println("File created: " + myObj.getName());
      } else {
        System.out.println("File already exists.");
      }
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace(); // Print error details
    }
  }
}
```

- Nếu muốn tạo 1 thư mục mới -> dùng phương thức `mkdir()`

```java
File dir = new File("myFolder");
if (dir.mkdir()) {
    System.out.println("Thư mục được tạo.");
}
```

- Thông thường nó sẽ tạo file trong cùng thư mục của chương trình. Nếu muốn chỉ định chi tiết vị trí của file được tạo thì:

```java
File myObj = new File("C:\\Users\\MyName\\filename.txt");
```

---
## Write File

- Sử dụng class `FileWriter` cùng với phương thức `write`.
- Nếu file chưa tồn tại thì nó sẽ tạo file mới.
- Sau khi viết file thì phải dùng `close()` để đóng file lại.

```java
import java.io.FileWriter;   // Import the FileWriter class
import java.io.IOException;  // Import the IOException class

public class WriteToFile {
  public static void main(String[] args) {
    try {
      FileWriter myWriter = new FileWriter("filename.txt");
      myWriter.write("Files in Java might be tricky, but it is fun enough!");
      myWriter.close();  // must close manually
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

- Viết file với `try-with-resources`: nếu quá trình viết file thành công hay bị lỗi thì nó cũng sẽ tự đóng file lại --> tiện hơn không cần phải đóng file tự động và code ngắn hơn khi gộp chung với cú pháp bắt lỗi.

```java
import java.io.FileWriter;
import java.io.IOException;

public class WriteToFile {
  public static void main(String[] args) {
    // FileWriter will be closed automatically here
    try (FileWriter myWriter = new FileWriter("filename.txt")) {
      myWriter.write("Files in Java might be tricky, but it is fun enough!");
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

- Append File: thông thường, `FileWriter` sẽ ghi đè lên file nếu file đã tồn tại, nếu muốn thêm nội dung tại phần cuối của file thì --> thêm `true` trong tham số thứ hai của `FileWriter`

```java
try (FileWriter myWriter = new FileWriter("filename.txt", true)) {
      myWriter.write("\nAppended text!");
      System.out.println("Successfully appended to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
```

---
## Read File

- Sử dụng class `Scanner` để đọc nội dung file.

```java
import java.io.File;                  // Import the File class
import java.io.FileNotFoundException; // Import this class to handle errors
import java.util.Scanner;             // Import the Scanner class to read text files

public class ReadFile {
  public static void main(String[] args) {
    File myObj = new File("filename.txt");

    // try-with-resources: Scanner will be closed automatically
    try (Scanner myReader = new Scanner(myObj)) {
      while (myReader.hasNextLine()) {
        String data = myReader.nextLine();
        System.out.println(data);
      }
    } catch (FileNotFoundException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

- Nếu muốn đọc thông tin của file thì dùng class `File`:

```java
import java.io.File;  // Import the File class

public class GetFileInfo {   public static void main(String[] args) {
    File myObj = new File("filename.txt");
    if (myObj.exists()) {
      System.out.println("File name: " + myObj.getName());
      System.out.println("Absolute path: " + myObj.getAbsolutePath());
      System.out.println("Writeable: " + myObj.canWrite());
      System.out.println("Readable " + myObj.canRead());
      System.out.println("File size in bytes " + myObj.length());
    } else {
      System.out.println("The file does not exist.");
    }
  }
}
```

=> Output:

```bash
File name: filename.txt  
Absolute path: C:\Users\MyName\filename.txt  
Writeable: true  
Readable: true  
File size in bytes: 0
```

---
## Delete File

- Sử dụng phương thức `delete()`:

```java
import java.io.File;  // Import the File class

public class DeleteFile {
  public static void main(String[] args) { 
    File myObj = new File("filename.txt"); 
    if (myObj.delete()) { 
      System.out.println("Deleted the file: " + myObj.getName());
    } else {
      System.out.println("Failed to delete the file.");
    } 
  } 
}
```

- Nếu muốn xóa 1 thư mục rỗng:

```java
import java.io.File; 

public class DeleteFolder {
  public static void main(String[] args) { 
    File myObj = new File("C:\\Users\\MyName\\Test"); 
    if (myObj.delete()) { 
      System.out.println("Deleted the folder: " + myObj.getName());
    } else {
      System.out.println("Failed to delete the folder.");
    } 
  } 
```

---
# Java I/O Streams

- Class `File` được sử dụng để lấy thông tin về file hoặc tạo/xóa file.
- Nhưng class `File` không đọc và ghi file, phải dùng các class khác như `FileWriter` và `Scanner`.
- I/O Stream linh hoạt hơn trong việc đọc và ghi file cùng với làm việc với binary data (ảnh, video, ...)
- **I/O (Input/Output)**: là quá trình **đọc dữ liệu từ nguồn (input)** và **ghi dữ liệu ra đích (output)**.

**Các loại Stream:**

**Byte Stream (`InputStream` / `OutputStream`)**:

- Làm việc với **dữ liệu nhị phân** (binary: hình ảnh, âm thanh, PDF, file nén, …).
    
- Đọc/ghi từng byte (8-bit).
    
- **Các class chính:**
    
    - `InputStream` (trừu tượng) và các lớp con:
        
        - `FileInputStream` → đọc file nhị phân
            
        - `BufferedInputStream` → đọc nhanh hơn bằng buffer
            
        - `DataInputStream` → đọc dữ liệu nguyên thủy (int, double, …)
            
    - `OutputStream` (trừu tượng) và các lớp con:
        
        - `FileOutputStream` → ghi file nhị phân
            
        - `BufferedOutputStream` → ghi nhanh hơn bằng buffer
            
        - `DataOutputStream` → ghi dữ liệu nguyên thủy

**Character Stream (`Reader` / `Writer`)**:

- Làm việc với **dữ liệu văn bản (text)** (Unicode, UTF-8, …).
    
- Đọc/ghi theo **ký tự (16-bit)**.
    
- **Các class chính:**
    
    - `Reader`:
        
        - `FileReader` → đọc file văn bản
            
        - `BufferedReader` → đọc nhanh, hỗ trợ `readLine()`
            
    - `Writer`:
        
        - `FileWriter` → ghi file văn bản
            
        - `BufferedWriter` → ghi nhanh, hỗ trợ `newLine()`
            
        - `PrintWriter` → ghi văn bản tiện lợi hơn (tương tự `System.out`)

---
## FileInputStream

- Khi đọc file hoặc input từ bàn phím, `Scanner` vô cùng hữu dụng nhưng khi ta muốn đọc các loại dữ liêu nhị phân như: ảnh, audio, pdf thì `FileInputStream` sẽ tốt hơn, mạnh mẽ hơn `Scanner` khi có thể xử lý đa dạng các loại file không chỉ text. Vì `FileInputStream` đọc từng bytes chứ không chỉ giới hạn chỉ đọc text.

1. Đọc file text
```java
import java.io.FileInputStream;  // Import FileInputStream
import java.io.IOException;      // Import IOException

public class Main {
  public static void main(String[] args) {
    // try-with-resources: FileInputStream will be closed automatically
    try (FileInputStream input = new FileInputStream("filename.txt")) {

      int i;  // variable to store each byte that is read

      // Read one byte at a time until end of file (-1 means "no more data")
      while ((i = input.read()) != -1) {
        // Convert the byte to a character and print it to the console
        System.out.print((char) i);
      }

    } catch (IOException e) {
      // If an error happens (e.g. file not found), print an error message
      System.out.println("Error reading file.");
    }
  }
}
```

2. Copy binary file

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class CopyFile {
  public static void main(String[] args) {
    // Copy image.jpg into copy.jpg
    try (FileInputStream input = new FileInputStream("image.jpg");
         FileOutputStream output = new FileOutputStream("copy.jpg")) {

      int i;
      while ((i = input.read()) != -1) {
        output.write(i);  // write the raw byte to the new file
      }

      System.out.println("File copied successfully.");

    } catch (IOException e) {
      System.out.println("Error handling file.");
    }
  }
}
```

## FileOutputStream

- `FileOutputStream` ghi dữ liệu theo từng byte, không chỉ được sử dụng cho text mà còn ảnh, audio, pdf,...

1. Viết 1 file text, nếu file đã tồn tại thì nội dung bên trong file sẽ bị ghi đè

```java
import java.io.FileOutputStream;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    // The text we want to write
    String text = "Hello World!";

    // try-with-resources: stream will be closed automatically
    try (FileOutputStream output = new FileOutputStream("filename.txt")) {
      output.write(text.getBytes());  // convert text to bytes and write
      System.out.println("Successfully wrote to file.");
    } catch (IOException e) {
      System.out.println("Error writing file.");
      e.printStackTrace();
    }
  }
}
```

2. Copy binary file
- Giống ví dụ của `FileInputStream`

3. Append to a file

```java
import java.io.FileOutputStream;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    String text = "\nAppended text!";

    // true = append mode (keeps existing content)
    try (FileOutputStream output = new FileOutputStream("filename.txt", true)) {
      output.write(text.getBytes());
      System.out.println("Successfully appended to file.");
    } catch (IOException e) {
      System.out.println("Error writing file.");
      e.printStackTrace();
    }
  }
}
```

---
## BufferedReader và BufferedWriter

`BufferedReader` có thể đọc text từng dòng 1 với `readLine()`
`BufferedWriter` có thể viết text hiệu quả và thêm dòng mới với `newLine()`

Các lớp này thường được kết hợp với các lớp `FileReader`và `FileWriter` - thứ được dùng để xử lý việc mở hoặc tạo tệp. Các lớp đệm sau đó giúp đọc/ghi **nhanh hơn** bằng cách sử dụng bộ đệm bộ nhớ.

1. Đọc 1 file text (từng dòng 1)

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader br = new BufferedReader(new FileReader("filename.txt"))) {
      String line;
      while ((line = br.readLine()) != null) {
        System.out.println(line);
      }
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```

2. Viết vào 1 file text

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt"))) {
      bw.write("First line");
      bw.newLine();  // add line break
      bw.write("Second line");
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```

3. Append to a text file

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    // true = append mode
    try (BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt", true))) {
      bw.newLine();                      // move to a new line
      bw.write("Appended line");         // add new text at the end
      System.out.println("Successfully appended to the file.");
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```

---
# Java Data Structure

---
# Wrapper Class

Trong Java, **Wrapper Class** là các lớp cho phép **kiểu dữ liệu nguyên thủy (primitive types)** được coi như là 1 object.  
Java có 8 kiểu dữ liệu nguyên thủy:

- `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`

Tương ứng, Java cung cấp 8 Wrapper Class:

- `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, `Character`, `Boolean`

👉 Wrapper class cho phép:

- **Coi kiểu nguyên thủy như một object**.
    
- Sử dụng trong **Collection Framework** (vì collection không lưu primitive, chỉ lưu object).
    
- Cung cấp nhiều **hàm tiện ích** (parsing, chuyển đổi kiểu, so sánh, ...).

Khi sử dụng `Wrapper class` có 1 số hàm được sử dụng để lấy giá trị của wrapper object:
`intValue()`, `byteValue()`, `shortValue()`, `longValue()`, `floatValue()`, `doubleValue()`, `charValue()`, `booleanValue()`.

Ví dụ:

```java
public class WrapperExample {
    public static void main(String[] args) {
        // primitive
        int a = 5;

        // boxing (chuyển primitive thành wrapper object)
        Integer obj = Integer.valueOf(a);

        // auto-boxing (Java tự động convert)
        Integer autoObj = a;

        // unboxing (chuyển wrapper object về primitive)
        int b = obj.intValue();

        // auto-unboxing
        int c = autoObj;

        System.out.println("a = " + a);
        System.out.println("obj = " + obj);
        System.out.println("b = " + b);
        System.out.println("c = " + c);
    }
}
```

Output:

```bash
a = 5
obj = 5
b = 5
c = 5
```

**Ví dụ dùng trong collection:**
Vì `ArrayList` chỉ chứa object, không chứa primitive --> dùng `Wrapper class`

```java
import java.util.ArrayList;

public class WrapperCollection {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();

        // autoboxing: int -> Integer
        list.add(10);
        list.add(20);
        list.add(30);

        // auto-unboxing: Integer -> int
        int sum = 0;
        for (Integer num : list) {
            sum += num;
        }

        System.out.println("Sum = " + sum);
    }
}
```

 **Ví dụ Chuyển đổi từ String sang số:**
 
```java
public class WrapperParsing {
    public static void main(String[] args) {
        String str1 = "123";
        String str2 = "45.67";

        int num1 = Integer.parseInt(str1);   // String -> int
        double num2 = Double.parseDouble(str2); // String -> double

        System.out.println("num1 = " + num1);
        System.out.println("num2 = " + num2);
    }
}
```

---
# Java Generics

**Generics** trong Java cho phép bạn viết **code có thể tái sử dụng (reusable)** mà vẫn đảm bảo **kiểu dữ liệu an toàn (type safety)**.

Nói đơn giản:

- Bình thường bạn viết class/method chỉ làm việc với **một kiểu dữ liệu cụ thể** (ví dụ `int` hoặc `String`).
    
- Với **Generics**, bạn có thể viết code cho **nhiều kiểu dữ liệu khác nhau**, mà không cần viết lại cho từng kiểu.

👉 Generics thường dùng với **Collection** (List, Set, Map) và khi thiết kế **class, method, interface** có thể làm việc với nhiều kiểu dữ liệu.

Tại sao lại dùng?
- **Type Safety** (an toàn kiểu dữ liệu)
    
    - Tránh lỗi runtime khi ép kiểu sai.
        
    - Lỗi sẽ được phát hiện ngay ở compile-time.
        
- **Code Tái Sử Dụng**
    
    - Một class/method có thể dùng cho nhiều kiểu dữ liệu khác nhau.
        
- **Giảm ép kiểu (Casting)**
    
    - Không cần viết `(String)` hay `(Integer)` nhiều lần.

Ví dụ không dùng generic:

```java
import java.util.ArrayList;

public class WithoutGenerics {
    public static void main(String[] args) {
        ArrayList list = new ArrayList(); // không có generics
        list.add("Hello");
        list.add(100); // thêm cả số vào

        // Ép kiểu khi lấy ra (dễ lỗi runtime)
        String str = (String) list.get(0);
        String num = (String) list.get(1); // Lỗi runtime: ClassCastException
    }
}
```

Dùng generic:

```java
import java.util.ArrayList;

public class WithGenerics {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<>(); // chỉ cho String
        list.add("Hello");
        // list.add(100); // Lỗi compile-time (ngăn sai kiểu dữ liệu)

        String str = list.get(0); // Không cần ép kiểu
        System.out.println(str);
    }
}
```

👉 Nhờ Generics, lỗi được phát hiện sớm, code an toàn hơn.

- Generic Class

```java
// T generic type
class Box<T> {
    private T value;

    public void set(T value) {
        this.value = value;
    }

    public T get() {
        return value;
    }
}

public class GenericClassExample {
    public static void main(String[] args) {
        Box<Integer> intBox = new Box<>();
        intBox.set(123);
        System.out.println("Integer value: " + intBox.get());

        Box<String> strBox = new Box<>();
        strBox.set("Hello Generics");
        System.out.println("String value: " + strBox.get());
    }
}
```

👉 `Box<T>` có thể dùng cho bất kỳ kiểu nào (`Integer`, `String`, ...).

`T`là một generic type parameter. Nó giống như một placeholder cho một kiểu dữ liệu.

- Khi bạn tạo một `Box<String>`, `T`trở thành `String`.
- Khi bạn tạo một `Box<Integer>`, `T`trở thành `Integer`.

Theo cách này, cùng một lớp có thể được tái sử dụng với các kiểu dữ liệu khác nhau mà không cần phải viết lại code.

- Generic Method

```java
public class GenericMethodExample {
    // generic method với <T>
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        Integer[] intArray = {1, 2, 3, 4};
        String[] strArray = {"Java", "Generics", "Example"};

        printArray(intArray); // T = Integer
        printArray(strArray); // T = String
    }
}
```

- Bounded Types (Giới hạn kiểu dữ liệu có thể sử dụng)

```java
class Calculator<T extends Number> { // chỉ cho Number và con của Number
    public double add(T a, T b) {
        return a.doubleValue() + b.doubleValue();
    }
}

public class BoundedGenericsExample {
    public static void main(String[] args) {
        Calculator<Integer> intCalc = new Calculator<>();
        System.out.println("Sum = " + intCalc.add(10, 20));

        Calculator<Double> doubleCalc = new Calculator<>();
        System.out.println("Sum = " + doubleCalc.add(5.5, 3.3));

        // Calculator<String> strCalc = new Calculator<>(); // ❌ Lỗi vì String không có extends
    }
}
```

---
# Java Annotations

- **Annotation** (chú thích) trong Java là **metadata (siêu dữ liệu)** gắn vào code: **class, method, biến, parameter, package**.
    
- Metadata = dữ liệu mô tả code, **không trực tiếp ảnh hưởng đến logic** nhưng cung cấp thông tin cho **compiler**, **IDE**, hoặc **framework** (Spring, Hibernate, JUnit...).

👉 Bạn có thể coi **Annotation như special notes** để compiler hoặc công cụ khác biết phải xử lý code thế nào.


**Các Annotation có sẵn trong Java:**
1. `@Override`: Dùng để đảm bảo một method **ghi đè** từ superclass/interface.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}
```

👉 Nếu viết sai tên method (ví dụ `sounds()`), compiler sẽ báo lỗi ngay.

2. `@Deprecated`: Đánh dấu code **không nên dùng nữa** (nhưng vẫn chạy được).

```java
class OldAPI {
    @Deprecated
    void oldMethod() {
        System.out.println("This method is deprecated!");
    }
}

public class TestDeprecated {
    public static void main(String[] args) {
        OldAPI api = new OldAPI();
        api.oldMethod(); // Compiler sẽ cảnh báo
    }
}
```

3. `@SuppressWarnings`: Bỏ qua cảnh báo từ compiler.

```java
import java.util.ArrayList;

public class TestSuppressWarnings {
    @SuppressWarnings("unchecked")
    public static void main(String[] args) {
        ArrayList list = new ArrayList(); // raw type (cảnh báo)
        list.add("Hello");
        System.out.println(list.get(0));
    }
}
```

---
# Regular Expressions

**Regular Expression (Regex)** là một _mẫu_ (pattern) dùng để mô tả hoặc tìm các chuỗi ký tự thoả điều kiện nhất định. Regex rất mạnh để: kiểm tra định dạng (validation), tìm/chiết xuất (search & extract), thay thế (replace), tách chuỗi (split), v.v.

Java có package `java.util.regex` với hai lớp chính:

- `Pattern` — biên dịch regex thành một đối tượng pattern.
    
- `Matcher` — dùng pattern để tìm/so khớp trên một chuỗi.

---
# Java Thread

- **Thread** (luồng) là đơn vị thực thi nhỏ nhất trong tiến trình (process). Một process có thể chứa nhiều thread chia sẻ cùng vùng nhớ (heap) nhưng có stack riêng.
    
- **Tại sao dùng**: để làm **concurrency**/parallelism — xử lý nhiều tác vụ đồng thời (I/O-bound, CPU-bound trên multi-core), giữ UI không block, xử lý request đồng thời, v.v.
- Xử lý các task phức tạp ở trong thread mà không làm gián đoạn main program.

## Tạo thread

1. Dùng `extends`

```java
public class Main extends Thread {
  public void run() {
    System.out.println("This code is running in a thread");
  
```

2. Dùng `Runnable`

```java
public class Main implements Runnable {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

## Chạy Thread

1. Khi dùng `extends`

```java
public class Main extends Thread {
  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

2. Khi dùng `Runnable`

```java
public class Main implements Runnable {
  public static void main(String[] args) {
    Main obj = new Main();
    Thread thread = new Thread(obj);
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

## Concurrency Problems

Các luồng chạy tại cùng 1 thời điểm với các luồng khác, ko biết thứ tự khi nào code sẽ chạy. Khi luồng và chương trình chính đọc và ghi cùng 1 biến sẽ xảy ra các vấn đề không lường trước được.

Ví dụ sau đây khi không biết luồng chính hay chương trình chính tăng giá trị biến `amount`

```java
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println(amount);
    amount++;
    System.out.println(amount);
	}
	
	public void run() {
		amount++;	
	}
}
```

- Giải pháp --> dùng `isAlive()`

```java
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    // Wait for the thread to finish
    while(thread.isAlive()) {
      System.out.println("Waiting...");
    }
    // Update amount and print its value
    System.out.println("Main: " + amount);
    amount++;
    System.out.println("Main: " + amount);
  }
  public void run() {
    amount++;
  }
}
```

---
# Java Lambda

- **Lambda Expression** (biểu thức lambda) được giới thiệu từ **Java 8**.
    
- Nó giúp viết code ngắn gọn hơn bằng cách **biểu diễn một hàm (function) như một đối tượng**.
    
- Thay vì viết một **class ẩn danh (anonymous class)** để truyền vào một method, ta có thể dùng lambda.

```java
(int a, int b) -> a + b
(x, y) -> { return x * y; }
() -> System.out.println("Hello Lambda!")
```

```java
interface MathOperation {
    int operate(int a, int b);
}

public class LambdaMath {
    public static void main(String[] args) {
        MathOperation add = (a, b) -> a + b;
        MathOperation multiply = (a, b) -> a * b;

        System.out.println("Sum = " + add.operate(5, 3));
        System.out.println("Product = " + multiply.operate(5, 3));
    }
}
```