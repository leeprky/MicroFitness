# Security Policy: MicroFitness - Macro & Gym Tracker

MicroFitness (`MicroFit`) by **MicroStudios (`MicroStudiosUK Limited`)** handles personal fitness, biometric, bodyweight, workout, and dietary nutrition metrics across Android, Wear OS, iOS, watchOS, and the Web Coach Portal. Every storage, authentication, cloud, and network boundary is engineered around the **OWASP Mobile Application Security Verification Standard (MASVS)** and **UK GDPR / Data Protection Act 2018 (DPA 2018)** privacy-by-default principles.

---

## Supported Versions

| Version | Platform Scope | Security Updates |
| :--- | :--- | :--- |
| **`v2.3.x` (Latest `v2.3.0`)** | Android (`:app`), Wear OS (`:wear`), iOS, watchOS & Web Coach Portal | Actively supported |
| `< 2.3.0` | Earlier releases | Upgrade to `v2.3.0` or newer |

---

## OWASP MASVS Security Architecture

### 1. Data Storage & Backup Hardening (`MASVS-STORAGE`)
- **Offline-First Hardware-Backed Encryption:** By default, MicroFitness operates 100% locally on your device without requiring an account. Primary on-device fitness records (`microfit.db`), sensitive session tokens, and optional personal Gemini API keys are protected via **Android Keystore AES-256-GCM** on Android and **iOS Data Protection / Keychain** on Apple platforms.
- **Unencrypted Cloud & ADB Backup Exclusions:** `AndroidManifest.xml` enforces `android:allowBackup="false"` alongside explicit `data_extraction_rules.xml` and `backup_rules.xml` policies excluding `microfit.db`, `microfit_food_cache.db` (including `-wal` and `-shm` write-ahead journals), and shared preference stores from unencrypted OS cloud backups and device-to-device transfers.
- **Credential Stripping & Release Log Hygiene:** Optional personal API keys are stripped on-device prior to cloud account synchronisation, Google Drive app-folder backup, AI Coach prompt construction, or JSON/CSV export. Release builds suppress diagnostic health and PII logging.

### 2. Network, Transport & Attestation Controls (`MASVS-NETWORK` & `MASVS-AUTH`)
- **Strict TLS 1.2+ / Zero Cleartext HTTP:** Enforces `network_security_config.xml` (`cleartextTrafficPermitted="false"`, system trust anchors only) paired with `android:usesCleartextTraffic="false"` and Apple App Transport Security defaults.
- **HTTPS Scheme & Redirect Verification:** Outbound requests (including Open Food Facts v3.6 barcode/search queries, product thumbnail fetches, connected AI Coach requests, and `version.json` / `.apk` self-update downloads) validate `https://` schemes across redirects and reject untrusted or non-HTTPS targets.
- **App Integrity & Attestation:** Connected cloud sync and hosted AI services verify client authenticity using hardware-backed **Google Play Integrity** and **Firebase App Check** attestation to protect backend endpoints against tampering, replay, and automated abuse.
- **Hardened Optional Authentication:** Supports Google Sign-In, Sign in with Apple (`OAuthProvider("apple.com")`), and Email & Password authentication over verified links, while preserving full air-gapped local functionality when unauthenticated. Email-keyed coach and friend lookups in Firestore require a verified email claim (`email_verified == true`).

### 3. Code Integrity, Build & Input Sanitization (`MASVS-CODE` & `MASVS-RESILIENCE`)
- **R8 Shrinking & Obfuscation:** Official Android release builds enforce `isMinifyEnabled = true`, `isShrinkResources = true`, and `isDebuggable = false` with strict R8 keep rules for serialization and security boundaries.
- **Input, Import & Cache Validation:** Barcode inputs, deep links, external URLs, and imported JSON/CSV files are sanitized against formula injection, malformed schemas, and non-finite (`NaN` / `Infinity`) numeric values. Cached food thumbnails are decoded and downsampled off the main thread with automatic 0-byte/corrupt file eviction.
- **Verified Self-Update Installer:** Direct GitHub builds download architecture-matched `.apk` updates over verified HTTPS into scoped cache storage and validate archive header bytes prior to invoking Android's system package installer via `FileProvider`. Store-targeted builds disable direct self-installation at compile time.

### 4. Privacy & UK GDPR Controls (`MASVS-PRIVACY`)
- **Zero Proprietary Telemetry:** MicroFitness operates zero proprietary analytics, crash-profiling, or ad-targeting servers and never sells, rents, or brokers personal or special-category health data.
- **Explicit Opt-In Connected Services & PECR Ad Controls:**
  - Optional encrypted cloud account sync is hosted in **`europe-west1` (Belgium, EEA)** under UK Adequacy / IDTA safeguards.
  - Connected **Actionable AI Coach** and **AI Meal Photo** prompts transmit only an anonymised fitness snapshot (never your email address, display name, account identifier, or personal API key).
  - Ads default to off (`adsEnabled = false`) on both Android and iOS. When enabled, optional banner ads request prior UK/EEA consent via **Google UMP** (PECR Reg. 6), default to `npa=1` non-personalised mode if declined, never receive health or workout attributes, never appear inside active workouts, food logging, barcode scanning, or watches, and perform **zero ad SDK initialization** while disabled.
- **Statutory Data Portability & True Account + Cloud Erasure (UK GDPR Arts. 15, 17 & 20):**
  - **Data Portability:** Export full machine-readable **JSON** archives or **Workout / Weight / Nutrition CSV** spreadsheets anytime from **Settings**.
  - **Permanent Local + Cloud + Auth Deletion:** Triggering **Settings -> Delete All Data & Reset App** atomically cancels scheduled alarms, clears widgets and Watch state, wipes local encrypted databases and food caches, permanently deletes **cloud database account records** in `europe-west1` (and immediately releases any claimed custom username in `usernames`), clears private **Google Drive `appDataFolder` backups**, and permanently deletes the **authentication account**.
- Read the [MicroFitness Privacy Policy](https://microfitness.uk/privacy.html) and [Terms of Use](https://microfitness.uk/terms.html) for complete regulatory disclosures. MicroFitness account creation is **16+ only**.

---

## Reporting a Vulnerability

Please **do not** disclose suspected security or privacy vulnerabilities in public GitHub issues, pull requests, or Discord channels, and do not post public exploits prior to coordinated remediation.

1. **Coordinated Email Disclosure:** Send a confidential report to **[contact@microstudio.uk](mailto:contact@microstudio.uk)** (for support or privacy queries, contact **[support@microstudio.uk](mailto:support@microstudio.uk)** or **[privacy@microfitness.uk](mailto:privacy@microfitness.uk)**).
2. **What to Include:**
   - Affected MicroFitness release version (for example `v2.3.0`) and target surface (Android phone app, Wear OS companion, iOS app, watchOS companion, Web Coach Portal, cloud sync boundary, or release artifact)
   - Step-by-step reproduction instructions or proof-of-concept
   - Estimated security or privacy impact (local storage, transport, authentication/sync isolation, input parsing, etc.)
3. **Response & Remediation Targets:**
   - **Acknowledgement:** Within **72 hours** of submission
   - **Triage & Remediation Plan:** Within **7 days**
   - **Coordinated Release:** Patched release published alongside a security note crediting the reporter (unless anonymity is requested)

---

Copyright (c) 2026 MicroStudiosUK Limited (MicroStudios). All rights reserved.
