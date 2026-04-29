## Week 5: Infrastructure as Code & Backend Sandbox

**Date:** 06/04/2026 - 12/04/2026  
**Total Time:** 32 hours (4.5 working days)

### Week 5 Objectives:

* **Analyze Architecture:** Analyze lexi-be structure, identify components
* **Design SAM Template:** Design Lambda functions, DynamoDB tables, API Gateway
* **Deploy Backend:** Deploy SAM template, create DynamoDB tables
* **Configure DynamoDB:** Create indexes, configure TTL
* **Sync Frontend:** Update environment variables, API URL
* **Estimate Costs:** Estimate production costs, configure budget alerts
* **Testing:** End-to-end testing, performance testing

### Work Content:

| Day | Task | Start Date | End Date | Status | References |
| --- | --- | --- | --- | --- | --- |
| **Monday** | **Analyze Architecture & Design SAM** (6h) <br> - Analyze lexi-be: Review code structure, identify components <br> - Design SAM template: Plan Lambda functions, DynamoDB tables, API Gateway <br> - Write SAM template: Create template.yaml with resources | 06/04/2026 | 06/04/2026 | ✅ Completed | [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/)<br>[SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html) |
| **Tuesday** | **Deploy SAM & Create DynamoDB** (4h) <br> - Deploy SAM template: Deploy using SAM CLI <br> - Create DynamoDB tables: Vocabulary, Flashcard, Conversation tables <br> - Verify deployment: Check resources created | 07/04/2026 | 07/04/2026 | ✅ Completed | [AWS SAM Deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-deploying.html)<br>[DynamoDB](https://docs.aws.amazon.com/dynamodb/) |
| **Wednesday** | **Configure DynamoDB & Sync Frontend** (5h) <br> - Configure DynamoDB indexes: Global Secondary Indexes, Local Secondary Indexes <br> - Configure DynamoDB TTL: Set TTL for temporary data <br> - Sync frontend environment: Update API URL, Cognito config <br> - Test API connectivity: Test API endpoints | 08/04/2026 | 08/04/2026 | ✅ Completed | [DynamoDB Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html)<br>[DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) |
| **Thursday** | **Estimate Costs & Configure Budget** (5h) <br> - Estimate costs: Use AWS Pricing Calculator <br> - Analyze costs per service: Lambda, DynamoDB, Bedrock, Transcribe, Polly <br> - Configure AWS Budgets alerts: Set budget threshold, alerts | 09/04/2026 | 09/04/2026 | ✅ Completed | [AWS Pricing Calculator](https://calculator.aws/)<br>[AWS Budgets](https://docs.aws.amazon.com/awsbudgets/) |
| **Friday** | **Test Sandbox** (5h) <br> - End-to-end testing: Test all API endpoints <br> - Performance testing: Measure response times, throughput <br> - Optimization: Identify bottlenecks, optimize | 10/04/2026 | 10/04/2026 | ✅ Completed | [API Testing](https://docs.aws.amazon.com/apigateway/)<br>[Performance Testing](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| **Saturday** | **Testing & Documentation** (2h) <br> - Final verification: Verify all components working <br> - Document sandbox setup: Create setup guide <br> - Document configuration | 11/04/2026 | 11/04/2026 | ✅ Completed | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Sunday** | **Summary & Week 6 Preparation** (2h) <br> - Review Week 5 checklist <br> - Document learnings <br> - Prepare resources for Week 6 <br> - Update documentation | 12/04/2026 | 12/04/2026 | ✅ Completed | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services Learned:

| Service | Purpose | Result |
|---------|---------|--------|
| **AWS SAM** | Infrastructure as Code | ✅ Template |
| **Lambda** | Serverless compute | ✅ Functions |
| **Cognito** | Authentication | ✅ User Pool |
| **DynamoDB** | NoSQL database | ✅ Tables |
| **S3** | Object storage | ✅ Buckets |
| **API Gateway** | API management | ✅ Endpoints |
| **AWS Budgets** | Cost alerts | ✅ Configured |

### Results:

* **Backend Sandbox:**
  * ✅ SAM template created
  * ✅ Lambda functions deployed
  * ✅ DynamoDB tables created (Vocabulary, Flashcard, Conversation)
  * ✅ API Gateway endpoints configured

* **Frontend-Backend Integration:**
  * ✅ Environment variables configured
  * ✅ API connectivity tested
  * ✅ Authentication flow working
  * ✅ Frontend outputs finalized

* **Cost Management:**
  * ✅ Costs estimated: ~$462/month (production)
  * ✅ Sandbox: ~$50/month
  * ✅ Budget alerts configured
  * ✅ Cost breakdown analyzed

* **Infrastructure as Code:**
  * ✅ SAM template version controlled
  * ✅ Reproducible deployment
  * ✅ Easy to scale
  * ✅ Deployment automated

### Lessons Learned:

* **Lesson 1: AWS SAM** - Serverless Application Model automates deployment. Version control, reproducible deployment. Solution: Use SAM template.yaml for Lexi. Result: Infrastructure as Code, easy to manage.

* **Lesson 2: Cost Estimation** - Estimate costs before deployment. Early budget alerts. Analyze costs per service. Solution: Use AWS Pricing Calculator, configure budget alerts. Result: Costs controlled.

* **Lesson 3: Sandbox vs Production** - Sandbox: Development & testing (~$50/month). Production: Real (~$462/month). Large cost difference. Solution: Optimize before production. Result: Optimized costs.

* **Lesson 4: DynamoDB Design** - Partition keys, sort keys, Global Secondary Indexes, TTL. Good design helps performance. Solution: Design DynamoDB schema carefully. Result: Good performance, low cost.

* **Lesson 5: Frontend-Backend Contract** - Finalize backend outputs early. Frontend depends directly on outputs. Solution: Define API contract clearly. Result: Efficient parallel development.

### Week 6 Plan:

* **Frontend Initialization:** Initialize Lexi frontend with Next.js App Router
* **Route Structure:** Separate public, authenticated, protected routes
* **Backend Integration:** Connect frontend with backend outputs
* **Authentication Flow:** Test initial access flow
* **UI Components:** Build basic UI components
* **Testing:** Test frontend-backend integration

---

## 📊 Week 5 Statistics:

| Criteria | Value |
|----------|-------|
| **Total Time** | 32 hours |
| **Working Days** | 7 days |
| **AWS Services** | 7 services |
| **Activities** | 15+ activities |
| **Feasibility** | ✅ 85% |

---

**Updated:** 29/04/2026  
**Status:** ✅ Completed
