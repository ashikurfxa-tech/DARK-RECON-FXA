<div align="center">

```
██████╗  █████╗ ██████╗ ██╗  ██╗     ██████╗ ███████╗ ██████╗ ██████╗ ███╗   ██╗     ███████╗██╗  ██╗ █████╗
██╔══██╗██╔══██╗██╔══██╗██║ ██╔╝     ██╔══██╗██╔════╝██╔════╝██╔═══██╗████╗  ██║     ██╔════╝╚██╗██╔╝██╔══██╗
██║  ██║███████║██████╔╝█████╔╝      ██████╔╝█████╗  ██║     ██║   ██║██╔██╗ ██║     █████╗   ╚███╔╝ ███████║
██║  ██║██╔══██║██╔══██╗██╔═██╗      ██╔══██╗██╔══╝  ██║     ██║   ██║██║╚██╗██║     ██╔══╝   ██╔██╗ ██╔══██║
██████╔╝██║  ██║██║  ██║██║  ██╗     ██║  ██║███████╗╚██████╗╚██████╔╝██║ ╚████║     ██║      ██╔╝ ██╗██║  ██║
╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝     ╚═╝  ╚═╝╚══════╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═══╝     ╚═╝      ╚═╝  ╚═╝╚═╝  ╚═╝
```

# 🌑 DARK-RECON-FXA v2.0
### Stealth OSINT & Network Intelligence Tool

[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux-purple?style=for-the-badge)](https://github.com/termux)
[![Version](https://img.shields.io/badge/Version-2.0-orange?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](#)
[![Purpose](https://img.shields.io/badge/Purpose-Educational%20Only-red?style=for-the-badge)](#)
[![Stars](https://img.shields.io/github/stars/ashikurfxa-tech/DARK-RECON-FXA?style=for-the-badge&color=yellow)](https://github.com/ashikurfxa-tech/DARK-RECON-FXA/stargazers)

**Author :** AshikurFXA
**GitHub :** [ashikurfxa-tech/DARK-RECON-FXA](https://github.com/ashikurfxa-tech/DARK-RECON-FXA)

> ⚠️ **For Educational Purpose Only**

</div>

---

## ⚠️ Disclaimer

```
This tool is ONLY for Educational & Research Purpose.
Unauthorized use is ILLEGAL. Use on your own systems only.
Developer holds NO responsibility for misuse.
```

---

## ✨ Features — 22 Modules

### 🕵 Module A — OSINT
| # | Module | Function |
|---|--------|----------|
| 01 | Phone OSINT | Location & carrier by number |
| 02 | Email OSINT | Full email intelligence |
| 03 | Username Hunt | 30+ platform search |
| 04 | IP Intelligence | Geolocation, ISP, ASN |
| 05 | Domain Recon | DNS, headers, subdomains |

### 🌐 Module B — Network
| # | Module | Function |
|---|--------|----------|
| 06 | Port Scanner | TCP scan with service detect |
| 07 | Network Scanner | Live host discovery |
| 08 | Vulnerability Check | 30 exposure path scan |
| 09 | Web Recon | Tech stack & security headers |
| 10 | WiFi Scanner | Nearby network discovery |

### 🎭 Module C — Phishing (Educational Demo)
| # | Module | Function |
|---|--------|----------|
| 11 | Facebook Page | Fake FB login demo |
| 12 | Instagram Page | Fake IG login demo |
| 13 | TikTok Page | Fake TT login demo |
| 14 | WhatsApp Page | Fake WA login demo |
| 15 | Telegram Page | Fake TG login demo |
| 16 | IMO Page | Fake IMO login demo |

### 💣 Module D — Tools
| # | Module | Function |
|---|--------|----------|
| 17 | Message Bomber | Email & HTTP flood test |
| 18 | WiFi Password Finder | Saved network passwords |
| 19 | WiFi Jammer (Edu) | Deauth theory & awareness |
| 20 | Email Info Collector | Deep email intelligence |

### ⚡ Extras
| # | Module | Function |
|---|--------|----------|
| 21 | Full Target Report | All-in-one intel file |
| 22 | About | Tool information |

---

## 📱 Install on Termux

### Step by Step

```bash
pkg update -y
```
```bash
pkg upgrade -y
```
```bash
pkg install python git -y
```
```bash
git clone https://github.com/ashikurfxa-tech/DARK-RECON-FXA.git
```
```bash
cd DARK-RECON-FXA
```
```bash
pip install -r requirements.txt
```
```bash
python main.py
```

### ⚡ One-Click Install

```bash
pkg update -y && pkg upgrade -y && pkg install python git -y && git clone https://github.com/ashikurfxa-tech/DARK-RECON-FXA.git && cd DARK-RECON-FXA && pip install -r requirements.txt && python main.py
```

---

## 💻 Install on Linux / PC

```bash
git clone https://github.com/ashikurfxa-tech/DARK-RECON-FXA.git
cd DARK-RECON-FXA
pip3 install -r requirements.txt
python3 main.py
```

---

## 🔄 Next Time Run

```bash
cd DARK-RECON-FXA
python main.py
```

## 🔄 Update

```bash
cd DARK-RECON-FXA
git pull
python main.py
```

---

## ❓ Troubleshoot

| Problem | Fix |
|---------|-----|
| `python: not found` | `pkg install python -y` |
| `git: not found` | `pkg install git -y` |
| `ModuleNotFoundError` | `pip install -r requirements.txt` |
| `No such file` | `cd ~ && cd DARK-RECON-FXA` |
| WiFi scan fails | `pkg install termux-api` + Termux:API app |

---

## 📂 File Structure

```
DARK-RECON-FXA/
├── main.py              ← All 22 modules
├── requirements.txt     ← Dependencies
└── README.md            ← Documentation
```

---

<div align="center">

**Made with 🌑 by AshikurFXA**

[⭐ Star](https://github.com/ashikurfxa-tech/DARK-RECON-FXA) • [🐛 Bug](https://github.com/ashikurfxa-tech/DARK-RECON-FXA/issues) • [💡 Feature](https://github.com/ashikurfxa-tech/DARK-RECON-FXA/issues)

```
Stay in the shadows. Stay ethical.
```

</div>
