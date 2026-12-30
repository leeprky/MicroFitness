# MicroFitness Architecture &amp; Data-Flow Transparency

**MicroFitness - Macro &amp; Gym Tracker** (`MicroFit`) by **MicroStudios (`MicroStudiosUK Limited`)** is engineered to be **offline-first, privacy-respecting, and independently auditable**. This document explains how your fitness and nutrition data is stored, synced, and protected across Android, Wear OS, iOS, watchOS, and the Web Coach Portal.

## 1. On-Device Local-First Storage
- **No Account Required:** Core features (workout logging, adaptive TDEE &amp; macro strategy, barcode scanning, bundled UK CoFID foods, Food Quality Checker, Specialty Diet &amp; UK 14 allergen checks, recipes, widgets, and Wear OS / watchOS companion sync) run 100% locally on your device.
- **Encrypted Local Database:** Local application state is stored in private app storage protected by OS hardware-backed encryption (Android Keystore AES-256-GCM and iOS Data Protection / Keychain).

## 2. Optional Cloud Sync (`europe-west1` Firestore &amp; Auth)
- **Strictly Opt-In:** Cloud sync only activates if you sign in (Google, Sign in with Apple, or Email/Password). MicroFitness account creation is **16+ only**.
- **Least-Privilege Firestore Rules:** The exact security rules governing `users/`, `usernames/`, `coaches/`, `friends/`, `billing/`, `ai_quota/`, `activation_codes/`, and `billing_customers/` are published in [`firestore.rules`](firestore.rules) in this repository for public verification:
  - **Private User State &amp; Monthly Sync Chunks:** Athletes own their `users/{uid}/microfit/state_v1` snapshot and `users/{uid}/sync_chunks/{chunkId}` monthly history documents (capped under 900 KB per chunk). Coaches and friends can **never** read your private state or sync chunks.
  - **Custom Usernames (`usernames/`):** Optional lowercase handles (`^[a-z0-9_]{3,20}$`) are owner-controlled, support authenticated prefix discovery capped at `limit <= 20` with zero PII, and are released immediately when you delete your account.
  - **Coaching (`coaches/` &amp; `directives/`):** Athlete telemetry in `coaches/{coachUid}/clients/{clientUid}` is written strictly by the athlete with granular per-metric `respectsSharing` and `consentChange` enforcement. Coaches cannot alter athlete telemetry directly and can only read metrics you choose to share. Coaches send structured `directives/` (`macro_targets`, `workout_plan`, `coach_note`), and athletes can respond with status updates or a `clientReply` (up to 500 characters).
  - **Friends (`friends/`):** Friend lookups (`friend_codes`, verified `friend_email_lookup`), mutual `friend_requests`, `users/{uid}/friends/{friendUid}` edges, and `friend_stats/{uid}` summaries require mutual acceptance and enforce granular opt-in sharing toggles with `sharingRevision` protection.
  - **Server-Managed Billing &amp; Quotas (`billing/` &amp; `ai_quota/`):** `users/{uid}/billing/{docId}` and `users/{uid}/ai_quota/{docId}` are single-document `get`-only for the authenticated owner with all client writes denied. `activation_codes/{codeHash}` and `billing_customers/{bindingId}` deny all client reads and writes and are accessible exclusively to server Admin SDK workflows.
- **One-Tap Permanent Erasure:** Selecting **Delete All Data &amp; Reset App** in Settings permanently deletes your local database, cloud Firestore documents, claimed `usernames` handle, linked coach/friend records, Firebase Auth account, and synced Health Connect records.

## 3. Third-Party Services &amp; Data Sources
- **UK CoFID &amp; Open Food Facts:** Generic British staple foods are bundled locally from UK CoFID (`OGL v3.0`). Branded barcode and nutrition lookups query [Open Food Facts UK](https://world.openfoodfacts.org/terms-of-use) (`ODbL 1.0` / `DbCL 1.0`; images `CC BY-SA 3.0`) with local on-device caching to minimise network requests.
- **Dietary &amp; Allergen Disclaimer:** Always check the physical packaging before eating. Database entries change without notice. Not a medical device.
- **Health Connect / Apple HealthKit:** Strictly opt-in with granular per-category permissions. Health data is never used for advertising or sold to third parties.
- **Zero Data Selling &amp; Web Font Privacy:** MicroStudios does not sell, rent, or broker user fitness, weight, or nutrition data, uses zero screen-recording analytics, self-hosts typography (`Google Sans Flex`, OFL 1.1) with no external Google Fonts CDN calls in production web apps, and ships native ads disabled by default (`adsEnabled = false`).

## 4. Legal &amp; Contact
- **UK GDPR / DPA 2018 / PECR Privacy Policy:** [https://microfitness.uk/privacy.html](https://microfitness.uk/privacy.html)
- **Terms &amp; MHRA Non-Medical Wellness Notice:** [https://microfitness.uk/terms.html](https://microfitness.uk/terms.html)
- **Accessibility Statement:** [https://microfitness.uk/accessibility](https://microfitness.uk/accessibility)
- **Security Disclosures:** [`SECURITY.md`](SECURITY.md)
- **Licences &amp; Attributions:** [`LICENSES.md`](LICENSES.md)
- **Contact:** [contact@microstudio.uk](mailto:contact@microstudio.uk) · [support@microstudio.uk](mailto:support@microstudio.uk) · [privacy@microfitness.uk](mailto:privacy@microfitness.uk)
