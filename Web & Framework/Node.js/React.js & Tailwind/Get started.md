# Set up React environment with Vite (config and create)

- 🚀 **Vite + React + Tailwind** = chuẩn hiện tại cho các dự án mới.
    
- 🔥 **Webpack tự config** = khi làm các tool phức tạp hoặc custom cao cấp.
	
- **create-react-app (CRA)**: trước đây rất phổ biến, nhưng **giờ dần bị thay thế bởi Vite** vì CRA build chậm, cấu hình cứng nhắc.

## 1. Tạo dự án React bằng Vite

```bash
npm create vite@latest react-tailwind-project -- --template react
```

- `npm create vite@latest` → Tạo dự án mới bằng Vite.
    
- `react-tailwind-project` → Tên thư mục dự án của bạn.
    
- `--template react` → **chọn mẫu template React** để tạo project.

## 2. Tạo file `package.json` và các thư viện

```bash
cd react-tailwind-project
npm install -y
```

- `npm install -y`: cài đặt file `package.js` theo mặc định và thêm thư viện cần thiết vào dự án.

## 3. Cấu hình Tailwind CSS

- **Install Tailwind CSS**

```shell
npm install tailwindcss @tailwindcss/vite
```

- **Configure the Vite plugin in file `vite.config.ts`**

```css
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'
  
// https://vite.dev/config/
export default defineConfig({
  plugins: [
    tailwindcss(),
  ],
})
```

- **Import Tailwind CSS to CSS file**

```css
@import "tailwindcss";
```

- **Start using Tailwind in HTML file**

```html
<!doctype html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link href="/src/styles.css" rel="stylesheet">
</head>
<body>
  <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>
</body>
</html>
```

4. Khởi chạy dự án

```bash
npm run dev
```
