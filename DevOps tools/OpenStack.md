# Overview

## OpenStack là gì?
- OpenStack là một **nền tảng mã nguồn mở** dùng để xây dựng và quản lý **Cloud Computing** (điện toán đám mây) theo mô hình IaaS (Infrastructure as a Service).
- Phần mềm mã nguồn mở cho việc build private cloud và public cloud.
- Nó cho phép quản lý tài nguyên như **máy ảo (VMs)**, **lưu trữ (storage)**, **mạng (network)**, **identity (người dùng, quyền hạn)**,… trên hệ thống phần cứng bạn có.
- Phổ biến trong môi trường học tập/lab để hiểu cơ chế cloud.

---
## OpenStack Services

**1. Core OpenStack Services**

| Service        | Project Name  | Main Function                                                                                                  |
| -------------- | ------------- | -------------------------------------------------------------------------------------------------------------- |
| Compute        | **Nova**      | Manages the lifecycle of virtual machine instances (create, start, stop, delete, migrate).                     |
| Networking     | **Neutron**   | Provides networking services, including virtual networks, subnets, routers, IP addresses, and security groups. |
| Block Storage  | **Cinder**    | Provides persistent block storage volumes for VM instances.                                                    |
| Image          | **Glance**    | Stores and manages VM images used to launch instances.                                                         |
| Identity       | **Keystone**  | Provides authentication, authorization, service catalog, and user/project management.                          |
| Dashboard      | **Horizon**   | Web-based graphical interface for managing OpenStack resources.                                                |
| Object Storage | **Swift**     | Provides distributed object storage for files and unstructured data.                                           |
| Orchestration  | **Heat**      | Automates infrastructure deployment using templates (Infrastructure as Code).                                  |
| Placement      | **Placement** | Tracks and allocates resource inventories, such as CPU, RAM, and disk across compute nodes.                    |

**2. Additional OpenStack Services**

| Service                  | Project Name   | Main Function                                                                                         |
| ------------------------ | -------------- | ----------------------------------------------------------------------------------------------------- |
| Bare Metal Provisioning  | **Ironic**     | Provisions and manages physical servers instead of virtual machines.                                  |
| Shared File Systems      | **Manila**     | Provides shared file systems (NFS, CIFS/SMB) to instances.                                            |
| DNS                      | **Designate**  | Provides DNS-as-a-Service.                                                                            |
| Key Management           | **Barbican**   | Stores and manages secrets, encryption keys, and certificates.                                        |
| Load Balancing           | **Octavia**    | Provides Load Balancer-as-a-Service (LBaaS).                                                          |
| Database                 | **Trove**      | Provides Database-as-a-Service.                                                                       |
| Container Infrastructure | **Magnum**     | Provides container orchestration clusters, such as Kubernetes clusters.                               |
| Workflow                 | **Mistral**    | Automates workflows across OpenStack services.                                                        |
| Telemetry                | **Ceilometer** | Collects usage and metering data for cloud resources.                                                 |
| Resource Optimization    | **Watcher**    | Optimizes resource utilization and infrastructure performance.                                        |
| Event and Notification   | **Zaqar**      | Provides messaging and notification services.                                                         |
| Multi-region Management  | **Tricircle**  | Coordinates networking and resources across multiple OpenStack regions (historical/limited adoption). |

**3. Services by Infrastructure Layer**

A useful way to understand OpenStack is to group services by their responsibilities:

| Layer          | Services                      | Responsibility                            |
| -------------- | ----------------------------- | ----------------------------------------- |
| Compute        | Nova, Placement               | VM lifecycle and resource scheduling      |
| Networking     | Neutron                       | Virtual networking                        |
| Storage        | Cinder, Swift, Manila         | Block, object, and file storage           |
| Image          | Glance                        | VM image management                       |
| Identity       | Keystone                      | Authentication and authorization          |
| Management     | Horizon, Heat                 | Dashboard and orchestration               |
| Infrastructure | Ironic, Octavia, Designate    | Bare-metal, load balancing, DNS           |
| Supporting     | Barbican, Ceilometer, Mistral | Security, monitoring/metering, automation |

4. **Infrastructure components installed alongside OpenStack**

An OpenStack deployment also requires supporting infrastructure. These are not OpenStack services themselves.

| Component            | Common Software              | Purpose                                                               |
| -------------------- | ---------------------------- | --------------------------------------------------------------------- |
| Operating System     | Ubuntu Server / Rocky Linux  | Host operating system                                                 |
| Database             | MariaDB / Galera             | Stores OpenStack service data                                         |
| Message Queue        | RabbitMQ                     | Communication between OpenStack services                              |
| Web Server / Proxy   | HAProxy / Nginx              | API load balancing and reverse proxy                                  |
| Cache                | Memcached                    | Token and authentication caching                                      |
| Time Synchronization | Chrony                       | Synchronizes time across hosts                                        |
| Virtualization       | KVM + QEMU + libvirt         | Runs virtual machines                                                 |
| Container Runtime    | Docker / containerd / Podman | Runs containerized OpenStack services, depending on deployment method |

---
## Instance

- Trong OpenStack, **Instance = một máy ảo (VM)**, giống như khi cài **VMware/VirtualBox** để chạy Ubuntu/Windows, nhưng ở đây mọi thứ chạy trên cloud, ta không phải cài thủ công.
- Một instance thường có:
    - **Flavor**: cấu hình phần cứng (RAM, CPU, disk).
        
    - **Image**: hệ điều hành (Ubuntu, CentOS, Windows Server...).
        
    - **Network**: card mạng (private, floating IP).
        
    - **Storage**: ổ đĩa gắn kèm (volume).

👉 Nói dễ hiểu: Instance = **một server ảo ta khởi chạy trong cloud**.

**Các thao tác trên Instance:**
1. **`Launch Instance`**: Tạo mới một máy ảo từ **image** (giống như cài máy từ file ISO). Khi launch, ta chọn:
- **Flavor** (cấu hình CPU/RAM/disk).
    
- **Image** (hệ điều hành).
    
- **Network** (mạng nội bộ).
    
- **Keypair** (nếu lab có yêu cầu SSH).

2. **`Delete Instance`**
- Xóa máy ảo khỏi hệ thống.
    
- Lưu ý: nếu ta chưa tạo **Volume riêng** thì khi delete instance, toàn bộ dữ liệu trong máy cũng mất.

3. **`Gắn Floating IP`**
- Trong OpenStack, mặc định instance có **IP private** (chỉ liên lạc trong mạng nội bộ OpenStack).
    
- Nếu muốn truy cập từ **bên ngoài (internet hoặc mạng LAN của trường)** → cần gắn thêm **Floating IP**.
    
- Floating IP = một địa chỉ IP public được ánh xạ tới IP private của instance.
    
- Giống như ta có một router, bạn gán IP công cộng cho máy trong mạng để người khác kết nối được.

4. **`Reboot / Shutdown`**

- **Reboot**: khởi động lại máy ảo (giống restart PC).
    
- **Shutdown**: tắt máy (máy vẫn còn trong danh sách nhưng không chạy).
    
- Trong lab, shutdown có thể giúp tiết kiệm tài nguyên (RAM/CPU của cluster trường).

5. **`Lock / Unlock`**

- **Lock**: khóa máy ảo, không cho thao tác xóa, resize, attach volume, hoặc thay đổi cấu hình (nhưng vẫn có thể start/stop).
    
- Thường dùng để **bảo vệ instance quan trọng** trong lab (không lỡ tay delete).
    
- **Unlock**: mở khóa để thao tác lại.

6. **`Resize`**

- Thay đổi **Flavor** của instance (ví dụ: từ 1 vCPU + 1GB RAM → 2 vCPU + 4GB RAM).
    
- Khi resize:
    - Máy sẽ **tạm dừng (shut down)**.
        
    - Nova tạo lại instance với cấu hình mới.
        
    - Dữ liệu trong ổ đĩa root có thể giữ lại (nếu hệ thống cho phép).
        
- Trong lab: resize giúp bạn thấy **tính linh hoạt của cloud** (không cần build lại máy từ đầu).

---
## Image

- **Image = mẫu cài đặt hệ điều hành (OS template)** mà ta dùng để tạo ra một **Instance (VM)**.
    
- Nó giống như:
    
    - Trong **VMware/VirtualBox**, ta dùng file **ISO** (Ubuntu.iso, Windows.iso) để cài máy ảo.
        
    - Trong **OpenStack**, Image đã được chuẩn bị sẵn (Ubuntu Cloud, CentOS Cloud, Windows Server, …).
        
- Khi bạn **Launch Instance**, OpenStack sẽ lấy **Image** bạn chọn → copy vào ổ đĩa của instance → boot máy ảo từ đó.

---
## Floating IP

- **Floating IP = một địa chỉ IP Public (bên ngoài)** mà bạn có thể gắn vào một **Instance** trong OpenStack.
    
- Mặc định khi bạn tạo Instance, nó chỉ có **Private IP** (nằm trong mạng nội bộ Neutron). → Nghĩa là bạn **không thể SSH hay truy cập từ bên ngoài** được.
    
- Nếu muốn truy cập Instance từ mạng bên ngoài (LAN của trường, Internet) → bạn cần gắn cho nó một **Floating IP**.
    

👉 Hiểu ngắn gọn: **Floating IP là “cầu nối” giữa máy ảo bên trong OpenStack và thế giới bên ngoài**.

**Nguyên lý hoạt động:**

- Trong OpenStack, Neutron quản lý mạng.
    
- Khi bạn gắn Floating IP cho một Instance:
    
    1. Hệ thống cấp một IP từ **dải Floating IP (Public Subnet)**.
        
    2. Neutron ánh xạ (NAT – Network Address Translation) từ **Floating IP (Public)** → **Private IP (Internal)** của Instance.
        
    3. Nhờ vậy, bạn SSH vào `Floating IP` và Neutron sẽ chuyển tiếp gói tin tới Instance thật.

---
## Keypair

- **Keypair = một cặp khóa SSH (Public key + Private key)** dùng để xác thực khi bạn kết nối vào Instance (máy ảo).
    
- Nó thay thế việc đăng nhập bằng **username/password** (ít an toàn).
    
- Trong OpenStack:
    
    - **Public key** được lưu trong hệ thống (gắn vào Instance khi bạn launch).
        
    - **Private key** bạn giữ trên máy cá nhân (dùng để SSH).

**Nguyên lý hoạt động:**

1. Bạn tạo một **Keypair** trong OpenStack (qua Dashboard hoặc CLI).
    
2. OpenStack sinh ra **Public key + Private key**:
    
    - Public key lưu lại trong hệ thống.
        
    - Private key (.pem file) bạn tải về máy của mình.
        
3. Khi launch Instance:
    
    - OpenStack chèn **Public key** vào file `~/.ssh/authorized_keys` trong máy ảo.
        
4. Khi bạn SSH:
    
    - Laptop dùng **Private key** để chứng minh bạn là chủ.
        
    - Instance kiểm tra có Public key tương ứng → nếu đúng thì cho login.
        

👉 Giống như ổ khóa (Public key) gắn vào cửa nhà, và chìa khóa (Private key) chỉ bạn giữ.

---
## Snapshot

- **Snapshot = ảnh chụp nhanh trạng thái hiện tại của một Instance hoặc Volume**.
    
- Nó ghi lại:
    
    - Hệ điều hành (OS)
        
    - File, dữ liệu trên đĩa (ở thời điểm snapshot)
        
    - Cấu hình của Instance (CPU, RAM, disk)
        

👉 Hiểu nôm na: Snapshot giống như **bạn chụp ảnh màn hình** → sau này có thể khôi phục lại y nguyên tại thời điểm đó.

**Snapshot dùng để làm gì?**

- **Backup nhanh**: lưu lại trạng thái máy trước khi thử nghiệm. Nếu hỏng → quay lại snapshot.
    
- **Clone máy ảo**: từ một snapshot, bạn có thể tạo ra **image mới** và launch thành nhiều instance khác giống hệt.
    
- **Di chuyển dữ liệu**: chuyển instance/volume sang hệ thống khác bằng snapshot.

---
## OpenVPN

- **OpenVPN = một phần mềm mã nguồn mở giúp tạo kết nối VPN (Virtual Private Network)**.
    
- Nó cho phép bạn **kết nối an toàn** từ máy tính cá nhân (ở nhà, ở trường) đến mạng riêng (private network) bên trong hệ thống OpenStack.


👉 Nói đơn giản: OpenVPN = cây cầu **mã hóa + bảo mật** nối máy bạn với mạng của OpenStack.

Trong OpenStack:

- Các instance thường nằm trong **mạng private (10.x.x.x, 192.168.x.x)** → bạn không thể truy cập trực tiếp từ Internet.
    
- Trường bạn tạo một **VPN server** (dùng OpenVPN) làm cổng vào.
    
- Khi bạn **kết nối OpenVPN** từ laptop → máy bạn trở thành 1 “node” trong mạng OpenStack private.
    
- Nhờ đó, bạn có thể:
    
    - SSH/RDP vào các instance mà **không cần gán floating IP**.
        
    - Làm lab mô phỏng “bạn đang ở trong cùng mạng LAN với các instance”.

**OpenVPN hoạt động thế nào (giản lược)**

- Trường phát cho bạn **file cấu hình .ovpn** (chứa thông tin server, chứng chỉ, key).
    
- Bạn chạy **OpenVPN client** trên máy mình (Windows/Linux).
    
- OpenVPN sẽ:
    
    1. Tạo một **tunnel (đường hầm bảo mật)** giữa máy bạn và OpenStack network.
        
    2. Mọi gói tin đi qua tunnel sẽ được mã hóa → an toàn.
        
    3. Máy bạn được cấp thêm một **IP trong dải mạng nội bộ của OpenStack** (ví dụ 10.10.10.x).
        
- Kết quả: bạn ping/SSH vào instance như thể ngồi trong mạng nội bộ trường.

---
# End-to-End Installation with Kolla-Ansible

> Phiên bản: 2026.1 Gazpacho (bản SLURP) trên Ubuntu 24.04 LTS Mô hình: 1 controller (10.0.0.11) + 1 compute (10.0.0.31), chạy lệnh từ controller.

## Yêu cầu hạ tầng

Máy ảo:

| Node       | vCPU | RAM   | Disk       | NIC |
| ---------- | ---- | ----- | ---------- | --- |
| Controller | 4    | 16 GB | 100 GB SSD | 2   |
| Compute    | 8    | 32 GB | 200 GB SSD | 2   |

- Nếu compute node là máy ảo, phải bật nested virtualization, nếu không VM sẽ chạy bằng QEMU emulation, chậm 10–20 lần, lệnh kiểm tra nested virtulization:

```shell
egrep -c '(vmx|svm)' /proc/cpuinfo   # phải > 0
```

Mạng:

| Mạng                          | Dải IP ví dụ     | Có IP trên NIC?      |
| ----------------------------- | ---------------- | -------------------- |
| Management (API, SSH, DB, MQ) | 10.0.0.0/24      | Có                   |
| Tunnel VXLAN                  | 10.0.1.0/24      | Có                   |
| Storage                       | 10.0.2.0/24      | Có                   |
| Provider (floating IP)        | 192.168.100.0/24 | **Không** (DHCP off) |

- NIC provider phải UP nhưng không gán IP — Neutron sẽ cắm nó vào bridge.

---
## Các OpenStack services được sử dụng

| Service       | Tên mã        | Vai trò                                                          | Cổng |
| ------------- | ------------- | ---------------------------------------------------------------- | ---- |
| Identity      | Keystone      | Xác thực, cấp token, danh bạ endpoint của mọi service            | 5000 |
| Image         | Glance        | Lưu và phân phối image để boot VM                                | 9292 |
| Placement     | Placement     | Theo dõi tài nguyên còn trống (vCPU, RAM, disk) của từng compute | 8778 |
| Compute       | Nova          | Tạo, xoá, migrate VM; gọi libvirt/KVM trên compute node          | 8774 |
| Networking    | Neutron (OVN) | Mạng ảo, subnet, router, security group, floating IP             | 9696 |
| Block Storage | Cinder        | Volume gắn vào VM, backend LVM                                   | 8776 |
| Orchestration | Heat          | Tạo hạ tầng từ template YAML                                     | 8004 |
| Dashboard     | Horizon       | Giao diện web                                                    | 80   |

**Thành phần hạ tầng Kolla tự cài kèm:**

|Thành phần|Vai trò|
|---|---|
|MariaDB|Database của mọi service|
|RabbitMQ|Message queue giữa các service|
|Memcached|Cache token Keystone|
|HAProxy|Load balancer đứng trước mọi API endpoint|
|Keepalived|Giữ VIP `kolla_internal_vip_address`|
|kolla-toolbox|Container chứa công cụ để Ansible chạy lệnh OpenStack|

Ba thành phần đầu bắt buộc phải chạy trước mọi service OpenStack. HAProxy và Keepalived là lý do bạn truy cập Horizon qua VIP chứ không qua IP của controller.

**Chưa bật trong cấu hình này**:

Swift (object storage), Octavia (load balancer cho tenant), Ironic (bare metal), Magnum (Kubernetes), Barbican (quản lý khoá), Designate (DNS), Prometheus và Grafana. Bật sau bằng `enable_<tên>: "yes"` trong `globals.yml` rồi chạy `kolla-ansible reconfigure` — để sau khi lõi đã chạy ổn.

---
## Setup trên mọi Node

### Hostname và /etc/hosts

```bash
sudo hostnamectl set-hostname controller   # hoặc compute1
```

Thêm vào `/etc/hosts` trên mọi node:

```shell
10.0.0.11   controller
10.0.0.31   compute1
```

Xoá dòng `127.0.1.1 <hostname>` nếu có. Kiểm tra `ping controller` và `ping compute1` thông hai chiều.

### Mạng tĩnh

`/etc/netplan/01-openstack.yaml`:

```yaml
network:
  version: 2
  ethernets:
    ens33:                      # NIC management
      addresses: [10.0.0.11/24]
      routes:
        - to: default
          via: 10.0.0.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
    ens34:                      # NIC provider - KHÔNG đặt IP
      dhcp4: no
      dhcp6: no
```

```bash
sudo chmod 600 /etc/netplan/01-openstack.yaml
sudo netplan apply
sudo ip link set ens34 up
```

### Đồng bộ thời gian

```bash
sudo apt update && sudo apt install -y chrony
```

Controller — thêm vào `/etc/chrony/chrony.conf`:

```
server 0.asia.pool.ntp.org iburst
allow 10.0.0.0/24
```

Các node khác:

```
server controller iburst
```

```bash
sudo systemctl restart chronyd
chronyc sources        # phải thấy dấu ^* trước một server
```

### Firewall, sysctl, SSH key

```bash
sudo ufw disable

cat <<'EOF' | sudo tee /etc/sysctl.d/99-openstack.conf
net.ipv4.ip_forward=1
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.conf.all.rp_filter=0
net.ipv4.conf.default.rp_filter=0
EOF
sudo modprobe br_netfilter
sudo sysctl --system

ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
ssh-copy-id root@controller
ssh-copy-id root@compute1
```

- `rp_filter=0` là bắt buộc với Neutron

---
## Cài Kolla-Ansible

