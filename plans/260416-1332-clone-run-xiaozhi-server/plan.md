---
status: active
created: 2026-04-16
blockedBy: []
blocks: []
---

# Plan: Clone & Run Xiaozhi ESP32 Server (Docker)

## Overview

Deploy `xinnan-tech/xiaozhi-esp32-server` locally via Docker Compose. Full features: OTA + AI chatbot + voice + admin panel for ESP32 communication.

## Phases

| # | Phase | Status | Effort |
|---|-------|--------|--------|
| 1 | Install Docker Desktop | pending | 5 min |
| 2 | Clone Repo & Download Model | pending | 10 min |
| 3 | Docker Compose Up | pending | 10 min |
| 4 | Server Configuration | pending | 10 min |
| 5 | Verify & Connect ESP32 | pending | 10 min |

**Total:** ~45 min

## Key Dependencies

- Research: `plans/reports/research-260416-1332-xiaozhi-esp32-server-ota.md`
- Repo: `https://github.com/xinnan-tech/xiaozhi-esp32-server`
- ESP32 firmware version: TBD

## Architecture

```
[ESP32] ──OTA──► http://<local-ip>:8002/xiaozhi/ota/
        ──WS───► ws://<local-ip>:8000/xiaozhi/v1/

Docker Compose (all-in-one):
  ┌─────────────────────────────────────────┐
  │ xiaozhi-esp32-server     (port 8000)    │ Python — WebSocket + core
  │ xiaozhi-esp32-server-web (port 8002)    │ Java + Vue — Admin + OTA
  │ xiaozhi-esp32-server-db  (port 3306)    │ MySQL
  │ xiaozhi-esp32-server-redis (port 6379)  │ Redis
  └─────────────────────────────────────────┘
```
