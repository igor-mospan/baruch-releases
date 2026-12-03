# Security Policy

## Supported Versions

Baruch Studio follows immutable Semantic Versioning (`v0.x.y`). Published release tags and binary assets are never modified or overwritten in place; fixes always ship in a new version.

| Version | Supported |
| :--- | :--- |
| Latest published release ([`releases/latest`](https://github.com/igor-mospan/baruch-releases/releases/latest)) | Yes |
| Older `0.x` releases | No — upgrade to the latest release |

---

## Verifying Official Downloads and Trust Boundaries

1. **Official distribution source:** Download Baruch Studio binaries **only** from [`https://github.com/igor-mospan/baruch-releases/releases`](https://github.com/igor-mospan/baruch-releases/releases). Redistribution or mirroring of Baruch Studio binaries on third-party sites is unauthorized under [`LICENSE`](LICENSE).
2. **SHA-256 integrity check:** Every current release (`v0.4.3+`) publishes a `SHA256SUMS` file alongside `Baruch-Studio-<version>-mac-arm64.dmg` and `Baruch-Studio-<version>-mac-x64.dmg`. Always verify `shasum -a 256 -c SHA256SUMS --ignore-missing` before first installation.
3. **Ad-hoc bundle seal:** Current macOS releases are unsigned (not signed with an Apple Developer ID or notarized by Apple) and carry an ad-hoc Mach-O bundle integrity seal (`codesign --verify --deep --strict`).
4. **Checksum-only updater limitation:** Both manual `SHA256SUMS` checks and the built-in macOS updater verify transport integrity, exact asset size, SHA-256 digest, `com.baruchstudio.desktop` bundle identifier, version, and CPU architecture (`arm64` or `x86_64`). Note that SHA-256 detects corruption or asset mismatch, but does **not** provide an independent cryptographic signature guarantee if both the disk image and `SHA256SUMS` in a GitHub release were compromised simultaneously.

---

## Reporting a Vulnerability

If you discover a security or privacy vulnerability in Baruch Studio or its distribution packages, please report it **privately** using GitHub Private Vulnerability Reporting on this repository:

- **[Report a security vulnerability privately](https://github.com/igor-mospan/baruch-releases/security/advisories/new)**

Please include:
- Affected Baruch Studio version and macOS version / CPU architecture (`arm64` or `x64`),
- Clear step-by-step reproduction instructions using **synthetic data only**, and
- Expected vs. observed security impact.

### Strict Privacy Rule for Reports

**Never** attach or paste real personal names, contact details, congregation names, `.sqlite` databases, backups, exports, diagnostic logs, private PDF templates, credentials, machine home paths, or unredacted screenshots in any vulnerability report. Always reproduce issues using obviously synthetic placeholder data (for example, `example.com` or `example.invalid`).
