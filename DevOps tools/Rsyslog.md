**Rsyslog:**
- the default system logger on RHEL/Rocky/Alma/CentOS and ships on Debian/Ubuntu server images.
- là một phần mềm mã nguồn mở chuyên thu thập, xử lý, định dạng và chuyển tiếp nhật ký hệ thống (log) trên các hệ điều hành Linux/Unix.

**Cơ chế hoạt động:** Cơ chế xử lý log của Rsyslog dựa trên mô hình luồng dữ liệu theo chuỗi (Pipeline Architecture) gồm 4 giai đoạn chính:

1. **Input Module (Đầu vào - `im*`)**: Nhận log từ nhiều nguồn khác nhau. 

|Module|Chức năng|Nguồn dữ liệu|
|---|---|---|
|`imuxsock`|Nhận thông điệp qua Unix domain socket|Ứng dụng hoặc dịch vụ gửi log qua syslog socket|
|`imjournal`|Đọc log từ systemd journal|`systemd-journald`|
|`imklog`|Tiếp nhận thông điệp kernel|Linux kernel|
|`imtcp`|Nhận syslog qua TCP|Máy chủ hoặc thiết bị mạng gửi log qua TCP|
|`imudp`|Nhận syslog qua UDP|Máy chủ hoặc thiết bị gửi log qua UDP|
|`imfile`|Đọc dữ liệu log từ file văn bản|File log của ứng dụng|
|`impstats`|Thu thập thống kê nội bộ của Rsyslog|Bộ đếm về queue, action và hiệu năng|

2. **Parser (Phân tích cú pháp)**: Đọc nội dung log raw và phân tách thành các trường structured/unstructured dữ liệu để xử lý.

3. **Filter & Process (Bộ lọc & Xử lý)**: Dựa trên các quy tắc (Ruleset) để lọc, phân loại hoặc biến đổi nội dung log.
	- **Ruleset**: là một tập hợp các quy tắc xác định cách xử lý những thông điệp log được đưa vào nó. Một ruleset có thể bao gồm: Điều kiện lọc, quy tắc phân loại, các hành động ghi hoặc chuyển tiếp log, những lệnh điều khiển luồng xử lý.
	- **Filter:** là điều kiện dùng để xác định một thông điệp log có phù hợp với tiêu chí nào đó hay không.

4. **Output Module (Đầu ra - `om*`)**: **Action** là thành phần xác định log sẽ được ghi, gửi hoặc xử lý tiếp theo như thế nào.

5. **Queue:** là hàng đợi lưu tạm các thông điệp log để tách biệt tốc độ tiếp nhận log với tốc độ xử lý hoặc ghi log ở giai đoạn tiếp theo. Queue cho phép dữ liệu được giữ lại trong một khoảng thời gian để các thành phần khác xử lý dần. ví dụ:
	- Một ứng dụng phát sinh 10.000 thông điệp log trong một giây.
	- Rsyslog tiếp nhận được lượng thông điệp đó.
	- Nhưng máy chủ đích chỉ có thể xử lý 5.000 thông điệp mỗi giây.

| Module            | Chức năng                                     | Ví dụ sử dụng                                  |
| ----------------- | --------------------------------------------- | ---------------------------------------------- |
| `omfile`          | Ghi log vào file hoặc named pipe              | Ghi vào `/var/log/syslog`                      |
| `omfwd`           | Chuyển tiếp log đến máy chủ từ xa             | Gửi log đến central log server                 |
| `omrelp`          | Gửi log bằng giao thức RELP                   | Truyền log cần cơ chế xác nhận ở tầng ứng dụng |
| `omprog`          | Gửi thông điệp đến một chương trình bên ngoài | Tích hợp với chương trình xử lý log riêng      |
| `omkafka`         | Gửi log đến Apache Kafka                      | Đưa log vào pipeline xử lý dữ liệu             |
| `omelasticsearch` | Gửi log đến Elasticsearch                     | Tích hợp với hệ thống lưu trữ và tìm kiếm log  |
| `ommysql`         | Lưu vào cơ sở dữ liệu                         | MySQL/PostgreSQL                               |


```ad-note
Rsyslog hỗ trợ **Queues (Hàng chờ)** giữa các bước xử lý để đảm bảo dữ liệu không bị mất khi hệ thống quá tải hoặc kết nối mạng bị gián đoạn.

```

**Template:** cho phép xác định cách Rsyslog biểu diễn thông điệp trước khi ghi hoặc gửi nó đến đích.

**Giao thức truyền dẫn:**
- **UDP (Port 514)**: Nhanh, tốn ít tài nguyên nhưng không đảm bảo độ tin cậy.
- **TCP (Port 514)**: Đảm bảo truyền nhận gói tin tin cậy hơn UDP.
- **RELP (Reliable Event Logging Protocol)**: Giao thức nâng cấp chạy trên TCP giúp chống mất dữ liệu log tuyệt đối ngay cả khi mất kết nối mạng đột ngột hoặc server bị crash.

**Đặc điểm nổi bật:**
- **Hiệu năng cao**: Tối ưu hóa xử lý đa luồng (multi-threading), có khả năng xử lý hàng triệu tin nhắn mỗi giây (đạt trên 1 triệu msg/sec trong các điều kiện tối ưu).
- **Bảo mật mạnh mẽ**: Hỗ trợ mã hóa kết nối bằng **TLS/SSL** khi truyền log qua mạng và xác thực chứng chỉ đôi bên.
- **Tích hợp cơ sở dữ liệu & SIEM**: Xuất trực tiếp dữ liệu log sang MySQL, PostgreSQL, Oracle, MongoDB, Elasticsearch, ClickHouse hoặc gửi đến các hệ thống SIEM.

Một thông điệp Syslog chuẩn được phân loại theo **Facility** (nguồn phát sinh) và **Severity** (mức độ nghiêm trọng):

- **Facility:** cho biết log thuộc nhóm nguồn phát sinh nào:

| Facility          | Ý nghĩa                                                   |
| ----------------- | --------------------------------------------------------- |
| `kern`            | Kernel                                                    |
| `user`            | Thông điệp từ tiến trình hoặc ứng dụng người dùng         |
| `mail`            | Hệ thống mail                                             |
| `daemon`          | Các daemon hệ thống                                       |
| `auth`            | Các thông điệp liên quan đến xác thực theo quy ước syslog |
| `authpriv`        | Các thông điệp xác thực riêng tư                          |
| `cron`            | Các tác vụ cron                                           |
| `local0`–`local7` | Các facility dành cho mục đích cục bộ                     |

- **Severity:** biểu thị mức độ nghiêm trọng của thông điệp log:

| Mức | Tên           | Ý nghĩa                                 |
| --: | ------------- | --------------------------------------- |
|   0 | Emergency     | Hệ thống không thể sử dụng được         |
|   1 | Alert         | Cần hành động ngay lập tức              |
|   2 | Critical      | Tình trạng nghiêm trọng                 |
|   3 | Error         | Đã xảy ra lỗi                           |
|   4 | Warning       | Có dấu hiệu bất thường cần chú ý        |
|   5 | Notice        | Sự kiện đáng chú ý nhưng không phải lỗi |
|   6 | Informational | Thông tin hoạt động                     |
|   7 | Debug         | Thông tin phục vụ gỡ lỗi chi tiết       |

**Log message:**

```
Oct 25 10:30:15 web01 sshd[1234]: Failed password for user1 from 192.168.10.20 port 52341 ssh2
```

| Thành phần  | Giá trị minh họa     | Ý nghĩa                              |
| ----------- | -------------------- | ------------------------------------ |
| Timestamp   | `Oct 25 10:30:15`    | Thời gian ghi nhận trong thông điệp  |
| Hostname    | `web01`              | Host được ghi trong thông điệp       |
| Application | `sshd`               | Ứng dụng phát log                    |
| PID         | `1234`               | Process ID được ghi trong thông điệp |
| Message     | `Failed password...` | Nội dung log                         |

**Tổ chức thư mục cấu hình:**

| Đường dẫn             | Chức năng                              |
| --------------------- | -------------------------------------- |
| `/etc/rsyslog.conf`   | File cấu hình chính                    |
| `/etc/rsyslog.d/`     | Thư mục chứa các file cấu hình bổ sung |
| `/var/log/syslog`     | Thường chứa nhiều thông điệp hệ thống  |
| `/var/log/auth.log`   | Thường chứa log xác thực               |
| `/var/log/kern.log`   | Thường chứa log kernel                 |
| `/var/log/daemon.log` | Thường chứa log daemon                 |
| `/var/log/`           | Thư mục lưu các file log phổ biến      |

**Ví dụ một file config đầy đủ của Rsyslog:**

```bash
#################################################################
#  /etc/rsyslog.conf — cấu trúc đầy đủ
#################################################################

#################################
# 1. MODULES (nạp module)
#################################
# Input modules (nguồn log)
module(load="imuxsock")                 # Nhận log local qua /dev/log (syslog())
module(load="imklog")                   # Nhận log kernel
module(load="imjournal"                 # Đọc log từ systemd-journald (RHEL/CentOS)
       StateFile="imjournal.state")
module(load="imfile")                   # Đọc log từ file văn bản bất kỳ
module(load="imudp")                    # Nhận log qua UDP
module(load="imtcp")                    # Nhận log qua TCP
# module(load="imrelp")                 # Nhận log qua RELP (tin cậy hơn TCP)

# Output modules (đích ghi log)
module(load="builtin:omfile"            # Ghi ra file (mặc định có sẵn)
       fileOwner="root" fileGroup="adm"
       fileCreateMode="0640" dirCreateMode="0755")
# module(load="omfwd")                  # Chuyển tiếp (builtin)
# module(load="omelasticsearch")        # Gửi sang Elasticsearch
# module(load="ommysql")                # Ghi vào MySQL

# Parser / message modification modules
# module(load="mmjsonparse")            # Parse JSON trong message
# module(load="mmnormalize")            # Chuẩn hóa log theo rulebase

#################################
# 2. GLOBAL DIRECTIVES (cấu hình chung)
#################################
global(
    workDirectory="/var/lib/rsyslog"    # Thư mục chứa state, queue spool
    maxMessageSize="64k"                # Kích thước tối đa mỗi message
    preserveFQDN="on"                   # Giữ hostname dạng FQDN
    defaultNetstreamDriver="gtls"       # Driver TLS (nếu dùng mã hóa)
    defaultNetstreamDriverCAFile="/etc/rsyslog.d/ca.pem"
    defaultNetstreamDriverCertFile="/etc/rsyslog.d/cert.pem"
    defaultNetstreamDriverKeyFile="/etc/rsyslog.d/key.pem"
)

# Hàng đợi chính (main queue)
main_queue(
    queue.type="LinkedList"
    queue.size="100000"
    queue.dequeueBatchSize="1000"
)

# Định dạng mặc định khi ghi file
# (RSYSLOG_TraditionalFileFormat / RSYSLOG_FileFormat / RSYSLOG_SyslogProtocol23Format)
module(load="builtin:omfile" template="RSYSLOG_TraditionalFileFormat")

#################################
# 3. TEMPLATES (định dạng & tên file động)
#################################
# Template dạng string: định dạng nội dung dòng log
template(name="MyFormat" type="string"
         string="%timegenerated:::date-rfc3339% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n")

# Template tên file động theo host và chương trình
template(name="PerHostFile" type="string"
         string="/var/log/remote/%HOSTNAME%/%PROGRAMNAME%.log")

# Template dạng list: xuất JSON
template(name="JsonFormat" type="list" option.json="on") {
    constant(value="{")
    constant(value="\"timestamp\":\"")  property(name="timereported" dateFormat="rfc3339")
    constant(value="\",\"host\":\"")    property(name="hostname")
    constant(value="\",\"severity\":\"") property(name="syslogseverity-text")
    constant(value="\",\"facility\":\"") property(name="syslogfacility-text")
    constant(value="\",\"tag\":\"")     property(name="syslogtag")
    constant(value="\",\"message\":\"") property(name="msg")
    constant(value="\"}\n")
}

#################################
# 4. RULESETS & INPUTS
#################################
# Ruleset riêng cho log nhận từ xa
ruleset(name="remote") {
    action(type="omfile" dynaFile="PerHostFile" template="MyFormat")
    stop                                # Không xử lý tiếp ở ruleset mặc định
}

# Input mạng gắn với ruleset "remote"
input(type="imudp" port="514" ruleset="remote")
input(type="imtcp" port="514" ruleset="remote")

# Input đọc file ứng dụng
input(type="imfile"
      File="/var/log/nginx/access.log"
      Tag="nginx-access:"
      Severity="info"
      Facility="local6")

#################################
# 5. RULES (bộ lọc + hành động) — ruleset mặc định
#################################

# --- 5a. Lọc kiểu truyền thống: facility.priority  đích ---
*.info;mail.none;authpriv.none;cron.none    /var/log/messages
authpriv.*                                  /var/log/secure
mail.*                                      -/var/log/maillog   # "-" = không sync ngay
cron.*                                      /var/log/cron
*.emerg                                     :omusrmsg:*         # Gửi tới mọi user đăng nhập
uucp,news.crit                              /var/log/spooler
local7.*                                    /var/log/boot.log

# --- 5b. Lọc theo property ---
:programname, isequal, "sshd"               /var/log/sshd.log
:msg, contains, "error"                     /var/log/errors.log
:msg, contains, "debug"                     stop                # Loại bỏ log chứa "debug"

# --- 5c. Lọc bằng biểu thức if/then (RainerScript) ---
if $programname == "nginx-access" then {
    action(type="omfile" file="/var/log/nginx-collected.log")
    stop
}

if $syslogseverity <= 3 and $syslogfacility-text == "kern" then {
    action(type="omfile" file="/var/log/kern-critical.log" template="JsonFormat")
}

# --- 5d. Chuyển tiếp log sang server trung tâm (có queue chống mất log) ---
*.* action(
    type="omfwd"
    target="10.0.0.100" port="514" protocol="tcp"
    template="RSYSLOG_ForwardFormat"
    queue.type="LinkedList"
    queue.filename="fwd_central"        # Bật disk-assisted queue
    queue.maxDiskSpace="1g"
    queue.saveOnShutdown="on"
    action.resumeRetryCount="-1"        # Thử lại vô hạn khi server down
)

#################################
# 6. INCLUDE (nạp file cấu hình con)
#################################
include(file="/etc/rsyslog.d/*.conf" mode="optional")
```

**Lệnh kiểm tra và áp dụng file config**:

```shell
rsyslogd -N1                 # Kiểm tra cú pháp file cấu hình
systemctl restart rsyslog    # Khởi động lại dịch vụ
logger -p local7.info "test" # Gửi thử một log
```