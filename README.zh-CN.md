# VRCX-0 Web

[English](README.md) | [Français](README.fr-FR.md) | 简体中文 | [繁體中文](README.zh-Hant.md) | [日本語](README.ja-JP.md) | [한국어](README.ko-KR.md)

**基于原版 [VRCX-0](https://github.com/Map1en/VRCX-0)、由 ChatGPT 驱动开发的 Docker 网页版本。**

在 Linux 服务器上运行 VRCX-0，通过浏览器查看好友动态、浏览社交记录和管理收藏。关闭浏览器后，服务器仍会继续记录。适合单人使用，多个浏览器共享同一个 VRChat 账号及其数据。本机游戏日志和 VR 浮层需要桌面版。

## Docker Compose 快速部署

准备一台装有 Docker 和 Compose 插件的 amd64（Intel/AMD x86-64）Linux 主机。在项目目录复制 [compose.example.yaml](compose.example.yaml) 和 [.env.example](.env.example)。Compose 默认拉取公开镜像 `ghcr.io/e-larex/vrcx-docker:latest`。

```sh
cp compose.example.yaml compose.yaml
cp .env.example .env
```

编辑 `.env`，将 `VRCX_WEB_PASSWORD` 设为至少 12 个字符的网站专用密码，与 VRChat 密码分开。按访问方式选择以下一项。

- **局域网访问**：设置 `VRCX_WEB_LAN_MODE=1` 和 `VRCX_WEB_LISTEN=0.0.0.0`。启动后打开 `http://192.168.1.10:8080`，把 IP 换成服务器的局域网地址。若留空网站密码，能访问该地址的人都能直接使用你的会话。
- **公网域名访问**：保留默认监听地址，将 `VRCX_WEB_ORIGIN` 设为浏览器实际打开的 HTTPS 地址，例如 `https://vrcx.example.com`，并配置 HTTPS 反向代理。[Nginx 配置说明](guides/deployment.zh-CN.md#https)

运行以下命令启动，然后通过选好的地址访问。先用网站密码登录，再登录 VRChat，按提示完成双重验证。

```sh
docker compose pull
docker compose up -d
```

## 更新、备份与停止

更新前先运行 `docker compose stop web`，复制整个 `./data` 目录（含隐藏文件），再运行 `docker compose start web`。备份包含 VRChat 登录会话，请妥善保管。

更新时依次运行 `docker compose pull` 和 `docker compose up -d`。停止服务使用 `docker compose down`。

[部署、密码设置与数据迁移](guides/deployment.zh-CN.md) · [从源码构建](DEVELOPMENT.md#building-the-docker-image)

## 来源与许可证

感谢 [Map1en/VRCX-0](https://github.com/Map1en/VRCX-0) 的作者及贡献者提供原版核心、界面和功能。本仓库是独立衍生的 Docker 网页版本，网页适配问题请在本仓库反馈。

沿用 [GNU GPL v3.0](LICENSE)。部分代码来自 VRCX，相关版权和 MIT 许可见 [NOTICE](NOTICE) 及 [LICENSES/MIT.txt](LICENSES/MIT.txt)。本项目不受 VRChat Inc. 官方认可，VRChat 及相关商标归其各自权利人所有。
