# 🖥️ Alpha-Network Hardware Inventory

> Last updated: 2026-11-29

This document catalogs all hardware in the Alpha homelab network (10.0.1.0/24).

---

## 📋 Summary

| Device | Role | OS | IP | CPU | RAM | Status |
|--------|------|----|----|-----|-----|--------|
| **ALphaMAIN** | Personal gaming PC | Windows | 10.0.1.43 | TBD | TBD | 🟡 Personal machine, SSH-monitor only — IP moved .141 → .233 → .234 → .238 → **.43** (Dec 2026) |
| **ALpha-Server** | Frigate NVR / GPU box | Ubuntu 24.04 | 10.0.1.135 | Ryzen 5 3600 (6C/12T) | 16 GB | 🟢 **BACK ONLINE since 2026-11-30 18:56 EST** — same IP/MAC, Frigate container up 12 days healthy; ⚠️ camera streams still 0 fps — **go2rtc on the Pi has an empty `streams:` config** (see CHANGELOG 2026-12-13) |
| **alphamobile-1 (Latitude)** | Heavy lifter server | Ubuntu 24.04 LTS | 10.0.1.134 | i7-9850H (6C/12T) @ 4.6 GHz | ~7.5 GB | 🔴 **OFFLINE since 2026-11-28 17:10 EST** — dropped the same second as ALpha-Server; 11 containers down |
| **alphapi5** | Orchestration + photo server | Ubuntu 24.04.1 LTS | 10.0.1.100 | 4× Cortex-A76 @ 2.4 GHz | 8 GB | ✅ Online — orchestration + a second Immich stack (added 2026-09-08) |
| **alphamox** | Proxmox hypervisor | Proxmox VE 9.1.1 | 10.0.1.108 | i5-4260U (2C/4T) @ 1.4 GHz | 8 GB DDR3 | ✅ Online |
| **OPNsense (Dell OptiPlex)** | Router / Firewall | OPNsense | 10.0.1.1 | — | — | ✅ Online |
| **alphapi3** | Secondary node (travel stick plans) | Ubuntu 24.04 | 10.0.1.158 | 4× Cortex-A53 @ 1.4 GHz | 1 GB | ✅ Online (was .101, now .158) |
| **TL-SG108E** | Managed switch | — | — | — | — | ✅ Online |
| **EAP 670** | WiFi 6 AP | — | — | — | — | ✅ Online |

---

## 🧩 alphapi5 — Raspberry Pi 5

| Spec | Detail |
|------|--------|
| **Model** | Raspberry Pi 5 |
| **RAM** | 8 GB LPDDR4X |
| **CPU** | 4× ARM Cortex-A76 @ 2.4 GHz |
| **Kernel** | 6.8.0-1052-raspi |
| **OS** | Ubuntu 24.04.1 LTS |
| **MAC Address** | `2c:cf:67:27:49:1a` |
| **Network** | Gigabit Ethernet (eth0) |
| **Uptime** | 57+ days (rock solid) |
| **Temperature** | ~61 °C idle |

### Role

The Pi 5 is the always-on orchestration layer — *arr stack, Zigbee coordinator, Pi-hole (macvlan), RDTClient, Eufy bridge, FlareSolverr, Uptime Kuma, Ntfy, Portainer, Watchtower, go2rtc — **and, since 2026-09-08, its own Immich photo stack** (`immich_server`/`_machine_learning`/`_postgres`/`_redis`, all healthy), added while the Latitude's network link was down (the Latitude was never powered off and runs a *second* Immich — see below). 19 Docker containers total. See [hardware/pi5.md](hardware/pi5.md).

### Storage

| Device | Type | Capacity | Used | Available |
|--------|------|----------|------|-----------|
| SD Card | microSD | 256 GB | 28 GB | ~235 GB |
| Samsung EVO 870 | USB SSD | 1 TB | — | External |

---

## 🆕 ALphaMAIN — Personal Gaming PC

| Spec | Detail |
|------|--------|
| **Vendor** | ASUSTek Computer Inc. (OUI `30:C5:99`) |
| **MAC Address** | `30:c5:99:ef:5c:b4` |
| **IP Address** | `10.0.1.43` (DHCP — `.141` → `.233` ~Aug 20 2026 → `.234` → `.238` → **`.43`**, MAC-verified 2026-12-13) |
| **First Seen** | ~Aug 9 2026 (DHCP lease renewed Aug 9 ~08:00 EDT) |
| **OS** | Windows |
| **Status** | 🟡 Personal machine — usually off; SSH-monitor only |
| **Policy** | **NO agents, NO services, NO Hermes installs.** Joseph's personal gaming PC. SSH key access (`id_alphamain` on alphapi5) for connectivity checks + on-request help only. |
| **Wake-on-LAN** | Planned (Joseph to enable in BIOS + Windows). Pi has `wakeonlan` ready — magic packet to `30:c5:99:ef:5c:b4`. LAN-only, no WAN forward (security note). |

> **Added 2026-08-09** — was invisible to all monitoring (checks only probed hardcoded hosts). Tracked in [CHANGELOG.md](CHANGELOG.md). **IP moved `.141` → `.233` Aug 2026** (docs updated 2026-08-23), then **`.233` → `.234`** — found 2026-11-01 when the weekly ARP sweep saw MAC `30:c5:99:ef:5c:b4` on `.234` while `.233` no longer answers ARP (OPNsense web-UI change records also show admin activity from `10.0.1.234` on 2026-10-20). **Then `.234` → `.238`** — found 2026-11-15 by the same ARP/MAC match (`.234` no longer answers ARP; `.238` did not respond to ICMP or a follow-up sweep minutes later, i.e. the machine went back to standby — the MAC hit is the evidence). **And `.238` → `.43`** — found 2026-12-13: `.238` was vacant (`FAILED`) while the documented MAC sat at `10.0.1.43` (and, ~30 min older, `10.0.1.42` — the box appears to hold a second DHCP lease, likely a Windows `vEthernet` adapter). `nmap -sn` saw neither address because the machine was in modern standby, so the weekly sweep printed "none"; the `ip neigh` table gave it away. **No DHCP reservation exists**, so expect this to recur (five addresses since August); `.238` is now deliberately unlisted so a return there gets flagged.

---

## 🆕 ALpha-Server — Frigate NVR / GPU Box

| Spec | Detail |
|------|--------|
| **Vendor** | ASUSTek Computer Inc. (OUI `D4:5D:64`) — ASUS board NIC |
| **MAC Address** | `d4:5d:64:aa:45:b1` |
| **IP Address** | `10.0.1.135` (DHCP, enp7s0) |
| **Hostname** | `ALpha-Server` (SSH alias `alpha-server` on alphapi5, user `alphaserver`) |
| **OS** | Ubuntu 24.04 x86_64, kernel 7.0.0-29-generic (built Aug 12 2026) |
| **CPU** | AMD Ryzen 5 3600 (6 cores, 12 threads) |
| **RAM** | 16 GB (15 GiB usable) |
| **Storage** | ~256 GB SSD (`/dev/sdb2`, 27 GB used / 211 GB free) |
| **GPU** | AMD RX 580 (VAAPI hardware acceleration for Frigate) |
| **Tailscale** | `100.123.100.38` |
| **Docker** | Frigate NVR (`ghcr.io/blakeblackshear/frigate:stable`, healthy, `restart=unless-stopped`) |
| **First Seen** | Home dir created ~Aug 1 2026; SSH alias on alphapi5 dated Aug 2 2026; kernel updated Aug 12; up since ~Aug 20 2026 |
| **Status** | 🟢 **BACK ONLINE 2026-11-30 18:56:05 EST** (was down 2 d 1 h — it did **not** stay down with the Latitude). Verified 2026-12-06: ARP `REACHABLE` at `.135` with the **same MAC `d4:5d:64:aa:45:b1`** (so no re-lease), SSH up **5 days 15 h**, `frigate` container **`Up 5 days (healthy)`**, API reports v0.17.2-3d4dd3a. ⚠️ **Recovery is partial — cameras are not flowing:** all 5 feeds (backyard, doorbell, driveway, front, side_door) report `camera_fps 0.0`, ffmpeg logs `Error opening input file rtsp://10.0.1.100:8554/<cam>` → `404 Not Found` from go2rtc, and **no recordings have been written since the return** (storage dir ~56 K, no files in the last 3 h). go2rtc itself is listening on `.100:8554`/`:1984`, so the Eufy bridge isn't publishing the streams. See [CHANGELOG.md](CHANGELOG.md). |

### Role

- **Frigate NVR** — AI object detection on the Eufy camera streams. Consumes RTSP from the Pi 5 eufy bridge (`rtsp://10.0.1.100:8554/...`); cameras include backyard, doorbell, and more (config in `/home/alphaserver/services/frigate/config/config.yml`).
- **Detectors:** CPU (3 threads) + VAAPI on the RX 580.
- **Storage:** `/home/alphaserver/media/frigate/storage` → `/media/frigate` (14-day alert/detection retention).
- Also hosts Hermes + Claude Code and the `lan-scan/` tooling; `services/` dir has configs for baby-tracker, immich, jellyfin, n8n (not all running yet — only Frigate is live as of 2026-08-23).

> **Added 2026-08-23** — set up ~Aug 1-4 but **never documented**: the Aug 9 LAN investigation knew the IP (it sat in the weekly check's KNOWN_HOSTS) yet it never reached HARDWARE.md/NETWORK.md. Found 2026-08-23 via ARP/MAC scan after the weekly lease fetch failed. Tracked in [CHANGELOG.md](CHANGELOG.md).

---

## 🖥️ alphamox — Mac Mini Proxmox

| Spec | Detail |
|------|--------|
| **Model** | Mac Mini (Late 2014) — A1347 |
| **CPU** | Intel Core i5-4260U @ 1.4 GHz (2 cores, 4 threads) |
| **RAM** | 8 GB DDR3 (5.1 GB used, 2.6 GB available) |
| **Storage** | 256 GB Apple proprietary SSD |
| **OS** | Proxmox VE 9.1.1 |
| **Hostname** | `alphamox` |
| **IP Address** | `10.0.1.108` |
| **MAC Address** | N/A |
| **Uptime** | 57+ days |
| **Form Factor** | Headless — no display, no peripherals |

### Virtual Machines & Containers

| Name | Type | RAM | Disk | Notes |
|------|------|-----|------|-------|
| Home Assistant | VM | 4 GB | 32 GB | Primary home automation |
| Omada Controller | LXC | — | — | TP-Link SDN controller |


## 💻 alphamobile-1 — Dell Latitude 5501

| Spec | Detail |
|------|--------|
| **Model** | Dell Latitude 5501 |
| **CPU** | Intel Core i7-9850H (6 cores, 12 threads @ up to 4.6 GHz) |
| **RAM** | ~7.5 GB |
| **Storage** | 238 GB NVMe SSD |
| **OS** | Ubuntu 24.04 LTS |
| **Hostname** | `alphamobile-1` |
| **IP Address** | `10.0.1.134` (LAN, DHCP — was `.176`) · `100.82.167.20` (Tailscale) |
| **Status** | 🔴 **OFFLINE since 2026-11-28 17:10 EST** — Tailscale node last seen `2026-11-28T22:10Z` (same second as ALpha-Server), ping 100% loss, ARP `FAILED` from both alphapi5 and alphamox. **All 11 containers down.** Unlike the Aug 2026 event this is *not* link-only — the machine itself stopped. See [CHANGELOG.md](CHANGELOG.md). |
| **Uptime** | n/a — down. Was up ~14 weeks (boot 2026-08-12 09:49 UTC) until 2026-11-28 17:10 EST |
| **Form Factor** | Repurposed laptop (lid closed, headless) |

### Role

The Latitude is the **heavy lifter** — it runs CPU/IO-intensive services that the Pi 5's ARM architecture struggles with:

> **🔴 2026-11-29: The Latitude is OFFLINE.** It dropped at **2026-11-28 17:10 EST** — its Tailscale node and ALpha-Server's went offline **the same second**, and both now fail ARP from two vantage points (alphapi5 + alphamox). That pattern means the **machine stopped** (shared power/PDU suspected), not the old `eno2` link-only failure. **Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich + Postgres/Redis, Watchtower (11 containers) are down.** Note: the daily check's ❌ "Port 22 unreachable" since 2026-11-24 was a **false negative** — alphapi5's Tailscale node key expired 2026-11-23 22:06 EST and the check probes this box through `100.82.167.20`. See [CHANGELOG.md](CHANGELOG.md).

> **✅ 2026-09-27: The Latitude is back ONLINE at `10.0.1.134`.** The "outage" was a **link-layer failure, not a power-off**: `eno2` went down 2026-08-20 ~10:56 UTC (after flapping) and stayed down ~5 weeks, so the box ran headless and unreachable on both LAN and Tailscale while monitoring went red. The link came back **2026-09-24 10:30 UTC**, it picked up a **new DHCP lease (`.176` → `.134`)**, and Tailscale + SSH reconnected the same day. Because it never rebooted, **every service was running the whole time** — Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich + Postgres/Redis, Watchtower (11 containers). See [CHANGELOG.md](CHANGELOG.md).

- **Jellyfin** — media streaming + hardware-accelerated transcoding (Intel Quick Sync) — 🔴 down (`:8096`)
- **Immich** — photo ML + Postgres + Redis — 🔴 down (`:2283`) — ⚠️ **also running on the Pi 5 since 2026-09-08** (added while the Latitude was unreachable); **that Pi 5 instance is still up**, see the migration note below
- **PostgreSQL + Redis** — database backend for services — 🔴 down
- **n8n** — workflow automation — 🔴 down (`:5678`)
- **FreshRSS** (`:8082`), **RomM** (`:3000`), **Homepage** (`:3001`), **Dozzle** (`:8888`) — 🔴 all down (host offline since 2026-11-28 17:10 EST)

### Migration Story

Originally everything ran on the Pi 5. As the homelab grew, three bottlenecks became clear:

| Bottleneck | Why It Mattered | How the Latitude Fixed It |
|------------|----------------|---------------------------|
| **ARM transcoding** | Jellyfin had to software-transcode every video — 100% CPU on a single stream | x86 + Quick Sync = hardware-accelerated, near-zero CPU |
| **RAM pressure** | Immich ML + Jellyfin + *arr stack left only 3.5 GB free | 7.5 GB available, plenty of headroom |
| **SD card writes** | Database services constantly write to disk — SD cards die fast | NVMe SSD, designed for sustained I/O |

The migration moved the heavyweight services to the Latitude (now accessed at `10.0.1.134`), leaving the Pi 5 to handle lightweight orchestration — *arr stack, Zigbee coordinator, Pi-hole, RDTClient, Eufy bridge. **When the Latitude's link dropped (~Aug 20 2026) it looked like a power-off, so the Pi 5 was given its own Immich stack on 2026-09-08** (4 containers, data on the NAS at `/mnt/nas-data/immich`) to keep photos available. **That assumption turned out to be wrong** — the Latitude was up the whole time and came back on 2026-09-24 with its own Immich still running, so **there are now two Immich instances** (Latitude `:2283` and Pi 5 `:2283`). Reconciling them (pick one, retire the other) is an open follow-up; Jellyfin, n8n, FreshRSS, RomM, Homepage and Dozzle never left the Latitude and are up again.

### Cross-Host Routing Note

Due to a switch-level quirk, the Pi 5 cannot reach the Latitude on the local subnet directly. All cross-host traffic routes through Tailscale (`100.82.167.20`). See [hardware/latitude.md](hardware/latitude.md) for details.

---

## 🌐 OPNsense — Dell OptiPlex Router/Firewall

| Spec | Detail |
|------|--------|
| **Model** | Dell OptiPlex (small form factor) |
| **OS** | OPNsense |
| **Role** | Router / Firewall / DHCP server |
| **IP Address** | `10.0.1.1` |
| **Uptime** | 57+ days |

### Network Topology

```
ISP ONT (Fiber modem)
    │
    ▼
OPNsense (Dell OptiPlex) — WAN
    │
    ├── LAN (10.0.1.0/24)
    │   ├── ALphaMAIN (10.0.1.43) — NEW Aug 2026 (was .141 → .233 → .234 → .238 → .43)
    │   ├── ALpha-Server (10.0.1.135) — NEW Aug 2026 (Frigate NVR) 🟢 back online 2026-11-30 18:56 (cameras still 0 fps — go2rtc has no streams)
    │   ├── alphamobile-1 (Latitude 5501 — 10.0.1.134) 🔴 OFFLINE 2026-11-28 17:10 (was .176 until 2026-09-24)
    │   ├── alphapi5 (10.0.1.100)
    │   ├── alphamox (10.0.1.108)
    │   ├── alphapi3 (10.0.1.158)
    │   ├── EAP 670 (WiFi 6 AP)
    │   ├── HP Printer (10.0.1.103)
    │   ├── HP Printer (10.0.1.116)
    │   └── Eufy HomeBase 2 (10.0.1.97 — was .88, MAC-verified 2026-11-22)
    │
    ├── VLAN 1 — Trusted (10.0.10.0/24)
    ├── VLAN 2 — Services (10.0.20.0/24)
    ├── VLAN 3 — IoT (10.0.30.0/24)
    └── VLAN 4 — Guest (10.0.40.0/24)
```

### DHCP Scope

| Parameter | Value |
|-----------|-------|
| **Subnet** | `10.0.1.0/24` |
| **Gateway** | `10.0.1.1` |
| **DHCP Server** | OPNsense |

---

## 🧊 alphapi3 — Raspberry Pi 3 (Back Online)

| Spec | Detail |
|------|--------|
| **Model** | Raspberry Pi 3 Model B+ Rev 1.3 |
| **RAM** | 1 GB |
| **CPU** | 4× ARM Cortex-A53 @ 1.4 GHz |
| **Kernel** | — (Ubuntu 24.04) |
| **OS** | Ubuntu 24.04 |
| **IP Address** | `10.0.1.158` (was `10.0.1.101`) |
| **MAC Address** | `B8:27:EB:CF:91:C8` |
| **Status** | ✅ Online — up 6+ weeks |
| **Last Temperature** | ~48 °C idle |

### Storage

| Device | Type | Capacity | Used | Notes |
|--------|------|----------|------|-------|
| SD Card | microSD | 128 GB | 3.4 GB | — |

### Status

- Previously used as a **K3s worker node** (no pods scheduled when last online).
- **Planned repurpose**: LibreELEC travel media stick.

---

## 🌍 Network Hardware

### TP-Link TL-SG108E

| Spec | Detail |
|------|--------|
| **Type** | 8-port Gigabit managed switch |
| **Ports** | 8× Gigabit Ethernet |
| **Backbone** | 1 Gbps full duplex |
| **Uplinks** | OPNsense (LAN) → switch → all endpoints |

### TP-Link EAP 670

| Spec | Detail |
|------|--------|
| **Type** | WiFi 6 (802.11ax) Access Point |
| **Standard** | WiFi 6 |
| **Management** | Omada SDN Controller (alphamox LXC) |

### ISP ONT

| Spec | Detail |
|------|--------|
| **Type** | Fiber ONT (ISP-provided) |
| **Connection** | Fiber → Ethernet to OPNsense WAN |

---

## 🖨️ Printers

| IP Address | Notes |
|-----------|-------|
| `10.0.1.103` | HP Printer |
| `10.0.1.116` | HP Printer |

---

## 📡 Zigbee Coordinator

| Spec | Detail |
|------|--------|
| **Device** | Sonoff Zigbee 3.0 USB Dongle Plus V2 (ZBDongle-E) |
| **Firmware** | EmberZNet 7.4.5 |
| **Connected To** | alphapi5 (Raspberry Pi 5) — USB `/dev/ttyUSB0` |
| **Software** | zigbee2mqtt (Docker) |
| **Network** | PAN 34179, channel 11 |
| **Paired Devices** | 8 (1 Aqara WSDCGQ11LM temp/humidity, 2 Third Reality 3RMS16BZ motion, 4 Third Reality 3RCB01057Z Smart Color Bulb, 1 eWeLink CK-TLSR8656) |
| **Pending** | 3 motion sensors, 1 humidity, 2 door sensors |

---

## ⚡ Power & Environment

- **ALpha-Server came back on its own 2026-11-30 18:56 EST** (2 d 1 h after the joint drop) and has been up 5 d 15 h as of 2026-12-06 — **its cameras are still dark** (all 5 feeds 0 fps, go2rtc 404), so Frigate is running but not recording. **The Latitude (`10.0.1.134`) is still OFFLINE** as of 2026-12-06 (8 days). One box returning without the other weakens the "shared power feed" theory from 2026-11-29 — someone/something restored ALpha-Server's power alone.
- All other online nodes have been **up for 60+ days** (since last maintenance).
- **alphamobile-1 (Latitude) is 🔴 OFFLINE** (since 2026-11-28 17:10 EST, 8 days) — it had recovered once before (2026-09-24, new IP `.134`) after a ~5-week link-only failure, but this time the machine itself is off and **has not come back even though ALpha-Server did**. See its section above.
- The Pi 5 was given its own **Immich stack** on 2026-09-08 (while the Latitude was unreachable); the Latitude's Immich was never stopped, so **two Immich instances now exist** — reconcile.
- alphapi5 idles at ~61 °C (under typical passive cooling).
- alphapi3 is back online at `10.0.1.158` (was thought powered off — see status above).
- No UPS currently documented.
