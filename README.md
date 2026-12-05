# SafeCircle — Signed Android Release Distribution

Official release artifact distribution repository for **SafeCircle — Family Safety & Emergency Network** by **Codeifyy Solutions**.

## Important Notice

- This repository is **distribution-only** and hosts only approved Android release packages, cryptographically signed update-manifest.json files, detached Ed25519 signatures, SHA-256 checksums, and release notes via **GitHub Releases**.
- **No proprietary source code, credentials, environment files, or private signing keys** are stored in this repository.
- Every SafeCircle Android release manifest is cryptographically signed with **Ed25519 (RFC 8032)** and verified on-device before any download or installation is permitted:
  - Expected Package ID: `com.codeifyy.safecircle`
  - Embedded Manifest Verification Key SHA-256: `be50ccc0b1b988f2614288d3756a4a195a89d6e75224c10b5ab129914885bd3f`
  - Downgrades, expired manifests, unsigned/draft manifests, and mismatched APK signatures are strictly rejected on-device.
  - Installation is automatically deferred whenever an Emergency SOS incident or Watch Over Me session is active.

## Releases

Approved releases are published exclusively on the [GitHub Releases](https://github.com/atharazad786/SafeCircle-Releases/releases) page. Draft or internal development pre-releases are not offered to end-user devices.

© Codeifyy Solutions. All rights reserved.