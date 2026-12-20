---
title: "Tạo Amazon S3 Bucket"
weight: 1
chapter: false
pre: "<b>5.2.1. </b>"
---
### Cấu hình triển khai

Hệ thống LostLink sử dụng hai Amazon S3 General Purpose Buckets tại Region Asia Pacific (Sydney) để lưu trữ hình ảnh bài đăng và dữ liệu phục vụ xử lý AI.

| **Thông số** | **Bucket 1** | **Bucket 2** |
| --- | --- | --- |
| Bucket Name | `lost-link-data` | `lostfound-app-images-143795941068` |
| AWS Region | `ap-southeast-2` | `ap-southeast-2` |
| Bucket Type | General purpose | General purpose |
| Object Ownership | Bucket owner enforced | Bucket owner enforced |
| ACLs | Disabled | Disabled |
| Block all public access | Enabled | Enabled |
| Bucket Versioning | Disabled | Disabled |
| Default Encryption | SSE-S3 (AES256) | SSE-S3 (AES256) |
| SSE-C | Blocked | Blocked |
| Bucket Key Enabled | True | False |
| Bucket ARN | `arn:aws:s3:::lost-link-data` | `arn:aws:s3:::lostfound-app-images-143795941068` |

### Chức năng của các Bucket

- `lostfound-app-images-143795941068`: Lưu trữ hình ảnh được tải lên từ ứng dụng LostLink.
- `lost-link-data`: Lưu trữ dữ liệu hình ảnh phục vụ quá trình xử lý AI, tạo embedding và tìm kiếm tương đồng.

Hai bucket được kết nối thông qua Lambda `lost-link-report-sync` để đồng bộ dữ liệu hình ảnh giữa phân hệ Backend và phân hệ AI.

### Các bước thực hiện

1. Truy cập Amazon S3 và chọn **Create bucket**.
2. Chọn AWS Region: **Asia Pacific (Sydney)**.
3. Chọn Bucket type: **General purpose**.
4. Nhập Bucket name theo bảng cấu hình triển khai.
5. Tại Object Ownership, chọn **ACLs disabled (Bucket owner enforced)**.
6. Tích chọn **Block all public access**.
7. Tại Bucket Versioning, chọn **Disable**.
8. Tại Default encryption, chọn **Server-side encryption with Amazon S3 managed keys (SSE-S3)**.
9. Chọn **Create bucket**.
10. Lặp lại các bước trên để tạo Bucket thứ hai.
11. Kiểm tra thông tin của hai Bucket đã tạo.

### Hình ảnh triển khai

#### 1. Cấu hình Bucket và Object Ownership

![Cấu hình Bucket và Object Ownership](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.1/evidence-04.png)

#### 2. Cấu hình bảo mật và lưu trữ

![Block Public Access, Versioning và Encryption](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.1/evidence-02.png)

#### 3. Kết quả tạo S3 Buckets

![Danh sách S3 Buckets của LostLink](/fcj-workshop-quangiaman/static/images/5-Workshop/5.2.1/evidence-03.png)
