# VRCX-0 Web

English | [Français](README.fr-FR.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja-JP.md) | [한국어](README.ko-KR.md)

**A Docker web edition based on the original [VRCX-0](https://github.com/Map1en/VRCX-0), with development driven by ChatGPT.**

Run VRCX-0 on a Linux server and use it from your browser. You can check friend activity, browse social history, and manage favorites. The server keeps recording when you close the browser. It is intended for one person. All browsers share the same VRChat account and data. Local game logs and the VR overlay require the desktop edition.

## Docker Compose setup

On an amd64 (Intel/AMD x86-64) Linux host with Docker and the Compose plugin, copy [compose.example.yaml](compose.example.yaml) and [.env.example](.env.example) from the repository directory. Compose uses the public `ghcr.io/e-larex/vrcx-docker:latest` image.

```sh
cp compose.example.yaml compose.yaml
cp .env.example .env
```

Edit `.env` and set `VRCX_WEB_PASSWORD` to a website password of at least 12 characters, separate from your VRChat password. Choose how you will connect.

- **Home network** — Set `VRCX_WEB_LAN_MODE=1` and `VRCX_WEB_LISTEN=0.0.0.0`. Open `http://192.168.1.10:8080` after startup, replacing the IP with your server’s LAN address. Leaving the website password empty gives anyone who can reach this address access to your session.
- **Public HTTPS domain** — Keep the default listen address. Set `VRCX_WEB_ORIGIN` to the exact address you will open, such as `https://vrcx.example.com`, and configure your HTTPS reverse proxy. [Nginx setup](guides/deployment.md#https)

Start the service, open the address you configured, then sign in to the website and to VRChat. Complete VRChat’s two-factor check if prompted.

```sh
docker compose pull
docker compose up -d
```

## Updating and stopping

Before updating, run `docker compose stop web`, copy the entire `./data` directory including hidden files, then run `docker compose start web`. The backup contains your VRChat session.

Update with `docker compose pull` and `docker compose up -d`. To stop the deployment, run `docker compose down`.

[Deployment, password settings and data migration](guides/deployment.md) · [Build from source](DEVELOPMENT.md#building-the-docker-image)

## Credits and license

Thanks to the authors and contributors of [Map1en/VRCX-0](https://github.com/Map1en/VRCX-0) for the original application, interface, and features. This repository is an independent Docker web derivative with ChatGPT-driven development. Report web-edition issues in this repository.

Licensed under [GNU GPL v3.0](LICENSE). Portions originate from VRCX; see [NOTICE](NOTICE) and [LICENSES/MIT.txt](LICENSES/MIT.txt) for the relevant attribution and MIT license. This project is not endorsed by VRChat Inc.; VRChat and related trademarks belong to their respective owners.
