---
title: "Các dịch vụ AWS sử dụng"
weight: 4
chapter: false
pre: "<b>5.1.4. </b>"
---

| **Dịch vụ**                        | **Vai trò**              | **Ứng dụng trong hệ thống** |
| ---------------------------------- | ------------------------ | --------------------------- |
| AWS IAM                            | Quản lý quyền truy cập   | Phân quyền cho người dùng và các Lambda Functions thông qua IAM Roles và Policies. |
| Amazon S3                          | Lưu trữ đối tượng        | Lưu trữ hình ảnh bài đăng và dữ liệu phục vụ xử lý AI thông qua 2 Object Buckets. |
| Amazon DynamoDB                    | Cơ sở dữ liệu            | Lưu thông tin bài đăng, kết quả đối sánh, thông báo, kết nối và yêu cầu nhận lại đồ vật. |
| DynamoDB Streams                   | Xử lý sự kiện            | Kích hoạt Lambda khi dữ liệu thay đổi để đồng bộ, xử lý AI, đối sánh và thông báo. |
| Amazon Cognito                     | Xác thực người dùng      | Quản lý đăng ký, đăng nhập và xác thực người dùng bằng JWT Token. |
| AWS Lambda                         | Xử lý nghiệp vụ          | Thực hiện các chức năng Backend, đồng bộ dữ liệu, xử lý AI, tìm kiếm và thông báo. |
| Amazon API Gateway – HTTP API      | Giao tiếp Backend        | Tiếp nhận và chuyển tiếp yêu cầu từ Frontend đến Lambda. |
| Amazon API Gateway – WebSocket API | Thông báo thời gian thực | Quản lý kết nối và hỗ trợ gửi thông báo đối sánh đến người dùng. |
| Amazon Bedrock                     | Trí tuệ nhân tạo         | Sử dụng Nova Lite và Nova Multimodal Embeddings để phân tích hình ảnh và tạo embedding. |
| Amazon S3 Vectors                  | Lưu trữ vector           | Lưu trữ vector embedding 1024 chiều, phục vụ tìm kiếm tương đồng và đối sánh tự động. |
| AWS Amplify Hosting                | Triển khai Frontend      | Lưu trữ và phân phối ứng dụng web React và TypeScript. |
| Amazon CloudWatch                  | Giám sát hệ thống        | Thu thập nhật ký, theo dõi chỉ số hoạt động và hỗ trợ phát hiện lỗi. |
| AWS Budgets                        | Quản lý chi phí          | Thiết lập ngân sách hàng tháng và cảnh báo khi chi phí thực tế hoặc chi phí dự báo vượt ngưỡng được cấu hình. |

### Cấu hình quyền truy cập

1. Truy cập AWS IAM.
2. Kiểm tra danh tính và quyền của tài khoản hiện tại.
3. Kiểm tra quyền sử dụng các dịch vụ AWS.
4. Kiểm tra các giới hạn SCP.
5. Xác định quyền cần thiết cho từng thành viên.

#### IAM Role của tài khoản triển khai

Tài khoản AWS triển khai LostLink sử dụng IAM Role `AccountFullAccessRole` để tạo, cấu hình và quản lý các tài nguyên của hệ thống.

| **Thông số** | **Giá trị** |
| ------------ | ----------- |
| IAM Role | `AccountFullAccessRole` |
| Managed Policy | `AdministratorAccess` |
| Inline Policies | Không có |
| Phương thức truy cập | Assume Role |
| Max Session Duration | 12 giờ |

![IAM Role Permissions](..//fcj-workshop-quangiaman/static/images/5-workshop/5.1.4/evidence-02.png)

Tài khoản triển khai và [Execution Role của Lambda](../../5.3-iam/) có phạm vi quyền riêng. LostLink dùng hai nhóm Amazon Cognito `Admin` và `User` để phân quyền người dùng ứng dụng.
