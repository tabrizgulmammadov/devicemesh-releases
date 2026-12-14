# Security

## Report a problem

Private vulnerability reporting is not turned on yet. Open an issue that says only that you have a security report, with no details. The owner then contacts you privately. Do not put the details in a public issue.

Report, for example:

- A release file whose minisign signature does not verify.
- A release key on this page that differs from `docs/minisign.pub` in the source repository.
- A release, tag or file that changed after publication.

## What this repository protects

This repository holds no code and no secrets. Only signed release files are here. A device accepts a file only if its minisign signature verifies with the release key built into the agent, so a changed file is rejected even if someone changes this repository.
