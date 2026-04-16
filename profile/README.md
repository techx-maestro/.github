<div align="center">

<img src="profile/assets/tx-mark.svg" alt="TechX Maestro" width="180"/>

# TechX Maestro

**Cyberpunk homelab + audio command platforms.**
Built for people who run their own infrastructure and refuse to compromise.

[techxmaestro.com](https://techxmaestro.com) · `support@techxmaestro.com`

![cyan](https://img.shields.io/badge/-%2300B7FF?style=flat-square)
![violet](https://img.shields.io/badge/-%23B986F2?style=flat-square)
![magenta](https://img.shields.io/badge/-%23FF00B2?style=flat-square)

</div>

---

## 🛰  HCC — Homelab Command Center

A vertically integrated stack for running a serious homelab and high-end home theater. Every piece talks to every other piece.

### Public

| Repo | What it is |
|---|---|
| **[homelab-network](https://github.com/techx-maestro/homelab-network)** | MikroTik RB3011 + Dell PowerEdge homelab — RouterOS 7.22, VLAN segmentation, CAPsMAN WiFi, Pi-hole + Unbound, WireGuard, full Grafana observability stack. |
| **[hcc-dashboard](https://github.com/techx-maestro/hcc-dashboard)** | The Homelab Command Center web dashboard. Multi-page nav, hardened auth, integrates with every other HCC service. |
| **[hcc-spotify-bridge](https://github.com/techx-maestro/hcc-spotify-bridge)** | Stable Spotify Connect bridge for high-end audio. librespot supervisor + HTTP/WS API. No bullshit. |
| **[hcc-nad-rs232](https://github.com/techx-maestro/hcc-nad-rs232)** | RS-232 + IR control bridge for the NAD T748v2 AVR. HTTP / WebSocket API + 71-command IR relay. Open-source for any T748v2 owner. |
| **[hcc-android](https://github.com/techx-maestro/hcc-android)** | HCC mobile + Wear OS — bio-login, Gotify push, FEED tile, NAD remote at the wrist. |

### In development

- **HCC Control** — PySide6 native Linux desktop app merging the dashboard, Serina, and the NAD remote into a single window.
- **Serina** — on-host British AI agent (Qwen 7B, Ollama) wired into the entire homelab telemetry surface. Persistent memory, LAN-only, zero cloud.
- **TechX OS** — Fedora bootc distro packaging the full HCC stack as immutable images. Intel + NVIDIA variants.

---

## 🎨  Design language

Everything HCC ships in the same visual language:
- **Cyan-dominant cyberpunk** — `#00B7FF` primary, `#B986F2` violet accent, `#FF00B2` magenta as a single warm focal point
- **Dark, glow, no skeuomorphism** — JARVIS-clean stat panels, transparent backgrounds, opacity-gradient line graphs
- **Fast and offline-first** — services stay on the LAN, no telemetry phoned home, no SaaS dependencies

---

## 📜  Licensing

All TechX Maestro repos ship a **proprietary license** + `NOTICE.md` covering trademarks (TechX Maestro, HCC, Serina, Nigel, TechX OS, VoxLounge). Code is published for transparency and for owners of compatible hardware to inspect / adapt.

For commercial licensing, integration support, or anything outside the LICENSE terms, email **support@techxmaestro.com**.

---

<div align="center">
<sub>© 2026 TechX Maestro · A cyberpunk homelab platform · <a href="https://techxmaestro.com">techxmaestro.com</a></sub>
</div>
