# Overview

**Jobs/Projects**: là 1 đơn vị công việc trong Jenkins, to nhất. Các loại jobs phổ biến:
- Freestyle: đơn giản, dùng GUI
- Pipeline: viết bằng code – phổ biến nhất hiện nay - hỗ trợ stages, parallel work, chạy trên nhiều agent.
- Multibranch Pipeline: CI/CD theo branch Git

**Plugins**: extension giúp Jenkins có thêm chức năng vì hầu hết chức năng của Jenkins đều đến từ plugin. Ví dụ plugin:
- Git plugin → pull code từ GitHub
- Docker plugin → build image
- Kubernetes plugin → chạy agent trên K8s
- Slack plugin → gửi thông báo

**Build step:** từng bước Jenkins thực hiện trong job, Một job không làm 1 việc mà làm nhiều bước liên tiếp

**Trigger**: điều kiện, sự kiện xảy ra để tự động chạy build job

**Các loại biến trong Jenkins:**
- **Environment Variables**: Có sẵn trong Jenkins (built-in vars) hoặc **do người dùng tự định nghĩa thêm** (environment block của pipeline), Jenkins tự động tạo ra nó cho mỗi job, truy cập qua `env.VARIABLE_NAME` trong pipeline. Ví dụ: BUILD_NUMBER, BUILD_ID, JOB_NAME, ...
- **Global Environment Variables:** được định nghĩa ở _Manage Jenkins_ > _Configure System_ > _Global properties_ > _Environment variables_. Lưu các thông tin dùng chung cho tất cả các job.
- **Parameters:** biến do người dùng nhập vào trước khi nhấn nút "Build", truy cập qua `params.VARIABLE_NAME`.
- **Credentials:** biến chứa dữ liệu/thông tin nhạy cảm (mật khẩu, API Key, Token), truy cập thông qua hàm `withCredentials`. Cấu hình ở Manage Jenkins > Credentials.
- **Variable in Pipeline (Groovy)**: Có thể khai báo biến trong Jenkins pipeline (vốn dựa trên ngôn ngữ Groovy). Chỉ tồn tại trong block code nơi nó được khai báo. Khai báo `def name = "jenkins"`, sử dụng `echo name`.
- **Biến từ các plugin**

**Post-build Actions:** định nghĩa sẽ làm gì sau khi build job hoàn thành (ví dụ: gửi email, lưu artifact, trigger sang 1 job build khác).

**Pipeline:**  là một "chuỗi các công việc" (stage/steps) được kết nối với nhau theo một trình tự logic để đưa phần mềm từ giai đoạn viết code đến tay người dùng.
- **Pipeline-as-Code:** Toàn bộ quy trình build, test, deploy được lưu trong một file (gọi là `Jenkinsfile`) và được quản lý bằng Git.
- **Tính bền bỉ:** Nếu server Jenkins bị restart, Pipeline đang chạy có thể tự resume (tiếp tục) thay vì phải chạy lại từ đầu.
- **Cấu trúc phức tạp:** Cho phép thực hiện các vòng lặp, điều kiện rẽ nhánh, hoặc chạy song song các tác vụ để tiết kiệm thời gian.

**Cấu trúc của một Declarative Pipeline:**

``` title:Jenkinsfile
pipeline {
    agent any // 1. Chạy trên bất kỳ máy Agent nào có sẵn

    environment { // 2. Khai báo biến môi trường
        DOCKER_IMAGE = "myapp:v1"
    }

    stages { // 3. Tập hợp các giai đoạn
        stage('Checkout') { // Giai đoạn lấy code từ Git
            steps {
                git 'https://github.com/user/repo.git'
            }
        }

        stage('Build') { // Giai đoạn biên dịch/đóng gói
            steps {
                echo "Building image..."
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }

        stage('Test') { // Giai đoạn chạy unit test
            parallel { // Chạy các test song song để tiết kiệm thời gian
                stage('Unit Test') {
                    steps { sh "npm test" }
                }
                stage('Security Scan') {
                    steps { sh "trivy image ${DOCKER_IMAGE}" }
                }
            }
        }

        stage('Deploy') { // Giai đoạn triển khai
            when { branch 'main' } // Chỉ chạy khi ở nhánh main
            steps {
                sh "docker run -d ${DOCKER_IMAGE}"
            }
        }
    }

    post { // 4. Hành động sau khi kết thúc pipeline
        always {
            echo "Dọn dẹp tài nguyên..."
        }
        success {
            echo "Build thành công! Gửi thông báo Slack..."
        }
        failure {
            echo "Build lỗi rồi! Kiểm tra ngay."
        }
    }
}
```

- **Pipeline:** Khối lệnh bao quanh toàn bộ quy trình.
- **Node/Agent:** Chỉ định nơi mà Pipeline sẽ thực thi (máy chủ Jenkins chính hoặc các máy slave/worker).
- **Stage:** Một "giai đoạn" trong quy trình (ví dụ: Stage Build, Stage Test, Stage Deploy). Việc chia nhỏ giúp bạn dễ dàng theo dõi lỗi xảy ra ở đâu.
- **Step:** Một nhiệm vụ đơn lẻ bên trong Stage (ví dụ: chạy một lệnh shell, copy một file).
- **Parallel:** Cho phép thực hiện nhiều stage/step cùng lúc để tăng tốc độ CI/CD.
- **When:** Điều kiện để một stage được phép chạy (ví dụ: chỉ chạy deploy khi commit đó có gắn tag hoặc thuộc nhánh `production`).

**Jenkins Pipeline Syntax:**
- **Declarative Pipeline (Phổ biến nhất):** Có cấu trúc chặt chẽ, dễ đọc, phù hợp cho người mới bắt đầu, được Jenkins khuyến khích sử dụng hơn
- **Scripted Pipeline:** Dựa trên ngôn ngữ Groovy, rất linh hoạt và mạnh mẽ nhưng khó học và khó bảo trì hơn, phù hợp với các version cũ của Jenkins. Đang dần lỗi thời.

**Cấu trúc 1 job CI của Jenkins:**
- Checkout source code
- Build
- Test
- Push artifact lên target (vd: push docker image lên dockerhub)

**Cấu trúc 1 job CD của Jenkins:** 
- trigger deploy các artifact lên target
- Deploy package lên EC2, ECS, EKS
- Trigger rollout lên ECS, EKS cluster
- Switch version trên ALB (Blue/Green deployment)
- Trigger Canary deployment kết hợp với CodeDeploy

```ad-note
Khi chạy job thì cần phải có đủ và cài trước các runtime, phần mềm trên node của jenkins để job có thể chạy
Trong môi trường DEV: có thể bỏ CI và CD trong 1 job
Trong môi trường Staging, Prod: tách ra thành nhiều job
```

---
# Jenkins deploy method

**Single Node (standalone jenkins):**
- Jenkins chạy trên **1 server duy nhất**
- Bao gồm: master (controller) và Executor (chạy job)
- Dev → Jenkins (1 node) → Build/Test/Deploy
- Dễ setup (chỉ cần 1 VM / EC2)
- Không scale được, Nếu server chết → pipeline chết hết
- Usecase: lab, demo

**Master - Agent (Distributed Jenkins):**
- Jenkins controller (master) chỉ: quản lý job, điều phối
- Các agent (chạy trên nhiều VM riêng) chạy job thực tế
- Agent luôn chạy (static) --> tốn tài nguyên
- dev --> master --> Agent 1 (build) | agent 2 (test) | agent 3 (deploy)
- Scale tốt hơn, phân tách workflow
- Cấu hình phức tạp hơn, phải quản lý agent

**Jenkins + docker:**
- Jenkins chạy trong docker
- agent là các container
- Dễ deploy, environment consistent
- Volume + permission phức tạp hơn

```
Jenkins (Docker)
   ├── Agent container 1
   ├── Agent container 2
```

**Jenkins trên K8s:**
- jenkins chạy trong k8s
- agent tạo dynamic pod khi có job, chạy xong job thì xóa pod
- Jenkins controller (pod) --> k8s tạo pod agent (on-demand)
- auto scale agent, tối ưu tài nguyên, cloud-native
- setup phức tạp (heml, rbac, plugin), debug khó hơn
