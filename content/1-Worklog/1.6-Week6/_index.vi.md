---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " 1.6. "
---

### Mục tiêu tuần 6

- Kết nối API Gateway, Lambda và DynamoDB thành dịch vụ quản lý sách mẫu.
- Theo dõi cùng yêu cầu qua các lớp để xác định lỗi bắt đầu ở trình duyệt, route, handler hay bảng dữ liệu.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Phân biệt đường dẫn và dữ liệu | 09/11/2026 | 09/11/2026 | [Thực hành HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/getting-started.html) · [Use Amazon API Gateway with AWS Lambda](https://www.youtube.com/watch?v=aH6S_UKxJ-M) (YouTube · Digital Cloud Training) |
| Thứ Ba | Đọc sự kiện HTTP API phiên bản 2.0 | 10/11/2026 | 10/11/2026 | [Tích hợp Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) · [Handler Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) |
| Thứ Tư | Kiểm tra tác động sau mỗi lệnh ghi | 11/11/2026 | 11/11/2026 | [Thực hành API CRUD](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html) · [Ghi có điều kiện](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Năm | Kiểm tra cùng yêu cầu trên hai máy khách | 12/11/2026 | 12/11/2026 | [CORS cho HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) · [Tích hợp Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) |
| Thứ Sáu | Đóng gói bộ kiểm thử có thể chạy lại | 13/11/2026 | 13/11/2026 | [Thực hành API CRUD](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html) · [Đọc log Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

#### Thứ Hai · 09/11 · Phân biệt đường dẫn và dữ liệu

Tôi so sánh hai yêu cầu `GET /books/B01` và `GET /book/B01`. Đường dẫn thứ hai giúp kiểm tra trường hợp API Gateway không khớp route. Tiếp đó, tôi gửi một mã sách chưa tồn tại đến đúng route để thấy hai phản hồi 404 có thể đến từ hai nơi khác nhau.

#### Thứ Ba · 10/11 · Đọc sự kiện HTTP API phiên bản 2.0

Tôi đánh dấu vị trí của phương thức, path, tham số và nội dung JSON trong event. Với yêu cầu có body, tôi kiểm tra dữ liệu có cần giải mã trước khi phân tích JSON hay không. Tôi thống nhất cấu trúc lỗi để phía gọi có thể hiển thị thông báo mà không nhận chi tiết ngoại lệ nội bộ.

#### Thứ Tư · 11/11 · Kiểm tra tác động sau mỗi lệnh ghi

Tôi làm một vòng tạo, đọc, cập nhật rồi xóa với cùng một mã sách. Sau khi sửa, tôi so sánh những trường phải đổi và những trường phải giữ nguyên. Sau khi xóa, tôi đọc lại bằng khóa gốc để phân biệt thao tác xóa thành công với trường hợp chỉ mất dòng trên giao diện kiểm thử.

#### Thứ Năm · 12/11 · Kiểm tra cùng yêu cầu trên hai máy khách

Tôi gửi cùng payload bằng Postman và trình duyệt rồi so sánh phương thức, header và URL. Nếu trình duyệt chỉ gửi OPTIONS, tôi xem origin và các header được cho phép trước. Nếu đã có yêu cầu chính, tôi chuyển sang kiểm tra phản hồi tích hợp và log của hàm.

#### Thứ Sáu · 13/11 · Đóng gói bộ kiểm thử có thể chạy lại

Tôi tách địa chỉ API và mã sách thành biến môi trường trong Postman. Nhóm ca hợp lệ dùng mã mới để tránh phụ thuộc vào dữ liệu hôm trước. Nhóm ca lỗi kiểm tra cả mã HTTP và tình trạng bản ghi sau khi gửi. Trước khi lưu bộ yêu cầu, tôi bỏ thông tin xác thực và địa chỉ nội bộ không cần chia sẻ.

### Kết quả đạt được tuần 6

- Tôi xây dựng một bộ yêu cầu Postman và sơ đồ từ route đến handler rồi đến bảng dữ liệu. Mỗi ca kiểm thử có đầu vào và phản hồi mong đợi.
- Khi Postman gọi được API nhưng trình duyệt báo lỗi, tôi kiểm tra preflight và header CORS trước khi sửa logic ghi dữ liệu.
- Tôi bổ sung bước đọc lại sau khi tạo sách. Với một mã hợp lệ, nội dung trả về khi đọc phải khớp dữ liệu đã gửi. Với một yêu cầu bị từ chối, tôi kiểm tra cả phản hồi và trạng thái bảng để phát hiện trường hợp dữ liệu vẫn bị ghi.

**Bộ kiểm thử API quản lý sách**

| Tình huống | Cách kiểm tra |
| --- | --- |
| `GET /books/B01` | Với B01 đã tồn tại, mong đợi 200 và đúng mã trong JSON. |
| `GET /books/UNKNOWN` | Mong đợi 404 do hàm trả về sau khi tra cứu. |
| `POST /books` thiếu mã | Mong đợi 400 và bảng giữ nguyên số bản ghi trong bộ thử. |
