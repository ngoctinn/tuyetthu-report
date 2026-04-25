### Week 9 Objectives

* Run end-to-end tests for Lexi's learn, profile, and speaking flows.
* Improve the UX of the internal screens.
* Review security for the auth and WebSocket endpoints.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Test the dashboard and learn flows <br>&emsp; + Confirm the path from public pages to the app shell and then into the learning area <br>&emsp; + Record loading and empty states | 26/03/2026 | 26/03/2026 | - |
| 2 | - Test the user profile <br>&emsp; + Compare profile and onboarding data between the frontend and backend <br>&emsp; + Recheck the fields after updates | 27/03/2026 | 27/03/2026 | - |
| 3 | - Test the speaking session <br>&emsp; + Verify the WebSocket connection and the send/receive flow <br>&emsp; + Record fallback cases when the connection is unstable | 28/03/2026 | 28/03/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api.html) |
| 4 | - Review internal UX <br>&emsp; + Collect feedback for dashboard, learn, and speaking <br>&emsp; + Refine hierarchy, spacing, and navigation states | 30/03/2026 | 30/03/2026 | - |
| 5 | - Check auth security <br>&emsp; + Review redirects, token expiry, and protected route behavior <br>&emsp; + Confirm users cannot reach internal content before login | 31/03/2026 | 31/03/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |
| 6 | - Consolidate test notes <br>&emsp; + Capture the UI/UX issues and the hardening items that still remain <br>&emsp; + Send the follow-up list for the next week | 01/04/2026 | 01/04/2026 | - |

### Week 9 Achievements

* **Feature Coverage Confirmed:**
  * Dashboard, learn, profile, and speaking were tested end-to-end and behaved as expected.

* **UX Improved:**
  * The internal screens now have clearer feedback for states and navigation.

* **Security Reviewed:**
  * Auth flow and WebSocket access were checked again to reduce the risk of out-of-scope access.

### Challenges & Lessons

* **Challenges:**
  * Realtime flows can be hard to reproduce when the network is unstable.
* **Lessons Learned:**
  * QA for Lexi must cover route behavior, data sync, and realtime connection states, not only the happy path.

### Next Week Plan

* Review the deeper boundary checks for the backend and route guard.
* Finish Lexi's architecture diagram.
* Prepare the deliverables for the final summary.
