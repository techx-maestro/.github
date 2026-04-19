<div align="center">

<img src="profile/assets/tx-mark.svg" alt="TechX Maestro" width="180"/>

# TechX Maestro

**Where innovation meets expertise.**
A symphony of technical solutions for individuals and small business.

Owen Sound, ON · [techxmaestro.com](https://techxmaestro.com) · `support@techxmaestro.com`

![cyan](https://img.shields.io/badge/-%2300B7FF?style=flat-square)
![violet](https://img.shields.io/badge/-%23B986F2?style=flat-square)
![magenta](https://img.shields.io/badge/-%23FF00B2?style=flat-square)

</div>

---

## What we do

A full-stack tech services company. Hardware, software, networks, security, and everything in between — handled end-to-end, in-house.

| | |
|---|---|
| 🛠 **IT Management** | System maintenance, network monitoring, backups, security. We keep operations smooth and minimize downtime. |
| 🔌 **Install · Repair · Setup** | Hardware, software, and network installation done end-to-end. |
| 💻 **Development** | Custom software, web, and applications, tailored to your business — and you own the code. |
| 🎨 **Design** | Logos, interfaces, branding, product design. Crafted to inspire and deliver results. |
| 🧬 **Customization** | Custom PCs, smart home, audio/video installs, vehicle integration, advanced lighting. Built exactly how you need it. |
| 🧠 **Consulting & Training** | Strategic technology guidance. Team skill enhancement and process optimization. |
| 💾 **Local Hosting & Backup** | Reliable, secure local hosting and data backup. Your data stays in your control. |
| 🛡 **Security** | Network security, encryption, surveillance, threat monitoring. Digital and physical coverage. |

**24/7 dedicated support · 4 plans to fit any need · 100% in-house expertise**

[Make an appointment →](https://techxmaestro.com/contact/)

---

## What we ship

This GitHub org publishes the working source for TechX Maestro's products and platforms — code we use ourselves, refined enough to share.

### 🛰 HCC — Homelab Command Center
A vertically integrated platform for serious homelabs and high-end home theater. Every piece talks to every other piece.

| Repo | What it is |
|---|---|
| **[homelab-network](https://github.com/techx-maestro/homelab-network)** | MikroTik RB3011 + Dell PowerEdge homelab — RouterOS 7.22, VLAN segmentation, CAPsMAN WiFi, Pi-hole + Unbound, WireGuard, full Grafana observability stack. |
| **[hcc-dashboard](https://github.com/techx-maestro/hcc-dashboard)** | The Homelab Command Center web dashboard. Multi-page nav, hardened auth, integrates with every other HCC service. |
| **[hcc-observatory](https://github.com/techx-maestro/hcc-observatory)** | Visual showcase of the HCC ecosystem — 7 Grafana dashboards, web + Android + Pi-hole theme screenshots, architecture deep-dives, design contract. |
| **[hcc-spotify-bridge](https://github.com/techx-maestro/hcc-spotify-bridge)** | Stable Spotify Connect bridge for high-end audio. librespot supervisor + HTTP/WS API. |
| **[hcc-nad-rs232](https://github.com/techx-maestro/hcc-nad-rs232)** | RS-232 + IR control bridge for the NAD T748v2 AVR. HTTP / WebSocket API + 71-command IR relay. Open for any T748v2 owner. |
| **[hcc-android](https://github.com/techx-maestro/hcc-android)** | HCC mobile + Wear OS — bio-login, push notifications, NAD remote at the wrist. |

### Now shipping (private source)
- **HCC Control** — PySide6 native Linux desktop app. Embedded sub-apps for every HCC domain (PI-HOLE, SERVERS, NETWORK, AI, CONTROL CENTER, MONITOR, EXTRAS), full NAD remote, Spotify controller, Serina chat pane, Nigel companion sprite.
- **Serina** — on-host British AI agent. Qwen 7B via Ollama, persistent SQLite memory, Nigel companion, thermal-guarded GPU, layered backup defense. LAN-only, zero cloud.

### In development
- **TechX OS** — Fedora bootc atomic distro packaging the full stack as immutable images. Phase 0b proof (`:intel` image on ghcr.io + VM trial) live; Phase 1 TX1Y4 MVP next.
- **VoxLounge** — modern video chat platform (LiveKit + Node.js).
- **HCC Keyboard** — custom Qt6 on-screen keyboard for touch panels, HCC-integrated media/Spotify/NAD/Serina keys.

---

## Design language

Everything we ship runs the same visual contract:
- **Cyan-dominant cyberpunk** — `#00B7FF` primary, `#B986F2` violet accent, `#FF00B2` magenta as a single warm focal point
- **Dark, glow, no skeuomorphism** — JARVIS-clean panels, transparent backgrounds, opacity-gradient line graphs
- **Fast and offline-first** — services stay on the LAN; no telemetry phoned home, no SaaS dependencies

---

## Licensing

All TechX Maestro repos ship a **proprietary license** + `NOTICE.md` covering trademarks (TechX Maestro, HCC, Serina, Nigel, TechX OS, VoxLounge). Code is published for transparency and for owners of compatible hardware to inspect or adapt.

For commercial licensing, integration support, custom builds, or anything outside the LICENSE terms, email **support@techxmaestro.com**.

---

<div align="center">
<sub>© 2026 TechX Maestro · Owen Sound, ON · <a href="https://techxmaestro.com">techxmaestro.com</a></sub>
</div>
