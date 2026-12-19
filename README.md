<div align="center">

<img src="docs/logo.png" alt="AnliDroid logo" width="140">

# AnliDroid

**Kali NetHunter in your pocket. No root required.**

A hacker-style Android launcher and Linux desktop for learning, labs and authorized security testing.

`Android 7.0+` · `arm64-v8a` · `Rootless (PRoot) or Chroot` · `Unofficial community project`

</div>

---

> **Unofficial.** AnliDroid is an independent community project. It is **not** affiliated with, endorsed by, or sponsored by Kali Linux, Offensive Security, or the Kali NetHunter team. "Kali" and "NetHunter" belong to their respective owners.

## Screenshots

<p align="center">
  <img src="docs/screenshot-linux-apps.png" alt="AnliDroid launcher, Linux Apps list" width="300">
</p>

_Linux Apps tab: bordered list with icon, name and a short description of each tool._

## Features

- **Two ways to run Kali.** Choose **Rootless (PRoot)** or **Chroot (real root)** on first launch. Both download the official Kali NetHunter ARM64 Full rootfs.
- **Hacker-style home launcher.** Clock, notes, app search, category tabs (All, Android Apps, **Linux Apps**, Games, Security Tools) and the **eDEX-UI native** sci-fi dashboard.
- **Linux Apps list.** Bordered cards with icon, name and a short description of each tool (nmap, John the Ripper, Metasploit, wordlists and more). Add your own shortcuts.
- **Full XFCE desktop** over X11, with floating windows, portrait-fit scaling, desktop themes and an auto-showing Android keyboard.
- **Tools catalog.** More than 1,000 curated packages across networking, web, passwords, forensics, wireless and dev, installed through `apt`.
- **Game Space.** Launch Android games with free-RAM shortcuts.
- **Termux-style terminal** with extra keys.

## Install

1. Download the latest **APK** from **Releases** (APK only).
2. Allow "Install unknown apps", install, then open AnliDroid.
3. Pick Rootless or Chroot and let the Kali rootfs download (needs Wi-Fi and several GB of free space).
4. Optional: set AnliDroid as your default Home app from the side menu.

## Permissions

Internet and network state for downloads, Wi-Fi and location for the scanner module (Android requires location to list nearby Wi-Fi), audio, notifications and storage access for the terminal and file features, and battery-optimization exemption to keep sessions alive. Nothing is sent anywhere by the app itself.

## Responsible use

AnliDroid includes tools such as network scanners and password auditors. **Use them only on networks and devices you own or have written permission to test.** Unauthorized access is illegal in most countries. The author and contributors accept no liability for misuse or damage. Provided "as is", without warranty.

The built-in Wi-Fi module is an informational scanner (signal, channel, security, advertised WPS flag). It does not attempt PIN, PBC, brute-force or Pixie Dust attacks.

## Credits and licenses

AnliDroid builds on the work of others. Huge thanks to all of them.

| Component | Author / project | License |
|---|---|---|
| X11 display | [Termux:X11](https://github.com/termux/termux-x11) | GPL-3.0 |
| NetHunter manager code | Kali NetHunter App | GPL-2.0 |
| Wi-Fi scanner module | [WPS/A Tester](https://github.com/fulvius31/wifi-wps-wpa-tester-opensource) by Alessandro Sangiorgi | AGPL-3.0 |
| Terminal view/emulator | [Termux](https://github.com/termux/termux-app) | GPL-3.0 |
| Kali rootfs and tools | Kali Linux / Offensive Security and each tool's authors | Per package |

**Uploaded with full credits.** AnliDroid is shared with credit to every original author listed above. All trademarks, names and logos belong to their owners, and no ownership of their work is claimed. If you are an author and want a credit changed or removed, please contact me below.

## Logo

The AnliDroid logo is an original design (a dome-headed robot with horns and a terminal prompt). It is not the official Android or Kali logo.

## About me

Hi, I'm **Jeremiah Rollan**, a Filipino Android and Linux hobbyist. I made AnliDroid because I wanted a real Kali setup on my phone that looks good and is easy to use, without rooting. I keep improving it in my free time.

- Facebook / Telegram: _your link_
- TikTok / YouTube: _your link_

## Feedback

Found a bug or have an idea? Message me with your device, Android version, Rootless/Chroot mode and what happened. If you like the project, share it with credits.

---

<div align="center">Made by <b>Jeremiah Rollan</b> · Not for illegal use · Stay legal, stay curious</div>
