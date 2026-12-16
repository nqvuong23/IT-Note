# Giới thiệu

**TypeScript** là một **ngôn ngữ lập trình mã nguồn mở** do **Microsoft phát triển**, là phần mở rộng của **JavaScript** với **hệ thống kiểu tĩnh (static typing)**.

> ✳️ **TypeScript = JavaScript + Kiểu dữ liệu tĩnh + Tính năng nâng cao**

Nó được thiết kế để giúp các dự án JavaScript lớn **dễ bảo trì, dễ mở rộng và an toàn hơn** nhờ việc kiểm tra lỗi ngay từ lúc viết code (compile-time).

**🔄 Quy trình hoạt động:**

1. **Lập trình viên viết code TypeScript (.ts hoặc .tsx)**.
    
2. **Trình biên dịch TypeScript (`tsc`) chuyển đổi sang JavaScript** (ES5, ES6…).
    
3. **Trình duyệt hoặc Node.js thực thi mã JavaScript đã biên dịch**.

> ⚠️ TypeScript không chạy trực tiếp trên trình duyệt – nó cần được **transpile** sang JavaScript.

**🧱 Mô hình tổng quát:**

```
Developer → TypeScript (.ts)
             ↓
       TypeScript Compiler (tsc)
             ↓
      JavaScript (.js) → chạy trên trình duyệt/Node.js
```

**✨ Có thể tích hợp vào các công cụ:**

- **Frontend**: React, Vue, Angular, Svelte…
    
- **Backend**: Node.js + Express, NestJS…
    
- **Build tool**: Webpack, Vite, Parcel...
    
- **Test tool**: Jest, Mocha, Vitest...
    
- **CI/CD**: Kiểm tra lỗi tự động trong quá trình build.

---
# Ưu - nhược điểm

✅ **Phát hiện lỗi sớm** trước khi chạy → tránh bug runtime.  
✅ **Tự hoàn thành code (autocomplete)** và gợi ý cực tốt.  
✅ **Dễ refactor code** cho dự án lớn mà không gây lỗi.  
✅ Hỗ trợ **OOP**: Class, Interface, Generic…  
✅ Dễ làm việc nhóm, đặc biệt trong team lớn.  
✅ Dễ bảo trì và mở rộng hệ thống lâu dài.  
✅ Có thể dùng với **code cũ của JavaScript**.

❌ **Cần biên dịch (compile)** trước khi chạy.  
❌ **Đường cong học tập** cao hơn so với JS thuần, nhất là phần kiểu dữ liệu và generic.  
❌ **Tốn thời gian viết thêm type**, đặc biệt với dự án nhỏ.  
❌ Nếu cấu hình chưa đúng → có thể gây rối cho người mới.  
❌ Một số thư viện JavaScript chưa hỗ trợ đầy đủ file `.d.ts` (type definition).

---
# So sánh TypeScript với JavaScript

| Tiêu chí           | TypeScript                      | JavaScript            |
| ------------------ | ------------------------------- | --------------------- |
| Kiểu dữ liệu       | Tĩnh (static typing)            | Động (dynamic typing) |
| Phát hiện lỗi      | Tại thời điểm biên dịch         | Khi chạy (runtime)    |
| Tính năng nâng cao | ✅ (Interface, Enum, Decorator…) | ❌ Không có            |
| Biên dịch          | Cần transpile sang JS           | Chạy trực tiếp        |
| Autocomplete       | Rất mạnh mẽ                     | Hạn chế               |
| Codebase lớn       | Phù hợp                         | Dễ lỗi, khó bảo trì   |
| Dễ học             | ❌ Cần học thêm khái niệm mới    | ✅ Nhanh, dễ học       |

---
# Khi nào nên sử dụng TypeScript?

### ✅ Nên sử dụng khi:

- Team có **nhiều người**, cần đảm bảo **code đồng nhất và dễ hiểu**.
    
- Dự án **quy mô vừa đến lớn**, nhiều module/phân lớp.
    
- Bạn dùng **React, Angular, Vue**, hoặc framework hiện đại.
    
- Muốn tăng **hiệu suất dev, tự động gợi ý, tránh bug nhỏ.**
    
- Làm việc với **backend Node.js**, đặc biệt với NestJS.

### ❌ Không nên sử dụng khi:

- Dự án rất nhỏ, đơn giản, **thời gian gấp** (dùng JS sẽ nhanh hơn).
    
- Bạn hoặc team **chưa quen viết kiểu tĩnh**, mất thời gian.
    
- Muốn làm **code mẫu nhanh, script ngắn** (dùng JS linh hoạt hơn).
    
- Triển khai POC (proof of concept) đơn giản.

## Các trường hợp thực tế dùng TypeScript

- **Frontend SPA lớn** với React/Vue + Redux/Pinia.
    
- **Backend API chuẩn hóa, rõ ràng type** (Node.js, NestJS).
    
- **Tool CLI, thư viện dùng lại nhiều lần**.
    
- **Dự án open-source muốn dễ hiểu và dễ đóng góp**.
    
- **Phát triển theo hướng OOP hoặc DDD (Domain Driven Design)**.