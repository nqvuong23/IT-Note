# Tổng quan

## Git là gì? So sánh dùng và không dùng

✅ Git giúp bạn:

| ✅ Tính năng                                | 🌟 Lợi ích                                                                                                     |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **Theo dõi lịch sử thay đổi**              | Biết được ai sửa gì, lúc nào, sửa gì                                                                           |
| **Quay lại phiên bản trước**               | Không sợ "lỡ tay xóa code" vì có thể quay lại                                                                  |
| **Tạo nhánh (branch) riêng**               | Dễ dàng phát triển tính năng mà không ảnh hưởng code chính                                                     |
| **Làm việc nhóm hiệu quả**                 | Nhiều người cùng sửa một dự án mà vẫn kiểm soát được                                                           |
| **Phân tán (distributed)**                 | Không cần internet vẫn có toàn bộ repo trong local để làm việc (chỉ cần internet nếu làm việc với remote repo) |
| **Tích hợp CI/CD và các công cụ hiện đại** | Dễ dàng triển khai tự động, kiểm thử, review code                                                              |

So sánh: **Có dùng Git** vs **Không dùng Git**

| Tiêu chí                  | **Không dùng Git**                                                               | **Dùng Git**                                                    |
| ------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Lưu phiên bản code**    | Thường dùng copy thủ công (`project-v1`, `project-final`, `project-final-final`) | Tự động lưu bằng commit rõ ràng, có thể quay lại bất kỳ lúc nào |
| **Làm việc nhóm**         | Dễ ghi đè code của nhau, khó phân chia việc                                      | Mỗi người làm trên nhánh riêng, merge hợp lý                    |
| **Theo dõi thay đổi**     | Không biết ai sửa gì, khi nào                                                    | Có log rõ ràng: `git log`, blame từng dòng                      |
| **Phục hồi file lỗi**     | Mất thời gian hoặc không thể                                                     | Dễ dàng: `git checkout`, `git revert`, `git reset`              |
| **Quản lý phiên bản**     | Dễ rối, nhiều folder trùng nhau                                                  | Gọn gàng, có thể tag phiên bản rõ ràng                          |
| **Tự động hóa quy trình** | Khó tích hợp kiểm thử, triển khai                                                | Dễ dùng với CI/CD, GitHub Actions, Docker,...                   |

Không dùng Git:

- Bạn làm xong một file HTML, hôm sau bạn sửa lại, rồi copy ra thành `index_v2.html`, `index_backup.html`, v.v.
    
- Bạn gửi file qua Zalo cho nhóm, ai đó sửa và gửi lại `index_v3_anhA.html`... 👉 Dự án **loạn phiên bản**, **dễ mất file**, **code ghi đè lên nhau**.

Dùng Git:

- Bạn commit các thay đổi, viết mô tả rõ ràng.
    
- Mỗi người làm nhánh riêng (`feature/login`, `fix/header`), khi xong thì merge.
    
- Nếu code lỗi, chỉ cần `git revert` hoặc `git checkout` là quay lại.

👉 **An toàn, kiểm soát tốt, teamwork hiệu quả**.

---
## Các thuật ngữ Git thường dùng

| Thuật ngữ                | Giải thích                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| **Repository (repo)**    | Kho chứa mã nguồn (dự án)                                                                        |
| **Working directory**    | Thư mục làm việc hiện tại trên máy                                                               |
| **Staging area (index)** | Khu vực tạm lưu trước khi commit                                                                 |
| **Commit**               | Lưu trạng thái code vào repo (có mô tả)                                                          |
| **Branch**               | Nhánh (song song với nhánh chính, thường là `main` hoặc `master`)                                |
| **Merge**                | Hợp nhất code từ nhánh này sang nhánh khác                                                       |
| **Clone**                | Sao chép một repo từ GitHub về máy                                                               |
| **Pull**                 | Lấy và cập nhật code từ GitHub về máy                                                            |
| **Push**                 | Đẩy code từ máy lên GitHub                                                                       |
| **Fork**                 | Tạo bản sao của repo người khác về tài khoản mình                                                |
| **Pull Request**         | Yêu cầu hợp nhất code giữa các nhánh (thường dùng khi làm nhóm)                                  |
| **Origin**               | **Tên mặc định** mà Git đặt cho **remote repository** (kho từ xa) khi bạn **clone** một dự án.   |
| **Upstream**             | dùng để chỉ **nhánh từ xa (remote branch)** mà nhánh local đang **tracking**.                    |
| **HEAD**                 | là một **con trỏ đặc biệt** trỏ đến **commit hiện tại** (hoặc nhánh hiện tại bạn đang làm việc). |

---
### Repository

| Thuộc tính           | **Local Repository**                               | **Remote Repository**                                |
| -------------------- | -------------------------------------------------- | ---------------------------------------------------- |
| **Lưu ở đâu?**       | Trên máy tính cá nhân của bạn (trong thư mục .git) | Trên máy chủ từ xa (ví dụ GitHub, GitLab, Bitbucket) |
| **Chứa gì?**         | Mã nguồn + lịch sử commit + các nhánh              | Bản sao của repo chứa mã nguồn + commit + nhánh      |
| **Truy cập ra sao?** | Truy cập trực tiếp qua Terminal, VSCode,...        | Truy cập qua Internet (HTTP/SSH)                     |
| **Ai có quyền?**     | Bạn toàn quyền kiểm soát                           | Có thể là riêng tư hoặc chia sẻ với nhóm             |

Khi bạn **kết nối Git trên máy với GitHub**, bạn đang kết nối **Local repo → Remote repo** thông qua lệnh:

```bash
git remote add origin <URL của repo trên GitHub>
```

---
### VCS

**VCS (Version Control System)** hay **Hệ thống quản lý phiên bản** là công cụ giúp bạn:

- Theo dõi thay đổi mã nguồn qua thời gian
    
- Quản lý lịch sử, phiên bản của từng file
    
- Phục hồi lại phiên bản cũ
    
- Làm việc nhóm mà không lo chồng chéo code

| Loại                | Tên gọi                          | Mô tả                                                                          |
| ------------------- | -------------------------------- | ------------------------------------------------------------------------------ |
| **Local VCS**       | Hệ thống phiên bản cục bộ        | Lưu thay đổi trên **máy tính đơn lẻ** (VD: backup bằng cách copy thư mục)      |
| **Centralized VCS** | Hệ thống phiên bản **tập trung** | Có **máy chủ trung tâm**, ai muốn làm việc phải kết nối đến đó (VD: SVN, CVS)  |
| **Distributed VCS** | Hệ thống phiên bản **phân tán**  | Mỗi người có **bản sao đầy đủ** của toàn bộ dự án trên máy cá nhân (VD: Git) ✅ |

**VCS phân tán (Distributed VCS):**

Là hệ thống mà **mọi lập trình viên đều có bản sao đầy đủ của toàn bộ mã nguồn, lịch sử, commit** — **ngay trên máy của mình**, không phụ thuộc hoàn toàn vào máy chủ.

**Git** là một ví dụ nổi bật nhất!

| Tiêu chí                          | Centralized VCS           | Distributed VCS (Git)                          |
| --------------------------------- | ------------------------- | ---------------------------------------------- |
| Cần internet để làm việc          | ✅ Có                      | ❌ Không cần (trừ khi làm việc với remote repo) |
| Lịch sử commit có trên máy?       | ❌ Không                   | ✅ Có đầy đủ                                    |
| Khả năng phục hồi khi server chết | ❌ Dễ mất dữ liệu          | ✅ An toàn vì mỗi máy là 1 bản sao              |
| Tốc độ commit, diff, log          | Chậm vì phải gọi server   | Nhanh vì chạy local                            |
| Hợp tác làm việc nhóm             | Có thể, nhưng dễ xung đột | Dễ quản lý nhánh và merge                      |

---
### Branch (nhánh) trong Git

**Branch** là một nhánh riêng biệt của dự án – nơi bạn có thể thực hiện các thay đổi mà **không ảnh hưởng đến nhánh chính** (thường là `main` hoặc `master`).

> 🎯 Tưởng tượng: như bạn nhân bản dự án ra để thử nghiệm/viết tính năng mới mà không phá hỏng bản gốc.

| Tình huống                | Nếu không có branch       | Nếu có branch                             |
| ------------------------- | ------------------------- | ----------------------------------------- |
| Làm 2 tính năng song song | Code dễ bị đè lên nhau    | Mỗi tính năng ở một branch riêng          |
| Muốn test code mới        | Dễ làm hỏng project chính | Branch là nơi test an toàn                |
| Làm việc nhóm             | Rối, khó chia việc        | Mỗi người 1 branch, khi xong thì merge    |
| Sửa bug khẩn cấp          | Phải sửa ngay trong main  | Tạo nhánh hotfix riêng sửa, rồi merge lại |
Có hai loại branch là `local branch` - là branch nằm trên máy tính của chúng ta và `remote branch` - là branch nằm trên máy chủ từ xa

---
### Merge 

`git merge` là thao tác dùng để **kết hợp nội dung của một nhánh vào một nhánh khác** --> tạo ra 1 "merge commit" mới tại nhánh được merge.

> 🎯 Mục tiêu: Hợp nhất thay đổi của một nhánh (như `feature/login`) vào nhánh chính hơn (như `dev` hoặc `main`).


❓ **Merge có tạo ra nhánh mới không?**

🟥 **KHÔNG** — Việc `merge` **không tạo ra nhánh mới**, mà chỉ:
✅ **Kết hợp (hợp nhất)** nội dung của một nhánh nguồn vào nhánh đích.


❓ **Merge xong có bị mất nhánh cũ không?**

🟥 **CŨNG KHÔNG** — Khi bạn merge xong:

- **2 nhánh vẫn tồn tại** (trừ khi bạn tự xóa thủ công).
    
- Nhánh được merge vào (thường là `main` hoặc `dev`) sẽ có **lịch sử mới** (merge commit), bao gồm cả thay đổi từ nhánh kia.
	
- Còn nhánh merge vào nhánh được merge thì nội dung không thay đổi.

**Ví dụ:** ta có nhánh main và nhánh backend được tạo từ nhánh main với lịch sử commit như sau:

```
a --- b --- c --- d    (main)
       \
        e --- f        (backend)
``` 

Có 2 trường hợp khi merge nhánh:
- **Fast-forward**: xảy ra khi `main` không có commit mới kể từ lúc bạn tách (tức là `main` vẫn ở commit `b`). Trong trường hợp đó `git` chỉ "đẩy" pointer `main` tới commit `f` (không tạo merge commit), lịch sử commit sẽ thành:

```
a --- b --- e --- f   (main after fast-forward)
```

- **Merge commit:** Git sẽ làm **three-way merge** và tạo **một merge commit mới**, gọi nó là `m`. `m` có hai parent: `d` (main trước merge) và `f` (đỉnh của backend). Nội dung của `m` là kết quả hợp nhất (merge) của thay đổi từ `b->d` và `b->f`:

```
a --- b --- c --- d --- m   (main)
       \             /
        e --- f ----/       (backend)
```

**Cơ chế kỹ thuật: three-way merge (ba chiều)**

Git lấy:

- **Base** = nội dung tại common ancestor `b`.
    
- **Changes A** = diff từ `b` → `d` (những gì `main` đã thay đổi).
    
- **Changes B** = diff từ `b` → `f` (những gì `backend` đã thay đổi).

Git cố gắng **tự động hợp nhất** `Changes A` và `Changes B`:

- Nếu thay đổi ở các phần khác nhau của file (không overlap), git tự hợp nhất thành công.
    
- Nếu cả hai thay đổi cùng đoạn (conflicting edits), git sẽ **báo conflict** — bạn phải sửa thủ công.

---
### Rebase

`rebase` (có nghĩa là "thiết lập lại base - gốc") sẽ lấy toàn bộ các commit mới ở nhánh feature, sau đó "nhấc" chúng lên và đặt nối tiếp vào điểm cuối cùng của nhánh main.

**Ưu điểm:** Tạo ra một lịch sử **đường thẳng (linear history)** cực kỳ sạch sẽ. Không có những commit thừa kiểu _"Merge branch 'main' into feature"_.

Giả sử bạn có:

```shell
A---B---C   (main)
     \
      D---E   (feature)
```

Bạn chạy:

```shell
git checkout feature
git rebase main
```

👉 Kết quả:

```shell
A---B---C---D'---E' (feature)
```

Nhánh `main` KHÔNG thay đổi gì, chỉ có nhánh `feature` bị “viết lại lịch sử”

```shell
A---B---C   (main)
             \
              D'---E'   (feature)
```

📌 Ý nghĩa:
- Git **copy lại commit D, E**
- Gắn lại lên trên commit C
- Tạo commit mới: D', E' (không phải D, E cũ)

**Nhược điểm:** Nó **thay đổi lịch sử** (vì các commit cũ bị xóa đi và thay bằng các commit mới có mã hash khác). Điều này cực kỳ nguy hiểm nếu bạn rebase trên những nhánh đã đẩy (push) lên remote repo chung.

**💥 Vấn đề khi làm team**
Giả sử:
- Bạn đã push `D, E` lên remote
- Người khác đã pull về

👉 Bạn rebase → thành `D', E'` rồi push

➡️ Lúc này:

- Người khác vẫn có `D, E`
- Repo bị **lệch lịch sử**
- Dễ dẫn tới:
    - conflict loạn
    - duplicate commit
    - phải force push

💣 Rủi ro
- Có thể **ghi đè commit của người khác**
- Làm mất code nếu không để ý

👉 Đây là lý do:

> 🔥 Nhiều team **cấm dùng rebase trên branch shared**


Conflict xảy ra nhiều lần:
- Với merge: 👉 Conflict xảy ra **1 lần**
- Với rebase: 👉 Conflict xảy ra **mỗi commit**

---
### Pull Request (PR) 

Lời “đề nghị” người khác duyệt code của mình và merge vào nhánh chính.

✨ Vai trò của PR:

- Hợp tác làm việc: Có thể **review code**, bình luận, test CI/CD...
    
- Đảm bảo **code sạch, không xung đột**
    
- Chỉ merge khi có sự đồng ý hoặc kiểm tra tự động

💡 PR = merge có kiểm soát + lịch sử rõ ràng

---
### Merge conflict

Nếu `dev` đã thay đổi và khác với `feature/auth`, Git không tự merge được → **merge conflict xảy ra (cùng file, cùng dòng)**.

> 🔧 Lúc này, bạn phải chỉnh file xung đột thủ công, rồi commit lại để hoàn tất merge.

---
### Commit

Nó là nền tảng giúp bạn **ghi lại lịch sử thay đổi của dự án**.

Hãy tưởng tượng commit như **một lần chụp ảnh snapshot của code hiện tại**, để sau này bạn có thể:

- Quay lại các phiên bản trước.
    
- Làm việc theo nhánh mà không phá code chính.
    
- Biết ai sửa gì và khi nào (trong team).

**Quy trình**

**Bước 1:** Bạn sửa, thêm, xóa file… trong project. Git theo dõi sự thay đổi này trong thư mục `.git` (local repository).

**Bước 2:** dùng lệnh `git add` --> Lệnh này sẽ thêm file (hoặc nội dung sửa đổi) vào **staging area** – nơi Git "xếp hàng" các thay đổi để chuẩn bị commit --> thêm các file đã thay đổi cần commit.

**Bước 3:** dùng lệnh `git commit -m ""` --> Git sẽ 

- **Đóng băng snapshot** của file trong `staging area` 
	
- Ghi kèm: thông tin người commit, ngày giờ, message, và link đến commit trước đó.
	
- Các commit sẽ tạo thành 1 chuỗi lịch sử dự án - Mỗi commit liên kết đến commit cha trước đó. Ví dụ: `A -- B -- C -- D`

🔗 **Tạo một phiên bản (commit) mới** — là **một snapshot (ảnh chụp)** của toàn bộ dự án tại thời điểm đó, và **nối tiếp commit trước trong cùng một nhánh** của **local repo**.

---
### Tracking & Staging Area

🔥 1. Tracking file (theo dõi file)  
🔥 2. Tracking branch (theo dõi remote branch)

**Tracking branch** là một nhánh local (trong máy) được liên kết với một nhánh trên **remote repository** (ví dụ: `origin/main`). Khi bạn tạo một nhánh local từ remote, Git sẽ tự động thiết lập một **nhánh theo dõi (tracking branch)**.

![[Pasted image 20261021081237.png]]

Lệnh:

```shell
git checkout -b feature-xyz origin/feature-xyz
# Hoặc dùng --track 
git checkout --track origin/feature
# Với branch đã có sẵn, gán tracking thủ công
git branch -u origin/feature
```

Tracking branch giúp bạn:

- Dễ dàng chạy lệnh `git pull` và `git push` mà không cần chỉ rõ remote hoặc branch.
    
- So sánh sự khác biệt giữa local branch và remote branch (Branch local đang "trước" hay "sau" bao nhiêu commit so với remote).
    
- Git tự động biết bạn đang làm việc với nhánh nào trên server.

```shell
git pull      # thay vì git pull origin feature
git push      # thay vì git push origin feature
git status    # sẽ báo "ahead/behind" so với upstream
```

**Tracking file**: file mà Git đang theo dõi sự thay đổi
- Tracked file: Git đã biết file này và theo dõi mọi thay đổi
- Untracked file: File mới tạo và Git chưa quản lý file này --> dùng lệnh `git add <file>` để đưa nó thành Tracked file.

---
## Mô hình workflow

```
main                   ← Phiên bản ổn định (production)
  │
  └─── hotfix/fix-crash-login
  |
  |
  └─── develop         ← Nơi hợp nhất tất cả tính năng đang phát triển
          │
          ├─── feature/frontend-login
          ├─── feature/frontend-profile
          ├─── feature/backend-auth
          └─── feature/backend-api-medicine
          |
          └─── fix/fix-wrong-api-url
```

![[Pasted image 20260317162115.png]]

**Main (nhánh chính - production)**

1. Chức năng:
    - Chứa code ổn định đã được kiểm tra kỹ
    - Đây là phiên bản chạy chính thức trên server/production
    - Không ai được push thẳng vào main, chỉ merge từ develop
2. Khi nào cập nhật
    - Khi team đã kiểm tra và confirm code từ develop hoạt động tốt.

**develop (Nhánh phát triển chính - Development)**

1. Chức năng
    - Là nhánh chính để phát triển tính năng mới.
    - Nhận merge từ các nhánh feature/, fix/, hotfix/
    - Là nơi tập hợp tất cả code mới trước khi merge vào main
2. Quy trình làm việc
    - Mỗi dev tạo nhánh riêng tư từ develop.
    - Sau khi hoàn thành, tạo Pull Request về develop.
    - Review & test → Nếu OK thì merge vào develop.

**feature/* (Nhánh tính năng - Feature Bra**nches)

1. Chức năng
    - Dùng để phát triển **tính năng mới** (không ảnh hưởng đến main code).
    - Mỗi task hoặc tính năng nên có 1 nhánh riêng.
    - **Ví dụ:**
        - feature/login-page → Dev đang code giao diện đăng nhập.
        - feature/chat-system → Dev đang code hệ thống chat.
    - Trong quá trình làm, nếu `develop` có thay đổi -> Merge `develop` vào `feature` (Khác với merge `feature` vào `develop` phải pull request)
	    - **Lý do**: Nếu `develop` có nhiều thay đổi trong lúc bạn đang làm, bạn nên cập nhật sớm để tránh conflict sau này.

**fix/* (Nhánh sửa lỗi - Bug Fixing Branches)**

1. **Chức năng**
    - Dùng để sửa lỗi nhỏ trong dự án
    - Tạo nhánh riêng cho từng bug để dễ kiểm soát
2. **Ví dụ**
    - fix/bug-123 -> sửa lỗi bug #123
    - fix/ui-button -> sửa lỗi giao diện nút bấm
3. Quy trình
    - Tạo từ `develop` ->Fix lỗi -> Merge lại vào `develop`

**hotfix/* (Nhánh sửa lỗi khẩn cấp - Hotfix Branches)**

1. Chức năng
    - Dùng để sửa lỗi nghiêm trọng đang ảnh hưởng tới production
    - Khác với fix/*, nhánh này tạo từ main và merge thằng vào main (rồi sync lại vào develop)
2. Quy trình
    - Tạo nhánh hotfix từ `main`
    - Fix lỗi -> Commit -> Merge vào main
	- Merge ngược lại vào develop để cập nhật code
	- Ví dụ: 
	    - hotfix/security-patch -> Vá lỗi bảo mật
	    - hotfix/payment-bug -> Fix lỗi thanh toán

---
## Mapping giữa branch và môi trường deploy

![[Pasted image 20260326111844.png]]
Môi trường Dev: thường được deploy auto ngay khi có pull request được merge vào nhánh develop (CICD). 

Môi trường Test: sử dụng cho Integration Testing, thường được release theo phiên bản từ nhánh release. 

Môi trường Staging: sử dụng cho System Testing & hoạt động UAT trước khi release cho end-user. Về cơ bản mt Staging phải giống mt Production. 

Khi apply Hotfix, nên test trước với mt Staging trước khi apply merge vào main và deploy lên Production.

```ad-warning
title: Lưu ý
Các quy tắc mapping trên đây mang tính tham khảo, hoàn toàn có thể tuỳ biến tuỳ theo quy mô dự án, yêu cầu từ khách hàng. Tuy nhiên, việc phá vỡ flow deployment chuẩn, apply hot-fix quá nhiều, release không kèm testing sẽ khiến chất lượng dự án đi xuống, tốn nhiều effort để sửa chữa.

```

---
## Basic workflow

```
Working Directory → Staging Area → Local Repository → Remote Repository (GitHub)
```

- **Working Directory**: Bạn viết code, chỉnh sửa, mở VSCode, sửa file, chạy project ở đây.
    
- **Staging Area**: Dùng `git add` để đưa file muốn commit vào khu chuẩn bị.
    
- **Local Repository**: Dùng `git commit` để lưu lại trạng thái, lịch sử thay đổi,....
    
- **Remote Repository (GitHub)**: Dùng `git push` để đẩy lên server GitHub.

Git sử dụng **mô hình phân tán (distributed)**, tức là mỗi người đều có một bản sao đầy đủ của toàn bộ lịch sử mã nguồn.

Git lưu dữ liệu bằng cách **chụp nhanh (snapshot)** toàn bộ trạng thái tệp tại mỗi lần commit, thay vì ghi lại từng thay đổi theo thời gian. Nếu tệp không thay đổi so với lần commit trước, Git chỉ **liên kết đến bản cũ** thay vì tạo bản sao mới, giúp tiết kiệm không gian và tăng hiệu suất.

Một tệp trong Git có thể thuộc một trong ba trạng thái:

- **Modified**: Tệp đã bị chỉnh sửa nhưng **chưa được đưa vào staging area**.
    
- **Staged**: Các thay đổi của tệp đã được thêm vào staging area, sẵn sàng để commit.
    
- **Committed**: Tệp đã được **lưu vĩnh viễn trong repository**, trở thành một phần của lịch sử Git.

Git lưu lại **lịch sử thay đổi của dự án** thông qua các commit, mỗi commit có một **mã băm (hash) duy nhất** để định danh. Bạn có thể dùng `git log` để xem lịch sử, quay về trạng thái trước đó, hoặc **khôi phục các thay đổi sai** khi cần.

```bash
# Khởi tạo Git trong project (nếu chưa có)
git init

# Kiểm tra trạng thái file (Working Directory)
# Bạn sẽ thấy file nào mới tạo / chỉnh sửa, hiển thị màu đỏ (chưa được add).
git status

# Thêm file vào Staging Area
# Khi đó file sẽ chuyển từ đỏ → xanh lá, tức là đã staged (sẵn sàng commit).
git add filename.txt          # add 1 file
git add .                     # add tất cả thay đổi

# Commit file vào Local Repository
# Git sẽ tạo một bản snapshot (ảnh chụp trạng thái project lúc này) và lưu vào local.
git commit -m "Thêm chức năng đăng nhập"

# Kết nối tới GitHub (nếu chưa có)
git remote add origin /*đường dẫn repo trên github*/

# Nên dùng git pull trước khi push để tránh merge conflict
git pull / git pull origin <tên nhánh>

# Đẩy code lên Remote Repository (GitHub)
git push origin main         # Push branch main lên GitHub
git push -u origin main      # Nếu mới push lần đầu (và chưa set upstream)
```

**Task: Làm feature mới**

```shell
git checkout -b feature/login
# code, add more feature for app, ...
git add .
git commit -m "add login"
git push origin feature/login
```

**Task: Update code mới nhất từ remote (thông thường khi người khác xong 1 feature và được merge vào nhánh chính như dev hoặc main thì mình sẽ pull về để update code mới nhất và làm tiếp)**

```shell
git checkout main
git pull
git checkout feature/login
git merge main
```

**Task: Fix bug nhanh**

```shell
git checkout -b hotfix/bug-1
# fix
git commit -am "fix bug"
git push
```

---
## Cơ chế file `.gitignore`

- Git tự động ignore (không lưu lại trong commit, không push lên remote repo) các file/folder được khai báo trong file `.gitignore`
- Git có dùng cơ chế đệ quy --> dù chỉ khai báo tên file/folder, nhưng git sẽ tự động tìm và ignore toàn bộ file/folder đó dù nó cùng cấp hay ở trong thư mục con/cháu nào đó. Nhưng nếu ta khai báo chi tiết đường dẫn file/folder thì nó chỉ áp dụng cho file/folder đó thôi.
- **Dấu sao (`*`):** Dùng để khớp một phần tên. Ví dụ `*.log` sẽ ignore tất cả các file có đuôi `.log` ở mọi nơi.
- **Dấu sao kép (`**`):** Dùng để khớp nhiều cấp thư mục. Ví dụ `src/**/*.js` sẽ ignore tất cả file `.js` nằm sâu trong các thư mục con của `src`.
- **Lưu ý:** `.gitignore` chỉ có tác dụng với những file **chưa từng được Git theo dõi (untracked)** --> Nếu trước đó ta đã lỡ `git add` và `git commit` file đó lên server, thì việc thêm tên nó vào `.gitignore` sau này sẽ **không có tác dụng**. Cách xử lý:

```shell
git rm --cached <tên_file>
# Sau đó commit thay đổi này. Từ lúc đó, file `.gitignore` mới bắt đầu có hiệu lực với file đó.
```

---
# Các file cấu hình của Git

| File / thư mục      | Vị trí          | Mục đích                                                     |
| ------------------- | --------------- | ------------------------------------------------------------ |
| `.git/`             | Root repository | **Database nội bộ của Git**, chứa history, branch, config... |
| `.gitignore`        | Repository      | Quy định file/thư mục **không track**                        |
| `.gitattributes`    | Repository      | Quy định **Git xử lý file** như thế nào                      |
| `.gitmodules`       | Repository      | Khai báo **Git submodule**                                   |
| `.gitconfig`        | User/system     | Cấu hình Git toàn cục                                        |
| `.git/info/exclude` | Trong `.git/`   | Ignore file **chỉ áp dụng local**, không commit              |
| `.git/hooks/`       | Trong `.git/`   | Các **hook script** chạy trước/sau một số thao tác Git       |
| `.git/HEAD`         | Trong `.git/`   | Xác định branch/commit hiện tại                              |
| `.git/config`       | Trong `.git/`   | Cấu hình **riêng repository**                                |

---
# Khởi tạo & cấu hình Git

**Setup Git lần đầu**: Cấu hình thông tin người dùng (thông tin người commit code, không liên quan đến quyền truy cập), định dạng hiển thị, alias,...

```shell
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

git config --local user.name "Work Identity" 
git config --local user.email "work@company.com"

git config --list 
```

**Khởi tạo local repo** --> xuất hiện thư mục `.git`

```shell
git init
```

**Git config**

| **Cấp độ** | **Phạm vi áp dụng**                                          | **Ưu tiên**  |
| ---------- | ------------------------------------------------------------ | ------------ |
| **System** | Áp dụng cho **tất cả người dùng** trên toàn hệ thống.        | Thấp nhất    |
| **Global** | Áp dụng cho **tất cả repository** của một người dùng cụ thể. | Trung bình   |
| **Local**  | Chỉ áp dụng duy nhất cho **một repository** hiện tại.        | **Cao nhất** |

```ad-note
**Ghi chú:** Cấu hình ở cấp độ thấp hơn (ví dụ Local) sẽ ghi đè cấu hình ở cấp độ cao hơn (ví dụ Global) nếu có xung đột.

```

Trên Linux (Ubuntu, Fedora, macOS, v.v.)

- **System:** `/etc/gitconfig` (Yêu cầu quyền sudo để chỉnh sửa).
- **Global:** `~/.gitconfig` hoặc `~/.config/git/config` (Nằm trong thư mục Home của user).
- **Local:** `.git/config` (Nằm ngay bên trong thư mục dự án local repo).

Trên Windows

- **System:** `C:\Program Files\Git\etc\gitconfig`.
- **Global:** `C:\Users\<Tên_User>\.gitconfig`.
- **Local:** `<Thư_mục_dự_án>\.git\config`.


**Xem cấu hình Git**

```shell
git config --list                 # Xem toàn bộ các config
git config --list --show-origin   # Xem toàn bộ các config + config file path
git config --system --list        # xem system config
git config --global --list        # xem global config
git config --local --list         # xem local config

git config user.name              # Xem một config cụ thể
```

**Chỉnh sửa (add + delete) cấu hình Git**

```shell
# Thêm cấu hình
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"

git config --local user.name "Work Identity" 
git config --local user.email "work@company.com"

# Xóa cấu hình
git config --global --unset user.name
```

```ad-tip
title: Mẹo
Nếu làm việc cho công ty nhưng cũng có project cá nhân trên cùng một máy, hãy dùng `--global` cho email cá nhân và `--local` (chạy bên trong thư mục dự án công ty) cho email công việc. Git sẽ tự động chọn đúng "danh tính" để commit mà không bị nhầm lẫn!

```

**Kiểm tra "Tôi là ai" đối với GitHub khi login bằng SSH**

```shell
ssh -T git@github.com
```

---
# Theo dõi thay đổi (Tracking & Staging)

| Lệnh                          | Giải thích                                                                             |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| `git status`                  | Kiểm tra trạng thái file (đã sửa, đã staged chưa, v.v.)                                |
| `git add <file>`              | Đưa file vào **Staging Area** để chuẩn bị commit                                       |
| `git add .`                   | Đưa tất cả file thay đổi trong thư mục hiện tại và thư mục con của nó vào Staging Area |
| `git add -A`                  | Đưa toàn bộ thay đổi trong Git repository vào Staging Area                             |
| `git restore --staged <file>` | Bỏ file khỏi staging                                                                   |
| `git rm <file>`               | Xóa file khỏi Git và thư mục                                                           |
| `git mv <old> <new>`          | Đổi tên hoặc di chuyển file trong Git                                                  |

**So sánh thay đổi**

```shell
git diff              # chưa staged
git diff --staged     # đã staged
```

---
# Xem lịch sử & diff

**Xem log lịch sử commit**

```shell
git log
git log --oneline
git log --graph --oneline --all
```

| Lệnh                     | Giải thích                                                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `git reflog`             | Xem **lịch sử HEAD** (ngay cả các commit đã bị reset hoặc xóa) — rất hữu ích khi "cứu" commit đã lỡ tay mất                                |
| `git log --remerge-diff` | Hiển thị lại các khác biệt đã được **hợp** nhất (merged) như thể merge vừa được thực hiện, giúp xem chi tiết cách Git giải quyết xung đột. |

**Xem chi tiết commit**

```shell
git show <commit-id>
```

**So sánh sự khác nhau giữa 2 commit**

```shell
git diff  
git diff <commit1> <commit2>
```

| Lệnh                               | Giải thích                                                                                                                      |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `git range-diff <range1> <range2>` | so sánh hai chuỗi commit (hai nhánh hoặc hai dải commit), giúp thấy sự khác biệt giữa các thay đổi tương ứng trong từng commit. |

**Hiển thị ai là người đã sửa dòng nào trong file, dùng để "truy vết" lịch sử chỉnh sửa từng dòng**

```shell
git blame <file>
```

**Dùng để tìm ra commit gây lỗi bằng cách "chia đôi" phạm vi commit**

```shell
git bisect
```

| Lệnh                   | Giải thích                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------- |
| `git log`              | Hiển thị lịch sử commit (chi tiết)                                                          |
| `git log --oneline`    | Hiển thị commit ngắn gọn trên 1 dòng                                                        |
| `git show <commit-id>` | Xem chi tiết một commit cụ thể                                                              |
| `git diff`             | So sánh sự khác biệt giữa các thay đổi chưa commit                                          |
| `git diff --staged`    | So sánh những thay đổi đã được `add`                                                        |
| `git diff HEAD`        | So sánh “code hiện tại đang sửa” (add hoặc chưa add vào staging) với commit gần nhất (HEAD) |

---
# Quản lý Nhánh (Branching)

| Lệnh                                                          | Giải thích                                                                                                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `git branch`                                                  | Liệt kê tất cả các nhánh trong local repo                                                                                                   |
| `git branch <name>`                                           | Tạo một nhánh mới trong local repo                                                                                                          |
| `git branch -M <name>`                                        | Đổi tên nhánh hiện tại (thường dùng khi đổi branch mặc định từ master thành main)                                                           |
| `git checkout <branch>`                                       | Chuyển sang nhánh khác ở commit mới nhất, trước khi chuyển nhánh nên `git stash` hoặc `git commit` trước                                    |
| `git checkout -b <name>`                                      | Tạo và chuyển sang nhánh mới tại điểm commit hiện tại của nhánh đang ở --> nội dung sẽ có sẵn ở nhánh mới. Tự động tracking                 |
| `git branch -u origin/<branch>`                               | Với branch đã có sẵn, gán tracking thủ công                                                                                                 |
| `git branch -d <name>`                                        | Xóa nhánh cục bộ (sau khi merge), an toàn hơn việc dùng `git branch -D`                                                                     |
| `git branch -D <name>`                                        | Xóa nhánh **trên máy bạn (local)**, **bỏ qua kiểm tra hợp lệ** (force delete).                                                              |
| `git switch <branch>`                                         | Chuyển sang nhánh khác (lệnh mới thay thế cho `git checkout`)                                                                               |
| `git switch -c <branch>`                                      | Tạo và chuyển sang nhánh mới                                                                                                                |
| `git checkout -t origin/main`                                 | **tạo một nhánh local mới** dựa trên nhánh `main` của remote (`origin`) và **thiết lập theo dõi (tracking)** giữa nhánh local và remote đó. |
| `git checkout -b main origin/main`                            | Tạo nhánh local "main" từ remote "origin/main" (tracking)                                                                                   |
| `git branch -r`                                               | Xem tất cả cách nhánh trên remote repo                                                                                                      |
| `git branch -vv`                                              | Xem các nhánh đang tracking                                                                                                                 |
| `git checkout <commit>`                                       | Chuyển tới 1 commit nào đó trong 1 nhánh                                                                                                    |
| `git branch --set-upstream-to=origin/feature-xyz feature-xyz` | Thiết lập tracking                                                                                                                          |
| `git cherry-pick <commit-hash>`                               | Áp dụng một commit cụ thể từ nhánh khác vào nhánh hiện tại                                                                                  |

**Lưu ý:** khi muốn tạo 1 nhánh con cần lưu ý vị trí nhánh hiện tại của mình.

**Ví dụ:** khi muốn tạo nhánh `feature` từ nhánh `develop`, ta phải chuyển sang nhánh `develop` trước rồi mới tạo nhánh `feature`, lỗi thường gặp đó là ta thường quên chuyển nhánh rồi tạo nhầm nhánh `feature` từ nhánh `main`.

| Lệnh            | Giải thích                              |
| --------------- | --------------------------------------- |
| `git stash`     | Lưu tạm thay đổi để chuyển nhánh        |
| `git stash pop` | Áp dụng lại thay đổi đã lưu khi quay về |

Giả sử bạn đang làm việc trên nhánh `feature/login` và bạn sửa 3 file:

- `login.js`
    
- `style.css`
    
- `api.js`

Bạn **chưa `git add` hay `commit` gì cả**. Giờ bạn muốn chuyển sang nhánh `hotfix/urgent-bug`.


🚫 **Trường hợp 1:** Chưa commit → Git không cho chuyển nhánh

Nếu bạn có **file bị thay đổi nhưng chưa commit**, Git sẽ **không cho phép chuyển nhánh nếu có xung đột tiềm ẩn**:

```bash
error: Your local changes to the following files would be overwritten by checkout:
    login.js
Please commit your changes or stash them before you switch branches.
```

📌 **Giải pháp duy nhất lúc này:**  

- Dùng `git stash` để cất tạm các thay đổi.
- Sau khi lưu tạm thì chuyển qua nhánh khác làm việc.
- Sau khi xong việc và quay lại nhánh đang làm dở, dùng lệnh `git stash pop` để khôi phục các thay đổi như chưa từng rời đi.


✅ **Trường hợp 2:** Bạn đã commit rồi

Nếu bạn **đã commit xong**, thì đúng là **có thể chuyển nhánh thoải mái** mà **không cần dùng `git stash`**.

Nhưng thông thường, khi “làm dở”, nhiều bạn **chưa commit** ngay vì:

- Muốn test kỹ đã.
    
- Chưa đủ để commit (logic chưa hoàn chỉnh).
    
- Không muốn lưu vào lịch sử một commit "chưa hoàn thiện".

=> Đó là lúc `git stash` là lựa chọn **vừa tiện vừa sạch lịch sử**.

---
# Commit

- Lưu snapshot, version hiện tại của source code

```shell
git commit -m "message"     # Tạo commit, lưu thay đổi
git commit -am "message"    # Commit nhanh (skip staging)
git commit --amend          # Sửa commit gần nhất
```

---
# Merge & Rebase

| Lệnh                                  | Giải thích                                                                                                                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `git merge <branch>`                  | Hợp nhất nhánh `<branch>` vào nhánh hiện tại và tạo 1 commit merge mới của nhánh hiện tại                                                                                                        |
| `git merge --no-commit <branch-name>` | Sẽ hợp nhất các thay đổi nhưng **không tạo commit**, cho phép bạn kiểm tra/điều chỉnh trước.                                                                                                     |
| `git rebase <branch>`                 | Một cách để **di chuyển toàn bộ một nhánh** đến điểm mới của nhánh hiện tại  (không tạo commit merge) -> thu gọn lịch sử commit                                                                  |
| `git rebase --update-refs`            | tự động cập nhật các nhánh theo dõi (like `feature`, `topic`, v.v.) nếu chúng cũng được rebase trong quá trình rebase chính, giúp giữ lịch sử nhất quán mà không cần rebase từng nhánh thủ công. |

---
# Làm việc với Remote Repository (GitHub/GitLab)

Các cách kết nối remote server (github/gitlab) từ máy tính cá nhân

1. SSH key:
- **Cơ chế:** Sử dụng cặp khóa mã hóa: **Public Key** (đưa lên GitHub) và **Private Key** (giữ bí mật ở máy cá nhân).
- **Xác thực:** Hai bên "bắt tay" bằng chìa khóa số. Nếu chìa khóa khớp, bạn sẽ được truy cập mà không cần nhập username hay mật khẩu mỗi lần thao tác.

2. HTTPS 

- Personal Access Token (PAT):
	- **Cơ chế:** Sử dụng giao thức web tiêu chuẩn. Khi thực hiện các thao tác push code, Git sẽ yêu cầu xác thực.
	- **Xác thực:** Trước đây dùng mật khẩu tài khoản, nhưng hiện nay các nền tảng như GitHub yêu cầu sử dụng **Personal Access Token (PAT)** để thay thế mật khẩu vì lý do bảo mật.
- CHỈ CLONE PUBLIC – KHÔNG PUSH: Chỉ dùng được khi:
	- Repo public
	- Không push (read-only)

3. GitHub Desktop / IDE login:
- **Cơ chế:** Bạn cài đặt một phần mềm nhỏ gọi là GitHub CLI. Sau đó, bạn đăng nhập trực tiếp trên Terminal thông qua trình duyệt.
- **Xác thực:** `gh auth login`. Nó sẽ tự động lo liệu việc tạo token hoặc quản lý SSH cho bạn "dưới nắp ca-pô".
- Login GitHub trong:
    - GitHub Desktop
    - VS Code
    - IntelliJ
- Tool sẽ quản lý credential cho Git

👉 Thực chất vẫn là HTTPS / SSH phía dưới

| Lệnh                              | Giải thích                                                      |
| --------------------------------- | --------------------------------------------------------------- |
| `git init`                        | Khởi tạo Git repository (local repo) mới trong thư mục hiện tại |
| `git clone <url> <folder-name>`   | Tải toàn bộ project từ GitHub về máy (bao gồm lịch sử commit)   |
| `git remote add origin <url>`     | Thêm remote repository mới (thường là GitHub)                   |
| `git remote -v`                   | Xem danh sách và URL của các remote hiện có                     |
| `git remote remove <name>`        | Xóa remote khỏi cấu hình hiện tại                               |
| `git remote rename <old> <new>`   | Đổi tên một remote (ví dụ: từ `origin` → `upstream`)            |
| `git remote remove origin`        | xóa remote origin                                               |
| `git remote set-url origin <url>` | Đổi remote repository mới                                       |
| `git ls-remote --heads origin`    | kiểm tra remote có những nhánh gì                               |

| Lệnh                                             | Giải thích                                                                    |
| ------------------------------------------------ | ----------------------------------------------------------------------------- |
| `git push`                                       | Đẩy thay đổi lên GitHub với nhánh đang theo dõi                               |
| `git push origin <branch>`                       | Đẩy nhánh hiện tại lên GitHub                                                 |
| `git push -u origin <branch>`                    | Đẩy nhánh lên GitHub **và thiết lập theo dõi (upstream)** (push lần đầu tiên) |
| `git push origin --delete <branch>`              | Xóa nhánh khỏi GitHub (remote repository)                                     |
| `git push origin <local-branch>:<remote-branch>` | push từ nhánh ở local repo lên nhánh của remote                               |
| `git push --force` (`git push -f`)               | Cưỡng ép đẩy thay đổi (cẩn thận, có thể ghi đè lịch sử trên GitHub)           |

| Lệnh                                      | Giải thích                                                                             |
| ----------------------------------------- | -------------------------------------------------------------------------------------- |
| `git pull`                                | Lấy và hợp nhất code từ remote theo nhánh đang theo dõi (pull = fetch + merge)         |
| `git pull origin <branch>`                | Lấy và hợp nhất code từ GitHub cho nhánh hiện tại                                      |
| `git fetch`                               | Lấy code mới từ GitHub **nhưng không tự động merge**                                   |
| `git fetch origin`                        | Lấy tất cả thông tin của remote `origin`                                               |
| `git fetch --all`                         | Lấy thay đổi từ **tất cả các remote** (nếu repo có nhiều remote như origin, upstream). |

| Lệnh                                      | Giải thích                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------- |
| `git merge origin/<branch>`               | Hợp nhất thay đổi từ nhánh trên remote vào nhánh local                                |
| `git maintenance`                         | Kích hoạt bảo trì tự động khi thao tác Git trở nên chậm do repo lớn dần               |
| `git maintenance run`                     | Chạy các tác vụ dọn dẹp ngay lập tức                                                  |
| `git sparse-checkout init`                | Kích hoạt chế độ sparse-checkout: chỉ clone các thư mục cụ thể, ko clone toàn bộ repo |
| `git sparse-checkout set services/ docs/` | chỉ định clone nhiều thư mục cách nhau bằng dấu cách                                  |

---
# Undo / Rollback

**Undo/Huỷ thay đổi file chưa commit và chưa staged**

```shell
git restore <file>
```

- Là lệnh mới để tách bớt chức năng từ `git checkout`, dùng khi cần huỷ thay đổi file hoặc bỏ file khỏi staged

**Unstage file đã thêm vào Staging Area**

```shell
git restore --staged <file>
```

**Quay về commit cũ** --> di chuyển con trỏ branch (HEAD) về commit cũ

```shell
# HEAD --> commit cũ, vẫn giữ code trong staging và working directory
git reset --soft <commit>   
# HEAD --> commit cũ, xóa staging, nhưng code vẫn còn trong thư mục
git reset --mixed <commit> # = git reset <commit>
# HEAD --> commit cũ, xóa staging và code trong working directory
git reset --hard <commit>
```

**Tạo một commit mới chứa “undo” của toàn bộ thay đổi của commit cũ nhưng vẫn giữ lịch sử commit và nội dung code của commit cũ**

```shell
git revert <commit>
```

📌 Nhớ:
- `reset` = rewrite history (nguy hiểm)
- `revert` = an toàn (tạo commit mới)

| Lệnh                      | Giải thích                                                                               |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| `git checkout -- <file>`  | Hủy bỏ các thay đổi của một file về trạng thái của commit gần nhất.                      |
| `git reset --soft HEAD~1` | Bỏ commit gần nhất, giữ lại thay đổi ở Staging Area và code trong working directory      |
| `git reset <file>`        | Bỏ file khỏi staging area nhưng **không mất nội dung đã sửa**                            |
| `git reset --hard HEAD~1` | Hủy bỏ hoàn toàn commit gần nhất và **xóa sạch** code trong staging và working directory |
| `git revert <hash>`       | Tạo một commit mới để **undo** một commit cũ                                             |

---
# Stash (Lưu trữ tạm thời)

```shell
# Lưu tạm (stash) trước khi checkout sang commit khác
git stash                     # chỉ bảo gồm các tracked file
git stash --include-untracked # bao gồm tracked và untracked file 
git stash save "message"

# Xem các stash
git stash list

# Lấy lại stash
git stash pop
git stash apply

# Xóa stash
git stash drop
```

---
# Tag

**Tạo tag**: Đánh dấu version (dùng để release)

```shell
git tag 
git tag v1.0
git tag -a v1.0 -m "release v1.0"
```

**Push tag**

```shell
git push origin v1.0
git push origin --tags
```

---
# Clean 

**Xóa file khỏi sự quản lý của Git nhưng giữ local**

```shell
git rm --cached <file>
```

**Xóa file**

```shell
git rm <file>
```

**Xóa file untracked (file không được track)**

```shell
git clean -fd
```

---
# Các lệnh khác

| Lệnh                                                | Giải thích                                                                                                                                                                                                               |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `git archive`                                       | Tạo file .zip/.tar của một repository hoặc một nhánh cụ thể                                                                                                                                                              |
| `git submodule`                                     | Quản lý repository bên trong một repo khác (ít dùng, nhưng dùng trong dự án phức tạp)                                                                                                                                    |
| `git notes`                                         | gắn thêm ghi chú (note) vào một commit mà không thay đổi nội dung commit                                                                                                                                                 |
| `git worktree add ../feature-branch feature-branch` | cho phép bạn tạo thêm thư mục làm việc (working directory) từ cùng một repository để làm việc với nhiều nhánh cùng lúc mà không cần clone lại repo. Lệnh này dùng để tạo thư mục làm việc mới cho nhánh `feature-branch` |
| `git worktree remove ../feature-branch`             | Xóa một worktree khi bạn đã hoàn thành                                                                                                                                                                                   |

---
# Các lỗi thường gặp và cách xử lý
## Merge Conflict

**Định nghĩa**

**Merge conflict (xung đột khi gộp nhánh)** là tình huống xảy ra khi **Git không thể tự động hợp nhất nội dung** của hai nhánh vì **có sự thay đổi khác nhau trên cùng một dòng hoặc cùng một phần trong cùng một tệp**.

Merge conflict thường xảy ra trong các tình huống sau:

1. **Cùng chỉnh sửa một dòng trong cùng một file** ở hai nhánh khác nhau.
    
2. **Một bên chỉnh sửa, một bên xóa** cùng một file hoặc đoạn mã.
    
3. **File được tạo hoặc đổi tên khác nhau** ở hai nhánh.
    
4. Khi thực hiện các thao tác như:
    
    - `git merge`
        
    - `git rebase`
        
    - `git cherry-pick`

**Xử lý xung đột**

**Bước 1**: Xác định tệp bị xung đột - Tìm dòng: `both modified: filename.ext`

```bash
git status
```

**Bước 2:** Mở tệp bị xung đột bằng IDE

- Sử dụng VS Code, IntelliJ, hoặc bất cứ IDE nào hỗ trợ hiển thị xung đột dễ nhìn (có highlight).
    
- Git sẽ phân vùng bằng:

```js
<<<<<<< HEAD
... nội dung của bạn ...
=======
... nội dung bên nhánh kia ...
>>>>>>> feature/login
```

**Bước 3:** Giải quyết xung đột bằng tay

- Chọn giữ phần nào, xóa dấu phân cách `<<<<<<<`, `[=======]`, `>>>>>>>`
- Có thể:
	- Chọn bên bạn
	    
	- Chọn bên nhánh kia
	    
	- Hoặc viết lại 1 phần **kết hợp cả hai**


**Bước 4:** Đánh dấu là đã xử lý xung đột
- Lặp lại với các file khác nếu có nhiều file bị xung đột.

```bash
git add <file đã xử lý>
```

**Bước 5**: Hoàn tất quy trình merge hoặc rebase

- Nếu bạn đang `merge`, sau khi `add`, Git sẽ tự tạo commit merge:

```bash
git commit
```

- Nếu bạn đang `rebase`, tiếp tục quá trình:

```bash
git rebase --continue
```

✅ Nếu rối quá? Hủy merge:

```bash
git merge --abort   # bị merge conflict → chưa resolve, chưa commit gì cả
git reset --hard HEAD # đã resolve conflict nhưng CHƯA commit
git rebase --abort  # Nếu đang rebase
```

---
## Commit nhầm file hoặc quên file

- **Nguyên nhân:** Dùng `git add .` mà không kiểm tra kỹ → file rác, debug, config bị commit.
    
- **Cách xử lý:**
    
    - Đã commit: `git reset --soft HEAD~1` → chọn lại file.
        
    - Chưa commit: `git reset` hoặc `git restore --staged`, nếu chưa làm xong file mà đã dùng `git add` --> cứ tiếp tực update file rồi `git add` lại.

🔧 **Mẹo tránh:** Dùng `.gitignore`, `git status` thường xuyên.

---
## Push nhầm lên nhánh chính (`main`, `master`)

- **Nguyên nhân:** Lỡ `git push` trên nhánh production.
    
- **Cách xử lý:**
    
    - Nếu chưa ai pull: `git reset --hard HEAD~1` rồi push lại.
        
    - Nếu đã push lên remote: cần force push `git push origin main --force`.

⚠️ **Lưu ý:** `--force` rất nguy hiểm! Phải chắc chắn bạn biết mình đang làm gì.

---
## Rebase gây mất commit

- **Nguyên nhân:** Dùng `git rebase` nhưng không hiểu rõ, dẫn tới ghi đè/mất commit.
    
- **Cách xử lý:**
    
    - Dùng `git reflog` để xem lại lịch sử.
        
    - Sau đó `git checkout` về commit trước khi mất.

🔧 **Mẹo:** Chỉ dùng rebase khi hiểu rõ & chưa đẩy code lên remote.

---
## Xung đột file nhị phân (ảnh, video, v.v)

- Git **không thể hợp nhất file nhị phân** → merge sẽ fail.
    
- **Cách xử lý:** Phải chọn tay file nào giữ, không thể dùng diff.

🔧 Mẹo: Tránh lưu file lớn vào Git. Dùng [Git LFS](https://git-lfs.com/) nếu cần.

---
## Quên pull trước khi push

- **Nguyên nhân:** Bạn push nhưng có người khác đã push lên trước đó.
    
- **Git báo lỗi:** `failed to push refs...` hoặc `non-fast-forward`.
    
- **Cách xử lý:** `git pull --rebase` trước, giải quyết xung đột nếu có, rồi `git push`.

🔧 **Mẹo:** Luôn `git pull` trước khi push để tránh xung đột.

---
## Xóa nhầm nhánh quan trọng

- **Nguyên nhân:** `git branch -D` mà không kiểm tra kỹ.
    
- **Cách xử lý:** Nếu đã commit rồi, có thể dùng `git reflog` để tìm lại HEAD cũ rồi `git checkout -b`.

---
## Làm việc trên sai nhánh

- **Nguyên nhân:** Quên `git switch` hoặc `git checkout` đúng nhánh trước khi làm.
    
- **Cách xử lý:**
    
    - `git stash` thay đổi.
        
    - `git switch nhánh đúng`, rồi `git stash pop`.

---
## Quên thêm file `.gitignore`

- **Hậu quả:** Dễ push nhầm file rác, file `.env`, `node_modules`, build, ...
    
- **Cách xử lý:** Tạo `.gitignore` sớm. Nếu lỡ commit, dùng:

```bash
git rm -r --cached node_modules 
git commit -m "remove unwanted files"
```

---
## Không đặt tên nhánh rõ ràng

- **Vấn đề:** Gây khó hiểu khi quản lý code theo team.
    
- **Cách khắc phục:** Dùng chuẩn đặt tên:

```bash
feature/ten-chuc-nang 
bugfix/sua-loi-xyz 
hotfix/sua-gap-main
```

---
## Dùng `git reset --hard` nhầm

- **Rất nguy hiểm:** Mất sạch những gì chưa commit.
    
- **Chỉ nên dùng** khi chắc chắn bạn không cần phần đó nữa.

---
## Lỡ commit có file .env chứa key bảo mật

