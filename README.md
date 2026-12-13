# 🏠 Alpha Network Homelab

> **Infrastructure tinkering. Smart home automation. Media streaming. From a Pi 5 orchestrating to a Latitude crunching.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

This repo documents my home lab — what it runs, how it's wired, and why I built it that way. It's part reference for myself, part portfolio piece, and part "hey friends, here's what I've been nerding out on."

---

## 🧠 Philosophy

- **Use what you have.** Repurpose old hardware before buying new.
- **Cost-conscious but capable.** Free and open-source tools first, subscriptions only where they earn their keep.
- **Privacy-first.** Self-hosted where it counts (DNS, cameras, file storage, voice control).
- **Documented as built.** If it's not written down, it doesn't exist.

---

## 📦 At a Glance

| System | Role | Platform | OS |
|--------|------|----------|----|
| **ALphaMAIN** | Personal gaming PC (Windows) | ASUS (model TBD) | SSH-monitor only, no agents |
| **ALpha-Server** | Frigate NVR / GPU box | Custom AMD (Ryzen 5 3600 + RX 580) | Ubuntu 24.04 |
| **alphamobile-1 (Latitude)** | Heavy lifter server — 🔴 OFFLINE since 2026-11-28 17:10 EST | Dell Latitude 5501 (i7-9850H) | Ubuntu 24.04 |
| **alphapi5** | Orchestration server | Raspberry Pi 5 (8GB) | Ubuntu 24.04 |
| **alphamox** | Hypervisor | Mac Mini (Late 2014) | Proxmox VE 9.1 |
| **alphapi3** | Secondary node / travel stick | Raspberry Pi 3 B+ | Ubuntu 24.04 |
| **OPNsense** | Router/firewall | Dell OptiPlex | OPNsense |

**31 Docker containers** (19 on Pi 5 + 11 on the Latitude + Frigate on ALpha-Server) | **4-node Tailscale mesh** | **Home Assistant** | **Zigbee + MQTT + *arr integration**

---

## 🖥️ What It Does

| Category | Services |
|----------|----------|
| **🎬 Media** | Jellyfin, Sonarr, Radarr, Bazarr, Prowlarr, RDTClient, FlareSolverr |
| **📸 Photos** | Immich (Google Photos alternative — now on the Pi 5 **and** the Latitude; two instances, Sep 2026) |
| **🎮 ROMs** | RomM (game ROM manager) |
| **🏠 Smart Home** | Home Assistant, Eufy cameras, LG TV, Zigbee sensors (Aqara, Third Reality, TRÅDFRI bulbs), MQTT, Alexa voice |
| **🌐 Network** | Pi-hole (DNS), EAP 670 (WiFi AP, standalone — Omada removed), Tailscale (mesh VPN) |
| **🤖 Automation** | n8n, cron-based housekeeping |
| **📡 Monitoring** | Uptime Kuma, custom health check scripts |
| **📰 Content** | FreshRSS (RSS reader) |
| **🔔 Notifications** | Ntfy (push notifications) |
| **🐳 Management** | Portainer (Docker UI) |

> **🟡 Status (2026-12-06):** **ALpha-Server (`.135`) came back 2026-11-30 18:56 EST** (same IP/MAC, Frigate container up 5 days healthy — but **all 5 camera feeds are still 0 fps and nothing is recording**, go2rtc returning 404). **The Latitude (`.134`) is STILL OFFLINE** (8 days) — its 11 containers (Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich) remain down. Only one of the two boxes returned, so the shared-power theory from 11-29 looks wrong. Also unresolved: **alphapi5's Tailscale node key expired 2026-11-23** — remote access is down until `sudo tailscale up` is run. The Pi 5 side — *arr stack, Pi-hole, Zigbee/MQTT (8 devices), go2rtc, a second Immich stack, HA — is **unaffected** (19 containers). See [CHANGELOG.md](CHANGELOG.md).

---

## 🗺️ Network Topology

```
Internet
   │
   ▼
[ONT] ─── [OPNsense Router] ─── WAN subnet
               │
               ▼
         [TL-SG108E Switch]
          /    │    │    \
         ▼     ▼    ▼     ▼
    Latitude  Pi 5  Mac Mini  EAP 670
   (Heavy) (Orch.) (Proxmox)  (WiFi)
   .134 🔴  .100   .108      .216

   ALphaMAIN (.43) — NEW Aug 2026 (was .141 → .233 → .234 → .238 → .43)
   ALpha-Server (.135) — NEW Aug 2026 (Frigate NVR) 🟢 back 2026-11-30 (cameras 0 fps — go2rtc has no streams)
   VLANs on OPNsense: Trusted/Services/IoT/Guest
```

> *A proper SVG diagram is in `images/topology.svg`.*

---

## 🔗 Quick Links

| Document | What's In It |
|----------|-------------|
| [HARDWARE.md](HARDWARE.md) | Every physical thing with specs |
| [NETWORK.md](NETWORK.md) | IP scheme, VLANs, firewall rules |
| [hardware/pi5.md](hardware/pi5.md) | Pi 5 — the workhorse |
| [hardware/latitude.md](hardware/latitude.md) | Dell Latitude 5501 — the heavy lifter |
| [hardware/optiplex.md](hardware/optiplex.md) | OPNsense router |
| [hardware/pi3.md](hardware/pi3.md) | Pi 3 — retired & travel plans |
| [services/media-stack.md](services/media-stack.md) | Jellyfin + *arr automation |
| [services/smart-home.md](services/smart-home.md) | HA, cameras, lights, voice |
| [services/network-services.md](services/network-services.md) | DNS, WiFi, mesh VPN |
| [services/automation.md](services/automation.md) | n8n, cron, schedules |
| [services/storage.md](services/storage.md) | Photos, ROMs, file sharing |
| [services/monitoring.md](services/monitoring.md) | Uptime, health checks |
| [docs/remote-access.md](docs/remote-access.md) | Tailscale & VPN setup |
| [docs/security.md](docs/security.md) | Firewalls, access control, secrets |
| [CHANGELOG.md](CHANGELOG.md) | Weekly update log |

---

## 📋 Changelog

Major changes are logged weekly. See [CHANGELOG.md](CHANGELOG.md) for the full history.

---

## 🧰 Lessons Learned

A few things I'd tell myself if I were starting over:

- **Start with the network.** OPNsense + a managed switch gives you VLANs from day one, and VLANs make everything cleaner later.
- **Document as you go.** This repo exists because I didn't, and reconstructing everything from memory is painful.
- **One service, one container.** Don't cram things together — Docker compose per service makes debugging 10x easier.
- **Tailscale is magic, but `--accept-routes` is a trap.** When a Tailscale node advertises subnet routes, other nodes accept them by default — routing local LAN traffic through the mesh tunnel and breaking direct connectivity. Set `--accept-routes=false` on non-router nodes.
- **SD cards are temporary.** Log everything properly or your Pi's SD card will die faster than expected.
- **Don't let NBD stay connected.** Running a QEMU NBD mount while the VM is running will corrupt the disk. Always disconnect before starting the VM.

---

## 📄 License

MIT — use it, share it, build on it.

---

*Built with ❤️ and far too many late nights.*
