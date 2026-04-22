---
title: "Worklog Tuần 4"
date: 2026-03-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

### Mục tiêu Tuần 4
* Bắt đầu triển khai backend nền tảng của Lexi trên AWS SAM, bao gồm Cognito, DynamoDB, API Gateway và Lambda.
* Thiết lập các thành phần hạ tầng chính cho luồng profile và xác thực.
* Tạo sườn cho module hồ sơ người dùng và các API `GET /profile`, `PATCH /profile` đầu tiên của project thật.

Tuần này là thời điểm kiến trúc backend bắt đầu chuyển thành hệ thống chạy thật. Các ghi chú nên làm rõ phần nào đã trở thành hạ tầng, phần nào đã trở thành API, và phần nào còn đang chờ frontend nối vào ở tuần sau.

### Các công việc thực hiện trong tuần
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Đọc template SAM và cách tổ chức module hạ tầng <br> - Xác định các resource cần có cho backend                                                     | 30/03/2026   | 30/03/2026      | - |
| 3   | - Cấu hình DynamoDB table và các biến môi trường <br> - Rà soát IAM policy cho các hàm Lambda                                                        | 31/03/2026   | 31/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Điều chỉnh các handler cho module hồ sơ <br>&emsp; + Get profile <br>&emsp; + Update profile <br> - Kiểm tra luồng đọc ghi dữ liệu              | 01/04/2026   | 01/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Chạy thử các API ở local <br> - Kiểm tra response, log và lỗi triển khai ban đầu                                                                  | 02/04/2026   | 02/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Cập nhật lại tài liệu kiến trúc và ghi chú các vấn đề tích hợp <br> - Chuẩn bị cho phần kết nối frontend ở tuần tiếp theo                         | 03/04/2026   | 03/04/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 4:

* Hiểu cách backend của Lexi được triển khai trên AWS SAM và cách chia module cho từng thành phần.
* Thiết lập được các tài nguyên nền tảng cần thiết cho backend, bao gồm lưu trữ dữ liệu, xác thực và API phục vụ luồng profile.
* Thực hiện được các API cơ bản cho module hồ sơ và kiểm tra được luồng đọc ghi dữ liệu.
* Biết cách theo dõi log, xử lý lỗi triển khai ban đầu và cập nhật lại tài liệu liên quan.
* Có nền tảng đủ rõ để chuyển sang giai đoạn tích hợp với frontend ở tuần sau.

### Thách thức & Bài học kinh nghiệm:

* **Thách thức:** Lớp cấu hình IAM, DynamoDB và handler phụ thuộc lẫn nhau nên các lỗi ban đầu dễ lan sang nhiều chỗ cùng lúc.
* **Bài học:** Đi theo thứ tự resource -> quyền -> handler -> local test giúp khoanh vùng vấn đề rõ hơn và giảm thời gian debug.

### Kế hoạch Tuần 5:

* Bắt đầu nối frontend thật với backend qua auth flow và profile API.
* Hoàn thiện protected shell, dashboard và onboarding trên frontend.
* Kiểm tra end-to-end để ghi nhận các lỗi giao diện và trạng thái đầu tiên.


