### Tuần 8: Tối ưu hóa, Kiểm thử và Hoàn thiện báo cáo

### Mục tiêu Tuần 8:

* Xây dựng các màn hình học tập cốt lõi của Lexi.
* Tích hợp luồng speaking session qua WebSocket.
* Thực hiện Unit Test cho Lambda Functions.
* Tối ưu hóa hiệu năng và hoàn thiện báo cáo.

### Nội dung công việc:

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Dựng màn hình Dashboard / Learn <br>&emsp; + Tạo khung nội dung cho các luồng học chính <br>&emsp; + Gom các component dùng chung cho trang nội bộ | 19/03/2026 | 19/03/2026 | - |
| 2 | - Tạo Vocabulary / Flashcards state <br>&emsp; + Dựng dữ liệu mẫu và trạng thái tương tác cho từ vựng <br>&emsp; + Giữ UI ổn định khi backend chưa đủ dữ liệu thật | 20/03/2026 | 20/03/2026 | - |
| 3 | - Tích hợp speaking session <br>&emsp; + Nối WebSocket hook vào luồng nói chuyện realtime <br>&emsp; + Kiểm tra fallback mock khi WebSocket chưa sẵn sàng | 21/03/2026 | 21/03/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api.html) |
| 4 | - Kiểm thử end-to-end các luồng <br>&emsp; + Test dashboard, learn, profile và speaking flows <br>&emsp; + Rà soát bảo mật cho auth và WebSocket endpoint | 23/03/2026 | 23/03/2026 | - |
| 5 | - Thực hiện Unit Test cho Lambda Functions <br>&emsp; + Viết test xác nhận logic xử lý đúng <br>&emsp; + Tối ưu hóa hiệu năng (MemorySize, Timeout) | 24/03/2026 | 24/03/2026 | - |
| 6 | - Phân tích chi phí và hoàn thiện báo cáo <br>&emsp; + Phân tích chi phí thực tế qua AWS Cost Explorer <br>&emsp; + Tổng hợp kết quả, chụp ảnh minh họa hệ thống <br>&emsp; + Hoàn thiện báo cáo thực tập tốt nghiệp | 25/03/2026 | 25/03/2026 | [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/) |

### Kết quả:

* **Luồng Học Tập Cốt Lõi:**
  * Dashboard, vocabulary, flashcards và speaking session đã có khung hoạt động rõ ràng để tiếp tục mở rộng.

* **Realtime Path:**
  * WebSocket speaking flow được nối vào frontend và có fallback khi môi trường chưa đầy đủ.

* **Trải nghiệm UI ổn định:**
  * Các trạng thái loading, lỗi và empty state được chuẩn hóa để người dùng không bị đứt mạch khi học.

* **Hệ thống Lexi đạt trạng thái sẵn sàng vận hành:**
  * Báo cáo được hoàn thiện với đầy đủ số liệu và sơ đồ kiến trúc.
  * Tất cả flows được kiểm thử.

### Bài học:

* **Bài học 1:** Unit testing catches edge cases early.
* **Bài học 2:** Performance tuning is continuous.
* **Bài học 3:** Security testing must include auth and realtime endpoints.
* **Bài học 4:** Với Lexi, một màn hình học tốt không chỉ cần dữ liệu đúng mà còn cần trạng thái UI mượt và nhất quán.

### Suy ngẫm cuối cùng:

Sau 8 tuần, đã đi từ kiến thức AWS cơ bản sang triển khai một sản phẩm web thật với frontend, backend, auth, realtime, testing và cost management. Hệ thống Lexi sẵn sàng vận hành với đầy đủ tính năng học tập, xác thực người dùng, và tích hợp AI/ML.
