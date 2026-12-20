<p align="center">
  <img src="assets/bot-avatar.jpg" width="112" height="112" alt="DeviceMesh bot profile picture">
</p>

<h1 align="center">DeviceMesh Releases</h1>

<p align="center"><b>Connect. Control. Anywhere.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue" alt="License: MIT OR Apache-2.0">
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-0d9488" alt="Platforms: Windows, Linux, macOS">
  <img src="https://img.shields.io/badge/signed-minisign-6b7280" alt="Signed with minisign">
</p>

This repository holds the signed release files of DeviceMesh. DeviceMesh lets one owner manage their own Windows, Linux and macOS devices from Telegram, with no central server.

The source code is in a separate repository. This one holds only release files, one GitHub release per version, so older versions stay available.

> Status: every change on `main` of the source repository that raises the version is released here by its release workflow, signed with the key below. The newest one is [latest](https://github.com/tabrizgulmammadov/devicemesh-releases/releases/latest). Verify each file with the release key below before you install it.

## Trust model

- Do not trust this page or GitHub alone. Trust a file only if its minisign signature verifies with the DeviceMesh release key.
- The agent checks the same signature before it installs an update. It accepts only a newer version than its own.
- The trusted comment of each signature names the file, the version and the target. A file cannot be passed off as another file.
- Releases are immutable (GitHub immutable releases, on since 2026-12-14): after publication, the files and the tag cannot change. The signature check still protects you on its own: a changed file does not verify.

## Release key

```text
untrusted comment: minisign2 public key CBA80A1DE11D3C70
U0xwPB3hHQqoy8GMmE4JrJhIk948wkXBk7a6Gr1Och3KtvD+xI9Sd4oX
```

A minisign 2 key (SLH-DSA), key ID `CBA80A1DE11D3C70`, made on 2026-12-14. The same key is in the source repository as `docs/minisign.pub`, and every agent build carries it. Minisign 0.12 and earlier cannot verify its signatures.

## What a release holds

| Target | File |
|--------|------|
| Windows x86_64 | `devicemesh-agent-<version>-setup.exe` |
| Linux x86_64 and aarch64 (Debian, Ubuntu) | `.deb` |
| Linux x86_64 and aarch64 (Fedora, RHEL) | `.rpm` |
| macOS Apple silicon and Intel | `.pkg`, one per CPU |
| Telegram bot, Linux x86_64 and arm64 | `devicemesh-bot-<version>-linux-x86_64`, `-linux-arm64` |
| Telegram bot, macOS Apple silicon and Intel | `devicemesh-bot-<version>-macos-arm64`, `-macos-x86_64` |
| Telegram bot, Windows x86_64 | `devicemesh-bot-<version>-windows-x86_64.exe` |

Each file has a `<file>.minisig2` signature next to it. `SHA256SUMS` lists the SHA-256 of every file and has its own `SHA256SUMS.minisig2`.

## Verify a file

1. Install minisign 2: `winget install jedisct1.minisign` or `brew install minisign`. Distribution packages are often 0.x, which cannot verify this key; on Linux use the official build from the minisign releases on GitHub. Check with `minisign -v`.
2. Save the release key above as `minisign.pub`.
3. Download the file and its `.minisig2` from the same release, into one folder.
4. Run:

   ```sh
   minisign -Vm FILE -p minisign.pub
   ```

5. Install only if the output says `Signature and comment signature verified` and the trusted comment names the same file and version.

To check many files at once, verify `SHA256SUMS` with minisign first. Then compare the hashes:

```sh
minisign -Vm SHA256SUMS -p minisign.pub
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows, compare the output of `Get-FileHash FILE -Algorithm SHA256` with the line in `SHA256SUMS`.

## Install

See the README of the DeviceMesh source repository for each OS. The packages are not signed by Apple or Microsoft. Windows SmartScreen and macOS Gatekeeper can show a warning. The minisign check above is what proves the file.

## Report a problem

- A download or install problem: open an issue here.
- A security problem, such as a file that does not verify, a release key here that differs from `docs/minisign.pub` in the source repository, or a file that changed after publication: use **Security, Report a vulnerability** in this repository. It opens a private report that only the owner can read. Do not open a public issue.

This repository holds no code and no secrets. A device accepts a file only if its signature verifies with the release key built into the agent, so a changed file is rejected even if someone changes this repository.

## License

MIT OR Apache-2.0, at your option. See `LICENSE-MIT` and `LICENSE-APACHE`.
