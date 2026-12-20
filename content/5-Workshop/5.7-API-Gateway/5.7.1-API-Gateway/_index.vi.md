---
title: "Tạo và cấu hình API Gateway"
weight: 1
chapter: false
pre: "<b>5.7.1. </b>"
---

### 1. Chọn hoặc tạo HTTP API {#http-api}

1. Mở **AWS Console → API Gateway → APIs**, chọn Region. Name/ `lostlink-http-api`, ID `7xkx679s4k`, stage `$default` tại Sydney.
2. Nếu đã có HTTP API của LostLink, mở API đó và xem **Routes**, **Integrations** và **Stages**. Giữ cùng endpoint để frontend tiếp tục gọi các chức năng đã triển khai.
3. Chọn **Create API → HTTP API → Build**. Nhập tên, ví dụ `lostlink-http-api`. Chọn **Add integration → Lambda** và chọn hàm Lambda truy vấn bài đăng (tên mẫu `lostlink-reports`) làm integration đầu tiên.
4. Trong phần cấu hình routes của trình tạo, chọn phương thức **GET** và đường dẫn **/reports** để người dùng xem danh sách bài đăng. Kiểm tra lại route do Console đề xuất để khớp với mã handler. Khi dùng stage riêng cho lab, có thể tắt **Auto-deploy** để triển khai lần đầu sau khi đã gắn xác thực. Chọn **Review and create → Create**.
5. Trên trang API, ghi lại **API ID**, **Region** và **Stage** vừa chọn. Invoke URL chính xác sẽ lấy từ stage ở bước 4 bên dưới.

### 2. Gắn Lambda integration {#integrations}

Mở **Integrations → Manage integrations → Create**. Chọn **Lambda function**, Region và tên function thực tế. Dùng **payload format version 2.0** cho các handler của workshop. Phiên bản này cung cấp `routeKey`, `pathParameters` và `requestContext.authorizer.jwt.claims` mà các Lambda sử dụng.
Ví dụ, hai thao tác dưới đây dùng cùng đường dẫn nhưng gọi hai hàm Lambda khác nhau.

- **Xem bài đăng.** Trong **Integrations → Attach integrations to routes**, chọn `GET /reports`, chọn hàm truy vấn bài đăng (tên mẫu `lostlink-reports`), rồi nhấn **Attach integration**. Hàm này cũng xử lý yêu cầu xem chi tiết và chỉnh sửa bài.
- **Đăng tin mất đồ hoặc nhặt được đồ.** Chọn `POST /reports`, gắn hàm tạo bài đăng (tên mẫu `lostlink-reports`), rồi lưu.

Khi Console đề nghị cấp quyền gọi Lambda, cho phép thêm quyền đó. Có thể kiểm tra trong **Lambda → Configuration → Permissions → Resource-based policy** xem API Gateway có quyền `lambda:InvokeFunction` trên function tương ứng.

![Route POST /reports đã gắn với Lambda tạo bài đăng.](images/lien-ket-tao-bai.png)

*Hình 5.7-1. Route POST /reports đã gắn với Lambda tạo bài đăng.*

### 3. Tạo route {#routes}

Trong **Routes → Create**, chọn method và nhập path đúng như bảng. Giữ nguyên chữ hoa, chữ thường và tên trong dấu ngoặc, ví dụ `{reportId}`. Chọn từng route để gắn integration và [JWT authorizer](../5.7.2-authentication-cors/#jwt). Các bảng dưới đây nhóm 20 route theo công việc người dùng thực hiện. Cột cuối ghi tên hàm Lambda mẫu để tra cứu trên Console. Khi viết báo cáo, đối chiếu những route đã triển khai với **Routes** của đúng API.

#### Đăng tin mất đồ hoặc nhặt được đồ

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Thành viên tạo bài báo mất đồ (LOST) hoặc nhặt được đồ (FOUND) | POST | `/reports` | `lostlink-reports` |

#### Đính kèm và xem ảnh bài đăng

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Chủ bài xin đường dẫn tải ảnh lên Amazon S3 | POST | `/reports/{reportId}/uploads` | `lostlink-report-images` |
| Chủ bài xác nhận ảnh đã tải lên để gắn ảnh vào bài | POST | `/reports/{reportId}/images/confirm` | `lostlink-report-images` |
| Thành viên lấy đường dẫn tạm thời để xem ảnh của bài | GET | `/reports/{reportId}/images/{imageId}/url` | `lostlink-report-images` |

#### Tra cứu và chỉnh sửa bài đăng

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Thành viên xem danh sách bài theo loại đồ mất hoặc đồ nhặt được | GET | `/reports` | `lostlink-reports` |
| Thành viên mở nội dung chi tiết của một bài | GET | `/reports/{reportId}` | `lostlink-reports` |
| Chủ bài cập nhật thông tin khi bài còn mở | PATCH | `/reports/{reportId}` | `lostlink-reports` |

#### Gửi và xem yêu cầu nhận lại đồ

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Người muốn nhận lại đồ gửi yêu cầu kèm câu trả lời xác minh | POST | `/reports/{reportId}/claims` | `lostlink-claims` |
| Chủ bài xem các yêu cầu nhận lại đồ gửi đến bài của mình | GET | `/reports/{reportId}/claims` | `lostlink-claims` |
| Chủ bài hoặc người gửi xem chi tiết yêu cầu và câu trả lời xác minh | GET | `/claims/{claimId}` | `lostlink-claims` |

#### Chấp nhận, từ chối hoặc hủy yêu cầu nhận lại đồ

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Chủ bài chấp nhận yêu cầu để hai bên tiến hành bàn giao | POST | `/claims/{claimId}/accept` | `lostlink-claim-actions` |
| Chủ bài từ chối yêu cầu nhận lại đồ | POST | `/claims/{claimId}/reject` | `lostlink-claim-actions` |
| Người gửi hủy yêu cầu của chính mình | POST | `/claims/{claimId}/cancel` | `lostlink-claim-actions` |

#### Xác nhận bàn giao từ hai phía

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Chủ bài và người nhận lần lượt xác nhận phần bàn giao của mình | POST | `/matches/{matchId}/confirm` | `lostlink-confirm-handover` |

#### Đóng bài đăng

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Chủ bài đóng bài còn mở và ghi lý do đóng | POST | `/reports/{reportId}/close` | `lostlink-close-report` |

#### Thông báo, lịch sử và nội dung cá nhân

| Thao tác | Phương thức | Đường dẫn | Hàm Lambda mẫu |
| --- | --- | --- | --- |
| Thành viên xem thông báo gửi đến mình | GET | `/me/notifications` | `lostlink-me` |
| Người nhận đánh dấu một thông báo là đã đọc | PATCH | `/me/notifications/{notificationId}` | `lostlink-me` |
| Thành viên xem lịch sử hoạt động của mình | GET | `/me/history` | `lostlink-me` |
| Thành viên xem những bài mình đã đăng | GET | `/me/reports` | `lostlink-me` |
| Thành viên xem những yêu cầu nhận lại đồ mình đã gửi | GET | `/me/claims` | `lostlink-me` |

Trong **Routes**, nhập `/reports`. Khi **gọi API** danh sách, thêm query string `?type=FOUND` hoặc `?type=LOST` để lọc bài nhặt được đồ hoặc bài báo mất đồ. Tương tự, khi gọi route có tham số đường dẫn, thay `{reportId}` bằng ID thật do thao tác tạo bài đăng trả về. Khi đính kèm ảnh, giao diện xin đường dẫn tải lên qua HTTP API, gửi tệp trực tiếp đến Amazon S3 bằng đường dẫn đã ký, rồi gọi route xác nhận để gắn ảnh vào bài.

![Tất cả Route đã gắn với Lambda phù hợp](image-1.png)
![Tất cả Route đã gắn với Lambda phù hợp](image-2.png)

### 4. Triển khai stage và kiểm tra URL {#stage}

1. Hoàn thành [cấu hình xác thực và CORS](../5.7.2-authentication-cors/) cho các route đang triển khai.
2. Mở **Stages**, chọn stage của nhóm. Nếu **Auto-deploy** đang tắt, chọn **Deploy** và chọn đúng stage. Nếu đang bật, kiểm tra trạng thái triển khai sau thay đổi.
3. Sao chép **Invoke URL** vào biến môi trường Postman `baseUrl`. Stage `$default` dùng URL gốc, ví dụ `https://<api-id>.execute-api.<region>.amazonaws.com`. Stage có tên `dev` dùng URL kết thúc bằng `/dev`.
4. Tạo request **GET** đến `{{baseUrl}}/reports?type=FOUND`. Thực hiện hai lần với và không có token theo [kịch bản kiểm thử](../5.7.2-authentication-cors/#test). Để kiểm tra hộp thông báo cá nhân, dùng access token của một thành viên gọi `GET {{baseUrl}}/me/notifications` sau khi triển khai hàm Lambda phục vụ tài khoản đang đăng nhập.

![Stage $default của LostLink hiển thị Invoke URL và trạng thái tự động triển khai.](images/stage-mac-dinh.png)

*Hình 5.7-2. Stage $default của LostLink hiển thị Invoke URL và trạng thái tự động triển khai.*

### Code Implementation · Lambda nhận yêu cầu tạo bài từ API Gateway {#code-tao-bai}

Khi thành viên đăng tin nhặt được đồ, giao diện gửi `POST /reports`. API Gateway kiểm tra access token ở route này rồi chuyển sự kiện đến hàm Lambda đã chọn ở Hình 5.7-1. Hai đoạn Python dưới đây trích từ hàm tạo bài trong tài liệu thực hành của LostLink.

**Nhận đúng route và xác định người đăng.** Với payload phiên bản 2.0, Lambda đọc phương thức và đường dẫn từ `routeKey`, sau đó lấy mã tài khoản `sub` trong phần thông tin xác thực do API Gateway chuyển đến.

```python
def lambda_handler(event, context):
    request_id = getattr(context, "aws_request_id", "unknown")
    if event.get("routeKey") != "POST /reports":
        return response(404, {"message": "Route chưa được triển khai trong mã mẫu."})
    claims = event.get("requestContext", {}).get("authorizer", {}).get("jwt", {}).get("claims", {})
    user_id = claims.get("sub")
    if not isinstance(user_id, str) or not user_id or claims.get("token_use") != "access":
        return response(401, {"message": "Yêu cầu Cognito access token hợp lệ."})
```

**Ghi bài và trả kết quả.** Phần giữa của hàm đọc JSON từ `event["body"]`, kiểm tra các trường dữ liệu, tạo `reportId` mới và dựng bản ghi `item`. Thuộc tính `ownerId` lấy từ `user_id` ở đoạn trên. Bài mới có trạng thái `OPEN`. Đoạn cuối bên trong cùng hàm xử lý kết quả ghi như sau.

```python
    try:
        reports.put_item(Item=item, ConditionExpression="attribute_not_exists(reportId)")
    except ClientError as exc:
        error_code = exc.response.get("Error", {}).get("Code", "Unknown")
        logger.error("create_report_failed request_id=%s code=%s", request_id, error_code)
        return response(500, {"message": "Không thể tạo bài đăng.", "requestId": request_id})
    logger.info("report_created request_id=%s report_id=%s", request_id, report_id)
    return response(201, item)
```

Hàm `response` đóng gói mã HTTP và nội dung JSON theo định dạng Lambda proxy. API Gateway dùng `statusCode` làm trạng thái HTTP mà Postman hiển thị.

```python
def response(status, body):
    return {
        "statusCode": status,
        "headers": {"Content-Type": "application/json; charset=utf-8"},
        "body": json.dumps(body, ensure_ascii=False),
    }
```

Sau khi DynamoDB ghi thành công, người gọi nhận `201 Created` cùng `reportId`. Nếu thiếu token trên route đã gắn authorizer, API Gateway trả `401` trước khi gọi Lambda. Điều kiện kiểm tra `token_use` trong mã xử lý trường hợp sự kiện đã đến Lambda nhưng thông tin tài khoản không phù hợp. [Đối chiếu hai phản hồi trong Postman](../5.7.2-authentication-cors/#ket-qua-tao-bai).

### 5. WebSocket cho kết quả đối sánh {#websocket}

Thành viên có thể mở hộp thông báo qua HTTP bằng `GET /me/notifications`. Nếu bổ sung yêu cầu đẩy kết quả đối sánh đến trình duyệt đang mở, chuẩn bị Lambda kết nối, ngắt kết nối và thành phần gửi sự kiện trước khi làm phần này. Hồ sơ hiện có chưa xác nhận endpoint WebSocket đang chạy.

1. Trong **API Gateway → Create API → WebSocket API → Build**, nhập tên API. Chọn route selection expression khớp với định dạng thông điệp của frontend. Ví dụ, `$request.body.action` đọc giá trị trường `action` của JSON để chọn custom route.
2. Tạo `$connect` và `$disconnect`. Gắn Lambda kết nối để lưu ánh xạ người dùng đã xác thực với `requestContext.connectionId`. Gắn Lambda ngắt kết nối để xóa ánh xạ.
3. Cấu hình [xác thực cho $connect](../5.7.2-authentication-cors/#connect). Triển khai API vào stage WebSocket, rồi sao chép **WebSocket URL** dạng `wss://<api-id>.execute-api.<region>.amazonaws.com/<stage>`.
4. Khi có kết quả đối sánh, thành phần gửi tra connection ID của người nhận, gọi `post_to_connection` qua API Gateway Management API bằng endpoint HTTPS của stage. Role của thành phần gửi cần `execute-api:ManageConnections` cho kết nối trên API và stage tương ứng.
5. Dùng tài khoản thử kết nối, tạo một sự kiện đối sánh rồi kiểm tra client đúng người nhận được thông điệp. Ngắt kết nối, kiểm tra ánh xạ đã được dọn. Ghi riêng kết quả mở kết nối và kết quả nhận sự kiện.