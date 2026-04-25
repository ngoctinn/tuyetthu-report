## Thiết lập Backend Lexi
Chúng ta sẽ khởi tạo backend `lexi-be` bằng AWS SAM và Python 3.12, rồi triển khai sandbox để lấy các output dùng cho frontend.

## 1. Chuẩn bị thư mục backend

Làm việc trực tiếp trong repo `lexi-be`:

```bash
cd lexi-be
```

## 2. Cài đặt phụ thuộc

```bash
python -m pip install -r src/requirements.txt
python -m pip install -r tests/requirements.txt
```

## 3. Build và triển khai sandbox

```bash
sam build
sam deploy --guided
```

Nếu cần kiểm thử local trước khi deploy, dùng thêm:

```bash
sam local start-api
sam local invoke <FunctionName> --event events/<payload>.json
```

## 4. Các lớp tài nguyên chính

Bên trong `template.yaml` và các file nested stack, report cần nhấn mạnh các lớp sau:

1. **Auth**: Cognito User Pool, App Client và callback flow.
2. **Data**: DynamoDB single-table cho hồ sơ, session, flashcards và progress.
3. **API / Functions**: Lambda handlers cho profile, onboarding, vocabulary, admin và speaking.
4. **Realtime**: WebSocket API cho speaking session.
5. **Storage**: S3 cho media và artifact nội bộ.

## 5. Output phải chốt

| Output | Dùng cho |
|--------|----------|
| `ApiUrl` | REST API cho `lexi-fe` |
| `WebSocketUrl` | Speaking session realtime |
| `UserPoolId` | Cognito config trên frontend |
| `UserPoolClientId` | Login và callback flow |
| `LoginUrl` | Chuyển người dùng vào auth flow |

## 6. Cách kiểm chứng

- Gọi thử API bằng Postman hoặc công cụ tương đương.
- Kiểm tra log Lambda khi xử lý request.
- Xác nhận dữ liệu đã được ghi đúng vào DynamoDB.
- Đảm bảo frontend có thể đọc lại các output qua `NEXT_PUBLIC_*`.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 7. Kết quả

Sau bước này, backend đã trở thành hợp đồng thực tế cho frontend. Report nên chốt rõ rằng Lexi đã có một lớp API, auth và realtime riêng để các phần sau của workshop chỉ việc nối vào.

[Tiếp tục đến 4.5 Tầng kiểm thử và hardening](../4.5-Policy-and-Hardening/)
