---
title: "Cấu hình xác thực và CORS"
weight: 2
chapter: false
pre: "<b>5.7.2. </b>"
---

Khi React gọi API từ một origin khác, cần kiểm tra hai việc. API Gateway xác thực access token của người đăng nhập bằng JWT authorizer. Trình duyệt kiểm tra phản hồi CORS để quyết định giao diện có được đọc dữ liệu trả về hay không. Có thể kiểm tra JWT bằng Postman trước, sau đó kiểm tra CORS bằng chính giao diện React.

### 1. Gắn Cognito JWT authorizer cho HTTP route {#jwt}

1. Mở **Amazon Cognito → User pools**, chọn pool mà frontend dùng để đăng nhập. Ghi nhận issuer do pool phát hành (giá trị `iss`) và **App client ID** của ứng dụng. Với issuer chuẩn, URL có dạng `https://cognito-idp.<region>.amazonaws.com/<user-pool-id>`. Dùng Region của **User Pool**; tên miền trang đăng nhập Amplify hoặc Cognito Hosted UI dùng cho mục đích khác.
2. Mở **API Gateway → APIs → HTTP API của LostLink → Authorization**. Trong **Manage authorizers**, chọn **Create** hoặc mở JWT authorizer hiện có.
3. Điền các trường bên dưới, lưu rồi chọn **Attach authorizers to routes**. Chọn từng method/path trong [danh sách route theo chức năng của LostLink](../5.7.1-api-gateway/#routes), gắn authorizer và kiểm tra lại tên trên route.

| Trường | Giá trị cho workshop |
| --- | --- |
| Authorizer type | `JWT` |
| Name | Ví dụ `lostlink-cognito-jwt` |
| Identity source | `$request.header.Authorization` |
| Issuer URL | Giá trị `iss` chính xác của pool đang dùng |
| Audience | Với access token Cognito thông thường không có `aud`, nhập App Client ID tương ứng với `client_id`. Nếu token có `aud`, cấu hình audience khớp giá trị đó |

4. Áp dụng thay đổi vào [stage của HTTP API](../5.7.1-api-gateway/#stage). Trong Postman chọn **Authorization → Bearer Token** và nhập **access token** còn hạn. Postman tự thêm tiền tố `Bearer`.
5. Với Lambda proxy payload 2.0, tài khoản đã xác thực nằm trong `event["requestContext"]["authorizer"]["jwt"]["claims"]["sub"]`. Khi thành viên mở lịch sử cá nhân, hàm Lambda dùng `sub` để truy vấn các hoạt động thuộc tài khoản đó. Khi thành viên chỉnh sửa bài đăng, hàm xử lý bài so sánh `sub` với mã chủ bài trước khi cập nhật. [AWS · Cách JWT authorizer kiểm tra token và scope](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)

![Cấu hình JWT authorizer với nguồn token, issuer của Cognito và audience.](images/cau-hinh-jwt.png)

*Hình 5.7-3. Cấu hình JWT authorizer với nguồn token, issuer của Cognito và audience.*

![JWT authorizer đã được gắn vào route POST /reports.](images/xac-thuc-tao-bai.png)

*Hình 5.7-4. JWT authorizer đã được gắn vào route POST /reports.*

![JWT authorizer đã được gắn vào tất cả route text](image.png)
![JWT authorizer đã được gắn vào tất cả route](image-1.png)

*Hình 5.7-5. JWT authorizer đã được gắn vào tất cả route.*

### 2. Cấu hình CORS cho trình duyệt {#cors}

1. Mở giao diện và lấy **origin** bằng lệnh `window.location.origin` trong DevTools Console. Lúc phát triển, dùng origin thực tế Vite đang chạy, ví dụ `http://localhost:5173`. Khi đã host, dùng origin của nhánh Amplify đang thử. Hồ sơ cũ có `https://lostlink-frontend.amplify.app`; hãy kiểm tra địa chỉ đang mở trước khi thêm.
2. Trong **API Gateway → HTTP API → CORS → Configure**, nhập giá trị sau cho nhóm route đã triển khai.

| Trường | Cấu hình mẫu |
| --- | --- |
| Allow origins | Mỗi origin là một mục, gồm giao thức, hostname và cổng nếu có. Bỏ path và dấu `/` cuối |
| Allow methods | `GET`, `POST`, `PATCH`, `OPTIONS` |
| Allow headers | `Authorization`, `Content-Type` |
| Allow credentials | Để tắt cho luồng gửi Bearer token bằng header ở workshop |
| Max age | Tùy chọn, có thể dùng 300 giây cho lab để trình duyệt lưu kết quả preflight |

3. Lưu cấu hình và áp dụng cho stage. HTTP API có CORS sẽ tự xử lý preflight cho các route tường minh. Nếu API còn có **route** `$default` gắn authorizer, thêm `OPTIONS /{proxy+}` với integration và để authorization là `NONE` để preflight đi đúng route. **Stage** mang tên `$default` tự nó không yêu cầu bước bổ sung này.
4. Nếu gặp lỗi khi đính kèm ảnh, mở **DevTools → Network** để xem yêu cầu dừng ở đâu. Yêu cầu xin đường dẫn tải ảnh đi đến API Gateway và dùng cấu hình CORS vừa thiết lập. Yêu cầu gửi tệp ảnh đến Amazon S3 dùng cấu hình tại **S3 → Buckets → [bucket lưu ảnh] → Permissions → Cross-origin resource sharing (CORS)**.

### Code Implementation · Gửi bài đăng từ giao diện React {#code-gui-bai}

Đây là ví dụ JavaScript để tích hợp vào thao tác **Đăng bài**. Giao diện truyền Invoke URL của stage, access token của phiên đăng nhập và dữ liệu biểu mẫu. Hàm trả về bài vừa tạo để giao diện dùng `reportId` mở trang chi tiết.

```javascript
async function createReport(baseUrl, accessToken, report) {
  const url = baseUrl.replace(/\/$/, "") + "/reports";
  const response = await fetch(url, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${accessToken}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify(report)
  });
  const result = await response.json();
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${result.message ?? "Gửi bài thất bại"}`);
  }
  return result;
}
```

Biểu mẫu gửi sáu trường `type`, `title`, `description`, `category`, `location` và `occurredAt`. Khi trang và API khác origin, trình duyệt kiểm tra CORS cho phương thức `POST` và hai header `Authorization`, `Content-Type`. Có thể quan sát yêu cầu `OPTIONS` trong **DevTools → Network** khi kết quả preflight chưa được lưu đệm.

### 3. Kiểm thử và ghi kết quả {#test}

Trong Postman, tạo biến `baseUrl` bằng Invoke URL của stage và lưu access token trong biến cục bộ. Dùng dữ liệu lab. Các trạng thái dưới đây là **kết quả kỳ vọng** để đối chiếu khi chạy.

| Ca | Cách thực hiện | Quan sát cần ghi |
| --- | --- | --- |
| 1 · Thiếu token | `GET {{baseUrl}}/reports?type=FOUND`, chọn **No Auth**, bỏ header Authorization nhập thủ công nếu có | `401` trên route đã gắn JWT |
| 2 · Token hợp lệ | Gửi lại đúng URL với **Bearer Token** | `200` và danh sách bài. Danh sách rỗng vẫn hợp lệ khi chưa có bài phù hợp |
| 3 · Preflight | Gửi `OPTIONS` như ví dụ dưới đây, không gửi token | Phản hồi 2xx và các header cho phép đúng origin, method và header yêu cầu |
| 4 · Từ React | Đăng nhập trên đúng origin → **F12 → Network**, mở danh sách bài FOUND | Request GET thành công và giao diện đọc được kết quả. Preflight có thể đã được trình duyệt lưu đệm |
| 5 · Origin ngoài danh sách | Lặp ca 3 với origin thử chưa cấu hình, ví dụ `https://example.invalid` | Không có giá trị `Access-Control-Allow-Origin` cho phép origin này. Trình duyệt sẽ chặn giao diện tại origin đó đọc phản hồi |

#### Kết quả thực hành với chức năng tạo bài đăng {#ket-qua-tao-bai}

Hai ảnh sau ghi lại cùng route `POST /reports` trong tài liệu thực hành. Ở lần thiếu token, Postman nhận `401`. Với tài khoản đã đăng nhập và dữ liệu bài nhặt được đồ hợp lệ, phản hồi có `201`, `type = FOUND`, `reportId` và `status = OPEN`. Để chạy lại, chọn **Body → raw → JSON** và dùng nội dung mẫu sau với thời điểm nhặt được đồ của ca thử.

```json
{
  "type": "FOUND",
  "title": "Nhặt được ví tại thư viện",
  "description": "Nhặt được một chiếc ví ở quầy mượn sách.",
  "category": "WALLET",
  "location": "Thư viện khu A",
  "occurredAt": "2026-12-14T09:00:00+07:00"
}
```

![Postman nhận 401 Unauthorized khi gửi POST /reports mà thiếu access token.](images/tao-bai-401.png)

*Hình 5.7-5. Postman nhận 401 Unauthorized khi gửi POST /reports mà thiếu access token.*

![Postman nhận 201 Created, mã bài đăng và trạng thái OPEN khi tạo bài nhặt được đồ.](images/tao-bai-201.png)

*Hình 5.7-6. Postman nhận 201 Created, mã bài đăng và trạng thái OPEN khi tạo bài nhặt được đồ.*

**Thử preflight bằng PowerShell trên Windows.** Điền URL stage và origin thật, sau đó chạy ba dòng. Dùng `curl.exe` để xem cả status và headers.

```powershell
$baseUrl = "https://<api-id>.execute-api.<region>.amazonaws.com"
$origin = "http://localhost:5173"
curl.exe -i -X OPTIONS "$baseUrl/reports?type=FOUND" -H "Origin: $origin" -H "Access-Control-Request-Method: GET" -H "Access-Control-Request-Headers: authorization"
```

Trong response, đối chiếu `Access-Control-Allow-Origin` với `$origin`, kiểm tra `Access-Control-Allow-Methods` có `GET` và `Access-Control-Allow-Headers` có `authorization`. Postman và curl giúp xem header thô. Bước kiểm tra React cho thấy trình duyệt thực sự cho ứng dụng đọc dữ liệu.

| Triệu chứng | Kiểm tra tiếp |
| --- | --- |
| `401` dù đã đăng nhập | Access token còn hạn, Postman có gửi đúng một tiền tố Bearer, issuer và audience khớp, route đã cập nhật đúng stage |
| `403` với token hợp lệ | Scope yêu cầu tại route và quyền nghiệp vụ của người dùng, chẳng hạn quyền sửa bài của chủ bài |
| `404` trên route danh sách | Invoke URL có đúng stage, method và path đã deploy. Stage có tên chỉ xuất hiện một lần trong URL |
| `5xx` | Integration trỏ đúng Lambda, quyền invoke, payload 2.0 và log của Lambda tại thời điểm gọi |
| Postman trả `200`, trình duyệt báo CORS | So origin thực tế với cấu hình. Trong Network, mở request OPTIONS để kiểm tra method, header và hostname đích |

### 4. Xác thực WebSocket tại $connect {#connect}

1. Mở **WebSocket API → Authorizers**, chọn hoặc tạo **Lambda REQUEST authorizer**. Chọn Lambda kiểm tra danh tính và identity source phù hợp với cách client gửi thông tin xác thực khi handshake. Với browser, kiểm tra cơ chế mà frontend thực tế hỗ trợ trước khi chọn identity source.
2. Trong **Routes → $connect**, chọn authorization **CUSTOM**, gắn authorizer và lưu. Kiểm tra thêm integration của `$connect` để Lambda kết nối nhận được danh tính đã xác thực và lưu connection ID. WebSocket authorizer được thực thi khi mở kết nối.
3. Triển khai vào **stage WebSocket**. Mở kết nối mới bằng client thử với thông tin hợp lệ, sau đó thử một kết nối mới thiếu thông tin xác thực. Ghi nhận kết nối thứ nhất mở thành công và kết quả từ chối ở lần thứ hai. Thử nhận sự kiện theo [luồng đối sánh](../5.7.1-api-gateway/#websocket) trước khi kết luận chức năng thông báo thời gian thực hoạt động.
