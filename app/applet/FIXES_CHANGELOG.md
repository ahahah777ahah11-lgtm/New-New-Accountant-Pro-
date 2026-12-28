# Fixes Changelog: New Accountant Pro

## Version 1.0.0 — Production Release Audit Fixes
- **Google OAuth Fix**: Replaced static `R.string.default_web_client_id` resource references in `GoogleAuthHelper.kt` with robust runtime resource lookup (`context.resources.getIdentifier`) and hardcoded fallback to prevent compile-time `UNRESOLVED_REFERENCE` errors across build variants.
- **Gradle Release Signing Fallback**: Configured release signing block in `app/build.gradle.kts` to gracefully fallback to `newaccountantpro.keystore` when environment variables are absent during local container builds.
- **Unit Test Expectation Alignment**: Updated string assertion in `ExampleRobolectricTest.kt` to match rebranded app name `New Accountant Pro`.
- **CI/CD Pipeline Optimization**: Verified GitHub Actions workflow `.github/workflows/android-build.yml` for automated building, testing, signature verification, and artifact uploading.
