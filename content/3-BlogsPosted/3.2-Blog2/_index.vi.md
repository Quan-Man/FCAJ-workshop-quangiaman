---
title: "Blog 2"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# XỬ LÝ CÁC DỮ LIỆU TRONG HỆ THỐNG STREAMING VỚI APACHE FLINK TRÊN AWS

**Ngày đăng:** 14/12/2026

## Tổng quan

Trong các hệ thống xử lý dữ liệu thời gian thực (Real-time Data Processing), dữ liệu được tạo ra liên tục từ nhiều nguồn khác nhau như thiết bị IoT, ứng dụng di động, giao dịch điện tử và log từ các hệ thống giám sát. Do độ trễ mạng, sự khác biệt về tốc độ truyền tải và quá trình gửi lại dữ liệu, thứ tự các event đến hệ thống có thể khác với thứ tự phát sinh thực tế. Điều này ảnh hưởng đến tính chính xác của các kết quả tổng hợp và phân tích theo thời gian.

Bài viết giới thiệu phương pháp xử lý dữ liệu Streaming bằng cách kết hợp Amazon Kinesis Data Streams, Amazon Managed Service for Apache Flink và Amazon S3.

## Các khái niệm quan trọng

* **Event Time:** Thời điểm event thực tế phát sinh tại nguồn dữ liệu.
* **Processing Time:** Thời điểm event được xử lý trong hệ thống.
* **Windowing:** Chia luồng dữ liệu liên tục thành các nhóm theo khoảng thời gian xác định để thực hiện tổng hợp và phân tích.
* **Watermark:** Theo dõi tiến độ Event Time và giúp xác định thời điểm một Window có thể xuất kết quả.
* **Allowed Lateness:** Cho phép Window tiếp nhận các event đến muộn và cập nhật kết quả tổng hợp trong khoảng thời gian được cấu hình.
* **Side Output:** Chuyển các event đến quá muộn, vượt quá phạm vi Allowed Lateness, sang một luồng dữ liệu riêng để kiểm tra hoặc tái xử lý.

Việc kết hợp các cơ chế trên giúp Apache Flink xử lý dữ liệu dựa trên thời điểm thực tế event xuất hiện, đồng thời cân bằng giữa độ trễ xử lý, mức độ đầy đủ của dữ liệu và tài nguyên hệ thống.

## Kiến trúc hệ thống trên AWS

Kiến trúc đề xuất sử dụng ba dịch vụ AWS chính, tương ứng với các tầng thu nhận, xử lý và lưu trữ dữ liệu.

### Amazon Kinesis Data Streams

* Thu nhận dữ liệu Streaming liên tục từ nhiều nguồn khác nhau.
* Phân phối các bản ghi vào các Shard dựa trên Partition Key.
* Cho phép nhiều tiến trình đọc và xử lý dữ liệu song song.
* Giảm sự phụ thuộc trực tiếp giữa nguồn phát sinh dữ liệu và hệ thống xử lý.

### Amazon Managed Service for Apache Flink

* Tiếp nhận và xử lý dữ liệu từ Amazon Kinesis Data Streams.
* Trích xuất Event Time và áp dụng Watermark Strategy.
* Phân nhóm dữ liệu và thực hiện tổng hợp theo Window.
* Xử lý các event đến muộn và chuyển hướng những event đến quá muộn.
* Hỗ trợ quản lý trạng thái, Checkpointing và khôi phục ứng dụng khi xảy ra sự cố.

### Amazon S3

* Lưu trữ các kết quả tổng hợp sau quá trình xử lý.
* Lưu trữ những event đến quá muộn để phục vụ kiểm tra và tái xử lý.
* Cung cấp dữ liệu cho các hệ thống phân tích, báo cáo và Data Lake.

![AWS Streaming Architecture](/images/3-BlogPosted/aws-flink-streaming-architecture.jpg)

*Hình 1. Kiến trúc xử lý dữ liệu đến không đúng thứ tự với Apache Flink trên AWS.*

## Luồng xử lý dữ liệu

### Bước 1: Thu nhận dữ liệu Streaming

Các nguồn dữ liệu liên tục gửi event chứa thông tin nghiệp vụ và thời điểm xảy ra tại nguồn vào Amazon Kinesis Data Streams.

Kinesis tiếp nhận, phân phối và lưu giữ dữ liệu trong khoảng thời gian được cấu hình, cho phép Apache Flink đọc và xử lý liên tục.

### Bước 2: Xác định thời gian và phân nhóm dữ liệu

Apache Flink đọc dữ liệu từ Amazon Kinesis Data Streams, trích xuất Event Time, áp dụng Watermark Strategy và phân phối các event vào những Window phù hợp.

Quá trình này giúp các event đến không đúng thứ tự vẫn được đưa vào đúng khoảng thời gian để thực hiện các phép tính tổng hợp.

### Bước 3: Xử lý dữ liệu đến muộn

Dựa trên tiến độ của Watermark, Apache Flink xác định thời điểm xuất kết quả tổng hợp.

Nếu event đến sau khi kết quả ban đầu đã được xuất nhưng vẫn nằm trong phạm vi Allowed Lateness, Flink tiếp tục cập nhật trạng thái Window và tạo ra kết quả đã được hiệu chỉnh.

Những event đến quá muộn sẽ được chuyển sang một luồng xử lý riêng thông qua Side Output.

### Bước 4: Lưu trữ kết quả

Apache Flink ghi dữ liệu vào Amazon S3 theo hai luồng chính:

* **Main Output:** Lưu trữ kết quả tổng hợp ban đầu và các kết quả được hiệu chỉnh.
* **Late Events Output:** Lưu trữ những event đến quá muộn để phục vụ kiểm tra và tái xử lý.

Đối với các kết quả được hiệu chỉnh, hệ thống cần duy trì thông tin nhận diện Window để các ứng dụng phía sau có thể lựa chọn phiên bản kết quả mới nhất, tránh sử dụng trùng lặp các kết quả tổng hợp.

## Những lưu ý khi triển khai

* Cấu hình Watermark phù hợp với đặc điểm và độ trễ của nguồn dữ liệu.
* Cân bằng giữa độ trễ xử lý và mức độ đầy đủ của dữ liệu khi xác định Allowed Lateness.
* Xem xét tài nguyên cần thiết để duy trì trạng thái của các Window.
* Sử dụng Checkpointing và cơ chế quản lý trạng thái để hỗ trợ khôi phục ứng dụng khi xảy ra sự cố.
* Xây dựng cơ chế xử lý dữ liệu trùng lặp để đảm bảo tính nhất quán của kết quả tổng hợp.

## Kết luận

Dữ liệu đến không đúng thứ tự là một vấn đề phổ biến trong các hệ thống Streaming phân tán. Apache Flink cung cấp các cơ chế Event Time, Watermark, Windowing và Allowed Lateness để quản lý quá trình xử lý dữ liệu một cách linh hoạt.

Thông qua sự kết hợp giữa Amazon Kinesis Data Streams, Amazon Managed Service for Apache Flink và Amazon S3, hệ thống có thể thích ứng với độ trễ dữ liệu, duy trì tính chính xác của kết quả và bảo toàn những event cần tái xử lý.

Kiến trúc này có thể được áp dụng trong nhiều lĩnh vực như IoT, giám sát hệ thống, phân tích hành vi người dùng và xử lý giao dịch theo thời gian thực.

## Tài liệu tham khảo

1. [Amazon Kinesis Data Streams Documentation](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)

2. [Amazon Managed Service for Apache Flink Documentation](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)

3. [Apache Flink - Timely Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/)

## Bài viết gốc

https://www.facebook.com/groups/660548818043427/?multi_permalinks=2370537873711171

**Tags:** #AWS #ApacheFlink #AmazonKinesis #AmazonS3 #StreamingProcessing #RealTimeAnalytics #FCAJ #AWSStudyGroup
