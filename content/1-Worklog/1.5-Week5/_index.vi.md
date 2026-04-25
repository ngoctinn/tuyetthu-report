### Mục tiêu Tuần 5

* Thiết lập sandbox backend cho Lexi bằng AWS SAM và Python 3.12.
* Chốt các output cần chia sẻ với frontend: `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl`.
* Ước tính chi phí vận hành và cấu hình ngân sách ban đầu để tránh vượt mức.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Phân tích cấu trúc backend Lexi <br>&emsp; + Đọc `template.yaml`, các Lambda handlers, lớp auth, data và storage <br>&emsp; + Map từng tài nguyên sang vai trò thực tế của nó trong luồng Lexi | 26/02/2026 | 26/02/2026 | - |
| 2 | - Triển khai sandbox backend <br>&emsp; + Chạy `sam build` và `sam deploy --guided` cho môi trường thử nghiệm <br>&emsp; + Xác nhận Cognito, DynamoDB, S3 và Lambda được tạo đúng | 27/02/2026 | 27/02/2026 | [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/) |
| 3 | - Đồng bộ cấu hình frontend <br>&emsp; + Xuất và kiểm tra các giá trị output cho frontend <br>&emsp; + Đối chiếu `NEXT_PUBLIC_*` để bảo đảm không hard-code URL hay ID | 28/02/2026 | 28/02/2026 | - |
| 4 | - Ước tính chi phí production <br>&emsp; + Tính chi phí cho Lambda, DynamoDB, S3, Cognito và WebSocket usage <br>&emsp; + So sánh chi phí sandbox với ước tính triển khai thật | 02/03/2026 | 02/03/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | - Cấu hình cảnh báo ngân sách <br>&emsp; + Thiết lập AWS Budgets với các ngưỡng cảnh báo theo tháng <br>&emsp; + Theo dõi chi phí theo dịch vụ để phát hiện sớm mức tăng bất thường | 03/03/2026 | 03/03/2026 | [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/) |
| 6 | - Kiểm tra sandbox toàn diện <br>&emsp; + Test luồng đăng nhập Cognito và gọi thử API mẫu <br>&emsp; + Xác nhận frontend đọc được output backend và xử lý lỗi env đúng cách | 04/03/2026 | 04/03/2026 | - |

### Kết quả đạt được trong Tuần 5

* **Hạ tầng nền tảng:**
  * Dựng được sandbox backend cho Lexi, với lớp auth, data, storage và realtime ở trạng thái sẵn sàng để tích hợp.

* **Hợp đồng frontend-backend:**
  * Chốt được bộ output cần thiết để frontend đọc lại qua biến môi trường mà không phải cấu hình thủ công.

* **Quản trị chi phí:**
  * Có ước tính chi phí và cảnh báo ngân sách sớm, giúp phạm vi MVP được kiểm soát rõ hơn.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Khác biệt giữa sandbox và triển khai thật khiến việc ước tính chi phí ban đầu dễ bị lệch nếu chỉ nhìn vào free tier.
* **Giải pháp:**
  * Dựa trên giá thị trường và output thực tế của backend để dựng một mức chi phí sát hơn.
* **Bài học:**
  * Với một ứng dụng như Lexi, hợp đồng backend phải rõ ngay từ sớm vì frontend phụ thuộc trực tiếp vào các output này.

### Kế hoạch Tuần 6

* Bắt đầu xây dựng frontend Lexi bằng Next.js App Router.
* Tạo các route public, auth và protected app shell.
* Kết nối frontend với output backend và kiểm tra luồng truy cập ban đầu.
