# Introduction

một phần mềm mô phỏng mạng
giúp thực hành thiết kế, cấu hình và kiểm tra mạng mà không cần sử dụng thiết bị thực tế.

**Chế độ làm việc**:
- **Realtime Mode**: Hoạt động mạng diễn ra ngay lập tức.
- **Simulation Mode**: Giúp kiểm tra chi tiết từng gói tin khi truyền qua mạng.

---
# Getting started

## Các lệnh chuẩn bị ban đầu

**Cùng loại:** Cáp thẳng (Straight-Through)
**Khác loại**: Cáp chéo (Cross-Over)

**Tam giác đỏ**: Kết nối **chưa hoạt động** hoặc **bị lỗi**.
**Tam giác xanh**: Kết nối **đã hoạt động** thành công.

`Router>`: "Router" là **hostname**, **user EXEC mode**: can only use limited commands: `ping`, `show`
`?`: show command

`Router#`: Privileged EXEC mode
Use `enable` to access
Xem cấu hình và thực hiện các lệnh quản lý.
Use `config t` to access higher privilege.
Use `disable` to return user mode

`Router(config)#`: configuration mode -- Use `configure terminal` to access
Cấu hình thiết bị, thay đổi cài đặt hệ thống.
Use `Ctrl+Z` to return privileged mode

`(config-if)#`: Interface Configuration Mode
Use `interface <tên cổng>` to access
Cấu hình cổng mạng (Ethernet, Serial, VLAN...).

`(config-line)#`: Line Configuration Mode
Cấu hình truy cập từ xa qua console, SSH, Telnet...
Use `line console 0` or `line vty 0 4` to access

`(config-router)#`: Router Configuration Mode
Cấu hình giao thức định tuyến (OSPF, RIP, EIGRP...).
Ex: `router ospf 1`

`exit`: thoát khỏi chế độ hiện tại và quay về chế độ trước đó.

**Đặt hostname thiết bị**: `Router(config)#` `hostname <name>` or `host <name>`

**Thiết lập Banner motd** - show a short message when unauthorized user access router/switch by console/SSH/Telnet. 
**Syntax:** `Router(config)# banner motd "notification"` . 

**Sao luu cấu hình đang chạy**: `Router# copy running-config startup-config`

**Xem cấu hình**: `Router# show running-configuration`

**Thêm thông tin ghi chú cho cổng**: `Router(config-if)# description "---"`

**write memory**: `Router# write memory`
**lưu cấu hình hiện tại** (`running-config`) vào bộ nhớ khởi động (`startup-config`)
- Lưu các thay đổi từ **RAM** (running-config) vào **NVRAM** (startup-config).
- Giữ lại cấu hình sau khi thiết bị khởi động lại.
--> Là cách cũ, cách mới: `Router# copy running-config startup-config`

**Kiểm tra cấu hình định tuyến**: `show ip route static/rip/ospf`

**Xóa cấu hình thiết bị**: 
```
Router# erase startup-config
Router# reload
```

**Đặt mật khẩu**
```Console
--- Đặt mật khẩu cho user EXEC mode ở console---
enable
configure terminal
line console 0
password "YOUR_PASSWORD"
login
exit
```

- `line console 0` → Truy cập vào chế độ cấu hình console.
- `password YOUR_PASSWORD` → Đặt mật khẩu cho console.
- `login` → Bắt buộc nhập mật khẩu khi truy cập console.

```Telnet
enable
configure terminal
line vty 0 4
password "YOUR_PASSWORD"
login
exit
```

- `line vty 0 4` → Cấu hình cho tất cả 5 phiên Telnet (0-4).
- `password YOUR_PASSWORD` → Đặt mật khẩu Telnet.
- `login` → Bắt buộc nhập mật khẩu khi truy cập qua Telnet.

```SSH
--- Đặt tên miền ---
enable
configure terminal

hostname "-"
ip domain-name "example.com"

--- Tạo khóa mã hóa cho SSH ---
crypto key generate rsa
--> How many bits in the modulus [512]: 1024 // Nhập `1024` để tạo khóa mã hóa mạnh.

--- Bật SSH trên thiết bị ---
ip ssh version 2

--- Tạo tài khoản login ---
username "admin" privilege 15 secret "YOUR_PASSWORD"

--- Cấu hình SSH trên VTY (thay Telnet bằng SSH) ---
line vty 0 4
transport input ssh
login local
exit

--- Lưu cấu hình ---
copy running-config startup-config
```

- `crypto key generate rsa` → Tạo khóa mã hóa cho SSH.
- `ip ssh version 2` → Sử dụng phiên bản SSH 2 (bảo mật hơn).
- `username admin secret YOUR_PASSWORD` → Tạo user `admin` với mật khẩu bảo mật.
- `transport input ssh` → Chỉ cho phép kết nối SSH (vô hiệu hóa Telnet).
- `login local` → Yêu cầu nhập tài khoản khi đăng nhập qua SSH.

```Privileged_Mode
--- Cách 1: Sử dụng enable password (KHÔNG KHUYẾN KHÍCH) ---
enable
configure terminal
enable password "YOUR_PASSWORD"
exit

--- Cách 2 Sử dụng enable secret (KHUYẾN KHÍCH) ---
enable
configure terminal
enable secret "YOUR_PASSWORD"
exit
```

**Mã hóa mật khẩu**
```Encrypt
enable
configure terminal
service password-encryption
exit
```

**Kiểm tra IP address và subnet mask của cổng không dùng lệnh**: 
Click chọn router --> Chọn Config --> Chọn cổng muốn xem (Interfaces).

**Cấu hình Default Route trên Router**:
`Router(config)# ip route 0.0.0.0 0.0.0.0 [Next-hop-IP hoặc Interface]`
- `0.0.0.0 0.0.0.0` là **địa chỉ mạng và subnet mask cho tất cả các mạng**.
- `[Next-hop-IP]` hoặc `[Interface]` là nơi router sẽ gửi các gói tin không xác định.
Vd: `Router2(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1`
Bất kỳ gói tin nào không có thông tin định tuyến trong bảng định tuyến sẽ **được gửi đến 203.0.113.1** (ISP).

`Router(config-router)# Default-information originate`: Thông báo cho các router khác tôi là router có default route (không cần dùng trong static routing, cần dùng trong dynamic routing).

---
## Lệnh kiểm tra trạng thái thiết bị

| Lệnh                         | Chức năng                                                    | Thiết bị           |
| ---------------------------- | ------------------------------------------------------------ | ------------------ |
| `show ip interface brief`    | Xem danh sách các cổng mạng và địa chỉ IP                    | Router, Switch     |
| `show interfaces`            | Xem trạng thái chi tiết của từng cổng                        | Router, Switch     |
| `show running-config`        | Xem cấu hình hiện tại (chưa lưu)                             | Router, Switch     |
| `show startup-config`        | Xem cấu hình khởi động (đã lưu)                              | Router, Switch     |
| `show ip route`              | Xem bảng định tuyến của Router                               | Router             |
| `show ip ospf neighbor`      | Xem trạng thái kết nối OSPF giữa các Router                  | Router             |
| `show vlan brief`            | Xem VLAN đang chạy trên Switch                               | Switch             |
| `show mac address-table`     | Xem bảng địa chỉ MAC của Switch                              | Switch             |
| `ping <IP>`                  | Kiểm tra kết nối giữa hai thiết bị                           | PC, Router, Switch |
| `traceroute <IP>`            | Kiểm tra đường đi của gói tin                                | Router             |
| `show ip interfaces`         | Hiển thị tình trạng IPv4 của tất cả các cổng                 | Router             |
| `show arp`                   | Kiểm tra danh sách các host đã biết trên local Ethernet LANs |                    |
| `show protocols`             | Kiểm tra protocol nào đang vận hành                          |                    |
| `show version`               | Kiểm tra memory, interface, bản quyền trên thiết bị          |                    |
| `show cdp neighbors`         | Cung cấp thông tin về CDP các thiết bị lân cận               |                    |
| `show ip interface gig0/0/0` | Xem cấu hình chi tiết trên cổng gig0/0/0                     | Router, Switch     |

---
## Lệnh cấu hình cơ bản trên Router và Switch

| Lệnh                                      | Chức năng                                                | Thiết bị       |
| ----------------------------------------- | -------------------------------------------------------- | -------------- |
| `enable`                                  | Chuyển từ chế độ user (`>`) sang chế độ privileged (`#`) | Router, Switch |
| `configure terminal`                      | Vào chế độ cấu hình (`#` → `(config)#`)                  | Router, Switch |
| `interface <tên cổng>`                    | Chọn cổng mạng để cấu hình                               | Router, Switch |
| `ip address <IP> <Subnet>`                | Đặt địa chỉ IP cho cổng                                  | Router         |
| `no shutdown`                             | Bật cổng mạng (mặc định bị tắt)                          | Router, Switch |
| `ip route <Mạng đích> <Subnet> <Gateway>` | Tạo static route                                         | Router         |
| `router ospf <Process ID>`                | Bật giao thức OSPF                                       | Router         |
| `network <Mạng> <Wildcard> area <ID>`     | Thêm mạng vào OSPF                                       | Router         |
| `vlan <VLAN ID>`                          | Tạo VLAN mới                                             | Switch         |
| `switchport mode access`                  | Gán cổng vào VLAN                                        | Switch         |
| `switchport access vlan <VLAN ID>`        | Gán VLAN cho cổng                                        | Switch         |
| `exit`                                    | Thoát về chế độ cấu hình trước đó.                       |                |

---
## Lệnh quản lý file cấu hình

| Lệnh                                 | Chức năng                                  | Thiết bị       |
| ------------------------------------ | ------------------------------------------ | -------------- |
| `copy running-config startup-config` | Lưu cấu hình vào bộ nhớ khởi động          | Router, Switch |
| `erase startup-config`               | Xóa cấu hình khởi động (reset về mặc định) | Router, Switch |
| `reload`                             | Khởi động lại thiết bị                     | Router, Switch |

---
## Lệnh debug và kiểm tra lỗi

| Lệnh                   | Chức năng                                   | Thiết bị       |
| ---------------------- | ------------------------------------------- | -------------- |
| `debug ip routing`     | Kiểm tra quá trình cập nhật bảng định tuyến | Router         |
| `debug ip ospf events` | Kiểm tra hoạt động của OSPF                 | Router         |
| `show logging`         | Xem nhật ký hệ thống                        | Router, Switch |
| `debug ip rip`         | Xem gói tin cập nhật RIP.                   |                |

---
## Lệnh bảo mật cơ bản

| Lệnh                       | Chức năng                                   | Thiết bị       |
| -------------------------- | ------------------------------------------- | -------------- |
| `enable secret <mật khẩu>` | Đặt mật khẩu vào chế độ privileged (enable) | Router, Switch |
| `line console 0`           | Vào chế độ cấu hình console                 | Router, Switch |
| `password <mật khẩu>`      | Đặt mật khẩu cho console                    | Router, Switch |
| `login`                    | Bật xác thực khi truy cập console           | Router, Switch |

---
# Cấu hình Static Routing

**Bước 1: Thiết lập mô hình mạng và tạo routing table (gồm destination network, subnet mask, next hop)**

**Bước 2: Cấu hình địa chỉ IP cho PC và Router**

- **Cấu hình PC**: Click vào PC → Chọn **Desktop** → Chọn **IP Configuration**.


- **Cấu hình IP trên Router (Dùng CLI)**: Click vào **Router** → Chọn **CLI** → Nhập lệnh

``` 
enable
configure terminal
interface GigabitEthernet0/0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
```

 **Bước 3: Cấu hình Static Routing**

```
enable
configure terminal
ip route 192.168.2.0 255.255.255.0 10.0.0.2
exit
```
`ip route 192.168.2.0 255.255.255.0 10.0.0.2`: Định tuyến đến mạng 192.168.2.0/24 qua Router2 (tới cổng của router2 có ip là 10.0.0.2)

**Bước 4: Kiểm tra kết nối**

- Dùng lệnh `ping` trên PC1 để kiểm tra kết nối với PC2

```
ping 192.168.2.2
```
Nếu nhận được **Reply from 192.168.2.2**, nghĩa là **PC1 đã kết nối được với PC2** thông qua RIP.

- Dùng lệnh `show ip route` trên Router

```
show ip route
```

---
# Cấu hình Dynamic Routing
## RIP (Routing Information Protocol)

	Nhập lệnh network cho từng mạng LAN mà router kết nối tới.

**Bước 1: Cấu hình địa chỉ IP trên Router

**Bước 2: Cấu hình Dynamic Routing với RIP

```
enable
configure terminal
router rip
version 2
network 192.168.1.0
network 10.0.0.0
no auto-summary
passive-interface "tên cổng"
exit
```

- `router rip`: Bật giao thức RIP.
- `version 2`: Sử dụng RIP v2 (hỗ trợ subnet mask).
- `network 192.168.1.0`: Cho phép router quảng bá mạng **192.168.1.0**.
- `network 10.0.0.0`: Cho phép router quảng bá mạng **10.0.0.0**.
- `no auto-summary`: Tắt tính năng tự động tóm gọn địa chỉ mạng (CẦN `no auto-summary` nếu dùng subnetting, CIDR hoặc có mạng không liên tục.).
- `passive-interface "tên cổng"`: ngăn router gửi gói tin cập nhập tuyến đường tới những nơi không phải là router.

**Bước 3: Kiểm tra kết nối**

---
## OSPF (Open Shortest Path First)

OSPF dùng **Wildcard Mask** thay vì **Subnet Mask** (Wildcard Mask = 255.255.255.255 - Subnet Mask). 
VD: 255.255.255.255 - 255.255.255.0  (/24) = 0.0.0.255
255.255.255.255 -  255.255.255.252 = 0.0.0.3.

**Bước 1: Cấu hình địa chỉ IP trên Router và PC

**Bước 2: Cấu hình Dynamic Routing với OSPF

**Process ID** trong OSPF là một số xác định một phiên bản OSPF chạy trên một router 
=> Chỉ giúp quản trị viên phân biệt giữa các phiên bản OSPF chạy trên cùng một router (ví dụ, khi một router chạy nhiều OSPF cho các mạng khác nhau).

**Area** (vùng) trong OSPF giúp chia hệ thống mạng thành các phần nhỏ để giảm tải và tối ưu việc trao đổi thông tin định tuyến.

**Area 0**: khu vực trung tâm mà tất cả các area khác phải kết nối vào.

```
enable
configure terminal
router ospf 1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.255 area 0
exit
```

- `router ospf 1`: Bật OSPF với **process ID 1**.
- `network 192.168.1.0 0.0.0.255 area 0`: Thêm mạng **192.168.1.0/24** vào OSPF.
- `network 10.0.0.0 0.0.0.255 area 0`: Thêm mạng **10.0.0.0/24** vào OSPF.

**Bước 3: Kiểm tra kết nối**

---
# Cấu hình DHCP server 

- DHCP Server chỉ cấp phát IP cho **client**, không cấp phát cho chính Router.
    
- Router phải có địa chỉ IP trước để thực hiện các chức năng của **DHCP**.

## Model 1: Router as a DHCP server

**Bước 1: Cấu hình IP cho Interface LAN**

```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
```

**Bước 2: Cấu hình DHCP**

Không cấu hình DHCP cho các local server vì ip của nó cố định
Vào các PC chỉnh phần IP Configuration từ static sang DHCP

```
Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
Router(config)# ip dhcp pool NET10
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 209.165.200.225
```

**Set up DNS server:**

- Chọn **Server**, vào **Services > DNS**:
    
    - Bật **DNS Service: ON**
        
    - Trong **Name**: nhập tên miền **myserver.com**
        
    - Trong **Address**: nhập **192.168.1.2**
        
    - Nhấn **Add** để thêm bản ghi.
- Vào **Server > Services > HTTP** và đảm bảo dịch vụ **HTTP** đã bật.

**Lưu ý: **Thiết lập IP của DNS server trên PC phải đúng 

-  **Loại trừ địa chỉ IP** từ `192.168.1.1` đến 192.168.1.9 khỏi danh sách địa chỉ DHCP có thể cấp phát (tùy chỉnh) => để giữ lại địa chỉ IP cho router, server, hoặc thiết bị quan trọng khác.
- Tạo 1 nhóm pool DHCP có tên là NET10 - đây là không gian mà router sẽ sử dụng để cấp pháp IP cho các thiết bị trong mạng.
- Chỉ định phạm vi mạng (`192.168.1.0/24`) mà DHCP sẽ cấp phát IP.
- Chỉ định địa chỉ IP của **default gateway** (router mặc định) cho các thiết bị nhận IP từ DHCP.
- Cấu hình **máy chủ DNS** (`209.165.200.225`) mà các thiết bị trong mạng sẽ sử dụng để phân giải tên miền thành địa chỉ IP.

**Bước 3: Kiểm tra cấu hình DHCP**

**Kiểm tra DHCP trên Router**

```
Router# show ip dhcp binding
```

- Hiển thị danh sách các thiết bị đã nhận IP.

```
Router# show ip dhcp pool
```

- Kiểm tra số lượng IP còn trống trong pool.

**Kiểm tra trên Client 

```
ipconfig /renew
ipconfig /all
```

- Nếu client nhận được IP từ `192.168.1.11` trở đi, DHCP đã hoạt động đúng.

---
## Model 2: Router as a DHCP Relay agent.

**Bước 1: Cấu hình IP cho interface kết nối LAN**

```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
```

**Bước 2: Kích hoạt DHCP Relay Agent trên interface LAN**

`ip helper-address` **chuyển tiếp** các gói tin DHCP (UDP port 67 & 68) từ client đến DHCP Server `10.0.0.2`.

```
Router(config-if)# ip helper-address 10.0.0.2
```

**Cấu hình trên DHCP Server (nếu cần)**

Trên DHCP Server, bạn cần đảm bảo rằng DHCP Pool có thể cấp phát địa chỉ cho subnet `192.168.1.0/24`:

```
dhcp pool NET192
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
```

**Mô tả:**

- DHCP Server cấp phát IP trong `192.168.1.0/24`.
    
- Gateway mặc định là `192.168.1.1`.
    
- DNS sử dụng `8.8.8.8`.

**Bước 3: Kiểm tra cấu hình**

Kiểm tra trên Router DHCP Relay Agent

```
Router# show ip interface GigabitEthernet0/0 | include Helper
  Helper address is 10.0.0.2
```

- Nếu thấy **Helper address is 10.0.0.2**, nghĩa là router đang relay DHCP.

**Kiểm tra trên Client (Windows)**

Dùng lệnh kiểm tra DHCP:

```
ipconfig /renew
ipconfig /all
```

- Nếu client nhận được IP từ DHCP Server `10.0.0.2`, cấu hình đã thành công.

---
# Cấu hình NAT

## Các loại NAT

### 1. **Static NAT (NAT tĩnh)**

- Ánh xạ **1-1** giữa IP nội bộ và IP công cộng.
    
- Mỗi thiết bị nội bộ có một IP công cộng riêng cố định.
    
- ✅ Dễ quản lý, nhưng tốn nhiều địa chỉ công cộng.

### 2. **Dynamic NAT (NAT động)**

- Một dải IP công cộng được gán **ngẫu nhiên** cho các thiết bị nội bộ khi truy cập Internet.
    
- Khi hết IP công cộng, thiết bị mới sẽ phải chờ.
    
- ➕ Hiệu quả hơn static NAT, nhưng vẫn cần nhiều IP công cộng.

### 3. **PAT (Port Address Translation) / NAT Overload**

- Nhiều thiết bị nội bộ dùng **cùng một IP công cộng**, nhưng phân biệt nhau bằng **số port**.
    
- Đây là loại NAT phổ biến nhất hiện nay.
    
- ➕ Hiệu quả cao, tiết kiệm IP công cộng.

**Case 1**: Tất cả các thiết bị trong local network sài chung 1 hoặc nhiều public IPv4 address để truy cập internet. (Cấu hình PAT (NAT Overload))

```
// Cấu hình ACL để chọn các địa chỉ IP private từ mạng 192.168.1.0/24 để NAT
// Chỉ các thiết bị trong dải IP này mới được phép NAT ra Internet.
Router(config)# access-list [1] permit 192.168.1.0 0.0.0.255

// Ánh xạ các địa chỉ IP private được xác định trong ACL `1`.
// Sử dụng địa chỉ IP của cổng WAN (GigabitEthernet0/1) làm địa chỉ public.
// overload: Cho phép nhiều thiết bị cùng dùng 1 IP public, phân biệt bằng port.
// Tất cả các ip trong access-list sẽ đi ra khỏi cổng gig0/1
Router(config)# ip nat inside source list [1] interface GigabitEthernet0/1 overload

// --- Chỉ định inside interface cho NAT (mạng LAN) ---
Router(config)# interface GigabitEthernet0/0 (nếu có vlan thì là interface Vlan10)
Router(config-if)# ip nat inside
Router(config-if)# exit

// --- Chỉ định outside interface cho NAT (mạng WAN) ---
Router(config)# interface GigabitEthernet0/1
Router(config-if)# ip nat outside
Router(config-if)# exit
```

**Kiểm tra**

```
show ip nat trans
```

**Case 2**: Các user ngoài internet muốn truy cập vào server nội bộ với IP public (địa chỉ IP của server là tĩnh - cố định).

```
// Ánh xạ địa chi IP private (IP nội bộ của server) thành IP public (IP này được các user bên ngoài internet dùng để truy cập server)
Router(config)# ip nat inside source static 192.168.1.100 203.0.113.100

// --- Chỉ định inside/outside interface cho NAT
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip nat inside
Router(config-if)# exit
Router(config)# interface GigabitEthernet0/1
Router(config-if)# ip nat outside
Router(config-if)# exit
```

---
# interVLAN

## Multilayer Switch Inter-VLAN Routing

![[Pasted image 20260317161335.png]]

**Bước 1: Tạo VLAN trên các Switch Layer 2

🔹 **VLAN nên được tạo trên Switch Layer 2**, vì Switch Layer 2 **chịu trách nhiệm phân chia VLAN** và gán các cổng vào VLAN.  
🔹 **Switch Layer 3 chỉ cần tạo interface VLAN (SVI) để định tuyến giữa các VLAN**.

```
Switch(config)# vlan [VLAN_ID]
Switch(config-vlan)# name [Tên_VLAN]
Switch(config-vlan)# exit
```

**Cisco IOS hỗ trợ tạo nhiều VLAN mà không cần thoát ra mỗi lần**.

```
SW2(config)# vlan 10
SW2(config-vlan)# vlan 20
SW2(config-vlan)# vlan 30
SW2(config-vlan)# exit
```

**Bước 2: Cấu hình cổng ở chế độ Access Mode (trên switch layer 2)**

🔹 **Access Mode** là chế độ của cổng switch **dùng để kết nối với thiết bị đầu cuối** như **PC, Laptop, Máy in...**

🔹 Khi một cổng ở chế độ **Access Mode**, nó **chỉ thuộc về một VLAN duy nhất** và **chỉ truyền dữ liệu của VLAN đó**.

🔹 Cổng **Access Mode không thể truyền nhiều VLAN trên cùng một cổng**.

🔹 Mặc định, cổng switch có thể ở chế độ **dynamic** (có thể tự động chuyển sang `trunk` nếu cần).

👉 **Tóm lại**: Nếu một thiết bị như PC hoặc máy in kết nối vào switch, thì cổng đó **nên được cấu hình ở Access Mode** để chỉ nhận dữ liệu từ một VLAN nhất định. 🚀

```
Switch(config)# interface range f0/1 - 12
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

- `interface range`: truy cập vào nhiều cổng cùng một lúc thay vì riêng lẻ.
- `switchport access vlan 10`: Gán các cổng đã chọn (f0/1 - f0/12) vào VLAN 10.


**Bước 3: Cấu hình trunk giữa Switch Layer 2 và Layer 3

🔹 **Trunk Mode** là chế độ của cổng switch **dùng để kết nối với switch, router hoặc firewall** nhằm **truyền dữ liệu của nhiều VLAN qua một đường truyền duy nhất**.

🔹 **Khác với Access Mode**, cổng Trunk **không bị giới hạn ở một VLAN duy nhất** mà có thể **gửi và nhận dữ liệu của nhiều VLAN cùng lúc**.

🔹 **Trunk Mode** thường được dùng để **kết nối giữa các switch với nhau hoặc giữa switch và router** để đảm bảo nhiều VLAN có thể giao tiếp.

👉 **Tóm lại**: Nếu bạn muốn nhiều VLAN có thể truyền dữ liệu qua một cổng duy nhất, hãy cấu hình nó ở **Trunk Mode**. 🚀

Trên mỗi Switch Layer 2, bạn cần tạo VLAN và gán cổng vào VLAN.

```
Switch(config)# interface GigabitEthernet1/0/48
Switch(config-if)# switchport mode trunk

Switch(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

- `Switch(config-if)# switchport trunk allowed vlan 10,20,30,40`: Chỉ cho phép **các VLAN 10, 20, 30, 40** truyền dữ liệu qua cổng `GigabitEthernet1/0/48`. Nếu không có lệnh này, mặc định **tất cả các VLAN sẽ đi qua Trunk**. (dùng hoặc không cũng được)

**Bước 4: Tạo Interface VLAN trên Switch Layer 3 để định tuyến giữa VLANs

SVI (**Switched Virtual Interface**) là một **interface logic** trên **Switch Layer 3**, đại diện cho một VLAN, SVI đóng vai trò Default Gateway giúp các VLAN có thể giao tiếp với nhau. 

Trước tiên phải tạo tất cả VLAN đang có và quản lý trên switch layer 3 để thực hiện **Inter-VLAN Routing**: nếu vlan 10 ở switch0 muốn giao tiếp với vlan 20 ở switch1 thì trên switch layer 3 phải có sẵn vlan 10 và vlan 20. 

Trên **Switch Layer 3**, bạn cần tạo **SVI (Switched Virtual Interface)** cho từng VLAN:

```
Switch_L3(config)# vlan 10
Switch_L3(config-vlan)# name VLAN_10
Switch_L3(config-vlan)# exit

Switch_L3(config)# interface Vlan10
Switch_L3(config-if)# ip address 192.168.10.1 255.255.255.0
Switch_L3(config-if)# no shutdown
Switch_L3(config-if)# exit

Switch_L3# show ip interface brief // Kiểm tra lại
```

- Trong Cisco IOS, các VLAN Interface (SVI) được đặt theo dạng **"VlanX"**, trong đó `X` là số VLAN. Ví dụ: vlan 10 thì là `Vlan10`.

**Bước 5: Kích hoạt định tuyến giữa các VLAN**

```
Switch_L3(config)# ip routing
```

**Bước 6: Cấu hình trunk giữa Switch Layer 3 và Switch Layer 2**

Trên **Switch Layer 3**, cổng kết nối xuống các Switch Layer 2 phải ở **chế độ trunk**:

```
Switch_L3(config)# interface GigabitEthernet0/1
Switch_L3(config-if)# switchport mode trunk
Switch_L3(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch_L3(config-if)# exit
```

**Lưu ý:** nếu đã cấu hình `trunk` ở interface của Switch layer 2 thì không cần làm bước này.

**Bước 7: Kiểm tra cấu hình VLAN**

```
Switch_L3# show vlan brief
Switch_L3# show ip interface brief
Switch_L3# show interfaces trunk
Switch_L3# show ip route
```

- Kết quả hiển thị danh sách VLAN và các cổng đã được gán vào VLAN nào.
- Xác nhận cổng nào đang hoạt động ở chế độ Trunk.
- Hiển thị bảng định tuyến của Switch Layer 3.

---
## Định tuyến switch layer 3 tới router khác

**Bước 1:** Cấu hình cổng trên switch layer 3 

```
Switch(config)# interface GigabitEthernet1/0/48
Switch(config-if)# no switchport
Switch(config-if)# ip address 192.168.50.2 255.255.255.252
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

**`Switch(config-if)# no switchport`**: 
- Tắt chức năng switch layer 2 của cổng này, biến nó thành một cổng layer 3 (có thể routing).  
- Mặc định, cổng trên switch layer 3 hoạt động như một cổng switch (Layer 2), nhưng khi dùng `no switchport`, nó sẽ trở thành cổng IP (Layer 3).

**Bước 2:** Cấu hình cổng trên Router

```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.50.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

**Bước 3:** Đặt Default Route trên Switch Layer 3 để gửi các gói tin ra Internet qua Router.

```
Switch(config)# ip route 0.0.0.0 0.0.0.0 192.168.50.1
```

---
# Access Control List (ACL)

## Standard ACL

- Chỉ lọc dựa trên **địa chỉ IP nguồn**.
    
- Áp dụng trên router gần điểm **đích** (near destination).
    
- Sử dụng access-list-number từ **1 đến 99** hoặc **1300 đến 1999**.

**Bước 1:** Tạo ACL trên Router

```
// Define standard ACL rule
Router(config)# access-list [access-list-number] { deny | permit | remark } [source] [source-wildcard] [log]

// Dòng này nên có để đảm bảo ko bị chặn ngoài ý muốn (cơ chế Implicit Deny) - để ở cuối ACL
Router(config)# access-list [access-list-number] permit any

// Remove ACL
Router(config)# no access-list [access-list-number]
```

- `source`: Nếu muốn cho phép tất cả ip thì dùng từ khóa `all` 
- `log`: dùng lệnh `Router# show logging` để coi log

**Bước 2:** Áp dụng ACL vào interface đã chọn

```
Router(config)# interface g0/0

// Sử dụng ACL nào và theo kiểu inbound hay outbound
Router(config-if)# ip access-group [access-list-number] {in | out }
Router(config-if)# exit
```

**Bước 3:** Kiểm tra cấu hình ACL

```
Router# show access-lists
Router# show ip interface gig0/0/0 // Kiểm tra cổng có thiết lập inbound/ outbound chưa
```

---
## Extended ACL

- Lọc theo **địa chỉ nguồn, đích, giao thức, số cổng**.
    
- Áp dụng trên router gần điểm **gửi đi** (near source).
    
- Sử dụng số từ **100 đến 199** hoặc **2000 đến 2699**.

**Bước 1:** Tạo ACL trên Router

```
// Define extended ACL rule
Router(config)# access-list [access-list-number] { deny | permit | remark } {ip | tcp | udp | icmp | ...} [source] [source-wildcard] [Operator operand] [port port-number or name] [destination] [destination-wildcard] [Operator operand] [port port-number or name] [established] [log]

// Dòng này nên có để đảm bảo ko bị chặn ngoài ý muốn (cơ chế Implicit Deny) - để ở cuối ACL
Router(config)# access-list [access-list-number] permit [protocol] any any
```

- `access-list-number`: 100-1299
- `Operator`: toán tử so sánh: lt (less than), gt (greater than), eq (equal)
- `tcp`: kiểm soát lưu lượng thuộc giao thức TCP.
- `port`: với FTP là `20 (source), 21 (des)`  SSH là `22 (des)`, Telnet là `23 (des)`, HTTP là `80 (des)`, HTTPS là `**443 (des)**`
- `log`: dùng lệnh `Router# show logging` để coi log

**Bước 2:** Áp dụng vào ACL vào interface đã chọn

```
Router(config)# interface g0/0

// Sử dụng ACL nào và theo kiểu inbound hay outbound
Router(config-if)# ip access-group [access-list-number] {in | out }
Router(config-if)# exit
```

**Bước 3:** Kiểm tra cấu hình ACL

```
Router# show access-lists
Router# show ip interface gig0/0/0 // Kiểm tra cổng có thiết lập inbound/outbound chưa
```

---
## Sử dụng host - any

🔹 **Từ khóa `host` thay thế cho Wildcard Mask `0.0.0.0`**
⮕ Khi bạn muốn áp dụng ACL chỉ cho một địa chỉ IP duy nhất.

**Ví dụ**: Chặn đúng một máy tính có IP **192.168.1.10** gửi dữ liệu:

```
Router(config)# access-list 10 deny host 192.168.1.10
```

⮕ **Tương đương với:**

```
Router(config)# access-list 10 deny 192.168.1.10 0.0.0.0
```

🔹 **Từ khóa `any` thay thế cho `0.0.0.0 255.255.255.255`**  
⮕ Khi bạn muốn áp dụng ACL cho **tất cả các địa chỉ IP**.

**Ví dụ**: Cho phép tất cả lưu lượng đi qua:

```
Router(config)# access-list 10 permit any
```

⮕ Tương đương với:

```
Router(config)# access-list 10 permit 0.0.0.0 255.255.255.255
```

---
## ACL Troubleshoot

- Thứ tự các dòng lệnh ACL không chính xác.
- ACL được áp dụng sai hướng (in/out) trên giao diện.
- ACL được áp dụng sai interface cần config.
- ACL được áp dụng sai router cần config.
- Địa chỉ IP hoặc cổng hoặc giao thức trong ACL không chính xác.
- ACL bị thiếu dòng lệnh "deny/permit any any" ở cuối.

---
## Wildcard mask

**Ví dụ:**
ip1 = 192.168.1.0, ip2 = 192.168.2.0, wildcard mask = 0.0.255.255 ==> khớp
 vì bit 0 của wildcard mask sẽ so sánh phải khớp giữa 2 bit của 2 ip cùng vị trí
 bit 1 của wildcard mask sẽ so sánh không cần khớp giữa 2 bit của 2 ip cùng vị trí.