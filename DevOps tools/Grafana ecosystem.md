
Grafana — Visualization: 
- Công cụ truy vấn, trực quan hóa dữ liệu và tạo dashboard, alerting. Grafana có thể kết nối đến nhiều data source khác nhau thay vì bắt buộc sử dụng database riêng của nó.
- Ví dụ: hiển thị CPU, RAM, disk I/O, HTTP request rate.

Prometheus — Metrics:
- Thu thập và lưu trữ metrics dạng time series, hỗ trợ truy vấn bằng PromQL và cảnh báo thông qua hệ sinh thái liên quan.
- Ví dụ: CPU utilization, request latency, số HTTP 5xx.

Loki — Logging:
- Hệ thống tập trung lưu trữ và truy vấn log, sử dụng LogQL. Thường kết hợp với Grafana Alloy hoặc các agent khác để thu thập log.
- Ví dụ: tập trung Nginx access/error logs, HAProxy logs và system logs.

Tempo — Tracing:
- Lưu trữ và truy vấn distributed traces, giúp xác định request đi qua những service nào và thời gian bị tiêu tốn ở đâu.

Grafana Alloy — Telemetry collection:
- Agent thu thập, xử lý và chuyển tiếp telemetry, hỗ trợ các pipeline liên quan đến metrics, logs, traces và profiles. Alloy có thể thay thế một số agent thu thập dữ liệu tùy kiến trúc.

Pyroscope — Profiling:
- Phân tích việc sử dụng CPU và bộ nhớ ở mức hàm hoặc đoạn mã, giúp tìm nguyên nhân gây tốn tài nguyên trong ứng dụng.

Query: PromQL, LogQL, TraceQL và các ngôn ngữ của data source