<div align="center" style="text-align: center;">
  <p><a href="README.md"><strong>English</strong></a> &nbsp;|&nbsp; <a href="README.fa.md"><strong>فارسی (Persian)</strong></a></p>
  <p><img src="docs/brand/niliacore-mark.svg" alt="NiliaCore X28 Suite Logo" width="112"></p>
  <h1 align="center" style="text-align: center;">NiliaCore X28 Suite for ZLT X28 &amp; ZLT X28 Pro</h1>
  <p align="center" style="text-align: center;">
    <strong>5G NR &amp; 4G LTE-A RF Studio &bull; PassWall 2 Iran Shunt &bull; Per-Device Policy Routing &bull; Hardware-Bound Encrypted OTA</strong><br>
    <em>Commercial-grade OpenWrt firmware suite engineered specifically for ZLT X28 and ZLT X28 Pro 5G Wi-Fi 6 CPE routers.</em>
  </p>
  <p align="center" style="text-align: center;">
    <a href="https://github.com/ParhamGhafouri/zlt-x28-pro-openwrt/releases/latest"><img alt="Latest Release v1.0.0" src="https://img.shields.io/badge/Release-v1.0.0-D9A436?style=flat-square&logo=github&logoColor=white"></a>&nbsp;<a href="docs/LICENSING_AND_OTA.md"><img alt="Encrypted Signed OTA" src="https://img.shields.io/badge/OTA-Signed%20%26%20Encrypted%20.ncpkg-107451?style=flat-square&logo=letsencrypt&logoColor=white"></a>&nbsp;<a href="#hardware-benchmarks"><img alt="OpenWrt 23.05.5" src="https://img.shields.io/badge/OpenWrt-23.05.5%20ARM64-00B5E2?style=flat-square&logo=openwrt&logoColor=white"></a>&nbsp;<a href="#hardware-benchmarks"><img alt="ZLT X28 / X28 Pro" src="https://img.shields.io/badge/Hardware-ZLT%20X28%20%2F%20X28%20Pro%205G-22252A?style=flat-square"></a><br><a href="https://t.me/parhaam"><img alt="Telegram @parhaam" src="https://img.shields.io/badge/Telegram-%40parhaam-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>&nbsp;<a href="https://parham.id.ir"><img alt="Website parham.id.ir" src="https://img.shields.io/badge/Website-parham.id.ir-D9A436?style=flat-square&logo=googlechrome&logoColor=white"></a>&nbsp;<a href="https://www.linkedin.com/in/parhaam/"><img alt="LinkedIn Parham Ghafouri" src="https://img.shields.io/badge/LinkedIn-parhaam-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>&nbsp;<a href="mailto:parham@live.com"><img alt="Email parham@live.com" src="https://img.shields.io/badge/Email-parham%40live.com-555555?style=flat-square&logo=maildotru&logoColor=white"></a>
  </p>
  <p align="center" style="text-align: center;">
    <sub><strong>Offline Hardware-Bound Licensing</strong> &bull; Zero Cloud Call-Home &bull; Dual-Slot A/B Boot Guard &bull; 100% Offline Persian RTL &amp; English LTR</sub>
  </p>
</div>

<p align="center">
  <strong>Explore:</strong>&nbsp;
  <a href="#why-upgrade-from-stock-firmware">Stock vs NiliaCore</a> &bull;
  <a href="#visual-feature-tour">Feature Tour (19 Screens)</a> &bull;
  <a href="#under-the-hood-engineering">Under the Hood</a> &bull;
  <a href="#hardware-benchmarks">Hardware &amp; Benchmarks</a> &bull;
  <a href="#security-licensing--factory-reset">Security &amp; OTA</a> &bull;
  <a href="#frequently-asked-questions">FAQ</a> &bull;
  <a href="#first-flash--licensing-contact">Get Provisioned</a>
</p>

> [!IMPORTANT]
> ### How to Get NiliaCore X28 Suite on Your ZLT X28 / ZLT X28 Pro (3-Step Commercial Onboarding)
>
> Stock **ZLT X28** and **ZLT X28 Pro** modems lock out custom firmware uploads in their factory web UI and store critical RF calibration &amp; IMEI data on internal flash. To guarantee zero bricks and lifetime upgradeability, onboarding follows three steps:
>
> 1. **Physical First-Flash &amp; Full Factory Backup:** Reach out via **Telegram ([@parhaam](https://t.me/parhaam))**, **[parham.id.ir](https://parham.id.ir)**, **[LinkedIn](https://www.linkedin.com/in/parhaam/)**, or **[parham@live.com](mailto:parham@live.com)** to arrange initial hardware provisioning — including a complete factory RF/IMEI calibration backup and Dual-Slot A/B safety setup.
> 2. **Hardware-Bound Offline Activation:** Your unit receives a cryptographically signed license bound strictly to its unique Hardware ID (`NC-X28-...`). Verification happens 100% offline with zero external servers or subscriptions.
> 3. **Ready Out-of-the-Box + Lifetime 1-Click Encrypted OTA:** From minute one, **PassWall 2 Iran Shunt**, **AdBlock Fast (`353k+` domains)**, **Wi-Fi 6 `HE80`**, **`irqbalance`**, **SIM Quota**, and **24h RF Logging** are pre-tuned and active. Simply paste your proxy subscription, enjoy automatic 1-click encrypted OTA updates from this repository, and safely use UI or rear-pinhole **Factory Reset** anytime without losing NiliaCore or your license.

---

## Why Upgrade from Stock Firmware?

The ZLT X28 and ZLT X28 Pro pack flagship **MediaTek T750 (MT6890)** 5G silicon, **Wi-Fi 6 AX3000**, and a **2.5 Gbps Ethernet** port—yet stock carrier firmware hides band/cell locking, drops Wi-Fi 6 channel width, lacks split-tunnel VPN routing, and offers zero ad-blocking or per-device control.

| Capability | Stock ZLT Firmware | NiliaCore X28 Suite |
| :--- | :--- | :--- |
| **5G NR (`n78` ENDC) &amp; 4G CA Control** | ❌ Hidden or locked by carrier | ✅ Live RSRP/RSRQ/SINR 24h chart, Band Lock, CA view, Priority `EARFCN + PCI` Cell Lock &amp; PLMN Scanner |
| **VPN &amp; Smart Iran Split-Tunneling** | ❌ None | ✅ Pre-configured **PassWall 2 Iran Shunt** (Ready-for-Proxy) + 1-min Direct-WAN failback watchdog + **ProtonVPN WireGuard** |
| **Per-Device Routing &amp; Bandwidth Caps** | ❌ All-or-nothing LAN | ✅ 1-click per-client **4-Mode Policy** (`Smart Shunt`, `Force VPN`, `Direct Iran`, `Pause`) + HTB/`fq_codel` Mbps shaper |
| **Smart-DNS / DoH &amp; Carrier TTL/MTU** | ❌ Basic ISP DNS only | ✅ 1-click **Cloudflare DoH**, **Shecan**, **Electro**, **Radar** + outbound **TTL/HL `64`/`65`** &amp; **TCP MSS `1420`** clamping |
| **Network-Wide Ad &amp; Tracker Blocking** | ❌ None | ✅ Single-instance **AdBlock Fast** (`353,000+` domains including PersianBlocker &amp; HaGeZi) saving `+35 MiB` RAM |
| **SIM Quota, Carrier Balance &amp; SMS OTP** | ❌ Bare SMS table, no quota | ✅ Flash-safe monthly SIM quota, Iranian carrier SMS/USSD balance inquiry, 1-click OTP copy &amp; Persian UCS-2 composer |
| **Isolated Guest Wi-Fi &amp; Offline QR** | ❌ Basic shared subnet | ✅ Strict `192.168.79.0/24` firewall isolation (LAN/LuCI/SSH blocked), Mbps cap, VPN toggle &amp; 100% offline SVG QR |
| **Wi-Fi 6 5 GHz Channel Width &amp; Tuning** | ❌ Drops to 20 MHz on auto | ✅ Locked non-DFS **Wi-Fi 6 `HE80` Ch 36 (`1201 Mbps` PHY)** + **`irqbalance`** across all 4 Cortex-A55 cores + `192 MiB LZ4 ZRAM` |
| **Bilingual Hardware-OS Interface** | ❌ Legacy dated carrier UI | ✅ **Obsidian-Gold Dark** &amp; **Champagne-Gold Light**, Dual-Mode Top/Side nav, full **Persian `فا` RTL** &amp; **English LTR** |
| **Safe Updates &amp; Brick-Proof Recovery** | ❌ Manual risky flashes | ✅ Signed &amp; encrypted `.ncpkg` OTA with rollback, **3-Min Safe Mode**, Dual-Slot A/B guard &amp; license-preserving Factory Reset |

---

## Visual Feature Tour

Every screenshot below was captured live from a provisioned ZLT X28 Pro running **NiliaCore X28 Suite v1.0.0** at `1440×900` (with personal IPs, MACs, and private proxy names sanitized).

### 1. Hardware-OS Cockpit, Dual Themes &amp; Native Persian RTL

<p align="center">
  <img src="docs/screenshots/01-login-gold.png" alt="NiliaCore Gold Login Screen with Architectural PCB Circuit and Constellation Background" width="940">
  <br>
  <em><strong>Flagship Login Gate:</strong> Obsidian-Gold hardware identity with our custom 38-trace architectural PCB circuit and ambient golden constellation mesh — rendered 100% offline with zero external CDN dependencies.</em>
</p>

<p align="center">
  <img src="docs/screenshots/02-overview-dark-top.png" alt="NiliaCore Live Connectivity Cockpit — Obsidian Gold Dark Top Navigation" width="940">
  <br>
  <em><strong>Live Connectivity Cockpit (`Status → Overview`):</strong> Top 4-Hop live network path strip, 60-second dual-channel WAN throughput waveform, 5G ENDC / 4G CA vitals, PassWall 2 exit node &amp; SIM Quota summary, 6-sensor hardware thermal telemetry, and real-time CPU/RAM/Flash gauges.</em>
</p>

<p align="center">
  <img src="docs/screenshots/02b-overview-wifi-ports-clients.png" alt="Overview Lower Section — Wi-Fi 6 Radios, Inline 2.5G LAN Port Matrix, Active Clients and Device Info" width="940">
  <br>
  <em><strong>Wi-Fi 6 Radios, Inline `2.5G` + `LAN 1–3` Port Matrix &amp; Active Clients:</strong> Instant view of dual-band Wi-Fi 6 (`HE80 Ch 36 · 1201M` + `2.4 GHz Ch 11`), physical Ethernet link speeds, per-client routing mode pills, Guest QR shortcut, and collapsible Device Info strip.</em>
</p>

<p align="center">
  <img src="docs/screenshots/03-overview-light-side.png" alt="Champagne-Gold Light Mode with Collapsible Side Panel Navigation" width="460">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/04-overview-fa-rtl.png" alt="Native Persian RTL Mode with Self-Hosted Vazirmatn Typography" width="460">
  <br>
  <em><strong>Left:</strong> Warm Champagne-Gold Light Mode paired with the collapsible Side Panel shell. &nbsp;<strong>Right:</strong> 1-click native <strong>Persian (`فا` RTL)</strong> layout with self-hosted <code>Vazirmatn</code> typography, properly mirrored topbar/cards, and <code>dir="ltr"</code> tabular numerals.</em>
</p>

---

### 2. 5G NR / 4G LTE Signal &amp; RF Advisor Studio

Full baseband visibility and radio engineering tools built directly into **`Status → Signal & RF Advisor`** — no SSH commands or external Windows tools required.

<p align="center">
  <img src="docs/screenshots/05-rf-advisor-band-cell-lock.png" alt="Signal and RF Advisor — 24h Signal History, 5G NR n78 and 4G LTE Band Lock, Multi-Cell Lock and PLMN Scanner" width="940">
  <br>
  <em><strong>Signal &amp; RF Advisor:</strong> RAM-buffered 24-hour RSRP/RSRQ/SINR trend graph (`~14 KB` RAM, zero SIM usage), live Carrier Aggregation readout, interactive <strong>5G NR (`n78`) &amp; 4G LTE Band Lock</strong> toggles, priority multi-entry <strong>`EARFCN + PCI` Cell Lock</strong>, and on-demand nearby tower / PLMN scanner.</em>
</p>

* **Priority Multi-Cell Lock (`EARFCN + PCI`):** Lock onto your cleanest, least-congested local cell towers with ordered fallback priority—eliminating tower-bouncing latency spikes during gaming or video calls.
* **2-Stage Automated 5G `n78` + 4G CA Tower &amp; Band Auto-Tune (`x28-autotune`):** Automatically pauses PassWall 2 for pure direct carrier testing (with guaranteed automatic resume when finished), benchmarks candidate FDD/TDD + **5G `n78` Carrier Aggregation** presets and `EARFCN + PCI` towers under mid-load traffic with a live progress bar + **Run-in-Background** mode, and locks the fastest serving cell.
* **Carrier Aggregation &amp; 5G ENDC Visibility:** Inspect serving band, secondary aggregated carriers, RSRP/RSRQ/SINR signal grades, and apply band locks cleanly without breaking cellular recovery.
* **Automatic 24h RF Telemetry:** Enabled out-of-the-box in RAM (`~14 KB`) with safe periodic persistence so SPI-NAND flash wear stays near zero.

---

### 3. SIM &amp; DNS Studio — Quota, Carrier Balance, Smart-DNS, TTL/MTU &amp; 4-Mode Policy Routing

Everything related to your SIM plan, DNS privacy/gaming resolvers, cellular packet policy, and per-device traffic rules lives in one unified two-column studio (**`SIM & Routing → SIM & DNS Studio`**).

<p align="center">
  <img src="docs/screenshots/06-sim-dns-studio.png" alt="SIM and DNS Studio — Monthly Data Quota, Carrier Balance, 1-Click Smart-DNS, Carrier TTL and Per-Device 4-Mode Policy Routing" width="940">
  <br>
  <em><strong>SIM &amp; DNS Studio:</strong> Monthly cellular quota tracker, Iranian carrier SMS/USSD balance inquiry, 1-click Smart-DNS &amp; DoH switcher, outbound Carrier TTL/HL (`64`/`65`) + TCP MSS clamping, and per-client 4-mode routing + Mbps bandwidth caps.</em>
</p>

* **Per-Client 4-Mode Policy Routing:** Switch any phone, laptop, Apple TV, or PlayStation between **`Smart Shunt`** (Iran Direct + Global VPN), **`Force VPN`** (all traffic through tunnel), **`Direct Iran`** (zero-overhead gaming/local bypass using your selected Smart-DNS), or **`Pause`** (instant internet pause for kids/devices) — backed directly by kernel `ipset` + `nftables` rules.
* **1-Click Smart-DNS &amp; Encrypted DoH:** Instant switching between **`Auto ISP`**, **`Cloudflare DoH`** (encrypted DNS), **`Shecan`**, **`Electro`**, and **`Radar Game`** without dropping your cellular WAN session or breaking AdBlock Fast.
* **Carrier TTL/HL Mangling &amp; Auto-MTU:** One-click outbound IPv4 TTL / IPv6 Hop-Limit normalization (`Off / 64 / 65`) plus automatic `1420`-byte TCP MSS clamping to prevent fragmented-packet stalls on cellular networks.
* **Flash-Safe SIM Quota &amp; Carrier Balance:** Tracks monthly upload/download volume in RAM (flushing to flash only every 6 hours or `>= 2 GiB`) and auto-detects Iranian operators (`Irancell`, `MCI`, `Rightel`, `Shatel`, `Zitel`, `MobinNet`, `HiWEB`) for free inbox parsing or 1-click SMS/USSD inquiry.

---

### 4. RF &amp; Local Wi-Fi 6 / 2.5G LAN Speed Bench

Measure real local Wi-Fi 6 and `2.5GbE` Ethernet throughput directly between your client device and the router—zero SIM data consumed—in **`Network → RF & Speed Bench`**.

<p align="center">
  <img src="docs/screenshots/07-rf-speed-bench.png" alt="RF and Local Speed Bench — 356 Mbps Live Oscilloscope, Session Benchmark Runs and Native iPerf3 Server" width="940">
  <br>
  <em><strong>RF &amp; Local Speed Bench:</strong> Authenticated multi-stream HTTP download/upload/jitter oscilloscope (shown measuring <code>356.2 Mbps</code> down / <code>131.6 Mbps</code> up over live LAN/Wi-Fi), automatic <strong>Session Benchmark Runs</strong> history, live RF card, and on-demand <strong>Native iPerf3 Server</strong> with 30-minute auto-stop and LAN-only binding.</em>
</p>

---

### 5. PassWall 2 Iran Shunt, Proxy Stability Leaderboard, ProtonVPN &amp; AdBlock QoS

<p align="center">
  <img src="docs/screenshots/08-passwall2-shunt-ready.png" alt="PassWall 2 Pre-Enabled Iran Shunt Ready for Proxy" width="460">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/09-proxy-stability.png" alt="Proxy Stability Real-Media Leaderboard and Sticky Primary Failover" width="460">
  <br>
  <em><strong>Left:</strong> <strong>PassWall 2</strong> arrives pre-enabled in <code>Iran Shunt (Ready for Proxy)</code> mode (zero bundled credentials — paste your subscription and go) with 1-minute automatic Direct-WAN failback watchdog. &nbsp;<strong>Right:</strong> <strong>Proxy Stability</strong> benchmarks every proxy against real Instagram &amp; YouTube media endpoints in parallel and pins <code>#1 Primary + 2 Standby</code> failover nodes.</em>
</p>

<p align="center">
  <img src="docs/screenshots/10-proton-wireguard.png" alt="ProtonVPN and WireGuard Shunt Integration" width="460">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/11-adblock-qos.png" alt="AdBlock Fast 353k Domains and fq_codel Anti-Bufferbloat QoS" width="460">
  <br>
  <em><strong>Left:</strong> Native <strong>ProtonVPN &amp; WireGuard</strong> client manager wired cleanly into PassWall 2's Iran Shunt split-tunnel. &nbsp;<strong>Right:</strong> Single-instance <strong>AdBlock Fast</strong> blocking <code>353,000+</code> ad, tracker &amp; malware domains (HaGeZi + PersianBlocker) alongside <code>fq_codel</code> WAN anti-bufferbloat QoS.</em>
</p>

* **True Direct-WAN Failback &amp; Silent Sandbox (`port 10799`) Auto-Recovery (`x28-pw2-watchdog`):** Stock ZLT firmware's `x28_killswitch` blackholes both domestic and global internet whenever a VPN drops. NiliaCore neutralizes it and probes real end-to-end **HTTP `204` over `socks5h`** (never relying on fake TCP pings that lie under DPI/TLS throttling). If the active tunnel dies, the watchdog fails over to pinned **Standby `#1` / `#2`** nodes first, then seamlessly falls back to Direct Cellular WAN (`SIGHUP`ing `dnsmasq` with `0s` AdBlock downtime and flushing stale `conntrack` flows), while **silently probing your proxy every 60 seconds inside an isolated RAM sandbox (`port 10799`)** to switch back to PassWall 2 automatically the instant it recovers.
* **Zero-Interruption Real-Media Proxy Benchmarker (`sockopt.mark=255`) + Sticky Primary Anti-Ban + Shecan SNI Rescue:** Isolated benchmark workers (`ports 21101+`) tagged with `sockopt.mark=255` test up to **32 nodes in parallel** against real **Instagram Reels &amp; YouTube** media streams without dropping active LAN/Wi-Fi sessions. Instead of round-robin load-balancing (which triggers constant country-hopping security alerts on Google, banks, and Instagram), NiliaCore pins **1 Sticky Primary + 2 Standby Failovers** and bundles **`x28-shecan-rescue`** anti-SNI-poisoning recovery.
* **Direct ProtonVPN SRP API Login, 1-Year Offline Key Reuse &amp; Multi-Subnet Auto-Hunt (`x28-wg-shunt`):** Authenticates directly over Proton's SRP protocol—your password is **never stored on disk**—caches a **1-year offline WireGuard key** for instant zero-login server rotations, and performs **multi-subnet endpoint auto-hunting** to route around ISP WireGuard IP blocks.

---

### 6. Isolated Guest Wi-Fi QR, 5G SMS &amp; OTP Hub, Telegram Bot &amp; Safe Mode

<p align="center">
  <img src="docs/screenshots/12-guest-wifi-qr.png" alt="1-Click Isolated Guest Wi-Fi with Offline SVG QR Code" width="460">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/13-sms-hub-otp.png" alt="5G SMS and SIM Hub with 1-Click OTP Extraction and Persian UCS-2" width="460">
  <br>
  <em><strong>Left:</strong> <strong>Isolated Guest Wi-Fi (`192.168.79.0/24`)</strong> with AP client isolation, strict firewall blocking LAN/LuCI/SSH, Mbps speed cap, PassWall 2 toggle, randomized SSID/password rotation, and 100% offline SVG QR code. &nbsp;<strong>Right:</strong> <strong>5G SMS &amp; SIM Hub</strong> with automatic 1-click OTP extraction, GSM-7 &amp; Persian UCS-2 composer, Phone Book, and webhook forwarding.</em>
</p>

<p align="center">
  <img src="docs/screenshots/14-telegram-bot.png" alt="Zero-Idle-RAM Telegram Bot and Proactive Router Alerts" width="460">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/15-diagnostics-safemode.png" alt="Dual-Mode Network Diagnostics and 3-Minute Safe Mode Dead-Man Switch" width="460">
  <br>
  <em><strong>Left:</strong> <strong>Telegram Bot &amp; Instant Alerts</strong> (`0 MB` idle RAM, cron-driven) forwarding SIM OTP codes, thermal warnings, new-device joins, and remote status/reboot/speed commands. &nbsp;<strong>Right:</strong> <strong>Dual-Mode Diagnostics</strong> (Ping/Traceroute/Nslookup over Direct WAN or Proxy) with the topbar <strong>3-Minute Safe Mode</strong> auto-revert safety guard active.</em>
</p>

---

### 7. Encrypted OTA, Live Theme Customization &amp; Hardware Activation Gate

<p align="center">
  <img src="docs/screenshots/16-update-license-recovery.png" alt="System Update, Hardware License and Dual-Slot A/B Boot Recovery" width="460">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/17-theme-settings.png" alt="NiliaCore Theme Settings — Accent, Dual-Mode Nav and Circuit Constellation Engine" width="460">
  <br>
  <em><strong>Left:</strong> <strong>System → Update &amp; License</strong> showing active Hardware License status, 1-click signed &amp; encrypted <code>.ncpkg</code> OTA updates with rollback, Dual-Slot A/B health, and PC recovery backup export. &nbsp;<strong>Right:</strong> Live <strong>NiliaCore Theme Settings</strong> controlling Dark/Light mode, Gold/custom accents, Top vs Side navigation, page width slider, and the <code>Circuit &amp; Constellation</code> background engine.</em>
</p>

<p align="center">
  <img src="docs/screenshots/18-activation-gate.png" alt="Commercial Hardware-Bound Offline Device Activation Gate" width="760">
  <br>
  <em><strong>Zero-Brick Hardware Licensing Gate:</strong> If flash storage is cloned onto an unlicensed modem, the suite locks cleanly behind the offline Activation Gate while keeping Linux networking, LAN DHCP (<code>192.168.70.1</code>), and SSH reachable so hardware is never bricked.</em>
</p>

---

## Under-the-Hood Engineering &amp; Smart Utilities

Beyond the visible dashboards, **NiliaCore X28 Suite** solves dozens of subtle embedded-Linux, cellular, and daily-use edge cases automatically:

* **SIM Storage Auto-Drain (Zero Missed OTPs):** Standard SIM cards fill up at 20–50 messages and silently reject new incoming banking/2FA SMS. NiliaCore automatically drains incoming messages off the SIM into router storage so your SIM inbox never overflows.
* **Dedicated Guest Wi-Fi Join Telegram Alerts:** Receive an instant Telegram alert whenever a new device joins the isolated Guest VLAN (`192.168.79.0/24`)—separate from trusted home LAN join notifications.
* **Cron-Backed Scheduled Wake-on-LAN (`0 MB` Idle RAM):** Built-in **`Sat–Wed`** (Iranian workweek) and **`Mon–Fri`** presets wake office workstations or home servers on schedule without keeping a single resident daemon in memory.
* **Ghost-Free Live Client Detection:** Replaces OpenWrt's stale DHCP lease tables by correlating real-time Wi-Fi `iwinfo assoclist` stations with active wired bridge FDB entries—so Overview and SIM &amp; DNS Studio show **only genuinely connected devices**.
* **Cloudflare DDNS &amp; Quiet-Hours LED Night Scheduler:** Built-in Cloudflare API dynamic DNS updates plus an automated quiet-hours LED schedule that turns off front-panel indicator lights overnight and restores them at dawn.
* **Single-Dnsmasq Architecture &amp; SPI-NAND Wear Protection:** Eliminates duplicate 355k-domain blocklist loading (`+35 MiB` saved RAM) and buffers quota/RF telemetry in RAM with smart 6h/12h flushes and SHA-256 unchanged-skip updates (`>95%` SPI-NAND write reduction).

---

## Hardware &amp; Benchmarks

| Specification | ZLT X28 / ZLT X28 Pro Running NiliaCore X28 Suite |
| :--- | :--- |
| **SoC &amp; Modem** | MediaTek T750 (`MT6890`), Quad-Core ARM Cortex-A55 @ 2.0 GHz + Integrated 5G NR Sub-6 (`n78` ENDC) &amp; 4G LTE-A CA |
| **Wi-Fi 6 &amp; Ethernet** | MediaTek `MT7915` Dual-Band AX3000 (5 GHz locked `HE80 Ch 36 · 1201 Mbps` PHY + 2.4 GHz `HT40 Ch 11`) + `2.5GbE` + 3× `1GbE` LAN |
| **Memory Headroom** | `628 MiB` RAM + `192 MiB LZ4 ZRAM` — **`~260 MiB` free RAM** even with PassWall 2 + AdBlock Fast (`353k+` domains) + `collectd` active |
| **Single-Dnsmasq RAM Win** | Eliminated duplicate 355k AdBlock loading across DNS instances, freeing **`+35 MiB`** continuous RAM |
| **SPI-NAND Flash Longevity** | **`>95%` write reduction** via RAM-buffered quota/RF telemetry, 6h/12h smart flushes, and SHA-256 unchanged-skip blocklist refreshes |
| **CPU Interrupt Balancing** | **`irqbalance`** enabled out-of-the-box across all 4 Cortex-A55 cores for `ccmni`, `MT7915`, and `2.5GbE` interrupts |
| **Zero-Idle-RAM Services** | License Guard (`niliacore-guard` stripped ARM64) &amp; Telegram Bot consume **`0 MB` idle RAM** when not actively invoked |
| **Measured Local Speed Bench** | **`356+ Mbps` down / `131+ Mbps` up** verified live via authenticated HTTP multi-stream oscilloscope + native `iPerf3` server |

---

## Security, Licensing &amp; Factory Reset

Full architectural details are documented in [**`docs/LICENSING_AND_OTA.md`**](docs/LICENSING_AND_OTA.md) and [**`CHANGELOG.md`**](CHANGELOG.md):

* **Zero Public Source or Secret Exposure:** All release artifacts are published exclusively as **cryptographically signed and encrypted `.ncpkg` packages** with matching `.sha256` checksums.
* **Hardened Default Network Posture:** `uhttpd`, `dnsmasq`, `dropbear`, and `iPerf3` are strictly isolated from cellular WAN (`nonwildcard`), CGI/RPC endpoints enforce authenticated LuCI sessions + Origin checks, `UPnP`/`ttyd` ship disabled by default, and serial console login is hardened.
* **Commercial License-Preserving Factory Reset:** Both UI **`Perform reset`** and holding the physical rear **`RESET`** pinhole for **10 seconds** cleanly wipe all user credentials, Wi-Fi passwords, proxy nodes, SMS, and quotas—generating a unique per-unit factory Wi-Fi key and randomized Guest Wi-Fi credentials—while preserving 100% of **NiliaCore X28 Suite** and your **Hardware License**.

---

## Frequently Asked Questions

<details>
<summary><strong>Does NiliaCore X28 Suite work on both ZLT X28 and ZLT X28 Pro?</strong></summary>

Yes. Both **ZLT X28** and **ZLT X28 Pro** share the MediaTek T750 (`MT6890`) 5G platform and are fully supported by **NiliaCore X28 Suite**.
</details>

<details>
<summary><strong>Can I flash NiliaCore myself through the stock ZLT web panel?</strong></summary>

No. The factory ZLT web interface rejects third-party firmware images and does not back up carrier RF/IMEI partitions. Initial installation requires physical provisioning so your factory calibration data is backed up safely and Dual-Slot A/B recovery is prepared. After that, all future upgrades happen with 1 click over encrypted OTA inside **`System → Update & License`**.
</details>

<details>
<summary><strong>Does licensing require internet access or a monthly subscription?</strong></summary>

Neither. Licensing is a one-time hardware-bound activation verified **100% offline** via public-key cryptography inside the router. Your modem boots and runs indefinitely even with zero external internet access.
</details>

<details>
<summary><strong>Does the firmware include built-in VPN servers or subscriptions?</strong></summary>

No. **PassWall 2** arrives pre-configured in **`Iran Shunt (Ready for Proxy)`** mode with zero personal or third-party proxy credentials bundled. You paste your own VLESS/VMess/Trojan/Shadowsocks subscription or WireGuard/ProtonVPN configuration, and Iranian sites bypass automatically while global traffic routes through your chosen proxy.
</details>

<details>
<summary><strong>What happens if I press the rear physical Reset button?</strong></summary>

Holding the rear `RESET` button for 10 seconds triggers **NiliaCore Factory Reset**: all personal settings, Wi-Fi keys, proxy nodes, and SMS are wiped back to a fresh, ready-to-use NiliaCore baseline, while **NiliaCore X28 Suite** and your **Hardware License** remain 100% intact.
</details>

---

## First-Flash &amp; Licensing Contact

<div align="center">
  <p><strong>Engineered by Parham Ghafouri</strong></p>
  <p>
    <a href="https://t.me/parhaam"><img alt="Telegram @parhaam" src="https://img.shields.io/badge/Telegram-%40parhaam-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>&nbsp;
    <a href="https://parham.id.ir"><img alt="Website parham.id.ir" src="https://img.shields.io/badge/Website-parham.id.ir-D9A436?style=flat-square&logo=googlechrome&logoColor=white"></a>&nbsp;
    <a href="https://www.linkedin.com/in/parhaam/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-parhaam-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>&nbsp;
    <a href="mailto:parham@live.com"><img alt="Email" src="https://img.shields.io/badge/Email-parham%40live.com-555555?style=flat-square&logo=maildotru&logoColor=white"></a>
  </p>
  <p><em>If you find NiliaCore X28 Suite useful, please consider giving this repository a <strong>⭐ Star on GitHub</strong> to follow upcoming releases!</em></p>
</div>
