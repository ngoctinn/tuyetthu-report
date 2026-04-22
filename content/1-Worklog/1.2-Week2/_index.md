---
title: "Week 2 Worklog"
date: 2026-03-16
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}

Week 2 shifts from orientation into a deeper read of the system structure so the project work can start with enough context. The focus this week is the backend, frontend, report site, and the AWS services Lexi uses, so the pieces can be connected into one clear picture.

This chapter should read as the transition from observation to delivery preparation. The notes from week 2 should start mapping to concrete Lexi outputs such as the SAM template, profile APIs, route guards, the onboarding flow, and the report structure, so week 3 can move directly into project work.


### Week 2 Objectives:

* Strengthen the AWS and tooling foundation needed for the project.
* Understand how the backend, frontend, and report site fit together.
* Prepare notes and context for the project work that starts in week 3.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Review the backend source structure <br>&emsp; + Handlers <br>&emsp; + Repositories <br>&emsp; + Use cases <br> - Note the basic data flow                                                       | 16/03/2026 | 16/03/2026      | - |
| 3   | - Review the frontend source structure <br>&emsp; + App router <br>&emsp; + Components <br>&emsp; + Providers <br> - Identify how the frontend calls the backend                                        | 17/03/2026 | 17/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Review the report site structure <br>&emsp; + Worklog <br>&emsp; + Workshop <br>&emsp; + Theme / layout <br> - Note the content and internal linking conventions                                  | 18/03/2026 | 18/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Study the core AWS services used by the project <br>&emsp; + Cognito <br>&emsp; + DynamoDB <br>&emsp; + API Gateway <br>&emsp; + Lambda                                                            | 19/03/2026 | 19/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Summarize the documentation already reviewed <br> - Redraw the high-level system diagram <br> - Prepare for the start of real project work                                                       | 20/03/2026 | 20/03/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Week 2 Achievements:

* Understood the role of each major part in the Lexi system and how they connect with each other.
* Learned how the backend, frontend, and report site are organized, which made the source code easier to read and navigate.
* Identified the key AWS services used by the project and the purpose of each service.
* Was able to describe the integration flow between the main components of the system at a high level.
* Built a stronger foundation for the implementation phase in the following weeks.

### Challenges & Lessons:

* **Challenge:** Reading several sources at once made it easy to miss how the code, report, and infrastructure related to each other.
* **Lesson:** Redrawing the big-picture system flow and grouping notes by area made the source code much easier to navigate.

### Week 3 Plan:

* Lock the core Lexi requirements and define the initial implementation scope.
* Sketch the solution architecture and the auth, profile, and onboarding flows.
* Prepare the backlog for the first real project work phase.
