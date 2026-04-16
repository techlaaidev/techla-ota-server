# Phase 4: Server Configuration

**Priority:** High | **Status:** pending | **Effort:** 10 min

## Steps

1. **Register admin:**
   - Open `http://localhost:8002` in browser
   - Register first user → becomes super admin

2. **Get server secret:**
   - Login → "参数管理" (Parameter Management)
   - Copy `server.secret` value

3. **Update config:**
   - Edit `main/xiaozhi-server/data/.config.yaml`:
     ```yaml
     manager-api:
       url: http://xiaozhi-esp32-server-web:8002/xiaozhi
       secret: <paste-server-secret>
     ```
   - Restart Python server:
     ```bash
     docker restart xiaozhi-esp32-server
     ```

4. **Set endpoints (use your LAN IP, not localhost):**
   - Find LAN IP: `ipconfig | grep IPv4`
   - In admin panel → "参数管理":
     - `server.websocket` = `ws://<LAN-IP>:8000/xiaozhi/v1/`
     - `server.ota` = `http://<LAN-IP>:8002/xiaozhi/ota/`

5. **Configure LLM:**
   - "模型配置" → "大语言模型"
   - Pick provider, enter API key, save

## Success Criteria

- Admin login works
- Python server logs show no secret errors after restart
- OTA/WebSocket endpoints set with LAN IP
