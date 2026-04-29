## Tuần 1: Khởi động & Nền tảng AWS

**Ngày:** 09/03/2026 - 15/03/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 1:

* **Chuẩn bị cá nhân:** Cập nhật WhatsApp, LinkedIn, tạo hồ sơ chuyên nghiệp
* **Thiết lập nhóm:** Tạo nhóm Zalo, xác định vai trò 5 thành viên, giao tiếp hiệu quả
* **Cấu hình GitHub:** Fork lexi-fe, lexi-be, cấu hình Git credentials và SSH keys
* **Thiết lập AWS:** Tạo tài khoản AWS, kích hoạt Free Tier $200, cấu hình IAM user với MFA
* **Quản lý chi phí:** Cấu hình AWS Budgets với ngưỡng $50/tháng, thiết lập alerts
* **Xây dựng nền tảng hạ tầng:** Tạo VPC, subnets, route tables, security groups
* **Giám sát & Sao lưu:** Tạo CloudWatch dashboard, AWS Backup plan, cấu hình alarms

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Chuẩn bị cá nhân & Thiết lập GitHub** (6h) <br> - Cập nhật WhatsApp: tên, ảnh đại diện, chức danh <br> - Tạo hồ sơ LinkedIn chuyên nghiệp <br> - Fork lexi-fe, lexi-be repositories <br> - Cấu hình Git credentials, SSH keys <br> - Tạo tài khoản AWS, kích hoạt Free Tier $200 | 09/03/2026 | 09/03/2026 | ✅ Hoàn thành | [AWS Free Tier](https://aws.amazon.com/free/)<br>[GitHub Forking](https://docs.github.com/en/get-started/quickstart/fork-a-repo) |
| **Thứ 3** | **Cấu hình AWS & Budgets** (4h) <br> - Kích hoạt AWS Free Tier $200 credit <br> - Cấu hình AWS Budgets: ngưỡng $50/tháng <br> - Tạo IAM user, enable MFA <br> - Tạo nhóm Zalo, mời 5 thành viên <br> - Học AWS Well-Architected Framework (6 Trụ cột) | 10/03/2026 | 10/03/2026 | ✅ Hoàn thành | [AWS Budgets](https://docs.aws.amazon.com/awsbudgets/)<br>[IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| **Thứ 4** | **Tạo VPC & Networking** (5h) <br> - Tạo VPC với CIDR block 10.0.0.0/16 <br> - Tạo Public subnet (10.0.1.0/24) <br> - Tạo Private subnet (10.0.2.0/24) <br> - Cấu hình Route Tables, Internet Gateway <br> - Cấu hình Security Groups (Inbound/Outbound rules) | 11/03/2026 | 11/03/2026 | ✅ Hoàn thành | [Amazon VPC](https://docs.aws.amazon.com/vpc/)<br>[VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html) |
| **Thứ 5** | **Triển khai EC2 & IAM Roles** (5h) <br> - Tạo EC2 instance: t2.micro, Ubuntu 22.04 <br> - Cấu hình IAM roles cho EC2 <br> - Tạo S3 bucket, enable versioning <br> - Cấu hình S3 bucket policies <br> - Kiểm thử EC2 connectivity | 12/03/2026 | 12/03/2026 | ✅ Hoàn thành | [EC2 Instances](https://docs.aws.amazon.com/ec2/)<br>[S3 Buckets](https://docs.aws.amazon.com/s3/) |
| **Thứ 6** | **Cấu hình Backup & Monitoring** (5h) <br> - Tạo AWS Backup plan: Daily backup, 7 days retention <br> - Cấu hình backup vault, encryption <br> - Tạo CloudWatch dashboard <br> - Cấu hình alarms: CPU > 80%, Disk > 90% <br> - Kiểm thử S3 access (upload/download) | 13/03/2026 | 13/03/2026 | ✅ Hoàn thành | [AWS Backup](https://docs.aws.amazon.com/aws-backup/)<br>[CloudWatch](https://docs.aws.amazon.com/cloudwatch/) |
| **Thứ 7** | **Kiểm thử & Tài liệu** (2h) <br> - Kiểm thử VPC connectivity: Ping EC2, SSH access <br> - Kiểm thử S3 access: Upload/download files <br> - Tài liệu hóa cấu hình AWS <br> - Xác định vai trò nhóm (5 thành viên) | 14/03/2026 | 14/03/2026 | ✅ Hoàn thành | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Chủ nhật** | **Tổng kết & Chuẩn bị Tuần 2** (2h) <br> - Review checklist Tuần 1 <br> - Ghi chép issues & lessons learned <br> - Chuẩn bị resources cho Tuần 2 <br> - Cập nhật documentation | 15/03/2026 | 15/03/2026 | ✅ Hoàn thành | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services được học:

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **IAM** | Quản lý quyền truy cập | ✅ User + MFA configured |
| **VPC** | Mạng riêng ảo | ✅ VPC + 2 subnets |
| **EC2** | Máy chủ ảo | ✅ Instance hoạt động |
| **S3** | Lưu trữ đối tượng | ✅ Bucket + versioning |
| **AWS Backup** | Sao lưu dữ liệu | ✅ Backup plan |
| **AWS Budgets** | Quản lý chi phí | ✅ Alerts cấu hình |
| **CloudWatch** | Giám sát | ✅ Dashboard + alarms |

### Kết quả:

* **Chuẩn bị cá nhân & Nhóm:**
  * ✅ Hồ sơ WhatsApp được cập nhật (Tên + Ảnh đại diện)
  * ✅ Hồ sơ LinkedIn được tạo và kết nối với Admin
  * ✅ Nhóm Zalo được tạo với 5 thành viên
  * ✅ Vai trò nhóm được xác định rõ ràng

* **GitHub & AWS Account:**
  * ✅ lexi-fe, lexi-be repositories được fork
  * ✅ Git credentials, SSH keys được cấu hình
  * ✅ Tài khoản AWS được tạo với Free Tier $200
  * ✅ AWS Budgets được cấu hình (ngưỡng $50/tháng)
  * ✅ IAM user được tạo với MFA enabled

* **Hạ tầng AWS - Networking:**
  * ✅ VPC được tạo (CIDR: 10.0.0.0/16)
  * ✅ Public subnet được tạo (10.0.1.0/24)
  * ✅ Private subnet được tạo (10.0.2.0/24)
  * ✅ Route Tables được cấu hình
  * ✅ Internet Gateway được cấu hình
  * ✅ Security Groups được thiết lập (Inbound/Outbound rules)

* **Hạ tầng AWS - Compute & Storage:**
  * ✅ EC2 instance được tạo (t2.micro, Ubuntu 22.04)
  * ✅ IAM roles được cấu hình cho EC2
  * ✅ S3 bucket được tạo với versioning enabled
  * ✅ S3 bucket policies được cấu hình

* **Giám sát & Sao lưu:**
  * ✅ AWS Backup plan được tạo (Daily backup, 7 days retention)
  * ✅ Backup vault được cấu hình với encryption
  * ✅ CloudWatch dashboard được tạo
  * ✅ Alarms được cấu hình (CPU > 80%, Disk > 90%)

* **Kiểm thử & Tài liệu:**
  * ✅ VPC connectivity được kiểm thử (Ping, SSH)
  * ✅ S3 access được kiểm thử (Upload/Download)
  * ✅ Cấu hình AWS được tài liệu hóa

### Bài học:

* **Bài học 1: AWS Budgets từ ngày đầu** - Thiết lập AWS Budgets và Billing Alerts ngay từ lần đầu tiên sử dụng AWS là rất quan trọng. Nếu không giám sát chi phí, các dịch vụ chạy liên tục có thể gây ra chi phí không mong muốn vượt quá gói AWS Free Tier. Giải pháp: Cấu hình ngưỡng cảnh báo $50/tháng, kiểm tra dashboard hàng tuần. Kết quả: Tránh được chi phí bất ngờ, quản lý chi phí hiệu quả.

* **Bài học 2: IAM & MFA là bắt buộc** - Không bao giờ sử dụng root account cho các hoạt động hàng ngày. Luôn bật MFA (Multi-Factor Authentication) cho tất cả tài khoản. Giải pháp: Tạo IAM user với quyền tối thiểu cần thiết (Least Privilege), enable MFA cho tất cả user. Kết quả: Bảo mật tài khoản AWS được tăng cường, giảm rủi ro bị hack.

* **Bài học 3: 3 lớp bảo mật trong AWS Networking** - VPC, Security Groups, và Network ACLs là ba lớp bảo mật quan trọng. VPC cung cấp network isolation, Security Groups là stateful firewall, Network ACLs là stateless firewall. Hiểu rõ cách chúng hoạt động giúp thiết kế hệ thống an toàn hơn. Giải pháp: Tạo VPC riêng, cấu hình Security Groups theo nguyên tắc Least Privilege. Kết quả: Hệ thống AWS có bảo mật tốt từ lớp mạng.

* **Bài học 4: AWS Well-Architected Framework** - 6 Trụ cột (Operational Excellence, Security, Reliability, Performance, Cost, Sustainability) cung cấp hướng dẫn thiết kế hệ thống tốt. Áp dụng từ ngày đầu giúp tránh thiết kế lại sau này. Giải pháp: Tham khảo Well-Architected Framework khi thiết kế từng thành phần. Kết quả: Lexi project có nền tảng kiến trúc vững chắc.

### Kế hoạch Tuần 2:

* **Kế hoạch Tuần 2:**
  * Nâng cao Networking: VPC Peering, Transit Gateway nâng cao, Hybrid DNS
  * Triển khai Database: RDS instance, sao lưu, read replicas
  * Tham gia sự kiện: AWS re:Invent 2025 Recap
  * Phác thảo Proposal: Dự án Lexi dựa trên nền tảng AWS
  * Tìm hiểu IAM & Lambda: AWS Lambda, API Gateway, IAM roles

---

## 📊 Thống kê Tuần 1:

| Tiêu chí | Giá trị |
|----------|--------|
| **Tổng thời gian** | 32 giờ |
| **Số ngày làm việc** | 7 ngày |
| **Số AWS services** | 7 services |
| **Số hoạt động** | 20+ hoạt động |
| **Khả thi** | ✅ 95% |

---

**Cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Hoàn thành
