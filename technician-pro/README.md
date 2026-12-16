# BLS Technician Pro — channel stable

`stable.json` is the public version manifest for BLS Technician Pro only (`com.bls.technicianpro`). It is separate from BLS POS releases. No application source, licenses or workshop/customer data are published here.

Current baseline: **v1.0.0 · Build 2026.12**. This manifest advertises version information only; it does not claim an installer is available.

For a future release, publish and test its downloadable package first, then update `version` (or a higher numeric dotted `build` for the same version), `notes` and `releaseUrl`. The release URL must be HTTPS. BLS checks this file when automatic checks are enabled, displays a notification for a newer version/build, and lets the user open its release page. It does not install software automatically.

Manifest endpoint: `https://raw.githubusercontent.com/adminbengkellaptop-jpg/BLS-POS-Updates/main/technician-pro/stable.json`.

Do not publish synthetic test versions as actual releases. The app rejects another app ID, a non-stable channel or invalid version/link data.
