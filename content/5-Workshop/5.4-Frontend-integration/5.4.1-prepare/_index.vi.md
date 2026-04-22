---
title : "Chuẩn bị môi trường frontend cho Lexi"
date : 2026-04-21 
weight : 1 
chapter : false
pre : " <b> 4.4.1 </b> "
---

Đây là bước đưa `lexi-fe` vào trạng thái có thể giao tiếp với backend đã triển khai. Các giá trị này chính là output sinh ra từ bước backend deployment ở phần trước, nên chúng phải được cấu hình đúng trước khi auth flow và profile flow có thể hoạt động.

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