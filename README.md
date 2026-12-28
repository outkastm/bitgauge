# BitGauge for TerraMaster TOS 7 (`bitgauge-okm`)

**BitGauge** is a self-hosted, browser-based network speed test tool for measuring real-world throughput across your LAN, Wi-Fi, homelab, and VPN links — from under 1 Mbit/s over mobile VPN up to multi-gigabit LAN connections. It ships as a single stateless Rust binary with an embedded web interface, stores no results on the NAS, and makes zero outbound network calls.

> **Backend Dependency & Source Code:**  
> This package pairs the official upstream `bitgauge` binary with the TOS 7 Proxy Backend Daemon (`TOS7_PBD`):  
> 🔗 **[outkastm/TOS7_PBD](https://github.com/outkastm/TOS7_PBD)**

---

## Key Features

- **Honest Speed Measurements:** Measures steady-window download and upload throughput after warm-up, reports peaks separately, and measures idle/loaded latency over WebSockets.
- **Wide Link Range:** Scales automatically from slow mobile VPN links to multi-gigabit LAN connections.
- **Private & Stateless:** Zero server-side database, zero telemetry, and zero external requests; test history stays locally in your browser.
- **TOS 7 Integrated Management:** Built-in TOS 7 WebUI (`/bitgauge-okm/`) for service controls, YAML/environment configuration editing, and startup log viewing, plus authenticated Nginx reverse proxy access at `/bitgauge-webui/`.

---

## First-Time Setup & Access

- **BitGauge Speed Test UI:** Open `http://<NAS-IP>:8181/bitgauge-webui/` (or launch via the TOS 7 App Center icon `/bitgauge-okm/` and click **Web Interface**).
- **Login / Credentials:** BitGauge itself has no separate username or password. Access to `/bitgauge-webui/` and `/bitgauge-okm/` is protected behind your TerraMaster TOS 7 login session.
- **Configuration:** Default settings live in `/usr/local/bitgauge-okm/config/bitgauge-okm.yaml` and `/usr/local/bitgauge-okm/config/bitgauge-okm.env` (editable from the TOS 7 WebUI **Configuration** tab).

---

## Service Account & Folder Permissions

- **Application Directory:** `/usr/local/bitgauge-okm/`
- **Service Account:** Runs under the dedicated unprivileged system user and group `bitgauge-okm`.
- **Shared Folder Permissions:** BitGauge is completely stateless and operates in memory only — no shared NAS media or download folder permissions are required.

---

## Installation on TerraMaster TOS 7

1. **TOS 7 App Center (Online):** Search for **BitGauge** (`bitgauge-okm`) in App Center.
2. **Manual Installation:** Download the `.deb` package from [TMNASCommunity Downloads](https://tmnascommunity.eu/download/bitgauge) or the GitHub Releases page, open **App Center > Settings > Install App Manually**, and select the package.

---

## Support & License

- **Package Maintainer:** OutkastM ([TMNASCommunity](https://tmnascommunity.eu/download/bitgauge))
- **Upstream Project:** [leinardi/bitgauge](https://github.com/leinardi/bitgauge) (GPL-3.0-or-later)
- **Privacy & License Notice:** See `privacy_and_license_notice.md` inside the package.
