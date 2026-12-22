# Architecture Guide — WebRTC Multi-Camera VMS Gateway (Home Lab / Demo)

> **Sanitized Demo Notice:** All IP addresses in this document use RFC 5737 documentation space (`192.0.2.0/24`).

![Architecture Blueprint](assets/architecture.png)

---

## 1. System Topology

```mermaid
flowchart LR
    USER["Browser Client (LAN / Reverse Proxy)"] -->|"HTTP/HTTPS :80/:443"| NGINX["Nginx Reverse Proxy & Static UI"]
    NGINX -->|"/var/www/html"| UI["Multi-View VMS UI (4x4 Grid, Pagination, Auto-Retry)"]
    NGINX -->|"Auth & Stream Proxy (127.0.0.1:1985)"| AUTH["cctv-auth.service (Python + RBAC)"]
    AUTH -->|"Authorized Stream Request (127.0.0.1:1984/:8555)"| GO2RTC["go2rtc.service (WebRTC / RTSP Engine)"]
    GO2RTC -->|"RTSP Pull (192.0.2.100-120:554)"| CAMS["Demo IP Cameras / NVR"]
```

---

## 2. Container & Host Sizing

| Attribute | Value (Demo Baseline) |
| :--- | :--- |
| **Virtualization** | Proxmox VE Unprivileged LXC (`nesting=1`, `onboot=1`) |
| **OS** | Debian GNU/Linux 12 (`bookworm`) |
| **Compute** | `2 vCPU` cores, `1.0 GiB` RAM, `512 MiB` Swap |
| **Storage** | `16 GiB` rootfs (`~750 MiB` actual footprint) |
| **Network** | `192.0.2.18/24`, Gateway `192.0.2.1` |

---

## 3. Internal Services & Security Controls

1. **`nginx.service` (`0.0.0.0:80`):**
   - Serves static UI files (`index.html`, `live_multi_view.html`, `login.html`, `accounts.html`, `vms-player.js`, `vms-auth.js`, `vms-i18n.js`).
   - Terminates client connections so internal Python and `go2rtc` ports are never directly reachable from the LAN.
2. **`cctv-auth.service` (`127.0.0.1:1985`):**
   - Runs as dedicated user `cctv-auth` inside a restricted systemd sandbox (`NoNewPrivileges=true`, `ProtectSystem=strict`, `ProtectHome=true`, `PrivateTmp=true`, `UMask=0077`).
   - Enforces per-role camera visibility using `auth-camera-map.json` and hashed credentials stored outside the web root (`/etc/cctv-vms`).
3. **`go2rtc.service` (`127.0.0.1:1984, 8554, 8555`):**
   - Reads `go2rtc.yaml` (`chmod 600`) to ingest RTSP main/sub-streams and negotiate WebRTC sessions with minimal CPU overhead (pass-through H.264 without transcoding).

---

## 4. Backup & Recovery Pattern

- **Daily Snapshot Backup:** Container `rootfs` (including `/opt/vms-gateway/` and `/etc/cctv-vms/`) is backed up daily via Proxmox Backup Server (PBS) using an append-only `DatastoreBackup` API token.
- **Configuration Recovery:** Restoring `go2rtc.yaml`, `auth-camera-map.json`, and `/etc/cctv-vms/` brings the full gateway back online in under 5 minutes.
