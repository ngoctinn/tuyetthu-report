# Nền tảng Lexi

## MVP web app luyện tiếng Anh với AI, flashcards và speaking session

### 1. Tóm tắt dự án

Lexi là một MVP web app luyện tiếng Anh được tách thành ba phần rõ ràng: `lexi-be` là backend chạy bằng AWS SAM và Python 3.12, `lexi-fe` là frontend chạy Next.js App Router với React 19 và Tailwind CSS v4, còn `lexi-report` là site báo cáo viết bằng Hugo.

Luồng người dùng của Lexi đi theo thứ tự public marketing -> auth -> protected app shell -> onboarding guard -> dashboard. Ở trạng thái hiện tại, auth và profile đã được nối với backend thật, speaking session dùng WebSocket riêng, và một số màn hình nội bộ vẫn giữ mock-first để local development không bị đứt mạch.

### 2. Bối cảnh và giải pháp

#### Vấn đề hiện tại

Người học tiếng Anh thường cần một hệ thống nhớ được trạng thái học, cho phép luyện nói có phản hồi, và không bắt buộc phải quay lại từ đầu ở mỗi phiên. Nếu chỉ có các màn hình tĩnh hoặc dữ liệu rời rạc, trải nghiệm học sẽ nhanh chóng bị ngắt quãng.

#### Lexi giải quyết thế nào?

Lexi gom các nhu cầu đó vào một sản phẩm thống nhất:

- **AWS Cognito** xử lý đăng nhập, xác thực và token.
- **AWS API Gateway + Lambda** cung cấp REST API cho profile, onboarding, vocabulary và các luồng nghiệp vụ chính.
- **WebSocket API** phục vụ speaking session realtime.
- **Amazon DynamoDB single-table** lưu trạng thái học, phiên speaking, flashcards và dữ liệu hồ sơ.
- **Amazon S3** giữ file media và artifact phục vụ các luồng nội bộ.
- **Next.js App Router** giúp `lexi-fe` chia rõ public, auth, app và admin routes.
- **React Query** giữ dữ liệu server đồng bộ và giảm refetch không cần thiết.

#### Trạng thái tính năng

| Tính năng | Trạng thái | Ghi chú |
|-----------|-----------|---------|
| Đăng nhập / xác thực | Đã xác minh | Dùng Cognito và callback flow thật |
| Hồ sơ / onboarding | Đã xác minh | Đọc và ghi dữ liệu thật từ backend |
| Speaking session | Đã xác minh một phần | Có WebSocket realtime và fallback mock khi env chưa sẵn sàng |
| Vocabulary translation | Đã xác minh | REST API phục vụ luồng học từ |
| Flashcards | Mock-first / đang hoàn thiện | Giữ local UX ổn định trong lúc hoàn thiện |
| Dashboard / progress | Đã xác minh một phần | Gắn với dữ liệu học và route bảo vệ |
| Admin / scenario | Nội bộ / seed data | Dùng cho kiểm thử và quản trị trước khi mở rộng |

### 3. Kiến trúc tổng quan

title: "Đề xuất dự án Lexi"
date: 2026-04-21
weight: 1
chapter: false
---

# Đề xuất dự án Lexi

## Thời gian thực tập: 09/03/2026 đến 02/05/2026

### 1. Đề xuất dự án

Lexi được đề xuất như một MVP web app luyện speaking tiếng Anh với AI, flashcards và progress tracking. Dự án được thiết kế để kết nối nội dung học, tiến độ người dùng và speaking realtime trong một trải nghiệm thống nhất.

### 2. Vấn đề cần giải quyết

Người học tiếng Anh thường cần một hệ thống nhớ được trạng thái học, hỗ trợ luyện nói trực tiếp và giữ trải nghiệm nhất quán giữa login, profile và dashboard. Khi frontend, backend và dữ liệu học không đi cùng nhau, sản phẩm sẽ khó dùng và khó mở rộng.

### 3. Giải pháp đề xuất

Lexi giải quyết bài toán bằng ba phần phối hợp:

- `lexi-be`: AWS SAM, Python 3.12, Cognito, API Gateway, WebSocket API, DynamoDB và S3.
- `lexi-fe`: Next.js App Router, React 19, Tailwind CSS v4 và React Query.
- `lexi-report`: tài liệu song ngữ bằng Hugo để ghi lại dự án rõ ràng.

### 4. Phạm vi

Đề xuất này bao gồm các phần sau:

- Đăng nhập và xác thực
- Hồ sơ và onboarding
- Dashboard và theo dõi tiến độ
- Vocabulary và flashcards
- Speaking session qua WebSocket
- Dữ liệu admin hoặc seed data dùng cho kiểm thử nội bộ
- Tài liệu báo cáo cho kỳ thực tập

### 5. Tiêu chí thành công

Đề xuất được xem là đạt khi:

- backend outputs có sẵn để frontend sử dụng
- các route protected chỉ mở sau khi xác thực
- speaking có đường realtime thật hoặc fallback được ghi rõ
- báo cáo thể hiện dự án theo cấu trúc song ngữ rõ ràng

### 6. Hướng triển khai

Công việc sẽ đi theo thứ tự nền tảng truy cập, dữ liệu người dùng, học tập và speaking, rồi đến ổn định và bàn giao. Cách làm này giúp giữ MVP tập trung nhưng vẫn còn dư địa mở rộng về sau.

### 7. Sản phẩm mong đợi

- Backend outputs đã xác minh cho `lexi-fe`
- Biến môi trường frontend cho API, auth và WebSocket
- Các trang báo cáo song ngữ ghi lại dự án rõ ràng
| Route guard sai | Kiểm tra lại luồng public -> auth -> protected app shell |
