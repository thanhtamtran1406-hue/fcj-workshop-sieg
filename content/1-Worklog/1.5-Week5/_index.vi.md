---
title: "Nhật ký công việc Tuần 5"
date: 2026-11-17
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tìm hiểu sâu hơn về EC2 và cơ chế cấp quyền cho ứng dụng chạy trên EC2
* Hoàn thiện Blog 3 và rà soát các nội dung đã nghiên cứu

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu IAM Role for EC2, cách gắn role vào instance profile và lý do không nên lưu access key trực tiếp trên máy chủ | 12/10/2026 | 12/10/2026 | [IAM Role for EC2](https://000048.awsfcaj.com/)<br>[IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| 3 | - Tìm hiểu luồng cấp temporary credentials cho ứng dụng trên EC2 và cách policy giới hạn quyền truy cập dịch vụ AWS | 13/10/2026 | 13/10/2026 | [IAM Role for EC2](https://000048.awsfcaj.com/)<br>[IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 4 | - Nghiên cứu EBS, snapshot và AMI; ghi chú cách lưu trữ dữ liệu, sao lưu và khôi phục instance | 14/10/2026 | 14/10/2026 | [Amazon EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)<br>[Amazon EC2 AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) |
| 5 | - Hoàn thiện Blog 3 về nội dung giám sát và bảo vệ tài nguyên AWS, bổ sung sơ đồ và kiểm tra tính chính xác của nguồn | 15/10/2026 | 15/10/2026 | [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html)<br>[GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |
| 6 | - Rà soát, thống nhất nội dung và tài liệu tham khảo của các blog; tổng hợp ghi chú EC2, IAM Role và các câu hỏi cần tìm hiểu thêm | 16/10/2026 | 16/10/2026 | [IAM Role for EC2](https://000048.awsfcaj.com/)<br>[Amazon EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) |

### Kết quả đạt được tuần 5:

* Hiểu cách IAM Role cung cấp temporary credentials cho ứng dụng chạy trên EC2 và lợi ích so với lưu access key trực tiếp
* Nắm khái niệm EBS, snapshot và AMI ở mức cơ bản
* Hoàn thiện Blog 3 và rà soát lại nội dung các blog trước khi đăng
