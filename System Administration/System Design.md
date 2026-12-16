# Các layer của một hệ thống on-premise thực tế

### Tầng 1: Hạ tầng cơ sở & Vật lý (Physical Infrastructure & Facility)

Hệ thống on-premise bắt buộc phải giải quyết bài toán môi trường vật lý trước khi máy chủ có thể bật nguồn:

- **Tủ Rack & Quản lý cáp:** Rack 42U/48U, thanh phân phối nguồn PDU (thường gắn redundant 2 nguồn A-B), patch panel nối mạng đồng/quang.
- **Hệ thống nguồn & Làm mát:** UPS (bộ lưu điện) chuẩn N+1, máy phát điện dự phòng, hệ thống điều hòa chính xác (CRAC/CRAH) duy trì nhiệt độ và độ ẩm tiêu chuẩn.
- **Máy chủ vật lý (Compute Bare-metal):** Các dòng server dạng Rack-mount hoặc Blade (Dell PowerEdge, HPE ProLiant, Cisco UCS...) trang bị CPU đa nhân, RAM ECC lớn và card mạng tốc độ cao (10GbE / 25GbE).
- **Mạng Out-of-Band (OOB Management):** Mạng mạng riêng biệt để quản trị từ xa cấp phần cứng khi OS bị sập (Dell iDRAC, HP iLO).

---
### Tầng 2: Mạng & Bảo mật biên (Enterprise Networking & Security)

Hạ tầng mạng on-premise thường chia theo kiến trúc phân tầng (Core - Aggregation/Spine - Access/Leaf) và phân chia vùng mạng qua VLAN/Subnet:

- **ISP Lines & Edge Routers:** Ít nhất 2 đường truyền Internet từ 2 nhà mạng khác nhau chạy giao thức định tuyến BGP để dự phòng.
- **Next-Generation Firewall (NGFW):** Thiết bị tường lửa cứng (Palo Alto, Fortinet FortiGate, Check Point) dựng theo cụm HA (Active-Passive hoặc Active-Active). Chịu trách nhiệm lọc gói tin, IPS/IDS, SSL Decryption, VPN Site-to-Site và Client-to-Site.
- **Vùng mạng DMZ (Demilitarized Zone):** Vùng mạng cách ly nằm giữa Internet và mạng nội bộ, chuyên chứa các tài nguyên công khai ra ngoài (Reverse Proxy, Web Server, Mail Gateway).
- **Switch Core / Distribution & ToR (Top of Rack):** Hệ thống switch chịu tải cao, chạy trunking LACP (Link Aggregation) kéo từ rack lên core switch.
- **Kiến trúc Data Center (Underlay & Overlay):**
    - Chuyển dịch từ mô hình truyền thống (Core – Distribution – Access) sang mô hình **Spine-Leaf** (Clos Topology) tối ưu traffic Đông - Tây (server-to-server).
    - Công nghệ mạng: EVPN-VXLAN, BGP cho overlay routing, kết nối liên DC (DCI - Data Center Interconnect).
- **Kết nối biên (Border / Edge):** BGP Peering với nhiều nhà mạng (multi-homed ISP), router biên, đường truyền thuê riêng (MPLS, Dark Fiber).
- **Out-of-Band (OOB) Management:** Mạng quản trị cô lập hoàn toàn (cáp riêng, switch riêng) dùng cho IPMI, iDRAC, iLO, console server nhằm cứu hộ khi mạng chính sập.

---
### Tầng 3: Lưu trữ chuyên dụng (Enterprise Storage / SAN - NAS)

Doanh nghiệp hiếm khi lưu dữ liệu quan trọng trực tiếp trên ổ cứng gắn trong của từng server ứng dụng:

- **Storage Array (SAN/NAS):** Tủ đĩa chuyên dụng (Dell PowerStore, NetApp, HPE Primera, Pure Storage) gồm toàn bộ ổ SSD/NVMe.
- **Storage Network:** Kết nối giữa Server Compute và Storage qua mạng quang chuyên dụng **Fibre Channel (FC)** qua SAN Switch, hoặc mạng Ethernet tốc độ cao thông qua giao thức **iSCSI / NFS / NVMe-oF**.
- **Phân loại giao thức & kiến trúc:**
    - **Block Storage (SAN):** Dành cho DB và ảo hóa, giao thức Fibre Channel (FC 16/32/64Gbps) hoặc iSCSI qua dedicated switch/HBA.
    - **File Storage (NAS):** Dành cho chia sẻ file, NFS/SMB.
    - **Software-Defined Storage (SDS):** Phân tán và mở rộng ngang (Ceph, VMware vSAN, Nutanix).
    - **Object Storage:** Tương thích S3 API cho backup/archive (MinIO, Dell ECS).
- **Tiering & Data Protection:** NVMe/All-Flash (hot tier), SAS/HDD (cold tier), RAID hardware, snapshot cấp độ mảng đĩa, đồng bộ dữ liệu giữa 2 site (Active-Active Metro Cluster hoặc Active-Passive Replication).

---
### Tầng 4: Ảo hóa & Hạ tầng phần mềm (Virtualization & Cloud Foundation)

Để tận dụng tối đa tài nguyên và dễ sao lưu, các server vật lý hiếm khi cài trực tiếp 1 OS duy nhất:

- **Hypervisor / Nền tảng ảo hóa:** VMware vSphere (ESXi + vCenter), Proxmox VE, KVM hoặc Nutanix AHV. Tầng này cung cấp các tính năng sống còn:
    - _High Availability (HA):_ Server vật lý chết, VM tự động bật lại trên server khác.
    - _Live Migration (vMotion):_ Di chuyển máy ảo đang chạy giữa các host mà không gián đoạn dịch vụ.
    - DRS (cân bằng tải tài nguyên)
- **Container Platform (Private CaaS):** Cụm Kubernetes tự dựng (RKE2, OpenShift, Talos) chạy trên nền các máy ảo hoặc bare-metal.

---
### Tầng 5: Dịch vụ hạ tầng nội bộ cốt lõi (Core Infrastructure Services)

Tầng "xương sống" để tất cả các server, dịch vụ và nhân viên có thể vận hành và chứng thực:

- **Directory Services & Identity (IdP):** Microsoft Active Directory (AD DS), FreeIPA, hoặc OpenLDAP để quản lý user, máy tính, phân quyền tập trung và chính sách (GPO).
- **Internal DNS & DHCP:** Bắt buộc phải có DNS nội bộ để phân giải domain nội bộ (`.corp`, `.internal`), thường tích hợp cùng AD hoặc triển khai Infoblox / BIND9.
- **NTP Server:** Đồng bộ thời gian cực kỳ chính xác cho toàn bộ hệ thống; lệch thời gian sẽ làm gãy cơ chế chứng thực Kerberos, logs và replication database.
- **Certificate Authority (Internal CA):** Cấp phát chứng chỉ SSL/TLS nội bộ cho các kết nối mã hóa giữa các microservice, reverse proxy và intranet. - Microsoft CA hoặc HashiCorp Vault phát hành chứng chỉ SSL/TLS nội bộ.
- **Secrets & Config Management:** HashiCorp Vault, CyberArk, Ansible/Puppet/Chef quản lý cấu hình.

---
### Tầng 6: Cân bằng tải, Ứng dụng & Dữ liệu (Application & Data Tier)

Đây chính là nhóm thành phần bạn đã kể tên, được tổ chức theo mô hình n-tier:

- **Tầng Cân bằng tải (Load Balancer / Reverse Proxy):**
    - Cụm HAProxy / Nginx / F5 BIG-IP đứng ở DMZ, nhận traffic từ VIP (qua Keepalived/VRRP) để bóc tách SSL (SSL Termination) và phân phối request.
    - Web Application Firewall (WAF) để lọc tấn công web (SQLi, XSS, DDoS L7).
- **Tầng Ứng dụng (Web & App Tier):** Các cụm Web Server (Nginx, Apache) và App Runtime (Node.js, Java Spring, .NET, Python) chạy theo dạng Stateless trong VM hoặc Pod K8s.
- **Tầng Cache & Message Queue:** Redis/Memcached cụm để giảm tải DB; RabbitMQ / Apache Kafka làm trung gian xử lý bất đồng bộ giữa các service.
- **Tầng Dữ liệu (Database Tier):**
    - Cụm CSDL RDBMS (PostgreSQL Patroni cluster, MySQL InnoDB Cluster, Oracle RAC, MS SQL Always On).
    - NoSQL / Object Storage (MongoDB, MinIO tương thích S3 chạy on-prem).

---
### Tầng 7: Vận hành, Quản trị, Sao lưu & Giám sát (Operations, Observability & DR)

Nếu thiếu tầng này, hệ thống sẽ rơi vào trạng thái "vận hành mù" và không thể phục hồi khi thảm họa:

- **Monitoring & Metrics:** Zabbix, Prometheus + Grafana theo dõi sức khỏe phần cứng, OS, network và app metrics.
- **Centralized Logging & SIEM:** ELK Stack (Elasticsearch, Logstash, Kibana), Graylog hoặc Splunk để gom log tập trung phục vụ audit và phát hiện tấn công.
- **Backup & Disaster Recovery (BDR):** Veeam Backup & Replication hoặc Commvault. Chạy backup định kỳ sang tủ đĩa thứ cấp, đẩy ra tape (băng từ) hoặc đồng bộ sang một Data Center dự phòng thứ 2 (DR Site).
- **Configuration Management & Bastion:** Ansible / Terraform để chuẩn hóa cấu hình; máy chủ nhảy (Bastion Host / PAM như CyberArk, Teleport) kiểm soát chặt chẽ quyền SSH/RDP của kỹ sư vận hành.

---
## 3 Trục ngang xuyên suốt (Cross-Cutting Pillars)

Ba thành phần này không nằm riêng ở một tầng mà phải cắm rễ vào **tất cả 7 tầng** từ Layer 1 đến Layer 7:

| **Trục**                                       | **Phạm vi triển khai**                                                                                                                                                                                                                           |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Bảo mật (Security)**                         | Kiểm soát vật lý (L1) $\rightarrow$ Micro-segmentation, Firewall L4/L6, IDS/IPS, WAF, VPN (L2) $\rightarrow$ Mã hóa dữ liệu at-rest (L3) $\rightarrow$ Hardening OS (L4) $\rightarrow$ RBAC, IAM, Zero Trust (L5-L6).                            |
| **Giám sát & Vận hành (Observability & Ops)**  | Cảm biến nhiệt, PDU/UPS qua SNMP (L1) $\rightarrow$ Network telemetry, Flow logs (L2) $\rightarrow$ Storage IOPS/Latency (L3) $\rightarrow$ Metrics (Prometheus/Zabbix) (L4) $\rightarrow$ Log tập trung (ELK/Graylog), Tracing (L5-L6).         |
| **Sao lưu & Khôi phục thảm họa (Backup & DR)** | Giải pháp sao lưu chuyên dụng (Veeam, Commvault) tuân theo quy tắc 3-2-1; kế hoạch RPO (Recovery Point Objective) và RTO (Recovery Time Objective); kiểm thử định kỳ kịch bản chuyển đổi dự phòng (Failover) sang Data Center thứ hai (DR Site). |

---
# Proxy

**Proxy** (máy chủ proxy, proxy server) là một trung gian thay mặt cho một máy khách (client) khi client truy cập tài nguyên trên Internet hoặc mạng khác. Thay vì máy khách kết nối trực tiếp tới máy chủ đích, máy khách gửi yêu cầu tới proxy — proxy nhận yêu cầu, xử lý/điều chỉnh (nếu cần) rồi gửi tiếp tới máy chủ đích, sau đó trả phản hồi về cho client.

**Workflow:**
1. Client → gửi yêu cầu (request) → **Proxy**
2. Proxy → forward request → **Server đích**
3. Server đích → trả response → **Proxy**
4. Proxy → trả response → **Client**

Proxy có thể thay đổi header, cache kết quả, mã hóa/giải mã, lọc nội dung, hoặc ẩn danh tính thật của client.

**Các loại proxy phổ biến:**

**Theo vị trí vai trò:**
- **Forward proxy (proxy phía client)**: proxy mà client cấu hình dùng. Dùng để ẩn địa chỉ IP client, vượt tường lửa, kiểm soát truy cập (corporate proxy).
- **Reverse proxy (proxy phía server)**: đặt trước một hay nhiều server để nhận traffic từ client và chuyển tới backend server phù hợp. Dùng để cân bằng tải (load balancing), SSL termination, caching, bảo mật.

**Theo giao thức:**
- **HTTP proxy**: chỉ dành cho HTTP/HTTPS (có thể hỗ trợ CONNECT cho HTTPS).
- **SOCKS proxy (SOCKS4/5)**: hoạt động ở lớp TCP (thấp hơn HTTP), hỗ trợ mọi loại traffic TCP/UDP (ví dụ: SSH, torrent).
- **Transparent proxy**: client không cần cấu hình, proxy “thấy” và xử lý traffic; thường dùng để cache/lọc trong mạng nội bộ.
- **Anonymous / High-anonymity (elite) proxy**: che giấu IP client ở các mức độ khác nhau. Anonymous vẫn có thể gửi vài header cho biết là proxy; elite không tiết lộ đó là proxy.

**Công dụng chính của proxy:**
- **Ẩn danh / bảo mật riêng tư**: che IP thật của client trước server đích.
- **Cache nội dung**: lưu trữ trang/tập tin thường truy cập để giảm độ trễ và băng thông.
- **Cân bằng tải (load balancer)**: phân phối request tới nhiều backend.
- **SSL/TLS termination**: reverse proxy nhận kết nối HTTPS, giải mã rồi gửi HTTP tới backend.
- **Lọc nội dung / firewall**: chặn trang web, kiểm soát truy cập theo chính sách (công ty, trường học).
- **Chuyển hướng, rewrite URL**: chỉnh sửa request/response.
- **Ghi log / auditing**: tập trung log truy cập.
- **Bypass geo-blocking / tường lửa**: client dùng proxy ở vùng khác để truy cập nội dung bị chặn.

**Header phổ biến và bảo mật:**
- **X-Forwarded-For**: header cho biết IP gốc của client khi request đi qua proxy. Reverse proxy thường thêm header này.
- **X-Forwarded-Proto, X-Forwarded-Host**: thông tin scheme/host gốc.
- **Vấn đề bảo mật**: proxy có thể nhìn thấy toàn bộ request (nội dung, cookies) nếu không end-to-end mã hóa; nên tin tưởng proxy là yếu tố quan trọng. Với HTTPS qua forward proxy dùng CONNECT, proxy vẫn chỉ thấy domain và port (SNI), nhưng không đọc nội dung (trừ khi proxy thực hiện TLS interception).

**Hạn chế và rủi ro:**
- **Không tuyệt đối ẩn danh**: nhiều proxy vẫn tiết lộ thông tin qua header hoặc fingerprinting.
- **Độ tin cậy & bảo mật**: nếu proxy của bên thứ ba, họ có thể đọc và ghi log toàn bộ traffic (cookies, token) — rủi ro lộ thông tin.
- **Hiệu năng**: proxy thêm một bước trung gian, có thể gây độ trễ; tuy nhiên cache/cân bằng tải thường bù lại được.
- **Pháp lý / chính sách**: dùng proxy để né luật/chính sách có thể vi phạm điều khoản dịch vụ hoặc pháp luật tùy vùng.

**Use cases cụ thể:**
- Công ty: quản lý truy cập internet nhân viên, lọc nội dung, log.
- Hệ thống web: dùng reverse proxy (Nginx/HAProxy) để load-balance, TLS termination, cache tĩnh.
- Người dùng cá nhân: dùng proxy/SOCKS để truy cập nội dung bị chặn hoặc tăng tính riêng tư cho trình duyệt.
- CDN: bản chất là mạng reverse proxy phân tán tập trung vào cache gần người dùng.

**Mẹo/Best practices:**
- Dùng **HTTPS end-to-end** nếu bạn không muốn proxy đọc nội dung (trừ khi cần TLS interception vì lý do bảo mật trong doanh nghiệp).
- Nếu dùng reverse proxy trước backend, đảm bảo backend xử lý header `X-Forwarded-For` đúng cách.
- Giới hạn truy cập tới proxy, bật authentication khi proxy dùng công cộng.
- Giám sát log và cập nhật thường xuyên (proxy cũng có lỗ hổng bảo mật).

---
# Load Balancer

**Load balancing algorithms:**

| Algorithm    | How it works                                                                           | Suitable use                                           |
| ------------ | -------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `roundrobin` | Distributes requests/connections in rotation, accounting for configured server weights | General-purpose web services                           |
| `leastconn`  | Prefers the server with the fewest active connections                                  | Long-lived connections or varying connection durations |
| `source`     | Uses a hash of the client's source IP to select a server                               | Keep session                                           |
| `static-rr`  | Uses a static weighted round-robin scheme                                              | Stable server pools                                    |
| `random`     | Selects a server randomly, subject to the algorithm's weighting and selection behavior | Certain large or changing server pools                 |
| `first`      | Prefers earlier configured servers until their capacity limits are reached             | Consolidating load onto fewer servers                  |

---
# NFS Server

NFS (Network File System) là một giao thức cho phép máy tính truy cập và sử dụng các file, thư mục nằm trên máy tính khác thông qua mạng. NFS thường được sử dụng trong hệ thống Linux/Unix để chia sẻ dữ liệu giữa nhiều server.

NFS Server: là file storage server 

Ví dụ: Bạn có 2 Web Server chạy Nginx. Thay vì lưu các file website riêng biệt trên từng máy, bạn có thể lưu toàn bộ dữ liệu trên một máy chủ NFS để cả hai Web Server cùng truy cập.

NFS hoạt động theo mô hình client-server, gồm hai thành phần chính:
- NFS Server: Máy chủ chia sẻ dữ liệu qua mạng. Nó quản lý các thư mục được phép chia sẻ và quyền truy cập của client.
- NFS Client: Máy tính kết nối đến NFS Server và mount thư mục được chia sẻ vào hệ thống file của mình để đọc, ghi file theo quyền được cấp. Ví dụ: web server nginx.

Phần mềm triển khai NFS Server: Các lựa chọn tiêu biểu trong môi trường Linux/Unix:

|Phần mềm / giải pháp|Nền tảng|Đặc điểm|
|---|---|---|
|Linux NFS Server (`nfs-kernel-server`)|Ubuntu, Debian|NFS Server tích hợp với Linux kernel; lựa chọn tiêu chuẩn trên Ubuntu|
|NFS-Ganesha|Linux, nhiều nền tảng lưu trữ|NFS Server chạy ở user space, hỗ trợ các backend lưu trữ khác nhau|
|FreeBSD NFS Server|FreeBSD|NFS Server tích hợp trong hệ điều hành|
|Solaris NFS Server|Oracle Solaris|NFS tích hợp, có thể kết hợp với ZFS và các tính năng storage của Solaris|
|OpenIndiana / illumos NFS|Hệ điều hành họ illumos|NFS tích hợp trong hệ thống, phục vụ chia sẻ file qua mạng

Nền tảng lưu trữ có hỗ trợ NFS khác:
- TrueNAS
- OpenMediaVault
- Ceph
- GlusterFS
- NetApp ONTAP
- Cloud: amazone EFS, Azure file, ...

**Các giải pháp Shared Storage**:

| Giải pháp       | Giao thức / Cơ chế               | Đặc điểm                                                  |
| --------------- | -------------------------------- | --------------------------------------------------------- |
| **NFS**         | File-level (NFS)                 | Đơn giản, dễ triển khai, phù hợp Linux-to-Linux           |
| **Samba (SMB)** | File-level (SMB/CIFS)            | Phù hợp khi cần chia sẻ giữa Linux và Windows             |
| **iSCSI**       | Block-level                      | Cung cấp block device qua mạng, giống như ổ đĩa vật lý    |
| **Ceph**        | Distributed Storage              | Distributed storage, hỗ trợ block, file và object storage |
| **GlusterFS**   | Distributed File System          | Kết hợp nhiều server thành hệ thống lưu trữ phân tán      |
| **DRBD**        | Block-level Replication          | Replicate dữ liệu giữa các server, thường dùng cho HA     |
| **Lustre**      | Parallel Distributed File System | Hiệu năng cao, thường dùng trong HPC                      |

---
## Hướng dẫn triển khai NFS Server

**Mô hình**: 1 NFS Server + 2 Linux Servers (server)

**Topology**:
- NFS Server: `192.168.10.10`, shared directory `/srv/nfs/shared`
- Client 01: `192.168.10.11`, `/mnt/shared`
- Client 02: `192.168.10.12`, `/mnt/shared`

Protocol + Port: TCP, 2049

**Mục tiêu**: Client 01 tạo file trong `/mnt/shared` → Client 02 có thể nhìn thấy và truy cập file đó, và ngược lại.

**Nguyên lý hoạt động:**
- NFS Server lưu trữ dữ liệu thực tế trên ổ đĩa của nó.
- NFS Server export một thư mục để các Client có thể truy cập qua mạng.
- Hai Client mount thư mục đó vào filesystem của chính mình.
- Khi Client đọc hoặc ghi dữ liệu trong mount point, thao tác sẽ được thực hiện trên dữ liệu nằm tại NFS Server.

**Bước 1:** Tạo thư mục Shared Storage trên NFS Server

```shell
sudo mkdir -p /srv/nfs/shared
sudo chown nobody:nogroup /srv/nfs/shared
sudo chmod 2775 /srv/nfs/shared
```

Giải thích:

| Thành phần       | Ý nghĩa                                                              |
| ---------------- | -------------------------------------------------------------------- |
| `nobody:nogroup` | User và group mặc định không đặc quyền                               |
| `chmod 2775`     | Owner và group có quyền đọc, ghi, thực thi (so sánh theo UID và GID) |
| `2` đầu tiên     | Setgid bit                                                           |

**Tại sao sử dụng Setgid bit?** Setgid trên directory giúp các file và thư mục mới được tạo bên trong kế thừa group của thư mục cha.

**Bước 2:** Cấu hình NFS Export trên NFS Server

- Mở file `/etc/exports` và thêm nội dung:

```shell
/srv/nfs/shared 192.168.10.11(rw,sync,no_subtree_check,root_squash) 192.168.10.12(rw,sync,no_subtree_check,root_squash)
```

| Option             | Ý nghĩa                                                                             |
| ------------------ | ----------------------------------------------------------------------------------- |
| `rw`               | Cho phép Client đọc và ghi                                                          |
| `sync`             | Xác nhận ghi sau khi dữ liệu được ghi xuống storage                                 |
| `no_subtree_check` | Không kiểm tra subtree khi truy cập                                                 |
| `root_squash`      | Ngăn user `root` trên NFS Client có quyền root khi truy cập dữ liệu trên NFS Server |

`root_squash` thực hiện ánh xạ UID/GID của root từ Client thành một user không đặc quyền trên NFS Server. 

**Mặc định trên Linux NFS Server:** `root_squash` ánh xạ UID/GID 0 từ NFS Client thành anonymous UID/GID, thường là `65534` --> Các thao tác đọc/ghi vẫn phải tuân theo file/folder permission (ví dụ: `chmod 2775`) của thư mục Shared Storage sau khi ánh xạ. 

**Lưu ý: Không phải ánh xạ root của NFS Client thành ownership của thư mục shared storage.** VÍ dụ chính xác và dễ hiểu:

| UID/GID từ NFS Client | UID/GID sau khi mapping trên thư mục Shared Storage của NFS Server |
| --------------------- | ------------------------------------------------------------------ |
| UID 0 (root)          | Anonymous UID (mặc định 65534)                                     |
| GID 0 (root group)    | Anonymous GID (mặc định 65534)                                     |
| UID 1000              | UID 1000                                                           |
| GID 1000              | GID 1000                                                           |

**Bước 3:** Apply cấu hình Export trên NFS Server

```shell
sudo exportfs -ra
sudo exportfs -v  # Kiểm tra danh sách thư mục đã export
```

**Bước 4:** Khởi động và kiểm tra NFS Service trên NFS Server

```shell
sudo systemctl enable --now nfs-server
sudo ss -tlnp | grep 2049
```

**Bước 5:** Tạo thư mục Mount Point trên NFS Client

```shell
sudo mkdir -p /mnt/shared
```

**Bước 6:** Mount thư mục của NFS Client tới Shared Storage của NFS Server

- Cách 1: lệnh `mount`, tạm thời --> reboot sẽ mất cấu hình

```shell
sudo mount -t nfs \
  -o vers=4,proto=tcp \
  192.168.10.10:/srv/nfs/shared \
  /mnt/shared
```

- Cách 2: Sử dụng file `/etc/fstab`, vĩnh viễn

```shell title:/etc/fstab
192.168.10.10:/srv/nfs/shared /mnt/shared nfs defaults,_netdev,nofail,vers=4 0 0
```

Các loại filesystem: `ext4`, `xfs`, `nfs`, `swap`

| Option                        | Ý nghĩa                                                                                                                                                                                                                     |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `defaults`                    | Sử dụng các mount option mặc định                                                                                                                                                                                           |
| `_netdev`                     | Đánh dấu đây là filesystem phụ thuộc mạng (NFS, iSCSI, etc.) --> đợi có mạng mới mounting                                                                                                                                   |
| `hard`                        | Tiếp tục retry RPC khi NFS Server không phản hồi (chỉ hoạt động kể từ lúc mount đã được thiết lập)                                                                                                                          |
| `soft`                        | RPC bỏ cuộc sau `timeo` × `retrans` và trả I/O error                                                                                                                                                                        |
| `timeo`, `retrans`            | nhịp retry RPC của mount đã tồn tại. Mặc định:`timeo=600`, `retrans=2`                                                                                                                                                      |
| `nofail`                      | Không làm quá trình boot của máy ảo Linux thất bại nếu NFS Server không khả dụng (rất nên có). Vì mount thất bại có thể ảnh hưởng/chặn quá trình boot của máy ảo                                                            |
| `noatime`                     | Không cập nhật access time khi đọc file --> improve performance                                                                                                                                                             |
| `noauto`                      | Không tự động mount filesystem trong quá trình boot. Yêu cầu phải mount thủ công và phải chỉ định rõ ràng thư mục được mount (`mount -a` không có tác dụng vì nó không chỉ định rõ ràng, `mount /mnt/shared` thì mới đúng). |
| `retry`                       | `mount.nfs` thử lại **mount** bao lâu trước khi bỏ cuộc (timeout). Mặc định: 2 phút (foreground), 10000 phút (background)                                                                                                   |
| `fg`, `bg`                    | foreground hay background. Mặc định `fg`                                                                                                                                                                                    |
| `x-systemd.automount`         | Thay vì mount NFS ngay trong quá trình boot, systemd sẽ tạo một automount unit. Khi có process truy cập vào (ví dụ: `ls /mnt/shared`) thì systemd mới kích hoạt việc mount NFS.                                             |
| `x-systemd.mount-timeout=30s` | Giới hạn thời gian chờ mount của systemd                                                                                                                                                                                    |
| `0 0`                         | Lần lượt là **Dump flag** (`0` (don’t dump) or `1` (dump)) và **fsck pass order** (`0` (skip), `1` (root), `2` (others))                                                                                                    |
| `vers=4`                      | Sử dụng NFSv4                                                                                                                                                                                                               |

```ad-warning
`x-systemd.mount-timeout=` phải **lớn hơn** `retry=`
```

```ad-note
Khi dùng `x-systemd.automount` nó sẽ tạo ra **hai** unit cho cùng một thư mục, dùng lệnh `findmnt /mnt/shared` để kiểm tra:
- `Source = systemd-1`, `FSTYPE = autofs`: khởi động khi boot, không thực hiện mount, chỉ quan sát thư mục cần mount và tạo trigger khi thư mục được truy cập (ví dụ: `cd`, `ls`, open file,...)
- `Source = 192.168.20.21:/srv/nfs/uploads`, `FSTYPE = nfs4`: khởi động khi có trigger, là thứ thực sự mount tới thư mục khác.
```

**RPC – Remote Procedure Call** là cơ chế cho phép một chương trình gọi thực thi một hàm hoặc yêu cầu một dịch vụ trên máy tính khác thông qua mạng. Ví dụ trong NFS:
- NFS client muốn đọc một file trên NFS server.
- Client gửi yêu cầu đọc file qua mạng.
- NFS server xử lý yêu cầu và trả dữ liệu về client.

Reload:

```shell
sudo systemctl daemon-reload
sudo mount -a # thực hiện mount tất cả trong /etc/fstab (vì cấu hình trên khi boot máy ảo mới áp dụng mount, còn muốn áp dụng mount ngay khi truy cập vào shared storage --> thêm `x-systemd.automount` và cho an toàn thì thêm `noauto` để tránh ghi đè lẫn nhau)
```

**Bước 7:** Kiểm tra Mount thành công trên NFS Client

```shell
df -hT
# hoặc
findmnt /mnt/shared
# hoặc
mount | grep /mnt/shared
```

**Bước 8 (optional but should try)**: Cấu hình quyền truy cập shared storage

- **Vấn đề UID và GID:**

Nếu Client 01 có user:

```shell
vagrant
uid=1000
gid=1000
```

Và Client 02 cũng có user:

```shell
vagrant
uid=1000
gid=1000
```

```ad-note
Trong trường hợp này, cả hai Client có cùng UID/GID nên việc ánh xạ quyền sở hữu file sẽ dễ quản lý hơn.

NFS sử dụng UID/GID dạng số để xác định quyền sở hữu file trong mô hình xác thực Unix thông thường.

**Lưu ý:** Hai user có **cùng username** nhưng **UID khác nhau** không được xem là cùng một user trong cơ chế phân quyền này.
```

- **Đề xuất**: tạo một group chung tên `nfs-shared` với GID cố định là `2000`.

Thực hiện trên cả ba máy: `nfs01`, `client01`, `client02`:

```shell
sudo groupadd --gid 2000 nfs-shared
```

Trên mỗi Client, thêm user cần truy cập Shared Storage vào group mới tạo:

```shell
sudo usermod -aG nfs-shared vagrant
```

Kiểm tra:

```shell
id vagrant
```

Cấu hình phân quyền trên directory Shared Point:

```shell
sudo chown root:nfs-shared /srv/nfs/shared
sudo chmod 2770 /srv/nfs/shared
```

Lệnh kiểm tra tạo file trên NFS Client:

```shell
sudo -u vagrant echo "Hello from Client 01" > /mnt/shared/client01.txt
```

---
# NTP Server

NTP (Network Time Protocol) là giao thức đồng bộ thời gian giữa các máy tính thông qua mạng với độ chính xác từ vài mili-giây (qua Internet) đến micro-giây (trong mạng LAN). NTP Server là máy chủ cung cấp nguồn thời gian để các máy khác đồng bộ đồng hồ hệ thống. NTP thường sử dụng UDP port 123, hoạt động ở Layer 7 (Application)

**Tại sao đồng bộ thời gian lại quan trọng trong hệ thống?**
- **Bảo mật & Xác thực:** Các cơ chế như Kerberos, TLS/SSL certificates, OAuth/JWT tokens đều có giới hạn thời gian hiệu lực (_time drift tolerance_, thường không quá 5 phút).
- **Distributed Systems & Database:** Các cơ sở dữ liệu phân tán (Cassandra, CockroachDB, etcd, MongoDB replica sets) phụ thuộc vào timestamp để giải quyết xung đột ghi (_Last-Write-Wins_) và duy trì đồng thuận.
- **Logging & Monitoring:** Khi truy vết sự cố qua distributed tracing (Elasticsearch, Loki, OpenTelemetry), lệch giờ giữa các node khiến việc tương quan nhật ký (log correlation) trở nên bất khả thi.
- **Financial & Compliance:** Các quy định pháp lý (như MiFID II, PCI-DSS) yêu cầu log giao dịch phải có độ chính xác thời gian được kiểm định.

Workflow:
1. NTP Server nội bộ đồng bộ thời gian từ các nguồn bên ngoài internet hoặc nguồn thời gian chuẩn của tổ chức.
2. Các server nội bộ gửi yêu cầu đồng bộ thời gian đến NTP Server.
3. Phần mềm NTP trên mỗi máy ước lượng độ lệch đồng hồ và điều chỉnh thời gian hệ thống.
4. Quá trình đồng bộ được thực hiện định kỳ để duy trì độ chính xác.

**Mô hình phân tầng Stratum**: là kiến trúc phân cấp hình cây được thiết kế nhằm hai mục đích chính: **định lượng độ tin cậy** của nguồn thời gian và **ngăn chặn vòng lặp đồng bộ (timing loops)** trên quy mô toàn cầu. Hệ thống Stratum chia thành các cấp độ từ **0 đến 16**, trong đó số Stratum càng nhỏ thì khoảng cách logic đến nguồn chuẩn thời gian càng gần. Stratum 16 biểu thị thiết bị mất đồng bộ/không khả dụng):
- **Stratum 0:** Các thiết bị vật lý cung cấp thời gian tham chiếu gốc, không kết nối mạng trực tiếp (ví dụ: Đồng hồ nguyên tử, đồng hồ Rubidium, hoặc vệ tinh GPS). 
- **Stratum 1:** Các máy chủ (Server) kết nối trực tiếp với nguồn Stratum 0. Sai số giữa hệ thống stratum 1 và stratum 0 là **dưới 1 micro-giây**. Đóng vai trò là "gốc" của toàn bộ mạng lưới phân phối thời gian trên Internet. Hầu hết các Stratum 1 công cộng giới hạn quyền truy cập hoặc yêu cầu đăng ký trước để tránh bị quá tải.
- **Stratum 2:** Các server nhận thời gian từ một hoặc nhiều máy chủ Stratum 1 thông qua giao thức NTP qua mạng IP (UDP 123). Đây là tầng phổ biến nhất cung cấp dịch vụ thời gian công cộng (ví dụ: các node trong `pool.ntp.org`, Google Public NTP `time.google.com`, Cloudflare `time.cloudflare.com`).
- **Stratum 3:** Các máy chủ NTP cục bộ của doanh nghiệp, data center hoặc cụm mạng nội bộ (Campus LAN). Chúng đồng bộ giờ từ Stratum 2 ngoài Internet, sau đó phục vụ nội bộ để: Tiết kiệm băng thông ra Internet, đảm bảo tính nhất quán giữa hàng ngàn máy chủ bên trong.
- **Stratum 4 đến 15:** Các máy tính trạm, database node, Kubernetes cluster, hoặc thiết bị mạng (Router/Switch) đồng bộ từ Stratum 3.
- **Stratum 16:** Trạng thái đặc biệt báo hiệu máy chủ **chưa được đồng bộ hóa** với bất kỳ nguồn nào (do mới khởi động, mất kết nối nguồn thời gian, hoặc lỗi cấu hình). Các client sẽ tự động bỏ qua các máy chủ ở mức Stratum 16

![[Pasted image 20261012214512.png]]

NTP Server có những loại nào?

|Phần mềm|Vai trò|Đặc điểm|
|---|---|---|
|Chrony|NTP Server và Client|Hiện đại, linh hoạt, phù hợp với Linux Server và môi trường VM|
|systemd-timesyncd|Chủ yếu là NTP Client|Nhẹ, thường phù hợp để đồng bộ thời gian trên các máy Ubuntu thông thường|
|NTP classic (`ntpd`)|NTP Server và Client|Triển khai truyền thống; hiện vẫn tồn tại nhưng thường không phải lựa chọn đầu tiên cho lab mới|

| Phần mềm             | NTP Server                         | NTP Client | Đặc điểm                                                            |
| -------------------- | ---------------------------------- | ---------- | ------------------------------------------------------------------- |
| Chrony (`chronyd`)   | Có                                 | Có         | Phù hợp với Linux Server, VM và môi trường cloud                    |
| NTP classic (`ntpd`) | Có                                 | Có         | Triển khai truyền thống                                             |
| systemd-timesyncd    | Không phải NTP Server thông thường | Có         | Chủ yếu đồng bộ thời gian cho máy Linux                             |
| OpenNTPD             | Có                                 | Có         | Triển khai NTP với mục tiêu đơn giản và chú trọng bảo mật           |
| NTPsec               | Có                                 | Có         | Nhánh phát triển tập trung vào bảo mật từ nền tảng NTP truyền thống |

Kiến trúc mô hình NTP cho Production

- **Tầng 1 (Upstream / Time Sources):**
    - Sử dụng ít nhất **3 đến 4 nguồn thời gian upstream** độc lập (Ví dụ: kết hợp giữa các server từ NTP Pool Project như `vn.pool.ntp.org` và các nguồn chuẩn quốc gia/quốc tế như NIST, Cloudflare, hoặc Google NTP).
    - Nếu là hệ thống yêu cầu độ chính xác cực cao (tài chính, viễn thông, sản xuất): Nên đầu tư thiết bị phần cứng chuyên dụng dạng **Stratum-1 GPS/GNSS Time Server** (ví dụ từ Arbiter, Teltonika, TimeTools) gắn anten ngoài trời.
- **Tầng 2 (Internal NTP Cluster):**
    - Triển khai tối thiểu **2 đến 4 máy chủ NTP nội bộ** để chạy song song (chạy trên máy vật lý hoặc VM được cấu hình tối ưu) nhằm chia tải và dự phòng.
    - Tránh dùng chung một server duy nhất (_"two is one and one is none"_ - có 2 mới là an toàn)
- **Tầng 3 (Clients / Production Servers):**
    - Các máy chủ ứng dụng (App, DB, Microservices) trong nội bộ sẽ đồng bộ thời gian trực tiếp từ cụm NTP nội bộ này (thay vì gọi trực tiếp ra internet).

---
# Internal PKI

## Phân loại theo kiến trúc CA

**Mô hình 1: Single-tier PKI — One CA Layer**
- Root CA trực tiếp phát hành chứng chỉ cho server, client và các dịch vụ nội bộ.
- Đơn giản, dễ triển khai và quản lý
- Phù hợp với lab, môi trường test.
- Root CA phải hoạt động thường xuyên nếu cần cấp phát chứng chỉ liên tục.
- Private key của Root CA có nguy cơ bị lộ cao hơn nếu máy chủ CA kết nối mạng thường xuyên.
- Nếu Root CA bị xâm phạm, toàn bộ hệ thống chứng chỉ phụ thuộc vào nó có thể bị ảnh hưởng.
![[Pasted image 20261027215945.png]]

**Mô hình 2: Two-tier PKI — Root CA và Intermediate CA**
- Offline Root CA ký và phát hành chứng chỉ cho Intermediate CA 
- Intermediate CA ký và phát hành chứng chỉ cho các server, client và các dịch vụ nội bộ.
- Root CA: là gốc tin cậy của hệ thống, thường offline để giảm nguy cơ lộ private key của root CA.
- Intermediate CA: Thường hoạt động online để phục vụ nhu cầu cấp phát và gia hạn chứng chỉ.
- Nếu Intermediate CA bị xâm phạm, bạn có thể thu hồi chứng chỉ của nó và thay thế CA này mà không nhất thiết phải tạo lại Root CA
- Mô hình này giúp bảo vệ Root CA và phân tách nhiệm vụ quản trị
- Đây cũng là mô hình được khuyến nghị trong nhiều hướng dẫn thiết kế PKI và phù hợp với nhiều hệ thống doanh nghiệp.

![[Pasted image 20261027220046.png]]

**Mô hình 3: Three-tier PKI — Ba tầng CA**
- Mô hình này bổ sung một tầng CA trung gian nhằm phân tách chính sách hoặc phạm vi cấp phát chứng chỉ.
- **Root CA:** Gốc tin cậy, được bảo vệ nghiêm ngặt.
- **Policy/Intermediate CA:** Phân tách phạm vi hoặc chính sách cấp chứng chỉ.
- **Issuing CA:** Trực tiếp cấp chứng chỉ cho các đối tượng cuối.
- **Ưu điểm**:
	- Phân tách trách nhiệm và phạm vi cấp phát tốt hơn.
	- Có thể giới hạn ảnh hưởng khi một CA cấp thấp bị xâm phạm.
	- Phù hợp với tổ chức lớn có nhiều nhóm quản trị hoặc nhiều yêu cầu bảo mật.
- **Nhược điểm**:
	- Phức tạp hơn khi vận hành và xử lý sự cố.
	- Cần quản lý nhiều chứng chỉ CA và chuỗi chứng chỉ.
	- Không nhất thiết mang lại lợi ích tương xứng cho hệ thống nhỏ.
![[Pasted image 20261027220715.png]]

---
## Phân loại theo nền tảng triển khai

| Phương pháp                         | Công nghệ tiêu biểu                          | Đặc điểm                                                   | Phù hợp với                           |
| ----------------------------------- | -------------------------------------------- | ---------------------------------------------------------- | ------------------------------------- |
| 1. Tự xây dựng CA                   | OpenSSL                                      | Tự quản lý khóa, CSR, chứng chỉ và cấu hình CA             | Học PKI, lab Linux                    |
| 2. PKI tích hợp Active Directory    | Microsoft AD CS                              | Tích hợp với Windows Server và Active Directory            | Doanh nghiệp sử dụng Windows domain   |
| 3. PKI bằng phần mềm chuyên dụng    | HashiCorp Vault PKI                          | Cấp phát qua API, quản lý chính sách và vòng đời chứng chỉ | Hệ thống DevOps, cloud, microservices |
| 4. PKI với CA có API và tự động hóa | Smallstep `step-ca`                          | Hỗ trợ cấp phát và gia hạn chứng chỉ tự động               | Linux, máy chủ nội bộ, workload       |
| 5. PKI thông qua nền tảng hạ tầng   | Kubernetes `cert-manager` kết hợp CA phù hợp | Tự động quản lý chứng chỉ cho workload Kubernetes          | Kubernetes, microservices             |

---
## Phân loại theo phương thức cấp phát chứng chỉ

1. **Cấp phát thủ công**

```
Server tạo private key
        |
        v
Server tạo CSR
        |
        v
Quản trị viên gửi CSR đến CA
        |
        v
CA ký và trả certificate
        |
        v
Quản trị viên cài certificate và Server
```

2. **Cấp phát bán tự động**

- Máy chủ tự tạo CSR và gửi đến CA, nhưng quản trị viên vẫn phê duyệt yêu cầu hoặc thực hiện một số bước triển khai thủ công.
- Phù hợp với môi trường có yêu cầu kiểm soát chặt chẽ việc cấp chứng chỉ.

3. **Cấp phát và gia hạn tự động**: Cách này đặc biệt hữu ích với microservices, máy chủ có vòng đời ngắn và các hệ thống triển khai liên tục.