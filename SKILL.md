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

為了讓 Agent 或程式能呼叫搜尋介面，必須啟用 JSON 格式輸出。**注意：必須在兩個地方同時啟用。**

| 項目 | 設定建議 |
|------|----------|
| 啟用格式 | **必須**在 `server.formats` 與 `search.formats` 同時加入 `json` |
| 安全性 | **必須**修改 `server.secret_key`，否則容器會崩潰 |
| 監聽位址 | 容器內維持 `bind_address: "0.0.0.0"` 與 `port: 8080` |

**正確的 JSON API 配置範例：**
```yaml
server:
  secret_key: "這裡填入隨機生成的密鑰" # 不可使用預設值
  formats:
    - html
    - json # 第一處：伺服器層級支援

search:
  formats:
    - html
    - json # 第二處：搜尋介面層級支援 (若漏掉此處會導致 403 Forbidden)
```

## 4. 啟動服務

使用 Docker Compose 啟動所有容器。在 macOS 上若遇到網路問題，建議直接使用 `docker-compose.yaml` 的埠映射規避 `host` 模式限制。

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

- **JSON API 傳回 403 Forbidden**: 這是最常見的問題。請檢查 `settings.yml`，確保 `search.formats` 之下也有加入 `json`。
- **容器啟動後立刻退出 (Exited)**: 檢查日誌 `docker logs searxng`。若看到 `server.secret_key is not changed`，代表你必須修改密鑰，不能使用預設的 `ultrasecretkey`。
- **macOS 連線失敗 (Connection Refused)**: macOS 的 Docker Desktop 不完全支援 `network_mode: host`。建議在 `docker-compose.yaml` 中將 `searxng` 的 `ports` 修改為直連模式（例如 `"127.0.0.1:5566:8080"`）來規避此問題。
- **Google 403**: Google 引擎常有反爬蟲機制，若持續失敗，建議更換 IP 或使用其他引擎（如 Ahmia, Bing, DuckDuckGo）。
- **Caddy TLS 錯誤**: 若使用 IP (如 `127.0.0.1`) 作為 `SEARXNG_HOSTNAME`，Caddy 會因無法申請證書而報錯。請在 `.env` 中使用 `http://127.0.0.1` 或是手動修改 `Caddyfile` 註解掉 `tls`。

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

## 8. 配置範例

完整的配置範例請參考 [此目錄](./references/searxng-docker/)。

## 依賴工具
- **Docker & Docker Compose**: 容器化運行環境。
- **OpenSSL**: 用於生成隨機密鑰。
- **curl & jq**: 用於 CLI 測試與 JSON 解析。
