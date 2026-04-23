---
title : "Kiểm thử backend API của Lexi"
date : 2026-04-21 
weight : 2 
chapter : false
pre : " <b> 4.3.2 </b> "
---

#### Kiểm thử profile API
Sau khi backend được triển khai, cần xác minh rằng các endpoint profile hoạt động đúng trong bối cảnh Lexi.

Phần kiểm thử này xác nhận rằng API không chỉ phản hồi được mà còn tuân theo đúng luồng dữ liệu của hệ thống: người dùng được xác thực, dữ liệu đi qua API Gateway và Lambda, rồi được lưu lại vào DynamoDB.

1. Gửi request đã xác thực đến `GET /profile` và xác nhận API trả về profile của người dùng hiện tại.
2. Gửi request đã xác thực đến `PATCH /profile` để cập nhật một trường trong profile như tên hiển thị hoặc thiết lập học tập.
3. Kiểm tra log backend và bảng DynamoDB để xác nhận thay đổi được ghi lại.
4. Thử cùng request đó mà không có token hợp lệ và xác nhận request bị từ chối.

```
curl -H "Authorization: Bearer <token>" https://<api-url>/profile
curl -X PATCH -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"displayName":"Nguyen Van A"}' https://<api-url>/profile
```

#### Tóm tắt
Các bước này xác nhận rằng các endpoint backend của Lexi an toàn và dữ liệu profile đi đúng qua API Gateway, Lambda và DynamoDB như mong đợi.