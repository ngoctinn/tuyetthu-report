## Request Path in Lexi
This section records how requests travel from the frontend to the backend without exposing internal resources.

## 1. Goal
- Explain the request path inside the system.
- Avoid direct client access to internal resources.
- Make sensitive operations backend-only.

## 2. What to record
- Public requests go through the frontend before reaching the backend.
- Private operations always require auth or a token.
- If an internal flow exists, describe how it is constrained.

## 3. Verification
- Try a public request and a token-based request.
- Compare the results to show that the boundary is enforced correctly.
- Add a log or screenshot right after the test.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 4. Result
After this step, the reader can clearly see that Lexi only allows requests to travel along the path that was designed.
