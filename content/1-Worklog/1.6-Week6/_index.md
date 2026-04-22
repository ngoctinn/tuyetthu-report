---
title: "Week 6 Worklog"
date: 2026-04-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}} 
⚠️ **Note:** The following information is for reference purposes only. Please **do not copy verbatim** for your own report, including this warning.
{{% /notice %}}



### Week 6 Objectives

* Validate the main implemented Lexi flows end-to-end, especially authentication, profile read/write, and onboarding transitions.
* Refine the backend and frontend, and fix the issues found during testing.
* Update the technical notes and test records.

This week is the validation stage before the report moves into final access-control notes and cleanup. The content should make it clear what has stabilized, what still needs fixing, and what the test results say about the current state of Lexi.

### Tasks carried out this week
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Run end-to-end tests for the main flows <br> - Follow the logs and system responses                                                                  | 13/04/2026 | 13/04/2026      | - |
| 3   | - Fix the API, state, and validation issues found during testing                                                                              | 14/04/2026 | 14/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Review the data flow and access permissions <br> - Optimize the response of a few APIs                                                | 15/04/2026 | 15/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Rerun the flows after the fixes <br> - Compare the results before and after the refinements                                          | 16/04/2026 | 16/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Summarize the remaining issues <br> - Update the documentation and technical notes for the following weeks                          | 17/04/2026 | 17/04/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Week 6 Achievements

* **End-to-end stability:**
  * Confirmed that the main Lexi flows became more stable after testing, especially the auth and profile handoff.

* **Issue fixing:**
  * Fixed several issues related to the API, data handling, and UI state.

* **Technical notes:**
  * Recorded clear notes about the remaining technical issues to track in later weeks.

### Challenges & Lessons

* **Challenge:** Many of the remaining bugs only became visible after repeated flow testing, so debugging and rechecking took longer than expected.
* **Lesson:** Comparing the before-and-after results of each refinement step made it much easier to separate real logic issues from display or state issues.

### Week 7 Plan

* Refine the UI and user experience one last time.
* Clear the remaining issues in the frontend, backend, and report/workshop content.
* Review all internal links to prepare for the final submission version.
