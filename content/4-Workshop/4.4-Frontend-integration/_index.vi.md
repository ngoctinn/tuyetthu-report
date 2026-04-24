---
title: "Workshop 4.4 - Tích hợp frontend"
date: 2026-04-24
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Workshop 4.4 - Tích hợp frontend

Phần này ghi lại chặng đưa frontend Lexi nối với backend thật. Mục tiêu không chỉ là làm cho giao diện chạy được, mà là biến frontend thành lớp tương tác chính của hệ thống, nơi người dùng đi từ trang công khai sang vùng ứng dụng đã xác thực, rồi tiếp tục qua các màn hình nghiệp vụ đã gắn với dữ liệu thật.

## Mục tiêu

- Nối frontend với backend thật.
- Chuyển Lexi từ giao diện public sang protected app.
- Kiểm chứng lại luồng auth, app shell và request/response từ trình duyệt.

## Mạch thực hiện

- Chuẩn bị frontend để đọc đúng output backend.
- Ghép auth flow vào app layout và route guard.
- Kiểm tra các request thật từ UI sang backend và phản hồi đi ngược lại.
- Chốt bằng một bài kiểm tra trình duyệt end-to-end để xác nhận trạng thái cuối.

## Những đầu ra cần theo dõi

| Đầu ra hoặc dấu hiệu | Vai trò trong report |
| --- | --- |
| `NEXT_PUBLIC_*` | Cấu hình để frontend kết nối đúng backend |
| Login/logout flow | Xác nhận auth state thay đổi đúng |
| Route guard | Chứng minh public và protected được tách đúng |
| Browser/devtools evidence | Ghi nhận request, response và thay đổi UI |
| End-to-end browser state | Chốt trạng thái cuối trước khi cleanup |

## Các phần con

- [4.4.1 Prepare frontend](4.4.1-prepare/)
- [4.4.2 Connect authentication and app layout](4.4.2-connect-authentication-and-app-layout/)
- [4.4.3 Verify frontend API flow](4.4.3-verify-frontend-api-flow/)
- [4.4.4 End-to-end browser check](4.4.4-end-to-end-browser-check/)

## Kết quả mong muốn

Sau khi hoàn thành chặng này, người đọc có thể thấy frontend của Lexi không còn là giao diện tách rời mà đã trở thành lớp trải nghiệm gắn trực tiếp với backend, auth và luồng dữ liệu thật. Đây là bước mở đường cho phần policy, cleanup và các kiểm chứng cuối cùng.

## Dữ kiện phải có

- Biến môi trường map từ backend.
- Login/logout, route guard hoặc app shell.
- Browser evidence và thay đổi UI sau response.