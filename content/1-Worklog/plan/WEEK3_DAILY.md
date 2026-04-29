# 📅 TUẦN 3: Bảo mật & Xác thực - Chi tiết theo ngày

**Ngày:** 23/03/2026 - 29/03/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

---

## 📋 Lịch trình chi tiết (7 ngày)

| Ngày | Thứ | Thời gian | Công việc | Kết quả |
|------|-----|----------|----------|--------|
| **1** | **T2** | **6h** | • Triển khai Amazon FSx (1h): Create file system, configure throughput<br>• Sửa lỗi Lambda runtime (1h): Update nodejs12.x → nodejs20.x<br>• Test Lambda functions (1h): Verify runtime update<br>• Nhập VM làm AMI (2h): Import Ubuntu 22.04 LTS, create custom AMI<br>• Verify AMI (1h): Test AMI launch | ✅ FSx sẵn sàng<br>✅ Lambda updated<br>✅ AMI created |
| **2** | **T3** | **4h** | • Kích hoạt AWS Security Hub (1h): Enable Security Hub, select standards<br>• Cấu hình Security Hub checks (1h): Enable AWS Foundational Security Best Practices<br>• Review findings (1h): Analyze security findings<br>• Tạo remediation plan (1h): Plan fixes for findings | ✅ Security Hub enabled<br>✅ Checks configured<br>✅ Findings reviewed |
| **3** | **T4** | **5h** | • Tạo KMS customer-managed keys (2h): Create key, set key policy<br>• Cấu hình KMS key rotation (1h): Enable automatic key rotation<br>• Encrypt S3 bucket (1h): Enable default encryption with KMS<br>• Encrypt RDS (1h): Enable encryption at rest | ✅ KMS keys created<br>✅ Key rotation enabled<br>✅ Encryption enabled |
| **4** | **T5** | **5h** | • Viết Lambda automation - Tag rà soát (2h): Function to scan tags, identify untagged resources<br>• Viết Lambda automation - EC2 Bật/Tắt (2h): Function to turn on/off EC2 based on schedule<br>• Test Lambda functions (1h): Verify automation works | ✅ Lambda functions ready<br>✅ Automation tested |
| **5** | **T6** | **5h** | • Cấu hình Cognito User Pool (2h): Create user pool, configure policies<br>• Cấu hình Cognito MFA (1h): Enable MFA, configure MFA settings<br>• Cấu hình password policies (1h): Set password requirements<br>• Tạo test user (1h): Create test user, verify signup/login | ✅ User Pool created<br>✅ MFA enabled<br>✅ Policies configured |
| **6** | **T7** | **2h** | • Kiểm thử Security Hub (1h): Verify security score, review findings<br>• Kiểm thử Lambda + Cognito (1h): Test automation and authentication | ✅ Security Hub tested<br>✅ Lambda + Cognito tested |
| **7** | **CN** | **2h** | • Tổng kết tuần 3 (1h): Review checklist, document security improvements<br>• Chuẩn bị tuần 4 (1h): Đọc tuần 4 plan, chuẩn bị resources | ✅ Tuần 3 hoàn thành<br>✅ Tuần 4 sẵn sàng |

---

## 🎓 AWS Services học

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **Lambda** | Serverless compute | ✅ Functions |
| **Security Hub** | Security monitoring | ✅ 85% score |
| **AWS Config** | Compliance tracking | ✅ Enabled |
| **KMS** | Encryption | ✅ Keys created |
| **Cognito** | Authentication | ✅ User Pool |
| **IAM** | Access control | ✅ Policies |
| **FSx** | File system | ✅ Configured |

---

## 💡 Bài học chính

1. **Lambda Runtime Updates**
   - Luôn cập nhật runtime
   - Tránh deprecated versions
   - Lexi: Python 3.12 (latest)

2. **Security Hub & Compliance**
   - Đạt 85% security score
   - Tự động kiểm tra compliance
   - Lexi: Security Hub enabled

3. **KMS Encryption**
   - Mã hóa dữ liệu nhạy cảm
   - Customer-managed keys
   - Key rotation
   - Lexi: KMS for DynamoDB, S3

4. **IAM Permission Boundaries**
   - Giới hạn quyền hạn
   - Least privilege principle
   - Lexi: Lambda execution role

5. **Cognito Authentication**
   - User Pool management
   - MFA security
   - Password policies
   - Lexi: User authentication

---

## ✅ Kết quả đạt được

✅ **Serverless Foundation**
- Lambda functions hoạt động
- Runtime updated
- Automation scripts

✅ **Security Hardening**
- Security Hub: 85% score
- KMS encryption enabled
- Cognito User Pool
- IAM policies configured

✅ **Compliance & Monitoring**
- AWS Config enabled
- Security checks active
- Compliance tracking

✅ **Automation**
- Lambda functions tự động
- Tag rà soát
- EC2 Bật/Tắt

---

## 🔐 Security Achievements

✅ **Security Hub Score: 85%**
- Passed: 85 checks
- Failed: 15 checks
- Improvement areas identified

✅ **Encryption by Default**
- S3 encrypted with KMS
- RDS encrypted with KMS
- DynamoDB encrypted with KMS

✅ **Authentication**
- Cognito User Pool
- MFA enabled
- Password policies

✅ **Access Control**
- IAM roles configured
- Permission boundaries
- Least privilege

---

## 🔗 Liên hệ với Lexi

Tuần 3 → Bảo mật + Xác thực + Automation
         ↓
Lexi cần:
- Lambda (Serverless logic)
- Cognito (Authentication)
- KMS (Encryption)
- Security Hub (Compliance)
- IAM (Access control)

**Kết quả:** Lexi có nền tảng bảo mật vững chắc

---

## 📊 Thống kê tuần 3

| Tiêu chí | Giá trị |
|----------|--------|
| Tổng thời gian | 32 giờ |
| Số ngày làm việc | 7 ngày |
| Số AWS services | 7 services |
| Số hoạt động | 20+ hoạt động |
| Khả thi | ✅ 90% |

---

**Kế hoạch được cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Sẵn sàng thực hiện
