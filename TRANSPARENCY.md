# MicroFitness Architecture & Data-Flow Transparency

**MicroFitness (MicroFit)** by **MicroStudio** is engineered to be **offline-first, privacy-respecting, and independently auditable**. This document explains exactly how your fitness and nutrition data is stored, synced, and protected.

## 1. On-Device Local-First Storage
- **No Account Required:** Every core feature — workout logging, adaptive TDEE &amp; macro strategy, barcode scanning, local food cache, recipes, widgets, and Wear OS / watchOS companion sync — runs 100% locally on your device.
- **Encrypted Local Database:** Local application state is stored in private app storage protected by OS hardware-backed encryption (AES-256-GCM / Android Keystore &amp; iOS Data Protection).

## 2. Optional Cloud Sync (`europe-west1` Firestore &amp; Auth)
- **Strictly Opt-In:** Cloud sync only activates if you explicitly sign in (Google or Email/Password).
- **Least-Privilege Firestore Rules:** The exact security rules governing `users/`, `coaches/`, `friends/`, and `billing/` are published in [`firestore.rules`](firestore.rules) in this repository for public verification:
  - Athletes own their `users/{uid}/microfit/state_v1` document — coaches and friends can **never** read your private state.
  - Coach and Friend stats sharing is strictly opt-in, scoped to sanitized summary documents, and revocable in one tap.
  - Billing &amp; AI quota entitlements (`users/{uid}/billing/entitlements`) are read-only for the authenticated owner and strictly server-managed.
- **One-Tap Permanent Erasure:** Selecting **Delete All Data &amp; Reset App** in Settings permanently deletes your local database, cloud Firestore documents, Firebase Auth account, and synced Health Connect records.

## 3. Third-Party Services &amp; Data Sources
- **Open Food Facts:** Barcode and packaged food lookups query [Open Food Facts](https://world.openfoodfacts.org/terms-of-use) (`ODbL 1.0` / `DbCL 1.0`; images `CC BY-SA`) with local on-device caching to minimise network requests.
- **Health Connect / Apple HealthKit:** Strictly opt-in with granular per-category permissions. Health data is never used for advertising or sold to third parties.
- **Zero Telemetry &amp; Zero Data Selling:** MicroStudio does not sell, rent, or broker user fitness, weight, or nutrition data.

## 4. Legal &amp; Contact
- **UK GDPR / DPA 2018 / PECR Privacy Policy:** https://microfitness.microstudio.uk/privacy.html
- **Terms &amp; MHRA Non-Medical Wellness Notice:** https://microfitness.microstudio.uk/terms.html
- **Security Disclosures:** See [`SECURITY.md`](SECURITY.md)
- **Contact:** support@microstudio.uk · privacy@microstudio.uk
