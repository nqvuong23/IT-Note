### Bảng so sánh tổng quan

| Tiêu chí            | Node.js (JavaScript/TypeScript)                                               | Python                                                                                          | Go                                                                              | Java                                                               |
| ------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Cách chạy           | Engine V8, biên dịch JIT                                                      | Thông dịch (CPython)                                                                            | Biên dịch ra mã máy                                                             | Biên dịch ra bytecode, chạy trên JVM có JIT                        |
| Kiểu dữ liệu        | Động (JS); tĩnh nếu dùng TypeScript                                           | Động, có type hints                                                                             | Tĩnh, đơn giản                                                                  | Tĩnh, chặt chẽ                                                     |
| Mô hình concurrency | Event loop single-thread, I/O non-blocking; có worker threads cho việc nặng   | GIL giới hạn chạy song song thật bằng thread; dùng `asyncio` cho I/O, `multiprocessing` cho CPU | Goroutine + channel, rất nhẹ, tận dụng nhiều core dễ dàng                       | Thread của OS; Java 21 có virtual threads                          |
| Hiệu năng           | Tốt cho I/O, yếu với tác vụ nặng CPU                                          | Chậm nhất trong 4 cái (với code Python thuần)                                                   | Cao, ổn định                                                                    | Cao sau khi JIT "khởi động" xong                                   |
| Khởi động / RAM     | Nhanh / thấp–trung bình                                                       | Nhanh / thấp                                                                                    | Rất nhanh / thấp                                                                | Chậm hơn / cao (GraalVM native giúp giảm)                          |
| Sản phẩm khi deploy | Source code + `node_modules`                                                  | Source code + virtualenv/dependency                                                             | **Một file binary duy nhất**, không cần runtime                                 | File `.jar` + cần JVM                                              |
| Framework phổ biến  | Express, NestJS, Fastify                                                      | Django, Flask, FastAPI                                                                          | `net/http`, Gin, Echo; Cobra cho CLI                                            | Spring Boot, Quarkus                                               |
| Độ khó khi học      | Dễ                                                                            | Dễ nhất                                                                                         | Dễ đến trung bình (ngôn ngữ nhỏ, ít tính năng)                                  | Trung bình đến khó (nhiều khái niệm, nhiều boilerplate)            |
| Mạnh nhất ở         | API chủ yếu chờ I/O, realtime (chat, websocket), full-stack cùng một ngôn ngữ | Script, tự động hóa, data, AI/ML, làm prototype nhanh                                           | Hạ tầng cloud-native, CLI, microservice cần hiệu năng                           | Hệ thống doanh nghiệp lớn, ngân hàng, hệ thống cần ổn định lâu dài |
| Điểm yếu            | Việc nặng CPU chặn event loop; `node_modules` nặng; JS thuần dễ lỗi kiểu      | Chậm; GIL; quản lý dependency/môi trường hơi rối                                                | Ít "tiện ích" có sẵn, xử lý lỗi bằng `if err != nil` dài dòng, ít framework lớn | Nặng, code dài dòng, khởi động chậm, tốn RAM                       |

### Góc nhìn Platform Engineering (gắn với JD)

| Tiêu chí                       | Node.js / TypeScript                                        | Python                                               | Go                                                                                | Java                                               |
| ------------------------------ | ----------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------- |
| Công cụ nổi tiếng viết bằng nó | **Backstage**, AWS CDK, Pulumi (TS)                         | Ansible, AWS CLI, boto3, nhiều script DevOps         | **Kubernetes, Docker, Terraform, Prometheus, ArgoCD, Helm**                       | **Jenkins**, Kafka, Elasticsearch                  |
| Dùng trong platform để         | Viết plugin cho developer portal (Backstage), IaC bằng code | Script tự động hóa, tool nội bộ nhanh, gọi API cloud | Viết CLI phát hành dạng binary, Kubernetes operator/controller, API hiệu năng cao | Viết plugin Jenkins, hệ thống backend doanh nghiệp |
| Vì sao chọn                    | Cùng ngôn ngữ với frontend portal                           | Viết nhanh, ai cũng đọc được                         | Một file binary dễ phân phối, cùng hệ sinh thái với K8s                           | Doanh nghiệp đã có sẵn hệ Java                     |

---
# Công việc trước khi phỏng vấn

1. Hiểu vị trí Platform Engineer là gì
2. Ôn các câu Behavior
3. Ôn coding DSA, Javascript, Python
4. Product mindeset
5. Tìm hiểu về công ty


azure identity