# Tổng quan

**Ansible là gì?**
- Công cụ tự động hoá mã nguồn mở, do Red Hat bảo trợ, viết bằng Python
- Dùng cho: quản lý cấu hình, triển khai ứng dụng, cài đặt hệ thống, điều phối tác vụ
- Mô tả trạng thái mong muốn (desire state) bằng **YAML** → Ansible đưa hệ thống về đúng trạng thái đó
- Hai gói cài đặt: `ansible-core` (engine + `ansible.builtin`) và `ansible` (core + bộ collections cộng đồng)

**Đặc điểm Ansible:**
- **Agentless:** không cài agent trên máy đích, chỉ cần trên máy đích có SSH + Python hoặc WinRM/SSH (Windows)
- **Push-based:** control node chủ động đẩy lệnh xuống, không cần máy đích kéo về
- **Idempotent:** chạy 1 lần hay 100 lần kết quả như nhau, chỉ thay đổi khi cần
- **Declarative + Procedural:** khai báo trạng thái, nhưng task chạy **tuần tự từ trên xuống**
- **Dễ đọc:** YAML thân thiện, người mới đọc playbook vẫn hiểu được ý đồ

**Kiến trúc tổng quan:**
- **Control node:** máy cài Ansible, nơi chạy lệnh (laptop, jump host, CI runner) — không hỗ trợ Windows làm control node
- **Managed node (host):** các server/thiết bị được Ansible quản lý.
- **Inventory:** danh sách host + nhóm + biến kết nối
- **Playbook:** file YAML mô tả chuỗi công việc cần làm trên nhóm host

![[Pasted image 20261007150018.png]]

**Workflow cơ bản:**
- **B1:** Đọc `ansible.cfg`, inventory, biến → xác định danh sách host đích
- **B2:** Mở kết nối SSH song song tới các host (số lượng song song = `forks`, mặc định 5)
- **B3:** (Mặc định) chạy module `setup` để thu thập **facts** của host
- **B4:** Render biến/Jinja2 trên control node → đóng gói module Python + tham số
- **B5:** Copy module sang thư mục tạm trên host → thực thi bằng Python của host
- **B6:** Module trả về JSON (`changed`, `failed`, `msg`...) → xoá file tạm
- **B7:** Control node ghi nhận kết quả, kích hoạt handler nếu có `changed`, chuyển task tiếp
- **Lưu ý:** mặc định task N phải xong trên **tất cả** host mới chuyển sang task N+1 (strategy `linear`)

**Tại sao dùng Ansible?**
Vấn đề khi KHÔNG dùng (làm tay / shell script):
- SSH vào từng máy gõ lệnh → chậm, dễ sót, không lặp lại được chính xác
- Cấu hình giữa các server lệch nhau dần (**configuration drift**) → lỗi "chạy máy A được, máy B không"
- Shell script không idempotent: chạy lại dễ gây lỗi (tạo user trùng, append config 2 lần)
- Không có lịch sử thay đổi, không review được, phụ thuộc vào "người biết việc"
- Onboard server mới mất hàng giờ/ngày, khôi phục sau sự cố chậm

**Ansible giải quyết được gì**
- **Infrastructure as Code:** cấu hình lưu Git → review, rollback, audit được
- **Nhất quán:** 1 playbook áp cho 1 hay 1000 máy đều giống nhau
- **Tốc độ:** dựng server mới, patch hàng loạt trong vài phút
- **Giảm lỗi con người:** loại bỏ thao tác tay lặp lại
- **Tài liệu sống:** playbook chính là tài liệu mô tả hệ thống
- **Chi phí khởi đầu thấp:** không cần server trung tâm, không cài agent

**Khi nên dùng**
- Quản lý cấu hình OS, package, service, user trên nhiều server Linux
- Triển khai ứng dụng lên VM/bare-metal, rolling update có kiểm soát
- Tác vụ vận hành định kỳ: patch, rotate cert, backup, thu thập thông tin
- Bootstrap môi trường: cài Docker, dựng cụm Kubernetes, cấu hình monitoring agent
- Tự động hoá thiết bị mạng (Cisco, Juniper, Arista...) qua collection chuyên biệt
- Kết hợp sau Terraform: Terraform tạo hạ tầng → Ansible cấu hình bên trong

**Khi không nên dùng:**
- **Tạo/quản lý vòng đời hạ tầng cloud** (VPC, VM, LB) → Terraform/OpenTofu phù hợp hơn nhờ state
- **Điều phối container** (scale, self-healing) → dùng Kubernetes, không dùng Ansible thay
- **Cần tự động sửa drift liên tục theo thời gian thực** → hệ thống agent-based (Puppet) hoặc GitOps
- **Image bất biến (immutable)** → dùng Packer/Dockerfile để build; Ansible chỉ làm bước provision bên trong
- Tác vụ chạy 1 lần trên 1 máy, rất đơn giản → viết playbook có thể tốn công hơn làm tay
- Quy mô hàng chục nghìn node cần phản hồi tức thì → cân nhắc kiến trúc pull/agent hoặc AAP

**Use case thực tế phổ biến**:

1. **Chuẩn hoá server mới (baseline / bootstrap)**
- Tạo user admin, đẩy SSH public key, cấu hình sudoers
- Cài package cơ bản, set timezone, NTP/chrony, hostname, `/etc/hosts`
- Cấu hình firewall (ufw/firewalld), tắt login root, đổi port SSH

2. **Security hardening**:
- Áp chuẩn CIS benchmark: sysctl, auditd, quyền file, password policy
- Cài và cấu hình fail2ban, SELinux/AppArmor
- Kiểm tra tuân thủ định kỳ bằng `--check --diff` (không thay đổi hệ thống)

3. **Triển khai ứng dụng (deployment):**
- Pull code/artifact → render config từ template → restart service qua handler
- **Rolling update** với `serial` để không downtime; rút node khỏi LB trước khi deploy
- Rollback bằng cách deploy lại version trước (biến `app_version`)

4. **Patch & bảo trì hàng loạt:**
- Update OS theo từng đợt (`serial: "20%"`), reboot có kiểm soát bằng module `reboot`
- Kiểm tra dung lượng disk, dọn log cũ, rotate certificate

5. **Quản lý user & quyền truy cập**:
- Thêm/xoá user khi nhân sự vào/ra dự án trên toàn bộ server
- Đồng bộ `authorized_keys`, thu hồi key cũ

6. **Middleware & nền tảng**:
- Cài Docker/containerd, Nginx, PostgreSQL, Redis, Kafka... bằng roles tái sử dụng
- Dựng cụm Kubernetes (ví dụ: Kubespray là tập playbook Ansible)
- Cài agent monitoring/logging: node_exporter, Filebeat, Zabbix agent

7. **Vận hành ad-hoc (sự cố)**:
- Kiểm tra nhanh uptime, disk, service status trên toàn bộ fleet bằng 1 lệnh
- Restart service hàng loạt, thu thập log về control node (`fetch`)

8. **Tích hợp CI/CD:**
- Chạy playbook từ GitLab CI/GitHub Actions/Jenkins sau khi build xong
- Pipeline chuẩn: lint → syntax-check → check mode → apply

---
# Các khái niệm quan trọng

**Nhóm "đối tượng"**
- **Host:** 1 máy đích, định danh bằng tên trong inventory (`inventory_hostname`)
- **Group:** nhóm host (web, db...); có sẵn 2 nhóm ngầm định `all` và `ungrouped`
- **Inventory:** nguồn khai báo danh sách host/group/biến — định dạng tĩnh (INI/YAML) hoặc động (plugin cloud)

**Nhóm "công việc"**
- **Module:** là đơn vị thực thi một công việc cụ thể, trả về JSON (ví dụ: cài package, copy file, restart service...)
- **Task:** một hành động đơn lẻ cụ thể được cấu hình bằng cách gọi một **Module** cùng các tham số tương ứng.
- **Play:** ánh xạ 1 nhóm host với một danh sách task
- **Playbook:** file YAML mô tả chuỗi công việc cần làm trên nhóm host, chứa 1 hoặc nhiều play, chạy tuần tự
- **Handler:** là 1 task đặc biệt chỉ được chạy khi được một task khác gọi (`notify`) và Task đó thực sự gây ra sự thay đổi (`changed: true`).
- **Role:** Là cơ chế đóng gói và chuẩn hóa cấu trúc thư mục của Ansible để tái sử dụng code. Thay vì viết toàn bộ biến, handler, task, template vào một file Playbook dài hàng nghìn dòng, Role chia nhỏ chúng theo quy ước thư mục chuẩn. Ví dụ: Playbook có quá nhiều task -> dài và khó quản lý --> gom toàn bộ logic liên quan đến 1 đối tượng (vd: Nginx) thành một Role --> chỉ cần gọi role đó thay vì liệt kê quá nhiều task.
- **Plugins:** thành phần mở rộng tính năng cốt lõi cho Ansible (connection, inventory, lookup, filter, callback, become)
- **Collection:** Là một package được đóng gói và chứa nhiều loại Ansible content có liên quan (Module, Roles, Plugin, Playbook). Ví dụ `community.docker`, `cisco.ios`, `amazone.aws`
- **FQCN:** Là tên định danh đầy đủ, chuẩn xác và duy nhất của một thành phần (Module, Plugin, Role) trong hệ sinh thái Collection. Cấu trúc: `<namespace>.<collection>.<module_name>`
- **Template:** là template mẫu -> thay thế các biến và xử lý logic (vòng lặp for, rẽ nhánh if/else) -> sinh ra một file config hoàn chỉnh (`.conf`, `.ini`, `.xml`), sử dụng cú pháp Jinja2 (.j2).

**Nhóm "dữ liệu"**
- **Variables:** chứa giá trị có thể thay đổi tùy theo môi trường/host/nhóm
- **Facts:** thông tin tự thu thập từ host đích (managed node) (OS, IP, CPU, RAM...) nằm trong `ansible_facts`
- **Magic variables:** biến do Ansible cung cấp: `hostvars`, `groups`, `group_names`, `inventory_hostname`
- **Register:** lưu kết quả trả về từ task vào biến để dùng cho task sau
- **Jinja2:** ngôn ngữ template dùng trong `{{ }}` và file `.j2`
- **Vault:** mã hoá dữ liệu nhạy cảm (như mật khẩu, SSH key, token API, chứng chỉ SSL) bằng thuật toán mã hóa AES-256 thay vì lưu dưới dạng văn bản thuần (plaintext) trong Git hoặc máy chủ.

**Nhóm "hành vi thực thi"**:
- **Idempotency:** chỉ thay đổi khi trạng thái hiện tại khác trạng thái mong muốn
- **Become:** leo quyền (sudo/su) — thay cho `sudo:` cũ
- **Check mode (`--check`):** chạy thử, báo sẽ thay đổi gì mà không thay đổi thật
- **Diff mode (`--diff`):** hiển thị khác biệt nội dung file trước/sau
- **Tags:** gắn nhãn để chạy/bỏ qua 1 phần playbook
- **Forks:** số host xử lý song song
- **Serial:** chia host thành từng đợt (batch) — nền tảng của rolling update
- **Strategy:** cách điều phối task giữa host (`linear` mặc định, `free`)
- **Delegation:** chạy task trên máy khác với host hiện tại (`delegate_to`)

---
# Cấu trúc chi tiết các thành phần

## Cấu trúc thư mục project 

```text
ansible-project/
├── ansible.cfg                 # cấu hình project
├── requirements.yml            # khai báo các dependencies bên ngoài mà project Ansible cần, chủ yếu là Roles và Collections
├── site.yml                    # playbook tổng, import các playbook con (web.yml, db.yml)
│
├── inventories/
│   ├── production/
│   │   ├── hosts.yml           # danh sách host
│   │   ├── group_vars/
│   │   │   ├── all/vars.yml    # biến chung
│   │   │   ├── all/vault.yml   # biến bí mật (mã hoá)
│   │   │   └── web.yml         # biến nhóm web
│   │   │   └── db.yml          # biến nhóm db
│   │   └── host_vars/
│   │       └── web01.yml       # biến riêng 1 host
│   │       └── db01.yml        # biến riêng 1 host
│   └── staging/                # cấu trúc tương tự production
│
├── playbooks/
│   ├── web.yml
│   └── db.yml
│
├── roles/
│   ├── common/
│   └── nginx/
│   └── haproxy/
│
└── collections/                # (tuỳ chọn) collections cài local
    └── ansible_collections/
```

---
## ansible.cfg

- `ansible.cfg` - project-level configuration
- **Thứ tự tìm file này (ưu tiên cao → thấp):** biến môi trường `$ANSIBLE_CONFIG` → `./ansible.cfg` (cùng cấp với thư mục làm việc hiện tại) → `~/.ansible.cfg` → `/etc/ansible/ansible.cfg`
- Chỉ **1 file** được dùng (file được tìm thấy đầu tiên), không gộp các file config lại.
- Lệnh kiểm tra xem file `ansible.cfg` nào mà Ansible đang sử dụng: `ansible --version` --> chú ý tới dòng `config file = <...>`
- **Lưu ý quan trọng:** Ansible sẽ cố tình bỏ qua file `./ansible.cfg` (nằm ở root của Ansible project directory) nếu thư mục dự án Ansible (chứa file `ansible.cfg` đó) có quyền **ghi** cho **other** (`chmod o+w ./ansible`) --> Ansible sẽ chuyển sang sài file `ansible.cfg` khác (theo thứ tự độ ưu tiên) --> Để giải quyết: `chmod o-w ./ansible`

```ini title:ansible.cfg
# =============================================================
# ansible.cfg - project-level configuration
# Ansible reads the FIRST file found: $ANSIBLE_CONFIG -> ./ansible.cfg
#   -> ~/.ansible.cfg -> /etc/ansible/ansible.cfg
# Full reference: ansible-config init --disabled -t all
# =============================================================

[defaults]
# --- Paths -----------------------------------------------------
inventory          = inventories/staging/hosts.yml   ; default env = staging (safe)
roles_path         = roles:~/.ansible/roles
collections_path   = collections:~/.ansible/collections
log_path           = ./ansible.log

# --- Connection ------------------------------------------------
remote_user        = ansible
private_key_file   = ~/.ssh/id_ed25519
host_key_checking  = False          ; set True in strict environments, set False in Lab
timeout            = 30
forks              = 20             ; parallel hosts

# --- Vault -----------------------------------------------------
; vault_password_file = ~/.ansible/vault_pass.txt    ; never commit this file
; vault_identity_list = staging@~/.vault_staging, prod@~/.vault_prod

# --- Facts -----------------------------------------------------
gathering              = smart
fact_caching           = jsonfile
fact_caching_connection = .facts_cache
fact_caching_timeout   = 86400

# --- Output ----------------------------------------------------
stdout_callback        = default
result_format          = yaml       ; readable task output (ansible-core 2.13+)
callback_result_format = yaml
callbacks_enabled      = profile_tasks, timer
display_skipped_hosts  = False
display_ok_hosts       = True
retry_files_enabled    = False
interpreter_python     = auto_silent
deprecation_warnings   = True

[privilege_escalation]
become          = False             ; enable per play/task with become: true
become_method   = sudo
become_user     = root
become_ask_pass = False

[ssh_connection]
pipelining      = True              ; big speed-up; needs no 'requiretty' in sudoers
ssh_args        = -o ControlMaster=auto -o ControlPersist=60s -o ServerAliveInterval=30
control_path_dir = ~/.ansible/cp

[persistent_connection]
connect_timeout = 30
command_timeout = 30

[inventory]
enable_plugins  = host_list, yaml, ini, auto, script
```

---
## Inventory

Định dạng INI (gọn, hay gặp trong tài liệu cũ và lab)

```ini
[web]
web01 ansible_host=10.0.0.11
web02 ansible_host=10.0.0.12

[db]
db01 ansible_host=10.0.0.21 ansible_port=2222

[app:children]
webservers
dbservers

[all:children]
web
db
```

Định dạng YAML (khuyên dùng cho project thật)

```yml
all:
  children:
    web:
      hosts:
        web01: { ansible_host: 10.0.0.11 }
        web02: { ansible_host: 10.0.0.12 }
    db:
      hosts:
        db01:
          ansible_host: 10.0.0.21
          ansible_port: 2222
          
    # Group of groups
    app:
      children:
        webservers:
        dbservers:
```

**Lưu ý:** Không nên khai báo biến bên trong file `hosts.yml`, nên tách và khai báo biến bên trong thư mục và file riêng (ví dụ: `group_vars/`, `host_vars/`)

Nếu vẫn muốn khai báo biến trong file `hosts.yml`:

**a. Host-level vars (inline, per-host)**:

```yml
all:
  hosts:
    web1:
      ansible_host: 192.168.1.10
      http_port: 8080 # variable
```

**b. Group-level vars (`vars:` under a group):**

```yml
all:
  children:
    webservers:
      hosts:
        web1:
        web2:
      vars: # variable
        http_port: 80 
```

**c. Global vars (`all.vars`):**

```yml
all:
  vars: # variable
    ansible_user: deploy
    timezone: Asia/Saigon
  children:
    webservers:
      hosts:
        web1:
```

**d. Độ ưu tiên (giảm dần):** `Host-level vars` > `Group-level vars` > `Global vars`

1. **Các built-in structure keywords trong `hosts.yml`**:

- `all` — implicit top-level group containing every host
- `ungrouped` — implicit group for hosts not in any other group
- `children` — introduces nested subgroups
- `hosts` — introduces a list of hosts
- `vars` — introduces variables for a group/host

2. **Các biến `built-in connection` có sẵn trong `hosts.yml`, `group_vars/` hoặc `host_vars/`**:

| Variable                       | Ý nghĩa                              | Ví dụ                         |
| ------------------------------ | ------------------------------------ | ----------------------------- |
| `ansible_host`                 | IP/hostname dùng để kết nối          | `192.168.10.11`               |
| `ansible_port`                 | SSH port                             | `22`                          |
| `ansible_user`                 | SSH username                         | `ansible`                     |
| `ansible_password`             | SSH password                         | Password                      |
| `ansible_connection`           | Connection plugin                    | `ssh`, `local`                |
| `ansible_ssh_private_key_file` | SSH private key                      | `~/.ssh/id_ed25519`           |
| `ansible_ssh_common_args`      | SSH arguments chung                  | `-o ProxyJump=...`            |
| `ansible_ssh_extra_args`       | SSH arguments bổ sung                | `-o StrictHostKeyChecking=no` |
| `ansible_python_interpreter`   | Python interpreter trên managed node | `/usr/bin/python3`            |
| `ansible_become`               | Bật privilege escalation             | `true`                        |
| `ansible_become_method`        | Phương thức escalation               | `sudo`                        |
| `ansible_become_user`          | User sau khi escalation              | `root`                        |
| `ansible_become_password`      | Password cho become                  | Password                      |
| `ansible_shell_type`           | Loại shell                           | `sh`, `powershell`            |
| `ansible_shell_executable`     | Đường dẫn shell executable           | `/bin/bash`                   |

3. **“Magic variables” (built-in, read-only, auto-populated)**

These are reserved variable names Ansible fills in for you — don’t overwrite them:

- `inventory_hostname` — the name of the current host as defined in inventory
- `inventory_hostname_short` — same, but without domain suffix
- `inventory_dir` / `inventory_file` — path to the inventory source
- `groups` — dict of all groups and the hosts in each
- `group_names` — list of groups the current host belongs to
- `hostvars` — dict of variables for all hosts
- `play_hosts` — hosts in the current play
- `ansible_play_batch` / `ansible_play_hosts_all` — batching info
- `ansible_version` — the Ansible version running

4. **Everything else is user-defined:**
- Group names (`web`, `db`, etc.)
- Host names/IPs (`web01`, `web02`, ...)
- Custom variable names

**Pattern chọn host, thường được sử dụng trong:**
- `hosts:` trong Playbook.
- `--limit` khi chạy `ansible-playbook`.
- Các lệnh Ad-hoc như `ansible`.

| Host Pattern | Ý nghĩa                                 |
| ------------ | --------------------------------------- |
| `all`        | Tất cả hosts trong inventory            |
| `*`          | Tất cả hosts                            |
| `fw01`       | Host có tên `fw01`                      |
| `router`     | Tất cả hosts thuộc group `router`       |
| `web:db`     | Hosts thuộc `web` hoặc `db`             |
| `web:&all`   | Hosts vừa thuộc `web` vừa thuộc `all`   |
| `all:!db`    | Tất cả hosts ngoại trừ group `db`       |
| `web[0]`     | Host đầu tiên trong group `web`         |
| `web[0:1]`   | Host từ index 0 đến 1 trong group `web` |

---
## Playbook

**Cấu trúc 1 playbook:**

```yaml
---
- name: Cấu hình web server          # PLAY 1
  hosts: web                         # nhóm host đích
  become: true                       # leo quyền cho cả play
  gather_facts: true                 # thu thập facts (mặc định true)
  
  vars:
    nginx_port: 80
  vars_files:
    - vars/common.yml

  pre_tasks:                         # chạy trước roles
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

  roles:
    - common

  tasks:                             # chạy sau roles
    - name: Cài nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Deploy file cấu hình
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        mode: "0644"
        validate: nginx -t -c %s     # kiểm tra cú pháp trước khi ghi đè
      notify: Reload nginx

  post_tasks:                        # chạy sau tasks
    - name: Kiểm tra HTTP
      ansible.builtin.uri:
        url: "http://localhost:{{ nginx_port }}"
        status_code: 200

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded

- name: Cấu hình database            # PLAY 2
  hosts: db
  become: true
  roles:
    - postgresql
```

**Cấu trúc playbook tổng (import các playbook con):**

```yml title: site.yml
---
- name: Apply common baseline
  ansible.builtin.import_playbook: playbooks/common.yml

- name: Configure web servers
  ansible.builtin.import_playbook: playbooks/webservers.yml

- name: Configure database servers
  ansible.builtin.import_playbook: playbooks/dbservers.yml
```

---
### Cấu trúc Play

**Thứ tự thực thi trong 1 play:**
- `gather_facts` → `pre_tasks` → handlers (của pre_tasks) → `roles` → `tasks` → handlers → `post_tasks` → handlers
- Handler mặc định chạy **cuối mỗi section**, chỉ 1 lần dù được notify nhiều lần

| Thành phần            | Chức năng                                         |
| --------------------- | ------------------------------------------------- |
| `name`                | Đặt tên cho Play                                  |
| `hosts`               | Xác định nhóm managed nodes                       |
| `become`              | Bật/Tắt privilege escalation                      |
| `become_user`         | User dùng sau khi escalation                      |
| `become_method`       | Phương thức escalation, thường là `sudo`          |
| `gather_facts`        | Thu thập thông tin từ các host đích               |
| `vars`                | Khai báo biến                                     |
| `vars_files`          | Import file chứa variables                        |
| `environment`         | Khai báo environment variables                    |
| `remote_user`         | User SSH kết nối đến managed node                 |
| `connection`          | Kiểu kết nối, thường là `ssh`                     |
| `serial`              | Chia managed nodes thành từng batch để thực thi   |
| `max_fail_percentage` | Tỷ lệ lỗi tối đa trước khi dừng Play              |
| `any_errors_fatal`    | Dừng toàn bộ Playbook khi xảy ra lỗi nghiêm trọng |

**Phân biệt hai khái niệm quan trọng:**
- `remote_user`: User dùng để SSH vào managed node.
- `become_user`: User mà Ansible chuyển sang sau khi kết nối.

Ví dụ: SSH bằng `ubuntu`, sau đó sử dụng `sudo` để thực hiện task dưới quyền `root`.

---
### Cấu trúc Tasks

| Thành phần      | Chức năng                                                  |
| --------------- | ---------------------------------------------------------- |
| `name`          | Tên task                                                   |
| `module`        | Module thực hiện công việc                                 |
| `become`        | Bật/Tắt privilege escalation cho task                      |
| `become_user`   | User dùng sau khi escalation                               |
| `when`          | Điều kiện thực thi task                                    |
| `register`      | Lưu kết quả thực thi từ task vào variable                  |
| `notify`        | Gọi handler khi task có thay đổi (`changed`)               |
| `tags`          | Gắn nhãn cho task                                          |
| `loop`          | Lặp qua danh sách phần tử                                  |
| `failed_when`   | Định nghĩa điều kiện xác định task thất bại (`failed`)     |
| `changed_when`  | Định nghĩa điều kiện xác định task có thay đổi (`changed`) |
| `ignore_errors` | Tiếp tục chạy khi task thất bại (hạn chế dùng)             |
| `delegate_to`   | Thực thi task trên node khác                               |
| `run_once`      | Chỉ thực thi task một lần trong Play                       |
| `block`         | Gom nhiều task thành một nhóm                              |
| `rescue`        | Xử lý lỗi khi block thất bại                               |
| `always`        | Luôn thực thi sau block, dù thành công hay thất bại        |

---
## Variables

**Nơi khai báo biến:**

| STT | Vị trí                | Cách khai báo                                                         | Phạm vi                          |
| --- | --------------------- | --------------------------------------------------------------------- | -------------------------------- |
| 1   | Playbook              | `vars`                                                                | Trong Play                       |
| 2   | Playbook              | `vars_files`                                                          | Trong Play                       |
| 3   | Task                  | `vars`                                                                | Trong Task                       |
| 4   | `group_vars/all/`     | File YAML                                                             | Global inventory                 |
| 5   | `group_vars/<group>/` | File YAML                                                             | Theo group                       |
| 6   | `host_vars/<host>/`   | File YAML                                                             | Theo host                        |
| 7   | Role                  | `defaults/main.yml`                                                   | Trong Role                       |
| 8   | Role                  | `vars/main.yml`                                                       | Trong Role                       |
| 9   | Role                  | `vars` khi gọi Role trong playbook                                    | Theo lần gọi Role trong Playbook |
| 10  | Extra Variables       | `-e` / `--extra-vars`: truyền biến trực tiếp từ CLI khi chạy playbook | Toàn bộ lần chạy                 |
| 11  | Runtime               | `register`: Lưu kết quả trả về từ một task.                           | Trong phạm vi thực thi liên quan |
| 12  | Runtime               | `set_fact`                                                            | Theo host                        |
| 13  | Runtime               | Facts: Được Ansible thu thập thông qua `gather_facts`                 | Theo host                        |

**Thứ tự ưu tiên rút gọn (thấp → cao):**

| Độ ưu tiên | Nguồn khai báo                                       |
| ---------- | ---------------------------------------------------- |
| 1          | Role defaults (`defaults/main.yml`)                  |
| 2          | Global inventory (`group_vars/all/`)                 |
| 3          | Inventory group variables (`group_vars/<group>/`)    |
| 4          | Inventory host variables (`host_vars/<group>/`)      |
| 5          | Play `vars_files`                                    |
| 6          | Play `vars`                                          |
| 7          | Role `vars/main.yml`                                 |
| 8          | Task `vars`                                          |
| 9          | `set_fact`                                           |
| 10         | Role parameters (`vars` khi gọi Role trong playbook) |
| 11         | Include parameters                                   |
| 12         | Extra variables (`-e`)                               |

---
## Vault

1. **Separate vault file per group (most common pattern)**

```
group_vars/
├── webservers/
│   ├── vars.yml          # plain variables
│   └── vault.yml         # encrypted variables
└── dbservers/
    ├── vars.yml
    └── vault.yml
```

In plain variable file:

```yml title:vars.yml
db_user: appuser
```

In vault file (created with `ansible-vault create group_vars/dbservers/vault.yml`):

```yml title:vault.yml
db_password: supersecret123
```

Then in `vars.yml`, you reference the vaulted var by convention (commonly prefixed `vault_`):

```yml title:vars.yml
db_user: appuser
db_password: "{{ vault_db_password }}"
```

2. **Separate vault file per host**

File is created with `ansible-vault create host_vars/db01/vault.yml`

```
host_vars/
└── db1/
    ├── vars.yml
    └── vault.yml
```

3. **Inline vault-encrypted single values (`!vault`)**

You can encrypt just **one value** and drop it inline in an otherwise plain YAML file, using `ansible-vault encrypt_string`:

```bash
ansible-vault encrypt_string 'supersecret123' --name 'db_password'
```

This outputs something like on terminal:

```shell
db_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          66386439653236336462...
```

Then you paste that directly into `group_vars/dbservers.yml`, `host_vars/db1.yml`, or even inline in a playbook — no separate vault file needed. Good for one or two secrets mixed among plain vars.

4. **A fully-encrypted file**

Any inventory-related YAML file can be encrypted in its entirety. Normally, we will encrypt file `group_vars/all/vault.yml` for all hosts/groups in inventory:

```yml
ansible-vault encrypt group_vars/all/vault.yml
```

---
## Roles & Collection

**Cấu trúc thư mục roles**

```text
roles/nginx/
├── defaults/main.yml        # biến mặc định (ưu tiên thấp, cho người dùng ghi đè)
├── vars/main.yml            # biến nội bộ (ưu tiên cao, hằng số)
├── tasks/main.yml           # task chính (entry point)
├── handlers/main.yml        # handlers
├── templates/               # file .j2 cho module template
├── files/                   # file tĩnh cho copy/script lên server
├── meta/main.yml            # metadata, dependencies
├── meta/argument_specs.yml  # (tuỳ chọn) validate biến đầu vào, Metadata và dependencies của role
├── tests/                   # playbook test (optional)
└── README.md
```

- Tạo khung cấu trúc thư mục cho role: `ansible-galaxy role init roles/nginx`
- Chỉ tạo thư mục cần dùng, không bắt buộc đủ hết
- `templates/` và `files/` được tự tìm theo đường dẫn tương đối, không cần ghi full path
- Đặt tên biến có **tiền tố tên role** (`nginx_port`, `nginx_user`) để tránh xung đột

**3 cách gọi role**:
- `roles:` ở cấp play — cách cổ điển, chạy trước `tasks`
- `ansible.builtin.import_role` — **static**, xử lý lúc parse; tags/when áp cho mọi task bên trong
- `ansible.builtin.include_role` — **dynamic**, xử lý lúc chạy; dùng được với `loop`, `when` theo runtime

**Import vs Include (áp dụng cho task, playbook, role)**:
- `import_*` (static): lỗi phát hiện sớm, `--list-tasks` thấy được, không dùng loop được
- `include_*` (dynamic): linh hoạt theo điều kiện runtime, nhưng tags/`--list-tasks` khó kiểm soát hơn
- `import_playbook` — gộp playbook ở cấp cao nhất (dùng trong `site.yml`)
- `include_tasks` / `import_tasks` — chia nhỏ file task
- **Không dùng** `include:` trần — đã bị loại bỏ

**Collection:**
- Collection = namespace chứa modules/plugins/roles, cài từ Ansible Galaxy hoặc Automation Hub
- Collection hay dùng: `ansible.posix`, `community.general`, `community.docker`, `community.mysql`, `community.postgresql`, `kubernetes.core`, `amazon.aws`

**Luôn khai báo dependencies trong `requirements.yml` và pin version**

```yaml title:requirements.yml
---
# Install everything:      ansible-galaxy install -r requirements.yml
# Collections/Roles only:  ansible-galaxy [collection/role] install -r requirements.yml
collections:
  - name: community.general
    version: ">=8.0.0"
  - name: ansible.posix
    version: ">=1.5.0"
  # From Git:
  # - name: https://github.com/myorg/ansible-collection-infra.git
  #   type: git
  #   version: main

roles:
  - name: geerlingguy.docker
    version: "7.4.1"
  # From Git:
  # - src: https://github.com/myorg/ansible-role-foo.git
  #   scm: git
  #   version: main
  #   name: foo
```

---
# CHEATSHEET commands

## Ad-hoc commands

**Overview**: Execute one-time tasks directly on managed nodes without creating a playbook.

**Command structure:**

```shell
ansible <HOST_PATTERN> -i <INVENTORY> -m <MODULE> -a "<MODULE_ARGUMENTS>" [OPTIONS]
```

| Option    | Description                          |
| --------- | ------------------------------------ |
| `-i`      | Specify inventory file               |
| `-m`      | Specify Ansible module               |
| `-a`      | Specify module arguments             |
| `-b`      | Enable privilege escalation (become) |
| `-K`      | Prompt for become password           |
| `-u`      | Specify remote SSH user              |
| `-k`      | Prompt for SSH password              |
| `-f`      | Set number of parallel forks         |
| `-l`      | Limit execution to specific hosts    |
| `-o`      | Display output in one line           |
| `-v`      | Increase output verbosity            |
| `--check` | Perform a dry run where supported    |
| `--diff`  | Show file changes where supported    |

**Commands:**

```shell
# Test connectivity to all managed nodes
ansible all -i inventory.ini -m ping

# Test connectivity to webserver group
ansible webservers -i inventory.ini -m ping

# Execute a shell command on all nodes
ansible all -i inventory.ini -m command -a "uptime"

# Execute a shell command with shell features
ansible all -i inventory.ini -m shell -a "df -h"

# Check memory usage
ansible all -i inventory.ini -m command -a "free -h"

# Create an empty file on all nodes
ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=touch"

# Create a directory
ansible all -i inventory.ini -m file -a "path=/opt/app state=directory mode=0755" -b

# Install Nginx on all webservers
ansible webservers -i inventory.ini -m apt -a "name=nginx state=present update_cache=yes" -b

# Start and enable Nginx
ansible webservers -i inventory.ini -m service -a "name=nginx state=started enabled=yes" -b

# Execute only on web01
ansible all -i inventory.ini -m ping -l web01

# Execute with a specific SSH user
ansible all -i inventory.ini -m ping -u ubuntu

# Execute with privilege escalation
ansible all -i inventory.ini -m command -a "whoami" -b

# Execute with more parallel processes
ansible all -i inventory.ini -m ping -f 20

# Perform a dry run
ansible all -i inventory.ini -m apt -a "name=nginx state=present" -b --check
```

| Module    | Purpose                            | Characteristics                                         |
| --------- | ---------------------------------- | ------------------------------------------------------- |
| `command` | Execute commands                   | Does not support shell operators, pipes, or redirection |
| `shell`   | Execute shell commands             | Supports pipes, redirection, variables, etc.            |
| `raw`     | Execute commands directly over SSH | Does not require Python on the remote host              |

---
## Playbook Execution

**Overview**: Execute YAML playbooks to automate multiple tasks across managed nodes.

**Command structure:**

```bash
ansible-playbook <PLAYBOOK.yml> [OPTIONS]
```

| Option            | Description                        |
| ----------------- | ---------------------------------- |
| `-i`              | Specify inventory file             |
| `-l`              | Limit execution to specific hosts  |
| `-e`              | Pass extra variables               |
| `-u`              | Specify remote SSH user            |
| `-b`              | Enable privilege escalation        |
| `-K`              | Prompt for become password         |
| `-k`              | Prompt for SSH password            |
| `-f`              | Set number of parallel forks       |
| `-C` / `--check`  | Check mode (dry run)               |
| `-D` / `--diff`   | Show differences                   |
| `-v`              | Verbose output                     |
| `--syntax-check`  | Validate playbook syntax           |
| `--list-hosts`    | List targeted hosts                |
| `--list-tasks`    | List tasks without executing       |
| `--list-tags`     | List available tags                |
| `--start-at-task` | Start execution at a specific task |
| `--step`          | Confirm each task interactively    |
| `-t` / `--tags`   | Execute tasks with specified tags  |
| `--skip-tags`     | Skip tasks with specified tags     |
| `--forks`         | Set parallel execution limit       |

**Commands:**

```shell
# Execute a playbook
ansible-playbook -i inventory.ini site.yml

# Execute with privilege escalation
ansible-playbook -i inventory.ini site.yml -b

# Execute with become password prompt
ansible-playbook -i inventory.ini site.yml -b -K

# Execute on specific hosts
ansible-playbook -i inventory.ini site.yml -l webservers

# Pass variables from CLI
ansible-playbook -i inventory.ini site.yml -e "package_name=nginx"

# Pass multiple variables
ansible-playbook -i inventory.ini site.yml -e '{"package_name":"nginx","service_state":"started"}'

# Pass extra vars from a file
ansible-playbook i inventory.ini site.yml -e @vars.yml 

# Check playbook syntax
ansible-playbook site.yml --syntax-check

# Preview which hosts will be affected
ansible-playbook -i inventory.ini site.yml --list-hosts

# List tasks
ansible-playbook -i inventory.ini site.yml --list-tasks

# Execute in dry-run mode
ansible-playbook -i inventory.ini site.yml --check

# Show configuration differences
ansible-playbook -i inventory.ini site.yml --diff

# Execute tasks with a specific tag
ansible-playbook -i inventory.ini site.yml --tags "install"

# Skip tasks with a specific tag
ansible-playbook -i inventory.ini site.yml --skip-tags "configure"

# Start execution at a specific task
ansible-playbook -i inventory.ini site.yml --start-at-task="Install Nginx"

# Execute tasks interactively
ansible-playbook -i inventory.ini site.yml --step

# Increase output details
ansible-playbook -i inventory.ini site.yml -vvv
```

| Lệnh                                                            | Ý nghĩa                    |
| --------------------------------------------------------------- | -------------------------- |
| `ansible-playbook site.yml --force-handlers`                    | Vẫn chạy handler dù có lỗi |
| `ansible-playbook site.yml --ask-vault-pass`                    | Hỏi mật khẩu vault         |
| `ansible-playbook site.yml --vault-password-file ~/.vault_pass` | Đọc mật khẩu vault từ file |

---
## Inventory

**Overview**: Commands for listing, inspecting, and validating managed hosts.

**Command structure:**

```shell
ansible-inventory [OPTIONS]
```

|Option|Description|
|---|---|
|`-i INVENTORY`|Specify inventory file|
|`--list`|Display all hosts and groups in JSON|
|`--graph`|Display inventory in tree format|
|`--host HOST`|Display variables assigned to a host|
|`--yaml`|Display inventory in YAML format|
|`--export`|Export inventory data|

**Commands:**

```shell
# Display all hosts and groups & Validate inventory structure
ansible-inventory -i inventory.ini --list

# Display inventory in tree format
ansible-inventory -i inventory.ini --graph

# Display all variables assigned to a specific host
ansible-inventory -i inventory.ini --host web01

# Display inventory in YAML format
ansible-inventory -i inventory.ini --list --yaml
```

---
## Vault Management

**Overview**: Encrypt and decrypt sensitive information such as passwords, API keys, and private variables.

**Command structure:**

```bash
ansible-vault <SUBCOMMAND> <FILE> [OPTIONS]
```

| Subcommand / Option     | Description                                 |
| ----------------------- | ------------------------------------------- |
| `create`                | Create a new encrypted file                 |
| `encrypt`               | Encrypt an existing file                    |
| `decrypt`               | Decrypt an encrypted file                   |
| `edit`                  | Edit an encrypted file                      |
| `view`                  | View encrypted file contents                |
| `rekey`                 | Change the Vault password                   |
| `encrypt_string`        | Encrypt a string                            |
| `--ask-vault-pass`      | Prompt for Vault password                   |
| `--vault-password-file` | Specify password file                       |
| `--encrypt-vault-id`    | Specify Vault ID (multiple vaults with IDs) |

**Commands:**

```shell
# Create an encrypted variables file
ansible-vault create group_vars/all/vault.yml

# Encrypt an existing file
ansible-vault encrypt secrets.yml

# Decrypt an encrypted file
ansible-vault decrypt secrets.yml

# View encrypted file contents
ansible-vault view secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# Change Vault password
ansible-vault rekey secrets.yml

# Encrypt a string
ansible-vault encrypt_string 'MySecretPassword' --name 'db_password'

# Execute playbook with Vault password prompt
ansible-playbook site.yml --ask-vault-pass

# Execute playbook using password file `.vault_pass`
ansible-playbook site.yml --vault-password-file .vault_pass
```

**Security note**: Avoid storing Vault password files in Git repositories. Use a secure secret-management mechanism in real environments.

---
## Roles and collections

**Overview**: Download, install, search, and manage reusable Ansible roles and collections.

**Command structure:**

```shell
ansible-galaxy <SUBCOMMAND> [OPTIONS]
```

|Subcommand / Option|Description|
|---|---|
|`role install`|Install an Ansible role|
|`role init`|Create a role directory structure|
|`role remove`|Remove an installed role|
|`role list`|List installed roles|
|`role search`|Search for roles|
|`collection install`|Install a collection|
|`collection list`|List installed collections|
|`collection download`|Download collections|
|`collection init`|Create a collection structure|
|`-r`|Specify requirements file|
|`-p`|Specify installation path|

**Commands:**

| Lệnh                                                                     | Ý nghĩa                         |
| ------------------------------------------------------------------------ | ------------------------------- |
| `ansible-galaxy install -r requirements.yml`                             | Cài roles + collections từ file |

```shell
# Initialize a new role
ansible-galaxy role init nginx

# Search for Nginx roles
ansible-galaxy role search nginx

# Install a role
ansible-galaxy role install geerlingguy.nginx

# List installed roles
ansible-galaxy role list

# Remove an installed role
ansible-galaxy role remove geerlingguy.nginx

# Install collections
ansible-galaxy collection install community.general

# List installed collections
ansible-galaxy collection list

# Initialize a new collection
ansible-galaxy collection init my_namespace.my_collection

# Install roles from requirements.yml
ansible-galaxy role install -r requirements.yml

# Install collections from requirements.yml
ansible-galaxy collection install -r requirements.yml
```

---
## Documentation

**Overview**: Explore available modules, their parameters, and usage examples.

**Command structure:**

```shell
ansible-doc [OPTIONS] <MODULE>
```

|Option|Description|
|---|---|
|`-l`|List available modules|
|`-t`|Specify plugin type|
|`-s`|Display a short module synopsis|
|`-j`|Display documentation in JSON|
|`-F`|Show module file locations|

**Commands:**

```shell
# List all available modules
ansible-doc -l

# Search modules related to file management
ansible-doc -l | grep file

# Display documentation for file module
ansible-doc ansible.builtin.file

# Display short module syntax
ansible-doc -s ansible.builtin.copy

# List connection plugins
ansible-doc -t connection -l
```

---
## Configuration

**Overview**: Inspect Ansible configuration, environment settings, and runtime information.

**Command structure:**

```shell
ansible-config <SUBCOMMAND> [OPTIONS]
```

|Subcommand / Option|Description|
|---|---|
|`list`|List all configuration settings|
|`view`|Display active configuration file|
|`dump`|Display current configuration values|
|`--only-changed`|Display only modified settings|
|`-c`|Specify configuration file|

**Commands:**

```shell
# Display Ansible version
ansible --version

# Display active configuration file
ansible-config view

# List all configuration options
ansible-config list

# Display current configuration
ansible-config dump

# Display only modified configuration values
ansible-config dump --only-changed
```

---
# Common Ansible modules

## Running commands

|Module|Use|
|---|---|
|`command`|Run a command without a shell. Safest choice, the default for ad-hoc|
|`shell`|Run through `/bin/sh` when you need pipes, `>`, `&&`, or env vars|
|`script`|Copy a local script to the remote host and run it|
|`raw`|Raw SSH, no Python needed (for bootstrapping Python)|
|`expect`|Answer interactive prompts|

```yaml
- ansible.builtin.command: /opt/app/migrate.sh
  args:
    creates: /opt/app/.migrated   # skip if the file already exists (idempotency)
```

Prefer a dedicated module over `command`/`shell` whenever one exists, because dedicated modules are idempotent and support `--check`.

---
## Packages

|Module|Use|
|---|---|
|`package`|Generic installer that picks apt/dnf/yum automatically|
|`apt`|Debian/Ubuntu packages, cache update, `.deb` files|
|`dnf` / `yum`|RHEL, Rocky, Fedora packages|
|`pip`|Python packages, virtualenvs|
|`apt_repository` / `yum_repository`|Add package repositories|
|`community.general.snap` / `npm`|Snap and Node packages|

```yaml
- ansible.builtin.package:
    name: [nginx, git]
    state: present        # present | latest | absent
```

---
## Files and directories

| Module                      | Use                                                                 |
| --------------------------- | ------------------------------------------------------------------- |
| `copy`                      | Copy a static file from the control node (or inline `content:`)     |
| `template`                  | Render a Jinja2 `.j2` file with variables                           |
| `file`                      | Create a directory, symlink, or empty file; set permissions; delete |
| `lineinfile`                | Ensure one line exists in a file (or replace it with regex)         |
| `blockinfile`               | Insert or manage a block of lines                                   |
| `replace`                   | Regex replace across a whole file                                   |
| `fetch`                     | Copy a file from remote back to the control node                    |
| `stat`                      | Check whether a file exists and get its attributes                  |
| `find`                      | Find files by name, age, or size                                    |
| `unarchive`                 | Extract `.tar.gz`/`.zip`, locally or from a URL                     |
| `get_url`                   | Download a file from HTTP/FTP                                       |
| `ansible.posix.synchronize` | rsync wrapper for large directories                                 |

```yaml
- ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
  notify: Restart sshd
```

---
## Services and system

| Module                              | Use                                                         |
| ----------------------------------- | ----------------------------------------------------------- |
| `service`                           | Start, stop, restart, or enable a service (any init system) |
| `systemd_service` (alias `systemd`) | systemd-specific: `daemon_reload`, masking                  |
| `reboot`                            | Reboot and wait for the host to come back                   |
| `hostname`                          | Set the hostname                                            |
| `cron`                              | Manage crontab entries                                      |
| `ansible.posix.sysctl`              | Kernel parameters                                           |
| `ansible.posix.mount`               | Mount filesystems and edit `/etc/fstab`                     |
| `community.general.timezone`        | Set the timezone                                            |

```yaml
- ansible.builtin.systemd_service:
    name: myapp
    state: restarted
    enabled: true
    daemon_reload: true
```

---
## Users and security

|Module|Use|
|---|---|
|`user`|Create or remove users, set shell, groups, password hash|
|`group`|Manage groups|
|`ansible.posix.authorized_key`|Add SSH public keys|
|`ansible.posix.firewalld`|firewalld rules (RHEL)|
|`community.general.ufw`|UFW rules (Ubuntu)|
|`ansible.posix.selinux`|SELinux mode|

```yaml
- ansible.posix.authorized_key:
    user: deploy
    key: "{{ lookup('file', '~/.ssh/id_ed25519.pub') }}"
```

---
## Flow control and debugging

|Module|Use|
|---|---|
|`debug`|Print a message or variable|
|`assert`|Fail with a clear message if conditions aren’t met|
|`fail`|Stop with a custom error|
|`set_fact`|Create variables during a run|
|`include_vars`|Load variables from a file|
|`pause`|Wait, or prompt for confirmation|
|`wait_for`|Wait for a port, file, or string in a log|
|`meta`|`flush_handlers`, `end_play`, etc.|
|`include_tasks` / `import_tasks`|Reuse task files (dynamic vs static)|
|`include_role` / `import_role`|Call a role from within tasks|

```yaml
- ansible.builtin.assert:
    that:
      - ansible_memtotal_mb >= 2048
    fail_msg: "Need at least 2 GB RAM"

- ansible.builtin.wait_for:
    port: 8080
    timeout: 60
```

---
## Facts and info

| Module          | Use                                                   |
| --------------- | ----------------------------------------------------- |
| `setup`         | Gather facts (OS, IP, memory, disks)                  |
| `package_facts` | List installed packages into `ansible_facts.packages` |
| `service_facts` | List service states                                   |
| `ping`          | Test connection and Python (not ICMP)                 |

---
## Network, Git, and web

| Module    | Use                           |
| --------- | ----------------------------- |
| `git`     | Clone or update a repository  |
| `uri`     | Call REST APIs, health checks |
| `get_url` | Download files                |

```yaml
- ansible.builtin.git:
    repo: https://github.com/myorg/app.git
    dest: /opt/app
    version: main
```