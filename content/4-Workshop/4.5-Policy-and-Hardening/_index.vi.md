Bước này mô tả lớp chính sách và hardening của Lexi, tức là cách hệ thống giữ ranh giới giữa public và protected thay vì phơi mọi route ra ngoài.

## 1. Mục tiêu
- Bảo vệ route, API và dữ liệu của Lexi bằng least privilege.
- Chốt lại ranh giới public marketing -> auth -> protected app shell -> onboarding guard -> dashboard.
- Kiểm tra các quyền cần thiết cho speaking session realtime, nếu có.

## 2. Thiết kế quyền truy cập
- Cognito dùng để xác thực và phát token.
- API Gateway chỉ mở đúng các route đã được thiết kế cho `lexi-fe`.
- DynamoDB và S3 chỉ cấp đúng phạm vi cần dùng cho backend.
- Nếu có WebSocket, quyền quản lý kết nối phải được giới hạn rõ.
- Nếu có route admin, phải ghi rõ ranh giới role gate hoặc guard ở frontend/backend.

## 3. Kiểm thử allowed / denied
- Thử truy cập khi chưa đăng nhập để xác nhận bị chặn.
- Thử gọi API với token hợp lệ để xác nhận được cho phép.
- Thử một request không đúng phạm vi để kiểm tra policy chặn đúng nơi.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 4. Kết quả
Sau bước này, report cần cho thấy Lexi đã có lớp bảo vệ đủ rõ để người dùng chỉ đi vào phần private khi đã qua auth và route guard.

[Tiếp tục đến 4.6 CI/CD](../4.6-CICD/)
