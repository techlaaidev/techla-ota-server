# Phase 1: Install Docker Desktop

**Priority:** Critical | **Status:** pending | **Effort:** 5 min

## Steps

1. Install Docker Desktop via winget:
   ```bash
   winget install Docker.DockerDesktop
   ```
2. Restart PC if prompted
3. Launch Docker Desktop, wait for engine to start
4. Verify:
   ```bash
   docker --version
   docker compose version
   ```

## Success Criteria

- `docker --version` returns valid version
- `docker compose version` returns valid version
- Docker engine running (whale icon in system tray)
