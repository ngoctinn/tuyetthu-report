## Tuần 2: Hạ tầng cốt lõi

**Ngày:** 16/03/2026 - 22/03/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 2:

* **Triển khai Database:** Tạo RDS MySQL instance, cấu hình backup, thiết lập security
* **Cân bằng tải:** Tạo Application Load Balancer, cấu hình target groups, listener
* **Hỗ trợ nhóm:** Giúp team fix lỗi kết nối RDS, debug issues
* **Tham gia sự kiện:** AWS Community Day để cập nhật tính năng mới, hình thành ý tưởng Lexi
* **Giám sát nâng cao:** Tạo CloudWatch custom metrics, xây dựng dashboard
* **Auto Scaling:** Cấu hình Auto Scaling Groups, scaling policies
* **Phác thảo Proposal:** Bắt đầu phác thảo proposal cho dự án Lexi

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Triển khai RDS Database** (6h) <br> - Tạo RDS instance: MySQL 8.0, db.t3.micro, multi-AZ <br> - Cấu hình RDS backup: 7 days retention, backup window <br> - Cấu hình RDS security: Security group, parameter group <br> - Tạo database, user, password <br> - Kiểm thử kết nối: MySQL client, test connection | 16/03/2026 | 16/03/2026 | ✅ Hoàn thành | [Amazon RDS](https://docs.aws.amazon.com/rds/)<br>[RDS Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html) |
| **Thứ 3** | **Tạo Application Load Balancer** (4h) <br> - Tạo ALB: public subnets <br> - Cấu hình target groups: HTTP:80, health check <br> - Cấu hình listener: Port 80 → target group <br> - Kiểm thử ALB: Test load balancing | 17/03/2026 | 17/03/2026 | ✅ Hoàn thành | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/)<br>[Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) |
| **Thứ 4** | **Hỗ trợ team & Tham gia sự kiện** (5h) <br> - Hỗ trợ team fix lỗi RDS: Debug connection issues <br> - Tham gia AWS Community Day: Networking, ý tưởng Lexi <br> - Ghi chép ý tưởng từ sự kiện | 18/03/2026 | 18/03/2026 | ✅ Hoàn thành | [AWS Community](https://aws.amazon.com/developer/community/) |
| **Thứ 5** | **Cấu hình CloudWatch Metrics & Dashboard** (5h) <br> - Tạo CloudWatch Custom Metrics: CPU, Memory, Disk <br> - Xây dựng CloudWatch Dashboard: RDS, ALB, EC2 metrics <br> - Cấu hình alarms: RDS CPU > 80%, ALB latency > 1s | 19/03/2026 | 19/03/2026 | ✅ Hoàn thành | [CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)<br>[CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html) |
| **Thứ 6** | **Cấu hình Auto Scaling** (5h) <br> - Tạo Auto Scaling Groups: Launch template, min 1, max 3 <br> - Tạo Scaling Policies: CPU-based (target 70%), scale up/down <br> - Kiểm thử Auto Scaling: Trigger scaling, verify behavior | 20/03/2026 | 20/03/2026 | ✅ Hoàn thành | [Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html)<br>[Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html) |
| **Thứ 7** | **Kiểm thử & Tài liệu** (2h) <br> - Kiểm thử Load Balancer: Test traffic distribution <br> - Kiểm thử Auto Scaling: Verify scaling behavior <br> - Tài liệu hóa cấu hình | 21/03/2026 | 21/03/2026 | ✅ Hoàn thành | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Chủ nhật** | **Tổng kết & Chuẩn bị Tuần 3** (2h) <br> - Review checklist Tuần 2 <br> - Ghi chép issues & lessons learned <br> - Chuẩn bị resources cho Tuần 3 <br> - Cập nhật documentation | 22/03/2026 | 22/03/2026 | ✅ Hoàn thành | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services được học:

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **RDS** | Cơ sở dữ liệu quan hệ | ✅ MySQL instance |
| **Load Balancer** | Cân bằng tải | ✅ ALB + Target Groups |
| **Auto Scaling** | Tự động mở rộng | ✅ Scaling Groups |
| **CloudWatch** | Giám sát | ✅ Metrics + Dashboard |
| **EC2** | Máy chủ ảo | ✅ Web server |

### Kết quả:

* **Triển khai Database:**
  * ✅ RDS MySQL instance được tạo (db.t3.micro, multi-AZ)
  * ✅ RDS backup được cấu hình (7 days retention)
  * ✅ RDS security được cấu hình (Security group, parameter group)
  * ✅ Database, user, password được tạo
  * ✅ Kết nối RDS được kiểm thử thành công

* **Load Balancing & High Availability:**
  * ✅ Application Load Balancer được tạo
  * ✅ Target Groups được cấu hình (HTTP:80, health check)
  * ✅ Listener được cấu hình (Port 80 → target group)
  * ✅ Load Balancer được kiểm thử thành công

* **Hỗ trợ nhóm & Sự kiện:**
  * ✅ Team được hỗ trợ fix lỗi RDS
  * ✅ Tham gia AWS Community Day
  * ✅ Ý tưởng Lexi được hình thành từ sự kiện

* **Giám sát & Monitoring:**
  * ✅ CloudWatch Custom Metrics được tạo (CPU, Memory, Disk)
  * ✅ CloudWatch Dashboard được xây dựng (RDS, ALB, EC2 metrics)
  * ✅ Alarms được cấu hình (RDS CPU > 80%, ALB latency > 1s)

* **Auto Scaling:**
  * ✅ Auto Scaling Groups được tạo (min 1, max 3)
  * ✅ Scaling Policies được cấu hình (CPU-based, target 70%)
  * ✅ Auto Scaling được kiểm thử thành công

### Bài học:

* **Bài học 1: RDS vs DynamoDB** - RDS là relational database, cần quản lý, chi phí cao. DynamoDB là NoSQL, auto-scaling, pay-per-request. Cho Lexi, DynamoDB là lựa chọn tốt hơn vì cần auto-scaling. Giải pháp: Sử dụng DynamoDB cho dữ liệu học tập, RDS cho dữ liệu người dùng. Kết quả: Kiến trúc database linh hoạt, chi phí tối ưu.

* **Bài học 2: Load Balancer & Auto Scaling** - Load Balancer phân tán traffic, Auto Scaling tự động mở rộng. Kết hợp hai dịch vụ này tạo high availability. Cho Lexi, API Gateway tự động scaling. Giải pháp: Sử dụng API Gateway + Lambda cho backend. Kết quả: Backend có khả năng mở rộng tự động.

* **Bài học 3: CloudWatch Metrics & Dashboards** - Giám sát thực tế, cảnh báo tự động. Tạo custom metrics để theo dõi business metrics. Giải pháp: Tạo dashboard cho từng team (Frontend, Backend, DevOps). Kết quả: Visibility toàn bộ hệ thống.

* **Bài học 4: AWS Well-Architected Framework** - 6 Trụ cột: Operational Excellence, Security, Reliability, Performance, Cost, Sustainability. Reliability: Multi-AZ, Auto Scaling. Performance: Load Balancer, Caching. Cost: RDS vs DynamoDB trade-off. Giải pháp: Áp dụng framework vào thiết kế Lexi. Kết quả: Lexi có kiến trúc vững chắc.

### Kế hoạch Tuần 3:

* **Bảo mật AWS:** Tìm hiểu Cognito, Identity Center, KMS, Security Hub
* **IAM Policies:** Nghiên cứu IAM policies, ranh giới quyền hạn, giới hạn địa lý
* **Security Hub:** Kích hoạt AWS Security Hub, thiết lập đường cơ sở bảo mật
* **Phác thảo Proposal:** Tiếp tục phác thảo proposal cho dự án Lexi
* **Tìm hiểu Lambda:** Khám phá AWS Lambda, API Gateway cho backend

---

## 📊 Thống kê Tuần 2:

| Tiêu chí | Giá trị |
|----------|--------|
| **Tổng thời gian** | 32 giờ |
| **Số ngày làm việc** | 7 ngày |
| **Số AWS services** | 5 services |
| **Số hoạt động** | 20+ hoạt động |
| **Khả thi** | ✅ 95% |

---

**Cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Hoàn thành
