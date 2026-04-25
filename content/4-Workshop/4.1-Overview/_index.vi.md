## Giới thiệu
Workshop này ghi lại chuỗi delivery của Lexi: setup -> backend deployment -> frontend integration -> policy -> cleanup. Mục tiêu là nối `lexi-be`, `lexi-fe` và `lexi-report` thành một workflow thống nhất, thay vì kể rời từng lab như một tài liệu học tập.

## Kiến trúc tổng thể

![Kiến trúc Lexi](/images/architect.jpg)

## Tóm tắt mạch triển khai

| Giai đoạn | Nội dung | Đầu ra cần chốt |
| :--- | :--- | :--- |
| Setup | Toolchain, env, workspace | Sẵn sàng deploy |
| Backend | SAM deploy, API, WebSocket, Cognito | `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl` |
| Frontend | Env vars, App Router, auth guard | `NEXT_PUBLIC_*` |
| Policy | Allowed/denied, least privilege | Bảo vệ route và dữ liệu |
| Cleanup | Teardown và final verification | Handover ready |

## Những điểm cần chứng minh

- Luồng public marketing -> auth -> protected app shell -> onboarding guard -> dashboard.
- Các checkpoint thật của profile, onboarding và speaking session.
- Ảnh chụp, log hoặc output phải nằm ngay sau từng checkpoint xác minh.
- Nếu bước nào còn mock hoặc chưa hoàn thiện, phải ghi rõ trạng thái đó thay vì mô tả như đã xong.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

[Tiếp tục đến 4.2 Điều kiện tiên quyết](../4.2-Prerequisites/)
