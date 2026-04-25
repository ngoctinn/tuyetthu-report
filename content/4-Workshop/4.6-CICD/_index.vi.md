## CI/CD cho Lexi
Phần này ghi lại cách giữ backend `lexi-be` và frontend `lexi-fe` luôn đồng bộ với source code trong quá trình triển khai.

## 1. Nhánh và môi trường
- `main`: môi trường đã sẵn sàng cho bản cuối.
- `staging`: nếu cần kiểm thử trước khi chốt.
- `sandbox`: dùng cho phát triển cục bộ hoặc thử nghiệm an toàn.

## 2. Backend deployment
- Chạy build và deploy bằng SAM cho `lexi-be`.
- Kiểm tra output sau deploy để xác nhận API, auth và realtime đã sẵn sàng.

## 3. Frontend build
- Chạy build cho `lexi-fe` sau khi đã có env đúng.
- Xác nhận frontend đọc đúng `NEXT_PUBLIC_*` và không hard-code output.

## 4. Đồng bộ local
- Ghi rõ cách đồng bộ file env hoặc output để local dev không lệch với môi trường deploy.
- Không commit các file chứa output nhạy cảm nếu quy trình của dự án yêu cầu giữ riêng.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 5. Kết quả
Sau bước này, report phải cho thấy Lexi đã có cách deploy và build nhất quán giữa backend và frontend.

[Tiếp tục đến 4.7 Dọn dẹp](../4.7-Cleanup/)
