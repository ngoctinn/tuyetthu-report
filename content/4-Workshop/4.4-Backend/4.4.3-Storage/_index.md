## Configuring Lexi Storage
This page describes how Lexi uses S3 to store media, avatars, audio files and internal artifacts for flows that need uploads or file syncing.

## 1. Main configuration
- Define clear bucket and prefix naming for each data type.
- Separate public, private and internal artifacts when needed.
- Keep access control aligned with the principle of least privilege.

## 2. Verification
- Upload a test file and download it back.
- Check the storage path in S3.
- Confirm that backend and frontend use the same storage configuration.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 3. Result
After this step, Lexi's storage layer is ready for media, avatar or audio flows without polluting frontend logic.
