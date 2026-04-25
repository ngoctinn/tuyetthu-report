### Week 10 Objectives

* Review the backend boundaries and the route guard in depth.
* Finish Lexi's architecture diagram.
* Prepare the deliverables for the final summary.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Test authorization boundaries <br>&emsp; + Recheck the profile, onboarding, and vocabulary endpoints to ensure there is no cross-user access <br>&emsp; + Confirm ownership checks run correctly in the backend | 02/04/2026 | 02/04/2026 | [OWASP Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/) |
| 2 | - Test the API and WebSocket <br>&emsp; + Send trial requests to the REST and realtime endpoints <br>&emsp; + Record response, timeout, and token validation issues | 03/04/2026 | 03/04/2026 | [Burp Suite](https://portswigger.net/burp) |
| 3 | ⭐ **EVENT:** AWS Cloud Mastery 2 (FPT Uni) | 04/04/2026 | 04/04/2026 | - |
| 4 | 🎨 Architecture Diagram Completion + 📦 Deliverable Submission <br>&emsp; + Finalized the full flow from public → auth → app shell → API/WebSocket → DynamoDB/S3 <br>&emsp; + Submitted all deliverables on schedule | 05/04/2026 | 05/04/2026 | - |
| 5 | - Findings and verification report <br>&emsp; + Summarized the issues observed during testing <br>&emsp; + Prioritized them so the next remediation round was clear | 07/04/2026 | 07/04/2026 | - |
| 6 | - Tighten the configuration <br>&emsp; + Review permissions, env vars, and the redirect flow <br>&emsp; + Complete the remaining gaps before the bug-fix week | 08/04/2026 | 08/04/2026 | - |

### Week 10 Achievements

* **Better Boundary Control:**
  * The key Lexi endpoints were re-tested to ensure users only see their own data.

* **Complete Architecture Diagram:**
  * The public, auth, app shell, API/WebSocket, DynamoDB, and S3 flow was finalized in the overall diagram.

* **Deliverables Submitted:**
  * The week 10 package was closed out so the work could move into the bug-fix and QA phase.

### Challenges & Lessons

* **Challenges:**
  * Separating env misconfiguration, route-guard issues, and backend logic bugs required careful review.
* **Lessons Learned:**
  * Lexi's security depends on both backend permissions and how the frontend blocks routes and handles tokens.

### Next Week Plan

* Fix the remaining issues found during testing.
* Rerun the full regression suite.
* Close the remaining security and bug tickets.
