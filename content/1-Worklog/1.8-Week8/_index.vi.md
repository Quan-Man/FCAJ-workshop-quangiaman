---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " 1.8. "
---

### Mục tiêu tuần 8

- Dựng ba bảng nghiệp vụ và bốn chỉ mục cho LostLink.
- Tôi kiểm tra thiết kế bằng bộ dữ liệu kết hợp bài đang mở, bài đã chọn người nhận, yêu cầu được duyệt và lần bàn giao đang chờ.

### Các công việc cần triển khai trong tuần này

**Phần việc phía máy chủ · Bảng và chỉ mục DynamoDB**

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Chọn khóa cho từng loại dữ liệu | 23/11/2026 | 23/11/2026 | DynamoDB · [Thực hành DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) |
| Thứ Ba | Tách bảng tin và bài của tôi | 24/11/2026 | 24/11/2026 | DynamoDB · [Chỉ mục GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Thứ Tư | Giới hạn dữ liệu trên chỉ mục yêu cầu | 25/11/2026 | 25/11/2026 | DynamoDB · [Chỉ mục GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) |
| Thứ Năm | Tạo bộ dữ liệu có thể phát hiện nhầm trạng thái | 26/11/2026 | 26/11/2026 | DynamoDB · [Mô hình dữ liệu](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html) |
| Thứ Sáu | Đối chiếu đường đọc và độ trễ chỉ mục | 27/11/2026 | 27/11/2026 | DynamoDB · [Tính nhất quán](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |

#### Thứ Hai · 23/11 · Chọn khóa cho từng loại dữ liệu

Tôi giữ `reportId` làm khóa duy nhất của một bài để API có thể đọc trực tiếp sau khi tạo. Với Claims, tôi tách tên thuộc tính `PK`, `SK` khỏi giá trị thực của bản ghi. Ví dụ yêu cầu C001 có cặp khóa `CLAIM#C001` và `META`. Với Matches, tôi truy theo `matchId` và ghi lại nơi lấy mã này trên yêu cầu đã được chấp nhận.

*Đầu ra* — Khóa của ba bảng

#### Thứ Ba · 24/11 · Tách bảng tin và bài của tôi

Tôi ghép loại bài với trạng thái để hình thành `feedPK`. Hai tin nhặt được đồ có thể thuộc hai nhóm khác nhau nếu một tin đã chọn người nhận. Tôi dùng thời điểm tạo theo UTC kèm mã bài làm phần sắp xếp, đồng thời giữ `ownerId` ổn định để chủ bài vẫn thấy cả tin đang mở và tin đã giữ chỗ.

*Đầu ra* — ByFeed và ByOwner

#### Thứ Tư · 25/11 · Giới hạn dữ liệu trên chỉ mục yêu cầu

Tôi dùng `ByReport` để chủ bài tra cứu các yêu cầu đã nhận và `ByClaimant` để người dùng tra yêu cầu mình đã gửi. Với `KEYS_ONLY`, truy vấn trả về khóa để đọc tiếp từ bảng gốc. Tôi mô tả rõ bước kiểm tra quyền trước khi trả thông tin xác minh. Chỉ thay đổi projection chưa đủ để bảo vệ nội dung riêng tư.

*Đầu ra* — ByReport và ByClaimant

#### Thứ Năm · 26/11 · Tạo bộ dữ liệu có thể phát hiện nhầm trạng thái

Tôi dùng hai bài cùng người đăng để tách lỗi ở khóa người dùng khỏi lỗi ở khóa bảng tin. R001 là ví còn mở. R002 là chìa khóa đã dành cho người nhận. C001 của B liên kết với R002, còn M001 ghi lại việc bàn giao đang chờ. Nếu cả hai bài xuất hiện trong nhóm đang mở, tôi kiểm tra giá trị `feedPK` đã lưu trên từng item.

*Đầu ra* — Bộ mẫu bốn item

#### Thứ Sáu · 27/11 · Đối chiếu đường đọc và độ trễ chỉ mục

Tôi lập quy trình kiểm tra khi truy vấn không có dữ liệu. Đầu tiên, tôi đọc item gốc, kiểm tra kiểu dữ liệu và chính tả của cả hai khóa GSI. Kế đến, tôi kiểm tra chỉ mục đang chọn và thử lại sau một khoảng ngắn. Với lần bàn giao, tôi đọc C001 từ bảng Claims để lấy `matchId`, tránh suy ra mã từ thứ tự của bộ mẫu.

*Đầu ra* — Năm truy vấn đối chứng

### Kết quả đạt được tuần 8

- Tôi lập bảng khóa cho từng màn hình và năm truy vấn đối chứng. Hai chỉ mục Reports dùng projection ALL. Hai chỉ mục Claims dùng KEYS_ONLY. Bảng Matches phục vụ tra cứu theo mã đã biết nên chưa cần GSI trong phạm vi này.
- Khi đổi trạng thái bài, backend cần cập nhật cả giá trị dẫn xuất `feedPK` cùng với `status`. Nếu chỉ đổi trạng thái, dữ liệu có thể vẫn nằm trong nhóm bảng tin cũ. Tôi thêm kiểm tra này vào tiêu chí cho thao tác cập nhật sau này.
- Tôi dùng R001 và R002 để phân biệt hai lỗi dễ nhầm. Nếu R002 còn xuất hiện trong danh sách đang mở, tôi kiểm tra `status` và `feedPK` ở bảng gốc trước, sau đó mới xem độ trễ cập nhật chỉ mục. Việc R002 vẫn nằm trong danh sách bài của chủ sở hữu là đúng theo thiết kế.

**Cấu trúc bốn chỉ mục**

| Bảng | GSI | Khóa phân vùng | Khóa sắp xếp | Projection |
| --- | --- | --- | --- | --- |
| Reports | ByFeed | `feedPK` | `feedSK` | ALL |
| Reports | ByOwner | `ownerId` | `ownerSK` | ALL |
| Claims | ByReport | `reportId` | `reportSK` | KEYS_ONLY |
| Claims | ByClaimant | `claimantId` | `claimantSK` | KEYS_ONLY |

**Năm truy vấn trên bộ dữ liệu mẫu**

| Hạng mục | Kết quả mong đợi |
| --- | --- |
| Q1 · ByFeed | `feedPK=FOUND#OPEN` trả R001. R002 nằm trong `FOUND#RESERVED`. |
| Q2 · ByOwner | `ownerId=demo-A` trả cả R001 và R002. |
| Q3 · ByReport | `reportId=R002` trả khóa `CLAIM#C001` và `META`. |
| Q4 · ByClaimant | `claimantId=demo-B` phải dẫn tới cùng yêu cầu C001. |
| Q5 · Matches | `matchId=M001` tương ứng trạng thái `AWAITING_HANDOVER`. |
