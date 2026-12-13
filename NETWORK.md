# Alpha Network

## Overview

The **alpha-network** is a homelab network operating on the `10.0.1.0/24` subnet. It serves as the backbone for self-hosted services, media streaming, home automation, and lab experimentation.

**Subnet:** `10.0.1.0/24`  
**Default Gateway:** `10.0.1.1` (OPNsense)  
**DHCP:** OPNsense  
**DNS:** Pi-hole (`10.0.1.253`)  
**Public IP:** Dynamic (assigned by ISP via fiber ONT)

---

## Physical Topology

```
              Internet
                 │
            [ONT - Fiber Modem]
                 │
         [OPNsense - Dell OptiPlex]
          │                   │
    10.0.1.0/24 LAN         WAN (ISP)
          │
    [TL-SG108E Switch]
     /     │   │    │     \
    │      │   │    │      │
Latitude Pi 5 Mac Mini EAP 670  Pi 3
 .134   .100  .108   .216  .158
  ✅
   (link restored 2026-09-24; was .176)
   ├── ALphaMAIN .43 (NEW Aug 2026 — .141 → .233 → .234 → .238 → .43; usually off)
   ├── ALpha-Server .135 (NEW Aug 2026 — Frigate NVR)
   ├── Pi-hole .253 (macvlan DNS)
   └── Docker services (light — *arr, Immich, zigbee, MQTT)
```

> **✅ 2026-09-27:** The Latitude (now `.134`) is **back online** — its Ethernet link died ~2026-08-20 and returned **2026-09-24**; the machine never powered off, so Jellyfin/RomM/n8n/FreshRSS/Homepage/Dozzle **and its Immich stack are all UP**. A **second Immich stack** was added on the Pi 5 (`.100:2283`) on 2026-09-08 while the Latitude was unreachable — two instances now exist. ALpha-Server (`.135`) still runs only Frigate.

---

## Hardware & Roles

| Device | Model / Spec | Role |
|--------|-------------|------|
| **OPNsense** | Dell OptiPlex | Router, DHCP server, stateful firewall |
| **ALphaMAIN** | ASUS (model TBD) | Personal gaming PC — SSH-monitor only, no agents (added Aug 2026, IP .43) |
| **ALpha-Server** | Custom AMD (Ryzen 5 3600, RX 580) | Frigate NVR / GPU box — Ubuntu 24.04 (added Aug 2026) |
| **alphamobile-1** | Dell Latitude 5501 (i7-9850H) | Heavy lifter — transcoding, ML, DBs — ✅ Online (link restored 2026-09-24; IP now `.134`) |
| **alphapi5** | Raspberry Pi 5 | Orchestration — *arr, Zigbee, DNS, **Immich (2nd instance since 2026-09-08)** |
| **alphapi3** | Raspberry Pi 3 | Secondary node (travel stick plans) |
| **alphamox** | Mac Mini | Proxmox hypervisor, HA VM |
| **TL-SG108E** | TP-Link 8-port | Managed Gigabit switch |
| **EAP 670** | TP-Link Omada | WiFi 6 access point (PoE powered, standalone) |

---

## IP Assignments

| Device | IP | Purpose |
|--------|-----|---------|
| OPNsense | `10.0.1.1` | Router, DHCP, firewall |
| ALphaMAIN | `10.0.1.43` | **NEW Aug 2026** — main machine (ASUS); DHCP moved `.141` → `.233` → `.234` → `.238` → **`.43`** (MAC verified 2026-12-13; `.238` now vacant) |
| ALpha-Server | `10.0.1.135` | **NEW Aug 2026** — Frigate NVR (Ryzen 5 3600, Ubuntu 24.04) · 🟢 **BACK ONLINE 2026-11-30 18:56 EST** (same MAC/IP, ARP-verified 2026-12-06) — ⚠️ Frigate up but camera feeds 0 fps |
| alphamobile-1 | `10.0.1.134` | Latitude heavy lifter — 🔴 **OFFLINE since 2026-11-28 17:10 EST** (ARP `FAILED`; dropped the same second as ALpha-Server) |
| alphapi5 | `10.0.1.100` | Orchestration — *arr, Zigbee, DNS, RDTClient, **Immich** |
| alphapi3 | `10.0.1.158` | Secondary node (travel stick plans) |
| HP Printer 1 | `10.0.1.103` | Office printer |
| alphamox | `10.0.1.108` | Proxmox hypervisor |
| HP Printer 2 | `10.0.1.116` | Secondary printer |
| LG TV | `10.0.1.138` | Smart TV (LG Innotek OUI — was .143) |
| HA VM | `10.0.1.154` | Home Assistant |
| Eufy HomeBase | `10.0.1.97` | Camera bridge (DHCP `.187` → `.88` → `.97`; MAC-verified 2026-11-22) |
| Pi-hole | `10.0.1.253` | DNS resolver (macvlan container on Pi 5) |
| EAP 670 | `10.0.1.216` | WiFi access point (DHCP moved from `.157` — verified 2026-09-20) |

> **Note (2026-09-20):** Two documented devices picked up new DHCP leases this week — the EAP 670 (`.157` → `10.0.1.216`) and the Eufy HomeBase (`.187` → `10.0.1.88`). Neither is statically reserved on OPNsense, so re-check the ARP/lease table if a service can't reach them.
>
> **Note (2026-09-27):** The **Latitude (alphamobile-1)** also re-leased — `.176` → **`10.0.1.134`** — when its Ethernet link came back on 2026-09-24 after ~5 weeks down (the old `.176` address is now vacant). Same root cause: **no DHCP reservation**. Adding reservations for the Latitude, EAP and HomeBase would end this recurring IP churn.
>
> **Note (2026-11-01):** **ALphaMAIN re-leased `.233` → `.234`** — the weekly ARP sweep found ASUSTek MAC `30:c5:99:ef:5c:b4` on `.234`, and `.233` is now empty (`FAILED` in the ARP table). OPNsense change records show admin logins from `10.0.1.234` on 2026-10-20 (Xbox NAT rule edits), so the move happened on or before then — the daily check has been pinging the dead `.233` ever since and reporting "usually off". Nothing is reserved, so this will keep happening.
>
> **Note (2026-11-15):** **ALphaMAIN moved again, `.234` → `.238`** — the weekly ARP sweep matched ASUSTek MAC `30:c5:99:ef:5c:b4` at `10.0.1.238` while `.234` was `FAILED` in the ARP table. This is the **5th documented-device re-lease since August** (Latitude, HomeBase, EAP, ALphaMAIN ×2). `.238` sits inside the dnsmasq pool (`10.0.1.41`–`.245`), so it is a normal lease, not a reservation, and `.238` itself stopped answering a few minutes after the sweep (machine asleep). The cron's `KNOWN_HOSTS` and the daily probe now point at `.238`; `.234` is deliberately unlisted so a return there gets flagged.
>
> **Note (2026-11-22):** **Eufy HomeBase 2 moved `.88` → `.97`** (MAC `90:bf:d9:34:bf:c2`, unchanged). Verified three ways: the ARP sweep shows the HomeBase MAC on `10.0.1.97` with `.88` `FAILED`; RTSP `:554` + Eufy API `:9000` answer only on `.97`; and `eufy-security-ws` logged `Connected to station T8010T15250917B0 on host 10.0.1.97` (2026-11-22 05:18). This is the **6th documented-device re-lease since August** (Latitude `.176`→`.134`, HomeBase `.187`→`.88`→`.97`, EAP `.157`→`.216`, ALphaMAIN `.233`→`.234`→`.238`). Camera streams were **not** disrupted — go2rtc pulls from the Pi 5 bridge (`10.0.1.100:8554`), not from the HomeBase IP. `.88` is now deliberately unlisted in the monitor so a return there would be flagged.

> **Note (2026-12-13):** **ALphaMAIN re-leased again, `.238` → `.43`.** `.238` is vacant (`FAILED`/`INCOMPLETE`) while ASUSTek MAC `30:c5:99:ef:5c:b4` sat at `10.0.1.43` — and, ~30 minutes older, at `10.0.1.42` as well, so the box appears to hold a second DHCP lease (likely a Windows `vEthernet` adapter). `.43` had the freshest confirmation and is the address now documented. This is the **7th documented-device re-lease since August** (Latitude `.176`→`.134`, HomeBase `.187`→`.88`→`.97`, EAP `.157`→`.216`, ALphaMAIN `.233`→`.234`→`.238`→`.43`) — five addresses for one PC in four months, plus the transient `.42`. The weekly sweep printed "none" because `nmap -sn` cannot see the machine in modern standby; `ip neigh` did. `.238` is deliberately unlisted so a return gets flagged.

> **🟡 Update (2026-12-06):** **ALpha-Server is BACK** — it returned **2026-11-30 18:56 EST** on the **same IP `.135` and same MAC `d4:5d:64:aa:45:b1`** (ARP `REACHABLE`, uptime 5 d 15 h, `frigate` container `Up 5 days (healthy)`, Tailscale `alpha-server` online again). **The Latitude `10.0.1.134` is still OFFLINE** (8 days; Tailscale node last seen 7 d ago, ARP `INCOMPLETE`) — so the "shared power" theory is likely wrong: only one of the two boxes came back. Frigate's **cameras are still dark** (all 5 streams 0 fps, ffmpeg `404` from go2rtc `10.0.1.100:8554`, no recordings since the return).
>
> **🟡 Update (2026-12-13):** **The eufy bridge was a red herring — go2rtc on the Pi has an empty `streams:` config.** `eufy-security-ws` (`10.0.1.100:3002`) is **open** and receiving HomeBase push notifications, so the 2026-12-06 "bridge refused → bridge is the fault" call is retracted. The actual break: `~/go2rtc/go2rtc.yaml` is `streams: {}` (unchanged since **2026-08-02**), so go2rtc `404`s every RTSP path; Frigate's feeds are 0 fps and **nothing has been recorded since 2026-08-01**. Fix = re-add the five streams with a fresh HA token and restart `go2rtc`. Also: **the Latitude `.134` is still offline (15 days)** and **ALphaMAIN moved to `.43`** (2026-12-13 note above). See [CHANGELOG.md](CHANGELOG.md).
>
> **🔴 Note (2026-11-29):** **Two always-on hosts are off the LAN — `10.0.1.135` (ALpha-Server) and `10.0.1.134` (Latitude).** Both fail ARP from **two** vantage points (alphapi5 `eth0` + alphamox `vmbr0`) and neither MAC appears anywhere else in the sweep, so this is **not** a re-lease. Tailscale last-seen pins both to the **same instant, `2026-11-28T22:10:00Z` (17:10 EST)** → simultaneous loss, i.e. shared power (PDU/UPS/circuit) or switch port, not two independent failures. Everything else is healthy: OPNsense `.1`, alphapi5 (up 100 days), alphamox (14 weeks), alphapi3 (22 weeks), HA `.154`, EAP 670 `.216`, printers, HomeBase `.97`, Pi-hole `.253`.
> **Monitoring caveat:** alphapi5's own Tailscale node key expired **2026-11-23 22:06 EST** and was never re-authenticated, so (a) remote access from outside the LAN is down for the Pi, and (b) the daily Latitude probe (which goes via `100.82.167.20`) has been a **false ❌ since 11-24** — the Latitude's real outage began 11-28 17:10. Run `sudo tailscale up` on alphapi5. See [CHANGELOG.md](CHANGELOG.md).

---

## VLANs (configured Aug 2026)

OPNsense has four VLAN interfaces (confirmed live 2026-08-09). No static mappings yet — devices must be moved/assigned explicitly.

| VLAN | Name | Subnet | OPNsense IP |
|------|------|--------|-------------|
| vlan01 | Trusted | `10.0.10.0/24` | `10.0.10.1` |
| vlan02 | Services | `10.0.20.0/24` | `10.0.20.1` |
| vlan03 | IoT | `10.0.30.0/24` | `10.0.30.1` |
| vlan04 | Guest | `10.0.40.0/24` | `10.0.40.1` |

> All four gateways serve the OPNsense web UI on :80/:443. As of 2026-08-09 no LAN device has been moved to a VLAN yet (everything still on the flat 10.0.1.0/24).

---

## DHCP

- **Server:** OPNsense — **Dnsmasq** (DHCP + DNS plugin, v1.0.8; confirmed in the 2026-10-20 config backup — *not* ISC DHCP or Kea)
- **Scope:** `10.0.1.41` – `10.0.1.245` (from the dnsmasq `dhcp_ranges` in the 2026-10-20 config backup; older docs said `.50`–`.254`)
- **Reservations:** ⚠️ **Essentially none.** The 2026-10-20 config backup holds exactly **one** static host entry — `XBOX` at `10.0.1.170` (`1c:1a:df:62:ee:bc`) — and **no static mappings for any documented server or AP**. Previous docs claimed "all static IPs above are configured as DHCP reservations by MAC address"; that was incorrect and is the root cause of the recurring IP churn below.
- **⚠️ 2026-08-23 note:** reservations are NOT enforced — ALphaMAIN's lease moved `.141 → .233` despite the docs listing `.141` (OPNsense unreachable from the cron host to verify, so treat DHCP IPs as best-effort).
- **⚠️ 2026-11-01 note:** ALphaMAIN moved again, `.233 → .234` (same MAC `30:c5:99:ef:5c:b4`; `.233` no longer answers ARP). That is the 4th documented-device re-lease since August (Latitude, EAP, HomeBase, ALphaMAIN). **Fix: add static mappings for ALphaMAIN, the Latitude, the EAP 670 and the HomeBase.**
- **⚠️ 2026-11-15 note:** ALphaMAIN re-leased a **5th** time, `.234 → .238` (same MAC; `.234` now empty). Two leases in a month for a machine that is usually off means dnsmasq is reshuffling addresses on every boot — it has held `.233`, `.234` and `.238` in ~3 months. **Still no reservations in the 2026-10-20 config backup; the static-mapping fix above remains outstanding.**
- **⚠️ 2026-12-13 note:** ALphaMAIN re-leased a **7th** time, `.238 → .43` (same MAC; `.238` now empty, and `.42` briefly held the same MAC too). Five addresses in four months for one PC. **Still no reservations — the static-mapping fix above remains outstanding and this will keep recurring.**
- **Verifying config without SSH:** router SSH (port 22) has been dead for months, but OPNsense **config backups** are stored on alphapi5 in `/home/alpha/backups/opnsense/` (latest manual snapshot `opnsense-config-20261020-0624-prexboxnat.xml`; not yet automated) — they carry the full dnsmasq config (scope, static hosts) and the `<username>root@<ip>` records showing who changed what, from where. Active leases themselves are runtime-only and still need the web UI.
- **Lease time:** 24 hours (default)
- **DNS servers advertised:** `10.0.1.253` (Pi-hole) — single server handed out to force all DNS through Pi-hole

### Adding a new reservation
1. Log into OPNsense → **Services > DHCP Server > LAN**
2. Scroll to **DHCP Static Mappings**
3. Click **+** — enter MAC address, IP address, hostname
4. Optionally set a static ARP entry for extra protection against IP spoofing

---

## DNS

- **Server:** Pi-hole v6 (containerized on alphapi5)
- **Address:** `10.0.1.253`
- **Network mode:** macvlan — has its own IP on the LAN, bypasses host networking
- **Upstream DNS:** Cloudflare (`1.1.1.1`, `1.0.0.1`) or Quad9 (`9.9.9.9`) — set via Pi-hole admin UI
- **Local domain:** `alpha.lan` (optional; conditional forwarding not currently configured)
- **Admin UI:** `http://10.0.1.253/admin` (password in vault)

All LAN clients receive Pi-hole as their only DNS server via DHCP. This ensures ad/tracker blocking applies network-wide. For devices that bypass DHCP (e.g., static IPs), configure DNS manually to `10.0.1.253`.

### Adding local DNS records
Pi-hole can be used for local name resolution via **Local DNS Records** in the admin panel. Alternatively, use OPNsense's **Unbound DNS** with **Host Overrides** if you prefer the router handle it. Currently, the network relies on IP addresses rather than hostnames for internal access.

---

## Firewall

### Edge (OPNsense)
- **Stateful inspection** enabled on all interfaces
- **Default policy:** Block inbound from WAN, allow all outbound
- **Anti-lockout rule:** Enabled (port 22/443 on LAN always accessible)
- **NAT:** Outbound NAT (automatic) for LAN → WAN traffic
- **Port forwards:** None on standard ports. Any external access goes through Tailscale.

### Host-level (UFW)

**alphapi5 (Pi 5)**
```
Status: active
To                         Action      From
--                         ------      ----
22/tcp (SSH)               ALLOW       10.0.1.0/24
9000/tcp (Portainer)       ALLOW       10.0.1.0/24
3000/tcp (RomM)            ALLOW       10.0.1.0/24
8096/tcp (Jellyfin)        ALLOW       10.0.1.0/24
3001/tcp (Uptime Kuma)     ALLOW       10.0.1.0/24
2283/tcp (Immich)          ALLOW       10.0.1.0/24
Anywhere                   ALLOW       Tailscale (100.x.y.z)
```

**alphamox (Mac Mini / Proxmox)**
```
Status: active
To                         Action      From
--                         ------      ----
22/tcp (SSH)               ALLOW       10.0.1.0/24
8006/tcp (Proxmox Web UI)  ALLOW       10.0.1.0/24
Anywhere                   ALLOW       Tailscale (100.x.y.z)
```

---

## Remote Access

### Tailscale (Primary)

Tailscale is the primary remote access method — a WireGuard-based mesh VPN with automatic NAT traversal.

| Node | Hostname | Tailscale IP | State (2026-12-06) |
|------|----------|-------------|--------------------|
| alphapi5 | alphapi5 | `100.101.94.73` | 🔴 **Logged out since 2026-11-23 22:06 EST** — node key expired, re-auth never completed; run `sudo tailscale up` |
| alphamox | alphamox | `100.124.155.110` | ✅ online |
| ALpha-Server | alpha-server | `100.123.100.38` | 🟢 **online again** (node reconnected with the box on 2026-11-30 18:56 EST) |
| alphamobile-1 | alphamobile-1 | `100.82.167.20` | 🔴 offline — last seen **7 days ago** (`2026-11-28T22:10Z`) |
| iPhone | — | `100.89.238.113` |

**Subnet routing:** The Mac Mini (alphamox) is configured as a **subnet router** for `10.0.1.0/24`. This allows remote devices (e.g., iPhone) to reach LAN-only services like Home Assistant (`10.0.1.154:8123`) without exposing them to the internet.

**Setup summary:**
1. Install Tailscale on each node via `curl -fsSL https://tailscale.com/install.sh | sh`
2. Authenticate each node: `tailscale up`
3. On the subnet router: `tailscale up --advertise-routes=10.0.1.0/24 --accept-routes`
4. Approve the advertised routes in the [Tailscale Admin Console](https://login.tailscale.com) under **Machines > Edit Route Settings**

> **⚠️ Important routing fix:** On nodes that are *not* the subnet router (e.g., alphapi5), set `--accept-routes=false` to prevent Tailscale from routing local subnet traffic through the mesh tunnel instead of the LAN. Without this, traffic to `10.0.1.x` destinations gets sent through `tailscale0` instead of `eth0`, breaking local communication. This was a hard-learned lesson — the Pi 5 became unreachable from the LAN because all return traffic was going out through the Tailscale tunnel.

### WireGuard (Fallback)

WireGuard is configured on OPNsense but is **not actively used**. Tailscale replaced it for all remote access — no need to maintain port forwards or dynamic DNS when using Tailscale.

---

## WiFi

- **Access Point:** TP-Link EAP 670 (WiFi 6, 2.4/5 GHz) at `10.0.1.216` (was `.157` until ~Sep 2026)
- **Power:** PoE (via included PoE injector or PoE switch — currently via injector)
- **Management:** Standalone mode (Omada controller removed Aug 2026 — EAP runs autonomously with cached config)

### SSIDs

| SSID | Band | Purpose |
|------|------|---------|
| `Prince Network` | 2.4/5 GHz | Main network, bridged to LAN, clients get DHCP from OPNsense |

> No VLANs are configured for WiFi clients yet — the EAP bridges to the flat `10.0.1.0/24` network. (OPNsense-side VLANs exist as of Aug 2026, see [VLANs](#vlans-configured-aug-2026) — nothing is routed to them yet.)

---

## Switch

- **Model:** TP-Link TL-SG108E (8-port Gigabit)
- **Mode:** Unmanaged (operating as a simple dumb switch)
- **VLANs:** Not configured
- **Connections:**
  - Port 1: OPNsense LAN (uplink)
  - Port 2: alphapi5
  - Port 3: alphamox (Proxmox)
  - Port 4: EAP 670 (PoE injector)
  - Port 5: alphapi3 (now online at `.158`)
  - Port 6–8: Open / future expansion

The "Easy Smart" features of this switch are unused; it functions purely as an unmanaged gigabit switch.

---

## Key Services (alphapi5)

The Raspberry Pi 5 (`10.0.1.100`) runs Docker with the following LAN services:

| Service | URL | Port |
|---------|-----|------|
| Portainer | `http://10.0.1.100:9000` | Docker management |
| Uptime Kuma | `http://10.0.1.100:3001` | Uptime monitoring |
| Sonarr / Radarr / Prowlarr / Bazarr | `http://10.0.1.100:8989/7878/9696/6767` | *arr media automation |
| Zigbee2MQTT + Mosquitto | `10.0.1.100:8080/1883` | Zigbee bridge + MQTT |
| RDTClient | `http://10.0.1.100:6500` | Real-Debrid download client |
| Immich | `http://10.0.1.100:2283` | Photo library (returned from the Latitude 2026-09-08; + Postgres, Redis, ML containers) |
| go2rtc | `rtsp://10.0.1.100:8554` | RTSP restreamer (Eufy/camera streams → HA + Frigate) |

> **✅ 2026-09-27:** The **Latitude is back online at `10.0.1.134`** (link restored 2026-09-24) — **Jellyfin (`:8096`), RomM (`:3000`), n8n (`:5678`), FreshRSS (`:8082`), Homepage (`:3001`), Dozzle (`:8888`) and its own Immich (`:2283`) are all UP again**. Note the **Pi 5 gained its own separate Immich stack on 2026-09-08** while the Latitude was unreachable, so **two Immich instances now exist** (`.100:2283` and `.134:2283`) — reconcile. Also: Uptime Kuma's Latitude monitors still point at the dead `.176` and need repointing to `.134`. See [HARDWARE.md](HARDWARE.md).

---

## Maintenance Notes

### Rebooting OPNsense
- SSH to `10.0.1.1` or use the web UI at `https://10.0.1.1`
- Command: `sudo reboot`
- Expect ~2 min downtime during boot — all LAN traffic halts until the firewall is back up

> **⚠️ 2026-09-06:** SSH (port 22) to `10.0.1.1` has been **unreachable from alphapi5 and ALpha-Server** for several weeks (connection timeout — the anti-lockout rule allows it, so the OPNsense SSH daemon itself may be stopped). Use the **web UI** (`https://10.0.1.1`) instead. This is why the weekly check's DHCP-lease fetch has been failing — see [CHANGELOG.md](CHANGELOG.md).

### Pi-hole updates
- Run inside the Docker container: `docker exec pihole pihole -up`
- Gravity (blocklist) update: `docker exec pihole pihole updateGravity`
- Web UI: `http://10.0.1.253/admin`

### Adding a new device to the network
1. Physically connect (Ethernet) or connect to the `Prince Network` SSID (WiFi)
2. Device gets a DHCP lease in the `10.0.1.50–254` range
3. Optionally create a **DHCP reservation** in OPNsense for a static IP
4. Point DNS to `10.0.1.253` manually if the device uses static networking
5. **Document it** — add to [HARDWARE.md](HARDWARE.md) / [NETWORK.md](NETWORK.md) so the weekly cron and monitoring know it exists

### Troubleshooting connectivity
1. **Is the device on the right network?** Check that WiFi SSID is `Prince Network` (not guest)
2. **Does it have an IP?** Run `ip a` (Linux) or `ipconfig` (Windows) — should be `10.0.1.x`
3. **Can it reach the gateway?** `ping 10.0.1.1`
4. **DNS working?** `nslookup google.com 10.0.1.253` — should resolve
5. **Check Pi-hole query log** at `http://10.0.1.253/admin/query_log.php` — look for blocked queries
6. **Check OPNsense firewall logs** at **Firewall > Log Files**

---

## Future Improvements

- [ ] Configure **VLANs** for IoT device isolation
- [ ] Enable **mDNS reflector** on OPNsense for service discovery across subnets
- [ ] Set up **conditional forwarding** in Pi-hole for `alpha.lan` domain resolution
- [ ] Replace flat switch with a **managed PoE switch** (e.g., TL-SG2008P) for VLAN trunking
- [ ] Implement **automatic backup** of OPNsense config to alphapi5
- [ ] Add a **fallback internet connection** (4G LTE failover via USB modem on OPNsense)
- [ ] Decide Latitude fate: it is **back online (2026-09-24)** at `.134` with all services up — so now the open item is to **reconcile the two Immich instances** (Pi 5 `.100:2283` and Latitude `.134:2283`) and decide whether to retire one, plus add **DHCP reservations** (Latitude/EAP/HomeBase) to stop the recurring IP churn.
