## Week 3: Security & Authentication

**Date:** 23/03/2026 - 29/03/2026  
**Total Time:** 32 hours (4.5 working days)

### Week 3 Objectives:

* **Deploy Serverless:** Update Lambda runtime, deploy FSx file system
* **Security Foundation:** Activate Security Hub, configure AWS Config
* **Data Encryption:** Create KMS customer-managed keys, configure key rotation
* **User Authentication:** Configure Cognito User Pool, enable MFA
* **Automation:** Write Lambda functions for tag scanning, EC2 on/off automation
* **Security Audit:** Achieve 85% security score, identify improvement areas
* **Draft Proposal:** Continue drafting Lexi project proposal

### Work Content:

| Day | Task | Start Date | End Date | Status | References |
| --- | --- | --- | --- | --- | --- |
| **Monday** | **Deploy FSx & Update Lambda** (6h) <br> - Deploy Amazon FSx: Create file system, configure throughput <br> - Fix Lambda runtime: Update nodejs12.x → nodejs20.x <br> - Test Lambda functions: Verify runtime update <br> - Import VM as AMI: Import Ubuntu 22.04 LTS, create custom AMI <br> - Verify AMI: Test AMI launch | 23/03/2026 | 23/03/2026 | ✅ Completed | [Amazon FSx](https://docs.aws.amazon.com/fsx/)<br>[Lambda Runtime](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) |
| **Tuesday** | **Activate Security Hub & AWS Config** (4h) <br> - Activate AWS Security Hub: Enable Security Hub, select standards <br> - Configure Security Hub checks: Enable AWS Foundational Security Best Practices <br> - Review findings: Analyze security findings <br> - Create remediation plan: Plan fixes for findings | 24/03/2026 | 24/03/2026 | ✅ Completed | [AWS Security Hub](https://docs.aws.amazon.com/securityhub/)<br>[AWS Config](https://docs.aws.amazon.com/config/) |
| **Wednesday** | **Configure KMS Encryption** (5h) <br> - Create KMS customer-managed keys: Create key, set key policy <br> - Configure KMS key rotation: Enable automatic key rotation <br> - Encrypt S3 bucket: Enable default encryption with KMS <br> - Encrypt RDS: Enable encryption at rest | 25/03/2026 | 25/03/2026 | ✅ Completed | [AWS KMS](https://docs.aws.amazon.com/kms/)<br>[KMS Key Rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) |
| **Thursday** | **Write Lambda Automation** (5h) <br> - Write Lambda - Tag scanning: Function to scan tags, identify untagged resources <br> - Write Lambda - EC2 on/off: Function to turn on/off EC2 based on schedule <br> - Test Lambda functions: Verify automation works | 26/03/2026 | 26/03/2026 | ✅ Completed | [AWS Lambda](https://docs.aws.amazon.com/lambda/)<br>[Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| **Friday** | **Configure Cognito Authentication** (5h) <br> - Configure Cognito User Pool: Create user pool, configure policies <br> - Configure Cognito MFA: Enable MFA, configure MFA settings <br> - Configure password policies: Set password requirements <br> - Create test user: Create test user, verify signup/login | 27/03/2026 | 27/03/2026 | ✅ Completed | [Amazon Cognito](https://docs.aws.amazon.com/cognito/)<br>[Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pools.html) |
| **Saturday** | **Testing & Documentation** (2h) <br> - Test Security Hub: Verify security score, review findings <br> - Test Lambda + Cognito: Test automation and authentication <br> - Document security configuration | 28/03/2026 | 28/03/2026 | ✅ Completed | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Sunday** | **Summary & Week 4 Preparation** (2h) <br> - Review Week 3 checklist <br> - Document security improvements <br> - Prepare resources for Week 4 <br> - Update documentation | 29/03/2026 | 29/03/2026 | ✅ Completed | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services Learned:

| Service | Purpose | Result |
|---------|---------|--------|
| **Lambda** | Serverless compute | ✅ Functions |
| **Security Hub** | Security monitoring | ✅ 85% score |
| **AWS Config** | Compliance tracking | ✅ Enabled |
| **KMS** | Encryption | ✅ Keys created |
| **Cognito** | Authentication | ✅ User Pool |
| **IAM** | Access control | ✅ Policies |
| **FSx** | File system | ✅ Configured |

### Results:

* **Serverless Foundation:**
  * ✅ Lambda runtime updated (nodejs12.x → nodejs20.x)
  * ✅ FSx file system deployed
  * ✅ Custom AMI created (Ubuntu 22.04 LTS)

* **Security Hardening:**
  * ✅ Security Hub activated
  * ✅ AWS Config configured
  * ✅ Security score achieved 85%
  * ✅ Compliance checks enabled

* **Encryption & Key Management:**
  * ✅ KMS customer-managed keys created
  * ✅ Key rotation configured
  * ✅ S3 bucket encrypted with KMS
  * ✅ RDS encrypted at rest

* **Automation:**
  * ✅ Lambda function - Tag scanning
  * ✅ Lambda function - EC2 on/off automation
  * ✅ Automation tested successfully

* **Authentication:**
  * ✅ Cognito User Pool created
  * ✅ MFA enabled
  * ✅ Password policies configured
  * ✅ Test user created and verified

### Lessons Learned:

* **Lesson 1: Lambda Runtime Updates** - Always update Lambda runtime to avoid deprecated versions. Use latest stable version (nodejs20.x, Python 3.12). Solution: Check runtime support schedule, update before deprecation. Result: Lambda functions run stably, avoid compatibility issues.

* **Lesson 2: Security Hub & Compliance** - Security Hub reflects true security status. 85% security score is good, but needs continuous improvement. Solution: Apply Least Privilege continuously, not just default settings. Result: AWS system has good security.

* **Lesson 3: KMS Encryption** - Encrypt sensitive data with KMS customer-managed keys. Enable automatic key rotation. Solution: Use KMS for S3, RDS, DynamoDB. Result: Data protected with encryption.

* **Lesson 4: Cognito Authentication** - User Pool management, MFA security, password policies. Solution: Configure mandatory MFA, strong password requirements. Result: Safe user authentication.

* **Lesson 5: IAM Permission Boundaries** - Limit permissions with permission boundaries. Apply Least Privilege principle. Solution: Create IAM roles with minimum permissions, use permission boundaries. Result: Reduced security risk.

### Week 4 Plan:

* **Web Security:** Learn AWS WAF, CloudFront, Route 53
* **AI/ML:** Explore Amazon Bedrock, SageMaker
* **Draft Proposal:** Continue drafting Lexi project proposal
* **Prepare Knowledge:** Security and networking for Lexi

---

## 📊 Week 3 Statistics:

| Criteria | Value |
|----------|-------|
| **Total Time** | 32 hours |
| **Working Days** | 7 days |
| **AWS Services** | 7 services |
| **Activities** | 20+ activities |
| **Feasibility** | ✅ 90% |

---

**Updated:** 29/04/2026  
**Status:** ✅ Completed
