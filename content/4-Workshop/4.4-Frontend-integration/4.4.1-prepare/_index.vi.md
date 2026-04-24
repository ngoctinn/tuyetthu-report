---
title: "Workshop 4.4.1 - Prepare frontend"
date: 2026-04-24
weight: 1
chapter: false
pre: " <b> 4.4.1 </b> "
---

# Workshop 4.4.1 - Prepare frontend

Đây là bước chuẩn bị frontend để nó đọc đúng các output sinh ra từ backend. Nếu không có bước này, toàn bộ luồng sau đó sẽ khó kiểm chứng vì frontend có thể trỏ sai API, sai auth config hoặc sai các giá trị runtime cần thiết.

## Mục tiêu

- Chuẩn bị frontend để đọc được output backend.
- Đảm bảo dev server và env hoạt động đúng.
- Khóa lại cấu hình đầu vào để các bước auth và browser check có nền ổn định.

## Mạch thực hiện

- Map các output backend sang biến môi trường phía frontend.
- Kiểm tra lại tên biến, giá trị và phạm vi dùng của từng biến.
- Chạy frontend local để xác nhận app nhận được config.
- Đối chiếu output hiển thị hoặc log khởi động để bảo đảm cấu hình đi đúng chỗ.

## Biến môi trường cần chú ý

| Biến môi trường | Vai trò trong report |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Điểm vào backend cho request từ trình duyệt |
| `NEXT_PUBLIC_WS_URL` | Endpoint cho các luồng realtime nếu có |
| `NEXT_PUBLIC_COGNITO_USER_POOL_ID` | Cấu hình xác thực của Cognito |
| `NEXT_PUBLIC_COGNITO_CLIENT_ID` | Client config cho auth flow |
| `NEXT_PUBLIC_AWS_REGION` | Vùng triển khai mà frontend cần biết |

## Kết quả mong muốn

Khi bước này hoàn tất, frontend Lexi có đủ config để đi tiếp sang auth flow và các request thật. Đây là nền bắt buộc để những phần sau của workshop không chỉ chạy được trên máy local mà còn phản ánh đúng kết nối với backend đã deploy.

## Dữ kiện phải có

- `NEXT_PUBLIC_*` được cấu hình.
- Output hoặc terminal xác nhận.
- Ảnh nếu cần để chứng minh config đã vào đúng chỗ.