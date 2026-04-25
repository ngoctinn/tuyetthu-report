Sau khi hoàn thành các bước triển khai, việc dọn dẹp tài nguyên là bước cuối để đảm bảo Lexi ở trạng thái bàn giao sạch và không còn chi phí phát sinh ngoài ý muốn.

## 1. Xác nhận cuối
- Kiểm tra backend deploy và frontend build lần cuối.
- Rà lại các output đã chốt như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`.
- Đảm bảo report, backend và frontend đang cùng một trạng thái.

## 2. Dọn tài nguyên tạm
- Xóa stack, file build và artifact tạm nếu không còn dùng.
- Dọn `.aws-sam`, `.next`, file log cục bộ hoặc các cache phát sinh trong quá trình làm việc.
- Nếu có dữ liệu test trong DynamoDB hoặc file test trong S3, ghi rõ đã dọn như thế nào.

## 3. Trạng thái bàn giao
- Giữ lại source code, report và bằng chứng xác minh.
- Chỉ xóa những thứ thuộc về môi trường tạm hoặc build trung gian.
- Ghi rõ phần nào được giữ lại để nộp và phần nào đã được xóa.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 4. Kết quả
Sau bước này, Lexi đã ở trạng thái sẵn sàng bàn giao với tài nguyên được dọn sạch và bằng chứng triển khai vẫn còn đủ để đối chiếu.

[Quay lại trang chủ](../../)
