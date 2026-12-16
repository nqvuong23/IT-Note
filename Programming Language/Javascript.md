# Quy tắc đặt tên 

| Loại                | Quy tắc                                                                         | Ví dụ                                    |
| ------------------- | ------------------------------------------------------------------------------- | ---------------------------------------- |
| Biến / Hàm          | `camelCase`                                                                     | `userName`, `getUserData()`              |
| Hằng số (`const`)   | `UPPER_CASE`                                                                    | `MAX_RETRIES`                            |
| Class / Constructor | `PascalCase`                                                                    | `UserModel`, `EmailService`              |
| Tên file            | `kebab-case` hoặc `camelCase`                                                   | `user-controller.js`                     |
| Boolean             | Bắt đầu bằng `is`, `has`, `can`                                                 | `isValid`, `hasAccess`                   |
| Array / Object      | Rõ ràng số nhiều/số ít                                                          | `user`, `users`                          |
| Event name          | `camelCase` hoặc `lowercase`                                                    | `'dataReceived'`                         |
| Tên module/thư mục  | `kebab-case` hoặc `lowercase`                                                   | `routes`, `user-auth`                    |
| Function            | Biểu thị hành động: `get`, `set`, `handle`, `validate`, `create`, `update`, ... | `createUser()`, `sendEmailNotification() |

---
# Display data on screen

```javascript
--- Thay đổi nội dung HTML của một phần tử có id là "demo1". ---
document.getElementById("demo1").innerHTML = "Hello World";  

--- The document.write() method should only be used for testing,lỗi thời ko phù hợp ở hiện tại. ---
document.write("Hello World"); 

window.alert("Hello World"); 
alert("Hello World");

console.log("Hello World"); : for debugging purposes
```

---
# Polyfill

**Polyfill** là một đoạn mã JavaScript được sử dụng để cung cấp các tính năng của các phiên bản JavaScript mới cho các trình duyệt cũ không hỗ trợ chúng. Nó giúp đảm bảo rằng code chạy đồng nhất trên nhiều trình duyệt khác nhau.

Khi viết JavaScript, bạn có thể sử dụng các API hoặc tính năng mới như `fetch`, `Promise`, `Object.entries`, `Array.prototype.includes`, v.v. Tuy nhiên, các trình duyệt cũ như Internet Explorer có thể không hỗ trợ chúng. Lúc này, **polyfill** giúp "bổ sung" các tính năng đó bằng cách viết lại chúng bằng các phương pháp cũ hơn nhưng vẫn mang lại kết quả tương đương.

---
# Toán tử ba ngôi (ternary operator)

```javascript
let age = 20;
let message = age >= 18 ? "Bạn đủ tuổi bầu cử" : "Bạn chưa đủ tuổi bầu cử";
console.log(message); // Kết quả: "Bạn đủ tuổi bầu cử"
```

---
# Khai báo biến

**Automatically** : `x = 5`;

**VAR** : `var x = 5`; 
- Only use var if you MUST support old browsers. 
- Variables declared with the var always have Global Scope. 
- Can be redeclared

**LET** : `let x = 5`; 
- local, giá trị của biến có thể thay đổi

**CONST** : `const y = 6`; 
- giá trị không được thay đổi sau khi gán, but can change element of constant array and property of constant object
- local, phải gán giá trị ngay khi khai báo.

---
# Toán tử

```
=== : equal value and equal type

!== : not equal value or not equal type

** : số mũ
```

---
# Default Parameters

```javascript
function greet(name = "Guest") {
  console.log(`Hello, ${name}!`);
}

greet();       // "Hello, Guest!"
greet("Alice"); // "Hello, Alice!"
```

---
# Spread & Rest Operator

- Spread (...): Sao chép hoặc kết hợp dữ liệu
- Spread operator (...): dùng để "trải" các phần tử của một mảng, đối tượng hoặc chuỗi ra thành các phần tử riêng lẻ.
- Chỉ hoạt động trên iterable objects như mảng, chuỗi, object.
- Không thể dùng trực tiếp trên Map hoặc Set, nhưng có thể chuyển chúng thành mảng

```javascript
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5];  // [1, 2, 3, 4, 5]
```

- Rest (...): Gom nhiều giá trị thành một mảng.
- Rest operator (...) có cú pháp giống spread operator, nhưng nó hoạt động theo cách ngược lại: thay vì trải các phần tử ra, nó gom nhiều phần tử lại thành một mảng. 
- Dùng trong Hàm, destructuring
- Vị trí:  Đặt cuối trong danh sách tham số --> lỗi: function wrongExample(...numbers, lastNum) { }

```javascript
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}

console.log(sum(1, 2, 3, 4));  // ✅ 10
```

---
# Tagged template literals

Cho phép xử lý từng phần của chuỗi và biến một cách linh hoạt.

```javascript
function tagFunction(strings, ...values) { }
```

- strings: Mảng chứa các phần cố định của template literal
- values: Các giá trị nội suy (${...})

```javascript
function myTag(strings, ...values) {
  console.log("Chuỗi:", strings);
  console.log("Giá trị nội suy:", values);
}

function myTag2([first, ...strings], ...values) {
  console.log("first:", first);
  console.log("strings", strings);
  console.log("values", values);
}

const name = "Alice";
const myage = 25;

myTag`Tên: ${name}, Tuổi: ${myage}`;
/* Output:
Chuỗi: [ 'Tên: ', ', Tuổi: ', '' ]
Giá trị nội suy: [ 'Alice', 25 ]
*/

myTag2`Tên: ${name}, Tuổi: ${myage}`;
/* Output:
first: Tên:
strings [ ', Tuổi: ', '' ]
values [ 'Alice', 25 ]
*/
```

---
# Optional chaining

Optional Chaining (?.) là một toán tử an toàn giúp truy cập thuộc tính của đối tượng mà không gây lỗi nếu thuộc tính đó không tồn tại.

```javascript
let _person = { name: "Alice", address: { city: "Hanoi" } };
console.log(_person?.address?.city);  // "Hanoi"
console.log(_person?.job?.title);     // undefined (không lỗi)
```

---
# Function

```javascript
function nameFunction(para1, para2) {
    //code to be excuted
}
```
  
**Function Expressions**:

```javascript
const func = function (a, b) {return a * b};
```

---
# Object

Comparing two JavaScript objects always returns false.

```javascript
const car = new Object();
```

**Viết ngắn Object**:

```javascript
const name2 = "Alice";
const age2 = 25;

const person = { name2, age2 };  // Không cần viết `name: name`

console.log(person);  // { name: "Alice", age: 25 }
```

Các thuộc tính của một object có thể chứa nhiều kiểu dữ liệu khác nhau

```javascript
const car = {
    type:"Mercedes",
    model:"500",
    color:"white",
    year: 1900,
    info: function() {
        return this.type + " " + this.color;
    }
    
    // info() { // Định nghĩa phương thức đúng cách
    //     return this.type + " " + this.color;
    // }
    
    //Dùng hàm bên ngoài
    greet: greet,

};
```

Access object method, if you access without () it return function definition

```js
let nameCar = car.info();
```

Truy cập thuộc tính

```js
let age = car.year;
```

Cách mới để truy cập thuộc tính

```js
let colors = car["color"]; // = car.color
let x = "model"; let models = car[x]; // car.model
```

Add new method into object

```js
car.date = function() {
    return "this car is produced in " + this.year;
}
```

Adding new properties

```js
car.country = "Germany";
```

Delete properties

```js
delete car.model;
```

Object display

```js
let text = "";
for(let x in car) {
    text += car[x] + " ";
};
```

Lấy mảng chứa các giá trị của tất cả thuộc tính trong object

```js
const myCar = Object.values(car);
```

`Object.entries()`: chuyển đổi một object thành một mảng các cặp `[key, value]`.

  ```js
const user = { name: "John", age: 25, city: "New York" };
console.log(Object.entries(user));
  ```

Object constructor

```js
function Person(first, last, age, eye) {
    this.firstName = first;
    this.lastName = last;
    this.age = age;
    this.eyeColor = eye;
    //constructor function method
    this.fullName = function() {
        return this.firstName + " " + this.lastName;
    };
};
```

Instance (thể hiện) là một đối tượng (object) được tạo ra từ một class hoặc constructor function.

```js
const myFather = new Person("John", "Doe", 50, "blue");
const myMother = new Person("Sally", "Rally", 48, "green");
const mySister = new Person("Anna", "Rally", 18, "green");
```

Add a new property

```js
Person.prototype.nationality = "English";
```

  Adding a new method

```js
//The new method will be added to myMother. Not to any other Person Objects.
myMother.changeName = function (name) {
    this.lastName = name;
}
```

Adding a new method must be done to the constructor function prototype:

```js
Person.prototype.changeName = function (name) {
    this.lastName = name;
}
```
  
---
# String

```ad-note

Strings created with single or double quotes works the same.
Can use quotes inside a string, as long as they don't match the quotes surrounding the string
```

**template strings:** allow single and double quotes inside a string, allow variables,expressions in strings

```js
let text1 = `He's often called "Johnny"`;
let firstName = "John";
let lastName = "Doe";
```

**Chuỗi nâng cao (template literals)**

```javascript
// dùng `` --> không cần ghép chuỗi bằng dấu +
const name1 = "Alice";
const age1 = 25;

console.log(`${greet("Alice")}, my name is ${name1} and I am ${age1} years old.`);
```

`.At() -- []`

If no character is found, [ ] returns undefined, while `charAt()` returns an empty string.
It is read only. `str[0] = "A"` gives no error (but does not work!) 

**Extracting string parts, end element is not included**

```js
slice(start, end)
substring(start, end)
substr(start, length)
```

  **Includes(word, startPosition)**

```js
const title = `i am using Javascript`;
console.log(title.includes('using',3));
```

---
# Array

```ad-note

An array declared with const must be initialized when it is declared.
Array with const not allow to redeclare in the same scope
Array Elements Can Be Objects
The difference between arrays and object: array use numbered indexers, object use named indexers
```

```js
const cars = ["Saab", "Volvo", "BMW"];
```

**Changing an Array Element**

```js
cars[0] = "Opel";
```
  
**Converting an Array to a String**

```js
let stringCar = cars.toString();
```
  
**Looping array element:**

```js
const fruits = ["Banana", "Orange", "Apple", "Mango"];

let _text = "<ul>";
fruits.forEach(myFunction);
text += "</ul>";

function myFunction(value) {
  _text += "<li>" + value + "</li>";
}
```
  
- full version:

```js
function myFunction(value, index, array) {
	_text += "<li>" + value + "</li>";
}
```

- Finally:

```js
document.getElementById("demo").innerHTML = _text;
```

**Adding Array Elements**

```js
cars.push("Ferrari");
cars[cars.length] = "Bulgati";
```

**Array Methods**

```
.join():  joins all array elements into a string.

.pop(): remove the last element from a array

.shift(): removes the first array element and "shifts" all other elements to a lower index.

.unshift(---): adds a new element to an array (at the beginning), and "unshifts" older elements:
```

**Changing element**

```js
cars[1] = "Toyota";
```

**concat()**: creates a new array by merging (concatenating) existing arrays:

```js
const newArray = array1.concat(array2, array3);
```

**copyWithin(to):** method copies array elements to another position in an array:

```js
indexOf(---) / lastIndexOf(---)
.includes(---)
```


```js
find(): returns the value of the first array element that passes a test function.

findIndex(): returns the index of the first array element that passes a test function.

findLast()

findLastIndex()
```

  
```js
const numbers = [4, 9, 16, 25, 29];
let first = numbers.find(myFunction);
let firstIndex = numbers.findIndex(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}
```


```js
sort(), toSorted(), reverse(), toReversed(): string
numeric sort: .sort(function(a, b){return a - b});
```


**map():** 
- creates a new array by performing a function on each array element.
- not execute the function for array elements without values.
- not change the original array.

```js
const numbers1 = [45, 4, 9, 16, 25];
const numbers2 = numbers1.map(myFunction);

function myFunction(value, index, array) {
  return value * 2;
}
```

**flat():** tạo ra mảng mới, biến mảng lồng nhau thành mảng phẳng hơn

```js
array.flat([depth])
```

- depth là độ sâu mà bạn muốn "làm phẳng".
- Mặc định depth = 1 (tức là làm phẳng 1 cấp).

```js
const arr = [1, 2, [3, 4], [5, [6, 7]]];
const flat1 = arr.flat(); // làm phẳng 1 cấp
console.log(flat1); // [1, 2, 3, 4, 5, [6, 7]]

const flat2 = arr.flat(2);
console.log(flat2); // [1, 2, 3, 4, 5, 6, 7]
```

**flatMap():**  là sự kết hợp giữa .map() và .flat(1) -> Biến đổi mảng (map), rồi làm phẳng (flatten) một cấp độ duy nhất (depth = 1).

```js
array.flatMap(callback)
```

- callback là hàm bạn dùng để xử lý từng phần tử.
- Mỗi phần tử trong callback có thể trả về một mảng, và
- .flatMap() sẽ gộp tất cả lại thành một mảng phẳng 1 cấp.

```js
const arrs = [1, 2, 3];
const result = arrs.flatMap((n) => [n, n * 2]);
console.log(result); // map => [[1,2],[2,4],[3,6]] => flatten => [1,2,2,4,3,6]
```

**filter():** creates a new array with array elements that pass a test.

```js
const numbers3 = [45, 4, 9, 16, 25];
const over18 = numbers.filter(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}
```

**reduce():** 

- runs a function on each array element to produce (reduce it to) a single value.
- works from left-to-right in the array
- not reduce the original array.
- The total (the initial value / previously returned value)
- can accept an initial value
- reduceRight() works from right-to-left in the array.

```js
let sum = numbers.reduce(myFunction);
let _sum = numbers.reduce(myFunction, 100); //total = 100

function myFunction(total, value, index, array) {
  return total + value;
}
```

**every():** checks if all array values pass a test.
**some():** checks if some array values pass a test.

```js
let allOver18 = numbers.every(myFunction);
let someOver18 = numbers.some(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}
```

Một mảng có thể chứa nhiều kiểu dữ liệu khác nhau, bao gồm số, chuỗi, đối tượng, mảng con, boolean, null, undefined, v.v.

```js
const mixedArray = [42, "hello", { id: 1, name: "Alice" }, [1, 2, 3], true, null];
```

**Includes(value, startPosition):** kiểm tra xem có 1 giá trị trong mảng không

```js
const Arrs = ['java', 'php', 'c#'];
console.log(Arrs.includes('php'));
```

---
# Data type

In JavaScript, a primitive value is a single value with no properties or methods.
JavaScript has 7 primitive data types:

- string
- number
- boolean
- bigint
- symbol
- null
- undefined

```js
typeof "John"         // Returns string
typeof ("John"+"Doe") // Returns string
typeof 3.14           // Returns number
typeof 33             // Returns number
typeof NaN            // Returns "number"
typeof (33 + 66)      // Returns number
typeof true           // Returns boolean
typeof false          // Returns boolean
typeof 1234n          // Returns bigint
typeof Symbol()       // Returns symbol
typeof x              // Returns undefined

typeof {}              // Returns "object"
typeof []              // Returns "object"

typeof null           // Returns object

typeof {name:'John'}   // Returns object
typeof [1,2,3,4]       // Returns object
typeof new Map()       // Returns object
typeof new Set()       // Returns object

typeof function (){}   // Returns function
```

Instanceof operator returns true if an object is an instance of a specified object type:

```js
const f = ["apples", "bananas", "oranges"];
(f instanceof Array);
```

---
# Convert data type

```js
Number()      //Returns a number, converted from its argument
parseFloat()  //Parses a string and returns a floating point number
parseInt()    //Parses a string and returns an integer
```

**Convert to number**

```js
Number("3.14")
Number(Math.PI)
Number(" ")
Number("")
```

**These will not convert:**

```js
Number("99 88")
Number("John")
```
  
Convert number to string

```js
String(x)        
String(123)      
String(100 + 23)  

x.toString()
(123).toString()
(100 + 23).toString()
```

---
# Built-in function

 * Alert
 * console
 * confirm
 * prompt
 * set timeout
 * set interval

---
# DOM

**DOM (Document Object Model)** là mô hình đối tượng tài liệu, đại diện cho trang web dưới dạng **cấu trúc cây** mà JavaScript có thể truy cập và thay đổi.

Nói cách khác, khi trình duyệt tải một trang web, nó tạo ra một mô hình DOM cho trang đó. JavaScript có thể sử dụng **DOM API** để đọc và thay đổi nội dung, cấu trúc hoặc kiểu dáng của trang.

Khi trình duyệt nhận được mã HTML, nó sẽ:

1. **Phân tích cú pháp HTML** → Xây dựng cây DOM.
    
2. **Phân tích CSS** → Áp dụng CSS vào DOM để tạo cây Render.
    
3. **Kết hợp với JavaScript** → JavaScript có thể sử dụng DOM API để thao tác với trang web.

---
## Các loại DOM

DOM có ba thành phần chính:
### **a) Nodes (Nút)**

- Trong **DOM**, **Node (nút)** là **đơn vị cơ bản** của cây tài liệu HTML. Mỗi phần của trang web (thẻ, văn bản, thuộc tính, comment, v.v.) đều là một **node**.
    
- Có các loại nút:
    
    - **Element node**: Đại diện cho một thẻ HTML. Ví dụ: `<p>`, `<div>`, `<h1>`,...
        
    - **Text node**: Chứa nội dung văn bản bên trong một phần tử.
        
    - **Attribute node**: Đại diện cho thuộc tính của phần tử HTML. Ví dụ: `id="demo"`, `class="box"`, `href="..."`.
	    
    - **Comment Node**: 
	    
    - **Document Node**: Đại diện cho **toàn bộ tài liệu HTML**

⚠️ **Lưu ý:** Trình duyệt hiện đại không còn coi thuộc tính là một node riêng biệt. Thay vào đó, bạn có thể truy cập qua `.getAttribute()`, `.setAttribute()`.

---
**Node properties** to navigate between nodes with JavaScript:
- parentNode
	
- childNodes[nodenumber]
	
- firstChild
	
- lastChild
	
- nextSibling
	
- previousSibling

**ClassList properties**: cho phép **thêm, xóa, kiểm tra và thay đổi các class**

```javascript
// // Thêm 1 class mà không ghi đè như khi dùng ClassName
document.getElementById("myText").classList.add("highlight"); 
```

---

```html
<p class="text">Hello</p>
```

- `<p>` là một **Element Node**
    
- `"Hello"` là một **Text Node**
    
- `class="text"` là một **Attribute Node**

---
### **b) Properties & Methods (Thuộc tính & Phương thức)**

DOM cung cấp nhiều **thuộc tính & phương thức** để tương tác với phần tử.

```javascript
// getElementById is a method, while innerHTML is a property.
document.getElementById("id").innerHTML = "Hello World!";
```

### **c) Events (Sự kiện)**

DOM cho phép JavaScript lắng nghe sự kiện như **click, input, submit** để làm cho trang web tương tác hơn.

```javascript
document.getElementById("title").addEventListener("click", function() {
    alert("Bạn vừa nhấp vào tiêu đề!");
});
```

---
## **DOM có thể làm gì?**

✅ **Truy xuất phần tử HTML**  
✅ **Thay đổi nội dung hoặc thuộc tính của phần tử**  
✅ **Thêm hoặc xóa phần tử HTML**  
✅ **Xử lý sự kiện (click, input, submit,...)**  
✅ **Thay đổi CSS động**

---
## HTML DOM

**HTML DOM (Document Object Model)** là một mô hình lập trình đại diện cho trang web dưới dạng **cây cấu trúc**. Nó cho phép JavaScript truy cập, thay đổi nội dung, cấu trúc và kiểu dáng của trang web một cách linh hoạt.

Khi trình duyệt tải một trang web, nó sẽ phân tích (parse) mã HTML và tạo ra một **mô hình cây DOM**. Trong đó:
- Mỗi **thẻ HTML** là một **node** (nút).
    
- Mỗi **thuộc tính** của thẻ là một **attribute node**.
    
- Nội dung văn bản bên trong thẻ là một **text node**.

![[Pasted image 20260317213400.png]]

**Ví dụ**:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Trang Web</title>
</head>
<body>
    <h1 id="title">Chào mừng!</h1>
    <p class="text">Đây là một đoạn văn.</p>
</body>
</html>
```

Sẽ được trình duyệt chuyển thành **cấu trúc DOM** như sau:

```html
Document
 ├── <html>
 │   ├── <head>
 │   │   └── <title> → "Trang Web"
 │   ├── <body>
 │   │   ├── <h1 id="title"> → "Chào mừng!"
 │   │   └── <p class="text"> → "Đây là một đoạn văn."
```

---
##  DOM Document Object

Trong **DOM**, `document` là **đối tượng gốc** đại diện cho toàn bộ tài liệu HTML đang được trình duyệt tải.

Nó cung cấp nhiều phương thức và thuộc tính để truy cập, thay đổi nội dung, cấu trúc của trang web.

Ví dụ: document.URL, document.title, document.cookie, document.head, document.body, document.getElementById(), ...

---
## **HTMLCollection**

**HTMLCollection** là một tập hợp các phần tử HTML (Element Node), được trả về từ các phương thức như:  
🔹 `document.getElementsByTagName()`  
🔹 `document.getElementsByClassName()`  
🔹 `document.forms`, `document.images`, `document.links`, v.v.

📌 **Đặc điểm của HTMLCollection**: ✅ Chỉ chứa các **Element Node** (không bao gồm Text Node, Comment Node).  
✅ **Không phải mảng**, nhưng có thể truy cập bằng chỉ mục (`index`).  
✅ **Không thể sử dụng `.forEach()` trực tiếp**.  
✅ **Tự động cập nhật** nếu DOM thay đổi.

---
## NodeList

**NodeList** là một danh sách chứa **các node** (có thể bao gồm Element Node, Text Node, Comment Node).  
Được trả về từ các phương thức như:  
🔹 `document.querySelectorAll()`  
🔹 `childNodes`

📌 **Đặc điểm của NodeList**: ✅ **Có thể chứa Text Node, Comment Node** (nếu dùng `childNodes`).  
✅ **Có thể sử dụng `.forEach()`**.  
✅ **Không tự động cập nhật** khi DOM thay đổi (ngoại trừ NodeList trả về từ `childNodes`).  
✅ **Có thể truy cập bằng chỉ mục (`index`)**.

| Thuộc tính                        | `HTMLCollection`                                  | `NodeList`                                  |
|-----------------------------------|-------------------------------------------------|-------------------------------------------|
| Trả về từ                         | `getElementsByTagName()`, `getElementsByClassName()` | `querySelectorAll()`, `childNodes`       |
| Chứa Element Node                 | ✅ Có                                           | ✅ Có                                     |
| Chứa Text/Comment Node            | ❌ Không                                       | ✅ Có (với `childNodes`)                  |
| Truy cập bằng index               | ✅ Có                                           | ✅ Có                                     |
| Hỗ trợ `.forEach()`               | ❌ Không (phải chuyển thành mảng)              | ✅ Có                                     |
| Tự động cập nhật                   | ✅ Có                                           | ❌ Không (trừ `childNodes`)               |
🔹 **Dùng `HTMLCollection`** khi chỉ làm việc với phần tử HTML và muốn danh sách **tự động cập nhật**.  
🔹 **Dùng `NodeList`** khi cần dùng `.forEach()` để lặp qua danh sách.  
🔹 **Dùng `querySelectorAll()`** nếu chỉ cần một danh sách tĩnh, không cần tự động cập nhật.  
🔹 **Dùng `childNodes`** khi muốn lấy cả Text Node, Comment Node (hiếm khi cần).

---
## Find HTML elements

| Phương pháp                     | Trả về         | Hỗ trợ bộ chọn CSS | Khi nào dùng?                               |
| ------------------------------- | -------------- | ------------------ | ------------------------------------------- |
| document.getElementById         | Một phần tử    | ❌                  | Truy cập nhanh phần tử qua id.              |
| document.getElementsByClassName | HTMLCollection | ❌                  | Khi cần chọn nhiều phần tử có cùng class.   |
| document.getElementsByTagName   | HTMLCollection | ❌                  | Khi cần chọn nhiều phần tử với tên thẻ.     |
| document.querySelector          | Một phần tử    | ✅                  | Truy cập phần tử đầu tiên theo bộ chọn CSS. |
| document.querySelectorAll       | NodeList       | ✅                  | Truy cập tất cả phần tử theo bộ chọn CSS.   |


```javascript
// Finding HTML elements by id
const element = document.getElementById("id");
```

```javascript
// Finding HTML elements by tag name --> HTMLCollection
const b = document.getElementsByTagName("tag");

console.log(b[0]);
console.log(b.length);
```

```javascript
// Find all <p> elements inside "main"
const x = document.getElementById("main");
const y = x.getElementsByTagName("p");
```

```javascript
// Finding HTML elements by class name --> HTMLCollection
const a = document.getElementsByClassName("class");

console.log(a[1]);
console.log(a.length);
```

```javascript
// Finding HTML elements by CSS selectors --> NodeList
const c = document.querySelectorAll("p.intro"); // Trả về danh sách (NodeList) tất cả các phần tử
let title = document.querySelector("#title"); // Trả về phần tử đầu tiên
console.log(c[2]);
```

```javascript
// Finding HTML elements by HTML object collections
const d = document.forms["frm1"]; // lấy form có name là "frm1", nếu form có name là "frm1" là phần tử form đầu tiên thì ta có thể dùng như sau: const d = document.forms[0]

let text = "";
for (let i = 0; i < x.length; i++) {
  text += d.elements[i].value + "<br>"; //  d.elements: chứa tất cả các phần tử bên trong form
}
```

```javascript 
console.log(document.forms) // Trả về danh sách tất cả các <form> trong tài liệu.

console.log(document.images) // Trả về danh sách tất cả các thẻ <img> trong tài liệu.

console.log(document.links) // Chứa tất cả các thẻ <a> có thuộc tính href.
```

```javascript
console.log(document.forms[0]); // Truy cập form đầu tiên

console.log(document.images[0].src); // Lấy URL của ảnh đầu tiên

console.log(document.links[0].href); // Lấy URL của liên kết đầu tiên
```

---
## Changing HTML Content

```javascript
document.getElementById("p1").innerHTML = "New text!";
```

| Thuộc tính                          | `innerText` | `textContent` | `innerHTML`               |
| ----------------------------------- | ----------- | ------------- | ------------------------- |
| Lấy hoặc thay đổi nội dung văn bản  | ✅ Có        | ✅ Có          | ✅ Có (bao gồm cả mã HTML) |
| Lấy văn bản bị ẩn (`display: none`) | ❌ Không     | ✅ Có          | ❌ Không                   |
| Giữ nguyên khoảng trắng, xuống dòng | ❌ Không     | ✅ Có          | ❌ Không                   |
| Bao gồm thẻ HTML con                | ❌ Không     | ❌ Không       | ✅ Có                      |
| Có thể chỉnh sửa HTML               | ❌ Không     | ❌ Không       | ✅ Có                      |
| Dễ bị tấn công XSS                  | ❌ Không     | ❌ Không       | ⚠️ Có                     |

---
## Changing the Value of an Attribute

```javascript
// document.getElementById(id).attribute = new value
document.getElementById("myImage").src = "landscape.jpg";

// document.getElementById(id).setAttribure(attribute, value)
```

```javascript
//Never use document.write() after the document is loaded. It will overwrite the document.
document.write("hello");
```

---
## Changing HTML Style

```javascript
// document.getElementById(id).style.property = new style
document.getElementById("p2").style.color = "blue";
```

---
##  Create HTML element

```javascript
// Tạo một thẻ `<p>`
const para = document.createElement("p");

// Thêm text (có 2 cách)
// Cách 1: tạo text - thay thế nội dung hiện tại
para.innerText = "Đây là một đoạn văn mới!"; // Có thể bị XSS

// Cách 2: Chèn thêm text phía sau nội dung của thẻ sắp tạo
const node = document.createTextNode("This is new.");

para.appendChild(node);
```

```javascript
// Chèn vào trong thẻ có id là 'container'
document.getElementById("container").appendChild(para); // thêm vào cuối

document.getElementById("container").append(para); // Thêm vào cuối (nhanh hơn appendChild)

document.getElementById("container").prepend(para); // Thêm vào đầu (nhanh hơn appendChild)

document.body.appendChild(node); // Thêm vào body của page
```

```javascript
let container = document.getElementById("container");
let firstChild = container.firstChild; // Lấy phần tử con đầu tiên trong thẻ có id là containter

container.insertBefore(para, firstChild); // Chèn vào trước phần tử con đầu tiên
container.replaceChild(para, firstChild); // thay thế phần tử con đầu tiên
container.removeChild(firstChild); // Xóa phần tử con đầu tiên
```

---
## Removing Existing HTML Elements

```javascript
const elmnt = document.getElementById("p1");
elmnt.remove(); // xóa phần tử có id là "p1"
```

---
# Events

**Mouse Events**: click, dbclick, mousedown, mouseup,...
**Keyboard Events**: keydown, keyup, keypress
**Form Events**: submit, change, input, ...
**Element Events**: load, unload, error, resize, scrool
**Drag and Drop Events**:
**Touch**:

---
## onclick

```javascript title:index.js
<h2 onclick="this.innerHTML = 'Ooops!'">Click on this text!</h1>
```

```javascript
h2 onclick="changeText(this)">Click on this text!</h1>

function changeText(id) {
    id.innerHTML = "Ooops!";
}
```

```javascript
document.getElementById("myBtn").onclick = displayDate;
```

---
## onload - onunload 

This event are triggered when the user enters or leaves the page.
The onload and onunload events can be used to deal with cookies.

## oninput 

The oninput event is often to some action while the user input data.

## onchange 

used in combination with validation of input fields.

## onmouseover - onmouseout

## onmousedown - onmouseup

## onfocus

---
## EventListener

- The addEventListener() method attaches an event handler to the specified element.
- addEventListener được sử dụng để gắn một trình xử lý sự kiện vào một element
- The addEventListener() method attaches an event handler to an element without overwriting existing event handlers.
- You can add many event handlers to one element.
- You can add many event handlers of the same type to one element

```javascript
element.addEventListener(event, function, useCapture);

element.addEventListener(event, handler, options);
```

```ad-note
- **event**: Tên sự kiện (ví dụ: 'click', 'keydown').
- **handler**: Hàm xử lý sự kiện (không có ()).
- **options** (tuỳ chọn):
	- **capture**: true để sử dụng trong pha bắt (capturing), mặc định là false (pha nổi lên - bubbling).
	- **once**: true để sự kiện chỉ kích hoạt một lần.
	- **passive**: true để sự kiện không ngăn chặn hành vi mặc định (ví dụ: cuộn).

```

- The first parameter is the type of the event (like "click" or "mousedown" or any other HTML DOM Event.)
	
- The second parameter is the function we want to call when the event occurs.
	
- The third parameter is a boolean value specifying whether to use event **bubbling** or event **capturing**. This parameter is optional.

```javascript
const e = document.getElementById("myBtn");

e.addEventListener("click", function(){ alert("Hello World!"); });
e.removeEventListener("mousemove", myFunction);
```

Ví dụ: Cho 1 thẻ `<p>` bên trong thẻ `<div>`:

**Capturing Phase** (Giai đoạn bắt sự kiện - từ ngoài vào trong): 
- sự kiện của phần tử ngoài cùng sẽ được xử lý trước rồi mới đến phần tử bên trong

- sự kiện nhấp chuột của phần tử `<div>` sẽ được xử lý trước, sau đó là sự kiện nhấp chuột của phần tử `<p>`.

**Bubbling Phase** (Giai đoạn nổi bọt - từ trong ra ngoài): 
- sự kiện của phần tử ở bên trong được xử lý trước rồi đến phần tử ở bên ngoài

- sự kiện nhấp chuột của phần tử `<p> `được xử lý trước, sau đó đến sự kiện nhấp chuột của phần tử `<div>`.

Giá trị mặc định của tham số thứ ba là false - bubbling phase => true - capturing phase

Thay vì chỉ truyền true hoặc false, bạn có thể truyền một đối tượng với các thuộc tính nâng cao:

```javascript
e.addEventListener("click", handler, {
    capture: true,     // Tương đương với `useCapture`
    once: true,        // Xử lý sự kiện chỉ một lần, sau đó tự động remove
    passive: true      // Không chặn hành vi mặc định, hữu ích cho sự kiện scroll/touch
});
```

Để gỡ bỏ sự kiện, sử dụng phương thức `removeEventListener`.

```js
element.removeEventListener(event, handler, options);
```

- event và handler phải giống y như lúc sử dụng addEventListener.

```ad-caution
title: Lưu ý
Nếu sử dụng một hàm ẩn danh trong addEventListener,
bạn không thể xóa sự kiện, vì không có tham chiếu đến hàm.
Nếu có sử dụng options (ví dụ: capture), giá trị phải giống lúc thêm sự kiện.
```

```js
//Sai:
btn.addEventListener('click', function () {
  console.log('This cannot be removed.');
});

// Không thể xóa vì không có tham chiếu đến hàm
btn.removeEventListener('click', function () {
  console.log('This cannot be removed.');
});

//Đúng:
function handleClick() {
  console.log('This can be removed.');
}

btn.addEventListener('click', handleClick);
btn.removeEventListener('click', handleClick); // Được xóa thành công
```

Nếu sự kiện chỉ cần kích hoạt một lần, bạn có thể sử dụng tùy chọn { once: true } thay vì tự xóa thủ công.

```js
btn.addEventListener('click', () => {
  console.log('This will run only once');
}, { once: true });
```

Nếu cần truyền tham số, sử dụng hàm ẩn danh.

```js
btn.addEventListener('click', () => handleClick('Hello, world!'));
```

---
## preventDefault()

**Ngăn chặn hành động mặc định của trình duyệt** khi sự kiện xảy ra.

**Ví dụ: Ngăn chặn gửi form**

```javascript
document.getElementById("myForm").addEventListener("submit", function(event) {
        event.preventDefault(); // Ngăn chặn form gửi đi
        console.log("Form bị chặn không gửi!");
    });
```

---
## stopPropagation()

Ngăn chặn sự kiện tiếp tục lan truyền lên các phần tử cha (bubbling) hoặc xuống phần tử con (capturing).
Không ngăn chặn hành động mặc định của trình duyệt.

```javascript
document.getElementById("parent").addEventListener("click", function() {
        console.log("Sự kiện của PARENT!");
    });

    document.getElementById("child").addEventListener("click", function(event) {
        event.stopPropagation(); // Ngăn chặn sự kiện lan truyền lên #parent
        console.log("Sự kiện của CHILD!");
    });
```

---
# Date

Date objects are created with the `new Date()` constructor.

```js
const d = new Date();
const _d = new Date("2022-03-25");
```

```
new Date(milliseconds)
new Date(year,month)
new Date(year,month,day)
new Date(year,month,day,hours)
new Date(year,month,day,hours,minutes)
new Date(year,month,day,hours,minutes,seconds)
new Date(year,month,day,hours,minutes,seconds,ms)
```

**Get method**

- return local time

```
getFullYear()       # Get year as a four digit number (yyyy)

getMonth()          # Get month as a number (0-11)
getDate()           # Get day as a number (1-31)
getDay()            # Get weekday as a number (0-6)
getHours()          # Get hour (0-23)
getMinutes()        # Get minute (0-59)
getSeconds()        # Get second (0-59)
getMilliseconds()   # Get millisecond (0-999)

getTime()           # Get time (milliseconds since January 1, 1970)

Date.now()          # returns the number of milliseconds since January 1, 1970.

getTimezoneOffset() # method returns the difference (in minutes) between local time an UTC time
```

**Set method**

```
setDate()         # Set the day as a number (1-31)
setFullYear()     # Set the year (optionally month and day)
setHours()        # Set the hour (0-23)
setMilliseconds() # Set the milliseconds (0-999)
setMinutes()      # Set the minutes (0-59)
setMonth()        # Set the month (0-11)
setSeconds()      # Set the seconds (0-59)

setTime()         #Set the time (milliseconds since January 1, 1970)
```

---
# Math 

**Math Properties (Constants)**

```
Math.E        // returns Euler's number
Math.PI       // returns PI
Math.SQRT2    // returns the square root of 2
Math.SQRT1_2  // returns the square root of 1/2
Math.LN2      // returns the natural logarithm of 2
Math.LN10     // returns the natural logarithm of 10
Math.LOG2E    // returns base 2 logarithm of E
Math.LOG10E   // returns base 10 logarithm of E
```

**Math methods**

```
# Number to Integer

Math.round(x) # Returns x rounded to its nearest integer
Math.ceil(x)  # Returns x rounded up to its nearest integer
Math.floor(x) # Returns x rounded down to its nearest integer
Math.trunc(x) # Returns the integer part of x (new in ES6)
```

```
Math.sign(x)  # returns if x is negative, null or positive:
Math.pow(x, y)
Math.sqrt(x)
Math.abs(x)
```

```
Math.sin(x)   # returns the sine (a value between -1 and 1) of the angle x (given in radians).

Math.cos(x)   # returns the cosine (a value between -1 and 1) of the angle x (given in radians).
```
- if using degrees: Angle in radians = Angle in degrees x PI / 180.

```
Math.log(x)   # returns the natural logarithm of x.
Math.log2(x)  # returns the base 2 logarithm of x.
Math.log10(x) # returns the base 10 logarithm of x.
Math.min()
Math.max()
Math.random() # returns a random number between 0 (inclusive), and 1 (exclusive):
```

---
# Random

```js
// Returns a random integer from 0 to 9:
Math.floor(Math.random() * 10);

// Returns a random integer from 0 to 10:
Math.floor(Math.random() * 11);

// Returns a random integer from 0 to 99:
Math.floor(Math.random() * 100);

// Returns a random integer from 0 to 100:
Math.floor(Math.random() * 101);

// Returns a random integer from 1 to 10:
Math.floor(Math.random() * 10) + 1;

// Returns a random integer from 1 to 100:
Math.floor(Math.random() * 100) + 1;

//Function returns a random number between min (included) and max (excluded):
function getRndInteger(min, max) {
    return Math.floor(Math.random() * (max - min) ) + min;
}

//Function returns a random number between min and max (both included):
function getRndInteger(min, max) {
    return Math.floor(Math.random() * (max - min + 1) ) + min;
}
```

---
# Boolean function

```js
Boolean(x);
```

- Value = 0, empty string, NaN, null and undefined (not assigned) is false
- Comparing two JavaScript objects always return false

---
# Comparison operator

The `??` operator returns the first argument if it is not nullish (null or undefined). Otherwise it returns the second argument.

```js
let name = null;
let text = "missing";
let result = name ?? text;
```

The `?.` operator returns undefined if an object is undefined or null (instead of throwing an error).

```js
const car = {type:"Fiat", model:"500", color:"white"};
let _name = car?.name;
document.getElementById("demo").innerHTML = name;
```

---
# Loop statements

`for in` statement loops through the properties of an Object:
- Lấy các key của đối tượng (hoặc các chỉ số trong mảng, nếu là mảng).
- Dùng chủ yếu khi muốn truy cập tên thuộc tính của đối tượng, không phải giá trị.
- Không đảm bảo thứ tự khi lặp qua các thuộc tính trong đối tượng.

```js
for (let key in object) {
    // code block to be executed
    //key -- object[key]
}
```

We should not use `for in` with **array**. It's better to use a `for ()` loop, a `for of` loop, or `Array.forEach()` when looping a array
The JavaScript for of statement loops through the values of an iterable object.
It lets you loop over iterable data structures such as Arrays, Strings, Maps, NodeLists, and more
Lấy giá trị của các phần tử thay vì chỉ số hoặc thuộc tính.
Dùng khi bạn cần truy cập trực tiếp giá trị trong cấu trúc dữ liệu.

```js
for (variable of iterable) {
    // code block to be executed
}
```

---
# Iterables

An object becomes an iterator when it implements a next() method.

**Home Made Iterable**

```js
function myNumbers() {
  let n = 0;
  return {
    next: function () {
      n += 10;
      return { value: n, done: false };
    }
  };
}
```

- Thuộc tính **done**: false ở đây luôn cố định, nghĩa là iterable này không bao giờ "kết thúc".
- not support the JavaScript `for..of` statement.

**Create Iterable**

```js
const n = myNumbers();
n.next(); // Returns 10
n.next(); // Returns 20
n.next(); // Returns 30
```

**Create an Object**

```js
_myNumbers = {};
```

**Make it Iterable**

```js
_myNumbers[Symbol.iterator] = function () {
  let n = 0;
  done = false;
  return {
    next() {
      n += 10;
      if (n == 100) { done = true }
      return { value: n, done: done };
    }
  };
}

let t = ""
for (const num of _myNumbers) {
  t += num + "<br>"
}

document.getElementById("demo").innerHTML = t;
```

```js
let iterator = myNumbers[Symbol.iterator]();

let text = ""
while (true) {
  const result = iterator.next();
  if (result.done) break;
  text += result.value +"<br>";
}

document.getElementById("demo").innerHTML = text;
```

---
# Set

A JavaScript Set is a collection of unique values.
Each value can only occur once in a Set.
The values can be of any type, primitive values or objects.

**Create a Set**
- Passing an array to new Set()
- Create an empty set and use add() to add values
- If adding equal elements, only the first will be saved
- use for of to list all set elements
- set is object

```js
const letters = new Set(["a", "b", "c"]);
const _letters = new Set();
_letters.add("a");
_letters.add("b");
_letters.add("c");
```

**Set methods**

```js
has()     // returns true if a specified value exists in a set.

values()  //returns an Iterator object with the values in a Set:

keys()    //returns an Iterator object with the values in a Set:

entries() // returns an Iterator with [value,value] pairs from a Set.(A Set has no keys, so the entries() method returns [value,value].)
```

---
# Map

A **JavaScript Map** is an object that can store collections of key-value pairs, similar to a **dictionary** in other programming languages.

Maps differ from standard objects in that **keys can be of any data type**.

**Create a Map**
- Passing an Array to new Map()
- Create a Map and use Map.set()
- Maps are Objects
- size property returns the number of elements in a map

```js
const fruits = new Map([
  ["apples", 500],
  ["bananas", 300],
  ["oranges", 200]
]);

const _fruits = new Map();
```

**Set Map Values**

```js
_fruits.set("apples", 500);
_fruits.set("bananas", 300);
_fruits.set("oranges", 200);
```

**Map methods**

```js
// get(): gets the value of a key in a Map:
fruits.get("apples");    // Returns 500

// delete() method removes a map element:
fruits.delete("apples");

// The clear() method removes all the elements from a map
fruits.clear()

// has() method returns true if a key exists in a map:
fruits.has("apples");

entries() // method returns an iterator object with the [key,values] in a map

keys()    // method returns an iterator object with the keys in a map:

values()  // method returns an iterator object with the values in a map
```

**Objects as Keys**

```js
const apples = { name: 'Apples' };
const bananas = { name: 'Bananas' };
const oranges = { name: 'Oranges' };

const fr = new Map();
```

```js
// Add new Elements to the Map
fr.set(apples, 500);
fr.set(bananas, 300);
fr.set(oranges, 200);
```

- **Remember**: The key is an object (apples), not a string ("apples")

---
# Destructuring

Destructuring là một kỹ thuật giúp trích xuất giá trị từ mảng hoặc object và gán chúng vào biến một cách dễ dàng. Destructuring does not change the original object.

**Destructuring với object**

```js
const person = {
    firstName: "John",
    lastName: "Doe",
    age: 50
};
```

- Lấy giá trị từ object (2 cách):

```js
let [firstName, lastName] = person;
```

```js
let {firstName, lastName} = person;
```

- Đổi tên biến khi Destructuring:

```js
let {age: year}  = person; //alias từ age thành year
```

**Destrucuring with string**

```js
let name = "W3Schools";
let [a1, a2, a3, a4, a5] = name;
```

**Destrucuring with array**

```js
const fruits = ["Bananas", "Oranges", "Apples", "Mangos"];
let [fruit1, fruit2] = fruits;         //Bananas Oranges
let [fruit3,,,fruit4] = fruits;        //Bananas Mangos
let {[0]:fruit5 ,[1]:fruit6} = fruits; //Bananas Oranges
```

**The Rest Property**: store all remaining values into a new array

```js
const numbers = [10, 20, 30, 40, 50, 60, 70];
const [a,b, ...rest] = numbers; //a=10, b=20, rest = [30,40,50,60,70]
```

**Destructuring with Map**

```js
const _fruit = new Map([
  ["apples", 500],
  ["bananas", 300],
  ["oranges", 200]
]);

let text = "";
for (const [key, value] of _fruit) {
  text += key + " is " + value;
}
```

**Swapping JavaScript Variables**

```js
let _firstName = "John";
let _lastName = "Doe";

[_firstName, _lastName] = [_lastName, _firstName];
```

---
# Regular expression

```
# syntax
/<pattern>/<modifiers>;

# example
/w3schools/i;
```

The `search()` method searches a string for a specified value and returns the position of the match:

```js
let _text = "Visit W3Schools!";
let n = _text.search("W3Schools");
let _n = _text.search(/w3schools/i);
```

The `replace()` method replaces a specified value with another value in a string, returns a modified string where the pattern is replaced.

```js
let result = _text.replace("Microsoft", "W3Schools");
let _result = _text.replace(/microsoft/i, "W3Schools");
```

**Modifier**

```js
i //Perform case-insensitive matching
g //Perform a global match (find all)
m //Perform multiline matching  
d //Perform start and end matching (New in ES2022)
```

```js
result = _text.match(/Visit/g);
```

**Brackets are used to find a range of characters:**

```js
[abc]    // Find any of the characters between the brackets
[0 - 9]  // Find any of the digits between the brackets
(x | y)  // Find any of the alternatives separated with `|`
```

```js
result = _text.match(/[h]/g);
```

**Metacharacters are characters with a special meaning:**

```js
\d         //Find a digit  
\s         //Find a whitespace character
\b         //Find a match at the beginning of a word like this: `\bWORD`, or at the end of a word like this: `WORD\b ` 
\uxxxx     //Find the Unicode character specified by the hexadecimal number xxxx
```

```js
result = _text.match(/\d/g);
```

`test()`: It searches a string for a pattern, and returns true or false, depending on the result.

```
const pattern = /e/;
pattern.test("The best things in life are free!");
```

`exec()`:  searches a string for a specified pattern, and returns the found text as an object. If no match is found, it returns an empty (null) object.

```js
const obj = /e/.exec("The best things in life are free!");
document.getElementById("demo").innerHTML =
  "Found " + obj[0] + " in position " + obj.index + " in the text: " + obj.input;
```

---
# Try...catch

```js
try {
  //Block of code to try
}
catch (err) {
  //Block of code to handle errors
}
finally {
  //Block of code to be executed regardless of the try / catch result
}

//The throw Statement  
throw "Too big";    // throw a text
throw 500;          // throw a number
throw new Error('') //tạo ra một đối tượng lỗi có thể debug tốt hơn.
```

---
# Hoisting

- Hoisting is **JavaScript's default behavior** of moving all declarations to the top of the current scope (to the top of the current script or the current function).
- JavaScript only hoists declarations, not initializations.
- Variables defined with `let` and `const` are hoisted to the top of the block, but not initialized.
- Meaning: The block of code is aware of the variable, but it cannot be used until it has been declared.
==> Declare Your Variables At the Top !

Tuy nhiên, cách hoạt động khác nhau tùy loại khai báo:
- Với `var`: Được hoisting và khởi tạo giá trị `undefined`.
- với `let` và `const`: Được hoisting nhưng chưa thể truy cập trước dòng khai báo, nếu dùng biến trước khi biến được khai báo, sẽ bị lỗi `ReferenceError` (biến đã tồn tại nhưng chưa được khởi tạo giá trị)

---
# Strict mode

- `use strict` defines that JavaScript code should be executed in "strict mode".
- With strict mode, you can not, for example, use undeclared variables.
- It helps you to write cleaner code, like preventing you from using undeclared variables.

---
# Arrow functions

Allow us to write shorter function syntax

```js
//Before Arrow:
let hello = function () {
  return "Hello World!";
}
```

```js
//With Arrow Function:
hello = () => {
  return "Hello World!";
}

let myFunction = (a, b) => a * b;
```

If the function has only one statement, and the statement returns a value, you can remove the brackets and the return keyword:

```js
hello = () => "Hello World!";
```

if you have only one parameter, you can:

```js
hello = val => "Hello " + val;
```

---
# Class

A JavaScript class is not an object.

```js
class Car {
  constructor(name, year) {
    this.name = name;
    this.year = year;
  }

  age() {
    const date = new Date();
    return date.getFullYear() - this.year;
  }
}

const myCar1 = new Car("Ford", 2014);
const myCar2 = new Car("Audi", 2019);

let y = myCar1.age();
```

---
# JSON

JSON is a format for storing and transporting data.
JSON is often used when data is sent from a server to a web page.

```json
// JSON Object
{"firstName":"John", "lastName":"Doe"}

// JSON Array
"employees":[
  {"firstName":"John", "lastName":"Doe"},
  {"firstName":"Anna", "lastName":"Smith"},
  {"firstName":"Peter", "lastName":"Jones"}
]
```

**Parse: JSON string--> Javascript types**

- Lưu ý: Chuỗi JSON phải có dấu "" xung quanh key và value dạng string, Không thể parse undefined hoặc function

```js
const _jsonString = '{"name":"Alice","age":25,"city":"New York"}';
const _user = JSON.parse(_jsonString);
```

**Stringify: Javascript types --> JSON string**

- Lưu ý: `JSON.stringify()` không hỗ trợ các kiểu dữ liệu như undefined, function, hoặc Symbol

```js
const user = { name: "Alice", age: 25, city: "New York" };
const jsonString = JSON.stringify(user);
```

---
# Callback

- Callback là một hàm được truyền như một đối số vào một hàm khác và được thực thi sau khi hàm chứa nó hoàn thành công việc của mình.
- Callback thường được sử dụng để xử lý tác vụ bất đồng bộ như đọc file, gọi API, hoặc xử lý sự kiện.
- Khi một hàm nhận một callback function, nó có thể gọi hàm đó vào một thời điểm nào đó trong tương lai, thay vì ngay lập tức.

```js
function sayHello(name, callback) {
  console.log("Xin chào " + name);
  callback();
  console.log("Chờ")
}

function done() {
  setTimeout(function () {
    console.log("Chạy sau 2 giây");
  }, 2000);
  console.log("Đã hoàn thành!");
}

sayHello("Minh", done);
```

- Hàm `sayHello` nhận một tên và một hàm callback làm tham số.
- Khi gọi `sayHello("Minh", done)`, nó in "Xin chào Minh" trước.
- Sau đó, nó gọi `callback()`, tức là thực thi hàm `done`, và in ra dòng "Đã hoàn thành!".

Callback được sử dụng rộng rãi trong các tác vụ bất đồng bộ, chẳng hạn như xử lý file, gọi API hoặc **setTimeout**.

```js
console.log("Bắt đầu");

setTimeout(function() {
    console.log("Chạy sau 2 giây");
}, 2000);

console.log("Kết thúc");
```

- "Bắt đầu" in ra trước.
- setTimeout hẹn sau 2 giây mới chạy callback function.
- "Kết thúc" in ra ngay lập tức vì JavaScript không chờ setTimeout xong.
- Sau 2 giây, "Chạy sau 2 giây" mới được in ra.
- ⮕ JavaScript không đợi tác vụ bất đồng bộ hoàn thành mà tiếp tục chạy các dòng code tiếp theo.

```ad-note

**Callback Hell:** Khi sử dụng callback lồng nhau, code có thể trở nên khó đọc và bảo trì.
```

---
# Promise

Promise là một đối tượng trong JavaScript dùng để xử lý các tác vụ bất đồng bộ (asynchronous).
Khi gọi một hàm trả về Promise, nó có thể ở một trong ba trạng thái:
- **Pending** (Chờ xử lý) – Đang thực thi, chưa có kết quả.
- **Fulfilled** (Hoàn thành) – Thành công, có kết quả trả về.
- **Rejected** (Thất bại) – Có lỗi xảy ra.

```js
const myPromise = new Promise((resolve, reject) => {
    // Xử lý bất đồng bộ
    let success = true;
    setTimeout(() => {
      if (success) {
        resolve("✅ Thành công!"); // Gọi resolve khi thành công
      } else {
        reject("❌ Lỗi xảy ra!"); // Gọi reject khi có lỗi
      }
    }, 2000);
  });
//   resolve(value): Gọi khi thành công (trả về dữ liệu).
//   reject(error): Gọi khi thất bại (trả về lỗi).
```

```js
myPromise
  .then(result => {
    console.log("✅ Kết quả:", result);
  })
  .catch(error => {
    console.error("❌ Lỗi:", error);
  })
  .finally(() => {
    console.log("⏳ Hoàn thành!");
  });

// .then(result => {...}): Nhận dữ liệu khi thành công (từ resolve).
// .catch(error => {...}): Nhận lỗi khi thất bại (từ reject).
// .finally(() => {...}): Luôn chạy dù thành công hay thất bại.
```

- Lưu ý:**resolve()** và **reject()** sẽ dừng Promise => đoạn code sau 2 hàm đó ko thực hiện

Dùng `Promise.race()` nếu bạn muốn lấy kết quả từ promise chạy nhanh nhất:

```js
const fastTask = new Promise(resolve => setTimeout(() => resolve("⚡ Nhiệm vụ nhanh"), 1000));
const slowTask = new Promise(resolve => setTimeout(() => resolve("🐢 Nhiệm vụ chậm"), 3000));

Promise.race([fastTask, slowTask])
  .then(result => console.log("🎯 Kết quả nhanh nhất:", result))
  .catch(error => console.error("❌ Lỗi:", error));
```

```js  
function checkNumber(num) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (num % 2 === 0) {
                resolve(`${num} là số chẵn`);
            } else {
                reject(`${num} là số lẻ`);
            }
        }, 1000);
    });
}

checkNumber(4)
    .then((message) => console.log("✅", message))
    .catch((error) => console.error("❌", error));

checkNumber(5)
    .then((message) => console.log("✅", message))
    .catch((error) => console.error("❌", error));
```

**Xử lý nhiều Promise bằng `.then()`**: Nếu có nhiều tác vụ cần thực hiện tuần tự, ta có thể dùng .then() để xử lý nối tiếp nhau
⮕ Ưu điểm: Giúp tránh lồng nhau quá sâu như khi dùng callback.

```js
function task1() {
    return new Promise((resolve) => {
        setTimeout(() => {
            console.log("✔ Task 1 hoàn thành");
            resolve();
        }, 1000);
    });
}

function task2() {
    return new Promise((resolve) => {
        setTimeout(() => {
            console.log("✔ Task 2 hoàn thành");
            resolve();
        }, 1000);
    });
}

task1()
    .then(task2)
    .then(() => console.log("🎉 Tất cả tác vụ hoàn thành!"));
```

```js  
const myTask = new Promise((resolve) => {
  resolve();
});

myTask
  .then(() => {
      const data = 1;
      console.log(data);
      return data;
  })
  .then((data) => {
      return new Promise((resolve) => {
          console.log(`Đợi 3 giây`);
          setTimeout(() => resolve(data + 1), 3000);
      });
  })
  .then((data) => console.log(data));
```

**Xử lý nhiều Promise song song**: Nếu muốn thực thi nhiều tác vụ cùng lúc và đợi tất cả hoàn thành, dùng `Promise.all()`:

```js 
let promise1 = new Promise((resolve) => setTimeout(() => resolve("🏆 Nhiệm vụ 1"), 2000));
let promise2 = new Promise((resolve) => setTimeout(() => resolve("🚀 Nhiệm vụ 2"), 1000));

Promise.all([promise1, promise2])
    .then((results) => console.log("Kết quả:", results))
    .catch((error) => console.error("Lỗi:", error));
```

⮕ Lưu ý: Nếu một Promise thất bại, `Promise.all()` sẽ thất bại ngay lập tức.
Nếu muốn lấy kết quả của tất cả Promise (dù có lỗi), dùng `Promise.allSettled()`:

```js
Promise.allSettled([
    Promise.resolve("✅ Thành công"),
    Promise.reject("❌ Lỗi xảy ra"),
]).then((results) => console.log(results));
```

```ad-caution
title: Lưu ý
Không quên dùng **.catch()** hoặc **try...catch**
Nếu một Promise bị lỗi nhưng không có **.catch()**, chương trình sẽ dừng lại.
Không lồng Promise không cần thiết
Dùng **Promise.all()** cẩn thận

```

---
# Async - Await

- **async/await** là cách viết code bất đồng bộ (asynchronous) dễ hiểu hơn so với `Promise.then()` và callback
- **async**: Dùng để khai báo một hàm bất đồng bộ (trả về Promise).
- **await**: Dùng để chờ một Promise hoàn thành trước khi tiếp tục thực thi.

Một hàm có từ khóa async luôn trả về một Promise.

```js
async function sayHello() {
    return "Hello, world!"; 
    // tương đương với : return Promise.resolve("Hello!");
}

sayHello().then(console.log); // Output: "Hello, world!"
```

Dùng **await** Để Đợi Promise hoàn thành. Khi gọi một Promise bên trong **async function**, ta có thể dùng **await** để đợi nó hoàn thành.

```js
async function getData() {
    let result = await new Promise(resolve => setTimeout(() => resolve("Dữ liệu đã tải!"), 2000));
    console.log(result);
}

getData(); // ⏳ Đợi 2 giây rồi in: "Dữ liệu đã tải!"
```

```ad-attention
title: Lưu ý

- ❌ `forEach` KHÔNG chờ **await** -> "Hoàn thành!" có thể in trước khi vòng lặp kết thúc.
- ✅ Dùng `for...of` Để Chạy Đúng Cách
```

---
# Timeout

```js
setTimeout(callback, delay, param1, param2, ...);
```

- **callback**: Hàm sẽ chạy sau thời gian delay.
- **delay**: Thời gian chờ (tính bằng milliseconds).
- **param1, param2, ...**: (Tùy chọn) Các tham số truyền vào callback.

```js
function sayHello(name) {
    console.log(`Hello, ${name}!`);
}
setTimeout(sayHello, 1500, "Alice");
```

```js
//Dừng thực thi một setTimeout với clearTimeout
let timeoutID = setTimeout(() => {
    console.log("Câu này sẽ không được in ra!");
}, 3000);

clearTimeout(timeoutID); // Hủy `setTimeout`
```

**setInterval**: chạy lặp lại sau 1 thời gian

```js
setInterval(callback, delay, param1, param2, ...);
```

---
# File Path

```js
const path = require('path');
const filePath = '/home/user/docs/file.txt';

//path.basename() – Lấy tên file từ đường dẫn
console.log(path.basename(filePath)); // "file.txt"

//path.dirname() – Lấy thư mục cha của file
console.log(path.dirname('/home/user/docs/file.txt')); // "/home/user/docs"

//path.extname() – Lấy phần mở rộng của file
console.log(path.extname('/home/user/docs/file.txt')); // ".txt"

//path.join() – Nối các phần của đường dẫn
const fullPath = path.join('/home', 'user', 'docs', 'file.txt');
console.log(fullPath); // "/home/user/docs/file.txt"

//path.resolve() – Tạo đường dẫn tuyệt đối từ đường dẫn tương đối
console.log(path.resolve('file.txt')); // "/absolute/path/to/current/dir/file.txt"

// path.parse() – Phân tích đường dẫn thành object, trả về 1 object
const parsed = path.parse('/home/user/docs/file.txt');
console.log(parsed);

//Trong Node.js, __dirname là một biến toàn cục (global variable) chứa đường dẫn tuyệt đối (absolute path) đến thư mục hiện tại chứa file đang chạy
console.log(__dirname);
```

---
# Import & Export modules

Trong Node.js, có hai cách để import và export module:
- **CommonJS** (`module.exports` và `require()`) – Dùng trong Node.js truyền thống.
- **ES6 Modules** (`export` và `import`) – Dùng trong các môi trường hiện đại như trình duyệt hoặc trong Node.js (cần khai báo `type: "module"` trong file **package.json**).

Ưu điểm của **CommonJS**:
- Hoạt động mặc định trong Node.js.
- Không cần cấu hình thêm.
Nhược điểm: Đồng bộ (synchronous), không tối ưu cho trình duyệt.

Ưu điểm của **ES6 Modules**:
- Hỗ trợ bất đồng bộ (asynchronous).
- Tương thích với trình duyệt.
- Cú pháp chuẩn, có thể dùng trong TypeScript.
Nhược điểm: Không hỗ trợ trong Node.js nếu không bật type: "module" trong package.json.

Dùng để chia code thành các module dễ quản lý và tái sử dụng.
Giúp tổ chức code tốt hơn bằng cách tách các chức năng riêng biệt.

Có 2 hệ thống module trong JavaScript:
- CommonJS (require và module.exports): Dùng trong Node.js.
- ES Module (import và export): Dùng trong trình duyệt & Node.js (khi bật type: "module" trong package.json).

Khi dùng require('') thì nó sẽ chạy toàn bộ file được require.
Nếu bạn định nghĩa một hàm rồi export, thì hàm đó sẽ không chạy ngay lập tức mà chỉ cung cấp hàm để gọi sau này và sẽ chạy khi đc gọi.

Khi nào dùng require() (CommonJS) và khi nào dùng import (ES6 Modules)?
- Viết Node.js truyền thống ==> require()
- Viết Node.js hiện đại (ESM) ==> import
- Viết React / Vue / Frontend ==> import
- Dùng thư viện CJS cũ ==> require() (hoặc cách workaround với import)
- Dùng `dirname`, `__filename` trong Node ==> Dễ hơn khi dùng với require()

---
## CommonJS

**Import**

dùng `require('')` để import

**Export**

`module.exports = value` ==> Xuất một giá trị duy nhất (biến, hàm, class, object...)

`module.exports = { key1, key2 }`==> Xuất nhiều giá trị bằng object.


---
## ES6 Modules

**Default Exports**: Mỗi file chỉ có một export default. Khi file khác import, có thể đổi tên tùy ý.

```js title:math.js
// Xuất mặc định một hàm
export default function add(a, b) {
    return a + b;
}
```

```js title:app.js
import add from "./math.js"; // Tên tùy ý

console.log(add(5, 3)); // 8
```

**Named Exports**: Có thể xuất nhiều giá trị từ một file. Khi import, phải dùng đúng tên hoặc liệt kê trong `{}`.

```js title:math.js
// Cách 1
export function add(a, b) {
    return a + b;
}
export function subtract(a, b) {
    return a - b;
}
  
// Cách 2
const _name = "Jesse";
const age = 40;
export {name, age};
```

```js title:app.js
import { add, subtract } from "./math.js"; // Phải dùng đúng tên
console.log(add(10, 4)); // 14
console.log(subtract(10, 4)); // 6

//Import với tên khác (as)
import { add as plus } from "./math.js";
console.log(plus(7, 3)); // 10

//Import tất cả (*)
import * as math from "./math.js";
console.log(math.add(8, 2)); // 10
console.log(math.subtract(8, 2)); // 6
```

---
# Fetch

fetch() là một hàm có sẵn trong JavaScript (từ ES6),là một API JavaScript dùng để gửi HTTP request (GET, POST, PUT, DELETE,...) đến một server và nhận phản hồi. Nó được xây dựng trên Promise (trả về 1 promise), giúp xử lý bất đồng bộ dễ dàng hơn so với XMLHttpRequest.

👉 Nếu chỉ cần gọi API đơn giản, fetch() là đủ. Nhưng nếu dự án phức tạp hơn (cần timeout, bắt lỗi tự động), thì axios là lựa chọn tốt hơn.

fetch() chủ yếu được dùng trong frontend (trình duyệt). Nó giúp giao tiếp với backend, lấy dữ liệu về hiển thị cho người dùng. Không cần reload trang, giúp web “mượt” hơn (AJAX-style).

  
Backend không dùng fetch() trực tiếp (vì nó là API của trình duyệt). Backend dùng các thư viện như axios, node-fetch, hoặc http, để gửi request nếu cần gọi API khác.

```js
fetch(url, options)
    .then(response => response.json()) // Chuyển response thành JSON
    .then(data => console.log(data))   // Xử lý dữ liệu
    .catch(error => console.error('Lỗi:', error)); // Xử lý lỗi
```

- **url**: Địa chỉ API cần gọi.
- **options** (tùy chọn): Chứa thông tin như method, headers, body,...

```js
//POST request (Gửi dữ liệu lên server)
fetch('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  headers: {
      'Content-Type': 'application/json'
  },
  body: JSON.stringify({
      title: 'Lập trình Fetch API',
      body: 'Học cách sử dụng Fetch API trong JavaScript',
      userId: 1
  })
})
.then(response => response.json())
.then(data => console.log('Thành công:', data))
.catch(error => console.error('Lỗi:', error));
```

Lý do dùng .json(): 
- response không phải là một chuỗi JSON, mà là một Response object.
- response.json() là phương thức bất đồng bộ trả về một Promise chứa dữ liệu JSON, tự động đọc response.body và parse JSON.
- JSON.parse() chỉ có thể xử lý chuỗi JSON, nhưng response lại là một object.

```js
//Sử dụng async/await thay vì .then()
async function fetchData() {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/posts/1');
    if (!response.ok) throw new Error(`Lỗi HTTP: ${response.status}`);
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error('Lỗi:', error);
  }
}

fetchData();
```

```js
function getCourse(callback) {
  fetch(api)
    .then(response => response.json())
    .then(callback)
}
  
function renderCourse(course) {
  return `<h1>${course}</h1>`;
}

getCourse(renderCourse);
```

- `then(response => response.json())`: trả về 1 promise chứa dữ liệu JSON
- `then(callback)`: vì **response.json()** đã trả về dữ liệu JSON sau khi parse nên nó sẽ tự động truyền vào callback vì vậy không cần phải ghi là **callback(data)**

---
# Closure

**Closure** (bao đóng) là cơ chế cho phép một hàm bên trong (inner function) **ghi nhớ và truy cập được các biến thuộc phạm vi (scope) của hàm bên ngoài (outer function)**, ngay cả khi hàm bên ngoài đó đã thực thi xong và kết thúc.

Xét ví dụ:

```js
function counter() { 
    let count = 0; // Biến nằm trong phạm vi của hàm cha
	// Hàm con được trả về
    return function increment() {
        count++;
        console.log(count);
    };
}

const counter1 = counter(); // hàm counter() chạy xong và kết thúc tại đây

counter1(); // 1
counter1(); // 2, không phải 1
counter1(); // 3, không phải 1
```


- Thông thường, bạn có thể nghĩ rằng biến `count` sẽ bị giải phóng vì function `counter()` đã kết thúc.
- Nhưng không phải vậy. Function `increment` vẫn giữ quyền truy cập đến biến `count` thông qua Closure.