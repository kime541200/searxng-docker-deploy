---
name: searxng-docker-deploy
description: "用於透過 Docker 在本地自架 SearXNG 隱私搜尋引擎的技能。涵蓋從官方 Repo 下載、Secret Key 生成、環境變數設定、啟用 JSON API 以及 CLI/瀏覽器測試的完整流程。"
license: MIT. LICENSE.txt has complete terms
---

# SearXNG Docker 部署與配置指引

## 1. 專案初始化

從官方 GitHub 倉庫下載專案模板：

```bash
git clone https://github.com/searxng/searxng-docker.git
cd searxng-docker
```

## 2. 預先設定 (Pre-configuration)

### 生成 Secret Key
SearXNG 需要一個隨機的 Secret Key 用於 Session 加密。

```bash
# 生成 32 字節的隨機十六進制字串並更新 settings.yml
# 在 macOS 上使用 sed -i ''
sed -i '' "s/ultrasecretkey/$(openssl rand -hex 32)/g" searxng/settings.yml
```

### 設定環境變數
建立 `.env` 檔案並設定主機名與 Email（用於 Let's Encrypt，若僅本地測試可隨意填寫）。

```bash
# 建立 .env 檔案
cat <<EOF > .env
SEARXNG_HOSTNAME=localhost
LETSENCRYPT_EMAIL=your-email@example.com
EOF
```

## 3. 核心配置編輯 (`searxng/settings.yml`)

為了讓 Agent 或程式能呼叫搜尋介面，必須啟用 JSON 格式輸出。

| 項目 | 設定建議 |
|------|----------|
| 啟用格式 | 加入 `json` 到 `server.formats` |
| 安全性 | 確保 `server.secret_key` 已更新 |
| 引擎優化 | 視需求開啟或關閉特定搜尋引擎 |

**啟用 JSON API 範例：**
```yaml
server:
  formats:
    - html
    - json  # 必須加入此行
```

## 4. 啟動服務

使用 Docker Compose 啟動所有容器（包含 SearXNG, Valkey/Redis, Caddy）。

```bash
docker-compose up -d
```

## 5. 測試與驗證

### 瀏覽器測試
開啟瀏覽器訪問： `http://localhost:8080` (Internal) 或 `https://localhost` (Caddy Proxy)。

### CLI 測試 (JSON API)
驗證程式化存取是否正常：

```bash
# 測試關鍵字 "hello world"
curl -s "http://localhost:8080/search?q=hello+world&format=json" | jq .
```

### 檢查引擎狀態
若遇到 `403` 或引擎 block，可檢查日誌：
```bash
docker-compose logs -f searxng
```

## 6. 常見問題與解決 (Troubleshooting)

- **Google 403**: Google 引擎常有反爬蟲機制，若持續失敗，建議更換 IP 或使用其他引擎（如 Ahmia, Bing, DuckDuckGo）。
- **Caddy TLS 警告**: 在 `localhost` 測試時，Caddy 會生成自簽憑證，瀏覽器會提示不安全，直接忽略即可。
- **秘鑰不匹配**: 確保 `.env` 中的 `SEARXNG_HOSTNAME` 與 `settings.yml` 中的配置一致。

## 7. 自定義 IP 與 Port (Custom IP & Port)

### 1. 修改外部存取 Port (Caddy Proxy)    
若想變更外部存取的 Port (例如從 80 改為 8888)：
- **檔案**: `.env`                        
- **操作**: 修改 `SEARXNG_HOSTNAME=localhost:8888`
                                          
### 2. 修改直連 Port 或 綁定 IP (SearXNG Direct)  
若想變更 SearXNG 容器對外映射的 Port 或限制存取來源：
- **檔案**: `docker-compose.yaml`
- **操作**: 編輯 `searxng` 服務下的 `ports`
  ```yaml
  ports:
    - "127.0.0.1:9090:8080"  # 僅限本機，Port 9090
    - "0.0.0.0:9090:8080"    # 允許所有介面，Port 9090
  ```

### 3. 套用變更
修改完任何設定後，必須重新啟動容器：
```bash
docker-compose up -d --force-recreate
```

---

## 依賴工具
- **Docker & Docker Compose**: 容器化運行環境。
- **OpenSSL**: 用於生成隨機密鑰。
- **curl & jq**: 用於 CLI 測試與 JSON 解析。
