# Analytics

## Amazon Kinesis 

**Amazon Kinesis**: là tổ hợp dịch vụ xử lý dữ liệu streaming thời gian thực của AWS, bao gồm ba dịch vụ chính: Data Streams, Data Firehose và Video Streams.

**Kinesis Data Streams**:
- giúp thu thập dữ liệu streaming theo thời gian thực, có hai thành phần chính: **producer** gửi dữ liệu streaming đến một stream, và **consumer** đọc và xử lý dữ liệu từ stream đó.
- Điểm khác so với SQS: KDS dùng cho việc xử lý dữ liệu streaming thời gian thực, yêu cầu kỹ thuật sẽ cao hơn nhiều so với hàng đợi SQS dùng cho giao tiếp bất đồng bộ. KDS cho phép nhiều ứng dụng đọc dữ liệu từ cùng một stream, trong khi một hàng đợi SQS chỉ cho phép một consumer lấy và xử lý tin nhắn (Consumer nào poll trước → lấy message đó).

![[Pasted image 20260428103633.png]]

**Stream:** một kênh chứa dữ liệu streaming gửi vào từ các producer.

**Shard:** mỗi stream được chia thành một hoặc nhiều shard, mỗi shard chứa một chuỗi các bản ghi dữ liệu (data record), mỗi shard có tốc độ ghi tối đa 1 MB/s, tốc độ đọc tối đa 2 MB/s. Khi tải thay đổi, ta có thể tăng hoặc giảm số lượng shard để tối ưu khả năng xử lý và chi phí.

```ad-note
title: Ghi chú
**merge cold shard** để giảm số lượng shard hay giảm tải, và **split hot shard** để tăng số lượng shard khi cần tăng tải.

```

**Data Record:** là đơn vị dữ liệu nhỏ nhất trong KDS, bao gồm một `partition key` để xác định shard lưu trữ nó, một `sequence number` để xác định vị trí của nó trong shard, và dữ liệu thực tế, **tối đa 1 MB**.

Consumer của 1 Stream thường là 1 cụm EC2, output của cluster có thể được gửi đến các dịch vụ khác như S3, Lambda, Redshift, ... để lưu trữ hoặc xử lý tiếp.

**Kinesis Data Firehose:** 

Đây là dịch vụ serverless, fully managed, auto-scale, giúp **chuyển tiếp (forward)** dữ liệu streaming theo thời gian thực tới các dịch vụ đích như S3, Redshift, OpenSearch, hoặc các endpoint HTTP/HTTPS bên ngoài. 

Firehose **tự động gom dữ liệu (buffer/batch)** trước khi ghi vào destination như: S3, Redshift, OpenSearch, ...

Nghĩa là nó có thể đóng vai trò buffer, có thể **transformation trong quá trình streaming** 1 chút (micro-batching) và delivery sang dịch vụ khác (có thể dùng kinesis data stream làm data source).

Firehose = streaming input + batching output

Hai tham số chính:
- Buffer size (MB): Ví dụ: 5MB, 128MB → Khi đủ dung lượng → ghi dữ liệu vào destination
- Buffer interval (seconds): Ví dụ: 60s, 300s → Khi hết thời gian → ghi dữ liệu vào destination.

Người dùng cấu hình producer gửi dữ liệu đến Firehose, Firehose tự động chuyển đổi dữ liệu (nếu cần, sử dụng Lambda) rồi chuyển tiếp đến đích.

Firehose thường được sử dụng để xây dựng data lake, data warehouse, hoặc trong các ứng dụng phân tích dữ liệu thời gian thực. Hơn hết, Firehose hoàn toàn serverless, tự động mở rộng theo nhu cầu sử dụng.

![[Pasted image 20260428104603.png]]
**Kinesis Video Stream:** là ứng dụng giúp truyền dữ liệu video trực tiếp từ camera lên AWS. Dữ liệu này sau đó có thể được xem trực tiếp, hoặc đưa vào các ứng dụng AI như Amazon Rekognition hoặc AWS SageMaker để phân tích theo thời gian thực, nhận diện khuôn mặt, phát hiện đối tượng, phân tích hành vi, v.v.

![[Pasted image 20260428104746.png]]

Một ứng dụng kinh điển kết hợp KVS và Rekognition là giám sát an ninh, cảnh báo nhận diện người lạ. Dữ liệu video từ camera được truyền lên KVS, rồi tích hợp với Rekognition để nhận diện khuôn mặt, so sánh với một bộ dữ liệu khuôn mặt đã được thu thập sẵn. Đầu vào của Rekognition là các khung hình video từ KVS, nên đầu ra (là người lạ hay không, thời điểm nào) cũng là một luồng dữ liệu thời gian thực, do đó ta đưa chúng vào một Kinesis Data Stream để chờ xử lý tiếp. Một Lambda Function được dùng để xử lý dữ liệu từ KDS, rồi gửi cảnh báo đến một SNS Topic mà quản trị viên đã đăng ký nhận thông báo. SNS sẽ lo phần việc gửi thông báo qua email, SMS, hoặc các kênh khác.

---
## AWS Glue 

**AWS Glue:** 
- là dịch vụ ETL (Extract - Transform - Load) không máy chủ của AWS. ETL là quy trình thu thập dữ liệu từ nhiều nguồn (_Extract_), xử lý, biến đổi dữ liệu theo yêu cầu (_Transform_), rồi tải dữ liệu đã xử lý vào kho dữ liệu đích (_Load_), hay dùng trong các tác vụ phân tích, báo cáo, học máy, v.v.
- Không real-time streaming, là batch processing

**Các thành phần chính của Glue**:
- **Data Catalog**: lưu trữ metadata định nghĩa cấu trúc các bảng dữ liệu, các thông tin về quy trình ETL.
- **Crawler**: là các chương trình tự động quét các nguồn dữ liệu, suy luận cấu trúc dữ liệu, thu thập metadata và cập nhật vào Data Catalog.
- **Glue Job**: thành phần quan trọng nhất, là các tác vụ ETL thực tế. Người dùng định nghĩa các bước thu thập, biến đổi dữ liệu và đưa về kho chứa đích.
- **Trigger**: tác nhân khởi chạy Glue Job, có thể chạy theo nhu cầu, theo lịch trình định sẵn, hoặc dựa trên các sự kiện. Thường tích hợp với Event Bridge.

![[Pasted image 20260428105245.png]]

Thông thường quy trình làm việc với Glue như sau:
1. Định nghĩa nguồn và đích của dữ liệu trong Data Catalog.
2. Dùng Crawler để quét các kho dữ liệu nguồn, thu thập metadata và cập nhật vào Data Catalog.
3. Tạo Glue Job để định nghĩa quy trình ETL. Viết mã nguồn.
4. Tạo Trigger để khởi chạy Glue Job theo nhu cầu.
5. Giám sát và quản lý các Glue Job qua giao diện.

**Job Bookmarks**: Khi AWS Glue làm việc với S3 (data source), mặc định nó sẽ scan toàn bộ dataset. Vấn đề: Khi có dữ liệu mới vào S3 bucket, AWS Glue vẫn sẽ xử lý lại toàn bộ dữ liệu cũ (reprocessing) trong mỗi lần chạy, dẫn đến lãng phí tài nguyên, thời gian và chi phí. AWS Glue Job Bookmarks là tính năng chuyên dụng để theo dõi tiến độ xử lý dữ liệu từ nguồn như S3. Khi kích hoạt, Glue sẽ ghi nhớ vị trí cuối cùng đã xử lý (dựa trên key/path của file hoặc partition), giúp job chỉ xử lý dữ liệu mới thêm vào mà không reprocess dữ liệu cũ.

---
**Amazon EMR:** EMR là dịch vụ **managed Hadoop/Spark** cho big data phức tạp (cluster-based), **overkill** cho file nhỏ/simple processing → operational overhead cao (provision cluster, manage nodes, scale thủ công)

**Amazon Athena:**
- là một dịch vụ **Interactive Query** (truy vấn tương tác) giúp bạn phân tích dữ liệu trực tiếp trên **Amazon S3** bằng ngôn ngữ **SQL** tiêu chuẩn.
- **Serverless**
- **Pay-per-query:** Chỉ trả tiền cho lượng dữ liệu được quét bởi mỗi truy vấn ($5 cho mỗi 1TB dữ liệu được quét).
- Nó sử dụng các công cụ query engine mã nguồn mở mạnh mẽ để xử lý dữ liệu lớn, ví dụ: Presto & Trino engine.
- **Data Source**: Athena lấy dữ liệu trực tiếp từ **Amazon S3**. Nó hỗ trợ nhiều định dạng như CSV, JSON, ORC, Apache Parquet, và Avro.
- **Data Catalog:** Athena sử dụng **AWS Glue Data Catalog** để lưu trữ thông tin meta-data (schema, bảng) của dữ liệu trên S3.
- High Available and Security (TLS, SSE-S3, SSE-KMS)
- **Usecase**: Ad-hoc querying, Log analysis, Cost-effective analytics (serverless, không chạy 24/7 như Redshift)


AWS Data Exchange 
AWS Data Pipeline  
AWS Lake Formation 
Amazon Managed Streaming for Apache Kafka (Amazon MSK)
Amazon OpenSearch Service 
**Amazon QuickSight**: là BI visualization tool
**Amazon Redshift**: là data warehouse cho analytics lớn (batch ETL).

---
# Application Integration

## Amazon EventBridge 

**EventBridge:**
- AWS EventBridge là một dịch vụ dùng để quản lý và định tuyến sự kiện trong hệ thống.
- EventBridge hoạt động dựa trên kiến trúc **publish-subscribe**, trong đó event source gửi sự kiện của mình tới EventBridge. EventBridge sau đó định tuyến sự kiện tới các **event targets** đã được đăng ký.
- EventBridge cung cấp **event rules**, cho phép lọc và xử lý sự kiện theo các tiêu chí như event type, event sources, hoặc nội dung sự kiện. Ví dụ: kích hoạt các hàm Lambda để xử lý sự kiện, gửi thông báo qua email hoặc SMS, hoặc đưa sự kiện vào các workflow phức tạp hơn. 
- Với EventBridge, ta có thể xây dựng các hệ thống ứng dụng phản ứng thời gian thực, tự động và linh hoạt hơn trong môi trường đám mây AWS, giúp giảm thời gian triển khai và tăng khả năng mở rộng và module hóa của hệ thống.

![[Pasted image 20260513105134.png]]

**Event**: Một sự kiện nào đó xảy ra trong hệ thống AWS hoặc được chủ động tạo ra

**Rule**: Quy định các event và message sẽ được xử lý như thế nào nếu match rule

**Event Bus**: kênh giao tiếp để nhận và gửi event

**Schema**: Định nghĩa cấu trúc của event được gửi tới EventBridge

**Schema registry:** nơi lưu trữ những schema được detect tự động hoặc tạo bởi user

**Pipes**: một phương thức nhanh chóng để kết nối source và target. Có thể apply filter hoặc enrichment (transform) cho data

**Scheduler**: đặt lịch cho các tác vụ.

**Usecase**:
- Event bus
![[Pasted image 20260513110800.png]]

- Pipes

![[Pasted image 20260513110730.png]]
- Scheduler
![[Pasted image 20260513110843.png]]

---
## Amazon SNS 

**SNS (Simple Notification Service)**: là dịch vụ gửi thông báo trên AWS. SNS hoạt động theo mô hình **publish - subscribe**, đưa tin nhắn từ _publisher_ (dịch vụ nguồn) đến _subscriber_ (dịch vụ đích hoặc cá nhân người nhận) theo cơ chế **bất đồng bộ**.

![[Pasted image 20260428134913.png]]
Các hoạt động: _publisher_ gửi tin nhắn đến một **chủ đề** (**_topic_**), SNS sẽ phân phối tin nhắn này đến tất cả subscriber đã đăng ký chủ đề đó.

Các subscriber có thể là:
- Người nhận trực tiếp: qua tin nhắn SMS, email, hoặc thông báo trên thiết bị di động (_push notification_).
- Ứng dụng khác: qua giao thức HTTPS, hoặc các dịch vụ AWS như Lambda,SQS, Kinesis Data Firehose, ...

**Message Filtering:** cho phép đặt các filter để quyết định xem message sẽ notify tới các subscriber nào.

SNS hay được sử dụng trong kiến trúc **Fanout**, khi một tin nhắn nhắn tới một SNS Topic được chuyển tiếp đến nhiều dịch vụ khác nhau để xử lý song song (bất đồng bộ).

**SNS pricing:**
- cost cho việc gửi notification: mobile push - $0.5 per 1M notification, email - $1 per 1M notification, ...
- Data transfer: free for transfer in, transfer out --> $0.12/GB
- Chi phí cho SMS (tùy quốc gia)
- Message filter: $0.11/ GB payload data được scan

---
## Amazon SQS

**SQS (Simple Queue Service):**
- là dịch vụ hàng đợi (queue), làm trung gian trong hệ thống microservice, giúp các thành phần trong hệ thống có thể giao tiếp bất đồng bộ, giảm trực tiếp phụ thuộc lẫn nhau, từ đó giúp cô lập lỗi cục bộ và tăng khả năng mở rộng.
- Các hàng đợi được thiết kế phân tán, lưu trữ dữ liệu là các **tin nhắn** (**_message_**) trên nhiều máy chủ khác nhau, đảm bảo tính khả dụng và độ bền cao.
- Một queue có thể có nhiều consumer. Mỗi message **chỉ được 1 consumer xử lý**,  nghĩa là consumer nào poll trước → lấy message đó, sau khi xử lý xong → message bị xóa khỏi queue

Cách hoạt động của SQS: 
- Mỗi hàng đợi SQS có hai thành phần chính: **bên gửi** (**_producer_**) và **bên nhận** (**_consumer_**), theo mô hình _Publish-Subscribe_.
- Producer gửi tin nhắn đến hàng đợi, còn consumer lấy tin nhắn từ hàng đợi để xử lý --> Hai bên có thể giao tiếp bất đồng bộ, không cần biết về trạng thái của nhau, mà chỉ tương tác với hàng đợi.
- Khi một consumer lấy tin nhắn từ hàng đợi để xử lý, tin nhắn đó vẫn sẽ tồn tại trong hàng đợi, nhưng tạm thời **bị ẩn đi** trong một khoảng thời gian gọi là **visibility timeout** --> giúp tránh việc nhiều consumer xử lý cùng một tin nhắn, tiêu tốn tài nguyên và có thể gây lỗi khi có kết quả trùng lặp không mong muốn.
- Nếu consumer đó xử lý thành công, nó trực tiếp **xóa tin nhắn khỏi hàng đợi**. Ngược lại, nếu hết thời gian _visibility timeout_ mà tin nhắn chưa bị xoá, SQS sẽ coi việc xử lý thất bại, và **hiện lại tin nhắn** để các consumer khác có thể lấy và xử lý tiếp. Cơ chế này đảm bảo tin nhắn được xử lý **ít nhất một lần**.
- SQS tự động xoá các tin nhắn đã tồn tại trong hàng đợi quá lâu, dựa trên thiết lập **message retention period**, có thể từ 1 phút đến 14 ngày (mặc định 4 ngày), tránh việc hàng đợi bị đầy bởi các tin nhắn cũ không còn giá trị.

**Kiến trúc Fanout với SNS và SQS:** khi một tin nhắn nhắn tới một SNS Topic được chuyển tiếp đến nhiều dịch vụ khác nhau để xử lý song song (bất đồng bộ). SQS đóng vai trò là _consumer_ của SNS Topic, nhận tin nhắn từ SNS và lưu trữ trong hàng đợi để xử lý sau.

![[Pasted image 20260428140016.png]]
Các hoạt động của kiến trúc Fanout: giả sử có đơn hàng mới, hệ thống gửi tin nhắn đến một SNS Topic, rồi SNS chuyển tiếp tin nhắn đến các hàng đợi SQS đăng ký topic, ứng với các tác vụ thanh toán, cập nhật kho hàng, gửi xác nhận, v.v., cùng lúc. Mỗi tác vụ có thể có một hoặc nhiều đơn vị tính toán riêng (Lambda Function, EC2 Instance, Auto Scaling Group, ...) để xử lý tin nhắn từ hàng đợi tương ứng.

Lý do cần dùng SNS Topic để phân phối tin nhắn đến nhiều hàng đợi SQS, thay vì gửi trực tiếp từ producer đến từng hàng đợi SQS, là do rất nhiều dịch vụ producer nguồn **chỉ gửi một tin nhắn** ứng với mỗi sự kiện (ví dụ, khi một tệp được tải lên S3, S3 chỉ gửi **một** thông báo duy nhất về sự kiện này), nên không thể gửi trực tiếp đến nhiều hàng đợi SQS cùng lúc. Cần sử dụng SNS Topic làm trung gian, SNS sẽ sao chép tin nhắn để gửi đến tất cả đối tượng đã đăng ký (_subscribe_) Topic đó (các hàng đợi SQS).

**Các loại Queue trong SQS:**
- **Standard Queue:** là hàng đợi mặc định của SQS, với cơ chế đảm bảo consumer phải xử lý mesage **ít nhất một lần**. Băng thông gần như không giới hạn, hỗ trợ tần suất gọi các API gửi, nhận và xoá tin nhắn rất rất cao, phù hợp cho các ứng dụng cần xử lý khối lượng lớn tin nhắn. Hạn chế thứ nhất là tin nhắn bên trong **có thể trùng lặp**, vì SQS standard queue có tính chất **at-least-once delivery** (giao ít nhất một lần, có thể duplicate). Do đó, ứng dụng sử dụng hàng đợi tiêu chuẩn cần tự xây dựng cơ chế xử lý trùng lặp. Hạn chế thứ hai là thứ tự xử lý tin nhắn trong hàng đợi tiêu chuẩn **không được đảm bảo**, nghĩa là tin nhắn gửi sau có thể được xử lý trước. Đây là những trường hợp hy hữu, do băng thông rất lớn. Nếu ứng dụng yêu cầu thứ tự xử lý nghiêm ngặt, cần sử dụng hàng đợi FIFO.

- **FIFO Queue**: đảm bảo tin nhắn được xử lý **chính xác một lần** (**exactly_once delivery** --> nghĩa là không duplicate message) và **đảm bảo đúng thứ tự**. Mỗi tin nhắn chỉ được xử lý một lần duy nhất, theo đúng thứ tự. Tuy nhiên, hàng đợi FIFO có băng thông thấp hơn hàng đợi tiêu chuẩn, tối đa 300 lần gọi API mỗi giây, với mỗi API xử lý 10 tin nhắn (tần suất gửi nhận message yếu hơn standard queue).

- **Delay Queue:** cho phép trì hoãn việc gửi tin nhắn đến consumer trong một khoảng thời gian xác định, từ 0 đến 15 phút. Khi tin nhắn được gửi đến hàng đợi trễ, nó sẽ không hiển thị cho các consumer trong khoảng thời gian đó. Cần phân biệt cơ chế này với **visibility timeout** --> Visibility timeout áp dụng khi một consumer đã lấy tin nhắn từ hàng đợi để xử lý, nhằm tránh việc nhiều consumer xử lý cùng một tin nhắn. Ngược lại, hàng đợi trễ ẩn tin nhắn ngay khi được gửi đến.

- **Dead-Letter Queue**: _Dead-Letter_ là những bức thư không thể gửi đến người nhận, thường do địa chỉ nhận sai. **Dead-Letter Queue** (DLQ) là một hàng đợi đặc biệt, lưu trữ các tin nhắn không thể xử lý sau nhiều lần thử. Loại hàng đợi này hữu ích khi cần gỡ lỗi (_debug_) ứng dụng, DLQ cung cấp log chứa lý do tin nhắn được chuyển đến đó, và đương nhiên người dùng có thể phân tích nội dung từng tin nhắn để xác định nguyên nhân.

**Visibility Timeout**: là thời gian message tạm bị ẩn đi đối với các consumer trong khi message đó đang được receive bởi một consumer. Quá thời gian này nếu message chưa được xử lý xong hoặc bị xoá thì message sẽ quay trở lại queue.

Message mỗi khi được receive sẽ có một thông số **receive count** (được cộng lên +1 mỗi khi message đó được receive bởi một consumer), ta có thể dựa vào đó để setting **dead letter queue** (tự động move message đã bị xử lý quá số lần mà vẫn chưa thành công). 

Ví dụ: ta có 2 queue (normal và dead letter queue), apply dead-letter queue với receive count = 5, khi tới ngưỡng giới hạn mà message vẫn chưa được xử lý thành công và xoá khỏi queue, ta sẽ move sang một queue khác (dead-letter queue) để xử lý sau.

**Long polling wait time**: thời gian để SQS chờ trước khi return empty cho consumer trong trường hợp không có message nào trên queue.

**SQS pricing**:
- Số lượng request gửi nhận. Tính theo block 64 KB
- Dữ liệu truyền từ SQS đi ra
- Zero idle cost.

---
## Amazon SES

**SES (Simple Email Service)**: là một dịch vụ email được cung cấp bởi AWS để gửi và nhận email một cách đáng tin cậy và có hiệu suất cao

SES cung cấp các tính năng sau: 
- Gửi email: SES cho phép bạn gửi email từ ứng dụng hoặc hạ tầng đám mây của bạn thông qua giao thức SMTP (Simple Mail Transfer Protocol). 
- Quản lý danh sách người nhận: SES cho phép bạn quản lý và lưu trữ danh sách người nhận email của bạn. 
- Xác thực và bảo mật: SES cung cấp các tính năng xác thực và bảo mật nhằm đảm bảo rằng email của bạn được gửi từ nguồn đáng tin cậy và không bị làm giả mạo. Điều này bao gồm xác thực thông qua DKIM (DomainKeys Identified Mail), SPF (Sender Policy Framework) và DMARC (Domain-based Message Authentication, Reporting, and Conformance). 
- Ghi lại hoạt động: SES cung cấp các log chi tiết về hoạt động gửi email, bao gồm thông tin về người gửi, người nhận, thời gian gửi và kết quả gửi. Bạn có thể sử dụng dữ liệu này để theo dõi và phân tích hiệu suất gửi email.
- Hỗ trợ gửi email với format HTML qua `sendEmail` API hoặc templates, gửi bulk đến multiple addresses

Lưu ý rằng SES chủ yếu là dịch vụ gửi email và có giới hạn về tính năng nhận email. Nếu bạn cần chức năng đầy đủ để nhận và xử lý email, bạn có thể xem xét sử dụng dịch vụ như Amazon Simple Notification Service (SNS) hoặc Amazon WorkMail

**SES Pricing:**
- Số lương email: $0.1/1000 email 
- File đính kèm: $0.12/1GB attachment 
- Ngoài ra SES còn tính phí thêm cho các option như Dedicated IP, Virtual Deliverability Manager.

---
## AWS Step Functions

Lambda có giới hạn về thời gian thực thi (tối đa 15 phút), không phù hợp với các tác vụ dài và phức tạp. Step Function là một dịch vụ không máy chủ giúp phối hợp các dịch vụ AWS khác thành một quy trình làm việc (_workflow_), giúp xây dựng các ứng dụng phân tán, tự động hóa các quy trình, hay xây dựng luồng dữ liệu dùng cho Học Máy.

Có hai khái niệm chính trong Step Function: **quy trình** (**_workflow_**) và **trạng thái** (**_state_**).

**Workflow**

Là một chuỗi các bước xử lý được kích hoạt bằng sự kiện (_event-driven_). Mỗi bước trong quy trình được gọi là một **trạng thái** (**_state_**). Quy trình bắt đầu ở trạng thái **START** kết thúc ở **END**, ở giữa là các trạng thái trung gian thực hiện một tác vụ cụ thể. Workflow được mô tả bằng ngôn ngữ Mô tả Trạng thái (Amazon States Language), định dạng JSON.

![[Pasted image 20260425162432.png]]
**Step Function hỗ trợ hai loại workflow chính:**

- **Standard Workflow**: phù hợp cho các quy trình dài, cần kiểm soát chính xác (vì có lưu lại lịch sử thực thi). Mỗi trạng thái **chỉ được thực thi một lần**, và có thể chạy trong tối đa 1 năm. Tại thời điểm viết bài, tốc độ thực thi của Standard Workflow là 2000 lần/giây, tốc độ chuyển trạng thái 4000 lần/giây.
- **Express Workflow**: phù hợp cho các quy trình có tần suất sự kiện cao, như xử lý dữ liệu streaming. Mỗi trạng thái được thực thi **ít nhất một lần**, và thời gian chạy tối đa 5 phút. Tốc độ thực thi 100,000 lần/giây, tốc độ chuyển trạng thái gần như không giới hạn.

**State**: Mỗi trạng thái trong quy trình thực hiện một tác vụ cụ thể. Các loại trạng thái trong Step Function gồm:

- **Task**: thực thi một tác vụ, như gọi Lambda function, gửi thông báo qua SNS, v.v.
- **Choice**: thực hiện phân nhánh điều kiện, tương tự cú pháp `if` trong các ngôn ngữ lập trình.
- **Parallel**: thực thi song song nhiều trạng thái.
- **Map**: lặp qua một mảng dữ liệu, thực thi một trạng thái cho mỗi mục trong mảng.
- **Wait**: tạm dừng quy trình trong một khoảng thời gian xác định.
- **Pass**: chuyển tiếp dữ liệu từ trạng thái này sang trạng thái khác, không thực thi tác vụ nào.
- **Succeed**: dùng để ra tín hiệu thành công kết thúc quy trình, một nhánh trong trạng thái Parallel, hoặc một vòng lặp trong trạng thái Map. Thường dùng làm đầu vào cho trạng thái Choice.
- **Fail**: kết thúc quy trình và trả về lỗi.

**Ngôn ngữ Mô tả Trạng thái (Amazon States Language)**

Đây là ngôn ngữ mô tả quy trình trong Step Function, định dạng JSON. Mỗi quy trình được biểu diễn dưới dạng một đối tượng JSON với các trường chính:

- `StartAt`: tên trạng thái bắt đầu.
- `States`: chứa tất cả các trạng thái trong quy trình, mỗi trạng thái là một đối tượng con với các trường như `Type` chỉ loại trạng thái (state), `Resource` là ARN của tài nguyên được sử dụng, `Next` chỉ trạng thái tiếp theo, `End` cho biết đây có phải trạng thái kết thúc hay không, v.v.

---

Amazon AppFlow 
AWS AppSync 
Amazon MQ 

---
# AWS Cost Management

AWS Budgets 
AWS Cost and Usage Report 
AWS Cost Explorer 
Savings Plans

---
# Compute

## Amazon EC2 

**EC2 (Amazon Elastic Compute Cloud):**
- Là một dịch vụ cung cấp tài nguyên server ảo theo yêu cầu
- mỗi EC2 Instance là một máy ảo chạy trên một phần cứng vật lý (gọi là Host), dựa vào công nghệ Virtualization và được quản lý bởi Hypervisor.

**Các loại instance:**
- **General Purpose**: 
- **Compute Optimized**: tăng CPU 
- **Memory Optimized**: tăng RAM 
- **Storage Optimized**: tăng bộ nhớ ngoài và tốc độ giao tiếp I/O, 
- **Accelerated Computing**: 

| Nhóm                  | Mục đích                                                                                                                               |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| General Purpose       | Tài nguyên cân bằng (CPU, RAM, ...), dùng cho các ứng dụng phổ biến.                                                                   |
| Compute Optimized     | CPU mạnh --> cho các tác vụ tính toán nặng, batch processing.                                                                          |
| Memory Optimized      | RAM lớn --> cho các tác vụ cần nhiều Ram như in-memory database, data analysis                                                         |
| Storage Optimized     | Tăng tốc độ I/O, disk capacity cao --> dùng cho các tác vụ cần đọc/ghi bộ nhớ ngoài nhiều, cơ sở dữ liệu, kho dữ liệu                  |
| Accelerated Computing | tăng sức mạnh xử lý đồ hoạ (GPU) hoặc phần cứng chuyên dụng (FPGA), dùng cho các tác vụ học máy, xử lý đồ hoạ, mô phỏng khoa học, v.v. |
| Burstable Performance | Sử dụng tiết kiệm CPU ở mức baseline, burst CPU lên cao trong thời gian ngắn khi cần                                                   |


**Life Cycle of EC2 by default** 

![[Pasted image 20260313110113.png]]

**Storage in EC2**

Giải thích thêm ở [[Distributed Computing#Cloud Storage Solutions|đây]]

![[Pasted image 20260422100849.png]]

**Amazone EC2 instance store (block storage):**
- Mỗi instance store được chia thành nhiều volume.
- 1 ổ cứng hiệu năng cao --> Hiệu suất I/O tốt hơn EBS (IOPS rất cao lên đến hàng triệu).
- 1 EC2 instance sẽ được cấp phát 1 hoặc vài volume tùy thuộc vào loại và kích thước của instance đó.
- Sử dụng trong các trường hợp buffer / cache / scratch data / temporary content --> chủ yếu là dữ liệu tạm thời (ephemeral data), không sợ bị mất.
- Có rủi ro mất dữ liệu nếu phần cứng bị lỗi --> Ta nên thực hiện sao lưu nếu dùng loại lưu trữ này.
- Khi instance state chuyển sang Stop/Hibernate/Terminate --> dữ liệu trong instance store tương ứng với instance đó sẽ bị xóa đi.
- Chỉ có thể chỉ định instance store volume trong khi lauch 1 EC2 instance.
- **Lưu ý:** Không phải loại EC2 instance nào cũng hỗ trợ Instance Store.

**Amazon EBS (block storage):** [[#EBS]]

**Amazon EFS (File system):** [[#EFS]]

**Snapshot:**
- Do EBS volume chỉ được đặt ở một AZ, một EBS volume chỉ có khả năng phục hồi AZ Resilience --> khi AZ đó gặp sự cố thì không thể truy cập được và phải chờ AZ phục hồi lại
- ==> Ta có thể tạo snapshot rồi tạo EBS volume mới từ snapshot đó --> Còn có thể chuyển dữ liệu trong snapshot bằng cách sao chép snapshot ở bucket hiện tại sang AZ khác, Region khác rồi tạo EBS volume ở bên đó --> tăng lên thành Region Resilience và Global Resilience
- Snapshot là một bản sao lưu dữ liệu tại một thời điểm nhất định (point-in-time) của một ổ cứng EBS (Elastic Block Store).
- Nó được lưu trữ trên Amazon S3, nhưng ta sẽ không thấy nó trong các S3 bucket thông thường mà quản lý thông qua giao diện EC2/EBS.
- Snapshot có tính chất Incremental (Sao lưu lũy tiến). Nghĩa là lần đầu tiên chụp snapshot, AWS sẽ copy toàn bộ dữ liệu. Những lần sau, AWS chỉ copy những khối dữ liệu (blocks) đã thay đổi kể từ lần snapshot gần nhất. Điều này giúp tiết kiệm chi phí lưu trữ đáng kể.

![[Pasted image 20260422111227.png]]

**On-Demand Instance:**
- Tính theo giây sử dụng ec2 instance ở trạng thái running (sài nhiêu trả bấy nhiêu)
- Lựa chọn mặc định, không cần trả trước, không khuyến mãi, phù hợp với các tác vụ ngắn hạn, ec2 instance sẽ không bị gián đoạn khi sử dụng như spot instance.

**Spot instance:**
- Bản chất mỗi ec2 instance là 1 VM chạy trên 1 host vật lý, mỗi host chạy nhiều instance --> khi số lượng instance trên 1 host ít --> tài nguyên của host vẫn còn dư thừa (gọi là capacity) --> AWS khuyến khích tận dụng phần dư này bằng cơ chế Spot instance.
- Chi phí có thể giảm tới 90% so với On-Demand.
- Tuy nhiên, có hạn chế là khi tenant khác sử dụng On-Demand Instance trên cùng 1 host đó, AWS sẽ stop các Spot instance để nhường tài nguyên cho bên khác --> Spot instance có thể sẽ bị gián đoạn đột ngột.
- Phù hợp cho các tác vụ xử lý hàng loạt, cần giá rẻ, ít quan trọng
- **Spot Blocks**: Spot với cam kết thời gian cố định (1-6 giờ), ít interrupt hơn Spot thường.

**Reserved Instance:**
- Khách hàng cam kết sử dụng EC2 Instance trong thời gian dài, cụ thể là 1 năm hoặc 3 năm, AWS sẽ giảm chi phí thuê so với On-Demand Instance. Instance cũng sẽ không bị gián đoạn khi sử dụng. Loại instance này phù hợp với workload cần chạy 24/7 và cam kết sử dụng dài hạn.
- Các lựa chọn thanh toán: 
	- **Trả trước Hoàn toàn** (**All Upfront**): được giảm giá nhiều nhất
	- **Trả trước Một phần** (**Partially Upfront**)
	- **Trả sau** (**No Upfront**): được giảm giá ít nhất
- Có 2 loại Reserved Instance:
	- **Standard**: có thể thay đổi (_modify_) Instance giữa chừng nếu nhu cầu tính toán thay đổi. Ví dụ, chia nhỏ Reserved Instance, gộp hai hay nhiều Instance thành một Instance kích thước lớn hơn, hay thay đổi AZ của Instance. Instance vẫn phải cùng loại, hệ điều hành, v.v., chỉ khác kích thước và vị trí AZ. Không thể trao đổi (_exchange_) Reserved Instance thành loại khác.
	- **Convertible**: giảm giá ít hơn, nhưng hỗ trợ cả thay đổi và trao đổi Instance thành loại khác (khác cấu hình, hệ điều hành, v.v.)
- Khi đã thuê Reserved Instance, không thể huỷ bỏ giao dịch này. Người dùng trả phí cho toàn bộ thời hạn, bất kể có sử dụng hay không. 
- Reserved Instance phù hợp với các tác vụ có kế hoạch chạy trong thời gian dài (Production).

**Saving Plan:**
- Khá giống Reserved instance nhưng linh hoạt hơn: Người dùng cam kết trả một mức phí cố định hàng giờ trong thời gian dài (vẫn là 1 hoặc 3 năm), đổi lại được giảm giá so với mức phí On-Demand
- Khi sử dụng EC2 hoặc các dịch vụ tính toán khác như Fargate (_container_), Lambda (_serverless computing_), SageMaker (Học Máy). Mức phí cố định này áp dụng bất kể người dùng sử dụng loại Instance, hệ điều hành, kích thước, hay Region nào.

**Dedicated Host:**
- Thuê toàn bộ Host vật lý để chạy EC2 instance --> không cần chia sẻ phần cứng với người khác
- Phù hợp khi có yêu cầu đặc biệt về compliance, bảo mật, giấy phép: sử dụng các giấy phép phần mềm gắn trực tiếp cho socket, core, hoặc máy ảo (_BYOL - Bring Your Own License_).

**Capacity Reservation:** 
- cho phép người dùng đặt trước tài nguyên EC2 trong một AZ cụ thể, đảm bảo có thể khởi chạy Instance khi cần, đặc biệt hữu ích trong các tình huống nhu cầu tăng cao đột ngột. 
- Người dùng chỉ trả phí khi Instance đang ở trạng thái `running` hoặc `stopped`, không phải trả phí chỉ để giữ chỗ.

**AMI (Amazon Machine Image):**
- Có thể hiểu AMI là một _snapshot_ của một EC2 Instance, gồm hệ điều hành, cấu hình, các phần mềm, ứng dụng, và dữ liệu trên ổ EBS gắn kèm
- AMI cho phép nhanh chóng khởi tạo các Instance mới với cấu hình giống hệt Instance gốc (thuật ngữ gọi là AMI baking) (chỉ giống cấu hình hệ điều hành, phần mềm đã cài, không bao gồm cấu hình instance type, networking, security group, ...).
- Nên stop instance trước khi tạo AMI từ EC2 instance để đảm bảo đồng bộ 100%

**Launch Templates:**
- là một blueprint tập hợp các bước cấu hình để khởi chạy một EC2 instance. Nó bao gồm nhiều thông tin hơn là chỉ một cái AMI.
- Các thông tin cấu hình: instance type, userdata, network config (keypair, vpc),...

**user-data:** 
- một đoạn mã lệnh (shell script với Linux, PowerShell cho Windows) được cung cấp khi tạo Instance, sẽ được thực thi trong lần khởi động đầu tiên của Instance. Quá trình này gọi là bootstrapping.
- Dùng để tự động hoá việc cấu hình và cài đặt phần mềm khi khởi tạo EC2 Instance.

**meta-data**: chi tiết thông tin cấu hình của ec2 instance

**Instance Profile**: truyền 1 IAM role vào 1 EC2 instance

---
## Amazon EC2 Auto Scaling 

**Scaling**: Là việc điều chỉnh cấu hình của các tài nguyên để đáp ứng với nhu cầu workload (số request từ người dung, số lượng công việc phải xử lý,…)

Load Balancer và Auto Scaling nên đi cùng nhau

**Các loại Scaling:**
- **Scale Up/Down**: Tăng/Giảm cấu hình của resources (vd tăng CPU/Ram cho Server, database, tăng dung lượng ổ cứng,…)
- **Scale Out/In:** Tăng/giảm số lượng thành phần trong 1 cụm chức năng. (Vd add thêm server vào cụm application, add thêm node vào k8s cluster,…)

**Auto Scaling Group:** Có nhiệm vụ điều chỉnh số lượng của ec2 instance cho phù hợp với workload, mục tiêu là tiết kiệm chi phí, tự động hóa việc mở rộng và phục hồi sự cố
- **Launch Template**: ASG sử dụng Launch Template để biết được cần phải launch EC2 như thế nào khi cần scaling
- **CloudWatch**: Auto Scaling Group phải kết hợp với việc monitor các thông số của các thành phần trong hệ thống để biết được khi nào cần scaling

**Các phương pháp scaling hệ thống:**
- **No Scale:** Duy trì 1 số lượng cố định instances (nếu instance die thì tạo con mới để bổ sung, ngoài ra không làm gì cả)
- **Manually Scaling**: điều chỉnh thủ công 3 thông số min/max/desire để quyết định số lượng instance trong ASG.
- **Dynamic Scaling:** Scale tự động dựa trên việc monitor các metric thực tế:
	- **Target Tracking Scaling**: Người dùng chọn ra các metric cần theo dõi và giá trị mục tiêu (target value), AWS sẽ tự động tạo và quản lý CloudWatch Alarm để trigger scaling sao cho duy trì các metric đó ở gần giá trị mục tiêu.
	- **Step scaling**: điều chỉnh số lượng Instance dựa theo các ngưỡng xác định của metric (alarm), ví dụ: Khi `CPUUtilization` tăng tới 50%, tăng thêm 1 Instance.
	- **Simple scaling**: phương pháp cũ, ít được dùng. Tương tự như Step Scaling, Simple Scaling chỉ kích hoạt scale **khi alarm breach threshold** (ví dụ CPU >70% hoặc <30%), nhưng có apply “cool down period” --> thời gian chờ từ lúc bắt đầu scaling cho đến khi hoàn thành --> trong cool down period này dù metric có biến động vượt qua các threshold khác thì nó sẽ không làm gì cả cho đến khi hết thời gian chờ.
- **Sceduled Scaling:** Đặt lịch để tự động tăng giảm số instance theo thời gian, phù hợp với các hệ thống có workload tăng vào 1 thời điểm cố định trong ngày (ví dụ: tăng vào giờ hành chính, giảm vào ban đêm).
- **Predict Scaling**: AWS sử dụng phương pháp học máy để phân tích tải trong quá khứ, từ đó dự đoán nhu cầu trong tương lai và tự động điều chỉnh số Instance trong ASG trước khi tải tăng lên. Độ chính xác phụ thuộc vào thời gian application đã vận hành và tính ổn định của traffic đi vào hệ thống.

```ad-note
Một phương pháp hay dùng là trong các hệ thống phân tán, một nhóm EC2 Instance trong ASG đóng vai trò **consumer**, xử lý các tác vụ được đưa vào một hàng đợi SQS. Ta có thể theo dõi số lượng tác vụ trong hàng đợi qua metric **ApproximateNumberOfMessagesVisible**, và đặt mục tiêu giữ số lượng tin nhắn trong hàng đợi ở mức thấp (ví dụ: 0 hoặc 1). Khi số tin nhắn tăng lên, ASG tự động tăng số lượng Instance để xử lý nhanh hơn, và ngược lại, giảm số Instance khi hàng đợi trống.

```

![[Pasted image 20260423155052.png]]

**Hiểu rõ về 3 thông số Min, Max, Desire capacity:**
- **Min**: Sau khi số lượng instance bằng với min, ASG sẽ không terminate bớt instance vì bất cứ lý do gì.
- **Max**: Sau khi số lượng instance bằng với max, ASG sẽ không add thêm instance vì bất cứ lý do gì.
- **Desired Capacity**: Nếu không set scaling policy, ASG sẽ tự động điều chỉnh tăng/giảm số lượng instance hiện tại bằng với desired capacity. Nếu có set scaling policy, AWS tự động thay đổi giá trị desired capacity trong khoảng min đến max --> số lượng instance tự động thay đổi theo.
	- Cluster đang có 2 instances, set desire = 4 => ASG sẽ add thêm 2 instance. 
	- Cluster đang có 4 instances, set desire = 3 => ASG sẽ terminate bớt 1 instance

---
## AWS Elastic Beanstalk 

**Elastic Beanstalk:**
- là một dịch vụ AWS được sử dụng để triển khai, quản lý và mở rộng web app, web service một cách dễ dàng trên môi trường AWS.
- Elastic Beanstalk cung cấp một nền tảng quản lý tự động cho việc triển khai ứng dụng và điều chỉnh các tài nguyên cần thiết như Server, Network, Database và các dịch vụ liên quan khác.
- Elastic Beanstalk đóng vai trò như một PaaS nơi ta tập trung vào việc phát triển ứng dụng còn AWS sẽ phụ trách phần hạ tầng và deployment. 
- Nó hỗ trợ nhiều ngôn ngữ lập trình và framework phổ biến như Java, .NET, PHP, Node.js, Python và Ruby.
- Để triển khai ứng dụng, chỉ cần đóng gói mã nguồn của mình và tải lên Elastic Beanstalk. Dịch vụ sẽ tự động xây dựng và cấu hình môi trường chạy ứng dụng dựa trên các yêu cầu và tùy chọn. Nó cũng tự động quản lý việc scaling tài nguyên dựa trên tải lượng và yêu cầu của ứng dụng.

![[Pasted image 20260513111835.png]]

**Tính năng:**
- Tự động tạo ra môi trường và các tài nguyên liên quan. 
- Cung cấp khả năng auto scaling 
- Monitoring thông qua giao diện thân thiện giúp bạn theo dõi được tình trạng của app cũng như môi trường. 
- Hỗ trợ nhiều platform: Java, .NET, Node.js, PHP, Ruby, Python, Go, and Docker. 
- Đa dạng hình thức deploy vd Console, CLI, VS Code, Eclipse... Hỗ trợ deployment policies vd rolling, blue-green... 
- Tự động update platform version khi cần thiết.

**Nhược điểm:**
- Giới hạn tùy chỉnh: nó thể hạn chế đối với những ứng dụng phức tạp đòi hỏi sự tùy chỉnh cao hơn. Nếu ta có nhu cầu tùy chỉnh chi tiết hơn, có thể cần sử dụng các dịch vụ khác của AWS như EC2, ECS, EKS.
- Giới hạn của mô hình phân phối: Elastic Beanstalk dựa trên mô hình phân phối dựa trên máy ảo EC2, điều này có thể gây ra một số hạn chế trong việc mở rộng và quản lý tài nguyên trong một số tình huống đặc biệt. Đối với các ứng dụng đòi hỏi mô hình phân phối linh hoạt hơn, có thể cần sử dụng service khác.

**Usecase**:
- Hệ thống có backend đơn giản
- Team muốn đơn giản hóa quy trình deploy hoặc chưa có nhiều kinh nghiệm với AWS (Elastic Beanstalk sẽ tự động cấu hình auto scaling, load balancing, ...)
- Hệ thống monolithic
- Không phù hợp với backend phức tạp (microservice), hoặc có nhu cầu customize nhiều.

**Pricing**: Không tính phí cho Elastic Beanstalk, nhưng sẽ tính phí cho các tài nguyên được Elastic Beanstalk tạo ra, ví dụ: EC2, ALB, Database, ...

---

AWS Batch 
AWS Outposts 
AWS Serverless Application Repository 
VMware Cloud on AWS 
AWS Wavelength

---
# Containers

## Amazon ECR

Elastic Container Registry (ECR) là một dịch vụ của AWS cung cấp khả năng quản lý và lưu trữ các Docker Image. Mỗi tài khoản AWS có 1 **public** và 1 **private** **registry**. Public registry cho phép đọc không cần xác thực (ghi cần xác thực), còn private registry yêu cầu xác thực cho cả đọc và ghi.

- Registry: đơn vị quản lý của ECR (giống một repository). Thông thường một Registry sẽ chỉ lưu image của một ứng dụng. 
- Image: Tương tự Docker Image. Các Image trên Registry cần đánh tag để quản lý.

---
## Amazon ECS

**Elastic Container Service (ECS):** là một dịch vụ quản lý container đám mây do Amazon Web Services (AWS) cung cấp. Nó cho phép bạn chạy và quản lý các ứng dụng container trên nền tảng AWS một cách dễ dàng và linh hoạt.

**Tính năng của ECS:**
- Tích hợp với công cụ container (docker), cho phép chạy các container Docker trực tiếp trên nền tảng AWS.
- Auto-scaling linh hoạt dựa trên nhu cầu của workflow
- Tích hợp với các dịch vụ của AWS khác: ELB, ECR, IAM, CloudWatch, ...
- ECS hỗ trợ hai kiểu triển khai: **EC2-Base** (sử dụng EC2 Instance để host container) và **Fargate-Based** (**serverless**, tự động mở rộng theo tải).

**ECS Cluster**: Đơn vị lớn nhất của ECS, có nhiệm vụ quản lý và phân phối tài nguyên cần thiết (EC2, Fargate) cho các tác vụ container trên ECS để chạy ứng dụng.

**Task**: Một đơn vị được cấp phát tài nguyên (CPU,RAM), một instance đang chạy chứa container. Một task có thể chứa 1 hoặc nhiều container. 

**Task Definition**: chỉ dẫn để ECS biết phải tạo một Task như thế nào. Định nghĩa cách thức chạy container, bao gồm:
- CPU và Memory
- **Execution Role:** ECS cần Role này để thay người dùng thực thi các tác vụ liên quan đến container, như pull Docker Image từ ECR, ghi log vào CloudWatch Logs, v.v.
- **Task Role:** chỉ định quyền hạn dành cho ứng dụng bên trong container, được phép truy cập vào đâu (ví dụ, S3, DynamoDB, v.v.).
- **ContainerDefinitions**: cấu hình cho container sẽ chạy trong tác vụ, gồm tên, **Image**, cổng, nơi ghi log và health check.

**Service**: Người dùng có thể tự chạy Task đơn lẻ, tuy nhiên để đảm bảo tính sẵn sàng nên tạo Service. Service là một nhóm các Task có chung nhiệm vụ được expose ra bên ngoài hoặc nội bộ cluster. Service đảm bảo số lượng Task đang chạy luôn đạt **desired state**, tự động tạo lại Task nếu có lỗi, và tích hợp load balancer để phân phối traffic.

**Container**: tương tự Docker Container, một runable image. 

**Image:** dùng để tạo ra container, lưu trữ image trong các registry (ví dụ: Docker Hub, AWS ECR)

**ECS Connect Service**: Cung cấp cơ chế service-to-service communication 

**EC2-Based:** 

Với chế độ này, container được chạy trên EC2 Instance. Người dùng tự quản lý, lựa chọn cấu hình, cài đặt ECS Agent.

Khi tạo ECS Cluster ở chế độ này, `CapacityProvider` thường sẽ là một Auto Scaling Group. Thông số của ASG này được cấu hình theo Service, `DesiredCapacity` của ASG sẽ bằng `DesiredCount` của Service. ECS Task sẽ được triển khai trên các EC2 Instance trong ASG này.

![[Pasted image 20260513163621.png]]

Cách triển khai này phù hợp khi cần kiểm soát môi trường chạy container, hoặc khi có sẵn hạ tầng EC2 và muốn tận dụng để tối ưu chi phí, như khi muốn tận dụng Spot Instance hoặc Reserved Instance.

**Fargate-Based:**

Triển khai trên EC2 đòi hỏi người dùng phải quản lý hạ tầng, như cập nhật hệ điều hành, phần mềm, vá lỗi bảo mật, và đảm bảo tính sẵn sàng. Nếu chỉ muốn tập trung vào phát triển ứng dụng, có thể dùng Fargate.

Đây là một dịch vụ **serverless** cho container, tự động mở rộng theo tải, tính phí dựa trên tài nguyên sử dụng, cơ chế tương tự như Lambda. Người dùng chỉ cần cung cấp Docker Image và các cấu hình Task, Service.

![[Pasted image 20260513163912.png]]

Nên dùng Fargate khi muốn đơn giản hóa việc quản lý hạ tầng, hoặc khi ứng dụng thường có tải đột ngột (**burst workload**), cần tự động mở rộng nhanh chóng. Tất nhiên, chi phí thường cao hơn so với EC2-Based.

---
## Amazon EKS

**Amazon Elastic Kubernetes Service (EKS)**: 
- là một dịch vụ quản lý Kubernetes được cung cấp bởi AWS. 
- **Quản lý Kubernetes**: EKS tự động xử lý các tác vụ như cài đặt, cập nhật, và quản lý các master node.
- Tích hợp với các dịch vụ AWS khác như Load Balancer, Fargate, ECR, S3
- **Security & Compliance**: EKS hỗ trợ các tính năng bảo mật và tuân thủ của AWS như IAM, VPC, và Audit logging.
- **Scalability**: EKS hỗ trợ các tính năng mở rộng của Kubernetes như Horizontal Pod Autoscaler và Cluster Autoscaler
- Master Node của cluster sẽ do AWS quản lý.
- Instance có thể do AWS manage hoặc sử dụng custom AMI (self mamaged)
- EKS có thể kết hợp với Fargate đểrun task.
- Các instance trong EKS cũng có các purchase optionsnhư Reserved instance, On-Demand, Spot-instance

**Costs**:
- Phí dịch vụ EKS (Master node): Tính phí theo giờ & không phụ thuộc vào kích thước cluster.
- Chi phí cho các resources: Bao gồm các dịch vụ như EC2 Instance, EBS/EFS (cho lưu trữ), Fargate,..
- Data transfer out: dữ liệu từ EKS cluster đến internet hoặc dịch vụ AWS khác.
- Dịch vụ bổ sung, ví dụ Monitoring

**LoadBalancer trong EKS**: EKS hỗ trợ 2 loại loadbalancer chính là NLB và ALB

**Storage trong EKS:** EKS hỗ trợ các loại storage sau: EBS, EFS, FSx, ...

**Autoscaling cho EKS:** Có 2 phương pháp chính thường sử dụng để implement Autoscaling cho EKS CLuster 
- **Cluster Autoscaler**: Dựa trên cơ chế hoạt động của Autoscaling Group 
- Sử dụng tool của bên thử ba vd: Karpenter

**Security for EKS:**
- **IAM Role và Policy**: được gán cho EKS cluster, Node hoặc pod
- **Secret Manager**: lưu các thông tin quan trọng và nhạy cảm
- **Pod Security Policy**: Là các cluster level quản lý các quyền tạo và update các pod
- **Role Based Access Control**: Cơ chế quản lý ai có thể làm gì trên Cluster, Có 2 loại role chính là: Role và Cluster Role.
	- Cluster Role cấp quyền cho các đối tượng thuộc cấp độ cluster và không giới hạn namespace vd Node, Persistent volume. 
	- RoleBinding & ClusterRoleBinding dùng để gán user với các role tương ứng.

---

Amazon ECS Anywhere 
Amazon EKS Anywhere 
Amazon EKS Distro 

---
# Database

## Amazon Aurora

**Aurora**
- Aurora là công nghệ database độc quyền của AWS
- hỗ trợ 2 loại engine: MySQL và PostgreSQL
- Có 2 hình thức triển khai: Provisioned DB Cluster và Serverless
- Hiệu năng tốt hơn so với RDS instance cùng cấu hình
- Hỗ trợ backtracking
- Tự động quản lý write endpoint và read endpoint

**Kiến trúc 1 Provisioned Aurora DB Cluster bao gồm**:
- Một **Primary Instance** hỗ trợ cả đọc và ghi dữ liệu.
- Tối đa 15 **Aurora Replica** chỉ hỗ trợ đọc dữ liệu, giúp tăng khả năng chịu tải đọc và tính khả dụng.
- Khi Primary Instance gặp sự cố, Aurora **tự động thăng cấp (auto-promote)** một trong các Replica thành Primary Instance mới.
- Một ổ lưu trữ chung của cụm (**Cluster Volume**), chia sẻ dữ liệu giữa Primary Instance và Replica, lưu trữ và sao lưu trên 3 AZ trong một Region. Dung lượng lưu trữ tự động tăng thêm khi dữ liệu cần lưu trữ tăng. Ổ cứng lưu trữ sử dụng là SSD, IOPScao, độ trễ thấp.
- **Khác biệt với RDS**: Aurora Replica tăng cường cả **tính khả dụng** (tự động chuyển đổi dự phòng) và **khả năng chịu tải đọc**. Trong khi Read Replica của RDS chủ yếu tăng khả năng chịu tải đọc, tính khả dụng kém hơn do yêu cầu chuyển đổi dự phòng thủ công (user phải tự promote read replica), cần sử dụng thêm cấu hình Multi-AZ nếu muốn tự động.
![[Pasted image 20260424162327.png]]

**Aurora Endpoint**:
- **Cluster Endpoint:** đây là endpoint chính của cluster, kết nối đến Primary Instance, hỗ trợ cả đọc và ghi.
- **Reader Endpoint**: kết nối đến các Replica, chỉ hỗ trợ đọc dữ liệu, dùng cho các tác vụ truy vấn. Aurora **tự động phân phối tải đọc** (_load balancing_) giữa các Replica để tối ưu hiệu năng. Reader Endpoint rất hữu ích khi ứng dụng nặng thao tác đọc, hoặc cần chạy nhiều truy vấn phân tích, báo cáo nội bộ.
- **Instance Endpoint**: mỗi Instance (Primary hoặc Replica) đều có endpoint riêng, thường chỉ dùng khi cần kết nối trực tiếp để **kiểm tra trạng thái, gỡ lỗi, bảo trì.**
- **Custom Endpoint**: người dùng có thể tạo endpoint tuỳ chỉnh, gồm một nhóm các Instance tuỳ ý. Cách này hỗ trợ phân phối tải đọc theo nhu cầu riêng, ví dụ như nhóm các Replica ở một AZ cụ thể, hoặc có cấu hình cao. 

**Giống RDS, Aurora cũng cung cấp hai phương thức sao lưu:**
- **Sao lưu tự động** (**Automated Backup**): sao lưu toàn bộ Cluster Volume với retention period từ 1 đến 35 ngày. Việc sao lưu không ảnh hưởng đến hiệu năng. Khi cần phục hồi, có thể khôi phục toàn bộ Cluster về một thời điểm cụ thể trong retention period, tạo ra một Cluster mới. Nếu muốn khôi phục về thời điểm ngoài retention period, phải sử dụng snapshot thủ công, vì các bản sao lưu tự động chỉ được giữ trong khoảng thời gian đó.
- **Snapshot thủ công** (**Manual Snapshot**): người dùng có thể tự tạo snapshot của Aurora Cluster bất cứ lúc nào. Snapshot được tạo theo cơ chế tăng dần, tức chỉ snapshot đầu tiên là đầy đủ, các snapshot sau lưu các thay đổi so với snapshot trước đó, để tiết kiệm dung lượng lưu trữ. Snapshot thủ công sẽ được giữ cho đến khi người dùng xóa nó, không bị mất khi xoá Cluster.

Ngoài ra, Aurora hỗ trợ **nhân bản** (_**database cluster cloning**_) một cluster đang chạy thành một cluster mới, thay vì phải phục hồi từ bản sao lưu hoặc snapshot. Aurora sử dụng cơ chế copy-on-write để nhân bản. Khi nhân bản, cluster mới sẽ chia sẻ cùng dữ liệu vật lý với cluster gốc, chỉ khi có thay đổi mới ghi dữ liệu mới. Cách này giúp tiết kiệm thời gian và dung lượng lưu trữ so với việc phục hồi từ snapshot. Tính năng này hữu ích để **tạo môi trường thử nghiệm (staging)** nhanh từ dữ liệu thực tế mà không lo ảnh hưởng performance của cluster hoặc user experience và không lo ảnh hưởng dữ liệu gốc.

**Backtracking:**
- thay vì dùng backup hoặc snapshot, Aurora hỗ trợ tính năng Backtracking, cho phép trực tiếp đưa trạng thái của cluster về một thời điểm trong vòng 72 giờ gần nhất mà không cần tạo cluster mới.
- Tính năng này rất hữu ích khi cần khôi phục dữ liệu sau các thao tác ghi nhầm hoặc lỗi ứng dụng, nhanh hơn nhiều (vài phút) so với việc phục hồi từ sao lưu hoặc snapshot (có thể tốn hàng giờ)
- Tính năng này muốn dùng phải được bật khi tạo cluster, không thể bật cho cluster đang chạy.
- Không thể quay lui một cluster nhân bản (clone) về thời điểm trước khi nó được tạo ra, phải thực hiện ở cluster gốc.
- Khi thực hiện quay lui, các kết nối đến cluster sẽ bị gián đoạn. Trong quá trình quay lui, Aurora tạm dừng CSDL, ngắt kết nối, và loại bỏ các thao tác dữ liệu chưa được hoàn thành (_uncommitted transaction_).

**Aurora Serverless**:
- Không cần cấp phát và quản lý cluster cụ thể nào, chỉ cần chỉ định cấu hình về dung lượng tính toán và bộ nhớ cần thiết.
- Aurora Serverless tự động bật, tắt, điều chỉnh tài nguyên dựa trên tải thực tế của ứng dụng.
- Thay vì điều chỉnh cấu hình của DB instance, người dùng sẽ điều chỉnh ACU
- Mỗi ACU tương đương với 2 GiB RAM và lượng CPU, mạng tương ứng. Khi tạo một cluster Aurora Serverless, người dùng chỉ định số ACU tối thiểu (ít nhất là 0.5 ACU) và tối đa (128 hoặc 256 ACU tuỳ DB Engine) mà cluster có thể sử dụng. Aurora Serverless tự động điều chỉnh số ACU để đáp ứng nhu cầu tải trong phạm vi đã định.

**Khi nào nên dùng Aurora Serverless?**
- Ứng dụng có lưu lượng truy cập không ổn định, biến động lớn theo thời gian, có thể cao đột biến trong một thời gian ngắn, sau đó giảm mạnh hoặc không có truy cập. Ngược lại, nếu ứng dụng có lưu lượng truy cập ổn định, liên tục, thì nên dùng Aurora Cluster, chi phí sẽ thấp hơn.
- Làm CSDL cho việc kiểm thử hoặc phát triển, khi không cần cluster hoạt động liên tục, chỉ cần trả phí khi sử dụng.

**Aurora Global Database**:
Mặc định, mỗi Aurora Cluster (cả cấp phát và serverless) chỉ hoạt động trong một Region duy nhất. Nếu cần khả năng phục hồi cao hơn, hoặc muốn giảm độ trễ truy cập trong trường hợp ứng dụng có quy mô toàn cầu, có thể sử dụng Aurora Global Database. Tính năng này cho phép tạo các tối đa 10 cluster phụ (_secondary cluster_) ở các Region khác, tự động đồng bộ dữ liệu với cluster chính qua mạng toàn cầu của AWS với độ trễ thấp (dưới 1 giây).

Chỉ có Primary Instance trong cluster chính mới hỗ trợ đọc và ghi dữ liệu, các cluster phụ chỉ hỗ trợ đọc dữ liệu qua Replica (tối đa 15 Replica trên cluster chính và 16 Replica trên cluster phụ).

Khi cluster chính gặp sự cố, có thể thăng cấp một trong các cluster phụ thành cluster chính mới để tiếp tục hoạt động. Chỉ số RPO thường chỉ tính bằng giây, mất mát một lượng nhỏ dữ liệu.

![[Pasted image 20260424163909.png]]

---
## Amazon DynamoDB 

**DynamoDB**: 
- DynamoDB là CSDL NoSQL, thuộc loại **Key-Value Store**.
- DynamoDB là dịch vụ **serverless**, người dùng không cần quan tâm đến việc quản lý máy chủ, mở rộng quy mô, hay bảo trì, tối ưu chi phí.
- Mạnh về các dữ liệu phi cấu trúc, linh hoạt, tối ưu cho xử lý query tốc độ cao, mạnh về khả năng mở rộng theo chiều ngang.

Mỗi **bản ghi** (**_item_**) trong DynamoDB gồm một Khoá Chính (**Primary Key**) và tập hợp các **thuộc tính** (**_attribute_**) khác. Trong đó khóa chính thường được dùng để truy xuất giá trị của bản ghi. Các thuộc tính (attribute) không cần tuân theo một cấu trúc dữ liệu cố định nào. 

**Bảng** (**_table_**) là đơn vị quản lý cao nhất quản lý và tập hợp các bản ghi. Mỗi bảng chỉ tồn tại và là duy nhất trong 1 region.

**Primary Key:** chia làm 2 loại
- **Simple Primary key**: chỉ bao gồm Partition Key, một thuộc tính duy nhất làm khoá chính:
	- Partition Key nên là duy nhất (dù không bị lỗi nếu có nhiều item cùng partiiton key) 
	- DynamoDB lưu trữ và truy xuất dữ liệu dựa trên giá trị của Partition Key.
	- Ghi dữ liệu --> Đưa giá trị Partition Key vào hàm băm --> xác định phân vùng (partition) trên ổ cứng mà bản ghi sẽ được lưu.
	- Đọc dữ liệu --> Đưa giá trị Partition Key vào hàm băm --> xác định phân vùng chứa bản ghi, rồi truy xuất bản ghi từ phân vùng đó.
	- Lý do dùng hàm băm: giúp việc truy vấn dữ liệu nhanh hơn rất nhiều bằng cách **ngay lập tức** xác định phân vùng chứa bản ghi bằng mã băm.
- **Composite Primary Key**: bao gồm 2 thuộc tính, 1 là **Partition Key** và 1 là **Sort Key**.
	- Các item có thể trùng partition key nhưng nên khác Sort key (dù không bị lỗi nếu các item có cặp partition key và sort key trùng nhau)
	- Partition Key vẫn được đưa vào hàm băm để xác định phân vùng.
	- Các bản ghi có cùng Partition Key (gọi là _item collection_) thường sẽ được đặt gần nhau và sắp xếp theo thứ tự tăng dần của Sort Key.
	- Ghi dữ liệu --> Đưa giá trị Partition Key vào hàm băm --> xác định phân vùng (partition), rồi sắp xếp và lưu bản ghi vào phân vùng đó.
	- Đọc dữ liệu, nếu cung cấp đủ giá trị của khoá chính (cả Partition Key và Sort Key), DynamoDB sẽ truy xuất trực tiếp bản ghi đó. Nếu chỉ cung cấp giá trị của Partition Key, tất cả bản ghi có cùng Partition Key sẽ được trả về.

![[Pasted image 20260424182501.png]]

**Lưu ý khi Thiết kế Partition Key:**
Việc chọn Partition Key là quyết định quan trọng nhất khi thiết kế DynamoDB, ảnh hưởng trực tiếp đến khả năng mở rộng (scalability), hiệu suất và chi phí của hệ thống. Một số lưu ý khi thiết kế Partition Key:

- **Quan trọng nhất**, chọn thuộc tính có độ phân tán cao (**high cardinality**): có càng nhiều giá trị khác nhau càng tốt. Vì DynamoDB sử dụng hàm băm cho Partition Key để phân bổ dữ liệu vào các phân vùng vật lý, nên nếu Partition Key càng đa dạng, dữ liệu càng được chia đều, tránh việc một phân vùng bị quá tải (_hot partition_). Ví dụ, nên chọn `UserId`, `OrderId`, `Email`, thay vì `Gender` hay `Country`, vì các giá trị này thường có số lượng hạn chế.
    
- Chọn thuộc tính hay dùng để truy vấn: vì bắt buộc phải cung cấp Partition Key khi truy vấn, nên tốt nhất nên chọn thuộc tính thường xuyên cần dùng để truy vấn.
    
- _Write Sharding_: nếu không thể chọn được thuộc tính có độ phân tán cao, có thể áp dụng kỹ thuật _write sharding_, tức **thêm một phần ngẫu nhiên** vào giá trị của Partition Key để tăng độ phân tán. Việc này giúp phân bổ dữ liệu đều hơn, nhưng việc truy vấn sẽ phức tạp hơn.

**Consistency Model của DynamoDB**:
- Một khái niệm quan trọng trong các hệ thống CSDL phân tán.
- Các máy chủ được phân phối trên nhiều vùng địa lý, người dùng thường sẽ đọc/ghi dữ liệu trên các máy chủ khác nhau, nên có thể xảy ra tình trạng dữ liệu không đồng bộ.
- Mô hình nhất quán là quy tắc xác định khi nào sự thay đổi dữ liệu ở một máy chủ sẽ được phản ánh ở các máy chủ khác.
- Đây là 1 chủ đề rất rộng, muốn tìm hiểu thêm thì tra cứu từ khóa `CAP Theorem`
- Ta chỉ cần biết rằng, DynamoDB cung cấp hai loại nhất quán:
	- **Eventually Consistent Read** (mặc định): tức có **xác suất** trả về dữ liệu cũ (do mới được ghi vào một máy chủ, và chưa kịp đồng bộ sang các máy khác), nhưng sau một khoảng thời gian ngắn, dữ liệu trên các máy chủ sẽ được đồng bộ nhất quán, và chi phí đọc theo chế độ này rẻ hơn một nửa
	- **Strongly Consistent Read**: tức dữ liệu luôn là mới nhất, cập nhật nhất. Tất nhiên, chi phí đọc theo chế độ này sẽ cao hơn, và độ trễ có thể cao hơn một chút. Người dùng chọn chế độ này bằng cách thêm tham số `--consistent-read` vào các lệnh đọc như `get-item` hoặc `query`.

![[Pasted image 20260424183703.png]]

**DynamoDB Pricing:** 
- DynamoDB tính phí dựa trên số lượng **Read Capacity Unit (RCU)** sử dụng khi đọc và **Write Capacity Unit (WCU)** sử dụng khi ghi.
- **On-demand Capacity mode:** DynamoDB sẽ tự động scale WCU, RCU dựa trên traffic thực tế. Có thể set maximum RCU và WCU. Người dùng không cần tính toán và dự đoán trước capacity, phù hợp với workload không ổn định (tăng/giảm liên tục)
- **Provisioned Capacity mode:** Người dùng cần cấu hình trước WCU, RCU cho từng bảng hoặc index và DynamoDB chỉ xử lý scaling trong giới hạn đã cung cấp. Sử dụng cho những traffic ổn định, predictable. Nhưng nếu set thấp → bị **throttling (bị từ chối request)**, nếu set cao → **lãng phí tiền**, bên cạnh đó cần phải theo dõi và tuning.

**Read Capacity Unit (WCU):** 1 RCU đại diện cho:
- **2 lần Read Request/s** theo chế độ **Eventually Consistent Read** với mỗi **4 KB** dữ liệu. Công thức tính RCU: `RCU = Number of Reads per Second * [Item size (KB)/4]`
- **1 lần Read Request/s** theo chế độ **Strongly Consistent Read** với mỗi **4 KB** dữ liệu. Công thức tính RCU: `RCU = 1/2 * Number of Reads per Second * [Item size (KB)/4]`
- Nếu sử dụng **Eventually Consistent Read**, chỉ cần một nửa RCU so với Strongly Consistent Read (chi phí rẻ hơn một nửa), như đã đề cập ở phần trước

**Write Capacity Unit (WCU):** 1 WCU đại diện cho **1 lần Write Request/s** với mỗi **1 KB** dữ liệu. Công thức tính WCU: `WCU = Number of Writes per Second * [Item size (KB)]`

**Index trong DynamoDB**:
- Muốn truy vấn dữ liệu **nhanh** trong DynamoDB --> bắt buộc phải cung cấp **Partition Key** hoặc **Partition key + Sort key**.
- Nếu muốn truy vấn theo một **thuộc tính thông thường khác**, phải dùng lệnh `scan` để quét toàn bộ bảng, rất chậm và tốn kém.
- Để giải quyết vấn đề này, DynamoDB cung cấp hai loại **Secondary Index**: **Global Secondary Index (GSI)** và **Local Secondary Index (LSI)**. Cả hai loại đều cho phép truy vấn dữ liệu linh hoạt hơn theo **thuộc tính khác** mà không bị giới hạn bởi khoá chính.

**Global Secondary Index (GSI)**:
- Đây là loại linh hoạt và phổ biến nhất.
- Có thể chọn **bất kỳ thuộc tính mới nào** trong bảng chính ngoài Primary key của bảng chính làm Partition Key và Sort Key cho GSI, rồi truy vấn theo GSI.
- Global ==> Có thể truy vấn dữ liệu trên toàn bộ bảng chính (gọi là **base table**).
- GSI có thể được tạo sau khi tạo bảng chính, và có thể có nhiều GSI trên cùng một bảng.
- GSI lưu trữ một bản sao dữ liệu từ bảng chính, được sao lưu bất đồng bộ. Do đó, **chỉ hỗ trợ Eventually Consistent Read** khi truy vấn, **không hỗ trợ Strongly Consistent Read**.
- GSI có RCU và WCU riêng, độc lập với bảng chính. Khi tạo GSI, cần xác định số lượng RCU và WCU cho GSI, hoặc chọn chế độ `PAY_PER_REQUEST` để tính phí theo mức sử dụng thực tế.

**Local Secondary Index (LSI)**:
- Với LSI, **Partition Key của LSI phải giống với Partition Key của bảng chính**, nhưng LSI có thể **chọn một Sort Key khác với Sort key của bảng chính**.
- Local ==> LSI chỉ cho phép truy vấn dữ liệu trong phạm vi một phân vùng cụ thể của bảng chính, không thể truy vấn trên toàn bộ bảng như GSI ==> Query cực nhanh vì dữ liệu nằm cùng partition.
- Có thể tạo **tối đa 5 LSI** cho mỗi bảng, giới hạn 10GB / partition
- LSI phải được **tạo cùng lúc** với bảng chính, không thể thêm sau khi tạo bảng.
- LSI **hỗ trợ cả Strongly Consistent Read và Eventually Consistent Read** khi truy vấn.
- LSI chia sẻ RCU và WCU với bảng chính, không có RCU/WCU riêng như GSI.

**Xử lý Dữ liệu Thay đổi với Stream**:

Trong các ứng dụng hướng sự kiện (_event-driven_) hiện đại, việc phản ứng nhanh với các thay đổi dữ liệu là rất quan trọng. Ví dụ: kiến trúc **fanout** với SNS và SQS để xử lý sự kiện bất đồng bộ, hay Kinesis Data Stream để xử lý theo thời gian thực.

Nếu sự kiện là các thay đổi dữ liệu trong DynamoDB, ngoài Kinesis Data Stream, có một tính năng ưu việt hơn được tích hợp sẵn, đó là **DynamoDB Stream**.

**Cơ chế hoạt động**: Nếu bật DynamoDB Stream cho 1 table --> mỗi khi 1 item trong bảng được cập nhật (thêm, sửa, xóa), DynamoDB Stream sẽ ghi lại sự thay đổi đó. Mỗi sự thay đổi được gọi là một **record**, được sắp xếp theo thời gian, và giữ lại trong vòng 24 giờ. Consumer (phổ biến nhất là Lambda Function) có thể đọc các record trong Stream để xử lý tiếp.

**Đặc điểm:**
- **Thời gian thực:** dữ liệu thay đổi được đưa vào Stream gần như ngay lập tức.
- **Thứ tự:** các thay đổi của cùng một item được sắp xếp theo đúng trình tự thời gian.
- **Duy nhất:** mỗi thay đổi chỉ được ghi lại một lần duy nhất.
- **Hiệu năng**: Stream chạy tách biệt hoàn toàn, không ảnh hưởng đến RCU/WCU của bảng chính.

**View Type:** Là cách chỉ định thông tin nào được ghi vào record trong Stream. Có 4 loại:
- **KEYS_ONLY**: chỉ ghi khoá chính của item thay đổi.
- **NEW_IMAGE**: ghi toàn bộ item **sau khi thay đổi**.
- **OLD_IMAGE**: ghi toàn bộ item **trước khi thay đổi**.
- **NEW_AND_OLD_IMAGES**: ghi cả item **trước và sau khi thay đổi**.

**DynamoDB Global Table**: 

Một bảng DynamoDB thông thường chỉ tồn tại trong một Region, với các Storage Node tại các AZ. Nếu muốn giảm độ trễ khi phục vụ người dùng ở nhiều Region khác nhau, hoặc muốn tăng khả năng chịu lỗi và phục hồi sau thảm hoạ --> sử dụng **DynamoDB Global Table**.

Khác với Aurora Global Database chỉ có bản sao tại Region chính cho phép ghi, DynamoDB Global Table **cho phép ghi dữ liệu tại tất cả Region** (gọi là **multi-master write**). Khi một item được ghi vào bản sao ở bất kỳ Region nào, nó sẽ tự động đồng bộ đến tất cả các Region khác. Quá trình đồng bộ này dựa trên DynamoDB Stream, với độ trễ dưới 1 giây.

Trong một số trường hợp, có thể xảy ra xung đột, khi cùng một item trong bảng được ghi gần như đồng thời ở nhiều Region. Khi đó quy tắc giải quyết xung đột là **Last Writer Wins** (Ai ghi cuối sẽ thắng).

**DynamoDB Accelerator (DAX)**:

Dù DynamoDB có latency thấp nhưng một vài ứng dụng yêu cầu độ trễ còn thấp hơn nữa, cỡ **microsecond** --> sử dụng **DynamoDB Accelerator (DAX)**, một loại bộ nhớ đệm (_caching_) được thiết kế đặc biệt cho DynamoDB. DAX hoạt động như một lớp trung gian giữa ứng dụng và DynamoDB. Ứng dụng sẽ làm việc trực tiếp với DAX thay vì DynamoDB

Bản chất DAX là 1 cụm máy chủ chạy bộ nhớ đệm lưu trên RAM (_in-memory cache_). Được triển khai trên cùng VPC với ứng dụng, mỗi node trong cụm DAX được đặt trên 1 AZ, một node được chọn làm node chính (_primary node_) để xử lý tất cả các yêu cầu đọc/ghi. Dữ liệu trong node chính được đồng bộ với các node khác (_replica node_), đảm bảo tính sẵn sàng cao.

![[Pasted image 20260424225644.png]]
**Thao tác Read với DAX:**
- Nếu là **Eventually Consistent Read** (chế độ mặc định):
	- **Cache Hit**: DAX có sẵn item --> trả về kết quả ngay lập tức 
	- **Cache Miss**: DAX không có item --> chuyển request tới DynamoDB --> DynamoDB phản hồi về DAX --> DAX trả kết quả về app/client, đồng thời ghi kết quả đó vào bộ nhớ đệm (cache) tại primary node đề phục vụ cho lần sau.
- Nếu là **Strongly Consistent Read**: DAX không hỗ trợ Strongly Consistent Read vì nó không thể đảm bảo dữ liệu trong cache luôn là mới nhất --> DAX khi nhận được yêu cầu sẽ gửi thẳng tới DynamoDB và kết quả phản hồi từ DynamoDB **không được lưu vào cache** của DAX mà trả thẳng về cho ứng dụng ==> nếu ứng dụng yêu cầu dữ liệu nhất quán mạnh, không cần phải dùng DAX.

**Thao tác Write với DAX:** sử dụng cơ chế **write-through** --> đầu tiên dữ liệu sẽ được ghi vào DynamoDB, sau đó DAX sẽ cập nhật bộ nhớ đệm của mình với dữ liệu mới.

**Sao lưu và phục hồi**
- **On-Demand Backup**: người dùng có thể tạo một bản sao lưu của bảng bất kỳ lúc nào, và lưu trữ bản sao lưu đó trong S3. Bản sao lưu này sẽ giữ nguyên trạng thái của bảng tại thời điểm sao lưu, và có thể được phục hồi lại bất cứ lúc nào.

- **Point-in-Time Recovery (PITR)**: Nếu bật, DynamoDB sẽ tự động sao lưu dữ liệu của bảng. Khi cần, có thể phục hồi bảng về bất kỳ thời điểm nào trong một khoảng thời gian định sẵn (từ 1 đến 35 ngày). PITR dùng cho disaster recovery ngắn hạn, không dùng để phục hồi trong dài hạn.

**Time to Live (TTL)**:
- Tự động xoá các item đã cũ không còn giá trị tại 1 thời điểm hoặc khoảng thời gian xác định trước.
- Cơ chế hoạt động: Tạo một thuộc tính trong bảng, có kiểu dữ liệu là `Number`, dùng để lưu trữ thời điểm hết hạn của item dưới dạng UNIX timestamp --> Bật tính năng TTL cho bảng, chỉ định thuộc tính đã tạo làm thuộc tính TTL --> DynamoDB chạy một tiến trình ngầm để quét các item. Nếu thời gian hiện tại lớn hơn giá trị timestamp trong thuộc tính TTL, item đó sẽ bị đánh dấu là hết hạn --> Các item hết hạn sẽ được xoá tự động trong một khoảng thời gian (thường trong vài ngày sau khi bị đánh dấu). Item sẽ bị xoá khỏi bảng chính, GSI], và LSI.
- Thường dùng TTL nếu dữ liệu chỉ là tạm thời, như phiên làm việc, đơn hàng đã hoàn thành từ lâu, log lỗi đã xử lý xong, v.v. Điều quan trọng nhất là việc xoá bằng TTL **không tiêu tốn WCU** của bảng, khác với việc xoá bằng `delete-item`, nên không tốn chi phí nào.

---
## Amazon ElastiCache 

**ElastiCache:**
- là một dịch vụ lưu trữ dữ liệu dạng key - value trong bộ nhớ (**in-memory data store**), thường dùng làm bộ nhớ đệm (cache) 
- **Mục tiêu**: giảm độ trễ và giảm tải cho cơ sở dữ liệu chính, đặc biệt là khi ứng dụng chịu tải đọc lớn (_read-heavy_), tăng tốc độ phản hồi (latency thấp, tính bằng milliseconds), hỗ trợ scale lớn.
- Khác với DAX là cache được thiết kế riêng cho DynamoDB, ElastiCache là dịch vụ cache tổng quát hơn, có thể dùng với nhiều loại CSDL khác nhau như RDS, Aurora, hoặc thậm chí là dùng thay CSDL trong một số trường hợp.
- Khi người dùng yêu cầu dữ liệu, ứng dụng sẽ kiểm tra cache trước. Nếu dữ liệu đã có trong cache (**cache hit**), trả về dữ liệu từ cache.
- Nếu dữ liệu không có trong cache (**cache miss**), sẽ truy vấn CSDL, sau đó lưu kết quả vào cache để phục vụ các yêu cầu tiếp theo, rồi trả về dữ liệu cho người dùng.
- ElastiCache cũng hỗ trợ **write-through** (Giống DAX), nhưng phổ biến hơn là **lazy loading** (còn gọi là **cache-aside**)
- **Lazy Loading**: dữ liệu chỉ được lưu vào cache khi có yêu cầu truy cập/Read request, dữ liệu không được lưu ngay vào cache khi ghi vào CSDL như _write-through_.
![[Pasted image 20260425092532.png]]

**Engine**: ElastiCache hỗ trợ 3 engine chính: **Redis**, **Valkey** và **Memcached**, đây là 3 phần mềm lưu trữ dữ liệu trong RAM phổ biến. Trong đó Redis và Valkey có thiết kế và tính năng tương tự nhau.

**Cluster** & **Node**: ElastiCache thường được tổ chức thành các cụm (**cluster**), mỗi cluster có một hoặc nhiều **node**. Mỗi node là một máy ảo (instance cache) chạy cùng Engine, cùng cấu hình RAM, CPU.
- Redis: Primary node + Replica node
- Memcached: nhiều node ngang hàng

**Shard**: chỉ dành cho Redis/Valkey, là một **nhóm 1-6 node**, cluster có thể chứa nhiều shard. Trong mỗi shard, một node sẽ được chỉ định làm **primary node** (hỗ trợ cả đọc/ghi), các node còn lại là **replica**, đồng bộ dữ liệu từ primary node nhưng chỉ hỗ trợ đọc.

**Replication:** gồm 1 primary node và nhiều replica node, dùng để scaling cho Read dữ liệu, hỗ trợ failover.

**Redis vs Memcached**
- **Redis:**
	- Kiểu dữ liệu: Phức tạp (List, Set, HashMap, Geospatial)
	- Độ bền của dữ liệu được đảm bảo bằng AOF persistence.
	- Có cluster mode (sharding)
	- High Availability, hỗ trợ Multi-AZ, Replication (Read Replica), Failover tự động
	- Cung cấp đầy đủ các tính năng liên quan đến Backup và Restore.
	- Kiến trúc luồng: Đơn luồng (Single-threaded nhưng cực nhanh)
	- Usecase: Leaderboard, Pub/Sub, Chat, Caching phức tạp, Session store, Real-time analytics.
- **Memcached:**
	- Kiểu dữ liệu: Đơn giản (String, Object) 
	- Dữ liệu không có tính bền (Non persistent).
	- Dữ liệu được phân mảnh và lưu trữ ở nhiều node khác nhau (sharding).
	- Không cung cấp các tính năng liên quan đến Backup, Restore
	- Không cung cấp High Available, không replication.
	- Kiến trúc luồng: Đa luồng (**Multi-threaded**)
	- Usecase: Caching đơn giản, giảm tải DB cơ bản

**Cache Security**
- Tương tự như các dịch vụ AWS khác, ElastiCache hỗ trợ **IAM Authentication for Redis**.
- IAM Policies trên ElastiCache chỉ được sử dụng cho AWS API-level security.
- Đối với ElastiCache Redis: Có thể cấu hình _password/token_ khi thiết lập Redis cluster, được xây dựng trên IAM. Hỗ trợ SSL.
- Đối với ElastiCache Memcached: Hỗ trợ SASL-based authentication.

---
## Amazon RDS 

**RDS (Relational Database Service):** 
- Là một service giúp người dùng tạo và quản lý các Relational Database.
- Là một Database as a Service --> quản lý đơn giản, user không cần quan tâm tới hạ tầng ở bên dưới.
- Có thể scale theo 2 hình thức: Scale virtical (tăng hoặc giảm cấu hình instance), Scale horizontal (thêm hoặc bớt node tuy nhiên node này chỉ có thể read --> read-replica).
- Tự động fail-over, high availability (cấu hình instance stand by), autoscaling, auto backup & manage retention.
- hỗ trợ: Amazon Aurora, MySQL, MariaDB, PostgreSQL, Oracle, Microsoft SQL Server
- Usecase: cần database dạng SQL, truy vấn mạnh mẽ, cấu hình có thể scale theo yêu cầu.
- RDS Pricing: Tính tiền theo chỉ số instance size, lượng data lưu trữ (GB/month), dung lượng các bản snapshot được tạo ra, các tính năng khác vd Backtracking đối với Aurora
- Nhược điểm: Không thể login vào instance level (khác với việc tự cài DB lên 1 EC2 instance) --> không thể tùy chỉnh sâu hơn tầng hệ điều hành của CSDL.

**DB Instance**: 
- Là đơn vị cơ bản nhất, 1 server CSDL ảo trong RDS, một môi trường database cô lập chạy trong cloud. 
- Mỗi DB Instance có thể chứa một hoặc nhiều cơ sở dữ liệu cùng loại DB engine
- Mặc định, mỗi RDS DB Instance sẽ nằm trong một AZ

**DB Instance Class**: cấu hình phần cứng của DB Instance (CPU, RAM, disk storage, ...). Giống EC2 instance, nó cũng có 4 loại chính: General Purpose, Memory Optimized, Compute Optimized, và Burstable Performance

**Volume Storage:** 
- RDS sử dụng EBS để lưu trữ dữ liệu của DB Instance
- Có 3 loại: General Purpose SSD, Provisioned IOPS SSD, hoặc Magnetic (ổ HDD cũ, không khuyến khích sử dụng).

**DB Engine:** Phần mềm database chạy trên DB instance. RDS hiện hỗ trợ các loại chính: _MySQL, PostgreSQL, MariaDB, Oracle, SQL Server_ và đặc biệt là **Amazon Aurora** (hệ quản trị cơ sở dữ liệu cloud-native của AWS). Mỗi DB Instance chỉ chạy được một loại DB Engine.

**DB Subnet Group:** Một tập hợp các Subnet (thường là Private Subnets) trong một VPC mà ta muốn chỉ định cho RDS sử dụng. Điều này giúp RDS có thể chạy ở chế độ Multi-AZ để đảm bảo tính sẵn sàng cao.

**Parameter group**:
- RDS là 1 AWS managed service (do aws quản lý) --> người dùng chỉ sử dụng, không thể access vào bên trong DB instance
- Nếu muốn can thiệp vào setting ở cấp độ DB (không phải setting OS) --> dùng Parameter Groups.
- Parameter Groups là nơi cấu hình các **tham số bên trong database engine**
- Nếu không chỉ định parameter group khi tạo RDS thì AWS sẽ tự động sử dụng Default Parameter Group --> default parameter group không thể chỉnh sửa.
- Custom Parameter Group được tạo ra bằng cách copy default Parameter Group sau đó chỉnh sửa những tham số phù hợp với nhu cầu.
- Parameter Groups có 2 loại: Cluster Parameter group, Instance Parameter group

Ví dụ 1 số parameter:
- max_ connections: số lượng connection tối đa
- long_query_time: Query chạy vượt quá số này sẽ được tính là slow query.
- slow_query_time: Có log ra những câu query bị coi là slow query hay không?
- max_allowed_packet: Package tối đa có thể gửi nhận tới database
- general_log: Có log ra general query hay không?
- time_zone: Setting time zone cho database

**Option group**:
- Là nơi bật **tính năng nâng cao / extension** của DB engine
- Không phải config bên trong DB, mà là **bật thêm “feature”**

**RDS cung cấp hai phương thức sao lưu chính:**
- **Automated Backup**: tự động sao lưu toàn bộ data của db instance hằng ngày và lưu trữ trong khoảng retention period, việc sao lưu ko ảnh hưởng hiệu năng của db instance, có thể sao lưu sang region khác, khi xóa db instance thì các bản sao lưu vẫn tồn tại cho đến khi hết retention period.
- **Snapshot thủ công:** snapshot đầu chứa đẩy đủ, các snapshot sau chỉ cần chứa các thay đổi so với trước đó, không bị mất nếu xóa db instance, snapshot tồn tại cho đến khi người dùng chủ động xóa.
- Đều được lưu trữ trong S3, nhưng AWS chỉ hiển thị các bản sao lưu khả dụng trên giao diện RDS, không thể truy cập chúng trực tiếp trên S3.

Khi phục hồi:
- Người dùng có thể sử dụng các bản sao lưu để phục hồi bất cứ thời điểm nào trong khoảng retention period (gọi là **point-in-time recovery**). Khi phục hồi, RDS sẽ tạo một DB Instance mới từ bản sao lưu.

Khi thiết kế khả năng phục hồi của hệ thống, cần cân nhắc hai mục tiêu:
- **Recovery Point Objective (RPO)**: mức độ mất mát dữ liệu tối đa có thể chấp nhận được, tính bằng thời gian (ví dụ: mất tối đa 5 phút dữ liệu). Nói cách khác, đây là khoảng thời gian giữa lần sao lưu cuối cùng và thời điểm xảy ra sự cố.
- **Recovery Time Objective (RTO)**: thời gian tối đa chấp nhận được để khôi phục hệ thống sau sự cố. Mục tiêu này tập trung vào giảm thời gian gián đoạn dịch vụ.

![[Pasted image 20260513142817.png]]

**RDS Single-AZ DB Instance**: chỉ tạo 1 DB instance duy nhất trên 1 AZ --> chỉ có AZ-Resilience --> khi gặp sự cố sẽ không truy cập được cho đến khi phục hồi. Phù hợp với môi trường dev/test, tiết kiệm chi phí.

**RDS Multi-AZ**
- Dùng Single DB instance trên 1 AZ duy nhất --> chỉ có AZ-Resilience, sẽ bị gián đoạn.
- Để High Availability, tăng tính chịu tải của RDS --> RDS Multi-AZ
- Gồm 2 cấu hình: Multi-AZ DB Instance và Multi-AZ DB Cluster

**Multi-AZ DB Instance**:
- Ở cấu hình này, DB Instance chính được gọi là **Primary Instance**.
- Việc kết nối, đọc/ghi dữ liệu đều thực hiện trên Primary Instance.
- RDS tạo một bản sao của Primary Instance trong một AZ khác, gọi là **Standby Instance** và không thể truy cập trực tiếp từ client.
- Khi Primary Instance gặp sự cố (mất kết nối, cần cập nhật phần mềm, không phản hồi, v.v.) -->RDS sẽ **tự động** chuyển đổi dự phòng (_failover_) sang Standby Instance, bằng cách cập nhật endpoint trỏ đến địa chỉ IP của Standby Instance (ko tạo endpoint mới).
- Việc sao chép dữ liệu từ Primary Instance sang Standby Instance là **đồng bộ** (_**synchronous replication**_). Cụ thể, mọi thao tác ghi (_write_) trên Primary Instance sẽ được ghi **đồng thời** vào Standby Instance. Chỉ khi thao tác ghi trên cả hai Instance thành công thì mới hoàn thành ghi (thuật ngữ trong SQL gọi là **commit transaction**) và trả kết quả về cho client.
- Tuy nhiên latency sẽ tăng 1 chút cho quá trình write
- Về sao lưu và phục hồi, RDS thực hiện sao lưu trên Standby instance  --> tránh ảnh hưởng hiệu năng của primary instance

![[Pasted image 20260424103138.png]]

**Multi-AZ DB Cluster:**
- Trong cấu hình này, DB Instance chính gọi là **Writer Instance**, có thể thực hiện cả hai thao tác đọc/ghi dữ liệu.
- RDS tạo thêm **hai** bản sao trong hai AZ khác, gọi là **Reader Instance**, chỉ cho phép đọc, giúp tăng khả năng chịu tải READ của cơ sở dữ liệu, và không cho phép ghi trực tiếp vào Reader Instance để đảm bảo dữ liệu nhất quán.
- Việc sao chép dữ liệu từ Writer Instance sang hai Reader Instance là **bán đồng bộ** (_**semi-synchronous replication**_). Nghĩa là khi có thao tác ghi trên Writer Instance, dữ liệu sẽ được ghi đồng thời vào hai Reader Instance. Nhưng chỉ cần thao tác ghi trên **một trong hai** Reader Instance thành công thì hoàn thành ghi và trả kết quả về cho ứng dụng, không cần chờ cả hai xác nhận.
- Khi writer instance gặp sự cố --> RDS tự động fail-over 1 trong 2 reader instance thành writer instance (tùy thuộc vào instance có dữ liệu mới nhất) --> quá trình không tạo endpoint mới mà là cập nhập target mới (writer instance mới) mà endpoint hiện tại sẽ trỏ tới.

![[Pasted image 20260424103951.png]]

**RDS Read Replica**:
- Dành cho trường hợp tăng khả năng chịu tải và hiệu năng cho thao tác **Read** hơn nữa --> Thêm Read Replica cho DB Instance hiện có, dù có được cấu hình Multi-AZ hay không.
- Read Replica là 1 bản sao **(read only)** của primary DB instance, không thể Write trực tiếp vào Read Replica, không tự động fail-over thành primary instance. 
- Read Replica có thể ở Region khác --> Việc sao chép thông qua kết nối riêng của AWS, không cần VPC Peering.
- Việc sao chép dữ liệu từ DB Instance sang Read Replica là **bất đồng bộ** (_**asynchronous replication**_). Nghĩa là khi có thao tác ghi trên DB Instance chính, dữ liệu được ghi lại, sau đó mới sao chép sang các Read Replica, và cũng không chờ xác nhận gì từ chúng. Do đó, sẽ có độ trễ nhất định trong việc đồng bộ dữ liệu.
- RDS không hỗ trợ autoscaling cho Read Replica --> Việc tạo và xóa Read Replica được thực hiện thủ công
- Khi DB Instance chính gặp sự cố --> **RDS không tự động fail-over sang 1 Read Replica.** Tuy nhiên có thể nâng cấp thủ công (**Manually Promote**) 1 Read Replica thành DB Instance hoàn toàn mới với endpoint mới --> app/client phải thay đổi endpoint nếu muốn truy cập lại.


![[Pasted image 20260424105355.png]]

**RDS Proxy**:
- Mỗi connect tới DB instance sẽ tiêu tốn tài nguyên (CPU, RAM) của DB instance --> nếu số lương connection đồng thời quá lớn thì DB instance sẽ bị quá tải, làm giảm hiệu năng hoặc từ chối connection mới
- Việc tạo và hủy kết nối liên tục cũng làm tăng latency, đặc biết nếu application có thời gian giữ connection ngắn như serverless (aws lambda) (mỗi Lambda Function chỉ chạy trong tối đa 15 phút, nếu mỗi Function mở rồi đóng kết nối liên tục sẽ tiêu tốn nhiều tài nguyên).
- RDS Proxy sẽ làm trung gian giữa application và DB Instance --> app chỉ cần kết nối tới endpoint của RDS Proxy, sau đó RDS Proxy sẽ tái sử dụng các kết nối dài hạn này để phục vụ nhiều yêu cầu từ ứng dụng, thay vì phải mở kết nối mới đến DB Instance cho mỗi yêu cầu rồi đóng lại khi xử lý xong.
- Giúp giảm tải cho DB Instance, đồng thời giảm độ trễ do việc tạo và huỷ kết nối liên tục.
- RDS Proxy cũng tự động chuyển đổi dự phòng trong cấu hình Multi-AZ mà không cần thay đổi endpoint.

![[Pasted image 20260424112824.png]]

**Xác thực Quyền Truy cập CSDL trong RDS với IAM Authentication**:

![[Pasted image 20260424154734.png]]
- **Bước 1**: Tạo một IAM Policy cho phép hành động `rds-db:connect` trên DB Instance cụ thể, trong Resource ARN chỉ rõ username bên trong DB Instance đó. Sau khi tạo, gán IAM Policy này cho IAM User hoặc IAM Role tương ứng với ứng dụng hoặc người dùng cần truy cập CSDL trong RDS.

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "rds-db:connect"
            ],
            "Resource": [
                "arn:aws:rds-db:us-east-1:111122223333:dbuser:db-instance-id-12345/awscoban"
            ]
        }
    ]
}
```

- **Bước 2:** App sẽ sử dụng AWS SDK/CLI gọi API tạo một **token tạm thời** _(**temporary authentication token**_) từ IAM, thời hạn 15 phút. IAM kiểm tra xem danh tính có quyền `rds-db:connect` với tài khoản CSDL trên DB Instance đó hay không.
- **Bước 3:** Nếu xác thực thành công, IAM trả token xác thực cho ứng dụng.
- **Bước 4**: Ứng dụng sử dụng token này như mật khẩu để kết nối đến DB Instance, cùng với tên tài khoản CSDL tương ứng.

**Mã hoá dữ liệu trong RDS**:
RDS hỗ trợ mã hoá dữ liệu cả khi lưu trữ (**encryption at rest**) và khi truyền tải (**encryption in transit**).

**Mã hóa dữ liệu khi truyền tải**:
- **Tại tầng ứng dụng**: RDS sử dụng SSL/TLS để mã hoá kết nối giữa ứng dụng và DB Instance, người dùng có thể cài đặt bắt buộc sử dụng SSL/TLS.
- **Tại tầng mạng:** tất cả dữ liệu truyền trong mạng lưới AWS trên toàn cầu đều được mã hoá ở tầng vật lý (_physical layer_) trước khi rời khỏi hạ tầng AWS, bên ngoài các lớp mã hoá đã có.

**Mã hoá dữ liệu khi lưu trữ**:
- Dùng KMS Key mã hóa toàn bộ dữ liệu trong DB instance, bản sao lưu, snapshot
- Mã hoá dữ liệu khi lưu trữ chỉ có thể bật khi tạo mới DB Instance, **không thể bật cho DB Instance đã có**. Theo chính sách AWS, chỉ có thể mã hóa khi tạo mới DB Instance hoặc restore **encrypted snapshot** thành **DB instance mới**
- Không thể tắt mã hoá dữ liệu một khi đã bật khi tạo DB Instance.
- Không thể tạo snapshot mã hoá từ DB Instance không bật mã hoá.
- Read Replica phải có trạng thái mã hoá (có hoặc không) giống như DB Instance.

**Import/Export Data:** Dùng **mysqldump** (là công cụ truyền thống cho việc import/export data) dễ gây lock table nặng (block reads/writes) và latency tăng cao, ảnh hưởng performance của database khi user đang sử dụng.

**RDS event notifications**: chỉ capture management events (backup, scale, delete instance), **KHÔNG** detect data changes (row update/delete).

---
Amazon Redshift
Amazon Keyspaces (for Apache Cassandra) 
Amazon Neptune 
Amazon Quantum Ledger Database (Amazon QLDB) 
Amazon DocumentDB (with MongoDB compatibility) 

---
# Developers Tools

AWS X-Ray

---
# Front-End Web and Mobile

## Amazon API Gateway 

**API Gateway:**
- Là một fully managed service của AWS
- Là cổng vào duy nhất cho người dùng/ứng dụng bên ngoài truy cập vào backend, giúp xác thực, điều tiết truy cập (_throttling_), quản lý API và phân luồng và điều phối yêu cầu API đến các dịch vụ khác nhau.
- Tự động scaling on-demand, high availability
- Backend phía sau có thể là các dịch vụ AWS như Lambda, EC2, ECS, S3, DynamoDB hoặc on-premises.
- API Gateway hỗ trợ cả HTTP, REST API (_stateless_) và WebSocket (_stateful_).
- Khả năng scale và High Availablity không giới hạn, zero idle cost, easy to setup, dễ dàng kết hợp với các dịch vụ khác như CloudWatch, WAF.
- Usecase: Kiến trúc Micro-service sử dụng lambda làm backend, Backend API cho hầu hết các use case (web API, IoT), Gateway nhận data trực tiếp từ client sau đó lưu vào DynamoDB (hoặc DB khác)

**API Endpoint:** Địa chỉ URL để gọi API

**Stage**: Môi trường triển khai của API (DEV, TEST, PROD), giúp quản lý các phiên bản khác nhau của API.

**Resource**: Là các đường dẫn (_path_) trong API, trỏ đến tài nguyên Backend mà API cung cấp, ví dụ `/posts/{postId}`, `/users/{userId}`.

**Method**: 
- Yêu cầu gửi từ client tới API Gateway được gọi là **Method Request**. Method Request thực chất là HTTP request, gồm phương thức (GET, POST, PUT, DELETE, v.v.), đường dẫn (_path_), tiêu đề (_header_), tham số truy vấn (_query parameter_) và nội dung yêu cầu (request body).
- Kết quả trả về từ API Gateway được gọi là **Method Response**. Method Response là một HTTP response, bao gồm trạng thái (status code), tiêu đề (header) và nội dung phản hồi (response body).

**Integration**:
- Trong API Gateway, khái niệm **Backend** được gọi là **Integration**.
- Yêu cầu từ API Gateway tới backend là **Integration Request**, và kết quả trả về từ backend là **Integration Response**.
- **Các loại Integration** API Gateway hỗ trợ gồm:
	- `AWS`: tích hợp với các dịch vụ AWS như Lambda, EC2, ECS. Cần cấu hình Integration Request/Response, và biến đổi dữ liệu từ Method Request/Response sang Integration Request/Response (gọi là mapping template).
	- `AWS_PROXY`: thường chỉ áp dụng cho Lambda, gọi là _Lambda Proxy Integration_. Khi sử dụng cấu hình này, không cần dùng Integration Request và Integration Response nữa, API Gateway đơn giản chỉ chuyển tiếp Method Request từ client đến Lambda, và trả kết quả từ Lambda về client.
	- `HTTP`: tích hợp với các endpoint HTTP bên ngoài (on-premise hoặc bên thứ ba). Tương tự `AWS`, **cần** cấu hình Integration Request/Response, cũng như cách biến đổi dữ liệu.
	- `HTTP_PROXY`: tích hợp với các endpoint HTTP bên ngoài. Tương tự `AWS_PROXY`, **không cần** cấu hình Integration Request/Response và chúng sẽ tự forward tới Integration.
	- `MOCK`: dùng để kiểm thử API, không tích hợp với backend thực tế, API Gateway tự tạo phản hồi giả lập.

**Mapping Template**: là các mẫu định dạng dữ liệu dùng để chuyển đổi dữ liệu giữa Method và Integration trong các Integration không phải là `proxy`. Mapping Template sử dụng ngôn ngữ Velocity Template Language (VTL) để định nghĩa cách chuyển đổi dữ liệu.

![[Pasted image 20260425205529.png]]

**Cache:**

API Gateway hỗ trợ bộ nhớ đệm (_cache_) cho các stage. Khi bật cache, API Gateway lưu trữ kết quả trả về từ backend trong một khoảng thời gian xác định (TTL - Time To Live, mặc định 300 giây, tối đa 3600 giây). Khi có yêu cầu mới đến, nếu dữ liệu có trong cache và chưa hết hạn, API Gateway sẽ trả về dữ liệu từ cache thay vì gọi lại backend. Việc này giúp giảm trễ và tải cho backend khi có nhiều yêu cầu giống nhau.

**API Gateway Pricing:**
- Idle cost = 0
- Chi trả cho chi phí chạy thực tế, tính theo số lượng request, data transfer out ($/GB), caching size tính theo GB/hour, Message number và Connection minutes (đối với Web socket)

**Authentication for API Gateway:**
- **Cognito Authorizer:** Liên kết trực tiếp với một Cognito User Pool sử dụng làm authorizer. Khi access API, client sẽ pass trực tiếp token lấy được thông qua login với Cognito, API Gateway sẽ check token và allow access nếu token hợp lệ.
- **Lambda Authorizer (custom authorizer)**: người dùng tự implement logic authentication trên Lambda. Có 2 hình thức là authentication dựa vào TOKEN (JWT) hoặc request parameter based (VD username/password).

**API deploy**: sau khi thay đổi cấu hình API thì phải deploy API lại

**API key**:
- là một **chuỗi** (string) dùng để nhận diện (identify) và quản lý quyền truy cập của **client** (frontend, mobile app, partner...), không nên sử dụng nó để làm authentication chính (vì nó chỉ biết server, app/web nào gọi chứ không phải user cụ thể --> dùng cognito thay thế) hay bảo vệ dữ liệu nhạy cảm
- Trong AWS, nó thường đi kèm với **Usage Plans**
- Usecase: Traffic control, Track usage (theo dõi xem client nào đang sử dụng bao nhiêu tài nguyên để tính phí hoặc thống kê), Áp dụng rate limit / quota, ...
- Cách hoạt động: Client gửi request tới API Gateway kèm API Key ("x-api-key: abc123") --> API Gateway sẽ check key có hợp lệ không và mapping key → Usage Plan

**Usage plan**: Dùng để kiểm soát the request rate (throttling) or the total number of requests (quota) của từng client (cần có API Key), chống spam API hoặc giới hạn tổng usage
- **Throttling**: Limit the rate that users can call your API: 
	- rate: requests per second from many clients (ví dụ: 100 request / second)
	- burst: the number of concurrent requests of a client (ví dụ: burst = 200)
- **Quota**: total number of request that a user can make in a given time period, ví dụ: 1,000 request / day, 10,000 request / month.

---

AWS Amplify 
AWS Device Farm 
Amazon Pinpoint

---
# Machine Learning

Amazon Comprehend 
Amazon Forecast 
Amazon Fraud Detector 
Amazon Kendra 
Amazon Lex 
Amazon Polly 
Amazon Rekognition 
Amazon SageMaker 
Amazon Textract
Amazon Transcribe 
Amazon Translate

---
# Management and Governance

## AWS Auto Scaling 



---
## AWS CloudFormation 

AWS CloudFormation là một dịch vụ trong Amazon Web Services (AWS) cung cấp cách tự động hóa việc triển khai và quản lý các nguồn tài nguyên AWS. 

Nó cho phép xác định các nguồn tài nguyên AWS của mình dưới dạng mã (infrastructure as code), sử dụng cú pháp JSON hoặc YAML, và sau đó triển khai và quản lý các tài nguyên này trong một cấu trúc tổ chức gọi là stack.

**Lợi ích**:
- Tăng tốc độ triển khai
- Đảm bảo tính nhất quán về kiến trúc cũng như setting của resources giữa các môi trường
- Giảm thiểu sai sót do triển khai & cấu hình bằng tay/thủ công (console, cli).
- Tăng tính tái sử dụng của resource (cho các dự án khác nhau)

Hai khái niệm quan trọng nhất trong CloudFormation là **Template** và **Stack**.
- **Template**: đại diện cho **Code** trong IaC. Template là một tệp JSON hoặc YAML định nghĩa các tài nguyên AWS cần tạo và cấu hình.
- **Stack**: là phần **Infrastructure** trong IaC. Stack là đơn vị quản lý cơ bản trong CloudFormation, là tập hợp các tài nguyên AWS được tạo bởi một Template.

![[Pasted image 20260513145938.png]]
**Cấu trúc Template:**

```yaml
---
AWSTemplateFormatVersion: 2010-09-09

Description:
    # Mô tả ngắn gọn để hiểu nhanh về chức năng của Template.

Metadata:
    # Thông tin bổ sung về Template.

Parameters:
    # Các tham số đầu vào của Template.

Rules:
    # Các quy tắc để kiểm tra tính hợp lệ của tham số đầu vào.

Mappings:
    # Một bảng tra cứu các giá trị.

Conditions:
    # Các điều kiện để kiểm soát việc tạo tài nguyên.

Transform:
    # Các biến đổi để áp dụng cho Template.

Resources:
    # Các tài nguyên cần tạo, là phần bắt buộc.

Outputs:
    # Các giá trị đầu ra của Template
    # Có thể được sử dụng bởi các stack khác hoặc hiển thị cho người dùng.
```

**Resources:** định nghĩa danh sách các tài nguyên cần tạo, mỗi tài nguyên có:
- **YourLogicalName:** tên định danh duy nhất trong Template, dùng để tham chiếu đến tài nguyên này trong các phần khác
- **Type:** loại tài nguyên AWS cần tạo (ví dụ `AWS::EC2::Instance`).
- **Properties**: các thuộc tính cấu hình của tài nguyên, tùy thuộc vào loại tài nguyên.
- **DependsOn**: Chỉ định thứ tự tạo tài nguyên
- **DeletionPolicy**: Chỉ định hành động đối với tài nguyên khi Stack bị xoá
	- `Delete`: xoá tài nguyên (mặc định).
	- `Retain`: giữ lại. Thường dùng cho các tài nguyên chứa dữ liệu, như RDS, S3 để tránh mất dữ liệu khi Stack bị xoá.
	- `Snapshot`: tạo snapshot trước khi xoá (áp dụng cho một số tài nguyên như RDS, EBS).

```yaml
Resources:
  YourLogicalName:
    Type: AWS::EC2::Instance 
    Properties: 
      Key1: Value1
      Key2: Value2
    DependsOn: VPC  # chờ VPC được tạo xong mới tạo EC2 Instance
```

**Intrinsic Function**: dùng để tham chiếu tới tài nguyên khác, trả về giá trị của tài nguyên được tham chiếu tới, ví dụ: `!Ref SubnetA` - trả về ID của subnet

**Parameters:**  truyền tham số đầu vào khi tạo Stack. Ví dụ, có thể tạo và dùng một tham số để người dùng chọn loại EC2 Instance khi tạo Stack:

```yaml
Parameters:
  InstanceType:
    Description: Chọn loại Instance
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t2.small
      - t2.medium
```

**Pseudo Parameter**: là các tham số đặc biệt do CloudFormation cung cấp sẵn, như `AWS::Region` trả về Region hiện tại, `AWS::AccountId` trả về ID tài khoản AWS, v.v.

**Rules:** Với các điều kiện phức tạp hơn, có thể sử dụng `Rules` để định nghĩa các quy tắc kiểm tra tính hợp lệ của tham số đầu vào. Ví dụ:

```yaml
Rules:
  CheckInstanceType:
    Assertions:
      - Assert: !Or
          - !Equals [!Ref InstanceType, t2.micro]
          - !Equals [!Ref InstanceType, t2.small]
          - !Equals [!Ref InstanceType, t2.medium]
        AssertDescription: "Instance type must be t2.micro, t2.small, or t2.medium."
```

**Outputs:** là đầu ra của Template. Outputs cho phép xuất ra các giá trị sau khi Stack được tạo thành công, để hiển thị cho người dùng hoặc để sử dụng trong các Stack khác hoặc công cụ khác.

```yaml
Outputs:
  InstanceId:
    Description: ID của EC2 Instance được tạo
    Value: !Ref WebServer
    Export:
        Name: WebServerInstanceId # cho phép Stack khác tham chiếu đến giá trị này qua !ImportValue WebServerInstanceId
  VpcCidr:
    Description: CIDR của VPC được tạo
    Value: !GetAtt VPC.CidrBlock
```

**Mappings**: Là một bảng tra cứu các giá trị, sử dụng để lấy giá trị tuỳ theo điều kiện nhất định. Ví dụ, mapping dưới đây liệt kê các AMI ID theo Region:

```yaml
Mappings:
  RegionToAMI:
    us-east-1:
      AMI1: ami-12345678901234567
      AMI2: ami-23456789012345678
    us-west-1:
      AMI1: ami-34567890123456789
      AMI2: ami-45678901234567890
    eu-west-1:
      AMI1: ami-56789012345678901
      AMI2: ami-67890123456789012
```

- Để lấy giá trị từ mapping, sử dụng hàm nội tại `!FindInMap`. Ví dụ:

```yaml
Resources:
  MyEC2Instance:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: !FindInMap [RegionToAMI, !Ref "AWS::Region", AMI1] 
      # tra cứu key `!Ref "AWS::Region"` trong mapping `RegionToAMI`, rồi tra cứu tiếp key `AMI1`
      InstanceType: t2.micro
```

**Conditions:** Là các điều kiện đúng/sai để kiểm soát việc tạo tài nguyên. Trường hợp hay dùng là khi muốn tạo tài nguyên trong môi trường nhất định (thường là Production).

```yaml
Parameters:
  EnvType:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - prod

Conditions:
    IsProduction: !Equals [!Ref EnvType, prod]

Resources:
  ProdInstance:
    Type: 'AWS::EC2::Instance'
    Condition: IsProduction # chỉ tạo nếu `IsProduction` đúng (tức EnvType là `prod`)
    Properties:
        InstanceType: t2.xlarge
  DevInstance:
    Type: 'AWS::EC2::Instance'
    Condition: !Not [IsProduction] # chỉ tạo nếu `IsProduction` sai (tức EnvType không phải `prod`)
    Properties:
        InstanceType: t2.micro
```

- Ngoài tài nguyên, có thể gán Condition cho Output, để chỉ đưa ra Output khi điều kiện đúng. Ví dụ, dưới đây ta chỉ xuất ra `ProdInstanceId` khi Stack được tạo cho môi trường Production:

```yaml
Outputs:
  ProdInstanceId:
    Condition: IsProduction
    Value: !Ref ProdInstance
```

---
## CloudWatch

**CloudWatch:** là dịch vụ giám sát, theo dõi hiệu suất và trạng thái của tài nguyên AWS. CloudWatch thu thập và lưu trữ các số liệu (**metric**) từ các dịch vụ AWS như EC2, RDS, Lambda, v.v., cho phép người dùng tạo biểu đồ trực quan, cảnh báo, và phản hồi tự động dựa trên các số liệu này.

CloudWatch thu thập dữ liệu từ các tài nguyên và dịch vụ AWS, chia thành hai loại chính:
- **Metric**: Là các số liệu định lượng, như CPU Utilization, Disk I/O, Network Traffic, v.v. Metric được thu thập theo thời gian và lưu trữ để phân tích xu hướng hiệu suất.
- **Logs**: Là các bản ghi chi tiết về hoạt động của ứng dụng và hệ thống, dưới dạng dữ liệu thuần, thường được người dùng tự cấu hình, giúp theo dõi và phân tích hành vi ứng dụng.

![[Pasted image 20260428094343.png]]

**Metric:**
- **Namespace:** Mỗi dịch vụ AWS có một namespace riêng để chứa metric, ví dụ `AWS/EC2` cho EC2, `AWS/RDS` cho RDS. Có thể tùy chỉnh tên namespace, nên đặt tên dễ nhận biết.
- **Dimension:** Đây là các thuộc tính bổ sung **để phân loại và lọc metric**, mỗi metric có thể chứa 0 hoặc nhiều dimension. Ví dụ, trong namespace EC2, metric `CPUUtilization` (đo mức độ sử dụng CPU), ngoài dimension `InstanceId` để phân biệt từng Instance, `InstanceType` cho biết loại Instance, v.v.
- **Resolution:** Là tần suất thu thập dữ liệu của metric. Có hai loại resolution:
	- **Standard Resolution**: thu thập theo phút.
	- **High Resolution**: thu thập theo giây.
- **Period**: Là khoảng thời gian tổng hợp dữ liệu của metric, tính bằng giây. Ví dụ, nếu period là 300 giây (5 phút), thì các điểm dữ liệu sẽ được tổng hợp trong mỗi khoảng 5 phút.
- **Statistics:** Là các phép toán áp dụng lên tập điểm dữ liệu của metric trong khoảng thời gian `period` để gộp lại thành một giá trị.
- **Alarm:** Tạo cảnh báo và hành động (gọi các dịch vụ AWS khác) khi giá trị của metric vượt ngưỡng đã định (threshold)
- **Dashboard:** Đây là công cụ hiển thị trực quan metric và alarm trên giao diện AWS.
- **Metric Insights**: là tính năng nâng cao của CloudWatch, cho phép truy vấn và phân tích metric s**ử dụng ngôn ngữ truy vấn tương tự SQL**, giúp trích xuất thông tin chi tiết từ tập metric lớn một cách nhanh chóng và hiệu quả.

CloudWatch Metrics có quy định về thời gian lưu trữ cho metrics:
- 1 second metrics are available for 3 hours.
- 60 second metrics are available for 15 days.
- 5 minute metrics are available for 63 days. 
- 1 hour metrics are available for 455 days (15 months)
Điều này đồng nghĩa với việc những khoảng thời gian càng lâu sẽ càng ít detail hơn (độ dày của data point ít hơn).

**CloudWatch Logs:**
- **Log Event:** Là một bản ghi đơn lẻ trong CloudWatch Logs, chỉ chứa **timestamp** và **message** (nội dung log).
- **Log Stream**: Là chuỗi các log event liên quan, ứng với một nguồn cụ thể, như EC2 instance, Lambda Fuction, ...
- **Log Group:** Là tập hợp các Log Stream có cùng cấu hình (dịch vụ, thời gian lưu trữ, quyền truy cập, v.v.). Ví dụ, một Log Stream tương ứng với một EC2 Instance, tất cả Log Stream của các Instance có thể được nhóm vào một Log Group.
- **Metric Filter:** cho phép **tạo metric từ log**. Người dùng định nghĩa các mẫu tìm kiếm (_filter pattern_) trong log, Metric Filter sẽ trích xuất các giá trị cụ thể và chuyển đổi chúng thành metric có thể sử dụng trong CloudWatch. Metric Filter được tạo trong một Log Group, và áp dụng cho tất cả các Log Stream bên trong.
- **Subscription Filter:** cho phép gửi log từ CloudWatch Logs đến các dịch vụ khác như Lambda, Kinesis Data Streams để xử lý và phân tích thêm. Cũng có thể sử dụng tính năng này để tập trung lưu trữ log tại một vị trí, trong trường hợp cần tập trung log từ nhiều tài khoản.
- **Logs Insights Query:** là công cụ truy vấn và phân tích log rất mạnh, sử dụng ngôn ngữ truy vấn riêng biệt (Logs Insights Query Language) để trích xuất thông tin chi tiết từ tập log lớn. Logs Insights tự động xác định các trường thông tin, hỗ trợ lọc và tổng hợp dữ liệu phức tạp, cũng như tích hợp với CloudWatch Dashboard để trực quan hoá kết quả truy vấn.
- **Log retention:** Thời gian log tồn tại trên CloudWatch, được set riêng cho từng log group
- **Log straming and archive**: export log ra các service như S3 nhằm mục đích lưu trữ lâu dài với giá rẻ hoặc stream sang Kinesis phục vụ mục đích realtime analytic.

**CloudWatch Agent cho EC2:**
- Namespace `AWS/EC2` cung cấp sẵn nhiều metric quan trọng như `CPUUtilization`, `DiskReadBytes`, `DiskWriteBytes`, `NetworkIn`, `NetworkOut`. Tuy nhiên, để thu thập thêm các metric chi tiết như `Disk`, `Memory`, ... thì phải cài đặt **CloudWatch Agent**
- **CloudWatch Agent** là 1 open-source application chạy trên EC2 Instance và cả máy chủ doanh nghiệp tự quản lý (on-premises), giúp thu thập metric/log chi tiết và gửi đến CloudWatch.
- Các bước cơ bản để sử dụng CloudWatch Agent: Thêm 2 policy (`AmazonSSMManagedInstanceCore` và `CloudWatchAgentServicPolicy`) vào IAM Role được gắn vào EC2 Instance để cấp quyền --> Tải phần mềm CloudWatch Agent trên EC2 instance (có thể dùng SSM truy cập EC2 thay vì SSH) --> Cấu hình CloudWatch Agent để thu thập metric chỉ định và log cần thiết --> CloudWatch Agent gửi đến CloudWatch xử lý.

**CloudWatch pricing:**
- Số lượng metrics và alarm: $0.3/metrics/month, $0.1/alarm/month (Metrics và Alarm sẽ bị tính phí cao hơn nếu dùng high resolution.)
- Số lượng Dashboard: $3/dashboard/month
- Số lượng event push lên CloudWatch
- Dung lượng log lưu trữ trên CloudWatch: $0.7/GB
- Dung lượng log scan khi sd CloudWatch Log Insight
- ...

**Cost Saving Plan**:
- Chỉ monitor những thông số cần thiết thay vì monitor toàn bộ thông số
- Sử dụng metrics resolution phù hợp (vd 60s thay vì 5s), bởi không phải metrics nào cũng cần phải monitor với tần suất cao.
- Đặt retention phù hợp cho các log group (vd 30d, 90d,...) thay vì để unlimited.
- Archive những log cũ không có nhu cầu tra cứu xuống S3, S3-Glacier để giảm cost nhưng vẫn đảm bảo compliance về lưu trữ
- Tắt log DEBUG, INFO không cần thiết trên môi trường production để giảm lượng log gửi lên CloudWatch

---
## CloudTrail

CloudTrail **ghi lại các lần gọi API trong tài khoản AWS**, như ai đã gọi API, khi nào, từ đâu, v.v. Bất cứ thao tác nào trên giao diện, CLI, SDK đều tạo ra một _event_ được ghi lại trong CloudTrail. Việc này giúp theo dõi hoạt động trong tài khoản AWS, hỗ trợ việc kiểm tra và tuân thủ các quy định về bảo mật.

CloudTrail là một dịch vụ quản lý và giám sát log (log) hoạt động của resource trong môi trường AWS. 

CloudTrail ghi lại và theo dõi các hoạt động của người dùng, tài khoản, dịch vụ và tài nguyên trong tài khoản AWS của bạn. 

Dịch vụ này giúp bạn hiểu rõ hơn về những gì đã xảy ra trong tài khoản AWS của bạn, bảo mật hơn và giúp tuân thủ security compliance. 

Khác với CloudWatch có mục đích giám sát tình trạng của resource, CloudTrail có mục đích ghi lại những hành động đã được thực thi trong môi trường AWS (who did what?)

**Event:** Là một bản ghi về một lần gọi API, bao gồm thông tin về người gọi, thời gian, dịch vụ được gọi, tham số liên quan, v.v.

Có 2 loại event:

- **Management Event**: ghi lại các **thao tác trên tài nguyên** (**resource-level**), ví dụ:
    - Tạo, sửa, xoá tài nguyên như EC2 Instance, S3 Bucket, v.v.
    - Cấu hình bảo mật, như gán IAM Role cho một dịch vụ, v.v.
- **Data Event**: ghi lại các **thao tác trên dữ liệu** (**data-level**), ví dụ:
    - Đọc, ghi, xoá S3 object.
    - Kích hoạt Lambda Function.

Mặc định, CloudTrail chỉ ghi lại Management Event. Để ghi lại Data Event, bạn cần chọn thêm khi tạo Trail.

**Trail:** Trail là một cấu hình trong CloudTrail để xác định cách ghi lại và lưu trữ event.

Khi tạo Trail, ta có thể:
- Chỉ định S3 Bucket nào sẽ lưu trữ event, cùng với mã hoá SSE-KMS nếu muốn.
- Chọn ghi lại Management Event, Data Event, hoặc cả hai.
- Cấu hình CloudWatch Logs để giám sát, phân tích và cảnh báo dựa trên event.
- **Log file validation**: đảm bảo rằng event log không bị thay đổi sau khi ghi lại. Bản chất là lưu lại hash của tệp log gốc, và khi cần kiểm tra, so sánh hash gốc với hash của tệp log hiện tại để xác định xem có bị thay đổi hay không.

Một số chức năng và lợi ích của AWS CloudTrail bao gồm: 
1. Ghi lại các sự kiện quan trọng: CloudTrail ghi lại các sự kiện như việc create, update, delete resource, truy cập vào resource, tạo, sửa đổi hoặc xóa IAM roles, và các hoạt động khác liên quan đến tài nguyên AWS. 
2. Giám sát và kiểm tra tuân thủ: CloudTrail cung cấp thông tin chi tiết về các hoạt động trong tài khoản AWS, giúp bạn kiểm tra và đảm bảo tuân thủ các quy định, chính sách và quy trình an ninh nội bộ. 
3. Phân tích và bảo mật: Dữ liệu log của CloudTrail có thể được sử dụng để phân tích hoạt động, phát hiện sự cố bảo mật, theo dõi và phản ứng kịp thời đối với các sự kiện không mong muốn hoặc đe dọa bảo mật. 
4. Tương thích với các dịch vụ khác: CloudTrail tích hợp với các dịch vụ AWS khác như IAM, AWS Config và Amazon CloudWatch, tạo ra khả năng theo dõi và quản lý toàn diện. 
5. CloudTrail cung cấp các log record được lưu trữ trong S3 của AWS, nơi bạn có thể truy cập và phân tích dữ liệu log theo nhu cầu.

---
## AWS Config 

AWS Config là dịch vụ giúp giám sát, đánh giá và quản lý các cấu hình của tài nguyên AWS:

- Liên tục **giám sát** và ghi lại các thay đổi cấu hình tài nguyên AWS.
- **Đánh giá**: so sánh cấu hình hiện tại của tài nguyên với cấu hình mong muốn.
- **Quản lý** tuân thủ (**compliance**): xác định mức độ tuân thủ của toàn bộ hệ thống, dựa trên các nguyên tắc hoặc tiêu chuẩn bảo mật nội bộ. Điều này giúp đơn giản hóa việc kiểm toán, phân tích bảo mật, quản lý thay đổi và khắc phục sự cố.

Ví dụ, một vài trường hợp sử dụng phổ biến:
- Bảo mật mạng: tự động phát hiện và xoá các Security Group đang mở cổng 22 (SSH) hoặc 3389 (RDP) cho toàn bộ Internet (`0.0.0.0/0`).
- Tối ưu chi phí: phát hiện các ổ EBS không được sử dụng (_unattached volume_), hoặc các Instance quá cỡ so với nhu cầu thực tế.
- Phát hiện cấu hình sai quy định: S3 Bucket không được mã hoá, hoặc có quyền truy cập công khai, v.v.

AWS Config là một dịch vụ thống kê tài nguyên (Inventory), theo dõi lịch sử cấu hình (Configuration History) và đánh giá tuân thủ (Compliance).

AWS Config liên tục xem xét, kiểm tra và đánh giá các cấu hình và mối quan hệ của các tài nguyên. Bạn có thể đưa ra các rule để apply cho các resource trên AWS.

AWS Config có nhiệm vụ phát hiện ra resource nào vi phạm rule và có action kịp thời (notify, alarm, log..) 

**Continuous Monitoring:** Nó liên tục ghi lại các thay đổi cấu hình của tài nguyên AWS (như thay đổi rule Security Group, thay đổi loại instance EC2...).

**Compliance as Code:** Bạn định nghĩa các "luật" (Rules), và Config sẽ tự động kiểm tra xem tài nguyên của bạn có đang làm đúng luật hay không.

**Usecase:**
- Audit & Compliance: tất cả S3 không public, tất cả EBS phải encrypted
- Tracking changes: Ai đã mở port 22 ra internet? Khi nào?, xem lịch sử thay đổi của một Security Group trong vòng 6 tháng qua
- Security monitoring: IAM policy có quá nhiều permission, Security Group mở port không an toàn

**Các thành phần chính:**
- **Configuration Items (CI):** Bản ghi trạng thái của một tài nguyên tại một thời điểm nhất định. Ví dụ: Security Group mở port 22 cho 0.0.0.0/0
- **Configuration History/Snapshot:** Tập hợp các CI, cho phép xem lại trạng thái resource ở bất kỳ thời điểm nào
- **Config Rules:**
	- **Managed Rules:** Các luật có sẵn do AWS tạo (ví dụ: "S3 bucket không được để public", "Mọi EBS volume phải được mã hóa").
	- **Custom Rules:** Bạn tự viết logic kiểm tra bằng AWS Lambda.
- **Evaluation:** Dùng **Config Rules** để kiểm tra resource, kết quả là COMPLIANT hoặc NON_COMPLIANT.
- **Remediation:** Khi một tài nguyên bị đánh dấu là **Non-compliant** (không tuân thủ), Config có thể tự động sửa lỗi thông qua **AWS Systems Manager Automation** (ví dụ: tự động đóng port 22 nếu ai đó lỡ mở nó ra public).

**Config Rule:**

Là các quy tắc đánh giá để đối chiếu, xác định xem tài nguyên có tuân thủ hay không.

Có 2 loại Rule:
- **AWS Managed Rule**: do AWS cung cấp sẵn, tập trung vào các quy tắc tuân thủ phổ biến, như kiểm tra xem S3 bucket có được mã hoá hay không, v.v.
- **Custom Rule**: do người dùng tự định nghĩa, tạo bởi Lambda Function hoặc CloudFormation Guard, một ngôn ngữ mô tả chính sách (_policy-as-code_).

![[Pasted image 20260527172234.png]]

Có 2 **kết quả đánh giá** chính:
- **Compliant**: tài nguyên tuân thủ quy tắc.
- **Non-Compliant**: tài nguyên không tuân thủ quy tắc.

Ví dụ, Managed Rule `encrypted-volumes` kiểm tra xem ổ EBS có được mã hoá hay không. Nếu một ổ EBS không được mã hoá, nó sẽ bị đánh dấu là **Non-Compliant**.

Rule có thể được **kích hoạt** bởi AWS Config theo 2 cách:
- **Periodic**: đánh giá theo lịch trình định kỳ, ví dụ mỗi 24 giờ.
- **Configuration Change**: đánh giá ngay khi tài nguyên đang theo dõi có thay đổi về cấu hình.

**Remediation Action**:

Khi tài nguyên bị đánh dấu là Non-Compliant, AWS Config có thể tự động thực hiện một **hành động khắc phục** (**_remediation action_**), như xoá tài nguyên, sửa lại cấu hình, v.v., giúp giảm thiểu rủi ro bảo mật và đảm bảo tuân thủ liên tục.

Nhiều Remediation Action được AWS tạo sẵn trong Systems Manager (SSM) Automation. Automation là một dịch vụ trong SSM, tương tự như Parameter Store, nhưng tập trung vào việc tự động hoá các tác vụ quản lý hệ thống. Người dùng cũng có thể tự tạo các Remediation Action tuỳ chỉnh bằng cách viết một SSM Automation Document, định nghĩa các bước cần thực hiện để khắc phục.

**Conformance Pack**

Đây đơn giản là tập hợp các Rule và Remediation Action được đóng gói sẵn, giúp triển khai nhanh các quy tắc tuân thủ phổ biến, như PCI DSS, HIPAA, v.v. Với các tổ chức lớn, Conformance Pack giúp việc giám sát và quản lý đa tài khoản và đa vùng dễ dàng hơn.

---
## AWS Trusted Advisor 

Dịch vụ này giúp **tối ưu** hạ tầng bằng cách so sánh cấu hình hiện tại của bạn với các Best Practice được AWS khuyến nghị. Trusted Advisor **quét toàn bộ tài khoản** và cung cấp các **check** (_kiểm tra_) trong 5 danh mục chính:

- **Chi phí**: phát hiện các tài nguyên đang sử dụng không hiệu quả, có thể loại bỏ để tiết kiệm chi phí.
- **Bảo mật**: kiểm tra các cấu hình bảo mật của các dịch vụ như IAM, S3, Security Group, v.v. để phát hiện các vấn đề tiềm ẩn.
- **Hiệu năng**: với các dịch vụ như EC2, RDS, v.v. đưa ra khuyến nghị nếu cần nâng cấp loại Instance để cải thiện hiệu năng.
- **Khả năng chịu lỗi** (Fault Tolerance): các khuyến nghị để tăng tính khả dụng và khả năng chịu lỗi của hạ tầng.
- **Giới hạn dịch vụ**: cảnh báo nếu đang sử dụng gần đến giới hạn AWS cho phép của một dịch vụ nào đó.

AWS Trusted Advisor là dịch vụ cung cấp các khuyến nghị (recommendations) theo best practices để tối ưu hệ thống AWS.

AWS Trusted Advisor sẽ scan tài khoản aws, so sánh với best pratices, sau đó trả về danh sách recommendation. Nó sẽ không auto fix hay remediation/action gì hết.

5 Danh mục kiểm tra chính:
- Cost Optimization: EC2 idle → nên terminate, EBS không dùng → nên xóa, 
- Security: Trusted Advisor recommend IAM dùng MFA, rotate định kỳ (hằng năm)  Access key.
- Fault Tolerance: Thiếu Backup/Snapshot, không sử dụng Multi-AZ cho RDS, không auto scaling
- Performance: 
- Service limit: kiểm tra quota EC2 instance, VPC, ...

AWS Trusted Advisor cung cấp các đề xuất giúp bạn tuân theo những biện pháp thực hành tốt nhất về AWS. Trusted Advisor đánh giá tài khoản của bạn bằng các nội dung kiểm tra. Những nội dung kiểm tra này xác định các cách để tối ưu hóa cơ sở hạ tầng AWS của bạn, tăng cường bảo mật và hiệu năng, giảm chi phí cũng như giám sát service limit. Sau đó, bạn có thể làm theo các đề xuất để tối ưu hóa dịch vụ và tài nguyên của mình.

Để tận dụng tối đa các tính năng của Trusted Advisor, bạn cần mua gói Business suport plan trở lên.

---
## AWS Organizations 

AWS Organization cho phép bạn tạo tài khoản AWS mới mà không phải trả thêm phí. Với các tài khoản trong tổ chức, bạn có thể dễ dàng phân bổ tài nguyên, nhóm các tài khoản và áp dụng các chính sách quản trị cho tài khoản hoặc nhóm.

Lợi ích khi sử dụng AWS Organization:
- Tập trung việc quản lý chi phí cũng như theo dõi chi phí của từng account. 
- Phân chia đơn vị trong tổ chức dễ dàng 
- Apply policy đặc thù cho từng đơn vị tổ chức. 
- Tập trung data cho bài toán monitor and audit. 
- Cơ sở để triển khai Landing zone.

---
## AWS Systems Manager 

**System Manager Parameter Store**:

System Manager là một hệ thống quản lý các tác vụ trên AWS. Một dịch vụ hay dùng trong System Manager là **Parameter Store**, dùng để lưu trữ các tham số cấu hình (**configuration parameters**) và các loại bí mật (**secret**) như mật khẩu, API key, v.v.

Parameter Store lưu tham số dưới dạng các cặp khoá-giá trị (**key-value**), hỗ trợ 3 loại dữ liệu:

- **String**: chuỗi văn bản đơn giản, như tên ứng dụng, URL, v.v.
- **StringList**: danh sách các chuỗi, dùng khi cần lưu một nhóm giá trị, như danh sách IP, tên miền, v.v.
- **SecureString**: chuỗi nhưng sẽ được **mã hoá** bằng KMS, dùng để lưu mật khẩu, API key, v.v.

Ví dụ, dưới đây ta lưu một tham số dạng String dùng AWS CLI (có thể dùng SDK hoặc thao tác trên giao diện):

```
aws ssm put-parameter \
    --name "website" \
    --value "awscoban.com" \
    --type String \
    --region us-east-1
```

Tham số sẽ có các khoá: `Name`, `Value`, `Type`, `Version`, `LastModifiedDate`, `ARN`, v.v. với giá trị tương ứng, có thể sử dụng để truy vấn. Ví dụ, ta tìm tham số theo khoá `Name`, với giá trị khoá này là `website` như sau:

```
aws ssm describe-parameters \
    --parameter-filters "Key=Name,Values=website" \
    --region us-east-1
```

Kết quả trả về là một vài thông tin về tham số:

```
{
    "Parameters": [
        {
            "Name": "website",
            "ARN": "arn:aws:ssm:us-east-1:123456789012:parameter/website",
            "Type": "String",
            "LastModifiedDate": "2026-03-16T14:42:11.002000+07:00",
            "LastModifiedUser": "arn:aws:iam::123456789012:user/iamadmin",
            "Version": 1,
            "Tier": "Standard",
            "Policies": [],
            "DataType": "text"
        }
    ]
}
```

Khoá hay dùng nhất tất nhiên là `Value` (giá trị của tham số), không được trả về bởi lệnh `describe-parameters`, mà phải dùng lệnh `get-parameter` để truy vấn (lệnh này và các phiên bản SDK tương ứng được dùng nhiều trong ứng dụng để lấy tham số khi cần):

```
aws ssm get-parameter \
    --name "website" \
    --region us-east-1
```

Kết quả:

```
{
    "Parameter": {
        "Name": "website",
        "Type": "String",
        "Value": "awscoban.com",
        "Version": 1,
        "LastModifiedDate": "2026-03-16T14:42:11.002000+07:00",
        "ARN": "arn:aws:ssm:us-east-1:123456789012:parameter/website",
        "DataType": "text"
    }
}
```

Với tham số dạng StringList, danh sách các giá trị được phân tách bằng dấu phẩy, **không có khoảng trắng**:

```
aws ssm put-parameter \
    --name "/blog/contents" \
    --value "aws,security,ssm" \
    --type StringList \
    --region us-east-1
```

Tham số này có tên `/blog/contents`. Parameter Store hỗ trợ tổ chức tham số theo dạng phân tầng (**hierarchical**) như cây thư mục để dễ quản lý. Cơ chế tương tự như S3 Object Key.

Một tham số **chỉ có duy nhất một khoá `Name`**. Parameter Store hỗ trợ **phiên bản**, với khoá `Version`. Và tất nhiên có thể lấy giá trị phiên bản mong muốn.

Parameter Store cũng được tích hợp IAM để kiểm soát truy cập, chi tiết đến từng tham số (với khoá `Policies` ở trên).

---
## AWS Control Tower

Control Tower giúp **thiết lập và quản lý môi trường đa tài khoản** trên AWS, tuân thủ tiêu chuẩn mà không cần phải cấu hình thủ công quá nhiều.

**Landing zone:** Landing Zone là một Organization được thiết kế sẵn, dựa trên cách cấu hình tốt nhất về quản lý và bảo mật. Cấu trúc của Landing Zone bao gồm:

- Tài khoản quản lý (Management Account): tài khoản chính để quản lý và thanh toán, như trong một Organization bình thường.
- **Root OU**: chứa tất cả các tài khoản thành viên và OU con.
- **Security OU**: chứa 2 tài khoản tạo sẵn:
    - **Audit Account**: tài khoản khoản dành cho đội ngũ bảo mật/kiểm toán để xem xét trạng thái tuân thủ toàn hệ thống.
    - **Log Archive Account**: tập trung tất cả log từ CloudTrail, Config, của toàn bộ các tài khoản con (tăng khả năng kiểm soát, tránh việc xóa log để xoá dấu vết).
- **Sandbox OU**: dành cho các tài khoản thử nghiệm, phát triển, v.v., không ảnh hưởng đến môi trường production.
- Các OU khác do người dùng tự tạo theo nhu cầu.

Control Tower sử dụng CloudFormation StackSet để triển khai tài nguyên đến các tài khoản.

![[Pasted image 20260527172520.png]]

**Account Factory:** Như tên gọi, đây là công cụ để **tạo tài khoản mới đồng nhất theo mẫu có sẵn**. Thay vì tạo thủ công, Account Factory giúp cấu hình tự động VPC, Subnet, IAM Roles, và các quy tắc bảo mật, đảm bảo tất cả tài khoản mới đều tuân thủ các chính sách và tiêu chuẩn của tổ chức.

**Guardrail**: Tên gọi khác là **control**, đây là các quy tắc quản trị cấp cao được áp dụng cho toàn bộ OU và tài khoản. Phân loại **theo chức năng**, có 3 loại chính:

- **Preventive**: **ngăn chặn** hành động nào đó, **không cho phép** thực hiện, và ghi lại sự kiện đó trong CloudTrail. Ví dụ, guardrail `Disallow Changes to Bucket Policy for Amazon S3 Buckets` sẽ ngăn chặn việc thay đổi Bucket Policy của S3 Bucket, thường áp dụng cho Log Archive Account để đảm bảo log không bị thay đổi.
- **Detective**: **phát hiện** hành động nào đó, vẫn **cho phép** thực hiện nhưng gửi cảnh báo (ví dụ qua SNS). Hành động cũng được ghi lại trong CloudTrail. Ví dụ, có một guardrail là `Detect Whether Encryption is Enabled for Amazon EBS Volumes Attached to Amazon EC2 Instances`, sẽ cảnh báo nếu một ổ EBS _không được mã hoá_ được gắn vào EC2 Instance.
- **Proactive**: gần giống Detective, nhưng thay vì gửi cảnh báo, nó sẽ tự động thực hiện một hành động khắc phục (Remediation Action) để sửa lỗi ngay lập tức.

Phân loại **theo phạm vi áp dụng**, có 2 loại guardrail:

- **Mandatory**: áp dụng cho tất cả tài khoản và OU, không thể tắt hay thay đổi.
- **Elective**: có thể chọn áp dụng hoặc không tuỳ nhu cầu.

---
AWS Command Line Interface (AWS CLI) 
AWS Compute Optimizer  
AWS Health Dashboard 
AWS License Manager 
Amazon Managed Grafana 
Amazon Managed Service for Prometheus 
AWS Management Console
AWS Proton 
AWS Service Catalog 

AWS Well-Architected Tool

---
# Media Services

Amazon Elastic Transcoder 
Amazon Kinesis Video Streams

---
# Migration and Transfer

## AWS DataSync 

**Di chuyển (migrate data) Online với DataSync**:

Đây là phương pháp truyền dữ liệu qua kết nối mạng từ hạ tầng nội bộ hoặc các nền tảng cloud khác lên AWS, thông qua Internet, VPN hay Direct Connect

Ở phía nguồn, DataSync hỗ trợ hầu hết các định dạng lưu trữ: **NFS cho Linux, SMB cho Windows, Hadoop Distributed File Systems (HDFS)**, và các object storage ở on-premise

Ở phía đích, tất nhiên DataSync sẽ hỗ trợ các dịch vụ lưu trữ của AWS, gồm S3, EFS, FSx.

Các usecase phổ biến:
- Chuyển dữ liệu đang sử dụng từ hạ tầng nội bộ lên AWS: 
	- Lưu trữ dữ liệu ít truy cập (_cold data_) trên các dịch vụ lưu trữ lạnh như S3 Glacier hoặc Glacier Deep Archive. Việc này giúp giải phóng dung lượng lưu trữ ở hạ tầng nội bộ.
	- Sao lưu dữ liệu để tối ưu chi phí, tận dụng các lớp lưu trữ trong S3.
- Di chuyển dữ liệu giữa các dịch vụ lưu trữ của AWS, hoặc giữa các Region khác nhau.
- Chuyển dữ liệu **ra khỏi AWS**.
- Data dạng File (ảnh, video, log, dataset ML), NFS / SMB / HDFS

![[Pasted image 20260513154211.png]]

Hình trên mô tả cách DataSync di chuyển dữ liệu từ hạ tầng nội bộ lên AWS.

- Tại hạ tầng nội bộ, người dùng cài đặt **DataSync Agent** để sao chép dữ liệu từ hệ thống lưu trữ nội bộ.
- DataSync Agent sẽ mã hoá dữ liệu (sử dụng TLS) và truyền qua kết nối mạng (Internet, VPN hay Direct Connect) đến endpoint của DataSync Service trên AWS.
- DataSync ghi dữ liệu vào dịch vụ lưu trữ đích.

---
## AWS Snowball Edge

**Di chuyển (migrate) Offline với Snowball Edge:** 

Với các yêu cầu **di chuyển dữ liệu cực lớn (cỡ petabyte)**, việc truyền qua mạng sẽ mất rất nhiều thời gian. Trong trường hợp này, có thể cân nhắc Snowball Edge. Đây là một chiếc vali chống sốc chứa ổ cứng chuyên dụng (thiết bị phần cứng).

Cách thức hoạt động rất đơn giản:

- Người dùng gửi yêu cầu.
- AWS gửi thiết bị Snowball Edge đến địa chỉ người dùng.
- Người dùng sao chép dữ liệu vào thiết bị.
- Người dùng gửi trả thiết bị về AWS.
- AWS tải dữ liệu từ thiết bị vào đúng dịch vụ lưu trữ đích của tài khoản người dùng.

Ngoài lưu trữ đơn thuần, Snowball Edge còn **có khả năng tính toán (compute)**, cho phép **xử lý dữ liệu ngay trên thiết bị** trước khi gửi về AWS. Có 2 loại Snowball Edge:

- **Storage Optimized**: dung lượng lưu trữ 210 TB (SSD NVMe), CPU AMD 64 core, RAM 416 GB. Đây là cấu hình tại thời điểm viết bài.
- **Compute Optimized**: dung lượng lưu trữ 28 TB (SSD NVMe), CPU AMD 64 core, RAM 416 GB. Cấu hình tính toán giống Storage Optimized, chỉ ít dung lượng lưu trữ hơn, nhưng bù lại chi phí rẻ hơn.

---
## AWS DMS

**AWS Database Migration Service (AWS DMS):** là dịch vụ chuyên dụng để di chuyển **CSDL** từ hạ tầng nội bộ hoặc các nền tảng cloud khác lên AWS, và ngược lại từ AWS ra ngoài. Migrate **database** từ on-premise → AWS hoặc ngược lại.

![[Pasted image 20260513155002.png]]

Về cơ bản, DMS là 1 EC2 Instance chạy phần mềm sao chép dữ liệu (gọi là **Replication Instance**), thực hiện song song các tác vụ sao chép (**Replication Task**) từ nguồn đến đích.

Replication Instance kết nối đến CSDL nguồn và đích qua 2 **Endpoint** tương ứng. Người dùng cung cấp thông tin kết nối đến CSDL (như loại engine, hostname, port, username, password) cho cả 2 Endpoint. Một Endpoint có thể phục vụ nhiều task.

Cấu hình quan trọng nhất trong Replication task là **loại di chuyển (migration type)**. Có 3 loại:
- **Full Load**: di chuyển toàn bộ dữ liệu trong **một lần duy nhất**. Nhưng nếu có dữ liệu mới phát sinh trong quá trình di chuyển, sẽ không được cập nhật. Phù hợp cho các trường hợp di chuyển dữ liệu cũ, hay dữ liệu chỉ đọc (_read-only_).
- **CDC (Change Data Capture)**: theo dõi và sao chép các sự kiện **thay đổi dữ liệu** (insert, update, delete) trên CSDL nguồn sang đích. Phù hợp cho các trường hợp đã di chuyển sẵn lần đầu, cần đồng bộ liên tục. Cơ chế là theo dõi transaction log của CSDL nguồn và sao chép các thao tác sang CSDL đích.
- **Full Load + CDC**: kết hợp cả 2 phương pháp trên. Đầu tiên thực hiện full load để di chuyển dữ liệu lần đầu, trong lúc đó tiếp tục theo dõi và ghi lại các thay đổi dữ liệu, rồi cập nhật để đồng bộ dần. Phù hợp khi di chuyển CSDL lớn trong môi trường production, cần giảm tối đa downtime.

Với CSDL bên ngoài, DMS hỗ trợ nhiều loại engine phổ biến, như Oracle, SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, v.v. Bên trong AWS DMS hỗ trợ tất cả dịch vụ CSDL như RDS, Aurora, DynamoDB, RedShift, S3.

---
AWS Application Discovery Service 
AWS Application Migration Service 
AWS Migration Hub 
AWS Snow Family
AWS Transfer Family

---
# Networking and Content Delivery

## AWS Site-to-Site VPN 

**Site-to-Site VPN:** 
- dịch vụ của AWS cho phép thiết lập một VPN an toàn giữa mạng nội bộ (on-premise) và VPC trên AWS. Cơ chế đằng sau là dựa trên [[Computer Network Security#IPSec|IPSec]]
- Nó tạo ra một đường ống bảo mật (IPsec tunnel) giữa hai điểm:

**Virtual Private Gateway (VGW)** hoặc **Transit Gateway (TGW):** Là đầu nhận phía AWS gắn vào VPC.
- **VGW:** Dùng khi muốn kết nối VPN vào 1 VPC duy nhất.
- **TGW:** Dùng khi muốn kết nối VPN vào một mạng lưới gồm nhiều VPC khác nhau.

Nếu chỉ có **1 VPC** cần kết nối VPN: gắn một **Virtual Private Gateway** (VGW) vào VPC, sau đó kết nối với **Customer Gateway** (đại diện cho phía on-premise bên kia) để thiết lập VPN. VGW có khả năng phục hồi Region Resilience, trên thực tế được tự động triển khai trên nhiều AZ.

![[Pasted image 20260427221303.png]]

Nếu có **nhiều VPC** cần kết nối VPN với mạng nội bộ (on-premise): Sử dụng Transit Gateway

![[Pasted image 20260427221400.png]]

**Customer Gateway Device:** Là thiết bị VPN vật lý hoặc phần mềm ở phía mạng on-premise (ví dụ: Router Cisco, Juniper hoặc một server chạy StrongSwan).

**Custom Gateway:** Đây đơn giản là một tài nguyên trong AWS đại diện cho Customer Gateway Device, liên kết với Virtual Private Gateway hoặc Transit Gateway để thiết lập kết nối VPN.

**Giới hạn Băng thông**: Site-to-Site VPN có giới hạn băng thông tối đa 1.25 Gbps. Nếu cần băng thông (hoặc tốc độ) cao hơn, chọn Direct Connect.

**Tốc độ Triển khai**: thiết lập Site-to-Site VPN chỉ mất khoảng 30 phút - 1 giờ để hoàn thành nếu cấu hình đúng, **nhanh hơn nhiều** so với Direct Connect mất vài tuần để thiết lập.

Có thể kết hợp cả hai: dùng Site-to-Site VPN làm giải pháp dự phòng (backup) cho Direct Connect, đảm bảo kết nối luôn sẵn sàng khi Direct Connect gặp sự cố.

**VPN Connection:** Là thực thể kết nối CGW và VGW/TGW lại với nhau. Theo tiêu chuẩn của AWS, mỗi kết nối này sẽ có **2 đường tunnel** (đường ống) hoạt động song song để đảm bảo nếu một đường chết thì đường kia vẫn chạy.

**Routing (Định tuyến):** 
- **Static Routing:** người dùng phải tự định nghĩa thủ công các route, CIDR của mạng nội bộ vào cấu hình VPN cho AWS (đơn giản nhưng kém linh hoạt, thường dùng khi on-premise ít thay đổi).
- **Dynamic Routing:** sử dụng giao thức BGP (Border Gateway Protocol) để tự động "học" và update các route khả thi giữa AWS và on-premise. Cách này được khuyến khích hơn static routing, đặc biệt khi CIDR của mang nội bộ thay đổi thường xuyên

---
## AWS Client VPN 

Nếu Site-to-Site VPN là kết nối "Mạng với Mạng", thì Client VPN là kết nối **"Người dùng với Mạng"**. Dịch vụ này cực kỳ hữu ích cho những kỹ sư DevOps làm việc từ xa (Remote) cần truy cập vào các tài nguyên nội bộ trong VPC.

**Client VPN Endpoint:** Đây là "trạm dừng" tập trung trên AWS để tiếp nhận các kết nối từ người dùng.

**Authentication (Xác thực):** Bạn phải chọn cách xác minh danh tính người dùng:
- **Mutual Authentication (Dùng Certificate):** Bạn tạo ra CA, Server Cert và Client Cert. Sau đó, bạn import các Cert này vào **AWS Certificate Manager (ACM)**.
    
- **User-based (AD/SAML):** Dùng tài khoản/mật khẩu hoặc tích hợp với Google/Okta.

**Target Network Association:** Bạn chọn các **Subnet** trong VPC mà bạn muốn người dùng VPN có thể đi tới.

**Authorization Rules:** Các quy tắc phân quyền (ví dụ: User nhóm A chỉ được vào dải IP của Database, User nhóm B được vào dải IP của Web).

**Client Configuration File (.ovpn):** Sau khi cấu hình xong, AWS sẽ cho bạn tải một file cấu hình. Bạn gửi file này kèm theo **Client Certificate & Private Key** cho người dùng để họ cài vào phần mềm (như OpenVPN) và kết nối.

Cách thức hoạt động:

- Sử dụng giao thức **OpenVPN**.
    
- Người dùng cài đặt một phần mềm Client VPN trên máy tính cá nhân.
    
- Khi kết nối, một đường ống TLS bảo mật được thiết lập từ máy tính đến **Client VPN Endpoint** trong AWS.

---
## AWS Direct Connect 

Thông thường ta luôn mặc định sử dụng kết nối qua internet để truy cập các dịch vụ AWS --> Tuy nhiên, một số tổ chức, doanh nghiệp, việc sử dụng internet không đáp ứng được các yêu cầu hiệu suất, độ trễ, bảo mật --> giải pháp là Direct Connect (DX)

**Direct Connect**: là dịch vụ giúp thiết lập kết nối mạng chuyên dụng từ hạ tầng nội bộ (on-premise) trực tiếp đến AWS mà **không đi qua Internet**.

- DX hỗ trợ băng thông 1, 10, hoặc 100 Gbps. Cao hơn nhiều so với giới hạn 1.25 Gbps của Site-to-Site VPN. Tốc độ cao, độ trễ thấp, và ổn định là những lợi ích chính của DX so với VPN.
- **Thiết lập DX mất nhiều thời gian**, thường là vài tuần, do cần làm việc với trung tâm dữ liệu để thiết lập Cross Connect.
- Mặc định, **DX không mã hoá dữ liệu**.
- Nhắc lại, **DX không đi qua Internet**.

![[Pasted image 20260427223929.png]]

**DX Location:** một trung tâm dữ liệu mà AWS thuê để đặt thiết bị mạng của họ. AWS hiện có hơn 100 DX Location trên toàn cầu, đặt ở các thành phố lớn và trong các trung tâm dữ liệu lớn.

**Triển khai:**
- Mạng nội bộ phải được cài đặt ở DX Location, có thể tự triển khai hoặc thuê qua bên thứ ba. Cần ít nhất một **router** đặt trong một **cage** (lồng chứa máy chủ, đơn vị cho thuê trong trung tâm dữ liệu).
	
- AWS cũng thuê một cage khác trong cùng DX Location để đặt router (gọi là **DX Endpoint**). Router này sẽ kết nối đến hạ tầng AWS thông qua mạng riêng của họ, không qua Internet.
	
- Người dùng yêu cầu một LOA-CFA (_Letter of Authorization - Connecting Facility Assignment_) từ AWS, gửi đến trung tâm dữ liệu để **nối cáp quang từ Customer Router đến DX Endpoint**, gọi là **Cross Connect**.

Ở phía AWS, DX Endpoint kết nối đến hạ tầng cloud bằng **Virtual Interface (VIF)**. Có 3 loại VIF:
- **Private VIF**: 1 private VIF kết nối trực tiếp đến 1 VPC (nằm trong private network), thông qua Virtual Private Gateway giống như Site-to-Site VPN. Giao tiếp với tài nguyên trong VPC qua private IP.
	
- **Public VIF**: 1 public VIF kết nối đến tất cả dịch vụ AWS có endpoint công khai (nằm trong public network), như S3, DynamoDB, v.v. Nhắc lại, vẫn không đi qua Internet.
	
- **Transit VIF**: 1 transit VIF kết nối đến một Transit Gateway, để giao tiếp với tất cả VPC gắn vào Transit Gateway.

**Thiết kế High Availability cho Direct Connect:**

Các single point of failure của kiến trúc deploy ban đầu:
- Mạng nội bộ chỉ có một kết nối duy nhất đến DX Location. Nếu kết nối này gặp sự cố, toàn bộ kết nối đến AWS sẽ bị gián đoạn.
- Trong DX Location, _Cross Connect_ bản chất chỉ là một sợi cáp quang, hoàn toàn có thể gặp sự cố vật lý.

AWS sẽ tự đảm bảo kết nối từ DX Endpoint đến hạ tầng AWS cloud có tính HA cao.

Kể cả khi khắc phục 2 vấn đề trên, nhìn rộng hơn một chút, ta sẽ thấy 2 điểm yếu khác:
- DX Location cũng có thể gặp sự cố (dù xác suất nhỏ hơn nhiều), ví dụ như mất điện, hỏa hoạn, v.v.
- Hạ tầng nội bộ nếu chỉ đặt ở một ví trí địa lý duy nhất cũng là single point of failure.

Tổng kết lại, kiến trúc HA tốt nhất cho Direct Connect sẽ như sau:
- Ít nhất 2 địa điểm đặt hạ tầng nội bộ.
- Ít nhất 2 DX Location.
- Trong mỗi địa điểm đặt hạ tầng nội bộ, ít nhất 2 mạng nội bộ kết nối đến DX Location tương ứng.
- Trong mỗi DX Location, ít nhất 2 Cross Connect tương ứng với 2 mạng nội bộ.

Tất nhiên chi phí để triển khai kiến trúc HA này cao hơn nhiều so với kiến trúc tối thiểu, do AWS tính phí Direct Connect theo giờ (dù có dùng hay không) và theo lượng dữ liệu truyền ra khỏi AWS (_outbound data transfer_). Do đó, tùy yêu cầu về HA và ngân sách, có thể lựa chọn triển khai một phần hoặc toàn bộ kiến trúc HA này.

![[Pasted image 20260427224932.png]]


**Kết hợp Site-to-Site VPN và Direct Connect**: Có thể kết hợp VPN vào Direct Connect, cho 2 mục đích chính: **chuyển đổi dự phòng** (**failover**) và **mã hoá dữ liệu**.
- **Failover**: Nếu không có nhu cầu triển khai DX với kiến trúc HA cao, có thể sử dụng Site-to-Site VPN làm giải pháp dự phòng. DX là đường truyền chính để tận dụng tốc độ và băng thông cao, còn VPN sẽ là giải pháp dự phòng khi DX gặp sự cố, đảm bảo vẫn có thể kết nối đến AWS cho tới khi khắc phục xong.
![[Pasted image 20260427225213.png]]
- **Mã hóa:** Cả 3 loại VIF đều không mã hoá dữ liệu, vì vậy trong các trường hợp có yêu cầu bảo mật cao, có thể thiết lập VPN trên đường truyền Direct Connect để mã hoá dữ liệu **truyền từ DX Location tới AWS**. Phù hợp với tổ chức tài chính, chính phủ, đáp ứng compliance cao.
 ![[Pasted image 20260427225208.png]]

---
## Amazon CloudFront 

**CloudFront:**
AWS cung cấp dịch vụ CDN (Content Delivery Network), một mạng lưới máy chủ đặt tại nhiều vị trí địa lý khác nhau, nó lưu trữ các bản sao dữ liệu (hình ảnh, video, tài liệu, v.v.) trên các edge location, giúp giảm độ trễ khi người dùng truy xuất dữ liệu với khoảng cách gần nhất, tự động mã hóa data được gửi lên từ user, ...

**CloudFront Pricing:**
- No Up-front fee, người dùng chỉ trả tiền cho những gì sử dụng
- Lượng data transfer out to internet thực tế
- CloudFront function, Lambda@Edge
- Invalidation Request
- Real-time log
- Field level encrypt.

**Cơ chế hoạt động của CloudFront:** CloudFront hoạt động với hai tầng bộ nhớ đệm (cache) giữa client và máy chủ gốc (_**origin** server_). Khi client yêu cầu tài nguyên (tài liệu, hình ảnh, video, v.v.):
- DNS gửi yêu cầu đến **Edge Location** có độ trễ tới client thấp nhất (thường là gần nhất). Đây là tầng bộ nhớ đệm đầu tiên. Nếu tài nguyên có tại Edge Location, CloudFront trả ngay về cho client.
- Nếu tài nguyên không có tại Edge Location, yêu cầu được chuyển đến **Regional Edge Cache** (tầng bộ nhớ đệm thứ hai). Tương tự, nếu tài nguyên có tại đây (_cache hit_), CloudFront trả về Edge Location và lưu lại tại đây, sau đó trả về cho client. Các yêu cầu sau cho cùng tài nguyên sẽ được phục vụ ngay từ Edge Location (nếu tài nguyên vẫn chưa hết hạn).
- Nếu tài nguyên không có tại Regional Edge Cache, yêu cầu được chuyển đến máy chủ gốc. Tài nguyên được lấy từ origin server, trả về và lưu lại tại Regional Edge Cache và Edge Location, cuối cùng trả về cho client.


![[Pasted image 20260425230105.png]]

**Distribution:** 

là một cấu hình cụ thể mà người dùng tạo trong CloudFront, định nghĩa cách CloudFront sẽ phân phối nội dung:
- Dữ liệu gốc ở đâu (origin).
- Thiết lập bộ đệm (cache behavior).
- Vị trí Edge Location.
- Các thiết lập bảo mật và caching.
- v.v.

Khi tạo Distribution, CloudFront tự động cài đặt một số cấu hình cho Distribution, tuỳ theo loại Origin.

**Origin**: Trong CloudFront, đây là nơi lưu trữ dữ liệu gốc, có thể là: S3 bucket (dữ liệu tĩnh như ảnh, video, tài liệu, ...), web server (trên ec2 hoặc on-premise), Elastic Load Balancer, API Gateway, ...

**Origin Group**: là một nhóm Origin trong một Distribution, dùng để thiết lập dự phòng (_failover_). Khi tạo Origin Group, người dung chỉ định một Origin **chính** và một hoặc nhiều Origin **phụ**, cùng với **điều kiện chuyển đổi**, là các mã lỗi HTTP: 502, 503, 504, hoặc 404.

**Cache Behavior:** 
Một CloudFront distribution có thể có nhiều hơn một Origin server phía sau ==> Cần có cơ chế phân biệt request nào sẽ điều hướng tới đâu.

Cache Behavior cho phép định nghĩa request với các pattern khác nhau sẽ được forward tới các origin khác nhau.

Đây là tập hợp các quy tắc giúp xác định cách CloudFront xử lý yêu cầu từ client:
- **Path Pattern:** Là khuôn mẫu để xác định sẽ áp dụng Cache Behavior nào với yêu cầu tương ứng từ client. Khi khớp path pattern, CloudFront xử lý theo trình tự từ trên xuống dưới.
- **Origin và Origin Group:** Chỉ định Origin hoặc Origin Group mà CloudFront sẽ tương tác khi có yêu cầu khớp với Path Pattern.
- **Viewer Protocol Policy:** Kiểm tra giao thức của yêu cầu, và quyết định có cho phép yêu cầu đó hay không. Có ba lựa chọn:
	- **HTTP and HTTPS**: cho phép cả hai giao thức.
	- **Redirect HTTP to HTTPS:** nếu yêu cầu dùng HTTP, CloudFront sẽ tự động chuyển hướng sang HTTPS.
	- **HTTPS Only**: chỉ cho phép yêu cầu dùng HTTPS.
- **Allowed HTTP Methods**: Giới hạn các hành động mà người dùng có thể thực hiện: `GET`, `HEAD` (Chỉ đọc dữ liệu, thường dùng cho các nội dung tĩnh như hình ảnh, video, tài liệu trong S3), `GET`, `HEAD`, `OPTIONS`, `PUT`, `POST`, `PATCH`, `DELETE` (Cho phép cả đọc, cập nhật và xoá dữ liệu, thường dùng cho Origin API Gateway)
- **Restrict Viewer Access**: Client phải có quyền truy cập hợp lệ (qua Signed URL hoặc Signed Cookie) mới có thể lấy dữ liệu từ CloudFront.
- **Time to Live (TTL)**: Xác định thời gian dữ liệu được lưu trong bộ nhớ đệm tại Point of Presence và Regional Edge Cache trước khi hết hạn và cần lấy data lại từ Origin. Có ba tham số: Minimum TTL, Maximum TTL, Default TTL.

```ad-caution
title: Lưu ý
Khi setting cache behavior cần quan tâm tới thứ tự trước sau của các cache behavior, vì khi match 1 path rồi sẽ không đánh giá path tiếp theo.

```

**CloudFront Cache Policy:** định nghĩa cách CloudFront sẽ cache dữ liệu phục vụ content như thế nào đối với user. Ví dụ: thời gian content được cache, compress hay không?, forward cookies & query strings hay không?

**CloudFront Origin request policy:** định nghĩa cách CloudFront xử lý request tới origin. Khi user request content trên CloudFront, request được forward tới các origin như S3, EC2, ALB. Origin Request Policy cho phép modify request trước khi forward tới origin. Ví dụ: add/modify/remove header hoặc query string để optimize caching, tăng performance.

**Response headers policy:** giúp CloudFront tự động thêm, sửa hoặc xóa HTTP response headers khi CloudFront trả nội dung về cho client (trình duyệt).

**Point of Presence:** Là mạng lưới máy chủ đặt tại các thành phố lớn trên toàn cầu.
- **Edge Location**: tương tác trực tiếp với client.
- **Regional Edge Cache**: tầng bộ nhớ đệm thứ hai, nằm giữa Edge Location và Origin. Bản chất là một Edge Location có dung lượng lớn hơn. Nếu dữ liệu không có tại Edge Location, CloudFront sẽ kiểm tra tại Regional Edge Cache trước khi truy xuất từ Origin.

**Invalidation**:
- Thực tế, rất nhiều lúc khi Origin cập nhật dữ liệu mới, nhưng CloudFront vẫn dùng dữ liệu cũ để phục vụ client, do chưa hết hạn theo TTL --> dùng **Invalidation**
- Khi tạo invalidation, người dùng chỉ định các **Path** (ví dụ: `/*`, `/images/photo.jpg`) cần xoá khỏi bộ nhớ đệm. CloudFront sẽ xoá dữ liệu tương ứng tại tất cả Edge Location và Regional Edge Cache. Các yêu cầu tiếp theo cho các Path này sẽ được lấy từ Origin --> user sẽ lấy được data mới.
- Không thể xóa invalidation sau khi tạo.

**Edge Function:**
CloudFront hỗ trợ chạy mã nguồn để tuỳ chỉnh cách thức xử lý yêu cầu và phản hồi ngay tại Edge Location, giúp giảm độ trễ và tải cho Origin, khi một số xử lý có thể thực hiện ngay tại Edge Location. Mã nguồn này được gọi chung là **Edge Function**, gồm hai loại: Lambda@Edge và CloudFront Function.

**Lambda@Edge:**
Đây là phiên bản mở rộng của Lambda, chạy NodeJS và Python, được kích hoạt bởi 4 sự kiện sau:
- **Viewer Request**: sau khi CloudFront nhận yêu cầu từ client.
- **Origin Request**: trước khi CloudFront chuyển tiếp yêu cầu đến Origin (khi cache miss).
- **Origin Response**: sau khi CloudFront nhận được phản hồi từ Origin.
- **Viewer Response**: trước khi CloudFront trả phản hồi về cho client.

Có thể dùng Lambda@Edge để:
- Thêm/cập nhật HTTP Header trong yêu cầu và phản hồi.
- Xác thực ngay tại Edge Location.
- Chuyển hướng yêu cầu.

Khác với Lambda Function thông thường, Lambda@Edge chỉ có thời gian thực thi tối đa 30 giây.

![[Pasted image 20260425232618.png]]

**CloudFront Function**:
Là dạng Edge Function nằm trong CloudFront, khác với Lambda@Edge cần tích hợp với Lambda. CloudFront Function chỉ hỗ trợ JavaScript, và chỉ được kích hoạt bởi hai sự kiện:
- **Viewer Request**: sau khi CloudFront nhận yêu cầu từ client.
- **Viewer Response**: trước khi CloudFront trả phản hồi về cho client.

Cũng có thể dùng CloudFront Function để thêm/cập nhật HTTP Header, xác thực, chuyển hướng yêu cầu, tương tự Lambda@Edge. Tuy nhiên, CloudFront Function chỉ có gian thực thi tối đa dưới 1 mili giây, bộ nhớ và dung lượng lưu trữ cũng nhỏ hơn nhiều, nên chỉ phù hợp cho các tác vụ nhẹ.

**HTTPS trong CloudFront**
- Sử dụng [[Fundamentals of Computer Network#HTTPS Protocol|HTTPS protocol]] để mã hóa khi truyền tải dữ liệu từ client đến cloufront
- Sử dụng AWS ACM để tạo và quản lý SSL Certificate
- **HTTPS giữa Client và Edge Location**: 
	- Nếu CloudFront sử dụng default domain, nó sẽ tự động cài đặt SSL Certificate cho tên miền này tại tất cả Edge Location, không cần cấu hình gì thêm --> chọn _Viewer Protocol Policy_ là `Redirect HTTP to HTTPS` hoặc `HTTPS Only` để buộc Client sử dụng HTTPS.
	- Nếu sử dụng domain riêng (Alternate Domain Names), người dùng cần phải tự tạo SSL Certificate cho tên miền này từ ACM hoặc IAM Certificate Store, cũng có thể nhập SSL Certificate từ CA bên ngoài. Nếu tên miền được quản lý trong Route 53, AWS tự động tạo DNS CNAME Record cần thiết để xác thực.
- **HTTPS giữa Edge Location và Origin**: Lúc này CloudFront đóng vai trò là Client, Origin đóng vai trò là Server. Tại Origin cần có SSL Certificate hợp lệ
	- **Đối với S3 Bucket**: chỉ hỗ trợ HTTPS nếu dùng Bucket thông thường, nếu dùng Bucket làm website, không hỗ trợ HTTPS.
	- **Đối với AWS Service Origin** (như API Gateway, Elastic Load Balancer): có thể dùng SSL Certificate trong ACM hoặc IAM Certificate Store.
	- **Đối với Custom Origin** (server riêng): SSL Certificate cần được cấp bởi CA, không chấp nhận tự ký (self-signed).

![[Pasted image 20260425234905.png]]

**Origin Access Control - OAC**: 
OAC giúp ngăn chặn Client truy cập trực tiếp đến Origin. Khi OAC được kích hoạt, tất cả yêu cầu từ Client đến Origin đều phải qua CloudFront. 

OAC có thể áp dụng cho tất cả các loại Origin, nhưng phổ biến nhất là với S3 Bucket. Cơ chế cũng khá đơn giản: Tạo OAC trên CloudFront --> liên kết OAC với Origin tương ứng --> AWS tạo một Bucket Policy để cho phép CloudFront truy cập S3 Bucket (Explicit Allow) --> Sao chép Bucket Policy đó vào S3 Bucket. Khi này, chỉ có CloudFront mới có quyền truy cập S3 Bucket, Client không thể truy cập trực tiếp nữa

**Signed URL và Signed Cookie**:
Nhiều dịch vụ Internet cung cấp nội dung trả phí dành riêng cho một nhóm người dùng (_paywall_), cần kiểm soát quyền truy cập nội dung đó và CloudFront hỗ trợ hai cơ chế để làm việc này: **Signed URL** và **Signed Cookie**. Chúng đều dựa trên cơ chế chữ ký số (_digital signature_) để xác thực quyền truy cập nội dung.

- **Signed URL**: một URL chứa chữ ký số, cho phép truy cập **từng tệp đơn lẻ**. 
- **Signed Cookie**: dùng khi **không muốn thay đổi URL gốc**, hoặc muốn cấp quyền truy cập cho **nhiều tệp cùng lúc**. Sau khi xác nhận người dùng có quyền truy cập nội dung, ứng dụng gửi kèm Cookie chứa chữ ký số đến trình duyệt của người dùng. Cookie này được trình duyệt gửi kèm trong các yêu cầu tới CloudFront.

**Cơ chế hoạt động** như sau:
1. Đầu tiên, nên tạo OAC để ngăn chặn truy cập trực tiếp đến Origin.
2. Tạo cặp _public - private key_. Private key dùng để ký số URL hoặc Cookie, public key dùng để xác thực chữ ký số. Tải **public key** lên CloudFront. Giữ lại **private key** để sử dụng trong mã nguồn.
3. Trong Distribution, chỉ định _trusted key group_ hoặc _trusted signer_ là một hoặc nhiều public key đã tải lên.
4. **Tại ứng dụng (origin)**, tự xác thực quyền truy cập dữ liệu của người dùng. Nếu được phép, tạo **Signed URL** hoặc **Signed Cookie** bằng cách dùng private key để ký số đường dẫn tới dữ liệu. Gửi Signed URL hoặc Signed Cookie cho người dùng.
5. Người dùng gửi yêu cầu tới CloudFront kèm theo Signed URL hoặc Signed Cookie. CloudFront xác thực chữ ký số bằng public key đã chỉ định trong Distribution. Nếu hợp lệ, CloudFront lấy dữ liệu từ Origin và trả về cho người dùng.

---
## Elastic Load Balancing (ELB) 

**Load balancer:** 
Trong các hệ thống lớn với lượng truy cập cao, một bài toán cần giải quyết là phân phối tải giữa các máy chủ, gọi là _Load Balancing_, rất quan trọng để đảm bảo tính sẵn sàng cao (_High Availability_), Scalability, High security

Trên AWS, Elastic Load Balancer (ELB) tự động phân phối lưu lượng mạng đến nhiều tài nguyên đích (gọi là **target**)

Một ELB thường được triển khai trên nhiều AZ, điều phối lưu lượng truy cập tới các _registered target_. ELB tạo một **LB Node** trong mỗi AZ. Các Node này sẽ phân phối lưu lượng đến các tài nguyên đích trong AZ tương ứng.

Khi client gửi một yêu cầu đến ELB, Domain Name của ELB sẽ được phân giải thành địa chỉ IP của các LB Node. Client tự quyết định gửi yêu cầu đến LB Node nào. LB Node tiếp nhận yêu cầu sẽ chuyển tiếp đến một healthy target do nó quản lý. Mỗi loại ELB sử dụng các thuật toán phân phối tải khác nhau.

Tài nguyên đích của ELB thường gặp nhất là EC2 Instance, đặc biệt là thông qua các Auto Scaling Group (ASG).
![[Pasted image 20260423104232.png]]

**Các target:**
- EC2 instance
- IP Address của server
- Load balancer khác
- Lambda function

**Healthy target:** ELB cũng tự động theo dõi tình trạng của các tài nguyên đích, đảm bảo chỉ phân phối lưu lượng đến các tài nguyên đang hoạt động ổn định (healthy)

**single point of failure:** Khi một sự cố xảy ra ở một thành phần nào đó có thể dẫn đến hệ thống bị dừng hoạt động, không thể phục vụ người dùng, ta gọi đó là single point of failure.

**AWS ELB có 2 chế độ kết nối:**
- **Internet-facing**: ELB có public IP, có thể truy cập từ Internet. Có thể phân phối tải đến tài nguyên nằm trong cả public và private subnet.
- **Internal**: ELB chỉ có private IP, chỉ truy cập được từ trong cùng 1 VPC hoặc qua VPN/Direct Connect từ on-premise. Chỉ phân phối tải đến tài nguyên nằm trong private subnet.
==> Cả hai loại ELB này đều kết nối với tài nguyên đích bằng private IP.

**Cross-Zone Load Balancing**:
![[Pasted image 20260423103505.png]]

Giả sử ta có một ELB trên 2 AZ, tức có 2 LB Node. Tài nguyên đích ở AZ 1 là 2 EC2 Instance, ở AZ 2 là 4 EC2 Instance, như hình trên. So sánh khi cross-zone load balancing bật và tắt

Như vậy, **cross-zone load balancing** giúp phân phối tải đồng đều giữa tài nguyên trong các AZ khác nhau, nên dùng khi số lượng tài nguyên ở các AZ không đồng đều.

**Type of Load Balancer**

**Application Load Balancer:**
- Hoạt động ở Layer 7 trong mô hình OSI
- ALB chỉ phân phối tải của giao thức HTTP/HTTPS, các giao thức tầng dưới như TCP/UDP không được hỗ trợ.
- Sử dụng thuật toán round-robin để phân phối tải.
- **Listener**: “lắng nghe” các yêu cầu từ client trên một cổng (port, từ 1-65535) và giao thức đã cấu hình (HTTP/HTTPS), Mỗi ALB cần **ít nhất một** Listener.
- **Target Group**: là nhóm các tài nguyên đích nhận lưu lượng từ ALB khi thoả mãn các điều kiện trong Rule. Mỗi ALB có thể có **nhiều** Target Group, nhưng một Target Group chỉ thuộc về một ALB. Target group có nhiệm vụ health check để phát hiện và loại bỏ target un-healthy.
- **Rule**: tập hợp các quy tắc trên Listener để xác định phân phối tải tới Target Group nào. Một Listener có thể có nhiều Rule, đánh giá theo mức độ ưu tiên.

![[AWS Cloud-1776916700978.webp]]


**Network Load Balancer:**
- NLB hoạt động ở tầng vận chuyển (transport layer) (Layer 4) trong mô hình OSI
- hỗ trợ các giao thức TCP, UDP, hay QUIC.
- Sử dụng thuật toán flow hash
- NLB cũng có các thành phần chính tương tự ALB: Listener, Target Group, và Rule.
- NLB không thể phân tích nội dung gói tin như ALB, nên không thể sử dụng các điều kiện phức tạp trong Rule để định tuyến lưu lượng.
- Thường NLB chỉ đơn giản chuyển tiếp yêu cầu đến Target Group phù hợp.
- Tuy không thể phân tích nội dung gói tin, một ưu điểm lớn bù lại là NLB có tốc độ nhanh hơn, độ trễ thấp hơn ALB rất nhiều, chính vì xử lý ít phức tạp hơn.
- NLB hỗ trợ **IP tĩnh (Elastic IP)**, phù hợp cho các ứng dụng cần địa chỉ IP cố định.

**Classic Load Balancer** (phiên bản cũ, ít được sử dụng hơn hiện nay)

**Gateway Load Balancer** (khó hiểu nhất, trong thực tế ít sử dụng nhất, tốn chi phí nhất): 
- Sử dụng nếu cần tích hợp các chức năng bảo mật được cung cấp bởi bên thứ ba, như chống Firewall, DDoS, botnet, hệ thống phát hiện và ngăn ngừa xâm nhập v.v.
- Hoạt động trên layer 3 và 4 của OSI model
- Sử dụng thuật toán flow hash

![[AWS Cloud-1776917220412.webp]]

**Load Balancer tính phí thế nào**
- Tính phí theo giờ, giá phụ thuộc vào region
- Dựa trên số lượng request, lượng data transfer qua Load Balancer (quy đổi thành Load Balancer Capacity Units - LCUs)

**Trust store:**
- Tập hợp các **CA certificates (Certificate Authority)** mà Load Balancer **tin tưởng**.
- Dùng để **xác thực client certificate** khi client kết nối vào
- Trust store được dùng khi bật **mTLS trên ALB**
- Workflow: Client gửi request HTTPS đến ALB --> ALB yêu cầu client gửi **client certificate** --> ALB kiểm tra certificate đó có được ký bởi CA nằm trong **trust store** không, có hợp lệ không (chưa hết hạn, đúng format, v.v.) --> Nếu hợp lệ thì cho phép truy cập và ngược lại.

---
## AWS Global Accelerator

**AWS Global Accelerator** là dịch vụ sử dụng mạng backbone toàn cầu của AWS (thông qua mạng lưới AWS Global Network thay vì đi qua mạng Internet công cộng đầy tắc nghẽn) để tăng tốc truy cập ứng dụng bằng cách định tuyến traffic qua đường đi tối ưu nhất.

Hiểu đơn giản:
- User → vào **IP tĩnh (static IP) của AWS**
- AWS → route qua **network nội bộ tốc độ cao**
- → đến endpoint (ALB, NLB, EC2)

**Fixed Entry Point**: Khi tạo Accelerator, Global Accelerator cung cấp 2 static IP toàn cầu (Static Anycast IPs). Những IP này không đổi ngay cả khi bạn thay đổi các tài nguyên phía sau (Backend).

**Anycast IP**: Một địa chỉ IP duy nhất nhưng được phát quảng bá (broadcast) từ nhiều Edge Location trên thế giới. Người dùng sẽ luôn kết nối tới Edge Location gần nhất.

**AWS Global Network:** Traffic đi qua **backbone network của AWS**, không đi qua internet public, điều này giúp giảm: latency, packet loss, jitter

**Endpoint groups:** đại diện cho 1 Region, AWS Global Accelerator sử dụng anycast IP toàn cầu để route traffic đến endpoint group gần nhất.

**Accelerator:** entry point chứa static IP (static anycast IP)

**Listener**: Hỗ trợ nhiều giao thức: HTTP/HTTPS, TCP và UDP, ...

**Endpoint:** chính là resource được Accelerator điều hướng tới, ví dụ: ALB, NLB, EC2, Elastic IP

**Cách hoạt động:** 
1. **Ingress:** Người dùng kết nối tới 1 trong 2 IP tĩnh tại Edge Location gần họ nhất.
2. **AWS Backbone:** Từ Edge Location, dữ liệu đi qua đường truyền riêng tốc độ cao của AWS để tới vùng (Region) đặt ứng dụng.
3. **Endpoints:** Accelerator điều hướng lưu lượng tới các tài nguyên như: ALB, NLB, EC2 instance, Elastic IP

**So sánh:**

| **Đặc điểm**       | **AWS Global Accelerator**                       | **Amazon CloudFront**                             |
| ------------------ | ------------------------------------------------ | ------------------------------------------------- |
| **Mục đích chính** | Tối ưu hóa **đường truyền mạng** (Network path). | Tối ưu hóa **nội dung** qua bộ nhớ đệm (Caching). |
| **Giao thức**      | Hỗ trợ cả **TCP và UDP**.                        | Chủ yếu là **HTTP/HTTPS**.                        |
| **Caching**        | **Không** có bộ nhớ đệm.                         | Có bộ nhớ đệm tại Edge Locations.                 |
| **Điểm mạnh**      | Gaming, VoIP, IoT, hoặc web yêu cầu **IP tĩnh**. | Video streaming, website tĩnh (S3), web động.     |
| **Layer (OSI)**    | Hoạt động ở **Layer 4** (Network/Transport).     | Hoạt động ở **Layer 7** (Application).            |

---
## AWS PrivateLink 

**PrivateLink:**
- Thông thường, muốn các dịch vụ bên trong VPC kết nối ra bên ngoài Internet/Public Network --> cần Internet Gateway và cả Nat Gateway cho private subnet.
- Nhưng cách trên phải thiết lập kết nối qua mạng Internet --> bảo mật kém.
- Muốn bảo mật hơn, chỉ thông qua mạng của AWS --> PrivateLink
- PrivateLink cho phép kết nối từ trong VPC (cả public và private subnet) thông qua 4 loại VPC Endpoint sau:
	- **VPC Interface Endpoint**: kết nối đến các dịch vụ AWS, dịch vụ chạy trong VPC khác (cùng hoặc khác tài khoản AWS), dịch vụ SaaS (_Software as a Service_) của bên thứ ba trên AWS Marketplace.
	- **Gateway Load Balancer Endpoint**: kết nối đến các dịch vụ bảo mật mạng (firewall, IDS/IPS).
	- **VPC Resource Endpoint:** kết nối đến các tài nguyên trong VPC khác hoặc on-premise (như CSDL, EC2 Instance, DNS, địa chỉ IP, v.v.).
	- **VPC Service Network Endpoint**: tích hợp với AWS Lattice để kết nối và quản lý tài nguyên trong nhiều VPC.
- Trong đó, hay sử dụng nhất là Interface Endpoint.

![[Pasted image 20260427190926.png]]

**VPC Interface Endpoint**:
- Có thể dùng Interface Endpoint kết nối đến hầu hết các dịch vụ AWS.
- Bản chất, khi tạo Interface Endpoint để đi tới 1 dịch vụ đích (S3, API Gateway, ...), AWS sẽ tạo ra một **Elastic Network Interface (ENI)** với một **Private IP** từ dải CIDR của Subnet, và một DNS được sử dụng để phân giải domain của dịch vụ đích thành private IP của ENI trong subnet. Vì vậy, các dịch vụ trong VPC kết nối tới các dịch vụ bên ngoài thông qua Private IP của ENI.
- Chi phí: trả phí theo giờ cho mỗi endpoint và phí xử lý data.
- Security: dùng Security Group để kiểm soát traffic

![[Pasted image 20260427193220.png]]

**VPC Gateway Endpoint**
- Ra mắt trước Private Link, không dùng ENI và DNS như Private Link mà hoạt động như 1 đường hầm nối từ VPC đến dịch vụ đích.
- Sử dụng route table để kết nối ra bên ngoài VPC.
- Khi tạo Gateway Endpoint cho một subnet, AWS tự động thêm một route (destination là dải cidr đích đến & target là gateway endpoint id) trong route table của subnet đó
- Gateway Endpoint chỉ hỗ trợ kết nối đến S3 và DynamoDB
- Chi phí: miễn phí
- Security: Dùng Endpoint Policy để kiểm soát ai quyền truy cập.

![[Pasted image 20260427193455.png]]

---
## Amazon Route 53 

**Route 53:** Đây là dịch vụ DNS, có 3 chức năng chính:
- **Register Domain name**: Đăng ký mua và quản lý tên miền với Hosted Zone.
- **DNS Routing**: Định tuyến DNS tới tài nguyên trong và ngoài AWS
- **Health Checking**: Kiểm tra trạng thái tài nguyên


![[Pasted image 20260426150442.png]]

**Hosted Zone**: 
Một hosted zone đại diện cho một tên miền hoặc một tên miền con trong hệ thống DNS,  là vùng lưu trữ các DNS Record cho một tên miền cụ thể, quyết định cách người dùng muốn định tuyến tên miền đó trên internet.

Khi đăng ký tên miền mới hoặc chuyển tên miền đang có từ một nhà cung cấp khác (gọi là _registrar_) về Route 53, một Hosted Zone sẽ được tạo cho tên miền đó, được đặt tên giống hệt tên miền.

Có hai loại Hosted Zone:
- **Public Hosted Zone**: Quản lý DNS Record cho tên miền công khai trên Internet. Có thể truy cập từ cả Internet và VPC.
- **Private Hosted Zone**: Quản lý DNS Record cho tên miền được sử dụng trong VPC, chỉ có thể truy cập từ VPC.

Với mỗi Hosted Zone, Route 53 sẽ tạo 4 Authoritative Name Server, với 4 NS Record tương ứng, đảm bảo tính sẵn sàng cao.

**DNS Record:** các định nghĩa cấu hình trong hệ thống DNS, dùng để **ánh xạ tên miền (domain)** sang các thông tin cụ thể như địa chỉ IP, mail server, hoặc dịch vụ khác. Các loại DNS Record phổ biến:

- **A Record**: trỏ tên miền tới địa chỉ IPv4.
- **AAAA Record**: trỏ tên miền tới địa chỉ IPv6.
- **CNAME Record** (Canonical Name Record): tạo **bí danh (alias) cho một domain hoặc subdomain**, trỏ nó đến một domain name khác (được gọi là canonical domain) thay vì trỏ trực tiếp đến địa chỉ IP. Lưu ý, CNAME **không nên** áp dụng cho tên miền chính (canonical domain). 
- **NS Record**: xác định Authoritative Name Server đang lưu trữ IP của tên miền.
- **MX Record** (Mail Exchanger Record): xác định máy chủ nhận email của tên miền.
- **TXT Record** (Text Record): lưu trữ dữ liệu văn bản, thường dùng để xác thực quyền sở hữu tên miền hoặc cấu hình bảo mật email (SPF, DKIM).
- **SRV Record** (Service Record): Xác định vị trí và cấu hình dịch vụ cụ thể trên mạng. Nó được sử dụng chủ yếu trong việc xác định các máy chủ chịu trách nhiệm cho các dịch vụ như VoIP (Voice over IP) và IM (Instant Messaging)
- **PTR Record (Pointer Record)**: Sử dụng để thực hiện ánh xạ địa chỉ IP thành tên miền. Nó được sử dụng chủ yếu trong việc xác định tên miền từ một địa chỉ IP cụ thể.

**Alias Record:**

Theo quy tắc chung của DNS, CNAME không thể áp dụng cho tên miền chính, muốn trỏ tên miền này tới các dịch vụ **AWS** (S3, API Gateway, ELB) ==> Route 53 hỗ trợ **Alias Record**.

Alias là một trường đặc biệt trong DNS Record của Route 53, cho phép trỏ một tên miền (**kể cả tên miền chính**) tới tài nguyên AWS. Nếu là tên miền phụ, Alias Record tương đương với CNAME. Lưu ý, Alias chỉ áp dụng cho tài nguyên AWS, còn CNAME có thể trỏ tới bất kỳ đâu.

Khi sử dụng Alias (hoàn toàn miễn phí), Route 53 sẽ tự động cập nhật địa chỉ IP của dịch vụ AWS đích khi có thay đổi.

**Health Check**

Health Check theo dõi trạng thái hoạt động của các tài nguyên (máy chủ web, ứng dụng, v.v.). Một Health Check định kỳ (mặc định mỗi 30 giây) gửi yêu cầu đến tài nguyên được giám sát, đánh giá phản hồi để xác định trạng thái: **Healthy** (hoạt động tốt) hoặc **Unhealthy** (không hoạt động).

Trong Route 53, tài nguyên được giám sát có thể là:
- Một Endpoint (tên miền hoặc IP Address)
- Một Health Check khác
- Một CloudWatch Alarm (trạng thái của alarm quyết định trạng thái của Health Check)

Tiêu chí đánh giá trạng thái của Health Check: 
- Response Time, Số lần phản hồi liên tiếp (cao hơn ngưỡng --> Unhealthy)
- Tổng hợp kết quả từ nhiều Health Check khác

Các loại Health Check phổ biến:
- TCP: kiểm tra kết nối TCP
- HTTP/HTTPS: kiểm tra trạng thái phản hồi, phải trả về mã `2xx` hoặc `3xx` trong 2 giây.
- HTTP/HTTPS với String Matching: ngoài mã phản hồi thành công, trong response phải chứa một chuỗi ký tự xác định.

**DNS Routing:** Một tên miền có thể trỏ tới **nhiều** địa chỉ IP, khi phân giải tên miền, việc lựa chọn trả về IP nào được gọi là DNS Routing

**Simple Routing**:
- trực tiếp trỏ tên miền tới một hoặc nhiều IP của tài nguyên.
- Trong cùng 1 DNS Record, ta có thể khai báo nhiều IP address, khi phân giải tên miền, DNS Resolver sẽ trả về tất cả các IP này cho client. Client sẽ phải tự chọn 1 IP để kết nối.
- Lưu ý: các IP trong Simple Routing không được **Health Check**, nếu 1 IP không khả dụng, client sẽ tự xử lý.
- Usecase: Tên miền chỉ trỏ tới **một tài nguyên duy nhất** (tài nguyên này có thể nằm trên nhiều server), muốn phân phối tải đơn giản và không cần kiểm tra trạng thái.

**Ví dụ**, ta có tên miền `awscoban.com` trong Hosted Zone, và 3 máy chủ cho trang web tại 3 IPv4 `10.0.2.10`, `10.0.2.11`, `10.0.2.12`. Ta tạo một tệp cấu hình dạng JSON (ví dụ: `simple_routing.json`). Sau đó, dùng file cấu hình này để tạo 1 DNS Record Type A trong Hosted Zone của tên miền.

```json title:simple_routing.json
{
  "Comment": "Simple Routing với nhiều IP cho một tên miền",
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "awscoban.com",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [
          { "Value": "10.0.2.10" },
          { "Value": "10.0.2.11" },
          { "Value": "10.0.2.12" }
        ]
      }
    }
  ]
}
```

**Failover Routing**:
- Đây là kiểu định tuyến giúp chuyển đổi dự phòng (_failover_) sang tài nguyên phụ khi tài nguyên chính ở trạng thái Unhealthy.
- cho phép trỏ tên miền tới hai tài nguyên: chính (**Primary**) và phụ (**Secondary**).
- Cấu hình phổ biến của Failover Routing là **Active-Passive Failover**: trong đó, một tài nguyên chính phục vụ hầu hết nhu cầu (_active_), và một tài nguyên phụ được kích hoạt khi tài nguyên chính gặp sự cố (_passive_).
- Usecase: tài nguyên chính là máy chủ web, tài nguyên phụ là một trang web tĩnh (_static website_) hiển thị nội dung cố định.

**Ví dụ**, dưới đây là cấu hình JSON cho DNS Record sử dụng Failover Routing, trỏ tên miền `awscoban.com` tới máy chủ web chính tại một IP   (A Record), và tới tài nguyên phụ là một S3 Bucket được cấu hình làm trang web tĩnh (Alias Record)

```json
{
  "Comment": "Dùng Failover Routing cho Active-Passive Failover",
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "awscoban.com",
        "Type": "A",
        "SetIdentifier": "PrimaryServer",
        "Failover": "PRIMARY",
        "TTL": 60,
        "ResourceRecords": [{ "Value": "10.0.2.10" }],
        "HealthCheckId": "abcdef12-3456-7890-abcd-ef1234567890"
      }
    },
    {   
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "awscoban.com",
        "Type": "A",
        "SetIdentifier": "S3FailoverPage",
        "Failover": "SECONDARY",
        "AliasTarget": {
          "HostedZoneId": "Z3AQBSTGFYJSTF",
          "DNSName": "s3-website-us-east-1.amazonaws.com",
          "EvaluateTargetHealth": false
        }
      }
    }  
]}
```

**Geolocation Routing**:
- một kiểu định tuyến dựa trên vị trí địa lý của người dùng.
- mỗi DNS Record sẽ có thêm thông tin về khu vực địa lý: châu lục, quốc gia, tiểu bang (áp dụng cho Hoa Kỳ).
- Trong quá trình phân giải tên miền, Route 53 xác định vị trí địa lý của client (dựa trên địa chỉ IP), và tìm DNS Record xem có: cùng tiều bang, cùng quốc gia hoặc cùng châu lục.
- Usecase: hữu ích khi muốn cung cấp nội dung phù hợp với từng khu vực (cùng ngôn ngữ bản địa, tuân thủ compliance của từng quốc gia).
- Lưu ý: Geolocation Routing **không phải trả về Record gần nhất**, mà trả về nội dung phù hợp của mỗi khu vực.

**Geoproximity Routing**:
- kiểu định tuyến dựa trên **khoảng cách địa lý** (_proximity_) giữa người dùng và tài nguyên.
- Khi tạo DNS Record, ta chỉ định vị trí địa lý của tài nguyên dựa vào:
	- Nếu là tài nguyên AWS, vị trí là Region.
	- Nếu không phải tài nguyên AWS, vị trí là kinh độ và vĩ độ.
- Kiểu định tuyến này không chỉ dựa vào mỗi khoảng cách nhỏ nhất giữa client và tài nguyên, mà còn dựa vào tham số **bias** (dương hoặc âm, route tới tài nguyên nhiều hơn hay ít hơn) với công thức tính khoảng cách hiệu dụng như sau: 
```
Khoảng cách hiệu dụng = Khoảng cách thực tế * [1 - (bias/100)]
```

**Latency Routing:** định tuyến theo độ trễ. Áp dụng khi triển khai ứng dụng ở nhiều Region khác nhau, muốn người dùng kết nối tới tài nguyên ở Region có độ trễ thấp nhất.

**IP Routing:** định tuyến dựa trên IP của người dùng (do dựa vào public IP nên không áp dụng cho private hosted zone). Dùng khi muốn điều hướng người dùng từ một nhà cung cấp dịch vụ Internet (ISP) cụ thể (xác định bằng dải IP) tới một tài nguyên nhất định.

**Multivalue Answer Routing**: Khác với Simple Routing chỉ cho phép **tạo 1 DNS Record** với cùng `Name` và `Type`, dù vẫn có thể có nhiều `Value` (là IP), Multivalue Answer Routing cho phép **tạo nhiều DNS Record** với cùng `Name` và `Type`. 

Hơn nữa, mỗi Record có thể kèm theo một Health Check. Khi phân giải tên miền, Route 53 sẽ trả về **tối đa 8 IP** trong Record có trạng thái **Healthy**. Nếu tất cả Record đều **Unhealthy**, Route 53 trả về 8 IP để client tự xử lý.

Việc trả về nhiều IP cũng giúp phân phối tải giữa các tài nguyên, tuy nhiên, Multivalue Answer Routing không phải là một cơ chế cân bằng tải thực thụ như Elastic Load Balancer.

Ví dụ:

| Name         | Type | Value     | Set ID  | Health Check |
| ------------ | ---- | --------- | ------- | ------------ |
| awscoban.com | A    | 10.0.0.11 | Server1 | HC-1         |
| awscoban.com | A    | 10.0.0.12 | Server2 | HC-2         |
| awscoban.com | A    | 10.0.0.13 | Server3 | HC-3         |

**Weight Routing:** Đây là dạng tổng quát hơn của Multivalue Answer Routing, trong đó mỗi DNS Record có thêm trọng số. Khi phân giải tên miền, Route 53 sẽ sử dụng trọng số này để xác định lựa chọn Record nào. Ví dụ:

| Name         | Type | Value     | Set ID  | Health Check | Weight |
| ------------ | ---- | --------- | ------- | ------------ | ------ |
| awscoban.com | A    | 10.0.0.11 | Server1 | HC-1         | 20     |
| awscoban.com | A    | 10.0.0.12 | Server2 | HC-2         | 30     |
| awscoban.com | A    | 10.0.0.13 | Server3 | HC-3         | 50     |

Máy chủ ở IP `10.0.0.11` sẽ nhận: 20 / (20+30+50) = 20% lưu lượng truy cập tới server.

Cách định tuyến này hữu ích khi muốn phân phối tải đơn giản, hoặc dùng cho thử nghiệm phiên bản mới.

**Route 53 + cấu hình route tới 1 IPv4:**
- Đăng ký 1 domain từ 1 **_Domain Registrar_** (nhà đăng ký tên miền)
- Tạo 1 hosted zone public, sau khi tạo xong nó sẽ cung cấp 2 record type NS và SOA, chú ý tới record type NS --> lấy các name server do record type NS của Route 53 cung cấp và dán nó vào cấu hình name server bên Domain Registrar --> Lưu ý sau khi update name server cần propagation trong khoảng 5 phút → 48 giờ.
- tạo record Type A (route tới 1 IPv4) và gán value là địa chỉ IPv4 public
- Lưu ý: do mới tạo record nên 1 số domain name server nội bộ chưa kịp cập nhập nên hãy dùng dns của google trên máy của mình để có thể dùng được domain để test
- Vì không có SSL nên domain hiện tại là http.

**Route 53 + CloudFront** (vì cloudfront yêu cầu domain phải có SSL nên phải tạo certificate)
- Tạo 1 record type CNAME với value là distribution domain của cloudfront
- Tạo Certificate từ AWS Certificate Manager (ACM). Lưu ý: Theo quy ước của Amazon, Certificate muốn gán được cho CloudFront phải được tạo ở region **Virginia** (vì CloudFront là một dịch vụ Global). Trong dự án thực tế ta sẽ tạo 2 certificate, 1 nằm ở region cùng với các resource vd Singapore để assign cho ALB và 1 nằm ở Virginia để assign cho CloudFront (tất nhiên phải cùng tên miền). --> có thể dùng https.
- sau khi tạo certificate nó sẽ cung cấp CNAME name và CNAME value, từ 2 giá trị này tạo 1 record CNAME ở Route 53 để xác nhận mình là chủ sở hữu của tên miền đã đăng ký certificate này. (hoặc có thể xuất file csv nếu domain không phải do Route 53 quản lý)
- Khai báo domain của record type CNAME ở bên cấu hình distribution domain, chọn certificate vừa tạo.
- Lưu ý: khi tạo record thì nên bỏ hết các đuôi ở đằng sau domain (value của record) ví dụ: "/index.html" trong `domain.vn/index.html`

**Route 53 pricing**:
- Giá của tên miền (khác nhau tuỳ đuôi vd .com, .net, .click...sẽ có phí thường niên khác nhau)
- Hosted zone: $0.5/month (chỉ cần tạo là đã mất 0.5 usd của tháng đó)
- Query: vd $0.4/1M query standard, $0.6/1M query latency. 
- Health check: $0.5/health check/month.

---
## Amazon VPC 

**Public Network:**
- Đây là vùng mạng có kết nối với Internet.
- Các dịch vụ AWS (S3, API Gateway, CloudFront) trong vùng này có public endpoint và DNS, **có thể truy cập từ Internet**. Lưu ý rằng, mặc dù gọi là “_public_”, nhưng chỉ các danh tính được cấp quyền mới có thể truy cập các dịch vụ AWS đó.
- 2 điều kiện: bật **"Auto-assign public IPv4 address = Yes"** + route tới internet gateway

**Private Network**:
- Đây là vùng mạng chính thường được sử dụng trong AWS, bao gồm một hoặc nhiều mạng nội bộ ảo của AWS, gọi là VPC (Virtual Private Cloud).
- Mặc định các VPC không thể kết nối lẫn nhau trừ khi cấu hình thêm (VPN, Direct Connect), chúng cũng hoàn toàn **cô lập** với bên ngoài, trừ khi được gán thêm **Internet Gateway** và cấu hình định tuyến phù hợp để kết nối với các dịch vụ trong Public Network (có thể dùng VPC Endpoint thay vì đi ra Internet) và Internet.

![[Pasted image 20260427190241.png]]

**Subnet**: là một phân đoạn mạng nhỏ hơn được chia từ một mạng lớn hơn. Mỗi subnet được xác định bởi một cụm CIDR con (sub-CIDR) của cụm CIDR lớn hơn.

**VPC (Virtual Private Cloud):** là dịch vụ mạng ảo trong AWS. Mỗi VPC thuộc về một tài khoản AWS và một Region, tách biệt khỏi môi trường bên ngoài trừ khi được cấu hình cho phép kết nối. Đây là dịch vụ có mức độ phục hồi Region Resilience.

**Default VPC:** Trong mỗi Region ở mỗi tài khoản AWS, có sẵn **một** VPC mặc định (default VPC), có thể xoá và tạo lại. CIDR của VPC mặc định luôn luôn là `172.31.0.0/16`, **giống nhau ở tất cả các tài khoản và tất cả các Region**.

**Vấn đề:** các VPC có thể có CIDR giống nhau vì các VPC hoàn toàn cô lập với nhau. Vấn đề thực sự xảy ra khi chúng được kết nối lẫn nhau sẽ gây trùng lặp, conflic ==> Cũng vì lý do này, ta không thể kết nối 2 VPC mặc định với nhau ==> Khi đó, cần tự thiết kế VPC với CIDR riêng biệt, gọi là VPC tùy chỉnh (**custom VPC**)

**VPC Subnet**:
- Mỗi VPC (default or custom) có thể được chia thành nhiều subnet. **Mỗi subnet thuộc về một AZ** trong Region của VPC đó, và có mức độ phục hồi AZ Resilience.
- CIDR của mỗi subnet là tập con trong CIDR của VPC, nhưng **không thể trùng lặp** với CIDR của subnet khác trong cùng VPC, do các subnet trong cùng VPC **có thể giao tiếp với nhau**, nên cần dùng CIDR con khác nhau để tránh xung đột địa chỉ IP.
- Trong mỗi subnet, có 5 IP không thể sử dụng, là 4 IP đầu tiên và IP cuối cùng. Xét ví dụ Subnet `172.31.0.0/20`:
	- IP đầu tiên `172.31.0.0`: gọi là Network Address. IP này đại diện cho subnet
	- IP thứ hai `172.31.0.1`: được gán cho bộ định tuyến (Router) của VPC (network interface cho VPC Router trên mỗi subnet).
	- IP thứ ba `172.31.0.2`: dùng cho DNS Server, phân giải DNS cho các tài nguyên trong subnet.
	- IP thứ tư `172.31.0.3`: IP này được AWS giữ trước cho tương lai, nếu cần triển khai chức năng nào khác.
	- IP cuối cùng `172.31.0.255`: là địa chỉ broadcast (để gửi dữ liệu đến tất cả IP trong cùng subnet mà không cần chỉ định IP cụ thể). Dù AWS không hỗ trợ địa chỉ broadcast, IP cuối cùng này cũng không thể sử dụng.

**Phương pháp chọn CIDR:** IPv4 chỉ gồm 32 bit --> tổng cộng có 2^32 
~ hơn 4 tỷ IPv4 --> không đủ cho toàn bộ thiết bị trên toàn thế giới ==> Đề xuất dành 3 khối IP cho nhu cầu kết nối nội bộ (_private address space_), không dùng làm IP công cộng:
- `10.0.0.0/8`: từ `10.0.0.0` đến `10.255.255.255`
- `172.16.0.0/12`: từ `172.16.0.0` đến `172.31.255.255`
- `192.168.0.0/16`: từ `192.168.0.0` đến `192.168.255.255`

**VPC Router:** 
- Trong mỗi VPC (cả VPC mặc định hay tự tạo), AWS cung cấp sẵn một bộ định tuyến (_VPC Router_) để điều hướng các gói tin **giữa các subnet** trong VPC cũng như với **Internet bên ngoài**.
- Bộ định tuyến này có network interface tại tất cả các subnet (địa chi IP thứ hai của subnet)
- Bộ định tuyến được điều khiển bởi **bảng định tuyến (_route table_)** có trong mỗi subnet.

**Route Table:**
- Quyết định một gói tin xuất phát từ một IP trong subnet sẽ được gửi đi đâu.
- Route Table **là thành phần sẽ quyết định một subnet sẽ là Private hay Public.** Subnet được gọi là Public khi có route đi tới Internet Gateway và ngược lại.
- Mặc định, khi tạo VPC, AWS sẽ tạo sẵn một bảng định tuyến (gọi là _Main route table_) và gán cho tất cả subnet --> muốn tự cấu hình thì tạo các route table thay thế cho route table có sẵn.
- Lưu ý, **một subnet chỉ có thể có một bảng định tuyến** tại bất kì thời điểm nào, nhưng một bảng định tuyến có thể được gán cho nhiều subnet.
- Mỗi bảng định tuyến chứa tập hợp các tuyến (_route_), quy định cách điều hướng các gói tin, bao gồm 2 trường quan trọng: Destination và Target.
- **Destination:** Là dải CIDR ứng với địa chỉ đích của gói tin.
- **Target:** Là nơi trung gian mà gói tin sẽ đi qua và được chuyển tiếp tới destination.

**Vấn đề:** giả sử trong 1 route table có 2 destination sau: `0.0.0.0/0`, `172.31.0.0/16`. Giả sử nếu có 1 gói tin đi đến địa chỉ `172.31.12.34`, do địa chỉ này đều nằm trong dải CIDR của 2 destination nên Route Table sẽ quyết định định tuyến IP này dựa vào route cụ thể hơn --> có prefix (sau `/` của CIDR) lớn nhất --> địa chỉ `172.31.12.34` sẽ đi route có destination là `172.31.0.0/16`

**Internet Gateway:**
- Quản lý và cho phép giao tiếp giữa VPC với các dịch vụ AWS nằm trong Public Network và mạng Internet.
- Nếu VPC không có Internet Gateway, các tài nguyên trong VPC không thể kết nối ra bên ngoài Internet, và ngược lại, từ AWS Public Network hay Internet cũng không thể truy cập vào VPC.
- Một VPC có tối đa 1 Internet Gateway (1 VPC không bắt buộc phải có Internet Gateway)
- Internet Gateway có khả năng phục hồi Region Resilience.
- Internet Gateway chỉ giúp các tài nguyên trong **public subnet** kết nối với bên ngoài VPC.
- Mỗi Internet Gateway được gán 1 địa chỉ IP (AWS gọi là Elastic IP).

**Nat Gateway:**
- Cho phép các dịch vụ, thiết bị bên trong private subnet truy cập được internet mà không cần dùng public IP riêng.
- Khi sử dụng NAT Gateway, các tài nguyên trong private subnet dùng public IP (của NAT Gateway), sau đó kết nối Internet qua Internet Gateway
- NAT Gateway được đặt trong public subnet, có địa chỉ IPv4 tĩnh (AWS gọi là Elastic IP), có khả năng phục hồi AZ Resilience. Nếu cần Region Resilience, ta cần đặt một NAT Gateway trong mỗi AZ của Region.
- Quan trọng: NAT Gateway chỉ cho phép kết nối xuất phát từ trong private subnet ra ngoài internet, từ bên ngoài internet không thể truy cập vào private subnet thông qua NAT Gateway.
- Không dùng cho public subnet: vì public subnet thường có property "Auto-assign public IPv4 address = Yes" + route tới internet gateway --> ec2 instance trong public subnet có thể kết nối internet mà không cần nat gateway.

**Stateless Firewall:**
- Xử lý từng gói tin độc lập, control network in/out, nó sẽ coi request và response của cùng 1 kết nối là không liên quan gì đến nhau.
- Do đó, để kết nối thành công, tại tường lửa, người dùng cần đặt cả **inbound rule** cho phép Request đi vào, và **outbound rule** cho phép Response đi ra ==> Việc thiết lập và quản lý cả 2 rule cho 1 kết nối làm tăng chi phí và công sức quản lý (gọi là management overhead).
- Hơn nữa, do là stateless nên trong Response, Stateless Firewall sẽ không biết Request tương ứng sử dụng ephemeral port nào. Do đó, để gói tin phản hồi có thể đi ra, **outbound rule** cần phải cho phép toàn bộ dải ephemeral port `1024-65535`, làm tăng nguy cơ bảo mật.

**Statefull Firewall:**
- Loại tường lửa này **theo dõi và ghi nhớ trạng thái** của từng kết nối (Source, Destination IP/Port, cùng với giao thức mạng). Khi một gói tin đi đến được inbound rule cho phép đi vào, nó tự động cho phép gói tin phản hồi (đối ứng Source, Destination) đi ra mà không cần đặt outbound rule tường minh.

**Network Access Control List (NACL)**:
- NACL là một dạng Stateless Firewall, **làm việc với subnet** (khác với Security Group làm việc với tài nguyên cụ thể trong subnet)
- Mỗi subnet chỉ có thể có một NACL, nhưng một NACL có thể dùng cho nhiều subnet.
- Default ACL sẽ allow all.
- Sử dụng quá nhiều rule của ACL sẽ làm giảm performance.
- Do chỉ hoạt động với subnet, NACL chỉ kiểm soát dữ liệu vào/ra subnet, **không kiểm soát dữ liệu trao đổi giữa các tài nguyên bên trong subnet**.
- Các thành phần của 1 NACL rule:
	- **Rule number**: số thứ tự đánh giá rule. Khi có nhiều rule áp dụng lên cùng mục tiêu thì rule có số **nhỏ nhất** sẽ được áp dụng, bỏ qua các rule còn lại.
	- **Type**: hầu hết trường hợp sẽ chọn giao thức kết nối ở đây, cột **Protocol** bên cạnh sẽ được điền sẵn. Có thể chọn TCP, UDP, ICMP, HTTP, HTTPS, SMPT, FTP, telnet, v.v., và có thể tuỳ chỉnh.
	- **Port range**: cổng lắng nghe tín hiệu. Ví dụ, 443 cho HTTPS, 80 cho HTTP, được điền sẵn. Khi chọn protocol tuỳ chỉnh có thể sửa.
	- **Source**: IP muốn kết nối đến subnet.
	- **Allow/Deny**: chọn _cho phép_ hoặc _chặn_ kết nối đến.

**Security group:**
- Khác với NACL, Security Group là một dạng Stateful Firewall, lưu giữ trạng thái kết nối và **tự động cho phép Response đi qua nếu Request tương ứng được cho phép**. Người dùng chỉ cần quản lý một phía, cũng không phải mở cả dải ephemeral port tường minh, hạn chế bớt các nguy cơ bảo mật.
- Hơn nữa, Security Group hoạt động ở cấp độ tài nguyên trong subnet (gán vào Elastic Network Interface của EC2 instance), nên có thể chi tiết hoá tường lửa cho từng instance, hay kiểm soát cả dữ liệu trao đổi giữa các instance.
- Các thành phẩn của 1 rule của security group khá giống với NACL.
- Một EC2 instance có thể được gán nhiều security group (mặc định tối đa là 5), 1 security group có thể gán vào nhiều instance khác nhau.
- Security Group còn hỗ trợ **logical reference**, cho phép đặt `Source` (trong inbound rule) hay `Destination` (trong outbound rule) là một Security Group khác hoặc chính nó (nghĩa là nhiều instance khác nhau có cùng security group có thể kết nối lẫn nhau).
- Tuy nhiên, hạn chế của Security Group là chỉ cho phép `Allow`, không có `Allow` là ngầm từ chối, nhưng không cho phép từ chối rõ ràng (explicit deny) kết nối cụ thể.
- Độ ưu tiên của các rule là như nhau.

| Chức năng                | Security Group                  | NACL                  |
| ------------------------ | ------------------------------- | --------------------- |
| Loại tường lửa           | Stateful                        | Stateless             |
| Cấp độ hoạt động         | EC2 instance (gắn vào ENI)      | Subnet                |
| Các trạng thái cho phép  | Chỉ `Allow`                     | Cả `Allow` & `Deny`   |
| Đánh giá rule            | Các rule có độ ưu tiên như nhau | Rule nhỏ được ưu tiên |
| Mặc định                 | Chặn tất cả kết nối             | Chặn tất cả kết nối   |
| Hỗ trợ logical reference | Có                              | Không                 |

**Public IP và Private IP trong VPC:** 
- public ip do AWS tự động cấp, có thể được truy cập từ ngoài internet 
- private ip nằm trong dải CIDR của subnet, chỉ sử dụng nội bộ trong cùng 1 VPC hoặc giữa các VPC đã được kết nối với nhau (VPC Peering, Transit Gateway). 
- Một EC2 instane sau khi restart thì public ip của nó có thể thay đổi không giống như trước khi restart.

**Elastic IP:** IP được cấp phát riêng, có thể access từ internet (public), không bị thu hồi nếu 1 EC2 instance chuyển từ trạng thái start -> stop hoặc terminate.

**VPC Flow Log:** Đây là dịch vụ ghi lại (capture) các thông tin bổ sung (metadata) về traffic vào và ra VPC, Subnet, hoặc ENI cụ thể trong VPC. Flow Log có thể được chuyển đến lưu trong CloudWatch Logs, S3, hoặc Kinesis Data Firehose.

Một bản ghi Flow Log gồm các trường sau:
- `version`: phiên bản Flow Log.
- `account-id`: ID tài khoản AWS.
- `interface-id`: ID của ENI mà Flow Log theo dõi.
- **`srcaddr`**: địa chỉ IP nguồn.
- **`dstaddr`**: địa chỉ IP đích.
- **`srcport`**: cổng nguồn.
- **`dstport`**: cổng đích.
- **`protocol`**: giao thức (ví dụ, TCP = 6, UDP = 17). Giá trị của các giao thức được định nghĩa trong IANA Protocol Number.
- `packets`: số gói tin trong kết nối.
- `bytes`: số byte trong kết nối.
- `start`: thời gian bắt đầu kết nối.
- `end`: thời gian kết thúc kết nối.
- **`action`**: hành động với kết nối (ACCEPT hoặc REJECT).
- `log-status`: trạng thái ghi log (OK, NODATA, SKIPDATA).

Các trường quan trọng nhất trong Flow Log: `srcaddr`, `dstaddr`, `srcport`, `dstport`, `protocol`, và `action`.

**Elastic Network Interface:** 
- đóng vai trò như 1 card mạng ảo có thể gắn vào một EC2 instance, cho phép kết nối và trao đổi dữ liệu với các tài nguyên internet hoặc dịch vụ AWS. 
- có nhiệm vụ kết nối thiết bị với mạng bên ngoài (từ mạng nội bộ đến Internet)
- Giống như **phần cứng vật lý** (như cổng Ethernet, WIFI adapter trên máy tính cá nhân) hay **phần mềm** (như loopback interface trên bộ định tuyến, giúp tạo giao diện mạng ảo hoạt động như giao diện mạng vật lý).
- Trên EC2, mỗi Instance có một hoặc hai giao diện mạng gọi là ENI (Elastic Network Interface) được Virtualization ảo hóa, có nhiệm vụ kết nối thiết bị với mạng bên ngoài.
- Bản chất khi nói đến IP của EC2 Instance, thực chất đó là IP của ENI được gắn vào Instance. 
- Mỗi Instance có một ENI chính (_primary ENI_) mặc định được gắn vào khi khởi tạo, không thể tách ra. Người dùng có thể tạo và gắn thêm các ENI phụ (_secondary ENI_) để dùng cho tường lửa, hoặc nếu cần tách luồng mạng riêng.

**VPC Endpoint**: 
- kênh kết nối private giúp kết nối VPC tới các services khác của AWS mà không thông qua internet gateway, nat gateway hay VPC. 
- Giúp tăng security và tăng tốc độ thay vì phải phải đi ra internet để truy cập dịch vụ AWS. 
- Có 2 loại endpoint chính là Gateway Endpoint và Interface Endpoint 
- VPC Endpoint có thể được cấu hình Security Group để hạn chế truy cập.
- Khi cấu hình, vpc endpoint sẽ được association với 1 route table, sau khi association AWS tự động thêm 1 route trong route table, để access tới servcie khác (destination) thông qua vpc endpoint (target).

**Egress-Only Internet Gateway cho IPv6**: Với IPv4, có thể dùng NAT Gateway để cho phép truy cập **một chiều** từ private subnet ra truy cập Internet. Với IPv6, chức năng này được thực hiện bởi Egress-Only Internet Gateway. Tương tự như NAT Gateway, chỉ cần thêm một route trong bảng định tuyến của subnet, để chuyển tất cả traffic ra ngoài Internet (Destination) thông qua Egress-Only Internet Gateway (Target)

Direct Connect: Hình thức kết nối từ On-Premise lên AWS Cloud thông qua một kênh connect low latency, high speed. Connection được duy trì thông qua một đường truyền chuyên dụng không qua public internet. Thông tin truyền đi giữa On-Premise và AWS Cloud không được mã hoá by default. Bandwidth dao động từ 50Mbps đến 100Gbps. Khó setup hơn so với VPN, cần làm việc với nhà cung cấp Direct Connect.

**VPC Pricing:**
- Nat Gateway: tính tiền theo giờ (~$45/month/Gateway)
- VPC Endpoint: tính tiền theo giờ và lưu lượng traffic.
- VPN connection: tính tiền theo giờ
- Elastic IP: tính tiền theo giờ * số IP
- Lượng traffic đi từ VPC đi ra ngoài Internet
- ...

---
## VPC Peering

**VPC Peering connection**:
- VPC Peering cho phép kết nối và định tuyến giữa hai VPC thông qua bảng định tuyến.
- 2 VPC có thể cùng account hoặc khác account. 
- Để thiết lập, một phía sẽ phải đưa ra peering request (requester) và bên còn lại sẽ accept request (accepter). 
- Sau khi đã thiết lập quan hệ peering, chỉ cần thêm vào bảng định tuyến của các subnet trong **cả hai VPC** và setting Security Group thích hợp để resource ở 2 VPC có thể connect lẫn nhau thông qua private IP (không đi ra internet).
- Lưu ý: VPC Peering không có tính chất bắc cầu. VD: VPC-A peer VPC-B, VPC-B peer VPC-C không có nghĩa là VPC-A cũng peer với VPC-C
- Hai VPC muốn peering được với nhau phải có dải IP CIDR không overlap.

![[Pasted image 20260427214437.png]]

---
## AWS Transit Gateway 

Nếu có nhiều VPC --> dùng VPC Peering --> ít VPC thì ko sao nhưng nếu nhiều VPC thì việc tạo và quản lý VPC Peering trở nên quá phức tạp --> giải pháp dùng transit gateways --> thay vì kết nối từng cặp VPC với nhau như VPC Peering, ta chỉ cần kết nối tất cả VPC, VPN, và Direct Connect vào Transit Gateway --> thông qua Route Table của transit gateway

**Transit gateway**: đóng vai trò như 1 hub đứng giữa các VPCs, VPN Connection, Direct Connect. Đóng vai trò như 1 hub trung chuyển giữa On Premise và AWS Cloud hoặc giữa nhiều VPC trên Cloud. Thường sử dụng kết hợp với Site-to-Site VPN hoặc Direct Connect.

Ngoài VPC, Transit Gateway còn hỗ trợ cả VPN và Direct Connect, thậm chí cả Transit Gateway khác.

Transit gateway gIống 1 Cloud Router, hoạt động theo mô hình **Hub-and-Spoke**

**Autonomous System Number (ASN)**: là số định danh duy nhất được gán cho phía AWS (Amazon side ASN) hoặc phía on-premise (Customer side ASN) để thiết lập phiên định tuyến **BGP (Border Gateway Protocol)** khi thiết lập Dynamic Routing (Site-to-Site VPN hoặc Direct Connect)

**TGW Attachment:** attach VPC/VPN/Direct Connect/VPC ở account khác/TGW khác ... vào TGW hiện tại

**TGW Route Table:** Bảng định tuyến nằm bên trong TGW (khác với Route Table của VPC). Nó quyết định gói tin từ Attachment này sẽ đi đến Attachment nào.

- **Association:** Tự động giúp cho một Attachment "liên kết" với một Route Table cụ thể để TGW biết dùng bảng nào cho traffic đi ra từ Attachment đó.
    
- **Propagation:** Cách các Attachment tự động "quảng bá" dải IP (CIDR) của chúng vào TGW Route Table.

**Transit gateway policy tables:** 

Các bước cấu hình:
1. Tạo TGW: asn, nên disable default route table association/propagation để tự config
2. Tạo TGW attachment: cần tgw id, attachment type (vpc, vpn, ...), vpc id (hoặc khác),  chọn subnet id (ít nhất 1 cái), nếu enable "Security Group Referencing suppor" thì lưu ý ... 
3. Tạo TGW route table: tạo association + propagaion

![[Pasted image 20260427214728.png]]

---
# Security, Identity, and Compliance
## Amazon Cognito 

**Cognito:**
- là một dịch vụ quản lý danh tính, xác thực và phân quyền người dùng của AWS.
- Tính năng cơ bản của Cognito:
	- Đăng ký & Xác thực người dùng sử dụng username/password/email hoặc tài khoản mạng xã hội.
	- Phân quyền người dùng vào các ứng dụng hoặc tài nguyên
	- Xác thực email/số điện thoại.
	- Tích hợp với các dịch vụ khác (API Gateway, Lambda)
	- Advanced Security: giám sát & phân tích truy cập của user để phát hiện và ngăn chặn truy cập bất thường (optional).
- Hạn chế: có giới hạn số lượng user trên 1 user pool, số lượng user pool tối đa và số lượng custom attribute. Có giới hạn tần suất API call.

**User pools**:
- Đây là nơi lưu trữ danh sách người dùng. Nó đóng vai trò là một **Identity Provider (IdP)**.
- **Tính năng:** Đăng ký, đăng nhập, quên mật khẩu, xác thực đa yếu tố (MFA).
- **Social Login:** Cho phép đăng nhập bằng Google, Facebook, Apple, hoặc qua SAML/OIDC (như Azure AD).
- **Kết quả:** Sau khi đăng nhập thành công, User Pool trả về các **JSON Web Tokens (JWT)** (gồm `ID Token`, `Access Token` và `Refresh Token`).
- **Usecase:** Dùng để xác thực người dùng truy cập vào API Gateway hoặc các ứng dụng Web/Mobile.

**Identity Pools**:
- Thành phần này không lưu user, mà nó dùng để **đổi** các thông tin định danh (từ User Pools hoặc mạng xã hội) lấy **AWS Credentials tạm thời** (Access Key, Secret Key, Session Token).
- **Mục đích:** Cho phép người dùng truy cập trực tiếp vào các tài nguyên AWS như S3 (để upload ảnh), DynamoDB, hoặc AppSync.
- **Guest Access:** Hỗ trợ cả người dùng chưa đăng nhập (Unauthenticated identities).

**Cognito Pricing:**
- Số lượng Monthly Active User.
- User sign in thông qua SAML hoặc OIDC
- Tính năng Advance Security
- SMS trong trường hợp gửi message MFA


**Kết hợp API Gateway & Cognito:** Ví dụ workflow phổ biến :

1. **Login:** User gửi thông tin xác thực (ví dụ: username/password) đến **Cognito User Pool** để xác thực, nếu hợp lệ cognito trả JWT Token về user.
2. **API Call:** User gửi request kèm `ID Token` (trong Header) đến **API Gateway**.
3. **Authorize:** API Gateway kiểm tra Token với Cognito để xác định user có quyền truy cập vào backend không. 
4. Nếu hợp lệ, API Gateway sẽ cho phép request đi tiếp vào các backend (lambda, ec2, dynamodb, ...).

![[Pasted image 20260425224025.png]]

---
## AWS IAM

**IAM (Identity and Access Management):** 
- định danh và phân quyền, quản lý việc ai(who) và cái gì (what) có thể access như thế nào tới các resources trên AWS, quản lý một cách tập trung các quyền chi tiết.
- Có 3 loại identity có thể tạo trong IAM: IAM User, IAM Group, IAM Role.

**IAM policy:** 
- Xác định 1 identity (ai/cái gì) được phép thực hiện (Allow) hoặc bị chặn (Deny) những hành động gì, trên những dịch vụ nào của AWS.
- Policy có thể là **Identity‑based** (gắn vào IAM User/Group/Role), hoặc **Resource‑based** (gắn trực tiếp vào tài nguyên như, ví dụ như S3 bucket policy).
- **Inline Policy**: mỗi identity có một inline policy, xác định quyền hạn của identity đó, không thể tái sử dụng cho identity khác.
- **Managed Policy**: có thể tái sử dụng để gán cho nhiều identity
	- **AWS Managed:** AWS cung cấp sẵn, không thể thay đổi
	- **User Managed:** do người dùng tự viết, tuỳ ý thay đổi

- Một policy gồm nhiều statement
- Mỗi statement cần định nghĩa:
	- Sid (optional): đặt tên/id của statement
	- Effect: deny/allow
	- Action
	- Resource
	- Condition (optional)
	- Principal (chỉ định identity sẽ được áp dụng policy, chỉ dùng cho resource‑based policy hoặc Assume Role)

- Mặc định nếu 1 identity không được gán policy nào thì sẽ không có bất kỳ quyền gì với bất kỳ resource nào.
- nếu có 2 hoặc nhiều policy cùng áp dụng bị chồng chéo (ví dụ 1 policy allow 1 action nhưng đồng thời có 1 policy lại deny action đó) ==> aws ưu tiên deny hơn allow ==> thứ tự ưu tiên: Explicit Deny ("Effect": "Deny") --> Explicit Allow ("Effect": "Allow") --> Implicit Deny (policy không đề cập deny 1 action cụ thể)

**IAM User:**
- Đại diện cho 1 profile của 1 người dùng trên AWS account
- User có thể login vào AWS Console sử dụng username/password
- User có thể phát hành access-key/secret-key để sử dụng cho CLI hoặc test SDK trong quá trình test code (ít bảo mật, nên dùng Assume Role).

**IAM Group:**
- Đại diện cho 1 nhóm user trên hệ thống
- Các user trong cùng 1 group sẽ có policy giống nhau.

**IAM Role:** 
- đại diện 1 quyền trên aws, 1 IAM role có thể gồm nhiều IAM Policy
- Sử dụng khi muốn cấp quyền cho 1 identity có thể tương tác với các resources khác trên AWS.
- Lưu ý: 1 resource trên aws không thể tương tác với 1 resource khác nếu không được gán role với các quyền thích hợp.

**Assume Role:**
- là 1 hành động cho phép 1 identity có thể sử dụng 1 IAM Role 1 cách **tạm thời** để access resource bằng cách yêu cầu AWS STS (API call) cung cấp cho identity 1 set temporary security credential.
- Chi tiết như sau: Identity A (ví dụ: một IAM User hoặc một EC2 instance) gửi yêu cầu tới AWS STS thông qua API call để cho phép Identity A sử dụng IAM Role B --> AWS STS kiểm tra Trust policy xem Identity A có được Role B Allow không --> Nếu hợp lệ thì AWS STS trả về Identity A một bộ bao gồm: `Access Key ID`, `Secret Access Key` `Session Token` --> Identity A sử dụng bộ key tạm thời này để Assume Role B, nhờ đó có quyền truy cập vào các resource.
- Các identity có thể Assume Role: IAM User, ứng dụng, dịch vụ AWS, ở cùng hoặc khác tài khoản, thậm chí là người dùng bên ngoài không có tài khoản AWS, muốn đăng nhập bằng tài khoản mạng xã hội như Facebook, Google, v.v.
- Lưu ý quan trọng: Token do AWS STS cung cấp chỉ là tạm thời và có thời hạn sử dụng.
- **Trust policy**: là 1 policy được gán vào IAM Role trong đó xác định các identity có thể sử dụng IAM Role được gán trust policy thông qua trường **Principal**.
- **Permission policy**: là 1 policy được gán vào IAM Role trong đó xác định các quyền mà identity có thể sử dụng --> chính là IAM Policy.

```json
// Trust policy
{
    "Version": "2012-10-17",
        "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:user/user123"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```
![[Pasted image 20260422161146.png]]
**Switch Role:**
- là một tính năng giao diện người dùng trên AWS Console, cho phép Assume Role trên GUI.
- Cho phép IAM user chuyển từ role cũ sang role khác bằng cách nhập thông tin role (Account ID, Role name).
- Sau khi switch role, user sẽ rời bỏ quyền ban đầu của mình và sẽ tương tác với các resource khác với tư cách là role mới.

**Resource Policy:**
- Đây là policy gán trực tiếp vào tài nguyên AWS, quy định những principal (IAM User, Group, Role) được truy cập tài nguyên, và được thực hiện những hành động nào.
- Đối với IAM policy, có 1 hạn chế là nó chỉ được gán vào các identity cùng AWS account
- Còn đối với Resource Policy, nó có thể được gán vào các identity nằm ở cùng account và khác account (cross-account access).

**ARN (Amazon Resource Name):** là cách định danh duy nhất tài nguyên AWS trong bất cứ tài khoản nào.

`Usecase #4`
Ví dụ cách apply 1 IAM Role vào 1 EC2 instance (instance profile): chọn instance > action > security > modify IAM role > chọn IAM role > nhấn update IAM role


`Usecase #1 with aws cli`: publish access key/secret access key của 1 IAM user để sử dụng aws cli

Để lấy access key và secret key: Nhấn tên username góc trên bên phải -->  Security credentials

❌ **KHÔNG dùng root account cho AWS CLI**  
❌ **KHÔNG hard-code access key trong code**

✅ **Dùng IAM User / IAM Role + profile**  
✅ **Phân quyền tối thiểu (least privilege)**

trong aws cli

```
# tạo profile mặc định (default)
aws configure 

# tạo profile với tên profile chỉ định
aws configure --profile <profile_name>
```

- thông tin profile sau khi tạo sẽ được lưu thành 2 file `config` và `credentials` trong thư mục `~/.aws`

```
# Kiểm tra thông tin profile default sau khi tạo
aws sts get-caller-identity

# Kiểm tra thông tin profile chỉ định sau khi tạo
aws sts get-caller-identity --profile <profile_name>
```

✔️ Nếu ra ARN → OK

```
# Dùng profile default khi làm việc và thao tác với aws
aws <command>

# Dùng profile chỉ định khi làm việc và thao tác với aws
aws <command> --profile <profile_name>
```

```ad-caution
title: Lưu ý
Một profile đại diện cho thông tin xác thực của 1 IAM User 
**Luôn chỉ rõ profile** → tránh sử dụng nhầm IAM user
```


`Usecase #2 with aws cli`: MFA (using aws cli with mfa) - multi-factor authentication

Bước 1: 
- aws mfa enforcement policy --> tạo và thêm policy này vào group để yêu cầu các user trong group phải bật mfa
- aws cli không truy cập được (access denied) --> có thể chưa bật mfa cho IAM user

trong aws cli

- Bước 2:

```
# Lấy thông tin session token
aws sts get-session-token --serial-number <arn-of-the-mfa-device> --token-code <code-from-token>
```

- Bước 3: Tạo profile mới cho thông tin `AccessKeyId`, `SecretAccessKey` và `SessionToken` mới lấy ở bước 1 bằng cách chỉnh sửa file `~/.aws/credentials`

- Bước 4:

```
# Dùng profile cùng với các lệnh khi làm việc và thao tác với aws
aws <command> --profile <profile_name>
```


`Usecase #3 with aws cli`: sử dụng Assume Role + MFA (chuẩn **Production**)

- Bước 1: tạo role và chỉ định các identiy được phép dùng role này trong trust policy
- Bước 2: 

```
aws sts assume-role --role-arn <arn of role> --role-session-name <session_name>
```

- Bước 3: tạo profile mới chứa thông tin `AccessKeyId`, `SecretAccessKey` và `SessionToken` mới lấy được ở bước 2 trong file `~/.aws/credentials`

- Bước 4:

```
# Dùng profile cùng với các lệnh khi làm việc và thao tác với aws
aws <command> --profile <profile_name>
```

---
## AWS Resource Access Manager (AWS RAM) 

Đơn giản hoá việc chia sẻ một cách bảo mật các resource giữa các AWS Account. Quản lý access đến từng resource thông qua sharing detail, cho phép chia sẻ tới IAM Role, user, AWS Account khác trong cùng Organization.

## AWS IAM Identity Center (AWS Single Sign-On) 

Công cụ thay thế single-sign-on (SSO) của AWS, có nhiệm vụ quản lý tập trung quyền access tới nhiều account & application trên AWS

---
## Key and Secret Management

### AWS KMS

**KMS**
- Tạo + quản lý + sử dụng khóa mã hóa (encryption keys) để mã hóa và giải mã.
- Các khóa này dùng để bảo vệ dữ liệu như: database (aurora, rds, dynamodb), s3, secret (API key, password), EBS (ec2 disk)
- Một nguyên tắc cần ghi nhớ là KMS được thiết kế để **KMS Key không bao giờ rời khỏi KMS**, dữ liệu được đưa đến KMS để mã hoá rồi trả về bản mã, không để lộ khoá ra ngoài.
- KMS Key chỉ có thể mã hoá **tối đa 4 KB** dữ liệu (vì lý do hiệu năng và bảo mật). Quá nhỏ, vì vậy các ứng dụng sẽ không mã hoá dữ liệu trực tiếp với KMS Key, mà dùng KMS Key để tạo ra **Khoá Mã hoá Dữ liệu** (**Data Encryption Key**).
- **Log key usage**: AWS KMS tự động ghi log mọi hoạt động sử dụng khóa (request, decrypt, etc.) thông qua **AWS CloudTrail**, dễ dàng audit.

**Key rotation:** việc thay đổi (tạo version mới) của encryption key theo thời gian. AWS không xóa key cũ, nó chỉ tạo **key material mới** (version mới) và giữ lại các version cũ.

Các loại key trong KMS: 
- **KMS Key:**
	- **AWS Managed Key:** do aws tạo sẵn và quản lý, tự động key rotation, ví dụ usecase: tính năng Server-Side Encryption trong S3.
	- **Customer Managed Key**: do user tạo và tự quản lý, toàn quyền kiểm soát key rotation. AWS hỗ trợ tự động xoay tua KMS Key nếu người dùng bật tính năng này
- **Data Encryption Key**: KMS KHÔNG dùng key chính để mã hóa data có size lớn, thay vào đó dùng data encryption key để mã hóa data, Data Encryption Key sẽ được encrypt lại bằng KMS Key

Khi tích hợp KMS vào ứng dụng của người dùng để mã hoá dữ liệu, AWS áp dụng quy trình mã hoá phong bì (**envelope encryption**) như sau:

1. KMS tạo **Khoá Mã hoá Dữ liệu** (**Data Encryption Key** - **DEK**) ở dạng plaintext (chưa mã hoá).
2. KMS mã hoá DEK sử dụng KMS Key, thu được bản mã của DEK (_encrypted DEK_).
3. KMS gửi cả plaintext và encrypted DEK cho người dùng hoặc dịch vụ, sau đó **xoá plaintext DEK**. Do người dùng/dịch vụ sẽ tự thực hiện mã hoá dữ liệu, KMS không cần giữ lại plaintext DEK.
4. Người dùng/dịch vụ sử dụng plaintext DEK để mã hoá dữ liệu, rồi xoá bỏ plaintext DEK để bảo mật.
5. Khi cần giải mã, người dùng/dịch vụ gửi encrypted DEK cho KMS, KMS sử dụng KMS Key để giải mã ra plaintext DEK tương ứng, gửi lại rồi xoá đi. Người dùng/dịch vụ sử dụng plaintext DEK này để giải mã dữ liệu, rồi lại xoá bỏ.

![[Pasted image 20260425110549.png]]

**Key type:** 
- **Symmetric Key**: A single key used for encrypting and decrypting data or generating and verifying HMAC codes (dùng nhiều)
- **Asymmetric Key**: A public and private key pair used for encrypting and decrypting data, signing and verifying messages (digital signature), or deriving shared secrets (dùng ít hơn)
- **HMAC Key**: dùng cho integrity check

**Custom key store:** Mặc định key được lưu trong KMS internal HSM của AWS (do AWS quản lý), nhưng nếu ta muốn kiểm soát key ở mức sâu hơn, hoặc lưu key ở nơi khác --> dùng **Custom Key Store**
- aws cloudHSM key store: dùng dịch vụ AWS CloudHSM để lưu trữ key do user tự quản lý
- external key store: Key nằm ở bên ngoài AWS hoàn toàn, có thể là on-premise 
👉 có toàn quyền kiểm soát (full control) --> compliance cao (banking, healthcare, enterprise security) --> Setup phức tạp, chi phí cao

**Key Policy & IAM:**

**Key Policy** là resource policy của KMS. Mỗi KMS Key sẽ có một key policy tương ứng. Người dùng chỉ có thể điều chỉnh key policy của Customer Managed Key. Khác với các resource policy khác, key policy **không tự động cấp quyền cho Root User**, mà cần được cho phép rõ ràng

Key policy thường được kết hợp với IAM Policy để cấp thêm quyền quản lý và sử dụng KMS Key.

- **Key Policy (bắt buộc):** được gán trực tiếp vào key để quy định ai có thể dùng key này (admin and user) với những action nào với KMS Key
- **IAM policy** (không bắt buộc nếu Key Policy đã cấp đủ quyền): được gán vào user/role
👉 Phải pass Key Policy + IAM policy (nếu có) thì user mới có thể dùng KMS.

---
### AWS CloudHSM 

Parameter Store và Secret Manager là 2 dịch vụ lưu bí mật ở **tầng ứng dụng**. Các bí mật này được mã hoá bởi **khoá mã hoá** ở tầng thấp hơn. CloudHSM là dịch vụ quản lý các khoá mã hoá này, tương tự như KMS.

**Hardware Security Module (HSM)** là một module phần cứng, lưu trữ khoá và thực hiện các phép toán sinh khoá và mã hoá một cách biệt lập, cung cấp mức độ bảo mật cao hơn so với dùng phần mềm. CloudHSM là dịch vụ HSM được quản lý bởi AWS, cho phép người dùng tạo và quản lý khoá mã hoá như đang thao tác với một HSM chuyên dụng.

Với KMS, dù AWS cũng sử dụng một HSM chuyên dụng cho các thao tác mã hoá, tuy nhiên điểm mấu chốt là **HSM của KMS được chia sẻ cho nhiều khách hàng** (đương nhiên vẫn đảm bảo tính bảo mật và cách ly dữ liệu). Còn **với CloudHSM, khách hàng có toàn quyền sử dụng một HSM riêng**, không chia sẻ với người khác. Điều này mang lại lợi ích về mặt bảo mật, nhưng cũng đi kèm với chi phí cao hơn so với KMS.

Các trường hợp sử dụng phổ biến của CloudHSM:

- Các tổ chức có yêu cầu tuân thủ nghiêm ngặt về bảo mật, cần dịch vụ chuẩn **FIPS 140-2 Level 3**.
- Transparent Data Encryption (TDE) cho CSDL Oracle.
- Xử lý SSL/TLS cho các ứng dụng web, giảm tải (_offload_) cho máy chủ ứng dụng.
- Quản lý private key cho certificate authority (CA).
- Tích hợp với KMS để tạo khoá mã hoá tùy chỉnh, với mức độ bảo mật cao hơn.

---
### AWS Secrets Manager

Giúp quản lý các thông tin mật như username, password của DB. Cung cấp cơ chế để quản lý access tới các secret và hỗ trợ rotation.

Dịch vụ này được thiết kế chuyên biệt để lưu trữ các bí mật như mật khẩu, API key, v.v.

Trong Secrets Manager, một **secret** bao gồm thông tin về các trường dữ liệu (**key**) và giá trị (**value**) tương ứng. Giá trị có thể là chuỗi ký tự, hoặc ở dạng nhị phân. Để lưu nhiều giá trị chuỗi ký tự liên quan đến nhau trong một secret, nên dùng định dạng JSON. Ví dụ:

```
{
  "host"       : "prod-server.databases.awscoban.com",
  "port"       : "8888",
  "username"   : "admin",
  "password"   : "ĐÃ LÀM MỜ",
  "dbname"     : "awscoban-db",
  "engine"     : "postgresql"
}
```

Tạo secret này dùng AWS CLI như sau:

```
aws secretsmanager create-secret \
    --name "prod/db/awscoban" \
    --description "Database credentials for production environment" \
    --secret-string '{"host":"prod-server.databases.awscoban.com","port":"8888","username":"admin","password":"ĐÃ LÀM MỜ","dbname":"awscoban-db","engine":"postgresql"}' \
    --region us-east-1
```

Có thể lưu chuỗi JSON thành một tệp rồi dùng tham số `--secret-string file://path/to/secret.json` để tạo secret từ tệp này, thay vì phải gõ chuỗi JSON trên dòng lệnh.

Kết quả trả về:

```
{
    "ARN": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/db/awscoban-randomstring",
    "Name": "prod/db/awscoban",
    "VersionId": "a-random-string-for-version-id"
}
```

Secrets Manager cũng hỗ trợ phiên bản, với khoá `VersionId`. Có thể lấy giá trị của một phiên bản cụ thể bằng cách sử dụng khoá này.

```
aws secretsmanager get-secret-value \
    --secret-id "prod/db/awscoban" \
    --version-id "a-random-string-for-version-id" \
    --region us-east-1
```

Lệnh này trả về chuỗi JSON giá trị của secret.

Ưu điểm so với Parameter Store là Secrets Manager có tính năng tự động xoay vòng (**automatic rotation**), và tích hợp sẵn với nhiều dịch vụ AWS khác như RDS. Đây là 2 điểm cần lưu ý khi lựa chọn giữa hai dịch vụ này, hay xuất hiện trong các câu hỏi thi chứng chỉ.

---
### AWS Certificate Manager (ACM) 

Giúp tạo và quản lý các SSL certificate một cách dễ dàng. Certificate tạo ra bởi ACM dễ dàng tích hợp với các dịch vụ như CloudFront, Application Load Balancer. Có 2 loại SSL/TLS certificate do ACM quản lý:
- Fully managed by AWS: gồm 2 loại ACM public/private CA, hỗ trợ auto rotation/renewal cert
- Import cert from external CA: manual rotate cert.

---
## Threat Detection

**Amazon Detective:** Phân tích và trực quan hóa dữ liệu về bảo mật để điều tra các sự cố bảo mật tiềm ẩn. Bằng cách phân tích các log như VPC Log, CloudTrail Log, EKS Audit log, Detective có thể phân tích và điều tra những nguy cơ tiềm ẩn.

---
### Amazon GuardDuty

Phát hiện mối đe doạ (threat detection) thông minh dựa trên Machine Learning. GuardDuty liên tục theo dõi khối lượng công việc và tài khoản AWS của bạn để phát hiện hoạt động có hại, đồng thời cung cấp các nội dung phát hiện bảo mật chi tiết nhằm nhận biết và khắc phục. Phát hiện unusual behavior qua ML trên logs VPC Flow Logs, CloudTrail, không phải công cụ **block tự động**. Nó chỉ generate findings/alerts, cần tích hợp Lambda/Firewall Manager để block threat.

GuardDuty là dịch vụ phát hiện nguy cơ (**threat detection**), sử dụng **Học Máy** và **phân tích hành vi** để liên tục giám sát và phân tích các dữ liệu như:

- VPC Flow Logs: theo dõi lưu lượng mạng ra vào VPC, phát hiện các hoạt động bất thường như quét cổng, kết nối đến địa chỉ IP độc hại, v.v.
- CloudTrail Event: theo dõi xem ai đang gọi API gì, phát hiện các hoạt động đáng ngờ như đăng nhập thất bại nhiều lần, thay đổi cấu hình bảo mật, v.v.
- DNS Log: theo dõi các truy vấn DNS, cảnh báo nếu kết nối đến tên miền độc hại, v.v.
- Các nguồn dữ liệu khác như ổ EBS, RDS, Runtime Monitoring Log của Lambda, EC2 Instance, EKS, v.v.

GuardDuty thường được kết hợp với các dịch vụ khác để tự động phản ứng khi phát hiện nguy cơ. Finding của GuardDuty được đưa đến EventBridge như một sự kiện, rồi được sử dụng để gửi thông báo qua SNS, hay kích hoạt Lambda Function thực hiện các hành động khắc phục, v.v.

---
### Amazon Inspector

Quản lý lỗ hổng bảo mật tự động và liên tục trên quy mô lớn (như malware, CVEs). Hỗ trợ các dịch vụ như EC2, Lambda, ECR.

GuardDuty giám sát hạ tầng và hành vi để phát hiện nguy cơ, còn Inspector tập trung vào việc quét **lỗ hổng bảo mật** (**_vulnerability_**) trong:

- **Phần mềm** và **hệ điều hành** cài đặt trên EC2 Instance, bao gồm **CVE** (_Common Vulnerabilities and Exposures_), và các thông số **CIS** (_Center for Internet Security_).
- **Container Image** được lưu trữ trong ECR hoặc đang chạy trên EKS.
- **Lambda Function**: quét mã nguồn và các thư viện phụ thuộc.
- **Network Reachability**: xem có lỗ hổng mạng nào dẫn đến việc truy cập trái phép vào tài nguyên không.

Giống như GuardDuty hay Macie, khi phát hiện lỗ hổng, Inspector sẽ tạo ra một **Finding** chi tiết về lỗ hổng đó, bao gồm mức độ nghiêm trọng, mô tả, và hướng dẫn khắc phục. Finding này cũng được đưa đến EventBridge để tự động hóa việc xử lý tiếp theo.

---
## Application and infra protection

### AWS WAF

Giúp bảo vệ chống lại các bot và tình huống khai thác web phổ biến (SQLi, XSS) có thể ảnh hưởng đến mức độ sẵn sàng, xâm phạm bảo mật hoặc tiêu tốn quá nhiều tài nguyên.

WAF là dịch vụ tường lửa, hoạt động ở **tầng ứng dụng** (Layer 7 trong mô hính OSI), nghĩa là nó có thể nhìn thấy nội dung của các yêu cầu HTTP/HTTPS. WAF giúp bảo vệ ứng dụng khỏi các lỗ hổng bảo mật phổ biến như SQL Injection, Cross-site Scripting (XSS), HTTP Flood, và các bot tấn công làm tiêu tốn tài nguyên, gây gián đoạn dịch vụ hoặc có ý đồ xâm nhập dữ liệu.

![[Pasted image 20260610161246.png]]

![[Pasted image 20260513144515.png]]

Các thành phần chính:

- **Web ACL** (_Web Access Control List_): đơn vị làm việc chính của WAF, gắn vào các tài nguyên như CloudFront Distribution, Application Load Balancer, hay API Gateway để bảo vệ chúng. Với Load Balancer, do WAF hoạt động ở tầng ứng dụng, nên chỉ hỗ trợ Application Load Balancer. Trong Web ACL, ta định nghĩa các **Rule** và **Action** để xác định cách xử lý yêu cầu.
- **Rule**: tập hợp các tiêu chí để xác định một yêu cầu web có phải là tấn công hay không. Các tiêu chí phổ biến:
    - **Mã độc**: yêu cầu có chứa mã độc hại như SQL Injection, XSS, v.v. không.
    - **Địa chỉ IP**: địa chỉ IP của yêu cầu có nằm trong danh sách đen (_blacklist_) hoặc danh sách trắng (_whitelist_) không.
    - **Vị trí địa lý**: yêu cầu có đến từ các quốc gia bị chặn không.
    - **Độ dài**: kiểm tra độ dài của các thành phần như query string để chặn các yêu cầu dài bất thường.
    - WAF cũng hỗ trợ **kết hợp nhiều tiêu chí** bằng các toán tử logic (**AND, OR, NOT**) trong Rule.
- **Action**: hành động được thực hiện khi một yêu cầu khớp với các tiêu chí của Rule, bao gồm:
    - **Block**: chặn và trả về lỗi 403 (_Forbidden_).
    - **Allow**: cho phép đi qua mà không kiểm tra thêm.
    - **Count**: chỉ **đếm số lần khớp với rule**, **không chặn**, hữu ích để đánh giá hiệu quả của rule trước khi triển khai.
    - **CAPTCHA**: yêu cầu người dùng hoàn thành CAPTCHA để xác nhận họ không phải bot.

---
### AWS Shield 

Đây là dịch vụ chống lại **DDoS** (_Distributed Denial of Service_), là các cuộc tấn công nhằm mục đích gây gián đoạn dịch vụ bằng cách gây quá tải tài nguyên. Có 2 cấp độ dịch vụ:

**Shield Standard**

Shield Standard được tự động **áp dụng cho tất cả tài khoản AWS**, hoàn toàn **miễn phí**, không cần đăng ký.

Shield Standard hoạt động ở tầng mạng (Layer 3) và tầng truyền tải (Layer 4) trong mô hình OSI, chống lại các phương thức tấn công DDoS như SYN Flood, UDP Flood, UDP Reflection, v.v. Thường dùng để bảo vệ các dịch vụ như CloudFront, Route 53, hay Global Accelerator.

**Shield Advanced**

Tốn phí **$3000/tháng** (tại thời điểm viết bài), cung cấp các tính năng nâng cao như:

- Bảo vệ toàn diện hơn, gồm cả **tầng ứng dụng (Layer 7)** và các dịch vụ khác như ELB (cả ALB, NLB), EC2, v.v.
- Hỗ trợ phản ứng nhanh với các chuyên gia bảo mật của AWS DDoS Response Team (DRT) trong trường hợp bị tấn công quy mô lớn.
- Cung cấp báo cáo chi tiết về các cuộc tấn công, bao gồm loại tấn công, lưu lượng, nguồn gốc, v.v., giúp người dùng hiểu rõ hơn về mối đe dọa và cải thiện chiến lược bảo mật.
- **DDoS Cost Protection**: trong trường hợp bị tấn công DDoS quy mô lớn dẫn đến chi phí tăng đột biến do tài nguyên tự động mở rộng (như EC2 AutoScaling), AWS sẽ **hoàn lại phần chi phí này**.

Tối đa hóa mức độ sẵn sàng và khả năng đáp ứng của ứng dụng với tính năng bảo vệ được quản lý chống lại DDoS 
- Hạ tầng của AWS được bảo vệ bởi Shield basic (by default) 
- Nếu Enable Advanced Shield sẽ tốn phí ($3000/month và charge ngay lập tức) -> Lưu ý không bật shield advanced.


---
### Amazon Macie

Dịch vụ giúp phát hiện và bảo vệ dữ liệu nhạy cảm nhờ vào việc apply cơ chế Machine Learning.

Macie là dịch vụ bảo vệ dữ liệu nhạy cảm (**sensitive data**), sử dụng **Học Máy (_Machine Learning_)** và **so khớp mẫu (_pattern matching_)** để xác định và phân loại dữ liệu nhạy cảm lưu trên S3, ví dụ như:

- Thông tin cá nhân có thể nhận dạng (_Personal Identifiable Information - PII_): tên, địa chỉ, số điện thoại, số CCCD, hộ chiếu, v.v.
- Dữ liệu tài chính (_Financial Data_): số thẻ tín dụng, số tài khoản ngân hàng, v.v.
- Mật khẩu, API Key, v.v.

Macie tự động quét các object trong tất cả bucket, phát hiện dữ liệu nhạy cảm và cung cấp báo cáo chi tiết (**sensitive data finding**) về loại dữ liệu, vị trí lưu trữ, và mức độ rủi ro. Finding có thể được đẩy sang EventBridge để tự động hóa việc xử lý tiếp theo (như gửi thông báo qua SNS, xoá dữ liệu, v.v).

Ngoài ra, Macie cũng **giám sát S3 Bucket** để phát hiện các cấu hình không an toàn, như đang ở chế độ public, không được mã hoá, các danh tính lạ có quyền truy cập, v.v. và cung cấp **policy finding** tương ứng.

### AWS Network Firewall  

là dịch vụ managed firewall được thiết kế chuyên biệt để bảo vệ VPC bằng cách inspection và filtering traffic vào/ra với stateful và stateless rulesets.  Nó hỗ trợ traffic inspection qua engine Suricata (hỗ trợ regex, IPS rules), traffic filtering dựa trên domain/IP/protocol/port, và tích hợp với VPC endpoints cho deployment dễ dàng (ví dụ: attach vào Transit Gateway hoặc VPC interfaces).

---

**AWS Firewall Manager:** là quản lý tập trung (centralized management) cho firewalls (như Network Firewall, WAF, Shield) qua AWS Organizations/multi-account.

**AWS Security Hub**: Tự động hóa hoạt động kiểm tra bảo mật AWS và tập trung cảnh báo bảo mật

![[Pasted image 20260513144312.png]]

AWS Directory Service 
AWS Artifact 
AWS Audit Manager 
AWS Active Directory

---
# Serverless 

## AWS AppSync 
## AWS Fargate 

---
## AWS Lambda 

**Lambda**:
- Một service severless của AWS
- Lambda có 2 mode chạy: chạy ngoài VPC và chạy trong VPC.
- Lambda sau khi chạy xong sẽ không lưu lại bất cứ gì.
- Lambda không chỉ chứa 1 file code mà có thể chứa các file library, file common,... Để tiện dụng ta có thể gom nhóm chúng lại thành các layer và tái sử dụng ở nhiều function, tránh duplicate code.
- Khi có nhiều request từ client, Lambda **scale horizontal** bằng cách **gia tăng số lượng concurent execute**. Giới hạn này mặc định khi tạo account AWS là 10 concurent executions. Cần request tăng số này lên trước khi release production.
- **Nhược điểm**: cold start, giới hạn 10 GB memory và giới hạn execution time 15 min (không phù hợp cho các tác vụ nặng và tốn thời gian). Không lưu lại trạng thái sau khi chạy. Cần có external storage, database, logging
- **Usecase**: Tác vụ automation trên AWS, nhận trigger từ các AWS service (như S3, DynamoDB, SNS, SQS,...), backend cho API hoặc IoT, xử lý data trong bài toán data ETL. Hệ thống có kiến trúc microservice.
- Lambda không phù hợp với hệ thống Monolithic (do source code quá nặng), xử lý dữ liệu lớn, phân tích, tổng hợp data, machine learning.

**Function:**
- Là 1 đoạn source code, thực thi một tác vụ cụ thể khi được kích hoạt bằng một sự kiện (_event_).
- Ví dụ, một function được kích hoạt khi một tệp được tải lên S3.
- **Function handler**: là hàm chính trong function, được gọi ngay khi function được kích hoạt, nhận đầu vào là sự kiện (event) và ngữ cảnh thực thi (_context_), trả về kết quả sau khi xử lý. Đầu vào của handler gồm:
	- `event`: chứa thông tin về sự kiện kích hoạt function, định dạng JSON.
	- `context`: chứa thông tin về môi trường thực thi, như tên function, thời gian chạy còn lại, v.v. Đây là một đối tượng (trong lập trình hướng đối tượng), với các thuộc tính (_attribute_) và phương thức (_method_) để sử dụng nếu cần

```python
import json
def lambda_handler(event, context):
    # Lấy object key của tệp mới tải lên S3
    object_key = event['Records'][0]['s3']['object']['key']
    return {
        'statusCode': 200,
        'body': json.dumps(f'Uploaded object key: {object_key}')
    }
```

```json
{
  "Records": [
    {
      "eventVersion": "2.0",
      "eventSource": "aws:s3",
      "awsRegion": "us-east-1",
      "eventTime": "2026-01-18T12:34:56.000Z",
      "eventName": "ObjectCreated:Put",
      "s3": {
        "bucket": {
          "name": "my-bucket"
        },
        "object": {
          "key": "my-file.txt",
          "size": 1234
        }
      }
    }
  ]
}
```

```python
def lambda_handler(event, context):
    function_name = context.function_name  
    memory_limit = context.memory_limit_in_mb
    log_group_name = context.log_group_name
    remaining_time = context.get_remaining_time_in_millis()
```

**Để tạo function, có 3 cách:**
- Tự viết mã nguồn trên giao diện Lambda.
- Tải lên mã nguồn dưới dạng tệp nén ZIP, cần đảm bảo cài đặt đủ các thư viện phụ thuộc.
- Sử dụng Docker image.

**Môi trường thực thi**:
- là môi trường mà Lambda sử dụng để chạy function, bao gồm cấu hình (RAM), ngôn ngữ lập trình, các thư viện phụ thuộc, v.v.
- Lambda hỗ trợ nhiều ngôn ngữ phổ biến như Python, Node.js, Java, C#, Go, Ruby.
- Khi tạo 1 lambda function, người dùng cấu hình năng lực tính toán của môi trường thực thi thông qua thông số **Memory**, từ 128 MB đến 10 GB. vCPU được cấp phát **gián tiếp**, tăng theo lượng RAM đã chọn. Ví dụ, 1769 MB bộ nhớ tương ứng với 1 vCPU.

**Timeout**: là thời gian tối đa một function có thể chạy. Mặc định là 3 giây, **tối đa 15 phút**. Nếu function không hoàn thành trong thời gian này, Lambda sẽ dừng và ghi nhận lỗi.

Về lưu trữ, Lambda cung cấp **512 MB** (tối đa 10 GB) dung lượng lưu trữ **tạm thời** (_ephemeral storage_) tại đường dẫn `/tmp` của môi trường thực thi. Dữ liệu trong thư mục này chỉ tồn tại trong một phiên thực thi function. Nếu function được gọi lại, môi trường mới sẽ không có dữ liệu từ lần gọi trước.

**Trigger:**
- Function sẽ tự động thực thi khi có sự kiện từ nhiều nguồn như: các dịch vụ AWS khác hoặc có thể chủ động kích hoạt function (CLI, SDK, trên giao diện Lambda, hoặc Function URL)
- Có hai loại kích hoạt: đồng bộ (**synchronous invocation**) và bất đồng bộ (**asynchronous invocation**).
- **Kích hoạt đồng bộ:** người gọi function sẽ chờ nó hoàn thành và kết nối giữa người gọi và Lambda sẽ được giữ trong suốt quá trình thực thi function, kết quả chạy thành công hay gặp lỗi của function sẽ được trả về. Việc thử lại nếu gặp lỗi (_retry_) sẽ do người gọi quản lý.
![[Pasted image 20260425153652.png]]

- **Kích hoạt bất đồng bộ:** Nhiều dịch vụ AWS như S3, SNS, Events Bridge kích hoạt Lambda Function theo cách này. Khi kích hoạt bất đồng bộ, người gọi sẽ **không chờ** function hoàn thành. Thay vào đó, quá trình diễn ra như sau:
	1. Người dùng kích hoạt bất đồng bộ, Lambda nhận sự kiện đầu vào và xếp vào hàng đợi (_queue_).
	2. Lambda lấy sự kiện từ hàng đợi (_polling_).
	3. Lambda thực thi function với sự kiện đầu vào, **thử lại nếu gặp lỗi** từ 0 đến 2 lần tuỳ theo cài đặt của người dùng.
	4. Nếu function vẫn lỗi sau các lần thử lại, có thể cài đặt để gửi sự kiện đến **Dead Letter Queue** để phân tích sau. Nếu thành công, trả kết quả cho một dịch vụ đích (có thể khác dịch vụ nguồn) nếu người dùng có cấu hình.

![[Pasted image 20260425153707.png]]
**Quản lý truy cập**
- **Cấp Quyền cho Lambda Function Truy cập các Dịch vụ Khác**: cấp quyền thông qua Execution Role, đây là 1 IAM Role được gán cho function. Mỗi function phải có một Excution Role, một Excution Role có thể gán cho nhiều function. 
- **Cấp Quyền cho các Danh tính Khác Kích hoạt Lambda Function**: gán resource policy cho function đó.

**Lambda Pricing:**
- Idle cost = 0.
- Chi trả theo thời gian execution của lambda (GB* second). VD Singapore price: $0,0000167/GB* second
- $0.2 / 1 millions requests

**Layer**:
- là một cách để **tách và tái sử dụng code/thư viện (dependencies)** ra khỏi function chính.
- Thay vì mỗi Lambda function phải tự chứa toàn bộ thư viện thì ta có thể đưa những thứ dùng chung đó vào **Layer** rồi attach Layer vào nhiều Lambda function.
- Giúp giảm kích thước package --> Function code nhẹ hơn → deploy nhanh hơn
- Giúp quản lý version tốt hơn: update layer --> nhiều function cập nhập theo
- Layer thường dùng để chứa Thư viện (dependencies), SDK custom, source code, binary, ...
- Cách hoạt động: Khi lambda chạy thì AWS sẽ mount Layer vào thư mục `/opt`

**Runtime environment lifecycle**

![[Pasted image 20260425164906.png]]

1. **Init**: Trong giai đoạn này, Lambda thực hiện 3 nhiệm vụ:

- **Extension Init**. Đây là các tiến trình được tích hợp sẵn để quản lý, theo dõi, giám sát môi trường thực thi. Trong hầu hết trường hợp, người dùng không cần quan tâm đến các phần mở rộng này.
- **Runtime Init**: Lambda tải runtime (trình biên dịch hoặc thông dịch) ứng với ngôn ngữ lập trình được chọn.
- **Function Init**: chạy các đoạn mã **bên ngoài** hàm chính (_handler_), thường bao gồm tải các thư viện, khởi tạo biến toàn cục, kết nối đến cơ sở dữ liệu, v.v.

2 quá trình đầu tiên gọi là **cold start**, sẽ làm việc kích hoạt function lần đầu trễ một chút (khoảng 0.1-1 giây), diễn ra khi function được kích hoạt sau một khoảng thời gian không hoạt động, hoặc khi có lưu lượng truy cập tăng đột biến, cần thêm nhiều Instance để xử lý.

Quá trình cuối cùng trong giai đoạn này là khởi tạo function, các biến toàn cục sẽ được tái sử dụng cho các lần gọi function tiếp theo (nếu môi trường thực thi vẫn đang hoạt động). Điều này giúp giảm thời gian khởi tạo cho các lần gọi sau, được gọi là **warm start**.

2. **Kích hoạt (Invoke)**

Lambda gọi hàm handler của function để xử lý sự kiện đầu vào. Timeout của function bản chất sẽ giới hạn thời gian của giai đoạn này. Hàm chính và tất cả phần mở rộng phải hoàn thành trong thời gian này.

Nếu có lỗi xảy ra trong giai đoạn kích hoạt, Lambda sẽ shutdown rồi lại khởi tạo lại môi trường thực thi.

3. **Shutdown**

Lambda shutdown môi trường thực thi và giải phóng tài nguyên. Thường thì sau khi kích hoạt function xong, môi trường thực thi vẫn được giữ lại để tái sử dụng cho các lần kích hoạt tiếp theo, giúp giảm thời gian khởi tạo. Tuy nhiên, Lambda vẫn sẽ chấm dứt môi trường sau mỗi vài giờ để cập nhật và bảo trì, dù function vẫn được kích hoạt đều đặn.

**Concurrency**

Concurrency là số lượng yêu cầu mà một Lambda function có thể xử lý cùng lúc. Khi có yêu cầu đến, nếu không có môi trường thực thi nào đang sẵn sàng, Lambda khởi tạo một môi trường mới để xử lý yêu cầu đó

![[Pasted image 20260425165728.png]]

**Reserved Concurrency**

Mỗi tài khoản AWS có giới hạn concurrency mặc định là 1000 cho **tất cả** Lambda function trong một Region. Nếu tổng concurrency của tất cả function vượt quá giới hạn này, sẽ gặp lỗi `Throttling`.

Nếu, với một function nào đó quan trọng, và muốn ưu tiên cấp phát tài nguyên cho nó, ta có thể cố định concurrency cho function đó (**Reserved Concurrency**), miễn vẫn để lại đủ số lượng concurrency để chia cho các function khác.

**Version:** 

Lambda hỗ trợ tạo và quản lý nhiều phiên bản (_version_) khác nhau của một function. Mỗi phiên bản là một bản sao độc lập của function, với mã nguồn và cấu hình riêng biệt.

Trên giao diện Lambda, khi thay đổi mã nguồn hoặc cấu hình của function, ta đang thay đổi một phiên bản đặc biệt gọi là `$LATEST`. Đây là phiên bản mặc định, luôn trỏ tới mã nguồn mới nhất, và đặc biệt là **có thể thay đổi**.

Ngược lại, tại một thời điểm bất kỳ, ta có thể tạo một phiên bản cố định từ `$LATEST` (_publish new version_ trên giao diện). Phiên bản sau khi được tạo sẽ **cố định, không thể thay đổi**. Phiên bản này bao gồm mã nguồn, cấu hình, thư viện, các biến môi trường, v.v., của function tại thời điểm tạo phiên bản. Số hiệu phiên bản được tự động tăng dần, bắt đầu từ `1`.

**Alias**: 

Alias là một **con trỏ** trỏ tới một phiên bản cụ thể của function. Mỗi alias được định danh bởi một ARN duy nhất, với tên alias được thêm vào cuối ARN. Tuy nhiên, alias **có thể được cập nhật** để trỏ tới phiên bản khác khi cần.

Ngoài việc gán một alias cho một phiên bản cụ thể, ta có thể sử dụng **alias trọng số** (**_weighted alias_**) để phân phối lưu lượng truy cập giữa **tối đa hai** phiên bản khác nhau. Ví dụ, ta có thể tạo alias `PROD` trỏ tới phiên bản 1 với trọng số 90%, và phiên bản 2 với trọng số 10%.

---
# Storage

## AWS Backup 

AWS Backup là một dịch vụ của AWS được thiết kế để quản lý việc backup và khôi phục dữ liệu trên các **AWS Service** khác nhau.

AWS Backup hỗ trợ việc backup và khôi phục dữ liệu cho các dịch vụ như **EBS, Amazon RDS, Amazon DynamoDB, EFS, và Amazon Storage Gateway**. Dịch vụ này cung cấp các tính năng như:

- Tạo và quản lý các backup plan tự động
- **Quản lý và theo dõi backup**: Người dùng có thể xem và quản lý tất cả các hoạt động backup từ một giao diện duy nhất. Cung cấp backup theo lịch (yearly/monthly/daily schedules) và retention policy.
- **Khôi phục dữ liệu**: AWS Backup cho phép khôi phục dữ liệu từ các backup đã tạo. Người dùng có thể khôi phục toàn bộ dữ liệu hoặc chỉ các phần cụ thể của nó, và có khả năng khôi phục vào các vùng khác nhau trong cùng một hoặc khác một tài khoản AWS

---
## Amazon EBS

Giải thích thêm ở [[Distributed Computing#Cloud Storage Solutions|đây]]

Amazon EBS (block storage):
- Loại block storage thường được sử dụng nhiều hơn so với instance store.
- Khi instance state chuyển sang stop/hibernate/terminate thì dữ liệu trong EBS volume không bị xóa.
- Mỗi EBS volume được gắn với 1 AZ (availability zone) cụ thể --> Lưu ý: EBS volume phải ở cùng AZ với EC2 instance, không thể kết nối Instance đến một EBS volume khác AZ.
- Mỗi EBS được chia nhỏ thành volume
- 1 EC2 instance có thể mount được nhiều EBS volume, nhưng một EBS volume chỉ có thể kết nối với một Instance.
- By default, khi 1 EC2 instance bị terminate, root EBS volume sẽ bị xóa. Nhưng ta có thể tùy chọn bỏ cài đặt mặc định này.
- Có thể gỡ EBS volume ra và gán cho một EC2 Instance khác và tiếp tục làm việc với dữ liệu trên đó.
- Dung lượng của EBS Volume chỉ có thể tăng lên, không thể giảm xuống trực tiếp.
- Do chỉ được đặt ở một AZ, một EBS volume chỉ có khả năng phục hồi AZ Resilience. Dữ liệu trên EBS được tự động sao lưu trên AZ đó, và có khả năng mất mát chỉ khi AZ gặp sự cố.

Về cấu tạo vật lý, có thể chia EBS thành hai loại chính: SSD (thường dùng hơn) và HDD.

EBS dạng SSD được tối ưu cho các công việc cần đọc/ghi thường xuyên với kích thước khối nhỏ, như đọc/ghi cơ sở dữ liệu. Có 2 loại chính:
- **General Purpose SSD (gp2, gp3)**: đây là loại EBS dùng cho hầu hết các tác vụ cơ bản, cân bằng giữa chi phí và hiệu năng.
- **Provisioned IOPS SSD (io1, io2 Block Express)**: là loại EBS hiệu năng cực cao, dùng cho các tác vụ nặng về I/O, IOPS và throughput, độ trễ thấp.

EBS dạng HDD chậm hơn SSD nên chỉ phù hợp cho các tác vụ cần tối ưu chi phí. Có hai loại:
- **Throughput Optimized HDD (st1)**: dùng cho dữ liệu **truy cập thường xuyên**, cần băng thông cao, như Big Data, Data Warehouse, xử lý log. Khác với SSD, hiệu năng của EBS HDD dùng băng thông thay vì IOPS. st1 có băng thông tối đa **500 MB/s**.
- **Cold HDD (sc1)**: dùng cho dữ liệu **truy cập ít**, rẻ hơn st1. Băng thông tối đa **250 MB/s**.

**Mã hoá Dữ liệu trên EBS:** sử dụng AWS KMS để mã hóa dữ liệu cho volume và snapshot. Tất cả EC2 Instance đều hỗ trợ kết nối với EBS volume đã mã hoá, và cũng có thể gán cả các volume có và không mã hoá vào cùng một Instance.

**IOPS**

Khi làm việc với EBS hay Block Storage nói chung, IOPS là một trong những chỉ số quan trọng nhất để đánh giá hiệu năng.

IOPS là viết tắt của **Input/Output Operations Per Second**, Đây là thông số xác định tốc độ truyền tải dữ liệu (hay **băng thông** - **throughput**) của thiết bị lưu trữ. Cụ thể:

```
Throughput (MB/s) = Block Size (MB/block) * IOPS (block/s)
```

Với EBS, kích thước khối mặc định là 4 KB, có thể tăng lên 8, 16, 32, 64 KB/block.

---
## Amazon EFS

Giải thích thêm ở [[Distributed Computing#Cloud Storage Solutions|đây]]

**Amazon EFS (File system):**
- Amazon EFS là file system **NFS-based** (Linux/Unix), **không hỗ trợ SMB protocol** native cho Windows/SharePoint (nếu muốn sử dụng File Storage trên Windows, hãy dùng FSx).
- 1 EFS file system có thể mounted với nhiều EC2 instances
- EFS và EC2 instance không cần phải ở cùng 1 AZ.
- Làm việc với EC2 instance trong multi-AZ --> High availability & scalability --> chi phí đắt (x3 EBS gp2).
- Sử dụng trong trường hợp: quản trị nội dung, web serving, data sharing,Wordpress.
- Có khả năng auto scales, pay-per-use

**Phân loại EFS:**
- **Regional EFS**: file system sao lưu dữ liệu trên nhiều AZ, bảo đảm tính khả dụng khi một AZ gặp sự cố.

![[Pasted image 20260515132857.png]]

- **One Zone EFS**: chỉ được lưu trên một AZ, trong trường hợp AZ xảy ra sự cố, có khả năng dữ liệu sẽ bị mất.

![[Pasted image 20260515132904.png]]

**Các Chế độ Hiệu năng của EFS:**
- **General Purpose**: có độ trễ thấp và là mặc định khi tạo các hệ thống tệp.
- **Max I/O**: được thiết kế cho các ứng dụng cần song song hoá cao, chịu được độ trễ lớn. Ít khi được sử dụng.

**Các Chế độ Băng thông của EFS:**
- **Elastic**: EFS tự động điều chỉnh băng thông tăng hoặc giảm phù hợp với tác vụ. Được khuyến khích cho các các vụ với yêu cầu băng thông khó đoán, đột ngột,
- **Provisioned**: người dùng tự cài đặt mức băng thông cho hệ thống tệp. Sử dụng khi dự đoán được yêu cầu băng thông của hệ thống.
- **Bursting**: phù hợp với các ứng dụng cần băng thông tăng theo dung lượng lưu trữ trong hệ thống tệp.

**Các Lớp Lưu trữ trên EFS:** Giống như S3, AWS cũng cung cấp nhiều lớp lưu trữ trên EFS để tối ưu chi phí tuỳ vào tần suất truy cập dữ liệu:

- **EFS Standard**: dùng cho dữ liệu được truy cập thường xuyên. Là lớp mặc định, độ trễ thấp nhất. Chi phí lưu trữ tại thời điểm viết bài, ở Region `us-east-1`, loại Regional, chế độ Elastic Throughput là **$0.3/GB/tháng**.
- **EFS Infrequent Access (IA)**: dùng cho dữ liệu truy cập ít cỡ vài lần trong quý. Chi phí lưu trữ tương ứng là **$0.016/GB/tháng**, rẻ hơn gần 19 lần EFS Standard.
- **EFS Archive**: dùng cho dữ liệu truy cập ít cỡ vài lần một năm. Chi phí lưu trữ tương ứng là **$0.008/GB/tháng**, rẻ hơn gần 38 lần EFS Standard.

AWS tự động cấu hình Lifecycle cho dữ liệu lưu trên EFS theo các policy sau:

- Chuyển dữ liệu đến EFS IA: sau 30 ngày kể từ lần cuối truy cập.
- Chuyển dữ liệu đến EFS Archive: sau 90 ngày kể từ lần cuối truy cập.
- Chuyển dữ liệu đến EFS Standard: Không. Mặc định, dữ liệu sẽ không được chuyển lại về EFS Standard một khi đã đến IA hoặc Archive. Nếu muốn, có thể đổi policy này thành `On first access`.

---
## Amazon FSx

**FSx:** là dịch vụ tích hợp và quản lý các hệ thống lưu trữ tệp (**file system**) phổ biến được phát triển bởi bên thứ ba, giúp ta chạy các ứng dụng cần **filesystem hiệu năng cao** mà không cần tự cài đặt hay quản lý server.

**FSx for Window File Server:** 
- Trên AWS, EFS là file storage **chỉ hỗ trợ EC2 instance** chạy **Linux**
- Dịch vụ **file storage hỗ trợ Windows** là FSx for Windows File Server, được thiết kế để tương tích với hệ điều hành này.

👉 Dùng khi:
- Ứng dụng Windows cần **SMB (shared folder)**
- Cần tích hợp với **Active Directory**

👉 Ví dụ:
- Công ty có shared drive nội bộ → migrate lên AWS
- App .NET cần đọc file qua SMB

![[Pasted image 20260513160339.png]]

Hình trên mô tả các phương thức kết nối tới FSx for Windows File Server. Có 2 cách chính:

- Cách 1 - Kết nối từ trong VPC: FSx for Windows File Server được triển khai trong 1 VPC, nên mặc định tất cả tài nguyên trong VPC đều có thể kết nối tới nó. Hay dùng nhất là EC2 Instance chạy Windows. Lưu ý là cũng **có thể** dùng các Instance chạy **Linux hay MacOS**, do bản chất chỉ cần giao tiếp theo đúng chuẩn **SMB** (_Server Message Block_) là được.
- Cách 2 - Kết nối từ on-premise: các máy chủ chạy Windows tại hạ tầng nội bộ kết nối tới FSx for Windows File Server thông qua VPN hoặc Direct Connect, sử dụng giao thức **SMB**. Nếu doanh nghiệp có sử dụng Active Directory thì có thể **tích hợp trực tiếp**, hoặc thông qua dịch vụ Directory Service trên AWS.

**FSx for Lustre:** Lustre là một **open-source file system** được thiết kế cho các ứng dụng **HPC (High Performance Computing)**, cần hiệu năng cực cao như mô phỏng khoa học, phân tích dữ liệu lớn, AI/ML. AWS tích hợp Lustre vào FSx, giúp dễ dàng triển khai và vận hành Lustre trên hạ tầng cloud.

👉 Dùng khi:
- Big Data, AI/ML, HPC
- Cần tốc độ cực cao (GB/s)

👉 Ví dụ:
- Training model ML từ dataset lớn
- Xử lý video, genomics

👉 Điểm đặc biệt:
- Tích hợp trực tiếp với **S3** (import/export data)

Hình dưới đây mô tả kiến trúc của FSx for Lustre:

![[Pasted image 20260513160823.png]]

2 cách triển khai FSx for Lustre:
- **Scratch**: dùng cho các tác vụ **ngắn hạn** (tính bằng giờ hoặc ngày), không cần lưu trữ dữ liệu lâu dài trên ổ đĩa của File Server, do không có cơ chế tự động phục hồi khi phần cứng gặp sự cố. Bù lại hiệu năng cao hơn và chi phí thấp hơn. Thông lượng cơ bản là 200 MB/s cho mỗi TiB dung lượng.
- **Persistent**: dùng cho các tác vụ **dài hạn** (tính bằng tuần hoặc tháng). Có khả năng phục hồi AZ Resilience. Với Persistent SSD, các lựa chọn thông lượng là 50, 100, 200 MB/s mỗi TiB dung lượng. Với Persistent HDD, thông lượng cơ bản là 12 MB/s mỗi TiB.

**FSx for NetApp ONTAP**: ONTAP à một hệ thống quản lý dữ liệu **đa năng** được phát triển bởi NetApp, **hỗ trợ cả file storage và block storage**, **tất cả các giao thức (NFS, SMB, iSCSI)**. ONTAP được tích hợp vào hạ tầng AWS qua dịch vụ FSx for NetApp ONTAP, giúp khách hàng dễ dàng triển khai và vận hành.

**FSx for OpenZFS:** là một file storage mã nguồn mở, được phát triển từ ZFS, hỗ trợ giao thức **NFS** tiêu chuẩn. AWS tích hợp OpenZFS vào FSx hỗ trợ đầy đủ các tính năng nổi bật, cùng với các tuỳ chọn triển khai với tính sẵn sàng cao như Single-AZ (HA) và Multi-AZ (HA).

| Đặc điểm                          | FSx for Windows File Server | FSx for Lustre | FSx for NetApp ONTAP              | FSx for OpenZFS       |
| --------------------------------- | --------------------------- | -------------- | --------------------------------- | --------------------- |
| Độ trễ                            | < 1 ms                      | < 1 ms         | < 1 ms                            | < 0.5 ms              |
| Thông lượng tối đa (cả hệ thống)  | 12-20 GB/s                  | 1000 GB/s      | 72-80 GB/s                        | 10-21 GB/s            |
| Thông lượng tối đa (cho 1 client) | 20 GB/s                     | 150 GB/s       | 18 GB/s                           | 10 GB/s               |
| IOPS tối đa (cả hệ thống)         | Hàng trăm nghìn             | Hàng triệu     | Hàng triệu                        | 1-2 triệu             |
| Kích thước tối đa                 | 64 TiB                      | Cỡ PB          | Không giới hạn                    | 512 TiB               |
| Tương thích HĐH                   | Windows, Linux, macOS       | Linux          | Windows, Linux, macOS             | Windows, Linux, macOS |
| Loại lưu trữ                      | File storage                | File storage   | **File storage và Block storage** | File storage          |
| **Giao thức**                     | **SMB**                     | POSIX          | **SMB, NFS, iSCSI**               | **NFS**               |
| Tối ưu chi phí                    | Chọn ổ HDD                  | Chọn ổ HDD     | Tự động chuyển lớp lưu trữ        | -                     |
| Nén dữ liệu (Compression)         | Có                          | Có             | Có                                | Có                    |
| Chống trùng lặp (_Deduplication_) | Có                          | -              | Có                                | -                     |

.

| **Đặc điểm**         | **Amazon EFS**                                     | **Amazon FSx (Windows/Lustre/ONTAP)**        |
| -------------------- | -------------------------------------------------- | -------------------------------------------- |
| **Hệ điều hành**     | Chủ yếu là **Linux**.                              | Windows, Linux, macOS (tùy phiên bản FSx).   |
| **Giao thức**        | NFS (v4.0, v4.1).                                  | SMB, NFS, iSCSI (tùy loại FSx).              |
| **Khả năng mở rộng** | Tự động mở rộng (Elastic).                         | Phải cấu hình dung lượng/hiệu suất ban đầu.  |
| **Hiệu suất**        | Độ trễ thấp, thông lượng tăng dần theo dung lượng. | **Cực cao** (đặc biệt là Lustre cho HPC/AI). |

Tóm tắt:

1. Chỉ dùng Linux và muốn đơn giản? → Chọn EFS.
2. Dùng Windows và SMB hoặc cần tích hợp Active Directory → Chọn FSx for Windows.
3. Training ML với dataset lớn + High Performance Computing → Chọn FSx for Lustre.
4. Hỗ trợ nhiều giao thức (SMB, NFS, iSCSI) + file storage và block storage → Chọn FSx for ONTAP.

---
## Amazon S3 

**S3 (Simple Storage Service):**
- Dịch vụ lưu trữ dạng Object với size từ 0-5 TB
- S3 hỗ trợ lưu trữ tất cả các dạng dữ liệu, từ văn bản, hình ảnh, âm thanh, đến các tập dữ liệu lớn dùng cho các ứng dụng AI.
- Cung cấp khả năng High Scalibility, availability, performance, Durability
- Là một Managed Service --> Người dùng không cần quan tâm tới hạ tầng bên dưới.
- Usecase đa dạng
- Cung cấp khả năng phân quyền, giới hạn truy cập, nhiều class lưu trữ
- Dễ sử dụng, kết hợp với nhiều service khác cho các bài toán automation, data processing.
- Đây cũng là dịch vụ lưu trữ dữ liệu với chi phí thấp nhất trên AWS.
- Lưu ý: S3 bucket có cấu trúc phẳng, không phân tầng hình cây phức tạp, tức không có các “bucket con” hay “thư mục con”, các object đều đặt ở cùng cấp ngay trong bucket --> tuy nhiên khi nhìn vào giao diện web của S3 hiển thị giống file system nhưng thực chất đó chỉ là tạo thêm tiền tố (prefix) cho key của object (vd: test-bucket/main và test-bucket/main/folder đều là các object được lưu trữ cùng cấp trong cùng 1 bucket)

**Feature of S3:**
- **Storage class**: cung cấp nhiều hình thức lưu trữ phù hợp với nhiều loại data khác nhau, phù hợp về nhu cầu access, yêu cầu về durability, thời gian lưu trữ --> khách hàng có nhiều lựa chọn phù hợp với chi phí.
- **Storage management**: Life Cycle, Object Lock, Replication, Batch Operation
- **Access Management**: resource permission, access list, block public access, control access via IAM, bucket policy, access control list, s3 access point, ownership, access analyzer, Bucket ABAC...
- **Data processing:** kết hợp với Lambda, SNS, SQS để xử lý data 1 cách nhanh chóng.
- **Auto Logging and Monitoring**: cung cấp monitor S3 bucket & cloudtrail
- manual Monitoring: log lại từng record thực hiện trên bucket
- **Analytic and insight:** phân tích storage để optimize
- **Strong consistency:** provide strong read-after-write consistency for PUT and DELETE object

**Usecase:**
- Làm nơi lưu trữ đa dạng các loại file (image, video, document, ...) và kích thước cho EC2, container, lambda, ...
- Làm data source cho các bài toán big data & data warehouse
- Vùng lưu trữ tạm thời cho bài toán ETL (extract - transform - load) khi kết hợp với lambda
- Host 1 website tĩnh (html, css, js) khi kết hợp với cloudfront




![[Pasted image 20260313110139.png]]

Tạo bucket, tạo folder, upload file/folder, move file, download file, xóa file, đặc biệt ---> chỉnh sửa object metadata để trình duyệt quyết định default action với file khi open (update mới nhất thì aws ko cho chỉnh sửa trực tiếp object metadata nữa nên sẽ dùng cách khác)

**S3 Bucket Policy:** resource policy của s3 cho mỗi bucket --> aws khuyến nghị user ko nên sài ACL trừ khi có yêu cầu đặc biệt, thay vào đó dùng bucket policy, iam policy & pre-sign URL

**Data encryption in S3:**
- Với các tổ chức có yêu cầu bảo mật thông tin cao, hoặc với dữ liệu riêng tư cần tuân thủ các quy định chống rò rỉ, dữ liệu cần được mã hoá cả khi lưu trữ (encryption at rest) và khi truyền tải (encryption in-transit).
- **Mã hoá khi truyền tải** có thể được tự động đảm bảo với kết nối HTTPS (sử dụng giao thức TLS. Người dùng chỉ cần tạo bucket policy chặn tất cả kết nối không có mã hoá TLS

```json
{
    "Version":"2012-10-17",		 	 	 
    "Statement": [{
        "Sid": "Chỉ chấp nhận kết nối có mã hoá TLS",
        "Action": "s3:*",
        "Effect": "Deny",
        "Resource": [
            "arn:aws:s3:::awscoban",
            "arn:aws:s3:::awscoban/*"
        ],
        "Condition": {
            "Bool": {
                "aws:SecureTransport": "false"
            }
        },
        "Principal": "*"
    }]
}
```

- **Mã hoá khi lưu trữ** trên S3 phức tạp hơn, chia thành hai loại chính: mã hoá phía máy khách (client-side) và phía máy chủ (server-side).
	- Client-Side Encryption: mã hóa dữ liệu trước khi gửi lên S3, trên đường truyền phải dùng HTTPS, TLS --> bảo mật cao nhất, quản lý phức tạp hơn,tăng khối lượng tính toán (khi mã hóa) phía máy khách
	- Server-Side Encryption: Thực hiện mã hóa ở máy chủ (S3), S3 nhận dữ liệu gốc từ client (có dùng HTTPS) --> lựa chọn phổ biến, giảm chi phí quản lý và tính toán ở máy khách. Có thể chia thành 3 loại:

**SSE-C:** người dùng cung cấp khóa mật mã cho S3, bắt buộc dùng HTTPS khi truyền, sau khi mã hóa và có được hash của khóa mã và ciphertext thì S3 sẽ xóa khóa mật mã --> khi cần giải mã thì người dùng sẽ cung cấp lại khóa mật mã --> Lưu ý: S3 không lưu khoá mật mã mà chỉ lưu hash của khóa --> AWS đã ngừng cung cấp dịch vụ này

**SSE-S3:**
- S3 đảm nhận quản lý khóa và mã hóa dữ liệu 
- Mỗi object sẽ được mã hóa bằng một object key riêng biệt (Data Encryption Key) được tạo ra bởi một khoá chủ S3 key được quản lý bởi S3 (AWS Managed Key)
- Sau khi mã hóa, giữ encrypted object key (do S3 key mã hóa) và data, xóa raw data và object key.
- Khi cần giải mã, S3 sử dụng khoá chủ S3 key để giải mã ra object key tương ứng, sau đó dùng nó để giải mã dữ liệu.
- Người dùng không thể quản lý khoá, không phù hợp trong môi trường đặt nặng bảo mật và kiểm soát.
- Không hỗ trợ key rotation vì nó được thực hiện bởi AWS 
- Không role seperation: nếu ta chỉ muốn s3 quản lý object và bucket nhưng không cho phép s3 có quyền giải mã để đọc dữ liệu gốc --> không thể vì key do s3 quản lý --> người khác chỉ cần có quyền `s3:GetObject` thì s3 sẽ tự động giải mã và trả về.

![[Pasted image 20260422215034.png]]


**SSE-KMS**:
- Người dùng tạo KMS Key là Customer Managed Key trong KMS
- Khi tải dữ liệu lên S3 và truy xuất dữ liệu: đầu tiên s3 sẽ kiểm tra quyền, rồi gọi API đến KMS thực hiện hành động `kms:GenerateDataKey` khi mã hóa hoặc thực hiện hành động `kms:Decrypt` khi giải mã, sau đó quy trình mã hóa và giải mã giống với SSE-S3.
- SSE-KMS khắc phục được ít nhất 2 điểm yếu của SSE-S3: _key rotation_ và _role separation_ (người khác muốn giải mã thì cần cả quyền KMS `kms:Decrypt` thay vì chỉ cần quyền `s3:GetObject`.)

Khi sử dụng **multi-part upload**, vì object sẽ được chia nhỏ ra để tải lên, mỗi phần nhỏ đều được mã hoá bằng DEK, nên S3 cần giải mã các phần này để kết hợp thành object cuối cùng, do đó cần quyền `kms:Decrypt`. Tất nhiên sau khi kết hợp, object sẽ được mã hoá lại bằng DEK rồi mới lưu trữ.

![[Pasted image 20260422215309.png]]
**S3 Buckey Key:**
- Khi sử dụng SSE-KMS, một hạn chế lớn là mỗi lần tải dữ liệu lên S3 là một lần gọi KMS API --> multi-part upload
- Với các ứng dụng có số lượng tải lên lớn, chi phí sẽ tăng lên, chưa kể việc có thể bị rate limit.
- ==> AWS đưa ra giải pháp sử dụng **bucket key**
- Dùng KMS Key tạo ra bucket key, key này được lưu trên S3 trong 1 thời gian ngắn
- Tất cả DEK dùng để mã hoá object sẽ được sinh ra bởi bucket key, thay vì KMS Key.
- Khi hết thời gian lưu trữ, plaintext của bucket key sẽ bị xóa, S3 giữ lại bản mã của bucket key (được KMS mã hóa) và các DEK được mã hóa bởi bucket key
- Khi giải mã thì gọi tới KMS giải mã bucket key rồi dùng bucket key giải mã các DEK cho từng object.
- Thiết kế này giúp S3 chỉ cần gọi KMS API một lần để tạo bucket key, và vì bucket key được lưu tạm trên S3, quá trình sinh DEK không cần đến KMS nữa. Vấn đề chi phí và hiệu năng khi tải lên một lượng lớn object được giải quyết.

![[Pasted image 20260422223455.png]]


**S3 Versioning**
- Ko bật versioning --> upload file mới là bản cập nhập của file cũ trên s3 --> bị ghi đè
- Bật versioning --> lưu trữ nhiều version của 1 file (version file trước và sau khi chỉnh sửa)
- Bật versioning --> Sau khi xóa 1 file (không chỉ rõ version ID), file đó được gán delete flag --> muốn khôi phục thì xóa flag đó
- Sau khi tắt versioning --> các file version vẫn còn giữ lại trên s3, nhưng lần upload tiếp theo sẽ ghi đè file có sẵn cùng tên (không còn versioning nữa)
- Chi phí cao hơn khi không bật versionning
- **S3 PUT:**
	- Giả sử ban đầu có 1 bucket chứa 1 object có key là sample.pdf, version ID là 1111
	- Khi tải lên 1 phiên bản mới cùng key, S3 sẽ tạo ra version ID mới (giả sử 2222) cho phiên bản này.
	- Khi truy xuất object này (ví dụ, bằng `s3:GetObject`) nếu không chỉ rõ version ID, mặc định phiên bản được đánh dấu là _Current_ này sẽ là đầu ra. Phiên bản cũ vẫn được giữ lại.
- **S3 Delete:** Khi xoá một object có versioning, có hai trường hợp:
	- Nếu không chỉ rõ version ID khi xóa: S3 gán 1 Delete Marker (flag) vào version hiện tại của object, dữ liệu các version cũ không bị xóa --> undo bằng cách xóa Delete marker (flag)
		- nếu gọi `s3:GetObject` mà không chỉ rõ version ID thì khi truy xuất không sẽ trả về dữ liệu và bị lỗi 404 Not found
		- nếu chỉ rõ versionID khi gọi `s3:GetObject`, version đó vẫn sẽ được trả về.
	- Nếu chỉ rõ version ID khi xóa: version đó sẽ bị xóa vĩnh viễn, nếu xóa version hiện tại thì version gần nhất sẽ thay thế thành version mới nhất.

**Tăng tốc S3:**
- **Multi-part Upload**: Khi upload lên S3, mặc định sẽ tải toàn bộ trong 1 PUT request --> gặp vấn đề nếu object quá lớn --> AWS hỗ trợ multi-part upload cho object từ 100 MB trở lên bằng cách chia nhỏ thành từng phần có kích thước từ 5MB đến 5GB --> khi gặp sự cố, các phần bị lỗi sẽ được thực hiện lại đúng phần đó --> Hơn nữa còn có thể thực hiện tải các phần song song với nhau.
- **Transfer Acceleration**: Một tính năng giúp tăng tốc độ truyền dữ liệu dù khoảng cách xa bằng cách tải dữ liệu đến Edge Location gần nhất thay vì trực tiếp tới bucket, rồi sử dụng hạ tầng mạng riêng của AWS đưa dữ liệu từ Edge Location tới bucket ở Region chính. Cách này nhanh hơn nhiều so với việc sử dụng hạ tầng Internet công cộng.


**S3 Presign URL**
- cấp access tạm thời cho user public (không cần tài khoản aws) tới 1 object trên s3 
- User có thể dùng presing URL để donwload/upload object trên s3 trong thời gian quy định 
- Dùng khi không muốn thay đổi ACL hoặc tạo thêm bucket policy

![[Pasted image 20260313110148.png]]
- Client lấy presign url thông qua backend server, server này có access key của IAM User có quyền tạo pre-signed URL sẽ gửi yêu cầu đến S3.
- S3 kiểm tra thông tin và quyền của IAM User, trả về pre-signed URL.
- Client sẽ sử dụng presign url này để upload/download file trực tiếp từ s3, tránh phải thao tác thông qua backend server, lúc này backend server chỉ đảm nhận hỗ trợ lấy presign url cho user, tránh tốn tài nguyên cho việc upload, download
- Lưu ý, quyền thao tác của người dùng ẩn danh sẽ giống IAM User đã tạo pre-signed URL. Ví dụ, nếu IAM User không có quyền `s3:GetObject` thì sử dụng pre-signed URL sẽ gặp lỗi `403 Forbidden error`.
- Sử dụng aws cli lấy presgin url (expired in ...). Trong thực tế thì dùng backend server publish presign url cho user

**S3 storage classes:**

**Với Dữ liệu Truy cập Thường xuyên** (nhiều lần trong tháng), hay với ứng dụng cần độ trễ thấp, có thể chọn hai lớp lưu trữ sau:

- **S3 Standard:**
	- lớp lưu trữ mặc định khi tải dữ liệu lên S3
	- Object được sao lưu trên tất cả AZ của Region (ít nhất 3 AZ)
	- S3 Standard tính phí lưu trữ theo GB mỗi tháng, phí di chuyển dữ liệu ra khỏi S3 (theo GB). Việc tải dữ liệu vào S3 là miễn phí. Ngoài ra còn tính phí theo mỗi 1000 yêu cầu.
	- S3 Standard không yêu cầu thời gian lưu trữ tối thiểu, và không có kích thước object tối thiểu. Độ trễ truy cập dữ liệu cỡ 50 - 200 ms.
	- Chi phí lưu trữ trung bình $0.022 mỗi GB mỗi tháng.
	- Mỗi 1000 yêu cầu PUT, COPY, POST, hoặc LIST tính phí $0.005. GET, SELECT là $0.0004 mỗi 1000 yêu cầu.
- **S3 Express One Zone:**
	- Lớp này phù hợp cho ứng dụng cần **độ trễ siêu thấp** (dưới 10 ms), như AI, Data Streaming, HPC (High Performance Computing).
	- Hạn chế là dữ liệu chỉ được lưu trên **1 AZ** tuỳ chọn
	- Chi phí lưu trữ gần 5 lần S3 Standard, tuy nhiên chi phí truy cập (PUT, COPY, POST, hoặc LIST, GET, SELECT) lại rẻ hơn nhiều

**Với Dữ liệu Truy cập Không Thường xuyên nhưng vẫn đảm bảo độ trễ thấp**:

- **S3 standard infrequently access (standard IA):**
	- Các tính chất lưu trữ hầu hết đều giống S3 Standard
	- Điểm khác biệt là ở chi phí: chi phí lưu trữ thấp hơn 45% so với S3 Standard, nhưng chi phí xuất dữ liệu và các thao tác PUT, COPY,  POST, LIST, GET, SELECT cao hơn S3 Standard.
	- Lớp lưu trữ này được thiết kế cho dữ liệu truy cập không thường xuyên, sẽ tiết kiệm được nhiều hơn so với S3 Standard với dữ liệu lớn. Nhưng nếu cần truy cập nhiều, chi phí phát sinh thêm có thể vượt quá phần tiết kiệm được này. 
	- S3 Standard-IA tính phí lưu trữ tối thiểu **30 ngày**, kích thước tối thiểu 128 KB.
	- Dùng S3 Standard-IA nếu cần lưu trữ lâu, quan trọng (cần sao lưu trên tất cả AZ) nhưng không truy cập nhiều.
- **S3 one-zone infrequently access (One zone IA):**
	- Chi phí lưu trữ rẻ hơn S3 Standard-IA, dùng cho dữ liệu cần lưu trữ lâu dài, không truy cập nhiều.
	- Còn lại các chi phí khác như PUT, GET, hay phí truy xuất dữ liệu đều bằng S3 Standard-IA.
	- Nhưng lớp lưu trữ này chỉ lưu dữ liệu trên 1 AZ --> chỉ dùng với dữ liệu không quan trọng và có thể dễ dàng tái tạo hoặc thay thế.
	- Phí lưu trữ tối thiểu cũng được tính là cho **30 ngày**, và kích thước tính phí tối thiểu cũng là 128 KB.

**Với Dữ liệu Cất trữ (Archived Data)**: đây là loại dữ liệu gần như không được sử dụng, nhưng vẫn cần phải lưu lại khi có yêu cầu đặc biệt. Ví dụ, doanh nghiệp cần lưu trữ hồ sơ, báo cáo tài chính, các tài liệu pháp lý trong quá khứ. **Dữ liệu kiểu này ưu tiên chi phí lưu trữ thấp hơn là tốc độ truy xuất**, do đó thường được _lưu trữ lạnh_ (trong _cold storage_). S3 cung cấp 2 lớp lưu trữ lạnh: **Glacier** và **Glacier Deep Archive**.

- **S3 Glacier:**
	- **glacier instant retrieval:**
		- Khá giống S3 Standard-IA, dữ liệu cũng được sao lưu trên **3 AZ**, vẫn có độ trễ truy xuất cỡ chục-trăm milisecond
		- phù hợp với dữ liệu truy cập ít (cỡ 1 lần/quý), nhưng khi cần vẫn có thể sẵn sàng ngay.
		- chi phí lưu trữ rẻ hơn S3 Standard-IA, chi phí mỗi 1000 yêu cầu PUT, COPY, POST, hoặc LIST, GET, SELECT và phí truy xuất dữ liệu cao hơn S3 Standard-IA
		- S3 Glacier Instant Retrieval tính phí lưu trữ **tối thiểu 90 ngày**, kích thước tối thiểu 128 KB.
	- **Glacier flexible retrieval (normal glacier):**
		- Chi phí lưu trữ rẻ hơn so với Glacier Instant, chi phí mỗi 1000 yêu cầu PUT, COPY, POST, hoặc LIST cao hơn. Nhưng GET, SELECT lại rẻ hơn rất nhiều so với Glacier Instant vì Glacier Instant hỗ trợ truy xuất dữ liệu gần như **ngay lập tức** (_instant_).
		- Phí lưu trữ tính tối thiểu cũng cho **90 ngày**. Glacier Flexible không yêu cầu kích thước tính phí tối thiểu, nhưng AWS tính thêm phí lưu 40 KB metadata cho mỗi object.
		- Lớp này phù hợp cho dữ liệu cất trữ lâu, hiếm khi cần truy cập (cỡ 1 lần/năm hoặc ít hơn).

- **S3 glacier deep archive**
	- Phí lưu trữ rẽ hơn Glacier Flexible, phí truy cập (PUT, COPY, POST, hoặc LIST) đắt hơn nhưng GET,SELECT bằng với Glacier Flexible
	- Phí lưu trữ tính tối thiểu cho **180 ngày**. Glacier Deep Archive không yêu cầu kích thước tính phí tối thiểu, nhưng AWS tính thêm phí lưu 40 KB metadata cho mỗi object.
	- S3 Glacier Deep Archive rẻ nhất, nhưng **thời gian truy xuất cũng chậm nhất**, do đó tần suất truy cập cũng nên thấp nhất (dưới 1 lần/năm).

**S3 on Outposts:** Cho phép sử dụng S3 ở on-premise

**S3 Intelligent Tiering**: Với dữ liệu có tần suất truy cập không rõ, thay đổi liên tục hoặc không dự đoán được, AWS cung cấp lớp lưu trữ này, tự động phân tích hành vi và lưu object vào lớp phù hợp để tối ưu chi phí ==> **tối ưu storage costs**

**S3 Lyfe Cycle:**
- **Transition**: giúp tự động chuyển object sang các lớp lưu trữ khác nhau khi điều kiện thoả mãn. Ví dụ, có thể đặt luật chuyển object từ S3 Standard qua S3 Standard-IA 30 ngày kể từ khi object được tạo, hoặc chuyển hẳn đến S3 Glacier Flexible Retrieval sau 1 năm kể từ khi tạo.
- **Expiration**: xoá các object quá hạn. Ví dụ, nếu cần tuân thủ quy định lưu trữ giữ liệu tối thiểu 3 năm, bạn có thể đặt luật xoá đi sau thời gian đó.
- Có thể cấu hình Lifecycle cho bucket hoặc các nhóm object.

![[Pasted image 20260422233134.png]]

**S3 Static Website Hosting**
- Không dùng server side rendering --> deploy website lên S3
- bucket > properties > static website hosting > enable --> cho phép tạo web static
- bucket > permissions >  block public access > bỏ tick block all public access > edit bucket policy
- Lưu ý: file index.html và toàn bộ source code phải nằm ở root của bucket, không để toàn bộ source code trong 1 folder.
- dùng CloudFront (trong thực tế hosting static website thì người ta dùng cả 2 service là s3 + Cloudfront cùng lúc chứ không phải chỉ sử dụng duy nhất s3)
- dùng cách này thì không có https mà chỉ có http --> muốn có thì dùng CloudFront

**Object Lock:**
- Bảo vệ dữ liệu theo mô hình WORM (Write Once, Read Many)
- Khi khóa 1 object, không ai (kể cả root) có thể xóa hoặc ghi đè lên nó trong một khoảng thời gian xác định.
- Object Lock hoạt động dựa trên cơ chế Versioning (bắt buộc phải có)
- Khi ta bật Object Lock cho một Bucket, mọi object trong đó sẽ được bảo vệ bởi hai thành phần chính:
	- **Retention Period:** thiết lập một mốc thời gian (ví dụ: 1 năm). Trong suốt thời gian này, object không thể bị xóa.
		- **Governance Mode**: Người dùng có quyền đặc biệt (permission `s3:BypassGovernanceRetention`) vẫn có thể xóa object hoặc thay đổi cài đặt khóa. Thường dùng để thử nghiệm hoặc bảo vệ nội bộ.
		- **Compliance Mode:** Không một ai, kể cả tài khoản Root của AWS, có thể xóa object cho đến khi hết hạn.
	- **Legal Hold**:
		- Legal Hold không có ngày hết hạn. 
		- Người dùng (với quyền `s3:PutObjectLegalHold`) đặt Legal Hold lên một phiên bản object, và phiên bản này sẽ bị “khoá” (không ai có thể thay đổi, xoá object) cho đến khi Legal Hold được gỡ bỏ bởi người dùng có quyền `s3:PutObjectLegalHold`.

**S3 event trigger**
Demo S3 event trigger with Lambda
- bucket > properties > Event notifications > create event notification

**Sao chép Dữ liệu S3**:
Replication rule trong AWS S3 hỗ trợ tự động sao chép dữ liệu từ bucket nguồn tới bucket đích ở cùng Region, khác Region, thậm chí khác tài khoản AWS.

Nếu region chính bị lỗi → vẫn còn dữ liệu ở nơi khác
Tăng tốc truy cập (Multi-region): User ở nhiều nơi có thể truy cập dữ liệu gần hơn --> giảm latency

Tuân thủ compliance: Lưu bản copy ở region theo quy định (ví dụ data phải ở EU), Có thể kết hợp với encryption

**Same-Region Replication (SRR)**: sao chép object sang một S3 bucket cùng Region, hữu ích khi:
- Có nhiều ứng dụng, mỗi ứng dụng lưu log ở một bucket, và cần tổng hợp log vào một bucket duy nhất.
- Cần sao chép dữ liệu trực tiếp giữa môi trường (tài khoản) development và production.
- Backup nội bộ

**Cross-Region Replication (CRR)** sao chép object giữa các bucket S3 ở các Region khác nhau. Thường dùng khi:
- Cần đáp ứng yêu cầu bảo vệ dữ liệu chặt chẽ: dù S3 mặc định lưu trữ dữ liệu trên tất cả AZ, có khả năng phục hồi Region Resilience, với các doanh nghiệp lớn có yêu cầu bảo vệ dữ liệu cao hơn, có thể dùng CRR để sao chép dữ liệu sang một hoặc nhiều Region khác, tăng khả năng phục hồi lên Global Resilience.
- Giảm độ trễ: khi phục vụ khách hàng ở các vị trí địa lý khác nhau, có thể giảm độ trễ truy cập object bằng cách đồng bộ dữ liệu ở nhiều Region với CRR hai chiều.

Bất kể là loại sao chép nào, nguyên lý cũng rất đơn giản. Ta chỉ cần tạo _replication rule_ trong S3, trong đó xác định bucket nguồn, bucket đích (cả hai đều cần bật Versioning), và cấu hình một IAM Role có các quyền cần thiết để sao chép object thông qua **Permission Policy**

Replication chỉ áp dụng cho object mới (sau khi rule được bật), Không replicate object cũ (trừ khi dùng batch replication)

Trường hợp sao chép khác tài khoản, dữ liệu sao chép tới bucket đích **thuộc sở hữu của tài khoản nguồn**. Có thể cấu hình replication rule để chuyển quyền sở hữu cho tài khoản đích.

Dữ liệu sao chép tới bucket đích sẽ không được mã hoá. Nếu muốn mã hoá cần cấu hình thêm.

Ở bucket đích, có thể trực tiếp sao chép dữ liệu đến lớp lưu trữ khác (như S3 Glacier Flexible Retrieval, S3 Glacier Deep Archive). 

**Inventory rule:**
- là cơ chế giúp tạo báo cáo (report) định kỳ về toàn bộ object trong bucket.
- Thay vì phải gọi API list từng object (rất chậm khi có hàng triệu file),S3 Inventory sẽ tự tạo sẵn một file danh sách đầy đủ object
- Một file inventory (CSV / ORC / Parquet) có thể chứa:
	- Key (tên file)
	- Size
	- Last modified time
	- Storage class (STANDARD, GLACIER,…)
	- Encryption status
	- Replication status
	- Version ID (nếu bật versioning)
	- ETag (checksum)
- Tần suất chạy: Daily, Weekly
- Output có thể lưu vào 1 S3 bucket khác
- Usecase: Audit & quản lý dữ liệu, kiểm tra thông tin xem có bao nhiêu file, file nào không mã hóa hay không được replicate

**Request Pays**:

Giả sử công ty A ở Mỹ (US) lưu trữ dữ liệu trên S3 bucket của họ, công ty A muốn chia sẻ dữ liệu cho công ty B ở Châu Âu (**khác Region**). Mặc định, Công ty A sẽ chịu chi phí **data transfer out** nếu công ty B truy cập dữ liệu trong S3 bucket của công ty A. Nhưng khi kích hoạt **Request Pay** trên S3 bucket của công ty A, requester (ở đây là công ty B) sẽ chịu **toàn bộ chi phí requests (GET, PUT) và data transfer out** (từ US sang EU). Công ty A sẽ không trả phí transfer, chỉ trả phí storage.

---
## AWS Storage Gateway

**Storage Gateway:** là một dịch vụ lưu trữ linh động giữa hạ tầng nội bộ (on-premise) và AWS (_hybrid storage_), giúp sao lưu, di chuyển dữ liệu lên AWS, hoặc tận dụng AWS để mở rộng lưu trữ nội bộ.

Storage Gateway kết nối hạ tầng nội bộ (on-premise) với các dịch vụ lưu trữ trên AWS, thường dùng với 3 mục đích:

- **Migration**: Di chuyển dữ liệu từ hạ tầng nội bộ lên AWS
- **Backup**: Sao lưu dữ liệu từ hạ tầng nội bộ lên AWS, dự phòng khi có sự cố với hạ tầng nội bộ (_disaster recovery_)
- **Extension**: Tận dụng AWS để mở rộng lưu trữ nội bộ

Storage Gateway có thể được triển khai theo 3 cách chính:

- **Virtual Machine**: triển khai trên một máy ảo ở hạ tầng nội bộ. Cách này **phổ biến nhất**, dễ triển khai, chạy được trên nhiều nền tảng ảo hóa (_hypervisor_) khác nhau.
- **Hardware Appliance**: AWS cung cấp phần cứng tích hợp Storage Gateway, thường dùng cho các doanh nghiệp có nhu cầu lưu trữ lớn và muốn giải pháp phần cứng chuyên dụng.
- Triển khai trên một **EC2 Instance**.

**Volume Gateway:** volume ở đây bản chất là **block storage**. Volume Gateway là một ổ đĩa ảo **trên AWS**, có thể được gắn (_mount_) vào máy chủ nội bộ qua giao thức **iSC SI**. Volume Gateway có 2 chế độ hoạt động chính: **Stored Volume** và **Cached Volume**, tuỳ thuộc vào dữ liệu ở hạ tầng nội bộ được lưu trữ **toàn bộ** hay **một phần**.

**Stored Volume:** Chế độ này lưu trữ **toàn bộ dữ liệu** ở hạ tầng nội bộ, đồng thời **sao lưu lên AWS**. Đây bản chất là một phương án sao lưu dữ liệu, còn việc truy cập dữ liệu vẫn trên hạ tầng nội bộ. Dữ liệu được sao lưu **bất đồng bộ** lên AWS dưới dạng **EBS snapshot**, dùng để phục hồi dữ liệu khi có sự cố với hạ tầng nội bộ.

![[Pasted image 20260428142840.png]]

**Giải thích chi tiết**

**Ở phía hạ tầng nội bộ:**
- Người dùng cài đặt Storage Gateway trên một máy ảo, rồi tạo một hoặc nhiều ổ đĩa ảo (**Volume Storage**) trên đó.
- Ổ đĩa ảo này được đồng bộ với hệ thống lưu trữ nội bộ, có thể là:
    - **Direct Attached Storage (DAS)**: ổ đĩa gắn trực tiếp vào máy chủ, không qua mạng.
    - **Network Attached Storage (NAS)**: thiết lưu trữ được truy cập qua mạng nội bộ (LAN), tương tự như EFS.
    - **Storage Area Network (SAN)**: là mạng lưu trữ chuyên dụng, hiệu năng rất cao. dùng trong các doanh nghiệp lớn
- Sau khi đồng bộ, ổ đĩa ảo này được gắn vào máy chủ nội bộ qua giao thức **iSCSI**, cho phép đọc/ghi dữ liệu như một ổ đĩa thông thường.
- **Upload Buffer**: là một vùng đệm để chuẩn bị dữ liệu trước khi tải lên AWS.

**Ở phía AWS:**
- Gateway VM kết nối đến AWS qua một Endpoint, tải dữ liệu từ Upload Buffer lên AWS, mã hoá rồi lưu trên S3.
- Hỗ trợ sao lưu lũy kế (_incremental backup_) dưới dạng EBS snapshot. Khi tạo snapshot mới ở Gateway VM, chỉ lưu lại những thay đổi kể từ snapshot trước đó.
- Snapshot có thể dùng để tạo ổ EBS mới trên AWS, hoặc cũng có thể phục hồi ổ đĩa ảo trên hạ tầng nội bộ nếu cần.

Mỗi Gateway VM hỗ trợ tối đa **32** ổ đĩa ảo, mỗi ổ có dung lượng từ 1 GiB đến **16 TiB**, tức tổng dung lượng tối đa **512 TiB**.

**Cached Volume:** chế độ này chỉ lưu trữ **một phần dữ liệu được truy cập thường xuyên** ở hạ tầng nội bộ (coi như **cache**), còn lại chuyển lên S3 là nơi lưu trữ chính. Cách thức này phù hợp khi không muốn mở rộng hạ tầng lưu trữ nội bộ, nhưng vẫn muốn tối ưu độ trễ khi truy cập dữ liệu thường xuyên.

![[Pasted image 20260428143458.png]]
**Giải thích chi tiết:**

**Ở phía hạ tầng nội bộ:**
- Vẫn cài đặt Storage Gateway trên một máy ảo, tạo ổ đĩa ảo trên đó, rồi gắn vào máy chủ nội bộ qua **iSCSI**.
- Không có hạ tầng lưu trữ nội bộ (DAS, NAS, SAN) nào, do nơi lưu trữ chính là S3 trên AWS.
- **Cache Storage**: là một vùng lưu trữ cục bộ để lưu trữ dữ liệu được truy cập thường xuyên, giảm độ trễ khi truy cập dữ liệu.
- **Upload Buffer**: vẫn có để chuẩn bị dữ liệu mới trước khi tải lên AWS.

**Ở phía AWS:**
- Dữ liệu được lưu trữ trên S3, có mã hoá khi lưu trữ (SSE). Nhưng không thể thấy những dữ liệu này trên giao diện S3 hay API.
- Cũng hỗ trợ sao lưu lũy kế dưới dạng EBS snapshot và phục hồi dữ liệu tương tự như Stored Volume Gateway.

Giống Stored Volume, Cached Volume Gateway cũng hỗ trợ tối đa **32** ổ đĩa ảo, mỗi ổ có dung lượng từ 1 GiB đến **16 TiB**, tức tổng dung lượng tối đa **512 TiB** mỗi Gateway.

**S3 File Gateway:** dùng khi cần làm việc với dữ liệu dạng tệp (_file_) trên hạ tầng nội bộ. Cơ chế hoạt động như sau:
- Người dùng cài đặt S3 File Gateway trên một máy ảo ở hạ tầng nội bộ, rồi tạo một hoặc nhiều **File Share** (là một thư mục lớn chứa các thư mục con và tệp tin) trên đó. **Mỗi File Share tương ứng với một S3 Bucket**.
- File Share được truy cập từ máy chủ nội bộ thông qua giao thức NFS cho Linux hoặc SMB cho Windows. Chỉ hỗ trợ **NFS/SMB**
- Tệp tin ghi vào File Share sẽ được lưu dưới dạng object trên S3, với object key là đường dẫn tệp tin trong File Share. Ví dụ, tệp tin `/folder1/awscoban.md` sẽ được lưu dưới dạng object với key là `folder1/awscoban.md`. **Mỗi tệp tương ứng với một object**. Khi tệp tin được cập nhật trên File Share, một phiên bản mới của object sẽ được tạo trên S3.
- Ngoài ra, dữ liệu thường xuyên được truy cập sẽ được lưu trong **cache** tại máy ảo.

![[Pasted image 20260428143736.png]]
S3 File Gateway hỗ trợ các lớp lưu trữ trong S3. Khi tạo File Share, người dùng có thể chọn lớp lưu trữ mặc định cho các tệp tin, rồi tạo Life Cycle policy để tự động chuyển đổi lớp lưu trữ theo tần suất truy cập nhằm tối ưu chi phí.

**Tape Gateway:**

Dữ liệu băng từ (_tape_) là một phương pháp lưu trữ truyền thống, thường dùng cho dữ liệu cũ (**archived data**). Tape Gateway là giải pháp sao lưu dữ liệu lên AWS, thay thế thư viện băng từ vật lý (_Physical Tape Library_) bằng băng từ ảo (_Virtual Tape Library_) lưu trên S3 Glacier hoặc Glacier Deep Archive.

![[Pasted image 20260428144039.png]]

- Người dùng vẫn cài đặt Tape Gateway trên một máy ảo ở hạ tầng nội bộ. Rồi tạo **Virtual Tape Library (VTL)** trên Gateway. VTL là tổ hợp nhiều **Virtual Tape** (băng từ ảo), mỗi băng có dung lượng từ 100 GiB đến 15 TiB. 1 Tape Gateway ứng với 1 VTL, chứa tối đa 1500 băng từ ảo hoặc tổng 1 PiB dữ liệu trên toàn bộ các băng từ ảo.
- **Tape Drive**: một thiết bị ảo để đọc/ghi dữ liệu vào băng từ ảo, tương ứng với ổ đĩa để đọc/ghi băng từ vật lý.
- **Media Changer**: một thiết bị ảo để quản lý việc di chuyển băng từ ảo giữa Tape Drive và Storage. Tương ứng với cánh tay robot trong thư viện băng từ vật lý.
- Máy chủ nội bộ truy cập Tape Gateway qua giao thức **iSCSI**, dùng phần mềm sao lưu để ghi dữ liệu vào Tape Gateway như một thiết bị băng từ vật lý thông thường. Tape Gateway tải dữ liệu lên S3.

Ở phía AWS:
- **Archive**: trong băng từ vật lý, một băng từ sau khi ghi đầy sẽ được chuyển vào kho lưu trữ lâu dài (_archive_). Tương tự, khi một Virtual Tape được ghi đầy, nó sẽ được “đóng” và chuyển vào một **Virtual Tape Shelf** (hiểu như một “giá sách” ảo) trên AWS, rồi lưu vào Glacier hoặc Glacier Deep Archive để tiết kiệm chi phí.
- **Retrieve**: khi cần truy cập dữ liệu đã lưu trữ, người dùng có thể yêu cầu Tape Gateway lấy băng từ ảo từ Virtual Tape Shelf về Tape Gateway. Không thể đọc trực tiếp từ Virtual Tape Shelf.

---
# Notes for SAA-C03 Exam

1. `LEAST operational overhead`: nghĩa là ưu tiên các dịch vụ **serverless, fully managed** của AWS để giảm thiểu việc quản lý server, scaling, patching, v.v.

2. `MOST operationally efficient`: nghĩa là automation cao, ít công sức quản trị, dễ quản lý, chi phí tối ưu, hỗ trợ chính sách lưu trữ dài hạn (retention policy), và tích hợp tốt với các dịch vụ AWS, sử dụng decoupling, serverless.

3. `decoupling`: tách rời các thành phần hệ thống để chúng không phụ thuộc trực tiếp vào nhau. ví dụ thay vì **Service A → gọi trực tiếp → Service B** thì ta sẽ cho **Service A → Queue/Message → Service B**. ví dụ chi tiết:

❌ Coupled (phụ thuộc chặt)
- User upload file
- Backend gọi xử lý ảnh (image processing)
- Nếu service xử lý ảnh bị lỗi → request fail ❌

✅ Decoupled (tách rời)
- User upload file
- Backend gửi message vào queue
- Worker xử lý ảnh đọc từ queue
➡️ Nếu worker chết → message vẫn nằm trong queue  
➡️ Hệ thống không bị crash

Ví dụ các dịch vụ decoupling: SQS, SNS, Lambda, EventBridge, Kinesis, MSK

4. `batch processing`

- là cách xử lý dữ liệu **theo từng nhóm lớn (batch)** thay vì xử lý ngay lập tức từng request.
- Dữ liệu sẽ được **thu thập lại** và sau đó sẽ **xử lý một lần theo lịch (schedule)** hoặc khi đủ lượng
- Ví dụ: Server sinh log liên tục, không nên gửi từng log đơn lẻ đi xử lý --> Gom lại → xử lý mỗi 5 phút / 1 giờ
- Các dịch vụ dùng batch processing: AWS Batch, EMR, Glue, S3
- So sánh với real time processing:

| Tiêu chí        | Batch Processing   | Real-time Processing |
| --------------- | ------------------ | -------------------- |
| Thời gian xử lý | Trễ (delay)        | Ngay lập tức         |
| Dữ liệu         | Theo lô (batch)    | Từng event           |
| Use case        | Báo cáo, analytics | Chat, notification   |

5. `throttling`: là việc **giới hạn tốc độ (rate limit)** mà một hệ thống cho phép request được xử lý. Nếu vượt quá giới hạn → request sẽ bị reject hoặc delay.

