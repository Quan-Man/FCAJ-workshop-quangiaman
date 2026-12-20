---
title: "Worklog Tuần 12"
date: 2026-12-21
weight: 12
chapter: false
pre: " 1.12. "
---

### Mục tiêu tuần 12

- Học cách dùng AWS Glue Data Catalog để mô tả dữ liệu trên Amazon S3 và Amazon Athena để truy vấn dữ liệu bằng SQL.
- Dùng lại tình huống mượn sách của tuần 4 để so sánh việc đọc từng bản ghi trong DynamoDB với việc tổng hợp lịch sử mượn theo ngày.
- Kiểm tra độ đầy đủ của dữ liệu trước khi đánh giá ảnh hưởng của phân vùng và định dạng tệp đến lượng dữ liệu cần đọc.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Dự kiến hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Chuẩn bị dữ liệu thực hành trên Amazon S3 | 21/12/2026 | 21/12/2026 | [Bắt đầu với Athena](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html) · [Phân vùng dữ liệu](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) · [Thực hành S3, Glue và Athena trên YouTube](https://www.youtube.com/watch?v=Wkpl66NaqEA) |
| Thứ Ba | Khám phá lược đồ bằng AWS Glue Crawler | 22/12/2026 | 22/12/2026 | [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html) · [Thiết lập crawler](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) |
| Thứ Tư | Đối chiếu kết quả SQL với dữ liệu gốc | 23/12/2026 | 23/12/2026 | [Truy vấn với Athena](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html) · [Quản lý kết quả truy vấn](https://docs.aws.amazon.com/athena/latest/ug/querying.html) |
| Thứ Năm | So sánh CSV và Parquet trên cùng bộ dữ liệu | 24/12/2026 | 24/12/2026 | [Lưu trữ theo cột](https://docs.aws.amazon.com/athena/latest/ug/columnar-storage.html) · [Tạo bảng bằng CTAS](https://docs.aws.amazon.com/athena/latest/ug/ctas.html) · [Thống kê truy vấn](https://docs.aws.amazon.com/athena/latest/ug/query-stats.html) |
| Thứ Sáu | Tái hiện bài thực hành và dọn tài nguyên | 25/12/2026 | 25/12/2026 | [Quản lý phân vùng](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) · [Kết quả Athena](https://docs.aws.amazon.com/athena/latest/ug/querying.html) · [Theo dõi chi phí](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) |

#### Thứ Hai · 21/12 · Chuẩn bị dữ liệu thực hành trên Amazon S3

Tôi sẽ tạo một bộ dữ liệu mượn sách giả lập gồm mã lượt mượn, mã sách, ngày mượn và số ngày mượn. Tôi dự định đặt dữ liệu của hai ngày vào hai thư mục `loan_date=2026-12-01/` và `loan_date=2026-12-02/`, tách khỏi nơi lưu kết quả truy vấn. Trước khi tải lên S3, tôi sẽ đếm số dòng và số mã duy nhất của từng ngày để có kết quả đối chiếu.

#### Thứ Ba · 22/12 · Khám phá lược đồ bằng AWS Glue Crawler

Tôi sẽ tạo một cơ sở dữ liệu thực hành trong AWS Glue Data Catalog và cấu hình crawler chỉ đọc vùng dữ liệu nguồn. Tôi sẽ so sánh tên cột và kiểu dữ liệu suy ra với tệp mẫu, nhất là mã sách có số 0 ở đầu. Tôi cũng sẽ kiểm tra hai phân vùng ngày và xác định cột nào được lấy từ đường dẫn thay vì nội dung tệp.

#### Thứ Tư · 23/12 · Đối chiếu kết quả SQL với dữ liệu gốc

Tôi sẽ dùng Athena để đếm số lượt mượn và số mã giao dịch duy nhất theo ngày. Sau đó, tôi sẽ thêm một dòng trùng vào bản sao thử nghiệm, chạy lại truy vấn và tìm mã xuất hiện hai lần. Nếu hai số đếm khác nhau, tôi sẽ kiểm tra thêm giá trị rỗng trước khi kết luận dữ liệu bị trùng.

#### Thứ Năm · 24/12 · So sánh CSV và Parquet trên cùng bộ dữ liệu

Tôi sẽ dùng `CREATE TABLE AS SELECT` để tạo bảng Parquet tại một vị trí riêng trên S3. Tôi sẽ giữ cùng dữ liệu và cách phân vùng, chọn cùng các cột rồi đối chiếu kết quả và số byte đã quét giữa hai định dạng. Sau đó tôi sẽ thay đổi riêng điều kiện lọc ngày để xem ảnh hưởng của phân vùng. Với bộ mẫu nhỏ, tôi sẽ ghi lại số đo thực tế dù chênh lệch rất ít.

#### Thứ Sáu · 25/12 · Tái hiện bài thực hành và dọn tài nguyên

Tôi sẽ ghi lại thứ tự tạo dữ liệu, cập nhật danh mục và chạy truy vấn để có thể lặp lại bài học từ đầu. Tôi sẽ thử thêm dữ liệu của một ngày mới và kiểm tra xem bảng đã nhận phân vùng mới chưa. Cuối buổi, tôi sẽ lưu câu lệnh SQL cùng bảng đối chiếu, tắt lịch chạy thử, xóa tài nguyên chỉ dùng cho bài học và kiểm tra cả dữ liệu nguồn lẫn kết quả còn lưu trên S3.

### Kết quả đạt được tuần 12 (dự kiến)

- Tôi dự kiến hoàn thành một bộ dữ liệu mẫu, một bảng trong Glue Data Catalog và bộ câu lệnh SQL để kiểm tra số lượt mượn theo ngày.
- Tôi sẽ lập bảng so sánh giữa CSV và Parquet, ghi rõ truy vấn, phân vùng được chọn, số dòng kết quả và số byte đã quét. Tôi chỉ so sánh hiệu quả sau khi xác nhận hai bảng cho cùng kết quả.
- Tôi muốn có thể giải thích khi nào nên dùng truy vấn theo khóa để phục vụ một người dùng và khi nào nên tổng hợp dữ liệu từ nhiều tệp để lập báo cáo.

**Bài thực hành dự kiến**

Tôi sẽ đặt tên bảng là `loans_csv`. Ba cột trong mỗi tệp là `loan_id`, `book_id` và `loan_days`. Cột `loan_date` lấy từ phân vùng trên S3. Bảng dưới đây là dữ liệu minh họa trước khi thử chèn dòng trùng.

| loan_date | loan_id | book_id | loan_days |
| --- | --- | --- | --- |
| 2026-12-01 | L001 | B01 | 3 |
| 2026-12-01 | L002 | B02 | 5 |
| 2026-12-02 | L003 | B01 | 2 |
| 2026-12-02 | L004 | B03 | 4 |

```sql
SELECT loan_date,
       COUNT(*) AS row_count,
       COUNT(DISTINCT loan_id) AS unique_loans,
       SUM(loan_days) AS total_loan_days
FROM loans_csv
GROUP BY loan_date
ORDER BY loan_date;
```

**Kết quả mong đợi với dữ liệu minh họa**

| loan_date | row_count | unique_loans | total_loan_days |
| --- | --- | --- | --- |
| 2026-12-01 | 2 | 2 | 8 |
| 2026-12-02 | 2 | 2 | 6 |

Nếu thêm một bản sao của L003, ngày 02/12 sẽ có 3 dòng, 2 mã duy nhất và tổng số ngày mượn tăng từ 6 lên 8. Tôi sẽ dùng trường hợp này để kiểm tra vì sao đếm mã duy nhất có thể cho kết quả đúng trong khi phép tính tổng vẫn sai.
