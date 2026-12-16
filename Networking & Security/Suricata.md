## Khái niệm

- **Suricata** là một công cụ phát hiện và ngăn chặn xâm nhập mạng (IDS/IPS) mã nguồn mở và hiệu suất cao, được phát triển bởi Open Information Security Foundation (OISF). Nó có thể phân tích lưu lượng mạng theo thời gian thực, nhận diện các mẫu tấn công và thực hiện hành động bảo vệ hệ thống.
	
- **Suricata** sử dụng một tập luật phát hiện (**ruleset**) từ các nguồn bên ngoài (như Emerging Threats) để giám sát lưu lượng mạng và phát hiện các hành vi bất thường hoặc tấn công. 
	
- Công cụ có thể hoạt động ở cả chế độ giám sát (IDS) và chế độ ngăn chặn (IPS).

---
## **Cách hoạt động:**

- **Chế độ IDS (Intrusion Detection System):** Chỉ giám sát lưu lượng mạng và ghi nhận các hành vi đáng ngờ mà không can thiệp.
    
- **Chế độ IPS (Intrusion Prevention System):** Không chỉ phát hiện mà còn có thể ngăn chặn lưu lượng đáng ngờ.
    
- **Deep Packet Inspection (DPI):** Phân tích sâu nội dung gói tin để phát hiện các mẫu tấn công phức tạp, mã độc, hoặc hành vi bất thường.
    
- **Multi-Threading:** Khả năng xử lý lưu lượng mạng lớn bằng cách tận dụng nhiều luồng xử lý song song, phù hợp cho các hệ thống mạng quy mô lớn.

---
## Quy trình giám sát và bảo vệ hệ thống theo thời gian thực. 

1. **Client gửi traffic đến Server.** 

- **Ví dụ**: `Kali` thực hiện **scan SYN** lên IP của `Ubuntun server`:

```shell
nmap -sS 192.168.72.128
```

- **Kết quả**: Packet từ `Kali` được gửi qua network → đến **interface eth1** của `Ubuntu server`  (`192.168.72.128`).

---
2. **Suricata đóng vai trò là một gateway rồi xử lý packet khi đến.** 

| Quy trình Suricata hoạt động | Mô tả chi tiết                                                                                                      |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **1. Capture**               | Suricata "sniff" toàn bộ traffic đi vào eth1.                                                                       |
| **2. Decode**                | Packet sẽ được giải mã ra lớp 2 (Ethernet), lớp 3 (IP), lớp 4 (TCP/UDP) và dữ liệu application (HTTP, SSH, TLS...). |
| **3. Detection Engine**      | So sánh nội dung packet với tất cả các rule đã cài (ví dụ: SYN scan detection rule).                                |
| **4. Alert**                 | Nếu có packet khớp rule, Suricata sẽ **tạo cảnh báo** (alert event).                                                |
| **5. Logging**               | Ghi lại thông tin vào file log hoặc gửi ra syslog, Elasticsearch,... tùy config.                                    |

---
3. **File và kết quả Suricata tạo ra**. 

Khi có alert, Suricata sẽ sinh ra **các file sau**:

| File              | Mục đích                                                                | Vị trí mặc định                            |
| :---------------- | :---------------------------------------------------------------------- | :----------------------------------------- |
| `eve.json`        | File JSON ghi tất cả event: alert, flow, DNS, HTTP, TLS,...             | `/var/log/suricata/eve.json`               |
| `fast.log`        | File text ghi nhanh cảnh báo (ngắn gọn, dễ đọc)                         | `/var/log/suricata/fast.log`               |
| `stats.log`       | Thống kê về số lượng packet, alert, drop packet...                      | `/var/log/suricata/stats.log`              |
| `alerts.log` (cũ) | Nếu cấu hình thêm (hoặc với Suricata cũ hơn), ghi cảnh báo dạng riêng   | `/var/log/suricata/alerts.log`             |
| `pcap` (tùy chọn) | Ghi toàn bộ traffic raw thành file pcap để phân tích lại bằng Wireshark | `/var/log/suricata/` (nếu bật option pcap) |

Ví dụ dòng trong `fast.log`:

```shell
04/29/2025-15:31:22.345678 [**] [1:2010937:3] ET SCAN Nmap Synchronous Scan [**] [Classification: Attempted Information Leak] [Priority: 2] {TCP} 192.168.72.100:42321 -> 192.168.72.128:22
```

**Giải thích:**

- **ET SCAN Nmap Synchronous Scan** → Phát hiện Kali scan SYN.
    
- **192.168.72.100:42321** → `Kali` `IP:Port` nguồn.
    
- **192.168.72.128:22** → `Ubuntu` `IP:Port` đích.

**Giao diện xịn:**

- **Kibana + Elasticsearch**: Gửi `eve.json` vào để phân tích.
    
- **Suricata-Update**: tự động cập nhật rule mới nhất.

---
4. **Script tự động phân tích log và trích xuất địa chỉ IP đáng ngờ (Xử lý thêm với IPS).** 

	Một đoạn mã tự động được thiết lập để theo dõi file log, phân tích nội dung và xác định các địa chỉ IP có dấu hiệu tấn công. 

5. **Script sử dụng IPTables để chặn IP nguy hiểm.**

	Ngay sau khi phát hiện, script thực thi lệnh IPTables nhằm chặn địa chỉ IP tương ứng, ngăn không cho tiếp tục truy cập hệ thống. 

6. **Hệ thống được bảo vệ liên tục theo thời gian thực.** 

	Nhờ cơ chế phát hiện – phản ứng tự động này, hệ thống duy trì khả năng phòng thủ linh hoạt trước các cuộc tấn công mạng.

---
**Ứng dụng:**

- Giám sát an ninh mạng doanh nghiệp.
    
- Phát hiện và ngăn chặn các cuộc tấn công DDoS, malware, exploit.
    
- Kiểm tra lưu lượng HTTP, TLS, DNS, FTP, SSH để tìm hoạt động bất thường.

---
**Điểm mạnh**

✅ Hỗ trợ multi-threading, hiệu suất cao.  
✅ Hỗ trợ phát hiện mối đe dọa dựa trên chữ ký (signature-based) và hành vi (behavior-based).  
✅ Hỗ trợ JSON logging, dễ tích hợp với ELK Stack.  
✅ Hỗ trợ kiểm tra lưu lượng TLS và HTTP chi tiết.

**Điểm yếu**
❌ Cần nhiều tài nguyên phần cứng hơn Snort.  
❌ Định nghĩa quy tắc và tối ưu hóa có thể phức tạp.  
❌ Chưa hỗ trợ tốt hệ thống Windows.

**Lưu ý**

- Để Suricata phát hiện được nhiều dạng tấn công, bạn nên dùng thêm ruleset như:
    
    - **Emerging Threats Open** (free)
        
    - **Proofpoint ET Pro** (trả phí, cực mạnh)
        
- Bạn có thể tự **viết rule** nếu muốn phát hiện tấn công custom.
    
- Khi chạy IPS, cần kiểm tra kỹ kẻo chặn nhầm traffic hợp lệ.

---
## Mối quan hệ giữa Suricata và Iptables và Suricata - IDS/IPS

**Iptables**: 
- Lọc gói tin dựa trên các quy tắc (rules) đơn giản như địa chỉ IP, port, giao thức.
	
- Chặn IP, port, giao thức cụ thể.
	
- NAT, forwarding, rate limiting.

**Suricata:** 
- Phân tích nội dung sâu trong gói tin (**Deep Packet Inspection**), dùng **luật (rules)** để phát hiện các mẫu tấn công phức tạp.
	
- Ghi log, cảnh báo hoặc chặn (nếu ở chế độ IPS).
	
- Phân tích lưu lượng mạng để phát hiện dấu hiệu bị khai thác hoặc tấn công.

| Tình huống                                                           | Iptables              | Suricata                    |
| -------------------------------------------------------------------- | --------------------- | --------------------------- |
| Chặn toàn bộ lưu lượng từ 1 IP lạ                                    | ✅ Rất hiệu quả        | ❌ Không tối ưu              |
| Phát hiện và ngăn chặn tấn công kiểu brute-force hay malware traffic | ❌ Không đủ thông minh | ✅ Rất phù hợp               |
| Giới hạn số lượng kết nối mỗi giây                                   | ✅ Có thể làm tốt      | ❌ Không phải mục tiêu chính |
| Phân tích nội dung HTTP để phát hiện tấn công web                    | ❌ Không thể           | ✅ Rất giỏi                  |

**iptables** và **Suricata** đều có khả năng **ngăn chặn gói tin xâm nhập**, nhưng chúng phục vụ **những mục đích khác nhau**, **bổ sung cho nhau** chứ không thay thế hoàn toàn được.

### **Quy trình hoạt động**

1. **Server Ubuntu nhận traffic từ máy tấn công.**

2. **iptables hoạt động ở cấp độ kernel, là lớp bảo vệ đầu tiên. Nó sẽ so sánh gói tin với các rule đã định nghĩa:**

- Chặn IP nằm trong blacklist
    
- Chặn port không cho phép (ví dụ: 23/Telnet)
    
- Chặn kết nối từ quốc gia/vùng không mong muốn
    
- Giới hạn số lượng kết nối, SYN flood, ...
	
	**➡ Nếu gói tin bị nghi ngờ → DROP luôn tại đây**  
	**➡ Nếu gói tin được phép → chuyển tiếp xuống tầng user-space**


3. **Gói tin được chuyển cho Suricata** 

- **Suricata**, chạy ở chế độ **IPS (Inline)** hoặc **IDS (Sniffing)**, sẽ **phân tích sâu hơn**:
    
    - Kiểm tra payload của HTTP, DNS, SSH, SMTP...
        
    - So sánh với bộ **luật phát hiện tấn công (rules)**: như Emerging Threats hoặc viết rule riêng
        
    - Phát hiện các dạng tấn công ẩn: XSS, SQL Injection, Exploits...
        
- **➡ Nếu Suricata phát hiện tấn công**:
	
	- Nếu là **IDS** → Ghi log + Cảnh báo (nhưng không chặn)
	    
	- Nếu là **IPS** → Chặn gói tin lại ngay lập tức


4. Nếu cả **iptables** và **Suricata** đều không chặn → gói tin đi tiếp đến đích cuối (ứng dụng).


```
[ Internet ]
     ↓
[ Iptables (Firewall) ]
     ↓ (nếu pass)
[ Suricata (IDS/IPS - Phân tích sâu) ]
     ↓ (nếu không bị chặn)
[ Web Server / App / Database ]
```

---
# Triển khai mô phỏng

## Mô hình mạng Suricata + ELK 

1️⃣ **Kali Linux (Attacker)**

- **Mạng:** `192.168.1.0/24`
    
- **Vai trò:** Tạo traffic tấn công (nmap, metasploit, bruteforce, v.v.)

2️⃣ **Ubuntu Victim (Bị tấn công)**

- **Mạng:** `192.168.2.0/24`
    
- **Vai trò:** Máy chủ giả lập dịch vụ (nginx, SSH, v.v.)

3️⃣ **Ubuntu Server (Giám sát & Phân tích)**

- **NIC 1 (`eth0`)**: Kết nối với Kali (`192.168.1.0/24`)
    
- **NIC 2 (`eth1`)**: Kết nối với Victim (`192.168.2.0/24`)
    
- **NIC 3 (`eth2`)**: NAT ra Internet (tùy chọn, để cập nhật hoặc gửi log ra ngoài)

---
## Cấu hình card mạng

| Chế độ mạng   | Truy cập Internet | Kết nối với Host | Kết nối giữa các VM |
| ------------- | ----------------- | ---------------- | ------------------- |
| **NAT**       | ✅ Có              | ❌ Không          | ❌ Không             |
| **Host-Only** | ❌ Không           | ✅ Có             | ✅ Có                |

Nếu bạn cần cả truy cập internet và kết nối với host, hãy cân nhắc **Bridged Adapter** hoặc thêm cả hai card mạng (NAT + Host-Only) cho máy ảo.

---
### Card mạng NAT

**Chức năng:**

- Máy ảo có thể truy cập internet nhưng không thể nhận kết nối từ máy bên ngoài (bao gồm cả máy chủ host).
    
- VirtualBox hoặc VMware sẽ đóng vai trò làm bộ định tuyến (router) và cấp một địa chỉ IP riêng cho máy ảo, thường theo dải **10.x.x.x** hoặc **192.168.x.x**.

**Ưu điểm:**  
✔ Dễ cấu hình, không cần thiết lập gì thêm.  
✔ Máy ảo có thể truy cập internet ngay lập tức.  
✔ Bảo mật tốt vì không cho phép kết nối từ bên ngoài vào máy ảo.

**Nhược điểm:**  
❌ Máy chủ host không thể kết nối trực tiếp đến máy ảo.  
❌ Các máy ảo khác trong cùng hệ thống cũng không thể liên lạc với nhau.

**Khi nào sử dụng?**

- Khi bạn cần truy cập internet từ máy ảo nhưng không cần kết nối từ bên ngoài.
    
- Khi bạn muốn bảo vệ máy ảo khỏi các kết nối không mong muốn.

---
### Card mạng Host-Only

**Chức năng:**

- Tạo một mạng nội bộ giữa máy chủ host và máy ảo mà không có kết nối ra internet.
    
- VirtualBox hoặc VMware sẽ tạo một card mạng ảo (vNIC) trên máy chủ host, và máy ảo sẽ kết nối với card mạng này.

**Ưu điểm:**  
✔ Máy chủ host có thể kết nối trực tiếp với máy ảo.  
✔ Các máy ảo trong cùng chế độ **Host-Only** có thể liên lạc với nhau.  
✔ Phù hợp để thiết lập mạng nội bộ hoặc môi trường thử nghiệm.

**Nhược điểm:**  
❌ Máy ảo không thể truy cập internet trừ khi có một card mạng khác cấu hình thêm.

**Khi nào sử dụng?**

- Khi bạn muốn kết nối giữa máy chủ host và máy ảo để kiểm tra dịch vụ (ví dụ: web server, database server).
    
- Khi cần thiết lập một môi trường mạng nội bộ giữa nhiều máy ảo.

---
## 📦 **Quy trình xử lý log (Workflow)**

1. **Suricata**
    
    - Sniff traffic giữa `eth0` và `eth1`
        
    - Sinh log tại: `/var/log/suricata/eve.json`
        
2. **Logstash**
    
    - Đọc file `eve.json`
        
    - Parse log → định dạng chuẩn
        
    - Gửi đến **Elasticsearch**
        
3. **Elasticsearch**
    
    - Lưu trữ và lập chỉ mục (index) log
        
4. **Kibana**
    
    - Truy cập tại: `http://<server_ip>:5601`
        
    - Hiển thị log, tạo dashboard theo thời gian thực

---
## 🔁 **Tình huống: Server là Gateway (Router thực thụ)**

> Server đóng vai trò _router_, **chuyển tiếp gói tin từ Kali đến Victim**

🎯 **Luồng hoạt động**

- Kali → Server (`eth0`)
    
- Server forward → Victim (`eth1`)


**🔧 Cấu hình IP forwarding**

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

🔥 **Thêm rule cho iptables (nếu cần)**

```bash
sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
```

---
## ✅ **Khi nào cần cấu hình dạng này?**

- Khi muốn mô phỏng **firewall hoặc router thực tế**
    
- Khi Kali không có route đến Victim, bắt buộc đi qua Server

---
## 🛠️ **Cấu hình IP forwarding vĩnh viễn**

1. Sửa file cấu hình:

```bash
sudo nano /etc/sysctl.conf
```

2. Bỏ comment hoặc thêm dòng:

```bash
net.ipv4.ip_forward = 1
```

3. Áp dụng thay đổi:

```bash
sudo sysctl -p
```

---
## Cấu hình trong file `suricata.yaml`

### Các thư mục và file liên quan

| Tên                           | Ý nghĩa                                                 |
| :---------------------------- | :------------------------------------------------------ |
| `/etc/suricata/suricata.yaml` | File cấu hình chính                                     |
| `/etc/suricata/rules/`        | Thư mục chứa các rule (quy tắc)                         |
| `/var/log/suricata/`          | Thư mục log output (alerts, traffic, stats, ...)        |
| `/var/log/suricata/fast.log`  | Log cảnh báo nhanh                                      |
| `/var/log/suricata/eve.json`  | Log định dạng JSON (sử dụng cho SIEM, ELK, Splunk, ...) |

### Interfaces

```yaml
af-packet:
  - interface: eth0
    threads: auto
    cluster-id: 99
    cluster-type: cluster_flow
    defrag: yes
```

- `interface`: Giao diện mạng mà Suricata sẽ giám sát (ví dụ `eth0`, `ens33`, ...)
    
- `cluster-type`: `cluster_flow` là phù hợp nhất khi có nhiều luồng.
    
- `threads`: nên để `auto` để Suricata dùng đa luồng hợp lý.
    
- Nếu dùng IPS: cấu hình `nfqueue:` (cho inline).

**Tùy chọn chế độ bắt gói tin**

|Capture mode|Ưu điểm|Nhược điểm|
|---|---|---|
|`pcap`|Dễ dùng|Chậm, mất gói cao|
|`af-packet`|Mặc định tốt, hỗ trợ inline IPS|Hiệu năng tốt nhưng vẫn thua `pfring`|
|`pfring`|Hiệu năng cao nhất|Cần cài thêm, phức tạp hơn|

```yaml
pfring:
  - interface: ens37
```

- `ens37` interface mà suricata sẽ giám sát

---
### HOME_NET

```yaml
vars:
  address-groups:
    HOME_NET: "[192.168.72.0/24,192.168.5.0/24]"

    EXTERNAL_NET: "!$HOME_NET"
```

---
### Logging

```yaml
default-log-dir: /var/log/suricata/

logging:
  default-log-level: notice
  outputs:
    - console:
        enabled: yes
    - file:
        enabled: yes
        filename: suricata.log
```

- Log lỗi, khởi động, trạng thái sẽ được ghi ở đây.
    
- Nên **bật `console`** và **`file`**, đặc biệt khi debug hoặc kiểm tra hoạt động.

---
### Rules

```yaml
default-rule-path: /var/lib/suricata/rules

rule-files:
#  - suricata.rules
- custom.rules
```

- Chỉ định file chứa rule bạn muốn Suricata sử dụng (có thể thay bằng `emerging-all.rules`, `custom.rules`...).
    
- Đảm bảo đường dẫn đúng và file rule đã tồn tại.

---
### Detection Engine – cấu hình xử lý rule

```yaml
detect-engine:
  - profile: medium
    custom-values:
      toclient-groups: 3
      toserver-groups: 25
```

- `profile`: `high`, `medium`, `low` – xác định mức độ chi tiết khi phân tích rule.
    
- Có thể tinh chỉnh số nhóm `toserver`, `toclient` nếu bạn hiểu rõ.

---
### Outputs – cấu hình kết quả Suricata log (alert, flow, ...)

Đây là phần cực kỳ quan trọng vì nó quyết định **Suricata ghi gì ra file log**.

```yaml
outputs:
  - eve-log:
      enabled: yes
      filetype: regular
      filename: eve.json
      types:
        - alert
        - http
        - dns
        - tlsC
        - flow
        - files
```

- **`eve.json`**: log chi tiết (dạng JSON), là file quan trọng nhất.
    
- `types`: chọn log bạn muốn (rất nên bật `alert`, `http`, `dns`, `tls`, `flow`).
    
- Dùng để phân tích bằng **SIEM (ELK Stack, Splunk, etc.)**

---
# Các câu lệnh thường sử dụng

## Câu lệnh vận hành suricata

| Mục đích                                                                  | Câu lệnh                                                  |
| :------------------------------------------------------------------------ | :-------------------------------------------------------- |
| **Khởi động Suricata**                                                    | `sudo suricata -c /etc/suricata/suricata.yaml -i eth0`    |
| **Chạy Suricata ở chế độ daemon (nền)**                                   | `sudo suricata -c /etc/suricata/suricata.yaml -i eth0 -D` |
| **Chạy Suricata ở chế độ kiểm tra cấu hình và rule (không chạy thực tế)** | `sudo suricata -T -c /etc/suricata/suricata.yaml -v`      |
| **Dừng Suricata**                                                         | `sudo pkill suricata`                                     |
| **Reload (nạp lại) rule mà không restart Suricata**                       | `sudo kill -USR2 $(pidof suricata)`                       |

📌 Ghi chú:

- `-c`: Chỉ định file cấu hình YAML.
    
- `-i`: Chỉ định interface mạng (ví dụ `eth0`, `ens33`, `wlan0`,...).
    
- `-D`: Chạy dưới dạng daemon (không chiếm màn hình terminal).
    
- `-T`: Test mode – chỉ kiểm tra file config và rule, không chạy giám sát.
	
- `-v`: In thêm thông tin chi tiết.

---
## Câu lệnh làm việc với Rules

| Mục đích                                        | Câu lệnh                                                           |
| :---------------------------------------------- | :----------------------------------------------------------------- |
| **Update rule tự động (với `suricata-update`)** | `sudo suricata-update`                                             |
| **Kiểm tra rules đã được load**                 | `sudo suricata --list-rules`                                       |
| **Cập nhật từ một source cụ thể**               | `sudo suricata-update --url https://rules.emergingthreats.net/...` |
| **Xóa hết các rule hiện tại**                   | `sudo suricata-update --clean`                                     |
| **Chỉ định directory riêng cho rules**          | `sudo suricata-update --suricata-conf /etc/suricata/suricata.yaml` |
	📌 Bạn có thể thêm, chỉnh sửa hoặc viết rule custom bằng cách thêm file `.rules` vào `/etc/suricata/rules/` rồi update lại cấu hình.

---
## Monitoring & Debug

| Mục đích                                 | Câu lệnh                                                                                 |
| :--------------------------------------- | :--------------------------------------------------------------------------------------- |
| **Xem trạng thái Suricata**              | `sudo systemctl status suricata` (nếu cài dưới dạng dịch vụ)                             |
| **Xem log hoạt động realtime**           | `sudo tail -f /var/log/suricata/eve.json` hoặc `sudo tail -f /var/log/suricata/fast.log` |
| **Phân tích log eve.json bằng jq**       | `jq '.' /var/log/suricata/eve.json`                                                      |
| **Kiểm tra traffic & cảnh báo dạng đẹp** | Dùng Kibana hoặc các công cụ đọc JSON log                                                |

---
## Làm việc với gói tin pcap

1. **Ghi lại gói tin dạng pcap** (Lưu lại toàn bộ traffic như Wireshark)

```shell
sudo suricata -c /etc/suricata/suricata.yaml -i eth0 --pcap
```

2. **Phân tích file pcap sẵn có** (Phân tích offline từ một tập tin gói tin đã ghi)

```shell
sudo suricata -c /etc/suricata/suricata.yaml -r sample.pcap
```

---
## Một số tips & tricks quan trọng

|Tình huống|Lệnh/Ý tưởng|
|---|---|
|Bật chế độ IDS (chỉ phát hiện, không chặn)|Mặc định Suricata là IDS nếu không cấu hình NFQUEUE hoặc Netfilter|
|Bật chế độ IPS (chặn packet)|Cần setup thêm với `iptables` + `NFQUEUE`|
|Log gọn nhẹ (không spam file)|Tinh chỉnh lại output trong `suricata.yaml`|
|Cấu hình phân tích TLS, HTTP, SSH|Bật `app-layer-protocols` trong file YAML|

**`suricata`, `suricata-update`, `suricata --list-rules`, `tail -f log`** là những thứ bạn sẽ dùng **hàng ngày**.

---
# Tổng hợp về rules

**Một Rule trong Suricata** gồm 2 thành phần chính:

1. **Header (Phần đầu)** – xác định traffic mục tiêu.
    
2. **Options (Tùy chọn)** – xác định chi tiết nội dung traffic để kiểm tra.

**Cấu trúc mẫu của một rule:**

```shell
action proto src_ip src_port -> dst_ip dst_port ( options )
```

## Thành phần Header

| Thành phần  | Ý nghĩa                                                  |
| :---------- | :------------------------------------------------------- |
| `action`    | Hành động khi rule khớp (alert, drop, reject, pass, ...) |
| `protocol`  | Giao thức (TCP, UDP, ICMP, IP)                           |
| `src_ip`    | Địa chỉ IP nguồn (hoặc `any`)                            |
| `src_port`  | Port nguồn (hoặc `any`)                                  |
| `direction` | `->` (1 chiều) hoặc `<->` (2 chiều)                      |
| `dst_ip`    | Địa chỉ IP đích (hoặc `any`)                             |
| `dst_port`  | Port đích (hoặc `any`)                                   |

**Ví dụ về header:** Nếu có `TCP` traffic từ bất kỳ địa chỉ/port nào đến mạng `192.168.1.0/24`, port `80`, thì sẽ **alert**.

```shell
alert tcp any any -> 192.168.1.0/24 80
```

| Action   | Ý nghĩa                                      |
| :------- | :------------------------------------------- |
| `alert`  | Phát hiện và ghi log                         |
| `drop`   | Phát hiện + Chặn packet                      |
| `reject` | Chặn và gửi trả lỗi TCP RST/ICMP Unreachable |
| `pass`   | Bỏ qua packet (không kiểm tra tiếp)          |
| `log`    | Ghi log nhưng không sinh alert               |

---
## Thành phần Options

Các tùy chọn **nằm trong dấu ngoặc** và được **ngăn cách bằng dấu `;`**.  
Options được chia thành nhóm:

### Options cơ bản và phổ biến

| Tùy chọn                     | Ý nghĩa                                                                    |
| :--------------------------- | :------------------------------------------------------------------------- |
| `msg:"text"`                 | Tin nhắn xuất hiện trong log                                               |
| `sid:number`                 | **ID duy nhất** cho mỗi rule                                               |
| `rev:number`                 | Phiên bản revision của rule                                                |
| `metadata:tag`               | Gán tag metadata để tổ chức rule                                           |
| `classtype:type`             | Phân loại mức độ nguy hiểm (example: `attempted-admin`, `trojan-activity`) |
| `priority:1-5`               | Độ ưu tiên alert (1 cao nhất)                                              |
| `content:"string"`           | Tìm kiếm chuỗi text trong payload                                          |
| `flow:to_server,established` | Kiểm tra traffic theo chiều vào server, phiên TCP đã established           |
| `threshold`                  | Giới hạn cảnh báo nếu lặp nhiều                                            |

- Luôn có `sid` và `rev` trong mỗi rule.
    
- Viết **càng chi tiết**, **Suricata** phân tích càng nhanh và chính xác hơn.
	
- Luôn luôn viết 1 rule trên 1 dòng

---
