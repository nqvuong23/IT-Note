Hooks were added to React in version 16.8.

Hooks allow function components to have access to state and other React features. Because of this, class components are generally no longer needed.

Although Hooks generally replace class components, there are no plans to remove classes from React.

There are 3 rules for hooks:

- Hooks can only be called inside React function components.
- Hooks can only be called at the top level of a component.
- Hooks cannot be conditional

Hooks will not work in React class components.

If you have stateful logic that needs to be reused in several components, you can build your own custom Hooks.

| Hook          | Chức năng                                              |
| ------------- | ------------------------------------------------------ |
| `useState`    | Quản lý state trong function component                 |
| `useEffect`   | Xử lý side effects như API call, event listener        |
| `useContext`  | Truy cập Context API mà không cần props                |
| `useRef`      | Truy cập trực tiếp vào DOM hoặc lưu giá trị qua render |
| `useReducer`  | Quản lý state phức tạp hơn `useState`                  |
| `useMemo`     | Ghi nhớ giá trị để tối ưu hiệu suất                    |
| `useCallback` | Ghi nhớ hàm để tránh re-create không cần thiết         |

---
# Khái niệm `state`

State là một **đối tượng** chứa dữ liệu hoặc trạng thái của một component trong React. Khi **state thay đổi**, React sẽ **tự động re-render** component để hiển thị dữ liệu mới.

**Tại sao cần state?**

- State giúp component có thể **lưu trữ và quản lý dữ liệu động**.
    
- Khi state thay đổi, giao diện UI sẽ được cập nhật mà không cần load lại trang.
    
- Không giống như **props** (dữ liệu từ component cha), state **nội bộ và độc lập** với component.

Trong React, **state chỉ có trong functional component** khi dùng **hook `useState`** (hoặc `useReducer` cho state phức tạp).

State chỉ thay đổi khi gọi **hàm cập nhật state** (vd: `setCount()`). React **không thay đổi state trực tiếp**.

**Lưu ý:**

- **State không thay đổi ngay lập tức**: React **batch (gom nhóm) các thay đổi state** để tối ưu hiệu suất.
    
- **State cũ không bị thay đổi trực tiếp**: Luôn sử dụng `setState` thay vì sửa trực tiếp state.
    
- **State có thể chứa kiểu dữ liệu phức tạp**: Không chỉ số, string mà còn object, array,...

---
# `useState`

The React `useState` Hook allows us to track state in a function component.

State generally refers to data or properties that need to be tracking in an application.

---
## **Import** `useState`

```jsx
import { useState } from "react";
```

---
## Initialize `useState`

We initialize our state by calling `useState` in our function component.

`useState` accepts an initial state and returns two values:

- The current state.
- A function that updates the state.

```jsx
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState("");
}
```

- These names are variables that can be named anything you would like.

- Notice that again, we are destructuring the returned values from `useState`.

- The first value, `color`, is our current state.

- The second value, `setColor`, is the function that is used to update our state.

- Lastly, we set the initial state to an empty string: `useState("")`

---
## Read State

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";

function FavoriteColor() {
  const [color, setColor] = useState("red");

  return <h1>My favorite color is {color}!</h1>
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<FavoriteColor />);
```

---
## Update State

Khi cập nhật `state` trong React, chúng ta có **hai cách chính**:

1️⃣ **Cập nhật trực tiếp bằng giá trị mới**  
2️⃣ **Cập nhật bằng callback nhận `prevState` làm tham số**

Trong một số trường hợp, cách 2 (callback) là lựa chọn bắt buộc để tránh lỗi cập nhật state không chính xác.

### **Cập nhật state trực tiếp**

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";

function FavoriteColor() {
  const [color, setColor] = useState("red");

  return (
    <>
      <h1>My favorite color is {color}!</h1>
      <button
        type="button"
        onClick={() => setColor("blue")}
      >Blue</button>
    </>
  )
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<FavoriteColor />);
```

- `useState(red)`: Khởi tạo state `color` với giá trị ban đầu là `red`.
    
- `setColor("blue")`: Cập nhật state `color` là `blue` mỗi khi bấm nút.
    
- Khi `color` thay đổi, React sẽ **re-render component**, cập nhật UI với giá trị mới.

🚨 **Vấn đề**: Nếu có nhiều lần cập nhật liên tiếp, `count` có thể bị lỗi do React **batching (gộp các cập nhật state lại với nhau)**.

Ví dụ:

```jsx
const handleClick = () => {   
setCount(count + 1);   
setCount(count + 1);   
setCount(count + 1); };  
handleClick(); // 🛑 count chỉ tăng 1 lần, không phải 3 lần!
```

- Lý do: `count + 1` trong mỗi dòng vẫn dùng giá trị `count` ban đầu.

### Cập nhật bằng callback (cách đúng)

Khi dùng `setState(prevState => newState)`, React sẽ **đảm bảo cập nhật dựa trên giá trị mới nhất của state**.

```jsx
const [count, setCount] = useState(0);

const increment = () => {
  setCount(prevCount => prevCount + 1);
};
```

- Bây giờ, nếu gọi nhiều lần liên tiếp:

```jsx
const handleClick = () => {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
};

handleClick(); // ✅ count tăng chính xác 3 lần
```

💡 **Lý do:** React sẽ xếp hàng (queue) các cập nhật này và thực hiện chúng tuần tự với giá trị `prevState` mới nhất.

---
## Update State with object and array

**With Object**

```jsx
function Profile() {
  const [user, setUser] = useState({ name: "John", age: 25 });

  return (
    <div>
      <p>Tên: {user.name}</p>
      <p>Tuổi: {user.age}</p>
      <button onClick={() => setUser({ ...user, age: user.age + 1 })}>
        Tăng tuổi
      </button>
    </div>
  );
}
```

📌 **Lưu ý**: Khi cập nhật **object**, cần sử dụng **spread operator (`...`)** để giữ nguyên các thuộc tính cũ.

**With Array**

```jsx
function TodoList() {
  const [tasks, setTasks] = useState(["Học React", "Làm bài tập"]);

  return (
    <div>
      <ul>
        {tasks.map((task, index) => (
          <li key={index}>{task}</li>
        ))}
      </ul>
      <button onClick={() => setTasks([...tasks, "Ôn lại useState"])}>
        Thêm công việc
      </button>
    </div>
  );
}
```

📌 **Lưu ý**: Khi cập nhật **array**, cần **copy mảng cũ (`...tasks`) rồi thêm phần tử mới**.


When state is updated, the entire state gets overwritten.

What if we only want to update the color of our car?

If we only called `setCar({color: "blue"})`, this would remove the brand, model, and year from our state.

We can use the JavaScript spread operator to help us.

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";

function Car() {
  const [car, setCar] = useState({
    brand: "Ford",
    model: "Mustang",
    year: "1964",
    color: "red"
  });

  const updateColor = () => {
    setCar(previousState => {
      return { ...previousState, color: "blue" }
    });
  }

  return (
    <>
      <h1>My {car.brand}</h1>
      <p>
        It is a {car.color} {car.model} from {car.year}.
      </p>
      <button
        type="button"
        onClick={updateColor}
      >Blue</button>
    </>
  )
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car />);
```

- `previousState`: Trạng thái hiện tại của `car` trước khi cập nhật.
- `{ ...previousState, color: "blue" }`:
    
    - **`...previousState`**: Giữ nguyên các thuộc tính hiện tại (`brand`, `model`, `year`).
        
    - **`color: "blue"`**: Cập nhật màu mới.

Because we need the current value of state, we pass a function into our `setCar` function. This function receives the previous value.

We then return an object, spreading the `previousState` and overwriting only the color.

### Lưu ý:

Sử dung callback để update state giúp tránh lỗi cập nhật không đồng bộ khi có nhiều thao tác update liên tiếp.

## ## What Can State Hold

The `useState` Hook can be used to keep track of strings, numbers, booleans, arrays, objects, and any combination of these!

We could create multiple state Hooks to track individual values.

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";

function Car() {
  const [brand, setBrand] = useState("Ford");
  const [model, setModel] = useState("Mustang");
  const [year, setYear] = useState("1964");
  const [color, setColor] = useState("red");

  return (
    <>
      <h1>My {brand}</h1>
      <p>
        It is a {color} {model} from {year}.
      </p>
    </>
  )
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car />);
```

Or, we can just use one state and include an object instead!

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";

function Car() {
  const [car, setCar] = useState({
    brand: "Ford",
    model: "Mustang",
    year: "1964",
    color: "red"
  });

  return (
    <>
      <h1>My {car.brand}</h1>
      <p>
        It is a {car.color} {car.model} from {car.year}.
      </p>
    </>
  )
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car />);
```

Since we are now tracking a single object, we need to reference that object and then the property of that object when rendering the component. (Ex: `car.brand`)

## Cập nhật state với giá trị trước đó

Dùng **hàm callback** để đảm bảo state luôn cập nhật đúng:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Giá trị: {count}</p>
      <button onClick={() => setCount(prevCount => prevCount + 1)}>
        Tăng
      </button>
    </div>
  );
}
```

- Nếu state cũ chưa cập nhật xong mà bạn tiếp tục thay đổi state, có thể gây lỗi.
    
- Dùng **hàm callback** (`prevCount => prevCount + 1`) giúp cập nhật state dựa trên **giá trị trước đó**.

## Lưu ý:

❌ **Không cập nhật trực tiếp state**
✅ **Phải dùng `setState` để cập nhật**

```jsx
const [count, setCount] = useState(0);
count = count + 1; // ❌ Sai! Không thay đổi state trực tiếp
```

```
setCount(count + 1); // ✅ Đúng!
```

❌ **Không cập nhật state bên trong vòng lặp hoặc điều kiện `if` mà không có event**
✅ **Chỉ cập nhật state trong event hoặc effect**

```jsx
if (count === 5) {
  setCount(10); // ❌ Sai! Không đặt trực tiếp trong điều kiện
}
```

```jsx
<button onClick={() => setCount(10)}>Cập nhật</button> // ✅ Đúng!
```

Mỗi khi **state thay đổi**, React sẽ **re-render lại component** **nếu giá trị mới khác với giá trị cũ**.  
Tuy nhiên, **có những trường hợp React sẽ tối ưu hóa để tránh re-render không cần thiết**.

---
# `useEffect`

The `useEffect` Hook allows you to perform side effects in your components.

Some examples of side effects are: fetching data, directly updating the DOM, and timers.

`useEffect` accepts two arguments. The second argument is optional.

`useEffect(<function>, <dependency>)`

`useEffect` luôn chạy **sau mỗi lần render** mặc định.

---
## Chạy `useEffect` sau mỗi lần render

```jsx
import { useState, useEffect } from "react";
import ReactDOM from "react-dom/client";

function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setTimeout(() => {
      setCount((count) => count + 1);
    }, 1000);
  });

  return <h1>I have rendered {count} times!</h1>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Timer />);
```

- `useEffect` chạy **mỗi lần component render lại**.
-  Render lần đầu --> Sau mỗi 1 giây --> `setCount` cập nhật state `count` --> component render --> chạy `useEffect` --> sau một giây rồi chạy lại `setCount`--> lặp lại vô hạn

---
## **Chạy `useEffect` chỉ 1 lần**

- **Thêm mảng rỗng `[]` làm dependency** để `useEffect` chỉ chạy **1 lần** sau khi component mount.

```jsx
useEffect(() => {
  //Runs only on the first render
}, []);
```

---
## Chạy `useEffect` khi một giá trị thay đổi

📌 **Thêm một dependency** vào mảng `[]` để `useEffect` chỉ chạy khi **biến đó thay đổi**.

```jsx
import { useState, useEffect } from "react";

function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}

export default App;
```

✔ **Thay đổi tiêu đề trang web mỗi khi `count` thay đổi**.

---
## Cleanup trong `useEffect`

Some effects require cleanup to reduce memory leaks.

Timeouts, subscriptions, event listeners, and other effects that are no longer needed should be disposed.

📌 **Trả về một function bên trong `useEffect`** để dọn dẹp tài nguyên.

```jsx
import { useState, useEffect } from "react";
import ReactDOM from "react-dom/client";

function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    let timer = setTimeout(() => {
    setCount((count) => count + 1);
  }, 1000);

  return () => clearTimeout(timer)
  }, []);

  return <h1>I've rendered {count} times!</h1>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Timer />);
```

## Sai lầm phổ biến

```jsx
useEffect(() => {
  setCount(count + 1);
}); 
```

- **Lỗi: re-render vô hạn** (vì mỗi lần setCount, component re-render và `useEffect` lại chạy).

---
# `useContext`

React Context is a way to manage state globally.

It can be used together with the `useState` Hook to share state between deeply nested components more easily than with `useState` alone.

`useContext` là một **hook** giúp truy xuất dữ liệu từ **React Context API** mà không cần phải truyền props qua nhiều cấp (prop drilling).

> 🛠 **Context API giúp chia sẻ dữ liệu** như: **theme, ngôn ngữ, trạng thái đăng nhập**,... giữa các component mà không cần truyền qua từng cấp.

---
## **Problem**

State should be held by the highest parent component in the stack that requires access to the state.

To illustrate, we have many nested components. The component at the top and bottom of the stack need access to the state.

To do this without Context, we will need to pass the state as "props" through each nested component. This is called "prop drilling".

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";

function Component1() {
  const [user, setUser] = useState("Jesse Hall");

  return (
    <>
      <h1>{`Hello ${user}!`}</h1>
      <Component2 user={user} />
    </>
  );
}

function Component2({ user }) {
  return (
    <>
      <h1>Component 2</h1>
      <Component3 user={user} />
    </>
  );
}

function Component3({ user }) {
  return (
    <>
      <h1>Component 3</h1>
      <h2>{`Hello ${user} again!`}</h2>
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Component1 />);
```

---
## Create Context

Trước tiên, tạo một **Context** bằng `createContext()`:

```jsx
import { createContext } from "react";

const UserContext = createContext("Me"); // Giá trị mặc định là "Me"
```

---
## Context Provider

Provider giúp cung cấp dữ liệu **cho các component con**:

Wrap child components in the Context Provider and supply the state value.

```jsx
function Component1() {
  const [user, setUser] = useState("Jesse Hall");

  return (
    <UserContext.Provider value={user}>
      <h1>{`Hello ${user}!`}</h1>
      <Component2 user={user} />
    </UserContext.Provider>
  );
}
```

---
## Use the `useContext` Hook

In order to use the Context in a child component, we need to access it using the `useContext` Hook.

First, include the `useContext` in the import statement:

```jsx
import { useContext } from "react";
```

Then you can access the user Context in all components:

```jsx
function Component5() {
  const user = useContext(UserContext);

  return (
    <>
      <h1>Component 5</h1>
      <h2>{`Hello ${user} again!`}</h2>
    </>
  );
}
```

---
# `useRef`

`useRef` là một **hook** trong React giúp:  
✅ Lưu trữ **giá trị có thể thay đổi** nhưng **không làm component re-render**.  
✅ Truy xuất trực tiếp **DOM elements**.  
✅ Giữ lại giá trị **giữa các lần render** mà không bị reset.

> 🔥 **`useRef` KHÔNG gây re-render khi thay đổi giá trị, khác với `useState`.**

---
## So sánh


```jsx
import { useState, useEffect, useRef } from "react";
import ReactDOM from "react-dom/client";

function App() {
  const [inputValue, setInputValue] = useState("");
  const count = useRef(0);

  useEffect(() => {
    count.current = count.current + 1;
  });

  return (
    <>
      <input
        type="text"
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
      />
      <h1>Render Count: {count.current}</h1>
    </>
  );
}
```

**Nếu dùng `useState` để lưu số lần render:**

```jsx
const [count, setCount] = useState(0);
useEffect(() => {
  setCount(count + 1);
});
```

❌ **Lỗi vô hạn vòng lặp!**  
Vì `setCount` cập nhật state => Component re-render => `useEffect` chạy lại => `setCount` lại gọi => **vòng lặp vô hạn**.

✔ **Dùng `useRef` để lưu trữ giá trị mà không gây re-render.**

```jsx
const count = useRef(0);

  useEffect(() => {
    count.current = count.current + 1;
  });
```

- **`useRef`** giúp lưu trữ giá trị giữa các lần render mà không làm re-render.
- `count.current` được dùng để lưu số lần render của component.

## Dùng `useRef` để lấy reference của DOM elements

Giúp truy xuất và thao tác trực tiếp trên **thẻ HTML (DOM elements)**.

```jsx
import React, { useRef } from "react";

function InputFocus() {
  const inputRef = useRef(null); // Tạo reference

  const handleFocus = () => {
    inputRef.current.focus(); // Truy cập trực tiếp vào DOM input
  };

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Nhập gì đó..." />
      <button onClick={handleFocus}>Focus Input</button>
    </div>
  );
}
```

- `useRef(null)` tạo một **reference** rỗng.
    
- `ref={inputRef}` gán reference vào thẻ `<input>`.
    
- `inputRef.current.focus()` gọi trực tiếp phương thức `focus()` trên input.

> ✅ **Ứng dụng thực tế:** Auto-focus vào ô nhập liệu, lấy giá trị từ form mà không cần `useState`.


--- 
## Dùng `useRef` để lưu giá trị giữa các lần render

```jsx
import React, { useRef, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = useRef(0); // Lưu giá trị trước đó

  useEffect(() => {
    prevCount.current = count; // Cập nhật giá trị trước khi re-render
  }, [count]); // Chỉ cập nhập khi count thực sự thay đổi

  return (
    <div>
      <h1>Count: {count}</h1>
      <h2>Previous Count: {prevCount.current}</h2>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}
```

- `prevCount.current` lưu giá trị `count` trước đó mà **không làm re-render**.
    
- `useEffect` giúp cập nhật `prevCount` sau mỗi lần `count` thay đổi.
    
- Khi nhấn **Increase**, `count` thay đổi nhưng `prevCount` vẫn giữ giá trị trước đó.

	✅**Ứng dụng thực tế:** Giữ giá trị trước đó của **form**, **scroll position**, hoặc **previous state**.

---
# `useReducer`

`useReducer` là một **hook** trong React giúp quản lý state phức tạp bằng cách sử dụng một hàm reducer, thay vì `useState`. Nó rất hữu ích khi:

- State có nhiều logic phức tạp liên quan đến cập nhật.
    
- Cần tối ưu hóa hiệu suất bằng cách tránh re-render không cần thiết.
    
- Quản lý nhiều giá trị state liên quan trong một object.

**Cú pháp của `useReducer` như sau:**

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

Trong đó:

- `state`: Trạng thái hiện tại.
    
- `dispatch`: Hàm để gửi hành động (action) thay đổi state.
    
- `reducer`: Một hàm nhận `state` và `action`, trả về state mới.
    
- `initialState`: Giá trị khởi tạo của state.


**Khi nào nên dùng `useReducer` thay vì `useState`?**

| **useState**                                          | **useReducer**                                                  |
| ----------------------------------------------------- | --------------------------------------------------------------- |
| State đơn giản (một số, một chuỗi, một boolean, v.v.) | State phức tạp (object, nhiều thuộc tính, logic xử lý phức tạp) |
| Khi cần cập nhật trực tiếp state                      | Khi cần cập nhật theo logic phức tạp                            |
| Code ngắn gọn, dễ hiểu                                | Code dễ bảo trì với nhiều loại action                           |

```jsx
import { useReducer } from "react";
import ReactDOM from "react-dom/client";

// 
const initialTodos = [
  {
    id: 1,
    title: "Todo 1",
    complete: false,
  },
  {
    id: 2,
    title: "Todo 2",
    complete: false,
  },
];

const reducer = (state, action) => {
  switch (action.type) {
    case "COMPLETE":
      return state.map((todo) => {
        if (todo.id === action.id) {
          return { ...todo, complete: !todo.complete };
        } else {
          return todo;
        }
      });
    default:
      return state;
  }
};

function Todos() {
  const [todos, dispatch] = useReducer(reducer, initialTodos);

  const handleComplete = (todo) => {
    dispatch({ type: "COMPLETE", id: todo.id });
  };

  return (
    <>
      {todos.map((todo) => (
        <div key={todo.id}>
          <label>
            <input
              type="checkbox"
              checked={todo.complete}
              onChange={() => handleComplete(todo)}
            />
            {todo.title}
          </label>
        </div>
      ))}
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Todos />);
```

# `useCallback`

`useCallback` là một **hook tối ưu hóa hiệu suất** trong React. Nó giúp **ghi nhớ (memoize) một hàm** để tránh tạo lại không cần thiết trong mỗi lần re-render.

**Cách hoạt động của `useCallback`**

- `useCallback` trả về một phiên bản đã được ghi nhớ (memoized) của hàm.
    
- Hàm chỉ được tạo lại nếu một trong các giá trị trong danh sách dependencies thay đổi.
    
- Nếu không thay đổi, React sẽ sử dụng lại phiên bản cũ.

✅ **Lợi ích chính**:

- Giảm thiểu việc tạo lại function trong component, giúp tối ưu hiệu suất.
    
- Hữu ích khi truyền function xuống component con (tránh re-render không cần thiết).
    
- Kết hợp tốt với `React.memo()` để tối ưu component.

**Dùng khi:**

`useCallback` hữu ích trong các trường hợp sau:

1. **Truyền function vào component con để tránh re-render không cần thiết.**
    
2. **Kết hợp với `React.memo()` để tối ưu component.**
    
3. **Tránh tạo function mới khi sử dụng trong `useEffect()`.**

**Không dùng khi:**

- Khi function đơn giản và không cần tối ưu.
    
- Khi function không được truyền xuống component con hoặc không làm ảnh hưởng hiệu suất.
    
- Khi dependencies thường xuyên thay đổi, khiến `useCallback` không có tác dụng.


---
## **Cú pháp cơ bản:**

```jsx
const memoizedCallback = useCallback(callbackFunction, [dependencies]);
```

- `callbackFunction`: Hàm cần ghi nhớ.
    
- `dependencies`: Mảng các giá trị mà khi thay đổi, `useCallback` sẽ tạo ra một phiên bản mới của hàm.

---
## Problem

**Trước khi dùng `useCallback (tạo lại function mỗi lần render)`**

```jsx
import { useState } from "react";
import ReactDOM from "react-dom/client";
import { memo } from "react";

const Todos = ({ todos, addTodo }) => {
  console.log("child render");
  return (
    <>
      <h2>My Todos</h2>
      {todos.map((todo, index) => {
        return <p key={index}>{todo}</p>;
      })}
      <button onClick={addTodo}>Add Todo</button>
    </>
  );
};


const App = () => {
  const [count, setCount] = useState(0);
  const [todos, setTodos] = useState([]);

  const increment = () => {
    setCount((c) => c + 1);
  };
  const addTodo = () => {
    setTodos((t) => [...t, `New Todo ${count}`]);
  };

  return (
    <>
      <Todos todos={todos} addTodo={addTodo} />
      <hr />
      <div>
        Count: {count}
        <button onClick={increment}>+</button>
      </div>
    </>
  );
};

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

- Mỗi lần component `App` render lại, function `addTodo()` được tạo mới.
    
- Điều này có thể gây ra hiệu suất kém nếu component quá lớn hoặc function quá phức tạp.

**Sau khi dùng `useCallback` (function không bị tạo lại nếu `todos` không đổi)**

```jsx
import { useState, useCallback } from "react";
import ReactDOM from "react-dom/client";
import { memo } from "react";

const Todos = ({ todos, addTodo }) => {
  console.log("child render");
  return (
    <>
      <h2>My Todos</h2>
      {todos.map((todo, index) => {
        return <p key={index}>{todo}</p>;
      })}
      <button onClick={addTodo}>Add Todo</button>
    </>
  );
};


const App = () => {
  const [count, setCount] = useState(0);
  const [todos, setTodos] = useState([]);

  const increment = () => {
    setCount((c) => c + 1);
  };
  const addTodo = useCallback(() => {
    setTodos((t) => [...t, `New Todo ${count}`]);
  }, [count]);

  return (
    <>
      <Todos todos={todos} addTodo={addTodo} />
      <hr />
      <div>
        Count: {count}
        <button onClick={increment}>+</button>
      </div>
    </>
  );
};

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

✅ **Kết quả**:

- Hàm `addTodo()` chỉ được tạo một lần và tái sử dụng trong các lần re-render.
- Chỉ tạo lại hàm `addTodo()` khi state `count` thay đổi **(lưu ý)**.
- Giúp tối ưu hiệu suất, đặc biệt trong component lớn.

---
## Chi tiết về dependencies

- **TH1**: không dùng dependencies => mất đi tác dụng của `useCallback` vì hàm sẽ được
	tạo mới mỗi lần re-render => ko khác gì hàm bình thường
	
- **TH2**: dùng `[]` rỗng => 
	- Hàm chỉ được tạo **một lần duy nhất** khi component mount.
	- Không bị re-create khi component re-render.
	
- **TH3**: dùng `[]` có dependencies => Mỗi khi dependencies thay đổi sẽ tạo mới hàm 

**Lưu ý:**

```jsx
const Parent = () => {
  const [todos, setTodos] = useState([]);

  const addTodo = useCallback(() => {
    setTodos((t) => [...t, "New Todo"]);
  }, [todos]); // 🚨 `addTodo` sẽ bị tạo lại mỗi khi `todos` thay đổi

  return <Child addTodo={addTodo} />;
};

const Child = React.memo(({ addTodo }) => {
  console.log("Child re-rendered!");
  return <button onClick={addTodo}>Add Todo</button>;
});
```

⚠ **Điều gì xảy ra ở đây?**

1. `addTodo` phụ thuộc vào `todos` (`[todos]` trong `useCallback`).
    
2. Khi `setTodos` được gọi, `todos` thay đổi => `Parent` re-render.
    
3. Do `todos` thay đổi, `useCallback` tạo một phiên bản mới của `addTodo` (cho dù giá 
	trị mới và cũ của `todos` giống nhau).
    
4. Component `Child` nhận **một hàm mới** (tuy nội dung giống nhau nhưng reference thay đổi).
    
5. **React thấy props của `Child` thay đổi (`addTodo` mới) => `Child` bị re-render không cần thiết**.

🎯 Kết luận:

- **Sai lầm**: `[todos]` khiến hàm `addTodo` bị tạo lại không cần thiết.
    
- **Tối ưu hơn**: Để dependencies là `[]` và sử dụng callback function cho `setTodos`.

---
## Vấn đề đóng băng hàm trong `useCallback

Khi bạn sử dụng `useCallback(fn, [])`, điều này có nghĩa là **hàm được "đóng băng"** ngay tại thời điểm component được render lần đầu tiên.

🚨 **Khi hàm được đóng băng, nó không nhận giá trị mới cập nhập của state hay props từ bên ngoài** nếu chúng không có trong dependencies.

```jsx
  const [count, setCount] = useState(0);

  const logCount = useCallback(() => {
    console.log(count); // ❌ `count` bị đóng băng tại thời điểm useCallback được tạo
  }, []); // 🚨 Không có dependencies, `count` luôn là giá trị ban đầu
```

**Điều gì xảy ra ở đây?**

- `useCallback(() => console.log(count), [])` khiến `logCount` **luôn nhớ giá trị `count = 0`** từ lần render đầu tiên.
    
- Dù `count` có thay đổi, `logCount` **vẫn in ra giá trị cũ** thay vì giá trị mới.

📌 **Kết quả**:

- Nhấn `Increment` vài lần => UI cập nhật đúng.
    
- Nhưng nhấn `Log Count` **vẫn chỉ log `0`** vì `logCount` **không cập nhật state mới**.

✅ **Giải pháp: Sử dụng callback trong `setState`**

```jsx
  const logCount = useCallback(() => {
    setCount((prev) => {
      console.log(prev); // ✅ Luôn log giá trị mới nhất
      return prev;
    });
  }, []); // 🚀 Không phụ thuộc vào `count`
```

📌 **Tại sao cách này tốt hơn?**

- `setCount((prev) => prev + 1)` đảm bảo **luôn lấy giá trị mới nhất**, không bị ảnh hưởng bởi `useCallback([])`.
    
- `logCount` không bị đóng băng giá trị `count`, vì nó lấy trực tiếp từ callback `setCount`.


---
# `useMemo`

`useMemo` là một **hook** trong React giúp **ghi nhớ (memoize) giá trị đã tính toán** để tránh tính toán lại không cần thiết trong mỗi lần render.

📌 Cú pháp:

```jsx
const memoizedValue = useMemo(() => 
	computeExpensiveValue(dependencies), 
	[dependencies]
);
```

- `computeExpensiveValue`: Hàm tính toán giá trị cần memoize.
    
- `[dependencies]`: Mảng dependency, khi thay đổi thì `useMemo` sẽ tính toán lại giá trị.

🎯 Khi nào nên dùng `useMemo`?

1. **Tối ưu hiệu suất khi có tính toán nặng**
    
    - Khi một giá trị phụ thuộc vào nhiều logic phức tạp, nếu tính toán lại trong mỗi lần render có thể gây lag.
        
2. **Tránh re-render không cần thiết**
    
    - Khi một component con nhận props từ component cha, nếu props không thay đổi nhưng component cha re-render, component con cũng re-render theo.
        
3. **Tránh tạo lại object/array mới**
    
    - Khi truyền object/array vào dependency của `useEffect` hoặc `React.memo`, mỗi lần render nếu object/array thay đổi (do tạo mới) thì effect hoặc memo sẽ chạy lại.


⚠️ Khi nào **KHÔNG NÊN** dùng `useMemo`?

1. **Khi giá trị tính toán không quá phức tạp**
    
    - Nếu giá trị chỉ là phép toán đơn giản, `useMemo` sẽ tạo thêm bộ nhớ mà không mang lại lợi ích.
        
2. **Khi state không thay đổi quá thường xuyên**
    
    - Nếu giá trị chỉ thay đổi ít lần, `useMemo` có thể không đáng dùng.
        
3. **Không dùng để ghi nhớ hàm (dùng `useCallback` thay thế)**
    
    - Nếu bạn cần memoize một hàm để tránh tạo lại mỗi lần render, hãy dùng `useCallback` thay vì `useMemo`.

	---

```jsx
import React, { useState, useMemo } from "react";

function ExpensiveComponent() {
  const [count, setCount] = useState(0);
  const [input, setInput] = useState("");

  // Hàm giả lập tính toán nặng
  const slowCalculation = (num) => {
    console.log("Tính toán nặng...");
    for (let i = 0; i < 1000000000; i++) {} // Giả lập độ trễ
    return num * 2;
  };

  const computedValue = useMemo(() => slowCalculation(count), [count]);

  return (
    <div>
      <h2>useMemo Example</h2>
      <p>Kết quả tính toán: {computedValue}</p>
      <button onClick={() => setCount(count + 1)}>Tăng Count</button>
      <br />
      <input
        type="text"
        value={input}
        onChange={(e) => setInput(e.target.value)}
        placeholder="Nhập gì đó..."
      />
    </div>
  );
}
export default ExpensiveComponent;
```

🔹 Nếu không dùng `useMemo`, mỗi lần nhập vào ô input thì `computedValue` cũng sẽ tính lại (dù `count` không thay đổi).  
🔹 Với `useMemo`, `computedValue` chỉ tính lại khi `count` thay đổi.

---
# Custom Hook

Custom Hook là một **hàm JavaScript** có thể sử dụng các **hook** (như `useState`, `useEffect`, `useMemo`, v.v.) để **tái sử dụng logic** trong nhiều component mà không cần lặp lại code.

🔹 **Custom Hook** giúp tổ chức code rõ ràng hơn, tái sử dụng dễ dàng và tránh tình trạng trùng lặp logic.

## 🔷 **Cấu trúc Custom Hook**

- Tên của Custom Hook phải bắt đầu bằng `use`, ví dụ: `useCounter`, `useFetchData`, `useDarkMode`, v.v.
    
- Custom Hook có thể sử dụng các hook như `useState`, `useEffect`, `useMemo`, `useCallback`, v.v.
    
- Custom Hook **không thể được gọi bên trong vòng lặp, điều kiện, hoặc hàm lồng nhau** (theo quy tắc Hook của React).

🔥 **Khi nào nên sử dụng Custom Hook?**

✅ Khi bạn có logic **dùng lại nhiều lần** trong các component.  
✅ Khi bạn muốn **đóng gói logic phức tạp** để component dễ đọc hơn.  
✅ Khi bạn cần **tách biệt logic** ra khỏi giao diện UI.

⚠️ **Khi nào KHÔNG nên dùng Custom Hook?**

❌ Khi logic chỉ được sử dụng trong **một component duy nhất**.  
❌ Khi việc sử dụng Custom Hook làm code trở nên **khó hiểu hơn**.

## Ví dụ

- File `useFetch.js`

```jsx
import { useState, useEffect } from "react";

const useFetch = (url) => {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch(url)
      .then((res) => res.json())
      .then((data) => setData(data));
  }, [url]);

  return [data];
};

export default useFetch;
```

- File `index.js`

```jsx
import ReactDOM from "react-dom/client";
import useFetch from "./useFetch";

const Home = () => {
  const [data] = useFetch("https://jsonplaceholder.typicode.com/todos");

  return (
    <>
      {data &&
        data.map((item) => {
          return <p key={item.id}>{item.title}</p>;
        })}
    </>
  );
};

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Home />);
```

- Trong React, các **custom hooks** thường trả về một mảng (`[data]`) hoặc một object (`{ data }`).
    
- Lý do trả về mảng là để giúp destructuring dễ dàng khi sử dụng hook này trong component.
	
- Nếu bạn muốn thêm nhiều giá trị khác vào custom hook như `loading` hoặc `error`, thì việc return một mảng hoặc một object sẽ giúp mở rộng dễ dàng.

```jsx
return [data, loading, error];
```

```jsx
const [data, loading, error] = useFetch("https://api.example.com/data");
```

---
# useNavigate

## 👉 Mục đích:

Hook dùng để **chuyển hướng (navigate)** đến một route khác trong ứng dụng.

## 👉 Cách dùng:

```jsx
import { useNavigate } from "react-router-dom";

const MyComponent = () => {
  const navigate = useNavigate();

  const handleClick = () => {
    navigate("/dashboard"); // chuyển đến /dashboard
  };

  return <button onClick={handleClick}>Go to Dashboard</button>;
};
```

## 👉 Các tùy chọn:

```jsx
navigate('/path', { replace: true, state: { someData } });
```

- `replace: true`: không thêm vào lịch sử, thay thế trang hiện tại (giống `window.location.replace`).
    
- `state`: truyền dữ liệu sang trang mới (giống như props tạm thời, không lưu trong URL).

---
# useLocation

## 👉 Mục đích:

Hook giúp truy cập **thông tin vị trí hiện tại** (route hiện tại), ví dụ: pathname, state, search,...

## 👉 Cách dùng:

```jsx
import { useLocation } from "react-router-dom";  
const LocationInfo = () => {   
	const location = useLocation();    
return (     
	<div>       
		<p>Current path: {location.pathname}</p>       
		<p>Search string: {location.search}</p>       
		<p>State: {JSON.stringify(location.state)}</p>     
	</div>   
); 
};
```

## 👉 location chứa:

```jsx
{   
pathname: '/dashboard',   
search: '?page=2&sort=asc',   
hash: '',   
state: { someData: 'value' },   
key: 'abc123' // unique identifier cho history 
}
```

---
# useSearchParams

## 👉 Mục đích:

Hook dùng để **lấy và cập nhật query string** từ URL (ví dụ: `?page=2&sort=asc`).

## 👉 Cách dùng:

```jsx
import { useSearchParams } from "react-router-dom";

const QueryExample = () => {
  const [searchParams, setSearchParams] = useSearchParams();

  const page = searchParams.get("page"); // ví dụ: 2
  const sort = searchParams.get("sort"); // ví dụ: asc

  const updateParams = () => {
    setSearchParams({ page: 3, sort: "desc" });
  };

  return (
    <div>
      <p>Page: {page}, Sort: {sort}</p>
      <button onClick={updateParams}>Update Params</button>
    </div>
  );
};
```

## ✅ Ưu điểm:

- Rất tiện để xử lý lọc dữ liệu, phân trang, tìm kiếm,...
    
- Tự động cập nhật URL khi setSearchParams được gọi.

---
# <Navigate /> component

## 👉 Mục đích:

Component dùng để **chuyển hướng điều kiện** trong JSX, ví dụ sau khi đăng nhập.

## 👉 Cách dùng:


```jsx
import { Navigate } from "react-router-dom";

const ProtectedRoute = ({ user }) => {
  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return <Outlet />; // hoặc component bạn muốn render
};
```

### 👉 Props:

- `to`: đường dẫn cần chuyển đến.
    
- `replace`: true thì thay thế lịch sử thay vì thêm vào.