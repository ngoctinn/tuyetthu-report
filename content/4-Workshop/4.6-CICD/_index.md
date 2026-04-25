## CI/CD for Lexi
This section records how `lexi-be` and `lexi-fe` stay aligned with source code during deployment.

## 1. Branches and environments
- `main`: final-ready environment.
- `staging`: optional pre-final testing.
- `sandbox`: local development or safe experiments.

## 2. Backend deployment
- Build and deploy `lexi-be` with SAM.
- Check the deploy outputs to confirm API, auth and realtime are ready.

## 3. Frontend build
- Build `lexi-fe` after the correct env values are in place.
- Confirm the frontend reads `NEXT_PUBLIC_*` instead of hard-coding outputs.

## 4. Local sync
- Document how env files or output values are kept in sync so local development matches the deployed environment.
- Do not commit sensitive output files if the project workflow keeps them private.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 5. Result
After this step, the report should show that Lexi has a consistent deploy and build flow across backend and frontend.

[Continue to 4.7 Cleanup](../4.7-Cleanup/)
