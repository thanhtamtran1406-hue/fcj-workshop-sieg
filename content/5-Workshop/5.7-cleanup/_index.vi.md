---
title: "Dọn dẹp tài nguyên"
date: 2026-11-26
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Nguyên tắc và kiểm kê
Hướng dẫn này dành cho tài khoản lab của riêng bạn. Không chạy trên bản demo đang dùng khi chưa quyết định ngừng dịch vụ. Xóa stack không xóa hết mọi thứ: bảng DynamoDB, bucket media và artifacts, cùng repository CodeCommit dùng chính sách Retain.

Trước khi xóa, xuất danh sách tài nguyên vật lý của từng stack và ghi rõ ai sở hữu. Sao lưu dữ liệu cần giữ vào nơi riêng tư và kiểm tra bản sao đọc được. Chưa có bài thử khôi phục thực tế nên không tuyên bố thời gian hay điểm khôi phục.
```sh
aws cloudformation list-stack-resources --stack-name aurel-backend
aws cloudformation list-stack-resources --stack-name aurel-frontend
aws cloudformation list-stack-resources --stack-name aurel-artifacts
aws cloudformation list-stack-resources --stack-name aurel-observability
```

### Trình tự dọn lab
1. Dừng pipeline và build mới, ghi lại AppId của Amplify và các resource ID trước khi xóa bất cứ thứ gì.
2. Nếu bạn có tạo stack nhánh report riêng, lưu mã nguồn và bản build report rồi chỉ xóa stack đó và nhánh nguồn của nó. Không xóa Amplify app dùng chung hay nhánh main của nhà hàng. Kiểm kê riêng các bucket rỗng còn lại từ những lần thử CloudFront theo từng stack.
3. Xóa stack frontend và chờ DELETE_COMPLETE. CodeCommit có Retain nên vẫn cần một bước xử lý riêng.
4. Xóa stack backend và chờ hoàn tất. Người dùng Cognito, SES identity và log group do stack sở hữu bị xóa; bảng và bucket media vẫn còn.
5. Xóa stack observability để dọn alarm, dashboard và access log của API. Chỉ làm khi không còn cần log để điều tra.
6. Với mỗi bucket Retain, kiểm tra versioning, toàn bộ versions, delete markers và multipart uploads. Sau khi sao lưu, làm rỗng bucket rồi xóa. Lệnh xóa đệ quy thông thường không xóa hết các version của bucket có versioning.
7. Chỉ xóa bảng DynamoDB và repository có trong danh sách kiểm kê. Xem các bản sao lưu hoặc export thủ công còn giữ và chi phí liên quan.
8. Làm rỗng bucket artifacts rồi xóa stack artifacts; xử lý bucket Retain nếu stack không còn quản lý nó.
9. Kiểm tra log Amplify nằm ngoài stack, SNS subscription hay Budget nếu thêm sau này, và tài nguyên ngoài Region chính. Không đụng tới tài nguyên của dự án khác.

### Lệnh xóa stack mẫu
Chỉ chạy sau khi đã quyết định kết thúc lab và đã sao lưu.
```sh
aws cloudformation delete-stack --stack-name aurel-frontend
aws cloudformation wait stack-delete-complete --stack-name aurel-frontend
aws cloudformation delete-stack --stack-name aurel-backend
aws cloudformation wait stack-delete-complete --stack-name aurel-backend
aws cloudformation delete-stack --stack-name aurel-observability
aws cloudformation wait stack-delete-complete --stack-name aurel-observability
```

### Lưu ý
- Không tự động hóa các bước xóa tài nguyên Retain bằng ký tự đại diện, vì có nguy cơ xóa dữ liệu ngoài phạm vi.
- Đối chiếu trạng thái thật và kiểm tra Billing sau khi dữ liệu cập nhật. Đóng trình duyệt không làm ngừng tính phí.
- Báo cáo này không tuyên bố đã dọn hạ tầng đang phục vụ bản demo.

[Retain trong CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html) · [Làm rỗng S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)
