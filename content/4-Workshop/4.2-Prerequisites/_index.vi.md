## Điều kiện tiên quyết
Trước khi bắt đầu, hãy chuẩn bị đúng toolchain để làm việc với `lexi-be`, `lexi-fe` và site báo cáo.

## 1. AWS Account & Access
- Có AWS account hoặc profile đã cấu hình để deploy và kiểm tra backend.
- Có quyền đọc output của stack để lấy `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId` và `LoginUrl`.
- Region phải trùng với region đã dùng cho stack đang triển khai.

## 2. Công cụ máy tính local
- **AWS CLI v2**: kiểm tra account, profile và output.
- **AWS SAM CLI**: build và deploy backend `lexi-be`.
- **Python 3.12**: runtime cho Lambda backend.
- **Node.js 20+**: chạy `lexi-fe`.
- **pnpm**: package manager khuyến nghị cho frontend.
- **Git**: clone và đồng bộ repo.
- **Docker Desktop**: phục vụ build/test cục bộ khi cần.
- **Postman hoặc công cụ tương đương**: kiểm thử REST API.
- **Trình duyệt hiện đại**: kiểm thử login, route guard và app shell.
- **Hugo**: nếu cần chạy và kiểm tra site báo cáo.

## 3. Cấu hình dự án
- Kiểm tra các file env cho frontend như `.env.local` hoặc file mẫu tương ứng.
- Xác nhận các biến `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_AWS_REGION`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID` và `NEXT_PUBLIC_WS_URL` sẽ được điền từ output backend.
- Đảm bảo workspace mở đúng cả `lexi-be`, `lexi-fe` và `lexi-report`.

## 4. Kết quả mong đợi
- Toolchain sẵn sàng cho backend, frontend và report.
- Người viết đã biết cần kiểm tra output nào trước khi đi sang các bước deploy và integrate.
- Mọi biến cấu hình quan trọng đã được liệt kê rõ để tránh lệch giữa backend và frontend.

[Tiếp tục đến 4.3 Thiết lập Frontend](../4.3-Frontend/)
