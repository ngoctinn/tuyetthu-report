## Network Boundary in Lexi
This page records how Lexi separates public and protected traffic so the reader can clearly see where a request goes, who is allowed in, and why.

## 1. Goal
- Keep public routes separate from protected routes.
- Only authenticated users can enter the private screens and APIs.
- Make the boundary between frontend, auth and backend explicit.

## 2. Key points
- Public marketing shows only public content.
- The auth flow moves the user into the protected area.
- Speaking sessions and private APIs must require a valid token.

## 3. Verification
- Try opening a protected route before login.
- Try again after login to confirm the route opens correctly.
- Capture a screenshot or log right after each check.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 4. Result
After this step, the report clearly shows that Lexi does not expose the whole system publicly and keeps a consistent access boundary.
