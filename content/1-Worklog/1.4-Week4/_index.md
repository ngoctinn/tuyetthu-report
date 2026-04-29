## Week 4: Web Security & CDN & AI Foundation

**Date:** 30/03/2026 - 05/04/2026  
**Total Time:** 32 hours (4.5 working days)

### Week 4 Objectives:

* **Web Security:** Learn AWS WAF, create Web ACL, configure OWASP Top 10 rules
* **CDN:** Learn CloudFront, create distribution, configure caching
* **DNS:** Learn Route 53, create hosted zones, configure routing policies
* **AI Foundation:** Introduce Amazon Bedrock, explore foundation models
* **Integration:** Integrate WAF + CloudFront, configure SSL/TLS
* **Proposal:** Draft Lexi proposal with architecture overview
* **Preparation:** Security and networking knowledge for Lexi

### Work Content:

| Day | Task | Start Date | End Date | Status | References |
| --- | --- | --- | --- | --- | --- |
| **Monday** | **Research AWS WAF & Create Web ACL** (6h) <br> - Research AWS WAF: Learn WAF concepts, rules, managed rules <br> - Create Web ACL: Create Web ACL, add managed rules <br> - Configure WAF rules: OWASP Top 10 rules, rate limiting <br> - Test WAF: Test protection | 30/03/2026 | 30/03/2026 | ✅ Completed | [AWS WAF](https://docs.aws.amazon.com/waf/)<br>[OWASP Top 10](https://owasp.org/www-project-top-ten/) |
| **Tuesday** | **Learn CloudFront CDN** (4h) <br> - Learn CloudFront: Learn CDN concepts, edge locations <br> - Create CloudFront distribution: Create distribution, configure origins <br> - Configure caching: Set caching behavior, TTL | 31/03/2026 | 31/03/2026 | ✅ Completed | [CloudFront](https://docs.aws.amazon.com/cloudfront/)<br>[CloudFront Caching](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html) |
| **Wednesday** | **Integrate WAF + CloudFront** (5h) <br> - Integrate WAF + CloudFront: Attach WAF to CloudFront <br> - Configure CloudFront caching: Set caching behavior, TTL <br> - Configure SSL/TLS: AWS Certificate Manager (ACM) <br> - Test WAF + CloudFront: Test protection | 01/04/2026 | 01/04/2026 | ✅ Completed | [WAF + CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-chapter.html)<br>[ACM](https://docs.aws.amazon.com/acm/) |
| **Thursday** | **Research Route 53 DNS** (5h) <br> - Learn Route 53: Learn DNS concepts, routing policies <br> - Create Route 53 hosted zones: Create hosted zone, add records <br> - Configure routing policies: Simple, weighted, latency-based <br> - Configure health checks: Setup health checks | 02/04/2026 | 02/04/2026 | ✅ Completed | [Route 53](https://docs.aws.amazon.com/route53/)<br>[Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) |
| **Friday** | **Introduce Amazon Bedrock** (5h) <br> - Introduce Bedrock: Learn foundation models, model catalog <br> - Explore Bedrock models: Claude, Llama, Cohere, Titan <br> - Draft Lexi proposal: Architecture overview, features <br> - Test Bedrock: Test model capabilities | 03/04/2026 | 03/04/2026 | ✅ Completed | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)<br>[Foundation Models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html) |
| **Saturday** | **Testing & Documentation** (2h) <br> - Test WAF + CloudFront + Route 53: Test all components <br> - Draft Lexi proposal: Features overview <br> - Document configuration | 04/04/2026 | 04/04/2026 | ✅ Completed | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Sunday** | **Summary & Week 5 Preparation** (2h) <br> - Review Week 4 checklist <br> - Document learnings <br> - Prepare resources for Week 5 <br> - Update documentation | 05/04/2026 | 05/04/2026 | ✅ Completed | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services Learned:

| Service | Purpose | Result |
|---------|---------|--------|
| **AWS WAF** | Web firewall | ✅ Rules configured |
| **CloudFront** | CDN | ✅ Distribution |
| **Route 53** | DNS | ✅ Hosted zones |
| **ACM** | SSL/TLS | ✅ Certificates |
| **Bedrock** | AI/ML | ✅ Model catalog |

### Results:

* **Web Security Foundation:**
  * ✅ AWS WAF Web ACL created
  * ✅ OWASP Top 10 rules configured
  * ✅ Rate limiting enabled
  * ✅ Geographic restrictions configured

* **Content Delivery:**
  * ✅ CloudFront distribution created
  * ✅ Edge locations optimized
  * ✅ Caching configured
  * ✅ HTTPS/SSL enabled

* **DNS Management:**
  * ✅ Route 53 hosted zones created
  * ✅ Record types configured
  * ✅ Routing policies configured
  * ✅ Health checks setup

* **AI/ML Foundation:**
  * ✅ Bedrock models explored
  * ✅ Use cases identified
  * ✅ Integration planning completed

* **Lexi Proposal:**
  * ✅ Architecture overview drafted
  * ✅ Features identified
  * ✅ Infrastructure requirements documented

### Lessons Learned:

* **Lesson 1: AWS WAF & OWASP Top 10** - AWS WAF protects against SQL Injection, XSS, CSRF. Configure managed rules for OWASP Top 10. Solution: Use WAF on API Gateway, CloudFront. Result: Web application protected from common attacks.

* **Lesson 2: CloudFront CDN** - CloudFront distributes content, reduces latency, DDoS protection. Configure caching behavior, TTL. Solution: Use CloudFront for frontend, API responses. Result: Faster page load, reduced bandwidth cost.

* **Lesson 3: Route 53 DNS** - Route 53 manages DNS, DNS failover, geo-routing. Configure health checks. Solution: Use Route 53 for custom domain, failover. Result: High availability, disaster recovery.

* **Lesson 4: Bedrock AI/ML** - Bedrock provides foundation models (Claude, Llama, Cohere). No infrastructure management, pay-per-token. Solution: Use Bedrock for AI agents, chatbots. Result: Lexi has AI capabilities without infrastructure management.

* **Lesson 5: Architecture Planning** - Understanding AWS services overview before starting project helps make better architecture decisions. Solution: Draft architecture, identify needed services. Result: Lexi has clear architecture.

### Week 5 Plan:

* **Infrastructure as Code:** Start infrastructure phase for Lexi with team
* **Backend Sandbox:** Setup backend sandbox, finalize frontend output
* **Cost Estimation:** Build AWS cost estimation based on market prices
* **Proposal Finalization:** Complete Lexi project proposal
* **Team Collaboration:** Coordinate with team members

---

## 📊 Week 4 Statistics:

| Criteria | Value |
|----------|-------|
| **Total Time** | 32 hours |
| **Working Days** | 7 days |
| **AWS Services** | 5 services |
| **Activities** | 15+ activities |
| **Feasibility** | ✅ 85% |

---

**Updated:** 29/04/2026  
**Status:** ✅ Completed
