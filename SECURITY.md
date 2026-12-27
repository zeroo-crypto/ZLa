# Security

## Supported versions

Only the [latest release](../../releases/latest) gets fixes.

## Report a flaw

If the flaw could put users at risk, please do not describe it in a public issue. Open an issue titled "Security contact" without any details, and we will arrange a private way to talk.

Please include later: the ZLa version, the steps to reproduce it, and what an attacker could do with it.

Flaws in libmpv, FFmpeg or Qt should also be reported to those projects.

## What ZLa does with your data

- It has no account, no telemetry and no automatic updates.
- Settings, library and history stay in `%LOCALAPPDATA%\ZLa` on your PC. They are not encrypted.
- Passwords written as `user:password@` in an address are removed before the address is saved. A secret in another part of the address, such as `?token=`, is saved with it.
- Network folders are opened by Windows, which asks for the password itself. ZLa never sees it.
- ZLa uses the network only when you open an address or a network folder, or look for DLNA devices.

## Check your download

Releases are not digitally signed yet. Download ZLa only from this repository, and compare the checksum with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\ZLa-0.2.1-windows-x64-installer.exe
```
