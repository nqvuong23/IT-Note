- **React** là một thư viện JavaScript dùng để xây dựng giao diện người dùng.
    
- **React** thường được sử dụng để phát triển các ứng dụng đơn trang (SPA).
    
- **React** cho phép tạo các **thành phần UI** có thể tái sử dụng.
	
- React giúp cập nhật UI theo dữ liệu mới mà **không cần tải lại trang**.
    
- **React** tạo ra **Virtual DOM** để tối ưu hiệu suất.
    
- **React** đôi khi được coi là một framework frontend, do **Facebook** phát triển.

---
# Tính năng mới của React

🔥 **Concurrent Mode** → Giúp React xử lý UI mượt mà hơn, không bị đơ.  
🔥 **Suspense** → Giúp React dễ dàng hiển thị "loading" khi tải dữ liệu.  
🔥 **Automatic Batching** → Giúp tối ưu hiệu suất bằng cách giảm số lần render không cần thiết.

---
## Concurrent Mode (Chế độ đồng thời)

🚀 **Mục đích**: Giúp React xử lý nhiều tác vụ UI **mượt mà hơn**, không làm đơ giao diện khi có nhiều công việc nặng.

🔹 **Trước đây (React cũ – đồng bộ)**

- Khi React render một component lớn, UI có thể bị **đơ** vì nó xử lý mọi thứ một cách **đồng bộ** (blocking).
    
- Nếu bạn có một danh sách lớn và đang nhập liệu vào input, UI có thể bị lag.

🔹 **Bây giờ (Concurrent Mode – bất đồng bộ)**

- React **chia nhỏ** công việc ra và ưu tiên những phần quan trọng trước.
    
- Ví dụ: Nếu bạn nhập liệu vào ô tìm kiếm, React sẽ hiển thị chữ bạn nhập trước, sau đó mới update danh sách kết quả.

## Suspense (Chờ dữ liệu tải về)

🚀 **Mục đích**: Giúp React hiển thị **Loading UI** khi dữ liệu chưa sẵn sàng.

🔹 **Trước đây**

- Khi lấy dữ liệu từ API, bạn phải dùng `useEffect()` và state để xử lý trạng thái tải.

🔹 **Bây giờ (với Suspense)**

- React tự động quản lý trạng thái tải mà không cần xử lý phức tạp.
    
- Hữu ích khi kết hợp với React Server Components, GraphQL, và Lazy Loading.

Ví dụ khi dùng Lazy Loading Component

✅ Nếu component chưa được tải, React sẽ hiển thị `"Đang tải..."` trước.  
✅ Khi component tải xong, React sẽ thay thế nó vào giao diện.

## Automatic Batching (Gộp nhiều cập nhật vào một lần render)

🚀 **Mục đích**: Giảm số lần render không cần thiết, tăng hiệu suất.

🔹 **Trước đây**

- Khi có nhiều `setState()`, mỗi lần cập nhật sẽ trigger **một lần render riêng biệt**.

🔹 **Bây giờ**

- React sẽ tự động **gom tất cả cập nhật vào một lần render** nếu có thể.

# So sánh 

**Kết luận:**

- Nếu chỉ cần **giao diện tĩnh, ít thay đổi**, **CSS thuần** là đủ.
    
- Nếu muốn **UI linh hoạt, dễ mở rộng, có tương tác động**, **React + CSS** là lựa chọn tốt hơn.
	
- Khi làm web truyền thống với **HTML + CSS + JavaScript thuần**, quản lý UI lớn rất khó khăn. React giúp **chia nhỏ UI thành các component**, mỗi component quản lý một phần HTML của riêng nó.
## **CSS**
### ✔ **Ưu điểm**

✅ **Đơn giản, dễ học**:

- Chỉ cần viết file `.css` và liên kết vào HTML.
    
- Không cần cài đặt hay học thêm thư viện phức tạp.

✅ **Tải nhanh, hiệu suất tốt**:

- Trình duyệt chỉ cần tải CSS một lần mà không cần xử lý JavaScript phức tạp.

✅ **Dễ tương thích**:

- Hỗ trợ tốt trên hầu hết các trình duyệt mà không cần cấu hình thêm.

### ❌ **Nhược điểm**

❌ **Khó quản lý khi dự án lớn**:

- Dễ bị trùng lặp CSS, khó tổ chức class và duy trì.
    
- Không có hệ thống module hóa, gây xung đột giữa các file CSS lớn.

❌ **Khó tái sử dụng**:

- Không có component, phải copy-paste code nhiều lần.

❌ **Không linh hoạt, ít tương tác động**:

- Muốn cập nhật UI phải dùng JavaScript thêm, không có cơ chế cập nhật UI tự động.

## React + CSS

### ✔ **Ưu điểm**

✅ **Tái sử dụng component**:

- UI được chia nhỏ thành các **component** riêng biệt, giúp code dễ bảo trì.
    
- Có thể dùng lại component ở nhiều nơi mà không cần viết lại CSS.

✅ **UI động và cập nhật nhanh hơn**:

- React sử dụng **Virtual DOM**, chỉ cập nhật phần cần thiết thay vì tải lại toàn bộ trang.
    
- Kết hợp tốt với **state**, giúp giao diện thay đổi theo dữ liệu mà không cần can thiệp nhiều vào DOM.

✅ **Có thể sử dụng nhiều cách để viết CSS**:

- CSS thuần (`.css` file).
    
- **CSS Modules** (để tránh trùng lặp class).
    
- **Styled-components** hoặc **Tailwind CSS** để viết CSS nhanh hơn trong JS.

✅ **Dễ mở rộng với thư viện UI**:

- Có thể tích hợp với **Material-UI, Ant Design, Bootstrap**, giúp thiết kế UI đẹp hơn.

### ❌ **Nhược điểm**

❌ **Phức tạp hơn so với CSS thuần**:

- Cần biết **JavaScript, JSX, component-based development**.
    
- Phải cài đặt môi trường với **Node.js, npm/yarn**.

❌ **Hiệu suất thấp hơn nếu không tối ưu**:

- Dùng React cần thêm một lớp xử lý JavaScript, nên nếu không tối ưu, React có thể chạy chậm hơn so với HTML + CSS thuần.

❌ **Cần trình duyệt hỗ trợ JavaScript**:

- Nếu người dùng tắt JavaScript, React không thể hoạt động.

# React - DOM

**React DOM (React Document Object Model)** là một thư viện cung cấp các phương thức giúp **React** tương tác với **DOM của trình duyệt**. Nó là cầu nối giữa **React components** và **cấu trúc HTML thực tế trên trang web**.

**Cách hoạt động**

- React không cập nhật trực tiếp **DOM thật (Real DOM)** mà thay vào đó sử dụng **Virtual DOM**.
    
- Khi dữ liệu thay đổi, React **so sánh Virtual DOM với phiên bản cũ** và chỉ cập nhật những phần cần thiết trên Real DOM.
	
- Khi Virtual DOM đã xác định phần cần cập nhật, **React DOM sẽ thực hiện thay đổi trên Real DOM**
    
- Điều này giúp **tăng hiệu suất**, vì việc thao tác Real DOM trực tiếp rất chậm.


# **Phân biệt `react` và `react-dom` trong React**

Trong React, có hai thư viện chính:

1. **`react`** – Chứa core của React (tạo component, quản lý state, hooks, v.v.).
	
    - Cung cấp **các API chính** để tạo component, hooks, state management, context, v.v.
	- Không liên quan trực tiếp đến việc hiển thị UI, chỉ định nghĩa logic và cấu trúc component.
	
2. **`react-dom`** – Dùng để render component lên trình duyệt hoặc môi trường khác.
	
	- Cung cấp phương thức để **render component React vào DOM thật**.
	- Giúp React **tương tác với trình duyệt** hoặc môi trường khác như server (SSR).
	- Khi muốn **hiển thị component React trên trang web**.

| Thuộc tính          | `react`                                                | `react-dom`                                                |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------------------- |
| **Chức năng chính** | Cung cấp core API của React (component, state, hooks)  | Render component lên trình duyệt hoặc môi trường khác      |
| **Quản lý UI?**     | ❌ Không render UI, chỉ định nghĩa logic                | ✅ Dùng để hiển thị UI                                      |
| **Cách sử dụng?**   | Dùng trong mọi component                               | Dùng một lần trong file gốc (index.js/main.js)             |
| **Ví dụ API chính** | `useState`, `useEffect`, `createContext`, `useReducer` | `ReactDOM.createRoot().render()`, `ReactDOM.hydrateRoot()` |
# Virtual DOM

**Virtual DOM (VDOM)** là một bản sao **ảo** của **DOM thật (Real DOM)**, được React dùng để **tăng tốc hiệu suất** cập nhật giao diện.

**Cách hoạt động của Virtual DOM**

1. **React tạo ra một bản sao của DOM thật**, gọi là **Virtual DOM**.
    
2. Khi có thay đổi, React **không cập nhật ngay lập tức Real DOM**, mà:
    
    - So sánh (diff) **Virtual DOM mới** với **Virtual DOM cũ**.
        
    - Tìm ra **những thay đổi cần thiết**.
        
    - Chỉ cập nhật **phần thay đổi** trên Real DOM, thay vì cập nhật toàn bộ trang.
        
3. Điều này giúp **giảm số lần thao tác trên Real DOM**, giúp web chạy nhanh hơn.

| **Đặc điểm**       | **Virtual DOM**                                                     | **React DOM**                                                     |
| ------------------ | ------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **Bản chất**       | Là một bản sao ảo của DOM thật, lưu trong bộ nhớ                    | Là thư viện giúp React cập nhật Real DOM                          |
| **Chức năng**      | Giúp tối ưu hiệu suất, so sánh sự thay đổi trước khi cập nhật       | Render component lên trình duyệt (Real DOM)                       |
| **Cách hoạt động** | So sánh (diffing) Virtual DOM cũ và mới, rồi cập nhật phần thay đổi | Thực hiện thay đổi trên Real DOM dựa trên kết quả của Virtual DOM |
| **Hiệu suất**      | Nhanh hơn do không thao tác trực tiếp lên Real DOM                  | Chậm hơn vì thao tác trực tiếp trên Real DOM                      |
|                    |                                                                     |                                                                   |
Thay vì thay đổi trực tiếp trên **DOM thật** (rất chậm), React sử dụng **Virtual DOM** để:

- So sánh trạng thái cũ & mới.
    
- Chỉ cập nhật **phần cần thiết**, giúp trang chạy nhanh hơn.

# SPA/MPA

### **SPA (Single Page Application) - Ứng dụng trang đơn**

- SPA chỉ tải **một trang HTML duy nhất** và sử dụng **JavaScript** (thường là React, Vue, Angular) để thay đổi nội dung trang mà không cần tải lại trang từ server.
    
- Khi người dùng chuyển trang, chỉ phần dữ liệu cần thiết được cập nhật, giúp **tốc độ nhanh hơn** và **trải nghiệm mượt mà**.
    
- SPA giao tiếp với backend chủ yếu qua **API (RESTful API hoặc GraphQL)**.

🔹 **Ưu điểm:**

- Trải nghiệm người dùng tốt hơn, không cần tải lại trang.
    
- Giảm tải cho server vì chỉ gửi dữ liệu cần thiết.
    
- Dễ phát triển ứng dụng di động (có thể tái sử dụng API).
    

🔹 **Nhược điểm:**

- **SEO kém** (trừ khi có SSR – Server Side Rendering).
    
- **Tải lần đầu lâu** vì cần tải cả ứng dụng JavaScript.
    
- Không hỗ trợ tốt nếu người dùng tắt JavaScript.

### **MPA (Multi-Page Application) - Ứng dụng nhiều trang**

- Mỗi lần người dùng chuyển trang, trình duyệt sẽ tải lại **một trang HTML mới từ server**.
    
- Các trang thường được tạo từ server-side rendering (SSR) bằng PHP, Ruby on Rails, hoặc backend kết hợp với template engine như Handlebars (Express.js), EJS.
    

🔹 **Ưu điểm:**

- **Hỗ trợ SEO tốt** vì mỗi trang có URL riêng và được server render.
    
- Dễ quản lý trên các hệ thống lớn (như website tin tức, thương mại điện tử).
    
- Bảo mật tốt hơn vì không lộ logic phía client.
    

🔹 **Nhược điểm:**

- Trải nghiệm chậm hơn vì phải tải lại trang.
    
- Giao tiếp client-server tốn tài nguyên hơn vì nhiều request.


- **SPA**: Nếu bạn làm **web app** có nhiều tương tác (Dashboard, Admin Panel, Social Media).
    
- **MPA**: Nếu bạn làm **website nhiều nội dung** (Blog, Báo chí, Thương mại điện tử).

# Thêm React vào HTML

Thêm script vào thẻ head
This way of using React can be OK for testing purposes, but for production you will need to set up a **React environment**.

```html
<head>
    <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  </head>
```

---
# Mount Component trong React là gì

🔹 **Mount (Gắn vào DOM)** là giai đoạn đầu tiên trong vòng đời của một component React, khi component **được tạo ra và hiển thị lần đầu tiên** trên giao diện.

**Khi nào một component được mount?**

✅ Khi component **được render lần đầu tiên** vào cây DOM, ví dụ:

- Khi trang web load lần đầu.
    
- Khi component con xuất hiện do thay đổi state/props.


**Khi nào component bị Unmount?**

Component sẽ bị **gỡ khỏi DOM (unmount)** khi:

- Chuyển sang trang khác (với React Router).
    
- Component cha không render nó nữa.

---
# Re-render trong React

## 1. **Re-render trong React là gì?**

Re-render (tái render) là quá trình React vẽ lại giao diện của một component khi có sự thay đổi về **state**, **props**, hoặc **context**. Điều này giúp giao diện luôn hiển thị đúng dữ liệu mới nhất.

## 2. **Re-render là tốt hay xấu?**

- **Tốt**: React cần re-render để cập nhật UI khi dữ liệu thay đổi.
    
- **Xấu**: Nếu re-render xảy ra quá nhiều lần hoặc không cần thiết, hiệu suất có thể bị ảnh hưởng.

## 3. **Khi nào một component bị re-render?**

Component sẽ bị re-render nếu:

- **State của nó thay đổi** (`useState`).
    
- **Props nhận từ component cha thay đổi**.
    
- **Context mà nó đang sử dụng thay đổi** (`useContext`).
    
- **Component cha re-render thì con cũng có thể bị re-render**.
    
- **Force update bằng `setState({})` hoặc `useReducer`**.

## 4. **Tác động của re-render đến hiệu suất**

- **Tốt nếu cần thiết**: UI cập nhật đúng dữ liệu.
    
- **Xấu nếu không cần thiết**: Gây lag, giảm hiệu suất (nhất là với component phức tạp).

## 5. **Cách tối ưu re-render**

- **Sử dụng `React.memo()`**: Ngăn component re-render nếu props không thay đổi.
    
- **Dùng `useCallback()`**: Ngăn hàm bị tạo lại không cần thiết.
    
- **Dùng `useMemo()`**: Tránh tính toán lại giá trị tốn kém.
    
- **Chia nhỏ component**: Để tránh re-render toàn bộ UI.

---
# React render HTML

Trong React, **render ra HTML** là quá trình hiển thị giao diện người dùng (UI) trên trình duyệt.

Nhưng trình duyệt **chỉ hiểu HTML**, nên React cần **chuyển đổi (render)** từ JSX/Component thành HTML để hiển thị trên trang web.

React sử dụng **JSX (JavaScript XML)**, một cú pháp đặc biệt giúp viết UI trông giống HTML nhưng thực chất lại là **JavaScript**. Vì trình duyệt **không hiểu JSX**, React cần **chuyển JSX thành HTML** trước khi hiển thị lên trang.

React không chỉ render HTML một lần mà còn **cập nhật giao diện khi dữ liệu thay đổi**. Điều này giúp web **tương tác động**, không cần tải lại trang.

**React không cần reload toàn bộ trang, chỉ cập nhật phần thay đổi**.

**React phân tích JSX** → **Chuyển thành JavaScript** → **Tạo HTML và chèn vào DOM**.

React renders HTML to the web page by using a function called `createRoot()` and its method `render()`.

## createRoot() (React 18 - Hiện tại)

The `createRoot()` function takes one argument, an HTML element.

The purpose of the function is to define the HTML element where a React component should be displayed.

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<App />);
```

- **`ReactDOM.createRoot(root)`** tạo một **gốc React** để quản lý toàn bộ UI trong `#root`.
- `#root` thẻ chứa toàn bộ nội dung trang web

## render() (React 17 - Cũ)

The `render()` method is then called to define the React component that should be rendered.

# JSX

JSX stands for JavaScript XML.

JSX allows us to write HTML easily in React.

JSX allows us to write HTML elements in JavaScript and place them in the DOM without any `createElement()`  and/or `appendChild()` methods.

JSX converts HTML tags into react elements.

JSX is an extension of the JavaScript language based on ES6, and is translated into regular JavaScript at runtime.

JSX chỉ _trông giống_ HTML, nhưng thực chất là JavaScript.

## So sánh

**Dùng JS thuần**

```jsx
const element = React.createElement("h1", null, "Xin chào, React!");
```

**Dùng JSX --> giúp code dễ đọc hơn và gần giống với HTML.**

```jsx
const myElement = <h1>I Love JSX!</h1>;

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(myElement);
```

To write HTML on multiple lines, put the HTML inside parentheses:

```jsx
const myElement = (
  <ul>
    <li>Apples</li>
    <li>Bananas</li>
    <li>Cherries</li>
  </ul>
);
```

Lưu ý: nếu muốn viết nhiều hơn 1 thẻ thì phải để tất cả trong 1 thẻ duy nhất như thẻ `<div>`

```jsx
const myElement = (
  <div>
    <p>I am a paragraph.</p>
    <p>I am a paragraph too.</p>
  </div>
);
```

Bên cạnh đó để wrap nhiều dòng thì có thể sử dụng "fragment":  `<>...</>`

```jsx
const myElement = (
  <>
    <p>I am a paragraph.</p>
    <p>I am a paragraph too.</p>
  </>
);
```

## Biểu thức trong JSX

With JSX you can write expressions inside curly braces `{ }`.

```jsx
const name = "React";
const element = <h1>Chào mừng đến với {name}!</h1>;
```

## className

Thuộc tính `class` thường được sử dụng để tạo 1 selector nhưng vì JSX được render như javascript nên `class` được xem như một reserved word trong javascript => ko được phép dùng `class` thay vào đó là dùng thuộc tính `className` thay thế.

JSX solved this by using `className` instead. When JSX is rendered, it translates `className` attributes into `class` attributes.

```jsx
const myElement = <h1 className="myclass">Hello World</h1>;
```

# React Components

Components are like functions that return HTML elements.

**Component** trong React là các **khối xây dựng** để tạo giao diện.

Components are independent and reusable bits of code. They serve the same purpose as JavaScript functions, but work in isolation and return HTML.

Components come in two types, **Class components** and **Function components**

## Create Component

The component's name _MUST_ start with an upper case letter.

### Class Component

A class component must include the `extends React.Component` statement. This statement creates an inheritance to React.Component, and gives your component access to React.Component's functions.

The component also requires a `render()` method, this method returns HTML.

```jsx
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```

### Function Component

A Function component also returns HTML, and behaves much the same way as a Class component, but Function components can be written using much less code, are easier to understand

```jsx
function Car() {
  return <h2>Hi, I am a Car!</h2>;
}
```

## Rendering a Component

```jsx
function Car() {
  return <h2>Hi, I am a Car!</h2>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car />);
```

## Components in Components

```jsx
function Car() {
  return <h2>I am a Car!</h2>;
}

function Garage() {
  return (
    <>
	    <h1>Who lives in my Garage?</h1>
	    <Car />
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage />);
```

---
# Props

Components can be passed as `props`, which stands for properties.

Props are like function arguments, and you send them into the component as attributes.

Props are arguments passed into React components.

Props are passed to components via HTML attributes.


```jsx
function Car(props) {
  return <h2>I am a {props.color} Car!</h2>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car color="red"/>);
```

If sending with variable, put the variable name inside curly brackets:

```jsx
function Car(props) {
  return <h2>I am a { props.brand }!</h2>;
}

function Garage() {
  const carName = "Ford";
  return (
    <>
	    <h1>Who lives in my garage?</h1>
	    <Car brand={ carName } />
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage />);
```

Khi truyền nhiều props cùng lúc

```jsx
function UserInfo(props) {
  return (
    <div>
      <h2>Name: {props.name}</h2>
      <p>Age: {props.age}</p>
      <p>City: {props.city}</p>
    </div>
  );
}

function App() {
  return <UserInfo name="David" age={25} city="New York" />;
}
```

If sending with object:

```jsx
function Car(props) {
  return <h2>I am a { props.brand.model }!</h2>;
}

function Garage() {
  const carInfo = { name: "Ford", model: "Mustang" };
  return (
    <>
	    <h1>Who lives in my garage?</h1>
	    <Car brand={ carInfo } />
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage />);
```

**Default Props**

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

Welcome.defaultProps = {
  name: "Guest",
};
```

## Children Props

- `children` là **một props đặc biệt** trong React.
    
- Nó **tự động chứa** bất kỳ nội dung nào **nằm giữa** cặp thẻ **mở** và **đóng** của component.

👉 React **không cần bạn truyền thủ công** `children`, nó tự sinh ra nếu có nội dung bên trong.

**Component nhận children**

```jsx
function Wrapper({ children }) {
  return <div className="wrapper">{children}</div>;
}
```

**Cách dùng wrapper**

```jsx
<Wrapper>
  <h1>Hello World</h1>
  <p>This is inside Wrapper</p>
</Wrapper>
```

`children` có thể là:

| Loại                                  | Ví dụ                         |
| ------------------------------------- | ----------------------------- |
| Một React element                     | `<h1>Hello</h1>`              |
| Một chuỗi                             | `"Hello"`                     |
| Một số                                | `123`                         |
| Một mảng React elements               | `[<h1>Hi</h1>, <p>there</p>]` |
| Null hoặc undefined (nếu không có gì) | `null`                        |

---
# React Event

Just like HTML DOM events, React can perform actions based on user events.

React has the same events as HTML: click, change, mouseover etc.

## Adding Events

React events are written in camelCase syntax:

`onClick` instead of `onclick`.

React event handlers are written inside curly braces:

`onClick={shoot}`  instead of `onclick="shoot()"`.

```jsx
<button onClick={shoot}>Take the Shot!</button>
```

```jsx
function Football() {
  const shoot = () => {
    alert("Great Shot!");
  }

  return (
    <button onClick={shoot}>Take the shot!</button>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Football />);
```

## React Event Variable

Nếu muốn truyền tham số, dùng **arrow function** hoặc `.bind(this)`:

```jsx
function ButtonClick() {
  function handleClick(name) {
    alert(`Xin chào, ${name}!`);
  }

  return <button onClick={() => handleClick("React")}>Nhấn tôi</button>;
}
```

📌 **Không dùng `onClick={handleClick("React")}` vì nó sẽ chạy ngay lập tức.**


## React Event Object

```jsx
function Football() {
  const shoot = (a, b) => {
    alert(b.type);
		/*
		'b' represents the React event that triggered the function.
    In this case, the 'click' event
		*/
  }

  return (
    <button onClick={(event) => shoot("Goal!", event)}>Take the shot!</button>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Football />);
```

# React Conditions - if statements

React supports `if` statements, but not _inside_ JSX.

To be able to use conditional statements in JSX, you should put the `if` statements outside of the JSX, or you could use a ternary expression instead:

## Cách 1: Write `if` statements outside of the JSX code

```jsx
function Goal(props) {
  const isGoal = props.isGoal;
  if (isGoal) {
    return <MadeGoal/>;
  }
  return <MissedGoal/>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Goal isGoal={false} />);
```

## Cách 2: Use ternary expressions instead

```jsx
function Goal(props) {
  const isGoal = props.isGoal;
  return (
    <>
      { isGoal ? <MadeGoal/> : <MissedGoal/> }
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Goal isGoal={false} />);
```

## Cách 3: Logical `&&` Operator

If `cars.length > 0` is equates to true, the expression after `&&` will render.

```jsx
function Garage(props) {
  const cars = props.cars;
  return (
    <>
      <h1>Garage</h1>
      {cars.length > 0 &&
        <h2>
          You have {cars.length} cars in your garage.
        </h2>
      }
    </>
  );
}

const cars = ['Ford', 'BMW', 'Audi'];
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage cars={cars} />);
```

# React Lists

In React, you will render lists with some type of loop.

The JavaScript `map()` array method is generally the preferred method.

```jsx
function Car(props) {
  return <li>I am a { props.brand }</li>;
}

function Garage() {
  const cars = ['Ford', 'BMW', 'Audi'];
  return (
    <>
	    <h1>Who lives in my garage?</h1>
	    <ul>
        {cars.map((car) => <Car brand={car} />)}
      </ul>
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage />);

/*
If you run this example in your create-react-app,
you will receive a warning that there is no "key" provided for the list items.
*/
```

## Keys

Keys allow React to keep track of elements. This way, if an item is updated or removed, only that item will be re-rendered instead of the entire list.

React yêu cầu mỗi phần tử trong danh sách phải có một **`key` duy nhất** để giúp React xác định phần tử nào thay đổi, thêm hoặc xóa đi.

Keys need to be unique to each sibling. But they can be duplicated globally.

Generally, the key should be a unique ID assigned to each item. As a last resort, you can use the array index as a key.

**Tốt hơn:** Nếu mỗi mục có một ID riêng biệt từ database, hãy sử dụng ID thay vì index:

```jsx
function Car(props) {
  return <li key={ props.id }>I am a { props.brand }</li>;
}

function Garage() {
  const cars = [
    {id: 1, brand: 'Ford'},
    {id: 2, brand: 'BMW'},
    {id: 3, brand: 'Audi'}
  ];
  return (
    <>
	    <h1>Who lives in my garage?</h1>
	    <ul>
        {cars.map((car) => <Car key={car.id} brand={car.brand} />)}
      </ul>
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage />);
```

```jsx
function PlayerList() {
  const players = ["Messi", "Ronaldo", "Neymar", "Mbappe"];

  return (
    <ul>
      {players
		  .filter((player) => player.startsWith("M"))
		  .map((player, index) => (
			<li key={index}>{player}</li>
	  ))}
    </ul>
  );
}

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<PlayerList />);
```

- ✅ **Dùng `.filter()` để lọc danh sách trước khi render.**

# React Forms

## Adding Forms

```jsx
function MyForm() {
  return (
    <form>
      <label>Enter your name:
        <input type="text" />
      </label>
    </form>
  )
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<MyForm />);
```

# React Router

**React Router** là một thư viện giúp React quản lý điều hướng trong ứng dụng web. Nó cho phép bạn tạo các **Single Page Application (SPA)** có nhiều trang mà không cần tải lại toàn bộ trang.

Có 3 thành phần chính trong React Router:

- **BrowserRouter**: Quản lý lịch sử điều hướng dựa trên URL.
    
- **Routes**: Nhóm các route trong ứng dụng.
    
- **Route**: Định nghĩa từng đường dẫn (URL) và component tương ứng.

## Add React Router

To add React Router in your application, run this in the terminal from the root directory of the application

```
npm install react-router-dom
```

## Folder Structure

Within the `src` folder, we'll create a folder named `pages` with several files:

`src\pages\`:

- `Layout.js`
- `Home.js`
- `Blogs.js`
- `Contact.js`
- `NoPage.js`

Each file will contain a very basic React component.

## Basic Usage

Now we will use our Router in our `index.js` file.
Use React Router to route to pages based on URL:

```jsx
import ReactDOM from "react-dom/client";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./pages/Layout";
import Home from "./pages/Home";
import Blogs from "./pages/Blogs";
import Contact from "./pages/Contact";
import NoPage from "./pages/NoPage";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="blogs" element={<Blogs />} />
          <Route path="contact" element={<Contact />} />
          <Route path="*" element={<NoPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

We wrap our content first with `<BrowserRouter>`.

Then we define our `<Routes>`. An application can have multiple `<Routes>`. Our basic example only uses one.

`<Route>`s can be nested. The first `<Route>` has a path of `/` and renders the `Layout` component.

The nested `<Route>`s inherit and add to the parent route. So the `blogs` path is combined with the parent and becomes `/blogs`.

The `Home` component route does not have a path but has an `index` attribute. That specifies this route as the default route for the parent route, which is `/`.

Setting the `path` to `*` will act as a catch-all for any undefined URLs. This is great for a 404 error page.

## `<Outlet>` và `<Link>`

The `Layout` component has `<Outlet>` and `<Link>` elements.

The `<Outlet>` renders the current route selected.

`<Link>` is used to set the URL and keep track of browsing history.

Thay vì sử dụng thẻ `<a>`, bạn nên dùng `<Link>` để điều hướng mà không tải lại trang

Nếu dùng `<a>`, React sẽ tải lại trang, mất đi trải nghiệm SPA.

The "layout route" is a shared component that inserts common content on all pages, such as a navigation menu.

`Layout.js`

```jsx
import { Outlet, Link } from "react-router-dom";

const Layout = () => {
  return (
    <>
      <nav>
        <ul>
          <li>
            <Link to="/">Home</Link>
          </li>
          <li>
            <Link to="/blogs">Blogs</Link>
          </li>
          <li>
            <Link to="/contact">Contact</Link>
          </li>
        </ul>
      </nav>

      <Outlet /> {/* Hiển thị component con */}
    </>
  )
};

export default Layout;
```

`Home.js`

```jsx
const Home = () => {
  return <h1>Home</h1>;
};

export default Home;
```

`Blogs.js`

```jsx
const Blogs = () => {
  return <h1>Blog Articles</h1>;
};

export default Blogs;
```

## Dùng `useNavigate()`

Nếu muốn điều hướng trong code (ví dụ: sau khi đăng nhập), dùng `useNavigate`:

```jsx
import { useNavigate } from "react-router-dom";

function Login() {
  const navigate = useNavigate();

  const handleLogin = () => {
    // Xử lý đăng nhập
    navigate("/dashboard"); // Chuyển hướng sau khi đăng nhập thành công
  };

  return <button onClick={handleLogin}>Đăng nhập</button>;
}
```

## Route với Params & Query

### Route Params

- Dùng `:` để định nghĩa tham số trong đường dẫn:

```jsx
<Route path="/user/:id" element={<UserDetail />} />
```

- Lấy tham số bằng **`useParams()`**:

```jsx
import { useParams } from "react-router-dom";  
function UserDetail() {   
	const { id } = useParams();   
	return <h1>Thông tin người dùng: {id}</h1>; 
}
```

📌 **URL**: `http://localhost:3000/user/123` → Hiển thị: `Thông tin người dùng: 123`

### Query Params

Dùng `useSearchParams()` để lấy tham số trên URL:

**Ví dụ URL:**  `http://localhost:3000/search?query=react`

```jsx
import { useSearchParams } from "react-router-dom";

function SearchPage() {
  const [searchParams] = useSearchParams();
  const query = searchParams.get("query"); // Lấy giá trị "query"
  
  return <h1>Kết quả tìm kiếm: {query}</h1>;
}
```

## Bảo vệ Route (Protected Route)

Nếu có trang chỉ dành cho người đã đăng nhập, bạn có thể tạo **Protected Route**:

```jsx
import { Navigate } from "react-router-dom";

const ProtectedRoute = ({ user, children }) => {
  return user ? children : <Navigate to="/login" />;
};
```

```jsx
<Route path="/dashboard" element={<ProtectedRoute user={user}><Dashboard /></ProtectedRoute>} />
```

## Lazy Loading với React Router

Tải component khi cần thiết bằng `React.lazy()` giúp tối ưu hiệu suất:

```jsx
import { lazy, Suspense } from "react";
const Home = lazy(() => import("./pages/Home"));
const About = lazy(() => import("./pages/About"));

<Routes>
  <Route path="/" element={<Suspense fallback={<p>Loading...</p>}><Home /></Suspense>} />
  <Route path="/about" element={<Suspense fallback={<p>Loading...</p>}><About /></Suspense>} />
</Routes>
```

🔹 **Lợi ích:** Chỉ tải component khi cần, giúp trang load nhanh hơn.

---
# React Memo

`React.memo` là một **Higher Order Component (HOC)** trong React, dùng để **ghi nhớ (memoize)** một component **functional** và chỉ re-render khi props thay đổi.

➡ **Mục đích chính**: Giúp tối ưu hiệu suất bằng cách tránh re-render không cần thiết.

```jsx
import React from "react";

const MyComponent = ({ name }) => {
  console.log("Rendered:", name);
  return <p>Hello, {name}!</p>;
};

export default React.memo(MyComponent);
```

```jsx
import React, { useState } from "react";
import MyComponent from "./MyComponent";

const App = () => {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Increase {count}</button>
      <MyComponent name="Alice" />
    </div>
  );
};

export default App;
```

➡ **Kết quả**:

- Khi bấm nút, `count` thay đổi, nhưng **`MyComponent` không re-render** vì `name` không thay đổi.
    
- Nếu bỏ `React.memo`, `MyComponent` sẽ re-render mỗi khi `App` re-render.

**Khi nào React.memo hoạt động?**

🔹 **Component chỉ re-render khi props thay đổi**  
🔹 **Không hoạt động với state hoặc context thay đổi trong component cha**  
🔹 **Không ngăn chặn re-render khi prop là một object hoặc array thay đổi (dù giá trị không đổi)**

📌 Ví dụ lỗi phổ biến:

```jsx
const App = () => {   
	const user = { name: "Alice" }; // Object luôn tạo mới khi re-render 
	return <MyComponent user={user} />; 
};
```

🚨 `MyComponent` vẫn re-render vì `user` là một object mới mỗi lần `App` re-render.

✅ **Cách khắc phục với `useMemo**`:

```jsx
mport React, { useMemo } from "react";

const user = useMemo(() => ({ name: "Alice" }), []);
```

**Tùy chỉnh so sánh với React.memo**

Mặc định, `React.memo` sử dụng **shallow comparison** để kiểm tra props có thay đổi không. Nếu cần kiểm tra sâu hơn, ta có thể truyền một hàm so sánh tùy chỉnh:

```jsx
const MyComponent = React.memo(
  ({ user }) => {
    console.log("Rendered:", user);
    return <p>Hello, {user.name}!</p>;
  },
  (prevProps, nextProps) => {
    return prevProps.user.name === nextProps.user.name; // Chỉ re-render nếu user.name thay đổi
  }
);
```


🚫 **Không cần thiết cho component nhỏ, ít re-render**  
🚫 **Không có nhiều lợi ích nếu component con thường xuyên nhận props thay đổi**  
🚫 **Có thể làm code phức tạp hơn nếu dùng quá nhiều**

👉 **Dùng React.memo khi**:  
✅ Component tốn nhiều tài nguyên để re-render (VD: danh sách lớn, biểu đồ, hình ảnh)  
✅ Component nhận props ít thay đổi nhưng thường bị re-render do cha re-render

# React CSS Styling

## CSS Truyền Thống (CSS File)

Tạo file `style.css` rồi import vào component

```jsx
/* styles.css */
.container {
  background-color: lightblue;
  padding: 20px;
  text-align: center;
}
```


```jsx
import "./styles.css";

const App = () => {
  return <div className="container">Hello World</div>;
};

export default App;
```

✅ **Khi nào nên dùng?**

- Khi có nhiều styles dùng chung cho nhiều component.
    
- Khi làm việc với code cũ có sẵn CSS.

🚨 **Nhược điểm:**

- Dễ gặp tình trạng **CSS bị ghi đè (conflict styles)** khi dự án lớn.

---
## ## **CSS Modules (Scoped CSS)**

Mỗi component sẽ có CSS riêng, không ảnh hưởng đến component khác.

Tạo file `Button.module.css`

```jsx
/* Button.module.css */
.button {
  background-color: blue;
  color: white;
  padding: 10px;
  border-radius: 5px;
  cursor: pointer;
}
```

Import vào component:

```jsx
import styles from "./Button.module.css";

const Button = () => {
  return <button className={styles.button}>Click Me</button>;
};

export default Button;
```

✅ **Ưu điểm:**  
✔ CSS chỉ ảnh hưởng đến component dùng nó.  
✔ Tránh conflict giữa các styles.  
✔ Tối ưu hiệu suất vì React chỉ tải styles cần thiết.

🚨 **Nhược điểm:**

- Tên class sẽ bị đổi thành dạng hash (VD: `Button_button__3XGbf`).
    
- Không tiện khi cần viết global styles.

---
## ## **Inline Styles (CSS trong JSX)**

CSS được viết trực tiếp trong JSX dưới dạng object.

```jsx
const buttonStyle = {
  backgroundColor: "blue",
  color: "white",
  padding: "10px",
  borderRadius: "5px",
  cursor: "pointer",
};

const Button = () => {
  return <button style={buttonStyle}>Click Me</button>;
};

export default Button;
```

✅ **Ưu điểm:**  
✔ Không cần file CSS riêng.  
✔ Style động dựa trên state hoặc props.

🚨 **Nhược điểm:**

- Không hỗ trợ pseudo-classes (`:hover`, `:focus`, ...).
    
- Không thể dùng media queries.
    
- Code có thể trở nên rối nếu có quá nhiều styles.

---
## ## **Styled Components (CSS-in-JS)**

Là một thư viện cho phép viết CSS trực tiếp trong component bằng template literals.

**Cài đặt**

```
npm install styled-components
```

**Viết component:**

```jsx
import styled from "styled-components";

const Button = styled.button`
  background-color: blue;
  color: white;
  padding: 10px;
  border-radius: 5px;
  cursor: pointer;

  &:hover {
    background-color: darkblue;
  }
`;

const App = () => {
  return <Button>Click Me</Button>;
};

export default App;
```

✅ **Ưu điểm:**  
✔ CSS gắn liền với component, dễ quản lý.  
✔ Hỗ trợ pseudo-classes và media queries.  
✔ Hỗ trợ props để thay đổi styles linh hoạt.

🚨 **Nhược điểm:**

- Cần cài thư viện **styled-components**.
    
- Có thể làm tăng kích thước bundle nếu sử dụng nhiều.

---
## Tailwind CSS (Utility-First CSS)

Là một framework CSS giúp viết styles nhanh bằng cách sử dụng các class utility.

**Cài đặt:**

```jsx
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

**Cấu hình `tailwind.config.js`**

```jsx
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

**Import vào `index.css`**

```jsx
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**Dùng trong component:**

```jsx
const Button = () => {
  return <button className="bg-blue-500 text-white px-4 py-2 rounded">Click Me</button>;
};

export default Button;
```

✅ **Ưu điểm:**  
✔ Viết CSS nhanh gọn, không cần file CSS riêng.  
✔ Dễ dàng tùy chỉnh giao diện với class utility.  
✔ Hỗ trợ responsive, pseudo-classes, animation.

🚨 **Nhược điểm:**

- ClassName có thể rất dài, khó đọc với người mới.
    
- Cần học cú pháp của Tailwind.

---
🔥 **Nên chọn cách nào?**

| Phương pháp           | Khi nào nên dùng?                                        |
| --------------------- | -------------------------------------------------------- |
| **CSS truyền thống**  | Khi có nhiều styles chung cho toàn bộ dự án.             |
| **CSS Modules**       | Khi muốn tránh conflict styles giữa các component.       |
| **Inline Styles**     | Khi chỉ cần thay đổi style động đơn giản.                |
| **Styled Components** | Khi muốn viết CSS ngay trong component, có hỗ trợ theme. |
| **Tailwind CSS**      | Khi muốn viết UI nhanh với class utility.                |

🔹 **Dự án nhỏ:** CSS truyền thống hoặc CSS Modules.  
🔹 **Dự án lớn:** CSS Modules hoặc Styled Components.  
🔹 **Dự án UI động:** Styled Components hoặc Tailwind.

---
# React với Sass (SCSS) – Hướng dẫn chi tiết

**Sass (SCSS)** là một **preprocessor** giúp mở rộng khả năng của CSS với các tính năng như biến, mixins, nesting, v.v. Trong React, Sass giúp viết CSS gọn gàng, dễ quản lý và tái sử dụng.

React không hỗ trợ Sass mặc định, nên ta cần cài đặt bằng lệnh:

```
npm install sass
```

Sau khi cài đặt, React sẽ tự động biên dịch **`.scss`** thành **CSS**.

---
## **Cách sử dụng:**

**Import file SCSS vào component**

Tạo file **`styles.scss`** và viết CSS với Sass:

```jsx
// styles.scss
$primary-color: #3498db;

.container {
  background-color: $primary-color;
  padding: 20px;
  border-radius: 8px;

  h1 {
    color: white;
  }
}
```

**Dùng nó trong component React:**

```jsx
import React from "react";
import "./styles.scss";

const App = () => {
  return (
    <div className="container">
      <h1>React + Sass Styling</h1>
    </div>
  );
};

export default App;
```

➡ **React sẽ tự động biên dịch SCSS thành CSS.**

## **Sử dụng biến trong Sass**

Sass hỗ trợ biến giúp tái sử dụng giá trị dễ dàng:

```jsx
$main-color: #ff5733;
$spacing: 16px;

.button {
  background: $main-color;
  padding: $spacing;
  border-radius: 5px;
}
```

## **Mixins - Tái sử dụng CSS**

Mixins giúp viết lại các quy tắc CSS chung mà không lặp code:

```jsx
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

.box {
  width: 100px;
  height: 100px;
  background: blue;
  @include flex-center;
}
```

## Import nhiều file SCSS

📌 **Tạo thư mục `styles/` và các file sau**:

```jsx
styles/
├── _variables.scss
├── _mixins.scss
├── _buttons.scss
├── main.scss
```

📄 **_variables.scss**

```jsx
$primary-color: #1abc9c; $secondary-color: #2c3e50;
```

📄 **_mixins.scss**

```jsx
@mixin center {   
	display: flex;   
	align-items: center;   
	justify-content: center; 
}
```

📄 **_buttons.scss**

```jsx
@import "variables"; 
.button {   
	background: $primary-color;   
	padding: 10px;   
	border-radius: 5px; 
}
```

📄 **main.scss**

```jsx
@import "variables"; 
@import "mixins"; 
@import "buttons";  
body {   
	font-family: Arial, sans-serif; 
}
```

**Dùng trong React:**

```jsx
import React from "react";
import "./styles/main.scss";

const App = () => {
  return <button className="button">Click Me</button>;
};

export default App;
```

---
# Display JSON data from backend.

| Cách               | Khi nào dùng                                         |
| ------------------ | ---------------------------------------------------- |
| `useState + map()` | Phổ biến nhất, phù hợp với app nhỏ đến trung bình    |
| Redux/Zustand      | Khi nhiều component dùng chung data                  |
| React Query/SWR    | Khi cần cache, refetch, loading, error xử lý tự động |
| Không dùng state   | Chỉ dùng cho dữ liệu tĩnh hoặc mẫu thử               |