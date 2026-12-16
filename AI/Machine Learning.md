**Insight-driven**: ==Data collection --> Data processing --> Data validation & Grasping (trực quan hóa, thống kê)== -->Analysis hypothesis testing & ML --> Insight & Policy Decision

==>3 bước đầu chiếm 70-90% thời gian và công sức của toàn bộ quy trình

**Product-driven**: Business understanding (hiểu bài toán, nhu cầu thực tế) --> Analytic approach (biến về 1 bài toán phân tích data/ML - phân loại/hồi quy/...) --> Data requirements (đặt ra các ràng buộc, yêu cầu về data) --> Data collection --> Data understanding --> Data preparation (preprocessing) --> Modeling --> Evaluation (Rất quan trọng) --> Deployment --> Feedback (user dùng và ta nhận phản hồi từ họ)

```ad-note

***Mỗi bước quy trình nếu gặp vấn đề thì có thể quay lại các bước trước đó***
```

**Machine Learning**: một máy có thể học nếu hệ thống cải thiện hiệu suất (performance) của nó theo tiêu chí `P` tại một nhiệm vụ (task) `T` và dựa trên kinh nghiệm (experience) `E`. Khi đó ta gọi máy đó có khả năng học.

**Ví dụ:** Xét hệ thống máy chủ email
- `T`: filter/predict tất cả email được coi là "spam"
- `P`: Độ chính xác của việc dự đoán (prediction), đó là phần trăm số email được phân loại đúng vào trạng thái normal/spam
- `E`: kinh nghiệm - thu thập các email của quá khứ với label tương ứng normal/spam. Gọi là tập dữ liệu huấn luyện

```
# A mapping (function)
f: x -> y
- x: dữ liệu, kinh nghiệm từ quá khứ
- y: dự đoán, kiến thức mới, kinh nghiệm mới 
```

```
# Sau khi học: y = f(x)
- Ta thu được 1 model, 1 hàm học (hàm f())
- Ta có thể dùng model/function (hàm f) đó để dự đoán hoặc suy luận ra những kiến thức mới, kinh nghiệm mới
```

Chia bài toán học thành 2:
- **Học có giám sát (Supervised learning)**: cho 1 hàm `y = f(x)` học từ một tập dữ liệu huấn luyện `{x1, x2, ..., xn, y1, y2, ..., yn}`. Từ đó ta có: `yi =(xấp xỉ) f(xi)` ở mỗi `i` tương ứng.
	- **Classification** (phân loại): nếu kết quả y chỉ thuộc về một tập rời rạc, ví dụ: {spam, normal}.
		- **Multiclass classification**: mỗi output y chỉ thuộc về 1 trong các label xác định trước, mỗi quan sát x chỉ có 1 label.
		- **Multilabel classification:** với mỗi x có nhiều label khác nhau, mỗi y là một tập con của label
	- **Regression** (hồi quy): nếu y là một số thực (miền vô hạn). Ví dụ: dự đoán chỉ số chứng khoáng
- **Học không giám sát (Unsupervised learning)**: Cho 1 hàm `y = f(x)` học từ một tập dữ liệu huấn luyện {x1,x2,...,xn} (không có y)
	- y có thể là 1 data cluster
	- y có thể là 1 hidden structure
	- y có thể là 1 trend
	- Ví dụ: 
- Other: semi-supervised learning, reinforcement learning

**Design a learning system**
- Select a training set: là 1 bước trong 
- Determine the type of the function to be learned:
	- F: X -> {0,1} (multiclass classification)
	- F: X -> set of the labels/tags (multilabel classification)
	- F: X -> R (regression)
- Select a representation for the function: chọn mô hình, hàm học
	- Linear
	- A neural network
	- A decision tree
- Chọn thuật toán tốt để học hàm

Some issues in ML:
- Dữ liệu training: bao nhiêu observations là đủ để học, kích thước training set có ảnh hưởng performance của ML không.
- **No-free-lunch theorem**: Không có thuật toán nào hiệu quả nhất trên mọi miền ứng dụng. Khi giải quyết bài toán mới, phải tìm ra 1 giải thuật tốt nhất cho nó
- Giới hạn của thuật toán học, khả năng tổng quát hóa (generalization) của hệ thống (mục tiêu quan trọng trong ML). Nếu không có khả năng generalization --> overfitting

**Overfitting**: hàm h được gọi là overfitting nếu tồn tại một hàm g khác, trong đó:
- Hàm g có thể tệ hơn hàm h đối với training data
- Hàm g tốt hơn hàm h với dữ liệu tương lai
Nguyên nhân overfitting: The trained function/model quá phức tạp hoặc quá nhiều tham số, Dữ liệu training bị lỗi hoặc nhiễu, kích thước dữ liệu quá bé
**Kỹ thuật Regularization**

Theo thống kê về việc phân tích dữ liệu:
- Thời gian thu thập: 19%
- Thu xếp và làm sách dữ liệu: 60%
- Tạo tập dữ liệu huấn luyện: 3%
- Khai phá: 9%
- Cải thiện thuật toán: 4%
- Khác: 5%

Tiền xử lý để làm gì:
- Thuật tiện cho việc lưu trữ, truy vấn
- Các model ML thường làm việc với data có cấu trúc: matrix, vector, string,...

How to collect data:
- Lấy mẫu (sampling)
- Kỹ thuật: 
	- crawling
	- Crowd-sourcing: survey
	- logging: lưu lại lịch sử tương tác của user, truy cập sản phầm, ...
	- scraping: tìm kiếm nguồn dữ liệu trên các website, tải về, bóc tách, lọc,...

How to handle data:
- Lọc nhiễu, làm sạch, số hóa,...

Data collection: Input (Vấn đề cần giải quyết) --> Output (Mẫu dữ liệu)

Sampling:
- What: lấy tập mẫu nhỏ, phổ biến để đại diện cho lĩnh vực cần học.
- Why: không thể học toàn bộ, giới hạn về thời gian và khả năng tính toán.
- How: thu thập các mẫu thực tế, hoặc các nguồn chứa data web, database,...
	- Variety (tính đa dạng): tập mẫu thu được đủ đa dạng để phủ hết các ngữ cảnh của lĩnh vực.
	- Bias: dữ liệu cần tổng quát, không bị sai lệch, thiên vị về 1 bộ phận nhỏ nào đó của lĩnh vực.

Tính đầy đủ
Tính trung thực (integrity): đảm bảo data từ nguồn chính thống, chứa giá trị chính xác trên thực tế.
Tính đồng nhất (Homogeneity): ví dụ: rating --> "1,2,3" hoặc "A,B,C"
Tính cấu trúc

Kỹ thuật preprocessing:
- Cleaning: loại bỏ thứ bị nhiễu, khác biệt lớn với các mẫu còn lại. Mẫu dữ liệu có thể bị trống nhưng cần có chiến lược phù hợp (bỏ qua và không đưa vào, bổ sung các trường còn thiếu)
	- Điến giá trị bị thiếu: điền bằng tay, gán label đặc biệt, gán giá trị trung bình, tìm giá trị có xác suất lớn nhất điền vào (hồi quy, suy diễn Bayes)
- Integrating: Tích hợp các dữ liệu như phi cấu trúc, text trong website, email, báo, ảnh, video, biểu đồ, dna, .. thành 1 dạng có cấu trúc chung --> khi muốn dùng dữ liệu từ nhiều nguồn khác nhau
- Transforming: trích xuất đặc trưng --> trong từng lĩnh vực cụ thể, từng loại dữ liệu sử dụng các kỹ thuật xuất đặc trưng ngữ nghĩa khác nhau (dữ liệu text, hình ảnh, ...)
	- Feature discretization (rời rạc hóa): gom nhóm các giá trị
	- Feature normalization: chuẩn hóa giá trị thuộc tính về cùng 1 miền giá trị, dễ dàng trong tính toán
	- Giảm kích cỡ: giúp tăng tốc quá trình học.
	- Feature selection: có thể xóa bỏ các thuộc tính không liên quan, dư thừa
	- Dimension reduction: dùng thuật toán (PCA, ICA, LDA, ...) để biến đổi dữ liệu
	- Trừu tượng hóa

**Linear regression**


**Giai đoạn huấn luyện**: thử --> sai --> coi kết quả --> điều chỉnh tham số --> thử lại.
**Giai đoạn suy luận**


nhận data --> dự đoán --> tính sai số --> điều chỉnh trọng số --> cập nhập

**Lan truyền xuôi**
**Hàm mất mát**: Loss càng nhỏ, model dự đoán càng chính xác

**Lan truyền ngược**

tham số gây ảnh hưởng nhiều --> điều chỉnh nhiều hơn
tham số gây ảnh hưởng ít --> điều chỉnh ít hơn



---
# Các khái niệm

Trong Machine Learning (ML), mọi dữ liệu (văn bản, hình ảnh, âm thanh, thông tin người dùng) đều phải được số hóa trước khi đưa vào mô hình.

**Kiểu dữ liệu thường gặp trong ML:** 
- **Dữ liệu số (Numerical):** 
	- **Liên tục (Continuous):** Giá trị có thể nhận vô số số thực trong một khoảng. _Ví dụ:_ Giá nhà ($1.5$ tỷ, $2.35$ tỷ), nhiệt độ, chiều cao, tốc độ xe.
	- **Rời rạc (Discrete):** Giá trị là các số đếm nguyên ($0, 1, 2, \dots$). _Ví dụ:_ Số phòng ngủ trong căn nhà, số lượt click quảng cáo, số sản phẩm trong giỏ hàng.
- **Dữ liệu phân loại (Categorical):**
	- **Định danh (Nominal):** Các nhóm không có thứ tự hơn kém. _Ví dụ:_ Giới tính (Nam, Nữ), Thành phố (Hà Nội, TP.HCM, Đà Nẵng), Màu sắc (Đỏ, Xanh). _Cách xử lý:_ Mã hóa bằng One-Hot Encoding hoặc Target Encoding.
	- **Thứ bậc (Ordinal):** Các nhóm có trật tự rõ ràng nhưng khoảng cách giữa các bậc không đo lường chính xác bằng số học. _Ví dụ:_ Trình độ học vấn (Tiểu học < Trung học < Đại học), Đánh giá sao (1 sao < 2 sao < 5 sao), Mức độ hài lòng. _Cách xử lý:_ Mã hóa bằng Label Encoding / Ordinal Encoding giữ nguyên thứ tự ($1, 2, 3$).
- **Dữ liệu phi cấu trúc (Unstructured Data):**
	- **Văn bản (Text):** Chuỗi ký tự, từ ngữ $\rightarrow$ Cần mã hóa qua Tokenizer và đưa về Vector nhúng (Embeddings).
	- **Hình ảnh (Image):** Lưới các giá trị cường độ sáng ($0 - 255$) $\rightarrow$ Chuyển thành ma trận/tensor chuẩn hóa về $[0, 1]$ hoặc $[-1, 1]$.
	- **Âm thanh (Audio):** Dạng sóng dao động theo thời gian $\rightarrow$ Thường chuyển thành biểu đồ phổ âm (Spectrogram) dưới dạng ma trận 2D.
	- **Chuỗi thời gian (Time-Series):** Giá trị số đi kèm mốc thời gian tuần tự $\rightarrow$ Cần xử lý tính trễ (lag), xu hướng (trend) và tính mùa vụ (seasonality).

**Phân cấp biểu diễn theo bậc toán học (Tensors)**
Toàn bộ biểu diễn số học thực chất đều nằm trong một họ chung gọi là **Tensor** (với số bậc/chiều khác nhau):
- **Scalar (Tensor bậc 0):** Đại diện cho một giá trị vô hướng/đơn biến đơn lẻ (nhãn phân loại nhị phân $0/1$, loss value, learning rate). Ví dụ: Diện tích một căn nhà = $75$.
- **Vector (Tensor bậc 1):** Mảng 1 chiều chứa các đặc trưng (feature) của 1 mẫu dữ liệu. Vector thường dùng để mô tả **một mẫu dữ liệu đơn lẻ (sample)**, trong đó mỗi số tương ứng với một **đặc trưng (feature)**.
- **Matrix (Tensor bậc 2):** Mảng 2 chiều chứa bảng dữ liệu mẫu $(N \times d)$, ma trận trọng số, ma trận kề trong đồ thị. Đại diện cho **một tập hợp nhiều đối tượng** hoặc **trọng số mô hình**.
- **3D Tensor (Tensor bậc 3):** Xử lý ngôn ngữ tự nhiên (NLP), chuỗi thời gian, tín hiệu âm thanh
    - _Chuỗi thời gian / Văn bản:_ $(\text{Batch}, \text{Sequence Length}, \text{Features})$.
    - _Ảnh xám đơn sắc:_ $(\text{Height}, \text{Width}, 1)$.
- **4D Tensor (Tensor bậc 4):** Thị giác máy tính (CV), phân tích ảnh y tế, video
    - _Ảnh màu (RGB):_ $(\text{Batch}, \text{Channels}, \text{Height}, \text{Width})$ hoặc $(\text{Batch}, \text{Height}, \text{Width}, \text{Channels})$.
- **5D Tensor (Tensor bậc 5):** Thị giác máy tính (CV), phân tích ảnh y tế, video
    - _Video / Dữ liệu y tế 3D:_ $(\text{Batch}, \text{Frames/Depth}, \text{Channels}, \text{Height}, \text{Width})$ phục vụ các bài toán thị giác máy tính theo dòng thời gian hoặc chụp cộng hưởng từ (MRI/CT).



Data Leakage

Overfitting

Generalization

Kỹ thuật Regularization

Error/Loss function

Chia dữ liệu thành 3 bộ: train set, validation set, test set

gradient descent

---
# Preprocessing Techniques

## Data Cleaning

**Missing Values**:
- Dữ liệu có thể chứa `NaN`, `null`, hoặc giá trị bị thiếu.
- Cách xử lý:
	- Xóa row chứa missing value hoặc column có quá nhiều missing value
	- Fill giá trị (Imputation:

| Kiểu dữ liệu | Cách thường dùng                     |
| ------------ | ------------------------------------ |
| Numerical    | Mean, Median                         |
| Categorical  | Mode                                 |
| Time series  | Forward fill / Backward fill         |
| Advanced     | KNN Imputation, Iterative Imputation |

**Encoding dữ liệu categorical**:
- Label Encoding: 
```
Male   → 0
Female → 1

Low → 0
Medium → 1
High → 2
```
- One-Hot Encoding:
```
Red  Blue  Green
 1    0     0
 0    1     0
 0    0     1
```

**Duplicates**

**Invalid Values**

---
## Feature Engineering

## Feature Scaling 

**Standardization**

**Min-Max Scaling**

---
## Normalization

## Discretization / Binning

## Outlier Handling

**IQR**

**Z-score**
## Dimensionality Reduction

## Feature Selection

Filter methods

Ví dụ:

- Correlation
- Chi-square
- ANOVA
- Mutual Information

Wrapper methods

Ví dụ:

- Recursive Feature Elimination (RFE)

Embedded methods

Ví dụ:

- L1 / Lasso
- Tree-based feature importance

---
## Handling Imbalanced Data

Oversampling
Undersampling
Class Weight
## Handling Time-series Data

---

# Supervised Learning
## Classification

- Multiclass classification
- Multilabel classification

### K-Nearest Neighbors (KNN)

### Logistic Regression

### Decision Tree

### Random Forest

### Naive Bayes

### Gradient Boosting

XGBoost 
LightGBM 
CatBoost

---
## Regression
### Linear Regression

**Linear Regression (hồi quy tuyến tính)** là thuật toán Machine Learning dùng để dự đoán một **giá trị liên tục**.
Ví dụ:
- Dự đoán giá nhà: `2.5 tỷ`
- Dự đoán lương: `18 triệu`
- Dự đoán nhiệt độ: `31.5°C`
- Dự đoán doanh thu: `120 triệu`
- Dự đoán thời gian giao hàng: `42.7 phút`

Ví dụ: Có diện tích nhà → dự đoán giá nhà. Ta có thể nhận ra một quy luật: `diện tích tăng --> giá nhà tăng` --> Linear Regression cố gắng tìm một **đường thẳng** mô tả mối quan hệ đó.

**Lưu ý:** Thuật toán gọi là Linear Regression vì nó giả định một quan hệ tuyến tính. Nếu dữ liệu có dạng curve mạnh --> Linear Regression có thể không phù hợp

```ad-note
Dùng Linear Regression khi target là số liên tục và quan hệ giữa features → target có thể được mô hình hóa tương đối tốt bằng một hàm tuyến tính.
```

- Trường hợp 1: target là giá trị liên tục:

|Bài toán|Target|Linear Regression?|
|---|---|---|
|Dự đoán giá nhà|3.2 tỷ|✅|
|Dự đoán lương|18 triệu|✅|
|Dự đoán doanh thu|250 triệu|✅|
|Dự đoán nhiệt độ|31.5°C|✅|
|Dự đoán thời gian giao hàng|35.7 phút|✅|
|Dự đoán số lượng sản phẩm bán ra|152|⚠️|
|Phân loại spam|Spam / Not spam|❌|
|Phát hiện fraud|Fraud / Not fraud|❌|
|Dự đoán mèo/chó|Cat / Dog|❌|

- Trường hợp 2: Khi mối quan hệ giữa X và y gần tuyến tính, không dùng Linear Regression trong các quan hệ phi tuyến tính

Phương trình Linear Regression
- Với một feature (Simple Linear Regression): 
$$\hat{y} = wx + b$$
 Trong đó:
 - x: input/feature
 - $\hat{y}$: prediction
 - w: weight/coefficent
 - b: bias/intercept

- Với nhiều feature (Multiple Linear Regression):
$$\hat{y} = \sum_{j=1}^{n} w_j x_j + b$$
**Cách tìm `w` và `b`**: Loss Function (Chỉ ra model sai bao nhiêu so với kết quả đúng)

**Loss Function**
- Công thức phổ biến MSE = **Mean Squared Error** (Lấy sai số prediction rồi bình phương sau đó tính trung bình)
$$MSE = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
- Mục tiêu của model: cần tìm `w` và `b` sao MSE nhỏ nhất có thể --> đây là quá trình training

Bản chất quá trình training với thuật toán Linear Regression có thể tóm tắt như sau:
```
Dataset --> Model --> Prediction --> Compare with y --> Loss Function (MSE) --> Gradient Descent --> Upadte w,b --> new Prediction --> Repeat --> Loss nhỏ nhất
```

**Gradient Descent:** Một phương pháp phổ biến để tối ưu `w` và `b`. Gradient Descent liên tục điều chỉnh parameters để loss giảm. Công thức:

- **Gradient đối với $w$:**
$$\frac{\partial \text{MSE}}{\partial w} = \frac{2}{n} \sum_{i=1}^{n} x_i(\hat{y}_i - y_i)$$
- **Gradient đối với $b$:**
$$\frac{\partial \text{MSE}}{\partial b} = \frac{2}{n} \sum_{i=1}^{n} (\hat{y}_i - y_i)$$

- **Cập nhật trọng số (Weight Update):**
$$w := w - \alpha \frac{\partial \text{MSE}}{\partial w}$$
$$b := b - \alpha \frac{\partial \text{MSE}}{\partial b}$$
Trong đó:
* $\alpha$ là tốc độ học (*learning rate*).
* $n$ là tổng số mẫu dữ liệu (*batch size*).
* $\hat{y}_i$ là giá trị mô hình dự đoán.
* $y_i$ là nhãn thực tế (*ground truth*).

**Learning rate**: quyết định mỗi lần update model sẽ "đi" bao xa. Ví dụ: learning quá nhỏ --> training chậm, learning rate phù hợp --> loss giảm dẫn --> converge, learning rate quá lớn --> nhảy qua lại --> có thể không converge.

**Với Linear Regression, ta có thể giải trực tiếp bằng Normal Equation (Không bắt buộc dùng Gradient Descent).**

| #                    | Gradient Descent | Normal Equation |
| -------------------- | ---------------- | --------------- |
| Cách                 | Iterative        | Direct          |
| Learning rate        | Có               | Không           |
| Iteration            | Có               | Không           |
| Dễ scale dataset lớn | Tốt              | Kém hơn         |
| Linear Regression    | Có               | Có              |
| Deep Learning        | Rất phổ biến     | Không phù hợp   |
| Ý tưởng              | Tối ưu dần       | Giải trực tiếp  |

---
# Unsupervised Learning

## K-Means
## Hierarchical Clustering

## Dimensionality Reduction

# Reinforcement Learning (RL)

# Model Evaluation

- Accuracy
- Precision
- F1-Score
- Recall
- ROC-AUC
- Log Loss
- Confusion Matrix

# Scikit-learn



---
# MLOPS

**1. Xác định vấn đề (Problem Definition)**

- Hiểu bài toán kinh doanh/khoa học cần giải quyết
- Xác định đây là bài toán gì: classification, regression, clustering, ranking...
- Xác định metric đánh giá thành công (accuracy, F1, RMSE, business KPI...)

**2. Thu thập dữ liệu (Data Collection)**

- Lấy dữ liệu từ database, API, scraping, cảm biến, log hệ thống...
- Đánh giá xem dữ liệu có đủ số lượng và chất lượng không

**3. Khám phá & làm sạch dữ liệu (EDA + Data Cleaning)**

- Exploratory Data Analysis: xem phân phối, outlier, missing values, tương quan
- Xử lý dữ liệu thiếu, trùng lặp, nhiễu, sai lệch
- Đây thường là bước tốn nhiều thời gian nhất (nhiều khảo sát nói chiếm 60-80% công sức)

**4. Feature Engineering**

- Tạo, chọn, biến đổi đặc trưng (scaling, encoding, tạo biến mới)
- Giảm chiều dữ liệu nếu cần (PCA, feature selection)

**5. Chia dữ liệu (Train/Validation/Test Split)**

- Tách để tránh data leakage, đảm bảo đánh giá khách quan

**6. Chọn mô hình & huấn luyện (Model Selection & Training)**

- Thử nhiều thuật toán, huấn luyện trên tập train

**7. Đánh giá mô hình (Evaluation)**

- Dùng tập validation/test, so sánh với baseline
- Kiểm tra overfitting/underfitting

**8. Tinh chỉnh (Hyperparameter Tuning)**

- Grid search, random search, Bayesian optimization...

**9. Triển khai (Deployment)**

- Đưa mô hình vào production: API, batch job, embed vào app

**10. Giám sát & duy trì (Monitoring & Maintenance)**

- Theo dõi model drift, hiệu suất giảm theo thời gian, retrain định kỳ

### Khi nào nên dùng cách truyền thống (không cần đầy đủ MLOps)

**1. Dự án nghiên cứu/thử nghiệm (exploratory, POC)**

- Mục tiêu là trả lời câu hỏi “ý tưởng này có khả thi không”, chưa chắc sẽ đưa vào production
- Dùng notebook, chạy tay, đánh giá nhanh — đầu tư pipeline tự động lúc này là quá sớm, lãng phí thời gian

**2. Model chạy một lần, không lặp lại (one-off analysis)**

- Ví dụ: phân tích dữ liệu lịch sử để ra báo cáo cho ban giám đốc, dùng xong rồi không cần train lại
- Không có lý do để xây CI/CD hay model registry cho một model chỉ chạy đúng một lần

**3. Quy mô quá nhỏ để hoàn vốn đầu tư**

- Startup nhỏ, 1-2 người làm AI, 1 model duy nhất, traffic thấp
- Chi phí xây dựng và duy trì hạ tầng MLOps (Kubernetes, pipeline, monitoring dashboard...) có thể lớn hơn giá trị mà model mang lại
- Một script Python chạy cron job định kỳ, có log cơ bản, là đủ

**4. Dữ liệu và bài toán ổn định, ít biến động**

- Nếu phân phối dữ liệu đầu vào hầu như không đổi theo thời gian (ví dụ: một bài toán vật lý/toán học có công thức cố định, không phải hành vi người dùng), thì nguy cơ model/data drift rất thấp
- Đầu tư vào monitoring drift liên tục là dư thừa

**5. Bài toán không cần độ chính xác cao hoặc rủi ro thấp**

- Ví dụ: một gợi ý nhỏ, không ảnh hưởng nghiêm trọng nếu sai (như “có thể bạn thích sản phẩm này”)
- So với bài toán rủi ro cao (chẩn đoán y tế, quyết định tín dụng, hệ thống an toàn xe tự lái) — nơi MLOps gần như là bắt buộc vì hậu quả sai sót rất nghiêm trọng

**6. Nhóm/tổ chức chưa đủ năng lực vận hành**

- MLOps cần có DevOps/ML Engineer chuyên trách để duy trì. Nếu tổ chức không có nguồn lực này, xây hệ thống MLOps phức tạp rồi không ai bảo trì còn tệ hơn không có gì

### Nguyên tắc chọn lựa hợp lý

Câu hỏi nên đặt ra không phải “có MLOps hay không” mà là **“mức độ MLOps nào phù hợp với bài toán này”** — vì MLOps không phải nhị phân (có/không), mà là một **dải mức độ trưởng thành** (maturity level):

| Mức độ                                               | Khi nào phù hợp                                                        |
| ---------------------------------------------------- | ---------------------------------------------------------------------- |
| Không MLOps, chạy tay                                | POC, nghiên cứu, one-off                                               |
| MLOps tối thiểu (version hoá code/data, log cơ bản)  | Dự án nhỏ, ít người, ít thay đổi                                       |
| MLOps đầy đủ (pipeline tự động, CI/CD, monitoring)   | Model production, traffic cao, dữ liệu biến động, nhiều người maintain |
| MLOps nâng cao (multi-model, governance, compliance) | Doanh nghiệp lớn, nhiều model, yêu cầu pháp lý/rủi ro cao              |