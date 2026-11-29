---
title: "Dự toán và tối ưu chi phí"
date: 2026-11-26
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Giả định và phương pháp
Dự toán lập ngày 03/11/2026 cho Region Singapore, đơn vị USD mỗi tháng, chưa VAT, chưa tính credits, Free Tier và chiết khấu. Đây là mô hình độc lập dựng từ bảng giá AWS, không phải hóa đơn.

Tải giả định mỗi tháng: 10.000 lượt truy cập, 100.000 API request và 100.000 SSR request (SSR khoảng 200 ms và 0,5 GB, Lambda khoảng 200 ms và 0,25 GB), 20 GB nội dung frontend, 5 admin, 1.000 email, bảng 0,1 GB, 2 GB trên S3, 0,25 GB log, 4 alarm và 1 dashboard. Các số về độ trễ và bộ nhớ SSR là giả định, không phải kết quả đo.

Con số 3,2 triệu đơn vị đọc đã dự phòng cho trường hợp một request menu trả 100 món với đọc strong consistency, nên không giả định một HTTP request chỉ tốn một đơn vị. 20.000 đơn vị ghi gồm bộ đếm giới hạn tần suất và chi phí transaction, và cần thay bằng ConsumedCapacity đo thực tế.

### Dự toán theo dịch vụ
| Dịch vụ | Chi phí mỗi tháng (USD) |
| --- | --- |
| Amplify (build, lưu trữ, truyền dữ liệu, SSR) | 3,91 |
| Lambda (arm64, thời gian chạy và request) | 0,09 |
| API Gateway (request HTTP API) | 0,13 |
| DynamoDB (đọc, ghi, lưu trữ, khôi phục theo thời điểm) | 0,52 |
| S3 (lưu trữ và request) | 0,06 |
| Cognito Essentials (5 người dùng) | 0,08 |
| SES (1.000 email) | 0,16 |
| CloudWatch (log, 4 alarm, 1 dashboard dự phòng 3,00) | 3,58 |
| Website report trên Amplify (truyền dữ liệu và lưu trữ) | 0,15 |
| Khoản dự phòng ngân sách (truyền dữ liệu API và S3 2,00, CodeCommit 1,00, build và SSR report 0,50) | 3,50 |
| **Tổng** | **12,17** |
| **Ngân sách cộng 25% dự phòng** | **15,21** |

Các số theo dịch vụ đã làm tròn nên cộng lại ra 12,18; tổng chính xác là 12,17. Các dòng dự phòng là khoản ngân sách đệm, không phải đơn giá do AWS báo. Dashboard được lập 3 USD dù tài khoản có thể có quota miễn phí, và khoản CodeCommit cần thay bằng quota user và dung lượng thực của tài khoản.

### Kết quả AWS Pricing Calculator
Workload estimate AUREL-FCAJ-20261103 đã được tạo qua API chính thức của AWS Pricing Calculator. Trạng thái VALID, đủ 20 dòng sử dụng đều VALID, rate type BEFORE_DISCOUNTS và bảng giá ngày 03/11/2026. Đây là mô hình chi phí: không tạo hạ tầng và không phải hóa đơn.

| Dịch vụ AWS | Chi phí hằng tháng do AWS tính (USD) |
| --- | --- |
| Amplify | 4,4194 |
| Lambda | 0,0867 |
| API Gateway | 0,1250 |
| CloudWatch | 0,5780 |
| Cognito | 0,0750 |
| DynamoDB | 0,4930 |
| S3 | 0,0590 |
| SES | 0,1600 |
| **Tổng 20 dòng** | **5,9961** |

Kết quả khoảng 6,00 USD chỉ gồm đúng 20 dòng đã nhập của 8 dịch vụ, nên không phải tổng chi phí vận hành đầy đủ. Con số này thấp hơn ngân sách 12,17 USD vì ngân sách thêm khoản dự phòng dashboard (3 USD), truyền dữ liệu API và S3 (2 USD), CodeCommit (1 USD), phần đệm cho website report và làm tròn. AWS cũng tính 0,1 GB lưu trữ DynamoDB là 0 USD theo bậc giá hiện hành, trong khi ngân sách vẫn giữ một đơn giá biên nhỏ để dự phòng.

Chưa tính trong cả hai con số: WAF, NAT, SQS, tên miền riêng và DNS, hỗ trợ trả phí, khôi phục hay export DynamoDB, tệp đính kèm email, truy vấn log lớn và kiến trúc nâng cấp đề xuất. Dự toán không có multi-Region hay SMS MFA.

### Tối ưu và kiểm soát chi phí
- Dùng ảnh WebP và thumbnail, tự lưu trữ font, để giảm dung lượng phân phối và phụ thuộc bên ngoài.
- Tránh build không cần thiết: thay đổi chỉ về tài liệu không nên đẩy vào repository của ứng dụng.
- Cho tiền tố uploads hết hạn sau 30 ngày và giữ log 14 ngày.
- Giữ DynamoDB on-demand cho tải của lab; không mua provisioned capacity chỉ để đủ danh sách dịch vụ.
- Không tạo NAT gateway hay VPC endpoint khi không có nhu cầu kết nối riêng.
- Nếu lượt truy cập tăng gấp 10, không nhân cả tổng chi phí với 10: chi phí biến đổi (request, truyền dữ liệu) tăng, còn alarm và dashboard gần như cố định. Cần đo p95, quota và dung lượng tiêu thụ trước khi suy rộng.
- AWS Budgets có thể thông báo nhưng không chặn chi phí tức thì, và chưa có bằng chứng Budget đã được bật.
- Gắn tag tài nguyên và xem Cost Explorer sau mỗi buổi lab.

[Giá Amplify](https://aws.amazon.com/amplify/pricing/) · [Giá CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) · [Giá SES](https://aws.amazon.com/ses/pricing/)
