### Mục tiêu Tuần 8

* Xây dựng các màn hình học tập cốt lõi của Lexi.
* Tích hợp speaking session qua WebSocket.
* Cải thiện dashboard và các trạng thái UI còn thiếu.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Dựng màn hình Dashboard / Learn <br>&emsp; + Tạo khung nội dung cho các luồng học chính <br>&emsp; + Gom các component dùng chung cho trang nội bộ | 19/03/2026 | 19/03/2026 | - |
| 2 | - Tạo Vocabulary / Flashcards state <br>&emsp; + Dựng dữ liệu mẫu và trạng thái tương tác cho từ vựng <br>&emsp; + Giữ UI ổn định khi backend chưa đủ dữ liệu thật | 20/03/2026 | 20/03/2026 | - |
| 3 | - Tích hợp speaking session <br>&emsp; + Nối WebSocket hook vào luồng nói chuyện realtime <br>&emsp; + Kiểm tra fallback mock khi WebSocket chưa sẵn sàng | 21/03/2026 | 21/03/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api.html) |
| 4 | - Kết nối hồ sơ và onboarding <br>&emsp; + Đảm bảo dữ liệu người dùng hiển thị đúng trong app shell <br>&emsp; + Rà lại các điểm cần fetch lại từ backend | 23/03/2026 | 23/03/2026 | - |
| 5 | - Cải thiện UI/UX <br>&emsp; + Tinh chỉnh trạng thái rỗng, loading và lỗi <br>&emsp; + Đồng bộ ngôn ngữ, spacing và hierarchy giữa các màn hình | 24/03/2026 | 24/03/2026 | - |
| 6 | - Kiểm tra tích hợp cuối tuần <br>&emsp; + Chạy thử toàn bộ luồng dashboard, learn và speaking <br>&emsp; + Ghi nhận các điểm còn cần hoàn thiện trước QA | 25/03/2026 | 25/03/2026 | - |

### Kết quả đạt được trong Tuần 8

* **Luồng Học Tập Cốt Lõi:**
  * Dashboard, vocabulary, flashcards và speaking session đã có khung hoạt động rõ ràng để tiếp tục mở rộng.

* **Realtime Path:**
  * WebSocket speaking flow được nối vào frontend và có fallback khi môi trường chưa đầy đủ.

* **Trải nghiệm UI ổn định:**
  * Các trạng thái loading, lỗi và empty state được chuẩn hóa để người dùng không bị đứt mạch khi học.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Realtime path và mock fallback phải được giữ đồng thời để local development không bị gián đoạn.
* **Bài học:**
  * Với Lexi, một màn hình học tốt không chỉ cần dữ liệu đúng mà còn cần trạng thái UI mượt và nhất quán.

### Kế hoạch Tuần 9

* Kiểm thử đầy đủ các luồng learn, profile và speaking.
* Rà lại UX cho các màn hình nội bộ.
* Kiểm tra bảo mật cho auth và WebSocket endpoint.
