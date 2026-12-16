# Monitoring

## Các metric cần biết
### Nhóm CPU

- **CPU Utilization (%)**: Tỷ lệ phần trăm sử dụng CPU toàn hệ thống hoặc theo từng core (`user`, `system`, `idle`, `iowait`, `steal`).
	- **User Time**: Thời gian CPU xử lý tiến trình ở không gian người dùng (User space).
	- **System Time**: Thời gian CPU xử lý các tác vụ nhân hệ điều hành (Kernel space).
	- **I/O Wait Time (`iowait`)**: Thời gian CPU nhàn rỗi hoặc phải chờ nghẽn đĩa hoặc mạng. _Chỉ số cao báo hiệu đĩa/mạng bị chậm._
	- **Steal Time**: Thời gian CPU ảo của VM bị hypervisor "lấy mất" để cấp cho VM khác (quan trọng trên Cloud/VMware).
	- **Idle CPU (%)**: Tỷ lệ CPU nhàn rỗi
	- **Nice CPU (%):** CPU dành cho tiến trình có mức nice. Phân tích tiến trình có độ ưu tiên thấp.
	- **Guest CPU (%):** CPU dùng cho guest VM khi hệ điều hành theo dõi virtualization. Dùng để phân tích workload ảo hóa.

- **Load Average**: Số lượng tiến trình trung bình đang nằm trong hàng đợi (run queue) chờ được CPU xử lý hoặc đang sử dụng CPU/Disk trong 1 phút, 5 phút và 15 phút (`1m`, `5m`, `15m`). _**Quy tắc**:_ Nếu **Load Average** cao hơn tổng số CPU cores thì hệ thống đang bị nghẽn.

- **CPU Context Switches**: Số lần CPU chuyển đổi ngữ cảnh giữa các tiến trình/threads per second.

- **Interrupts (IRQ CPU/SoftIRQ CPU (%))**: Số lượng CPU ngắt phần cứng (Hardware Interrupts) và ngắt phần mềm (Software Interrupts) xử lý mỗi giây.

- **CPU Usage by Mode:** CPU sử dụng theo từng chế độ. Xác định loại công việc chiếm CPU.
	- **user:** Chạy mã ứng dụng.
	- **system:** Chạy mã kernel.
	- **idle:** Không thực hiện công việc.
	- **iowait:** CPU nhàn rỗi trong khi hệ thống có I/O đang chờ.
	- **irq:** Xử lý hardware interrupt.
	- **softirq:** Xử lý software interrupt.
	- **steal:** Thời gian bị hypervisor lấy mất trên VM.
	- **nice:** Chạy các tiến trình có nice value khác mặc định.

| Metric               | Ý nghĩa                                           | Dùng để phát hiện                          |
| -------------------- | ------------------------------------------------- | ------------------------------------------ |
| CPU Core Utilization | Mức sử dụng của từng logical CPU                  | Phát hiện một core quá tải                 |
| CPU Frequency        | Tần số hoạt động của CPU                          | Kiểm tra giảm xung hoặc giới hạn hiệu năng |
| CPU Temperature      | Nhiệt độ CPU                                      | Quá nhiệt, thermal throttling              |
| CPU Throttling       | Mức CPU bị giới hạn bởi cơ chế quản lý tài nguyên | Container hoặc workload bị giới hạn CPU    |
| Runnable Processes   | Số tiến trình sẵn sàng chạy                       | Tranh chấp CPU                             |
| CPU PSI              | Áp lực CPU theo Pressure Stall Information        | Xác định workload phải chờ CPU             |

---
### Nhóm Memory & Swap

| Metric                    | Ý nghĩa                                                              | Dùng để phát hiện                            |
| ------------------------- | -------------------------------------------------------------------- | -------------------------------------------- |
| Total Memory              | Tổng RAM hệ thống nhận diện                                          | Xác định dung lượng bộ nhớ                   |
| Used Memory               | RAM đang được tính là đã sử dụng theo một công thức cụ thể           | Theo dõi mức tiêu thụ bộ nhớ                 |
| Available Memory          | Bộ nhớ ước tính còn có thể sử dụng mà không cần swap đáng kể         | Đánh giá khả năng cấp phát thêm              |
| Free Memory               | RAM hoàn toàn chưa được sử dụng                                      | Tham khảo trạng thái bộ nhớ                  |
| Cached Memory             | Bộ nhớ dùng cho cache dữ liệu                                        | Đánh giá khả năng tận dụng cache             |
| Buffers                   | Bộ nhớ dùng cho buffer của hệ thống                                  | Phân tích hoạt động I/O                      |
| Page Cache                | Cache dữ liệu file trong RAM                                         | Đánh giá hiệu quả cache                      |
| Slab Memory               | Bộ nhớ kernel cấp phát cho các cấu trúc dữ liệu                      | Phân tích bộ nhớ kernel                      |
| SReclaimable              | Một phần slab có thể thu hồi                                         | Đánh giá khả năng giải phóng RAM             |
| SUnreclaim                | Slab không thể thu hồi theo cách thông thường                        | Theo dõi mức sử dụng kernel memory           |
| Anonymous Memory          | Bộ nhớ không được hỗ trợ trực tiếp bởi file, như heap của ứng dụng   | Phân tích RAM ứng dụng                       |
| Mapped Memory             | Bộ nhớ ánh xạ file hoặc đối tượng khác vào không gian địa chỉ        | Phân tích memory mapping                     |
| Shared Memory             | Bộ nhớ chia sẻ giữa các tiến trình hoặc thành phần                   | Theo dõi ứng dụng sử dụng shared memory      |
| Page Faults               | Sự kiện lỗi trang bộ nhớ                                             | Phân tích hoạt động quản lý bộ nhớ           |
| Major Page Faults         | Page fault cần đọc dữ liệu từ backing storage                        | Phát hiện truy cập bộ nhớ có độ trễ cao      |
| Minor Page Faults         | Page fault không cần đọc dữ liệu từ backing storage                  | Phân tích hoạt động cấp phát và ánh xạ trang |
| Memory PSI                | Áp lực bộ nhớ theo Pressure Stall Information                        | Phát hiện workload phải chờ bộ nhớ           |
| OOM Events                | Sự kiện Out Of Memory                                                | Phát hiện hệ thống hoặc container hết bộ nhớ |
| OOM Killer                | Số lần tiến trình bị hệ điều hành tắt ép do hết RAM                  |                                              |
| Memory Allocation Failure | Lỗi cấp phát bộ nhớ                                                  | Phân tích sự cố ứng dụng hoặc kernel         |
| Dirty Pages               | Trang bộ nhớ đã thay đổi nhưng chưa được ghi hoàn toàn xuống storage | Theo dõi backlog ghi dữ liệu                 |
| Writeback Pages           | Trang đang được ghi xuống storage                                    | Phân tích áp lực writeback                   |

| Metric        | Ý nghĩa                                                  | Dùng để phát hiện                         |
| ------------- | -------------------------------------------------------- | ----------------------------------------- |
| Total Swap    | Tổng dung lượng swap                                     | Xác định cấu hình swap                    |
| Used Swap     | Dung lượng swap đang sử dụng                             | Theo dõi mức sử dụng swap                 |
| Free Swap     | Dung lượng swap còn trống                                | Phát hiện nguy cơ hết swap                |
| Swap In       | Tốc độ đưa trang từ swap vào RAM                         | Phân tích hoạt động swap                  |
| Swap Out      | Tốc độ đưa trang từ RAM ra swap                          | Phân tích áp lực bộ nhớ                   |
| Swap I/O Rate | Tốc độ đọc/ghi storage phục vụ swap                      | Theo dõi I/O do swap                      |
| Swap PSI      | Áp lực bộ nhớ có liên quan đến hoạt động reclaim và swap | Phát hiện suy giảm hiệu năng do thiếu RAM |

---
### Nhóm Disk & Storage Capacity

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|Total Filesystem Size|Tổng dung lượng filesystem|Biết quy mô lưu trữ|
|Used Space|Dung lượng đã sử dụng|Theo dõi tăng trưởng dữ liệu|
|Available Space|Dung lượng còn khả dụng|Phát hiện sắp hết dung lượng|
|Usage Percentage|Tỷ lệ dung lượng đã sử dụng|Cảnh báo theo ngưỡng|
|Free Inodes|Số inode còn trống|Phát hiện hết inode|
|Inode Usage (%)|Tỷ lệ inode đã sử dụng|Phát hiện quá nhiều file nhỏ|
|Filesystem Read-only Status|Filesystem có bị chuyển sang chỉ đọc không|Phát hiện lỗi filesystem hoặc storage|
|Mount Status|Trạng thái mount filesystem|Phát hiện mount bị mất|
|Mount Point Availability|Khả năng truy cập đường dẫn mount|Phát hiện mount không khả dụng|
|Disk Space Growth Rate|Tốc độ tăng dung lượng sử dụng|Dự báo thời điểm hết dung lượng|
|Estimated Time to Full|Thời gian ước tính đến khi đầy|Chủ động mở rộng lưu trữ|
|Reserved Space|Dung lượng được dành riêng, ví dụ cho root trên một số filesystem|Giải thích chênh lệch giữa free và available|
|Deleted-but-open Files|Dung lượng thuộc file đã xóa khỏi directory nhưng vẫn được tiến trình mở|Giải thích vì sao dung lượng chưa được giải phóng|

---
### Nhóm Disk I/O

- **Disk Utilization / Busy Time (%)**: Tỷ lệ thời gian ổ cứng bận xử lý yêu cầu. Nếu đạt $100\%$, ổ cứng đang bị nghẽn hoàn toàn.

- **Queue Length / Average Service Time**: Số lượng I/O request đang chờ xử lý trong hàng đợi và thời gian phản hồi trung bình của đĩa (ms).

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|Read Throughput|Tốc độ đọc dữ liệu, bytes/s|Đánh giá lưu lượng đọc|
|Write Throughput|Tốc độ ghi dữ liệu, bytes/s|Đánh giá lưu lượng ghi|
|Read IOPS|Số thao tác đọc mỗi giây|Đánh giá cường độ đọc|
|Write IOPS|Số thao tác ghi mỗi giây|Đánh giá cường độ ghi|
|Total IOPS|Tổng số thao tác đọc và ghi mỗi giây|Theo dõi hoạt động thiết bị|
|Read Latency|Thời gian trung bình cho thao tác đọc|Phát hiện đọc chậm|
|Write Latency|Thời gian trung bình cho thao tác ghi|Phát hiện ghi chậm|
|I/O Await|Thời gian trung bình của các I/O request|Đánh giá độ trễ thiết bị|
|I/O Queue Depth|Số I/O đang chờ hoặc đang xử lý|Phát hiện hàng đợi tăng|
|I/O Utilization|Tỷ lệ thời gian thiết bị bận xử lý I/O|Đánh giá mức bận của thiết bị|
|I/O In Progress|Số I/O đang được xử lý|Quan sát hoạt động tức thời|
|Merged Reads/Writes|Số request được gộp|Phân tích đặc tính workload|
|I/O Errors|Lỗi thao tác đọc/ghi|Phát hiện lỗi thiết bị hoặc đường dẫn|
|I/O Time|Thời gian thiết bị thực hiện I/O|Theo dõi mức độ bận|
|Discard/Trim Operations|Hoạt động discard trên thiết bị hỗ trợ|Theo dõi hoạt động quản lý block|
|Flush Operations|Thao tác flush dữ liệu hoặc cache xuống thiết bị|Phân tích workload ghi và độ trễ|

---
### Nhóm Network

- **Bandwidth Usage / Traffic**: Tốc độ nhận/gửi dữ liệu trên từng interface (`rx_bytes`, `tx_bytes` tính theo Mbps/Gbps).

- **Packets Per Second (PPS)**: Số lượng gói tin truyền nhận mỗi giây (`rx_packets`, `tx_packets`).

- **Network Errors & Drops**:
    - **Rx/Tx Errors**: Số gói tin hỏng hoặc lỗi vật lý.
    - **Rx/Tx Dropped**: Số gói tin bị bỏ qua do tràn hàng đợi card mạng (Network buffer/ring buffer saturation).

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|Interface Status|Trạng thái interface|Interface down|
|Link Status|Trạng thái kết nối vật lý hoặc virtual link|Mất kết nối|
|RX Bytes|Tổng bytes nhận|Theo dõi lưu lượng vào|
|TX Bytes|Tổng bytes gửi|Theo dõi lưu lượng ra|
|RX Throughput|Tốc độ nhận, bytes/s hoặc bits/s|Đánh giá lưu lượng vào|
|TX Throughput|Tốc độ gửi, bytes/s hoặc bits/s|Đánh giá lưu lượng ra|
|RX Packets|Tổng số packet nhận|Theo dõi số packet|
|TX Packets|Tổng số packet gửi|Theo dõi số packet|
|RX Packet Rate|Số packet nhận mỗi giây|Đánh giá cường độ traffic|
|TX Packet Rate|Số packet gửi mỗi giây|Đánh giá cường độ traffic|
|RX Errors|Lỗi khi nhận packet|Kiểm tra interface, driver hoặc đường truyền|
|TX Errors|Lỗi khi gửi packet|Kiểm tra interface hoặc driver|
|RX Dropped|Packet bị loại bỏ khi nhận|Phát hiện drop|
|TX Dropped|Packet bị loại bỏ khi gửi|Phát hiện drop|
|RX Overruns|Lỗi do khả năng xử lý bộ đệm nhận không đáp ứng|Kiểm tra tải và buffer|
|TX Carrier Errors|Lỗi liên quan tín hiệu hoặc carrier khi gửi|Kiểm tra đường truyền|
|Collision|Va chạm Ethernet trong môi trường có liên quan|Kiểm tra cấu hình hoặc thiết bị mạng|
|MTU|Maximum Transmission Unit|Phân tích vấn đề MTU|
|Interface Speed|Tốc độ link danh nghĩa|So sánh tải với năng lực link|
|Bandwidth Utilization|Tỷ lệ băng thông sử dụng|Phát hiện bão hòa đường truyền|

---
### Nhóm TCP/IP & Socket

- **TCP Connection States**: Số lượng kết nối ở các trạng thái `ESTABLISHED`, `TIME_WAIT`, `CLOSE_WAIT`, `SYN_SENT`, `LISTEN`.

- **Socket Usage**: Số lượng socket (TCP, UDP, Raw) đang mở.

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|TCP Connections Established|Số kết nối TCP đang established|Theo dõi kết nối hoạt động|
|TCP Connections in SYN-SENT|Kết nối đang chờ phản hồi SYN|Kết nối ra chưa hoàn tất|
|TCP Connections in SYN-RECV|Server đã nhận SYN và đang chờ hoàn tất handshake|Kết nối vào chưa hoàn tất|
|TCP Connections in TIME-WAIT|Kết nối chờ hết thời gian TIME-WAIT|Theo dõi churn của kết nối|
|TCP Connections in CLOSE-WAIT|Kết nối đang chờ ứng dụng đóng socket|Phát hiện ứng dụng có thể không đóng kết nối|
|TCP Retransmissions|Số lần truyền lại TCP|Packet loss, congestion hoặc vấn đề đường truyền|
|TCP Failed Connection Attempts|Số kết nối TCP thất bại|Phân tích lỗi kết nối|
|TCP Resets|Số TCP reset|Kết nối bị đóng bất thường|
|TCP Listen Overflows|Tình trạng overflow liên quan listen queue|Phát hiện server không xử lý kịp kết nối|
|TCP Listen Drops|Kết nối bị drop tại listen queue|Phát hiện quá tải tiếp nhận kết nối|
|Socket Usage|Số socket đang sử dụng|Theo dõi tài nguyên socket|
|Socket Allocation Failures|Lỗi cấp phát socket|Phát hiện thiếu tài nguyên|
|Open TCP Connections|Số kết nối TCP đang tồn tại|Theo dõi mức sử dụng kết nối|
|UDP In/Out Datagrams|Số datagram UDP nhận/gửi|Theo dõi lưu lượng UDP|
|UDP Receive Errors|Lỗi nhận UDP|Phát hiện socket buffer hoặc xử lý datagram|
|UDP Send Errors|Lỗi gửi UDP|Phát hiện lỗi gửi datagram|

---
### Nhóm Process & Service

- **Uptime**: Thời gian máy chủ hoạt động liên tục chưa restart.

- **Process Count**: Tổng số lượng tiến trình, bao gồm trạng thái `Running`, `Sleeping`, `Zombie`, `Stopped`.

- **File Descriptors (FDs)**: Số lượng file descriptor đang mở so với giới hạn `ulimit`. Hết FD sẽ khiến dịch vụ dừng nhận kết nối mới.

- **NTP Drift / Clock Offset**: Độ lệch thời gian giữa server và máy chủ NTP time (rất quan trọng với cluster, database).

- **System Temperature / Fan Speed**: Nhiệt độ CPU/Mainboard và tốc độ quạt (đối với Bare-metal/Physical Server).

| Metric                        | Ý nghĩa                              | Dùng để phát hiện                |
| ----------------------------- | ------------------------------------ | -------------------------------- |
| Process Count                 | Số tiến trình                        | Số process tăng bất thường       |
| Process State                 | Trạng thái tiến trình                | Zombie, sleeping, stopped        |
| Process CPU Usage             | CPU của một process                  | Xác định tiến trình tiêu thụ CPU |
| Process Memory RSS            | RAM vật lý đang resident của process | Theo dõi bộ nhớ vật lý           |
| Process Virtual Memory        | Không gian địa chỉ ảo                | Phân tích memory allocation      |
| Process Thread Count          | Số thread của process                | Theo dõi mức độ song song        |
| Process Open File Descriptors | Số file descriptor đang mở           | Phát hiện rò rỉ descriptor       |
| Process FD Limit              | Giới hạn file descriptor             | Phát hiện gần chạm giới hạn      |
| Process Start Time            | Thời điểm bắt đầu process            | Phân tích restart                |
| Process Restart Count         | Số lần restart                       | Phát hiện dịch vụ không ổn định  |
| Service Status                | Trạng thái dịch vụ                   | Phát hiện service stopped/failed |
| Service Uptime                | Thời gian dịch vụ hoạt động          | Theo dõi tính liên tục           |
| Service Response Time         | Thời gian phản hồi của dịch vụ       | Phát hiện service chậm           |
| Service Availability          | Khả năng truy cập dịch vụ            | Phát hiện downtime               |
| Systemd Failed Units          | Số unit systemd ở trạng thái failed  | Phát hiện lỗi dịch vụ            |

---
### Nhóm System Load & Scheduling

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|Load Average 1m|Load trung bình trong 1 phút|Tình trạng gần thời điểm hiện tại|
|Load Average 5m|Load trung bình trong 5 phút|Xu hướng ngắn hạn|
|Load Average 15m|Load trung bình trong 15 phút|Xu hướng dài hơn|
|Runnable Processes|Số tiến trình đang sẵn sàng chạy|Tranh chấp CPU|
|Blocked Processes|Số tiến trình ở trạng thái uninterruptible sleep|Có thể liên quan I/O hoặc tài nguyên khác|
|Context Switch Rate|Số context switch mỗi giây|Phân tích chi phí scheduling|
|Process Creation Rate|Tốc độ tạo tiến trình|Phát hiện workload tạo process bất thường|
|Thread Count|Tổng số thread|Theo dõi mức độ song song|
|Process Count|Tổng số process|Phát hiện số tiến trình tăng bất thường|
|CPU Pressure|Mức độ task phải chờ CPU|Đánh giá CPU contention|
|Memory Pressure|Mức độ task phải chờ tài nguyên bộ nhớ|Đánh giá memory contention|
|I/O Pressure|Mức độ task bị đình trệ do I/O|Đánh giá I/O contention|

---
### Nhóm Kernel & Operating System

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|System Uptime|Thời gian từ lần khởi động gần nhất|Theo dõi tính liên tục|
|System Boot Time|Thời điểm boot gần nhất|Phát hiện reboot ngoài dự kiến|
|Kernel Errors|Lỗi kernel|Điều tra sự cố hệ điều hành|
|Kernel Warnings|Cảnh báo kernel|Phát hiện bất thường|
|OOM Killer Events|Sự kiện kernel kết thúc process do thiếu bộ nhớ|Phát hiện memory exhaustion|
|File Descriptor Usage|Tổng file descriptor đang sử dụng|Phát hiện gần chạm giới hạn|
|Open File Limit|Giới hạn file descriptor hệ thống|Kiểm tra khả năng phục vụ|
|File Handles|Số file handle đang dùng và giới hạn liên quan|Phát hiện áp lực file handle|
|Inotify Watches/Instances|Tài nguyên theo dõi sự kiện file|Phát hiện ứng dụng vượt giới hạn|
|Kernel Thread Count|Số kernel thread|Theo dõi hoạt động hệ thống|
|Entropy Availability|Mức entropy khả dụng theo cơ chế và môi trường|Điều tra vấn đề liên quan random generation khi cần|
|Kernel Lockups|Dấu hiệu hệ thống kernel bị treo|Điều tra sự cố nghiêm trọng|
|Hardware Error Events|Sự kiện lỗi phần cứng được ghi nhận|Phát hiện lỗi CPU, RAM hoặc thiết bị|
|System Time Offset|Độ lệch thời gian hệ thống|Phát hiện đồng hồ lệch|

---
### Nhóm Hardware & Virtualization

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|CPU Temperature|Nhiệt độ CPU|Quá nhiệt|
|CPU Thermal Throttling|CPU bị giảm hiệu năng vì nhiệt độ hoặc giới hạn khác|Suy giảm hiệu năng|
|Fan Speed|Tốc độ quạt|Theo dõi hệ thống làm mát|
|Power Consumption|Công suất tiêu thụ, nếu thiết bị hỗ trợ|Phân tích điện năng|
|ECC Memory Errors|Lỗi RAM ECC được ghi nhận|Phát hiện lỗi bộ nhớ|
|Disk SMART Health|Thông tin sức khỏe ổ đĩa|Theo dõi nguy cơ hỏng ổ|
|Disk Wear Level|Chỉ số hao mòn thiết bị hỗ trợ|Theo dõi độ bền SSD|
|RAID Status|Trạng thái RAID|Phát hiện degraded array|
|RAID Rebuild Status|Tiến trình rebuild RAID|Theo dõi quá trình phục hồi|
|VM CPU Steal|Thời gian CPU bị hypervisor lấy|Phát hiện CPU contention|
|Hypervisor CPU Ready|Thời gian VM phải chờ được cấp CPU trên hypervisor|Phát hiện tranh chấp CPU|
|VM Memory Ballooning|Bộ nhớ bị thu hồi qua ballooning|Theo dõi áp lực bộ nhớ host|
|VM Memory Swapping|Hoạt động swap ở cấp hypervisor|Phát hiện host thiếu RAM|
|VM Disk Latency|Độ trễ I/O ở tầng ảo hóa|Phân tích storage path|
|VM Network Performance|Lưu lượng và lỗi mạng ảo|Điều tra network bottleneck|

---
### Nhóm Filesystem, Mount & Storage Availability

|Metric|Ý nghĩa|
|---|---|
|Mount Exists|Mount point có tồn tại|
|Mount Read/Write Status|Filesystem có khả năng đọc/ghi theo yêu cầu|
|Mount Availability|Đường dẫn mount có thể truy cập|
|NFS Mount Health|Trạng thái truy cập NFS|
|NFS Operation Latency|Độ trễ thao tác NFS|
|NFS RPC Errors|Lỗi RPC liên quan NFS|
|NFS Retransmissions|Số lần truyền lại request NFS|
|Storage Path Availability|Đường dẫn tới storage có hoạt động|
|Filesystem Error Events|Sự kiện lỗi filesystem|
|Filesystem Remount Events|Sự kiện filesystem chuyển trạng thái mount|
|Disk Space Forecast|Dự báo thời điểm hết dung lượng|
|Storage Capacity Growth|Tốc độ tăng dung lượng theo thời gian|

---
### Nhóm Web Server (Nginx/Apache)

|Metric|Ý nghĩa|Dùng để phát hiện|
|---|---|---|
|HTTP Request Rate|Số HTTP request mỗi giây|Theo dõi tải|
|HTTP Response Status Codes|Số lượng response theo status code|Phát hiện lỗi HTTP|
|HTTP 2xx Rate|Tỷ lệ phản hồi thành công|Theo dõi request thành công|
|HTTP 4xx Rate|Tỷ lệ lỗi phía client hoặc request|Phân tích lỗi request|
|HTTP 5xx Rate|Tỷ lệ lỗi phía server hoặc upstream|Phát hiện lỗi ứng dụng|
|HTTP Request Latency|Thời gian xử lý request|Phát hiện ứng dụng chậm|
|HTTP p50 Latency|Phân vị 50 của latency|Theo dõi trải nghiệm điển hình|
|HTTP p95 Latency|Phân vị 95 của latency|Phát hiện nhóm request chậm|
|HTTP p99 Latency|Phân vị 99 của latency|Phát hiện đuôi latency cao|
|Active Connections|Số kết nối đang hoạt động|Theo dõi tải kết nối|
|Accepted Connections|Tổng kết nối được chấp nhận|Theo dõi hoạt động kết nối|
|Handled Connections|Tổng kết nối đã xử lý|Theo dõi khả năng xử lý|
|Reading Connections|Kết nối đang đọc request header|Phân tích hoạt động kết nối|
|Writing Connections|Kết nối đang gửi response|Phân tích hoạt động gửi dữ liệu|
|Waiting Connections|Kết nối đang chờ request tiếp theo|Theo dõi keep-alive|
|Upstream Response Time|Thời gian phản hồi của upstream|Xác định backend chậm|
|Upstream Connection Errors|Lỗi kết nối tới backend|Phát hiện upstream không khả dụng|
|Request Body/Response Size|Kích thước dữ liệu request/response|Phân tích lưu lượng|
|Worker Process Status|Trạng thái worker|Phát hiện worker bất thường|
|Worker Connection Utilization|Mức sử dụng giới hạn kết nối của worker|Phát hiện gần chạm giới hạn|

---
### Nhóm Load Balancer (HAProxy)

|Metric|Ý nghĩa|
|---|---|
|Frontend Connections|Số kết nối ở frontend|
|Frontend Sessions|Số session đang hoạt động|
|Request Rate|Số request mỗi giây|
|Backend Connections|Số kết nối tới backend|
|Backend Queue|Số request hoặc kết nối đang chờ backend|
|Backend Queue Time|Thời gian chờ trong queue, nếu được cung cấp|
|Backend Response Time|Thời gian backend phản hồi|
|Backend Health Status|Trạng thái health check của backend|
|Healthy Backend Count|Số backend đang khỏe|
|Failed Health Checks|Số lần health check thất bại|
|Connection Errors|Lỗi thiết lập kết nối|
|Retry Count|Số lần retry|
|Redispatch Count|Số lần chuyển request sang server khác theo cơ chế redispatch|
|HTTP 4xx/5xx|Số phản hồi lỗi|
|Session Rate|Tốc độ tạo session|
|Connection Limit Usage|Mức sử dụng giới hạn kết nối|
|Max Connections Reached|Tình trạng chạm giới hạn kết nối|
|Load Balancer CPU/Memory|Tài nguyên của HAProxy|
|Keepalived State|Trạng thái MASTER/BACKUP hoặc trạng thái tương ứng|
|VIP Ownership/Availability|Khả năng tiếp nhận Virtual IP|
|Failover Count|Số lần chuyển vai trò hoặc VIP|

---
### Nhóm Database

|Metric|Ý nghĩa|
|---|---|
|Database Availability|Khả năng kết nối database|
|Active Connections|Số kết nối đang hoạt động|
|Total Connections|Tổng kết nối được tạo|
|Connection Utilization|Mức sử dụng giới hạn kết nối|
|Connection Errors|Lỗi kết nối|
|Query Rate|Số truy vấn mỗi giây|
|Query Latency|Thời gian xử lý truy vấn|
|Slow Query Count|Số truy vấn chậm|
|Query Error Rate|Tỷ lệ truy vấn lỗi|
|Transactions per Second|Số giao dịch mỗi giây|
|Commit Rate|Tốc độ commit|
|Rollback Rate|Tốc độ rollback|
|Lock Wait Time|Thời gian chờ lock|
|Deadlock Count|Số deadlock|
|Buffer/Cache Hit Ratio|Tỷ lệ truy cập thành công từ cache hoặc buffer theo định nghĩa của database|
|Database Memory Usage|Bộ nhớ database sử dụng|
|Database Disk I/O|Hoạt động đọc/ghi storage|
|Replication Lag|Độ trễ replication|
|Replication Health|Trạng thái replication|
|Database Size|Dung lượng dữ liệu|
|Database Growth Rate|Tốc độ tăng dữ liệu|
|Backup Status|Trạng thái backup|
|Backup Duration|Thời gian hoàn thành backup|
|Recovery Status|Trạng thái phục hồi khi có sự cố|

---
# Logging



