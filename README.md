# searxng-docker-deploy

一個用來協助 Agent 透過 Docker 在本地部署與驗證 SearXNG 的 Skill。

## 這個 Skill 會做什麼

- 從官方 `searxng-docker` 專案開始初始化部署
- 生成 `secret_key` 並完成基本環境設定
- 啟用 SearXNG 的 JSON API 供程式或 Agent 呼叫
- 提供 Docker 啟動、CLI 測試與常見問題排查流程

## 適用情境

當你想要：

- 在本機快速自架 SearXNG
- 讓 Agent 或程式能透過 `format=json` 呼叫搜尋
- 用 Docker Compose 管理 SearXNG、Caddy 與快取服務

## 主要檔案

- `SKILL.md`：Skill 的完整操作說明
- `LICENSE.txt`：授權條款

## 使用方式

把這個資料夾放進你的 skills 目錄後，讓 Agent 在需要部署本地 SearXNG 或設定 JSON API 時載入此 Skill 即可。
