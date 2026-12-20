---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Triển khai `POST /reports` cho hai loại tin LOST và FOUND.
- Tôi cần kiểm tra nguồn gốc danh tính, tính hợp lệ của payload và sự nhất quán giữa phản hồi HTTP, bảng Reports và hai GSI.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Thiết lập hàm tạo bài**<br>Tôi dùng biến `REPORTS_TABLE` để cấu hình bảng đích cho Lambda. Tôi kiểm tra quyền ghi log và giới hạn `dynamodb:PutItem` trong phạm vi bảng Reports. Tôi tách vai trò tạo bài khỏi vai trò xử lý ảnh vì bước này chỉ nhận nội dung bài đăng. Cách tách này giúp truy ra quyền còn thiếu nếu một hàm hoạt động và hàm kia gặp lỗi.<br>*Đầu ra* — Lambda và IAM role | 07/12/2026 | 07/12/2026 | BE03 · POST /reports<br>[Quyền của Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |
| Thứ Ba | **Chuẩn hóa dữ liệu từ người đăng**<br>Tôi quy định danh sách sáu trường được nhận, bỏ khoảng trắng thừa và kiểm tra độ dài tiêu đề, mô tả, địa điểm. Thời điểm xảy ra sự việc phải có múi giờ và không nằm trong tương lai. Tôi chuyển thời gian sang UTC trước khi lưu, giữ riêng thời điểm tạo bài để tin đăng muộn vẫn được xếp theo lúc gửi.<br>*Đầu ra* — Quy tắc kiểm tra | 08/12/2026 | 08/12/2026 | BE03 · POST /reports<br>[Handler Python](https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html) |
| Thứ Tư | **Ràng buộc danh tính và khóa ghi**<br>Tôi lấy `sub` từ claims của JWT mà Gateway đã xác thực. Nếu body chứa `ownerId`, yêu cầu phải bị từ chối theo hợp đồng sáu trường. Tôi khởi tạo khóa bảng tin, khóa người đăng và điều kiện `attribute_not_exists(reportId)`. Điều kiện bảo vệ mã đã có, nhưng hai lần gửi độc lập vẫn có thể sinh hai UUID khác nhau.<br>*Đầu ra* — Cấu trúc bản ghi | 09/12/2026 | 09/12/2026 | BE03 · POST /reports<br>[Ghi có điều kiện](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Năm | **Phân biệt test event với yêu cầu thực**<br>Tôi dùng Lambda Test để kiểm tra đường đi trong handler với claims mô phỏng. Sau đó, tôi chuyển sang Postman với access token của tài khoản A để kiểm tra authorizer, integration và mã HTTP. Hai bước cung cấp hai loại bằng chứng khác nhau. Một event mô phỏng chạy được chưa chứng minh rằng Gateway chấp nhận token thật.<br>*Đầu ra* — Postman collection | 10/12/2026 | 10/12/2026 | BE03 · POST /reports<br>[Xác thực JWT](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| Thứ Sáu | **Kiểm tra dữ liệu sau khi tạo bài**<br>Tôi ghi lại từng UUID từ phản hồi, đọc bản ghi tương ứng và đối chiếu `ownerId`, `status`, `version` cùng `imageKeys`. Sau đó tôi truy vấn chỉ mục đúng loại bài và chỉ mục người đăng. Tôi chọn một bài OPEN của A làm dữ liệu đầu vào cho tuần ảnh, tránh dùng bản ghi nhập tay không có đủ thuộc tính.<br>*Đầu ra* — Bảng đối chiếu UUID | 11/12/2026 | 11/12/2026 | BE03 · POST /reports<br>[Truy vấn Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |

### Kết quả đạt được tuần 11:

- Tôi tổng hợp hợp đồng API, hai mẫu dữ liệu và sáu ca kiểm thử. Bản ghi mới cần có `version=1` và `imageKeys=[]` để bước xác nhận ảnh có thể cập nhật danh sách mà không phải suy đoán kiểu dữ liệu.
- Một phản hồi 201 chỉ cung cấp điểm bắt đầu để kiểm tra. Tôi dùng UUID đó đối chiếu dữ liệu gốc trước, sau đó kiểm tra các chỉ mục. Điều này giúp tách lỗi ghi sai khóa khỏi độ trễ cập nhật GSI.

**Mẫu dữ liệu gửi đến `POST /reports`**

```json
{
  "type": "FOUND",
  "title": "Nhặt được ví tại thư viện",
  "description": "Tôi nhặt được một chiếc ví gần quầy mượn sách.",
  "category": "WALLET",
  "location": "Thư viện khu A",
  "occurredAt": "2026-12-08T09:00:00+07:00"
}
```

Để thử loại tin còn lại, tôi đổi `type` thành `LOST`, tiêu đề thành “Tìm ví thất lạc ở thư viện” và sửa mô tả theo lời người mất. Với cả hai loại, backend tạo `reportId`, lấy `ownerId` từ token và ghép `createdAt#reportId` cho `feedSK` và `ownerSK`.

**Sáu ca kiểm thử API tạo bài**

| Hạng mục | Kết quả mong đợi |
| --- | --- |
| T1 · FOUND | 201, UUID mới, `status=OPEN` và `feedPK=FOUND#OPEN`. |
| T2 · LOST | 201, UUID khác và `feedPK=LOST#OPEN`. |
| T3 · Thiếu token | 401, không tạo bản ghi. |
| T4 · Thiếu tiêu đề hoặc thời gian tương lai | 400 trước khi gọi PutItem. |
| T5 · Tự truyền ownerId | 400 vì trường này nằm ngoài hợp đồng đầu vào. |
| T6 · Đối chiếu UUID | Hai bài thuộc đúng người đăng và xuất hiện trong đúng nhóm sau khi chỉ mục đồng bộ. |
