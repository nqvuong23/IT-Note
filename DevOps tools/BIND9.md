## File và folder cấu hình

```
/etc/bind/ 
├── named.conf                 # File cấu hình tổng, thường include các file khác
├── named.conf.options         # Cấu hình tham số vận hành của server. Các tùy chọn toàn cục: interface lắng nghe, recursion, forwarders, ACL
├── named.conf.local           # Khai báo local zone (Forward zone và Reverse zone) do server này quản lý
├── named.conf.default-zones   # Các zone mặc định như localhost và reverse loopback
├── bind.keys                  # DNSSEC trust-anchor configuration.
└── db.*                       # Zone file
```

| File/thư mục       | Vai trò                                                   |
| ------------------ | --------------------------------------------------------- |
| `/var/cache/bind/` | Common location for cache data and writable working data. |

---
## Các thành phần trong file config BIND9

- Trong block `options` của file `named.conf.options`:

| Directive               | Meaning                                                                       |
| ----------------------- | ----------------------------------------------------------------------------- |
| `directory`             | Specifies the working directory used for relative paths.                      |
| `listen-on port 53 { }` | IPv4 addresses on which BIND9 listens for DNS queries.                        |
| `listen-on-v6 { }`      | IPv6 addresses on which BIND9 listens.                                        |
| `allow-query`           | Controls which clients can query the server.                                  |
| `allow-recursion`       | Controls which clients can use recursive resolution.                          |
| `allow-query-cache`     | Controls which clients can access cached answers.                             |
| `allow-transfer`        | Controls which servers can transfer zone data.                                |
| `recursion`             | Enables (`yes`) or disables (`no`) recursive resolution.                      |
| `forwarders`            | Specifies upstream DNS servers.                                               |
| `forward only`          | Uses forwarders exclusively rather than falling back to iterative resolution. |
| `forward first`         | Tries forwarders first, then falls back to iterative resolution if necessary. |
| `dnssec-validation`     | Controls DNSSEC validation of DNS responses.                                  |

- `acl "trusted-lan"`: khối block dùng để định nghĩa và khai báo các địa chỉ IP của client, được các trường sau sử dụng: `allow-query`, `allow-recursion`, `allow-query-cache`

- Trong file `named.conf.local`:

| Directive        | Meaning                                                           |
| ---------------- | ----------------------------------------------------------------- |
| `zone`           | Defines a DNS zone and its configuration.                         |
| `file`           | Specifies the zone data file.                                     |
| `type primary`   | Specifies that this server maintains the authoritative zone data. |
| `allow-query`    | Restricts queries for this zone to trusted clients.               |
| `allow-transfer` | Control zone transfers to other servers for this zone.            |

---
## Các thành phần chính bên trong một Zone file 

Mỗi một Zone sẽ được định nghĩa bằng một **Zone File**. Bên trong tập tin này chứa các bản ghi tài nguyên (Resource Records - RR) để ánh xạ tên miền thành IP và ngược lại:

- **SOA record (Start of Authority):** Bản ghi bắt buộc phải có đầu tiên trong mỗi Zone, chứa metadata quan trọng của zone, thông tin quản trị, email người quản lý và các thông số đồng bộ dữ liệu. Trong ví dụ dưới, DNS server quản lý zone `corp.example.com` với các bản ghi. Trong đó `hostmaster.corp.example.com.` biểu diễn địa chỉ email `hostmaster@corp.example.com`. Dấu chấm cuối biểu thị một tên DNS tuyệt đối. Nếu thiếu dấu này, BIND9 sẽ tự ghép thêm `$ORIGIN` tạo thành tên sai như `dns01.corp.example.com.example.com.`.

```dns
$TTL 3600
@   IN SOA  dns01.corp.example.com. hostmaster.corp.example.com. (
        2026101301 ; Serial
        3600       ; Refresh
        900        ; Retry
        1209600    ; Expire
        300        ; Negative cache TTL
)
    IN NS   dns01.corp.example.com.
    IN NS   dns02.corp.example.com.

dns01   IN A    10.10.10.10
dns02   IN A    10.10.10.11
web01   IN A    10.10.20.11
web02   IN A    10.10.20.12
db01    IN A    10.10.30.11
```

| Trường             | Ý nghĩa vận hành                                                                                                                                    |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| MNAME              | Tên máy chủ primary được chỉ định trong SOA (dns01.corp.example.com)                                                                                |
| RNAME              | Địa chỉ email người quản trị, viết theo quy tắc DNS (hostmaster.corp.example.com)                                                                   |
| Serial             | Phiên bản dữ liệu zone; secondary dựa vào đây để phát hiện thay đổi. Khi thay đổi zone file, phải tăng serial để secondary phát hiện phiên bản mới. |
| Refresh            | Khoảng thời gian secondary kiểm tra serial                                                                                                          |
| Retry              | Khoảng chờ trước khi thử lại nếu refresh thất bại                                                                                                   |
| Expire             | Thời gian secondary ngừng phục vụ dữ liệu zone nếu không thể làm mới quá lâu                                                                        |
| Negative cache TTL | Giá trị liên quan đến thời gian cache các câu trả lời phủ định                                                                                      |

**Bản ghi NS (Name Server):** Xác định các DNS Server nào có thẩm quyền trả lời cho Zone này.

**Các bản ghi định tuyến dữ liệu khác:** `A` / `AAAA` (trỏ về IP), `CNAME` (tên bí danh), `MX` (hệ thống email), `TXT` (văn bản xác thực)...

**DNS Negative Caching (Bộ nhớ đệm tiêu cực)** là **cơ chế lưu trữ các câu trả lời lỗi hoặc kết quả không tồn tại của một truy vấn DNS (lỗi `NXDOMAIN` - Non-Existent Domain) vào bộ nhớ đệm (cache)** trong một khoảng thời gian nhất định. Giúp tránh việc truy vấn 1 Domain sai trên tất cả dns server --> đỡ tốn thời gian và lãng phí băng thông

Cú pháp của file zone DNS (theo chuẩn **RFC 1035**): Cấu trúc chuẩn của một tệp zone gồm 3 phần chính: **Chỉ thị tiền xử lý (Directives)**, **Bản ghi quản trị SOA**, và **Các bản ghi tài nguyên (Resource Records - RR)**.

Hầu hết các dòng trong file zone đều tuân theo công thức 5 trường sau (ngăn cách bằng dấu cách hoặc tab):

```
[name]      [ttl]      [class]      [type]      [rdata]
```

|**Trường**|**Ý nghĩa**|**Ví dụ trong file**|**Giải thích**|
|---|---|---|---|
|**name**|Tên miền / Hostname|`shop`, `web01`, `@`|Đối tượng được gán bản ghi.|
|**ttl**|Time To Live (tùy chọn)|`3600`|Thời gian lưu cache của bản ghi (tính bằng giây). Nếu bỏ trống, nó tự lấy giá trị từ `$TTL` ở đầu file.|
|**class**|Lớp mạng|`IN`|Luôn là `IN` (Internet). Các lớp cổ xưa như `CH` (Chaosnet) hay `HS` (Hesiod) ngày nay hầu như không dùng.|
|**type**|Loại bản ghi|`SOA`, `NS`, `A`, `CNAME`|Xác định kiểu dữ liệu của bản ghi.|
|**rdata**|Dữ liệu tài nguyên|`192.168.10.100`|Giá trị trả về tương ứng (IP, hostname khác, thông số mail...).|

| Record       | Ý nghĩa                                                                                   |
| ------------ | ----------------------------------------------------------------------------------------- |
| `SOA`        | Thông tin quản lý zone, gồm máy chủ chính, email quản trị theo định dạng DNS và số serial |
| `NS`         | Khai báo DNS server có thẩm quyền cho zone                                                |
| `A`          | Ánh xạ hostname thành địa chỉ IPv4                                                        |
| `$TTL 86400` | TTL mặc định 86.400 giây, tương đương 24 giờ                                              |

File zone sử dụng một số quy ước viết tắt đặc thù:

- **Ký tự `@` (At sign):** Đại diện cho **gốc của zone (Zone Origin)**. Nếu zone này khai báo là `lab.internal`, thì `@` tương đương với chữ `lab.internal.`

- **Dấu chấm `.` ở cuối tên (FQDN):**
    - Tên có dấu chấm cuối (như `ns1.lab.internal.`): Là tên miền đầy đủ tuyệt đối. BIND sẽ giữ nguyên, không can thiệp.
    - Tên **không** có dấu chấm cuối (như `shop` hay `web01`): Là tên tương đối. BIND sẽ **tự động nối thêm đuôi zone** vào sau, biến thành `shop.lab.internal.`.

- **Dấu chấm phẩy `;`:** Đánh dấu comment. BIND bỏ qua toàn bộ nội dung từ sau `;` đến hết dòng.

- **Cặp ngoặc đơn `( ... )`:** Cho phép một bản ghi **kéo dài trên nhiều dòng**. Mặc định trong DNS, mỗi dòng là một bản ghi. Để ngắt dòng cho bản ghi phức tạp như SOA, bắt buộc phải kẹp trong `( )`.

```
@       IN  SOA ns1.lab.internal. admin.lab.internal. (
            2026101201  ; serial, YYYYMMDDnn
            3600        ; refresh
            600         ; retry
            604800      ; expire
            3600 )      ; negative cache TTL
```

- `@`: Áp dụng cho chính domain gốc `lab.internal.`.
- `ns1.lab.internal.`: **Primary Master DNS Server** chịu trách nhiệm cho zone này.
- `admin.lab.internal.`: **Email của người quản trị**. Do `@` đã là ký tự đặc biệt của DNS, dấu `@` trong email được thay bằng dấu chấm `.` (tương đương `admin@lab.internal`).

- **Khối thông số kỹ thuật bên trong ngoặc:**
    1. `2026101201` (**Serial**): Số phiên bản của zone. Mỗi khi sửa file, phải tăng số này lên để các DNS Slave biết file đã thay đổi mà đồng bộ lại (quy ước: `YYYYMMDDnn`).
    2. `3600` (**Refresh**): Thời gian (giây) mà DNS Slave định kỳ hỏi Master để cập nhật dữ liệu (1 giờ).
    3. `600` (**Retry**): Thời gian Slave thử kết nối lại nếu Master không phản hồi trong chu kỳ Refresh (10 phút).
    4. `604800` (**Expire**): Nếu Slave không liên lạc được với Master sau khoảng thời gian này (7 ngày), nó sẽ ngừng trả lời truy vấn cho zone này vì dữ liệu đã quá cũ.
    5. `3600` (**Negative Cache TTL**): Thời gian các DNS resolver khác được phép lưu cache kết quả tìm kiếm thất bại (NXDOMAIN - tên miền không tồn tại).

```
@       IN  NS      ns1.lab.internal.
```

Khai báo máy chủ `ns1.lab.internal.` chịu trách nhiệm phân giải cho domain này.

```
ns1         IN  A   192.168.10.254
shop        IN  A   192.168.10.100
web01       IN  A   192.168.20.11
```

- `ns1` không có dấu chấm ở đuôi, BIND tự hiểu là `ns1.lab.internal.`.
- Cột TTL được bỏ trống nên nó tự động kế thừa giá trị `$TTL 3600` ở trên.
- Chuyển đổi trực tiếp từ tên host sang địa chỉ IPv4 tương ứng.

**Chỉ thị toàn cục (Global Directive):**

```
$TTL 3600
```

`$TTL`: Thiết lập thời gian sống mặc định cho toàn bộ các bản ghi bên dưới nếu bản ghi đó không tự khai báo TTL riêng (`3600` giây = 1 giờ).

---
## Reverse Zone 

là cơ chế dùng để ánh xạ ngược từ một **địa chỉ IP thành tên miền (FQDN)** thông qua bản ghi loại **`PTR` (Pointer Record)**, trái ngược hoàn toàn với Forward Zone thông thường (ánh xạ từ Domain sang IP bằng bản ghi `A`/`AAAA`).

**Reverse Zone hoạt động như thế nào?**

Hệ thống DNS không thể tìm kiếm ngược trực tiếp trên chuỗi IP thông thường vì cấu trúc DNS phân cấp từ phải qua trái (TLD $\rightarrow$ Domain $\rightarrow$ Subdomain), trong khi IP lại đọc từ trái qua phải (Mạng $\rightarrow$ Host).

Để giải quyết, DNS sử dụng một domain ảo đặc biệt:
- Đối với IPv4: Sử dụng domain **`in-addr.arpa`**.
- Quy tắc: **Đảo ngược các octet của IP** rồi gắn đuôi `.in-addr.arpa`.

**Ví dụ:**
IP của máy chủ web là `192.168.20.11`:
- IP đảo ngược: `11.20.168.192.in-addr.arpa.`
- Bản ghi PTR trong reverse zone `20.168.192.in-addr.arpa`:

```
11    IN    PTR    web01.lab.internal.
```

Khi bạn gõ lệnh `dig -x 192.168.20.11` hoặc `nslookup 192.168.20.11`, DNS resolver sẽ truy vấn bản ghi PTR này để trả về chuỗi `web01.lab.internal.`.

**Khi nào BẮT BUỘC phải có Reverse Zone (PTR)?**

Có 4 trường hợp Reverse Zone đóng vai trò sống còn:

- **Mail Server (Gửi Email SMTP) — Bắt buộc 100%:**
    - Các máy chủ nhận mail lớn (Gmail, Outlook, Yahoo) luôn kiểm tra cơ chế **FCrDNS (Forward-Confirmed reverse DNS)**.
    - Khi mail server của bạn gửi thư từ IP `X`, bên nhận sẽ tra cứu ngược xem IP `X` trỏ về domain nào, sau đó lại phân giải domain đó xem có đúng là trỏ về IP `X` không. Nếu không có bản ghi PTR hợp lệ, thư gửi đi sẽ bị phân loại là Spam hoặc bị từ chối thẳng thừng (`550 Reject`).

- **Mạng nội bộ doanh nghiệp / Lab hạ tầng (Internal Enterprise & Kerberos):**
    - Trong môi trường Active Directory hoặc xác thực Kerberos/LDAP, các dịch vụ bắt buộc phải xác định được danh tính thực của máy trạm qua IP bằng PTR trước khi cấp vé xác thực (Ticket-Granting Service).

- **Logging, Giám sát (Monitoring) và SIEM:**
    - Các hệ thống giám sát an ninh mạng, tường lửa hoặc phần mềm phân tích log webserver thường thực hiện rDNS lookup để chuyển các IP thô thành hostname rõ ràng (ví dụ: thay vì hiển thị `192.168.30.11`, log hiển thị `db01.lab.internal`), giúp người vận hành nhận diện sự cố nhanh chóng.

- **Troubleshooting mạng (`traceroute`):**
    - Khi chạy `traceroute` hoặc `mtr`, nếu các router trung gian có bản ghi PTR, bạn sẽ thấy tên thiết bị thay vì chỉ thấy IP, biết được gói tin đang đi qua node mạng hay thành phố nào.

**Khi nào HOÀN TOÀN KHÔNG CẦN cấu hình Reverse Zone?**

- **Chỉ chạy Web Server / API thông thường:** Client chỉ cần biết IP của server từ tên miền để gửi request HTTP/HTTPS; trình duyệt web không bao giờ cần hỏi ngược lại IP đó tên là gì.
- **Hạ tầng Cloud động (Dynamic Ephemeral Instances):** Các cụm auto-scaling, container pods (Kubernetes) có IP thay đổi liên tục, việc duy trì PTR cho từng pod là không khả thi và không đem lại giá trị vận hành.
- **Môi trường Lab đơn giản:** Nếu lab chỉ kiểm tra chức năng cân bằng tải (Load Balancer), reverse proxy hoặc định tuyến cơ bản, việc thiếu file reverse zone hoàn toàn không ảnh hưởng đến việc phân giải tên miền xuôi.

**Chiều xuôi: Tại sao con người cần gọi tên miền thay vì IP? (Forward DNS)**

- **Giới hạn ghi nhớ của con người:**
    - Địa chỉ IPv4 là một dãy số vô nghĩa với não bộ (`142.250.190.46`), còn IPv6 thậm chí phức tạp hơn gấp nhiều lần (`2404:6800:4003:c00::64`).
    - Con người ghi nhớ ngôn ngữ ngữ nghĩa tốt hơn số liệu. Nhớ `google.com` hoặc `shop.lab.internal` dễ hơn hàng trăm lần so với việc ghi nhớ hàng chục dãy số IP.

- **Tách rời hạ tầng vật lý khỏi dịch vụ (Decoupling):**
    - Nếu người dùng truy cập trực tiếp bằng IP, mỗi khi bạn đổi nhà cung cấp Cloud (AWS sang GCP), đổi máy chủ, hoặc đổi dải IP mạng, **toàn bộ khách hàng sẽ mất kết nối**.
    - Dùng tên miền đóng vai trò như một **lớp trừu tượng (abstraction layer)**: Server đổi IP thoải mái, bạn chỉ cần cập nhật lại bản ghi DNS trong vài giây, người dùng vẫn gõ đúng địa chỉ cũ mà không hề hay biết hạ tầng bên dưới đã thay đổi.

- **Cân bằng tải và Khả năng mở rộng (Load Balancing & CDN):**
    - Một tên miền có thể trỏ về **nhiều IP cùng lúc** (DNS Round Robin) để chia tải cho nhiều server.
    - Các mạng phân phối nội dung (Cloudflare, Akamai) dựa vào DNS để phân giải người dùng ở Việt Nam về server tại TP.HCM, người dùng ở Mỹ về server tại California, giúp tối ưu tốc độ truy cập.

- **Chạy hàng trăm website trên cùng 1 địa chỉ IP (Virtual Hosting / SNI):**
    - Do khan hiếm IPv4, một máy chủ Nginx với duy nhất **1 IP public** có thể phục vụ cùng lúc `siteA.com`, `siteB.com`, và `siteC.com`.
    - Trình duyệt dựa vào tên miền trong HTTP header `Host` và trường TLS SNI để server biết phải trả về website nào. Nếu chỉ dùng IP, server không thể phân biệt được client đang muốn vào trang nào.

**Chiều ngược: Tại sao máy móc lại cần đổi ngược từ IP thành Tên miền? (Reverse DNS / PTR)**

Khi hệ thống mạng đã có IP của đối phương, tại sao máy chủ vẫn mất công tra ngược lại xem IP đó tên là gì?

- **Xác thực danh tính và Chống giả mạo (Anti-Spam & Security):**
    
    - Bất kỳ ai cũng có thể dựng một mail server và tự xưng `HELO gmail.com`. Nhưng khi mail server đó kết nối tới, bên nhận sẽ lấy IP của nó và tra cứu ngược qua DNS.
    - Nếu IP đó không phân giải ra tên miền khớp với tổ chức gửi thư (cơ chế **FCrDNS**), thư sẽ bị coi là lừa đảo (phishing/spam) và bị chặn ngay lập tức.

- **Kiểm soát truy cập dựa trên Hostname (Access Control):**
    - Trong nhiều hệ thống cũ hoặc tường lửa dịch vụ (như TCP Wrappers `/etc/hosts.allow`), quản trị viên cho phép truy cập theo domain (ví dụ `ALLOW *.corp.internal`). Hệ thống bắt buộc phải đổi IP của client thành hostname để so khớp quyền truy cập.

- **Tính dễ đọc trong Giám sát và Điều tra sự cố (Observability & Forensics):**
    - Một file log tường lửa với 100.000 dòng toàn địa chỉ IP thô (`192.168.30.11`, `172.16.10.12`) khiến kỹ sư rất khó phán đoán vấn đề.
    - Khi các công cụ giám sát (như SIEM, Wireshark, netstat, traceroute) tự động đổi IP thành tên miền (`db-primary.lab.internal`, `vpn-gw.lab.internal`), kỹ sư quản trị nhận diện ngay lập tức thành phần nào trong hạ tầng đang bị nghẽn hoặc tấn công.

---
## Dynamic DNS (DDNS)
cho phép client hoặc hệ thống tự cập nhật record thay vì quản trị viên phải sửa zone file thủ công. Điểm quan trọng là không bật dynamic update vô điều kiện. Nếu client không được xác thực hoặc không bị giới hạn quyền, nó có thể cập nhật hoặc chiếm tên của hệ thống khác. Ví dụ:
- Máy trạm nhận IP mới từ DHCP.
- DHCP server hoặc máy trạm cập nhật record tương ứng.
- DNS server xác thực yêu cầu cập nhật.
- Record được cập nhật theo chính sách.

---
## Bảo mật Zone Transfer
- **AXFR (Authoritative Zone Transfer):** Sao chép toàn bộ database của zone giữa Primary và Secondary server.
- **IXFR (Incremental Zone Transfer):** Chỉ đồng bộ các bản ghi bị thay đổi dựa trên giá trị serial number của SOA.
- **TSIG (Transaction Signatures):** Bắt buộc trong doanh nghiệp. Sử dụng pre-shared secret key kết hợp HMAC (như `hmac-sha256`) để xác thực và ký các gói tin đồng bộ zone giữa Primary và Secondary, ngăn ngừa việc bên thứ ba giả mạo bản ghi hoặc đánh cắp toàn bộ cấu trúc mạng nội bộ.
- **DNSSEC**: cung cấp cơ chế xác minh tính toàn vẹn và nguồn gốc dữ liệu DNS thông qua chữ ký số và chuỗi tin cậy. Ký cryptographic các resource record set (RRSIG, DNSKEY, DS) để bảo vệ tính toàn vẹn và xác thực nguồn dữ liệu, triệt tiêu nguy cơ DNS Spoofing và Cache Poisoning.
- **RRL:** Giới hạn số lượng truy vấn UDP được phản hồi tới một subnet trong một khoảng thời gian, ngăn chặn máy chủ bị lạm dụng làm reflector trong các đòn đánh DDoS phản xạ.

---
## Primary/Secondary DNS và zone transfer

- **Primary Zone**: nguồn quản trị chính của zone, chứa dữ liệu gốc. Mọi thao tác thêm, sửa, xóa các bản ghi DNS đều phải thực hiện trực tiếp trên Zone này.
- **Secondary Zone**: lấy bản sao dữ liệu read-only từ primary zone và phục vụ truy vấn độc lập. Nó tự động đồng bộ dữ liệu từ Primary Zone thông qua cơ chế **Zone Transfer** để giảm tải và dự phòng lỗi.
- **Zone transfer**: cơ chế sao chép dữ liệu zone từ primary sang secondary.
**Có hai loại thường gặp:**
- `AXFR`: truyền toàn bộ zone.
- `IXFR`: truyền phần thay đổi so với phiên bản trước, nếu cả hai phía hỗ trợ và có đủ dữ liệu lịch sử.
**Workflow:** Admin sửa zone trên primay --> primay gửi NOTIFY để thông báo cho secondary về thay đổi --> secondary kiểm tra serial, nếu phiên bản mới hơn thì yêu cầu IXFR hoặc AXFR --> secondary update bản sao và tiếp tục trả lời truy vấn authoritative

---
## Vấn đề với `systemd-resolved`

| **Đặc điểm**      | **systemd-resolved (Client Stub Resolver)**                                                                                                              | **BIND9 (Authoritative / Recursive Server)**                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Vai trò**       | **Người đi hỏi** (DNS Client/Consumer)                                                                                                                   | **Người trả lời** (DNS Server/Provider)                                                                                 |
| **Mục đích**      | Nhận các truy vấn DNS từ các ứng dụng local trên máy (như `curl`, `apt`, trình duyệt), sau đó đi hỏi DNS bên ngoài (upstream DNS) và cache lại tạm thời. | Lưu trữ zone dữ liệu (`lab.internal`), phục vụ phân giải cho toàn bộ mạng nội bộ hoặc đứng ra làm recursive DNS đầy đủ. |
| **Port mặc định** | Chiếm cổng **`127.0.0.53:53`** (và đôi khi bind wildcard nếu cấu hình mở).                                                                               | Cần lắng nghe trên cổng **`53` của mọi IP** (`0.0.0.0:53` hoặc IP LAN cụ thể) để phục vụ client trong mạng.             |

**Có thể bị xung đột cổng 53 (Port Conflict)**:

- `systemd-resolved` chạy một stub listener tại địa chỉ `127.0.0.53:53`.
    
- Khi cài đặt BIND9, file cấu hình mặc định của BIND9 thường để `listen-on { any; };` (lắng nghe trên tất cả các interface tại `0.0.0.0:53`).
    
- Khi BIND9 cố gắng bind vào `0.0.0.0:53`, nó sẽ đụng độ với `127.0.0.53:53` của `systemd-resolved`, dẫn đến lỗi: 

```shell
named[...]: could not listen on UDP socket: address already in use
named[...]: creating IPv4 interface failed; interface = 127.0.0.53: address already in use
```

**Khuyến nghị:** **Có, nên tắt hoàn toàn (hoặc vô hiệu hóa stub listener)** trên máy chủ đóng vai trò làm DNS Server chuyên dụng.

```shell
sudo systemctl disable --now systemd-resolved

sudo rm -f /etc/resolv.conf

sudo cat > /etc/resolv.conf <<'EOF'
nameserver 127.0.0.1
search lab.internal
options timeout:2 attempts:2
EOF

sudo systemctl restart named
sudo ss -tulpn | grep :53
```

---
## Useful command

```shell
# Check configuration file
sudo named-checkconf
sudo named-checkconf /etc/bind/named.conf

# Check the forward zone
sudo named-checkzone lab.internal /etc/bind/db.lab.internal
# Check the reverse zone
sudo named-checkzone 20.168.192.in-addr.arpa /etc/bind/db.192.168.20

# Restart service
sudo systemctl restart named

# Reload service configuration
sudo rndc reconfig
# Reload specific zone data
sudo rndc reload lab.internal
# Reload all zones
sudo rndc reload 

# Query DNS records using `dig`
# Query an internal domain
dig @127.0.0.1 lb01.lab.internal A
# Query an external domain
dig @192.168.10.254 www.google.com A
# Query a reverse record
dig @192.168.10.254 -x 192.168.20.11
# Query only the answer section
dig @192.168.10.254 lb01.lab.internal +short
# Query a particular record type
dig @192.168.10.254 lab.internal SOA
dig @192.168.10.254 lab.internal NS
dig @192.168.10.254 www.lab.internal CNAME
```