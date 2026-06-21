# BÀI 4 - PHÂN TÍCH: ĐÁNH GIÁ CHIẾN LƯỢC XÁC THỰC TRONG HỆ THỐNG BLOCKCHAIN EXPLORER

## Phần 1 - Phân tích logic

### 1. Session-based Authentication

#### Ưu điểm

**1. Dễ triển khai và quản lý**

- Được hỗ trợ sẵn trong nhiều framework.
- Dễ kiểm soát phiên đăng nhập và đăng xuất.

**2. Thu hồi quyền truy cập dễ dàng**

- Chỉ cần xóa Session trên Server.
- Người dùng sẽ bị đăng xuất ngay lập tức.

#### Nhược điểm

**1. Khả năng mở rộng thấp**

- Session phải được lưu trên Server.
- Khi có hàng triệu người dùng, bộ nhớ và tài nguyên máy chủ tăng mạnh.

**2. Khó triển khai trong môi trường phân tán**

- Nhiều Server phải chia sẻ Session.
- Cần Redis hoặc Session Replication.
- Làm tăng độ phức tạp của hệ thống.

**3. Không tối ưu cho Mobile và API**

- Chủ yếu hoạt động dựa trên Cookie.
- Việc tích hợp giữa Web, Mobile và API trở nên phức tạp hơn.

---

### 2. JWT (JSON Web Token)

#### Ưu điểm

**1. Khả năng mở rộng cao**

- JWT là Stateless.
- Server không cần lưu trạng thái đăng nhập.
- Dễ dàng phục vụ hàng triệu người dùng.

**2. Phù hợp với Microservices**

- Các service có thể tự xác thực JWT.
- Không cần chia sẻ Session giữa các service.

**3. Hỗ trợ đa nền tảng**

- Hoạt động tốt trên:
  - Web
  - Mobile
  - REST API
  - Microservices

#### Nhược điểm

**1. Khó thu hồi Token**

- JWT vẫn có hiệu lực cho đến khi hết hạn.
- Cần cơ chế Blacklist hoặc Refresh Token để xử lý.

**2. Kích thước Token lớn hơn Session ID**

- Chứa nhiều thông tin người dùng.
- Làm tăng kích thước dữ liệu truyền tải.

**3. Triển khai phức tạp hơn**

- Cần xử lý:
  - Ký số (Signature)
  - Refresh Token
  - Hết hạn Token
  - Bảo mật Secret Key

---

### 3. Đề xuất giải pháp

Đối với hệ thống Blockchain Explorer, JWT là lựa chọn phù hợp hơn.

Lý do:

- Hệ thống phục vụ hàng triệu người dùng.
- Yêu cầu khả năng mở rộng cao.
- Hoạt động trên Web và Mobile.
- Tương thích tốt với kiến trúc Microservices.
- Giảm tải cho Server do không cần lưu Session.

Do đó, JWT đáp ứng tốt hơn các yêu cầu về Scalability, Cross-device và Distributed Services so với Session-based Authentication.

---

## Phần 2 - Báo cáo

### Báo cáo đánh giá chiến lược xác thực cho Blockchain Explorer

Blockchain Explorer là hệ thống có quy mô lớn, phục vụ hàng triệu người dùng trên nhiều nền tảng khác nhau như Web, Mobile và các dịch vụ Microservices. Vì vậy, việc lựa chọn cơ chế xác thực phù hợp có ảnh hưởng trực tiếp đến hiệu suất và khả năng mở rộng của toàn bộ hệ thống.

Session-based Authentication là phương pháp xác thực truyền thống, trong đó trạng thái đăng nhập của người dùng được lưu trên máy chủ. Ưu điểm của phương pháp này là dễ triển khai và dễ thu hồi quyền truy cập bằng cách xóa Session trên Server. Tuy nhiên, Session-based Authentication có nhiều hạn chế trong môi trường phân tán. Khi số lượng người dùng tăng lên đến hàng triệu, việc lưu trữ Session tiêu tốn nhiều tài nguyên hệ thống. Ngoài ra, các máy chủ trong cụm phải chia sẻ Session thông qua Redis hoặc Session Replication, làm tăng độ phức tạp khi triển khai.

JWT (JSON Web Token) là cơ chế xác thực Stateless, trong đó toàn bộ thông tin xác thực được lưu trong Token và gửi kèm theo mỗi Request. Ưu điểm lớn nhất của JWT là khả năng mở rộng cao vì Server không cần lưu trạng thái người dùng. JWT cũng rất phù hợp với kiến trúc Microservices vì mỗi dịch vụ có thể tự xác thực Token mà không cần truy cập Session tập trung. Bên cạnh đó, JWT hoạt động hiệu quả trên nhiều nền tảng như Web, Mobile và API.

Tuy nhiên, JWT cũng tồn tại một số hạn chế. Việc thu hồi Token khó khăn hơn do Token vẫn hợp lệ cho đến khi hết hạn. Ngoài ra, hệ thống cần triển khai thêm Refresh Token hoặc Blacklist để tăng tính bảo mật. Quá trình triển khai JWT cũng phức tạp hơn Session-based Authentication do phải quản lý chữ ký số, thời gian hết hạn và khóa bí mật.

Từ các phân tích trên, tôi đề xuất sử dụng JWT cho Blockchain Explorer. Mặc dù việc triển khai phức tạp hơn, nhưng JWT đáp ứng tốt các yêu cầu về khả năng mở rộng, hỗ trợ đa nền tảng và tích hợp Microservices. Đây là lựa chọn phù hợp nhất cho một hệ thống có quy mô lớn và định hướng phát triển lâu dài.