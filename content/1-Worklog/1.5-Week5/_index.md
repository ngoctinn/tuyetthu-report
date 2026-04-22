---
title: "Week 5 Worklog"
date: 2026-04-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}



### Week 5 Objectives
* Build the main user flows on the Lexi frontend, including the protected shell, dashboard, profile, and onboarding screens.
* Connect the frontend to the Lexi backend through the auth flow and profile API, then validate end-to-end flows.
* Polish the basic UI and document the remaining issues.

This week is where backend outputs begin showing up clearly in the user interface. The notes for week 5 should show how `lexi-fe` moves from a standalone frontend into an authenticated app shell with real profile and dashboard data.

### Tasks carried out this week
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Review the frontend structure <br>&emsp; + App router <br>&emsp; + Layouts <br>&emsp; + Shared components <br> - Identify the screens that need priority                         | 06/04/2026 | 06/04/2026      | - |
| 3   | - Set up the API calling flow and auth provider <br> - Verify the data flow between components                                                                | 07/04/2026 | 07/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Build and refine the main screens <br>&emsp; + Profile <br>&emsp; + Dashboard <br>&emsp; + Related forms                                                   | 08/04/2026 | 08/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Run end-to-end checks between the frontend and backend <br> - Review API responses and the UI state                                                         | 09/04/2026 | 09/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Fix the UI and API issues that appeared during testing <br> - Capture the follow-up notes for the next week                                                  | 10/04/2026 | 10/04/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Week 5 Achievements

* **Frontend structure:**
  * Understood the frontend structure of Lexi and how `app`, shared components, providers, and the auth flow are organized.

* **Real integration:**
  * Connected the frontend to the backend in a working state and verified end-to-end flows for authentication and profile access.

* **Main screens:**
  * Completed the main screens and handled the initial UI or API issues.

### Challenges & Lessons

* **Challenge:** Once the frontend started calling the real backend, state, routing, and responsive issues became more visible than when screens were built in isolation.
* **Lesson:** Running end-to-end checks early and capturing the resulting issues made the next week of fixes much more focused.

### Week 6 Plan

* Run end-to-end testing for the main flows, especially auth, profile, and onboarding.
* Refine the backend and frontend and fix the issues found during testing.
* Update the technical notes and test results to prepare for the final refinement stage.
