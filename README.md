# Wi-Fi Router Optimizer Prompt

**[हिंदी में पढ़ें](README.hi.md)**

A copy-paste prompt that turns any AI assistant (Claude, ChatGPT, Gemini, and others) into a careful network engineer for your home Wi-Fi router. It works with the router your internet provider gave you (JioFiber, Jio AirFiber, Airtel Xstream, BSNL, ACT and others), routers you bought (TP-Link, Mercusys, D-Link, Tenda, Netgear, ASUS, Xiaomi and more), mesh systems and 4G/5G hotspots. You can use it from a laptop, or with just your phone.

The AI **runs speed tests first**, reads your Wi-Fi signal, the channels your neighbours use and your router's current settings, and works out what is actually slowing you down. It then shows you a list of the best settings for *your* home, with the reason for each one, and **changes nothing until you approve**. It backs up the router, applies the changes in stages, **re-tests after each stage**, undoes anything that made things worse, and finishes with a **before/after report with measured numbers**.

➡️ **The prompt is in [PROMPT.md](PROMPT.md).**

> ⚠️ Copy the prompt only from this page (github.com/beebom-team/wifi-router-optimizer-prompt). Don't use copies forwarded on WhatsApp, Telegram or other sites. A changed prompt could make the AI change the wrong settings.

> 🧪 This prompt has been tested on one router so far ([result below](#real-world-result-linksys-ea7300)). If you try it, please [report your router](#report-your-router) so we can add more results here.

### What's new
- **18 Dec 2026:** works properly with ISP routers (JioFiber, Jio AirFiber, Airtel Xstream Fiber and AirFiber, BSNL, ACT and others): the AI changes what your home login allows, never tries hidden ISP passwords, and checks your set-top box and landline afterwards. It finds your own router (for example a TP-Link) even when it sits behind the ISP's router, and handles 5G home internet and 4G hotspots. New **phone-only mode** if you don't have a laptop. The AI **never tells you to buy a new router or upgrade your plan**: every suggestion uses what you already have. Fixed: the no-install speed test (Cloudflare now refuses downloads of 100 MB or more), and Windows 11 24H2's new location-permission prompt. The prompt's first line now shows its version date.

If you copied the prompt before 18 Dec 2026, copy it again.

## Real-world result: Linksys EA7300

A real run of this prompt (Claude Code in the Claude desktop app, with a browser), December 2026. Setup: Linksys EA7300 v1 (Wi-Fi 5, AC1750) behind the ISP's router (double NAT), 1 Gbps fibre plan, Windows 11 laptop with an Intel Wi-Fi 7 card, a crowded apartment (45 networks in range). Ookla Speedtest CLI, same server and same spot before and after; medians of 3 runs.

**Where the laptop is normally used**

| | Before | After | Change |
|---|---|---|---|
| ⬇️ Download | 184.1 Mbps | **413.5 Mbps** | **+125%** |
| ⬆️ Upload | 93.6 Mbps | **195.1 Mbps** | **+108%** |
| Latency during download | 28.3 ms | 18.4 ms | −35% |
| Router ping, worst of 100 | 67 ms | 10 ms | −85% |
| Router ping spikes > 30 ms | 2 | 0 | |
| Wi-Fi link rate | 585 Mbps | 866.7 Mbps | +48% |
| DNS lookup (router) | 13.9 ms | 2.2 ms | −84% |

**The problem room** (1 run each)

| | Before | After | Change |
|---|---|---|---|
| ⬇️ Download | 43.9 Mbps | **231.7 Mbps** | **5.3×** |
| ⬆️ Upload | 3.6 Mbps | **84.2 Mbps** | **23×** |
| Latency during upload | 392.7 ms | 12.8 ms | −97% |
| Bufferbloat grade | **D** | **A** | |
| Router ping spikes > 30 ms (of 100) | 36 | 0 | |
| Router ping, worst of 100 | 413 ms | 20 ms | −95% |

**What made the difference**

- ✅ **Kept: official firmware update.** The router was on 2020 firmware even though "automatic updates" was switched on. The router's own update button installed a 2026 version, and no settings were reset. This was the only change kept.
- ↩️ **Tested and undone: 5 GHz channel 149 → 36.** Channel 36 had fewer neighbours, but download fell 28%, because this router sends a weaker signal (about 7–10 dB less) on channels 36–48. The quick re-test after each stage caught it, and the AI put channel 149 back.
- 🔌 **The cable test showed the real limit:** 941 Mbps over a cable to the same router, against 413.5 Mbps on Wi-Fi. The Wi-Fi 5 router itself is the limit for a Wi-Fi 7 laptop, so no more setting changes were proposed. (The prompt now states a limit like this as a plain fact, and never tells you to buy anything.)

Honest notes: the after-tests ran about 2 hours after the before-tests, and neighbours' traffic changes through the day, so part of the gain may come from that. About 5.6 GB of data was used by all speed tests. The lessons from this run (cable reference test, fresh neighbour scan, per-channel signal strength, 2.4 GHz fall-back after router restarts, and redacting speed test files) are now part of [PROMPT.md](PROMPT.md).

## Quick start

1. Find your router's admin login: usually on a sticker under the router, and often **not** the same as your Wi-Fi password ([Step 1](#step-1-find-your-routers-login)).
2. Put your laptop (or phone) where you normally use Wi-Fi, plugged into power, with no Ethernet cable ([Step 2](#step-2-pick-the-test-spot)).
3. Paste the prompt into your AI. An AI that can run commands and control a browser does everything itself ([Step 3](#step-3-give-the-prompt-to-your-ai)).
4. Sign in to the router page yourself when the AI asks. The AI never types your passwords ([Step 4](#step-4-sign-in-to-the-router-yourself)).
5. Read the plan, reply `go` (or pick items), and let it apply and re-test ([Steps 5–7](#step-5-review-the-plan)).
6. Read your before/after report ([Step 8](#step-8-read-your-report)).

## Works with your router

| Your setup | What the AI does |
|---|---|
| **ISP fibre router** (JioFiber, Airtel Xstream Fiber, BSNL Bharat Fibre, ACT, Excitel, Hathway, Tata Play Fiber…) | Measures everything, then changes the Wi-Fi settings your home login allows (usually channel, channel width, security and band). For anything locked by the ISP, it gives advice instead, and never tries hidden ISP passwords. Afterwards it checks your set-top box and landline, and reminds you to check the settings again in a day, because ISPs can push old settings back |
| **Your own router behind the ISP's** (for example a TP-Link plugged into a Jio or Airtel router) | Finds your router even in access-point mode, tunes it, and checks that the two Wi-Fi networks aren't fighting over the same channels |
| **Routers you bought** (TP-Link Archer, Mercusys, D-Link, Tenda, Netgear, ASUS, Xiaomi, Huawei, OpenWrt, UniFi…) | The full set: channels, widths, security, power, NAT acceleration, smart queue (bufferbloat fix), DNS and official firmware updates |
| **Mesh** (TP-Link Deco, eero, Google Nest Wifi, Orbi, AiMesh) | App-based systems have few settings, so the AI guides you step by step in the app, and focuses on node placement and wired backhaul if you already have a cable |
| **5G home internet** (Jio AirFiber, Airtel AirFiber) | Tunes the indoor Wi-Fi, reads the 5G signal if the page shows it, and gives placement advice for the 5G unit |
| **4G/5G hotspots and SIM routers** (JioFi and others) | Few settings, so mostly placement advice. It runs fewer speed tests if your plan has a daily data limit, and never touches the APN or SIM settings |

**It never tells you to buy something.** No "get a new router", no "upgrade your plan". Every suggestion uses the router, devices and plan you already have. If your plan is the limit (for example you already get 96 of your 100 Mbps), the report says so as a plain fact.

## What it does

| Step | What happens |
|---|---|
| 📏 **Measures before** | 3 speed tests on the same server (download, upload, latency at rest and **under load**, jitter, packet loss), a 100-ping test to the router, a large-packet test, DNS lookup speed, and a check for two routers in a row (double NAT) |
| 📡 **Reads your Wi-Fi** | Band, channel, channel width, Wi-Fi generation, signal in dBm, link rate, what your laptop's Wi-Fi card supports, and every neighbouring network on each channel |
| 🔎 **Finds the real bottleneck** | Wi-Fi link, router, internet plan, your laptop, a VPN, or DNS. If your Wi-Fi is already as fast as your plan, it tells you so instead of changing things for nothing |
| 📋 **Reads the router** | Every relevant setting (channel, width, security, WMM, power, Smart Connect, beamforming, OFDMA, NAT acceleration, QoS, DNS, firmware) without changing anything |
| ✅ **Shows a plan** | Numbered changes with the current value, the new value, *why* (from your numbers), the risk, and how to undo it. Grouped into pre-selected fixes, recommended, advanced experiments, security, and advice |
| 💾 **Backs up first** | Saves the router's settings file and writes `rollback.md` with every original value |
| ⚙️ **Applies in stages** | Firmware → router settings → 2.4 GHz → 5/6 GHz → bufferbloat fix → each experiment alone, with a quick speed test after every stage. A stage that makes things worse is undone |
| 📊 **Measures after and reports** | The same tests, same spot, same server, then `report.md` with every number before and after and which change helped how much |

## The settings it tunes

The prompt carries a rule set for modern home routers. It only proposes a change when your current value breaks one of these rules **or** your measurements point to it.

| Setting | What the prompt aims for | When |
|---|---|---|
| **2.4 GHz channel width** | 20 MHz | Pre-selected if it's 40 MHz and you have neighbours |
| **2.4 GHz channel** | 1, 6 or 11, whichever is least crowded | Pre-selected if Auto picked a busy or overlapping channel |
| **5 GHz channel width** | 80 MHz | Pre-selected if it's 20/40 MHz |
| **5 GHz channel** | The cleanest 80 MHz block, preferring non-DFS (36–48 or 149–161) | Pre-selected if Auto picked a crowded or radar (DFS) block |
| **Security** | WPA2-AES or WPA2/WPA3 mixed. Never TKIP/WEP (they cap Wi-Fi at 54 Mbps) | Pre-selected if TKIP/WEP/"WPA-Auto" |
| **WMM** | On (needed for full Wi-Fi 4/5/6/7 speed) | Pre-selected if off |
| **Wireless mode** | Newest standard + older ones (e.g. ax/ac/n) | Pre-selected if set to "N only", "Legacy", etc. |
| **Transmit power / eco mode** | Normal/high for a single router; Auto on mesh | Pre-selected if lowered |
| **Hardware NAT / NAT acceleration** | On for fast plans | Pre-selected if off and no QoS |
| **Firmware** | Latest official update from the router's own page | Pre-selected only if the router reports one (not beta) |
| **Bufferbloat (SQM / CAKE / Smart Queues)** | Limits at 90–95% of your measured speed | Recommended when latency under load is grade C or worse |
| **DNS** | The fastest resolver measured on your connection | Recommended only if your current DNS is measurably slower |
| **6 GHz (Wi-Fi 6E/7)** | On, 160 MHz (320 MHz on Wi-Fi 7), WPA3 | Recommended if your devices support it |
| **Band split / band steering** | Keep your current name on 2.4 GHz, add a "-5G" name | Recommended if devices stick to 2.4 GHz |
| **802.11k/v (mesh)** | On | Recommended on mesh systems |
| **160 MHz on 5 GHz, DFS, WPA3-only, 802.11r, disabling 802.11b, OFDMA/airtime-fairness tests, roaming assistant** | Tested one at a time | Advanced: kept only if it measurably helps |
| **Beacon interval, DTIM, RTS/fragmentation threshold, preamble, etc.** | Left at default | Never touched: old "tweak" guides are wrong about these on modern routers |

It also gives you **free advice for things only you can do**: joining the 5 GHz network name when your phone or laptop is stuck on the slower 2.4 GHz one, turning off AirDrop / Nearby Sharing when they cause lag spikes, Wi-Fi driver updates, router placement, placement of mesh nodes you already have, a cable for a TV or console near the router, turning off the Wi-Fi on an ISP router when your own router also broadcasts, and the numbers to show your ISP if the line itself is slower than your plan.

## Is this safe?

It is designed to be as safe as possible, but no tool can promise it works on every router. Read this before you start.

- **You approve every change.** Measuring and reading are read-only. Nothing changes until you reply to the plan.
- **The AI never types your passwords.** You sign in to the router yourself. The AI is told never to type, store or repeat the router password, the Wi-Fi password or your ISP login.
- **Backup first.** It saves the router's own settings backup (where the router offers one) and writes `rollback.md` with every original value, before the first change.
- **One stage at a time, re-tested.** If a stage makes speed or latency worse, it is undone straight away.
- **Things it never does:** factory reset, third-party firmware, changing your internet/WAN/PPPoE settings, the LAN IP or DHCP range, port forwarding, DMZ, turning off the firewall, enabling remote access, or setting a fake country to unlock channels. It won't rename your Wi-Fi, change its password or turn off 2.4 GHz unless you approve that exact item after a warning (smart-home devices often need 2.4 GHz).
- **Office, hostel and locked settings are left alone.** On your home ISP router, the AI changes only what your home login allows. If a setting is locked by your ISP, or the router belongs to your office, school, hostel or building, it stops at advice.
- **Numbers are measured, not guessed.** Every number in the report must come from a test saved in your folder, or say "not measured".
- **Expect short Wi-Fi drops.** Each Wi-Fi stage drops the connection for up to 2 minutes (some ISP routers restart fully, which takes 3–5 minutes). Tell the people at home.
- **No hidden ISP passwords, no hacks.** The AI uses only the login you have. It never tries "superadmin" passwords or unlocks greyed-out settings.

## Privacy

- The tests run between your computer, your router and public speed-test servers (Ookla, Cloudflare, or Apple's on a Mac).
- The AI you use sees what the commands and router pages show: your laptop's Wi-Fi details, the router model and settings, and nearby channels. If you use an online AI, this goes to that AI company like any other chat message.
- **Kept out of the chat and files:** your Wi-Fi name, neighbours' network names, MAC addresses, your public IP address, ISP account numbers, the router's serial number, and the names of devices on your network (often people's names). The prompt tells the AI to replace them with placeholders like `<MY-WIFI>`.
- Before you share any file from the folder publicly, check it yourself.

## What you need

| | |
|---|---|
| **A computer on Wi-Fi** | Windows, macOS or Linux laptop, at the spot where you use Wi-Fi. **No laptop?** A phone works too ([Option D](#step-3-give-the-prompt-to-your-ai)), with fewer measurements |
| **Your router's admin login** | Usually on a sticker on the router, or the password you set. If you don't have it, the AI still measures and gives advice, and can guide you in your ISP's app (JioHome, Airtel Thanks) |
| **An AI assistant** | Any. One that can run commands **and** control a browser is the easiest (see Step 3) |
| **About 30–60 minutes** | Most of it is testing; you only need to approve the plan and sign in |
| **Optional** | Your internet plan speed (from your bill or ISP app) |

## Step-by-step

### Step 1: Find your router's login

- Look at the sticker under or behind the router: it usually shows the admin address (for example `192.168.0.1`, `192.168.1.1`, `192.168.29.1` on JioFiber, `192.168.31.1` on Jio AirFiber and Xiaomi, `192.168.50.1` on ASUS, or a name like `tplinkwifi.net`) and the default username/password. The admin password is often **different** from your Wi-Fi password.
- If you changed it, use your own password. If the ISP set up the router and you don't have the password, the AI can still measure and give advice, guide you through the ISP's app, and you can ask your ISP for the login. **Don't factory-reset the router to get in:** on ISP routers that can wipe the internet settings.
- Some ISP routers ask you to set a new admin password the first time you sign in. Choose it yourself and write it down; the AI never sees it.
- Mesh systems like eero, Google Nest Wifi, TP-Link Deco and some Orbi models are managed in a phone app. That works too: the AI guides you through the app.

### Step 2: Pick the test spot

- Put the laptop **where you normally use Wi-Fi**, or in the room where Wi-Fi is worst. It must stay **in exactly this spot** for the before and after tests.
- **Unplug the Ethernet cable** if one is connected (otherwise the test measures the cable).
- Plug the laptop into power, and **pause your VPN**.
- Ask others at home to pause big downloads and 4K streaming during the tests, if possible.

### Step 3: Give the prompt to your AI

**Option A: an AI that runs commands and controls a browser (easiest, fully automatic).** For example:
- **Claude Code** or the **Claude desktop app's Code tab**, with the **Claude in Chrome** extension connected
- **ChatGPT Work** in the ChatGPT desktop app (it has a built-in browser), or Codex with a browser
- Gemini CLI or another agent with browser control

Make a new empty folder, for example `wifi-tune`, and open the AI there. Open [PROMPT.md](PROMPT.md), copy everything inside the grey box, and paste it. The AI runs the tests, opens the router page in the browser, and makes the approved changes itself.

**Option B: an AI that runs commands but has no browser** (for example Claude Code or Codex CLI without a browser extension). The AI runs every test itself and tells you exactly what to click in the router page; you click and tell it "done", and it re-tests.

**Option C: a chat AI** (ChatGPT, Claude.ai or Gemini on the web). Paste the prompt. The AI gives you one command at a time: run each in PowerShell (Windows) or Terminal (Mac) **inside the same folder**, and paste the output back. For the router, send it screenshots of the settings pages (hide any visible passwords first), and it tells you what to click.

**Short on time?** Tell the AI "quick" after pasting the prompt. It runs one speed test instead of three, skips the extra checks, and offers only the clearest fixes.

**Option D: only a phone** (the ChatGPT, Claude or Gemini app). Paste the prompt and tell the AI you have only a phone. You run the free **Speedtest by Ookla** app (the AI tells you to pick one server and keep it), and on Android a Wi-Fi scanner such as **WiFiman** (on iPhone, Apple's AirPort Utility has a Wi-Fi scanner you can switch on in Settings). Open the router page in your phone's browser, or your router's or ISP's app, and send screenshots; the AI tells you what to tap. Some tests (router ping, DNS timing) can't be done from a phone, and the report marks them "not measured".

**Your language:** you can write to the AI in Hindi, Tamil, Telugu, Bengali, Marathi or any other language, and it will reply in that language. Commands and setting names stay in English.

### Step 4: Sign in to the router yourself

When the AI opens the router page (or asks you to), **type the password yourself** (and any picture code) and tell the AI "done". The AI is told never to type your passwords. If the browser warns that the router's page is "not secure", that is normal for a router at a local address like `192.168.x.1`; click through it yourself.

### Step 5: Review the plan

The AI first shows a short diagnosis ("evidence → conclusion"), then the plan:

| Group | What it means | Selected? |
|---|---|---|
| **Group A** | Clear fixes with low risk (wrong security, width, channel, WMM, power, NAT acceleration, firmware) | ✅ Pre-selected |
| **Group B** | Recommended for your home, based on your numbers (bufferbloat fix, DNS, 6 GHz, band split, mesh roaming) | You choose |
| **Group C** | Advanced experiments (160 MHz, DFS, WPA3-only, 802.11r…), each tested alone and kept only if it helps | You choose |
| **Group S** | Security quick wins (WPS off, remote admin off, auto-update on) | You choose |
| **Group D** | Free advice only you can act on (which network name to join, placement, laptop and phone settings, ISP router Wi-Fi, what to tell your ISP) | Advice |

It also lists the settings that are **already right**, so you know they were checked.

Reply with what to apply, for example:

- `go` applies Group A
- `go, except A3` applies Group A without A3
- `go + B1, B2` Group A plus B1 and B2
- `go + all B + C1` Group A, all of Group B, and experiment C1
- `only B1` just B1

### Step 6: Let it apply the changes

The AI backs up the router, then applies your approved changes in stages and runs a quick speed test after each one. Your Wi-Fi drops for up to 2 minutes at each Wi-Fi stage; the AI waits and reconnects. If the laptop doesn't reconnect by itself, connect it from the Wi-Fi menu. If you approved a band split, join the new "-5G" name and type the password yourself.

### Step 7: Check your other devices

When the changes are done, check: phones and laptops browse, the TV plays a video, smart-home devices (plugs, bulbs, cameras, AC, printer) are online in their apps (some take 5–10 minutes), and a video call or game works if lag was your problem. Tell the AI. If something can't connect, it undoes the most likely change first.

### Step 8: Read your report

The AI repeats every test from the same spot and writes `report.md`:

- A one-line summary (for example *"Download +38%, latency under load 168 → 21 ms (C → A), router ping spikes 14 → 0"*)
- A before/after table: download, upload, idle latency, latency under load, bufferbloat grade, jitter, packet loss, router ping (average, max, spikes), channel, width, signal, link rate, DNS speed
- Every change with its old and new value, and which ones helped most (and which didn't)
- What still limits your speed and the most useful next step
- How to undo everything

Wi-Fi speeds normally vary by 5–15% between runs, so the report calls anything smaller than that "no real change".

## How to undo

- **One setting:** open `rollback.md`, find the item, and set the original value back on the page it names.
- **Everything:** on the router's Backup/Restore page, restore the backup file the AI saved in your folder (its name is in `report.md`).
- **If you can't reach the router:** connect a laptop to the router with a cable, open the admin address, and restore the backup. A factory reset (the pinhole button) is the very last resort: it erases all your settings, including your Wi-Fi name and password, and for ISP routers it may need the ISP's setup details.

## Files the AI creates

| File | What it is |
|---|---|
| `report.md` | The final before/after report |
| `baseline.md` | All "before" numbers in one table |
| `plan.md` | The full plan it proposed |
| `settings_before.md` | Every relevant router setting before any change (no passwords) |
| `rollback.md` | Original value and page path for every change |
| `change_log.csv` | What was changed, when, and whether it was kept or undone |
| `progress.md` | The stage in progress (used to resume after a Wi-Fi drop) |
| `wifi_before.txt` / `wifi_after.txt` | Your laptop's Wi-Fi link details |
| `scan_before.txt` | Neighbouring networks per channel (names hidden) |
| `ping_router_*.txt`, `ping_internet_*.txt`, `mtu_*.txt`, `trace_*.txt`, `dns_*.txt` | Latency, large-packet, double-NAT and DNS tests |
| `speedtest_before_*.json` / `speedtest_after_*.json` | The speed test results (or `.txt` for other tools), with your public IP, MAC address and result link removed |
| `speedtest_cable_*.json` | The cable reference test, if it was run |
| Router backup file | The router's own settings backup, if it offers one |

**Keep the folder.** Your backup and undo notes are in it.

## Troubleshooting

| Problem | Fix |
|---|---|
| `speedtest` is not recognized after installing | Close and reopen the terminal, or ask the AI to use the full path (`%LOCALAPPDATA%\Microsoft\WinGet\Links\speedtest.exe` on Windows) |
| The speed test asks to accept a license | Ookla's CLI asks once. The AI shows you the links and asks before accepting. If you'd rather not, it uses Cloudflare's test instead |
| `netsh wlan show interfaces` or `show networks` says it needs location permission (Windows 11 24H2 and newer) | Windows needs it to show Wi-Fi channel and signal details. Turn on Settings → Privacy & security → Location → *Location services* and *Let desktop apps access your location* (you can turn them off after), or say no: the AI then uses the router's own pages and marks the rest "not measured" |
| The router page won't open | Try the address on the sticker, or `192.168.0.1` / `192.168.1.1`, and try `https://` instead of `http://` (JioFiber may need it). Make sure the VPN is off. Some routers open their page only over a cable or in their app |
| I don't know the router's admin password | Check the sticker (it is often different from the Wi-Fi password), or ask your ISP. The AI can still measure and give advice. Don't factory-reset an ISP router to get in |
| The router asked me to set a new admin password | Some ISP routers do this at the first sign-in. Choose one yourself, write it down, and tell the AI "done" |
| My own router (TP-Link etc.) is plugged into the Jio / Airtel router | That's fine. The AI finds which device makes your Wi-Fi, tunes it, and checks the ISP router's Wi-Fi isn't fighting with it |
| The whole router restarted when a Wi-Fi setting was saved | Normal on some ISP routers. Internet, landline and TV box come back in 3–5 minutes; the AI waits |
| A changed setting was back to the old value a day later | ISPs (and their apps) can push settings remotely. Set it again from `rollback.md`'s list, or ask the AI |
| I have no laptop, only a phone | Use [Option D](#step-3-give-the-prompt-to-your-ai) |
| My laptop has no Ethernet port | The AI skips the cable test and says so. Nothing to buy |
| The router page says "not secure" | Normal for a home router's local page. Click *Advanced → Continue* yourself |
| The laptop didn't reconnect after a change | Pick your Wi-Fi from the Wi-Fi menu. If you approved a band split, join the new "-5G" name |
| After a router restart the laptop is on 2.4 GHz and slow | Common when both bands share one name. Turn Wi-Fi off and on in the Wi-Fi menu. The AI checks the band before and after each test and repeats a test if the band changed during it. Lasting fix on Windows: Wi-Fi adapter → *Advanced* → *Preferred Band* → prefer 5 GHz |
| The neighbour scan shows only my own network | Windows shows a cached list. Click the Wi-Fi icon in the taskbar (that rescans) or let the AI run its fresh-scan command |
| The router has a "Speed Check" / "Speed Test" button | On some routers it only opens a website, so it doesn't test the router. The AI uses a cable test into the router's LAN port instead |
| The cable test stops at about 94 Mbps | The USB Ethernet adapter is a "Fast Ethernet" (10/100) one. Use a Gigabit adapter |
| A smart plug / camera / printer went offline | Most only use 2.4 GHz and WPA2. Give it 10 minutes; if still offline, tell the AI: it undoes WPA3, 802.11r, the band split or DFS first |
| The router page logged out in the middle | Sign in again and tell the AI "done". It checks the last setting was saved |
| Speed got worse after a change | The AI undoes that stage automatically. If it's still worse, restore the backup file |
| Speed didn't improve at all | Often the Wi-Fi was already as fast as your plan, or the limit is distance/walls, your laptop's Wi-Fi card, or the ISP. The report says which |
| Lag spikes every second or so in games/calls | Usually your laptop's AirDrop/AWDL (Mac) or Nearby Sharing/Phone Link (Windows), not the router. The report has the switches |
| Speed drops a lot after turning on QoS/SQM | Many routers turn off NAT acceleration when QoS is on, which caps speed. The AI tests it and undoes it if the trade-off isn't worth it |
| My ISP router only lets me change the Wi-Fi name, password and channel | Normal for many ISP routers (for example JioFiber, Airtel Xstream). The AI changes only what's allowed and gives advice for the rest |
| My phone or laptop is on the 2.4 GHz network name and slow | If your router has two names (for example `name` and `name_5G`), join the 5G one when you're within a room or two of the router. The AI checks this for you |
| Wi-Fi drops for a minute every now and then | Possibly a DFS channel switching away from radar. Ask the AI to move 5 GHz to a non-DFS block (36–48 or 149–161) |
| The chat AI says the prompt is too long | Download PROMPT.md and attach the file to the chat instead of pasting it |

## FAQ

**Will this make my internet faster than my plan?** No setting can. If your Wi-Fi already reaches 90% or more of your plan near the router, the router isn't holding you back, and the report says so. What it often *can* improve: speed in far rooms, lag in games and calls (bufferbloat), random spikes, and devices stuck on slow settings like TKIP, 20/40 MHz or the 2.4 GHz network.

**Will it tell me to buy a new router or a faster plan?** No. The prompt forbids it. Every suggestion uses what you already have; if the plan or the router is the limit, the report says so as a fact with your numbers.

**Why does it test from the same spot every time?** Wi-Fi speed changes a lot with distance, walls and even how the laptop faces. Testing from the exact same spot, on the same server, is the only way to show what the *settings* changed.

**Why doesn't the AI type my router password?** Passwords should stay with you. You sign in once in the browser; the AI does the rest.

**What is bufferbloat?** When your connection is busy (a download, a backup, someone streaming), the router's queue fills up and every other packet waits in line. That shows up as lag in games and choppy calls even when the speed test looks fine. The prompt measures latency under load and, if it's bad, turns on your router's smart queue (SQM/CAKE/Smart Queues) where available.

**Should I use 160 MHz?** Only if your laptop supports it, your plan is fast, and your neighbours aren't using the same channels. It is offered as an experiment, tested alone, and kept only if it's measurably faster without adding lag spikes.

**Will changing DNS make my internet faster?** It can make pages start loading a little sooner, never faster downloads. The prompt changes DNS only if your current one is measurably slower.

**Does it work with my ISP's router (JioFiber, Jio AirFiber, Airtel, ACT, BSNL, etc.)?** Yes. It measures and reads whatever the router shows. Many ISP routers only allow changes to the Wi-Fi name, password, security, band, channel and width; the AI changes only what's allowed, gives advice for the rest, and checks your set-top box and landline afterwards. It never changes the internet (WAN), fibre, landline, TV or remote-management pages.

**Does it work with a 4G/5G hotspot or Jio AirFiber?** Yes, with fewer settings. The speed of these mostly depends on the mobile signal, so most of the advice is about where to put the device, and the AI runs fewer speed tests if you have a daily data limit.

**I only have a phone. Can I use it?** Yes, with Option D. You get speed, latency-under-load and channel checks, and the AI guides you through the router page or app.

**Does it work with mesh (Deco, eero, Nest, Orbi, AiMesh)?** Yes. App-based mesh systems have fewer settings, so the AI focuses on placement, wired backhaul, and the app's own options, and guides you step by step.

**Do I need a paid AI subscription?** No. Options C and D work with the free versions of ChatGPT, Claude.ai and Gemini. The fully automatic Option A tools (Claude Code with Claude in Chrome, ChatGPT Work) may need a paid plan; check the tool's own pricing.

**Is it reversible?** Yes. The router's own backup is saved first, and every original value is in `rollback.md`. The only change that isn't simply reversible is a firmware update, which is why it needs your OK and is never a beta.

## Report your router

Tried it? Tell us how it went, especially your before/after table. Every report helps the prompt handle more routers.

➡️ **[Report your router](https://github.com/beebom-team/wifi-router-optimizer-prompt/issues/new?template=router-report.yml)** (needs a free GitHub account). Include the prompt version (the first line of the prompt), your ISP, the router model, firmware, which AI you used, which step had a problem (if any), and the before/after table from your `report.md`. Don't paste your Wi-Fi name, passwords, MAC addresses or public IP address.

## More prompts from Beebom

Free copy-paste prompts in the same style, for your other devices:

- **[Windows Laptop Optimizer Prompt](https://github.com/beebom-team/windows-laptop-optimizer-prompt)**: checks and measures your Windows laptop, then speeds it up with safe changes you approve, and reports what improved.
- **[Android Phones Debloat Prompt](https://github.com/beebom-team/android-debloat-prompt)**: removes pre-installed bloatware from your Android phone over a USB cable, with an undo file for every app. No root needed.

## Credits

Created by Ramjie Wassane from [Beebom](https://beebom.com).

Built on public work by others:
- [zemul/wifi-optimizer](https://github.com/zemul/wifi-optimizer) (MIT): the "router ping tail latency first" method and the AirDrop/AWDL and Nearby Sharing spike checks.
- [OpenWrt SQM documentation](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm): setting smart-queue limits from measured speed.
- [Waveform bufferbloat test](https://www.waveform.com/tools/bufferbloat) and [Cloudflare speed test](https://speed.cloudflare.com) for latency-under-load measurement, and [Ookla Speedtest CLI](https://www.speedtest.net/apps/cli).
- [ASUS Professional Wireless settings FAQ](https://www.asus.com/support/faq/1011438/): manufacturers recommend defaults for most advanced radio settings, which is why the prompt only changes them for a measured reason.

Use at your own risk. Router settings vary by model and firmware, so read every item before you approve it.
