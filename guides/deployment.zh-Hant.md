# 部署與使用詳解

[返回快速入門](../README.zh-Hant.md)

## HTTPS

預設只監聽 `127.0.0.1:8080`。`VRCX_WEB_ORIGIN` 必須與瀏覽器網址的協定、網域及連接埠完全一致，不包含子路徑。將 [Nginx 設定片段](../deploy/nginx.web.conf) 放入該網域的 HTTPS `server` 區塊；Nginx 負責憑證及 HTTPS 轉址，應用程式使用 HTTP，SSE 事件串流須關閉代理緩衝。若 Nginx 也在容器中，使用共用 Docker 網路及 `web:8080` 作為代理目標。

首次開啟網頁時先輸入網站密碼，再於原版介面登入 VRChat 並完成兩步驟驗證。網站密碼與 VRChat 密碼彼此獨立。

## 網站密碼設定

`VRCX_WEB_PASSWORD` 接受明文密碼或完整的 Argon2id v19 PHC 雜湊。使用外部工具和隨機鹽，為至少 12 字元的原密碼產生雜湊；伺服器無法從雜湊判斷原密碼長度。在 `.env` 中用單引號包住完整雜湊以保留 `$`，登入時仍輸入原密碼。`$argon2` 前綴保留給雜湊，格式錯誤會阻止啟動。詳見[完整設定說明](deployment.md#website-password-configuration)。

## 區域網路 HTTP 模式

不需要網域、憑證或 Nginx。修改 `.env`：

```dotenv
VRCX_WEB_LAN_MODE=1
VRCX_WEB_LISTEN=0.0.0.0
VRCX_WEB_PORT=8080
```

僅在 LAN 模式下，`VRCX_WEB_PASSWORD` 留空或未設定時可免網站登入；若已設定密碼，仍需登入且密碼至少 12 個字元。VRChat 登入仍獨立進行。切回固定 Origin 模式前須設定網站密碼。

再次執行 `docker compose pull && docker compose up -d`，透過伺服器的區域網路位址（例如 `http://192.168.1.10:8080`）連線。此模式忽略 `VRCX_WEB_ORIGIN`，驗證 Origin 與 Host 相符，支援私有 IPv4、IPv6 ULA、鏈路本地、回環 IP 及 `localhost`。一般網域使用固定 Origin 模式。HTTP 下瀏覽器可能限制剪貼簿功能。回復 HTTPS 部署時，將 LAN 模式設為 `0`，還原監聽位址及實際 HTTPS Origin。

## 功能與背景執行

如需使用選用的 AI 功能，再設定相應的服務。

- 保留好友狀態、社交紀錄、收藏、世界、虛擬形象、群組、邀請、通知、備註、標籤、統計與原版介面。
- 保留 Webhook、遠端記錄器、翻譯與選用 AI 整合；第三方服務需另行設定。Webhook 由伺服器發送。
- 關閉瀏覽器或登出網站後仍持續記錄。原版選單中的 VRChat 登出會結束 VRChat 工作階段。
- 停用本機遊戲程序、遊戲日誌、螢幕擷取監測及 VR Overlay，隱藏系統匣、視窗、自動啟動、桌面通知及 Discord RPC 等桌面功能。
- 不新增歷史紀錄到期清理；既有維護與備份保留設定沿用原版。
- 好友／收藏通常每小時更新，目前使用者每 5 分鐘更新。簡介掃描預設關閉；啟用後每 3 秒處理一位候選使用者，同一人至少間隔 12 小時，仍受原版排程與限流影響。

## 資料、備份與更新

資料庫、帳號工作階段、設定、快取和備份儲存在 **`./data`**，重建容器會保留資料。`init-data` 成功執行後退出屬正常行為，服務使用 UID/GID `10001:10001`。整目錄備份及搬移時，務必保留 `./data/.machine-id`；請勿讓多個執行中的實例共用資料目錄。

原版匯入／匯出改用瀏覽器上傳／下載，單次上傳上限為 256 MiB。手動匯出副本位於 `./data/web-files`；VRCX 遷移資料位於 `./data/legacy`，也可透過原介面還原 `.vrcx0backup`。

完整備份前執行 `docker compose stop web`，複製完整 `./data`（含隱藏檔），再執行 `docker compose start web`。還原時維持 `10001:10001` 擁有權。備份含帳號工作階段，請妥善保管。

更新映像時執行 `docker compose pull && docker compose up -d`。停止服務使用 `docker compose down`。網站登入最長維持 7 天，伺服器重啟後需重新登入；已儲存的 VRChat 工作階段獨立保留。修改網站密碼後執行 `docker compose up -d --force-recreate web`。

## 固定映像版本或回復舊版

從 [GHCR 已發布的標籤](https://github.com/E-larex/VRCX-docker/pkgs/container/vrcx-docker)選擇版本，在 `.env` 的 `VRCX_WEB_IMAGE` 填入含標籤的完整映像名稱。依序執行 `docker compose pull` 和 `docker compose up -d`。若舊版無法讀取更新後的資料庫，請還原更新前的完整備份。
