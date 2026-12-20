---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " 1.11. "
---

### Mục tiêu tuần 11

- Hoàn thiện luồng cấp URL, tải ảnh riêng tư, xác nhận và cấp quyền xem.
- Tôi kiểm tra cả thao tác lặp và tình huống yêu cầu bị gián đoạn giữa S3 và DynamoDB, sau đó tổng hợp tài liệu backend để bàn giao.

### Các công việc cần triển khai trong tuần này

**Phần việc phía máy chủ · API tải lên, xác nhận và xem ảnH**

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Chuẩn bị Lambda xử lý ảnh | 14/12/2026 | 14/12/2026 | Presigned URL · [Hàm Lambda đầu tiên](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| Thứ Ba | Kiểm tra quyền trước khi cấp URL | 15/12/2026 | 15/12/2026 | Presigned URL · [URL ký sẵn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Thứ Tư | Kiểm tra nội dung thật của tệp | 16/12/2026 | 16/12/2026 | Presigned URL · [Chống ghi đè](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| Thứ Năm | Xử lý xác nhận lặp và cập nhật đồng thời | 17/12/2026 | 17/12/2026 | Presigned URL · [Ghi có điều kiện](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Sáu | Đối chiếu toàn luồng và bàn giao | 18/12/2026 | 18/12/2026 | Presigned URL · [Đọc log Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

#### Thứ Hai · 14/12 · Chuẩn bị Lambda xử lý ảnh

Tôi đối chiếu runtime Python, kiến trúc x86_64 và gói Pillow dành cho Linux. Tôi cấu hình tên bảng và tên bucket riêng, sau đó kiểm tra quyền đọc và cập nhật Reports cùng quyền truy cập object dưới tiền tố dành cho bài đăng.

*Đầu ra* — Gói Lambda

#### Thứ Ba · 15/12 · Kiểm tra quyền trước khi cấp URL

Tôi dùng `reportId` do API trả về, so sánh chủ bài với `sub` của người gọi và kiểm tra bài đang mở. Nếu thỏa điều kiện, backend sinh mã ảnh, key và URL cho đúng phương thức PUT. Tôi dùng tài khoản B để xây dựng ca từ chối trên cùng bài của A, giữ nguyên metadata của ảnh để chỉ thay đổi yếu tố danh tính.

*Đầu ra* — Hợp đồng upload

#### Thứ Tư · 16/12 · Kiểm tra nội dung thật của tệp

Tôi gửi nội dung nhị phân với đúng các header đã ký rồi kiểm tra kích thước object thực tế. Trong bước xác nhận, mã xử lý đối chiếu định dạng, kích thước ảnh và khả năng giải mã bằng Pillow. Tôi đưa vào bộ thử một tệp văn bản gắn nhãn JPEG để kiểm tra trường hợp S3 nhận byte nhưng ứng dụng từ chối gắn tệp vào bài.

*Đầu ra* — Kiểm tra tệp

#### Thứ Năm · 17/12 · Xử lý xác nhận lặp và cập nhật đồng thời

Tôi theo dõi `imageKeys` và `version` trước và sau khi xác nhận. Câu lệnh cập nhật kiểm tra chủ bài, trạng thái, phiên bản, số chỗ còn lại và việc key đã có trong danh sách hay chưa. Tôi phân biệt hai lần gửi cùng một ảnh với hai ảnh khác nhau tranh chỗ cuối cùng. Ở trường hợp thứ hai, lần ghi sau phải kiểm tra lại trạng thái mới nhất.

*Đầu ra* — Điều kiện UpdateItem

#### Thứ Sáu · 18/12 · Đối chiếu toàn luồng và bàn giao

Tôi nối các bước bằng một mã bài duy nhất, từ phản hồi tạo bài đến object S3 và phần tử trong danh sách ảnh. Với mỗi ca lỗi, tôi ghi lớp trả lỗi và trạng thái cần được giữ nguyên. Tôi chuẩn bị mẫu request, danh sách biến môi trường và hướng dẫn tra log, bỏ token và URL có chữ ký khỏi tài liệu bàn giao.

*Đầu ra* — Hồ sơ bàn giao

### Kết quả đạt được tuần 11

- Tôi tổng hợp ba route ảnh, chín ca kiểm thử và bộ tiêu chí đối soát theo mã bài. Hồ sơ bàn giao liên kết phản hồi API, object S3, danh sách key và phiên bản bản ghi. Các ca chưa có log hoặc ảnh minh chứng cần được đánh dấu để chạy lại.
- Một lần PUT thành công chỉ cho biết S3 đã nhận object. Để kết luận ảnh thuộc bài, tôi cần kiểm tra bước xác nhận, quyền truy cập và bản ghi sau cập nhật. Việc phân biệt ba trạng thái này giúp xác định bước nào có thể thử lại mà không tạo bài mới.
- Qua bốn tuần thực hiện đồ án, tôi tập trung vào cách lưu và truy vấn dữ liệu, hai hàm Lambda, quyền truy cập S3 và các hợp đồng API. Với bài đăng, tôi dùng UUID để đối chiếu trạng thái trên từng dịch vụ. Với yêu cầu nhận đồ và bàn giao, phạm vi ở đây là thiết kế bảng, dữ liệu mẫu và truy vấn. Việc xác nhận các API nghiệp vụ tương ứng cần có kết quả chạy riêng.
- Tôi phân biệt tình huống tải ảnh thất bại với tình huống đã tải xong nhưng chưa xác nhận. Bằng cách đối chiếu `reportId`, object key và `imageKeys`, người tiếp nhận có thể xác định cần tải lại tệp, thử lại bước xác nhận hay kiểm tra quyền xem ảnh.

**Từ một mã bài đến một ảnh đã xác nhận**

| Yêu cầu | Điểm kiểm tra |
| --- | --- |
| `POST /reports/{reportId}/uploads` | Bearer token của chủ bài. Nhận imageId, objectKey, uploadUrl và requiredHeaders. |
| `PUT uploadUrl` | Gửi tệp nhị phân trực tiếp đến S3 với Content-Type đã ký và `If-None-Match: *`. Bỏ Bearer token. |
| `POST /reports/{reportId}/images/confirm` | Gửi imageId bằng phiên của chủ bài. Lần gắn đầu tiên đưa version từ 1 lên 2 nếu chưa có cập nhật khác. |
| `GET /reports/{reportId}/images/{imageId}/url` | Thành viên đăng nhập xin downloadUrl cho ảnh đã gắn. Lượt tải từ S3 sử dụng liên kết tạm thời. |

Trong mã mẫu, mỗi bài có tối đa 5 ảnh. Mỗi ảnh tĩnh JPEG, PNG hoặc WebP có giới hạn 5 MiB và 12 triệu pixel. URL ký sẵn được yêu cầu có hiệu lực 300 giây. Các giới hạn này thuộc cấu hình của đồ án.

**Chín ca kiểm thử xuyên suốt luồng ảnh**

| Hạng mục | Kết quả mong đợi |
| --- | --- |
| T1 · A tải ảnh hợp lệ | Các bước trả 200, ảnh xem được và key xuất hiện một lần trên bài. |
| T2 · B xin URL tải lên cho bài của A | 403, không cấp URL. |
| T3 · Thiếu token khi gọi API | 401 tại route yêu cầu đăng nhập. |
| T4 · PUT lại cùng key đã tồn tại | Với URL còn hạn và `If-None-Match: *`, S3 thường trả 412. |
| T5 · Confirm trước PUT | 409, danh sách ảnh không đổi. |
| T6 · Tệp văn bản giả JPEG | Confirm trả 415. Xin URL xem ảnh chưa gắn trả 404. |
| T7 · Confirm lần hai trên bài mở | 200, key không lặp và phiên bản không tăng thêm. |
| T8 · URL PUT hết hạn | S3 từ chối lần tải mới. Xin URL mới trước khi thử lại. |
| T9 · Bài đã đóng hoặc đủ năm ảnh | 409 khi xin thêm URL tải lên. |
