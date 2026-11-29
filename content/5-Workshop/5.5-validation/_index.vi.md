---
title: "Kiểm thử, đo lường và vận hành"
date: 2026-11-26
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Kết quả kiểm thử

- **Trên máy:** 30 test tự động, kiểm tra TypeScript và build đều đạt; bộ smoke trên bản build cục bộ đạt 41 kiểm tra HTTP (đặt bàn, gửi lại yêu cầu, phân quyền admin, tải ảnh). Transaction DynamoDB được kiểm thử bằng mock.
- **Backend trên AWS:** 14 kiểm tra đạt, gồm access token Cognito, từ chối ID token, lưu và đọc đặt bàn, đổi trạng thái, idempotency, S3 PUT/GET thật và lời nhắn liên hệ.
- **Kiểm tra bản phát hành:** API công khai và API admin đều trả 100 món, 7 trang trả HTTP 200 và ảnh khớp từng byte. Đây là kiểm tra HTTP, không phải tự động hóa trình duyệt.

Các request âm tính ai cũng chạy lại được (kết quả mong đợi ở cuối dòng):
```sh
curl -i "$API_URL/admin/reservations"                              # 401
curl -i -X POST "$API_URL/reservations" -H 'Content-Type: application/json' --data '{}'         # 400
curl -i -X POST "$API_URL/reservations" -H 'Content-Type: application/json' --data '{bad-json'  # 400
```
Chưa thực hiện: thử tranh chấp chỗ thật trên DynamoDB, thử tải (mục tiêu p95 dưới 2 giây ở 5 request/giây trong 5 phút) và thử khôi phục theo thời điểm. Các mục này là kế hoạch, không tuyên bố đã đạt.

### Cấu hình giám sát
Ngày 03/11/2026 đã bổ sung stack aurel-observability gồm một dashboard, bốn alarm và log group riêng. Access log của API stage được bật bằng một script. Cấu hình này không nằm trong template backend gốc nên phải áp dụng lại mỗi khi stage thay đổi.

<a href="/fcj-workshop-sieg/images/5-Workshop/5.5-validation/monitoring.png" target="_blank"><img src="/fcj-workshop-sieg/images/5-Workshop/5.5-validation/monitoring.png" alt="Luồng giám sát: API Gateway và Lambda gửi metrics và log tới CloudWatch" style="max-width:100%; width:900px;"></a>

API Gateway gửi access metadata tới CloudWatch Logs và các metric request (số lượng, 4xx, 5xx, độ trễ) tới CloudWatch Metrics. Lambda gửi số lần gọi, lỗi và throttle. Các metric này cấp dữ liệu cho một dashboard và bốn alarm.

### Tái lập cấu hình
Đặt template và script trong cùng một thư mục. API_ID là phần tên API trong ApiUrl, còn FUNCTION_NAME lấy từ hàm Lambda của stack lab.
```sh
aws cloudformation deploy --stack-name aurel-observability \
  --template-file observability.json \
  --parameter-overrides ApiId=YOUR_API_ID FunctionName=YOUR_FUNCTION_NAME
python3 configure-api-logs.py --api-id YOUR_API_ID
aws cloudwatch describe-alarms --alarm-name-prefix aurel-observability-
aws logs tail /aurel/aurel-observability/http-api --since 10m
aws logs tail /aws/lambda/aurel-backend-api --since 10m
```

### Logs
- Access log của API chỉ giữ requestId, requestTime, routeKey, status, responseLength và integrationLatency, lưu 14 ngày. Không ghi cookie, header Authorization hay nội dung body.
- Lambda có log group riêng. requestTime là giá trị do API Gateway cung cấp, nên cần đối chiếu với thời gian sự kiện trong CloudWatch.
- Lần kiểm tra log thực tế cho thấy GET /menu trả 200, route admin không token trả 401 và hai body đặt bàn sai trả 400. Mẫu lưu đã lược bỏ ID và không kèm nội dung khách.
- FilterLogEvents có thể chưa hiện ngay sự kiện mới dù stream đã có dữ liệu; dùng GetLogEvents để đối chiếu.

### Metrics và alarm
| Alarm | Metric và thống kê | Điều kiện | Cách xử lý |
| --- | --- | --- | --- |
| LambdaErrors | Lambda Errors, Sum | từ 1 trở lên trong 5 phút | Tìm timeout hoặc lỗi runtime trong log Lambda |
| LambdaThrottles | Lambda Throttles, Sum | từ 1 trở lên trong 5 phút | Đối chiếu concurrency và hạn mức, giảm đợt tăng đột biến |
| Api5xx | API Gateway 5xx, Sum | từ 1 trở lên trong 5 phút | Đối chiếu requestId trong log API và log Lambda |
| ApiLatency | API Gateway Latency, Average | từ 2000 ms trong 2 cửa sổ 5 phút liên tiếp | Kiểm tra cold start, DynamoDB, SES và tải |

- Dữ liệu thiếu được coi là không vi phạm, nên hệ thống không có traffic vẫn có thể hiện OK. Điều này không chứng minh hệ thống luôn sẵn sàng.
- Alarm dùng giá trị trung bình, không phải mục tiêu p95.
- Handler trả JSON 500 có thể không làm tăng Lambda Errors; alarm API 5xx bổ sung khả năng quan sát các lỗi handler đã bắt.
- Trong bài thử, 4xx gồm các yêu cầu không token hoặc body sai do chủ động gửi, nên không diễn giải thành sự cố của khách.

### Giới hạn của cảnh báo
Bài thử SetAlarmState đã chuyển Api5xx sang ALARM rồi về OK để xác nhận đường chuyển trạng thái. Đây là mô phỏng: chưa kiểm tra ngưỡng bằng sự cố 5xx thật và chưa có bằng chứng thông báo được gửi đi. AlarmActions và OKActions vẫn trống, chưa có SNS subscription, nên alarm tự đánh giá trên CloudWatch nhưng chưa gửi email. Muốn cảnh báo ngoài Console cần thêm SNS topic và subscription sau khi chủ email đồng ý, xác nhận thư của AWS và kiểm tra đường giao thư. Chỉ tạo alarm thì chưa phải cảnh báo email.

### Runbook
1. Xác định alarm, cửa sổ thời gian và lưu lượng; phân biệt 4xx do nhập sai với 5xx của hệ thống.
2. Tìm requestId trong access log, rồi đối chiếu thời gian với log Lambda, Duration và Throttles.
3. Nếu lần triển khai mới gây lỗi, đối chiếu commit và job rồi đưa một commit ổn định qua pipeline; không xóa database để thử lại.
4. Nếu SES lỗi, kiểm tra sandbox, identity và quota; yêu cầu vẫn nằm trong trang admin nên không tạo UUID mới chỉ để gửi lại thư.
5. Sau khi khắc phục, gửi lại một request hợp lệ và một request không hợp lệ, kiểm tra metric và trạng thái alarm, rồi ghi nguyên nhân và hành động phòng ngừa.

[Metrics của HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-metrics.html) · [Access log của HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html) · [SetAlarmState](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/API_SetAlarmState.html)
