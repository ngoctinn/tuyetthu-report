## Week 1: Kickoff & AWS Foundation

**Date:** 09/03/2026 - 15/03/2026  
**Total Time:** 32 hours (4.5 working days)

### Week 1 Objectives:

* **Personal Preparation:** Update WhatsApp, LinkedIn, create professional profile
* **Team Setup:** Create Zalo group, define roles for 5 members, effective communication
* **GitHub Configuration:** Fork lexi-fe, lexi-be, configure Git credentials and SSH keys
* **AWS Setup:** Create AWS account, activate Free Tier $200, configure IAM user with MFA
* **Cost Management:** Configure AWS Budgets with $50/month threshold, setup alerts
* **Build Infrastructure Foundation:** Create VPC, subnets, route tables, security groups
* **Monitoring & Backup:** Create CloudWatch dashboard, AWS Backup plan, configure alarms

### Work Content:

| Day | Task | Start Date | End Date | Status | References |
| --- | --- | --- | --- | --- | --- |
| **Monday** | **Personal Preparation & GitHub Setup** (6h) <br> - Update WhatsApp: name, avatar, job title <br> - Create professional LinkedIn profile <br> - Fork lexi-fe, lexi-be repositories <br> - Configure Git credentials, SSH keys <br> - Create AWS account, activate Free Tier $200 | 09/03/2026 | 09/03/2026 | ✅ Completed | [AWS Free Tier](https://aws.amazon.com/free/)<br>[GitHub Forking](https://docs.github.com/en/get-started/quickstart/fork-a-repo) |
| **Tuesday** | **AWS Configuration & Budgets** (4h) <br> - Activate AWS Free Tier $200 credit <br> - Configure AWS Budgets: $50/month threshold <br> - Create IAM user, enable MFA <br> - Create Zalo group, invite 5 members <br> - Learn AWS Well-Architected Framework (6 Pillars) | 10/03/2026 | 10/03/2026 | ✅ Completed | [AWS Budgets](https://docs.aws.amazon.com/awsbudgets/)<br>[IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| **Wednesday** | **Create VPC & Networking** (5h) <br> - Create VPC with CIDR block 10.0.0.0/16 <br> - Create Public subnet (10.0.1.0/24) <br> - Create Private subnet (10.0.2.0/24) <br> - Configure Route Tables, Internet Gateway <br> - Configure Security Groups (Inbound/Outbound rules) | 11/03/2026 | 11/03/2026 | ✅ Completed | [Amazon VPC](https://docs.aws.amazon.com/vpc/)<br>[VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html) |
| **Thursday** | **Deploy EC2 & IAM Roles** (5h) <br> - Create EC2 instance: t2.micro, Ubuntu 22.04 <br> - Configure IAM roles for EC2 <br> - Create S3 bucket, enable versioning <br> - Configure S3 bucket policies <br> - Test EC2 connectivity | 12/03/2026 | 12/03/2026 | ✅ Completed | [EC2 Instances](https://docs.aws.amazon.com/ec2/)<br>[S3 Buckets](https://docs.aws.amazon.com/s3/) |
| **Friday** | **Configure Backup & Monitoring** (5h) <br> - Create AWS Backup plan: Daily backup, 7 days retention <br> - Configure backup vault, encryption <br> - Create CloudWatch dashboard <br> - Configure alarms: CPU > 80%, Disk > 90% <br> - Test S3 access (upload/download) | 13/03/2026 | 13/03/2026 | ✅ Completed | [AWS Backup](https://docs.aws.amazon.com/aws-backup/)<br>[CloudWatch](https://docs.aws.amazon.com/cloudwatch/) |
| **Saturday** | **Testing & Documentation** (2h) <br> - Test VPC connectivity: Ping EC2, SSH access <br> - Test S3 access: Upload/download files <br> - Document AWS configuration <br> - Define team roles (5 members) | 14/03/2026 | 14/03/2026 | ✅ Completed | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Sunday** | **Summary & Week 2 Preparation** (2h) <br> - Review Week 1 checklist <br> - Document issues & lessons learned <br> - Prepare resources for Week 2 <br> - Update documentation | 15/03/2026 | 15/03/2026 | ✅ Completed | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services Learned:

| Service | Purpose | Result |
|---------|---------|--------|
| **IAM** | Access management | ✅ User + MFA configured |
| **VPC** | Virtual private network | ✅ VPC + 2 subnets |
| **EC2** | Virtual servers | ✅ Instance running |
| **S3** | Object storage | ✅ Bucket + versioning |
| **AWS Backup** | Data backup | ✅ Backup plan |
| **AWS Budgets** | Cost management | ✅ Alerts configured |
| **CloudWatch** | Monitoring | ✅ Dashboard + alarms |

### Results:

* **Personal Preparation & Team:**
  * ✅ WhatsApp profile updated (Name + Avatar)
  * ✅ LinkedIn profile created and connected with Admin
  * ✅ Zalo group created with 5 members
  * ✅ Team roles clearly defined

* **GitHub & AWS Account:**
  * ✅ lexi-fe, lexi-be repositories forked
  * ✅ Git credentials, SSH keys configured
  * ✅ AWS account created with Free Tier $200
  * ✅ AWS Budgets configured ($50/month threshold)
  * ✅ IAM user created with MFA enabled

* **AWS Infrastructure - Networking:**
  * ✅ VPC created (CIDR: 10.0.0.0/16)
  * ✅ Public subnet created (10.0.1.0/24)
  * ✅ Private subnet created (10.0.2.0/24)
  * ✅ Route Tables configured
  * ✅ Internet Gateway configured
  * ✅ Security Groups configured (Inbound/Outbound rules)

* **AWS Infrastructure - Compute & Storage:**
  * ✅ EC2 instance created (t2.micro, Ubuntu 22.04)
  * ✅ IAM roles configured for EC2
  * ✅ S3 bucket created with versioning enabled
  * ✅ S3 bucket policies configured

* **Monitoring & Backup:**
  * ✅ AWS Backup plan created (Daily backup, 7 days retention)
  * ✅ Backup vault configured with encryption
  * ✅ CloudWatch dashboard created
  * ✅ Alarms configured (CPU > 80%, Disk > 90%)

* **Testing & Documentation:**
  * ✅ VPC connectivity tested (Ping, SSH)
  * ✅ S3 access tested (Upload/Download)
  * ✅ AWS configuration documented

### Lessons Learned:

* **Lesson 1: AWS Budgets from Day One** - Setting up AWS Budgets and Billing Alerts from the first time using AWS is very important. Without monitoring costs, continuously running services can cause unexpected costs exceeding the AWS Free Tier. Solution: Configure $50/month alert threshold, check dashboard weekly. Result: Avoid unexpected costs, manage costs effectively.

* **Lesson 2: IAM & MFA are Mandatory** - Never use root account for daily operations. Always enable MFA (Multi-Factor Authentication) for all accounts. Solution: Create IAM user with minimum required permissions (Least Privilege), enable MFA for all users. Result: AWS account security enhanced, reduced hacking risk.

* **Lesson 3: 3 Layers of Security in AWS Networking** - VPC, Security Groups, and Network ACLs are three important security layers. VPC provides network isolation, Security Groups are stateful firewall, Network ACLs are stateless firewall. Understanding how they work helps design safer systems. Solution: Create private VPC, configure Security Groups following Least Privilege principle. Result: AWS system has good security from network layer.

* **Lesson 4: AWS Well-Architected Framework** - 6 Pillars (Operational Excellence, Security, Reliability, Performance, Cost, Sustainability) provide guidance for good system design. Applying from day one helps avoid redesign later. Solution: Reference Well-Architected Framework when designing each component. Result: Lexi project has solid architectural foundation.

### Week 2 Plan:

* **Advanced Networking:** Deploy VPC Peering, configure advanced Transit Gateway, setup Hybrid DNS
* **Database Deployment:** Create RDS instance, configure backup, setup read replicas
* **Event Participation:** AWS re:Invent 2025 Recap to update new AWS features
* **Proposal Draft:** Start drafting Lexi project proposal based on AWS foundation
* **Explore IAM & Lambda:** Discover AWS Lambda, API Gateway, and IAM roles for backend

---

## 📊 Week 1 Statistics:

| Criteria | Value |
|----------|-------|
| **Total Time** | 32 hours |
| **Working Days** | 7 days |
| **AWS Services** | 7 services |
| **Activities** | 20+ activities |
| **Feasibility** | ✅ 95% |

---

**Updated:** 29/04/2026  
**Status:** ✅ Completed
