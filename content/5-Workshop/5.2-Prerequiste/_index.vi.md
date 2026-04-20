---
title : "Thiết lập dự án"
date : 2024-01-01 
weight : 2 
chapter : false
pre : " <b> 4.2. </b> "
---

#### Các yêu cầu chuẩn bị
Để làm việc với Lexi, cần chuẩn bị các công cụ và quyền truy cập sau:
- Tài khoản AWS có quyền quản lý CloudFormation, Lambda, API Gateway, Cognito và DynamoDB.
- Python 3.13 cho backend.
- Node.js 20+ và pnpm cho frontend.
- AWS CLI và AWS SAM CLI để triển khai và kiểm thử cục bộ.
- Git để quản lý mã nguồn.

#### Cấu trúc dự án
Dự án thực tập được chia thành hai repository:
- `lexi-be`: backend AWS SAM cho xác thực, API hồ sơ và truy cập cơ sở dữ liệu.
- `lexi-fe`: frontend Next.js cho giao diện người học.

#### Thiết lập môi trường
1. Clone cả hai repository và mở chúng trong workspace.
2. Cấu hình AWS profile cho region mà dự án sử dụng.
3. Cài đặt dependency cho backend và frontend.
4. Kiểm tra toolchain trước khi bắt đầu triển khai.

```
aws configure
sam --version
python --version
node --version
pnpm --version
```

#### Tóm tắt
Sau khi chuẩn bị xong, môi trường đã sẵn sàng để xây dựng và kiểm thử backend và frontend của Lexi theo cùng một cấu hình.