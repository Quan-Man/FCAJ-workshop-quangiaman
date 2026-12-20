---
title: "Giám sát và kiểm thử hệ thống"
weight: 9
chapter: false
pre: "<b>5.9. </b>"
---

- [Kiểm tra CloudWatch Logs và Metrics](#cloudwatch)
- [Kiểm thử các chức năng hệ thống](#functional)
- [Kiểm tra bảo mật](#security)

### Kiểm tra CloudWatch Logs và Metrics {#cloudwatch}

Mở Amazon CloudWatch tại Region của Lambda. Với từng Function, dùng cùng khoảng thời gian của lần kiểm thử để đối chiếu Logs và Metrics.

#### CloudWatch Logs

Trong **Management Log → Log groups**, chọn nhóm log của Function và mở Log Stream tương ứng. Đối chiếu thời điểm thực thi, kết quả và lỗi với yêu cầu đã gửi.

![Log groups](image.png)
![Nhật ký xử lý một tin](image-1.png)

![Ví dụ ngoài bảng thống kê bên dưới. Các dòng START, END và REPORT của /aws/lambda/lostlink-reports được nhóm theo RequestId.](image-23.png)

*Ví dụ ngoài bảng thống kê bên dưới. Các dòng START, END và REPORT của /aws/lambda/lostlink-reports được nhóm theo RequestId.*

Từ **16-19/12/2026 (UTC)**, CloudWatch Logs ghi nhận **262 bản ghi `REPORT`** của 7 Lambda Functions. Mỗi dòng dưới đây tổng hợp các bản ghi của một Function trong khoảng thời gian đó.

| Function name | Số bản ghi REPORT | Duration tối đa (ms) | Max Memory Used (MB) |
| --- | ---: | ---: | ---: |
| `lostlink-app-api` | 16 | 966.94 | 94 |
| `lost-link-report-sync` | 43 | 699.36 | 135 |
| `lost-link-processing-v2` | 44 | 6684.83 | 110 |
| `lost-link-search-text` | 99 | 3708.11 | 123 |
| `lost-link-search-image` | 7 | 2913.54 | 96 |
| `lost-link-automatic-matching` | 32 | 1735.32 | 93 |
| `lost-link-ws-notification` | 21 | 843.71 | 96 |

**Cách đọc số liệu** — 262 là số bản ghi `REPORT`. Không thể dùng con số này để xác định số lượt kiểm thử độc lập hoặc số lượt kiểm thử thành công.

Trong cùng khoảng thời gian, nhật ký có **2** bản ghi `Runtime.UserCodeSyntaxError` của `lost-link-search-image` và **3** bản ghi của `lost-link-ws-notification`. Các bản ghi sau đó không còn hiển thị lỗi này. Vẫn cần đối chiếu đầu vào, phản hồi và dữ liệu sau kiểm thử để kết luận từng chức năng hoạt động thành công.

#### CloudWatch Metrics

Chọn **Metrics → Classic metrics → Trong tab Browse tìm Lambda** và đánh giá hoạt động của từng Function theo các chỉ số đo được.

| Chỉ số Lambda | Đối chiếu trong khoảng thời gian kiểm thử |
| --- | --- |
| Invocations | Số lần gọi Function. |
| Errors | Số lần lỗi và nhật ký tương ứng. |
| Duration | Thời gian thực thi của Function. |
| Throttles | Tình trạng giới hạn thực thi. |

![Ví dụ của metric Report API](image-2.png)

### Kiểm thử các chức năng hệ thống {#functional}

Thực hiện các kịch bản theo thứ tự sau bằng dữ liệu thật của nhóm; ghi kết quả Pass/Fail và ảnh minh chứng sau mỗi bước.

#### Kiểm thử Lambda Functions {#lambda-tests}

Kiểm thử từng Lambda độc lập trước khi gắn Trigger hoặc API. Kiểm tra cả kết quả trả về và tác động lên dữ liệu.

1. Mở Function đã cấu hình ở [mục 5.5](../5.5-lambda/) và chọn **Test**.
2. Tạo Test Event bằng JSON thực tế tương ứng với Function rồi chọn **Test**.
3. Kiểm tra **Execution result**, mã trạng thái và phản hồi. Đối chiếu **Execution Logs** với [CloudWatch Logs](#cloudwatch) theo thời điểm chạy.
4. Kiểm tra dữ liệu đã đọc hoặc ghi. Lưu Test Event và kết quả thực thi đã che thông tin nhạy cảm. Lặp lại với các Function còn lại.

#### Kiểm tra website {#website}

1. Truy cập Hosting URL.
![Trang chủ LostLink trước khi đăng nhập](image-3.png)
2. Kiểm tra giao diện trang chủ.
![Giao diện trang chủ của user](image-7.png)
3. Kiểm tra điều hướng giữa các trang.
![Trang chủ Admin](image-4.png)
![Trang chủ Admin quản lý người dùng](image-5.png)
![Trang chủ Admin quản lý bài đăng](image-6.png)
![Trang người dùng quản lý bài đăng](image-16.png)
![Trang đăng bài báo nhặt được đồ](image-11.png)
![Trang đăng bài báo mất đồ](image-12.png)
![Trang chi tiết của bài đăng LOST](image-8.png)
![Trang chi tiết của bài FOUND](image-9.png)
![Trang chi tiết yêu cầu nhận lại đồ](image-10.png)
![Trang chi tiết yêu cầu nhận lại đồ sau khi gửi form](image-13.png)
![Trang người dùng quản lý yêu cầu nhận đồ](image-14.png)
![Trang tìm kiếm bằng AI](image-15.png)
![Trang thông báo của người dùng](image-17.png)

#### Kiểm thử luồng nghiệp vụ và AI

| Kịch bản | Thao tác cần kiểm tra |
| --- | --- |
| Cognito | Đăng ký, đăng nhập và kiểm tra chuyển hướng. Đăng xuất khi kết thúc phiên. |
| LOST và FOUND | Tải ảnh lên và tạo báo cáo cho từng loại tin. Kiểm tra phản hồi API và dữ liệu lưu. |
| AI | Kiểm tra mô tả ảnh, phân loại và vector embedding của báo cáo. |
| Tìm kiếm | Chạy truy vấn bằng văn bản và bằng ảnh. Đối chiếu kết quả với đồ vật cần tìm. |
| Automatic Matching | Kiểm tra đối sánh theo cả hai chiều LOST → FOUND và FOUND → LOST. |
| WebSocket | Nếu đã triển khai, kết nối, gửi và nhận thông báo, kiểm tra đúng người nhận có quyền rồi ngắt kết nối. |
| Xử lý lỗi | Đối chiếu lỗi trên trình duyệt, phản hồi API và nhật ký Lambda. |
| End-to-End | Xác thực → đăng tin → xử lý AI → đối sánh → thông báo nếu có → xem kết quả. |

**Đối chiếu dữ liệu LOST và FOUND.** Hai ảnh dưới đây minh họa cách tra cứu trên tài nguyên có tên khác mục 5.2. Khi kiểm thử, đối chiếu cùng mã tin trên DynamoDB và S3.

![Đối chiếu mã tin và loại đồ vật trong bảng DynamoDB lostfound-dev-Reports.](image-21.png)

*Đối chiếu mã tin và loại đồ vật trong bảng DynamoDB lostfound-dev-Reports.*

![Các thư mục theo mã tin và thư mục demo-A trong reports/ trên Amazon S3.](image-22.png)

*Các thư mục theo mã tin và thư mục demo-A trong reports/ trên Amazon S3.*

### Kiểm tra bảo mật {#security}

| Phạm vi | Nội dung rà soát |
| --- | --- |
| IAM | Đối chiếu quyền của từng Execution Role với tài nguyên mà Lambda sử dụng. |
| Cognito | Kiểm tra xác thực, callback và chuyển hướng khi đăng xuất. |
| HTTP API | Đối chiếu kết quả [kiểm thử JWT](../5.7-api-gateway/5.7.2-authentication-cors/#jwt) có và không có token. Kiểm tra [CORS và preflight](../5.7-api-gateway/5.7.2-authentication-cors/#cors) từ origin của Amplify. |
| WebSocket | Nếu đã triển khai, đối chiếu [CUSTOM tại $connect](../5.7-api-gateway/5.7.2-authentication-cors/#connect) và quyền nhận thông báo. |
| Mã nguồn | Rà soát thông tin nhạy cảm trong mã, log và ảnh minh chứng. |

![Ví dụ về tab Permissions của lostlink-api-lambda-role. Khi kiểm tra, chọn đúng Execution Role ở mục 5.3.](image-34.png)

*Ví dụ về tab Permissions của lostlink-api-lambda-role. Khi kiểm tra, chọn đúng Execution Role ở mục 5.3.*

![Các route của lostlink-http-api để đối chiếu phương thức và đường dẫn khi kiểm thử JWT.](image-35.png)

*Các route của lostlink-http-api để đối chiếu phương thức và đường dẫn khi kiểm thử JWT.*

![Các route quản lý người dùng của lost-link-admin-api. Danh sách route chưa cho biết quyền truy cập thực tế.](image-36.png)

*Các route quản lý người dùng của lost-link-admin-api. Danh sách route chưa cho biết quyền truy cập thực tế.*

#### Kiểm thử bảo mật S3 Bucket {#s3-security}

Kiểm thử bảo mật Amazon S3 nhằm đảm bảo dữ liệu hình ảnh không thể bị truy cập công khai. Các đối tượng chỉ được truy cập thông qua những quyền IAM phù hợp hoặc Presigned URL hợp lệ do hệ thống cấp.

Kiểm tra **Block all public access** trước khi thử hai cách truy cập. Ghi lại tên đối tượng thử nghiệm.

1. Truy cập S3 Bucket đã tạo ở mục [5.2.1](../5.2-storage-and-database/5.2.1-s3-bucket/).

   ![Block all public access đang bật trên bucket minh họa lostfound-dev-images-abc123.](image-37.png)

   *Block all public access đang bật trên bucket minh họa lostfound-dev-images-abc123.*

2. Tải lên hình ảnh kiểm thử.
3. Kiểm tra thông tin Object.
4. Sao chép Object URL.

   ![Trường Object URL của ảnh vi-demo.jpg trong thư mục reports/demo-A/R001/.](image-38.png)

   *Trường Object URL của ảnh vi-demo.jpg trong thư mục reports/demo-A/R001/.*

5. Truy cập Object URL bằng trình duyệt không có quyền truy cập.
6. Kiểm tra phản hồi `AccessDenied`.

   ![S3 trả về AccessDenied khi mở trực tiếp URL của vi-demo.jpg trong cửa sổ InPrivate.](image-39.png)

   *S3 trả về AccessDenied khi mở trực tiếp URL của vi-demo.jpg trong cửa sổ InPrivate.*

7. Sau khi tạo Lambda ở mục [5.5](../5.5-lambda/), kiểm thử truy cập S3 thông qua IAM Execution Role.