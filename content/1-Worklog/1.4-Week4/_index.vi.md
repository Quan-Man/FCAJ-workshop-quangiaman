---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Xây dựng bài thực hành mượn sách để chọn khóa từ nhu cầu truy vấn.
- Đo sự khác nhau giữa đọc một item, truy vấn theo nhóm và quét nhiều bản ghi có bộ lọc.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | **Từ câu hỏi đến khóa chính**<br>Tôi bắt đầu với câu hỏi “Độc giả này đã mượn những sách nào trong tháng?” Tôi chọn mã độc giả để gom các lượt mượn, sau đó ghép ngày chuẩn hóa với mã lượt mượn. Nhờ có phần mã cuối, hai cuốn mượn trong cùng một ngày vẫn tạo thành hai khóa khác nhau. | 19/10/2026 | 19/10/2026 | [Thực hành DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)<br>[Data modeling with Amazon DynamoDB – Part 1](https://www.youtube.com/watch?v=fiP2e-g-r4g) (YouTube · AWS Events) |
| Thứ Ba | **Kiểm soát thay đổi trên một bản ghi**<br>Tôi nhập hai bản ghi có cùng ngày nhưng khác độc giả, sau đó cập nhật ngày trả của một bản ghi. Tôi đọc lại cả hai để phát hiện trường hợp chọn nhầm khóa. Khi thử thêm một lượt đã tồn tại, tôi so sánh thao tác ghi thông thường với thao tác có điều kiện để tránh vô tình thay thế dữ liệu cũ. | 20/10/2026 | 20/10/2026 | [Thực hành DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html)<br>[Ghi có điều kiện](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Thứ Tư | **Phân trang lịch sử mượn**<br>Tôi giới hạn số bản ghi đọc mỗi lần để chủ động tạo nhiều trang. Tôi dùng `LastEvaluatedKey` của trang trước làm `ExclusiveStartKey` cho trang tiếp theo, giữ nguyên điều kiện truy vấn. Tôi ghép các trang rồi so sánh danh sách mã lượt mượn với tập dữ liệu gốc để phát hiện thiếu hoặc lặp. | 21/10/2026 | 21/10/2026 | [Truy vấn Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html)<br>[Phân trang](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| Thứ Năm | **Đổi góc nhìn sang đầu sách**<br>Khi biết mã sách nhưng chưa biết người mượn, khóa phân vùng của bảng gốc không còn thuận tiện. Tôi thiết kế GSI theo `bookId`, thử liệt kê thuộc tính cần cho màn hình lịch sử và cân nhắc chi phí lưu lặp. Tôi cũng xem cách xử lý khi bản ghi vừa thêm chưa kịp xuất hiện trên chỉ mục. | 22/10/2026 | 22/10/2026 | [Chỉ mục GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[Tính nhất quán](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |
| Thứ Sáu | **Đánh giá lượng dữ liệu phải đọc**<br>Tôi dùng cùng một câu hỏi cho hai cách truy xuất và ghi riêng số item đọc, số item trả về và số trang. Nếu có bộ lọc, một trang có thể rỗng mà vẫn có khóa để đọc tiếp. Tôi chỉ kết thúc khi không còn khóa phân trang và so sánh kết quả trên toàn bộ lượt đọc. | 23/10/2026 | 23/10/2026 | [Quét bảng](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Scan.html)<br>[Truy vấn Query](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html) |

### Kết quả đạt được tuần 4:

- Tôi lập bảng tra cứu cho ba trường hợp. Đọc một lượt mượn dùng đủ khóa chính, tra theo độc giả dùng bảng gốc, còn tra theo sách dùng GSI.
- Hai cách đọc có thể trả về cùng số bản ghi nhưng phải xét số lượng bản ghi khác nhau. Vì vậy, tôi xem thêm `ScannedCount` khi đánh giá cách truy vấn.

**Chọn thao tác đọc cho dữ liệu mượn sách**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Đọc một lượt cụ thể | `GetItem` với `readerId` và `loanSK`. |
| Lịch sử tháng 10 | `Query` theo độc giả và tiền tố `2026-10` trên khóa sắp xếp. |
| Ai từng mượn B01? | `Query` trên GSI có khóa phân vùng `bookId=B01`. |
