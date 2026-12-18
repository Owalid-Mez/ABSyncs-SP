# ABSyncs SP v1.0.5

ABSyncs SP is a Windows desktop application for provider-based speed tests, PC and network diagnostics, and optional Windows QoS policies. Game Ping is provided on the ABSyncs website.

## Download

Upload only ABSyncs-SP-Setup-1.0.5.exe from release/github-assets-v1.0.5/ as the GitHub Release asset. The installer includes the self-contained Windows x64 application and the M-Lab disclosure shown during setup. ABSyncs SP has no in-app advertising.

## What's new in v1.0.5

- Added a live overview graph of this PC's adapter download and upload traffic.
- Cleaned up the borderless title bar; the gold window controls remain on the right in English and move to the left in Arabic.
- Upgraded Cloudflare WARP routing: auto-detects warp-cli outside PATH, shows live WARP status/tunnel mode, adds Connect/Disconnect controls, supports regional game endpoints and custom host/IP targets, and measures 7 TCP probes with jitter and a 2 ms tunnel margin.
- Improved bufferbloat diagnostics (simultaneous download and upload saturation) and aggregated background traffic sampling across active gateway adapters.
- Added One-Click Gamer Optimization (reversible TcpAckFrequency/TCPNoDelay, MMCSS Gaming scheduler, NIC power-saving disable, game DSCP 46 + unmatched upload shield, and real Before/After ms measurement).
- Removed complex router SQM assistant and replaced it with a real Windows Hotspot & Dual-NIC Traffic Shaper using bundled signed WinDivert (rate-limiting forwarded client download & upload Mbps and prioritizing small UDP/ACK game packets, with driver unload on stop), plus customizable Hotspot SSID (`absyncsSP` default), password, and scannable ABSyncs-logo Wi-Fi QR code.
- Added flexible multi-app priority and outbound limit rules with a running-app picker, default cap for unmatched apps, unified diagnostic target, and persistent settings.

## Important limits

- DSCP markings may be ignored or changed by network equipment and cannot guarantee lower latency.
- The optional Windows QoS throttle controls outbound traffic for the selected app; it does not cap arbitrary inbound downloads.
- The optional M-Lab NDT7 provider sends measurements to Measurement Lab, which publishes measurement data. Review the in-app disclosure and M-Lab policies before opting in.

## Release details

- Tag: v1.0.5
- Title: ABSyncs SP v1.0.5 — Speed Test & Network Optimizer
- Product: ABSyncs SP
- Version: 1.0.5 (1.0.5.0)
- Description: ABSyncs SP Speed Test and Network Optimizer
- Publisher: ABSyncs Software (https://absyncs.xyz)
- Copyright: © 2026 ABSyncs Software. All rights reserved.
- Asset: ABSyncs-SP-Setup-1.0.5.exe
- SHA-256: E7FBB2CC354F40D697D7878DDCBF5C7F35ABB2F93D90F65BE12AB60D269BD202

The SHA-256 is provided for verification. The GitHub release upload folder contains only the setup executable.
📖 **User Guides:** [English Guide](USER-GUIDE-EN.md) · [دليل الاستخدام بالعربية](USER-GUIDE-AR.md)
