# TechLa OTA Server

Self-hosted [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) deployment for Vietnamese AI voice assistant on ESP32 devices.

## Overview

Fork of xinnan-tech/xiaozhi-esp32-server customized for Vietnamese language support. Runs 4 Docker containers: Python WebSocket server, Java+Vue admin panel, MySQL, and Redis.

### Vietnamese Language Stack

| Component | Provider | Model/Voice |
|-----------|----------|-------------|
| **ASR** (Speech-to-Text) | Groq Whisper | `whisper-large-v3-turbo` (free tier) |
| **TTS** (Text-to-Speech) | EdgeTTS | `vi-VN-HoaiMyNeural` (Vietnamese female) |
| **LLM** (Chat) | OpenAI | `gpt-4o-mini` |

### Endpoints

| Service | URL |
|---------|-----|
| WebSocket (ESP32) | `ws://192.168.1.236:8000/xiaozhi/v1/` |
| Admin Panel | `http://192.168.1.236:8002` |
| OTA | `http://192.168.1.236:8002/xiaozhi/ota/` |
| Vision API | `http://192.168.1.236:8003/mcp/vision/explain` |

## Quick Start

### Prerequisites

- Docker Desktop installed
- ESP32 device with Xiaozhi firmware (board: `trolyao`, firmware v2.1.1)
- API keys: OpenAI, Groq (free at [console.groq.com](https://console.groq.com))

### 1. Clone & Download Model

```bash
git clone https://github.com/techlaaidev/techla-ota-server.git
cd techla-ota-server/main/xiaozhi-server

# Download SenseVoiceSmall model (~800MB, required for server startup)
mkdir -p models/SenseVoiceSmall
# Download model.pt from https://huggingface.co/FunAudioLLM/SenseVoiceSmall
```

### 2. Configure

Edit `data/.config.yaml`:

```yaml
server:
  ip: 0.0.0.0
  port: 8000
  http_port: 8003
  vision_explain: http://<YOUR_LAN_IP>:8003/mcp/vision/explain
manager-api:
  url: http://xiaozhi-esp32-server-web:8002/xiaozhi
  secret: <SERVER_SECRET>  # Get from admin panel > Parameter Management > server.secret
prompt_template: agent-base-prompt.txt
```

### 3. Start Services

```bash
docker compose -f docker-compose_all.yml up -d
```

### 4. Post-Setup (Admin Panel)

1. Open `http://<YOUR_LAN_IP>:8002`, register admin account
2. Copy `server.secret` from Parameter Management into `data/.config.yaml`
3. Restart Python server: `docker restart xiaozhi-esp32-server`
4. Configure Vietnamese in database (see [Vietnamese Setup](#vietnamese-setup))

## Vietnamese Setup

After Docker is running, configure Vietnamese via MySQL:

```bash
# Connect to MySQL
docker exec -it xiaozhi-esp32-server-db mysql -uroot -p123456 xiaozhi_esp32_server

# 1. Set server endpoints
UPDATE sys_params SET param_value='ws://<YOUR_LAN_IP>:8000/xiaozhi/v1/' WHERE param_key='server.websocket';
UPDATE sys_params SET param_value='http://<YOUR_LAN_IP>:8002/xiaozhi/ota/' WHERE param_key='server.ota';

# 2. Configure Groq Whisper ASR
UPDATE ai_model_config SET config_json='{"type":"openai","api_key":"<GROQ_API_KEY>","base_url":"https://api.groq.com/openai/v1/audio/transcriptions","model_name":"whisper-large-v3-turbo","output_dir":"tmp/"}' WHERE id='ASR_GroqASR';

# 3. Configure EdgeTTS Vietnamese voice
UPDATE ai_model_config SET config_json='{"type":"edge","voice":"vi-VN-HoaiMyNeural","output_dir":"tmp/","language":"vi-VN"}' WHERE id='TTS_EdgeTTS';
UPDATE ai_tts_voice SET tts_voice='vi-VN-HoaiMyNeural', name='EdgeTTS-Vietnamese', languages='Vietnamese' WHERE id='TTS_EdgeTTS0001';

# 4. Configure agent for Vietnamese
UPDATE ai_agent SET asr_model_id='ASR_GroqASR', lang_code='vi', language='Vietnamese',
  system_prompt='Ban la Techly, tro ly AI thong minh cua toi. Luon tra loi bang tieng Viet.'
  WHERE agent_name='<YOUR_AGENT_NAME>';
```

**IMPORTANT: Flush Redis after any MySQL config changes!**

```bash
docker exec xiaozhi-esp32-server-redis redis-cli FLUSHALL
docker restart xiaozhi-esp32-server-web xiaozhi-esp32-server
```

The Java backend caches agent config in Redis. Without flushing, your MySQL changes won't take effect.

## Architecture

```
ESP32 Device ──WebSocket──> Python Server (port 8000)
                               ├── ASR: Groq Whisper API
                               ├── LLM: OpenAI GPT-4o-mini
                               ├── TTS: EdgeTTS (Microsoft)
                               └── Config ──HTTP──> Java Backend (port 8002)
                                                      ├── MySQL (agents, models, devices)
                                                      ├── Redis (config cache)
                                                      └── Vue.js Admin Panel
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Config changes not taking effect | `docker exec xiaozhi-esp32-server-redis redis-cli FLUSHALL` then restart services |
| "Invalid server key" on startup | Normal — Java backend not ready yet. Server retries automatically. |
| ASR recognizes Vietnamese as English | You're using FunASR/SenseVoiceSmall (no Vietnamese). Switch to Groq Whisper. |
| TTS voice sounds Chinese | Check `ai_tts_voice` table — `tts_voice` column must be `vi-VN-HoaiMyNeural`, then flush Redis. |
| Docker disk space on C: | Move Docker data: Settings > Resources > Disk image location > D: drive. Run `wsl --shutdown` first. |

## Upstream

Based on [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) (MIT License).

Upstream remote preserved as `upstream` for pulling updates:
```bash
git fetch upstream
git merge upstream/main
```

## License

MIT — see [LICENSE](LICENSE)
