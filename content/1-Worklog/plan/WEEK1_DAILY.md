# 📅 TUẦN 1: Khởi động & Nền tảng AWS - Chi tiết theo ngày

**Ngày:** 09/03/2026 - 15/03/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

---

## 📋 Lịch trình chi tiết (7 ngày)

| Ngày | Thứ | Thời gian | Công việc | Kết quả |
|------|-----|----------|----------|--------|
| **1** | **T2** | **6h** | • Chuẩn bị cá nhân (2h): Cập nhật WhatsApp, LinkedIn, tạo hồ sơ chuyên nghiệp<br>• Tạo nhóm Zalo (1h): Mời 5 thành viên, xác định vai trò<br>• Fork GitHub repos (1h): Fork lexi-fe, lexi-be<br>• Cấu hình Git (1h): Setup credentials, SSH keys<br>• Tạo AWS account (1h): Đăng ký, xác minh email | ✅ Hồ sơ hoàn chỉnh<br>✅ Nhóm hoạt động<br>✅ Repos sẵn sàng<br>✅ AWS account |
| **2** | **T3** | **4h** | • Kích hoạt AWS Free Tier (1h): Đăng nhập, kích hoạt $200 credit<br>• Cấu hình AWS Budgets (1h): Thiết lập ngưỡng $50/tháng, alerts<br>• Tạo IAM user (1h): Tạo user, enable MFA<br>• Học AWS Well-Architected (1h): Đọc 6 Trụ cột | ✅ $200 credit<br>✅ Budgets alerts<br>✅ IAM user + MFA<br>✅ Hiểu kiến trúc |
| **3** | **T4** | **5h** | • Tạo VPC (2h): Tạo VPC, CIDR block 10.0.0.0/16<br>• Tạo subnets (1h): Public subnet (10.0.1.0/24), Private subnet (10.0.2.0/24)<br>• Cấu hình Route Tables (1h): Public route table, Internet Gateway<br>• Cấu hình Security Groups (1h): Inbound/Outbound rules | ✅ VPC sẵn sàng<br>✅ 2 subnets<br>✅ Route tables<br>✅ Security groups |
| **4** | **T5** | **5h** | • Tạo EC2 instance (2h): t2.micro, Ubuntu 22.04, public subnet<br>• Cấu hình IAM roles (1h): Tạo role cho EC2, attach policies<br>• Cấu hình S3 bucket (1h): Tạo bucket, enable versioning<br>• Cấu hình bucket policies (1h): Public read, private write | ✅ EC2 hoạt động<br>✅ IAM roles<br>✅ S3 bucket<br>✅ Policies |
| **5** | **T6** | **5h** | • Tạo AWS Backup plan (1h): Daily backup, 7 days retention<br>• Cấu hình backup vault (1h): Encryption, access control<br>• Tạo CloudWatch dashboard (2h): EC2 metrics, S3 metrics, VPC metrics<br>• Cấu hình alarms (1h): CPU > 80%, Disk > 90% | ✅ Backup plan<br>✅ Backup vault<br>✅ Dashboard<br>✅ Alarms |
| **6** | **T7** | **2h** | • Kiểm thử VPC connectivity (1h): Ping EC2, SSH access<br>• Kiểm thử S3 access (1h): Upload/download files | ✅ VPC tested<br>✅ S3 tested |
| **7** | **CN** | **2h** | • Tổng kết tuần 1 (1h): Review checklist, document issues<br>• Chuẩn bị tuần 2 (1h): Đọc tuần 2 plan, chuẩn bị resources | ✅ Tuần 1 hoàn thành<br>✅ Tuần 2 sẵn sàng |

---

## 🎓 AWS Services học

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **IAM** | Quản lý quyền truy cập | ✅ User + MFA |
| **VPC** | Mạng riên ảo | ✅ VPC + 2 subnets |
| **EC2** | Máy chủ ảo | ✅ Instance hoạt động |
| **S3** | Lưu trữ đối tượng | ✅ Bucket + versioning |
| **AWS Backup** | Sao lưu dữ liệu | ✅ Backup plan |
| **AWS Budgets** | Quản lý chi phí | ✅ Alerts cấu hình |
| **CloudWatch** | Giám sát | ✅ Dashboard + alarms |

---

## 💡 Bài học chính

1. **AWS Budgets từ ngày đầu**
   - Thiết lập ngưỡng cảnh báo ngay
   - Tránh chi phí bất ngờ
   - Lexi: Ước tính chi phí production trước

2. **IAM & MFA là bắt buộc**
   - Không bao giờ dùng root account
   - Luôn bật MFA
   - Lexi: Cognito + IAM roles

3. **3 lớp bảo mật**
   - VPC (Network isolation)
   - Security Groups (Stateful firewall)
   - Network ACLs (Stateless firewall)
   - Lexi: API Gateway + WAF + Cognito

4. **AWS Well-Architected Framework**
   - 6 Trụ cột: Operational Excellence, Security, Reliability, Performance, Cost, Sustainability
   - Áp dụng vào Lexi từ ngày đầu

---

## ✅ Kết quả đạt được

✅ **Nền tảng AWS hoàn chỉnh**
- Tài khoản AWS hoạt động
- VPC + Networking cấu hình
- Budgets monitoring

✅ **Nhóm hoạt động hiệu quả**
- 5 thành viên, vai trò rõ ràng
- Giao tiếp qua Zalo
- GitHub repositories sẵn sàng

✅ **Hiểu biết AWS cơ bản**
- 3 lớp bảo mật: VPC, Security Groups, Network ACLs
- Nguyên tắc Least Privilege
- Quản lý chi phí từ ngày đầu

---

## 🔗 Liên hệ với Lexi

Tuần 1 → Nền tảng hạ tầng AWS
         ↓
Lexi cần:
- VPC (Isolated network)
- S3 (Learning resources)
- Route 53 (Domain routing)
- IAM (Role-based access)
- AWS Budgets (Cost control)

**Kết quả:** Lexi có nền tảng AWS vững chắc từ ngày đầu

---

## 📊 Thống kê tuần 1

| Tiêu chí | Giá trị |
|----------|--------|
| Tổng thời gian | 32 giờ |
| Số ngày làm việc | 7 ngày |
| Số AWS services | 7 services |
| Số hoạt động | 20+ hoạt động |
| Khả thi | ✅ 95% |

---

**Kế hoạch được cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Sẵn sàng thực hiện
