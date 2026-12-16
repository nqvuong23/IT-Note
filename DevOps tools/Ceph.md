## Tổng quan về Ceph

Ceph là một hệ thống lưu trữ phân tán mã nguồn mở, cho phép kết hợp nhiều máy chủ và ổ đĩa vật lý thành một hệ thống lưu trữ thống nhất.

Thay vì lưu trữ dữ liệu trên một máy chủ hoặc một Storage Array tập trung, Ceph phân phối dữ liệu trên nhiều node trong cluster.

3 đặc điểm:
- Storage manager
- Clustered và distributed: chạy trên nhiều server nhưng hoạt động như một tập thể thống nhất
- Data redundancy: data không lưu trên 1 server duy nhất, nó được copy sang nhiều server khác.

Cung cấp 3 loại lưu trữ chính:

- **Object Storage** – Lưu trữ dữ liệu ảnh, video, file log, backup thông qua RESTful API (Ceph RADOS Gateway – RGW)
- **Block Storage** – dùng cho VM, Container (Ceph RBD – RADOS Block Device)
- **File System** – Shared filesystem, tương thích với POSIX (CephFS)

| **Loại Lưu Trữ**   | **Hoạt động như thế nào?**                                                                                       | **Phù hợp với**                                                                        |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **File Storage**   | Dữ liệu được tổ chức dưới dạng **cây thư mục**, truy cập qua giao thức chia sẻ tệp (NFS/SMB).                    | Chia sẻ file giữa nhiều máy chủ, thư mục home của người dùng. (CephFS)                 |
| **Block Storage**  | Dữ liệu được lưu trữ dưới dạng các **khối** không có metadata. Được mount như ổ cứng cục bộ (ví dụ: `/dev/sdb`). | Máy ảo (VMs), cơ sở dữ liệu (Database). (Ceph RBD)                                     |
| **Object Storage** | Dữ liệu được lưu trữ dưới dạng **Object** (Data + Metadata + Key) trong Buckets. Truy cập qua HTTP API.          | Backup, lưu trữ dữ liệu lớn (Big Data), lưu trữ ảnh/video trên web (media). (Ceph RGW) |

Ceph được thiết kế theo triết lý:

- **Distributed:** dữ liệu được phân phối trên nhiều máy chủ.
- **Scalable:** có thể mở rộng bằng cách thêm node hoặc OSD.
- **Highly Available:** tiếp tục cung cấp dịch vụ khi một số thành phần gặp sự cố, trong giới hạn thiết kế.
- **Self-healing:** tự động phát hiện, phục hồi và đồng bộ dữ liệu khi topology thay đổi.
- **Software-defined storage (SDS):** quản lý lưu trữ thông qua phần mềm, không phụ thuộc vào một thiết bị Storage Array chuyên dụng.

---
## Kiến trúc Ceph

Một Ceph cluster được cấu thành từ nhiều **daemon** chạy trên các server khác nhau. Mỗi daemon đảm nhận một nhiệm vụ cụ thể.

Các thành phần cốt lõi:

1. MON – Monitor
2. MGR – Manager
3. OSD – Object Storage Daemon
4. MDS – Metadata Server
5. RGW – RADOS Gateway

Trong đó, **MON, MGR và OSD** là ba thành phần nền tảng của một Ceph Storage Cluster. MDS và RGW chỉ cần khi sử dụng CephFS và Object Storage tương ứng.

---
### MON - Monitor

- quản lý trạng thái và thông tin topology của toàn bộ cluster.
- Quản lý Cluster Map.
- Theo dõi trạng thái các OSD.
- Quản lý authentication và authorization giữa daemon và client.
- Duy trì quorum giữa các Monitor.
- Cung cấp thông tin cluster cho client và các daemon.
- Deployment: 3 MON for redundancy, 1 MON for testing cluster

**Cluster Map là gì?**

Cluster Map là tập hợpcác thông tin mô tả trạng thái và cấu trúc hiện tại của toàn bộ Ceph Cluster, bao gồm:

| Map         | Chức năng                                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| Monitor Map | Danh sách các Monitor (MON) trong cluster và thông tin kết nối của chúng.                                        |
| OSD Map     | Danh sách OSD, trạng thái của OSD (đang hoạt động `up`, tham gia cluster `in`), dung lượng và vị trí             |
| PG Map      | Theo dõi trạng thái và phân bố Placement Groups (PG) trên các OSD.                                               |
| CRUSH Map   | Mô tả cấu trúc vật lý topology của cluster (host, rack, datacenter...) và quy tắc phân phối dữ liệu đến các OSD. |
| MDS Map     | Theo dõi các Metadata Server (MDS), phục vụ CephFS.                                                              |

Các MON duy trì thông tin cluster nhất quán thông qua cơ chế quorum.

**Quorum là gì?**

**Quorum** là cơ chế yêu cầu một nhóm node trong cluster đạt được sự đồng thuận của đa số thành viên để đưa ra quyết định hoặc duy trì hoạt động của cluster.

Trong Ceph, Quorum được sử dụng bởi các **Monitor (MON)** để đảm bảo các MON thống nhất về trạng thái và thông tin của cluster (Cluster Map).

Ví dụ nếu một Ceph cluster có:

- 1 MON: không có khả năng chịu lỗi MON, mất quorum.
- 3 MON: cần ít nhất 2 MON hoạt động để duy trì quorum.
- 5 MON: cần ít nhất 3 MON hoạt động.

Vì vậy, production thường triển khai 3 hoặc 5 MON thay vì chỉ 1 MON.

Lưu ý: MON không trực tiếp lưu trữ dữ liệu người dùng. Nhiệm vụ chính của nó là quản lý trạng thái và metadata của cluster.

---
### MGR – Manager

MGR chịu trách nhiệm thu thập và cung cấp thông tin vận hành của Ceph cluster.

Nhiệm vụ:

- Thu thập cluster runtime metrics và theo dõi cluster state (storage utilization, performance, load)
- Theo dõi storage utilization.
- Theo dõi hiệu năng.
- Cung cấp Ceph Dashboard.
- Chạy các module quản lý và monitoring.

Thông thường triển khai 2 MGR:

- 1 Active Manager.
- 1 Standby Manager.

**Điểm cần phân biệt:** MON quản lý trạng thái và quorum của cluster; MGR tập trung vào monitoring, metrics và management.

---
### OSD - Object Storage Daemon

Đây là thành phần quan trọng nhất về mặt lưu trữ dữ liệu.

OSD trực tiếp quản lý thiết bị lưu trữ và thực hiện các thao tác:

- Read/Write data.
- Replication.
- Recovery.
- Rebalancing.
- Heartbeat giữa các OSD.
- Scrubbing và kiểm tra tính toàn vẹn dữ liệu.

Một OSD thường quản lý một thiết bị lưu trữ riêng, chẳng hạn một HDD hoặc SSD.

Deployement: Sô lượng tối thiểu của OSD = số lượng replica hoặc shard của object. Nếu thấp hơn, các pool không thể đạt trạng thái healthy. Nên có 3 OSD for redudancy trong production.

Một điểm quan trọng: **OSD không đồng nghĩa với ổ cứng.**

- Disk là thiết bị lưu trữ vật lý hoặc virtual disk.
- OSD là daemon quản lý thiết bị đó.
- Một node có thể chạy nhiều OSD.

---
### MDS - Metadata Server

MDS chỉ cần khi bạn triển khai CephFS.

Nhiệm vụ chính:

- Quản lý filesystem metadata.
- Quản lý directory và file names.
- Quản lý file permissions và attributes.
- Điều phối metadata operations.

Deployment: ít nhất 1 server active trên mỗi file system, thêm một server standby nếu cần failover

---
### RGW – RADOS Gateway

RGW là HTTP gateway cho phép ứng dụng truy cập Ceph thông qua REST API. Chỉ cần khi dùng object storage. Deployment: một hoặc nhiều hơn (kết hợp load balancer)

```
Application
    |
    | HTTP / S3 API
    v
RADOS Gateway
    |
    v
RADOS Storage Cluster
```

---
### RADOS

Đây là **nền tảng cốt lõi** của Ceph. Nó lưu trữ dữ liệu dưới dạng các object phân tán trên nhiều OSD, đảm nhiệm:

- lưu trữ dữ liệu
- replication / erasure coding
- cluster map
- recovery & balancing
- tự động chống lỗi

Một số khái niệm cần biết:

| Thuật ngữ   | Ý nghĩa                                                   |
| ----------- | --------------------------------------------------------- |
| Heartbeat   | Kiểm tra tình trạng hoạt động của OSD                     |
| Peering     | Các OSD trong PG thống nhất trạng thái và lịch sử dữ liệu |
| Recovery    | Phục hồi dữ liệu hoặc bản sao bị thiếu                    |
| Rebalancing | Phân phối lại dữ liệu khi topology thay đổi               |
| Scrubbing   | Kiểm tra tính nhất quán dữ liệu                           |

![[Pasted image 20261125111707.png]]

---
#### Object Storage là gi?

Thay vì lưu dữ liệu dưới dạng file hoặc block trực tiếp, RADOS quản lý dữ liệu dưới dạng các object.

Mỗi object có thể bao gồm:

- Object ID.
- Data.
- Metadata.
- Các thuộc tính liên quan.

Ví dụ một ứng dụng muốn lưu trữ file:

```
profile.jpg
```

- File được biểu diễn thành một hoặc nhiều object ở tầng RADOS.
- Mỗi object có Object ID (OID) và các metadata liên quan.
- Object được ánh xạ vào Placement Group (PG).
- CRUSH algorithm xác định OSD nào sẽ lưu trữ object đó.

![[Pasted image 20261130105332.png]]

**RADOS sử dụng object làm đơn vị lưu trữ nội bộ**, bất kể dữ liệu được truy cập từ Ceph Block Device, CephFS hay RGW.

![[Pasted image 20261130105817.png]]

---
#### Pool là gì?

Pool là một **logical partition** trong Ceph, dùng để tổ chức và quản lý dữ liệu.

Khi tạo Pool, bạn có thể cấu hình:

- Số lượng PG (`pg_num`).
- Replication size (số bản sao dữ liệu).
- CRUSH rule (quy tắc phân phối dữ liệu).
- Kiểu lưu trữ: replicated hoặc erasure coded.
- Các chính sách liên quan đến lưu trữ.

Ví dụ, bạn tạo hai Pool:

- `rbd_pool`: Lưu dữ liệu cho Ceph Block Device.
- `rgw_pool`: Lưu dữ liệu phục vụ Object Storage.

Mỗi Pool có cấu hình và mục đích sử dụng riêng.

Một pool không phải một ổ cứng hoặc một node. Nó là một không gian lưu trữ logic được phân phối trên các OSD.

---
#### PG - Placement Group

PG là đơn vị logic trung gian giữa Object và OSD.

Thay vì ánh xạ từng object trực tiếp đến OSD, Ceph nhóm nhiều object vào các PG. Sau đó, CRUSH xác định các OSD chịu trách nhiệm lưu trữ từng PG.

Ví dụ:

![[Pasted image 20261130110318.png]]

Ví dụ:

- Pool có 128 PG.
- Mỗi PG chứa nhiều object.
- Mỗi PG được CRUSH ánh xạ đến 3 OSD nếu replication size = 3.
- Một OSD có thể chứa dữ liệu của nhiều PG khác nhau.

Tại sao cần PG?

- Giảm độ phức tạp trong việc quản lý vị trí object.
- Giúp phân phối dữ liệu.
- Hỗ trợ replication.
- Hỗ trợ recovery và rebalancing.

PG là đơn vị tổ chức dữ liệu logic, không phải một disk hay một daemon.

---
#### CRUSH Algorithm

CRUSH là thuật toán phân phối dữ liệu của Ceph dùng để xác định dữ liệu (Placement Group) sẽ được lưu trữ trên những OSD nào trong cluster.

**Điểm đặc biệt:**

- Client có thể sử dụng Cluster Map và CRUSH algorithm để tính toán vị trí dữ liệu, thay vì phải hỏi một central lookup server cho từng object.
- Đây là một yếu tố quan trọng giúp Ceph mở rộng tốt và tránh phụ thuộc vào một máy chủ định vị dữ liệu duy nhất.

Quá trình diễn ra như sau:

1. Client muốn ghi một object vào Pool.
2. Ceph xác định Placement Group (PG) tương ứng với object.
3. CRUSH sử dụng CRUSH Map và PG ID để tính toán vị trí lưu trữ.
4. CRUSH lựa chọn các OSD phù hợp theo CRUSH Rule.
5. Dữ liệu được ghi lên các OSD được lựa chọn.

**CRUSH Map là gì?** CRUSH Map là cấu hình mô tả cấu trúc topology của Ceph Cluster và các quy tắc phân phối dữ liệu. CRUSH Map có thể chứa các thành phần:

| Thành phần | Ý nghĩa                   |
| ---------- | ------------------------- |
| Root       | Gốc của topology          |
| Datacenter | Trung tâm dữ liệu         |
| Rack       | Tủ rack                   |
| Host       | Máy chủ                   |
| OSD        | Thiết bị lưu trữ          |
| Rule       | Quy tắc phân phối dữ liệu |

Ngoài ra, mỗi bucket/device có thể có weight để CRUSH cân nhắc dung lượng khi phân phối dữ liệu.

**CRUSH Rule là gì?** CRUSH Rule quy định cách CRUSH lựa chọn OSD để lưu dữ liệu. Ví dụ, bạn cấu hình:

- Replication size = 3.
- Failure domain = host.

Điều này có nghĩa là mỗi PG sẽ có 3 bản sao và mỗi bản sao phải nằm trên một host khác nhau.

Nếu một host bị hỏng, các bản sao còn lại vẫn tồn tại trên những host khác.

Đây là một trong những cơ chế giúp Ceph đảm bảo khả năng chịu lỗi (Fault Tolerance).

![[Pasted image 20261125110647.png]]

**Tại sao Ceph cần CRUSH?**

So sánh hai cách tiếp cận:

|Traditional Storage|Ceph CRUSH|
|---|---|
|Thường cần metadata service tra cứu vị trí dữ liệu|Client có thể tự tính toán vị trí dữ liệu|
|Mapping có thể cần cập nhật tập trung|Mapping được tính toán từ CRUSH Map|
|Có thể phát sinh bottleneck tại metadata service|Không cần central lookup server cho từng object|

Một ưu điểm quan trọng là khi thêm hoặc loại bỏ OSD, Ceph có thể tính toán lại vị trí dữ liệu và thực hiện rebalancing mà không phải lập lại toàn bộ mapping cho từng object.

---
#### Replication & Erasure Coding

Trong Ceph, **Replication và Erasure Coding (EC)** là hai cơ chế bảo vệ dữ liệu (Data Protection), giúp dữ liệu vẫn có thể được khôi phục khi một hoặc nhiều OSD hoặc node gặp sự cố.

Hai cơ chế có cách tiếp cận khác nhau:

- **Replication:** Tạo nhiều bản sao hoàn chỉnh của dữ liệu.
- **Erasure Coding:** Chia dữ liệu thành các phần nhỏ và tạo thêm các phần dữ liệu parity để có thể khôi phục dữ liệu khi bị mất.

**Replication:** Replication là cơ chế tạo nhiều bản sao hoàn chỉnh của dữ liệu và lưu chúng trên các OSD khác nhau.

Ví dụ: Bạn có một `object A` dung lượng 1 GB và cấu hình `replication size = 3`.

- `ODS 0`: 1 bản sao đầy đủ của object A
- `ODS 1`: 1 bản sao đầy đủ của object A
- `OSD 2`: 1 bản sao đầy đủ của object A

=> Tổng dung lượng sử dụng: 3 GB.

**Cách hoạt động:**

1. Client gửi yêu cầu ghi dữ liệu đến primary OSD của PG.
2. Primary OSD ghi dữ liệu của object.
3. Primary OSD gửi dữ liệu đến các replica OSD.
4. Các replica OSD ghi dữ liệu.
5. Khi đáp ứng điều kiện xác nhận ghi theo cấu hình, primary OSD trả kết quả cho client.

**Nếu một OSD bị lỗi:**

- Ceph phát hiện OSD bị lỗi.
- PG chuyển sang trạng thái degraded.
- Ceph sử dụng các replica còn lại để tạo bản sao mới trên OSD khác.
- Sau khi hoàn thành, PG trở lại trạng thái healthy.
- **Ví dụ:** Nếu OSD 0 bị lỗi, Ceph có thể tạo lại bản sao trên OSD 3.

|Ưu điểm|Nhược điểm|
|---|---|
|Dễ triển khai và quản lý|Tốn dung lượng lưu trữ|
|Đọc dữ liệu nhanh|Chi phí storage cao|
|Khôi phục dữ liệu tương đối đơn giản|Ghi dữ liệu cần nhân bản nhiều lần|

**Erasure Coding**: Erasure Coding là cơ chế chia dữ liệu thành nhiều data chunks và tạo thêm parity chunks để có thể khôi phục dữ liệu khi một số chunks bị mất.

Ví dụ: Cấu hình EC `k = 2, m = 1`.

Trong đó:

- `k = 2`: Số data chunks.
- `m = 1`: Số parity chunks.

Ví dụ:

![[Pasted image 20261130112355.png]]


**Cách hoạt động:**

1. Client gửi dữ liệu đến Ceph.
2. Ceph chia dữ liệu thành `k` data chunks.
3. Thuật toán Erasure Coding tạo thêm `m` parity chunks.
4. Các chunks được phân phối đến các OSD khác nhau thông qua CRUSH.
5. Khi một số chunks bị mất, Ceph sử dụng các chunks còn lại để tái tạo dữ liệu.

### **Điều gì xảy ra khi OSD bị lỗi?**

Với cấu hình `k = 2, m = 1`:

- Ban đầu có 3 chunks.
- Nếu mất 1 chunk, vẫn còn đủ 2 chunks để khôi phục dữ liệu.
- Nếu mất 2 chunks, dữ liệu không thể khôi phục.

| Ưu điểm                        | Nhược điểm                 |
| ------------------------------ | -------------------------- |
| Tiết kiệm dung lượng           | Tốn CPU để encode/decode   |
| Có khả năng chịu lỗi           | Recovery phức tạp hơn      |
| Phù hợp lưu trữ dung lượng lớn | Có thể tăng độ trễ đọc/ghi |

**Use cases:**

| Use case                      | Khuyến nghị    |
| ----------------------------- | -------------- |
| VM Disk (RBD)                 | Replication    |
| Database storage              | Replication    |
| CephFS metadata pool          | Replication    |
| Backup storage                | Erasure Coding |
| Object Storage dung lượng lớn | Erasure Coding |
| Archive / Cold Storage        | Erasure Coding |

---
#### Ceph hoạt động như thế nào khi đọc và ghi dữ liệu?

- **Write operation**

Quy trình khái quát:

1. Client kết nối đến Ceph cluster.
2. Client lấy Cluster Map từ MON.
3. Client sử dụng CRUSH để xác định PG và các OSD phụ trách PG đó.
4. Client gửi yêu cầu ghi đến Primary OSD.
5. Primary OSD phối hợp với các Replica OSD.
6. Các OSD lưu dữ liệu và xác nhận thao tác.
7. Khi đáp ứng điều kiện ghi an toàn của pool, client nhận acknowledgement.

![[Pasted image 20261125111500.png]]
- **Read operation:**

Quy trình đọc đơn giản hơn:

1. Client xác định object thuộc PG nào.
2. CRUSH xác định các OSD chứa PG.
3. Client đọc dữ liệu từ OSD phù hợp.
4. Client nhận dữ liệu.

----
#### Networking in Ceph

Ceph có thể sử dụng hai loại network:

| Network         | Mục đích                                                                |
| --------------- | ----------------------------------------------------------------------- |
| Public Network  | Giao tiếp giữa client với Ceph, MON, OSD và các daemon                  |
| Cluster Network | Giao tiếp nội bộ giữa các OSD, phục vụ replication, heartbeat, recovery |

![[Pasted image 20261125112230.png]]

Giả sử có:

```
Public Network:  192.168.10.0/24
Cluster Network: 192.168.20.0/24
```

Mỗi node trong ceph cluster có hai network interfaces:

```
ceph-node01

ens33: 192.168.10.11
ens34: 192.168.20.11
```

**Tại sao cần tách hai network?**

- Khi có workload lớn, OSD phải liên tục trao đổi dữ liệu để replication và recovery.
- Nếu tất cả traffic sử dụng cùng một network, recovery traffic có thể cạnh tranh bandwidth với client I/O.
- Tách network giúp phân biệt và quản lý traffic tốt hơn.

**Các yếu tố network quan trọng**

- Bandwidth: khả năng truyền tải dữ liệu.
- Latency: độ trễ giữa các node.
- Packet loss: ảnh hưởng đến quá trình giao tiếp.
- MTU: cần thống nhất cấu hình giữa các thành phần nếu sử dụng Jumbo Frames.
- Network isolation: tránh để traffic không liên quan ảnh hưởng đến storage network.

---
## Phân biệt Ceph với các công nghệ lưu trữ khác

Đây là những công nghệ bạn có thể gặp khi làm System Engineer hoặc Platform Engineer.

|Công nghệ|Bản chất|Khác biệt với Ceph|
|---|---|---|
|NFS|Network File System|Chia sẻ filesystem qua network|
|iSCSI|Block storage protocol|Cung cấp block device qua network|
|GlusterFS|Distributed filesystem|Tập trung vào distributed file storage|
|MinIO|Object Storage|Tập trung vào S3-compatible object storage|
|TrueNAS|Storage platform|Quản lý storage, filesystem và chia sẻ dữ liệu|
|Ceph|Distributed Storage Platform|Block + File + Object trên cùng nền tảng|
