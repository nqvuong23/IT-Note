# Generals
## Distributed system

- **Tập hợp** các máy tính (node) độc lập **làm việc cùng nhau như một hệ thống duy nhất** , giao tiếp qua mạng. Để thực hiện một nhiệm vụ hoặc cung cấp một dịch vụ.

**Tại sao lại dùng hệ thống phân tán?**

- **Khả năng mở rộng (scalability)**: có thể thêm máy để xử lý nhiều tải hơn.
    
- **Tính sẵn sàng cao (availability)**: nếu một máy hỏng, các máy khác vẫn phục vụ.
    
- **Hiệu năng (throughput & latency)**: phân chia công việc để tăng tổng lượng xử lý.
    
- **Đảm bảo khoảng cách địa lý / gần người dùng**: đặt node ở nhiều vùng để giảm độ trễ hoặc tuân thủ luật (data locality).

**Các đặc tính cơ bản và khái niệm quan trọng:**

- **Tính phân tán (Distribution):** Dữ liệu và logic được phân bố trên nhiều node, không tập trung ở một nơi. Điều này tạo ra thách thức liên quan tới đồng bộ hóa và giao tiếp.
- **Giao tiếp qua mạng:** Các node giao tiếp bằng RPC/HTTP/Message Queue/... Mạng không đáng tin: trễ, mất gói, phân đoạn mạng (network partition) — phải thiết kế cho những tình huống đó.
- **Không đồng bộ (Asynchrony):** Các node hoạt động không đồng bộ — không có “global clock” chính xác. Ta phải quản lý thứ tự sự kiện bằng cơ chế thay thế (Lamport clock, vector clock).
- **Lỗi (Failures) và chịu lỗi (Fault tolerance):** Node có thể crash, restart, mất kết nối; phải thiết kế để phục hồi, tái phân phối công việc, hoặc có cơ chế retry/backoff.

**Cách quản lý dữ liệu phân tán**

- **Replication (Sao chép)**: giữ nhiều bản sao để tăng availability và đọc nhanh. Cần cơ chế đồng bộ (synchronous/asynchronous) và giải quyết xung đột.
    
- **Sharding (Partitioning)**: chia dataset theo key để mỗi node giữ 1 phần (scale ngang).
    
- **Leader-follower (primary-replica)**: một leader handle writes, replicas phục vụ read.
    
- **Multi-leader / leaderless**: write có thể đến nhiều leader (phức tạp hơn khi resolve conflict) hoặc không có leader (ví dụ Dynamo).

**Cách giao tiếp giữa dịch vụ / node:**

- **Synchronous RPC** (gọi và chờ trả lời) — đơn giản nhưng bị chậm/timeout.
    
- **Asynchronous messaging / message queue** (Kafka, RabbitMQ) — tách producers/consumers, tăng resilience.
    
- **Event-driven**: publish/subscribe, hệ event-sourced.  
    Giao thức và định dạng phổ biến: HTTP/REST, gRPC, AMQP, Kafka protocol, protobuf/JSON.

**Ví dụ hệ thống phân tán thực tế:**

- **Microservices architecture**: nhiều service nhỏ giao tiếp qua mạng.
    
- **Distributed databases**: Cassandra, MongoDB replica set, CockroachDB.
    
- **Distributed file systems**: HDFS, Ceph.
    
- **Message systems**: Kafka (log phân tán).
    
- **Kubernetes**: orchestrator cho container trên nhiều node.

---
## Fundamentals, laws and limitations

> **3 hướng tiếp cận cốt lõi** để giảm thời gian xử lý các bài toán nặng về tính toán (computation‑intensive tasks).

1. **Option 1: Optimization of the algorithms used (Tối ưu thuật toán)**

Nếu cải thiện thuật toán:
- Ít phép tính hơn
- Ít truy cập bộ nhớ hơn
- Ít thao tác dư thừa
→ Thời gian chạy giảm **rất mạnh**, đôi khi hơn cả việc nâng cấp phần cứng.

**Lưu ý:** Thuật toán không thể được tối ưu hóa vô hạn, nó có giới hạn nhất định và sẽ dừng lại ở mức độ nào đó.

2. **Option 2: Increased compute performance with faster CPUs (CPU mạnh hơn)**

Giữ nguyên chương trình, **chạy trên phần cứng mạnh hơn**:
- CPU xung nhịp cao hơn
- Nhiều core hơn
- Kiến trúc CPU mới hơn

Giới hạn quan trọng
- **CPU clock speed không tăng mãi** (giới hạn vật lý)
- Sức mạnh tính toán của máy tính không thể tăng vô hạn
- Nhiều chương trình **không tận dụng được đa core**
- Chi phí phần cứng cao.
- The memory bus trở thành một bottleneck

Ví dụ
- Chạy code trên laptop → server
- Từ CPU 2 core → 8 core

3. **Option 3: Using more than just a single computer system (Dùng nhiều máy tính – Distributed / Parallel Computing)**

Thay vì 1 máy làm tất cả → **nhiều máy cùng xử lý**:
- Parallel Computing (đa nhân, đa CPU)
- Distributed Systems (cluster, cloud)

Ví dụ thực tế
- Hadoop / Spark xử lý Big Data
- Microservices
- Cloud computing (AWS, GCP)

Thách thức
- Tốc độ truyền dữ liệu qua mạng (latency)
- Đồng bộ dữ liệu
- Hiệu năng của các nodes
- Lỗi hệ thống (1 node chết)
- Công tác bảo trì và quản lý các hệ thống được kết nối phức tạp hơn.

### Moore’s law

> **Số lượng transistor trên một con chip sẽ tăng gấp đôi sau khoảng 18–24 tháng.**

Hệ quả trực tiếp:
- CPU ngày càng mạnh hơn
- Giá thành trên mỗi đơn vị tính toán giảm

Ý nghĩa
- Là lý do lịch sử vì sao **Option 2: Faster CPUs** từng rất hiệu quả
- Trong nhiều năm, phần mềm **tự động nhanh hơn** mà không cần sửa code

Giới hạn hiện nay:
- Chạm ngưỡng vật lý (nhiệt, kích thước transistor)
- Clock speed không còn tăng mạnh
- Chuyển hướng sang:
    - Multi-core CPUs
    - Parallel & Distributed Computing

⚠️ Lưu ý: Đây **không phải định luật vật lý**, mà là quan sát mang tính kinh nghiệm.

### Amdahl’s law

**Amdahl’s Law** mô tả giới hạn tăng tốc của chương trình được thực thi song song trên multiple CPUs:

> Theo Amdahl, nếu chỉ một phần chương trình có thể chạy song song, thì tốc độ tổng thể bị giới hạn bởi phần chạy tuần tự.

Công thức the maximum acceleration: $Speedup: S(N) = 1 / ( (1 − P) + P / N )$

Trong đó:
- `P`: tỷ lệ chương trình có thể song song hóa
- `1-P`: tỷ lệ chương trình chạy tuần tự
- `N`: số processor

**Ví dụ**
Giả sử
- 70% chương trình song song được (P = 0.7)
- Dùng 10 CPU

Speedup ≈ 1 / (0.3 + 0.07) ≈ 2.7

➡️ Dùng 10 CPU nhưng chỉ nhanh hơn ~ 2.7 lần.

Ý nghĩa
- Thêm CPU **không đảm bảo** tăng tốc tuyến tính
- Phần tuần tự là nút thắt cổ chai (bottleneck)
### Granularity

**Granularity** mô tả **độ lớn của mỗi task** trong hệ song song / phân bố.
- **Fine-grained**: nhiều task nhỏ
- **Coarse-grained**: ít task nhưng lớn

| Loại           | Đặc điểm                               | Ưu điểm          | Nhược điểm   |
| -------------- | -------------------------------------- | ---------------- | ------------ |
| Fine-grained   | Nhiều task nhỏ, giao tiếp thường xuyên | Cân bằng tải tốt | Overhead cao |
| Coarse-grained | Task lớn, ít giao tiếp                 | Overhead thấp    | Khó cân bằng |
📌 **Cloud & cluster thường dùng coarse-grained parallelism**.

### Gustafson’s law

**Gustafson’s Law** đưa ra góc nhìn lạc quan hơn Amdahl:

> **Tốc độ thực thi của một tác vụ có thể được cải thiện tỷ lệ thuận với số bộ xử lý (CPU) được thêm vào, miễn là khối lượng công việc (bài toán) cũng được tăng lên tương ứng**.


Công thức
Scaled Speedup: $S(N) = N − (1 − P)(N − 1)$

Trong đó:
- P: phần song song hóa
- N: số processor

Ý nghĩa
- Phù hợp với Big Data, AI, scientific computing
- Thực tế: ta thường muốn **xử lý nhiều dữ liệu hơn**, không chỉ nhanh hơn

---
## Parallel computers

### Shared memory

**Shared memory** là mô hình máy song song trong đó **tất cả các processor / core cùng truy cập vào một không gian bộ nhớ chung**. Bộ nhớ được truy cập thông qua `interconnect`
- Mỗi processor có thể đọc/ghi cùng một biến
- Việc trao đổi dữ liệu diễn ra **thông qua bộ nhớ**, không đi qua mạng

Kiến trúc điển hình
- Multi-core CPU
- SMP (Symmetric Multiprocessing): cho phép phân phối động các tiến trình đang chạy cho tất cả các CPU khả dụng.
- Asymmetric multiprocessing: mỗi CPU phải được phân công 1 task cố định: 1 hoặc nhiều CPU sẽ chạy hệ điều hành, các CPU còn lại chạy các tiến trình khác
- NUMA (Non-Uniform Memory Access – biến thể nâng cao)

![[Pasted image 20260317155356.png]]

Ưu điểm
- Lập trình **dễ hiểu** (shared variables)
- Độ trễ thấp (không đi qua network)
- Phù hợp với fine-grained parallelism
- Mỗi node độc lập

Nhược điểm
- Khó mở rộng (scalability kém)
- Dễ xảy ra race condition
- Bottleneck tại bộ nhớ chung

### Distributed memory

**Distributed memory** là mô hình trong đó **mỗi processor / node có bộ nhớ riêng**, không thể truy cập trực tiếp bộ nhớ của node khác. Muốn trao đổi dữ liệu → phải **gửi thông điệp (message passing) thông qua kết nối mạng**

Kiến trúc điển hình
- Cluster
- Supercomputer
- Cloud systems

![[Pasted image 20260317155403.png]]

 Ưu điểm
- Scalability rất tốt
- Phù hợp bài toán lớn (Big Data, HPC)
- Không có race condition trên bộ nhớ chung

Nhược điểm
- Lập trình phức tạp hơn
- Độ trễ mạng cao hơn memory access
- Debug khó

---
## Race condition

**Race condition** xảy ra khi **nhiều thread hoặc process cùng truy cập và cập nhật một tài nguyên dùng chung**, và **kết quả cuối cùng phụ thuộc vào thứ tự thực thi** (timing).

Nói ngắn gọn:

> Ai chạy trước – ai chạy sau sẽ quyết định kết quả ⇒ kết quả **không xác định (non-deterministic)**.

Vì sao race condition xảy ra?
- Có **shared data** (biến, vùng nhớ chung)
- Có **concurrent execution** (nhiều thread chạy song song)
- **Không có hoặc thiếu cơ chế đồng bộ**

Giả sử biến chung `counter = 0`
- Thread A: đọc counter (0)
- Thread B: đọc counter (0)
- A tăng +1 → ghi 1
- B tăng +1 → ghi 1

➡️ Kết quả mong đợi: 2, nhưng thực tế: **1**

Cách tránh race condition
- Mutex / Lock
- Semaphore
- Atomic operations
- Giảm dùng shared state

---
## Bottleneck

**Bottleneck** (nút thắt cổ chai):
- là một điểm nghẽn, một khâu hoặc một yếu tố có năng lực xử lý thấp nhất trong một hệ thống, quy trình, khiến tốc độ chung của toàn bộ hệ thống bị chậm lại, giảm năng suất và gây ứ đọng công việc.

Một số bottleneck phổ biến:
- Phần code **tuần tự** (Amdahl’s Law)
- Bộ nhớ dùng chung
- I/O (disk, network)
- Một node trung tâm (master)

Ví dụ
- 1 đoạn code chạy tuần tự chiếm 20% → speedup bị giới hạn
- 10 thread cùng truy cập một lock → các thread phải chờ

Cách giảm bottleneck
- Giảm phần tuần tự
- Giảm contention trên lock
- Phân tán workload tốt hơn
- Tránh single point of failure

### Von Neumann Bottleneck

**Von Neumann Bottleneck** là nút thắt hiệu năng xuất phát từ **kiến trúc Von Neumann**, trong đó: CPU (processor), Bộ nhớ (memory) được kết nối với nhau bằng **một kênh truyền chung (bus)**.

> CPU chỉ có thể **lấy dữ liệu hoặc lệnh** từ bộ nhớ **theo từng bước**, dẫn đến việc CPU phải chờ bộ nhớ.

Nói ngắn gọn:

> CPU ngày càng nhanh nhưng **tốc độ truy cập bộ nhớ không theo kịp**.


![[Pasted image 20260317155418.png]]

➡️ Bus trở thành **bottleneck**.

**Vì sao gọi là “bottleneck”?**

- CPU có thể xử lý hàng tỷ phép tính/giây
- Nhưng:
    - Memory access chậm hơn nhiều
    - Bus có băng thông giới hạn

➡️ CPU thường xuyên ở trạng thái **idle (chờ dữ liệu)**.

**Biểu hiện thực tế**

- CPU utilization thấp dù CPU rất mạnh
- Chương trình bị giới hạn bởi memory access, không phải compute
- Thêm CPU nhanh hơn **không cải thiện nhiều hiệu năng** (nhược điểm của option 2)


---
## Cold Start và Warm Start

**💡 Bối cảnh:**
Trong các nền tảng FaaS, mỗi **Action** được chạy **trong một container tạm thời (ephemeral container)**.  
Container này được **tạo tự động** bởi Invoker khi có yêu cầu gọi Action.

- **Cold Start**: Là **lần đầu tiên** một Action được chạy, khi **chưa có container nào tồn tại** cho Action đó. FaaS phải **tạo mới container, load code, runtime, và khởi động môi trường** trước khi chạy.
- **Warm Start**: Là khi **Action được gọi lại** trong lúc **container cũ vẫn còn tồn tại trong bộ nhớ** (chưa bị hủy). Invoker chỉ **tái sử dụng container**, **bỏ qua toàn bộ bước init**, nên chạy **gần như tức thì**.

---
## Overhead

**Overhead** là **phần chi phí phát sinh thêm** (không trực tiếp tạo ra giá trị xử lý chính), nhưng **bắt buộc phải có** để hệ thống **hoạt động, quản lý, điều phối và đảm bảo tính đúng đắn**.

> Nói đơn giản:  
> 👉 _Overhead = những thứ “phải làm thêm” ngoài việc xử lý nghiệp vụ chính_

**Ví dụ rất dễ hiểu**

Bạn muốn **tính tổng 2 số** trong cloud:
- Việc **tính toán thực sự**:  
    → `a + b` (rất nhanh)

- Nhưng trong cloud, hệ thống còn phải:
    - Gửi request qua mạng
    - Xác thực user
    - Load container / VM
    - Ghi log
    - Đồng bộ dữ liệu
    - Theo dõi health check

➡️ **Toàn bộ phần “làm thêm” này gọi là overhead**

Vấn đề **overhead** (chi phí/gánh nặng) trong **ảo hóa** là việc lớp phần mềm ảo hóa (hypervisor) tiêu tốn một phần tài nguyên hệ thống (CPU, RAM, I/O) để quản lý và vận hành các máy ảo (VMs), dẫn đến hiệu năng giảm nhẹ so với chạy trực tiếp trên phần cứng vật lý, chủ yếu do quá trình dịch và ánh xạ địa chỉ bộ nhớ.

- **Chi phí quản lý Hypervisor:** Bản thân phần mềm ảo hóa cần tài nguyên để hoạt động, lập lịch, và điều phối giữa các máy ảo, lấy đi một phần tài nguyên có sẵn của máy chủ vật lý.
- **Dịch địa chỉ bộ nhớ (Memory Address Translation):** Đây là một nguồn overhead lớn, khi hypervisor phải liên tục dịch giữa không gian địa chỉ ảo của VM và địa chỉ vật lý thực, tạo ra gánh nặng cho CPU và bộ nhớ.
- **Độ trễ I/O** Việc truy cập thiết bị ngoại vi (ổ đĩa, mạng) qua hypervisor cũng có thể chậm hơn so với truy cập trực tiếp.

**Cách giảm thiểu Overhead:**

- **Sử dụng công nghệ hỗ trợ phần cứng (SLAT)**
- **Tối ưu hóa Hypervisor:** Lựa chọn loại hypervisor phù hợp và cấu hình nó hiệu quả.
- **Phần cứng mạnh mẽ:** Máy chủ vật lý có cấu hình CPU, RAM, và I/O mạnh sẽ dễ dàng gánh vác phần overhead hơn.

---
**Single point of failure** = Nó là **một thành phần mà nếu thành phần đó hỏng, toàn bộ hệ thống hoặc một phần quan trọng của hệ thống sẽ ngừng hoạt động**.

| Thành phần               | Có thể là SPOF khi...                              |
| ------------------------ | -------------------------------------------------- |
| Database                 | Chỉ có một DB instance                             |
| Load Balancer            | Chỉ có một LB                                      |
| Router                   | Chỉ có một router kết nối mạng                     |
| DNS Server               | Chỉ có một DNS server                              |
| Power supply             | Chỉ có một nguồn điện                              |
| Kubernetes control plane | Chỉ có một control-plane node                      |
| EC2                      | Application chỉ chạy trên một EC2                  |
| Storage                  | Chỉ có một nơi lưu dữ liệu                         |
| Internet gateway         | Kiến trúc phụ thuộc vào một đường kết nối duy nhất |

Mục tiêu của **High Availability (HA)** là **loại bỏ hoặc giảm SPOF**.

---
# Function as a Service (FaaS)

**FaaS**: là một mô hình điện toán đám mây **serverless**, nơi bạn có thể thực thi các đoạn mã nguồn (gọi là hàm – **function**) để phản hồi lại các sự kiện mà không cần trực tiếp quản lý cơ sở hạ tầng máy chủ bên dưới (gọi là **hướng sự kiện (event-driven)**). Các **cloud provider** sẽ lo việc này cho bạn.

Đặc điểm cốt lõi
- **Event-driven**: hàm được kích hoạt bởi sự kiện (HTTP request, file upload, message, timer…)
    
- **Stateless**: mỗi lần gọi hàm không giữ trạng thái (state) lâu dài
    
- **Auto-scaling**: tự động tăng/giảm số lượng instance
    
- **Pay-per-use**: trả tiền theo số lần gọi & thời gian chạy

**💡 Ví dụ:**
- Bạn viết 1 function (ví dụ `backupFile()` trong Node.js hoặc Python).
- Bạn **deploy** function đó lên nền tảng FaaS (ví dụ OpenFaaS, AWS Lambda...).
- Bạn **gắn function với một sự kiện** (Trigger) như:
    - Lịch hẹn giờ (cron)
    - Gọi từ REST API
    - File mới upload vào storage
    - Tin nhắn từ Kafka topic
- Khi event xảy ra → nền tảng sẽ:
    - Tự động **khởi tạo container** mới,
    - **Thực thi function**,
    - **Trả kết quả** và **giải phóng tài nguyên** sau khi xong.

**Các thành phần chính:**

- Event source (API Gateway, queue, storage…)
    
- Function runtime (Node.js, Python, Java…)
    
- External services (DB, cache, object storage)

![[Pasted image 20260317155435.png]]

## Serverless

**Serverless**: không có nghĩa là không có server, mà nghĩa là 👉 Developer **không cần quản lý máy chủ** (server, scaling, patch, OS, networking, v.v.).  Nền tảng (như OpenWhisk, AWS Lambda, Google Cloud Functions) sẽ **tự động lo phần đó**.

**💡 Ví dụ:**

Trước đây, để xử lý 1 request API, bạn phải:
- Cài server, thiết lập môi trường, scaling khi tải tăng cao.
- Duy trì 24/7 dù không có request nào.

Với **serverless**:
- Bạn chỉ viết **1 hàm (function)** thực hiện logic mong muốn (VD: sao lưu file, gửi email, xử lý ảnh…).
- Nền tảng **chỉ chạy hàm đó khi có sự kiện xảy ra (trigger)**.
- Khi không có request thì không chạy → **tài nguyên = 0**, tiết kiệm chi phí.

---
# Cluster Computing

Cluster Computing là một loại hình **tính toán song song (parallel computing)** dựa trên các hệ thống có **bộ nhớ phân bố (distributed memory)**.

- **Cấu trúc:** Một cụm (cluster) bao gồm ít nhất **2 nút (nodes)**.
    
- **Tính độc lập:** Mỗi nút bản chất là một hệ thống máy tính độc lập (có CPU, RAM, OS riêng).
    
- **Kết nối:** Các nút này "nói chuyện" với nhau thông qua mạng máy tính (Computer Network).

> **Ghi nhớ nhanh:** Cluster = Nhiều máy tính độc lập + Mạng kết nối + Làm việc chung để giải quyết một bài toán.

Trong các hệ thống Cluster hiện đại, người ta thường tổ chức theo mô hình tập trung:

- **Master Node (Nút điều khiển):** Đóng vai trò "nhạc trưởng", phân phối công việc và kiểm soát các nút con.
    
- **Shared Storage (Lưu trữ dùng chung):** Các nút thường truy cập vào một vùng dữ liệu chung để đảm bảo tính nhất quán khi xử lý song song.

## Homogeneous vs Heterogeneous Clusters

Đây là cách phân loại dựa trên tính chất phần cứng và phần mềm của các nút trong cụm:

- **Homogeneous Cluster (Cụm đồng nhất):**
    
    - **Đặc điểm:** Tất cả các nút trong cụm đều có phần cứng giống hệt nhau (cùng loại CPU, cùng dung lượng RAM, cùng loại card mạng) và chạy cùng một hệ điều hành (cùng phiên bản, cùng cấu hình).
        
    - **Ưu điểm:** Dễ quản lý, dễ lập lịch (scheduling) vì hiệu năng các nút là như nhau. Việc dự đoán thời gian hoàn thành công việc chính xác hơn.
        
- **Heterogeneous Cluster (Cụm không đồng nhất):**
    
    - **Đặc điểm:** Các nút có sự khác biệt về phần cứng (ví dụ: nút dùng Intel, nút dùng AMD, nút có GPU, nút không có) hoặc khác biệt về phần mềm (ví dụ: trộn lẫn các phiên bản Linux khác nhau hoặc giữa Windows và Linux).
        
    - **Ưu điểm:** Tận dụng được các nguồn tài nguyên sẵn có (như mô hình COW/NOW).
        
    - **Nhược điểm:** Khó quản lý, lập lịch phức tạp hơn vì phải tính toán đến sự chênh lệch hiệu năng giữa các nút để tránh hiện tượng "nút nhanh chờ nút chậm".

![[Pasted image 20260317155457.png]]

➡️ Trong thực tế: việc xây dựng một heterogeneous cluster là 1 ý tưởng tồi tệ, việc quản trị heterogeneous cluster là vô cùng khó khăn

---
## Glass-house vs Campus-wide

**"Glass-house"** và **"Campus-wide"** dùng để mô tả **phạm vi vật lý (physical distance)** và cách triển khai các node trong một cụm để đảm bảo tính sẵn sàng cao (High Availability - HA) và khả năng khôi phục sau thảm họa (Disaster Recovery).

1. **Glass-house Cluster**

- mô hình triển khai truyền thống và phổ biến nhất
- **Vị trí vật lý:** Tất cả các node trong Cluster (server, storage, switch) đều nằm trong **cùng một phòng server** hoặc cùng một Data Center đơn lẻ.
- **Khoảng cách:** Rất ngắn (thường chỉ vài mét đến vài chục mét), kết nối bằng cáp mạng tiêu chuẩn (Ethernet, Fiber Channel).
- **Ưu điểm:**
    - **Độ trễ (Latency) cực thấp:** Việc trao đổi dữ liệu (heartbeat) và đồng bộ hóa giữa các node diễn ra gần như tức thời.
    - **Chi phí thấp:** Không cần đường truyền chuyên dụng hay thiết bị khuếch đại tín hiệu đắt tiền.
    - **Quản trị dễ dàng:** Kỹ thuật viên có thể tiếp cận tất cả thiết bị tại một điểm duy nhất.
	
- **Nhược điểm:**
    - **Rủi ro tập trung:** Nếu phòng server gặp sự cố lớn (cháy nổ, ngập lụt, mất điện toàn bộ tòa nhà), toàn bộ cụm Cluster sẽ sụp đổ.

2. **Campus-wide Cluster**

- phân tán các node ra các vị trí khác nhau trong cùng một khu vực (campus).
- **Vị trí vật lý:** Các node được đặt ở các **tòa nhà khác nhau** hoặc các phòng máy khác nhau trong cùng một khuôn viên (ví dụ: khu đại học, khu công nghiệp, hoặc các tòa nhà cách nhau vài km).
- **Khoảng cách:** Thường dao động từ vài trăm mét đến khoảng **10km - 20km**, kết nối qua cáp quang (Fiber Optic) tốc độ cao.
- Cần hệ thống lưu trữ có khả năng đồng bộ dữ liệu giữa hai tòa nhà (Mirroring hoặc Replication).
- Sử dụng mạng SAN (Storage Area Network) kéo dài.
- **Ưu điểm:**
    - **Kháng thảm họa cục bộ:** Nếu tòa nhà A bị hỏa hoạn, các node ở tòa nhà B vẫn hoạt động bình thường, giúp dịch vụ không bị gián đoạn.
    - **Tính sẵn sàng cao hơn:** Bảo vệ hệ thống khỏi các lỗi hạ tầng như mất điện lưới của một tòa nhà cụ thể.
        
- **Nhược điểm:**
    - **Độ trễ tăng:** Khoảng cách xa hơn dẫn đến việc đồng bộ dữ liệu tốn thời gian hơn (dù rất nhỏ).
    - **Chi phí cao:** Tốn kém cho hạ tầng cáp quang riêng và thiết bị mạng chuyên dụng.

---
## High Availability Clustering (HA Cluster)

Mục tiêu chính: Tính sẵn sàng cao (Uptime)

- Đây là loại Cluster sẽ gặp nhiều nhất trong các dự án backend.
- Mục đích của nó không phải là làm cho hệ thống chạy nhanh hơn, mà là làm cho hệ thống **không bao giờ chết**.
- **Cách hoạt động:** Gồm ít nhất 2 node. Nếu một node gặp sự cố (hỏng phần cứng, lỗi phần mềm), node còn lại sẽ tự động tiếp quản công việc ngay lập tức (**Failover**).
- **Chỉ số đo lường:** Thường dùng quy tắc "các số 9" (ví dụ: 99.999% uptime).
- **Ví dụ thực tế:** Cụm Database MySQL (Master-Slave), hệ thống thanh toán ngân hàng, các trang thương mại điện tử lớn.

### Active/Passive vs. Active/Active

Đây là hai chế độ vận hành chính của các node trong một cụm Cluster.

- **Active/Passive (Dự phòng nóng):**
    - **Cơ chế:** Chỉ có một node (Active) thực sự xử lý yêu cầu. Node còn lại (Passive) đứng đợi ở trạng thái chờ.
    - **Ưu điểm:** Cấu hình đơn giản, không lo lắng về việc xung đột dữ liệu.
    - **Nhược điểm:** Lãng phí tài nguyên (một server chỉ ngồi chơi xơi nước cho đến khi có sự cố).

- **Active/Active (Cùng hoạt động):**
    - **Cơ chế:** Tất cả các node đều xử lý yêu cầu cùng một lúc. Thường có một bộ cân bằng tải (Load Balancer) đứng trước để chia việc.
    - **Ưu điểm:** Tận dụng tối đa sức mạnh phần cứng, tăng hiệu năng tổng thể.
    - **Nhược điểm:** Phức tạp trong việc đồng bộ trạng thái (Session) và dữ liệu giữa các node.

### Failover và Failback

Đây là quá trình chuyển dịch quyền điều khiển khi có sự thay đổi về trạng thái của node.

- **Failover (Chuyển vùng lỗi):** Là quá trình tự động chuyển các tác vụ từ một node đang bị lỗi sang một node còn sống. Mục tiêu là để người dùng không nhận ra hệ thống vừa gặp sự cố.

- **Failback (Phục hồi):** Sau khi bạn đã sửa xong node bị lỗi và đưa nó quay trở lại cụm, quá trình chuyển trả lại quyền điều khiển (hoặc một phần tải) cho node đó được gọi là Failback.

### Split Brain

Đây là cơn ác mộng lớn nhất trong quản trị Cluster.

- **Vấn đề:** Xảy ra khi kết nối mạng giữa các node bị đứt (nhưng các node vẫn sống). Lúc này, node Passive tưởng node Active đã chết nên tự nhảy lên làm Master. Node Active vẫn đang chạy cũng tưởng mình là Master.
    
- **Hậu quả:** Cả hai node cùng ghi dữ liệu vào database hoặc cùng xử lý một tác vụ, dẫn đến **xung đột và hỏng dữ liệu (Data Corruption)** nghiêm trọng.
    
- **Giải pháp:** Thường dùng cơ chế **Quorum** (Biểu quyết số đông) hoặc **STONITH** (Shoot The Other Node In The Head - tức là một node sẽ "giết" node kia bằng cách ngắt nguồn điện nếu nghi ngờ có sự cố mạng).

### Shared Nothing Architecture (với DRBD)

Trong kiến trúc này, các node không dùng chung bất cứ thứ gì về mặt vật lý. Mỗi server có CPU, RAM và **ổ cứng riêng**.

**Cách hoạt động:** Khi backend của bạn ghi một file hoặc một bản ghi database xuống ổ cứng của Node A, DRBD sẽ ngay lập tức copy dữ liệu đó qua mạng và ghi xuống ổ cứng của Node B.

**Ưu điểm:** Không có điểm yếu tập trung (Single Point of Failure). Nếu hỏng ổ cứng ở Node A, Node B vẫn có bản sao dữ liệu y hệt.

### Shared Disk Architecture

Ngược lại với Shared Nothing, ở đây tất cả các node đều kết nối chung vào một hệ thống lưu trữ tập trung (thường là **SAN - Storage Area Network** hoặc **NAS**).

**Cơ chế:** Các node chỉ đảm nhận việc xử lý (CPU/RAM), còn dữ liệu thực sự nằm ở một tủ đĩa dùng chung bên ngoài.

**Ưu điểm:** Dễ quản lý dữ liệu tập trung, việc mở rộng thêm node xử lý rất nhanh chóng.

**Nhược điểm:** Hệ thống lưu trữ chung (Shared Disk) trở thành "điểm yếu chí mạng". Nếu tủ đĩa này hỏng, toàn bộ cụm Cluster sẽ sụp đổ. Do đó, tủ đĩa này cũng thường phải được xây dựng cực kỳ đắt tiền với cơ chế dự phòng riêng.

![[Pasted image 20260317155514.png]]

---
## High Performance Clustering (HPC Cluster)

Mục tiêu chính: Sức mạnh tính toán cực lớn (Computing Power)

HPC Cluster (thường gọi là siêu máy tính) được thiết kế để giải quyết một bài toán khổng lồ bằng cách chia nhỏ nó ra và cho nhiều node xử lý cùng một lúc (**Parallel Processing**).

**Cách hoạt động:** Các node trong cụm này yêu cầu kết nối mạng cực nhanh (như InfiniBand) để trao đổi dữ liệu liên tục khi đang tính toán. Nếu HA quan tâm đến việc "sống sót", thì HPC quan tâm đến việc "tốc độ hoàn thành một bài toán".

**Chỉ số đo lường:** FLOPS (Floating-point Operations Per Second - Số phép tính dấu phẩy động mỗi giây).

**Ví dụ thực tế:** Dự báo thời tiết, mô phỏng va chạm xe hơi, nghiên cứu vaccine/DNA, hoặc huấn luyện các mô hình AI (LLM).

### COW và NOW

Đây là hai cách tiếp cận chính trong việc kết nối các máy trạm (workstations) để tạo thành một siêu máy tính ảo.

- **COW (Cluster of Workstations - Cụm các máy trạm):**
    - **Khái niệm:** Là một nhóm các máy trạm được kết nối với nhau thông qua một mạng cục bộ (LAN) **tốc độ cao và chuyên dụng**.
    - **Đặc điểm:** Các máy tính trong COW thường nằm trong cùng một phòng hoặc một tòa nhà. Chúng thường được coi là một tài nguyên thống nhất cho các tác vụ tính toán song song.
    - **Mục tiêu:** Thay thế các siêu máy tính đắt tiền bằng cách sử dụng các máy trạm thương mại (off-the-shelf) có sẵn.

- **NOW (Network of Workstations - Mạng các máy trạm):**
    - **Khái niệm:** Tương tự như COW, nhưng NOW tận dụng mạng lưới máy trạm **có sẵn** trong một tổ chức (ví dụ: máy tính của nhân viên trong văn phòng).
    - **Đặc điểm:** Các máy tính trong NOW không nhất thiết phải dành riêng cho việc tính toán. Hệ thống sẽ "thu hoạch" các chu kỳ CPU nhàn rỗi (idle cycles) khi người dùng không sử dụng máy để thực hiện các phần của bài toán lớn.
    - **Mục tiêu:** Tận dụng tối đa nguồn lực phần cứng hiện có mà không cần đầu tư thêm cụm máy chủ chuyên dụng.

### Beowulf và Wulfpack

1. **Beowulf Cluster**

- không phải là một phần mềm cụ thể, mà là một **triết lý thiết kế** kiến trúc cluster.
- **Nguồn gốc:** Được phát triển tại NASA vào năm 1994 để xây dựng siêu máy tính giá rẻ.
- **Phần cứng thương mại (Commodity Hardware):** Sử dụng các PC thông thường, card mạng Ethernet phổ biến.
- **Phần mềm mã nguồn mở:** Chạy trên hệ điều hành Linux hoặc FreeBSD.
- **Mạng riêng biệt:** Các node tính toán thường nằm trong một mạng riêng, không kết nối trực tiếp với mạng bên ngoài (chỉ thông qua một node điều khiển - Master Node).
- **Thư viện lập trình:** Sử dụng các thư viện như **MPI (Message Passing Interface)** hoặc **PVM** để các máy tính có thể "nói chuyện" và chia sẻ dữ liệu với nhau.

2. **Wulfpack**

- **Khái niệm:** Thường được hiểu là một biến thể hoặc một dự án cụ thể (thường liên quan đến Đại học Bang North Carolina - NCSU) nhằm mục đích giáo dục và nghiên cứu.
- Wulfpack tập trung vào việc tạo ra các công cụ quản lý cluster dễ sử dụng cho sinh viên và nhà nghiên cứu.
- Nó thường đi kèm với các script cấu hình tự động, giúp việc biến một nhóm máy tính thành một cụm Beowulf trở nên nhanh chóng hơn.
- **Mục tiêu:** Giảm bớt rào cản kỹ thuật trong việc thiết lập và quản trị các cụm máy tính phức tạp.

---
## High Throughput Clustering (HTC Cluster)

Mục tiêu chính: Thông lượng công việc lớn (High Throughput)

Khác với HPC tập trung vào việc giải quyết **một bài toán khó nhanh nhất**, HTC tập trung vào việc giải quyết **các bài toán nhỏ nhiều nhất** trong một khoảng thời gian dài.

**Cách hoạt động:** Nó tận dụng các tài nguyên nhàn rỗi để chạy hàng triệu tác vụ độc lập. Các tác vụ này không cần giao tiếp với nhau (khác với HPC). 

Nó giống như việc bạn có 1000 nhân viên, mỗi người làm một hồ sơ riêng biệt thay vì 1000 người cùng tập trung xây một cái móng nhà.

**Chỉ số đo lường:** Số lượng tác vụ hoàn thành mỗi tháng/năm.

**Ví dụ thực tế:** Phân tích dữ liệu tài chính hàng triệu giao dịch, render các bộ phim hoạt hình 3D (mỗi node render 1 khung hình), hoặc phân tích dữ liệu từ các máy gia tốc hạt.

---
# Elastic Computing

**Elastic computing** là khả năng của một hệ thống **tự động điều chỉnh tài nguyên tính toán** (CPU, RAM, storage, network, số instance…) **tăng hoặc giảm theo nhu cầu thực tế** trong quá trình chạy.

**Elastic vs Scalable**

|Tiêu chí|Elastic|Scalable|
|---|---|---|
|Thời gian|Gần thời gian thực|Thường theo kế hoạch|
|Mức độ|Tự động|Có thể thủ công|
|Mục tiêu|Tối ưu chi phí & hiệu năng|Mở rộng khả năng xử lý|

👉 Elastic là **một dạng nâng cao của scalability**.

**Các hình thức Elastic Computing**

1. **Vertical Elasticity (Scale up / down)**

- Tăng/giảm tài nguyên của **một instance**
- Ví dụ: tăng RAM từ 4GB → 8GB

**Hạn chế**: có giới hạn phần cứng

2. **Horizontal Elasticity (Scale out / in)**

- Tăng/giảm **số lượng instance**
- Ví dụ: từ 2 server → 10 server

**Ưu tiên trong cloud & distributed systems**

---
# Virtualization

![[Pasted image 20260422081626.png]]

**Virtualization (ảo hóa)** là **công nghệ cho phép tạo ra các tài nguyên “ảo”** (máy ảo, container, mạng ảo, lưu trữ ảo, …) **từ một tài nguyên vật lý duy nhất**.

Công nghệ này giúp chia một host đơn lẻ thành nhiều máy ảo. Mỗi máy ảo chạy hệ điều hành riêng, hoạt động như thể một máy có phần cứng riêng biệt. Việc này được quản lý bởi một lớp phần mềm đặc biệt gọi là **Hypervisor**, chạy trên host, “ảo hoá” tài nguyên và phân phối cho các máy ảo.

Lưu ý, cần phân biệt **virtualization** với **containerization** (Docker, Kubernetes). Virtualization ảo hoá **phần cứng** để chia cho các máy ảo (chạy cả hệ điều hành và các ứng dụng). Còn containerization chỉ ảo hoá **hệ điều hành** để chạy ứng dụng, quy mô và độ phức tạp nhỏ hơn.

👉 Nếu không có virtualization → **Cloud Computing gần như không tồn tại**

**Virtual Machines (VMs) là gì?**

Một **Virtual Machine** là một **máy tính “giả lập” bằng phần mềm**, nhưng:
- Hành xử **gần giống hệt** một máy vật lý
- Có **CPU, RAM, disk, network, OS riêng**

**Các đặc tính quan trọng của VM**

**🔹 1. Rapid creation and removal (Tạo / xóa nhanh)**
- VM được:
    - Tạo
    - Xóa
    - Clone
    - Snapshot  
👉 **Hoàn toàn bằng phần mềm**

**🔹 2. Physical sharing (Chia sẻ tài nguyên vật lý)**
- **Một server vật lý**
- Có thể chạy **nhiều VM song song**

**🔹 3. Logical isolation**
VMs **không thể tương tác trực tiếp** với nhau nếu không được cho phép.
✔️ Hệ quả:
- Chương trình lỗi trên VM A → **không ảnh hưởng** VM B
- VM A **không đọc được dữ liệu** của VM B

**Virtualization giúp Cloud Provider như thế nào?**

- Software control (Điều khiển hoàn toàn bằng phần mềm): Cloud provider --> Tạo/Xóa/Resize VM không cần con người can thiệp
- Phân vai: Physical server vs Virtual machine
	- Physical servers: hiếm khi reboot, chạy ổn định lâu dài, chỉ tắt khi bảo trì, tiết kiệm năng lượng, chạy nhiều VM
	- Virtual machines: Có thể pause/resume/snapshot/migrate sang server khác

📌 Migration cực kỳ quan trọng:
- Server sắp hỏng → VM được chuyển đi
- Server quá tải → VM được dời sang máy khác

- **Isolation & Multi-tenancy:** Cloud provider có thể đặt VM **ở bất kỳ server nào**, cho **nhiều khách hàng (tenants)** dùng chung 1 server. Nhưng vẫn đảm bảo không can thiệp lẫn nhau, Không rò rỉ dữ liệu, Lỗi của tenant A ≠ ảnh hưởng tenant B.
- Software control + Isolation ⇒ Flexibility: Provider có thể phân bố VM để 
	- tránh server quá tải
	- Giảm khiếu nại người dùng
	- Gom VM vào ít server → tắt server thừa → **tiết kiệm điện**
	- VM có thể được dời khỏi server khi server sắp hỏng, quá tải hoặc tắt server để tiết kiệm.
- VM ≈ Physical Server (từ góc nhìn người dùng): Người dùng có toàn quyền chọn: OS (Linux, Windows, distro tùy chọn), Phần mềm, Cấu hình, Ứng dụng. Ngoại lệ chỉ có một số phần cứng đặc biệt mà user không toàn quyền là GPU, NIC tốc độ cao.
- VM kết nối Internet như server thật, có IP riêng.
- Triển khai nhanh dịch vụ mới: Code xong --> deploy ngay, ko cần chờ server vật lý, dễ dàng nhân bản dịch vụ.
- Rapid scaling (Mở rộng nhanh): Tăng tải → tạo thêm VM, giảm tải --> xóa VM (Elastic computing, auto scaling).
- Testing an toàn và nhanh: Test trên VM giống môi trường thật, ko ảnh hưởng production.

![[Pasted image 20260317155535.png]]

---
# Vendor lock-in

**Vendor lock-in** là tình trạng người dùng hoặc tổ chức **phụ thuộc chặt chẽ vào một cloud provider hoặc nền tảng cụ thể**, đến mức **việc chuyển sang nhà cung cấp khác trở nên khó khăn, tốn kém hoặc gần như không khả thi**.

**Nguyên nhân gây Vendor Lock-in**

1. **Công nghệ & API độc quyền**

- Mỗi provider có API, dịch vụ, công cụ riêng
- Code viết cho nền tảng này **không tương thích trực tiếp** với nền tảng khác

Ví dụ:
- AWS Lambda ≠ Azure Functions
- Google App Engine ≠ Heroku

2. **Dữ liệu khó di chuyển**

- Định dạng dữ liệu proprietary
- Chi phí export dữ liệu lớn
- Downtime khi migrate

📌 Với **SaaS**, đây là nguyên nhân lock-in nghiêm trọng nhất.

3. **Dịch vụ tích hợp sâu**

- Ứng dụng phụ thuộc vào nhiều managed services
- Thay thế từng dịch vụ rất phức tạp

Ví dụ:
- App dùng AWS: DynamoDB + SQS + SNS + IAM

4. **Quy trình & kỹ năng con người**

- Team quen tooling của một vendor
- Đào tạo lại tốn thời gian & chi phí

**Vendor Lock-in theo từng mô hình cloud**

| Mô hình | Mức độ lock-in    | Giải thích                             |
| ------- | ----------------- | -------------------------------------- |
| IaaS    | Thấp – Trung bình | VM, OS tương đối portable              |
| PaaS    | Cao               | Runtime, API, deploy model khác nhau   |
| SaaS    | Rất cao           | Dữ liệu & logic nằm hoàn toàn ở vendor |

👉 **Càng lên cao (IaaS → SaaS) thì vendor lock-in càng mạnh**.

**Hệ quả của Vendor Lock-in**

- Khó đổi nhà cung cấp
- Chi phí dài hạn tăng
- Bị động khi vendor thay đổi giá hoặc chính sách
- Hạn chế tối ưu hệ thống

**Cách giảm thiểu Vendor Lock-in**

1. **Dùng chuẩn mở (Open standards)**: Docker, Kubernetes, SQL chuẩn
2. **Thiết kế kiến trúc portable**: Tách business logic khỏi cloud-specific services, Dùng abstraction layer
3. **Tránh lạm dụng dịch vụ độc quyền**
4. **Multi-cloud / Hybrid cloud:** Không phụ thuộc hoàn toàn vào một vendor

---
# Virtual machine

## Privilege Levels in CPUs

```
Vấn đề gốc: vì sao CPU cần Privilege Levels?
```

CPU phải chạy **nhiều loại code khác nhau**, nhưng:

- Không phải code nào cũng **được phép làm mọi thứ**
- Một chương trình user **không được phép**:
    - Truy cập trực tiếp phần cứng
        
    - Can thiệp vào bộ nhớ của chương trình khác
        
    - Tắt hệ thống

👉 Vì vậy CPU cần **cơ chế phân quyền** để đảm bảo:

- **An toàn (security)**
- **Ổn định (stability)**

**Privilege levels** là các **mức đặc quyền (quyền hạn)** mà CPU cấp cho code đang chạy.

- Code ở mức cao → làm được nhiều việc nhạy cảm
- Code ở mức thấp → bị giới hạn

👉 CPU **kiểm tra privilege level** trước khi cho phép thực hiện các lệnh đặc biệt.

**Mô hình Ring trong CPU (x86)**

![[Pasted image 20260317155556.png]]

Phổ biến nhất là kiến trúc **x86**, dùng mô hình **4 rings**:

|Ring|Ai chạy ở đây|Quyền hạn|
|---|---|---|
|Ring 0|Kernel (OS)|Quyền cao nhất|
|Ring 1|OS services (hiếm dùng)|Cao|
|Ring 2|OS services (hiếm dùng)|Trung bình|
|Ring 3|User applications|Thấp nhất|

📌 Trong thực tế:
- **Ring 0**: kernel
- **Ring 3**: user programs
- Ring 1 & 2 hầu như **không dùng**

Một số lệnh CPU chỉ được chạy ở **Ring 0**, ví dụ:
- Quản lý bộ nhớ
- Điều khiển I/O
- Thay đổi page tables
- Enable/disable interrupts

👉 Nếu code ở Ring 3 chạy lệnh này → **CPU chặn & gây trap**.

**Vấn đề khi dùng Virtual Machine**

**Câu hỏi lớn:**

> Nếu mỗi VM có **một OS riêng**, thì **OS nào được chạy ở Ring 0?**

❌ Không thể cho tất cả OS trong các VM cùng chạy ở Ring 0  
→ vì chỉ **một thực thể** được quyền cao nhất trên CPU thật.

👉 Đây chính là **bài toán cốt lõi của virtualization**.

**Vai trò của Hypervisor**

**Hypervisor (VMM – Virtual Machine Monitor)** là phần mềm:

- Quản lý nhiều VM
- Kiểm soát quyền truy cập CPU & phần cứng

Cách phân quyền phổ biến:

|Thành phần|Privilege level|
|---|---|
|Hypervisor|Ring 0 (hoặc đặc quyền hơn)|
|Guest OS|Ring 1 hoặc Ring 3|
|Guest Applications|Ring 3|
👉 Hypervisor **giữ quyền cao nhất**.

**Kỹ thuật xử lý privileged instructions trong VM**

**(1) Trap-and-Emulate**

- Guest OS chạy lệnh đặc quyền
- CPU tạo trap
- Hypervisor bắt trap và **giả lập hành vi**

📌 Cách cổ điển, nhưng chậm.

**(2) Binary Translation**

- Hypervisor **rewrite code** của guest OS
- Thay privileged instructions bằng safe instructions

📌 Dùng trong VMware đời đầu.

**(3) Hardware-assisted virtualization (quan trọng)**
CPU hiện đại hỗ trợ:
- Intel VT-x
- AMD-V

👉 Thêm **chế độ đặc biệt cho hypervisor** (VMX root mode).

📌 Giúp VM chạy gần như **native performance**.

---
## Full Virtualization và Para-virtualization

```
Vấn đề cần giải quyết trước khi có các mô hình ảo hóa
```

CPU thật chỉ có:
- **1 Ring 0**
- **1 bộ phần cứng thật**

Nhưng ta muốn:
- Chạy **nhiều OS**
- Mỗi OS tưởng rằng nó **đang toàn quyền kiểm soát máy**

👉 Câu hỏi:

> Hypervisor sẽ **xử lý các privileged instructions của Guest OS như thế nào?**

Từ đó sinh ra **Full virtualization** và **Para-virtualization**.


**Full virtualization** là mô hình trong đó:

- Guest OS **không cần sửa đổi**
- Guest OS **không biết mình đang chạy trong VM**
- Hypervisor **giả lập toàn bộ phần cứng**

👉 Guest OS nghĩ rằng:

> “Tôi đang chạy trên máy thật”


**Cách hoạt động của Full virtualization**

Khi Guest OS Gửi lệnh truy cập CPU / memory / I/O hoặc Chạy privileged instructions 👉 Hypervisor sẽ: **Intercept (trap)** lệnh, **Emulate** hành vi tương ứng.

Kỹ thuật sử dụng: Trap-and-Emulate, Binary Translation, Hardware-assisted virtualization (Intel VT-x, AMD-V)

**Ưu điểm của Full virtualization**

✅ Không cần chỉnh sửa OS  
✅ Chạy được **mọi OS** (Windows, Linux, BSD)  
✅ Phù hợp môi trường cloud lớn

**Nhược điểm của Full virtualization**

❌ Overhead cao hơn para-virtualization  
❌ Cần hypervisor phức tạp  
❌ Tốn tài nguyên hơn

📌 Nhưng hiện nay nhược điểm này **đã giảm rất nhiều** nhờ VT-x / AMD-V.

**Para-virtualization** là mô hình trong đó:

- Guest OS **được chỉnh sửa**
- Guest OS **biết mình đang chạy trong VM**
- Guest OS **gọi trực tiếp hypervisor**

👉 Không giả lập hoàn toàn phần cứng.

**Cách hoạt động của Para-virtualization**

Thay vì chạy privileged instructions, Gây trap. Guest OS sẽ Gọi **hypercalls** (giống system call) và Nhờ hypervisor xử lý.
📌 Hypervisor + Guest OS **phối hợp** với nhau.

**Ưu điểm của Para-virtualization**

✅ Hiệu năng cao  
✅ Overhead thấp  
✅ Quản lý tài nguyên hiệu quả

**Nhược điểm của Para-virtualization**

❌ Phải sửa Guest OS  
❌ Không chạy được OS đóng mã nguồn (Windows)  
❌ Khó triển khai đại trà

📌 **Cloud hiện đại → Full virtualization + hardware support**

---
## Virtual I/O

**Virtual I/O (Virtual Input/Output)** là tập hợp các **cơ chế cho phép máy ảo (VM)**:

- Thực hiện **nhập/xuất** (network, disk, USB, GPU…)
- **Mà không truy cập trực tiếp** vào phần cứng vật lý

👉 Mọi I/O của VM **đều phải đi qua hypervisor** (trừ các trường hợp đặc biệt).

**Vì sao Virtual I/O khó ảo hóa hơn CPU & Memory?**

Lý do: Thiết bị I/O chậm, không đồng bộ, có trạng thái phức tạp, nhiều VM cùng chia sẻ 1 thiết bị thật.

**Vấn đề gốc: nếu không có Virtual I/O thì sao?**

Giả sử: 1 NIC vật lý, 5 VM cùng chạy web server
❌ Không thể: Cho mỗi VM trực tiếp điều khiển NIC Vì NIC **không được thiết kế cho nhiều OS**

👉 Cần: **Một tầng trung gian** quản lý I/O, Tầng đó chính là **Virtual I/O layer của hypervisor**

**Các cách triển khai Virtual I/O**

1. **Device Emulation (I/O emulation)**
- Cách hoạt động: Hypervisor Giả lập **thiết bị phần cứng thật**, Guest OS Dùng **driver chuẩn**, không cần chỉnh sửa

```
Guest App
→ Guest OS Driver
→ Emulated Device
→ Hypervisor
→ Physical Device (NIC, Disk)
```

✅ Chạy mọi OS  

❌ Chậm  
❌ Tốn CPU  
❌ Không phù hợp production lớn
❌ Rất nhiều overhead

2. **Para-virtualized I/O (VirtIO)**
🔥 **Cách phổ biến nhất hiện nay**

- Ý tưởng: Thay vì Giả lập thiết bị thật, Hypervisor sẽ Cung cấp **thiết bị ảo đơn giản**, Guest OS dùng **driver đặc biệt**, 👉 Guest **biết mình đang trong VM** (chỉ với I/O)
- VirtIO hoạt động: Guest OS gửi request qua **shared memory**, Hypervisor đọc request, Giao tiếp trực tiếp với hardware.

📌 Không trap từng instruction → rất nhanh

```
Guest App
→ VirtIO Driver
→ Shared Memory (Ring Buffer)
→ Hypervisor
→ Physical Device
```

✅ Hiệu năng cao  
✅ Overhead thấp  
✅ Rất phổ biến trên cloud

❌ Cần driver VirtIO

3. **Direct Device Assignment (Passthrough / SR-IOV)**
⚠️ Cách mạnh nhất nhưng hạn chế

- Ý tưởng: Cho VM Truy cập **trực tiếp** thiết bị thật, Bỏ qua hypervisor ở đường dữ liệu, Dùng IOMMU (Intel VT-d, AMD-Vi)
- Hypervisor chỉ Cấp quyền và cách ly DMA

```
Guest App
→ Guest Driver
→ Physical Device
```

✅ Hiệu năng gần bare-metal  

❌ Mất khả năng live migration  
❌ Ít VM dùng chung được  
❌ Khó quản lý

**Virtual I/O liên hệ trực tiếp đến Bottleneck**

❗ **I/O là bottleneck số 1 của VM**
Nếu:

- Không dùng VirtIO
- Hoặc cấu hình sai

👉 VM:

- Chậm disk
- Network lag
- CPU idle nhưng app vẫn chậm

📌 Đây là lỗi rất thường gặp khi mới học cloud.

---
## Type-1 vs Type-2 Hypervisor

![[Pasted image 20260317155615.png]]

**Hypervisor** (Virtual Machine Monitor – VMM) là:

- Phần mềm (hoặc firmware)
- Chịu trách nhiệm:
    - Tạo
    - Quản lý
    - Cách ly
    - Lập lịch tài nguyên cho **virtual machines (VMs)**

👉 Hypervisor là **trái tim của virtualization**.

Có **2 loại chính**:

|Loại|Tên gọi|
|---|---|
|Type-1|Bare-metal hypervisor|
|Type-2|Hosted hypervisor|

**Type-1 Hypervisor (Bare-metal)**

- Chạy **trực tiếp trên phần cứng**
- **Không cần hệ điều hành chủ (host OS)**

📌 Hypervisor **chính là lớp thấp nhất**.

Cách hoạt động chi tiết
- Hypervisor:
    - Quản lý CPU scheduling
    - Memory virtualization
    - Virtual I/O
    - Isolation giữa các VM

- Guest OS:
    - Nghĩ rằng mình đang chạy trên máy thật

📌 Rất phù hợp với **data center & cloud**.

✅ Hiệu năng cao  
✅ Overhead thấp  
✅ Bảo mật tốt  
✅ Ổn định  
✅ Phù hợp chạy nhiều VM

❌ Cấu hình phức tạp  
❌ Không tiện cho người dùng cá nhân  
❌ Cần kiến thức hệ thống

Ví dụ Type-1 Hypervisor

| Hypervisor                 | Ghi chú            |
| -------------------------- | ------------------ |
| VMware ESXi                | Enterprise         |
| Xen                        | Cloud, research    |
| Microsoft Hyper-V (Server) | Windows Server     |
| KVM                        | Trong Linux kernel |
| AWS Nitro Hypervisor       | Cloud scale        |
📌 **Cloud providers dùng Type-1**.

**Type-2 Hypervisor (Hosted)**

- Chạy **trên một hệ điều hành chủ**
- Là một ứng dụng như phần mềm thông thường

**Cách hoạt động**

- Host OS:
    - Quản lý phần cứng
- Hypervisor:
    - Yêu cầu tài nguyên từ host OS
    - Tạo môi trường VM

👉 Mọi thứ phải đi **qua host OS** → overhead cao hơn.


✅ Dễ cài đặt  
✅ Dễ sử dụng  
✅ Phù hợp học tập, testing  
✅ Chạy song song với ứng dụng cá nhân

❌ Hiệu năng thấp hơn  
❌ Overhead lớn  
❌ Bảo mật kém hơn  
❌ Không phù hợp production lớn

Ví dụ Type-2 Hypervisor

|Hypervisor|Hệ điều hành|
|---|---|
|VirtualBox|Windows / Linux / macOS|
|VMware Workstation|Windows / Linux|
|VMware Fusion|macOS|
|Parallels Desktop|macOS|

**So sánh Type-1 vs Type-2**

| Tiêu chí  | Type-1                  | Type-2       |
| --------- | ----------------------- | ------------ |
| Vị trí    | Trực tiếp trên hardware | Trên host OS |
| Hiệu năng | Cao                     | Thấp hơn     |
| Overhead  | Thấp                    | Cao          |
| Bảo mật   | Cao                     | Thấp hơn     |
| Phù hợp   | Cloud, Data center      | Học tập, dev |
| Dễ dùng   | ❌                       | ✅            |
| Ví dụ     | ESXi, Xen, KVM          | VirtualBox   |

---
# Memory virtualization 

**Vì sao cần Memory Virtualization?**

Trong máy thật:
- OS → quản lý **virtual memory → physical memory**

Trong máy ảo:
- **NHIỀU OS** cùng chạy
- Mỗi OS **nghĩ rằng nó sở hữu toàn bộ RAM**

👉 Cần một cơ chế:
- Cách ly bộ nhớ
- Chia sẻ an toàn
- Không để VM truy cập RAM của VM khác

📌 Đó là **Memory Virtualization**.

**Ba loại địa chỉ trong Virtual Machine**

|Tên|Viết tắt|Ý nghĩa|
|---|---|---|
|Virtual Address|VA|Ứng dụng trong VM dùng|
|Guest Physical Address|GPA|OS trong VM nghĩ là RAM thật|
|Host Physical Address|HPA|RAM thật trên máy chủ|
👉 Hypervisor phải ánh xạ:

```
VA → GPA → HPA
```

---
# Live migration

**Live migration** là kỹ thuật **di chuyển một Virtual Machine (VM) đang chạy** từ **máy vật lý này sang máy vật lý khác**:

- ❌ Không tắt VM
- ❌ Không (hoặc gần như không) gián đoạn dịch vụ
- ❌ Người dùng không nhận ra

📌 VM **tiếp tục chạy** trong khi quá trình di chuyển diễn ra.

**Vì sao Live Migration rất quan trọng?**

Live migration là nền tảng của:

1. **High Availability**
- Di chuyển VM khỏi server sắp hỏng
- Tránh downtime

2. **Load balancing**
- Server quá tải → chuyển VM sang server khác

3. **Energy efficiency**
- Gom VM vào ít server
- Tắt server dư thừa → tiết kiệm điện

4. **Maintenance**
- Update phần cứng / OS / firmware
- Không cần dừng dịch vụ

👉 **Không có live migration = không có cloud hiện đại**.

**Những gì cần di chuyển trong Live Migration?**

| Thành phần                | Có di chuyển không             |
| ------------------------- | ------------------------------ |
| CPU state (registers, PC) | ✅                              |
| Memory (RAM)              | ✅ (phần khó nhất)              |
| Disk                      | ❌ (thường dùng shared storage) |
| Network state             | ✅                              |
| Devices                   | ⚠️ (virtualized I/O)           |
📌 **RAM là phần phức tạp nhất**.

## Pre-copy Migration

👉 Phổ biến nhất

**Ý tưởng**
- Copy RAM khi VM vẫn đang chạy
- Lặp lại nhiều vòng
- Cuối cùng chỉ dừng VM **vài milliseconds**

**Quy trình chi tiết từng bước**

**Bước 1: Initialization**
- VM chạy trên **source host**
- Target host chuẩn bị tài nguyên

**Bước 2: First copy**
- Copy **toàn bộ RAM** sang target
- VM vẫn chạy → memory vẫn bị ghi tiếp

**Bước 3: Iterative copy (Dirty pages)**
- Copy lại **các page bị ghi (dirty pages)**
- Lặp nhiều vòng
- Mỗi vòng số page cần copy **giảm dần**

📌 Hypervisor theo dõi dirty bit.

**Bước 4: Stop-and-copy**
- Tạm dừng VM (milliseconds)
- Copy:
    - Dirty pages cuối
    - CPU state
    - Device state

**Bước 5: Resume**
- VM tiếp tục chạy trên target
- Source giải phóng tài nguyên


**Thời gian downtime**
- Thường < 100 ms
- Người dùng không nhận ra

## Post-copy Migration

**Ý tưởng**
- Chuyển CPU state trước
- VM chạy trên target
- Memory được fetch **on-demand**

**Quy trình**
1. Pause VM
2. Copy CPU state
3. Resume VM trên target
4. Khi VM truy cập page chưa có → page fault → fetch từ source

**So sánh Pre-copy vs Post-copy**

| Tiêu chí         | Pre-copy | Post-copy |
| ---------------- | -------- | --------- |
| Downtime         | Rất thấp | Thấp      |
| An toàn          | Cao      | Thấp      |
| Overhead network | Cao      | Thấp      |
| Rủi ro           | Thấp     | Cao       |
| Phổ biến         | ✅        | ❌         |
👉 **Cloud dùng pre-copy**.

---
# Container

**Container** là một công nghệ cho phép **đóng gói và chạy ứng dụng cùng toàn bộ môi trường cần thiết** (thư viện, runtime, config) **trong một không gian cô lập**, nhưng **dùng chung kernel của hệ điều hành host**.

| VM                            | Container                        |
| ----------------------------- | -------------------------------- |
| Có OS riêng                   | Không có OS riêng                |
| Có kernel riêng               | Dùng chung kernel                |
| Nặng                          | Nhẹ                              |
| Boot vài chục giây            | Start vài ms                     |
| Cách ly bằng hypervisor (cao) | Cách ly bằng kernel (trung bình) |
| overhead cao                  | overhead rất thấp                |

📌 Container là **OS-level virtualization**, không phải hardware virtualization.

**Cấu trúc tổng quát bao gồm:** 
- Chứa Libraries / Runtime
- Container Engine: chịu trách nhiệm create/start/stop/ container, quản lý image, networking, storage (Docker, containerd, CRI-O)
- Chạy trên Host OS (Linux Kernel)

Container tồn tại nhờ **4 cơ chế kernel Linux**.

1. **Namespaces – Isolation (cách ly)**

Namespaces tạo **ảo giác** rằng mỗi container có hệ thống riêng và chạy như 1 tiến trình trên host.
📌 Process trong container **không thấy process của container khác**.

| Namespace | Cách ly                     |
| --------- | --------------------------- |
| PID       | Process                     |
| NET       | Network                     |
| MNT       | Filesystem                  |
| IPC       | Inter-process communication |
| UTS       | Hostname                    |
| USER      | User ID                     |

2. **Control Groups (cgroups) – Resource control**

Cgroups giới hạn tài nguyên:
- CPU
- RAM
- Disk I/O
- Network

📌 Ngăn container:
- Chiếm hết RAM
- Gây sập host

3. **Union File System – Image & Layers**

Container image gồm nhiều **layer chỉ đọc**.

Ví dụ:
- Base image (Ubuntu)
- Runtime (Node.js)
- App code

📌 Khi container chạy:
- Tạo 1 **layer ghi** ở trên

Ưu điểm:
- Tiết kiệm disk
- Pull image nhanh

4. **Capabilities & Seccomp – Security**

- Capabilities: giới hạn quyền root
- Seccomp: lọc system call

📌 Container **không an toàn tuyệt đối** như VM.

---
# Virtual Network

## Virtual LANs (VLAN)

**Virtual LAN (Mạng LAN ảo)** là một kỹ thuật cho phép phân chia một mạng cục bộ vật lý (Physical LAN) thành nhiều mạng logic riêng biệt.

Trong một mạng LAN truyền thống, các máy tính kết nối với cùng một bộ chuyển mạch (Switch) sẽ thuộc cùng một **miền quảng bá (broadcast domain)**.

Với VLAN, các thiết bị có thể nằm ở các tầng khác nhau, các tòa nhà khác nhau nhưng vẫn được coi như đang cắm chung vào một Switch duy nhất.

> **Tại sao cần VLAN?**

- **Phân chia miền quảng bá (Broadcast Domain):** Khi số lượng nút (nodes) trong cụm tăng lên, các gói tin quảng bá (broadcast) sẽ làm nghẽn mạng. VLAN chia nhỏ các miền này, giúp giảm lưu lượng rác.
    
- **Bảo mật (Security):** Các nhóm máy tính xử lý dữ liệu nhạy cảm có thể được cô lập vào một VLAN riêng, ngăn chặn các nút ở VLAN khác truy cập trái phép ở tầng 2 (Data Link Layer).
    
- **Tính linh hoạt (Flexibility):** Nếu một nhân viên (hoặc một nút tính toán) di chuyển sang văn phòng khác, người quản trị chỉ cần cấu hình lại cổng trên Switch thay vì phải kéo lại dây cáp vật lý.

---
## VXLAN

**VXLAN** là một giao thức ảo hóa mạng (Network Virtualization) giúp giải quyết các giới hạn về khả năng mở rộng của VLAN trong các hệ thống điện toán đám mây và trung tâm dữ liệu lớn.

Về bản chất, VXLAN là một cơ chế **Layer 2 over Layer 3 (MAC-in-UDP)**. Nó đóng gói (encapsulate) các khung tin Ethernet (Layer 2) vào trong các gói tin UDP (Layer 3) để truyền tải qua hạ tầng mạng IP.

> **Tại sao cần VXLAN? (VLAN vs VXLAN)**

VXLAN ra đời để khắc phục 3 nhược điểm lớn của VLAN:

- **Giới hạn số lượng:** VLAN chỉ có 12 bit ID, giới hạn tối đa $2^{12} = 4096$ mạng ảo. Trong các trung tâm dữ liệu lớn (như AWS, Azure), con số này là quá ít. VXLAN sử dụng 24 bit ID, cho phép tạo ra tới **16 triệu** ($2^{24}$) mạng ảo.
    
- **Hạn chế của Spanning Tree Protocol (STP):** Trong mạng LAN truyền thống, STP thường khóa các đường liên kết dự phòng để tránh vòng lặp, gây lãng phí băng thông. VXLAN chạy trên nền IP (Layer 3), tận dụng được các kỹ thuật định tuyến như ECMP (Equal-Cost Multi-Path) để sử dụng toàn bộ các đường truyền hiện có.
    
- **Tính linh động (Virtual Machine Mobility):** VXLAN cho phép các máy ảo (VM) di chuyển (**live migration**) giữa các máy chủ vật lý ở các mạng con (subnet) khác nhau mà không cần thay đổi địa chỉ IP hay cấu hình lại mạng Layer 2.

**So sánh nhanh VLAN và VXLAN**

| Đặc điểm                 | VLAN                        | VXLAN                      |
| ------------------------ | --------------------------- | -------------------------- |
| **Độ dài định danh**     | 12 bit                      | 24 bit                     |
| **Số lượng tối đa**      | 4,096                       | ~16,000,000                |
| **Tầng hoạt động**       | Layer 2 (Data Link)         | Layer 2 over Layer 3       |
| **Giao thức chống loop** | STP (Spanning Tree)         | Định tuyến IP (ECMP)       |
| **Phạm vi**              | Giới hạn trong mạng Layer 2 | Có thể mở rộng qua Layer 3 |

---
# Virtual Storage

## The Disk Interface

Đây là lớp giao diện gần với phần cứng nhất, nơi dữ liệu được quản lý dưới dạng các khối thô (raw blocks).

**Các loại thiết bị vật lý**

- **HDDs (Hard Disk Drives):** Sử dụng các phiến đĩa từ tính quay tốc độ cao.
    - Đặc điểm: Rẻ, dung lượng lớn nhưng tốc độ truy xuất chậm do phải di chuyển đầu đọc vật lý (độ trễ cơ học).
        
- **SSDs (Solid State Drives):** Sử dụng bộ nhớ flash (không có bộ phận chuyển động).
    - Đặc điểm: Tốc độ đọc/ghi cực nhanh, độ trễ thấp, chống sốc tốt nhưng giá thành trên mỗi GB cao hơn HDD.

**Block-oriented Interface**

Hệ điều hành không nhìn thấy "đĩa quay" hay "flash", nó nhìn thấy một mảng các khối dữ liệu.

- **Khối (Block/Sector):** Đơn vị lưu trữ nhỏ nhất mà đĩa có thể đọc hoặc ghi (thường là 512 bytes hoặc 4KB).
    
- **Cơ chế:** Đĩa cung cấp một dãy tuyến tính các khối, được đánh số bằng **LBA (Logical Block Addressing)**.
    
- **Nhiệm vụ:** Giao diện này chỉ quan tâm đến việc "đọc khối số X" hoặc "ghi vào khối số Y", không quan tâm dữ liệu đó là ảnh, văn bản hay video.

---
## The File Interface

Đây là lớp trừu tượng hóa (abstraction) nằm trên giao diện đĩa, giúp người dùng và ứng dụng quản lý dữ liệu dễ dàng hơn thông qua khái niệm "Tệp" (File) và "Thư mục" (Directory).

**Hệ thống tệp (File Systems)**

Hệ thống tệp có nhiệm vụ ánh xạ (mapping) từ tên tệp và cấu trúc thư mục xuống các khối dữ liệu cụ thể trên đĩa.

**So sánh Disk Interface và File Interface**

|Đặc điểm|Disk Interface (Block)|File Interface (File)|
|---|---|---|
|**Đối tượng quản lý**|Khối (Blocks/Sectors)|Tệp và Thư mục (Files/Folders)|
|**Người dùng chính**|Hệ điều hành, Trình điều khiển (Drivers)|Người dùng, Ứng dụng|
|**Tính trừu tượng**|Thấp (Gần phần cứng)|Cao (Dễ hiểu cho con người)|
|**Ví dụ**|LBA 0, LBA 1024|`C:\Documents\baitap.docx`|

![[Pasted image 20260317155649.png]]

---
## Use of storage interfaces

- Server có nhiều tài nguyên trong đó bao gồm lưu trữ (storage)
- Hệ điều hành chạy các ứng dụng và làm trung gian cho việc app giao tiếp và làm việc phần cứng.
- Ứng dụng truy cập vào storage thông qua các file trong filesystem
	- ứng dụng sử dụng interface của filesystem
	- filesystem sử dụng `the disk block interface`


![[Pasted image 20260317155657.png]]

---
## Local and Remote Storage

Đây là cách phân loại dựa trên vị trí vật lý và cách thức kết nối của thiết bị lưu trữ đối với nút tính toán.

**Local Storage (Lưu trữ cục bộ)**: Còn được gọi là **DAS (Direct Attached Storage)**.
- **Đặc điểm:** Thiết bị lưu trữ (HDD/SSD) được gắn trực tiếp vào bus của máy tính (SATA, NVMe, SAS, PCI Express).

- **Ưu điểm:**
    - **Độ trễ thấp:** Dữ liệu không phải đi qua mạng.
    - **Băng thông cao:** Tận dụng tối đa tốc độ của phần cứng.
    - **Đơn giản:** Không cần cấu hình mạng phức tạp.

- **Nhược điểm:**
    - **Khó chia sẻ:** Dữ liệu nằm chết tại một máy, các máy khác trong cụm khó truy cập trực tiếp.
    - **Hạn chế mở rộng:** Bị giới hạn bởi số lượng khe cắm vật lý trên máy đó.

**Remote Storage (Lưu trữ từ xa)**: Dữ liệu được lưu trữ trên một máy chủ khác hoặc một thiết bị chuyên dụng và truy cập qua mạng.

- **Các mô hình phổ biến:**
    - **NAS (Network Attached Storage):** Cung cấp giao diện **Tệp** (NFS, SMB). Phù hợp chia sẻ dữ liệu văn phòng, tệp tin dùng chung.
    - **SAN (Storage Area Network):** Cung cấp giao diện **Khối** (iSCSI, Fibre Channel). Máy tính nhìn thấy nó như một ổ cứng cục bộ dù nó ở cách xa hàng trăm mét.

- **Ưu điểm:**
    - **Tính linh hoạt cao:** Nhiều nút tính toán có thể truy cập cùng một nguồn dữ liệu (Shared Storage).
    - **Dễ quản lý & Sao lưu:** Tập trung dữ liệu tại một nơi để bảo trì và cấu hình RAID.
    - **Mở rộng lớn:** Có thể thêm hàng trăm đĩa cứng vào hệ thống lưu trữ mà không cần tắt máy chủ.

- **Nhược điểm:**
    - **Độ trễ (Latency):** Phụ thuộc vào tốc độ mạng.
    - **Phức tạp:** Cần hạ tầng mạng chuyên dụng (như InfiniBand cho SAN) và cấu hình bảo mật.

**Bảng so sánh Local và Remote Storage**

|Tiêu chí|Local Storage (DAS)|Remote Storage (NAS/SAN)|
|---|---|---|
|**Kết nối**|Bus máy tính (SATA/NVMe)|Mạng (Ethernet/Fibre Channel)|
|**Tốc độ**|Rất nhanh, độ trễ cực thấp|Phụ thuộc băng thông mạng|
|**Khả năng chia sẻ**|Kém (chỉ cho 1 máy)|Rất tốt (nhiều máy dùng chung)|
|**Chi phí**|Rẻ|Đắt (do cần thiết bị mạng và quản trị)|

---
## Cloud Storage Solutions

**Block Interface: Amazon Elastic Block Store (EBS)**

Block Storage chia dữ liệu thành các **khối**, kích thước **cố định** và **bằng nhau**, trừ khối cuối cùng. Mỗi khối được đánh địa chỉ riêng, lưu trữ độc lập tại bất cứ đâu trong thiết bị lưu trữ (không cần phải xếp cạnh nhau vì có thể sử dụng địa chỉ để truy xuất).

Hệ điều hành sẽ gán địa chỉ duy nhất cho từng khối, lưu lại để tra cứu khi cần truy vấn dữ liệu

Khi cần truy xuất dữ liệu, hệ điều hành dựa vào một _bảng tra cứu_ (_lookup table_) để tìm địa chỉ các khối, tập hợp chúng lại thành dữ liệu gốc.

Phù hợp với các tác vụ cần hiệu năng cao (vì sử dụng cơ chế địa chỉ, các khối dữ liệu có thể được truy xuất trực tiếp rất nhanh và hiệu quả), độ trễ thấp

Linh hoạt: khi cần cập nhật dữ liệu, chỉ cần thay đổi các khối cần thiết, không cần phải ghi đè lên toàn bộ tệp, giúp giảm chi phí truyền dẫn dữ liệu.

Chi phí cao hơn Object storage, Quản lý dữ liệu theo khối phức tạp hơn.

**IOPS**

Khi làm việc với EBS hay Block Storage nói chung, IOPS là một trong những chỉ số quan trọng nhất để đánh giá hiệu năng.

IOPS là viết tắt của **Input/Output Operations Per Second**, Đây là thông số xác định tốc độ truyền tải dữ liệu (hay **băng thông** - **throughput**) của thiết bị lưu trữ. Cụ thể:

```
Throughput (MB/s) = Block Size (MB/block) * IOPS (block/s)
```

Với EBS, kích thước khối mặc định là 4 KB, có thể tăng lên 8, 16, 32, 64 KB/block.



**File Interface: Amazon Elastic File System (EFS)**

- **Bản chất:** Một hệ thống tệp dùng chung, hỗ trợ giao thức **NFS (Network File System)**.
    
- **Cách hoạt động:** Giống như một thư mục chia sẻ trên mạng (NAS).
    
- **Đặc điểm:** **Đồng thời** cho phép hàng nghìn máy ảo (EC2) kết nối và ghi dữ liệu vào cùng một lúc.
    
    - **Tự động mở rộng:** Dung lượng tự tăng lên khi bạn thêm tệp và giảm đi khi xóa tệp.
        
- **Sử dụng:** Lưu trữ dữ liệu dùng chung cho các ứng dụng web (Web Serving), lưu trữ mã nguồn ứng dụng, dữ liệu cá nhân của người dùng (Home directories).

Phù hợp khi cần chia sẻ dữ liệu giữa nhiều máy với nhau.



**Object Interface: Amazon Simple Storage Service (S3)**

- **Bản chất:** Lưu trữ dưới dạng **Đối tượng (Objects)** thông qua giao thức HTTP/HTTPS (API).
    
- **Cách hoạt động:** Dữ liệu không nằm trong thư mục/tệp truyền thống mà được lưu trong các "Buckets". Mỗi đối tượng bao gồm: Dữ liệu (data), Định danh (Key) và Siêu dữ liệu (Metadata).
    
- **Đặc điểm:** Khả năng mở rộng vô hạn.
    
    - Truy cập từ bất kỳ đâu qua Internet (không cần gắn vào máy ảo cụ thể).
        
    - Không hỗ trợ sửa đổi một phần tệp (phải ghi đè toàn bộ đối tượng).
        
- **Sử dụng:** Lưu trữ tĩnh (ảnh, video cho website), sao lưu dữ liệu (backup), lưu trữ dữ liệu lớn (Big Data/Data Lake).

| Đặc điểm             | Amazon EBS      | Amazon EFS         | Amazon S3                       |
| -------------------- | --------------- | ------------------ | ------------------------------- |
| **Giao diện**        | Block (Khối)    | File (Tệp)         | Object (Đối tượng)              |
| **Giao thức**        | Network Bus ảo  | NFS                | HTTP/HTTPS (REST)               |
| **Khả năng chia sẻ** | Thấp (1 máy ảo) | Cao (Nhiều máy ảo) | Rất cao (Web/Ứng dụng)          |
| **Tốc độ truy cập**  | Nhanh nhất      | Trung bình         | Chậm nhất (do qua internet/API) |

---
# Orchestration

**Orchestration** là quá trình **tự động hóa việc triển khai, quản lý, điều phối và vận hành** nhiều **thành phần chạy phân tán** (containers, services, nodes) trong một hệ thống.

> Orchestration = quản lý **hàng trăm / hàng nghìn container** như **một hệ thống thống nhất**.

**Một hệ thống orchestration xử lý:**

|Thành phần|Vai trò|
|---|---|
|Containers|Đơn vị chạy ứng dụng|
|Nodes|Máy chạy container|
|Networking|Kết nối service|
|Storage|Persistent data|
|Load balancing|Phân phối traffic|
|Scaling|Tăng / giảm tài nguyên|
|Fault tolerance|Tự phục hồi|
|Configuration|Biến môi trường|
|Secrets|Mật khẩu, token|

**Sự khác biệt giữa Automation và Orchestration**

- **Automation (Tự động hóa):** Tập trung vào việc tự động hóa một tác vụ đơn lẻ (ví dụ: tự động cài đặt một gói phần mềm, tự động khởi động một server).
    
- **Orchestration (Điều phối):** Là một chuỗi các tác vụ tự động hóa được kết nối lại với nhau để thực hiện một quy trình phức tạp (ví dụ: triển khai một ứng dụng bao gồm: tạo máy ảo -> cấu hình mạng -> cài database -> chạy code ứng dụng -> thiết lập load balancer).


**Vì sao cần Orchestration?**

Container **đơn lẻ**: Chạy được app, Nhưng **không đủ cho hệ thống lớn**. Khi hệ thống có Nhiều container, Nhiều máy, nhiều dịch vụ 👉 Nếu làm thủ công: Không scale được, dễ lỗi, Không chịu được failure

📌 Orchestration giải quyết **quy mô & độ phức tạp**.

**Các chức năng chính của Orchestrator**

**Lập lịch (Scheduling)**
- **Nhiệm vụ:** Quyết định xem "công việc" (container/task) sẽ được chạy trên "nút" (node) nào trong cụm.
- **Căn cứ:** Dựa trên tài nguyên còn trống (CPU, RAM), độ ưu tiên và các ràng buộc về phần cứng.

**Quản lý tài nguyên (Resource Management)**
- Theo dõi trạng thái sức khỏe của các nút.
- Phân bổ tài nguyên hợp lý để tránh tình trạng một nút quá tải trong khi nút khác đang rảnh.

**Service Discovery & Networking & Load balancing**
- Khi các dịch vụ được triển khai, chúng cần tìm thấy nhau để giao tiếp. Orchestrator tự động cấp địa chỉ, quản lý việc kết nối mạng giữa các thành phần và phân phối traffic.

**Khả năng tự phục hồi (Self-healing)**
- Nếu một nút hoặc một ứng dụng bị lỗi (crash), Orchestrator sẽ tự động phát hiện và khởi động lại nó trên một nút khác để đảm bảo hệ thống luôn sẵn sàng.
	- Container crash → restart
	- Node chết → reschedule container
	- Giữ đúng số lượng mong muốn

**Mở rộng (Scaling)**
- Tự động tăng số lượng bản sao của ứng dụng (Scale-out) khi lượng truy cập tăng đột biến và giảm xuống (Scale-in) khi nhu cầu thấp để tiết kiệm tài nguyên. 
- Autoscaling: dựa vào CPU, Memory, Request rate để scale in/out hoặc up/down.

**Automated deployment**
- Tự động deploy container Đúng version, Đúng số lượng

**Rolling update & rollback**
- Update phiên bản mới: Không downtime
- Nếu lỗi: Rollback ngay

**Các công cụ Orchestration phổ biến**
- **Kubernetes (K8s):** Tiêu chuẩn công nghiệp hiện nay, do Google phát triển. Rất mạnh mẽ nhưng phức tạp.
- **Docker Swarm:** Đơn giản hơn, tích hợp sẵn vào Docker, phù hợp cho các hệ thống quy mô nhỏ và vừa.
- **Apache Mesos:** Thường dùng cho các hệ thống xử lý dữ liệu lớn (Big Data).

---
# Automation

**Automation** là việc sử dụng công nghệ để thực hiện các tác vụ với sự can thiệp tối thiểu của con người. Trong CNTT, automation tập trung vào việc thay thế các thao tác thủ công lặp đi lặp lại bằng các kịch bản (scripts) hoặc phần mềm.

**Các cấp độ của Automation trong hệ thống:**

- **Task Automation (Tự động hóa tác vụ):** Là cấp độ cơ bản nhất. Ví dụ: Viết một đoạn Bash script để tự động backup dữ liệu hàng đêm hoặc giải nén tệp tin khi nó được tải lên.
    
- **Infrastructure Automation (Tự động hóa hạ tầng):** Sử dụng các công cụ như Terraform hoặc Ansible để thiết lập máy chủ, cấu hình mạng mà không cần vào từng giao diện quản lý để click chuột. Khái niệm này còn gọi là **Infrastructure as Code (IaC)**.
    
- **Deployment Automation (Tự động hóa triển khai):** Một phần của quy trình CI/CD, giúp tự động đưa code từ môi trường phát triển lên môi trường thử nghiệm hoặc production.

**Lợi ích của Automation:**

- **Tính nhất quán (Consistency):** Máy móc luôn thực hiện một tác vụ theo đúng một cách duy nhất, loại bỏ sai sót do yếu tố con người ("human error").
    
- **Tốc độ:** Thực hiện các tác vụ hàng loạt nhanh hơn gấp nhiều lần so với thao tác thủ công.
    
- **Khả năng lặp lại (Repeatability):** Dễ dàng tái tạo lại một môi trường máy chủ giống hệt nhau ở nhiều khu vực địa lý khác nhau.

---
# Parallel Computation

**Parallel computation** là phương pháp **giải quyết một bài toán bằng cách chia nó thành nhiều phần nhỏ**, sau đó **thực hiện các phần này đồng thời (song song)** trên **nhiều đơn vị xử lý** nhằm **giảm tổng thời gian thực thi**.

Nói cách khác, thay vì:
- Một CPU làm toàn bộ công việc **tuần tự từ đầu đến cuối**

Thì ta:
- Chia công việc thành nhiều phần
- Nhiều CPU / core / node cùng xử lý **cùng lúc**

👉 Mục tiêu cuối cùng của parallel computation là **tăng tốc độ tính toán (performance)** và **xử lý được các bài toán lớn hơn**.


**Vì sao Parallel Computation là cần thiết?**

Trong lịch sử, hiệu năng máy tính tăng chủ yếu nhờ:
- CPU chạy nhanh hơn
- Xung nhịp cao hơn

Tuy nhiên, đến một thời điểm:
- CPU không thể tăng xung mãi (giới hạn nhiệt, năng lượng)
- **Moore’s Law chậm lại**
- **Von Neumann Bottleneck** trở nên nghiêm trọng

👉 Cách duy nhất để tiếp tục tăng hiệu năng là:

> **Làm nhiều việc cùng lúc thay vì làm nhanh hơn một việc**

Đó chính là lý do **parallel computation trở thành bắt buộc**, không còn là lựa chọn.

**Song song (Parallel) khác gì với đồng thời (Concurrent)?**

**Parallel (song song):**
- Nhiều tác vụ **thực sự chạy cùng lúc**
- Cần **nhiều đơn vị xử lý vật lý**
- Ví dụ: 4 core xử lý 4 phép tính cùng thời điểm

**Concurrent (đồng thời):**
- **Nhiều tác vụ cùng tồn tại và được xử lý chồng chéo về mặt thời gian**, **nhưng không nhất thiết chạy cùng lúc tại cùng một thời điểm**.
- Có thể chỉ dùng **1 CPU**, Một CPU **có thể xử lý nhiều task**, CPU **luân phiên** giữa các task, Các task **tiến triển xen kẽ**
- Ví dụ: hệ điều hành chuyển qua lại giữa các process

**📌 Ví dụ**
Một server:
- 1000 client gửi request
- CPU 1 core

Server:
- Xử lý request A → tạm
- Chuyển sang B → tạm
- Chuyển sang C → …

➡️ **Concurrent**  
➡️ Không nhanh hơn cho từng request  
➡️ Nhưng **phục vụ được nhiều client**

**Các cấp độ của Parallel Computation**

1. **Instruction-Level Parallelism (ILP)**

Ở cấp thấp nhất, CPU có thể:
- Thực hiện nhiều instruction cùng lúc
- Thông qua:
    - Pipelining
    - Superscalar execution
    - Out-of-order execution

📌 Cấp độ này **do phần cứng xử lý**, lập trình viên **không can thiệp trực tiếp**.

2. **Data Parallelism**

Data parallelism xảy ra khi:
- Cùng một phép toán
- Áp dụng lên **nhiều phần tử dữ liệu khác nhau**
- Thực hiện đồng thời

Ví dụ:
- Cộng hai mảng
- Nhân ma trận
- Xử lý ảnh (mỗi pixel là một phần tử)

📌 GPU là ví dụ điển hình cho data parallelism.

3. **Task Parallelism**
Task parallelism xảy ra khi:
- Các **tác vụ khác nhau**
- Có thể chạy song song

Ví dụ:
- Một thread xử lý input
- Một thread xử lý tính toán
- Một thread ghi output

📌 Đây là dạng phổ biến trong **ứng dụng server và distributed systems**.

**Mô hình kiến trúc cho Parallel Computation**

1. **Shared Memory Model**

Trong mô hình shared memory:
- Nhiều processor / core
- **Chia sẻ cùng một không gian bộ nhớ**
- Giao tiếp bằng cách:
    - Đọc / ghi biến chung

Ví dụ:
- Multi-core CPU
- SMP (Symmetric Multiprocessing)

Ưu điểm:
- Lập trình tương đối dễ
- Giao tiếp nhanh

Nhược điểm:
- Dễ xảy ra **race condition**
- Cần synchronization (lock, semaphore)
- Khó scale lên rất nhiều core

2. **Distributed Memory Model**

Trong mô hình distributed memory:
- Mỗi processor có **bộ nhớ riêng**
- Không thể truy cập trực tiếp bộ nhớ của nhau
- Giao tiếp qua:
    - Message passing (send / receive)

Ví dụ:
- Cluster
- Cloud
- Supercomputer

**Ưu điểm:**
- Scale rất tốt
- Không race condition trên bộ nhớ

**Nhược điểm:**
- Lập trình phức tạp hơn
- Chi phí truyền thông (communication overhead)

**Mô phỏng các giai đoạn của data parallelism**

![[Pasted image 20260317155733.png]]
![[Pasted image 20260317155739.png]]
![[Pasted image 20260317155746.png]]
**Giới hạn của Data Parallelism**

1. **Không phải bài toán nào cũng áp dụng được Data Parallelism**
- **Data parallelism** dựa trên giả định rằng: Dữ liệu đầu vào có thể được chia thành nhiều phần **độc lập**, mỗi phần có thể xử lý song song mà ít và hạn chế phụ thuộc vào phần khác.
- Tuy nhiên, **nhiều bài toán không thỏa mãn điều này như**: 
	- Dữ liệu **có tính phụ thuộc chặt chẽ**, 
	- Kết quả của phần này cần kết quả của phần khác, Ví dụ:
		- Thuật toán tuần tự (sequential algorithms)
		- Các bài toán có trạng thái toàn cục (global state)

➡️Nếu tách ra, các tiến trình vẫn phải liên tục trao đổi thông tin → tăng communication overhead 


2. **Dữ liệu có thể không chia nhỏ được (Data not splittable)**
- Dữ liệu quá nhỏ, Không đủ để chia thành nhiều phần --> Overhead lớn hơn lợi ích mang lại ➡️ **Hiệu năng tổng thể giảm thay vì tăng**
- Dữ liệu có cấu trúc phức tạp, Ví dụ: đồ thị (graph), cây (tree), dữ liệu liên kết nhiều chiều
- Việc chia dữ liệu làm mất tính toàn vẹn, Ví dụ: chia chuỗi, chia tập giao dịch có quan hệ chéo.

➡️ Điều này khiến:
- Không thể tận dụng nhiều CPU / node
- Hoặc phải xử lý lại rất nhiều thông tin phụ trợ

3. **I/O Bottleneck**

Trong nhiều hệ thống data-parallel, **thời gian xử lý không phải là vấn đề lớn nhất**, mà là 
- Đọc dữ liệu từ:
	- Disk
	- Distributed storage (HDFS, S3, GCS)
- Ghi kết quả ra ngoài
- Truyền dữ liệu giữa các node

➡️ **Phần lớn thời gian bị “kẹt” ở I/O**, không phải computation (tính toán và xử lý)

4. **Overhead khi chia và gộp dữ liệu và Chi phí truyền dữ liệu qua mạng (Network Overhead)**

- Overhead chia dữ liệu: Phân tích dữ liệu, Tách thành nhiều phần, Gán từng phần cho từng node ➡️ Tốn: CPU, bộ nhớ, thời gian khởi tạo

- Overhead gộp kết quả: Thu thập kết quả từ nhiều node, Kết hợp thành kết quả cuối cùng, Giải quyết xung đột hoặc đồng bộ ➡️ Nếu số node lớn: Thời gian tổng hợp tăng, Dễ gây nghẽn mạng

- Các vấn đề thường gặp của network overhead: Latency cao, bandwidth quá tải, Packet loss / retry ➡️ Đặc biệt nghiêm trọng khi: Dữ liệu lớn, Giao tiếp thường xuyên giữa các node

---
# The MapReduce Paradigm

**MapReduce là gì?**

**MapReduce** là một **mô hình lập trình (programming paradigm)** dùng để:
- Xử lý **dữ liệu rất lớn (big data)**
- Trên **nhiều máy tính (cluster)**
- Theo cách **song song + phân tán**
- Nhưng **đơn giản hóa tối đa cho lập trình viên**

Ý tưởng cốt lõi:

> Chia dữ liệu lớn thành nhiều phần → xử lý song song từng phần → gộp kết quả lại

MapReduce **không phải là một công nghệ cụ thể**, mà là:
- Một **mô hình tư duy**
- Một **cách tổ chức tính toán song song dựa trên dữ liệu**

**Hai hàm cốt lõi: Map và Reduce**

1. **Hàm Map**

Hàm Map có dạng khái quát:

```
Map(key_in, value_in) → list(key_intermediate, value_intermediate)
```

Ý nghĩa:
- Nhận **một mẩu dữ liệu đầu vào**
- Xử lý nó
- Sinh ra **các cặp key–value trung gian**

👉 Map **không tổng hợp**, chỉ **chuyển đổi và phát sinh dữ liệu**

2. **Hàm Reduce**

Hàm Reduce có dạng:

```
Reduce(key_intermediate, list(value_intermediate)) → list(value_out)
```

Ý nghĩa:
- Nhận **tất cả giá trị ứng với cùng một key**
- Gộp / tổng hợp / tính toán
- Sinh ra **kết quả cuối cùng**

👉 Reduce là nơi **kết hợp dữ liệu**



**Luồng hoạt động tổng thể của MapReduce với ví dụ "Word Count"**

![[Pasted image 20260317155817.png]]

**Bài toán:** Đếm số lần xuất hiện của mỗi từ trong tập văn bản lớn.

1. **Bước 1: Input Splitting (Chia dữ liệu)**
Hệ thống:
- Chia dữ liệu thành nhiều **split**
- Mỗi split được xử lý bởi **một Map task**

⚠️ Việc chia này **do hệ thống tự làm**, không phải lập trình viên.

2. **Bước 2: Mapping (Xử lý song song)**

Ví dụ: Mapper 1 xử lý chapter 1 của đoạn text:

```
"cloud computing is powerful"
```

Output:

```
(cloud, 1)
(computing, 1)
(is, 1)
(powerful, 1)
```

Ví dụ: Mapper 2 xử lý chapter 2 của đoạn text:

```
"cloud is scalable"
```

Output: 

```
(cloud, 1)
(is, 1)
(scalable, 1)
```

👉 Tại thời điểm này:
- Mọi mapper chạy **song song**
- Không cần biết đến nhau
- Không chia sẻ bộ nhớ

3. **Bước 3: Shuffling (Phân phối lại dữ liệu)**
Đây là **bước quan trọng nhất và tốn kém nhất** trong MapReduce.
Hệ thống sẽ:
- Gom tất cả các cặp `(key, value)`
- Gửi chúng đến reducer tương ứng dựa trên **key**

Ví dụ:

```
(cloud, 1)  → Reducer A
(cloud, 1)  → Reducer A
(is, 1)     → Reducer B
(is, 1)     → Reducer B
(computing,1) → Reducer C
(powerful,1) → Reducer C
(scalable,1) → Reducer C
```

👉 Việc truyền dữ liệu này:
- Diễn ra qua **network**
- Là nguyên nhân chính gây **network bottleneck**

4. **Bước 4: Sorting & Grouping**
Trước khi Reduce:
- Hệ thống **tự động sắp xếp**
- Và **gom các value theo key**

5. **Bước 5: Reducing (Tổng hợp kết quả)**

6. **Bước 6: Output**
Kết quả được ghi ra:
- Distributed file system (HDFS, GFS)
- Hoặc storage cloud (S3, GCS)

**Ưu điểm**

MapReduce **mở rộng (scale) rất tốt** vì:
- Map tasks độc lập → dễ mở rộng
- Reduce tasks độc lập theo key
- Có thể chạy trên hàng chục, hàng trăm máy Miễn là:
	- Dữ liệu chia được
	- Reduce không trở thành bottleneck

MapReduce tự động xử lý lỗi:
- Nếu một mapper chết:  
    → chạy lại mapper đó trên máy khác
- Nếu reducer chết:  
    → chạy lại reducer
- Dữ liệu đầu vào vẫn nằm trên distributed storage

👉 Lập trình viên **không cần xử lý lỗi**

---
# Distributing Load

**Distributing load (phân phối tải)** là quá trình:

- Chia công việc tính toán
- Và phân phối nó cho nhiều **compute instances** (CPU core, VM, node, container, …)

Mục tiêu **không phải** là:

> chia dữ liệu cho đều

Mà là:

> **chia khối lượng công việc cho đều**

**Nguyên lý cốt lõi của phân phối tải**

```
Tổng thời gian = instance chạy lâu nhất
```

Trong hệ thống song song:

> **Tổng thời gian thực thi bị quyết định bởi instance chạy lâu nhất**

Ví dụ:
- Node A chạy 2 giây
- Node B chạy 2 giây
- Node C chạy 10 giây

➡️ Toàn bộ job **phải chờ 10 giây**

👉 Dù 2 node kia đã xong sớm.

**Vì sao phải chia tải (workloads) “cân bằng”?**

Nếu toàn bộ dữ liệu hoặc yêu cầu đổ dồn vào một node (CPU/GPU/Server) duy nhất, node đó sẽ nhanh chóng chạm ngưỡng giới hạn.
- **Hệ quả:** Thời gian phản hồi tăng vọt (lag), các tác vụ bị xếp hàng chờ vô thời hạn.
- 👉 **Giải pháp:** Phân phối tải giúp tận dụng sức mạnh của nhiều máy nhỏ thay vì dựa dẫm vào một "siêu máy tính" đắt đỏ nhưng vẫn có giới hạn.

**Khả năng chịu lỗi (Fault Tolerance) và Tính sẵn sàng**
**Khi có Distributing Load:** Nếu một node bị sập, bộ điều phối (Load Balancer) sẽ tự động chuyển hướng công việc sang các node còn lại đang hoạt động tốt. Người dùng hoặc hệ thống xử lý sẽ không nhận ra có sự gián đoạn.

**Khả năng mở rộng (Scalability)**

**Tối ưu hóa chi phí và hiệu suất (Cost-Efficiency)**
- **Chi phí:** Việc sở hữu 10 máy tính cấu hình tầm trung thường rẻ hơn rất nhiều so với việc sở hữu 1 máy tính có sức mạnh gấp 10 lần.
- **Hiệu suất:** Trong Data Parallelism, việc phân phối giúp các phần dữ liệu được tính toán đồng thời. Nếu bạn có 10 phần dữ liệu và 10 máy, thời gian xử lý về lý thuyết sẽ giảm đi 10 lần.



- Hash functions are commonly used to distribute load evenly
    
- Data pieces must be small enough to allow flexibility, but large enough to preserve logical meaning
    
- Load distribution always incurs overhead and is only beneficial for sufficiently large and complex workloads

**“Complexity does not correlate with data size”**

Nó có nghĩa là:
- Không thể chỉ dựa vào **kích thước dữ liệu**
- Phải dựa vào **đặc tính của bài toán**

➡️ Cần **cơ chế phân phối đặc biệt**, không chia đều theo file size

---
# Monolithic

**Monolithic architecture** là kiến trúc phần mềm trong đó:

> **Toàn bộ ứng dụng được xây dựng, triển khai và chạy như một khối thống nhất (single unit).**

Điều này có nghĩa là:
- Một codebase chính
- Một tiến trình (process) hoặc một tập tiến trình gắn chặt
- Một lần build → một artifact
- Một lần deploy → deploy toàn bộ hệ thống

📌 **Monolithic ≠ code xấu**  
📌 **Monolithic ≠ không chia module**

Một ứng dụng monolithic **HOÀN TOÀN có thể**:
- Chia thành nhiều layer
- Chia thành nhiều module
- Có kiến trúc rõ ràng

Ví dụ một monolithic backend chuẩn:

```diff
- controller/
- service/
- repository/
- domain/
- config/
```

👉 **Vẫn là monolithic**, vì:
- Build chung
- Deploy chung
- Chạy chung

**Đặc điểm cốt lõi của Monolithic**

1. **Single deployable unit**

Toàn bộ hệ thống:
- Được build thành **một khối**
- Khi thay đổi **một phần nhỏ**, vẫn phải:
    - Build lại toàn bộ
    - Deploy lại toàn bộ

📌 Đây là **đặc điểm quan trọng nhất**.

2. **Shared runtime & memory**
- Các module:
    - Chạy chung process
    - Chia sẻ memory

- Gọi nhau bằng:
    - Function call
    - Method call

➡️ **Không cần network** giữa các module.

3. **Giao tiếp nội bộ rất nhanh**
Do:
- Không qua HTTP
- Không qua serialization/deserialization
- Không có latency mạng

👉 Hiệu năng nội bộ **rất cao**.

**Kiến trúc điển hình của Monolithic**

```
Client
  ↓
Controller (API / UI layer)
  ↓
Service (business logic)
  ↓
Repository / Data Access Layer
  ↓
Database
```

![[Pasted image 20260317155841.png]]

📌 Tất cả các lớp này:

- Nằm trong **một ứng dụng**
- Chạy trong **một runtime**

**Ưu điểm của Monolithic**
- Đơn giản để phát triển ban đầu: Dễ setup, Ít dùng các công cụ phức tạp, Ít cấu hình
- Phù hợp với startup, mô hình MVP, dự án nhỏ & vừa
- Dễ debug & test khi log tập trung vào 1 thứ duy nhất, không cần truy tìm lỗi qua nhiều service.
- Hiệu năng tốt khi Gọi hàm nội bộ, Không có network overhead
- Với nhiều bài toán: monolithic **NHANH hơn microservices**
- Dễ deploy, Không cần orchestration phức tạp, Development flow đơn giản chỉ là submit changes, review, merge code và continue (Một pipeline CI/CD)

**Nhược điểm của Monolithic**

- Khó mở rộng (scalability): muốn scale 1 module thì phải scale **toàn bộ hệ thống** 👉 Lãng phí tài nguyên.
- Sửa 1 chức năng nhỏ nhưng phải Build và Deploy lại tất cả ➡️ Rủi ro cao hơn khi hệ thống lớn, tốn nhiều thời gian.
- Nếu thiết kế nghiệp vụ, mô hình kém, không giữ boundary rõ ràng, Module phụ thuộc chồng chéo lung tung ➡️ Monolithic khiến code khó bảo trì (Đây là vấn đề thiết kế, không phải do monolithic tự tạo ra)
- Tính ổn định không cao. Bất kì một lỗi nào có thể khiến toàn bộ application bị crash.

## Coupling

**Coupling** là **mức độ phụ thuộc giữa các module/thành phần** trong một hệ thống.
- **Low coupling**:
    - Module A ít phụ thuộc vào module B
    - Thay đổi B → ít ảnh hưởng A
- **High coupling**:
    - Module phụ thuộc chặt
    - Thay đổi 1 chỗ → crash nhiều chỗ

📌 Mục tiêu thiết kế phần mềm:

> **Low coupling – High cohesion**


**Vì sao monolithic DỄ bị coupling?**

Monolithic có đặc điểm:
- Chạy chung process
- Chia sẻ memory
- Gọi hàm trực tiếp

➡️ Điều này **vô tình khuyến khích**:

- Gọi trực tiếp vào implementation
- Truy cập data của module khác
- Phụ thuộc chéo

📌 **Coupling không phải bắt buộc**, nhưng **rất dễ xảy ra nếu không thiết kế cẩn thận**. 

---
# Microservices

**Microservices architecture** là kiến trúc trong đó:

> **Một hệ thống được chia thành nhiều dịch vụ nhỏ, độc lập, mỗi dịch vụ chịu trách nhiệm cho một chức năng nghiệp vụ cụ thể, và giao tiếp với nhau qua mạng.**

Các điểm cốt lõi:
- Nhiều service nhỏ
- Mỗi service:
    - Chạy độc lập
    - Deploy độc lập
    - Scale độc lập
- Giao tiếp qua:
    - HTTP / REST
    - gRPC
    - Message queue

**Đặc điểm cốt lõi của Microservices**

1. **Service autonomy (tính độc lập)**

Mỗi microservice:
- Có codebase riêng
- Có lifecycle riêng
- Có pipeline CI/CD riêng

👉 Thay đổi service A **không cần deploy service B**.

2. **Network-based communication**

|Monolithic|Microservices|
|---|---|
|Function call|Network call|
|Shared memory|Không shared memory|
|Rất nhanh|Có latency|

📌 Network **ép coupling thấp**, nhưng tạo **overhead**.

3. **Database per service**
Mỗi service:
- **Sở hữu dữ liệu của chính nó**
- Không cho service khác truy cập DB trực tiếp

4. **Independent scaling**
- Service nào tải cao → scale service đó
- Không scale toàn hệ thống

📌 Đây là **lợi thế lớn nhất về mặt hệ phân tán**.

**Ví dụ minh họa**

Một hệ thống thương mại điện tử:

|Microservice|Chức năng|
|---|---|
|User Service|Quản lý user|
|Auth Service|Đăng nhập|
|Product Service|Sản phẩm|
|Order Service|Đơn hàng|
|Payment Service|Thanh toán|
|Notification Service|Email/SMS|

➡️ Mỗi service:
- Chạy trên container riêng
- Có DB riêng
- Có API riêng

**Ưu điểm của Microservices**

- Giảm coupling nhờ giao tiếp qua API, Không truy cập DB của nhau. 
- Scalability tốt: Scale theo từng service chứ không phải toàn bộ ứng dụng, Phù hợp khi workload không đồng đều
- Microservices có thể phát triển với nhiều ngôn ngữ khác nhau.
- Phát triển song song: Team A làm service A, Team B làm service B 👉 Ít xung đột code.
- Phù hợp với hệ thống lớn
- Isolated: 1 serivce sẽ là 1 đơn vị triển khai. Nó có thể được chỉnh sửa, test và deployed như 1 đơn vị mà không ảnh hưởng đến những khía cạnh khác.
- Quá trình phát triển và triển khai một service sẽ trở nên dễ dàng và linh động thông qua việc sử dụng CI/CD như Travis, Jenskin, Circle CI ....

**Nhược điểm & thách thức**

- Độ phức tạp cao vì  Distributed systems (hệ thống phân tán) phức tạp và khó quản lý. 📌 **Microservices = Distributed systems problems**
- Số lượng service càng lớn thì vấn đề về management complexity cũng tăng theo.
- Latency & overhead
- Debug & testing khó vì phải lần và truy tìm lỗi qua từng service
- Chi phí vận hành cao: cần có 1 đội ngũ devops, giám sát, quản lý

---
## Service Mesh

**Vấn đề nảy sinh trong microservices**

Trong **microservice architecture**, một hệ thống có thể gồm:

- Hàng chục đến hàng trăm service nhỏ
- Mỗi service chạy nhiều instance
- Các service **giao tiếp với nhau qua mạng**

📌 Khi số lượng service tăng lên, các vấn đề sau xuất hiện:
- **Giao tiếp service–to–service phức tạp**: Service A gọi Service B, B gọi C, C gọi D --> Retry?, Timeout?, Load balancing?, Encryption?, Encryption?
- **Logic hạ tầng bị trộn vào code nghiệp vụ:** Nếu **không có service mesh**, developer phải:
	- Viết code retry
	- Viết code circuit breaker
	- Viết code TLS
	- Viết code logging / tracing
👉 Code **phức tạp**, khó bảo trì.
- **Quản lý không nhất quán:**
	- Service Java xử lý retry khác service Node.js
	- Timeout mỗi team set khác nhau
	- Khó debug hệ thống phân tán

**Service Mesh là gì?**

**Service mesh** là:

> Một **lớp cơ sở hạ tầng chuyên dụng** dùng để **quản lý, kiểm soát và quan sát giao tiếp giữa các microservices**, **tách biệt hoàn toàn khỏi code ứng dụng**.

Nó cung cấp các tính năng như cân bằng tải, quản lý lỗi (circuit breaking), theo dõi (tracing), ghi log (logging) và xác thực

Nói ngắn gọn:

> **Service mesh quản lý “networking giữa services” thay cho developer.**


📌 Service mesh **bổ sung**, không thay thế các: API Gateway, Load Balancer truyền thống, Kubernetes, microservices

**Kiến trúc Service Mesh**

Service mesh gồm **2 thành phần chính**:
- **Data Plane**: Sidecar Proxy --> Mỗi service instance đi kèm **1 proxy**, thường dùng `Envoy`

📌 Mô hình gọi là **sidecar pattern**.

```
[Service A] <-> [Proxy A] <==network==> [Proxy B] <-> [Service B]
```

**Vai trò proxy**
- Intercept toàn bộ traffic vào/ra service
- Thực hiện:
    - Load balancing
    - Retry
    - Timeout
    - Circuit breaking
    - mTLS
    - Metrics & tracing

- **Control Plane:**

Control plane:
- Quản lý cấu hình
- Phân phối policy xuống proxies
- Thu thập telemetry

Ví dụ:
- Istiod (Istio)
- Linkerd control plane

**Service Mesh hoạt động như thế nào?**

**Bước 1: Request được gửi**
Service A gửi request đến Service B

**Bước 2: Proxy A chặn request**
- Áp dụng policy:
    - Retry nếu lỗi
    - Thêm header trace
    - Mã hóa mTLS

**Bước 3: Request đi qua mạng**
- Proxy A → Proxy B

**Bước 4: Proxy B xử lý**
- Giải mã mTLS
- Kiểm tra policy
- Forward request vào Service B

**Bước 5: Response quay lại**
- Đi ngược lại qua các proxy
- Ghi metrics & tracing

**Service Mesh giải quyết những vấn đề gì?**

**Service-to-service communication**
- Load balancing thông minh
- Traffic routing (canary, blue-green)
- Retry & timeout nhất quán

**Reliability & Resilience**
- Circuit breaker: Ngắt kết nối đến một service đang lỗi để tránh làm nghẽn toàn bộ hệ thống.
- Rate limiting
- Fault injection (test chaos)

**Security**
- mTLS tự động
- Identity cho từng service
- Không cần code security trong app

**Observability**
- Distributed tracing
- Metrics chi tiết
- Service dependency graph

📌 Rất quan trọng cho **distributed systems debugging**.

---
# Distributed Systems vs Cloud Native

## Distributed Systems

**Distributed system (hệ thống phân tán)** là:

> Một hệ thống gồm **nhiều máy tính độc lập**, kết nối qua mạng, **phối hợp với nhau** để thực hiện một nhiệm vụ chung, và **đối với người dùng trông như một hệ thống duy nhất**.

Đặc điểm cốt lõi

- Nhiều node (computer/process)
- Giao tiếp qua **network**
- Không chia sẻ memory
- Có **partial failure**
- Có **latency**
- Có **concurrency**

1. **Monolithic applications on each node**

Trong mô hình distributed system truyền thống:
- Mỗi node (máy chủ) thường **chạy một ứng dụng nguyên khối (monolithic)**
- Ứng dụng chứa **toàn bộ logic**: xử lý nghiệp vụ, truy cập dữ liệu, giao tiếp mạng
- Việc “distributed” ở đây chủ yếu là **chạy cùng một ứng dụng trên nhiều máy khác nhau**

👉 Nghĩa là:

> Ứng dụng **không được chia nhỏ theo chức năng**, mà chỉ được **nhân bản**.

2. **Multiple instances of one application**

- Hệ thống có **nhiều instance của cùng một ứng dụng**
- Mỗi instance có code giống nhau
- Mục tiêu chính:
    - Tăng khả năng chịu tải
    - Tăng độ sẵn sàng (high availability)

👉 Đây là **horizontal scaling**, nhưng vẫn là **scale một khối lớn**.

3. **Static set of instances**

- Số lượng instance thường:
    - Được cấu hình **cố định**
    - Hoặc thay đổi **bằng tay** (manual scaling)
- Hệ thống **ít linh hoạt**
- Việc thêm/bớt node thường cần:
    - Thay đổi cấu hình
    - Restart service
    - Can thiệp của admin

4. **Persistent applications**

- Ứng dụng chạy **lâu dài** trên server
- Khi đã start:
    - Chạy liên tục
    - Ít khi bị huỷ hoặc tạo mới
- Trạng thái (state) thường:
    - Lưu trong bộ nhớ
    - Gắn chặt với instance

👉 Điều này làm cho:

- Failover khó
- Migration khó
- Scaling chậm

5. **Fixed number of instances**

- Số lượng instance:
    - Ít thay đổi
    - Không tự động theo tải
- Phải **dự đoán trước tải**
- Dẫn đến:
    - Lãng phí tài nguyên khi ít người dùng
    - Quá tải khi nhu cầu tăng đột biến

---
## Cloud Native

**Cloud-native** KHÔNG phải là một loại hệ thống, mà là:

> **Một cách thiết kế, xây dựng và vận hành ứng dụng để tận dụng tối đa môi trường và đặc tính của cloud.**

Cloud-native là:

> Một **cách thiết kế và vận hành distributed systems hiện đại hơn**

Cloud-native tập trung vào:
- Elasticity
- Scalability
- Resilience
- Automation

Cloud-native applications thường:
- Chạy trên cloud
- Dùng container
- Có orchestration (Kubernetes)
- Sử dụng microservices
- Có CI/CD
- Designed for failure


Có thể tóm gọn:

> **Mọi cloud-native application đều là distributed system,  
> nhưng không phải distributed system nào cũng là cloud-native.**


1. **Containers / Pods in each microservice**

- Ứng dụng được chia thành **nhiều microservice**
- Mỗi microservice:
    - Chạy trong **container**
    - Trên Kubernetes, container nằm trong **pod**
- Mỗi microservice:
    - Có vòng đời riêng
    - Có khả năng scale độc lập

👉 Đây là khác biệt **cốt lõi** so với distributed truyền thống.

2. **Multiple instances of multiple microservices**
- Không chỉ có nhiều instance
- Mà là:
    - Nhiều instance
    - Của **nhiều microservice khác nhau**
- Ví dụ:
    - Auth service: 2 pods
    - Payment service: 10 pods
    - Search service: 20 pods

👉 Scale **theo nhu cầu thực tế**, không phải scale toàn hệ thống.

3. **Instances may move (placement)**
- Instance (pod/container):
    - Có thể bị huỷ
    - Được tạo lại
    - Chạy trên node khác
- Kubernetes quyết định:
    - Chạy ở đâu
    - Di chuyển khi node lỗi hoặc quá tải

👉 Ứng dụng **không được giả định** rằng:

- “Tôi luôn chạy trên máy A”
- “IP của tôi không đổi”

4. **Ephemeral containers**

- Container là **tạm thời (ephemeral)**
- Có thể:
    - Chết bất cứ lúc nào
    - Được tạo lại bất cứ lúc nào
- Không được lưu state bên trong container

👉 Cloud-native yêu cầu:
- Stateless service
- State nằm ở:
    - Database
    - Object storage
    - External service

5. **Autoscaling creates / destroys instances**
- Autoscaling:
    - Tự động tạo thêm instance khi tải tăng
    - Tự động huỷ instance khi tải giảm
- Dựa trên:
    - CPU
    - Memory
    - Request rate
    - Custom metrics

👉 Đây là **điểm mạnh nhất của cloud-native**:

- Linh hoạt
- Tiết kiệm chi phí
- Phản ứng nhanh với workload

---
# Controller

**Controller** là một **thành phần điều khiển (control component)** có nhiệm vụ:

> **Quan sát trạng thái hiện tại của hệ thống và liên tục thực hiện các hành động để đưa hệ thống về trạng thái mong muốn (desired state).**

Điểm mấu chốt:
- Controller **không xử lý nghiệp vụ người dùng**
- Controller **không trực tiếp làm computation**
- Controller **quản lý, điều phối và đảm bảo tính đúng đắn của hệ thống**

Controller luôn vận hành theo vòng lặp:

> **Observe → Compare → Act → Repeat**

![[Pasted image 20260317155914.png]]

Hay nói rõ hơn:

1. Quan sát trạng thái thực tế
2. So sánh với trạng thái mong muốn
3. Thực hiện hành động để điều chỉnh
4. Lặp lại liên tục

Đây là **control loop**, nền tảng của controller trong mọi distributed system hiện đại.


**Vì sao distributed system cần controller?**
Distributed system có các đặc điểm:
- Nhiều node
- Nhiều tiến trình chạy song song
- Có thể lỗi bất kỳ lúc nào
- Trạng thái thay đổi liên tục

👉 **Không thể quản lý bằng cách tĩnh (static configuration)**

**Vai trò chính của controller trong distributed system**

1. **Quản lý trạng thái hệ thống (State management)**
Controller:
- Theo dõi:
    - Node nào đang sống
    - Service nào đang chạy
    - Replica nào bị lỗi
- Đảm bảo:
    - Trạng thái hệ thống luôn gần với trạng thái mong muốn

Ví dụ:
- Controller sẽ ping tới node để kiểm tra xem network có hoạt động không
- Controller tạo request tới node để kiểm tra xem service hoạt động bình thường không
- Sau đó sẽ thông báo kết quả tới admin hoặc tự động xử lý.

2. **Tự động hoá (Automation)**
Không controller
- Admin phải:
    - Restart service
    - Reassign workload
    - Scale thủ công

Có controller:
- Tự động:
    - Restart
    - Reschedule
    - Rebalance
    - Scale


3. **Xử lý failure (Fault tolerance)**

Distributed system **luôn có lỗi** (failure là normal case).
Controller:
- Phát hiện lỗi
- Khoanh vùng lỗi
- Khôi phục hệ thống

Ví dụ:
- Node chết
- Controller:
    - Đánh dấu node unhealthy
    - Di chuyển workload sang node khác

4. **Điều phối tài nguyên (Resource orchestration)**

Controller quyết định:
- Chạy cái gì
- Chạy ở đâu
- Chạy bao nhiêu

Điều phối:
- CPU
- Memory
- Network
- Storage

👉 Không controller → tài nguyên bị lãng phí hoặc tranh chấp.


5. **Đảm bảo tính nhất quán hành vi (Consistency of behavior)**

Controller đảm bảo:
- Cùng một rule
- Cùng một policy
- Áp dụng trên toàn hệ thống

Ví dụ:
- Tất cả service phải có 3 replica tối thiểu
- Tất cả pod phải có resource limit

**Ví dụ Control Loop trong AutoScaling:**

![[Pasted image 20260317155929.png]]

---
# Hysteresis

**Hysteresis** (hiện tượng trễ) là một cơ chế kiểm soát được thiết kế để ngăn chặn tình trạng hệ thống bị "dao động" (oscillation) liên tục giữa hai trạng thái khi các chỉ số tài nguyên biến động nhẹ quanh `một` ngưỡng nhất định.

Cụ thể, Hysteresis thường được ứng dụng trong tính năng **Autoscaling**

Thay vì chỉ dùng một ngưỡng duy nhất cho cả việc tăng và giảm tài nguyên, Hysteresis thiết lập **khoảng cách biệt** giữa ngưỡng mở rộng (Scale-out) và ngưỡng thu hẹp (Scale-in): 
- **Ngưỡng mở rộng (Upper Threshold):** Ví dụ, hệ thống sẽ thêm máy chủ khi CPU vượt quá **80%**.
- **Ngưỡng thu hẹp (Lower Threshold):** Hệ thống sẽ chỉ gỡ bỏ máy chủ khi CPU giảm xuống dưới **30%** (thay vì 79% hay 80%).

**Tại sao cần Hysteresis?**

- **Tránh hiện tượng Thrashing:** Nếu không có Hysteresis, một biến động nhỏ (ví dụ CPU nhảy từ 79% lên 81% rồi lại về 79%) sẽ khiến hệ thống liên tục bật và tắt máy chủ. Việc này gây lãng phí tài nguyên, tốn thời gian khởi động hệ thống và làm mất ổn định dịch vụ.
- **Tiết kiệm chi phí:** Giúp duy trì một lượng tài nguyên ổn định đủ để xử lý các đợt tăng tải ngắn hạn mà không cần phải thực hiện các lệnh cấu hình lại phức tạp.

**Hysteresis trong hệ thống điều khiển (Control Systems)**
Trong control theory:
- Có **ngưỡng tăng (upper threshold)**
- Có **ngưỡng giảm (lower threshold)**

Hệ thống chỉ:
- **Kích hoạt** khi vượt ngưỡng trên
- **Hủy kích hoạt** khi xuống dưới ngưỡng dưới

**Hysteresis trong Autoscaling**

Ví dụ: Auto scale service

**Không có hysteresis**
- CPU > 70% → scale up
- CPU < 70% → scale down

➡️ CPU dao động quanh 70% → scale liên tục → **thrashing**


**Có hysteresis (chuẩn thực tế)**

- CPU > 75% → scale up
- CPU < 50% → scale down

👉 Vùng **50–75%** là hysteresis zone  
👉 Hệ thống ổn định hơn rất nhiều

**Hysteresis trong Load Balancing**
- Load tăng → thêm backend
- Load giảm → không remove backend ngay
- Chỉ remove khi load giảm **đủ sâu và đủ lâu**

👉 Tránh:

- Thêm server
- Xóa server
- Thêm lại  
    → lãng phí tài nguyên & giảm hiệu năng


**Hysteresis trong Failure Detection**

Ví dụ:
- Node không phản hồi 1 lần → **chưa coi là chết**
- Node không phản hồi **N lần liên tiếp** → mark failed

👉 Hysteresis giúp:
- Tránh false positive
- Tránh “bắn nhầm” node còn sống

**Hysteresis và Controller**

Nhớ lại controller bạn vừa học:

> Observe → Compare → Act → Repeat

Nếu **không có hysteresis**:
- Mỗi vòng lặp nhỏ
- Một thay đổi nhỏ  
    → controller hành động

👉 Gây:
- Oscillation (dao động)
- Instability (mất ổn định)

**Controller có hysteresis**
- Chỉ hành động khi:
    - Vượt ngưỡng rõ ràng
    - Kéo dài đủ lâu
- Bỏ qua nhiễu nhỏ (noise)

👉 Đây là **best practice** trong mọi distributed controller.

---
# Hot Standby

**Hot standby** là một cơ chế **dự phòng (redundancy)** trong đó:

> Một hệ thống phụ (standby/secondary) **luôn chạy song song** với hệ thống chính (primary), luôn được cập nhật trạng thái gần như theo thời gian thực, và có thể **tiếp quản ngay lập tức** khi hệ thống chính gặp sự cố.

**Tại sao cần hot standby?**

Trong hệ thống phân tán:
- Phần cứng có thể hỏng
- Mạng có thể gián đoạn
- Phần mềm có thể crash

👉 Nếu **không có dự phòng**, hệ thống sẽ:
- Ngừng phục vụ
- Mất dữ liệu
- Vi phạm SLA

Hot standby giúp:

- **Giảm downtime**
- **Tăng availability**
- **Đảm bảo continuity của dịch vụ**

