# ABSyncs SP User Guide

ABSyncs SP is a Windows desktop app for measuring internet speed, diagnosing local network conditions, and managing selected Windows QoS settings. There are no advertisements inside the app.

The screenshots in this guide show the English interface. Local identifiers have been obscured where visible.

## Install and start

1. Download `ABSyncs-SP-Setup-1.0.2.exe` from the ABSyncs SP GitHub Releases page.
2. Run setup and accept the Windows administrator prompt. Administrator access is needed for selected QoS and route settings.
3. Setup displays information about optional M-Lab NDT7 data collection. Review the disclosure and policies before choosing M-Lab.
4. Setup finishes without starting the application. Open **ABSyncs SP** from the Start menu or desktop shortcut.

## Run a speed test

1. Open **Speed test** and select **Cloudflare** or **M-Lab NDT7**.
2. Before using M-Lab, review the data-use notice and choose the consent option. M-Lab measurements may include your public IP address and are publicly available under M-Lab's policies. Cloudflare is available if you do not want to use M-Lab.
3. Select **Start test**. Review latency, download, upload, jitter, and the throughput graph.

![ABSyncs SP speed test screen in English](images/speedtest.png)

*The speed test screen shows the selected provider, latency, download and upload results, jitter, and the live throughput graph.*

Results vary with your provider, Wi-Fi or Ethernet, test server, and current network activity. The displayed latency is to the selected test endpoint, not a game match server.

## Use Network Optimizer

Open **Network optimizer** and choose a diagnostic or setting:

![ABSyncs SP network optimizer screen in English](images/network-optimizer.png)

*The optimizer provides local PC priority details and controls for Windows network policies. Sensitive local network values in this image have been obscured.*

- **Run all diagnostics** checks adapters, background traffic, DNS response times, packet loss, bufferbloat, and a WARP comparison. ICMP filtering or unavailable services can limit some results.
- **PC priority on this network** shows local IP, MAC, and router information for use in a compatible router's device-priority settings. Windows DSCP markings apply to outbound traffic on supported Private network profiles; the router or access point must honor them.
- **Game traffic priority** can apply a Windows DSCP policy to outbound traffic from a selected game executable. Network equipment may ignore or rewrite markings, so this cannot guarantee lower ping.
- **Background app limit** applies an outbound QoS limit to a selected process. It does not limit arbitrary incoming downloads.
- **Local route preference** compares access through available network adapters. Applying a preference changes Windows IPv4 interface metrics; use **Restore previous settings** to undo it.

QoS and route changes may require administrator access. Npcap is not required.

![ABSyncs SP network monitoring screen in English](images/live-network-monitor.png)

*The network monitor displays connection diagnostics and policy status. Personal process details in this image have been obscured.*

## Review hardware information

Open **Hardware** to view detected processor, graphics, memory, storage, and network adapter information.

![ABSyncs SP hardware screen in English](images/hardware-specs.png)

*The hardware screen summarizes the components detected by Windows. The computer name in this image has been obscured.*

## About and help

Open **About** to check the version and support information. For the website Game Ping tool, visit [absyncs.xyz/games](https://absyncs.xyz/games); it is not part of the ABSyncs SP desktop app.

© 2026 ABSyncs Software. All rights reserved.
