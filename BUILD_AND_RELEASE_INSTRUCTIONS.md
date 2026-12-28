# Accountant Pro - Build and Release Instructions

## Project Overview
- **App Name:** Accountant Pro
- **Application ID:** `com.aistudio.smartledger.k7m2qx`
- **Firebase Project ID:** `gen-lang-client-0693162533`
- **Tech Stack:** Kotlin, Jetpack Compose, Room SQLite, Firebase Firestore, Firebase Authentication (Google Sign-In), Firebase AI Logic (Gemini API).

---

## 1. Debug APK Build & Verification
- **Artifact:** `./app/build/outputs/apk/debug/app-debug.apk`
- **File Size:** ~103 MB
- **SHA-256 Hash:** `e7ef1052f353f6cbd6c63442d1a9e09ba804bec9d64d2130b5927880c7a7d889`
- **Command to Build:**
  ```bash
  ./gradlew :app:assembleDebug
  ```

---

## 2. Release Build & Signing Blocker
- **Target:** Release APK & Google Play App Bundle (AAB).
- **Blocker:** The build system requires the original authorized production keystore file (`newaccountantpro.keystore`) to sign release artifacts. As per security policies, we do not generate replacement production keys.
- **How to Build Release (when keystore is provided):**
  1. Place `newaccountantpro.keystore` in the root directory.
  2. Run:
     ```bash
     ./gradlew :app:assembleRelease :app:bundleRelease
     ```

---

## 3. Project Source Backup
- **Artifact:** `smart-ledger-source-backup.zip`
- **File Size:** ~1.1 MB
- **SHA-256 Hash:** `5116c343da39840eb11d46973b4afee454035b04c1c95229e864585c355b73e3`
- **Contents:** Complete Kotlin source code, Room database models, DAO/repositories, UI screens, Gradle configuration files, and Firebase security rules.
