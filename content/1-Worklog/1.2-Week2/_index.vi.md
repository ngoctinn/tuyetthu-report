### Tuần 2: Hạ tầng cốt lõi - Tính toán và Lưu trữ (Compute & Storage)

### Mục tiêu Tuần 2:

* Thực hành với Amazon S3, EC2 và RDS.
* Tham gia sự kiện AWS re:Invent 2025 Recap.
* Bắt đầu phác thảo proposal cho Lexi.
* Nghiên cứu AWS Well-Architected Framework.

### Nội dung công việc:

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | ⭐ **SỰ KIỆN:** AWS re:Invent 2025 Recap - Vietnam Edition <br>&emsp; - Soạn thảo proposal cho Lexi <br>&emsp; + Phối hợp cùng Hưng tinh chỉnh problem statement và đánh giá hướng triển khai cho MVP. | 27/01/2026 | 27/01/2026 | - |
| 2 | - Lab 6: RDS Database <br>&emsp; + Dùng Linux qua EC2 để cài MySQL <br>&emsp; + Tạo Load Balancer & Target Groups | 28/01/2026 | 28/01/2026 | [Lab 6](https://000006.awsstudygroup.com/) |
| 3 | - Lab 5: Hỗ trợ team fix lỗi script lab kết nối RDS <br> - Thiếu bước `cd` tới thư mục ứng dụng | 29/01/2026 | 29/01/2026 | [Lab 5](https://000005.awsstudygroup.com/) |
| 4 | - Nghiên cứu các nền tảng tham chiếu để định hình Lexi: <br>&emsp; + Tìm hiểu Cal AI. <br>&emsp; + Khám phá các ý tưởng sản phẩm và luồng người dùng để chọn hướng phù hợp. | 30/01/2026 | 30/01/2026 | - |
| 5-6 | - Làm lại Lab 10: Route 53 Hybrid DNS & Microsoft AD <br> - Lab 8: CloudWatch Metrics & Dashboard <br> - Khảo sát AWS Well-Architected Framework (6 Trụ cột: Vận hành, Bảo mật, Tin cậy, Hiệu suất, Chi phí, Bền vững) | 31/01/2026 | 01/02/2026 | [Lab 8](https://000008.awsstudygroup.com/) |

### Kết quả:

* **Lên ý tưởng & Hoạch định:**
  * Đóng góp trực tiếp vào việc chốt problem statement cho Lexi và cùng nhóm phân tích hướng đi phù hợp cho MVP.
  * Tham khảo và phân tích các nền tảng thực tế để rút ra định hướng thiết kế phù hợp.

* **Triển khai Lưu trữ Đám mây:**
  * Nắm bắt cách khởi tạo và quản lý hệ quản trị cơ sở dữ liệu trên RDS, thao tác tích hợp thành công MySQL Client từ EC2 vào môi trường ảo (Lab 6).
  * Triển khai thành công một website tĩnh trên S3 và một máy chủ web cơ bản trên EC2.

* **Thiết lập Mạng & Đo lường:**
  * Khảo sát thiết lập mô hình DNS lai (Hybrid DNS) thông qua Route 53 kết hợp dịch vụ Microsoft AD (Lab 10).
  * Khai thác Amazon CloudWatch để xây dựng các biểu đồ giám sát và hệ thống cảnh báo tự động, theo dõi trực quan hiệu năng hệ thống (Lab 8).

* **Ý tưởng Lexi được hình thành từ AWS re:Invent.**

### Bài học:

* **Bài học 1:** Phải check lại nội dung trong tài liệu do có nhiều dịch vụ đã được cập nhật, làm theo tài liệu khiến bị lỗi.
* **Bài học 2:** Leaving AWS resources running causes extra charges.

### Kế hoạch Tuần 3:

* Hoàn thành Module 5: lý thuyết các dịch vụ bảo mật (Cognito, Identity Center, KMS, Security Hub).
* Thực hành chuyên sâu về IAM policies, Permission Boundaries và giới hạn địa lý.
* Kích hoạt AWS Security Hub và thiết lập baseline bảo mật đầu tiên.
