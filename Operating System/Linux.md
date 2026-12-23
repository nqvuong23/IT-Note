# Tổng quan

**Linux là gì? Vì sao DevOps & Backend phải biết Linux**

**Linux** là một hệ điều hành mã nguồn mở, được dùng rất nhiều trên:
- Server (máy chủ)
- Cloud (AWS, GCP, Azure…)
- Container (Docker, Kubernetes)
- Hệ thống DevOps / CI-CD / Microservices

Thực chất, khi nói “Linux”, người ta có thể đang nói đến:
- **Linux kernel**: phần lõi điều khiển CPU, RAM, ổ cứng, thiết bị  
- **Linux OS (distro)**: hệ điều hành hoàn chỉnh như Ubuntu, Debian, CentOS, RHEL…

**Sự khác biệt giữa Windows và Linux**

| Windows                                 | Linux                                                                                         |
| --------------------------------------- | --------------------------------------------------------------------------------------------- |
| Phù hợp với người dùng cá nhân          | Dùng cho dev & server                                                                         |
| Tập trung vào giao diện dễ sử dụng      | Thiên về terminal (CLI) sử dụng các lệnh                                                      |
| Nặng                                    | Tốn ít tài nguyên - nhẹ hơn                                                                   |
| Mã nguồn đóng                           | Mã nguồn mở                                                                                   |
| Phần mềm văn phòng, giải trí, game, ... | Cực kỳ phổ biến cho việc triển khai ứng dụng, quản lý server và các nền tảng dịch vụ phần mềm |

**Linux được sinh ra để làm server, được thiết kế từ đầu để:**
- Chạy lâu dài (uptime hàng tháng, hàng năm)
- Ổn định
- Tốn ít tài nguyên
- Dễ tự động hóa
- Quản lý từ xa tốt
- 90% DevOps tools (Docker, Kubernetes, Nginx, Jenkins, Prometheus, Grafana, Ansible, Terraform, Elasticsearch…) native trên Linux
- Bảo mật mạnh mẽ: firewall, phân quyền, mã nguồn mở, ...

**Kernel:** là phần lõi sâu nhất của Linux (và mọi hệ điều hành khác). 
**Kernel** = bộ não điều khiển toàn bộ hệ thống. Nhiệm vụ của kernel là:
- Giao tiếp với phần cứng (CPU, RAM, ổ cứng, network…)
- Quản lý tiến trình (process)
- Quản lý bộ nhớ
- Quản lý thiết bị
- Bảo mật và phân quyền

**Shell:** 
- Là chương trình giao diện dòng lệnh (CLI) đóng vai trò trung gian giữa người dùng và kernel của hệ điều hành.
- `User → Shell → Kernel → Hardware`: Shell nhận lệnh từ người dùng → dịch lệnh sang ngôn ngữ mà máy có thể hiểu được → Shell chuyển lệnh tới Kernel → Kernel thực thi lệnh → Shell trả kết quả lại.
- Các shell phổ biến: 
	- `sh`: lâu đời nhất trong UNIX, rất đơn giản, ít tính năng chủ yếu thường được dùng cho các script khởi động hệ thống cơ bản hoặc môi trường nhúng (như Alpine Linux) nơi tính ổn định POSIX được ưu tiên.
	- `bash`: là một loại shell mặc định phổ biến nhất trong các hệ điều hành giống Unix (Linux, macOS) và Windows (qua Git Bash). Được ưa chuộng nhất cho các tác vụ tự động hóa, script khởi động hệ thống và quản lý server vì nó nhất quán giữa các môi trường.
	- `zsh`: là shell rất mạnh cho interactive usage, autocomplete thông minh, plugin system, theme đẹp. Thường không được dùng trong production script vì nó không có sẵn mặc định trên mọi hệ thống.
- **Interactive shell:** là shell mà người dùng tương tác trực tiếp bằng cách nhập lệnh.
- **Non-interactive shell:** là shell chạy các script `./script.sh`.
- **Login Shell:** là shell được khởi tạo khi user login vào hệ thống, ví dụ: ssh tới server, login vào Linux console, `su - user`, Chạy lệnh ép kiểu: `bash --login` hoặc `zsh -l`. Login shell sẽ load các file theo thứ tự ưu tiên giảm dần sau: `/etc/profile`, `~/.bash_profile`, `~/.bash_login`, `~/.profile`. Các file này thường dùng để: set PATH, set environment variables, setup environment. Mục đích: Thiết lập môi trường làm việc từ đầu (base environment) cho toàn bộ phiên đăng nhập.
- **Non-login shell:** là Shell được sinh ra **bên trong một phiên đã đăng nhập sẵn**, kế thừa môi trường từ shell cha. Shell được tạo khi đang trong hệ thống, mở từ một shell khác. Ví dụ: Mở một cửa sổ Terminal mới trên giao diện GUI (GNOME, KDE...), gõ trực tiếp `bash` hoặc `zsh` từ một terminal đang chạy, `su user` (chỉ đổi UID, không đổi env), Shell thực thi script nền (non-interactive): `./script.sh`. Non-login shell sẽ load `~/.bashrc`, file này thường chứa: alias, function, prompt. Mục đích: Kế thừa các biến môi trường có sẵn và áp dụng các cấu hình riêng cho shell tương tác (alias, prompt, hàm tiện ích).

**Kiểm tra login shell hay non-login shell**:

```shell
echo $0
```

- Nếu kết quả trả về có dấu gạch ngang ở đầu: **`-bash`** hoặc **`-zsh`** $\rightarrow$ Đây là **Login shell**.
- Nếu kết quả trả về chỉ là tên shell: **`bash`** hoặc **`zsh`** $\rightarrow$ Đây là **Non-login shell**.

**Terminal:** là 1 giao diện giống khung cửa sổ cho phép người dùng nhập lệnh vào đó và hiển thị output. Terminal không phải là Shell nên việc xử lý lệnh là do Shell quyết định.

**CLI = Command Line Interface:** là một cách thức tương tác với máy tính bằng cách gõ các lệnh văn bản vào một cửa sổ terminal thay vì sử dụng chuột và các biểu tượng đồ họa (**GUI**).
**Đặc điểm:**
- Không dùng chuột
- Không có nút bấm
- Chỉ có chữ + lệnh

**GUI = Graphical User Interface:** một cách thức tương tác với máy tính bằng cách sử dụng hình ảnh, biểu tượng, cửa sổ và menu, kéo-thả, nhấp chuột, thay vì nhập các dòng lệnh văn bản phức tạp như **CLI**.

**PID (Process Identifier):** Là Mã định danh tiến trình. Mỗi tiến trình (process) đang chạy trên hệ thống đều được cấp một số nguyên duy nhất gọi là PID. Hệ điều hành dùng PID để quản lý, cấp phát tài nguyên và điều khiển tiến trình

**UID (User Identifier):** Mã định danh người dùng. Một số nguyên duy nhất đại diện cho một tài khoản người dùng trên hệ thống._Quy ước phổ biến:_ `UID = 0` luôn là tài khoản **root** (quyền quản trị cao nhất). Các tiến trình chạy dưới danh nghĩa của UID nào thì sẽ có quyền hạn của người dùng đó.

**GID (Group Identifier)**: Mã định danh nhóm. Tương tự UID, nhưng đại diện cho một nhóm người dùng (user group). GID giúp phân quyền tập trung cho nhiều người dùng cùng lúc

**SID (Session ID)**: Trong ngữ cảnh của Linux/Unix. Mã định danh phiên làm việc. Một phiên (Session) gồm một hoặc nhiều nhóm tiến trình (Process Groups). Ví dụ: khi bạn mở một terminal hoặc đăng nhập SSH, một session mới được tạo với SID riêng để quản lý các tiến trình con bên trong.

**Systemd**: 
- Là Hệ thống khởi động và quản lý dịch vụ hệ thống + dịch vụ khác (Init system / Service manager) **mặc định và phổ biến nhất** trên hầu hết các bản phân phối Linux hiện đại (Ubuntu, Debian, Red Hat/CentOS/Rocky, Fedora, Arch Linux, openSUSE...). Nhưng nó **không phải là service manager duy nhất**.

- Khi máy tính khởi động, nhân Linux nạp `systemd` đầu tiên (`PID = 1`). `systemd` chịu trách nhiệm khởi động toàn bộ các dịch vụ hệ thống khác, quản lý vòng đời tiến trình (start, stop, restart), quản lý gắn kết ổ đĩa, mạng và nhật ký (thông qua lệnh `systemctl` và `journalctl`). 

- Bản chất của `systemd` không phân biệt dịch vụ thuộc nhân/hệ thống hay do người dùng tự cài. Mọi ứng dụng có thể chạy nền đều có thể được `systemd` quản lý dưới dạng một **service unit** (tệp cấu hình đuôi `.service`).

- Khi bạn chạy lệnh như `apt install nginx` hoặc `dnf install docker`, bộ cài đặt sẽ tự động sinh và đặt file `.service` vào `/lib/systemd/system/` (hoặc `/usr/lib/systemd/system/`). Lúc này bạn điều khiển chúng bình thường qua:

```shell
sudo systemctl start nginx
sudo systemctl enable docker
```

- **Ứng dụng do bạn tự viết (Node.js, Go, Python, Spring Boot...):** Bạn chỉ cần tạo một file service tùy chỉnh đặt tại `/etc/systemd/system/my-app.service`:

```ini
[Unit]
Description=My Custom Backend App
After=network.target

[Service]
User=myuser
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/node /opt/myapp/index.js
Restart=always

[Install]
WantedBy=multi-user.target
```

- Sau đó, bạn hoàn toàn có thể dùng `systemctl` để start, stop, restart, tự động chạy lại khi crash (`Restart=always`), hoặc khởi động cùng hệ thống (`enable`).

**systemd-journald:**
- là daemon ghi nhật ký (log) hệ thống chuyên trách đi kèm của `systemd`. Nó chịu trách nhiệm thu thập, lập chỉ mục (index) và lưu trữ toàn bộ dữ liệu nhật ký từ hạt nhân (kernel), các tiến trình dịch vụ (service do systemd quản lý), initramfs đến `stdout`/`stderr` của các service người dùng. Mặc định có sẵn trên Linux vì đi kèm với systemd.

- `systemd-journald` lưu log dưới dạng **nhị phân có cấu trúc (structured binary format)**.

- Không tập trung nhiều về gửi log qua mạng tới log server. Nên dùng syslog cho cái này.

- Nguồn dữ liệu: 
	- Socket `/run/systemd/journal/stdout`: Khi `systemd` khởi động một tiến trình dịch vụ (service unit), nó nối trực tiếp luồng `stdout` và `stderr` của tiến trình vào socket này. 
	- Unix Domain Socket `/run/systemd/journal/socket` (Native API): Nhận log trực tiếp từ các thư viện hỗ trợ systemd API
	- Socket `/dev/log` (Syslog Emulation): Trên hệ thống chạy systemd, `/dev/log` thực chất là một symlink trỏ tới `/run/systemd/journal/dev-log`. Mọi ứng dụng gọi hàm C chuẩn `syslog()` đều được `journald` chặn và lưu lại trước khi forward sang `rsyslog`/`syslog-ng` (nếu có cấu hình).
	- **Linux Kernel Log Buffer (`/dev/kmsg`):** Đọc liên tục các thông điệp từ kernel ring buffer, ghi nhận các sự kiện phần cứng, driver và crash.
	- **Audit Subsystem:** Thu thập các thông điệp bảo mật từ Linux Kernel Audit Framework nếu được kích hoạt.

- Vì file log là định dạng nhị phân, người dùng không thể dùng `cat`, `grep` hay `less` trực tiếp lên file mà phải thông qua công cụ đọc `journalctl`

- **Cơ chế chuyển tiếp (Forwarding)**: `systemd-journald` không nhằm mục đích thay thế hoàn toàn các hệ thống quản lý log tập trung. Thay vào đó, nó hoạt động như lớp đệm thu thập đầu tiên và hỗ trợ chuyển tiếp. 

**Ví dụ**: Qua cấu hình `ForwardToSyslog=yes`, journald hứng toàn bộ stdout/stderr của các service và forward log sang `rsyslog` (socket `/run/systemd/journal/syslog`). Tại đây, `rsyslog` hoặc `syslog-ng` có thể ghi ra `/var/log/syslog` hoặc tiếp tục định tuyến qua mạng về ELK/Loki/Splunk.

```
[Ứng dụng / Kernel / Services]
                     |
                     │ (stdout / stderr)
                     ▼
             [ systemd-journald ]
             ┌───────┴────────────────────────┐
             ▼                                ▼
   [ Ghi file nhị phân ]             [ Forwarding qua socket /run/systemd/journal/syslog ]
(/var/log/journal/...)                        │
                                  ┌───────────┼───────────┐
                                  ▼           ▼           ▼
                                /dev/ttyX    Wall      Syslog
                               (Console)   (Broadcast) (/run/systemd/journal/syslog)
                                                          │
                                                          ▼
                                                  [ rsyslog / syslog-ng ]
                                                          │
                                                          ▼
                        Ghi file text (/var/log/...) hoặc gửi qua server log tập trung (SIEM/ELK/Loki/Splunk)
```

- Mọi log của các dịch vụ do systemd quản lý như Nginx và Docker có tự động được `journald` thu thập hết không? --> **KHÔNG phải tất cả**
	- **Các log do journald tự động thu thập**: Log vòng đời dịch vụ do chính `systemd` ghi nhận (bắt đầu, kết thúc, crash, exit code...). Dữ liệu được tiến trình đó bắn ra **chuẩn `stdout` (File Descriptor 1)** hoặc **`stderr` (File Descriptor 2)**.Dữ liệu được tiến trình chủ động gửi qua socket `/dev/log` (hàm `syslog()`) hoặc native socket của systemd.
	- **Các log journal không thể tự thu thập**: Error Log chi tiết của ứng dụng.
	- **Nguyên nhân**: Một số file cấu hình của các dịch vụ mặc định sẽ tự chỉ định rõ đường dẫn ghi log ra tệp text riêng bằng I/O file thông thường, dịch vụ đó sẽ tự mở các file này và ghi log trực tiếp, **không đẩy qua stdout/stderr**, do đó `journald` không thể tóm được.
	- **Muốn gom về journald?** Bạn phải cấu hình lại trong file config để dịch vụ đẩy log ra syslog/journald, hoặc trỏ output về `/dev/stdout` và `/dev/stderr`

**Syslog:** 
- `syslog` vừa là một chuẩn kỹ thuật (RFC 5424) chịu trách nhiệm gom, lọc và lưu trữ các thông báo log từ hạt nhân (kernel), phần cứng và các ứng dụng vào các file log (thường nằm trong thư mục `/var/log/syslog`)
- Một số logging **syslog daemon** truyền thống phổ biến: `rsyslog`, `syslog-ng`
- Mặc dù mặc định các dịch vụ như Nginx và Docker thường ghi log ra các vị trí riêng, bạn có thể dễ dàng cấu hình để chúng gửi trực tiếp vào syslog daemon.
- syslog và systemd-journald (chính là lệnh `journalctl`): cả hai cùng chạy song song và bổ trợ cho nhau.
- Định dạng lưu trữ: plain text 
```shell
/var/log/
├── syslog       # Log hệ thống tổng quát
├── auth.log     # Log xác thực, đăng nhập
├── kern.log     # Log kernel, nếu được cấu hình
└── ...
```
- Nguồn thu thập log: 
	- Unix Domain Sockets: Nhận log định dạng theo chuẩn syslog qua UNIX Socket `/dev/log` hoặc cổng mạng UDP/TCP 514.
	- Linux Kernel Log Buffer: Các thông báo từ kernel (lỗi phần cứng, driver, tường lửa iptables/nftables, dmesg, OOM-killer) được lưu trong bộ đệm vòng (ring buffer) của kernel (`/proc/kmsg`, `/dev/kmsg`).
	- `systemd-journald`: Journald chuyển tiếp (forwarding) log sang socket syslog.
- Gửi log qua mạng: rất mạnh, được thiết kế từ đầu để gửi log về log server tập trung (SIEM/ELK/Loki/Splunk)
- Không phải mặc định có sẵn trên Linux distro giống như **journald**, phải cài thêm nếu không có.
- Cấu hình thường nằm ở: `/etc/rsyslog.conf`, `/etc/rsyslog.d/`

| Tiêu chí                 | journald                                                 | rsyslog                                                                      |
| ------------------------ | -------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Vai trò chính            | Thu thập và lưu log của hệ thống systemd                 | Thu thập, xử lý, lọc, định tuyến và chuyển tiếp log                          |
| Định dạng lưu trữ        | Journal nhị phân có cấu trúc                             | Thường là text, nhưng hỗ trợ nhiều đầu ra                                    |
| Vị trí log               | `/run/log/journal/` hoặc `/var/log/journal/`             | Thường là `/var/log/syslog`, `/var/log/auth.log` hoặc các file theo cấu hình |
| Truy vấn log             | `journalctl`                                             | `grep`, `less`, `tail`, `awk` và các công cụ xử lý text                      |
| Metadata                 | Phong phú, tích hợp thông tin service, PID, UID, unit... | Có thể lọc theo facility, severity, program và các thuộc tính khác           |
| Lọc và định tuyến        | Có các tùy chọn lọc, giới hạn mức log                    | Rất linh hoạt với rules và các module                                        |
| Gửi log đến server từ xa | Cần cơ chế hoặc thành phần chuyển tiếp phù hợp           | Hỗ trợ trực tiếp các giao thức syslog và nhiều đầu ra                        |
| Xoay vòng log            | Quản lý journal, giới hạn dung lượng và retention        | Thường phối hợp với `logrotate` khi ghi file                                 |
| Tích hợp systemd         | Tích hợp sâu                                             | Thường nhận log từ journald hoặc các nguồn syslog khác                       |

**Các phím tắt trên CLI của Ubuntu**

| Phím tắt           | Chức năng                                         |
| ------------------ | ------------------------------------------------- |
| `Ctrl + C`         | Dừng lệnh đang chạy.                              |
| `Ctrl + Z`         | Tạm dừng tiến trình hiện tại và đưa nó vào nền.   |
| `Ctrl + D`         | Đăng xuất khỏi terminal / kết thúc đầu vào (EOF). |
| `Ctrl + L`         | Xóa màn hình (giống `clear`).                     |
| `Ctrl + A`         | Di chuyển con trỏ về đầu dòng.                    |
| `Ctrl + E`         | Di chuyển con trỏ về cuối dòng.                   |
| `Ctrl + U`         | Xóa từ con trỏ đến đầu dòng.                      |
| `Ctrl + K`         | Xóa từ con trỏ đến cuối dòng.                     |
| `Ctrl + W`         | Xóa 1 từ phía trước con trỏ.                      |
| `Ctrl + Y`         | Dán đoạn đã cắt bằng `Ctrl + U/W/K`.              |
| `Ctrl + R`         | Tìm lại lệnh cũ trong lịch sử.                    |
| `Tab`              | Tự động hoàn thành lệnh/tên file.                 |
| `Up / Down Arrow`  | Dùng lại lệnh đã gõ trước/sau đó.                 |
| `Alt + B`          | Di chuyển lùi một từ.                             |
| `Alt + F`          | Di chuyển tới trước một từ.                       |
| `Ctrl + Shift + C` | Copy                                              |
| `Ctrl + Shift + V` | Paste                                             |

**Tips && Tricks**

- **Gợi ý nhập:** nhấn phím `tab` 1 hoặc 2 lần (auto complete)
- **Xem lại câu lệnh trước đó:** Mũi tên đi lên hoặc xuống nếu quay lại câu lệnh hiện tại.
- Dùng `ctrl + a` hoặc `ctrl + e` để di chuyển đến đầu hoặc cuối command.
- **Xem cách dùng 1 lệnh bất kỳ**: `man [command]` hoặc `[command] --help`
- Chạy nhiều lệnh trên 1 dòng: dùng toán tử `&&`, hoặc có thể là `|`, hoặc `;` hoặc `||`

```shell
# command1 chạy trước -> nếu command1 chạy thành công -> chạy tiếp command2, nếu command1 thất bại -> không chạy command2
command1 && command2

# command2 vẫn sẽ chạy cho dù command1 chạy có thành công hay không
command1 ; command2

# truyền output của command1 làm input của command2 (pipeline)
command1 | command2

# chạy command 2 chỉ khi command1 thất bại
command1 || command2
```

- Tạo shortcut cho 1 lệnh dài và thường xuyên sử dụng (Alias) (chỉ có hiệu lực tạm thời --> mất sau khi reboot): 

```shell
# Tạo Alias
alias [name]='[command]'

# Xem tất cả Alias hiện tại
alias

# Xóa Alias
unalias [name]
```

Ví dụ:

```shell
alias ll='ls -la'
```

- Chạy 1 lệnh nhưng bỏ qua các alias hoặc function cùng tên, ví dụ có 1 alias là `alias ls='ls --color=auto'` nếu chạy lệnh `ls` thông thường thì thực tế nó sẽ chạy `ls --color=auto`, tương tự với trường hợp functuon cùng tên lệnh. Vậy nên nếu muốn chạy command gốc không bị override thì dùng lệnh `command`

```shell
# Syntax
command [options] command_name [arguments]

# option 0: ko có option --> chạy lệnh gốc không bị override
command ls

# option 1: dùng để kiểm tra command có tồn tại hay không. Nếu command không tồn tại --> không in gì và exit code ≠ 0
command -v git

# option 2: chạy lệnh gốc an toàn hơn bằng cách dùng PATH mặc định
command -p ls
```

---
# Hệ sinh thái Linux

**Linux Distro là gì?**

**Linux thực chất chỉ là “kernel” (nhân hệ điều hành)** do Linus Torvalds phát triển. Nhưng để một người dùng có thể sử dụng được, cần thêm rất nhiều thứ như:
- Trình quản lý gói (apt, dnf, pacman, …)
- Thư viện hệ thống
- Giao diện đồ họa (GNOME, KDE,…)
- Bộ cài phần mềm mặc định
- Công cụ quản lý hệ thống
- Trình cài đặt (installer)

👉 Một **Linux Distribution (Linux Distro)** =  
**Linux kernel + phần mềm + tool + triết lý thiết kế riêng**

**Vì sao có nhiều bản phân phối như vậy?**

Mỗi distro được tạo ra để phục vụ **đối tượng khác nhau**:

|Mục tiêu|Distro|
|---|---|
|Người mới, dễ dùng|Ubuntu, Linux Mint|
|Server, ổn định lâu dài|Debian, RHEL, AlmaLinux|
|Doanh nghiệp, trả phí|RHEL (Red Hat)|
|Bảo mật cao, pentest|Kali Linux|
|Tùy biến 100%, học sâu|Arch Linux|
|Nhẹ, máy yếu|Lubuntu, Alpine Linux|

**Khác nhau chủ yếu ở:**
- Trình quản lý gói
- Chu kỳ cập nhật
- Độ ổn định
- Hệ sinh thái phần mềm
- Triết lý thiết kế

```
                         Linux ecosystem
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
     Debian                 Red Hat                SUSE
     family                 family                family
        │                      │                      │
   ┌────┼────┐            ┌────┼────┐          ┌─────┴─────┐
   │    │    │            │    │    │          │           │
Debian Ubuntu Mint       Fedora RHEL Rocky    openSUSE     SLES
        │                  │      │
    ┌───┼────┐             │   AlmaLinux
    │   │    │             │
   Kali Pop  Zorin      CentOS
        │
    Raspberry Pi OS


   Arch                  Gentoo          Slackware       Alpine
    │                       │                 │              │
 ┌──┼────┐              derivatives       derivatives    containers
 │  │    │
Arch Manjaro
     │
 EndeavourOS
 Garuda
 CachyOS
```

1. **Debian** – Gốc rễ của nhiều distro, là một trong những distro lâu đời và ổn định nhất. 

**Đặc điểm:**
- Cực kỳ ổn định (nổi tiếng về stability)
- Được dùng nhiều cho server
- Cập nhật chậm nhưng an toàn
- Là “cha” của Ubuntu
- `apt`
- package `.deb`
- community-driven

**Ưu điểm:**
- Rất ổn định cho hệ thống production
- Ít lỗi vặt
- Miễn phí và open-source hoàn toàn

**Nhược điểm:**
- Giao diện và trải nghiệm không thân thiện bằng Ubuntu
- Phần mềm thường không phải bản mới nhất

2. **Ubuntu** – được xây dựng trên Debian, nhưng dễ sử dụng hơn rất nhiều, cực kỳ phổ biến và được dùng rất nhiều để deploy hệ thống server, ứng dụng, dịch vụ, ...

**Đặc điểm:**
- Dễ cài đặt, dễ dùng
- Cộng đồng lớn nhất
- Được hỗ trợ mạnh bởi Docker, Kubernetes, AWS, GCP, Azure
- Là tiêu chuẩn thực tế trong DevOps

**Ưu điểm:**
- Cực kỳ phổ biến (pho biến nhất trên server + cloud)
- Tài liệu cực nhiều
- Package manager: `apt` rất dễ dùng
- Hầu như mọi công cụ DevOps đều có bản cho Ubuntu

**Nhược điểm:**
- Không ổn định tuyệt đối như Debian (vì update nhiều hơn)
- Một số người không thích Snap

3. **Kali Linux:** được xây dựng trên Debian, tập trung vào
- penetration testing
- security auditing
- digital forensics
- cybersecurity

4. **RHEL** (Red Hat Enterprise Linux) – Distro cao cấp cho các công ty lớn, data center, ngân hàng

**Đặc điểm:**
- Rất ổn định và bảo mật
- Có hỗ trợ kỹ thuật trả phí
- Chu kỳ update dài (10 năm)

**Ưu điểm:**
- Doanh nghiệp rất nhiều dùng
- Trở thành DevOps/Cloud engineer rất cần biết
- Dùng trong ngân hàng, tập đoàn

**Nhược điểm:**
- Khó hơn Ubuntu
- Không “thân thiện” với người mới
- Thiên về server

5. **Arch Family:** rất phổ biến trong desktop Linux.

---
# Cấu trúc thư mục của Linux 

Linux tuân theo một chuẩn gọi là:

> **FHS – Filesystem Hierarchy Standard**

- Mọi distro (Ubuntu, Debian, RHEL, Arch…) đều có cấu trúc thư mục rất giống nhau

![[Pasted image 20260304084045.png]]

**`/` – Root directory**: Là gốc của toàn bộ hệ thống Linux

**`/bin` – Binary executables**: Chứa các **lệnh cơ bản** để hệ thống hoạt động: `ls`, `cp`, `mv`, `cat`, `rm`, ...

**`/sbin` – System binary**: Chứa các lệnh dành cho **administrator (root)** như: `reboot`, `shutdown`, `ifconfig`, `iptables`, ...

**`/etc`**: cực kỳ quan trọng, nơi chứa **các file cấu hình chính của hệ thống và service**, 90% các cấu hình server nằm trong đây

Ví dụ:

| File / Folder                           | Chức năng                                                                                                                                               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/etc/hosts`                            | Mapping IP – Domain                                                                                                                                     |
| `/etc/passwd`                           | Thông tin người dùng                                                                                                                                    |
| `/etc/group`                            | Thông tin nhóm                                                                                                                                          |
| `/etc/ssh/sshd_config`                  | Cấu hình SSH                                                                                                                                            |
| `/etc/nginx/`                           | Config Nginx                                                                                                                                            |
| `/etc/mysql/`                           | Config MySQL                                                                                                                                            |
| `/etc/systemd/`                         | Service                                                                                                                                                 |
| `/etc/profile`                          | Áp dụng toàn hệ thống, thiết lập các biến môi trường chung như `PATH`, `USER`, `HOSTNAME`, và các cấu hình mặc định cho các user.                       |
| `/etc/sysctl.conf` và `/etc/sysctl.d/*` | điều chỉnh các tham số hạt nhân (kernel parameters) của Linux khi hệ thống đang chạy (runtime) và đảm bảo các thiết lập này vẫn tồn tại sau khi reboot. |

**`/home` – Thư mục người dùng**: Mỗi user có 1 thư mục riêng

**`/root` – Home của user root**

**`/var` – Dữ liệu thay đổi liên tục**: Chứa dữ liệu được ghi liên tục trong quá trình chạy

| Thư mục      | Dùng cho              |
| ------------ | --------------------- |
| `/var/log`   | Chứa log              |
| `/var/www`   | Web files (PHP, HTML) |
| `/var/lib`   | Data database         |
| `/var/cache` | File cache            |
| `/var/spool` | Mail, queue           |

**`/usr` – phần mềm và thư viện người dùng**: chứa phần mềm chuẩn của hệ thống + các phần mềm/package mà trình quản lý gói (apt, yum, pacman…) cài vào đây 

```
/usr/bin   -> các lệnh như git, python, node, curl...
/usr/sbin  -> các dành cho root: `useradd`, `iptables`, `sshd`...
/usr/lib   -> thư viện chương trình
/usr/share -> Dữ liệu không phụ thuộc kiến trúc CPU (man, fonts, docs...)
/usr/local -> phần mềm bạn tự cài bằng trình quản lý gói
```

**`/lib` và `/lib64` – Thư viện cho chương trình**

**`/boot` – Dùng khi khởi động**

**`/dev`**: 
- là thư mục chứa các **device files** (tệp thiết bị) - đại diện cho phần cứng và một số thiết bị ảo trong hệ thống.
- Trong Linux, triết lý "**mọi thứ đều là file**" (everything is a file) được thể hiện rõ nhất ở đây: thay vì giao tiếp trực tiếp với phần cứng qua các API phức tạp, chương trình có thể đọc/ghi vào các file trong `/dev` như file bình thường.
- **Không có dữ liệu file thật**: Các file trong `/dev` không chứa dữ liệu như file văn bản - chúng là "cổng giao tiếp" (interface) tới driver của kernel.
- **Được quản lý tự động**: Kernel kết hợp với `udev` (device manager) sẽ tự động tạo/xóa file thiết bị khi phần cứng được cắm vào hoặc rút ra (hot-plug).
- **Là devtmpfs**: Giống `/run`, `/dev` cũng thường được mount là một filesystem ảo (`devtmpfs`), tồn tại trong RAM và được tạo lại mỗi lần boot bởi kernel.

| File                                       | Chức năng                                                             |
| ------------------------------------------ | --------------------------------------------------------------------- |
| `/dev/null`                                | "Hố đen" — ghi gì vào cũng biến mất, dùng để loại bỏ output không cần |
| `/dev/zero`                                | Đọc ra sẽ luôn nhận byte `0x00` vô hạn                                |
| `/dev/random`, `/dev/urandom`              | Nguồn sinh số ngẫu nhiên                                              |
| `/dev/sda`, `/dev/sdb`...                  | Ổ đĩa vật lý (SATA/USB)                                               |
| `/dev/sda1`, `/dev/sda2`...                | Các phân vùng (partition) của ổ đĩa                                   |
| `/dev/nvme0n1`                             | Ổ SSD chuẩn NVMe                                                      |
| `/dev/tty`, `/dev/tty1`...                 | Terminal (bàn phím/màn hình ảo)                                       |
| `/dev/pts/0`, `/dev/pts/1`...              | Pseudo-terminal (dùng khi mở terminal trong SSH, terminal emulator)   |
| `/dev/loop0`, `/dev/loop1`...              | Loop device — gắn file ảnh (.iso, .img) như một ổ đĩa                 |
| `/dev/shm/`                                | Vùng nhớ chia sẻ (shared memory), dùng tmpfs                          |
| `/dev/stdin`, `/dev/stdout`, `/dev/stderr` | Trỏ tới input/output/error của tiến trình hiện tại                    |
| `/dev/usb`                                 | USB                                                                   |

**`/proc` – Thông tin hệ thống**: Đây là **file ảo do kernel tạo ra**

**`/sys` – Giao tiếp kernel + thiết bị**: Giống `/proc` nhưng cho thiết bị, firmware, power, kernel params.

**`/tmp` – File tạm**: Chứa file tạm thời như: các file bị xóa sau khi reboot, các file mà ai cũng có quyền ghi.

**`/opt` – Phần mềm cài thêm**: Dùng để chứa dịch vụ không phải mặc định, chứa phần mềm **tự cài thêm / bên thứ ba / custom / portable**

**`/mnt` & `/media` – Mount ổ cứng**: Dùng để mount USB, ổ đĩa rời, ...

**`/srv` – Dữ liệu cho server**

`/run`: 
- là một thư mục hệ thống dùng để lưu **dữ liệu runtime (thời gian chạy)** của hệ thống kể từ lúc khởi động (boot). Đây là nơi các chương trình lưu thông tin trạng thái **tạm thời** cần thiết trong quá trình hoạt động.
- **Là tmpfs (bộ nhớ tạm)**: `/run` thường được mount như một filesystem kiểu `tmpfs`, nghĩa là nó nằm trong RAM chứ không ghi xuống ổ đĩa. Vì vậy dữ liệu trong `/run` sẽ **mất hết khi khởi động lại máy**.
- **Được tạo mới mỗi lần boot**: Ngay từ giai đoạn đầu của quá trình khởi động, hệ thống sẽ tạo lại `/run` từ đầu (trống rỗng), sau đó các tiến trình sẽ ghi dữ liệu vào đó khi chúng khởi chạy.
- Thông thường khi 1 service đang running `systemctl is-active [service] = active` thì nó tự tạo thư mục `/run/[service]/...`. Nhưng khi chạy `systemctl stop/disable [service]` thì service dừng hoạt động và **tự động dọn dẹp (xóa bỏ) các file trạng thái của nó trong `/run`**.

**Các file cấu hình liên quan của Bash và Zsh**:

- Bash:

| File               | Phạm vi       | Thời điểm được đọc                                      | Mục đích                                   |
| ------------------ | ------------- | ------------------------------------------------------- | ------------------------------------------ |
| `/etc/profile`     | System-wide   | Khi login shell khởi động                               | Cấu hình môi trường chung cho tất cả users |
| `~/.bash_profile`  | User-specific | Khi login shell khởi động                               | Cấu hình Bash login shell                  |
| `~/.bash_login`    | User-specific | Khi login shell khởi động, nếu không có `.bash_profile` | File thay thế `.bash_profile`              |
| `~/.profile`       | User-specific | Khi login shell khởi động, nếu không có hai file trên   | Cấu hình môi trường login shell            |
| `~/.bashrc`        | User-specific | Khi interactive non-login shell khởi động               | Alias, function, prompt, shell options     |
| `~/.bash_logout`   | User-specific | Khi login shell kết thúc                                | Thực hiện các thao tác cleanup             |
| `/etc/bash.bashrc` | System-wide   | Khi interactive Bash khởi động (trên các distro hỗ trợ) | Cấu hình chung cho interactive Bash        |

- `~/.bash_profile` (ưu tiên số 1), `~/.bash_login` (ưu tiên số 2), `~/.profile` (ưu tiên số 3): Nơi thiết lập biến môi trường và các cấu hình cá nhân cho người dùng hiện tại. Được gọi tùy vào mức độ ưu tiên (mỗi lần chỉ gọi 1 file, nếu file kia ko được thì qua file khác). Dùng khi đăng nhập vào hệ thống (ví dụ qua SSH hoặc gõ username/password ở màn hình đen TTY).
- `~/.bashrc`: Dùng khi khởi động một Interactive Non-login Shell. Chứa định nghĩa Alias (Tên viết tắt), tùy chỉnh dấu nhắc lệnh (Prompt - PS1), thiết lập biến môi trường cục bộ.
- Một thực tế phổ biến là trong `~/.bash_profile` có đoạn:

```bash
if [ -f ~/.bashrc ]; then
    source ~/.bashrc
fi
```
-> Mục đích: khi login shell khởi động, nó cũng nạp các cấu hình interactive được đặt trong `.bashrc` (dù file này dùng cho non-login interactive).

- Zsh

|File|Phạm vi|Thời điểm được đọc|Mục đích|
|---|---|---|---|
|`/etc/zshenv`|System-wide|Mọi lần khởi động Zsh|Environment variables cơ bản|
|`~/.zshenv`|User-specific|Mọi lần khởi động Zsh|Environment variables của user|
|`/etc/zprofile`|System-wide|Khi login shell khởi động|Cấu hình login shell|
|`~/.zprofile`|User-specific|Khi login shell khởi động|Environment variables, PATH|
|`/etc/zshrc`|System-wide|Khi interactive shell khởi động|Cấu hình interactive shell|
|`~/.zshrc`|User-specific|Khi interactive shell khởi động|Alias, function, prompt, plugin|
|`/etc/zlogin`|System-wide|Khi login shell khởi động|Các tác vụ sau khi cấu hình login|
|`~/.zlogin`|User-specific|Khi login shell khởi động|Các tác vụ sau khi cấu hình login|
|`/etc/zlogout`|System-wide|Khi login shell kết thúc|Cleanup|
|`~/.zlogout`|User-specific|Khi login shell kết thúc|Cleanup của user|

Zsh có hệ thống file cấu hình phân chia rõ ràng hơn Bash. Đặc biệt, `.zshenv` được đọc trong mọi trường hợp, kể cả khi chạy script Zsh không tương tác.

---
# Làm việc với file & thư mục

`pwd` – Hiển thị đường dẫn tuyệt đối của thư mục hiện tại.

`ls` – liệt kê file, thư mục

```shell
ls [option] [vị trí file/folder]
```

```shell
ls      # liệt kê các file/folder thư mục hiện tại ngoại trừ các file/folder ẩn (bắt đầu bằng ".")
ls -a   # Hiển thị tất cả các file/folder, bao gồm cả các file/folder ẩn
ls -l   # Xem dạng chi tiết (quyền, owner, size, date…)
ls -i   # Hiển thị inode number của mỗi file/directory trên Linux
ls -h   # Hiển thị kích thước tệp tin theo định dạng dễ đọc (ví dụ: KB, MB, GB) thay vì chỉ in ra byte (đi chung với -l, -s)
ls -t   # Sắp xếp các tệp tin theo thời gian thay đổi bắt đầu từ lúc gần nhất cho đến thay đổi lâu nhất
ls -R   # đệ quy - hiển thị toàn bộ kể cả file/folder con của folder
```

`tree` – Hiển thị cây thư mục (cần cài package thêm)

`cd` – di chuyển giữa các thư mục thư mục

```shell
cd [vị trí thư mục muốn di chuyển tới]
```

```shell
cd /           # Di chuyển tới thư mục gốc (root)
cd ~           # Di chuyển tới thư mục home của user hiện tại 
cd ~name       # Di chuyển tới thư mục home có tên là name
cd .           # Thư mục hiện tại
cd ..          # Di chuyển lên một cấp so với thư mục hiện tại
cd ../../      # Di chuyển lên hai cấp so với thư mục hiện tại
cd -           # Quay lại thư mục trước đó
cd home/admin/ # Di chuyển đến thư mục `home/admin/` từ thư mục hiện tại
```

- **Đường dẫn tuyệt đối:** Xác định đầy đủ toàn bộ đường dẫn từ thư mục gốc (ký hiệu `/`) đến nơi cần định vị.
- **Đường dẫn tương đối:** Là đường dẫn được tính từ vị trí hiện tại đến vị trí cần định vị.

`mkdir` – tạo folder mới

```shell
mkdir [folder name]     # Tạo thư mục mới ở vị trí hiện tại
mkdir -p [folder name]  # Tạo thư mục mới nhiều cấp, không bị lỗi nếu folder đã tồn tại
mkdir -v [folder name]  # In ra thông điệp cho mỗi folder được tạo
mkdir -m [folder name]  # Tạo folder mới và thiết lập quyền truy cập
```

`touch` – tạo file rỗng hoặc cập nhật thời gian chỉnh sửa của tệp tin nếu nó đã tồn tại.

```shell
touch [file]            # Tạo 1 file rỗng
touch [file 1] [file 2] # Tạo nhiều file rỗng
touch -c [file]        # Chỉ cập nhật thời gian truy cập, không tạo file mới
touch -t 202404071530 [file] # Đặt thời gian chỉnh sửa của file thành 07/04/2024 15:30.
```

`cp` – sao chép tệp tin hoặc thư mục từ một vị trí sang một vị trí khác.

```shell
cp [tùy chọn] [nguồn] [đích]
```

```shell
cp -p [nguồn] [đích] # Giữ nguyên quyền sở hữu, thời gian và thuộc tính của tệp tin khi sao chép
cp -r [nguồn] [đích] # Sao chép thư mục (đệ quy) và các tệp tin con bên trong
cp -v [nguồn] [đích] # Hiển thị chi tiết từng tệp tin/thư mục đang được sao chép.
cp -f [nguồn] [đích] # Ép buộc sao chép và ghi đè nếu tệp tin trùng tên mà không yêu cầu xác nhận.
cp -i [nguồn] [đích] # Hỏi xác nhận trước khi ghi đè lên tệp tin đã tồn tại ở đích.
cp -u [nguồn] [đích] # Chỉ sao chép khi tệp tin nguồn mới hơn tệp tin đích, hoặc tệp tin đích chưa tồn tại.
cp -n [nguồn] [đích] # Không ghi đè lên tập tin đã tồn tại, không báo lỗi
```

```sh
SOURCE_DIR_NAME="./app"
DESTINATION_DIR_NAME="/var/lib/app"

# Sao chép cả thư mục "app" và nội dung bên trong
cp -r "${SOURCE_DIR_NAME}" "${DESTINATION_DIR_NAME}"
# Chỉ sao chép nội dung bên trong, không bao gồm thư mục "app"
cp -r "${SOURCE_DIR_NAME}/." "${DESTINATION_DIR_NAME}"
```

`mv` – di chuyển và đổi tên file/folder 

```shell
mv [tùy chọn] [nguồn] [đích]
```

```shell
mv [file1] [file 2] # Đổi tên file1 thành file2 trong cùng thư mục hiện tại
mv -i [nguồn] [đích] # Xác nhận trước khi ghi đè lên tệp tin đích đã tồn tại
mv -u [nguồn] [đích] # Chỉ di chuyển/ghi đè tệp tin nguồn khi nó mới hơn tệp tin đích, hoặc tệp tin đích chưa tồn tại.
mv -n [nguồn] [đích] # Không ghi đè lên bất kỳ tệp tin đích nào đã tồn tại.
mv -f [nguồn] [đích] # Ghi đè tệp tin đích mà không cần hỏi xác nhận
mv -v [nguồn] [đích] # Hiển thị thông báo đã di chuyển file nào
```

```sh
SOURCE_DIR_NAME="./app"
DESTINATION_DIR_NAME="/var/lib/app"

# Mặc định lệnh `mv` đã hỗ trợ recursive nên không cần thêm option `-r`

# Di chuyển cả thư mục "app" và nội dung bên trong
mv "${SOURCE_DIR_NAME}" "${DESTINATION_DIR_NAME}"
# Chỉ di chuyển nội dung bên trong, không bao gồm thư mục "app". Lưu ý: nó không di chuyển các file ẩn (bắt đầu bằng `.`)
mv "${SOURCE_DIR_NAME}/*" "${DESTINATION_DIR_NAME}"

# 
```

`rm` - Xóa file/folder. Lưu ý: sau khi xóa với lệnh `rm` thì file/folder không di chuyển vào Thùng rác (Trash) nên rất khó để phục hồi.

```shell
rm [-r/-R] [file/folder] # Đệ quy - Xóa thư mục và tất cả nội dung bên trong
rm -i [file/folder] # Xác nhận trước khi xóa mỗi file/folder
rm -f [file/folder] # Xóa file/folder không cần xác nhận
rm -d [folder] # Xóa 1 thư mục rỗng, tương đương với lệnh rmdir
rm -v [file/folder] # Hiển thị thông báo đã xóa file nào
```

`rmdir` - Xóa thư mục rỗng

```shell
rmdir -p [folder] # Xóa thư mục rỗng và các các thư mục tổ tiên của nó nếu chúng rỗng
rmdir -v [folder] # Hiển thị thông báo sau khi xóa folder nào
```

`stat` – Xem thông tin chi tiết file/folder

`file` – Xác định kiểu file

`tar`, `zip`, `unzip`, `gzip` - nén, giải nén file

`tar` - tạo các tệp lưu trữ (archive files), thường được gọi là **tarball**, và thường được dùng để đóng gói toàn bộ thư mục. Tệp `tar` không nén, mà chỉ gộp nhiều tệp/thư mục thành một tệp duy nhất. Nó thường được kết hợp với các công cụ nén (như `gzip` hoặc `bzip2`).

```shell
tar [OPTIONS] [Tên_tệp_archive] [Tệp/Thư mục Nguồn]
```

|**Option**|**Ý nghĩa**|**Công dụng**|
|---|---|---|
|**`-c`**|**C**reate|**Tạo** một tệp archive mới.|
|**`-x`**|E**x**tract|**Giải nén** (trích xuất) các tệp từ archive.|
|**`-v`**|**V**erbose|Hiển thị chi tiết từng tệp tin đang được xử lý.|
|**`-f`**|**F**ile|**Bắt buộc** phải có. Chỉ định tên tệp archive sẽ tạo hoặc giải nén.|
|**`-z`**|G**z**ip|Nén/Giải nén bằng thuật toán **gzip** (tạo tệp **.tar.gz** hoặc **.tgz**).|
|**`-j`**|B**j**ip2|Nén/Giải nén bằng thuật toán **bzip2** (tạo tệp **.tar.bz2**).|
|**`-t`**|**T**list|**Liệt kê** nội dung bên trong tệp archive mà không giải nén.|
```shell
tar -czvf archive.tar.gz Du_lieu_goc/  # Tạo tệp `.tar.gz`
tar -xzvf archive.tar.gz # Giải nén tệp `.tar.gz`
tar -tzf archive.tar.gz  # Liệt kê nội dung tệp `.tar.gz`
```

`gzip` - nén **một tệp tin duy nhất** và thêm đuôi `.gz`. Nó không dùng để gộp nhiều tệp.

```shell
gzip logfile.txt # Nén tệp tin
gzip -c logfile.txt > logfile.txt.gz # Giữ lại tệp gốc sau khi nén

# giải nén các tệp có đuôi `.gz`
gunzip [Tên_tệp_gz]  
gzip -d [Tên_tệp_gz]
```

`zip` và `unzip` - lệnh để tạo và trích xuất các tệp nén theo chuẩn PKZIP, định dạng này **phổ biến hơn** khi trao đổi dữ liệu với các hệ điều hành khác.

```shell
# Tạo tệp zip
zip [OPTIONS] [Tên_tệp_zip_đích] [Tệp/Thư mục nguồn...]

# Giải nén tệp zip
unzip [OPTIONS] [Tên_tệp_zip_nguồn]
unzip archive.zip -d /tmp/thu_muc_moi # Giải nén vào thư mục cụ thể
```

| **Lệnh**    | **Option** | **Ý nghĩa**                                           |
| ----------- | ---------- | ----------------------------------------------------- |
| **`zip`**   | **`-r`**   | **Recursive**. Gộp và nén toàn bộ thư mục cha và con. |
| **`zip`**   | **`-9`**   | Cài đặt mức độ nén cao nhất (chậm hơn).               |
| **`unzip`** | **`-d`**   | **Destination**. Chỉ định thư mục giải nén đích.      |
| **`unzip`** | **`-l`**   | **List**. Liệt kê nội dung tệp zip mà không giải nén. |

`install`: Tạo/Copy file/directory, đồng thời thiết lập permission, owner và group cho chúng.

- Copy/install file:
```shell
install [OPTIONS] SOURCE DEST
```

- Tạo directory:
```shell
install -d [OPTIONS] DIRECTORY...
```

| Option         | Ý nghĩa                                           |
| -------------- | ------------------------------------------------- |
| `-d`           | Tạo directory (ko lỗi nếu folder đã tồn tại)      |
| `-m MODE`      | Set permission/mode                               |
| `-o USER`      | Set owner                                         |
| `-g GROUP`     | Set group                                         |
| `-D`           | Tạo parent directories cần thiết rồi install file |
| `-v`           | Hiển thị những gì đang thực hiện                  |
| `-p`           | Preserve timestamp của source                     |
| `-t DIRECTORY` | Chỉ định destination directory                    |
| `-b`           | Backup file đích trước khi overwrite              |

`ln`: dùng để tạo link (liên kết) giữa các file/thư mục. Thay vì sao chép dữ liệu (tốn dung lượng), `ln` tạo một lối tắt/con trỏ trỏ tới file gốc. Linux hỗ trợ 2 loại liên kết: **Hard Link** (Liên kết cứng) và **Symbolic Link / Soft Link** (Liên kết mềm).

```shell
ln [tùy_chọn] <file_gốc> <tên_liên_kết>
```

- **Mặc định (không có cờ `-s`):** Tạo **Hard Link**.
- **Có cờ `-s` (`--symbolic`):** Tạo **Soft Link** (đây là loại phổ biến nhất).

|Tùy chọn|Ý nghĩa|
|---|---|
|`-s`|Tạo symbolic link thay vì hard link|
|`-f`|Ghi đè nếu tên liên kết đã tồn tại|
|`-i`|Hỏi trước khi ghi đè|
|`-v`|In ra những gì đã làm|
|`-r`|Tự tạo đường dẫn tương đối (dùng chung với `-s`)|
|`-n`|Coi symlink trỏ tới thư mục như một file thường (hay dùng với `-f` khi cập nhật link)|

| **Đặc điểm**                  | **Hard Link (`ln file link`)**                                                                                                                                                                                                                          | **Soft Link (`ln -s file link`)**                                                                                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Bản chất**                  | Trong Linux, dữ liệu của file được xác định trong metatdata của **inode**, còn tên file chỉ là một "nhãn" trỏ đến inode đó. Hard link tạo thêm một nhãn thứ hai trỏ vào **cùng inode**. Vì thế hai tên file ngang hàng nhau, không có tên nào là "gốc". | Nó là một file riêng, có inode riêng (chứa metadata của symlink). Dữ liệu của symlink chính là path của file đích, còn inode của file đích chứa metadata xác định các khối dữ liệu của file đích |
| **Đặc điểm**                  | Sửa nội dung qua tên file nào thì nội dung của tên file kia cũng thấy thay đổi, vì chúng là cùng một inode.                                                                                                                                             | Nếu dùng **đường dẫn tương đối**, đường dẫn đó được tính **từ vị trí của symlink**, không phải từ thư mục bạn đang đứng khi chạy lệnh. Sửa nội dung file nào thì file kia cũng thấy thay đổi.    |
| **Khi xóa file được linked**  | File liên kết **vẫn đọc được** dữ liệu (dữ liệu chỉ mất khi toàn bộ hard link bị xóa).                                                                                                                                                                  | Nếu xóa hoặc di chuyển file đích, symlink sẽ bị **gãy** (broken link). Nó vẫn tồn tại nhưng trỏ vào chỗ không có gì. Nhưng nếu restore file đích thì file chứa symlink sẽ trỏ lại                |
| **Liên kết thư mục**          | Không hỗ trợ tạo hard link cho thư mục (tránh vòng lặp trong cây thư mục)                                                                                                                                                                               | **Hỗ trợ** liên kết cả file lẫn thư mục.                                                                                                                                                         |
| **Khác phân vùng/filesystem** | Không thể tạo giữa 2 phân vùng đĩa khác nhau.                                                                                                                                                                                                           | Tạo được xuyên qua các phân vùng, ổ đĩa khác nhau.                                                                                                                                               |

Kiểm tra bằng lệnh `ls -li`: 

- **Hard link**: Cả hai có cùng số inode (`1234567`), và số `2` là số lượng hard link đang trỏ tới inode đó.

```shell
$ ls -li
1234567 -rw-r--r-- 2 user user 12 Oct 3 file.txt
1234567 -rw-r--r-- 2 user user 12 Oct 3 file_hard.txt
```

- **Soft link**: Chữ `l` ở đầu và mũi tên `->` cho biết đây là symlink.

```shell
$ ls -l
lrwxrwxrwx 1 user user 22 Oct 3 file_sym.txt -> /đường/dẫn/file.txt
```

Kiểm tra và xóa liên kết:

```shell
readlink file_sym.txt       # xem symlink trỏ đến đâu
readlink -f file_sym.txt    # xem đường dẫn tuyệt đối cuối cùng

find . -xtype l             # tìm các symlink bị gãy

rm file_sym.txt             # xóa symlink (không ảnh hưởng file gốc)
unlink file_sym.txt         # cách khác để xóa
```

---
# Xem & xử lý nội dung file

`cat` – Xem & nối nội dung file

```shell
cat [tùy chọn] [file]
```

```shell
cat file.txt            # Hiển thị nội dung file
cat file1 file2         # Ghép nội dung file1 và file2 và hiển thị kết quả 

# Thêm nội dung vào cuối tệp myfile.txt bằng cách nhập từng dòng, nhấn "Ctrl+D" đề kết thúc
cat >> myfile.txt  

# Ghi đè nội dung vào file myfile.txt bằng cách nhập từng dòng, nhấn "Ctrl+D" đề kết thúc
cat > myfile.txt  

# Nối nhiều file và lưu kết quả vào 1 file (nếu file all.txt đã tồn tại thì sẽ bị ghi đè)
cat file1 file2 > all.txt     

# Nội dung của tệp `file1.txt` sẽ được thêm vào cuối tệp `file2.txt`. Nếu `file2.txt` không tồn tại, nó sẽ được tạo mới.
cat file1.txt >> file2.txt

cat << EOF > file.txt   # Nhập để thêm nội dung (nhiều dòng) từ bàn phím vào file.txt, kết thúc thì nhập "EOF"
```

| Tùy chọn | Mô tả                                                                    |
| -------- | ------------------------------------------------------------------------ |
| `-n`     | Đánh số dòng cho tất cả các dòng trong tệp.                              |
| `-b`     | Đánh số dòng, nhưng không đánh số cho các dòng rỗng.                     |
| `-E`     | Hiển thị ký tự `$` ở cuối mỗi dòng (dùng để nhận diện ký tự xuống dòng). |
| `-T`     | Hiển thị các ký tự tab dưới dạng `^I`.                                   |

`less` – Xem file dài (cuộn lên/xuống)

```shell
less [file]
```

Phím tắt trong `less`:

```shell
/keyword   # Tìm kiếm
n          # Tìm tiếp
q          # Thoát
Space      # Trang tiếp theo
b          # Trang trước
```

`more` – Xem file từng trang (đơn giản hơn less)

```shell
more output.txt
```

`head` – Xem phần đầu file

```shell
head file.txt          # Xem 10 dòng đầu
head -n 50 file.txt    # Xem 50 dòng đầu
head -c 100 file.txt   # Xem 100 byte đầu
```

`tail` – hiển thị phần cuối của một tệp tin hoặc dữ liệu từ `stdin`

```shell
tail file.txt              # Xem 10 dòng cuối
tail -n 100 file.txt       # Xem 100 dòng cuối
tail -f app.log            # Xem realtime log (rất hay dùng)
tail -f -n 50 server.log   # Theo dõi + 50 dòng cuối
tail -f -s 2 app.log       # Xem realtime log với interval là 2s
tail -c 50 file.txt        # Xem 50 byte đầu
```

`wc` – Đếm số dòng / chữ / ký tự

```shell
wc file.txt       # Hiển thị: số dòng, số từ, số bytes
wc -l file.txt    # Đếm số dòng
wc -w file.txt    # Đếm số từ
wc -c file.txt    # Đếm số byte
wc -m file.txt    # Đếm số ký tự
```

`vi / vim` , `nano` – Trình soạn thảo file trong terminal

```shell
# Mở / tạo file
nano note.txt
vi config.txt           
```

`truncate` – Cắt ngắn / làm rỗng file

```shell
truncate -s 0 file.txt       # Xóa sạch nội dung file (size = 0)
truncate -s 100 file.txt     # Giữ lại 100 bytes đầu
truncate -s +50 file.txt     # Tăng thêm 50 bytes
```

`echo` - In ra thông tin, văn bản hoặc giá trị của biến trong dòng lệnh.

```shell
echo [tùy chọn] [chuỗi văn bản]
```

```shell
# In ra chuỗi văn bản trên terminal.
echo "Hello, World!"
echo $USER
echo "My name is $USER"
```

| Tùy chọn | Mô tả                                                    |
| -------- | -------------------------------------------------------- |
| `-n`     | Không in ký tự xuống dòng ở cuối chuỗi.                  |
| `-e`     | Kích hoạt các ký tự đặc biệt như `\n`, `\t` trong chuỗi. |
| `-E`     | Tắt tính năng xử lý các ký tự đặc biệt (mặc định).       |

`tee`: đọc dữ liệu từ `stdin`, sau đó vừa in ra màn hình (`stdout`) vừa ghi dữ liệu đó vào file. Ý tưởng là ống chữ T:

```shell
           → terminal
command
           → file.txt
```

-->Output của lệnh vừa in ra terminal, vừa lưu vào file file.txt

```shell
command | tee [options] file
```

- `-a`: tee không ghi đè file (append)

- `tee` với nhiều file (vẫn in ra terminal):

```shell
echo "Hello" | tee file1.txt file2.txt
```

- Nếu không muốn hiển thị ra terminal:

```shell
command | tee file.txt > /dev/null
```

**Vim**

Các mode chính của `vi/vim`

- **Normal mode** (mặc định) — Ở chế độ này, các phím trên bàn phím là **lệnh** (để di chuyển, xóa, copy...) chứ không phải để gõ chữ.
	- _Mẹo:_ Nếu bạn đang ở chế độ khác và bị "lạc", hãy ấn phím `Esc` vài lần để quay về Normal Mode.
- **Insert mode** — dùng để nhập nội dung
	- Từ Normal Mode, ấn phím `i` (Insert) để vào chế độ này. Nhìn xuống góc dưới màn hình sẽ thấy chữ `-- INSERT --`.
- **Command mode** — Dùng để lưu file, thoát, hoặc tìm kiếm.
	- Từ Normal Mode, ấn dấu `:` (hai chấm) để bắt đầu nhập lệnh.

**Các phím quan trọng khi dùng Vim trong Normal Mode:**

```shell
========
1. MODE 
========
i        -> Insert trước cursor
I        -> Insert đầu dòng
a        -> Insert sau cursor
A        -> Insert cuối dòng
o        -> Thêm dòng mới bên dưới
O        -> Thêm dòng mới bên trên
v        -> Visual mode (chọn ký tự)
V        -> Visual line mode
Ctrl + v -> Visual block mode
Esc      -> Quay về Normal Mode

==============
2. Navigation 
==============
h j k l      -> Trái / xuống / lên / phải
w            -> Sang từ tiếp theo
b            -> Lùi về từ trước
e            -> Cuối từ
0            -> Đầu dòng
^            -> Ký tự đầu tiên không phải space
$            -> Cuối dòng
gg           -> Đầu file
G            -> Cuối file
:n           -> Nhảy đến dòng n
Ctrl + d     -> Cuộn xuống nửa trang
Ctrl + u     -> Cuộn lên nửa trang
Ctrl + f     -> Trang tiếp
Ctrl + b     -> Trang trước
%            -> Nhảy giữa cặp (), {}, []

======================
3. COPY / CUT (Xóa) / PASTE
======================
yw           -> Copy 1 từ
nyw          -> Copy n từ
y$           -> Copy từ cursor tới cuối dòng
y0           -> Copy từ cursor tới đầu dòng
yG           -> Copy từ dòng hiện tại tới cuối file
ygg          -> Copy từ dòng hiện tại tới đầu file
yy           -> Copy nguyên 1 dòng
nyy          -> Copy n dòng

p            -> Paste nội dung vừa copy/cut sau cursor
P            -> Paste nội dung vừa copy/cut trước cursor

# Xóa (cut) theo ký tự
x            -> Xóa 1 ký tự ngay tại cursor
X            -> Xóa 1 ký tự trước cursor
nx           -> Xóa n ký tự

# Xóa (cut) theo dòng
dd           -> Xóa (cut) nguyên 1 dòng
ndd          -> Xóa (cut) n dòng
d$ hoặc D    -> Xóa từ cursor đến cuối dòng
d0           -> Xóa từ cursor đến đầu dòng
dG           -> Xóa từ dòng hiện tại đến cuối file
dgg          -> Xóa từ dòng hiện tại đến đầu file

# Xóa theo từ
dw           -> Xóa từ con trỏ tới đầu từ tiếp theo
ndw          -> Xóa từ con trỏ tới đầu n từ tiếp theo
de           -> Xóa tới cuối từ hiện tại (không nuốt khoảng trắng)
db           -> Xóa ngược về đầu từ
diw          -> xóa đúng từ đó (inner word)
daw          -> Xóa cả từ kể cả khoảng trắng quanh nó

===============
4. UNDO / REDO 
===============
u            -> Undo
Ctrl + r     -> Redo

========================
5. TÌM KIẾM / THAY THẾ
========================
/pattern     -> Tìm xuống
?pattern     -> Tìm lên
n            -> Kết quả tiếp theo
N            -> Kết quả trước đó

:%s/old/new/g        -> Replace toàn file
:s/old/new/g         -> Replace trong dòng hiện tại
:%s/old/new/gc       -> Replace có confirm

========================
6. LƯU / THOÁT
========================
:w           -> Lưu
:q           -> Thoát
:wq          -> Lưu và thoát
:x           -> Lưu nếu có thay đổi rồi thoát
:q!          -> Thoát không lưu
:w filename  -> Lưu thành file khác

========================
7. CHỈNH SỬA NHANH
========================
cc           -> Xóa dòng và vào insert
C            -> Xóa đến cuối dòng và insert
r            -> Thay 1 ký tự
R            -> Replace mode
J            -> Nối dòng dưới lên
.            -> Lặp lại lệnh trước

========================
8. VISUAL MODE
========================
v + di chuyển -> Chọn vùng
y             -> Copy vùng chọn
d             -> Cut vùng chọn
>             -> Indent phải
<             -> Indent trái

========================
9. WINDOW / TAB
========================
:split        -> Chia ngang
:vsplit       -> Chia dọc
Ctrl + w + w  -> Chuyển cửa sổ
Ctrl + w + h/j/k/l -> Di chuyển giữa window

:tabnew       -> Tab mới
:tabnext      -> Tab tiếp
:tabprev      -> Tab trước

========================
10. FILE / BUFFER
========================
:e file       -> Mở file
:ls           -> Danh sách buffer
:b n          -> Chuyển buffer n
:bd           -> Đóng buffer

========================
11. MARK / JUMP
========================
ma           -> Đánh dấu vị trí a
'a           -> Nhảy đến vị trí a
```

`tmux`: **(Terminal Multiplexer)** là một công cụ cho phép bạn quản lý nhiều terminal session bên trong một terminal duy nhất.

`tmux` có 3 khái niệm quan trọng:
- **Session**: Một phiên làm việc độc lập, chứa nhiều windows.
- **Window:** Tương tự một tab terminal. Một session có thể chứa nhiều windows.
- **Pane**: Một vùng terminal được chia nhỏ bên trong window. Mỗi pane có shell và tiến trình riêng.

![[Pasted image 20261218100617.png]]

Ví dụ:

```
Session: platform-engineering
│
├── Window 1: Kubernetes
│   ├── Pane 1: kubectl get pods -w
│   └── Pane 2: kubectl logs -f
│
├── Window 2: Infrastructure
│   ├── Pane 1: terraform apply
│   └── Pane 2: terraform plan
│
└── Window 3: Monitoring
    └── Pane 1: htop
```

- **Quản lý Session**:

| Lệnh                          | Chức năng                                        |
| ----------------------------- | ------------------------------------------------ |
| `tmux`                        | Tạo session mới                                  |
| `tmux new`                    | Tạo session mới                                  |
| `tmux new -s devops`          | Tạo session tên `devops`                         |
| `tmux ls`                     | Liệt kê các session                              |
| `tmux attach`                 | Attach vào session gần nhất hoặc session phù hợp |
| `tmux attach -t devops`       | Attach vào session `devops`                      |
| `tmux detach`                 | Detach session hiện tại                          |
| `tmux kill-session -t devops` | Xóa session `devops`                             |
| `tmux kill-server`            | Dừng tmux server và tất cả sessions              |

- **Quản lý Window**:

| Lệnh              | Chức năng                    |
| ----------------- | ---------------------------- |
| `Ctrl + b`, `c`   | Tạo window mới               |
| `Ctrl + b`, `n`   | Chuyển sang window tiếp theo |
| `Ctrl + b`, `p`   | Chuyển về window trước       |
| `Ctrl + b`, `0-9` | Chuyển đến window theo số    |
| `Ctrl + b`, `,`   | Đổi tên window               |
| `Ctrl + b`, `&`   | Đóng window hiện tại         |
| `Ctrl + b`, `w`   | Hiển thị danh sách windows   |

- **Quản lý Pane**

| Lệnh                | Chức năng                      |
| ------------------- | ------------------------------ |
| `Ctrl + b`, `%`     | Chia dọc (vertical split)      |
| `Ctrl + b`, `"`     | Chia ngang (horizontal split)  |
| `Ctrl + b`, mũi tên | Di chuyển giữa các panes       |
| `Ctrl + b`, `o`     | Chuyển pane tiếp theo          |
| `Ctrl + b`, `x`     | Đóng pane hiện tại             |
| `Ctrl + b`, `z`     | Phóng to/thu nhỏ pane hiện tại |
| `Ctrl + b`, `q`     | Hiển thị số thứ tự pane        |
| `Ctrl + b`, `Space` | Chuyển layout pane             |

**Scroll nội dung terminal**: 

```
Ctrl + b
[
```
-> Đây là chế độ **Copy Mode**.

Trong chế độ này:

| Phím                    | Chức năng           |
| ----------------------- | ------------------- |
| `↑` / `↓`               | Di chuyển lên xuống |
| `Page Up` / `Page Down` | Cuộn theo trang     |
| `g`                     | Về đầu buffer       |
| `G`                     | Xuống cuối buffer   |
| `q`                     | Thoát Copy Mode     |

**Copy và Paste**

Trong Copy Mode:

1. Nhấn `Ctrl + b`, sau đó `[`.
    
2. Di chuyển đến vị trí muốn copy.
    
3. Nhấn `Space` để bắt đầu chọn.
    
4. Di chuyển đến cuối đoạn văn bản.
    
5. Nhấn `Enter` để copy vào tmux buffer.

Để paste:

```
Ctrl + b
]
```

**Lưu ý:** `tmux` buffer không nhất thiết đồng bộ với clipboard của macOS. Nếu muốn copy trực tiếp vào clipboard hệ điều hành, bạn cần cấu hình thêm.

---
# Tìm kiếm nâng cao

`find` – Tìm file/thư mục nâng cao

```shell
find [đường_dẫn] [điều_kiện] [hành_động]
```

```shell
find . -name file.txt
find /var/log -name "*.log"
find /home -type f
find . -size +100M
find . -mtime -1
find . -name "*.log" -delete
```

| Option         | Ý nghĩa                         | Ví dụ                                 |
| -------------- | ------------------------------- | ------------------------------------- |
| `-name "abc"`  | Tìm theo tên                    | `find . -name test.txt`               |
| `-iname "abc"` | Không phân biệt hoa thường      | `find . -iname test.txt`              |
| `-type f`      | Chỉ tìm file                    | `find . -type f`                      |
| `-type d`      | Chỉ tìm thư mục                 | `find . -type d`                      |
| `-size +100M`  | File lớn hơn 100MB              | `find . -size +100M`                  |
| `-mtime -1`    | File sửa trong 1 ngày           | `find . -mtime -1`                    |
| `-delete`      | Xóa file tìm được               | `find . -name "*.tmp" -delete`        |
| `-exec`        | Thực thi lệnh với file tìm được | `find . -name "*.log" -exec rm {} \;` |


`grep` – tìm kiếm một chuỗi ký tự trong một hoặc nhiều tệp tin, trả về dòng chứa chuỗi tìm kiếm

```shell
grep [option] "pattern" [file]
```

```shell
grep "ERROR" app.log
grep -r "password" /etc/
grep -i "nginx" file.txt
tail -f log.txt | grep "error"
```

| Option    | Ý nghĩa                              | Ví dụ                      |
| --------- | ------------------------------------ | -------------------------- |
| `-i`      | Không phân biệt hoa thường           | `grep -i error log.txt`    |
| `-r`      | Tìm đệ quy trong thư mục con         | `grep -r nginx /etc/`      |
| `-n`      | Hiện số dòng chứa pattern            | `grep -n root /etc/passwd` |
| `-v`      | Hiển thị các dòng KHÔNG chứa pattern | `grep -v DEBUG app.log`    |
| `-E`      | Dùng regex nâng cao                  | `grep -E "error"`          |
| `--color` | Highlight keyword                    | `grep --color xxx file`    |
| `-l`      | Hiển thị tên tệp tin có chứa pattern |                            |
| `-c`      | Đếm số dòng chứa pattern             |                            |

`which` - xác định **vị trí (path)** đầy đủ của một **lệnh (command)**

```shell
which [command]
```

```shell
which python
which nginx
```

`cut` - được sử dụng trong các file có dạng CSV, log có phân cách rõ ràng, output command có delimiter (ký tự phân cách) --> cắt từng dòng trong file thành từng cột dữ liệu dựa trên ký tự phân cách (ví dụ: delimiter là `;`, `,`, `.`)

```shell
cut -d"delimiter" -f[column_number] file_name
```

- `-d`: chọn delimiter
- `-f`: chọn cột nào cần lấy ra
- `--complement`: lấy tất cả các cột trừ cột được chọn bằng `-f`

`sed` - stream editor --> xử lý text: replace, delete, insert, regex văn bản trong 1 file. Không cần phải mở file trực tiếp để edit như `vi` hoặc `nano` nên `sed` có tốc độ edit nhanh hơn nhờ dùng stream để xử lý. 

```shell
sed [options] 'command' file_name
```

| **Tùy chọn**          | **Ý nghĩa**                                                                            |
| --------------------- | -------------------------------------------------------------------------------------- |
| **`-i`** (in-place)   | **Cực kỳ quan trọng.** Lưu thay đổi trực tiếp vào file gốc thay vì chỉ in ra màn hình. |
| **`-n`** (quiet)      | Không tự động in các dòng ra màn hình (dùng khi chỉ muốn `p`).                         |
| **`-e`** (expression) | Cho phép thực hiện nhiều lệnh `sed` cùng lúc trên một dòng.                            |
| **`-E`** (extended)   | Cho phép sử dụng Regular Expression mở rộng (hiện đại hơn).                            |

```ad-caution
title: Lưu ý
Nếu không dùng option "-i", mọi thay đổi của file đều chỉ in kết quả ra màn hình chứ chưa thực sự thay đổi file đó.

```

**Thay thế văn bản (Substitution - `s`)**

- replace text xuất hiện đầu tiên trên mỗi dòng

```shell
sed 's/[old]/[new]/' file.txt
```

- replace text xuất hiện trong toàn bộ dòng của file

```shell
sed 's/old/new/g' file.txt
```

- replace text không phân biệt viết hoa hay thường

```shell
sed 's/old/new/gi' file.txt
```

- Dùng ký tự khác làm dấu phân cách: (Rất hữu ích khi sửa đường dẫn file)

```shell
sed 's|/usr/bin|/usr/local/bin|' file.txt
```

**Xóa dòng (Deletion - `d`)**

- Xóa dòng cụ thể:

```shell
sed '3d' file.txt       # Xóa dòng số 3
sed '1,5d' file.txt     # Xóa từ dòng 1 đến dòng 5
sed '$d' file.txt       # Xóa dòng cuối cùng
```

- xóa dòng chứa text nào đó:

```shell
# Xóa dòng chứa chữ error
sed '/error/d' log.txt
```

**In dòng (Printing - `p`)**

```shell
sed -n '5,10p' file.txt  # Chỉ in các dòng từ 5 đến 10
```

**Chèn văn bản**

- Chèn thêm dòng văn bản ở dòng đầu tiên

```shell
sed '1i\This is header' file.txt
```

- Chèn thêm dòng văn bản ở dòng cuối

```shell
sed 'a\This is footer' file.txt
```

`awk` - Công cụ xử lý text mạnh nhất, có vòng lặp, điều kiện, biến

`sort` - sort dòng của 1 file 

`getent`: tra cứu thông tin từ các database mà hệ điều hành cấu hình thông qua NSS (Name Service Switch).

```shell
getent <database> [key]
```

- Tìm database: `getent --help`

| Database    | Dùng để tra cứu             |
| ----------- | --------------------------- |
| `passwd`    | User                        |
| `group`     | Group                       |
| `shadow`    | Password/shadow information |
| `hosts`     | Hostname <-> IP             |
| `networks`  | Network                     |
| `services`  | Service ↔ port              |
| `protocols` | Network protocols           |
| `rpc`       | RPC services                |
| `ethers`    | Ethernet addresses          |
| `ahosts`    | Address information         |
| `aliases`   | Mail aliases                |

---
# Quyền & người dùng 

`chmod` — Thay đổi quyền truy cập file/folder

```shell
chmod [tùy chọn] [quyền] [file/folder]
```

```shell
chmod 755 script.sh
chmod u+x script.sh
chmod -R 644 myfolder/
```

| Option             | Ý nghĩa                                       |
| ------------------ | --------------------------------------------- |
| `-R`               | Áp dụng các quyền cho **toàn bộ thư mục con** |
| `-v`               | Hiển thị file được áp dụng                    |
| `--reference=file` | Lấy quyền giống file khác                     |

**Ba Loại Quyền (Permissions)**: Mỗi tệp tin hoặc thư mục đều có ba loại quyền cơ bản, được biểu diễn bằng chữ cái và một giá trị số trong hệ bát phân (Octal).

|**Quyền**|**Viết tắt**|**Giá trị Số**|**Ý nghĩa**|
|---|---|---|---|
|**Đọc**|`r` (read)|**4**|Cho phép xem nội dung tệp tin hoặc liệt kê nội dung thư mục.|
|**Ghi**|`w` (write)|**2**|Cho phép sửa đổi, xóa tệp tin, hoặc thêm/xóa tệp tin trong thư mục.|
|**Thực thi**|`x` (execute)|**1**|Cho phép chạy tệp tin (nếu là script/chương trình) hoặc truy cập vào thư mục.|
|**Không có quyền**|`-`|**0**|Không có bất kỳ quyền nào.|

**Special Permissions:** Lệnh `chmod` bình thường dùng 3 chữ số, nhưng thực tế có **4 chữ số**. Quyền này nằm ở chữ số đầu tiên. Nếu chỉ có 3 chữ số thì mặc định chữ số đầu tiên là `0`:
- **4:** **Bật SUID (Set User ID)**: Khi gán cho một **file thực thi (executable file)**:
	- Thông thường, khi chạy một chương trình, tiến trình đó sẽ chạy với quyền hạn và UID của **người đang thực thi nó**. Nhưng khi bật SUID, chương trình sẽ luôn chạy với quyền hạn và UID của **chủ sở hữu file (Owner)**, bất kể ai là người gõ lệnh.
	- **Ký hiệu khi `ls -l`:** Chữ `x` ở cột Owner chuyển thành `s` (hoặc `S` nếu file chưa có quyền thực thi).
- **2**: **Bật SGID (Set Group ID)**: SGID có hai trường hợp sử dụng tùy thuộc vào đối tượng áp dụng:
	- **Áp dụng cho Thư mục** (Phổ biến nhất): Mọi file hoặc thư mục con được tạo ra bên trong sẽ **tự động kế thừa Group sở hữu của thư mục cha**, thay vì lấy group chính của người dùng tạo file.
	- **Áp dụng cho File thực thi:** Tiến trình khi chạy sẽ dùng quyền hạn của **Group sở hữu file** thay vì group của người đang chạy lệnh. 
	- **Ký hiệu khi `ls -l`:** Chữ `x` ở cột Group chuyển thành `s` (hoặc `S`).
- **1:** **Bật Sticky Bit**: Thường chỉ áp dụng cho **thư mục**.
	- Khi thư mục có quyền ghi cho tất cả mọi người (`777`), bất kỳ ai cũng có thể xóa file của người khác. Khi bật Sticky Bit, **chỉ có chủ sở hữu của file (Owner) hoặc user `root` mới có quyền xóa hoặc đổi tên file đó**.
	- **Ký hiệu khi `ls -l`:** Chữ `x` ở cột Others chuyển thành `t` (hoặc `T` nếu thiếu quyền thực thi `x`).

**Ba Loại Đối Tượng (Classes):** Quyền truy cập được áp dụng riêng cho ba nhóm người dùng sau:

|**Đối tượng**|**Viết tắt**|**Ý nghĩa**|
|---|---|---|
|**Người sở hữu**|`u` (user)|Chủ sở hữu của tệp tin/thư mục.|
|**Nhóm**|`g` (group)|Những người dùng thuộc cùng nhóm với tệp tin/thư mục.|
|**Khác**|`o` (others)|Tất cả những người dùng khác trên hệ thống.|
|**Tất cả**|`a` (all)|Viết tắt cho `u`, `g`, và `o` (cả ba loại).|

Lệnh `chmod` có hai phương pháp sử dụng chính: bằng **ký hiệu (Symbolic)** và bằng **số (Octal/Numeric)**.

1. **Phương pháp Ký hiệu (Symbolic Mode)**: Sử dụng các ký hiệu `u`, `g`, `o`, `a` để chỉ định đối tượng, dấu `+`, `-`, `=` để thay đổi quyền, và `r`, `w`, `x` để chỉ định loại quyền.

```shell
chmod [who][operator][permission] file
```

| Operator | Mô tả                      |
| -------- | -------------------------- |
| `+`      | Thêm quyền.                |
| `-`      | Loại bỏ quyền.             |
| `=`      | Thiết lập quyền chính xác. |

| **Thao tác**          | **Ý nghĩa**                                                              |
| --------------------- | ------------------------------------------------------------------------ |
| `chmod u+x script.sh` | **Thêm** quyền **thực thi** (`+x`) cho **người sở hữu** (`u`).           |
| `chmod o-w file.txt`  | **Loại bỏ** quyền **ghi** (`-w`) của **người khác** (`o`).               |
| `chmod go=r folder/`  | **Đặt** quyền **đọc** (`=r`) cho **nhóm** (`g`) và **người khác** (`o`). |
| `chmod a+rwx folder/` | **Thêm** tất cả các quyền cho **tất cả mọi người** (`a`).                |

2. **Phương pháp Số (Octal/Numeric Mode)**: Phương pháp này phổ biến hơn vì nó ngắn gọn và rõ ràng hơn, sử dụng tổng của các giá trị số (4, 2, 1) cho mỗi đối tượng. Bạn chỉ định ba chữ số: **Chủ sở hữu, Nhóm, Người khác**.

| **Quyền**                      | **Tổng số** | **Mô tả**              |
| ------------------------------ | ----------- | ---------------------- |
| **Đọc và Ghi (rw-)**           | $4+2 = 6$   | Có thể xem và sửa đổi. |
| **Đọc và Thực thi (r-x)**      | $4+1 = 5$   | Có thể xem và chạy.    |
| **Đọc, Ghi và Thực thi (rwx)** | $4+2+1 = 7$ | Có tất cả các quyền.   |
| **Chỉ Đọc (r--)**              | **4**       | Chỉ có thể xem.        |

| **Lệnh**             | **Phân tích Quyền**                                 | **Mô tả**                                                                                              |
| -------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `chmod 755 file.txt` | `7` (rwx) cho u / `5` (r-x) cho g / `5` (r-x) cho o | **Quyền chuẩn cho thư mục/scripts:** Chủ sở hữu có mọi quyền, người khác chỉ có quyền đọc và thực thi. |
| `chmod 644 file.txt` | `6` (rw-) cho u / `4` (r--) cho g / `4` (r--) cho o | **Quyền chuẩn cho tệp tin văn bản:** Chủ sở hữu có quyền đọc/ghi, người khác chỉ có quyền đọc.         |
| `chmod 777 folder/`  | `7` (rwx) cho u / `7` (rwx) cho g / `7` (rwx) cho o | **Quyền công khai:** Tất cả mọi người có mọi quyền (Ít được khuyên dùng).                              |
| `chmod 700 folder/`  | `7` (rwx) cho u / `0` (---) cho g / `0` (---) cho o | **Quyền riêng tư:** Chỉ chủ sở hữu có mọi quyền, không ai khác có quyền gì.                            |

`chown` — Thay đổi chủ sở hữu (owner) và nhóm (group) của một tệp hoặc thư mục.

```shell
sudo chown [OPTIONS] [user]:[group] [file/folder]
```

```shell
sudo chown user1 file.txt # Chuyển quyền sở hữu tệp file.txt cho người dùng user1
sudo chown user1:group1 file.txt # Chuyển quyền sở hữu của `file.txt` cho `user1` và nhóm `group1`
sudo chown -R user1:group1 /home/user1/docs # Thay đổi chủ sở hữu của thư mục `/home/user1/docs` và tất cả tệp bên trong
sudo chown --reference=source.txt target.txt # Sao chép quyền sở hữu từ một tệp khác: `target.txt` sẽ có cùng quyền sở hữu với `source.txt`
```

| Tùy chọn             | Mô tả                                                                              |
| -------------------- | ---------------------------------------------------------------------------------- |
| `-c`                 | giống `-v` nhưng chỉ thay đổi được thực hiện xong                                  |
| `-f`                 | Không hiển thị lỗi nếu có vấn đề khi thay đổi quyền.                               |
| `-R`                 | Thực hiện thay đổi quyền sở hữu cho toàn bộ thư mục và các tệp bên trong (đệ quy). |
| `-v`                 | Hiển thị thông tin về các thay đổi                                                 |
| `--reference=[file]` | Sao chép quyền sở hữu từ một tệp/thư mục khác.                                     |
| `--from=OLD:NEW`     | Thay đổi từ user/group cũ                                                          |

`chgrp` — Thay đổi group của file/folder

```shell
chgrp group_name file/folder
```

| Tùy chọn | Mô tả                                                                              |
| -------- | ---------------------------------------------------------------------------------- |
| `-c`     | giống `-v` nhưng chỉ thay đổi được thực hiện xong                                  |
| `-f`     | Không hiển thị lỗi nếu có vấn đề khi thay đổi quyền.                               |
| `-R`     | Thực hiện thay đổi quyền sở hữu cho toàn bộ thư mục và các tệp bên trong (đệ quy). |
| `-v`     | Hiển thị thông tin về các thay đổi                                                 |

`id` — Xem thông tin user

```shell
id
id username
id root
```

`whoami` — Xem user hiện tại

```shell
whoami
```

**Các lệnh quản lý user và group:**

| Loại                         | UID          | Đặc điểm                                            | Ví dụ trên máy này                                           | Đăng nhập qua         | Password                   |
| ---------------------------- | ------------ | --------------------------------------------------- | ------------------------------------------------------------ | --------------------- | -------------------------- |
| **Superuser (root)**         | 0            | Bỏ qua kiểm tra quyền, có mọi capability            | `root`                                                       | Chỉ console/OOB       | Có                         |
| **System / service account** | 1 – 999      | Chạy daemon, không login, không home directory thật | `daemon`, `www-data`, `redis`, `postgres`, `systemd-network` | Không. Dùng `sudo -u` | Không dùng                 |
| **Regular user**             | 1000 – 60000 | Người thật, có home directory và shell              | `ubuntu`, `vuongnq08`                                        | SSH key               | Có, không áp dụng cho sshd |

**Các nguyên tắc cần ghi nhớ:**

**Service account**: 

- tuyệt đối **không đặt password**. Câu lệnh tạo service account đúng:

```shell
sudo useradd --system --no-create-home --shell /usr/sbin/nologin myapp
# không chạy passwd, trường password giữ nguyên "!"
```

- Tốt hơn nữa là **không tạo account nào cả**, để systemd tự sinh user tạm thời. User chỉ tồn tại trong lúc service chạy, UID cấp động trong khoảng 61184–65519, không có entry trong `/etc/passwd` nên không thể là mục tiêu tấn công.

```shell
[Service]
DynamicUser=yes
StateDirectory=myapp
```

**Regular user**: 

- SSH key để đăng nhập, password chỉ để `sudo` dùng cho việc chuyển đổi account giữa các user hoặc xác thực.
- Vậy nên, regular user vẫn được đặt password, nhưng chặn nó ở sshd. Trong `/etc/ssh/sshd_config`:

```shell
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

1. **Liệt kê các user trong hệ thống**

```shell
cat /etc/passwd         # Chi tiết
cut -d: -f1 /etc/passwd # Chỉ liệt kê tên user
```

2. **Tạo thêm 1 user mới**

```shell
useradd [options] [username]
```

| Option | Ý nghĩa                                                  |
| ------ | -------------------------------------------------------- |
| `-m`   | Tạo home directory nếu chưa có                           |
| `-M`   | No create home directory                                 |
| `-d`   | Đường dẫn tới thư mục home                               |
| `-r`   | Tạo system account thay vì user account thật             |
| `-s`   | Chỉ định shell                                           |
| `-G`   | Thêm vào group                                           |
| `-p`   | Đặt mật khẩu (không khuyến nghị, nên dùng lệnh `passwd`) |

Quy trình khuyến nghị khi tạo regular user mới:

```shell
sudo useradd -m -s /bin/bash -G sudo alice
sudo passwd alice      # đặt một password tạm
sudo passwd -e alice   # hết hạn ngay
```

3. **Thay đổi thông tin của 1 user đã tồn tại**

```shell
usermod [options] username
```

```shell
usermod -aG sudo john # Thêm người dùng `john` vào nhóm `sudo`
usermod -s /bin/zsh john # Thay đổi shell mặc định của người dùng `john` thành `/bin/zsh`
usermod -l user1 user2 # đổi tên từ user2 thành user1
```

| Option         | Ý nghĩa                                                                | Ví dụ                                                                                |
| -------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `-l NEW_LOGIN` | Thay đổi username                                                      | `usermod -l peter john`                                                              |
| `-u UID`       | Thay đổi UID                                                           | `usermod -u 2000 john`                                                               |
| `-o`           | Cho phép UID trùng lặp                                                 | `usermod -u 1000 -o john`                                                            |
| `-g GROUP`     | Thay đổi primary group                                                 | `usermod -g developers john`                                                         |
| `-G GROUPS`    | Thay đổi supplementary groups                                          | `usermod -G sudo,docker john`                                                        |
| `-a`           | Append supplementary groups thay vì ghi đè                             | `usermod -aG docker john`                                                            |
| `-d HOME_DIR`  | Thay đổi home directory                                                | `usermod -d /home/peter john`                                                        |
| `-m`           | Di chuyển nội dung home directory cũ sang mới                          | `usermod -d /home/peter -m john`                                                     |
| `-s SHELL`     | Thay đổi login shell                                                   | `usermod -s /bin/zsh john`                                                           |
| `-c COMMENT`   | Thay đổi thông tin mô tả user                                          | `usermod -c "John Smith" john`                                                       |
| `-L`           | Lock tài khoản bằng cách khóa password                                 | `usermod -L john`                                                                    |
| `-U`           | Unlock tài khoản bằng cách mở khóa password                            | `usermod -U john`                                                                    |
| `-e DATE`      | Thiết lập ngày hết hạn tài khoản                                       | `usermod -e 2027-12-31 john`                                                         |
| `-f DAYS`      | Thiết lập số ngày sau khi password hết hạn trước khi disable tài khoản | `usermod -f 7 john`                                                                  |
| `-p PASSWORD`  | Thiết lập password đã mã hóa                                           | `usermod -p HASH john`                                                               |
| `-aG`          | Thêm user vào supplementary groups mà không xóa group cũ               | `usermod -aG docker john`                                                            |
| `-r`           | Xóa user khỏi system account?                                          | Không phải option chuẩn của `usermod` trên Ubuntu; thường gặp ở `useradd`/`userdel`. |

**Giải thích:**
- **Primary group**: Là group mặc định của user, Mỗi user chỉ có **một primary group**. Khi user tạo file hoặc directory mới, Linux **mặc định** sử dụng GID của primary group làm group ownership.
- **Supplementary group**: Là những group bổ sung mà user tham gia. Một user có thể thuộc nhiều supplementary groups. Giúp user có thêm quyền truy cập vào tài nguyên được phân quyền cho các group đó.

4. **Thay đổi thông tin của một group đã tồn tại**:

Lệnh này thường được sử dụng trong quản trị Linux khi cần thay đổi group ID, đổi tên group hoặc đồng bộ thông tin group.

```shell
groupmod [OPTIONS] GROUP
```

| Option                      | Ý nghĩa                                    | Ví dụ                          |
| --------------------------- | ------------------------------------------ | ------------------------------ |
| `-g`, `--gid GID`           | Thay đổi GID của group                     | `groupmod -g 2000 dev`         |
| `-n`, `--new-name NAME`     | Đổi tên group                              | `groupmod -n developers dev`   |
| `-o`, `--non-unique`        | Cho phép sử dụng GID đã tồn tại            | `groupmod -g 1000 -o dev`      |
| `-p`, `--password PASSWORD` | Thiết lập encrypted password cho group     | `groupmod -p HASH dev`         |
| `-R`, `--root CHROOT_DIR`   | Áp dụng thay đổi trong thư mục root khác   | `groupmod -R /mnt/sysroot dev` |
| `-P`, `--prefix PREFIX_DIR` | Áp dụng thay đổi trong thư mục prefix khác | `groupmod -P /mnt/target dev`  |

Lưu ý:
- `-o` chỉ có ý nghĩa khi sử dụng cùng `-g`.
- `-p` yêu cầu password đã được mã hóa (encrypted). Không nên truyền password dạng plaintext.
- `-R` và `-P` chủ yếu phục vụ quản trị hệ thống trong môi trường đặc biệt.

5. **Xóa user account**

```shell
userdel username    # xóa user
userdel -r username # xóa user và thư mục home của người dùng này
userdel -f username # force delete một tài khoản người dùng ngay cả khi nó active (đang đăng nhập)
```

5. **Đặt mật khẩu cho user**

```shell
passwd john     # Thay đổi mật khẩu của người dùng `john`
passwd -l john  # Khóa mật khẩu tài khoản `john`
passwd -u john  # Mở khóa mật khẩu tài khoản `john`
passwd -e john  # expire mật khẩu của john, lần login tiếp theo system yêu cầu đổi mật khẩu mới cho login
passwd -d john  # delete mật khẩu của john
sudo passwd root # đặt lại mật khẩu của root
```

6. **Tạo group mới**

**Group (nhóm)** là một tập hợp các user. Nó dùng để **quản lý quyền truy cập tài nguyên** (file, thư mục, thiết bị, service…) một cách **theo nhóm** thay vì từng người riêng lẻ.

**Ví dụ thực tế:**

| Tình huống                               | Nếu không có group          | Nếu có group                        |
| ---------------------------------------- | --------------------------- | ----------------------------------- |
| 10 người cần quyền sửa folder `/var/www` | Phải set quyền cho 10 user  | Chỉ cần add họ vào group `www-data` |
| Dev cần dùng Docker                      | Cho từng người quyền docker | Add vào group `docker`              |
| Sinh viên dùng phòng máy                 | Set riêng cho từng người    | Add vào group `students`            |

Khi tạo user, Linux tự động tạo:

✅ **Primary group** (nhóm chính – mặc định trùng tên user)  
✅ **Secondary groups** (nhóm phụ – ta thêm sau)

```shell
groupadd [group roname]
```

7. **Xem group của user**

```shell
getent group            # Liệt kê toàn bộ group (chi tiết nhất)
cat /etc/group          # Liệt kê toàn bộ group từ file cấu hình
cut -d: -f1 /etc/group  # Chỉ liệt kê tên các group
```

```shell
groups          # Hiển thị các nhóm mà người dùng hiện tại thuộc về
groups username # Hiển thị các nhóm mà người dùng khác thuộc về
```

`sudo` - cho phép 1 người dùng được ủy quyền thực thi các lệnh với tư cách bảo mật của một người dùng khác (mặc định là `root`) mà không cần đăng nhập trực tiếp vào tài khoản root/user khác. Điều này giúp bảo mật hệ thống tốt hơn và hạn chế rủi ro khi thao tác với các lệnh quan trọng. Các quy tắc được định nghĩa trong file cấu hình `/etc/sudoers`.

```shell
sudo [-options] [-u user] [-g group] [command [args ...]]
```

| Tùy chọn                         | Mô tả                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------ |
| `-s`                             | Mở một shell mới với quyền root (non-login shell).                                         |
| `-i`                             | Mở một shell mới với môi trường + quyền root (login shell).                                |
| `-u [user] [command]`            | Chạy lệnh dưới quyền của một người dùng cụ thể, nhưng không dùng môi trường của user đích. |
| `-u [user] -i` hoặc `-iu [user]` | Mở một shell mới với môi trường với môi trường của user đích (login shell)                 |
| `-g [group]`                     | Chỉ định chạy lệnh với GID (Group ID) của một nhóm cụ thể.                                 |
| `-l`                             | Liệt kê các quyền mà người dùng hiện tại có thể thực thi với sudo.                         |
| `-v`                             | Làm mới (extend) thời gian hiệu lực của cache thêm 15 phút mà không cần chạy lệnh gì.      |
| `-k`                             | Hủy ngay timestamp cache hiện tại. Câu lệnh `sudo` kế tiếp sẽ bị hỏi lại mật khẩu.         |

- Khi chạy command mà không dùng `-u [user]` --> mặc định là root `-u root`.
- Lệnh `sudo` xác thực người dùng hiện tại đã gọi lệnh sudo --> Luôn nhập password của 
- Muốn thoát khỏi chế độ `root`: gõ `exit`
- `sudo` đọc cấu hình trong tệp `/etc/sudoers` và các tệp trong thư mục con `/etc/sudoers.d/`
- Cách một user có thể dùng lệnh `sudo`: thêm vào group `sudo`,  cấu hình trực tiếp file `/etc/sudoers` hoặc tạo file cấu hình riêng trong thư mục `/etc/sudoers.d/*`, cấp quyền thông qua Directory Service (LDAP / Active Directory / FreeIPA).

```ad-note
**Nếu chưa install `sudo` package**
1. Chuyển sang root: `su -`
2. Tải sudo: `apt install sudo`
3. thêm user hiện tại vào group sudo: `usermod -aG sudo <username>`
4. Sau đó logout/login lại.
```

**Cấu hình visudo - file cấu hình của sudo**

- Cách 1: trực tiếp trên file `/etc/sudoers` (cấu hình chung, nếu chỉ cấu hình cho 1 user cụ thể thì nên dùng cách 2)

```shell
sudo visudo

# không cần nhập mật khẩu 
<username> ALL=(ALL) NOPASSWD: ALL # chỉ có user đó
%sudo ALL=(ALL:ALL) NOPASSWD: ALL # tất cả user thuộc group sudo

# Cấp toàn quyền tương đương root:
<username> ALL=(ALL:ALL) ALL

# Hoặc chỉ cấp quyền chạy một vài lệnh cụ thể:
<username> ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/apt update

# Lưu và thoát
```

- Cách 2: tạo file mới trong thư mục `/etc/sudoers.d/` (khuyên dùng khi cấu hình quyền sudo có thể làm cho 1 user cụ thể)

```shell
# Mở file và thêm cấu hình
sudo visudo -f /etc/sudoers.d/ubuntu-user

# hoặc 
echo '<username> ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/ubuntu-user
chmod 440 /etc/sudoers.d/ubuntu-user
visudo -cf /etc/sudoers.d/ubuntu-user # check syntax file config sudoers 

# Kiểm tra
sudo -l -U <username> # thấy dòng `(ALL) NOPASSWD: ALL`
```

`su`: chuyển sang một tài khoản user khác

```shell
su [OPTION] [USER] [ARG]
```

- Nếu không truyền tên user, nó mặc định chuyển sang root
- Cần nhập mật khẩu user đích trừ khi đang là root thì không cần nhập
- Mặc định ubuntu ban đầu không set password cho root, nếu muốn `su -` thì phải dùng thêm sudo (mặc định ban đầu ubuntu đã cài sudo, còn debian thì không nhưng bù lại có password của root) hoặc set password cho root trước `sudo passwd root`

| Lệnh                       | Ý nghĩa                                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `su`                       | Chuyển sang `root` (non-login shell, chỉ thay đổi UID/GID, giữ môi trường hiện tại)                               |
| `su -`                     | Chuyển sang `root` với **login shell**                                                                            |
| `su username`              | Chuyển sang `username` (Chỉ chuyển user/UID/GID nhưng giữ nguyên thư mục làm việc và môi trường hiện tại)         |
| `su - username`            | Chuyển sang `username` với **login shell** (Tải toàn bộ môi trường (biến môi trường, thư mục home) của user đích) |
| `su -s /bin/bash username` | Chuyển sang `username`, chỉ định shell là Bash                                                                    |
| `su -c "command" username` | Chạy một command với quyền của `username`, rồi thoát                                                              |

**Đổi hostname**

```shell
# Cấu trúc của tên hiển thị trong terminal (Bash prompt PS1)
<username>@<hostname>:<đường dẫn thư mục hiện tại>$
```

```shell
# Đổi hostname 
sudo hostnamectl set-hostname <new hostname>

# Kiểm tra hostname
hostname
hostnamectl
```

Bộ lệnh: `lsattr` – `chattr -i` (Bảo vệ file)

Bộ lệnh này thường dùng khi kiểm tra quyền hạn mở rộng (attributes) và bảo mật nâng cao mà quyền `chmod`/`chown` thông thường không can thiệp được.

`lsattr`: Liệt kê các cờ thuộc tính mở rộng (extended attributes) của tệp trên các hệ thống tệp Linux (như ext4, xfs).

```shell
lsattr /etc/resolv.conf
# Kết quả nếu có thuộc tính immutable: ----i---------e---- /etc/resolv.conf
```

`chattr`: Thay đổi cờ thuộc tính của file.

Cờ `-i` có nghĩa là gỡ bỏ thuộc tính **immutable** (bất biến). Khi file có cờ `+i`: Kể cả user `root` cũng **không thể sửa, xóa, đổi tên, ghi đè hay tạo symlink** tới file đó.

```shell
# Gỡ thuộc tính bất biến (immutable)
sudo chattr -i /path/to/file

# Khóa bất biến một file quan trọng (ngăn bị script hoặc mã độc sửa)
sudo chattr +i /path/to/file
```

---
# Process & System Monitoring

`ps` – Xem danh sách tiến trình (process)

```shell
ps [options]
```

```shell
ps
ps aux  # dạng phổ biến nhất, xem tất cả process đang chạy
ps -ef
ps aux | grep nginx
```

| Option         | Ý nghĩa                                 |
| -------------- | --------------------------------------- |
| `a`            | Hiện tiến trình của mọi user            |
| `u`            | Hiện chi tiết theo user                 |
| `x`            | Hiện cả tiến trình không thuộc terminal |
| `-e`           | Hiện toàn bộ process                    |
| `-f`           | Full format                             |
| `--sort=-%cpu` | Sắp xếp theo CPU                        |

`top` – Theo dõi tiến trình theo thời gian thực

```shell
top [OPTIONS]
```

Hiển thị:

- CPU usage
- RAM usage
- Load Average
- Danh sách process theo thời gian thật

| **Tùy chọn**  | **Mô tả**                                               |
| ------------- | ------------------------------------------------------- |
| `-u username` | Chỉ hiển thị các tiến trình thuộc về một user cụ thể.   |
| `-p PID`      | Chỉ hiển thị thông tin của tiến trình có PID cụ thể.    |
| `-n N`        | Chạy `top` và chỉ cập nhật `N` lần rồi thoát.           |
| `-o FIELD`    | Sắp xếp theo cột được chỉ định (ví dụ: `%CPU`, `%MEM`). |

Một số phím trong `top`:

|Phím|Ý nghĩa|
|---|---|
|`q`|Thoát|
|`k`|Kill process|
|`M`|Sắp xếp theo Memory|
|`P`|Sắp xếp theo CPU|
|`1`|Hiển thị từng core CPU|

`htop` – Phiên bản nâng cao của top (phải tải package thêm)


`uptime` – Xem thời gian hoạt động của máy

```shell
uptime
```

Cho biết:

- Thời gian server chạy
- Số user đang đăng nhập
- Load Average

`free` – Xem thông tin dung lượng RAM

```shell
free [OPTIONS]
```

| **Tùy chọn** | **Mô tả**                                   |
| ------------ | ------------------------------------------- |
| `-h`         | Hiển thị kích thước dễ đọc (KB, MB, GB).    |
| `-m`         | Hiển thị thông tin theo đơn vị MB.          |
| `-g`         | Hiển thị thông tin theo đơn vị GB.          |
| `-s [n]`     | Cập nhật thông tin bộ nhớ sau mỗi `n` giây. |
| `-t`         | Thêm dòng tổng hợp của RAM + Swap.          |
| `--no-swap`  | Ẩn thông tin về swap.                       |

`df` – Xem thông tin dung lượng ổ đĩa

```shell
df [OPTIONS] 
```

| **Tùy chọn** | **Mô tả**                                                         |
| ------------ | ----------------------------------------------------------------- |
| `-h`         | Hiển thị kích thước dưới dạng dễ đọc (KB, MB, GB).                |
| `-i`         | Hiển thị thông tin inode thay vì dung lượng.                      |
| `-T`         | Hiển thị loại hệ thống tệp.                                       |
| `-x TYPE`    | Ẩn các hệ thống tệp thuộc loại `TYPE`.                            |
| `-P`         | Hiển thị đầu ra ở định dạng chuẩn POSIX, dễ đọc hơn trong script. |

`du` – Xem dung lượng file và thư mục

```shell
du -sh /var/log
du -h --max-depth=1 /home
```

|Option|Ý nghĩa|
|---|---|
|`-s`|Tổng dung lượng|
|`-h`|Dễ đọc|
|`--max-depth=1`|Chỉ hiển thị 1 cấp|

`kill` – Tắt tiến trình bằng PID

```shell
kill [signal] PID
```

| **Tín hiệu** | **Số tín hiệu** | **Mô tả**                                         |
| ------------ | --------------- | ------------------------------------------------- |
| `SIGTERM`    | 15              | Dừng tiến trình một cách an toàn (mặc định).      |
| `SIGKILL`    | 9               | Dừng tiến trình ngay lập tức, không thể bị chặn.  |
| `SIGHUP`     | 1               | Tải lại cấu hình của tiến trình.                  |
| `SIGSTOP`    | 19              | Dừng tiến trình (có thể tiếp tục bằng `SIGCONT`). |
| `SIGCONT`    | 18              | Tiếp tục một tiến trình đang dừng.                |

`pkill` – Tắt process theo tên

```shell
pkill nginx
pkill -f python
```

|Option|Ý nghĩa|
|---|---|
|`-f`|Theo full command|
|`-9`|Tắt mạnh|

`uname` - hiển thị thông tin về hệ thống, bao gồm tên hệ điều hành, tên máy, phiên bản kernel, kiến trúc bộ xử lý, và nhiều thông tin khác.

```shell
uname [OPTIONS]
```

| **Tùy chọn** | **Mô tả**                           |
| ------------ | ----------------------------------- |
| `-s`         | Hiển thị tên hệ điều hành.          |
| `-n`         | Hiển thị tên máy (hostname).        |
| `-r`         | Hiển thị phiên bản kernel.          |
| `-v`         | Hiển thị thông tin build kernel.    |
| `-m`         | Hiển thị kiến trúc bộ xử lý.        |
| `-i`         | Hiển thị thông tin phần cứng.       |
| `-p`         | Hiển thị loại bộ xử lý.             |
| `-a`         | Hiển thị tất cả các thông tin trên. |

`strace`: Bám vào một tiến trình đang chạy để theo dõi toàn bộ các **system call** (lời gọi hàm hạt nhân) và tín hiệu (signals) mà tiến trình đó trao đổi với Linux kernel (ví dụ: `open()`, `read()`, `write()`, `connect()`).

```shell
strace [options] -p <PID>
```


| Options           | Chức năng                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------- |
| `-f`              | Bám theo cả các tiến trình con (threads/child processes) được sinh ra từ tiến trình gốc.     |
| `-e trace=<call>` | Lọc chỉ xem loại system call cụ thể (ví dụ: `-e trace=network` hoặc `-e trace=open,openat`). |
| `-s <size>`       | Tăng độ dài chuỗi hiển thị (mặc định chỉ hiện 32 bytes đầu).                                 |
| `-o <file>`       | Xuất kết quả ghi vào tệp để phân tích sau                                                    |

Ví dụ:

```shell
# Soi một tiến trình Nginx/Web server đang bị treo hoặc nghi ngờ đọc sai file
sudo strace -f -e trace=openat,read,write -p 1234
```

`renice`: điều chỉnh độ ưu tiên của tiến trình. Thay đổi chỉ số **niceness** (`NI`) của một tiến trình đang hoạt động để can thiệp vào độ ưu tiên cấp CPU của bộ lập lịch (scheduler). Dải giá trị `nice`: từ **-20** (ưu tiên cao nhất - ích kỷ nhất) đến **19** (ưu tiên thấp nhất - tốt bụng nhất). Mặc định khi chạy, tiến trình thường có `nice = 0`. Chỉ người dùng `root` mới có quyền hạ mức nice xuống số âm (tăng ưu tiên).

```shell
sudo renice <priority_value> [-p] <PID>
sudo renice <priority_value> -u <username>
sudo renice <priority_value> -g <GID/pgrp>
```

```shell
# Hạ độ ưu tiên của tiến trình nén file (PID 4567) để không làm đơ máy
sudo renice 15 -p 4567

# Tăng độ ưu tiên tối đa cho tiến trình cơ sở dữ liệu quan trọng (PID 2100)
sudo renice -10 -p 2100
```

`dmesg`: In ra bộ đệm vòng (ring buffer) các thông báo từ **Linux kernel**. Dùng để chẩn đoán lỗi phần cứng, nhận diện thiết bị mới gắn vào, lỗi driver mạng, lỗi bộ nhớ (OOM Killer) hoặc crash phân vùng đĩa.

```shell
dmesg [options]
```

- `-T` (hoặc `--ctime`): Hiển thị dấu thời gian dễ đọc dạng ngày/giờ thay vì số giây tính từ lúc boot.
- `-l <level>`: Lọc theo mức độ nghiêm trọng (`err`, `warn`, `crit`, `info`...).
- `-w` (hoặc `--follow`): Giữ màn hình và theo dõi log kernel theo thời gian thực (tương tự `tail -f`).

```shell
# Xem các thông báo lỗi phần cứng hoặc kernel panic có timestamp rõ ràng
sudo dmesg -T -l err,warn

# Kiểm tra xem có tiến trình nào bị Linux Out-Of-Memory Killer tiêu diệt không
sudo dmesg -T | grep -i oom
```

`lscpu`: Thu thập và định dạng lại thông tin kiến trúc vi xử lý (CPU) từ tệp hệ thống `/proc/cpuinfo` và `sysfs`.

```shell
lscpu [options]
```

**Thông tin quan trọng trả về:**
- **Architecture:** Kiến trúc CPU (x86_64, aarch64/ARM, v.v.).
- **CPU(s):** Tổng số luồng xử lý logic (Threads).
- **Core(s) per socket:** Số nhân vật lý trên mỗi socket CPU.
- **Thread(s) per core:** Số luồng trên mỗi nhân (bằng `2` nếu bật Hyper-Threading/SMT).
- **Virtualization:** Công nghệ ảo hóa phần cứng hỗ trợ (VT-x của Intel hoặc AMD-V).
- **L1d, L1i, L2, L3 cache:** Dung lượng các bộ nhớ đệm cache của CPU.

`vmstat` (CPU, memory, I/O, process): tổng hợp thông tin về tiến trình, bộ nhớ, phân trang (paging), I/O block, ngắt hệ thống (traps/interrupts) và hoạt động CPU.

```shell
vmstat [options] [delay [count]]
```

- **`delay`**: Khoảng thời gian làm mới dữ liệu (tính bằng giây).
- **`count`**: Số lần in báo cáo rồi tự thoát (nếu không khai báo, lệnh chạy vô hạn).

**_Ví dụ:_** `vmstat 1 5` (đo mỗi 1 giây một lần, lặp lại 5 lần). Dòng đầu tiên luôn là giá trị trung bình tính từ lúc bật máy (boot), các dòng tiếp theo là số liệu thực tế trong khoảng `delay`.

Các option thường dùng:
- `vmstat -s`: Hiển thị bảng tổng hợp chi tiết bộ nhớ và số lần gọi ngắt.
- `vmstat -d`: Hiển thị bảng thống kê chi tiết theo từng ổ đĩa.
- `vmstat -S M 1`: Đổi đơn vị hiển thị dung lượng sang Megabytes thay vì Kilobytes.

`iostat` (Disk I/O, latency, utilization): nằm trong gói package `sysstat`. Lệnh này chuyên sâu về theo dõi tải của thiết bị lưu trữ (HDD, SSD, NVMe, phân vùng) và tương quan với thời gian tiêu thụ của CPU.

```shell
iostat [options] [device] [delay [count]]
```

**_Ví dụ tối ưu khi debug hiệu năng:_** `iostat -xz 1 5` (hiển thị chi tiết nâng cao `-x`, chỉ hiển thị thiết bị có hoạt động `-z`, chu kỳ 1 giây, lặp 5 lần).

Các option thường dùng:
- `iostat -c`: Chỉ hiển thị báo cáo CPU.
- `iostat -d`: Chỉ hiển thị báo cáo thiết bị lưu trữ.
- `iostat -h`: Hiển thị thông số dung lượng dạng con người dễ đọc (K, M, G).
- `iostat -m`: Hiển thị thông số tốc độ theo Megabytes/giây (`MB/s`) thay vì Kilobytes/giây.
- `iostat -p sda`: Chỉ giám sát riêng ổ `sda` và tất cả các phân vùng con (`sda1`, `sda2`,...).

`sar`: là công cụ giám sát hiệu năng toàn diện nhất trong gói `sysstat` trên Linux. Điểm mạnh vượt trội của `sar` so với `top`, `vmstat` hay `iostat` là: **vừa có thể theo dõi thời gian thực, vừa tự động ghi lại lịch sử hoạt động hệ thống theo thời gian (historical data)** để phân tích sự cố sau khi nó đã xảy ra.

```shell
sar [options] [interval [count]]
```

- **`interval`**: Khoảng thời gian lấy mẫu (giây).
- **`count`**: Số lần in ra màn hình.
- _Nếu không truyền `interval` và `count`_, `sar` sẽ đọc và hiển thị lại toàn bộ lịch sử hoạt động được ghi lại từ đầu ngày hôm nay.

Các option thường dùng:
- `sar -u`: giám sát CPU
- `sar -r`: giám sát RAM
- `sar -S`: giám sát Swap
- `sar -q`: giát sát hàng đợi và tải hệ thống
- `sar -d -p`: giám sát ổ đĩa
- `sar -n DEV`: giám sát lưu lượng mạng

---
# Storage

```
┌─────────────────────────────────────────┐
│  Mount point        /home, /var         │  nơi bạn truy cập
├─────────────────────────────────────────┤
│  Filesystem         ext4, xfs, btrfs    │  tổ chức file + inode
├─────────────────────────────────────────┤
│  Volume             LV, RAID, LUKS      │  tầng trừu tượng (tuỳ chọn)
├─────────────────────────────────────────┤
│  Partition          /dev/sda1           │  chia nhỏ ổ đĩa
├─────────────────────────────────────────┤
│  Block device       /dev/sda            │  giao diện kernel
├─────────────────────────────────────────┤
│  Disk (phần cứng)   SSD, HDD, NVMe      │  thiết bị vật lý
└─────────────────────────────────────────┘
```

**Disk:** 
- Là thiết bị phần cứng lưu trữ vật lý thật hoặc ảo. Ví dụ: HDD, SSD, EBS trên AWS, Disk trong VM, NVMe. 
- Trong Linux, mỗi ổ đĩa xuất hiện dưới dạng **block device** trong `/dev`: `/dev/sda` , `/dev/sdb` , `/dev/nvme0n1`.
- Tên disk trong Linux phụ thuộc vào loại giao tiếp:

|Tên|Loại thiết bị|
|---|---|
|`/dev/sda`, `/dev/sdb`|SATA, SCSI, USB|
|`/dev/nvme0n1`|NVMe (`nvme0` = controller, `n1` = namespace)|
|`/dev/vda`|Ổ ảo virtio trên máy ảo (KVM, cloud)|
|`/dev/mmcblk0`|Thẻ SD, eMMC|

Xem danh sách disk:

**Block Device**: là thiết bị phần cứng hoặc ảo hóa mà Linux dùng để đọc/ghi/truyền dữ liệu theo từng khối (block) có kích thước cố định (thường là 512 byte đến 4096 byte), cung cấp một giao diện để kernel làm việc với storage theo các block. Thường dùng để đại diện cho các thiết bị lưu trữ như:
- Ổ cứng HDD, SSD.
- Ổ SSD NVMe.
- USB flash drive.
- Phân vùng ổ đĩa (partition).
- Thiết bị lưu trữ ảo được cung cấp cho máy ảo (VM).

Đặc điểm của block device:
- Dữ liệu được đọc/ghi theo **khối cố định** (thường 4KB), không theo từng byte lẻ
- Hỗ trợ **truy cập ngẫu nhiên** — nhảy tới vị trí bất kỳ
- Đi qua **page cache/buffer cache** của kernel, nên có đệm
- Trong Linux, theo triết lý _"Everything is a file"_, các block device được đại diện dưới dạng các file đặc biệt nằm trong thư mục `/dev`:
	- `/dev/sda`, `/dev/sdb`: Ổ đĩa cứng SATA/SCSI hoặc USB flash drive.
	- `/dev/sda1`, `/dev/sda2`: Các phân vùng (partitions) cụ thể trên `/dev/sda`.
	- `/dev/nvme0n1`: Ổ SSD chuẩn NVMe (Namespace 1, Controller 0).
	- `/dev/loop0`: Block device ảo gắn từ một file ảnh (loopback device).

**Partition (phân vùng):** 
- Là chia nhỏ disk thành nhiều phần liên tục. Mỗi phần dùng cho mục đích khác nhau.
- Một ổ đĩa vật lý được **chia** thành các phân vùng logic. Mỗi phân vùng là một "ổ đĩa con" độc lập, có thể chứa filesystem riêng.
- Ví dụ: disk 500GB: `/dev/sda1` → hệ điều hành, `/dev/sda2` → data, `/dev/sda3` → swap.
- Có 2 kiểu bảng phân vùng (partition table):
	- **MBR** (Master Boot Record) — cũ, tối đa 4 phân vùng chính, giới hạn ổ 2TB
	- **GPT** (GUID Partition Table) — mới, hỗ trợ ổ >2TB, tối đa 128 phân vùng, bắt buộc cho UEFI boot

**Volume**: 
- Nghĩa chung: Một **volume** là bất kỳ vùng lưu trữ nào có thể chứa filesystem và mount được. Theo nghĩa rộng này, một partition cũng là một volume.
- Nghĩa trong LVM: **LVM** (Logical Volume Manager) là tầng trừu tượng nằm giữa partition và filesystem, giúp bạn thay đổi kích thước lưu trữ linh hoạt mà không phải lo ranh giới vật lý. Nó có ba cấp:
```
Physical Volume (PV)    /dev/sda2, /dev/sdb1    ← disk hoặc partition thật
          ↓ gom lại thành
Volume Group (VG)       vg_data                  ← "bể chứa" dung lượng chung
          ↓ cắt ra thành
Logical Volume (LV)     /dev/vg_data/lv_home     ← dùng như partition
```
- Ví dụ: bạn có 2 ổ đĩa 500GB, gộp thành 1 Volume Group 1TB, rồi cắt ra các Logical Volume tùy ý (100GB cho `/`, 200GB cho `/home`...) mà **không cần biết trước** dữ liệu nằm trên ổ vật lý nào.
- LVM còn cho phép tạo **snapshot** để backup, và trải dữ liệu trên nhiều ổ đĩa vật lý như thể chúng là một.

**Filesystem:** 
- Là cách tổ chức, sắp xếp file/folder hoặc dữ liệu bên trong một block device/volume: cách lưu tên file, quyền, vị trí dữ liệu trên đĩa...
- Các filesystem phổ biến trên Linux

| Filesystem           | Đặc điểm                                                                                            |
| -------------------- | --------------------------------------------------------------------------------------------------- |
| **ext4**             | Mặc định phổ biến nhất, ổn định, có journaling (ghi log để chống mất dữ liệu khi crash)             |
| **XFS**              | Hiệu năng tốt với file lớn, dùng nhiều trong RHEL/CentOS, hỗ trợ scale tốt                          |
| **Btrfs**            | Hiện đại, hỗ trợ snapshot, checksum dữ liệu, RAID tích hợp — dùng trong openSUSE, Fedora            |
| **ZFS**              | Rất mạnh (snapshot, checksum, dedup...) nhưng license khác biệt nên không có sẵn trong kernel Linux |
| **FAT32/exFAT/NTFS** | Dùng để tương thích Windows (USB, ổ chia sẻ)                                                        |
| **swap**             | Không phải filesystem thật, là vùng dùng làm bộ nhớ ảo                                              |

**Mount:** 
- Linux không tự dùng partition mà phải mount partition vào 1 thư mục.
- Hiểu đơn giản: Mount = “nối partition vào cây thư mục trong Linux”

**Mount point:** Là thư mục mà partition được gắn vào. Mọi filesystem đều được "gắn" (mount) vào một thư mục trong cây thư mục gốc `/` duy nhất.

**Inode (index node):** 
- Mỗi file trên filesystem kiểu Unix có một **inode** — chứa metadata (quyền, chủ sở hữu, timestamp, vị trí data block) nhưng **không chứa tên file**. Tên file chỉ là một entry trong thư mục trỏ tới inode.
- Là một cấu trúc dữ liệu trên filesystem, dùng để lưu toàn bộ thông tin về một file — trừ tên file và nội dung file. Trong Linux, **tên file không thuộc về file**. Tên file chỉ là một mục trong thư mục, trỏ tới một inode. Còn inode mới là "danh tính thật" của file.

Mỗi inode lưu các thông tin sau:
- **Loại file**: file thường, thư mục, symlink, socket, device...
- **Quyền truy cập** (`rwxr-xr-x`)
- **UID / GID**: chủ sở hữu và nhóm
- **Kích thước** file tính bằng byte
- **Timestamps**: `atime` (lần truy cập cuối), `mtime` (lần sửa nội dung cuối), `ctime` (lần đổi metadata cuối)
- **Link count**: số lượng hard link đang trỏ tới inode này
- **Con trỏ tới các block dữ liệu**: địa chỉ các khối trên đĩa chứa nội dung thật

Ví dụ: Thư mục thật ra chỉ là một file đặc biệt, chứa một bảng ánh xạ **tên → số inode**. Vì vậy khi bạn mở `/home/user/baocao.txt`, kernel sẽ đi tìm từng bước: đọc thư mục `/` để tìm inode của `home`, đọc `home` để tìm inode của `user`, rồi đọc `user` để tìm inode của `baocao.txt`, cuối cùng mới đọc các block dữ liệu từ inode đó.

```
Thư mục (directory entry)     Inode                Data blocks
┌──────────────────────┐    ┌──────────────────┐   ┌──────────┐
│ "baocao.txt" → 1234  │───►│ inode 1234       │──►│ block 50 │
│ "ketqua.txt" → 1234  │───►│ quyền, chủ sở hữu│──►│ block 51 │
│ "anh.jpg"    → 5678  │    │ size, timestamps │   └──────────┘
└──────────────────────┘    │ link count = 2   │
                            └──────────────────┘
```

**UUID:** ID duy nhất của partition

**Swap:** Bộ nhớ ảo dùng disk thay RAM, dùng khi RAM đầy.

**XEM THÔNG TIN DISK / Block Device**

```shell
lsblk                      # Liệt kê block devices dạng cây (disk, partition, lvm, mount point)
lsblk -f                   # Kèm filesystem type, UUID, label
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE

blkid                      # UUID, LABEL, TYPE của từng partition
fdisk -l                   # Liệt kê toàn bộ disk + bảng partition (MBR/GPT)
parted -l                  # Tương tự fdisk, hỗ trợ GPT tốt hơn

df -h                      # Dung lượng filesystem đã mount (human-readable)
df -hT                     # Kèm loại filesystem

cat /proc/partitions       # Danh sách partition ở mức kernel
hdparm -I /dev/sda         # Thông tin chi tiết ổ cứng (SMART, model...)
smartctl -a /dev/sda       # Tình trạng SMART (cần smartmontools)
```

**TẠO & QUẢN LÝ PARTITION**

```shell
fdisk /dev/sdb             # Tạo/sửa/xoá partition kiểu MBR (interactive)
                           # n=new, d=delete, p=print, t=type, w=write
# Trong fdisk:
n                  # Tạo partition mới
d                  # Xóa partition
w                  # Ghi thay đổi
q                  # Thoát không lưu

parted /dev/sdb            # Công cụ partition hỗ trợ GPT, dùng cho disk >2TB
parted /dev/sdb mklabel gpt
parted /dev/sdb mkpart primary ext4 0% 100%

gdisk /dev/sdb             # Giống fdisk nhưng cho GPT

partprobe                  # Báo kernel đọc lại bảng partition sau khi sửa
partprobe /dev/sdb

udevadm settle             # Chờ udev xử lý xong event thiết bị
```

**TẠO FILESYSTEM**

```shell
mkfs.ext4 /dev/sdb1     # Format ext4
mkfs.xfs /dev/sdb1      # Format xfs
mkfs.vfat /dev/sdb1     # Format FAT32
mkfs.btrfs /dev/sdb1

mkswap /dev/sdb2            # Tạo swap
wipefs -a /dev/sdb1          # Xoá sạch signature filesystem cũ trước khi format lại
mkfs.xfs -f /dev/sdb1        # -f: force format dù đã có filesystem
```

**CHECK & REPAIR FILESYSTEM**

```shell
fsck /dev/sdb1         # Check filesystem
fsck -y /dev/sdb1      # Auto fix
```

**MOUNT / UNMOUNT**

```shell
mount /dev/sdb1 /mnt/data     # Mount vào thư mục
umount /dev/sdb1              # Unmount
umount /mnt/data              # Unmount theo mount point


fuser -mv /mnt/data          # Xem process nào đang dùng mount point
lsof +D /mnt/data            # Tương tự `fuser`, liệt kê file đang mở trong thư mục
mount                        # Liệt kê toàn bộ mount hiện tại
findmnt                      # Hiển thị mount dạng cây, dễ đọc hơn
findmnt /dev/sdb1
```

**AUTO MOUNT vĩnh viễn (FSTAB)**

```shell
nano /etc/fstab

# Ví dụ:
/dev/sdX1  /mnt/data  ext4  defaults  0  2

# Hoặc dùng UUID:
UUID=xxxx-xxxx  /mnt/data  ext4  defaults  0  2
```

```bash
mount -a                     # Test fstab, mount hết các entry chưa mount trong file `/etc/fstab`
mount -av                    # Verbose, kiểm tra lỗi fstab trước khi reboot
```

**LVM (LOGICAL VOLUME MANAGER)**

```shell
# Xem
pvdisplay  # Xem physical volume
vgdisplay  # Xem volume group
lvdisplay  # Xem logical volume

# Tạo
pvcreate /dev/sdb1                # Tạo physical volume
vgcreate my_vg /dev/sdb1          # Tạo volume group
lvcreate -L 10G -n my_lv my_vg    # Tạo logical volume

vgextend vg_data /dev/sdc1 # Thêm disk vào VG

# Format + mount
mkfs.ext4 /dev/my_vg/my_lv
mount /dev/my_vg/my_lv /mnt/data

# Resize
lvextend -L +5G /dev/my_vg/my_lv
resize2fs /dev/vg_data/lv_ceph      # Resize ext4 sau khi lvextend
xfs_growfs /mnt/data                # Resize XFS (mount point, không phải device)


# Xóa
lvremove /dev/vg_data/lv_ceph
vgremove vg_data
pvremove /dev/sdb1
```

**SWAP**

```shell
free -h                      # Xem RAM + swap đang dùng
swapon --show                # Danh sách swap đang active
swapon /dev/sdb2             # Bật swap partition
swapoff /dev/sdb2            # Tắt swap
mkswap /dev/sdb2 && swapon /dev/sdb2

# Swap file thay vì partition:
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
# fstab: /swapfile swap swap defaults 0 0
```

**DETACH / ATTACH DISK (SERVER / CLOUD)**

```shell
echo 1 > /sys/block/sda/device/delete   # Remove disk (cẩn thận)
```

---
# Network

## Lệnh cơ bản

`ip` – Công cụ quản lý mạng hiện đại (thay ifconfig)

```shell
ip [OPTION] OBJECT { COMMAND | help }
```

```shell
ip a         # Xem địa chỉ IP của các interfaces
ip -c a      # Xem địa chỉ IP có màu dễ nhìn
ip -br a     # Chỉ xuất IP và interface
ip addr show ens33 # Chỉ xem thông tin của interface ens33

ip link      # Xem card mạng
ip route     # Bảng định tuyến
```

`ifconfig` – Cách cũ để xem cấu hình mạng

Lệnh này đang bị thay thế bởi `ip` nhưng vẫn xuất hiện trên nhiều hệ thống cũ.

```shell
ifconfig
```

`ping` – Test kết nối tới server

```shell
ping [OPTIONS] <destination_IP>
```

| Option   | Ý nghĩa                         |
| -------- | ------------------------------- |
| `-c 4`   | Chỉ ping 4 lần                  |
| `-i 0.5` | Interval time giữa các lần ping |

`traceroute` – Xem đường đi gói tin qua các router trung gian (có thể phải cài thêm package)

```shell
traceroute google.com
```

`nslookup` - Kiểm tra DNS, giúp kiểm tra xem DNS đang phân giải tên miền như thế nào. `nslookup` dùng để hỏi DNS: "Tên này tương ứng với IP nào?" hoặc "IP này tương ứng với tên nào?"

```shell
# Hỏi máy chủ DNS để tìm địa chỉ IP của `google.com`
nslookup google.com
```

**Restart lại dịch vụ mạng**

```shell
sudo systemctl restart systemd-networkd
sudo systemctl restart NetworkManager
sudo systemctl restart networking
```

**Xem địa chỉ mạng nhanh**

```shell
hostname -I
```


`ss` – Xem các port đang mở (thay netstat)

```shell
ss -tulnp
```

| Option | Ý nghĩa            |
| ------ | ------------------ |
| `-t`   | TCP                |
| `-u`   | UDP                |
| `-l`   | Lắng nghe          |
| `-n`   | Không resolve name |
| `-p`   | Hiện process       |

`netstat` – Cách cũ để xem port (có thể phải cài thêm package)

```shell
netstat -tuln
```

`lsof` – Xem process đang chiếm port

```shell
lsof -i :80
lsof -i :443
lsof -i TCP
lsof -i :3000
```

|Option|Ý nghĩa|
|---|---|
|`-i`|Internet connections|
|`:PORT`|Xem theo cổng|

`curl`: truyền tải dữ liệu giữa thiết bị và máy chủ thông qua các địa chỉ URL, hỗ trợ đa giao thức (HTTP, HTTPS, FTP, FTPS, SFTP, SCP, Telnet, LDAP, v.v..).

```shell
curl [tùy chọn] [URL]
# ví dụ:
sudo curl -fsSL [URL] -o [PATH]
```

| Option          | Ý nghĩa                                             |
| --------------- | --------------------------------------------------- |
| `-o [PATH]`     | Viết nội dung (stdout) vào file với tên tự chọn     |
| `-O`            | Viết nội dung (stdout) vào file theo tên lấy từ URL |
| `-X [METHOD]`   | Chọn method (GET/POST/PUT/DELETE)                   |
| `-H "[HEADER]"` | Header                                              |
| `-d`            | Body                                                |
| `-I`            | Chỉ lấy header                                      |
| `-v`            | Xem chi tiết                                        |
| `-s`            | silent mode                                         |

`wget`: là công cụ tải nội dung từ web, được thiết kế chủ yếu để tải file và truy xuất tài nguyên từ các máy chủ web (hỗ trợ giao thức HTTP, HTTPS, hoặc FTP).

```shell
wget [OPTIONS] [URL]
```

| Tùy chọn                                  | Mô tả                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `-O [file_name]`                          | Lưu tệp tải về với tên + PATH cụ thể.                                                            |
| `-P [DIR-PATH]`                           | Chỉ định thư mục lưu file tải về và giữ tên file gốc                                             |
| `-c`                                      | Tiếp tục tải tệp nếu quá trình bị gián đoạn.                                                     |
| `-b`                                      | Tải xuống ở chế độ nền (background).                                                             |
| `-r`                                      | Tải xuống toàn bộ trang web (recursive).                                                         |
| `--limit-rate=[speed]`                    | Giới hạn tốc độ tải xuống (ví dụ: 100k, 1m).                                                     |
| `--no-check-certificate`                  | Bỏ qua xác minh chứng chỉ SSL/TLS.                                                               |
| `--user=[username] --password=[password]` | Cung cấp thông tin đăng nhập khi tải xuống từ nguồn yêu cầu xác thực.                            |
| `-i list.txt`                             | Tải xuống nhiều tệp cùng lúc từ danh sách, `list.txt` chứa danh sách các URL (mỗi dòng một URL). |

**So sánh `curl` vs `wget`**:

| **Tiêu chí**                       | **curl (Client URL)**                                                                                                               | **wget (World Wide Web get)**                   |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| **Mục đích chính**                 | Tương tác API, kiểm tra mạng, truyền nhận dữ liệu                                                                                   | Tải file, tải đệ quy toàn bộ thư mục/website    |
| **Giao thức hỗ trợ**               | Rất nhiều: HTTP, HTTPS, FTP, FTPS, SFTP, SCP, LDAP, SMTP, POP3, IMAP, MQTT, DICT...                                                 | Chủ yếu tập trung vào HTTP, HTTPS, FTP, FTPS    |
| **Tải đệ quy (Recursive)**         | ❌ Không hỗ trợ                                                                                                                      | Có (tải cả thư mục, mirror nguyên trang web)    |
| **Đầu ra mặc định**                | In nội dung nhận được ra màn hình (`stdout`)                                                                                        | Tự động lưu thành file trên ổ đĩa               |
| **Thao tác HTTP method**           | Đầy đủ: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`...                                                                          | Chủ yếu là `GET` (có hỗ trợ cơ bản `POST`)      |
| **Xử lý Redirects (301/302)**      | Mặc định **không** theo (cần thêm cờ `-L`)                                                                                          | Mặc định **tự động** chuyển hướng theo          |
| **Khả năng tiếp tục tải (Resume)** | Có (cờ `-C -`)                                                                                                                      | Có (cờ `-c`), hoạt động tự nhiên và mạnh mẽ hơn |
| **Tình huống nên dùng**            | Tải file trong script (xử lý đầu ra trong pipeline do output là stdout), gọi REST API, xử lý HTTP request phức tạp (header, method) | Tải file thông thường                           |

`whois` – Xem thông tin domain (có thể cần tải thêm package)

```shell
whois google.com
```

`nc` (netcat) – Test port & kết nối (có thể cần tải thêm package)

```shell
nc -zv 127.0.0.1 80
```

`nmap` – Scan mạng (có thể cần tải thêm package)

```shell
nmap 192.168.1.1
nmap -p 1-1000 192.168.1.1
```

---
## Cấu hình IP tĩnh

- **Tạm thời - quay lại cấu hình ban đầu sau khi reboot**

```shell
# Gán địa chỉ IP tĩnh cho interface eth0
sudo ip addr add 192.168.1.100/24 dev eth0

# Gỡ IP address cho interface eth0
sudo ip addr flush dev eth0

# Bật / Tắt interface eth0
sudo ip link set eth0 [up/down]

# Thêm route tạm thời
sudo ip route add 192.168.2.0/24 via 10.10.10.1 dev eth1

# Xóa route
sudo ip route del 192.168.2.0/24

# Cấu hình Default Gateway 
sudo ip route add default via 192.168.1.1 dev eth0

# Kiểm tra interface và route
ip addr show eth0
ip route
```

- **Vĩnh viễn bằng Netplan**

```shell
# Bước 0: Kiểm tra có cài Netplan chưa
sudo which netplan
command -v netplan
```

```shell
# 📌 Bước 1: Mở file cấu hình mạng của Netplan phù hợp
sudo nano /etc/netplan/50-cloud-init.yaml
```

```shell
# 📌 Bước 2: Thiết lập IP tĩnh cho interface
network:
  version: 2
  ethernets:
    eth0:
      set-name: <nic-name> # name of vNIC (eth1 or ens34)
      dhcp4: false
      dhcp6: false
      match:
        macaddress: 00:50:56:00:00:0b
      addresses:
      - 192.168.1.100/24
      routes:
      - to: 192.168.2.0/24
        via: 10.10.10.1
      - to: default # default gateway của NIC
        via: 192.168.1.1
        metric: 100 # priority (càng thấp càng ưu tiên)
      nameservers:
        addresses:[8.8.8.8. 4.4.4.4]
        search: [lab.internal] # khi gõ `ping web01` tự động --> `ping web01.lab.internal`
```

```shell
# 📌 Bước 3: Áp dụng cấu hình mới
sudo netplan generate # syntax check
sudo netplan apply
```

- **Cấu hình IP tĩnh vĩnh viễn bằng NetworkManager:**

```shell
# 1. Kiểm tra
systemctl is-enabled NetworkManager
command -v nmcli
nmcli --version
```

```shell
nmcli connection show # Xem tên NIC muốn gán IP

sudo nmcli con add type ethernet ifname <NIC> con-name lab ipv4.method manual ipv4.addresses 10.10.10.5/24
#hoặc
sudo nmcli connection modify "Wired connection 1" \
    ipv4.method manual \
    ipv4.addresses 192.168.20.10/24 \
    ipv4.gateway 192.168.20.1 \
    ipv4.dns "8.8.8.8 1.1.1.1"

# Restart connection
sudo nmcli con up lab
# hoặc
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"

# Kiểm tra
nmcli device show ens33
```

- Cấu hình IP vĩnh viễn bằng `ifupdown`:

```shell
# Kiểm tra có ifupdown trên hệ thống không
sudo which ifup ifdown
command -v ifup
```

```shell
# Cấu hình
sudo tee /etc/network/interfaces.d/lab >/dev/null <<'EOF'
auto ens37
iface ens37 inet static
    address 192.168.20.10
    netmask 255.255.255.0
    gateway 192.168.20.1
    dns-nameservers 8.8.8.8 1.1.1.1
EOF

# Restart
sudo systemctl restart networking
# hoặc
sudo ifdown ens37
sudo ifup ens37
```

- Cấu hình IP tĩnh bằng `systemd-networkd`

```shell
# Kiểm tra có bật không
systemctl is-active systemd-networkd
```

```shell
# Nếu bật. Tạo file và thêm cấu hình
sudo tee /etc/systemd/network/10-ens33.network >/dev/null << 'EOF'
[Match]
Name=ens33

[Network]
Address=192.168.20.10/24
Gateway=192.168.20.1
DNS=8.8.8.8
DNS=1.1.1.1
EOF

# Kiểm tra
sudo systemctl restart systemd-networkd
```

| Cơ chế               | Bản chất                                                                                                                                                                                                          | Cấu hình IP tĩnh? | Persistent? | Thường gặp                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------: | ----------: | -------------------------------------------------------------------------------- |
| `ip`                 | Công cụ dòng lệnh giao tiếp với Linux kernel thông qua Netlink để xem và cấu hình trực tiếp trạng thái mạng như interface, địa chỉ IP, route và neighbor; không tự lưu cấu hình để duy trì sau khi khởi động lại. |                 ✅ |           ❌ | Mọi Linux                                                                        |
| **systemd-networkd** | Dịch vụ quản lý mạng chạy nền, đọc cấu hình từ các file `.network`, `.netdev` và `.link`, sau đó cấu hình interface, địa chỉ IP, route và DHCP thông qua Linux kernel.                                            |                 ✅ |           ✅ | Server, Arch Linux / Minimal Linux                                               |
| **NetworkManager**   | Dịch vụ quản lý mạng chạy nền (daemon network manager), quản lý kết nối và trạng thái mạng thông qua connection profile; hỗ trợ Ethernet, Wi-Fi, DHCP, IP tĩnh, DNS và tự động kích hoạt kết nối.                 |                 ✅ |           ✅ | Debian / Ubuntu Desktop, RHEL / Rocky Linux / AlmaLinux / Fedora / CentOS Stream |
| **Netplan**          | Công cụ khai báo cấu hình mạng theo YAML, chuyển cấu hình cho backend như `systemd-networkd` hoặc NetworkManager thực thi; không trực tiếp quản lý trạng thái mạng liên tục.                                      |                 ✅ |           ✅ | Ubuntu Server, Ubuntu Core                                                       |
| **ifupdown**         | Framework cấu hình mạng dựa trên `/etc/network/interfaces`, sử dụng các lệnh `ifup` và `ifdown` để áp dụng hoặc gỡ cấu hình interface; không phải daemon quản lý mạng liên tục theo mô hình NetworkManager.       |                 ✅ |           ✅ | Debian, legacy systems                                                           |

```ad-warning
Chỉ nên cấu hình IP tĩnh tại 1 nơi duy nhất (NetworkManager/ifupdown/netplan) để tránh bị lỗi/xung đột

```

```ad-note
Khi gán IP vào interface (NIC), kiểm tra bằng lệnh `ip a` thì thấy các interface đều UP. Điều này không có nghĩa là ta đã gán đúng IP trong dải subnet. Ví dụ interface `eth1` kết nối tới dải mạng `192.168.10.0/24`, dù ta cấu hình ip tĩnh là `192.168.20.10` thì status của `eth1` vẫn là UP.

```

**Phân tầng kiến trúc**:
- **Tầng 3 (High-Level Frontends / Abstraction Layers):** Netplan (`/etc/netplan/*.yaml`),  ifupdown cũ (`/etc/network/interfaces`)
- **Tầng 2: Network Daemons / State Managers (Backends)**: systemd-networkd (Tối ưu Server/Container), NetworkManager (Tối ưu Desktop/Laptop).
- **Tầng 1: Kernel Space & Driver Level**: Netlink API / Sysfs, IP Routing, VLAN, Bridge, Bonding, WireGuard (Kernel), NIC.

---
## Cấu hình IP Forwarding 

- **Tạm thời**

```shell
# Ghi giá trị mới vào tham số (tạm thời)
sudo sysctl -w net.ipv4.ip_forward=1
```

- **Vĩnh viễn**

1. **Sửa file cấu hình:**

```shell
sudo vim /etc/sysctl.d/99-ip-forward.conf 
```

2. **Bỏ comment hoặc thêm dòng:**

```bash
net.ipv4.ip_forward = 1
```

3. **Áp dụng thay đổi cấu hình:**

```bash
# Tải lại cấu hình từ file (mặc định là `/etc/sysctl.conf`)
sudo sysctl -p 
# Hoặc nạp từ một file cụ thể
sudo sysctl -p /etc/sysctl.d/99-custom.conf
# Hoặc nạp lại toàn bộ file trong /etc/sysctl.d/
sudo sysctl --system 
```

4. **Kiểm tra**

```shell
# Xem giá trị hiện tại của một tham số
sysctl net.ipv4.ip_forward
# Xem toàn bộ tham số kernel hiện có
sysctl -a
```

---
## Cấu hình DNS

1. **Cấu hình Name Server (vĩnh viễn)**

- Mở file `/etc/resolv.conf` để chỉnh sửa:

```shell
# This file `/etc/resolv.conf` is a symlink pointing to `/run/systemd/resolve/stub-resolv.conf` (managed by systemd-resolved)
sudo nano /etc/resolv.conf
```

- Thêm dòng ( Rồi lưu bằng `CTRL + X`, `Y`, `ENTER`)

```shell
nameserver 8.8.8.8
nameserver 8.8.4.4
```

- Kiểm tra

```shell
getent hosts google.com
```

```ad-note 
Khi cần dịch domain sang IP, Glibc Resolver sẽ đọc trực tiếp file `/etc/resolv.conf` để tìm xem DNS server ở đâu (nameserver)

Nếu `/etc/resolv.conf` là 1 symlink trỏ đến `/run/systemd/resolve/stub-resolv.conf`: Trong file `/etc/resolv.conf` thì nameserver `127.0.0.53` là **stub listener** (một DNS server giả lập ngay trên localhost do systemd-resolved quản lý). Mọi truy vấn DNS sẽ đi tới `127.0.0.53`, rồi **systemd-resolved** mới là bên thực sự quyết định forward đi đâu (nạp cấu hình dns của mỗi NIC từ Netplan)

File `/run/systemd/resolve/resolv.conf`: nội dung chứa list toàn bộ upstream DNS server mà `systemd-resolved` đã tổng hợp từ: Network configuration (Netplan / `systemd-networkd` / NetworkManager) + DHCP leases nhận từ các interface + Cấu hình tĩnh trong `/etc/systemd/resolved.conf`. Do đó, các DNS server hiển thị trong file này chính là các DNS server mà stub listener sẽ forward truy vấn tới.

Trong file `/etc/resolv.conf`, nếu có nhiều nameserver, nó sẽ thử từng cái theo order từ trên xuống, nếu server đầu tiên bị timeout (ví dụ 127.0.0.53 --> systemd-resolved không chạy) thì glibc mới fallback sang dòng tiếp theo (8.8.8.8), rồi tiếp đến 1.1.1.1. Nếu server đầu tiên phản hồi thì nó sẽ dừng lại và không gọi tiếp 8.8.8.8 hoặc 1.1.1.1
```

2. Cấu hình DNS tạm thời bằng **systemd-resolved**

```shell
# Kiểm tra
systemctl status systemd-resolved

# Cấu hình dns cho interface
sudo resolvectl dns ens33 8.8.8.8
```

```shell
# Kiểm tra
resolvectl status
resolvectl dns
resolvectl status ens33
resolvectl query web01.lab.internal
ping google.com
getent hosts google.com
```

3. **Cấu hình DNS nội bộ**: phân giải tên miền thành IP. Ánh xạ hostname tĩnh: Ánh xạ trực tiếp tên máy sang IP/domain name trên chính máy đó, không cần truy vấn DNS server.

```shell
echo -e "<IP>\t<domain name>\t<hostname>" | sudo tee -a /etc/hosts
```

4. Cách cấu hình DNS khác

```
systemd-networkd
NetworkManager
netplan
```

```ad-warning
Chỉ nên cấu hình DNS tại 1 nơi duy nhất (NetworkManager/ifupdown/netplan) để tránh bị lỗi

```

---
## SSH

**SSH (Secure Shell)** là giao thức giúp lập trình viên:

- Kết nối vào server từ xa qua terminal
- Mã hóa dữ liệu (an toàn hơn Telnet)
- Quản trị server, deploy ứng dụng, dùng git, docker, systemctl
- Forward port, tunnel dịch vụ nội bộ

**Mặc định chạy trên port:** `22`

SSH dùng **cặp khóa**

| Loại         | Nằm ở đâu          | Dùng làm gì                              |
| ------------ | ------------------ | ---------------------------------------- |
| `id_rsa`     | Máy user (PRIVATE) | Giải mã challenge từ máy server cung cấp |
| `id_rsa.pub` | Server (PUBLIC)    | Mã hóa challenge để máy user giải mã     |

Các file liên quan cần quan tâm của SSH:
- `~/.ssh/config`
- `/etc/ssh/sshd_config`

**SSH Agent:** là một chương trình chạy nền có nhiệm vụ quản lý các private key một cách tiện lợi và an toàn, mà không cần nhập passphrase mỗi lần kết nối. Ví dụ khi không có ssh agent: khi kết nối tới 1 server, nếu private key của bạn có passphrase → bạn phải nhập lại mỗi lần 👉 SSH Agent giúp bạn: Nhập passphrase **1 lần duy nhất**, sau đó nó **giữ key trong RAM**, những lần SSH sau → **không cần nhập lại**

```shell
# start agent --> nếu dùng Git Bash thì nó chỉ start trong session hiện tại, session sau phải start lại
eval "$(ssh-agent -s)"

# Add private key vào agent
ssh-add ~/.ssh/id_rsa
ssh-add -t 3600 ~/.ssh/id_rsa # có thời gian tồn tại

# List các private key đã add vào agent
ssh-add -l
ssh-add -L # chi tiết hơn

# Xóa key khỏi agent
ssh-add -d ~/.ssh/id_rsa
ssh-add -D # Xóa hết

# Stop SSH Agent
ssh-agent -k

# Kiểm tra xem Agent có đang chạy không
echo $SSH_AUTH_SOCK # dùng lệnh trong Git Bash, Linux
```

👉 Quan trọng:  **Private key không bị gửi đi đâu cả**, chỉ dùng để ký.

```ad-warning
title: Lưu ý
Window có SSH agent riêng (dùng bởi PowerShell, CMD, OpenSSH của Window), Git bash có SSH agent riêng --> Mỗi agent quản lý key riêng

```


1. **Kết nối SSH tới máy đích**

```shell
ssh [user]@[host/IP]
# hoặc
ssh -p [port] [user]@[host/IP]
```

```shell
ssh root@192.168.1.10
ssh ubuntu@34.125.23.45
ssh -p 2222 root@myserver.com
```

| Option                        | Ý nghĩa                                                                                 |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| `-p`                          | Chỉ định port                                                                           |
| `-i`                          | Chỉ định path của private key                                                           |
| `-v`                          | Hiển thị log debug                                                                      |
| `-X`                          | Forward giao diện đồ họa (GUI)                                                          |
| `-L`                          | Local port forwarding                                                                   |
| `-R`                          | Remote port forwarding                                                                  |
| `-N`                          | Không mở shell (dùng cho tunnel)                                                        |
| `-C`                          | Dùng compression                                                                        |
| `-T`                          | Không tạo pseudo-terminal -> Kiểm tra SSH authentication với server có thành công không |
| `-o StrictHostKeyChecking=no` | Bỏ qua việc hỏi "yes/no" và tự động chấp nhận key của server lạ.                        |

2. **Tạo cặp public và private key ở máy người dùng:**

```shell
ssh-keygen
ssh-keygen -t [rsa/ed25519/ecdsa] -b 4096 -f [path/file_name] -C "comment..." -N "<passphrase>"
```

3. **Đưa public key lên server/máy đích**

- Mục đích của nó là cài đặt **Public Key** của máy client vào file `~/.ssh/authorized_keys` trên server từ xa.
- Để hoàn thành việc đưa public key vào server đích, cần xác thực với server đích (nhập mật khẩu của user, hoặc cách khác tùy thuộc cấu hình `sshd` của máy đích)
- Sau khi chạy lệnh này thành công, lần sau ta chỉ cần gõ `ssh user@hostname` là vào thẳng server mà không bị hỏi mật khẩu user của máy đích nữa (vẫn cần chỉ rõ private key).

```shell
ssh-copy-id -i [path_to_public/private-key] user@server_ip
```

4. **Sao chép file/thư mục giữa các máy qua SSH**

- Thường dùng khi làm việc với **Linux server / EC2 / VPS**.

```shell
# Copy từ máy host rồi chuyển lên máy đích
scp [options] <source> [user]@[host/IP]:<destination>
# Ngược lại
scp [options] [user]@[host/IP]:<source> <destination>
```

- `source` : file / folder nguồn
- `destination` : vị trí file/folder nơi đích đến của máy đích

| Option                        | Ý nghĩa                                                          |
| ----------------------------- | ---------------------------------------------------------------- |
| `-r`                          | Copy toàn bộ file/folder của thư mục (recursive)                 |
| `-i`                          | Chỉ định SSH private key (file .pem)                             |
| `-P`                          | Chỉ định port SSH                                                |
| `-v`                          | Hiển thị log chi tiết (debug)                                    |
| `-C`                          | Nén dữ liệu khi truyền                                           |
| `-o StrictHostKeyChecking=no` | Bỏ qua việc hỏi "yes/no" và tự động chấp nhận key của server lạ. |

5. **File** `~/.ssh/known_hosts`

Mục đích chính của file này là để ngăn chặn các cuộc tấn công **Man-in-the-middle (MITM)**.
Khi kết nối tới một server thành công lần đầu tiên, server đó sẽ gửi cho máy ta một **Public Key** (thường gọi là Host Key). SSH sẽ hỏi bạn: _"Bạn có tin tưởng server này không?"_. Nếu bạn chọn "Yes", SSH sẽ lưu Host Key đó vào file `~/.ssh/known_hosts`.

Ở những lần kết nối sau, SSH sẽ so sánh Host Key mà server gửi về với cái đã lưu trong `known_hosts`:

- **Nếu khớp:** Kết nối diễn ra bình thường.
    
- **Nếu không khớp:** SSH sẽ chặn kết nối và đưa ra một cảnh báo cực kỳ nghiêm trọng (màn hình chữ đỏ hoặc thông báo cảnh báo).

Nếu bật cơ chế bảo mật nghiêm ngặt (strict checking) như trên Jenkins, SSH sẽ tự động ngắt kết nối thay vì hỏi bạn _"Có muốn tin tưởng host/server này không?"_ như khi bạn thao tác trực tiếp trên terminal.

Chạy lệnh sau để tự động lấy và ghi nhận khóa public của server/host mà bạn muốn SSH tới (ví dụ: GitHub) vào file `known_hosts`:

```shell
ssh-keyscan -t ed25519 github.com >> ~/.ssh/known_hosts
```

6. **Cấu hình file** `~/.ssh/config`

```shell
# Tạo file config
touch ~/.ssh/config
chmod 600 ~/.ssh/config  # Quan trọng: Chỉ chủ sở hữu mới có quyền đọc/ghi
```

**Trường hợp 1: Quản lý nhiều tài khoản GitHub**

Tạo 2 key khác nhau (`id_rsa_personal` và `id_rsa_work`) rồi cấu hình như sau:

```shell
# Tài khoản cá nhân (A)
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_personal

# Tài khoản công ty (B)
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_work
```

**Cách dùng:** Khi clone repo của tài khoản A, ta thay `github.com` bằng `github-personal`, ví dụ: `git clone git@github-personal:username/repo.git`

**Trường hợp 2: Quản lý Server AWS/Cloud (EC2)**

```shell
Host dev-server
    HostName 13.212.xx.xx
    User ubuntu
    IdentityFile ~/keys/project-dev.pem

Host prod-server
    HostName 54.255.xx.xx
    User ec2-user
    IdentityFile ~/keys/project-prod.pem
    Port 2222
```

**Cách dùng:** Chỉ cần gõ `ssh dev-server` là xong.

| **Từ khóa**      | **Giải thích**                                                   |
| ---------------- | ---------------------------------------------------------------- |
| **Host**         | Tên gợi nhớ ta tự đặt (Alias).                                   |
| **HostName**     | IP thật hoặc Domain (github.com, 1.2.3.4).                       |
| **User**         | Username đăng nhập (ubuntu, ec2-user, git).                      |
| **IdentityFile** | Đường dẫn tới file Private Key (`.pem` hoặc `id_rsa`).           |
| **Port**         | Cổng SSH (mặc định là 22, nếu server đổi cổng thì điền vào đây). |

7. **File `~/.ssh/authorized_keys`**:
- Là file cấu hình quan trọng được dịch vụ SSH daemon (`sshd`) sử dụng để **lưu trữ danh sách các khóa công khai (public keys) được phép đăng nhập vào tài khoản đó mà không cần mật khẩu**.
- Workflow: PC A SSH tới PC B --> PC B sẽ tạo 1 challenge được mã hóa bới public key của PC A --> PC A phải có private key tương ứng thì mới giải mã challenge được --> Nếu giải mã thành công thì PC B cho phép PC A đăng nhập vào (không cần nhập password của user PC B).
- Nếu PC B không có public key của PC A trong file `~/.ssh/authorized_keys` thì sẽ chuyển sang các phương thực khác (Tùy thuộc vào cấu hình trong file `/etc/ssh/sshd_config` của PC B). Ví dụ: xác thực bằng tài khoản user của PC B nếu PC B cho phép xác thực bằng mật khẩu (`PasswordAuthentication yes`), nhưng nếu `PasswordAuthentication no` và không còn phương thức nào khác hợp lệ, thì PC B sẽ ngắt kết nối và PC A sẽ nhận thông báo lỗi từ chối truy cập

---
## Cấu hình NTP Server với chrony

`date`: Lệnh phổ biến nhất dùng để xem hoặc định dạng lại thời gian hiện tại của hệ thống (System Clock) theo ý muốn.
`timedatectl`: (thuộc hệ thống `systemd`) dùng để xem và thay đổi cấu hình đồng hồ hệ thống, múi giờ, và trạng thái đồng bộ thời gian.

Hệ điều hành Linux thực tế duy trì **2 loại đồng hồ song song**:

- **System Clock:** đồng hồ hệ thống, do Linux kernel quản lý, hoạt động bằng cách đếm số ngắt đồng hồ (timer interrupts). Đây là mốc thời gian thực sự dùng cho hệ thống (ghi log file, chạy cron job, database timestamp). Khi khởi động máy (boot), Linux sẽ đọc giờ từ RTC một lần duy nhất để nạp giá trị ban đầu cho System Clock. Sau đó, hai đồng hồ này chạy hoàn toàn độc lập. Có thể được điều chỉnh bởi Chrony, NTP hoặc quản trị viên theo nguồn NTP server.
- **RTC (Real-Time Clock):** đồng hồ phần cứng, nằm trong phần cứng máy tính (chip mạch tích hợp độc lập nằm trực tiếp trên bo mạch chủ - motherboard) hoặc được máy ảo mô phỏng, thường được duy trì bởi phần cứng và nguồn điện dự phòng, vậy nên RTC vẫn tiếp tục chạy và duy trì ngày giờ chính xác ngay cả khi máy tính bị rút nguồn điện hoàn toàn hoặc tắt máy (power off). Không tự động đồng bộ với máy chủ NTP, RTC **có thể** được kernel cập nhật theo System Clock thông qua cơ chế `rtcsync` (Chronry, cập nhập định kỳ, không liên tục) để giúp giữ thời gian phù hợp cho lần khởi động tiếp theo.

==> **Điểm quan trọng**: Chrony không đồng bộ trực tiếp RTC vì Chrony chủ yếu điều chỉnh System Clock

**Template config file NTP server/client (`/etc/chrony/conf.d/file.conf`):**

```shell
# ==================================================
# CHRONY SERVER CONFIGURATION
# Ubuntu Linux
# Server IP: 192.168.10.10
# Client subnet: 192.168.10.0/24
# ==================================================

# 1. Upstream NTP sources, `iburst` gửi các packet nhanh tới NTP sources tại thời điểm startup để giúp đồng bộ ban đầu nhanh hơn.
pool pool.ntp.org iburst           # a pool of multiple DNS-resolving NTP servers
server time.google.com iburst      # a single NTP server
server time.cloudflare.com iburst

# File ghi nhận độ trôi (drift) của xung nhịp phần cứng để hiệu chuẩn khi mất kết nối
driftfile /var/lib/chrony/chrony.drift

# Cho phép nhảy giờ (step) thay vì chỉnh trôi (slew) nếu lệch quá 1 giây trong 3 lần cập nhật đầu. Sau 3 update đầu thì dùng lại "slew"
# Step the system clock if the offset is larger than 1.0 second, but only within the first 3 clock updates.
makestep 1 3

# Bật cơ chế đồng bộ RTC theo System Clock định kỳ được Linux kernel hỗ trợ 
rtcsync

# Allow NTP clients from the internal subnet
allow 192.168.10.0/24

# Cách ly: Nếu mất Internet hoàn toàn, vẫn tự đóng vai trò Stratum 10 để mạng nội bộ không bị đứt đồng bộ 
local stratum 10

# Ghi log các thông số đo đạc
logdir /var/log/chrony
log tracking measurements statistics
```

**Stepping vs Slewing:**
- **Stepping (`makestep`):** Đặt lại đồng hồ tức thì (nhảy cóc). Nguy hiểm nếu hệ thống đang chạy database transactional vì có thể làm lùi thời gian (_backward time jump_).
- **Slewing:** Tăng tốc hoặc làm chậm nhịp tick của kernel để đồng hồ hội tụ từ từ. An toàn cho ứng dụng nhưng mất thời gian để bù trừ nếu khoảng lệch lớn. Cấu hình `makestep 1 3` đảm bảo chỉ nhảy giờ lúc boot, sau đó luôn dùng slewing.

Lệnh `chronyc`

```shell
chronyc tracking       # Kiểm tra tổng quan trạng thái máy trạm: Xem Stratum hiện tại, Reference ID, độ lệch thời gian (`System time`), độ trôi tần số (`Frequency`), và tổng trễ (`Root delay`).
chronyc sources -v     # Xem danh sách các nguồn thời gian (Upstream NTP Servers): `^*` là nguồn đang dùng, `^+` là nguồn hợp lệ và được kết hợp với nguồn đang chọn, `^-` là nguồn hợp lệ nhưng không được sử dụng trong phép kết hợp, `^?` là nguồn chưa đủ dữ liệu, chưa truy cập được hoặc nguồn chưa hợp lệ, `Reach = 377` là kết nối hoàn hảo
chronyc sourcestats -v # Xem thông số thống kê chi tiết của từng nguồn: Hiển thị số mẫu đo (`NP`), số mẫu dùng tính toán (`NR`), độ lệch tần số (`Freq ppm`), và độ phân tán sai số (`Std Dev`).
chronyc serverstats -v # Hiển thị số liệu thống kê tổng hợp về lưu lượng gói tin NTP mà server đã nhận, xử lý hoặc từ chối từ các client.
chronyc rtcdata        # Kiểm tra đồng bộ đồng hồ phần cứng RTC (Real-Time Clock)
sudo chronyc clients        # Kiểm tra danh sách các Client đang lấy giờ từ server: Hiển thị IP client, số lượng gói tin request/drop, và phiên bản NTP mà client đang dùng.

# Đọc lại và reload file cấu hình
sudo chronyc reload sources
sudo systemctl restart chrony
```

| Command               | Description                                                                            |
| --------------------- | -------------------------------------------------------------------------------------- |
| `chronyc tracking`    | Display system clock performance, offset, frequency, and stratum.                      |
| `chronyc sources`     | List current time sources, their states, and offsets.                                  |
| `chronyc sourcestats` | Display drift and offset estimation statistics for active sources.                     |
| `chronyc serverstats` | Print statistics about NTP packets received and sent.                                  |
| `chronyc activity`    | Check how many NTP sources are online vs. offline.                                     |
| `chronyc clients`     | Show a list of clients that have accessed the server (if configured as an NTP server). |

| Command                      | Action                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| `chronyc makestep`           | Force an immediate clock step/jump to fix a large time offset right now.             |
| `chronyc burst 4/4`          | Send a burst of 4 quick requests to all sources to speed up initial synchronization. |
| `chronyc online` / `offline` | Tell `chronyd` that network links are up or down for specific sources.               |
| `chronyc waitsync`           | Wait until the system clock is synchronized (useful in shell scripts).               |

```ad-note
Khi cấu hình NTP client vừa có pool Upstream NTP sources, vừa có internal NTP server. Chrony sẽ đánh giá các nguồn thời gian rồi chọn nguồn phù hợp nhất dựa trên trạng thái và thuật toán lựa chọn nguồn. Kiểm tra nguồn được chọn `^*` bằng lệnh `chronyc sources -v`> Nếu muốn toàn bộ NTP client đồng bộ qua NTP server nội bộ --> xóa các pool upstream NTP sources, chỉ giữ lại cấu hình internal NTP server.

```

---
## Cấu hình Internal PKI với OpenSSL

### Command Cheatsheet

**Version and help:**

| Command              | Description                          |
| -------------------- | ------------------------------------ |
| `openssl version`    | Show OpenSSL version                 |
| `openssl version -a` | Show build details and paths         |
| `openssl help`       | List available commands              |
| `openssl req -help`  | Show help for the req command        |
| `openssl x509 -help` | Show help for certificate inspection |

**Private Keys**: Generate RSA and elliptic-curve private keys.

| Command                                                                                      | Description                         |
| -------------------------------------------------------------------------------------------- | ----------------------------------- |
| `openssl genrsa -out private.key 2048`                                                       | Generate RSA private key            |
| `openssl genrsa -aes256 -out private.key 2048`                                               | Generate encrypted RSA key          |
| `openssl rsa -in encrypted.key -out plain.key`                                               | Remove key passphrase               |
| `openssl ecparam -name prime256v1 -genkey -noout -out ec.key`                                | Generate EC private key             |
| `openssl genpkey -algorithm RSA -aes-256-cbc -pkeyopt rsa_keygen_bits:2048 -out private.key` | Generate encrypted RSA key          |
| `openssl genpkey -algorithm ED25519 -out ed25519.key`                                        | Generate Ed25519 key                |
| `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -aes-256-cbc -out ec.key`    | Generate encrypted EC key           |
| `openssl pkey -in private.key -noout -text`, `openssl pkey -in private.key -check -noout`    | Inspect private key                 |
| `openssl pkey -in private.key -pubout -out public.pem`                                       | Extract public key from private key |
| `openssl rsa -in private.key -check -noout`                                                  | Check RSA key consistency           |

**Self-Signed Certificates:** Sign Root CA certificates, CSR and CRL.

- Self-Sign Root CA Certificate:

| Command                                                                                                   | Description                                      |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `openssl req -x509 -newkey rsa:2048 -noenc -keyout ca.key -out ca.crt -days 365`                          | Generate key and self-signed Root CA certificate |
| `openssl req -x509 -new -key ca.key -config ca.cnf -sha256 -days 3650 -out ca.crt -subj "/CN=My Root CA"` | Create and self-sign Root CA certificate         |

- Sign CSR:

| Command                                                                                                                                           | Description                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `openssl x509 -req -in domain.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out domain.crt -days 365 -sha256`                                     | Sign CSR with CA (quick)                      |
| `openssl x509 -req -in domain.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out domain.crt -days 365 -extfile domain.ext -extensions domain_cert` | Sign CSR and keep SAN from CSR (OpenSSL 3.0+) |
| `openssl ca -config ca.cnf -days 365 -notext -md sha256 -in domain.csr -out doamin.crt`                                                           | Sign CSR (`openssl ca`)                       |
| `openssl ca -config ca.cnf -in domain.csr -out domain.crt`                                                                                        | Sign CSR with CA database                     |

- Sign CRL:

| Command                                          | Description          |
| ------------------------------------------------ | -------------------- |
| `openssl ca -config ca.cnf -revoke domain.crt`   | Revoke a certificate |
| `openssl ca -config ca.cnf -gencrl -out crl.pem` | Generate CRL         |
| `openssl crl -in crl.pem -noout -text`           | Inspect CRL          |

**Certificate Signing Requests:** Create CSRs for certificate authorities.

| Command                                                                                                         | Description                  |
| --------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| `openssl req -new -newkey rsa:2048 -noenc -keyout domain.key -out domain.csr`                                   | Generate private key and CSR |
| `openssl req -new -key domain.key -sha256 -subj "/C=example.com" -out domain.csr`                               | Create CSR from existing key |
| `openssl req -new -key domain.key -out domain.csr -addext "subjectAltName=DNS:example.com,DNS:www.example.com"` | Create CSR with SAN names    |
| `openssl req -in domain.csr -noout -text`                                                                       | Inspect CSR contents         |
| `openssl req -in domain.csr -noout -subject`                                                                    | Inspect: Print CSR subject   |

**Certificate Inspection:** Read certificate fields without opening a browser.

| Command                                                   | Description                                  |
| --------------------------------------------------------- | -------------------------------------------- |
| `openssl x509 -in cert.crt -noout -text`                  | Show full certificate details                |
| `openssl x509 -in cert.crt -noout -subject`               | Show subject                                 |
| `openssl x509 -in cert.crt -noout -issuer`                | Show issuer                                  |
| `openssl x509 -in cert.crt -noout -dates`                 | Show notBefore and notAfter (validity dates) |
| `openssl x509 -in cert.crt -noout -serial`                | Show serial number                           |
| `openssl x509 -in cert.crt -noout -fingerprint -sha256`   | Show SHA-256 fingerprint                     |
| `openssl x509 -in cert.crt -noout -checkend 86400`        | Check if cert expires within 24 hours        |
| `openssl x509 -in cert.crt -noout -checkhost example.com` | Check if cert matches hostname               |

**Certificate Verification:** Verify certificates and chains against a CA.

| Command                                                                  | Description                           |
| ------------------------------------------------------------------------ | ------------------------------------- |
| `openssl verify domain.crt`                                              | Verify against system trust store     |
| `openssl verify -CAfile ca.crt domain.crt`                               | Verify against a specific CA          |
| `openssl verify -CAfile root.crt -untrusted intermediate.crt domain.crt` | Verify with intermediate certificate  |
| `openssl verify -CAfile ca.crt -crl_check -CRLfile crl.pem domain.crt`   | Verify and check revocation via CRL   |
| `openssl s_client -connect example.com:443 -verify_return_error`         | Fail connection on verification error |

**Match Key, CSR, and Certificate:** Confirm that files belong together before deployment.

| Command                                                      | Description                         |
| ------------------------------------------------------------ | ----------------------------------- |
| `openssl rsa -in domain.key -noout -modulus \| openssl md5`  | Hash RSA key modulus                |
| `openssl x509 -in domain.crt -noout -modulus \| openssl md5` | Hash certificate modulus            |
| `openssl req -in domain.csr -noout -modulus \| openssl md5`  | Hash CSR modulus                    |
| `openssl pkey -in private.key -pubout -outform pem`          | Extract public key from private key |
| `openssl x509 -in domain.crt -pubkey -noout`                 | Extract public key from certificate |

**Format Conversion:** Convert certificates between common encodings and bundles.

|Command|Description|
|---|---|
|`openssl x509 -in cert.pem -outform der -out cert.der`|Convert PEM certificate to DER|
|`openssl x509 -in cert.der -inform der -out cert.pem`|Convert DER certificate to PEM|
|`openssl pkcs12 -export -out bundle.pfx -inkey domain.key -in domain.crt`|Create PKCS#12 bundle|
|`openssl pkcs12 -in bundle.pfx -out bundle.pem -noenc`|Extract PEM from PKCS#12|
|`openssl rsa -in private.key -outform der -out private.der`|Convert RSA key to DER|

**TLS Connection Testing:** Debug live TLS services with s_client.

| Command                                                                                                               | Description                   |
| --------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `openssl s_client -connect example.com:443 -servername example.com`                                                   | Test HTTPS with SNI           |
| `openssl s_client -connect mail.example.com:993 -servername mail.example.com`                                         | Test IMAPS TLS                |
| `openssl s_client -starttls smtp -connect mail.example.com:587 -servername mail.example.com`                          | Test SMTP STARTTLS            |
| `echo \| openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \| openssl x509 -noout -dates` | Show remote certificate dates |
| `openssl s_client -connect example.com:443 -tls1_3`                                                                   | Force TLS 1.3                 |
| `openssl s_client -connect example.com:443 -showcerts`                                                                | Show certificate chain        |

**Random Data and Hashes:** Generate tokens and verify file digests.

|Command|Description|
|---|---|
|`openssl rand -base64 32`|Generate base64 token|
|`openssl rand -hex 32`|Generate hex token|
|`openssl dgst -sha256 file.iso`|SHA-256 file hash|
|`openssl dgst -sha512 file.iso`|SHA-512 file hash|
|`openssl dgst -sha256 -binary file.iso \| openssl base64`|Base64-encoded binary digest|

---
### Tutorials

**Các file cần biết:**

| Thành phần                        | Ví dụ                   | Chức năng                                                                 |
| --------------------------------- | ----------------------- | ------------------------------------------------------------------------- |
| Root CA private key               | `private/ca.key.pem`    | Dùng để ký certificate                                                    |
| Root CA certificate               | `certs/ca.cert.pem`     | Client cài vào trust store để tin cậy Root CA                             |
| Server private key                | `private/web01.key.pem` | Dùng trong cơ chế TLS của server                                          |
| Certificate Signing Request (CSR) | `csr/web01.csr.pem`     | Chứa public key và thông tin nhận dạng để CA xem xét ký và phát hành cert |
| Server certificate                | `certs/web01.cert.pem`  | Chứng minh danh tính server và chứa public key của server                 |
| Serial number                     | `serial`                | Số định danh duy nhất mà CA gán cho từng chứng chỉ do CA đó cấp           |
| CA database                       | `index.txt`             | Theo dõi các certificate đã cấp và trạng thái của chúng                   |
| Certificate Revocation List (CRL) | `crl/ca.crl.pem`        | Danh sách certificate đã bị thu hồi                                       |

**Bước 1: Chuẩn bị cấu trúc thư mục làm việc cho Root CA**

```
/root/ca/
├── certs/               # Lưu Root CA certificate và các certificate đã cấp
│   ├── ca.cert.pem
│   └── web01.cert.pem
├── crl/                 # Lưu danh sách các Certificate bị thu hồi
│   └── ca.crl.pem
├── csr/                 # Lưu CSR được gửi từ các server
│   └── web01.csr.pem
├── ext/                 # Chứa các file extension cho từng chứng chỉ
├── newcerts/            # Nơi OpenSSL lưu bản sao certificate đã cấp, thường được đặt tên theo serial number
├── private/             # Lưu private key của CA, chỉ root đọc được
│   └── ca.key.pem       
├── index.txt            # Database dạng văn bản theo dõi trạng thái (đã cấp hoặc thu hồi) các certificate
├── serial               # Chứa serial number tiếp theo sẽ được sử dụng để cấp certificate (tự động tăng sau mỗi lần cấp chứng chỉ)
├── crlnumber            # Quản lý số thứ tự định danh CRL tiếp theo được sử dụng (tự động tăng mỗi lần tạo CRL)
└── openssl.cnf
```

```shell
sudo -i

mkdir -p /root/ca/{certs,crl,csr,ext,newcerts,private}
chmod 700 /root/ca/private
touch /root/ca/index.txt

echo 1000 > /root/ca/serial
echo 1000 > /root/ca/crlnumber
```

**Bước 2: Tạo file cấu hình `openssl.cnf` cho Root CA (chính sách + extensions)**

- OpenSSL chọn file cấu hình theo thứ tự:
1. Tham số `-config <file>` trên dòng lệnh, nếu có.
2. Biến môi trường `OPENSSL_CONF`, nếu được đặt.
3. File mặc định trong thư mục `OPENSSLDIR`. Xem bằng lệnh `openssl version -d`

```shell
# Mở file
sudo vim /root/ca/openssl.cnf 
```

```ini
[ ca ] # The entry point read by the `openssl ca` command.
default_ca = CA_default   # Tells `openssl ca` command which section holds the CA settings


[ CA_default ] # Settings used when the CA signs certificates and generates CRLs by command `openssl ca`.
# CA directory
dir               = /root/ca

certs             = $dir/certs
new_certs_dir     = $dir/newcerts

# CA database
database          = $dir/index.txt

# CA key and certificate
certificate       = $dir/certs/ca.cert.pem
private_key       = $dir/private/ca.key.pem

# Serial number management
serial            = $dir/serial
crlnumber         = $dir/crlnumber

# CRL
crl_dir           = $dir/crl
crl               = $dir/crl/ca.crl.pem
crl_extensions    = crl_ext  # Section with extensions added to CRLs.

RANDFILE          = $dir/private/.rand

# Certificate policy
default_md        = sha256   # Hash algorithm for signing certs and CRLs.
default_days      = 365      # Validity of issued certs
default_crl_days  = 30       # Thời gian hiệu lực mặc định của CRL

# CA behavior
policy            = policy_strict
unique_subject    = no           # Allows or not multiple valid certs with the same subject (useful for renewals without revoking first).
copy_extensions   = none         # Extensions in the CSR (including SAN) are ignored. Other options: `copy` (CA copy extension from CSR if it not set in CA config file) and `copyall` (copy though it alreadt exist in CA config file).
x509_extensions   = default_ext  # Nếu không chỉ định -extensions khi ký, OpenSSL sẽ lấy section mặc định này 
preserve          = no           # no: CA ưu tiên thứ tự sắp xếp các trường Subject trong section "policy_strict" hơn thứ tự các trường Subject trong CSR. 

# Output formatting
name_opt          = ca_default
cert_opt          = ca_default


[ crl_ext ] # Extensions added to CRLs
authorityKeyIdentifier = keyid:always


[ policy_strict ] # Controls subject DN fields when signing a CSR
# Value = [optional,match,supplied]
countryName             = match     # CSR's value must be identical to the CA’s value
stateOrProvinceName     = optional  # may be present or absent
localityName            = optional
organizationName        = match
organizationalUnitName  = optional
commonName              = supplied  # must be present in the CSR
emailAddress            = optional


[ req ] # Settings used by command `openssl req` (creating keys, CSRs, or the self-signed root).
default_bits        = 3072                      # RSA key size when generating private key               
default_md          = sha256                    # Hash algorithm for signing the CSR / self-signed cert.
distinguished_name  = req_distinguished_name
string_mask         = utf8only                  # Encode DN strings as UTF8String
x509_extensions     = v3_ca
prompt              = no                       # no: Don’t ask interactively; lấy trực tiếp các giá trị DN (countryName, organizationName, ..) và bỏ qua các trường `*_default` trong section [ req_distinguished_name ]


[ req_distinguished_name ]  # The subject of the certificate/CSR, bị ghi đè bởi trường "-subj"
countryName                     = VN
countryName_default             = VN

stateOrProvinceName             = State or Province Name
stateOrProvinceName_default     = Ho Chi Minh

localityName                    = Locality Name
localityName_default            = Ho Chi Minh City

organizationName                = Organization Name
organizationName_default        = Lab Internal PKI

organizationalUnitName          = Organizational Unit Name
organizationalUnitName_default  = Infrastructure

commonName                      = Common Name
commonName_default              = Lab Internal Root CA
emailAddress                    = Email Address


[ v3_ca ] # X.509 v3 extensions for the root CA certificate
subjectKeyIdentifier   = hash                          # chuỗi hash rút gọn của Public Key thuộc về chính chứng chỉ đó (Subject hoặc Root CA nếu tự ký).
authorityKeyIdentifier = keyid:always,issuer           # Chứa thông tin nhận dạng của CA đã ký ra chứng chỉ này (Issuer)
basicConstraints       = critical, CA:true, pathlen:0  # Xác định chứng chỉ này là của CA hay của End-Entity như Server/Client. `pathlen:0` = Giới hạn số lượng Intermediate CA cấp dưới tối đa có thể nối tiếp từ chứng chỉ này.
keyUsage               = critical, keyCertSign, cRLSign
# (Tùy chọn) Giới hạn root chỉ được cấp cho domain nội bộ: 
# nameConstraints = permitted;DNS:.example.local, permitted;DNS:example.local
```

- Tùy chọn: cấu hình sau thường dùng khi có kiểm tra SAN

```ini
[ server_cert ] # Extension for certificate (SAN), used when Root CA sign a server cert with command "-extension [section name]"
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid,issuer:always
basicConstraints       = critical, CA:false
keyUsage               = critical, digitalSignature, keyEncipherment
extendedKeyUsage       = serverAuth  # clientAuth, codeSigning, emailProtection
subjectAltName         = @alt_names  
crlDistributionPoints  = URI:http://pki.example.local/ca.crl

# Cho phép liên kết nhiều định danh mở rộng (như Domain Name, IP Address, Email, URI) vào cùng một chứng chỉ
[alt_names] 
DNS.1 = internal.mycompany.local 
DNS.2 = *.internal.mycompany.local 
IP.1 = 192.168.1.100
```

**Danh sách các giá trị `keyUsage` quan trọng:**

| **Giá trị Flag**       | **Ý nghĩa kỹ thuật**                                                                                                    | **Bối cảnh sử dụng thực tế**                                                                                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `critical`             | Nó sẽ đánh dấu extension này là **Bắt buộc xử lý (Critical Extension)** trong file chứng chỉ.                           | Khi Client đọc chứng chỉ, nếu Client **không hiểu** hoặc **không hỗ trợ** các flag liệt kê trong `keyUsage`, nó **bắt buộc phải từ chối** chứng chỉ đó ngay lập tức thay vì bỏ qua. |
| **`digitalSignature`** | Cho phép dùng Private Key để tạo chữ ký số (ngoại trừ việc ký chứng chỉ/CRL hoặc trao đổi khóa).                        | Dùng cho Client Authentication trong TLS, ký Email (S/MIME), ký Code, hoặc xác thực người dùng VPN/SSH.                                                                             |
| **`keyEncipherment`**  | Cho phép dùng Public Key để **mã hóa/giải mã khóa đối xứng** (Symmetric Session Key) trong quá trình thiết lập kết nối. | **Bắt buộc cho Web Server SSL/TLS 1.2** khi sử dụng RSA Key Exchange truyền thống. Nhưng đối với TLS 1.3 thì Flag này ko còn quan trọng vì chuyển sang dùng ECDHE.                  |
| **`keyCertSign`**      | Cho phép dùng Private Key để **ký xuất bản các chứng chỉ X.509 khác**.                                                  | **Chỉ áp dụng cho CA** (Root CA hoặc Intermediate CA). Tuyệt đối **không** gán cho End-entity (Server/Client cert).                                                                 |
| **`cRLSign`**          | Cho phép dùng Private Key để **ký xuất bản Danh sách chứng chỉ bị thu hồi (CRL)**.                                      | Sử dụng cho server CA hoặc server quản lý CRL độc lập.                                                                                                                              |

**Bước 3: Tạo Root CA Private key**

- Khóa riêng tư của CA phải được bảo vệ nghiêm ngặt bằng mật khẩu (passphrase).

```shell
sudo -i

openssl genpkey \
  -algorithm RSA \
  -aes-256-cbc \
  -pkeyopt rsa_keygen_bits:4096 \
  -out /root/ca/private/ca.key.pem
  
# permission
chmod 400 /root/ca/private/ca.key.pem

# kiểm tra: "Key is valid" --> success
openssl pkey -in /root/ca/private/ca.key.pem -check -noout
```

**Bước 4: Tạo và tự ký Root CA Certificate**

```bash
sudo -i

# Tạo và tự ký Root CA certificate
openssl req -x509 -new \
  -config /root/ca/openssl.cnf \
  -key /root/ca/private/ca.key.pem \
  -days 365 \
  -out /root/ca/certs/ca.cert.pem

# Permission
chmod 444 /root/ca/certs/ca.cert.pem

# Kiểm tra
openssl x509 -in /root/ca/certs/ca.cert.pem -noout -text
```

**Bước 5: Tạo Private key + CSR bên Server cần xin chứng chỉ từ CA**

```bash
sudo mkdir -p /etc/ssl/internal-pki
sudo chmod 700 /etc/ssl/internal-pki
cd /etc/ssl/internal-pki

# tạo private key
sudo openssl genpkey \
  -algorithm RSA \
  -pkeyopt rsa_keygen_bits:2048 \
  -out /etc/ssl/internal-pki/web01.key.pem
  
# Permission
sudo chown root:root /etc/ssl/internal-pki/web01.key.pem
sudo chmod 400 /etc/ssl/internal-pki/web01.key.pem

# Kiểm tra
sudo openssl pkey -in /etc/ssl/internal-pki/web01.key.pem -check -noout
```

```bash
# Tạo CSR
sudo openssl req -new \
  -key /etc/ssl/internal-pki/web01.key.pem \
  -subj "/C=VN/ST=HCM/O=Lab Internal PKI/OU=Web/CN=web01.lab.internal" \
  -out /etc/ssl/internal-pki/web01.csr.pem
  
# Kiểm tra CSR
sudo openssl req -in /etc/ssl/internal-pki/web01.csr.pem -noout -text
```

- **Lưu ý**: `C`, `ST`, `O` phải khớp chính xác với thông tin Root CA đã khai báo

**Bước 6: Cấu hình SAN cho server certificate ở máy chủ Root CA**

Ngày nay khi xác thực certificate cho HTTPS, trình duyệt hiện đại thường kiểm tra thông tin **SAN** (DNS/IP) để chấp nhận chứng chỉ. Không nên chỉ dựa vào Common Name để xác thực hostname.

Vì vậy, certificate của chúng ta cần chứa:

```
X509v3 Subject Alternative Name:
    DNS:web01.lab.internal
    
IP Address:192.168.10.21
```

- Tạo file Extension riêng cho server certificate:

```bash
sudo vim /root/ca/ext/web01.ext
```

```ini
[ server_cert_web01 ]
basicConstraints       = critical, CA:FALSE
subjectKeyIdentifier   = hash
authorityKeyIdentifier = keyid,issuer
keyUsage               = critical, digitalSignature, keyEncipherment
extendedKeyUsage       = serverAuth
subjectAltName         = @web01_alt_names

[ web01_alt_names ]
DNS.1 = web01.lab.internal
DNS.2 = web01
IP.1  = 192.168.10.10
```

**Bước 7: Root CA ký CSR**

- Chép CSR từ Server sang máy chủ Root CA ở `/root/ca/csr/`
- Sau đó ký CSR này bằng private key của Root CA:

```shell
sudo -i

openssl ca \
  -config /root/ca/openssl.cnf \
  -extfile /root/ca/ext/web01.ext \
  -extensions server_cert_web01 \
  -days 365 \
  -notext \
  -md sha256 \
  -in /root/ca/csr/web01.csr.pem \
  -out /root/ca/certs/web01.cert.pem
  
sudo chmod 444 /root/ca/certs/web01.cert.pem
```

- Trả `web01.cert.pem` về cho Server

**Bước 8: Kiểm tra + Phân phối Root CA certificate tới máy client**

- Kiểm tra:

```shell
# Xác minh chuỗi tin cậy
openssl verify -CAfile /root/ca/certs/ca.cert.pem /root/ca/certs/web01.cert.pem
# → certs/web01.cert.pem: OK

# Xem SAN, EKU, thời hạn
openssl x509 -in /root/ca/certs/web01.cert.pem -noout -text

# Đảm bảo public key trong server và trong server cert khớp nhau (2 hash phải giống nhau)
openssl x509 -in /root/ca/certs/web01.cert.pem -noout -pubkey | sha256sum
openssl pkey -in web01.key.pem -pubout | sha256sum
```

- Chỉ phân phối `ca.cert.pem`, **tuyệt đối không phân phối** `ca.key.pem`.
- Trên máy client:

```shell
# Debian/Ubuntu
sudo cp /root/ca/certs/ca.cert.pem /usr/local/share/ca-certificates/01-root-ca.crt
sudo update-ca-certificates

# RHEL/Rocky/CentOS
sudo cp /root/ca/certs/ca.cert.pem /etc/pki/ca-trust/source/anchors/01-root-ca.crt
sudo update-ca-trust
```

---
# Security

Trong Linux, bạn sẽ gặp 3 cấp độ phổ biến:

| Cấp độ                                           | Tools/Core                                              | Nhiệm vụ                                |
| ------------------------------------------------ | ------------------------------------------------------- | --------------------------------------- |
| Tầng 3: High-level Frontend / Daemons            | `ufw` / `firewalld`                                     | Tạo và nạp rules                        |
| Tầng 2: Low-level Packet Filter CLI / Frameworks | `iptables` / `nftables`                                 | Giao tiếp qua socket/syscall tới tầng 1 |
| Tầng 1: Linux Kernel Core Engine                 | `Netfilter` hoặc `eBPF / XDP` (chạy trước cả Netfilter) | xử lý gói tin nằm trong linux kernel    |

---
`ufw`: công cụ quản lý firewall trên Linux, cung cấp CLI đơn giản để cấu hình và quản lý các quy tắc lọc gói tin, thay vì phải viết trực tiếp các quy tắc `iptables`/`nftables` hoặc cấu hình firewall ở mức thấp. **UFW là stateful firewall**

Kiến trúc hoạt động: administrator (chạy lệnh `sudo ufw ...`) --> ufw CLI --> Configuration & rule files (`/etc/ufw/`) --> ufw initialization / backend (Nạp và áp dụng quy tắc firewall) --> Linux kernel — Netfilter (Xử lý các gói tin theo quy tắc đã nạp)

==> UFW **không trực tiếp** lọc từng gói tin bằng chương trình CLI. Nó giúp quản trị viên khai báo chính sách, sau đó cấu hình tương ứng được đưa xuống hệ thống firewall của kernel.

```shell
sudo ufw [OPTIONS] COMMAND [ARGUMENTS]
```

**Cấu trúc chi tiết của một rule:**

Dạng rút gọn:

```shell
sudo ufw [delete] [allow|deny|reject|limit] [service|port[/protocol]]
```

Dạng đầy đủ:

```shell
sudo ufw [rule] [delete] \ # ghi 1 trong 2, không ghi cả 2 thì mặc định là khai báo rule.
	[insert NUM] [prepend] \ # ghi 1 trong 2, không ghi cả 2 thì mặc định là ID tiếp theo của ID gần nhất
    <ACTION> [in|out [on INTERFACE]] \
    [log|log-all] \
    [proto PROTOCOL] \
    [from ADDRESS [port PORT | app APPNAME]] \
    [to ADDRESS [port PORT | app APPNAME]] \
    [comment COMMENT]
```

```shell
# ví dụ
sudo ufw allow in on ens34 \
    proto tcp \
    from 172.16.10.0/24 \
    to 192.168.20.11 port 22 \
    comment 'SSH from management network'
```

- `[rule]`: từ khóa tùy chọn để chỉ rõ là đang khai báo rule.
- `[delete]`: từ khóa được dùng khi muốn xóa rule, không thì không ghi.
- `insert NUM`: Chèn quy tắc vào vị trí thứ hạng cụ thể (UFW đánh giá quy tắc từ trên xuống dưới, gặp khớp đầu tiên sẽ thực thi).
- `[prepend]`: Đưa rule lên đầu danh sách
- `<ACTION>`: allow,deny,reject,limit
- `log` / `log-all`: Bật logging cho lưu lượng khớp rule; `log-all` ghi nhận rộng hơn.
- `app APPNAME`: Sử dụng application profile đã được định nghĩa.

1. **Quản lý trạng thái firewall**

```shell
# Bật / Tắt firewall
sudo ufw enable/disable

# nạp lại cấu hình.
sudo ufw reload
# đưa cấu hình UFW về mặc định; các quy tắc tùy chỉnh sẽ bị xóa.
sudo ufw reset

# Xem trạng thái (active/inactive) và danh sách rule đang áp dụng
sudo ufw status
# Xem chi tiết hơn (default policy, status, ...)
sudo ufw status verbose

# Liệt application profile
sudo ufw app list

# Hiển thị danh sách quy tắc kèm số thứ tự (ID)
sudo ufw status numbered
# Gán ID của rule là 1 (đầu danh sách)
sudo ufw insert 1 allow 443/tcp
# Đưa rule lên đầu danh sách (ID = 1)
sudo ufw prepend allow 443/tcp
```

2. **Quản lý quy tắc firewall**

```shell
# cho phép lưu lượng phù hợp
sudo ufw allow 80
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx HTTP'
sudo ufw allow 3000/tcp
sudo ufw allow 5000/udp

# âm thầm loại bỏ/chặn lưu lượng, bên gửi không nhận được phản hồi (timeout).
sudo ufw deny 21

# từ chối và gửi gói phản hồi từ chối (ICMP Port Unreachable/TCP RST), bên gửi biết ngay là bị chặn.
sudo ufw reject 25/tcp

# áp dụng giới hạn tốc độ kết nối, thường dùng để giảm nguy cơ brute-force SSH.
sudo ufw limit 22/tcp

# Xóa rule
sudo ufw delete allow 80

# Xóa rule theo ID
sudo ufw status numbered
sudo ufw delete 2
```

3. **Cấu hình chính sách mặc định**: Khi một gói tin (lưu lượng) đi qua UFW và không khớp với bất kỳ rule cụ thể nào trong danh sách, nó sẽ bị xử lý theo chính sách mặc định (Default Policy) của hệ thống.

```shell
# cấu trúc lệnh
sudo ufw default [allow|deny|reject] [incoming|outgoing|routed]

# `incoming`: lưu lượng hướng đến chính máy Linux.
sudo ufw default deny incoming
# `outgoing`: lưu lượng xuất phát từ máy Linux.
sudo ufw default allow outgoing
# `routed`: lưu lượng được chuyển tiếp (forwarding) qua máy Linux, chẳng hạn khi máy đóng vai trò router.
sudo ufw default deny routed
```

4. **Cấu hình route:**

```shell
# Add route rule
sudo ufw route allow in on eth1 out on eth2 \
    proto tcp \
    from 192.168.10.0/24 \
    to 192.168.20.11 port 80 \
    comment 'Allow management subnet to web01 HTTP'

# insert route RULE at NUM    
sudo ufw route insert NUM RULE  

# delete route RULE
sudo ufw route delete RULE|NUM          
```

---
`getenforce`: Kiểm tra trạng thái hiện tại của module bảo mật **SELinux** (Security-Enhanced Linux) trên các hệ điều hành họ RHEL/CentOS/Rocky/Fedora.

```shell
getenforce
```

Lệnh trả về một trong 3 trạng thái:
- `Enforcing`: SELinux đang bật và chặn các hành vi vi phạm chính sách bảo mật.
- `Permissive`: SELinux không chặn, chỉ ghi log cảnh báo khi có vi phạm (thường dùng để debug quyền).
- `Disabled`: SELinux đã bị tắt hoàn toàn.

---
# Package Management

**Ubuntu / Debian**

`apt` - Quản lý package, hỗ trợ cài đặt, cập nhập, gỡ bỏ package từ kho phần mềm chính thức hoặc từ các nguồn uy tín. 

**Nơi quản lý APT repository:** `/etc/apt/sources.list.d/`

| Lệnh                                          | Chức năng                                                     |
| --------------------------------------------- | ------------------------------------------------------------- |
| `sudo add-apt-repository <repo>`              | Thêm repository hoặc PPA.                                     |
| `sudo add-apt-repository --remove <repo>`     | Xóa repository hoặc PPA đã thêm bằng công cụ này.             |
| `sudo apt install software-properties-common` | Cài công cụ thường cung cấp `add-apt-repository` trên Ubuntu. |

**Nơi lưu trữ file `.deb` khi cài package từ repository**: `/var/cache/apt/archives/`. Có thể bị xóa bởi lệnh `apt clean/autoclean`

```shell
sudo apt [OPTIONS] [COMMAND] [PACKAGE_NAME]
```

```ad-note
Lý do chính người ta dùng `apt-get` thay vì `apt` trong shell script là **tính ổn định giao diện (interface stability) và khả năng tương thích ngược**. `apt-get` ra đời trước và an toàn hơn trong script, còn `apt` hướng tới end user.

```

| **Lệnh**                           | **Mô tả**                                                                                                              |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `update`                           | Cập nhật danh sách gói mới từ repo.                                                                                    |
| `upgrade`                          | Nâng cấp tất cả các gói hiện có lên phiên bản mới nhất.                                                                |
| `full-upgrade`                     | install package mới, remove package cũ, upgrade package                                                                |
| `install [package]`                | Cài đặt gói phần mềm (bằng tên).                                                                                       |
| `install ./file.deb`               | Cài các package từ file .deb                                                                                           |
| `install [package-name]=[version]` | Cài package với version cụ thể                                                                                         |
| `install --simulate [package]`     | Không thực sự cài gói, chỉ mô phỏng package nào được cài/được upgrade/bị remove/ và dependency nào được thêm           |
| `download [package]`               | Chỉ tải xuống file `.deb` mà không cài đặt                                                                             |
| `remove [package]`                 | Gỡ bỏ gói phần mềm nhưng giữ lại file cấu hình.                                                                        |
| `purge [package]`                  | Gỡ bỏ gói và toàn bộ file cấu hình.                                                                                    |
| `autoremove`                       | Gỡ bỏ các gói không còn cần thiết, dư thừa                                                                             |
| `clean`                            | Xóa sạch cache của các gói tải về.                                                                                     |
| `autoclean`                        | Chỉ xóa cache gói đã lỗi thời, giữ bản mới nhất                                                                        |
| `list --installed`                 | Liệt kê tất cả các gói đã cài đặt.                                                                                     |
| `list --upgradable`                | Liệt kê package có bản cập nhật                                                                                        |
| `list --all-versions <package>`    | Liệt kê các version có sẵn của package (đã hoặc chưa cài)                                                              |
| `search [package]`                 | Tìm kiếm gói trong kho phần mềm theo tên.                                                                              |
| `show [package]`                   | Hiển thị thông tin chi tiết về một gói (đã hoặc chưa cài).                                                             |
| `policy [package]`                 | hiển thị thông tin package: version đã cài, version mà repo hiện có, version sẽ cài nếu update/install                 |
| `apt-mark hold [package]`          | Giữ phiên bản hiện tại của một package và ngăn không cho nó được nâng cấp bởi lệnh `apt upgrade`. bỏ hold --> `unhold` |
| `depends [package]`                | Xem package này phụ thuộc package nào khác                                                                             |
| `rdepends`                         | Xem package nào phụ thuộc vào package này                                                                              |

| Option                    | Ý nghĩa                                    |
| ------------------------- | ------------------------------------------ |
| `-y`                      | Auto Yes                                   |
| `--reinstall`             | Cài lại gói                                |
| `--fix-broken`            | Sửa lỗi dependency bị hỏng                 |
| `--no-install-recommends` | Không cài gói phụ (dependency)             |
| `--download-only`         | Chỉ tải xuống file `.deb` mà không cài đặt |
| `--purge`                 | Gỡ hoàn toàn                               |
| `--allow-downgrades`      | Cho phép hạ phiên bản                      |
| `--dry-run`               | Chạy thử                                   |

**Quy trình sau khi chạy lệnh `apt install [package]`**:
1. User chạy lệnh: `sudo apt install [package]`
2. APT đọc cấu hình và package index ở: `/etc/apt/sources.list.d/` (repository) và `/var/lib/apt/lists/` (package metadata & index files) để biết package cần tải nằm ở đâu (apt repo nào) và những phiên bản nào có thể cài đặt.
3. Xác định version và dependency cần tải của package chính.
4. Tải các file `.deb` từ apt repository (thường được lưu trong `/var/cache/apt/archives/`), bên trong file `.deb` có thể hình dung thành ba phần chính:
	1. `control.tar.*`: Metadata, dependency và các script quản lý vòng đời package.
	2. `data.tar.*`: Các file sẽ được cài vào filesystem: executable, thư viện, cấu hình mẫu, tài liệu...
	3. Thông tin xác minh từ repository: Repository có metadata được ký số; APT kiểm tra tính xác thực của metadata và tính toàn vẹn package theo checksum đã công bố.
5. APT phối hợp với `dpkg`: Giải nén file, chạy script, cấu hình và ghi nhận trạng thái
6. Chạy các bước cấu hình: Tạo cấu hình, user, thư mục, service...
7. Hoàn tất cài đặt

```ad-note
Khi dùng lệnh `sudo apt install`: Nếu dùng lệnh này để cài tool từ file `.deb` thì nên ghi absoulte path hoặc relative path (`./`) tới file đó, nếu chỉ ghi tên file thì APT sẽ hiểu lầm đó là tên package cần tìm trong repository. 

```


**Tải file `.deb` về và dùng lệnh `apt install ./file.deb`**

```shell
# tải file .deb-bundle.tar về
wget [URL]

# Giải nén
tar -xf mysql-server_*.deb-bundle.tar
# output:
# mysql-common_*.deb
# mysql-community-client-plugins_*.deb
# mysql-community-client-core_*.deb
# mysql-community-client_*.deb
# mysql-client_*.deb
# mysql-community-server-core_*.deb
# mysql-community-server_*.deb
# mysql-server_*.deb

sudo apt install ./mysql-*.deb      # cài cả loạt cùng lúc
```

| Đặc điểm            |`apt install ./*.deb`|Thêm repo|
|---|---|---|
| Cập nhật            |Thủ công, tải lại bundle mỗi lần|`apt upgrade` lo hết|
| Vá lỗi bảo mật      |Bạn phải tự theo dõi|Tự động|
| Xác thực chữ ký     |Không kiểm tra (apt cảnh báo)|Kiểm tra qua GPG key|
| Dependency hệ thống |Vẫn tự kéo từ repo Ubuntu|Giống|
| Kết quả cài đặt     |**Giống hệt**|**Giống hệt**|

**Install tool bằng cách tải và cài file `.deb` trực tiếp**:

- `dpkg` (Debian Package) là công cụ quản lý gói (packet management) cấp thấp trên Debian/Ubuntu — nó cài, gỡ, và truy vấn các file `.deb`.

- Khác biệt chính so với `apt`: dpkg chỉ làm việc với file `.deb` có sẵn trên máy (dùng `wget` hoặc `curl` tải file `.deb` về trước), **không tự tải và không tự giải quyết dependency**. Nếu gói thiếu thư viện phụ thuộc, dpkg sẽ báo lỗi và để đó. `apt` nằm ở tầng trên, lo việc tải gói từ repo và xử lý dependency, rồi gọi dpkg để cài thật.

```shell
dpkg -i package.deb      # cài
dpkg -r tên-gói          # gỡ (giữ config)
dpkg -P tên-gói          # gỡ sạch cả file config
dpkg -l                  # liệt kê gói đã cài
dpkg -l tên-gói          # `ii` package đã được cài, `un` không có kết quả phù hợp
dpkg -L tên-gói          # xem gói đó cài những file nào
dpkg -S /đường/dẫn/file  # file này thuộc gói nào
```

- ***Mẹo thực tế***: sau khi `dpkg -i` bị lỗi thiếu dependency, chạy `sudo apt install -f` để apt tự vá cho xong (tốt nhất luôn dùng lệnh này sau mỗi lần `dpkg -i`.
- ***Mẹo nhỏ***: thay vì `dpkg -i abc.deb` rồi dính lỗi dependency, dùng thẳng `sudo apt install ./abc.deb`. Apt vẫn cài file local nhưng tự kéo thêm thư viện thiếu.
 
**Package manager mặc định theo họ Linux distro:**

| Họ distro                                                                             | Công cụ cấp cao                             | Công cụ cấp thấp        |
| ------------------------------------------------------------------------------------- | ------------------------------------------- | ----------------------- |
| Debian (Debian, Ubuntu, Mint, Pop!_OS, Kali, Raspberry Pi OS)                         | `apt` (APT 3.x từ Debian 13 / Ubuntu 25.04) | `dpkg`                  |
| Red Hat (Fedora 41+)                                                                  | `dnf5`                                      | `rpm`                   |
| Red Hat (RHEL 9/10, Rocky, AlmaLinux, CentOS Stream, Oracle Linux, Amazon Linux 2023) | `dnf` (dnf4)                                | `rpm`                   |
| SUSE (openSUSE Leap/Tumbleweed, SLES)                                                 | `zypper`                                    | `rpm`                   |
| Arch (Arch, Manjaro, EndeavourOS, CachyOS, SteamOS)                                   | `pacman`                                    | —                       |
| Alpine (Alpine, OpenWrt 24.10+, Chimera)                                              | `apk`                                       | —                       |
| Gentoo (Gentoo, Funtoo)                                                               | `emerge` (Portage)                          | `ebuild`                |
| Void                                                                                  | `xbps-install`                              | `xbps`                  |
| Nix / Guix (NixOS, Guix System)                                                       | `nix` / `guix`                              | —                       |
| Slackware                                                                             | `slackpkg`                                  | `installpkg` (pkgtools) |
| Solus                                                                                 | `eopkg`                                     | —                       |
| Clear Linux                                                                           | `swupd`                                     | —                       |

**Tải package bằng cách thêm 1 Third-party Repository**:

- Bước 1: Cài đặt các tiện ích hỗ trợ cơ bản

```shell
sudo apt update
sudo apt install -y ca-certificates curl gnupg2
```

- Bước 2: Tải và giải mã GPG Key vào thư mục riêng (thường là `/etc/apt/keyrings/` hoặc `/usr/share/keyrings/`)

```shell
# Tạo thư mục lưu trữ khóa với quyền truy cập an toàn (nếu chưa có)
sudo install -m 0755 -d /etc/apt/keyrings

# Tải key và chuyển đổi (dearmor) từ dạng ASCII-armored sang binary GPG
curl -fsSL [URL to donwload key] | sudo gpg --dearmor | sudo tee [path path to file key.asc or key.gpg]
# hoặc
sudo curl -fsSL [URL to donwload key] -o [path to file key]
# hoặc
sudo wget -qO [path to file key] [URL to donwload key]

# Đảm bảo quyền đọc đúng chuẩn
sudo chmod a+r /etc/apt/keyrings/example-archive-keyring.gpg
```

- Bước 3: Add repository và chỉ định file key để verify

```shell
# Cách 1: truyền thống
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/example-archive-keyring.gpg] https://download.example.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/example.list

# Cách 2: Định dạng Deb822 (từ Ubuntu 24.04+)
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.example.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/example-archive-keyring.gpg
EOF
```

- Bước 4: update and install package with new repository

```shell
sudo apt update
sudo apt install [package]
```

```ad-note
Ngoài việc Add APT repo thủ công như trên, 1 số bên có thể cung cấp file `.deb`, sau khi cài file này và chạy lệnh `sudo dpkg - i ./file.deb`, nó sẽ tự động Add APT repo. Cách này với cách trên đều cho ra cùng một kết quả, chỉ khác ai là người ghi vào file `/etc/apt/sources.list.d/*`

```

**Install tool bằng cách biên dịch từ source code:** Một số dự án dùng CMake, Meson hoặc quy trình build riêng thay cho `configure` và `make`.
- **Đặc điểm**: Chủ động phiên bản và tùy chọn biên dịch, nhưng bạn phải quản lý dependency, cập nhật và gỡ cài đặt cẩn thận. 

```shell
sudo apt install build-essential
tar -xf software.tar.gz
cd software
./configure
make
sudo make install
```

**Install tool bằng cách tải binary đã biên dịch sẵn:** Nhà phát triển cung cấp executable hoặc archive chứa binary để tải về.
- **Đặc điểm:** Không nhất thiết phải build từ source hay dùng package manager. Tuy nhiên, cần kiểm tra kiến trúc CPU, thư viện phụ thuộc, checksum/chữ ký và cách cập nhật. Phù hợp với nhiều CLI tool và công cụ DevOps.

```shell
tar -xf tool-linux-amd64.tar.gz
sudo install -m 0755 tool /usr/local/bin/tool
```

**Cài tool bằng trình quản lý package riêng**: Phụ thuộc vào hệ sinh thái của từng ngôn ngữ hoặc dự án. Ví dụ, `pipx` phù hợp với ứng dụng Python dạng CLI, còn `go install` dành cho phần mềm Go. Cần kiểm tra nguồn cài đặt và đường dẫn executable.

```shell
pipx install ansible
go install example.com/author/tool@latest
cargo install tool-name
```

---
# Quản lý service 

`systemctl` – là một lệnh trong **systemd**, quản lý service, tiến trình khởi động, trạng thái hệ thống và nhiều tính năng khác.

```shell
systemctl status [service name]
systemctl start [service name]
systemctl stop [service name]
systemctl restart [service name]
systemctl enable [service name]
systemctl disable [service name]

# Nạp lại cấu hình dịch vụ (không khởi động lại)
systemctl reload [service name]  
# Kiểm tra xem dịch vụ có được tự khởi động khi reboot không (auto start)
systemctl is-enabled [service name] 
# Kiểm tra service có đang chạy
systemctl is-active [service name]

# Ngăn khởi động thủ công (start, enable) hoặc được 1 service khác khỏi động
systemctl mask [service name]
systemctl unmask [service name]

# Liệt kê tất cả dịch vụ
systemctl list-unit-files --type=service
# Chỉ xem các service đang chạy (running)
systemctl list-units --type=service --state=running
# Xem các dịch vụ startup
systemctl list-unit-files --type=service | grep enabled

# Khởi động lại systemd
systemctl daemon-reexec
# Reload file service
systemctl daemon-reload
```

| Option            | Mục đích                                                                 |
| ----------------- | ------------------------------------------------------------------------ |
| `--now`           | enable -> enable + start, disable -> disable + stop, mask -> mask + stop |
| `--all`           | Hiện tất cả service (cả inactive)                                        |
| `--type=service`  | Lọc riêng service                                                        |
| `--state=running` | Chỉ lọc đang chạy                                                        |
| `--failed`        | Xem service lỗi                                                          |
| `--no-pager`      | Không phân trang                                                         |
| `--user`          | Service của user                                                         |

**Ý nghĩa các kết quả thường gặp:**

| Lệnh                         | Kết quả                                 | Ý nghĩa                                            |
| ---------------------------- | --------------------------------------- | -------------------------------------------------- |
| `systemctl status nginx`     | `active (running)`                      | Service đang chạy                                  |
| `systemctl status nginx`     | `inactive (dead)`                       | Service tồn tại nhưng không chạy                   |
| `systemctl status nginx`     | `Unit nginx.service could not be found` | Systemd không tìm thấy unit theo tên đó            |
| `systemctl is-active nginx`  | `inactive`                              | Service không hoạt động                            |
| `systemctl is-active nginx`  | `unknown`                               | Không nhận diện được unit hoặc không tìm thấy unit |
| `systemctl is-enabled nginx` | `enabled`                               | Được cấu hình tự khởi động                         |
| `systemctl is-enabled nginx` | `disabled`                              | Không được cấu hình tự khởi động                   |
| `systemctl is-enabled nginx` | `masked`                                | Unit bị chặn khởi động                             |
| `systemctl is-enabled nginx` | `not-found`                             | Không tìm thấy unit                                |

```ad-caution
`systemctl status`, `is-enabled` hoặc `is-active` không tìm thấy service không đồng nghĩa chắc chắn service đó chưa được cài đặt. Cách kiêm tra service đã cài chưa:
1. Kiểm tra gói phần mềm: `dpkg -l tên-gói`
2. Kiểm tra systemd unit:
`systemctl list-unit-files NetworkManager.service`
`systemctl status NetworkManager.service`

3. Kiểm tra file unit
`systemctl show NetworkManager.service -p LoadState -p UnitFileState`
```

`journalctl` - Xem log của service

```shell
journalctl [option] [nginx.service/_PID=1234]
```

| Lệnh                                       | Chức năng                                  | Ví dụ                                               |
| ------------------------------------------ | ------------------------------------------ | --------------------------------------------------- |
| `journalctl -u`                            | Xem log của 1 service                      | `journalctl -u nginx`                               |
| `journalctl -f`                            | Xem log real-time                          | `journalctl -u nginx -f`                            |
| `journalctl --since` / `journalctl--until` | Xem log từ thời điểm tới thời điểm         | `journalctl -u nginx --since today --until "10:00"` |
| `journalctl -xe`                           | Xem lỗi                                    | `journalctl -xe`                                    |
| `journalctl -b`                            | Log từ lần boot hiện tại                   | `journalctl -b`                                     |
| `journalctl -p`                            | Chỉ xem info/warning/error trở lên         | `journalctl -p warning`                             |
| `journalctl -k`                            | Xem log kernel                             | `journalctl -k`                                     |
| `journalctl -n`                            | Xem bao nhiêu dòng cuối                    | `journalctl -u myapp -n 100`                        |
| `journalctl -o`                            | Xem kết quả ở định dạng khác (ví dụ: JSON) | `journalctl -u myapp -o json-pretty`                |

**Tạo service riêng (Custom service)**

Các dịch vụ trong `systemd` được định nghĩa trong **tệp `<name>.service`** tại:

| Thư mục                    | Dùng cho                                     | Ưu tiên   |
| -------------------------- | -------------------------------------------- | --------- |
| `/etc/systemd/system/`     | Service bạn tự tạo, hoặc override của admin  | Cao nhất  |
| `/run/systemd/system/`     | Unit tạm thời, mất khi reboot                | Giữa      |
| `/usr/lib/systemd/system/` | Unit do package cài đặt (đừng sửa trực tiếp) | Thấp nhất |
| `/lib/systemd/system/`     | Các dịch vụ mặc định của hệ thống            |           |

**Cấu trúc 1 file service**:

Một unit file có 3 section:

- `[Unit]` — metadata, thứ tự khởi động, quan hệ phụ thuộc
- `[Service]` — cách chạy tiến trình (chỉ có ở `.service`)
- `[Install]` — hành vi khi `enable`/`disable`

**Template:**

```ini
[Unit]
# Mô tả ngắn, hiện trong `systemctl status`
Description=My Application Service
# Link tới tài liệu, giúp người sau đọc hiểu
Documentation=https://example.com/docs

# Khởi động SAU các unit này (chỉ là thứ tự, không bắt buộc phải có)
After=network-online.target postgresql.service
# Bắt buộc phải có. Nếu unit này fail/stop thì service của bạn cũng stop
Requires=postgresql.service
# Giống Requires nhưng "mềm": nếu nó fail, service bạn vẫn chạy
Wants=network-online.target

[Service]
# Mô hình tiến trình, xem mục 4
Type=simple

# Chạy dưới user/group riêng, KHÔNG dùng root
User=appuser
Group=appgroup

# Thư mục làm việc
WorkingDirectory=/opt/myapp

# Biến môi trường: khai trực tiếp hoặc nạp từ file
Environment=NODE_ENV=production
Environment="APP_FLAG=value có dấu cách"
EnvironmentFile=/etc/myapp/myapp.env
# Dấu - ở đầu: thiếu file cũng không sao
EnvironmentFile=-/etc/myapp/optional.env

# Lệnh chạy. BẮT BUỘC dùng đường dẫn tuyệt đối
ExecStart=/usr/bin/node /opt/myapp/server.js
# Chạy trước khi start, dấu - nghĩa là lỗi vẫn tiếp tục
ExecStartPre=-/usr/bin/mkdir -p /var/run/myapp
# Khi `systemctl reload`
ExecReload=/bin/kill -HUP $MAINPID
# Khi stop (thường không cần, systemd tự gửi SIGTERM)
ExecStop=/opt/myapp/bin/graceful-stop

# Chính sách tự khởi động lại
Restart=on-failure
RestartSec=5s
# Chống restart loop: quá 5 lần trong 60s thì bỏ, chuyển trạng thái failed
StartLimitBurst=5
StartLimitIntervalSec=60

# Thời gian chờ khi start/stop trước khi systemd gửi SIGKILL
TimeoutStartSec=30
TimeoutStopSec=30
KillSignal=SIGTERM

# Log: đi vào journald. Có thể đặt file:/path, null, append:/path
StandardOutput=journal
StandardError=journal
# Tiền tố trong log, mặc định là tên unit
SyslogIdentifier=myapp

[Install]
# Target mà service gắn vào khi enable. Đây là giá trị thông dụng nhất
WantedBy=multi-user.target
```

**Chọn `Type=` cho đúng:** Đây là chỗ sai nhiều nhất. `Type` nói cho systemd biết khi nào coi là "đã start xong".

| Type      | Dùng khi                                           | Ghi chú                                                                    |
| --------- | -------------------------------------------------- | -------------------------------------------------------------------------- |
| `simple`  | Mặc định. Tiến trình chạy ở foreground, không fork | Systemd coi là started ngay khi exec thành công, chưa chắc app đã sẵn sàng |
| `exec`    | Giống `simple` nhưng chờ exec hoàn tất             | An toàn hơn `simple`, nên dùng thay thế                                    |
| `forking` | Daemon kiểu cũ, tự fork rồi parent thoát           | Cần khai `PIDFile=/run/myapp.pid`                                          |
| `oneshot` | Script chạy xong rồi thoát                         | Thường kèm `RemainAfterExit=yes`                                           |
| `notify`  | App tự gọi `sd_notify()` báo đã ready              | Chính xác nhất, cần app hỗ trợ                                             |
| `idle`    | Hoãn tới khi các job khác xong                     | Chỉ để log không bị lẫn                                                    |

```ad-caution
Nếu app của bạn chạy foreground (phổ biến với Node, Python, Go, Java) thì dùng `simple` hoặc `exec`. **Đừng** cho app tự daemonize rồi dùng `simple`, systemd sẽ mất dấu tiến trình.

```

Sau đó chạy lệnh:

```shell
sudo systemctl daemon-reload    # Tải lại cấu hình systemd. Sau mỗi lần sửa file unit, BẮT BUỘC chạy lệnh này
sudo systemctl enable myapp     # Bật dịch vụ khi reboot VM
sudo systemctl start myapp      # Chạy dịch vụ
```

**Override thay vì sửa file gốc:**

Khi muốn chỉnh service của package, đừng sửa file trong `/usr/lib/systemd/system/`, vì update package sẽ ghi đè. Dùng drop-in:

```bash
sudo systemctl edit nginx
```

Lệnh này tạo `/etc/systemd/system/nginx.service.d/override.conf`. Chỉ ghi phần cần đổi:

```ini
[Service]
# Reset trước khi set lại, vì các directive dạng list sẽ bị cộng dồn
ExecStart=
ExecStart=/usr/sbin/nginx -c /etc/nginx/custom.conf
```

Dùng `systemctl edit --full nginx` nếu muốn copy toàn bộ file gốc ra `/etc` để sửa.

**Tăng cường bảo mật (sandboxing)**: Thêm vào `[Service]`. Những option này rẻ mà hiệu quả:

```ini
# Chặn leo thang quyền qua setuid
NoNewPrivileges=yes
# /tmp riêng cho service này
PrivateTmp=yes
# Toàn bộ filesystem read-only, trừ các path mở riêng bên dưới
ProtectSystem=strict
# Chặn truy cập /home, /root, /run/user
ProtectHome=yes
# Chặn sửa kernel param, module, cgroup
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
# Chỉ cho phép các họ socket cần thiết
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
# Không cho tạo file thực thi mới
MemoryDenyWriteExecute=yes

# Thư mục ghi được, systemd tự tạo và set quyền cho User= ở trên
# Tương ứng /var/lib/myapp, /var/log/myapp, /run/myapp, /var/cache/myapp
StateDirectory=myapp
LogsDirectory=myapp
RuntimeDirectory=myapp
CacheDirectory=myapp

# Giới hạn tài nguyên
MemoryMax=512M
CPUQuota=50%
LimitNOFILE=65535
```

**Template unit:**

Đặt tên file có `@` trước phần mở rộng để chạy nhiều instance từ một file:

ví dụ: `/etc/systemd/system/myworker@.service`

```ini
[Unit]
Description=Worker instance %i

[Service]
Type=simple
User=appuser
# %i là phần sau dấu @, %I là bản chưa unescape
ExecStart=/opt/myapp/worker --queue=%i
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Các specifier hay dùng: `%i` (instance name), `%n` (tên unit đầy đủ), `%H` (hostname), `%u` (user), `%h` (home dir).

ví dụ khi dùng template file duy nhất để chạy nhiều service khác nhau:

```shell
sudo systemctl enable --now myworker@email.service
sudo systemctl enable --now myworker@reports.service
```

---
# Bash Scripting

## Cấu trúc cơ bản

Bash scripts are files containing commands that you run in the terminal. They automate tasks and make your work more efficient.

> [!warning]
> Make sure your script has execute permissions.

**Basic rules**:
- Commands are run (or executed) in sequence from top to bottom
- Dùng `;` để chạy nhiều lệnh trên cùng 1 dòng, không bắt buộc dùng `;` để kết thúc 1 lệnh.
- Khi 1 dòng bị lỗi, bash vẫn sẽ tiếp tục chạy script mà không dừng lại trừ khi có xử lý lỗi.

**Khai báo The Strict Mode**

```shell
#!/usr/bin/env bash 

# hoặc là dùng shebang `#!/bin/bash`

set -euo pipefail
IFS=$'\n\t'
```

- Dòng shebang chỉ định interpreter chạy Bash script
	- `#!/bin/bash`: tìm Bash ở đường dẫn cố định **/bin/bash**, 1 số hệ thống có thể không đặt Bash trong **/bin/bash** --> có thể không chạy được. Dùng trong Script hệ thống (Linux server).
	- `#!/usr/bin/env bash`: tìm Bash trong biến môi trường **PATH**, có rủi ro nếu biến môi trường **PATH** bị thay đổi. Dùng trong Script portable / open source.
- `IFS`: giúp tránh lỗi khi xử lý chuỗi hoặc filename có khoảng trắng.

**Cấu trúc Script chuẩn (Boilerplate)**

Một script chuyên nghiệp nên được tổ chức theo các khối chức năng thay vì viết tràn lan từ trên xuống dưới.

```shell
#!/usr/bin/env bash

set -euo pipefail  
IFS=$'\n\t'

# Mô tả: Script dùng để backup dữ liệu hàng ngày
# Tác giả: Gemini
# Phiên bản: 1.0.0

# --- Cấu hình / Biến số ---
readonly BACKUP_DIR="/var/backups/myapp"
readonly LOG_FILE="/var/log/myapp_backup.log"

log() {
    echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')] $*" | tee -a "$LOG_FILE"
}

cleanup() {
    # Dọn dẹp tài nguyên trước khi thoát
    log "Đang dọn dẹp..."
}

trap cleanup EXIT

# --- Hàm xử lý ---
usage() {

}

main() {
    log "Bắt đầu thực thi script..."
    # Code chính đặt ở đây
}

# --- Thực thi ---
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    main "$@"
fi
```

- `${0}`: tên file script đang chạy.
- `${BASH_SOURCE[0]}`: tên file script hiện tại hoặc tên file script khác dùng `source` file script hiện tại.
- `[[ "${BASH_SOURCE[0]}" == "${0}" ]]`: kiểm tra xem file hiện tại có phải script chính (là file dùng lệnh `source`) đang được chạy hay không.

---
## Chạy file `.sh`

```bash
bash <tên file>.sh # không cần quyền `x` (execute), chỉ cần quyền `r`
# hoặc
<tên file>.sh # cần quyền `x`
```

- Khi dùng `bash script.sh`: bash process chạy --> bash đọc file script.sh --> bash thực thi nội dung trong file script.sh. Vậy nên nó chỉ cần quyền read (r).
- Khi dùng `./script.sh`: kernel kiểm tra quyền execute (x) --> đọc shebang để tìm bash làm interpreter --> chạy lệnh trong file script.sh.

---
## Comment

- Bash ignore comment `#`

```bash
# This script prints a greeting message 
echo "Hello, World!"
```

---
## Variable

**Khai báo biến**

- Không có "space" xung quanh dấu "=".
- Bash variable không có kiểu dữ liệu --> không cần khai báo type, chỉ cần gán giá trị bất kỳ vào biến

```shell
variable_name=value
```

**Truy cập biến**

- Dùng `$`

```shell
echo $variable_name
echo ${name}
```

```ad-caution
title: Lưu ý về "Word Splitting"
Nếu kiểu dữ liệu của biến là string, khi sử dụng biến không nên dùng `$var` mà phải thêm dấu "" --> `"$var"` để tránh bị lỗi nếu giá trị của chuỗi có khoảng trắng.
```

> [!note]
> `${}` giúp tránh lỗi khi nối chuỗi. Ví dụ chi tiết:
> ```shell
> name="vuongnq"
> echo "${name}123"
> # echo "$name123" # Lỗi: Bash sẽ hiểu là name123 là 1 biến chứ không phải nối 2 chuỗi "vuongnq" và "123"
> ```

**Biến môi trường**

- Tên biến nên viết hoa.
- Không có khoảng trắng xung quanh dấu "=".

```shell
# Khai báo
GREETING="Xin chào"
USER_NAME="Gemini"

# Sử dụng (Dùng dấu $ để gọi)
echo "$GREETING, $USER_NAME!"
```

- Biến môi trường có thể export để các process con có thể sử dụng (chỉ tồn tại trong session hiện tại, muốn vĩnh viễn --> thêm lệnh export trong file `~/.bashrc` hoặc `~/.bash_profile`).

```shell title:script1.sh
export NAME="Vuong"
bash script2.sh # Output: Vuong
```

```shell title:script2.sh
echo $NAME 
```

- Đọc biến từ file `.env`

```shell title:.env
API_KEY="12345"
```

```shell title:script.sh
source .env 
echo "Key của bạn là: $API_KEY"
```

- Các biến hệ thống có sẵn

| **Biến**    | **Ý nghĩa**                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------- |
| `$HOME`     | Đường dẫn đến thư mục cá nhân của người dùng.                                               |
| `$PATH`     | Danh sách các thư mục chứa lệnh thực thi.                                                   |
| `$USER`     | Tên người dùng hiện tại.                                                                    |
| `$PWD`      | Thư mục làm việc hiện tại.                                                                  |
| `$OLDPWD`   | Thư mục trước đó                                                                            |
| `$SHELL`    | Đường dẫn tuyệt đối đến trình thông dịch lệnh (shell) hiện tại đang được người dùng sử dụng |
| `$HOSTNAME` | Tên máy                                                                                     |
| `$RANDOM`   | Sinh số ngẫu nhiên                                                                          |

- Một số biến built-in

| Biến | Ý nghĩa                                               |
| ---- | ----------------------------------------------------- |
| `$0` | tên script                                            |
| `$1` | tham số thứ 1 từ function hoặc từ lệnh chạy script    |
| `$2` | tham số thứ 2 từ function hoặc từ lệnh chạy script    |
| `$#` | số lượng tham số                                      |
| `$@` | Tất cả tham số dưới dạng 1 list                       |
| `$*` | Tất cả arguments nhưng gộp thành một chuỗi (ít dùng). |
| `$$` | PID của shell hiện tại                                |
| `$?` | exit status command trước đó                          |
| `$!` | PID của background process chạy gần nhất              |

- Liệt kê các biến môi trường

```
env       # Cách 1
printenv  # Cách 2
set       # Cách 3
```

- Truyền biến môi trường vào script

```shell title:script1.sh
API_KEY=123 bash script2.sh
```

```shell title:script2.sh
echo $API_KEY # Output: 123
```

- Trong Linux, biến môi trường thường được khai báo trong:

| File               | Scope            |
| ------------------ | ---------------- |
| `/etc/environment` | toàn hệ thống    |
| `/etc/profile`     | login shell      |
| `~/.bashrc`        | user             |
| `~/.profile`       | login shell user |
| `~/.bash_profile`  | bash login       |

**Xóa biến**

- Giải phóng bộ nhớ bằng cách xóa cả tên và giá trị của biến

```shell
unset VAR_NAME
```

**Local vs. Global Variable**

- Biến local chỉ có giá trị sử dụng trong 1 khối code block như function.
- Biến global có thể được truy cập từ mọi nơi.
- Ví dụ biến local:

```shell
my_function() { 
	local local_var="I am local" 
	echo $local_var 
} 
my_function
```

```ad-warning
title: Lưu ý
Mặc định tất cả các biến đều là global, nếu trong hàm biến được khai báo mà không có từ khóa 'local' thì biến đó là global.

```

---
## Nhập dữ liệu

```shell
#!/bin/bash

echo "Enter your name:"
read name # Khi chạy script, chương trình sẽ yêu cầu user nhập name

echo "Hello $name"
```

```shell
read -p "Enter your name: " name
echo "Hello $name"
```

**Nhập password (ẩn ký tự)**

```shell
read -s -p "Enter password: " password
```

**Giới hạn thời gian nhập**

```shell
read -t 5 -p "Enter name in 5 seconds: " name
```

**Giới hạn số ký tự**

```shell
read -n 1 -p "Press any key: "
```

**Nhập dữ liệu vào array**

```shell
read -a arr
```

- Input:

```shell
10 20 30
```

---
## Operator

**Arithmetic Operators**

| Operator | Ý nghĩa  |
| -------- | -------- |
| `+`      | cộng     |
| `-`      | trừ      |
| `*`      | nhân     |
| `/`      | chia     |
| `%`      | chia dư  |
| `**`     | lũy thừa |

**Comparison Operators**

| Operator | Ý nghĩa           |
| -------- | ----------------- |
| `-eq`    | bằng              |
| `-ne`    | khác              |
| `-gt`    | lớn hơn           |
| `-lt`    | nhỏ hơn           |
| `-ge`    | lớn hơn hoặc bằng |
| `-le`    | nhỏ hơn hoặc bằng |

```shell
#!/bin/bash

a=10
b=20

if [ $a -lt $b ]
then
    echo "a smaller than b"
fi
```

**String Operators**

| Operator | Ý nghĩa          |
| -------- | ---------------- |
| `==`     | bằng             |
| `!=`     | khác             |
| `-z`     | chuỗi rỗng       |
| `-n`     | chuỗi không rỗng |

```shell
#!/bin/bash

name="Vuong"

if [ "$name" = "Vuong" ]
then
    echo "Hello Vuong"
fi
```

```shell
if [ -z "$name" ]
then
    echo "Empty string"
fi
```

**Logical Operators**

| Operator | Ý nghĩa |
| -------- | ------- |
| `&&`     | AND     |
| \|\|     | OR      |
| `!`      | NOT     |

```shell
if [[ $age -lt 18 || $age -gt 60 ]]
then
    echo "Special case"
fi
```

```shell
if [[ ! $name = "admin" ]]  
then  
echo "Access denied"  
fi
```

**File Test Operators**

| Operator | Ý nghĩa         |
| -------- | --------------- |
| `-e`     | tồn tại         |
| `-f`     | là file         |
| `-d`     | là directory    |
| `-r`     | readable        |
| `-w`     | writable        |
| `-x`     | executable      |
| `-s`     | file không rỗng |

```shell
#!/bin/bash

if [ -f "data.txt" ]
then
    echo "File exists"
else
    echo "File not found"
fi
```

**Assignment Operators**

```shell
a=10
b=20
```

```shell
((a+=5))
((a-=3))
((a*=2))
((a/=2))
```

**Increment / Decrement**

```shell
((i++))
((i--))
```

---
## Phép toán 

**Phép toán số nguyên**: `result=$((biểu_thức))`

```shell
a=10
b=3

echo $((a + b))   # 13
echo $((a * b))   # 30
echo $((a / b))   # 3 (Kết quả là số nguyên, phần dư bị bỏ)
echo $((a % b))   # 1 (Chia lấy dư)
echo $((a ** b))  # 1000 (Lũy thừa: 10 mũ 3)
echo $((i++)))    # Tăng biến i lên 1 đơn vị
```

**Sử dụng lệnh `let`**

- Lưu ý: Nên bao bọc biểu thức trong dấu nháy kép để tránh lỗi nếu có khoảng trắng.

```shell
let "c = a + b"
echo $c

# Tăng biến i lên 1 đơn vị 
let i++
let "i += 5"
```

**Sử dụng lệnh `expr` (Cổ điển)**

```shell
res=$(expr 10 + 5) # Bắt buộc phải có khoảng trắng quanh dấu +
res=$(expr 10 \* 5) # Phải dùng \ trước dấu * để tránh Bash hiểu nhầm là globbing
```

---
## If...Else

```ad-note
Lệnh điều kiện của bash script không kiểm tra true/false trực tiếp của điều kiện giống như ngôn ngữ lập trình khác mà dựa vào exit status của command: =0 (Thành công), !=0 (Fail - Lỗi)

```

```shell
#!/bin/bash

num=10

if [ $num -gt 5 ]
then
    echo "Number greater than 5"
fi
```

```shell
#!/bin/bash

num=3

if [ $num -gt 5 ]
then
    echo "Number greater than 5"
else
    echo "Number less or equal 5"
fi
```

```shell
#!/bin/bash

score=75

if [ $score -ge 90 ]
then
    echo "Grade A"
elif [ $score -ge 70 ]
then
    echo "Grade B"
elif [ $score -ge 50 ]
then
    echo "Grade C"
else
    echo "Fail"
fi
```

**Viết lệnh `if` trên 1 dòng**

```shell
if [ $a -gt $b ]; then echo "a bigger"; fi
```

**`[[ ]]` vs `[ ]` vs`(( ))`**

```shell
if [ $a -gt $b ] || [ $a -lt 5 ]
```

```shell
if [[ $a -gt $b && $a -lt 5 ]]
```

- an toàn với string
- hỗ trợ regex
- ít lỗi hơn

```ad-warning
title: Lưu ý
Sai: `if [$a -gt $b]`
Đúng: `if [ $a -gt $b ]` --> phải có space xung quanh [ ]
```

```shell
if (( 10 > 5 ))
then
    echo "Đúng, 10 lớn hơn 5"
fi
```

- Cặp ngoặc kép `(( ))` thường được dùng cho các phép so sánh số học trong cấu trúc điều kiện.
- Lưu ý: khi dùng `(( ))` `0` là False, khác `0` (thường là `1`) là True. Ngược lại so với khi dùng exit status.

---
## Case Statement

| Thành phần | Ý nghĩa              |
| ---------- | -------------------- |
| `case`     | bắt đầu khối case    |
| `variable` | biến cần so sánh     |
| `pattern)` | giá trị hoặc pattern |
| `;;`       | kết thúc một nhánh   |
| `*`        | mặc định             |
| `esac`     | kết thúc case        |

```shell
#!/bin/bash
read -p "Enter number: " num

case $num in
    1)
        echo "One"
        ;;
    2)
        echo "Two"
        ;;
    3)
        echo "Three"
        ;;
    *)
        echo "Other number"
        ;;
esac
```

```shell
case $fruit in
    apple|banana|orange)
        echo "Fruit selected"
        ;;
    *)
        echo "Unknown item"
        ;;
esac
```

---
## Loop

**Vòng lặp `for`**

```shell
#!/bin/bash
for i in 1 2 3 4 5
do
    echo "Number: $i"
done
```

- Lặp qua danh sách (list)

```shell
#!/bin/bash
for fruit in apple banana orange
do
    echo "Fruit: $fruit"
done
```

- Loop qua range

```shell
for i in {1..5}
do
    echo $i
done
```

- Loop với step

```shell
for i in {1..10..2}
do
    echo $i # Output: 1,3,5,7,9
done
```

- Loop qua toàn bộ file trong thư mục hiện tại.

```shell
for file in *
do
    echo "File: $file"
done
```

- Rename tất cả file `.txt`.

```shell
for file in *.txt
do
    mv "$file" "backup_$file"
done
```

- Khác

```shell
for (( i=1; i<=5; i++ ))
do
    echo $i
done
```

**Vòng lặp `while`**

```shell
#!/bin/bash
i=1

while [ $i -le 5 ]
do
    echo "Number: $i"
    ((i++))
done
```

- Đọc từng dòng của file `file.txt`

```shell
while read line
do
    echo "$line"
done < file.txt
```

```shell
while IFS= read -r line
do
    echo "$line"
done < file.txt
```

| phần      | ý nghĩa                 |
| --------- | ----------------------- |
| `IFS=`    | không trim whitespace   |
| `-r`      | không escape backslash  |
| `"$line"` | giữ nguyên khoảng trắng |

- Vòng lặp vô hạn

```shell
while true
do
    echo "Running..."
    sleep 2
done
```

**Until Loop**

- Giống while loop nhưng vòng lặp sẽ dừng khi điều kiện là `true`.

```shell
count=1 
until [ $count -gt 5 ]
do 
	echo "Count is $count" 
	((count++)) 
done
```

**Break and Continue**

```shell
for i in {1..5} 
do 
	if [ $i -eq 3 ]
	then 
		continue 
	fi 
	echo "Number $i" 
	if [ $i -eq 4 ]
	then 
		break 
	fi 
done
```

**`select` loop**

- tạo menu CLI (nhập số để chọn giá trị tương ứng)

```shell
#!/bin/bash

select fruit in apple banana orange
do
    echo "You selected $fruit"
    break
done
```

---
## Function

- Cách 1 (được dùng nhiều hơn)

```shell
greet() {
    echo "Hello Linux"
}
```

- Cách 2:

```shell
function greet {
    echo "Hello Linux"
}
```

**Gọi hàm**: chỉ cần viết tên hàm

```shell
#!/bin/bash
hello() {
    echo "Hello World"
}

hello
```

**Function có tham số**

```shell
add() {
    result=$(($1 + $2))
    echo $result
}

add 5 3
```

```shell
greet() { 
	local name=$1 
	echo "Hello, $name!" 
} 

greet "Alice"
```

**Return value của function**

- Trong Bash, `return` không trả giá trị dữ liệu, mà trả exit status.

```shell
0 → success
1–255 → error
```

```shell
check_number() {
    if [ $1 -gt 10 ]
    then
        return 0
    else
        return 1
    fi
}

check_number 15
echo $? # Output: 0
```

- `$?` là exit status của lệnh trước đó.

- Do `return` chỉ trả status, nên để trả dữ liệu trong hàm ta dùng `echo`

```shell
sum() {
    echo $(($1 + $2))
}

result=$(sum 5 6)

echo "Result: $result"
```

**Biến cục bộ trong function**

- Mặc định biến trong bash là **global** --> Dùng `local` khi khai báo biến trong hàm để tránh ghi đè biến global cùng tên.

```shell
name="global"

test_func() {
    name="local"
}

test_func
echo $name # Output: local
```

```shell
test_func() {
    local name="local"
    echo $name
}

name="global"

test_func  # Output: local
echo $name # Output: global
```

---
## Array

- Cách 1 (phổ biến nhất)
```shell
fruits=("apple" "banana" "orange")
```

- Cách 2
```shell
fruits[0]="apple"  
fruits[1]="banana"  
fruits[2]="orange"
```

- Truy cập phần tử của array
```shell
echo ${fruits[0]}
```

- Chỉnh sửa phần tử của array
```shell
my_array[1]="new_value"
```

- In toàn bộ array
```shell
# Cách 1
echo ${fruits[@]}

# Cách 2
echo ${fruits[*]}
```

- Lấy độ dài array
```shell
echo ${#fruits[@]}
```

- Lấy độ dài phần tử
```shell
echo ${#fruits[2]}
```

- Duyệt array bằng loop
```shell
for fruit in "${fruits[@]}"
do
    echo $fruit
done
```

- Loop array theo index
```shell
for i in "${!fruits[@]}"
do
    echo "Index $i = ${fruits[$i]}"
done
```

- Thêm phần tử vào array
```shell
# Cách 1
fruits+=("grape")

# Cách 2
fruits[3]="grape"
```

- Xóa phần tử trong array
```shell
unset fruits[1]
```

- Lấy một phần array (slice)
```shell
echo ${fruits[@]:1:2}
```

- Array từ command output
```shell
files=($(ls))    # Dùng dấu ngoặc đơn xung quanh `$(ls)` để khai báo 1 mảng từ kết quả command substitution
echo ${files[@]}
```

- Array từ file
```md title:server.txt
192.168.1.1  
192.168.1.2  
192.168.1.3
```

```shell title:script.sh
servers=($(cat servers.txt)) # Dùng dấu ngoặc đơn xung quanh `$(cat servers.txt)` để khai báo 1 mảng từ kết quả command substitution

for s in "${servers[@]}"
do
    echo $s
done
```

---
## Schedule

Bash schedule là việc thiết lập để một bash script chạy tự động vào thời điểm hoặc chu kỳ xác định. Ví dụ:
- chạy backup database mỗi ngày 2 giờ sáng
- xóa log mỗi tuần
- kiểm tra server mỗi 5 phút
- chạy monitoring script

`Cron` là time-based job scheduler - một daemon (background service) trong Linux dùng để chạy task định kỳ.

`Crontab` là lệnh dùng để quản lý các task, các task được định nghĩa trong một **crontab file**. 

`Crontab` là 1 file chứa danh sách các **cron job** - chứa các task được chỉ định chạy trong 1 thời gian cụ thể và file này được `Cron` đọc và thực thi.

Cấu trúc cron job:

```
* * * * * <user-name> <command-to-be-executed>
│ │ │ │ │
│ │ │ │ └── day of week
│ │ │ └──── month
│ │ └────── day of month
│ └──────── hour
└────────── minute
```

- Nếu để `*` mà không thay giá trị thì nó có nghĩa là bất kỳ lúc nào của thời gian đó.

| Field        | Giá trị | Ý nghĩa                             |
| ------------ | ------- | ----------------------------------- |
| minute       | 0-59    | phút                                |
| hour         | 0-23    | giờ                                 |
| day of month | 1-31    | ngày trong tháng                    |
| month        | 1-12    | tháng                               |
| day of week  | 0-7     | ngày trong tuần (0 hoặc 7 = Sunday) |

- Chạy mỗi phút
```shell
* * * * * command
```

- Chạy mỗi 5 phút
```shell
*/5 * * * * command
```

- Cron job có shortcut:

| Syntax     | Ý nghĩa         |
| ---------- | --------------- |
| `@reboot`  | chạy khi reboot |
| `@daily`   | mỗi ngày        |
| `@weekly`  | mỗi tuần        |
| `@monthly` | mỗi tháng       |

```shell
@reboot /home/user/startup.sh
```

**Crontab Syntax**

```shell
crontab [options]
```

- `-e`: Edit crontab file (thêm, xóa cron job).
- `-l`: Xem các cron job hiện tại.
- `-r`: Xóa các cron job trong crontab file.

```ad-caution
title: Lưu ý
Khi viết cron job thì command luôn phải viết đường dẫn đầy đủ, tránh chỉ ghi tên file script.

```

---
## Exit Status & Error Handling

Trong Linux, mọi command khi chạy xong đều trả về một số nguyên gọi là exit status (hoặc exit code).

Quy ước chung:

| Exit status | Ý nghĩa    |
| ----------- | ---------- |
| `0`         | Thành công |
| `1 - 255`   | Lỗi        |

Kiểm tra exit status lệnh trước đó:
```shell
ls
echo $?
```

```ad-important
Mặc định, nếu một dòng bị lỗi, Bash vẫn chạy tiếp dòng tiếp theo. 
```

Lệnh `set` dùng để thay đổi hành vi này, giúp script an toàn hơn.

- `set -e`: Dừng script ngay lập tức nếu có bất kỳ lệnh nào trả về exit code khác 0 (bị lỗi).
- `set -u`: Dừng script nếu ta sử dụng một biến chưa được định nghĩa (tránh lỗi đánh máy tên biến).
- **`set -o pipefail`:** Bình thường, một pipeline lệnh (`A | B | C`) chỉ trả về lỗi của lệnh cuối cùng (C) --> dùng A hoặc B lỗi nhưng nếu C chạy thì cả pipeline thành công và trả về exit code = 0. Cờ này bắt Bash phải bắt lỗi nếu bất kỳ lệnh nào trong chuỗi (A hoặc B) bị hỏng.
- `set -x`: In ra từng dòng lệnh sau khi đã thay thế các biến và tham số(dùng để debug).
- `set -v`: Bật chế độ verbose, in ra mọi dòng lệnh y hệt được viết trong script và kết quả của mỗi dòng lệnh đó.

> [!note]
> Có thể kết hợp sử dụng `set -x` và `set +x` cho 1 đoạn code ngắn mà ta muốn debug (tương tự với `set -v` và `set +v`).
> ```shell
> #!/bin/bash
> echo "Đoạn này chạy bình thường..."
> set -x # Bắt đầu debug từ đây
> cp file_khong_ton_tai.txt /tmp/
> set +x # Dừng debug tại đây
> echo "Đoạn này lại chạy bình thường..."
> ```

- Cách dùng phổ biến trong script:

```shell
set -euo pipefail
```

```ad-tip
Đặt lệnh "set" ở đầu script

```

`trap` cho phép thực hiện một hành động cụ thể khi script nhận được một tín hiệu (Signal) hoặc khi script kết thúc.

```shell
trap 'lệnh_cần_chạy' SIGNAL
```

Các tín hiệu phổ biến:

- **`EXIT`**: Chạy khi script kết thúc (dù thành công hay bị lỗi).
    
- **`ERR`**: Chỉ chạy khi một lệnh bị lỗi.
    
- **`SIGINT` (Ctrl+C)**: Chạy khi người dùng ngắt script thủ công.

```shell
# Khi script thoát (EXIT), tự động xóa file tạm dù chuyện gì xảy ra
trap 'rm -f /tmp/temp_data.txt; echo "Đã dọn dẹp xong!"' EXIT
```

> [!warning] Lưu ý
> Luôn đặt `trap` ở đầu script. Nếu ta đặt nó ở cuối, và lỗi xảy ra ở giữa, trap sẽ chưa kịp được thiết lập.
> 
> Không thể dùng trap với tín hiệu SIGKILL nếu ai đó dùng `kill -9`.
> 
> Nếu dùng trap cho tín hiệu SIGINT, đừng quên thêm lệnh "exit" ở cuối đoạn mã xử lý. Nếu không, script sẽ tiếp tục chạy dòng lệnh tiếp theo sau khi thực hiện trap, điều này thường không đúng với mong muốn. Ví dụ:
> ```shell
> # Khi nhận được tín hiệu SIGINT, hãy xóa file tạm
> trap 'rm -f "$TEMP_FILE"; echo " Đã dọn dẹp file tạm."; exit 1' SIGINT
> ```

**Thoát script với lệnh `exit`**

Lệnh **`exit`** là lệnh dùng để kết thúc một phiên làm việc của Shell (như Terminal) hoặc dừng việc thực thi một Bash script. Khi lệnh này được gọi, nó sẽ trả về một con số cho hệ điều hành, gọi là **Exit Status**

```shell
exit [n]
```

Trong đó `[n]` là một số nguyên từ **0 đến 255**.
- Nếu chỉ gõ `exit` mà không kèm số: Bash sẽ lấy mã thoát của lệnh cuối cùng được thực thi trước đó để làm mã thoát cho script/phiên làm việc.
- Nếu gõ `exit 10`: Script sẽ dừng ngay lập tức và trả về mã lỗi là 10.

| code    | nghĩa                                             |
| ------- | ------------------------------------------------- |
| 0       | script chạy thành công                            |
| 1       | lỗi chung                                         |
| 2       | misuse of shell                                   |
| 126     | command not executable (không có quyền chạy)      |
| 127     | command not found                                 |
| 128 + n | Kết thúc do các tín hiệu hệ thống (ví dụ: Ctrl+C) |

```shell
#!/bin/bash

FILE="/etc/passwd"

if [ -f "$FILE" ]; then
    echo "Tệp $FILE tồn tại."
    # Thực hiện các công việc khác...
    exit 0  # Thoát với trạng thái thành công
else
    echo "Lỗi: Tệp $FILE không tồn tại!" >&2
    exit 1  # Thoát và báo lỗi cho hệ thống
fi
```

---
## File Descriptor & Streams

**File Descriptor** là một số nguyên không âm (0, 1, 2,...) mà hệ điều hành sử dụng để định danh một file hoặc một tài nguyên I/O đang được process mở.

**Nói đơn giản**: File Descriptor giống như một mã định danh để process biết nó đang đọc hoặc ghi dữ liệu vào đâu.

Trong Linux, khi một chương trình chạy, nó giao tiếp với môi trường bên ngoài thông qua **streams (luồng dữ liệu)**.

Stream là **dòng dữ liệu chảy từ nơi này sang nơi khác**.

**Ba luồng tiêu chuẩn (Standard Streams)**

Mặc định, mỗi khi một tiến trình (ví dụ: một lệnh Bash) khởi chạy, nó luôn được cấp sẵn 3 File Descriptor đặc biệt:

| **File Descriptor** | **Tên luồng**       | **Ký hiệu** | **Ý nghĩa**                 | **Thiết bị mặc định** |
| ------------------- | ------------------- | ----------- | --------------------------- | --------------------- |
| **0**               | **Standard Input**  | `stdin`     | Nơi nhận dữ liệu vào        | Bàn phím              |
| **1**               | **Standard Output** | `stdout`    | Nơi xuất kết quả thành công | Màn hình              |
| **2**               | **Standard Error**  | `stderr`    | Nơi xuất thông báo lỗi      | Màn hình              |

- `Keyboard --> Process`: FD 0 - STDIN
- `Process --> Terminal`: FD 1 (STDOUT) hoặc FD 2 (STDERR)

**Custom FD**

Bash cho phép mở thêm các FD từ 3 đến 9 để sử dụng cho mục đích riêng.

```shell
# Mở FD số 3 để redirect output sang file "log.txt"
exec 3> log.txt

# Xuất output sang FD 3
# echo → FD 3 → log.txt
echo "Log message" >&3

# Đóng FD 3
exec 3>&-
```

`exec` còn có thể thay đổi hành vi cho file descriptor từ 0 đến 2

```shell
#!/bin/bash

# stdout (FD 1) -> log.txt
exec > log.txt

echo "Hello"
echo "World"
```

```txt title:log.txt
Hello
World
```

**Xem các FD đang mở của một tiến trình**

```shell
# Xem các FD của shell hiện tại
ls -l /proc/self/fd

# Xem các FD của 1 process theo PID
ls -l /proc/<pid>/fd
```

---
## Redirect

**Redirection (redirect)** → Lệnh điều hướng cho phép thay đổi nơi mà các FD này trỏ đến.

**Redirect Output**: Điều hướng stdout vào 1 file --> Ghi đè vào file: `>`

```shell
echo "hello" > file.txt       # Ghi đè nội dung
ls > list.txt                 # Ghi danh sách file vào list.txt
```

**Append Redirect**: Điều hướng stdout vào 1 file --> Ghi tiếp vào file: `>>`

```shell
echo "new line" >> file.txt    # Ghi thêm vào cuối
date >> log.txt                # Ghi thời gian vào log
```

**Redirect Input**: Điều hướng stdin vào 1 lệnh --> Lấy dữ liệu từ file: `<`

```shell
cat < file.txt
```

**Here document (`<<`)**: thường gọi là heredoc, cho phép truyền một khối văn bản nhiều dòng vào một lệnh.

```shell
command << DELIMITER
Nội dung dòng 1
Nội dung dòng 2
...
DELIMITER
```

- 📌 `DELIMITER` là một từ bất kỳ (thường dùng: EOF)

> [!tip]
> ```shell
> NAME="Gemini"
cat << EOF
Xin chào $NAME,
Hôm nay là $(date).
EOF
> ```
> - Nếu DELIMITER **không được** đặt trong dấu nháy đơn hoặc kép (`'EOF'` hoặc `"EOF"`) thì Bash sẽ thực hiện thay thế biến trong văn bản --> $(date) = "Gemini"
> - Nếu DELIMITER được đặt trong dấu nháy đơn hoặc kép thì Bash sẽ không thực hiện thay thế biến đó và giữ nguyên chuỗi `$(date)`

**Here String (`<<<`)**: là một phiên bản rút gọn của heredoc, thường được dùng khi chỉ muốn truyền một dòng duy nhất hoặc giá trị của một biến vào lệnh.

```shell
command <<< "chuỗi văn bản"
```

```ad-question
title: Tại sao nên dùng Here String thay vì echo | command?
- **Hiệu suất:** `<<<` không tạo ra một subshell (tiến trình con) như Pipe (|).
    
- **Gọn gàng:** Cú pháp gọn gàng hơn khi làm việc với biến.

**Ví dụ so sánh:**
- Cách cũ: `echo "$VAR" | wc -c`
- Cách dùng Here String: `wc -c <<< "$VAR"`
```

**Redirect stderr**: Điều hướng stderr vào 1 file `2>`

```shell
command 2> error.txt
```

- Điều hướng stderr vào file `error.txt`
- Ghi đè nội dung error message của command vào file `error.txt`
- Nếu dùng `2>>` thì nó sẽ append nội dung mà không ghi đè nội dung có sẵn trước đó trong file `error.txt`.

**Redirect stdout + stderr đến cùng 1 file**

```shell
command > text.txt 2>&1
```

```ad-caution
title: Lưu ý
Thứ tự viết lệnh cực kỳ quan trọng: 
- `command > text.txt 2>&1` (Đúng)
	- Bước 1: `1` (stdout) trỏ vào `text.txt`.
	- Bước 2: `2` (stderr) trỏ vào nơi `1` đang trỏ (là `text.txt`).
	- Kết quả: Cả hai cùng vào `text.txt`.
- `command 2>&1 > text.txt` (Sai mục đích)
	- Bước 1: `2` (stderr) trỏ vào nơi `1` đang trỏ (lúc này mặc định đang là màn hình console).
	- Bước 2: `1` (stdout) trỏ vào `text.txt`.
	- Kết quả: Lỗi vẫn hiện ra màn hình, chỉ có kết quả command đúng mới vào `text.txt`.
```

- `2>&1`: điều hướng stderr (2) đến cùng file `text.txt` mà stdout (1) cũng đang trỏ tới.
- `> text.txt`: Đây là cách viết tắt của `1> text.txt`.
- Nội dung command thực thi thành công hoặc thông báo command thất bại thì nội dung đều được khi vào file `text.txt`.
- Cách viết rút gọn (Modern Bash):

```shell
command &> file
```

**Redirect stdout và stderr riêng**

```shell
command > output.txt 2> error.txt
```

- Kết quả thực thi command thành công (stdout) đi vào `output.txt`.
- Thông báo lỗi sẽ đi vào file `error.txt`.

**Redirect stdout sang stderr**

```shell
echo "Error" >&2
```

- Ý nghĩa: echo --> stdout --> stderr (mặc định in ra màn hình console).
- Dù kết quả vẫn in ra màn hình nhưng làm vậy để phân biệt giữa output và error.

**Chỉ ẩn kết quả thành công (stdout)**

- Bất cứ dữ liệu hoặc thông tin gì được đẩy vào `/dev/null` đều biến mất.
- Lỗi (nếu có) vẫn sẽ hiện lên màn hình.

```shell
command > /dev/null
```

**Chỉ ẩn thông báo lỗi (stderr)**

```
command 2> /dev/null
```

**Ẩn hoàn toàn (Cả kết quả và lỗi)**

```shell
command > /dev/null 2>&1
# Hoặc cách viết ngắn gọn trong Bash hiện đại:
command &> /dev/null
```

**Làm trống (xóa nội dung) một tệp tin**

- Cách 1 (Dùng cat): xóa nội dùng trong file, không xóa luôn file.

```shell
cat /dev/null > logfile.log
```

- Cách 2 (Dùng cp - an toàn hơn cho một số hệ thống):

```shell
cp /dev/null logfile.log
```

**Dùng `/dev/null` làm input**

- Dùng khi có 1 lệnh yêu cầu dữ liệu nhập từ bàn phím, nhưng ta muốn nó chạy tự động trong script mà không cần nhập gì cả.

```shell
command < /dev/null
```

**Kiểm tra sự tồn tại của lệnh mà không in ra thông tin**

```shell
if command -v git &> /dev/null; then
    echo "Máy đã cài Git"
else
    echo "Máy chưa cài Git"
fi
```

- Kết quả chạy thành công của lệnh `command -v git` hay thông báo lỗi đều không in ra terminal sau khi chạy script.

**Tóm tắt:**

| Cú pháp       | Ý nghĩa                                     |
| ------------- | ------------------------------------------- |
| `> file`      | Redirect STDOUT                             |
| `2> file`     | Redirect STDERR                             |
| `&> file`     | Redirect cả STDOUT và STDERR                |
| `2>&1`        | Redirect STDERR đến nơi STDOUT đang trỏ tới |
| `1>&2`        | Redirect STDOUT đến nơi STDERR đang trỏ tới |
| `< file`      | Redirect STDIN từ file                      |
| `2>/dev/null` | Bỏ qua STDERR                               |
| `>&3`         | Redirect output đến FD 3                    |
| `3>&-`        | Đóng FD 3                                   |

---
## Pipe

Pipe dùng để nối output của command trước thành input của command sau.

```shell
command1 | command2
```

---
## Command Substitution

**Command Substitution** cho phép thực thi một lệnh và lấy kết quả đầu ra (stdout) của lệnh đó để sử dụng như một tham số cho một lệnh khác, hoặc gán vào một biến.

- Cú pháp hiện đại: `$(command)` (Khuyên dùng)
- Cú pháp cũ (Legacy): `` `command` `` (Dấu backtick)

**Gán kết quả vào biến**

```shell
USER_COUNT=$(who | wc -l)
echo "Đang có $USER_COUNT người dùng đăng nhập."
```

**Sử dụng làm tham số cho lệnh khác**

```shell
# Xóa tất cả các file .log được tìm thấy
rm $(find . -name "*.log")
```

```ad-caution
title: Lưu ý về "Word Splitting"
Nếu kết quả trả về từ command substitution có khoảng trắng --> Bash sẽ lấy kết quả và chia nó thành các từ dựa trên khoảng trắng. Nếu kết quả chứa khoảng trắng (như tên file có dấu cách), lệnh sẽ bị vỡ. Nếu muốn an toàn hãy dùng với dấu ngoặc kép `"$(command)"`. Lưu ý có thể không cần thêm dấu ngoặc kép trong 1 số trường hợp nhất định

```

---
## Process Substitution

Thay vì phải chạy lệnh A, lưu kết quả ra `temp.txt`, rồi dùng lệnh B đọc `temp.txt`, Process Substitution làm tất cả điều đó trong bộ nhớ, giúp script sạch sẽ và hiệu năng cao hơn.

**Process Substitution** cho phép dùng output của một lệnh như một file hoặc input của một lệnh từ một file-like stream.

Có hai dạng chính của Process Substitution:

- **`<(command)` (Đọc đầu ra):** Output của `command` thành một "tệp" để lệnh chính đọc và sử dụng.

Ví dụ, lệnh `diff` yêu cầu hai tệp tin. Nếu muốn so sánh danh sách file của hai thư mục mà không muốn tạo tệp tạm:
```shell
diff <(ls dir1) <(ls dir2)
```

Hệ điều hành sẽ tạo ra hai tệp ảo (thường là `/dev/fd/63` và `/dev/fd/62`) chứa danh sách file để `diff` so sánh.

Giải thích:
```shell
ls dir1 -> output1
ls dir2 -> output2
diff output1 output2
```

Nếu không có process substitution
```shell
ls dir1 > file1
ls dir2 > file2
diff file1 file2
```

- **`>(command)` (Ghi đầu vào):** Input của `command` thành một "tệp" để lệnh chính ghi dữ liệu vào và để `command` đọc và sử dụng.

Ví dụ:

```shell
echo "hello" > >(cat)
exec > >(tee log.txt)
```

```ad-warning
title: Lưu ý
Không được có khoảng trắng giữa dấu `<` (hoặc `>`) và dấu ngoặc đơn `(`.

```

**Tại sao lại cần Process Substitution? (So sánh với Pipe `|`)**
- Chỉ hỗ trợ một luồng: Với pipe thì 1 output --> 1 input, với process substitution thì 1 output -> nhiều process.

```shell
echo "hello" | tee >(grep h) >(wc -c)
```

- Tham số tệp: Nhiều lệnh (như `diff`, `join`, `sort`) yêu cầu đối số đầu vào phải là đường dẫn tệp, chúng không chấp nhận dữ liệu từ `stdin`.

---
## Process Lifecycle

**Background Process - Foreground process** 

Cho phép chạy một tiến trình song song với terminal hoặc script chính, thay vì phải chờ nó hoàn thành, ta có thể tiếp tục gõ các lệnh khác.

Trong Linux có 2 loại process khi chạy từ terminal:

|Loại|Ý nghĩa|
|---|---|
|Foreground process|terminal phải chờ process chạy xong|
|Background process|process chạy song song|

```shell
command &
```

Khi chạy lệnh, Bash sẽ hiển thị hai thông tin:
- **Job ID:** Số thứ tự của tác vụ trong phiên làm việc hiện tại (ví dụ `[1]`).
- **PID (Process ID):** Mã định danh tiến trình của hệ thống (ví dụ `12345`).


**Quản lý background jobs**

| **Lệnh**                      | **Ý nghĩa**                                                                                        |
| ----------------------------- | -------------------------------------------------------------------------------------------------- |
| **`jobs`**                    | Liệt kê tất cả các tiến trình đang chạy ngầm của phiên Terminal này.                               |
| **`fg %n`**                   | (Foreground) Đưa job số `n` trở lại màn hình chính để tương tác.                                   |
| **`bg %n`**                   | (Background) Tiếp tục chạy một job đang bị tạm dừng (Paused) ở chế độ background.                  |
| **`kill %n`** hoặc `kill PID` | Dừng hẳn job số `n`.                                                                               |
| **`wait`** hoặc `wait PID`    | Dừng script và đợi cho đến khi **tất cả** các job hoặc 1 job đã chỉ định PID chạy ngầm hoàn thành. |

```ad-tip
title: Mẹo nhỏ
Để tạm dừng một lệnh đang chạy ở màn hình chính (foreground) và đẩy nó vào background: Nhấn **Ctrl + Z** (để Pause), sau đó gõ **`bg`**.

```

> [!warning] Lưu ý quan trọng
> Một sai lầm phổ biến khi chạy ngầm nhưng không điều hướng đầu ra. Kết quả là lệnh đang chạy ngầm vẫn "văng" chữ ra màn hình khi đang gõ lệnh khác, gây rối mắt.
> Cách giải quyết:
> ```shell
> long_running_task > output.log 2>&1 &
> # hoặc nếu không quan tâm đến kết quả
> long_running_task &> /dev/null &
> ```

**Lấy PID của background process**
- Trong Bash script, `$!` chứa PID của background process gần nhất.

```shell
sleep 20 &
echo $!
```

**Ví dụ background process trong script**

```shell
#!/bin/bash

echo "Bắt đầu tải 3 file cùng lúc..."

curl https://example.com/file1.zip -O &
curl https://example.com/file2.zip -O &
curl https://example.com/file3.zip -O &

# $! là biến đặc biệt chứa PID của tiến trình chạy ngầm gần nhất
last_pid=$!
echo "Đang đợi các file tải xong (PID cuối: $last_pid)..."

wait $last_pid # Đợi tiến trình con nào đó kết thúc
wait           # Đợi tất cả các tiến trình con kết thúc
echo "Tất cả đã xong!"
```

**Điều gì xảy ra khi tắt Terminal?**

Thông thường, khi tắt cửa sổ Terminal, các background processes của nó cũng sẽ bị "khai tử" theo (tín hiệu SIGHUP).

Để giữ cho lệnh vẫn chạy, có 2 cách:

- **`nohup command &`**: (No Hangup) Phớt lờ tín hiệu tắt Terminal.
- **`command & disown`**: Sau khi chạy ngầm, dùng `disown` để gỡ bỏ sự liên kết giữa job đó và Terminal hiện tại.

---
## Orphan Process

**Điều gì xảy ra khi script kết thúc trước khi background process con hoàn thành?**

Khi parent process (script) kết thúc:
- Process con không bị kill và vẫn đang chạy.
- Kernel sẽ gán parent mới là PID 1 (systemd) cho process con vẫn còn chạy.
- Khi process con kết thúc, init/systemd tự động gọi wait() để cleanup process con.

Trước khi script kết thúc:

```
bash script.sh (PID 2000)
 └── sleep 10 (PID 2001)
```

Sau khi script kết thúc:

```
systemd (PID 1)
 └── sleep 10 (PID 2001)
```

Process này gọi là: **Orphan Process**

**Zombie process**

Mọi tiến trình trong Linux đều hoạt động theo mối quan hệ **Cha - Con (Parent - Child)**. Chu trình "khai tử" diễn ra như sau:

- **Con kết thúc:** Tiến trình con chạy xong và thoát. Nó giải phóng toàn bộ bộ nhớ (RAM) và tài nguyên CPU.
- **Gửi tín hiệu:** Hệ thống gửi một tín hiệu gọi là `SIGCHLD` đến tiến trình Cha để thông báo rằng tiến trình con đã xong.
- **Cha xác nhận:** Tiến trình Cha phải thực hiện một lệnh gọi hệ thống (system call) tên là `wait()` để đọc mã thoát (exit code) của con.
- **Dọn dẹp:** Sau khi Cha đọc xong, hệ điều hành mới chính thức xóa bỏ hoàn toàn thông tin của tiến trình con khỏi bảng tiến trình (PID table).

**Lỗi xảy ra khi:**
- Child process đã kết thúc.
- Parent process vẫn còn chạy nhưng chưa gọi `wait()` để cleanup child process.
- Lúc này, child process trở thành zombie process dù nó không còn chạy, không tốn RAM/CPU, nhưng vẫn chiếm một vị trí trong PID table của hệ thống.

**Khi nào zombie process trở thành vấn đề?**
- Zombie process dù không làm chậm máy vì không dùng RAM, CPU nhưng chúng chiếm dụng PID.
- Hệ thống Linux có một giới hạn về số lượng PID tối đa. Nếu số lượng Zombie quá lớn (hàng nghìn con), chúng sẽ làm cạn kiệt kho PID, khiến hệ thống không thể khởi động thêm bất kỳ tiến trình mới nào khác.

**Cách tiêu diệt zombie process** 

- Cách 1: Gửi tín hiệu `SIGCHLD` cho tiến trình Cha để nhắc nó thực hiện việc dọn dẹp tiến trình con

```shell
kill -s SIGCHLD [PID_CỦA_CHA]
```

- Cách 2: Tiêu diệt tiến trình Cha, khi tiến trình cha kết thúc, các Zombie process sẽ trở thành Orphan Process --> tiến trình cha mới (init hoặc systemd - PID 1) sẽ adopt chúng và ngay lập tức thực hiện lệnh `wait()` để dọn dẹp các orphan process này nếu chúng đã chạy xong.

```ad-important
title: Quan trọng
Nên dùng `wait` trong script để đợi các background job hoàn thành để tránh biến process con thành zombie.

```

---
## Xử lý chuỗi

**Khai báo và sử dụng chuỗi**

```shell
name="Alice"
echo $name

# Hoặc dùng `{}` để rõ ràng hơn:
echo ${name}
```

**Lấy độ dài chuỗi**

```shell
str="Hello Gemini"
echo ${#str}  # Kết quả: 12
```

**Cắt chuỗi (Substring Slicing)**

Cú pháp: `${variable:offset:length}`:
- `offset`: Vị trí bắt đầu (tính từ 0).
- `length`: Số ký tự muốn lấy (nếu bỏ trống sẽ lấy đến hết chuỗi).

```shell
path="/home/user/data.txt"
echo ${path:6:4}   # Kết quả: user
echo ${path:11}    # Kết quả: /data.txt
```

**Tìm và Thay thế (Search and Replace)**

```shell
# Thay thế pattern xuất hiện lần đầu tiên
${variable/pattern/replacement}

# Thay thế tất cả 
${variable//pattern/replacement}

# Thay thế nếu pattern ở đầu chuỗi
${variable/#pattern/replacement}
   
# Thay thế nếu pattern ở cuối chuỗi
${variable/%pattern/replacement}
```

**Xóa theo Pattern (Prefix/Suffix Removal)**

| **Cú pháp**       | **Ý nghĩa**                                         |
| ----------------- | --------------------------------------------------- |
| `${var#pattern}`  | Xóa phần khớp **ngắn nhất** tính từ **đầu** chuỗi.  |
| `${var##pattern}` | Xóa phần khớp **dài nhất** tính từ **đầu** chuỗi.   |
| `${var%pattern}`  | Xóa phần khớp **ngắn nhất** tính từ **cuối** chuỗi. |
| `${var%%pattern}` | Xóa phần khớp **dài nhất** tính từ **cuối** chuỗi.  |

```shell
file="/var/log/nginx/access.log.tar.gz"

echo ${file#*/}    # var/log/nginx/access.log.tar.gz (Xóa dấu / đầu tiên)
echo ${file##*/}   # access.log.tar.gz (Lấy tên file - xóa đến dấu / cuối cùng)

echo ${file%.*}    # /var/log/nginx/access.log.tar (Xóa đuôi .gz)
echo ${file%%.*}   # /var/log/nginx/access (Xóa tất cả các đuôi file)
```

**Chuyển đổi Hoa/Thường (Case Conversion)**

(Yêu cầu Bash phiên bản 4.0 trở lên)

- **`${var^}`**: Viết hoa chữ cái đầu.
- **`${var^^}`**: Viết hoa toàn bộ.
- **`${var,}`**: Viết thường chữ cái đầu.
- **`${var,,}`**: Viết thường toàn bộ.

```shell
name="gemini AI"
echo ${name^^}  # GEMINI AI
echo ${name,,}  # gemini ai
```

**Giá trị mặc định và Kiểm tra biến**

- **`${var:-default}`**: Nếu `var` trống, dùng `default` nhưng không gán vào `var`.
- **`${var:=default}`**: Nếu `var` trống, gán `default` vào `var` luôn.
- **`${var:?error_msg}`**: Nếu `var` trống, dừng script và in ra thông báo lỗi.

```shell
# Ví dụ: Dùng thư mục mặc định nếu người dùng không nhập
DIR=${1:-/tmp}
echo "Dữ liệu sẽ được lưu tại: $DIR"
```

---
## Xử lý file 

**Kiểm tra trạng thái File với If...Else**

| **Toán tử**      | **Ý nghĩa**                                                      |
| ---------------- | ---------------------------------------------------------------- |
| `-e` (exists)    | File hoặc thư mục có tồn tại.                                    |
| `-f` (file)      | Là file thông thường (không phải thư mục).                       |
| `-d` (directory) | Là một thư mục.                                                  |
| `-s` (size)      | File tồn tại và có kích thước lớn hơn 0 (không rỗng).            |
| `-r`, `-w`, `-x` | Có quyền Đọc (Read), Ghi (Write), hoặc Thực thi (Execute) không. |

**Đọc File**

Cách an toàn và phổ biến nhất để đọc từng dòng của một file:

```shell
input="servers.txt"
while IFS= read -r line; do
    echo "Đang xử lý server: $line"
done < "$input"
```

- **`IFS=`**: Ngăn không cho Bash tự ý xóa khoảng trắng ở đầu và cuối dòng.
- **`-r`**: Ngăn không cho dấu gạch chéo ngược (`\`) bị hiểu lầm là ký tự thoát (escape character).

**Ghi dữ liệu vào File**

Bash cung cấp các kỹ thuật điều hướng (redirection) để ghi nội dung:
- **Ghi đè (`>`):** Xóa sạch nội dung cũ và ghi mới.
- **Ghi nối tiếp (`>>`):** Thêm vào cuối file.
- **Here Document (`<<`):** Ghi nhiều dòng cùng lúc một cách trực quan.

```shell
# Ghi đè
echo "Dòng đầu tiên" > log.txt

# Ghi thêm
echo "Dòng tiếp theo" >> log.txt

# Ghi khối văn bản
cat << EOF > config.conf
name=Gemini
version=3.0
EOF
```

```ad-warning
title: Lưu ý
Khi ghi file phải kiểm tra quyền có cho phép hay không.

```

**Xử lý đường dẫn và tên File**

- **`basename`**: Lấy tên file (loại bỏ đường dẫn).
- **`dirname`**: Lấy đường dẫn (loại bỏ tên file).
- **`realpath`**: Lấy đường dẫn tuyệt đối của file.

```shell
path="/var/log/nginx/access.log"
echo "Tên file: $(basename "$path")"     # access.log
echo "Thư mục: $(dirname "$path")"       # /var/log/nginx
```

**Sử dụng File tạm (Temporary Files)**

Đừng bao giờ đặt tên cố định cho file tạm (như `temp.txt`) vì nó dễ bị trùng lặp khi chạy nhiều script. Hãy dùng `mktemp`.

```shell
# Tạo file tạm an toàn trong /tmp/
temp_file=$(mktemp)

echo "Dữ liệu tạm" > "$temp_file"

# Đừng quên dọn dẹp bằng trap
trap 'rm -f "$temp_file"' EXIT
```

**Sửa đổi nội dung File "tại chỗ" (In-place editing)**

Để thay thế một từ trong file mà không cần mở trình soạn thảo, `sed` là công cụ mạnh nhất.

```shell
# Thay thế "old_text" thành "new_text" trong file data.txt
sed -i 's/old_text/new_text/g' data.txt
```

**Vòng lặp duyệt danh sách File (Globbing)**

Để thực hiện một lệnh trên tất cả các file có đuôi nhất định:

```shell
for file in *.jpg; do
    echo "Đang nén file: $file"
    mv "$file" "${file%.jpg}_backup.jpg"
done
```

---
## Signal Handling

Signal (Tín hiệu) là các thông báo ngắn được gửi đến một tiến trình để yêu cầu nó thực hiện một hành động cụ thể.

Trong Bash, chúng ta sử dụng lệnh `trap` để chỉ định script phải làm gì khi nhận được một tín hiệu cụ thể.

Các tín hiệu phổ biến nhất:

| **Tên Tín hiệu** | **Mã số** | **Phím tắt** | **Ý nghĩa**                                         |
| ---------------- | --------- | ------------ | --------------------------------------------------- |
| **SIGHUP**       | 1         |              | Terminal bị đóng hoặc mất kết nối.                  |
| **SIGINT**       | 2         | `Ctrl+C`     | Ngắt tiến trình (Interrupt).                        |
| **SIGQUIT**      | 3         | `Ctrl+\`     | Thoát và kết xuất bộ nhớ (Core dump).               |
| **SIGKILL**      | 9         |              | **Cái chết tức khắc.** Không thể bị chặn hay xử lý. |
| **SIGTERM**      | 15        |              | Yêu cầu kết thúc (Mặc định của lệnh `kill`).        |

**Sử dụng tín hiệu giả `EXIT`**

`EXIT` không phải là một tín hiệu từ hệ điều hành, nhưng Bash coi nó là một "sự kiện" xảy ra khi script kết thúc (dù thành công hay thất bại).

```shell
# Trap này sẽ chạy trong MỌI trường hợp script kết thúc
trap 'echo "Script đã dừng lúc $(date)"' EXIT
```

**Bỏ qua tín hiệu (Ignore)**

Nếu ta đang thực hiện một tác vụ cực kỳ quan trọng (như cập nhật database) và không muốn ai ngắt quãng nửa chừng, ta có thể để trống phần lệnh xử lý.

```shell
# Bỏ qua Ctrl+C
trap '' SIGINT

echo "Đang cập nhật hệ thống, vui lòng không nhấn Ctrl+C..."
sleep 5 # giả lập task quan trọng đang chạy

# Khôi phục lại hành vi mặc định (dùng dấu gạch nối)
trap - SIGINT
echo "Cập nhật xong, bạn có thể ngắt bây giờ."
```

> [!warning] Lưu ý
> Luôn đặt `trap` ở đầu script. Nếu ta đặt nó ở cuối, và lỗi xảy ra ở giữa, trap sẽ chưa kịp được thiết lập.
> 
> Không thể dùng trap với tín hiệu SIGKILL nếu ai đó dùng `kill -9`.
> 
> Nếu dùng trap cho tín hiệu SIGINT, đừng quên thêm lệnh "exit" ở cuối đoạn mã xử lý. Nếu không, script sẽ tiếp tục chạy dòng lệnh tiếp theo sau khi thực hiện trap, điều này thường không đúng với mong muốn. Ví dụ:
> ```shell
> # Khi nhận được tín hiệu SIGINT, hãy xóa file tạm
> trap 'rm -f "$TEMP_FILE"; echo " Đã dọn dẹp file tạm."; exit 1' SIGINT
> ```

---
## Debug Script

**Kích hoạt Debug ngay khi chạy lệnh:**

- **`bash -x script.sh` (X-trace):** Đây là cách phổ biến nhất. Bash sẽ in ra từng dòng lệnh trước khi nó được thực thi, đồng thời thay thế các biến bằng giá trị thực tế của chúng. Các dòng debug thường bắt đầu bằng dấu `+`.
- **`bash -n script.sh` (No-exec):** Kiểm tra lỗi cú pháp (syntax error) mà không thực sự chạy script. Rất hữu ích để tránh việc script chạy nửa chừng rồi "chết" vì một lỗi gõ nhầm.
- **`bash -v script.sh` (Verbose):** In ra từng dòng code y hệt như những gì bạn viết trong file trước khi chạy.

**Kích hoạt Debug bên trong Script**

Nếu chỉ muốn debug một đoạn code nhất định thay vì toàn bộ script, hãy dùng lệnh `set`.

```shell
#!/bin/bash

echo "Đoạn này chạy bình thường..."

set -x # Bắt đầu debug từ đây
cp file_khong_ton_tai.txt /tmp/
set +x # Dừng debug tại đây

echo "Đoạn này lại chạy bình thường..."
```

**"Echo" Debugging**

Cách đơn giản nhất là chèn các lệnh `echo` để kiểm tra giá trị của biến tại các thời điểm khác nhau.
- **Mẹo chuyên nghiệp:** Hãy dùng `printf` hoặc thêm màu sắc để các dòng debug không bị lẫn với output của chương trình.
- **Dùng biến `$LINENO`:** Để biết chính xác lỗi xảy ra ở dòng nào.

```shell
echo "DEBUG: Giá trị của biến USER là: $USER (Dòng: $LINENO)"
```

**Bẫy lỗi với `DEBUG` và `ERR`**

```shell
# In ra dòng lệnh và số dòng mỗi khi có lệnh lỗi
trap 'echo "Lỗi tại dòng $LINENO: $BASH_COMMAND"' ERR
```

---
## Fail-fast

Fail-fast là một triết lý thiết kế hệ thống mà ở đó, chương trình sẽ **ngay lập tức dừng lại** và báo lỗi ngay khi phát hiện một điều kiện bất thường hoặc có khả năng gây lỗi.

Tại sao Fail-fast lại quan trọng?

1. `cd /thu_muc_quan_trong`
2. `rm -rf *`

Nếu bước 1 thất bại (thư mục không tồn tại) và script không áp dụng Fail-fast, nó vẫn sẽ tiếp tục chạy bước 2 ở thư mục hiện tại (có thể là thư mục gốc `/`). **Kết quả: Thảm họa.**

**Triển khai Fail-fast trong Bash Script**
- Sử dụng `set -euo pipefail`
- Kiểm tra điều kiện tiên quyết.

```shell
if [[ -f "config.sh" ]]; then
	echo "Không tìm thấy file config!"; exit 1;
fi
```

- Sử dụng toán tử logic `||` cho các lệnh quan trọng.

```shell
cd /data/backup || exit 1
tar -cvf backup.tar . || { echo "Nén file thất bại"; exit 1; }
```

---
## Input Parameter

input validation

**Tham số vị trí (Positional Parameters)**

Khi chạy một script: `./myscript.sh hello world 123`, Bash sẽ tự động gán các giá trị này vào các biến số theo thứ tự:

- **`$0`**: Tên của chính script đang chạy (ví dụ: `./myscript.sh`).
- **`$1`, `$2`, ... `$9`**: Tham số thứ nhất, thứ hai... cho đến thứ chín.
- **`${10}`, `${11}`, ...**: Từ tham số thứ 10 trở đi, **bắt buộc** phải dùng dấu ngoặc nhọn `{}` để Bash không hiểu nhầm `$10` là biến `$1` ghép với số `0`.

**Sự khác biệt: `$@` vs `$*`**

Đây là lỗi phổ biến nhất khiến script bị vỡ khi gặp tham số có khoảng trắng.
Ví dụ:

```shell
./script.sh "a b" c
```

| Cú pháp | Output   |
| ------- | -------- |
| `"$@"`  | "a b", c |
| `"$*"`  | "a b c"  |

```ad-hint
title: Quy tắc vàng
Luôn sử dụng **`"$@"`** (có dấu nháy kép) khi muốn duyệt qua danh sách tham số để bảo vệ các tham số có chứa dấu cách.

```

**Lệnh `shift`**

Lệnh `shift` dùng để "đẩy" tham số đầu tiên ra khỏi danh sách. Sau khi `shift`, `$2` sẽ trở thành `$1`, `$3` thành `$2`, và giá trị cũ của `$1` sẽ biến mất.

```shell
echo "Tham số đầu tiên là: $1"
echo "Tham số thứ hai là: $2"
shift
echo "Bây giờ tham số đầu tiên là: $1"
```

**Xử lý tham số mặc định (Parameter Expansion)**

Để script không bị lỗi khi người dùng quên nhập tham số, có thể thiết lập giá trị mặc định ngay lập tức:

```shell
# Nếu $1 trống, biến USERNAME sẽ lấy giá trị là "admin"
USERNAME=${1:-admin}

echo "Xin chào, $USERNAME"
```

**Chuyển tham số vào Mảng (Array)**

```shell
args=("$@")
echo "Tham số thứ 2 trong mảng là: ${args[1]}" # Mảng tính từ 0
```

---
## Permission & Ownership

**Ownership (Quyền sở hữu)**

Mỗi file hoặc thư mục trong Linux đều có **2 loại chủ sở hữu**:

| Thuộc tính  | Ý nghĩa                                     |
| ----------- | ------------------------------------------- |
| User owner  | người sở hữu file                           |
| Group owner | nhóm sở hữu file                            |
| Others      | Tất cả những người dùng khác trong hệ thống |

**Permission (Quyền truy cập)**

Linux có **3 loại permission cơ bản**:

| Permission | Ký hiệu | Ý nghĩa với file  | **Ý nghĩa với directory** |
| ---------- | ------- | ----------------- | ------------------------- |
| read       | r       | đọc nội dung file | xem danh sách file        |
| write      | w       | sửa/xóa file      | tạo/xóa file              |
| execute    | x       | chạy file         | truy cập vào directory    |

**Lệnh kiểm tra Permission và Ownership**

```shell
ls -l file_or_folder_name
```

- Output:

```shell
-rw-r--r-- 1 vuong dev 1200 Mar 12 10:00 script.sh
```

- Giải thích:

```shell
-rw-r--r--   permissions  
1            number of links
vuong        owner (user)
dev          group
1200         file size
Mar 12       date
script.sh    file name
```

**Cách biểu diễn quyền hạn**

Bash hiển thị quyền hạn theo một chuỗi 10 ký tự. Hãy chia chúng thành 4 phần:     `d rwx r-x r--`
- **Ký tự đầu tiên:** Loại file (`-` là file, `d` là thư mục, `l` là liên kết (symlink)).
- **3 ký tự tiếp theo:** Quyền của **User** (rwx).
- **3 ký tự tiếp theo:** Quyền của **Group** (r-x).
- **3 ký tự cuối cùng:** Quyền của **Others** (r--).

Linux có **3 loại permission đặc biệt**. Ngoài rwx, đôi khi sẽ thấy các ký tự lạ như `s` hoặc `t`:

- **SUID (Set User ID) - giá trị `4`:** Nếu file thực thi có bit này, file sẽ được chạy với quyền và UID của **chủ sở hữu file** thay vì của người đang chạy nó (Ví dụ: lệnh `passwd`). 
    
- **SGID (Set Group ID) - giá trị `2`:** Tương tự SUID nhưng áp dụng cho Group. Với thư mục, mọi file mới tạo bên trong sẽ tự động thuộc về group của thư mục đó.
    
- **Sticky Bit (`t`) - giá trị `1`:** Thường dùng cho thư mục dùng chung (như `/tmp`). Nó chỉ cho phép chủ sở hữu file hoặc root được xóa file đó, dù những người khác có quyền ghi vào thư mục.

**UMASK - Quyền mặc định**

Tại sao khi tạo một file mới, nó thường có quyền `644` thay vì `777`? Đó là nhờ **umask**.
- **Umask** dùng để trừ bớt các quyền mặc định khi tạo file/thư mục mới.
- Nếu `umask` là `022`, file mới (mặc định 666) sẽ thành `644`.

---
## Parameter Expansion 

- Bash lấy giá trị biến và tùy chọn xử lý, biến đổi giá trị đó trước khi thực thi lệnh mà không cần gọi chương trình ngoài như `sed`, `awk`, `cut`.
- Điều này làm script nhanh hơn và viết code gọn gàng hơn. Cú pháp cơn bản:

```shell
${parameter}
```

**Vì sao cần dùng `${}` thay vì `$`?**

```shell
file="data"
echo "${file}.txt" # --> data.txt
```

- Nếu viết:

```shell
echo "$file.txt"
```

- Shell sẽ hiểu biến là `$file.txt` --> sai.

**Xử lý giá trị mặc định (Default Values)**

| **Cú pháp**           | **Ý nghĩa**                                                               |
| --------------------- | ------------------------------------------------------------------------- |
| **`${var:-default}`** | Nếu `var` rỗng/không tồn tại, trả về `default`. Không gán lại vào `var`.  |
| **`${var:=default}`** | Nếu `var` rỗng/không tồn tại, **gán luôn** `default` vào `var` và trả về. |
| **`${var:?error}`**   | Nếu `var` không tồn tại, dừng script và in ra thông báo `error`.          |
| **`${var:+value}`**   | Nếu `var` **có giá trị**, trả về `value`. Ngược lại trả về trống.         |

---
## Brace Expansion

**Mở rộng theo danh sách liệt kê**

```shell
echo photo_{nyc,paris,tokyo}.jpg
# Kết quả: photo_nyc.jpg photo_paris.jpg photo_tokyo.jpg
```

```shell
# Tạo nhiều thư mục cùng lúc.
mkdir -p project/{src,bin,lib,docs,tests}
mkdir -p project/{src/{api,utils},tests,docs}
```

**Mở rộng theo chuỗi liên tục (Sequences)**

```shell
# {start..end..step}
echo {1..5} # -> `1 2 3 4 5`
echo {a..e} # -> `a b c d e`
echo {0..10..2} # -> `0 2 4 6 8 10`
echo {01..05} # -> `01 02 03 04 05`

# Nó có thể mở rộng ngược
echo {5..1} # --> `5 4 3 2 1`
```

**Kết hợp và Lồng nhau (Nesting)**

- Kết hợp (Concatenation):

```shell
echo {A,B}{1,2}
# Kết quả: A1 A2 B1 B2
```

- Lồng nhau (Nesting):

```shell
echo {a,{1..3},b}
# Kết quả: a 1 2 3 b
```

**Thứ tự thực thi (Order of Expansion)**

Điều này cực kỳ quan trọng: **Brace Expansion xảy ra đầu tiên**, trước tất cả các loại mở rộng khác (như biến `$VAR` hay Wildcard `*`).

Điều này dẫn đến một lỗi kinh điển:

```shell
END=5
echo {1..$END} 
# Kết quả: {1..5} (Không mở rộng được vì Bash tìm dấu ngoặc nhọn TRƯỚC khi biết $END là gì)
```

```ad-tip
Để làm được điều trên, bạn phải dùng lệnh `eval echo {1..$END}`.

```

```ad-warning
title: Lưu ý về Khoảng trắng
Dấu ngoặc nhọn rất "dị ứng" với khoảng trắng. Nếu thêm một dấu cách sai chỗ, nó sẽ không hoạt động.
- **Sai:** `echo {one, two, three}` (Có dấu cách sau dấu phẩy).
    
- **Đúng:** `echo {one,two,three}` (Viết liền hoàn toàn).
```

---
## Globbing

**Globbing** (hay còn gọi là Pathname Expansion) là kỹ thuật mà Shell sử dụng để khớp các tên tệp tin và thư mục trong filesystem dựa trên các mẫu ký tự đại diện (**Wildcards**).

Được thiết kế riêng để làm việc với hệ thống tệp tin.

| **Ký tự**    | **Ý nghĩa**                                         | **Ví dụ**                                                      |
| ------------ | --------------------------------------------------- | -------------------------------------------------------------- |
| **`*`**      | Khớp với **không hoặc nhiều** ký tự bất kỳ.         | `*.jpg` khớp với mọi file ảnh JPG.                             |
| **`?`**      | Khớp với **đúng một** ký tự bất kỳ.                 | `file?.txt` khớp với `file1.txt`, không khớp với `file10.txt`. |
| **`[abc]`**  | Khớp với **một** ký tự nằm trong tập hợp.           | `[abc].txt` khớp với `a.txt`, `b.txt` hoặc `c.txt`.            |
| **`[a-z]`**  | Khớp với **một** ký tự trong khoảng.                | `[0-9].txt` khớp với file có tên là 1 chữ số.                  |
| **`[!abc]`** | Khớp với **một** ký tự **KHÔNG** nằm trong tập hợp. | `[!0-9].txt` khớp với file không bắt đầu bằng số.              |

**Globbing nâng cao**

Mặc định, Globbing khá hạn chế. Để sử dụng các tính năng mạnh mẽ hơn (giống Regex), cần bật tùy chọn `extglob` trong Bash:

```shell
shopt -s extglob
```

Sau khi bật, ta có các toán tử:
- **`?(pattern)`**: Khớp 0 hoặc 1 lần mẫu.
- **`*(pattern)`**: Khớp 0 hoặc nhiều lần mẫu.
- **`+(pattern)`**: Khớp ít nhất 1 lần mẫu.
- **`@(pattern)`**: Khớp đúng 1 lần mẫu.
- **`!(pattern)`**: Khớp với bất cứ thứ gì **ngoại trừ** mẫu đó.

**Globbing không khớp với file ẩn**

Mặc định, dấu `*` sẽ không khớp với các file bắt đầu bằng dấu chấm (như `.bashrc`). Để khớp cả file ẩn, cần bật: `shopt -s dotglob`.

**Khi không tìm thấy kết quả (Nullglob)**

Mặc định, nếu gõ `ls *.abc` mà không có file nào khớp, Bash sẽ để nguyên chữ `*.abc` và gửi cho lệnh `ls` (dẫn đến lỗi "No such file or directory"). Để Bash trả về kết quả rỗng thay vì giữ nguyên mẫu, hãy bật: `shopt -s nullglob`.

**Recursive globbing**

```shell
# Bật
shopt -s globstar
```

```shell
# Ví dụ:
ls **/*.js

# Match:
src/app.js
src/utils/helper.js
tests/test.js
```

**Cách vô hiệu hóa Globbing**
- Dùng nháy đơn: `echo '*'`
- Dùng nháy kép: `echo "*"`
- Dùng dấu thoát: `echo \*`
- Tắt hoàn toàn: `set -f` (Tắt tính năng globbing của shell).

---
## Dependency Check

Kiểm tra sự tồn tại của package, command, tool đã cài chưa hay thư viện nào đó. Đừng mặc định là máy chủ nào cũng có sẵn `curl`, `jq` hay `wget`.

Ví dụ kiểm tra sự tồn tại của lệnh/package:

```shell
command -v docker >/dev/null 2>&1 || {
    echo "Docker chưa được cài"
    exit 1
}
```

```shell
if ! command -v curl &>/dev/null; then
    echo "curl not installed"
    exit 1
fi
```

---
## Logging

Logging là quá trình ghi lại thông tin hoạt động của script vào:
- màn hình (stdout)
- file log
- syslog của hệ thống

```shell
2026-03-12 10:30:01 [INFO] Backup started
2026-03-12 10:30:02 [INFO] Compressing files
2026-03-12 10:30:03 [ERROR] Disk full
```

**Log level**

| Level | Ý nghĩa         |
| ----- | --------------- |
| DEBUG | thông tin debug |
| INFO  | thông tin chung |
| WARN  | cảnh báo        |
| ERROR | lỗi             |

**Xây dựng hàm Logger**

```shell
#!/bin/bash

LOG_FILE="app.log"

# Hàm Logger
log() {
    local level="$1"
    shift
    local message="$@"
    local timestamp=$(date +'%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] [$level] $message" | tee -a "$LOG_FILE"
    echo "[$timestamp] [$level] $message" >> "$LOG_FILE" # chỉ ghi log vào file, không in ra màn hình
}

# Cách dùng
log "INFO" "Hệ thống đang khởi động..."
log "WARN" "Dung lượng đĩa sắp đầy."
log "ERROR" "Không thể kết nối tới Database!"
```

- Lệnh `tee -a` giúp bạn vừa in log ra màn hình (để theo dõi trực tiếp), vừa ghi nối tiếp vào file.

**Điều hướng toàn bộ Script vào Log bằng `exec`**

Logic:

```shell
stdout -> tee -> log file và terminal
stderr -> stdout
```

```shell
#!/bin/bash

LOG_FILE="system.log"

# Mở file descriptor để ghi log toàn bộ script
exec > >(tee -a "$LOG_FILE") 2>&1

echo "Lệnh này sẽ tự động được ghi vào log và hiện ra màn hình"
ls /thu_muc_khong_ton_tai # Lỗi cũng sẽ vào log
```

**Sử dụng lệnh `logger` (Ghi vào System Log)**

Trong Linux, lệnh `logger` cho phép gửi log trực tiếp vào hệ thống quản lý tập trung của OS (như `/var/log/syslog` hoặc `journald`).

```shell
# Logging với tag
logger -t MyScript "Đây là tin nhắn gửi vào hệ thống"
```

**Quản lý File Log (Log Rotation)**

File log chạy lâu ngày sẽ trở nên cực kỳ lớn, làm đầy ổ cứng. Có hai cách xử lý:
1. **Dùng công cụ hệ thống:** Cấu hình file trong `/etc/logrotate.d/`.
2. **Cách thủ công trong script:** Giới hạn kích thước file.

---
## Lock file

Trong automation script hoặc production Bash script, một vấn đề rất hay gặp là script bị chạy nhiều lần cùng lúc (ví dụ cron job chạy chồng lên nhau).  

Giải pháp phổ biến là dùng lock file để đảm bảo chỉ có 1 instance của script được chạy tại một thời điểm.

**Lock file là gì?**

Lock file là một file đặc biệt dùng để đánh dấu rằng một process đang chạy.

Ý tưởng: 

```
0. Bắt đầu script
1. kiểm tra lock file tồn tại?
2. nếu có → exit
3. nếu không → tạo lock file
4. chạy các task trong script
5. xóa lock
```

**Vấn đề khi không có lock**

1. Giả sử có 1 cron job chạy script mỗi 5 phút.
2. Nhưng script chạy 10 phút --> có ít nhất 2 script chạy đồng thời.
3. Hậu quả: file bị ghi trùng, CPU overload, DB conflict

**Ví dụ lock file đơn giản**

```shell
#!/bin/bash

LOCK_FILE="/tmp/myscript.lock"

if [ -f "$LOCK_FILE" ]; then
    echo "Script đang chạy!"
    exit 1
fi

touch "$LOCK_FILE"

echo "Script running..."

sleep 10 # giả lập thời gian chạy script

rm -f "$LOCK_FILE"
```

**Vấn đề race condition của ví dụ tạo lock file đơn giản trên**

Khi dùng lệnh kiểm tra `if [ -f "$LOCK_FILE" ]`. Nếu giữa lúc kiểm tra và lúc tạo file có một khoảng trống thời gian cực nhỏ. Nếu hai tiến trình cùng kiểm tra cùng lúc, cả hai đều thấy chưa có file và cùng nhảy vào chạy. Đây gọi là **Race Condition**.

**Cách 1:** Sử dụng `mkdir` (Atomic Operation)

```shell
#!/bin/bash

LOCKDIR="/tmp/myscript.lock"

# Thử tạo thư mục lock
if ! mkdir "$LOCKDIR" 2>/dev/null; then
    echo "Script đã đang chạy ở một nơi khác. Thoát."
    exit 1
fi

# Đảm bảo xóa thư mục khi script kết thúc hoặc bị ngắt
trap 'rmdir "$LOCKDIR"' EXIT

echo "Đang thực hiện công việc quan trọng..."
sleep 10
```

**Cách 2:** Sử dụng lệnh `flock`

- Cách dùng đơn giản 

```shell
flock -n /tmp/my.lock -c "/path/to/your/script.sh"
```

- Dùng trong script

```shell
#!/bin/bash

# FD 200 → lock file
exec 200>/var/lock/myscript.lock
if ! flock -n 200; then
    echo "Lỗi: Script này đã có một thực thể đang chạy."
    exit 1
fi

# Nội dung script bắt đầu từ đây
echo "Tôi là người duy nhất đang chạy!"
sleep 10
```

**Cách 3**: Ghi PID vào Lock file

```shell
LOCKFILE="/tmp/myscript.pid"

if [ -f "$LOCKFILE" ]; then
    PID=$(cat "$LOCKFILE")
    # Kiểm tra xem tiến trình đó có thực sự còn sống không
    if kill -0 "$PID" 2>/dev/null; then
        echo "Script đang chạy với PID $PID."
        exit 1
    fi
fi

# Ghi PID hiện tại vào file
echo $$ > "$LOCKFILE"
trap 'rm -f "$LOCKFILE"' EXIT
```

---
## Idempotency

Đảm bảo viết 1 script sao cho nếu ta chạy nó 1 lần hay 10 lần với cùng một đầu vào, kết quả cuối cùng vẫn không đổi và không gây lỗi hệ thống. Ví dụ:
- **Đừng làm:** `mkdir my_dir` (Sẽ lỗi nếu thư mục đã có).
- **Nên làm:** `mkdir -p my_dir` (Bỏ qua nếu đã tồn tại).
- **Kiểm tra trước khi làm:** Luôn kiểm tra sự tồn tại của file, quyền ghi trước khi thực hiện các lệnh quan trọng.
- Sử dụng `grep` để kiểm tra nội dung trước khi dùng `>>`

Tại sao Idempotency quan trọng trong production:
- **Khả năng tự phục hồi (Self-healing):** Nếu script đang chạy dòng 50 thì mất điện, có thể chạy lại cả script mà không sợ dòng 1 đến 49 tạo ra dữ liệu rác hoặc lỗi trùng lặp.
    
- **Tương thích với Automation:** Các công cụ như Ansible, Terraform đều hoạt động dựa trên nguyên lý Idempotency. Script sẽ phối hợp tốt với các công cụ này.
    
- **Giảm thiểu rủi ro:** Tránh được các lỗi như xóa nhầm file, ghi đè dữ liệu quan trọng hoặc làm treo dịch vụ do cấu hình lặp lại.

---
## Security trong Bash

**Ngăn chặn Command Injection**

- Nguy cơ: Giả sử ta có lệnh `ls $USER_INPUT`. Nếu người dùng nhập `; rm -rf /`, script sẽ thực hiện cả hai lệnh.
- Giải pháp: Luôn bao bọc biến trong dấu nháy kép `"$VAR"` và kiểm tra dữ liệu đầu vào.

**Quản lý thông tin nhạy cảm (Secrets)**

- Tuyệt đối không bao giờ hardcode mật khẩu, API key hoặc token vào trong script.
- **Tại sao?** Bất kỳ ai có quyền đọc file (hoặc nếu đẩy lên GitHub) đều sẽ thấy chúng.
- Giải pháp: 
	- Sử dụng biến môi trường (Environment Variables).
	- Sử dụng tệp cấu hình riêng với quyền hạn chặt chẽ (`chmod 600 config.env`).
	- Sử dụng lệnh `read -s` để nhận mật khẩu từ bàn phím mà không hiện ký tự ra màn hình.

**Tấn công chiếm quyền qua biến PATH (Path Hijacking)**

Nếu script của tâ gọi một lệnh như `ls` mà không ghi rõ đường dẫn, kẻ tấn công có thể tạo một file giả cũng tên là `ls` (chứa mã nguồn độc hại cho hệ thống) trong một thư mục khác và lừa script chạy nó với quyền cao hơn.

Giải pháp: Sử dụng đường dẫn tuyệt đối cho các lệnh quan trọng: `/usr/local/bin/my_tool` thay vì `my_tool`.
 
**Sử dụng File tạm an toàn**

Việc sử dụng các tên file tạm cố định như `/tmp/my_temp_file` dễ dẫn đến tấn công **Symlink Attack** (kẻ tấn công tạo một liên kết từ file đó tới một file hệ thống quan trọng, khi script của ta ghi vào file tạm, nó cũng sẽ ghi đè lên file hệ thống).

**Giải pháp:** Luôn sử dụng lệnh `mktemp` để tạo file với tên ngẫu nhiên và khó đoán.

```shell
tmpfile=$(mktemp /tmp/script.XXXXXX)
trap 'rm -f "$tmpfile"' EXIT
```

**Giới hạn quyền hạn (Least Privilege)**

- Không chạy script bằng Root nếu không cần thiết: Kiểm tra và từ chối nếu người dùng cố tình chạy bằng sudo khi không cần.
- Kiểm tra quyền sở hữu: Đảm bảo script chỉ có thể được chỉnh sửa bởi chủ sở hữu (`chmod 755` hoặc `700`).

**Không nên dùng `eval`**

- Command Injection
- Khó gỡ lỗi (Debugging)
- Hiệu suất kém

---
# Others

## Swap 

- **RAM** là bộ nhớ nhanh (volatile). Khi RAM đầy, hệ điều hành có thể **“đẩy”** một số vùng dữ liệu từ RAM lên **ổ cứng** (file swap hoặc swap partition) để giải phóng RAM cho tiến trình khác — đó gọi là **swap**.
    
- Swap giúp hệ thống không bị “out of memory” ngay lập tức, nhưng đọc/ghi từ ổ cứng chậm hơn RAM rất nhiều → **hiệu năng giảm mạnh** khi hệ thống phải truy cập swap.

```shell
# Kiểm tra swap:
swapon --show
free -h
cat /proc/swaps

# Tắt tạm thời:
sudo swapoff -a

# Tắt vĩnh viễn
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

---
## Dọn dẹp ổ đĩa khi dùng wsl

- Bước 1: Dọn dẹp bên trong Ubuntu

```shell
# Xóa các package không còn sử dụng
sudo apt autoremove --purge

# Xóa sạch các file cài đặt đã tải về trong cache
sudo apt clean

# Dọn dẹp log hệ thống (chỉ giữ lại 1 ngày gần nhất)
sudo journalctl --vacuum-time=1d
```

- Bước 2: Thu nhỏ file VHDX từ Windows (Quan trọng nhất)

1. Tắt hoàn toàn WSL: Mở PowerShell và gõ `wsl --shutdown`.

2. Mở công cụ **DiskPart** của Windows (gõ `diskpart` vào ô tìm kiếm Start).

3. Chạy các lệnh sau trong cửa sổ DiskPart:
    
    - `select vdisk file="C:\đường_dẫn_đến_file\ext4.vhdx"` (Bạn cần tìm file này, thường nằm trong `%LOCALAPPDATA%\Packages\...`).
        
    - `attach vdisk readonly`
        
    - `compact vdisk`
        
    - `detach vdisk`

---
## Cgroup

**Cgroup:** (Control groups) cho phép:
- Gom nhóm các tiến trình (processes) lại với nhau để quản lý, giới hạn và giám sát việc sử dụng tài nguyên hệ thống.
- Giới hạn tài nguyên như: CPU, RAM, băng thông mạng, I/O ổ đĩa.
- Ưu tiên tài nguyên giữa các nhóm process
- Theo dõi (monitor) mức sử dụng tài nguyên
- Cô lập (isolate) tài nguyên giữa các ứng dụng

👉 Hiểu đơn giản:

> **Cgroup = tạo "nhóm process" và áp luật tài nguyên lên nhóm đó**

Linux mặc định:
- Process nào cũng có thể dùng CPU/RAM “thoải mái”
- Không có giới hạn rõ ràng giữa các ứng dụng

➡️ Vấn đề:
- Một app bị lỗi → ăn hết RAM → crash toàn hệ thống
- Một service dùng 100% CPU → các service khác bị chậm

👉 Cgroup giải quyết bằng cách:
- Chia tài nguyên theo nhóm
- Giới hạn rõ ràng

**Kiến trúc cgroup:** gồm 3 thành phần chính:

1. **Hierarchy (cây phân cấp)**:

- cgroup được tổ chức theo cấu trúc cây (tree). 
- Mỗi node là một cgroup
- Có thể tạo các cgroup con kế thừa hoặc ghi đè các giới hạn từ cgroup cha.

```
/sys/fs/cgroup/
    ├── groupA/
    │     ├── process1
    │     └── process2
    └── groupB/
          └── process3
```

2. **Controller (subsystem):**

- Đây là các module thực hiện việc giới hạn và quản lý tài nguyên cụ thể.
- Một số controller quan trọng:

|**Bộ điều khiển**|**Chức năng chính**|
|---|---|
|**cpu**|Đảm bảo các nhóm tiến trình nhận được một phần tối thiểu thời gian CPU và không vượt quá mức cho phép.|
|**cpuset**|Chỉ định các tiến trình trong nhóm chỉ được chạy trên các lõi CPU (core) cụ thể.|
|**memory**|Giới hạn dung lượng RAM và Swap mà một nhóm tiến trình có thể tiêu thụ.|
|**blkio**|Giới hạn băng thông đọc/ghi (I/O) trên các thiết bị lưu trữ (ổ cứng, SSD).|
|**net_cls**|Gắn nhãn các gói tin mạng để kiểm soát lưu lượng (Traffic Control).|
|**pids**|Giới hạn số lượng tiến trình con được tạo ra để ngăn chặn "Fork Bomb".|
3. **Tasks / Processes**:

- Mỗi process (PID) có thể được gán vào cgroup
- Một process có thể thuộc nhiều cgroup (v1)

**Cách hoạt động:**

Tạo cgroup: `/sys/fs/cgroup/memory/my-app` 

Set giới hạn: `echo 500M > memory.limit_in_bytes`

Add process: `echo 1234 > tasks`

➡️ Process PID 1234 chỉ được dùng tối đa 500MB RAM

**Cgroup trong Docker:**

```shell
docker run -m 512m --cpus=1 nginx
```

**Cgroup trong Kubernetes:**

```shell
resources:
  limits:
    memory: "512Mi"
    cpu: "500m"
```

---
# Mistakes – Lỗi thường gặp

- Vấn đề
    
- Lệnh sai, vị trí bắt nguồn của lỗi
    
- Cách fix
    
- Bài học
