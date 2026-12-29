# Security

## Supported versions

Only the [latest release](../../releases/latest) gets fixes.

## Report a flaw

If the flaw could put users at risk, please do not describe it in a public issue. [Report it privately](https://github.com/zeroo-crypto/ZLa/security/advisories/new) instead. Only you and the maintainer can see that report.

Please include: the ZLa version, the steps to reproduce it, and what an attacker could do with it.

Flaws in libmpv, FFmpeg or Qt should also be reported to those projects.

## What ZLa does with your data

- It has no account, no telemetry and no automatic updates.
- Settings, library and history stay in `%LOCALAPPDATA%\ZLa` on your PC. They are not encrypted.
- Passwords written as `user:password@` in an address are removed before the address is saved. A secret in another part of the address, such as `?token=`, is saved with it.
- Network folders are opened by Windows, which asks for the password itself. ZLa never sees it.
- ZLa uses the network only when you open an address or a network folder, or look for DLNA devices.
- A playlist file can point to anything, so ZLa checks every line. Addresses that are not videos, and network computers you have not used in ZLa before, are skipped.

## Check your download

Releases are not digitally signed yet. From 0.2.2 on, release files are locked: they cannot be replaced after they are published. Download ZLa only from this repository, and compare the checksum with the `sha256` shown next to the file on the Releases page:

```powershell
Get-FileHash .\ZLa-*-installer.exe
```
