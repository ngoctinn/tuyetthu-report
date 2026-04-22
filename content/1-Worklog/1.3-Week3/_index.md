---
title: "Week 3 Worklog"
date: 2026-03-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}

### Week 3 Objectives
* Analyze the overall requirements of Lexi, with emphasis on auth, profile, onboarding, and reporting boundaries, and lock the implementation scope.
* Redraw the solution architecture, data flow, and authentication flow at a high level.
* Prepare the backlog for the phase where `lexi-be`, `lexi-fe`, and `lexi-report` updates start to be built.

This week should be read as the bridge from structure review to real implementation planning. The notes here should point directly to the deliverables that can be built in the following week, such as the backend stack, profile APIs, route guards, and onboarding flow.

### Tasks carried out this week
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Read the project requirements <br> - Identify the main features that need to be delivered <br> - Confirm the scope of the first implementation phase                                            | 23/03/2026 | 23/03/2026      | - |
| 3   | - Review the overall business flow <br>&emsp; + User authentication <br>&emsp; + Learner profile <br>&emsp; + Learning progress tracking <br> - Note the input and output data                      | 24/03/2026 | 24/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Sketch the solution architecture <br>&emsp; + Backend <br>&emsp; + Frontend <br>&emsp; + Report site <br> - Identify the AWS services that will be used                                        | 25/03/2026 | 25/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Review the repository and module structure <br>&emsp; + Handlers <br>&emsp; + Repositories <br>&emsp; + Components <br>&emsp; + Content pages                                                  | 26/03/2026 | 26/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Consolidate notes, backlog, and implementation risks <br> - Prepare the plan for the week when the real project work starts                                                              | 27/03/2026 | 27/03/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Week 3 Achievements:

* Confirmed the core requirements of the Lexi project and mapped them to the backend, frontend, and report work.
* Drafted a clearer picture of the overall system architecture, including the protected app shell and the onboarding/profile flow.
* Identified the main data groups and processing flows that will affect the later implementation weeks.
* Built a backlog and a work plan for the implementation phase, with the first priorities centered on profile APIs, route guards, and documentation.
* The backlog and scope were ready for the stage of building the actual Lexi components.

### Challenges & Lessons:

* **Challenge:** Turning broad requirements into a concrete backlog could easily drift out of scope if backend, frontend, and report work were not separated clearly.
* **Lesson:** Locking the auth, profile, and onboarding flows early made the planning for the following weeks much more manageable.

### Week 4 Plan:

* Build the backend foundation on AWS SAM and identify the resources needed.
* Set up DynamoDB, IAM policies, and handlers for the profile module.
* Run the first API checks to prepare for the frontend connection.
