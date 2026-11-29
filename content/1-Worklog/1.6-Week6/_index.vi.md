---
title: "Nhật ký công việc Tuần 6"
date: 2026-11-17
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nghiên cứu Amazon S3 và cách quản lý quyền truy cập, lưu trữ đối tượng
* Tìm hiểu kiến trúc và các thành phần AWS trong workshop AUREL
* Đăng các blog đã hoàn thiện và tổng hợp kết quả nghiên cứu

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon S3: bucket, object, key, Region và các thao tác lưu trữ cơ bản; phân biệt bucket với object | 19/10/2026 | 19/10/2026 | [Start With Amazon S3](https://000057.awsfcaj.com/)<br>[Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | - Nghiên cứu quyền truy cập S3, Block Public Access, bucket policy và mục đích sử dụng bucket riêng tư; liên hệ với nhu cầu lưu ảnh của AUREL | 20/10/2026 | 20/10/2026 | [Start With Amazon S3](https://000057.awsfcaj.com/)<br>[Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)<br>[AUREL technical guide](https://github.com/ndthuy21/aurel-restaurant/blob/main/docs/guide.md) |
| 4 | - Cùng nhóm đọc README và hướng dẫn kỹ thuật AUREL; phác thảo luồng Next.js/Amplify, API Gateway, Lambda, Cognito, DynamoDB và S3 | 21/10/2026 | 21/10/2026 | [AUREL repository](https://github.com/ndthuy21/aurel-restaurant)<br>[AUREL technical guide](https://github.com/ndthuy21/aurel-restaurant/blob/main/docs/guide.md) |
| 5 | - Đăng và tổng hợp các blog đã hoàn thiện lên AWS Study Group; kiểm tra lại liên kết bài đăng và lưu nội dung phục vụ báo cáo | 22/10/2026 | 22/10/2026 | [Blog 1](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2333529884078637/)<br>[Blog 2](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2333732477391711/)<br>[Blog 3](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2334665957298363/) |
| 6 | - Tìm hiểu cách AUREL sử dụng S3 riêng tư và URL ký có thời hạn để tải lên/đọc ảnh; tổng hợp ghi chú về API Gateway, Lambda và luồng xử lý đặt bàn | 23/10/2026 | 23/10/2026 | [AUREL technical guide](https://github.com/ndthuy21/aurel-restaurant/blob/main/docs/guide.md)<br>[Amazon S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)<br>[Amazon API Gateway HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)<br>[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |

### Kết quả đạt được tuần 6:

* Nắm được cấu trúc bucket/object và các nguyên tắc cơ bản để bảo vệ dữ liệu trên S3
* Hiểu vai trò của S3 trong việc lưu ảnh riêng tư và sử dụng URL ký có thời hạn trong AUREL
* Có cái nhìn tổng quan về kiến trúc serverless của AUREL và luồng xử lý đặt bàn, quản trị
* Đăng các blog đã hoàn thiện và lưu lại liên kết phục vụ báo cáo
