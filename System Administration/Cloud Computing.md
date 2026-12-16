# Tổng quan

![[Pasted image 20260317154821.png]]

## Cloud Computing là gì?

- Cloud Computing (Điện toán đám mây) là **mô hình cung cấp tài nguyên máy tính qua Internet** thay vì phải mua và quản lý máy chủ vật lý.
- Thay vì phải mua một chiếc máy chủ thật, đặt trong phòng máy, phải lo bảo trì, điện, mạng, ổ cứng...
- Giờ chỉ cần **thuê tài nguyên trên "đám mây"** (cloud), và có thể dùng ngay **máy chủ, lưu trữ, database, networking, trí tuệ nhân tạo, bảo mật...**
- Các server được đặt trong các data center được rải rác khắp mọi nơi trên thế giới, cung cấp các dịch vụ và tài nguyên như: lưu trữ, server, phần mềm thông qua internet,... 1 cách nhanh chóng và sử dụng nó ở bất kỳ đâu và bất cứ lúc nào.

---

## Đặc điểm

- **On-demand (theo nhu cầu):** cần thì thuê, xong việc thì tắt.
- **Scalability (mở rộng dễ dàng):** Nếu website đang ít khách, dùng server nhỏ. Khi có hàng ngàn người vào cùng lúc, có thể tự động tăng thêm tài nguyên.
- **Pay-as-you-go (trả theo mức dùng):** trả tiền giống như tiền điện, dùng bao nhiêu trả bấy nhiêu, không phải đầu tư máy móc lớn.
- **Accessibility:** Miễn có Internet là truy cập được từ mọi nơi.
- **Security**: tính bảo mật cao, cung cấp các biện pháp bảo vệ dữ liệu mạnh mẽ.
- **Virtualization:** các nhà cung cấp sử dụng công nghệ ảo hóa để tách biệt các tài nguyên phần cứng cơ bản và trình bày chúng dưới dạng tài nguyên logic cho người dùng.

---
## So sánh Cloud vs các dịch vụ Hosting

**Hosting service (web hosting)** là dịch vụ:

- Cung cấp **máy chủ cố định** để chạy website / ứng dụng
- Thường dùng cho:
    - Website
    - Blog
    - Ứng dụng nhỏ – trung bình

Các loại hosting phổ biến:
- Shared hosting
- VPS hosting
- Dedicated server hosting

👉 Hosting **có trước cloud**, và mang tính **tĩnh**.

**Cloud computing** là mô hình cung cấp:

- Tài nguyên tính toán (compute, storage, network)
- Dưới dạng **dịch vụ**
- Có **ảo hóa, elastic, on-demand, pay-as-you-go**

👉 Cloud mang tính **động và linh hoạt**.

| Tiêu chí         | Hosting service      | Cloud computing             |
| ---------------- | -------------------- | --------------------------- |
| Bản chất         | Thuê server cố định  | Thuê tài nguyên linh hoạt   |
| Tài nguyên       | Cố định              | Elastic (tăng/giảm)         |
| Khả năng mở rộng | Thủ công, chậm       | Tự động, nhanh              |
| Elasticity       | ❌ Không              | ✅ Có                        |
| Availability     | Phụ thuộc 1 server   | Cao (replication, failover) |
| Fault tolerance  | Thấp                 | Cao                         |
| Virtualization   | Có thể có            | Luôn có                     |
| Load balancing   | Thường không có      | Có sẵn                      |
| Pay-as-you-go    | ❌ Không rõ ràng      | ✅ Có                        |
| Tự động hóa      | Ít                   | Cao                         |
| Phù hợp          | Website nhỏ, ổn định | Ứng dụng lớn, biến động     |

**Khác biệt cốt lõi**

**(1) Elasticity**
- Hosting:
    - Mua gói A → dùng cố định
    - Muốn nâng cấp → đổi gói, downtime
- Cloud:
    - Tăng/giảm tài nguyên **theo thời gian thực**

📌 **Elasticity là điểm phân biệt quan trọng nhất**.


**(2) Fault tolerance**
- Hosting:
    - Server hỏng → website sập
- Cloud:
    - Có nhiều server
    - Có replication & failover

**(3) Mô hình tính phí**
- Hosting:
    - Trả tiền theo **gói cố định**
- Cloud:
    - Trả tiền theo **mức sử dụng thực tế**

---

# Cloud Computing Models

## On-premises

**On-premises (on-prem)** là một mô hình triển khai phần mềm/hệ thống IT, trong đó toàn bộ hạ tầng (máy chủ, phần mềm, dữ liệu) được đặt và vận hành ngay tại cơ sở vật chất của doanh nghiệp, thay vì sử dụng dịch vụ đám mây bên ngoài (AWS, Azure, GCP).

Doanh nghiệp tự mua, quản lý, bảo trì và chịu trách nhiệm toàn diện, mang lại quyền kiểm soát bảo mật tối đa nhưng đòi hỏi đầu tư lớn và đội ngũ IT chuyên nghiệp.

**Đặc điểm chính**

- **Triển khai:** Cài đặt trực tiếp trên máy chủ nội bộ (phòng máy tính, trung tâm dữ liệu riêng).
- **Sở hữu & Kiểm soát:** Doanh nghiệp sở hữu và toàn quyền kiểm soát phần cứng, phần mềm và dữ liệu.
- **Bảo mật:** Mức độ bảo mật cao vì dữ liệu không qua bên thứ ba, nhưng trách nhiệm bảo trì thuộc về doanh nghiệp.
- **Chi phí:** Chi phí ban đầu cao (mua bản quyền, phần cứng), chi phí vận hành liên tục (nhân sự, điện năng, bảo trì).
- **Yêu cầu nhân lực:** Cần đội ngũ IT nội bộ có chuyên môn để quản lý và vận hành.
- **Phụ thuộc:** Ít phụ thuộc vào kết nối internet để vận hành hệ thống nội bộ.
- Muốn mở rộng → phải **mua thêm server**, Mất **nhiều thời gian**, Không thể “scale ngay lập tức” như cloud --> 📌 Đây là **nhược điểm lớn nhất** của on-premises.

---
## Public Cloud

 💡**Public Cloud**

là mô hình cloud mà **tài nguyên (server, storage, network, dịch vụ...) được cung cấp cho nhiều tổ chức/cá nhân khác nhau thông qua Internet**.

- Người dùng **không sở hữu hạ tầng** → chỉ thuê và sử dụng theo nhu cầu.
- Nhà cung cấp sẽ chịu trách nhiệm về: quản lý hạ tầng, bảo mật vật lý, vận hành. Ví dụ nhà cung cấp: **AWS (Amazon Web Services), Microsoft Azure, Google Cloud Platform, IBM Cloud.**

---

**⚙️ Đặc điểm chính:**

1. **Chia sẻ tài nguyên (Multi-tenant):** nhiều khách hàng cùng sử dụng hạ tầng chung, nhưng dữ liệu được tách biệt.
2. **Chi phí thấp:** không phải đầu tư phần cứng, trả tiền theo nhu cầu.
3. **Khả năng mở rộng (Scalability):** dễ dàng tăng/giảm tài nguyên khi nhu cầu sử dụng thay đổi.
4. **Dễ truy cập:** chỉ cần Internet là dùng được từ bất cứ đâu.
5. **Quản lý bởi nhà cung cấp:** người dùng không cần lo bảo trì, vá lỗi phần cứng.

---

🎯 **Ưu điểm**

✅ Không tốn chi phí đầu tư ban đầu cho server.

✅ Khả năng mở rộng rất tốt.

✅ Triển khai nhanh, dễ dàng.

✅ Nhà cung cấp chịu trách nhiệm vận hành hạ tầng, người dùng chỉ cần trả tiền để sài.

✅ Đa dạng dịch vụ (AI, database, storage, analytics...).

---

⚠️ **Nhược điểm**

❌ **Bảo mật & quyền riêng tư:** dữ liệu nằm trên hạ tầng của bên thứ 3 → phải tin tưởng nhà cung cấp.

❌ **Kiểm soát hạn chế:** ta không kiểm soát được phần cứng vật lý như **private cloud**, phụ thuộc vào nhà cung cấp.

❌ **Chi phí dài hạn:** với khối lượng cực lớn, chi phí có thể cao hơn private cloud.

❌ **Phụ thuộc mạng Internet:** nếu mạng yếu, việc truy cập dịch vụ cloud sẽ bị ảnh hưởng.

❌**Tuân thủ (Compliance):** một số ngành (tài chính, y tế) có yêu cầu dữ liệu nghiêm ngặt → public cloud có thể không đáp ứng đủ.

---

**🛠️ Các dịch vụ thường gặp trong Public Cloud**

- **Compute:** Máy ảo (VMs), Container, Serverless.
- **Storage:** Lưu trữ file, database, backup.
- **Networking:** Load balancer, CDN, VPN.
- **AI & Machine Learning:** Nhận dạng hình ảnh, NLP, chatbot.
- **Security:** IAM, Firewall, Encryption.

📌 Ví dụ:

- AWS EC2 (compute), S3 (storage), RDS (database).
- GCP BigQuery (data analytics).
- Azure Functions (serverless).

---

**Khi nào nên dùng Public Cloud?**

- Startup, cá nhân hoặc công ty nhỏ: không muốn tốn chi phí xây server.
- Doanh nghiệp cần **linh hoạt, mở rộng nhanh**.
- Các ứng dụng web, mobile, thương mại điện tử.
- AI/ML, Big Data – nơi cần tài nguyên tính toán lớn nhưng không muốn đầu tư hạ tầng riêng.
- Ứng dụng cần phân phối toàn cầu (public cloud có nhiều data center).

---

## Private Cloud

 💡**Private Cloud**

- là mô hình điện toán đám mây mà **hạ tầng được dành riêng cho một tổ chức/doanh nghiệp**.
    
- Không chia sẻ tài nguyên với tổ chức khác (khác với Public Cloud). 
    
- Có thể được triển khai:
    
    - **On-premises (tại chỗ):** trong trung tâm dữ liệu của doanh nghiệp.
    - **Hosted private cloud:** thuê từ một nhà cung cấp nhưng vẫn dành riêng cho một khách hàng.

📌 Ví dụ: Một ngân hàng hoặc cơ quan chính phủ hoặc y tế có hệ thống cloud riêng để xử lý dữ liệu nhạy cảm.

---

**Đặc điểm của Private Cloud**

1. **Dedicated (dành riêng):** Tài nguyên chỉ phục vụ cho một tổ chức.
2. **Kiểm soát toàn diện:** Doanh nghiệp toàn quyền kiểm soát hạ tầng, cấu hình, bảo mật.
3. **Bảo mật cao:** Dữ liệu được cô lập, phù hợp cho môi trường có dữ liệu nhạy cảm.
4. **Tùy chỉnh linh hoạt:** Có thể tùy chỉnh theo nhu cầu đặc thù của doanh nghiệp.

---

**🎯 Ưu điểm**

✅ **Bảo mật và riêng tư cao** – dữ liệu không bị chia sẻ.

✅ **Tuân thủ quy định dễ dàng** – đặc biệt cho lĩnh vực tài chính, y tế, chính phủ.

✅ **Kiểm soát hoàn toàn** – doanh nghiệp tự quyết định cấu hình, chính sách bảo mật.

✅ **Hiệu suất ổn định** – không lo bị ảnh hưởng bởi người dùng khác (như Public Cloud).

---

**⚠️ Nhược điểm**

❌ **Chi phí đầu tư ban đầu cao:** phải mua server, hạ tầng mạng, trung tâm dữ liệu.

❌ **Cần đội ngũ IT chuyên nghiệp** để vận hành, bảo trì.

❌ **Khả năng mở rộng hạn chế:** không “vô hạn” như Public Cloud (muốn mở rộng phải mua thêm phần cứng).

❌ **Triển khai phức tạp** hơn so với Public Cloud.

---

**🛠️ Công nghệ triển khai Private Cloud**

Một số nền tảng thường dùng để xây dựng Private Cloud:

- **OpenStack** (mã nguồn mở, phổ biến nhất).
- **VMware vSphere**.
- **Microsoft Azure Stack**.
- **Red Hat OpenShift** (dựa trên Kubernetes).

---

**👥 Khi nào nên dùng Private Cloud?**

- Doanh nghiệp có **dữ liệu nhạy cảm** (ngân hàng, y tế, chính phủ).
- Công ty lớn có sẵn trung tâm dữ liệu và đội ngũ IT.
- Trường hợp phải **tuân thủ các quy định nghiêm ngặt** (ví dụ HIPAA, PCI-DSS).
- Khi cần kiểm soát toàn diện hạ tầng và bảo mật.

---

## Hybrid Cloud

💡**Hybrid Cloud**

- **Hybrid Cloud** = Public Cloud + Private Cloud + Kết nối giữa chúng.
- Doanh nghiệp có thể **giữ một phần dữ liệu/ứng dụng nhạy cảm trong Private Cloud**, còn những ứng dụng phổ biến, dễ mở rộng thì đưa lên Public Cloud.
- Nhờ đó, vừa tận dụng được sự linh hoạt, tối ưu chi phí và scalability của Public Cloud, vừa giữ được tính bảo mật của Private Cloud. 

Ví dụ:

- Một bệnh viện lưu trữ hồ sơ bệnh nhân (nhạy cảm) trong **Private Cloud**, nhưng website tư vấn sức khỏe cho khách hàng thì chạy trên **Public Cloud**.

---

**Đặc điểm của Hybrid Cloud**

1. **Kết hợp ưu điểm của 2 mô hình** (Public + Private).
2. **Linh hoạt:** ứng dụng nào cần bảo mật thì chạy Private, ứng dụng nào cần mở rộng thì chạy Public.
3. **Chia tải (Load balancing):** khi hệ thống Private quá tải, có thể “đẩy” sang Public Cloud.
4. **Khó triển khai:** cần giải pháp mạng, bảo mật, quản lý đồng bộ giữa hai môi trường.

---

**🎯 Ưu điểm**

✅ **Tối ưu chi phí:** dùng Public Cloud cho workload ít nhạy cảm, giảm gánh nặng hạ tầng.

✅ **Bảo mật cao:** dữ liệu quan trọng giữ trong Private Cloud.

✅ **Mở rộng linh hoạt:** khi cần, có thể scale sang Public Cloud.

✅ **Tính sẵn sàng cao:** nếu Private Cloud gặp sự cố, Public Cloud có thể đảm nhận một phần.

---

**⚠️ Nhược điểm**

❌ **Quản lý phức tạp:** phải kết nối, đồng bộ hai hệ thống khác nhau.

❌ **Chi phí tích hợp cao:** cần thiết bị mạng, bảo mật, công cụ quản lý.

❌ **Đòi hỏi chuyên môn IT cao** để triển khai và vận hành.

❌ **Nguy cơ bảo mật:** nếu kết nối giữa Public và Private không tốt, dễ tạo lỗ hổng.

---

**🛠️ Công nghệ hỗ trợ Hybrid Cloud**

- **VMware Cloud** (kết hợp on-premise với AWS/Azure/GCP).
- **Microsoft Azure Arc**.
- **Google Anthos**.
- **IBM Hybrid Cloud**.
- Công nghệ **Kubernetes** và **container** thường dùng để triển khai ứng dụng trong hybrid.

---

**👥 Khi nào nên dùng Hybrid Cloud?**

- Doanh nghiệp cần **cân bằng giữa bảo mật và chi phí**.
- Công ty lớn có dữ liệu quan trọng nhưng vẫn muốn tận dụng Public Cloud để mở rộng.
- Trường hợp workload thay đổi thất thường (cần “burst” sang Public Cloud khi có nhiều traffic).
- Khi cần **tuân thủ quy định lưu trữ dữ liệu** (giữ dữ liệu nhạy cảm trong Private, còn ứng dụng thì chạy Public).

---

## So sánh nhanh: Public – Private – Hybrid

|Tiêu chí|Public Cloud 🌐|Private Cloud 🏠|Hybrid Cloud 🌉|
|---|---|---|---|
|**Bảo mật**|Trung bình – Cao|Cao nhất|Cao (dữ liệu nhạy cảm giữ private)|
|**Chi phí**|Rẻ ban đầu (sài bao nhiêu trả tiền bấy nhiêu)|Cao (đầu tư lớn)|Trung bình (kết hợp)|
|**Mở rộng**|Vô hạn|Hạn chế|Linh hoạt|
|**Quản lý**|Dễ (nhà cung cấp lo)|Khó (tự quản lý)|Khó nhất (phải đồng bộ cả 2)|
|**Đối tượng phù hợp**|Startup, SMB|Doanh nghiệp lớn, ngành nhạy cảm (y tế, chính trị, ngân hàng)|Doanh nghiệp vừa & lớn cần cân bằng|

---
## Multi-Cloud

**Multi-cloud** là chiến lược sử dụng **nhiều hơn một cloud provider** (ví dụ: AWS + Azure + GCP) **đồng thời** trong cùng một hệ thống hoặc tổ chức.

📌 Mục tiêu chính:

- Tránh **vendor lock-in**: Không phụ thuộc vào một provider duy nhất, Có khả năng chuyển workload nếu cần.
- **High Availability & Fault Tolerance**: Nếu một provider gặp sự cố → provider khác vẫn hoạt động. Tránh "single point of failure" ở cấp cloud provider.
- Tối ưu **chi phí và hiệu năng**: Chọn provider rẻ nhất cho từng workload. Tránh tăng giá độc quyền từ một vendor
- Tận dụng thế mạnh từng cloud:

| Provider | Thế mạnh                                |
| -------- | --------------------------------------- |
| AWS      | Hệ sinh thái mạnh, nhiều dịch vụ        |
| GCP      | Big Data, AI, ML                        |
| Azure    | Tích hợp tốt với hệ sinh thái Microsoft |

**Thách thức của Multi-cloud**

1. **Độ phức tạp cao**: Quản lý nhiều nền tảng, Tooling khác nhau.
2. **Chi phí vận hành tăng**: nhân lực, monitoring, Network inter-cloud
3. **Khó đảm bảo consistency**: Dữ liệu phân tán nhiều cloud --> đồng bộ phức tạp

---
## Community Cloud

💡**Community Cloud**

**Community Cloud** là mô hình đám mây được **chia sẻ giữa một nhóm tổ chức có chung mục tiêu, yêu cầu hoặc lĩnh vực**.

- Ví dụ: các bệnh viện trong một khu vực cùng xây dựng Community Cloud để chia sẻ dữ liệu y tế (nhưng vẫn tách biệt với Public Cloud).

📌 Có thể coi nó là “Private Cloud nhưng dùng chung cho nhiều tổ chức trong cùng cộng đồng”.

---

**Đặc điểm**

1. **Multi-organization (nhiều tổ chức cùng dùng):** nhưng khác với Public Cloud, nó không mở cho công chúng, chỉ giới hạn trong cộng đồng.
2. **Chia sẻ chi phí và tài nguyên:** các tổ chức cùng góp chi phí xây dựng và vận hành.
3. **Bảo mật tốt hơn Public Cloud:** vì không mở ra công chúng, chỉ nhóm được phép truy cập.
4. **Quản lý có thể tập trung hoặc phân tán:** do cộng đồng thỏa thuận.

---

**🎯 Ưu điểm**

✅ Giúp nhiều tổ chức **cùng chia sẻ chi phí**, rẻ hơn so với mỗi tổ chức tự xây Private Cloud.

✅ **Bảo mật và tuân thủ cao hơn Public Cloud**.

✅ Hỗ trợ **cộng tác giữa nhiều tổ chức** trong cùng ngành.

---

**⚠️ Nhược điểm**

❌ **Chi phí vẫn cao hơn Public Cloud.**

❌ **Khó quản lý**, vì cần sự phối hợp giữa nhiều tổ chức.

❌ Có thể xảy ra mâu thuẫn trong việc phân chia tài nguyên và chi phí.

---

**📌 Ví dụ ứng dụng Community Cloud**

- Các trường đại học cùng xây dựng cloud để chia sẻ tài nguyên nghiên cứu.
- Các ngân hàng trong một quốc gia dùng chung cloud để xử lý giao dịch, tuân thủ luật tài chính.
- Các bệnh viện chia sẻ dữ liệu bệnh nhân (tuân thủ quy định y tế).

---

# **Architecture of Cloud Computing**

 💡

**Cloud Computing Architecture** là **cấu trúc tổ chức của cloud**, bao gồm tất cả thành phần **frontend, backend, dịch vụ, hạ tầng, bảo mật, quản lý, lưu trữ**.

![[Pasted image 20260317154857.png]]

## Các thành phần chính

### Frontend (phía người dùng)

- Là phần **người dùng hoặc developer trực tiếp tương tác**.
- Bao gồm:
    - **Client devices:** máy tính, điện thoại, IoT.
    - **Applications/UI:** trình duyệt web, mobile app, portal quản lý cloud.

### Backend (phía nhà cung cấp)

1. **Servers (máy chủ):** Hệ thống máy chủ vật lý trong data center.
2. **Storage:** Hệ thống lưu trữ dữ liệu (object storage, block storage, database).
3. **Compute:** Máy ảo (VMs), container, serverless.
4. **Networking:** Router, switch, load balancer, CDN.
5. **Virtualization Layer:** Lớp ảo hóa cho phép chia sẻ tài nguyên vật lý thành tài nguyên ảo.
6. **Cloud Management System:** Điều phối, giám sát, tính toán chi phí.

### Service Models (Mô hình dịch vụ Cloud)

Cloud cung cấp dịch vụ theo 3 tầng chính:

- **IaaS (Infrastructure as a Service):** thuê hạ tầng (máy ảo, lưu trữ, mạng).
- **PaaS (Platform as a Service):** thuê nền tảng để triển khai ứng dụng.
- **SaaS (Software as a Service):** thuê phần mềm dùng trực tiếp (Gmail, Zoom).

### Security & Management (Bảo mật & Quản lý)

- **Security:** xác thực (IAM), mã hóa, tường lửa, tuân thủ luật.
- **Management:** monitoring (giám sát), logging (ghi log), billing (tính tiền).
- Ví dụ: AWS IAM, CloudWatch, Azure Security Center.

---

## Đặc điểm quan trọng của kiến trúc Cloud

|Tiêu chí|**Scalability**|**Elasticity**|
|---|---|---|
|**Ý nghĩa**|Khả năng mở rộng tổng thể theo nhu cầu dài hạn|Khả năng co giãn tài nguyên tức thời|
|**Cách thực hiện**|Thủ công hoặc tự động (theo kế hoạch)|Chủ yếu tự động (auto-scaling)|
|**Mục tiêu**|Đáp ứng tăng trưởng dài hạn|Đáp ứng biến động tải tức thời|
|**Ví dụ**|Tăng server từ 2 → 10 để phục vụ thị trường mới|Tự động bật/tắt server khi user tăng/giảm trong vài phút|

1. **Resource pooling (chia sẻ tài nguyên):** nhiều khách hàng dùng chung hạ tầng (multi-tenant).
2. **On-demand self-service:** người dùng tự tạo/tắt dịch vụ khi cần.
3. **Measured service:** tính phí theo mức sử dụng (pay-as-you-go).

---

# Cloud Infrastructure

 💡

- **Cloud Infrastructure** là tập hợp tất cả **thành phần phần cứng + phần mềm** cần thiết để cung cấp dịch vụ điện toán đám mây.
- Nó bao gồm **server, lưu trữ, mạng, ảo hóa, quản lý, bảo mật, thiết bị lưu trữ vật lý**. 

## Thành phần của Cloud Infrastructure

1. **Server**

Server là những máy tính mạnh mẽ được nhà cung cấp dịch vụ đám mây lắp đặt tại nhiều trung tâm dữ liệu khác nhau. Mỗi máy chủ cung cấp tài nguyên tính toán (CPU, RAM) với nhiều lõi xử lý và bộ nhớ lưu trữ lớn, mang lại khả năng tính toán mạnh mẽ.

1. **Networking**

Networking là khả năng của cloud trong việc kết nối các dịch vụ cloud, data storage, application, microservice và các workload lại với nhau thông qua internet. Để cho thể kết nối, nhà cung cấp dịch vụ cloud đã sử dụng các thiết bị mạng như router, switch, firewall, load balancer, CDN - cho phép tạo các kênh truyền thông và quản lý lưu lượng trong môi trường cloud.

1. **Storage**

Storage là khả năng lưu trữ và quản lý dữ liệu trên các kiến trúc vật lý, cung cấp khả năng trích xuất tài nguyên với hiệu suất cao, khả năng mở rộng không giới hạn tùy theo nhu cầu của người dùng.

Ví dụ:

- Block Storage (giống ổ cứng VM).
- Object Storage (file, ảnh, video – như AWS S3).
- File Storage (NAS, chia sẻ file).

1. **Software**

Người dùng có thể tương tác trực tiếp với các tài nguyên được ảo hóa của cloud infrastructure thông qua các phần mềm có GUI - đơn giản hóa việc sử dụng dịch vụ cloud.

- **Management Software**: duy trì và cấu hình cơ sở hạ tầng, giám sát và tối ưu hóa tài nguyên, data, application, và dịch vụ.
- **Deployment Software**: deploy và tích hợp các application trên cloud, giúp xây dựng môi trường điện toán ảo.

1. **Hypervisor**

Hypervisor là một chương trình cơ sở hoặc chương trình cấp thấp đóng vai trò then chốt trong việc kích hoạt ảo hóa. Nó được sử dụng để phân chia và phân bổ tài nguyên đám mây giữa nhiều khách hàng. Vì nó giám sát và quản lý các dịch vụ/tài nguyên đám mây, nên hypervisor được gọi là VMM (Virtual Machine Monitor) hoặc (Virtual Machine Manager).

1. **Virtualization**

- Biến tài nguyên vật lý thành tài nguyên ảo - tách biệt khả năng lưu trữ dữ liệu và sức mạnh tính toán khỏi phần cứng thực tế, người dùng tương tác với cơ sở hạ tầng đám mây thông qua GUI.
- Cho phép chạy nhiều **máy ảo (VMs)** hoặc **container** trên cùng 1 server.
- Công nghệ: VMware, Hyper-V, KVM, Xen, Kubernetes (cho container).
- Đây là chìa khóa giúp cloud có **multi-tenant (đa người dùng)** và **scalability (mở rộng)**.

1. **Lớp quản lý & tự động hóa (Management & Orchestration)**

- **Provisioning:** tạo, phân bổ tài nguyên tự động.
- **Monitoring:** giám sát hiệu năng (CPU, RAM, network).
- **Billing:** tính chi phí theo mức sử dụng.
- **Automation:** auto-scaling, backup, disaster recovery.
- Công cụ: AWS CloudFormation, Terraform, Kubernetes, Ansible.

1. **Bảo mật (Security Layer)**

- **IAM (Identity & Access Management):** kiểm soát ai được quyền gì.
- **Encryption:** mã hóa dữ liệu khi lưu trữ & truyền tải.
- **Firewall, IDS/IPS:** bảo vệ mạng.
- **Compliance:** tuân thủ luật (HIPAA, GDPR, PCI-DSS).

---

# Cloud Management

Là cách các doanh nghiệp/tổ chức sử dụng **các công cụ, quy trình và kỹ thuật** trong việc:

- Quản lý **tài nguyên cloud** (máy ảo, storage, network, container…).
- Giám sát hiệu suất, độ ổn định.
- Đảm bảo bảo mật, tuân thủ.
- Tối ưu chi phí và tự động hóa.

---

## Thành phần chính của Cloud Management

**🔹 A. Provisioning (Cấp phát tài nguyên)**

- Tạo VM, storage, network nhanh chóng theo nhu cầu.
- Có thể thủ công (qua console) hoặc **tự động hóa** (Terraform, Ansible, CloudFormation).
- Ví dụ: Tạo 10 VM trong AWS chỉ bằng 1 script thay vì ngồi click thủ công.

---

**🔹 B. Monitoring (Giám sát)**

- Theo dõi **CPU, RAM, network, disk I/O** của VM.
- Theo dõi **tình trạng ứng dụng** (response time, error rate).
- Cảnh báo (alerting) khi có sự cố.
- Công cụ: AWS CloudWatch, Datadog, Prometheus + Grafana.

---

**🔹 C. Security & Compliance**

- **IAM (Identity & Access Management):** ai được phép truy cập gì.
- **Encryption:** mã hóa dữ liệu khi lưu & truyền.
- **Policy & Compliance:** theo chuẩn GDPR, HIPAA, PCI-DSS.
- **Auditing & Logging:** lưu vết hoạt động (AWS CloudTrail).

---

**🔹 D. Automation & Orchestration**

- **Automation:** tự động khởi tạo, backup, scaling.
- **Orchestration:** phối hợp nhiều tài nguyên, ví dụ:
    - Triển khai app → tạo VM → gắn load balancer → kết nối database.
- Công cụ: Kubernetes (cho container), Terraform, Ansible, Jenkins (CI/CD).

---

**🔹 E. Cost Management (Quản lý chi phí)**

- Theo dõi mức sử dụng tài nguyên và chi phí.
- Tối ưu hóa:
    - Tắt VM không dùng.
    - Sử dụng Reserved Instances (AWS), Spot Instances.
- Công cụ: AWS Cost Explorer, GCP Cost Management.

---

**🔹 F. Backup & Disaster Recovery**

- Backup dữ liệu định kỳ.
- Có kế hoạch khôi phục khi data center gặp sự cố (DR – Disaster Recovery).
- Ví dụ: Multi-region deployment (AWS RDS Multi-AZ).

---

# Cloud Service Models

- **Cloud Service Models** là các lớp dịch vụ mà nhà cung cấp cloud (AWS, Azure, GCP…) cung cấp cho khách hàng.
- Nó cho biết **mức độ quản lý** giữa **provider (nhà cung cấp)** và **customer (người dùng)**.
- Ba mô hình dịch vụ IaaS – PaaS – SaaS mô tả **mức độ trừu tượng hóa** mà cloud provider cung cấp cho người dùng. Càng đi lên (IaaS → PaaS → SaaS) thì:
	- Người dùng càng **ít phải quản lý hạ tầng**
	- Nhưng cũng **ít quyền kiểm soát hơn**

![[Pasted image 20260317154931.png]]

## IaaS (Infrastructure as a Service – Hạ tầng như dịch vụ)

IaaS là một trong những mô hình đám mây cung cấp hạ tầng máy tính ảo và tài nguyên liên quan qua mạng internet dưới dạng dịch vụ. Điều này cho phép người dùng thuê các máy chủ ảo, lưu trữ, và mạng để triển khai ứng dụng và dịch vụ của họ.

- **Cung cấp:** Tài nguyên hạ tầng ảo hóa (VM, storage, network).
- **Người dùng quản lý:** Hệ điều hành, ứng dụng, dữ liệu.
- **Nhà cung cấp quản lý:** Phần cứng, ảo hóa, trung tâm dữ liệu.

📌 Ví dụ:

- AWS EC2, Google Compute Engine, Microsoft Azure VM, DigitalOcean Droplet.

👉 Dành cho: DevOps, sysadmin, muốn toàn quyền kiểm soát hạ tầng và tài nguyên máy tính.

---

## PaaS (Platform as a Service – Nền tảng như dịch vụ)

PaaS là một mô hình đám mây cung cấp một môi trường phát triển và triển khai ứng dụng. Nó loại bỏ phần lớn công việc liên quan đến cấu hình hạ tầng và tập trung vào việc phát triển ứng dụng.

- **Cung cấp:** Môi trường phát triển & triển khai (runtime, middleware, database, dev tools).
- **Người dùng quản lý:** Viết code, Ứng dụng và dữ liệu.
- **Nhà cung cấp quản lý:** Hạ tầng + OS + middleware.

📌 Ví dụ:

- AWS Elastic Beanstalk, Google App Engine, Azure App Service, Heroku.

👉 Dành cho: Developer, muốn tập trung code mà không lo hạ tầng.

---

## SaaS (Software as a Service – Phần mềm như dịch vụ)

SaaS là mô hình đám mây cung cấp ứng dụng phần mềm trực tuyến **hoàn chỉnh** cho người dùng cuối thông qua internet. Người dùng có thể truy cập và sử dụng ứng dụng mà không cần cài đặt phần mềm trên máy tính của họ.

- **Cung cấp:** Ứng dụng hoàn chỉnh, chạy trực tiếp qua web/app.
- **Người dùng quản lý:** Chỉ sử dụng, không cần cài đặt hay quản trị.
- **Nhà cung cấp quản lý:** Tất cả (hạ tầng + nền tảng + ứng dụng).

📌 Ví dụ:

- Gmail, Google Drive, Microsoft 365, Dropbox, Zoom.

👉 Dành cho: Người dùng cuối (end user), chỉ cần sử dụng phần mềm.

---

## Các mô hình mở rộng

Ngoài 3 mô hình chính, có một số dịch vụ **“as-a-Service”** khác:

- **FaaS (Function as a Service):** Chạy từng hàm nhỏ (serverless), không cần quản lý và chạy server, chỉ viết code, upload nó và nó sẽ chạy khi 1 sự kiện được kích hoạt (button click, file upload).
    - Ví dụ: AWS Lambda, Azure Functions, Google Cloud Functions.
- **CaaS (Container as a Service):** Quản lý container & orchestration.
    - Ví dụ: AWS ECS, Google Kubernetes Engine (GKE), Azure AKS.
- **DBaaS (Database as a Service):** Database được cung cấp như dịch vụ.
    - Ví dụ: AWS RDS, MongoDB Atlas, Firebase Firestore.
- **STaaS (Storage as a Service):** Lưu trữ dữ liệu.
    - Ví dụ: AWS S3, Google Cloud Storage.

---

# Virtualization in Cloud Computing

💡 **Virtualization** Là công nghệ/kỹ thuật cho phép tạo **tài nguyên ảo** (máy ảo, ổ đĩa ảo, mạng ảo, container) từ tài nguyên vật lý - phần cứng thật. Trong cloud, virtualization cho phép **chia sẻ, cô lập và quản lý linh hoạt** tài nguyên vật lý giữa nhiều khách hàng/ứng dụng.


Trong **cloud computing**, virtualization là nền tảng giúp:

- **Chia sẻ** một hạ tầng vật lý cho nhiều khách hàng (multi-tenant).
- **Mở rộng linh hoạt** (elasticity, scalability).
- **Quản lý dễ dàng** (snapshot, backup, migration).

 💡

Trước khi có virtualization, hầu hết máy tính chỉ làm 1 công việc trong 1 thời điểm, gây lãng phí sức mạnh và khả năng của máy tính.



Ví dụ thực tế trong việc ứng dụng Virtualization:

Giả sử có 1 công ty yêu cầu các server cho 4 mục đích khác nhau:

- Lưu trữ data của khách hàng 1 cách an toàn → yêu cầu 1 server có nhiều không gian lưu trữ và sử dụng Window OS.
- Host 1 trang web online shopping → yêu cầu 1 server có lưu lượng cao và sử dụng Linux OS
- Hệ thống tính lương nhân viên → yêu cầu RAM lớn hơn và sử dụng 1 phiên bản OS nào đó.
- Chạy 1 phần mềm chiến dịch truyền thông cho marketing

⇒ Để đáp ứng 4 mục đích thì ban đầu công ty phải sử 4 máy chủ vật lý riêng biệt cho từng mục đích → chi phí đầu tư ban đầu lớn để mua 4 server trong khi 1 hoặc 1 vài server có thể đáp ứng cả 4 mục đích.

⇒ Với Virtualization, công ty có thể chạy 4 ứng dụng trên vài server (ít hơn 4 server ban đầu) nhờ vào các máy ảo. Mỗi máy ảo sẽ được coi như 1 server độc lập, sử dụng tài nguyên và hệ điều hành của riêng nó. Nhờ vậy công ty có thể cắt giảm chi phí.

---

## Cách hoạt động

**🔹 Bước 1: Hypervisor quản lý phần cứng**

- Hypervisor kiểm soát CPU, RAM, disk, NIC thật.
- Nó chia nhỏ tài nguyên thành **virtual CPU (vCPU)**, **virtual RAM**, **virtual NIC**, **virtual disk**.

**🔹 Bước 2: Hypervisor cung cấp phần cứng ảo cho mỗi VM**

- Khi tạo 1 VM, hypervisor cấp phát cho VM một bộ **tài nguyên ảo**.
- Với VM, những tài nguyên này trông như thật: nó thấy có CPU, RAM, ổ cứng, card mạng.

**🔹 Bước 3: Guest OS cài vào VM như máy thật**

- Có thể cài Windows, Linux, FreeBSD… trên từng VM.
- Vì hypervisor mô phỏng phần cứng, nên **bất kỳ hệ điều hành nào tương thích với loại phần cứng đó** đều có thể chạy trên VM, dù khác OS so với host.
- Guest OS **không biết** nó đang chạy trên phần cứng thật hay ảo → nó nghĩ rằng nó có **CPU riêng, RAM riêng, disk riêng, card mạng riêng**.

 💡

Đa số các hệ điều hành phổ biến (Windows, Linux, BSD, Solaris, …) **đều được thiết kế để chạy trên cùng một kiến trúc CPU**, chủ yếu là **x86 (Intel/AMD)** hoặc **ARM (**ngoại trừ macOS vì Apple có thiết kế riêng nên sẽ có cách khác**)**.

👉 Nói cách khác: **OS khác nhau không cần phần cứng khác nhau, mà chỉ cần phần cứng hỗ trợ kiến trúc CPU tương thích**.

Sự “khác nhau” của OS thường nằm ở:

- Trình quản lý tiến trình, bộ nhớ, file system.
    
- Driver tương thích.
    
- Cách OS giao tiếp với phần cứng.
    
    → Nhưng miễn là phần cứng nằm trong kiến trúc mà OS hỗ trợ, OS nào cũng chạy được.

---
## Các thành phần cơ bản

- **Host (Physical Host):** máy chủ vật lý (CPU, RAM, disk, NIC).
- **Hypervisor (Virtual Machine Monitor):** phần mềm/firmware tạo và quản lý VM.
- **Guest (VM):** hệ điều hành và ứng dụng chạy trên VM được hypervisor ảo hóa.
- **Virtual devices:** vCPU, vRAM, vNIC, virtual disk.

---
## Hai loại hypervisor chính

 💡

Hypervisor

- **Hypervisor** (hay còn gọi là **Virtual Machine Monitor – VMM**) là một phần mềm/lớp trung gian giúp tạo và quản lý **máy ảo (VMs)** trên một máy chủ vật lý.
- Nó cho phép **nhiều hệ điều hành khác nhau** chạy song song trên cùng phần cứng vật lý, bằng cách **chia sẻ và mô phỏng tài nguyên** (CPU, RAM, disk, NIC). 

**Chức năng chính của Hypervisor:**

1. **Trừu tượng hóa phần cứng**: biến CPU, RAM, disk, card mạng thành tài nguyên ảo.
2. **Cách ly các VM:** VM1 không ảnh hưởng tới VM2 (nếu một VM bị crash thì VM khác vẫn chạy).
3. **Phân bổ tài nguyên**: cấp CPU/RAM cho từng VM theo cấu hình.
4. **Quản lý vòng đời VM**: tạo, chạy, tạm dừng, snapshot, xóa VM.
5. **Giao tiếp với phần cứng**: nhận lệnh từ VM và chuyển xuống hardware thật.

- **Type 1 (Bare-metal):** chạy trực tiếp trên phần cứng. Hiệu năng cao, dùng trong datacenter/cloud.
    - Ví dụ: VMware ESXi, Xen, KVM (trên Linux), Microsoft Hyper-V, AWS Nitro.

![[Pasted image 20260317155017.png]]

- **Type 2 (Hosted):** chạy trên hệ điều hành chủ rồi mới tạo VM. Thường dùng cho desktop/lab.
    - Ví dụ: VirtualBox, VMware Workstation.

![[Pasted image 20260317155028.png]]

---

## Cơ chế hoạt động của hypervisor

**🔹 (1) Virtual CPU (vCPU)**

- CPU thật chia thành nhiều **time slice (lát thời gian)**.
- Hypervisor phân bổ những lát CPU cho từng VM (giống như chia ca trực).
- Khi guest OS gọi lệnh CPU → hypervisor chuyển lệnh đó xuống CPU thật để thực thi, rồi trả kết quả lại.
- Guest OS chỉ thấy rằng: “À, mình có CPU riêng”, nhưng thực tế là nó được chia sẻ.

**🔹 (2) Virtual RAM**

- Hypervisor dùng **memory mapping**:
    - RAM thật (host) được chia thành vùng.
    - Mỗi VM nghĩ rằng nó có địa chỉ RAM riêng từ 0 → X.
    - Hypervisor ánh xạ địa chỉ RAM ảo của VM sang RAM vật lý thật.
- Nhờ đó, các VM không thể thấy hoặc xâm phạm RAM của VM khác.

**🔹 (3) Virtual Disk**

- Hypervisor tạo **file disk ảo** (VD: `.vmdk`, `.qcow2`, `.vhdx`).
- Guest OS coi file này là **ổ cứng thật**.
- Khi guest OS ghi dữ liệu vào “vDisk”, thực chất hypervisor ghi dữ liệu đó vào file lưu trên disk thật.

**🔹 (4) Virtual Network Interface (vNIC)**

- Hypervisor tạo **card mạng ảo** cho mỗi VM.
- Từ VM, nó nhìn thấy 1 card mạng y như thật.
- Hypervisor ánh xạ vNIC này vào card mạng vật lý (hoặc switch ảo).
- Nhờ đó, mỗi VM có thể có IP riêng, giao tiếp với mạng ngoài như một máy độc lập.

---

## Các loại Virtualization

**(1) Hardware Virtualization (Ảo hóa phần cứng) - Server Virtualization**

- Tạo ra nhiều **máy ảo (VMs)** trên một máy chủ vật lý.
    
- Mỗi VM có hệ điều hành riêng, tài nguyên CPU/RAM/disk riêng.
    
- Dùng **hypervisor** để mô phỏng phần cứng và quản lý.
    
- **Ví dụ:** VMware ESXi, KVM, Hyper-V.
    
    👉 Đây là loại **phổ biến nhất trong cloud IaaS**.
    

---

**(2) OS Virtualization (Ảo hóa hệ điều hành)**

- Chia sẻ **kernel của host OS** để chạy nhiều môi trường cách ly (containers), **cùng dùng chung kernel**.
    
- Không cần VM riêng biệt, nhẹ hơn nhiều so với hardware virtualization.
    
- **Ví dụ:** Docker, LXC, Podman, Kubernetes.
    
    👉 Đây là nền tảng của **containerization (PaaS, microservices)**.
    

---

**(3) Network Virtualization (Ảo hóa mạng)**

- Cho phép nhiều mạng ảo chạy trên cùng 1 physical network, mỗi mạng ảo chạy độc lập.
    
- Tách rời chức năng mạng (routing, firewall, load balancing) khỏi thiết bị phần cứng.
    
- Quản lý mạng bằng phần mềm → tạo **mạng ảo** độc lập.
    
- **Ví dụ:** VMware NSX, Cisco ACI, SDN (Software-Defined Networking), Google Cloud.
    
    👉 Giúp cloud dễ dàng chia subnet, VLAN, firewall rule cho từng khách hàng.
    
    👉 Google Cloud hỗ trợ các doanh nghiệp tạo mạng riêng, setup IP address, firewalls, private connections trong cloud bằng cách sử dụng phần mềm thay vì thiết bị vật lý. Giúp doanh nghiệp dễ dàng quản lý, thay đổi và phát triển hệ thống mạng của họ mà không cần phải mua phần cứng, tiết kiệm tiền và thời gian.
    

---

**(4) Storage Virtualization (Ảo hóa lưu trữ)**

- Gom nhiều thiết bị lưu trữ vật lý từ nhiều server khác nhau thành **pool lưu trữ ảo**.
    
- Người dùng thấy một “ổ lớn duy nhất”, dù thực tế là nhiều ổ cứng ở nhiều server khác nhau.
    
- **Ví dụ:** VMware vSAN, Ceph, Amazon EBS.
    
    👉 Quan trọng trong cloud vì cần lưu trữ linh hoạt, mở rộng dễ dàng.
    

---

**(5) Desktop Virtualization (Ảo hóa máy tính để bàn)**

- Cho phép người dùng chạy **desktop environment** từ xa trên server.
    
- Người dùng chỉ cần thin client (máy yếu) nhưng có thể truy cập desktop mạnh chạy trên cloud.
    
- **Ví dụ:** VMware Horizon, Citrix Virtual Apps and Desktops, Amazon WorkSpaces.
    
    👉 Phổ biến trong công ty lớn → nhân viên làm việc từ xa.
    

 💡 Destop = giao diện chính của hệ điều hành



---

**(6) Application Virtualization (Ảo hóa ứng dụng)**

- Cho phép ứng dụng chạy trong môi trường ảo mà không cần cài trực tiếp vào OS.
    
- Người dùng có thể chạy app mà không ảnh hưởng tới hệ thống gốc.
    
- Dữ liệu và ứng dụng được lưu trữ trên server, nhưng có thể chạy nó 1 cách cục bộ thông qua internet.
    
- **Ví dụ:** Microsoft App-V, Citrix XenApp, Microsoft Azure.
    
    👉 Thường dùng trong doanh nghiệp để dễ dàng triển khai phần mềm. Ví dụ Microsoft Azure cho phép mọi người sử dụng ứng dụng họ mà không cần cài vào máy tính riêng của mọi người → application được setup ở cloud nên mọi người có thể truy cập từ bất kỳ thiết bị nào giống như đang chạy application trên chính máy của họ, nhưng thực chất nó đang chạy trên Azure server → dễ dàng hơn, nhanh hơn, an toàn hơn cho công ty.
    

---

**(7) Data Virtualization (Ảo hóa dữ liệu)**

- Gom nhiều dữ liệu từ các nguồn khác nhau gộp lại tại 1 nơi mà không cần phải biết nơi và cách data được lưu trữ.
- Có thể truy cập từ xa thông qua các dịch vụ cloud.
- Ví dụ: Oracle, IBM…

---

## Các kỹ thuật virtualization phổ biến

- **Full virtualization:** hypervisor giả lập phần cứng, guest OS không biết mình ảo hóa.
- **Paravirtualization:** guest OS được sửa (hoặc dùng driver) để trao đổi hiệu quả hơn với hypervisor (ít overhead hơn).
- **Hardware-assisted virtualization:** CPU hỗ trợ (Intel VT-x, AMD-V) giúp tăng hiệu năng.
- **OS-level virtualization (containerization):** không tạo VM mà chia sẻ kernel, mỗi container là vùng cách ly (Docker, LXC).
- **Device virtualization:** SR-IOV, virtio — tăng hiệu năng I/O cho VM.

---
## Container vs VM — khác nhau cơ bản

|Đặc điểm|VM|Container|
|---|---|---|
|Kernel|Riêng|Chia sẻ với host|
|Cách ly|Mạnh, chạy OS khác nhau|Nhẹ hơn, cùng kernel|
|Khởi động|Vài chục giây/phút|Vài giây|
|Dùng khi|Ứng dụng cần OS riêng, bảo mật mạnh|Microservices, CI/CD, app nhẹ|

---

## Lợi ích của virtualization trong cloud

- **Consolidation:** nhiều VM chạy trên 1 server → tiết kiệm và tận dụng tối đa phần cứng.
- **Isolation:** lỗi/app không ảnh hưởng sang tenant khác.
- **Portability:** snapshot, image, cloning — dễ di chuyển môi trường.
- **Scalability & Elasticity:** scale out bằng cách tạo thêm VM/container.
- **Features for cloud:** live migration, snapshot, overcommit, auto-scaling, image marketplace.

---

## Hạn chế / rủi ro

- **Overhead:** ảo hóa gây tiêu tốn tài nguyên (nhưng hardware-assist giảm nhiều), hiệu năng thấp hơn máy vật lý (dù ngày nay đã tối ưu nhiều)..
- **Noisy neighbor:** tenant khác chiếm nhiều tài nguyên ảnh hưởng hiệu năng.
- **Complexity:** quản lý nhiều layer (hypervisor, orchestration).
- **Bề mặt tấn công:** cần cấu hình bảo mật cho hypervisor, vNIC, image, registry.

---

## Các tính năng virtualization quan trọng trong cloud

- **Snapshots & Images:** lưu trạng thái VM, tạo AMI/ảnh.
- **Live migration:** di chuyển VM giữa host mà không downtime (ví dụ vMotion).
- **Overcommit:** cho phép cấp nhiều vCPU/vRAM hơn tài nguyên vật lý để tối ưu.
- **Bare-metal instances:** cloud còn cung cấp máy thật (không ảo hóa) khi cần hiệu năng/hardware access.
- **Nested virtualization:** chạy hypervisor trong VM (dùng cho lab/K8s trên cloud).

---

## Ứng dụng thực tế

- **Cloud Provider:** AWS EC2, Azure VM, Google Compute Engine (VM).
- **Container:** Docker, Kubernetes (microservices).
- **Hybrid Cloud:** VMware vSphere + vCloud.
- **Storage ảo hóa:** Amazon S3, Google Cloud Storage.
- **Network ảo hóa:** AWS VPC, Azure VNets.

---

## Công nghệ & công cụ phổ biến

- **Hypervisors:** VMware ESXi, KVM, Xen, Hyper-V.
- **Container engines:** Docker, containerd, Podman.
- **Orchestration:** Kubernetes, OpenShift, Docker Swarm.
- **Cloud orchestration:** OpenStack, VMware vRealize.

---

# Security trong Cloud Computing

## Khái niệm

Cloud Security (bảo mật đám mây) là tập hợp các chính sách, công nghệ, kiểm soát và dịch vụ được thiết kế để bảo vệ:

- **Dữ liệu** (data at rest, in transit, in use)
    
- **Ứng dụng** (apps, APIs, workloads)
    
- **Hạ tầng** (network, storage, compute)
    
- **Người dùng và danh tính** (identity, access control)
    
    trong môi trường điện toán đám mây.
    

Mục tiêu: đảm bảo **CIA triad** (Confidentiality – Integrity – Availability).

---

## Thách thức bảo mật trong Cloud

1. **Data Breach (rò rỉ dữ liệu)**
    
    – Khi dữ liệu nhạy cảm (thông tin cá nhân, tài chính, y tế) bị truy cập trái phép.
    
2. **Data Loss (mất dữ liệu)**
    
    – Do xóa nhầm, lỗi phần cứng, lỗi cấu hình bucket (ví dụ S3 public).
    
3. **Insecure APIs**
    
    – API mở nhưng không có xác thực hoặc rate limit.
    
4. **Misconfiguration**
    
    – Lỗi cấu hình là nguyên nhân phổ biến nhất (public S3 bucket, firewall mở toàn bộ).
    
5. **Account Hijacking**
    
    – Tài khoản admin bị chiếm nhờ phishing hoặc credential stuffing.
    
6. **Insider Threats**
    
    – Nhân viên lạm dụng quyền hoặc vô tình làm lộ thông tin.
    
7. **Denial of Service (DoS/DDoS)**
    
    – Tấn công làm dịch vụ ngừng hoạt động.
    
8. **Compliance & Legal**
    
    – Tuân thủ các tiêu chuẩn (GDPR, HIPAA, ISO 27001…).
    

---

## Cloud Security Architecture

- Là **cách thiết kế và triển khai các biện pháp bảo mật** trong môi trường cloud để bảo vệ **dữ liệu, ứng dụng, hạ tầng và người dùng**.
- Nó giống như **bản thiết kế bảo mật**: định nghĩa **ai chịu trách nhiệm, công cụ nào được dùng, lớp nào cần bảo vệ**.
- Áp dụng cho **mọi loại cloud** (Public, Private, Hybrid, Multi-cloud).

**Các thành phần chính của Cloud Security Architecture:**

- **Identity and Access Management (IAM)**
    - Xác thực (Authentication) + Phân quyền (Authorization) ⇒ kiểm soát người truy cập có thể xem và không được xem cái gì, làm và không được làm cái gì.
    - MFA, RBAC (Role-based access control), Zero Trust.
- **Network Security**
    - Firewall, VPN, IDS/IPS, DDoS protection.
    - Network segmentation (VPC, subnet).
- **Data Security**
    - Mã hóa dữ liệu (encryption at rest - AES-256/in transit - TLS 1.3).
    - Key management (KMS, HSM).
    - Backup, replication, disaster recovery.
- **Application Security**
    - WAF (Web Application Firewall).
    - API security (authentication, rate limiting).
    - Secure SDLC (DevSecOps).
- **Monitoring & Logging**
    - SIEM (Security Information & Event Management).
    - Log audit (AWS CloudTrail, Azure Monitor, GCP Cloud Audit Logs).
    - Threat detection (AI/ML).
- **Compliance & Governance**
    - Chính sách nội bộ (policy).
    - Chuẩn mực & quy định (ISO 27001, GDPR, HIPAA).
    - Cloud Security Posture Management (CSPM).
- **Physical & Infrastructure Security**
    - Data center security (vật lý: camera, kiểm soát ra/vào).
    - Redundancy (đa vùng, đa khu vực).

---

## Các lớp bảo mật trong cloud

Cloud Security thường được xây dựng theo **nhiều lớp**

👉 Nếu hacker vượt qua một lớp, vẫn còn lớp tiếp theo chặn lại.

**a. Network Security**

- Firewall, IDS/IPS, DDoS Protection (AWS Shield, Cloudflare).
- Network segmentation (VPC, subnet).
- VPN, private link.

**b. Identity & Access Management (IAM)**

- Nguyên tắc **least privilege** (quyền tối thiểu).
- MFA (Multi-Factor Authentication).
- Role-based access control (RBAC).
- Identity federation (SSO, OAuth2, SAML).

**c. Data Security**

- **Encryption at rest** (AES-256, KMS).
- **Encryption in transit** (TLS 1.3).
- Tokenization, masking.
- Backup & disaster recovery.

**d. Application Security**

- Secure coding (OWASP Top 10).
- Web Application Firewall (WAF).
- API Gateway với rate limiting + auth.

**e. Endpoint Security**

- Anti-malware, EDR (Endpoint Detection & Response).
- Mobile Device Management (MDM).

**f. Monitoring & Logging**

- SIEM (Security Information & Event Management).
- Cloud-native logs (AWS CloudTrail, GCP Cloud Audit Logs).
- Threat detection (GuardDuty, Security Command Center).

**g. Compliance & Governance**

- Kiểm tra định kỳ.
- Chính sách bảo mật rõ ràng.
- Audit & chứng chỉ: ISO 27001, SOC2, HIPAA, PCI DSS.

---

## Công cụ & Dịch vụ Cloud Security phổ biến

- **AWS:** IAM, KMS, Shield, WAF, GuardDuty, Security Hub.
- **Azure:** Active Directory, Defender for Cloud, Key Vault.
- **GCP:** IAM, Cloud Armor, Security Command Center.
- **Third-party:** Palo Alto Prisma, Cloudflare, Splunk, Tenable.

---

## Mô hình Trách nhiệm chung (Shared Responsibility Model)

Trong cloud, **nhà cung cấp (CSP)** và **khách hàng** cùng chịu trách nhiệm bảo mật:

|Dịch vụ|CSP chịu trách nhiệm|Khách hàng chịu trách nhiệm|
|---|---|---|
|**IaaS** (AWS EC2, GCP Compute)|Hạ tầng vật lý, mạng, ảo hóa|Hệ điều hành, ứng dụng, dữ liệu|
|**PaaS** (AWS RDS, Heroku)|Hạ tầng, OS, middleware|Cấu hình, dữ liệu, người dùng|
|**SaaS** (Gmail, Salesforce)|Hạ tầng, OS, ứng dụng|Quản lý người dùng, dữ liệu đầu vào|

👉 Đây là điểm khác biệt lớn so với bảo mật truyền thống: ta **không kiểm soát toàn bộ stack**.

---

# So sánh Cloud Server vs Dedicated Server

|Tiêu chí|Cloud Server|Dedicated Server|
|---|---|---|
|**Hạ tầng**|Tài nguyên (CPU, RAM, Storage) được ảo hóa từ nhiều máy chủ vật lý|Máy vật lý riêng biệt chỉ dành cho người dùng, không chia sẻ với người khác|
|**Hiệu năng**|Tốt, nhưng chia sẻ hạ tầng với user khác|Cao, ổn định vì không chia sẻ|
|**Scalability**|Mở rộng nhanh (vài phút)|Mở rộng khó (thay hoặc nâng cấp phần cứng)|
|**Chi phí**|Linh hoạt, trả theo mức sử dụng|Cao, trả cố định hàng tháng/năm|
|**Khả năng sẵn sàng (HA)**|Nếu 1 server vật lý hỏng, hệ thống tự chạy sang server khác|Nếu máy hỏng → downtime|
|**Kiểm soát**|Bị giới hạn (theo CSP)|Toàn quyền quản trị|
|**Trường hợp phù hợp**|Startup, web/app cần linh hoạt|Doanh nghiệp lớn, ứng dụng yêu cầu hiệu năng cao, ổn định|
|**Ví dụ**|AWS EC2 instance, Google Cloud Compute Engine VM, Azure Virtual Machine|Thuê **Dedicated Server** tại Viettel IDC, FPT, Hostinger, OVH. Một công ty mua server vật lý Dell/HP để chạy tại Data Center riêng|

---

# Cloud Networking

## Khái niệm

- **Cloud Networking** là cách thiết kế, triển khai và quản lý mạng (network) trong môi trường điện toán đám mây.
- Thay vì xây dựng hệ thống mạng truyền thống bằng switch/router vật lý, trong cloud ta có thể tạo ra **mạng ảo (Virtual Network)** với đầy đủ tính năng: định tuyến, firewall, load balancing, VPN...
- Cloud networking đảm bảo **các dịch vụ cloud, ứng dụng, máy ảo, container** có thể giao tiếp an toàn, ổn định và hiệu quả.

---

## Thành phần chính trong Cloud Networking

**Virtual Private Cloud (VPC)**

- Mạng ảo riêng trên cloud (AWS VPC, Azure VNet, GCP VPC).
- Giúp kiểm soát IP range, subnet, routing, security group.

**Subnet**

- Chia nhỏ VPC để phân tách tài nguyên (public subnet cho web server, private subnet cho database).

**Routing**

- Route Table xác định đường đi của traffic trong VPC và ra ngoài Internet.

**Internet Gateway / NAT Gateway**

- Internet Gateway: cho phép subnet public giao tiếp Internet.
- NAT Gateway: cho phép private subnet ra Internet (nhưng không cho inbound traffic từ Internet vào).

**Security Group & Network ACL**

- Security Group: firewall cấp instance (cho phép/ chặn port).
- NACL: firewall cấp subnet.

**Load Balancer**

- Phân phối traffic đến nhiều server (EC2, VM).
- Hỗ trợ high available (chuyển qua 1 server khác khi 1 server bị hỏng) và scalability.

**VPN & Direct Connect**

- VPN: kết nối on-premises ↔ cloud qua Internet an toàn.
- Direct Connect (AWS) / ExpressRoute (Azure) / Interconnect (GCP): kết nối dedicated, băng thông cao.

**DNS & CDN**

- DNS: dịch tên miền (Route53, Cloud DNS, Azure DNS).
- CDN: cache nội dung gần người dùng (CloudFront, Azure CDN, Cloud CDN).

**Peering & Transit Gateway**

- VPC Peering: kết nối trực tiếp 2 VPC.
- Transit Gateway: kết nối nhiều VPC, on-premises dễ quản lý hơn.

---

## Kiến trúc Cloud Networking

Một kiến trúc mạng cloud điển hình thường có:

- **Public Layer**: Subnet public chứa Load Balancer, Web servers.
- **Private Layer**: Subnet private chứa Application servers, Databases.
- **Security Layer**: Firewall, WAF, IAM policies.
- **Connectivity Layer**: VPN/Direct Connect để liên kết với hạ tầng on-premises.
- **Global Layer**: CDN và DNS phân phối traffic toàn cầu.

👉 Đây là mô hình **3-tier architecture** (Web → App → DB) phổ biến trong cloud.

---

## Dịch vụ Cloud Networking phổ biến

- **AWS**: VPC, Elastic Load Balancer, Route 53, CloudFront, Direct Connect, Transit Gateway.
- **Azure**: Virtual Network, Azure Load Balancer, Application Gateway, ExpressRoute, Front Door, Azure DNS.
- **GCP**: VPC, Cloud Load Balancing, Cloud DNS, Cloud CDN, Interconnect.

---

## Thách thức trong Cloud Networking

- **Security**: đảm bảo traffic an toàn, chống DDoS, chặn truy cập trái phép.
- **Latency**: giảm độ trễ giữa các region/zones.
- **Multi-cloud networking**: quản lý khi sử dụng nhiều nhà cung cấp (AWS + Azure + GCP).
- **Compliance**: dữ liệu phải đi theo đúng quy định (ví dụ dữ liệu y tế không được ra ngoài quốc gia).

---

# Auto Scaling in Cloud Computing

## Auto Scaling là gì?

- **Autoscaling** = cơ chế tự động điều chỉnh (mở rộng/thu hẹp) số lượng tài nguyên (server instance, container, pod, VM) dựa trên **nhu cầu thực tế**.
- Khi workload tăng → cloud tự thêm tài nguyên.
- Khi workload giảm → cloud tự thu hẹp, giải phóng tài nguyên.

👉 Mục tiêu: **Đảm bảo hiệu năng ổn định** mà vẫn **tiết kiệm chi phí**.

Ví dụ: Một **e-commerce website**:

- Bình thường: 2 EC2 instances đủ phục vụ.
    
- Khi flash sale → CPU usage tăng 80%, autoscaling tạo thêm 8 instances → tổng 10 instances.
    
- Sau 1 giờ, traffic giảm, CPU usage xuống 20%, autoscaling giảm còn 2 instances.
    
    → Kết quả: **người dùng không bị giật lag**, chi phí không bị lãng phí.
    

---

## **Nguyên lý hoạt động**

Autoscaling dựa trên **monitoring** + **policies**:

1. **Monitoring**: Theo dõi các chỉ số (metrics) như CPU, RAM, network traffic, request per second…
2. **Thresholds / Policies**: Đặt ngưỡng để trigger scaling.
    - Nếu CPU > 70% trong 5 phút → scale-out (thêm instance).
    - Nếu CPU < 30% trong 10 phút → scale-in (giảm instance).
3. **Automation**: Cloud provider tự động thực hiện việc khởi tạo hoặc tắt máy.

---

## Các loại Autoscaling

1. **Vertical Scaling (Scale Up/Down)**
    - Tăng/giảm cấu hình của 1 máy (CPU, RAM, Disk).
    - Giới hạn bởi phần cứng.
    - Ví dụ: nâng từ 2 vCPU lên 8 vCPU.
2. **Horizontal Scaling (Scale Out/In)**
    - Thêm/bớt nhiều máy chủ (instances).
    - Linh hoạt hơn, phổ biến trong cloud.
    - Ví dụ: thêm 5 web server khi tải cao, giảm còn 2 server khi tải thấp.
3. **Reactive Autoscaling**
    - Phản ứng khi vượt ngưỡng (CPU cao → thêm máy).
    - Ưu điểm: tiết kiệm.
    - Nhược điểm: phản ứng có độ trễ.
4. **Proactive / Predictive Autoscaling**
    - Sử dụng **AI/ML** hoặc lịch sử để dự đoán nhu cầu.
    - Ví dụ: Black Friday → hệ thống dự đoán tăng tải trước → scale-out sẵn.
5. **Diagonal Scalability**

- Sự kết hợp giữa Vertical Scaling và Horizontal Scaling.

---

## Lợi ích của Autoscaling

- **High Availability**: luôn có đủ tài nguyên để phục vụ người dùng.
- **Cost Efficiency**: chỉ trả tiền cho tài nguyên thực sự sử dụng.
- **Fault Tolerance**: khi 1 máy hỏng, autoscaling thay thế bằng máy khác.
- **Performance Optimization**: giảm tình trạng quá tải, đảm bảo latency thấp.

---

## Thách thức & Hạn chế

- **Latency**: Scaling cần thời gian vài chục giây → vài phút (khởi tạo VM/container).
- **Over/Under-provisioning**: cấu hình ngưỡng chưa tối ưu → tốn tiền hoặc không đủ tài nguyên.
- **Ứng dụng không stateless**: Nếu app lưu session trên local → scale-out gây lỗi. Cần thiết kế **stateless app** hoặc dùng **session store (Redis, Memcached)**.
- **Phức tạp**: Phải xác định đúng metrics để scaling (CPU, request, queue length…).

---

# Cloud Bursting

**Định nghĩa:**

Cloud Bursting = chiến lược **kết hợp giữa private cloud/on-premises và public cloud**, trong đó workload bình thường chạy trên **private cloud** hoặc **datacenter tại chỗ**, nhưng khi nhu cầu tăng vượt quá khả năng xử lý → workload “tràn” sang **public cloud**.

- Giống như có **“van xả áp”**: private cloud chịu tải chính, public cloud chịu tải phụ khi cao điểm.
- Thường dùng cho các hệ thống cần tiết kiệm chi phí hạ tầng nhưng vẫn phải đảm bảo hiệu năng khi có “đỉnh tải bất thường”.
- Phù hợp cho doanh nghiệp **có sẵn hạ tầng private** nhưng không muốn đầu tư thêm nhiều server chỉ để phục vụ những lúc “cao điểm ngắn hạn”.

---

# **Automated Scaling Listener**

**Automated Scaling Listener** là một **thành phần trong hệ thống autoscaling** có nhiệm vụ:

- **Lắng nghe (listen)** các chỉ số hệ thống (metrics).
- **So sánh** với ngưỡng (threshold) được cấu hình.
- **Kích hoạt (trigger)** hành động scaling khi cần (scale-out hoặc scale-in).

**Autoscaling thường có 3 thành phần chính:**

1. **Monitor** – theo dõi liên tục các metrics.
2. **Scaling Listener** – lắng nghe dữ liệu từ Monitor, đối chiếu với chính sách scaling.
3. **Scaling Executor** – thực hiện hành động (khởi tạo/tắt VM, container).

👉 **Scaling Listener = cầu nối giữa Monitor và Executor**.

**Quy trình cơ bản:**

1. Hệ thống **Monitoring** gửi số liệu (ví dụ CPU = 85%).
2. **Scaling Listener** kiểm tra rule:
    - Rule: nếu CPU > 70% trong 5 phút → scale-out thêm 2 instances.
3. Nếu điều kiện đúng → Scaling Listener phát tín hiệu đến **Scaling Executor**.
4. Executor tạo thêm server/container để đáp ứng tải.

**Đặc điểm chính**

- **Event-driven**: chỉ kích hoạt khi có sự kiện (ngưỡng vượt/giảm).
- **Real-time**: phản ứng nhanh dựa trên metrics hiện tại.
- **Policy-based**: hoạt động theo chính sách định trước (ngưỡng, số lượng thêm/bớt).
- **Elastic**: giúp hệ thống co giãn linh hoạt.

**Ví dụ thực tế:**

**Trên AWS**

- **CloudWatch Alarms** đóng vai trò như **Scaling Listener**.
- Khi CPU của Auto Scaling Group > 80% trong 5 phút → CloudWatch Alarm kích hoạt policy → thêm EC2 instance.
- Khi CPU < 20% trong 10 phút → giảm số instance.

**Trên Kubernetes**

- **Horizontal Pod Autoscaler (HPA)** có thành phần controller (listener) theo dõi metrics (CPU, request per second).
- Khi vượt ngưỡng, nó kích hoạt scaling thêm Pod.

**Thách thức**

- **Ngưỡng chưa chuẩn**: dễ bị scaling “quá nhạy” (flapping) hoặc quá chậm.
- **Latency**: phản ứng không tức thì, cần thời gian khởi tạo VM/container.
- **Ứng dụng không stateless**: khó scale nếu app phụ thuộc nhiều vào dữ liệu cục bộ.

---

# Multi-Cloud

- **Multi-Cloud** = sử dụng **nhiều nhà cung cấp cloud** (AWS, Azure, Google Cloud, Oracle Cloud, …) cho cùng một tổ chức hoặc dự án.
- Khác với **Hybrid Cloud** (kết hợp Private Cloud + Public Cloud), Multi-Cloud thường chỉ nói đến việc dùng **nhiều Public Cloud providers** cùng lúc.

👉 Ví dụ:

- Một công ty chạy website chính trên **AWS**, phân tích dữ liệu bằng **Google Cloud BigQuery**, còn ứng dụng AI thì dùng **Azure AI Services**.

![[Pasted image 20260317155123.png]]

**Đặc điểm chính**

- **Không bị khóa bởi một nhà cung cấp (vendor lock-in)**.
- **Tận dụng điểm mạnh** riêng của từng provider.
    - AWS mạnh về dịch vụ hạ tầng (EC2, S3, VPC).
    - GCP mạnh về AI/ML, phân tích dữ liệu (BigQuery, Vertex AI).
    - Azure mạnh về tích hợp với hệ sinh thái Microsoft (Office 365, Active Directory).
- **Chiến lược phân tán rủi ro**: nếu một cloud gặp sự cố, workload có thể chuyển sang cloud khác.

⇒ Phù hợp với doanh nghiệp **lớn** có nhiều workload đa dạng (AI, database, web, phân tích dữ liệu).

---

# Fog Computing

**Khái niệm:**

- **Fog Computing** (đôi khi gọi là "fogging") là một **lớp trung gian** nằm giữa **cloud computing** và **edge devices** (thiết bị IoT, cảm biến, camera…).
- Nó mở rộng khả năng của cloud xuống gần nguồn dữ liệu hơn, giúp xử lý **cục bộ hoặc gần biên mạng** thay vì đưa tất cả dữ liệu lên cloud.

**Tại sao cần Fog Computing?**

- IoT sinh ra lượng dữ liệu khổng lồ (sensor, camera, xe tự lái…).
- Nếu tất cả dữ liệu đều gửi lên cloud:
    - **Latency cao** → không phù hợp với ứng dụng real-time.
    - **Tốn băng thông**.
    - **Chi phí xử lý lớn**.
- Fog computing giúp **lọc, xử lý sơ bộ, ra quyết định nhanh tại chỗ**, rồi mới gửi dữ liệu quan trọng lên cloud.

 💡

**Latency**

là time delay giữa request của 1 user và khi họ nhận được response từ dịch vụ cloud hoặc server. Nguyên nhân thường là do khoảng cách, hiệu suất phần cứng, … Làm ảnh hưởng trải nghiệm người dùng, hiệu suất của ứng dụng.



**Đặc điểm chính:**

- **Phân tán**: xử lý gần nguồn dữ liệu thay vì tập trung ở cloud.
- **Real-time**: giảm độ trễ (latency) nhờ xử lý cục bộ.
- **Kết hợp với cloud**: fog không thay thế cloud, mà bổ sung → cloud vẫn lưu trữ lâu dài, phân tích dữ liệu lớn.
- **Bảo mật**: dữ liệu nhạy cảm có thể xử lý ngay tại local, không cần gửi đi xa.

**Ví dụ thực tế:**

- **Xe tự lái** 🚗
    - Xe cần quyết định trong mili-giây (phanh gấp, tránh vật cản).
    - Fog node trên xe hoặc gần đó xử lý dữ liệu cảm biến ngay lập tức.
    - Dữ liệu dài hạn (hành trình, bản đồ) vẫn gửi về cloud.
- **Nhà máy thông minh (Industrial IoT)** 🏭
    - Sensor đo nhiệt độ, áp suất trong máy móc.
    - Fog node tại gateway xử lý cảnh báo tức thì khi vượt ngưỡng.
    - Dữ liệu tổng hợp theo tháng mới đưa lên cloud để phân tích xu hướng.
- **Smart City** 🌆
    - Camera giám sát giao thông → fog node phân tích hình ảnh, phát hiện ùn tắc ngay.
    - Cloud lưu trữ dữ liệu dài hạn để lập kế hoạch giao thông.

**Lợi ích:**

- **Giảm latency**: xử lý nhanh hơn cloud.
- **Tiết kiệm băng thông**: chỉ gửi dữ liệu cần thiết lên cloud.
- **Khả năng hoạt động offline**: nếu mất kết nối cloud, hệ thống vẫn xử lý cục bộ.
- **Tăng bảo mật**: dữ liệu nhạy cảm không phải gửi đi xa.

**Thách thức:**

- **Quản lý phức tạp**: nhiều fog node phân tán.
- **Bảo mật phân tán**: nhiều điểm có nguy cơ bị tấn công.
- **Chi phí đầu tư**: cần thêm thiết bị (gateway, micro data center).
- **Tiêu chuẩn hóa**: fog còn mới, chưa có chuẩn công nghiệp đồng nhất.

---

# Resource Pooling trong Cloud Computing

**Khái niệm:**

- **Resource Pooling** = tập hợp nhiều tài nguyên hạ tầng (CPU, RAM, lưu trữ, network, dịch vụ…) lại thành **một “kho tài nguyên chung” (pool)**.
- Từ kho tài nguyên này, hệ thống cloud sẽ phân bổ **động** (dynamic allocation) cho nhiều khách hàng (multi-tenant) theo nhu cầu.
- Người dùng **không biết chính xác** vị trí tài nguyên (ví dụ server ở đâu), họ chỉ quan tâm đến việc có tài nguyên để dùng không.

**Cách hoạt động:**

1. Cloud Provider gom tài nguyên vật lý thành một **pool chung**.
2. Khi người dùng yêu cầu VM/storage/network → hệ thống lấy tài nguyên từ pool để cấp phát.
3. Khi người dùng giải phóng → tài nguyên quay lại pool, sẵn sàng cấp phát cho người khác.
4. Resource Pool Manager đảm bảo **isolation (cách ly)** giữa khách hàng để tránh ảnh hưởng lẫn nhau.

**Lợi ích của Resource Pooling:**

- **Tối ưu sử dụng tài nguyên**: không để server nào nhàn rỗi quá nhiều.
- **Giảm chi phí**: khách hàng chỉ trả cho tài nguyên họ dùng, provider tận dụng tối đa hạ tầng.
- **Khả năng mở rộng**: dễ dàng mở rộng pool bằng cách thêm server.
- **Tăng tính linh hoạt**: tài nguyên có thể được phân bổ ở bất cứ datacenter nào trong pool.

---

# Load balancing trong Cloud Computing

**Định nghĩa:**

**Load Balancing (Cân bằng tải)** = kỹ thuật **phân phối lưu lượng truy cập hoặc yêu cầu từ client đến nhiều server/tài nguyên backend khác nhau** để:

- Tránh một server bị quá tải.
- Tối ưu hiệu năng hệ thống.
- Đảm bảo dịch vụ luôn sẵn sàng.

👉 Ví dụ: Một website thương mại điện tử chạy trên 5 server. Khi người dùng truy cập, load balancer sẽ phân bổ request của họ đến từng server theo thuật toán (round robin, least connections, …).

---

## Tại sao Load Balancing quan trọng trong Cloud?

1. **Tính mở rộng (Scalability):** dễ dàng thêm server mới vào hệ thống mà không gián đoạn dịch vụ.
2. **Hiệu năng (Performance):** tránh tình trạng bottleneck (nghẽn tại 1 server).
3. **Khả dụng cao (High Availability):** nếu một server bị lỗi, load balancer tự động chuyển request sang server khác.
4. **Fault Tolerance:** tăng độ tin cậy, đảm bảo người dùng không bị downtime.
5. **Tối ưu chi phí:** tài nguyên được tận dụng hợp lý, tránh lãng phí.

---

## Kiến trúc Load Balancing trong Cloud Computing

Một kiến trúc cơ bản gồm:

- **Client** → gửi request.
- **Load Balancer** → đứng ở giữa, phân bổ request.
- **Backend Server Pool** → tập hợp nhiều server ứng dụng (web, API, database replica, …).
- **Health Check** → load balancer giám sát tình trạng server, loại bỏ server lỗi khỏi pool.

---

## Các loại Load Balancer

**(1) Theo tầng OSI**

- **Layer 4 Load Balancer (Transport Layer):** phân phối dựa trên IP, TCP/UDP port.
    
    → Nhanh, nhẹ, nhưng ít thông minh.
    
    → Ví dụ: AWS NLB (Network Load Balancer).
    
- **Layer 7 Load Balancer (Application Layer):** phân phối dựa trên HTTP headers, URL, cookies.
    
    → Hỗ trợ routing thông minh (ví dụ: request `/api` đi server A, request `/image` đi server B).
    
    → Ví dụ: AWS ALB (Application Load Balancer).
    

**(2) Theo cách triển khai**

- **Hardware Load Balancer:** thiết bị vật lý chuyên dụng (F5, Citrix).
- **Software Load Balancer:** phần mềm chạy trên server (HAProxy, Nginx, Envoy).
- **Cloud-based Load Balancer:** dịch vụ sẵn có của cloud provider.
    - AWS: ELB (ALB, NLB, GLB).
    - Azure: Azure Load Balancer, Application Gateway.
    - GCP: Cloud Load Balancing (Global).

---

## **Thuật toán Load Balancing**

1. **Round Robin**: phân phối tuần tự theo vòng lặp.
2. **Weighted Round Robin**: gán trọng số cho server (server mạnh nhận nhiều request hơn).
3. **Least Connections**: gửi request đến server có ít kết nối nhất.
4. **IP Hash**: phân phối dựa trên địa chỉ IP client (giữ session consistency).
5. **Random**: chọn ngẫu nhiên.
6. **Resource-based**: dựa trên CPU, RAM, latency.

---

## Cơ chế Health Check

- Load balancer kiểm tra tình trạng server (HTTP ping, TCP handshake).
- Nếu server không phản hồi → tạm thời loại khỏi pool.
- Khi server hoạt động lại → tự động thêm vào pool.

---

## Tích hợp với Autoscaling

- Load balancer + Autoscaling Group (ASG) = kiến trúc cloud lý tưởng:
    - Khi traffic tăng → autoscaling tạo thêm server mới.
    - Load balancer tự động thêm server vào pool.
    - Khi traffic giảm → autoscaling xóa server bớt, load balancer update pool.

👉 Đây là cách **Netflix, Amazon, Google** vận hành hệ thống hàng triệu request/giây.

![[Pasted image 20260317155148.png]]

---

## Các mô hình Load Balancing trong Cloud

- **Global Load Balancing:** phân phối request giữa nhiều datacenter/region.
    
    → Dùng Anycast DNS, CDN, GSLB.
    
    → Ví dụ: Google Cloud Load Balancing (global), AWS Route 53.
    
- **Local Load Balancing:** phân phối trong cùng một datacenter hoặc VPC.
    
    → Dùng ELB, HAProxy, Nginx.
    

---

## Thách thức trong Load Balancing

- **Session Persistence:** một số ứng dụng yêu cầu client phải gắn với 1 server nhất định (sticky session).
- **Latency toàn cầu:** người dùng toàn cầu cần truy cập gần nhất → phải có Global Load Balancer.
- **Chi phí:** Load balancer cloud có thể tốn nhiều chi phí khi traffic lớn.
- **Bảo mật:** load balancer cần tích hợp SSL/TLS termination, firewall (WAF).

---

# Serverless trong Cloud Computing

**Định nghĩa:**

- **Serverless Computing** = mô hình điện toán đám mây mà lập trình viên chỉ cần viết **code** và triển khai, còn toàn bộ việc **quản lý hạ tầng (server, scaling, patching, provisioning, …)** được nhà cung cấp cloud lo.
- Nghe “serverless” không có nghĩa là **không có server**, mà là **người dùng không phải quản lý server**.

👉 Người dùng chỉ tập trung vào **logic ứng dụng**, còn server, tài nguyên tính toán, scaling, monitoring đều được tự động.

**Đặc điểm chính**

1. **No server management**: Không cần cấu hình hay quản lý VM/container.
2. **Event-driven**: Code chỉ chạy để phản hồi các sự kiện (HTTP request, file upload, message queue, cron job…) --> không có sự kiện sẽ không sử dụng tài nguyên --> tiết kiệm chi phí.
3. **Auto-scaling**: Tự động mở rộng khi có nhiều request và co lại khi không có tải.
4. **Pay-per-use**: ta chỉ trả tiền cho số lần thực thi và thời gian chạy code (thường tính bằng mili-giây).
5. **Stateless**: Mỗi lần chạy function là độc lập, không lưu trạng thái cục bộ lâu dài (trạng thái cần lưu thì dùng DB hoặc storage khác).

**Các dịch vụ Serverless phổ biến**

- **AWS Lambda**: dịch vụ serverless nổi tiếng nhất.
- **Azure Functions**: serverless của Microsoft.
- **Google Cloud Functions**: serverless của Google.
- **IBM Cloud Functions**: dựa trên Apache OpenWhisk.
- **Cloudflare Workers**: serverless chạy tại edge (gần người dùng).

**So sánh Serverless với truyền thống**

|Tiêu chí|Truyền thống (VM/Container)|Serverless|
|---|---|---|
|Quản lý server|Người dùng quản lý|Nhà cung cấp quản lý|
|Scaling|Thường thủ công hoặc auto-scaling phức tạp|Tự động, không giới hạn|
|Thanh toán|Trả cho server chạy 24/7|Chỉ trả cho số lần gọi và thời gian chạy|
|Duy trì ứng dụng|Phức tạp (patch, update, monitor)|Đơn giản, chỉ tập trung vào code|
|Use case|App backend, DB server, service cần chạy liên tục|Event-driven, API nhỏ, batch job, IoT|

**Ưu điểm:**

- **Tiết kiệm chi phí**: Không phải trả cho server, chỉ trả khi code chạy.
- **Nhanh chóng triển khai**: Viết code → deploy → chạy ngay.
- **Tự động scaling**: Không cần lo khi hàng triệu request đến cùng lúc.
- **Tập trung vào business logic**: Không tốn thời gian quản trị hạ tầng.

**Nhược điểm:**

- **Cold start**: Nếu function lâu không chạy, lần gọi đầu tiên có thể chậm.
- **Stateless**: Không phù hợp cho ứng dụng cần lưu trạng thái cục bộ.
- **Giới hạn runtime**: Có giới hạn về thời gian chạy (ví dụ AWS Lambda tối đa 15 phút).
- **Lock-in vendor**: Khó di chuyển code sang nhà cung cấp khác.
- **Debug/monitoring khó hơn**: vì code chạy ngắn, phân tán.

---
# Region & Availability zones

**Region** là một **khu vực địa lý độc lập** (geographical area) nơi cloud provider đặt **cụm data center**.

AWS triển khai hạ tầng tại các địa điểm vật lý khác nhau trên toàn cầu, gọi là Region. Mỗi Region được đặt các trung tâm dữ liệu (data center) để cung cấp dịch vụ cho khách hàng. Các Region hoạt động độc lập với nhau, và có thể lựa chọn Region phù hợp nhất khi triển khai dịch vụ AWS để giảm độ trễ, tăng khả năng chịu lỗi, hay tuân thủ các yêu cầu về dữ liệu.

📌 Mỗi Region:
- Nằm ở **một vị trí địa lý cụ thể** (quốc gia / khu vực)
- **Hoàn toàn độc lập** với Region khác
- Có **nhiều Availability Zone (AZ)** bên trong

📌 Ví dụ (AWS):
- `ap-southeast-1` → Singapore
- `us-east-1` → Bắc Virginia
- `eu-west-1` → Ireland

**🔹 Tại sao cần Region - Lựa chọn region như thế nào?**

- **Giảm độ trễ (latency)** cho người dùng
- **Tuân thủ luật dữ liệu** (data residency)
- Tuân thủ compliance (tiêu chuẩn ngành, luật pháp, v.v)
- **Cô lập sự cố quy mô lớn** (thiên tai, mất điện vùng)
- Giá cả của các dịch vụ (mỗi region sẽ có mức giá khác nhau)
- Dịch vụ cần sử dụng có ở region đó không? --> 1 số dịch vụ không available ở 1 số region.

**Availability Zone (AZ)** là **một hoặc nhiều data center vật lý** nằm trong **cùng một Region**, nhưng:

✅ Hoạt động **độc lập**  
✅ Có **nguồn điện, mạng, làm mát riêng**  
✅ Kết nối với AZ khác bằng **mạng tốc độ cao, độ trễ thấp**

Mỗi region của AWS thường có ít nhất 3 AZs

📌 Ví dụ:
- `ap-southeast-1a`
- `ap-southeast-1b`
- `ap-southeast-1c`

**🔹 AZ dùng để làm gì?**

👉 **Chống lỗi (High Availability)**

Nếu **1 AZ bị sập**:
- Các AZ khác **vẫn hoạt động**, đảm bảo High Available
- Ứng dụng không (hoặc ít) downtime

---
# Local Zone

**Local Zone** là **một phần mở rộng (extension) của một Region**, được đặt **gần khu vực người dùng cuối**, nhằm **giảm độ trễ (latency)** cho các workload nhạy cảm thời gian. 

Có thể hiểu Local Zone là một AZ mở rộng của Region, nhưng ở gần người dùng hơn. Local Zone được kết nối với Region chính bằng mạng chuyên dụng của AWS, nên phù hợp với các ứng dụng cần độ trễ siêu thấp.

Lưu ý, không phải tất cả dịch vụ AWS đều có sẵn trong Local Zone.

**QUANG TRỌNG:** chỉ thực sự bật khi có nhu cầu

📌 Local Zone:
- **Thuộc về một Region cụ thể**
- **Không phải Region**
- **Không phải Availability Zone**
- Được đặt **gần thành phố lớn / trung tâm người dùng**

**Tại sao cần Local Zone?**

👉 Vì **Region + AZ đôi khi vẫn quá xa** đối với một số ứng dụng cần latency cực thấp. Ví dụ: game online, streaming real-time, financial trading, ...

**Vị trí của Local Zone trong kiến trúc Cloud**

```
AWS Region (ap-southeast-1 - Singapore)
 ├── AZ-a
 ├── AZ-b
 ├── AZ-c
 └── Local Zone (ví dụ: gần TP.HCM / Bangkok / Jakarta)
```

📌 Local Zone **kết nối trực tiếp** với Region mẹ qua **mạng AWS riêng**, độ trễ thấp nhưng **cao hơn AZ nội bộ**.

---
# Edge Location

**Edge Location** là **điểm hiện diện (Point of Presence – PoP)** của cloud provider - một mạng lưới các điểm phân phối, đặt **rất gần người dùng cuối**, dùng để:

👉 **Phân phối nội dung (content delivery)**  
👉 **Giảm độ trễ khi truy cập tài nguyên**

📌 Edge Location **không phải data center đầy đủ**, mà là **điểm biên của mạng cloud**. Mỗi Edge Location là 1 trung tâm dữ liệu nhỏ và được quản lý bởi AWS.

Edge Location là các trung tâm dữ liệu đặt rải rác trên toàn cầu, gần với người dùng cuối hơn so với các Region và AZ chính. Mục đích để cung cấp bộ nhớ đệm (cache) để giảm độ trễ truy cập.

Khác với Region và AZ, Edge Location không cung cấp các dịch vụ AWS trực tiếp cho người dùng, mà đây là hạ tầng hỗ trợ các dịch vụ như CloudFront (Content Delivery Network của AWS), Global Accelerator (dịch vụ tăng tốc mạng), Lambda@Edge, và Route 53 (dịch vụ DNS).

**Edge Location dùng để làm gì?**

**🎯 Chức năng chính**

- **Cache** **nội dung tĩnh** (HTML, CSS, JS, ảnh, video)
- Xử lý request **nhẹ tại biên**
- Chặn tấn công sớm (DDoS, bot)

📌 Trong AWS, Edge Location gắn với:
- **CloudFront (CDN)**
- Route 53
- **AWS Shield**
- **AWS WAF**
- **Lambda@Edge / CloudFront Functions**

**Edge Location KHÔNG dùng để làm gì ❌**
❌ Chạy EC2  
❌ Chạy database  
❌ Lưu trữ dữ liệu lâu dài  
❌ Thay thế Region / AZ / Local Zone

---
# Outpost

Đây là giải pháp cho phép khách hàng chạy các dịch vụ AWS ngay tại hạ tầng on-premise của mình, cho phép tận dụng sức mạnh của AWS mà vẫn giữ dữ liệu và ứng dụng tại chỗ để đáp ứng các yêu cầu về compliance, bảo mật, hoặc độ trễ. Do đó, nó phù hợp với các ngành như y tế, tài chính, có yêu cầu nghiêm ngặt về dữ liệu. Outpost được thiết kế dưới dạng rack server được AWS cấu hình sẵn và giao trực tiếp đến khách hàng, được bảo trì, cập nhật và hỗ trợ kỹ thuật bởi AWS.

---
# Các tính chất phổ biến của hệ thống cloud

## Availability

là khả năng hệ thống hoạt động và đáp ứng yêu cầu của người dùng tại một thời điểm nhất định. Nó thường được đo lường bằng tỷ lệ phần trăm thời gian hệ thống "sống" (uptime).

Ví dụ:
- Hệ thống với uptime **99.9%** có tổng thời gian ngừng hoạt động (downtime) khoảng **8.77 giờ** mỗi năm.
- Hệ thống với uptime **99.99%** có tổng downtime chỉ khoảng **52.6 phút** mỗi năm.

---
## Durability

- là khả năng bảo tồn dữ liệu một cách an toàn trong thời gian dài.
- Nó đảm bảo rằng một khi dữ liệu đã được ghi thành công vào hệ thống lưu trữ, nó sẽ tồn tại mãi mãi (hoặc cho đến khi ta chủ động xóa nó), bất kể các sự cố phần cứng hay thiên tai xảy ra.
- Để đảm bảo dữ liệu không bao giờ mất, các nhà cung cấp Cloud và các hệ quản trị dữ liệu sử dụng các chiến thuật:
	- **Replication (Sao chép đa điểm):** Dữ liệu không chỉ nằm ở một ổ cứng. Nó được nhân bản ra ít nhất 3 thiết bị vật lý khác nhau trong cùng một Data Center, hoặc thậm chí trên nhiều Availability Zones (AZs) khác nhau.
	    
	- **Checksums:** Hệ thống liên tục kiểm tra tính toàn vẹn của dữ liệu. Nếu phát hiện một file bị lỗi (bit rot), nó sẽ tự động dùng bản sao "khỏe mạnh" ở nơi khác để ghi đè lại.
	    
	- **Backups & Snapshots:** Sao lưu dữ liệu định kỳ sang một vùng lưu trữ khác hoàn toàn độc lập (ví dụ: backup từ Database sang S3).
	    
	- **RAID:** Ở mức hạ tầng thấp hơn, các ổ đĩa cứng được ghép lại để nếu 1-2 ổ chết, dữ liệu vẫn còn nguyên.

---
## Fault Tolerance

Một hệt thống FT có khả năng tiếp tục hoạt động **bình thường** và không bị gián đoạn ngay cả khi một hoặc nhiều thành phần của nó gặp sự cố.

High Availability tập trung vào việc giảm tối đa thời gian ngừng hoạt động, trong khi FT tập trung vào việc duy trì hoạt động liên tục và đúng chức năng khi gặp sự cố.

**Cơ chế:** Dựa trên sự dư thừa (**Redundancy**)

Để hệ thống này FT, ta cần ít nhất hai máy chủ chạy song song, đồng bộ dữ liệu liên tục. Khi một máy gặp sự cố, máy còn lại sẽ tiếp tục phục vụ người dùng mà không bị gián đoạn. Hơn nữa cũng cần có cơ chế tự động phát hiện lỗi và chuyển đổi (_failover_) sang máy còn hoạt động. Càng nhiều thành phần được nhân bản, hệ thống càng có tính FT. Do đó, xây dựng hệ thống FT phức tạp và tốn kém hơn nhiều so với HA.

Để dễ hình dung, giả sử ta có một ứng dụng chạy trên **một** máy chủ. Khi máy chủ này gặp vấn đề, ta thay bằng máy chủ khác, cài đặt lại ứng dụng và khôi phục dữ liệu. Việc thay thế này, giả sử **đủ nhanh** (10 phút), hệ thống **vẫn là HA** (vì downtime chỉ là 10 phút), nhưng **không phải FT** (vì trong 10 phút đó, ứng dụng không hoạt động).

**Trải nghiệm người dùng:** Người dùng hoàn toàn không nhận ra có sự cố. Không có độ trễ, không mất dữ liệu.

**Chi phí:** Rất đắt đỏ vì ta phải trả tiền cho các tài nguyên dự phòng

---
## Disaster Recovery

Khi một thảm họa lớn xảy ra (ví dụ thiên tai, mất điện diện rộng, tấn công mạng quy mô lớn), các hệ thống dù là FT cũng rất dễ bị ảnh hưởng. DR là quy trình khôi phục hoạt động của hệ thống trong thời gian ngắn nhất. DR bao gồm cả việc lên kế hoạch **trước khi** thảm họa xảy ra, và quy trình khôi phục **sau đó**.

Công việc cần chuẩn bị bao gồm sao lưu dữ liệu định kỳ, nhân bản một hệ thống khác sẵn sàng (standby) và quy định chi tiết trình tự khôi phục dịch vụ, để khi thảm họa xảy ra, kỹ thuật viên có thể nhanh chóng thực hiện để đưa hệ thống hoạt động bình thường trở lại. Luôn luôn phải có backup, cả về dữ liệu lẫn phần cứng, lý tưởng nhất là ở các địa điểm khác nhau để tránh rủi ro tập trung.

---
## Resilience

Do AWS cung cấp hạ tầng phân tán trên nhiều Region và AZ, nên các dịch vụ AWS đều có khả năng HA và Fault Tolerance cao. Các mức độ phục hồi (resilience) của dịch vụ AWS được phân loại như sau:

- **AZ Resilience**: dịch vụ chỉ hoạt động trong một AZ duy nhất. Chỉ cần AZ này gặp sự cố, dịch vụ sẽ bị gián đoạn.
    
- **Region Resilience**: dịch vụ hoạt động trên nhiều AZ trong một Region, sao lưu và đồng bộ dữ liệu giữa các AZ. Nếu một AZ gặp sự cố, dịch vụ vẫn hoạt động bình thường nhờ các AZ khác. Cần phải có sự cố lớn trên toàn bộ Region mới ảnh hưởng đến dịch vụ.
    
- **Global Resilience**: dịch vụ hoạt động trên nhiều Region, ví dụ Route 53, IAM, v.v. Nếu một Region gặp sự cố, dịch vụ vẫn hoạt động bình thường nhờ các Region khác trên toàn cầu. Đây là mức độ phục hồi cao nhất, cần phải có một thảm hoạ quy mô toàn cầu mới có thể làm gián đoạn.

**Resilience:** là **cách hệ thống phản ứng và vượt qua sự cố**. Một hệ thống Resilience là hệ thống chấp nhận rằng lỗi _sẽ_ xảy ra và tập trung vào việc quay lại trạng thái bình thường nhanh nhất có thể.

**Cơ chế:** Tự chữa lành (Self-healing), cô lập lỗi hoặc duy trì hoạt động tối thiểu (graceful degradation).

**Mục tiêu:** Giảm thiểu tác động của lỗi và ngăn chặn lỗi lan truyền (cascading failure).

**Chi phí:** tùy thuộc vào loại resilience.

**Các kỹ thuật chính trong Resilience:**
- **Circuit Breaker:** Ngắt kết nối đến một service đang lỗi để tránh làm nghẽn toàn bộ hệ thống hoặc lan truyền.
- **Retry Logic:** Tự động thử lại các request thất bại (kèm theo _Exponential Backoff_).
- **Bulkheading:** Chia hệ thống thành các ngăn độc lập để nếu một phần cháy, các phần khác không bị ảnh hưởng.
- **Self-healing:** Tự động khởi tạo lại các Container/Pod bị lỗi (như cơ chế của Kubernetes ReplicaSet).

---
# Mô hình chia sẻ trách nhiệm

![[Pasted image 20260423092136.png]]

AWS vận hành theo mô hình chia sẻ trách nhiệm (Shared Responsibility Model) với khách hàng.

AWS chịu trách nhiệm về **bảo mật của đám mây** (Security **of** the Cloud), bao gồm địa điểm đặt trung tâm dữ liệu (Region, AZ, Edge Location), phần cứng, mạng, máy chủ vật lý cho tính toán, lưu trữ, cơ sở dữ liệu.

Lưu ý, trong hình trên, “Software” được đề cập trong trách nhiệm của AWS là phần mềm ảo hoá (hypervisor), dùng để chạy nhiều máy chủ ảo (EC2 instance) trên cùng một máy chủ vật lý, chứ không phải phần mềm ứng dụng do khách hàng triển khai trên AWS.

Mặt khác, khách hàng chịu trách nhiệm về **bảo mật trong đám mây** (Security **in** the Cloud) từ hệ điều hành trở đi, bao gồm:

- Mã hoá và đảm bảo toàn vẹn dữ liệu, cả khi lưu trữ và truyền tải.
- Cấu hình hệ điều hành, mạng và tường lửa đúng cách
- Quản lý truy cập, IAM, bảo mật ứng dụng
- Dữ liệu

