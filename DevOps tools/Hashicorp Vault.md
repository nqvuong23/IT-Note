
**Storage backend**: lưu dữ liệu được mã hoá bằng barrier key

**Operator**: người vận hành Vault, ví dụ: initialize vault, giữ và quản lý unseal key shared (nếu dùng shamir seal), unseal hoặc seal vault, cấu hình storage backend, quản lý backup, recovery và key rotation.

---
Cơ chế Seal, Unseal và Auto Unseal

**Seal**:
- **Seal** là trạng thái Vault bị khóa. Khi Vault ở trạng thái Sealed, nó không thể giải mã dữ liệu nội bộ để phục vụ các hoạt động thông thường.
- Khi Vault bị **Seal**: Vault process vẫn running, vẫn kết nối được storage backend, dữ liệu đã mã hoá vẫn tồn tại trong storage backend. Nhưng Vault không thể sử dụng Barrier Key (do chưa được root key giải mã) để giải mã dữ liệu và các API đọc/ghi secret không thể sử dụng được.

**Unseal**: 
- **Unseal** là quá trình mở khóa Encryption Barrier, giúp Vault khôi phục khả năng sử dụng encryption key nội bộ.
- Khi Unseal thành công: Vault khôi phục được Root Key nhờ Unseal key --> có Root key thì giải mã được Barrier Key --> các API đọc/ghi secret hoạt động trở lại
- Khi nào cần unseal: khi khởi tạo lần đầu (initialization), mỗi khi vault server/process restart. Nếu dùng cơ chế shamir thì khá là bất tiện vì phải tự nhập unseal key shared bởi các operator, vì vậy best practice nên dùng auto unseal.

**Auto Unseal:** 
- Auto Unseal là cơ chế cho phép Vault tự động khôi phục Root Key thông qua một hệ thống quản lý khóa bên ngoài như: AWS KMS, Azure Key Vault, Google Cloud KMS, HSM
- Thay vì yêu cầu operator nhập nhiều Unseal Key shares sau mỗi lần restart, Vault sử dụng quyền truy cập KMS/HSM để tự động giải mã Root Key đã được bảo vệ trước đó.

---

**So sánh Shamir Seal và Auto Unseal**

| Tiêu chí            | Shamir Seal                               | Auto Unseal                         |
| ------------------- | ----------------------------------------- | ----------------------------------- |
| Cơ chế              | Các operator nhập các key shares thủ công | KMS/HSM tự giải mã Root Key         |
| Ai thực hiện?       | Vault operators                           | Vault + KMS/HSM                     |
| Sau khi restart     | Phải Unseal thủ công                      | Tự động Unseal                      |
| Phụ thuộc bên ngoài | Không bắt buộc                            | Có, phụ thuộc KMS/HSM               |
| Quản lý khóa        | Operator giữ Unseal shares                | KMS/HSM quản lý seal key            |
| Recovery Keys       | Không sử dụng theo mô hình này            | Có                                  |
| Tự động hóa         | Khó hơn                                   | Dễ hơn                              |
| Rủi ro chính        | Mất đủ số shares                          | Mất quyền truy cập hoặc mất KMS key |

---

**Master Key** (hoặc Root key):
- Đây là khoá cao nhất, dùng để mã hoá Barrier Key
- Root Key được Vault tạo ra khi khởi tạo (initialization). Đối với cơ chế Shamir, root key được chia nhỏ thành nhiều phần bởi thuật toán Shamir's Secret Sharing, cần đủ threshold (ví dụ 3/5) để ghép và khôi phục lại, root key gốc bị xoá khỏi bộ nhớ.
- Khi dùng Auto unseal, root key không bị chia thành nhiều phần mã sẽ được mã hoá bởi external key (ví dụ: AWS KMS) và được lưu vào storage backend.

**Unseal Key Shares:**
- Chính là các share bị chia ra bởi thuật toán Shamir's secret sharing từ root key.
- Giúp khôi phục Root key trong cơ chế Shamir Seal.
- Được các operator giữ. Được lưu trữ bên ngoài Vault
- Với cấu hình Shamir mặc định: vault chia root key thành nhiều phần (gọi là shares):
```
                 Root Key
                     |
                     v
          Shamir's Secret Sharing
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Share 1    Share 2    Share 3
          |          |          |
       Operator A Operator B Operator C
```
- Ví dụ: 
```
Total Shares = 5
Threshold    = 3
```

Giải thích:
- Có tổng cộng 5 Unseal Key shares, mỗi operator giữ 1 share
- Chỉ cần 3 Unseal Key shares bất kỳ để thực hiện quá trình Unseal cho Vault

**Barrier Key**:
- Mã hoá secret trước khi lưu vào storage backend
- Được lưu trữ trong Keyring của Storage, ở dạng được mã hoá (bởi root key)
- Vault tự động sinh ra và quản lý khoá này.
- Khi rotation, Vault có thể tạo khóa barrier mới mà không cần mã hóa lại toàn bộ dữ liệu cũ được mã hoá bới barrier key cũ.