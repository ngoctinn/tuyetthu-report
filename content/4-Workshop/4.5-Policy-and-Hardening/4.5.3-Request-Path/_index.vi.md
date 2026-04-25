## Đường đi kết nối của Lexi
Phần này ghi lại cách request đi từ frontend tới backend mà không làm lộ tài nguyên nội bộ.

## 1. Mục tiêu
- Giải thích đường đi của request trong hệ thống.
- Tránh cho client truy cập trực tiếp vào tài nguyên nội bộ.
- Đảm bảo chỉ backend mới thực hiện các thao tác nhạy cảm.

## 2. Điểm cần ghi
- Request public đi qua frontend rồi mới tới backend.
- Các thao tác riêng tư luôn gắn với auth hoặc token.
- Nếu có luồng nội bộ, phải ghi rõ nó được giới hạn thế nào.

## 3. Kiểm chứng
- Thử request public và request có token.
- So sánh kết quả để thấy ranh giới được áp dụng đúng.
- Chèn log hoặc ảnh chụp ngay sau bước test.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 4. Kết quả
Sau bước này, người đọc thấy rõ Lexi chỉ cho phép request đi đúng đường đã thiết kế.
