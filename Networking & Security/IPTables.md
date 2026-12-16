# IPTables

IPTables là một công cụ firewall được tích hợp trong nhân Linux, dùng để kiểm soát và lọc lưu lượng mạng dựa trên các quy tắc do người dùng thiết lập.

Về cơ bản, iptables được xây dựng dựa trên 3 thành phần chính đó là: `table`, `chain` và `target`.

Nó có các **chain** (chuỗi), nằm trong các **table** (bảng), và mỗi packet đi qua máy sẽ được xử lý theo các chain nhất định.

---
### Thành phần.

`Iptables` firewall sử dụng các tables để sắp xếp các quy tắc của nó. Các tables này phân loại các quy tắc theo loại quyết định mà chúng được sử dụng để thực hiện:

- **Filter Table** - quyết định việc một gói tin có được đi đến đích dự kiến hay từ chối yêu cầu của gói tin.

- **NAT Table** - Để dùng các rules về NAT(Network Address Translation), NAT Table sẽ có trách nhiệm chỉnh sửa source (IP nguồn) hoặc destination (IP đích) của gói tin khi thực hiện cơ chế NAT.

- **Mangle Table** - chỉnh sửa header của gói tin, giá trị của các trường TTL, MTU, Type of Service.

- **Raw Table** - IPtables là một stateful firewall với các gói tin được kiểm tra liên quan đến trạng thái(state).

- **Security Table** - thiết lập các chính sách bảo mật.


![[Pasted image 20260317213832.png]]

---
## Cách hoạt động

Mỗi **iptables table** sẽ được gắn thêm các `chain`. Việc gắn thêm `chain` vào table cho phép xử lý gói tin ở những giai đoạn khác nhau, quyết định việc xử lý gói tin khi nào.

IPTables hoạt động theo mô hình Netfilter của Linux và xử lý lưu lượng qua các **chain (chuỗi quy tắc)**:

- **INPUT:** Xử lý lưu lượng đến máy chủ.
    
- **FORWARD:** Xử lý lưu lượng được chuyển tiếp qua máy chủ (như router).
    
- **OUTPUT:** Xử lý lưu lượng rời khỏi máy chủ.
    
- **PREROUTING:** Áp dụng NAT trước khi định tuyến.
    
- **POSTROUTING:** Áp dụng NAT sau khi định tuyến.

Dưới đây là 5 chain quan trọng (3 chain mặc định phổ biến nhất được in **đậm**):

| Chain       | Mục đích                                                         | Khi nào được áp dụng                                           |
| ----------- | ---------------------------------------------------------------- | -------------------------------------------------------------- |
| **INPUT**   | Xử lý các packet **đi vào chính máy này**                        | Ví dụ: Kali SSH tới Ubuntu → packet vào INPUT chain của Ubuntu |
| **OUTPUT**  | Xử lý các packet **máy này gửi đi**                              | Ví dụ: Ubuntu ping Google.com                                  |
| **FORWARD** | Dùng khi packet **được định tuyến qua máy này** (máy làm router) | Ví dụ: Kali → Ubuntu → Server khác                             |
| PREROUTING  | Dùng để thay đổi đích packet **trước khi** định tuyến            | Dùng cho NAT, DNAT                                             |
| POSTROUTING | Thay đổi địa chỉ nguồn **sau khi** routing                       | Dùng cho SNAT (ví dụ: chia sẻ mạng)                            |

> ✅ Trong hầu hết các trường hợp sử dụng Suricata hoặc làm firewall đơn giản, bạn chỉ cần quan tâm đến: **INPUT**, **OUTPUT**, và **FORWARD**.

![[Pasted image 20260317213846.png]]

**Target** hiểu đơn giản là các hành động áp dụng cho các gói tin. Đối với những gói tin đúng theo rule mà chúng ta đặt ra thì các hành động có thể thực hiện được đó là:

**Các loại target khác nhau của iptables**

| Target   | Ý nghĩa                                                                  |
| -------- | ------------------------------------------------------------------------ |
| `ACCEPT` | Chấp nhận gói tin, cho phép gói tin đi vào hệ thống.                     |
| `DROP`   | Loại bỏ gói tin, xem như chúng chưa tồn tại.                             |
| `REJECT` | Loại bỏ gói tin nhưng trả lời lại bằng một gói tin khác (send feedback). |
| `LOG`    | Chấp nhận gói tin nhưng có ghi lại log (không ảnh hưởng đến xử lý tiếp). |

---
## Lấy ví dụ luồng hoạt động

- Giả sử máy **Kali linux** gửi gói tin tới **Ubuntu server**

```
          Kali
            |
          (packet)
            ↓
      [eth1 trên Ubuntu]
            ↓
        PREROUTING (→ DNAT nếu cần)
            ↓
        ROUTING Decision
            ↓
      Nếu packet → chính Ubuntu:
            ↓
          INPUT
            ↓
        Ứng dụng (ví dụ sshd, nginx)
```

- **Ubuntu làm trung gian như 1 router để chuyển tiếp gói tin qua cổng khác**

```
Ứng dụng nội bộ (sshd, nginx, ...) 
        ↓
     OUTPUT chain     ← bạn có thể lọc/block tại đây
        ↓
   ROUTING Decision   ← xác định sẽ gửi ra cổng nào
        ↓
   POSTROUTING chain  ← có thể thay đổi địa chỉ nguồn (SNAT, masquerade)
        ↓
    Gửi ra eth1 (ra ngoài)
```

- **Ubuntu phản hồi lại yêu cầu của kali**

```
Nếu Ubuntu gửi response lại:
            ↑
        OUTPUT
            ↑
     POSTROUTING (→ SNAT nếu cần)
            ↑
      [ra mạng qua eth1]
```

---
## Ứng dụng

- Chặn truy cập trái phép vào hệ thống.
    
- Thiết lập firewall bảo vệ máy chủ và mạng.
    
- Chuyển hướng lưu lượng (NAT, Port Forwarding).
    
- Giới hạn băng thông và quản lý QoS.

---
## Điểm mạnh

✅ Được tích hợp sẵn trên Linux, không cần cài đặt thêm.  
✅ Hiệu suất cao vì hoạt động ở mức kernel.  
✅ Linh hoạt, có thể kết hợp với nhiều công cụ bảo mật khác.

## Điểm yếu

❌ Cấu hình phức tạp, khó nhớ cú pháp.  
❌ Không có giao diện đồ họa, phải dùng dòng lệnh.  
❌ Khó quản lý khi có nhiều quy tắc firewall.

---
# Netfilter

**Netfilter** là một framework trong **kernel Linux**, cho phép thao tác với các gói tin (packets) mạng khi chúng đi qua hệ thống. Nó giống như "lõi xử lý" cho các tác vụ như:

- Lọc gói tin (packet filtering)
    
- Chuyển tiếp NAT (Network Address Translation)
    
- Ghi log gói tin
    
- Block, cho phép hoặc chỉnh sửa gói tin đang đi qua

> 🧩 Netfilter hoạt động **trong nhân (kernel)** chứ không phải ở không gian người dùng (user space).

- Mỗi khi một **gói tin đi qua máy tính**, nó sẽ **đi qua các điểm kiểm tra (gọi là hooks)**.
    
- Tại **mỗi điểm này**, Netfilter cho phép bạn gắn vào **các hàm xử lý (callback function)**.
    
- Khi gói tin đi đến một điểm hook, hàm của bạn sẽ được gọi để **kiểm tra hoặc xử lý gói đó** (ví dụ: cho phép, chặn, chỉnh sửa, chuyển hướng...).

---
## Ví dụ minh họa (dễ hình dung)

Hãy tưởng tượng bạn đang canh cổng một tòa nhà:

- Gói tin là **người khách** đi vào tòa nhà
    
- Netfilter là **những trạm bảo vệ đặt ở từng cửa**
    
- Hooks là **vị trí cụ thể** như: cổng chính, hành lang, cửa phòng...
    
- Callback là **các bảo vệ bạn gắn vào mỗi trạm** để kiểm tra khách

> Khi người khách (gói tin) đi đến trạm nào, bảo vệ ở đó (callback function) sẽ được gọi để quyết định: cho vào, chặn lại, đổi hướng đi khác, hay ghi sổ log...

---
## Netfilter liên quan tới iptables như thế nào?

**iptables là công cụ tương tác với Netfilter.** Chúng hoạt động bằng cách tương tác với các hooks trong network stack của Linux kernel. Nói dễ hiểu:

- **Netfilter** là **“bộ máy”** xử lý packet trong kernel
    
- **iptables** là **“công cụ dòng lệnh”** dùng để cấu hình cho Netfilter

Có thể nói rằng, iptables chịu trách nhiệm giao tiếp với người dùng và sau đó đẩy các luật của người dùng vào cho Netfiler xử lí.


> Bạn không cấu hình Netfilter trực tiếp, mà dùng `iptables` (hoặc các công cụ mới như `nftables`) để đưa **luật (rules)** vào Netfilter hoạt động.

| Công cụ     | Mục đích                      | Tình trạng                        |
| ----------- | ----------------------------- | --------------------------------- |
| `iptables`  | Cấu hình Netfilter cho IPv4   | Rất phổ biến                      |
| `ip6tables` | Dành cho IPv6                 | Bổ sung cho iptables              |
| `nftables`  | Công cụ mới thay thế iptables | Khuyến khích dùng từ kernel 3.13+ |

Các **chains** trong **iptables**: PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING. Mỗi chain trong iptables tương ứng với các Netfilter hook mà chúng liên kết đến.

![[Pasted image 20260317213853.png]]

---
## Luồng xử lý packet trong Netfilter

Netfilter có 5 điểm hook chính mà gói tin có thể đi qua (5 chương trình có thể đăng ký).

Khi các gói tin đi qua stack, chúng sẽ kích hoạt các kernel modules đã đăng ký với các hook này. Các hooks mà một gói sẽ kích hoạt phụ thuộc vào việc gói đến hay đi, điểm đến của gói và liệu gói có bị loại bỏ hoặc bị từ chối tại điểm trước đó hay không.

| Hook                                   | Được gọi lúc                                                                          | Mục đích chính           |
| -------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------ |
| **PREROUTING** (NF_INET_PRE_ROUTING)   | Gói vừa vào máy, trước khi định tuyến                                                 | DNAT, kiểm tra đầu vào   |
| **INPUT** (NF_INET_LOCAL_IN)           | Gói gửi tới chính máy đó (Sau các quyết định định tuyến)                              | Kiểm tra gói gửi cho máy |
| **FORWARD** (NF_INET_FORWARD)          | Gói đi qua máy (router) tới máy khác                                                  | Dùng khi máy là router   |
| **OUTPUT** (NF_INET_LOCAL_OUT)         | Gói được máy tạo ra (Khi gói tin đi ra ngoài)                                         | Kiểm tra gói outbound    |
| **POSTROUTING** (NF_INET_POST_ROUTING) | Sau khi đã quyết định gửi gói đi đâu và ngay trước khi được gửi đi trên đường truyền. | SNAT, chỉnh sửa sau cùng |

![[Pasted image 20260317213900.png]]


![[Pasted image 20260317213907.png]]


Sau khi các hàm trả về đã hoàn thành việc xử lý của chúng với gói tin, chúng phải trả về (đưa ra) các quyết định DROP hay ACCEPT gói tin, các quyết định này được định nghĩa sẵn trong Netfilter dưới các code như sau:

**Các mã trả về của các hàm Netfilter callback**

| Mã trả về   | Ý nghĩa                                                            |
| ----------- | ------------------------------------------------------------------ |
| `NF_DROP`   | Hủy gói tin.                                                       |
| `NF_ACCEPT` | Giữ gói tin, và thực thi tiếp các hooks còn lại.                   |
| `NF_STOLEN` | Tạm quên gói tin, nhưng vẫn giữ gói tin trong resource của kernel. |
| `NF_QUEUE`  | Đưa gói tin vào hàng đợi.                                          |
| `NF_REPEAT` | Gọi hàm trả về này thêm lần nữa.                                   |
| `NF_STOP`   | Giữ gói tin, bỏ qua các hooks còn lại. *(Không rõ tên mã cụ thể)*  |

---
# Commands with Iptables

## Cấu trúc lệnh

```bash
sudo iptables [-t table] [COMMAND] [CHAIN] [condition] -j [TARGET]
```

```bash
$ sudo iptables <action with chains/rules> -t <table> -p <protocol> -i <input interface> -o <output interface> -s <IP source> -d <IP destination> 
--sport <source port no.> --dport <destination port no.> -j <target>
```

- `-t table`: Bảng cần thao tác (`filter`, `nat`, `mangle`, ...)
    
- `COMMAND`: `-A`, `-I`, `-D`, `-L`, ...
    
- `CHAIN`: INPUT, OUTPUT, FORWARD, PREROUTING, POSTROUTING
    
- `condition`: điều kiện lọc (protocol, port, IP, interface, ...)
    
- `-j TARGET`: hành động xử lý (ACCEPT, DROP, LOG, REJECT...)


| Thao tác            | Lệnh chính                              |
| ------------------- | --------------------------------------- |
| Xem luật            | `iptables -L -v -n`                     |
| Thêm luật           | `iptables -A [CHAIN] ... -j [TARGET]`   |
| Chèn luật đầu       | `iptables -I [CHAIN] [số thứ tự] ...`   |
| Xóa luật            | `iptables -D [CHAIN] ...`               |
| Reset toàn bộ luật  | `iptables -F`                           |
| Ghi log             | `iptables -A [CHAIN] -j LOG`            |
| Lưu luật sau reboot | `iptables-save` + `iptables-persistent` |

---
## Xem luật iptables hiện tại

```bash
sudo iptables -L -v -n --line-numbers
```

- `-L`: liệt kê tất cả các rule
    
- `-v`: chi tiết hơn
    
- `-n`: không phân giải DNS/IP để hiển thị nhanh
	
- `--line-numbers`: số thứ tự rules

---
## Thêm luật mới (append)

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

✅ Cho phép SSH (port 22) đi vào máy (INPUT)

---
## Chèn luật ở đầu chuỗi (insert)

```bash
sudo iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT
```

✅ Cho phép HTTP, chèn vào **vị trí đầu tiên** của chain INPUT

---
## Xóa luật

- **Xóa bằng chỉ số**:

```bash
sudo iptables -D INPUT 1
```

- **Xóa bằng nội dung giống hệt**:

```bash
sudo iptables -D INPUT -p tcp --dport 22 -j ACCEPT
```

---
## Reset tất cả luật về mặc định

- **Xóa sạch toàn bộ các rule đang áp dụng (cẩn thận khi dùng!)**

```bash
sudo iptables -F
```

- **Xóa các chuỗi tùy chỉnh**

```shell
sudo iptables -X
```

- Lệnh này **xóa toàn bộ rule NAT** đang có, thường dùng **trước khi viết lại NAT mới từ đầu** để tránh xung đột.

```shell
sudo iptables -t nat -F
```

---
## Chain thường gặp (mặc định ở bảng `filter`)

|Chain|Mục đích|
|---|---|
|INPUT|Xử lý gói tin gửi tới máy bạn|
|OUTPUT|Gói tin do máy bạn gửi ra|
|FORWARD|Gói đi qua máy bạn (dùng như router)|

---
## Bảng phổ biến

| Bảng     | Dùng để làm gì                           |
| -------- | ---------------------------------------- |
| `filter` | Lọc gói tin (mặc định)                   |
| `nat`    | Network Address Translation (DNAT/SNAT)  |
| `mangle` | Chỉnh sửa header gói tin (TTL, QoS, ...) |
| `raw`    | Bỏ qua conntrack (ít dùng)               |

---
## Lưu luật iptables

Luật iptables **sẽ bị mất khi khởi động lại**, nên bạn cần lưu lại:

1. **Cách 1: Dùng `iptables-save` và `iptables-restore` thủ công**

- Trên Ubuntu/Debian:

```bash
sudo iptables-save > /etc/iptables/rules.v4
```

```bash
sudo /sbin/iptables-save
```

2. **Cách 1: Sử dụng `iptables-persistent` (cách đơn giản và phổ biến)**

```bash
sudo apt install iptables-persistent

sudo netfilter-persistent save
```

---
## Các ví dụ thực tế thường dùng

### Chặn tất cả ping vào máy

```bash
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

### Chặn toàn bộ truy cập ngoài trừ SSH và HTTP

```bash
sudo iptables -P INPUT DROP
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT  # Cho phép localhost
```

### Ghi log các gói bị chặn

```bash
# ví dụ đây là rule chỉ cho phép tối đa 10 gói TCP trên 1s

# Nếu vượt quá, thì log
sudo iptables -A INPUT -j LOG --log-prefix "IPTABLES-DROP: " --log-level 4
```

### Xem log ở đâu?

- Trên Ubuntu:

```shell
sudo tail -f /var/log/syslog
```

---
## Quy trình thiết lập từ đầu các lệnh để triển khai mô hình (Suricata + Iptables)

### Xóa tất cả các rules hiện tại

Xóa tất cả các quy tắc `iptables` hiện có để tránh xung đột.

```shell
sudo iptables -F 
sudo iptables -t nat -F 
sudo iptables -X
```

### Chính sách mặc định

Đặt chính sách mặc định là `ACCEPT` cho cả ba chuỗi `INPUT`, `FORWARD`, `OUTPUT`, để đảm bảo không vô tình chặn lưu lượng trong quá trình cấu hình.

```shell
sudo iptables -P INPUT ACCEPT 
sudo iptables -P FORWARD ACCEPT 
sudo iptables -P OUTPUT ACCEPT
```

### Cho phép lưu lượng nội bộ

Cho phép tất cả lưu lượng trên giao diện loopback (lo). Điều này cần thiết cho nhiều ứng dụng hệ thống giao tiếp nội bộ.

```shell
sudo iptables -A INPUT -i lo -j ACCEPT 
sudo iptables -A OUTPUT -o lo -j ACCEPT
```

### Cho phép các kết nối đã thiết lập

Cho phép tất cả các gói tin thuộc kết nối đã thiết lập `ESTABLISHED` hoặc kết nối liên quan `RELATED`. Điều này giúp giữ các kết nối hiện tại không bị ngắt.

```shell
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT 
sudo iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEP
```

### Chuyển tất cả lưu lượng đi qua FORWARD chain đến NFQUEUE

Đây là quy tắc quan trọng nhất! Nó chuyển tất cả gói tin trong chuỗi FORWARD (gói tin đi qua máy gateway) đến NFQUEUE số 0 để Suricata kiểm tra. Tùy chọn --queue-bypass cho phép gói tin đi qua nếu Suricata quá tải/lỗi, tránh làm tê liệt mạng.

```shell
sudo iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass
```

### Cho phép chuyển lưu lượng giữa hai mạng

Đảm bảo lưu lượng có thể đi lại giữa hai mạng con (thông qua 2 interfaces)

```shell
sudo iptables -A FORWARD -s 192.168.72.0/24 -d 192.168.5.0/24 -j ACCEPT sudo iptables -A FORWARD -s 192.168.5.0/24 -d 192.168.72.0/24 -j ACCEPT
```
### Lưu cấu hình

```shell
sudo apt install iptables-persistent -y 
sudo netfilter-persistent save
```