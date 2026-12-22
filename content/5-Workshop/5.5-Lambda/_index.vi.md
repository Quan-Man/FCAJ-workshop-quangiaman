---
title: "Tạo và cấu hình Lambda Functions"
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

### Cấu hình triển khai

Hệ thống LostLink sử dụng 20 AWS Lambda Functions tại Region Asia Pacific (Sydney) - `ap-southeast-2`. Tất cả Functions sử dụng architecture `x86_64`. Các Function sử dụng [16 IAM Execution Roles](../5.3-iam/).

#### Backend và xử lý nghiệp vụ

| **Function name** | **Runtime** | **Memory (MB)** | **Timeout (s)** | **Execution Role** |
| --- | --- | ---: | ---: | --- |
| `lostlink-app-api` | Python 3.12 | 128 | 10 | `LostLinkAppRole-lostlink-app-api` |
| `lostlink-app-reports` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-reports` |
| `lostlink-app-report-images` | Python 3.13 | 512 | 20 | `LostLinkAppRole-lostlink-app-report-images` |
| `lostlink-app-claims` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-claims` |
| `lostlink-app-claim-actions` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-claim-actions` |
| `lostlink-app-close-report` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-close-report` |
| `lostlink-app-confirm-handover` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-confirm-handover` |
| `lostlink-app-me` | Python 3.13 | 128 | 10 | `LostLinkAppRole-lostlink-app-me` |

#### Đồng bộ dữ liệu, xử lý AI và tìm kiếm

| **Function name** | **Runtime** | **Memory (MB)** | **Timeout (s)** | **Execution Role** |
| --- | --- | ---: | ---: | --- |
| `lost-link-report-sync` | Python 3.13 | 512 | 60 | `LostLinkReportSyncRole` |
| `lost-link-processing-v2` | Python 3.13 | 512 | 150 | `PowerUser-lambda-1` |
| `lost-link-index-image` | Python 3.13 | 128 | 30 | `PowerUserRole` |
| `lost-link-search-text` | Python 3.13 | 256 | 25 | `PowerUser-lambda-2` |
| `lost-link-search-image` | Python 3.13 | 128 | 30 | `PowerUser-lambda-1` |
| `lost-link-automatic-matching` | Python 3.13 | 256 | 60 | `PowerUser-lambda-2` |
| `lost-link-ui-reports` | Python 3.13 | 256 | 25 | `PowerUser-lambda-2` |
| `lost-link-ui-matches` | Python 3.13 | 256 | 15 | `PowerUser-lambda-2` |

#### Quản lý kết nối và thông báo

| **Function name** | **Runtime** | **Memory (MB)** | **Timeout (s)** | **Execution Role** |
| --- | --- | ---: | ---: | --- |
| `lost-link-ws-connections` | Python 3.13 | 256 | 30 | `LostLinkWsConnectionsRole` |
| `lost-link-ws-notification` | Python 3.15 | 256 | 30 | `LostLinkWsNotificationRole` |
| `lost-link-ws-ticket` | Python 3.13 | 256 | 15 | `LostLinkWsTicketLambdaRole` |
| `lost-link-notification-api` | Python 3.13 | 256 | 15 | `LostLinkNotificationApiRole` |

#### Cấu hình mã nguồn

Cả 20 Lambda Functions dùng gói ZIP và không sử dụng Lambda Layers.

Có 19 Lambda Functions sử dụng Handler `lambda_function.lambda_handler`. Riêng Function `lostlink-app-report-images` sử dụng Handler `images.lambda_handler`.

### Tạo Lambda Functions

1. Truy cập AWS Lambda.
2. Chọn Functions → Create function.
3. Chọn Author from scratch.
4. Nhập Function name theo bảng cấu hình triển khai.
5. Lựa chọn Runtime tương ứng.
6. Tại Architecture, chọn `x86_64`.
7. Tại Execution role, chọn Use an existing role và lựa chọn IAM Execution Role tương ứng.
8. Chọn Create function.
9. Tại Configuration → General configuration, chọn Edit.
10. Cấu hình Memory và Timeout theo bảng thông số triển khai.
11. Chọn Save.
12. Lặp lại các bước trên cho các Lambda Functions còn lại.

### Cập nhật mã nguồn Lambda

Triển khai mã nguồn Backend, xử lý AI và thông báo từ repository của LostLink.

1. Chọn Lambda Function cần triển khai.
2. Mở tab Code.
3. Chuẩn bị mã nguồn và dependencies tương ứng.
4. Cập nhật mã nguồn trực tiếp hoặc tải lên gói triển khai ZIP theo cách đóng gói của từng Function.
5. Tại Runtime settings, kiểm tra và cấu hình Handler theo bảng thông số triển khai.
6. Hoàn tất triển khai mã nguồn.
7. Kiểm tra kết quả triển khai.
8. Lặp lại đối với các Lambda Functions còn lại.

Với mỗi Lambda Function, kiểm tra đường dẫn mã nguồn, dependencies và cách đóng gói. Sau khi triển khai, đối chiếu phiên bản mã trên Lambda với phiên bản đã chọn trong repository.

### Cấu hình Environment Variables

Environment Variables giúp Lambda nhận thông tin cấu hình và kết nối với các tài nguyên AWS trong quá trình thực thi.

Hệ thống LostLink có 15 Lambda Functions sử dụng Environment Variables và 5 Lambda Functions không cấu hình biến môi trường.

#### Backend và xử lý nghiệp vụ

| **Lambda Function** | **Key** | **Value** |
| --- | --- | --- |
| `lostlink-app-api` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| | `S3_BUCKET_NAME` | `lostfound-app-images-143795941068` |
| | `PRESIGNED_URL_EXPIRATION` | `300` |
| `lostlink-app-reports` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-report-images` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| | `IMAGES_BUCKET` | `lostfound-app-images-143795941068` |
| `lostlink-app-claims` và `lostlink-app-claim-actions` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `CLAIMS_TABLE` | `lostfound-app-Claims` |
| | `MATCHES_TABLE` | `lostfound-app-Matches` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-close-report` | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-confirm-handover` | `CLAIMS_TABLE` | `lostfound-app-Claims` |
| | `MATCHES_TABLE` | `lostfound-app-Matches` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |
| `lostlink-app-me` | `ACTIVITY_TABLE` | `lostfound-app-Activity` |
| | `CLAIMS_TABLE` | `lostfound-app-Claims` |
| | `REPORTS_TABLE` | `lostfound-app-Reports` |

#### Đồng bộ dữ liệu và xử lý AI

| **Lambda Function** | **Key** | **Value** |
| --- | --- | --- |
| `lost-link-report-sync` | `DRY_RUN` | `false` |
| | `SOURCE_ACCOUNT` | `143795941068` |
| | `SOURCE_BUCKET` | `lostfound-app-images-143795941068` |
| | `SOURCE_STREAM_ARN` | `arn:aws:dynamodb:ap-southeast-2:143795941068:table/lostfound-app-Reports/stream/2026-12-19T14:52:54.281` |
| | `TARGET_BUCKET` | `lost-link-data` |
| | `TARGET_TABLE` | `lost-link-ai-processing-lab` |
| `lost-link-search-text` | `AI_DEMO_ALLOWED_SUB` | Định danh người dùng (đã ẩn) |
| | `MIN_IMAGE_SIMILARITY` | `0.65` |
| | `MIN_TEXT_SIMILARITY` | `0.30` |
| `lost-link-automatic-matching` | `MATCH_THRESHOLD` | `0.40` |
| `lost-link-ui-matches` và `lost-link-ui-reports` | `AI_DEMO_ALLOWED_SUB` | Định danh người dùng (đã ẩn) |

#### Quản lý kết nối và thông báo

| **Lambda Function** | **Key** | **Value** |
| --- | --- | --- |
| `lost-link-ws-notification` | `CALLBACK_URL` | `https://0697y83j2a.execute-api.ap-southeast-2.amazonaws.com/production` |
| | `CONNECTIONS_TABLE` | `lost-link-ws-connections-lab` |
| | `MATCHES_TABLE` | `lost-link-matches-lab` |
| | `NOTIFICATIONS_TABLE` | `lost-link-notifications` |
| | `REPORTS_TABLE` | `lost-link-ai-processing-lab` |
| `lost-link-notification-api` | `COGNITO_CLIENT_ID` | `3k3bvablebclrr59ht207qe8kq` |
| | `COGNITO_ISSUER` | `https://cognito-idp.ap-southeast-2.amazonaws.com/ap-southeast-2_QQNI6E8eK` |
| | `COGNITO_REGION` | `ap-southeast-2` |
| | `NOTIFICATIONS_TABLE` | `lost-link-notifications` |

#### Lambda Functions không sử dụng Environment Variables

- `lost-link-search-image`
- `lost-link-processing-v2`
- `lost-link-index-image`
- `lost-link-ws-connections`
- `lost-link-ws-ticket`

#### Các bước thực hiện

1. Truy cập AWS Lambda và lựa chọn Function cần cấu hình.
2. Chọn Configuration → Environment variables.
3. Chọn Edit.
4. Chọn Add environment variable.
5. Nhập Key và Value tương ứng theo bảng cấu hình triển khai.
6. Chọn Save.
7. Kiểm tra các Environment Variables vừa cấu hình.
8. Lặp lại đối với các Lambda Functions còn lại có sử dụng Environment Variables.

Khi triển khai lại hệ thống, sử dụng tên tài nguyên, AWS Account ID, ARN, User Pool ID, App Client ID và endpoint của môi trường mới.

- Đối với `SOURCE_STREAM_ARN`, cập nhật Stream ARN sau khi kích hoạt DynamoDB Streams.
- Đối với `CALLBACK_URL`, cập nhật endpoint HTTPS sau khi hoàn thành cấu hình WebSocket API và Stage tại Amazon API Gateway.
- Đối với `AI_DEMO_ALLOWED_SUB`, sử dụng định danh người dùng phù hợp với mã nguồn triển khai và không công khai giá trị này trong tài liệu.

Sau khi hoàn thành cấu hình, [kiểm thử Lambda Functions tại mục 5.9](../5.9-monitoring-and-testing/#lambda-tests).

### Hình ảnh triển khai

#### Cấu hình tạo Lambda Function

![Cấu hình tạo Lambda Function](../../../images/5-Workshop/5.5/lambda-create-function.png)

#### Cấu hình Memory và Timeout

![Cấu hình Memory và Timeout](../../../images/5-Workshop/5.5/lambda-general-configuration.png)

#### Mã nguồn Lambda

![Mã nguồn Lambda](../../../images/5-Workshop/5.5/lambda-code-source.png)

#### Cấu hình Runtime và Handler

![Cấu hình Runtime và Handler](../../../images/5-Workshop/5.5/lambda-runtime-handler.png)

#### Cấu hình Environment Variables

![Cấu hình Environment Variables](../../../images/5-Workshop/5.5/lambda-environment-variables.png)

#### Kết quả triển khai Lambda Functions

![Danh sách Lambda Functions của LostLink](../../../images/5-Workshop/5.5/lambda-functions-list.png)
