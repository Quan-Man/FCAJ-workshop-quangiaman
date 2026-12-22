---
title: "Tạo và cấu hình IAM Execution Roles"
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

### Giới thiệu

Khi thực thi, mỗi Lambda Function sử dụng một IAM Execution Role để truy cập các dịch vụ AWS. Trong LostLink, mỗi Function Backend có Role riêng. Một số Function AI dùng chung Role, nên chỉ cần tạo mỗi Role một lần.

### Cấu hình triển khai

| Thành phần | Số lượng |
| --- | --- |
| Lambda Functions | 20 |
| IAM Execution Roles | 16 |
| Loại AWS Managed Policy | 2 |
| Tên Inline Policy khác nhau | 13 |
| Tổng số Inline Policy trên các Role | 20 |

Mỗi Inline Policy được tính một lần trên mỗi Role chứa Policy đó. Nhóm Backend có 9, nhóm AI có 3, nhóm đồng bộ và thông báo có 8.

#### AWS Managed Policies

| AWS Managed Policy | Mục đích |
| --- | --- |
| `AWSLambdaBasicExecutionRole` | Ghi nhật ký Lambda vào CloudWatch Logs. |
| `PowerUserAccess` | Cấp quyền truy cập rộng cho các Role xử lý AI. |

Các Role AI vẫn dùng `PowerUserAccess`, nên hệ thống chưa áp dụng đầy đủ nguyên tắc đặc quyền tối thiểu (Least Privilege).

#### Inline Policies

| Inline Policy | Mục đích |
| --- | --- |
| `LostLinkAppDataAccess` | Truy cập DynamoDB và S3 theo nghiệp vụ của từng Function. |
| `LostLinkClaimHandoverRead` | Đọc thông tin đối sánh. |
| `LostLinkReportSyncDataAccess` | Đồng bộ hình ảnh và dữ liệu. |
| `LostLinkCrossAccountStreamRead` | Đọc DynamoDB Streams của `lostfound-app-Reports`. |
| `LostLinkDynamoDBStreamAccess` | Đọc DynamoDB Streams của `lost-link-ai-processing-lab`. |
| `LostLinkProcessingAccess` | Đọc ảnh, gọi Bedrock, ghi vector và cập nhật DynamoDB. |
| `LostLinkIndexImageAccess` | Tạo và lưu embedding hình ảnh. |
| `LostLinkNotificationApiAccess` | Truy vấn và cập nhật thông báo. |
| `LostLinkWebSocketConnectionAccess` | Quản lý kết nối WebSocket. |
| `LostLinkWsNotificationAccess` | Đọc kết quả đối sánh và gửi thông báo. |
| `LostLinkNotificationsWrite` | Ghi lịch sử thông báo. |
| `LostLinkNotificationsWriteV1` | Ghi lịch sử thông báo. |
| `CreateWebSocketTicket` | Tạo WebSocket Ticket. |

- Phạm vi `Resource` của `LostLinkAppDataAccess` thay đổi theo Role.
- `LostLinkNotificationsWrite` và `LostLinkNotificationsWriteV1` có nội dung JSON giống nhau nhưng được tính là hai Inline Policy.
- `LostLinkCrossAccountStreamRead` hiện tham chiếu tài nguyên trong cùng tài khoản AWS.

#### Backend

Cả 8 Role đều dùng `AWSLambdaBasicExecutionRole` và `LostLinkAppDataAccess`. Tên Role có dạng `LostLinkAppRole-<FunctionName>`.

| Lambda Function | Execution Role | Inline Policy bổ sung |
| --- | --- | --- |
| `lostlink-app-api` | `LostLinkAppRole-lostlink-app-api` | — |
| `lostlink-app-claim-actions` | `LostLinkAppRole-lostlink-app-claim-actions` | — |
| `lostlink-app-claims` | `LostLinkAppRole-lostlink-app-claims` | `LostLinkClaimHandoverRead` |
| `lostlink-app-close-report` | `LostLinkAppRole-lostlink-app-close-report` | — |
| `lostlink-app-confirm-handover` | `LostLinkAppRole-lostlink-app-confirm-handover` | — |
| `lostlink-app-me` | `LostLinkAppRole-lostlink-app-me` | — |
| `lostlink-app-report-images` | `LostLinkAppRole-lostlink-app-report-images` | — |
| `lostlink-app-reports` | `LostLinkAppRole-lostlink-app-reports` | — |

#### AI

Tất cả Role trong nhóm dùng `PowerUserAccess`.

| Execution Role | Lambda Functions | Inline Policies |
| --- | --- | --- |
| `PowerUser-lambda-1` | `lost-link-processing-v2`, `lost-link-search-image` | `LostLinkDynamoDBStreamAccess`, `LostLinkProcessingAccess` |
| `PowerUser-lambda-2` | `lost-link-search-text`, `lost-link-automatic-matching`, `lost-link-ui-matches`, `lost-link-ui-reports` | Không có |
| `PowerUserRole` | `lost-link-index-image` | `LostLinkIndexImageAccess` |

#### Đồng bộ và thông báo

Tất cả Role trong nhóm dùng `AWSLambdaBasicExecutionRole`.

| Execution Role | Lambda Functions | Inline Policies |
| --- | --- | --- |
| `LostLinkReportSyncRole` | `lost-link-report-sync` | `LostLinkCrossAccountStreamRead`, `LostLinkReportSyncDataAccess` |
| `LostLinkNotificationApiRole` | `lost-link-notification-api` | `LostLinkNotificationApiAccess` |
| `LostLinkWsConnectionsRole` | `lost-link-ws-connections` | `LostLinkWebSocketConnectionAccess` |
| `LostLinkWsNotificationRole` | `lost-link-ws-notification` | `LostLinkNotificationsWrite`, `LostLinkNotificationsWriteV1`, `LostLinkWsNotificationAccess` |
| `LostLinkWsTicketLambdaRole` | `lost-link-ws-ticket` | `CreateWebSocketTicket` |

### Các bước thực hiện

1. Truy cập **IAM → Roles → Create role**.
2. Chọn **AWS service** ở phần **Trusted entity type** và **Lambda** ở phần **Use case**.
3. Gắn AWS Managed Policy tương ứng với nhóm Role trong bảng cấu hình.
4. Nhập **Role name** đúng theo bảng ánh xạ.
5. Kiểm tra thông tin và chọn **Create role**.
6. Mở Role vừa tạo. Với `PowerUser-lambda-2`, chuyển thẳng đến bước 9 vì Role này không có Inline Policy.
7. Trong tab **Permissions**, chọn **Add permissions → Create inline policy**.
8. Chọn **JSON**, nhập nội dung Policy đã đối chiếu cho đúng Role, kiểm tra quyền, đặt tên theo bảng và chọn **Create policy**. Lặp lại bước 7-8 cho từng Inline Policy của Role.
9. Trong **Permissions**, đối chiếu AWS Managed Policy và danh sách Inline Policies với bảng cấu hình. Kiểm tra **Trust relationships** để xác nhận Lambda có thể đảm nhận Role.
10. Lặp lại quy trình cho các Role còn lại. Với Role dùng chung, đối chiếu tất cả Lambda Functions trong cùng một dòng.

### Hình ảnh triển khai

#### Cấu hình IAM Execution Role

![Tạo IAM Execution Role](../../../images/5-Workshop/5.3/iam-create-role.png)

#### Cấu hình Inline Policy

![Cấu hình Inline Policy](../../../images/5-Workshop/5.3/iam-inline-policy-json.png)

#### Kiểm tra quyền của Execution Role

![IAM Role Permissions](../../../images/5-Workshop/5.3/iam-role-permissions.png)

#### Kết quả triển khai

![Danh sách IAM Roles của LostLink](../../../images/5-Workshop/5.3/iam-roles-list.png)
