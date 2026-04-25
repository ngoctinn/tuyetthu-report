## Thiết lập Data Lexi
Phần này mô tả cách Lexi tổ chức dữ liệu bằng DynamoDB single-table để profile, onboarding, flashcards, speaking sessions và progress cùng dùng một lớp lưu trữ thống nhất.

## 1. Cấu hình chính
- Kiểm tra `config/database.yaml`.
- Xác định key design và access patterns trước khi deploy.
- Chia rõ các nhóm dữ liệu: hồ sơ, phiên học, từ vựng, flashcards và trạng thái tiến trình.

## 2. Kiểm chứng
- Gọi thử các API ghi/đọc dữ liệu.
- Xác nhận item được lưu đúng partition / sort key.
- Kiểm tra log Lambda khi truy cập DynamoDB.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 3. Kết quả
Sau bước này, lớp dữ liệu của Lexi đã đủ để phục vụ frontend và các luồng học tập chính mà không cần hard-code trạng thái ở client.
