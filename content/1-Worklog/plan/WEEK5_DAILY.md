# 📅 TUẦN 5: Infrastructure as Code & Backend Sandbox - Chi tiết theo ngày

**Ngày:** 06/04/2026 - 12/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

---

## 📋 Lịch trình chi tiết (7 ngày)

| Ngày | Thứ | Thời gian | Công việc | Kết quả |
|------|-----|----------|----------|--------|
| **1** | **T2** | **6h** | • Phân tích lexi-be architecture (2h): Review code structure, identify components<br>• Thiết kế SAM template (2h): Plan Lambda functions, DynamoDB tables, API Gateway<br>• Viết SAM template (2h): Create template.yaml with resources | ✅ Architecture analyzed<br>✅ SAM template designed<br>✅ Template written |
| **2** | **T3** | **4h** | • Triển khai SAM template (1h): Deploy using SAM CLI<br>• Tạo DynamoDB tables (2h): Vocabulary, Flashcard, Conversation tables<br>• Verify deployment (1h): Check resources created | ✅ SAM deployed<br>✅ DynamoDB tables created |
| **3** | **T4** | **5h** | • Cấu hình DynamoDB indexes (2h): Global Secondary Indexes, Local Secondary Indexes<br>• Cấu hình DynamoDB TTL (1h): Set TTL for temporary data<br>• Đồng bộ frontend environment (1h): Update API URL, Cognito config<br>• Kiểm thử API connectivity (1h): Test API endpoints | ✅ Indexes configured<br>✅ TTL enabled<br>✅ Frontend synced<br>✅ API tested |
| **4** | **T5** | **5h** | • Ước tính chi phí (2h): Use AWS Pricing Calculator<br>• Phân tích chi phí từng service (2h): Lambda, DynamoDB, Bedrock, Transcribe, Polly<br>• Cấu hình AWS Budgets alerts (1h): Set budget threshold, alerts | ✅ Cost estimated<br>✅ Cost breakdown<br>✅ Budget alerts |
| **5** | **T6** | **5h** | • Kiểm thử sandbox end-to-end (2h): Test all API endpoints<br>• Performance testing (2h): Measure response times, throughput<br>• Optimization (1h): Identify bottlenecks, optimize | ✅ Sandbox verified<br>✅ Performance tested<br>✅ Optimized |
| **6** | **T7** | **2h** | • Final verification (1h): Verify all components working<br>• Document sandbox setup (1h): Create setup guide | ✅ Verified<br>✅ Documented |
| **7** | **CN** | **2h** | • Tổng kết tuần 5 (1h): Review checklist, document learnings<br>• Chuẩn bị tuần 6 (1h): Đọc tuần 6 plan, chuẩn bị resources | ✅ Tuần 5 hoàn thành<br>✅ Tuần 6 sẵn sàng |

---

## 🎓 AWS Services học

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **AWS SAM** | Infrastructure as Code | ✅ Template |
| **Lambda** | Serverless compute | ✅ Functions |
| **Cognito** | Authentication | ✅ User Pool |
| **DynamoDB** | NoSQL database | ✅ Tables |
| **S3** | Object storage | ✅ Buckets |
| **API Gateway** | API management | ✅ Endpoints |
| **AWS Budgets** | Cost alerts | ✅ Configured |

---

## 💡 Bài học chính

1. **AWS SAM**
   - Serverless Application Model
   - Tự động hóa triển khai
   - Version control
   - Lexi: SAM template.yaml

2. **Cost Estimation**
   - Ước tính chi phí trước
   - Cảnh báo ngân sách
   - Phân tích chi phí
   - Lexi: ~$462/tháng (production)

3. **Sandbox vs Production**
   - Sandbox: Phát triển & kiểm thử
   - Production: Thực tế
   - Khác biệt chi phí
   - Lexi: Sandbox $50, Production $462

4. **DynamoDB Design**
   - Partition keys
   - Sort keys
   - Global Secondary Indexes
   - TTL for data expiration

---

## ✅ Kết quả đạt được

✅ **Backend Sandbox**
- SAM template created
- Lambda functions deployed
- DynamoDB tables created
- API Gateway endpoints

✅ **Frontend-Backend Integration**
- Environment variables configured
- API connectivity tested
- Authentication flow working

✅ **Cost Management**
- Cost estimate: ~$462/month (production)
- Sandbox: ~$50/month
- Budget alerts configured

✅ **Infrastructure as Code**
- SAM template version controlled
- Reproducible deployment
- Easy to scale

---

## 💰 Cost Breakdown (Production)

| Service | Chi phí/tháng | Ghi chú |
|---------|-------------|--------|
| Lambda | $180 | 1M requests, 512MB |
| DynamoDB | $140 | On-demand, 100GB storage |
| Bedrock | $50 | 1M tokens/tháng |
| Transcribe | $30 | 100 hours/tháng |
| Polly | $32 | 1M characters/tháng |
| Others | $40 | API Gateway, S3, etc. |
| **TỔNG** | **$462** | **Production** |

**Sandbox:** ~$50/tháng (development)

---

## 📋 SAM Template Structure

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  # Lambda Functions
  TutorAgentFunction:
    Type: AWS::Serverless::Function
    
  RolePlayAgentFunction:
    Type: AWS::Serverless::Function
    
  AnalystAgentFunction:
    Type: AWS::Serverless::Function
  
  # DynamoDB Tables
  VocabularyTable:
    Type: AWS::DynamoDB::Table
    
  FlashcardTable:
    Type: AWS::DynamoDB::Table
    
  ConversationTable:
    Type: AWS::DynamoDB::Table
  
  # API Gateway
  LexiAPI:
    Type: AWS::Serverless::Api
```

---

## 🔗 Liên hệ với Lexi

Tuần 5 → Backend Serverless (SAM)
         ↓
Lexi cần:
- Lambda + DynamoDB + API Gateway (hoàn chỉnh)
- Cognito (Authentication)
- S3 (Storage)
- Cost monitoring

**Kết quả:** Lexi backend sandbox sẵn sàng

---

## 📊 Thống kê tuần 5

| Tiêu chí | Giá trị |
|----------|--------|
| Tổng thời gian | 32 giờ |
| Số ngày làm việc | 7 ngày |
| Số AWS services | 7 services |
| Số hoạt động | 15+ hoạt động |
| Khả thi | ✅ 85% |

---

**Kế hoạch được cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Sẵn sàng thực hiện
