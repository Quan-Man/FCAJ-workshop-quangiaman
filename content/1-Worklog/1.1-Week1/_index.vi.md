---
title: "Worklog Tuần 1"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

- Làm quen với AWS Console và CLI trên cùng một tài khoản thực hành.
- Trước khi tạo tài nguyên, tôi muốn xác định được danh tính đang sử dụng, khu vực triển khai và nơi theo dõi chi phí.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| Thứ Năm | **Thiết lập tài khoản thực hành**<br>Tôi dùng bài toán đặt một máy chủ tại Singapore để phân biệt phạm vi của từng tài nguyên. Tôi chọn Region trên Console, mở danh sách Availability Zone rồi ghi lại vị trí của subnet và máy ảo trên sơ đồ. Sau đó, tôi rà soát MFA, cách đăng nhập cho công việc hằng ngày và nơi theo dõi chi phí. Với mỗi dịch vụ, tôi ghi rõ thao tác nào có thể tạo tài nguyên tính phí. | 01/10/2026 | 01/10/2026 | [Hạ tầng AWS](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html)<br>[Bảo mật IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[Learn AWS IAM in less than 10 minutes](https://www.youtube.com/watch?v=9Pk2J_5qnlk) (YouTube · AWS Developers) |
| Thứ Sáu | **Kiểm tra trước khi chạy lệnh**<br>Trên Windows, tôi mở PowerShell mới sau khi cài CLI và kiểm tra lệnh mà hệ thống nhận diện. Tôi so sánh ARN của phiên làm việc với vai trò dự kiến, sau đó xem nguồn cung cấp Region cho CLI. Để chuẩn bị cho những tuần sau, tôi đặt ngưỡng cảnh báo ngân sách và ghi lại nơi kiểm tra các tài nguyên còn hoạt động trước khi đăng xuất. | 02/10/2026 | 02/10/2026 | [Cài AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)<br>[Danh tính CLI](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)<br>[Tạo ngân sách](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) |

### Kết quả đạt được tuần 1:

- Tôi ghi lại ba bước trước khi làm lab gồm kiểm tra danh tính, Region và ngân sách. Lệnh STS cho biết tài khoản và danh tính đang dùng. Tôi kiểm tra Region riêng bằng `aws configure list`.
- Cảnh báo ngân sách giúp tôi phát hiện chi phí phát sinh. Cuối buổi, tôi vẫn cần chủ động kiểm tra và dọn tài nguyên.

**Ba câu hỏi trước khi tạo tài nguyên**

| Tình huống | Cách kiểm tra |
| --- | --- |
| Danh tính nào đang chạy lệnh? | `aws sts get-caller-identity` trả về Account và ARN để đối chiếu với phiên mong muốn. |
| Tài nguyên sẽ nằm ở đâu? | `aws configure list` cho biết Region và nguồn cấu hình hiện hành. Kiểm tra thêm tham số riêng của lệnh. |
| Khi nào cần kiểm tra chi phí? | Xem ngân sách trước lab, kiểm tra tài nguyên sau lab và xem lại số liệu khi hệ thống cập nhật. |
