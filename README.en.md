# WarpBypass

[Русский](README.md) | **English**

<img src=".github/assets/banner.png" alt="WarpBypass Banner" width="100%">
<p align="center">
  <a href="https://github.com/BushHub/WarpBypass/releases/latest"><img src="https://img.shields.io/github/v/release/BushHub/WarpBypass?style=for-the-badge&logo=github&color=blue" alt="Latest Release"></a>
  <a href="https://github.com/BushHub/WarpBypass/releases"><img src="https://img.shields.io/github/downloads/BushHub/WarpBypass/total?style=for-the-badge&logo=github&color=brightgreen" alt="Total Downloads"></a>
  <a href="https://github.com/BushHub/WarpBypass/stargazers"><img src="https://img.shields.io/github/stars/BushHub/WarpBypass?style=for-the-badge&logo=github&color=yellow" alt="Stars"></a>
  <a href="https://github.com/BushHub/WarpBypass/issues"><img src="https://img.shields.io/github/issues/BushHub/WarpBypass?style=for-the-badge&logo=github&color=orange" alt="Issues"></a>
  <a href="https://github.com/BushHub/WarpBypass/blob/main/LICENSE"><img src="https://img.shields.io/github/license/BushHub/WarpBypass?style=for-the-badge&color=blueviolet" alt="License"></a>
  <img src="https://img.shields.io/badge/OS-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows" alt="Windows Support">
  <a href="https://github.com/BushHub"><img src="https://img.shields.io/badge/Author-BUSH-9c27b0?style=for-the-badge&logo=github" alt="Author BUSH"></a>
  <a href="https://t.me/bushsquad"><img src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Community"></a>
  <a href="https://discord.gg/ebush"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord Server"></a>
</p>

**WarpBypass** is a single Windows file that automatically sets up and runs Cloudflare WARP together with packet masking (Zapret). Pick a profile and press Enter: the program downloads the components, connects the tunnel and shows the connection state.

It is made for people who need Discord (voice channels and streams), video hosting, gaming services and other platforms to work reliably, while Russian sites should still open directly.

It helps when Cloudflare WARP does not connect in Russia or another country where the ISP uses DPI: an endless "Connecting…", the `Failed to communicate with the WARP API` error, Discord voice channels that do not work, YouTube that does not load.

---

## How it works

1. **Zapret 2 (`winws2`)** masks packets so that your ISP does not interfere with the connection to Cloudflare WARP.
2. **Cloudflare WARP** brings the tunnel up. Zapret keeps running after the connection: if WARP reconnects by itself (a dropped link, a network change), the masking is already in place. Stopping Zapret after connecting can be turned on in "Settings → Connection".
3. **"Russia direct"** (optional) sends Russian domains and IP addresses around WARP, so banks, government services and similar sites work as usual.

---

## Features

**Connection**
- Full automation: the program downloads Zapret, installs Cloudflare WARP (if it is missing), registers the client and connects the tunnel.
- First-run wizard: just press Enter, the recommended values are chosen by default.
- Autostart of the last profile (no delay by default), pause and resume, one-key reconnect.
- Re-register WARP (`I`): a new client registration, usually with a different IP address; the program shows the old and the new one.
- WARP+ support: the license key is applied on every registration, and the IP line shows whether it is active (`[WARP+]`).

**Bypassing blocks**
- Zapret 2.0 by [Flowseal](https://github.com/Flowseal/zapret-discord-youtube): the program installs a tested release (currently `2.0.0`) and verifies the archive checksum. A new Zapret version arrives only with a WarpBypass update.
- Profile test: the program checks the Zapret profiles one by one (connection to YouTube, Discord and the WARP registration server) and suggests the best one for your ISP.
- Zapret always exits together with the program, even if the window is closed with the X button in the middle of connecting.
- TCP timestamps are turned on before a profile starts, as Flowseal does: the strategies rely on them.

**"Russia direct" routing**
- Rules live in the repository and are cached locally, the list can be updated in one click.
- Parallel application (up to 30 `warp-cli` calls), retries when the service fails, entries already covered by wildcards such as `*.ru` are skipped.
- View the active rules and turn everything off with a single menu item.

**Diagnostics**
- Availability check of popular services on the session screen (once, periodic or off), the host list is editable.
- WARP statistics: MTU, speed, packet loss, latency.
- Progress indicators for long operations: downloads, WARP installation, waiting for the service.
- Log in `%LOCALAPPDATA%\WarpBypass\logs` (kept for 7 days): the Zapret command line and its output, WARP registration and connection. The folder opens from "Settings → Diagnostics → Log folder", attach the file of the day to an issue.

**Interface and safety**
- Two interface languages, English and Russian: chosen in the wizard and in "Settings → System", the Windows language is the default.
- A downloaded update is verified before installation (version and SHA256 checksum).
- Mouse selection mode is disabled in the console so that an accidental click cannot pause the program.
- Full uninstall with an option to remove the Cloudflare WARP client as well.

---

## Quick start

1. [Download the latest `WarpBypass.bat`](https://github.com/BushHub/WarpBypass/releases/latest/download/WarpBypass.bat) and run it.
2. Windows may show an "Unable to verify the publisher" warning: the file has no digital signature. Confirm the launch, then the UAC prompt (administrator rights are needed for services, the driver and network settings).
3. Go through the first-run wizard: language, automatic updates, "Russia direct", profile. If you just press Enter, the recommended values are chosen (profile `general (ALT14)`).
4. The program downloads the components, installs WARP, connects and opens the session screen.
5. To finish and restore the network to its original state, press `Q`.

### Controls

| Key | Session screen |
|---|---|
| `P` / `R` | Pause / resume the tunnel |
| `C` | Reconnect the tunnel |
| `I` | Re-register WARP |
| `M` | Change the bypass profile |
| `S` | Settings |
| `Q` | Disconnect and exit |
| `Enter` | Refresh the IP address and the availability check |

In the main menu enter a profile number, `S` opens the settings, `Q` closes the program.

---

## Settings (key `S`)

| Section | Contents |
|---|---|
| **Connection** | Autostart of the last profile, autostart delay (0 sec by default), DNS cache flush before connecting, stopping Zapret after connecting (off by default) |
| **Routing** | "Russia direct": enable, update the list, show the rules, disable |
| **Diagnostics** | Availability check (mode, interval, host list), WARP statistics, profile test, log folder |
| **System** | Interface language, WARP+ key, automatic updates, settings reset, uninstall |

---

## What changes on your system

- Program files live in `%LOCALAPPDATA%\WarpBypass` (settings, Zapret, rule lists, logs). "Settings → System → Uninstall" removes them.
- If Cloudflare WARP is not installed, the program downloads it from Cloudflare and installs it.
- Zapret is downloaded from a [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube/releases) release; the WinDivert driver is used only while `winws2` is running. Your `*-user.txt` lists and the Game Filter and YouTube WS settings are kept when Zapret is updated.
- TCP timestamps are turned on before Zapret starts (`netsh interface tcp set global timestamps=enabled`), as in Flowseal's `service.bat`.
- The `CloudflareWARP` service is set to manual start and the autostart of the WARP client window is disabled: the tunnel is controlled by WarpBypass.
- On a full uninstall you can remove the WARP client as well (yes by default) or keep it and restore its settings.

---

## FAQ

**Why does Cloudflare WARP not connect in Russia?** ISPs use DPI to detect and drop WARP's connection to Cloudflare servers, and sometimes the client registration request as well. WarpBypass starts Zapret before WARP: the packets are masked and WARP connects as usual. If the default profile does not help, use "Settings → Diagnostics → Profile test".

**How is WarpBypass different from plain Zapret (zapret-discord-youtube)?** Zapret on its own masks traffic to the services in its lists. WarpBypass uses Zapret to bring up a full Cloudflare WARP tunnel that carries all traffic, while Russian sites can still open directly. There is nothing to configure: the program downloads Zapret and installs WARP by itself.

**Is it free? Do I need an account?** Yes, it is free and needs no account. Cloudflare WARP is free, Zapret is openly distributed, and the WarpBypass source code is in this repository. A WARP+ key can be added in "Settings → System" if you have one.

**Does Zapret stop after WARP connects?** No. Starting with 5.2.0 Zapret keeps running as long as the program is open: if WARP reconnects by itself (a dropped link, a network change), the masking is already in place. If you need to, turn on "Stop Zapret after connecting" in "Settings → Connection", it is off by default.

**Does WarpBypass work on phones, macOS or Linux?** No, only on Windows 10 and 11.

**Windows says "Unable to verify the publisher".** This is the standard warning for any unsigned file from the Internet. The source code is open and updates are verified by checksum. After the first run the program removes the "downloaded from the Internet" mark from itself, and the warning no longer appears.

**The profile does not work on my ISP.** Open "Settings → Diagnostics → Profile test": the program checks all profiles and suggests the best one. You can also turn on the DNS cache flush in "Settings → Connection".

**How do I check that the WARP+ key works?** After connecting, the "External IP address" line should be marked `[WARP+]`. Keys from public sources often have no free devices left, then it stays `[WARP]`.

**Why does connecting take up to a minute after the rules are applied?** The WARP service reloads more than a thousand routing rules. This is expected, a progress indicator is shown.

**Zapret is downloaded again after updating to 5.2.** This is expected: starting with 5.2.0 the program works with Zapret 2.0 (`winws2.exe` and Lua strategies) and replaces the old copy with `winws.exe` once. If the download fails, the program keeps working on the old copy and tries again in a few hours.

**What to attach to an issue?** The log file from "Settings → Diagnostics → Log folder", your Windows version, ISP and network type (home or mobile).

**Antivirus blocks the download or the launch.** Zapret uses the WinDivert driver, which some antivirus programs consider suspicious. Add the `%LOCALAPPDATA%\WarpBypass` folder to the exclusions.

**Cloudflare WARP does not download (не скачивается Cloudflare WARP).** Your ISP may block `downloads.cloudflareclient.com`. The program tries several addresses and `winget`, and shows the reason if all of them fail. Download the Cloudflare WARP installer (the `.msi` file) manually from [1.1.1.1](https://1.1.1.1), using a browser or a VPN, and put it next to `WarpBypass.bat`, in `%LOCALAPPDATA%\WarpBypass` or in Downloads: on the next start the program finds and installs it by itself. You can also simply install WARP from 1.1.1.1 and start the program again.

**How do I update?** The program offers an update at startup. Manually: download the [latest release](https://github.com/BushHub/WarpBypass/releases/latest) and replace the file.

Did not find an answer? Open an [issue](https://github.com/BushHub/WarpBypass/issues/new/choose) or ask in [Telegram](https://t.me/bushsquad) / [Discord](https://discord.gg/ebush).

---

## Requirements

Windows 10 or 11, administrator rights, an Internet connection. The built-in Windows PowerShell 5.1 is enough, nothing else has to be installed.

## Tech stack

* **[zapret2](https://github.com/bol-van/zapret2) as built by [Flowseal](https://github.com/Flowseal/zapret-discord-youtube):** low-level packet masking.
* **Cloudflare WARP (`warp-cli`):** the official console client that provides the tunnel.

---

## ⭐ Support the project

If the project is useful to you, give the repository a **Star** (the button at the top right of this page).

---
*Created by BUSH*
