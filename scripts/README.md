# Windows tooling

Planned scripts:

- Online bootstrapper: downloads only manifest-approved assets, checks SHA-256, then runs the documented installation steps.
- Offline installer: checks for the complete local payload set, verifies every hash, and installs without network access.
- Package verifier: checks the installed versions and confirms they match the LAZY release manifest.

These scripts are not yet published. They must not install or upgrade a supporting application until its manifest status is PASS and the owner has approved the version. Existing user settings, LAZY data, and last-known-good support versions must be preserved.
