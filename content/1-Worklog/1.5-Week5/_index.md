### Week 5 Objectives

* Set up the Lexi backend sandbox with AWS SAM and Python 3.12.
* Finalize the outputs that the frontend needs: `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl`.
* Estimate operating costs and configure the initial budget guardrails.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Analyze the Lexi backend structure <br>&emsp; + Read `template.yaml`, Lambda handlers, and the auth, data, and storage layers <br>&emsp; + Map each resource to its actual role in the Lexi flow | 26/02/2026 | 26/02/2026 | - |
| 2 | - Deploy the backend sandbox <br>&emsp; + Run `sam build` and `sam deploy --guided` in the test environment <br>&emsp; + Confirm Cognito, DynamoDB, S3, and Lambda were created correctly | 27/02/2026 | 27/02/2026 | [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/) |
| 3 | - Sync frontend configuration <br>&emsp; + Export and verify the backend outputs for the frontend <br>&emsp; + Cross-check `NEXT_PUBLIC_*` values to avoid hard-coded URLs or IDs | 28/02/2026 | 28/02/2026 | - |
| 4 | - Estimate production cost <br>&emsp; + Calculate costs for Lambda, DynamoDB, S3, Cognito, and WebSocket usage <br>&emsp; + Compare sandbox cost with a realistic production estimate | 02/03/2026 | 02/03/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | - Configure budget alerts <br>&emsp; + Set up AWS Budgets with monthly warning thresholds <br>&emsp; + Track costs by service to catch unexpected spikes early | 03/03/2026 | 03/03/2026 | [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/) |
| 6 | - Full sandbox smoke test <br>&emsp; + Test the Cognito login flow and make a sample API call <br>&emsp; + Confirm the frontend can read backend outputs and handle env errors properly | 04/03/2026 | 04/03/2026 | - |

### Week 5 Achievements

* **Platform Baseline:**
  * The Lexi backend sandbox was ready, with auth, data, storage, and realtime layers prepared for frontend integration.

* **Frontend-Backend Contract:**
  * Finalized the output set that the frontend reads from environment variables instead of manual configuration.

* **Cost Control:**
  * Established early cost estimates and budget alerts, making the MVP scope easier to control.

### Challenges & Lessons

* **Challenges:**
  * Sandbox cost and production cost can differ a lot if the estimate only follows free-tier assumptions.
* **Solution:**
  * Base the estimate on market pricing and the backend's actual outputs.
* **Lessons Learned:**
  * For an app like Lexi, the backend contract must be clear early because the frontend depends on it directly.

### Next Week Plan

* Start building the Lexi frontend with Next.js App Router.
* Create public, auth, and protected app routes.
* Connect the frontend to the backend outputs and verify the initial access flow.
