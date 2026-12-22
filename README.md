# WebRTC Multi-Camera VMS Gateway (`webrtc-cctv-vms-gateway`)

Public-safe **Home Lab / Demo** portfolio repository demonstrating a lightweight, role-based **WebRTC Live VMS Streaming Gateway** built with **go2rtc**, a **Python Auth & Access Control Service**, and **Nginx** running inside a **2 vCPU / 1 GiB RAM Debian LXC container**.

> **Sanitization Notice:** This repository is an independent Home Lab / Demo reference. All real camera IPs, credentials, organizational names, and internal domains are excluded and replaced with RFC 5737 documentation addresses (`192.0.2.0/24`) and sample RTSP streams.

![WebRTC VMS Gateway Architecture Blueprint](docs/assets/architecture.png)

---

## Overview

Traditional NVR/CCTV web portals often rely on legacy browser plugins or expose raw RTSP credentials to client devices. This architecture solves both problems by placing a **zero-exposure local streaming pipeline** behind an authenticated web gateway:

- **Low-Latency WebRTC Playback:** Converts RTSP/H.264 camera feeds to WebRTC (`go2rtc`) with MSE/HLS fallback.
- **Zero-Exposure Backend Ports:** Both `go2rtc` (`1984`, `8554`, `8555`) and `cctv-auth` (`1985`) bind strictly to `127.0.0.1` — only Nginx (`80/443`) faces the LAN.
- **Role-Based Camera Access Control (RBAC):** Users only see and stream cameras mapped to their assigned zone/role (`auth-camera-map.json`).
- **Lightweight Footprint:** Capable of serving **80+ camera streams** in a **16-tile (4×4) paginated multi-view UI** on **2 vCPU / 1.0 GiB RAM**.

---

## Architecture Highlights

| Layer | Component | Binding | Responsibility |
| :--- | :--- | :--- | :--- |
| **Frontend & Proxy** | `nginx.service` | `0.0.0.0:80` | Serves static HTML/JS VMS UI (`live_multi_view.html`, `login.html`, `accounts.html`) and proxies auth/stream requests |
| **Access Control** | `cctv-auth.service` (Python) | `127.0.0.1:1985` | Session validation, role-based camera filtering (`auth-camera-map.json`), hardened systemd unit |
| **Streaming Engine** | `go2rtc.service` | `127.0.0.1:1984, 8554, 8555` | RTSP ingestion, WebRTC negotiation, MSE/RTSP relay |
| **Runtime Host** | Proxmox LXC (Debian 12) | `192.0.2.18/24` (Demo) | Unprivileged container (`2 vCPU`, `1.0 GiB RAM`, `16 GiB Disk`) with daily PBS incremental backup |

---

## Key Engineering & Security Patterns

1. **Systemd Service Hardening (`cctv-auth.service`):**
   - Runs under a dedicated unprivileged service user (`cctv-auth`) with `NoNewPrivileges=true`, `PrivateTmp=true`, `ProtectSystem=strict`, `ProtectHome=true`, and `UMask=0077`.
2. **Loopback-Only Stream Isolation:**
   - Camera RTSP credentials never leave `go2rtc.yaml` (`0600` permissions) and are never sent to the browser.
3. **Resilient Multi-View UI:**
   - Supports zone filtering, search, 4×4 / 3×3 / 2×2 grid layouts, pagination, and automatic 30-second stream retry on camera disconnect.

---

## Repository Structure

```text
.
├── docs/
│   ├── architecture.md               # Detailed component, port, and systemd design
│   └── assets/
│       ├── architecture.html         # Self-contained blueprint source
│       └── architecture.png          # High-resolution architecture diagram
├── examples/
│   ├── auth-camera-map.example.json  # Sanitized RBAC zone/camera mapping
│   ├── cctv-auth.service             # Hardened systemd unit for auth gateway
│   ├── go2rtc.example.yaml           # Sanitized RTSP/WebRTC stream config (RFC 5737)
│   └── go2rtc.service                # systemd unit for go2rtc engine
├── LICENSE
└── README.md
```

---

## Quick Demo Setup (Sanitized)

1. Copy `examples/go2rtc.example.yaml` to `go2rtc.yaml` and point streams to your local test RTSP source (e.g., `mediamtx` or test camera on `192.0.2.x`).
2. Copy `examples/auth-camera-map.example.json` to `auth-camera-map.json` and define your demo zones/roles.
3. Install the systemd units in `examples/*.service` (`ProtectSystem=strict` enabled for `cctv-auth`) and configure Nginx to serve the static UI while proxying authenticated stream API calls to `127.0.0.1:1985`.
