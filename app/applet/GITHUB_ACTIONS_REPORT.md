# GitHub Actions Report: New Accountant Pro

## 1. Workflow Configuration
- **File**: `.github/workflows/android-build.yml`
- **Triggers**: `push`, `pull_request` on `main`/`master`, and `workflow_dispatch`.

## 2. Pipeline Steps
1. Checkout repository.
2. Set up JDK 21 (Temurin).
3. Set up Android SDK & Gradle wrapper (`gradle-version: '9.3.1'`).
4. Run Unit Tests (`:app:testDebugUnitTest`).
5. Assemble Debug APK (`:app:assembleDebug`) and verify signature via `apksigner`.
6. Upload Debug APK artifact (`smart-ledger-debug-apk`).
7. Validate Release Signing Secrets (`RELEASE_KEYSTORE_BASE64`, etc.).
8. Assemble Signed Release APK (`:app:assembleRelease`) and verify signature via `apksigner`.
9. Upload Release APK artifact (`smart-ledger-release-apk`).
