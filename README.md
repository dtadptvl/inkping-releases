# InkPing — Official Windows Releases

**Your minimap. Your canvas.**

This public repository distributes official signed-manifest Windows release artifacts for **InkPing**, a native Dota 2 minimap drawing utility.

- Official Website: https://inkping.top
- Support: support@inkping.top

> **Notice:** This repository hosts official release binaries, checksums, and release notes only. InkPing is proprietary commercial software; source code is not distributed here.

## Latest Release: v1.2.10

- **Direct executable (Windows x64 portable):** [InkPing.exe](https://github.com/dtadptvl/inkping-releases/releases/download/v1.2.10/InkPing.exe) (1,486,848 bytes)
- **ZIP archive:** [InkPing.zip](https://github.com/dtadptvl/inkping-releases/releases/download/v1.2.10/InkPing.zip) (684,846 bytes)
- **Checksums:** [SHA256SUMS.txt](https://github.com/dtadptvl/inkping-releases/releases/download/v1.2.10/SHA256SUMS.txt)
- **VirusTotal Scan Report (InkPing.exe):** https://www.virustotal.com/gui/file/e9d8cac5f706eb03e8f015e39890b7f844f6b78ca9e6611c26f29c8b109157b1 (0/69 security vendors flagged)

## Verifying Your Download

Verify the SHA-256 checksum in Windows PowerShell before running InkPing.exe:

```powershell
Get-FileHash .\InkPing.exe -Algorithm SHA256
```

Compare the output against SHA256SUMS.txt attached to the release and the SHA-256 displayed on https://inkping.top.