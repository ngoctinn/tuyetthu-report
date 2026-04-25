## Thiết lập Frontend Lexi
Phần frontend của Lexi nằm trong repo `lexi-fe` và dùng Next.js App Router, React 19, Tailwind CSS v4 và React Query.

## 1. Clone repository

```bash
git clone https://github.com/NeuraX-HQ/neurax-web-app.git
cd lexi-fe
```

## 2. Cài đặt phụ thuộc

```bash
pnpm install
```

## 3. Chạy frontend local

```bash
pnpm dev
```

## 4. Biến môi trường cần có

- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_AWS_REGION`
- `NEXT_PUBLIC_COGNITO_USER_POOL_ID`
- `NEXT_PUBLIC_COGNITO_CLIENT_ID`
- `NEXT_PUBLIC_WS_URL`

Các giá trị này phải lấy từ output backend, không hard-code trong frontend.

## 5. Những màn hình cần kiểm chứng

- Public marketing pages.
- Các màn hình login, signup và onboarding.
- Protected app shell và route guard.
- Dashboard, learn, flashcards, profile và speaking session.
- Admin và route test nội bộ nếu cần.

## 6. Điều cần ghi trong report

- Frontend đã đọc đúng output backend như thế nào.
- Route nào được bảo vệ và route nào public.
- Speaking session có chạy qua WebSocket hay đang dùng fallback mock.
- Chụp ảnh hoặc log ngay sau mỗi bước xác minh.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:

## 7. Kết quả

Sau bước này, `lexi-fe` đã chuyển từ giao diện độc lập sang một frontend kết nối backend thật. Report nên chốt rõ luồng public -> auth -> protected app shell -> onboarding guard -> dashboard đã được thể hiện ngay trên giao diện.

[Tiếp tục đến 4.4 Thiết lập Backend](../4.4-Backend/)
