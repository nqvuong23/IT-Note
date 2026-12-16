## PHẦN 1: KHÁI NIỆM NỀN TẢNG

### Phân loại mạng theo quy mô

- **PAN (Personal Area Network)**: phạm vi vài mét, kết nối thiết bị cá nhân (tai nghe Bluetooth, smartwatch với điện thoại).
- **LAN (Local Area Network)**: phạm vi 1 toà nhà/văn phòng, tốc độ cao, thường do 1 tổ chức quản lý (Ethernet, Wi-Fi nội bộ). Chi phí thấp, bảo mật cao, quản lý dễ dàng
- **MAN (Metropolitan Area Network)**: phạm vi 1 thành phố, kết nối nhiều LAN lại (mạng cáp quang của ISP trong 1 thành phố, doanh nghiệp). 
- **WAN (Wide Area Network)**: phạm vi rộng (quốc gia, toàn cầu), điển hình là Internet; kết nối nhiều MAN/LAN qua đường truyền thuê riêng, MPLS, Internet công cộng, vệ tinh, cáp quang.

### Kiến trúc mạng: Edge Network vs Core Network

- **Edge Network**: phần mạng nằm ở "rìa", nơi thiết bị người dùng cuối (host, server) kết nối vào mạng — gồm access switch, access point, CPE, router biên.
- **Core Network**: phần "xương sống" trung tâm, gồm các router/switch tốc độ rất cao chỉ làm nhiệm vụ chuyển tiếp lưu lượng lớn giữa các vùng mạng, không xử lý logic cho từng client.

### Chuẩn hoá Internet: RFC & IETF

- **IETF (Internet Engineering Task Force)**: tổ chức xây dựng và duy trì các chuẩn kỹ thuật cho Internet (giao thức, định dạng dữ liệu...).
- **RFC (Request for Comments)**: tài liệu chính thức mô tả 1 chuẩn/giao thức (vd RFC 791 – IPv4, RFC 793 – TCP, RFC 5424 – Syslog). Khi 1 RFC được chấp nhận rộng rãi, nó trở thành **Internet Standard**.
- Đây là cách Internet vận hành "phi tập trung" nhưng vẫn tương thích: ai cũng có thể implement theo RFC.

### Network Topology

- **Bus**: tất cả thiết bị dùng chung 1 đường trục (cáp đồng trục); rẻ nhưng 1 điểm đứt là toàn mạng down, dễ đụng độ tín hiệu (collision).
- **Star**: các thiết bị nối về 1 điểm trung tâm (switch/hub); dễ quản lý, lỗi 1 nhánh không ảnh hưởng nhánh khác — mô hình phổ biến nhất hiện nay.
- **Ring**: các thiết bị nối thành vòng khép kín, dữ liệu đi theo 1 chiều (hoặc 2 chiều với dual-ring); từng dùng trong Token Ring/FDDI.
- **Mesh**: mỗi thiết bị nối trực tiếp tới nhiều/tất cả thiết bị khác → độ dự phòng (redundancy) cao nhất, chi phí cáp cao nhất. Có **Full Mesh** và **Partial Mesh**.
- **Tree**: kết hợp nhiều Star phân theo cấp bậc (giống cấu trúc cây phả hệ) — mô hình LAN doanh nghiệp thực tế thường theo dạng này (Access–Distribution–Core).
- **Hybrid**: phối hợp nhiều tô-pô trên tuỳ nhu cầu thực tế — hầu hết mạng doanh nghiệp là Hybrid.

![[Pasted image 20261007211839.png]]

### Mô hình giao tiếp giữa các máy

1. **Client – Server Model**

- Server tập trung cung cấp tài nguyên/dịch vụ (web, database, file...), Client gửi yêu cầu và nhận kết quả.
- Ưu điểm: dễ quản lý tập trung, bảo mật, backup. Nhược điểm: server là điểm chịu tải/lỗi trung tâm (SPOF nếu không có dự phòng).

2. **Peer-to-Peer (P2P) Model**

- Mọi node vừa là client vừa là server (peer), chia sẻ tài nguyên trực tiếp cho nhau, không cần server trung tâm.
- **BitTorrent**: giao thức P2P chia file thành nhiều "piece", peer tải piece từ nhiều nguồn cùng lúc rồi cũng upload lại cho peer khác.
- **Tit-for-tat**: chiến lược trao đổi có qua có lại của BitTorrent — peer nào upload cho mình nhiều thì mình cũng ưu tiên upload lại, hạn chế "free-rider" (chỉ tải không chia sẻ).
- **DHT (Distributed Hash Table)**: cơ chế lưu trữ ánh xạ (key → giá trị/vị trí peer) phân tán trên nhiều node, dùng để tìm peer nào đang giữ file mà không cần server tra cứu trung tâm.
- **Circular DHT**: một cách tổ chức DHT theo vòng logic (mỗi node biết node kế tiếp), ví dụ mô hình Chord — tra cứu theo bước nhảy quanh vòng để tìm đúng node giữ key.
- **Peer churn**: hiện tượng peer liên tục vào/ra mạng P2P bất kỳ lúc nào → hệ thống DHT phải tự cập nhật lại bảng định tuyến liên tục để vẫn hoạt động đúng.

### Kiến trúc mạng doanh nghiệp

1. **Two-tier (Collapsed Core)**:

- Chỉ có 2 lớp: **Access** (nơi thiết bị đầu cuối cắm vào) và **Distribution/Core gộp chung** (collapsed core).
- Phù hợp doanh nghiệp vừa và nhỏ, 1 toà nhà — tiết kiệm chi phí vì không cần mua thêm lớp core riêng.
- Nhược điểm: khi mở rộng nhiều toà nhà, số link giữa các distribution switch tăng rất nhanh (full mesh) → khó quản lý.

2. **Three-tier (Access – Distribution – Core)**:

- **Access layer**: kết nối end device (PC, IP phone, AP, máy in); cung cấp PoE, VLAN, port security, QoS marking.
- **Distribution layer**: gom các access switch lại; là ranh giới Layer 2/Layer 3 (inter-VLAN routing, SVI, FHRP), áp policy (ACL, QoS), tổng hợp route (summarization).
- **Core layer**: "xương sống" tốc độ cao nối các distribution block; nguyên tắc **chuyển tiếp thật nhanh, không xử lý nặng** (tránh ACL phức tạp), ưu tiên dự phòng và hội tụ nhanh.
- Phù hợp campus lớn nhiều toà nhà, dễ mở rộng theo từng "block".

3. **Spine–Leaf (kiến trúc Data Center hiện đại)**:

- **Leaf switch**: nối server/storage (giống access). **Spine switch**: xương sống, **mọi leaf nối tới mọi spine**, spine không nối với nhau, leaf không nối với nhau.
- Lợi ích: mọi server đi tới server khác luôn qua đúng **leaf → spine → leaf** (số hop cố định, độ trễ dự đoán được), tối ưu cho traffic **East–West** (server ↔ server) vốn chiếm đa số trong data center.
- Mở rộng dễ: thiếu băng thông thì thêm spine, thiếu cổng thì thêm leaf.

![[Pasted image 20261007212532.png]]

### WAN, SOHO, On-premises vs Cloud

- **WAN**: kết nối các chi nhánh ở xa qua leased line, MPLS, Metro Ethernet, Internet VPN, SD-WAN.
- **SOHO (Small Office/Home Office)**: mạng nhỏ, thường chỉ 1 thiết bị "all-in-one" (router + switch + AP + firewall + DHCP + NAT) do nhà mạng cấp.
- **On-premises**: hạ tầng đặt tại cơ sở của doanh nghiệp, tự mua và vận hành. 
- **Cloud**: thuê hạ tầng của nhà cung cấp (AWS, Azure, GCP) theo mô hình IaaS (thuê máy ảo, mạng) / PaaS (thuê nền tảng chạy ứng dụng) / SaaS (dùng phần mềm hoàn chỉnh, ví dụ Gmail).

### Network Design Best Practice

```
                    Internet
                       |
                  [ISP Router]
                       |
                  [Edge Router]
                       |
                  [Firewall]
                       |
                [L3 Core Switch]
                  /           \
             VLAN 10          VLAN 20
              Server           Client
                |                |
          [L2 Switch]       [L2 Switch]
           /    |    \       /    |    \
        Web   DB   NFS    PC1   PC2   PC3
```

- **ISP Router**: điểm kết nối ra Internet do nhà mạng quản lý.
- **Edge Router**: router biên của tổ chức, xử lý định tuyến ra ngoài (NAT, có thể chạy BGP nếu dùng nhiều ISP).
- **Firewall**: kiểm soát traffic ra/vào trước khi vào mạng nội bộ; thực tế thường thêm vùng **DMZ** cho server public.
- **L3 Core Switch**: vừa switch vừa định tuyến giữa các VLAN (inter-VLAN routing qua SVI) với tốc độ phần cứng.
- **VLAN 10 / VLAN 20**: tách biệt vùng Server và vùng Client về mặt logic → giảm broadcast domain, dễ áp ACL giữa 2 vùng.
- **L2 Switch**: access switch, nơi thiết bị đầu cuối cắm dây trực tiếp.
- Các nguyên tắc đi kèm: **dự phòng** (2 core switch, 2 đường uplink, FHRP), **phân lớp rõ ràng**, **tách VLAN theo chức năng**, **quản trị out-of-band**, **đồng bộ NTP + tập trung Syslog/SNMP**.

### Host & ISP

- **Host**: bất kỳ thiết bị đầu-cuối nào tham gia mạng và có địa chỉ IP riêng (PC, server, điện thoại, IoT...).
- **ISP (Internet Service Provider)**: nhà cung cấp dịch vụ kết nối Internet cho host/tổ chức; các ISP kết nối với nhau tạo thành "mạng của các mạng" chính là Internet.

### Switching tổng quan (khái niệm truyền dữ liệu trên mạng WAN)

> Đây là khái niệm **cách mạng vận chuyển dữ liệu** ở tầm vĩ mô, khác với "switch" là thiết bị hay "switching fabric" bên trong router (cả 2 xem Phần 3 — Network Device).

- **Circuit Switching**: thiết lập 1 kênh truyền cố định, dành riêng (dedicated) cho 2 bên trong suốt phiên liên lạc trước khi truyền dữ liệu — giống mạng điện thoại truyền thống.
- **FDM (Frequency Division Multiplexing)**: chia băng tần thành nhiều dải tần nhỏ, mỗi kênh liên lạc dùng 1 dải tần riêng cùng lúc.
- **TDM (Time Division Multiplexing)**: chia thời gian thành các khe (slot), mỗi kênh liên lạc được cấp 1 khe thời gian cố định luân phiên.
- Ưu điểm: chất lượng ổn định do có dải riêng. Nhược điểm: lãng phí tài nguyên khi kênh không có dữ liệu để gửi (vẫn giữ chỗ).
- **Packet Switching**: dữ liệu được chia thành các gói (packet) nhỏ, mỗi gói tự tìm đường đi qua mạng, có thể đi khác đường và chia sẻ băng thông với gói khác (không giữ chỗ cố định) — đây là cách Internet hoạt động.
- **Queueing**: khi nhiều gói đến 1 router/switch cùng lúc, gói phải xếp hàng trong buffer chờ được xử lý → nguyên nhân chính gây trễ hàng đợi (queueing delay) và có thể **rớt gói (packet loss)** nếu buffer đầy.

### Bandwidth vs Throughput

- **Bandwidth**: khả năng truyền tải **tối đa lý thuyết** của 1 đường truyền (đơn vị bps, Mbps, Gbps) — giống "độ rộng của đường".
- **Throughput**: tốc độ truyền dữ liệu **thực tế đo được**, luôn ≤ Bandwidth do ảnh hưởng bởi độ trễ, tắc nghẽn, lỗi đường truyền, overhead giao thức — giống "số xe thực tế chạy qua đường mỗi giây".

### Routing vs Forwarding 

- **Routing**: quá trình **xây dựng bảng định tuyến** — router trao đổi thông tin với nhau (qua giao thức định tuyến) để biết đường nào tốt nhất tới từng mạng đích. Đây là hoạt động ở **control plane**.
- **Forwarding**: hành động **thực thi** — khi 1 gói tin đến, router tra bảng định tuyến đã có sẵn và đẩy gói ra đúng cổng tương ứng. Đây là hoạt động ở **data plane**, xảy ra cho từng gói tin, tốc độ phải rất nhanh.
- Chi tiết thuật toán routing: xem **Layer 3**; cấu trúc bên trong router: xem **Phần 3 — Network Device**.

### Trễ mạng (Delay) & Mất gói tin (Packet Loss) 

**Công thức tổng quát:**
- Độ trễ tại 1 node (1 chặng/hop): **d_nodal = d_proc + d_queue + d_trans + d_prop**.
- Độ trễ đầu-cuối (end-to-end) qua N router ≈ tổng d_nodal của từng chặng.

**4 thành phần của độ trễ**:
1. **Processing delay (d_proc)**: thời gian router kiểm tra header, kiểm tra lỗi bit, tra bảng định tuyến để chọn cổng ra — rất nhỏ (cỡ µs).
2. **Queueing delay (d_queue)**: thời gian gói nằm chờ trong hàng đợi của cổng ra — **biến động nhiều nhất**, phụ thuộc mức độ tắc nghẽn tại từng thời điểm.
3. **Transmission delay (d_trans = L/R)**: thời gian "đẩy" toàn bộ L bit của gói lên đường truyền tốc độ R bit/s.
- Ví dụ: gói 1500 byte = 12.000 bit trên link 10 Mbps → 12.000 / 10.000.000 = 1,2 ms.
1. **Propagation delay (d_prop = d/s)**: thời gian tín hiệu di chuyển vật lý qua khoảng cách d với tốc độ lan truyền s (~2×10⁸ m/s trong cáp).
- Ví dụ: 1000 km cáp quang → 10⁶ / (2×10⁸) = 5 ms.
- Phân biệt dễ nhầm: **d_trans** phụ thuộc kích thước gói và băng thông, **không phụ thuộc khoảng cách**; **d_prop** phụ thuộc khoảng cách, **không phụ thuộc kích thước gói**.

**Traffic intensity (cường độ lưu lượng):**
- **Traffic intensity = L·a / R** (a = số gói đến trung bình mỗi giây).
- Nếu ≈ 0 → gần như không phải chờ; tiến gần 1 → queueing delay tăng vọt; **> 1** → gói đến nhanh hơn khả năng gửi đi, hàng đợi tăng mãi → rớt gói. Nguyên tắc thiết kế: **không để traffic intensity vượt 1**.

**Jitter**:
- Là **độ biến thiên của độ trễ** giữa các gói liên tiếp (gói 1 trễ 20 ms, gói 2 trễ 45 ms → jitter lớn).
- Ảnh hưởng nặng tới thoại/video (tiếng bị giật, méo) → được xử lý bằng **jitter buffer** ở đầu nhận và QoS trên đường truyền.

**Packet Loss**
- Xảy ra khi **buffer đầy** (hàng đợi tràn) nên gói đến sau bị loại bỏ (tail drop), hoặc gói bị lỗi bit không sửa được (FCS sai).
- Gói bị mất có thể được gửi lại bởi tầng trên (TCP) hoặc bỏ qua luôn (UDP).
- TCP dùng mất gói làm **tín hiệu tắc nghẽn** để giảm tốc độ gửi (xem Congestion Control ở Layer 4).

**Công cụ đo lường thực tế**:
- `ping` đo RTT và tỉ lệ mất gói; `traceroute`/`tracert` xem độ trễ từng chặng; `mtr` (Linux) kết hợp cả 2 theo thời gian thực; `iperf3` đo throughput.

### HOL Blocking (Head-of-Line Blocking) 

- **Là gì**: hiện tượng phần tử **đứng đầu hàng đợi bị kẹt** làm **chặn luôn tất cả phần tử phía sau**, dù các phần tử phía sau lẽ ra đã có thể được xử lý.
- Xuất hiện ở 3 ngữ cảnh quen thuộc:
- **Router/Switch (cổng vào)**: gói đầu hàng đợi chờ cổng ra đang bận → gói phía sau (muốn tới cổng ra đang rảnh) cũng phải chờ (xem Router ở Phần 3).
- **HTTP/1.1**: trên 1 kết nối, response phải trả về **theo đúng thứ tự** request → 1 response chậm chặn các response sau. HTTP/2 giải quyết bằng multiplexing.
- **TCP**: TCP giao dữ liệu cho ứng dụng **đúng thứ tự byte** → 1 segment bị mất khiến mọi dữ liệu đến sau (dù của stream HTTP/2 khác) phải chờ gửi lại. HTTP/3 (QUIC) giải quyết bằng các stream độc lập trên UDP.
- Cách khắc phục chung: dùng **nhiều hàng đợi độc lập** (Virtual Output Queue ở switch, multiplexing stream ở HTTP/2, stream độc lập ở QUIC/SCTP).

### Buffer

- Vùng nhớ đệm tạm dùng để chứa dữ liệu trong lúc chờ xử lý/truyền đi tiếp — xuất hiện ở **nhiều layer khác nhau**: buffer tại cổng vào/ra của router, buffer trong card mạng/switch (xem Phần 3 — Network Device), buffer của socket TCP (Layer 4), buffer trình duyệt khi stream video (Layer 7).
- Buffer quá nhỏ → dễ rớt gói khi traffic tăng đột biến (burst). Buffer quá lớn → gây hiện tượng **Bufferbloat** (trễ tăng cao dù không rớt gói).

### QoS Policy (Quality of Service) 

**QoS là gì & vì sao cần**:
- Tập hợp cơ chế giúp **ưu tiên traffic quan trọng** (thoại, video, ứng dụng nghiệp vụ) khi băng thông không đủ cho tất cả — QoS **không tạo thêm băng thông**, chỉ quyết định **ai được ưu tiên khi nghẽn**.
- 4 đặc tính QoS quản lý: **Bandwidth**, **Delay (latency)**, **Jitter**, **Packet Loss**.
- Khuyến nghị điển hình cho thoại (VoIP): độ trễ 1 chiều ≤ 150 ms, jitter ≤ 30 ms, mất gói ≤ 1%.

**3 mô hình QoS**:
- **Best Effort**: không có QoS, mọi gói như nhau (mặc định của Internet).
- **IntServ**: ứng dụng xin "đặt chỗ" băng thông trước trên toàn đường đi (giao thức RSVP) — chính xác nhưng khó mở rộng.
- **DiffServ**: phân loại và đánh dấu gói theo lớp dịch vụ, mỗi thiết bị tự xử lý theo dấu đó (per-hop behavior) — **mô hình phổ biến nhất hiện nay**.

**Workflow QoS (DiffServ) trên đường đi của gói**:
1. **Classification (phân loại)**: nhận diện gói thuộc loại traffic nào dựa vào ACL (IP/port), interface, hoặc NBAR (nhận diện ứng dụng sâu tới Layer 7).
2. **Marking (đánh dấu)**: ghi giá trị ưu tiên vào header để các thiết bị phía sau không phải phân loại lại.
- **Layer 2 – CoS**: 3 bit PCP trong tag 802.1Q (giá trị 0–7), chỉ tồn tại trên trunk link.
- **Layer 3 – DSCP**: 6 bit trong trường ToS của IP header (0–63), đi xuyên suốt qua router. Giá trị hay gặp: **EF = 46** (thoại), **AFxy** (nhóm lớp đảm bảo, ví dụ AF41 cho video), **CS** (Class Selector, tương thích IP Precedence cũ), **0 = Default/Best Effort**.
1. **Trust boundary**: điểm mà từ đó mạng **tin tưởng** giá trị marking của gói (thường đặt tại IP phone hoặc access switch) — marking do PC người dùng tự gắn thường bị ghi đè để tránh lạm dụng.
2. **Queueing & Scheduling (xếp hàng khi nghẽn)**:
- **CBWFQ**: chia hàng đợi theo class, mỗi class được đảm bảo 1 tỉ lệ băng thông tối thiểu.
- **LLQ (Low Latency Queueing)**: CBWFQ + 1 hàng đợi **ưu tiên tuyệt đối (priority queue)** cho thoại/video — luôn được gửi trước nhưng bị giới hạn băng thông để không "bỏ đói" các class khác.
1. **Congestion Avoidance**: chủ động drop sớm một số gói TCP ít quan trọng trước khi hàng đợi đầy (**WRED**) → tránh **TCP global synchronization** (tất cả luồng TCP cùng giảm tốc rồi cùng tăng tốc gây dao động).
2. **Policing & Shaping (giới hạn tốc độ)**:
- **Policing**: traffic vượt ngưỡng bị **drop hoặc đánh dấu lại** ngay → không thêm trễ nhưng gây mất gói; thường dùng ở phía ISP (chiều vào).
- **Shaping**: traffic vượt ngưỡng được **đưa vào buffer gửi dần** → mượt hơn, không mất gói nhưng thêm trễ; thường dùng ở phía khách hàng (chiều ra) để khớp tốc độ cam kết với ISP.

### VPN (Virtual Private Network) 

**VPN là gì**:
- Tạo 1 **đường hầm (tunnel) mã hoá** qua mạng công cộng (Internet) để 2 điểm/2 mạng ở xa giao tiếp như đang ở cùng 1 mạng riêng.
- Cung cấp: **Confidentiality** (mã hoá), **Integrity** (chống sửa đổi), **Authentication** (xác thực 2 đầu), **Anti-replay** (chống phát lại gói cũ).

**Phân loại theo mục đích**:
- **Site-to-Site VPN**: nối 2 mạng (trụ sở ↔ chi nhánh) thông qua 2 gateway (router/firewall); người dùng không cần cài gì, mọi traffic giữa 2 mạng tự động đi qua tunnel. Công nghệ điển hình: **IPsec**, **GRE over IPsec**, **DMVPN** (nhiều chi nhánh tự tạo tunnel động với nhau).
- **Remote Access VPN**: 1 người dùng từ xa kết nối vào mạng công ty.
- **Client-based**: cài phần mềm VPN client (Cisco Secure Client/AnyConnect, OpenVPN, WireGuard) → tạo tunnel SSL/TLS hoặc IPsec.
- **Clientless**: truy cập qua trình duyệt (SSL VPN portal), chỉ dùng được ứng dụng web.

**Các công nghệ/giao thức VPN phổ biến**:
- **IPsec**: bảo mật ở Layer 3, chuẩn phổ biến nhất cho site-to-site (chi tiết ở Layer 3).
- **SSL/TLS VPN**: dùng TLS (port 443) → dễ đi qua firewall/NAT, phổ biến cho remote access.
- **WireGuard**: VPN hiện đại, mã nguồn gọn, hiệu năng cao, chạy trên UDP.
- **L2TP/IPsec**: L2TP tạo tunnel, IPsec lo mã hoá. **PPTP**: đời cũ, không còn an toàn (xem Layer 5).
- **GRE**: chỉ tạo tunnel, **không mã hoá**, nhưng mang được multicast/giao thức định tuyến → thường kết hợp GRE over IPsec.
- **MPLS VPN**: VPN do nhà mạng cung cấp trên hạ tầng MPLS riêng, không mã hoá nhưng tách biệt lưu lượng giữa các khách hàng.

**Full tunnel vs Split tunnel**:
- **Full tunnel**: mọi traffic của client (kể cả truy cập Internet) đều đi qua VPN về công ty → an toàn, dễ kiểm soát nhưng tốn băng thông công ty.
- **Split tunnel**: chỉ traffic tới mạng công ty đi qua VPN, traffic Internet đi thẳng → nhẹ tải nhưng kém kiểm soát hơn.

### VPS (Virtual Private Server)

- Một máy chủ vật lý được ảo hoá thành nhiều máy chủ độc lập nhỏ hơn (mỗi VPS có OS, tài nguyên CPU/RAM/disk riêng), cho thuê với chi phí thấp hơn máy chủ vật lý riêng (dedicated server) nhưng vẫn có toàn quyền quản trị (root/admin) — khác với shared hosting (không có quyền admin) và cloud instance (linh hoạt scale hơn).

### NFV

- NFV (Network Functions Virtualization): là công nghệ **ảo hóa các chức năng mạng** — thay vì dùng thiết bị phần cứng chuyên dụng (appliance) để thực hiện các chức năng như firewall, router, load balancer, VPN gateway..., các chức năng này được chạy dưới dạng **phần mềm (Virtual Network Function- VNF)** trên các server thông thường (x86 commodity hardware).
- Trước NFV (mô hình truyền thống): Mỗi chức năng mạng = 1 thiết bị phần cứng riêng (Router vật lý, Firewall vật lý, load balancer vật lý, vpn gateway vật lý). Nhược điểm:
	- Tốn chi phí mua nhiều thiết bị chuyên dụng
	- Khó mở rộng (scale) — muốn tăng công suất phải mua thêm thiết bị
	- Triển khai dịch vụ mới mất nhiều thời gian (đặt hàng, lắp đặt phần cứng)
	- Chiếm nhiều không gian, điện năng, làm mát trong datacenter
- Sau NFV: Server x86 thông thường chạy nhiều VNF dưới dạng phần mềm. `Server` → chạy: VNF Router + VNF Firewall + VNF Load Balancer + VNF VPN (dưới dạng VM hoặc container). Ưu điểm:
	- Giảm chi phí phần cứng chuyên dụng
	- Triển khai/mở rộng nhanh (chỉ cần deploy thêm VM/container, không cần mua thiết bị)
	- Linh hoạt, dễ dàng thử nghiệm, nâng cấp phần mềm
	- Tận dụng hạ tầng cloud/ảo hóa có sẵn
- Ví dụ các VNF phổ biến: 
	- Virtual Firewall (vFirewall)
	- Virtual Router (vRouter)
	- Virtual Load Balancer (vLB)
	- Virtual VPN Gateway
	- Virtual EPC (Evolved Packet Core) — dùng trong mạng di động 4G/5G
- **Lưu ý:** NFV và SDN thường đi cùng nhau nhưng là 2 khái niệm khác nhau — NFV tập trung vào **cái gì chạy** (chức năng mạng dưới dạng phần mềm), còn SDN tập trung vào **cách điều khiển/quản lý traffic** trong mạng. Chúng bổ trợ cho nhau nhưng không bắt buộc phải dùng chung.

### Unicast, Broadcast, Multicast, Anycast

Unicast (One-to-One)

- **Nguyên lý:** Địa chỉ IP đích thuộc về một giao diện mạng (interface) vật lý hoặc ảo duy nhất.
- **Ưu điểm:** Đơn giản, độ tin cậy cao, dễ kiểm soát luồng dữ liệu (TCP 3-way handshake, retransmission).
- **Hạn chế:** Khi truyền phát nội dung đồng thời cho hàng nghìn người (như xem bóng đá trực tiếp), server phải nhân bản dữ liệu hàng nghìn lần, làm cạn kiệt băng thông upload tại nguồn.


Broadcast (One-to-All)

- **Nguyên lý:** Gói tin có IP đích là địa chỉ broadcast (như `255.255.255.255` hoặc Subnet Directed Broadcast như `192.168.1.255`) và MAC đích là `FF:FF:FF:FF:FF:FF`.
- **Ưu điểm:** Dễ dàng tìm kiếm tài nguyên mạng khi chưa biết chính xác địa chỉ của đối tượng (dùng trong khởi tạo mạng).
- **Hạn chế:** Tạo ra bão broadcast (_Broadcast Storm_), tiêu tốn tài nguyên xử lý của mọi host trong mạng. Vì lý do này, **IPv6 đã loại bỏ hoàn toàn Broadcast** và thay thế bằng Multicast (ví dụ: All-Nodes Multicast `ff02::1`).

Multicast (One-to-Many)

- **Nguyên lý:** Gói tin gửi tới một địa chỉ nhóm (Class D `224.0.0.0/4` trên IPv4 hoặc `ff00::/8` trên IPv6). Chỉ những host chủ động gửi bản tin xin gia nhập (IGMP Join trên IPv4, MLD Report trên IPv6) mới nhận dữ liệu.
- **Ưu điểm:** Tối ưu băng thông mạng tối đa; switch/router chỉ nhân bản gói tin tại các port thực sự có thành viên đăng ký.
- **Hạn chế:** Cấu hình phức tạp trên hạ tầng L2/L3 (cần bật IGMP Snooping, PIM), hầu hết các ISP công cộng chặn lưu lượng Multicast qua Internet công cộng.

Anycast (One-to-Nearest)

- **Nguyên lý:** **Nhiều máy chủ ở các vị trí địa lý khác nhau được cấu hình cùng một địa chỉ IP duy nhất**. Khi một client gửi yêu cầu đến IP đó, các router định tuyến (sử dụng giao thức BGP trên Internet hoặc OSPF/IS-IS trong nội bộ) sẽ tự động dẫn đường gói tin đến máy chủ có chi phí định tuyến (metric / AS-Path) ngắn nhất.
- **Ưu điểm:**
- **Giảm độ trễ (Latency):** Người dùng ở Việt Nam truy cập `8.8.8.8` sẽ trỏ đến node Google tại Singapore/Việt Nam thay vì sang tận Mỹ.
- **Chống DDoS & Dự phòng:** Nếu một cụm máy chủ Anycast bị tấn công hoặc sập, BGP rút route (withdraw) và lưu lượng tự động dồn sang cụm máy chủ khả dụng gần nhất kế tiếp.
- **Hạn chế:** Khó duy trì kết nối trạng thái lâu dài (Stateful TCP connection) nếu bảng định tuyến mạng thay đổi giữa chừng (Route Flapping làm gói tin bị chuyển sang server khác). Do đó, Anycast hoạt động lý tưởng nhất trên nền UDP (như DNS) hoặc HTTP request ngắn.


**HSRP (Hot Standby Router Protocol):** 

- là giao thức độc quyền của Cisco (thuộc nhóm FHRP – First Hop Redundancy Protocol), được thiết kế nhằm cung cấp tính dự phòng (redundancy) cho Default Gateway trong mạng LAN.
- HSRP cho phép nhiều router hoặc switch Layer 3 hoạt động cùng nhau để tạo thành một **router ảo (Virtual Router)** với một địa chỉ IP ảo (Virtual IP) và MAC ảo (Virtual MAC). Các thiết bị đầu cuối (host/PC) sẽ trỏ Default Gateway về IP ảo này.
- Cách hoạt động: Trong một nhóm HSRP (HSRP Group), các router sẽ bầu chọn theo các vai trò:
	- **Active Router:** Chịu trách nhiệm chính nhận và chuyển tiếp gói tin gửi tới Virtual IP/MAC.
	- **Standby Router:** Theo dõi Active Router qua các gói tin trao đổi định kỳ (_Hello packets_). Nếu Active gặp sự cố, Standby sẽ ngay lập tức đứng lên thay thế làm Active.
	- **Listening/Other Routers:** Các router còn lại trong cùng nhóm (nếu có), sẵn sàng trở thành Standby nếu Standby hiện tại trở thành Active.
- Tiêu chí bầu chọn & Cơ chế Preempt: 
	- Bầu chọn Active/Standby: Dựa vào giá trị **Priority** (mặc định là `100`, dải từ 0 đến 255). Router có Priority cao nhất sẽ trở thành Active.Nếu Priority bằng nhau, router có **IP vật lý trên interface cao hơn** sẽ thắng.
	- Cơ chế Preempt (Chiếm quyền): Theo mặc định, nếu một router có Priority cao hơn khởi động lại hoặc gia nhập mạng sau, nó **sẽ không** tự động giành lại quyền Active nếu router hiện tại vẫn sống. Cần bật tính năng `standby <group> preempt` để router có độ ưu tiên cao hơn chủ động lấy lại vai trò Active khi hồi phục.

---
## PHẦN 2: MÔ HÌNH OSI 7 TẦNG

### Tổng quan mô hình OSI 

| Layer | Tên          | PDU                            | Vai trò chính                                          |
|----- |------------ |------------------------------ |------------------------------------------------------ |
| 7     | Application  | Data/Message                   | Giao tiếp với ứng dụng (HTTP, DNS, SSH...)             |
| 6     | Presentation | Data                           | Mã hoá, nén, định dạng dữ liệu (TLS, MPEG)             |
| 5     | Session      | Data                           | Thiết lập/duy trì/kết thúc phiên làm việc              |
| 4     | Transport    | Segment (TCP) / Datagram (UDP) | Truyền giữa 2 tiến trình, đánh số port, truyền tin cậy |
| 3     | Network      | Packet                         | Đánh địa chỉ logic (IP), định tuyến liên mạng          |
| 2     | Data Link    | Frame                          | Đánh địa chỉ vật lý (MAC), truyền trong 1 mạng cục bộ  |
| 1     | Physical     | Bit                            | Truyền tín hiệu thô qua cáp/sóng                       |

- Mẹo nhớ thứ tự từ L1 → L7: **"Please Do Not Throw Sausage Pizza Away"** (Physical, Data Link, Network, Transport, Session, Presentation, Application).
- 4 tầng dưới (L1–L4) do hệ điều hành + phần cứng mạng xử lý; 3 tầng trên (L5–L7) chủ yếu do ứng dụng xử lý.
- Giá trị lớn nhất của OSI khi làm thực tế: **troubleshoot từ dưới lên** — cáp/đèn link (L1) → MAC/VLAN/STP (L2) → IP/route (L3) → port/firewall (L4) → ứng dụng (L7).

**Encapsulation & De-encapsulation:** 

**Khái niệm**:
- **Encapsulation (máy gửi)**: dữ liệu đi từ L7 xuống L1, mỗi tầng **thêm header** (L2 thêm cả trailer FCS) của riêng mình vào dữ liệu nhận từ tầng trên.
- **De-encapsulation (máy nhận)**: đi ngược từ L1 lên L7, mỗi tầng **bóc header** tương ứng của mình rồi chuyển phần còn lại lên tầng trên.
- Mỗi tầng chỉ "nói chuyện" với **tầng cùng cấp** ở thiết bị bên kia (peer-to-peer communication) thông qua header của mình.

**Workflow: PC mở trang web ở mạng khác**:

> PC A `192.168.1.10` (MAC `AA`) → Router (cổng LAN `192.168.1.1`, MAC `R1`) → ... → Web Server `203.0.113.80`.

1. **L7**: trình duyệt tạo HTTP request `GET /index.html`.
2. **L4**: thêm TCP header — src port ngẫu nhiên `51000`, dst port `80` → thành **Segment**.
3. **L3**: thêm IP header — src IP `192.168.1.10`, dst IP `203.0.113.80` → thành **Packet**.
4. **L2**: PC so sánh dst IP với subnet của mình → khác mạng → cần gửi cho **default gateway**; dùng ARP để lấy MAC gateway, thêm Ethernet header — src MAC `AA`, dst MAC `R1` + trailer FCS → thành **Frame**.
5. **L1**: NIC chuyển frame thành tín hiệu điện/quang/sóng.
6. **Tại router**: bóc L2 → đọc L3 (dst IP) → tra bảng định tuyến → giảm TTL → **đóng frame L2 mới** với src MAC = cổng ra của router, dst MAC = thiết bị kế tiếp → gửi đi. Lặp lại ở mỗi router.
7. **Tại server**: de-encapsulation L1 → L7, web server nhận được request HTTP.
- **Điểm mấu chốt cần nhớ**: **IP nguồn/đích giữ nguyên suốt hành trình** (trừ khi đi qua NAT), còn **MAC nguồn/đích thay đổi ở từng chặng** — IP giống "địa chỉ nhà người nhận" ghi trên bưu kiện, MAC giống "địa chỉ trạm trung chuyển kế tiếp".

---
### LAYER 7 — APPLICATION

> Tầng giao tiếp trực tiếp với ứng dụng người dùng; mỗi giao thức tầng này định nghĩa **kiểu message, cú pháp, ý nghĩa và quy tắc trao đổi** giữa client và server. (Thiết bị liên quan tầng 4–7 như Firewall, Load Balancer, Proxy xem **Phần 3**.)

#### HTTP

 **HTTP là gì**:
- Giao thức nền tảng của Web, hoạt động theo mô hình **Request – Response**: client (trình duyệt, app, curl) gửi request, server (Nginx, Apache, IIS) trả response.
- Chạy trên **TCP port 80** (HTTP/1.x, HTTP/2) hoặc **UDP 443 qua QUIC** (HTTP/3).
- Là giao thức **stateless**: server không tự nhớ gì về request trước → muốn "nhớ" người dùng (đăng nhập, giỏ hàng) phải dùng **Cookie/Session/Token**.
- Là giao thức dạng **text** (HTTP/1.x) — đọc được bằng mắt; từ HTTP/2 chuyển sang dạng **binary**.

 **Cấu trúc HTTP Request**:
 
```
GET /products?id=10 HTTP/1.1          ← Request line: Method + Path + Version
Host: www.example.com                 ← Header (bắt buộc từ HTTP/1.1)
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: sessionid=abc123
Connection: keep-alive
                                      ← Dòng trống ngăn cách header và body
(body- thường có với POST/PUT)
```

- **Request line**: gồm Method (hành động), Path (tài nguyên), HTTP version.
- **Headers**: các cặp `Key: Value` mô tả thêm về request.
- **Body**: dữ liệu gửi lên server (form, JSON, file upload).

 **Cấu trúc HTTP Response**:
 
```
HTTP/1.1 200 OK                       ← Status line: Version + Status code + Reason
Content-Type: text/html; charset=UTF-8
Content-Length: 1256
Cache-Control: max-age=3600
Set-Cookie: sessionid=abc123; HttpOnly; Secure

<html>...</html>                      ← Body
```

 **HTTP Methods:**
- **GET**: lấy tài nguyên; tham số nằm trên URL (query string); **safe** (không thay đổi dữ liệu) và **idempotent**.
- **POST**: gửi dữ liệu để tạo mới/xử lý (submit form, tạo đơn hàng); dữ liệu nằm trong body; **không idempotent** (gửi 2 lần có thể tạo 2 đơn).
- **PUT**: thay thế **toàn bộ** tài nguyên; idempotent.
- **PATCH**: cập nhật **một phần** tài nguyên.
- **DELETE**: xoá tài nguyên; idempotent.
- **HEAD**: giống GET nhưng chỉ trả header, không trả body (kiểm tra tài nguyên tồn tại/kích thước).
- **OPTIONS**: hỏi server hỗ trợ những method nào (dùng trong CORS preflight).
- *Idempotent* = gọi 1 lần hay nhiều lần thì trạng thái cuối trên server vẫn như nhau.

 **HTTP Status Code**:
- **1xx – Informational**: `101 Switching Protocols` (nâng cấp lên WebSocket).
- **2xx – Success**: `200 OK`, `201 Created` (tạo mới thành công), `204 No Content`.
- **3xx – Redirection**: `301 Moved Permanently` (chuyển hẳn, ví dụ HTTP → HTTPS), `302 Found` (chuyển tạm), `304 Not Modified` (dùng lại bản cache).
- **4xx – Lỗi phía client**: `400 Bad Request`, `401 Unauthorized` (chưa xác thực), `403 Forbidden` (đã xác thực nhưng không có quyền), `404 Not Found`, `405 Method Not Allowed`, `429 Too Many Requests` (bị rate-limit).
- **5xx – Lỗi phía server**: `500 Internal Server Error`, `502 Bad Gateway` (reverse proxy nhận response lỗi từ backend), `503 Service Unavailable` (quá tải/bảo trì), `504 Gateway Timeout` (backend phản hồi quá chậm).
- Mẹo troubleshoot: **4xx → kiểm tra request/quyền của client; 502/504 → kiểm tra kết nối từ proxy/LB tới backend; 500 → xem log ứng dụng**.

 **HTTP Headers quan trọng:**
- **Host**: tên miền đích → cho phép 1 server/1 IP chạy nhiều website (virtual hosting).
- **User-Agent**: thông tin trình duyệt/client.
- **Content-Type / Content-Length**: kiểu dữ liệu (`text/html`, `application/json`) và kích thước body.
- **Cookie / Set-Cookie**: client gửi cookie lên / server yêu cầu client lưu cookie.
- **Authorization**: thông tin xác thực (`Bearer <token>`, `Basic ...`).
- **Cache-Control, ETag, Last-Modified, If-Modified-Since, If-None-Match**: điều khiển cache (xem Web Caching).
- **Location**: URL đích khi redirect (3xx).
- **Connection: keep-alive / close**: giữ hay đóng kết nối TCP sau response.

 **Kết nối Non-persistent vs Persistent**:
- **Non-persistent (HTTP/1.0)**: mỗi object (file HTML, mỗi ảnh, mỗi file CSS) cần **1 kết nối TCP riêng**.
- Thời gian cho mỗi object ≈ **2 RTT + thời gian truyền file** (1 RTT bắt tay TCP + 1 RTT gửi request/nhận response).
- Trang có 10 ảnh → 11 lần bắt tay TCP → rất chậm và tốn tài nguyên server.
- **Persistent (mặc định từ HTTP/1.1)**: server **giữ kết nối TCP mở** sau response, các request tiếp theo dùng lại kết nối đó → mỗi object chỉ tốn ~**1 RTT**.
- **Pipelining (HTTP/1.1)**: gửi nhiều request liên tiếp không cần chờ response, nhưng response vẫn phải về **đúng thứ tự** → gặp **HOL blocking**, nên trình duyệt thực tế gần như không bật; thay vào đó trình duyệt mở ~6 kết nối song song tới mỗi domain.

 **HTTP/2**:
- **Binary framing**: message được chia thành các **frame** nhị phân nhỏ thay vì text.
- **Stream & Multiplexing**: nhiều request/response chạy **song song, đan xen** trên **1 kết nối TCP duy nhất**, mỗi cặp request/response là 1 stream có ID riêng → hết HOL blocking ở tầng HTTP.
- **HPACK header compression**: nén header, không gửi lặp lại header giống nhau → tiết kiệm băng thông.
- **Stream prioritization**: client gợi ý stream nào quan trọng hơn (CSS trước ảnh).
- **Server Push**: server chủ động đẩy tài nguyên client chắc chắn sẽ cần — hiện ít được dùng, nhiều trình duyệt đã bỏ hỗ trợ.
- Hạn chế còn lại: vẫn chạy trên TCP → 1 segment TCP bị mất làm **tất cả stream** phải chờ (HOL blocking ở tầng TCP).

 **HTTP/3**:
- Chạy trên **QUIC (UDP 443)** thay vì TCP (chi tiết QUIC ở Layer 4).
- Mỗi stream độc lập ở tầng transport → mất gói của stream này **không chặn** stream khác.
- **TLS 1.3 tích hợp sẵn** trong QUIC → thiết lập kết nối bảo mật chỉ 1 RTT, kết nối lại có thể **0-RTT**.
- **Connection migration**: kết nối định danh bằng Connection ID chứ không phải 4-tuple IP/port → chuyển từ Wi-Fi sang 4G không bị đứt kết nối.
- Nén header bằng **QPACK** (phiên bản HPACK thích hợp cho QUIC).

 **Workflow: điều gì xảy ra khi gõ `https://www.example.com` vào trình duyệt**:
1. **Phân tích URL**: xác định scheme `https` → port mặc định 443, host `www.example.com`, path `/`.
2. **Kiểm tra cache**: trình duyệt kiểm tra cache trang, danh sách HSTS (nếu domain bắt buộc HTTPS).
3. **Phân giải DNS**: cache trình duyệt → cache OS → file hosts → DNS resolver → ra địa chỉ IP (xem DNS).
4. **Gửi gói đầu tiên ra mạng**: OS xác định IP đích khác subnet → ARP tìm MAC của default gateway → frame gửi tới router → router NAT và định tuyến ra Internet.
5. **TCP 3-way handshake** tới IP:443 (hoặc QUIC handshake nếu HTTP/3).
6. **TLS handshake**: xác thực chứng chỉ server, thống nhất khoá phiên (xem Layer 6).
7. **Gửi HTTP request** (đã mã hoá): `GET / HTTP/2`, kèm Host, Cookie...
8. **Server xử lý**: request thường đi qua CDN/Load Balancer/Reverse Proxy → web server → application → database.
9. **Nhận HTTP response** (200 OK + HTML).
10. **Render trang**: trình duyệt phân tích HTML, phát hiện thêm CSS/JS/ảnh → gửi thêm request (dùng lại kết nối nhờ persistent/multiplexing).
11. **Kết thúc**: kết nối được giữ lại một thời gian (keep-alive) rồi đóng (TCP FIN).

#### HTTPS 

**HTTPS là gì**
- **HTTP chạy bên trong 1 kênh mã hoá TLS**, port mặc định **TCP 443**.
- Đảm bảo 3 yếu tố:
- **Confidentiality (bảo mật)**: người nghe lén (Wi-Fi công cộng, ISP) không đọc được nội dung.
- **Integrity (toàn vẹn)**: dữ liệu không bị sửa/chèn quảng cáo trên đường truyền.
- **Authentication (xác thực)**: đảm bảo đang nói chuyện đúng với server thật của domain nhờ **chứng chỉ số (certificate)** do CA ký.

**Workflow kết nối HTTPS**
1. Client phân giải DNS ra IP của server.
2. Thiết lập **TCP 3-way handshake** tới port 443.
3. **TLS handshake**: client gửi ClientHello (kèm **SNI** – tên miền muốn truy cập) → server trả chứng chỉ → client kiểm tra chứng chỉ (CA tin cậy? đúng tên miền? còn hạn?) → 2 bên tạo **session key** đối xứng (chi tiết ở Layer 6).
4. Mọi HTTP request/response sau đó được **mã hoá bằng session key**.
5. Kết thúc: gửi TLS close_notify rồi đóng TCP.

 **Những gì HTTPS bảo vệ và không bảo vệ**
- **Được mã hoá**: URL path, query string, header (kể cả Cookie), body.
- **Vẫn nhìn thấy được**: IP nguồn/đích, port, tên miền trong SNI (trừ khi dùng ECH), kích thước và thời điểm gửi gói.

**Các cơ chế đi kèm**
- **Redirect 301 HTTP → HTTPS**: server tự chuyển người dùng gõ `http://` sang `https://`.
- **HSTS (HTTP Strict Transport Security)**: header yêu cầu trình duyệt **luôn dùng HTTPS** cho domain trong 1 khoảng thời gian → chống tấn công hạ cấp (SSL stripping).
- **SSL/TLS termination**: Load Balancer/Reverse Proxy giải mã TLS thay cho backend (xem Phần 3).

#### Web & API

**URL / URI**
- **URI (Uniform Resource Identifier)**: chuỗi định danh 1 tài nguyên nói chung. Gồm 2 dạng con: **URL** (cho biết vị trí + cách lấy) và **URN** (chỉ là tên định danh, ví dụ `urn:isbn:9780134692821`).
- **URL** = URI có kèm **cách truy cập**. Cấu trúc đầy đủ:
```
https://user@www.example.com:443/path/page.html?id=10&lang=vi#section2
\___/   \__/ \_____________/ \_/\_____________/ \_____________/ \______/
scheme  user      host       port     path           query       fragment
```
- **Scheme**: giao thức (`http`, `https`, `ftp`, `ssh`). **Host**: tên miền hoặc IP. **Port**: bỏ qua nếu là port mặc định. **Path**: đường dẫn tài nguyên. **Query**: tham số `key=value` nối nhau bởi `&`. **Fragment**: vị trí trong trang, **không được gửi lên server**.
- Mọi URL đều là URI, nhưng không phải URI nào cũng là URL.

 **Cookie:**
- **Là gì**: mẩu dữ liệu nhỏ (tối đa ~4 KB) do server yêu cầu trình duyệt lưu lại, trình duyệt tự động gửi kèm ở các request sau tới cùng domain → giúp HTTP (stateless) "nhớ" được người dùng.
- **Workflow đăng nhập bằng cookie + session**:
  1. User gửi `POST /login` kèm username/password.
  2. Server xác thực OK → tạo **session** (lưu trong RAM/Redis/DB) với ID ngẫu nhiên `abc123`.
  3. Server trả response kèm `Set-Cookie: sessionid=abc123; HttpOnly; Secure; SameSite=Lax`.
  4. Trình duyệt lưu cookie; mọi request sau tự gửi kèm `Cookie: sessionid=abc123`.
  5. Server dùng ID để tra session → biết request là của user nào.
- **Thuộc tính quan trọng**:
- `Expires/Max-Age`: thời hạn (không có → session cookie, mất khi đóng trình duyệt).
- `Domain/Path`: phạm vi URL được gửi cookie.
- `Secure`: chỉ gửi qua HTTPS. `HttpOnly`: JavaScript không đọc được (chống đánh cắp qua XSS). `SameSite`: hạn chế gửi cookie khi request đến từ site khác (chống CSRF).
- **Phân biệt**: *Cookie* nằm ở client; *Session* là dữ liệu nằm ở server, cookie chỉ giữ ID để tra session.
- **First-party vs Third-party cookie**: cookie của chính site đang truy cập vs cookie của domain khác nhúng vào (quảng cáo, tracking).

 **Token (JWT)**:
- **Là gì**: chuỗi đại diện cho danh tính/quyền đã được xác thực; client gửi kèm mỗi request thay cho username/password → phù hợp API và ứng dụng mobile, **server không cần lưu session** (stateless).
- **Cấu trúc JWT (JSON Web Token)**: `header.payload.signature` (mỗi phần mã hoá Base64URL).
- **Header**: thuật toán ký (HS256, RS256).
- **Payload**: các "claim" – user ID, role, thời gian hết hạn `exp`... (chỉ mã hoá Base64, **không phải mã hoá bảo mật** → không để thông tin nhạy cảm).
- **Signature**: chữ ký tạo từ header + payload + khoá bí mật → chống sửa đổi.
- **Workflow**:
  1. Client đăng nhập → server xác thực → cấp **access token** (hạn ngắn, vd 15 phút) + **refresh token** (hạn dài).
  2. Client gửi `Authorization: Bearer <access_token>` ở mỗi request.
  3. Server kiểm tra chữ ký + hạn dùng → cho phép, không cần tra DB session.
  4. Access token hết hạn → dùng refresh token xin token mới.
- Nhược điểm: khó thu hồi token trước hạn → giữ access token hạn ngắn. **OAuth 2.0** là framework phổ biến để cấp token (đăng nhập bằng Google/Facebook).

 **API & REST API**
- **API (Application Programming Interface)**: "hợp đồng" quy định cách 2 phần mềm giao tiếp với nhau (gọi gì, gửi dữ liệu gì, nhận về gì).
- **REST API**: kiểu API phổ biến nhất, dựa trên HTTP. Nguyên tắc chính:
- **Client–Server** tách biệt; **Stateless** (mỗi request tự chứa đủ thông tin xác thực); **Cacheable**; **Uniform interface** (tài nguyên định danh bằng URL, thao tác bằng HTTP method).
- **Ánh xạ CRUD ↔ HTTP method**: Create → `POST`, Read → `GET`, Update → `PUT/PATCH`, Delete → `DELETE`.
- Ví dụ: `GET /api/v1/devices` (liệt kê thiết bị), `POST /api/v1/devices` (thêm), `DELETE /api/v1/devices/5` (xoá thiết bị id 5).
- **Xác thực API**: Basic Auth (user:pass mã Base64), API key, Bearer token, OAuth.
- **Các kiểu API khác**: SOAP (XML, cũ), GraphQL (client tự chọn trường dữ liệu cần lấy), gRPC (binary, hiệu năng cao), Webhook (server chủ động gọi ngược về khi có sự kiện).

 **JSON — định dạng dữ liệu của API (CCNA yêu cầu đọc hiểu)**
- Dữ liệu dạng cặp **"key": value**; **object** bọc trong `{ }`, **array** bọc trong `[ ]`.
- Kiểu dữ liệu: string (`"text"`), number (`10`), boolean (`true/false`), null, object, array.
```json
{
  "hostname": "SW1",
  "interfaces": [
    { "name": "Gi0/1", "vlan": 10, "enabled": true },
    { "name": "Gi0/2", "vlan": 20, "enabled": false }
  ]
}
```
- Đọc ví dụ trên: object gốc có key `hostname` (string) và `interfaces` (array gồm 2 object).
- Định dạng khác hay gặp: **XML** (thẻ `<tag>`, dùng trong NETCONF), **YAML** (thụt lề, dùng trong Ansible).

 **Web Caching**
- **Là gì**: lưu bản sao nội dung gần người dùng hơn để lần sau không phải tải lại từ server gốc (origin) → giảm độ trễ, giảm tải origin, tiết kiệm băng thông.
- **Các tầng cache**: Browser cache (trên máy người dùng) → Proxy cache (forward proxy của công ty/ISP) → CDN/Reverse proxy cache (gần server) → Origin server.
- **Workflow qua proxy cache**:
  1. Client gửi request tới proxy.
  2. Proxy có bản sao còn hạn → trả ngay (**cache hit**).
  3. Không có/hết hạn (**cache miss**) → proxy lấy từ origin, lưu 1 bản rồi trả cho client.
- **Conditional GET**: khi bản cache hết hạn, cache hỏi lại origin kèm `If-Modified-Since` hoặc `If-None-Match: <ETag>` → nếu nội dung không đổi, origin trả **`304 Not Modified`** (không có body) → tiết kiệm băng thông.
- **Header Cache-Control**: `max-age=3600` (được cache 1 giờ), `no-cache` (được lưu nhưng phải hỏi lại origin trước khi dùng), `no-store` (không được lưu), `public` (proxy/CDN được lưu), `private` (chỉ trình duyệt được lưu).
- **CDN (Content Delivery Network)**: mạng lưới cache server đặt ở nhiều vị trí địa lý (Cloudflare, Akamai, CloudFront) → người dùng được phục vụ từ node gần nhất.

 **IIS (Internet Information Services)**
- Web server của Microsoft chạy trên Windows Server, vai trò tương tự Apache/Nginx; tích hợp tốt với ASP.NET, Active Directory; quản lý qua IIS Manager.

#### DNS (Domain Name System) 

 DNS là gì
- Hệ thống **phân giải tên miền thành địa chỉ IP** (`www.google.com` → `142.250.x.x`) — con người nhớ tên, máy cần IP để định tuyến.
- Là 1 **cơ sở dữ liệu phân tán, phân cấp** trên hàng triệu server toàn cầu, không có 1 server nào chứa tất cả.
- Chạy trên **UDP 53** cho truy vấn thông thường; dùng **TCP 53** khi response quá lớn hoặc khi đồng bộ zone giữa các DNS server (zone transfer).

 Cấu trúc phân cấp của tên miền
- Đọc tên miền **từ phải sang trái**: `www.example.com.` → `.` (root) → `com` (TLD) → `example` (second-level domain) → `www` (subdomain/host).
- **Root DNS server**: đỉnh cây, có 13 "tên" root server (a → m.root-servers.net) nhưng mỗi tên có hàng trăm máy chủ đặt khắp thế giới (dùng **anycast**). Root không biết IP của website, chỉ biết TLD server nào quản lý `.com`, `.vn`...
- **TLD server (Top-Level Domain)**: quản lý đuôi tên miền — gTLD (`.com`, `.org`, `.net`) và ccTLD theo quốc gia (`.vn`, `.jp`). Biết authoritative server nào quản lý `example.com`.
- **Authoritative DNS server**: server **có thẩm quyền**, chứa bản ghi thật của domain (do chủ domain hoặc nhà cung cấp DNS như Cloudflare, Route 53 quản lý) → trả lời IP cuối cùng.

 Các thành phần tham gia phân giải
- **Stub resolver**: thành phần nhỏ trong OS của client, chỉ gửi câu hỏi đi và nhận kết quả.
- **Recursive resolver** (local DNS server): server làm "người chạy việc" — thường của ISP, của công ty, hoặc public (`8.8.8.8` Google, `1.1.1.1` Cloudflare); đi hỏi lần lượt các server khác và **cache** kết quả.
- **Root / TLD / Authoritative server**: như mô tả ở trên.

 Recursive query vs Iterative query
- **Recursive query**: client yêu cầu "hãy trả cho tôi **đáp án cuối cùng**" → resolver phải tự lo hết (client → recursive resolver).
- **Iterative query**: server được hỏi chỉ trả lời "tôi không biết, **hãy hỏi server này**" (referral) → resolver tự đi hỏi tiếp (resolver → root → TLD → authoritative).

 Workflow phân giải `www.example.com`
1. Ứng dụng gọi OS phân giải tên → OS kiểm tra **DNS cache cục bộ** và **file hosts** (`C:\Windows\System32\drivers\etc\hosts` hoặc `/etc/hosts`). Có → dùng luôn.
2. Không có → stub resolver gửi **recursive query** (UDP 53) tới recursive resolver đã cấu hình (thường nhận qua DHCP).
3. Resolver kiểm tra cache của nó. Có và còn hạn TTL → trả ngay.
4. Không có → resolver hỏi **Root server**: "`www.example.com` ở đâu?" → Root trả referral: "hỏi TLD server của `.com`" (kèm danh sách IP).
5. Resolver hỏi **TLD `.com` server** → trả referral: "hỏi authoritative server `ns1.example.com`".
6. Resolver hỏi **Authoritative server** → trả bản ghi **A: `93.184.216.34`** kèm TTL.
7. Resolver **cache** kết quả (cả các referral) theo TTL rồi trả về cho client.
8. Client cache kết quả và bắt đầu kết nối tới IP đó.
- Nhờ cache ở nhiều tầng, thực tế hầu hết truy vấn chỉ dừng ở bước 1–3, rất ít khi phải hỏi tới Root.

 Các loại bản ghi DNS (Resource Record)
- **A**: tên miền → địa chỉ **IPv4**.
- **AAAA**: tên miền → địa chỉ **IPv6**.
- **CNAME**: bí danh, trỏ tên này sang **tên miền khác** (`www.example.com` → `example.com`); không dùng cho root domain.
- **MX**: mail server nhận email cho domain, có **giá trị ưu tiên** (số nhỏ ưu tiên cao).
- **NS**: các name server có thẩm quyền của domain/zone.
- **PTR**: **phân giải ngược** IP → tên miền (zone `in-addr.arpa`), dùng trong log, kiểm tra mail server chống spam.
- **SOA (Start of Authority)**: thông tin quản trị zone — name server chính, email quản trị, **serial number** (tăng mỗi lần sửa zone), các timer refresh/retry/expire, TTL mặc định.
- **TXT**: chuỗi văn bản tuỳ ý — dùng cho xác minh sở hữu domain, chống giả mạo email (**SPF, DKIM, DMARC**).
- **SRV**: vị trí dịch vụ (host + port), dùng nhiều trong Active Directory, VoIP/SIP.

 TTL & DNS caching
- Mỗi bản ghi có **TTL (giây)** quyết định được cache bao lâu.
- TTL dài → ít truy vấn, nhanh nhưng **đổi IP lâu có hiệu lực**; TTL ngắn → linh hoạt khi chuyển server nhưng tăng tải DNS. Mẹo thực tế: **giảm TTL vài ngày trước khi đổi IP server**.
- Xoá cache: `ipconfig /flushdns` (Windows), `resolvectl flush-caches` (Linux systemd).

 Zone & Zone transfer
- **Zone**: phần không gian tên miền do 1 authoritative server quản lý (ví dụ zone `example.com`).
- **Primary (master) server**: nơi sửa bản ghi. **Secondary (slave) server**: bản sao dự phòng, định kỳ đồng bộ từ primary.
- **Zone transfer** (TCP 53): **AXFR** = chuyển toàn bộ zone, **IXFR** = chỉ chuyển phần thay đổi; secondary so sánh **serial number** trong SOA để biết có cần đồng bộ không.
- Cần giới hạn zone transfer chỉ cho secondary hợp lệ, tránh lộ toàn bộ bản ghi nội bộ.

 Bảo mật DNS
- **DNS spoofing / cache poisoning**: kẻ tấn công chèn bản ghi giả vào cache resolver → người dùng bị chuyển tới website giả.
- **DNSSEC**: ký số các bản ghi DNS, tạo **chuỗi tin cậy** từ root xuống → resolver xác minh được bản ghi là thật và không bị sửa (không mã hoá nội dung).
- **DoT (DNS over TLS, TCP 853)** và **DoH (DNS over HTTPS, 443)**: **mã hoá** truy vấn DNS giữa client và resolver → chống nghe lén/sửa đổi.

 Công cụ & cấu hình tham khảo
- Kiểm tra: `nslookup www.example.com`, `dig www.example.com A +trace` (xem toàn bộ đường đi root → TLD → authoritative), `dig-x 8.8.8.8` (reverse lookup).
- Trên Cisco IOS:
```
ip domain-lookup                 ! bật phân giải tên (mặc định bật)
ip name-server 8.8.8.8 1.1.1.1   ! chỉ định DNS server
ip host R2 10.0.0.2              ! bản ghi tĩnh cục bộ (giống file hosts)
no ip domain-lookup              ! tắt để gõ sai lệnh không bị treo chờ tra DNS
```

#### SSH (Secure Shell) 

 SSH là gì
- Giao thức truy cập **dòng lệnh từ xa có mã hoá toàn bộ phiên** (kể cả mật khẩu), chạy trên **TCP 22** — thay thế Telnet.
- Ngoài remote shell còn dùng để: truyền file (**SCP, SFTP**), chạy lệnh từ xa, **port forwarding/tunneling**, xác thực cho Git.
- Luôn dùng **SSHv2**; SSHv1 có lỗ hổng, không còn an toàn.

 Kiến trúc 3 lớp của SSHv2
- **Transport Layer Protocol**: trao đổi khoá, xác thực server, mã hoá + kiểm tra toàn vẹn.
- **User Authentication Protocol**: xác thực người dùng (password, public key).
- **Connection Protocol**: chia kết nối đã mã hoá thành nhiều **channel** (shell, exec, SFTP, port forwarding).

 Workflow thiết lập phiên SSH
1. Client mở **TCP 3-way handshake** tới server port 22.
2. **Trao đổi phiên bản** (`SSH-2.0-OpenSSH_9.x`) và **thương lượng thuật toán** (trao đổi khoá, mã hoá, MAC, nén).
3. **Trao đổi khoá (Diffie-Hellman/ECDH)** → 2 bên cùng tạo ra **session key đối xứng** mà không phải gửi key qua mạng.
4. **Xác thực server**: server chứng minh sở hữu **host key**; client so sánh với file `known_hosts` — lần đầu kết nối sẽ hỏi xác nhận fingerprint, nếu host key thay đổi bất thường sẽ cảnh báo (có thể bị tấn công MITM).
5. **Xác thực user**:
- **Password**: gửi mật khẩu (đã nằm trong kênh mã hoá).
- **Public key**: client giữ private key, server lưu public key trong `authorized_keys`; client chứng minh sở hữu private key bằng chữ ký → an toàn hơn, không cần gõ mật khẩu.
1. **Mở channel** (shell/exec/sftp) và bắt đầu làm việc; mọi dữ liệu được mã hoá bằng session key.

 Cấu hình SSH trên Cisco IOS (CCNA)
```
hostname R1                              ! bắt buộc đổi khác mặc định
ip domain-name lab.local                 ! bắt buộc để tạo RSA key
crypto key generate rsa modulus 2048     ! tạo cặp khoá
ip ssh version 2
username admin privilege 15 secret Str0ng@Pass
line vty 0 4
 login local                             ! dùng tài khoản local
 transport input ssh                     ! chỉ cho SSH, chặn Telnet
 exec-timeout 10 0
```
- Kiểm tra: `show ip ssh`, `show ssh`.

#### Telnet
- Giao thức truy cập dòng lệnh từ xa **đời cũ, không mã hoá** (dữ liệu, kể cả mật khẩu, truyền dạng plaintext) — TCP port 23. Hầu như chỉ còn dùng để test kết nối port thủ công, không dùng để quản trị vì lý do bảo mật.

#### FTP / SFTP / TFTP

 FTP (File Transfer Protocol) 
- Giao thức truyền file client–server, dùng **2 kết nối TCP riêng**:
- **Control connection (TCP 21)**: gửi lệnh (`USER`, `PASS`, `LIST`, `RETR` tải xuống, `STOR` tải lên) và mã phản hồi (`220` sẵn sàng, `331` cần mật khẩu, `230` đăng nhập OK, `226` truyền xong) — **giữ suốt phiên** (out-of-band control).
- **Data connection**: mở mới cho **mỗi lần truyền file/liệt kê thư mục**, xong thì đóng.
- FTP là giao thức **có trạng thái** (server nhớ user, thư mục hiện tại) và **không mã hoá** (lộ mật khẩu).
- **Active mode**:
  1. Client mở control connection tới server:21.
  2. Client gửi lệnh `PORT` báo IP:port của mình đang chờ.
  3. **Server chủ động kết nối ngược** từ port 20 tới client để truyền dữ liệu → thường **bị firewall/NAT phía client chặn**.
- **Passive mode** (phổ biến hiện nay):
  1. Client mở control connection tới server:21.
  2. Client gửi `PASV` → server trả về IP:port ngẫu nhiên mà nó đang mở.
  3. **Client chủ động kết nối** tới port đó để truyền dữ liệu → thân thiện với firewall/NAT phía client.

 SFTP & FTPS
- **SFTP (SSH File Transfer Protocol)**: là **subsystem của SSH**, chạy trên TCP 22, 1 kết nối duy nhất, mã hoá toàn bộ — không liên quan gì tới FTP về mặt giao thức.
- **FTPS**: FTP truyền thống + TLS (explicit qua lệnh `AUTH TLS` trên port 21, hoặc implicit port 990).

 TFTP (Trivial FTP)
- Phiên bản tối giản chạy trên **UDP 69**: không đăng nhập, không liệt kê thư mục, không mã hoá.
- Tự đảm bảo tin cậy bằng cơ chế **stop-and-wait**: gửi từng block 512 byte, chờ ACK rồi mới gửi block tiếp.
- Dùng trong mạng nội bộ: backup/restore cấu hình và nạp IOS cho router/switch (`copy running-config tftp:`), boot qua mạng (PXE), IP phone tải cấu hình.

#### Email: SMTP / POP3 / IMAP 

 Thành phần hệ thống email
- **MUA (Mail User Agent)**: phần mềm người dùng — Outlook, Thunderbird, Gmail web.
- **MTA (Mail Transfer Agent)**: mail server chuyển thư giữa các domain — Postfix, Exchange.
- **Mailbox**: hộp thư lưu trên mail server của người nhận.

 Workflow gửi email từ `alice@a.com` tới `bob@b.com`
1. Alice soạn thư trên MUA → gửi tới mail server `a.com` bằng **SMTP** (port 587, có xác thực + STARTTLS).
2. Mail server `a.com` tra **DNS bản ghi MX** của `b.com` → biết mail server nhận.
3. Mail server `a.com` mở kết nối **SMTP (TCP 25)** tới mail server `b.com` và chuyển thư (lệnh `EHLO`, `MAIL FROM`, `RCPT TO`, `DATA`, `QUIT`); nếu thất bại sẽ lưu hàng đợi và thử lại sau.
4. Mail server `b.com` kiểm tra chống spam (SPF, DKIM, DMARC qua DNS TXT) rồi lưu vào mailbox của Bob.
5. Bob đọc thư bằng **IMAP** / **POP3** (hoặc webmail qua HTTPS).

 SMTP (Simple Mail Transfer Protocol)
- Giao thức **đẩy (push)** thư từ client → server và server → server; port **25** (server–server), **587** (client gửi, có xác thực), 465 (SMTPS).
- Nội dung ban đầu chỉ hỗ trợ ASCII 7 bit → file đính kèm, tiếng Việt, ảnh được mã hoá theo chuẩn **MIME**.
- SMTP **không dùng để đọc thư** — đó là việc của POP3/IMAP.

 POP3 vs IMAP
- **POP3 (TCP 110, POP3S 995)**: **tải thư về máy** rồi (thường) **xoá khỏi server** → đọc offline tốt nhưng không đồng bộ giữa điện thoại và laptop.
- **IMAP (TCP 143, IMAPS 993)**: thư **lưu trên server**, client chỉ đồng bộ; trạng thái đã đọc/thư mục/cờ được **đồng bộ mọi thiết bị** → chuẩn phổ biến hiện nay.

#### SNMP (Simple Network Management Protocol) 

 SNMP là gì
- Giao thức **giám sát và quản lý thiết bị mạng tập trung** (CPU, RAM, băng thông interface, trạng thái up/down, nhiệt độ...) — nền tảng của các hệ thống giám sát như Zabbix, PRTG, SolarWinds, LibreNMS.

 Thành phần
- **SNMP Manager (NMS)**: phần mềm giám sát trung tâm, gửi truy vấn và nhận cảnh báo.
- **SNMP Agent**: tiến trình chạy trên thiết bị (router, switch, server), trả lời truy vấn và gửi cảnh báo.
- **MIB (Management Information Base)**: "cơ sở dữ liệu" mô tả các đối tượng quản lý được, tổ chức dạng **cây**.
- **OID (Object Identifier)**: địa chỉ số của từng đối tượng trong cây MIB, ví dụ `1.3.6.1.2.1.1.5.0` = tên thiết bị (sysName).

 Các thao tác (operations)
- **Get**: manager lấy giá trị 1 OID. **GetNext**: lấy OID kế tiếp (dùng để "đi bộ" qua bảng – snmpwalk). **GetBulk** (v2c+): lấy nhiều giá trị trong 1 request.
- **Set**: manager thay đổi giá trị trên thiết bị (ví dụ shutdown interface) — cần quyền read-write.
- **Trap**: agent **chủ động gửi cảnh báo** khi có sự kiện (link down, CPU cao) — không có xác nhận.
- **Inform** (v2c+): giống Trap nhưng manager **phải ACK**, agent gửi lại nếu không nhận ACK → tin cậy hơn.

 Workflow & port
1. **Polling**: manager định kỳ (vd 5 phút) gửi Get tới agent trên **UDP 161** → agent trả Response → manager vẽ biểu đồ.
2. **Trap/Inform**: khi sự cố xảy ra, agent gửi ngay tới manager trên **UDP 162** → cảnh báo tức thì mà không chờ chu kỳ polling.

 Các phiên bản
- **SNMPv1**: bảo mật bằng **community string** (giống mật khẩu) gửi dạng **plaintext**.
- **SNMPv2c**: vẫn dùng community string, thêm GetBulk và Inform.
- **SNMPv3**: bảo mật theo user, 3 mức: **noAuthNoPriv** (không xác thực, không mã hoá), **authNoPriv** (có xác thực – SHA), **authPriv** (xác thực + mã hoá – AES) → khuyến nghị dùng.
- Cấu hình tham khảo v2c: `snmp-server community MyR0String RO` (chỉ đọc) và `snmp-server host 10.0.0.50 version 2c MyR0String` (nơi nhận trap).

#### Syslog (RFC 5424) 
- **Là gì**: chuẩn để thiết bị gửi **log sự kiện** tới 1 **Syslog server tập trung** (Graylog, ELK, Splunk) → lưu trữ lâu dài, tìm kiếm, cảnh báo, phục vụ điều tra sự cố. Mặc định chạy **UDP 514** (có thể dùng TCP/TLS để tin cậy và bảo mật hơn).
- **Cấu trúc 1 log Cisco**: `*Mar 1 00:10:15.123: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to up`
- `*Mar 1 00:10:15.123` = timestamp (có dấu `*` nghĩa là **đồng hồ chưa được đồng bộ NTP**).
- `LINK` = facility (nguồn phát sinh), `3` = **severity**, `UPDOWN` = mnemonic (mã sự kiện), phần còn lại là mô tả.
- **8 mức severity** (số càng nhỏ càng nghiêm trọng):
- `0` Emergency (hệ thống không dùng được) · `1` Alert (cần xử lý ngay) · `2` Critical · `3` Error · `4` Warning · `5` Notification (bình thường nhưng đáng chú ý) · `6` Informational · `7` Debugging.
- Mẹo nhớ: **"Every Awesome Cisco Engineer Will Need Ice cream Daily"**.
- Cấu hình mức `logging trap 4` nghĩa là gửi log **mức 4 và mọi mức nghiêm trọng hơn (0–4)**.
- **Nơi lưu log trên Cisco**: console (mặc định bật), buffer RAM (`logging buffered`), phiên SSH/Telnet (`terminal monitor`), syslog server (`logging host 10.0.0.50`).
- Nên bật `service timestamps log datetime msec` và **đồng bộ NTP** để thời gian log giữa các thiết bị khớp nhau khi đối chiếu sự cố.

#### NTP / PTP / SNTP (đồng bộ thời gian)

 NTP (Network Time Protocol) 
- **Là gì**: giao thức đồng bộ đồng hồ giữa các thiết bị qua mạng, **UDP 123**, độ chính xác cỡ mili-giây.
- **Vì sao quan trọng**: đối chiếu log nhiều thiết bị khi điều tra sự cố, kiểm tra hiệu lực **chứng chỉ TLS**, xác thực **Kerberos** (lệch > 5 phút là lỗi), ACL theo thời gian, dữ liệu giám sát.
- **Stratum (tầng phân cấp)**: độ "xa" so với nguồn thời gian chuẩn.
- **Stratum 0**: đồng hồ nguyên tử, GPS (không nối mạng trực tiếp).
- **Stratum 1**: server nối trực tiếp với nguồn stratum 0.
- Mỗi lần đồng bộ qua 1 cấp thì stratum +1; tối đa **15**; **16 = chưa đồng bộ**.
- **Chế độ hoạt động**: server, client, symmetric peer (2 thiết bị đồng bộ lẫn nhau), broadcast/multicast.
- Cấu hình Cisco: `ntp server 10.0.0.1` (làm client), `ntp master 3` (tự làm nguồn thời gian stratum 3 khi không có Internet), `clock timezone ICT 7`; kiểm tra `show ntp status`, `show ntp associations`.
- Nên bật **NTP authentication** để tránh nhận thời gian giả mạo.

 PTP (Precision Time Protocol)
- Chuẩn **IEEE 1588**, đồng bộ thời gian chính xác tới **micro/nano-giây** nhờ đóng dấu thời gian bằng phần cứng.
- Thành phần: **Grandmaster clock** (nguồn chuẩn), Boundary clock, Transparent clock (switch hỗ trợ PTP bù trễ).
- Dùng trong giao dịch tài chính, mạng di động 5G, công nghiệp, truyền hình.

**SNTP (Simple Network Time Protocol):**
- là phiên bản đơn giản hóa của giao thức NTP (Network Time Protocol), được sử dụng để **đồng bộ hóa đồng hồ của các thiết bị trong mạng máy tính** về một nguồn thời gian chuẩn.
- Điểm khác biệt so với NTP: Mặc dù sử dụng chung cấu trúc gói tin và cùng cổng mạng (**UDP port 123**), hai giao thức này có sự khác biệt lớn về cách xử lý dữ liệu:

| Đặc điểm         | SNTP (Simple NTP)                                                          | NTP (Network Time Protocol)                                                      |
|---------------- |-------------------------------------------------------------------------- |-------------------------------------------------------------------------------- |
| **Thuật toán**   | Bỏ qua các thuật toán phức tạp. Chỉ lấy thời gian từ một máy chủ duy nhất. | Sử dụng các thuật toán phức tạp để lọc nhiễu, tính toán độ trễ từ nhiều máy chủ. |
| **Độ chính xác** | Thấp hơn (thường ở mức mili-giây, sai lệch nhỏ vẫn có thể xảy ra).         | Rất cao (độ chính xác đến mức vi-giây).                                          |
| **Tài nguyên**   | Tiêu thụ cực kỳ ít CPU và RAM.                                             | Cần nhiều tài nguyên hơn để xử lý thuật toán liên tục.                           |
| **Ứng dụng**     | Thiết bị phần cứng yếu: Router, Switch, Camera IP, thiết bị IoT.           | Máy chủ ứng dụng, hệ thống giao dịch tài chính, cơ sở dữ liệu lớn.               |

#### NFS & SMB (chia sẻ file qua mạng)
- **NFS (Network File System)**: giao thức chia sẻ file phổ biến trên Linux/Unix, cho phép mount 1 thư mục từ server như ổ đĩa cục bộ.
- **SMB (Server Message Block)**: giao thức chia sẻ file/máy in phổ biến trên Windows (network share `\\server\folder`), phiên bản hiện đại gọi là CIFS.

#### LDAP / LDAPS & Kerberos
- **LDAP (Lightweight Directory Access Protocol)**: giao thức truy vấn dịch vụ thư mục tập trung (thông tin user, group, quyền hạn) — nền tảng của Active Directory. LDAPS là LDAP + mã hoá TLS.
- **Kerberos**: giao thức xác thực dùng vé (ticket) do 1 bên tin cậy thứ ba (KDC) cấp, cho phép đăng nhập 1 lần (SSO) mà không cần gửi mật khẩu qua mạng nhiều lần.

#### RPC & gRPC
- **RPC (Remote Procedure Call)**: cho phép chương trình gọi hàm/thủ tục nằm trên máy khác như thể gọi hàm cục bộ.
- **gRPC**: framework RPC hiện đại của Google, dùng HTTP/2 làm nền và Protocol Buffers để đóng gói dữ liệu — hiệu năng cao, phổ biến trong kiến trúc microservices.

#### RDP (Remote Desktop Protocol)
- Giao thức của Microsoft cho phép điều khiển **giao diện đồ hoạ (GUI)** máy Windows từ xa, TCP port 3389 — khác SSH/Telnet là chỉ điều khiển dòng lệnh.

#### Lưu ý phân loại
- **NetBIOS, PPTP** → trình bày ở Layer 5; **TLS/SSL, MPEG** → Layer 6; **DHCP** (thực chất là giao thức tầng Application chạy UDP 67/68) → trình bày ở Layer 3 vì phục vụ trực tiếp việc cấp phát địa chỉ IP.

---
### LAYER 6 — PRESENTATION

> Tầng "phiên dịch" dữ liệu giữa định dạng ứng dụng hiểu và định dạng truyền qua mạng: **mã hoá/giải mã, nén/giải nén, chuyển đổi định dạng**. Trong TCP/IP thực tế, chức năng này nằm bên trong ứng dụng/thư viện (OpenSSL, codec) chứ không tách thành 1 tầng riêng.

#### Các chức năng chính của Presentation
- **Chuyển đổi định dạng/mã ký tự**: ASCII, UTF-8 (hiển thị đúng tiếng Việt), EBCDIC (mainframe IBM).
- **Serialization**: chuyển cấu trúc dữ liệu thành chuỗi để truyền — JSON, XML, Protocol Buffers.
- **Nén (Compression)**: gzip/brotli cho web, JPEG/PNG cho ảnh, MPEG/H.264 cho video.
- **Mã hoá (Encryption)**: TLS/SSL.

#### Nền tảng mật mã cần biết để hiểu TLS 
- **Mã hoá đối xứng (Symmetric)**: 1 khoá dùng chung cho cả mã hoá và giải mã (AES, ChaCha20) → **rất nhanh**, dùng để mã hoá dữ liệu thật; khó ở chỗ **làm sao chia sẻ khoá an toàn**.
- **Mã hoá bất đối xứng (Asymmetric)**: cặp **public key** (công khai) + **private key** (giữ bí mật) — RSA, ECC. Dữ liệu mã hoá bằng public key chỉ giải được bằng private key → giải quyết bài toán trao khoá nhưng **chậm**.
- **Hàm băm (Hash)**: SHA-256 tạo "dấu vân tay" cố định cho dữ liệu; sửa 1 bit → hash khác hoàn toàn → dùng kiểm tra toàn vẹn.
- **Chữ ký số (Digital Signature)**: hash dữ liệu rồi "ký" bằng private key; ai có public key đều kiểm tra được → chứng minh **nguồn gốc + toàn vẹn**.
- **Trao đổi khoá Diffie-Hellman (DH/ECDHE)**: 2 bên cùng tính ra 1 khoá bí mật chung qua kênh công khai mà không cần gửi khoá đó đi.
- **Perfect Forward Secrecy (PFS)**: mỗi phiên dùng khoá tạm (ephemeral) riêng → lộ private key của server sau này **cũng không giải mã được** các phiên cũ đã bị ghi lại.
- **Nguyên tắc TLS**: dùng **bất đối xứng để xác thực + trao khoá**, sau đó dùng **đối xứng để mã hoá dữ liệu** (kết hợp ưu điểm cả hai).

#### TLS (Transport Layer Security) / SSL 

 TLS là gì
- Giao thức tạo **kênh truyền an toàn** giữa 2 ứng dụng trên nền TCP (hoặc tích hợp trong QUIC), cung cấp: **mã hoá**, **toàn vẹn**, **xác thực server** (và tuỳ chọn xác thực client – mTLS).
- **SSL** (SSL 2.0/3.0) là tiền thân, đã bị khai tử; **TLS 1.0/1.1** cũng đã bị loại bỏ; hiện dùng **TLS 1.2** và **TLS 1.3**. Tên "SSL" vẫn được gọi quen miệng (chứng chỉ SSL).
- Nằm "giữa" Application và Transport → là lớp bảo mật đứng sau HTTPS, SMTPS, IMAPS, FTPS, LDAPS, SSL VPN, DoT.
- Gồm 2 phần: **Handshake protocol** (xác thực + thống nhất khoá) và **Record protocol** (chia dữ liệu thành record, mã hoá + gắn mã toàn vẹn).

 Chứng chỉ số (Certificate) & PKI
- **Chứng chỉ X.509** chứa: tên miền được cấp (CN/SAN), **public key** của server, tổ chức sở hữu, **CA phát hành (issuer)**, thời hạn hiệu lực, **chữ ký số của CA**.
- **CA (Certificate Authority)**: tổ chức tin cậy xác minh và ký chứng chỉ (DigiCert, Let's Encrypt, GlobalSign).
- **Chuỗi tin cậy (Chain of trust)**: **Root CA** (có sẵn trong trust store của OS/trình duyệt) → ký cho **Intermediate CA** → ký cho **chứng chỉ server (leaf)**. Server gửi leaf + intermediate, client tự lần ngược lên root.
- **Client kiểm tra chứng chỉ**:
  1. Chữ ký hợp lệ và lần được về 1 Root CA tin cậy.
  2. Còn trong thời hạn hiệu lực.
  3. Tên miền đang truy cập khớp với CN/SAN.
  4. Chưa bị thu hồi (CRL/OCSP).
- Loại chứng chỉ: **DV** (chỉ xác minh quyền sở hữu domain), **OV** (xác minh tổ chức), **EV** (xác minh chặt nhất); **wildcard** (`*.example.com`); **self-signed** (tự ký – trình duyệt cảnh báo, chỉ dùng nội bộ/lab).

 Workflow TLS 1.2 Handshake (2 RTT)
1. **ClientHello**: phiên bản TLS hỗ trợ, số ngẫu nhiên client, danh sách **cipher suite** hỗ trợ, **SNI** (tên miền muốn truy cập).
2. **ServerHello**: cipher suite được chọn, số ngẫu nhiên server.
3. **Certificate**: server gửi chuỗi chứng chỉ.
4. **ServerKeyExchange**: tham số ECDHE của server (được ký bằng private key của server) → **ServerHelloDone**.
5. Client **xác minh chứng chỉ** (như mục trên).
6. **ClientKeyExchange**: client gửi tham số ECDHE của mình → cả 2 bên tính ra **pre-master secret** → dẫn xuất ra **session keys**.
7. **ChangeCipherSpec + Finished** (client rồi server): từ đây mọi dữ liệu được mã hoá; message Finished chứa hash toàn bộ handshake để chắc chắn không bị sửa.
8. Bắt đầu truyền dữ liệu ứng dụng (HTTP) đã mã hoá.

 Workflow TLS 1.3 Handshake (1 RTT) — nhanh và an toàn hơn
1. **ClientHello** + **key share** (client đoán trước nhóm ECDHE và gửi luôn tham số).
2. **ServerHello** + key share → 2 bên có ngay khoá; server gửi tiếp (đã mã hoá) **EncryptedExtensions, Certificate, CertificateVerify, Finished**.
3. Client xác minh → gửi **Finished** → truyền dữ liệu.
- Điểm cải tiến: bỏ các thuật toán yếu và trao khoá RSA tĩnh (**bắt buộc PFS**), mã hoá cả chứng chỉ trong handshake, hỗ trợ **0-RTT** khi kết nối lại (đổi lại rủi ro replay).

#### MPEG
- Họ chuẩn **nén audio/video** (MPEG-1 → MP3, MPEG-2 → DVD/truyền hình số, MPEG-4 → H.264/AVC, HEVC/H.265) — ví dụ điển hình cho chức năng nén của tầng Presentation.
- Nén **có mất dữ liệu (lossy)** dựa trên việc loại bỏ chi tiết mắt/tai người khó nhận ra và chỉ lưu phần khác biệt giữa các khung hình liên tiếp.

---
### LAYER 5 — SESSION

> Tầng chịu trách nhiệm **thiết lập, duy trì đồng bộ, và kết thúc phiên (session)** giao tiếp giữa 2 ứng dụng — ví dụ: cho phép tạm dừng/khôi phục 1 phiên truyền file lớn giữa chừng mà không phải truyền lại từ đầu. Cũng giống Layer 6, trong thực tế TCP/IP chức năng này thường được ứng dụng tự quản lý (session ID, cookie) chứ ít khi có 1 giao thức Layer 5 "thuần" độc lập.

#### NetBIOS
- Cung cấp dịch vụ đặt tên máy tính và thiết lập phiên làm việc giữa các máy trong mạng Windows đời cũ (trước khi DNS/Active Directory phổ biến) — vẫn còn tồn tại trong 1 số hệ thống Windows nội bộ (NetBIOS over TCP/IP).

#### PPTP (Point-to-Point Tunneling Protocol)
- Giao thức VPN đời cũ của Microsoft: thiết lập và quản lý 1 "phiên tunnel" để đóng gói khung PPP (Layer 2) bên trong, cho phép 2 điểm ở xa nói chuyện như cùng mạng LAN. Đã lỗi thời do lỗ hổng bảo mật, ngày nay thay bằng IPsec/SSL VPN.

#### Ví dụ khác về vai trò Session
- **RPC session**: khi gọi thủ tục từ xa, phải duy trì 1 phiên trao đổi liên tục giữa client-server.
- **Phiên làm việc SQL/NFS**: kết nối tới database hay mount NFS cũng cần thiết lập và giữ 1 session xuyên suốt cho tới khi đóng kết nối.

---
### LAYER 4 — TRANSPORT

> Tầng cung cấp **truyền thông logic giữa 2 tiến trình (process)** trên 2 máy (Layer 3 chỉ lo giữa 2 máy). PDU: **Segment** (TCP) / **Datagram** (UDP).

#### Port Number 
- Số 16 bit (0–65535) định danh **tiến trình/dịch vụ** trên 1 host — IP đưa gói tới đúng máy, port đưa dữ liệu tới đúng ứng dụng.
- **Well-known ports (0–1023)**: dịch vụ chuẩn (22 SSH, 53 DNS, 80 HTTP, 443 HTTPS).
- **Registered ports (1024–49151)**: ứng dụng đăng ký với IANA (3306 MySQL, 3389 RDP).
- **Dynamic/Ephemeral ports (49152–65535)**: client chọn ngẫu nhiên làm **port nguồn** khi mở kết nối (Linux mặc định dùng dải 32768–60999).
- Xem bảng port đầy đủ ở **Phụ lục**.

#### Socket 
- **Là gì**: "cánh cửa" giữa ứng dụng và tầng Transport — ứng dụng ghi/đọc dữ liệu vào socket, OS lo phần còn lại. Được định danh bằng **IP + Port** (+ giao thức).
- **1 kết nối TCP** được xác định duy nhất bởi **4-tuple**: (IP nguồn, port nguồn, IP đích, port đích) → nhờ vậy 1 web server port 443 phục vụ được hàng nghìn client cùng lúc.
- **Workflow socket TCP**:
  1. **Server**: `socket()` → `bind()` gắn vào port 443 → `listen()` chờ kết nối (gọi là **welcoming/listening socket**).
  2. **Client**: `socket()` → `connect()` tới IP:443 → OS tự chọn ephemeral port nguồn, thực hiện 3-way handshake.
  3. **Server**: `accept()` → tạo ra **1 socket mới riêng cho client đó** (connection socket), listening socket tiếp tục chờ client khác.
  4. Hai bên `send()/recv()` dữ liệu → `close()` để đóng.
- Lệnh kiểm tra socket đang mở: `netstat-ano` (Windows), `ss-tulpn` (Linux).

#### Multiplexing / Demultiplexing 
- **Multiplexing (máy gửi)**: gom dữ liệu từ **nhiều socket/ứng dụng**, gắn header có port nguồn/đích, rồi đẩy xuống chung 1 tầng IP.
- **Demultiplexing (máy nhận)**: đọc header để giao segment tới **đúng socket**.
- **UDP (connectionless demux)**: chỉ cần **(IP đích, port đích)** → datagram từ nhiều nguồn khác nhau gửi tới cùng port đều vào **chung 1 socket**.
- **TCP (connection-oriented demux)**: dùng đủ **4-tuple** → 2 client cùng kết nối port 80 sẽ vào **2 socket khác nhau**.

#### Checksum (Transport layer)
- Trường 16 bit trong header TCP/UDP để **phát hiện lỗi bit**.
- **Cách tính**: chia (pseudo-header IP + header + dữ liệu) thành các từ 16 bit → cộng lại theo phép cộng bù 1 (tràn bit thì cộng vòng lại) → lấy **bù 1** của tổng làm checksum.
- **Bên nhận**: cộng tất cả kể cả checksum → kết quả toàn bit 1 là đúng; khác → segment lỗi, bị huỷ.
- Chỉ **phát hiện** lỗi, không sửa được; không phát hiện được mọi kiểu lỗi (2 lỗi bù trừ nhau).

#### Nguyên lý truyền tin cậy (Reliable Data Transfer — rdt) 
> Mô hình lý thuyết xây dựng dần từng bước để giải thích **vì sao TCP cần checksum, ACK, sequence number, timer**: mỗi phiên bản giải quyết thêm 1 vấn đề của kênh truyền.

 rdt1.0 — kênh hoàn hảo
- Giả định kênh không lỗi bit, không mất gói → bên gửi chỉ việc gửi, bên nhận chỉ việc nhận. Chỉ mang ý nghĩa điểm xuất phát.

 rdt2.0 — kênh có lỗi bit
- Thêm 3 cơ chế: **phát hiện lỗi (checksum)** + **phản hồi từ bên nhận (ACK/NAK)** + **truyền lại**.
- Workflow: gửi gói → chờ phản hồi → nhận **ACK** thì gửi gói mới, nhận **NAK** thì gửi lại gói cũ (giao thức **stop-and-wait**).
- Lỗ hổng: nếu chính ACK/NAK bị lỗi bit, bên gửi không biết bên nhận đã nhận đúng chưa.

 rdt2.1 — xử lý ACK/NAK bị lỗi
- Nếu ACK/NAK bị lỗi → bên gửi **cứ gửi lại**; để bên nhận nhận ra đó là **gói trùng**, mỗi gói được đánh **sequence number 0/1 xen kẽ**.
- Bên nhận thấy số thứ tự trùng với gói vừa nhận → bỏ gói, nhưng vẫn gửi ACK.

 rdt2.2 — bỏ NAK
- Chỉ dùng ACK có **kèm số thứ tự của gói cuối cùng nhận đúng**; bên gửi nhận được **ACK trùng** (ACK cho gói cũ) thì hiểu như NAK → gửi lại. Đây chính là ý tưởng "duplicate ACK" của TCP.

 rdt3.0 — kênh có lỗi và mất gói (Alternating-bit protocol)
- Thêm **timer (countdown)**: gửi gói → bật timer → hết giờ chưa nhận ACK đúng thì **gửi lại**.
- Xử lý được cả 4 tình huống: gói mất, ACK mất, ACK đến muộn (gây gói trùng → đã có seq number xử lý), gói lỗi bit.
- Đây là nền tảng cơ chế **retransmission timeout** của TCP.

#### Pipelining: Stop-and-Wait, Go-Back-N, Selective Repeat 

 Stop-and-Wait
- Gửi 1 gói, **chờ ACK** rồi mới gửi gói tiếp.
- Hiệu suất sử dụng kênh: **U = (L/R) / (RTT + L/R)**.
- Ví dụ: link 1 Gbps, gói 1000 byte (8000 bit), RTT 30 ms → L/R = 8 µs → U ≈ 0,00027 (kênh 1 Gbps mà chỉ dùng hiệu quả ~267 kbps) → rất lãng phí.
- Giải pháp: **pipelining** — cho phép gửi **nhiều gói liên tiếp chưa được ACK** (cần dải sequence number lớn hơn + buffer ở 2 đầu).

 Go-Back-N (GBN)
- Bên gửi có **cửa sổ trượt kích thước N**: tối đa N gói đang "bay" chưa được ACK.
- **ACK tích luỹ (cumulative ACK)**: `ACK n` = đã nhận đúng **mọi gói đến n**.
- Chỉ **1 timer** cho gói cũ nhất chưa ACK; hết giờ → **gửi lại gói đó và tất cả gói sau nó** (go back N).
- Bên nhận **không đệm gói đến sai thứ tự** (bỏ đi, gửi lại ACK cho gói đúng thứ tự cuối cùng) → bên nhận đơn giản nhưng tốn băng thông gửi lại.

 Selective Repeat (SR)
- Bên nhận **ACK riêng từng gói** và **đệm (buffer) gói đến sai thứ tự**, chờ đủ rồi mới giao lên theo đúng thứ tự.
- Mỗi gói có **timer riêng** → chỉ gửi lại **đúng gói bị mất**.
- Ràng buộc: kích thước cửa sổ ≤ **1/2 không gian số thứ tự** để bên nhận không nhầm gói mới với gói cũ gửi lại.
- **TCP thực tế** là dạng lai: ACK tích luỹ như GBN, nhưng đệm gói sai thứ tự và (với tuỳ chọn **SACK**) chỉ gửi lại gói bị thiếu như SR.

#### TCP (Transmission Control Protocol) 

 Đặc điểm của TCP
- **Connection-oriented**: phải bắt tay thiết lập kết nối trước khi truyền.
- **Reliable**: dữ liệu đến **đủ, đúng thứ tự, không trùng, không lỗi** nhờ sequence number, ACK, checksum, retransmission.
- **Byte-stream**: TCP coi dữ liệu là 1 dòng byte liên tục, tự chia thành segment (ứng dụng không cần quan tâm ranh giới gói).
- **Full-duplex, point-to-point**: 2 chiều đồng thời, chỉ giữa đúng 2 đầu (không hỗ trợ multicast/broadcast).
- Có **Flow control** (bảo vệ bên nhận) và **Congestion control** (bảo vệ mạng).
- Dùng cho: HTTP/1.1–2, HTTPS, SSH, FTP, SMTP, IMAP, BGP, database...

 Cấu trúc TCP Header (20–60 byte)
- **Source Port (16 bit) / Destination Port (16 bit)**: xác định tiến trình gửi/nhận.
- **Sequence Number (32 bit)**: số thứ tự của **byte đầu tiên** trong phần dữ liệu của segment.
- **Acknowledgment Number (32 bit)**: số thứ tự của **byte tiếp theo** bên này đang chờ nhận (ACK tích luỹ).
- **Header Length / Data Offset (4 bit)**: độ dài header tính theo đơn vị 4 byte (5 → 20 byte, tối đa 15 → 60 byte).
- **Flags (các bit điều khiển)**:
- `SYN`: đồng bộ số thứ tự, mở kết nối. `ACK`: trường Ack Number hợp lệ. `FIN`: bên gửi đã hết dữ liệu, muốn đóng.
- `RST`: huỷ kết nối ngay (port đóng, lỗi). `PSH`: đẩy dữ liệu lên ứng dụng ngay. `URG`: có dữ liệu khẩn. `ECE/CWR`: báo tắc nghẽn tường minh (ECN).
- **Window Size (16 bit)**: số byte bên này còn nhận được (**rwnd**) — dùng cho flow control.
- **Checksum (16 bit)**: phát hiện lỗi.
- **Urgent Pointer**: vị trí kết thúc dữ liệu khẩn (hiếm dùng).
- **Options**: **MSS** (kích thước dữ liệu tối đa mỗi segment, thường 1460 byte với Ethernet), **Window Scale** (mở rộng cửa sổ vượt 64 KB), **SACK permitted**, **Timestamps** (đo RTT).

 Sequence Number & Acknowledgment — ví dụ minh hoạ
- Client gửi segment có `Seq = 1001` chứa **100 byte** (byte 1001 → 1100).
- Server nhận đủ → trả `ACK = 1101` ("tôi đã nhận hết tới 1100, hãy gửi tiếp từ byte 1101").
- Nếu segment 1101–1200 bị mất nhưng 1201–1300 tới nơi → server vẫn trả `ACK = 1101` (**duplicate ACK**) vì ACK là tích luỹ.
- **ISN (Initial Sequence Number)** được chọn **ngẫu nhiên** khi mở kết nối (chống đoán số thứ tự để chèn gói giả).

 TCP 3-Way Handshake (thiết lập kết nối)
1. **SYN**: Client → Server: `SYN=1, Seq=x` (ví dụ x = 1000); client sang trạng thái **SYN_SENT**. Kèm option MSS, window scale, SACK.
2. **SYN/ACK**: Server → Client: `SYN=1, ACK=1, Seq=y (vd 5000), Ack=x+1 (1001)`; server cấp phát tài nguyên, sang **SYN_RECEIVED**.
3. **ACK**: Client → Server: `ACK=1, Seq=x+1 (1001), Ack=y+1 (5001)` → cả 2 bên **ESTABLISHED**, bắt đầu truyền dữ liệu (segment ACK này đã có thể mang dữ liệu).
- Vì sao cần 3 bước? Để **cả 2 bên đều xác nhận được ISN của nhau** và chắc chắn kênh thông **cả 2 chiều**; đồng thời tránh nhầm với các SYN cũ bị trễ trong mạng.
- SYN và FIN đều **"tiêu tốn" 1 số thứ tự** dù không mang dữ liệu (vì thế Ack = x+1).
- **Gửi SYN tới port không mở** → nhận về `RST`. **SYN flood** là tấn công gửi hàng loạt SYN giả mà không ACK để làm cạn bảng kết nối nửa mở của server (phòng chống bằng SYN cookies, firewall).

 Đóng kết nối (4-Way Termination)
1. **FIN**: Bên A (muốn đóng) gửi `FIN, Seq=u` → A sang **FIN_WAIT_1**.
2. **ACK**: Bên B trả `ACK=u+1` → B sang **CLOSE_WAIT**, A sang **FIN_WAIT_2**. Lúc này kết nối **half-close**: A không gửi nữa nhưng **B vẫn có thể gửi nốt dữ liệu** cho A.
3. **FIN**: B gửi xong thì gửi `FIN, Seq=v` → B sang **LAST_ACK**.
4. **ACK**: A trả `ACK=v+1` → A vào **TIME_WAIT**, chờ **2×MSL** (thường 30s–2 phút) rồi mới **CLOSED**; B nhận ACK thì CLOSED ngay.
- **TIME_WAIT** tồn tại để: (1) gửi lại ACK cuối nếu nó bị mất, (2) đảm bảo các segment cũ của kết nối này hết hạn trong mạng trước khi 4-tuple được dùng lại.
- Bước 2 và 3 có thể gộp thành **FIN/ACK** nếu B cũng đóng ngay (thành 3 bước).
- **Đóng đột ngột**: gửi `RST` → huỷ ngay, không qua các bước trên.

 Các trạng thái TCP (TCP State)
- Phía mở kết nối: `CLOSED → SYN_SENT → ESTABLISHED`.
- Phía chờ kết nối: `CLOSED → LISTEN → SYN_RECEIVED → ESTABLISHED`.
- Phía chủ động đóng: `ESTABLISHED → FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED`.
- Phía bị động đóng: `ESTABLISHED → CLOSE_WAIT → LAST_ACK → CLOSED`.
- Ứng dụng thực tế: server có quá nhiều **CLOSE_WAIT** → ứng dụng quên đóng socket; quá nhiều **TIME_WAIT** → server chủ động đóng rất nhiều kết nối ngắn.

 RTT & Retransmission Timeout (RTO)
- **SampleRTT**: thời gian đo được từ lúc gửi segment tới lúc nhận ACK của nó (không đo segment gửi lại — thuật toán Karn).
- SampleRTT dao động → TCP làm trơn bằng trung bình trượt:
- **EstimatedRTT = (1 − α) × EstimatedRTT + α × SampleRTT** (α = 0,125).
- **DevRTT = (1 − β) × DevRTT + β × |SampleRTT − EstimatedRTT|** (β = 0,25).
- **TimeoutInterval = EstimatedRTT + 4 × DevRTT** → mạng càng "thất thường" thì timeout càng dài để tránh gửi lại thừa.
- Mỗi lần timeout xảy ra, TCP **nhân đôi** timeout cho lần gửi lại tiếp theo (exponential backoff).

 Phát hiện mất gói: Timeout & 3 Duplicate ACK
- **Timeout**: hết thời gian chờ mà chưa nhận ACK → gửi lại segment cũ nhất chưa được ACK. Chậm vì phải chờ hết RTO.
- **Fast Retransmit (3 ACK trùng)**: bên gửi nhận **3 duplicate ACK** cho cùng 1 số (tức 4 ACK giống nhau) → suy ra segment kế tiếp đã mất trong khi các segment sau vẫn đến → **gửi lại ngay** không chờ timeout.
- **SACK (Selective ACK)**: bên nhận báo chính xác các khối byte đã nhận → bên gửi chỉ gửi lại đúng phần thiếu.

 Flow Control (Kiểm soát luồng)
- **Mục tiêu**: bên gửi **không làm tràn buffer của bên nhận**.
- **Cơ chế**:
  1. Bên nhận có buffer kích thước RcvBuffer; ứng dụng đọc dữ liệu ra khỏi buffer với tốc độ riêng.
  2. Bên nhận tính **rwnd = RcvBuffer − (LastByteRcvd − LastByteRead)** (phần còn trống) và ghi vào trường **Window** của mọi segment gửi đi.
  3. Bên gửi đảm bảo: **LastByteSent − LastByteAcked ≤ rwnd**.
  4. Nếu rwnd = 0 (**zero window**) → bên gửi dừng, định kỳ gửi **window probe** (1 byte) để biết khi nào bên nhận có chỗ trở lại.
- Option **Window Scale** cho phép cửa sổ lớn hơn 65.535 byte (cần thiết với đường truyền băng thông cao, RTT dài).

 Congestion Control (Kiểm soát tắc nghẽn)
- **Mục tiêu**: bên gửi **không làm nghẽn mạng** (khác flow control là bảo vệ bên nhận).
- **cwnd (congestion window)**: biến bên gửi tự duy trì. Lượng dữ liệu được gửi chưa ACK ≤ **min(cwnd, rwnd)** → tốc độ gửi ≈ cwnd / RTT.
- TCP truyền thống **suy luận tắc nghẽn từ mất gói** (timeout hoặc 3 dup ACK), vì router không báo trực tiếp.
- **Slow Start**:
  1. Bắt đầu với cwnd nhỏ (1 MSS theo lý thuyết; hệ điều hành hiện đại thường 10 MSS).
  2. Mỗi ACK nhận được → cwnd += 1 MSS → cwnd **tăng gấp đôi sau mỗi RTT** (tăng theo hàm mũ, "slow" chỉ ở điểm xuất phát).
  3. Dừng khi cwnd đạt ngưỡng **ssthresh** → chuyển sang Congestion Avoidance, hoặc khi có mất gói.
- **Congestion Avoidance**: cwnd chỉ tăng **1 MSS mỗi RTT** (tuyến tính) để dò băng thông thận trọng.
- **Khi phát hiện mất gói**:
- **Timeout** (nghẽn nặng): ssthresh = cwnd/2, **cwnd = 1 MSS**, quay lại Slow Start.
- **3 duplicate ACK** (nghẽn nhẹ – mạng vẫn chuyển được gói): ssthresh = cwnd/2, cwnd = ssthresh + 3 MSS → **Fast Recovery** → sau đó vào Congestion Avoidance.
- **TCP Tahoe vs Reno**: Tahoe luôn đưa cwnd về 1 MSS với mọi kiểu mất gói; Reno có Fast Recovery (chỉ giảm một nửa khi gặp 3 dup ACK).
- **AIMD (Additive Increase, Multiplicative Decrease)**: tăng cộng dần, giảm theo cấp số nhân → tạo đồ thị cwnd hình **răng cưa** đặc trưng, giúp các luồng TCP chia băng thông công bằng.
- **Thuật toán hiện đại**: **CUBIC** (mặc định trên Linux, tăng cwnd theo hàm bậc 3 phù hợp mạng tốc độ cao), **BBR** (Google, ước lượng băng thông và RTT thay vì chờ mất gói). **ECN** cho phép router đánh dấu "sắp nghẽn" thay vì drop gói.

#### UDP (User Datagram Protocol) 

 Đặc điểm
- **Connectionless**: không bắt tay, gửi ngay.
- **Unreliable**: không ACK, không gửi lại, không đảm bảo thứ tự; không có flow control và congestion control.
- **Message-oriented**: giữ nguyên ranh giới message — gửi 1 datagram thì bên kia nhận đúng 1 datagram.
- Hỗ trợ **broadcast và multicast** (TCP không hỗ trợ).

 Cấu trúc UDP Header (chỉ 8 byte)
- **Source Port (16 bit)**: có thể bằng 0 nếu không cần phản hồi.
- **Destination Port (16 bit)**.
- **Length (16 bit)**: độ dài header + dữ liệu (tối thiểu 8).
- **Checksum (16 bit)**: tuỳ chọn với IPv4, **bắt buộc với IPv6**; chỉ phát hiện lỗi, gói lỗi bị bỏ.

 Vì sao vẫn dùng UDP
- **Không tốn thời gian bắt tay** → DNS trả lời trong 1 RTT.
- **Không lưu trạng thái kết nối** → server phục vụ được rất nhiều client.
- **Header nhỏ** (8 byte so với 20 byte của TCP).
- **Ứng dụng tự kiểm soát tốc độ gửi**, không bị TCP "ghìm" khi mất gói → phù hợp dữ liệu thời gian thực: gói đến trễ còn vô dụng hơn là mất.
- Nếu cần tin cậy → **ứng dụng tự cài đặt** (TFTP dùng stop-and-wait, QUIC tự làm lại cả TCP + TLS trên UDP).

 Ứng dụng tiêu biểu dùng UDP
- DNS (53), DHCP (67/68), TFTP (69), NTP (123), SNMP (161/162), Syslog (514), VoIP/RTP, video call, live streaming, game online, QUIC/HTTP3, VPN (WireGuard, IPsec NAT-T 4500).

#### So sánh TCP vs UDP

| Tiêu chí | TCP | UDP |
|---|---|---|
| Kết nối | Có (3-way handshake) | Không |
| Độ tin cậy | ACK, gửi lại, đúng thứ tự | Không đảm bảo |
| Flow/Congestion control | Có | Không |
| Header | 20–60 byte | 8 byte |
| Tốc độ/độ trễ | Chậm hơn | Nhanh, trễ thấp |
| Broadcast/Multicast | Không | Có |
| Ví dụ | HTTP, SSH, FTP, SMTP, BGP | DNS, DHCP, VoIP, streaming, TFTP |

#### QUIC
- Giao thức transport thế hệ mới (ban đầu của Google, nay là chuẩn IETF — RFC 9000), nền tảng của **HTTP/3**, chạy **trên UDP**.
- Tự cài đặt lại trong không gian ứng dụng các tính năng của TCP: tin cậy, flow control, congestion control.
- **Tích hợp TLS 1.3** ngay trong handshake → kết nối bảo mật chỉ **1 RTT**, kết nối lại **0-RTT** (TCP + TLS 1.2 cần 3 RTT).
- **Multiplexing nhiều stream độc lập** → mất gói ở stream này không chặn stream khác (hết HOL blocking tầng transport).
- **Connection ID** thay cho 4-tuple → hỗ trợ đổi mạng (Wi-Fi ↔ 4G) không mất kết nối.
- Hầu hết header cũng được mã hoá → middlebox khó can thiệp; nhược điểm: firewall doanh nghiệp đôi khi chặn UDP 443, trình duyệt sẽ tự lùi về TCP.

#### SCTP (Stream Control Transmission Protocol)
- Giao thức transport lai giữa TCP và UDP: hướng kết nối và tin cậy như TCP, nhưng hỗ trợ **multi-streaming** (nhiều luồng độc lập trong 1 kết nối, lỗi ở luồng này không chặn luồng khác — tránh HOL blocking) và **multi-homing** (1 kết nối dùng được nhiều địa chỉ IP dự phòng). Dùng nhiều trong mạng viễn thông (báo hiệu SS7 qua IP).

---
### LAYER 3 — NETWORK

> Tầng **đánh địa chỉ logic (IP)** và **định tuyến gói tin qua nhiều mạng** để tới đích. PDU: **Packet**. Thiết bị chính: Router, Layer 3 Switch (xem **Phần 3**).

#### IP là gì
- **IP (Internet Protocol)** định danh mỗi interface bằng 1 địa chỉ logic và cung cấp cơ chế chuyển gói giữa các mạng.
- Là giao thức **best-effort**: **connectionless** (không bắt tay), **unreliable** (không ACK, không gửi lại, không đảm bảo thứ tự) — việc tin cậy giao cho TCP ở Layer 4.
- 2 phiên bản đang dùng song song: **IPv4** (32 bit) và **IPv6** (128 bit).

#### Cấu trúc IPv4 Header (20–60 byte) 
- **Version (4 bit)**: = 4.
- **IHL (4 bit)**: độ dài header (đơn vị 4 byte).
- **DSCP (6 bit) + ECN (2 bit)** (trước gọi là ToS): đánh dấu QoS và báo tắc nghẽn.
- **Total Length (16 bit)**: tổng độ dài gói (header + data), tối đa 65.535 byte.
- **Identification (16 bit), Flags (3 bit: DF – Don't Fragment, MF – More Fragments), Fragment Offset (13 bit)**: phục vụ phân mảnh.
- **TTL (8 bit)**: mỗi router giảm 1; về 0 thì gói bị huỷ và router gửi ICMP Time Exceeded → **chống gói lặp vô hạn** khi có routing loop. Giá trị ban đầu phổ biến: 64 (Linux), 128 (Windows), 255 (Cisco).
- **Protocol (8 bit)**: giao thức tầng trên — `1` ICMP, `6` TCP, `17` UDP, `47` GRE, `50` ESP, `51` AH, `88` EIGRP, `89` OSPF.
- **Header Checksum (16 bit)**: chỉ kiểm tra header; phải **tính lại ở mỗi router** vì TTL thay đổi.
- **Source IP / Destination IP (32 bit mỗi trường)**.
- **Options**: hiếm dùng (record route, timestamp).

#### Địa chỉ IPv4 

 Cấu trúc
- 32 bit, viết dạng **dotted-decimal**: 4 octet, mỗi octet 0–255 (`192.168.1.10` = `11000000.10101000.00000001.00001010`).
- Gồm 2 phần: **Network portion** (xác định mạng) + **Host portion** (xác định thiết bị trong mạng), ranh giới do **subnet mask** quyết định.
- **Địa chỉ phân cấp (Hierarchical addressing)**: giống "mã vùng + số máy" → router chỉ cần nhớ đường tới **cả mạng**, không cần nhớ từng host → bảng định tuyến nhỏ gọn, có thể gộp (summarize) nhiều mạng thành 1 route.

 Phân lớp địa chỉ (Classful — kiến thức lịch sử nhưng vẫn hay thi)
- **Class A**: `1.0.0.0 – 126.255.255.255`, mask mặc định `/8` (bit đầu `0`).
- **Class B**: `128.0.0.0 – 191.255.255.255`, mask `/16` (bit đầu `10`).
- **Class C**: `192.0.0.0 – 223.255.255.255`, mask `/24` (bit đầu `110`).
- **Class D**: `224.0.0.0 – 239.255.255.255` — **multicast**.
- **Class E**: `240.0.0.0 – 255.255.255.255` — thử nghiệm.
- `127.0.0.0/8` dành cho loopback. Chia lớp cứng gây lãng phí → được thay bằng **CIDR** (classless) từ 1993.

 Các loại địa chỉ theo phạm vi sử dụng
- **IP Public**: duy nhất toàn cầu, định tuyến được trên Internet, do IANA → RIR (APNIC cho châu Á – Thái Bình Dương) → ISP cấp phát.
- **IP Private (RFC 1918)**: dùng tự do trong mạng nội bộ, **không định tuyến trên Internet** → cần **NAT** để ra ngoài.
- `10.0.0.0/8` (10.0.0.0 – 10.255.255.255)
- `172.16.0.0/12` (172.16.0.0 – 172.31.255.255)
- `192.168.0.0/16` (192.168.0.0 – 192.168.255.255)
- **Loopback** `127.0.0.0/8` (thường `127.0.0.1`): gói gửi tới không bao giờ ra khỏi máy → dùng test TCP/IP stack và dịch vụ cục bộ.
- **APIPA / Link-local** `169.254.0.0/16`: Windows tự gán khi **không xin được IP từ DHCP** → dấu hiệu nhận biết lỗi DHCP khi troubleshoot.
- **CGNAT (Shared address)** `100.64.0.0/10`: ISP dùng khi NAT nhiều khách hàng sau 1 IP public.
- **`0.0.0.0`**: "địa chỉ không xác định" (client DHCP chưa có IP) hoặc **default route** `0.0.0.0/0`.
- **`255.255.255.255`**: limited broadcast — gửi tới mọi host trong mạng hiện tại, router không chuyển tiếp.

 Các loại địa chỉ trong 1 subnet
- **Network address**: phần host **toàn bit 0** — đại diện cả mạng, không gán cho host (vd `192.168.1.0/24`).
- **Broadcast address**: phần host **toàn bit 1** — gửi tới mọi host trong subnet (vd `192.168.1.255`), không gán cho host.
- **Host address**: các địa chỉ nằm giữa 2 địa chỉ trên — gán cho thiết bị (`.1` → `.254`).
- **Unicast** (1 → 1), **Broadcast** (1 → tất cả trong subnet), **Multicast** (1 → nhóm đã đăng ký, dải `224.0.0.0/4`; ví dụ `224.0.0.5` OSPF, `224.0.0.10` EIGRP, `224.0.0.18` VRRP).

#### Subnet Mask, CIDR, Subnetting, VLSM 

 Subnet Mask & CIDR
- **Subnet mask**: 32 bit gồm dãy bit 1 liên tục (phần network) rồi tới dãy bit 0 (phần host). `255.255.255.0` = 24 bit 1.
- **CIDR notation**: viết gọn số bit 1 thành `/n` — `192.168.1.0/24`.
- Máy tính xác định **network address** bằng phép **AND** giữa IP và mask: `192.168.1.130 AND 255.255.255.192 = 192.168.1.128`.
- Host dùng phép AND này để quyết định: đích **cùng subnet** → gửi trực tiếp (ARP tìm MAC của đích); **khác subnet** → gửi cho default gateway.

 Các công thức cốt lõi
- Số subnet tạo ra = **2^s** (s = số bit mượn từ phần host).
- Số host khả dụng mỗi subnet = **2^h − 2** (h = số bit host còn lại; trừ network và broadcast).
- **Block size (magic number)** = **256 − giá trị mask ở octet "đang chia"** → khoảng cách giữa các subnet.
- Giá trị các octet mask cần thuộc: `128, 192, 224, 240, 248, 252, 254, 255` (tương ứng 1→8 bit 1).

 Subnetting — Workflow chia mạng theo số subnet
> Bài toán: chia `192.168.10.0/24` thành **4 subnet** bằng nhau.

1. Số bit cần mượn: 2^s ≥ 4 → **s = 2** → mask mới **/26** = `255.255.255.192`.
2. Số host mỗi subnet: 32 − 26 = 6 bit host → 2^6 − 2 = **62 host**.
3. Block size: 256 − 192 = **64** → các subnet bắt đầu tại `.0`, `.64`, `.128`, `.192`.
4. Liệt kê từng subnet:
- `192.168.10.0/26`: host `.1 – .62`, broadcast `.63`
- `192.168.10.64/26`: host `.65 – .126`, broadcast `.127`
- `192.168.10.128/26`: host `.129 – .190`, broadcast `.191`
- `192.168.10.192/26`: host `.193 – .254`, broadcast `.255`

 Subnetting — Workflow tìm subnet của 1 IP bất kỳ
> Bài toán: IP `172.16.45.200/20` thuộc subnet nào?

1. /20 → mask `255.255.240.0` → octet đang chia là **octet 3** (giá trị 240).
2. Block size = 256 − 240 = **16** → các mạng ở octet 3: 0, 16, 32, **48**...
3. Octet 3 của IP là 45 → nằm trong khoảng **32 – 47**.
4. Kết quả: **Network** `172.16.32.0`, **Broadcast** `172.16.47.255`, dải host `172.16.32.1 – 172.16.47.254`, số host = 2^12 − 2 = **4094**.

 VLSM (Variable Length Subnet Mask) — chia theo nhu cầu thực tế
- Mỗi subnet dùng **mask khác nhau** tuỳ số host cần → tiết kiệm địa chỉ tối đa (yêu cầu giao thức định tuyến classless: OSPF, EIGRP, RIPv2, BGP).
- **Workflow** — chia `192.168.1.0/24` cho: LAN A 100 host, LAN B 50 host, LAN C 20 host, 2 link point-to-point giữa router:
  1. **Sắp xếp yêu cầu từ lớn đến nhỏ** (bắt buộc, tránh chồng lấn).
  2. LAN A 100 host → cần 7 bit host (126) → **/25**: `192.168.1.0/25` (`.0 – .127`).
  3. LAN B 50 host → 6 bit (62) → **/26**: `192.168.1.128/26` (`.128 – .191`).
  4. LAN C 20 host → 5 bit (30) → **/27**: `192.168.1.192/27` (`.192 – .223`).
  5. Link 1 cần 2 host → **/30**: `192.168.1.224/30` (`.225 – .226`); Link 2: `192.168.1.228/30` (`.229 – .230`).
  6. Phần còn trống `192.168.1.232 – .255` để dự phòng mở rộng.
- Link point-to-point có thể dùng **/31** (RFC 3021, không cần network/broadcast) để tiết kiệm hơn nữa.

 Route Summarization (Supernetting)
- Gộp nhiều mạng liên tiếp thành **1 route tổng** → bảng định tuyến nhỏ hơn, giảm ảnh hưởng khi 1 mạng con flap.
- Cách làm: viết các mạng dạng nhị phân, lấy **phần bit giống nhau liên tiếp từ trái sang**.
- Ví dụ: `172.16.0.0/24`, `172.16.1.0/24`, `172.16.2.0/24`, `172.16.3.0/24` → octet 3 là `000000|00`, `000000|01`, `000000|10`, `000000|11` → 22 bit chung → **`172.16.0.0/22`**.

#### IPv6 

 Vì sao cần IPv6
- IPv4 chỉ có ~4,3 tỷ địa chỉ và đã cạn; NAT chỉ là giải pháp tạm và phá vỡ kết nối đầu-cuối.
- IPv6 dùng **128 bit** (~3,4×10³⁸ địa chỉ), header đơn giản hơn, tự cấu hình địa chỉ, không cần NAT.

 Cách viết & rút gọn
- 8 nhóm (hextet) × 16 bit, viết hex, ngăn bởi `:` — `2001:0db8:0000:0000:0000:ff00:0042:8329`.
- **Quy tắc 1**: bỏ số 0 đứng đầu mỗi nhóm → `2001:db8:0:0:0:ff00:42:8329`.
- **Quy tắc 2**: thay **1 chuỗi các nhóm toàn 0 liên tiếp (dài nhất)** bằng `::` — **chỉ 1 lần** trong địa chỉ → `2001:db8::ff00:42:8329`.
- Cấu trúc điển hình: **/48** cấp cho 1 site → **/64** cho mỗi subnet → **64 bit Interface ID** cho host (subnet IPv6 hầu như luôn là /64).

 Các loại địa chỉ IPv6
- **Global Unicast (GUA)** `2000::/3`: tương đương IP public, định tuyến trên Internet.
- **Unique Local (ULA)** `fc00::/7` (thực tế dùng `fd00::/8`): tương đương IP private.
- **Link-Local** `fe80::/10`: **tự động có trên mọi interface bật IPv6**, chỉ dùng trong 1 link (router không chuyển tiếp); dùng làm next-hop của routing protocol và cho NDP.
- **Loopback** `::1/128`; **Unspecified** `::/128` (chưa có địa chỉ); default route `::/0`.
- **Multicast** `ff00::/8`: `ff02::1` (mọi node trong link), `ff02::2` (mọi router), `ff02::5`/`ff02::6` (OSPFv3), **solicited-node** `ff02::1:ffXX:XXXX` (dùng thay ARP broadcast).
- **Anycast**: cùng 1 địa chỉ gán cho nhiều node, gói tới node **gần nhất** (theo routing).
- **Không còn broadcast** trong IPv6 → giảm nhiễu mạng.

 Tạo Interface ID bằng EUI-64
1. Lấy MAC 48 bit, ví dụ `00:1A:2B:3C:4D:5E`, **chia đôi**: `001A2B` | `3C4D5E`.
2. **Chèn `FFFE`** vào giữa → `001A2BFFFE3C4D5E`.
3. **Đảo bit thứ 7** (bit U/L) của byte đầu: `00` → `02`.
4. Kết quả Interface ID: `021A:2BFF:FE3C:4D5E` → ghép với prefix /64. (Hệ điều hành hiện đại thường dùng Interface ID ngẫu nhiên để bảo vệ quyền riêng tư.)

 Các cách cấp địa chỉ IPv6
- **Static**: cấu hình tay (router, server).
- **SLAAC**: host tự tạo địa chỉ từ prefix trong RA của router — không cần DHCP.
- **Stateless DHCPv6**: SLAAC tạo địa chỉ + DHCPv6 chỉ cấp thêm DNS/domain.
- **Stateful DHCPv6**: DHCPv6 cấp phát và quản lý địa chỉ như DHCPv4.
- Router báo cho host dùng cách nào qua cờ **M (Managed)** và **O (Other)** trong RA.

 Workflow SLAAC
1. Host tự tạo **link-local** `fe80::<Interface ID>`.
2. **DAD (Duplicate Address Detection)**: gửi NS tới solicited-node multicast của chính địa chỉ đó; không ai trả lời → địa chỉ là duy nhất.
3. Host gửi **RS (Router Solicitation)** tới `ff02::2`.
4. Router trả **RA (Router Advertisement)** chứa prefix /64, default gateway (chính là link-local của router), cờ M/O.
5. Host ghép prefix + Interface ID → địa chỉ **global unicast** → chạy DAD lần nữa → sẵn sàng.

 IPv6 Header (cố định 40 byte)
- Chỉ còn: Version, Traffic Class, **Flow Label** (đánh dấu luồng), Payload Length, **Next Header** (tương đương Protocol), **Hop Limit** (tương đương TTL), Source, Destination.
- **Bỏ header checksum** (đã có ở L2 và L4), **router không phân mảnh** (chỉ host nguồn phân mảnh), các tuỳ chọn chuyển thành **Extension Header** → router xử lý nhanh hơn.

 Các phương án chuyển đổi IPv4 ↔ IPv6
- **Dual Stack**: thiết bị chạy song song cả IPv4 và IPv6 (phổ biến nhất).
- **Tunneling**: đóng gói IPv6 bên trong IPv4 để đi qua mạng chỉ hỗ trợ IPv4 (6to4, GRE).
- **NAT64/DNS64**: cho phép client chỉ có IPv6 truy cập dịch vụ chỉ có IPv4.

 Cấu hình tham khảo
```
ipv6 unicast-routing                      ! bật định tuyến IPv6 trên router
interface g0/0
 ipv6 address 2001:db8:1:1::1/64          ! địa chỉ tĩnh
 ipv6 address 2001:db8:1:2::/64 eui-64    ! tạo bằng EUI-64
 ipv6 address autoconfig                  ! nhận qua SLAAC (khi làm client)
```

#### NDP (Neighbor Discovery Protocol)
- Giao thức của IPv6, chạy trên **ICMPv6**, thay thế ARP + ICMP Router Discovery + Redirect của IPv4.
- 5 loại message: **RS** (133), **RA** (134), **NS – Neighbor Solicitation** (135), **NA – Neighbor Advertisement** (136), **Redirect** (137).
- **Phân giải địa chỉ (thay ARP)**: gửi NS tới địa chỉ **solicited-node multicast** của IP đích (thay vì broadcast cho cả mạng) → đích trả NA chứa MAC.
- Các chức năng khác: tìm router (RS/RA), **DAD**, tìm prefix cho SLAAC, phát hiện láng giềng không còn truy cập được (NUD).
- Xem bảng láng giềng: `show ipv6 neighbors` (Cisco), `ip-6 neigh` (Linux).

#### MTU & Phân mảnh (Fragmentation) IPv4
- **MTU**: kích thước gói IP lớn nhất 1 link truyền được (Ethernet mặc định **1500 byte**; PPPoE 1492; jumbo frame 9000).
- **Phân mảnh**: router gặp gói lớn hơn MTU của cổng ra → chia thành nhiều fragment; **chỉ máy đích cuối mới ghép lại** (router trung gian không ghép).
- Các trường dùng: cùng **Identification**, **MF = 1** cho mọi mảnh trừ mảnh cuối, **Fragment Offset** (vị trí dữ liệu, đơn vị 8 byte).
- **Ví dụ**: gói 4000 byte (20 header + 3980 data) qua link MTU 1500:
- Mảnh 1: 1480 byte data, offset 0, MF = 1.
- Mảnh 2: 1480 byte data, offset 185 (= 1480/8), MF = 1.
- Mảnh 3: 1020 byte data, offset 370, MF = 0.
- **Nhược điểm**: tốn CPU, mất 1 mảnh là phải gửi lại cả gói → nên tránh.
- **Path MTU Discovery (PMTUD)**: host gửi gói có bit **DF = 1**; router không chuyển được sẽ drop và gửi **ICMP Type 3 Code 4 "Fragmentation Needed"** kèm MTU → host giảm kích thước. Nếu firewall chặn ICMP → "black hole" (kết nối treo khi truyền dữ liệu lớn), thường gặp với VPN/PPPoE → xử lý bằng **TCP MSS clamping** (`ip tcp adjust-mss 1360`).
- IPv6: router **không phân mảnh**, chỉ host nguồn phân mảnh dựa trên PMTUD; MTU tối thiểu 1280 byte.

#### Routing — Nền tảng định tuyến 

 Routing vs Forwarding, Data plane vs Control plane
- **Routing (Control plane)**: router trao đổi thông tin với nhau, chạy thuật toán để **xây dựng bảng định tuyến (RIB)** — diễn ra theo chu kỳ/sự kiện, xử lý bằng CPU.
- **Forwarding (Data plane)**: với **từng gói tin** đến, tra bảng (FIB) và đẩy ra đúng cổng — phải cực nhanh, thường xử lý bằng phần cứng (ASIC).
- **Management plane**: các giao thức để quản trị thiết bị (SSH, SNMP, Syslog, NTP).
- Quy trình xử lý 1 gói bên trong router: xem **Router ở Phần 3**.

 Bảng định tuyến (Routing Table)
- Mỗi dòng (route) cho biết: **mạng đích/prefix**, **nguồn học được route**, **AD/metric**, **next-hop** và/hoặc **interface ra**.
- Ví dụ đọc 1 dòng trên Cisco:
```
O    10.1.1.0/24 [110/2] via 192.168.12.2, 00:05:12, GigabitEthernet0/0
```
- `O` = học từ OSPF; `10.1.1.0/24` = mạng đích; `[110/2]` = **[AD / metric]**; `via 192.168.12.2` = next-hop; `00:05:12` = thời gian route tồn tại; `Gi0/0` = cổng ra.
- Các mã nguồn route: `C` connected (mạng gắn trực tiếp), `L` local (chính IP của interface, /32), `S` static, `S*` default static, `O` OSPF, `D` EIGRP, `R` RIP, `B` BGP.
- **Gateway of last resort**: default route `0.0.0.0/0` — dùng khi không có route nào khớp; không có default route thì gói không khớp sẽ bị drop.

 Quy tắc chọn route 
1. **Longest Prefix Match** (ưu tiên số 1): nhiều route cùng khớp → chọn route có **prefix dài nhất (cụ thể nhất)**.
- Ví dụ: đích `10.1.1.5` khớp cả `10.0.0.0/8`, `10.1.0.0/16`, `10.1.1.0/24` → chọn **/24**.
1. **Administrative Distance (AD)**: nếu **cùng 1 prefix** học từ nhiều nguồn khác nhau → chọn nguồn có **AD nhỏ nhất** (đáng tin cậy nhất).
2. **Metric**: cùng prefix, cùng giao thức → chọn route có **metric nhỏ nhất**.
3. Metric bằng nhau → cài nhiều route và **cân bằng tải ECMP** (Equal-Cost Multi-Path).

 Administrative Distance mặc định (Cisco) — cần thuộc
- Connected **0** · Static **1** · eBGP **20** · EIGRP (internal) **90** · OSPF **110** · IS-IS **115** · RIP **120** · EIGRP (external) **170** · iBGP **200** · Unknown/không tin cậy **255** (không bao giờ được dùng).

 Static Route 
- **Là gì**: route do admin cấu hình tay. AD = 1.
- **Ưu điểm**: không tốn CPU/băng thông, không lộ thông tin mạng, dễ đoán hành vi. **Nhược điểm**: không tự thích nghi khi link đứt, khó quản lý khi mạng lớn.
- **Các loại**:
- **Network route**: tới 1 mạng: `ip route 10.1.1.0 255.255.255.0 192.168.12.2`.
- **Host route**: tới đúng 1 IP (/32): `ip route 10.1.1.5 255.255.255.255 192.168.12.2`.
- **Default route**: `ip route 0.0.0.0 0.0.0.0 203.0.113.1` — dùng nhiều ở router biên ra ISP, mạng stub (chỉ có 1 lối ra).
- **Floating static route**: static có **AD cao hơn** giao thức động (vd 115 > OSPF 110) → chỉ được dùng khi route chính mất → làm **đường dự phòng**: `ip route 0.0.0.0 0.0.0.0 10.2.2.2 115`.
- **Cách chỉ định đường đi**: theo **next-hop IP** (router phải tra tiếp next-hop — recursive lookup), theo **exit interface** (phù hợp link point-to-point), hoặc **fully specified** (cả interface + next-hop, khuyến nghị trên Ethernet).
- IPv6: `ipv6 route ::/0 2001:db8:12::2`.

 Dynamic Routing — phân loại
- **IGP (Interior Gateway Protocol)**: định tuyến **bên trong 1 AS** — OSPF, EIGRP, IS-IS, RIP.
- **EGP (Exterior Gateway Protocol)**: định tuyến **giữa các AS** — BGP.
- Theo thuật toán: **Distance Vector** (RIP), **Advanced DV/Hybrid** (EIGRP), **Link State** (OSPF, IS-IS), **Path Vector** (BGP).
- Theo cách gửi mask: **Classful** (không gửi mask – RIPv1, đã lỗi thời) vs **Classless** (gửi kèm mask, hỗ trợ VLSM/CIDR – mọi giao thức hiện đại).
- **Hội tụ (Convergence)**: trạng thái tất cả router có cùng cái nhìn chính xác về mạng sau khi topology thay đổi — hội tụ càng nhanh, thời gian gián đoạn càng ngắn.

#### Distance Vector vs Link State 

 Distance Vector
- **Nguyên lý**: "định tuyến theo lời đồn" — mỗi router chỉ biết **khoảng cách (metric)** và **hướng (next-hop)** tới đích dựa trên thông tin **hàng xóm trực tiếp** chia sẻ; không biết toàn bộ topology.
- **Thuật toán Bellman-Ford**: `Dx(y) = min { c(x,v) + Dv(y) }` — chi phí từ x tới y = nhỏ nhất của (chi phí tới hàng xóm v + khoảng cách v báo tới y).
- **Workflow**: định kỳ gửi **toàn bộ bảng định tuyến** cho hàng xóm → hàng xóm cập nhật nếu thấy đường tốt hơn → lan dần ra toàn mạng.
- **Vấn đề**: hội tụ chậm; **count-to-infinity** (khi 1 mạng mất, các router "đồn" qua lại làm metric tăng dần mãi).
- **Cơ chế chống loop**:
- **Maximum metric** (RIP: 16 = không tới được).
- **Split horizon**: không quảng bá 1 route ngược lại cổng đã học được route đó.
- **Route poisoning**: mạng mất → quảng bá ngay với metric vô cực.
- **Poison reverse**: gửi ngược lại route đã học với metric vô cực.
- **Hold-down timer**: tạm thời bỏ qua thông tin "tốt hơn" về route vừa mất trong 1 khoảng thời gian.
- **Triggered update**: gửi cập nhật ngay khi có thay đổi, không chờ chu kỳ.

 Link State
- **Nguyên lý**: mỗi router **biết toàn bộ bản đồ mạng** (như có Google Maps) rồi tự tính đường ngắn nhất.
- **Workflow**:
  1. Tìm hàng xóm bằng **Hello**, thiết lập quan hệ láng giềng.
  2. Mỗi router tạo **LSA/LSP** mô tả các link của chính nó (kết nối tới ai, cost bao nhiêu).
  3. **Flooding** LSA tới **mọi router trong vùng** → mọi router có **LSDB giống hệt nhau**.
  4. Mỗi router tự chạy **Dijkstra (SPF)** với chính nó làm gốc → cây đường đi ngắn nhất.
  5. Đưa kết quả tốt nhất vào bảng định tuyến.
  6. Topology thay đổi → chỉ flood LSA thay đổi (**cập nhật theo sự kiện**, không gửi cả bảng định kỳ).
- **Ưu điểm**: hội tụ nhanh, không bị count-to-infinity. **Nhược điểm**: tốn CPU/RAM hơn → cần chia **area** khi mạng lớn.

#### OSPF (Open Shortest Path First) 

 Tổng quan
- Giao thức **link-state**, chuẩn mở (RFC 2328 cho OSPFv2/IPv4, OSPFv3 cho IPv6), AD = **110**, metric = **cost**.
- Chạy trực tiếp trên IP (**protocol 89**), dùng multicast **224.0.0.5** (mọi router OSPF) và **224.0.0.6** (gửi tới DR/BDR).
- CCNA tập trung **single-area OSPFv2**; CCNP đi sâu multi-area, các loại LSA, area đặc biệt, summarization, filtering.

 Thuật ngữ & thành phần
- **Router ID (RID)**: số 32 bit dạng IP định danh router. Chọn theo thứ tự: (1) lệnh `router-id` cấu hình tay → (2) IP **loopback cao nhất** → (3) IP **interface vật lý (up) cao nhất**. RID đổi phải `clear ip ospf process` mới có hiệu lực.
- **Neighbor**: router kề cận chạy OSPF, trao đổi Hello thành công. **Adjacency**: neighbor đã **đồng bộ đầy đủ LSDB** (trạng thái Full).
- **LSA (Link State Advertisement)**: "mẩu tin" mô tả trạng thái link; **LSDB**: tập hợp mọi LSA; mọi router trong cùng area phải có LSDB giống nhau.
- **Area**: nhóm router chia sẻ chung LSDB; **Area 0 (Backbone)** bắt buộc, mọi area khác phải nối vào area 0.
- **Vai trò router**: **Internal router** (mọi interface cùng 1 area), **Backbone router** (có interface trong area 0), **ABR** (nối area 0 với area khác), **ASBR** (đưa route từ nguồn bên ngoài vào OSPF – redistribution).

 5 loại gói OSPF
1. **Hello**: tìm và duy trì neighbor, bầu DR/BDR.
2. **DBD (Database Description)**: tóm tắt danh sách LSA đang có.
3. **LSR (Link State Request)**: xin LSA còn thiếu.
4. **LSU (Link State Update)**: gửi LSA đầy đủ.
5. **LSAck**: xác nhận đã nhận LSU (OSPF tự đảm bảo tin cậy).

 Điều kiện để 2 router thành neighbor  (hay ra đề troubleshoot)
- Cùng **Area ID** trên 2 interface nối nhau.
- Cùng **subnet và subnet mask**.
- Cùng **Hello và Dead timer**.
- Cùng kiểu **xác thực (authentication)** và mật khẩu.
- Cùng cờ **stub area**.
- **Router ID khác nhau**.
- Interface **không bị passive**.
- **MTU khớp nhau** — lệch MTU vẫn thấy neighbor nhưng **kẹt ở ExStart/Exchange**, không lên Full.
- Network type tương thích.

 Workflow hình thành adjacency (các trạng thái neighbor) 
1. **Down**: chưa nhận được Hello nào.
2. **Init**: đã nhận Hello của neighbor, nhưng trong đó **chưa có RID của mình**.
3. **2-Way**: thấy **RID của mình trong Hello** của neighbor → giao tiếp 2 chiều. **Bầu DR/BDR diễn ra ở đây**. Trên mạng broadcast, 2 router DROther dừng lại ở 2-Way (bình thường, không phải lỗi).
4. **ExStart**: bầu **Master/Slave** (RID cao hơn làm master) để quyết định ai dẫn dắt trao đổi DBD.
5. **Exchange**: trao đổi **DBD** – danh sách tóm tắt LSDB.
6. **Loading**: gửi **LSR** xin LSA thiếu, nhận **LSU**, trả **LSAck**.
7. **Full**: LSDB đồng bộ hoàn toàn → chạy SPF → cài route.

 Timers
- Mạng **Broadcast** và **Point-to-Point**: Hello **10s**, Dead **40s** (4 × Hello).
- Mạng NBMA: Hello 30s, Dead 120s.
- Hết Dead timer mà không nhận Hello → neighbor bị coi là down → flood LSA, tính lại SPF.

 DR / BDR (trên mạng multi-access như Ethernet)
- **Vấn đề**: n router trên cùng 1 segment → n(n−1)/2 adjacency, LSA bị flood trùng lặp rất nhiều.
- **Giải pháp**: bầu **DR (Designated Router)** và **BDR (Backup DR)**; các router khác (**DROther**) chỉ lập adjacency Full với DR/BDR → gửi cập nhật tới **224.0.0.6**, DR phát lại cho mọi router qua **224.0.0.5**.
- **Quy tắc bầu**: **OSPF priority cao nhất** (mặc định 1, dải 0–255; **0 = không bao giờ làm DR/BDR**) → nếu bằng nhau, **RID cao nhất**.
- **Không preemptive**: router mới có priority cao hơn gia nhập sau **không cướp** vai trò DR; DR chết → BDR lên làm DR và bầu BDR mới.
- Link **point-to-point** (hoặc cấu hình `ip ospf network point-to-point`) → **không bầu DR/BDR**, hội tụ nhanh hơn.

 OSPF Cost
- **Cost = Reference Bandwidth / Interface Bandwidth**, reference mặc định **100 Mbps**; cost tối thiểu là 1; tổng cost = cộng cost các **interface ra** trên đường đi.
- Ví dụ: 10 Mbps → 10; 100 Mbps → 1; **1 Gbps và 10 Gbps cũng → 1** (vì làm tròn tối thiểu 1) → OSPF không phân biệt được link nhanh.
- Khắc phục: `auto-cost reference-bandwidth 100000` (100 Gbps) — **cấu hình giống nhau trên mọi router**; hoặc đặt tay `ip ospf cost <n>` trên interface.

 Các loại LSA chính (mức CCNP)
- **Type 1 – Router LSA**: mỗi router tạo, mô tả link của nó, flood trong area.
- **Type 2 – Network LSA**: do **DR** tạo, mô tả segment multi-access.
- **Type 3 – Summary LSA**: do **ABR** tạo, quảng bá mạng từ area này sang area khác.
- **Type 4 – ASBR Summary**: ABR chỉ đường tới ASBR. **Type 5 – External LSA**: ASBR quảng bá route bên ngoài. **Type 7**: external trong area NSSA.

 Cấu hình & kiểm tra tham khảo
```
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.255 area 0     ! bật OSPF trên interface thuộc dải này (dùng wildcard)
 passive-interface GigabitEthernet0/2    ! quảng bá mạng LAN nhưng không gửi Hello ra đó
 default-information originate           ! quảng bá default route cho router khác
 auto-cost reference-bandwidth 100000
!
interface GigabitEthernet0/1              ! cách 2: bật trực tiếp trên interface
 ip ospf 1 area 0
 ip ospf network point-to-point
```
- `show ip ospf neighbor` (trạng thái neighbor), `show ip ospf interface brief` (area, cost, vai trò DR/BDR), `show ip route ospf`, `show ip ospf database`.

#### EIGRP (Enhanced Interior Gateway Routing Protocol)
- Giao thức của Cisco (đã công bố một phần RFC 7868), **advanced distance vector**; AD **90** (internal) / **170** (external); IP protocol **88**, multicast **224.0.0.10**.
- Dùng thuật toán **DUAL** → hội tụ rất nhanh vì chuẩn bị sẵn đường dự phòng không loop.
- **Metric** tổng hợp (mặc định dựa trên **bandwidth nhỏ nhất** trên đường + **tổng delay**), điều chỉnh qua K-values.
- **3 bảng**: Neighbor table, Topology table (mọi đường học được), Routing table (đường tốt nhất).
- **Thuật ngữ**: **Feasible Distance (FD)** = metric tốt nhất từ router tới đích; **Reported/Advertised Distance (RD)** = metric từ hàng xóm tới đích; **Successor** = next-hop tốt nhất; **Feasible Successor** = đường dự phòng thoả **Feasibility Condition: RD < FD** (đảm bảo không loop) → chuyển sang ngay khi successor chết.
- Chỉ gửi cập nhật khi có thay đổi (partial, bounded update); hỗ trợ **cân bằng tải không đều chi phí** (lệnh `variance`) – điểm khác biệt so với OSPF.
- Điều kiện neighbor: cùng **AS number**, cùng subnet, cùng K-values, cùng xác thực.

#### RIP (Routing Information Protocol)
- Giao thức **distance-vector** đời đầu, metric = **hop count** (tối đa 15, **16 = không tới được**) → chỉ hợp mạng nhỏ; AD = **120**, chạy trên **UDP 520**.
- Gửi **toàn bộ bảng định tuyến mỗi 30 giây**; hội tụ chậm, áp dụng split horizon, route poisoning, hold-down (180s).
- **RIPv1**: classful, broadcast, không xác thực. **RIPv2**: classless (hỗ trợ VLSM), multicast `224.0.0.9`, có xác thực. **RIPng**: bản cho IPv6.
- Ngày nay chủ yếu còn giá trị học thuật để hiểu thuật toán distance-vector.

#### IS-IS (Intermediate System to Intermediate System)
- Giao thức định tuyến link-state tương tự OSPF về nguyên lý (cũng dùng Dijkstra), phổ biến trong hạ tầng nhà mạng/ISP lớn hơn là mạng doanh nghiệp thông thường.

#### Định tuyến Broadcast & Multicast
- **Broadcast Routing**: gửi gói tin tới **mọi node** trong mạng.
- **Nguồn trùng lặp (N-way unicast)**: gửi riêng lẻ nhiều bản unicast tới từng đích — rất lãng phí băng thông.
- **Flooding không kiểm soát**: mỗi router nhận gói sẽ gửi tiếp ra tất cả các cổng còn lại — đơn giản nhưng dễ gây "bão gói tin" (broadcast storm) do lặp vô hạn nếu mạng có vòng lặp.
- **Flooding có kiểm soát**: cải tiến để tránh lặp vô hạn, ví dụ mỗi router chỉ chuyển tiếp gói mà nó **thấy lần đầu** (dựa vào số thứ tự/nguồn gói).
- **Spanning Tree broadcast**: xây dựng 1 cây bao trùm (spanning tree) không có vòng lặp trên toàn mạng, chỉ gửi gói theo các cạnh của cây này → tối ưu, không lặp lại.
- **Multicast Routing**: chỉ gửi tới các node đã đăng ký nhận nhóm multicast đó, xây dựng theo dạng cây:
- **Shared-tree**: mọi nguồn gửi multicast dùng chung 1 cây duy nhất có gốc tại 1 điểm trung tâm (Rendezvous Point).
- **Source-based tree**: mỗi nguồn gửi (source) có 1 cây tối ưu riêng tính từ chính nó — hiệu quả hơn về đường đi nhưng tốn tài nguyên xây nhiều cây hơn.
- Nguồn chỉ gửi đúng **1 bản sao duy nhất**. Các thiết bị mạng trung gian (switch, router) tự động nhân bản gói tin tại các điểm rẽ nhánh và chỉ chuyển đến những cổng có thiết bị đăng ký nhận.

#### Hierarchical Routing & Autonomous System (AS) 
- **Vấn đề**: Internet có hàng trăm triệu router — không thể để mọi router biết đường tới mọi router khác (bảng quá lớn, flood LSA quá nhiều) và mỗi tổ chức muốn **tự quản lý mạng của mình**.
- **Giải pháp**: gom router thành các **AS (Autonomous System)** — 1 nhóm mạng dưới **cùng 1 quyền quản trị và chính sách định tuyến** (1 ISP, 1 doanh nghiệp lớn), định danh bằng **ASN** (vd AS15169 của Google; ASN private 64512–65534).
- **Intra-AS routing**: bên trong AS, admin tự chọn IGP (OSPF, EIGRP, IS-IS) → tối ưu **hiệu năng** (đường ngắn nhất).
- **Inter-AS routing**: giữa các AS, **bắt buộc dùng chung BGP** → tối ưu theo **chính sách** (chi phí, hợp đồng peering/transit, bảo mật).
- **Gateway router (border router)**: router ở rìa AS, chạy cả IGP (bên trong) và BGP (bên ngoài).

#### BGP (Border Gateway Protocol) 
 Tổng quan
- Giao thức **path-vector**, "keo dán" giữa các AS của Internet (hiện là BGP-4); chạy trên **TCP 179** (TCP lo phần tin cậy).
- **eBGP**: giữa 2 router **khác AS** (AD **20**). **iBGP**: giữa 2 router **cùng AS** (AD **200**) — để phân phối route học từ bên ngoài vào trong AS.
- Neighbor (peer) phải **cấu hình tay** (không tự tìm như OSPF): `neighbor 203.0.113.1 remote-as 65002`.
- Không chọn đường theo "nhanh nhất" mà theo **thuộc tính (attributes) + chính sách**.
- **Chống loop bằng AS_PATH**: router nhận route mà trong AS_PATH có **chính ASN của mình** → bỏ route.

 Các trạng thái BGP neighbor
1. **Idle**: chưa làm gì / đang chờ khởi động lại sau lỗi.
2. **Connect**: đang thiết lập kết nối TCP 179.
3. **Active**: TCP thất bại, đang thử lại (kẹt ở Active thường do sai IP neighbor, sai AS, bị chặn TCP 179, không có route tới peer).
4. **OpenSent**: đã gửi message OPEN (ASN, RID, hold time), chờ OPEN của peer.
5. **OpenConfirm**: đã nhận OPEN hợp lệ, chờ KEEPALIVE.
6. **Established**: trao đổi **UPDATE** (quảng bá/rút route) — trạng thái hoạt động bình thường.
- 4 loại message: **OPEN**, **UPDATE**, **KEEPALIVE** (mặc định 60s, hold time 180s), **NOTIFICATION** (báo lỗi rồi đóng phiên).

 Thuộc tính & thứ tự chọn đường (rút gọn)
1. **Weight** cao nhất (riêng Cisco, chỉ có ý nghĩa trên router cục bộ).
2. **Local Preference** cao nhất (chia sẻ trong AS → điều khiển **traffic đi ra** qua ISP nào).
3. Route do chính router tạo ra (network/redistribute).
4. **AS_PATH ngắn nhất** (đi qua ít AS nhất).
5. **Origin**: IGP < EGP < Incomplete.
6. **MED** thấp nhất (gợi ý cho AS hàng xóm nên **đi vào** qua cổng nào).
7. eBGP được ưu tiên hơn iBGP.
8. Next-hop có IGP metric nhỏ nhất → route cũ nhất → Router ID thấp nhất.

 Lưu ý iBGP
- **iBGP split horizon**: route học từ 1 iBGP peer **không được quảng bá** cho iBGP peer khác → cần **full mesh** iBGP, hoặc dùng **Route Reflector/Confederation** khi AS lớn.

#### FHRP — First Hop Redundancy Protocol (VRRP, HSRP, GLBP) 

 Vấn đề cần giải quyết
- Host chỉ cấu hình **1 default gateway**. Nếu router gateway đó chết → cả subnet mất kết nối ra ngoài, dù có router thứ 2 dự phòng.
- **Giải pháp**: nhiều router vật lý cùng chia sẻ **1 IP ảo + 1 MAC ảo**; host đặt gateway = IP ảo; router nào đang "active/master" sẽ trả lời cho IP/MAC ảo đó.

 Workflow failover
1. R1 (priority 110) và R2 (priority 100) cùng tham gia nhóm, IP ảo `192.168.1.254`.
2. R1 priority cao hơn → làm **Active/Master**, trả lời ARP cho IP ảo bằng **MAC ảo**; R2 làm Standby/Backup.
3. Host gửi traffic tới MAC ảo → R1 xử lý; 2 router liên tục trao đổi Hello.
4. R1 chết → R2 không nhận Hello trong **hold/dead time** → R2 lên Active, chiếm IP + MAC ảo và gửi **gratuitous ARP** để switch cập nhật MAC table.
5. Host **không cần đổi gì** (ARP cache vẫn trỏ về MAC ảo) → gián đoạn chỉ vài giây.
6. R1 sống lại: nếu bật **preempt** → R1 giành lại vai trò Active; không bật → R2 giữ tiếp.

 VRRP (Virtual Router Redundancy Protocol)
- **Chuẩn mở** (RFC 5798); vai trò **Master / Backup**; IP protocol **112**, multicast **224.0.0.18**.
- MAC ảo `0000.5e00.01XX` (XX = số group); priority mặc định **100**; **preempt bật mặc định**.
- IP ảo **có thể trùng IP thật** của 1 router (router đó là "owner", priority 255).

 HSRP (Hot Standby Router Protocol)
- **Độc quyền Cisco**; vai trò **Active / Standby**; Hello 3s, Hold 10s.
- HSRPv1: multicast 224.0.0.2, MAC ảo `0000.0c07.acXX`; HSRPv2: multicast 224.0.0.102, MAC `0000.0c9f.fXXX`, hỗ trợ IPv6.
- Priority mặc định **100**; **preempt tắt mặc định**.
- Có thể kết hợp **object tracking**: theo dõi link uplink, nếu uplink đứt thì tự giảm priority để nhường vai trò.

 GLBP (Gateway Load Balancing Protocol)
- Của Cisco; ngoài dự phòng còn **cân bằng tải**: 1 IP ảo nhưng **nhiều MAC ảo** — **AVG** trả lời ARP bằng MAC của các **AVF** khác nhau → mỗi nhóm host dùng 1 router khác nhau.

 Cấu hình tham khảo (HSRP)
```
interface g0/1
 ip address 192.168.1.2 255.255.255.0
 standby version 2
 standby 1 ip 192.168.1.254
 standby 1 priority 110
 standby 1 preempt
```
- Kiểm tra: `show standby brief` (HSRP), `show vrrp brief` (VRRP).

#### ICMP (Internet Control Message Protocol) 

 ICMP là gì
- Giao thức "**báo lỗi và chẩn đoán**" đi kèm IP (IP protocol **1**); được đóng gói trong gói IP nhưng xếp vào Layer 3 vì phục vụ chính IP.
- Không mang dữ liệu ứng dụng; dùng để thiết bị báo cho nhau: đích không tới được, TTL hết hạn, cần phân mảnh...
- Mỗi message có **Type** và **Code**.

 Các loại ICMP message quan trọng
- **Type 8 – Echo Request / Type 0 – Echo Reply**: dùng cho ping.
- **Type 3 – Destination Unreachable**, các code hay gặp:
- Code 0 Network unreachable (router không có route), Code 1 Host unreachable (tới được mạng nhưng không ARP được host), Code 3 **Port unreachable** (host có nhưng port UDP không mở), Code 4 **Fragmentation needed & DF set** (PMTUD), Code 13 Administratively prohibited (bị ACL chặn).
- **Type 11 – Time Exceeded**: Code 0 TTL về 0 khi đang chuyển tiếp (dùng cho traceroute).
- **Type 5 – Redirect**: router báo host "có gateway khác tốt hơn cho đích này".

 Ping — workflow
1. Máy nguồn gửi **Echo Request** (kèm số thứ tự, timestamp) tới đích.
2. Đích nhận được → trả **Echo Reply** với nội dung giống hệt.
3. Nguồn tính **RTT**, tỉ lệ mất gói, TTL còn lại (đoán được OS/số hop).
- Ký hiệu kết quả ping trên Cisco: `!` thành công, `.` timeout, `U` nhận Destination Unreachable.
- Lần ping đầu trên Cisco thường ra `.!!!!` → gói đầu bị mất do **chờ ARP** tìm MAC — không phải lỗi.
- Ping thất bại **không chắc là đích chết**: firewall có thể chặn ICMP. **Extended ping** trên Cisco cho phép chọn IP nguồn, kích thước, bit DF → kiểm tra đường về và MTU.

 Traceroute — workflow
1. Gửi gói tới đích với **TTL = 1** → router đầu tiên giảm TTL về 0, huỷ gói và trả **ICMP Time Exceeded** → biết được IP + RTT của **hop 1**.
2. Gửi tiếp với **TTL = 2** → router thứ 2 trả Time Exceeded → biết **hop 2**.
3. Lặp lại, tăng TTL dần (mỗi TTL gửi **3 gói thăm dò** → hiển thị 3 giá trị RTT).
4. Gói tới đích:
- **Windows `tracert`** dùng ICMP Echo → đích trả **Echo Reply** → dừng.
- **Linux/Cisco `traceroute`** dùng **UDP tới port cao (33434+)** → đích trả **ICMP Port Unreachable** → dừng.
- Dấu `* * *` = hop đó không phản hồi (chặn ICMP hoặc giới hạn tốc độ) — không nhất thiết là đứt mạng nếu các hop sau vẫn có kết quả.
- Ứng dụng: xác định **gói bị dừng ở đâu**, phát hiện **routing loop** (các hop lặp lại), xem hop nào tăng độ trễ đột biến.

#### NAT (Network Address Translation) 

 NAT là gì & vì sao cần
- Kỹ thuật **thay đổi địa chỉ IP (và port) trong header** khi gói đi qua router/firewall biên — phổ biến nhất là đổi **IP private → IP public** để mạng nội bộ truy cập Internet.
- Lợi ích: **tiết kiệm IPv4 public** (cả công ty dùng chung 1 IP), **che giấu cấu trúc mạng nội bộ**, đổi ISP không phải đánh lại IP nội bộ.

 4 thuật ngữ địa chỉ NAT (Cisco) 
- **Inside Local**: IP của host nội bộ **nhìn từ bên trong** (thường là private) — vd `192.168.1.10`.
- **Inside Global**: IP **đại diện cho host nội bộ khi nhìn từ bên ngoài** (public, sau khi NAT) — vd `203.0.113.5`.
- **Outside Local**: IP của host bên ngoài **nhìn từ bên trong** (thường = outside global).
- **Outside Global**: IP **thật** của host bên ngoài — vd `8.8.8.8`.
- Mẹo nhớ: **Inside/Outside** = host nằm ở phía nào; **Local/Global** = đang nhìn từ phía trong hay phía ngoài.

 Các loại NAT
- **Static NAT**: ánh xạ **cố định 1-1** giữa 1 IP private và 1 IP public → dùng khi server nội bộ cần được truy cập từ Internet.
- **Dynamic NAT**: ánh xạ 1-1 nhưng **lấy từ 1 pool IP public**, cấp phát khi có traffic; hết IP trong pool → host sau phải chờ.
- **PAT (Port Address Translation) / NAT Overload**: **nhiều IP private dùng chung 1 IP public**, phân biệt nhau bằng **số port nguồn** → kiểu phổ biến nhất (mạng gia đình, văn phòng). Về lý thuyết 1 IP public phục vụ ~65.000 phiên đồng thời mỗi giao thức.
- **Port Forwarding (Static PAT)**: ánh xạ cố định `IP public:port` → `IP private:port` → public 1 dịch vụ (vd camera, web server) ra Internet mà vẫn dùng chung IP.

 Workflow PAT
1. PC `192.168.1.10` gửi DNS query: **src `192.168.1.10:50000` → dst `8.8.8.8:53`**.
2. Gói tới router qua interface **ip nat inside** → router kiểm tra ACL xem IP nguồn có được phép NAT không.
3. Router đổi src thành **`203.0.113.5:50000`** (nếu port đã bị host khác dùng thì đổi sang port khác), **ghi lại bản ghi vào NAT table**, rồi gửi ra interface **ip nat outside**.
4. Server trả lời: **src `8.8.8.8:53` → dst `203.0.113.5:50000`**.
5. Router tra NAT table → đổi dst về **`192.168.1.10:50000`** → chuyển vào mạng trong.
6. Bản ghi bị xoá khi hết thời gian không có traffic (timeout).
- Ví dụ 1 dòng NAT table (`show ip nat translations`):
```
Pro  Inside global        Inside local        Outside local    Outside global
udp  203.0.113.5:50000    192.168.1.10:50000  8.8.8.8:53       8.8.8.8:53
```

 Hạn chế của NAT
- **Phá vỡ kết nối đầu-cuối**: bên ngoài không thể chủ động kết nối vào host nội bộ nếu không có port forwarding → khó cho P2P, VoIP, game (cần kỹ thuật NAT traversal: STUN/TURN).
- Gây lỗi với giao thức nhúng IP trong payload (FTP active, SIP) → cần ALG; với **IPsec** cần **NAT-T** (đóng gói ESP vào **UDP 4500**).
- Tốn tài nguyên router, khó truy vết người dùng khi điều tra (nhiều người chung 1 IP) → cần lưu log NAT.
- **CGNAT**: ISP NAT thêm 1 lớp nữa (dải `100.64.0.0/10`) → khách hàng không có IP public riêng, không mở port được.

 Cấu hình tham khảo (Cisco)
```
! Khai báo interface trong/ngoài
interface g0/1
 ip nat inside
interface g0/0
 ip nat outside
!
! PAT: toàn bộ LAN dùng chung IP của g0/0
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface g0/0 overload
!
! Static NAT cho server
ip nat inside source static 192.168.1.20 203.0.113.20
! Port forwarding: 203.0.113.5:8080 → web server nội bộ port 80
ip nat inside source static tcp 192.168.1.30 80 203.0.113.5 8080
!
! Dynamic NAT dùng pool
ip nat pool PUBLIC 203.0.113.100 203.0.113.110 netmask 255.255.255.0
ip nat inside source list 1 pool PUBLIC
```
- Kiểm tra: `show ip nat translations`, `show ip nat statistics`, xoá bảng: `clear ip nat translation *`.

#### DHCP (Dynamic Host Configuration Protocol) 
> Về bản chất DHCP là giao thức tầng Application (**UDP 67 server / 68 client**), trình bày ở Layer 3 vì phục vụ trực tiếp việc cấp địa chỉ IP.

 DHCP là gì
- Giao thức **tự động cấp cấu hình IP** cho thiết bị khi vào mạng, gồm: **IP address, subnet mask, default gateway, DNS server**, domain name, **lease time** (thời gian thuê)...
- Lợi ích: không phải cấu hình tay từng máy, tránh trùng IP, tái sử dụng địa chỉ của máy đã rời mạng.
- 3 kiểu cấp phát: **Dynamic** (cấp từ pool, có thời hạn – phổ biến), **Automatic** (cấp vĩnh viễn), **Manual/Reservation** (luôn cấp đúng 1 IP cho 1 MAC nhất định – dùng cho máy in, server).

 Thành phần
- **DHCP Client**: thiết bị xin IP.
- **DHCP Server**: quản lý **pool/scope** địa chỉ, danh sách IP loại trừ, các option, bảng binding (IP ↔ MAC ↔ lease). Có thể là Windows Server, Linux, router Cisco, firewall.
- **DHCP Relay Agent**: router/L3 switch chuyển tiếp bản tin DHCP khi client và server **khác subnet**.

 Workflow DORA 
1. **Discover** (client → broadcast): client chưa có IP gửi: src IP `0.0.0.0:68` → dst IP `255.255.255.255:67`, dst MAC `FF:FF:FF:FF:FF:FF`, kèm MAC của client (trường chaddr) → "Có DHCP server nào không?".
2. **Offer** (server → client): server chọn 1 IP rảnh trong pool, gửi đề nghị gồm IP (trường yiaddr), mask, gateway, DNS, lease time, **Server Identifier**. Gửi unicast hoặc broadcast tuỳ cờ broadcast client yêu cầu.
3. **Request** (client → broadcast): client chọn 1 offer (thường cái đến đầu tiên) và gửi **broadcast** kèm Server Identifier của server được chọn → vừa xin chính thức, vừa **báo cho các server khác** thu hồi offer của họ.
4. **Acknowledge (ACK)** (server → client): server xác nhận, ghi vào bảng binding. Client thường kiểm tra trùng IP bằng ARP (gratuitous ARP) trước khi dùng; nếu phát hiện trùng → gửi **DHCPDECLINE** và làm lại từ đầu.

 Các message khác
- **DHCPNAK**: server từ chối Request (vd client mang IP cũ sang subnet khác) → client làm lại DORA.
- **DHCPRELEASE**: client trả IP trước hạn (`ipconfig /release`).
- **DHCPINFORM**: client đã có IP tĩnh, chỉ xin thêm option (DNS...).

 Lease & gia hạn (Renewal)
1. **T1 = 50% thời gian lease**: client gửi **Request unicast** trực tiếp tới server cũ để gia hạn → nhận ACK là xong.
2. **T2 = 87,5% lease** mà chưa gia hạn được (server cũ chết) → client **broadcast Request** tới bất kỳ server nào (rebinding).
3. **Hết lease** mà vẫn không gia hạn được → client **bỏ IP**, quay lại Discover; Windows sẽ tự gán **APIPA 169.254.x.x** trong lúc chờ.

 DHCP Relay — workflow
- **Vấn đề**: Discover là **broadcast**, mà **router không chuyển tiếp broadcast** → client ở VLAN khác server không xin được IP.
1. Client broadcast Discover trong VLAN 10.
2. Router/L3 switch có cấu hình `ip helper-address <IP server>` trên interface VLAN 10 nhận broadcast đó.
3. Relay **chuyển thành unicast** gửi tới DHCP server, đồng thời điền **IP interface của mình vào trường giaddr** → server dựa vào giaddr để chọn **đúng pool của subnet VLAN 10**.
4. Server trả Offer/ACK về relay → relay chuyển cho client.
- Lệnh `ip helper-address` mặc định còn chuyển tiếp 1 số dịch vụ UDP broadcast khác (TFTP, DNS, NetBIOS...).

 DHCP Options hay gặp
- **Option 1** subnet mask · **3** default gateway (router) · **6** DNS server · **15** domain name · **51** lease time · **53** loại message DHCP · **43** vendor-specific (báo IP của **Wireless LAN Controller** cho AP Cisco) · **66/150** TFTP server (IP phone tải cấu hình) · **82** relay agent information (dùng với DHCP snooping).

 Bảo mật DHCP
- **Rogue DHCP server**: 1 máy tự dựng DHCP server trả gateway/DNS giả → tấn công MITM; **DHCP starvation**: gửi Discover với MAC giả liên tục để vét cạn pool.
- Phòng chống bằng **DHCP Snooping** trên switch (xem Bảo mật Layer 2).

 Cấu hình tham khảo (Cisco làm DHCP server)
```
ip dhcp excluded-address 192.168.10.1 192.168.10.10   ! không cấp dải dành cho gateway/server
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8 1.1.1.1
 domain-name lab.local
 lease 7                                              ! 7 ngày
!
! Làm relay trên interface gateway của subnet client
interface vlan 20
 ip helper-address 10.0.0.100
!
! Router làm DHCP client (vd cổng WAN)
interface g0/0
 ip address dhcp
```
- Kiểm tra: `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`; client Windows: `ipconfig /all`, `ipconfig /renew`.

#### Default Gateway 
- **Là gì**: địa chỉ IP của router (hoặc SVI của L3 switch) **trong cùng subnet với host**, là nơi host gửi mọi gói có **đích ngoài subnet**.
- **Workflow host quyết định gửi gói**:
  1. Host AND IP đích với subnet mask của mình → so với network của mình.
  2. **Cùng subnet** → ARP tìm MAC **của chính đích** → gửi trực tiếp.
  3. **Khác subnet** → ARP tìm MAC **của default gateway** → gửi frame tới gateway (dst MAC = gateway, dst IP vẫn là đích thật).
- Sai/thiếu default gateway → ping được máy cùng subnet nhưng **không ra được mạng khác/Internet** (triệu chứng kinh điển khi troubleshoot).
- Default gateway phải **cùng subnet với host**; thường được cấp qua **DHCP option 3**.
- **Switch Layer 2** cũng cần `ip default-gateway <IP>` để có thể được quản trị từ xa (SSH) từ mạng khác.
- Đảm bảo dự phòng cho gateway bằng **FHRP** (xem trên).

#### ACL (Access Control List) 

 ACL là gì
- **Danh sách có thứ tự** các dòng luật (**ACE**) `permit`/`deny` dựa trên các trường header (IP nguồn/đích, giao thức, port) — áp dụng trên interface router/L3 switch để **lọc traffic**.
- Ngoài lọc traffic, ACL còn dùng để **"chọn" traffic** cho tính năng khác: NAT (chọn IP được NAT), QoS (phân loại), VPN (interesting traffic), giới hạn truy cập VTY/SSH, lọc route.

 Cách ACL xử lý gói 
1. Gói được so khớp **từ dòng trên xuống dưới** theo thứ tự.
2. Gặp **dòng khớp đầu tiên** → thực hiện permit/deny và **dừng**, không xét các dòng sau.
3. Không khớp dòng nào → bị **implicit deny any** (dòng "deny tất cả" ngầm ở cuối mọi ACL).
- Hệ quả: **luật cụ thể đặt trước, luật tổng quát đặt sau**; ACL phải có **ít nhất 1 dòng permit**, nếu không sẽ chặn hết.

 Wildcard mask
- Dùng để chỉ **phần nào của IP phải khớp**: bit **0 = phải khớp**, bit **1 = bỏ qua** (ngược với subnet mask).
- Cách tính nhanh: **wildcard = 255.255.255.255 − subnet mask**. Ví dụ `/24` → `0.0.0.255`, `/26` → `0.0.0.63`.
- Từ khoá: `host 10.1.1.5` = `10.1.1.5 0.0.0.0` (đúng 1 IP); `any` = `0.0.0.0 255.255.255.255` (mọi IP).

 Các loại ACL
- **Standard ACL** (số **1–99, 1300–1999**): chỉ lọc theo **IP nguồn** → đặt **gần đích** (tránh chặn nhầm traffic đi nơi khác).
- **Extended ACL** (số **100–199, 2000–2699**): lọc theo **IP nguồn + IP đích + giao thức + port nguồn/đích** → đặt **gần nguồn** (chặn sớm, tiết kiệm băng thông).
- **Named ACL**: đặt tên thay số, cho phép **chèn/xoá từng dòng theo sequence number** → dễ quản lý, khuyến nghị dùng.

 Hướng áp dụng & quy tắc
- **Inbound (in)**: kiểm tra gói **khi vào interface**, trước khi router tra bảng định tuyến.
- **Outbound (out)**: kiểm tra gói **khi chuẩn bị ra khỏi interface**.
- **Quy tắc 3P**: tối đa 1 ACL **per Protocol** (IPv4/IPv6), **per Port** (mỗi interface), **per Direction** (in/out).
- ACL outbound **không lọc gói do chính router tạo ra** (vd ping từ router).

 Cấu hình tham khảo
```
! Standard: chỉ cho mạng 192.168.10.0/24 SSH vào router
access-list 10 permit 192.168.10.0 0.0.0.255
line vty 0 4
 access-class 10 in
!
! Extended named: chặn VLAN 20 truy cập web server 10.0.0.80, cho phép phần còn lại
ip access-list extended BLOCK-WEB
 10 deny tcp 192.168.20.0 0.0.0.255 host 10.0.0.80 eq 80
 20 deny tcp 192.168.20.0 0.0.0.255 host 10.0.0.80 eq 443
 30 permit ip any any
interface g0/1
 ip access-group BLOCK-WEB in
```
- Kiểm tra: `show access-lists` (xem số lượng gói khớp từng dòng — rất hữu ích khi troubleshoot), `show ip interface g0/1`.

#### IPsec (IP Security) 

 IPsec là gì
- Bộ giao thức bảo mật **ở Layer 3**, bảo vệ từng gói IP → mọi ứng dụng phía trên được bảo vệ mà không cần sửa đổi. Nền tảng của **Site-to-Site VPN** và nhiều Remote Access VPN.
- Dịch vụ cung cấp: **Confidentiality** (mã hoá AES), **Integrity** (SHA/HMAC), **Authentication** (xác thực peer bằng PSK hoặc chứng chỉ), **Anti-replay** (số thứ tự chống phát lại).

 Thành phần
- **AH (Authentication Header, IP protocol 51)**: xác thực + toàn vẹn, **không mã hoá**; không đi qua NAT được → ít dùng.
- **ESP (Encapsulating Security Payload, IP protocol 50)**: **mã hoá** + xác thực + toàn vẹn → dùng phổ biến.
- **IKE (Internet Key Exchange, UDP 500; NAT-T UDP 4500)**: thương lượng thuật toán và tạo khoá tự động.
- **SA (Security Association)**: "hợp đồng" bảo mật giữa 2 peer (thuật toán, khoá, thời hạn), **1 chiều** (mỗi hướng 1 SA), định danh bằng **SPI**.

 2 chế độ đóng gói
- **Transport mode**: giữ nguyên IP header gốc, chỉ bảo vệ phần payload → dùng **giữa 2 host** (hoặc kết hợp GRE over IPsec).
- **Tunnel mode**: mã hoá **toàn bộ gói IP gốc** rồi bọc thêm **IP header mới** (IP của 2 gateway VPN) → che giấu cả IP nội bộ → **dùng cho site-to-site VPN**.

 Workflow thiết lập tunnel IPsec site-to-site
1. **Interesting traffic**: gói từ LAN A tới LAN B khớp crypto ACL → kích hoạt tạo tunnel.
2. **IKE Phase 1**: 2 gateway thương lượng chính sách (mã hoá, hash, xác thực, nhóm DH, thời hạn) → **xác thực lẫn nhau** → trao đổi khoá **Diffie-Hellman** → tạo ra **1 kênh quản lý an toàn** (IKE SA).
3. **IKE Phase 2**: bên trong kênh an toàn đó, thương lượng **IPsec SA** (transform set: ESP + AES + SHA) dùng để mã hoá dữ liệu thật.
4. **Truyền dữ liệu**: gói được đóng gói ESP, mã hoá, gửi qua Internet.
5. **Kết thúc/làm mới**: SA hết thời hạn → thương lượng lại khoá mới; không còn traffic → tunnel bị huỷ.
- **IKEv2** gọn hơn IKEv1 (ít message hơn, hỗ trợ tốt remote access và NAT-T).
- IPsec thuần chỉ mang unicast → muốn chạy OSPF/EIGRP qua tunnel thì dùng **GRE over IPsec** hoặc **VTI**.

#### SDN & Network Automation 

 Mạng truyền thống vs SDN
- **Truyền thống**: mỗi thiết bị tự có **control plane riêng** (tự chạy OSPF, STP...), admin cấu hình **từng thiết bị qua CLI** → chậm, dễ sai sót, khó đồng nhất khi có hàng trăm thiết bị.
- **SDN (Software-Defined Networking)**: **tách control plane** ra khỏi thiết bị, tập trung vào **SDN Controller**; thiết bị chủ yếu làm data plane theo chỉ thị của controller → quản lý **tập trung, lập trình được, tự động hoá** qua API. Tách rời control plane và data plane, quản lý mạng tập trung qua phần mềm

 Kiến trúc 3 lớp của SDN
- **Application layer**: ứng dụng/script (giám sát, bảo mật, tự động hoá) gọi controller.
- **Control layer**: **SDN Controller** — "bộ não" có cái nhìn toàn mạng (Cisco Catalyst Center – trước là DNA Center, OpenDaylight, ONOS).
- **Infrastructure layer**: switch/router/AP thực thi forwarding.
- **Northbound API (NBI)**: giao tiếp **ứng dụng ↔ controller**, thường là **REST API** (JSON qua HTTPS).
- **Southbound API (SBI)**: giao tiếp **controller ↔ thiết bị** — **OpenFlow, NETCONF, RESTCONF, OpFlex**, hoặc cả SSH/SNMP truyền thống.

 Overlay, Underlay, Fabric (mô hình SD-Access / SD-WAN)
- **Underlay**: mạng vật lý thật (switch, router, link, định tuyến IP cơ bản) đảm bảo các thiết bị thông nhau.
- **Overlay**: mạng logic (tunnel, ví dụ **VXLAN**) chạy "đè" lên underlay, tạo kết nối ảo linh hoạt theo chính sách.
- **Fabric**: underlay + overlay kết hợp, được controller quản lý như **1 khối thống nhất**.
- **SD-WAN**: áp dụng SDN cho kết nối chi nhánh — tự chọn đường WAN tốt nhất (MPLS, Internet, 4G) theo ứng dụng.

 OpenFlow
- Giao thức southbound chuẩn mở cho phép controller **cài trực tiếp flow table** xuống switch: mỗi flow entry = **điều kiện khớp (match)** trên các trường header L2–L4 + **hành động (action)**: forward, drop, sửa header, gửi lên controller.
- Hiện thực hoá ý tưởng **generalized forwarding**: 1 thiết bị có thể đóng vai switch, router, firewall hay NAT tuỳ luật được cài.

 YANG, NETCONF, RESTCONF
- **YANG**: **ngôn ngữ mô hình hoá dữ liệu** mô tả cấu trúc cấu hình/trạng thái thiết bị (interface có những trường gì, kiểu dữ liệu gì) → cả con người và phần mềm đều hiểu thống nhất.
- **NETCONF**: giao thức quản lý cấu hình dựa trên YANG, chạy trên **SSH port 830**, dữ liệu **XML**; thao tác `get`, `get-config`, `edit-config`, `commit`; có datastore **running / candidate / startup** và hỗ trợ **transaction** (áp dụng toàn bộ hoặc không áp dụng gì).
- **RESTCONF**: mục đích giống NETCONF (dựa trên YANG) nhưng theo phong cách **REST qua HTTPS**, dữ liệu **JSON hoặc XML**, dùng method GET/POST/PUT/PATCH/DELETE → dễ tích hợp với công cụ web.

 Công cụ quản lý cấu hình (Configuration Management)
- **Ansible**: **agentless** (không cài phần mềm trên thiết bị, kết nối qua SSH/API), mô hình **push**, playbook viết bằng **YAML** → phổ biến nhất cho network automation.
- **Puppet, Chef**: cần **agent** trên thiết bị, mô hình **pull**, phổ biến hơn với server.
- Lợi ích chung: cấu hình **đồng nhất**, tái sử dụng, kiểm soát phiên bản (Git), triển khai hàng trăm thiết bị trong vài phút, giảm lỗi do con người.

#### Datagram Networks vs Virtual Circuits
- **Datagram Network** (mô hình IP hiện tại): mỗi gói tin tự mang địa chỉ đích và **tự định tuyến độc lập**, không cần thiết lập trước, các gói của cùng 1 luồng có thể đi khác đường — linh hoạt, chịu lỗi tốt nhưng khó đảm bảo QoS tuyệt đối.
- **Virtual Circuit**: phải thiết lập 1 đường đi cố định (logic) trước khi truyền dữ liệu, mọi gói theo cùng luồng đi đúng đường đó — giống mô hình Circuit Switching nhưng ở tầng gói tin (ví dụ ATM, MPLS mang tính chất VC). Dễ đảm bảo chất lượng dịch vụ ổn định hơn nhưng kém linh hoạt khi có lỗi đường truyền.

---
### LAYER 2 — DATA LINK

> Tầng truyền frame giữa **2 node kề nhau** trên cùng 1 link/1 mạng cục bộ, dùng địa chỉ **MAC**. PDU: **Frame**. Thiết bị chính: Switch, Bridge, AP, NIC (xem **Phần 3**).

#### Các dịch vụ của tầng Data Link
- **Framing**: đóng gói packet L3 thành frame (thêm header + trailer).
- **Link access (MAC – Media Access Control)**: quy định ai được truyền khi nhiều node dùng chung môi trường.
- **Reliable delivery**: có ở 1 số công nghệ dễ lỗi (Wi-Fi dùng ACK); Ethernet có dây thì không.
- **Flow control**: điều tiết tốc độ giữa 2 node kề nhau (Ethernet pause frame).
- **Error detection & correction**: phát hiện (CRC) và đôi khi sửa lỗi bit.
- **Half-duplex / Full-duplex**: half = 2 bên thay phiên truyền (như bộ đàm); full = truyền và nhận đồng thời (như điện thoại).
- Được hiện thực hoá trong **NIC/card Wi-Fi (phần cứng + firmware)** và driver của OS; ở switch là chip ASIC.
- Chia thành 2 lớp con: **LLC** (giao tiếp với tầng Network, nhận diện giao thức L3) và **MAC** (đánh địa chỉ, truy cập môi trường).

#### Ethernet 

 Tổng quan
- Công nghệ LAN có dây thống trị, chuẩn **IEEE 802.3**; định nghĩa cả **Layer 1** (cáp, tín hiệu, tốc độ) lẫn **Layer 2** (frame, MAC).
- Đặc tính: **connectionless** (không bắt tay) và **unreliable** (frame lỗi CRC bị drop, không báo lại, không gửi lại — việc đó để TCP lo).
- **Cấu trúc liên kết vật lý**: thời kỳ đầu là **bus** (cáp đồng trục chung, mọi node đụng độ nhau, dùng CSMA/CD) → sau dùng hub (vẫn chung 1 collision domain) → nay là **star qua switch** (mỗi node 1 link full-duplex riêng, **không còn đụng độ**).

 Cấu trúc Ethernet Frame (Ethernet II)
- **Preamble (7 byte)** + **SFD (1 byte)**: chuỗi `10101010...` giúp bên nhận đồng bộ xung nhịp; SFD `10101011` báo "frame bắt đầu". (Thuộc L1, không tính vào kích thước frame.)
- **Destination MAC (6 byte)**: đặt **trước** MAC nguồn để switch đọc sớm và quyết định chuyển tiếp nhanh.
- **Source MAC (6 byte)**.
- **EtherType/Length (2 byte)**: giao thức tầng trên — `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP, `0x8100` VLAN tag 802.1Q. (Giá trị ≤ 1500 được hiểu là độ dài – chuẩn 802.3 cũ.)
- **Payload (46–1500 byte)**: packet L3; ngắn hơn 46 byte thì được **padding** thêm cho đủ.
- **FCS (4 byte)**: mã **CRC-32** để phát hiện lỗi.
- Kích thước frame hợp lệ: **64 – 1518 byte** (1522 nếu có tag 802.1Q). Nhỏ hơn 64 = **runt**, lớn hơn giới hạn = **giant** (dấu hiệu lỗi khi xem counter interface).

#### MAC Address 

 Cấu trúc
- 48 bit, viết 12 số hex: `00:1A:2B:3C:4D:5E` (Windows `00-1A-...`, Cisco `001a.2b3c.4d5e`).
- **24 bit đầu = OUI**: mã nhà sản xuất do IEEE cấp (tra được hãng của thiết bị); **24 bit sau**: do hãng tự đánh số, đảm bảo duy nhất.
- Còn gọi là **địa chỉ vật lý / địa chỉ LAN / Burned-In Address (BIA)**; có thể bị thay đổi bằng phần mềm (MAC spoofing, MAC ngẫu nhiên trên điện thoại).

 Các loại MAC đích
- **Unicast**: tới 1 NIC cụ thể (bit thấp nhất của byte đầu = 0).
- **Broadcast**: `FF:FF:FF:FF:FF:FF` — mọi node trong **broadcast domain** (ARP request, DHCP Discover).
- **Multicast**: tới 1 nhóm (bit thấp nhất byte đầu = 1) — IPv4 multicast ánh xạ sang `01:00:5E:xx:xx:xx`, IPv6 sang `33:33:xx:xx:xx:xx`, STP dùng `01:80:C2:00:00:00`.

 So sánh MAC Address vs IP Address
- **Tầng**: MAC ở Layer 2 — IP ở Layer 3.
- **Phạm vi**: MAC chỉ có ý nghĩa **trong 1 mạng cục bộ (1 link)** — IP có ý nghĩa **toàn cầu/liên mạng**.
- **Tính chất**: MAC **phẳng** (không phân cấp, không biết thiết bị ở đâu) — IP **phân cấp** (network + host → định tuyến được).
- **Gán**: MAC gắn với phần cứng, **không đổi khi di chuyển** sang mạng khác — IP **thay đổi theo mạng** đang kết nối.
- **Trong hành trình gói tin**: MAC nguồn/đích **thay đổi ở mỗi chặng** — IP nguồn/đích **giữ nguyên** (trừ NAT).
- **Cầu nối giữa 2 loại địa chỉ**: **ARP** (IPv4) / **NDP** (IPv6).

#### Phát hiện & Sửa lỗi (EDC — Error Detection and Correction)
- **Parity 1 chiều**: thêm 1 bit để tổng số bit 1 là chẵn (even parity) hoặc lẻ → phát hiện được **số lẻ bit lỗi**, lỗi 2 bit thì bỏ sót.
- **Parity 2 chiều (2D)**: xếp dữ liệu thành bảng, tính parity cho từng hàng và từng cột → **phát hiện và sửa được 1 bit lỗi** (giao điểm hàng/cột sai parity).
- **Internet Checksum**: cộng bù 1 các từ 16 bit (dùng ở IP/TCP/UDP) → tính nhanh bằng phần mềm nhưng khả năng phát hiện yếu hơn CRC.
- **CRC (Cyclic Redundancy Check)**:
  1. Hai bên thống nhất **đa thức sinh G** (r+1 bit).
  2. Bên gửi thêm **r bit R** vào sau dữ liệu D sao cho chuỗi (D, R) **chia hết cho G** (phép chia modulo 2 = XOR).
  3. Bên nhận chia chuỗi nhận được cho G: **dư ≠ 0 → có lỗi** → frame bị drop.
- Phát hiện được mọi **lỗi chùm (burst) ≤ r bit** → rất mạnh; tính bằng phần cứng nên nhanh. Ethernet/Wi-Fi dùng **CRC-32** (trường FCS).
- **FEC (Forward Error Correction)**: gửi kèm thông tin dư để bên nhận **tự sửa** lỗi không cần gửi lại — dùng ở Wi-Fi, 4G/5G, cáp quang tốc độ cao.

#### Các loại liên kết (Link types)
- **Point-to-Point**: chỉ 2 node trên 1 link (router–router qua serial/PPP, switch–switch full-duplex) → không cần giao thức đa truy cập phức tạp.
- **Broadcast (shared medium)**: nhiều node dùng chung 1 kênh, frame của 1 node đến được mọi node (Wi-Fi, Ethernet bus/hub cũ, vệ tinh) → cần **giao thức đa truy cập**.

#### Giao thức đa truy cập (Multiple Access Protocols)
> Bài toán: nhiều node dùng chung 1 kênh; 2 node truyền cùng lúc → **đụng độ (collision)**, cả 2 frame hỏng.

 Nhóm 1 — Phân hoạch kênh (Channel Partitioning)
- **TDMA**: chia thời gian thành khung, mỗi node có **1 khe thời gian cố định** → không đụng độ, công bằng; nhưng node rảnh vẫn giữ khe (lãng phí), mỗi node chỉ đạt tối đa R/N.
- **FDMA**: chia **dải tần** cho từng node → ưu/nhược điểm tương tự TDMA.
- **CDMA**: mọi node truyền **cùng lúc, cùng tần số** nhưng mỗi node nhân tín hiệu với 1 **mã (code) riêng trực giao**; bên nhận dùng đúng mã đó để tách tín hiệu mong muốn (dùng trong di động 3G).
- (FDM/TDM ở Phần 1 là kỹ thuật ghép kênh trong circuit switching; FDMA/TDMA là áp dụng cùng ý tưởng cho nhiều node truy cập chung 1 kênh.)

 Nhóm 2 — Truy cập ngẫu nhiên (Random Access)
- **Pure ALOHA**: có dữ liệu là **truyền ngay**; đụng độ thì chờ ngẫu nhiên rồi gửi lại → hiệu suất tối đa ~**18%**.
- **Slotted ALOHA**: chia thời gian thành khe, **chỉ được bắt đầu truyền ở đầu khe** → giảm vùng đụng độ, hiệu suất tối đa ~**37%**.
- **CSMA (Carrier Sense)**: **"nghe trước khi nói"** — kênh rảnh mới truyền; vẫn đụng độ do **trễ lan truyền** (node B chưa kịp "nghe" thấy tín hiệu A đã phát).
- **CSMA/CD (Collision Detection)** — Ethernet half-duplex:
  1. NIC có frame cần gửi → **cảm nhận kênh**; kênh bận thì chờ tới khi rảnh.
  2. Kênh rảnh → bắt đầu truyền, **vừa truyền vừa lắng nghe**.
  3. Truyền hết frame không có đụng độ → thành công.
  4. Phát hiện đụng độ → **dừng ngay**, phát **jam signal** (48 bit) để mọi node cùng biết.
  5. **Binary exponential backoff**: sau lần đụng độ thứ m, chọn ngẫu nhiên K trong {0, 1, ..., 2^m − 1} (m tối đa 10), chờ **K × 512 bit-time** rồi quay lại bước 1; thử tối đa 16 lần.
- Chính cơ chế này đặt ra **kích thước frame tối thiểu 64 byte** (để node kịp phát hiện đụng độ khi còn đang truyền). **Full-duplex** không có đụng độ → **tắt CSMA/CD**.
- **CSMA/CA (Collision Avoidance)** — Wi-Fi 802.11:
- Vì sao không dùng CD: NIC không dây **không thể vừa phát vừa nghe** hiệu quả (tín hiệu phát lấn át tín hiệu thu) và có **hidden terminal** (A và C cùng thấy AP nhưng không thấy nhau).
  1. Kênh rảnh trong khoảng **DIFS** → truyền frame.
  2. Kênh bận → chọn **backoff ngẫu nhiên**, đếm lùi khi kênh rảnh, **tạm dừng đếm** khi kênh bận.
  3. Bộ đếm về 0 → truyền **toàn bộ frame** (không dừng giữa chừng).
  4. Bên nhận nhận đúng → sau **SIFS** gửi **ACK**.
  5. Không nhận ACK → **tăng khoảng backoff**, thử lại.
- Tuỳ chọn **RTS/CTS**: gửi Request-To-Send ngắn → AP broadcast Clear-To-Send "đặt chỗ" kênh → giải quyết hidden terminal cho frame lớn.

 Nhóm 3 — Luân phiên (Taking Turns)
- **Polling**: 1 node chủ (master) lần lượt **mời** từng node truyền → không đụng độ; nhưng tốn thời gian hỏi, master chết thì cả mạng dừng (dùng trong Bluetooth).
- **Token Passing**: 1 **token** chuyền vòng, **ai giữ token mới được truyền** → không đụng độ; nhưng token mất/node giữ token bị lỗi thì phải có cơ chế phục hồi (Token Ring, FDDI).

#### ARP (Address Resolution Protocol) 

 ARP là gì
- Giao thức **tìm MAC address tương ứng với 1 IPv4 đã biết** trong cùng mạng LAN — cần thiết vì để gửi frame phải có MAC đích, trong khi ứng dụng chỉ biết IP.
- Chạy trực tiếp trên Ethernet (**EtherType 0x0806**), chỉ hoạt động **trong 1 broadcast domain**.
- Kết quả được lưu trong **ARP cache/ARP table** có thời hạn (Windows vài phút; Cisco mặc định 4 giờ).

 Các trường trong ARP message
- **Opcode**: `1` = Request, `2` = Reply.
- **Sender MAC, Sender IP**: của bên gửi message.
- **Target MAC, Target IP**: trong Request, Target MAC để `00:00:00:00:00:00` (chưa biết).

 Workflow ARP — đích cùng subnet
1. PC A (`192.168.1.10`) cần gửi tới `192.168.1.20` → kiểm tra **ARP cache**; có rồi thì dùng luôn.
2. Chưa có → gửi **ARP Request broadcast** (dst MAC `FF:FF:FF:FF:FF:FF`): "Ai có IP 192.168.1.20? Báo cho 192.168.1.10 (MAC A)".
3. Switch flood frame tới mọi port trong VLAN; mọi host nhận được, host không phải chủ IP thì bỏ qua.
4. PC B (chủ IP) **ghi luôn MAC của A vào cache** của mình, rồi trả **ARP Reply unicast** trực tiếp về MAC A: "192.168.1.20 có MAC B".
5. PC A lưu `192.168.1.20 → MAC B` vào cache và gửi frame dữ liệu.

 Workflow ARP — đích khác subnet  (hay bị hiểu sai)
1. PC A cần gửi tới `8.8.8.8` → phép AND cho thấy **khác subnet**.
2. PC A **không ARP cho 8.8.8.8** (vô ích, ARP broadcast không qua được router) mà **ARP cho IP default gateway** `192.168.1.1`.
3. Frame gửi đi có **dst MAC = MAC của gateway**, nhưng **dst IP = 8.8.8.8**.
4. Router nhận, định tuyến, rồi tự ARP (hoặc dùng cache) cho next-hop ở chặng tiếp theo.

 Các biến thể ARP
- **Gratuitous ARP**: host tự gửi ARP về **chính IP của mình** (không ai hỏi) để: kiểm tra trùng IP, thông báo MAC mới cho cả mạng cập nhật cache (sau khi đổi NIC, **FHRP failover**, cluster chuyển IP).
- **Proxy ARP**: router trả lời ARP **thay cho host ở mạng khác** (bằng MAC của chính nó) → cứu host cấu hình sai mask/không có gateway, nhưng nên tắt vì tiềm ẩn rủi ro.
- **Reverse ARP (RARP)**: hỏi IP từ MAC — lỗi thời, đã được BOOTP/DHCP thay thế.

 Bảo mật ARP
- ARP **không có xác thực**: ai cũng có thể gửi Reply giả → **ARP spoofing/poisoning**: kẻ tấn công tự nhận là gateway → mọi traffic đi qua máy nó (**Man-in-the-Middle**).
- Phòng chống: **Dynamic ARP Inspection (DAI)** trên switch (xem Bảo mật Layer 2), ARP tĩnh cho thiết bị quan trọng.
- Lệnh xem: `arp-a` (Windows/Linux), `show ip arp` (Cisco), `ip neigh` (Linux).

#### VLAN (Virtual LAN) & 802.1Q 

 VLAN là gì
- Kỹ thuật chia **1 switch (hoặc nhiều switch) vật lý** thành **nhiều mạng LAN logic độc lập**, mỗi VLAN là **1 broadcast domain riêng** — thường mỗi VLAN tương ứng **1 subnet IP**.
- Không có VLAN: toàn bộ switch là 1 broadcast domain → broadcast (ARP, DHCP) lan tới mọi máy.
- **Lợi ích**:
- **Giảm kích thước broadcast domain** → giảm traffic thừa, tăng hiệu năng.
- **Bảo mật & phân vùng**: kế toán, nhân sự, khách, camera tách riêng; muốn đi qua nhau phải qua thiết bị L3 → áp được ACL/firewall.
- **Linh hoạt**: nhóm người dùng theo chức năng, không phụ thuộc vị trí vật lý.
- **Dễ áp QoS** (tách riêng Voice VLAN).

 Dải VLAN ID
- `1`: **VLAN mặc định** — mọi port ban đầu thuộc VLAN 1, không xoá được.
- `2 – 1001`: normal range. `1002 – 1005`: dành cho công nghệ cũ (FDDI, Token Ring), không dùng/không xoá được.
- `1006 – 4094`: extended range. `0` và `4095`: dành riêng. → Tối đa **4094 VLAN** dùng được (do VLAN ID chỉ có 12 bit).

 Các loại VLAN theo mục đích
- **Data VLAN**: chở dữ liệu người dùng.
- **Voice VLAN**: dành riêng cho IP phone → dễ ưu tiên QoS. Switch dùng CDP/LLDP báo cho điện thoại biết Voice VLAN; điện thoại **gắn tag** cho traffic thoại, còn PC cắm sau điện thoại gửi **untagged** vào Data VLAN — 1 port access mang được cả 2.
- **Management VLAN**: VLAN chứa IP quản trị switch (SVI) — nên tách khỏi VLAN người dùng và khác VLAN 1.
- **Native VLAN**: VLAN mà frame đi **không gắn tag** trên đường trunk (mặc định VLAN 1).
- **Blackhole/Unused VLAN**: VLAN "chết" gán cho các port không dùng (kết hợp shutdown) để tăng bảo mật.

 802.1Q Tag — cấu trúc
- Chèn **4 byte** vào Ethernet frame, **giữa Source MAC và EtherType**; switch phải **tính lại FCS**:
- **TPID (16 bit)** = `0x8100` → báo "đây là frame có tag".
- **PCP (3 bit)**: mức ưu tiên **CoS 0–7** (QoS Layer 2).
- **DEI (1 bit)**: đánh dấu frame có thể drop khi nghẽn.
- **VID (12 bit)**: **VLAN ID**.
- **ISL**: giao thức trunk độc quyền cũ của Cisco (đóng gói lại toàn bộ frame) — đã lỗi thời, nay dùng 802.1Q.

 Workflow frame đi qua trunk giữa 2 switch
1. PC1 (VLAN 10, cắm **access port** trên SW1) gửi frame **không tag** như bình thường.
2. SW1 biết port đó thuộc VLAN 10 → học MAC vào bảng **của VLAN 10**, tra MAC đích → cần đi qua **trunk port** sang SW2.
3. SW1 **chèn tag 802.1Q với VID = 10** rồi gửi ra trunk (nếu là native VLAN thì gửi không tag).
4. SW2 đọc tag → biết frame thuộc VLAN 10 → chỉ chuyển tới các port **thuộc VLAN 10**.
5. Trước khi đẩy ra **access port** của PC2, SW2 **gỡ tag** → PC2 nhận frame Ethernet bình thường (end device không cần biết VLAN).
- Chi tiết về Access Port / Trunk Port (native VLAN, allowed VLAN, DTP): xem **Phần 3 — Port**.

 Native VLAN
- Frame thuộc native VLAN đi **không tag** trên trunk; frame không tag nhận được trên trunk được coi là thuộc native VLAN.
- **Hai đầu trunk phải cùng native VLAN**, nếu lệch → traffic của 2 VLAN khác nhau bị "lẫn" vào nhau, CDP báo lỗi *native VLAN mismatch*.
- Best practice: đổi native VLAN sang **VLAN không dùng** (vd 999) để chống tấn công **VLAN hopping (double tagging)**.

 VTP (VLAN Trunking Protocol)
- Giao thức Cisco để **đồng bộ danh sách VLAN** giữa các switch; chế độ **Server** (tạo/xoá VLAN), **Client** (nhận theo), **Transparent** (không tham gia, chỉ chuyển tiếp).
- Rủi ro: switch cắm vào có **revision number cao hơn** có thể **ghi đè xoá sạch VLAN** cả mạng → thực tế nhiều nơi dùng mode transparent/off.

 Inter-VLAN Routing — 3 cách
- VLAN khác nhau = subnet khác nhau → muốn nói chuyện **bắt buộc phải qua Layer 3**.
- **Cách 1 – Router với mỗi VLAN 1 cổng vật lý**: đơn giản nhưng tốn cổng, không mở rộng được.
- **Cách 2 – Router-on-a-Stick (ROAS)**: 1 link **trunk** từ switch lên router, router chia **subinterface** cho mỗi VLAN (`encapsulation dot1Q <vlan>`), mỗi subinterface là gateway của 1 VLAN.
- Workflow: PC VLAN 10 gửi tới gateway (subint .10) → frame lên trunk có tag 10 → router định tuyến sang subint .20 → gửi lại xuống **cùng link trunk** với tag 20 → switch chuyển tới PC VLAN 20.
- Nhược điểm: mọi traffic liên VLAN "đi lên rồi đi xuống" 1 link → dễ **nghẽn cổ chai**.
- **Cách 3 – Layer 3 Switch dùng SVI** (best practice): bật `ip routing`, tạo **interface vlan X** với IP làm gateway cho từng VLAN → định tuyến bằng phần cứng, tốc độ cao.

 Cấu hình & kiểm tra tham khảo
```
vlan 10
 name SALES
vlan 20
 name HR
!
interface g0/1                         ! access port
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50
!
interface g0/24                        ! trunk port
 switchport trunk encapsulation dot1q  ! chỉ cần trên switch hỗ trợ cả ISL
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,50,999
!
! Router-on-a-stick
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
! L3 switch
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
```
- `show vlan brief` (VLAN và port access), `show interfaces trunk` (port trunk, native VLAN, allowed VLAN), `show interfaces g0/1 switchport`.

#### STP (Spanning Tree Protocol) 

 Vấn đề: vòng lặp Layer 2
- Thiết kế thực tế luôn có **link dự phòng** giữa các switch; nhưng nếu nhiều đường cùng hoạt động ở L2 sẽ tạo **loop**, gây ra:
- **Broadcast storm**: broadcast được nhân bản và chạy vòng vô hạn — **Ethernet không có TTL** như IP → CPU/băng thông 100%, mạng sập trong vài giây.
- **MAC table instability**: cùng 1 MAC nguồn xuất hiện liên tục ở nhiều port → bảng MAC "nhảy" loạn (MAC flapping).
- **Duplicate frames**: host nhận nhiều bản sao cùng 1 frame.
- **STP (IEEE 802.1D)** giải quyết bằng cách **block** các port dư thừa để topology logic thành **1 cây không có vòng**; link chính hỏng thì tự mở port dự phòng.

 BPDU & Bridge ID
- Switch trao đổi **BPDU (Bridge Protocol Data Unit)** qua multicast `01:80:C2:00:00:00`; **Configuration BPDU** chứa: Root Bridge ID, Root Path Cost, Sender Bridge ID, Sender Port ID, các timer. **TCN BPDU** báo thay đổi topology.
- **Bridge ID (BID) = Priority + MAC**:
- Priority 16 bit = **4 bit priority** (bội số của **4096**, mặc định **32768**) + **12 bit Extended System ID** (= VLAN ID, dùng cho PVST+).
- Vì vậy trên VLAN 1, priority hiển thị là **32769** (32768 + 1).
- **BID càng nhỏ càng được ưu tiên**.

 Port cost (chuẩn short 802.1D) — cần thuộc
- 10 Mbps = **100** · 100 Mbps = **19** · 1 Gbps = **4** · 10 Gbps = **2**.
- **Root Path Cost** = tổng cost của các port **nhận** BPDU trên đường về Root Bridge.

 Workflow STP xây dựng cây 
1. **Bầu Root Bridge**: ban đầu mỗi switch tự nhận là root và gửi BPDU; switch có **BID nhỏ nhất** (priority thấp nhất → nếu bằng thì MAC nhỏ nhất) thắng. **Mọi port của Root Bridge là Designated Port** (forwarding).
2. **Mỗi switch non-root chọn đúng 1 Root Port** — port có đường tốt nhất về Root, xét lần lượt:
   1. **Root Path Cost thấp nhất**.
   2. **Sender BID** (BID của switch hàng xóm) thấp nhất.
   3. **Sender Port ID** (priority port mặc định 128 + số port) thấp nhất.
3. **Mỗi segment (link) chọn đúng 1 Designated Port** — port của switch có **Root Path Cost thấp nhất** trên link đó (hoà thì BID thấp nhất, rồi Port ID thấp nhất).
4. **Các port còn lại** → **Non-designated (Blocking)**: không gửi/nhận dữ liệu, chỉ nghe BPDU.
- Mẹo: muốn switch nào làm Root thì **hạ priority** của nó (`spanning-tree vlan 10 root primary` hoặc `priority 4096`), đừng để bầu ngẫu nhiên theo MAC (switch cũ nhất có MAC nhỏ thường thắng — không tốt).

 Các trạng thái port STP (802.1D)
- **Blocking**: chỉ nhận BPDU, không gửi dữ liệu, không học MAC (port non-designated ở trạng thái này lâu dài).
- **Listening (15s)**: gửi/nhận BPDU để xác định vai trò, chưa học MAC, chưa forward.
- **Learning (15s)**: bắt đầu **học MAC** vào bảng, vẫn chưa forward dữ liệu.
- **Forwarding**: hoạt động bình thường.
- **Disabled**: port bị shutdown.
- Thời gian hội tụ khi link gián tiếp hỏng: Max Age 20s + Listening 15s + Learning 15s = **~50 giây** → quá chậm với mạng hiện đại.

 Timers (do Root Bridge quyết định)
- **Hello Time = 2s**: chu kỳ Root gửi BPDU.
- **Max Age = 20s**: không nhận BPDU mới trong 20s → coi thông tin cũ hết hạn, tính lại topology.
- **Forward Delay = 15s**: thời gian ở mỗi trạng thái Listening và Learning.

 Topology Change
1. Switch phát hiện port lên/xuống → gửi **TCN BPDU** qua Root Port hướng về Root.
2. Switch phía trên xác nhận (TCA) và chuyển tiếp dần tới Root.
3. Root phát BPDU có **cờ TC** cho toàn mạng.
4. Mọi switch **rút ngắn MAC aging** từ 300s xuống **15s** → xoá nhanh MAC cũ đã sai vị trí.

 Tính năng tối ưu & bảo vệ STP
- **PortFast**: port nối **end device** (PC, server, máy in) chuyển **thẳng sang Forwarding** không qua Listening/Learning, không phát TCN → PC nhận DHCP ngay. **Không bật trên port nối switch**.
- **BPDU Guard**: port PortFast mà **nhận được BPDU** (có ai cắm switch lạ vào) → đưa port vào **err-disabled** ngay → chống loop do người dùng.
- **Root Guard**: không cho port trở thành Root Port → chặn switch lạ có priority thấp chiếm quyền Root.
- **Loop Guard**: port đang block mà mất BPDU (link 1 chiều) thì không tự chuyển sang forwarding.
- **BPDU Filter**: không gửi/nhận BPDU trên port (dùng cẩn thận, dễ gây loop).

 Các phiên bản STP
- **802.1D (STP)**: 1 cây cho mọi VLAN (CST). **PVST+** (Cisco): **mỗi VLAN 1 cây STP riêng** → có thể chọn Root khác nhau cho từng nhóm VLAN để **cân bằng tải** trên các uplink.
- **802.1w (RSTP)**: hội tụ nhanh. **Rapid PVST+** (Cisco): RSTP chạy per-VLAN — chế độ CCNA yêu cầu cấu hình.
- **802.1s (MSTP)**: gom nhiều VLAN vào 1 instance.

 RSTP (802.1w — Rapid STP)
- **Port states rút còn 3**: **Discarding** (gộp Disabled + Blocking + Listening), **Learning**, **Forwarding**.
- **Port roles**:
- **Root Port**, **Designated Port**: như STP.
- **Alternate Port**: đường **dự phòng cho Root Port** (nhận BPDU tốt hơn từ switch khác) → Root Port hỏng thì chuyển sang forwarding **gần như tức thì**.
- **Backup Port**: dự phòng cho Designated Port trên **cùng segment** (hiếm gặp, chỉ khi dùng hub).
- **Link types**: **Point-to-point** (full-duplex, giữa 2 switch → hội tụ nhanh), **Shared** (half-duplex/hub → hành xử như STP cũ), **Edge** (tương đương PortFast).
- **Vì sao nhanh**:
- **Proposal/Agreement**: 2 switch thương lượng trực tiếp trên link point-to-point để chuyển port sang forwarding ngay, không chờ timer.
- **Mọi switch đều tự sinh BPDU** mỗi 2s (không chỉ chuyển tiếp từ Root) → mất **3 Hello (6s)** là phát hiện lỗi thay vì chờ Max Age 20s.
- Topology change được lan truyền trực tiếp và xoá MAC ngay.
- Tương thích ngược với 802.1D (port nhận BPDU kiểu cũ sẽ chạy chế độ STP cũ).

 MSTP (802.1s — Multiple STP)
- Gom **nhiều VLAN vào 1 instance** (vd VLAN 1–500 → instance 1, VLAN 501–1000 → instance 2) → chỉ chạy vài cây thay vì hàng trăm cây như PVST+ → tiết kiệm CPU, vẫn cân bằng tải được giữa các instance.
- Các switch cùng **MST region** phải khớp: **tên region, revision number, bảng ánh xạ VLAN → instance**; instance 0 (IST) tương tác với STP bên ngoài region.
- Chuẩn mở → dùng khi mạng có switch nhiều hãng.

 Cấu hình & kiểm tra tham khảo
```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20 root primary        ! hoặc: spanning-tree vlan 10 priority 4096
!
interface range g0/1- 20                     ! port nối PC
 spanning-tree portfast
 spanning-tree bpduguard enable
```
- `show spanning-tree vlan 10` (Root ID, Bridge ID, vai trò/trạng thái từng port), `show spanning-tree summary`.

#### EtherChannel & LACP 

 EtherChannel là gì
- Gộp **nhiều link vật lý song song** (2–8 link) giữa 2 thiết bị thành **1 link logic (Port-channel)**.
- **Lợi ích**:
- **Tăng băng thông** (4 × 1 Gbps ≈ 4 Gbps tổng).
- **Dự phòng**: 1 link đứt → traffic chuyển sang link còn lại trong tích tắc, không cần STP tính lại.
- **STP coi cả bó là 1 port** → không block bớt link song song (nếu để riêng lẻ, STP sẽ block hết chỉ chừa 1).

 Các giao thức thương lượng & chế độ
- **LACP (IEEE 802.3ad / 802.1AX – chuẩn mở)**: chế độ **active** (chủ động thương lượng) / **passive** (chờ bên kia).
- active + active → lên; active + passive → lên; **passive + passive → không lên**.
- **PAgP (Cisco)**: chế độ **desirable** (chủ động) / **auto** (bị động).
- desirable + desirable/auto → lên; **auto + auto → không lên**.
- **Static (mode on)**: bật cứng, không thương lượng → **2 đầu phải cùng on**; rủi ro loop nếu cấu hình lệch.
- LACP hỗ trợ tối đa **16 link: 8 active + 8 standby**.

 Điều kiện các port tham gia (phải giống nhau)
- Cùng **speed** và **duplex**.
- Cùng chế độ **access** (cùng access VLAN) hoặc **trunk** (cùng native VLAN, cùng allowed VLAN list).
- Cùng loại Layer 2 hoặc Layer 3 (L3 EtherChannel: port-channel có `no switchport` và gán IP).
- Sai 1 điều kiện → port bị **suspended** (flag `s`) hoặc không bundle.

 Load balancing
- Phân tải **theo luồng (per-flow)** bằng hàm **hash** trên các trường: MAC nguồn/đích, IP nguồn/đích, port L4 (`port-channel load-balance src-dst-ip`).
- Cùng 1 luồng luôn đi cùng 1 link (tránh sai thứ tự gói) → **1 luồng đơn lẻ không vượt quá tốc độ 1 link vật lý**; chọn tiêu chí hash sao cho traffic chia đều.

 Cấu hình & kiểm tra tham khảo
```
interface range g0/1- 2
 channel-group 1 mode active          ! LACP
interface port-channel 1
 switchport mode trunk
```
- `show etherchannel summary`: flag **`SU`** (Layer 2, in use) cho port-channel và **`P`** (bundled) cho từng port là hoạt động đúng.

#### CDP / LLDP
- **Mục đích**: thiết bị **tự giới thiệu với hàng xóm kề trực tiếp** (Layer 2) → vẽ sơ đồ mạng, kiểm tra tài liệu, xác định đúng port đang nối với nhau khi troubleshoot.
- **Thông tin trao đổi**: hostname, IP quản trị, model/platform, phiên bản OS, port local/remote, capabilities (router/switch/phone), native VLAN, duplex.
- **CDP (Cisco Discovery Protocol)**: độc quyền Cisco, **bật mặc định**, gửi mỗi **60s**, holdtime **180s**; multicast `01:00:0C:CC:CC:CC`.
- **LLDP (IEEE 802.1AB)**: chuẩn mở, dùng khi có thiết bị nhiều hãng; gửi mỗi **30s**, holdtime **120s**; trên Cisco **tắt mặc định** (`lldp run`). **LLDP-MED** mở rộng cho IP phone (báo Voice VLAN, PoE).
- Bảo mật: thông tin bị lộ cho kẻ tấn công → **tắt trên port hướng ra ngoài/người dùng không tin cậy** (`no cdp enable`, `no lldp transmit`).
- Lệnh: `show cdp neighbors [detail]`, `show lldp neighbors [detail]`.

#### PPP (Point-to-Point Protocol)
- Giao thức L2 cho link **điểm-điểm** (serial WAN, dial-up, DSL) — ưu điểm so với HDLC: chuẩn mở, có **xác thực**, hỗ trợ nhiều giao thức L3.
- **LCP (Link Control Protocol)**: thiết lập, cấu hình, kiểm tra chất lượng link (MRU, xác thực, nén, multilink – gộp nhiều link).
- **NCP (Network Control Protocol)**: cấu hình giao thức L3 chạy trên link — **IPCP** (IPv4, cấp IP cho client), IPv6CP.
- **Xác thực**: **PAP** (2 bước, gửi mật khẩu **plaintext**, kém an toàn) và **CHAP** (3 bước **challenge–response**, chỉ gửi **hash MD5**, xác thực lại định kỳ → an toàn hơn).
- **Các pha**: Link dead → **Establish (LCP)** → **Authenticate (PAP/CHAP)** → **Network (NCP)** → Open (truyền dữ liệu) → Terminate.
- **PPPoE**: đóng gói PPP trên Ethernet để ISP **xác thực từng thuê bao** — các nhà mạng tại Việt Nam dùng phổ biến cho FTTH (modem/router cấu hình username/password PPPoE); MTU giảm còn **1492** do thêm 8 byte header.

#### Wi-Fi / IEEE 802.11 

 Kiến trúc & thuật ngữ
- **STA (Station)**: thiết bị client không dây. **AP (Access Point)**: điểm kết nối, bắc cầu giữa Wi-Fi và mạng có dây (xem Phần 3).
- **SSID**: tên mạng Wi-Fi hiển thị cho người dùng. **BSSID**: MAC của radio AP — định danh 1 BSS.
- **BSS (Basic Service Set)**: 1 AP + các client của nó; vùng phủ sóng gọi là **BSA/cell**.
- **ESS (Extended Service Set)**: **nhiều AP cùng SSID** nối qua mạng có dây (**DS – Distribution System**) → client **roaming** giữa các AP mà không mất kết nối.
- **IBSS (Ad-hoc)**: các thiết bị kết nối trực tiếp với nhau, không cần AP.
- Các chế độ khác: repeater, workgroup bridge, outdoor bridge (nối 2 toà nhà), mesh.

 Băng tần & kênh
- **2.4 GHz**: phủ xa, xuyên tường tốt nhưng **dễ nhiễu** (lò vi sóng, Bluetooth), chỉ có **3 kênh không chồng lấn: 1, 6, 11** → AP cạnh nhau phải dùng kênh khác nhau trong 3 kênh này.
- **5 GHz**: nhiều kênh không chồng lấn hơn, tốc độ cao, ít nhiễu nhưng **phủ ngắn hơn**.
- **6 GHz** (Wi-Fi 6E/7): thêm rất nhiều kênh rộng, ít thiết bị cũ chen chúc.

 Các chuẩn 802.11 chính
- **802.11b** (2.4 GHz, 11 Mbps) · **802.11a** (5 GHz, 54 Mbps) · **802.11g** (2.4 GHz, 54 Mbps).
- **802.11n – Wi-Fi 4** (2.4/5 GHz, MIMO, ~600 Mbps) · **802.11ac – Wi-Fi 5** (5 GHz, MU-MIMO, Gbps).
- **802.11ax – Wi-Fi 6/6E** (2.4/5/6 GHz, **OFDMA**, hiệu quả khi đông thiết bị) · **802.11be – Wi-Fi 7** (kênh 320 MHz, Multi-Link Operation).

 Workflow client kết nối Wi-Fi
1. **Scanning**: **passive** (nghe **Beacon** AP phát định kỳ ~100 ms) hoặc **active** (client gửi **Probe Request**, AP trả Probe Response).
2. **Authentication 802.11**: bước "chào hỏi" (Open System) — chưa phải xác thực bảo mật thật sự.
3. **Association**: client gửi Association Request, AP trả Response kèm **AID** → client chính thức gia nhập BSS.
4. **Xác thực bảo mật**: **4-way handshake** (WPA2/WPA3-Personal) hoặc **802.1X/EAP + RADIUS** (Enterprise) → tạo khoá mã hoá.
5. **Nhận IP qua DHCP** và bắt đầu truyền dữ liệu (MAC access dùng **CSMA/CA** + ACK).

 Frame 802.11
- Có tới **4 trường địa chỉ MAC** (receiver, transmitter, địa chỉ gốc/đích trên mạng có dây...) vì frame phải đi qua AP làm trung gian — AP chuyển đổi qua lại giữa frame 802.11 và frame Ethernet 802.3.

 Bảo mật Wi-Fi
- **WEP**: dùng RC4, **đã bị phá hoàn toàn** — không dùng.
- **WPA**: tạm thời thay WEP (TKIP) — lỗi thời.
- **WPA2**: mã hoá **AES-CCMP** — phổ biến.
- **WPA3**: **SAE** thay PSK (chống dò mật khẩu offline), GCMP, bắt buộc PMF — khuyến nghị dùng.
- **Personal (PSK)**: mọi người dùng chung 1 mật khẩu — gia đình, văn phòng nhỏ.
- **Enterprise (802.1X)**: mỗi người đăng nhập bằng tài khoản riêng, xác thực qua **RADIUS server** (EAP) — doanh nghiệp.

#### Bảo mật Layer 2 
> Nhiều tấn công nội bộ khai thác Layer 2 vì các giao thức L2 vốn "tin tưởng" lẫn nhau.

 Port Security
- Giới hạn **số lượng MAC** được phép học trên 1 access port và/hoặc chỉ định **MAC cụ thể** được phép.
- **Sticky MAC**: tự học MAC đang cắm và ghi vào cấu hình.
- **Hành động khi vi phạm (violation mode)**:
- **Shutdown** (mặc định): đưa port vào **err-disabled**, tăng counter, gửi log.
- **Restrict**: drop frame vi phạm + tăng counter + gửi log/SNMP trap.
- **Protect**: chỉ drop frame vi phạm, không log.
- Chống **MAC flooding** (bơm hàng nghìn MAC giả làm tràn bảng MAC → switch flood mọi frame như hub → kẻ tấn công nghe lén được).
```
interface g0/5
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

 DHCP Snooping
- Chia port thành **trusted** (port nối lên DHCP server hợp lệ, uplink) và **untrusted** (mặc định, port người dùng).
- **Drop các message chỉ server mới gửi (Offer, ACK, NAK)** nếu đến từ port untrusted → chặn **rogue DHCP server**; giới hạn tốc độ Discover → chống **DHCP starvation**.
- Xây dựng **DHCP Snooping Binding Table** (MAC – IP – VLAN – port) → nền tảng cho DAI và IP Source Guard.

 Dynamic ARP Inspection (DAI)
- Kiểm tra mọi ARP trên port untrusted, đối chiếu cặp **IP–MAC** với **binding table** của DHCP snooping → ARP giả mạo bị drop → chống **ARP spoofing/MITM**.

 Phòng chống VLAN hopping
- **Switch spoofing** (kẻ tấn công giả làm switch để thương lượng trunk qua DTP) → tắt DTP: `switchport mode access` + `switchport nonegotiate` trên port người dùng.
- **Double tagging** → đổi native VLAN sang VLAN không dùng, không gán port người dùng vào native VLAN.
- Các port không dùng: **shutdown** + gán vào VLAN "chết".

---
### LAYER 1 — PHYSICAL

> Tầng truyền **từng bit thô** dưới dạng tín hiệu vật lý qua môi trường truyền dẫn; không hiểu địa chỉ hay nội dung, chỉ lo "bit 0/1 đi từ A sang B". PDU: **Bit**. Thiết bị hoạt động ở L1 (Hub, Repeater, Modem, cáp, transceiver): xem **Phần 3**.

#### Các chức năng của tầng Physical
- **Biểu diễn bit thành tín hiệu**: điện áp (cáp đồng), xung ánh sáng (cáp quang), sóng điện từ (không dây).
- **Mã hoá đường truyền (line coding)**: quy tắc chuyển bit thành tín hiệu và giúp bên nhận đồng bộ xung nhịp — NRZ, **Manchester** (Ethernet 10 Mbps), 4B/5B, PAM-5 (1000BASE-T), PAM-4 (tốc độ cao).
- **Tốc độ dữ liệu (data rate)**: số bit truyền mỗi giây.
- **Đồng bộ bit** giữa bên gửi và bên nhận (preamble của Ethernet phục vụ việc này).
- **Chế độ truyền**: **Simplex** (1 chiều – phát thanh), **Half-duplex** (2 chiều luân phiên – bộ đàm), **Full-duplex** (2 chiều đồng thời – điện thoại).
- **Đặc tả cơ – điện**: loại cáp, đầu nối, sơ đồ chân (pinout), công suất tín hiệu, khoảng cách tối đa.
- **Topology vật lý**: cách đi dây thực tế (star, bus, ring...).

#### Communication Link (liên kết truyền thông)
- Các **end device** được kết nối với nhau thông qua mạng lưới các **communication link** (cáp đồng, cáp quang, sóng vô tuyến) và các **packet switch** (router, switch).
- Mỗi link có **tốc độ truyền (bandwidth)** khác nhau; dữ liệu đi qua nhiều link khác nhau trên đường tới đích — link chậm nhất (bottleneck link) quyết định throughput đầu-cuối.

#### Môi trường truyền dẫn (Transmission Media)

 Guided Media (có dây — tín hiệu đi trong 1 đường dẫn vật lý cố định)

Cáp xoắn đôi (Twisted Pair – UTP/STP)
- Cấu trúc: 2 dây đồng xoắn vào nhau (giảm nhiễu điện từ giữa các cặp dây).
- Ưu điểm: rẻ, dễ lắp đặt, phổ biến nhất trong LAN văn phòng.
- Nhược điểm: dễ bị nhiễu (đặc biệt UTP- không có lớp chống nhiễu), khoảng cách truyền ngắn (~100m).
- Tốc độ: từ 100 Mbps đến 10 Gbps tuỳ chuẩn cáp (Cat5e, Cat6, Cat6a...).
- Ứng dụng: LAN, Ethernet.
- **UTP vs STP**: UTP không có lớp bọc chống nhiễu (rẻ, phổ biến); STP/FTP có lớp bọc kim loại, dùng ở môi trường nhiều nhiễu điện (nhà xưởng).
- **Các loại cáp thường gặp**: Cat5e (1 Gbps/100m), Cat6 (1 Gbps/100m, 10 Gbps tới ~55m), Cat6a (10 Gbps/100m), Cat8 (25–40 Gbps, ~30m – dùng trong data center).

Cáp đồng trục (Coaxial Cable)
- Cấu trúc: lõi đồng → lớp cách điện → lớp lưới kim loại chống nhiễu → vỏ bọc ngoài.
- Ưu điểm: chống nhiễu tốt hơn cáp xoắn đôi. Nhược điểm: cồng kềnh, ít dùng trong LAN hiện nay.
- Ứng dụng: truyền hình cáp, camera CCTV.

Cáp quang (Fiber Optic)
- Cấu trúc: lõi thuỷ tinh/nhựa truyền tín hiệu bằng ánh sáng thay vì điện.
- Ưu điểm: tốc độ **rất cao** (lên tới Tbps), **không bị nhiễu điện từ**, truyền xa hàng chục–hàng trăm km mà không cần lặp tín hiệu.
- Nhược điểm: chi phí cao, khó thi công/hàn nối hơn cáp đồng.
- Ứng dụng: đường trục (backbone), kết nối liên tỉnh/quốc tế, trung tâm dữ liệu.
- **Single-mode Fiber (SMF)**: lõi rất nhỏ (~9 µm), ánh sáng đi theo 1 đường gần như thẳng, nguồn sáng **laser** → truyền **rất xa (10–100+ km)**; transceiver đắt hơn. Vỏ cáp thường màu **vàng**.
- **Multimode Fiber (MMF)**: lõi lớn hơn (50/62,5 µm), ánh sáng phản xạ theo nhiều đường → bị tán sắc nên chỉ đi **ngắn (vài trăm mét)**, dùng nguồn LED/VCSEL rẻ hơn → dùng trong toà nhà, data center. Vỏ cáp thường màu **cam/xanh ngọc (aqua)**.
- Cáp quang thường đi theo **cặp sợi** (1 sợi phát – 1 sợi thu); có loại **BiDi** dùng 2 bước sóng trên 1 sợi.

 Unguided Media (không dây — tín hiệu lan truyền tự do trong không gian)

Sóng vô tuyến (Radio Wave – Wireless)
- Truyền qua không khí, không cần dây, linh hoạt — nền tảng của Wi-Fi, 4G/5G.
- Nhược điểm: dễ bị nhiễu, khoảng cách phụ thuộc công suất phát (từ vài mét với Wi-Fi tới hàng km với sóng di động).

Hồng ngoại (Infrared)
- Ưu điểm: rẻ, tiêu thụ điện thấp. Nhược điểm: cần đường thẳng (line-of-sight), không xuyên qua vật cản, khoảng cách rất ngắn.
- Ứng dụng: điều khiển từ xa TV, một số thiết bị IoT đời cũ.

Sóng vi ba (Microwave)
- Truyền theo đường thẳng từ ăng-ten này sang ăng-ten khác, truyền được khoảng cách xa.
- Nhược điểm: bị ảnh hưởng bởi thời tiết (mưa lớn làm suy hao tín hiệu).
- Ứng dụng: liên kết backbone không dây giữa các trạm BTS viễn thông.

Vệ tinh (Satellite Communication)
- Ưu điểm: phủ sóng cực rộng (toàn cầu, kể cả vùng sâu vùng xa/biển/không trung).
- Nhược điểm: độ trễ lớn (do khoảng cách lên vệ tinh rất xa), chi phí cao.
- Ứng dụng: TV vệ tinh, Internet vùng xa, hàng hải, hàng không.
- **Vệ tinh địa tĩnh (GEO, ~36.000 km)** có RTT ~600 ms; **vệ tinh quỹ đạo thấp (LEO – như Starlink)** giảm RTT xuống vài chục ms.

#### Chuẩn Ethernet vật lý (IEEE 802.3) 

 Cách đọc tên chuẩn
- Cấu trúc: **[Tốc độ] BASE-[Môi trường]** — ví dụ `1000BASE-T` = 1000 Mbps, **BASE**band (tín hiệu số truyền trực tiếp), **T** = Twisted pair (cáp đồng xoắn đôi).
- Ký hiệu môi trường hay gặp: **T** = cáp đồng xoắn đôi; **S (Short)** = cáp quang multimode, khoảng cách ngắn; **L (Long)** = cáp quang single-mode, khoảng cách dài; **E (Extended)** = single-mode rất xa.

 Các chuẩn cáp đồng
- **10BASE-T** (Ethernet): 10 Mbps, Cat3 trở lên, 100m, dùng 2 cặp dây.
- **100BASE-TX** (Fast Ethernet): 100 Mbps, Cat5 trở lên, 100m, dùng 2 cặp dây (chân 1,2 và 3,6).
- **1000BASE-T** (Gigabit Ethernet): 1 Gbps, Cat5e trở lên, 100m, dùng **cả 4 cặp dây**.
- **2.5G/5GBASE-T**: tận dụng cáp Cat5e/Cat6 sẵn có cho AP Wi-Fi 6.
- **10GBASE-T**: 10 Gbps, Cat6a (100m) hoặc Cat6 (~55m).

 Các chuẩn cáp quang
- **1000BASE-SX**: 1 Gbps, multimode, tới ~550m.
- **1000BASE-LX**: 1 Gbps, single-mode tới ~5–10 km (cũng chạy được trên multimode cự ly ngắn).
- **10GBASE-SR**: 10 Gbps, multimode, ~300–400m (tuỳ loại OM3/OM4).
- **10GBASE-LR**: 10 Gbps, single-mode, 10 km. **10GBASE-ER**: single-mode, 40 km.
- Các tốc độ cao hơn (25/40/100/400 Gbps) chủ yếu dùng trong data center và backbone nhà mạng.
- Loại cáp, đầu nối và transceiver cụ thể: xem **Phần 3 — Cable & Transceiver**.

#### Mạng không dây ở tầng vật lý
- Tín hiệu vô tuyến bị ảnh hưởng bởi **suy hao theo khoảng cách**, **vật cản** (tường bê tông, kính, nước), **nhiễu** từ thiết bị khác cùng tần số, và **đa đường (multipath)** — sóng phản xạ đến bên nhận ở các thời điểm lệch nhau.
- Kỹ thuật cải thiện: **MIMO** (nhiều ăng-ten phát/thu song song), **beamforming** (tập trung sóng về phía client), **OFDM/OFDMA** (chia kênh thành nhiều sóng mang con).
- Chi tiết chuẩn và hoạt động của Wi-Fi: xem **Layer 2 — Wi-Fi 802.11**.

---
## PHẦN 3: NETWORK DEVICE

### THIẾT BỊ LAYER 1

#### Hub

- Thiết bị **nhiều cổng** nhận tín hiệu từ 1 cổng rồi **phát lại ra tất cả cổng còn lại** — không hiểu MAC hay IP, "chỉ là bộ chia điện".
- Mọi thiết bị cắm vào hub chung **1 collision domain** → phải chạy **half-duplex + CSMA/CD**, băng thông bị chia sẻ; ai cũng "nghe" được traffic của người khác (không an toàn).
- Đã bị switch thay thế hoàn toàn; đôi khi dùng trong lab để bắt gói (capture) mọi traffic.

#### Repeater

- **Khuếch đại và tái tạo tín hiệu** (khôi phục lại dạng bit sạch) để **kéo dài khoảng cách truyền** vượt giới hạn của cáp (vd quá 100m với cáp đồng).
- Chỉ có 2 cổng (vào/ra); hub chính là "repeater nhiều cổng".
- Không lọc hay kiểm tra dữ liệu → khuếch đại cả nhiễu và lỗi. Hiện nay chức năng tương tự: **Wi-Fi repeater/extender**, bộ khuếch đại quang.

#### Modem / ONT

- **Modem (Modulator–Demodulator)**: chuyển đổi tín hiệu **số ↔ tương tự** để truyền qua đường dây của nhà mạng (DSL qua dây điện thoại, cable modem qua cáp đồng trục).

- **ONT (Optical Network Terminal)**: thiết bị đầu cuối cáp quang **FTTH** tại nhà khách hàng — chuyển tín hiệu **quang ↔ điện** (Ethernet), thường theo công nghệ **GPON/XGS-PON**; phía nhà mạng là **OLT**.

- Thiết bị nhà mạng lắp cho gia đình ở Việt Nam thường là **"modem" All-in-One**: ONT + router (NAT, DHCP, PPPoE) + switch + Wi-Fi AP + firewall cơ bản trong 1 hộp.
- **Bridge mode**: tắt chức năng router trên modem nhà mạng, để router riêng của người dùng tự quay PPPoE → tránh **double NAT**.

#### Cable & Connector (cáp và đầu nối)

- **Cáp đồng xoắn đôi + đầu RJ45** (chuẩn bấm T568A/T568B):
- **Straight-through (thẳng)**: 2 đầu cùng chuẩn → nối **thiết bị khác loại**: PC–switch, switch–router.
- **Crossover (chéo)**: 1 đầu T568A, 1 đầu T568B → nối **thiết bị cùng loại**: switch–switch, PC–PC, router–router, PC–router.
- **Auto-MDIX**: port tự phát hiện và đảo cặp dây → ngày nay dùng cáp thẳng cho mọi trường hợp.
- **Rollover/Console cable**: cáp **console** (RJ45 hoặc USB ↔ serial) nối PC vào **cổng console** của router/switch để cấu hình ban đầu (9600 baud).
- **Cáp quang + đầu nối**: **LC** (nhỏ, phổ biến nhất trên SFP), **SC** (vuông, hay gặp ở ONT/ODF), ST, MPO/MTP (nhiều sợi – dùng cho 40/100G).
- **Cáp DAC (Direct Attach Copper)**: cáp đồng gắn sẵn 2 đầu SFP+/QSFP, rẻ, dùng nối ngắn (vài mét) giữa các thiết bị trong cùng tủ rack; **AOC** tương tự nhưng dùng sợi quang.
- Lỗi cáp thường gặp khi troubleshoot: cáp đứt/bấm sai chân (interface down), cáp quá dài hoặc nhiễu (**CRC errors**), dùng sai loại quang (SMF/MMF) với transceiver.

#### Transceiver

- Module thu phát **cắm rời (hot-swappable)** vào cổng thiết bị để chuyển tín hiệu điện ↔ quang (hoặc điện ↔ điện) → cho phép 1 cổng dùng linh hoạt nhiều loại cáp/khoảng cách.
- **Các dạng phổ biến**:
- **SFP**: 1 Gbps (1000BASE-SX/LX/T).
- **SFP+**: 10 Gbps (10GBASE-SR/LR). **SFP28**: 25 Gbps.
- **QSFP+ / QSFP28**: 40 / 100 Gbps (4 làn song song). **QSFP-DD / OSFP**: 400 Gbps+.
- **Phải khớp**: tốc độ, loại sợi (SMF/MMF), bước sóng (850 nm cho MMF; 1310/1550 nm cho SMF) và chuẩn ở **cả 2 đầu** link.
- Một số hãng chỉ nhận transceiver "chính hãng" (có thể bật lệnh chấp nhận module bên thứ ba).
- Kiểm tra: `show interfaces transceiver` (công suất quang thu/phát – kiểm tra suy hao), `show inventory`.

#### Module

- **Card/khối mở rộng cắm vào khe (slot)** của thiết bị modular để thêm tính năng hoặc số cổng: line card (thêm 48 cổng), network module (thêm cổng WAN/serial/LTE), supervisor engine (bộ não điều khiển của chassis switch), nguồn (PSU), quạt.
- Cho phép **nâng cấp theo nhu cầu** không cần thay thiết bị; nhiều loại hỗ trợ thay nóng.
- Các thiết bị **stackable** (xếp chồng nhiều switch thành 1 khối quản lý chung qua cáp stack) là cách mở rộng thay thế cho chassis.

#### NIC & Adapter & network interface

- **NIC (Network Interface Card)**: **phần cứng** giúp thiết bị kết nối mạng — **hoạt động ở cả Layer 1 (phát/nhận tín hiệu) và Layer 2 (đóng frame, MAC, CRC)**; mỗi NIC có 1 **MAC address** riêng.
- Dạng: tích hợp trên mainboard (onboard), card PCIe (1/10/25/100G cho server), card Wi-Fi.
- Tính năng NIC server: nhiều cổng, **offload** (tính checksum, chia segment TSO), SR-IOV (chia NIC cho nhiều VM), **NIC teaming/bonding** (xem Bond interface).

- **Adapter (bộ chuyển đổi)**: thiết bị phần cứng vật lý (Wi-Fi/Ethernet adapter) hoặc phần mềm giúp kết nối và giao tiếp với một loại mạng hoặc khi không có sẵn cổng phù hợp — USB-to-Ethernet, USB Wi-Fi dongle, USB-to-Serial (cáp console), media converter (đồng ↔ quang).

- Ngoài ra còn **virtual NIC (vNIC)** của máy ảo và "network adapter" là tên OS gọi cho mọi giao diện mạng (vật lý hay ảo).
- Lệnh xem: `ipconfig /all` (Windows), `ip link` / `ethtool eth0` (Linux).

#### PoE (Power over Ethernet)

- Cấp **nguồn điện qua chính cáp Ethernet** → AP, IP phone, camera IP không cần ổ cắm điện riêng.
- **PSE** (thiết bị cấp nguồn – switch PoE) và **PD** (thiết bị nhận nguồn); PSE sẽ dò xem thiết bị có hỗ trợ PoE trước khi cấp điện.
- Các chuẩn: **802.3af (PoE)** ~15,4W, **802.3at (PoE+)** ~30W, **802.3bt (PoE++)** 60–90W; cần tính **tổng ngân sách công suất (power budget)** của switch.

---
### THIẾT BỊ LAYER 2

#### Bridge

- Thiết bị L2 đời đầu nối **2 (hoặc vài) segment LAN** lại, **học MAC** và chỉ chuyển frame sang segment kia khi cần → **chia collision domain**, giảm traffic thừa.
- Chuyển mạch bằng **phần mềm**, ít cổng → chậm; switch chính là "bridge nhiều cổng chạy bằng phần cứng (ASIC)".
- Khái niệm bridge còn tồn tại ở: **Linux bridge** (switch ảo cho VM/container), **wireless bridge**, và thuật ngữ STP (Bridge ID, Root Bridge).

#### Layer 2 Switch 

**Switch là gì**:
- Thiết bị chuyển tiếp frame **dựa trên MAC address**, mỗi port là **1 collision domain riêng** và hỗ trợ **full-duplex** → không còn đụng độ.
- Chuyển mạch bằng chip **ASIC** → tốc độ "wire-speed".
- Mặc định toàn switch là **1 broadcast domain**; chia nhỏ bằng VLAN.
- Là thiết bị **trong suốt (transparent)** với host: host không biết có switch, không cần cấu hình gì để dùng.
- Switch **unmanaged** (cắm là chạy, không cấu hình) vs **managed** (cấu hình được VLAN, STP, port security, SNMP, SSH...).

**Bảng MAC (MAC Address Table / CAM Table):**
- Mỗi dòng gồm: **MAC address – VLAN – Port – Type** (dynamic học tự động / static cấu hình tay).
- Dòng dynamic bị xoá sau **aging time = 300 giây** nếu không thấy MAC đó gửi frame nào → thiết bị rút dây/đổi vị trí sẽ được cập nhật lại.
- Dung lượng bảng có hạn (vài nghìn → vài chục nghìn dòng) → bị tấn công **MAC flooding** làm tràn bảng (chống bằng port security).
- Lệnh: `show mac address-table`, `show mac address-table dynamic interface g0/1`, `clear mac address-table dynamic`.

**Workflow học & chuyển tiếp frame:** 
- **Khi 1 frame đến port X**:
  1. **Learning (học)**: switch đọc **MAC nguồn** → ghi/cập nhật vào bảng: "MAC này nằm ở port X, VLAN Y" (reset aging timer).
  2. **Đọc MAC đích** và tra bảng MAC:
  3. **Forward**: MAC đích có trong bảng, ở port khác → gửi **chỉ ra đúng port đó** (unicast).
  4. **Filter**: MAC đích nằm **ở chính port X** (cùng phía) → **drop**, không cần chuyển.
  5. **Flood**: MAC đích **chưa có trong bảng** (unknown unicast), hoặc là **broadcast/multicast** → gửi ra **mọi port cùng VLAN trừ port nhận vào**.
- **Ví dụ** (bảng MAC ban đầu rỗng):
  1. PC-A (port 1) gửi frame tới PC-B → switch học "A ở port 1"; chưa biết B → **flood** ra port 2, 3, 4.
  2. PC-B (port 2) trả lời A → switch học "B ở port 2"; đã biết A ở port 1 → **forward** chỉ ra port 1.
  3. Từ giờ traffic A ↔ B chỉ đi giữa port 1 và 2; PC-C, PC-D không còn nhận nữa.

**Phương thức chuyển mạch (Switching methods):**
- **Store-and-Forward**: nhận **toàn bộ frame**, kiểm tra **FCS/CRC**, lỗi thì drop, đúng mới chuyển → an toàn, **hỗ trợ khác tốc độ** giữa 2 port (1G ↔ 10G); trễ cao hơn một chút. Là **mặc định** trên đa số switch Cisco hiện nay.
- **Cut-Through**: chỉ đọc tới **MAC đích (6 byte đầu)** là chuyển ngay → trễ cực thấp (data center, giao dịch tài chính) nhưng **chuyển cả frame lỗi**.
- **Fragment-Free**: đọc đủ **64 byte đầu** rồi mới chuyển → loại được phần lớn frame lỗi do đụng độ (runt) — giải pháp trung gian.

**Các tính năng thường có trên managed switch:**
- VLAN, trunking, STP/RSTP, EtherChannel, port security, DHCP snooping, DAI, QoS, PoE, SPAN/port mirroring (sao chép traffic để phân tích/IDS), IGMP snooping (chỉ gửi multicast tới port cần), SNMP/Syslog/SSH quản trị.
- Chi tiết các giao thức L2 mà switch chạy: xem **Layer 2**.

#### Wireless Access Point (AP) & Wireless LAN Controller (WLC) 

**Access Point**:
- Thiết bị phát sóng Wi-Fi, là **cầu nối giữa mạng không dây 802.11 và mạng có dây 802.3** — chuyển đổi frame 802.11 ↔ Ethernet; thường được cấp nguồn qua **PoE** từ switch.
- 1 AP có thể phát **nhiều SSID**, mỗi SSID gắn với **1 VLAN** (SSID nhân viên → VLAN 10, SSID khách → VLAN 99).
- Khác với "router Wi-Fi gia đình" (router + switch + AP gộp chung), AP doanh nghiệp chỉ làm nhiệm vụ AP.

**3 kiến trúc triển khai AP**:
- **Autonomous AP**: mỗi AP **tự hoạt động và được cấu hình độc lập** → phù hợp mạng nhỏ; khó quản lý khi có nhiều AP (roaming, kênh sóng, bảo mật phải chỉnh từng cái). Port switch nối AP thường là **trunk** (nếu nhiều SSID/VLAN).
- **Lightweight AP + WLC (Split-MAC)**: chia chức năng giữa AP và WLC:
- **AP lo phần thời gian thực**: phát Beacon, trả Probe Response, gửi ACK, mã hoá/giải mã, truyền nhận vô tuyến.
- **WLC lo phần quản lý**: xác thực và association, roaming, quản lý RF (tự chọn kênh/công suất), chính sách bảo mật, QoS, cấu hình tập trung cho hàng trăm AP.
- **Cloud-based AP** (vd Cisco Meraki): AP được quản lý qua dashboard trên cloud, dữ liệu người dùng vẫn đi thẳng vào mạng nội bộ.

**CAPWAP — giao thức giữa Lightweight AP và WLC**:
- AP và WLC giao tiếp qua **2 tunnel CAPWAP**:
- **Control tunnel – UDP 5246**: quản lý, cấu hình AP — **được mã hoá (DTLS)**.
- **Data tunnel – UDP 5247**: đóng gói traffic của client gửi về WLC (mặc định không mã hoá).
- **Workflow AP khởi động**:
  1. AP nhận nguồn PoE, xin IP qua DHCP.
  2. AP tìm WLC qua: **DHCP option 43**, DNS (`CISCO-CAPWAP-CONTROLLER.<domain>`), broadcast trong subnet, hoặc cấu hình tĩnh.
  3. AP gửi Discovery → WLC trả Response → AP **Join** WLC.
  4. AP tải firmware/cấu hình từ WLC → bắt đầu phát SSID.
- Ở chế độ **Local mode**, traffic client đi trong tunnel về WLC → port switch nối AP chỉ cần là **access port**; WLC nối vào switch bằng **trunk** (thường gộp LAG).

**Các chế độ hoạt động của Lightweight AP**:
- **Local** (mặc định): phục vụ client, traffic về WLC qua tunnel.
- **FlexConnect**: dùng cho chi nhánh — traffic client có thể **chuyển thẳng ra mạng tại chỗ** (local switching), vẫn hoạt động được khi mất kết nối tới WLC.
- **Monitor**: không phục vụ client, chỉ quét sóng tìm AP giả mạo (rogue), phát hiện tấn công.
- **Sniffer**: bắt gói Wi-Fi gửi về máy phân tích (Wireshark).
- **Rogue Detector**, **SE-Connect** (phân tích phổ tần), **Bridge/Mesh** (nối các AP với nhau bằng sóng).

**Các mô hình đặt WLC**:
- **Centralized/Unified** (WLC phần cứng đặt ở trung tâm), **Cloud-based** (WLC ảo trên cloud), **Embedded** (WLC tích hợp trong switch), **Mobility Express** (1 AP kiêm luôn vai trò WLC cho mạng nhỏ).

---
### THIẾT BỊ LAYER 3

#### Router 

**Router là gì**:
- Thiết bị **kết nối các mạng khác nhau** và **chuyển gói tin giữa chúng dựa trên địa chỉ IP đích** + bảng định tuyến.
- Mỗi interface router thuộc **1 subnet khác nhau** và là **1 broadcast domain riêng** → router **chặn broadcast**.
- Chức năng thường đi kèm: NAT/PAT, DHCP server/relay, ACL, VPN (IPsec), QoS, FHRP, là default gateway cho LAN.
- Phân loại: router doanh nghiệp/chi nhánh (Cisco ISR/Catalyst 8000), router nhà mạng (ASR, NCS), router ảo (CSR1000v/C8000v trên cloud), router SOHO.

**Thành phần phần cứng & bộ nhớ (Cisco)**:
- **CPU**: chạy hệ điều hành, giao thức định tuyến (control plane), xử lý gói đặc biệt.
- **RAM** (mất khi tắt nguồn): chứa **running-config**, bảng định tuyến, ARP cache, bảng NAT, **buffer gói tin**.
- **NVRAM** (không mất): chứa **startup-config** → lệnh `copy running-config startup-config` (hay `write memory`) để lưu cấu hình.
- **Flash**: chứa **file hệ điều hành IOS** (và có thể lưu file backup).
- **ROM/ROMMON**: chứa chương trình **POST**, **bootstrap** và chế độ cứu hộ ROMMON (dùng khi IOS lỗi, khôi phục mật khẩu).
- **Interfaces**: cổng LAN/WAN; **Console/AUX port**: quản trị trực tiếp.

**Quá trình khởi động (Boot process)**:
1. **POST**: kiểm tra phần cứng (CPU, RAM, interface).
2. **Bootstrap** (trong ROM) được nạp và chạy.
3. **Tìm và nạp IOS**: theo lệnh `boot system` → mặc định file đầu tiên trong **Flash** → nếu không có thì thử TFTP → không có nữa thì vào **ROMMON**.
4. **Nạp cấu hình**: đọc **startup-config** từ NVRAM vào RAM (thành running-config); không có thì vào **setup mode** (hỏi đáp cấu hình ban đầu).
- **Configuration register** `0x2102` = khởi động bình thường; `0x2142` = **bỏ qua startup-config** (dùng khi khôi phục mật khẩu).

**Workflow router xử lý 1 gói tin (per-hop)**:
1. **Nhận frame** trên interface vào → kiểm tra **FCS** (lỗi → drop) và **MAC đích** có phải của mình (hoặc broadcast/multicast liên quan) không.
2. **Bóc header Layer 2** → lấy ra gói IP (đọc EtherType để biết là IPv4/IPv6).
3. **Kiểm tra IP header**: checksum hợp lệ; nếu IP đích **là của chính router** → chuyển lên xử lý nội bộ (SSH, OSPF, ping tới router).
4. **Giảm TTL đi 1**; TTL = 0 → drop và gửi **ICMP Time Exceeded** về nguồn. Tính lại header checksum.
5. **Tra bảng định tuyến** theo **Longest Prefix Match** → xác định **next-hop** và **interface ra**; không có route nào (kể cả default) → drop và gửi **ICMP Destination Unreachable**.
6. Áp các chính sách nếu có: ACL (in/out), NAT, QoS, VPN.
7. **Tìm MAC của next-hop** trong ARP cache (chưa có thì gửi ARP Request — gói đầu có thể bị drop trong lúc chờ).
8. **Đóng frame Layer 2 mới**: MAC nguồn = MAC interface ra, MAC đích = MAC next-hop, tính FCS mới (nếu interface ra là serial/PPP thì đóng frame kiểu khác).
9. **Xếp hàng đợi** ở cổng ra (theo QoS) → truyền ra đường truyền.

**Cơ chế chuyển gói (Forwarding mechanisms — Cisco)**:
- **Process switching**: CPU xử lý **từng gói** (tra bảng định tuyến mỗi lần) → chậm nhất, chỉ dùng cho gói đặc biệt.
- **Fast switching**: gói đầu tiên của luồng do CPU xử lý, kết quả lưu vào **route cache** → các gói sau dùng cache.
- **CEF (Cisco Express Forwarding)** – mặc định hiện nay: dựng sẵn **FIB** (bản sao tối ưu của bảng định tuyến) + **Adjacency table** (thông tin L2 của next-hop) trước khi có traffic → chuyển gói hoàn toàn trên đường nhanh, thường bằng phần cứng.

**Cấu trúc bên trong router (Router Architecture)**:
- **Input port** — thực hiện 3 chức năng:
- **Line termination (L1)**: nhận tín hiệu vật lý thành bit.
- **Link-layer processing (L2)**: bóc frame, kiểm tra lỗi.
- **Lookup, forwarding & queueing (L3)**: tra **bản sao bảng forwarding** ngay tại port (decentralized switching – không phải hỏi CPU trung tâm) → xác định cổng ra; xếp hàng nếu switching fabric đang bận.
- **Switching fabric** — "trái tim" nối input port với output port, 3 kiểu:
- **Switching via memory**: gói được CPU chép vào bộ nhớ rồi chép ra cổng ra (router đời đầu, giống máy tính thường) → chậm, mỗi lúc chỉ chuyển 1 gói, bị giới hạn bởi băng thông bộ nhớ.
- **Switching via bus**: input port đẩy gói trực tiếp lên **1 bus dùng chung** tới output port, không qua CPU → mỗi lúc chỉ 1 gói đi qua bus, tốc độ bị giới hạn bởi băng thông bus.
- **Switching via interconnection network (crossbar)**: ma trận **2N bus** nối N input với N output → **nhiều gói được chuyển song song** cùng lúc nếu khác cổng ra → dùng ở router hiệu năng cao.
- **Output port**: nhận gói từ fabric → **hàng đợi (buffer)** → đóng frame L2 → truyền ra link.
- **Routing processor (control plane)**: chạy giao thức định tuyến, tính toán bảng định tuyến rồi phân phối xuống các input port; xử lý quản trị (SSH, SNMP).

**Queueing & HOL Blocking bên trong router**:
- **Queueing ở cổng vào**: xảy ra khi switching fabric **chậm hơn tổng tốc độ các cổng vào**.
- **HOL blocking**: gói đứng đầu hàng đợi cổng vào đang chờ 1 cổng ra bận → **các gói phía sau bị chặn** dù cổng ra của chúng đang rảnh. Khắc phục bằng **Virtual Output Queue (VOQ)** – mỗi cổng vào có hàng đợi riêng cho từng cổng ra.
- **Queueing ở cổng ra**: xảy ra khi nhiều cổng vào cùng dồn gói tới **1 cổng ra** nhanh hơn tốc độ link của nó → buffer đầy thì mất gói.
- **Buffer management** (quyết định drop gói nào khi đầy):
- **Drop-tail**: hàng đầy thì bỏ gói mới đến (đơn giản, mặc định).
- **AQM (Active Queue Management) – RED/WRED**: **drop/đánh dấu sớm ngẫu nhiên** khi hàng đợi bắt đầu dài → báo hiệu TCP giảm tốc trước khi tràn.
- Kích thước buffer: quá nhỏ → mất gói khi burst; quá lớn → **bufferbloat** (trễ cao).

**Packet Scheduling (chọn gói nào gửi trước ở cổng ra)**:
- **FCFS/FIFO**: đến trước gửi trước — mặc định, không phân biệt loại traffic.
- **Priority Queueing**: chia nhiều lớp ưu tiên, **luôn gửi hết lớp cao trước** → traffic thời gian thực (thoại) được phục vụ tốt nhưng lớp thấp có thể bị **"bỏ đói"**.
- **Round Robin**: lần lượt xoay vòng giữa các lớp, mỗi lượt gửi 1 gói → công bằng tuyệt đối về số gói.
- **WFQ (Weighted Fair Queueing)**: như Round Robin nhưng mỗi lớp có **trọng số** → nhận tỉ lệ băng thông tương ứng → nền tảng của CBWFQ/LLQ trong QoS (xem Phần 1).

#### Layer 3 Switch

- Switch có **thêm khả năng định tuyến IP bằng phần cứng (ASIC)** → vừa switching L2 (trong VLAN) vừa routing L3 (giữa VLAN) ở tốc độ wire-speed.
- Định tuyến giữa VLAN qua **SVI** (`interface vlan X`) hoặc **routed port** (`no switchport`); bật bằng lệnh `ip routing`.
- Chạy được giao thức định tuyến (OSPF, EIGRP, BGP tuỳ license), ACL, DHCP relay, FHRP.
- **So với router**:
- L3 switch: **mật độ cổng Ethernet cao, định tuyến LAN cực nhanh, rẻ hơn tính theo cổng** → đặt ở distribution/core.
- Router: nhiều loại **cổng WAN** (serial, LTE, DSL), tính năng WAN/biên mạnh (NAT quy mô lớn, VPN, QoS WAN phức tạp) → đặt ở biên/chi nhánh.
- Ranh giới ngày càng mờ: router hiện đại có module switch, L3 switch cao cấp có đủ tính năng định tuyến như router.

#### Gateway

- Thuật ngữ chung chỉ thiết bị/điểm **"cửa ngõ" giữa 2 mạng** — nhiều khi phải **chuyển đổi giữa các giao thức/kiến trúc khác nhau**.
- **Default gateway**: router mà host gửi gói ra ngoài subnet (chi tiết ở Layer 3).
- Các dạng khác: **VoIP gateway** (chuyển thoại IP ↔ mạng điện thoại truyền thống), **API gateway** (điểm vào duy nhất cho các microservice: xác thực, rate-limit, định tuyến request), **Internet Gateway / NAT Gateway** trên cloud (AWS), **IoT gateway** (chuyển Zigbee/Modbus ↔ IP), **Email gateway** (lọc spam/virus).
- Gateway có thể hoạt động ở **bất kỳ layer nào** tuỳ mức độ chuyển đổi, thường đến tận Layer 7.

---
### THIẾT BỊ BẢO MẬT & ỨNG DỤNG (LAYER 4–7)

#### Firewall 

 **Firewall là gì**:
- Thiết bị/phần mềm **kiểm soát traffic ra vào giữa các vùng mạng có mức tin cậy khác nhau** dựa trên tập luật (rule/policy) → cho phép hoặc chặn.
- Nguyên tắc cơ bản: **mặc định chặn (implicit deny)**, chỉ mở những gì cần thiết (least privilege).
- Dạng: **firewall phần cứng/appliance** (Cisco Firepower/ASA, Palo Alto, Fortinet), **firewall phần mềm trên host** (Windows Defender Firewall, iptables/nftables), **firewall ảo/cloud** (Security Group, cloud firewall).

 **Stateless Firewall (Packet Filter)**:
- Xét **từng gói độc lập** dựa trên header (IP nguồn/đích, giao thức, port) — **không nhớ** gói trước đó thuộc kết nối nào.
- Phải mở luật cho **cả 2 chiều**: ví dụ cho phép user truy cập web thì còn phải cho phép traffic trả về vào **dải ephemeral port 1024–65535** → luật rộng, kém an toàn.
- Nhanh, đơn giản; ví dụ: **ACL trên router**, **Network ACL (NACL)** của AWS.

 **Stateful Firewall**:
- **Theo dõi trạng thái kết nối** trong **bảng trạng thái (state/connection table)** → tự động cho phép traffic trả về của kết nối hợp lệ.
- **Workflow**:
  1. PC nội bộ `10.0.0.5:51000` mở kết nối tới `93.184.216.34:443` (gói SYN).
  2. Firewall so với rule outbound → được phép → tạo **1 dòng trong state table** (5-tuple: IP/port nguồn, IP/port đích, giao thức + trạng thái TCP).
  3. Gói trả về từ server khớp với dòng trong state table → **tự động cho qua**, không cần rule inbound.
  4. Gói inbound **không thuộc kết nối nào đã ghi nhận** (ai đó từ Internet chủ động kết nối vào) → **bị chặn** (trừ khi có rule mở riêng).
  5. Kết nối kết thúc (FIN/RST) hoặc hết thời gian idle → xoá dòng khỏi state table.
- Kiểm tra được tính hợp lệ của phiên (vd gói ACK xuất hiện khi chưa có SYN → drop).

 **So sánh Security Group vs NACL (AWS — ví dụ điển hình của stateful vs stateless)**:
- **Security Group**: **stateful**, áp ở **mức instance (network interface)**, **chỉ có luật allow**, đánh giá **tất cả luật** trước khi quyết định.
- **NACL**: **stateless**, áp ở **mức subnet**, có **cả allow và deny**, đánh giá **theo số thứ tự luật từ nhỏ đến lớn** (khớp là dừng), phải mở cả chiều trả về.
- Thường dùng kết hợp: NACL chặn thô ở mức subnet, Security Group kiểm soát chi tiết từng máy.

 **Vùng mạng (Security Zones)**:
- **Inside** (mạng nội bộ – tin cậy cao), **Outside** (Internet – không tin cậy), **DMZ** (vùng "phi quân sự" chứa **server public** như web, mail, DNS).
- Luật điển hình: Inside → Outside: cho phép; Outside → DMZ: chỉ mở đúng port dịch vụ (80/443/25); Outside → Inside: chặn; DMZ → Inside: hạn chế tối đa (DMZ bị chiếm thì không lan vào trong).
- Cisco ASA dùng **security level** (inside = 100, outside = 0): mặc định traffic từ level cao → thấp được đi, thấp → cao bị chặn.

 **NGFW (Next-Generation Firewall)**:
- Firewall stateful **cộng thêm khả năng nhìn tới Layer 7**:
- **Application awareness**: nhận diện ứng dụng (Facebook, YouTube, BitTorrent) bất kể dùng port nào.
- **IPS tích hợp**, lọc URL theo danh mục, **chống malware** (sandbox), **giải mã TLS** để kiểm tra nội dung.
- Chính sách theo **user/nhóm AD** thay vì chỉ theo IP.

 **IDS vs IPS**:
- **IDS (Intrusion Detection System)**: nhận **bản sao** traffic (qua SPAN/TAP), phân tích và **chỉ cảnh báo** → không ảnh hưởng hiệu năng nhưng không chặn kịp.
- **IPS (Intrusion Prevention System)**: đặt **inline** trên đường traffic → phát hiện và **chặn ngay** → có thể gây trễ/chặn nhầm (false positive).
- Phương pháp phát hiện: **signature-based** (so với mẫu tấn công đã biết) và **anomaly/behavior-based** (phát hiện hành vi bất thường so với baseline).
- **WAF (Web Application Firewall)**: chuyên bảo vệ ứng dụng web ở Layer 7 (SQL injection, XSS).

#### Load Balancer

- Thiết bị/dịch vụ **phân phối request tới nhiều server backend** → tăng khả năng chịu tải, **loại bỏ điểm lỗi đơn (SPOF)**, cho phép bảo trì từng server không gián đoạn. Client chỉ thấy **1 IP ảo (VIP)**.
- **Layer 4 LB**: phân phối theo **IP + port**, không đọc nội dung → rất nhanh (AWS NLB, LVS).
- **Layer 7 LB**: đọc nội dung HTTP (**URL, header, cookie**) → định tuyến thông minh: `/api` → cụm API, `/images` → cụm static (AWS ALB, Nginx, HAProxy, F5).
- **Thuật toán**: **Round Robin** (lần lượt), **Weighted Round Robin** (server mạnh nhận nhiều hơn), **Least Connections** (server ít kết nối nhất), **IP Hash** (cùng IP client luôn vào cùng server).
- **Health check**: định kỳ kiểm tra backend (TCP connect, HTTP `GET /health` trả 200) → tự **loại server lỗi** khỏi pool và đưa lại khi hồi phục.
- **Session persistence (sticky session)**: giữ 1 client luôn vào cùng 1 server (theo cookie/IP) khi ứng dụng lưu session cục bộ.
- **SSL/TLS offloading**: LB giải mã HTTPS thay backend → giảm tải CPU cho server, quản lý chứng chỉ tập trung.
- Bản thân LB cũng được triển khai theo cặp **active–standby** để tránh SPOF; **GSLB** cân bằng giữa nhiều data center/khu vực địa lý (thường dựa vào DNS).

#### Proxy

- **Forward Proxy**: đứng **phía client**, thay mặt client đi ra Internet → **server chỉ thấy IP của proxy**. Dùng để: kiểm soát/lọc truy cập web nhân viên, cache nội dung, ghi log, ẩn danh.
- **Reverse Proxy**: đứng **phía server**, nhận request từ Internet rồi chuyển vào server nội bộ → **client chỉ thấy proxy**. Dùng để: che giấu backend, load balancing, SSL termination, cache, nén, WAF (Nginx, HAProxy, Cloudflare).
- **Transparent Proxy**: chặn và xử lý traffic mà **client không cần cấu hình gì** (thường qua chuyển hướng ở router/firewall) — dùng cho lọc web, captive portal Wi-Fi khách sạn.
- **SOCKS proxy**: proxy tổng quát ở mức TCP/UDP (không hiểu HTTP), ví dụ SSH dynamic port forwarding.
- Phân biệt nhanh: forward proxy **bảo vệ/đại diện client**, reverse proxy **bảo vệ/đại diện server**.

---
### PORT (Switchport) 

> "Port" ở đây là **cổng vật lý trên switch/router** và **vai trò** được cấu hình cho nó — khác với "port number" ở Layer 4.

**Management Port & truy cập quản trị**

- **Console port**: cổng RJ45/USB dùng **cáp console** kết nối trực tiếp PC ↔ thiết bị (phần mềm PuTTY/SecureCRT, 9600 baud) → dùng khi cấu hình ban đầu hoặc khi mất kết nối mạng. Bảo vệ bằng `line console 0` + password/login local.
- **AUX port**: cổng phụ trên router cũ để nối modem quay số quản trị từ xa.
- **Out-of-band (OOB) Management port**: cổng Ethernet riêng (`Mgmt0`, `GigabitEthernet0/0` trong VRF `Mgmt-vrf`) nối vào **mạng quản trị tách biệt** → vẫn quản trị được thiết bị **kể cả khi mạng dữ liệu gặp sự cố**.
- **In-band management**: quản trị qua **chính mạng dữ liệu** — trên switch L2 dùng **SVI của Management VLAN** (`interface vlan 99` + IP) và phải có `ip default-gateway` để quản trị từ subnet khác.
- **Line VTY**: các "cổng ảo" cho phiên SSH/Telnet từ xa (`line vty 0 15`), nên chỉ cho SSH và giới hạn nguồn bằng ACL (`access-class`).
#### Access Port

- Thuộc **đúng 1 Data VLAN** (có thể thêm 1 **Voice VLAN** cho IP phone); frame ra vào **không gắn tag 802.1Q**.
- Dùng để nối **end device**: PC, máy in, server, camera, AP (autonomous 1 SSID hoặc lightweight local mode).
- Nên kèm: `spanning-tree portfast`, `bpduguard`, `port-security`, tắt DTP.
```
interface g0/1
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
```

#### Trunk Port

- Mang traffic của **nhiều VLAN** trên 1 link, phân biệt bằng **tag 802.1Q**; dùng giữa **switch–switch**, **switch–router (ROAS)**, switch–server ảo hoá, switch–WLC.
- **Native VLAN**: VLAN đi **không tag** trên trunk (mặc định VLAN 1) — 2 đầu phải giống nhau (xem Layer 2 – VLAN).
- **Allowed VLAN list**: mặc định cho **mọi VLAN (1–4094)** đi qua → nên **giới hạn** chỉ các VLAN cần thiết (`switchport trunk allowed vlan 10,20`; thêm bằng `add`, cẩn thận khi gõ thiếu `add` sẽ **ghi đè** danh sách cũ).
- **DTP (Dynamic Trunking Protocol – Cisco)**: tự thương lượng trạng thái trunk, các mode:
- `switchport mode access`: luôn là access.
- `switchport mode trunk`: luôn là trunk (vẫn gửi DTP).
- `dynamic desirable`: **chủ động** mời bên kia lập trunk.
- `dynamic auto`: **bị động**, chỉ thành trunk nếu bên kia mời.
- `switchport nonegotiate`: tắt gửi DTP.
- **Kết quả kết hợp DTP**:
- auto + auto → **access** (không ai chủ động).
- auto + desirable → trunk; desirable + desirable → trunk.
- trunk + auto/desirable/trunk → trunk.
- access + bất kỳ → access (trunk + access → lỗi, không thông).
- Best practice: cấu hình **tĩnh** `mode trunk` + `nonegotiate` giữa các switch, `mode access` cho port người dùng (chống switch spoofing).

#### Routed Port

- Port vật lý trên **L3 switch** được chuyển thành **port Layer 3 thuần** bằng `no switchport` → **gán IP trực tiếp**, không thuộc VLAN nào, không chạy STP, hoạt động giống interface router.
- Dùng cho link **point-to-point L3** giữa L3 switch ↔ router, hoặc distribution ↔ core (thiết kế routed access) → hội tụ nhanh nhờ định tuyến, không phụ thuộc STP.
```
interface g1/0/48
 no switchport
 ip address 10.0.0.1 255.255.255.252
```

---
### INTERFACE

> **Interface** là điểm kết nối mạng của thiết bị (nơi gán cấu hình: IP, VLAN, speed...). Chia 2 nhóm: **vật lý** (có cổng thật) và **logic** (tạo bằng phần mềm).

#### Physical Interface

 **Ethernet Interface** :
- Cổng Ethernet cáp đồng (RJ45) hoặc cổng SFP; tên theo tốc độ: `FastEthernet` (Fa, 100M), `GigabitEthernet` (Gi, 1G), `TenGigabitEthernet` (Te, 10G), `TwentyFiveGigE`, `HundredGigE`...
- **Cách đặt tên**: `type slot/subslot/port` hoặc `type stack-member/module/port` — vd `GigabitEthernet1/0/24` = switch số 1 trong stack, module 0, cổng 24.
- Trên switch mặc định là **switchport L2** (up khi cắm cáp); trên router mặc định là **L3** và ở trạng thái **shutdown** (phải `no shutdown`).

 **Fiber Interface**:
- Cổng dùng cáp quang, thường là **khe SFP/SFP+/QSFP** cắm transceiver phù hợp (xem Transceiver ở trên).
- Dùng cho **uplink** giữa các switch, kết nối khoảng cách xa hoặc tốc độ cao; **không bị nhiễu điện từ**.
- Một số cổng là **combo port** (chọn dùng RJ45 hoặc SFP – chỉ 1 trong 2 hoạt động).

 **Serial Interface**:
- Cổng WAN đời cũ nối **leased line** (T1/E1) giữa 2 router, đóng gói **HDLC** (mặc định Cisco) hoặc **PPP**.
- Có 2 vai trò: **DCE** (phía cấp xung nhịp – phải cấu hình `clock rate`, trong lab là đầu cáp DCE) và **DTE** (phía nhận xung nhịp – router khách hàng).
- Băng thông mặc định Cisco ghi nhận là **1544 kbps (T1)** → ảnh hưởng tới cost OSPF/metric EIGRP nếu không chỉnh `bandwidth`.
- Hiện nay hầu như đã thay bằng Ethernet WAN/Metro Ethernet, nhưng vẫn còn trong đề thi và lab.

 **Trạng thái interface & troubleshoot** :
- Lệnh `show ip interface brief` cho 2 cột **Status (Layer 1)** / **Protocol (Layer 2)**:
- `up / up`: hoạt động bình thường.
- `administratively down / down`: interface bị **`shutdown`** → gõ `no shutdown`.
- `down / down`: **lỗi Layer 1** — chưa cắm cáp, cáp hỏng, đầu bên kia tắt, sai transceiver.
- `up / down`: **Layer 1 OK nhưng Layer 2 lỗi** — lệch encapsulation (HDLC vs PPP), thiếu clock rate, keepalive lỗi, xác thực PPP sai.
- `down / down (err-disabled)`: port bị switch **tự khoá** do vi phạm bảo mật (port security, BPDU Guard, UDLD...) → sửa nguyên nhân rồi `shutdown` / `no shutdown` (hoặc bật errdisable recovery).
- **Các counter lỗi** (`show interfaces`):
- **Runts**: frame < 64 byte (thường do đụng độ, NIC lỗi).
- **Giants**: frame vượt kích thước tối đa (lệch MTU/jumbo).
- **CRC / input errors**: frame hỏng — cáp kém chất lượng, nhiễu, đầu nối bẩn, **duplex mismatch**.
- **Collisions / Late collisions**: có trên link half-duplex; **late collision** gần như chắc chắn là **duplex mismatch** (hoặc cáp quá dài).
- **Output drops**: hàng đợi ra bị tràn (nghẽn) → xem xét QoS/nâng băng thông.

#### Logical Interface

 **VLAN Interface / SVI (Switched Virtual Interface)** :
- **Interface Layer 3 ảo đại diện cho cả 1 VLAN** trên switch (`interface vlan 10`) → gán IP làm **default gateway** cho VLAN đó (trên L3 switch) hoặc làm **IP quản trị** (trên L2 switch).
- **Điều kiện để SVI lên `up/up`**:
  1. VLAN đó **đã được tạo** trên switch.
  2. Có **ít nhất 1 port** (access hoặc trunk cho phép VLAN đó) đang **up và ở trạng thái STP forwarding** trong VLAN.
  3. SVI **không bị `shutdown`** (SVI mới tạo mặc định shutdown trên nhiều dòng switch).
- Ưu điểm so với ROAS: định tuyến bằng phần cứng, không nghẽn cổ chai 1 link.

 **Subinterface**:
- Chia **1 interface vật lý** thành **nhiều interface logic** (`g0/0.10`, `g0/0.20`), mỗi cái có IP riêng và gắn với **1 VLAN** qua `encapsulation dot1Q <vlan-id>`.
- Ứng dụng chính: **Router-on-a-Stick** (inter-VLAN routing bằng 1 cổng trunk); ngoài ra dùng cho kết nối nhiều khách hàng/VLAN qua 1 cổng ở nhà mạng.
- Subinterface cho native VLAN dùng `encapsulation dot1Q <vlan> native` (hoặc đặt IP trên interface vật lý).

 **Loopback Interface** :
- Interface **ảo luôn luôn `up/up`** (trừ khi bị shutdown) vì không phụ thuộc cổng vật lý nào (`interface loopback 0`, thường dùng mask /32).
- **Ứng dụng**:
- Làm **Router ID** ổn định cho OSPF/BGP (OSPF ưu tiên IP loopback cao nhất).
- Làm **IP quản trị** thiết bị (SSH, SNMP, Syslog nguồn) — vẫn truy cập được miễn còn **ít nhất 1 đường** tới thiết bị.
- Làm **nguồn/đích của phiên iBGP**, tunnel → không bị rớt khi 1 cổng vật lý hỏng.
- Giả lập mạng LAN trong lab.
- Khác với địa chỉ loopback `127.0.0.1` của host (chỉ trong nội bộ máy).

 **Tunnel Interface**:
- Interface ảo **đóng gói gói tin bên trong 1 gói IP khác** để đi qua mạng trung gian như 1 link point-to-point ảo.
- **GRE (Generic Routing Encapsulation, IP protocol 47)**: tunnel đơn giản, mang được **multicast, broadcast và nhiều giao thức** (→ chạy được OSPF/EIGRP qua tunnel) nhưng **không mã hoá** → thường kết hợp **GRE over IPsec**.
- Cấu hình cần: `tunnel source` (IP/interface nguồn thật), `tunnel destination` (IP thật của đầu kia), IP cho chính interface tunnel.
- Overhead thêm 24 byte (GRE) → nên giảm MTU tunnel (vd 1400) và chỉnh MSS.
- Các loại tunnel khác: IPsec VTI, IPv6-in-IPv4 (6to4), VXLAN (overlay trong data center), DMVPN (mGRE).

 **Bridge Interface**:
- Interface logic **gộp nhiều interface vào cùng 1 miền Layer 2** như 1 switch ảo.
- **Linux bridge** (`br0`): nối card mạng vật lý với các card ảo của **VM/container** → máy ảo ra mạng như 1 máy thật cùng LAN (KVM, Proxmox, Docker bridge network).
- Trên Cisco: **BVI (Bridge-group Virtual Interface)** trong IRB — cho phép vừa bridge vừa định tuyến cho 1 nhóm cổng.

 **Bond Interface (Linux Bonding / NIC Teaming)**:
- Gộp **nhiều NIC vật lý của server** thành **1 interface logic** (`bond0`) → dự phòng và/hoặc tăng băng thông — tương đương EtherChannel phía server.
- **Các mode hay dùng**:
- **Mode 1 – active-backup**: chỉ 1 NIC hoạt động, NIC kia chờ → không cần cấu hình gì trên switch, đơn giản nhất.
- **Mode 4 – 802.3ad (LACP)**: mọi NIC cùng hoạt động, **switch phải cấu hình LACP** tương ứng.
- Mode 0 (balance-rr), 2 (balance-xor), 5 (balance-tlb), 6 (balance-alb): các kiểu chia tải khác.
- Windows gọi là **NIC Teaming**; VMware gọi là NIC teaming trên vSwitch.

 **Port-channel Interface**:
- **Interface logic đại diện cho 1 bó EtherChannel** (`interface port-channel 1`) — cấu hình trên port-channel (trunk, VLAN, IP) sẽ áp cho mọi cổng thành viên.
- Chi tiết LACP/PAgP: xem **Layer 2 — EtherChannel & LACP**.

---
### LINK PARAMETERS

#### Speed & Autonegotiation

- **Speed**: tốc độ link (10/100/1000/10000 Mbps...), 2 đầu phải giống nhau thì link mới lên.
- **Autonegotiation (802.3u)**: 2 đầu tự trao đổi khả năng và chọn **tốc độ cao nhất + duplex tốt nhất** cả 2 cùng hỗ trợ → nên để auto ở cả 2 đầu hoặc cấu hình tĩnh ở cả 2 đầu, **tránh 1 đầu auto 1 đầu tĩnh**.
- Khi 1 đầu tắt autoneg: đầu auto vẫn **dò được speed** (qua tín hiệu điện), nhưng **không biết duplex** → mặc định chọn **half-duplex** với 10/100 Mbps (full với 1 Gbps) → dễ gây duplex mismatch.
- Cổng quang thường cố định tốc độ theo transceiver.

#### Duplex 

- **Half-duplex**: tại 1 thời điểm chỉ gửi **hoặc** nhận → phải dùng CSMA/CD (hub, thiết bị rất cũ).
- **Full-duplex**: gửi và nhận **đồng thời** → không đụng độ, băng thông mỗi chiều bằng tốc độ link (mặc định hiện nay).
- **Duplex mismatch** (1 đầu full, 1 đầu half) — link vẫn **up** nên khó phát hiện:
- Phía **half-duplex** thấy **late collisions** (và collisions).
- Phía **full-duplex** thấy **CRC errors, runts**.
- Triệu chứng người dùng: mạng **chậm bất thường**, đặc biệt khi truyền dữ liệu lớn.
- Xử lý: đồng bộ cấu hình speed/duplex ở 2 đầu. CDP cũng cảnh báo duplex mismatch.
- Lệnh: `speed 1000`, `duplex full`, `show interfaces status`.

#### MTU

- MTU (Maximum Transmission Unit): là Đơn vị truyền tải tối đa. Kích thước gói dữ liệu lớn nhất (tính bằng byte) mà một giao diện mạng (network interface) có thể truyền tải trong một khung (frame) ở tầng liên kết dữ liệu mà không cần phải phân mảnh (fragmentation).
- _Ví dụ phổ biến:_ Chuẩn mạng Ethernet thông thường có MTU mặc định là **1500 bytes**. Nếu một gói tin vượt quá MTU và cờ "Don't Fragment" được bật, gói tin sẽ bị hủy và gây lỗi kết nối.
- **Kích thước payload tối đa** mà interface truyền trong 1 frame (L2 MTU) hoặc 1 gói IP (L3 MTU) — mặc định Ethernet **1500 byte**.
- **Jumbo frame (~9000 byte)**: dùng trong data center/storage (iSCSI, vMotion) để giảm overhead header và tải CPU; **mọi thiết bị trên đường đi** phải hỗ trợ và cấu hình giống nhau.
- **Lệch MTU** gây: gói lớn bị drop (giants) hoặc phải phân mảnh; **OSPF neighbor kẹt ở ExStart/Exchange**; lỗi "ping nhỏ được, tải file lớn thì treo" (xem PMTUD ở Layer 3).
- Các công nghệ thêm header làm giảm MTU hiệu dụng: 802.1Q (+4), PPPoE (−8 → 1492), GRE (−24), IPsec (−50~73), VXLAN (+50).
- Lệnh: `mtu 9000` / `system mtu jumbo 9000` (switch), `ip mtu 1400` (L3), `ip tcp adjust-mss 1360`.

#### LACP

- Giao thức thương lượng gộp nhiều link vật lý thành 1 link logic (EtherChannel/bond) — chi tiết cơ chế, mode active/passive, điều kiện và load balancing: xem **Layer 2 — EtherChannel & LACP** và **Bond Interface** ở trên.

---
## PHẦN 4: MÔ HÌNH TCP/IP

> Mô hình TCP/IP ra đời **trước** mô hình OSI và là nền tảng thực tế của Internet ngày nay; OSI chủ yếu là **mô hình tham chiếu** để mô tả, giảng dạy và troubleshoot. TCP/IP có **4 tầng** (một số tài liệu tách tầng cuối thành 2 → mô hình 5 tầng).

![[Pasted image 20261007215049.png]]

### 4 tầng của TCP/IP 
- **Application Layer**: gộp **Layer 7 + 6 + 5** của OSI — ứng dụng tự lo định dạng dữ liệu, mã hoá (thư viện TLS) và quản lý phiên (cookie, session ID). Giao thức: HTTP, DNS, SSH, SMTP, DHCP, SNMP...
- **Transport Layer**: tương ứng **Layer 4** — TCP, UDP, QUIC (QUIC chạy trên UDP nhưng tự làm nhiệm vụ transport).
- **Internet Layer** (Network Layer): tương ứng **Layer 3** — IPv4, IPv6, ICMP, các giao thức định tuyến.
- **Network Access Layer** (Link Layer): gộp **Layer 2 + 1** — vì công nghệ vật lý và khung dữ liệu luôn đi kèm nhau theo từng chuẩn (Ethernet định nghĩa cả frame lẫn tín hiệu, Wi-Fi cũng vậy).

### Bảng đối chiếu OSI vs TCP/IP

| OSI (7 tầng)    | TCP/IP (4 tầng) | PDU                | Ví dụ giao thức/công nghệ            |
|--------------- |--------------- |------------------ |------------------------------------ |
| 7. Application  | Application     | Data               | HTTP, DNS, SSH, FTP, SMTP, SNMP      |
| 6. Presentation | Application     | Data               | TLS/SSL, MPEG, JSON                  |
| 5. Session      | Application     | Data               | NetBIOS, PPTP, RPC                   |
| 4. Transport    | Transport       | Segment / Datagram | TCP, UDP, QUIC, SCTP                 |
| 3. Network      | Internet        | Packet             | IPv4/IPv6, ICMP, OSPF, BGP, IPsec    |
| 2. Data Link    | Network Access  | Frame              | Ethernet, ARP, VLAN, STP, Wi-Fi, PPP |
| 1. Physical     | Network Access  | Bit                | Cáp đồng, cáp quang, sóng vô tuyến   |

### So sánh nhanh OSI vs TCP/IP
- **Nguồn gốc**: OSI do ISO xây dựng như 1 chuẩn lý thuyết; TCP/IP phát triển từ ARPANET, **giao thức có trước rồi mới mô hình hoá** → sát thực tế hơn.
- **Tách tầng**: OSI tách rõ Session/Presentation; TCP/IP gộp vào Application.
- **Vì sao OSI vẫn được học**: cung cấp khung tư duy **chi tiết, chuẩn hoá** để khoanh vùng sự cố (cáp L1 → MAC/VLAN L2 → IP/route L3 → port/firewall L4 → ứng dụng L7) và là "ngôn ngữ chung" khi nói về thiết bị (switch L2, L3 switch, LB L7) — lý do tài liệu này tổ chức theo OSI.

---
## PHẦN 5: PHỤ LỤC

### Bảng port number phổ biến

| Port | Giao thức | Transport |
|---|---|---|
| 20 / 21 | FTP (data / control) | TCP |
| 22 | SSH / SFTP / SCP | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP (server ↔ server) | TCP |
| 53 | DNS | UDP / TCP |
| 67 / 68 | DHCP (server / client) | UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 110 / 995 | POP3 / POP3S | TCP |
| 123 | NTP | UDP |
| 143 / 993 | IMAP / IMAPS | TCP |
| 161 / 162 | SNMP (query / trap) | UDP |
| 179 | BGP | TCP |
| 389 / 636 | LDAP / LDAPS | TCP |
| 443 | HTTPS (HTTP/3 dùng UDP 443) | TCP / UDP |
| 445 | SMB | TCP |
| 500 / 4500 | IKE / IPsec NAT-T | UDP |
| 514 | Syslog | UDP |
| 520 | RIP | UDP |
| 587 | SMTP submission (client gửi mail) | TCP |
| 830 | NETCONF over SSH | TCP |
| 853 | DNS over TLS | TCP |
| 3389 | RDP | TCP |
| 5246 / 5247 | CAPWAP (control / data) | UDP |

- IP protocol number (không phải port): ICMP **1**, TCP **6**, UDP **17**, GRE **47**, ESP **50**, AH **51**, EIGRP **88**, OSPF **89**, VRRP **112**.

---
### Bảng CIDR ↔ Subnet Mask ↔ Wildcard

| CIDR | Subnet Mask | Wildcard | Số host khả dụng |
|---|---|---|---|
| /16 | 255.255.0.0 | 0.0.255.255 | 65.534 |
| /20 | 255.255.240.0 | 0.0.15.255 | 4.094 |
| /21 | 255.255.248.0 | 0.0.7.255 | 2.046 |
| /22 | 255.255.252.0 | 0.0.3.255 | 1.022 |
| /23 | 255.255.254.0 | 0.0.1.255 | 510 |
| /24 | 255.255.255.0 | 0.0.0.255 | 254 |
| /25 | 255.255.255.128 | 0.0.0.127 | 126 |
| /26 | 255.255.255.192 | 0.0.0.63 | 62 |
| /27 | 255.255.255.224 | 0.0.0.31 | 30 |
| /28 | 255.255.255.240 | 0.0.0.15 | 14 |
| /29 | 255.255.255.248 | 0.0.0.7 | 6 |
| /30 | 255.255.255.252 | 0.0.0.3 | 2 (link point-to-point) |
| /31 | 255.255.255.254 | 0.0.0.1 | 2 (point-to-point, RFC 3021) |
| /32 | 255.255.255.255 | 0.0.0.0 | 1 (host route, loopback) |
