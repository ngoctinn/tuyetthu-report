---
title : "Xác thực và phân quyền trong Lexi"
date : 2026-04-21 
weight : 5 
chapter : false
pre : " <b> 4.5. </b> "
---

Các lớp kiểm soát truy cập này là phần bảo vệ cho toàn bộ luồng ứng dụng Lexi, đảm bảo chỉ người dùng đã xác thực mới đi vào vùng riêng và backend chỉ được cấp đúng quyền cần thiết.

- **Amazon Cognito** bảo vệ ứng dụng và xác định người dùng.
- **API Gateway** dùng Cognito authorizer để chỉ chấp nhận request hợp lệ.
- **Lambda execution role** tuân theo nguyên tắc quyền tối thiểu.
- **Quyền của DynamoDB** chỉ giới hạn trên bảng Lexi.

#### Ví dụ policy cho backend
```
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:GetItem",
    "dynamodb:PutItem",
    "dynamodb:UpdateItem"
  ],
  "Resource": "<LexiAppTableArn>"
}
```

#### Các bước kiểm tra
1. Thử gửi request không xác thực và xác nhận request bị từ chối.
2. Đăng nhập và xác nhận API profile hoạt động.
3. Kiểm tra CloudWatch logs để xác nhận backend nhận đúng token và body request.

#### Tóm tắt
Phần policy này cho thấy Lexi chỉ mở quyền truy cập cho người dùng đã xác thực và chỉ cấp cho backend đúng mức quyền cần thiết.