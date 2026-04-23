---
title : "Chuẩn bị môi trường"
date : 2026-04-21 
weight : 2 
chapter : false
pre : " <b> 4.2. </b> "
---

#### Chuẩn bị cho Lexi
Để làm việc với Lexi, cần chuẩn bị các công cụ và quyền truy cập sau:
- Tài khoản AWS có quyền quản lý CloudFormation, Lambda, API Gateway, Cognito và DynamoDB.
- Python 3.13 cho backend.
- Node.js 20+ và pnpm cho frontend.
- AWS CLI và AWS SAM CLI để triển khai và kiểm thử cục bộ.
- Git để quản lý mã nguồn.

#### Cấu trúc workspace Lexi
Dự án thực tập được chia thành ba phần chính trong workspace:
- `lexi-be`: backend AWS SAM cho xác thực, API hồ sơ và truy cập cơ sở dữ liệu.
- `lexi-fe`: frontend Next.js cho giao diện người học.
- `lexi-report`: site Hugo ghi lại tiến độ, workshop và kết quả của kỳ thực tập.

#### Thiết lập môi trường
1. Clone các phần của workspace và mở chúng trong cùng một cửa sổ.
2. Cấu hình AWS profile cho region mà dự án sử dụng.
3. Cài đặt dependency cho backend, frontend và site báo cáo.
4. Kiểm tra toolchain trước khi bắt đầu triển khai.

```
aws configure
sam --version
python --version
node --version
pnpm --version
hugo version
```

#### Tóm tắt
Sau khi chuẩn bị xong, môi trường đã sẵn sàng để xây dựng, kiểm thử và ghi nhận kết quả của Lexi trong cùng một cấu hình thống nhất. Đây là bước đệm để đi vào các phần triển khai backend, tích hợp frontend và bàn giao cuối cùng của workshop.