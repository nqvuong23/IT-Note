# Subnetting

VLSM

---
# Switching

- VLANs, access vs trunk ports, 802.1Q, native VLAN, disabling DTP
- CDP/LLDP for discovering neighbors
- STP/RSTP: root bridge election, PortFast, BPDU Guard
- EtherChannel (LACP)
- _Lab:_ 3 switches, 3 VLANs, redundant links. Watch STP block a port, then force a different root bridge.

---
# Routing

- Reading a routing table, static/default/floating static routes
- Inter-VLAN routing two ways: router-on-a-stick and a Layer 3 switch with SVIs
- OSPFv2 single-area: neighbors, DR/BDR, cost
- HSRP concept, IPv6 addressing basics
- _Lab:_ two “branch offices” connected with OSPF, each with its own VLANs.

---
# IP service

- DHCP server and **DHCP relay (`ip helper-address`)**: the classic “why aren’t users on VLAN 20 getting an IP?” ticket
- NAT/PAT to the internet
- DNS, NTP, Syslog, SNMP: how servers and devices get logged and monitored
- SSH instead of Telnet
- _Lab:_ central DHCP/DNS server in a server VLAN, serving all user VLANs through relay.

---
# Security

- Standard and extended ACLs: where to place them and why
- Port security, DHCP snooping, Dynamic ARP Inspection
- Device hardening, AAA concepts, VPN and WPA2/WPA3 concepts
- _Lab:_ the guest VLAN can reach the internet but not the server VLAN, and SSH is allowed only from a management VLAN.

---
# Dynamic Routing

## a. Sự khác nhau giữa Classful và Classless.

Sự khác nhau giữa **Classful** và **Classless** trong định tuyến IP chủ yếu liên quan đến cách phân chia địa chỉ mạng:

**Classfull**:

- Phân chia địa chỉ IP thành các lớp cố định (A, B, C, D, E).

- Không gửi kèm subnet mask trong bảng định tuyến.

- Gây lãng phí IP vì mỗi lớp có kích thước cố định.

- Kém linh hoạt, khó mở rộng mạng.

- Hỗ trợ bởi RIPv1, IGRP.

- **Classful** phù hợp với các hệ thống cũ nhưng kém hiệu quả và không linh hoạt.

**Classless:**

- Không sử dụng lớp địa chỉ cố định, sử dụng subnet mask để chia mạng.

- Gửi kèm subnet mask trong bảng định tuyến (CIDR - Classless Inter-Domain Routing).

- Giúp tiết kiệm địa chỉ IP bằng cách sử dụng VLSM.

- Linh hoạt hơn, dễ mở rộng mạng.

- Hỗ trợ bởi RIPv2, EIGRP, OSPF, BGP.

- **Classless** tối ưu hơn, được sử dụng rộng rãi trong mạng hiện đại vì tiết kiệm IP và hỗ trợ VLSM.

## no auto-summary

Trong giao thức định tuyến RIP, lệnh **no auto-summary** được sử dụng để tắt tính năng tự động tóm tắt mạng (Auto Summarization).

Mặc định, RIP sử dụng **Auto Summarization** để tự động gộp các subnet nhỏ thành mạng lớn hơn dựa trên **classful** (A, B, C). Điều này giúp giảm số lượng tuyến đường trong bảng định tuyến nhưng có thể gây lỗi trong một số trường hợp.

Ví dụ:

- Nếu có hai subnet 192.168.1.0/24 và 192.168.2.0/24 thuộc Class C, RIP mặc định sẽ tóm tắt thành 192.168.0.0/16 khi gửi thông tin định tuyến. Điều này có thể gây lỗi khi có nhiều subnet cùng được tóm tắt không chính xác.

Lệnh `no auto-summary` được dùng trong RIPv2 để **duy trì subnet mask chính xác**, giúp hỗ trợ **Classless Inter-Domain Routing (CIDR)** và **Variable Length Subnet Mask (VLSM)**.

- Khi **không sử dụng `no auto-summary`**, RIP có thể gộp các subnet nhỏ thành mạng lớn hơn, gây lỗi trong mạng lớn.
    
- Khi **dùng `no auto-summary`**, các subnet được gửi đúng như ban đầu mà không bị tóm tắt.

Có bắt buộc sử dụng câu lệnh này không?

·   Không bắt buộc nhưng rất quan trọng khi sử dụng RIPv2 trong các mạng lớn, nhất là khi có VLSM.

·   Nếu mạng không có subnetting (tức là chỉ dùng classful network), có thể không cần no auto-summary.

Nếu không dùng **no auto-summary**, RIP sẽ tóm tắt tự động như trong RIPv1, dẫn đến:

·   Giảm số lượng tuyến đường trong bảng định tuyến, giúp tiết kiệm tài nguyên.

·   Có thể gây lỗi định tuyến vì gộp nhiều subnet không liên quan vào cùng một mạng lớn.

---
# interVLAN routing

Layer 2 Switches cannot forward traffic between VLANs without the assistance of a router.
Inter-VLAN routing is a process for forwarding network traffic from one VLAN to another, using a router.

## Legacy Inter-VLAN Routing

![[Pasted image 20260317161703.png]]

## Router-on-a-stick Inter-VLAN Routing

![[Pasted image 20260317161709.png]]

## Multilayer Switch Inter-VLAN Routing

![[Pasted image 20260317161718.png]]

---
# DHCP

Cung cấp địa chỉ IP tự động cho thiết bị, cùng cấp default gateway, DNS server cho 1 client.

## Quá trình

Client gửi 1 gói tin DHCP discover broadcast tới tất cả các mạng mà client tham gia nhưng chỉ có DHCP nhận gói tin và xử lý.

![[Pasted image 20260317161758.png]]

Có 2 mô hình triển khai DHCP server:
- Router as a DHCP server.
- Router as a DHCP Relay agent.

---
# NAT

NAT (Network Address Translation) được phân loại theo **hai góc nhìn chính** trong thực tế quản trị mạng và hạ tầng hệ thống:
- **Theo cách ánh xạ địa chỉ IP & Port** (Static NAT, Dynamic NAT, PAT/Overload).
- **Theo hướng chuyển đổi gói tin trên Firewall/Router** (Source NAT, Destination NAT, Twice NAT).

**Phân loại theo cơ chế ánh xạ IP & Port:**

| **Loại NAT**                                      | **Tỷ lệ ánh xạ**            | **Cơ chế hoạt động**                                                                                                          | **Ứng dụng thực tế**                                                                                      |
| ------------------------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Static NAT** (NAT tĩnh)                         | **1 : 1** (Cố định)         | Ánh xạ vĩnh viễn 1 Private IP sang 1 Public IP duy nhất. Bảng NAT luôn tồn tại kể cả khi không có lưu lượng.                  | Publish máy chủ nội bộ (Web, Mail, VPN Server) ra Internet để người dùng bên ngoài chủ động truy cập vào. |
| **Dynamic NAT** (NAT động)                        | **1 : 1** (Tạm thời)        | Lấy động 1 Public IP rảnh từ một dải (Pool) cấp phát cho 1 Private IP khi có nhu cầu ra ngoài. Hết phiên làm việc sẽ thu hồi. | Mạng doanh nghiệp sở hữu nhiều Public IP nhưng số lượng ít hơn tổng số máy trạm nội bộ.                   |
| **PAT / NAT Overload** (Port Address Translation) | **Nhiều : 1** (Many-to-One) | Hàng nghìn Private IP dùng chung **1 Public IP duy nhất**, phân biệt nhau thông qua việc thay đổi **Source Port** (Layer 4).  | Router gia đình, văn phòng và **NAT Gateway** trên AWS/GCP cho phép toàn bộ mạng nội bộ ra Internet.      |

**Phân loại theo hướng biến đổi gói tin (Firewall & Cloud / Linux iptables)**:
Trong các hệ thống Firewall doanh nghiệp, Linux `iptables`/`nftables` hay kiến trúc Cloud VPC, người ta không gọi chung chung là Static hay Dynamic mà phân tách rạch ròi theo **trường nào trong IP Header bị sửa đổi**:

- **SNAT (Source NAT):**
    - **Thay đổi:** Địa chỉ **IP nguồn (Source IP)** (và Source Port nếu dùng Masquerade/PAT).
    - **Hướng đi:** Thường áp dụng cho lưu lượng **Outbound** (từ mạng nội bộ đi ra Internet).
    - **Ví dụ:** Các VM nằm trong Private Subnet đi qua NAT Gateway để tải gói cập nhật phần mềm; IP nguồn `10.0.2.15` được đổi thành Public IP của NAT Gateway để máy chủ bên ngoài biết đường phản hồi về.
    - _Lưu ý trên Linux:_ `MASQUERADE` là một biến thể động của SNAT, tự động lấy IP của card mạng outgoing mà không cần cấu hình cứng IP tĩnh.

- **DNAT (Destination NAT / Port Forwarding):**
    - **Thay đổi:** Địa chỉ **IP đích (Destination IP)** (và Destination Port).
    - **Hướng đi:** Áp dụng cho lưu lượng **Inbound** (từ bên ngoài đi vào mạng nội bộ).
    - **Ví dụ:** Người dùng truy cập tới Public IP `203.0.113.10:80` trên Firewall; Firewall thực hiện DNAT đổi IP đích thành `192.168.10.50:8080` của Web Server nằm trong vùng DMZ.

- **Twice NAT (Bi-directional NAT):**
    - **Thay đổi:** Sửa đồng thời **cả Source IP và Destination IP** trong cùng một gói tin.
    - **Ứng dụng:** Giải quyết bài toán **xung đột dải IP (Overlapping IP)** khi kết nối VPN Site-to-Site giữa hai công ty hoặc hai VPC vô tình dùng chung dải mạng `192.168.1.0/24`.

- **Case 1**: Tất cả các thiết bị ở local netwok chia sẻ 1 hoặc nhiều public IPv4 để truy cập internet.
- **Case 2**: Client ở ngoài internet có thể kết nối tới server nội bộ với IP public

Tại sao nhiều client chia sẻ 1 IP public để sài chung --> IPv4 đang cạn kiệt

Làm sao để phân biệt các client nội bộ nếu nó sài chung IP public --> phân biệt bằng cổng và bảng **NAT translation table**

### _Case 1_
![[Pasted image 20260317161810.png]]


### _Case 2_
![[Pasted image 20260317161816.png]]

| Loại NAT            | Chức năng                                                       | Ứng dụng                                                         |
|---------------------|----------------------------------------------------------------|------------------------------------------------------------------|
| **Static NAT**      | Ánh xạ 1 địa chỉ IP private thành 1 IP public cố định.        | Khi cần truy cập từ ngoài vào một máy nội bộ, như web server.   |
| **Dynamic NAT**     | Dùng một nhóm địa chỉ public để ánh xạ động cho các địa chỉ private. | Khi có nhiều thiết bị cần IP public nhưng không liên tục.        |
| **PAT (NAT overload)** | Nhiều địa chỉ private sử dụng 1 địa chỉ public duy nhất nhưng phân biệt bằng port. | Dùng phổ biến nhất để chia sẻ Internet.                         |


## Thiết lập server trong mạng nội bộ --> NAT forwarding -->Virtual server (web server) 

---

# Access Control List (ACL)

- ACL là 1 danh sách các câu lệnh kiểm soát việc truy cập trong hệ thống mạng.
- ACL được đặt ở các interface của router làm nhiệm vụ chặn hoặc cho phép các gói tin dựa trên thông tin của packet header (địa chỉ IP, giao thức, cổng, ...).
- 1 ACL bao gồm các dòng lệnh (statement)

---
## **Cách hoạt động của ACL**

ACL hoạt động bằng cách kiểm tra từng gói tin đi qua thiết bị theo danh sách các quy tắc đã được cấu hình. Mỗi quy tắc trong ACL bao gồm:

- **Điều kiện lọc**: Địa chỉ IP nguồn/đích, giao thức (TCP, UDP, ICMP...), số cổng.
    
- **Hành động**: Cho phép (permit) hoặc từ chối (deny).

Khi một gói tin được kiểm tra:

1. Nó sẽ được so sánh lần lượt với từng dòng trong ACL từ trên xuống.
    
2. Nếu gói tin khớp với một quy tắc, hành động của quy tắc đó sẽ được áp dụng (cho phép hoặc từ chối).
    
3. Nếu gói tin không khớp với bất kỳ quy tắc nào, nó sẽ bị từ chối theo mặc định (**Implicit Deny**).

---
## Inbound vs Outbound trong ACL

Khi áp dụng **ACL (Access Control List)** trên một cổng của router, ta có thể chọn áp dụng theo hai chiều:

- **Inbound** (hướng vào)
    
- **Outbound** (hướng ra)

### **Inbound ACL (ACL hướng vào)**

✅ **Áp dụng cho lưu lượng đến router trước khi được định tuyến**.  
✅ ACL kiểm tra gói tin ngay khi nó đi vào interface.  
✅ Nếu gói tin bị chặn, nó sẽ bị loại bỏ ngay lập tức, giúp tiết kiệm tài nguyên xử lý của router.  
✅ Phù hợp để **kiểm soát truy cập từ bên ngoài vào mạng nội bộ**.

### **Outbound ACL (ACL hướng ra)**

✅ **Áp dụng cho lưu lượng sau khi được định tuyến, trước khi nó rời khỏi router**.  
✅ Router kiểm tra gói tin sau khi đã tìm được interface đích.  
✅ Phù hợp để **kiểm soát truy cập ra ngoài mạng từ các thiết bị nội bộ**.

---
## **Phân loại ACL**

ACL được chia thành hai loại chính:

### **a. Standard ACL (ACL chuẩn)**

- Chỉ lọc dựa trên địa chỉ IP nguồn.
    
- Cấu hình đơn giản nhưng ít linh hoạt.
	
- Được đánh số từ **1 - 99** (IPv4) hoặc **1300 - 1999** (Extended Range).

### **b. Extended ACL (ACL mở rộng)**

- Kiểm soát theo nhiều tiêu chí hơn: IP nguồn, IP đích, giao thức, cổng.
    
- Được đánh số từ **100 - 199** (IPv4) hoặc **2000 - 2699** (Extended Range).

## Wildcard mask

**Wildcard mask** là một dãy số được sử dụng trong **ACL (Access Control List)** để xác định phạm vi địa chỉ IP mà một quy tắc ACL sẽ áp dụng. Nó giúp chỉ định các bit nào trong địa chỉ IP cần kiểm tra và các bit nào có thể thay đổi.

## **Cách hoạt động của Wildcard Mask**

Wildcard mask hoạt động ngược với subnet mask:

- **Bit 0 (0)** → Phải khớp chính xác.
- **Bit 1 (1)** → Có thể thay đổi.

Công thức tính **Wildcard Mask**: `Wildcard Mask = 255.255.255.255 - Subnet Mask`
**Mẹo tính nhanh:** 💡 Nếu muốn tính nhanh **Wildcard Mask** cho một subnet, chỉ cần lấy **255 - giá trị subnet mask** ở mỗi octet.

Ví dụ: Nếu subnet mask là **255.255.255.0**, thì: `Wildcard Mask = 255.255.255.255 - 255.255.255.0 = 0.0.0.255`
⮕ Điều này có nghĩa là chỉ có **3 octet đầu tiên phải khớp**, còn octet cuối có thể là bất kỳ giá trị nào (**0-255**).

Ví dụ: kiểm tra mạng **192.168.3.1** --> deny.

![[Pasted image 20260317161829.png]]
## Keyword của wildcard mask

🔹 **Từ khóa `host` thay thế cho Wildcard Mask `0.0.0.0`**
⮕ Khi bạn muốn áp dụng ACL chỉ cho một địa chỉ IP duy nhất.

🔹 **Từ khóa `any` thay thế cho `0.0.0.0 255.255.255.255`**  
⮕ Khi bạn muốn áp dụng ACL cho **tất cả các địa chỉ IP**.


# Dịch vụ Cloud

# CDN

CDN là viết tắt của **Content Delivery Network** (Mạng phân phối nội dung). Đây là một hệ thống các máy chủ được đặt tại nhiều vị trí địa lý khác nhau, nhằm **phân phối nội dung đến người dùng một cách nhanh chóng và hiệu quả nhất**.

Hiểu đơn giản:

Khi bạn truy cập một trang web, thay vì mọi dữ liệu (hình ảnh, video, file CSS, JS, v.v.) đều được tải từ **máy chủ gốc (origin server)** ở một nơi xa (ví dụ ở Mỹ), thì CDN sẽ giúp bạn **tải những nội dung này từ một máy chủ gần bạn hơn** (ví dụ ở Việt Nam, Thái Lan,...).

Lợi ích của CDN:

- ⚡ **Tăng tốc độ tải trang:** giảm khoảng cách địa lý giữa người dùng và máy chủ.
    
- 🛡️ **Tăng độ ổn định và bảo mật:** giúp chống lại tấn công DDoS, giảm tải cho máy chủ gốc.
    
- 🌍 **Khả năng mở rộng toàn cầu:** phục vụ hàng triệu người dùng ở nhiều quốc gia cùng lúc.
    
- 📉 **Giảm băng thông:** nhờ cache nội dung tĩnh, tiết kiệm chi phí vận hành.
    

Ví dụ CDN phổ biến:

- Cloudflare
    
- Akamai
    
- Amazon CloudFront
    
- Google Cloud CDN
    
- jsDelivr, unpkg (cho thư viện JS, CSS mã nguồn mở)

## AWS

**AWS (Amazon Web Services)** là **một "cửa hàng dịch vụ đám mây"** của Amazon.  
Thay vì bạn phải mua máy chủ, ổ cứng, phần mềm,... thì bạn **thuê và dùng trên mạng Internet**, trả tiền theo nhu cầu sử dụng.

➡️ AWS giống như **"nhà cung cấp hạ tầng máy chủ online"**, bạn chỉ cần vài cú click là có server, database, AI, lưu trữ file, v.v.


Tưởng tượng dễ hiểu:

> Nếu bạn làm 1 website:

- Trước đây: phải mua máy chủ vật lý, cài hệ điều hành, setup đủ thứ.
    
- Với AWS: chỉ cần vài click là có **máy chủ chạy sẵn (EC2)**, **lưu trữ ảnh (S3)**, **cơ sở dữ liệu (RDS)**,...


**Các thành phần chính trong AWS (chỉ cần biết cơ bản là đủ):**

| Tên dịch vụ    | Dễ hiểu là...                                  | Mục đích                 |
| -------------- | ---------------------------------------------- | ------------------------ |
| **EC2**        | Máy tính ảo (server)                           | Chạy web/app             |
| **S3**         | Ổ cứng trên mạng                               | Lưu file, ảnh, video     |
| **RDS**        | Cơ sở dữ liệu online (MySQL, PostgreSQL, v.v.) | Quản lý DB               |
| **Lambda**     | Chạy code không cần server (serverless)        | Tối ưu chi phí, chạy hàm |
| **CloudFront** | Dịch vụ CDN của AWS                            | Tăng tốc website         |
| **IAM**        | Quản lý người dùng & quyền hạn trong AWS       | Bảo mật, phân quyền      |
| **VPC**        | Mạng ảo riêng để chạy hệ thống AWS             | Bảo mật nâng cao         |
| **CloudWatch** | Kiểm tra hiệu suất, cảnh báo                   | Theo dõi hệ thống        |


**Lưu ý**

- Đừng cố học tất cả một lúc, vì **AWS có hơn 200 dịch vụ**!
    
- Nên bắt đầu với mục tiêu cụ thể, ví dụ:
    
    > “Tôi muốn tạo một website đơn giản và upload ảnh người dùng lên cloud.”  
    > Khi đó, bạn chỉ cần học:
    
    - EC2 (server)
        
    - S3 (lưu trữ ảnh)
        
    - RDS (lưu database)
        
    - IAM (quản lý quyền)

## Cloud trong AWS

Trong AWS, từ **“cloud”** đề cập đến **toàn bộ hạ tầng, dịch vụ, và là một mô hình cung cấp tài nguyên công nghệ máy tính mà Amazon cung cấp qua Internet**, để bạn có thể xây dựng và vận hành hệ thống **mà không cần mua máy thật**.

Cụ thể hơn, **Cloud bao gồm cả dịch vụ lẫn hạ tầng**:

- ✅ **Là hạ tầng**: Vì nó có hệ thống máy chủ, trung tâm dữ liệu, mạng, lưu trữ… (do các nhà cung cấp như AWS, Google, Azure quản lý).
    
- ✅ **Là dịch vụ**: Vì bạn có thể sử dụng các tài nguyên đó theo dạng "dịch vụ thuê bao" – tức là trả tiền theo mức sử dụng như thuê máy chủ, lưu trữ dữ liệu, chạy ứng dụng...

dịch vụ cloud” trong AWS: EC2, S3, RDS,...

👉 "Cloud" = **Cloud Computing** = Điện toán đám mây

Nói đơn giản, “cloud” là cách:

> **Chạy mọi thứ (server, dữ liệu, phần mềm, lưu trữ...) trên Internet thay vì trên máy tính cá nhân hay server vật lý.**


|Ý nghĩa|Giải thích dễ hiểu|
|---|---|
|**Tài nguyên máy tính trên Internet**|Bạn không cần mua máy chủ vật lý, mà thuê máy chủ ảo từ Amazon.|
|**Mọi thứ đều là dịch vụ**|Từ server, cơ sở dữ liệu, đến lưu trữ, AI,... đều có thể bật/tắt như một app.|
|**Tự động, mở rộng, tính phí theo nhu cầu**|Dùng bao nhiêu trả bấy nhiêu. Không phải lo về bảo trì máy.|
|**Truy cập từ mọi nơi**|Bạn có thể quản lý toàn bộ hệ thống chỉ cần có Internet.|

Ví dụ để dễ hiểu:
Truyền thống:

- Bạn mua 1 cái server → cài phần mềm → đặt ở công ty → quản lý, bảo trì.
    
- Tốn chi phí đầu tư + bảo trì lớn.

Với AWS Cloud:

- Bạn đăng nhập vào [AWS Console](https://console.aws.amazon.com/)
    
- Tạo 1 server ảo (EC2) → vài phút là chạy được web.
    
- Không cần mua máy, bảo trì hay quan tâm hạ tầng.
    
- Dừng là ngừng tính tiền.


**Các nhà cung cấp dịch vụ Cloud hàng đầu thế giới**

| Nhà cung cấp              | Tên dịch vụ                       | Mô tả ngắn                                                                               |
| ------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------- |
| **Amazon**                | **AWS (Amazon Web Services)**     | Dẫn đầu thị phần cloud toàn cầu. Rất mạnh về IaaS, PaaS, serverless, AI, ML, ...         |
| **Microsoft**             | **Azure**                         | Đối thủ lớn nhất của AWS, mạnh mẽ trong tích hợp hệ sinh thái Windows, Office 365, AI... |
| **Google**                | **Google Cloud Platform (GCP)**   | Mạnh về dữ liệu lớn, AI, ML, Kubernetes (GKE), tích hợp Google services.                 |
| **Alibaba Cloud**         | Alibaba Cloud                     | Lớn nhất châu Á, phổ biến tại Trung Quốc, cung cấp nhiều dịch vụ tương tự AWS.           |
| **IBM**                   | IBM Cloud                         | Mạnh trong hybrid cloud, AI (Watson), bảo mật và doanh nghiệp lớn.                       |
| **Oracle**                | Oracle Cloud Infrastructure (OCI) | Tối ưu cho hệ quản trị cơ sở dữ liệu Oracle và các ứng dụng doanh nghiệp.                |
| **DigitalOcean**          | DigitalOcean                      | Đơn giản, giá rẻ, phù hợp cho startup, lập trình viên cá nhân, học sinh sinh viên.       |
| **Linode** (thuộc Akamai) | Linode Cloud                      | Giá rẻ, dễ dùng, đơn giản hóa Cloud Computing cho cá nhân và doanh nghiệp nhỏ.           |
| **Hetzner**               | Hetzner Cloud                     | Nhà cung cấp Đức, giá tốt, hiệu năng cao, chủ yếu dùng ở Châu Âu.                        |
| **OVHcloud**              | OVHcloud                          | Cung cấp cloud châu Âu, nhấn mạnh vào quyền riêng tư dữ liệu.                            |



📦 **Phân loại dịch vụ Cloud phổ biến mà các nhà cung cấp này cung cấp:**

- **IaaS (Infrastructure as a Service):** AWS EC2, Google Compute Engine, Azure VMs...
    
- **PaaS (Platform as a Service):** Google App Engine, Azure App Services...
    
- **SaaS (Software as a Service):** Google Workspace, Microsoft 365...
    
- **FaaS (Function as a Service):** AWS Lambda, Google Cloud Functions...


🔷 1. **IaaS (Infrastructure as a Service) – Hạ tầng dưới dạng dịch vụ**

👉 Là gì?

Bạn **thuê hạ tầng máy tính ảo hóa**: máy chủ, bộ nhớ, ổ cứng, mạng… Tự bạn cài đặt và quản lý hệ điều hành, phần mềm, bảo mật...

🧠 Tưởng tượng như:

> Bạn thuê 1 căn nhà trống → Tự mua đồ đạc, sắp xếp, sửa chữa.

🛠 Ví dụ:

- **AWS EC2**, **Google Compute Engine**, **Azure Virtual Machines**
    

🎯 Khi nào dùng?

- Khi bạn cần toàn quyền quản lý hệ điều hành, phần mềm.
    
- Ví dụ: xây dựng backend Node.js, cài MySQL, chạy app tùy chỉnh.
    

---

🔷 2. **PaaS (Platform as a Service) – Nền tảng dưới dạng dịch vụ**

👉 Là gì?

Bạn chỉ **viết code** và đẩy lên, **mọi thứ khác được platform lo** (máy chủ, OS, runtime, cập nhật bảo mật…).

🧠 Tưởng tượng như:

> Thuê 1 căn hộ có sẵn đồ → Chỉ việc xách vali vào ở.

🛠 Ví dụ:

- **Heroku**, **Google App Engine**, **Firebase Hosting**, **Render**
    

🎯 Khi nào dùng?

- Bạn là lập trình viên, muốn tập trung vào code chứ không quản lý server.

---

🔷 3. **SaaS (Software as a Service) – Phần mềm dưới dạng dịch vụ**

👉 Là gì?

Bạn **sử dụng phần mềm sẵn có qua Internet**, không cần cài đặt gì cả.

🧠 Tưởng tượng như:

> Vào quán cà phê gọi nước → Mọi thứ đã sẵn sàng phục vụ bạn.

🛠 Ví dụ:

- **Gmail**, **Google Docs**, **Zoom**, **Microsoft 365**, **Trello**
    

🎯 Khi nào dùng?

- Người dùng cuối, doanh nghiệp nhỏ hoặc cá nhân sử dụng công cụ mà không cần lo kỹ thuật.
    

---

🔷 4. **FaaS (Function as a Service) – Chức năng dưới dạng dịch vụ (Serverless)**

👉 Là gì?

Bạn chỉ viết **các hàm (function)** và cloud sẽ tự lo mọi thứ (chạy khi có sự kiện xảy ra, không cần máy chủ liên tục).

🧠 Tưởng tượng như:

> Bạn gọi món ăn – nhà hàng chỉ bắt đầu nấu khi bạn gọi → Không phải chuẩn bị sẵn.

🛠 Ví dụ:

- **AWS Lambda**, **Google Cloud Functions**, **Azure Functions**
    

🎯 Khi nào dùng?

- Khi bạn cần xử lý tác vụ nhỏ gọn (ví dụ gửi email khi có user đăng ký).
    
- Rất phù hợp cho microservices, event-driven systems.





## Cloud Computing

**Cloud Computing (Điện toán đám mây)** là **một mô hình sử dụng công nghệ Cloud để cung cấp các dịch vụ máy tính** như:

| Dịch vụ (Service Model) | Ví dụ                             | Mô tả                                         |
| ----------------------- | --------------------------------- | --------------------------------------------- |
| **IaaS** (Hạ tầng)      | AWS EC2, Google Compute Engine    | Bạn thuê máy chủ ảo (VM), tự cài OS, phần mềm |
| **PaaS** (Nền tảng)     | Heroku, Google App Engine         | Bạn chỉ cần upload code, không lo hạ tầng     |
| **SaaS** (Phần mềm)     | Gmail, Google Docs, Microsoft 365 | Bạn dùng trực tiếp phần mềm trên cloud        |
| **FaaS** (Serverless)   | AWS Lambda, GCP Cloud Functions   | Viết hàm xử lý, không quản lý server gì cả    |

| Thuật ngữ           | Nghĩa ngắn gọn                                                               |
| ------------------- | ---------------------------------------------------------------------------- |
| **Cloud**           | Cách gọi chung cho tài nguyên máy tính (server, storage, v.v.) trên Internet |
| **Cloud Computing** | Việc sử dụng các tài nguyên đó như một **dịch vụ**                           |

## Mô hình giải pháp triển khai website trên môi trường AWS Cloud.


![[Pasted image 20260317161838.png]]

**Giải thích từng thành phần trong sơ đồ:**

| STT                                           | Thành phần                                                                                                                                           |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Amazon Route 53**                        | Dịch vụ DNS (quản lý tên miền). Người dùng truy cập `mywebsite.com` → Route 53 điều hướng đến CloudFront.                                            |
| **2. Amazon S3 bucket**                       | Lưu trữ các tài nguyên tĩnh của WordPress như ảnh, CSS, JS, media uploads,...                                                                        |
| **3. Amazon CloudFront**                      | CDN toàn cầu – giúp tải các file tĩnh (ảnh, JS, CSS...) nhanh hơn bằng cách cache gần người dùng. CloudFront lấy dữ liệu từ S3 (tĩnh) và ALB (động). |
| **4. Application Load Balancer (ALB)**        | Cân bằng tải – phân phối request đến các EC2 (WordPress Instance) phía sau.                                                                          |
| **5. Auto Scaling Group (EC2)**               | Tự động tạo thêm/bớt máy chủ EC2 khi lưu lượng truy cập tăng/giảm.                                                                                   |
| **6. EC2 Instance (WordPress)**               | Máy chủ cài đặt WordPress thực sự – chạy mã PHP để xử lý yêu cầu người dùng.                                                                         |
| **7. ElastiCache for Memcached (hoặc Redis)** | Bộ nhớ đệm (cache) để tăng tốc phản hồi WordPress, giảm tải cho DB.                                                                                  |
| **8. Amazon Aurora (MySQL-Compatible)**       | Cơ sở dữ liệu chính của WordPress – lưu bài viết, user, settings, v.v. Gồm 1 Master + nhiều Read Replica.                                            |
| **9. Amazon EFS (Elastic File System)**       | Hệ thống file dùng chung giữa các EC2 (cùng đọc/ghi dữ liệu upload). Giúp giữ file media đồng bộ giữa các máy.                                       |

**QUY TRÌNH HOẠT ĐỘNG TOÀN BỘ HỆ THỐNG**

Dưới đây là **luồng xử lý từ người dùng đến hệ thống và ngược lại**:

👤 Người dùng truy cập website:

1. Gõ vào trình duyệt: `www.yourwebsite.com`
    
2. **Route 53** (1) nhận yêu cầu → chuyển hướng đến **CloudFront** (3)
    

---

🚀 Tải nội dung:

- **Tài nguyên tĩnh (ảnh, CSS, JS)**:
    
    - CloudFront kiểm tra: có cache chưa?
        
        - Có rồi → trả về nhanh.
            
        - Chưa có → lấy từ **S3 Bucket** (2) → cache lại → trả về người dùng.
            
- **Tài nguyên động (trang, bài viết, login, v.v.)**:
    
    - CloudFront gửi yêu cầu đến **ALB** (4)
        
    - ALB chuyển tiếp đến 1 máy trong **EC2 Auto Scaling** (5 → 6)
        

---

⚙️ Trong EC2 Instance:

- WordPress xử lý nội dung:
    
    - Kiểm tra **ElastiCache (7)**: nếu đã cache → trả kết quả luôn.
        
    - Nếu chưa có cache → truy vấn xuống **Aurora DB (8)**
        

---

🗃️ Lưu trữ media:

- Nếu người dùng upload ảnh:
    
    - WordPress lưu vào thư mục `/wp-content/uploads` gắn với **Amazon EFS (9)**
        
    - Nhờ đó các máy EC2 khác cũng thấy ảnh đó (dùng chung filesystem).
        

---

📈 Khi nhiều người truy cập:

- **Auto Scaling** sẽ:
    
    - Tự tạo thêm EC2 mới để tránh quá tải.
        
    - Gắn chúng vào Load Balancer để tiếp tục phục vụ người dùng.

---
# DNS

## Cấu trúc hệ thống DNS

Trong thời kỳ sơ khai của Interrnet, các cặp **tên miền - địa chỉ IP** được lưu trữ trong tệp `hosts.txt`, được quản lý tập trung. Tuy nhiên, khi Interrnet bùng nổ vào những năm 1980, số lượng tên miền tăng theo cấp số mũ, nếu quản lý theo cách này thì sẽ phát sinh rất nhiều bất cập:

- Dung lượng tệp `hosts.txt` sẽ rất lớn, việc cập nhật tệp này cho tất cả máy tính mỗi ngày là bất khả thi.
- Tìm kiếm tên miền trong không gian khổng lồ này sẽ tiêu tốn rất nhiều tài nguyên tính toán.
- _Single point of failure_: nếu máy chủ tập trung gặp sự cố, toàn bộ Internet sẽ bị ảnh hưởng.

**Domain Name (Tên miền):** Là một chuỗi ký tự bằng chữ hoặc số, dùng để định danh cho một tài nguyên trên Internet thay cho địa chỉ IP khó nhớ. _Ví dụ:_ `google.com`, `wikipedia.org`, `vnexpress.net` là các **Domain Name**.

**Domain (Miền / Không gian miền):** Khái niệm này rộng hơn. Nó ám chỉ một **phạm vi không gian quyền hạn, quyền quản lý hoặc một vùng (sphere)** trong cấu trúc phân cấp của hệ thống DNS. _Ví dụ:_ Khi nói "vấn đề nằm trong domain `example.com`", người ta đang ám chỉ toàn bộ hệ thống, máy chủ, và các tên miền con thuộc phạm vi quản lý của miền đó.

**DNS Namespace**: Namespace là cách tổ chức phân cấp hình cây (hierarchical tree) tên miền logic mà hệ thống sẽ quản lý.
Ví dụ, doanh nghiệp sử dụng tên miền public `example.com`:

| Namespace                   | Mục đích                               |
| --------------------------- | -------------------------------------- |
| `example.com`               | Public website và các dịch vụ Internet |
| `├── corp.example.com`      | Tên miền nội bộ của server và ứng dụng |
| `├── ad.example.com`        | Namespace riêng cho Active Directory   |
| `├── dev.corp.example.com`  | Môi trường development                 |
| `├── prod.corp.example.com` | Môi trường production                  |

Mối quan hệ giữa namespace và zone: 
- **Namespace** là **toàn bộ cái cây lớn** (bản đồ lý thuyết của tất cả các tên miền).
- **Zone** là **một nhánh cụ thể** trên cái cây đó được cắt ra để giao quyền quản trị thực tế cho một DNS Server quản lý dữ liệu.

Chọn một namespace hay nhiều namespace?
- **Một namespace:** dễ quản lý, ít cấu hình và dễ cấp phát tên.
- **Nhiều subdomain:** có thể phân chia quyền quản lý giữa các team, môi trường hoặc địa điểm.
- **Nhiều forest/domain trong AD**: dùng khi yêu cầu về quản trị, bảo mật hoặc tổ chức thực sự cần ranh giới AD riêng; không nên tạo chỉ để phân chia DNS thông thường.

==> Việc tạo subdomain không tự động tạo ra ranh giới bảo mật. Quyền quản trị DNS, quyền quản trị hệ điều hành và quyền quản trị AD là những lớp quyền khác nhau.

**Zone:** 
- là phạm vi dữ liệu DNS mà một máy chủ hoặc hệ thống DNS chịu trách nhiệm quản lý.
- là **một phần** không gian tên miền (Domain Namespace) được giao cho một quản trị viên hoặc một tổ chức cụ thể chịu trách nhiệm quản lý.
- **Forward lookup zone:** Maps a hostname to an IP address. Ex: `lb01.lab.internal → 192.168.10.100`
- **Reverse lookup zone:** Maps an IP address back to a hostname. Ex: `192.168.20.11 → web01.lab.internal`

**Phân biệt giữa "Domain" và "Zone":**
- **Domain (Tên miền):** Là toàn bộ cây tên miền tính từ nó trở xuống. ví dụ: `example.com` --> `corp.example.com`, `ad.example.com` --> `dev.corp.example.com`
- **Zone:** Chỉ là phần dữ liệu mà DNS Server đó thực sự có quyền hạn chỉnh sửa và quản lý. Nếu tổ chức quyết định ủy quyền (delegate) nhánh `corp.example.com` cho một phòng ban khác quản lý độc lập, thì `corp.example.com` sẽ trở thành một **Zone mới**, tách rời khỏi **Zone** `example.com`.

**Forwarding, recursion và conditional forwarding:**

| Cơ chế                 | DNS server thực hiện                                                   | Trường hợp sử dụng                                        |
| ---------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------- |
| Recursion              | Tự tìm câu trả lời thay client                                         | Resolver cần phân giải tên ngoài zone của mình            |
| Forwarding             | Chuyển truy vấn đến một DNS server khác                                | Tập trung xử lý truy vấn Internet hoặc tên miền đặc biệt  |
| Conditional forwarding | Chỉ chuyển truy vấn thuộc namespace xác định đến một DNS server cụ thể | Hai mạng hoặc hai hệ thống DNS cần phân giải tên của nhau |

Ví dụ, DNS resolver của văn phòng cần phân giải:
- `google.com`: gửi đến forwarder Internet hoặc tự recursion.
- `web01.corp.example.com`: phân giải từ zone nội bộ.
- `srv01.partner.example`: chuyển tới DNS của đối tác thông qua conditional forwarder.

==> Conditional forwarding đặc biệt hữu ích trong môi trường multi-domain, nhiều chi nhánh, hybrid cloud hoặc kết nối hai tổ chức.

**Split-horizon DNS (split DNS)**: Kỹ thuật cho phép DNS server trả về các bản ghi khác nhau cho cùng một tên miền tùy thuộc nguồn truy vấn hoặc vùng mạng của client. Ví dụ:
- **Internal Client:** Truy vấn `crm.corp.internal` hoặc `app.example.com` nhận về IP private nội bộ (ví dụ: `10.10.10.50`).
- **External Client:** Truy vấn `app.example.com` nhận về IP public NAT/Gateway hoặc từ chối phân giải các zone nội bộ.

**Name server** (máy chủ tên miền) là một **máy chủ** lưu trữ và cung cấp thông tin về domain — cụ thể là nó chứa các **bản ghi DNS** (DNS records) để trả lời câu hỏi: _"Domain này trỏ tới địa chỉ IP nào?"_ hoặc _"Mail của domain này đi qua server nào?"_... Ngày nay, hệ thống DNS toàn cầu được tổ chức theo mô hình phân cấp với ba loại máy chủ chính (Name Server):

- **Root Name Server**: Quản lý toàn bộ không gian tên miền. Khi nhận được truy vấn về một tên miền, Root Server **trả về IP của TLD Server** tương ứng với **phần mở rộng** của tên miền đó.
- **Top-Level Domain (TLD) Name Server**: Quản lý các phần mở rộng tên miền (ví dụ: `.com`, `.vn`). Không biết địa chỉ của tên miền cụ thể, nhưng biết phải truy vấn tiếp ở đâu. **Trả về địa chỉ IP của Authoritative Name Server** quản lý tên miền cụ thể.
- **Authoritative Name Server**: Quản lý tên miền cụ thể (ví dụ: `example.com`), lưu trữ chính thức các bản ghi DNS của một domain cụ thể. Khi nhận được truy vấn, trả về địa chỉ IP tương ứng với tên miền (A Record cho IPv4 hoặc AAAA Record cho IPv6). Khi bạn mua domain và trỏ nó về hosting, bạn đang cấu hình authoritative name server.
- **Recursive/Caching Resolver (DNS Resolver):** Không lưu dữ liệu domain name, tiếp nhận truy vấn từ máy khách, làm nhiệm vụ "đi hỏi giúp" bạn để tìm câu trả lời thay máy khách và lưu cache DNS response theo TTL để tăng tốc truy vấn tên miền . Truy vấn lần lượt qua `Root → TLD → Authoritative` để lấy kết quả cuối cùng, rồi trả về cho máy bạn. Ví dụ: DNS resolver của nhà mạng, hoặc Google DNS (`8.8.8.8`), hoặc dns resolver nội bộ cho máy Linux, workstation, server và VPN client. 

**Các loại DNS Record phổ biến**

Với một tên miền cụ thể, thường có các loại DNS Record sau:

| Record  | Purpose                                                                                                                        | Example                                                       |
| ------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| `A`     | Maps a hostname to an IPv4 address                                                                                             | `lb01 → 192.168.10.100`                                       |
| `AAAA`  | Maps a hostname to an IPv6 address                                                                                             | `server → 2001:db8::10`                                       |
| `CNAME` | Creates an alias for another DNS name: Map subdomain to another domain (called canonical name). CNAME not apply to root domain | `www → lb01.lab.internal`, `www.awscoban.com -> awscoban.com` |
| `MX`    | Specifies mail servers for a domain                                                                                            | `lab.internal → mail server`                                  |
| `TXT`   | Stores text associated with a DNS name                                                                                         | Verification or policy records                                |
| `NS`    | Identifies authoritative name servers storing dns record for a zone                                                            | `ns1.lab.internal`                                            |
| `SOA`   | Contains zone authority and versioning information                                                                             | Primary server, serial, timers                                |

**Domain Registrar** là tổ chức/công ty được ủy quyền bán và quản lý việc đăng ký domain name cho người dùng.

Vai trò chính:
- Cho phép bạn **mua/đăng ký** một domain chưa ai sở hữu (ví dụ: `example.com`)
- Lưu thông tin chủ sở hữu domain vào cơ sở dữ liệu **WHOIS**
- Cho phép bạn **gia hạn, chuyển nhượng, cấu hình nameserver** cho domain đó

Registrar phải được cấp phép bởi tổ chức quản lý TLD tương ứng (ví dụ ICANN cấp phép cho các registrar bán domain `.com`, `.net`...).

**Ví dụ các registrar phổ biến:** Namecheap, GoDaddy, Google Domains, Mắt Bão, Tenten (Việt Nam)...

Lưu ý: registrar **khác** với **hosting provider** (nơi lưu trữ website) và **name server** (nơi lưu bản ghi DNS)

**Các loại DNS Server theo chức năng:** Một DNS Server có thể kết hợp nhiều chức năng. Chẳng hạn, BIND9 có thể vừa quản lý zone nội bộ vừa forward các truy vấn Internet đến resolver khác.

| Loại                    | Chức năng                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------- |
| Authoritative DNS       | Lưu trữ DNS record                                                                 |
| Recursive Resolver      | Thay mặt client truy vấn các DNS server để tìm câu trả lời cho client              |
| Caching DNS             | Lưu kết quả DNS để tái sử dụng, giảm thời gian truy vấn                            |
| Forwarding DNS          | Chuyển yêu cầu truy vấn DNS đến một DNS server khác để trả lời (local -> upstream) |
| Primary / Secondary DNS | Hai vai trò quản lý và sao chép dữ liệu DNS zone để tăng độ sẵn sàng               |

**So sánh Recursive Resolution và Iterative Resolution:**

|Tiêu chí|Recursive Resolution (Phân giải đệ quy)|Iterative Resolution (Phân giải tương tác)|
|---|---|---|
|**Khái niệm**|DNS server được yêu cầu phải tìm câu trả lời cuối cùng cho client.|DNS server trả về câu trả lời nếu biết, hoặc chỉ dẫn đến DNS server khác để bên yêu cầu tiếp tục truy vấn.|
|**Trách nhiệm tìm kết quả**|DNS server nhận yêu cầu chịu trách nhiệm tìm kết quả cuối cùng.|Bên yêu cầu tự tiếp tục truy vấn các DNS server được chỉ dẫn.|
|**Cách trả lời**|Trả về kết quả cuối cùng hoặc lỗi nếu không thể phân giải.|Có thể trả về câu trả lời hoặc thông tin chỉ dẫn (referral).|
|**Số lần truy vấn**|Client thường gửi một truy vấn đến DNS resolver; resolver có thể gửi nhiều truy vấn đến các DNS server khác.|Bên yêu cầu có thể cần gửi nhiều truy vấn đến nhiều DNS server khác nhau.|
|**Bên thường sử dụng**|Client → Recursive DNS Resolver.|Recursive resolver → Root DNS → TLD DNS → Authoritative DNS.|
|**Ví dụ**|Client hỏi BIND9 `www.example.com`; BIND9 tìm kiếm và trả về IP cuối cùng.|BIND9 hỏi Root DNS, nhận chỉ dẫn đến TLD DNS, sau đó hỏi TLD DNS để tiếp tục tìm authoritative DNS.|
|**Ưu điểm**|Client đơn giản, không cần tự tìm qua nhiều DNS server.|Giảm trách nhiệm phân giải cho từng DNS server; bên yêu cầu chủ động kiểm soát quá trình truy vấn tiếp theo.|
|**Nhược điểm**|DNS resolver phải xử lý các truy vấn tiếp theo để tìm kết quả.|Bên yêu cầu phải tự thực hiện nhiều truy vấn và xử lý các chỉ dẫn.|

---
## Workflow of DNS Resolution


![[Pasted image 20260426152346.png]]

Một số định nghĩa:
- Domain registar: Godday, Router 53 , ... ... Các công ty bán domain mà bạn biết
- Name Server: Nơi phân giải domain thành ip của chúng
- Top Level Domain : `.com`, `.vn`, ........
- Second Level Domain: `google.com`, `aws.com`

**Quy trình phân giải tên miền**

```
1. Máy bạn hỏi Recursive Resolver: "example.com ở đâu?"
2. Resolver hỏi Root Name Server: "ai quản lý .com?"
3. Root trả lời: "hỏi TLD Name Server của .com"
4. Resolver hỏi TLD: "ai quản lý example.com?"
5. TLD trả lời: "hỏi Authoritative Name Server của example.com (vd: ns1.example.com)"
6. Resolver hỏi Authoritative NS: "IP của example.com là gì?"
7. Authoritative NS trả lời: "93.184.216.34"
8. Resolver trả kết quả về máy bạn
```

Giả sử client nhập tên miền `awscoban.com` vào trình duyệt:

1. Client kiểm tra bộ nhớ đệm cục bộ (_local cache_). Nếu không có IP của tên miền này, gửi truy vấn đến DNS Resolver (do nhà cung cấp dịch vụ Internet cung cấp).
2. Client truy vấn DNS Resolver: “Địa chỉ IP của `awscoban.com` là gì?”
3. DNS Resolver truy vấn Root Server: “Máy chủ nào quản lý đuôi `.com`?”
4. Root Server phản hồi DNS Resolver: “Đây là địa chỉ của TLD Server quản lý `.com`.”
5. DNS Resolver truy vấn TLD Server đó: “Máy chủ nào quản lý tên miền `awscoban.com`?”
6. TLD Server phản hồi DNS Resolver: “Đây là địa chỉ của Authoritative Server quản lý `awscoban.com`.”
7. DNS Resolver truy vấn Authoritative Server đó: “Địa chỉ IP của `awscoban.com` là gì?”
8. Authoritative Server phản hồi DNS Resolver: “`93.184.216.34`.”
9. DNS Resolver phản hồi Client: Trả kết quả cuối cùng, lưu vào bộ nhớ đệm.

---
## Domain không dùng được ngay sau khi tạo record ở Route 53

Việc domain chỉ truy cập được khi đổi sang DNS của Google (8.8.8.8) mà không chạy được với DNS mặc định của nhà mạng (ISP) thường do các nguyên nhân chính sau đây:

1. **Hiện tượng DNS Propagation (Sự lan truyền DNS)**

Đây là lý do phổ biến nhất. Khi bạn thay đổi thông tin DNS (như trỏ từ Vietnix sang Route 53 hoặc tạo record mới trên Route 53), các máy chủ DNS trên toàn thế giới không cập nhật ngay lập tức.

- **Google DNS (8.8.8.8) hoặc Cloudflare (1.1.1.1):** Đây là các Public DNS cực lớn, tốc độ cập nhật (refresh cache) của họ rất nhanh.
    
- **DNS của ISP (Viettel, FPT, VNPT...):** Các máy chủ này thường có thời gian lưu bộ nhớ đệm (cache) lâu hơn. Nếu trước đó ISP đã ghi nhận tên miền của bạn "chưa tồn tại" hoặc "trỏ vào chỗ khác", họ sẽ giữ kết quả đó cho đến khi hết thời gian **TTL (Time To Live)**.

2. **Cấu hình NameServers (NS) tại Vietnix**

Bạn cần kiểm tra xem mình đã thực hiện bước này chưa: Khi sử dụng Route 53 để quản lý bản ghi, bạn **phải** copy 4 dòng NameServers mà Route 53 cung cấp (ví dụ: `ns-xxx.awsdns-xx.com`) và dán vào phần **Quản lý NameServer** trong bảng điều khiển tên miền của Vietnix.

- **Nếu bạn chưa đổi NS:** Domain vẫn đang dùng DNS của Vietnix. Có thể bạn đã tạo bản ghi trên Vietnix trỏ về CloudFront nhưng nó chưa cập nhật xong.
    
- **Nếu bạn đã đổi NS:** ISP của bạn vẫn đang "nhớ" các NameServers cũ của Vietnix thay vì các NameServers mới của AWS.

3. **Cách kiểm tra và khắc phục**

Để xác định chính xác lỗi, bạn có thể thực hiện các bước sau:

**Bước 1: Kiểm tra thực tế bản ghi đang được nhận diện**

Bạn truy cập vào trang [dnschecker.org](https://dnschecker.org/), nhập tên miền của bạn và chọn loại bản ghi (thường là **CNAME** nếu trỏ tới CloudFront hoặc **A record (Alias)**).

- Nếu thấy các địa điểm trên thế giới hiện dấu **V xanh** và ra đúng địa chỉ của CloudFront, nghĩa là Route 53 và CloudFront đã chuẩn. Vấn đề chỉ là máy tính của bạn hoặc nhà mạng đang lưu cache cũ.

**Bước 2: Kiểm tra NameServer (NS)**

Dùng lệnh sau trong CMD: `nslookup -type=ns yourdomain.com`

- Nếu nó hiện ra các địa chỉ của `awsdns.com` thì bạn đã cấu hình đúng.
- Nếu vẫn hiện ra DNS của Vietnix, bạn cần vào trang quản lý của Vietnix để cập nhật lại.

**Bước 3: Xóa cache DNS trên máy tính**

Đôi khi máy tính của bạn tự lưu cache, hãy thử chạy lệnh: `ipconfig /flushdns`

Hiện tượng bạn gặp phải không phải do bạn cấu hình AWS sai (vì 8.8.8.8 đã chạy), mà là do **độ trễ cập nhật của hệ thống DNS toàn cầu**.

> **Lời khuyên:** Thông thường sẽ mất từ **1 đến 24 giờ** để DNS ổn định hoàn toàn trên mọi mạng WiFi. Nếu bạn vừa cấu hình xong, hãy tạm thời dùng 8.8.8.8 để làm việc, sau khoảng một buổi hoặc một ngày, DNS của nhà mạng sẽ tự động cập nhật theo.

