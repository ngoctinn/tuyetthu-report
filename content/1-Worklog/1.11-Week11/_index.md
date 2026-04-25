### Week 11 Objectives

* Fix the remaining issues after the testing phase.
* Rerun the full regression suite on Lexi.
* Close the remaining security and bug tickets.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Fix authorization issues <br>&emsp; + Review the ownership checks in the backend again <br>&emsp; + Rewrite the tests that confirm users can only act on their own data | 09/04/2026 | 09/04/2026 | [OWASP Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/) |
| 2 | - Fix frontend stability <br>&emsp; + Resolve state and cache issues in the app shell <br>&emsp; + Recheck the refresh flow after login | 10/04/2026 | 10/04/2026 | - |
| 3 | ⭐ **EVENT:** AWS Cloud Mastery 3 (FPT Uni) | 11/04/2026 | 11/04/2026 | - |
| 4 | - Run a full quality test <br>&emsp; + Test auth → learn → speaking → profile end-to-end <br>&emsp; + Confirm the internal screens no longer break the data flow | 13/04/2026 | 13/04/2026 | - |
| 5 | - Recheck security <br>&emsp; + Rerun the same test scenarios used in the previous week <br>&emsp; + Confirm the patched issues do not reappear | 14/04/2026 | 14/04/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |
| 6 | - Close tickets and prepare documentation <br>&emsp; + Close the remaining bug and security tickets <br>&emsp; + Prepare notes for the final presentation | 15/04/2026 | 15/04/2026 | - |

### Week 11 Achievements

* **Important Issues Fixed:**
  * The hardening points in authorization and frontend state were patched and rechecked.

* **Application More Stable:**
  * The auth, learn, speaking, and profile flows now run continuously without the earlier breaks.

* **Ready for the Final Demo:**
  * All major tickets were closed so the work could move to the presentation week.

### Challenges & Lessons

* **Challenges:**
  * Fixing authorization without breaking the response format expected by the frontend required several verification rounds.
* **Lessons Learned:**
  * Fixing Lexi is a joint effort across frontend, backend, and security; it cannot be handled in isolation.

### Next Week Plan

* Present the final project report to FCJ Mentors.
* Finish the budget reconciliation with the IA-1 teammate.
* Hand over knowledge and complete the project documentation.
