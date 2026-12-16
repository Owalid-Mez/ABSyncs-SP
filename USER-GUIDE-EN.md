# ABSyncs SP User Guide (v1.0.5)

**ABSyncs SP** is a free, ad-free Windows desktop app built to help gamers and remote workers understand their internet connection, find what is causing lag or high ping, and improve network smoothness where Windows and your router allow it.

You do **not** need to be a network expert to use this app. Below, every screen from the app is shown with simple, plain-English explanations for every word, button, and number you see.

---

## Install and start

- **Product:** `ABSyncs SP` — *ABSyncs SP Speed Test and Network Optimizer*
- **Version:** `1.0.5` (`1.0.5.0`)
- **Publisher:** `ABSyncs Software` ([absyncs.xyz](https://absyncs.xyz))
- **Installer:** `ABSyncs-SP-Setup-1.0.5.exe` (Windows x64)
- **SHA-256:** `96C97D7A2D506B24A090DDE4DA0C015D9BA54750CED24CC4361542FF3758A938`

1. Download `ABSyncs-SP-Setup-1.0.5.exe` from the ABSyncs SP GitHub Releases page.
2. Run setup and accept the Windows Administrator prompt (**Yes**). Administrator permission is needed because Windows only lets elevated apps apply QoS priority rules and adapter route settings.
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
  - *What "Multi-connection throughput" means:* Opening several download streams at once (just like browsers and game launchers do) to measure your real top speed.
- **UPLOAD (`Mbps`):** How fast your PC sends data **out** to the internet (your character movements in games, Discord/Zoom voice & video, uploading files, livestreaming).
  - *What "Adaptive request chunks" means:* The app adjusts the size of each uploaded piece automatically so slow connections don't choke and fast connections reach full speed.
  - *Tip from the screenshot:* Notice Upload is `0.4 Mbps`. Whenever upload speed is low, even one background cloud sync or video upload can make game ping jump!
- **JITTER (`ms`):** **How steady or bouncy your ping is.** Imagine your ping goes `40 ms → 130 ms → 45 ms`. Even if the average looks fine, big jumps mean **high jitter**, which feels like rubber-banding, teleporting players, or robotic voice calls. **Closer to `0–5 ms` is best.**
  - *What "Change between idle probes" means:* How much the ping changed from one quiet test probe to the next.
- **PC HARDWARE:** A quick summary of your processor (CPU), graphics chip (GPU), memory (RAM), and active network connections.
- **LIVE PC TRAFFIC (`↓` and `↑` in `Kbps` or `Mbps`):** Shows how much internet **this PC alone** is using right now (`↓` = coming in, `↑` = going out; `1,000 Kbps = 1 Mbps`). It shows *current usage*, not your plan's maximum speed. Check this before starting a match to make sure nothing is silently downloading in the background.
- **LIVE THROUGHPUT:** Draws the speed test live over 10 seconds (cyan line = download, gold line = upload).
- **Important note at the bottom:** *"Latency is measured to the selected test endpoint, not directly to a game server."* Speed test ping measures distance to the speed test server, not the exact game server you play on.

---

## 2. Network Optimizer (Overview)

![ABSyncs SP Network Optimizer screen](images/network%20optimizer.PNG)

*The Network optimizer screen with the diagnostic selector at the top right and optimization cards below.*

- **Diagnostic selector + `Diagnose`:** Choose one specific check (`Network adapters`, `Background traffic`, `DNS benchmark`, `Packet loss`, `Bufferbloat`, `Direct vs WARP`, or `Route trace`) and run just that check.
- **`Diagnose all`:** Runs all checks one after another automatically. It asks whether you want to include **Direct vs WARP** (since switching WARP temporarily interrupts open connections for a few seconds).

---

## 3. PC Priority on This Network

![PC Priority on This Network card](images/Pcpriority.PNG)

*Shows your PC's local IP, hardware MAC address, and Router address, plus optional PC-wide DSCP markings.*

### What every word on this card means

- **IP (`192.168.100.2`):** Your PC's **home address** inside your local Wi-Fi or cable network (not your public internet IP).
- **MAC (`F4-39-09-30-02-37`):** Your network card's **permanent hardware serial ID** (like a license plate). Routers use this to recognize your exact PC even if its local IP changes.
- **Router (`192.168.100.254`):** Your home router's address (also called the **default gateway**). Everything leaving your house goes through this address.
- **VMware / vEthernet (WSL) (`Router —`):** Virtual network adapters created if you run virtual machines or Windows Subsystem for Linux (WSL). They show `Router —` because they are internal virtual adapters, not your main internet cable.
- **`Copy details`:** Copies your IP, MAC, and Router address so you can paste them into your router's **Device Priority** or **DHCP IP Reservation** page.
- **What is `DSCP`? (And what do `AF31`, `AF41`, `EF` mean?)**
  - **DSCP** stands for *Differentiated Services Code Point* (a 6-bit traffic tag from `0` to `63`). Think of it like sticking an **"Express / Priority" label** on outgoing internet packets leaving your Windows PC so a compatible router knows what kind of traffic it is.
  - **`AF31 · interactive (26)`:** *Assured Forwarding 31* — "Interactive data" tag. Good for responsive work apps, remote desktop, browsing, or general interactive traffic.
  - **`AF41 · video (34)`:** *Assured Forwarding 41* — "Priority video" tag. Commonly used for live video calls (Zoom, Microsoft Teams, Google Meet) or streaming.
  - **`EF · voice (46)`:** *Expedited Forwarding* — "Urgent real-time" tag. Commonly reserved for voice chat and fast game packets where any delay hurts.
- **Important honest limits:**
  - **Private network profile only:** PC-wide DSCP only applies when Windows marks your Wi-Fi/Ethernet as a **Private** (home/trusted) network—never on **Public** Wi-Fi.
  - **Do not overuse `EF 46` for the whole PC:** If you tag the *entire PC* with `EF 46`, big file downloads pretend to be urgent voice traffic, which defeats priority! Use PC-wide `AF41` or `AF31` only if your router is set up to read DSCP tags, or better yet, prioritize specific apps in the card below.
  - **Stickers don't create speed:** A DSCP tag does not add bandwidth or guarantee lower ping if your router or ISP ignores DSCP tags. Setting **Device Priority by IP/MAC** inside your router is usually clearer and more reliable.

---

## 4. App Traffic Priority & Bandwidth Control

![App Traffic Priority and Bandwidth Control card](images/Apptraficpriority.PNG)

*Choose specific games or work apps to prioritize, limit heavy background uploaders, or cap all other unmatched apps on your PC.*

### What every part of this card does

- **Running app quick-pick + `Refresh apps`:** Lists apps currently open on your PC so you don't have to hunt through `Program Files` folders. Click **Use running** next to either section to copy that app's path immediately.
- **`.exe` (Executable):** The actual program file for your game or work app (for example, `League of Legends.exe`, `Zoom.exe`, `Teams.exe`, or `OneDrive.exe`). Click **Choose .exe** if the app isn't running yet.
- **Priority apps (games, voice, video calls, work):**
  - Pick your game or work app, set the **DSCP** slider (`46 (EF · Game/Voice)`, `34 (AF41 · Video/Call)`, `26 (AF31 · Work/Interactive)`, or any value `0–63`), and click **Add & apply priority**.
  - You can add **multiple** priority apps (for example, your game + Discord, or Zoom + Teams).
  - Click any rule in the list and press **Remove selected**, or click **Clear priority rules** to remove all of them.
- **Limit specific apps (Upload cap):**
  - Pick an app that likes to upload heavy data in the background (cloud sync, torrent client, backup tool), set the **Upload cap** slider (`1–100 Mbps`), and click **Add & apply limit**.
  - *Why it says "Windows QoS caps outbound upload bandwidth; it cannot cap arbitrary incoming downloads":* Windows' built-in QoS controls how fast data **leaves** your PC (uploads). It cannot force remote internet servers to slow down incoming **downloads** (like a Steam download). However, capping heavy uploads stops upload congestion—which is one of the biggest causes of huge ping spikes!
- **Limit all other unmatched apps (`Apply default cap`):**
  - Puts one outbound upload cap (e.g., `5 Mbps`) on **every other app on this PC** that is *not* in your **Priority apps** list.
  - Because Windows QoS gives app-specific rules higher priority than the default rule, your **Priority apps stay fast and unthrottled** while everything else shares the cap.
- **Move ABSyncs SP to the system tray while the selected app is running:**
  - Automatically hides ABSyncs SP into the small icon area by the Windows clock (**system tray**) when your selected game/work app launches, and brings the window back when it closes. For *League of Legends*, selecting `Game\League of Legends.exe` also watches the League client right at startup.
  - Hover or right-click the tray icon to see live download/upload rates for your PC.
- **`Measure idle baseline` & Status line (`endpoint RTT 161 ms`):**
  - **RTT (Round-Trip Time)** is the exact same thing as **ping** (time for a packet to go there and come back).
  - Click **Measure idle baseline** when your PC is quiet to save your normal ping. Then while your app runs, ABSyncs SP checks if ping jumps `+30 ms` or more above your baseline (`latency elevated`).
- **`Clear all ABSyncs QoS`:** Removes every priority rule, app limit, default cap, and PC-wide DSCP rule created by ABSyncs SP from Windows.
- **Automatic saving:** All your priority apps, limits, tray settings, and speeds are saved automatically so you don't have to re-enter them next time you open ABSyncs SP.

---

## 5. Local Route Preference

![Local Route Preference card](images/localroutepreferance.PNG)

*Compare multiple internet adapters on the same PC and tell Windows to prefer the fastest one.*

### What every word means

- **Adapter:** A network connection on your PC (for example, an Ethernet cable, Wi-Fi, or a USB phone tether).
- **When is this useful?** If your PC has **two** working internet connections at the same time (for example, Ethernet + Wi-Fi, or Wi-Fi + USB 4G/5G tether), click **Measure adapter paths** to test real ping and jitter through each one.
- **`Prefer fastest adapter`:** Changes Windows' internal **IPv4 interface metric** (priority number—lower number means Windows uses that connection first). Click **Restore previous settings** anytime to undo it. *(If your PC only has one internet connection, there is nothing to switch between.)*

---

## 6. Cloudflare WARP Routing

![Cloudflare WARP Routing card](images/Clouadflarewarprouting.PNG)

*Check live WARP status, toggle WARP on/off, pick a test region or custom server, and compare Direct ISP routing vs Cloudflare WARP.*

### What every word on this screen means

- **What is Cloudflare WARP?** Normally, your game or work traffic travels straight over your Internet Service Provider's (**Direct ISP**) cables. Sometimes your ISP takes a slow or crowded detour to certain game servers. **Cloudflare WARP** is a free encrypted tunnel by Cloudflare that can route traffic through Cloudflare's network instead—sometimes lowering ping dramatically (as in the screenshot: `303.0 ms → 240.2 ms`), and sometimes adding overhead if your Direct route is already optimal.
- **`WARP: Disconnected · Protocol: MASQUE`:**
  - Shows whether WARP is currently **Connected** or **Disconnected**, what mode it is in, and which tunnel protocol it uses (**MASQUE** or **WireGuard**—two fast, modern VPN/tunnel protocols).
  - Click **Connect WARP**, **Disconnect WARP**, or **Refresh status** directly here without opening another window.
- **Full tunnel mode vs DNS-only mode:** In the Cloudflare WARP app, make sure it is set to **"1.1.1.1 with WARP"** (full tunnel). **"DNS-only"** mode only changes website address lookup and does **not** route game traffic through WARP.
- **Comparison target:**
  - Default is `Cloudflare Edge (1.1.1.1:443)` (`:443` is the standard web port used safely to measure connection speed).
  - You can also pick game-server cloud regions (**Frankfurt**, **Paris**, **London**, **Virginia**, **Singapore**) or **Custom host or IP…** (for example, your own game server IP or work VPN/server host).
- **How to read the result line (`Direct 303,0 ms (jitter 91,3 ms, 7/7 ok) vs WARP 240,2 ms (jitter 65,8 ms, 7/7 ok)`):**
  - `7/7 ok`: All 7 test connections succeeded with no timeouts.
  - `median`: The middle ping result out of 7 tries.
  - **2 ms tunnel margin:** Because any tunnel adds tiny packaging overhead, ABSyncs SP keeps **Direct** if both paths tie or WARP improves ping by less than `2 ms` (unless medians are within `2 ms` and WARP cuts jitter by more than `5 ms`). When WARP wins cleanly—like saving `62.9 ms` in the screenshot—ABSyncs SP automatically keeps WARP connected!
- **`Also use this target for Packet loss & Route trace`:** When checked, running **Packet loss** or **Route trace** tests the exact same server/host you selected here instead of `1.1.1.1`.

---

## 7. Router SQM & Ping Assistant

![Router SQM and Ping Assistant card](images/RouterSQM.PNG)

*Detects your router gateway, measures local LAN ping/jitter to the router, and calculates safe SQM/QoS speed caps.*

### What every word on this screen means

- **Detected gateway (`192.168.100.254`):** Your home router's IP address inside your network.
- **DNS (`127.0.2.2, 127.0.2.3`):** The address your PC asks to look up website names. *(Note: `127.0.2.x` appears when Cloudflare WARP is active on the PC; normally it shows your router IP or `1.1.1.1` / `8.8.8.8`.)*
- **`Test router & LAN`:** Sends quick pings *only inside your home* to your router.
  - If **router ping** is `1 ms` with `0–1 ms` jitter, your home cable/Wi-Fi is great—any lag is coming from outside (your ISP line or bufferbloat).
  - If **router ping** is high or bouncy (`10–50+ ms` jitter), fix your home **Wi-Fi signal** or switch to an **Ethernet cable** first!
- **What is `SQM` (`CAKE` / `fq_codel`)?**
  - **SQM** stands for *Smart Queue Management*, and **`CAKE`** / **`fq_codel`** are the smartest modern router queue engines (available on OpenWrt, GL.iNet, Asuswrt-Merlin, Ubiquiti, and gaming routers).
  - Imagine your home internet is a single-lane highway. Without SQM, a family member's giant download or cloud backup clogs the road, trapping tiny game packets in traffic (**bufferbloat**). SQM acts like a smart traffic light that always lets tiny game and voice packets cut to the front of the line.
- **Why does it recommend `88%` download and `85%` upload (`9.8` of `11.1 Mbps` down, `0.3` of `0.4 Mbps` up)?**
  - Your ISP's modem has a dumb, oversized buffer. If you let your router push 100% of your internet speed, the traffic jam moves into your ISP's modem where your router cannot control it. Setting your router's QoS/SQM cap to **88% down / 85% up** keeps your router in control so ping stays flat even when other people watch 4K video or download files.
- **Why you open your router manually in a browser:** Different routers use different admin IP addresses or custom ports (for example `http://192.168.1.1`, `http://192.168.100.254:8080`, or `https://192.168.1.1:8443`). ABSyncs SP shows your detected gateway IP (`192.168.100.254`) and copies your IP/MAC/SQM guide via **Copy router guide** so you can enter your router's exact address and port in your browser.
- **Static DHCP lease (IP reservation):** Inside your router settings, reserve your PC's IP (`192.168.100.2`) for its hardware MAC (`F4-39-09-30-02-37`) so your router's priority rule always points to your PC.

---

## 8. Windows Hotspot & Dual-NIC Gateway

![Windows Hotspot and Dual-NIC Gateway card](images/WindowsHotSpot.PNG)

*Legitimate Windows sharing options so other home devices can intentionally connect through this PC as their gateway.*

### What every word on this screen means

- **No ARP spoofing (Important safety rule):** ABSyncs SP never tricks or hijacks other people's PCs on your home network. Any console, phone, or second PC using this feature connects **on purpose** to this PC's Wi-Fi Hotspot or second network port.
- **Hotspot (`Unavailable`, `On`, or `Off`):**
  - **Windows Mobile Hotspot** uses your PC's Wi-Fi card to create a mini Wi-Fi network sharing your PC's internet connection.
  - On a desktop PC with **no Wi-Fi card**, it displays `Hotspot: Unavailable` (as seen in the screenshot). On laptops or PCs with Wi-Fi, you can click **Start hotspot**, **Stop hotspot**, or **Hotspot settings**.
- **Dual-NIC NAT Gateway (`Upstream WAN`, `Downstream LAN`, `Gateway IP`):**
  - **NIC** simply means *Network Interface Card* (an Ethernet port or Wi-Fi adapter).
  - **Upstream WAN:** The port on your PC plugged into your home router/internet.
  - **Downstream LAN:** A **second physical network port** (like a USB-to-Ethernet adapter or second Ethernet card) plugged into another PC or network switch. *(Do not pick virtual adapters like CloudflareWARP here.)*
  - **NAT (`192.168.138.0/24`):** *Network Address Translation* — lets devices connected to your second port share your PC's internet connection using private addresses like `192.168.138.10`, subnet mask `255.255.255.0`, gateway `192.168.138.1`, DNS `1.1.1.1`.
  - **IP forwarding:** Windows' internal switch allowing packets to pass from the second port out to the internet port.
  - **ARP table (Connected clients):** Windows' list of devices currently connected through your Hotspot or second LAN port (showing each device's IP and MAC address).
  - **`Disable & restore`:** Removes the NAT rule and restores every saved Windows adapter and IP-forwarding setting back to normal.
- **Honest limit note at the bottom:** Stock Windows NAT shares internet cleanly and protects this PC with Windows QoS, **but** Windows itself does not include per-client SQM (`fq_codel`/`CAKE`) queue shaping for devices behind it. For whole-home shaping across all family devices, router SQM (Section 7) is still the best fix.

---

## 9. Diagnostic Results: Bufferbloat, Packet Loss, DNS & Adapters

![Diagnostic summary cards, DNS benchmark, and Network Adapter Diagnostics](images/diagnoseresult.PNG)

*The four summary cards (Bufferbloat, Packet Loss, Background Traffic, WARP Comparison), plus DNS Benchmark and Network Adapter Diagnostics.*

### What every metric and result means

- **BUFFERBLOAT (`F` · `Idle 5ms → Loaded 190ms (+185ms)`):**
  - **What is Bufferbloat?** When nobody is downloading or uploading, ping is low (`5 ms` in this image). When someone saturates the connection, cheap modems/routers pile packets into a giant waiting queue ("buffer"), causing ping to explode (`190 ms`, a `+185 ms` jump = Grade **F**!).
  - **Grades explained:**
    - **A+ (`< 5 ms` jump):** Virtually zero lag under load.
    - **A (`< 15 ms` jump):** Great for gaming even while others browse.
    - **B (`< 30 ms` jump):** Good, minor spikes only during heavy load.
    - **C (`< 60 ms` jump):** Noticeable lag when others download/upload.
    - **D / F (`60+ ms` / `120+ ms` jump):** Severe lag spikes whenever the line is busy—enable **SQM** on your router (Section 7) or limit heavy background apps (Section 4)!
- **PACKET LOSS (`45%` · `1.1.1.1 · Avg 6 ms · Jitter 1,2 ms · 11/20 ok`):**
  - Your data travels in tiny pieces called **packets**. `11/20 ok` (`45%` loss) means 9 out of 20 test packets never came back!
  - **0% loss is normal.** Even **1–5% packet loss** in games causes missed hits, frozen players, or sudden disconnects.
  - *Note:* High loss during `Diagnose all` or on a busy line can point to weak Wi-Fi, a bad cable, heavy ISP congestion, or a router/firewall dropping ICMP pings. Run **Packet loss** on its own when the line is quiet to double-check.
- **BACKGROUND TRAFFIC (`0,0↓ / 0,0↑` · `Background traffic is low.`):**
  - A 1-second check of how much data is flowing in (`↓`) and out (`↑`) of your active internet adapters. Above `2.0 Mbps` warns you that a background download or stream is active.
- **WARP COMPARISON:** Shows the live measuring status or final winner between Direct and WARP, plus a quick link to the Cloudflare WARP website.
- **DNS BENCHMARK (`Cloudflare 1.1.1.1 8,5 ms`, `Google 8.8.8.8 359,3 ms`, `Quad9/OpenDNS Timeout`):**
  - **DNS** is the internet's phonebook—it turns website/matchmaking names into numeric IP addresses.
  - Faster DNS helps web pages load and game launchers connect faster, **not** your in-game match ping once connected. `Timeout` means that DNS server didn't reply within 1.5 seconds (blocked or unreachable on your network/tunnel).
- **NETWORK ADAPTER DIAGNOSTICS:**
  - **`Link speed <= 100 Mbps (check cable/port)`:** Your Ethernet cable or router port is running at `100 Mbps` instead of `1,000 Mbps` (1 Gbps). If your internet plan is under 100 Mbps (like 20–50 Mbps), this won't slow your internet, though for 200+ Mbps fiber plans, check your cable (Cat5e/Cat6) or router port.
  - **`No IPv4 default gateway`:** Normal for virtual adapters (VMware, WSL, Windows WFP/QoS filter drivers) because they do not connect directly to your router.

---

## 10. Route Diagnostics (Traceroute)

![Route Diagnostics Traceroute output](images/TraceRoute.PNG)

*Shows every stop ("hop") your packets pass through on the way to the target server.*

### How normal people should read a Traceroute

- Each **Hop** is one router along the road from your house to the server (`1.1.1.1` or your chosen target):
  - **Hop 1 (`192.168.100.254` · `1 ms`):** Your own home router! `1 ms` means your Ethernet cable or Wi-Fi inside the house is instant.
  - **Hops 2–5:** Your ISP's regional and backbone routers carrying your signal across the internet.
  - **Hop 6 (`1.1.1.1` · `5 ms`):** The destination server itself.
- **Why does Hop 2 show `24 ms` while Hop 6 shows `5 ms`?**
  - **Don't panic if one middle hop looks high or says `Timeout`!** Many ISP routers treat answering traceroute probes as low priority while still passing your actual game traffic at full speed.
  - What actually matters is the **final hop** (`Hop 6: 5 ms`) and whether a high jump (`+40 ms`) starts at a hop and **stays high all the way to the end**.

---

## 11. Hardware Specifications

![Hardware Specifications screen](images/hardwarespecification.PNG)

*Summarizes the PC hardware and network interfaces detected by Windows.*

### What every section means

- **PROCESSOR (CPU):** Your computer's brain (e.g., `Intel Core i5-8500 @ 3.00GHz`, `6 cores · 6 logical · X64`). More cores help games, Discord, browser tabs, and streams run together without stuttering.
- **GRAPHICS (GPU):** Your video/graphics processor (`Intel UHD Graphics 630`), its dedicated video memory (**VRAM**), and its installed **Driver** version. *(Remote display adapters like RDP/VNC are automatically skipped.)*
- **MEMORY (RAM):** Your PC's fast working memory (`11.9 GB Physical RAM`) plus your exact Windows version, build number, and PC name.
- **MOTHERBOARD & BIOS:** Your main circuit board model (`HP 843C`) and **BIOS** (system startup firmware) version.
- **STORAGE DRIVES:** Free space vs total capacity on each drive (`C:\`, `D:\`). **NTFS** is the standard Windows drive file system. Keeping at least 10–15% free space on `C:\` helps Windows and games avoid stutters.
- **NETWORK ADAPTERS:** Every physical and virtual network adapter Windows sees, whether it is **Up** (active) or **NotPresent**, and its link speed (`100 Mbps`, `10000 Mbps`, etc.).

---

## Quick Dictionary of Technical Words (Plain-English Cheat Sheet)

| Term on screen | Plain-English meaning |
|---|---|
| **Ping / Latency / RTT (`ms`)** | Time for a signal to go to a server and come back (`1,000 ms = 1 sec`). Lower = faster response. |
| **Jitter (`ms`)** | How much your ping bounces up and down. Lower = smoother, no rubber-banding. |
| **Mbps / Kbps** | Internet speed units (`1,000 Kbps = 1 Mbps`; `8 Mbps ≈ 1 MB/s` download). |
| **Bufferbloat** | Ping shooting up when someone downloads or uploads, because the router's waiting queue gets stuffed. |
| **Packet loss (`%`)** | Percentage of data packets that vanished on the way. Ideal is `0%`. |
| **DNS** | The internet's phonebook (turns names like `google.com` into numeric IPs). Speeds up connecting, not in-game ping. |
| **Gateway (`Router`)** | Your home router's IP address—the door out to the internet. |
| **MAC address** | Your network card's unique hardware ID (like a serial number / license plate). |
| **Private profile** | Windows' label for your trusted home/work network (vs Public Wi-Fi). |
| **QoS** | *Quality of Service* — rules deciding which apps go first and which get speed-capped. |
| **DSCP (`0–63`)** | A priority sticker on outgoing packets (`EF 46` = urgent voice/game, `AF41 34` = video calls, `AF31 26` = interactive work). |
| **SQM (`CAKE` / `fq_codel`)** | Smart Queue Management in compatible routers that stops big downloads from ruining game ping. |
| **Cloudflare WARP / MASQUE** | A free encrypted tunnel that can avoid bad ISP routes when Direct ping is high. |
| **NIC / NAT / ARP** | **NIC** = network port/card; **NAT** = sharing one internet connection with multiple devices; **ARP** = list of connected local devices. |
| **Hop (Traceroute)** | One router stop along the path between your PC and a server. |

---

## About and help

Open **About ABSyncs SP** in the app for version (`1.0.5`) and contact details. For the website Game Ping tool, visit [absyncs.xyz/games](https://absyncs.xyz/games) (it is a separate web tool, not built into the desktop app).

© 2026 ABSyncs Software. All rights reserved.
