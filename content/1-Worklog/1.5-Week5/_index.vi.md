---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " 1.5. "
---

### Mục tiêu tuần 5

- Viết hàm tra cứu sách có kiểm tra đầu vào và quyền đọc giới hạn.
- Tìm đúng lần gọi trong CloudWatch để phân biệt lỗi kiểm tra dữ liệu, lỗi quyền và thời gian khởi tạo.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Xác định trách nhiệm của handler | 02/11/2026 | 02/11/2026 | [Hàm Lambda đầu tiên](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) · [Handler Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) · [Introduction to AWS Lambda](https://www.youtube.com/watch?v=eOBq__h4OJ4) (YouTube · Amazon Web Services) |
| Thứ Ba | Thiết kế ca kiểm thử có đối chứng | 03/11/2026 | 03/11/2026 | [Handler Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) · [Hàm Lambda đầu tiên](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| Thứ Tư | Giới hạn quyền của hàm đọc | 04/11/2026 | 04/11/2026 | [Quyền của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) · [Bảo mật IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Thứ Năm | Tìm đúng lần gọi trong CloudWatch | 05/11/2026 | 05/11/2026 | [Đọc log Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) · [Vòng đời Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) |
| Thứ Sáu | Khoanh vùng nguyên nhân lỗi | 06/11/2026 | 06/11/2026 | [Đọc log Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) · [Quyền của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |

#### Thứ Hai · 02/11 · Xác định trách nhiệm của handler

Tôi tách việc đọc event, kiểm tra dữ liệu và tra cứu sách thành ba bước. Hàm kiểm tra chỉ nhận dữ liệu đầu vào nên có thể chạy riêng mà không cần quyền truy cập AWS. Tôi dùng một ví dụ có khoảng trắng trong mã sách để quyết định trường nào được chuẩn hóa trước khi truy vấn.

#### Thứ Ba · 03/11 · Thiết kế ca kiểm thử có đối chứng

Tôi dùng một event hợp lệ làm mốc, sau đó thay đổi đúng một trường trong từng bản sao. Tôi thử số lượng bằng 0, chuỗi ký tự thay cho số và mã sách chỉ gồm khoảng trắng. Với mỗi ca bị từ chối, tôi kiểm tra thêm điều kiện hàm không gọi DynamoDB nếu chưa qua bước xác thực dữ liệu.

#### Thứ Tư · 04/11 · Giới hạn quyền của hàm đọc

Vì handler chỉ tra cứu một cuốn theo khóa, tôi chọn `dynamodb:GetItem` trên ARN của bảng thử. Tôi so sánh quyền này với `PutItem` và `Scan` để phân biệt thao tác cần thiết cho chức năng hiện tại. Tên bảng được đưa vào biến môi trường để đổi môi trường kiểm thử mà không sửa phần xử lý.

#### Thứ Năm · 05/11 · Tìm đúng lần gọi trong CloudWatch

Tôi gắn mã yêu cầu vào dòng log ở đầu và cuối mỗi nhánh. Khi nhiều lần chạy có thời gian gần nhau, tôi tìm theo ID thay vì chọn dòng mới nhất. Tôi đọc thời gian xử lý, bộ nhớ sử dụng và trường `Init Duration` nếu xuất hiện, đồng thời tránh suy rộng hiệu năng từ một lần chạy.

#### Thứ Sáu · 06/11 · Khoanh vùng nguyên nhân lỗi

Tôi lập một tình huống hàm nhận dữ liệu đúng nhưng thiếu quyền đọc. Trình tự kiểm tra bắt đầu từ role gắn với hàm, tiếp đến action, tên bảng, Region và ARN. Tôi lưu bộ event cùng mã nguồn để có thể dựng lại bài thử ở tuần API mà không cần giữ tài nguyên chạy liên tục.

### Kết quả đạt được tuần 5

- Tôi lưu bộ event mẫu cùng cách tra log bằng request ID. Bộ mẫu cho phép chạy lại cùng một đầu vào sau mỗi lần sửa handler.
- Tôi tách lỗi kiểm tra dữ liệu khỏi lỗi IAM. Với lỗi quyền, tôi đối chiếu action và ARN của tài nguyên trong thông báo lỗi với policy đang gắn cho hàm.
- Khi so sánh hai lần gọi cùng một hàm, tôi đối chiếu mã yêu cầu, thời gian xử lý và thời gian khởi tạo nếu có. Tôi chỉ thay đổi một yếu tố trong mỗi lần thử để tránh nhầm ảnh hưởng của dữ liệu đầu vào với thời gian chuẩn bị môi trường.

**Hành vi cần kiểm tra của hàm**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Mã sách rỗng | Dừng ở bước kiểm tra đầu vào trước khi gọi bảng dữ liệu. |
| Không tìm thấy sách | Truy vấn hợp lệ nhưng thiếu item. Trả thông báo nghiệp vụ riêng. |
| Thiếu quyền GetItem | Tra log của đúng lần gọi và rà soát role. Tránh trả ARN hay stack trace cho người dùng. |
