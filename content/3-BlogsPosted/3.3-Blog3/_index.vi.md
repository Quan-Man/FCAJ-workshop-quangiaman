---
title: "Blog 3"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# DỮ LIỆU ĐỊA LÝ THAY ĐỔI THEO THỜI GIAN: THIẾT KẾ KIẾN TRÚC QUẢN LÝ ĐỊA GIỚI VÀ VỊ TRÍ TRÊN AWS

Trong các hệ thống thương mại điện tử, logistics, du lịch và phân tích thị trường, dữ liệu địa lý đóng vai trò quan trọng trong việc xác định vị trí, phân loại khu vực và phân tích dữ liệu theo không gian.

Tuy nhiên, các đơn vị hành chính, tên địa phương và ranh giới địa lý có thể thay đổi theo thời gian. Việc ghi đè dữ liệu cũ bằng thông tin mới có thể làm mất giá trị lịch sử và ảnh hưởng đến tính chính xác của kết quả phân tích.

Bài viết đề xuất kiến trúc quản lý dữ liệu địa lý trên AWS, kết hợp xử lý dữ liệu không gian và quản lý lịch sử thay đổi nhằm đảm bảo tính nhất quán của dữ liệu.

### Các điểm chính cần nắm:

* **Spatiotemporal Data Modeling:** Kết hợp thông tin không gian và thời gian để quản lý vị trí, địa giới và các phiên bản dữ liệu địa lý.

* **Slowly Changing Dimension Type 2 (SCD Type 2):** Lưu trữ các phiên bản dữ liệu cùng thời gian hiệu lực thay vì ghi đè thông tin cũ.

* **Spatial Join:** Xác định đơn vị hành chính của địa điểm dựa trên tọa độ và ranh giới địa lý.

* **Amazon EventBridge và AWS Step Functions:** Lập lịch, điều phối và tự động hóa pipeline cập nhật dữ liệu.

* **AWS Lambda và AWS Glue:** Thu thập, chuẩn hóa, phát hiện thay đổi và xử lý dữ liệu không gian.

* **Amazon Location Service:** Làm giàu thông tin địa điểm thông qua Geocoding, Reverse Geocoding và tìm kiếm địa điểm.

* **Amazon S3 và Apache Iceberg:** Lưu trữ dữ liệu, quản lý phiên bản và hỗ trợ truy vấn các snapshot lịch sử còn được lưu giữ.

* **Amazon Athena:** Phân tích dữ liệu lịch sử theo các phiên bản địa giới hành chính khác nhau.

* **Amazon RDS for PostgreSQL kết hợp PostGIS:** Lưu trữ, lập chỉ mục và phục vụ các truy vấn không gian của ứng dụng.

### Luồng xử lý của hệ thống:

* Thu thập và phát hiện các thay đổi của dữ liệu địa lý.
* Chuẩn hóa và bổ sung thông tin địa điểm.
* Quản lý lịch sử thay đổi bằng SCD Type 2.
* Cập nhật quan hệ giữa địa điểm và địa giới thông qua Spatial Join.
* Lưu trữ dữ liệu phân tích trên Amazon S3 và Apache Iceberg.
* Đồng bộ dữ liệu sang PostgreSQL/PostGIS để phục vụ ứng dụng.
* Khai thác dữ liệu thông qua Amazon Athena và Amazon API Gateway.

Kiến trúc này đặc biệt hữu ích đối với các hệ thống cần quản lý dữ liệu địa lý trong thời gian dài. Ví dụ, sau khi Hà Giang và Tuyên Quang được sáp nhập, hệ thống vẫn có thể phân tích dữ liệu theo hai tỉnh trước đây hoặc tổng hợp theo địa giới hành chính mới mà không cần ghi đè dữ liệu lịch sử.

Ngoài ra, việc áp dụng Incremental Processing, Spatial Indexing, Selective Enrichment và Partition Pruning giúp tối ưu hiệu năng xử lý và chi phí vận hành trên AWS.

### Hình ảnh bài viết

![Bài viết về quản lý dữ liệu địa lý trên AWS](blog-3.jpg)

### Liên kết bài viết

[Bài viết được đăng tải trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2370543403710618/)

![Bài viết trên Facebook](prove-blog.png)

### Tài liệu tham khảo

* [Nghị quyết số 202/2025/QH15 về sắp xếp đơn vị hành chính cấp tỉnh](https://vanban.chinhphu.vn/default.aspx?classid=1&docid=213930&orggroupid=1&pageid=27160)
* [Implement Slowly Changing Dimensions Type 2 using Apache Iceberg](https://aws.amazon.com/blogs/big-data/implement-historical-record-lookup-and-slowly-changing-dimensions-type-2-using-apache-iceberg/)
* [Amazon S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html)
* [AWS Step Functions Integration with AWS Glue](https://docs.aws.amazon.com/step-functions/latest/dg/connect-glue.html)
* [Amazon Location Service Places](https://docs.aws.amazon.com/location/latest/developerguide/places.html)
* [Managing Spatial Data with PostGIS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.PostGIS.html)
* [Querying Geospatial Data in Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/querying-geospatial-data.html)

