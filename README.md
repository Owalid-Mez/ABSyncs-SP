# ABSyncs SP

**Know your connection. Tune what you can. No ads in the app.**

ABSyncs SP is a Windows desktop application for measuring internet speed and diagnosing local network conditions. It can run Cloudflare tests or optional M-Lab NDT7 tests, show latency and jitter, inspect adapters and routes, and apply selected Windows QoS settings. The app contains no advertisements. Game Ping remains a website feature at [absyncs.xyz/games](https://absyncs.xyz/games).

## Guides

- [English user guide](docs/USER-GUIDE-EN.md)
- [دليل الاستخدام باللغة العربية](docs/USER-GUIDE-AR.md)

## Features

- Cloudflare and optional M-Lab NDT7 speed tests with download, upload, latency, jitter, and a live graph.
- DNS, packet-loss, bufferbloat, adapter, route, hardware, and background-traffic diagnostics.
- Optional Windows QoS controls, including DSCP policies and outbound throttling for selected apps.
- Local network information to help configure device priority in a compatible router.

Windows QoS and DSCP behavior depends on Windows and the network equipment. Markings may be ignored or changed, and the app cannot guarantee lower latency. The outbound throttle does not cap arbitrary inbound downloads. Npcap is not required.


