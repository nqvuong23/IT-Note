# Generals

**IaC (Infrastructure as Code)**: là 1 phương pháp quản lý và cấu hình cơ sở hạ tầng công nghệ thông tin tự động hóa thông qua mã nguồn (code). Thay vì thực hiện cấu hình và quản lý cơ sở hạ tầng một cách thủ công và trực tiếp, người ta có thể sử dụng mã nguồn (script, template) để tự động hóa các công việc này.

IaC ra đời để giải quyết các vấn đề của phương pháp triển khai Infra truyền thống: 
- Tốc độ triển khai chậm, đặc biệt khi hệ thống có nhiều môi trường, regions. 
- Không nhất quán, có thể có sai sót do trình độ người thực thi. 
- Không thể tái sử dụng

**Các bước cơ bản triển khai infra as code:**
1. Tạo các template/code infrastructure 
2. Kiểm thử trên môi trường develop 
3. Upload lên Version control để tracking 
4. Triển khai hàng loạt 
5. Update/Mainternance infrastructure

![[Pasted image 20260430212439.png]]

**Terraform:** là một công cụ IaC mã nguồn mở cho phép người dùng định nghĩa và cung cấp cơ sở hạ tầng dưới dạng mã nguồn. Terraform rất linh hoạt và có thể tương tác với nhiều dịch vụ và nhà cung cấp khác nhau (AWS, GCP, Azure, ...)


![[Pasted image 20260306113445.png]]

**Template Files (.tf)**:Các tệp cấu hình được viết bằng HCL (HashiCorp Configuration Language - Terraform Syntax), mô tả cơ sở hạ tầng mong muốn

**Providers**: là plugins được Terraform sử dụng để tương tác với các APIs của các dịch vụ đám mây, dịch vụ nền tảng hoặc sản phẩm phần mềm.

**Module:** là một tập hợp các file cấu hình nằm trong cùng một thư mục. Giúp đóng gói và tái sử dụng code hạ tầng thay vì phải viết lại nhiều lần.

**Dependency lock file:** tên file thường là `.terraform.lock.hcl`, là 1 file quan trọng được tạo ra tự động sau khi chạy lệnh `terraform init`. Nhiệm vụ chính của nó là **"khóa"** phiên bản của các Provider để đảm bảo tính ổn định, bảo mật và tránh version conflict cho hạ tầng. 

Ví dụ nếu không dùng dependency lock file: Bạn chạy `init` hôm nay và tải Provider AWS bản `5.0`. Đồng nghiệp của bạn chạy `init` tuần sau, lúc đó AWS đã ra bản `5.1` có thay đổi về logic. Khi đó, mã nguồn của hai người có thể chạy ra kết quả khác nhau, gây lỗi hạ tầng.

**Resource**: là các thành phần cơ bản của cơ sở hạ tầng, bao gồm, nhưng không giới hạn ở, máy ảo, mạng, và dịch vụ. Có 2 loại: built-in module (do provider cung cấp) và custom module (do người dùng tự viết).

**Data source:** dùng để truy vấn/tìm kiếm thông tin từ các rerouce đã tồn tại sẵn bên ngoài phạm vi quản lý của các file cấu hình hạ tầng Terraform đang dùng. Được dùng để lấy các thông số cần thiết để phục vụ cho việc tạo tài nguyên mới. Ví dụ: lấy ID của một VPC mà đồng nghiệp đã tạo từ trước, tìm ID của một bản Image (AMI) mới nhất trên AWS để cài cho Server, lấy thông tin về dải IP của một khu vực (Region) cụ thể, ...

**Variable**: truyền tham số từ bên ngoài (khai báo biến ở trong file `variables.tf` và gán giá trị ở file `terraform.tfvars`) vào trong cấu hình Terraform.

**Local:** biến tạm thời được khai báo và gán trị ngay terraform file, nó chỉ có giá trị trong cùng 1 module và không thể truyền từ bên ngoài vào như **Variable**.

**Output:** trả về giá trị, các thông số và thông tin của các resource sau khi hạ tầng được triển khai thành công, output của 1 module còn có thể làm input cho variable của module khác.

**Terraform Standard Lifecycle (Vòng đời thực thi):**
- **`terraform init`**: Khởi tạo thư mục làm việc. Terraform sẽ tải các Provider (AWS, Azure...) và cấu hình Backend.
- **`terraform plan`**: Bước "xem trước". Terraform so sánh code của bạn với trạng thái thực tế và đưa ra danh sách những thứ sẽ được tạo, sửa, hoặc xóa.
- **`terraform apply`**: Thực thi các thay đổi. Sau khi bạn xác nhận, Terraform sẽ gọi API của nhà cung cấp để xây dựng hạ tầng.
- **`terraform destroy`**: Dọn dẹp. Lệnh này sẽ xóa toàn bộ các tài nguyên mà Terraform đang quản lý trong file state đó.

**Terraform Resource Lifecycle:**
- `create_before_destroy`: mặc định là false, nếu là false thì khi sẽ xóa resource cũ rồi mới tạo resource mới --> gây downtime, nếu là true thì tạo resource mới trước rồi mới xóa resource cũ.
- `prevent_destroy`: mặc định là false, nếu là true thì terraform sẽ từ chối thực hiện lệnh destroy đối với resource này (không thể xóa thông qua Terraform).
- `ignore_changes`: nếu resource bị thay đổi bên ngoài Terraform (ví dụ: sửa tag của resource), Terraform sẽ bỏ qua và không cập nhập lại theo terraform file
- `replace_triggered_by`: Buộc một tài nguyên phải bị thay thế (replace) khi một resource khác hoặc một biến khác thay đổi. Ví dụ: ta muốn Server phải được tạo lại hoàn toàn mỗi khi file cấu hình User Data thay đổi.

```
resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  lifecycle {
    # Tạo server mới xong rồi mới xóa server cũ để tránh mất kết nối
    create_before_destroy = true

    # Ngăn chặn việc lỡ tay xóa mất server này
    prevent_destroy = true

    # Nếu ai đó vào console AWS sửa Tag thủ công, Terraform sẽ bỏ qua
    ignore_changes = [
      tags,
    ]
  }
}
```

**State Files:** mặc định là `terraform.tfstate`, là một file định dạng JSON chứa toàn bộ thông tin trạng thái thực tế của hạ tầng mà Terraform đã tạo (ID của resource, metadata, ...). Mapping giữa code Terraform với resource thật trên cloud (AWS, GCP…). Nếu không có State File, Terraform sẽ không biết server nào nó đã tạo ra và server nào đã có sẵn. Nếu ta xóa file này, Terraform sẽ tưởng rằng hạ tầng chưa có gì và sẽ cố gắng tạo mới lại từ đầu, dẫn đến xung đột.

**State locking:** là cơ chế "khóa" State File lại khi có một ai đó đang thực hiện thay đổi và người khác sẽ không thể thực hiện `terraform apply` cùng một lúc, tránh tình trạng nhiều người cùng lúc ghi đè lên state file dẫn đến conflict và hạ tầng bị hỏng.

Quản lý state file:
- Nếu upload lên trên github. Nhược điểm là trong môi trường nhiều team, nếu có 1 người thay đổi gì đó trên hệ thống nhưng lại quên push state file github, người khác khi pull code về làm tiếp sẽ không biết được rằng hệ thống đã thay đổi.
- Nếu dùng S3. Khi cấu hình push state file lên S3, các state file sẽ không còn xuất hiện trong local nữa mà tự động push lên S3
- Nên bật version của S3 khi push state file lên đó.
- DynamoDB để lock state

**Backend**:
- Là nơi Terraform dùng để lưu state file, có 2 loại: local backend (File State nằm ngay trên máy tính của bạn), remote backend (S3, Google Cloud Storage, ...)
- các tham số bên trong backend block của terraform file phải hardcode, không thể dùng variable, local vì thứ tự hoạt động của terraform như sau: `terraform init → load backend → load variables / modules / resources`

**Lưu output của lệnh `terraform plan` vào 1 file:**

```shell
terraform plan -out=main.tfplan
```

**Tạo nhiều resource bằng cách sử dụng vòng lặp:**

- `count`: lặp theo độ dài của list và làm việc với từng index trong list. Hạn chế là khi có 1 list `[A, B, C]` và ta xóa phần tử "A" khỏi list, Terraform sẽ xóa cả "B" và "C" và tạo lại cả 2. Do đó chỉ nên dùng `count` với các resource giống hệt nhau. Giá trị trả về của `count.index` không phải là giá trị của 1 phần tử trong mảng, mà là index hiện tại của mảng.

```
resource "aws_instance" "web" {
  count         = length([1, 2, 3])
  ami           = "ami-123456"
  instance_type = "t2.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

- Resource dùng `count` sau khi tạo xong sẽ trả về 1 mảng.

```
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

- `foreach`: làm việc với **set/map** và Terraform quản lý resource dựa trên **key** thay vì index giống như `count`. `each.key` trả về key của phần từ, `each.value` trả về giá trị của phần tử. Quan trọng là khi thêm/bớt phần tử `foreach` chỉ thay đổi đúng phần từ đó và không xóa đi tạo lại như `count`. Resource dùng `for_each` sau khi tạo xong sẽ trả về 1 map.

```
variable "environments" {
  default = {
    dev  = "t2.micro"
    prod = "t2.large"
  }
}

resource "aws_instance" "app" {
  for_each      = var.environments
  ami           = "ami-123456"
  instance_type = each.value         # t2.micro hoặc t2.large

  tags = {
    Name = "Server-${each.key}"      # Server-dev hoặc Server-prod
  }
}
```

```
variable "dns_subdomains" { 
	type = list(string) 
	default = ["jenkins", "grafana", "sonarqube", "argocd"] 
}

resource "google_dns_record_set" "app_records" {
	# Chuyển list sang set để for_each có thể hiểu được
	for_each = toset(var.dns_subdomains)
	# each.value: đại diện giá trị mỗi phần tử trong mảng (giá trị each.key giống each.value khi dùng toset())
	name = "${each.value}.${var.domain_name}."
}
```

**Biểu thức điều kiện (Ternary Operator) trong Terraform**:

```
variable "env" {
  type    = string
  default = "dev"
}

resource "aws_instance" "server" {
  ami           = "ami-123456"
  instance_type = var.env == "prod" ? "m5.large" : "t2.micro"
}
```

**Workspace**: Mặc định, mỗi thư mục cấu hình Terraform sẽ có một file trạng thái duy nhất gọi là `terraform.tfstate`. Nếu không có Workspace, khi muốn triển khai hạ tầng cho nhiều môi trường khác như **Dev**, **Staging** và **Prod**, ta sẽ phải:
- Copy mã nguồn ra hai thư mục khác nhau (dễ gây sai sót khi cập nhật).
- Hoặc ghi đè lên nhau (cực kỳ nguy hiểm).
==>Workspace cho phép quản lý nhiều state file khác nhau của cùng một cấu hình hạ tầng (cùng một thư mục source code). Mỗi workspace có state file riêng, quản lý resource riêng và không ảnh hưởng đến workspace khác. 

Lưu ý: Workspaces chỉ tách ra thành nhiều state file khác nhau, source code giữa các workspace y chang nhau. Có thể dùng biến `terraform.workspace` để lấy tên workspace hiện tại để tùy chỉnh source code (ví dụ nếu workspace là dev thì làm việc A, nếu workspace là prod thì làm việc B --> thực thi khác nhau giữa các workspace nhưng vẫn đảm bảo source code giữa các workspace là giống nhau hoàn toàn).

```
terraform.tfstate   (default workspace)

dev workspace  → dev.tfstate
prod workspace → prod.tfstate
```

| **Lệnh**                           | **Chức năng**                                        |
| ---------------------------------- | ---------------------------------------------------- |
| `terraform workspace list`         | Liệt kê tất cả các workspace hiện có.                |
| `terraform workspace new <tên>`    | Tạo một workspace mới (ví dụ: `dev`).                |
| `terraform workspace select <tên>` | Chuyển sang workspace mong muốn.                     |
| `terraform workspace show`         | Cho biết bạn đang đứng ở workspace nào.              |
| `terraform workspace delete <tên>` | Xóa một workspace (phải trống hoặc không đang dùng). |

**directory-per-environment pattern:** là một mô hình tổ chức mã nguồn Terraform bằng cách chia mỗi môi trường (như Dev, Staging, Prod) thành một thư mục riêng biệt. Mỗi môi trường (thư muc) có một file State riêng, Backend riêng và Variable riêng (cấu hình khác nhau, ví dụ: môi trường prod cần instance type lớn hơn) --> cô lập hoàn toàn. Nhược điểm là lặp code.

```
my-terraform-project/
├── modules/
│   ├── vpc/
│   └── ec2/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── backend.tf (trỏ tới S3 bucket dev)
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── backend.tf (trỏ tới S3 bucket staging)
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       └── backend.tf (trỏ tới S3 bucket prod)
```

**So sánh directory-per-environment pattern với Terraform Workspace:**

| **Tiêu chí**    | **Workspace**                                                            | **Directory-per-environment**                                |
| --------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Độ an toàn**  | Thấp (Dễ nhầm môi trường khi gõ lệnh).                                   | Cao (Phải `cd` vào đúng thư mục mới chạy được).              |
| **Cấu hình**    | Dùng chung code, khó khác biệt hóa lớn.                                  | Dễ dàng tùy chỉnh riêng cho từng môi trường.                 |
| **Phân quyền**  | Khó phân quyền theo môi trường.                                          | Rất dễ phân quyền dựa trên đường dẫn thư mục.                |
| **Phù hợp cho** | Các môi trường giống hệt nhau (Ephemeral environments), test nhanh, demo | Hệ thống lớn, yêu cầu bảo mật và ổn định (Dev/Staging/Prod). |

**Sự phụ thuộc giữa các resource:** 
- Trong Terraform, việc quản lý sự phụ thuộc giữa các tài nguyên được thực hiện thông qua một cơ chế gọi là **Dependency Graph**. Terraform đủ thông minh để biết tài nguyên nào cần được tạo trước và tài nguyên nào cần được xóa trước.
- Terraform hoạt động theo nguyên tắc: **Tự động xây dependency graph** dựa trên việc resource này _tham chiếu_ resource khác (terraform sẽ tự động tạo resource được tham chiếu trước resource hiện tại).

```ad-caution
title: Lưu ý
Terraform **chỉ resolve dependency giữa các resources**,  
👉 KHÔNG resolve dependency giữa **provider** và **resource**

```

**Phụ thuộc Ngầm định (Implicit Dependency):** Cách phổ biến nhất, Nếu tài nguyên **A** tham chiếu đến ID của tài nguyên **B**, Terraform hiểu rằng **B** là gốc. **Khi xóa:** Terraform sẽ thực hiện theo thứ tự ngược lại (LIFO - Last In, First Out). Nó sẽ xóa tài nguyên **A** trước, sau đó mới xóa tài nguyên **B** để tránh lỗi "resource in use" (tài nguyên đang được sử dụng).

Nhưng có những trường hợp **không có reference trực tiếp** --> dùng `depends_on`

```
resource "resource_type" "name" {
  depends_on = [resource1, resource2]
}
```

`force_destroy`: Một số tài nguyên (như S3 Bucket có chứa dữ liệu hoặc ECR Repository có chứa image) sẽ chặn lệnh xóa của Terraform nếu chúng không trống. Nếu bạn muốn Terraform tự động dọn dẹp sạch sẽ để xóa thành công, bạn nên thêm thuộc tính này:

```
resource "aws_ecr_repository" "vuln_repo" {
  name                 = "malicious-repo" [cite: 2176]
  force_delete         = true # Cho phép xóa ngay cả khi có image bên trong
}
```

**Chỉ định terraform plan/apply cho 1 module:**

```shell
terraform plan/apply -target=module.<module_name1> -target=module.<module_name2>
```

**Vòng lặp**

| Cách viết                                              | Kiểu dữ liệu trả về | Dùng khi                 |
| ------------------------------------------------------ | ------------------- | ------------------------ |
| `<var> = aws_vpc.onpremise[*].id`                      | list                | khi dùng `count`         |
| `<var> = [for v in aws_vpc.onpremise : v.id]`          | list                | dùng cho cả `for_each`   |
| `<var> = { for k,v in aws_vpc.onpremise : k => v.id }` | map                 | có dùng key để phân biệt |

**Lưu ý khi tạo resource**: Để Terraform có thể tạo tài nguyên trên AWS Cloud (hoặc GCP, Azure), cần khai báo credentials của AWS. Terraform lấy credentials theo thứ tự:
1. Environment variables
2. `~/.aws/credentials` (Không cần tải AWS CLI nếu tự viết vào file)
3. `~/.aws/config`
4. IAM Role (nếu chạy trên EC2)

---
# Commands

| Nhóm         | Lệnh                         | Chức năng                      | Ghi chú thực tế             |
| ------------ | ---------------------------- | ------------------------------ | --------------------------- |
| 🧱 Setup     | `terraform init`             | Khởi tạo project, tải provider | Chạy đầu tiên khi bắt đầu   |
| 🧱 Setup     | `terraform fmt`              | Format code                    | Nên dùng trước commit       |
| 🧱 Setup     | `terraform validate`         | Kiểm tra syntax                | Không cần cloud access      |
| 🔍 Preview   | `terraform plan`             | Xem trước thay đổi             | Luôn chạy trước apply       |
| 🔍 Preview   | `terraform show`             | Xem chi tiết plan/state        | Debug hữu ích               |
| 🚀 Deploy    | `terraform apply`            | Apply thay đổi                 | Có thể dùng `-auto-approve` |
| 🚀 Deploy    | `terraform destroy`          | Xóa toàn bộ resource           | Cẩn thận khi dùng           |
| 📦 State     | `terraform state list`       | List resource trong state      | Debug state                 |
| 📦 State     | `terraform state show`       | Xem chi tiết resource          |                             |
| 📦 State     | `terraform state rm`         | Xóa khỏi state                 | Không xóa resource thật     |
| 📦 State     | `terraform import`           | Import resource có sẵn         | Hay dùng khi migrate        |
| 🔄 Workspace | `terraform workspace list`   | Danh sách workspace            | Multi-env                   |
| 🔄 Workspace | `terraform workspace new`    | Tạo workspace mới              | dev / prod                  |
| 🔄 Workspace | `terraform workspace select` | Chuyển workspace               |                             |
| ⚙️ Advanced  | `terraform taint`            | Force recreate resource        | Debug lỗi                   |
| ⚙️ Advanced  | `terraform untaint`          | Bỏ taint                       |                             |
| ⚙️ Advanced  | `terraform refresh`          | Sync state với thực tế         | Ít dùng (deprecated dần)    |
| ⚙️ Advanced  | `terraform output`           | Lấy output value               | Dùng trong CI/CD            |

