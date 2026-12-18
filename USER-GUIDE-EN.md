# ABSyncs SP User Guide (v1.0.5)

**ABSyncs SP** is a free, ad-free Windows desktop app built to help gamers and remote workers understand their internet connection, fix lag spikes caused by background apps or shared Hotspot devices, test Cloudflare WARP routes, and optimize Windows network smoothness in one click.

You do **not** need to be a router engineer to use this app. Complex manual router setup is gone so normal users don't have to fight confusing router menus—instead, everything works directly on Windows in plain language. Every word, button, and number is explained below, and all sensitive IPs, MAC addresses, and PC names are hidden in screenshots.

---

## Install and start

- **Product:** `ABSyncs SP` — *ABSyncs SP Speed Test and Network Optimizer*
- **Version:** `1.0.5` (`1.0.5.0`)
- **Publisher:** `ABSyncs Software` ([absyncs.xyz](https://absyncs.xyz))
- **Installer:** `ABSyncs-SP-Setup-1.0.5.exe` (Windows x64)
- **SHA-256:** `E7FBB2CC354F40D697D7878DDCBF5C7F35ABB2F93D90F65BE12AB60D269BD202`

1. Download `ABSyncs-SP-Setup-1.0.5.exe` from the ABSyncs SP GitHub Releases page (and verify its SHA-256 against the release notes).
2. Run setup and accept the Windows Administrator prompt (**Yes**). Administrator permission is needed because Windows only lets elevated apps manage QoS rules, TCP/adapter settings, and the bundled WinDivert Hotspot Shaper.
3. Read the optional **M-Lab NDT7** privacy notice shown during setup before choosing M-Lab (you can always use **Cloudflare** instead without agreeing to M-Lab data sharing).
4. Setup finishes without auto-starting the app. Open **ABSyncs SP** from the Start menu or desktop shortcut.

---

## 1. Speed Test (Main Screen)

![ABSyncs SP Speed Test screen](images/interface.PNG)

*The main Speed test screen showing Idle Latency, Download, Upload, Jitter, PC Hardware, Live PC Traffic, and the Live Throughput graph.*

### What every word on this screen means

- **TEST PROVIDER (`Cloudflare` or `M-Lab NDT7`):** Which test server measures your internet speed.
  - **Cloudflare** tests quickly without publishing your test data.
  - **M-Lab NDT7** is a public internet research test. If you choose it and check *"I agree: M-Lab publishes test data and client IP"*, M-Lab publishes the test results and your public IP address for research.
- **IDLE LATENCY (`ms` — milliseconds):** Often called **ping when the internet is quiet**. It measures how long a tiny signal takes to travel from your PC to the test server and back (`1,000 ms = 1 second`). **Lower is better.**
  - *What "HTTP round-trip median" means:* The app sends several quick web checks and picks the **middle** number so one random hiccup doesn't skew your score.
- **DOWNLOAD (`Mbps` — Megabits per second):** How fast data comes **into** your PC (game updates, YouTube/Netflix, web pages). Higher is faster. *(Tip: `8 Mbps` is about `1 MB/s` of file download speed.)*
- **UPLOAD (`Mbps`):** How fast your PC sends data **out** to the internet (your character movements in games, Discord/Zoom voice & video, uploading files). Whenever upload speed is low, even one background sync or video upload can make game ping spike!
- **JITTER (`ms`):** **How steady or bouncy your ping is.** Big ping jumps mean **high jitter**, which feels like rubber-banding, teleporting players, or robotic voice calls. **Closer to `0–5 ms` is best.**
- **PC HARDWARE:** A quick summary of your processor (CPU), graphics chip (GPU), memory (RAM), and active network connections.
- **LIVE PC TRAFFIC (`↓` and `↑` in `Kbps` or `Mbps`):** Shows how much internet **this PC alone** is using right now (`1,000 Kbps = 1 Mbps`). Check this before starting a match to make sure nothing is silently downloading in the background.
- **LIVE THROUGHPUT:** Draws the speed test live over 10 seconds (cyan line = download, gold line = upload).
- **Important note at the bottom:** *"Latency is measured to the selected test endpoint, not directly to a game server."*

---

## 2. Network Optimizer (Overview)

![ABSyncs SP Network Optimizer screen](images/network%20optimizer.PNG)

*The Network optimizer screen with the diagnostic selector at the top right and easy optimization cards below.*

- **Diagnostic selector + `Diagnose`:** Choose one specific check (`Network adapters`, `Background traffic`, `DNS benchmark`, `Packet loss`, `Bufferbloat`, `Direct vs WARP`, or `Route trace`) and run just that check.
- **`Diagnose all`:** Runs all checks one after another automatically and asks whether you want to include **Direct vs WARP**.

---

## 3. One-Click Gamer Optimization (Simple Mode)

Want to make your gaming connection smoother without tweaking router settings? Open **Network optimizer** and look at the **ONE-CLICK GAMER OPTIMIZATION** card at the top:

1. *(Optional)* Select your game executable below so it also gets `DSCP 46 (EF)` priority.
2. Click **`Optimize for Gaming`**. ABSyncs SP automatically:
   - Measures your **Before** latency and jitter to the active endpoint.
   - Disables Windows' artificial multimedia network throttle (`NetworkThrottlingIndex = 0xFFFFFFFF`) and boosts Windows' MMCSS **Games** task priority.
   - Sets immediate TCP acknowledgments (`TcpAckFrequency=1`, `TCPNoDelay=1`) on your active Ethernet/Wi-Fi adapters to stop 200 ms Nagle/delayed-ACK stalls.
   - Disables adapter energy-saving sleep (`*EEE` / Green Ethernet where your network card supports it) to reduce wakeup jitter.
   - Shields against upload spikes by prioritizing your selected game (`DSCP 46`) and applying a safe background upload cap for unmatched background apps.
   - Measures your **After** latency and jitter cleanly and shows the **real Before → After `ms` and `%` change**.
3. Click **`Restore Windows defaults`** anytime to undo every change from the saved backup.

> **Honest promise (no fake numbers):** If your ISP direct line already sits near its physical speed-of-light minimum, local Windows tuning alone won't magically cut fiber distance by 10%. When real idle ping barely moves, ABSyncs SP tells you honestly and points you to **Compare Direct vs WARP** (which often cuts bad ISP routes by **15–40% ms**) or **Hotspot Traffic Shaping** (which stops shared-device lag spikes).

---

## 4. Windows Hotspot & Traffic Shaper (WinDivert)

![Windows Hotspot and Traffic Shaper card](images/WindowsHotSpot.PNG)

*Share this PC's internet over Windows Mobile Hotspot or a second Ethernet port, and limit how fast phones or other PCs can download/upload so your game stays fast.*

### How it works for normal users

1. **Share Internet Legitimately & Connect Quickly with Wi-Fi QR (No ARP Spoofing):**
   - Set your **Wi-Fi name (SSID)** (defaults to `absyncsSP`) and **Wi-Fi password** (minimum 8 ASCII characters, or click **`New password`** to generate one automatically). Click **`Apply Wi-Fi`** anytime to save to Windows, or just click **`Start hotspot`** to push those credentials and share internet (`192.168.137.0/24`).
   - Scan the live **Wi-Fi QR code (with the ABSyncs logo printed inside the center using High-recovery Error Correction)** using an Android or iPhone camera to connect instantly without typing, or click **`Save QR PNG`** to print/share it. For wired setups, connect a second Ethernet/USB-LAN adapter and click **`Enable NAT gateway`**.
   - Other devices connect intentionally to this PC's Hotspot Wi-Fi or secondary LAN port—ABSyncs SP never impersonates your router or tricks devices on your network.
2. **Real Download & Upload Traffic Shaping (`WinDivert`):**
   - Set **Hotspot download cap** (e.g., `10 Mbps`) and **Hotspot upload cap** (e.g., `3 Mbps`) using simple sliders.
   - Keep **Prioritize small UDP game/voice packets & TCP ACKs over bulk hotspot downloads** checked so game/voice traffic passes first even while another device downloads updates.
   - Click **`Start Hotspot Shaper`**. ABSyncs SP loads the official signed `WinDivert64.sys` packet filter driver (`WINDIVERT_LAYER_NETWORK_FORWARD`) to enforce real bidirectional caps in **both download and upload** directions—stopping bufferbloat (`+50–300 ms` spikes) before packets ever jam your modem!
   - When finished, click **`Stop Shaper (Unload driver)`** so `WinDivert64.sys` unloads completely from Windows memory.

> **Important Anti-Cheat Note:** Strict kernel anti-cheats (such as **Riot Vanguard** for Valorant/LoL, **FACEIT AC**, or **EasyAntiCheat**) can complain if a packet driver (`WinDivert64.sys`) stays loaded on the same PC you play on. Click **`Stop Shaper (Unload driver)`** before launching protected games on that same PC, or run Hotspot Shaping on a separate PC sharing internet to your gaming rig!

---

## 5. App Traffic Priority & Bandwidth Control

![App Traffic Priority and Bandwidth Control card](images/Apptraficpriority.PNG)

*Choose specific games or work apps to prioritize, limit heavy background uploaders, or cap all other unmatched apps on this PC.*

- **Running app quick-pick + `Refresh apps`:** Pick currently open apps right away without browsing folders.
- **Priority apps (`DSCP 46 EF` / `34 AF41` / `26 AF31`):** Prioritize multiple games or calls (`League of Legends.exe`, `Zoom.exe`, `Discord.exe`).
- **Limit specific apps (Upload cap `1–100 Mbps`) & `Limit all other unmatched apps`:** Caps outbound upload speed from background syncers/updaters so upload congestion doesn't ruin ping while keeping your priority apps fast. *(Note: Native Windows QoS caps outbound uploads; it cannot throttle incoming downloads on apps.)*
- **Auto-tray + Idle baseline:** Automatically moves ABSyncs SP to the system tray while your game runs, shows live upload/download speeds in the tray tooltip, and alerts you if latency rises `+30 ms` above baseline. All settings save automatically.

---

## 6. PC Priority on This Network

![PC Priority on This Network card](images/Pcpriority.PNG)

*Shows redacted/masked adapter network details and optional PC-wide DSCP tagging on Windows Private networks.*

- **What is `DSCP`?** A 6-bit traffic tag (`0–63`) on outgoing packets (`EF 46` = urgent voice/game, `AF41 34` = video calls, `AF31 26` = interactive work). Only works on Windows **Private** networks when your upstream network honors DSCP marks; per-app rules in Section 5 are usually cleaner than tagging the entire PC.

---

## 7. Local Route Preference & Cloudflare WARP Routing

![Local Route Preference card](images/localroutepreferance.PNG)

![Cloudflare WARP Routing card](images/Clouadflarewarprouting.PNG)

*Compare multiple adapters (Ethernet vs Wi-Fi/USB tether) or compare Direct ISP routing against Cloudflare WARP (`WireGuard` / `MASQUE`).*

- **Local Route Preference:** Tests active adapters and sets Windows IPv4 metrics to prefer the lowest-latency connection (`Restore previous settings` undoes anytime).
- **Cloudflare WARP Routing:** Connects/disconnects Cloudflare WARP directly in the app (make sure Cloudflare 1.1.1.1 is set to full **WARP** tunnel mode, not DNS-only), tests **Cloudflare Edge (`1.1.1.1:443`)**, cloud game regions (**Frankfurt**, **Paris**, **London**, **Virginia**, **Singapore**), or your own **Custom host/IP** with 7 TCP probes + jitter + a 2 ms tunnel margin. When your ISP path is poor, WARP can cut latency by **15–40%+** (as shown: `303.0 ms → 240.2 ms`).

---

## 8. Diagnostic Results: Bufferbloat, Packet Loss, DNS & Traceroute

![Diagnostic summary cards, DNS benchmark, and Network Adapter Diagnostics](images/diagnoseresult.PNG)

![Route Diagnostics Traceroute output](images/TraceRoute.PNG)

*Inspect Bufferbloat under simultaneous download + upload load, Packet Loss, Live Background Traffic, DNS response times, Adapter health, and redacted Traceroute hops.*

- **Bufferbloat (`A+` to `F`):** Shows how much latency jumps while the connection is busy (`< 5 ms` = `A+`, `< 15 ms` = `A`, `< 30 ms` = `B`, `< 60 ms` = `C`, `60+ / 120+ ms` = `D / F`).
- **Packet Loss (`%`):** Percentage of probes lost (`0%` is ideal; `1–5%+` causes stutters or missed hits).
- **DNS Benchmark:** Measures how fast DNS servers (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`, `208.67.222.222`) look up addresses (speeds up launcher/page opens, not in-game match ping).
- **Traceroute (Route Diagnostics):** Shows every router **Hop** along the path to your target. Middle hops showing `Timeout` or high ping are often normal ICMP rate-limiting—what counts is the **final hop** or a jump that stays high to the end.

---

## 9. Hardware Specifications

![Hardware Specifications screen](images/hardwarespecification.PNG)

*Summarizes CPU, GPU (with driver & VRAM), RAM & Windows edition (computer name redacted), motherboard/BIOS, storage drives, and network adapters.*

---

## Quick Dictionary of Technical Words (Plain-English Cheat Sheet)

| Term on screen | Plain-English meaning |
|---|---|
| **Ping / Latency / RTT (`ms`)** | Time for a signal to go to a server and come back (`1,000 ms = 1 sec`). Lower = faster response. |
| **Jitter (`ms`)** | How much your ping bounces up and down. Lower = smoother, no rubber-banding. |
| **Mbps / Kbps** | Internet speed units (`1,000 Kbps = 1 Mbps`; `8 Mbps ≈ 1 MB/s` download). |
| **Bufferbloat** | Ping shooting up when a device downloads or uploads at 100% speed, filling the line queue. |
| **Traffic Shaping (WinDivert)** | Capping Hotspot/shared devices' Download & Upload Mbps in real time and putting small game/voice packets first. |
| **TCP NoDelay / AckFrequency** | Windows settings that send tiny game/app TCP acknowledgments right away instead of waiting up to 200 ms to bundle them. |
| **Packet loss (`%`)** | Percentage of packets that never came back. Ideal is `0%`. |
| **DNS** | Internet phonebook converting website/server names into IP addresses. |
| **QoS & DSCP (`0–63`)** | Windows priority rules deciding which apps go first and capping background uploaders (`EF 46` = game/voice, `AF41 34` = video). |
| **Cloudflare WARP / MASQUE** | Encrypted tunnel that can bypass congested ISP routes when Direct ping is high. |
| **NIC / NAT / ARP** | **NIC**: network port/card; **NAT**: sharing one internet line with connected devices; **ARP**: list of connected local devices. |

---

## About and help

Open **About ABSyncs SP** in the app for version (`1.0.5`) and contact details. Browser Game Ping is a separate tool at [absyncs.xyz/games](https://absyncs.xyz/games).

© 2026 ABSyncs Software. All rights reserved.
