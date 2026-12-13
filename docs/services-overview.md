# 📋 Services Overview

A categorized index of every service running in the Alpha Network homelab.

> **🟡 2026-12-13 update:** **Frigate's real fault is on the Pi, not the cameras:** the `go2rtc` container's config has **no streams defined** (`streams: {}`, unchanged since 2026-08-02), so all five RTSP paths return `404` and **nothing has been recorded since 2026-08-01**. The `eufy-security-ws` bridge is healthy (`:3002` open, HomeBase push notifications flowing) — the 2026-12-06 "bridge is the fault" call is retracted. Fix = re-add the streams with a fresh HA token and restart `go2rtc`. **ALphaMAIN moved to `10.0.1.43`** (7th re-lease; `.238` now vacant). **The Latitude (`10.0.1.134`) is still offline (15 days)** — Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, its Immich stack and Watchtower (11 containers) remain down. Pi 5 services are unaffected (**19 containers**, Zigbee **8** devices). See [CHANGELOG.md](../CHANGELOG.md).
>
> **🟡 2026-12-06 update:** **ALpha-Server (`10.0.1.135`) is back** (since 2026-11-30 18:56 EST) and its **Frigate container is up/healthy (v0.17.2)** — but **Frigate is not recording**: all 5 camera feeds read 0 fps and ffmpeg gets `404` from go2rtc `10.0.1.100:8554`, so the Eufy bridge isn't publishing streams. **The Latitude (`10.0.1.134`) is still offline** (8 days) — Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, its Immich stack and Watchtower (11 containers) are **still down**. Services on **alphapi5 (`10.0.1.100`)** — *arr stack, Prowlarr/Bazarr, RDTClient, FlareSolverr, Immich, Pi-hole, Zigbee2MQTT (8 devices), go2rtc, Uptime Kuma — remain **unaffected** (19 containers). See [CHANGELOG.md](../CHANGELOG.md).
>
> **🔴 2026-11-29 outage (historical):** **ALpha-Server (`10.0.1.135`) and the Latitude (`10.0.1.134`) were both offline** (dropped together 2026-11-28 17:10 EST — suspected shared power). Every service on those two hosts was **down**: Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, the Latitude's Immich stack, Watchtower, and **Frigate NVR**.

---

## 🎬 Media & Entertainment

| Service | URL | Purpose |
|---------|-----|---------|
| **Jellyfin** | `http://10.0.1.134:8096` | Media streaming (movies, TV, music) — on the Latitude (was `.176`) |
| **Sonarr** | `http://10.0.1.100:8989` | TV show automation |
| **Radarr** | `http://10.0.1.100:7878` | Movie automation |
| **Bazarr** | `http://10.0.1.100:6767` | Subtitle management |
| **Prowlarr** | `http://10.0.1.100:9696` | Indexer manager |
| **RDTClient** | `http://10.0.1.100:6500` | Real-Debrid download client |
| **FlareSolverr** | `http://10.0.1.100:8191` | Cloudflare bypass proxy |

> *See [media-stack.md](media-stack.md) for the full architecture.*

---

## 📸 Photos & Memory

| Service | URL | Purpose |
|---------|-----|---------|
| **Immich** | `http://10.0.1.100:2283` | Google Photos alternative, ML-powered — **on the Pi 5 again since 2026-09-08** |

---

## 🎮 Gaming

| Service | URL | Purpose |
|---------|-----|---------|
| **RomM** | `http://10.0.1.134:3000` | Game ROM manager & library — on the Latitude (was `.176`) |

---

## 🏠 Smart Home

| Service | URL/Entity | Purpose |
|---------|------------|---------|
| **Home Assistant** | `http://10.0.1.154:8123` | Smart home hub |
| **Eufy Security** | Via HA | 5 security cameras, doorbell |
| **Zigbee2MQTT** | `http://10.0.1.100:8080` | Zigbee coordinator (8 devices) |
| **go2rtc** | `rtsp://10.0.1.100:8554` | RTSP restreamer (camera streams → HA + Frigate) |
| **Mosquitto MQTT** | `10.0.1.100:1883` | MQTT broker, HA bridge |
| **Gosund Bulbs** | *needs re-add* | Tuya smart bulbs (lost in rollback) |
| **TP-Link KL130** | *needs re-add* | RGB bulb (lost in rollback) |
| **LG TV** | `media_player.lg_webos_tv_55ur8000aua` | Smart TV control |
| **Alexa Media Player** | Via HA | Voice control integration |

> *See [smart-home.md](smart-home.md) for integration details. Tuya/Kasa integrations need re-adding after HA snapshot rollback.*

---

## 🌐 Network & DNS

| Service | URL | Purpose |
|---------|-----|---------|
| **Pi-hole** | `http://10.0.1.253/admin` | DNS sinkhole, ad blocking |
| **EAP 670** | `10.0.1.216` | WiFi 6 AP (standalone — Omada controller removed Aug 2026; was `.157`) |
| **Tailscale** | Mesh VPN | Encrypted remote access |

> *See [network-services.md](network-services.md) for setup details.*

---

## 🤖 Automation

| Service | URL | Purpose |
|---------|-----|---------|
| **n8n** | `http://10.0.1.134:5678` | Workflow automation — on the Latitude (was `.176`) |
| **Goodnight House** | Cron (Mac Mini) | 2am lights/TV shutdown |
| **DeepSeek Monitor** | Cron (Pi 5) | Daily API balance check |
| **Network Monitor** | Cron (Pi 5) | Service health checks |

> *See [automation.md](automation.md) for workflow details.*

---

## 📡 Monitoring & Management

| Service | URL | Purpose |
|---------|-----|---------|
| **Uptime Kuma** | `http://10.0.1.100:3001` | Service uptime monitoring |
| **Ntfy** | `http://10.0.1.100:2586` | Push notifications |
| **Portainer** | `http://10.0.1.100:9000` | Docker container management |

> *See [monitoring.md](monitoring.md) for setup details.*

---

## 📰 Content & Notifications

| Service | URL | Purpose |
|---------|-----|---------|
| **FreshRSS** | `http://10.0.1.134:8082` | RSS feed reader — on the Latitude (was `.176`) |

---

## 🗄️ Storage

| Service | Path | Purpose |
|---------|------|---------|
| **Samba Share** | `\\\\10.0.1.100\\shared` | Network file sharing |
| **ROM Library** | `/mnt/nas-data/media/roms/` | Game ROM storage |

> *See [storage.md](storage.md) for storage architecture.*

---

## Quick Access

| What | Where |
|------|-------|
| **Docker hosts** | `ssh alpha@10.0.1.100` (Pi 5) · `ssh alpha@10.0.1.134` (Latitude — ✅ back online 2026-09-24, was `.176`) |
| **Proxmox** | `ssh root@10.0.1.108` |
| **HA CLI** | `ssh root@10.0.1.108` → `qm terminal 100` |
| **All services** | [Uptime Kuma](http://10.0.1.100:3001) |
