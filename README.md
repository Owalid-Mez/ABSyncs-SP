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
- **SHA-256:** `96C97D7A2D506B24A090DDE4DA0C015D9BA54750CED24CC4361542FF3758A938`

The release builds a self-contained Windows x64 application, so installing a separate .NET runtime is not required. Setup requests administrator approval because selected Windows QoS and route-metric operations require elevation. It shows the optional M-Lab data-use disclosure before installation and does not auto-launch the app when finished.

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
- **Network diagnostics:** Checks adapter health, background traffic across active gateway interfaces, DNS response time, packet loss, bidirectional download + upload bufferbloat, and traceroute hops.
- **Router SQM & Ping Assistant:** Measures ICMP latency/jitter to the local router gateway (separating Wi-Fi/LAN jitter from ISP WAN bufferbloat), performs optional SSDP/UPnP router model lookup, and auto-fills speeds from Speed Test to calculate safe SQM/QoS caps (~88% download / ~85% upload) plus IP/MAC/DSCP priority guidance for your router's own admin IP and port.
- **Windows Hotspot & Dual-NIC Gateway (no spoofing):** Legitimate gateway management using **Windows Mobile Hotspot** (`NetworkOperatorTetheringManager`) or a reversible **Dual-NIC NAT gateway** (`New-NetNat` + `IPEnableRouter`) when this PC has two network adapters, with live downstream ARP client visibility (`iphlpapi.dll`) and full configuration backup/restore.
- **Flexible App Priority & Bandwidth Control:** Pick any running app or `.exe` (games, Zoom, Teams, Discord, OBS, or work tools) to add multiple priority DSCP rules (`EF 46`, `AF41 34`, `AF31 26`, or custom `0–63`), limit outbound upload speeds for multiple background apps, or cap all other unmatched apps on this PC while keeping priority apps exempt. All preferences persist across launches, and **Packet loss**, **Route trace**, and **Direct vs WARP** can share the same selected target server.
- **Route & Tray Automation:** Compares local IPv4 adapter paths with metric backup/restore, and monitors the selected game or work app (including League of Legends client executables) for automatic tray mode.
- **Hardware summary:** Detects CPU, physical GPU, RAM, motherboard/BIOS, drives, and network adapters.

## Important limits

- Speed test latency is measured to the selected test service, not directly to a game match server.
- Direct vs WARP comparison requires Cloudflare WARP in full tunnel mode (`1.1.1.1 with WARP`); DNS-only (`DoH`) and local Proxy modes do not tunnel game traffic system-wide.
- Windows QoS and DSCP markings only help when Windows and compatible network equipment honor them. Routers or ISPs may ignore, rewrite, or strip DSCP markings.
- The background application limit controls outbound upload traffic via Windows QoS; it does not cap arbitrary incoming downloads.
- **No ARP spoofing or packet-interception drivers:** WinDivert and Npcap are not bundled in v1.0.5, and ABSyncs SP does not spoof gateway/ARP packets to impersonate a router on a LAN. In Hotspot or Dual-NIC NAT mode, other devices must connect explicitly to this PC's hotspot or secondary LAN port and use it as their real gateway; stock Windows NAT routes traffic cleanly but does not include per-client `fq_codel`/`CAKE` SQM queue shaping for forwarded packets.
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
- `RouterAssistantService.cs` — local gateway ping/jitter probe, UPnP model lookup, and SQM/QoS bandwidth recommendation builder.
- `LanGatewayService.cs` — Windows Mobile Hotspot controls, reversible Dual-NIC NAT gateway (`New-NetNat` + `IPEnableRouter`), and downstream ARP client inspection.
- `AppSettingsService.cs` — persistent JSON storage for app rules, target preferences, tray settings, and speed/baseline history.
- `ABSyncs.SP.Tests/` — unit tests for WARP parsing, SQM calculation, QoS policy naming/validation, and settings persistence.
- `NetworkOptimizerService.cs`, `RoutePreferenceService.cs`, `GameQosPolicyService.cs` — diagnostics, bufferbloat, adapter metric management, and Windows `NetQos` policy helpers.
- `SpeedTestService.cs` and `HardwareDetectionService.cs` — speed test providers and hardware detection.
- `installer/ABSyncsSP.iss` and `build-release.ps1` — Windows setup script, M-Lab disclosure acknowledgment, and release packaging.
- `docs/` — localized documentation (`USER-GUIDE-AR.md`) and redacted screenshots (`docs/images/`).

© 2026 ABSyncs Software. All rights reserved.
