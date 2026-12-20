---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Viết hàm tra cứu sách có kiểm tra đầu vào và quyền đọc giới hạn.
- Tìm đúng lần gọi trong CloudWatch để phân biệt lỗi kiểm tra dữ liệu, lỗi quyền và thời gian khởi tạo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Xác định trách nhiệm của handler**<br>Tôi tách việc đọc event, kiểm tra dữ liệu và tra cứu sách thành ba bước. Hàm kiểm tra chỉ nhận dữ liệu đầu vào nên có thể chạy riêng mà không cần quyền truy cập AWS. Tôi dùng một ví dụ có khoảng trắng trong mã sách để quyết định trường nào được chuẩn hóa trước khi truy vấn. | 26/10/2026 | 26/10/2026 | [Hàm Lambda đầu tiên](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)<br>[Handler Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)<br>[Introduction to AWS Lambda](https://www.youtube.com/watch?v=eOBq__h4OJ4) (YouTube · Amazon Web Services) |
| Thứ Ba | **Thiết kế ca kiểm thử có đối chứng**<br>Tôi dùng một event hợp lệ làm mốc, sau đó thay đổi đúng một trường trong từng bản sao. Tôi thử số lượng bằng 0, chuỗi ký tự thay cho số và mã sách chỉ gồm khoảng trắng. Với mỗi ca bị từ chối, tôi kiểm tra thêm điều kiện hàm không gọi DynamoDB nếu chưa qua bước xác thực dữ liệu. | 27/10/2026 | 27/10/2026 | [Handler Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html)<br>[Hàm Lambda đầu tiên](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| Thứ Tư | **Giới hạn quyền của hàm đọc**<br>Vì handler chỉ tra cứu một cuốn theo khóa, tôi chọn `dynamodb:GetItem` trên ARN của bảng thử. Tôi so sánh quyền này với `PutItem` và `Scan` để phân biệt thao tác cần thiết cho chức năng hiện tại. Tên bảng được đưa vào biến môi trường để đổi môi trường kiểm thử mà không sửa phần xử lý. | 28/10/2026 | 28/10/2026 | [Quyền của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)<br>[Bảo mật IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Thứ Năm | **Tìm đúng lần gọi trong CloudWatch**<br>Tôi gắn mã yêu cầu vào dòng log ở đầu và cuối mỗi nhánh. Khi nhiều lần chạy có thời gian gần nhau, tôi tìm theo ID thay vì chọn dòng mới nhất. Tôi đọc thời gian xử lý, bộ nhớ sử dụng và trường `Init Duration` nếu xuất hiện, đồng thời tránh suy rộng hiệu năng từ một lần chạy. | 29/10/2026 | 29/10/2026 | [Đọc log Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)<br>[Vòng đời Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) |
| Thứ Sáu | **Khoanh vùng nguyên nhân lỗi**<br>Tôi lập một tình huống hàm nhận dữ liệu đúng nhưng thiếu quyền đọc. Trình tự kiểm tra bắt đầu từ role gắn với hàm, tiếp đến action, tên bảng, Region và ARN. Tôi lưu bộ event cùng mã nguồn để có thể dựng lại bài thử ở tuần API mà không cần giữ tài nguyên chạy liên tục. | 30/10/2026 | 30/10/2026 | [Đọc log Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html)<br>[Quyền của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |

### Kết quả đạt được tuần 5:

- Tôi lưu bộ event mẫu cùng cách tra log bằng request ID. Bộ mẫu cho phép chạy lại cùng một đầu vào sau mỗi lần sửa handler.
- Tôi tách lỗi kiểm tra dữ liệu khỏi lỗi IAM. Với lỗi quyền, tôi đối chiếu action và ARN của tài nguyên trong thông báo lỗi với policy đang gắn cho hàm.

**Hành vi cần kiểm tra của hàm**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Mã sách rỗng | Dừng ở bước kiểm tra đầu vào trước khi gọi bảng dữ liệu. |
| Không tìm thấy sách | Truy vấn hợp lệ nhưng thiếu item. Trả thông báo nghiệp vụ riêng. |
| Thiếu quyền GetItem | Tra log của đúng lần gọi và rà soát role. Tránh trả ARN hay stack trace cho người dùng. |
