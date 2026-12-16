**Single Node (Standalone):** Một máy chủ chạy MySQL, ứng dụng kết nối trực tiếp đến database.

**Primary–Replica (Replication):** Một node Primary xử lý ghi; một hoặc nhiều Replica nhận dữ liệu sao chép (asynchronous replication), thường phục vụ truy vấn đọc. Phù hợp để mở rộng đọc và có bản sao dự phòng. Replication không tự đảm bảo failover.

**Primary–Standby với HA/Failover:** Một node hoạt động chính, node dự phòng được kích hoạt khi node chính gặp sự cố; thường kết hợp synchronous replication với công cụ quản lý failover.

**InnoDB Cluster:** Dùng Group Replication, thường gồm 3 MySQL instances, kết hợp MySQL Router để định tuyến kết nối. Hỗ trợ HA và tự động bầu Primary trong chế độ single-primary.

**NDB Cluster:** Kiến trúc cluster phân tán với các data node, SQL node và management node. Khác InnoDB Cluster; sử dụng storage engine NDB, hướng đến HA và khả năng phân phối dữ liệu.

**Multi-Primary / Multi-Writer:** Nhiều node có thể nhận thao tác ghi, tùy cơ chế cluster và cấu hình. Ví dụ: InnoDB Cluster ở chế độ multi-primary. Cần xử lý xung đột và giới hạn tương thích giao dịch.

**Sharding / Distributed Database:** Chia dữ liệu thành nhiều phần và phân phối trên nhiều database server theo một shard key. Giúp mở rộng dung lượng và tải ghi, nhưng làm tăng độ phức tạp của ứng dụng và vận hành.