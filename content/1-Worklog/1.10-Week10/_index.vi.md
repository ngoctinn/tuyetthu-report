### Mục tiêu Tuần 10

* Rà soát sâu các boundary của backend và route guard.
* Hoàn thiện sơ đồ kiến trúc của Lexi.
* Chuẩn bị bộ deliverables cho phần tổng kết.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Kiểm thử boundary authorization <br>&emsp; + Rà lại các endpoint profile, onboarding và vocabulary để bảo đảm không có truy cập chéo <br>&emsp; + Xác nhận các kiểm tra ownership chạy đúng ở backend | 02/04/2026 | 02/04/2026 | [OWASP Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/) |
| 2 | - Kiểm thử API và WebSocket <br>&emsp; + Gửi request thử nghiệm tới các endpoint REST và realtime <br>&emsp; + Ghi nhận các lỗi response, timeout và xác thực token | 03/04/2026 | 03/04/2026 | [Burp Suite](https://portswigger.net/burp) |
| 3 | ⭐ **SỰ KIỆN:** AWS Cloud Mastery 2 (FPT Uni) | 04/04/2026 | 04/04/2026 | - |
| 4 | 🎨 Hoàn thành sơ đồ kiến trúc + 📦 Nộp deliverables <br>&emsp; + Chốt sơ đồ luồng public → auth → app shell → API/WebSocket → DynamoDB/S3 <br>&emsp; + Nộp toàn bộ deliverables theo đúng mốc tuần | 05/04/2026 | 05/04/2026 | - |
| 5 | - Báo cáo phát hiện và kiểm chứng <br>&emsp; + Tổng hợp các vấn đề đã thấy trong quá trình test <br>&emsp; + Phân loại theo mức độ ưu tiên để xử lý tiếp | 07/04/2026 | 07/04/2026 | - |
| 6 | - Siết lại cấu hình <br>&emsp; + Rà soát permission, env vars và redirect flow <br>&emsp; + Hoàn thiện các điểm còn thiếu trước tuần vá lỗi | 08/04/2026 | 08/04/2026 | - |

### Kết quả đạt được trong Tuần 10

* **Boundary kiểm soát tốt hơn:**
  * Các endpoint quan trọng của Lexi đã được test lại để bảo đảm user chỉ thấy dữ liệu của chính mình.

* **Sơ đồ kiến trúc hoàn chỉnh:**
  * Luồng public, auth, app shell, API/WebSocket, DynamoDB và S3 đã được chốt trong sơ đồ tổng thể.

* **Deliverables được nộp đúng hạn:**
  * Bộ tài liệu tuần 10 được đóng lại để chuyển sang giai đoạn sửa lỗi và QA.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Phải tách bạch giữa lỗi cấu hình env, lỗi route guard và lỗi logic backend khi kiểm thử.
* **Bài học:**
  * Bảo mật của Lexi phụ thuộc cả vào permission backend lẫn cách frontend chặn route và xử lý token.

### Kế hoạch Tuần 11

* Khắc phục các lỗi còn lại sau khi test.
* Chạy lại toàn bộ regression test.
* Đóng các ticket bảo mật và bug còn tồn đọng.
