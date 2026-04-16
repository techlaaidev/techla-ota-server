# Research Report: Xiaozhi ESP32 Server for Self-Hosted OTA

**Date:** 2026-04-16
**Goal:** Find & understand Xiaozhi server on GitHub to self-build a local OTA server for ESP32

---

## Executive Summary

The **xiaozhi-esp32** ecosystem has a well-maintained official server: [`xinnan-tech/xiaozhi-esp32-server`](https://github.com/xinnan-tech/xiaozhi-esp32-server). Built with Python + Java + Vue, it provides OTA endpoint (`/xiaozhi/ota/`) and WebSocket endpoint (`/xiaozhi/v1/`) for ESP32 device communication. Supports Docker and source code deployment. Alternative implementations exist in Java and Go.

For your use case (local OTA server for pre-configured ESP32), the official Python server is the fastest path. Docker deployment takes ~15 minutes.

---

## Key Findings

### 1. Repository Landscape

| Repo | Lang | Stars | Notes |
|------|------|-------|-------|
| [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) | Python/Java/Vue | Main | **Official server** — most maintained |
| [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) | C/C++ | Main | ESP32 firmware (MCP-based chatbot) |
| [joey-zhou/xiaozhi-esp32-server-java](https://github.com/joey-zhou/xiaozhi-esp32-server-java) | Java | Alt | Enterprise Java version |
| [AnimeAIChat/xiaozhi-server-go](https://github.com/AnimeAIChat/xiaozhi-server-go) | Go | Alt | High-concurrency Go version |
| [haitaollc/xiaozhi-esp32-server](https://github.com/haitaollc/xiaozhi-esp32-server) | — | Fork | Community fork |

### 2. Architecture Overview

```
ESP32 Device
    │
    ├──► OTA endpoint:  http://<host>:8002/xiaozhi/ota/
    │    (firmware check & download)
    │
    └──► WebSocket:     ws://<host>:8000/xiaozhi/v1/
         (real-time communication, voice, chat)

Server Stack:
    ├── Python app (app.py) — core logic, WebSocket server (port 8000)
    ├── Java backend — management API + web console (port 8002)
    ├── Vue frontend — admin dashboard
    ├── MySQL — persistent storage
    ├── Redis — caching
    └── SenseVoiceSmall model — speech recognition
```

### 3. Critical Endpoints

| Endpoint | Port | Protocol | Purpose |
|----------|------|----------|---------|
| `/xiaozhi/ota/` | 8002 | HTTP | OTA firmware check & update |
| `/xiaozhi/v1/` | 8000 | WebSocket | Device ↔ server real-time comm |
| Control Panel | 8002 | HTTP | Admin web UI |
| MySQL | 3306 | TCP | Database |
| Redis | 6379 | TCP | Cache |

### 4. Deployment Options

#### Option A: Docker (Recommended for quick start)

**Requirements:** Docker installed, x86 architecture (arm64 needs manual build)

```bash
# 1. Create directory structure
mkdir -p xiaozhi-server/data xiaozhi-server/models/SenseVoiceSmall

# 2. Download compose and config
cd xiaozhi-server
wget https://raw.githubusercontent.com/xinnan-tech/xiaozhi-esp32-server/refs/heads/main/main/xiaozhi-server/docker-compose_all.yml
wget https://raw.githubusercontent.com/xinnan-tech/xiaozhi-esp32-server/refs/heads/main/main/xiaozhi-server/config_from_api.yaml

# 3. Rename config
mv config_from_api.yaml data/.config.yaml

# 4. Download SenseVoiceSmall model.pt → models/SenseVoiceSmall/

# 5. Launch
docker compose -f docker-compose_all.yml up -d

# 6. Check logs
docker logs -f xiaozhi-esp32-server-web
```

**Ubuntu one-liner:**
```bash
sudo bash -c "$(wget -qO- https://ghfast.top/https://raw.githubusercontent.com/xinnan-tech/xiaozhi-esp32-server/main/docker-setup.sh)"
```

#### Option B: Source Code (More control)

**Requirements:**
- Python 3.10 + conda
- JDK 21 + Maven
- Node.js
- MySQL + Redis
- ffmpeg + libopus

```bash
# Python env
conda create -n xiaozhi-esp32-server python=3.10 -y
conda activate xiaozhi-esp32-server
conda install libopus ffmpeg -y

# Install deps
cd main/xiaozhi-server
pip install -r requirements.txt

# Start
python app.py
```

### 5. Post-Deployment Configuration

1. Access `http://localhost:8002` → register first user (becomes super admin)
2. Go to "参数管理" (Parameter Management)
3. Copy `server.secret` → paste into `data/.config.yaml`:
   ```yaml
   manager-api:
     url: http://xiaozhi-esp32-server-web:8002/xiaozhi  # Docker
     # url: http://127.0.0.1:8002/xiaozhi              # Source
     secret: <paste-server-secret-here>
   ```
4. Restart server: `docker restart xiaozhi-esp32-server`
5. Set `server.websocket` = `ws://<your-ip>:8000/xiaozhi/v1/`
6. Set `server.ota` = `http://<your-ip>:8002/xiaozhi/ota/`
7. Configure LLM API key in "模型配置" → "大语言模型"

### 6. ESP32 Side Configuration

On your ESP32 device, point OTA URL to your local server:
- **OTA URL:** `http://<your-local-ip>:8002/xiaozhi/ota/`
- **WebSocket URL:** `ws://<your-local-ip>:8000/xiaozhi/v1/`
- Firmware version must be **>= 1.6.1** for v2 compatibility
- **Warning:** v2 is incompatible with v1 partition table — cannot OTA from v1 to v2

---

## Recommendation for Your Use Case

Since you already configured ESP32 and want local OTA:

1. **Use Docker deployment** of `xinnan-tech/xiaozhi-esp32-server` — fastest path
2. Your ESP32 connects to `http://<your-pc-ip>:8002/xiaozhi/ota/` for OTA
3. Ensure ESP32 and PC on same LAN
4. After server is running, update ESP32 firmware config to point to your local IP

---

## Sources

- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) — Official server repo
- [README (English)](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/README_en.md)
- [Deployment Guide](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment_all.md)
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) — ESP32 firmware repo
- [joey-zhou/xiaozhi-esp32-server-java](https://github.com/joey-zhou/xiaozhi-esp32-server-java) — Java alternative
- [AnimeAIChat/xiaozhi-server-go](https://github.com/AnimeAIChat/xiaozhi-server-go) — Go alternative
- [DEV.to Deep Dive](https://dev.to/numbpill3d/building-the-brain-behind-your-esp32-a-deep-dive-into-xiaozhi-esp32-server-53lg)

---

## Unresolved Questions

1. Which SenseVoiceSmall model download mirror works best from Vietnam? (Alibaba ModelScope vs Baidu NetDisk)
2. Does your ESP32 firmware run v1 or v2? (v2 required for latest server)
3. Do you need full AI chatbot features or just OTA update serving?
