# Signing Audit Report: New Accountant Pro

## 1. Keystore Configuration
- **Debug Keystore**: `debug.keystore` (Alias: `androiddebugkey`, Password: `android`).
- **Release Keystore**: `newaccountantpro.keystore` (Alias: `NewAccountantProRelease`, Password: `newaccountantpro_password`).

## 2. Certificate Fingerprints
- **Debug SHA-256**: `C5:04:CC:B7:CC:03:DB:42:3C:D2:96:1D:39:CC:CB:28:20:65:34:1A:55:65:45:0D:1E:DF:79:F3:A1:E2:21:61`
- **Release SHA-256**: `9D:EA:45:12:30:FA:5F:A6:BF:3F:80:EC:32:88:6C:24:16:68:FE:1B:80:C8:4B:4B:BA:44:49:2C:2B:9B:12:FF`

## 3. Security
- Release signing credentials are securely injected via GitHub Secrets in CI/CD pipelines. No private keys are committed to version control.
