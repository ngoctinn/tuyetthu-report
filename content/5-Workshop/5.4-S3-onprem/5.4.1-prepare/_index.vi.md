---
title : "Chuẩn bị môi trường frontend"
date : 2024-01-01 
weight : 1 
chapter : false
pre : " <b> 4.4.1 </b> "
---

Để chuẩn bị frontend cho Lexi, cần thiết lập các giá trị để nó kết nối đến backend đã triển khai.

1. Cấu hình các biến môi trường cho API URL, Cognito User Pool ID và Cognito App Client ID.
2. Cài đặt dependency cho frontend.
3. Khởi động development server và xác nhận ứng dụng tải đúng.

```
pnpm install
pnpm dev
```

#### Biến môi trường đề xuất
```
NEXT_PUBLIC_API_URL=https://<api-url>
NEXT_PUBLIC_USER_POOL_ID=<user-pool-id>
NEXT_PUBLIC_USER_POOL_CLIENT_ID=<client-id>
```

#### Tóm tắt
Bước này chuẩn bị `lexi-fe` để có thể giao tiếp với backend đã triển khai và hiển thị dữ liệu thật của ứng dụng.