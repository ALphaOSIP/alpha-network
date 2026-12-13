# 📋 Changelog

> Weekly log of major changes to the Alpha Network homelab.

---

## 2026-12-13 — ALphaMAIN Re-leased `.238` → `.43` (7th Re-lease, Missed by the Sweep); Frigate's Real Fault Found: go2rtc Has **No Streams** Since Aug 2

### 🔧 Infrastructure
- **ALphaMAIN (ASUS gaming PC, MAC `30:c5:99:ef:5c:b4`) is now at `10.0.1.43`.** The weekly report's infra row printed `none detected`, but a manual `ip neigh` review found the documented ASUSTek MAC on a low-pool address while **`.238` is vacant (`FAILED`/`INCOMPLETE`)**. This is the **7th documented-device re-lease since August** (Latitude `.176`→`.134`, HomeBase `.187`→`.88`→`.97`, EAP `.157`→`.216`, ALphaMAIN `.233`→`.234`→`.238`→`.43`). The box has now held **five addresses in four months** (`.141`, `.233`, `.234`, `.238`, `.43` — plus a transient `.42`).
- **Both `.42` and `.43` carried ALphaMAIN's MAC.** The neighbour table held the same NIC at both addresses; `.43`'s confirmation was minutes old at check time, `.42`'s ~30 min older, and `.238` older still. Most likely a second DHCP lease from a Windows `vEthernet`/bridge-style adapter, but either way ALphaMAIN is double-leased in the bottom of the pool and `.238` is dead. **No TCP ports answer on `.42`/`.43`** (22/80/139/443/445/3389/5900/62078 closed) — Windows firewall + modern standby, so identity rests on the MAC, as always.
- **Why the check missed it (4th false negative of this class):** `nmap -sn` from the Pi reported **0 hosts up** for `.42`/`.43`. A Windows box in modern standby answers ARP only intermittently, so the sweep saw nothing and the infra row printed "none detected by ARP MAC review". It was found by reading `ip neigh` (which still held the MAC) and probing those addresses directly. **A single nmap pass is not sufficient for standby hosts — `weekly-doc-check.py` should also diff `ip neigh` (and/or do a second sweep pass).**
- **`.238` is deliberately unlisted** in `KNOWN_HOSTS` and the daily connectivity probe now targets `.43`, so a return to the old address gets flagged.

### 📷 Frigate: the eufy bridge was **not** the fault — go2rtc has an **empty `streams:` block**
- **`eufy-security-ws` is healthy**: `10.0.1.100:3002` is **open** and the log is receiving live push notifications from station `T8010T15250917B0` (the HomeBase). The 2026-12-06 diagnosis ("`:3002` refused → the bridge is the fault") is **retracted**.
- **The real fault is on the Pi:** `~/go2rtc/go2rtc.yaml` contains `streams: {}` — **no stream definitions at all** (file last modified **2026-08-02 07:46**; `go2rtc.yaml.bak`, `.bak2` and `.broken-backup` sit next to it, and their HA tokens are truncated to `eyJhbG...PozA`, presumably why restoring them was abandoned). With an empty config, go2rtc answers **every** RTSP path with `404` — exactly what Frigate's ffmpeg logs show for all five cameras (`/api/streams` returns `{}`).
- **Consequence — the cameras have been dark since early August, not since the Nov 28 outage.** Frigate's storage tree is entirely dated **2026-08-01 19:58**, 56 K, zero files. The Nov 28 host outage only added to a recording gap that already existed; 2026-12-06's "nothing recorded since the return" understated it — **there are no recordings since Aug 1.**
- **Fix (needs a human, small):** re-add the five streams to `go2rtc.yaml` (`hass://camera.*` with a fresh HA long-lived token, or direct Eufy RTSP) and restart `go2rtc`. Do **not** chase the HomeBase or the eufy bridge — both are working.

### 🔴 The Latitude (`10.0.1.134`) — still offline, now 15 days
- ARP `FAILED`, the MAC appears nowhere in the sweep, Tailscale `alphamobile-1` last seen `2026-11-28T22:10Z`. All 11 containers remain down. Still needs a physical power-on / outlet check.

### 📡 Everything else unchanged
- Pi 5 Docker fleet still **19** containers (all healthy); Zigbee still **8** paired devices; HA ✅ (`:8123` open); *arr counts still `?` (stale API keys — cosmetic, containers healthy).
- **No new infra machine joined the LAN.** The 16 undocumented ARP hosts are consumer/IoT (4× Amazon, Microsoft/Xbox `.170`, Resideo thermostat `.172`, TP-Link `.175`, Motorola `.107`, plus non-infra/random MACs incl. `.139`, `.196`). ALphaMAIN's MAC at `.42`/`.43` was the only infra hit.
- **OPNsense SSH still dead** (port 22 times out, ~15 consecutive weeks) so the DHCP lease fetch failed again; the `ip neigh`/ARP review carried the check. alphapi5's Tailscale is still logged out since 2026-11-23.

### 📝 Docs updated
- **HARDWARE.md** — ALphaMAIN summary row, spec block and topology → `.43`; ALpha-Server row points at the go2rtc root cause.
- **NETWORK.md** — ALphaMAIN IP row + new 2026-12-13 notes in the IP table and DHCP sections.
- **README.md** — topology line.
- **services/smart-home.md** — Frigate section rewritten (bridge fine, go2rtc empty, dark since Aug 1).
- **docs/services-overview.md** — 2026-12-13 update banner.
- **Scripts** — `weekly-doc-check.py` `KNOWN_HOSTS` `.238` → `.43`; `device-connectivity-check.sh` probe → `.43`.

---

## 2026-12-06 — 🟢 ALpha-Server Came Back on 2026-11-30; Latitude **Still** Down; Frigate Up but Cameras Dark

### 🟢 Recovery (undocumented until now)
- **ALpha-Server (`10.0.1.135`) has been back since 2026-11-30 18:56:05 EST** — 2 d 1 h after it dropped with the Latitude on 2026-11-28 17:10. It returned on the **same IP and same MAC `d4:5d:64:aa:45:b1`** (ARP `REACHABLE`, so **no re-lease**), SSH is reachable, **uptime 5 days 15 h** at this check (2026-12-06 10:00 EST), and Tailscale `alpha-server` (`100.123.100.38`) is online again.
- **`frigate` container is `Up 5 days (healthy)`**, API reports **v0.17.2-3d4dd3a**. Docker on the box runs Frigate only, as before.
- **The weekly check never flagged the recovery** — the missing-host row only fires when a known host is *absent*, and `.135` answered, so nothing was reported. It was found by spot-checking the outage hosts directly. The 2026-11-29 docs said "OFFLINE" for a full week after the box was actually up.

### ⚠️ Frigate is up but **not recording**
- All 5 cameras (**backyard, doorbell, driveway, front, side_door**) report **`camera_fps 0.0` / `process_fps 0`** in `/api/stats`.
- `docker logs frigate` is full of `Error opening input file rtsp://10.0.1.100:8554/<cam>` → **`Server returned 404 Not Found`**, with the watchdog restarting ffmpeg every cycle.
- **go2rtc is listening** (`.100:8554` RTSP and `.100:1984` API both accept TCP), so the restreamer is alive but has **no streams published**. The **eufy bridge is the fault**: `10.0.1.100:3002` (`eufy-security-ws`) **refused TCP** from ALpha-Server at check time, while the **HomeBase itself is reachable** at `10.0.1.97` on `:554` and `:9000`. So the cameras are fine — the bridge lost its HomeBase session and needs a restart/re-link on the Pi 5.
- **No recordings exist since the return**: `/home/alphaserver/media/frigate/storage` is ~56 K with **zero files in the last 3 h** (dirs dated Aug 1). Frigate's 14-day retention is effectively empty, so **the outage's camera gap has not been backfilled and nothing new is being captured.**

### 🔴 The Latitude (`10.0.1.134`) is still offline — 8 days
- ARP `INCOMPLETE`, ping 100% loss, Tailscale `alphamobile-1` last seen **7 days ago**. All 11 containers (Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich + Postgres/Redis, Watchtower) remain down.
- **This breaks the 2026-11-29 "shared power" theory.** The two boxes dropped to the same second, but only ALpha-Server came back — and it came back at 18:56 on a Sunday, i.e. someone restored *its* power alone. The Latitude needs a physical power-on / outlet check.

### 📡 Everything else unchanged
- Pi 5 Docker fleet still **19** containers; Zigbee still **8** paired devices; HA ✅; *arr movie/series counts still `?` (stale API keys — cosmetic, containers healthy).
- **No new infra hosts.** The 17 undocumented ARP entries are all consumer/IoT (Amazon, Microsoft/Xbox, Resideo thermostat, TP-Link, Apple, randomized MACs) and correctly ignored.
- **OPNsense SSH still dead** (port 22 times out, ~14 consecutive weeks) so the DHCP lease fetch failed again; only `10.0.1.134` is missing from the LAN among known infra.

### 📝 Docs updated
- **HARDWARE.md** — ALpha-Server row/spec block now 🟢 back online 2026-11-30 18:56 with the partial-recovery caveat; topology line and Power & Environment section rewritten (shared-power theory questioned, Latitude still down).
- **NETWORK.md** — `.135` IP row updated to online; new 2026-12-06 note above the 2026-11-29 outage note.
- **README.md** — status banner and topology updated.
- **docs/services-overview.md** — 2026-12-06 update banner; 2026-11-29 outage demoted to historical.
- **hardware/latitude.md** — new "STILL OFFLINE — 8 days" banner.
- **services/smart-home.md** — Frigate section rewritten: host back, container healthy, **not recording** (bridge fault, `:3002` refused, HomeBase fine).

---

## 2026-11-29 — ⚠️ MAJOR OUTAGE: ALpha-Server **and** the Latitude Dropped Together at 17:10 EST Nov 28; alphapi5's Tailscale Expired Nov 23 (Masked It)

### 🔴 Outage
- **Two always-on infra hosts are OFF the LAN right now** — the weekly report's missing-host check fired for both `10.0.1.135` (ALpha-Server) and `10.0.1.134` (Latitude) for the first time since it was added. This is **not** an IP change: neither MAC reappears anywhere in the sweep, and ARP is `FAILED`/`INCOMPLETE` for both from **two independent vantage points** (alphapi5 `eth0` and alphamox `vmbr0`).
  - **ALpha-Server** (`d4:5d:64:aa:45:b1`, Frigate NVR): last good SSH was the daily check on **2026-11-28 07:00 EST** (uptime ~14 weeks); today's check returns `No route to host`, ping 100% loss, ARP `FAILED`. **Frigate is not recording** (14-day retention corpus is on that box, not the Pi).
  - **Latitude / alphamobile-1** (`34:48:ed:31:23:97`): ping 100% loss, ARP `FAILED` from both hosts. **Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle, Immich + Postgres/Redis, Watchtower (11 containers) are all down.** (The Pi 5's own Immich stack at `.100:2283` is unaffected and still serving photos.)
- **Both boxes went offline at the same instant.** Tailscale (queried from alphamox, which is still logged in) reports `alpha-server` and `alphamobile` **both last seen `2026-11-28T22:10:00Z` = 17:10 EST** — to the same second, for two physically separate machines. A simultaneous double loss points at **shared power** (same strip/PDU/UPS/circuit) or a shared switch port/PSU, **not** two independent software failures. The rest of the LAN is healthy and was never interrupted: alphapi5 **up 100 days**, alphamox up 14 weeks, alphapi3 up 22 weeks, and OPNsense `.1`, HA `.154`, EAP 670 `.216`, both printers, HomeBase `.97` and Pi-hole all answer normally.
- **Likely to be power, not a repeat of the Aug 2026 link failure.** The Latitude's Aug outage was `eno2` link-only (machine stayed up on Tailscale). This time its **Tailscale node went offline too** — the machine itself stopped, and it stopped at the same second as ALpha-Server. Physical check of both boxes' power is the first action.

### 📡 Monitoring — an important correction to the daily log
- **The Latitude's ❌ streak since 2026-11-24 was a false negative, not a 5-day outage.** `device-connectivity-check.sh` tests the Latitude *through Tailscale* (`100.82.167.20:22`), and **alphapi5's own Tailscale node key expired on 2026-11-23 22:06 EST** (control plane: `nodeKeyExpired=true`, auth URL issued, never completed; last seen `2026-11-24T03:06Z`). With alphapi5 logged out, *every* Tailscale probe from it fails regardless of the target's state — so the Latitude's real outage start is **2026-11-28 17:10 EST** (its Tailscale last-seen), **not** 11-24.
- **Follow-up (needs a human, not cron):** `sudo tailscale up` on alphapi5 — it has been logged out for **6 days**, which also means **remote access from outside the LAN via Tailscale is down** for the Pi 5, and the Latitude check stays blind until it is re-authenticated.
- **OPNsense SSH is still dead** (port 22 times out from the cron host, now ~13 consecutive weeks), so the DHCP lease fetch failed again; the ARP+MAC sweep carried the check. The missing-host row is doing its job — it caught this outage with no lease data at all.
- **The 18 undocumented ARP hosts are all consumer/IoT and correctly ignored:** Amazon (`08:57:fb`, `fc:49:2d`, `44:3d:54`, `a8:e6:21`, `a0:d0:dc`), Apple (`98:9e:63`, `04:e4:b6`), Microsoft/Xbox (`1c:1a:df` — the sole dnsmasq static entry at `.170`), Resideo thermostat (`b8:2c:a0`), TP-Link (`78:20:51`, `d8:07:b6`), and randomized/no-port IoT (`6c:ac:c2`, `00:33:7a`, `44:0f:b4`, `8e:3c:f9`, `52:4f:4a`, `16:f1:c6`). `.136` (`a4:36:c7`, OUI not in the local IEEE db) is new this week and is likewise not infra-named. **No new infra machine joined the LAN.**
- **Unchanged:** Pi 5 Docker fleet **19** containers (all healthy); Zigbee **8** paired devices; HA ✅ (HTTP 200); *arr movie/series counts still `?` (stale API keys — cosmetic, containers healthy); alphapi3 `.158`, alphamox `.108`, EAP 670 `.216`, both printers present.

### 📝 Docs updated
- **HARDWARE.md** — summary table and both spec blocks now say **OFFLINE since 2026-11-28 17:10 EST** (was "✅ Online"); ASCII topology marked.
- **NETWORK.md** — IP table rows for `.135`/`.134`, the Tailscale node table (alphapi5 logged out since 2026-11-24; alpha-server + alphamobile offline since 2026-11-28 22:10Z) and a new dated outage note.
- **hardware/latitude.md** — status banner rewritten for the current outage (the 2026-09-24 restoration note is kept below as history).

### ✅ When the boxes come back
1. Confirm ARP/MAC at `.135` (`d4:5d:64:aa:45:b1`) and `.134` (`34:48:ed:31:23:97`) before assuming the IPs held — **no DHCP reservations exist** (proven from the 2026-10-20 config backup: one static entry only, `XBOX` → `.170`), so re-leases are likely after downtime.
2. Check `docker ps` on both: Frigate on ALpha-Server, and the 11-container fleet on the Latitude.
3. Then finally add the four reservations (ALphaMAIN, Latitude, EAP 670, HomeBase) — see the standing item below.

---

## 2026-11-22 — Eufy HomeBase Re-leased `.88` → `.97` (6th Documented Re-lease; Cameras Unaffected)

### 🔧 Infrastructure
- **Eufy HomeBase 2 (T8010, MAC `90:bf:d9:34:bf:c2`) moved `10.0.1.88` → `10.0.1.97`.** The weekly sweep reported it as `DOCUMENTED HOST ON NEW IP` — the MAC is unchanged, only the lease is. `.88` is now `FAILED` in the ARP table (address vacant).
- **Verified three independent ways:** (1) the ARP sweep lists `10.0.1.97 / 90:BF:D9:34:BF:C2` with `.88` dead; (2) the HomeBase fingerprint answers only on `.97` — RTSP `:554` open, Eufy API `:9000` open, nothing on `.88`; (3) the `eufy-security-ws` bridge logged `Connected to station T8010T15250917B0 on host 10.0.1.97 and port 13196` (2026-11-22 08:20) and again at 05:18 — same station serial as the 2026-09-20 re-lease, so this is the same physical unit.
- **No service disruption.** Camera streams go through the Pi 5 bridge (`rtsp://10.0.1.100:8554`), and `go2rtc.yaml` contains no reference to the HomeBase IP — checked explicitly. The bridge discovers the HomeBase via the Eufy cloud, so the lease change was transparent to HA and Frigate.
- **Docs updated:** HomeBase `.88` → **`.97`** in NETWORK.md (IP table + new 2026-11-22 note), HARDWARE.md (ASCII topology), services/smart-home.md (HomeBase line).
- **This is the 6th documented-device re-lease since August:** Latitude `.176`→`.134`, HomeBase `.187`→`.88`→`.97`, EAP 670 `.157`→`.216`, ALphaMAIN `.233`→`.234`→`.238`. Same root cause every time — **no DHCP reservations exist** (proven from the 2026-10-20 config backup: one static entry only, `XBOX` → `.170`).
- **Unchanged:** Pi 5 Docker fleet still **19** containers (all healthy/running); Zigbee still **8** paired devices; HA ✅ (HTTP 200); *arr movie/series counts still `?` (stale API keys — cosmetic); ALpha-Server Frigate-only; Latitude ✅ at `.134`; alphapi3 `.158`, alphamox `.108`, both printers, EAP 670 `.216` all present. **No genuinely new infra machine joined the LAN** — the infra row fired only because a *documented* host changed IP.

### 📡 Monitoring
- **Monitor updated:** `weekly-doc-check.py` `KNOWN_HOSTS` now carries `.97` in place of `.88` (`.88` deliberately unlisted so a return there gets flagged). `DOCUMENTED_MACS` unchanged — the MAC never moved, and it is what caught this.
- **The 15 undocumented ARP hosts are all consumer/IoT and correctly ignored:** Amazon (`08:57:fb`, `fc:49:2d`, `44:3d:54`, `a8:e6:21`, `a0:d0:dc`), Apple (`98:9e:63`), Microsoft/Xbox (`1c:1a:df` — the sole dnsmasq static entry), Resideo thermostat (`b8:2c:a0`), TP-Link (`78:20:51`, `d8:07:b6`), and randomized-MAC/no-port IoT (`16:f1:c6`, `44:0f:b4`, `00:33:7a`, `8e:3c:f9`, `04:e4:b6`). None is infra-named.
- **OPNsense SSH still dead** — port 22 times out from the cron host (~12 consecutive weeks), so the lease fetch failed again; the ARP+MAC sweep carried the check. Active leases remain unreadable from cron.
- **Standing fix (still not done):** add DHCP reservations for ALphaMAIN, the Latitude, the EAP 670 and the HomeBase. Four devices have now churned six times in four months.

---

## 2026-11-15 — ALphaMAIN Re-leased `.234` → `.238` (the New MAC-Matching Detector Caught It on Its First Real Test)

### 🔧 Infrastructure
- **ALphaMAIN (ASUS gaming PC, MAC `30:c5:99:ef:5c:b4`) moved off `.234` to `10.0.1.238`.** The weekly ARP sweep matched the documented NIC at `10.0.1.238` while `10.0.1.234` was `FAILED` in the ARP table (address vacant). This is the **5th documented-device re-lease since August** (Latitude `.176`→`.134`, HomeBase `.187`→`.88`, EAP 670 `.157`→`.216`, ALphaMAIN `.233`→`.234` on 2026-11-01, now `.234`→`.238`). The machine has now held `.233`, `.234` and `.238` in ~3 months while being "usually off" — dnsmasq is simply reshuffling the pool on each boot.
- **Identity is MAC-only, as usual.** `.238` answered the sweep's ARP probe but not ICMP, and it had gone back to standby within the hour — a follow-up scan of `.230`–`.245` minutes later saw only `.242`. Windows firewall + modern standby means an absent ping is *not* an absent machine; the ASUSTek MAC match is the conclusive evidence (same as 2026-11-01).
- **`.234` is now deliberately unlisted.** If it ever answers ARP again, the sweep will flag it rather than silently re-document it.
- **Docs updated:** ALphaMAIN `.234` → **`.238`** in HARDWARE.md (summary row, spec block, "added 2026-08-09" note, ASCII topology), NETWORK.md (topology, role table, IP table, new 2026-11-15 note, DHCP section), README.md topology. `hardware/mac-mini.md`'s historical mention of `.233`/`.234` left as-is (it documents the old Omada LXC IP, not current state).
- **Unchanged:** Pi 5 Docker fleet still **19** containers; Zigbee still **8** paired devices (z2m `bridge/health`); HA ✅ (HTTP 200); *arr movie/series counts still `?` (stale API keys — cosmetic, containers healthy); ALpha-Server still Frigate-only; Latitude ✅ at `.134`; both printers (`.103`/`.116`), alphapi3 (`.158`), alphamox (`.108`) present. **No always-on infra host was missing from the LAN** and **no new infra machine joined**.

### 📡 Monitoring
- **The 2026-11-01 `DOCUMENTED_MACS` fix worked on its first real test.** Instead of burying ALphaMAIN in the 18-host consumer list, the infra row printed `DOCUMENTED HOST ON NEW IP: ALphaMAIN (gaming PC) at 10.0.1.238 (MAC 30:c5:99:ef:5c:b4) — docs list another IP`. That is exactly the class of miss that went unnoticed on 2026-08-09 and three times since; this time detection was automatic.
- **Reports updated:** `weekly-doc-check.py` `KNOWN_HOSTS` now carries `.238` (`.234` removed on purpose, as `.233` was last time) and `device-connectivity-check.sh` probes `.238` via ARP/MAC rather than ping. `DOCUMENTED_MACS` is unchanged — the MAC didn't move, only the lease.
- **OPNsense SSH still dead** — port 22 times out from the cron host, so the lease fetch has now failed for ~11 consecutive weeks; the ARP sweep carried the check again. **Active** leases therefore remain unreadable from cron; only the static config (2026-10-20 backup) is known.
- **The 18 undocumented ARP hosts are all consumer/IoT and correctly ignored:** 5× Amazon (`08:57:fb`, `fc:49:2d`, `44:3d:54`, `a8:e6:21`, `a0:d0:dc`), Apple (`98:9e:63`, `04:e4:b6`), Microsoft/Xbox (`1c:1a:df` — the sole dnsmasq static entry), Resideo thermostat (`b8:2c:a0`), TP-Link (`78:20:51`, `d8:07:b6`), randomized-MAC mobiles (`52:4f:4a`, `8e:3c:f9`, `16:f1:c6`), no-port IoT (`6c:ac:c2`, `00:33:7a`, `44:0f:b4`). Two are new to the list this week — `.131` (`a4:36:c7`, OUI not in the local IEEE database) and `.84` (`16:f1:c6`, locally-administered/randomized) — neither is infra-named, so neither is doc-worthy. Motorola (`04:34:f6`) dropped off.
- **Standing fix (still not done):** no DHCP reservations exist for ALphaMAIN, the Latitude, the EAP 670 or the HomeBase. **This is the 5th re-lease in four months and it will keep recurring until static mappings are added on OPNsense.**

---

## 2026-11-01 — ALphaMAIN Re-leased `.233` → `.234` (Found by MAC, Missed by the Check); Config Backup Proves There Are **No DHCP Reservations**

### 🔧 Infrastructure
- **ALphaMAIN (ASUS gaming PC, MAC `30:c5:99:ef:5c:b4`) moved off `.233` to `10.0.1.234`.** Verified by MAC: the weekly ARP sweep lists `10.0.1.234 / 30:C5:99:EF:5C:B4` while `.233` is `FAILED` in the local ARP table (no reply, address vacant). This is the **4th documented-device re-lease since August** (Latitude `.176`→`.134`, HomeBase `.187`→`.88`, EAP `.157`→`.216`, now ALphaMAIN `.233`→`.234`).
- **How long has it been wrong?** The OPNsense config backups dated **2026-10-20** record `root@10.0.1.234` as the client that edited the Xbox NAT rules (`firewall_nat_edit.php`, epoch `1792446055`) — i.e. Joseph was already on `.234` four+ days before this run, presumably on ALphaMAIN. The daily connectivity check has been pinging the dead `.233` all along (see Monitoring).
- **Identity note:** `.234` answers ARP but **every TCP port probed (22/80/443/445/135/3389/5900) is filtered** — Windows firewall + possibly modern-standby, so SSH cannot re-confirm the hostname. Identity rests on the **MAC, which matches ALphaMAIN's documented NIC exactly**; that is conclusive. Do not read "all ports closed" as "machine absent".
- **Root cause finally proven — the docs' reservation claim was false.** A full OPNsense config backup (`/home/alpha/backups/opnsense/opnsense-config-20261020-0624-prexboxnat.xml`) shows the DHCP server is **Dnsmasq v1.0.8** with range **`10.0.1.41`–`10.0.1.245`** and exactly **one** static host entry: `XBOX` → `10.0.1.170` (`1c:1a:df:62:ee:bc`). **No reservation exists for ALphaMAIN, the Latitude, the EAP 670, the HomeBase or any server.** NETWORK.md previously asserted "all static IPs above are configured as DHCP reservations by MAC address" — corrected, along with the scope (old docs said `.50`–`.254`).
- **Docs updated:** ALphaMAIN `.233` → **`.234`** in HARDWARE.md (summary table, spec block, ASCII topology), NETWORK.md (topology, role table, IP table, new 2026-11-01 note, DHCP section rewritten), README.md topology, hardware/mac-mini.md. The backup location is now documented as the way to read OPNsense config without SSH.
- **No new machines:** the 18 undocumented ARP hosts are all consumer/IoT and correctly ignored — 5× Amazon (`08:57:fb`, `fc:49:2d`, `44:3d:54`, `a8:e6:21`, `a0:d0:dc`), Apple (`98:9e:63`, `04:e4:b6`), Microsoft/Xbox (`1c:1a:df` — the dnsmasq `XBOX` entry), Resideo thermostat (`b8:2c:a0`), TP-Link (`78:20:51`, `d8:07:b6`), Motorola (`04:34:f6`), randomized-MAC mobiles (`b2:7c:69`, `52:4f:4a`), no-port IoT (`6c:ac:c2`, `00:33:7a`, `44:0f:b4`). The only infra MAC in the list is ALphaMAIN's.
- **Unchanged:** Pi 5 Docker fleet still **19** containers; Zigbee **8** paired devices; HA ✅; *arr movie/series counts still `?` (stale API keys, containers healthy); ALpha-Server still Frigate-only; Latitude still up at `.134`.

### 📡 Monitoring
- **The weekly row said "none detected by ARP MAC review — agent must confirm"; confirmation reversed it.** This is the **third false-negative of this class** (Aug 23: ALpha-Server + ALphaMAIN move; Sep 27: Latitude; today: ALphaMAIN) — an ARP sweep that lists "all undocumented hosts" but is only skimmed for *new* MACs hides a *known* MAC landing on a *new IP*.
- **Blind spot #4 — the daily check has never once succeeded on ALphaMAIN and nobody noticed.** All **85** `device-check` logs from 2026-08-09 to 2026-11-01 show `❌ ALphaMAIN unreachable` — 14 on `.141`, 71 on `.233` — explained away each time as "usually off / Windows blocks ICMP". The machine simply wasn't at that address; a probe that is *expected* to fail can never detect a wrong IP. Ping is also the wrong probe for a host that blocks ICMP: **check ARP/MAC instead.**
- **Monitoring scripts updated:** `weekly-doc-check.py` `KNOWN_HOSTS` now carries `.234` (was `.233`; `.233` deliberately dropped so a reappearance is flagged) and gains a **`DOCUMENTED_MACS` map** — if a documented NIC shows up at an unknown IP the infra row now prints `DOCUMENTED HOST ON NEW IP: <name>` instead of burying it in the consumer list. `device-connectivity-check.sh` now probes `.234` and confirms presence via **ARP MAC** (verified live: "✅ ALphaMAIN present on LAN (ARP MAC 30:c5:99:ef:5c:b4 — ICMP blocked)") rather than the ping-only probe that could never pass. Neither host is in `ALWAYS_ON` — ALphaMAIN is legitimately usually off, and its absence is not a fault.
- **OPNsense SSH is still dead** — `ssh root@10.0.1.1` times out on port 22, so the weekly lease fetch fails for roughly the **10th consecutive week** (first visible 2026-08-23). The ARP sweep remains the fallback; the newly-documented config backups give static config (range/hosts), but **active** leases still require the web UI.

---

## 2026-09-27 — The Latitude Was Never Off: Link-Layer Outage, Back Online at `.134` (All Services Up); Monitoring Still Pointed at Dead `.176`

### 🔧 Infrastructure
- **MAJOR: alphamobile-1 (Dell Latitude 5501, MAC `34:48:ed:31:23:97`, Tailscale `100.82.167.20`) is ONLINE — and was never powered off.** The weekly report's "undocumented host" at **`10.0.1.134`** *is* the Latitude (same MAC; its Tailscale node is up). The machine's own kernel log tells the real story: it **booted 2026-08-12 09:49 UTC and has been up continuously ever since** — `eno2` flapped, then went **link-down 2026-08-20 ~10:56 UTC** and stayed down ~5 weeks, so the laptop ran headless and unreachable on both LAN **and** Tailscale while monitoring went red. The **link returned 2026-09-24 10:30 UTC**, it picked up a **new DHCP lease (`10.0.1.176` → `10.0.1.134`)** and SSH/Tailscale reconnected the same day (the daily connectivity check flipped ✅ on 2026-09-24, uptime "6 weeks, 1 day").
- **Consequence: every "Latitude services are DOWN" claim was wrong — they were running the whole time, just unreachable.** Verified live at `.134`: **Jellyfin `:8096`, RomM `:3000`, n8n `:5678`, FreshRSS `:8082`, Homepage `:3001`, Dozzle `:8888`, Immich `:2283` (+ `immich_machine_learning`/`_postgres`/`_redis`), Watchtower — 11 containers, all "Up 6 weeks."**
- **Two Immich instances now exist:** the Pi 5 was given its own Immich stack on 2026-09-08 — a reasonable move *at the time*, when the Latitude looked dead — but the Latitude's Immich was never stopped. **Reconcile (keep one, retire the other)** — added to NETWORK.md "Future Improvements."
- Docs corrected across **HARDWARE.md, NETWORK.md, README.md, hardware/latitude.md, hardware/pi5.md, docs/services-overview.md, services/storage.md**: Latitude status 🔴 OFFLINE → ✅ ONLINE, LAN IP `.176` → **`.134`** (Tailscale IP unchanged), service URLs updated, and the ASCII topologies / IP tables / Tailscale table / switch-port list refreshed. **Docker fleet now 31 total** (19 Pi 5 + 11 Latitude + 1 Frigate) — README's stale "20 containers" corrected.

### 📡 Monitoring
- **Weekly-report "NEW infra hosts … agent must confirm" row resolved manually.** The OPNsense SSH lease fetch failed for the **6th consecutive week** (port 22 times out), so the ARP sweep ran instead. The **only** "new" host was `.134` — which is the **Latitude at a new lease** (existing documented machine), not a new one. Every *other* undocumented host is consumer/IoT and correctly ignored: `.159` AzureWave (wifi IoT), `.187` GSD Vietnam (IP camera — `:554`/`:443`/`:8081`), Amazon Fire/Echo ×4 (`08:57:fb`, `fc:49:2d`, `a8:e6:21`, `a0:d0:dc`), Microsoft/Xbox (`1c:1a:df`), Resideo thermostat (`b8:2c:a0`), TP-Link plugs (`78:20:51`, `d8:07:b6`), randomized-MAC mobiles (`52:4f:4a`, `8e:3c:f9`, `10:68:38`).
- **Trap avoided:** last week (2026-09-20) the HomeBase/EAP re-leases were caught only because the sweep happened to sample them — this week the same class of event (a documented machine re-leasing) was caught again via the `.134` Dell MAC fingerprint. **The fix is DHCP reservations** (Latitude/EAP/HomeBase — none currently reserved).
- **`weekly-doc-check.py` updated:** `KNOWN_HOSTS` and `ALWAYS_ON` now carry **`.134`** in place of **`.176`** (the Latitude is an always-on infra host; its old address was removed so a reappearance would be flagged as churn).
- **⚠️ New monitoring gap (needs the Kuma UI — not changed from cron):** **Uptime Kuma's eight Latitude monitors** — Jellyfin, RomM, Immich, FreshRSS, n8n, Homepage, Dozzle, Watchtower, plus the `alphamobile (Latitude)` ping — **all still point at the dead `10.0.1.176`**, so they read red even though every service is up. **Repoint them to `10.0.1.134`.**
- **Unchanged:** Pi 5 still **19** containers; Zigbee still **8** paired devices (z2m `bridge/health`, 0 leaves); HA ✅; *arr movie/series counts still `?` (Sonarr/Radarr API keys stale — cosmetic, containers healthy); ALpha-Server still runs only Frigate; no *other* new machines joined.
- **Housekeeping:** `images/topology.svg` is stale (shows Jellyfin/Immich/RomM/n8n under the Pi 5, Pi 3 at `.101`/offline, and has no Latitude node) — not regenerated this run; the maintained ASCII topologies in HARDWARE.md/NETWORK.md/README.md were updated instead.

---

## 2026-09-20 — Two Documented Device IPs Corrected (Eufy HomeBase → `.88`, EAP 670 → `.216`); 5th Week Without DHCP Leases

### 🔧 Infrastructure
- **Eufy HomeBase 2 (T8010, MAC `90:bf:d9:34:bf:c2`) moved `10.0.1.187` → `10.0.1.88`** — identical fingerprint (dnsmasq-2.90 + RTSP `:554` + Eufy API `:9000`). Confirmed two independent ways: the ARP sweep now sees `90:bf:d9` at `.88`, and the `eufy-security-ws` bridging container logged `Connected to station T8010T15250917B0 on host 10.0.1.88 and port 21606` (2026-09-20 07:05). `.187` no longer answers ARP. Corrected in NETWORK.md (IP table + note), HARDWARE.md (topology), services/smart-home.md.
- **EAP 670 WiFi 6 AP (MAC `98:ba:5f:5b:48:0a`) moved `10.0.1.157` → `10.0.1.216`** — same MAC, still serving the TP-Link HTTPD login page on `:80`/`:443` (still the SSID `Prince Network` AP). `.157` no longer answers ARP. Corrected in NETWORK.md (IP table, note, WiFi section), services/network-services.md, docs/services-overview.md.
- **Root cause of both: ordinary DHCP churn — neither device has a static reservation** (with the lease fetch still broken we can't read OPNsense's `<staticmap>` list, but nothing else explains an unchanged MAC taking a new IP). `.88`/`.216` are today's leases; expect this to recur until the HomeBase and the AP get reservations.
- **No new machines, no service changes:** Docker on the Pi 5 still **19 containers** (unchanged since the Sep 8 Immich return); Zigbee still **8 paired devices** (Aqara temp/humidity, 2× Third Reality motion, 4× Third Reality bulbs, eWeLink contact — read from z2m `bridge/health`); HA ✅; ALpha-Server still runs Frigate only. alphapi3 (`.158`), alphamox (`.108`), both printers (`.103`/`.116`) present.
- **alphamobile-1 (Latitude, `10.0.1.176`) still offline — 31 days** now (since 2026-08-20). The "Known infra host MISSING from LAN" row fires correctly for it; its documented state (offline, Immich migrated back to the Pi 5) is accurate, so no doc change.

### 📡 Monitoring
- **No NEW infra hosts — manually confirmed (the row's "agent must confirm" case):** the OPNsense SSH lease fetch failed again, so the script fell back to the ARP sweep. All 18 undocumented live hosts were resolved by MAC/vendor/port fingerprint: 5× Amazon Fire/Echo (`08:57:fb`, `fc:49:2d`, `44:3d:54`, `a8:e6:21`, `a0:d0:dc`), 1× Apple (`98:9e:63`), Microsoft/Xbox (`1c:1a:df`), Resideo thermostat (`b8:2c:a0`), 4 randomized-MAC mobiles, 2 no-port IoT (`6c:ac:c2`, `00:33:7a`), a TP-Link Kasa plug (`78:20:51`, "SHIP 2.0" web UI), a second TP-Link plug (`d8:07:b6`, `:9999`) — **plus the two already-documented devices whose leases had moved** (EAP 670 at `.216`, HomeBase at `.88`) that this manual pass is how we caught. **All consumer/IoT: nothing to add to HARDWARE.md.**
- **OPNsense SSH lease fetch failing for the 5th consecutive week** (port 22 times out; the router's SSH daemon still appears stopped). The ARP-sweep fallback is the standing workaround; the OPNsense web UI (`https://10.0.1.1`) remains the only way to read leases, and it is why device IP churn is only caught when the sweep happens to sample the new lease.
- *arr movie/series counts still `?` (Sonarr/Radarr API keys stale — containers healthy; cosmetic, unchanged).

---

## 2026-09-13 — Immich Migrated Back to the Pi 5 (4 Containers); Docker Fleet 15 → 19

### 🔧 Infrastructure
- **Immich moved from the (offline) Latitude back to the Pi 5** — the retire-the-Latitude plan is underway. All four containers (`immich_server` v3, `immich_machine_learning`, `immich_postgres`, `immich_redis`) have been running **healthy on alphapi5 (`10.0.1.100`)** since 2026-09-08 15:16 UTC. Compose re-fetched from the official `release` template on 2026-09-08 (watchtower opt-out labels added — Immich needs manual updates because of DB migrations). Library at `/mnt/nas-data/immich/library`, DB at `/mnt/nas-data/immich/postgres`.
- **New Immich external library: the family "vault"** — `/mnt/nas-data/vault` is mounted **read-only** into `immich_server` (`/vault:ro`, added 2026-09-08) so the family archive is browsable in Immich without being mutated.
- **Docker fleet on the Pi 5: 15 → 19 containers** (20 total including Frigate on ALpha-Server). The four Immich containers are the entire delta.
- **go2rtc documented (was running undocumented since 2026-08-20):** `alexxit/go2rtc` on the Pi 5 is the RTSP restreamer behind HA/Frigate (API origin `http://10.0.1.154:8123`, the HA VM; Frigate consumes `rtsp://10.0.1.100:8554/...`). Added to the Pi 5 service inventory.
- **Still DOWN with the Latitude (offline since ~2026-08-20):** Jellyfin, RomM, n8n, FreshRSS, Homepage, Dozzle. Immich is the only service migrated so far — the rest are blocked on powering the Latitude back on or finishing the migration. NETWORK.md "Future Improvements" updated accordingly.

### 📡 Monitoring
- **No NEW infra hosts this week (confirmed manually):** the ARP/MAC sweep surfaced 16 undocumented live hosts — **all consumer-class** (Apple, Amazon Fire/Echo, Microsoft/Xbox, Resideo thermostat, TP-Link Kasa/Tapo, random-MAC mobiles/printers). No `ALpha*`/server-like OUIs — nothing that warrants a HARDWARE.md entry.
- **OPNsense SSH lease fetch still failing — 4th consecutive week** (port 22 times out; the daemon appears stopped). Web UI (`https://10.0.1.1`) remains the workaround; the weekly script keeps falling back to the ARP sweep.
- **"Known infra host MISSING from LAN" fired correctly** for `10.0.1.176` (Latitude) — expected, offline since 2026-08-20 and already documented as such (not a new outage).
- Zigbee still **8** devices, HA ✅, *arr containers UP (movie/series counts still `?` — Sonarr/Radarr API keys still stale/401).

---

## 2026-09-06 — Latitude (alphamobile-1) OFFLINE Since Aug 20, Heavy Services Down; Monitoring Blind Spot #3 Fixed

### 🔧 Infrastructure
- **alphamobile-1 (Dell Latitude 5501, `10.0.1.176` / Tailscale `100.82.167.20`) has been OFFLINE since ~2026-08-20 03:25 EDT** — 17 days as of this check. Not on the LAN at all today (no ARP reply, absent from the root ARP sweep, direct TCP to its ports fails). Uptime Kuma flipped to `EHOSTUNREACH` at 2026-08-20 03:25 after being green Aug 5–19; Tailscale control plane agrees (`offline, last seen 17d ago`).
- **All Latitude-hosted services are DOWN with it:** Jellyfin, Immich (photos/ML + its Postgres/Redis), n8n, FreshRSS, RomM, Homepage, Dozzle, Watchtower. Verified none of them moved: ALpha-Server (`.135`) runs **only Frigate** (its `services/` dir has immich/jellyfin/n8n compose configs — NOT running), and the Pi 5 doesn't serve them either.
- **Timing suggests a relation to the ALpha-Server standup (~Aug 20):** likely powered down when the new box came up, but the migration is unfinished (Frigate only). **Action needed:** power the Latitude back on, or migrate Jellyfin/Immich/n8n/FreshRSS/RomM to ALpha-Server and retire it (added as a NETWORK.md "Future Improvements" item).
- Docs corrected from "✅ Online" to **🔴 OFFLINE since 2026-08-20** across HARDWARE.md (summary, section, topology, Power & Environment), NETWORK.md (topology, role/IP tables, Tailscale table), README.md, and hardware/latitude.md. NETWORK.md's stale "Key Services (alphapi5)" table (claimed Jellyfin/RomM/Immich run on the Pi) fixed to the real Pi fleet (*arr, Zigbee/MQTT, RDTClient, Portainer, Uptime Kuma).
- **No NEW infra hosts this week:** full ARP/MAC sweep (~27 live hosts) — every host outside the documented inventory is consumer-class (5× Amazon Fire TV/Echo, 2× TP-Link Kasa/Tapo, Apple TV/phone-class, Resideo thermostat, random-MAC mobiles, printers, Eufy HomeBase). ALphaMAIN (`.233`) not on LAN — normal (usually off). `.252` answers ICMP but has no MAC/ARP entry — router alias/phantom, not a host.

### 📡 Monitoring
- **Blind spot #3 found & fixed — "known host vanished" was invisible:** the weekly check only ever flagged *new* IPs, so a documented host dropping off the network (Latitude, ~Aug 20) sailed through the Aug 23 push and the Aug 30 run undetected while docs claimed ✅ Online. `weekly-doc-check.py` now runs a root ARP sweep of `10.0.1.0/24` every week and reports **"Known infra host MISSING from LAN"** for any always-on host (OPNsense, alphapi5, alphamox, ALpha-Server, HA VM, Latitude) not answering ARP. Re-run today correctly flags `10.0.1.176`.
- **OPNsense SSH lease fetch still failing — 3rd consecutive week** (port 22 times out from alphapi5 *and* ALpha-Server; the anti-lockout rule allows 22 on LAN, so the router's SSH daemon is likely just stopped). The Aug 23 fix only made the failure visible — it never restored data. Script now falls back to the ARP sweep on fetch failure and lists every undocumented live host with MAC + vendor (this week: 14, all consumer-class). NETWORK.md maintenance notes updated: use the OPNsense web UI (`https://10.0.1.1`).
- *arr API keys stale (cosmetic): the status script and Uptime Kuma both get 401 from Sonarr/Radarr (the containers themselves are UP) — movie/series counts show `?` until keys are refreshed. Zigbee still 8, Docker still 15, HA ✅.*

---

## 2026-08-23 — ALpha-Server Discovered & Documented, ALphaMAIN IP Moved, Frigate NVR Live

### 🔧 Infrastructure
- **NEW MACHINE: ALpha-Server** (`10.0.1.135`, MAC `d4:5d:64:aa:45:b1` ASUSTek, AMD Ryzen 5 3600 6C/12T, 16 GB RAM, ~256 GB SSD, AMD RX 580) — **Ubuntu 24.04 x86_64 Frigate NVR box**. Set up ~Aug 1-4 2026 (home dir + `alpha-server` SSH alias on alphapi5 date to Aug 2) but **was never documented**: the Aug 9 LAN investigation knew the IP (it's in the weekly check's `KNOWN_HOSTS`) yet it never reached HARDWARE.md/NETWORK.md. Found 2026-08-23 via ARP/MAC scan after the weekly lease fetch failed.
- **New service: Frigate NVR** on ALpha-Server (`ghcr.io/blakeblackshear/frigate:stable`, healthy) — AI object detection on the Eufy camera RTSP streams (`rtsp://10.0.1.100:8554/...`), VAAPI hw accel on the RX 580, 14-day alert retention. First new service host since the Latitude. Tailscale `100.123.100.38`. Hermes + Claude Code installed; `lan-scan/` tooling lives here; `services/` dir also has (not-yet-running) configs for baby-tracker/immich/jellyfin/n8n.
- **ALphaMAIN DHCP IP changed: `10.0.1.141` → `10.0.1.233`** (verified via ARP 2026-08-23 — `30:c5:99:ef:5c:b4` now on `.233`, `.141` empty). `.141` is now free; all Omada-era `.141:8088` references cleaned (network-services.md, mac-mini.md, services-overview.md, topology.svg → ALpha-Server box).
- HARDWARE.md/NETWORK.md/README.md updated: ALpha-Server added (summary, topology, IP tables, Tailscale table); ALphaMAIN IPs corrected everywhere; smart-home.md gains a Frigate section.

### 📡 Monitoring
- **Weekly check blind spot #2 fixed:** this week's report said "NEW infra hosts: none" even though ALpha-Server was on the LAN and ALphaMAIN had moved — the OPNsense lease fetch failed and the script only logged the failure under the consumer-devices row, so the infra row printed a false `none`. The script now reports `UNKNOWN (lease fetch failed)` in the infra row on fetch failure, prompting manual investigation (that's how ALpha-Server was found this week).
- Weekly check `KNOWN_HOSTS` updated: `.141` → `.233` (ALphaMAIN), `.135` retained (now documented).
- Daily connectivity check updated: ALphaMAIN ping target `.141` → `.233`; ALpha-Server added via SSH (`alphaserver@10.0.1.135`).
- Also fixed a stale doc claim: alphapi3 is online at `.158` (HARDWARE.md "Power & Environment" said powered off).

---

## 2026-08-09 — ALphaMAIN Added, VLANs Configured, Monitoring Blind Spot Fixed

### 🔧 Infrastructure
- **NEW MACHINE: ALphaMAIN** (10.0.1.141, ASUSTek OUI `30:C5:99`, MAC `30:c5:99:ef:5c:b4`) — **Joseph's personal gaming PC (Windows)**. First seen on DHCP Aug 9 2026, sitting on the old Omada LXC IP (.141 freed when Omada was removed). Policy: NO agents/services/Hermes installs inside — SSH key access (`id_alphamain` on alphapi5) for connectivity checks + on-request help only.
- **Monitoring blind spot found & documented:** weekly doc cron reported "no new hardware" because the check only counts Zigbee/*arr/Docker — it never scans the LAN. ALphaMAIN was invisible to all monitoring. Fix: LAN host scan added to weekly cron + ALphaMAIN added to daily connectivity check.
- **VLANs now live on OPNsense:** vlan01 Trusted (10.0.10.0/24), vlan02 Services (10.0.20.0/24), vlan03 IoT (10.0.30.0/24), vlan04 Guest (10.0.40.0/24). All four gateways UP. No devices moved yet.
- Pi 3 confirmed back online at **10.0.1.158** (docs said .101/offline)
- EAP 670 confirmed at **10.0.1.157** (docs said DHCP-assigned unknown)
- Omada references cleaned from docs (controller removed everywhere Aug 2026)

### 🏠 Smart Home
- Zigbee verified at **8 paired devices** (1 Aqara WSDCGQ11LM, 2 Third Reality 3RMS16BZ motion, 4 Third Reality 3RCB01057Z bulbs, 1 eWeLink CK-TLSR8656)

### 📡 Network Audit (2026-08-09)
Full DHCP lease table reviewed: 30+ devices on LAN including phones (S21 Ultra, Z-Fold3, S23 Ultra, iPhone, Watch), Fire TV Cube 2022, Fire TV Stick 4K, Echo/Fire TV devices, Kasa smart plug (HS300), Honeywell thermostat (Resideo), Xbox, LG TV (LG Innotek), tablets. Consumer devices — not tracked in repo inventory.

---

## 2026-07-19 — 8th Zigbee Device, Docker Fleet Grows to 15

### 🏠 Smart Home
- **1 new Zigbee device paired** (now 8 total) — device type unknown
- **Home Assistant** continues running stable
- Tuya/Kasa integrations still pending re-add from June rollback

### 🎬 Media Stack
- **Sonarr** still tracking 3 series — no change
- **Radarr** count could not be fetched this week

### 🔧 Infrastructure
- **15 Docker containers** running (was 14) — 1 new service added
- All services healthy

---

## 2026-07-05 — More Zigbee Devices, Media Library Growth

### 🏠 Smart Home
- **3 new Zigbee devices paired** (now 7 total):
  - 2× TRÅDFRI color bulbs (#3 and #4) — hue/sat/brightness
  - 1× Third Reality motion sensor (#2)
- **Home Assistant** continues running fine, no rollback issues this week
- Tuya/Kasa integrations still pending re-add from June rollback

### 🎬 Media Stack
- **Radarr expanded to 5 movies** (was 1):
  - **Michael** (2026) — Michael Jackson biopic, monitored
  - **Hoppers** (2026) — Pixar film, monitored
  - **The Drama** (2026) — new release, monitored
  - **Pulp Fiction** (1994) — added to library (unmonitored)
  - Godzilla Minus One (2023) — still monitoring
- **Sonarr expanded to 3 series** (was 1):
  - **Euphoria (US)** — HBO — S3 monitored, 6/8 eps downloaded (13.2 GB)
  - **Industry** (2020) — HBO — S4 monitored
  - Bleach (2004) — S17 TYBW monitored (existing)
- **All *arr services** healthy and downloading

### 🔧 Infrastructure
- **14 Docker containers** running stable (was previously listed as 25+ in README — corrected)
- All services healthy across the stack

---

## 2026-06-28 — Zigbee Network Live & *Arr Pipeline Fix

### 🏠 Smart Home
- **MQTT connected** to HA via UI (10.0.1.100:1883, no auth) — wired up successfully
- **4 Zigbee devices paired:**
  - Aqara temp/humidity sensor
  - Third Reality motion sensor
  - 2× TRÅDFRI color bulbs (hue/sat/brightness)
- **Permit join** enabled/disabled to add bulbs
- **Tuya/Kasa integrations** lost in HA snapshot rollback (need re-add)
- **Snapshot incident:** HA VM rolled back to `pre-ha-setup` after config.yaml MQTT modification caused boot loop. Lesson: always configure MQTT via HA UI in 2026.x.

### 🎬 Media Stack
- **RDTClient pipeline fixed:**
  - Root cause: `AutoImport=False` — RDTClient never pulled files from Real-Debrid
  - Switched to **Torrent Blackhole** watch folder approach (more reliable than qBittorrent API)
  - Categories mapped: `tv-sonarr` → `/downloads/tv-sonarr/`, `radarr` → `/downloads/radarr/`
  - Download limit bumped to 8
- **Godzilla Minus One** added to Radarr (HD-1080p, searching)
- **Bleach TYBW S17** added to Sonarr (monitoring, old seasons unmonitored)
- **8 indexers** synced via Prowlarr to both Sonarr and Radarr

### 🔧 Infrastructure
- **GitHub SSH key** added for agent push access
- **Weekly documentation cron** configured (Sundays)

---

## 2026-06-21 — Tailscale Routing Fix & Alexa Setup

- Tailscale `--accept-routes=false` documented after routing fix
- Alexa Media Player v5.15.4 custom components installed in HA
- Goodnight House automation documented with specific entities
- WireGuard tunnel status confirmed working but superseded by Tailscale

---

## Earlier

See the repo's commit history for earlier changes. Going forward, significant updates are logged here weekly.
