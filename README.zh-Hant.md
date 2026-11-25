# VRCX-0 Web

[English](README.md) | [Français](README.fr-FR.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja-JP.md) | [한국어](README.ko-KR.md)

**基於原版 [VRCX-0](https://github.com/Map1en/VRCX-0)、由 ChatGPT 驅動開發的 Docker 網頁版本。**

在 Linux 伺服器上執行 VRCX-0，即可用瀏覽器查看好友動態、瀏覽社交紀錄及管理收藏。關閉瀏覽器後，伺服器仍會持續記錄。適合單人使用，多個瀏覽器共用同一個 VRChat 帳號與資料。本機遊戲日誌及 VR 浮層需要桌面版。

## 使用 Docker Compose 快速部署

準備一台已安裝 Docker 與 Compose 外掛的 amd64（Intel/AMD x86-64）Linux 主機。在專案目錄複製 [compose.example.yaml](compose.example.yaml) 和 [.env.example](.env.example)。Compose 預設下載公開映像檔 `ghcr.io/e-larex/vrcx-docker:latest`。

```sh
cp compose.example.yaml compose.yaml
cp .env.example .env
```

編輯 `.env`，將 `VRCX_WEB_PASSWORD` 設為至少 12 個字元的網站專用密碼，與 VRChat 密碼分開。依連線方式選擇下列其中一項。

- **區域網路**：設定 `VRCX_WEB_LAN_MODE=1` 和 `VRCX_WEB_LISTEN=0.0.0.0`。啟動後開啟 `http://192.168.1.10:8080`，將 IP 換成伺服器的區域網路位址。若將網站密碼留白，能連上該位址的人都能使用你的工作階段。
- **公開 HTTPS 網域**：保留預設監聽位址，將 `VRCX_WEB_ORIGIN` 設為瀏覽器實際開啟的 HTTPS 網址，例如 `https://vrcx.example.com`，並設定 HTTPS 反向代理。[Nginx 設定說明](guides/deployment.zh-Hant.md#https)

執行下列指令啟動，然後開啟選好的網址。先用網站密碼登入，再登入 VRChat，依提示完成雙重驗證。

```sh
docker compose pull
docker compose up -d
```

## 更新、備份與停止

更新前先執行 `docker compose stop web`，複製整個 `./data` 目錄（含隱藏檔），再執行 `docker compose start web`。備份包含 VRChat 登入工作階段，請妥善保管。

更新時依序執行 `docker compose pull` 和 `docker compose up -d`。使用 `docker compose down` 停止服務。

[部署、密碼設定與資料移轉](guides/deployment.zh-Hant.md) · [從原始碼建置](DEVELOPMENT.md#building-the-docker-image)

## 來源與授權

感謝 [Map1en/VRCX-0](https://github.com/Map1en/VRCX-0) 的作者與貢獻者。本倉庫是獨立衍生的 Docker 網頁版本，網頁版問題請在本倉庫回報。沿用 [GNU GPL v3.0](LICENSE)；來自 VRCX 的部分程式碼之著作權與 MIT 授權見 [NOTICE](NOTICE) 及 [LICENSES/MIT.txt](LICENSES/MIT.txt)。本專案不受 VRChat Inc. 官方認可，相關商標歸各權利人所有。
