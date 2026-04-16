# Phase 5: Verify & Connect ESP32

**Priority:** High | **Status:** pending | **Effort:** 10 min

## Steps

1. **Test OTA endpoint:**
   ```bash
   curl http://localhost:8002/xiaozhi/ota/
   ```
   Should return JSON (not 404/500)

2. **Test WebSocket:**
   - Open `main/xiaozhi-server/test/test_page.html` in browser
   - Or: `npx wscat -c ws://localhost:8000/xiaozhi/v1/`

3. **Open Windows Firewall:**
   ```powershell
   # Run PowerShell as Admin
   New-NetFirewallRule -DisplayName "Xiaozhi OTA" -Direction Inbound -LocalPort 8000,8002 -Protocol TCP -Action Allow
   ```

4. **Update ESP32 config:**
   - OTA URL → `http://<LAN-IP>:8002/xiaozhi/ota/`
   - WebSocket URL → `ws://<LAN-IP>:8000/xiaozhi/v1/`
   - ESP32 and PC must be on same WiFi/LAN

5. **Verify connection:**
   - ESP32 should appear in admin panel device list
   - Check serial monitor for connection logs

## Risks

| Risk | Mitigation |
|------|------------|
| ESP32 firmware v1 | Must flash v2 via USB (v1→v2 OTA impossible) |
| Firewall blocks | Open ports 8000, 8002 |
| Different subnet | Ensure same LAN/WiFi |

## Success Criteria

- OTA endpoint returns valid JSON
- WebSocket accepts connections
- ESP32 visible in admin panel
