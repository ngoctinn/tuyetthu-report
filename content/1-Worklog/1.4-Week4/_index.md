---
title: "Week 4 Worklog"
date: 2026-03-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}

### Week 4 Objectives
* Start implementing the backend foundation for Lexi on AWS SAM, including Cognito, DynamoDB, API Gateway, and Lambda.
* Set up the main infrastructure pieces needed for the profile and authentication flow.
* Create the skeleton for the profile module and the first `GET /profile` and `PATCH /profile` APIs of the real project.

This week is where the backend architecture starts turning into a working system. The notes should make it clear which parts have become infrastructure, which parts have become APIs, and which parts are still waiting for the frontend connection in the following week.

### Tasks carried out this week
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Review the SAM template and infrastructure module organization <br> - Identify the resources needed for the backend                                                     | 30/03/2026 | 30/03/2026      | - |
| 3   | - Configure the DynamoDB table and environment variables <br> - Review the IAM policies for the Lambda functions                                                   | 31/03/2026 | 31/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Adjust the profile handlers <br>&emsp; + Get profile <br>&emsp; + Update profile <br> - Check the read/write data flow                                               | 01/04/2026 | 01/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Run the APIs locally <br> - Review the responses, logs, and the initial deployment errors                                                                     | 02/04/2026 | 02/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Update the architecture notes and document the integration issues <br> - Prepare for frontend integration in the following week                                | 03/04/2026 | 03/04/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Week 4 Achievements:

* Understood how the Lexi backend is deployed on AWS SAM and how the modules are split.
* Set up the core backend resources, including storage, authentication, and API layers required for the profile flow.
* Implemented and tested the basic profile APIs and validated the read/write data flow.
* Learned how to inspect logs, handle early deployment issues, and update the supporting documentation.
* Built a clear enough backend foundation to move into frontend integration in the next week.

### Challenges & Lessons:

* **Challenge:** IAM, DynamoDB, and handler configuration depended on each other, so the early errors could spread across multiple layers.
* **Lesson:** Following the sequence resource -> permissions -> handler -> local test made it much easier to isolate the real problem.

### Week 5 Plan:

* Start connecting the real frontend to the backend through the auth flow and profile API.
* Complete the protected shell, dashboard, and onboarding experience on the frontend.
* Run end-to-end checks to capture the first UI and state issues.
