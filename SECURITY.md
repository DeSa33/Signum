# Security

## Reporting a problem

Report security problems privately, either through this repository's **Security** tab (Report a vulnerability) or at https://signumlanguage.com/report/ with the kind set to "Security". Please don't open a public issue for them.

Include what you found, how to reproduce it, and which version or download it affects. You'll get a reply once someone has looked at it.

## Checking a download

Each release lists the SHA-256 of every file in `SHA256SUMS`, published both here and at https://signumlanguage.com/releases/SHA256SUMS. Compare the hash of what you downloaded with both before running it:

- Windows (PowerShell): `Get-FileHash .\signum-<version>-windows-x64.zip -Algorithm SHA256`
- Linux: `sha256sum signum-<version>-linux-x64.tar.gz`
