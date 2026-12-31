# Overview
## K8s

- Là một nền tảng mã nguồn mở dùng để điều phối và quản lý các ứng dụng chạy trong **container** (hoặc các workload và service được đóng gói).
- tự động hóa các công việc như: triển khai, scale, cân bằng tải, khôi phục khi lỗi, và quản lý cấu hình/secret.
- Nó nhóm các container cấu thành lên một ứng dụng thành các đơn vị logic để dễ dàng quản lý và vận hành. Được phát triển bởi Google.

**Helm** is a package manager for Kubernetes that simplifies the management of Kubernetes applications.

**Lợi ích chính khi dùng Kubernetes**

- Tự động scale và cân bằng tải.
- Tự phục hồi (restart/replace pod khi lỗi).
- Triển khai không downtime (rolling update).
- Quản lý cấu hình/secret tập trung.
- Di chuyển ứng dụng giữa cloud/on-prem dễ dàng.

**Nhược điểm / overhead**

- Learning curve khá dốc (kubectl, manifest, networking, storage, RBAC...).
- Cần hệ thống giám sát, logging, backup, security (càng lớn càng cần).
- Chi phí vận hành và quản lý (khi tự chạy cluster).

**So sánh nhanh — Kubernetes vs Docker Compose vs VM truyền thống**

![Deployment evolution](Images/Container_Evolution.svg)

- **VM truyền thống**: VM nặng hơn, khởi tạo chậm, mỗi VM chứa cả OS. Thích hợp cho chạy workloads cô lập, legacy apps.
    
- **Docker Compose**: tốt cho dev/local hoặc triển khai đơn giản trên 1 máy chủ (multi-container trên 1 host). Không có orchestration mạnh như auto-scaling, self-healing.
    
- **Kubernetes**: dành cho hệ thống phân tán, microservices, cần scale tự động, high-availability, rolling upgrades, service discovery. Tuy nhiên phức tạp hơn và cần vận hành (ops).

**Khi nên dùng Kubernetes**

- Ứng dụng microservices, nhiều service cần scale độc lập.
    
- Cần high-availability, self-healing (tự khởi lại khi lỗi).
    
- Muốn triển khai đa-cloud / hybrid / dễ di chuyển giữa on-prem & cloud.
    
- Khi bạn cần orchestration cho nhiều container, auto-scaling dựa trên metric, rolling updates, canary deploys, service mesh, v.v. 

**Khi không nên dùng Kubernetes (những cảnh báo)**

- **Project nhỏ, đơn giản, hoặc đội ngũ nhỏ**: chi phí vận hành, learning curve và complexity có thể vượt lợi ích. 
    
- Ứng dụng monolithic đơn nhân, không cần scale hoặc HA.
    
- Nếu bạn cần performance rất đặc thù, latency siêu thấp và overhead của container orchestration là không chấp nhận được.
    
- Khi bạn không có nguồn lực/đội vận hành để quản lý cluster (trừ khi dùng managed services như GKE/EKS/AKS).

---
## Docker Engine vs Containerd

|Thành phần|Mô tả|Vai trò chính|
|---|---|---|
|**Docker Engine**|Hệ sinh thái đầy đủ của Docker (CLI, daemon, API, build, runtime, networking, volumes...)|Dành cho developer, dùng để _build_, _chạy_ container cục bộ|
|**containerd**|Là **high-level runtime** mà Docker Engine dùng để quản lý container; containerd gọi **runc** (low-level runtime) để thực sự tạo container|Thực thi container (pull image, start, stop) theo chuẩn OCI|

**Vì sao Kubernetes “bỏ Docker” làm runtime mặc định?**
Trước Kubernetes 1.20, kubelet dùng **Docker Engine** để chạy container.  
Nhưng:

- Kubernetes chỉ cần _runtime_ (chạy container),
    
- Trong khi Docker Engine có nhiều phần _thừa_ (CLI, build, swarm, logs...),
    
- Docker Engine **không tuân chuẩn CRI (Container Runtime Interface)** mà Kubernetes yêu cầu.

Kubernetes định nghĩa một chuẩn **CRI (Container Runtime Interface)** để giao tiếp giữa `kubelet` và các runtime.  
Docker không hỗ trợ CRI trực tiếp → Kubernetes phải cài thêm một lớp “Docker shim” để tương thích.

=> Từ Kubernetes 1.24, **Docker shim bị loại bỏ** → Kubernetes không còn nói chuyện trực tiếp với Docker Engine nữa, mà dùng **containerd** hoặc **CRI-O** (đều tuân chuẩn CRI).

---
## Cluster

Một tập hợp các máy chủ (vật lý hoặc VM), hoạt động như một hệ thống duy nhất để triển khai, quản lý và mở rộng các ứng dụng container.

---
## Node

**Node** là **một máy (vật lý hoặc ảo)** trong cluster Kubernetes — nơi **các container thực tế được chạy**.  
Cluster có thể có **nhiều node** (ví dụ: 1 master + 3 worker).

Mỗi node được điều khiển bởi **Control Plane** (thông qua API Server), và trên mỗi node sẽ chạy các **agent** để quản lý container và network.

![](https://kubernetes.io/docs/tutorials/kubernetes-basics/public/images/module_03_nodes.svg)

---
## Cluster architecture - Kubernetes core components

![[Pasted image 20260317160244.png]]

![[Pasted image 20260317160258.png]]


![[Pasted image 20260317160308.png]]
### Control Plane (master node)

- Nơi điều khiển và ra quyết định cho toàn cluster.
- Nhận lệnh từ user (qua `kubectl` hoặc API).
- Quyết định chạy Pod ở đâu.
- Giám sát toàn bộ cluster.
- Duy trì “trạng thái mong muốn” (desired state).

**kube-apiserver**: 
- **Là trung tâm giao tiếp của cluster (entrypoint duy nhất)**. 
- API Gateway, tiếp nhận và xử lý mọi request (từ `kubectl`, UI, hoặc controller) đến k8s đều đi qua API Server.
- Xác thực (authentication), phân quyền (authorization), ghi nhận trạng thái vào `etcd`.
- Giao tiếp qua RESTful API (HTTP/JSON).

**etcd**:
- **CSDL key-value phân tán**, lưu **toàn bộ trạng thái của cluster**:
    - Tài nguyên: Pod, Node, Service, ConfigMap, Secret, Deployment, RBAC, metatdata, cluster configuration, ...
    - Desired state (trạng thái mong muốn) và Actual state.
- Được Control Plane dùng để **khôi phục trạng thái cluster** nếu node chết.
- Yêu cầu **High Availability** (ít nhất 3–5 node etcd) để tránh mất dữ liệu.
- `kube-apiserver` là component duy nhất trong Control Plane trực tiếp giao tiếp với `etcd` trong kiến trúc Kubernetes tiêu chuẩn.
- **etcd** rất quan trọng, mất nó thì không thể khôi phục trạng thái cluster.

**kube-scheduler**:
- **Nhiệm vụ:** Quyết định Pod sẽ được triển khai trên Worker Node nào.
- **Quy trình scheduling gồm 2 bước chính:**
    1. **Filtering**: Lọc ra các Node đáp ứng yêu cầu của Pod: Tính toán các yếu tố: tài nguyên RAM/CPU còn trống, label/taint, affinity/anti-affinity, topology…
    2. **Scoring**: chọn Node tốt nhất và cập nhật/ghi nhận thông tin vào **etcd** thông qua **kube-apiserver**.

**kube-controller-manager**:
- Đảm bảo cluster luôn đạt trạng thái mong muốn: iên tục theo dõi trạng thái thực tế của cluster và đưa nó về trạng thái mong muốn (Desired State).
- Đây chính là cơ chế **Reconciliation Loop** rất quan trọng trong Kubernetes.
- Là component quản lý và chạy các **controller** — mỗi controller đảm nhiệm 1 loại tài nguyên:
	- **Node Controller**: kiểm tra node có “sống” không.
	- **ReplicaSet Controller**: đảm bảo số lượng Pod đúng yêu cầu.
	- **Deployment Controller**: giám sát rolling update.
	- **Job/CronJob Controller**: xử lý job ngắn hạn.
	- **ServiceAccount Controller**, v.v.

**cloud-controller-manager (tùy chọn)**:
- Cầu nối với nền tảng cloud (AWS, GCP, Azure, ...).
- Chỉ có nếu người dùng dùng cloud provider.
- Quản lý các resource bên ngoài cluster như load balancer, volume, IP, node status,...

---
### Worker Node

- Mỗi **Worker Node** chịu trách nhiệm **chạy container (Pod)** theo yêu cầu từ Control Plane.
- Mỗi node (vật lý hoặc VM) chạy 3 thành phần chính:

**kubelet**:
- Là **agent** chạy trên từng node, quản lý node và lắng nghe lệnh từ API Server.
- Nhiệm vụ:
    - Nhận yêu cầu “hãy chạy Pod này” từ Scheduler.
    - Chạy container thực tế (nhờ container runtime như containerd/Docker). Lưu ý: kubelet không tạo trực tiếp container, thay vào đó nó sẽ giao tiếp với **Container runtime** thông qua **CRI (container runtime interface)** 
    - Quản lý vòng đời của Pod trên Worker Node.
    - Health Checking: Kubelet theo dõi và gửi thông tin trạng thái về API Server, thông tin bao gồm: Node status, Pod status, container status.

**kube-proxy**:
- `kube-proxy` chịu trách nhiệm triển khai cơ chế networking cho Kubernetes Service.
- Quản lý và thiết lập các network rules trên Node để các Pod và Service có thể giao tiếp trong cluster và chuyển tiếp traffic đến Pod phù hợp.
- Một số chế độ phổ biến: iptables (iptables rules), IPVS (Linux IPVS) và nftables
- Giúp Pod trong cùng cluster **giao tiếp với nhau** và với **Service IP**.
- `kube-proxy` không nhất thiết phải chạy như một proxy process trung gian cho mỗi request.
- Trong iptables/IPVS/nftables mode, kernel xử lý việc chuyển tiếp traffic dựa trên các rules đã được thiết lập.
- Một số CNI như Cilium có thể thay thế kube-proxy bằng eBPF.

**Container Runtime**
- Chịu trách nhiệm **chạy container thật sự** trên Worker node.
- các công việc chính: pull image từ registry, tạo container, ...
- Kubernetes không tự chạy container — nó cần một “runtime”.
- Các runtime phổ biến:
    - **containerd** (mặc định hiện nay)
    - **CRI-O**
    - **Docker Engine** (cần cài thêm `cri-dockerd`)
    - ...

---
### Addons / Hệ thống hỗ trợ mở rộng

Trong Kubernetes, **Add-ons** là các thành phần mở rộng được triển khai bổ sung vào Cluster để cung cấp những chức năng mà Kubernetes Core không trực tiếp đảm nhiệm hoặc không cung cấp đầy đủ.

Kubernetes hỗ trợ rất nhiều thành phần mở rộng:

| Thành phần               | Chức năng                                                                                                                                                |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CoreDNS**              | Cung cấp DNS server nội bộ cho cluster                                                                                                                   |
| **Ingress Controller**   | Quản lý việc định tuyến HTTP/HTTPS traffic từ bên ngoài vào các Service trong Kubernetes: nginx ingress controller, Traefik, HAProxy Ingress             |
| **Dashboard**            | Giao diện web để xem trạng thái cluster.                                                                                                                 |
| **Metrics Server**       | Thu thập metric (CPU, RAM) từ Pod và Node để phục vụ autoscaling.                                                                                        |
| **Network Plugin (CNI)** | Xây dựng network giữa Pod, ví dụ: Calico, Flannel, WeaveNet.                                                                                             |
| **CSI Driver**           | CSI (Container Storage Interface) là giao diện chuẩn để Kubernetes tích hợp với các hệ thống lưu trữ bên ngoài. ví dụ: AWS EBS CSI Driver, Ceph CSI, ... |
| **HPA, KEDA**            | autoscaling Pod                                                                                                                                          |
| **cert-manager**         | Tự động cấp phát, gia hạn và quản lý TLS certificates                                                                                                    |
| **ESO**                  | Đồng bộ secrets từ hệ thống bên ngoài (Hashicorp Vault, AWS KMS) vào Kubernetes Secret.                                                                  |

Lưu ý: Ranh giới giữa Add-ons và Platform Tools (prometheus, grafana, ESO, cert-manager) không hoàn toàn cố định. Ví dụ, Prometheus có thể được xem là một cluster add-on khi được triển khai như một phần của nền tảng Kubernetes.

---
## Kubernetes API

- Cơ chế giao tiếp giữa người dùng, các thành phần Kubernetes và các tài nguyên trong Cluster.
- Hầu hết thao tác trong Kubernetes đều được thực hiện thông qua API Server (`kube-apiserver`).
- Một điểm quan trọng: Kubernetes API không chỉ dành cho người dùng. Các thành phần như kube-scheduler, kube-controller-manager và kubelet cũng sử dụng API để trao đổi thông tin.
- Kubernetes API sử dụng mô hình RESTful API, với các HTTP methods phổ biến: GET, POST, PUT, DELETE, ...
- Ví dụ:

```bash
kubectl get pods
kubectl create deployment nginx --image=nginx
kubectl delete pod nginx
kubectl get nodes
```

**Kubernetes API Resource (Object) là gì?**

- Trong Kubernetes, gần như mọi đối tượng bạn quản lý đều được biểu diễn dưới dạng **API Object (Resource)**.
- Cấu trúc Kubernetes API Object: thường gồm 5 thành phần quan trọng (một số object như ConfigMap, Secret, Role không có `spec`/`status`)

| Thành phần | Ý nghĩa                                |
| ---------- | -------------------------------------- |
| apiVersion | Phiên bản API sử dụng                  |
| kind       | Loại object                            |
| metadata   | Tên, namespace, labels, annotations... |
| spec       | Desired State                          |
| status     | Observed State                         |

Lưu ý: `status` thường do Kubernetes control plane và các controller cập nhật, không phải phần người dùng khai báo trong manifest thông thường.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx
  namespace: default
  labels:
    app: nginx

spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest

status:
  availableReplicas: 2
```

Phân biết API group và API version:

- `apiVersion: apps/v1`: API Group là `apps`, version là `v1`.
- `kind: Deployment`: Loại resource bạn muốn tạo.
- `metadata`: Thông tin định danh resource.
- `spec`: Trạng thái mong muốn của resource.

Một số API Group phổ biến:

| API Group                   | Chức năng                                      |
| --------------------------- | ---------------------------------------------- |
| Core                        | Pod, Service, ConfigMap, Secret...             |
| `apps`                      | Deployment, ReplicaSet, StatefulSet, DaemonSet |
| `batch`                     | Job, CronJob                                   |
| `networking.k8s.io`         | Ingress, NetworkPolicy                         |
| `rbac.authorization.k8s.io` | Role, ClusterRole, RoleBinding                 |
| `autoscaling`               | HorizontalPodAutoscaler                        |
| `storage.k8s.io`            | StorageClass, CSIDriver                        |

---
## Kubernetes Self-Healing

- Self-healing là khả năng Kubernetes tự động phát hiện một số lỗi và thực hiện hành động khắc phục để đưa Cluster về trạng thái mong muốn.
- Self-healing được xây dựng dựa trên cơ chế **Reconciliation Loop** (vòng lặp điều hòa trạng thái).
- Quá trình gồm 4 bước:

1. **Observe:** Quan sát trạng thái thực tế của Cluster.
    
2. **Compare:** So sánh Actual State với Desired State.
    
3. **Act:** Thực hiện hành động để khắc phục sự khác biệt.
    
4. **Repeat:** Tiếp tục theo dõi và lặp lại.

---
## Connecting to API Server
### Context

**context** trong Kubernetes là một cách đặt tên (named tuple) trong file cấu hình `kubeconfig` để dễ dàng xác định **(cluster, user, namespace)** mà `kubectl` (hoặc client Kubernetes khác) sẽ dùng khi gửi lệnh tới API server.

**Mỗi context tham chiếu đến 3 phần chính:**
- **cluster**: thông tin endpoint của cluster (API server URL, chứng chỉ CA, v.v.)
- **user (authinfo)**: thông tin xác thực (token, client-cert/key, exec plugin, v.v.)
- **namespace**: namespace mặc định khi chạy lệnh kubectl.

**Vì sao dùng context?**
- Chuyển nhanh giữa nhiều cluster (ví dụ dev, staging, production).
- Dùng nhiều user/credential (ví dụ user thường vs admin).
- Thiết lập namespace mặc định cho dự án (bớt phải gõ -n mọi lúc).
- Quản lý nhiều kubeconfig files (kết hợp file công ty + file cá nhân).

---
### kubeconfig

- `kubeconfig` là **file cấu hình** mà `kubectl` (hoặc bất kỳ Kubernetes client nào) dùng để biết kết nối và xác thực tới k8s cluster.
- `kubectl` cần biết thông tin gì từ file `kubeconfig`: kubernetes API server, user, cho phép thao tác gì trên cluster, namespace mặc định nào.

**kubeconfig nằm ở đâu? Mặc định ở:**

```bash
~/.kube/config
```

Một kubeconfig thường có 4 thành phần chính:

| Thành phần        | Ý nghĩa                                                            |
| ----------------- | ------------------------------------------------------------------ |
| `clusters`        | Thông tin Kubernetes Cluster, bao gồm API Server và CA certificate |
| `users`           | Thông tin xác thực, ví dụ client certificate, token, exec plugin   |
| `contexts`        | Kết hợp Cluster + User + Namespace                                 |
| `current-context` | Context đang được sử dụng mặc định                                 |

1. **clusters**
    - Địa chỉ API server
    - Certificate Authority (CA)

```yml
clusters:
- name: my-cluster
  cluster:
    server: https://192.168.49.2:8443
    certificate-authority: /home/user/.minikube/ca.crt
```

2. **users (authInfos)**
- Token, client certificates, hoặc plugin như AWS IAM Authenticator

```yml
users:
- name: my-user
  user:
    token: abcdef-ghijk-12345
```

3. **contexts**
- Liên kết **cluster + user + namespace**
- Đây là cách kubectl biết khi bạn chạy lệnh, nó phải dùng cluster nào, user nào

```yaml
contexts:
- name: my-context
  context:
    cluster: my-cluster
    user: my-user
    namespace: default
```

4. **current-context**  
Context đang được sử dụng:

```yml
current-context: my-context
```

Ví dụ 1 file `kubeconfig` hoàn chỉnh:

```yaml
apiVersion: v1
kind: Config

clusters:
  - name: dev-cluster
    cluster:
      server: https://dev-api.example.com
      certificate-authority: dev-ca.crt

  - name: prod-cluster
    cluster:
      server: https://prod-api.example.com
      certificate-authority: prod-ca.crt

users:
  - name: dev-user
    user:
      token: DEV_TOKEN

  - name: prod-user
    user:
      token: PROD_TOKEN

contexts:
  - name: dev-context
    context:
      cluster: dev-cluster
      user: dev-user
      namespace: development

  - name: prod-context
    context:
      cluster: prod-cluster
      user: prod-user
      namespace: production

current-context: dev-context
```

---
## Manifest

**Manifest trong Kubernetes** là **một file mô tả (declarative configuration)** cho các tài nguyên (resources như workload, networking, storage, ...) của Kubernetes thông qua các định dạng **YAML hoặc JSON**.

➡️ Ta không “ra lệnh” cho Kubernetes phải làm gì theo từng bước.  
➡️ Ta chỉ **mô tả trạng thái mong muốn (desired state)**, và Kubernetes **tự động tạo – chỉnh sửa – duy trì** trạng thái này.
➡️ Manifest = File mô tả desired state của các tài nguyên Kubernetes.

**Ví dụ:**
- triển khai **container** nào,
- chạy bao nhiêu **replica**,
- cần bao nhiêu **CPU/RAM**,
- mở cổng nào,
- có cần storage không,
- dùng kiểu service nào,…

Kubernetes nhận file này, sau đó:
- Tạo Pod/Deployment/Service đúng theo mô tả,
- Tự động sửa chữa nếu container bị crash,
- Đảm bảo số replica luôn đúng.

🎯 **Tại sao phải dùng manifest?**

| Lý do                  | Giải thích                                                                             |
| ---------------------- | -------------------------------------------------------------------------------------- |
| **Tự động hóa**        | Không phải chạy lệnh `kubectl run`, `kubectl expose` nhiều lần.                        |
| **Dễ version control** | Manifest được đưa vào Git → triển khai kiểu GitOps.                                    |
| **Reproducible**       | Triển khai lại ở máy khác dễ dàng.                                                     |
| **Cấu hình chuẩn**     | Kubernetes hoạt động bằng các API object → manifest chính là giao diện chính xác nhất. |
**🧩 Áp dụng manifest:**

```shell
kubectl apply -f <file.yml>
```

**Cấu trúc manifest Kubernetes:**

Một manifest K8s **thường gồm 4 phần chính**:

```yaml
apiVersion:
kind:
metadata:
spec:
```

1. **apiVersion:** Dùng để chỉ định phiên bản API mà resource thuộc về.

**Ví dụ:**

| Tài nguyên | apiVersion             |
| ---------- | ---------------------- |
| Deployment | `apps/v1`              |
| Service    | `v1`                   |
| Pod        | `v1`                   |
| Ingress    | `networking.k8s.io/v1` |

2. **kind:** Loại tài nguyên (resource type) mà ta muốn Kubernetes tạo.

**Ví dụ:**

- `Pod`
- `Deployment`
- `Service`
- `ConfigMap`
- `Secret`
- `Ingress`

3. **metadata:** Chứa thông tin định danh (metadata) của tài nguyên:

- `name`: tên object
    
- `namespace`: namespace chứa object
    
- `labels`: nhãn dùng để match selector
    
- `annotations`: thêm metadata nhỏ cho tool hoặc người dùng

4. **spec**: (quan trọng nhất) mô tả **trạng thái mong muốn** của tài nguyên.

Mỗi loại resource sẽ có `spec` khác nhau.

**Ví dụ chi tiết 1 manifest Deployment:**

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
```

---
## Desired State & Actual State

![[Pasted image 20260317160342.png]]

**Trạng thái mong muốn (Desired State)** mô tả các cấu hình mà người dùng định nghĩa cho các ứng dụng và thành phần trong cluster, thường được trình bày trong các manifest YAML (hoặc thông qua API), cho biết:

- Ứng dụng nào cần chạy
    
- Bao nhiêu bản sao (replica)
    
- Cấu hình nào (image, cổng, volume, env,…)
    
- Chính sách cập nhật, tài nguyên cần thiết,…

**Trạng thái thực tế (Actual State)** là **tình hình thực tế của cluster hiện tại**, ví dụ:

- Có 2 Pod nginx đang chạy, 1 Pod bị crash
    
- Một node bị down, khiến Pod biến mất
    
- Một Pod đang chạy sai version image (nginx:1.24)

Kubernetes sẽ **liên tục giám sát (monitor)** để biết “Actual State” hiện tại.

> Kubernetes duy trì Desired State thông qua **kube-controller-manager** và **control loop**

---
# Object in Kubernetes

## Kubernetes Object

- **Object (đối tượng)** là **đơn vị cơ bản nhất** dùng để mô tả trạng thái mong muốn (desired state) và tài nguyên của hệ thống.
- Có thể hiểu object như **một bản ghi (record)** được lưu trong `etcd` đại diện cho một thực thể trong cluster: ví dụ Pod, Deployment, Service, ConfigMap, Secret,…

=> Kubernetes dùng các object này để biết **phải chạy cái gì, chạy bao nhiêu cái, chạy như thế nào**, và hệ thống sẽ luôn cố gắng giữ trạng thái thực tế (actual state) giống với trạng thái mong muốn (desired state) được mô tả trong object.

**Các loại object thông dụng:**

- Workload objects
- Service & Networking objects
- Configuration objects
- Access Control objects
- Namespace & Cluster objects

**Ví dụ một object: Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: app
      image: nginx
```

- `kind: Pod` → loại object
- `metadata` → tên, label,...
- `spec` → trạng thái mong muốn: chạy 1 container nginx
- `status` → khi apply K8s sẽ tự cập nhật (Running, Pending…)

**Mỗi object đều có 2 phần chính:**

**Metadata**

Chứa thông tin định danh:

- `name`: tên object
- `namespace`: không gian chứa
- `labels`, `annotations`
- `uid`: định danh duy nhất

**Spec**: desired state – trạng thái mong muốn

Bạn mô tả:

- “Tôi muốn chạy 3 replica pod”
- “Tôi muốn expose service clusterIP”
- “Pod này dùng container image nào”
- “Mount secret vào đâu”

=> **Spec chính là phần mà bạn khai báo trong file YAML.**

**Status**: actual state – trạng thái thực tế

- Do **Kubernetes tự điền**, bạn không sửa.
- Mô tả: pod đang running? pulled image thành công? bao nhiêu replica hoạt động?…

**“Object” khác gì “Resource”?**

- **Resource** là “loại tài nguyên” mà API cung cấp (vd: pods, services, deployments).
- **Object** là “một instance cụ thể” của resource.

Ví dụ:
- `Pod` → resource
- `my-pod` → object của resource Pod

Giống như:
- “Sinh viên” là resource
- “Nguyễn Văn A” là object

---
## Object Name and IDs

Trong Kubernetes, **Object Name** và **Object ID (UID)** đều dùng để định danh một Kubernetes Object, nhưng có ý nghĩa khác nhau.

| Tiêu chí                           | Object Name                                | Object ID (UID)               |
| ---------------------------------- | ------------------------------------------ | ----------------------------- |
| Bản chất                           | Tên do người dùng đặt                      | ID duy nhất do Kubernetes tạo |
| Phạm vi duy nhất                   | Trong cùng Namespace và cùng loại resource | Duy nhất trên toàn bộ Cluster |
| Có thể thay đổi?                   | Không thể đổi trực tiếp sau khi tạo        | Không thể thay đổi            |
| Khi xóa và tạo lại object cùng tên | Giữ nguyên tên                             | UID mới                       |

---
## Labels và selectors 

**Label**: là **cặp key–value** được gắn vào **các Kubernetes Object** (như Pod, Node, Service, Deployment, v.v.) để **phân loại và tổ chức chúng**. Những **label** này không ảnh hưởng đến cách Pod hoạt động, nhưng rất hữu ích cho **quản lý, tìm kiếm, chọn lọc, hoặc grouping** trong hệ thống.

**🔹 Tác dụng của Labels**

- **Chọn Pod cho Service hoặc Deployment**  
    → Ví dụ Service chỉ “nhắm” đến những Pod có `app=nginx`.
    
- **Phân nhóm để scale hoặc update**  
    → Deployment chọn đúng nhóm Pod cần cập nhật.
    
- **Quản lý môi trường**  
    → Phân biệt `env=dev`, `env=staging`, `env=prod`.
    
- **Monitoring / Logging**  
    → Các công cụ như Prometheus, Grafana có thể dựa vào label để thu thập metrics chính xác.

ví dụ:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: production
    tier: frontend
spec:
  containers:
    - name: nginx
      image: nginx
```

**Label Selector**:

- là **cách bạn chọn (filter)** các đối tượng trong Kubernetes **dựa trên label của chúng**.
- Kubernetes dùng Label Selector để “biết” đối tượng nào thuộc về ai — ví dụ:
	Service chọn đúng các Pod nó cần load balance,  
	Deployment chọn Pod nó cần quản lý,  
	hoặc câu lệnh `kubectl` chọn ra các đối tượng có cùng label.
- Hai kiểu selector:
	- **(1) Equality-based selector** --> Dạng đơn giản: so sánh bằng hoặc khác.
	- **(2) Set-based selector** --> Chọn dựa trên **tập hợp giá trị**.

---
## Namespaces

**Namespace** trong Kubernetes là một **không gian logic (logical partition)** bên trong cluster, dùng để **phân chia, cô lập và quản lý các nhóm tài nguyên khác nhau**.
Một cluster Kubernetes có thể chứa rất nhiều **group, project hoặc môi trường** (dev, test, prod).
Namespace giúp **tách biệt tài nguyên của từng nhóm** — mỗi nhóm có thể làm việc độc lập mà **không ảnh hưởng lẫn nhau**.

![[Pasted image 20260317160235.png]]

**Ví dụ dễ hiểu**

Giả sử bạn có một **cluster duy nhất** dùng cho cả công ty:
- Nhóm A làm dự án website bán hàng.
- Nhóm B làm dự án AI.
- Nhóm C triển khai hệ thống test.

Nếu tất cả **Pod, Service, Deployment,…** nằm chung một chỗ (cluster mặc định),  
→ rất dễ **đụng tên**, **xóa nhầm**, hoặc **chiếm tài nguyên lẫn nhau**.

➡️ Vì vậy, ta tạo 3 namespace:
- team-a
- team-b
- team-c

Mỗi nhóm deploy tài nguyên của họ **trong namespace riêng** => Dù cả hai có cùng tên `nginx-deployment`, chúng **vẫn không xung đột**, vì nằm ở **namespace khác nhau**.

**Các namespace mặc định trong Kubernetes**

|Namespace|Mục đích|
|---|---|
|**default**|Dùng cho tài nguyên không chỉ định namespace nào (mặc định).|
|**kube-system**|Chứa các thành phần hệ thống của Kubernetes (API server, controller, scheduler, CoreDNS, v.v.).|
|**kube-public**|Dùng cho tài nguyên có thể truy cập công khai (thường chứa cấu hình cho toàn cluster).|
|**kube-node-lease**|Dùng để quản lý thông tin heartbeat của node (giúp phát hiện node còn sống hay không).|

---
## Annotations

**Annotation** là metadata dạng `key-value` được gắn vào Kubernetes Object nhằm lưu trữ thông tin bổ sung, phục vụ cho việc mô tả, cấu hình hoặc trao đổi thông tin giữa các công cụ và hệ thống.

Phân biệt:

- **Label:** Dùng để phân loại và lựa chọn Object.
- **Annotation:** Dùng để lưu thông tin mô tả hoặc cấu hình bổ sung cho Object.

ví dụ:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  annotations:
    description: "Nginx web server"
    owner: "platform-team"
    contact: "devops@example.com"
    build-version: "1.2.0"
spec:
  containers:
    - name: nginx
      image: nginx:latest
```

---
## Field Selector

Field Selector cho phép bạn lọc Kubernetes Objects dựa trên **giá trị của một field trong object**, thay vì dựa trên Label.

Ví dụ, bạn muốn tìm tất cả Pod đang ở trạng thái `Running`:

```
kubectl get pods --field-selector=status.phase=Running
```

Một số ví dụ phổ biến:

| Field Selector               | Ý nghĩa                        |
| ---------------------------- | ------------------------------ |
| `status.phase=Running`       | Pod đang Running               |
| `status.phase=Pending`       | Pod đang Pending               |
| `spec.nodeName=worker-01`    | Pod chạy trên Node worker-01   |
| `metadata.name=nginx`        | Object có tên nginx            |
| `metadata.namespace=default` | Object thuộc Namespace default |

**Phân biệt Label Selector và Field Selector:**

|Tiêu chí|Label Selector|Field Selector|
|---|---|---|
|Lọc dựa trên|Metadata Labels|Các field của Object|
|Ví dụ|`app=nginx`|`status.phase=Running`|
|Hỗ trợ `in`, `notin`|Có|Không|
|Phạm vi field|Label tùy ý do người dùng gắn|Các field được Kubernetes API hỗ trợ|

Lưu ý: Không phải mọi field đều có thể sử dụng với Field Selector. Các field được hỗ trợ phụ thuộc vào từng resource và API.

---
## Finalizers

Finalizer là cơ chế giúp Kubernetes **trì hoãn việc xóa một Object cho đến khi các tác vụ cleanup được hoàn thành**.

---
# Workloads

## Pod

**Pod** là **đơn vị triển khai nhỏ nhất trong Kubernetes**.  
Nó là **một lớp bao bọc (wrapper)** chứa **một hoặc nhiều container** có cùng vòng đời, chia sẻ network và storage.

> 👉 Nói cách khác: Kubernetes **không chạy container trực tiếp**, mà chạy **Pod** — bên trong pod mới có container.

| Tính chất                          | Mô tả                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Chứa 1 hoặc nhiều container**    | Container trong cùng Pod thường liên quan chặt chẽ (ví dụ: main app + sidecar log collector).  |
| **Chung network namespace**        | Các container trong pod **chia sẻ cùng IP, cùng cổng** — có thể giao tiếp qua localhost.       |
| **Chung storage volume**           | Các container có thể mount cùng volume (chia sẻ dữ liệu).                                      |
| **Lifecycle ngắn hạn (ephemeral)** | Nếu pod chết, Kubernetes có thể tạo pod mới thay thế (Deployment/ReplicaSet quản lý việc này). |
| **Có IP riêng**                    | Mỗi pod có 1 IP nội bộ riêng trong cluster (Pod IP).                                           |

![](https://kubernetes.io/docs/tutorials/kubernetes-basics/public/images/module_03_pods.svg)

**Vòng đời của một Pod (Pod Lifecycle Phases)**

Khi Pod được tạo, nó sẽ **chuyển qua nhiều giai đoạn (Phase)**, được quản lý bởi `kubelet` trên Node.

**🧩 Các Phase chính:**

| Phase         | Mô tả chi tiết                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| **Pending**   | Pod đã được tạo nhưng **chưa chạy** container nào (đang chờ được lên lịch hoặc pull image).            |
| **Running**   | Pod đã được gán vào Node, **tất cả container đã được tạo** và **ít nhất một container đang chạy, khởi động hoặc restart**.                   |
| **Succeeded** | Tất cả containers trong Pod **đã hoàn thành thành công** (exit code 0) và **không khởi động lại** nữa. |
| **Failed**    | **Tất cả container đã dừng** và **ít nhất một container kết thúc không thành công** (exit code ≠ 0 hoặc bị kill bởi hệ thống).                |
| **Unknown**   | Trạng thái không xác định (thường do Node không phản hồi hoặc lỗi network).                            |

**Mối quan hệ giữa Node và Pod**

| Khía cạnh                                              | Mô tả                                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| **Quan hệ 1-nhiều**                                    | Một node có thể chạy **nhiều pods**, nhưng một pod **chỉ nằm trên 1 node** tại 1 thời điểm. |
| **Scheduler quyết định pod nằm node nào**              | Kubernetes Scheduler chọn node phù hợp dựa vào CPU, RAM, labels, taints,...                 |
| **Node là tài nguyên vật lý, Pod là tài nguyên logic** | Pod được Control Plane quản lý logic; Node cung cấp hạ tầng để pod chạy.                    |

---
## Pod Autoscaling

**Pod Autoscaling** là cơ chế tự động điều chỉnh số lượng Pod hoặc tài nguyên CPU/RAM mà Pod được cấp phát, dựa trên nhu cầu sử dụng thực tế của ứng dụng.

1. **Horizontal Pod Autoscaler (HPA)**: HPA tự động tăng hoặc giảm số lượng Pod (replicas) dựa trên các metrics như CPU, Memory hoặc custom metrics.
2. **Vertical Pod Autoscaler (VPA)**: VPA điều chỉnh lượng CPU/RAM requests và có thể cả limits của Container dựa trên mức sử dụng tài nguyên. ví dụ: memory ban đầu từ 512 mb thành 1024 mb.
3. **Cluster Autoscaler**: Cluster Autoscaler không trực tiếp scale Pod mà điều chỉnh số lượng Worker Node trong Cluster.

---
## Deployment & ReplicaSet

![[Pasted image 20260317160333.png]]

**Deployment**

- **Deployment** là một resource trong Kubernetes dùng để quản lý, giám sát các **Pod** và **ReplicaSet**.
- Nó giúp:
	- Triển khai (deploy-create) ứng dụng mới.
	- Rolling update ứng dụng mà không downtime.
	- Rollback (quay lại version cũ) nếu có lỗi.
	- Tự động phục hồi khi Pod bị crash.

**ReplicaSet**: **ReplicaSet** là **một controller** đảm bảo rằng **một số lượng Pod nhất định luôn chạy** trong cluster theo Desire State.

Ví dụ:

- Bạn yêu cầu có **3 replicas** → ReplicaSet đảm bảo luôn có đúng **3 Pod**.
- Nếu 1 Pod chết → ReplicaSet tự động tạo lại Pod mới.
- Nếu có 4 Pod đang chạy (thừa) → nó sẽ xóa bớt 1 cái.

**Mối quan hệ giữa Deployment và ReplicaSet**

- Deployment là một cấp quản lý cao hơn ReplicaSet. Thay vì trực tiếp quản lý Pod, Deployment quản lý ReplicaSet, còn ReplicaSet quản lý Pod.
- Một Deployment có thể quản lý nhiều ReplicaSet. Mỗi replicaset quản lý nhiều pod

```
Deployment: nginx
  |
  ├── ReplicaSet A (nginx:1.27)
  |     └── 0 Pods
  |
  └── ReplicaSet B (nginx:1.28)
        ├── Pod B1
        ├── Pod B2
        └── Pod B3
```

**Nếu không dùng Deployment**

Nếu bạn chỉ dùng ReplicaSet hoặc Pod:

- Không có rollback.
- Cập nhật phải xóa và apply lại thủ công.
- Không có chiến lược rolling update.
- Dễ gây downtime.

Vì vậy, **trong thực tế 99% người ta triển khai ứng dụng qua Deployment**, không trực tiếp dùng ReplicaSet.

---
## StatefulSet

**StatefulSet** là Kubernetes Controller dùng để quản lý các ứng dụng Stateful – những ứng dụng cần duy trì danh tính ổn định và thường cần persistent storage giữa các lần Pod được tạo lại.

Nếu sử dụng Deployment, Pod có thể được tạo lại với tên và danh tính khác. Điều này không thuận tiện cho các ứng dụng cần danh tính ổn định ==> StatefulSet giải quyết vấn đề đó.

Ví dụ các ứng dụng thường triển khai bằng **StatefulSet**:

- Database: MySQL, PostgreSQL, MongoDB.
- Distributed database: Cassandra, CockroachDB.
- Message broker: Kafka, ZooKeeper.
- Distributed storage: Ceph.

![[Pasted image 20261223151525.png]]

Phân loại:

| Stateless application                             | Stateful application                               |
| ------------------------------------------------- | -------------------------------------------------- |
| Không cần giữ trạng thái cục bộ giữa các lần chạy | Cần duy trì dữ liệu hoặc trạng thái                |
| Các replica thường có thể thay thế lẫn nhau       | Mỗi replica có thể có danh tính hoặc dữ liệu riêng |
| Ví dụ: Nginx, frontend, REST API                  | Ví dụ: MySQL, MongoDB, Kafka                       |

**Các đặc điểm quan trọng:**

**Stable Network identity:**

ví dụ: StatefulSet có tên `mysql` với 3 replicas
- `mysql-0`
- `mysql-1`
- `mysql-2`

Điểm quan trọng:

- Pod có tên theo thứ tự ordinal: `mysql-0`, `mysql-1`, `mysql-2`.
- Mỗi Pod có hostname ổn định.
- Khi Pod bị xóa và tạo lại, Kubernetes sử dụng lại tên tương ứng. ví dụ xoá `mysql-1` thì StatefulSet sẽ tạo Pod thay thế với tên cũng là `mysql-1`
- Tên Pod được giữ nguyên, nhưng **UID của Pod mới sẽ khác UID của Pod cũ**.
- Trong khi Deployment sẽ thay đổi tên Pod mới. ví dụ: tên pod cũ là `nginx-7d8f9c6b5d-abc12` còn tên pod mới là  `nginx-7d8f9c6b5d-def34`, 

**Stable Persistent Storage**:

- Mỗi Pod có thể được cấp một PersistentVolumeClaim (PVC) riêng thông qua `volumeClaimTemplates`.
- Điểm khác biệt với Deployment: StatefulSet hỗ trợ tự động tạo PVC riêng cho từng replica bằng `volumeClaimTemplates`. Trong khi đó nếu Deployment muốn mỗi replica đều có riêng PVC thì phải tự cấu hình.

---
## DaemonSet

**DaemonSet** là Kubernetes Controller đảm bảo mỗi Node phù hợp trong cluster chạy một bản Pod của DaemonSet.

Ví dụ:

- Bạn có Kubernetes Cluster gồm 5 worker nodes.
- Bạn muốn cài một logging agent trên tất cả các Node để thu thập log từ container.
- Nếu sử dụng Deployment với 5 replicas, Kubernetes không bảo đảm mỗi Node có đúng một Pod.

==> DaemonSet giải quyết bài toán này.

![[Pasted image 20261224162122.png]]

---
## Job

- Job là Kubernetes Controller đảm bảo một hoặc nhiều Pod thực hiện một tác vụ cho đến khi đạt đủ số lần hoàn thành thành công (successful completions) theo yêu cầu.
- Khác với Deployment, Job không cố gắng duy trì Pod chạy liên tục.

**Các tham số quan trọng**

| Field                     | Ý nghĩa                                               |
| ------------------------- | ----------------------------------------------------- |
| `completions`             | Tổng số lần chạy thành công cần đạt                   |
| `parallelism`             | Số Pod chạy đồng thời                                 |
| `backoffLimit`            | Số lần retry trước khi bỏ cuộc (mặc định 6)           |
| `activeDeadlineSeconds`   | Timeout cứng, tính cả thời gian retry                 |
| `ttlSecondsAfterFinished` | Tự dọn Job + Pod sau khi xong                         |
| `restartPolicy`           | Phải là `Never` hoặc `OnFailure`, không được `Always` |

**Ba kiểu Job**

- _Non-parallel_: `completions: 1`, `parallelism: 1` — chạy một lần, ví dụ migration.
- _Fixed completion count_: `completions: 10`, `parallelism: 3` — xử lý đúng 10 item, 3 worker song song.
- _Work queue_: bỏ `completions`, chỉ đặt `parallelism: 5` — các worker tự lấy việc từ queue, Job xong khi một Pod exit 0 và không còn Pod nào chạy.

---
## CronJob

- CronJob là Kubernetes Controller dùng để tạo Job theo một lịch trình định kỳ, tương tự cron trên Linux.
- CronJob không trực tiếp chạy container. Nó tạo Job theo lịch, sau đó Job tạo Pod để thực thi task.

Ví dụ:

- Backup database mỗi ngày lúc 2 giờ sáng.
- Cleanup logs mỗi tuần.
- Đồng bộ dữ liệu mỗi 15 phút.
- Tạo báo cáo vào cuối mỗi tháng

---
# Services, Load Balancing, and Networking

## Services

![[Pasted image 20260317160349.png]]

![[Pasted image 20260317160359.png]]

**Vấn đề:**
Khi chạy ứng dụng trong K8s:

- Mỗi **Pod** đều có **IP riêng**.
- Nhưng IP này **thay đổi mỗi khi Pod bị xóa hoặc tạo lại** (ví dụ khi restart, scale,…).

➡️ Nếu các Pod khác hoặc người dùng bên ngoài muốn truy cập vào Pod, họ **không thể dựa vào IP trực tiếp**, vì nó **liên tục thay đổi**.

Trong Kubernetes, Service là một đối tượng cung cấp một địa chỉ mạng ổn định (stable network endpoint) để các thành phần khác có thể truy cập đến một nhóm Pod mà không phải phụ thuộc vào vòng đời hay IP của từng Pod.

Nói đơn giản:

> Service tạo và gán **một địa chỉ IP cố định (IP tĩnh) và DNS name ổn định**, mỗi service sẽ được gán 1 domain do người dùng lựa chọn, giúp các Pod khác (hoặc người dùng bên ngoài) có thể **giao tiếp với ứng dụng bên trong cluster** thông qua domain, dù Pod thực tế có thay đổi bao nhiêu lần.


Vì Service gán một IP cố định cho 1 nhóm Pod, khi một Pod khác truy cập vào service thì nó không cần phải biết IP của từng Pod thuộc service.

**Các loại Service trong Kubernetes**

| Loại                     | Mục đích                      | Mô tả                                                                                                                                                                                 |
| ------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ClusterIP (mặc định)** | Truy cập nội bộ               | Chỉ cho phép các Pod trong cùng cluster truy cập (thường dùng để kết nối giữa các microservice).                                                                                      |
| **NodePort**             | Truy cập từ bên ngoài cluster | Mở một port trên tất cả các node, người ngoài cluster có thể truy cập vào Service thông qua bất kỳ Node IP nào --> vậy nên 1 port được chọn trên toàn bộ Node chỉ dành cho 1 Service. |
| **LoadBalancer**         | Truy cập từ Internet          | Thường dùng khi triển khai trên cloud (AWS, GCP, Azure). Cho phép expose Service ra bên ngoài cluster thông qua một external load balancer.                                           |
| **ExternalName**         | Chuyển hướng DNS              | Trỏ Service đến một tên miền bên ngoài (không có Pod nào trong cluster).                                                                                                              |

Sự khác biệt giữa LoadBalancer và NodePort:
- Với NodePort: đường vào Service có thể thông qua nhiều Node IP khác nhau
- Với LoadBalancer: đường vào Service chỉ có duy nhất một IP của external LoadBalancer. Các Node IP phía sau là các backend của loadbalancer

```ad-note
Khi nói `Node IP` nghĩa là IP của node worker của k8s

```

Ví dụ NodePort:

![[Pasted image 20261228144954.png]]

Ví dụ LoadBalancer:

![[Pasted image 20261228145449.png]]

---
## Ingress

![ingress-diagram](Images/ingress.svg)

**Tại sao Kubernetes cần Ingress**

Hãy tưởng tượng bạn đang triển khai một hệ thống microservices với các thành phần:

- Frontend
- Backend API
- Authentication Service
- Payment Service

Mỗi thành phần chạy trên nhiều Pod và được expose bằng một ClusterIP Service.

Nếu muốn người dùng bên ngoài Internet truy cập các ứng dụng này, bạn cần một cơ chế đưa traffic vào cluster.

Có thể sử dụng Service type `NodePort` hoặc `LoadBalancer`, nhưng nếu mỗi ứng dụng có một LoadBalancer riêng thì có thể dẫn đến:

- Nhiều LoadBalancer cần quản lý.
- Nhiều địa chỉ IP hoặc hostname bên ngoài.
- Khó quản lý TLS certificate tập trung.
- Khó quản lý routing theo hostname và URL path.
- Tốn chi phí nếu sử dụng cloud Load Balancer.

Ví dụ, bạn muốn triển khai các domain:

|Domain|Ứng dụng|
|---|---|
|`app.example.com`|Frontend|
|`api.example.com`|Backend API|
|`auth.example.com`|Authentication|
|`shop.example.com/payment`|Payment API|

Thay vì expose từng ứng dụng bằng một LoadBalancer riêng, bạn có thể sử dụng một điểm tiếp nhận traffic HTTP/HTTPS và định tuyến đến các Service tương ứng.

==> Đó chính là mục đích của Ingress Controller.

Thay vì expose từng ứng dụng bằng `LoadBalancer`, bạn chỉ expose **Ingress Controller** bằng một Service `type: LoadBalancer`. Các ứng dụng còn lại chỉ cần dùng ClusterIP.

==> toàn bộ k8s cluster chỉ có Service của Ingress Controller là `type: LoadBalancer` 

Các ứng dụng còn lại sử dụng Service `ClusterIP` và được Ingress Controller định tuyến theo hostname hoặc URL path.

Ingress là một Kubernetes API resource, dùng để khai báo các quy tắc định tuyến HTTP và HTTPS đến các Service trong cluster.

Ingress thường được sử dụng để cấu hình:

- Routing theo hostname.
- Routing theo URL path.
- TLS termination.
- Một số hành vi HTTP routing khác tùy Ingress Controller.


![ingress-fanout-diagram](Images/ingressFanOut.svg)
![ingress-namebase-diagram](Images/ingressNameBased.svg)

---
## Ingress Controller

Nếu Ingress chỉ là một resource khai báo routing rules thì thành phần nào thực sự nhận request và xử lý routing?

Đó là **Ingress Controller**.

Ingress Controller là một ứng dụng chạy trong Kubernetes, có nhiệm vụ:

1. Theo dõi các Ingress resource thông qua Kubernetes API.
    
2. Đọc các routing rules được khai báo.
    
3. Theo dõi các Service và EndpointSlice liên quan.
    
4. Chuyển đổi cấu hình Kubernetes thành cấu hình routing của proxy.
    
5. Nhận traffic và chuyển request đến backend phù hợp.

**Ingress Controller không phải là Ingress**

Đây là điểm rất quan trọng:

| Ingress                       | Ingress Controller                                   |
| ----------------------------- | ---------------------------------------------------- |
| Kubernetes API resource       | Ứng dụng chạy trong cluster                          |
| Khai báo routing rules        | Thực thi routing rules                               |
| Chứa host, path, backend, TLS | Nhận traffic và proxy traffic                        |
| Không tự xử lý request        | Thực sự xử lý request                                |
| Được lưu trong Kubernetes API | Thường chạy dưới dạng Deployment/DaemonSet + Service |

Một số Ingress Controller phổ biến: Traefik, Ingress NGINX, HAProxy

Lưu ý: Dự án cộng đồng **Ingress NGINX** (`kubernetes/ingress-nginx`) đã ngừng bảo trì từ tháng 3/2026. Với hệ thống mới nên dùng Gateway API hoặc Ingress Controller khác.

---
## IngressClass

---
## Gateway API

GatewayClass, Gateway, HTTPRoute

---
## EndpointSlice

![[Pasted image 20261224171224.png]]

EndpointSlice là Kubernetes resource lưu danh sách các network endpoints (thường là IP và port của Pod) đang đứng phía sau một Service.

Service có nhiệm vụ cung cấp một địa chỉ truy cập ổn định. Nhưng Kubernetes cần biết:

- Có những Pod nào thuộc Service này?
- IP của từng Pod là gì?
- Pod đang sẵn sàng nhận traffic hay không?
- Pod đang ở Node và Zone nào?

EndpointSlice chính là nơi lưu thông tin endpoint để các thành phần networking sử dụng.

Khi có thay đổi, EndpointSlice cũng được cập nhật:

| Sự kiện              | Thay đổi trong EndpointSlice                                  |
| -------------------- | ------------------------------------------------------------- |
| Tạo thêm Pod phù hợp | Thêm endpoint                                                 |
| Xóa Pod              | Loại bỏ endpoint hoặc cập nhật trạng thái                     |
| Pod chưa Ready       | Endpoint không được xem là ready để nhận traffic thông thường |
| Pod trở lại Ready    | Endpoint được đánh dấu ready                                  |
| Pod thay đổi IP      | Cập nhật địa chỉ endpoint                                     |

---
## Network Policy

NetworkPolicy là Kubernetes resource dùng để kiểm soát Pod nào được phép gửi traffic đến Pod nào, trên port và protocol nào.

Bạn có thể hình dung NetworkPolicy giống như Firewall Rules ở cấp độ Pod.

Nếu không cấu hình NetworkPolicy, mặc định Kubernetes cho phép Pod giao tiếp với các Pod khác mà không bị NetworkPolicy hạn chế.

Có hai hướng kiểm soát traffic:

- **Ingress:** Traffic đi vào Pod.
- **Egress:** Traffic đi ra từ Pod.

Ngoài ra, nếu nhiều NetworkPolicy cùng áp dụng cho một Pod và một hướng, các rule Allow được cộng hợp (union), chứ không có thứ tự ưu tiên kiểu Firewall ACL.

---
# Storage

## Volume

**Volume là một cơ chế cung cấp filesystem hoặc storage cho Container bên trong Pod.**

Một Pod có thể có nhiều Volume và một Volume có thể được mount vào nhiều container trong cùng Pod.

Điểm quan trọng:

- Volume có vòng đời gắn với Pod.
    
- Container trong cùng Pod có thể chia sẻ dữ liệu thông qua Volume.
    
- Dữ liệu có thể tồn tại qua việc container restart, tùy loại Volume.
    
- Không phải tất cả Volume đều có khả năng lưu trữ dữ liệu lâu dài.

**Các loại Volume phổ biến**

Kubernetes hỗ trợ nhiều loại Volume với mục đích khác nhau.

| Volume                | Đặc điểm                               | Use case                   |
| --------------------- | -------------------------------------- | -------------------------- |
| emptyDir              | Storage tạm thời, gắn với vòng đời Pod | Cache, temporary files     |
| hostPath              | Mount thư mục từ node vào Pod          | Monitoring agent, lab      |
| configMap             | Mount cấu hình vào Pod                 | Application config         |
| secret                | Mount dữ liệu nhạy cảm                 | Certificates, credentials  |
| persistentVolumeClaim | Sử dụng storage thông qua PVC          | Database, persistent files |
| projected             | Gộp nhiều nguồn dữ liệu vào một Volume | Token, config, secret      |

---
## Projected Volume

Projected Volume là một loại Volume trong Kubernetes cho phép **kết hợp dữ liệu từ nhiều nguồn khác nhau vào cùng một thư mục bên trong Container**.

Các nguồn dữ liệu được hỗ trợ gồm:

1. `Secret`
2. `ConfigMap`
3. `DownwardAPI`: metadata của Pod, ví dụ: Pod name, namespace, labels
4. `ServiceAccountToken`

Ví dụ, một ứng dụng cần:

- File cấu hình `application.yaml` từ ConfigMap.
- File chứa database password từ Secret.
- Kubernetes API token từ ServiceAccount.
- Thông tin Pod như tên Pod, namespace từ DownwardAPI.

Thay vì mount 4 Volume riêng biệt, bạn có thể sử dụng một Projected Volume để đưa tất cả vào cùng một thư mục.

---
## Ephemeral Volume

Ephemeral Volume là nhóm Volume cung cấp vùng lưu trữ có vòng đời ngắn, thường gắn với Pod thay vì lưu trữ dữ liệu lâu dài độc lập với Pod.

Ví dụ:

- Lưu file tạm trong quá trình xử lý.
- Cache dữ liệu.
- Lưu dữ liệu trung gian khi chạy batch job.
- Chia sẻ file giữa nhiều Container trong cùng Pod.

Khi Pod bị xóa, dữ liệu của các Ephemeral Volume thông thường cũng bị xóa theo.

Kubernetes có một số loại Ephemeral Volume khác nhau.

**Các loại Ephemeral Volume**

**1.** **emptyDir**

- Volume trống được tạo khi Pod được gán vào Node và dùng chung giữa các Container trong Pod.
- Khi Pod bị xóa khỏi Node, dữ liệu sẽ bị xóa.

**2. Generic Ephemeral Volume**

- Tạo một PVC riêng gắn với vòng đời của Pod, sử dụng StorageClass để cấp phát storage.
- Phù hợp khi cần block storage hoặc filesystem có tính chất tạm thời.

**3. CSI Ephemeral Volume**

- Cho phép CSI driver cung cấp storage trực tiếp thông qua Pod specification, không cần tạo PVC theo cách thông thường.

---
## Persistent Volume

![[Pasted image 20261224165726.png]]

PersistentVolume (PV) là một tài nguyên storage trong Kubernetes cluster, được cung cấp bởi administrator hoặc được tạo động thông qua StorageClass.

PV đại diện cho một storage resource thực tế.

Ví dụ:

- Một EBS Volume trên AWS.
- Một Persistent Disk trên GCP.
- Một Azure Disk.
- Một NFS share.
- Một volume được cung cấp bởi Ceph hoặc Longhorn.

Kubernetes có các **Access Modes** chính:

|Access Mode|Ý nghĩa|
|---|---|
|ReadWriteOnce (RWO)|Có thể mount Read/Write bởi một node|
|ReadOnlyMany (ROX)|Có thể mount Read-only bởi nhiều node|
|ReadWriteMany (RWX)|Có thể mount Read/Write bởi nhiều node|
|ReadWriteOncePod (RWOP)|Chỉ một Pod được mount Read/Write|

Một điểm rất dễ nhầm:

**ReadWriteOnce không có nghĩa là chỉ một Pod được truy cập.**

Nó có nghĩa là storage được mount Read/Write bởi một node. Nhiều Pod trên cùng node có thể sử dụng storage đó nếu các điều kiện khác cho phép.

**PersistentVolume Reclaim Policy**

Khi PVC bị xóa, điều gì xảy ra với PV và dữ liệu bên trong?

Kubernetes có ba chính sách đáng chú ý:

| Policy  | Hành vi                                                     |
| ------- | ----------------------------------------------------------- |
| Retain  | Giữ lại PV và dữ liệu, cần xử lý thủ công                   |
| Delete  | Xóa PV và yêu cầu provisioner xóa storage backend tương ứng |
| Recycle | Cơ chế cũ, đã deprecated                                    |

---
## Persistent Volume Claims

**PersistentVolumeClaim là một yêu cầu sử dụng storage được gửi từ ứng dụng đến Kubernetes.**

Điểm khác biệt:

- PV đại diện cho tài nguyên storage.
- PVC đại diện cho nhu cầu sử dụng storage.

Ví dụ:

Một developer triển khai PostgreSQL nhưng không cần quan tâm database sẽ lưu trên AWS EBS, NFS hay Ceph.

Developer chỉ cần yêu cầu:

- Dung lượng: 20Gi.
- Access Mode: ReadWriteOnce.
- StorageClass: gp3.

Kubernetes sẽ xử lý việc tìm hoặc tạo storage phù hợp.

Khi tạo PVC, Kubernetes sẽ tìm một PV phù hợp với yêu cầu.

Điều kiện matching bao gồm:

- PV có đủ dung lượng.
- Access Mode tương thích.
- StorageClass tương ứng.
- Volume mode và các điều kiện binding khác tương thích.

Một PVC có thể có các trạng thái:

| Status  | Ý nghĩa                                        |
| ------- | ---------------------------------------------- |
| Pending | Chưa tìm được hoặc chưa provision được storage |
| Bound   | Đã liên kết với một PV                         |
| Lost    | PV đã bị mất hoặc không còn khả dụng           |

---
## StorageClass

**StorageClass (SC)** là một đối tượng trong Kubernetes mô tả **kiểu storage (loại lưu trữ)** mà cluster sẽ cung cấp khi tạo PersistentVolume (PV).

**Static Provisioning:** người quản trị tự tạo PV trước sau đó match PVC với PV vừa tạo. Nghĩa là PV phải tồn tại trước khi tạo PVC

**Dynamic Provisioning**: Khi bạn tạo một **PVC (PersistentVolumeClaim)** mà không chỉ định PV cụ thể, Kubernetes sẽ tìm xem PVC đó yêu cầu StorageClass nào, và **tự động tạo PV mới** theo quy tắc của StorageClass. Nghĩa là phải tạo StorageClass trước.

Không có StorageClass → bạn phải tạo PV thủ công mỗi lần.  
Có StorageClass → Kubernetes tự tạo PV đúng kích thước theo nhu cầu PVC.

StorageClass giúp:

1. **Tự động cấp phát Persistent Volume** (Dynamic Volume Provisioning)
    
2. Cho phép **nhiều loại storage khác nhau** cùng tồn tại trong một cluster
    - SSD
    - HDD
    - Network storage
    - NFS
    - Ceph RBD
    - GlusterFS
    - AWS EBS
    - GCE PD
    - Longhorn / OpenEBS
3. Quy định các thuộc tính của storage:
    - tốc độ đọc ghi
    - loại disk
    - chính sách reclaim
    - mount options
    - filesystem dùng ext4/xfs
    - provisioner sử dụng

Một StorageClass bao gồm các thành phần chính:
- **Provisioner** (quan trọng nhất): là **plugin tạo ra** PersistentVolume.
- **Parameters** – tham số cấu hình: Mỗi provisioner có một set config khác nhau.
- Reclaim Policy: Định nghĩa: _PVC bị xóa → PV sẽ làm gì?_
- Volume Binding Mode

Có 2 mode cho VolumeBindingMode:

| Mode                     | Ý nghĩa                                       |
| ------------------------ | --------------------------------------------- |
| **Immediate**            | Provision và bind PV ngay khi PVC được tạo    |
| **WaitForFirstConsumer** | Chờ Pod sử dụng PVC rồi mới provision/bind PV |

---
## VolumeSnapshot
---
# Configuration

![[Pasted image 20261224165919.png]]

## ConfigMaps

**ConfigMap** là một **đối tượng (resource)** dùng để lưu trữ dữ liệu cấu hình không nhạy cảm (non-sensitive configuration) và tách cấu hình ra khỏi code của container

👉 **Mục đích chính**:

- Lưu các giá trị cấu hình như:
    - biến môi trường
    - file `.conf`, `.properties`, `.yaml`
    - tham số cấu hình của ứng dụng
- Cho phép **cùng một image** chạy ở nhiều môi trường (dev / test / prod) với cấu hình khác nhau
- Dễ bảo trì, dễ thay đổi, đúng triết lý **12-Factor App**

📌 **Không dùng ConfigMap cho dữ liệu nhạy cảm**

- Mật khẩu, token, key → **Secret**

ConfigMap lưu dữ liệu dưới dạng **key – value**. Ví dụ:

```
DB_HOST=localhost
DB_PORT=3306
APP_ENV=production
```

Hoặc nguyên **nội dung của file cấu hình**:

```
server:
  port: 8080
logging:
  level: info
```

**ConfigMap hoạt động thế nào bên trong?**

- ConfigMap **không nằm trong container image**
- Kubelet (trên node) sẽ:
    1. Lấy ConfigMap thông qua API Server (cụ thể là **etcd** sẽ lưu trữ ConfigMap)
    2. Inject vào Pod:
        - env
        - hoặc volume (file)
- Nếu **ConfigMap thay đổi**:
    - **Mount dạng volume** → file được cập nhật (có delay vài giây)
    - **Env var** → **phải restart Pod mới nhận**

**Các cách sử dụng ConfigMap trong Pod:**

**Cách 1:** Inject toàn bộ ConfigMap thành Environment Variables
**Cách 2:** Mount ConfigMap thành Volume.

---
## Secrets

**Secret** là một **Kubernetes resource** dùng để **lưu trữ dữ liệu NHẠY CẢM**, ví dụ:
- mật khẩu database
- API key
- token
- SSH private key
- TLS certificate

👉 Mục tiêu chính:

- **Không hard-code thông tin nhạy cảm vào code**
- **Không để lộ trong image**
- Quản lý tập trung qua Kubernetes API

📌 Về bản chất:

> Secret = **key – value store** giống ConfigMap,  
> nhưng **dành riêng cho dữ liệu nhạy cảm**


**Vì sao không dùng ConfigMap cho dữ liệu nhạy cảm?**

| Lý do      | Giải thích                            |
| ---------- | ------------------------------------- |
| Bảo mật    | ConfigMap là plaintext                |
| Phân quyền | Secret có cơ chế RBAC chặt hơn        |
| Chuẩn K8s  | Kubernetes quy ước: nhạy cảm → Secret |
| Tích hợp   | TLS, imagePullSecrets, serviceAccount |

⚠️ Lưu ý quan trọng:

> Secret **KHÔNG tự động mã hóa mạnh**, mà chỉ **base64 encoding**, bất kỳ ai có giá trị Base64 đều có thể decode ngược lại.

**🔹Secret lưu dữ liệu dạng key – value (Base64)**. Ví dụ:

```yaml
data:
  DB_USER: YWRtaW4=
  DB_PASS: cGFzc3dvcmQ=
```

**Giải mã:**

```shell
echo YWRtaW4= | base64 -d
```

👉 Base64 ≠ encryption  
👉 Chỉ để tránh lộ plaintext trực tiếp

**Các loại Secret trong Kubernetes**

| Type                                  | Mục đích                                    |
| ------------------------------------- | ------------------------------------------- |
| `Opaque`                              | Secret generic, tùy ý key-value             |
| `kubernetes.io/tls`                   | Lưu TLS certificate và private key          |
| `kubernetes.io/dockerconfigjson`      | Lưu thông tin xác thực Container Registry   |
| `kubernetes.io/basic-auth`            | Lưu username và password                    |
| `kubernetes.io/ssh-auth`              | Lưu SSH private key                         |
| `kubernetes.io/service-account-token` | Lưu ServiceAccount token theo cơ chế legacy |

**Secret hoạt động thế nào bên trong?**

Luồng thực tế:

1️⃣ Bạn tạo Secret  
2️⃣ Secret lưu trong **etcd**  
3️⃣ API Server trả Secret khi Pod được tạo  
4️⃣ **kubelet**:
- fetch Secret
- mount hoặc inject vào container  
5️⃣ Container sử dụng

📌 Nếu Secret thay đổi:
- **Mount dạng volume** → cập nhật sau vài giây
- **Env var** → phải restart Pod

**Sử dụng Secret trong Pod**: 

**Cách 1:** Inject toàn bộ Secret thành Environment Variables
**Cách 2:** Mount Secret thành Volume

**Secret có thực sự an toàn không?**

👉 **Mặc định: KHÔNG đủ an toàn cho production**

Rủi ro:
- Lưu plaintext trong etcd
- base64 dễ decode
- Người có quyền đọc Secret → xem được

**Các cơ chế bảo mật cho Secret nên biết:**

- **RBAC:** kiểm soát ai được phép truy cập Secret.
- **Encryption at rest**: mã hoá secret khi lưu trong etcd.
- **External Secrets Management:** Trong môi trường Production, thay vì quản lý toàn bộ credentials trực tiếp trong Kubernetes, nhiều tổ chức sử dụng hệ thống quản lý secrets bên ngoài. Ví dụ: Hashicorpt Vault, ESO, AWS secret manager, ...

---
# Access Control - Security

## Service Account

ServiceAccount (SA) là một loại Identity trong Kubernetes, được thiết kế dành cho các workload chạy bên trong cluster.

Nói đơn giản:

- User Identity: Đại diện cho con người hoặc hệ thống bên ngoài cluster.
- ServiceAccount Identity: Đại diện cho ứng dụng, Pod hoặc workload bên trong cluster.

Ví dụ:

- Bạn có một Pod chạy ứng dụng Backend. Ứng dụng cần gọi Kubernetes API để lấy danh sách Pod trong một namespace.
- Kubernetes cần biết Pod nào đang thực hiện request đó.
- Bạn có thể gán một ServiceAccount cho Pod để xác định danh tính của workload.

Luồng hoạt động:

1. Bạn tạo ServiceAccount.
2. Gán ServiceAccount vào Pod.
3. Kubernetes cung cấp token cho workload thông qua cơ chế projected volume (mặc định đối với các Pod sử dụng ServiceAccount thông thường).
4. Ứng dụng sử dụng token để xác thực khi gọi Kubernetes API
5. API Server xác định request đến từ ServiceAccount tương ứng.
6. RBAC quyết định ServiceAccount đó được phép thực hiện hành động nào.

**ServiceAccount Token:**

Khi Pod sử dụng ServiceAccount, Kubernetes có thể cung cấp token thông qua projected volume. Thông thường token được mount tại:

```
/var/run/secrets/kubernetes.io/serviceaccount/
├── ca.crt
├── namespace
└── token
```

Ý nghĩa:

| File        | Chức năng                                                 |
| ----------- | --------------------------------------------------------- |
| `token`     | Bearer token dùng xác thực với API Server                 |
| `ca.crt`    | CA certificate để xác minh TLS certificate của API Server |
| `namespace` | Namespace của Pod                                         |

 Một điểm cần nhớ:

- Token hiện đại thường là bound ServiceAccount token, có thời hạn và được kubelet tự động làm mới khi cần.
- Kubernetes không còn tự động tạo Secret chứa ServiceAccount token lâu dài cho mỗi ServiceAccount như các phiên bản cũ.
- Có thể tạo token thủ công bằng `kubectl create token`

---
## RBAC

**RBAC (Role-Based Access Control) là cơ chế phân quyền dựa trên vai trò (Role) trong Kubernetes.**

RBAC quyết định một Identity được phép thực hiện những hành động nào trên những resource nào.

RBAC có bốn thành phần chính:

1. Role
2. ClusterRole
3. RoleBinding
4. ClusterRoleBinding

---
## Role

**Role là Kubernetes API Object dùng để định nghĩa một tập hợp quyền truy cập trên các resource trong một namespace cụ thể.**

Ví dụ:

Bạn có namespace `development` và muốn cấp cho Developer những quyền sau:

- Xem danh sách Pod.
- Xem chi tiết Pod.
- Xem logs của Pod.
- Không được xóa Pod.
- Không được chỉnh sửa Deployment.

Thay vì cấp toàn quyền, bạn có thể tạo Role chỉ chứa các quyền cần thiết.

---
## Cluster Role

**ClusterRole cũng là một Kubernetes API Object dùng để định nghĩa tập hợp quyền truy cập, nhưng phạm vi sử dụng rộng hơn Role.**

Điểm khác biệt quan trọng:

- Role: Định nghĩa quyền trong phạm vi một namespace.
- ClusterRole: Định nghĩa quyền có thể áp dụng trên phạm vi toàn cluster hoặc các resource không thuộc namespace.

---
## RoleBinding

**RoleBinding là Kubernetes API Object dùng để gắn một Role hoặc ClusterRole với một hoặc nhiều Subject trong một namespace cụ thể.**

Subject có thể là:

- User.
- Group.
- ServiceAccount

Hãy nhớ:

- Role định nghĩa quyền.
- RoleBinding cấp những quyền đó cho Identity.

Một Role có thể được gắn cho nhiều Subjet trong cùng 1 RoleBinding.
Một Subject có thể tham gia vào nhiều Role khác nhau thông qua nhiều RoleBinding khác nhau

---
## ClusterRoleBinding

**ClusterRoleBinding là Kubernetes API Object dùng để gắn ClusterRole với một hoặc nhiều Subject trên phạm vi toàn cluster.**

Khác với RoleBinding, ClusterRoleBinding không thuộc về một namespace cụ thể.

Ví dụ:

Bạn muốn cấp cho ServiceAccount `monitoring-sa` quyền đọc:

- Pods trên tất cả namespace.
- Nodes.
- Services.
- Endpoints.

---
# Policies

## Limit Range

LimitRange là Kubernetes resource cho phép Admin đặt các giới hạn tài nguyên cho từng đối tượng trong một Namespace.

Nó hỗ trợ:

1. Đặt CPU và Memory mặc định nếu Container không khai báo.
2. Đặt giá trị request và limit tối thiểu.
3. Đặt giá trị request và limit tối đa.
4. Kiểm soát tỷ lệ giữa limit và request.
5. Đặt giới hạn Storage cho PVC.

**Ví dụ thực tế**

Giả sử Namespace `dev` được sử dụng bởi nhiều Developer.

Admin muốn đặt chính sách:

|Thuộc tính|CPU|Memory|
|---|---|---|
|Default Request|100m|128Mi|
|Default Limit|500m|512Mi|
|Minimum|50m|64Mi|
|Maximum|1 CPU|1Gi|

Như vậy:

- Nếu Developer không khai báo request/limit, Kubernetes tự thêm giá trị mặc định.
- Nếu Developer yêu cầu CPU tối đa 2 cores, Pod sẽ bị từ chối.
- Nếu Developer yêu cầu Memory thấp hơn mức tối thiểu, Pod cũng bị từ chối.

---
## Resource Quota

ResourceQuota là Kubernetes resource cho phép Admin giới hạn **tổng mức sử dụng tài nguyên của toàn bộ Namespace**.

Khác với LimitRange, ResourceQuota không quan tâm một Container riêng lẻ dùng bao nhiêu, mà theo dõi tổng lượng tài nguyên được khai báo bởi các resource trong Namespace.

**Ví dụ thực tế**

Giả sử Namespace `dev` được cấp ngân sách:

|Tài nguyên|Tổng hạn mức|
|---|---|
|Tổng CPU Request|4 cores|
|Tổng CPU Limit|8 cores|
|Tổng Memory Request|8Gi|
|Tổng Memory Limit|16Gi|
|Số lượng Pod|20|
|Số lượng PVC|5|

Có nghĩa là:

- Developer có thể tạo nhiều Pod, miễn tổng tài nguyên không vượt quota.
- Khi tổng CPU Request của các Pod đạt 4 cores, không thể tạo thêm Pod khiến tổng request vượt 4 cores.
- Không thể tạo Pod thứ 21 nếu quota `pods` đã đạt 20.

---
## PriorityClass

---
# Scheduling

## Assigning Pods to Nodes

Quá trình scheduling diễn ra như thế nào:

1. **Filtering**: Loại bỏ những node không đáp ứng điều kiện của Pod. Ví dụ:

| Điều kiện           | Worker 01 | Worker 02 | Worker 03 |
| ------------------- | --------- | --------- | --------- |
| Đủ CPU Request      | No        | Yes       | Yes       |
| Đủ Memory Request   | Yes       | Yes       | Yes       |
| Đúng Node Selector  | Yes       | Yes       | No        |
| Không bị Taint chặn | Yes       | Yes       | Yes       |
| Kết quả             | Loại      | Giữ lại   | Loại      |

2. **Scoring:** 

Sau khi lọc, scheduler đánh giá các Node còn lại dựa trên những scoring plugins và trọng số được cấu hình.

Ví dụ:

- Node nào còn nhiều tài nguyên hơn
- Pod có nên được phân bố đều giữa các Node không?
- Pod có nên chạy gần các Pod liên quan không?

Scheduler chọn Node có điểm số cao nhất theo kết quả scoring.

Lưu ý: Kubernetes không mặc định luôn chọn Node có nhiều CPU hoặc RAM trống nhất. Quyết định phụ thuộc vào các plugin, cấu hình scheduler và những ràng buộc của Pod.

**Những cách kiểm soát Pod được chạy trên Node nào?**

Có một số cơ chế thường gặp:

| Cơ chế             | Chức năng                                    |
| ------------------ | -------------------------------------------- |
| `nodeName`         | Gán trực tiếp Pod vào một Node cụ thể        |
| `nodeSelector`     | Chọn Node theo Label                         |
| Node Affinity      | Định nghĩa điều kiện chọn Node linh hoạt hơn |
| Pod Affinity       | Ưu tiên hoặc yêu cầu chạy gần Pod khác       |
| Pod Anti-Affinity  | Ưu tiên hoặc yêu cầu tránh chạy gần Pod khác |
| Taint & Toleration | Hạn chế Pod được phép chạy trên Node         |

---
## Taints and Tolerations 

Taint là cơ chế đánh dấu một Node để **ngăn những Pod không có Toleration tương ứng được schedule vào Node đó**.

Cấu trúc Taint:

```
key=value:effect
```

**Quan trọng:** Taint với effect `NoSchedule` và `PreferNoSchedule` chỉ ảnh hưởng đến việc scheduling mới, không đẩy các Pod đang chạy ra khỏi Node. Riêng `NoExecute` sẽ evict các Pod đang chạy nếu không có Toleration tương ứng.

Toleration là cấu hình được khai báo trong PodSpec, cho phép Pod **chấp nhận một hoặc nhiều Taint nhất định** trên Node.

**Nhưng có một điểm rất quan trọng: Toleration chỉ cho phép Pod chạy trên Node có Taint tương ứng, không bắt buộc Pod phải chạy ở Node đó.**

Nếu các Node khác cũng phù hợp, scheduler vẫn có thể chọn Node khác.

| Operator | Ý nghĩa                                   | Ví dụ                                  |
| -------- | ----------------------------------------- | -------------------------------------- |
| `Equal`  | Key và value phải khớp                    | `dedicated=gpu`                        |
| `Exists` | Chỉ cần key tồn tại, không cần khớp value | Bất kỳ giá trị nào của key `dedicated` |

| Effect             | Pod mới                               | Pod đang chạy            |
| ------------------ | ------------------------------------- | ------------------------ |
| `NoSchedule`       | Không cho schedule nếu không tolerate | Không bị ảnh hưởng       |
| `PreferNoSchedule` | Cố gắng tránh schedule                | Không bị ảnh hưởng       |
| `NoExecute`        | Không cho schedule nếu không tolerate | Evict nếu không tolerate |

---
# Basic Tutorials

## Tạo cluster với kubeadm và kubelet

**Bước 0: Chuẩn bị**

Cần tổng cổng ít nhất 3 node: 1 node admin, 1 node master và 1 node worker
- **Node Admin**: Cài `kubectl`, `docker` (dùng containerd làm container runtime)
- **Node Master:** Cài `kubeadm`, `kubelet`, `docker` (dùng containerd làm container runtime), (chỉ cần containerd và có thể không cần docker)
- **Node Worker:** Cài `kubeadm`, `kubelet`, `docker` (dùng containerd làm container runtime)

**Bước 1: Vô hiệu hóa Swap (Trên Node Master, Worker 1, Worker 2)**

- Khi swap bật trên Linux --> OS có thể chuyển bớt dữ liệu từ RAM xuống ổ cứng --> làm hiệu năng pod không ổn định, K8s không thể control hoàn toàn lượng tài nguyên RAM còn trống để scheduling Pod --> Kubelet mặc định **không chạy nếu swap đang bật** --> Nên tắt swap.

```shell
# Vô hiệu hóa tạm thời
sudo swapoff -a
```

```shell
# Vô hiệu hóa vĩnh viễn 
sudo nano /etc/fstab    # Mở file /etc/fstab

# Xóa hoặc comment các dòng có chữ `swap`:

sudo reboot   # lưu lại rồi reboot
```

**Bước 2: Bật các Module Kernel cần thiết (Trên Node Master, Worker 1, Worker 2)**

```shell
# Bật các module overlay và br_netfilter
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Cấu hình sysctl networking cần thiết
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

**Bước 3: Đảm bảo cgroup driver của Docker = systemd (Trên Node Master, Worker 1, Worker 2)**

```shell
sudo containerd config default | sudo tee /etc/containerd/config.toml

# Tìm dòng "SystemdCgroup = false" sửa lại thành "SystemdCgroup = true"
sudo nano /etc/containerd/config.toml

# Khởi động lại containerd service
sudo systemctl restart containerd
```

**Bước 4: Khởi tạo Cluster --> Khởi tạo Control Plane (Trên Node Master)**

- Cần chọn **pod network CIDR** phù hợp với plugin mạng bạn định dùng --> Dùng Calico
- Sau khi chạy thành công, lệnh này sẽ in ra **hai khối thông tin quan trọng**:
1. **Các lệnh cấu hình `kubectl`** (sử dụng trong Bước 5).
2. **Lệnh `kubeadm join`**, token (sử dụng trong Bước 7).

```shell
# Khởi tạo K8s Control Plane
# --pod-network-cidr=192.168.0.0/16 được chọn vì nó là dải mặc định của Calico.
sudo kubeadm init --apiserver-advertise-address=<MASTER_IP_ADDRESS> --pod-network-cidr=192.168.0.0/16
```

**Bước 5: Cấu hình kubectl trên Máy Admin**

- Ở trên máy Master, sau khi tạo control plane xong thì nó sẽ trả về 1 file config chứa context, dó đó cần copy nội dung file này và đưa qua máy admin để sử dụng.

```shell
# Mở file config trên máy Master --> copy nội dung file này
nano /etc/kubernetes/admin.conf
```

- Ở trên máy Admin, tạo file và foler chứa file config được copy từ bên máy Master.

```shell
mkdir -p $HOME/.kube

# Dán nội dung đã copy vào đây:
nano $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Kiểm tra kubectl trên máy Admin (có thể phải đợi vài phút để kubeadm tạo cluster trên máy Master)
kubectl get nodes
```

**Bước 6: Cài đặt CNI plugin (Calico) (Trên máy Admin)**

**CNI Plugin:** 

- **Mỗi Pod có một IP**: Pod A trên node1 có thể trực tiếp kết nối tới Pod B trên node2 bằng IP (không NAT).
- Pod IP phải được gán tự động khi Pod được tạo.
- Mạng giữa các node phải được cấu hình để route traffic giữa Pod IP trên các node.
- CNI = **Container Network Interface** là chuẩn/khung để plugin mạng (Calico, Flannel, Weave, Cilium, v.v.) thực hiện nhiệm vụ này.
- Các nhiệm vụ của CNI Plugin:
	- Cấp phát IP và gắn vào interface của container cho Pod (IPAM) ngay sau khi kubelet tạo Pod.
	- Kết nối Pod vào mạng của node để Pod có interface và route.
	- Cho phép routing giữa các node.

```shell
# Áp dụng Calico Manifest (sử dụng phiên bản mới nhất) 
kubectl apply -f https://docs.tigera.io/calico/latest/manifests/calico.yaml
# hoặc 
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml


# Kiểm tra --> Node Master sẽ chuyển sang `Ready`.
kubectl get pods -n kube-system
kubectl get nodes
```

**Bước 7: Thêm Worker Nodes (Trên Node Worker 1 và Worker 2)**

- Sử dụng lệnh `kubeadm join` đã được in ra sau **Bước 4**. Lệnh này sẽ có dạng:

```shell
kubeadm join <MASTER-IP>:6443 --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:xxxx
  
# hoặc nếu muốn xem lại thì 
sudo kubeadm token create --print-join-command
# Lấy lại CA Certificate Hash
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256

# Tạo token không bao giờ hết hạn (dành cho lab)
sudo kubeadm token create --ttl 0 --print-join-command

# Kiểm tra danh sách các token và thời hạn của chúng (trên node Master)
sudo kubeadm token list
```

**Bước 8: Kiểm tra trạng thái các Nodes trên máy Admin**

```shell
# Có thể phải đợi vài phút để toàn bộ các node chuyển sang trạng thái Ready
kubectl get nodes
```

---
## Deploy an app

1. **Chuẩn bị** container image (ví dụ: `nginx`, `httpd`, `node-app:v1`, …). Không có image ⇒ không tạo deployment được.
2. **Tạo** Deployment, có 2 cách:
- **Tạo nhanh bằng kubectl:**

```bash
# Tạo 1 replica mặc định
kubectl create deployment my-app --image=nginx
```

- **Tạo file YAML rồi apply:**

```bash
kubectl apply -f deployment.yaml
```

- **Tạo deployment và xuất file YAML:**

```bash
kubectl create deployment my-app --image=nginx -o yaml --dry-run=client
```

3. **Xóa Deployment và Service**

```bash
kubectl delete deployment my-app
kubectl delete -f deployment.yaml
```

---
## Explore your app

- `kubectl get` - list resources
- `kubectl describe` - show detailed information about a resource
- `kubectl logs` - print the logs from a container in a pod
- `kubectl exec` - execute a command on a container in a pod

- **Kiểm tra trạng thái:**

```bash
kubectl get deployments              
kubectl describe deployment my-app
```

- **Kiểm tra ReplicaSet:**

```bash
kubectl get rs
```

- **Kiểm tra Pod:**

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <pod-name>
```

- **Xem log của container:**

```bash
kubectl logs <pod-name> -c <container>
```

- **Truy cập vào terminal của container (Exec):**

```bash
kubectl exec -it <pod-name> -- bash
```

- **Truy cập vào API server của Kubernetes cluster thông qua localhost nhờ HTTP proxy để gọi API và tương tác với các resources:**

```bash
# Mở trong terminal khác
kubectl proxy

# Truy cập bằng curl (hoặc trong trình duyệt) để xem thông tin
curl http://127.0.0.1:8001/api/v1/nodes
```

- `kubectl port-forward`: Lệnh này tạo một **đường hầm (tunnel)** từ máy local của bạn tới một Pod (hoặc Service) đang chạy trong cluster, giúp bạn truy cập trực tiếp vào ứng dụng bên trong cluster mà **không cần expose ra ngoài** qua Service/Ingress.

```shell
kubectl port-forward <loại-resource>/<tên> <local-port>:<remote-port>
```

```shell
# Forward port 8080 trên máy local tới port 80 của pod
kubectl port-forward pod/my-app-pod 8080:80

# Forward tới một Service
kubectl port-forward service/my-service 8080:80

# Forward tới một Deployment
kubectl port-forward deployment/my-app 8080:80

# Chỉ định namespace
kubectl port-forward -n my-namespace pod/my-app-pod 8080:80

# Nếu local port và remote port giống nhau, có thể rút gọn
kubectl port-forward pod/my-app-pod 8080
```

Sau khi chạy, bạn có thể truy cập `http://localhost:8080` trên máy mình và traffic sẽ được chuyển tới pod trong cluster. Chỉ dùng cho **development/debug**, không phải giải pháp traffic production lâu dài.

---
## Expose your app publicly

- Mặc định, Pod chỉ có IP nội bộ trong cluster và nó không được expose ra ngoài, và vì Pod có thể mất do Node chết nên Pod thay đổi IP liên tục, không cố định.
- **Service** giải quyết các vấn đề đó bằng cách tạo ra một **địa chỉ truy cập cố định** và expose nó ra ngoài cluster, load-balancing giữa các Pod cùng label.
- Kubernetes có 4 loại service phổ biến:

| Service Type            | Mục đích                                                    |
| ----------------------- | ----------------------------------------------------------- |
| **ClusterIP (default)** | Chỉ truy cập trong nội bộ cluster                           |
| **NodePort**            | Mở port lên node để có thể truy cập từ bên ngoài (dùng NAT) |
| **LoadBalancer**        | Dùng cloud provider để tạo IP public                        |
| **ExternalName**        | Alias đến DNS bên ngoài                                     |

1. **Tạo service**
**Cách 1 — Tạo service nhanh bằng kubectl**
- **Expose kiểu NodePort:**

```bash
# Kubernetes sẽ tự sinh NodePort từ 30000–32767.
kubectl expose deployment my-app --type=NodePort --port=80
```

- **Expose kiểu ClusterIP (default):**

```bash
kubectl expose deployment my-app --port=80
```

- **Expose LoadBalancer:**

```bash
kubectl expose deployment my-app --type=LoadBalancer --port=80
```

**Cách 2 — Viết YAML cho Service**

```bash
kubectl apply -f service.yaml
```

- Tạo file YAML:

```bash
kubectl expose deployment my-app --port=80 -o yaml --dry-run=client
```

2. **Kiểm tra service:**

```bash
kubectl get svc
kubectl get svc <service-name>
kubectl get svc -o wide
kubectl describe svc my-app-service
```

3. **Kiểm tra EndpointSlice** (Endpoints API đã deprecated từ v1.33)

```bash
kubectl get endpointslices
kubectl get endpointslices -l kubernetes.io/service-name=my-app-service
kubectl describe endpointslices -l kubernetes.io/service-name=my-app-service
```

- Service load-balance đến Pod thông qua **EndpointSlice**.
- Nếu endpoints **trống**, service sẽ không gửi traffic được  
→ 90% lỗi là do **label selector không khớp**.

4. **Truy cập ứng dụng qua Service**
- Nếu là **ClusterIP** → chỉ truy cập được từ bên trong cluster.

```bash
kubectl run curl --image=radial/busyboxplus:curl -it
curl http://my-app-service:80
```

- Nếu là **NodePort**

```bash
# Lấy NodePort và Node IP
kubectl get svc my-app-service
kubectl get nodes -o wide

# Dùng NodePort trong URL
http://<node-ip>:30080
```

- Nếu là **LoadBalancer**

```bash
# Cloud provider (AWS, GCP, Azure…) tạo một external IP -> Xem IP và port
kubectl get svc my-app-service
kubectl get nodes -o wide

# Lên trình duyệt
http://<external-ip>:80
# Tạo tunnel/proxy tới loadbalancer
minikube tunnel
```

- **This opens up a browser window that serves your app and shows the app's response**

```
minikube service hello-node
```

5. **Xóa service**

```bash
kubectl delete svc my-app-service
kubectl delete -f service.yaml
```

---
## Scale up your app

- **Scale số replicas:**

```bash
kubectl scale deployment my-app --replicas=5
```

- **Auto-scale (HPA):**

```bash
kubectl autoscale deployment my-app --min=1 --max=10 --cpu-percent=80
```

---
## Update your app

![](https://kubernetes.io/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates2.svg)

![](https://kubernetes.io/docs/tutorials/kubernetes-basics/public/images/module_06_rollingupdates3.svg)

### Cập nhật Deployment (Rolling Update)

- **Thay đổi image:**

```bash
kubectl set image deployment/my-app my-app=nginx:1.25
```

- **Hoặc sửa YAML rồi:**

```bash
kubectl apply -f deployment.yaml
```

---
### Rollback nếu update lỗi

- **Rollback:**

```bash
kubectl rollout undo deployment/my-app
```

- **Rollback về revision cụ thể:**

```bash
kubectl rollout undo deployment/my-app --to-revision=2
```

- **Kiểm tra rollout status:**

```bash
kubectl rollout status deployment/my-app
```

- **Xem history rollout:**

```bash
kubectl rollout history deployment/my-app
```

---
## Delete và Reset cluster với kubeadm

```shell
# Trên máy Admin hoặc các máy dùng kubectl
sudo rm -rf ~/.kube
```

```shell
# Trên tất cả các node (Control Plane và Worker)
# Reset bất kỳ node nào đã từng được `kubeadm init` hoặc `kubeadm join`
sudo kubeadm reset -f

# Xóa các thư mục Kubelet/K8s chính
sudo rm -rf /var/lib/kubelet
sudo rm -rf /var/lib/etcd  # CHỈ TRÊN NODE CONTROL PLANE
sudo rm -rf /etc/kubernetes/

# Xóa cấu hình kubelet + CNI
sudo rm -rf /etc/cni/net.d
sudo rm -rf /var/lib/cni

# Xóa network interface cũ
sudo ip link delete cni0 2>/dev/null
sudo ip link delete flannel.1 2>/dev/null
sudo ip link delete docker0 2>/dev/null
sudo ip link delete vxlan.calico 2>/dev/null
```

```shell
# Restart lại các service
sudo systemctl daemon-reload 
sudo systemctl restart kubelet
```

---
## Lệnh kubectl sau khi tạo cluster

✔ Kiểm tra cluster sau khi tạo
```bash
kubectl cluster-info
kubectl version
kubectl get nodes
kubectl get pods -A
```

| Lệnh                      | Mục đích                         | Ghi chú                                            |
| ------------------------- | -------------------------------- | -------------------------------------------------- |
| `kubectl cluster-info`    | Xem thông tin API Server, DNS    | Kiểm tra xem cluster đã hoạt động chưa             |
| `kubectl version`         | Xem version client & server      | Dùng để kiểm tra compatibility                     |
| `kubectl get nodes`       | Xem danh sách nodes              | Trạng thái phải là _Ready_                         |
| `kubectl get pods -A`     | Liệt kê tất cả pod trong cluster | Kiểm tra pod system: kube-dns, coredns, kube-proxy |

✔ Kiểm tra kubeconfig
```bash
kubectl config view
kubectl config current-context
kubectl config get-contexts
```

| Lệnh                             | Mục đích                | Ghi chú                        |
| -------------------------------- | ----------------------- | ------------------------------ |
| `kubectl config view`            | Xem nội dung kubeconfig | Thường dùng sau `kubeadm init` |
| `kubectl config current-context` | Xem context đang dùng   | Khi có nhiều cluster           |
| `kubectl config get-contexts`    | Liệt kê các context     |                                |

✔ Kiểm tra networking & system components
```bash
kubectl get pods -n kube-system
kubectl get svc -A
kubectl get events -A
```

| Lệnh                              | Mục đích                               | Ghi chú                           |
| --------------------------------- | -------------------------------------- | --------------------------------- |
| `kubectl get pods -n kube-system` | Kiểm tra CNI plugin như Calico/Flannel | Nếu CNI chưa chạy, pod sẽ Pending |
| `kubectl get svc -A`              | Xem tất cả service                     | Kiểm tra kube-dns                 |

✔ Debug khi node lỗi
```bash
kubectl describe node <node>
kubectl get nodes -o wide
kubectl get events -A
```

| Lệnh                                | Mục đích              | Ghi chú                           |
| ----------------------------------- | --------------------- | --------------------------------- |
| `kubectl describe node <node-name>` | Xem chi tiết node     | Debug tài nguyên, điều kiện       |
| `kubectl get events -A`             | Xem lỗi trong cluster |                                   |
| `kubectl get nodes -o wide`         | Xem IP, OS, version   | Kiểm tra node mới join có nhận IP |

✔ Kiểm tra component hệ thống
```shell
kubectl get pods -A
kubectl get ns
```

| Lệnh                                              | Mục đích                          | Ghi chú                                            |
| ------------------------------------------------- | --------------------------------- | -------------------------------------------------- |
| `kubectl get pods -A`                             | Liệt kê tất cả pod trong cluster  | Kiểm tra pod system: kube-dns, coredns, kube-proxy |
| `kubectl get ns`                                  | Xem namespaces                    |                                                    |

---
## Context - kubeconfig

```shell
# Xem danh sách context:
kubectl config get-contexts

# Xem context hiện tại:
kubectl config current-context

# Chuyển context:
kubectl config use-context <name>

# Tạo/đặt một context mới (liên kết cluster + user + namespace):
kubectl config set-context <context name> --cluster=cluster-name --user=user-name --namespace=team-a

# Xóa context:
kubectl config delete-context <context name>

# Xem file kubeconfig đầy đủ đang dùng
kubectl config view
# hoặc view theo cấu trúc YAML đẹp:
kubectl config view --minify=false 
```

- **Chỉ định file kubeconfig cho kubectl sử dụng**

```bash
# Chỉ định kubectl dùng file kubeconfig nào (cụ thể cho một lệnh):
kubectl --kubeconfig /path/to/myconfig get pods

# Hoặc đặt biến môi trường (dùng với mọi lệnh trong cùng terminal nhưng sẽ mất sau mỗi lần reboot): 
export KUBECONFIG=/path/to/myconfig
```

```shell
# Cách gán vĩnh viễn biến môi trường KUBECONFIG không cần phải gán lại sau khi reboot
# 1. Mở tệp cấu hình shell (nếu dùng Bash)
nano ~/.bashrc
# 2. Thêm lệnh export ở cuối nội dung file --> xong thì lưu và đóng tệp
export KUBECONFIG=/path/to/myconfig
# 3. Áp dụng thay đổi ngay lập tức
source ~/.bashrc
```

- Mặc định `kubectl` sẽ tìm file kubeconfig chứa context ở vị trí:

```shell
mkdir -p $HOME/.kube      # Tạo nếu chưa có thư mục này
nano $HOME/.kube/config   # Nội dung file kubeconfig sẽ nằm ở đây
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---
## Configuration

### Config Maps

**Các cách tạo ConfigMap**

**🔹 Cách 1: Tạo bằng YAML (phổ biến nhất)**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  APP_DEBUG: "false"
  DB_HOST: "mysql-service"
```

```shell
# Apply:
kubectl apply -f configmap.yaml
```

**🔹 Cách 2: Tạo từ file cấu hình**

Ví dụ file `app.conf`:

```shell
port=8080
mode=production
```

```shell
kubectl create configmap app-config --from-file=app.conf
```

**🔹 Cách 3: Tạo từ biến môi trường**

```shell
kubectl create configmap app-config \
  --from-literal=APP_ENV=dev \
  --from-literal=APP_PORT=3000
```

**Cách sử dụng ConfigMap trong Pod**

**🔸 Cách 1: Dùng làm biến môi trường (env)**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: nginx
    env:
    - name: APP_ENV
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_ENV
```

👉 Trong container:

```shell
echo $APP_ENV
```

**🔸 Cách 2: Import toàn bộ ConfigMap làm env**

```yaml
# 👉 Mỗi key trở thành một biến môi trường
envFrom:
- configMapRef:
    name: app-config
```

**🔸 Cách 3: Mount ConfigMap như một file (rất hay dùng)**

```yaml
volumeMounts:
- name: config-volume
  mountPath: /etc/config

volumes:
- name: config-volume
  configMap:
    name: app-config
```

```shell
📂 Kết quả trong container:
/etc/config/APP_ENV
/etc/config/APP_DEBUG
/etc/config/DB_HOST
👉 Nội dung file chính là value của key
```

---
### Secrets

**Cách tạo Secret**

**🔹 Cách 1: Tạo bằng YAML (manual)**

```bash
echo -n "admin" | base64
echo -n "123456" | base64
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_USER: YWRtaW4=
  DB_PASS: MTIzNDU2
```

Apply:

```shell
kubectl apply -f secret.yaml
```

**🔹 Cách 2: Tạo từ dòng lệnh (khuyên dùng)**

```shell
kubectl create secret generic db-secret \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASS=123456
```

👉 Kubernetes tự encode base64

**🔹 Cách 3: Tạo từ file**

```shell
kubectl create secret generic ssh-key \
  --from-file=id_rsa=~/.ssh/id_rsa
```

**🔹 Cách 4: Docker registry secret**

```shell
kubectl create secret docker-registry regcred \
  --docker-username=user \
  --docker-password=pass \
  --docker-email=mail@example.com
```

**Cách sử dụng Secret trong Pod**

**🔸 Cách 1: Dùng làm biến môi trường**

```yaml
env:
- name: DB_USER
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: DB_USER
```

📌 Trong container:

```shell
echo $DB_USER
```

⚠️ Nhược điểm:
- env dễ bị leak (log, debug)
- Không tự cập nhật khi secret đổi

**🔸 Cách 2: Import toàn bộ secret thành env**

```yaml
envFrom:
- secretRef:
    name: db-secret
```

**🔸 Cách 3: Mount Secret thành file (khuyến nghị)**

```yaml
volumeMounts:
- name: secret-vol
  mountPath: /etc/secret

volumes:
- name: secret-vol
  secret:
    secretName: db-secret
```

📂 Trong container:

```shell
/etc/secret/DB_USER
/etc/secret/DB_PASS
```

---
## Security


---
## Stateless Application


---
## Stateful Application


---
## Cluster Management

---
## Services


---
# HPA

HPA (Horizontal Pod Autoscaler): là tính năng **có sẵn trong Kubernetes**, tự động tăng/giảm số lượng replica của Deployment/StatefulSet dựa trên các metric như **CPU** hoặc **Memory** usage (và có thể mở rộng sang custom metrics).

```
Pod đang dùng CPU cao
      │
      ▼
HPA Controller kiểm tra định kỳ (mặc định 15s)
      │
      ▼
So sánh với target đã đặt (vd: CPU 70%)
      │
      ▼
Tăng/giảm số replica tương ứng
```

Giới hạn của HPA:
- Mặc định chỉ hỗ trợ CPU/Memory (resource metrics)
- Muốn scale theo metric khác (số message trong queue, số request/s...) cần cài thêm **Metrics Adapter** riêng (phức tạp)
- **Không scale về 0** — luôn giữ tối thiểu 1 pod chạy, kể cả không có traffic

---
# KEDA

KEDA (Kubernetes Event-Driven Autoscaling): là một **project mở rộng** (không có sẵn, cần cài thêm), cho phép scale Pod dựa trên **rất nhiều loại metric/sự kiện** bên ngoài CPU/Memory — và quan trọng nhất là có thể **scale về 0**.

Điểm mạnh so với HPA thuần

| Tính năng                                                        | HPA thuần             | KEDA                         |
| ---------------------------------------------------------------- | --------------------- | ---------------------------- |
| Scale theo CPU/Memory                                            | ✅                     | ✅                            |
| Scale theo queue length (Kafka, RabbitMQ, SQS...)                | ❌ (cần adapter riêng) | ✅ có sẵn hàng chục "scaler"  |
| Scale theo số lượng message, cron schedule, Prometheus metric... | ❌                     | ✅                            |
| **Scale về 0** khi không có traffic                              | ❌                     | ✅                            |
| Cài đặt                                                          | Có sẵn trong K8s      | Cần cài thêm (Helm/Operator) |
**Cách hoạt động**: KEDA thực chất **hoạt động cùng với HPA** chứ không thay thế — KEDA tạo ra một **ScaledObject**, bên trong nó tự động tạo và quản lý một HPA, nhưng nguồn metric lấy từ các "scaler" bên ngoài (Kafka, RabbitMQ, Azure Queue, Prometheus, cron...).

```
Event source (vd: Kafka có 1000 message chờ xử lý)
      │
      ▼
KEDA Scaler đọc metric từ Kafka
      │
      ▼
KEDA tạo/update HPA tương ứng
      │
      ▼
HPA scale Deployment theo số replica cần thiết
```

**Khi nào dùng cái nào?**

|Trường hợp|Nên dùng|
|---|---|
|Web app, API scale theo CPU/Memory đơn giản|**HPA** thuần, không cần thêm gì|
|Worker xử lý message từ Kafka/RabbitMQ/SQS|**KEDA**|
|Cần scale về 0 khi idle để tiết kiệm chi phí|**KEDA**|
|Scale theo lịch (cron) — ví dụ tăng pod giờ cao điểm|**KEDA** (có cron scaler)|
|Scale theo custom metric phức tạp (Prometheus query)|**KEDA** (dễ hơn nhiều so với tự viết Metrics Adapter cho HPA)|

**Tóm lại:** KEDA không thay thế HPA mà **mở rộng** khả năng của HPA — bạn vẫn dùng HPA ở tầng dưới, nhưng KEDA cho phép nguồn dữ liệu scale đa dạng hơn rất nhiều, đặc biệt mạnh cho kiến trúc event-driven (xử lý queue, message).

---
# Tìm hiểu thêm

PodDisruptionBudget

CustomResourceDefinition

ValidatingWebhookConfiguration, MutatingWebhookConfiguration, ValidatingAdmissionPolicy

**Biết thêm:** Lease (mới nhắc gián tiếp qua `kube-node-lease`), RuntimeClass, CertificateSigningRequest, CSIDriver/CSINode, APIService, ResourceClaim/DeviceClass (cấp phát GPU).

2. Chủ đề còn thiếu

**Ưu tiên cao**

- **Probes**: liveness, readiness, startup. Phần Self-Healing cũng chưa nhắc tới.
- **Requests/limits và QoS class**: file có LimitRange và ResourceQuota nhưng chưa giải thích khái niệm gốc, gồm cả OOMKilled và CPU throttling.
- **Init container, sidecar, `restartPolicy`, graceful shutdown** (`preStop`, `terminationGracePeriodSeconds`).
- **Bảo mật Pod**: `securityContext`, Pod Security Standards/Admission.
- **DNS và Headless Service**: dạng `svc.namespace.svc.cluster.local`. StatefulSet cần Headless Service để có DNS ổn định cho từng Pod.
- **Troubleshooting**: CrashLoopBackOff, ImagePullBackOff, Pending, `kubectl logs --previous`, `kubectl debug`, `kubectl top`.
- **Vận hành cluster**: cordon/drain, backup/restore etcd, `kubeadm upgrade`, control plane HA.

3. Mục đã có nhưng trống hoặc sơ sài

- **Chỉ có tiêu đề** (dòng 2576 đến 2591): Security, Stateless Application, Stateful Application, Cluster Management, Services.
- **Thiếu YAML mẫu**: StatefulSet, DaemonSet, Job, CronJob, Service, Ingress, NetworkPolicy, PV/PVC/StorageClass, RBAC, LimitRange, ResourceQuota, affinity, HPA, KEDA.
- **CronJob**: thiếu cú pháp `schedule`, `concurrencyPolicy`, `startingDeadlineSeconds`.
- **RBAC**: thiếu `apiGroups`, `resources`, `verbs` và lệnh `kubectl auth can-i`.
- **NetworkPolicy**: thiếu lưu ý là CNI phải hỗ trợ thì mới có tác dụng (Flannel thuần thì không).
- **Finalizers**: chỉ có một câu, nên thêm lỗi object kẹt ở `Terminating`.
- **Tutorial kubeadm**: thiếu bước cài `kubeadm`, `kubelet`, `kubectl`.