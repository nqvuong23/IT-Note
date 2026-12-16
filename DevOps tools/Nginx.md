## Command

```shell
sudo nginx -t          # syntax check
sudo systemctl restart nginx
# hoặc `sudo system reload nginx` nếu không muốn làm gián đoạn kết nối
curl http://localhost
```

---
## Cấu trúc thư mục cấu hình của Nginx

```
/etc/nginx/
├── nginx.conf              # File cấu hình chính
├── mime.types              # Ánh xạ phần mở rộng file → Content-Type
├── fastcgi_params          # Tham số cho PHP-FPM/FastCGI
├── proxy_params            # Header mặc định khi reverse proxy
├── conf.d/                 # Các file *.conf được include tự động
├── sites-available/        # Khai báo các virtual host (chưa kích hoạt)
├── sites-enabled/          # Symlink tới sites-available để kích hoạt
├── snippets/               # Đoạn cấu hình dùng lại (SSL, security...)
└── modules-enabled/        # Module động được nạp
```

| **Đường dẫn / Tên file**                                               | **Chức năng**                                                                                                                                         |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`/etc/nginx/nginx.conf`**                                            | File cấu hình gốc (main config) của toàn bộ Nginx. Chứa các thiết lập toàn cục (`worker_processes`, `events`, HTTP core, logging format, gzip).       |
| **`/etc/nginx/conf.d/`**                                               | Thư mục chứa các file cấu hình virtual host/load balancer con (kết thúc bằng đuôi `.conf`). Mọi file ở đây đều được tự động include vào `nginx.conf`. |
| **`/etc/nginx/sites-available/`** _(Debian/Ubuntu)_                    | Nơi lưu trữ cấu hình các trang web hoặc cụm proxy. Các file ở đây **chưa chạy ngay** mà chỉ mang tính chất lưu trữ/sẵn sàng.                          |
| **`/etc/nginx/sites-enabled/`** _(Debian/Ubuntu)_                      | Nơi chứa các liên kết mềm (symlink) trỏ đến `sites-available/`. Chỉ các file được link sang đây mới thực sự được Nginx tải vào bộ nhớ.                |
| **`/etc/nginx/mime.types`**                                            | Định nghĩa bản đồ ánh xạ phần mở rộng file (đuôi `.html`, `.css`, `.js`, `.png`...) sang định dạng MIME type chuẩn trả về cho trình duyệt.            |
| **`/etc/nginx/fastcgi_params`** / **`fastcgi.conf`**                   | Bộ tham số truyền biến môi trường sang backend xử lý PHP (như PHP-FPM).                                                                               |
| **`/etc/nginx/proxy_params`** / **`scgi_params`** / **`uwsgi_params`** | Các file mẫu thiết lập headers khi Nginx làm Reverse Proxy hoặc giao tiếp với Python (uWSGI/SCGI).                                                    |
| **`/etc/nginx/modules-enabled/`** _(Debian/Ubuntu)_                    | Nơi chứa các symlink kích hoạt các dynamic module (như ModSecurity, Brotli, GeoIP2).                                                                  |

Thư mục chứa mã nguồn web & dữ liệu tĩnh (`/var/www/` hoặc `/usr/share/nginx/`):
- **`/var/www/html/`**: Thư mục mặc định trên Ubuntu/Debian lưu trang tĩnh gốc (`index.html`) hoặc mã nguồn web/ứng dụng.
- **`/usr/share/nginx/html/`**: Thư mục web mặc định trên RedHat/CentOS/Rocky Linux và các Docker image Nginx chính thức.
- **`/var/www/{domain_name}/`**: Quy chuẩn đặt tên thư mục khi bạn chạy nhiều website/ứng dụng trên cùng một máy chủ (VD: `/var/www/[example.com/html](https://example.com/html)`).

Thư mục chứa nhật ký hoạt động & lỗi (`/var/log/nginx/`):
- **`/var/log/nginx/access.log`**: Lưu chi tiết toàn bộ các lượt request gửi đến (IP client, thời gian, phương thức HTTP, mã phản hồi 200/404/500, user agent).
- **`/var/log/nginx/error.log`**: Lưu nhật ký lỗi hệ thống, cấu hình sai, hoặc sự cố kết nối tới backend (502 Bad Gateway, timeout, lỗi phân quyền Permission Denied).
- **`/etc/logrotate.d/nginx`**: File cấu hình tiến trình tự động nén, cắt và xoay vòng file log định kỳ (tránh tràn dung lượng ổ cứng).

Chứng chỉ bảo mật SSL/TLS: Nơi Nginx đọc các chứng chỉ HTTPS và private key:

- **`/etc/ssl/certs/`** và **`/etc/ssl/private/`**: Thư mục chuẩn của hệ điều hành để lưu chứng chỉ tự ký hoặc mua từ nhà cung cấp.
- **`/etc/letsencrypt/live/{domain}/`**: Thư mục chứa file `fullchain.pem` và `privkey.pem` k0hi sử dụng công cụ cấp chứng chỉ tự động Certbot Let's Encrypt.

---
## Template file config

### Các context (khối) và quan hệ phân cấp

```
main (global)
├── events { }
├── http {
│   ├── upstream { }
│   ├── map { }
│   └── server {
│       ├── location { 
│       │   └── location { }   # lồng nhau được
│       │   }
│       └── if { }
│   }
├── stream { }    # Proxy TCP/UDP (layer 4)
│   ├── upstream { }
│   └── server { }
└── mail { }      # Proxy SMTP/IMAP/POP3
```

```ad-note
**Nguyên tắc kế thừa**: directive khai báo ở context cha sẽ được context con kế thừa, trừ khi context con khai báo lại. Riêng các directive dạng mảng như `add_header`, `proxy_set_header` sẽ **bị thay thế hoàn toàn** (không cộng dồn) nếu context con khai báo dù chỉ một dòng.

```

### File `nginx.conf` đầy đủ có chú thích

```nginx
# ============================================================
#                    MAIN CONTEXT (toàn cục)
# ============================================================
user  www-data;                     # User chạy worker process
worker_processes  auto;             # Số worker = số CPU core
worker_rlimit_nofile  65535;        # Giới hạn file descriptor mỗi worker
pid  /run/nginx.pid;                # Đường dẫn file PID của master process
error_log  /var/log/nginx/error.log warn;   # debug|info|notice|warn|error|crit

include /etc/nginx/modules-enabled/*.conf;  # Nạp module động 

# ============================================================
#                    EVENTS CONTEXT
# ============================================================
events {
    worker_connections  4096;       # # Số kết nối tối đa mà mỗi worker có thể xử lý đồng thời theo giới hạn cấu hình
    multi_accept  on;               # Nhận nhiều kết nối mới cùng lúc
    use  epoll;                     # Cơ chế I/O trên Linux
}

# ============================================================
#                    HTTP CONTEXT
# ============================================================
http {
    # ---------- Cơ bản ----------
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    charset       utf-8;
    server_tokens off;              # Ẩn phiên bản Nginx

    # ---------- Hiệu năng ----------
    sendfile           on;
    tcp_nopush         on;
    tcp_nodelay        on;
    keepalive_timeout  65;
    keepalive_requests 1000;
    types_hash_max_size 2048;
    server_names_hash_bucket_size 64;

    # ---------- Giới hạn request ----------
    client_max_body_size     50m;   # Kích thước upload tối đa
    client_body_buffer_size  128k;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 16k;
    client_body_timeout      12;
    client_header_timeout    12;
    send_timeout             10;

    # ---------- Logging ----------
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time urt=$upstream_response_time';
    access_log /var/log/nginx/access.log main;

    # ---------- Gzip ----------
    gzip              on;
    gzip_vary         on;
    gzip_proxied      any;
    gzip_comp_level   5;
    gzip_min_length   256;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml image/svg+xml;

    # ---------- SSL toàn cục ----------
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # ---------- Rate limit ----------
    limit_req_zone  $binary_remote_addr zone=req_limit:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

    # ---------- Cache proxy ----------
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=app_cache:10m
                     max_size=1g inactive=60m use_temp_path=off;

    # ---------- Map (biến có điều kiện) ----------
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    # ---------- Upstream (load balancing) ----------
    upstream backend_app {
        least_conn;                 # round-robin (mặc định) | least_conn | ip_hash | hash $key
        server 10.0.0.11:3000 weight=3 max_fails=3 fail_timeout=30s;
        server 10.0.0.12:3000;
        server 10.0.0.13:3000 backup;
        keepalive 32;               # Giữ kết nối tới backend
    }

    # ---------- Include các virtual host ----------
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}

# ============================================================
#                    STREAM CONTEXT (TCP/UDP)
# ============================================================
# stream {
#     upstream mysql_cluster {
#         server 10.0.0.21:3306;
#         server 10.0.0.22:3306;
#     }
#     server {
#         listen 3306;
#         proxy_pass mysql_cluster;
#     }
# }
```

---
### Server block (virtual host) đầy đủ

File `/etc/nginx/sites-available/example.com` hoặc `/etc/nginx/conf.d/*.conf`

```nginx
# ---------- Redirect HTTP → HTTPS ----------
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    # Cho phép Let's Encrypt xác thực
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://example.com$request_uri;
    }
}

# ---------- Redirect www → non-www ----------
server {
    listen 443 ssl;
    http2 on;
    server_name www.example.com;
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    return 301 https://example.com$request_uri;
}

# ---------- Server chính ----------
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name example.com;

    root  /usr/share/nginx/html; # thư mục gốc dùng để ánh xạ URI của request thành đường dẫn file thực tế.
    index index.html index.php; # khai báo danh sách các tên file mặc định mà Nginx sẽ tìm khi request trỏ đến một thư mục.

    # SSL
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Log riêng cho site
    access_log /var/log/nginx/example.com.access.log main;
    error_log  /var/log/nginx/example.com.error.log;

    # Trang lỗi tùy chỉnh
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;

    # ---- 1. Trang tĩnh / SPA ----
    location / {
        # Cấu trúc: try_files /path-to-file1 /path-to-file2 ... fallback;
        # bắt buộc phải có 2 tham số: 1 file đích và 1 [fallback file/status code]
        try_files $uri $uri/ /index.html;
        try_files /index.html =404;
    }

    # ---- 2. Cache file tĩnh ----
    location ~* \.(jpg|jpeg|png|gif|webp|svg|ico|css|js|woff2?)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # ---- 3. Reverse proxy tới API ----
    location /api/ {
        limit_req  zone=req_limit burst=20 nodelay;
        limit_conn conn_limit 10;

        proxy_pass http://backend_app/;     # Có "/" cuối → bỏ tiền tố /api/
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection        "";

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
        proxy_send_timeout    60s;

        proxy_cache app_cache;
        proxy_cache_valid 200 10m;
        add_header X-Cache-Status $upstream_cache_status;
    }

    # ---- 4. WebSocket ----
    location /ws/ {
        proxy_pass http://backend_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host       $host;
        proxy_read_timeout 3600s;
    }

    # ---- 5. PHP-FPM ----
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # ---- 6. Khu vực admin: giới hạn IP + mật khẩu ----
    location /admin/ {
        allow 203.0.113.0/24;
        deny  all;
        auth_basic           "Restricted";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }

    # ---- 7. Chặn file ẩn và nhạy cảm ----
    location ~ /\.(?!well-known) {
        deny all;
    }
    location ~* \.(env|git|sql|bak|log)$ {
        deny all;
    }

    # ---- 8. Alias (map URL tới thư mục khác) ----
    location /downloads/ {
        alias /data/files/;         # /downloads/a.zip → /data/files/a.zip
        autoindex on;
    }
}
```

```ad-caution
Mối quan hệ giữa URI và đường dẫn file:
- URI có 2 loại: trỏ thẳng tới file (chỉ cần cấu hình "root"), trỏ tới thư mục (cần cấu hình "index" hoặc "try_files").
- Trong file config nên set "location" có `/` ở cuối path.
```

| Thành phần | Ý nghĩa                                                                                                     |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| `$uri`     | URI hiện tại, chẳng hạn `/about.html`                                                                       |
| `$uri/`    | Kiểm tra URI đó như một thư mục. Nếu thư mục tồn tại, request có thể tiếp tục được xử lý bởi cơ chế `index` |
| `=404`     | Nếu không tìm thấy mục nào phù hợp, trả về HTTP status `404`                                                |

---
### Thứ tự ưu tiên khi khớp `location`

`location` là một directive dùng để xác định cách Nginx xử lý request dựa trên URI của request.

| Cú pháp             | Ý nghĩa                                                                   | Ưu tiên                   |
| ------------------- | ------------------------------------------------------------------------- | ------------------------- |
| `location = /path`  | URL phải khớp chính xác                                                   | 1 (cao nhất)              |
| `location ^~ /path` | Ưu tiên khớp tiền tố dài nhất,  nếu khớp thì không xét regex nữa          | 2                         |
| `location ~ regex`  | Regex phân biệt hoa thường                                                | 3 (theo thứ tự xuất hiện) |
| `location ~* regex` | Regex không phân biệt hoa thường                                          | 3 (theo thứ tự xuất hiện) |
| `location /path`    | Khớp tiền tố (dài nhất thắng, không phụ thuộc thứ tự khai báo các prefix) | 4                         |
| `location /`        | Mặc định, khớp mọi thứ                                                    | 5 (thấp nhất)             |
