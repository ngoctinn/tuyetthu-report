---
title : "Xác thực và phân quyền"
date : 2024-01-01 
weight : 5 
chapter : false
pre : " <b> 4.5. </b> "
---

Lexi sử dụng nhiều lớp kiểm soát truy cập để giữ cho ứng dụng an toàn và dễ bảo trì.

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