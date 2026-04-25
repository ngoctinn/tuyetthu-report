## Kiểm thử endpoint và boundary của Lexi
Phần này ghi lại bước xác nhận cuối cùng trước khi đi vào CI/CD: các endpoint có hoạt động đúng và chỉ phản hồi khi người dùng đi qua luồng auth hợp lệ.

## 1. Mục tiêu
- Kiểm tra endpoint public và private.
- Xác nhận route bảo vệ không mở cho request chưa xác thực.
- Chốt lại luồng user từ marketing sang app shell.

## 2. Kiểm thử
- Thử gọi endpoint khi chưa đăng nhập.
- Thử lại sau khi có token hợp lệ.
- Kiểm tra phản hồi trên frontend hoặc công cụ test API.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 3. Cần ghi trong report
- Endpoint nào được mở.
- Endpoint nào bị chặn.
- Ảnh chụp hoặc log làm bằng chứng.

## 4. Kết quả
Sau bước này, report chốt được boundary thực tế của Lexi và chuẩn bị sang bước CI/CD.
