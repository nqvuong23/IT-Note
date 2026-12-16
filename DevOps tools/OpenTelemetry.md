# OpenTelemtery là gì?

Một framework và bộ công cụ mã nguồn mở dùng để instrument, generate, collect, process và export telemetry data từ ứng dụng và hệ thống.

OpenTelemetry giúp **ứng dụng** và **hạ tầng** tạo ra dữ liệu quan sát (telemetry data), sau đó thu thập và chuyển dữ liệu đó đến các hệ thống monitoring để phân tích.

OpenTelemetry tập trung vào ba loại telemetry data chính:

|Loại dữ liệu|Ý nghĩa|Ví dụ|
|---|---|---|
|Metrics|Đo lường trạng thái và hiệu năng|CPU usage, request rate, memory usage|
|Logs|Ghi lại các sự kiện xảy ra|Application error, authentication failure|
|Traces|Theo dõi hành trình của một request|Request đi qua API Gateway → Service A → Service B → Database|

Ba loại dữ liệu này bổ trợ cho nhau:

- Metrics cho bạn biết **hệ thống đang có vấn đề gì?**
- Logs cho bạn biết **điều gì đã xảy ra?**
- Traces cho bạn biết **request gặp vấn đề ở đâu trong quá trình xử lý?**

**Tại sao cần OpenTelemetry?**

Ví dụ:
- Prometheus sử dụng Prometheus metrics format.
- Jaeger sử dụng tracing data.
- Elasticsearch có hệ thống logging riêng.
- Datadog có SDK và agent riêng.

Nếu mỗi lần chuyển đổi monitoring backend, bạn phải thay đổi toàn bộ instrumentation trong ứng dụng thì sẽ rất tốn công.

**OpenTelemetry giải quyết vấn đề này bằng cách cung cấp một chuẩn chung để tạo, thu thập và truyền telemetry data.**

Điều này giúp ứng dụng không bị phụ thuộc quá nhiều vào một monitoring vendor cụ thể.

---
# Kiến trúc và cách OpenTelemetry hoạt động

OpenTelemetry có hai nhóm thành phần lớn:
- **OpenTelemetry Client:** Các thư viện được tích hợp vào ứng dụng để tạo telemetry data.
- **OpenTelemetry Collector:** Thành phần trung gian nhận, xử lý và chuyển tiếp telemetry data đến monitoring backend.

**Intrumentation –  Làm thế nào để tạo telemetry data:**

**Instrumentation** là quá trình tích hợp khả năng thu thập telemetry vào ứng dụng hoặc hệ thống.

Ví dụ, bạn có một ứng dụng viết bằng Python FastAPI.

Khi người dùng gửi HTTP request đến API `/orders`, bạn muốn theo dõi:

- Có bao nhiêu request được gửi đến?
- Mỗi request mất bao nhiêu thời gian?
- Có bao nhiêu request trả về HTTP 500?
- Database query mất bao lâu?

OpenTelemetry hỗ trợ hai phương pháp instrumentation.

**Phương án A: Automatic instrumentation:**

Tự động thu thập telemetry bằng cách tích hợp các thư viện instrumentation có sẵn, thường không cần sửa business logic.

Ví dụ:
- HTTP request instrumentation.
- FastAPI instrumentation.
- PostgreSQL instrumentation.
- Redis instrumentation.

Các thư viện này có thể tự động tạo span hoặc metrics cho những hoạt động tương ứng.

Ví dụ, khi một request đi vào FastAPI, instrumentation có thể tự động tạo một span ghi nhận thời gian xử lý request.

**Phương án B: Manual instrumentation:**

Developer chủ động thêm mã nguồn để ghi nhận những hoạt động mà automatic instrumentation không biết hoặc không thể hiểu được.

Ví dụ:
- Thời gian xử lý một nghiệp vụ thanh toán.
- Thời gian thực hiện một bước tính toán.
- Số lượng đơn hàng được xử lý thành công.

Ví dụ Python:

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

def process_payment():
    with tracer.start_as_current_span("process_payment") as span:
        span.set_attribute("payment.method", "card")

        # Business logic
        validate_payment()
        charge_customer()
```

Bạn có thể hình dung instrumentation giống như việc gắn các cảm biến vào ứng dụng để theo dõi hoạt động bên trong.

Lưu ý: Automatic instrumentation không có nghĩa là OpenTelemetry tự động hiểu toàn bộ business logic. Muốn quan sát các nghiệp vụ riêng, bạn thường phải manual instrumentation.

**API và SDK khác nhau như thế nào?**

|Thành phần|Vai trò|
|---|---|
|OpenTelemetry API|Cung cấp interface để ứng dụng tạo telemetry|
|OpenTelemetry SDK|Triển khai các API, quản lý và xử lý telemetry|
|Instrumentation Libraries|Tự động instrument các framework, thư viện phổ biến|
|Exporter|Chuyển telemetry data đến một destination|

Ví dụ khi bạn gọi:

```python
tracer = trace.get_tracer(__name__)
```

Bạn đang sử dụng OpenTelemetry API.

Nhưng để telemetry thực sự được thu thập, xử lý và gửi đi, ứng dụng cần cấu hình OpenTelemetry SDK phù hợp.

SDK chịu trách nhiệm cho những công việc như:
- Quản lý TracerProvider và MeterProvider.
- Tạo và quản lý spans.
- Sampling traces.
- Buffering và batching telemetry.
- Export telemetry data.

Một điểm cần nhớ: **API định nghĩa cách sử dụng, SDK cung cấp phần triển khai thực tế.**

**OpenTelemetry Collector hoạt động như thế nào?**

OpenTelemetry Collector là một service độc lập, có thể chạy dưới dạng:
- **Agent**: Chạy gần ứng dụng, chẳng hạn trên cùng một VM hoặc Kubernetes node.
- **Gateway**: Chạy tập trung để nhận telemetry từ nhiều ứng dụng hoặc nhiều agents.

Collector có ba thành phần cốt lõi:

1. **Receivers**: Nhận telemetry data từ các nguồn khác nhau.

Ví dụ:
- `otlp`: Nhận dữ liệu từ OpenTelemetry SDK qua OTLP.
- `prometheus`: Scrape metrics từ Prometheus endpoints.
- `hostmetrics`: Thu thập metrics của host như CPU, memory, disk.
- `filelog`: Đọc log từ file.

**Một điểm quan trọng:** Collector không nhất thiết phải nhận dữ liệu từ ứng dụng đã instrument bằng OpenTelemetry. Nó còn có thể nhận dữ liệu từ những nguồn khác thông qua các receiver tương ứng.

Ví dụ, Collector có thể scrape Prometheus endpoint hoặc đọc log từ file.

2. **Processor:** Xử lý telemetry trước khi chuyển tiếp.

Ví dụ:
- `batch`: Gom dữ liệu thành batch để giảm số lần gửi.
- `memory_limiter`: Giới hạn memory sử dụng.
- `filter`: Loại bỏ telemetry không cần thiết.
- `attributes`: Thêm, cập nhật hoặc xóa attributes.
- `resource`: Chỉnh sửa resource attributes.

3. **Exporter:** Xuất telemetry data đến backend.

Ví dụ:
- `otlp`: Gửi telemetry đến một OTel-compatible backend hoặc Collector khác.
- `prometheus`: Expose metrics qua HTTP endpoint để Prometheus scrape.
- `debug`: In dữ liệu ra log để kiểm tra.

**OTLP là gì? OpenTelemetry truyền dữ liệu bằng cách nào?**

**OTLP (OpenTelemetry Protocol)** là giao thức chuẩn được OpenTelemetry sử dụng để truyền telemetry data giữa các thành phần.

OTLP hỗ trợ hai transport phổ biến:

| Transport | Default port | Đặc điểm                                              |
| --------- | ------------ | ----------------------------------------------------- |
| OTLP/gRPC | 4317         | Sử dụng gRPC, thường dùng Protobuf                    |
| OTLP/HTTP | 4318         | Sử dụng HTTP, thường dùng Protobuf hoặc JSON encoding |