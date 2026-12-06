# Dell Latitude 5501 — Heavy Lifter

> **🔴 2026-12-06: STILL OFFLINE — 8 days.** No change since 2026-11-28 17:10 EST: LAN ARP `INCOMPLETE` at `10.0.1.134`, ping 100% loss, Tailscale node last seen **7 days ago**. **Notably, ALpha-Server — which dropped at the same second — came back on 2026-11-30 18:56 EST and this box did not**, so the "shared power/PDU" explanation from 11-29 is now doubtful: whatever was restored, it was ALpha-Server's power only. All 11 containers remain down (Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich + Postgres/Redis, Watchtower). A physical power-on / outlet check is needed. See [CHANGELOG.md](../CHANGELOG.md).
>
> **🔴 2026-11-29: OFFLINE since 2026-11-28 17:10 EST.** The box stopped — Tailscale node last seen `2026-11-28T22:10:00Z`, **the same second as ALpha-Server**, and LAN ARP now fails from both alphapi5 and alphamox (ping 100% loss). Unlike the Aug–Sep 2026 event this is **not** link-only: the machine went down, taking all 11 containers with it. Note the daily check's ❌ since 2026-11-24 was a **false negative** caused by alphapi5's expired Tailscale node key, not by this box.

> **✅ 2026-09-27: ONLINE — network link restored 2026-09-24 at `10.0.1.134`** (was `.176`). The Aug 20–Sep 24 "outage" was a **link-layer failure, not a power-off** — `eno2` dropped 2026-08-20 ~10:56 UTC and the laptop ran headless/unreachable for ~5 weeks; it never rebooted (uptime ~6.5 weeks, boot 2026-08-12). On 2026-09-24 the link returned, it took a new DHCP lease (`.176` → `.134`) and Tailscale/SSH reconnected. **All services were up again** (Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich stack, Watchtower — 11 containers). Note: the Pi 5 gained its own Immich stack on 2026-09-08 while this box was unreachable, so **two Immich instances exist** (only the Pi 5's is up during the current outage).

## Overview

The Latitude 5501 started as a retired work laptop, now repurposed as the homelab's heavyweight server. It handles CPU-intensive services that the Pi 5's ARM chip struggles with — media transcoding, photo ML processing, and database workloads.

Hostname: `alphamobile-1`

> "Use what you have." — This machine cost $0 (already owned) and doubled the lab's compute capacity overnight.

---

## Hardware Specifications

| Component | Detail |
|---|---|
| **Model** | Dell Latitude 5501 |
| **CPU** | Intel Core i7-9850H (6 cores, 12 threads @ up to 4.6 GHz) |
| **RAM** | ~7.5 GB (of total capacity) |
| **Storage** | 238 GB NVMe SSD |
| **OS** | Ubuntu 24.04 LTS |
| **Network** | Gigabit Ethernet (eno2) — `10.0.1.134` (DHCP; was `.176` until 2026-09-24) |
| **Tailscale** | `100.82.167.20` |
| **Form Factor** | Laptop chassis (lid closed, headless operation) |

---

## Why the Migration

The original setup ran everything on the Pi 5. As the lab grew, the Pi 5 started showing strain:

| Problem | Impact |
|---|---|
| **ARM architecture** | Jellyfin had to software-transcode video — pegged all 4 cores at 100% for a single 1080p stream |
| **Memory pressure** | Immich's ML pipeline (facial recognition, object detection) consumed 2-3 GB of RAM, leaving only ~3.5 GB for everything else |
| **SD card wear** | Database-heavy services (Immich postgres, n8n) hammer the storage with constant writes — bad for SD card longevity |

The Latitude solved all of this in one shot:
- **x86 CPU with Quick Sync** — hardware-accelerated transcoding, almost zero CPU hit
- **7.5 GB available RAM** — runs all heavy services with room to spare
- **NVMe SSD** — way faster I/O than SD or USB for database workloads

---

## Services Running

The Latitude hosts the heavyweight services that *need* x86 power — **all 11 containers were up continuously from the 2026-09-24 link restoration until the host went down on 2026-11-28 17:10 EST** (see the outage banner above):

| Service | Port | Purpose |
|---|---|---|
| **Jellyfin** | `:8096` | Media streaming & hardware-accelerated transcoding — 🔴 down (host offline) |
| **Immich** | `:2283` | Photo ML (facial recognition, object detection) + `immich_postgres` + `immich_redis` — 🔴 down ⚠️ *the Pi 5's separate Immich stack is unaffected and still serving* |
| **RomM** | `:3000` | Game ROM library manager — 🔴 down (+ `romm-db`) |
| **n8n** | `:5678` | Workflow automation engine — 🔴 down |
| **FreshRSS** | `:8082` | RSS feed reader — 🔴 down |
| **Homepage** | `:3001` | Custom service dashboard — 🔴 down |
| **Dozzle** | `:8888` | Docker log viewer — 🔴 down |
| **Watchtower** | — | Auto-update Docker containers — 🔴 down |
| **PostgreSQL** | — | Database backend for Immich & other services — 🔴 down |
| **Redis** | — | Caching layer for various services — 🔴 down |

The Pi 5 handles the lightweight orchestration layer — *arr stack, Zigbee, Pi-hole, RDTClient, Eufy bridge — **plus a second Immich stack it picked up on 2026-09-08** while the Latitude was unreachable. During the current outage **the Pi 5 side is the only one still serving**.

> **⚠️ Monitoring gap (2026-09-27):** Uptime Kuma's eight Latitude monitors (Jellyfin, RomM, Immich, FreshRSS, n8n, Homepage, Dozzle, Watchtower) plus the `alphamobile (Latitude)` ping still point at the **dead `10.0.1.176`** — they all read red even though the services are up. Repoint them to `10.0.1.134` (and ideally add DHCP reservations so this stops recurring).

---

## Network Note

Due to a switch-level quirk, the Pi 5 (`10.0.1.100`) historically could not directly reach the Latitude on the local subnet. All cross-host communication routes through Tailscale instead — the Latitude is accessed at `100.82.167.20` from the Pi 5 side. This doesn't affect normal operation (all Docker services bind to their ports), but any host-to-host scripts or monitoring use the Tailscale IP. (After the 2026-09-24 re-lease the Pi's ARP table does now see `10.0.1.134` on `eth0`, but Tailscale remains the documented path.)

---

## Quick Reference

| Command | Purpose |
|---|---|
| `ssh alpha@100.82.167.20` | SSH via Tailscale (preferred; key `id_hermes`) |
| `ssh alpha@10.0.1.134` | SSH over LAN (current lease; was `.176` before 2026-09-24) |
| `docker compose up -d` | Start/update a service |
| `tailscale ping 100.82.167.20` | Test connectivity from Pi 5 |
