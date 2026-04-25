## Thiết lập Storage Lexi
Phần này mô tả cách Lexi dùng S3 để lưu media, avatar, file audio và các artifact nội bộ cho những luồng học tập cần tải lên hoặc đồng bộ file.

## 1. Cấu hình chính
- Xác định bucket và prefix rõ ràng cho từng loại dữ liệu.
- Phân biệt file public, private và internal artifact nếu có.
- Kiểm tra quyền truy cập theo nguyên tắc tối thiểu.

## 2. Kiểm chứng
- Tải thử file lên và tải xuống lại.
- Kiểm tra đường dẫn lưu trữ trong S3.
- Xác nhận backend và frontend đọc được cùng một cấu hình lưu trữ.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 3. Kết quả
Sau bước này, lớp storage của Lexi đã sẵn sàng cho các luồng cần file media, avatar hoặc audio mà không làm rối logic của frontend.
