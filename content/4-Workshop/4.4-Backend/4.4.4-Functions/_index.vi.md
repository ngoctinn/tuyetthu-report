## Lớp Functions của Lexi
Các Lambda functions trong Lexi xử lý business logic thật của hệ thống, từ auth, profile, onboarding, vocabulary, speaking session đến các luồng quản trị nội bộ.

## 1. Nhóm chức năng chính
- **Auth helpers**: kiểm tra token, callback và session state.
- **Profile / onboarding**: đọc và ghi dữ liệu người dùng.
- **Vocabulary**: dịch từ và hỗ trợ luồng học từ mới.
- **Speaking session**: lưu turn, ghép phản hồi realtime và tính trạng thái phiên.
- **Admin / scenario**: hỗ trợ quản trị và nội dung seed nội bộ.

## 2. Cách viết mỗi function
- Mỗi function cần mô tả input, output và dữ liệu phụ thuộc.
- Mỗi function cần nêu log hoặc test case dùng để xác minh.
- Nếu function nào còn mock-first, phải nói rõ ở đầu mục.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 3. Kết quả
Sau bước này, lớp functions của Lexi đã được tổ chức theo domain nghiệp vụ để report dễ theo dõi hơn.
