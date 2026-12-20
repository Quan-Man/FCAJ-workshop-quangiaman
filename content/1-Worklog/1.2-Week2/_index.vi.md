---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Tự vẽ được đường kết nối từ máy cá nhân đến EC2.
- Giải thích vai trò của subnet, route table, địa chỉ IP và security group bằng cách kiểm tra từng nguyên nhân khi SSH thất bại.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Chia dải địa chỉ cho hai subnet**<br>Tôi dùng VPC mẫu `10.0.0.0/16`, đặt hai subnet `10.0.1.0/24` và `10.0.2.0/24` ở hai Availability Zone. Tôi thử đặt một địa chỉ máy chủ vào từng dải rồi kiểm tra địa chỉ đó có nằm trong subnet dự kiến hay không. Bài tập giúp tôi nhận ra lỗi trùng dải ngay trên bản vẽ, trước khi tạo tài nguyên. | 05/10/2026 | 05/10/2026 | [Khái niệm VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)<br>[AWS VPC Beginner to Pro](https://www.youtube.com/watch?v=g2JOHLHh4rI) (YouTube · freeCodeCamp.org) |
| Thứ Ba | **Theo dấu một gói tin**<br>Tôi xét hai địa chỉ đích, một địa chỉ trong VPC và một địa chỉ ngoài Internet. Với mỗi đích, tôi xem bảng định tuyến thực sự gắn với subnet rồi chọn tuyến khớp cụ thể nhất. Tôi đánh dấu riêng trường hợp có tuyến đến Internet Gateway nhưng máy chưa có IPv4 công cộng để hiểu vì sao một tuyến hợp lệ vẫn chưa đủ cho kết nối trực tiếp từ ngoài vào. | 06/10/2026 | 06/10/2026 | [Bảng định tuyến](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)<br>[Khái niệm VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Thứ Tư | **Xác định đúng nguồn SSH**<br>Tôi so sánh địa chỉ riêng trên máy Windows với IP công cộng mà kết nối đi ra Internet sử dụng. Trong quy tắc inbound, tôi dùng TCP 22 với dải `/32` tương ứng cho IPv4. Tôi ghi lại cách kiểm tra khi chuyển từ Wi-Fi sang mạng khác để tránh mở cổng cho mọi địa chỉ chỉ vì một lần kết nối thất bại. | 07/10/2026 | 07/10/2026 | [Security group](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Thứ Năm | **Kết nối và xác định máy đích**<br>Tôi ghi lại AMI, tên người dùng mặc định và tên cặp khóa khi tạo máy Linux. Sau khi máy sẵn sàng, tôi đối chiếu IP công cộng trong lệnh SSH với thông tin của instance. Khi vào được phiên làm việc, hai lệnh `hostname` và `whoami` giúp kiểm tra máy đích và tài khoản đang sử dụng. | 08/10/2026 | 08/10/2026 | [Thực hành EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)<br>[Security group](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Thứ Sáu | **Phân loại lỗi và kết thúc lab**<br>Tôi thử kết nối mới sau khi thay đổi một quy tắc nguồn, giữ nguyên các biến khác để dễ so sánh. Tôi tách trường hợp không nhận được phản hồi khỏi trường hợp máy đã trả lời nhưng từ chối khóa. Khi kết thúc, tôi kiểm tra trạng thái máy, các volume EBS còn giữ lại và địa chỉ Elastic IP nếu từng cấp riêng. | 09/10/2026 | 09/10/2026 | [Thực hành EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)<br>[Bảng định tuyến](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |

### Kết quả đạt được tuần 2:

- Tôi lập sơ đồ đường đi của gói tin và bảng kiểm gồm địa chỉ đích, route, security group, tên người dùng và khóa SSH.
- Khi SSH hết thời gian chờ, tôi kiểm tra đường mạng trước. Nếu máy trả về `Permission denied (publickey)`, tôi kiểm tra tên đăng nhập và cặp khóa.

**Chẩn đoán kết nối theo dấu hiệu**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Không có phản hồi | Kiểm tra instance, IP đích, route, nguồn được phép trên cổng 22 và mạng đang dùng. |
| Máy trả lời nhưng từ chối khóa | Đối chiếu người dùng theo AMI, tệp khóa và quyền đọc tệp trên máy cá nhân. |
| Chỉ lỗi sau khi chuyển mạng | So sánh IP công cộng mới với quy tắc nguồn trước khi thay đổi cấu hình. |
