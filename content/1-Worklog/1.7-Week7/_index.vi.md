---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " 1.7. "
---

### Mục tiêu tuần 7

- Bảo vệ API mượn sách đã xây dựng ở tuần 6.
- Tôi tập trung vào cách xác thực người dùng, phân biệt các loại token và kiểm tra quyền sở hữu dữ liệu ở cấp bản ghi.
- Kết hợp tự học kiến trúc serverless với việc phân tích đồ án LostLink.
- Cuối tuần, tôi cần chốt luồng xử lý, ranh giới trách nhiệm, mô hình lưu trữ và thứ tự triển khai để bắt đầu viết backend từ tuần 8.

### Các công việc cần triển khai trong tuần này

Tôi bắt đầu mỗi ngày bằng một bài thực hành về xác thực trên API mượn sách. Sau đó, tôi dùng bài học đó để phân tích một quyết định thiết kế của LostLink.

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Tách tài khoản và phiên đăng nhập · Tìm hiểu vấn đề LostLink cần giải quyết | 16/11/2026 | 16/11/2026 | [User Pool](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) · [Secure AWS API Gateway with Amazon Cognito](https://www.youtube.com/watch?v=cTF9nHk29EU) (YouTube · AWS with Jaymit) · [Kiến trúc serverless](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [Triển khai với Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html) |
| Thứ Ba | Đọc đúng loại token · So sánh hai cách vận hành backend | 17/11/2026 | 17/11/2026 | [Access token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) · [ID token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html) · [Kiến trúc serverless](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) · [Best practices for serverless developers · SVS401](https://www.youtube.com/watch?v=5wokwEtddtc) (YouTube · AWS Events) |
| Thứ Tư | Kiểm tra yêu cầu tại API Gateway · Chuyển màn hình thành truy vấn | 18/11/2026 | 18/11/2026 | [Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Kiểm tra JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [Mô hình dữ liệu](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html) · [Chỉ mục GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) · [Giao dịch DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Thứ Năm | Ngăn đọc lịch sử của người khác · Thống nhất ranh giới giữa API và tệp ảnh | 19/11/2026 | 19/11/2026 | [Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Access token](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html) · [URL ký sẵn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [Chống ghi đè](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| Thứ Sáu | Phân biệt lỗi đăng nhập và phân quyền · Chốt kiến trúc và thứ tự triển khai | 20/11/2026 | 20/11/2026 | [Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Kiểm tra JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html) · [Kiến trúc serverless](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) |

#### Thứ Hai · Tìm hiểu vấn đề LostLink cần giải quyết

**Tự học · Tách tài khoản và phiên đăng nhập**

Tôi tiếp tục với ứng dụng mượn sách của tuần trước. Tôi tạo sơ đồ gồm người dùng, ứng dụng web, User Pool và API. Khi độc giả đăng xuất trên máy dùng chung, tôi cần biết thành phần nào giữ phiên đăng nhập và API nhận diện người gửi bằng thông tin nào. Tôi lập danh sách các bước từ tạo tài khoản đến gửi yêu cầu đầu tiên.

**Áp dụng vào LostLink**

Sau khi đọc phần tổng quan về kiến trúc serverless và cách Amplify Hosting phục vụ ứng dụng web, tôi thử mô tả một tình huống quen thuộc trong trường học. A nhặt được ví ở thư viện và muốn tìm người đánh rơi. B muốn nhận lại ví nhưng cần cung cấp một chi tiết mà chỉ chủ sở hữu biết. Tôi chia dữ liệu thành phần có thể công khai trên bài, thông tin do người yêu cầu cung cấp và dữ liệu xác nhận bàn giao. Cách chia này ảnh hưởng trực tiếp tới quyền đọc của API.

*Đầu ra* — Bản mô tả nhu cầu

#### Thứ Ba · So sánh hai cách vận hành backend

**Tự học · Đọc đúng loại token**

Tôi lập bảng so sánh access token và ID token từ cùng một lần đăng nhập bằng dữ liệu đã che. Tôi ghi mục đích của từng loại và các trường cần đối chiếu như `token_use`, `iss`, `exp`, `client_id` hoặc `aud`. Trong ghi chú, tôi chỉ giữ tên trường và ví dụ giả để có thể chia sẻ an toàn.

**Áp dụng vào LostLink**

Tôi so sánh một dịch vụ chạy thường trực trên EC2 với HTTP API gọi Lambda theo từng yêu cầu. Với phạm vi thử nghiệm của một cộng đồng nhỏ, tôi chọn cách thứ hai để giảm phần việc quản trị máy chủ. Tôi ghi lại các điểm cần theo dõi gồm độ trễ khởi tạo, giới hạn thời gian xử lý và lỗi khi tích hợp các dịch vụ. Tôi không đưa ra dự báo chi phí khi chưa có số lượt dùng.

*Đầu ra* — So sánh phương án

#### Thứ Tư · Chuyển màn hình thành truy vấn

**Tự học · Kiểm tra yêu cầu tại API Gateway**

Tôi đặt JWT authorizer trên route xem lịch sử mượn, cấu hình issuer theo User Pool và audience phù hợp với app client. Tôi xem cách Gateway kiểm tra token trước khi gọi Lambda. Với route yêu cầu access token, tôi bổ sung kiểm tra mục đích token trong handler và ghi rõ scope cần có nếu route áp dụng scope.

**Áp dụng vào LostLink**

Tôi đọc tài liệu về mô hình dữ liệu DynamoDB rồi lập danh sách câu hỏi theo vai trò. Người xem cần tin đang mở, người đăng cần các bài của mình, chủ bài cần danh sách yêu cầu và người gửi cần xem lại yêu cầu đã tạo. Tôi xác định bốn đường truy vấn cho những màn hình đó. Khi đã biết mã bàn giao, một lượt đọc theo khóa chính là đủ cho màn hình chi tiết.

*Đầu ra* — Bảng truy vấn

#### Thứ Năm · Thống nhất ranh giới giữa API và tệp ảnh

**Tự học · Ngăn đọc lịch sử của người khác**

Tôi dùng hai độc giả A và B. Với route xem lịch sử của chính mình, hàm lấy mã người đọc từ `sub` đã xác thực. Với route đọc một lượt mượn cụ thể, hàm còn phải xác minh quyền đối với bản ghi. Tôi ghi kết quả mong đợi khi B thay tham số đường dẫn bằng mã lượt mượn của A.

**Áp dụng vào LostLink**

Tôi tìm hiểu cơ chế ký URL và cách S3 ngăn ghi đè bằng điều kiện. Từ đó, tôi tách thao tác tạo bài khỏi quá trình gửi ảnh. API trả mã bài để người dùng tiếp tục nếu mạng gián đoạn. Lambda xác minh chủ bài trước khi ký URL, S3 nhận dữ liệu nhị phân và bước xác nhận mới cập nhật liên kết ảnh trong cơ sở dữ liệu. Tôi bổ sung tình huống người dùng đóng tab ngay sau khi upload để làm rõ cách xử lý ảnh chưa gắn.

*Đầu ra* — Luồng API ảnh

#### Thứ Sáu · Chốt kiến trúc và thứ tự triển khai

**Tự học · Phân biệt lỗi đăng nhập và phân quyền**

Tôi lập bộ ca thiếu token, token hết hạn, token hợp lệ nhưng yêu cầu sai tài nguyên và trường hợp hợp lệ đầy đủ. Với từng ca, tôi xác định lớp nào phải dừng xử lý và liệu Lambda có được gọi hay không. Sơ đồ này giúp tránh cấp thêm quyền IAM cho hàm khi nguyên nhân nằm ở token gửi lên.

**Áp dụng vào LostLink**

Tôi chốt sơ đồ cho phạm vi backend và database, ghi rõ dữ liệu nào được ghi ở mỗi bước, dịch vụ nào chịu trách nhiệm và cách phía giao diện nhận lỗi. Tôi sắp xếp tiến độ theo các phụ thuộc. Cần bảng trước khi ghi bài, cần bucket trước khi ký URL và cần bài do người dùng thật tạo trước khi kiểm tra quyền thêm ảnh.

*Đầu ra* — Sơ đồ kiến trúc đã chốt

### Kết quả đạt được tuần 7

**Xác thực và quyền truy cập**

- Tôi hoàn thiện bảng phân biệt lỗi theo nơi phát sinh và một bộ ca kiểm thử dùng hai tài khoản giả lập. Mỗi ca ghi rõ người gọi, tài nguyên đích, quyết định cho phép hoặc từ chối và dữ liệu được phép trả về.
- Giải mã JWT chỉ giúp đọc nội dung. Để tin vào danh tính trong token, tôi cần kiểm tra chữ ký và các điều kiện xác thực. Sau đó, nghiệp vụ vẫn phải kiểm tra người dùng được phép làm gì với bản ghi.

**Các trường hợp cần phân biệt trên route được bảo vệ**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Thiếu token hoặc hết hạn | Mong đợi 401 từ Gateway trước khi vào handler. |
| B đọc lượt mượn riêng của A | Theo quy ước của bài tập, trả 403 sau khi xác minh danh tính và kiểm tra quyền. |
| A đọc lịch sử của A | Trả 200 và giới hạn kết quả theo định danh của A. |

**Phạm vi cá nhân và thiết kế đã thống nhất**

- Tôi áp dụng bài học về quyền sở hữu vào LostLink. Khi người dùng xin tải ảnh lên bài đăng, backend cần lấy danh tính đã xác thực từ yêu cầu, đọc chủ bài theo `reportId` và chỉ cấp URL khi quyền và trạng thái bài đều phù hợp.
- Tôi chốt bốn phần việc phía máy chủ theo thứ tự triển khai gồm thiết kế bảng và chỉ mục (BE01), lưu trữ ảnh riêng tư (BE02), API tạo bài đăng (BE03) và API xử lý ảnh (BE04). Hai luồng gửi yêu cầu và bàn giao được mô hình hóa bằng dữ liệu mẫu để kiểm tra thiết kế khóa.
- Quyết định có ảnh hưởng nhiều nhất là tách luồng gửi dữ liệu nhỏ khỏi luồng truyền tệp. Việc này cho phép người dùng thử tải ảnh lại với cùng mã bài, nhưng backend phải có bước xác nhận và phương án xử lý tệp bỏ dở.

**Quyết định kiến trúc ngày 20/11/2026**

| Thành phần | Quyết định |
| --- | --- |
| Giao diện và đăng nhập | React trên Amplify Hosting và Cognito User Pool. Tôi thống nhất cách nhận access token và origin cần hỗ trợ với phía giao diện. |
| Tiếp nhận yêu cầu | API Gateway HTTP API xác thực JWT. Lambda Python kiểm tra nghiệp vụ, quyền đối với bản ghi và dữ liệu đầu vào. |
| Lưu trữ nghiệp vụ | DynamoDB gồm Reports, Claims, Matches và bốn GSI. Dữ liệu yêu cầu nhận đồ được tách khỏi nội dung bài. |
| Lưu ảnh và theo dõi lỗi | Ảnh nằm trong S3 riêng tư. DynamoDB giữ key đã xác nhận. CloudWatch ghi thông tin chẩn đoán theo request ID. |
