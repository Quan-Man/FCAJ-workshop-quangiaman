---
title: "Các bài blogs đã đăng"
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### [Blog 1 - TẠI SAO AWS LAMBDA ĐÔI KHI PHẢN HỒI CHẬM? CHUYỆN “MỞ QUẦY” MANG TÊN COLD START](3.1-blog1/)

Tại sao cùng một yêu cầu tìm ví thất lạc, lần đầu phải chờ còn lần sau kết quả lại hiện ra gần như ngay lập tức? Qua câu chuyện mở quầy cà phê buổi sáng, mình giải thích sự khác nhau giữa Cold Start và Warm Start trong AWS Lambda. Bài viết hướng dẫn cách đọc `Init Duration` và `Duration` trong CloudWatch Logs, sau đó cân nhắc ba cách giảm độ trễ gồm tối ưu mã khởi tạo, Provisioned Concurrency và SnapStart.

### [Blog 2 - XỬ LÝ CÁC DỮ LIỆU TRONG HỆ THỐNG STREAMING VỚI APACHE FLINK TRÊN AWS](3.2-blog2/)

Một giao dịch phát sinh lúc 9 giờ 59 phút nhưng đến 10 giờ 01 phút hệ thống mới nhận được. Nếu báo cáo của khung giờ trước đã xuất, giao dịch này sẽ được tính vào đâu? Cùng theo dõi một sự kiện **từ Amazon Kinesis Data Streams qua Amazon Managed Service for Apache Flink đến Amazon S3**. Qua đó, giải thích cách Flink dùng thời điểm phát sinh để xếp sự kiện vào đúng khung giờ, dùng watermark để xác định lúc xuất kết quả và xử lý dữ liệu đến muộn. Bài viết cũng chỉ ra cách phân biệt bản tổng hợp ban đầu với bản đã hiệu chỉnh để tránh tính trùng.

### [Blog 3 - DỮ LIỆU ĐỊA LÝ THAY ĐỔI THEO THỜI GIAN: THIẾT KẾ KIẾN TRÚC QUẢN LÝ ĐỊA GIỚI VÀ VỊ TRÍ TRÊN AWS](3.3-blog3/)

Một cửa hàng vẫn ở đúng tọa độ cũ, nhưng tên tỉnh trong địa chỉ đã thay đổi. Khi xem lại doanh thu năm trước, làm sao để vừa giữ được số liệu theo địa giới lúc phát sinh giao dịch, vừa tổng hợp được theo bản đồ hiện tại? Cách lưu từng phiên bản địa giới cùng khoảng thời gian có hiệu lực bằng **SCD Type 2** thông qua ví dụ Hà Giang và Tuyên Quang. Sau đó, dùng Spatial Join để xác định một tọa độ thuộc địa giới nào tại thời điểm cần tra cứu. Bài viết phân tích vai trò của Apache Iceberg và Amazon Athena khi lập báo cáo lịch sử, cùng cách PostgreSQL và PostGIS phục vụ truy vấn vị trí của ứng dụng.