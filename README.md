# ABSyncs SP

**Know your connection. Tune what you can. No ads in the app.**

ABSyncs SP is a Windows desktop app for internet speed measurement and local network diagnostics. It includes Cloudflare speed tests, optional M-Lab NDT7 testing, hardware and adapter information, route/DNS/packet-loss/bufferbloat diagnostics, and selected Windows QoS controls.

> ABSyncs SP contains no in-app advertising. The optional M-Lab provider is disclosed before use. Results depend on the selected endpoint and your network; QoS and DSCP cannot guarantee lower game latency.

## Download

Get the Windows x64 installer from the [latest GitHub Release](https://github.com/Owalid-Mez/ABSyncs-SP/releases/latest). The current production release is **v1.0.2**:

- Installer: `ABSyncs-SP-Setup-1.0.2.exe`
- SHA-256: `4FCC2FF8203AB51F08D45193B5D55010597A8DA4205E95674F1CE391C3173741`

The release includes a self-contained application, so installing a separate .NET runtime is not required. Setup asks for administrator approval because selected QoS and route operations need elevation. It displays the optional M-Lab data-use disclosure and does not auto-launch the app at the end.

## User guides

- [English User Guide](USER-GUIDE-EN.md) — includes English screenshots with local identifiers obscured.
- [دليل الاستخدام باللغة العربية](docs/USER-GUIDE-AR.md)
- [English guide on absyncs.xyz](https://absyncs.xyz/absyncs-sp-guide)

## What it does

- Measures download, upload, latency, jitter, and throughput with Cloudflare or optional M-Lab NDT7.
- Diagnoses DNS response time, packet loss, bufferbloat, network adapters, routes, and background traffic.
- Displays detected PC hardware information.
- Applies selected Windows QoS settings, including outbound DSCP marking and outbound throttling for selected processes.
- Shows local IP, MAC, and router information that can help configure device priority on a compatible router.

## Important limits

- Speed test latency is measured to the selected test service, not to a game match server.
- Windows QoS and DSCP markings only help when Windows and compatible network equipment honor them. Routers or providers may ignore, rewrite, or remove markings.
- QoS/DSCP settings cannot guarantee lower latency. The background application limit controls selected outbound traffic; it does not cap arbitrary inbound downloads.
- Network checks can be affected by ICMP filtering, endpoint availability, and current network activity. Npcap is not required.

## Build from source

Requirements: Windows, .NET 10 SDK, and Inno Setup 6.

```powershell
.\build-release.ps1
```

The script publishes a self-contained Windows x64 app and compiles the installer. The upload-only GitHub asset is created at:

```text
release/github-assets-v1.0.2/ABSyncs-SP-Setup-1.0.2.exe
```

Use `README-GITHUB-RELEASE.md` for the release title, tag, notes, and verified SHA-256. Upload the setup executable as the release asset; the release notes and source code stay in GitHub, and the Cloudflare website links to the Release download.

## Repository layout

- `MainWindow.xaml` and `MainWindow.xaml.cs` — main application and speed test.
- `NetworkOptimizerWindow.xaml` and `NetworkOptimizerWindow.xaml.cs` — optimizer view and controls.
- `HardwareWindow.xaml` and `HardwareWindow.xaml.cs` — hardware summary.
- `NetworkOptimizerService.cs`, `RoutePreferenceService.cs`, `GameQosPolicyService.cs` — network diagnostic and QoS services.
- `installer/ABSyncsSP.iss` — Windows setup definition and M-Lab disclosure acknowledgement.
- `docs/images/` — redacted English documentation screenshots.

© 2026 ABSyncs Software. All rights reserved.
