# In-place (all-in-one) deployment

In-place (all-in-one) là hình thức triển khai thay thế ngay lập tức old-version bằng new-version mà không quan tâm tới yếu tố down-time

Ưu điểm: 
- Đơn giản, dễ triển khai. 
- Tiết kiệm tài nguyên. 

Nhược điểm: 
- Rủi ro cao do không thể kiểm tra kỹ lưỡng. 
- Gây ra down time, ảnh hưởng người dùng cuối. 
- Cần phải lên lịch (vd deploy vào ban đêm, ngày nghỉ).

![[Pasted image 20260508174553.png]]

---
# Rolling out deployment

Rolling out là hình thức thay thế dần dần các version cũ bằng version mới cho tới khi toàn bộ servers được deploy version mới. 

Đây cũng là chiến lược default áp dụng cho AWS ECS Cluster (có hiện tượng version cũ + mới tồn tại song song). 

Nếu Task mới tạo ra bị failed health-check, quá trình deployment sẽ bị dừng và Cluster vẫn sẽ chạy version cũ.

Ưu điểm: 
- Giảm thiểu rủi ro, không có down time 
- Dễ dàng roll-back. 

Nhược điểm: 
- Thời gian triển khai kéo dài (nếu nhiều services). 
- Phức tạp trong việc quản lý. 
- Trải nghiệm không đồng nhất giữa các versions.

![[Pasted image 20260508174915.png]]

---
# Blue-Green deployment

Blue-Green là hình thức tạo ra 2 cụm resource đồng thời, 1 chứa version hiện tại, 1 chứa version mới. Sau khi test thành công, traffic sẽ được đồng loạt switch sang version mới hơn.

Ưu điểm: 
- Rủi ro thấp. 
- Độ an toàn cao do có cơ chế testing kỹ trước khi switch traffic. 
- No-Downtime. 
- Có thể rollback. 

Nhược điểm: 
- Đòi hỏi phải có quy trình rõ ràng và tuân thủ chặt chẽ. 
- Tốn chi phí do phải duy trì cùng lúc 2 môi trường. 
- Cần sự hỗ trợ của các công cụ routing. 
- Sự nhất quán của cấu hình và dữ liệu (trong trường hợp sử dụng 2 DB độc lập)

![[Pasted image 20260508175905.png]]

**Blue-Green đối với Database RDS trên AWS**

AWS RDS cho phép bạn tạo ra một RDS database có vai trò như bản sao staging của một Database đang chạy. Bạn có thể thực hiện update trên database staging này mà không sợ ảnh hưởng tới DB gốc. 

AWS sẽ tự động sync data giữa 2 DB để đảm bảo tính nhất quán của dữ liệu dựa trên nguyên tắc:  
- Sync những thao tác không làm thay đổi table schema (thêm/sửa/xóa data). 
- Không sync những thao tác làm thay đổi table schema (vd thêm, xóa cột,...). 

Sau khi test kỹ với database staging, chúng ta có thể yên tâm apply thay đổi lên database gốc.

![[Pasted image 20260508213638.png]]

---
# Canary deployment

Canary deployment: Canary Deployment là chiến lược triển khai phiên bản mới cho **một tỷ lệ nhỏ người dùng trước**, sau đó theo dõi và đánh giá kết quả trước khi mở rộng đến toàn bộ người dùng.

Ưu điểm: 
- Giảm thiểu rủi ro, phát hiện sớm vấn đề nếu có. 
- Có thể rollback. 
- Linh hoạt trong việc kiểm soát tỷ lệ deploy new version. 

Nhược điểm: 
- Cần có cơ chế monitoring để phát hiện kịp thời. 
- Cần có cơ chế automation cho các tác vụ deploy, rollback. 
- Cần nhiều tool hỗ trợ (nếu không sd các service cloud). 
- Thách thức lớn đối với DB Schema change & API Compatibility.

**Phương án Canary deployment thường dùng:**
![[Pasted image 20261119094914.png]]

**Một phương án khác của Canary deployment sử dụng Route 53 để thay đổi tỷ lệ truy cập từ Client tới 2 versions:**

![[Pasted image 20260508215821.png]]


---
# A/B testing

**A/B Testing** (hay còn gọi là **Split Testing**) là phương pháp **thử nghiệm so sánh** hai (hoặc nhiều) phiên bản của một sản phẩm/tính năng/trang web, bằng cách cho các nhóm người dùng khác nhau trải nghiệm từng phiên bản, rồi đo lường xem phiên bản nào mang lại kết quả tốt hơn dựa trên dữ liệu thực tế — thay vì chỉ dựa vào phỏng đoán hay ý kiến chủ quan.

```
Người dùng truy cập
        │
        ▼
   Chia ngẫu nhiên 50/50
        │
   ┌────┴────┐
   ▼         ▼
Phiên bản A   Phiên bản B
(Control)     (Variant)
   │             │
   ▼             ▼
Đo lường kết quả (conversion rate, click rate...)
   │             │
   └──────┬──────┘
          ▼
   So sánh → chọn phiên bản tốt hơn
```

Ví dụ thực tế

|Thử nghiệm|Version A|Version B|Mục tiêu đo|
|---|---|---|---|
|Nút "Mua ngay"|Màu xanh|Màu đỏ|Tỷ lệ click|
|Tiêu đề email|"Giảm giá 20%"|"Ưu đãi hôm nay"|Tỷ lệ mở email|
|Trang checkout|1 bước|3 bước|Tỷ lệ hoàn tất đơn hàng|
|Landing page|Hình ảnh sản phẩm|Video demo|Tỷ lệ đăng ký|

Các bước thực hiện A/B Test

1. **Đặt giả thuyết** — ví dụ: "Nút màu đỏ sẽ tăng tỷ lệ click so với màu xanh"
2. **Xác định metric đo lường** — click rate, conversion rate, time on page...
3. **Chia traffic ngẫu nhiên** — đảm bảo 2 nhóm người dùng tương đồng về đặc điểm
4. **Chạy thử nghiệm đủ lâu** — đến khi đạt **ý nghĩa thống kê** (statistical significance), tránh kết luận vội
5. **Phân tích kết quả** — xem phiên bản nào thắng, có đáng tin cậy về mặt thống kê không
6. **Triển khai phiên bản thắng** cho toàn bộ người dùng

