# Tech Docs of MLOps Platform

**Document:** MLOps Platform — Root of Trust
**Version:** 1.0
**Status:** Foundation
**Last updated:** 2026-12-20
**Scope:** Toàn bộ hạ tầng, workflow, pipeline và các quy ước cấu hình và vận hành của dự án MLOps 

---

## Mục lục



---

## Overview


---

## Infras architecture

### 2.1. Danh sách node

Hệ thống gồm **8 instance**.

| ##  | Vai trò            | Ghi chú                                                               |
| --- | ------------------ | --------------------------------------------------------------------- |
| 1   | **Bastion**        | Giữ Elastic IP. Cổng vào duy nhất từ Internet đi vào các EC2.         |
| 2   | **Data Platform**  | Thu thập + xử lý data, lưu dataset lên S3                             |
| 3   | **Model Training** | Training, Optuna, MLflow tracking + registry                          |
| 4   | **GitLab Runner**  | Chạy CI job, build image                                              |
| 5   | **k3s master**     | Control plane duy nhất                                                |
| 6   | **worker-1**       | AI/model serving                                                      |
| 7   | **worker-2**       | AI/model serving                                                      |
| 8   | **worker-3**       | Platform: Harbor, ArgoCD, Vault, Prometheus, Grafana, Loki, Backstage |

### 2.2. Quy ước đặt tên

Tên theo mẫu: `<project>-<env>-<role>[-<index>]`, ví dụ:

```
mlops-prod-edge
mlops-prod-dataplatform
mlops-prod-training
mlops-prod-runner
mlops-prod-k3s-master
mlops-prod-k3s-worker-1
mlops-prod-k3s-worker-2
mlops-prod-k3s-worker-3
```

### 2.4. Sơ đồ tổng thể

```
                        Internet
                            │
                     Route53 (example.com)
                            │
                   *.example.com → A → EIP
                            │
              ┌─────────────▼─────────────┐
              │   Edge / Bastion (EIP)    │   ← cổng vào DUY NHẤT
              │   • SSH jump host         │
              │   • L4 passthrough :443   │
              │   • NAT cho private subnet│
              └─────────────┬─────────────┘
                            │ (private network)
        ┌───────────────────┼────────────────────┐
        │                   │                    │
   ┌────▼─────┐      ┌──────▼──────┐      ┌──────▼──────────────────┐
   │  Data    │      │  VM2        │      │     k3s cluster         │
   │ Platform │      │  Training   │      │  master                 │
   └────┬─────┘      └──────┬──────┘      │  worker-1,2 (serving)   │
        │                   │             │  worker-3   (platform)  │
        │                   │             └──────┬──────────────────┘
        │                   │                    │
        └───────────────────┴────────────────────┘
                            │
                      ┌─────▼──────┐          ┌──────────────┐
                      │     S3     │          │ GitLab.com   │
                      │ (Gateway   │          │   (SaaS)     │
                      │  Endpoint) │          └──────────────┘
                      └────────────┘                 ▲
                                              ┌──────┴───────┐
                                              │ GitLab Runner│
                                              └──────────────┘
```

### 2.5. Quy ước lưu trữ trên S3

S3 là lớp lưu trữ chia sẻ giữa các thành phần nằm ngoài cluster. Sử dụng **hai bucket tách biệt** vì vòng đời và pattern truy cập khác nhau hoàn toàn.

#### Bucket 1 — Datasets

```
s3://kltn-mlops-datasets/
```

#### Bucket 2 — Model Artifacts

```
s3://kltn-mlops-mlflow-artifacts/
```

#### Bucket 3 — Harbor image storage

```
s3://kltn-mlops-harbor-registry/
```

**Quyết định: Harbor MUST dùng S3 làm nơi lưu image (registry storage backend). Mọi loại lưu trữ khác của Harbor dùng mặc định của chart (PVC).**

Phạm vi chính xác:

| Thành phần Harbor                                  | Nơi lưu                               |
| -------------------------------------------------- | ------------------------------------- |
| **Image blob + manifest**                          | **S3** (`kltn-mlops-harbor-registry`) |
| PostgreSQL (metadata, project, user, kết quả scan) | PVC — storage class mặc định          |
| Redis                                              | PVC — storage class mặc định          |
| Jobservice log                                     | PVC — storage class mặc định          |
| Trivy cache (DB lỗ hổng)                           | PVC — storage class mặc định          |

### 2.6. Quyền truy cập S3

Cấp qua IAM role gắn vào instance (instance profile), khoobg dùng access key tĩnh đặt trong file cấu hình của EC2.

| Thành phần             | Quyền tối thiểu                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Data Platform          | read/write trên `datasets/*`                                                                                            |
| Model Training         | read/write trên `datasets/*`, `mlflow/*`, `models/*`                                                                    |
| GitLab Runner          | **chỉ `s3:GetObject`** trên `models/*`                                                                                  |
| worker-3 (Harbor)      | read/write trên bucket `mlops-prod-harbor-registry`                                                                     |
| worker-3 (Vault)       | `kms:Encrypt`, `kms:Decrypt`, `kms:DescribeKey` trên khóa auto-unseal (xem [§8.3](#83-hashicorp-vault--quản-lý-secret)) |
| Model serving          | `s3:PutObject` trên `prediction-logs/*`                                                                                 |
| Mọi node có backup job | `s3:PutObject` trên `backups/<component>/*`                                                                             |

---

## CI/CD workflow

### 4.1. Phân tách CI và CD

Hệ thống áp dụng mô hình **GitOps pull-based**. CI và CD là hai pha tách biệt, không được trộn lẫn.

| | CI (GitLab) | CD (ArgoCD) |
|---|---|---|
| Nhiệm vụ | Build, test, scan, push image, bump tag | Đồng bộ trạng thái cluster với Git |
| Cơ chế | Push-based, chạy theo trigger | Pull-based, liên tục đối chiếu |
| Quyền với cluster | **Không có** | Toàn quyền trong phạm vi được cấp |

**Quy tắc tuyệt đối:** GitLab CI **MUST NOT** có credential của Kubernetes cluster và **MUST NOT** chạy `kubectl apply`. Đầu ra cuối cùng của CI chỉ là: (1) một image trên Harbor, và (2) một commit vào repo GitOps.

### 4.2. Hợp đồng bàn giao giữa VM2 và CI/CD

Đây là interface quan trọng nhất của toàn hệ thống. Theo quyết định đã chốt, phía deployment **chỉ quan tâm artifact nằm ở đâu trên S3**; MLflow registry và việc trigger pipeline thuộc trách nhiệm VM2.

#### Trách nhiệm của VM2 (phía cung cấp)

VM2 **MUST** hoàn thành đủ các bước sau trước khi kích hoạt pipeline:

1. Huấn luyện và tracking qua MLflow (nội bộ VM2)
2. Đánh giá model mới so với model đang chạy production (champion vs challenger) và chỉ tiếp tục nếu vượt ngưỡng đã định
3. Đăng ký model version vào MLflow Model Registry và promote sang stage phù hợp
4. **Xuất bộ artifact hoàn chỉnh** lên `s3://mlops-prod-data/models/<model_name>/<model_version>/`
5. Kích hoạt GitLab pipeline qua trigger API, truyền vào các biến định danh model

VM2 **MUST NOT** kích hoạt pipeline cho mọi lần training. Chỉ việc **promote stage trong MLflow Registry** mới là sự kiện hợp lệ để deploy — nếu không, mọi run thử nghiệm đều đi thẳng ra production.

#### Cấu trúc artifact bắt buộc

Thư mục `models/<model_name>/<model_version>/` **MUST** chứa:

| File | Bắt buộc | Nội dung |
|---|---|---|
| `model.<ext>` | ✅ | Model đã huấn luyện, định dạng native của framework (`.cbm`, `.txt`, `.ubj`, `.pkl`) |
| `preprocessor.pkl` | ✅* | Pipeline tiền xử lý. *Không bắt buộc nếu đã gộp trong `model.pkl` dạng sklearn Pipeline |
| `feature_schema.json` | ✅ | Tên cột, thứ tự, kiểu dữ liệu, giá trị hợp lệ của input |
| `requirements.txt` | ✅ | Dependency đã pin version chính xác |
| `metadata.json` | ✅ | Metadata bàn giao (xem dưới) |

**Quy tắc then chốt về preprocessing:** pipeline tiền xử lý **MUST** được bàn giao cùng model. Nếu thiếu, service inference sẽ transform khác lúc training và cho kết quả sai một cách âm thầm — đây là loại lỗi nguy hiểm nhất trong ML production vì nó không gây crash.

#### `metadata.json` — các trường bắt buộc

```
model_name              Tên model, khớp với MLflow Registry
model_version           Phiên bản trong MLflow Registry
mlflow_run_id           Truy vết ngược về run đã tạo ra model
framework               xgboost | lightgbm | catboost | sklearn
framework_version       Version chính xác của framework
python_version          Version Python lúc training
artifact_sha256         Checksum của model file
dataset_version         Dataset đã dùng để train
training_git_sha        Commit của code training
metrics                 Metric đánh giá trên holdout set
trained_at              Timestamp ISO 8601
```

Các trường này tồn tại để thỏa nguyên tắc **P6 (reproducibility)**. CI **MUST** validate sự hiện diện và tính hợp lệ của `metadata.json` ở stage đầu tiên và fail ngay nếu thiếu trường bắt buộc.

**Về version của framework:** định dạng binary của XGBoost/LightGBM/CatBoost không phải lúc nào cũng tương thích ngược giữa các version. Image serving **MUST** cài đúng version ghi trong `requirements.txt`, không được dùng version mới nhất.

#### Nội dung trigger

VM2 kích hoạt pipeline qua GitLab trigger API, **MUST** truyền tối thiểu:

```
MODEL_NAME       Tên model
MODEL_VERSION    Phiên bản cần deploy
S3_ARTIFACT_URI  Đường dẫn đầy đủ tới thư mục artifact
```

CI **MUST** build đúng version được truyền vào. CI **MUST NOT** tự suy diễn "lấy bản mới nhất" — hành vi đó phá vỡ tính xác định và khiến rollback không đoán trước được.

### 4.3. Cấu trúc repository

Sử dụng **2 repository** trên GitLab.com:

#### Repo A — `mlops-platform` (source)

Chứa code, cấu hình nguồn và pipeline definition.

```
mlops-platform/
├── .gitlab-ci.yml
├── serving/                  ## FastAPI app + Dockerfile
├── charts/                   ## Helm chart tự viết
├── infra/                    ## Terraform, Ansible
├── platform/                 ## Helm values cho component bên thứ ba
├── inventory/                ## Danh sách node + private IP (§3.4 R3)
├── ssh/                      ## ssh config mẫu (§3.9)
└── docs/                     ## Tài liệu, gồm cả file này
```

#### Repo B — `mlops-gitops` (desired state)

Repo duy nhất mà **ArgoCD watch**. Chỉ chứa manifest/Kustomize mô tả trạng thái mong muốn.

```
mlops-gitops/
├── apps/                     ## App-of-Apps: ArgoCD Application definitions
├── serving/
│   ├── base/
│   └── overlays/
│       ├── staging/
│       └── production/       ## ← CI bump image tag tại đây
└── platform/                 ## Harbor, Vault, monitoring, backstage...
```

#### Quy tắc ghi vào repo B

- CI **MUST** ghi vào repo B bằng một **project access token riêng**, phạm vi chỉ repo B, chỉ quyền `write_repository`
- Thay đổi của CI **MUST** giới hạn ở việc cập nhật image tag. CI **MUST NOT** sửa cấu trúc manifest, resource limit hay bất kỳ nội dung nào khác
- Thay đổi cấu trúc trong repo B **MUST** do con người thực hiện qua Merge Request

### 4.4. Các stage của pipeline

```
VM2: train → validate → register MLflow → export S3 → trigger API
                                                           │
┌──────────────────────────────────────────────────────────▼──┐
│ GitLab CI (chạy trên GitLab Runner)                         │
│                                                             │
│  1. fetch       Tải artifact theo MODEL_VERSION từ S3       │
│                 Validate metadata.json + checksum           │
│  2. test        Unit test + contract test trên fixture      │
│  3. build       Docker build: FastAPI + model baked-in      │
│  4. scan        Trivy scan image                            │
│  5. smoke       docker run + gọi thử /predict               │
│  6. push        Push image lên Harbor (tag bất biến)        │
│  7. bump        Commit image tag mới vào repo B             │
└──────────────────────────────────┬──────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────┐
│ ArgoCD                                                      │
│  detect change → sync → Argo Rollouts (canary) → healthy    │
└─────────────────────────────────────────────────────────────┘
```

#### Yêu cầu bắt buộc theo từng stage

| Stage | Điều kiện bắt buộc |
|---|---|
| `fetch` | **MUST** fail nếu `metadata.json` thiếu trường bắt buộc hoặc `artifact_sha256` không khớp |
| `test` | **MUST** có contract test: load model, predict trên fixture cố định, assert đúng schema đầu ra và giá trị nằm trong khoảng hợp lệ |
| `build` | **MUST** bake model vào image ([§4.5](#45-chiến-lược-đóng-gói-model)). **MUST** pin version theo `requirements.txt` |
| `scan` | Trivy **MUST** fail pipeline khi có lỗ hổng `HIGH` hoặc `CRITICAL` có bản vá |
| `smoke` | **MUST** chạy container thật và gọi `/predict` + `/health` trước khi push. Đây là chốt chặn rẻ nhất chặn được nhiều lỗi nhất |
| `push` | **MUST** dùng tag bất biến ([§4.6](#46-quy-ước-tag-image)). **MUST** push qua private IP của Harbor ([§3.1](#31-nguyên-tắc-chung) N2) |
| `bump` | **MUST** là commit tối thiểu, chỉ đổi tag |

### 4.5. Chiến lược đóng gói model

**Quyết định: model MUST được bake vào container image.**

| Tiêu chí | Bake vào image (chọn) | Tải runtime từ S3 |
|---|---|---|
| Tính bất biến | Image tag ⇔ model version, 1-1 | Cùng image, hành vi khác nhau |
| Rollback | Đổi tag là xong | Phải quản lý riêng |
| Khởi động pod | Không phụ thuộc S3 | Fail nếu S3 lỗi |
| Kích thước image | Lớn hơn | Nhỏ hơn |

Model dạng tree-based (XGBoost, LightGBM, CatBoost, sklearn) thường chỉ vài MB đến vài chục MB, nên chi phí kích thước là không đáng kể so với lợi ích về tính bất biến và khả năng rollback.

Ngoại lệ: nếu sau này có model deep learning kích thước hàng GB, **MAY** chuyển sang pattern init container tải từ S3, nhưng **MUST** cập nhật tài liệu này trước.

### 4.6. Quy ước tag image

Mẫu bắt buộc:

```
harbor.example.com/<project>/<service>:<model_version>-<git_sha7>
```

Ví dụ: `harbor.example.com/ml-serving/churn-xgb:v7-a1b2c3d`

Quy tắc:

- **MUST NOT** dùng tag `latest` dưới mọi hình thức. ArgoCD phát hiện thay đổi bằng cách so sánh manifest; nếu tag không đổi thì không có gì để sync và việc deploy sẽ im lặng không xảy ra
- **MUST NOT** ghi đè tag đã tồn tại. Harbor project **MUST** bật immutable tag rule để cưỡng chế điều này ở phía server
- Tag **MUST** chứa cả model version lẫn git sha, để từ một pod đang chạy truy ngược được cả model lẫn code sinh ra nó

### 4.7. Quy trình phát hành và rollback

#### Promotion

```
staging overlay → kiểm tra → production overlay
```

Deploy lên `staging` **SHOULD** tự động. Deploy lên `production` **MUST** qua Merge Request có người duyệt (ở Phase 1), và **MAY** chuyển sang tự động với canary gate ở Phase 3.

#### Rollback

**Rollback MUST thực hiện bằng cách revert commit trong repo B.**

**MUST NOT** rollback bằng `kubectl rollout undo` hay `argocd app rollback` thủ công. Lý do: ArgoCD liên tục đối chiếu trạng thái thực tế với Git; mọi thay đổi thủ công sẽ bị ghi đè ngược lại ở lần sync kế tiếp, tạo ra tình trạng "rollback xong lại tự quay về bản lỗi" rất khó chẩn đoán.

Vì image là bất biến và tag chứa đủ định danh, revert commit là thao tác xác định và an toàn.

### 4.8. Các hành vi bị cấm

| Hành vi | Lý do cấm |
|---|---|
| `kubectl apply` thủ công lên cluster | Phá vỡ P1 và P4; sẽ bị ArgoCD ghi đè |
| Build/push image từ máy cá nhân | Không có nguồn gốc, không qua scan, không tái lập được |
| Sửa image tag trực tiếp trên ArgoCD UI | Trạng thái không nằm trong Git |
| Dùng tag `latest` hoặc tag có thể đổi | Phá vỡ P2, làm ArgoCD không phát hiện thay đổi |
| Cấp kubeconfig cho GitLab CI | Xóa nhòa ranh giới CI/CD, mở rộng blast radius |
| Commit secret vào bất kỳ repo nào | Xem [§6.5](#65-quy-tắc-về-secret) |

---

## k3s configuration overview

### 5.1. Topology

| Thành phần | Số lượng | Ghi chú |
|---|---|---|
| Control plane (master) | 1 | **Điểm lỗi đơn** — xem [§5.7](#57-rủi-ro-đã-biết-của-control-plane) |
| Worker — serving pool | 2 | worker-1, worker-2 |
| Worker — platform pool | 1 | worker-3 |

### 5.2. Phân tách node pool

Đây là cơ chế thực thi nguyên tắc **P3**, và là cấu hình bắt buộc đầu tiên sau khi dựng cluster.

| Node | Label | Taint |
|---|---|---|
| worker-1, worker-2 | `role=serving` | không |
| worker-3 | `role=platform` | `dedicated=platform:NoSchedule` |

Quy tắc:

- Pod model serving **MUST** khai báo `nodeSelector: role=serving`
- Pod platform (Harbor, ArgoCD, Vault, Prometheus, Grafana, Loki, Backstage) **MUST** khai báo `nodeSelector: role=platform` **và** toleration tương ứng với taint
- Taint trên worker-3 đảm bảo workload không khai báo gì sẽ **không** vô tình rơi vào node platform
- DaemonSet hệ thống (node-exporter, promtail, CNI) **MAY** chạy trên mọi node và **MUST** có toleration phù hợp

### 5.3. Quy ước namespace

Namespace phân tách theo chức năng, không theo team.

| Namespace | Nội dung | Node pool |
|---|---|---|
| `ml-serving-prod` | Model serving — production | serving |
| `ml-serving-staging` | Model serving — staging | serving |
| `platform-ingress` | Traefik | platform |
| `platform-registry` | Harbor | platform |
| `platform-gitops` | ArgoCD, Argo Rollouts | platform |
| `platform-vault` | **HashiCorp Vault** | platform |
| `platform-security` | cert-manager, External Secrets Operator | platform |
| `platform-monitoring` | Prometheus, Grafana, Alertmanager, Loki | platform |
| `platform-portal` | Backstage | platform |
| `ml-observability` | Evidently (job phân tích drift) | platform |

Quy tắc:

- **MUST NOT** deploy workload vào `default`
- **Vault MUST có namespace riêng** (`platform-vault`), tách khỏi `platform-security`. Lý do: Vault có vòng đời, yêu cầu RBAC và quy trình khôi phục khác hẳn các controller thông thường; gộp chung sẽ khiến việc giới hạn quyền truy cập vào Vault trở nên khó kiểm soát
- Mỗi namespace **SHOULD** có `ResourceQuota` để một namespace không thể làm cạn tài nguyên node
- Namespace **MUST** được tạo khai báo qua repo B, không tạo thủ công

### 5.4. Quản trị tài nguyên

- Mọi container **MUST** khai báo `resources.requests` cho cả `cpu` và `memory`. Không có requests thì scheduler không thể bảo vệ workload và QoS class rơi xuống `BestEffort` — pod sẽ bị evict đầu tiên khi node thiếu tài nguyên
- Mọi container **MUST** khai báo `resources.limits.memory`
- `limits.cpu` cho pod serving **SHOULD** được cân nhắc kỹ: CPU throttling có thể làm tăng p99 latency đáng kể
- Pod serving production **MUST** dùng `PriorityClass` cao hơn pod platform, để thắng khi cluster tranh chấp tài nguyên
- **Vault MUST có PriorityClass cao trong nhóm platform.** Vault sập kéo theo ESO không đồng bộ được secret, ảnh hưởng dây chuyền sang cert-manager và mọi deploy mới
- Pod serving **MUST** có `readinessProbe` và `livenessProbe`. Readiness **MUST** chỉ báo sẵn sàng sau khi model đã load xong vào bộ nhớ, nếu không traffic sẽ được route tới pod chưa phục vụ được

### 5.5. Storage class

- k3s mặc định có `local-path` provisioner. PVC dùng `local-path` **bị ràng buộc vào node cụ thể** — pod không thể schedule sang node khác khi node đó hỏng
- Phase 1 dùng **storage class mặc định cho toàn bộ PVC**, nhất quán với quyết định tại [§2.5](#25-quy-ước-lưu-trữ-trên-s3) (Harbor chỉ đưa image ra S3, phần còn lại dùng mặc định)
- Vì mọi workload có state đều nằm trên worker-3, **worker-3 là node mang state quan trọng nhất của hệ thống**: Harbor DB, Vault Raft, Prometheus TSDB, Grafana, Loki
- Hệ quả bắt buộc: **mọi dữ liệu có state MUST có backup định kỳ ra `s3://mlops-prod-data/backups/`**. Đây không phải khuyến nghị — với `local-path`, backup là cơ chế phục hồi duy nhất khi worker-3 mất

| Dữ liệu | Cơ chế backup |
|---|---|
| Vault | Raft snapshot định kỳ → S3 |
| Harbor PostgreSQL | pg_dump định kỳ → S3 |
| k3s datastore | Snapshot định kỳ → S3 |
| Prometheus TSDB | **MAY** bỏ qua (metric lịch sử không quan trọng bằng) |
| Grafana dashboard | **MUST** quản lý dạng code trong repo B, không dựa vào backup |

### 5.6. Cấu hình registry

Các node k3s cần kéo image từ Harbor. Cấu hình `registries.yaml` trên từng node **MUST**:

- Trỏ tới Harbor qua **private IP hoặc DNS nội bộ** ([§3.1](#31-nguyên-tắc-chung) N2), không qua public endpoint
- Khai báo credential đọc registry (robot account của Harbor, chỉ quyền pull)

**Phụ thuộc vòng tròn đã biết:** Harbor chạy bên trong chính cluster mà nó phục vụ image. Nếu cluster sập hoàn toàn, pod đã có image cache trên node vẫn chạy được, nhưng mọi lần pull mới sẽ thất bại cho tới khi Harbor khôi phục.

Giảm thiểu:
- Image blob nằm trên S3 nên dữ liệu không mất cùng node ([§2.5](#25-quy-ước-lưu-trữ-trên-s3))
- Image hạ tầng tối thiểu để bootstrap **SHOULD** kéo được từ registry công khai, không phụ thuộc Harbor
- Rủi ro này được **chấp nhận** ở Phase 1

### 5.7. Rủi ro đã biết của control plane

Cluster chỉ có **1 master node**. Khi master chết:

- Pod đang chạy **vẫn tiếp tục phục vụ** (kubelet hoạt động độc lập)
- **Mất khả năng**: deploy mới, scale, self-heal, reschedule pod, mọi thao tác `kubectl`
- ArgoCD không sync được

Bắt buộc:
- Datastore của k3s **MUST** được backup định kỳ ra S3 ([§5.5](#55-storage-class))
- Quy trình khôi phục **MUST** được kiểm thử ít nhất một lần trước khi tuyên bố Phase 1 hoàn tất

Nâng lên HA (3 master, embedded etcd) là hạng mục Phase 3.

### 5.8. Quy ước đặt tên đối tượng Kubernetes

- Tên resource: chữ thường, phân cách bằng gạch ngang
- Service serving: `<model_name>-svc`
- Deployment/Rollout: `<model_name>`
- Mọi resource **MUST** có label chuẩn:

```
app.kubernetes.io/name
app.kubernetes.io/instance
app.kubernetes.io/component      serving | platform
app.kubernetes.io/managed-by     argocd | helm
mlops.model/version              model version đang phục vụ
```

Label `mlops.model/version` phục vụ truy vấn nhanh "pod nào đang chạy model version nào" khi điều tra sự cố và khi tương quan metric.

---

## gitlab server/web

### 6.1. Quyết định: dùng GitLab.com (SaaS)

Dự án **sử dụng GitLab.com dạng SaaS**, không tự host GitLab server.

Lý do:
- Loại bỏ hoàn toàn một instance cần vận hành (GitLab Omnibus cần PostgreSQL, Redis, Gitaly, object storage — chi phí vận hành cao, không mang lại giá trị tương xứng cho mục tiêu dự án)
- Không phải chịu trách nhiệm backup, upgrade, bảo mật cho Git server
- CI minutes trên **self-hosted runner không bị tính** vào hạn mức, nên không phát sinh giới hạn thực tế

Hệ quả kiến trúc **MUST** ghi nhận:
- Không cần subdomain `gitlab.example.com`
- **GitLab.com không thể khởi tạo kết nối vào VPC** ([§3.12](#312-ranh-giới-tin-cậy)). Mọi luồng giao tiếp **MUST** do phía nội bộ chủ động: runner long-poll ra GitLab.com, ArgoCD pull từ GitLab.com, VM2 gọi trigger API ra GitLab.com
- Mã nguồn nằm trên hạ tầng bên thứ ba → ràng buộc về secret ở [§6.5](#65-quy-tắc-về-secret) càng nghiêm ngặt

### 6.2. Tổ chức project

| Project | Vai trò | Visibility |
|---|---|---|
| `mlops-platform` | Repo A — source, CI definition | Private |
| `mlops-gitops` | Repo B — desired state, ArgoCD watch | Private |

Cả hai **MUST** nằm chung một group để dùng chung group-level CI variable và access token.

### 6.3. Chiến lược nhánh

- `main` là nhánh duy nhất phản ánh trạng thái đã được duyệt
- `main` **MUST** được đặt là protected branch ở cả hai repo
- Push trực tiếp vào `main` **MUST** bị chặn với người dùng thường; thay đổi đi qua Merge Request
- Repo B: tài khoản automation của CI **MUST** được phép push vào nhánh production path, nhưng chỉ cho thao tác bump tag

### 6.4. Quản lý token

| Token | Phạm vi | Nơi lưu | Dùng cho |
|---|---|---|---|
| Runner registration token | Group `mlops` | Chỉ dùng lúc đăng ký, không lưu | Đăng ký runner |
| Pipeline trigger token | Repo A | **Vault** | VM2 kích hoạt pipeline |
| Project access token (repo B) | Repo B, `write_repository` | CI variable (masked) | CI bump image tag |
| Deploy token (read) | Repo B, `read_repository` | **Vault → ESO** | ArgoCD pull manifest |

Quy tắc:
- Mỗi token **MUST** có phạm vi hẹp nhất có thể và **MUST** có ngày hết hạn
- **MUST NOT** dùng personal access token cá nhân cho automation
- Token **MUST** được xoay vòng theo lịch; quy trình xoay vòng là hạng mục Phase 2

### 6.5. Quy tắc về secret

**MUST NOT** commit vào bất kỳ repo nào, kể cả repo private:

- Access key, secret key của AWS
- Mật khẩu database, mật khẩu Harbor
- Token của GitLab, ArgoCD
- Vault root token, unseal/recovery key
- Private key, certificate
- File `kubeconfig`
- Nội dung `.env` của môi trường thật

Secret **MUST** nằm ở một trong hai nơi:
1. **HashiCorp Vault** — nguồn sự thật cho secret, đồng bộ vào cluster qua External Secrets Operator ([§8.3](#83-hashicorp-vault--quản-lý-secret), [§8.4](#84-external-secrets-operator))
2. **GitLab CI variable** — chỉ cho secret mà pipeline cần trực tiếp; **MUST** bật `masked` và `protected`

**MUST** bật Secret Detection của GitLab trên cả hai repo như một lớp phòng vệ bổ sung, không thay thế kỷ luật ở trên.

### 6.6. Cấu hình bảo vệ

| Hạng mục | Yêu cầu |
|---|---|
| Protected branch `main` | **MUST** bật, cả 2 repo |
| Require MR approval | **MUST** với repo B (tác động production) |
| Secret Detection | **MUST** bật |
| 2FA cho thành viên | **MUST** bật |
| Fork từ repo private | **SHOULD** tắt |

---

## gitlab runner

### 7.1. Vị trí và lý do

Runner chạy trên **instance EC2 riêng (`mlops-prod-runner`)** trong `subnet-app`, **nằm ngoài k8s cluster**.

Lý do:
- Build container image bên trong cluster đòi hỏi Kaniko/BuildKit, vì **MUST NOT** mount Docker socket hay chạy privileged pod trong cluster production. Runner độc lập với Docker executor đơn giản và an toàn hơn ở Phase 1
- Tách hoàn toàn khối lượng công việc build (burst CPU, I/O nặng, pull/push image lớn) khỏi cluster, nhất quán với nguyên tắc **P3**
- Giữ cho CI không có bất kỳ đường truy cập nào vào cluster, nhất quán với [§4.1](#41-phân-tách-ci-và-cd)

### 7.2. Executor

| Hạng mục | Quyết định |
|---|---|
| Executor | `docker` |
| Privileged mode | **MUST NOT** bật mặc định |
| Docker-in-Docker | **SHOULD NOT** dùng; **SHOULD** dùng BuildKit/buildx |
| Concurrency | **MUST** giới hạn theo tài nguyên instance, tránh job song song làm cạn RAM |

Nếu Phase 2 chuyển runner vào cluster, **MUST** đổi sang Kaniko hoặc BuildKit rootless và **MUST** cập nhật tài liệu này.

### 7.3. Quy ước tag runner

Runner **MUST** được đăng ký với tag rõ ràng để job chọn đúng runner:

```
mlops, docker, build
```

Mọi job trong `.gitlab-ci.yml` **MUST** khai báo `tags` tường minh. **MUST NOT** dựa vào shared runner của GitLab.com cho job build, vì shared runner không có quyền truy cập S3 bucket nội bộ và không reach được Harbor qua private network.

### 7.4. Yêu cầu kết nối mạng

| Hướng | Đích | Đường đi |
|---|---|---|
| Egress | `gitlab.com:443` | Qua Edge (NAT) |
| Egress | S3 | **Qua S3 Gateway Endpoint** ([§3.6](#36-vpc-endpoint)) |
| Egress | Harbor | Private IP, nội bộ VPC |
| Egress | Internet (base image, package) | Qua Edge (NAT) |
| Ingress | **Không có** | Runner là client thuần, **MUST NOT** mở port vào |

Truy cập Harbor **MUST** qua private IP. Đi vòng qua public endpoint khiến traffic ra Internet rồi quay lại, vừa tốn băng thông Edge vừa tăng thời gian build vô ích.

### 7.5. Quyền

- Quyền S3 **MUST** cấp qua IAM instance profile, **MUST NOT** dùng access key tĩnh
- Quyền S3 giới hạn ở **`s3:GetObject` trên prefix `models/*`** — runner không cần và **MUST NOT** có quyền ghi vào vùng artifact
- Credential push Harbor **MUST** dùng robot account riêng của Harbor, chỉ quyền push vào đúng project, không dùng tài khoản admin
- Runner **MUST NOT** có kubeconfig hay bất kỳ credential nào của cluster
- Runner **MUST NOT** có quyền đọc Vault. Secret mà pipeline cần đến từ CI variable, không từ Vault — giữ cho bề mặt truy cập Vault nhỏ nhất

### 7.6. Cache và dọn dẹp

- **SHOULD** cấu hình distributed cache trên S3 để tận dụng lại layer giữa các lần build
- **MUST** có cron dọn image và build cache cũ trên instance runner; nếu không, disk sẽ đầy và job fail với lỗi khó chẩn đoán
- Dung lượng disk của runner **MUST** được giám sát bởi Prometheus (node-exporter) với cảnh báo ở ngưỡng 80%

---

## Other

Phần này tóm tắt các thành phần còn lại ở mức quyết định và quy ước. Chi tiết cấu hình thuộc Phase 2.

### 8.1. Harbor — container registry

- **Vị trí:** worker-3 (platform pool), namespace `platform-registry`
- **Lưu trữ:** image blob trên **S3**; database, Redis, jobservice log, Trivy cache dùng **storage class mặc định**. Phạm vi chính xác tại [§2.5](#25-quy-ước-lưu-trữ-trên-s3)
- **MUST** bật immutable tag rule để cưỡng chế nguyên tắc P2 ở phía server
- **MUST** dùng robot account với quyền hẹp: runner chỉ push, k3s node chỉ pull
- **MUST** được truy cập qua private IP từ bên trong VPC
- PostgreSQL của Harbor **MUST** có backup định kỳ ra S3 ([§5.5](#55-storage-class)) — đây là nơi chứa toàn bộ metadata, phân quyền và kết quả scan; mất nó thì image trên S3 vẫn còn nhưng registry không dùng được
- **SHOULD** bật tích hợp Trivy sẵn có của Harbor để quét định kỳ image đã lưu, bổ sung cho lần quét trong CI
- **SHOULD** cấu hình retention policy xóa image cũ không còn được tham chiếu

### 8.2. ArgoCD — continuous delivery

- **Vị trí:** worker-3, namespace `platform-gitops`
- **Watch duy nhất repo B** (`mlops-gitops`)
- **MUST** dùng **App-of-Apps + ApplicationSet**: một Application gốc quản lý toàn bộ Application con, để việc thêm model service mới chỉ là thêm khai báo vào Git
- **MUST** bật `prune` và `selfHeal` để cưỡng chế P1 — mọi thay đổi thủ công trên cluster sẽ tự động bị hoàn tác
- Vì GitLab.com không reach được vào VPC, ArgoCD mặc định phát hiện thay đổi bằng **polling**. **MAY** cấu hình webhook nếu `argocd.example.com` đã public và được bảo vệ đúng cách
- Truy cập UI **MUST** có cả giới hạn source IP lẫn xác thực mạnh ([§3.10](#310-truy-cập-web-ui))

### 8.3. HashiCorp Vault — quản lý secret

**Quyết định: Vault chạy trong cluster, trên worker-3, namespace `platform-vault`.**

#### Cấu hình bắt buộc

| Hạng mục | Quyết định |
|---|---|
| Vị trí | worker-3, `nodeSelector: role=platform` + toleration |
| Storage backend | **Raft integrated storage**, PVC dùng storage class mặc định |
| Số replica | 1 (Phase 1) |
| **Unseal** | **MUST dùng auto-unseal với AWS KMS** |
| Auth method cho ESO | **MUST** dùng Kubernetes auth method (ServiceAccount token) |
| Expose | **MUST NOT** public ([§3.10](#310-truy-cập-web-ui)) |
| Backup | Raft snapshot định kỳ → `s3://mlops-prod-data/backups/vault/` |

#### Vì sao auto-unseal là bắt buộc, không phải tùy chọn

Vault khởi động ở trạng thái sealed và không phục vụ được cho tới khi được unseal. Với Vault đặt **trong** cluster, nếu unseal là thao tác thủ công thì mỗi lần pod restart — reschedule, cập nhật, node reboot — đều cần con người can thiệp trước khi hệ thống secret hoạt động trở lại. Điều đó phá vỡ khả năng tự phục hồi của cluster và biến Vault thành điểm chặn vận hành.

Auto-unseal với AWS KMS loại bỏ hoàn toàn vấn đề này: Vault tự unseal khi khởi động bằng khóa KMS, không cần người. Đây là điều kiện tiên quyết để quyết định "Vault nằm trong cluster" là an toàn.

Yêu cầu đi kèm:
- Khóa KMS **MUST** là khóa riêng cho mục đích unseal, không dùng chung
- worker-3 **MUST** có IAM permission `kms:Encrypt`, `kms:Decrypt`, `kms:DescribeKey` trên đúng khóa đó ([§2.6](#26-quyền-truy-cập-s3))
- **Recovery key và root token MUST được lưu ngoài cluster** — trong password manager hoặc nơi lưu trữ ngoại tuyến. **MUST NOT** lưu trong cluster, trong Git, hay trên bất kỳ instance nào của hệ thống. Lưu khóa khôi phục bên trong chính hệ thống mà nó dùng để khôi phục là vô nghĩa
- Root token **MUST** được revoke sau khi hoàn tất khởi tạo; vận hành hằng ngày dùng token có phạm vi hẹp

#### Phụ thuộc vòng tròn được chấp nhận

Vault nằm trong cluster mà nó cấp secret cho. Khi Vault không khả dụng:

| Ảnh hưởng | Mức độ |
|---|---|
| Kubernetes Secret đã được ESO materialize | **Vẫn tồn tại** — pod đang chạy không bị ảnh hưởng |
| Đồng bộ secret mới hoặc secret vừa xoay vòng | Thất bại |
| Deploy service mới cần secret chưa có | Thất bại |
| Gia hạn chứng chỉ của cert-manager | Thất bại (có khoảng đệm, xem [§3.11](#311-ingress-và-tls-trong-cluster)) |

Rủi ro này được chấp nhận ở Phase 1 vì: (a) auto-unseal đảm bảo Vault tự phục hồi mà không cần người, và (b) secret đã materialize vẫn tồn tại nên không có gián đoạn dịch vụ tức thời. Đổi lại, **Raft snapshot backup là bắt buộc** — mất PVC của Vault mà không có snapshot đồng nghĩa mất toàn bộ secret.

#### Lưu ý về HA

Phase 1 chạy **1 replica**. Chạy 3 replica Raft trên cùng một node platform **không mang lại HA thật** (cùng một điểm lỗi vật lý) mà chỉ tiêu tốn thêm tài nguyên. HA thực sự cho Vault phụ thuộc vào việc có nhiều node platform, nên nó là hạng mục đi cùng việc mở rộng cluster ở Phase 3.

### 8.4. External Secrets Operator

- **Vị trí:** worker-3, namespace `platform-security`
- Vai trò: đồng bộ secret từ Vault vào Kubernetes Secret, để manifest trong repo B chỉ **tham chiếu tên secret** chứ không chứa giá trị
- Đây là cơ chế cho phép GitOps toàn diện mà không vi phạm [§6.5](#65-quy-tắc-về-secret)
- **MUST** xác thực với Vault qua Kubernetes auth method, **MUST NOT** dùng static token
- `ClusterSecretStore`/`SecretStore` **MUST** giới hạn đúng path Vault mà từng namespace được phép đọc (nguyên tắc P5)

### 8.5. Helm và Kustomize — phân vai rõ ràng

| Công cụ | Dùng cho | Lý do |
|---|---|---|
| **Helm** | Component bên thứ ba: Harbor, Vault, kube-prometheus-stack, Traefik, cert-manager, ESO, Backstage, Argo Rollouts | Chart chính thức, tham số hóa phức tạp |
| **Kustomize** | Model serving của dự án | Thao tác CD chính chỉ là đổi image tag; `kustomize edit set image` sạch và xác định hơn sửa `values.yaml` bằng script |

**MUST NOT** trộn hai cách cho cùng một service.

### 8.6. Traefik + cert-manager — networking

Chi tiết tại [§3.11](#311-ingress-và-tls-trong-cluster). Tóm tắt:
- Traefik: ingress controller duy nhất, namespace `platform-ingress`
- cert-manager: wildcard cert qua DNS-01 với Route53, namespace `platform-security`
- Credential Route53 lấy từ Vault qua ESO

### 8.7. Model serving — FastAPI + Uvicorn

- **Vị trí:** worker-1, worker-2 (serving pool), namespace `ml-serving-prod`
- Endpoint tối thiểu bắt buộc:

| Endpoint | Mục đích |
|---|---|
| `GET /health` | Liveness |
| `GET /ready` | Readiness — **MUST** chỉ trả OK sau khi model đã load xong |
| `POST /predict` | Inference |
| `GET /metrics` | Prometheus scrape |

- Service **MUST** validate input theo `feature_schema.json` và trả lỗi rõ ràng khi schema không khớp
- Service **MUST** expose `model_version` trong response metadata hoặc header, để truy vết dự đoán về đúng model
- Service **MUST** ghi prediction log xuống `s3://mlops-prod-data/prediction-logs/` — đây là đầu vào bắt buộc của Evidently ([§8.9](#89-model-observability--evidently-ai))

### 8.8. Observability hạ tầng — Prometheus, Grafana, Loki

- **Vị trí:** worker-3, namespace `platform-monitoring`
- Triển khai qua `kube-prometheus-stack` (Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics)
- **Loki + Promtail** cho log aggregation, hiển thị chung trong Grafana
- **MUST** scrape cả node nằm ngoài cluster (Edge, Data Platform, VM2, Runner) qua node-exporter — hạ tầng ngoài cluster vẫn phải được giám sát, đặc biệt là Edge vì nó gánh NAT
- Metric bắt buộc từ service serving:

```
prediction_latency_seconds     Histogram, có label model_version
predictions_total              Counter, label model_version + outcome
prediction_errors_total        Counter
prediction_value               Histogram — phân phối giá trị dự đoán
```

- Cảnh báo tối thiểu trong Alertmanager:

| Cảnh báo | Lý do |
|---|---|
| p99 latency vượt ngưỡng | Chất lượng phục vụ |
| Tỷ lệ lỗi tăng | Chất lượng phục vụ |
| Pod restart lặp lại | Ổn định |
| Disk runner/worker trên 80% | Ngăn lỗi khó chẩn đoán ([§7.6](#76-cache-và-dọn-dẹp)) |
| **Băng thông/CPU Edge** | Edge là nút cổ chai NAT ([§3.5](#35-route-table-và-đường-ra-internet-egress)) |
| **Vault sealed hoặc không khả dụng** | Ảnh hưởng dây chuyền ([§8.3](#83-hashicorp-vault--quản-lý-secret)) |
| **Lỗi gia hạn chứng chỉ** | Mất TLS sau 90 ngày ([§3.11](#311-ingress-và-tls-trong-cluster)) |
| Backup job thất bại | Backup là cơ chế phục hồi duy nhất ([§5.5](#55-storage-class)) |

### 8.9. Model observability — Evidently AI

Đây là lớp mà Prometheus/Grafana **không** cung cấp: Prometheus cho biết service có khỏe không, Evidently cho biết **model còn đúng không**.

- Chạy dạng CronJob trong namespace `ml-observability`
- Đầu vào: prediction log trên S3 ([§8.7](#87-model-serving--fastapi--uvicorn)) so với reference dataset (training set)
- Theo dõi: data drift (phân phối feature đổi), prediction drift, data quality (null rate, giá trị ngoài miền)
- **MUST** export kết quả dưới dạng metric Prometheus để hiển thị trên Grafana và gắn alert
- Drift vượt ngưỡng **SHOULD** kích hoạt cảnh báo, và ở Phase 3 **MAY** kích hoạt retrain tự động

**Ràng buộc bắt buộc:** nếu không có prediction logging ở [§8.7](#87-model-serving--fastapi--uvicorn) thì toàn bộ lớp này không hoạt động được. Prediction logging **MUST** có mặt ngay từ phiên bản serving đầu tiên, kể cả khi Evidently triển khai sau.

### 8.10. Argo Rollouts — deployment strategy

- **Vị trí:** namespace `platform-gitops`
- Thay thế `Deployment` bằng `Rollout` cho model serving
- Chiến lược mặc định: **canary**
- Giá trị đặc thù với ML: cho phép **shadow traffic** model mới và so sánh phân phối dự đoán với model hiện tại **trước khi** chuyển traffic thật — bắt được loại lỗi mà health check không phát hiện (model chạy bình thường nhưng dự đoán sai)
- Phase 1 **MAY** dùng rolling update đơn giản; canary là hạng mục Phase 3

### 8.11. Trivy — image scanning

- Chạy ở stage `scan` trong CI ([§4.4](#44-các-stage-của-pipeline))
- **MUST** fail pipeline khi có lỗ hổng `HIGH`/`CRITICAL` đã có bản vá
- **SHOULD** bổ sung quét định kỳ trên Harbor cho image đã lưu, vì lỗ hổng mới được công bố sau thời điểm build

### 8.12. Backstage — developer portal

- **Vị trí:** worker-3, namespace `platform-portal`
- Vai trò: service catalog + software template
- Mục tiêu then chốt: template scaffold một model service mới **MUST** tự sinh ra đầy đủ cấu trúc tuân thủ tài liệu này — Dockerfile, endpoint bắt buộc ([§8.7](#87-model-serving--fastapi--uvicorn)), metric bắt buộc ([§8.8](#88-observability-hạ-tầng--prometheus-grafana-loki)), Kustomize overlay, ArgoCD Application, nodeSelector đúng pool
- Đây là cơ chế biến tài liệu này từ quy ước giấy tờ thành mặc định tự động

### 8.13. Data Platform

- **Nằm ngoài cluster**, instance riêng trong `subnet-app`
- Đầu ra bàn giao: dataset đã version hóa tại `s3://mlops-prod-data/datasets/<name>/<version>/`
- **SHOULD** bổ sung data validation (Great Expectations hoặc pandera) trước khi ghi dataset — dữ liệu lỗi đi vào training sẽ tạo ra model lỗi mà pipeline phía sau không phát hiện được
- **MUST** được Prometheus giám sát qua node-exporter
- Truy cập S3 **MUST** đi qua Gateway Endpoint ([§3.6](#36-vpc-endpoint))

### 8.14. VM2 — Training

- **Nằm ngoài cluster**, instance riêng trong `subnet-app`
- Chịu trách nhiệm: training, Optuna tuning, MLflow tracking + Model Registry, xuất artifact, kích hoạt pipeline
- MLflow artifact store **MUST** là `s3://mlops-prod-data/mlflow/`
- MLflow UI **MUST NOT** expose public (không có xác thực mặc định) — [§3.10](#310-truy-cập-web-ui)
- Hợp đồng bàn giao bắt buộc: [§4.2](#42-hợp-đồng-bàn-giao-giữa-vm2-và-cicd)
- Pipeline trigger token lấy từ Vault, **MUST NOT** đặt trong file cấu hình trên instance
- Optuna study storage **SHOULD** dùng backend bền (không chỉ in-memory) để lịch sử tuning không mất khi instance restart

### 8.15. Infrastructure as Code

- **SHOULD** chuyển toàn bộ hạ tầng AWS (VPC, subnet, route table, security group, EIP, VPC endpoint, EC2, S3, IAM, KMS, Route53) sang **Terraform** trong Phase 2
- Instance bootstrap **SHOULD** dùng **Ansible**, gồm cả cấu hình NAT trên Edge ([§3.5](#35-route-table-và-đường-ra-internet-egress)) và `registries.yaml` trên node k3s ([§5.6](#56-cấu-hình-registry))
- Cho tới khi hoàn tất, mọi tài nguyên tạo thủ công **MUST** được gắn tag `ManagedBy=manual` ([§2.3](#23-tag-bắt-buộc)) để biết phần nào còn nợ IaC

---

### Phụ lục A — Tổng hợp các hành vi bị cấm

| ## | Hành vi | Mục tham chiếu |
|---|---|---|
| 1 | Dùng tag image `latest` hoặc ghi đè tag | §4.6 |
| 2 | `kubectl apply` thủ công tạo thay đổi lâu dài | §4.8 |
| 3 | Rollback bằng `kubectl rollout undo` | §4.7 |
| 4 | Cấp kubeconfig cho GitLab CI | §4.1 |
| 5 | Commit secret vào repo | §6.5 |
| 6 | Lưu Vault recovery key / root token bên trong hệ thống | §8.3 |
| 7 | Dùng access key tĩnh thay cho IAM role | §2.6 |
| 8 | Expose Vault hoặc MLflow UI ra Internet | §3.10 |
| 9 | Mở 22/tcp từ `0.0.0.0/0` trên bất kỳ SG nào | §3.7 |
| 10 | Để instance ngoài Edge có public IP | §3.1 |
| 11 | Tham chiếu nội bộ qua public endpoint | §3.1 |
| 12 | Deploy workload vào namespace `default` | §5.3 |
| 13 | Container không khai báo resource requests | §5.4 |
| 14 | CI tự suy diễn "model mới nhất" thay vì dùng version được truyền vào | §4.2 |
| 15 | Bàn giao model mà thiếu pipeline tiền xử lý | §4.2 |

### Phụ lục B — Rủi ro đã biết và được chấp nhận ở Phase 1

| Rủi ro | Ảnh hưởng | Giảm thiểu hiện tại | Xử lý triệt để |
|---|---|---|---|
| k3s chỉ 1 master | Mất khả năng điều khiển cluster | Backup datastore ra S3 | HA 3 master (Phase 3) |
| **worker-3 mang toàn bộ state** (Harbor DB, Vault, Prometheus, Grafana, Loki) trên `local-path` | Mất node = mất state, pod không reschedule được | Backup định kỳ bắt buộc ra S3 | Thêm node platform + storage chia sẻ (Phase 3) |
| **Vault nằm trong cluster nó phục vụ** | Không sync được secret mới khi Vault down | Auto-unseal KMS + snapshot backup; secret đã materialize vẫn tồn tại | Vault ngoài cluster hoặc HA đa node (Phase 3) |
| Harbor nằm trong cluster nó phục vụ | Không pull được image mới khi cluster sập | Blob trên S3; image bootstrap không phụ thuộc Harbor | Registry ngoài cluster hoặc ECR |
| **Edge là SPOF của cả truy cập lẫn egress** | Mất SSH, mất mọi UI, private subnet mất Internet | SSM break-glass + khả năng re-associate EIP | NAT Gateway + đường vào dự phòng |
| **Edge là nút cổ chai băng thông NAT** | Build chậm, pull image chậm khi tải cao | S3 đi Gateway Endpoint; giám sát băng thông Edge | Chuyển sang NAT Gateway (đổi 1 route) |
| Single AZ | Mất AZ = mất toàn hệ thống | Backup ra S3 (S3 vốn đa AZ) | Multi-AZ (Phase 3) |
| Hạ tầng tạo thủ công | Không tái lập được | Tag `ManagedBy=manual` | Terraform (Phase 2) |

### Phụ lục C — Điều kiện hoàn thành Phase 1

Phase 1 chỉ được coi là hoàn tất khi **tất cả** các điều kiện sau thỏa mãn:

**Hạ tầng và mạng**
- [ ] 8 instance dựng xong, đặt tên và gắn tag đúng §2.2–2.3
- [ ] VPC, 3 subnet, 2 route table đúng §3.2 và §3.5
- [ ] Chỉ Edge có EIP, gắn vào ENI; không instance nào khác có public IP
- [ ] NAT trên Edge hoạt động: source/dest check đã tắt, private subnet ra được Internet, cấu hình tồn tại qua reboot
- [ ] S3 Gateway Endpoint đã tạo và associate với `rt-private`; xác nhận traffic S3 không đi qua Edge
- [ ] Security group không còn rule 22/tcp từ `0.0.0.0/0`
- [ ] Wildcard DNS trỏ về EIP; nameserver tại registrar đã trỏ về Route53
- [ ] SSH qua ProxyJump hoạt động; SSM break-glass đã kiểm thử thực tế
- [ ] Wildcard TLS cert phát hành thành công qua DNS-01

**Cluster và nền tảng**
- [ ] k3s cluster 1 master + 3 worker; node label và taint đúng §5.2
- [ ] Vault chạy trên worker-3, auto-unseal KMS hoạt động — **đã kiểm thử bằng cách restart pod và xác nhận tự unseal**
- [ ] Recovery key và root token đã lưu ngoài hệ thống; root token đã revoke
- [ ] ESO xác thực Vault qua Kubernetes auth và materialize được secret
- [ ] Harbor chạy với image trên S3, immutable tag rule đã bật, pull/push qua private IP
- [ ] ArgoCD watch repo B, App-of-Apps hoạt động, `selfHeal` đã bật và đã kiểm chứng

**Pipeline**
- [ ] GitLab Runner đăng ký thành công, build và push được lên Harbor qua private IP
- [ ] Hợp đồng artifact (§4.2) đã thống nhất và VM2 xuất đúng định dạng
- [ ] Một model đi hết vòng: VM2 → S3 → CI → Harbor → ArgoCD → pod phục vụ được `/predict`
- [ ] Rollback bằng git revert đã kiểm thử thành công

**Vận hành**
- [ ] Prometheus scrape được cả node trong và ngoài cluster, gồm Edge
- [ ] Alertmanager có đủ cảnh báo tối thiểu tại §8.8
- [ ] Prediction logging ghi được xuống S3
- [ ] Backup job cho Vault, Harbor DB, k3s datastore chạy thành công và ghi được vào `backups/`
- [ ] Quy trình khôi phục k3s datastore và Vault snapshot đã kiểm thử

---

### Lịch sử thay đổi

| Version | Ngày | Thay đổi |
|---|---|---|
| 0.2.0 | 2026-12-20 | Tách **§3 networking** thành section độc lập (VPC/subnet, phương pháp gán EIP, route table, NAT, VPC endpoint, security group, DNS, SSH, ingress/TLS). Chốt **Vault trong cluster trên worker-3** với auto-unseal KMS bắt buộc, thêm namespace `platform-vault`. Làm rõ **phạm vi S3 của Harbor**: chỉ image blob ra S3, lưu trữ khác dùng mặc định. Bổ sung yêu cầu backup bắt buộc cho state trên worker-3, yêu cầu sizing node, mở rộng Phụ lục A và B |
| 0.1.0 | 2026-12-20 | Bản đầu tiên. Chốt kiến trúc Phase 1, quy ước hạ tầng, CI/CD workflow, cấu hình k3s, GitLab và runner |
