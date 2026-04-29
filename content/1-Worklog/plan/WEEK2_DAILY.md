# 📅 TUẦN 2: Hạ tầng cốt lõi - Chi tiết theo ngày

**Ngày:** 16/03/2026 - 22/03/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

---

## 📋 Lịch trình chi tiết (7 ngày)

| Ngày | Thứ | Thời gian | Công việc | Kết quả |
|------|-----|----------|----------|--------|
| **1** | **T2** | **6h** | • Tạo RDS instance (2h): MySQL 8.0, db.t3.micro, multi-AZ<br>• Cấu hình RDS backup (1h): Backup retention 7 days, backup window<br>• Cấu hình RDS security (1h): Security group, parameter group<br>• Tạo database (1h): Create database, user, password<br>• Kiểm thử kết nối (1h): MySQL client, test connection | ✅ RDS hoạt động<br>✅ Backup enabled<br>✅ Security configured<br>✅ Database created |
| **2** | **T3** | **4h** | • Tạo Application Load Balancer (1h): ALB, public subnets<br>• Cấu hình target groups (1h): HTTP:80, health check<br>• Cấu hình listener (1h): Port 80 → target group<br>• Kiểm thử ALB (1h): Test load balancing | ✅ ALB sẵn sàng<br>✅ Target groups<br>✅ Listener<br>✅ ALB tested |
| **3** | **T4** | **5h** | • Hỗ trợ team fix lỗi RDS (2h): Debug connection issues, help team<br>• Tham gia AWS Community Day (3h): Sự kiện, networking, ý tưởng Lexi | ✅ Team có thể kết nối<br>✅ Ý tưởng Lexi hình thành |
| **4** | **T5** | **5h** | • Tạo CloudWatch Custom Metrics (2h): CPU, Memory, Disk metrics<br>• Xây dựng CloudWatch Dashboard (2h): RDS metrics, ALB metrics, EC2 metrics<br>• Cấu hình alarms (1h): RDS CPU > 80%, ALB latency > 1s | ✅ Metrics configured<br>✅ Dashboard hoàn chỉnh<br>✅ Alarms ready |
| **5** | **T6** | **5h** | • Cấu hình Auto Scaling Groups (2h): Launch template, min 1, max 3<br>• Tạo Scaling Policies (2h): CPU-based (target 70%), scale up/down<br>• Kiểm thử Auto Scaling (1h): Trigger scaling, verify | ✅ ASG sẵn sàng<br>✅ Policies configured<br>✅ Scaling tested |
| **6** | **T7** | **2h** | • Kiểm thử Load Balancer (1h): Test traffic distribution<br>• Kiểm thử Auto Scaling (1h): Verify scaling behavior | ✅ LB tested<br>✅ AS tested |
| **7** | **CN** | **2h** | • Tổng kết tuần 2 (1h): Review checklist, document learnings<br>• Chuẩn bị tuần 3 (1h): Đọc tuần 3 plan, chuẩn bị resources | ✅ Tuần 2 hoàn thành<br>✅ Tuần 3 sẵn sàng |

---

## 🎓 AWS Services học

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **RDS** | Cơ sở dữ liệu quan hệ | ✅ MySQL instance |
| **Load Balancer** | Cân bằng tải | ✅ ALB + Target Groups |
| **Auto Scaling** | Tự động mở rộng | ✅ Scaling Groups |
| **CloudWatch** | Giám sát | ✅ Metrics + Dashboard |
| **EC2** | Máy chủ ảo | ✅ Web server |

---

## 💡 Bài học chính

1. **RDS vs DynamoDB**
   - RDS: Relational, cần quản lý, chi phí cao
   - DynamoDB: NoSQL, auto-scaling, pay-per-request
   - Lexi chọn: DynamoDB (đúng)

2. **Load Balancer & Auto Scaling**
   - Phân tán traffic
   - Tự động mở rộng
   - Lexi: API Gateway (tự động scaling)

3. **CloudWatch Metrics & Dashboards**
   - Giám sát thực tế
   - Cảnh báo tự động
   - Lexi: CloudWatch logs + metrics

4. **AWS Well-Architected Framework**
   - Reliability: Multi-AZ, Auto Scaling
   - Performance: Load Balancer, Caching
   - Cost: RDS vs DynamoDB trade-off

---

## ✅ Kết quả đạt được

✅ **Hạ tầng lưu trữ dữ liệu**
- RDS MySQL instance hoạt động
- Backup configuration
- Database sẵn sàng

✅ **Load Balancing & High Availability**
- Application Load Balancer
- Target Groups cấu hình
- Traffic phân tán

✅ **Auto Scaling**
- Auto Scaling Groups
- Scaling Policies (CPU-based)
- Tự động mở rộng

✅ **Monitoring & Observability**
- CloudWatch Metrics
- Custom Dashboards
- Alerts cấu hình

✅ **Ý tưởng Lexi**
- Từ AWS Community Day
- Khái niệm AI-powered learning
- Kiến trúc ban đầu

---

## 🎤 Sự kiện AWS

**AWS First Cloud AI Journey Community Day 2026**
- Ngày: Tuần 2 (Thứ 4)
- Nội dung: AI/ML trên AWS
- Bài học: Ý tưởng Lexi được hình thành
- Kết quả: Motivation + Direction

---

## 🔗 Liên hệ với Lexi

Tuần 2 → Lưu trữ dữ liệu + Giám sát
         ↓
Lexi cần:
- DynamoDB (thay RDS) - NoSQL, auto-scaling
- CloudWatch (Monitoring) - Logs + Metrics
- Load Balancer (API Gateway) - Auto scaling
- Well-Architected (Design) - 6 Trụ cột

**Kết quả:** Lexi có kiến trúc lưu trữ & monitoring tốt

---

## 📊 Thống kê tuần 2

| Tiêu chí | Giá trị |
|----------|--------|
| Tổng thời gian | 32 giờ |
| Số ngày làm việc | 7 ngày |
| Số AWS services | 5 services |
| Số hoạt động | 20+ hoạt động |
| Khả thi | ✅ 95% |

---

**Kế hoạch được cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Sẵn sàng thực hiện
