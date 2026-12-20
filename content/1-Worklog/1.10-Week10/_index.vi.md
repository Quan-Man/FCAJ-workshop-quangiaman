---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Chuẩn bị nơi lưu ảnh bài đăng, kiểm tra quyền tải lên và đọc lại, đồng thời thống nhất cách backend sinh object key.
- Phạm vi tuần này là hạ tầng lưu trữ và quy tắc truy cập cho API ảnh.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Xác định phạm vi lưu ảnh**<br>Tôi kiểm tra bucket dev cùng Region với backend và sử dụng tiền tố dành cho ảnh bài đăng. Tôi ghi cấu hình chủ sở hữu object, bốn tùy chọn chặn truy cập công khai và mã hóa mặc định. Tôi dành đường dẫn này cho ảnh minh họa có thể chia sẻ trong cộng đồng. Bằng chứng dùng để xét yêu cầu nhận đồ cần một chính sách đọc riêng.<br>*Đầu ra* — Cấu hình bucket | 30/11/2026 | 30/11/2026 | BE02 · Amazon S3<br>[Chặn truy cập công khai](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Thứ Ba | **Kiểm tra ảnh mẫu R001**<br>Tôi chọn ảnh đồ vật không lộ giấy tờ cá nhân, ghi kích thước theo byte và tên tệp gốc. Trong key thử nghiệm, mỗi đoạn thể hiện chủ bài, bài và ảnh. Tôi đối chiếu object sau khi tải lên với ảnh nguồn rồi ghi rõ `demo-A` chỉ là mã thử. Ở luồng thật, backend sẽ dựng key từ danh tính đã xác thực.<br>*Đầu ra* — Thông tin object | 01/12/2026 | 01/12/2026 | BE02 · Amazon S3<br>[Thực hành S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |
| Thứ Tư | **So sánh ba cách đọc cùng một ảnh**<br>Tôi lập bảng thử cho Console có quyền, URL trực tiếp không ký và URL ký tạm thời. Cả ba phải cùng trỏ về một key để kết quả có thể so sánh. Khi thử ẩn danh, tôi dùng cửa sổ riêng tư và kiểm tra chuỗi URL. Tôi che tham số chữ ký trước khi đưa phản hồi vào báo cáo.<br>*Đầu ra* — Bảng quyền đọc | 02/12/2026 | 02/12/2026 | BE02 · Amazon S3<br>[URL ký sẵn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Thứ Năm | **Chuẩn bị cấu hình để trình duyệt gửi ảnh**<br>Tôi lấy origin dự kiến từ nhóm giao diện và đối chiếu cả giao thức, tên máy và cổng. Tên miền API nhận JWT, còn yêu cầu gửi ảnh đi thẳng đến S3 theo chữ ký. Tôi lập hai danh sách phương thức và header tương ứng. Nhờ tách hai đích đến, tôi có thể tra đúng cấu hình khi trình duyệt chặn một bước trong quy trình.<br>*Đầu ra* — Cấu hình CORS | 03/12/2026 | 03/12/2026 | BE02 · Amazon S3<br>[CORS trên S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) |
| Thứ Sáu | **Xác định cách đối soát tệp bỏ dở**<br>Tôi mô tả tình huống upload thành công nhưng người dùng mất mạng trước khi xác nhận. Object có thể tồn tại trong bucket mà chưa có mặt trong `imageKeys`. Khi dọn dữ liệu thử, tôi đối chiếu đúng bài, thời điểm tải và trạng thái xử lý trước khi xóa. Một ảnh vừa đến S3 có thể vẫn đang chờ xác nhận.<br>*Đầu ra* — Quy tắc đối soát | 04/12/2026 | 04/12/2026 | BE02 · Amazon S3<br>[Phiên bản object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) |

### Kết quả đạt được tuần 10:

- Tôi tổng hợp quy tắc đặt tên, vị trí lưu key, các thông số CORS và tiêu chí xác định ảnh chưa gắn. Thông tin cung cấp cho BE04 gồm tên bucket, Region và quy tắc phân quyền theo chủ bài.
- Tôi dùng tên miền của yêu cầu bị lỗi để lựa chọn nơi kiểm tra. Với yêu cầu gửi đến S3, tôi xem chữ ký và các header. Với yêu cầu gửi đến Gateway, tôi xem route, JWT và quyền nghiệp vụ.

**Cấu hình và quy tắc bàn giao cho BE04**

| Hạng mục | Kết quả mong đợi |
| --- | --- |
| Bucket dev | Bucket owner enforced, Block Public Access bật, mã hóa mặc định SSE-S3 theo thiết kế. |
| Key thử nghiệm | `reports/demo-A/R001/vi-demo.jpg` chỉ dùng để kiểm tra lưu trữ. |
| Key do backend tạo | `reports/{ownerId}/{reportId}/{imageId}` được dựng sau khi kiểm tra quyền. |
| CORS trên S3 | Đúng origin của ứng dụng, PUT và GET, cho phép `Content-Type` và `If-None-Match`. |
| CORS trên HTTP API | Đúng origin, POST và GET, cho phép `Authorization` và `Content-Type`. |
