# Phase 3: Docker Compose Up

**Priority:** Critical | **Status:** pending | **Effort:** 10 min

## Steps

1. Navigate to server directory:
   ```bash
   cd D:/o_E/Desktop/techla-project/techla-ota-server/main/xiaozhi-server
   ```

2. Start all containers:
   ```bash
   docker compose -f docker-compose_all.yml up -d
   ```
   This starts 4 containers:
   - `xiaozhi-esp32-server` — Python server (port 8000)
   - `xiaozhi-esp32-server-web` — Java backend + Vue frontend (port 8002)
   - `xiaozhi-esp32-server-db` — MySQL (port 3306)
   - `xiaozhi-esp32-server-redis` — Redis (port 6379)

3. Monitor startup:
   ```bash
   docker logs -f xiaozhi-esp32-server-web
   ```
   Wait for "Admin Application" startup log and Swagger UI URL.

4. Verify all running:
   ```bash
   docker ps
   ```

## Troubleshooting

- If port conflict: check `netstat -ano | findstr :8000` and kill conflicting process
- If image pull fails: check Docker Desktop internet/proxy settings
- If container restarts: check `docker logs <container-name>` for errors

## Success Criteria

- `docker ps` shows 4 running containers
- No restart loops in logs
- Port 8002 accessible: `curl http://localhost:8002`
