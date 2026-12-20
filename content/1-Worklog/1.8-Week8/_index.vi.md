---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Kết hợp tự học kiến trúc serverless với việc phân tích đồ án LostLink.
- Cuối tuần, tôi cần chốt luồng xử lý, ranh giới trách nhiệm, mô hình lưu trữ và thứ tự triển khai để bắt đầu viết backend từ tuần 9.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Tìm hiểu vấn đề LostLink cần giải quyết**<br>Sau khi đọc phần tổng quan về kiến trúc serverless và cách Amplify Hosting phục vụ ứng dụng web, tôi thử mô tả một tình huống quen thuộc trong trường học. A nhặt được ví ở thư viện và muốn tìm người đánh rơi. B muốn nhận lại ví nhưng cần cung cấp một chi tiết mà chỉ chủ sở hữu biết. Tôi chia dữ liệu thành phần có thể công khai trên bài, thông tin do người yêu cầu cung cấp và dữ liệu xác nhận bàn giao. Cách chia này ảnh hưởng trực tiếp tới quyền đọc của API.<br>*Đầu ra* — Bản mô tả nhu cầu | 16/11/2026 | 16/11/2026 | [Kiến trúc serverless](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)<br>[Triển khai với Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) |
| Thứ Ba | **So sánh hai cách vận hành backend**<br>Tôi so sánh một dịch vụ chạy thường trực trên EC2 với HTTP API gọi Lambda theo từng yêu cầu. Với phạm vi thử nghiệm của một cộng đồng nhỏ, tôi chọn cách thứ hai để giảm phần việc quản trị máy chủ. Tôi ghi lại các điểm cần theo dõi gồm độ trễ khởi tạo, giới hạn thời gian xử lý và lỗi khi tích hợp các dịch vụ. Tôi không đưa ra dự báo chi phí khi chưa có số lượt dùng.<br>*Đầu ra* — So sánh phương án | 17/11/2026 | 17/11/2026 | [Kiến trúc serverless](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)<br>[Best practices for serverless developers · SVS401](https://www.youtube.com/watch?v=5wokwEtddtc) (YouTube · AWS Events) |
| Thứ Tư | **Chuyển màn hình thành truy vấn**<br>Tôi đọc tài liệu về mô hình dữ liệu DynamoDB rồi lập danh sách câu hỏi theo vai trò. Người xem cần tin đang mở, người đăng cần các bài của mình, chủ bài cần danh sách yêu cầu và người gửi cần xem lại yêu cầu đã tạo. Tôi xác định bốn đường truy vấn cho những màn hình đó. Khi đã biết mã bàn giao, một lượt đọc theo khóa chính là đủ cho màn hình chi tiết.<br>*Đầu ra* — Bảng truy vấn | 18/11/2026 | 18/11/2026 | [Mô hình dữ liệu](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html)<br>[Chỉ mục GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[Giao dịch DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Thứ Năm | **Thống nhất ranh giới giữa API và tệp ảnh**<br>Tôi tìm hiểu cơ chế ký URL và cách S3 ngăn ghi đè bằng điều kiện. Từ đó, tôi tách thao tác tạo bài khỏi quá trình gửi ảnh. API trả mã bài để người dùng tiếp tục nếu mạng gián đoạn. Lambda xác minh chủ bài trước khi ký URL, S3 nhận dữ liệu nhị phân và bước xác nhận mới cập nhật liên kết ảnh trong cơ sở dữ liệu. Tôi bổ sung tình huống người dùng đóng tab ngay sau khi upload để làm rõ cách xử lý ảnh chưa gắn.<br>*Đầu ra* — Luồng API ảnh | 19/11/2026 | 19/11/2026 | [URL ký sẵn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)<br>[Chống ghi đè](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| Thứ Sáu | **Chốt kiến trúc và thứ tự triển khai**<br>Tôi chốt sơ đồ cho phạm vi backend và database, ghi rõ dữ liệu nào được ghi ở mỗi bước, dịch vụ nào chịu trách nhiệm và cách phía giao diện nhận lỗi. Tôi sắp xếp tiến độ theo các phụ thuộc. Cần bảng trước khi ghi bài, cần bucket trước khi ký URL và cần bài do người dùng thật tạo trước khi kiểm tra quyền thêm ảnh.<br>*Đầu ra* — Sơ đồ kiến trúc đã chốt | 20/11/2026 | 20/11/2026 | [Kiến trúc serverless](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |

### Kết quả đạt được tuần 8:

- Tôi chốt bốn đầu việc của cá nhân theo thứ tự BE01 cho bảng và chỉ mục, BE02 cho lưu trữ, BE03 cho tạo bài và BE04 cho ảnh. Hai luồng gửi yêu cầu và bàn giao được mô hình hóa bằng dữ liệu mẫu để kiểm tra thiết kế khóa.
- Quyết định có ảnh hưởng nhiều nhất là tách luồng gửi dữ liệu nhỏ khỏi luồng truyền tệp. Việc này cho phép người dùng thử tải ảnh lại với cùng mã bài, nhưng backend phải có bước xác nhận và phương án xử lý tệp bỏ dở.

**Quyết định kiến trúc ngày 20/11/2026**

| Thành phần | Quyết định |
| --- | --- |
| Giao diện và đăng nhập | React trên Amplify Hosting và Cognito User Pool. Tôi thống nhất cách nhận access token và origin cần hỗ trợ với phía giao diện. |
| Tiếp nhận yêu cầu | API Gateway HTTP API xác thực JWT. Lambda Python kiểm tra nghiệp vụ, quyền đối với bản ghi và dữ liệu đầu vào. |
| Lưu trữ nghiệp vụ | DynamoDB gồm Reports, Claims, Matches và bốn GSI. Dữ liệu yêu cầu nhận đồ được tách khỏi nội dung bài. |
| Lưu ảnh và theo dõi lỗi | Ảnh nằm trong S3 riêng tư. DynamoDB giữ key đã xác nhận. CloudWatch ghi thông tin chẩn đoán theo request ID. |
