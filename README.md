<h1 align="center">MicroFitness (MicroFit) — Public Releases &amp; Transparency Hub</h1>

<p align="center">
  <strong>Signed Releases, Update Manifest, Security &amp; Privacy Transparency by <a href="https://microstudio.uk">MicroStudio</a></strong>
</p>

<p align="center">
  <a href="https://microfitness.microstudio.uk/"><img src="https://img.shields.io/badge/Website-microfitness.microstudio.uk-5CD9BE?style=flat-square" alt="MicroFitness Website" /></a>
  <a href="https://microfitness.microstudio.uk/coach/"><img src="https://img.shields.io/badge/Portal-User%2C%20Friends%20%26%20Coach-069375?style=flat-square" alt="MicroFitness Portal" /></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Releases-Latest-062A22?style=flat-square&amp;logo=android&amp;logoColor=white" alt="Latest Releases" /></a>
  <a href="https://microfitness.microstudio.uk/privacy.html"><img src="https://img.shields.io/badge/Privacy--First-UK%20GDPR-134E4A?style=flat-square" alt="UK GDPR Compliant" /></a>
</p>

This public repository is the official **distribution, update manifest, and security transparency hub** for **MicroFitness (MicroFit)** by **MicroStudio**. Application source code is maintained privately; this repository publishes:

- **Signed Android &amp; Wear OS Releases** (Universal APK, ABI-split APKs, Play Store `.aab`, and Wear OS APK) under [**Releases**](../../releases)
- **Automated Update Manifest** (`version.json`) attached to the latest release
- **Security Policy &amp; Responsible Disclosure:** [`SECURITY.md`](SECURITY.md)
- **Privacy &amp; Data-Flow Audit:** [`TRANSPARENCY.md`](TRANSPARENCY.md)
- **Live Firestore Security Rules (Read-Only Audit Copy):** [`firestore.rules`](firestore.rules)

---

## Official Links

- **Studio:** [MicroStudio (`microstudio.uk`)](https://microstudio.uk)
- **MicroFitness Website:** [https://microfitness.microstudio.uk/](https://microfitness.microstudio.uk/)
- **User, Friends &amp; Coach Web Portal:** [https://microfitness.microstudio.uk/coach/](https://microfitness.microstudio.uk/coach/)
- **Privacy Policy (UK GDPR / DPA 2018 / PECR):** [https://microfitness.microstudio.uk/privacy.html](https://microfitness.microstudio.uk/privacy.html)
- **Terms of Use &amp; MHRA General Wellness Notice:** [https://microfitness.microstudio.uk/terms.html](https://microfitness.microstudio.uk/terms.html)
- **Support:** [support@microstudio.uk](mailto:support@microstudio.uk) · **Privacy:** [privacy@microstudio.uk](mailto:privacy@microstudio.uk)

---

## Signing Certificate Verification (Android)

Official signed Android releases from MicroStudio are signed with our production RSA-2048 key:

- **DN:** `CN=MicroFit, O=MicroFit, L=London, C=GB`
- **SHA-256:** `A6:37:0A:06:C5:3D:DB:0A:ED:18:C0:A5:40:34:0A:76:69:E2:74:32:EE:AB:79:99:45:E3:93:F4:21:F3:61:43`

Verify any downloaded APK locally with:
```bash
apksigner verify --print-certs Universal-APK.apk
```

<p align="center">
  <strong>Copyright &copy; 2026 MicroStudio. All Rights Reserved.</strong>
</p>
