---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " 1.3. "
---

### Mục tiêu tuần 3

- Theo dõi vòng đời một ảnh từ khi tải lên đến khi xóa.
- Tôi muốn giải thích được vì sao một tệp đọc được trong Console nhưng có thể bị từ chối khi mở trực tiếp bằng trình duyệt.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Đặt tên object có thể tra cứu | 19/10/2026 | 19/10/2026 | [Thực hành S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) · [Getting started with Amazon S3 – Demo](https://www.youtube.com/watch?v=FZCZbPEMlXk) (YouTube · Amazon Web Services) |
| Thứ Ba | Tách quyền đọc và mã hóa | 20/10/2026 | 20/10/2026 | [Chặn truy cập công khai](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) · [Thực hành S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |
| Thứ Tư | Kiểm tra thời hạn của liên kết | 21/10/2026 | 21/10/2026 | [URL ký sẵn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Thứ Năm | Đọc yêu cầu preflight | 22/10/2026 | 22/10/2026 | [CORS trên S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html) · [URL ký sẵn](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |
| Thứ Sáu | Theo dõi phiên bản khi xóa | 23/10/2026 | 23/10/2026 | [Phiên bản object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) · [Thực hành S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |

#### Thứ Hai · 19/10 · Đặt tên object có thể tra cứu

Tôi tải hai tệp `cover.jpg` vào `books/A/` và `books/B/`. Khi so sánh hai object, tôi ghi lại đầy đủ bucket và key. Cách thử này cho thấy một biểu mẫu chỉ lưu tên tệp sẽ không đủ thông tin để xác định ảnh bìa thuộc cuốn sách nào.

#### Thứ Ba · 20/10 · Tách quyền đọc và mã hóa

Tôi dùng đúng một object để thử hai ngữ cảnh truy cập. Ở Console, tôi xem danh tính có quyền đọc. Trong cửa sổ riêng tư, tôi mở đường dẫn không chứa chữ ký. Tôi ghi cả cấu hình mã hóa và Block Public Access vào phiếu kiểm tra vì chúng trả lời hai câu hỏi khác nhau về cách lưu dữ liệu và người được đọc dữ liệu.

#### Thứ Tư · 21/10 · Kiểm tra thời hạn của liên kết

Tôi ghi thời điểm cấp URL và dự kiến hết hạn. Mỗi lần thử, tôi khởi tạo một yêu cầu tải mới để tránh nhầm tệp đã lưu trong bộ nhớ đệm với phản hồi mới từ S3. Phần minh chứng chỉ cần phương thức, mã phản hồi và thời điểm thử. Tôi loại bỏ chuỗi truy vấn có chữ ký khỏi ảnh chụp.

#### Thứ Năm · 22/10 · Đọc yêu cầu preflight

Tôi đổi lần lượt cổng và tên miền trong một ví dụ để xem origin thay đổi thế nào. Với yêu cầu PUT, tôi đối chiếu `Origin`, `Access-Control-Request-Method` và `Access-Control-Request-Headers` với cấu hình bucket. Một lỗi ngay tại OPTIONS cần được phân tích trước khi tìm nguyên nhân ở nội dung tệp.

#### Thứ Sáu · 23/10 · Theo dõi phiên bản khi xóa

Tôi rà soát trạng thái versioning trước khi xóa. Với một bucket đã bật tính năng này, thao tác xóa thông thường có thể tạo delete marker trong khi dữ liệu của phiên bản trước vẫn tồn tại. Tôi ghi cách kiểm tra các phiên bản, giới hạn việc dọn dẹp trong phạm vi bucket lab và đánh dấu những tệp cần giữ làm mẫu.

### Kết quả đạt được tuần 3

- Tôi lập bảng so sánh ba cách đọc ảnh gồm Console, URL trực tiếp và URL ký sẵn. Với mỗi cách, tôi ghi điều kiện truy cập và thời điểm kiểm tra.
- Hai ảnh có cùng tên vẫn có thể tồn tại nếu key khác nhau. Khi chia sẻ một ảnh riêng tư, tôi cần kiểm soát cả người nhận liên kết và thời hạn của liên kết.
- Để phân biệt lỗi liên kết và lỗi trình duyệt, tôi giữ nguyên object và thử cùng một URL còn hạn bằng hai cách. Tôi mở trực tiếp liên kết, sau đó dùng mã JavaScript từ một origin khác để đọc phản hồi và kiểm tra các header CORS.

**Đối chiếu quyền đọc trong bucket riêng tư**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Console có quyền | Đọc được đúng object nếu danh tính có quyền và không có điều kiện chặn. |
| URL trực tiếp, chưa đăng nhập | Yêu cầu đến object riêng tư phải bị từ chối. |
| URL ký sẵn | Có thể tải nếu chữ ký, thời hạn và quyền của người ký còn hợp lệ. Kiểm tra lại bằng một lượt tải mới sau khi hết hạn. |
