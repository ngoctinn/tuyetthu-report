## Ranh giới mạng trong Lexi
Trang này ghi lại cách Lexi phân tách public và protected traffic để người đọc thấy rõ request đi đâu, ai được phép vào và vì sao.

## 1. Mục tiêu
- Giữ các route public tách khỏi route bảo vệ.
- Chỉ cho phép người đã xác thực đi vào các màn hình và API riêng.
- Làm rõ ranh giới giữa frontend, auth và backend.

## 2. Điểm cần chốt
- Public marketing chỉ hiển thị nội dung công khai.
- Auth flow đưa người dùng vào khu vực protected.
- Speaking session và các API riêng phải đòi token hợp lệ.

## 3. Kiểm chứng
- Thử mở route bảo vệ khi chưa đăng nhập.
- Thử lại sau khi đăng nhập để xác nhận route mở đúng.
- Ghi ảnh hoặc log ngay sau mỗi bước kiểm tra.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 4. Kết quả
Sau bước này, report thể hiện rõ Lexi không mở toàn bộ hệ thống ra public mà giữ một ranh giới truy cập nhất quán.
