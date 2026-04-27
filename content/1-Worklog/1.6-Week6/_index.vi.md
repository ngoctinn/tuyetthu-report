### Tuần 6: Nghiên cứu và Phát triển AI Services (R&D AI/ML)

### Mục tiêu Tuần 6:

* Tìm hiểu Generative AI và Foundation Models thông qua Amazon Bedrock.
* Thực hành tích hợp Amazon Transcribe (Speech-to-Text).
* Sử dụng Amazon Polly (Text-to-Speech).
* Khởi tạo frontend Lexi bằng Next.js App Router.

### Nội dung công việc:

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Khởi tạo project `lexi-fe` <br>&emsp; + Cài đặt dependencies và xác nhận cấu trúc Next.js App Router <br>&emsp; + Chuẩn hóa script dev/build để chạy local ổn định | 05/03/2026 | 05/03/2026 | [Next.js](https://nextjs.org/) |
| 2 | - Thiết lập route groups <br>&emsp; + Tạo public pages, auth pages và protected app shell <br>&emsp; + Cấu hình layout tách biệt để dễ mở rộng sau này | 06/03/2026 | 06/03/2026 | - |
| 3 | - Đồng bộ biến môi trường <br>&emsp; + Nối `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL` và các biến Cognito <br>&emsp; + Kiểm tra frontend đọc đúng output backend từ sandbox | 07/03/2026 | 07/03/2026 | - |
| 4 | - Tìm hiểu Generative AI và Foundation Models <br>&emsp; + Khám phá danh mục Foundation Model của Amazon Bedrock <br>&emsp; + Nghiên cứu cách gọi các mô hình (Claude, Llama) | 09/03/2026 | 09/03/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) |
| 5 | - Thực hành tích hợp Amazon Transcribe <br>&emsp; + Chuyển đổi file âm thanh người dùng gửi lên thành văn bản (Speech-to-Text) <br>&emsp; + Sử dụng Amazon Polly để tạo phản hồi bằng giọng nói tự nhiên (Text-to-Speech) | 10/03/2026 | 10/03/2026 | [Amazon Transcribe](https://docs.aws.amazon.com/transcribe/) <br> [Amazon Polly](https://docs.aws.amazon.com/polly/) |
| 6 | - Dựng dashboard shell <br>&emsp; + Tạo khung dashboard, sidebar/nav và các component dùng chung <br>&emsp; + Chuẩn bị chỗ cho learn, flashcards, profile và speaking session | 11/03/2026 | 11/03/2026 | - |

### Kết quả:

* **Nền tảng Frontend:**
  * `lexi-fe` được khởi tạo theo đúng kiến trúc App Router, với các nhóm route rõ ràng cho public, auth và protected app.

* **Kết nối Backend:**
  * Frontend đọc được output backend thông qua biến môi trường và sẵn sàng gọi API / WebSocket thật.

* **Khung Giao diện:**
  * Dashboard shell và các component dùng chung đã đủ để triển khai tiếp các luồng học tập cốt lõi của Lexi.

* **Xây dựng thành công nguyên mẫu (Prototype) có khả năng nghe, hiểu và phản hồi lại người dùng bằng giọng nói.**

### Bài học:

* **Bài học 1:** Sai lệch giữa biến môi trường local và output backend có thể làm toàn bộ luồng auth bị đứt ngay từ đầu.
* **Bài học 2:** Với một app web như Lexi, cấu trúc route và contract env phải rõ ràng trước khi đi sâu vào UI chi tiết.

### Kế hoạch Tuần 7:

* Hoàn thiện luồng đăng nhập và đăng xuất bằng Cognito.
* Làm ổn định token handling và route guard.
* Bắt đầu kiểm thử bảo mật cho luồng auth.
