### Week 7 Objectives

* Finish the Lexi login and logout flows with Cognito.
* Set up session/token handling and route guards for the app shell.
* Run the first security checks on the auth flow.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Build the Sign In / Sign Up screens <br>&emsp; + Separate the public and auth flows in the app <br>&emsp; + Verify the callback after a successful login | 12/03/2026 | 12/03/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/) |
| 2 | - Configure Cognito login <br>&emsp; + Sync the User Pool, Client ID, and callback URL <br>&emsp; + Confirm that users move from login to the protected route correctly | 13/03/2026 | 13/03/2026 | - |
| 3 | ⭐ **EVENT:** AWS Cloud Mastery 1 | 14/03/2026 | 14/03/2026 | - |
| 4 | - Manage the post-login session <br>&emsp; + Check how login state persists after a page refresh <br>&emsp; + Handle logout and the return to public routes | 16/03/2026 | 16/03/2026 | - |
| 5 | - Test the route guard <br>&emsp; + Confirm protected routes stay blocked before sign-in <br>&emsp; + Test redirect back to login when the token is no longer valid | 17/03/2026 | 17/03/2026 | - |
| 6 | - Review auth security <br>&emsp; + Check claims and authorization logic on the frontend <br>&emsp; + Record edge cases related to session state and environment setup | 18/03/2026 | 18/03/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |

### Week 7 Achievements

* **Auth Flow Complete:**
  * Lexi login and logout now work end-to-end between the public route and the protected app shell.

* **Clear Route Protection:**
  * Unauthenticated users cannot reach internal screens, and login callbacks return to the correct application area.

* **Early Security Testing:**
  * Session-expiry and redirect edge cases were captured early so they would not spill into the later integration weeks.

### Challenges & Lessons

* **Challenges:**
  * If the callback URL or Cognito environment variables are off by even one value, the entire sign-in flow can break.
* **Lessons Learned:**
  * Auth is the base layer of Lexi, so claims, redirects, and route guards must be checked from the start.

### Next Week Plan

* Start building Lexi's core learning screens.
* Integrate the speaking session flow over WebSocket.
* Improve the dashboard and fill in missing UI states.
