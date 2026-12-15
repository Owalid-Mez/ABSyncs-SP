# ABSyncs SP User Guide

ABSyncs SP is a Windows desktop app for measuring internet speed, diagnosing local network conditions, and managing selected Windows QoS settings. There are no advertisements inside the app.

The screenshots in this guide show the English interface. Local identifiers have been obscured where visible.

## Install and start

1. Download `ABSyncs-SP-Setup-1.0.4.exe` from the ABSyncs SP GitHub Releases page.
2. Run setup and accept the Windows administrator prompt. Administrator access is needed for selected QoS and route settings.
3. Setup displays information about optional M-Lab NDT7 data collection. Review the disclosure and policies before choosing M-Lab.
4. Setup finishes without starting the application. Open **ABSyncs SP** from the Start menu or desktop shortcut.

## Run a speed test

1. Open **Speed test** and select **Cloudflare** or **M-Lab NDT7**.
2. Before using M-Lab, review the data-use notice and choose the consent option. M-Lab measurements may include your public IP address and are publicly available under M-Lab's policies. Cloudflare is available if you do not want to use M-Lab.
3. Select **Start test**. Review latency, download, upload, jitter, and the throughput graph.

![ABSyncs SP speed test screen in English](/images/speedtest.png)

*The speed test screen shows the selected provider, latency, download and upload results, jitter, and the live throughput graph.*

Results vary with your provider, Wi-Fi or Ethernet, test server, and current network activity. The displayed latency is to the selected test endpoint, not a game match server.

## Use Network Optimizer

Open **Network optimizer** and choose a diagnostic or setting:

To use automatic tray mode, select the game's executable and enable **Move ABSyncs SP to the system tray while this game is running** before launching it. When the selected file is `Game\League of Legends.exe`, ABSyncs also watches the matching League client processes, so it can move to the tray as soon as the League client opens. The monitor continues while you view another page in ABSyncs SP. Hover over the tray icon or right-click it to see the PC's current download and upload rates. These are live adapter traffic rates, not the maximum speed of your internet plan.

![ABSyncs SP network optimizer screen in English](/images/network-optimizer.png)

*The optimizer provides local PC priority details and controls for Windows network policies. Sensitive local network values in this image have been obscured.*

- **Run diagnostics individually:** choose Network adapters, Background traffic, DNS benchmark, Packet loss, Bufferbloat, Direct vs WARP, or Route trace from the selector and click **Diagnose**. Each action runs on its own. ICMP filtering or unavailable services can affect some results.
- **Diagnose all:** runs the checks sequentially and continues if one check fails. You can include Direct vs WARP or skip it; including it temporarily switches WARP for the whole PC and may interrupt other apps. The app asks before starting.
- **Direct vs WARP:** the comparison temporarily disconnects and reconnects WARP for the whole PC, measures TCP connection latency to the same `1.1.1.1:443` endpoint on both paths, then restores the starting WARP state. It may interrupt other apps. Use Cloudflare WARP's full tunnel mode for a meaningful comparison; DNS-only mode does not route the same traffic through WARP. **Apply measured winner** changes the WARP connection for the whole PC, not only ABSyncs SP.
- **PC priority on this network** shows this PC's local IP, MAC, and router/gateway so you can configure a device-priority rule in a compatible router. That router rule is usually the clearest way to prioritize just this PC.
- **Game traffic priority** can apply a Windows DSCP policy to outbound traffic from a selected game executable. Network equipment may ignore or rewrite markings, so this cannot guarantee lower ping.
- **Background app limit** applies an outbound QoS limit to a selected process. It does not limit arbitrary incoming downloads.
- **Local route preference** compares access through available network adapters. Applying a preference changes Windows IPv4 interface metrics; use **Restore previous settings** to undo it.

### What the DSCP options mean

DSCP is a six-bit value in the IP traffic-class field. ABSyncs SP's PC-priority setting asks Windows QoS to mark unmatched outbound traffic on Private network profiles with the selected value. The mark describes how network equipment may classify packets; by itself, it does not reserve bandwidth, reduce the ISP route, or improve ping.

- **AF31 · interactive (26):** Assured Forwarding class 3, drop precedence 1. It is sometimes mapped to interactive data.
- **AF41 · video (34):** Assured Forwarding class 4, drop precedence 1. It is commonly used for prioritized video traffic.
- **EF · voice (46):** Expedited Forwarding. It is commonly reserved for low-delay voice traffic.

These names are common conventions, not universal router presets. Choose the value that your router's QoS rules explicitly recognize. Marking the whole PC with EF can label unrelated downloads and browsing as voice, so do not select EF for a PC-wide policy unless your network is intentionally configured for that. A router may ignore or rewrite DSCP marks, and an ISP may remove them. ABSyncs changes the Windows policy only; it does not configure the router.

QoS and route changes may require administrator access. Npcap is not required.

![ABSyncs SP network monitoring screen in English](/images/live-network-monitor.png)

*The network monitor displays connection diagnostics and policy status. Personal process details in this image have been obscured.*

## Review hardware information

Open **Hardware** to view detected processor, graphics, memory, storage, and network adapter information.

![ABSyncs SP hardware screen in English](/images/hardware-specs.png)

*The hardware screen summarizes the components detected by Windows. The computer name in this image has been obscured.*

## About and help

Open **About** to check the version and support information. For the website Game Ping tool, visit [absyncs.xyz/games](https://absyncs.xyz/games); it is not part of the ABSyncs SP desktop app.

© 2026 ABSyncs Software. All rights reserved.

