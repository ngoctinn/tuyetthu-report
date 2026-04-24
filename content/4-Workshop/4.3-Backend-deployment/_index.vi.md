---
title: "Workshop 4.3 - Triển khai backend"
date: 2026-04-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Workshop 4.3 - Triển khai backend

Phần này ghi lại chặng triển khai backend Lexi lên AWS. Trọng tâm không chỉ là deploy thành công, mà là chứng minh backend đã sinh ra đúng contract cho frontend và cho các phần viết sau của report.

## Mục tiêu

- Đưa backend Lexi lên AWS và xác nhận output cho frontend.
- Chứng minh backend đã trở thành hợp đồng thật của hệ thống.
- Lấy ra những giá trị sẽ được nhắc lại ở phần frontend integration và proposal.

## Các đầu ra phải theo dõi

| Output | Vai trò trong report |
| --- | --- |
| `ApiUrl` | Điểm vào chính cho các request từ frontend |
| `WebSocketUrl` | Cổng cho các luồng realtime hoặc speaking session |
| `UserPoolId` | Thông tin xác thực của Cognito |
| `UserPoolClientId` | Cấu hình client cho luồng auth |
| `LoginUrl` | Điểm nối giữa public flow và auth flow |

## Mạch thực hiện

- Chuẩn bị template và kiểm tra điều kiện deploy.
- Triển khai backend stack lên AWS.
- Đối chiếu outputs sau khi deploy để bảo đảm frontend có cấu hình đúng.
- Gọi thử API để xem request, response và log có khớp với dự kiến hay không.
- Kiểm tra lại persistence hoặc trạng thái dữ liệu nếu bước đó có liên quan.

## Kết quả mong muốn

Khi phần này hoàn tất, backend không còn là mô tả trên giấy mà đã trở thành lớp hợp đồng thật của Lexi. Từ đây, frontend có thể dựa vào outputs đã kiểm chứng để nối tiếp các luồng auth, profile và onboarding.

## Các phần con

- [4.3.1 Deploy backend stack](4.3.1-deploy-backend-stack/)
- [4.3.2 Test backend API](4.3.2-test-backend-api/)