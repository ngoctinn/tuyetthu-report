After the deployment steps are complete, resource cleanup is the final step that keeps Lexi in a clean handover state and avoids unexpected AWS charges.

## 1. Final verification
- Re-check the backend deploy and frontend build.
- Review the final outputs such as `ApiUrl`, `WebSocketUrl`, `UserPoolId`, and `UserPoolClientId`.
- Make sure the report, backend and frontend are all aligned.

## 2. Clean up temporary resources
- Remove temporary stacks, build files and artifacts that are no longer needed.
- Clear `.aws-sam`, `.next`, local logs or any caches created during development.
- If test data exists in DynamoDB or S3, document how it was removed.

## 3. Handover state
- Keep the source code, report and verification evidence.
- Remove only temporary or intermediate build artifacts.
- State clearly what was kept for submission and what was deleted.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 4. Result
After this step, Lexi is ready for handover with cleaned-up resources and enough evidence left to verify the deployment.

[Back to Homepage](../../)
