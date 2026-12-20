---
title: "Worklog Tuần 1"
date: 2026-10-05
weight: 1
chapter: false
pre: " 1.1. "
---

### Mục tiêu tuần 1

- Làm quen với AWS Console và CLI trên cùng một tài khoản thực hành.
- Trước khi tạo tài nguyên, tôi muốn xác định được danh tính đang sử dụng, khu vực triển khai và nơi theo dõi chi phí.
- Đọc một chính sách IAM đơn giản, thử các quyền riêng lẻ và lập quy trình dọn tài nguyên sau mỗi bài thực hành.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Hai | Thiết lập tài khoản thực hành | 05/10/2026 | 05/10/2026 | [Hạ tầng AWS](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html) · [Bảo mật IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [Learn AWS IAM in less than 10 minutes](https://www.youtube.com/watch?v=9Pk2J_5qnlk) (YouTube · AWS Developers) · [AWS Free Tier 2026](https://000001.awsfcaj.com/) |
| Thứ Ba | Kiểm tra trước khi chạy lệnh | 06/10/2026 | 06/10/2026 | [Cài AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) · [Danh tính CLI](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [Tạo ngân sách](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) |
| Thứ Tư | Cấu hình hồ sơ AWS CLI | 07/10/2026 | 07/10/2026 | [Cấu hình AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) |
| Thứ Năm | Đọc chính sách IAM qua một yêu cầu cụ thể | 08/10/2026 | 08/10/2026 | [Cấu trúc chính sách IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) · [Mô phỏng chính sách](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html) |
| Thứ Sáu | Rà soát chi phí sau một buổi thực hành | 09/10/2026 | 09/10/2026 | [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Cost Management with AWS Budget](https://000007.awsfcaj.com/) |

#### Thứ Hai · 05/10 · Thiết lập tài khoản thực hành

Tôi dùng bài toán đặt một máy chủ tại Singapore để phân biệt phạm vi của từng tài nguyên. Tôi chọn Region trên Console, mở danh sách Availability Zone rồi ghi lại vị trí của subnet và máy ảo trên sơ đồ. Sau đó, tôi rà soát MFA, cách đăng nhập cho công việc hằng ngày và nơi theo dõi chi phí. Với mỗi dịch vụ, tôi ghi rõ thao tác nào có thể tạo tài nguyên tính phí.

#### Thứ Ba · 06/10 · Kiểm tra trước khi chạy lệnh

Trên Windows, tôi mở PowerShell mới sau khi cài CLI và kiểm tra lệnh mà hệ thống nhận diện. Tôi so sánh ARN của phiên làm việc với vai trò dự kiến, sau đó xem nguồn cung cấp Region cho CLI. Để chuẩn bị cho những tuần sau, tôi đặt ngưỡng cảnh báo ngân sách và ghi lại nơi kiểm tra các tài nguyên còn hoạt động trước khi đăng xuất.

#### Thứ Tư · 07/10 · Cấu hình hồ sơ AWS CLI

Tôi tách cấu hình thực hành vào hồ sơ `lab` và so sánh kết quả của `aws configure list` khi có và không có `--profile lab`. Tôi đối chiếu tiếp tài khoản và ARN bằng `aws sts get-caller-identity --profile lab`. Nếu Console và CLI hiển thị danh sách tài nguyên khác nhau, tôi có thể lần lượt kiểm tra danh tính và Region trước khi tạo lại tài nguyên.

#### Thứ Năm · 08/10 · Đọc chính sách IAM qua một yêu cầu cụ thể

Tôi lấy ví dụ một người cần xem danh sách tệp nhưng chưa được phép tải nội dung. Tôi tách yêu cầu thành hai thao tác `s3:ListBucket` và `s3:GetObject`, xác định ARN tương ứng của bucket và object, rồi dự đoán kết quả của từng thao tác. Tôi so sánh dự đoán với kết quả mô phỏng chính sách và ghi lại giới hạn của việc mô phỏng trước khi kiểm tra trên môi trường thực hành.

#### Thứ Sáu · 09/10 · Rà soát chi phí sau một buổi thực hành

Tôi lập bảng theo dõi gồm tên dịch vụ, Region, thời điểm tạo, người phụ trách và cách dọn tài nguyên. Tôi xem cách lọc chi phí theo dịch vụ trong Cost Explorer, so sánh với mục tiêu ngân sách và đặt lịch kiểm tra lại khi số liệu được cập nhật. Tôi bổ sung bước kiểm tra tài nguyên phụ thuộc, chẳng hạn ổ đĩa còn lại sau khi kết thúc bài thực hành máy ảo.

### Kết quả đạt được tuần 1

- Tôi ghi lại ba bước trước khi làm lab gồm kiểm tra danh tính, Region và ngân sách. Lệnh STS cho biết tài khoản và danh tính đang dùng. Tôi kiểm tra Region riêng bằng `aws configure list`.
- Cảnh báo ngân sách giúp tôi phát hiện chi phí phát sinh. Cuối buổi, tôi vẫn cần chủ động kiểm tra và dọn tài nguyên.
- Tôi dùng cùng một mẫu ghi chép cho các buổi sau. Mỗi tài nguyên có thông tin về tài khoản, Region, mục đích sử dụng và cách kiểm tra sau khi dọn dẹp. Nhờ đó, khi mở lại một bài thực hành, tôi biết cần khôi phục cấu hình nào.
