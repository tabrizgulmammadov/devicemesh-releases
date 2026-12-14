# Security

## Report a problem

Use **Security, Report a vulnerability** in this repository. It opens a private report that only the owner can read. Do not open a public issue for a security problem.

Report, for example:

- A release file whose minisign signature does not verify.
- A release key on this page that differs from `docs/minisign.pub` in the source repository.
- A release, tag or file that changed after publication.

## What this repository protects

This repository holds no code and no secrets. Only signed release files are here. A device accepts a file only if its minisign signature verifies with the release key built into the agent, so a changed file is rejected even if someone changes this repository.
