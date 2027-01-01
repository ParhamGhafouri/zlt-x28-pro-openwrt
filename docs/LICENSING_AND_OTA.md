# Hardware Licensing, Encrypted OTA & Factory Reset Architecture

This document summarizes the commercial security, update, and recovery model used in **NiliaCore X28 Suite** for **ZLT X28** and **ZLT X28 Pro** 5G CPE routers.

---

## 1. Hardware-Bound Offline Licensing

- **Immutable Multi-Anchor Hardware Identity:** Each provisioned router derives a deterministic, human-readable **Hardware ID** (`NC-X28-XXXXXXXXXXXXXXXX`) from multiple hardware-level anchors unique to the physical device. Changing LAN/Wi-Fi MAC addresses in software does not alter the Hardware ID.
- **Offline Public-Key Verification:** Activation keys are digitally signed offline using asymmetric public-key cryptography and verified locally by a stripped, compiled ARM64 guard binary (`0 MB` idle RAM — invoked on demand, never a background memory hog). No cloud call-home is required to boot or operate offline.
- **Binary Activation States (`Licensed` / `Unlicensed`):**
  - **Licensed:** Full access to all NiliaCore X28 Suite cockpit views, RF tools, SIM & DNS Studio, Proxy Stability, SMS Hub, Telegram bot, and signed OTA updates.
  - **Unlicensed (e.g., cloned flash on another modem):** The web interface locks cleanly behind the **Device Activation Required** screen displaying the unit's Hardware ID and activation input, while interactive suite backends fail closed. Core Linux networking, LAN DHCP (`192.168.70.1`), and SSH remain reachable so a unit is never bricked.

---

## 2. Encrypted & Signed `.ncpkg` OTA Updates

All public software releases are distributed exclusively as **authenticated, encrypted `.ncpkg` bundles** alongside SHA-256 checksum manifests:

1. **Signature Verification First:** Before any decryption or file extraction happens, the router verifies the cryptographic signature over the package header and ciphertext against the embedded release public key. Tampered or unsigned archives are immediately rejected.
2. **Authenticated Decryption on Licensed Hardware:** Only a verified, licensed unit unpacks the encrypted payload atomically while preserving customer configurations (passwords, Wi-Fi keys, proxy nodes, quotas, SMS, and device license).
3. **1-Click Rollback & Dual-Slot A/B Safety:** Every OTA install creates a clean rollback point accessible directly in **`System → Update & License`**, backed by hardware **Dual-Slot A/B** boot slot health monitoring and PC-side recovery backup export.
4. **Resilient Connectivity:** Update checks automatically support direct cellular WAN, PassWall 2 proxy routing, or configurable mirror repositories.

---

## 3. Commercial NiliaCore Factory Reset

Both **`System → Backup / Flash Firmware → Perform reset`** and holding the rear physical **`RESET`** pinhole for **10 seconds** execute a commercial NiliaCore Factory Reset:

- **Preserved 100%:** `NiliaCore X28 Suite`, Obsidian-Gold / Champagne-Gold theme defaults, all pre-installed OpenWrt packages, and your **Hardware License** (replicated across redundant persistent storage outside the user overlay).
- **Wiped Cleanly to Factory Defaults:** Root password, SSH authorized keys, personal Wi-Fi SSIDs/keys (replaced by a unique per-unit factory WPA2 key and freshly randomized Guest Wi-Fi SSID + password), PassWall 2 user nodes/subscriptions, ProtonVPN credentials, per-client policies, bandwidth caps, SIM quota history, SMS inbox/contacts, Telegram tokens, DHCP static leases, and custom port forwards.

---

## 4. First-Time Provisioning & Activation Support

Stock **ZLT X28** and **ZLT X28 Pro** modems cannot install OpenWrt through the locked factory web interface. For initial hardware provisioning (including full factory RF/IMEI calibration backup) or device activation keys:

- **Telegram:** [@parhaam](https://t.me/parhaam)
- **Website:** [parham.id.ir](https://parham.id.ir)
- **LinkedIn:** [linkedin.com/in/parhaam](https://www.linkedin.com/in/parhaam/)
- **Email:** [parham@live.com](mailto:parham@live.com)
