# Baruch Studio — Official Public Releases

This repository is the **official public release archive and update endpoint** for **Baruch Studio**, a local-first macOS desktop workspace for managing structured congregation records, service groups, assignments, monthly and annual reports, meeting attendance, cleaning schedules, correspondence, and meeting protocols.

> **Repository scope:** Application source code is maintained in a private repository. This public repository stores only official distributable release packages, SHA-256 checksum manifests, release notes, and public legal/security notices. GitHub Issues, Wiki, Projects, and Actions are intentionally disabled here.

---

## Download

- **[Latest public release](https://github.com/igor-mospan/baruch-releases/releases/latest)**
- **[All public releases](https://github.com/igor-mospan/baruch-releases/releases)**

Current releases require **macOS 13 (Ventura) or later** and publish separate native disk images for Apple Silicon and Intel Macs:

| Release asset | Target Mac architecture | Purpose |
| :--- | :--- | :--- |
| `Baruch-Studio-<version>-mac-arm64.dmg` | Apple Silicon (`M1` / `M2` / `M3` / `M4`+) | Native `arm64` macOS disk image |
| `Baruch-Studio-<version>-mac-x64.dmg` | Intel (`x86_64`) | Native `x64` macOS disk image |
| `SHA256SUMS` | Both (`arm64` & `x64`) | SHA-256 checksums for download verification |
| `RELEASE_NOTES.md` | All users | Curated version release notes and installation caveats |

Windows, Linux, ZIP, and universal macOS packages are not currently published.

---

## 1. Verify Download Integrity (`SHA256SUMS`)

Before opening a downloaded disk image, download `SHA256SUMS` from the same release entry and verify the SHA-256 digest in **Terminal**:

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Or compute the digest of a single file directly and compare it against `SHA256SUMS`:

```sh
shasum -a 256 ~/Downloads/Baruch-Studio-<version>-mac-<arm64|x64>.dmg
```

Do **not** install or launch the package if the checksum does not match.

---

## 2. Install and Launch on macOS

Current macOS packages are unsigned (sealed with an ad-hoc bundle integrity signature) and are not notarized with an Apple Developer ID.

On modern macOS (**macOS Sequoia 15+** and **macOS Tahoe 26+**), Finder `Control-click → Open` no longer bypasses Gatekeeper for quarantined unsigned apps. Approve the first launch once in **System Settings → Privacy & Security**:

1. **Install to Applications:** Open the downloaded `.dmg`, drag **`Baruch Studio.app`** into **`Applications`** (`/Applications`), and **eject** the disk image before launching (do not run the app directly from the mounted read-only disk image).
2. **Trigger first-launch prompt:** Open **`Baruch Studio`** from **`Applications`**. When macOS displays **`“Baruch Studio” Not Opened`**, click **`Done`** (`Готово` / `Готово`) — **do NOT click `Move to Bin` / `Move to Trash`** (`Переместить в Корзину` / `Перемістити у смітник`).
3. **Approve in Privacy & Security:** Open **Apple menu → System Settings** (`Системные настройки` / `Системні параметри`), select **`Privacy & Security`** (`Конфиденциальность и безопасность` / `Приватність і безпека`), **scroll down** to the **`Security`** (`Безопасность` / `Безпека`) section, and click **`Open Anyway`** (`Открыть в любом случае` / `Усе одно відкрити`).
   *(The `Open Anyway` button remains visible for ~1 hour after a blocked launch; if it is not shown, open `Baruch Studio` from `Applications` once more and click `Done`.)*
4. **Confirm & authenticate:** Click **`Open Anyway`** in the confirmation dialog and authenticate with **Touch ID** or your **Mac administrator password**.

After this one-time approval, **Baruch Studio** opens normally from `Applications`, Spotlight, or the Dock.

### Fallback for restricted macOS policies

Only if a managed macOS policy hides **`Open Anyway`** *after* you have verified `SHA256SUMS`, you can clear the quarantine attribute on `/Applications/Baruch Studio.app` directly:

```sh
xattr -dr com.apple.quarantine "/Applications/Baruch Studio.app"
open "/Applications/Baruch Studio.app"
```

Do not use `sudo`, and never disable Gatekeeper globally.

---

## 3. Updating Baruch Studio

- **In-app updater (`Settings → About → Update and restart`):** Official builds check only the latest stable release in `igor-mospan/baruch-releases` (without sending any local congregation or user data), download the matching `arm64` or `x64` disk image and `SHA256SUMS`, verify byte size, SHA-256 digest, `com.baruchstudio.desktop` bundle identifier, version, and executable architecture, replace the app atomically with automatic rollback protection, and preserve Gatekeeper approval automatically (no repeat **`Open Anyway`** prompt).
- **Manual `.dmg` upgrade:** Replacing `Baruch Studio.app` in `Applications` from a newly downloaded `.dmg` leaves all databases, backups, settings, and templates under `~/Library/Application Support/Baruch Studio` untouched, and repeats the one-time **`Privacy & Security → Open Anyway`** approval for the newly downloaded bundle.

See [`SECURITY.md`](SECURITY.md) for details on checksum verification and the current unsigned updater trust model.

---

## Privacy and Local-First Data

- **100% local storage:** Operational databases, automatic/manual backups, settings, and imported templates remain exclusively on your local storage (`~/Library/Application Support/Baruch Studio` by default on macOS). The author does not operate a hosted database or collect user telemetry.
- **No bundled third-party form templates:** Proprietary or external PDF form templates (such as `S-1`, `S-21`, `S-88`, or `S-10`) are **not** bundled or distributed with Baruch Studio. Users supply and manage their own local PDF templates on their own devices.

---

## License and Legal Disclaimer

Baruch Studio is proprietary freeware (`Copyright © 2026 Igor Mospan. All rights reserved.`). Official unmodified binary releases may be downloaded, installed, and used free of charge under the terms of [`LICENSE`](LICENSE). Unpacking, reverse engineering, modifying, creating derivative works, or redistributing the application or modified builds is prohibited except where expressly permitted by mandatory law or separate open-source licenses for bundled third-party components.

- **Provided "AS IS":** Provided without warranties or conditions of any kind; the author assumes no liability for damages, defects, calculation errors, or data loss to the maximum extent permitted by law.
- **User responsibility:** Users act as the sole custodian and controller of their local records and are solely responsible for verifying the accuracy of all records, reports, protocols, letters, and exports, maintaining secure backups, and complying with applicable data-protection laws (including GDPR).
- **Independent unofficial project:** Baruch Studio is an independent software project and is **not** affiliated with, sponsored by, endorsed by, or an official product of any religious organization, branch office, corporation, or legal entity.

See [`LICENSE`](LICENSE) for the full End-User License Agreement, [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for open-source attributions covering bundled runtime components, and [`SECURITY.md`](SECURITY.md) for security reporting guidelines.
