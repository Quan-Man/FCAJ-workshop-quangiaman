---
title: "Thiết lập Amazon API Gateway"
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

Trong LostLink, khi một thành viên mở danh sách đồ tìm thấy, giao diện gửi `GET /reports?type=FOUND`. Amazon API Gateway chọn route `GET /reports`, kiểm tra token do Amazon Cognito cấp và chuyển yêu cầu đến hàm Lambda truy vấn danh sách bài đăng. Khi thành viên đăng một bài mới, cùng đường dẫn `/reports` với phương thức `POST` sẽ gọi hàm Lambda tạo bài báo mất đồ hoặc nhặt được đồ. Bài thực hành bắt đầu bằng việc cấu hình hai route này, sau đó áp dụng cho các chức năng còn lại.

### Chuẩn bị

| Thành phần | Thông tin cần có |
| --- | --- |
| AWS Console | Region của backend và HTTP API nhóm đang dùng. Hồ sơ lab cũ ghi Sydney (`ap-southeast-2`) |
| AWS Lambda | Trong **Lambda → Functions**, tìm hàm truy vấn bài đăng để thử chức năng xem danh sách. Khi cấu hình các chức năng còn lại, đối chiếu tên hàm với bảng ở mục 5.7.1 |
| Amazon Cognito | User Pool, App Client của frontend và một tài khoản thử có thể đăng nhập để lấy access token |
| Frontend | Origin thực tế trên thanh địa chỉ của ứng dụng Amplify hoặc dòng **Local** của Vite. Có thể thử HTTP API bằng Postman trước khi chạy React |

### Nội dung thực hành

1. [Tạo và cấu hình API Gateway](5.7.1-api-gateway/) — xác định HTTP API, gắn route vào Lambda, chọn stage và lấy Invoke URL. Phần cuối hướng dẫn xử lý kết nối WebSocket nếu nhóm triển khai thông báo kết quả đối sánh theo thời gian thực.
2. [Cấu hình xác thực và CORS](5.7.2-authentication-cors/) — gắn Cognito JWT authorizer, cho phép origin của frontend và kiểm tra từ Postman lẫn trình duyệt.

### Kết quả cần ghi nhận

Hoàn thành phần HTTP khi cùng một route trả `401` lúc thiếu token, trả dữ liệu đúng định dạng với tài khoản hợp lệ và đọc được phản hồi từ origin của frontend. Lưu ảnh cấu hình route, stage, authorizer và kết quả gọi API theo hướng dẫn ở hai trang con. Với WebSocket, chỉ ghi kết quả kết nối và nhận sự kiện sau khi đã kiểm thử luồng này.
