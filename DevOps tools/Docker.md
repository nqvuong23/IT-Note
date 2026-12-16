# Khái niệm và đặc điểm cơ bản
## Docker là gì?
- Docker là 1 nền tảng mở cho việc phát triển, vận chuyển (shipping), đóng gói (package) và chạy các ứng dụng trong một môi trường gọi là **container**.
- Docker cho phép user tách ứng dụng của mình khỏi hạ tầng/máy host của người dùng.
- Docker is an OS‑level virtualization (or containerization) platform

Nhiều người dùng các version, môi trường, phần mềm khác nhau khiến việc cài đặt chung và triển khai phầm mềm cho tất cả mọi người trở nên phiền phức --> docker sinh ra để giải quyết vấn đề trên.
Khi muốn đưa cho người khác deploy phần mềm, không phải chỉ đưa source code rồi bắt người khác cài đặt, tự triển khai để chạy phần mềm. Docker đóng gói source code thành "container", chỉ cần đưa "container" cho người khác và họ sẽ dễ dàng chạy phần mềm mà không cần nhiều quá trình cài đặt môi trường phiền phức.
Tránh xung đột giữa các phần mềm
Giúp quá trình triền khai dễ dàng hơn.
Không lo lộ source code
Người khác chỉ cần "gõ 1 lệnh" là chạy phần mềm.

👉 Ví dụ: Nếu bạn có một ứng dụng Node.js cần Node v18 và MongoDB v6, thay vì cài Node, MongoDB trực tiếp trên máy (dễ gây xung đột), bạn chỉ cần chạy 2 container:
- Một container `node:18` để chạy code backend.
    
- Một container `mongo:6` để lưu dữ liệu.

---
## Docker Architecture

- Docker sử dụng kiến trúc client-server. Docker client giao tiếp với Docker daemon - đảm nhiệm các công việc nặng nhọc như: building, running và phân phối các Docker container.
- Docker client và Docker daemon có thể chạy trên cùng 1 hệ thống, hoặc có thể dùng Docker client kết nối từ xa tới Docker daemon.
- Docker client và Docker daemon giao tiếp với nhau thông qua REST API, UNIX socket hoặc network interface.
- Ngoài Docker client ra thì còn có Docker Compose - cho phép user làm việc với các ứng dụng.
- Docker được viết bằng ngôn ngữ Go và tận dụng sức mạnh của Linux kernel. Docker sử dụng công nghệ tên là `namespaces` cung cấp workspace cô lập gọi là container.

Docker có mô hình **client-server**, trong đó có 3 thành phần chính:

1. **Docker Client (người điều khiển)**
    
2. **Docker Daemon (Docker Engine – trái tim của hệ thống)**
    
3. **Docker Objects (các thực thể: Image, Container, Volume, Network, Plugin, …)**

Ngoài ra, còn có **Docker Registries (kho lưu trữ image như Docker Hub)**.

![[Pasted image 20260317160049.png]]

**Docker Client**

- Là công cụ bạn dùng hằng ngày: `docker build`, `docker run`, `docker pull`, …
    
- Client sẽ gửi lệnh dưới dạng **API request** đến Docker Daemon.
    
- Có thể giao tiếp với Docker Daemon trên cùng máy hoặc máy khác qua REST API (qua Unix socket hoặc TCP).

**Docker Daemon (dockerd)**

- Chính là **engine** đứng sau xử lý mọi thứ.
    
- Chịu trách nhiệm:
    
    - Lắng nghe API request từ Client.
        
    - Quản lý **container**, **image**, **network**, **volume**.
        
    - Giao tiếp với **Docker Registry** để pull/push image.
        
- Docker Daemon có thể nói chuyện với nhiều Docker Daemon khác (trong cluster, như Docker Swarm).

👉 Ví dụ thực tế:

- Bạn dùng `docker build` → Client gửi lệnh → Daemon đọc Dockerfile → build image → lưu image vào local.
    
- Bạn chạy `docker run` → Daemon tạo container từ image, cấp tài nguyên (cgroup, namespace), gắn network/volume.

---
## Docker Objects

Đây là những “đối tượng” mà bạn thường xuyên làm việc với Docker:

**Image**: Khuôn mẫu dùng để viết các instruction cho việc tạo container. Nó như 1 package chuẩn hóa chứa mọi thứ cần thiết để chạy 1 app, bao gồm file, configuration, dependencies. Những package này có thể được phần phối và chia sẻ với người khác.

**Container**: Phiên bản đang chạy của một image.

**Storage**: Cách Docker lưu dữ liệu bền vững (data không mất khi container bị xóa). Các loại Docker Storage:

| Loại                      | Mô tả                                                                        | Khi nào dùng                                                                                     |
| ------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Volumes**               | Thư mục đặc biệt do Docker quản lý (nằm trong `/var/lib/docker/volumes/...`) | Cách phổ biến nhất để lưu dữ liệu lâu dài (database, logs, uploads, v.v.)                        |
| **Bind Mounts**           | Gắn trực tiếp thư mục từ host vào container                                  | Khi cần chia sẻ dữ liệu, mã nguồn, hoặc cấu hình giữa host và container (vd: `-v "$(pwd):/app"`) |
| **tmpfs Mounts**          | Dữ liệu lưu tạm trong RAM, không ghi vào disk                                | Khi cần hiệu năng cao và dữ liệu không cần lưu (vd: cache, session tạm)                          |
| **Storage Driver Layers** | Cấu trúc filesystem layer của image/container (Overlay2, AUFS, Btrfs, v.v.)  | Tự động, dùng để quản lý filesystem của container và image                                       |

| Tiêu chí               | **Volume** | **Bind Mount** | **tmpfs**     |
| ---------------------- | ---------- | -------------- | ------------- |
| Tạo bởi Docker         | ✅          | ❌              | ✅             |
| Lưu dữ liệu bền        | ✅          | ✅              | ❌             |
| Hiệu năng cao          | Tốt        | Trung bình     | Rất cao (RAM) |
| Chia sẻ giữa container | ✅          | ✅              | ❌             |
| Bảo mật & quản lý tốt  | ✅          | ❌              | ✅             |

**Network**: Cho phép container giao tiếp với nhau và với internet bên ngoài. Các loại Docker Network:

| Loại network | Mô tả                                                                                                                          | Khi nào dùng                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **bridge**   | Mạng mặc định (private network trên 1 host). Các container kết nối vào cùng bridge có thể giao tiếp qua IP hoặc tên container. | Dùng cho hầu hết các ứng dụng độc lập hoặc nhiều container cùng host.                                       |
| **host**     | Container dùng **chung network stack với host** → không có IP riêng.                                                           | Khi cần hiệu năng cao, hoặc container phải lắng nghe trên port host thật (vd: monitoring, networking tool). |
| **none**     | Container **không có mạng**.                                                                                                   | Dùng cho container chỉ chạy nội bộ, không cần kết nối ra ngoài.                                             |
| **overlay**  | Mạng ảo cho **multi-host Docker (Swarm)**, kết nối container ở nhiều máy.                                                      | Dùng khi triển khai hệ thống phân tán hoặc Docker Swarm.                                                    |
| **macvlan**  | Gán **địa chỉ MAC/IP riêng trên mạng vật lý** cho container.                                                                   | Khi cần container xuất hiện như một thiết bị thật trên LAN.                                                 |

| Đặc điểm                  | bridge | host         | none | overlay | macvlan                   |
| ------------------------- | ------ | ------------ | ---- | ------- | ------------------------- |
| Có IP riêng               | ✅      | ❌            | ❌    | ✅       | ✅                         |
| Giao tiếp giữa container  | ✅      | ✅ (qua host) | ❌    | ✅       | ✅                         |
| Kết nối internet          | ✅      | ✅            | ❌    | ✅       | ✅                         |
| Dùng được trên nhiều host | ❌      | ❌            | ❌    | ✅       | ✅ (với cấu hình đặc biệt) |
| Dễ cấu hình               | ✅      | ✅            | ✅    | ⚠️      | ⚠️                        |

**Docker Registry**

- Là nơi lưu trữ Docker Image.
    
- Có 2 loại:
    
    - **Public registry**: Docker Hub (mặc định).
        
    - **Private registry**: Dùng trong công ty để lưu image nội bộ.

**Docker Destop**

- Là 1 app được tải xuống cho phép build và share các containerized applications và microservices. Nó bao gồm the Docker daemon (`dockerd`), the Docker client (`docker`), Docker Compose, Docker Content Trust, Kubernetes, and Credential Helper.

---
## Quy trình hoạt động của Docker Architecture (End-to-End Flow)

Ví dụ: `docker run -d -p 3000:3000 my-app`

1. **Docker CLI/Client** gửi yêu cầu `POST /containers/create` đến **Docker Daemon** qua **Docker REST API**.
    
2. **Docker Daemon** kiểm tra image `my-app` trong máy cục bộ:
    
    - Nếu chưa có → pull từ Docker Hub (Registry).
        
    - Nếu có rồi → dùng ngay.
        
3. **Daemon** yêu cầu **containerd** tạo container từ image, gắn namespace (isolated process), cgroup (giới hạn tài nguyên), network, volume.
    
4. **Container** bắt đầu chạy app, lắng nghe trên port 3000.
    
5. Người dùng truy cập `http://localhost:3000` → request đi vào host port 3000 → Docker network → forward tới container port 3000.

---
## Docker Container

Giả sử ta phát triển 1 ứng dụng có 3 thành phần chính: 1 React frontend, 1 Python API và 1 PostgreSQL database. Nếu muốn làm việc với dự án ta phải install Node, Python và PostgreSQL. Nhưng làm sao ta có thể đảm bảo sẽ có version với những người khác cùng team. Làm sao để đảm bảo version của Python (hoặc Node hay database) mà app ta cần không bị ảnh hưởng bởi máy host của mình và làm sao ta quản lý được các xung đột tiềm ẩn --> Docker sẽ là giải pháp tốt. Với việc sử dụng container để cô lập các component, mỗi component sẽ là 1 React frontend, Python API và PostgreSQL database - chạy chung trong những môi trường tách biệt, tách biệt khỏi mọi thứ khác trên máy của ta.

 **Container**: giống như một “thùng chứa” độc lập chứa toàn bộ ứng dụng, thư viện, và các dependency cần thiết -> user ko cần phải cài đặt chúng lên máy host, có thể chia sẻ container cho người khác và chạy ứng dụng bình thường mà không lo bị lỗi. Khác với máy ảo (VM), container không cần chạy cả hệ điều hành riêng, mà dùng chung kernel của host OS -> nhẹ hơn, khởi động nhanh hơn.

- **Container** trong Docker = **một tiến trình (process) hoặc nhóm tiến trình** được chạy trong môi trường **cô lập**.
    
- Container được tạo từ **Docker Image** (là instance của image).
    
- Container **chia sẻ kernel** của host OS, nhưng nhờ **namespace + cgroups** mà chúng hoạt động như một máy độc lập => nhiều container có thể chạy trên cùng 1 hệ thống nhưng không ảnh hưởng lẫn nhau.
	
- là một "môi trường chạy ứng dụng" được tạo từ **image** cộng với một số thành phần bổ sung.
	
- Có thể chạy nhiều container khác từ cùng 1 image.

👉 Nói ngắn gọn: Container = _Image + runtime (namespace, cgroups, filesystem, network)_.

Cụ thể, một **container trong Docker chứa**:

1. **Image layers (read-only)**

- Container được tạo ra từ một **Docker image**.
    
- Image là tập hợp nhiều **layers** chỉ-đọc (read-only) chứa:
    
    - Hệ điều hành tối thiểu (ví dụ: Ubuntu base image).
        
    - Thư viện, dependency.
        
    - Mã nguồn ứng dụng.
        
    - Các file cấu hình (nếu có).
        
- Ví dụ: image `nginx:latest` chứa sẵn hệ điều hành tối thiểu + binary của Nginx.

2. **Writable Layer:**
- Đây là lớp ghi (read-write) riêng của mỗi container.
    
- Mọi thay đổi khi chạy container (thêm/sửa/xóa file) đều nằm ở đây.
    
- **Khi container bị xóa → lớp này cũng biến mất**.
	
- Khi ta chạy một container từ một **Docker image**, Docker sẽ không thay đổi image gốc (read-only).
    
- Thay vào đó, Docker sẽ **tạo thêm một lớp mới ở trên cùng** của image — gọi là **Writable Layer** (hay còn gọi là _container layer_).
    
- Writable Layer là nơi mọi thay đổi trong container được ghi lại, ví dụ:
    
    - Tạo file hoặc thư mục mới.
        
    - Sửa đổi file có sẵn trong image.
        
    - Xóa file hoặc thư mục.

📌 Vì image chỉ đọc (_read-only_), mọi thay đổi bắt buộc phải được lưu vào lớp ghi (_writable_).

3. **Filesystem (kết hợp layers)**

- File system bên trong container = `image layers + writable layer`.
    
- Từ góc nhìn bên trong container, bạn thấy như một file hệ điều hành hoàn chỉnh, nhưng thực ra chỉ là **image + lớp ghi tạm thời**.

4. **Processes (ứng dụng đang chạy)**

- Container không chỉ chứa file, mà còn chứa **process**.
    
- Khi bạn `docker run nginx`, Docker sẽ:
    
    - Khởi tạo filesystem từ image.
        
    - Thêm writable layer.
        
    - Chạy tiến trình `nginx`.
        
- Nếu process này dừng → container cũng dừng.

5. **Networking (virtual network stack)**

- Mỗi container có một **network namespace** riêng (IP, routing table, firewall rules).
    
- Container có thể giao tiếp:
    
    - Với container khác (qua Docker network).
        
    - Với máy host.
        
    - Với Internet (nếu cấu hình).

6. **Isolation (Namespaces + Cgroups)**

- Docker container không "chứa nguyên OS", mà chỉ chạy cách ly nhờ kernel host.
    
- Isolation gồm:
    
    - **Namespaces** → cô lập PID, mạng, user, filesystem.
        
    - **Cgroups** → giới hạn tài nguyên (CPU, RAM, I/O).

**🔍 Ví dụ thực tế**

Giả sử bạn chạy:

```bash
docker run -it ubuntu bash
```

Bên trong container bạn sẽ có:

- **Image layers**: Ubuntu tối thiểu (thư viện libc, bash, apt, …).
    
- **Writable layer**: mọi thay đổi bạn tạo, ví dụ `touch /tmp/test.txt`.
    
- **Process**: `bash` đang chạy (PID 1 trong container).
    
- **Network**: container có IP riêng (ví dụ `172.17.0.2`).
    

Nếu bạn xóa container này, file `/tmp/test.txt` sẽ biến mất, nhưng image `ubuntu` vẫn còn nguyên.

**Kiến trúc nội bộ container:**
- **Namespaces** (tách biệt không gian):
    
    - `PID` → tiến trình độc lập (PID 1 bên trong container).
        
    - `NET` → network riêng (IP, interface, port mapping).
        
    - `MNT` → filesystem riêng (mount points).
        
    - `IPC` → cơ chế liên tiến trình riêng.
        
    - `UTS` → hostname/domain riêng.
        
    - `USER` → ánh xạ user ID/GID.
        
- **cgroups (control groups)**: giới hạn CPU, RAM, I/O.
    
- **Union filesystem (OverlayFS)**: chia sẻ layer giữa các image/container, copy-on-write để tiết kiệm dung lượng.

**Vòng đời container:**
- **Created** → khi dùng `docker create` hoặc `docker run` nhưng chưa start.
    
- **Running** → khi tiến trình PID 1 trong container đang hoạt động.
    
- **Paused** → bị tạm dừng (giữ trạng thái).
    
- **Stopped/Exited** → tiến trình kết thúc.
    
- **Removed** → container bị xóa (`docker rm`).

**Đặc điểm của container**

- **Ephemeral (tạm thời)**: dữ liệu trong writable layer mất khi container bị xóa.
    
- **Portable (di động)**: chạy được trên mọi nơi có Docker Engine.
    
- **Isolated (cô lập)**: process, network, filesystem riêng biệt.
    
- **Lightweight (nhẹ)**: chỉ chứa app + dependency, dùng chung kernel.

---
## So sánh Container và VM
![[Pasted image 20260317160108.png]]

- **Virtual Machine (VM)**
    
    - Chạy trên **Hypervisor** (VD: VMware, VirtualBox, Hyper-V).
        
    - Mỗi VM bao gồm: **hệ điều hành riêng (Guest OS)** + ứng dụng.
        
    - Dùng tài nguyên nặng, vì phải ảo hóa cả phần cứng và OS.
        
- **Container**
    
    - Chạy trên **Docker Engine (hoặc container runtime)**.
        
    - Các container **chia sẻ kernel của Host OS**, nhưng có không gian riêng biệt (namespace, cgroup).
        
    - Không cần cài Guest OS cho mỗi app → nhẹ hơn, khởi động nhanh hơn.

| Tiêu chí                | Container (Docker)                                                                                                   | Virtual Machine (VM)                                                                          |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Hiệu năng               | Nhẹ hơn, boot cực nhanh (vài giây)                                                                                   | Nặng hơn, boot chậm (vài phút), tốn RAM và CPU nhiều                                          |
| Dung lượng              | Nhẹ (MBs)                                                                                                            | Nặng (GBs)                                                                                    |
| Cách ly                 | Trung bình (process, namespace). Chia sẻ kernel host → nếu kernel bị khai thác, tất cả container có thể bị ảnh hưởng | Rất mạnh (OS riêng). An toàn hơn trong môi trường multi-tenant (nhiều khách hàng cùng 1 host) |
| Tài nguyên              | Sử dụng ít                                                                                                           | Sử dụng nhiều                                                                                 |
| Di động (portability)   | Cao (chạy mọi nơi có Docker)                                                                                         | Trung bình                                                                                    |
| Triển khai (deployment) | Nhanh                                                                                                                | Chậm                                                                                          |
| Bảo mật                 | Kém hơn                                                                                                              | Tốt hơn                                                                                       |
| Dùng khi nào            | Microservices, DevOps, CI/CD                                                                                         | Chạy nhiều OS khác nhau, muốn môi trường cách ly mạnh để bảo mật                              |

**Problem khi sử dụng VM** 
- Xung đột version giữa Library, Binary, Runtime cùng cài trên các VM. 
- Không có khả năng độc lập môi trường giữa các ứng dụng. 
- Mất thời gian trong việc triển khai (chuẩn bị OS, cài các library cần thiết, setup môi trường,vv) 
- Khó đảm bảo tính nhất quán của ứng dụng được triển khai (ứng dụng work OK trên một môi trường nhưng không chắc sang môi trường khác chạy bình thường).

**Lợi ích của việc sử dụng Container**

1. **Độc lập với môi trường**: Containers cung cấp một cách để đóng gói ứng dụng và tất cả các dependencies của nó, bao gồm OS, libraries, tools. Nó cho phép ứng dụng chạy một cách độc lập và nhất quán trên bất kỳ môi trường nào. 
2. **Đơn giản hóa quy trình triển khai**: tính nhất quán, tốc độ, thuận tiện là những gì Containerlize mang lại khi so sánh với mô hình truyền thống. 
3. **Quản lý tài nguyên hiệu quả:** triển khai ứng dụng bằng Container cho phép bạn chia sẻ và sử dụng tài nguyên của hệ thống một cách hiệu quả. Bằng cách chạy nhiều container trên cùng một máy chủ vật lý hoặc máy ảo, bạn có thể tận dụng tối đa khả năng tính toán và tài nguyên của hệ thống. 
4. **Linh hoạt và mở rộng**: Containers cho phép bạn dễ dàng mở rộng ứng dụng theo nhu cầu. Bằng cách scale horizontal, ứng dụng có thể mở rộng để đáp ứng workload. Ngoài ra, việc triển khai nhiều version của một ứng dụng cùng lúc cũng trở nên dễ dàng.

---
## Docker Image

- Docker Image là một **mẫu (blueprint)** dùng để tạo container.
    
- Nó chứa:
    
    - Hệ điều hành cơ bản (ví dụ: Ubuntu, Alpine).
        
    - Thư viện và dependency cần thiết.
        
    - Ứng dụng hoặc dịch vụ (Node.js app, MySQL server, Nginx…).
        
    - Cấu hình mặc định (entrypoint, command).

**Đặc điểm**
- **Immutable (bất biến)**: một image sau khi build thì không thay đổi được.
    
- **Layered (đa lớp)**: image được build từ nhiều **layers** chồng lên nhau. Mỗi layer là 1 instruction trong Dockerfile.
    
- **Lightweight (nhẹ)**: vì dùng chung layers giữa nhiều image/container.
    
- **Versioned (phiên bản hóa)**: có thể gắn **tag** (ví dụ: `nginx:1.23`, `nginx:latest`).

**Cấu trúc của Docker Image**

Một image được tạo ra từ **Dockerfile** với nhiều instruction.  
Mỗi instruction tạo ra một **layer**.

Ví dụ: Dockerfile

```bash
FROM ubuntu:20.04        # layer 1
RUN apt-get update       # layer 2
RUN apt-get install -y python3  # layer 3
COPY . /app              # layer 4
CMD ["python3", "/app/app.py"] # chỉ định lệnh mặc định
```

→ Image này có 4 layers (ngoài base image Ubuntu).
📌 **Khi build**: Docker cache từng layer để tăng tốc.  
📌 **Khi chạy container**: Docker thêm 1 **writable layer** trên image.

**Layer trong Docker Image**

- **Read-only layers**: chứa các dữ liệu bất biến (từ Dockerfile).
    
- **Union filesystem**: Docker gom nhiều layer thành 1 file system duy nhất.
    
- **Shared layers**: nhiều image/container có thể dùng chung layer để tiết kiệm dung lượng.

**Đa lớp trong Docker Image**

- Một Docker Image được xây dựng từ **nhiều layer**.
    
- **Mỗi instruction trong Dockerfile → tạo ra một layer mới.**
    
- Các layer được **xếp chồng lên nhau** (stacked).
    
- Layer phía trên có thể nhìn thấy và dùng nội dung của layer phía dưới.

Ví dụ: Giả sử viết Dockerfile cho một app Node.js:

```bash
FROM node:18-alpine          # Layer 1
WORKDIR /app                 # Layer 2
COPY package*.json ./        # Layer 3
RUN npm install              # Layer 4
COPY . .                     # Layer 5
CMD ["node", "server.js"]    # Layer 6
```

👉 Khi build, Docker tạo image gồm **6 layers**:

1. Base image `node:18-alpine`
    
2. Tạo thư mục làm việc `/app`
    
3. Copy file `package.json`
    
4. Cài dependencies (`npm install`)
    
5. Copy code vào
    
6. Lệnh chạy mặc định (`CMD`)

**a. Tái sử dụng cache**

- Nếu bạn build lại image nhưng code thay đổi, Docker **chỉ rebuild từ layer thay đổi trở lên**, các layer trước đó được cache lại.
    
- Ví dụ:
    
    - Bạn chỉ sửa file `server.js`.
        
    - Docker sẽ giữ lại các layer cũ (`npm install`, base image, v.v.) và chỉ rebuild `COPY . .` + `CMD`.
        
    - Build cực nhanh. 🚀

**b. Dung lượng tiết kiệm**

- Các image có thể chia sẻ layer.
    
- Ví dụ:
    
    - `image A` và `image B` đều dùng `FROM node:18-alpine`.
        
    - Máy bạn chỉ lưu **một bản node:18-alpine**, 2 image cùng dùng.

**c. Dễ quản lý và tối ưu**

- Bạn có thể sắp xếp Dockerfile sao cho layer ít thay đổi được đặt **trước** (giữ cache).
    
- Layer hay thay đổi (copy code) đặt **sau cùng**.

---
## Docker Hub
![[Pasted image 20260317160118.png]]
- Ta có thể lưu image trên máy của mình nhưng để chia sẻ Docker image, ta cần 1 nơi để lưu trữ chúng. Docker Hub cung cấp nơi cho ta lưu trữ các image của riêng mình và người khác.
**Docker Hub** là một **Docker Registry** (kho lưu trữ image trực tuyến) chính thức do Docker, Inc. cung cấp.

- Nó giống như **GitHub nhưng dành cho Docker images**.
    
- Bạn có thể **pull image từ Docker Hub về** hoặc **push image của mình lên** để chia sẻ/triển khai.
---
## Docker Registry

- **Docker Registry** là một **hệ thống lưu trữ và phân phối Docker images**.
    
- Nó giống như một **“kho chứa”** (storage) cho images, nơi bạn có thể:
    
    - **Push** (tải lên) image từ máy local.
        
    - **Pull** (tải xuống) image để chạy container.

📌 **So sánh dễ hiểu**:

- Dockerfile → tạo image.
    
- Image → lưu trong **Registry**.
    
- Container → chạy từ image.

Các thành phần liên quan

- **Image**: file template của ứng dụng (read-only).
    
- **Repository (repo)**: tập hợp các image có cùng tên nhưng khác tag.
    
    - Ví dụ: repo `nginx` có `nginx:1.23`, `nginx:1.24`, `nginx:latest`.
        
- **Tag**: nhãn để phân biệt phiên bản image.

**Các loại Docker Registry**

**🔹 1. Public Registry**

- Mọi người đều có thể truy cập và tải image.
    
- Ví dụ:
    
    - **Docker Hub** (mặc định, lớn nhất).
        
    - **GitHub Container Registry**.
        
    - **Quay.io**.

🔹 **2. Private Registry**

- Chỉ cho phép tổ chức/nhóm nội bộ truy cập.
    
- Dùng khi:
    
    - Không muốn public image (bảo mật).
        
    - Cần lưu trữ image custom cho công ty.
        
- Ví dụ:
    
    - **Harbor** (open-source).
        
    - **AWS Elastic Container Registry (ECR)**.
        
    - **Google Artifact Registry (GCP)**.
        
    - **Azure Container Registry (ACR)**.
---
## Docker Compose

- **Docker Compose** là công cụ giúp **định nghĩa và quản lý nhiều container** trong một file cấu hình duy nhất (`docker-compose.yml`).
    
- Nó giúp bạn:
    
    - Khởi động nhiều container chỉ với một lệnh (`docker-compose up`).
        
    - Liên kết các container với nhau (network, volumes).
        
    - Quản lý lifecycle của cả hệ thống dễ dàng.
        

📌 So sánh:

- **Docker CLI**: quản lý container từng cái.
    
- **Docker Compose**: quản lý cả một **ứng dụng nhiều container**.

**Đặc điểm chính của Docker Compose**

- **Dùng YAML file** (`docker-compose.yml`) để mô tả services.
    
- **Multi-container orchestration**: khởi động toàn bộ ứng dụng chỉ với một lệnh.
    
- **Networking tự động**: Compose tạo network riêng, các container trong đó có thể gọi nhau qua **service name**.
    
- **Volume management**: dễ dàng khai báo volume để lưu dữ liệu.
    
- **Environment variables**: hỗ trợ `.env` file để cấu hình động.

**Hạn chế của Docker Compose**

⚠️ Không phải là công cụ orchestration cho **production lớn**.

- Chỉ phù hợp dev/test hoặc small deployment.
    
- Với hệ thống lớn (microservices, scale nhiều node) → dùng **Kubernetes, Docker Swarm, hoặc ECS**.
---
## Dockerfile

- **Dockerfile** là một file text chứa tập hợp **các chỉ thị (instructions)** để Docker biết cách **build ra một image**.
	
- The Dockerfile is the **"source code"** of the image.
    
- Giống như một “công thức nấu ăn”: bạn định nghĩa từng bước → Docker thực hiện → tạo ra image.
    
- Image tạo ra từ Dockerfile có thể dùng để chạy **container**.
![[Pasted image 20260317160144.png]]
---
## Docker Engine

![[Pasted image 20260317160150.png]]

- **Docker Engine** là **nền tảng runtime** (hệ thống chạy/core component) của Docker, nó chịu trách nhiệm **xây dựng, chạy và quản lý các container**.
- Docker Engine thường chạy ở chế độ **daemon (nền)**, thường được gọi là `dockerd`.
- Docker Engine gồm 3 thành phần chính:

| Thành phần                              | Vai trò                    | Giải thích                                                                                |
| --------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------- |
| **Docker Daemon (`dockerd`)**           | Bộ xử lý trung tâm         | Quản lý container, image, network, volume... và lắng nghe API requests.                   |
| **Docker CLI/Docker Client (`docker`)** | Giao diện dòng lệnh        | Công cụ mà người dùng gõ lệnh vào, ví dụ: `docker build`, `docker run`, `docker ps`, v.v. |
| **Docker REST API**                     | Cầu nối giữa CLI và Daemon | Mọi lệnh Docker CLI thực ra gọi tới API này (qua socket hoặc HTTP).                       |

| Thành phần         | Mô tả                                                 |
| ------------------ | ----------------------------------------------------- |
| **containerd**     | Runtime cấp trung, quản lý lifecycle của container.   |
| **runc**           | Runtime cấp thấp, thực thi container theo chuẩn OCI.  |
| **BuildKit**       | Hệ thống build image hiện đại, nhanh và hiệu quả hơn. |
| **overlay2**       | Storage driver phổ biến nhất (layered filesystem).    |
| **bridge network** | Mạng mặc định cho container trên 1 host.              |

Docker Daemon có thể được giao tiếp thông qua:

- **Unix socket:** `/var/run/docker.sock` (mặc định trên Linux)
    
- **TCP socket:** `tcp://0.0.0.0:2375` (có thể bật thủ công)
    
- **Docker context/remote:** cho phép bạn điều khiển một Docker Engine ở máy chủ khác (qua SSH hoặc TLS)
→ Điều khiển Docker Engine từ xa.

Docker Engine có 2 chế độ chính:

|Chế độ|Mô tả|
|---|---|
|**Docker Engine - Community (CE)**|Dành cho người học, nhà phát triển, hoặc môi trường nhỏ. Miễn phí.|
|**Docker Engine - Enterprise (EE)**|Dành cho doanh nghiệp, có hỗ trợ kỹ thuật, bảo mật, và quản lý tập trung.|

---
## Docker Swarm

**Docker Swarm** là **orchestrator (bộ điều phối container)** tích hợp sẵn của Docker, cho phép bạn triển khai nhiều container trên **nhiều máy chủ (nodes)** một cách dễ dàng.
=> Docker Swarm = Cách để chạy Docker container trên nhiều server, tạo thành một “cụm” (cluster).
Một **Swarm cluster** gồm:

- **Manager node**: quản lý cụm, phân phối tác vụ.
    
- **Worker nodes**: nhận tác vụ và chạy container.

**Tại sao cần chạy nhiều container trên nhiều server thay vì chỉ một server?**
Mục tiêu chạy nhiều container trên nhiều server: **Ứng dụng luôn chạy ổn định, mở rộng được, và không bị sập** dù có **rất nhiều người dùng** hoặc **một server bị hỏng**.
=> Chạy nhiều container trên nhiều máy = **phân tán rủi ro + tăng hiệu suất + tăng khả năng chịu tải**.
**⚠️ Vấn đề nếu chỉ chạy trên 1 máy**:
- Nếu máy đó bị mất điện, crash, hoặc lỗi phần cứng → toàn bộ hệ thống **ngừng hoạt động**.
- Một máy có giới hạn CPU, RAM, Disk, Network. Khi lượng truy cập tăng (ví dụ 100k users) thì 1 server không chịu nổi tải.
- Khi bạn muốn cập nhật hệ thống, hoặc Restart server để update kernel → downtime. Nếu bạn có nhiều máy → có thể **bảo trì từng máy** mà hệ thống vẫn chạy.
- Khi bạn muốn **thêm container** để chia tải (VD: 10 backend instances): Trên 1 máy, bạn bị giới hạn tài nguyên. Trên nhiều máy → dễ scale out (mở rộng ngang).
--> Đây là nơi **Docker Swarm** hoặc **Kubernetes** phát huy tác dụng.

| Tiêu chí                          | **Docker Compose**                                     | **Docker Swarm**                                                                 |
| --------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------- |
| **Mục đích**                      | Dùng để **chạy nhiều container trên 1 máy** (dev/test) | Dùng để **chạy nhiều container trên nhiều máy** (production nhỏ hoặc trung bình) |
| **File cấu hình**                 | `docker-compose.yml`                                   | `docker-stack.yml` (rất giống Compose)                                           |
| **Quy mô**                        | Cục bộ (local)                                         | Phân tán (cluster)                                                               |
| **Tự phục hồi container**         | ❌ Không                                                | ✅ Có                                                                             |
| **Cân bằng tải (Load Balancing)** | ❌ Không                                                | ✅ Có sẵn                                                                         |
| **Networking**                    | Chỉ trong 1 máy                                        | Overlay network cho nhiều máy                                                    |
| **Mức độ phức tạp**               | Dễ                                                     | Trung bình                                                                       |
| **Dùng cho môi trường**           | Phát triển (dev/test)                                  | Sản xuất nhỏ đến vừa                                                             |
🧠 _Hiểu nôm na_:  
Compose = local orchestrator → dành cho 1 máy.  
Swarm = cluster orchestrator → dành cho nhiều máy (nhưng vẫn dùng cú pháp gần giống Compose).

| Tiêu chí                              | **Docker Swarm**                 | **Kubernetes**                                      |
| ------------------------------------- | -------------------------------- | --------------------------------------------------- |
| **Độ phức tạp**                       | Dễ triển khai, dễ hiểu           | Khá phức tạp, cần nhiều thành phần                  |
| **Khả năng mở rộng (scaling)**        | Nhanh, đơn giản (nhưng giới hạn) | Rất mạnh, linh hoạt                                 |
| **High Availability (HA)**            | Có, nhưng đơn giản               | Rất mạnh, hỗ trợ đầy đủ                             |
| **Load balancing**                    | Có, nhưng cơ bản                 | Cao cấp hơn (Ingress, Service mesh, v.v.)           |
| **Monitoring, Logging, Auto-healing** | Cơ bản                           | Rất mạnh (Prometheus, Grafana, etc.)                |
| **Hệ sinh thái & cộng đồng**          | Hạn chế                          | Rất lớn, tiêu chuẩn công nghiệp                     |
| **Hỗ trợ Cloud providers**            | Ít                               | Gần như tất cả đều hỗ trợ (AWS EKS, GKE, AKS, v.v.) |
| **Mức sử dụng thực tế**               | Nhỏ, demo, startup               | Production ở quy mô lớn                             |

---
# Docker Command

## Dockerfile

**Cấu trúc cơ bản:**

```dockerfile
# Cấu trúc tổng quát
# Base image
FROM node:18-alpine

# Metadata
LABEL maintainer="vuong@example.com"

# Working directory
WORKDIR /app

# Copy only package files first (tối ưu cache)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy remaining source code
COPY . .

# Environment variables
ENV PORT=3000

# Expose port
EXPOSE 3000

# Command to start the app
CMD ["npm", "start"]
```

**Cấu trúc chi tiết từng phần:**

1. `FROM`: Chọn image nào để tải xuống và sử dụng.

2. `LABEL`: Thêm **metadata** cho image, như người tạo, mô tả, phiên bản.

```dockerfile
LABEL maintainer="Vuong <vuong@example.com>"
LABEL version="1.0"
LABEL description="Simple Node.js app"
```

3. `WORKDIR`: Thiết lập **thư mục làm việc** bên trong container. Tất cả các lệnh tiếp theo (`RUN`, `COPY`, `CMD`, …) sẽ thực hiện tại thư mục này. Nếu không dùng `WORKDIR` thì mặc định Docker sẽ dùng thư mục gốc `/` trong image.

4. `COPY` và `ADD`: Dùng để sao chép file từ **máy host** vào thư mục gốc hoặc thư mục WORKDIR ở trong **image**.

```dockerfile
# Copy toàn bộ project ở thư mục hiện tại vào trong thư mục làm việc (trong WORKDIR hoặc thư mục gốc `/`) của image (ngoại trừ các file được liệt kê trong .dockerignore)
COPY . .               

# copy file app.py ở thư mục host hiện tại vào thư mục app bên trong image
COPY app.py /app       

# Copy tất cả file `.py` trong thư mục hiện tại vào `/app`
COPY *.py /app/
```

Khác nhau:

| Lệnh   | Chức năng đặc biệt                             |
| ------ | ---------------------------------------------- |
| `COPY` | Chỉ copy file                                  |
| `ADD`  | Có thể giải nén file `.tar` và tải file từ URL |

Khuyến nghị: **Luôn dùng `COPY`** trừ khi thật sự cần tính năng đặc biệt của `ADD`.

5. `RUN`: Chạy **lệnh trong quá trình build image** (tạo layer mới).

👉 Lưu ý:

- Mỗi lệnh `RUN` tạo **một layer** mới.
    
- Để tối ưu kích thước image, nên **gộp nhiều lệnh** vào một dòng:

```dockerfile
RUN apt-get update && apt-get install -y \
    python3 \
    curl && \
    rm -rf /var/lib/apt/lists/*
```

- Dấu `\`:  Chỉ dùng để **xuống dòng cho dễ đọc code**. Không bắt buộc, chỉ là viết đẹp, dễ maintain Dockerfile.
- `&&`: Dùng để nối hai lệnh. Lệnh phía sau **chỉ chạy khi lệnh trước thành công**. Nếu lệnh 1 fail → dừng build luôn → tránh lỗi build sai.

6. `EXPOSE`: Khai báo **cổng mà container sẽ lắng nghe**, map 1 cổng vào 1 container. Lưu ý cổng này không phải port của laptop của mình.


7. `CMD` và `ENTRYPOINT`: 
- **CMD**: Xác định **lệnh mặc định (default command)** sẽ được thực thi khi container khởi động. **Có thể bị ghi đè** khi thêm tham số trong lệnh  `container run`.

```dockerfile
FROM ubuntu:latest
CMD ["echo", "Hello from CMD"]
```

```shell
# Chạy:
docker run myimage
# → In ra: Hello from CMD

# Nhưng nếu chạy:
docker run myimage echo "Hi"
# → In ra: Hi 
# → `CMD` bị ghi đè bởi lệnh `echo "Hi"`.
```

- **ENTRYPOINT:** Xác định command chính (main process) của container, kể cả khi ta truyền thêm tham số. Tham số truyền thêm sẽ **bổ sung** vào lệnh ENTRYPOINT, **không ghi đè**.

```dockerfile
FROM ubuntu:latest
ENTRYPOINT ["echo", "Hello"]
```

```shell
docker run myimage
# → In ra: Hello

docker run myimage World
# → In ra: Hello World 
# → `World` được thêm vào sau lệnh `ENTRYPOINT`, chứ không ghi đè.
```

- Kết hợp sử dụng `CMD` và `ENTRYPOINT`:

```dockerfile
FROM ubuntu:latest
ENTRYPOINT ["echo"]
CMD ["Hello World"]
```

```shell
docker run myimage
# → In ra: Hello World

docker run myimage "Hi there"
# → In ra: Hi there
# → `ENTRYPOINT` là cố định (`echo`),  
# → `CMD` cung cấp tham số mặc định (`Hello World`) nhưng có thể ghi đè.
```

8. `ENV`: khai báo biến môi trường trong image. Có thể truy cập bằng `process.env.PORT` (Node.js) hoặc `$PORT` trong shell.

9. `ARG`: 
- Khai báo **biến build-time**, truyền vào và chỉ tồn tại trong quá trình build image. Khác với `ENV` là biến tồn tại cả khi container chạy (runtime). 
- **Phạm vi theo từng stage** (multi-stage build): `ARG` khai báo trước `FROM` chỉ dùng được cho `FROM`, mỗi stage sau `FROM` cần khai báo lại `ARG` nếu muốn dùng
- `ARG` lưu lại trong **lịch sử layer của image** (`docker history`), ai inspect image cũng xem được → **không dùng ARG cho password, API key**

```dockerfile
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}
```

Truyền khi build

```bash
docker build --build-arg NODE_VERSION=20 -t myapp .
```

10. `.dockerignore`

Không phải là lệnh trong Dockerfile, nhưng **rất quan trọng**.

Tạo file `.dockerignore` để **bỏ qua file không cần copy vào image** (giống `.gitignore`).

Ví dụ:

```
node_modules
.git
.env
Dockerfile
README.md
```

11. `VOLUME`: khai báo thư mục dữ liệu mà Docker sẽ lưu trữ độc lập với container, khi container bị xoá, dữ liệu trong volume vẫn **không mất**.

```dockerfile
VOLUME ["/path/in/container"]
# hoặc
VOLUME /path/in/container
```

12. `USER`: chạy container với user không phải root. Mặc định, các container Docker **chạy bằng user `root`**, điều này **rất nguy hiểm** nếu có lỗ hổng bảo mật (vì container có thể can thiệp hệ thống host). Dùng `USER` để cấp phép và giới hạn quyền truy cập.

```dockerfile
USER <username>[:<group>]
```

13. **Mỗi Stage trong Dockerfile được xác định như thế nào?**

Trong **Multi-stage Build**, một **Stage (giai đoạn build)** được xác định bắt đầu bằng **một từ khóa `FROM`** và kéo dài liên tục cho đến **ngay trước từ khóa `FROM` tiếp theo** (hoặc đến hết file Dockerfile).

Mỗi lần xuất hiện từ khóa `FROM`, Docker hiểu rằng bạn đang khởi tạo một môi trường build độc lập hoàn toàn với một hệ thống tệp mới tinh.

Hai cách định danh (gọi tên) một Stage:

**Cách 1**: Đặt tên tường minh bằng từ khóa `AS <tên_stage>` (Khuyên dùng):

```dockerfile
# --- BẮT ĐẦU STAGE 1 (Tên: builder) ---
FROM golang:1.23-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -o server main.go

# --- BẮT ĐẦU STAGE 2 (Stage cuối cùng -> tạo ra Image đích) ---
FROM alpine:3.20
WORKDIR /root/
# Chỉ trích xuất đúng file nhị phân đã biên dịch từ stage "builder"
COPY --from=builder /app/server .
CMD ["./server"]
```

**Cách 2:** Đánh chỉ số tự động bắt đầu từ `0` (Nếu không dùng `AS`):

- Stage đầu tiên (`FROM` thứ nhất) có chỉ số là **`0`** (`COPY --from=0 ...`).
- Stage thứ hai (`FROM` thứ hai) có chỉ số là **`1`** (`COPY --from=1 ...`), cứ thế tăng dần.
- _Hạn chế:_ Nếu sau này bạn chèn thêm một `FROM` mới vào giữa file, toàn bộ chỉ số phía sau bị lệch, nên thực tế luôn dùng `AS <tên>` để tránh lỗi.

```ad-warning
## Những quy tắc cần nhớ về Multi-Stage

- **Chỉ Stage cuối cùng mới trở thành Image kết quả:** Tất cả các stage phía trước (như `builder` chứa trình biên dịch, mã nguồn thô, thư viện build...) đều bị loại bỏ khỏi image cuối cùng, trừ những file bạn chủ động kéo sang bằng `COPY --from=<tên_stage>`.
  
- **Biến `ARG` bị ngắt phạm vi (Scope) qua mỗi Stage:** Một biến `ARG` khai báo bên trong Stage 1 sẽ mất hiệu lực khi sang `FROM` của Stage 2. Nếu muốn dùng chung `ARG` cho nhiều stage, bạn phải khai báo `ARG` đó **nằm phía trên `FROM` đầu tiên** (Global ARG) và gọi lại tên `ARG` đó bên trong stage cần dùng.

- **Build dừng ở một Stage cụ thể:** Khi chạy lệnh build, bạn có thể chỉ định dừng lại ở một stage bất kỳ (ví dụ để chạy unit test hoặc debug) bằng cờ `--target`: `docker build --target builder -t my-app:build-env .`

```

---
## Build image

```shell
docker build -t <image_name>:<tag> <path_to_dockerfile>
```

Ví dụ: 

```shell
docker build -t myapp:latest .
```

👉 Dấu `.` nghĩa là **build trong thư mục hiện tại** (chứa Dockerfile).

| Nhóm chức năng                           | Option                      | Mô tả chi tiết                                                                                                    | Ví dụ minh họa                                   |
| ---------------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| 🏷 **Đặt tên & gán tag**                 | `-t, --tag`                 | Gán tên và tag cho image (có thể dùng nhiều lần)                                                                  | `docker build -t myapp:latest -t myapp:v1 .`     |
| 📄 **Chọn Dockerfile**                   | `-f, --file`                | Chỉ định đường dẫn/tên file Dockerfile (nếu tên file không phải là `Dockerfile` hoặc file nằm trong thư muc khác) | `docker build -f ./Dockerfile.dev .`             |
| 📁 **Chỉ định context**                  | _(tham số cuối cùng)_       | Context là thư mục chứa Dockerfile và tài nguyên build                                                            | `docker build -t myapp .`                        |
| 🧱 **Không dùng cache**                  | `--no-cache`                | Bỏ qua toàn bộ cache trong quá trình build                                                                        | `docker build --no-cache -t myapp .`             |
| ⚡ **Dùng cache (mặc định)**              | `--cache-from`              | Dùng image đã có làm nguồn cache (tăng tốc build CI/CD)                                                           | `docker build --cache-from myapp:latest .`       |
| ⚙️ **Biến môi trường build**             | `--build-arg <key>=<value>` | Truyền biến ARG vào Dockerfile                                                                                    | `docker build --build-arg NODE_ENV=prod .`       |
| 🔍 **In chi tiết quá trình build**       | `--progress=plain`          | Hiển thị log dạng đầy đủ (thay vì dạng gọn gàng)                                                                  | `docker build --progress=plain .`                |
| 🚀 **Bật BuildKit**                      | `DOCKER_BUILDKIT=1` _(env)_ | Sử dụng BuildKit (build nhanh hơn, tối ưu cache)                                                                  | `DOCKER_BUILDKIT=1 docker build .`               |
| 🧰 **Đặt tên builder**                   | `--builder <name>`          | Chỉ định builder cụ thể (khi dùng BuildKit hoặc Docker Buildx)                                                    | `docker build --builder mybuilder .`             |
| 🧩 **Giới hạn tài nguyên build**         | `--memory`, `--cpus`        | Giới hạn RAM hoặc CPU khi build                                                                                   | `docker build --memory 2g --cpus 2 .`            |
| 🧭 **Chọn nền tảng build**               | `--platform`                | Dành cho cross-build (ví dụ build ARM trên máy x86)                                                               | `docker build --platform linux/arm64 -t myapp .` |
| 🪄 **Đặt output cho build**              | `--output`                  | Xuất kết quả build ra file/thư mục thay vì image                                                                  | `docker build --output ./out .`                  |
| 📦 **Đặt label cho image**               | `--label <key>=<value>`     | Gắn metadata cho image (ví dụ tác giả, version)                                                                   | `docker build --label maintainer="Vuong" .`      |
| 🧹 **Dọn cache sau khi build**           | `--rm` _(mặc định=true)_    | Tự động xóa container tạm khi build xong                                                                          | `docker build --rm=false .`                      |
| 🧾 **Xem lại các layer được build**      | `--quiet`, `-q`             | Chỉ in ra ID image sau khi build (ẩn log)                                                                         | `docker build -q -t myapp .`                     |
| 🔐 **Xác thực khi pull base image**      | `--pull`                    | Luôn tải base image mới nhất (bỏ cache cũ)                                                                        | `docker build --pull .`                          |
| 🧩 **Chỉ định target trong multi-stage** | `--target <stage_name>`     | Chỉ build đến stage cụ thể trong multi-stage Dockerfile                                                           | `docker build --target builder .`                |
| 🪪 **Thiết lập SSH key (BuildKit)**      | `--ssh default`             | Cho phép truyền SSH key khi build (dùng Git private repo)                                                         | `docker build --ssh default .`                   |
| 💾 **Lưu log build ra file**             | `> build.log` _(redirect)_  | Lưu lại toàn bộ log build để kiểm tra sau                                                                         | `docker build -t myapp . > build.log`            |


### Lưu ý về quy tắc đặt tên image
- Cú pháp chuẩn nên dùng:
```
[registry-hostname]/[namespace or username]/[repository-name]:[tag]
```

| Thành phần                | Bắt buộc                         | Ý nghĩa                                                                        | Ví dụ                                         |
| ------------------------- | -------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------- |
| `registry-hostname`       | ❌ Tuỳ chọn                       | Tên máy chủ chứa image (ví dụ: Docker Hub, AWS ECR, GitHub Container Registry) | `docker.io`, `ghcr.io`, `registry.gitlab.com` |
| `namespace` or `username` | ✅ Bắt buộc nếu push lên registry | Thường là **tên tài khoản Docker Hub** hoặc **tên nhóm**                       | `nqvuong23`                                   |
| `repository-name`         | ✅ Bắt buộc                       | Tên của image (cùng là tên repo name)                                          | `myapp`, `backend`, `health_service`          |
| `tag`                     | ❌ Tuỳ chọn (mặc định `latest`)   | Phiên bản hoặc nhánh của image                                                 | `v1.0`, `prod`, `dev`                         |
- Không được chứa chữ in hoa hoặc ký tự đặc biệt trong tên image
- Docker sẽ tự động chọn registry `docker.io` nếu ta không chỉ định rõ
- Nếu image không có tag → Docker sẽ mặc định là `:latest`
- Một số ví dụ đặt tên image nên dùng:

|Mục đích|Tên image gợi ý|Ghi chú|
|---|---|---|
|Backend API|`nqvuong23/health-api:1.0.0`|Có version rõ ràng|
|Frontend React|`nqvuong23/health-web:latest`|Gọn gàng, dễ nhớ|
|Database custom|`nqvuong23/mysql-init:prod`|Phân biệt môi trường|
|Multi-service|`nqvuong23/medapp-backend:v2.3`, `nqvuong23/medapp-frontend:v2.3`|Dễ dùng cho CI/CD

---
## Quản lý image sau khi build

🧭 **1. Liệt kê & xem thông tin image**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker images`|Liệt kê tất cả image đang có trong local|`docker images`|
|`docker image ls`|Tương tự `docker images` (cú pháp chuẩn mới)|`docker image ls`|
|`docker image ls -a`|Hiển thị cả image trung gian (intermediate layers)|`docker image ls -a`|
|`docker images --digests`|Hiển thị digest (SHA256 ID) của image|`docker images --digests`|
|`docker inspect <image>`|Xem chi tiết cấu hình, layer, environment,…|`docker inspect myapp:latest`|
|`docker image inspect <image>`|Tương tự, cú pháp mới|`docker image inspect myapp`|
|`docker history <image>`|Xem các layer được build của image|`docker history myapp:latest`|
|`docker image ls --format "{{.Repository}}:{{.Tag}}\t{{.Size}}"`|Hiển thị có định dạng tùy chỉnh (ví dụ: tên + dung lượng)|—|

🏷️ **2. Đặt tên, tag và copy image**

| Lệnh                                               | Mô tả                                              | Ví dụ                                     |
| -------------------------------------------------- | -------------------------------------------------- | ----------------------------------------- |
| `docker tag <source_img>:<tag> <target_img>:<tag>` | Gắn tên/tag mới cho image                          | `docker tag myapp:latest myrepo/myapp:v1` |
| `docker image tag <src>:<tag> <target>:<tag>`      | Cú pháp mới, tương đương                           | `docker image tag myapp myrepo/myapp:v2`  |
| `docker image rename <old> <new>`                  | (Docker Desktop hỗ trợ) Đổi tên image trực tiếp    | `docker image rename oldname newname`     |
| `docker save -o <file>.tar <image>`                | Xuất image ra file `.tar` (backup hoặc chuyển máy) | `docker save -o myapp.tar myapp:latest`   |
| `docker load -i <file>.tar`                        | Nạp lại image từ file `.tar`                       | `docker load -i myapp.tar`                |

**🧹 3. Xóa image và dọn dẹp không cần thiết**

| Lệnh                             | Mô tả                                                 | Ví dụ                            |
| -------------------------------- | ----------------------------------------------------- | -------------------------------- |
| `docker rmi <image>`             | Xóa image theo tên hoặc ID                            | `docker rmi myapp:latest`        |
| `docker rmi $(docker images -q)` | Xóa **tất cả image** trong hệ thống                   | `docker rmi $(docker images -q)` |
| `docker image rm <image>`        | Cú pháp chuẩn mới, tương đương `docker rmi`           | `docker image rm myapp`          |
| `docker image prune`             | Xóa các image **không được dùng** bởi container nào   | `docker image prune`             |
| `docker image prune -a`          | Xóa **tất cả image không dùng**, kể cả trung gian     | `docker image prune -a`          |
| `docker system prune`            | Dọn container, image, network, build cache không dùng | `docker system prune`            |
| `docker system prune -a`         | Dọn toàn bộ dữ liệu Docker không dùng (⚠️ rất mạnh)   | `docker system prune -a`         |

📦 **4. Kiểm tra dung lượng & tối ưu hóa**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker system df`|Xem tổng dung lượng image, container, volume, cache|`docker system df`|
|`docker image ls --filter dangling=true`|Lọc ra image "mồ côi" (dangling images)|`docker image ls --filter dangling=true`|
|`docker image prune --filter "until=24h"`|Xóa image không dùng quá 24h|`docker image prune --filter "until=24h"`|
|`docker builder prune`|Xóa cache build cũ|`docker builder prune`|
|`docker builder prune -a`|Xóa toàn bộ cache build|`docker builder prune -a`|

🧩 **6. Kiểm tra mối quan hệ giữa image và container**

| Lệnh                                     | Mô tả                                   | Ví dụ                                         |
| ---------------------------------------- | --------------------------------------- | --------------------------------------------- |
| `docker ps -a --filter ancestor=<image>` | Liệt kê các container được tạo từ image | `docker ps -a --filter ancestor=myapp:latest` |
| `docker inspect <container> grep Image`  | Xem image mà container đang dùng        |                                               |

---
## Push & Pull image từ Docker Hub

| Lệnh                                               | Mô tả                                                                    | Ví dụ                                               |
| -------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------- |
| `docker login`                                     | Đăng nhập Docker Hub hoặc registry khác                                  | `docker login` (Docker Hub), `docker login ghcr.io` |
| `docker logout`                                    | Đăng xuất khỏi registry hiện tại                                         | `docker logout`                                     |
| `docker system info \| grep Username`              | Xem thông tin user sau khi dùng `docker login`                           |                                                     |
| `docker push <username>/<image>:<tag>`             | Đẩy image lên Docker Hub có repository tên là `<username>/<image>:<tag>` | `docker push nqvuong23/myapp:v1`                    |
| `docker pull <username>/<image>:<tag>`             | Tải image từ registry về                                                 | `docker pull nginx:latest`                          |
| `docker push --all-tags <image>`                   | Push tất cả các tag của cùng một image                                   | `docker push --all-tags nqvuong23/myapp`            |
| `docker search <keyword>`                          | Tìm image public trên Docker Hub                                         | `docker search nginx`                               |
| `docker tag <source_img>:<tag> <target_img>:<tag>` | Ko tạo thêm image mới, chỉ thêm tên/tag mới và tham chiếu tới image      | `docker tag myapp:latest myrepo/myapp:v1`           |
| `docker image tag <src>:<tag> <target>:<tag>`      | Cú pháp mới, tương đương                                                 | `docker image tag myapp myrepo/myapp:v2`            |
⚙️ **Một số quy tắc khi push/pull**
- Khi push lên Docker Hub, ta **phải đăng nhập trước bằng `docker login`**.
- Docker sẽ tự động chọn registry `docker.io` nếu ta không chỉ định rõ
- Nếu image không có tag → Docker sẽ mặc định là `:latest`
- Trong lệnh **push/pull**, `username/image:tag` chính là tên repo trên docker hub, mà muốn đẩy lên repo này thì image phải có tên giống với tên repo, nếu có sẵn 1 image mà muốn push lên 1 repo thì trước tiên dùng lệnh **tag** để đổi tên/tag image nếu khác tên, rồi mới push lên.
---
## Run Container

- Tạo và chạy 1 container mới từ image
```shell
docker run [OPTIONS] IMAGE [COMMAND] [ARGS...]
```

- Ví dụ:
```shell
docker run -d --name <container_name> -p 8080:80 <image_name>
```

- Port `8080` là port của host (gọi API hoặc HTTP Request tới cổng này).
- Port `80` là port của container (chương trình được đóng gói chạy và lắng nghe ở cổng này).

| **Nhóm thao tác**               | **Option**                                   | **Mô tả chi tiết**                                      | **Ví dụ minh họa**                              |
| ------------------------------- | -------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------- |
| **Đặt tên container**           | `--name CONTAINER_NAME`                      | Gán tên cho container (mặc định Docker tự sinh)         | `docker run --name myweb nginx`                 |
| **Mount thư mục / volume**      | `-v HOST_PATH:CONTAINER_PATH` hoặc `--mount` | Gắn thư mục host vào container (dữ liệu persistent)     | `docker run -v /data:/var/www/html nginx`       |
| **Mapping cổng host–container** | `-p HOST_PORT:CONTAINER_PORT`                | Cho phép truy cập từ host vào container qua cổng cụ thể | `docker run -p 8080:80 nginx`                   |
| **Chạy ở nền (background)**     | `-d`                                         | Chạy container dạng detached (background mode)          | `docker run -d -p 8080:80 nginx`                |
| **Tự động restart**             | `--restart=always`                           | Tự khởi động lại container khi lỗi hoặc reboot máy      | `docker run -d --restart=always myapp`          |
| **Chạy lệnh bên trong image**   | `[COMMAND] [ARGS...]`                        | Ghi đè CMD mặc định trong image                         | `docker run ubuntu echo "Hello"`                |
| **Truy cập terminal container** | `-it`                                        | Chạy container ở chế độ tương tác có terminal           | `docker run -it ubuntu bash`                    |
| **Tự xóa sau khi dừng**         | `--rm`                                       | Container bị xóa tự động khi thoát                      | `docker run --rm ubuntu echo "done"`            |
| **Kết nối network tùy chỉnh**   | `--network NETWORK_NAME`                     | Gắn container vào một mạng do bạn tạo                   | `docker run --network mynet myapp`              |
| **Thiết lập biến môi trường**   | `-e KEY=VALUE`                               | Truyền ENV vào container                                | `docker run -e NODE_ENV=production mybackend`   |
| **Giới hạn tài nguyên**         | `--memory`, `--cpus`                         | Giới hạn CPU và RAM container được phép dùng            | `docker run --memory="512m" --cpus="1.0" myapp` |
| **Gắn volume theo tên**         | `-v volume_name:/container/path`             | Gắn volume đã tạo bằng `docker volume create`           | `docker run -v mydata:/var/lib/mysql mysql`     |
| **Đặt tag khi chạy**            | `IMAGE:TAG`                                  | Chạy image theo tag cụ thể                              | `docker run nginx:1.25`                         |
| **Gắn IP hoặc hostname**        | `--hostname`, `--add-host`                   | Thiết lập hostname hoặc host mapping                    | `docker run --hostname web01 myapp`             |

**Các lệnh quản lý container sau khi run**

| **Nhóm thao tác**                             | **Option**                                    | **Mô tả chi tiết**                                | **Ví dụ minh họa**                                      |
| --------------------------------------------- | --------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------- |
| **Kiểm tra logs**                             | `docker logs [OPTIONS] <container id/name>`   | Xem log đầu ra của container                      | `docker logs -f myweb`                                  |
| **Kiểm tra container đang chạy**              | `docker ps`                                   | Liệt kê container đang hoạt động                  | `docker ps`                                             |
| **Kiểm tra tất cả container (kể cả stopped)** | `docker ps -a`                                | Hiển thị cả container đã dừng                     | `docker ps -a`                                          |
| **Tạm dừng container**                        | `docker pause <container id/name>`            | Tạm ngừng tiến trình container                    | `docker pause myweb`                                    |
| **Tiếp tục container**                        | `docker unpause <container id/name>`          | Tiếp tục container đã pause                       | `docker unpause myweb`                                  |
| **Khởi động container**                       | `docker start <container id/name>`            | Khởi động container                               | `docker start myweb`                                    |
| **Khởi động lại container**                   | `docker restart <container id/name>`          | Dừng và khởi động lại container                   | `docker restart myweb`                                  |
| **Dừng container**                            | `docker stop <container id/name>`             | Dừng container an toàn                            | `docker stop myweb`                                     |
| **Xóa container**                             | `docker rm [OPTIONS] <container id/name>`     | Xóa container đã dừng                             | `docker rm myweb`                                       |
| **Force remove container đang chạy**          | `docker rm -f <container id/name>`            | Dừng và xóa container cùng lúc                    | `docker rm -f myweb`                                    |
| **Xem thông tin chi tiết container**          | `docker inspect <container id/name>`          | Hiển thị metadata, cấu hình, volume, network,…    | `docker inspect myweb`                                  |
| **Vào shell container đang chạy**             | `docker exec -it <container id/name> bash/sh` | Mở terminal trong container đang chạy             | `docker exec -it myweb bash` (muốn thoát thì gõ `exit`) |
| **Copy file hoặc thư mục**                    | `docker cp <source> <destination>`            | copy file hoặc thư mục giữa container và máy host | `docker cp config.json mycontainer:/app/`               |

---
## Docker Storage

1. **Tổng quan về các loại storage trong Docker**

| Loại storage    | Nơi lưu trữ                         | Đặc điểm chính                                   | Khi nào nên dùng                                               |
| --------------- | ----------------------------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| **Volume**      | `/var/lib/docker/volumes`           | Do Docker quản lý, tách biệt với host            | Dữ liệu cần lưu bền vững giữa các container                    |
| **Bind mount**  | Thư mục trên host (do bạn chỉ định) | Host và container chia sẻ cùng một thư mục       | Khi cần truy cập trực tiếp file hệ thống host (ví dụ code dev) |
| **tmpfs mount** | RAM                                 | Chỉ tồn tại trong bộ nhớ, mất khi container dừng | Dữ liệu tạm thời, nhạy cảm, cần tốc độ cao                     |

2. Các lệnh làm việc với **Volume**

| Lệnh                                                    | Mô tả                                                      | Ví dụ                                                       |
| ------------------------------------------------------- | ---------------------------------------------------------- | ----------------------------------------------------------- |
| `docker volume create <name>`                           | Tạo volume mới                                             | `docker volume create mydata`                               |
| `docker volume ls`                                      | Liệt kê tất cả volume                                      | `docker volume ls`                                          |
| `docker volume inspect <name>`                          | Xem thông tin chi tiết (đường dẫn, container đang dùng, …) | `docker volume inspect mydata`                              |
| `docker volume rm <name>`                               | Xóa 1 volume                                               | `docker volume rm mydata`                                   |
| `docker volume prune`                                   | Xóa tất cả volume **không còn gắn với container nào**      | `docker volume prune -f`                                    |
| `docker run -v <volume_name>:<path_in_container>`       | Gắn volume vào container                                   | `docker run -v mydata:/app/data myimage`                    |
| `docker run --mount source=<volume_name>,target=<path>` | Gắn volume với cú pháp mới (khuyến nghị)                   | `docker run --mount source=mydata,target=/app/data myimage` |
3. Các lệnh làm việc với **Bind Mount**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker run -v <path_host>:<path_container>`|Gắn thư mục trên host vào container|`docker run -v /home/user/logs:/app/logs myimage`|
|`docker run --mount type=bind,source=<path_host>,target=<path_container>`|Cú pháp mới, rõ ràng hơn|`docker run --mount type=bind,source="$(pwd)"/src,target=/usr/src/app myimage`|
|`docker inspect <container>`|Xem chi tiết các bind mount đang gắn|`docker inspect mycontainer`|
|`docker compose` (YAML)|Cấu hình bind mount trong Compose|`yaml volumes: - ./data:/app/data`|

> ⚠️ _Bind mount không được Docker quản lý_, nên nếu bạn xóa container thì dữ liệu vẫn nằm trên host.


4. Các lệnh làm việc với **tmpfs mount**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker run --tmpfs <path>`|Mount thư mục tạm vào RAM|`docker run --tmpfs /app/cache myimage`|
|`docker run --mount type=tmpfs,target=<path>`|Cú pháp mới (nên dùng)|`docker run --mount type=tmpfs,target=/app/cache myimage`|

5. **Kiểm tra, quản lý dung lượng storage tổng thể**

| Lệnh                     | Mô tả                                                  | Ví dụ                    |
| ------------------------ | ------------------------------------------------------ | ------------------------ |
| `docker system df`       | Thống kê dung lượng chiếm bởi image, container, volume | `docker system df`       |
| `docker system prune`    | Xóa container/image/volume **không còn dùng**          | `docker system prune `   |
| `docker container prune` | Xóa container đã dừng                                  | `docker container prune` |
| `docker image prune`     | Xóa image không còn dùng                               | `docker image prune`     |
| `docker builder prune`   | Xóa cache của quá trình build image                    | `docker builder prune`   |

6. **Một số mẹo tối ưu khi làm việc với storage**

|Mẹo|Lợi ích|
|---|---|
|Dùng `--mount` thay vì `-v`|Cú pháp rõ ràng, dễ đọc & tránh lỗi|
|Dùng volume thay vì bind mount trong production|Volume ổn định, Docker tự quản lý đường dẫn|
|Dọn dẹp thường xuyên với `docker system prune`|Giải phóng dung lượng ổ cứng|
|Sử dụng tên volume có ý nghĩa|Dễ quản lý, tránh nhầm dữ liệu|

---
## Docker Network

1. **Tổng quan về Docker Network**

| Loại network          | Đặc điểm                                                                  | Khi nào dùng                                      |
| --------------------- | ------------------------------------------------------------------------- | ------------------------------------------------- |
| **bridge** (mặc định) | Container cùng bridge có thể giao tiếp với nhau qua tên container hoặc IP | Dùng khi chạy nhiều container trên cùng máy       |
| **host**              | Container chia sẻ cùng network với host (không có IP riêng)               | Dùng khi cần hiệu năng cao, không cần cô lập mạng |
| **none**              | Container không có mạng (isolation hoàn toàn)                             | Dùng cho container chạy độc lập, không cần mạng   |
| **overlay**           | Kết nối container giữa nhiều host Docker (Swarm mode)                     | Dùng trong môi trường cluster                     |
| **macvlan**           | Container nhận IP thật trong mạng vật lý (LAN)                            | Dùng khi cần container xuất hiện như máy vật lý   |

2. **Các lệnh quản lý network cơ bản**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker network ls`|Liệt kê tất cả network hiện có|`docker network ls`|
|`docker network inspect <network>`|Xem chi tiết cấu hình network (driver, container đang kết nối, subnet, IP,...)|`docker network inspect bridge`|
|`docker network create <name>`|Tạo một network mới với driver mặc định (bridge)|`docker network create mynet`|
|`docker network create --driver <driver> <name>`|Tạo network với driver cụ thể (bridge, host, overlay, ...)|`docker network create --driver bridge appnet`|
|`docker network rm <name>`|Xóa 1 network|`docker network rm mynet`|
|`docker network prune`|Xóa tất cả network không còn container nào kết nối|`docker network prune -f`|
3. **Kết nối và ngắt kết nối container với network**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker run --network <network>`|Tạo container mới và gắn vào network cụ thể|`docker run -d --network mynet --name web nginx`|
|`docker network connect <network> <container>`|Gắn một container đang chạy vào network khác|`docker network connect mynet mydb`|
|`docker network disconnect <network> <container>`|Ngắt container khỏi network|`docker network disconnect mynet mydb`|

4. **Tạo network nâng cao**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker network create --subnet <CIDR>`|Tạo network với subnet tùy chỉnh|`docker network create --subnet 172.28.0.0/16 customnet`|
|`docker network create --gateway <IP>`|Đặt gateway tùy chỉnh|`docker network create --subnet 172.28.0.0/16 --gateway 172.28.0.1 customnet`|
|`docker network create --ip-range <CIDR>`|Giới hạn dải IP có thể cấp cho container|`docker network create --subnet 172.28.0.0/16 --ip-range 172.28.5.0/24 mynet`|
|`docker network create -d macvlan --subnet <CIDR> --gateway <IP> -o parent=<interface>`|Tạo network dùng card mạng thật|`docker network create -d macvlan --subnet=192.168.1.0/24 --gateway=192.168.1.1 -o parent=eth0 macvlan_net`|

5. **Làm việc với container trong network**

|Tình huống|Giải pháp|
|---|---|
|🧩 **Ping giữa các container cùng network bridge**|`docker exec -it container1 ping container2`|
|🌍 **Truy cập dịch vụ giữa các container**|Dùng **tên container** thay vì IP: `http://db:3306`|
|🔒 **Ngăn container truy cập Internet**|Dùng `--network none`|
|🧭 **Xem IP của container**|`docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name`|

6. **Các lệnh gỡ lỗi và phân tích network**

|Lệnh|Mô tả|Ví dụ|
|---|---|---|
|`docker exec -it <container> ifconfig`|Kiểm tra card mạng trong container|`docker exec -it web ifconfig`|
|`docker exec -it <container> ping <host>`|Kiểm tra kết nối giữa container và host khác|`docker exec -it web ping db`|
|`docker inspect <container>`|Xem network gắn với container|`docker inspect myapp`|
|`docker system df`|Kiểm tra dung lượng storage mạng|`docker system df`|

7. **Dọn dẹp & bảo trì network**

|Lệnh|Mô tả|
|---|---|
|`docker network prune`|Xóa toàn bộ network không sử dụng|
|`docker system prune -a`|Xóa toàn bộ tài nguyên không dùng (container, image, network, volume)|
|`docker network rm $(docker network ls -q)`|Xóa tất cả network (trừ `bridge`, `host`, `none`)|

---
## Docker Compose

**Cấu trúc tổng quát file `docker-compose.yml`**

```yaml
version: "3.9"         # Phiên bản của Docker Compose (khuyến nghị dùng 3.8 hoặc 3.9)
services:              # Phần khai báo các container (mỗi container là 1 service)
  <service_name1>:       # Tên service 
    image: <image_name>           # Sử dụng image có sẵn
    build: <path>                 # Hoặc build image từ Dockerfile
	    context: . # nơi tìm file Dockerfile + phạm vi file/folder mà Docker được quyền truy cập để dùng cho lệnh ADD và COPY
	    dockerfile: <path-to-Dockerfile> # relative path according to `context`
	    args: # truyền giá trị cho các `ARG` khai báo trong Dockerfile khi Compose build image.
		    var-name: value
    container_name: <custom_name> # (Tuỳ chọn) đặt tên container
    ports:                        # Mapping cổng
      - "<host_port>:<container_port>"
    environment:                  # Biến môi trường
      - VAR1=value1
      - VAR2=value2
    volumes:                      # Mount volume hoặc bind
      - <host_path>:<container_path>
    depends_on:                   # Khai báo phụ thuộc (service này cần chạy sau service khác)
      - <service_name>
    networks:                     # Tham gia network nào
      - <network_name>
    scale: <number of container for this service>

  <service_name2>:
    ...

networks:                         # Định nghĩa các network (nếu cần tuỳ chỉnh)
  <network_name>:
    driver: bridge                # Kiểu network: bridge, host, overlay, v.v.
volumes:                          # Định nghĩa volume dùng chung
  <volume_name>:
```

**Giải thích từng thành phần trong file `docker-compose.yml`**

1. **`version`**: 
- Xác định version của **Compose file format** (hiện khuyến nghị dùng `3.8` hoặc `3.9`).
- Không phải version của Docker Engine.

2. `container_name`:
- Đặt tên cho container
- Nếu không đặt, Docker sẽ tự tạo tên cho container theo cấu trúc `<project_name>_<service_name>_<số thứ tự>`

3. **`services`**: chứa danh sách tất cả các container mà ta muốn chạy. Mỗi container = một **service**.

4. **`build`** và **`image`**: 
- `build`: chỉ ra **đường dẫn chứa Dockerfile** để Compose tự build image.
- `image`: dùng image có sẵn từ Docker Hub hoặc private registry.
Ví dụ: `build .` --> lấy Dockerfile ở thư mục hiện tại chứa cả 2 file Dockerfile và docker-compose.yml.

5. **`port`**: Ánh xạ cổng giữa **host ↔ container**.

6. **`restart`**: 
- Định nghĩa cách container được restart.
- Bao gồm các giá trị: `no`, `always`, `on-failure`, `unless-stopped`.

7. **`environment`**: Thiết lập biến môi trường (được trình bày thành dạng list hoặc dictionary)

```yaml
# Dạng list
environment:
  - MYSQL_ROOT_PASSWORD=12345
  - MYSQL_DATABASE=mydb
# Dạng dictionary
environment:
  MYSQL_ROOT_PASSWORD: 12345
  MYSQL_DATABASE: mydb
```

8. **`volumes`**: 
- **Phần định nghĩa nằm trong services:** gắn volume hoặc bind mount vào container.
- **Phần định nghĩa nằm ngoài services:** định nghĩa các volume sẽ được dùng.

9. **`depends_on`**: 
- Chỉ ra service nào **phải khởi động trước** service hiện tại.
- ⚠️ Lưu ý: `depends_on` **không chờ service “ready”**, chỉ đảm bảo “container được start trước”.

10. **`networks`**:
- **Trong services:** Chỉ định container thuộc network nào. Cho phép container giao tiếp nội bộ thông qua tên service.

```yml
services:
  web:
    image: nginx
    networks:
      frontend_net:
        ipv4_address: 172.30.0.10
      backend_net:
        aliases:
          - webapp 
```

**aliases:** thêm bí danh (tên phụ) trên 1 mạng cụ thể, khi có container khác ping tới container này thì `ping web` và `ping webapp` đều giống nhau (có nhiều tên nhưng cùng trỏ tới cùng 1 IP).

- **Ngoài services:** Định nghĩa các network sẽ được dùng.

```yml
networks:
  <network_name>:
    driver: <network_driver> # bridge/overlay/...
    name: <custom_network_name>
    external: <true|false>
    attachable: <true|false>     
    internal: <true|false>        
    ipam:
      driver: <ipam_driver> # default
      config:
        - subnet: <CIDR> # 172.25.0.0/24
          gateway: <IP>  # 172.25.0.1
          ip_range: <CIDR>
          aux_addresses:
            <alias>: <IP> # db: 172.25.0.10
```

**internal: true** có nghĩa là các container trong mạng đó chỉ có thể giao tiếp với nhau,  
không thể truy cập Internet hoặc container khác nằm ngoài mạng đó.
**external: true** có nghĩa là mạng này đã được tạo sẵn (bằng lệnh docker network create) nên không cần tạo lại, chỉ cần kết nối tới thôi.
**attachable: true** có nghĩa là cho phép container bên ngoài `compose` **gắn thêm** vào network này.
**aux_addresses:** liệt kê các container sẽ được "đặt trước" các IP nếu số lượng IP giới hạn. Ít dùng tới. 

11. `command`:
- **Ghi đè (override)** lệnh **mặc định (ENTRYPOINT hoặc CMD)** được định nghĩa trong Dockerfile.
- Ví dụ trong Dockerfile:
```Dockerfile
CMD ["node", "server.js"]
```
- Trong file **docker-compse.yml:**
```yml
command: ["python3", "app.py"]
```
- Thì container **sẽ không chạy `node server.js` nữa**, mà thay vào đó **chạy `python3 app.py`**.
- Có 2 cách viết **command:**
```yml
command: "echo Hello World"     # giống như gõ lệnh trên terminal
command: ["iperf3", "-s", "-u"] # nên dùng hơn
```


**Các lệnh thường dùng với Docker Compose**

| Lệnh                                             | Chức năng                                                                                                          |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `docker compose up`                              | Tạo và khởi động toàn bộ service                                                                                   |
| `docker compose up -d`                           | Tạo và chạy ở chế độ nền (detached)                                                                                |
| `docker compose -p <project_name> up -d`         | Đặt tên cho docker compose project name chứa tất cả các service                                                    |
| `docker compose -f <file yml> up -d`             | nếu tên file YAML khác định dạng chuẩn hoặc file ở vị trí khác                                                     |
| `docker compose -p <project_name> down`          | Dừng và xoá tất cả container, network, volume tạm                                                                  |
| `docker compose -p <project_name> pause/unpause` | Tạm dừng/Tiếp tục tất cả container bên trong docker compose                                                        |
| `docker compose -p <project_name> start/stop`    | Khởi động/Dừng tất cả container bên trong docker compose                                                           |
| `docker compose -p <project_name> ps`            | Xem trạng thái các service                                                                                         |
| `docker compose -p <project_name> logs`          | Xem log các container                                                                                              |
| `docker compose logs -f <service_name>`          | Xem log của 1 service (follow - xem liên tục)                                                                      |
| `docker compose up --build`                      | Chạy các container và build lại image từ Dockerfile trước khi chạy                                                 |
| `docker compose build`                           | Build lại image từ Dockerfile                                                                                      |
| `docker compose restart`                         | Khởi động lại toàn bộ service                                                                                      |
| `docker compose exec <service> bash`             | Truy cập shell của container                                                                                       |
| `docker compose watch`                           | Tự động theo dõi (watch) các file trong project, khi có thay đổi, Docker sẽ tự động đồng bộ hoặc restart container |
| `docker compose rm`                              | Chỉ xóa các container đã dừng, ko xóa image                                                                        |

**Lưu ý:** nếu dùng các lệnh docker compose trên thì phải để ý tên project name, khi tạo các service từ 1 file docker-compose.yml mà không chỉ ra tên project thì nó sẽ lấy tên thư mục chứa file yml đó làm tên project. Bên cạnh đó khi chạy các lệnh docker compose nếu không chỉ định tên project thì mặc định nó sẽ lấy tên thư mục chứa file yml làm tên project để sử dụng và có thể bị lỗi nếu tên project và tên thư mục khác nhau.

---
## Docker Monitoring

```shell
# Xem tất cả container đang chạy
docker stats # xem liên tục
docker stats --no-stream # xem tại 1 thời điểm rồi tự thoát

# Xem container cụ thể
docker stats <container-id/container-name>
```

---
# Các mẹo và lưu ý khi làm việc với Docker

## Optimize Docker Image

1. **Chọn base image hợp lý**

|Cách|Giải thích|Ví dụ|
|---|---|---|
|🩻 **Dùng Alpine**|`alpine` nhỏ gọn (~5MB) → giúp image nhẹ hơn rất nhiều so với Ubuntu (~100MB).|`FROM node:18-alpine`|
|⚡ **Dùng Slim variant**|Một số image có bản “slim” (loại bỏ file không cần thiết).|`FROM python:3.12-slim`|
|🎯 **Tạo base image riêng**|Khi có nhiều service cùng môi trường, tạo 1 base image chung để tái sử dụng.|`FROM mycompany/base-node:1.0`|
2. **Sử dụng Multi-Stage Build**

> Giúp tách quá trình “build” và “runtime” → chỉ giữ lại phần cần thiết khi chạy.

**Ví dụ:**

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Run
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

3. **Giảm số lượng layer**

Mỗi câu lệnh `RUN`, `COPY`, `ADD` đều tạo **1 layer mới**, nên:

|Cách|Ví dụ|
|---|---|
|Gộp nhiều lệnh `RUN` lại một|`Dockerfile RUN apt-get update && apt-get install -y curl vim && rm -rf /var/lib/apt/lists/*`|
|Xóa cache sau khi cài|Xóa `/var/lib/apt/lists/*` hoặc `pip cache purge` để giảm dung lượng|

4. **Sắp xếp thứ tự lệnh để tận dụng cache**

> Docker cache hoạt động **theo thứ tự dòng trong Dockerfile**.  
> Hãy đặt các lệnh ít thay đổi **ở đầu**, lệnh hay thay đổi **ở cuối**.

**Ví dụ tốt:**

```dockerfile
COPY package*.json ./
RUN npm ci          # chỉ rebuild nếu dependencies thay đổi
COPY . .            # thay đổi code không ảnh hưởng cache dependencies
```

5. **Giảm số file copy vào image**

|Kỹ thuật|Mô tả|
|---|---|
|`.dockerignore`|Giống `.gitignore`, loại bỏ file không cần copy (`node_modules`, `.git`, `*.log`, `tests/`, `docs/`...)|
|Copy có chọn lọc|Dùng `COPY src/ ./src/` thay vì `COPY . .` để tránh copy rác|
6. **Dọn dẹp trong quá trình build**

|Hành động|Lý do|
|---|---|
|Xóa cache apt|`RUN apt-get clean && rm -rf /var/lib/apt/lists/*`|
|Xóa file tạm|`RUN rm -rf /tmp/*`|
|Xóa log, package không cần|Giúp giảm dung lượng final image|
7. **Chỉ cài dependency cần thiết**

|Cách|Ví dụ|
|---|---|
|Dùng `--production` hoặc `NODE_ENV=production`|`RUN npm ci --only=production`|
|Cài `build-essential` tạm thời và gỡ bỏ sau build|`Dockerfile RUN apt-get install build-essential && make && apt-get remove -y build-essential`|

8. **Không chạy container bằng root**

> Giúp bảo mật và tránh bị tấn công privilege escalation.

```dockerfile
RUN addgroup app && adduser -S -G app app
USER app
```

9. **Giảm metadata thừa**

- Xóa LABEL, ENV không cần thiết.
    
- Dùng tag version cụ thể thay vì `latest` để kiểm soát build tốt hơn:

```dockerfile
FROM python:3.12-slim
```

10. **Dùng `docker build --squash` (tùy chọn)**

Squash gộp các layer thành một → giảm kích thước final image.  
Lưu ý: cần bật experimental feature trong Docker.

```shell
docker build --squash -t myapp:1.0 .
```

11. **Dùng BuildKit để tăng tốc build**

> Docker BuildKit hỗ trợ parallel build, cache, và secrets.

Bật BuildKit:

```shell
export DOCKER_BUILDKIT=1
docker build -t myapp .
```

12. **Dùng công cụ kiểm tra & tối ưu tự động**

|Công cụ|Chức năng|
|---|---|
|🧰 **Dive** (`dive myimage`)|Phân tích layer, xem dung lượng từng phần|
|🧪 **Hadolint**|Linter cho Dockerfile (gợi ý tối ưu, cảnh báo lỗi)|
|📦 **DockerSlim**|Tự động giảm kích thước image (có thể giảm 70–90%)|

---
## Giữ cho 1 container sống - chạy liên tục

Đây là một "trick" kinh điển trong thế giới Linux/Docker để giữ container sống. Lệnh này sẽ theo dõi file `/dev/null` (một file đặc biệt luôn trống) và sẽ đợi mãi mãi. Thêm lệnh sau vào file `docker-compose.yml`

```yml
command: tail -f /dev/null
```

