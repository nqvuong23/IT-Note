# Tổng quan

Chức năng:
- Reverse Proxy
- Load Balancer
- SSL/TLS Termination
- Health Check
- High Available với Keepalived/VRRP (dùng VIP)
- URL redirect (request routing)
- Rate Limiting
- ACL
- Quản lý session: Session Persistence/Sticky Sessions

**Workflow**: client send request to haproxy by VIP --> haproxy accept connection through **frontend** --> haproxy apply rule (ACL) and select **backend** with load balancing algorithm --> request arrive at web server.

**Global**: Contains **process-wide settings/configuration**, including logging, connection limits, security-related runtime settings, and statistics socket configuration.
These settings generally affect the HAProxy process (cover all haproxy process) rather than a single application backend

**Defaults**: Contains default settings inherited by subsequent frontend, backend, and listen sections and may be overridden by them.
This avoids repeating common settings in every section.

**Listen**: Combines frontend and backend functionality in one section instead of seperating into two section. It is useful for simple TCP services, monitoring endpoints, and small configurations.

**Frontend**: Defines where and how HAProxy accepts incoming traffic.
- `bind`: IP address and port to listen on.
- `mode`: TCP or HTTP processing.
- `acl`: conditions used to identify requests.
- `use_backend`: conditional backend selection.
- `default_backend`: fallback backend.
Example: listen on port 80 for incoming HTTP traffic.

**Backend**: Defines a group of servers that can process traffic.
- `server`: declares an individual backend server.
- `balance`: chooses the load-balancing algorithm.
- `option httpchk`: configures HTTP health checks.
- `default-server`: applies default settings to servers.
- `http-request`: applies request-processing rules.
Example: a backend containing two Nginx servers.

**Các file và thư mục làm việc chính:**

| File/thư mục               | Vai trò                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| `/etc/haproxy/`            | Thư mục cấu hình chính                                                                   |
| `/etc/haproxy/haproxy.cfg` | File cấu hình frontend, backend, ACL, health check, logging...                           |
| `/etc/haproxy/errors/`     | Thư mục chứa các file giao diện lỗi HTML mặc định (400, 403, 500, 502, 503, 504)         |
| `/etc/default/haproxy`     | Các thiết lập mặc định cho dịch vụ HAProxy trên Debian/Ubuntu                            |
| `/var/log/haproxy.log`     | File log nếu được cấu hình ghi vào đây (thường được cấu hình thông qua `rsyslog`)        |
| `/var/lib/haproxy/`        | Thư mục chạy ở chế độ chroot để tăng tính bảo mật (nơi lưu UNIX stats socket, PID file). |
| `/run/haproxy/`            | Có thể chứa socket hoặc runtime file, tùy cấu hình và package                            |
| `/etc/rsyslog.d/`          | Có thể cấu hình nhận và ghi log HAProxy qua rsyslog                                      |

**Important health-check settings**

| Directive         | Purpose                                                       |
| ----------------- | ------------------------------------------------------------- |
| `inter`           | Interval between checks                                       |
| `fall`            | Consecutive failures before marking a server down             |
| `rise`            | Consecutive successes before marking it up again              |
| `timeout connect` | Maximum time to establish a connection                        |
| `timeout check`   | Maximum time allowed for a health check                       |
| `disabled`        | Starts a server administratively disabled                     |
| `backup`          | Uses a server as a backup when normal servers are unavailable |

```ad-warning
File config của HAProxy có đuôi là `.cfg`

```

---
# Template file config

## Các section và vai trò

```
global          # Thiết lập toàn tiến trình (process, bảo mật, SSL, log)
defaults        # Giá trị mặc định cho các frontend/backend/listen phía sau
frontend        # Nơi nhận kết nối từ client (bind IP:port, ACL, định tuyến)
backend         # Nhóm server đích (thuật toán cân bằng, health check)
listen          # frontend + backend gộp làm một (hay dùng cho stats, TCP)
resolvers       # DNS resolver để phân giải tên server động
peers           # Đồng bộ stick-table giữa nhiều node HAProxy
userlist        # Danh sách user/password cho xác thực HTTP Basic
cache           # Bộ nhớ đệm HTTP nhỏ gọn
http-errors     # Nhóm trang lỗi tùy chỉnh
mailers         # Gửi email cảnh báo khi server down
program         # Chạy tiến trình phụ cùng HAProxy
```

```ad-note
Luồng xử lý: **Client → frontend (bind, ACL) → backend (balance, check) → server**.

Có thể khai báo nhiều `defaults` có tên; mỗi section phía sau kế thừa từ `defaults` gần nhất đứng trước nó, hoặc chỉ định rõ bằng `from <tên>`.

```

---
## File `haproxy.cfg` đầy đủ có chú thích

```haproxy
#=============================================================
#                         GLOBAL
#=============================================================
global
    log /dev/log local0                 # Gửi log tới syslog (facility local0)
    log /dev/log local1 notice
    chroot /var/lib/haproxy             # Giới hạn tiến trình trong thư mục
    user haproxy
    group haproxy
    daemon                              # Chạy nền

    maxconn 50000                       # Tổng số kết nối tối đa toàn tiến trình
    nbthread 4                          # Số luồng (mặc định = số CPU)
    # cpu-map auto:1/1-4 0-3            # Gắn thread vào CPU core

    # Runtime API: quản lý nóng qua socket
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s

    # ---------- SSL toàn cục ----------
    ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
    ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384
    ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets
    ssl-default-server-options ssl-min-ver TLSv1.2
    tune.ssl.default-dh-param 2048

    # ---------- Tinh chỉnh bộ đệm ----------
    tune.bufsize 32768
    tune.maxrewrite 1024

#=============================================================
#                        DEFAULTS
#=============================================================
defaults
    mode http                             # http (layer 7) | tcp (layer 4)
    log global
    option httplog                        # Log chi tiết HTTP (tcp dùng: option tcplog)
    option dontlognull                    # Bỏ log kết nối rỗng (health check từ LB khác)
    option http-server-close              # Đóng kết nối phía server sau mỗi request
    option forwardfor except 127.0.0.0/8  # Thêm X-Forwarded-For
    option redispatch                     # Chuyển sang server khác nếu server gắn cookie bị down
    retries 3

    # ---------- Timeout (quan trọng) ----------
    timeout connect          5s         # Thời gian chờ kết nối TCP tới server
    timeout client           30s        # Client không hoạt động
    timeout server           30s        # Server không phản hồi
    timeout http-request     10s        # Thời gian nhận đủ header request (chống Slowloris)
    timeout http-keep-alive  10s
    timeout queue            30s        # Chờ trong hàng đợi khi server đầy
    timeout tunnel           1h         # WebSocket / kết nối tunnel
    timeout check            5s         # Health check

    maxconn 20000                       # maxconn mặc định cho mỗi frontend

    # Trang lỗi tùy chỉnh
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http

    # Giá trị mặc định cho mọi dòng "server"
    default-server inter 3s fall 3 rise 2 maxconn 500

#=============================================================
#                        RESOLVERS (DNS)
#=============================================================
resolvers mydns
    nameserver dns1 8.8.8.8:53
    nameserver dns2 1.1.1.1:53
    resolve_retries 3
    timeout resolve 1s
    timeout retry   1s
    hold valid      10s

#=============================================================
#                        USERLIST
#=============================================================
userlist admins
    user admin password $5$rounds=...$hash...   # Mật khẩu đã băm (mkpasswd -m sha-256)
    # user dev insecure-password 123456          # Chỉ dùng thử nghiệm

#=============================================================
#                        CACHE
#=============================================================
cache static_cache
    total-max-size 256          # MB
    max-object-size 1048576     # byte
    max-age 600                 # giây

#=============================================================
#                FRONTEND HTTP (cổng 80)
#=============================================================
frontend fe_http
    bind *:80
    bind [::]:80

    # Cho phép Let's Encrypt xác thực qua HTTP
    acl is_acme path_beg /.well-known/acme-challenge/
    use_backend be_certbot if is_acme

    # Mọi request khác chuyển sang HTTPS
    http-request redirect scheme https code 301 unless is_acme

#=============================================================
#                FRONTEND HTTPS (cổng 443)
#=============================================================
frontend fe_https
    bind *:443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1
    bind [::]:443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1

    # ---------- Header bảo mật & thông tin chuyển tiếp ----------
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Port 443
    http-request set-header X-Real-IP %[src]
    http-response set-header Strict-Transport-Security "max-age=63072000; includeSubDomains"
    http-response set-header X-Frame-Options SAMEORIGIN
    http-response set-header X-Content-Type-Options nosniff
    http-response del-header Server

    # ---------- Rate limit bằng stick-table ----------
    stick-table type ip size 100k expire 30s store http_req_rate(10s),conn_cur
    http-request track-sc0 src
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }
    http-request deny deny_status 429 if { sc_conn_cur(0) gt 50 }

    # ---------- Chặn IP / đường dẫn nhạy cảm ----------
    acl blocked_ip  src -f /etc/haproxy/blacklist.lst
    acl bad_path    path_reg -i \.(env|git|sql|bak)$
    http-request deny if blocked_ip or bad_path

    # ---------- Định nghĩa ACL ----------
    acl host_main   hdr(host) -i example.com
    acl host_www    hdr(host) -i www.example.com
    acl host_api    hdr(host) -i api.example.com
    acl path_api    path_beg /api/
    acl path_static path_end .css .js .png .jpg .webp .svg .woff2
    acl is_ws       hdr(Upgrade) -i websocket
    acl path_admin  path_beg /admin
    acl admin_net   src 203.0.113.0/24

    # Redirect www → non-www
    http-request redirect prefix https://example.com code 301 if host_www

    # Bảo vệ /admin: giới hạn IP + yêu cầu đăng nhập
    http-request deny if path_admin !admin_net
    http-request auth realm Restricted if path_admin !{ http_auth(admins) }

    # ---------- Định tuyến tới backend ----------
    use_backend be_websocket if is_ws
    use_backend be_api       if host_api or path_api
    use_backend be_static    if path_static
    default_backend be_web

#=============================================================
#                        BACKENDS
#=============================================================

# ---- Web chính: cân bằng tải + sticky session bằng cookie ----
backend be_web
    balance roundrobin
    cookie SRVID insert indirect nocache httponly secure

    option httpchk
    # option httpchk GET /
    http-check send meth GET uri /health ver HTTP/1.1 hdr Host example.com
    http-check expect status 200

    http-reuse safe
    server web1 10.0.0.11:8080 check cookie w1 weight 100
    server web2 10.0.0.12:8080 check cookie w2 weight 100
    server web3 10.0.0.13:8080 check cookie w3 backup     # Chỉ dùng khi các server khác down

# ---- API: ít kết nối nhất, bỏ tiền tố /api ----
backend be_api
    balance leastconn
    http-request replace-path /api(/)?(.*) /\2

    option httpchk
    http-check send meth GET uri /healthz
    http-check expect status 200

    server api1 10.0.0.21:3000 check
    server api2 10.0.0.22:3000 check
    # Server phân giải qua DNS, tự cập nhật IP
    server-template api-dyn 5 api.internal.local:3000 check resolvers mydns init-addr none

# ---- File tĩnh: dùng cache ----
backend be_static
    balance roundrobin
    http-request cache-use static_cache
    http-response cache-store static_cache
    http-response set-header Cache-Control "public, max-age=2592000"
    server static1 10.0.0.31:80 check

# ---- WebSocket: giữ kết nối theo IP nguồn ----
backend be_websocket
    balance source
    timeout tunnel 1h
    server ws1 10.0.0.41:4000 check
    server ws2 10.0.0.42:4000 check

# ---- Backend tới server dùng HTTPS ----
# backend be_secure
#     server s1 10.0.0.51:443 check ssl verify required ca-file /etc/ssl/certs/ca.pem sni str(app.internal)

backend be_certbot
    server certbot 127.0.0.1:8888

#=============================================================
#                LISTEN: TRANG THỐNG KÊ
#=============================================================
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats show-legends
    stats auth admin:MatKhauManh
    stats admin if TRUE                 # Cho phép bật/tắt server từ giao diện
    acl local_net src 10.0.0.0/8
    http-request deny unless local_net

#=============================================================
#                LISTEN: TCP MODE (MySQL)
#=============================================================
listen mysql_cluster
    bind *:3306
    mode tcp
    option tcplog
    balance leastconn
    option mysql-check user haproxy_check
    timeout client 1h
    timeout server 1h
    server db1 10.0.0.61:3306 check
    server db2 10.0.0.62:3306 check backup
```

---
## Thuật toán cân bằng tải (`balance`)

|Thuật toán|Cách hoạt động|Khi nào dùng|
|---|---|---|
|`roundrobin`|Lần lượt theo trọng số, đổi weight nóng được|Mặc định, request ngắn|
|`static-rr`|Như roundrobin nhưng không đổi weight nóng|Số server rất lớn|
|`leastconn`|Server ít kết nối nhất|Kết nối dài (API chậm, DB, WebSocket)|
|`source`|Băm theo IP client|Cần sticky mà không dùng cookie|
|`uri`|Băm theo URI|Cache server (Varnish, Squid)|
|`url_param <tên>`|Băm theo tham số URL|Phân phối theo user_id...|
|`hdr(<tên>)`|Băm theo header|Phân phối theo tenant|
|`random`|Ngẫu nhiên (power of two choices)|Cụm lớn, nhiều LB song song|
|`first`|Lấp đầy server đầu trước|Tiết kiệm tài nguyên cloud|

---
## Tham số quan trọng của dòng `server`

|Tham số|Ý nghĩa|
|---|---|
|`check`|Bật health check|
|`inter 3s`|Chu kỳ kiểm tra|
|`fall 3` / `rise 2`|Số lần lỗi để đánh dấu DOWN / số lần OK để UP lại|
|`weight 100`|Trọng số (0–256)|
|`maxconn 500`|Số kết nối tối đa tới server, vượt thì vào hàng đợi|
|`backup`|Chỉ nhận traffic khi mọi server chính down|
|`cookie <giá trị>`|Giá trị cookie cho sticky session|
|`ssl verify none/required`|Kết nối tới server bằng TLS|
|`send-proxy` / `send-proxy-v2`|Gửi PROXY protocol (giữ IP thật ở mode tcp)|
|`disabled`|Tắt server khi khởi động|
|`resolvers <tên>`|Phân giải tên server qua DNS|

---
## ACL – cú pháp và các hàm hay dùng

- Cú pháp: `acl <tên> <hàm lấy mẫu> [cờ] <giá trị>`. 
- Các ACL kết hợp bằng `or` / `||`, AND là đặt cạnh nhau, phủ định bằng `!`. 
- Có thể dùng ACL nặc danh trong ngoặc nhọn: `if { path_beg /api }`.

|Hàm|Kiểm tra|
|---|---|
|`src`|IP client|
|`hdr(host)`|Header Host|
|`path` / `path_beg` / `path_end` / `path_reg`|Đường dẫn: khớp chính xác / tiền tố / hậu tố / regex|
|`url_param(x)`|Tham số query|
|`method`|Phương thức HTTP|
|`ssl_fc`|Client kết nối bằng SSL|
|`req.ssl_sni`|Tên miền SNI (dùng ở mode tcp, SSL passthrough)|
|`nbsrv(<backend>)`|Số server còn sống trong backend|

Cờ `-i` không phân biệt hoa thường, `-f <file>` đọc danh sách giá trị từ file.

---
# Lệnh quản lý thường dùng

```shell
haproxy -c -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d/*      # Kiểm tra cú pháp
sudo systemctl reload haproxy                 # Nạp lại không mất kết nối
sudo systemctl restart haproxy

# Runtime API qua socket
echo "show stat"  | sudo socat stdio /run/haproxy/admin.sock    # Thống kê dạng CSV
echo "show servers state" | sudo socat stdio /run/haproxy/admin.sock
echo "disable server be_web/web1" | sudo socat stdio /run/haproxy/admin.sock   # Bảo trì
echo "set server be_web/web1 weight 50" | sudo socat stdio /run/haproxy/admin.sock
echo "show table fe_https" | sudo socat stdio /run/haproxy/admin.sock         # Xem stick-table

# Gộp chứng chỉ PEM cho HAProxy
cat fullchain.pem privkey.pem > /etc/haproxy/certs/example.com.pem
```