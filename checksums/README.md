# Checksums

Every published installer, archive and model payload must have a SHA-256 checksum recorded in its release notes and catalogue manifest.

On Windows PowerShell, verify a downloaded file with:

```powershell
Get-FileHash .\downloaded-file.exe -Algorithm SHA256
```

Compare the complete 64-character hash with the value published in the matching GitHub Release and manifest. Do not install a file if the hash is missing or does not match.

No binary payloads are approved or published yet.
