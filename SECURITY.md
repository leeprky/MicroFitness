# Security Policy — MicroFit: Lift & Macros

MicroFit handles personal fitness, biometric, bodyweight, workout, and dietary nutrition metrics. Every storage, authentication, cloud, and network boundary is engineered around the **OWASP Mobile Application Security Verification Standard (MASVS)** and **UK GDPR / Data Protection Act 2018 (DPA 2018)** privacy-by-default principles.

---

## Supported Versions

| Version | Platform Scope | Security Updates |
| :--- | :--- | :--- |
| **`2.0.x` (Latest)** | Android (`:app`) & Wear OS (`:wear`) | Actively supported |
| `< 2.0.0` | All earlier releases | Upgrade to `v2.0.0` or newer |

---

## OWASP MASVS Security Architecture

### 1. Data Storage & Backup Hardening (`MASVS-STORAGE`)
- **Offline-First Hardware-Backed Encryption:** By default, MicroFit operates 100% locally on your device without requiring an account. Primary on-device fitness records (`microfit.db`), sensitive session tokens, and optional personal Gemini API keys are protected via **Android Keystore AES-256-GCM** encryption.
- **Unencrypted Cloud & ADB Backup Exclusions:** `AndroidManifest.xml` enforces `android:allowBackup="false"` alongside explicit `data_extraction_rules.xml` and `backup_rules.xml` policies excluding `microfit.db`, `microfit_food_cache.db` (including `-wal` and `-shm` write-ahead journals), and shared preference stores from unencrypted OS cloud backups and device-to-device transfers.
- **Credential Stripping & Release Log Hygiene:** Optional personal API keys are stripped on-device prior to cloud account synchronisation, Google Drive app-folder backup, AI Coach prompt construction, or JSON/CSV export. Release builds suppress diagnostic health and PII logging.

### 2. Network, Transport & Attestation Controls (`MASVS-NETWORK` & `MASVS-AUTH`)
- **Strict TLS 1.2+ / Zero Cleartext HTTP:** Enforces `network_security_config.xml` (`cleartextTrafficPermitted="false"`, system trust anchors only) paired with `android:usesCleartextTraffic="false"`.
- **HTTPS Scheme & Redirect Verification:** Outbound requests — including Open Food Facts v3.6 barcode/search queries, product thumbnail fetches, connected AI Coach requests, and `version.json` / `.apk` self-update downloads — validate `https://` schemes across redirects and reject untrusted or non-HTTPS targets.
- **Google Play Integrity & App Check Attestation:** Connected cloud sync and hosted AI services verify client authenticity using hardware-backed **Google Play Integrity** attestation to protect backend endpoints against tampering, replay, and automated abuse.
- **Hardened Optional Authentication:** Supports Google Sign-In, Email & Password, and **Passwordless Email Magic Link** authentication over verified Android App Links (`autoVerify="true"`), while preserving full air-gapped local functionality when unauthenticated.

### 3. Code Integrity, Build & Input Sanitization (`MASVS-CODE` & `MASVS-RESILIENCE`)
- **R8 Shrinking & Obfuscation:** Official release builds enforce `isMinifyEnabled = true`, `isShrinkResources = true`, and `isDebuggable = false` with strict R8 keep rules for serialization and security boundaries.
- **Input, Import & Cache Validation:** Barcode inputs, deep links, external URLs, and imported JSON/CSV files are sanitized against formula injection, malformed schemas, and non-finite (`NaN` / `Infinity`) numeric values. Cached food thumbnails are decoded and downsampled off the main thread with automatic 0-byte/corrupt file eviction.
- **Verified Self-Update Installer:** Direct GitHub builds download architecture-matched `.apk` updates over verified HTTPS into scoped cache storage and validate archive header bytes prior to invoking Android's system package installer via `FileProvider`. Store-targeted builds disable direct self-installation at compile time.

### 4. Privacy & UK GDPR Controls (`MASVS-PRIVACY`)
- **Zero Proprietary Telemetry:** MicroFit operates zero proprietary analytics, crash-profiling, or ad-targeting servers and never sells, rents, or brokers personal or special-category health data.
- **Explicit Opt-In Connected Services & PECR Ad Controls:**
  - Optional encrypted cloud account sync is hosted in **`europe-west1` (Belgium, EEA)** under UK Adequacy / IDTA safeguards.
  - Connected **Actionable AI Coach** and **AI Meal Photo** prompts transmit only an anonymised fitness snapshot — never your email address, display name, account identifier, or personal API key.
  - Optional banner ads request prior UK/EEA consent via **Google UMP** (PECR Reg. 6), default to `npa=1` non-personalised mode if declined, never receive health or workout attributes, and perform **zero ad SDK initialization** when the free **Show Ads** toggle is disabled in Settings.
- **Statutory Data Portability & True Account + Cloud Erasure (UK GDPR Arts. 15, 17 & 20):**
  - **Data Portability:** Export full machine-readable **JSON** archives or **Workout / Weight / Nutrition CSV** spreadsheets anytime from **Settings**.
  - **Permanent Local + Cloud + Auth Deletion:** Triggering **Settings → Delete All Data & Reset App** atomically cancels scheduled alarms, clears Glance widgets and Wear OS state, wipes local encrypted databases and food caches, permanently deletes **cloud database account records** in `europe-west1` and private **Google Drive `appDataFolder` backups**, and permanently deletes the **authentication account** (with immediate cloud/local data wipe and guided re-authentication if a stale session requires recent-login confirmation to finalize credential removal).
- Read [`docs/PRIVACY.md`](docs/PRIVACY.md) and [`docs/TERMS.md`](docs/TERMS.md) for complete regulatory disclosures.

---

## Reporting a Vulnerability

Please **do not** disclose suspected security or privacy vulnerabilities in public GitHub issues or discussions.

1. **Private Vulnerability Advisory (Preferred):** Submit a confidential report via [**GitHub Security → Report a vulnerability**](https://github.com/leeprky/MicroFit/security/advisories/new).
2. **What to Include:**
   - Affected MicroFit release version (e.g., `v2.0.0`) and target surface (Android phone app, Wear OS companion, cloud sync boundary, or release artifact)
   - Step-by-step reproduction instructions or proof-of-concept
   - Estimated security or privacy impact (local storage, transport, authentication/sync isolation, input parsing, etc.)
3. **Response & Remediation Targets:**
   - **Acknowledgement:** Within **72 hours** of submission
   - **Triage & Remediation Plan:** Within **7 days**
   - **Coordinated Release:** Patched release published alongside a security advisory crediting the reporter (unless anonymity is requested)

---

Copyright © 2026 MicroFit (leeprky). All rights reserved.
