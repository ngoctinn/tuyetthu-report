---
title : "Kiểm thử luồng frontend tới API của Lexi"
date : 2026-04-21 
weight : 3 
chapter : false
pre : " <b> 4.4.3 </b> "
---

#### Xác minh tích hợp
Sau khi frontend đã được kết nối, cần xác minh rằng nó có thể đọc và cập nhật dữ liệu thông qua backend.

Bước này tập trung vào việc xác nhận luồng dữ liệu thật của Lexi: người dùng đăng nhập, frontend gọi API, backend xử lý profile, và kết quả được phản hồi lại trên giao diện.

1. Đăng nhập bằng luồng Cognito.
2. Mở trang profile và yêu cầu dữ liệu hồ sơ hiện tại.
3. Cập nhật một trường profile và gửi thay đổi.
4. Xác nhận giá trị đã cập nhật được hiển thị lại trên giao diện khi request thành công.
5. Kiểm tra rằng các request thất bại hiển thị thông báo lỗi rõ ràng.

#### Luồng ví dụ
```
GET /profile
PATCH /profile
```

#### Tóm tắt
Bước này xác nhận rằng frontend và backend giao tiếp đúng và Lexi hoạt động như một ứng dụng hoàn chỉnh.