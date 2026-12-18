# ABSyncs SP (v1.0.5)

**Know your connection. Tune what you can. No ads in the app.**

ABSyncs SP is a Windows desktop application for internet speed measurement, local network and latency diagnostics, Cloudflare WARP route comparison, and selected Windows QoS controls.

> ABSyncs SP contains no in-app advertising. The optional M-Lab NDT7 provider is disclosed before use. Results depend on the selected endpoint and your network; QoS and DSCP cannot guarantee lower game latency.

## Download & Release Metadata

Get the Windows x64 installer from the [latest GitHub Release](https://github.com/Owalid-Mez/ABSyncs-SP/releases/latest):

- **Product:** `ABSyncs SP`
- **Description:** `ABSyncs SP Speed Test and Network Optimizer`
- **Version:** `1.0.5` (`1.0.5.0`)
- **Publisher:** `ABSyncs Software` ([absyncs.xyz](https://absyncs.xyz))
- **Copyright:** `© 2026 ABSyncs Software. All rights reserved.`
- **Installer (Windows x64):** `ABSyncs-SP-Setup-1.0.5.exe`
- **SHA-256:** `AF82CFB4D2617B0E270F5C503EA6B14693D74979E055D0CB41EEF3DE24ED2D68`

The release builds a self-contained Windows x64 application (with the official signed WinDivert x64 driver bundled for the optional Hotspot Traffic Shaper), so installing a separate .NET runtime is not required. Setup requests administrator approval because selected Windows QoS, TCP tuning, route-metric, and WinDivert shaping operations require elevation. It shows the optional M-Lab data-use disclosure before installation and does not auto-launch the app when finished.

## User guides

- [English User Guide (Plain-language visual walkthrough)](USER-GUIDE-EN.md) — explains every screen and technical term (Latency, Jitter, Bufferbloat, DSCP, SQM, WARP, NAT, Traceroute) with screenshots.
- [English User Guide (docs mirror)](docs/USER-GUIDE-EN.md)
- [دليل الاستخدام باللغة العربية (شرح مبسط بالصور)](docs/USER-GUIDE-AR.md)
- [English guide on absyncs.xyz](https://absyncs.xyz/absyncs-sp-guide)

## What it does

- **Speed testing:** Measures download, upload, idle latency, jitter, and live throughput with Cloudflare or optional M-Lab NDT7.
- **Live PC traffic overview:** Displays a live graph of this PC's active internet adapter download and upload rates, plus tray tooltip and menu rates when minimized to the system tray during gaming.
- **Cloudflare WARP routing & comparison:**
  - Automatically finds `warp-cli.exe` via `PATH` or standard Cloudflare WARP install folders.
  - Shows live WARP connection state (`Connected` / `Disconnected`), active tunnel mode (`Full tunnel`, `DNS-only`, or `Proxy`), and protocol (`WireGuard` / `MASQUE`).
  - Provides direct **Connect WARP**, **Disconnect WARP**, and **Refresh status** controls without leaving the optimizer.
  - Compares **Direct vs WARP** against Cloudflare Edge (`1.1.1.1:443`), regional cloud endpoints (Frankfurt, Paris, London, Virginia, Singapore), or a custom `host[:port]`.
  - Runs 1 warmup probe + 7 TCP probes per path to measure median latency, jitter, and probe reliability, keeping Direct unless WARP reduces median latency by at least `2 ms` (or breaks a tight tie with `> 5 ms` lower jitter).
- **One-Click Gamer Optimization:** Simple 1-click optimization for normal users (`Optimize for Gaming`) that backs up and tunes Windows multimedia network throttling (`NetworkThrottlingIndex`), MMCSS Gaming scheduler priority, immediate TCP acknowledgments (`TcpAckFrequency=1` / `TCPNoDelay=1`) on active adapters, adapter power-saving disable (`*EEE` / Green Ethernet where exposed), optional game DSCP `46 (EF)` priority + unmatched upload shield, and measures **honest Before vs After ping & jitter** (completely reversible with **Restore Windows defaults**).
- **Windows Hotspot & Traffic Shaper (WinDivert):** Legitimate gateway management using **Windows Mobile Hotspot** (`NetworkOperatorTetheringManager`, defaulting to SSID `absyncsSP` with customizable WPA2/WPA3 password and a live **Wi-Fi QR code featuring the centered ABSyncs palm logo** exportable as PNG) or a reversible **Dual-NIC NAT gateway** (`New-NetNat` + `IPEnableRouter`), paired with a real **WinDivert (`WINDIVERT_LAYER_NETWORK_FORWARD`) Traffic Shaper** that rate-limits connected Hotspot/NAT devices' download & upload Mbps while prioritizing small UDP gaming/voice packets and TCP ACKs. Stops and unloads `WinDivert64.sys` immediately when turned off.
- **Network diagnostics:** Checks adapter health, background traffic across active gateway interfaces, DNS response time, packet loss, bidirectional download + upload bufferbloat, and traceroute hops.
- **Flexible App Priority & Bandwidth Control:** Pick any running app or `.exe` (games, Zoom, Teams, Discord, OBS, or work tools) to add multiple priority DSCP rules (`EF 46`, `AF41 34`, `AF31 26`, or custom `0–63`), limit outbound upload speeds for multiple background apps, or cap all other unmatched apps on this PC while keeping priority apps exempt. All preferences persist across launches, and **Packet loss**, **Route trace**, and **Direct vs WARP** can share the same selected target server.
- **Route & Tray Automation:** Compares local IPv4 adapter paths with metric backup/restore, and monitors the selected game or work app (including League of Legends client executables) for automatic tray mode.
- **Hardware summary:** Detects CPU, physical GPU, RAM, motherboard/BIOS, drives, and network adapters.

## Important limits

- Speed test latency is measured to the selected test service, not directly to a game match server.
- Direct vs WARP comparison requires Cloudflare WARP in full tunnel mode (`1.1.1.1 with WARP`); DNS-only (`DoH`) and local Proxy modes do not tunnel game traffic system-wide.
- Windows QoS and DSCP markings only help when Windows and compatible network equipment honor them. Routers or ISPs may ignore, rewrite, or strip DSCP markings.
- The background application limit controls outbound upload traffic via Windows QoS; it does not cap arbitrary incoming downloads.
- **No ARP spoofing:** ABSyncs SP does not spoof gateway/ARP packets to impersonate a router on a LAN. In Hotspot or Dual-NIC NAT mode, other devices must connect explicitly to this PC's Mobile Hotspot or secondary LAN port and use it as their real gateway.
- **WinDivert Hotspot Shaper & Anti-Cheat Notice:** Hotspot download & upload traffic shaping uses the bundled signed `WinDivert64.sys` packet driver (LGPLv3 / GPLv2+). Clicking **Stop Shaper (Unload driver)** or closing ABSyncs SP stops and unloads the driver cleanly. Because some strict kernel anti-cheats (such as Riot Vanguard, FACEIT AC, or EAC) object to loaded packet-divert drivers while playing on the same PC, turn off the Hotspot Shaper before launching protected matches on that same machine (or run the Hotspot gateway on a separate PC).
- **Honest Ping Improvement Limits:** Windows QoS, TCP ACK tuning, and background upload caps stop local bufferbloat spikes and OS queuing overhead, and Cloudflare WARP can significantly lower ping on poor ISP routes, but no desktop software can guarantee `-10%` lower idle ping when your ISP direct route is already near physical speed-of-light minimum.
- Network checks can be affected by ICMP filtering, firewall rules, endpoint availability, and background activity.

## Build from source

Requirements: Windows, .NET 10 SDK, and Inno Setup 6 (for the installer).

Build and verify:

```powershell
dotnet build ABSyncs.SP.csproj -c Release
```

Build the self-contained Windows x64 installer and refresh `README-GITHUB-RELEASE.md` with the generated SHA-256:

```powershell
.\build-release.ps1
```

The upload-only GitHub asset is written to:

```text
release/github-assets-v1.0.5/ABSyncs-SP-Setup-1.0.5.exe
```

## Repository layout

- `MainWindow.xaml` and `MainWindow.xaml.cs` — main window shell, navigation, English/Arabic localization, speed test UI, live traffic graph, and system tray mode.
- `NetworkOptimizerWindow.xaml` and `NetworkOptimizerWindow.xaml.cs` — Network Optimizer view, QoS controls, route preference UI, WARP controls, and diagnostic results.
- `HardwareWindow.xaml` and `HardwareWindow.xaml.cs` — hardware specifications view.
- `WarpService.cs` — Cloudflare WARP CLI discovery, status/mode inspection, toggling, and Direct vs WARP endpoint comparison.
- `GamerOptimizationService.cs` — one-click Windows TCP/MMCSS/NIC power latency optimization with full backup/restore and honest Before/After measurement.
- `HotspotShaperService.cs` — WinDivert (`WINDIVERT_LAYER_NETWORK_FORWARD`) bidirectional token-bucket & small-UDP/ACK priority traffic shaper for Mobile Hotspot and Dual-NIC NAT.
- `LanGatewayService.cs` and `HotspotQrService.cs` — Windows Mobile Hotspot controls, custom `absyncsSP` SSID/password management, Wi-Fi QR code rendering with the centered ABSyncs palm logo, reversible Dual-NIC NAT gateway (`New-NetNat` + `IPEnableRouter`), and downstream ARP client inspection.
- `AppSettingsService.cs` — persistent JSON storage for app rules, Hotspot shaper caps & Wi-Fi credentials, target preferences, tray settings, and speed/baseline history.
- `ABSyncs.SP.Tests/` — unit tests for WARP parsing, WinDivert ABI/filter/shaper classification & token-bucket pacing, Gamer Optimization comparison, Hotspot QR/credential escaping & generation, QoS policy naming/validation, and settings persistence.
- `NetworkOptimizerService.cs`, `RoutePreferenceService.cs`, `GameQosPolicyService.cs` — diagnostics, bufferbloat, adapter metric management, and Windows `NetQos` policy helpers.
- `SpeedTestService.cs` and `HardwareDetectionService.cs` — speed test providers and hardware detection.
- `installer/ABSyncsSP.iss` and `build-release.ps1` — Windows setup script, M-Lab disclosure acknowledgment, and release packaging.
- `docs/` — localized documentation (`USER-GUIDE-AR.md`) and redacted screenshots (`docs/images/`).

© 2026 ABSyncs Software. All rights reserved.
