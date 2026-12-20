---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Bảo vệ API mượn sách đã xây dựng ở tuần 6.
- Tôi tập trung vào cách xác thực người dùng, phân biệt các loại token và kiểm tra quyền sở hữu dữ liệu ở cấp bản ghi.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Tách tài khoản và phiên đăng nhập**<br>Tôi tiếp tục với ứng dụng mượn sách của tuần trước. Tôi tạo sơ đồ gồm người dùng, ứng dụng web, User Pool và API. Khi độc giả đăng xuất trên máy dùng chung, tôi cần biết thành phần nào giữ phiên đăng nhập và API nhận diện người gửi bằng thông tin nào. Tôi lập danh sách các bước từ tạo tài khoản đến gửi yêu cầu đầu tiên. | 09/11/2026 | 09/11/2026 | [User Pool](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)<br>[Secure AWS API Gateway with Amazon Cognito](https://www.youtube.com/watch?v=cTF9nHk29EU) (YouTube · AWS with Jaymit) |
| Thứ Ba | **Đọc đúng loại token**<br>Tôi lập bảng so sánh access token và ID token từ cùng một lần đăng nhập bằng dữ liệu đã che. Tôi ghi mục đích của từng loại và các trường cần đối chiếu như `token_use`, `iss`, `exp`, `client_id` hoặc `aud`. Trong ghi chú, tôi chỉ giữ tên trường và ví dụ giả để có thể chia sẻ an toàn. | 10/11/2026 | 10/11/2026 | [Access token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html)<br>[ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) |
| Thứ Tư | **Kiểm tra yêu cầu tại API Gateway**<br>Tôi đặt JWT authorizer trên route xem lịch sử mượn, cấu hình issuer theo User Pool và audience phù hợp với app client. Tôi xem cách Gateway kiểm tra token trước khi gọi Lambda. Với route yêu cầu access token, tôi bổ sung kiểm tra mục đích token trong handler và ghi rõ scope cần có nếu route áp dụng scope. | 11/11/2026 | 11/11/2026 | [Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)<br>[Kiểm tra JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) |
| Thứ Năm | **Ngăn đọc lịch sử của người khác**<br>Tôi dùng hai độc giả A và B. Với route xem lịch sử của chính mình, hàm lấy mã người đọc từ `sub` đã xác thực. Với route đọc một lượt mượn cụ thể, hàm còn phải xác minh quyền đối với bản ghi. Tôi ghi kết quả mong đợi khi B thay tham số đường dẫn bằng mã lượt mượn của A. | 12/11/2026 | 12/11/2026 | [Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)<br>[Access token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) |
| Thứ Sáu | **Phân biệt lỗi đăng nhập và phân quyền**<br>Tôi lập bộ ca thiếu token, token hết hạn, token hợp lệ nhưng yêu cầu sai tài nguyên và trường hợp hợp lệ đầy đủ. Với từng ca, tôi xác định lớp nào phải dừng xử lý và liệu Lambda có được gọi hay không. Sơ đồ này giúp tránh cấp thêm quyền IAM cho hàm khi nguyên nhân nằm ở token gửi lên. | 13/11/2026 | 13/11/2026 | [Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)<br>[Kiểm tra JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) |

### Kết quả đạt được tuần 7:

- Tôi hoàn thiện bảng phân biệt lỗi theo nơi phát sinh và một bộ ca kiểm thử dùng hai tài khoản giả lập. Mỗi ca ghi rõ người gọi, tài nguyên đích, quyết định cho phép hoặc từ chối và dữ liệu được phép trả về.
- Giải mã JWT chỉ giúp đọc nội dung. Để tin vào danh tính trong token, tôi cần kiểm tra chữ ký và các điều kiện xác thực. Sau đó, nghiệp vụ vẫn phải kiểm tra người dùng được phép làm gì với bản ghi.

**Các trường hợp cần phân biệt trên route được bảo vệ**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Thiếu token hoặc hết hạn | Mong đợi 401 từ Gateway trước khi vào handler. |
| B đọc lượt mượn riêng của A | Theo quy ước của bài tập, trả 403 sau khi xác minh danh tính và kiểm tra quyền. |
| A đọc lịch sử của A | Trả 200 và giới hạn kết quả theo định danh của A. |
