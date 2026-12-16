# Phần 1: Tổng quan

## Một số khái niệm

### Dữ liệu

Dữ liệu là một tập hợp các dữ kiện, chẳng hạn như số, từ, hình ảnh, nhằm đo lường, quan sát hoặc chỉ là mô tả về sự vật. Dữ liệu gồm có 2 **`trạng thái`**:

- **Transmission state**: Dữ liệu đang được trao đổi, truyền tải
- **Storage state**: Dữ liệu đang được lưu trữ

Khi trao đổi dữ liệu, có 4 **yêu cầu của dữ liệu** như sau:

1. **Tính bí mật** (Confidentiality) - Khả năng chỉ cho phép những người có quyền truy cập vào thông tin đó
2. **Tính toàn vẹn** (Integrity) - Khả năng đảm bảo rằng thông tin không bị thay đổi hoặc sửa đổi mà không được phép.
3. **Tính không thể từ chối** (Non-repudiation) - Khả năng xác định người gửi hoặc người nhận một thông điệp.
4. **Tính sẵn sàng** (Availability) - Khả năng đảm bảo rằng thông tin hoặc hệ thống có sẵn khi cần thiết.

### Tam giác bảo mật

Tam giác bảo mật bao gồm 3 thành phần là:
- **Security** (Restrictions)
- **Functionality**(Features)
- **Usability**(GUI)

Khi ta thiên về một thành phần nào thì 2 thành phần còn lại trong tam giác sẽ bị yếu đi. 

**VD**: Tăng tính bảo mật thì sẽ hạn chế hơn về tính năng và giao diện ít thân thiện người dùng hơn, ngược lại, nếu thêm nhiều tính năng mới thì dễ có lỗ hỏng bảo mật và người dùng sẽ gặp khó khăn hơn khi mới sử dụng lần đầu.

---
## Các kỹ thuật tấn công phổ biến và cơ chế phòng thủ

### Eavesdropping (Nghe trộm)


![[Pasted image 20260317213707.png]]

- **Cách thức tấn công**: Sử dụng một thiết bị mạng (router, card mạng…) và một ứng dụng (Tcpdump, Ethereal, Wireshark…) để giám sát lưu lượng mạng, bắt các gói tin đi qua thiết bị này. Từ đó, “**nghe trộm**” được thông tin từ các phiên trao đổi dữ liệu.

- **Nhận xét**: Thực hiện dễ dàng hơn với mạng không dây. **Không** có cách nào ngăn chận việc nghe trộm trong một mạng công cộng.

- **Cách phòng chống**: Mã hoá dữ liệu trước khi truyền chúng trên mạng.

### Cryptanalysis

- **Cách thức tấn công**: Sử dụng một hoặc nhiều phương pháp khác nhau để tìm kiếm thông tin hữu ích từ dữ liệu đã mã hoá mà không cần biết khoá giải mã. Điển hình là phương pháp giải mã thông qua thống kê **tần suất xuất hiện** của các ký tự.

- **Nhận xét**: Khi sử dụng phương pháp phân tích thông kê tần suất, cần phải sử dụng các công cụ toán học và máy tính có hiệu suất cao khi cipher text có kích thước lớn dần.

- **Cách phòng chống**: Sử dụng những giải thuật mã hoá không thể hiện cấu trúc thống kê trong chuỗi mật mã; Sử dụng khoá có độ dài lớn để chống Brute-force attacks.

### Password Pilfering

Cơ chế chứng thực được sử dụng rộng rãi nhất là dùng username - tên người dùng và password - mật khẩu.

Password Pilfering là một hình thức tấn công nhằm đánh cắp mật khẩu của người dùng, có nhiều phương pháp khác nhau để thực hiện điều này.

#### 1. Guessing

- Đúng như tên của nó, đây là đoán mật khẩu, hiệu quả khi đối phương có mật khẩu ngắn hoặc đang sử dụng mật khẩu mặc định.

- 10 mật khẩu phổ biến nhất trên Internet (bảng xếp hạng này tương đối cũ, không phải của hiện nay):

1. Password
2. 123456
3. qwerty
4. abc123
5. letmein
6. monkey
7. myspace1
8. password1
9. blink182
10. <”Tên của người dùng”>

#### 2. Social engineering

- Là phương pháp sử dụng các **kỹ năng xã hội** để ăn cắp thông tin mật của người khác thông qua các thủ thuật như Mạo danh, Lừa đảo qua email, Thu thập thông tin từ giấy tờ bị loại bỏ, Tạo trang web đăng nhập giả hoặc chỉ đơn giản là Kết bạn làm quen rồi lấy cắp thông tin cá nhân của mục tiêu.

- **Ý kiến cá nhân:** Đây có thể được xem là phương pháp nguy hiểm nhất khi nó tấn công vào yếu tố con người nhiều hơn là hệ thống.

#### 3. Dictionary Attacks

Chỉ những mật khẩu đã được mã hoá mới được lưu trên hệ thống máy tính. Tên tiếng Việt là tấn công từ điển, thực hiện bằng cách duyệt tìm từ một từ điển các username và password đã được mã hoá (thu được từ các file SAM của Window hoặc từ trong thư mục `/etc/passwd` trong Linux).

**Hệ điều hành UNIX và LINUX**: mật khẩu đã được mã hoá với dạng mã ASCII của các user được lưu trong /etc/passwd (các versions cũ) và /etc/shadows (các versions mới hơn).

**Hệ điều hành Windows NT/XP**: tên user và mật khẩu của user đã được mã hoá được lưu trong registry của hệ thống với tên file là SAM.

#### 4. Password Sniffing

- Là một phần mềm dùng để bắt các thông tin đăng nhập từ xa như username và password đối với các ứng dụng mạng phổ biến như Telnet, FTP, SMTP, POP3.

- Cách phòng chống Password Sniffing là sử dụng các giao thức như HTTPS, SSH để mã hóa toàn bộ thông điệp truyền đi.

#### 5. Một số quy tắc bảo vệ mật khẩu

1. Sử dụng mật khẩu dài kết hợp giữa chữ thường, chữ hoa, số và các ký tự đặc biệt. Không dùng các từ có trong từ điển, các tên và mật khẩu thông dụng => gây khó khăn cho việc đoán mật khẩu và tấn công sử dụng từ điển.
2. Không tiết lộ mật khẩu với những người không có thẩm quyền hoặc qua điện thoại, thư điện tử hoặc bất kỳ phương tiện truyền thông nào => chống lại social engineering.
3. Thay đổi mật khẩu định kỳ và không sử dụng trở lại những mật khẩu cũ => Chống tấn công sử dụng từ điển.
4. Không sử dụng cùng một mật khẩu cho các tài khoản khác nhau.
5. Không sử dụng những phần mềm đăng nhập từ xa mà không có cơ chế mã hoá như là Telnet.
6. Huỷ hoàn toàn các tài liệu có lưu các thông tin quan trọng sau khi sử dụng xong mục đích ban đầu.
7. Tránh nhập các thông tin trong các cửa sổ popup và Không click vào các đường liên kết lạ, không rõ nguồn gốc.

### Identity Spoofing

- Là phương pháp tấn công cho phép kẻ tấn công mạo nhận nạn nhân mà không cần sử dụng mật khẩu của nạn nhân.
- Các phương pháp phổ biến bao gồm:

#### 1. Man-in-the-middle attacks

![[Pasted image 20260317213716.png]]

- Kẻ tấn công cố gắng dàn xếp với thiết bị mạng (hoặc cài đặt một thiết bị của riêng mình) giữa hai hoặc nhiều người sử dụng, sau đó **chặn** và **sửa đổi** hay **làm giả dữ liệu truyền giữa những người sử dụng** rồi tiếp tục truyền chúng tới địa chỉ đích như chưa từng bị tác động bởi kẻ tấn công.

- Mã hoá và chứng thực các gói IP là biện pháp chính để ngăn chận các cuộc tấn công Man-in-the-midle. Những kẻ tấn công không thể đọc hoặc sửa đổi một gói tin IP đã được mã hoá mà không phải giải mã nó.

#### 2. Message replays attacks

![[Pasted image 20260317213724.png]]
- Trong một số giao thức xác thực, sau khi người dùng A chứng thực mình với hệ thống là một người dùng hợp pháp, A sẽ được cấp một chứng thực (giấy phép) thông qua. Với giấy phép này, A sẽ nhận được những dịch vụ cung cấp bởi hệ thống. Giấy phép này đã được mã hóa và không thể sửa đổi.

- Tuy nhiên, những kẻ tấn công có thể ngăn chặn gói tin chứa chứng thực đó, giữ một bản sao, và sử dụng nó sau này để mạo nhận (đóng vai) người dùng A để có được các dịch vụ từ hệ thống.

#### 3. Network spoofing attacks

- **SYN flooding** là khi kẻ tấn công lấp đầy bộ đệm TCP của máy tính mục tiêu với một khối lượng lớn các gói SYN, làm cho máy tính mục tiêu không thể thiết lập các thông tin liên lạc với các máy tính khác.

- **TCP hijacking** là một kỹ thuật sử dụng các gói tin giả mạo để chiếm đoạt một kết nối giữa máy tính nạn nhân và máy đích. Máy nạn nhân bị treo và hacker có thể truyền thông với máy đích như hacker chính là nạn nhân. Để ngăn chặn kỹ thuật tấn công này, có thể sử dụng phần mềm như TCP Wrappers để kiểm tra địa chỉ IP tại tầng Transport.

- **ARP spoofing** hoặc ARP Poisoning: là một giao thức phân giải địa chỉ tại tầng liên kết có thể chuyển đổi địa chỉ IP đích trong header IP đến địa chỉ MAC của máy tính tại mạng đích. Trong một cuộc tấn công giả mạo ARP, kẻ tấn công thay đổi địa chỉ MAC đích hợp pháp của một địa chỉ IP đến một địa chỉ MAC khác được lựa chọn bởi những kẻ tấn công. Để ngăn chặn các cuộc tấn công ARP spoofing, cần phải tăng cường kiểm tra các tên miền, và chắc chắn rằng địa chỉ IP nguồn và địa chỉ IP đích trong một gói tin IP không được thay đổi trong khi truyền.

#### 4. Software exploitation attacks

### Buffer-Overflow Exploitations

![[Pasted image 20260317213739.png]]
Là một lỗ hổng phần mềm phổ biến. Lỗi này xảy ra khi quá trình ghi dữ liệu vào bộ đệm nhiều hơn kích thước khả dụng của nó

Các hàm `strcat()`, `strcpy()`, `sprintf()`, `vsprintf()`, `bcopy()`, `get()`, `scanf()`… trong ngôn ngữ C có thể bị khai thác bằng lỗi này vì không kiểm tra xem liệu bộ đệm có đủ lớn để dữ liệu được sao chép vào mà không gây ra tràn bộ đệm hay không.

### Repudiation

là một cuộc tấn công mạng mà kẻ tấn công phủ nhận trách nhiệm hoặc hành động của mình đối với một giao dịch/hành động nào đó, lợi dụng việc hệ thống không có cơ chế ghi lại log đủ mạnh (theo dõi và ghi nhật ký hành động của người dùng một cách chính xác), cho phép họ giả mạo danh tính, sửa đổi dữ liệu log hoặc tạo ra thông tin sai lệch, khiến việc điều tra và truy cứu trở nên vô hiệu.

Ngay cả khi dữ liệu đã được chứng thực, kẻ tấn công của dữ liệu xác thực có thể thuyết phục quan tòa rằng vì những sơ hở, bất cứ ai cũng có thể dễ dàng chế tạo tin nhắn và làm cho nó trông giống như thật.

Sử dụng các thuật toán mã hóa và xác thực có thể giúp ngăn ngừa các cuộc tấn công bác bỏ.

### Intrusion

Tấn công xâm nhập bất hợp pháp vào một mạng với mục đích truy cập vào hệ thống máy tính của người khác, đánh cắp thông tin và tài nguyên máy tính hoặc băng thông của nạn nhân.

Cấu hình sơ hở, giao thức sai sót, tác dụng phụ của phần mềm đều có thể bị khai thác bởi kẻ xâm nhập.

Phòng chống bằng cách đóng các cổng UDP hoặc TCP không cần thiết, sử dụng IP scan và Port scan để kiểm tra các lỗ hỏng trong hệ thống.

### Denial of Service Attacks

Tấn công từ chối dịch vụ nhằm ngăn chặn người dùng hợp pháp sử dụng những dịch vụ mà họ thường nhận được từ các máy chủ.

Thường buộc máy tính mục tiêu phải xử lý một số lượng lớn những thứ vô dụng nhằm tiêu hao tài nguyên máy, dẫn đến không hoạt động được nữa. Nếu cuộc tấn công được phát sinh từ một nhóm các máy tính phân bố khắp nơi thì sẽ trở thành **DDoS - Distributed Denial of Serivce Attack**.

Công cụ để thực hiện tấn công DoS có thể là Jolt2, Bubonic.c, Land and LaTierra, Targa, Blast20, Nemesy, Panther2,Crazy Pinger, Some Trouble, UDP Flood, FSMax.

DoS có các hình thức cơ bản sau:
- Smurf
- Buffer Overflow Attack
- Ping of death
- Teardrop
- SYN Attack

Trong Smurf, máy của attacker sẽ gởi rất nhiều lệnh ping đến một số lượng lớn máy tính trong một thời gian ngắn trong đó địa chỉ IP nguồn của gói ICMP echo sẽ được thay thế bởi địa chỉ IP của nạn nhân. Các máy tính này sẽ trả lại các gói ICMP reply đến máy nạn nhân, buộc máy nạn nhân phải xử lý một lượng lớn các gói tin trong thời gian ngắn đó.

Trong DDoS, Attackers thường sử dụng Trojan để kiểm soát cùng lúc nhiều máy tính nối mạng. Attacker cài đặt một phần mềm đặc biệt (phần mềm zombie) lên các máy tính này (máy tính zombie) để tạo ra một đội quân zombie (botnet) nhằm tấn công DoS sau này trên máy nạn nhân

### Malicious Software

Các phần mềm độc hại bao gồm:

- **Virus** - Một phần mềm có thể sao chép chính nó để lây nhiễm sang máy khác trong hệ thống, không đứng một mình mà phải được gắn vào một tập tin khác.
- **Worms** - Cũng là một chương trình có thể tự sao chép chính nó nhưng có thể tự đứng một mình. Một Worm có thể tự thực thi tại bất kỳ thời điểm nào.
- **Trojan horses** - Thường nguỵ trang mình kèm theo những chương trình ứng dụng thông thường và vô hại. Không tự sao chép bản thân và chỉ thực hiện khi người dùng chạy chương trình có đính kèm Trojan. Chức năng chính của Trojan là điểu khiển máy tính từ xa, ăn cắp thông tin của nạn nhân hoặc làm nhiệm vụ backdoor.
- **Logic bombs** - Chương trình con hoặc lệnh được nhúng trong một chương trình khác. Nó được kích hoạt bởi điều kiện được thiết lập bởi kẻ tấn công.
- **Backdoors** - Những đoạn chương trình bí mật thường được đính kèm vào những chương trình khác, Backdoors sẽ mở một hoặc nhiều port trên máy nạn nhân giúp kẻ tấn công xâm nhập thông qua các port đó.
- **Spyware** - Phần mềm tự cài đặt chính nó trên máy tính của người dùng. Spyware thường được sử dụng để theo dõi xem người dùng làm gì và quấy rối họ. Các loại phổ biến là Browser hijacking - Thay đổi trình duyệt của user và Zombieware - Biến máy của user thành zombie dùng trong DDoS.

---
## Lý lịch của những kẻ tấn công

Các attacker được chia thành các loại bao gồm:
- **Black-hat hackers** - Là những người có tri thức đặc biệt về hệ thống máy tính. Họ quan tâm đến những chi tiết tinh tế của phần mềm, giải thuật, mạng máy tính và cấu hình hệ thống. Ngoài ra còn các loại hacker khác như **White-hat** và **Grey-hat**.
- **Script kiddies** - Là những chú bé sử dụng các script hoặc các chương trình được phát triển bởi các hacker mũ đen để tấn công các máy tính và gây thiệt hại cho người khác. Mấy anh trai này chỉ biết dùng công cụ có sẵn chứ không hiểu cách hoạt động của chúng cũng như tự phát triển ra công cụ tương tự.
- **Cyber spies** - Thường hoạt động trong lĩnh vực quân sự, kinh tế với mục đích đánh chặn truyền thông trên mạng và phá mã các thông điệp.
- **Vicious employees** - Những người cố tình vi phạm an ninh để làm hại công ty của chính họ vì các lý do cá nhân.
- **Cyber terrorists** - Những kẻ khủng bố cực đoan sử dụng máy tính và công nghệ mạng làm công cụ.

---
## Mô hình bảo mật cơ bản

Một mô hình bảo mật cơ bản gồm 4 thành phần:

- **Hệ thống mã hoá (Cryptosystem)**: Sử dụng mật mã và các giao thức bảo mật (các giao thức **mã hoá**, các giao thức **chứng thực**, các giao thức **quản lý khoá**) để bảo vệ dữ liệu.
- **Tường lửa (Firewalls)**: là những gói phần mềm đặc biệt cài trên máy tính hoặc thiết bị mạng để kiểm tra các gói tin đi vào và đi ra trên mạng
- **Hệ thống phần mềm chống độc hại(Anti-Malicious System software – AMS software)**: quét các thư mục hệ thống, tập tin, registry, sau đó nhận diện, cách ly hoặc xoá các mã độc hại.
- **Hệ thống tìm kiếm xâm nhập (Intrusion Detection System – IDS)**: giám sát việc đăng nhập vào hệ thống và hành vi của người dùng, phân tích file log để nhận diện và đưa ra cảnh báo khi khi phát hiện có sự xâm nhập.

Đối với phương thức phòng thủ, ta có phương thức phòng thủ theo chiều sâu (**Defense-in-Depth Layers**):

- Application
- Host
- Internal Network
- Perimeter
- Physical
- Policies, Procedures and Awareness

![[Pasted image 20260317213750.png]]

---
# Phần 2: Các phần mềm gây hại

## Trojan

- Khái niệm Trojan
	- Phân biệt Trojan với các loại mã độc khác
	- Mục đích của Trojan
	- Các con đường để Trojan xâm nhập vào hệ thống
- Phân loại
- Biện pháp phòng chống

---
## Virus và Worm

- Phân biệt Virus, Worm và các loại mã độc khác
- Các tính chất chính của Virus máy tính
- Phân loại
- Các công cụ tạo Virus và Worm
- Phân biệt các kỹ thuật cơ bản và đặc biệt của Virus máy tính
- Các kỹ thuật của Virus máy tính trên mạng
- Biện pháp phòng chống

---
# Phần 3: Các giải thuật mã hóa dữ liệu

## Giới thiệu về mã hóa

- **Thông điệp, văn bản**: là một chuỗi hữu hạn các ký hiệu lấy từ bảng chữ cái, các con số và được ký hiệu là m.
- **Phép mã hóa**: là việc biến đổi một văn bản sao cho nó không thể hiểu nổi đối trừ người nhận được mong muốn. Phép mã hoá được ký hiệu là e(m).
- **Khóa**: là thông số đầu vào của phép mã hoá hoặc giải mã. Khoá mã hoá ký hiệu là $k_e$ , khoá giải mã ký hiệu là $k_d$.
- **Chuỗi mật mã**: là chuỗi kết quả qua phép mật mã hoá và thường được ký hiệu là $c$, với: $c = e(m,k_e)$.
- **Phép giải mã**: là việc xác định văn bản gốc m từ chuỗi mật mã c và khoá giải mã , và được ký hiệu là $d(c,k_d)$.
- Như vậy: $d(c,k_d) = m$.

---
## Các giải thuật mã hoá cổ điển

- Mã thay thế đơn giản (Substitution Cipher)
- Mã thay thế n-gram
- Mã hoán vị bậc d (Permutation Cypher)
- Mã dịch chuyển (Shift Cypher): 
	- Giải thuật Vigenère
	- Giải thuật Caesar
- One - time Pad (OTP)
- Mã tuyến tính (Affine Cipher)
- Mã Playfair
- Mã Hill
- Phương pháp phá mã cổ điển

---
## Các giải thuật mã hoá hiện đại
### Mã hóa đối xứng (symmetric)

- Mã hóa theo các khối bit: DES, AES, RC2, RC6, MARS,…
- Mã hóa theo từng bit: RC4

### Mã hóa bất đối xứng (asymmetric)

- Hệ mã hoá công khai RSA

---
# Phần 4: Mã hóa khóa công khai và quản lý khóa

## Hệ mã hoá khoá công khai

Các bước chủ yếu khi **thực hiện mã hoá khoá công khai**:
1. Mỗi user tạo ra một cặp khoá được sử dụng cho việc mã hoá và giải mã thông điệp.
2. Mỗi user sẽ công bố khoá công khai của mình lên cho mọi người biết. Khoá riêng sẽ được giữ kín.
3. Nếu B muốn gửi một tin nhắn bí mật cho A, B mã hoá tin nhắn này bằng cách sử dụng khoá công khai của A.
4. Khi A nhận được tin nhắn, A giải mã nó bằng cách sử dụng khoá bí mật của A. Không có ai khác có thể giải mã thông điệp bởi vì chỉ có A có khoá riêng của A.

**Ứng dụng**:
1. **Bảo mật (mã hoá/giải mã)**: một văn bản được mã hoá bằng khoá công khai của một người sử dụng thì chỉ có thể giải mã với khoá bí mật của người đó.

![[Pasted image 20261026223820.png]]

2. **Chứng thực**: Một người sử dụng có thể mã hoá văn bản với khoá bí mật của mình. Nếu một người khác có thể giải mã với khoá công khai của người gửi thì có thể tin rằng văn bản thực sự xuất phát từ người gắn với khoá công khai đó.

![[Pasted image 20261026222316.png]]

3. **Trao đổi khoá**: Hai bên hợp tác để trao đổi session key. Trước tiên, mã hoá thông điệp X sử dụng khoá bí mật của người gửi (cung cấp chữ ký số) để được Y. Kế đó, mã hoá tiếp Y với khoá công khai của người nhận. Chỉ có người nhận đã xác định trước mới có khoá bí mật của người nhận và khoá công khai của người gửi để giải mã hai lần để được X.

![[Pasted image 20261026224247.png]]

---
## Giao thức trao đổi khóa Diffie-Hellman

**Đặc điểm:**
- Cho phép hai người dùng trao đổi khóa bí mật dùng chung trên mạng công cộng, sau đó có thể sử dụng để mã hóa các thông điệp.
- Thuật toán tập trung vào giới hạn việc trao đổi các giá trị bí mật, xây dựng dựa trên bài toán khó logarit rời rạc

**Các bước thực hiện như sau:**
1. **Thông số công khai:** Alice và Bob thống nhất chọn một số nguyên tố chung cực lớn `p` và một số `g` là phần tử sinh. Hai số này hoàn toàn có thể công khai.
2. **Tạo Private Key:**
    - Alice chọn một số bí mật `a`.
    - Bob chọn một số bí mật `b`.
3. **Tạo Public Key:**
    - Alice tính **$A=g^a$ mod p** rồi gửi khóa công khai `A` cho Bob.
    - Bob tính **$B=g^b$ mod p** rồi gửi khóa công khai `B` cho Alice. 
    - Lúc này cả 2 đã có được public key của nhau.
4. **Tính toán khóa đối xứng:**
    - Alice nhận B và tính toán khóa bí mật dùng chung **$K=B^a$ mod p**
    - Bob nhận A và tính toán khóa bí mật dùng chung **$K=A^b$ mod p**

Cả hai sẽ nhận được cùng một giá trị $K$. Đây là khóa bí mật chung mà chỉ 2 người biết, có thể được sử dụng để thiết lập kết nối mã hoá đối xứng.

![[Pasted image 20261026225138.png]]

![[Pasted image 20261026225120.png]]



Sự an toàn của thuật toán này dựa trên độ khó của bài toán Logarit rời rạc:
- Ở phía người dùng, việc tính **$A=g^a$ mod p** rất dễ và nhanh.
- Ở phía kẻ tấn công, biết `g`, `p` và `A`, việc tìm ngược lại private key `a` là cực kỳ khó (gần như không thể với máy tính hiện nay nếu p đủ lớn, khoảng 2048-bit trở lên).

---
## Giải thuật mã hóa RSA

Thuật toán RSA có **hai khóa**:
- khóa công khai (hay khóa công cộng).
- khóa bí mật (hay khóa cá nhân).

**Đặc điểm**: 
- Cặp khóa RSA được sinh ra từ 2 số nguyên tố lớn ngẫu nhiên.
- RSA và DES hay được ứng dụng vào **chữ ký điện tử** bằng cách **dùng khóa bí mật để ký chữ ký** và **dùng khóa công khai để xác minh chữ ký**.
- Giải thuật RSA rất an toàn nhưng tốc độ mã hoá và giải mã chậm hơn giải thuật DES hàng ngàn lần.
- Do đó người ta kết hợp RSA với các giải thuật mã hóa khác như DES bằng cách: 
	- DES mã hoá khối văn bản
	- RSA để mã hoá khoá mà DES đã dùng để mã hoá khối văn bản.

**Ứng dụng của RSA:**
- **Mã hóa dữ liệu** trong giao tiếp an toàn (HTTPS, VPN, SSH, TLS). 
- **Chữ ký số** để xác thực danh tính và đảm bảo tính toàn vẹn của tài liệu. 
- Hệ thống xác thực và quản lý khóa trong bảo mật thông tin.

**Ưu điểm :**
- Bảo mật cao nếu sử dụng khóa lớn (2048 bit trở lên). 
- Có tính chất mã hóa bất đối xứng, giúp phân phối khóa công khai dễ dàng. 
- Ứng dụng rộng rãi trong nhiều hệ thống bảo mật. 

**Nhược điểm:** 
- Tốc độ chậm hơn các thuật toán mã hóa đối xứng (như AES). 
- Khóa cần phải rất lớn để đảm bảo an toàn, làm tăng chi phí tính toán. 
- Dễ bị tấn công nếu chọn số nguyên tố không đủ mạnh hoặc sinh khóa sai cách.

**Giải thuật**
- **Sinh cặp khóa:**
    - Tạo ngẫu nhiên 2 số nguyên tố `p` và `q`
    - Tính `n = p * q` (công bố công khai)
    - Tính `phi(n) = (p - 1) * (q - 1)`
    - Chọn số nguyên `e` sao cho ước chung lớn nhất `gcd(phi(n),e)=1` (người gửi biết). Trong đó $1 < e < phi(n)$
    - Tính **d = $e^{-1}$ mod phi(n)** (chỉ người nhận biết)
    - Khoá công khai là `PU=(e, n)`
    - Khoá bí mật là `PR=(d, n)`
- **Mã hóa:** Thực hiện hàm mã hóa **c = $m^e$ mod n**
- **Giải mã:** Thực hiện hàm giải mã **m = $c^d$ mod n**

---
## Quản lý khóa

---
# Phần 5: Chứng thực dữ liệu

## Tổng quan

**Chứng thực** (authentication):
- Xác nhận nguồn gốc dữ liệu (ai gửi thông điệp)
- Chứng minh dữ liệu chưa bị sửa đổi hay giả mạo
- Duy trì tính toàn vẹn và không thể từ chối của dữ liệu.

Tùy vào đối tượng cần chứng thực, có thể phân biệt:

| Loại chứng thực                                           | Mục đích                                                               | Ví dụ                                               |
| --------------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| Chứng thực thực thể (Entity Authentication)               | Xác minh danh tính của người dùng, máy tính hoặc máy chủ               | Đăng nhập bằng mật khẩu; xác thực máy chủ trong TLS |
| Chứng thực nguồn gốc dữ liệu (Data Origin Authentication) | Xác minh dữ liệu có nguồn gốc từ thực thể được khai báo hay không      | Xác minh MAC hoặc chữ ký số của thông điệp          |
| Chứng thực thông điệp                                     | Trong cách dùng rộng, xác minh nguồn gốc và tính hợp lệ của thông điệp | Kiểm tra chữ ký số trên một văn bản                 |

**Các phương pháp chứng thực:**
- **Mã hóa thông điệp:** sử dụng khóa bí mật và khóa công khai để mã hóa thông điệp
- **Mã chứng thực thông điệp** (MAC – Message Authen Code): một hàm và một khóa bí mật tạo ra 1 giá trị có chiều dài cố định được sử dụng để chứng thực
- **Hàm băm** (Hash function): Ánh xạ một thông điệp vào một giá trị băm có chiều dài cố định để chứng thực.
- **Chứng thực thông qua nhận dạng**: Sử dụng các yếu tố nhận dạng như Password,PIN ,Smart card,Biometric: Vân tay, võng mạc,Chữ kí,…

---
## Những công dụng cơ bản của mã hoá thông điệp

![[Pasted image 20261027000122.png]]


**a) Mã hoá khoá đối xứng (khoá bí mật dùng chung):** Bảo mật và chứng thực
- Bảo mật: chỉ A và B chia sẻ khóa K
- Chứng Thực:
	- Có thể thông điệp chỉ đến từ A
	- Không thay đổi trong quá trình truyền
	- Yêu cầu một số định dạng và dự phòng
- Không cung cấp chữ ký:
	- Người nhận có thể giả mạo thông điệp
	- Người gửi có thể phủ nhận thông điệp

**b) Mã hoá khoá bất đối xứng (khoá công khai)**: Bảo mật
- A → B: E($PU_b$, M)
- Bảo mật: Chỉ B có $PR_b$ để giải mã
- Không cung cấp chứng thực: Bất cứ ai cũng có thể sử dụng $PU_b$ để mã hoá thông điệp và tự xưng là A.

c) **Mã hóa khóa công khai:** chứng thực và chữ ký số
- A → B: E($PR_a$, M)
- Không bảo mật vì ai cũng có thể dùng $PU_a$ để giải mã
- Cung cấp chứng thực và chữ ký số
    - Chỉ A có $PR_a$ để mã hoá
    - Không bị thay đổi trong quá trình truyền
    - Yêu cầu một số định dạng và dự phòng
    - Bất kỳ ai cũng có thể sử dụng $PU_a$ để xác minh chữ ký số

**d. Mã hoá khoá công khai: bảo mật, chứng thực, và chữ ký số**
- A → B: E($PU_b$, E($PR_a$, M))
- Cung cấp bảo mật nhờ $PU_b$.
- Cung cấp chứng thực và chữ ký số nhờ $PR_a$.

---
## Mã chứng thực thông điệp (MAC)

**Khái niệm:**
- Là một **kỹ thuật chứng thực** liên quan đến việc sử dụng một khoá bí mật để tạo ra một khối dữ liệu có kích thước nhỏ cố định (checksum hoặc MAC) và được thêm vào thông điệp.
- Kỹ thuật này giả sử rằng 2 phía tham gia truyền thông là A và B chia sẻ một khoá bí mật K. Khi A có một thông điệp gởi đến B, A sẽ tính toán **MAC** như là một hàm của thông điệp và khoá: `MAC=C(K, M)`, với:
	- `M`: thông điệp đầu vào có kích thước biến đổi
	- `C`: hàm MAC
	- `K`: khoá bí mật chia sẻ giữa người gởi và người nhận
	- `MAC`: mã chứng thực thông điệp có chiều dài cố định. Chiều dài thông thường của MAC: 32->96 bit
- Thông điệp cộng với MAC được truyền tới người nhận. Người nhận thực hiện các tính toán tương tự trên các thông điêp đã nhận sử dụng cùng một khóa bí mật K, để tạo ra một MAC mới.
- MAC vừa tạo sẽ được so với MAC người nhận và người gửi biế t nhận. Giả sử khóa bí mật :
	- Nếu MAC nhận **phù hợp** với MAC vừa tính thì **thông điệp không bị thay đổi trong quá trình truyền và chắc chắn được gởi tới từ người gởi đã biết.** 
	- Nếu MAC nhận **khác** với MAC vừa tính thì **thông điệp đã bị thay đổi hoặc bị giả mạo và được gởi từ attacker.**

![[Pasted image 20261027002345.png]]

- **a. Chứng thực**
    - A → B: `M || C(K, M)`
    - Chứng thực: chỉ A và B chia sẻ khóa bí mật K
- **b. Chứng thực và bảo mật: chứng thực gắn liền với plaintext**
    - A → B: `E(K2, [M || C(K, M)])`
    - Chứng thực: chỉ A và B chia sẻ K1
    - Bảo mật: chỉ A và B chia sẻ K2
- **c. Chứng thực và bảo mật: chứng thực gắn liền với ciphertext**
    - A → B: `E(K2, M) || C(K1, E(K2, M))`
    - Chứng thực: sử dụng K1
    - Bảo mật: sử dụng K2

**Ứng dụng trong:**
- Banking: sử dụng MAC kết hợp triple-DES
- Internet: sử dụng HMAC và MAC kết hợp AES

---
## Hàm băm

**Khái niệm**:
- Một hàm băm nhận một chuỗi dài ở đầu vào, ngắt nó thành nhiều mảnh, trộn lẫn chúng và tạo ra một chuỗi mới với chiều dài ngắn.
- Lưu ý: Không phải mọi hàm băm đều thích hợp cho việc tạo ra một dấu vân tay kỹ thuật số.
- Một hàm băm cần phải đáp ứng một số tiêu chuẩn cho trước mới có thể tạo ra dấu vân tay kỹ thuật số.
- Các hàm băm thông dụng: MD5, SHA-1, SHA-2,...

**Các công dụng cơ bản của hàm băm:**

![[Pasted image 20261027003228.png]]
![[Pasted image 20261027003235.png]]

- **Sơ đồ (a) - Mã hoá thông điệp cộng với mã băm**
    - A → B: `E(K, [M || H(M)])`
    - Bảo mật: chỉ A và B chia sẻ K
    - Chứng thực: H(M) được bảo vệ bằng mật mã
- **Sơ đồ (b) - Mã hoá mã băm chia sẻ với khoá bí mật**
    - A → B: `M || E(K, H(M))`
    - Chứng thực: H(M) được bảo vệ bằng mật mã
- **Sơ đồ (c) - Mã hoá khoá bí mật với mã băm của người gởi**
    - A → B: `M || E(PR_A, H(M))`
    - Chứng thực và chữ ký số:
        - H(M) được bảo vệ bằng mật mã
        - Chỉ A có thể tạo E(PR_A, H(M))
- **Sơ đồ (d) - Mã hoá kết quả của (c) với khoá bí mật chia sẻ**
    - A → B: `E(K, [M || E(PR_A, H(M))])`
    - Bảo mật: chỉ A và B chia sẻ K
    - Chứng thực và chữ ký số
- **Sơ đồ (e) - Tính mã băm của thông điệp cộng với trị bí mật**
    - A → B: `M || H(M || S)`
    - Chứng thực: chỉ A và B chia sẻ S
- **Sơ đồ (f) - Mã hoá kết quả của (e)**
    - A → B: `E(K, [M || H(M || S)])`
    - Chứng thực: chỉ A và B chia sẻ S
    - Bảo mật: chỉ A và B chia sẻ K

---
## Chữ ký số

![[Pasted image 20261027010451.png]]

**Đặc điểm**:
- **Tính xác thực (Authenticity):** Chữ ký được tạo bằng khóa bí mật tương ứng với khóa công khai dùng để xác minh. Chứng minh tài liệu thực sự xuất phát từ người ký hợp pháp.
- **Tính toàn vẹn (Integrity):** Đảm bảo văn bản không bị chỉnh sửa, thêm bớt sau khi đã ký.
- **Tính chống chối bỏ (Non-repudiation):** Người ký không thể phủ nhận việc mình đã ký văn bản đó sau khi giao dịch đã thực hiện.

```ad-note
Chứng thực là mục tiêu; chữ ký số là một trong những công cụ có thể được sử dụng để đạt mục tiêu đó.

```

**Sử dụng khoá công khai để tạo chữ ký số:**
- Giả sử A cần gởi cho B một thông điệp mật kèm chữ ký điện tử, A sẽ sử dụng khoá công khai của B để mã hoá thông điệp rồi dùng khoá cá nhân của mình để mã hoá chữ ký, sau đó gởi cả thông điệp lẫn chữ ký cho B. B sẽ dùng khoá công khai của A để giải mã chữ ký, rồi dùng khoá cá nhân của mình để giải mã thông điệp của A.
- Việc tạo chữ ký và kiểm chứng chữ ký thường được thực hiện nhờ hàm băm.

**Ký vào thông điệp:**
- Dùng giải thuật băm để thay đổi thông điệp cần truyền đi để được một **message digest** (MD5 thu được digest có chiều dài 128-bit hoặc SHA thu được digest 160-bit).
- Sử dụng khóa private key của người gửi để mã hóa **message digest** thu được ở bước trên. Bước này thường dùng giải thuật RSA. Kết quả thu được gọi là **digital signature** của thông điệp ban đầu. Gộp **digital signature** vào thông điệp ban đầu (“ký nhận” vào thông điệp). Sau đó, mọi sự thay đổi trên message sẽ bị phát hiện. Việc ký nhận này đảm bảo người nhận tin tưởng thông điệp này xuất phát từ người gửi chứ không phải là ai khác.
- **Các bước kiểm tra:**
    - Dùng **public key** của người gửi (khóa này được thông báo đến mọi người) để giải mã chữ ký số của thông điệp
    - Dùng **giải thuật (MD5 hoặc SHA) băm** thông điệp nhận được. So sánh kết quả thu được ở bước 1 và 2. Nếu trùng nhau, ta kết luận thông điệp này không bị thay đổi trong quá trình truyền và thông điệp này là của người gửi.

---
# Phần 6: Một số giao thức bảo mật mạng

## Vị trí của mật mã trong mạng máy tính

**Các giao thức bảo mật mạng ứng dụng trong thực tế:**
- **Tầng mạng**: Cơ sở hạ tầng khóa công khai (PKI) X.509, giao thức IP security (IPsec)
- **Tầng vận chuyển**: Giao thức Secure Sockets Layer/Transport Layer Security (SSL/TLS)
- **Tầng ứng dụng**: Pretty Good Privacy (PGP), Secure/Multipurpose Internet Mail Extension (S/MIME), Kerberos, Secure Shell (SSH)

| Các loại kết nối                                     | Riêng Tư/Mã hóa                                                                               | Chứng thực                                                                                                                                                   | Ký/Toàn vẹn dữ liệu                                                |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Nhân viên nội bộ hoặc từ xa  <br>truy cập đến server | SSL 2.0 hoặc 3.0 (cung cấp bởi  <br>secure Server ID)                                         | - Server chứng thực bởi Server ID  <br>- Ký vào văn bản, S/MIME sử dụng  <br>Client ID                                                                       | Client chứng thực bởi mật khẩu  <br>hoặc bởi SSL 3.0 với Client ID |
| Khách hàng truy cập đến server                       | SSL 2.0 hoặc 3.0 (cung cấp bởi  <br>secure Server ID)                                         | Như trên                                                                                                                                                     | Không cần thiết                                                    |
| Nhân viên từ xa sử dụng e-mail                       | - SSL trên POP3 hoặc IMAP  <br>mail server  <br>-S/MIME Client ID hoặc VPN sử  <br>dụng Ipsec | Server chứng thực bởi mật khẩu  <br>của Server ID                                                                                                            | S/MIME sử dụng Client ID                                           |
| Truyền thông với chi nhánh                           | - SSL  <br>- VPN sử dụng IPSec                                                                | - Server chứng thực bởi  <br>Server ID  <br>- Router/tường lửa chứng thực bởi Ipsec ID  <br>- Client chứng thực bởi mật khẩu  <br>hoặc SLL 3.0 với Client ID | Ký vào văn bản, S/MIME                                             |

**Mô hình đóng gói và mã hóa dữ liệu tại các lớp mạng:**

- **Mã hóa tại lớp ứng dụng:**
    - Bảo mật end-to-end
    - Dữ liệu được mã hóa và chứng thực ở lớp này sẽ tiếp tục đi qua các lớp khác như bình thường (không cần giải mã hoặc kiểm tra).
    - Khi đến TCP Header và IP Header sẽ không mã hóa (do nằm ở các lớp dưới)  -> vì thế attacker có thể phân tích và sửa chữa nội dung.
    - Ví dụ: có thể thay đổi IP đích trong IP header để phân phối gói tin đến nơi khác. Các attacker có thể thu được giá trị sequence number từ TCP header và sử dụng chúng để tấn công
- **Mã hoá tại lớp vận chuyển(Transport Layer):**
    - Cung cấp sự an toàn cho gói TCP
    - Có thể mã hóa hoặc chứng thực phần payload hoặc cả gói tin TCP (header và payload)
    - Việc mã hoá này không ảnh hưởng đến dữ liệu nhận được từ lớp ứng dụng.
    - Tuy nhiên IP header không được mã hóa -> attacker có thể thay đổi địa chỉ IP đích trong IP header để phân phối gói tin cho người khác.
- **Mã hoá tại lớp mạng (Network Layer):**
    - Bảo mật link-to-link
    - Mã hóa và chứng thực cả gói tin IP ( payload + header)
    - Không ảnh hưởng định tuyến
    - Được xem như ứng dụng của tunnel - mode
- **Mã hoá tại lớp liên kết dữ liệu (Data-Link Layer):**
    - Cung cấp bảo mật cho các frames
    - Mã hóa hoặc chứng thực payload của frame
    - Việc phân tích traffic trên các frame đã được mã hoá sẽ không thu được nhiều thông tin đối với các attacker.
    - Chi tiết hơn ở mục "Phần 7"
- **Công nghệ vi mạch tích hợp ứng dụng(ASIC):**
    - Áp dụng các giải thuật lên ASIC:
    - Tầng ứng dụng: Thực hiện bởi phần mềm
    - Tầng Data-link: Thực hiện bởi phần cứng
    - Tại các tầng khác: một trong 2 hoặc cả 2
    - Mã hóa sử dụng phần cứng sẽ tiêu hao tài nguyên nhiều hơn nhưng hiệu suất sẽ tốt hơn so với phần mềm

---
## Cơ sở hạ tầng khoá công khai (PKI)

**Tổng quan:**
- Để triển khai các giải thuật mã hóa trong các ứng dụng mạng. Sử dụng **Mật mã khóa công khai** là cách tốt nhất ==> Để sử dụng **mật mã khoá công khai**, cần phải xây dựng một cơ sở hạ tầng khoá công khai (Public-Key infrastructure - PKI) để **hỗ trợ và quản lý các chứng chỉ khoá công khai.**
- PKI là một hệ thống gồm các thành phần, tổ chức, công nghệ và quy trình được sử dụng để **quản lý chứng chỉ số và khóa mật mã** trong suốt vòng đời của chúng.
- Mục tiêu cốt lõi của PKI là thiết lập sự tin cậy và đảm bảo 4 yếu tố an toàn thông tin: **Tính bảo mật (Confidentiality)**, **Tính toàn vẹn (Integrity)**, **Xác thực (Authentication)** và **Tính chống chối bỏ (Non-repudiation)**.

**Tại sao cần PKI?**

Giả sử bạn quản lý hai máy chủ:
- `server-a`: `192.168.1.10`
- `server-b`: `192.168.1.20`

Bạn muốn `server-a` kết nối HTTPS tới `server-b`.

Nếu chỉ sử dụng mã hóa mà không xác thực danh tính máy chủ, một kẻ tấn công có thể đứng giữa hai máy chủ và giả mạo `server-b`.

Vấn đề ở đây là:

> Làm thế nào để `server-a` biết public key mà nó nhận được thực sự thuộc về `server-b`, thay vì thuộc về kẻ tấn công?

```ad-note

Hầu hết các **hệ thống PKI quy mô doanh nghiệp** đều dựa trên các chuỗi chứng thực để xác thực các thực thể. **Chứng thực (certificate) của người dùng** sẽ được một **nhà cung cấp chứng thực số (Certificate Authority - CA)** cấp, đến lượt nhà cung cấp này lại có chứng thực (certificate) được một nhà cung cấp khác ở cấp cao hơn tạo ra... Hệ thống sẽ bao gồm nhiều máy tính thuộc nhiều tổ chức khác nhau với các gói phần mềm tương thích từ nhiều nguồn khác nhau.
```

```ad-note

**Các hệ thống PKI doanh nghiệp** thường được tổ chức theo **mô hình danh bạ** trong đó khóa công khai của mỗi người dùng được lưu trữ (bên trong các chứng chỉ số-certificate) kèm với các thông tin cá nhân (số điện thoại, email, địa chỉ, nơi làm việc...). Hiện nay, công nghệ danh bạ tiên tiến nhất là **LDAP** và định dạng chứng thực phổ biến nhất (**X.509**) cũng được phát triển từ mô hình tiền nhiệm của **LDAP (X.500)**.
```

**PKI thực hiện các chức năng sau:**
- Xác định tính hợp pháp của người dùng trước khi cấp chứng chỉ khoá công khai (**public key certificate**) cho họ.
- Phát hành **chứng chỉ khóa công khai** theo yêu cầu của người dùng.
- Gia hạn thời gian hợp lệ của chứng chỉ khi có yêu cầu
- Thu hồi **chứng chỉ khoá công khai** theo yêu cầu của người sử dụng hoặc khi các khóa riêng tư không còn an toàn.
- Lưu trữ và quản lí **các chứng chỉ khóa công khai**
- Ngăn chặn người kí chữ ký số phủ nhận chữ ký của họ.
- Hỗ trợ việc cho phép các CA khác chứng thực **chứng chỉ khóa công khai** được phát hành bởi các CA này.

**Danh sách một số hệ thống PKI:**
- Computer Associates eTrust PKI
- VeriSign (uy tín nhất)
- Entrust
- OpenCA
- Nexus
- Microsoft
- RSA Security
- DigiCert
- Viettel-CA, VNPT-CA, Bkav-CA, FPT-CA, ...

**So sánh Self-Signed Certificate và CA-Signed Certificate:**

| Tiêu chí                                | Self-Signed Certificate (Chứng chỉ tự ký)                                                                                                              | CA-Signed Certificate (Chứng chỉ do CA ký)                                                                                              |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Khái niệm**                           | Chứng chỉ được ký bằng chính private key tương ứng với public key chứa trong chứng chỉ đó.                                                             | Chứng chỉ được ký bởi một Certificate Authority (CA) bằng private key của CA.                                                           |
| **Bên ký chứng chỉ**                    | Chính chủ thể sở hữu chứng chỉ tự ký.                                                                                                                  | Một CA ký chứng chỉ cho chủ thể yêu cầu cấp chứng chỉ.                                                                                  |
| **Bên xác thực chữ ký**                 | Sử dụng public key trong chính chứng chỉ để kiểm tra chữ ký.                                                                                           | Sử dụng public key của CA tương ứng để kiểm tra chữ ký.                                                                                 |
| **Mức độ tin cậy mặc định**             | Không được hệ điều hành hoặc trình duyệt tin cậy mặc định, trừ khi chứng chỉ được cấu hình tin cậy.                                                    | Có thể được tin cậy nếu chuỗi chứng chỉ dẫn đến một CA gốc đáng tin cậy và đáp ứng các điều kiện xác thực.                              |
| **Cơ chế thiết lập độ tin cậy**         | Các bên phải chủ động xác minh và thiết lập niềm tin, chẳng hạn phân phối chứng chỉ qua kênh an toàn rồi cài vào trust store.                          | Dựa vào hệ thống PKI và trust store chứa các CA gốc đáng tin cậy.                                                                       |
| **Quy trình cấp chứng chỉ**             | Chủ thể tự tạo cặp khóa và tự tạo, ký chứng chỉ.                                                                                                       | Chủ thể tạo cặp khóa và gửi yêu cầu cấp chứng chỉ (CSR) đến CA. CA thực hiện các bước xác minh theo chính sách trước khi cấp chứng chỉ. |
| **Chi phí**                             | Thường miễn phí.                                                                                                                                       | Có thể miễn phí (Let's Encrypt, ZeroSSL) hoặc mất phí tùy CA và loại chứng chỉ (EV/OV từ DigiCert, Sectigo)                             |
| **Độ phức tạp triển khai**              | Đơn giản khi chỉ có một số ít máy chủ hoặc thiết bị. Tuy nhiên, việc phân phối và quản lý độ tin cậy có thể phức tạp khi hệ thống lớn lên.             | Có thể đơn giản khi sử dụng CA công cộng; nếu triển khai CA nội bộ, cần quản lý hạ tầng PKI và vòng đời chứng chỉ.                      |
| **Khả năng được trình duyệt tin cậy**   | Thông thường trình duyệt hiển thị cảnh báo khi truy cập HTTPS, trừ khi chứng chỉ được tin cậy thông qua cấu hình phù hợp.                              | Thường không có cảnh báo về độ tin cậy nếu chứng chỉ hợp lệ, tên miền khớp và chuỗi chứng chỉ dẫn đến CA được tin cậy.                  |
| **Khả năng xác thực danh tính**         | Bản thân chữ ký tự ký không chứng minh rằng chủ thể thực sự là người hoặc tổ chức mà chứng chỉ khai báo. Danh tính cần được xác minh bằng cơ chế khác. | CA xác minh danh tính theo chính sách cấp chứng chỉ. Mức độ xác minh phụ thuộc vào loại chứng chỉ và chính sách của CA.                 |
| **Khả năng mã hóa TLS**                 | Có thể sử dụng cho TLS nếu đáp ứng các yêu cầu kỹ thuật.                                                                                               | Có thể sử dụng cho TLS nếu đáp ứng các yêu cầu kỹ thuật.                                                                                |
| **Khả năng xác thực máy chủ trong TLS** | Có thể xác thực máy chủ về mặt mật mã, nhưng client cần có cơ chế riêng để tin cậy chứng chỉ.                                                          | Có thể xác thực máy chủ thông qua chuỗi chứng chỉ đáng tin cậy, kết hợp kiểm tra tên máy chủ và các điều kiện xác thực khác.            |
| **Quản lý vòng đời**                    | Chủ thể tự chịu trách nhiệm tạo mới, gia hạn, phân phối và thu hồi hoặc loại bỏ niềm tin đối với chứng chỉ.                                            | Việc cấp mới, gia hạn và thu hồi có thể được quản lý theo chính sách và cơ chế của CA.                                                  |
| **Khả năng mở rộng**                    | Phù hợp với hệ thống nhỏ; khó quản lý nếu có nhiều máy chủ và nhiều client cần thiết lập độ tin cậy.                                                   | Phù hợp với hệ thống lớn nhờ mô hình CA, chuỗi chứng chỉ và quản lý tập trung.                                                          |
| **Trường hợp sử dụng**                  | Môi trường lab, kiểm thử, phát triển phần mềm và một số hệ thống nội bộ có cơ chế phân phối độ tin cậy riêng.                                          | Website HTTPS công cộng, dịch vụ doanh nghiệp và hệ thống nội bộ sử dụng PKI.                                                           |
| **Chống Man-in-the-Middle (MITM)**      | **Rất yếu**. Người dùng không thể phân biệt giữa certificate tự ký của bạn và certificate do kẻ tấn công giả mạo                                       | **Rất mạnh**. Root CA kiểm tra và đảm bảo không bị mạo danh qua PKI (Public Key Infrastructure)                                         |

**Digital Certificate:** Chứng chỉ số liên kết danh tính với khóa công khai.

**Trust Store:** là nơi chứa các trust anchor mà một hệ thống hoặc ứng dụng chấp nhận. Ví dụ:
- Hệ điều hành có kho chứng chỉ CA đáng tin cậy.
- Trình duyệt có thể sử dụng kho chứng chỉ của hệ điều hành hoặc cơ chế quản lý riêng.
- Doanh nghiệp có thể cài đặt Root CA nội bộ vào các máy tính được quản lý.

**Trust Anchor** (điểm tin cậy gốc) là một cội nguồn tin cậy tuyệt đối được đặt sẵn trong một hệ thống cryptographic (như hệ điều hành, trình duyệt web, hoặc ứng dụng). Nó đóng vai trò là "điểm tựa" ban đầu để hệ thống sử dụng làm căn cứ xác minh tính hợp lệ của tất cả các chứng chỉ số hoặc chữ ký số khác. Trong kiến trúc **PKI (Public Key Infrastructure)**, Trust Anchor phổ biến nhất chính là **Root CA Certificate**.

**Certificate Authority - CA**: là **tổ chức** đóng vai trò là **bên thứ ba** đáng tin cậy để **cấp, quản lý, và ký số chứng chỉ số** (Digital Certificate) cho cá nhân, tổ chức, để **xác nhận mối liên hệ** giữa một danh tính và khóa công khai tương ứng. Các nhiệm vụ chính của CA:
- **Cấp chứng chỉ:** Phát hành chứng chỉ số cho máy chủ, tổ chức hoặc người dùng sau khi xác minh danh tính theo quy định.
- **Ký chứng chỉ:** Sử dụng khóa riêng (Private Key) của CA để ký số lên chứng chỉ.
- **Thu hồi chứng chỉ:** Thu hồi chứng chỉ khi cần thiết, chẳng hạn khi khóa riêng bị lộ.
- **Quản lý vòng đời chứng chỉ:** Quản lý việc cấp phát, gia hạn và thu hồi chứng chỉ.
**Mô hình phân cấp (CA Hierarchy):**
- **Root CA:** 
	- Đỉnh/Điểm bắt đầu của chuỗi tin cậy (Chain of Trust). 
	- Thường được duy trì offline tuyệt đối để bảo vệ Private Key gốc.
	- Thông thường phát hành chứng chỉ cho các CA trung gian.
	- Public key của Root CA được đưa vào trust store của hệ điều hành, trình duyệt hoặc ứng dụng theo chính sách tin cậy tương ứng.
- **Intermediate CA (Sub-CA):** 
	- Chứng chỉ này được một CA cấp trên ký số và phát hành
	- Được Root CA ủy quyền, Sub-CA sử dụng private key của mình để ký chứng chỉ cho các thực thể hoặc CA cấp dưới theo quyền hạn.
	- Khi Sub-CA bị lộ khóa, chỉ cần thu hồi Sub-CA đó mà không làm hỏng toàn bộ hệ thống Root.
	- Cho phép phân tách vai trò phát hành và hạn chế việc sử dụng trực tiếp private key của Root CA.

**Các CA phổ biến**

| **Tên CA**                        | **Chi phí** | **Loại xác thực** | **Đối tượng & Trường hợp sử dụng chính**                                             |
| --------------------------------- | ----------- | ----------------- | ------------------------------------------------------------------------------------ |
| **Let's Encrypt**                 | Miễn phí    | DV                | Website cá nhân, startup, blog, webapp tự khởi tạo tự động (Certbot, Nginx, Traefik) |
| **Google Trust Services (GTS)**   | Miễn phí    | DV                | Website dùng hạ tầng Google Cloud (GCP) hoặc đứng sau CDN Cloudflare                 |
| **AWS Certificate Manager (ACM)** | Miễn phí    | DV                | Hạ tầng đám mây trên AWS (dùng trực tiếp cho ALB, CloudFront, API Gateway)           |
| **Sectigo** _(Comodo cũ)_         | Trả phí     | DV, OV, EV        | Doanh nghiệp nhỏ & vừa, e-commerce cần chứng chỉ Wildcard thương mại hoặc bảo hiểm   |
| **DigiCert**                      | Trả phí     | DV, OV, EV        | Ngân hàng, tổ chức tài chính, tập đoàn lớn cần độ tin cậy cao nhất và hỗ trợ 24/7    |
| **GlobalSign**                    | Trả phí     | DV, OV, EV        | Doanh nghiệp lớn, hệ thống IoT, tích hợp hệ thống PKI nội bộ                         |

**Các loại xác thực:**

| Loại xác thcujw              | Mức độ xác thực                                               | Mục đích sử dụng              |
| ---------------------------- | ------------------------------------------------------------- | ----------------------------- |
| **DV (Domain Validation)**   | Chỉ xác minh quyền sở hữu domain (cấp tự động trong vài giây) | Blog cá nhân, website nhỏ     |
| **OV (Org Validation)**      | Domain + thông tin pháp lý của công ty/tổ chức                | Website doanh nghiệp          |
| **EV (Extended Validation)** | Xác thực cao nhất (pháp lý)                                   | Ngân hàng, thương mại điện tử |

**Registration Authority - RA**: 
- RA đóng vai trò làm trung gian giữa người dùng (Subscriber) và CA.
- Tiếp nhận yêu cầu và xác minh danh tính của đối tượng xin cấp chứng chỉ.
- Kiểm tra thông tin hợp lệ trước khi chuyển tiếp yêu cầu đã phê duyệt cho CA ký số.

**Validation Authority - VA:**
- VA chịu trách nhiệm cung cấp trạng thái thực tế của chứng chỉ số tại thời điểm truy vấn.
- **Nhiệm vụ:** Trả lời các truy vấn từ Relying Party (bên kiểm tra chứng chỉ) xem một chứng chỉ cụ thể còn hiệu lực, đã hết hạn, hay đã bị thu hồi.
- **CRL (Certificate Revocation List)**: Danh sách các chứng chỉ đã bị thu hồi trước thời hạn hết hiệu lực của chúng.
- **OCSP (Online Certificate Status Protocol):** Giao thức truy vấn thời gian thực, cho phép kiểm tra trạng thái chứng chỉ trực tuyến.
- VA trả về trạng thái (`Good`, `Revoked`, hoặc `Unknown`)

**Certificate Repository:** Kho lưu trữ tập trung chứa danh sách các chứng chỉ công khai đã cấp và danh sách CRL.

**Policies & Procedures:** Các quy định và quy trình về xác minh danh tính, cấp phát, sử dụng và thu hồi chứng chỉ.

**Issuer:** Cơ quan/Thực thể (CA) **cấp và ký nhận** cho chứng chỉ số.

**Subject:** là đối tượng sở hữu chứng chỉ được cấp và định danh bởi CA. Trong cấu trúc chứng chỉ X.509, thông tin của Subject được lưu trữ dưới dạng một **Distinguished Name (DN)** - chuỗi tên phân biệt gồm nhiều thuộc tính key-value:

| **Thuộc tính** | **Tên đầy đủ (Attribute)** | **Bối cảnh sử dụng / Ví dụ**                                                                                                      |
| -------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **CN**         | Common Name                | Tên miền (FQDN) của Server (như `api.domain.com`) hoặc Tên đầy đủ của người dùng (`Nguyen Van A`). Đây là trường quan trọng nhất. |
| **O**          | Organization               | Tên công ty/máy chủ sở hữu (`Tập đoàn ABC`).                                                                                      |
| **OU**         | Organizational Unit        | Phòng ban hoặc bộ phận (`IT Department`, `DevOps`).                                                                               |
| **L**          | Locality                   | Thành phố/Quận huyện (`Ho Chi Minh City`).                                                                                        |
| **ST**         | State or Province          | Tỉnh/Thành phố (`Ho Chi Minh`).                                                                                                   |
| **C**          | Country Code               | Mã quốc gia gồm 2 ký tự ISO (`VN`, `US`).                                                                                         |
| **EMAIL**      | Email Address              | Địa chỉ email của người sở hữu (thường dùng trong chứng chỉ S/MIME).                                                              |

**Subject Alternative Name (SAN):** Trước đây, trường `CN` (Common Name) là nơi duy nhất để định danh Subject. Tuy nhiên, `CN` có hạn chế là chỉ chứa được một tên duy nhất. Hiện nay, chuẩn X.509 v3 bổ sung extension **SAN (Subject Alternative Name)** cho phép gán **nhiều định danh khác nhau** cho cùng một Subject trong một chứng chỉ:
- **Multi-domain SSL:** Một chứng chỉ cấp cho Subject có SAN gồm `example.com`, `api.example.com`, `mail.example.com`.
- **IP Address:** Khai báo trực tiếp IP của thiết bị (như `192.168.1.100`).
- **User Principal Name (UPN) / Email:** Định danh người dùng trong Active Directory (như `user@domain.internal`).

**CRL:** Khi CA ký và phát hành 1 CRL mới, nó sẽ tự động tính toán 2 cột mốc thời gian trong file CRL đó:

- **This Update:** Thời điểm CRL được phát hành hoặc bắt đầu có hiệu lực.
- **Next Update:** Thời điểm dự kiến CRL tiếp theo cần được cập nhật.

**Vấn đề:** việc CA thu hồi certificate không có nghĩa là mọi máy tính trên hệ thống (client) lập tức biết certificate đó đã bị thu hồi. Ví dụ:
- Ngày 1/9: CA phát hành CRL mới với thời hạn 30 ngày
- Ngày 15/9: CA đã thu hồi certificate với serial `1000` và CA ghi nhận lại, nhưng CA chưa phát hành CRL mới.
- Nếu client vẫn sử dụng CRL cũ được phát hành ngày 1/9, CRL đó chưa có thông tin thu hồi chứng chỉ với serial `1000`.
--> Khi Client kiểm tra certificate của Server, nó có thể không phát hiện certificate đã bị thu hồi.
--> Đến khi CA phát hành CRL mới, client tải được CRL mới và thực hiện kiểm tra lại, nó mới có thông tin về certificate bị thu hồi.

```ad-note
Khi CA thu hồi 1 chứng chỉ bất kỳ của 1 Server, nó mới cập nhật trạng thái certificate trong cơ sở dữ liệu CA, thông tin thu hồi chứng chỉ chưa tồn tại trong CRL hiện tại --> CA phải ký và phát hành CRL mới thì Client mới biết thông tin thu hồi chứng chỉ này.

```

**Nếu client kiểm tra và phát hiện thời điểm hiện tại > Next Update**: Client sẽ coi file CRL đó là **đã quá hạn (Stale / Expired CRL)** và hành động mặc định là từ chối xác thực/chặn các kết nối để đảm bảo an toàn.

**Trước thời điểm Next Update**: CA phải ký và phát hành file CRL mới.

**Workflow 1: Cấp chứng chỉ mới (Certificate Issuance)**
Một quản trị viên muốn cấp chứng chỉ TLS cho website `shop.example.com`, mục tiêu là phát hành một chứng chỉ liên kết public key của máy chủ với danh tính `shop.example.com`.

![[mermaid-diagram.png]]

1. **Khởi tạo cặp khóa (Key Generation):** Client (User/Server) tự sinh một cặp khóa bất đối xứng trên máy của mình: **Public Key** và **Private Key**. _(Private Key phải luôn giữ kín, không bao giờ truyền qua mạng)._

2. **Tạo CSR (Certificate Signing Request):** CSR là yêu cầu cấp chứng chỉ chứa thông tin do người yêu cầu cung cấp, bao gồm public key và các thuộc tính nhận diện được đề nghị.
    - Client đóng gói **Public Key** cùng các thông tin định danh (Common Name/Domain, Organization, Country...) thành tệp CSR (chuẩn PKCS#10).
    - Client dùng **Private Key** của mình để ký lên gói CSR này nhằm chứng minh quyền sở hữu đối với Public Key (Proof of Possession).

3. **Gửi CSR tới RA:** Client gửi **CSR** cùng các giấy tờ/bằng chứng xác thực danh tính đến **RA**.

4. **Xác minh danh tính tại RA:**
    - RA kiểm tra chữ ký trên CSR để đảm bảo CSR không bị chỉnh sửa (lấy public key của client trong nội dung CSR).
    - RA xác minh danh tính tùy theo cấp độ chứng chỉ:
        - _Domain Validation (DV):_ Kiểm tra quyền sở hữu tên miền qua DNS record hoặc HTTP challenge.
        - _Organization Validation (OV) / Extended Validation (EV):_ Kiểm tra giấy phép kinh doanh, xác minh qua số điện thoại doanh nghiệp, địa chỉ thực tế.

5. **Chuyển tiếp yêu cầu tới CA:** Sau khi xác minh thành công, RA phê duyệt và chuyển thông tin đã xác thực sang CA.

6. **Ký và phát hành (Signing):** CA đóng gói thông tin định danh + Public Key của client + Thời hạn hiệu lực + Thuật toán ký, sau đó dùng **Private Key của CA** để ký tạo thành chứng chỉ số X.509 hoàn chỉnh.

7. **Phân phối:** CA/RA gửi chứng chỉ hoàn tất (`.crt`/`.pem`) lại cho Client và đăng tải chứng chỉ lên Certificate Repository.

```
├── server.key         # Private key của máy chủ.
├── server.crt         # Chứng chỉ máy chủ (Server Certificate).
└── intermediate.crt   # Chứng chỉ CA trung gian cần thiết cho chuỗi tin cậy (Intermediate CA Certificates).
```

**Workflow 2: Xác minh chứng chỉ (Certificate Validation):**
Người dùng truy cập `https://shop.example.com`. Máy chủ gửi chứng chỉ TLS cho trình duyệt. Trình duyệt phải xác định liệu chứng chỉ có thể được chấp nhận cho kết nối này hay không.

![[mermaid-diagram (1).png]]

1. **Nhận chứng chỉ:** Server gửi chứng chỉ của mình (Server certificate) và các chứng chỉ trung gian (Intermediate CA Certificates) cho trình duyệt.

2. **Kiểm tra Chuỗi tin cậy (Chain of Trust Building):** trình duyệt truy ngược từ chứng chỉ Server của `shop.example.com` -> Intermediate CA -> Root CA đã lưu sẵn trong hệ thống (Trust Store của Trình duyệt).

3. **Xác minh Chữ ký số (Signature Verification):**
    - Trình duyệt dùng **Public Key của Root CA** (lấy từ trust store) để xác minh chữ ký số trên chứng chỉ Intermediate CA Certificates.
    - Trình duyệt dùng **Public Key của Intermediate CA** để giải mã chữ ký trên Server Certificate của `shop.example.com`, kiểm tra tính toàn vẹn (Integrity).

4. **Kiểm tra Điều kiện hợp lệ:**
    - **Thời gian (Validity Period):** Thời gian hiện tại phải nằm trong khoảng `Not Before` và `Not After`.
    - **Tên chủ thể (Subject/SAN):** Tên miền đang truy cập phải trùng khớp với `Common Name (CN)` hoặc `Subject Alternative Name (SAN)` trong chứng chỉ.
    - **Mục đích sử dụng (Key Usage):** Chứng chỉ được cho phép dùng cho chức năng TLS Server Authentication.

5. **Kiểm tra trạng thái Thu hồi (Revocation Check):**
    - Trình duyệt gửi truy vấn **OCSP Request** chứa Serial Number của chứng chỉ tới VA (OCSP Responder).
    - _Hoặc_ Trình duyệt kiểm tra Serial Number trong file **CRL** lấy từ điểm phân phối CRL (CRL Distribution Point).

6. **Kết luận:** Nếu toàn bộ quá trình xác minh hợp lệ, Client tiếp tục thiết lập kết nối mã hóa an toàn.

**Workflow 3: Thu hồi chứng chỉ (Certificate Revocation):**
Các tình huống thường gặp:
- Private key bị đánh cắp hoặc nghi ngờ bị lộ.
- Chứng chỉ được cấp sai thông tin.
- Chủ thể không còn quyền sử dụng danh tính được chứng chỉ đại diện.
- Nhân viên nghỉ việc và chứng chỉ cần bị vô hiệu hóa theo chính sách.
- CA phát hiện sự cố ảnh hưởng đến tính tin cậy của chứng chỉ.
- Thông tin định danh thay đổi, hoặc chủ thể không còn quyền sở hữu tên miền/thiết bị.

![[mermaid-diagram (2).png]]

1. **Yêu cầu thu hồi (Revocation Request):** Chủ sở hữu chứng chỉ hoặc Quản trị viên gửi yêu cầu thu hồi tới RA/CA kèm lý do (ví dụ: `keyCompromise`, `affiliationChanged`).

2. **Xác thực yêu cầu:** RA/CA xác minh xem người yêu cầu thu hồi có đúng là chủ sở hữu hợp pháp của chứng chỉ hay không.

3. **Cập nhật trạng thái:**
    - CA đánh dấu chứng chỉ là bị thu hồi (`Revoked`) trong Cơ sở dữ liệu.
    - CA thêm Serial Number của chứng chỉ vào bản phát hành **CRL** tiếp theo.
    - Hệ thống **OCSP Responder (VA)** cập nhật cơ sở dữ liệu để trả lời `Revoked` ngay lập tức cho các truy vấn thời gian thực.

**X.509:**
- là một tiêu chuẩn quốc tế do ITU-T (Liên minh Viễn thông Quốc tế) ban hành, định nghĩa cấu trúc và định dạng cho **chứng chỉ khóa công khai (public key certificate)**.
- Các thành phần chính bên trong một chứng chỉ X.509:
	- **Version (Phiên bản):** Cho biết phiên bản X.509 đang dùng (thường là v3).
	- **Serial Number:** Mã số định danh duy nhất của chứng chỉ do CA cấp.
	- **Algorithm ID:** Thuật toán mã hóa được sử dụng để tạo chữ ký số (ví dụ: `sha256WithRSAEncryption`).
	- **Issuer (Bên cấp):** Thông tin của Certificate Authority (CA) phát hành chứng chỉ (như Let's Encrypt, DigiCert, Vault PKI...).
	- **Validity (Thời hạn):** Thời gian chứng chỉ có hiệu lực (`Not Before` và `Not After`).
	- **Subject (Chủ sở hữu):** Tên miền (Domain), tên công ty hoặc dịch vụ sở hữu chứng chỉ.
	- **Subject Public Key Info:** Khóa công khai (Public Key) của chủ sở hữu cùng thuật toán đi kèm (RSA, ECDSA).
	- **Extensions (X.509 v3 Extensions):** Các trường mở rộng quan trọng như:
	    - **SAN (Subject Alternative Name):** Cho phép 1 chứng chỉ bảo mật cho nhiều domain/IP (ví dụ: `example.com`, `api.example.com`).
	    - **Basic Constraints:** Xác định chứng chỉ này là của End-Entity (Server/Client) hay là của một CA (có quyền cấp tiếp chứng chỉ cho bên khác hay không).
	- **Certificate Signature:** Chữ ký số của CA được tạo bằng cách mã hóa hash của chứng chỉ bằng **Private Key của CA**.
- Định dạng lưu trữ phổ biến của X.509:

| **Mở rộng**                   | **Mã hóa**     | Đặc điểm                                                                                                                              | **Môi trường phổ biến**                    |
| ----------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| **`.pem` / `.crt`**           | ASCII (Base64) | Chứa chứng chỉ số (Certificate) của Server/Client hoặc CA. File `.pem` cũng có thể là một file gộp chứa cả chứng chỉ lẫn Private Key. | Linux, Nginx, Apache, Docker/K8s           |
| **`.key`**                    | ASCII (Base64) | Chứa **Private Key** (Khóa bí mật) của Server/Client. **Lưu ý:** Cần được bảo mật tuyệt đối và phân quyền strict (`chmod 600`).       | Linux, OpenSSL                             |
| **`.csr`**                    | ASCII (Base64) | Yêu cầu cấp phát chứng chỉ số gửi tới CA. Chứa Public Key và thông tin chủ thể (Domain, Organization, Country...).                    | Gửi cho nhà cung cấp CA                    |
| **`.der` / `.cer`**           | Binary         | Chứa chứng chỉ số mã hóa nhị phân. Không thể đọc bằng các text editor thông thường.                                                   | Windows, Java (KeyStore), iOS/Android, IOT |
| **`.p12` / `.pfx`** (PKCS#12) | Binary         | Chứa cả **Private Key** lẫn **Certificate Chain**, được bảo vệ bằng mật khẩu (Passphrase).                                            | IIS, Tomcat, mTLS Client Cert              |
| **`.p7b`** / `.p7c` (PKCS#7)  | ASCII / Binary | Chỉ chứa chuỗi chứng chỉ (Certificate Chain / Bundle), **không chứa Private Key**.                                                    | Windows, Java Applets                      |

---
## IPSec

**Tổng quan:**
- IPSec (**Internet Protocol Security**) là một bộ giao thức bảo mật chính tại tầng Network (OSI) hoặc tầng Internet (TCP/IP).
- Là yếu tố quan trọng để xây mạng riêng ảo (VPN – Virtual Private Networks).
- Bao gồm giao thức chứng thực, giao thức mã hóa, giao thức trao đổi khóa:
	- **AH (Authentication Header):** được sử dụng để xác định nguồn gốc gói tin IP và đảm bảo tính toàn vẹn của nó. 
	- **ESP (Encapsulating Security Payload):** dùng để chứng thực và mã hóa gói tin IP (phần payload hoặc cả gói tin). 
	- **IKE (Internet Key Exchange):** dùng để thiết lập khóa bí mật cho người gửi và nhận.

Thành phần **quan trọng nhất** của IPSec là **IKE** (**Internet Key Exchange**), một giao thức thiết lập và trao đổi khóa bảo mật. **Bài toán tổng quát** như sau: hai bên (Alice và Bob) muốn thiết lập một kết nối riêng tư (nhưng qua mạng Internet công khai), để chỉ họ có thể đọc dữ liệu gửi cho nhau. Ta sẽ nghĩ ngay đến giải pháp dùng mã hoá.

- Nếu dùng **mã hoá bất đối xứng**, tức Alice và Bob mỗi người giữ private key riêng, trao đổi public key vô tư qua Internet. Alice gửi dữ liệu cho Bob thì dùng public key của Bob để mã hoá dữ liệu, Bob tự nhiên có thể giải mã do đang có private key tương ứng. Cách này khả thi, tuy nhiên, **chi phí tính toán vô cùng tốn kém**, chậm hơn nhiều so với mã hoá đối xứng (RSA có thể chậm hơn AES tới 1000 lần), nên rõ ràng tính thực tế không cao.

- Nếu dùng **mã hoá đối xứng**, tức Alice và Bob **phải chia sẻ một khoá bí mật chung** để mã hoá và giải mã dữ liệu. Vấn đề là làm sao để chia sẻ khoá này qua Internet một cách an toàn? Câu trả lời là **dùng mã hoá bất đối xứng để trao đổi khoá đối xứng**! Đây là nguyên tắc cơ bản nhất của IKE.

**Các phương thức của IPsec:**
1. **Phương thức Vận chuyển (Transport Mode):**
- được dùng khi có yêu cầu lọc gói tin và bảo mật **point-to-point**
- Cả hai trạm cần 2 trạm đều cần hỗ trợ IPSec sử dụng cùng giao thức xác thực và không đi qua 1 NAT nào.  Nếu dữ liệu đi qua NAT sẽ bị đổi IP trong phần header và làm mất hiệu lực của ICV (giá trị kiểm soát tính toàn vẹn).
- IP header gốc vẫn còn và không được mã hóa. Chỉ có payload và ESP trailer được mã hóa
- Transport Mode thường được sử dụng trong thiết lập **VPN client to site**.

2. **Phương thức đường hầm (Tunnel mode):**
- dùng mode này khi cần kết nối **Site-to-Site** thông qua internet hoặc mạng công cộng khác.
- Tunnel Mode cung cấp sự bảo vệ Gateway-to Gateway.
- Trong chế độ Tunnel, toàn bộ gói tin được bảo vệ. IPSec đóng gói dữ liệu trong một packet mới, mã hóa nó và thêm một IP header mới.

---
## SSL/TLS

**Tổng quan:**
- Giao thức SSL (Secure Socket Layer Protocol) và giao thức TLS (Transport Layer Security Protocol) là giao thức bảo mật tại tầng Transport dùng chủ yếu trong thực tế.
- SSL được sử dụng để bảo vệ những ứng dụng World Wide Web và các giao dịch điện tử.
- TLS là phiên bản sửa đổi của SSL v3
- Giao thức SSL bao gồm 2 phần:
	- **Phần 1** gọi là record protocol, đặt trên đỉnh của các giao thức tầng Transport.
	- **Phần 2** đặt giữa các giao thức tầng Application (như HTTP) và record protocol, bao gồm các giao thức:
		- Handshake protocol
		- Change-cipher-spec protocol
		- Alert protocol

![[Pasted image 20261027111248.png]]

**Các giao thức của SSL:**
- **Giao thức bắt tay** (handshake protocol) thành lập các giải thuật mã hóa, giải thuật nén, và các thông số sẽ được sử dụng bởi cả hai bên trong việc trao đổi dữ liệu được mã hóa. Sau đó, các giao thức bản ghi (record protocol) chịu trách nhiệm phân chia thông điệp vào các khối, nén mỗi khối, chứng thực chúng, mã hóa chúng, thêm header vào mỗi khối, và sau đó truyền đi các khối kết quả.
- **Các giao thức đổi mật mã** (change-cipher-spec protocol) cho phép các bên giao tiếp có thể thay đổi các giải thuật hoặc các thông số trong một phiên truyền thông.
- **Các giao thức cảnh báo** (alert protocol) là một giao thức quản lý, nó thông báo cho các bên tham gia truyền thông khi có vấn đề xảy ra.

**TLS Handshake có 3 mục tiêu chính:**

1. **Thương lượng tham số bảo mật:** Hai bên thống nhất phiên bản TLS và bộ thuật toán mật mã phù hợp.
2. **Xác thực danh tính:** Browser xác minh chứng chỉ của server; trong một số hệ thống, server cũng xác thực client bằng chứng chỉ.
3. **Thiết lập khóa phiên:** Hai bên thiết lập hoặc dẫn xuất các khóa dùng để mã hóa và bảo vệ dữ liệu truyền tải.

**Quy trình TLS 1.3 Handshake:**

- **Phase 1:** Client gửi 1 thông điệp `ClientHello`. Thông điệp này chứa các thông tin quan trọng như:

| Thành phần             | Ý nghĩa                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `supported_versions`   | Các phiên bản TLS mà client hỗ trợ, chẳng hạn TLS 1.3.                                                                                                       |
| `cipher_suites`        | Các bộ thuật toán mật mã mà client hỗ trợ (RSA, AES 128, 3DES, RC6, SHA-1, ...).                                                                             |
| `key_share`            | Dữ liệu khóa công khai (public key) tạm thời của client dùng trong quá trình trao đổi khóa, thường dùng cơ chế **Ephemeral Diffie-Hellman** (DHE hoặc ECDHE) |
| `server_name` (SNI)    | Tên miền client muốn kết nối, ví dụ `www.example.com`.                                                                                                       |
| `signature_algorithms` | Các thuật toán chữ ký mà client hỗ trợ.                                                                                                                      |

- **Phase 2:** Server nhận thông điệp `ClientHello` và thiết lập **Shared Secret**. Server kiểm tra các tùy chọn client đưa ra, lựa chọn tham số phù hợp và gửi `ServerHello` trở lại cho Client. Thông điệp này chứa các tham số được lựa chọn, bao gồm:
	- Phiên bản TLS đã thống nhất.
	- Cipher suite được chọn.
	- `key_share`: public key tạm thời của server nếu sử dụng **trao đổi khóa Diffie-Hellman** (ECDHE hoặc DHE).

```ad-note
### Tính toán Shared Secret (Diffie-Hellman Key Exchange - DHE / ECDHE)

Client và server sinh ngẫu nhiên **private key tạm thời** cho riêng mình, kết hợp với **public key share** của bên kia để tính ra cùng một **shared secret**.
- **Client**: Private key tạm thời của client + public key share của Server --> Shared secret.
- **Server**: Private key tạm thời của server + public key share của Client --> Shared secret
  
--> Hai bên thu được cùng một **shared secret** mà không cần truyền nó trực tiếp qua mạng.
```

- **Phase 3:** Các thông điệp quan trọng mà Server tiếp tục gửi sau thông điệp `ServerHello`:
	- `EncryptedExtensions`: Chứa các tham số mở rộng đã được server lựa chọn
	- `Certificate`: Server gửi chuỗi chứng chỉ của mình, thường bao gồm: Server Certificate (`shop.example.com`) --> Intermediate CA Certificate.
	- `CertificateVerify`: Server dùng **private key tương ứng với public key trong chứng chỉ số** để ký dữ liệu đại diện cho các thông điệp handshake trước đó. Browser dùng public key trong chứng chỉ số để kiểm tra chữ ký này. Nếu chữ ký hợp lệ, browser có bằng chứng mật mã rằng phía gửi sở hữu private key tương ứng và chữ ký gắn với nội dung handshake đã được xác định.
	- `Finished`: thông điệp được mã hóa bằng Handshake Traffic Key (được tạo ra từ Shared Secret).

- **Phase 4:** 
	- Client nhận các thông điệp từ Server, xác thực chứng chỉ số và chữ ký của Server, tự tính toán ra **Shared Secret**.
	- Nếu Shared Secret của client tạo ra có thể giải mã các thông điệp và kiểm tra thành công tính toàn vẹn của Handshake. Client sẽ gửi thông điệp `Finished` để xác nhận với Server rằng Client đã hoàn tất quá trình Handshake và bắt đầu quá trình trao đổi dữ liệu được mã hóa (HTTPS).

![[Pasted image 20261027165432.png]]

**Shared secret được dùng để làm gì?**

Trong TLS 1.3, **shared secret** là đầu vào của quá trình **dẫn xuất khóa (key derivation)**. TLS sử dụng **HKDF** (HMAC-based Extract-and-Expand Key Derivation Function) kết hợp với các dữ liệu của handshake để **tạo ra nhiều khóa** phục vụ những mục đích khác nhau.

**Sơ đồ luồng chuẩn TLS 1.3 Key Schedule:**

```
          0 (salt) hoặc PSK
                  |   
                  v   
            [ HKDF-Extract ]
                  |
                  v
           [ Early Secret ]-----> binder_key, Client / Server Early Traffic Keys (Mã hóa 0-RTT Data), early_exporter_master_secret
                  |      
                  |           
                  |           
                  -----+ +----- Shared Secret (ECDHE / DHE)
                       v v
               [ HKDF-Extract ]
                       |
                       v
              [ Handshake Secret ]
                       |
        +--------------+--------------+
        |                             |
        |                        [HKDF-Extract]
        |                             | 
        v                             v
[ Client / Server ]           [ Master Secret ]
[ Handshake Keys  ]                   |
        |                             |
        v                             |
  Bảo vệ các bản                      |
  tin Handshake         +-------------+-------------+
                        |                           |
                        v                           v
              [ Client / Server ]            [ Resumption / ]
              [ Application Keys]            [ Exporter Keys]
                        |
                        v
              Bảo vệ dữ liệu App
             (HTTP/HTTP2/HTTP3)
```

Cụ thể, các khóa được dẫn xuất có thể phục vụ:

| Loại khóa                       | Mục đích                                                                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Client Handshake Traffic Keys   | Bảo vệ các thông điệp handshake được mã hóa từ client (ví dụ: `Client Finished`)                                                            |
| Server Handshake Traffic Keys   | Bảo vệ các thông điệp handshake được mã hóa từ server (ví dụ: `EncryptedExtensions`, `Certificate`, `CertificateVerify`, `Server Finished`) |
| Client Application Traffic Keys | Mã hóa và bảo vệ tính toàn vẹn dữ liệu ứng dụng gửi từ client đến server.                                                                   |
| Server Application Traffic Keys | Mã hóa và bảo vệ tính toàn vẹn dữ liệu ứng dụng gửi từ server đến client.                                                                   |

**SSL/TLS Teminator:**
- là quá trình **giải mã lượng truy cập được mã hóa bằng TLS/SSL ngay tại điểm cổng vào (Reverse Proxy, Load Balancer, Ingress Controller)** trước khi chuyển tiếp dữ liệu dạng plain text (HTTP) tới các máy chủ ứng dụng nội bộ (backend/upstream servers).
- Giải mã dữ liệu HTTPS nhận được từ client thành dữ liệu HTTP và chuyển tiếp dữ liệu đó đến backend.
- Thành phần này thường là một reverse proxy hoặc load balancer, chẳng hạn như HAProxy, Nginx, hoặc AWS Application Load Balancer.
- **Workflow**: Client thiết lập kết nối TLS với LB hoặc reverse proxy --> Client gửi HTTPS request tới LB/Reverse Proxy --> LB hoặc Reverse Proxy sử dụng TLS session key để giải mã dữ liệu nhận được thành HTTP request --> LB/Reverse Proxy forward HTTP request tới backend.
- Các cách xử lý kết nối TLS:
	- **End-to-End TLS Passthrough**: Gói tin mã hóa HTTPS đi qua Reverse Proxy (chỉ đóng vai trò chuyển tiếp ở Layer 4) và chỉ được giải mã khi tới tận máy chủ ứng dụng (Backend Server).
	- **TLS Termination:** Reverse Proxy nhận kết nối HTTPS --> giải mã dữ liệu --> gửi HTTP plain text tới Backend qua mạng nội bộ
	- **TLS Bridging với mTLS nội bộ:** Đây là cách làm rất phổ biến trong các hệ thống Kubernetes hiện đại dùng **Service Mesh** (Istio, Linkerd): Client ──(HTTPS công khai)──> TLS Terminator (Gateway) ──(mTLS nội bộ)──> Backend.
	- **TLS Termination + Re-Encryption (TLS Bridging hoặc Dual TLS):**  Client --(External TLS)--> TLS Terminator (Gateway) --(Internal TLS)--> Backend Server.

```ad-note
1. **Client -> Gateway (External TLS):** Client kết nối HTTPS với Gateway sử dụng **Public Certificate** (được cấp bởi CA công khai như Let's Encrypt, DigiCert).
    
2. **Termination & Processing:** Gateway giải mã gói tin thành plain text. Tại điểm này, Gateway có thể thực hiện:
    
    - **WAF:** Kiểm tra mã độc (SQLi, XSS).
        
    - **L7 Routing:** Soi Header/Path để định tuyến.
        
    - **Header Manipulation:** Thêm client IP (`X-Forwarded-For`), auth claims.
        
3. **Re-encryption:** Gateway khởi tạo một TLS Handshake mới hướng tới Backend. Lúc này, Gateway đóng vai trò là "TLS Client", sử dụng **Internal Certificate** (thường được cấp bởi **Internal PKI** như Vault PKI, cert-manager) để mã hóa dữ liệu.
    
4. **Gateway -> Backend (Internal TLS):** Dữ liệu được gửi qua đường truyền nội bộ dưới dạng mã hóa. Backend giải mã và xử lý request.
```

![[Pasted image 20261027211430.png]]

---
## SSH

**Tổng quan:**
- SSH tạo ra một kết nối bảo mật giữa hai máy tính sử dụng các giải thuật mã hoá và chứng thực
- Có khả năng nén, bảo mật dữ liệu khi truyền (SFTP) và sao chép file (SCP)
- Là giao thức ứng dụng client-server. SSH được chia thành 3 lớp trong lớp ứng dụng của mô hình mạng TCP/IP:
	- Connection Layer
	- User Authentication Layer
	- Transport Layer

![[Pasted image 20261027134039.png]]

**Cách thức hoạt động:**
1. **Trao đổi khóa, định danh:**
- Khi hệ thống bắt đầu 1 phiên làm việc SSH, máy chủ sẽ gửi khóa công khai đến máy khách, máy client sinh ra một khóa session ngẫu nhiên và mã hóa khóa này bằng public key của máy server, sau đó gửi lại cho máy server. Máy server sử dụng private key của mình để giải mã và có được khóa session của máy khách. Khóa session này chính là khóa dùng để trao đổi dữ liệu giữa 2 bên.
- Quá trình này được xem như các bước nhận diện máy chủ và máy khách.

1. **Mã hóa:** 
- Sau khi thiết lập phiên làm việc bảo mật thành công (định dạnh, trao đổi khóa),dữ liệu trước khi trao đổi sẽ đưuọc mã hóa.
- Việc lựa chọn cơ chế mã hóa do **máy khách quyết định**.Cơ chế thường bao gồm: 3DES, IDEA và Blowfish.

1. **Chứng thực:**
- Việc chứng thực mật khẩu (enter password) là một cách rất thông dụng để định danh người sử dụng, nhưng ngoài ra cũng có các cách khác: chứng thực RSA, sử dụng ssh-keygen và ssh-agent để chứng thực các cặp khoá.

---
## PGP và S/MIME

## Kerberos

---
# Phần 7: Bảo mật mạng không dây



---
# Phần 8: Bảo mật mạng ngoại vi
