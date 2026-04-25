## Thiết lập Auth Lexi
Phần này mô tả cách Lexi dựng lớp xác thực bằng Cognito để frontend có thể đăng nhập, lấy token và đi vào vùng bảo vệ của ứng dụng.

## 1. Cấu hình chính
- Kiểm tra `config/auth.yaml`.
- Tạo User Pool và App Client phù hợp với luồng login của `lexi-fe`.
- Đồng bộ callback / redirect URL với `LoginUrl` và các route auth trên frontend.

## 2. Output cần chốt
- `UserPoolId`
- `UserPoolClientId`
- `LoginUrl`

## 3. Kiểm chứng
- Đăng nhập thử từ frontend.
- Kiểm tra token được phát hành đúng.
- Xác nhận route protected chỉ mở khi đã xác thực.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 4. Kết quả
Sau bước này, lớp auth của Lexi đã sẵn sàng để frontend đọc lại và dùng cho các route bảo vệ, onboarding và speaking session.
