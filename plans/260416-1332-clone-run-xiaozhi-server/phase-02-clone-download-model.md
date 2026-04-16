# Phase 2: Clone Repo & Download Model

**Priority:** Critical | **Status:** pending | **Effort:** 10 min

## Steps

1. Clone into CWD:
   ```bash
   cd D:/o_E/Desktop/techla-project/techla-ota-server
   git clone https://github.com/xinnan-tech/xiaozhi-esp32-server.git .
   ```

2. Create model directory:
   ```bash
   mkdir -p main/xiaozhi-server/models/SenseVoiceSmall
   ```

3. Download SenseVoiceSmall `model.pt`:
   - Alibaba ModelScope: https://modelscope.cn/models/iic/SenseVoiceSmall
   - Place file at: `main/xiaozhi-server/models/SenseVoiceSmall/model.pt`

4. Download docker-compose and config:
   ```bash
   cd main/xiaozhi-server
   # config already in repo, just copy to data/
   mkdir -p data
   cp config_from_api.yaml data/.config.yaml
   ```

## Success Criteria

- Repo cloned with all files
- `model.pt` exists in `models/SenseVoiceSmall/`
- `data/.config.yaml` created from template
