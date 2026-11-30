\---

title: "Demo, bài học và hướng phát triển"
date: 2026-11-26
weight: 8
chapter: false
pre: "  **5.8.**  "
---

### Sản phẩm đang chạy

* **Website (Amplify):** [https://main.d2rkhtb7c0k5r7.amplifyapp.com/](https://main.d2rkhtb7c0k5r7.amplifyapp.com/)
* **Trang admin:** [https://main.d2rkhtb7c0k5r7.amplifyapp.com/admin](https://main.d2rkhtb7c0k5r7.amplifyapp.com/admin)
* **Mã nguồn:** [https://github.com/ndthuy21/aurel-restaurant](https://github.com/ndthuy21/aurel-restaurant)


Mật khẩu admin không công khai trong báo cáo; người trình bày tự đăng nhập trên thiết bị của mình. Tên món, giá, thương hiệu và địa chỉ là dữ liệu minh họa nên không nhập thông tin khách thật khi thử demo.


### Video demo

<iframe width="720" height="405" src="https://www.youtube.com/embed/\_Dpp0RJAG\_w" title="AUREL demo video" allowfullscreen style="max-width:100%; border:0;"></iframe>

[Xem trên YouTube](https://www.youtube.com/watch?v=_Dpp0RJAG_w) · Video nhóm FantasticFive "Dự án AWS Nhóm FantasticFive", do Huỳnh Trí Nhân đăng. Video minh họa các trang khách, form liên hệ/đặt bàn và màn hình quản trị thực đơn AUREL.

### Kịch bản trình diễn gợi ý

1. Nêu bài toán và mở sơ đồ kiến trúc.
2. Thực đơn: tìm kiếm, lọc và chuyển trang trong 100 món tải từ API.
3. Form đặt bàn: gửi một yêu cầu hợp lệ, rồi gửi body sai để thấy backend kiểm tra dữ liệu.
4. Admin: đăng nhập, mở yêu cầu đang chờ và đổi trạng thái.
5. Tạo một món thử kèm ảnh tải lên và kiểm tra ở trang thực đơn.
6. Mở CloudWatch: số request, 4xx và 5xx, log và alarm.
7. Hỏi đáp: SES sandbox, MFA cho admin, hạn mức và hàng đợi email đề xuất.

### Minh chứng bổ sung

Bằng chứng ảnh: trang chủ AUREL đang chạy trên Amplify Hosting.

<img src="/fcj-workshop-sieg/images/5-Workshop/5.8-demo/home-screenshot.jpg" alt="Trang chủ AUREL đang chạy trên Amplify Hosting" style="max-width:100%; width:900px;">

### Sự cố thường gặp và cách xử lý

|Biểu hiện|Nguyên nhân có thể|Cách xử lý|
|-|-|-|
|Trình duyệt báo lỗi CORS sau khi triển khai|FrontendOrigin vẫn là https://pending.invalid|Triển khai lại backend với origin thật của frontend|
|Thực đơn trống hoặc không gọi được API|API\_BASE\_URL hoặc NEXT\_PUBLIC\_API\_BASE\_URL thiếu hoặc có dấu / cuối; các giá trị NEXT\_PUBLIC\_\* cố định lúc build|Sửa biến môi trường và chạy Amplify job mới|
|/admin/\* trả 401 dù đã đăng nhập|Gửi nhầm ID token hoặc access token (hiệu lực 1 giờ) đã hết hạn|Đăng nhập lại; BFF phải chuyển tiếp access token|
|Đặt bàn đã lưu nhưng không có email|SES ở sandbox và người nhận chưa được xác minh|Xác minh địa chỉ hoặc dùng mailbox simulator|
|Amplify job thất bại|Sai phiên bản Node hoặc thiếu biến|Đọc build log, dùng Node 22 và bảng biến môi trường|
|Còn tài nguyên sau khi xóa stack|Chính sách Retain trên bảng, bucket và repository|Làm theo trang dọn dẹp|
|Lỗi font trên máy bạn dùng Windows được phản ánh|Font/ký hiệu phụ thuộc thiết bị có thể thiếu glyph|Nhúng Noto tiếng Việt, kiểm tra NFC/NFD; thay ký hiệu bằng SVG. Chưa có xác nhận thử lại trên Windows|
|Commit tài liệu vẫn kích hoạt build|Pipeline dựa branch, không chắc hiểu skip marker|Dừng job chỉ đổi docs; tách report repository khỏi app|

### Bài học rút ra

* Ghi lại mọi output của stack ngay sau khi tạo; các bước sau cần dùng đến.
* Tách bucket chứa gói triển khai khỏi bucket media.
* Kiểm thử cả đường lỗi (401, 400), không chỉ đường chạy đúng.
* Nêu rõ các giới hạn (SES sandbox, chưa có WAF, chưa thử tải) thay vì che giấu.

### Hướng phát triển

* Outbox email với SQS và hàng đợi lỗi, sau đó xin SES production access.
* MFA cho admin và AWS WAF trước API.
* Thử tải và thử khôi phục theo thời điểm.
* Thông báo SNS cho bốn alarm.

