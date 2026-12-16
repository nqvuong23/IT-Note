## PHẦN 1: VAGRANT LÀ GÌ VÀ GIẢI QUYẾT VẤN ĐỀ GÌ

Vagrant là công cụ **quản lý máy ảo bằng code** (Infrastructure as Code ở mức nhỏ, cho máy trạm). Nó không tự ảo hoá — nó là lớp điều phối (orchestration layer) đứng trên một **provider** (phần mềm ảo hoá thật sự như VirtualBox, VMware, Hyper-V, hoặc libvirt/KVM).

Vấn đề Vagrant giải quyết cho sysadmin:

- Bạn cần một môi trường Linux/Windows sạch để test script, test cấu hình Ansible/Puppet, test một service (nginx, PostgreSQL, AD...) mà **không muốn cài trực tiếp lên máy thật**.
- Bạn muốn **tái tạo lại y hệt** môi trường đó trên máy đồng nghiệp khác chỉ bằng 1 file text (`Vagrantfile`) commit vào Git.
- Bạn muốn tạo và huỷ máy ảo trong vài giây/phút, lặp đi lặp lại (dựng lên – test – phá – dựng lại).

**Vagrant KHÔNG phải** công cụ deploy production. Nó là công cụ cho **dev/test/lab** trên máy cá nhân hoặc server nội bộ.

---

## PHẦN 2: THUẬT NGỮ BẮT BUỘC PHẢI HIỂU

| Thuật ngữ                   | Giải thích                                                                                                                                                                                                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Box**                     | Template máy ảo đã đóng gói sẵn (giống "image" của Docker, hoặc ISO đã cài sẵn OS). Tải về 1 lần, dùng lại nhiều lần. Ví dụ: `ubuntu/jammy64`, `generic/rocky9`.                                                                                                       |
| **Provider**                | Phần mềm ảo hoá thực thi bên dưới. Phổ biến nhất: **VirtualBox** (free, đa nền tảng — mặc định khi mới học). Khác: VMware, libvirt (KVM trên Linux), Hyper-V, Docker.                                                                                                  |
| **Vagrantfile**             | File cấu hình trung tâm (viết bằng Ruby DSL) định nghĩa: box nào, bao nhiêu máy, RAM/CPU, network, thư mục sync, script provisioning. Đây là "Infrastructure as Code" của Vagrant.                                                                                     |
| **Provisioner**             | Cơ chế tự động cấu hình máy ảo sau khi khởi tạo (thay vì SSH vào gõ tay). Loại phổ biến: `shell` (chạy script bash), `ansible`, `ansible_local`, `puppet`, `chef`.                                                                                                     |
| **Synced Folder**           | Thư mục trên máy host được mount/đồng bộ vào máy ảo (guest), giúp sửa code/file trên máy thật mà máy ảo thấy ngay lập tức. Mặc định: thư mục chứa Vagrantfile → `/vagrant` trong guest.                                                                                |
| **Networking (Vagrant)**    | 3 kiểu chính: <br>• **Port forwarding** — map port guest sang port host (vd 80→8080).<br>• **Private network** — IP tĩnh/DHCP chỉ nội bộ giữa host và các guest, không lộ ra ngoài.<br>• **Public network** (bridged) — máy ảo có IP thật trên cùng mạng LAN với host. |
| **Multi-machine setup**     | Một Vagrantfile định nghĩa **nhiều VM cùng lúc** (vd: 1 web server + 1 db server + 2 worker), rất hay dùng để mô phỏng cụm/cluster nhỏ.                                                                                                                                |
| **Vagrant Cloud**           | Nơi lưu trữ và tải box công khai (app.vagrantup.com/boxes/search), tương tự Docker Hub cho box.                                                                                                                                                                        |
| **.vagrant/ directory**     | Thư mục ẩn Vagrant tự tạo để lưu state (ID máy ảo, cấu hình cache...). Không commit vào Git.                                                                                                                                                                           |
| **Guest Additions**         | Bộ driver/tool cài trong guest (đặc biệt với VirtualBox) để hỗ trợ synced folder, clipboard, độ phân giải... Cần plugin `vagrant-vbguest` để tự cập nhật khi version không khớp host.                                                                                  |
| **Base box vs Box version** | Box có version riêng (semver). Vagrantfile có thể ghim version cụ thể để đảm bảo tái lập chính xác.                                                                                                                                                                    |
| **Idempotent provisioning** | Nguyên tắc quan trọng: script provisioning nên chạy lại nhiều lần mà không gây lỗi/trùng lặp (giống nguyên tắc của Ansible).                                                                                                                                           |

---

## PHẦN 3: LÝ THUYẾT VỀ VÒNG ĐỜI & KIẾN TRÚC

**Vòng đời của một máy ảo Vagrant**

```
vagrant init  →  vagrant up  →  vagrant provision (nếu cần)
     ↓                              ↑
(tạo Vagrantfile)         vagrant reload (khi sửa Vagrantfile)
                                    ↓
                    vagrant halt / suspend / destroy
```

- `up`: nếu máy chưa tồn tại → tạo mới từ box + chạy provisioner. Nếu đã tồn tại và đang tắt → khởi động lại (KHÔNG chạy lại provisioner mặc định).
- `halt`: tắt máy (giữ nguyên đĩa, giống shutdown).
- `suspend`: đóng băng trạng thái RAM (giống hibernate, resume nhanh).
- `destroy`: xoá hẳn máy ảo (đĩa, snapshot...). Vagrantfile vẫn còn để `up` lại từ đầu.

**Cấu trúc tối thiểu của Vagrantfile**

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "web01"

  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.network "forwarded_port", guest: 80, host 8080
  
  config.vm.synced_folder "./html", "/var/www/html", disabled: [true/false]
  
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 2
    vb.name = "WebServer"
    vb.gui = true
  end
  
  config.vm.provider "vmware_desktop" do |v|
    v.gui = true
    v.vmx["memsize"]  = 2
    v.vmx["numvcpus"] = 2
    v.vmx["displayName"] = "webserver"
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y nginx
  SHELL
  
  config.vm.provision "shell", path: "./script.sh"
  config.vm.provision "file", source: "./app.txt", destination: "/var/app.txt"
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbook.yml"
  end
end
```

Hiểu 5 khối này là hiểu 90% Vagrantfile bạn sẽ gặp: `config.vm.box`, `config.vm.network`, `config.vm.synced_folder`, `config.vm.provider`, `config.vm.provision`.

**Vì sao "IaC nhỏ" — tư duy quan trọng cho sysadmin intern**

Vagrantfile nên được coi như code: commit Git, review, không sửa tay trong máy ảo rồi quên ghi lại. Nếu bạn SSH vào sửa gì đó mà không đưa vào provisioner, máy ảo đó **không tái tạo được** — mất hết ý nghĩa của Vagrant. Đây là thói quen tốt cần luyện ngay từ đầu, tương tự tư duy "cattle not pets" trong hạ tầng hiện đại.

---

## PHẦN 4: CHEATSHEET Command

### Khởi tạo & vòng đời cơ bản

| Lệnh                                                            | Ý nghĩa                                                                                      |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `vagrant init <box>`                                            | Tạo Vagrantfile mẫu với box chỉ định                                                         |
| `vagrant up`                                                    | Khởi tạo/khởi động máy ảo (tạo mới + chạy provisioner nếu chưa có)                           |
| `vagrant up --provider vmware_desktop`                          | Khởi động với provider chỉ định                                                              |
| `vagrant up --provision`                                        | Khởi động và ép chạy lại provisioner                                                         |
| `vagrant status`                                                | Xem trạng thái máy (running/poweroff/not created)                                            |
| `vagrant halt`                                                  | Tắt máy ảo                                                                                   |
| `vagrant reload`                                                | Khởi động lại (áp dụng thay đổi Vagrantfile về network/port/ram/cpu), không chạy provisioner |
| `vagrant reload --provision`                                    | Reload + chạy lại provisioner                                                                |
| `vagrant suspend` / `vagrant resume`                            | Tạm ngưng / phục hồi (giữ RAM)                                                               |
| `vagrant destroy`                                               | Xoá máy ảo hẳn                                                                               |
| `vagrant destroy -f`                                            | Xoá không hỏi xác nhận                                                                       |
| `vagrant provision`                                             | Chạy lại toàn bộ provisioner đã khai báo (máy phải đang chạy và không restart VM)            |
| `vagrant provision [vm-name] --provision-with [provision-name]` | Chỉ chạy provisioner theo tên                                                                |

### Truy cập & làm việc trong máy

|Lệnh|Ý nghĩa|
|---|---|
|`vagrant ssh`|SSH vào máy ảo (Linux guest)|
|`vagrant ssh -c "lệnh"`|Chạy 1 lệnh nhanh không cần vào shell|
|`vagrant ssh-config`|Xem thông tin SSH (dùng để config cho tool khác, vd Ansible)|
|`vagrant rdp`|Kết nối RDP nếu guest là Windows|

### Quản lý box

| Lệnh                           | Ý nghĩa                                       |
| ------------------------------ | --------------------------------------------- |
| `vagrant box list`             | Danh sách box đã tải về máy                   |
| `vagrant box add <name> <url>` | Tải box về mà chưa cần dùng ngay              |
| `vagrant box update`           | Cập nhật box lên version mới                  |
| `vagrant box remove <name>`    | Xoá box khỏi máy host                         |
| `vagrant box outdate`          | check for update vagrant box                  |
| `vagrant package`              | Đóng gói VM hiện tại thành box để tái sử dụng |

### Multi-machine

| Lệnh                     | Ý nghĩa                                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------------------- |
| `vagrant up web`         | Chỉ khởi động máy tên "web" trong multi-machine setup                                                 |
| `vagrant ssh web`        | SSH vào đúng máy "web"                                                                                |
| `vagrant status`         | Xem trạng thái tất cả các máy cùng lúc (kết quả có thể cũ do cached - dùng `--prune` để xem mới nhất) |
| `vagrant destroy web -f` | Xoá riêng máy "web"                                                                                   |

### Snapshot

| Lệnh                                        | Ý nghĩa                      |
| ------------------------------------------- | ---------------------------- |
| `vagrant snapshot save <vm-name> <name>`    | Lưu trạng thái hiện tại      |
| `vagrant snapshot list <vm-name>`           | Xem danh sách snapshot       |
| `vagrant snapshot restore <vm-name> <name>` | Khôi phục về snapshot đã lưu |
| `vagrant snapshot delete <vm-name> <name>`  | Xoá snapshot                 |

### Khác

| Lệnh                            | Ý nghĩa                                                                                                                |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `vagrant global-status`         | Xem TẤT CẢ máy Vagrant trên toàn máy host (mọi thư mục) (kết quả có thể cũ do cached - dùng `--prune` để xem mới nhất) |
| `vagrant validate`              | Kiểm tra cú pháp Vagrantfile có lỗi không                                                                              |
| `vagrant plugin install <name>` | Cài plugin (vd `vagrant-vbguest`)                                                                                      |
