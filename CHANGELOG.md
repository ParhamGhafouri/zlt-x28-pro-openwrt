# Changelog — NiliaCore X28 Suite

## v1.0.0 — Flagship Commercial Release (ZLT X28 & ZLT X28 Pro)

### Visual Identity & Bilingual Hardware-OS Shell
- **Obsidian-Gold Dark & Champagne-Gold Light:** Flagship hardware-OS palette with warm gold-infused card surfaces, crisp dark ink on gold actions, Gold `[N]` SVG/raster iconography, and live `NiliaCore Theme Settings`.
- **Circuit & Constellation Background Engine:** Integrated the architectural 38-trace PCB circuit (`Nilia Circuit`) and GPU-friendly ambient golden constellation mesh (`Circuit & Constellation` default) across both Login and authenticated views, with automatic pause when hidden or under reduced-motion preferences.
- **Dual-Mode Navigation & Bilingual RTL/LTR:** Seamless switch between **Top Navigation** (`1320px` balanced layout + width slider) and **Collapsible Side Panel**, plus 1-click **English (LTR) ↔ Persian `فا` (RTL)** with self-hosted `Vazirmatn` typography and mirrored RTL brand/header ordering.

### Connectivity Cockpit, RF Engineering & SIM Studio
- **Live Connectivity Cockpit (`Status → Overview`):** 4-hop live network path strip, 60-second dual-channel throughput waveform, 5G NR (`n78` ENDC) & 4G LTE CA vitals, 6-sensor hardware thermal bars, CPU/RAM/Flash gauges, Wi-Fi 6 status, and inline `2.5G` + `LAN 1–3` port matrix with per-client routing badges.
- **SIM & DNS Studio (`SIM & Routing → SIM & DNS Studio`):** Flash-safe Monthly SIM Data Quota, auto-detected Iranian Carrier Balance check (free inbox parser, SMS shortcodes & live USSD), **Per-Client 4-Mode Policy Routing** (`Smart Shunt`, `Force VPN`, `Direct Iran`, `Pause`) with per-device Mbps caps, **1-Click Smart-DNS / DoH** (`Auto ISP`, `Cloudflare DoH`, `Shecan`, `Electro`, `Radar`), and **Carrier TTL/HL (`64`/`65`) + Auto-MTU MSS Clamping**.
- **Signal & RF Advisor & Speed Bench:** 24-hour RAM-buffered RSRP/RSRQ/SINR history (enabled by default), live Carrier Aggregation display, interactive **5G NR (`n78` ENDC) & 4G LTE Band Lock**, priority multi-entry **`EARFCN + PCI` Cell Lock**, live PLMN scanner, authenticated local Wi-Fi 6 / `2.5G` LAN throughput bench with **Session Benchmark Runs**, and on-demand `iPerf3` server (30-min auto-stop).

### Out-of-the-Box Smart Performance & Cold-Boot Hardening
- **PassWall 2 Iran Shunt Ready-for-Proxy:** Pre-enabled out-of-the-box with zero bundled credentials (`Iran Direct + AdsBlock`, direct fallback until user pastes a subscription), paired with 1-minute Direct-WAN failback watchdog and automatic `iran_shunt` pinning from Proxy Stability.
- **Full Wi-Fi 6 5 GHz `HE80` + `irqbalance` + RRD Telemetry:** Explicit non-DFS 5 GHz Wi-Fi 6 `HE80` (`Channel 36 · 1201 Mbps` PHY), 4-core `irqbalance` enabled by default, `collectd` RRD step fix (`RRARows=120`, zero RRD errors), and clean early-boot LAN DHCP sequencing.

### Resilient VPN, Guest Wi-Fi, SMS Hub & Telegram Bot
- **PassWall 2 Iran Shunt & Proxy Stability:** Built-in Iran Direct split-tunneling, 1-minute automatic direct-WAN failback & recovery watchdog, Shecan SNI rescue, parallel Instagram/YouTube real-media proxy benchmarker with Sticky Primary failover, ProtonVPN WireGuard integration, and single-instance `AdBlock Fast` (`353k+` domains, `+35 MiB` free RAM).
- **1-Click Isolated Guest Wi-Fi (`192.168.79.0/24`):** Strict LAN/LuCI/SSH firewall isolation, speed cap, PassWall 2 toggle, per-reset random SSID & WPA2 credentials, and 100% offline SVG QR code.
- **5G SMS & SIM Hub + Zero-Idle-RAM Telegram Bot:** 1-click OTP extraction, GSM-7/Persian UCS-2 composer, Phone Book, Webhooks/API, and cron-driven Telegram remote control & proactive router alerts.

### Security, Hardware Licensing, Encrypted OTA & Factory Reset
- **Hardware-Bound Offline Licensing & Activation Gate:** Multi-anchor hardware identity (`NC-X28-...`), offline public-key verification, full-UI **Device Activation Required** lock gate on unlicensed/cloned hardware, and fail-closed suite RPC/CGI gating.
- **Encrypted & Signed `.ncpkg` OTA (`System → Update & License`):** 1-click verified updates with instant rollback and Dual-Slot A/B boot recovery + PC-side backup export.
- **Commercial NiliaCore Factory Reset & Safe Mode:** 3-minute dead-man's switch Safe Mode, unique per-unit factory Wi-Fi key & randomized Guest credentials on reset, preserving 100% of `NiliaCore X28 Suite` and your Hardware License across both UI and 10s rear-pinhole resets.
- **Hardened Default Posture:** Authenticated CGI/RPC endpoints, WAN-isolated management/DNS services, `ttyS0` login hardening, and `>95%` SPI-NAND flash write reduction.
