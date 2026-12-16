# General

- Python là **interpreter**: Chạy từng dòng mã lệnh một cách tuần tự, không biên dịch toàn bộ thành file mã máy như **compiler** --> Gặp lỗi ở đâu thì dừng ngay tại đó.
- Sử dụng `new lines` để kết thúc 1 câu lệnh thay vì dấu `;`.
- Test nhanh câu lệnh python trong cmd: gõ vào cmd `python` hoặc `py` --> nhập câu lệnh muốn test --> muốn thoát gõ `exit()`.
- Phụ thuộc vào các `indentation`, `whitespace` để xác định scope của vòng lặp, hàm và classes thay vì dùng cặp dấu `{}`.
- Khi dùng `indentation` để tạo scope thì khoảng cách thụt lề ở mỗi dòng phải như nhau.
- Python is an object-orientated language.

---
# Comment

```python
#This is a comment  
print("Hello, World!")
```

```python
print("Hello, World!") #This is a comment
```

```python
"""  
This is a comment  
written in  
more than just one line  
"""  
print("Hello, World!")
```

---
# Variable

> [!note]
> Python không có lệnh khai báo biến --> Biến được tạo khi gán giá trị cho nó --> Biến có thể thay đổi `type` sau khi được gán. 

```python
x = 5  
y = "John"
```

**Rule for naming Python variable**

- Phải bắt đầu từ 1 chữ cái hoặc `_`.
- Không được bắt đầu bằng số.
- Tên biến chỉ chứa: **A-z, 0-9,** và `_`.
- Tên biến không được là keyword của python.
- Tên biến có `case-sensitive`.

| Kiểu đặt tên    | Ví dụ                      | Áp dụng cho                                                                         |
| --------------- | -------------------------- | ----------------------------------------------------------------------------------- |
| **Camel Case**  | `userName`, `totalPrice`   | Thường dùng trong **ngôn ngữ khác** (JavaScript, Java), **tránh dùng trong Python** |
| **Pascal Case** | `UserName`, `TotalPrice`   | Dùng cho **Class names** trong Python                                               |
| **Snake Case**  | `user_name`, `total_price` | Dùng cho **biến**, **hàm**, **tên file**, **tên module**                            |

**Ghi chú theo PEP8 (chuẩn đặt tên Python):**

| Loại thành phần     | Kiểu đặt tên khuyến nghị |
| ------------------- | ------------------------ |
| **Biến (variable)** | `snake_case`             |
| **Hàm (function)**  | `snake_case`             |
| **Class**           | `PascalCase`             |
| **Hằng số**         | `UPPER_SNAKE_CASE`       |
| **Module/Package**  | `snake_case`             |

**Many Values to Multiple Variables**

```python
x, y, z = "Orange", "Banana", "Cherry"  
```

**One Value to Multiple Variables**

```python
x = y = z = "Orange"  
```

**Unpack a Collection**

- If you have a collection of values in a list, tuple etc. Python allows you to extract the values into variables. This is called **_unpacking_**.

```python
fruits = ["apple","banana","cherry"]  
x, y, z = fruits  
```

**Output variables**

```python
print(x)
print(x, y, z) # Mỗi biến cách nhau 1 khoảng trắng
print(x + y + z) # x,y,z phải cùng kiểu number hoặc cùng kiểu string
```

**Global Variables**

- Được tạo bên ngoài tất cả các hàm, ...
- Nếu tạo 1 biến bên trong 1 hàm mà biến đó có cùng tên với biến global, biến này sẽ có giá trị ở local và chỉ có thể dùng giá trị local đó trong phạm vi bên trong hàm, biến global vẫn giữ nguyên giá trị.

**Global keyword**

- Normally, when you create a variable inside a function, that variable is local, and can only be used inside that function.
- To create a global variable inside a function, you can use the `global` keyword.
- Also, use the `global` keyword if you want to change a global variable inside a function.

```python
y = "awesome"
def myfunc():  
  global x  
  x = "fantastic"  
  global y
  y = "great"
  
myfunc()  
  
print("Python is " + x + "-" + y)
```

---
# Data types

| Data Type      | keyword                            |
| -------------- | ---------------------------------- |
| Text Type      | `str`                              |
| Numeric Types  | `int`, `float`, `complex`          |
| Sequence Types | `list`, `tuple`, `range`           |
| Mapping Type   | `dict`                             |
| Set Types      | `set`, `frozenset`                 |
| Boolean Type   | `bool`                             |
| Binary Types   | `bytes`, `bytearray`, `memoryview` |
| None Type      | `NoneType`                         |

**Getting data type**

```python
x = 5  
print(type(x))
```

**Setting data type**

- In Python, the data type is set when you assign a value to a variable

```python
x = "Hello World"
x = 20
x = ["apple", "banana", "cherry"]
```

**Specific data type**

```python
x = str("Hello World")
x = int(20)
x = float(20.5)
```

---
# Number

There are three numeric types in Python:

- `int`
- `float`
- `complex`

```python
x = 1    # int  
y = 2.8  # float  
z = 1j   # complex
```

**Int**

```python
x = 1  
y = 35656222554887711  
z = -3255522
```

**Float**

```python
x = 1.10  
y = 1.0  
z = -35.59

x = 35e3  
y = 12E4  
z = -87.7e100
```

**Complex (số ảo)**

- Complex numbers are written with a "j" as the imaginary part:

```python
x = 3+5j  
y = 5j  
z = -5j
```

**Type Conversion**

> [!warning]
> You cannot convert complex numbers into another number type.

```python
x = 1    # int  
y = 2.8  # float  
z = 1j   # complex  
  
#convert from int to float:  
a = float(x)  
  
#convert from float to int:  
b = int(y)  
  
#convert from int to complex:  
c = complex(x)
```

---
# Random values

```python
import random  
  
# Tạo số nguyên từ 1 đến 10 (bao gồm cả 1 và 10)
n = random.randint(1, 10)

# Tạo số thực ngẫu nhiên từ 0.0 đến 1.0. Kết quả nằm trong [0.0, 1.0)
f = random.random()  

# Tạo số thực ngẫu nhiên trong một khoảng cụ thể. Ví dụ: từ 1.5 đến 5.5
f = random.uniform(1.5, 5.5) 

# Chọn ngẫu nhiên một phần tử từ danh sách
items = ['apple', 'banana', 'cherry']
choice = random.choice(items)

# Tạo số ngẫu nhiên từ 0 đến 20 với bước nhảy 5: có thể là 0, 5, 10, 15, 20
n = random.randrange(0, 21, 5)

# Tạo nhiều số ngẫu nhiên không trùng (sampling)
numbers = random.sample(range(1, 50), 6)  # 6 số khác nhau từ 1 đến 49
```

```python
import secrets

# Bảo mật hơn: Dùng `secrets` (cho mật khẩu, token, v.v.)
n = secrets.randbelow(100)  # Số nguyên < 100
```

---
# String

**Single or Double Quotes trong kiểu String**

```python
x = "John"  
# is the same as  
x = 'John'
```

**Quotes Inside Quotes**

- You can use quotes inside a string, as long as they don't match the quotes surrounding the string

```python
print("He is called 'Johnny'")  
print('He is called "Johnny"')
print("He is called \"Jonny\"") # Escape Character
```

**Multiline Strings**

- You can assign a multiline string to a variable by using three quotes

```python
a = """Lorem ipsum dolor sit amet,  
consectetur adipiscing elit,  
sed do eiusmod tempor incididunt  
ut labore et dolore magna aliqua."""
```

- Or three single quotes:

```python
a = '''Lorem ipsum dolor sit amet,  
consectetur adipiscing elit,  
sed do eiusmod tempor incididunt  
ut labore et dolore magna aliqua.'''
```

```ad-note
In the result, the line breaks are inserted at the same position as in the code.

Không có sự khác nhau giữa việc dùng `"""` và `'''`, nếu trong chuỗi có dấu `"` thì dùng `'''` và ngược lại.
```

**Strings are Arrays**

```python
a = "Hello, World!"  
print(a[1])
```

**Looping Through a String**

```python
for x in "banana":  
  print(x)
```

**String Length**

```python
a = "Hello, World!"  
print(len(a))
```

**Check String**

- To check if a certain phrase or character is/isn't present in a string, we can use the keyword `in` or `not in`.

```python
txt = "The best things in life are free!"  
print("free" in txt) # True
print("expensive" not in txt) # True

if "free" in txt:  
  print("Yes, 'free' is present.")
```

**Slicing string**

```python
b = "Hello, World!" 
# return a range of characters
print(b[2:5]) # llo

# Slice From the Start
print(b[:5]) # Hello

# Slice To the End
print(b[2:]) # llo, World!

# Use negative indexes to start the slice from the end of the string:
print(b[-5:-2]) # orl
```

**Modify string**

```python
a = "Hello, World!"
# Upper Case
print(a.upper())

# Lower Case
print(a.lower())

# Remove Whitespace
b = " Hello, World! "
print(b.strip()) # returns "Hello, World!"

# Replace String
print(a.replace("H", "J"))

# Split String
print(a.split(",")) # returns ['Hello', ' World!']
```

**String Concatenation**

```python
a = "Hello"  
b = "World"  
c = a + b

c = a + " " + b
```

**String Format**

- Combine strings and numbers by using **_f-strings_** or the `format()` method!

```python
# f-string
age = 36  
txt = f"My name is John, I am {age}"

# `.2f` which means fixed point number with 2 decimals:
price = 59  
txt = f"The price is {price:.2f} dollars" # 59.00

txt = f"The price is {20 * 59} dollars"
```

**Escape Character**

```python
txt = "We are the so-called \"Vikings\" from the north."
```

**String Method**

| Phương thức             | Mô tả / Công dụng                                       | Ví dụ                                             |
| ----------------------- | ------------------------------------------------------- | ------------------------------------------------- |
| `lower()`               | Chuyển thành chữ thường                                 | `'HeLLo'.lower() → 'hello'`                       |
| `upper()`               | Chuyển thành chữ in hoa                                 | `'hello'.upper() → 'HELLO'`                       |
| `capitalize()`          | Viết hoa chữ cái đầu                                    | `'hello world'.capitalize()` → `'Hello world'`    |
| `title()`               | Viết hoa chữ cái đầu mỗi từ                             | `'hello world'.title()` → `'Hello World'`         |
| `strip()`               | Xóa khoảng trắng đầu & cuối chuỗi                       | `' hello '.strip() → 'hello'`                     |
| `lstrip()` / `rstrip()` | Xóa khoảng trắng trái/phải                              | `' hello'.lstrip() → 'hello'`                     |
| `replace(a, b)`         | Thay thế chuỗi con `a` bằng `b`                         | `'hello'.replace('l', 'x') → 'hexxo'`             |
| `split()`               | Tách chuỗi thành danh sách                              | `'a,b,c'.split(',') → ['a', 'b', 'c']`            |
| `join()`                | Nối danh sách thành chuỗi                               | `','.join(['a','b']) → 'a,b'`                     |
| `find(sub)`             | Trả về vị trí đầu tiên của `sub`, -1 nếu không có       | `'hello'.find('l') → 2`                           |
| `index(sub)`            | Giống `find` nhưng lỗi nếu không tìm thấy               | `'hello'.index('l') → 2`                          |
| `startswith(s)`         | Kiểm tra chuỗi bắt đầu bằng `s`                         | `'hello'.startswith('he') → True`                 |
| `endswith(s)`           | Kiểm tra chuỗi kết thúc bằng `s`                        | `'hello'.endswith('lo') → True`                   |
| `isalpha()`             | Chuỗi có phải toàn chữ không                            | `'abc'.isalpha() → True`                          |
| `isdigit()`             | Chuỗi có phải toàn số không                             | `'123'.isdigit() → True`                          |
| `isalnum()`             | Có phải toàn chữ hoặc số không (ko chứa ký tự đặc biệt) | `'abc123'.isalnum() → True`                       |
| `isspace()`             | Có phải toàn là khoảng trắng                            | `' '.isspace() → True`                            |
| `count(sub)`            | Đếm số lần xuất hiện của `sub`                          | `'banana'.count('a') → 3`                         |
| `zfill(width)`          | Thêm số 0 ở đầu để đủ độ dài                            | `'42'.zfill(5) → '00042'`                         |
| `format()` / `f""`      | Định dạng chuỗi hiện đại                                | `'Hello {}'.format('Bob')` hoặc `f"Hello {name}"` |

---
# Boolean

- The `bool()` function allows you to evaluate any value, and give you `True` or `False` in return,

```python
print(bool("Hello"))  
print(bool(15))
```

**Most Values are True**

```python
bool("abc")  
bool(123)  
bool(["apple", "cherry", "banana"])
```

**Some Values are False**

```python
bool(False)  
bool(None)  
bool(0)  
bool("")  
bool(())  
bool([])  
bool({})
```

---
# Operator

**Toán tử số học (Arithmetic Operators)**

|Toán tử|Tên|Ví dụ|Kết quả|
|---|---|---|---|
|`+`|Cộng|`5 + 2`|`7`|
|`-`|Trừ|`5 - 2`|`3`|
|`*`|Nhân|`5 * 2`|`10`|
|`/`|Chia thực|`5 / 2`|`2.5`|
|`//`|Chia lấy nguyên|`5 // 2`|`2`|
|`%`|Chia lấy dư|`5 % 2`|`1`|
|`**`|Lũy thừa|`2 ** 3`|`8`|

**Toán tử so sánh (Comparison Operators)**

| Tên toán tử       | Ví dụ    | Kết quả |
| ----------------- | -------- | ------- |
| Bằng              | `5 == 5` | `True`  |
| Khác              | `5 != 3` | `True`  |
| Lớn hơn           | `5 > 3`  | `True`  |
| Nhỏ hơn           | `5 < 3`  | `False` |
| Lớn hơn hoặc bằng | `5 >= 5` | `True`  |
| Nhỏ hơn hoặc bằng | `5 <= 2` | `False` |

**Toán tử gán (Assignment Operators)**

| Toán tử | Ví dụ     | Tương đương  |
| ------- | --------- | ------------ |
| `=`     | `x = 5`   | Gán giá trị  |
| `+=`    | `x += 3`  | `x = x + 3`  |
| `-=`    | `x -= 3`  | `x = x - 3`  |
| `*=`    | `x *= 3`  | `x = x * 3`  |
| `/=`    | `x /= 3`  | `x = x / 3`  |
| `//=`   | `x //= 3` | `x = x // 3` |
| `%=`    | `x %= 3`  | `x = x % 3`  |
| `**=`   | `x **= 3` | `x = x ** 3` |

**Toán tử logic (Logical Operators)**

| Toán tử | Tên      | Ví dụ            | Kết quả |
| ------- | -------- | ---------------- | ------- |
| `and`   | Và       | `True and False` | `False` |
| `or`    | Hoặc     | `True or False`  | `True`  |
| `not`   | Phủ định | `not True`       | `False` |

**Toán tử thành viên (Membership Operators)**

|Toán tử|Ý nghĩa|Ví dụ|Kết quả|
|---|---|---|---|
|`in`|Có trong|`'a' in 'abc'`|`True`|
|`not in`|Không có trong|`'d' not in 'abc'`|`True`|

**Toán tử danh tính (Identity Operators)**

|Toán tử|Ý nghĩa|Ví dụ|Kết quả|
|---|---|---|---|
|`is`|Cùng đối tượng|`x is y`|`True/False`|
|`is not`|Không cùng đối tượng|`x is not y`|`True/False`|

**Toán tử bit (Bitwise Operators)** _(ít dùng với người mới học)_

|Toán tử|Tên|Ví dụ|Giải thích đơn giản|
|---|---|---|---|
|`&`|AND|`5 & 3`|Bit: 101 & 011 = 001|
|`|`|OR|`5|
|`^`|XOR|`5 ^ 3`|Bit: 101 ^ 011 = 110|
|`~`|NOT|`~5`|Bit đảo ngược|
|`<<`|Shift trái|`5 << 1`|Dịch bit sang trái|
|`>>`|Shift phải|`5 >> 1`|Dịch bit sang phải|

---
# Lists

- Lists are used to store multiple items in a single variable.
- List items are `ordered`, `changeable`, `indexed` and `allow duplicate values`.
- List items can be of any data type.
- A list can contain different data types.

```python
list1 = ["apple", "banana", "cherry", "apple", "cherry"]
list2 = [1, 5, 7, 9, 3]  
list3 = [True, False, False]
list1 = ["abc", 34, True, 40, "male"]
```

**List Length**

```python
thislist = ["apple", "banana", "cherry"]  
print(len(thislist))
```

**The list() Constructor**

```python
thislist = list(("apple", "banana", "cherry")) # note the double round-brackets
```

**Access List Items**

```python
thislist = ["apple", "banana", "cherry"]  
print(thislist[1])   # The first item has index 0.
print(thislist[-1])  # start from the end, `-1` refers to the last item
print(thislist[2:5]) # start at index 2 (included) and end at index 5 (not included).
print(thislist[:4])
print(thislist[2:])
print(thislist[-4:-1])
```

**Check if Item Exists**

```python
thislist = ["apple", "banana", "cherry"]  
if "apple" in thislist:  
  print("Yes, 'apple' is in the fruits list")
```

**Change item value**

```python
thislist = ["apple", "banana", "cherry", "orange", "kiwi", "mango"]
thislist[1] = "blackcurrant"
```

**Change a Range of Item Values**

```python
thislist = ["apple", "banana", "cherry", "hello"]
thislist[1:3] = ["blackcurrant", "watermelon"]
print(thislist) # ["apple", "blackcurrant", "watermelon", "hello"]

thislist[1:2] = ["blackcurrant", "watermelon"] 
print(thislist) # ["apple", "blackcurrant", "watermelon", "cherry", "hello"]

thislist[1:3] = ["watermelon"] 
print(thislist) # ["apple", "watermelon", "hello"]
```

**Insert Items**

```python
thislist = ["apple", "banana", "cherry"]  
thislist.insert(2, "watermelon")
print(thislist) # ['apple', 'banana', 'watermelon', 'cherry']
```

**Append Items**

```python
thislist = ["apple", "banana", "cherry"]  
thislist.append("orange")  
print(thislist) # ['apple', 'banana', 'cherry', 'orange']
```

**Extend List**

```python
thislist = ["apple", "banana", "cherry"]  
tropical = ["mango", "pineapple", "papaya"]  
thislist.extend(tropical)  
print(thislist) # ['apple', 'banana', 'cherry', 'mango', 'pineapple', 'papaya']

thistuple = ("kiwi", "orange")  
thislist.extend(thistuple)
print(thislist) # ['apple', 'banana', 'cherry', 'kiwi', 'orange']
```

- The `extend()` method does not have to append _lists_, you can add any iterable object (tuples, sets, dictionaries etc.).

```python
list1 = ["a", "b", "c"]  
list2 = [1, 2, 3]  
  
list3 = list1 + list2  
print(list3) # ['a', 'b', 'c', 1, 2, 3]
```

**Remove Item**

```python
thislist = ["apple", "banana", "cherry"]  
thislist.remove("banana")  
print(thislist) # ['apple', 'cherry']
```

- If there are more than one item with the specified value, the `remove()` method removes the first occurrence

```python
thislist = ["apple", "banana", "cherry", "banana", "kiwi"]  
thislist.remove("banana")  
print(thislist) # ['apple', 'cherry', 'banana', 'kiwi']
```

- The `pop()` method removes the specified index.
- If you do not specify the index, the `pop()` method removes the last item.
- The `del` keyword also removes the specified index.
- The `del` keyword can also delete the list completely.
- The `clear()` method empties the list.

```python
thislist = ["apple", "banana", "cherry"]  
thislist.pop(1)  
print(thislist) # ['apple', 'cherry']

thislist.pop()  
print(thislist) # ['apple', 'banana']

del thislist[0]  
print(thislist) # ['banana', 'cherry']

del thislist 
print(thislist) # ERROR: name 'thislist' is not defined

thislist.clear()  
print(thislist) # []
```

**Loop Through a List**

```python
thislist = ["apple", "banana", "cherry"]  
for x in thislist:  
  print(x)
```

```python
thislist = ["apple", "banana", "cherry"]  
for i in range(len(thislist)):  
  print(thislist[i])
```

```python
thislist = ["apple", "banana", "cherry"]  
i = 0  
while i < len(thislist):  
  print(thislist[i])  
  i = i + 1
```

```python
thislist = ["apple", "banana", "cherry"]  
[print(x) for x in thislist]
```

**List Comprehension**

- List comprehension offers a shorter syntax when you want to create a new list based on the values of an existing list.
- The return value is a new list, leaving the old list unchanged.
- The **iterable** can be any iterable object, like a **list**, **tuple**, **set** etc.
- The **expression** is the current item in the iteration, but it is also the outcome, which you can manipulate before it ends up like a list item in the new list:

Syntax: 

```python
newlist = [expression for item in iterable if condition == True]
```

🟰 Tương đương với:

```python
new_list = []
for item in iterable:
	if conditinon == True
	    new_list.append(expression)
```

```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]
newlist = [x.upper() for x in fruits]
print(newlist) # ['APPLE', 'BANANA', 'CHERRY', 'KIWI', 'MANGO']
```

**Sort List**

- The `sort()` method is case sensitive

```python
thislist = ["orange", "mango", "kiwi", "pineapple", "banana"]  
# default: Ascending
thislist.sort()  
print(thislist) # ['banana', 'kiwi', 'mango', 'orange', 'pineapple']

# Sort Descending
thislist.sort(reverse = True)  
print(thislist) # ['pineapple', 'orange', 'mango', 'kiwi', 'banana']

# Customize Sort Function
def myfunc(n):  
  return abs(n - 50)  
  
thislist = [100, 50, 65, 82, 23]  
thislist.sort(key = myfunc)  # Sort theo các giá trị hàm trả về, chứ không phải giá trị trong list.
print(thislist) # [50, 65, 23, 82, 100]

# case-insensitive sort
thislist = ["banana", "Orange", "Kiwi", "cherry"]  
thislist.sort(key = str.lower)  
print(thislist) # ['banana', 'cherry', 'Kiwi', 'Orange']
```

**Reverse Order**

```python
thislist = ["banana", "Orange", "Kiwi", "cherry"]  
thislist.reverse()  
print(thislist) # ['cherry', 'Kiwi', 'Orange', 'banana']
```

**Copy a list**

You cannot copy a list simply by typing `list2 = list1`, because: `list2` will only be a reference to `list1`, and changes made in `list1` will automatically also be made in `list2`. There are 4 ways to copy a list:

```python
thislist = ["apple", "banana", "cherry"]  
mylist = thislist.copy()  # (1)
mylist = list(thislist)   # (2)
mylist = thislist[:]      # (3)
```

**List Methods**

| **Phương thức**              | **Chức năng**                                      | **Ví dụ sử dụng**                      |
| ---------------------------- | -------------------------------------------------- | -------------------------------------- |
| `append(x)`                  | Thêm phần tử `x` vào cuối list                     | `lst.append(10)`                       |
| `extend(iterable)`           | Nối list với một iterable khác                     | `lst.extend([4, 5])`                   |
| `insert(i, x)`               | Chèn `x` vào vị trí `i`                            | `lst.insert(1, "a")`                   |
| `remove(x)`                  | Xoá phần tử đầu tiên có giá trị `x`                | `lst.remove("apple")`                  |
| `pop([i])`                   | Xoá và trả về phần tử ở vị trí `i` (mặc định cuối) | `lst.pop()` hoặc `lst.pop(2)`          |
| `clear()`                    | Xoá toàn bộ phần tử trong list                     | `lst.clear()`                          |
| `index(x)`                   | Trả về chỉ số đầu tiên có giá trị `x`              | `lst.index("banana")`                  |
| `count(x)`                   | Đếm số lần xuất hiện của `x`                       | `lst.count("apple")`                   |
| `sort(key=..., reverse=...)` | Sắp xếp list tại chỗ                               | `lst.sort()`, `lst.sort(reverse=True)` |
| `reverse()`                  | Đảo ngược thứ tự các phần tử                       | `lst.reverse()`                        |
| `copy()`                     | Trả về bản sao của list                            | `new_list = lst.copy()`                |

> [!tip]
> - **sort()** thay đổi list gốc, còn **sorted(lst)** trả về list mới.
>     
> - **pop()** sẽ gây lỗi nếu list rỗng.
>     
> - **remove(x)** sẽ lỗi nếu không tìm thấy **x**.

**Negative Indexing**

```python
arr[-1] # the last element
```

---
# Tuples

- Tuples are used to store multiple items in a single variable.
- Tuple items are **ordered**,  **indexed**, **unchangeable**, and **allow duplicate values**.
- To create a tuple with only one item, you have to add a comma after the item, otherwise Python will not recognize it as a tuple.

```python
thistuple = ("apple", "banana", "cherry")  
tuple1 = ("abc", 34, True, 40, "male")

# The tuple() Constructor
thistuple = tuple(("apple", "banana", "cherry"))

# Create Tuple With One Item
thistuple = ("apple",)
```

**Tuple Length**

```python
thistuple = ("apple", "banana", "cherry")  
print(len(thistuple))
```

**Access Tuple**

- Just the same as Lists.

**Update Tuple**

- Vì Tuple là **immutable** - không thay đổi (không thêm, không thay đổi, không xóa giá trị) nên nếu muốn thao tác add/remove/change thì phải chuyển qua **list** rồi làm, làm xong thì trở lại **tuple**.
- Nhưng **tuple** vẫn cho phép nối 2 **tuple** với toán tử `+` và có thể dùng `del` để xóa **tuple** hoàn toàn.

```python
thistuple = ("apple", "banana", "cherry")  
y = list(thistuple)  

y.append("orange")  
y[1] = "kiwi"
y.remove("apple")

thistuple = tuple(y)

y = ("orange",)  
thistuple += y

del thistuple
```

**Unpacking a Tuple**

- `packing` = assigning value to tuple when creating it.
- `unpacking` = extracting the values back into variables.

```python
fruits = ("apple", "banana", "cherry")  
(green, yellow, red) = fruits  
print(green)  # apple
print(yellow) # banana
print(red)    # cherry
```

> [!info]
> The number of variables must match the number of values in the tuple, if not, you must use an asterisk to collect the remaining values as a list.

**Using Asterisk`*`**

```python
fruits = ("apple", "banana", "cherry", "strawberry", "raspberry")  
(green, yellow, *red) = fruits  
print(green)   # apple
print(yellow)  # banana
print(red)     # ['cherry', 'strawberry', 'raspberry']

(green, *tropic, red) = fruits
print(tropic)  # ['mango', 'papaya', 'pineapple']
```

**Loop Through a Tuple**

- Just the same as Lists.

**Join Tuple**

```python
tuple1 = ("a", "b" , "c")  
tuple2 = (1, 2, 3)  
  
tuple3 = tuple1 + tuple2  
print(tuple3) # ('a', 'b', 'c', 1, 2, 3)
```

**Multiply Tuples**

```python
fruits = ("apple", "banana", "cherry")  
mytuple = fruits * 2  
  
print(mytuple) # ('apple', 'banana', 'cherry', 'apple', 'banana', 'cherry')
```

**Tuple Method**

| **Phương thức** | **Chức năng**                                    | **Ví dụ**           |
| --------------- | ------------------------------------------------ | ------------------- |
| `count(x)`      | Đếm số lần xuất hiện của phần tử `x` trong tuple | `t.count(3)`        |
| `index(x)`      | Trả về chỉ số (index) đầu tiên của phần tử `x`   | `t.index("banana")` |

---
# Set

- Sets are used to store multiple items in a single variable.
- Set items are `unordered`, `unindexed` and do `not allow duplicate values`.
- Set _items_ are `unchangeable`, but you can remove items and add new items.
- Set **không có chỉ mục**, nên bạn **không thể truy cập như `s[0]`**.
- In **Set**: `True` vs `1`, `False` vs `0` are considered the same value, and are treated as duplicates.

```python
thisset = {"apple", "banana", "cherry"}  
thisset = {"abc", 34, True, 40, "male"}
thisset = set(("apple", "banana", "cherry"))
print(thisset)
```

**Set Length**

```python
thisset = {"apple", "banana", "cherry"}  
print(len(thisset))
```

**Access Item**

```python
thisset = {"apple", "banana", "cherry"}  
  
for x in thisset:  
  print(x)
```

```python
thisset = {"apple", "banana", "cherry"}  
  
print("banana" in thisset)
print("banana" not in thisset)
```

**Add Item**

```python
thisset = {"apple", "banana", "cherry"}  
thisset.add("orange")  
print(thisset) # {'cherry', 'orange', 'apple', 'banana'}
```

- To add items from another set into the current set, use the `update()` method.
- The object in the `update()` method does not have to be a set, it can be any iterable object (tuples, lists, dictionaries etc.).

```python
thisset = {"apple", "banana", "cherry"} 

tropical = {"pineapple", "mango", "papaya"}  
thisset.update(tropical)  
print(thisset) # {'apple', 'mango', 'cherry', 'pineapple', 'banana', 'papaya'}

mylist = ["kiwi", "orange"]
thisset.update(mylist)
print(thisset) # {'banana', 'cherry', 'apple', 'orange', 'kiwi'}
```

**Remove Item**

- To remove an item in a set, use the `remove()`, or the `discard()` method.
- You can also use the `pop()` method to remove an item, but this method will remove a Random item, so you cannot be sure what item that gets removed.
- The `clear()` method empties the set.
- The `del` keyword will delete the set completely.

```ad-caution
If the item to remove does not exist, **remove()** will raise an error.
If the item to remove does not exist, **discard()** will **NOT** raise an error.
```

```python
thisset = {"apple", "banana", "cherry"}  
thisset.remove("banana")  
thisset.discard("banana")
thisset.clear()
del thisset
print(thisset)
```

**Loop Sets**

```python
thisset = {"apple", "banana", "cherry"}  
  
for x in thisset:  
  print(x)
```

**Join Set**

- The `union()` method returns a new set with all items from both sets.
- You can use the `|` operator instead of the `union()` method, and you will get the same result.

```python
set1 = {"a", "b", "c"}  
set2 = {1, 2, 3}  
  
set3 = set1.union(set2)  
set3 = set1 | set2
print(set3) # {'b', 2, 1, 3, 'c', 'a'} - Unordered
```

- Join Multiple Sets

```python
set1 = {"a", "b", "c"}  
set2 = {1, 2, 3}  
set3 = {"John", "Elena"}  
set4 = {"apple", "bananas", "cherry"}  
  
myset = set1.union(set2, set3, set4)  
myset = set1 | set2 | set3 |set4
print(myset)
```

- Join a Set and a Tuple

```python
x = {"a", "b", "c"}  
y = (1, 2, 3)  
  
z = x.union(y)  
print(z)
```

**Update()**

- The `update()` method inserts all items from one set into another.
- The `update()` changes the original set, and does not return a new set.

```python
set1 = {"a", "b" , "c"}  
set2 = {1, 2, 3}  
  
set1.update(set2)  
print(set1)
```

**Intersection**

- The `intersection()` method will return a new set, that only contains the items that are present in both sets.
- You can use the `&` operator instead of the `intersection()` method.

> [!note]
> The `&` operator only allows you to join sets with sets, and not with other data types like you can with the **intersection()** method.

```python
set1 = {"apple", "banana", "cherry"}  
set2 = {"google", "microsoft", "apple"}  
  
set3 = set1.intersection(set2)  
set3 = set1 & set2
print(set3) # {'apple'}
```

```python
set1 = {"apple", "banana", "cherry"}  
set2 = {"google", "microsoft", "apple"}  
  
set1.intersection_update(set2)  
  
print(set1) # {'apple'}
```

**Difference**

- The `difference()` method will return a new set that will contain only the items from the first set that are not present in the other set.
- You can use the `-` operator instead of the `difference()` method.

> [!info]
> The `-` operator only allows you to join sets with sets, and not with other data types like you can with the **difference()** method.

```python
set1 = {"apple", "banana", "cherry"}  
set2 = {"google", "microsoft", "apple"}  
  
set3 = set1.difference(set2)  
set3 = set1 - set2
print(set3) # {'banana', 'cherry'}
```

```python
set1 = {"apple", "banana", "cherry"}  
set2 = {"google", "microsoft", "apple"}  
  
set1.difference_update(set2)  
print(set1) # {'banana', 'cherry'}
```

**Symmetric Differences**

- The `symmetric_difference()` method will keep only the elements that are NOT present in both sets.
- You can use the `^` operator instead of the `symmetric_difference()` method.

```ad-attention
The `^` operator only allows you to join sets with sets, and not with other data types like you can with the `symmetric_difference()` method.
```

```python
set1 = {"apple", "banana", "cherry"}  
set2 = {"google", "microsoft", "apple"}  
  
set3 = set1.symmetric_difference(set2)  
set3 = set1 ^ set2
print(set3) # {'google', 'banana', 'microsoft', 'cherry'}
```

```python
set1 = {"apple", "banana", "cherry"}  
set2 = {"google", "microsoft", "apple"}  
  
set1.symmetric_difference_update(set2)  
print(set1) # {'google', 'banana', 'microsoft', 'cherry'}
```

**Set Method**

| **Phương thức**           | **Chức năng**                                                | **Ví dụ**                   |
| ------------------------- | ------------------------------------------------------------ | --------------------------- |
| `add(x)`                  | Thêm phần tử `x` vào set                                     | `s.add(5)`                  |
| `update(*iterables)`      | Thêm nhiều phần tử từ iterable(s) khác                       | `s.update([4, 5], (6, 7))`  |
| `remove(x)`               | Xóa phần tử `x`; lỗi nếu không có                            | `s.remove(3)`               |
| `discard(x)`              | Xóa phần tử `x`; không lỗi nếu không có                      | `s.discard(99)`             |
| `pop()`                   | Xóa và trả về phần tử bất kỳ (random); lỗi nếu set rỗng      | `s.pop()`                   |
| `clear()`                 | Xóa toàn bộ phần tử trong set                                | `s.clear()`                 |
| `copy()`                  | Tạo bản sao của set                                          | `new_set = s.copy()`        |
| `union(*sets)`            | Trả về set mới là hợp nhất của các set                       | `a.union(b, c)`             |
| `intersection(*sets)`     | Trả về phần giao giữa các set                                | `a.intersection(b)`         |
| `difference(*sets)`       | Trả về phần tử chỉ có ở `a`, không có ở các set khác         | `a.difference(b, c)`        |
| `symmetric_difference(t)` | Trả về phần tử **khác nhau** giữa hai sets (`A ∪ B - A ∩ B`) | `a.symmetric_difference(b)` |
| `issubset(t)`             | Trả về `True` nếu set là tập con của `t`                     | `a.issubset(b)`             |
| `issuperset(t)`           | Trả về `True` nếu set là tập cha của `t`                     | `a.issuperset(b)`           |
| `isdisjoint(t)`           | Trả về `True` nếu 2 set không có phần tử chung               | `a.isdisjoint(b)`           |

```ad-note
- `update()` tương đương với `union()` nhưng **thay đổi tại chỗ**, không tạo set mới.
- `discard()` an toàn hơn `remove()` vì **không lỗi nếu phần tử không tồn tại**.
- `pop()` xóa phần tử **ngẫu nhiên**, không theo thứ tự cụ thể vì set là **unordered**.
```

**Set Comprehension** (tự động loại bỏ các phần tử trùng lặp và không có thứ tự).

```python
{biểu_thức for phần_tử in iterable if điều_kiện}
```

```python
# Ví dụ: Lấy độ dài các từ khác nhau trong một câu.
words = ["python", "code", "ngắn", "gọn", "code"]
lengths = {len(w) for w in words}
# Kết quả: {3, 4, 6} (loại bỏ độ dài trùng lặp)
```

---
# Dictionary

- Dictionaries are used to store data values in `key:value` pairs.
- A dictionary is a collection which is `ordered`, `changeable` and `do not allow duplicates key`.

Lưu ý: As of Python version 3.7, dictionaries are _ordered_. In Python 3.6 and earlier, dictionaries are _unordered_.

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  
print(thisdict)

# The dict() Constructor
thisdict = dict(name = "John", age = 36, country = "Norway")  
print(thisdict)
```

**Dictionary Length**

```python
print(len(thisdict))
```

**Access Item**

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  
x = thisdict["model"] # Mustang
```

- `get()` method

```python
x = thisdict.get("model") # Mustang
```

- The `keys()` method will return a list of all the keys in the dictionary.

```python
x = thisdict.keys() # dict_keys(['brand', 'model', 'year'])
```

- The `values()` method will return a list of all the values in the dictionary.

```python
x = thisdict.values() # dict_values(['Ford', 'Mustang', 1964])
```

- The `items()` method will return each item in a dictionary, as tuples in a list.

```python
x = thisdict.items() # dict_items([('brand', 'Ford'), ('model', 'Mustang'), ('year', 1964)])
```

**Check if Key Exists**

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  
if "model" in thisdict:  
  print("Yes, 'model' is one of the keys in the thisdict dictionary")
```

**Change Value**

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  

thisdict["year"] = 2018
thisdict.update({"year": 2020})
```

**Add Item**

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  

thisdict["color"] = "red"
thisdict.update({"color": "red"})
```

**Remove Item**

- The `pop()` method removes the item with the specified key name.
- The `popitem()` method removes the last inserted item (in versions before 3.7, a random item is removed instead).
- The `del` keyword removes the item with the specified key name and also delete the dictionary completely.
- The `clear()` method empties the dictionary.

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  
thisdict.pop("model")  
print(thisdict) # {'brand': 'Ford', 'year': 1964}

thisdict.popitem()  
print(thisdict) # {'brand': 'Ford', 'model': 'Mustang'}

del thisdict["model"]  
print(thisdict) # {'brand': 'Ford', 'year': 1964}

del thisdict  
print(thisdict) #this will cause an error because "thisdict" no longer exists.

thisdict.clear()  
print(thisdict) {}
```

**Loop Through a Dictionary**

- Loop through a dictionary by using a `for` loop.
- When looping through a dictionary, the return value are the keys of the dictionary, but there are methods to return the values as well.

```python
thisdict =	{
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
for x in thisdict:
  print(x) # brand, model, year
  print(thisdict[x]) # Ford, Mustang, 1964

for x in thisdict.keys():  
  print(x) # brand, model, year

for x in thisdict.values():  
  print(x) # Ford, Mustang, 1964

for x, y in thisdict.items():  
  print(x, y) # brand Ford, model Mustang, year 1964
```

**Copy a Dictionary**

- You cannot copy a dictionary simply by typing `dict2 = dict1`, because: `dict2` will only be a _reference_ to `dict1`, and changes made in `dict1` will automatically also be made in `dict2`.
- There are ways to make a copy, one way is to use the built-in Dictionary method `copy()`.

```python
thisdict = {  
  "brand": "Ford",  
  "model": "Mustang",  
  "year": 1964  
}  
mydict = thisdict.copy()  
print(mydict) # {'brand': 'Ford', 'model': 'Mustang', 'year': 1964}

mydict = dict(thisdict)  
print(mydict) # {'brand': 'Ford', 'model': 'Mustang', 'year': 1964}
```

**Nested Dictionaries**

```python
myfamily = {
  "child1" : {
    "name" : "Emil",
    "year" : 2004
  },
  "child2" : {
    "name" : "Tobias",
    "year" : 2007
  },
  "child3" : {
    "name" : "Linus",
    "year" : 2011
  }
}
```

```python
child1 = {  
  "name" : "Emil",  
  "year" : 2004  
}  
child2 = {  
  "name" : "Tobias",  
  "year" : 2007  
}  
child3 = {  
  "name" : "Linus",  
  "year" : 2011  
}  
  
myfamily = {  
  "child1" : child1,  
  "child2" : child2,  
  "child3" : child3  
}
```

**Access Items in Nested Dictionaries**

```python
print(myfamily["child2"]["name"]) # Tobias
```

**Loop Through Nested Dictionaries**

```python
for x, obj in myfamily.items():
    print(x)
    
    for y in obj:
        print(y + ':', obj[y])
```

**Dictionary Method**

| **Phương thức**            | **Chức năng**                                                                      | **Ví dụ**                        |
| -------------------------- | ---------------------------------------------------------------------------------- | -------------------------------- |
| `get(key, default)`        | Trả về giá trị của `key`, nếu không có thì trả về `default` (nếu có)               | `d.get("name", "Unknown")`       |
| `keys()`                   | Trả về tất cả các **key** trong dictionary                                         | `d.keys()`                       |
| `values()`                 | Trả về tất cả các **giá trị** trong dictionary                                     | `d.values()`                     |
| `items()`                  | Trả về list các cặp `(key, value)`                                                 | `d.items()`                      |
| `update(other_dict)`       | Cập nhật dictionary hiện tại bằng các cặp từ `other_dict`                          | `d.update({"age": 30})`          |
| `pop(key, default)`        | Xóa `key` và trả về giá trị; nếu không có key thì trả về `default` (nếu có)        | `d.pop("name", "N/A")`           |
| `popitem()`                | Xóa và trả về cặp `(key, value)` cuối cùng (Python 3.7+ duy trì thứ tự)            | `d.popitem()`                    |
| `setdefault(key, default)` | Trả về giá trị `key`; nếu không tồn tại thì thêm `key=default` và trả về `default` | `d.setdefault("gender", "male")` |
| `copy()`                   | Trả về bản sao (shallow copy) của dictionary                                       | `new_dict = d.copy()`            |
| `clear()`                  | Xóa toàn bộ phần tử trong dictionary                                               | `d.clear()`                      |
| `fromkeys(keys, value)`    | Tạo dictionary mới với các key cho trước và giá trị mặc định                       | `dict.fromkeys(["a", "b"], 0)`   |

```ad-info
- `get()` an toàn hơn `d[key]` vì không gây lỗi nếu key không tồn tại.
- `setdefault()` rất hữu ích khi muốn gán mặc định nếu key chưa tồn tại.
- `popitem()` chỉ xóa **1 cặp** mỗi lần, từ cuối lên (duy trì thứ tự từ Python 3.7+).
```

**Dictionary Comprehension**

```python
{key_expr: value_expr for item in iterable if condition}
```

```python
# Ví dụ: Tạo dictionary lưu bình phương của các số lẻ từ 1 đến 5.
odd_squares = {x: x**2 for x in range(1, 6) if x % 2 != 0}
# Kết quả: {1: 1, 3: 9, 5: 25}
```

---
# Summary of List, Set, Dictionary, Tuples

| Function                 | Mô tả                                                                                 | Ví dụ                                                          |
| ------------------------ | ------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `len()`                  | Trả về độ dài (số phần tử) của iterable.                                              | `len([1, 2, 3]) → 3`                                           |
| `sum()`                  | Tính tổng các phần tử số trong iterable.                                              | `sum([1, 2, 3]) → 6`                                           |
| `min()`, `max()`         | Trả về phần tử nhỏ nhất / lớn nhất.                                                   | `min([3, 7, 1]) → 1``max([3, 7, 1]) → 7`                       |
| `sorted()`               | Trả về **list mới** đã được sắp xếp (không thay đổi list gốc).                        | `sorted([3, 1, 2]) → [1, 2, 3]`                                |
| `reversed()`             | Trả về một **iterator** đảo ngược các phần tử.                                        | `list(reversed([1, 2, 3])) → [3, 2, 1]`                        |
| `enumerate()`            | Trả về iterator có dạng `(index, value)`. Dùng để duyệt vừa có chỉ số vừa có giá trị. | `for i, v in enumerate(['a', 'b']): print(i, v)`⟶ `0 a`, `1 b` |
| `zip()`                  | Gộp nhiều iterable thành từng nhóm phần tử tương ứng.                                 | `zip([1, 2], ['a', 'b']) → [(1, 'a'), (2, 'b')]`               |
| `map(func, iterable)`    | Áp dụng một hàm `func` lên từng phần tử. Trả về iterator.                             | `list(map(lambda x: x*2, [1, 2, 3])) → [2, 4, 6]`              |
| `filter(func, iterable)` | Lọc phần tử theo điều kiện trong hàm `func`. Trả về iterator.                         | `list(filter(lambda x: x > 2, [1, 2, 3, 4])) → [3, 4]`         |
| `any()`                  | Trả về `True` nếu **ít nhất một phần tử** là `True`.                                  | `any([0, False, 5]) → True`                                    |
| `all()`                  | Trả về `True` nếu **tất cả phần tử** là `True`.                                       | `all([1, True, 3]) → True`, `all([1, 0]) → False`              |


| Thuộc tính               | **List**                             | **Tuple**                               | **Set**                                 | **Dictionary**               |
| ------------------------ | ------------------------------------ | --------------------------------------- | --------------------------------------- | ---------------------------- |
| **Ký hiệu**              | `[ ]`                                | `( )`                                   | `{ }` hoặc `set()`                      | `{key: value}`               |
| **Có thứ tự (ordered)**  | ✅ Có                                 | ✅ Có                                    | ❌ Không                                 | ✅ Có (Python 3.7+)           |
| **Thay đổi được**        | ✅ Có (mutable)                       | ❌ Không (immutable)                     | ✅ Có (nhưng ko change)                  | ✅ Có                         |
| **Cho phép trùng lặp**   | ✅ Có                                 | ✅ Có                                    | ❌ Không                                 | Key ❌, Value ✅               |
| **Truy cập bằng chỉ số** | ✅ Có (`list[0]`)                     | ✅ Có (`tuple[1]`)                       | ❌ Không có chỉ số                       | ✅ Bằng key (`dict["name"]`)  |
| **Ứng dụng**             | Lưu danh sách, thay đổi thường xuyên | Dữ liệu cố định, không thay đổi an toàn | Kiểm tra hoặc loại bỏ giá trị trùng lặp | Lưu thông tin dạng key-value |
| **Tốc độ**               | Chậm hơn `tuple` chút                | Nhanh hơn `list`                        | Nhanh khi tìm kiếm                      | Nhanh khi truy cập theo key  |
| **Có thể lồng nhau**     | ✅ Có                                 | ✅ Có                                    | ✅ Có (nếu set bất biến)                 | ✅ Có (key phải bất biến)     |

---
# If...Else

Python relies on indentation (whitespace at the beginning of a line) to define scope in the code. Other programming languages often use curly-brackets for this purpose.

- Equals: a == b
- Not Equals: a != b
- Less than: a < b
- Less than or equal to: a <= b
- Greater than: a > b
- Greater than or equal to: a >= b

```python
a = 200  
b = 33  
if b > a:  
  print("b is greater than a")  
elif a == b:  
  print("a and b are equal")  
else:  
  print("a is greater than b")
```

```python
a = 200  
b = 33  
c = 500  
# and
if a > b and c > a:  
  print("Both conditions are True")

# or
if a > b or a > c:  
  print("At least one of the conditions is True")

# not
if not a > b:  
  print("a is NOT greater than b")
```

**Short hand if...else** - **Ternary Operators** - **Conditional Expressions**.

```python
if a > b: print("a is greater than b")

print("A") if a > b else print("B")

print("A") if a > b else print("=") if a == b else print("B")
```

**Nested If**

```python
x = 41  
  
if x > 10:  
  print("Above ten,")  
  if x > 20:  
    print("and also above 20!")  
  else:  
    print("but not above 20.")
```

**pass statement**: `if` statements cannot be empty, but if you for some reason have an `if` statement with no content, put in the `pass` statement to avoid getting an error.

```python
if b > a:  
  pass
```

---
# Match statement

Instead of writing **many** `if..else` statements, you can use the `match` statement.

```python
day = 4  
match day:  
  case 1:  
    print("Monday")  
  case 2:  
    print("Tuesday")  
  case 3:  
    print("Wednesday")  
  case 4:  
    print("Thursday")  
  case 5:  
    print("Friday")  
  case 6:  
    print("Saturday")  
  case 7:  
    print("Sunday")
  case _:  # Default Value
    print("Looking forward to the Weekend")
```

Use the pipe character `|` as an or operator in the case evaluation to check for **more than one value** match in one case:

```python
day = 4  
match day:  
  case 1 | 2 | 3 | 4 | 5:  
    print("Today is a weekday")  
  case 6 | 7:  
    print("I love weekends!")
```

```python
month = 5  
day = 4  
match day:  
  case 1 | 2 | 3 | 4 | 5 if month == 4:  
    print("A weekday in April")  
  case 1 | 2 | 3 | 4 | 5 if month == 5:  
    print("A weekday in May")  
  case _:  
    print("No match")
```

---
# While Loops

With the `while loop` we can execute a set of statements as long as a condition is true.

```python
i = 1  
while i < 6:  
  print(i)  
  if i == 3:  
    break  # break statement
  if i == 4:  
    continue # continue statement
  i += 1
```

**Else Statement:** With the else statement we can run a block of code once when the condition no longer is true.
- **Note:** The `else` block will NOT be executed if the loop is stopped by a `break` statement.

```python
i = 1  
while i < 6:  
  print(i)  
  i += 1  
else:  
  print("i is no longer less than 6")
```

---
# For Loops

A `for loop` is used for iterating over a sequence (that is either a list, a tuple, a dictionary, a set, or a string).

```python
fruits = ["apple", "banana", "cherry"]  
for x in fruits:  
  print(x)
  if x == "banana":  
    break # break statement
  if x == "banana":  
    continue # continue statement

for x in "banana":  
  print(x)
```

**range() Function** To loop through a set of code a specified number of times.

```python
for x in range(6):  
  print(x) # 0 1 2 3 4 5

for x in range(2, 6):  
  print(x) # 2 3 4 5

for x in range(2, 9, 3):  
  print(x) # 2 5 8
```

The `else` keyword in a `for` loop specifies a block of code to be executed when the loop is finished.
- **Note:** The `else` block will NOT be executed if the loop is stopped by a `break` statement.

```python
for x in range(6):  
  print(x)  
else:  
  print("Finally finished!")

for x in range(6):  
  if x == 3: break  
  print(x)  
else:  
  print("Finally finished!")
```

**Nested loop**

```python
adj = ["red", "big", "tasty"]  
fruits = ["apple", "banana", "cherry"]  
  
for x in adj:  
  for y in fruits:  
    print(x, y)
```

**pass statement**: `for` loops cannot be empty, but if you for some reason have a `for` loop with no content, put in the `pass` statement to avoid getting an error.

```python
for x in [0, 1, 2]:  
  pass
```

---
# Function

- In Python a function is defined using the `def` keyword.
- You can send any data types of argument to a function (string, number, list, dictionary etc.), and it will be treated as the same data type inside the function.

```python
def my_function():  
  print("Hello from a function")  
  
my_function()
```

```python
def my_function(x):  
  return 5 * x  

print(my_function(3))
```

```python
def my_function(fname):  
  print(fname + " Refsnes")  
  
my_function("Emil")  
my_function("Tobias")  
my_function("Linus")
```

```python
def my_function(food):  
  for x in food:  
    print(x)  
  
fruits = ["apple", "banana", "cherry"]  
  
my_function(fruits)
```

`function` definitions cannot be empty, but if you for some reason have a `function` definition with no content, put in the `pass` statement to avoid getting an error.

```python
def myfunction():  
  pass
```

**Arbitrary Arguments - `*args`**

- If you do not know how many arguments that will be passed into your function, add a `*` before the parameter name in the function definition.
- This way the function will receive a **tuple of arguments**, and can access the items accordingly:

```python
def my_function(*kids):  
  print("The youngest child is " + kids[2])  
  
my_function("Emil", "Tobias", "Linus")
```

**Keyword Arguments**

```python
def my_function(child3, child2, child1):  
  print("The youngest child is " + child3)  
  
my_function(child1 = "Emil", child2 = "Tobias", child3 = "Linus")
```

**Arbitrary Keyword Arguments - `**kwargs`**

```python
def my_function(**kid):  
  print("His last name is " + kid["lname"])  
  
my_function(fname = "Tobias", lname = "Refsnes")
```

**Default Parameter Value**

```python
def my_function(**country = "Norway"**):  
  print("I am from " + country)  
  
my_function("Sweden")  
my_function("India")  
my_function()  
my_function("Brazil")
```

**Positional-Only and Keyword-Only**

- Nếu chỉ muốn sử dụng **positional argument** (cách thường dùng) mà không dùng **keyword argument** --> thêm `, /` sau các argument.

```python
def my_function(x, /):  
  print(x)  
  
my_function(3)
my_function(x = 3) # ERROR
```

- Nếu chỉ muốn sử dụng **keyword argument** mà không dùng **positional argument** --> thêm `*, ` trước các argument.

```python
def my_function(*, x):  
  print(x)  
  
my_function(x = 3)
my_function(3) # ERROR
```

**Recursion**

```python
def tri_recursion(k):  
  if(k > 0):  
    result = k + tri_recursion(k - 1)  
    print(result)  
  else:  
    result = 0  
  return result  
  
print("Recursion Example Results:")  
tri_recursion(6)
```

---
# Lambda

`lambda` là một **biểu thức** để tạo **hàm ẩn danh** (anonymous function), tức là hàm **không cần đặt tên**.

- **Cú pháp**

```python
lambda arguments: expression
```

```python
# Hàm lambda cộng 2 số
add = lambda x, y: x + y
print(add(3, 5))  # Output: 8
```

```python
nums = [1, 2, 3, 4]
squares = list(map(lambda x: x**2, nums))
print(squares)  # [1, 4, 9, 16]
```

```python
nums = [1, 2, 3, 4, 5]
evens = list(filter(lambda x: x % 2 == 0, nums))
print(evens)  # [2, 4]
```

- Dùng trong `sorted()`:

```python
students = [('John', 80), ('Jane', 90), ('Dave', 75)]
# Sắp xếp theo điểm số tăng dần
sorted_students = sorted(students, key=lambda x: x[1])
print(sorted_students)
```

The power of lambda is better shown when you use them as an anonymous function inside another function.

```python
def myfunc(n):  
  return lambda a : a * n  
  
mydoubler = myfunc(2)  
  
print(mydoubler(11))
```

> [!warning]
> - `lambda` **không thay thế** hoàn toàn `def`, chỉ nên dùng cho các hàm ngắn gọn.
>     
> - Lambda chỉ cho phép **1 biểu thức**, không cho nhiều dòng như `def`.

---
# OOP Python

## Class/Object

**`__init__()` function**

- Trong Python, `__init__()` là **hàm khởi tạo (constructor)** của một lớp (class). Khi bạn tạo một đối tượng (object) từ một lớp, Python sẽ tự động gọi hàm `__init__()` để **khởi tạo các thuộc tính (attributes)** ban đầu cho đối tượng đó.
- `__init__()` **không trả về giá trị**, **không dùng `return` như trong hàm thông thường**

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
	def myfunc(self):  
		print("Hello my name is " + self.name)

# Khởi tạo đối tượng
p1 = Person("Alice", 25)

print(p1.name)  # Alice
print(p1.age)   # 25
p1.myfunc()     # Hello my name is John
```

- Tham số đầu tiên luôn là `self` – đại diện cho **chính đối tượng được tạo ra**.

**`__str__()` Function**

- Trong Python, `__str__()` là một **hàm đặc biệt** (magic method) dùng để **xác định chuỗi mô tả (string representation)** của một đối tượng khi bạn:
	- In đối tượng bằng `print()`
	    
	- Dùng `str()` với đối tượng

```python
class Nguoi:
    def __init__(self, ten, tuoi):
        self.ten = ten
        self.tuoi = tuoi

    def __str__(self):
        return f"{self.ten}, {self.tuoi} tuổi"

nguoi1 = Nguoi("An", 20)
print(nguoi1)           # Output: An, 20 tuổi
print(str(nguoi1))      # Output: An, 20 tuổi
```

**`self` parameter**

- The `self` parameter is a reference to the current instance of the class, and is used to access variables that belong to the class.

- It does not have to be named `self`, you can call it whatever you like, but it has to be the first parameter of any function in the class:

```python
class Person:  
  def __init__(mysillyobject, name, age):  
    mysillyobject.name = name  
    mysillyobject.age = age  
  
  def myfunc(abc):  
    print("Hello my name is " + abc.name)  
  
p1 = Person("John", 36)  
p1.myfunc() # Hello my name is John
```

```python
# Modify Object Properties
p1.age = 40

# Delete Object Properties
del p1.age

# Delete Objects
del p1
```

`class` definitions cannot be empty, but if you for some reason have a `class` definition with no content, put in the `pass` statement to avoid getting an error.

```python
class Person:  
  pass
```

---
## Inheritance

```python
class DongVat:
    def __init__(self, ten):
        self.ten = ten

    def keu(self):
        print("Động vật phát ra âm thanh")

class Cho(DongVat):
    def keu(self):
        print(f"{self.ten} sủa: Gâu gâu!")

cho1 = Cho("Bim")
cho1.keu()       # Output: Bim sủa: Gâu gâu!
```

**Add the init() Function:**

- When you add the `__init__()` function, the child class will no longer inherit the parent's `__init__()` function (**overrides**).

```python
class Student(Person):  
  def __init__(self, fname, lname):  
    #add properties etc.
```

- To keep the inheritance of the parent's `__init__()` function, add a call to the parent's `__init__()` function:

```python
class Person:
  def __init__(self, fname, lname):
    self.firstname = fname 
    self.lastname = lname  

  def printname(self):
    print(self.firstname, self.lastname) 

class Student(Person):   
  def __init__(self, fname, lname, year):
    super().__init__(fname, lname)
    self.graduationyear = year # Add Properties

  def welcome(self):           # Add Methods
    print("Welcome", self.firstname, self.lastname, "to the class of", self.graduationyear)

x = Student("Mike", "Olsen")
x.printname() # Mike Olsen
x.welcome()   # Welcome Mike Olsen to the class of 2024
```

**super() Function**

- Không cần sử dụng tên các thành phần của lớp cha, nó sẽ tự động kế thừa **property** và **method**

```python
class Person:
  def __init__(self, fname, lname):
    self.firstname = fname
    self.lastname = lname

  def printname(self):
    print(self.firstname, self.lastname)

class Student(Person):
  def __init__(self, fname, lname):
    super().__init__(fname, lname) # gọi constructor lớp cha

x = Student("Mike", "Olsen")
x.printname() # Mike Olsen
```

**Kế thừa đa cấp (Multilevel Inheritance)**

```python
class DongVat:
    pass

class Chim(DongVat):
    pass

class DaiBang(Chim):
    pass
```

**Kế thừa đa lớp (Multiple Inheritance)**

```python
class BayDuoc:
    def bay(self):
        print("Bay trên trời")

class BoiDuoc:
    def boi(self):
        print("Bơi dưới nước")

class Vit(BayDuoc, BoiDuoc):
    pass

vit1 = Vit()
vit1.bay()   # Bay trên trời
vit1.boi()   # Bơi dưới nước
```

---
##  Polymorphism

- **Polymorphism** (đa hình) là khả năng dùng cùng một tên hàm/phương thức nhưng hoạt động khác nhau tùy vào đối tượng.

```python
class Cho:
    def keu(self):
        print("Gâu gâu!")

class Meo:
    def keu(self):
        print("Meo meo!")

# Đa hình ở đây: cùng gọi .keu(), nhưng kết quả khác nhau
def lam_con_vat_keu(con_vat):
    con_vat.keu()

lam_con_vat_keu(Cho())   # Gâu gâu!
lam_con_vat_keu(Meo())   # Meo meo!
```

**Polymorphism qua vòng lặp nhiều đối tượng**

```python
class Chim:
    def bay(self):
        print("Chim bay bằng cánh")

class MayBay:
    def bay(self):
        print("Máy bay bay bằng động cơ")

class SieuNhan:
    def bay(self):
        print("Siêu nhân bay bằng siêu năng lực")

danh_sach = [Chim(), MayBay(), SieuNhan()]

for vat in danh_sach:
    vat.bay()
```

**Polymorphism qua kế thừa (method overriding)**

```python
class DongVat:
    def keu(self):
        print("Động vật phát ra âm thanh")

class Heo(DongVat):
    def keu(self):
        print("Ụt ịt")

class Ga(DongVat):
    def keu(self):
        print("Cục tác")

for dv in [DongVat(), Heo(), Ga()]:
    dv.keu()
```

---
# Iterators

Trong Python, **iterator** (bộ lặp) là một đối tượng cho phép bạn **duyệt qua từng phần tử** trong một tập hợp (ví dụ: list, tuple, string, v.v.) — **một phần tử tại một thời điểm**.

| Thuật ngữ    | Ý nghĩa                                                                           |
| ------------ | --------------------------------------------------------------------------------- |
| **Iterable** | Đối tượng có thể lặp (list, tuple, string...) – có `__iter__()`                   |
| **Iterator** | Đối tượng có thể lấy từng phần tử bằng `next()` – có `__iter__()` và `__next__()` |

Một iterator là:

- **Đối tượng có phương thức `__iter__()`** để trả về chính nó.
    
- Và có **phương thức `__next__()`** để trả về phần tử tiếp theo, cho đến khi hết phần tử (khi đó sẽ `raise StopIteration`).

```python
danh_sach = [1, 2, 3]
it = iter(danh_sach)       # tạo iterator từ list

print(next(it))  # 1
print(next(it))  # 2
print(next(it))  # 3
# print(next(it))  # StopIteration
```

- `iter()` biến một iterable (list, tuple, string,...) thành iterator.
    
- `next()` lấy phần tử tiếp theo từ iterator.
	
- **`StopIteration`** là một **exception (ngoại lệ)** đặc biệt được dùng để **báo hiệu rằng một iterator đã hết phần tử** để duyệt.

The `for` loop actually creates an iterator object and executes the `next()` method for each loop.

```python
mytuple = ("apple", "banana", "cherry")  
  
for x in mytuple:  
  print(x)
```

**Custom iterator:**

```python
class MyNumbers:
  def __iter__(self):
    self.a = 1
    return self

  def __next__(self):
    if self.a <= 5:
      x = self.a
      self.a += 1
      return x
    else:
      raise StopIteration

myclass = MyNumbers()
myiter = iter(myclass)

print(next(myiter)) # 1
print(next(myiter)) # 2
print(next(myiter)) # 3

for x in myiter:
  print(x) # 1 2 3 4 5
```

---
# Modules

**Module** là một **file chứa mã nguồn Python (.py)** mà bạn có thể **tái sử dụng** bằng cách import vào chương trình khác.

| Loại                    | Mô tả                                                      |
| ----------------------- | ---------------------------------------------------------- |
| **Built-in module**     | Có sẵn trong Python (vd: `math`, `os`, `random`, ...)      |
| **External module**     | Cài thêm qua `pip` (vd: `requests`, `numpy`, `flask`, ...) |
| **User-defined module** | Do bạn tự tạo (vd: `my_utils.py`)                          |

**Import module**

```python
import math
print(math.sqrt(16))   # 4.0

# Import riêng hàm:
from math import sqrt
print(sqrt(25))        # 5.0

# Đổi tên module:
import math as m
print(m.pow(2, 3))     # 8.0
```

- **Note:** When importing using the `from` keyword, do not use the **module name** when referring to elements in the module.

**Tự tạo module riêng**

- **file `my_module.py`:**

```python title:my_module.py
def chao(ten):
    print(f"Xin chào {ten}!")

PI = 3.14
```

- **file `main.py`:**

```python title:main.py
import my_module

my_module.chao("Nam")
print(my_module.PI)
```

```python
from my_module import PI

print(PI)
```

**Re-naming a Module**

```python
import mymodule as mx  
  
a = mx.person1["age"]  
print(a)
```

**dir() Function**

- There is a built-in function to list all the function names (or variable names) in a module.

```python
import platform  
  
x = dir(platform)  
print(x)
```

`__name__ == "__main__"`

- Câu lệnh `if __name__ == "__main__":` là một **câu kiểm tra đặc biệt** trong Python, được dùng để xác định xem **file hiện tại có đang được chạy trực tiếp hay không**.

✅ **Giúp chia rõ vai trò:**

| Trường hợp              | Điều gì xảy ra?                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------- |
| **Chạy file trực tiếp** | Code trong `if __name__ == "__main__"` sẽ chạy                                     |
| **Import từ file khác** | Code trong `if __name__ == "__main__"` đó **không chạy** (tránh chạy ngoài ý muốn) |

**Ví dụ minh họa**

- File `tinh_toan.py`

```python
def cong(a, b):
    return a + b

print("Chạy file tinh_toan.py")

if __name__ == "__main__":
    print(cong(2, 3))
```

- File `main.py`

```python
import tinh_toan

print("Đây là main.py")
print(tinh_toan.cong(10, 5))
```

**Kết quả khi chạy từng file:**

▶️ Chạy `python tinh_toan.py`:

```python
Chạy file tinh_toan.py
5
```

▶️ Chạy `python main.py`:

```python
Chạy file tinh_toan.py     ← dòng này vẫn chạy vì không nằm trong if
Đây là main.py
15
```

➡️ Nếu bạn **không đặt `if __name__ == "__main__"`**, thì mọi dòng lệnh trong file đó **đều sẽ chạy kể cả khi chỉ import** — điều này dễ gây lỗi.

**Lưu ý:** Vì Python chỉ import được module do user tự viết nằm trong `sys.path` (danh sách thư mục Python dùng để tìm module), nên nếu file module đó ở khác thư mục:

- Cách 1: Thêm path vào `sys.path` --> không clean code, khó maintain do hardcode đường dẫn --> dùng khi muốn test nhanh, đơn giản.

```python
import sys
import os

sys.path.append(os.path.abspath("../utils"))

import my_module
```

- Cách 2: Dùng biến môi trường `PYTHONPATH`

```
export PYTHONPATH=/path/to/your/project
```

- `PYTHONPATH` sẽ được thêm vào `sys.path` khi Python chạy

```python
import my_module
```

---
# Dates

```python
import datetime  

now = datetime.datetime.now()  

print(now) # 2025-06-08 10:57:16.978105
print(now.year)   # 2025
print(now.month)  # 6
print(now.day)    # 8
print(now.hour)   # 14
print(now.minute) # 45
```

```python
today = datetime.date.today()
print(today)  # 2025-06-08
```

```python
# Creating Date Objects
d = datetime.date(2025, 6, 8)
print(d)  # 2025-06-08

dt = datetime.datetime(2025, 6, 8, 14, 30)
print(dt)  # 2025-06-08 14:30:00
```

**The strftime() Method**

The `datetime` object has a method for formatting date objects into readable strings.

- `str` → `datetime` (chuyển từ chuỗi)

```python
from datetime import datetime

dt = datetime.strptime("2025-06-08", "%Y-%m-%d")
print(dt)  # 2025-06-08 00:00:00
```

- `datetime` → `str` (chuyển thành chuỗi)

```python
from datetime import datetime

now = datetime.now()
print(now.strftime("%d/%m/%Y %H:%M"))  # 08/06/2025 14:45
```

**Phép toán với ngày (dùng `timedelta`)**

```python
from datetime import datetime, timedelta

today = datetime.now()
tomorrow = today + timedelta(days=1)
yesterday = today - timedelta(days=1)

print(tomorrow)
print(yesterday)
```

**So sánh thời gian**

```python
d1 = datetime(2025, 6, 8)
d2 = datetime(2025, 6, 10)

print(d1 < d2)  # True
```

**format ngày giờ thường dùng**

| Cú pháp | Ý nghĩa        | Ví dụ |
| ------- | -------------- | ----- |
| `%Y`    | Năm (4 chữ số) | 2025  |
| `%m`    | Tháng (01–12)  | 06    |
| `%d`    | Ngày (01–31)   | 08    |
| `%H`    | Giờ (00–23)    | 14    |
| `%M`    | Phút (00–59)   | 45    |
| `%S`    | Giây (00–59)   | 33    |

---
# Math

**Built-in Math Functions**

```python
x = min(5, 10, 25)  
y = max(5, 10, 25)
z = abs(-7.25)
a = pow(4, 3)
```

**Math Module**

```python
import math

x = math.sqrt(64)
y = math.ceil(1.4)  
z = math.floor(1.4)

a = math.pi
```

---
# JSON

```python
import json

# Chuyển Python → JSON (`json.dumps()`) 
# Dùng khi bạn cần **gửi dữ liệu đi** (ví dụ: trả JSON trong API).
data = {"name": "Nam", "age": 20, "is_student": True}

json_str = json.dumps(data)
print(json_str)  # {"name": "Nam", "age": 20, "is_student": true}
```

```python
import json

# Chuyển JSON → Python (`json.loads()`)
# Dùng khi bạn **nhận dữ liệu từ frontend hoặc API**.
json_str = '{"name": "Nam", "age": 20, "is_student": true}'

data = json.loads(json_str)
print(data["name"])  # Nam
```

```python
import json

# Ghi dữ liệu vào file `.json`
with open("data.json", "w") as f:
    json.dump(data, f)
```

```python
import json

# Đọc dữ liệu từ file `.json`
with open("data.json", "r") as f:
    data = json.load(f)
    print(data)
```

```python
import json

# `json.dumps()` có thể tùy chỉnh
print(json.dumps(data, indent=4))      # Làm đẹp (pretty-print)
print(json.dumps(data, sort_keys=True))  # Sắp xếp theo key
```

---
# RegEx (Regular Expressions)

Là một công cụ mạnh mẽ để làm việc với chuỗi: tìm kiếm, kiểm tra, thay thế, tách,...

| Hàm                             | Mô tả                                                               |
| ------------------------------- | ------------------------------------------------------------------- |
| `re.match(pattern, string)`     | Kiểm tra xem **đầu chuỗi** có khớp với pattern không                |
| `re.search(pattern, string)`    | Tìm **bất kỳ đâu trong chuỗi**, trả về kết quả đầu tiên             |
| `re.findall(pattern, string)`   | Trả về **danh sách tất cả** kết quả khớp                            |
| `re.finditer(pattern, string)`  | Trả về iterator chứa **các match object**                           |
| `re.sub(pattern, repl, string)` | Thay thế chuỗi khớp với `pattern` bằng `repl`                       |
| `re.split(pattern, string)`     | Trả về **danh sách** các chuỗi bị tách tại vị trí khớp với `string` |

```python
import re
```

1. **Kiểm tra định dạng email**
👉 Ứng dụng: Form đăng ký, xác thực người dùng

```python
import re

email = "user.name123@gmail.com"
pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'

if re.match(pattern, email):
    print("Email hợp lệ")
else:
    print("Email không hợp lệ")
```

2. **Tìm số điện thoại trong văn bản**
👉 Ứng dụng: Tự động trích xuất số từ văn bản, tin nhắn, chat log...

```python
text = "Liên hệ: 0905-123-456 hoặc 0911-999-888"
phones = re.findall(r'0\d{3}-\d{3}-\d{3}', text)
print(phones)  # ['0905-123-456', '0911-999-888']
```

3. **Thay thế từ nhạy cảm**
👉 Ứng dụng: Lọc nội dung, kiểm duyệt bình luận, ẩn thông tin riêng tư

```python
text = "Nói lời tục tĩu như *** hay damn là không nên!"
censored = re.sub(r'\b(damn|shit|hell)\b', '***', text, flags=re.IGNORECASE)
print(censored)
```

4. **Tách từ, câu trong xử lý văn bản**
👉 Ứng dụng: NLP, xử lý tiếng Việt/Anh, chatbot, AI đọc hiểu văn bản

```python
text = "Tôi thích học Python. Bạn thì sao?"
sentences = re.split(r'[.!?]', text)
print([s.strip() for s in sentences if s.strip()])
```

5. **Tìm kiếm chuỗi**

```python
text = "Email của tôi là example@gmail.com và số là 0905-123-456."

# Tìm email
email = re.search(r'\b[\w.-]+@[\w.-]+\.\w+\b', text)
print(email.group())  # example@gmail.com
```

`.span()` returns a tuple containing the start-, and end positions of the match.  
`.string` returns the string passed into the function  
`.group()` returns the part of the string where there was a match

---
# Pip

`pip` là **trình quản lý gói** (package manager) chính thức của Python, dùng để cài đặt, nâng cấp, gỡ bỏ và quản lý các thư viện (packages) từ **Python Package Index (PyPI)**.

1. **Kiểm tra đã cài pip chưa**

```shell
pip --version
```

2. **Các lệnh pip thường dùng**

| Lệnh                        | Mục đích                                             |
| --------------------------- | ---------------------------------------------------- |
| `pip install <tên-package>` | Cài đặt package                                      |
| `pip install <tên>==1.2.3`  | Cài đúng phiên bản                                   |
| `pip install -U <tên>`      | Nâng cấp package                                     |
| `pip uninstall <tên>`       | Gỡ bỏ package                                        |
| `pip list`                  | Liệt kê các package đã cài                           |
| `pip freeze`                | Xuất danh sách package (dùng với `requirements.txt`) |
| `pip show <tên>`            | Xem thông tin package                                |

3. Quản lý bằng `requirements.txt`

👉 Tạo file:

```shell
pip freeze > requirements.txt
```

👉 Cài tất cả package từ file:

```shell
pip install -r requirements.txt
```

**Cách quản lý nhiều version python3 `python3 -m pip`**: Khi máy có **nhiều phiên bản Python** cài song song (3.9, 3.10, 3.11...), lệnh `pip` trần có thể trỏ nhầm tới phiên bản Python khác, gây lỗi "module not found" dù bạn đã cài đúng package.

```shell
# Không rõ pip này thuộc Python nào
pip install requests

# Chắc chắn cài vào đúng python3 đang gọi
python3 -m pip install requests

# Chắc chắn cài vào đúng phiên bản cụ thể
python3.11 -m pip install requests
```

Kiểm tra pip đang trỏ vào Python nào:

```shell
python3 -m pip --version
# pip 23.x from /usr/lib/python3.11/site-packages/pip (python 3.11)
```

---
# Try...Except

- `try`: nơi đoạn code có thể xảy ra lỗi.
	
- `except`: nơi xử lý lỗi.
	
- `else`: chạy nếu không có lỗi.
    
- `finally`: luôn chạy dù có lỗi hay không, dùng để dọn dẹp.

```python
try:
    a = int(input("Nhập số a: "))
    b = int(input("Nhập số b: "))
    result = a / b
    print(f"Kết quả: {result}")
except ZeroDivisionError:
    print("Lỗi: Bạn không thể chia cho 0!")
except ValueError:
    print("Lỗi: Vui lòng nhập số hợp lệ!")
except Exception as e:
    print(f"Có lỗi xảy ra: {e}")
```

- **Có nhiều loại lỗi nhưng thường sử dụng `Exception` cho lỗi chung, bắt tất cả ngoại lệ chưa được xử lý**

```python
try:
    print("Đang chạy try")
    x = 10 / 2
except ZeroDivisionError:
    print("Lỗi chia cho 0")
else:
    print("Không có lỗi, kết quả là:", x)
finally:
    print("Luôn được chạy")
```

**Throw an exception**

```python
if x < 0:  
  raise Exception("Sorry, no numbers below zero")
```

---
# User Input

```python
print("Enter your name:")  
name = input()  
print(f"Hello {name}")

name = input("Enter your name:")  
print(f"Hello {name})
```

---
# Virtual environment

**Virtual environment** (môi trường ảo) trong Python là một công cụ giúp bạn tạo một môi trường cô lập để phát triển một dự án cụ thể (**project-level isolation**) mà không ảnh hưởng đến dự án khác. Mỗi môi trường ảo có thể có phiên bản thư viện (dependencies) và gói Python (package) riêng biệt, không ảnh hưởng đến hệ thống hoặc các dự án khác. Ví dụ: `dự án A` cần dùng `package X` với version là `v1` còn dự `án dự B` cũng cần dùng `package X` nhưng với version `v2`.

**✅ Lợi ích của virtual environment**

- Tránh xung đột phiên bản thư viện giữa các dự án.
    
- Dễ quản lý và triển khai dự án.
    
- An toàn và sạch sẽ cho hệ thống.

**Cấu trúc thư mục làm việc:**

```
my-project-venv/
├── bin/                    # Chứa các file thực thi (Executables & Symlinks)
│   ├── activate            # Bash script dùng để kích hoạt venv
│   ├── activate.csh        # Script activate cho C shell
│   ├── activate.fish       # Script activate cho Fish shell
│   ├── pip, pip3, pip3.10  # Binary/Script pip nội bộ
│   └── python, python3     # Symlink trỏ về Python binary gốc của hệ thống
├── include/                # Chứa C header files (dùng khi biên dịch C-extensions)
├── lib/
│   └── python3.10/         # Nơi chứa các thư viện cài qua pip (Site-packages)
│       └── site-packages/
└── pyvenv.cfg              # File cấu hình cốt lõi của venv
```

```ad-warning
Khi di chuyển thư mục `venv` sang thư mục khác, nó sẽ không hoạt động được nữa vì sẽ có rất nhiều file trong thư mục `venv` trỏ tới đường dẫn cũ và việc sửa từng file như vậy rất mất thời gian. Vì vậy:
- Đưa thư mục venv trở về chỗ cũ
- Xóa và tạo file thư mục `venv` mới

```


1. **Tạo môi trường ảo**

```shell
python -m venv <ten_moi_truong>
```

Ví dụ:

```shell
python -m venv venv
```

- Tạo ra thư mục `venv`

2. **Kích hoạt môi trường ảo**
- **Windows**:

```shell
# command prompt
.\venv\Scripts\activate

# powershell
.\venv\Scripts\Activate.ps1
```

`venv`: tên môi trường đã đặt (cũng là tên thư mục được tạo ra)

- **Linux:**

```shell
source ./venv/bin/activate
```

Bản chất của lệnh `active`:
- Thêm `.venv/bin` vào đầu `PATH`
- Đặt thêm biến môi trường `VIRTUAL_ENV`
- Bỏ đặt `PYTHONHOME`
- Đổi giao diện prompt: Hiển thị tiền tố `(.venv)` ở đầu dòng con trỏ trong terminal.

3. **Chạy chương trình**

```shell
python ten_file.py
```

```ad-note
Thông thường ta có thể chạy chương trình mà không cần phải kích hoạt môi trường ảo. Ví dụ:

~/.venv/bin/python3 file.py
~/.venv/bin/ansible-playbook site.yml

**Lưu ý khi dùng cách này:** Bắt buộc phải ghi rõ đường dẫn tới file thực thi (`.venv/bin/`) thay vì ghi ngắn lệnh theo thói quen. Ví dụ sai khi không kích hoạt môi trường ảo: `python3 file.py` (có thể lỗi vì không có thư viện)
```

4. **Thoát khỏi môi trường ảo**

```shell
deactivate
```

5. **Xóa môi trường ảo**

```shell
rm -rf <tên_thư_mục_venv>
```

**Best practice khi cài `pip` và `venv` cho `python3` trên Linux:**

```shell
sudo apt install -y python3.12 python3.12-pip python3.12-venv # Chỉ định rõ version của python
python3.12 -m venv .venv                                      # tương tự: ghi rõ version của python
.venv/bin/python -m pip install --upgrade pip                 # pip trong venv thông thường outdated nên cần upgrade
```

---
# File Handling

**Mở file** 

```python
file = open("filename.txt", "mode")
```

| Chế độ | Ý nghĩa                                    |
| ------ | ------------------------------------------ |
| `'r'`  | Đọc (mặc định, lỗi nếu file không tồn tại) |
| `'w'`  | Ghi (xóa nội dung cũ nếu có)               |
| `'a'`  | Ghi tiếp vào cuối file                     |
| `'x'`  | Tạo file mới, return lỗi nếu đã tồn tại    |
| `'b'`  | Chế độ nhị phân (`rb`, `wb`,...)           |
| `'t'`  | Chế độ văn bản (mặc định)                  |
| `'+'`  | Đọc + ghi (`r+`, `w+`, `a+`,...)           |

**Đọc file**

```python
file = open("example.txt", "r")
content = file.read()          # Đọc toàn bộ
line = file.readline()        # Đọc 1 dòng
lines = file.readlines()      # Đọc toàn bộ và trả về list các dòng
file.close()
```

- ✅ Mẹo: Dùng `with` sẽ tự động đóng file:

```python
with open("example.txt", "r") as file:
    content = file.read()
```

- If you are not using the `with` statement, you must write a close statement `file.close()` in order to close the file.

**Ghi file**

```python
with open("example.txt", "w") as file:
    file.write("Hello, world!")
```

- **Ghi thêm (append):**

```python
with open("example.txt", "a") as file:
    file.write("\nThêm dòng mới.")
```

**Tạo file mới**

Có 3 cách tạo file mới là dùng 1 trong các tham số sau: `"x"`, `"a"`, `"w"`.


**Đọc & ghi song song**

```python
with open("example.txt", "r+") as file:
    content = file.read()
    file.write("\nThêm dữ liệu cuối file.")
```

**Kiểm tra file tồn tại (tuỳ chọn)**

```python
import os

if os.path.exists("example.txt"):
    print("File tồn tại")
else:
    print("File không tồn tại")
```

**Xóa file**

```python
import os  
os.remove("example.txt")
```

**Xóa folder**

```python
import os  
os.rmdir("myfolder")
```

---
# Environment Variable

1. Dùng `os.environ` hoặc `os.getenv()` (built-in library `os`)

```python
import os

# Nếu biến không tồn tại → crash (KeyError). Dùng khi chắc chắn biến tồn tại
db_user = os.environ["DB_USER"]
db_user = os.environ.get("DB_USER", "root") # default value

# Nếu không có → trả về `None`. An toàn hơn cách trên
db_user = os.getenv("DB_USER")
db_user = os.getenv("DB_USER", "root") # default value
```

2. Dùng thư viện `python-dotenv` để load file `.env`

- Dùng `load_dotenv` --> Inject biến vào OS

```python
from dotenv import load_dotenv
import os

load_dotenv() # Nếu file .env cùng cấp
load_dotenv(dotenv_path="config/.env") # Nếu file .env nằm ở thư mục khác

db_user = os.getenv("DB_USER")
```

- Dùng `dotenv_values()` --> Không inject vào OS, không ảnh hưởng global env.

```python
from dotenv import dotenv_values

config = dotenv_values(".env")

db_user = config["DB_USER"]
```

---
# Thư viện boto3

**Bước 1:** Khai báo/cấu hình AWS Credentials

boto3 lấy credentials theo thứ tự
1. Environment variables
2. `~/.aws/credentials`
3. `~/.aws/config`
4. IAM Role (nếu chạy trên EC2)

- Cách 1: Dùng AWS CLI với lệnh `aws configure` --> nó lưu aws credentials vào file `~/.aws/credentials` (có thể không cần tải AWS CLI nếu tự viết vào file)

- Cách 2: Dùng biến môi trường hoặc file `.env` (không cần tải AWS CLI)

```
export AWS_ACCESS_KEY_ID=xxx
export AWS_SECRET_ACCESS_KEY=yyy
export AWS_DEFAULT_REGION=ap-southeast-1
```

**Bước 2:** Ví dụ sử dụng

- Dùng `client`

```python
import boto3

s3 = boto3.client("s3", region_name="...")

s3.upload_file(
    "test.txt",          # file local
    "my-bucket-name",    # bucket
    "test.txt"           # key trên S3
)
```

- Dùng `resource`

```python
import boto3

s3 = boto3.resource("s3", region_name="...")

bucket = s3.Bucket("my-bucket-name")
bucket.upload_file("test.txt", "test.txt")
```

---
# NumPy

- a Python library used for working with arrays.
- It also has functions for working in domain of linear algebra, fourier transform, and matrices.
- Kiểu dữ liệu mảng (ví dụ: list) --> quá chậm để xử lý các task vụ. NumPy aims to provide an `array object` that is up to 50x faster than traditional Python lists.
- The `array object` in NumPy is called `ndarray`, it provides a lot of supporting functions that make working with `ndarray` very easy.
- Arrays are very frequently used in data science, where speed and resources are very important.

**Why is NumPy Faster Than Lists?**: NumPy là 1 thư viện Python và được viết một phần bằng Python, nhưng phần lớn các thành phần đòi hỏi tốc độ tính toán cao lại được viết bằng C hoặc C++.

**Checking NumPy Version**

```python
import numpy as np  
print(np.__version__)
```

**Create a NumPy ndarray Object**

- To create an `ndarray`, we can pass a list, tuple or any array-like object into the `array()` method, and it will be converted into an `ndarray`

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5])
```

- The method `np.zeros()`: **tạo một mảng mới chứa toàn bộ các giá trị là 0** theo kích thước (shape) và kiểu dữ liệu (dtype) được chỉ định.

```python
# np.zeros(shape, dtype=float, order='C', *, like=None)
# 1. Mảng 1 chiều gồm 4 số 0 (mặc định kiểu float) 
a = np.zeros(4)

# 2. Ma trận 2D kích thước 2 hàng, 3 cột với kiểu số nguyên (int) 
b = np.zeros((2, 3), dtype=int)
```

**Dimensions in Arrays:** A dimension in arrays is one level of array depth (nested arrays - are arrays that have arrays as their elements).
Dimension = số lượng trục (axis) của một NumPy array.
Nói cách khác:

> **Mỗi lần bạn thêm một lớp `[]` ở bên ngoài, bạn thường tăng thêm một dimension.**

- **0-D Arrays**

```python
import numpy as np  
arr = np.array(42)
```

- **1-D Arrays**: vector, An array that has 0-D arrays as its elements is called uni-dimensional or 1-D array.

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5])
```

- **2-D Arrays**: matrix, An array that has 1-D arrays as its elements is called a 2-D array. Ví dụ thực tế: Giả sử dataset có 100 students, mỗi student có 5 features (age, height, weight, gpa, income) --> X.shape() = (100,5)

```python
import numpy as np  
arr = np.array([
	[1, 2, 3], 
	[4, 5, 6]
])  
```

- **3-D Arrays:** An array that has 2-D arrays (matrices) as its elements is called 3-D array. Cách hiểu: Nhiều matrix xếp chồng lên nhau. Ví dụ thực tế: Dataset có 1000 images, mỗi image có 28 x 28 pixels --> images.shape() = (1000,28,28)

```python
import numpy as np  
arr = np.array([
	[
		[1, 2, 3], 
		[4, 5, 6]
	], 
	[
		[1, 2, 3], 
		[4, 5, 6]
	]
])
```

**Check number of dimensions/axis and number of element in each dimension and number of total elements**

```python
import numpy as 
np a = np.array([1, 2, 3])
print(a.ndim) # số chiều = 1
print(a.shape) # output = (3,)
print(a.size) # output = 3

b = np.array([
	[1, 2, 3], 
	[4, 5, 6]
])  
print(b.ndim) # số chiều = 2
print(b.shape) # output = (2,3) --> 2 rows × 3 columns
print(b.size) # output = 6

c = np.array([
	[
		[1, 2, 3], 
		[4, 5, 6]
	], 
	[
		[1, 2, 3], 
		[4, 5, 6]
	]
])
print(c.ndim) # số chiều = 3
print(c.shape) # output = (2, 2, 3) --> 2 blocks × 2 rows × 3 columns
print(c.size) # output = 12
```

**Create higher dimensions array**

```python
import numpy as np  
arr = np.array([1, 2, 3, 4], ndmin=5)
```

 **indexing in dimensions array**

```python
# 1-D Array
a[1] # Get the second element

# 2-D Array
a[0, 1] # Access the element on the first row, second column

# 3-D Array
a[0, 1, 2] # Access the third element of the second array of the first block
```

**Slicing Array**

```
[start:end:step]
```

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5, 6, 7])  
print(arr[1:5]) # output = [2 3 4 5]
print(arr[4:]) # output = [5 6 7]
print(arr[:4]) # output = [1 2 3 4]
print(arr[-3:-1]) # output = [5 6]
print(arr[1:5:2]) # output = [2 4]
print(arr[::2]) # output = [1 3 5 7]
```

**Slicing 2-D Arrays**

```python
import numpy as np  
arr = np.array([
	[1, 2, 3, 4, 5], 
	[6, 7, 8, 9, 10]
])  
print(arr[1, 1:4]) # output = [7 8 9]
print(arr[0:2, 2]) # output = [3 8]
print(arr[0:2, 1:4]) # output = [[2 3 4] [7 8 9]]
```

**Checking the Data Type**

```python
import numpy as np  
arr = np.array([1, 2, 3, 4])  
print(arr.dtype)
```

Below is a list of all data types in NumPy and the characters used to represent them:
- `i` - integer
- `b` - boolean
- `u` - unsigned integer
- `f` - float
- `c` - complex float
- `m` - timedelta
- `M` - datetime
- `O` - object
- `S` - string
- `U` - unicode string
- `V` - fixed chunk of memory for other type ( void )
For `i`, `u`, `f`, `S` and `U` we can define size as well. Ex:

```python
import numpy as np  
arr = np.array([1, 2, 3, 4], dtype='i4')
```

**Creating Arrays With a Defined Data Type**

```python
import numpy as np  
arr = np.array([1, 2, 3, 4], dtype='S')  
print(arr)  
print(arr.dtype)
```

**Converting Data Type on Existing Arrays**

The best way to change the data type of an existing array, is to make a copy of the array with the `astype()` method.

```python
import numpy as np  
arr = np.array([1.1, 2.1, 3.1])  
newarr = arr.astype('i')  
print(newarr)  
print(newarr.dtype)
```

`copy()` method: any changes on **the copy** or origin array will not affect the other. The copy _owns_ the data

```python
import numpy as np  
  
arr = np.array([1, 2, 3, 4, 5])  
x = arr.copy()  
arr[0] = 42  
  
print(arr)  
print(x)
```

`view()` method: any changes on **the view** or origin array will affect the other. The view _does not own_.

```python
import numpy as np  
  
arr = np.array([1, 2, 3, 4, 5])  
x = arr.view()  
arr[0] = 42  
  
print(arr)  
print(x)
```

**Check if Array Owns its Data**: Every NumPy array has the attribute `base` that returns `None` if the array owns the data. the `base`  attribute refers to the original object.

```python
import numpy as np  
  
arr = np.array([1, 2, 3, 4, 5])  
  
x = arr.copy()  
y = arr.view()  
  
print(x.base)  
print(y.base)
```

**Reshaping arrays**:
- Reshaping means changing the shape of an array.
- By reshaping we can add or remove dimensions or change number of elements in each dimension.

**Reshape From 1-D to 2-D**

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12])  
newarr = arr.reshape(4, 3)  # 4 arrays, each with 3 elements:
print(newarr)
```

**Reshape From 1-D to 3-D**

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12])  
# 2 arrays that contains 3 arrays, each with 2 elements:
newarr = arr.reshape(2, 3, 2)  
print(newarr)
```

**Flattening the arrays**: Flattening array means converting a multidimensional array into a 1D array. We can use `reshape(-1)` to do this.

```python
import numpy as np  
arr = np.array([[1, 2, 3], [4, 5, 6]])  
newarr = arr.reshape(-1)  
print(newarr)
```

**NumPy Array Iterating**: Iterating means going through elements one by one. But if array is multidimension, using `for` is more complex. We should use the function `nditer()`

- **Iterating on Each Scalar Element (0-D Array)**

```python
import numpy as np  
arr = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])  
for x in np.nditer(arr):  
  print(x)
```

**NumPy Joining Array**:
- Joining means putting contents of two or more arrays in a single array.
- In SQL we join tables based on a key, whereas in NumPy we join arrays by axes.

**Join two arrays**

```python
import numpy as np  
arr1 = np.array([1, 2, 3])  
arr2 = np.array([4, 5, 6])  
arr = np.concatenate((arr1, arr2)) # axis = 0 by default  
print(arr)
```

**Join two 2-D arrays along rows (axis=1), while if along colums if axis = 0**

```python
import numpy as np  
arr1 = np.array([[1, 2], [3, 4]])  
arr2 = np.array([[5, 6], [7, 8]])  
arr = np.concatenate((arr1, arr2), axis=1)  
print(arr)
```

**Joining Arrays Using Stack Functions**

```python
import numpy as np  
arr1 = np.array([1, 2, 3])  
arr2 = np.array([4, 5, 6])  
arr = np.stack((arr1, arr2), axis=1)  
print(arr)
```

**Stacking Along Rows**

```python
import numpy as np  
arr1 = np.array([1, 2, 3])  
arr2 = np.array([4, 5, 6])  
arr = np.hstack((arr1, arr2))  
print(arr)
```

**Stacking Along Columns**

```python
import numpy as np  
arr1 = np.array([1, 2, 3])  
arr2 = np.array([4, 5, 6])  
arr = np.vstack((arr1, arr2))  
print(arr)
```

**Stacking Along Height (depth)**

```python
import numpy as np  
arr1 = np.array([1, 2, 3])  
arr2 = np.array([4, 5, 6])  
arr = np.dstack((arr1, arr2))  
print(arr)
```

**Splitting NumPy Arrays**

- We use `array_split()` for splitting arrays, we pass it the array we want to split and the number of splits. If the array has less elements than required, it will adjust from the end accordingly (split() can't do that).

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5, 6])  
newarr = np.array_split(arr, 3) 
print(newarr) # Output is a list containing three arrays.
```

**Splitting 2-D Arrays**

```python
import numpy as np  
arr = np.array([[1, 2], [3, 4], [5, 6], [7, 8], [9, 10], [11, 12]])  
newarr = np.array_split(arr, 3)  
print(newarr) # returns three 2-D arrays.
```

- Split the 2-D array into three 2-D arrays along columns (axis=1).

```python
import numpy as np  
arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [13, 14, 15], [16, 17, 18]])  
newarr = np.array_split(arr, 3, axis=1)  
print(newarr)
```

- Other: `hsplit()`, `vsplit()`, `dsplit()`

**Searching NumPy Arrays**

- **Find the indexes**: return 1 mảng chứa vị trí index

```python
import numpy as np  
arr = np.array([1, 2, 3, 4, 5, 4, 4])  
x = np.where(arr == 4)  
print(x)
```

- The method `searchsorted()`: thực hiện binary search trên mảng đã sắp xếp, return vị trí index sao cho giá trị cần chèn vào mảng vẫn duy trì thứ tự.

```python
import numpy as np  
arr = np.array([6, 7, 8, 9])  
x = np.searchsorted(arr, 7)  
print(x)
```

- Search from the right side: 

```python
import numpy as np  
arr = np.array([6, 7, 8, 9])  
x = np.searchsorted(arr, 7, side='right')  
print(x)
```

- Search for more than one value: return mảng chứa vị trí index tương ứng sao cho khi chèn giá trị vào mảng thì vẫn duy trì order.

```python
import numpy as np  
arr = np.array([1, 3, 5, 7])  
x = np.searchsorted(arr, [2, 4, 6])  
print(x)
```

**Sorting NumPy Array**

- The method `sort`: return a copy of the array

```python
import numpy as np  
arr = np.array([3, 2, 0, 1])
print(np.sort(arr))
```

- **Sorting a 2-D Array**

```python
import numpy as np  
arr = np.array([[3, 2, 4], [5, 0, 1]])  
print(np.sort(arr))
```

**Filter NumPy Array**

- In NumPy, you filter an array using a _boolean index list_.
- If the value at an index is `True` that element is contained in the filtered array, if the value at that index is `False` that element is excluded from the filtered array.

```python
import numpy as np  
arr = np.array([41, 42, 43, 44])  
x = [True, False, True, False]  
newarr = arr[x]  
print(newarr)
```

- **Creating the Filter Array (common use)**

```python
import numpy as np  
  
arr = np.array([41, 42, 43, 44])  
  
# Create an empty list  
filter_arr = []  
  
# go through each element in arr  
for element in arr:  
  # if the element is higher than 42, set the value to True, otherwise False:  
  if element > 42:  
    filter_arr.append(True)  
  else:  
    filter_arr.append(False)  
  
newarr = arr[filter_arr]  
  
print(filter_arr)  
print(newarr)
```

- **Creating Filter Directly From Array**

```python
import numpy as np  
arr = np.array([41, 42, 43, 44])  
filter_arr = arr > 42   # Create boolean list
newarr = arr[filter_arr]  
print(filter_arr)  
print(newarr)
```

**Numpy Random**

```python
from numpy import random  
x = random.randint(100) # a random integer from 0 to 100
x = random.rand() # a random float between 0 and 1

# a 1-D array containing 5 random integers from 0 to 100
x=random.randint(100, size=(5))
# a 2-D array with 3 rows, each row containing 5 random integers from 0 to 100
x = random.randint(100, size=(3, 5))

# a 2-D array with 3 rows, each row containing 5 random numbers
x = random.rand(3, 5)
```

- **Generate Random Number From Array**

```python
from numpy import random  
x = random.choice([3, 5, 7, 9])  
x = random.choice([3, 5, 7, 9], size=(3, 5)) # 2-D Array
```

**Axis**
- axis không phải là một dimension khác. Axis là "trục" của dimension.
- Đừng cố học thuộc: axis 0 là row, axis 1 là column (Cách đó dễ gây nhầm). Hãy nhớ: `axis` là chiều mà bạn muốn thực hiện phép tính và loại bỏ nó.

```
          axis 1 →
       ┌─────────────┐
       │ 1   2   3   │
axis 0 │ 4   5   6   │
   ↓   └─────────────┘
```

**Vector operation**

```
x + y
x - y
x * y
x / y
x ** 2
```

ví dụ:

```python
x = np.array([1, 2, 3])
print(x * 2) # [2, 4, 6] --> không cần dùng for
```

**Matrix operation**

Giả sử:

```python
A = np.array([
    [1, 2],
    [3, 4]
])

B = np.array([
    [5, 6],
    [7, 8]
])
```

Kết quả của `A * B`:

```
[1×5, 2×6]
[3×7, 4×8]
```

**Matrix multiplication**: kết quả của `A @ B` hoặc `np.matmul(A, B)`

```python
[1×5 + 2×7,  1×6 + 2×8]
[3×5 + 4×7,  3×6 + 4×8]
```

**Broadcasting**: Broadcasting là cơ chế cho phép NumPy thực hiện phép toán giữa các array có **shape khác nhau nhưng tương thích**.

Ví dụ:

```python
X = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

b = np.array([10, 20, 30])
```

Shape:

```
X → (2, 3)
b → (3,)
```

Kết quả của `X + b`:

```python
[1 2 3]    [10 20 30]         [11 22 33]
         +             -->  
[4 5 6]    [10 20 30]         [14 25 36]
```

- `b` được **broadcast** xuống các rows.

The method `transpose`

```python
X = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
Y = X.transpose() # X.T = Y
# Output of Y:
# [1 4]
# [2 5]
# [3 6]
```

**aggregation functions**

```python
# X is ndarray
X.sum()
X.mean()
X.std()
X.min()
X.max()
np.argmax(X, axis=1)
```

**Attribute `keepdims=True`**: giữ dimension

```python
X.mean(axis=0) # output --> (5,)
X.mean(axis=0, keepdims=True) # output --> (1, 5)
```

---
# Pandas

- Pandas is a Python library used for working with data sets.
- It has functions for analyzing, cleaning, exploring, and manipulating data.
- Pandas allows us to analyze big data and make conclusions based on statistical theories.
- Pandas can clean messy data sets, and make them readable and relevant.

**Checking Pandas Version**

```python
import pandas as pd  
print(pd.__version__)
```

**Series**: It is a one-dimensional array holding data of any type (like a column in a table).

- Create a simple Pandas Series from a list

```python
import pandas as pd  
a = [1, 7, 2]  
myvar = pd.Series(a)  
print(myvar)
```

**Labels:** 
- If nothing else is specified, the values are labeled with their index number. First value has index 0, second value has index 1 etc.
- Create labels with `index` argument --> we can access an item by referring to the label

```python
import pandas as pd  
a = [1, 7, 2]  
myvar = pd.Series(a, index = ["x", "y", "z"])
print(myvar["y"])
```

- We can also use a key/value object, like a dictionary, when creating a Series. The keys of the dictionary become the labels.

```python
import pandas as pd  
calories = {"day1": 420, "day2": 380, "day3": 390}  
myvar1 = pd.Series(calories)  
myvar2 = pd.Series(calories, index = ["day1", "day2"])
print(myvar2)
```

**DataFrame**
- Data sets in Pandas are usually multi-dimensional tables, called DataFrames. Series is like a column, a DataFrame is the whole table.
- A Pandas DataFrame is a 2 dimensional data structure, like a 2 dimensional array, or a table with rows and columns.

- Create a DataFrame from two Series:

```python
import pandas as pd  
data = {  
  "calories": [420, 380, 390],  
  "duration": [50, 40, 45]  
}  
#load data into a DataFrame object:  
df = pd.DataFrame(data)  
print(df)
```

- **Locate Row:** Pandas use the `loc` attribute to return one or more specified row(s)

```python
#refer to the row index:  
print(df.loc[0]) # returns a Pandas Series.
```

```python
# Return row 0 and 1 by using a list of indexes:
print(df.loc[[0, 1]]) # When using `[]`, the result is a Pandas DataFrame.
```

- **Named Indexes:** With the `index` argument, you can name your own indexes.

```python
import pandas as pd  
data = {  
  "calories": [420, 380, 390],  
  "duration": [50, 40, 45]  
}  
df = pd.DataFrame(data, index = ["day1", "day2", "day3"])  
print(df)
```

- Locate Named Indexes:

```python
print(df.loc["day2"])
```

**Load files into a DataFrame**
- A simple way to store big data sets is to use CSV files
- Load a CSV file into a DataFrame:

```python
import pandas as pd  
df = pd.read_csv('data.csv') 
print(df.to_string())
```

```ad-tip
If you have a large DataFrame with many rows, Pandas will only return the first 5 rows, and the last 5 rows 
--> Use `to_string()` to print the entire DataFrame.
```

- Check system's maximum rows: In my system the number is 60, which means that if the DataFrame contains more than 60 rows, the `print(df)` statement will return only the headers and the first and last 5 rows.

```python
print(pd.options.display.max_rows)
```

- You can change the maximum rows number with the same statement:

```python
import pandas as pd  
pd.options.display.max_rows = 9999  
df = pd.read_csv('data.csv')  
print(df)
```

- Big data sets are often stored, or extracted as JSON:

```python
import pandas as pd  
df = pd.read_json('data.json')  
print(df.to_string())
```

- JSON objects have the same format as Python dictionaries. So we can load Python Dictionary into a DataFrame directly

**Analyzing DataFrames**
- Viewing the data: The `head()` method returns the headers and a specified number of rows, starting from the top. The `tail()` method for viewing the _last_ rows of the DataFrame.

```python
import pandas as pd  
df = pd.read_csv('data.csv')  
print(df.head(10))
print(df.head()) # return the top 5 rows by default
print(df.tail()) # return the last 5 rows by default
```

- Info about the data: the method `info()`

```python
print(df.info())
```

**Cleaning Empty Cells**
- Remove rows that contain empty cells

```python
import pandas as pd  
df = pd.read_csv('data.csv')  
new_df = df.dropna()  
print(new_df.to_string())
```

```ad-note
By default, the `dropna()` method returns a _new_ DataFrame, and will not change the original. If you want to change the original DataFrame, use the `inplace = True` argument.
```

```python
import pandas as pd  
df = pd.read_csv('data.csv')  
df.dropna(inplace = True)  
print(df.to_string())
```

- Replace Empty Values

```python
# replace all empty cells in the whole Data Frame.
import pandas as pd  
df = pd.read_csv('data.csv')  
df.fillna(130, inplace = True)
```

- Replace Only For Specified Columns

```python
# Replace NULL values in the "Calories" columns with the value = 130
import pandas as pd  
df = pd.read_csv('data.csv')  
df.fillna({"Calories": 130}, inplace=True)
```

- Replace Using Mean, Median, or Mode

```python
import pandas as pd  
df = pd.read_csv('data.csv')  
x = df["Calories"].mean()  
df.fillna({"Calories": x}, inplace=True)
```

```ad-note
**Mean** = the average value
**Median** = the value in the middle, after you have sorted all values ascending.
**Mode** = the value that appears most frequently.
```

**Wrong format**


**Wrong data**
- Replacing values

```python
# Set "Duration" = 45 in row 7
df.loc[7, 'Duration'] = 45
```

**Removing Duplicates**
- The `duplicated()` method returns a Boolean values for each row. Returns `True` for every row that is a duplicate, otherwise `False`

```python
print(df.duplicated())
```

- Remove duplicates

```python
df.drop_duplicates(inplace = True)
```

**Data Correlations**
- The `corr()` method calculates the relationship between each column in your data set.
- The Result of the `corr()` method is a table with a lot of numbers that represents how well the relationship is between two columns.
- The number varies from -1 to 1.
- 1 means that there is a 1 to 1 relationship (a perfect correlation), and for this data set, each time a value went up in the first column, the other one went up as well.
- 0.9 is also a good relationship, and if you increase one value, the other will probably increase as well.
- -0.9 would be just as good relationship as 0.9, but if you increase one value, the other will probably go down.
- 0.2 means NOT a good relationship, meaning that if one value goes up does not mean that the other will.

**Plotting**
- Pandas uses the `plot()` method to create diagrams.

---
# Vấn đề khi có nhiều phiên bản Python trên cùng 1 máy

Giả sử máy tính của bạn cài đặt **2 phiên bản Python**:
- Python **3.10** (mặc định của hệ thống)
- Python **3.12** (bạn cài thêm để làm dự án mới)

Bạn mở terminal lên và muốn cài thư viện `requests` cho **Python 3.12**.

**Cách làm thông thường (Chạy `pip` trực tiếp):**

```shell
pip install requests
# hoặc
pip3 install requests
```

**Vấn đề phát sinh:** Lệnh `pip` hoặc `pip3` này đang trỏ tới phiên bản Python nào?

- Do biến môi trường `$PATH`, rất có thể `pip` lại đang trỏ tới **Python 3.10**.
- Thư viện `requests` sẽ bị cài nhầm vào Python 3.10.
- Đến khi bạn chạy code bằng Python 3.12 (`python3.12 main.py`), chương trình sẽ lập tức báo lỗi: `ModuleNotFoundError: No module named 'requests'`.

**Cách giải quyết bằng `python -m` (Chính xác 100%):**

```shell
python3.12 -m pip install requests
```

**Tại sao cách này lại quan trọng và giải quyết được vấn đề?**

1. **Chỉ định chính xác trình thông dịch:** Bạn chỉ rõ `python3.12` là phiên bản chịu trách nhiệm thực thi.
    
2. **Đảm bảo đúng môi trường:** Tham số `-m pip` bắt Python 3.12 tìm và chạy đúng module `pip` **nằm bên trong chính nó**.
    
3. **Không bao giờ cài nhầm:** Thư viện `requests` chắc chắn sẽ được cài đúng vào thư mục `site-packages` của Python 3.12.