# ABSyncs SP

**Know your connection. Tune what you can. No ads in the app.**

ABSyncs SP is a Windows desktop application for measuring internet speed and diagnosing local network conditions. It can run Cloudflare tests or optional M-Lab NDT7 tests, show latency and jitter, inspect adapters and routes, and apply selected Windows QoS settings. The app contains no advertisements. Game Ping remains a website feature at [absyncs.xyz/games](https://absyncs.xyz/games).

## Production installer

The production build requires Windows, the .NET 10 SDK, and Inno Setup 6. Run:

```powershell
.\build-release.ps1
```

The script publishes a self-contained Windows x64 app and creates the installer. The GitHub upload folder is `release/github-assets-v1.0.2/`; it contains only `ABSyncs-SP-Setup-1.0.2.exe`. Upload that file to a GitHub Release and use the supplied `README-GITHUB-RELEASE.md` for the tag, title, notes, and SHA-256.

Setup requires administrator approval for selected Windows QoS and route actions. It displays the optional M-Lab disclosure and finishes without launching ABSyncs SP.

## Guides

- [English user guide](docs/USER-GUIDE-EN.md)
- [دليل الاستخدام باللغة العربية](docs/USER-GUIDE-AR.md)

## Features

- Cloudflare and optional M-Lab NDT7 speed tests with download, upload, latency, jitter, and a live graph.
- DNS, packet-loss, bufferbloat, adapter, route, hardware, and background-traffic diagnostics.
- Optional Windows QoS controls, including DSCP policies and outbound throttling for selected apps.
- Local network information to help configure device priority in a compatible router.

Windows QoS and DSCP behavior depends on Windows and the network equipment. Markings may be ignored or changed, and the app cannot guarantee lower latency. The outbound throttle does not cap arbitrary inbound downloads. Npcap is not required.

## Version metadata

Copyright © 2026 ABSyncs Software. All rights reserved.

## Source layout

- `MainWindow.xaml` and code-behind: main window and speed test.
- `NetworkOptimizerWindow.xaml` and `HardwareWindow.xaml`: optimizer and hardware views hosted in the main window.
- `logo/`: application icons and artwork.
- `installer/ABSyncsSP.iss`: production installer definition and M-Lab disclosure acknowledgement.
