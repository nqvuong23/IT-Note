# System Management with Windows Server 2025
## Module 1: Overview

**Windows Server là gì?**
- là hệ điều hành (OS) của Microsoft, được thiết kế riêng để chạy trên server (máy chủ) chứ không phải máy tính cá nhân như Windows 10/11 (Windows Client).
- Điểm khác với Window thông thường (window client): Không tối ưu cho GUI, user experience --> tối ưu cho bảo mật, khả năng quản lý nhiều máy client cùng lúc. 
- Các vai trò: AD DS, DNS/DHCP/File server, IIS (web server), Hyper-V (ảo hóa), Certificate Services, ...
- Quản lý và làm việc thông qua: Server Manager, PowerShell, Remote Desktop. Có phiên bản Desktop Experience (dùng GUI) và phiên bản Server Core (Không GUI, chủ yếu PowerShell).
- Trong hạ tầng doanh nghiệp truyền thống (Enterprise), đa số các máy tính ở các phòng ban nội bộ (nhân sự, kế toán, ...) đang sử dụng hệ điều hành Window (máy client), việc quản lý toàn bộ vô cùng khó khăn (quản lý user, phân quyền, ...) --> Đây là nơi sức mạnh của AD (Windows Server) phát huy. 
- Đối với dịch vụ cloud, các server hosting các application/web, ... thì Linux đang thống trị và áp đảo vì sự tiện lợi, chi phí thấp (mã nguồn mở, chi phí license thấp hơn (nếu dùng chuẩn Linux Enterprise) so với Window Server), tối ưu performance hơn.
- Use cases: Quản lý máy tính (window os), user, phân giải tên miền nội bộ (dns server), cấp IP tự động cho các máy tính/thiết bị nội bộ (DHCP server), lưu trữ và chia sẻ file nội bộ (thay cho NAS/Sambe --> File Server, Distributed File System - DFS), hosting web/app vẫn dùng hệ thống legacy (IIS), ảo hóa (Hyper-V), cấp chứng chỉ số nội bộ (PKI, AD Certificate Services), Database doanh nghiệp (SQL Server), Remote access cho các nhân viên vào máy trạm ảo (Remote Desktop Services - RDS), backup/restore và failover hệ thống (Failover Clustering, storage spaces).

**Windows Server Licensing**:
- License cho server (core license): tính theo mô hình per-core, nghĩa là mọi core CPU vật lý trên server phải được cấp phép. Ví dụ: Server 2 CPU, mỗi CPU 32 core cần 64 core license. Core license được bán theo gói 2-core hoặc 16-core
- License cho user hoặc thiết bị được truy cập vào server (Client Access License - CAL): cho phép một người dùng hoặc một thiết bị truy cập máy chủ, tách rời với license core. Bắt buộc với cả bản Standard và Datacenter. Ví dụ: Nếu ta có server AD/File Server và 50 nhân viên trong công ty cần đăng nhập/truy cập, ta cần mua 50 CAL. Lưu ý: CAL tính theo toàn bộ hệ thống, không tính riêng lẻ theo từng server. Ví dụ: 10 user truy cập vào 5 máy chủ chỉ cần 10 CAL chứ không phải 50 CAL. Có 2 loại CAL: 
	- User CAL: gắn theo người, dùng khi nhân viên dùng nhiều thiết bị (laptop + điện thoại + máy tính bàn)
	- Device CAL: gắn theo thiết bị, dùng khi nhiều user dùng chung 1 máy (ví dụ: ca kíp nhà máy, quầy lễ tân)

**Windows Server 2025 Edition:**
- Datacenter: dùng cho môi trường ảo hóa cao, datacenter. Không giới hạn ảo hóa khi license tính theo core vật lý, chạy bao nhiêu VM cũng được trên 1 host (windows server). Mở toàn bộ tính năng.
- Standard: dùng cho môi trường ít/không ảo hóa. Chỉ cho phép tạo miễn phí 2 OSE (Operating System Environment) hoặc 2 Hyper-V container khi license tính theo core vật lý. Muốn thêm phải mua tiếp license.

**Roles & Features**: 
- thay vì cài từng service riêng lẻ như bên Linux (`apt install bind9`, `apt install samba`...), Windows Server đóng gói sẵn các chức năng thành Roles và Features, bạn bật/tắt qua Server Manager hoặc PowerShell. Nguyên tắc: Role = server làm gì, Feature = server có khả năng gì thêm.

| #                       | Role                                                                                         | Feature                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Định nghĩa              | Chức năng **chính**, biến server thành một loại máy chủ cụ thể (VD: DNS Server, File Server) | Chức năng **hỗ trợ/bổ sung**, không tự đứng độc lập mà thường đi kèm hoặc hỗ trợ cho Role      |
| Ví dụ Linux tương đương | Giống việc bạn cài `bind9` (DNS) hay `openldap` (AD) — cả gói dịch vụ                        | Giống việc cài `htop`, `net-tools`, thư viện hỗ trợ                                            |
| Ví dụ thực tế           | Active Directory Domain Services, DNS Server, DHCP Server, IIS                               | .NET Framework, BitLocker Drive Encryption, Telnet Client, Windows Backup, Failover Clustering |
- Cách quản lý Roles & Feature: 
	- Qua GUI: Server Manager → Add Roles and Features Wizard → chọn server đích → chọn Role/Feature → cài đặt.
	- Qua PowerShell: `Get-WindowsFeature`, `Install-WindowsFeature`
- Các Roles phổ biến: AD DS, DNS/DHCP Server, file and storage service, IIS, Hyper-V, Remote Desktop Service, AD CS, WSUS, ...
- Các Feature phổ biến: BitLocker Drive Encryption, Windows Server Backup, Group Policy Management, SNMP Service, ...

**Server Manager**: 
- là 1 built-in tool quản trị trung tâm trong WS 2025, giúp cài đặt, cấu hình, quản lý và giám sát role, feature, server và config local và remote servers từ một màn hình duy nhất.
- Chức năng: Add/Remove Role and Feature, quản lý nhiều remote server, health check bằng dashboard theo từng role/server, local server overview, tools menu.
- Giao diện: dashboard (tổng quan), local server (thông tin và cấu hình của chính server đang đăng nhập), all servers (danh sách các server đang được quản lý), từng mục role đã cài - mỗi mục có tab hiển thị thông tin liên quan (events, services, performance)

**Window Admin Center:**
- là công cụ quản trị hiện đại dựa trên trình duyệt web miễn phí của Microsoft, thay thế dần cho các MMC snap-in truyền thống (Server Manager, Hyper-V Manager, Failover Cluster Manager...)
- Giúp quản lý các máy chủ Windows Server từ xa một cách trực quan và dễ dàng.
- Cài nó trên một máy quản trị --> truy cập qua browser để quản lý nhiều server/cluster/VM từ một giao diện tập trung, không cần RDP vào từng máy
- Doanh nghiệp vừa/nhỏ, ít server: nhiều sysadmin vẫn quen RDP + Server Manager/MMC truyền thống hoặc PowerShell trực tiếp, vì đã dùng quen hàng chục năm.
- Doanh nghiệp có nhiều server, dùng Server Core, hoặc có hạ tầng Hyper-V/Failover Cluster/S2D: WAC được dùng phổ biến hơn nhiều, vì nó tổng hợp thông tin nhiều máy vào một chỗ, tiện hơn hẳn so với việc RDP từng máy.
- Microsoft đang đẩy mạnh nó làm công cụ quản trị chính thức — nhiều MMC console cũ (Server Manager cổ điển) đang dần bị deprecate, WAC là hướng đi tương lai.
- Về mặt chức năng chính, WAC dùng để:
	- Quản lý server roles/features, services, event logs, registry
	- Quản lý Hyper-V (VM, virtual switch...)
	- Quản lý Failover Cluster, Storage Spaces Direct
	- Quản lý update (WSUS thay thế một phần), certificates
	- Tích hợp Azure: backup, update management, monitoring, site recovery qua Arc

**SID (Security Identifier)**: trong ngữ cảnh window server, Nó là Một chuỗi ký tự ký hiệu cấu trúc (ví dụ: `S-1-5-21-...`) dùng để định danh bảo mật duy nhất cho user/group/computer/domain trong mô hình bảo mật của Windows (gần giống UID/GID của Linux).

---
## Module 2: Active Directory

**Active Directory:**
- là dịch vụ thư mục (directory service) của Microsoft, dùng để lưu trữ và quản lý tập trung thông tin về người dùng, máy tính, nhóm, chính sách bảo mật... trong một mạng doanh nghiệp.
- **Active Directory Domain Services:** là một role cụ thể trên Windows Server để triển khai dịch vụ này, là một cơ sở dữ liệu phân cấp (dùng engine ESE) lưu object như:
	- User accounts, Computer accounts
	- Groups (Security group, Distribution group)
	- Organizational Units (OU)
	- Group Policy Objects (GPO)
	- Printers, Shared folders...
- Vì sao doanh nghiệp cần AD: Không có AD, mỗi máy tính quản lý user/password riêng lẻ (local account) → không đồng bộ, không quản lý tập trung được. Có AD thì:
	- 1 tài khoản đăng nhập được vào mọi máy trong domain (Single Sign-On nội bộ)
	- Áp chính sách bảo mật hàng loạt qua **Group Policy** (VD: bắt buộc độ dài password, khóa màn hình sau X phút, cấm USB...)
	- Phân quyền tài nguyên tập trung (file server, printer...)

**Domain:** 
- Là đơn vị quản lý cơ bản — một nhóm object dùng chung 1 database, 1 chính sách bảo mật. 
- là một phạm vi quản trị logic trong Active Directory, nơi các máy tính, người dùng, nhóm và các tài nguyên mạng được quản lý tập trung bởi một hoặc nhiều Domain Controller.
- Ví dụ: Giả sử một công ty có domain `company.local`, trong domain này có:
```
company.local
│
├── Users
│   ├── NguyenVanA
│   ├── NguyenVanB
│   └── TranVanC
│
├── Computers
│   ├── PC-01
│   ├── PC-02
│   └── PC-03
│
└── Servers
    ├── FILE01
    └── WEB01
```
- Các đối tượng trên thuộc cùng một domain và được quản lý thông qua Active Directory Domain Services (AD DS).

**Domain Controller (DC)**: Là windows server chạy role AD DS và cung cấp dịch vụ cho domain, giữ bản sao (replica) của database domain và xử lý xác thực (authentication) qua giao thức Kerberos, chịu trách nhiệm xác thực, quản lý và cung cấp dịch vụ cho domain. Một domain nên có ít nhất 2 DC để dự phòng (redundancy).

**Tree**: tập hợp các domain có chung namespace DNS liên tục. Khi có nhiều domain có quan hệ với nhau theo cấu trúc phân cấp DNS, chúng có thể tạo thành một Domain Tree.
```
example.com
│
├── vn.example.com
│   ├── hcm.vn.example.com
│   └── hanoi.vn.example.com
│
└── us.example.com
    ├── ny.us.example.com
    └── la.us.example.com
```

**Forest:** đơn vị bảo mật lớn nhất trong AD, có thể chứa nhiều tree/domain (là tập hợp một hoặc nhiều domain tree trong Active Directory), dùng chung schema và Global Catalog. Forest là ranh giới tin cậy (trust boundary) mặc định. Nhớ nhanh:
```
Forest
  └── Tree
       └── Domain
            └── OU
                 └── User / Computer
```

**Organizational Unit (OU)**: Là "thư mục con" dùng để tổ chức và quản lý object theo cấu trúc (phòng ban, chi nhánh...) và để áp GPO có mục tiêu cụ thể. Khác với Group — OU dùng để tổ chức, quản lý object, áp dụng Group Policy (GPO), delegate administration và phân quyền quản trị theo từng phòng ban. Còn Group dùng để gán quyền.
```
company.com
├── OU: IT
│   ├── User: An
│   └── Computer: PC-01
│
├── OU: HR
│   └── User: Bình
│
└── OU: Finance
    └── User: Cường
```

**Schema**: Là "bản thiết kế" định nghĩa loại object nào tồn tại được trong AD và mỗi object được phép có những thuộc tính nào, thuộc tính có kiểu dữ liệu gì. Toàn forest dùng chung 1 schema.

**Global Catalog (GC)**  
Là một dịch vụ trên DC chứa thông tin về các object trong toàn forest, nhưng ở dạng partial attribute set. DC được đánh dấu là GC sẽ giữ bản sao rút gọn của mọi object trong toàn forest (không chỉ domain của nó) — dùng để tìm kiếm nhanh xuyên domain. Nói đơn giản: GC giống như một index/danh mục tìm kiếm toàn forest.

**FSMO Roles (Flexible Single Master Operations)**  
AD dùng mô hình multi-master (mọi DC đều ghi được), nhưng có 5 vai trò đặc biệt chỉ 1 DC giữ tại 1 thời điểm để tránh xung đột: Schema Master, Domain Naming Master (cấp forest); RID Master, PDC Emulator, Infrastructure Master (cấp domain) --> Một số tác vụ AD cần có một DC chịu trách nhiệm chính, thay vì để tất cả DC cùng thực hiện.
```
FOREST
├── Schema Master         # Thay đổi schema
└── Domain Naming Master  # Thêm/xóa domain

DOMAIN
├── RID Master            # Phân phối RID pool
├── PDC Emulator          # Password, time, authentication-related operations
└── Infrastructure Master # Cross-domain object references
```

**Replication**  
Các DC đồng bộ dữ liệu với nhau qua giao thức riêng, dùng **Sites** (dựa trên subnet mạng) để tối ưu lưu lượng replication giữa các văn phòng/chi nhánh.

**Site**: là một khái niệm về physical/network topology, không phải organizational structure. Dùng để ánh xạ cấu trúc mạng vật lý (physical network topology) vào AD, giúp AD biết máy nào ở "gần" máy nào về mặt mạng — từ đó tối ưu 2 việc: replication giữa các DC và client tìm DC gần nhất để đăng nhập. Nói dễ hiểu: Site đại diện cho một khu vực mạng có kết nối nhanh, băng thông cao, độ trễ thấp (thường là 1 văn phòng, 1 chi nhánh, 1 datacenter) — được định nghĩa bằng cách gán các subnet IP vào Site đó.
Giả sử công ty có 2 chi nhánh: Hà Nội và TP.HCM, mỗi nơi có 1 DC, nối với nhau qua đường truyền WAN (chậm, tốn phí băng thông). Nếu không cấu hình Site:
- AD coi tất cả DC như ở chung 1 mạng LAN → replication giữa 2 DC sẽ diễn ra liên tục, không kiểm soát, tốn băng thông WAN
- Một máy client ở HN có thể bị chỉ định đăng nhập (authenticate) vào DC ở HCM qua đường truyền chậm → chậm logon, chậm áp GPO
- Ví dụ về Authentication gần user: user ở HCM thay vì `PC-HCM -> WAn -> DC-Hanoi` sẽ `PC-HCM -> DC-HCM`

**Trust**  
Quan hệ tin cậy giữa 2 domain/forest, cho phép user ở domain A truy cập tài nguyên domain B

**DNS**  
AD **phụ thuộc hoàn toàn vào DNS** — client dùng DNS để tìm DC (qua SRV record), giúp DC tìm DC khác, giúp các dịch vụ AD hoạt động. Thường AD-integrated DNS được tích hợp luôn vào AD DS.

**Object:** là một thực thể được lưu trong Active Directory. Ví dụ: User, Computer, Group, Printer, OU.

**Attribute:** thông tin mô tả object

**Group:** là một object trong Active Directory dùng để gom nhiều user hoặc computer lại, chủ yếu để quản lý quyền và chính sách dễ dàng hơn. Khác với OU - Group chủ yếu để gom thành viên và cấp quyền

**DSRM (Directory Services Restore Mode)**:
- Chế độ khôi phục đặc biệt của WS Domain Controller
- Nó dùng khi bạn cần thực hiện các thao tác recovery/maintenance đối với Active Directory database.

**NetBIOS domain name:**
- Nó là **tên miền theo kiểu cũ của Windows/NetBIOS**, được dùng để tương thích với các hệ thống và ứng dụng Windows cũ (legacy).
- Khi tạo AD domain `corp.example.com` --> Window đề xuất NetBIOS domain name là `CORP`
- Ta sẽ thường gặp nó dưới dạng `CORP\username`


SRV record
AD user and computer
AD site and service
workgroup
ntds
WinRE
LDAP
Kerberos
34. Config many Global Catalog running parallely
35. Config many DNS server running parallely
36. Create New Forest
37. Join Windows 11 Client to Domain
38. AD Users and Computers Basics
39. Create Users / Groups / OUs
40. Password Policies
41. Fine-Grained Password Policies
42. Additional Domain Controller

43. Transfer FSMO Roles
44. Seize FSMO Roles
45. Global Catalog Explained
46. Sites and Services
47. Active Directory Backup
48. Active Directory Restore
49. DSRM Recovery
50. User Account/Group/Computer Account management
51. Config User Account Lockout 
52. Build OU structure & Delegate system management
53. Local Users and Groups Management

---
## Module 5: DNS + DHCP

51. DNS Basics for Beginners
52. DNS Zone, DNS recored
53. Config DNS Round Robin
54. Các cơ chế phân giải tên miền: Root hint, forwarder, conditional Forwarder
55. DNS Zone Transfer
56. Load balancing and failover for dns
57. Install DNS Server
58. Forward Lookup Zones
59. Reverse Lookup Zones
60. Conditional Forwarders
61. DNS Troubleshooting
62. DHCP server role/scope/option/reservation
63. Authorize dhcp server
64. DHCP replay agent
65. DHCP failover clustering
66. DHCP Basics
67. Install DHCP Server
68. DHCP Scopes
69. DHCP Reservations
70. DHCP Failover

Forward lookup zone
Reverse lookup zone

## Module 6: Group Policy

62. What is Group Policy?
63. Group Policy Management Console
64. Create First GPO
65. Password Policy via GPO
66. Desktop Wallpaper Policy
67. USB Block Policy
68. Software Deployment via GPO
69. Printer Deployment via GPO
70. Login Scripts
71. Group Policy Troubleshooting
72. Config Policy/Folder Redirection/Software Installation/Script
73. Triển khai cài đặt và quản lý phần mềm bằng Group Policy
74. Service in Group Policy

## Module 7: File Services

72. Install File Server
73. Build File Management Structure & Data Access Permission
74. File Server Resource Manager (FSRM)
75. NTFS Permissions Explained
76. Share Permissions Explained
77. NTFS vs Share Permissions
78. Hidden Shares
79. Access-Based Enumeration
80. File Server Resource Manager
81. Quotas
82. File Screening
83. DFS Namespace
84. DFS Replication

## Module 8: Storage

NTFS (New Technology File System): là một **hệ thống tập tin (file system)** do Microsoft phát triển, được dùng mặc định trên các hệ điều hành Windows (từ Windows NT trở đi) để tổ chức và quản lý cách dữ liệu được lưu trữ trên ổ đĩa (HDD/SSD). File system quyết định cách dữ liệu được ghi, đọc, tổ chức thành file/folder trên thiết bị lưu trữ — NTFS là "luật chơi" đó cho Windows.

Các tính năng nổi bật của NTFS

|Tính năng|Giải thích|
|---|---|
|**Journaling**|Ghi log các thay đổi trước khi thực hiện → phục hồi dữ liệu tốt hơn nếu mất điện/crash đột ngột|
|**Phân quyền file (NTFS Permissions)**|Hỗ trợ ACL (Access Control List) chi tiết — quy định user/group nào được đọc/ghi/thực thi file nào|
|**Hỗ trợ file dung lượng lớn**|File tối đa lý thuyết ~16 EB (so với FAT32 chỉ 4GB/file)|
|**Mã hóa (EFS - Encrypting File System)**|Mã hóa file/folder ngay ở cấp file system|
|**Nén dữ liệu (Compression)**|Có thể nén file/folder để tiết kiệm dung lượng|
|**Disk Quota**|Giới hạn dung lượng lưu trữ cho từng user|
|**Hỗ trợ Symbolic Link, Hard Link**|Tương tự symlink trên Linux|

So sánh với các file system khác

| File system | Hệ điều hành chính | Giới hạn file size     | Ghi chú                                       |
| ----------- | ------------------ | ---------------------- | --------------------------------------------- |
| **NTFS**    | Windows            | ~16 EB (lý thuyết)     | Mặc định trên Windows hiện đại                |
| **FAT32**   | Đa nền tảng (cũ)   | 4 GB/file              | Tương thích rộng, dùng cho USB nhỏ            |
| **exFAT**   | Đa nền tảng        | Không giới hạn thực tế | Thay thế FAT32 cho USB/thẻ nhớ dung lượng lớn |
| **ext4**    | Linux              | ~16 TB                 | File system phổ biến trên Linux               |
| **APFS**    | macOS              | Rất lớn                | File system hiện đại của Apple                |

83. iSCSI Target Server
84. iSCSI Initiator
85. MPIO Basics
86. Storage Replica
87. Storage Migration Service
88. Storage Spaces Direct Introduction and Storage Pools
89. Disk Management
90. Storage Spaces
## Module 9: Virtualization

89. Hyper-V Installation
90. Create Virtual Switch
91. Create First VM
92. Dynamic Memory
93. Checkpoints Explained
94. Live Migration
95. Storage Migration
96. Hyper-V Replica
97. Hyper-V Extended Replica
98. Nested Virtualization
99. Hyper-V Best Practices

## Module 10: High Availability

100. Failover Clustering Introduction
101. Cluster Validation
102. Create Hyper-V Cluster
103. Cluster Shared Volumes
104. Live Migration in Cluster
105. Cluster Troubleshooting

## Module 11: Remote Access & RDS & Network Policy Server (RADIUS)

106. Install RDS
107. Session Host
108. Connection Broker
109. Licensing Server
110. RD Web Access
111. User Profile Disks
112. RDS Troubleshooting
113. Remote access
114. Implement VPN client-to-siteway/site-to-site/sstp
115. Install and config network policy server
116. config radius client & server
117. Enable Remote Desktop and Config Remote Management
## Module 12: Security

113. Windows Defender for Server
114. BitLocker
115. Windows Firewall Advanced Rules
116. Credential Guard
117. LAPS
118. JEA (Just Enough Administration)
119. Secure RDP
120. SMB Security Best Practices
121. Windows Firewall Configuration
## Module 13: Backup & Recovery

121. Windows Server Backup
122. System State Backup
123. Bare Metal Recovery
124. File Recovery
125. Hyper-V Backup
126. Active Directory Recovery

## Module 14: Monitoring & Troubleshooting & Modern Admin Tools

127. Event Logs Analysis
128. Performance Troubleshooting
129. DNS Troubleshooting
130. DHCP Troubleshooting
131. AD Replication Issues
132. GPO Troubleshooting
133. Network Troubleshooting Commands
134. Computer Management Tools
135. Services Management
136. Event Viewer Troubleshooting
137. Task Scheduler
138. Device Manager

139. Windows Admin Center Advanced Features
140. PowerShell Remoting
141. RSAT Tools
142. OpenSSH on Windows Server
143. Desired State Configuration Basics

144. Windows Update Management
145. Performance Monitor Basics
146. Resource Monitor

## Module 15: Important Server Roles and Features

139. Windows Deployment Services
140. Windows Server Update Services
141. Print Server (Print and Document Services)
142. Internet Information Services (IIS)
143. File Transfer Protocol (FTP) Server
144. Active Directory Certificate Services (AD CS)
145. Active Directory Federation Services (AD FS)
146. Active Directory Lightweight Directory Services (AD LDS)
147. Active Directory Rights Management Services (AD RMS)
148. Network Load Balancing (NLB)
149. IP Address Management (IPAM) Server

## MODULE 17: REAL-WORLD SCENARIOS

139. Build Complete Company Infrastructure Lab
140. New Employee Onboarding
141. File Access Troubleshooting
142. Password Reset Helpdesk Scenario
143. Domain Controller Failure Recovery
144. Ransomware Recovery Demo
145. GPO Not Applying Troubleshooting
146. DNS Issue Live Fix
147. Full Mock Interview Questions

## Module 18: Cài đặt, quản lý ảo hóa Hyper-V và các tính năng dự phòng

- Tổng quan về ảo hóa Hyper-V
- Cài Đặt Hyper-V
- Cấu hình lưu trữ trong Hyper-V
- Cấu hình mạng trong Hyper-V
- Cấu hình máy ảo trong Hyper-V
- Quản lý các máy ảo trong Hyper-V
- Các cấp độ khắc phục sự cố
- Lên kế hoạch triển khai các giải pháp khắc phục sự cố với máy ảo trong Hyper-V
- Tổng quan về Failover Clustering trong HyperV
- Thực thi và bảo trì Các máy ảo trong Hyper-V

## MODULE 19: Advanced AD

- AD RMS: introduction, install, bảo vệ tài liệu và email bằng AD RMS
- AD CS: phương pháp mã hóa dữ liệu, PKI (public key infrastructure)
- Các case using certificate trong môi trường doanh nghiệp
- cài đặt Certification authority (CA)
- tạo và quản lý certificate template
- cách thức mã hóa email và tài liệu bằng certificate
- backup and restore certificate
- cấu trúc AD DS
- Xây dựng mô hình nhiều domain, tree, forest
- cấu trúc AD DS Trusts Relationship
- xây dựng mô hình AD có nhiều site
- quản lý cơ chế đồng bộ AD Database
- Cài đặt Read only Domain controller và Read Only DNS server

---
# PowerShell Cheatsheet

> Quy ước trong tài liệu: `<...>` là giá trị bạn tự thay. Lệnh viết dạng đầy đủ tham số để copy–sửa–chạy ngay. Kiểm tra phiên bản: `$PSVersionTable.PSVersion` — Windows PowerShell 5.1 (`powershell.exe`) vs PowerShell 7+ (`pwsh.exe`).

---

## Overview

**Concept**:

- **PowerShell**: vừa là shell vừa là ngôn ngữ scripting, xử lý **object (.NET)** thay vì text thuần như CMD/Bash.
- **Cmdlet**: lệnh dựng sẵn viết bằng .NET, luôn theo dạng `Verb-Noun`, trả về object có cấu trúc.
- **Verb-Noun**: `Get-` (đọc), `Set-` (sửa), `New-` (tạo), `Remove-` (xóa), `Invoke-` (thực thi). Xem danh sách verb chuẩn: `Get-Verb`.
- **Object**: dữ liệu trả về có **Property** (thuộc tính) và **Method** (hành vi); dùng `Get-Member` để soi.
- **Pipeline `|`**: chuyển **object** từ lệnh trước sang lệnh sau (CMD chỉ chuyển text nên phải parse chuỗi).
- **Parameter**: tham số dạng `-Name <value>`; có thể positional (bỏ tên) hoặc named (ghi rõ tên, nên dùng trong script).
- **Alias**: tên rút gọn của cmdlet (`ls`, `dir`, `gci` → `Get-ChildItem`). Không nên dùng alias trong script production.
- **Provider**: bộ điều hợp cho phép truy cập kho dữ liệu (FileSystem, Registry, Certificate, Environment, Variable, Function) theo cùng một bộ lệnh.
- **PSDrive**: "ổ đĩa" do provider tạo ra: `C:`, `HKLM:`, `HKCU:`, `Env:`, `Cert:`, `Variable:`.
- **Variable**: `$var`, lưu object (không chỉ chuỗi); phạm vi (scope): Global / Script / Local / Private.
- **Environment variable**: biến môi trường của tiến trình hoặc hệ thống, truy cập qua `$env:<NAME>`.
- **Preference variable**: biến điều khiển hành vi của PowerShell (`$ErrorActionPreference`, `$VerbosePreference`, `$ConfirmPreference`).
- **Profile**: script tự chạy mỗi khi mở PowerShell, đường dẫn nằm trong `$PROFILE`.
- **CMD vs PowerShell**: CMD trả text → phải `findstr`/parse; PowerShell trả object → lọc trực tiếp theo property, tái sử dụng được trong pipeline.

**Discovery & Help**:

- Tìm lệnh theo từ khóa: `Get-Command -Name *service* -CommandType Cmdlet,Function`
- Liệt kê lệnh trong 1 module: `Get-Command -Module NetTCPIP`
- Xem trợ giúp đầy đủ: `Get-Help Get-Process -Full`
- Chỉ xem ví dụ thực tế: `Get-Help Get-Process -Examples`
- Xem chi tiết 1 tham số: `Get-Help Get-Process -Parameter Name`
- Mở help bản online: `Get-Help Get-Process -Online`
- Tải/cập nhật help offline: `Update-Help -Force -ErrorAction SilentlyContinue`
- Xem property & method của object: `Get-Process | Get-Member -MemberType Property,Method`
- Xem kiểu dữ liệu trả về: `(Get-Process).GetType().FullName`

**Alias**:

- Xem alias trỏ tới đâu: `Get-Alias -Name ls`
- Tìm alias của 1 cmdlet: `Get-Alias -Definition Get-ChildItem`
- Tạo alias tạm: `Set-Alias -Name np -Value notepad.exe`
- Tạo alias vĩnh viễn: thêm dòng `Set-Alias ...` vào file `$PROFILE`

**Provider & Drive**:

- Xem các provider có sẵn: `Get-PSProvider`
- Xem các drive: `Get-PSDrive -PSProvider FileSystem`
- Tạo drive ảo trỏ tới thư mục: `New-PSDrive -Name Proj -PSProvider FileSystem -Root "C:\Projects"`
- Map ổ mạng có lưu lại: `New-PSDrive -Name Z -PSProvider FileSystem -Root "\\server\share" -Persist -Credential $cred`
- Duyệt registry như thư mục: `Get-ChildItem -Path HKLM:\SOFTWARE`
- Gỡ drive: `Remove-PSDrive -Name Proj -Force`

**Variable & Environment**:

- Gán / đọc biến: `$name = "value"` ; `Write-Output $name`
- Liệt kê biến: `Get-Variable -Name *path* -Scope Global`
- Xóa biến: `Remove-Variable -Name name -Force`
- Ép kiểu: `[int]$n = "10"` ; `[datetime]$d = "2026-01-01"`
- Xem toàn bộ biến môi trường: `Get-ChildItem Env: | Sort-Object Name`
- Đặt biến môi trường cho phiên hiện tại: `$env:TEST = "hello"`
- Đặt vĩnh viễn (User/Machine): `[Environment]::SetEnvironmentVariable("TEST","hello","Machine")`
- Biến hay dùng: `$env:PATH`, `$env:USERNAME`, `$env:COMPUTERNAME`, `$env:USERDOMAIN`, `$env:TEMP`, `$env:USERPROFILE`

**Output & Format**:

- Xuất bảng gọn: `Get-Process | Format-Table Name, Id, CPU -AutoSize`
- Xuất dạng danh sách đầy đủ: `Get-Service -Name Spooler | Format-List *`
- Chọn cột và số dòng: `Get-Process | Select-Object Name, CPU -First 10`
- Mở cửa sổ lọc trực quan: `Get-Process | Out-GridView -Title "Processes" -PassThru`
- Ghi vào pipeline: `Write-Output "text"`
- In ra màn hình (không vào pipeline): `Write-Host "text" -ForegroundColor Green`
- Thông điệp verbose / warning: `Write-Verbose "msg" -Verbose` ; `Write-Warning "msg"`
- Xuất ra file: `Get-Process | Out-File -FilePath "C:\proc.txt" -Encoding utf8 -Append`
- Chặn output: `Get-Process | Out-Null`

**Error handling**:

- Xem lỗi gần nhất: `$Error[0] | Format-List * -Force`
- Xóa lịch sử lỗi: `$Error.Clear()`
- Try/catch/finally: `try { <lệnh> } catch { Write-Warning $_.Exception.Message } finally { <dọn dẹp> }`
- Ép lỗi thành exception để catch bắt được: `Get-Item "C:\x" -ErrorAction Stop`
- Bỏ qua lỗi, ghi vào biến: `Get-Item "C:\x" -ErrorAction SilentlyContinue -ErrorVariable e`
- Đặt mặc định cho cả phiên: `$ErrorActionPreference = "Stop"`
- Kiểm tra lệnh cuối thành công: `$?` (True/False)

---

## File and folder

**Concept**:

- **Absolute path / Relative path**: `C:\Logs\app.log` vs `.\app.log` (tính từ `Get-Location`).
- **Wildcard**: `*` (nhiều ký tự), `?` (một ký tự), `[a-c]` (tập ký tự) — dùng được với `-Path`, `-Filter`.
- **`-Path` vs `-LiteralPath`**: `-LiteralPath` không diễn giải wildcard, dùng khi tên file chứa `[ ]`.
- **`-Filter` vs `-Include`**: `-Filter` do provider xử lý nên **nhanh hơn nhiều**, nhưng chỉ nhận 1 mẫu; `-Include` cần đi kèm `-Recurse`.
- **Item vs ItemProperty**: Item là file/thư mục/registry key; ItemProperty là thuộc tính của item (attribute, registry value).
- **Attribute**: `ReadOnly`, `Hidden`, `System`, `Archive` — file ẩn/hệ thống cần `-Force` mới thấy.
- **Encoding**: `utf8`, `utf8BOM`, `ascii`, `unicode` — sai encoding là nguyên nhân chính gây lỗi tiếng Việt khi đọc/ghi file.
- **Link**: SymbolicLink (liên kết mềm), HardLink (cùng inode), Junction (liên kết thư mục nội bộ).
- **Location stack**: `Push-Location`/`Pop-Location` lưu tạm thư mục hiện tại để quay lại, thay vì nhớ đường dẫn cũ.

**Navigation**:

- Xem thư mục hiện tại: `Get-Location`
- Chuyển thư mục: `Set-Location -Path "C:\Windows\System32"`
- Quay về thư mục trước đó: `Set-Location -Path -`
- Liệt kê nội dung: `Get-ChildItem -Path "C:\Logs" -Filter "*.log" -Recurse -Force -File`
- Chỉ liệt kê thư mục: `Get-ChildItem -Path "C:\Data" -Directory -Depth 2`
- Lưu vị trí rồi chuyển: `Push-Location -Path "C:\Temp"`
- Quay lại vị trí đã lưu: `Pop-Location`

**Path**:

- Ghép đường dẫn an toàn: `Join-Path -Path "C:\Logs" -ChildPath "app.log"`
- Lấy thư mục cha: `Split-Path -Path "C:\Logs\app.log" -Parent`
- Lấy tên file: `Split-Path -Path "C:\Logs\app.log" -Leaf`
- Kiểm tra là đường dẫn tuyệt đối: `Split-Path -Path ".\a.txt" -IsAbsolute`
- Giải wildcard thành đường dẫn thật: `Resolve-Path -Path ".\data\*.csv"`
- Chuẩn hóa về đường dẫn provider: `Convert-Path -Path ".\data"`
- Kiểm tra tồn tại: `Test-Path -Path "C:\Logs\app.log" -PathType Leaf` (`-PathType Container` cho thư mục)

**File & directory**:

- Tạo thư mục: `New-Item -Path "C:\Temp\demo" -ItemType Directory -Force`
- Tạo file kèm nội dung: `New-Item -Path "C:\Temp\a.txt" -ItemType File -Value "hello" -Force`
- Tạo symbolic link: `New-Item -ItemType SymbolicLink -Path "C:\link" -Target "C:\real"`
- Copy (kể cả thư mục con): `Copy-Item -Path "C:\src\*" -Destination "D:\dst" -Recurse -Force`
- Di chuyển: `Move-Item -Path "C:\a.txt" -Destination "D:\backup\a.txt" -Force`
- Đổi tên: `Rename-Item -Path "C:\Temp\a.txt" -NewName "b.txt"`
- Xóa (không hỏi lại): `Remove-Item -Path "C:\Temp\demo" -Recurse -Force -Confirm:$false`
- Chạy thử trước khi xóa thật: `Remove-Item -Path "C:\Temp\*.tmp" -WhatIf`

**File metadata**:

- Xem thông tin 1 file: `Get-Item -Path "C:\Temp\a.txt" | Select-Object Name, Length, CreationTime, LastWriteTime`
- Lọc file lớn hơn 10MB: `Get-ChildItem "C:\Logs" -Recurse -File | Where-Object { $_.Length -gt 10MB }`
- Lọc file cũ hơn 30 ngày: `Get-ChildItem "C:\Logs" -Recurse -File | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-30) }`
- Tính tổng dung lượng thư mục: `Get-ChildItem "C:\Logs" -Recurse -File | Measure-Object -Property Length -Sum`
- Đếm file theo phần mở rộng: `Get-ChildItem "C:\Data" -Recurse -File | Group-Object Extension -NoElement | Sort-Object Count -Descending`
- Tính hash để so sánh file: `Get-FileHash -Path "C:\Temp\a.txt" -Algorithm SHA256`

**File attributes**:

- Xem thuộc tính: `Get-ItemProperty -Path "C:\Temp\a.txt" | Select-Object Name, Attributes`
- Đặt ReadOnly + Hidden: `Set-ItemProperty -Path "C:\Temp\a.txt" -Name Attributes -Value "ReadOnly,Hidden"`
- Bỏ ReadOnly: `Set-ItemProperty -Path "C:\Temp\a.txt" -Name IsReadOnly -Value $false`
- Sửa thời gian chỉnh sửa: `(Get-Item "C:\Temp\a.txt").LastWriteTime = Get-Date`

**File Handling**:

- Đọc toàn bộ file (mảng dòng): `Get-Content -Path "C:\Logs\app.log"`
- Đọc thành 1 chuỗi duy nhất: `Get-Content -Path "C:\config.json" -Raw`
- Đọc N dòng đầu / cuối: `Get-Content -Path "app.log" -TotalCount 20` ; `Get-Content -Path "app.log" -Tail 20`
- Theo dõi log realtime (như `tail -f`): `Get-Content -Path "app.log" -Tail 10 -Wait`
- Ghi đè nội dung: `Set-Content -Path "C:\a.txt" -Value "text" -Encoding utf8`
- Ghi nối thêm: `Add-Content -Path "C:\a.txt" -Value "dòng mới" -Encoding utf8`
- Ghi output của pipeline ra file: `Get-Process | Out-File -FilePath "C:\proc.txt" -Encoding utf8`
- Xóa nội dung nhưng giữ file: `Clear-Content -Path "C:\a.txt"`

---

## Data Handling

**Concept**:

- **Pipeline processing**: mỗi object đi qua từng cmdlet một; `ForEach-Object` xử lý từng phần tử, `foreach()` xử lý mảng đã nạp hết vào RAM.
- **Property**: "cột" dữ liệu của object; muốn lọc/sắp xếp phải biết tên property (dùng `Get-Member`).
- **Calculated property**: cột tự tạo `@{Name='MB'; Expression={$_.Length/1MB}}` dùng trong `Select-Object`/`Format-Table`.
- **`$_` (hoặc `$PSItem`)**: object hiện tại đang đi qua pipeline.
- **Comparison operator**: `-eq -ne -gt -ge -lt -le` (so sánh), `-like` (wildcard), `-match` (regex), `-contains`/`-in` (tập hợp), `-not`/`!`.
- **`-like` vs `-match`**: `-like "*.log"` dùng wildcard; `-match "\d{3}"` dùng regex và điền vào `$Matches`.
- **Serialization**: `ConvertTo-*`/`ConvertFrom-*` làm việc với **chuỗi trong bộ nhớ**; `Import-*`/`Export-*` làm việc trực tiếp với **file**.
- **Depth (JSON)**: độ sâu lồng nhau được chuyển đổi, mặc định 2 — object lồng sâu bị cắt nếu không tăng `-Depth`.
- **Hashtable `@{}` vs PSCustomObject `[PSCustomObject]@{}`**: hashtable là cặp key-value; PSCustomObject là object có property, dùng để xuất CSV/bảng.

**Filter & Select**:

- Lọc theo điều kiện (scriptblock): `Get-Process | Where-Object { $_.CPU -gt 100 -and $_.Name -like "chrome*" }`
- Lọc dạng rút gọn: `Get-Service | Where-Object Status -eq "Running"`
- Chọn cột: `Get-Process | Select-Object -Property Name, Id, CPU`
- Lấy N dòng đầu/cuối: `Get-Process | Select-Object -First 10` ; `-Last 5` ; `-Skip 5`
- Loại trùng lặp: `Get-Process | Select-Object Name -Unique`
- Lấy giá trị thô của 1 property: `Get-Process | Select-Object -ExpandProperty Name`
- Cột tính toán: `Get-Process | Select-Object Name, @{Name="MemMB"; Expression={[math]::Round($_.WS/1MB,2)}}`

**Sort, Group & Measure**:

- Sắp xếp: `Get-Process | Sort-Object -Property CPU -Descending`
- Sắp xếp nhiều cấp: `Get-ChildItem | Sort-Object -Property Extension, Length -Descending`
- Nhóm và đếm: `Get-Service | Group-Object -Property Status -NoElement`
- Nhóm giữ nguyên phần tử: `Get-ChildItem -Recurse -File | Group-Object Extension`
- Thống kê số học: `Get-ChildItem -File | Measure-Object -Property Length -Sum -Average -Maximum -Minimum`
- Đếm dòng/từ/ký tự trong file: `Get-Content "app.log" | Measure-Object -Line -Word -Character`
- Lặp qua từng phần tử: `Get-Service | ForEach-Object { "$($_.Name) = $($_.Status)" }`
- Lặp song song (PS7+): `1..10 | ForEach-Object -Parallel { Test-Connection "10.0.0.$_" -Count 1 } -ThrottleLimit 5`

**Text Handling**:

- Tìm chuỗi trong file: `Select-String -Path "C:\Logs\*.log" -Pattern "error" -CaseSensitive`
- Hiện thêm dòng ngữ cảnh: `Select-String -Path "app.log" -Pattern "fail" -Context 2,2`
- Dùng regex lấy mọi kết quả khớp: `Select-String -Path "data.txt" -Pattern "\d{3}-\d{4}" -AllMatches`
- Lọc ngược (dòng KHÔNG khớp): `Select-String -Path "app.log" -Pattern "debug" -NotMatch`
- Tìm trong pipeline: `Get-Process | Out-String -Stream | Select-String "chrome"`
- Tách chuỗi: `"a,b,c" -split ","` ; Ghép: `@("a","b") -join ","`
- Thay thế bằng regex: `"tel: 0123" -replace "\d+", "****"`

**CSV file**:

- Đọc CSV thành object: `Import-Csv -Path "users.csv" -Delimiter "," -Encoding utf8`
- Ghi object ra CSV: `Get-Process | Export-Csv -Path "proc.csv" -NoTypeInformation -Encoding utf8`
- Nối thêm vào CSV có sẵn: `$obj | Export-Csv -Path "proc.csv" -NoTypeInformation -Append`
- Chuyển object ↔ chuỗi CSV (không qua file): `ConvertTo-Csv -NoTypeInformation` ; `ConvertFrom-Csv`
- Đọc CSV không có header: `Import-Csv -Path "raw.csv" -Header "Name","Age","City"`

**JSON file**:

- Object → JSON: `Get-Process | Select-Object Name,Id | ConvertTo-Json -Depth 5`
- JSON → object: `Get-Content "config.json" -Raw | ConvertFrom-Json`
- Ghi JSON ra file: `$obj | ConvertTo-Json -Depth 10 | Set-Content -Path "out.json" -Encoding utf8`
- JSON 1 dòng (gọn): `$obj | ConvertTo-Json -Compress`

**XML & HTML file**:

- Truy vấn XML bằng XPath: `Select-Xml -Path "data.xml" -XPath "//book/title" | ForEach-Object { $_.Node.InnerText }`
- Nạp XML thành object: `[xml]$doc = Get-Content "data.xml" -Raw`
- Xuất báo cáo HTML: `Get-Service | ConvertTo-Html -Property Name,Status -Title "Services" | Out-File "report.html"`
- HTML có CSS tự chèn: `ConvertTo-Html -Head "<style>table{border-collapse:collapse}td{border:1px solid #ccc}</style>"`

**Archive / Compress**:

- Nén thư mục: `Compress-Archive -Path "C:\Logs\*" -DestinationPath "C:\logs.zip" -CompressionLevel Optimal -Force`
- Nén thêm vào zip có sẵn: `Compress-Archive -Path "C:\new\*" -DestinationPath "C:\logs.zip" -Update`
- Giải nén: `Expand-Archive -Path "C:\logs.zip" -DestinationPath "C:\Restore" -Force`

---

## User Management

**Concept**:

- **Local account vs Domain account**: tài khoản lưu trong SAM của máy (module `Microsoft.PowerShell.LocalAccounts`) vs lưu trên Domain Controller (module `ActiveDirectory`).
- **SID (Security Identifier)**: mã định danh duy nhất của user/group; Windows phân quyền theo SID chứ không theo tên.
- **Group**: tập hợp user để gán quyền một lần cho nhiều người; quyền nên gán cho group, không gán cho từng user.
- **Built-in account**: `Administrator`, `Guest`, `DefaultAccount`, `WDAGUtilityAccount` — có SID cố định, không xóa được.
- **Administrator vs Standard User**: khác nhau ở việc có nằm trong group `Administrators` hay không.
- **Profile**: thư mục dữ liệu riêng `C:\Users\<user>`, tạo ra ở lần đăng nhập đầu tiên (không tạo lúc `New-LocalUser`).
- **Password / SecureString**: mật khẩu luôn phải truyền dạng `SecureString`, không nhận chuỗi thường.
- **UAC**: cơ chế tách token — user admin vẫn chạy ở quyền thường cho tới khi "Run as administrator".

**Local user**:

- Liệt kê user: `Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordExpires`
- Xem chi tiết 1 user: `Get-LocalUser -Name "user1" | Format-List *`
- Tạo user (nhập pass an toàn): `New-LocalUser -Name "user1" -Password (Read-Host -AsSecureString "Password") -FullName "User One" -Description "Ghi chú"`
- Tạo user không hết hạn mật khẩu: `New-LocalUser -Name "svc01" -Password $sec -PasswordNeverExpires -AccountNeverExpires`
- Đổi mật khẩu: `Set-LocalUser -Name "user1" -Password (ConvertTo-SecureString "P@ssw0rd!" -AsPlainText -Force)`
- Đổi tên: `Rename-LocalUser -Name "user1" -NewName "user2"`
- Bật / tắt: `Enable-LocalUser -Name "user1"` ; `Disable-LocalUser -Name "user1"`
- Xóa: `Remove-LocalUser -Name "user1"`
- Lấy SID: `(Get-LocalUser -Name "user1").SID.Value`

**Local group**:

- Liệt kê group: `Get-LocalGroup | Select-Object Name, Description`
- Xem thành viên: `Get-LocalGroupMember -Group "Administrators"`
- Tạo group: `New-LocalGroup -Name "DevTeam" -Description "Nhóm dev"`
- Thêm thành viên: `Add-LocalGroupMember -Group "Administrators" -Member "user1","DOMAIN\user2"`
- Gỡ thành viên: `Remove-LocalGroupMember -Group "Administrators" -Member "user1"`
- Xóa group: `Remove-LocalGroup -Name "DevTeam"`

**Identity & quyền hiện tại**:

- Xem user đang chạy: `whoami /all` hoặc `[Security.Principal.WindowsIdentity]::GetCurrent().Name`
- Kiểm tra đang chạy với quyền admin: `([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)`
- Đổi SID ↔ tên: `(New-Object System.Security.Principal.SecurityIdentifier "S-1-5-32-544").Translate([System.Security.Principal.NTAccount])`
- Chạy lại session dưới quyền admin: `Start-Process powershell.exe -Verb RunAs`

---

## Process & Service Management

**Concept**:

- **Process**: một chương trình đang chạy, có không gian bộ nhớ riêng.
- **PID / Parent process**: mã số tiến trình; tiến trình cha sinh ra tiến trình con (`ParentProcessId`).
- **Thread**: luồng thực thi bên trong process; Handle: tham chiếu tới tài nguyên hệ thống (file, key, socket).
- **Working Set (WS)**: RAM vật lý process đang chiếm; `CPU` trong `Get-Process` là **tổng giây CPU đã dùng**, không phải % tức thời.
- **Priority**: mức ưu tiên lập lịch CPU (Idle → Normal → High → RealTime).
- **Service**: tiến trình chạy nền, khởi động cùng Windows, không có giao diện.
- **Startup type**: `Automatic`, `Automatic (Delayed Start)`, `Manual`, `Disabled`.
- **Service dependency**: dịch vụ A cần dịch vụ B chạy trước (`RequiredServices` / `DependentServices`).
- **Event Log**: kho log hệ thống; các log chính: `System`, `Application`, `Security`, `Setup`, `ForwardedEvents`.
- **Event ID / Provider / Level**: mã sự kiện / nguồn ghi log / mức độ (1 Critical, 2 Error, 3 Warning, 4 Information); riêng Security dùng Audit Success / Audit Failure.
- **Performance Counter**: chỉ số đo hiệu năng theo đường dẫn `\<CounterSet>(<Instance>)\<Counter>`.
- **Scheduled Task**: gồm Action (chạy gì), Trigger (khi nào), Principal (chạy với quyền ai), Settings (tùy chọn).

**Process**:

- Liệt kê process: `Get-Process -Name "chrome*" | Sort-Object CPU -Descending`
- Top 10 ngốn RAM: `Get-Process | Sort-Object WS -Descending | Select-Object -First 10 Name, Id, @{n="MB";e={[math]::Round($_.WS/1MB)}}`
- Xem chi tiết 1 process: `Get-Process -Id 1234 | Format-List *`
- Xem process kèm đường dẫn & user: `Get-Process -IncludeUserName | Select-Object Name, Id, UserName, Path`
- Khởi chạy chương trình: `Start-Process -FilePath "notepad.exe" -ArgumentList "C:\a.txt" -WindowStyle Maximized`
- Chạy và chờ kết thúc: `Start-Process -FilePath "setup.exe" -ArgumentList "/quiet" -Wait -NoNewWindow`
- Chạy với quyền admin: `Start-Process -FilePath "powershell.exe" -Verb RunAs`
- Kết thúc process: `Stop-Process -Name "notepad" -Force` ; `Stop-Process -Id 1234 -Force`
- Chờ process kết thúc: `Wait-Process -Name "setup" -Timeout 300`
- Xem process cha & dòng lệnh: `Get-CimInstance Win32_Process -Filter "ProcessId=1234" | Select-Object ProcessId, ParentProcessId, CommandLine`

**Service**:

- Liệt kê dịch vụ: `Get-Service -Name "W32*" | Where-Object Status -eq "Running"`
- Xem kèm kiểu khởi động: `Get-Service -Name "Spooler" | Select-Object Name, DisplayName, Status, StartType`
- Khởi động / dừng / khởi động lại: `Start-Service -Name "Spooler"` ; `Stop-Service -Name "Spooler" -Force` ; `Restart-Service -Name "Spooler" -Force`
- Tạm dừng / tiếp tục: `Suspend-Service -Name "<name>"` ; `Resume-Service -Name "<name>"`
- Đổi kiểu khởi động: `Set-Service -Name "Spooler" -StartupType Automatic -Status Running`
- Vô hiệu hóa dịch vụ: `Set-Service -Name "Spooler" -StartupType Disabled`
- Xem phụ thuộc: `Get-Service -Name "Spooler" -RequiredServices` ; `-DependentServices`
- Xem tài khoản chạy dịch vụ: `Get-CimInstance Win32_Service -Filter "Name='Spooler'" | Select-Object Name, StartName, PathName`

**Performance**:

- Liệt kê counter set: `Get-Counter -ListSet *processor* | Select-Object -ExpandProperty Paths`
- Đo CPU nhiều mẫu: `Get-Counter -Counter "\Processor(_Total)\% Processor Time" -SampleInterval 2 -MaxSamples 5`
- Đo RAM còn trống: `Get-Counter -Counter "\Memory\Available MBytes"`
- Đo Disk I/O: `Get-Counter -Counter "\PhysicalDisk(_Total)\Disk Transfers/sec"`
- Đo Network I/O: `Get-Counter -Counter "\Network Interface(*)\Bytes Total/sec"`
- Đo theo process: `Get-Counter -Counter "\Process(chrome*)\% Processor Time"`
- Ghi log hiệu năng ra file: `Get-Counter -Counter "\Processor(_Total)\% Processor Time" -MaxSamples 60 | Export-Counter -Path "C:\perf.blg"`

**Windows Event Log**:

- Liệt kê các log có dữ liệu: `Get-WinEvent -ListLog * | Where-Object RecordCount -gt 0 | Sort-Object RecordCount -Descending`
- Đọc sự kiện mới nhất: `Get-WinEvent -LogName "System" -MaxEvents 50`
- Lọc nhanh bằng FilterHashtable (khuyến nghị): `Get-WinEvent -FilterHashtable @{LogName="System"; Level=2; StartTime=(Get-Date).AddDays(-1)}`
- Lọc theo Event ID: `Get-WinEvent -FilterHashtable @{LogName="Security"; Id=4625} -MaxEvents 20`
- Lọc theo nguồn ghi log: `Get-WinEvent -FilterHashtable @{LogName="Application"; ProviderName="MSSQLSERVER"}`
- Xuất báo cáo: `Get-WinEvent -LogName "System" -MaxEvents 200 | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message | Export-Csv "events.csv" -NoTypeInformation -Encoding utf8`
- Ghi log tùy chỉnh: `Write-EventLog -LogName "Application" -Source "MyApp" -EventId 1000 -EntryType Information -Message "Done"`

**Scheduled Task**:

- Liệt kê task: `Get-ScheduledTask -TaskPath "\MyTasks\" | Select-Object TaskName, State`
- Xem lần chạy gần nhất & kết quả: `Get-ScheduledTaskInfo -TaskName "Backup"`
- Tạo Action: `$A = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -File C:\backup.ps1"`
- Tạo Trigger: `$T = New-ScheduledTaskTrigger -Daily -At "02:00"` (hoặc `-AtStartup`, `-AtLogOn`, `-Once -At ... -RepetitionInterval (New-TimeSpan -Minutes 30)`)
- Tạo Principal: `$P = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest`
- Đăng ký task: `Register-ScheduledTask -TaskName "Backup" -Action $A -Trigger $T -Principal $P -Description "Backup hằng ngày"`
- Chạy ngay: `Start-ScheduledTask -TaskName "Backup"`
- Dừng khi đang chạy: `Stop-ScheduledTask -TaskName "Backup"`
- Bật / tắt: `Enable-ScheduledTask -TaskName "Backup"` ; `Disable-ScheduledTask -TaskName "Backup"`
- Sửa task: `Set-ScheduledTask -TaskName "Backup" -Trigger $T`
- Xóa task: `Unregister-ScheduledTask -TaskName "Backup" -Confirm:$false`

---

## Security & Permission

**Concept**:

- **ACL (Access Control List)**: danh sách quyền gắn vào object; gồm DACL (ai được làm gì) và SACL (ghi audit).
- **ACE (Access Control Entry)**: một dòng trong ACL = Identity + Rights + Allow/Deny + Inheritance.
- **Owner**: chủ sở hữu object, luôn có quyền sửa ACL dù không được cấp quyền.
- **Inheritance**: quyền chảy từ thư mục cha xuống con; `IsInherited = True` nghĩa là quyền kế thừa, phải tắt kế thừa mới sửa được tại chỗ.
- **Allow vs Deny**: **Deny luôn thắng Allow** khi xét cùng một user/group.
- **NTFS permission vs Share permission**: NTFS áp dụng mọi lúc (cả local), Share chỉ áp dụng khi truy cập qua mạng; quyền thực tế = **giao của hai bên (bên nào chặt hơn thì thắng)**.
- **Effective permission**: quyền cuối cùng sau khi cộng dồn mọi group của user rồi trừ đi các Deny.
- **UAC**: tách token admin — script cần quyền cao phải chạy trong session "Run as administrator".
- **Credential / SecureString**: `PSCredential` gồm username + password mã hóa; `SecureString` chỉ giải mã được bởi cùng user trên cùng máy.
- **Execution Policy**: chính sách cho phép chạy file `.ps1`; là hàng rào chống chạy nhầm, **không phải cơ chế bảo mật thật**.
- **Authentication vs Authorization**: xác thực "bạn là ai" vs phân quyền "bạn được làm gì".
- **Token**: thẻ chứa SID user + SID các group + privileges, gắn vào mỗi process khi đăng nhập.
- **Kerberos vs NTLM**: Kerberos dùng vé (ticket) trong môi trường Domain, an toàn hơn; NTLM là challenge-response cũ, dùng khi workgroup hoặc truy cập bằng IP.
- **Authenticode signature**: chữ ký số của script/exe, xác minh nguồn gốc và tính toàn vẹn.

**ACL (NTFS permission)**:

- Xem quyền tổng quát: `Get-Acl -Path "C:\Data" | Format-List`
- Xem chi tiết từng ACE: `(Get-Acl -Path "C:\Data").Access | Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited -AutoSize`
- Sao chép quyền từ thư mục mẫu: `Get-Acl -Path "C:\Template" | Set-Acl -Path "C:\Data"`
- Thêm quyền cho user:
    - `$acl = Get-Acl -Path "C:\Data"`
    - `$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("DOMAIN\user1","Modify","ContainerInherit,ObjectInherit","None","Allow")`
    - `$acl.AddAccessRule($rule); Set-Acl -Path "C:\Data" -AclObject $acl`
- Gỡ quyền: `$acl.RemoveAccessRule($rule); Set-Acl -Path "C:\Data" -AclObject $acl`
- Đổi owner: `$acl.SetOwner([System.Security.Principal.NTAccount]"Administrators"); Set-Acl -Path "C:\Data" -AclObject $acl`
- Tắt kế thừa nhưng giữ quyền hiện có: `$acl.SetAccessRuleProtection($true,$true); Set-Acl -Path "C:\Data" -AclObject $acl`
- Bật lại kế thừa: `$acl.SetAccessRuleProtection($false,$false); Set-Acl -Path "C:\Data" -AclObject $acl`

**Credential**:

- Nhập credential qua hộp thoại: `$cred = Get-Credential -UserName "DOMAIN\admin" -Message "Nhập mật khẩu"`
- Tạo credential trong script: `$cred = New-Object System.Management.Automation.PSCredential("DOMAIN\admin",(ConvertTo-SecureString "P@ss" -AsPlainText -Force))`
- Lưu mật khẩu mã hóa ra file: `Read-Host -AsSecureString | ConvertFrom-SecureString | Set-Content "C:\cred.txt"`
- Đọc lại mật khẩu đã lưu: `$sec = Get-Content "C:\cred.txt" | ConvertTo-SecureString`
- Dùng credential: `Invoke-Command -ComputerName srv1 -Credential $cred -ScriptBlock { hostname }`

**Execution Policy**:

- Xem chính sách theo từng scope: `Get-ExecutionPolicy -List`
- Đặt cho user hiện tại: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force`
- Chạy bỏ qua chính sách cho 1 lần: `powershell.exe -ExecutionPolicy Bypass -NoProfile -File "C:\script.ps1"`
- Các mức: `Restricted` (không chạy script) → `AllSigned` (mọi script phải ký) → `RemoteSigned` (script tải về phải ký, khuyến nghị) → `Unrestricted` / `Bypass` (không chặn) → `Undefined` (kế thừa scope khác)
- Bỏ đánh dấu file tải từ Internet: `Unblock-File -Path "C:\script.ps1"`

**Certificate & Signature**:

- Xem chứng chỉ máy: `Get-ChildItem -Path Cert:\LocalMachine\My | Select-Object Subject, NotAfter, Thumbprint`
- Kiểm tra chữ ký script: `Get-AuthenticodeSignature -FilePath "C:\script.ps1"`
- Ký script: `Set-AuthenticodeSignature -FilePath "C:\script.ps1" -Certificate (Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert)[0]`
- Tạo chứng chỉ self-signed: `New-SelfSignedCertificate -DnsName "test.local" -CertStoreLocation "Cert:\LocalMachine\My" -NotAfter (Get-Date).AddYears(2)`
- Import / Export: `Import-Certificate -FilePath "cert.cer" -CertStoreLocation "Cert:\LocalMachine\Root"` ; `Export-Certificate -Cert $c -FilePath "cert.cer"`

---

## Storage

**Concept**:

- **Physical Disk vs Disk**: `Get-PhysicalDisk` là phần cứng thật (SSD/HDD); `Get-Disk` là đĩa mà Windows nhìn thấy (có thể là LUN/RAID ảo).
- **Partition**: vùng chia trên đĩa; Volume: vùng đã được format và gán filesystem + drive letter.
- **Partition style**: MBR (tối đa 2TB, 4 primary) vs GPT (bắt buộc cho UEFI, dung lượng lớn).
- **Filesystem**: NTFS (chuẩn Windows, có ACL), ReFS (chống lỗi, dùng cho server), FAT32/exFAT (USB, không có ACL).
- **Drive letter vs Mount point**: gán chữ cái `E:` hoặc gắn volume vào một thư mục rỗng trong NTFS.
- **Quick format vs Full format**: quick chỉ xóa bảng mục lục; full quét toàn bộ bad sector (lâu hơn nhiều).
- **SMB Share**: chia sẻ thư mục qua mạng (port 445); Session: kết nối của một client; Open file: file client đang mở.
- **Share permission**: Full / Change / Read — xét chung với NTFS, bên nào chặt hơn thì áp dụng.

**Physical disk & Disk**:

- Xem đĩa vật lý: `Get-PhysicalDisk | Select-Object DeviceId, FriendlyName, MediaType, HealthStatus, @{n="GB";e={[math]::Round($_.Size/1GB)}}`
- Xem đĩa hệ thống nhận: `Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, OperationalStatus, @{n="GB";e={[math]::Round($_.Size/1GB)}}`
- Khởi tạo đĩa mới: `Initialize-Disk -Number 1 -PartitionStyle GPT`
- Xóa sạch đĩa: `Clear-Disk -Number 1 -RemoveData -RemoveOEM -Confirm:$false`
- Đưa đĩa online / bỏ read-only: `Set-Disk -Number 1 -IsOffline $false` ; `Set-Disk -Number 1 -IsReadOnly $false`

**Partition**:

- Xem phân vùng: `Get-Partition -DiskNumber 1 | Select-Object PartitionNumber, DriveLetter, Type, @{n="GB";e={[math]::Round($_.Size/1GB)}}`
- Tạo phân vùng dùng hết dung lượng: `New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E`
- Tạo phân vùng theo kích thước: `New-Partition -DiskNumber 1 -Size 100GB -AssignDriveLetter`
- Xem giới hạn resize: `Get-PartitionSupportedSize -DriveLetter E`
- Thay đổi kích thước: `Resize-Partition -DriveLetter E -Size 200GB`
- Đổi ký tự ổ đĩa: `Set-Partition -DriveLetter E -NewDriveLetter F`
- Xóa phân vùng: `Remove-Partition -DriveLetter E -Confirm:$false`

**Volume**:

- Xem volume & dung lượng trống: `Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, @{n="FreeGB";e={[math]::Round($_.SizeRemaining/1GB,1)}}`
- Format volume: `Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel "Data" -Confirm:$false`
- Tạo volume nhanh từ đĩa trống: `New-Volume -DiskNumber 1 -FriendlyName "Data" -FileSystem NTFS -DriveLetter E`
- Quét và sửa lỗi: `Repair-Volume -DriveLetter E -Scan` ; `Repair-Volume -DriveLetter E -OfflineScanAndFix`
- Chống phân mảnh / tối ưu: `Optimize-Volume -DriveLetter E -Defrag -Verbose`
- Xem dung lượng theo PSDrive: `Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{n="UsedGB";e={[math]::Round($_.Used/1GB,1)}}, @{n="FreeGB";e={[math]::Round($_.Free/1GB,1)}}`

**SMB / File Sharing**:

- Xem share hiện có: `Get-SmbShare | Select-Object Name, Path, Description`
- Tạo share: `New-SmbShare -Name "Data" -Path "C:\Data" -FullAccess "Administrators" -ChangeAccess "DOMAIN\DevTeam" -ReadAccess "Everyone"`
- Xem quyền share: `Get-SmbShareAccess -Name "Data"`
- Cấp / thu hồi quyền share: `Grant-SmbShareAccess -Name "Data" -AccountName "DOMAIN\user1" -AccessRight Change -Force` ; `Revoke-SmbShareAccess -Name "Data" -AccountName "DOMAIN\user1" -Force`
- Xóa share: `Remove-SmbShare -Name "Data" -Force`
- Xem ai đang kết nối: `Get-SmbSession | Select-Object ClientComputerName, ClientUserName, NumOpens`
- Xem file đang mở qua mạng: `Get-SmbOpenFile | Select-Object ClientUserName, Path`
- Ngắt kết nối: `Close-SmbSession -SessionId <id> -Force`
- Đóng file đang mở: `Close-SmbOpenFile -FileId <id> -Force`
- Kết nối tới share từ máy client: `New-SmbMapping -LocalPath "Z:" -RemotePath "\\server\Data" -Persistent $true`

---

## Network

**Concept**:

- **IP address / Prefix length**: `192.168.1.10/24` — `PrefixLength 24` tương đương subnet mask `255.255.255.0`.
- **Default gateway**: địa chỉ router để đi ra ngoài mạng nội bộ.
- **Interface Index (ifIndex) / InterfaceAlias**: mã số và tên card mạng; hầu hết cmdlet nhận cả hai.
- **Adapter vs NIC**: `Get-NetAdapter` là card mạng (vật lý/ảo); cấu hình IP nằm ở lớp `NetIPAddress` bên trên.
- **DHCP vs Static**: nhận IP tự động từ server vs gán tay (phải tự khai gateway + DNS).
- **Route / Metric / NextHop**: đường đi tới mạng đích; metric thấp hơn được ưu tiên.
- **Port / Protocol**: cổng dịch vụ (80, 443, 3389, 445…) trên nền TCP (có kết nối) hoặc UDP (không kết nối).
- **Connection state**: `Listen` (đang chờ), `Established` (đang kết nối), `TimeWait` (đang đóng).
- **Firewall Profile**: `Domain`, `Private`, `Public` — mỗi profile có bộ quy tắc riêng, áp dụng theo loại mạng đang nối.
- **Inbound vs Outbound**: chiều vào (bảo vệ chính) vs chiều ra; Action: `Allow` hoặc `Block` (Block ưu tiên hơn Allow).
- **Rule scope**: có thể giới hạn theo Port, Protocol, Program, Service, địa chỉ nguồn/đích.

**IP configuration**:

- Xem cấu hình tổng quan: `Get-NetIPConfiguration -Detailed`
- Xem địa chỉ IP: `Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin`
- Gán IP tĩnh: `New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.10 -PrefixLength 24 -DefaultGateway 192.168.1.1`
- Xóa IP: `Remove-NetIPAddress -IPAddress 192.168.1.10 -Confirm:$false`
- Chuyển sang DHCP: `Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled`
- Đổi MTU: `Set-NetIPInterface -InterfaceAlias "Ethernet" -NlMtuBytes 1400`
- Xem trạng thái interface: `Get-NetIPInterface -AddressFamily IPv4 | Select-Object InterfaceAlias, Dhcp, ConnectionState`

**Adapter (NIC)**:

- Liệt kê card mạng: `Get-NetAdapter | Select-Object Name, InterfaceDescription, Status, LinkSpeed, MacAddress`
- Bật / tắt: `Enable-NetAdapter -Name "Ethernet" -Confirm:$false` ; `Disable-NetAdapter -Name "Ethernet" -Confirm:$false`
- Khởi động lại card: `Restart-NetAdapter -Name "Ethernet"`
- Đổi tên card: `Rename-NetAdapter -Name "Ethernet" -NewName "LAN"`
- Xem thống kê lưu lượng: `Get-NetAdapterStatistics -Name "Ethernet"`
- Xem cấu hình nâng cao: `Get-NetAdapterAdvancedProperty -Name "Ethernet"`

**Route**:

- Xem bảng định tuyến: `Get-NetRoute -AddressFamily IPv4 | Sort-Object RouteMetric | Select-Object DestinationPrefix, NextHop, RouteMetric, InterfaceAlias`
- Xem route mặc định: `Get-NetRoute -DestinationPrefix "0.0.0.0/0"`
- Thêm route tĩnh: `New-NetRoute -DestinationPrefix "10.0.0.0/8" -InterfaceAlias "Ethernet" -NextHop 192.168.1.1 -RouteMetric 10`
- Xóa route: `Remove-NetRoute -DestinationPrefix "10.0.0.0/8" -Confirm:$false`

**DNS**:

- Phân giải tên miền: `Resolve-DnsName -Name "google.com" -Type A -Server 8.8.8.8`
- Tra ngược IP → tên: `Resolve-DnsName -Name "8.8.8.8" -Type PTR`
- Xem DNS server đang dùng: `Get-DnsClientServerAddress -AddressFamily IPv4`
- Xem cấu hình DNS client: `Get-DnsClient | Select-Object InterfaceAlias, ConnectionSpecificSuffix`
- Đặt DNS server: `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8,1.1.1.1`
- Trả DNS về tự động (DHCP): `Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses`
- Xem cache DNS: `Get-DnsClientCache | Select-Object Entry, Data, TimeToLive`
- Xóa cache DNS: `Clear-DnsClientCache`

**Connectivity**:

- Ping: `Test-Connection -ComputerName "8.8.8.8" -Count 4` (PS7 dùng `-TargetName`)
- Ping trả về True/False để dùng trong if: `Test-Connection -ComputerName "srv1" -Count 1 -Quiet`
- Kiểm tra port có mở không: `Test-NetConnection -ComputerName "srv1" -Port 3389`
- Traceroute: `Test-NetConnection -ComputerName "google.com" -TraceRoute`
- Kiểm tra dịch vụ thường gặp: `Test-NetConnection -ComputerName "srv1" -CommonTCPPort RDP`
- Quét nhanh nhiều host: `1..20 | ForEach-Object { [PSCustomObject]@{IP="192.168.1.$_"; Up=(Test-Connection "192.168.1.$_" -Count 1 -Quiet)} }`
- Tải file: `Invoke-WebRequest -Uri "https://example.com/f.zip" -OutFile "C:\f.zip"`
- Gọi REST API: `Invoke-RestMethod -Uri "https://api.example.com/items" -Method Get -Headers @{Authorization="Bearer <token>"}`

**Firewall**:

- Xem trạng thái từng profile: `Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction`
- Bật / tắt firewall: `Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True`
- Liệt kê rule đang bật: `Get-NetFirewallRule -Enabled True -Direction Inbound | Select-Object DisplayName, Profile, Action`
- Xem rule kèm port: `Get-NetFirewallRule -DisplayName "*Remote Desktop*" | Get-NetFirewallPortFilter`
- Xem rule kèm chương trình: `Get-NetFirewallRule -DisplayName "<tên>" | Get-NetFirewallApplicationFilter`
- Tạo rule mở port: `New-NetFirewallRule -DisplayName "Allow HTTP" -Direction Inbound -Protocol TCP -LocalPort 80 -Action Allow -Profile Any`
- Tạo rule theo chương trình: `New-NetFirewallRule -DisplayName "Allow App" -Direction Inbound -Program "C:\app\app.exe" -Action Allow`
- Tạo rule giới hạn IP nguồn: `New-NetFirewallRule -DisplayName "Allow RDP LAN" -Direction Inbound -Protocol TCP -LocalPort 3389 -RemoteAddress 192.168.1.0/24 -Action Allow`
- Sửa rule: `Set-NetFirewallRule -DisplayName "Allow HTTP" -Action Block`
- Bật / tắt rule: `Enable-NetFirewallRule -DisplayName "Allow HTTP"` ; `Disable-NetFirewallRule -DisplayName "Allow HTTP"`
- Xóa rule: `Remove-NetFirewallRule -DisplayName "Allow HTTP"`

**TCP / UDP**:

- Xem port đang lắng nghe: `Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess`
- Xem kết nối đang hoạt động: `Get-NetTCPConnection -State Established | Select-Object LocalPort, RemoteAddress, RemotePort, OwningProcess`
- Tra port → tên tiến trình: `Get-NetTCPConnection -LocalPort 443 | Select-Object LocalPort, State, @{n="Process";e={(Get-Process -Id $_.OwningProcess).Name}}`
- Xem endpoint UDP: `Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess`

---

## Computer information

**Concept**:

- **WMI / CIM**: kho thông tin quản trị Windows; CIM là chuẩn mở, `Get-CimInstance` dùng WSMan và là **lựa chọn nên dùng**, `Get-WmiObject` là lệnh cũ (deprecated, chỉ có trên PS 5.1, dùng DCOM).
- **WMI class**: `Win32_OperatingSystem`, `Win32_Process`, `Win32_LogicalDisk`, `Win32_Service`… đặt trong namespace `root\cimv2`.
- **WQL**: ngôn ngữ truy vấn giống SQL cho WMI (`SELECT * FROM ... WHERE ...`).
- **CIM session**: kết nối tái sử dụng tới máy từ xa, tránh mở kết nối lặp lại.
- **Windows Feature / Role**: thành phần cài thêm trên **Windows Server** (`*-WindowsFeature`); trên Windows client dùng `*-WindowsOptionalFeature`.

**System info**:

- Tổng quan hệ thống: `Get-ComputerInfo | Select-Object CsName, WindowsProductName, OsVersion, OsArchitecture, CsTotalPhysicalMemory`
- Thông tin OS: `Get-CimInstance -ClassName Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, InstallDate, LastBootUpTime`
- Uptime: `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime`
- CPU: `Get-CimInstance -ClassName Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed`
- RAM tổng: `Get-CimInstance -ClassName Win32_PhysicalMemory | Measure-Object -Property Capacity -Sum`
- Mainboard / BIOS / Serial: `Get-CimInstance -ClassName Win32_BIOS | Select-Object Manufacturer, SMBIOSBIOSVersion, SerialNumber`
- Ổ đĩa logic: `Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DriveType=3" | Select-Object DeviceID, @{n="FreeGB";e={[math]::Round($_.FreeSpace/1GB,1)}}`
- Phần mềm đã cài: `Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*" | Select-Object DisplayName, DisplayVersion, Publisher | Where-Object DisplayName`
- Bản vá đã cài: `Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10 HotFixID, Description, InstalledOn`

**CIM / WMI**:

- Truy vấn class: `Get-CimInstance -ClassName Win32_Service -Filter "State='Running'"`
- Truy vấn bằng WQL: `Get-CimInstance -Query "SELECT Name, ProcessId FROM Win32_Process WHERE Name='notepad.exe'"`
- Tìm class theo tên: `Get-CimClass -ClassName Win32_*Disk*`
- Xem method của class: `(Get-CimClass -ClassName Win32_Process).CimClassMethods`
- Gọi method: `Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine="notepad.exe"}`
- Tạo phiên tới máy khác: `$s = New-CimSession -ComputerName "srv1" -Credential $cred`
- Dùng phiên: `Get-CimInstance -ClassName Win32_OperatingSystem -CimSession $s`
- Đóng phiên: `Remove-CimSession -CimSession $s`
- (Legacy, PS 5.1) `Get-WmiObject -Class Win32_OperatingSystem -ComputerName "srv1"`

**Windows Feature**:

- (Server) Liệt kê feature: `Get-WindowsFeature -Name Web-* | Select-Object Name, InstallState`
- (Server) Cài đặt: `Install-WindowsFeature -Name Web-Server -IncludeManagementTools -Restart`
- (Server) Gỡ bỏ: `Uninstall-WindowsFeature -Name Web-Server -Restart`
- (Client) Liệt kê: `Get-WindowsOptionalFeature -Online | Where-Object State -eq "Enabled"`
- (Client) Bật tính năng: `Enable-WindowsOptionalFeature -Online -FeatureName "Microsoft-Windows-Subsystem-Linux" -NoRestart`
- (Client) Tắt tính năng: `Disable-WindowsOptionalFeature -Online -FeatureName "<name>" -NoRestart`

---

## Module / Package Management

**Concept**:

- **Module**: gói chứa cmdlet/function, đóng gói dưới dạng `.psm1` (code) + `.psd1` (manifest).
- **`$env:PSModulePath`**: danh sách thư mục PowerShell tự tìm module; module nằm đúng chỗ sẽ **tự import khi gọi lệnh**.
- **Repository / PowerShell Gallery**: kho module công khai (`PSGallery`) để `Find-Module` / `Install-Module`.
- **PackageProvider**: bộ điều hợp nguồn cài đặt (NuGet, PowerShellGet, msi, Programs…).
- **Scope**: `CurrentUser` (cài vào profile user, không cần admin) vs `AllUsers` (cài cho cả máy, cần admin).
- **winget**: trình quản lý gói phần mềm của Windows (cài app EXE/MSI/Store) — khác `Install-Module` (chỉ cài module PowerShell).

**Module**:

- Xem module đang nạp: `Get-Module`
- Xem module có sẵn trên máy: `Get-Module -ListAvailable -Name *Net*`
- Nạp module: `Import-Module -Name ActiveDirectory -Force -Verbose`
- Gỡ khỏi phiên (không xóa file): `Remove-Module -Name ActiveDirectory`
- Xem lệnh trong module: `Get-Command -Module ActiveDirectory`
- Xem đường dẫn tìm module: `$env:PSModulePath -split ";"`

**PowerShell Gallery**:

- Tìm module: `Find-Module -Name "PSWindowsUpdate" -Repository PSGallery`
- Cài module: `Install-Module -Name PSWindowsUpdate -Scope CurrentUser -Force -AllowClobber`
- Cập nhật: `Update-Module -Name PSWindowsUpdate`
- Gỡ: `Uninstall-Module -Name PSWindowsUpdate -AllVersions`
- Xem repository: `Get-PSRepository`
- Đặt PSGallery là nguồn tin cậy: `Set-PSRepository -Name PSGallery -InstallationPolicy Trusted`

**Package**:

- Xem package đã cài: `Get-Package -Name "*chrome*"`
- Tìm package: `Find-Package -Name "nodejs" -ProviderName NuGet`
- Cài / gỡ: `Install-Package -Name "<name>" -Force` ; `Uninstall-Package -Name "<name>"`
- Xem provider: `Get-PackageProvider -ListAvailable`
- Cài provider NuGet: `Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force`

**winget (Windows Package Manager)**:

- Tìm ứng dụng: `winget search <keyword>`
- Cài đặt im lặng: `winget install --id Google.Chrome -e --silent --accept-package-agreements`
- Liệt kê app đã cài: `winget list`
- Xem app có bản mới: `winget upgrade`
- Nâng cấp tất cả: `winget upgrade --all --silent`
- Gỡ cài đặt: `winget uninstall --id Google.Chrome`
- Xuất / nhập danh sách app: `winget export -o apps.json` ; `winget import -i apps.json`

---

## Registry Management

**Concept**:

- **Registry**: CSDL cấu hình tập trung của Windows, tổ chức dạng cây giống hệ thống file.
- **Hive**: nhánh gốc — `HKLM` (cấu hình máy), `HKCU` (user hiện tại), `HKCR` (file association), `HKU` (mọi user), `HKCC` (cấu hình phần cứng hiện tại).
- **Key / Subkey**: tương đương thư mục; Value: tương đương file chứa dữ liệu.
- **Item vs ItemProperty (điểm hay nhầm)**: **Item = key**, **ItemProperty = value** — tạo key dùng `New-Item`, tạo value dùng `New-ItemProperty`.
- **Value type**: `String` (REG_SZ), `ExpandString` (REG_EXPAND_SZ), `MultiString` (REG_MULTI_SZ), `DWord` (32-bit), `QWord` (64-bit), `Binary`.
- **Default value**: value không tên `(Default)` của mỗi key.
- **PSDrive mặc định**: chỉ có `HKLM:` và `HKCU:`; các hive khác phải tự tạo drive.
- **Lưu ý**: sửa registry sai có thể làm hỏng hệ thống — luôn export backup trước.

**Duyệt & đọc**:

- Liệt kê subkey: `Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion" -Depth 1`
- Xem một key: `Get-Item -Path "HKCU:\Software\MyApp"`
- Xem tất cả value của key: `Get-ItemProperty -Path "HKCU:\Software\MyApp"`
- Lấy giá trị của 1 value: `Get-ItemPropertyValue -Path "HKCU:\Software\MyApp" -Name "Version"`
- Liệt kê tên các value: `(Get-Item -Path "HKCU:\Software\MyApp").GetValueNames()`
- Kiểm tra key tồn tại: `Test-Path -Path "HKCU:\Software\MyApp"`
- Tìm key theo tên: `Get-ChildItem -Path "HKLM:\SOFTWARE" -Recurse -ErrorAction SilentlyContinue | Where-Object PSChildName -like "*MyApp*"`

**Tạo / sửa / xóa**:

- Tạo key: `New-Item -Path "HKCU:\Software\MyApp" -Force`
- Tạo value: `New-ItemProperty -Path "HKCU:\Software\MyApp" -Name "Version" -Value "1.0" -PropertyType String -Force`
- Tạo value số: `New-ItemProperty -Path "HKCU:\Software\MyApp" -Name "Enabled" -Value 1 -PropertyType DWord -Force`
- Sửa value: `Set-ItemProperty -Path "HKCU:\Software\MyApp" -Name "Enabled" -Value 0 -Type DWord`
- Đổi tên value: `Rename-ItemProperty -Path "HKCU:\Software\MyApp" -Name "Old" -NewName "New"`
- Xóa value: `Remove-ItemProperty -Path "HKCU:\Software\MyApp" -Name "Version"`
- Xóa key và toàn bộ nhánh con: `Remove-Item -Path "HKCU:\Software\MyApp" -Recurse -Force`
- Truy cập hive khác: `New-PSDrive -Name HKU -PSProvider Registry -Root "HKEY_USERS"`
- Backup / phục hồi: `reg export "HKCU\Software\MyApp" "C:\myapp.reg" /y` ; `reg import "C:\myapp.reg"`

---

## Remote Management

**Concept**:

- **WinRM**: dịch vụ Windows Remote Management, lắng nghe port **5985 (HTTP)** / **5986 (HTTPS)**.
- **WS-Man**: giao thức chuẩn (SOAP over HTTP) mà WinRM triển khai để truyền lệnh và object.
- **PSRemoting**: tính năng chạy lệnh PowerShell trên máy khác, dựa trên WinRM.
- **PSSession**: phiên kết nối bền, giữ được biến và trạng thái giữa nhiều lệnh (khác với kết nối dùng một lần).
- **One-to-one vs One-to-many**: `Enter-PSSession` (tương tác với 1 máy) vs `Invoke-Command` (chạy song song trên nhiều máy).
- **`$using:`**: tiền tố để đưa biến của máy local vào scriptblock chạy ở máy remote.
- **TrustedHosts**: danh sách máy được tin cậy khi xác thực không qua Domain (môi trường workgroup / kết nối bằng IP).
- **Double-hop**: từ máy A → B → C bị mất credential ở chặng 2; xử lý bằng CredSSP hoặc Kerberos delegation.
- **SSH remoting (PS7+)**: dùng SSH thay WinRM, chạy được đa nền tảng (Windows ↔ Linux).
- **PowerShell vs RDP vs SSH**: PowerShell Remoting truyền **object**, không giao diện, cực nhẹ, tự động hóa hàng loạt; RDP là **giao diện đồ họa** đầy đủ, tốn băng thông, 1 phiên/1 người; SSH là **terminal text** đa nền tảng, mặc định port 22.

**Bật & kiểm tra remoting**:

- Bật trên máy đích: `Enable-PSRemoting -Force -SkipNetworkProfileCheck`
- Kiểm tra kết nối WinRM: `Test-WSMan -ComputerName "srv1"`
- Xem TrustedHosts: `Get-Item -Path "WSMan:\localhost\Client\TrustedHosts"`
- Đặt TrustedHosts: `Set-Item -Path "WSMan:\localhost\Client\TrustedHosts" -Value "srv1,192.168.1.*" -Force`
- Xem cấu hình listener: `Get-ChildItem -Path "WSMan:\localhost\Listener"`
- Tắt remoting: `Disable-PSRemoting -Force`

**Phiên tương tác (one-to-one)**:

- Kết nối: `Enter-PSSession -ComputerName "srv1" -Credential $cred`
- Thoát: `Exit-PSSession`
- Kết nối qua SSH (PS7+): `Enter-PSSession -HostName "srv1" -UserName "admin"`

**Chạy lệnh từ xa (one-to-many)**:

- Chạy trên nhiều máy: `Invoke-Command -ComputerName "srv1","srv2" -ScriptBlock { Get-Service -Name Spooler } -Credential $cred`
- Chạy file script từ xa: `Invoke-Command -ComputerName "srv1" -FilePath "C:\check.ps1"`
- Chạy nền dạng job: `Invoke-Command -ComputerName $servers -ScriptBlock { Get-HotFix } -AsJob -ThrottleLimit 10`
- Truyền biến local vào: `Invoke-Command -ComputerName "srv1" -ScriptBlock { Get-Service -Name $using:svcName }`
- Truyền tham số: `Invoke-Command -ComputerName "srv1" -ScriptBlock { param($n) Get-Service $n } -ArgumentList "Spooler"`

**Quản lý PSSession**:

- Tạo session: `$s = New-PSSession -ComputerName "srv1","srv2" -Credential $cred`
- Liệt kê session: `Get-PSSession`
- Dùng lại session: `Invoke-Command -Session $s -ScriptBlock { $x = 1 }`
- Copy file vào máy remote: `Copy-Item -Path "C:\a.txt" -Destination "C:\Temp\" -ToSession $s`
- Copy file từ máy remote về: `Copy-Item -Path "C:\log.txt" -Destination "C:\" -FromSession $s`
- Đóng session: `Remove-PSSession -Session $s`

**Background job**:

- Chạy nền tại máy local: `Start-Job -Name "scan" -ScriptBlock { Get-ChildItem C:\ -Recurse }`
- Xem job: `Get-Job`
- Lấy kết quả: `Receive-Job -Name "scan" -Keep`
- Chờ job xong: `Wait-Job -Name "scan" -Timeout 300`
- Xóa job: `Remove-Job -Name "scan" -Force`

---

## Phụ lục — Cú pháp nền để viết lệnh dài

**Concept**:

- **Scriptblock `{ }`**: khối lệnh truyền vào cmdlet (`Where-Object`, `ForEach-Object`, `Invoke-Command`).
- **Hashtable `@{}` / Array `@()`**: cấu trúc dữ liệu cơ bản, dùng nhiều trong `-FilterHashtable`, `-Arguments`, calculated property.
- **Common parameters**: `-WhatIf` (chạy thử), `-Confirm` (hỏi trước), `-Verbose`, `-ErrorAction`, `-OutVariable` — có ở hầu hết cmdlet.
- **`-WhatIf`** là thói quen an toàn bắt buộc khi thao tác xóa / sửa hàng loạt.

**Toán tử**:

- So sánh: `-eq -ne -gt -ge -lt -le`
- Chuỗi: `-like "*.log"` (wildcard), `-match "^ERR\d+"` (regex), `-replace "a","b"`, `-split`, `-join`
- Tập hợp: `-contains`, `-in`, `-notin`
- Logic: `-and`, `-or`, `-not` (`!`)
- Không phân biệt hoa thường mặc định; thêm `c` để phân biệt: `-ceq`, `-clike`, `-cmatch`

**Điều khiển luồng**:

- Điều kiện: `if ($x -gt 10) { ... } elseif ($x -eq 10) { ... } else { ... }`
- Lặp theo tập: `foreach ($item in $list) { ... }`
- Lặp có điều kiện: `while ($i -lt 10) { $i++ }` ; `do { ... } until ($done)`
- Lặp theo số: `for ($i=0; $i -lt 10; $i++) { ... }` ; `1..10 | ForEach-Object { $_ }`
- Nhiều nhánh: `switch ($status) { "Running" { ... } "Stopped" { ... } default { ... } }`

**Function & script**:

- Khai báo function: `function Get-Demo { param([string]$Name, [int]$Count = 1) ... }`
- Gọi: `Get-Demo -Name "test" -Count 3`
- Tham số bắt buộc: `param([Parameter(Mandatory)][string]$Name)`
- Hỗ trợ `-WhatIf`/`-Verbose` cho function: thêm `[CmdletBinding(SupportsShouldProcess)]` trước `param()`
- Chạy script: `& "C:\script.ps1" -Param1 "value"`
- Nạp script vào scope hiện tại: `. "C:\script.ps1"` (dot-sourcing)
- Ghi transcript toàn bộ phiên: `Start-Transcript -Path "C:\log.txt"` … `Stop-Transcript`

**Đơn vị & tiện ích hay dùng**:

- Hằng dung lượng: `1KB 1MB 1GB 1TB` (ví dụ `$_.Length -gt 100MB`)
- Ngày giờ: `Get-Date -Format "yyyy-MM-dd HH:mm"` ; `(Get-Date).AddDays(-7)`
- Làm tròn: `[math]::Round($value/1GB, 2)`
- Tạm dừng: `Start-Sleep -Seconds 5`
- Đo thời gian chạy: `Measure-Command { <lệnh> }`
- Đưa kết quả vào clipboard: `Get-Process | Out-String | Set-Clipboard`