---
title: "Tạo các DynamoDB Tables"
weight: 2
chapter: false
pre: "<b>5.2.2. </b>"
---
### Cấu hình triển khai

Hệ thống LostLink sử dụng Amazon DynamoDB tại Region Asia Pacific (Sydney) với chế độ On-demand để lưu trữ dữ liệu nghiệp vụ và dữ liệu phục vụ xử lý AI.

#### Cấu hình chung

| **Thông số** | **Giá trị** |
| --- | --- |
| AWS Region | `ap-southeast-2` |
| Capacity Mode | On-demand (PAY_PER_REQUEST) |
| Key Data Type | String |
| Số lượng Tables | 9 |
| Global Secondary Indexes (GSI) | 5 |
| Local Secondary Indexes (LSI) | 0 |
| Tables có DynamoDB Streams | 3 |

#### Cấu hình DynamoDB Tables

| **Table Name** | **Partition Key** | **Sort Key** | **Stream View Type** |
| --- | --- | --- | --- |
| `lost-link-ai-processing-lab` | `report_id` | — | NEW_IMAGE |
| `lost-link-matches-lab` | `match_id` | — | KEYS_ONLY |
| `lost-link-notifications` | `recipient_sub` | `notification_id` | Disabled |
| `lost-link-reports-lab` | `pk` | — | Disabled |
| `lost-link-ws-connections-lab` | `pk` | — | Disabled |
| `lostfound-app-Activity` | `userId` | `activitySK` | Disabled |
| `lostfound-app-Claims` | `PK` | `SK` | Disabled |
| `lostfound-app-Matches` | `matchId` | — | Disabled |
| `lostfound-app-Reports` | `reportId` | — | NEW_AND_OLD_IMAGES |

#### Cấu hình Global Secondary Indexes

| **Table Name** | **Index Name** | **Partition Key** | **Sort Key** | **Projection Type** |
| --- | --- | --- | --- | --- |
| `lost-link-ws-connections-lab` | `user-sub-index` | `user_sub` | — | KEYS_ONLY |
| `lostfound-app-Claims` | `ByClaimant` | `claimantId` | `claimantSK` | KEYS_ONLY |
| `lostfound-app-Claims` | `ByReport` | `reportId` | `reportSK` | KEYS_ONLY |
| `lostfound-app-Reports` | `ByOwner` | `ownerId` | `ownerSK` | ALL |
| `lostfound-app-Reports` | `ByFeed` | `feedPK` | `feedSK` | ALL |

### Các bước thực hiện

1. Truy cập Amazon DynamoDB.
2. Chọn **Tables → Create table**.
3. Nhập **Table name** theo bảng cấu hình triển khai.
4. Cấu hình **Partition key** với kiểu dữ liệu String.
5. Cấu hình **Sort key** với kiểu dữ liệu String nếu bảng có sử dụng.
6. Tại **Table settings**, chọn **Customize settings** và thiết lập Capacity mode là **On-demand**.
7. Chọn **Create table**.
8. Cấu hình **Global Secondary Indexes (GSI)** đối với các bảng có sử dụng index theo bảng cấu hình triển khai.
9. Kiểm tra trạng thái Table và Indexes đã chuyển sang **Active**.
10. Lặp lại các bước trên với thông số tương ứng của các bảng còn lại trong hệ thống LostLink.
### Hình ảnh triển khai

#### Cấu hình DynamoDB Table

![Cấu hình DynamoDB Table](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.2/dynamodb-create-table.png)

#### Cấu hình Global Secondary Indexes

![Cấu hình Global Secondary Indexes](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.2/dynamodb-global-secondary-indexes.png)

#### Kết quả tạo DynamoDB Tables

![Danh sách DynamoDB Tables của LostLink](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.2/dynamodb-tables-list.png)
