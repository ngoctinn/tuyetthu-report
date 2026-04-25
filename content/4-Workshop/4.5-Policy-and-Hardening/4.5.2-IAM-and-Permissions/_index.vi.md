## IAM, Cognito và quyền tài nguyên trong Lexi
Trang này ghi lại cách Lexi khóa quyền truy cập cho backend và các tài nguyên đi kèm.

## 1. Mục tiêu
- Dùng Cognito để xác thực người dùng.
- Cấp quyền tối thiểu cho Lambda, DynamoDB và S3.
- Chỉ mở đúng phạm vi cần thiết cho `lexi-fe`.

## 2. Những gì cần mô tả
- Identity boundary của người dùng và backend.
- Quyền đọc/ghi dữ liệu theo đúng luồng nghiệp vụ.
- Cách frontend nhận token và gửi request an toàn.

## 3. Kiểm chứng
- Xác nhận token hợp lệ mới gọi được API.
- Xác nhận request sai quyền bị từ chối.
- Ghi lại log hoặc ảnh chụp để làm bằng chứng.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 4. Kết quả
Sau bước này, report cho thấy Lexi đã kiểm soát quyền trên tài nguyên thay vì để mọi thành phần dùng chung quyền rộng.
