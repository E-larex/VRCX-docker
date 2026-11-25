# VRCX-0 Web

[English](README.md) | [Français](README.fr-FR.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja-JP.md) | 한국어

**원본 [VRCX-0](https://github.com/Map1en/VRCX-0)를 기반으로 ChatGPT 주도로 개발한 Docker 웹 버전입니다.**

Linux 서버에서 VRCX-0를 실행하고 브라우저에서 친구의 활동과 소셜 기록을 확인하거나 즐겨찾기를 관리할 수 있습니다. 브라우저를 닫아도 서버는 계속 기록합니다. 개인용 서비스로, 여러 브라우저가 하나의 VRChat 계정과 데이터를 공유합니다. 로컬 게임 로그와 VR 오버레이는 데스크톱 버전에서 사용할 수 있습니다.

## Docker Compose로 시작하기

Docker와 Compose 플러그인이 설치된 amd64(Intel/AMD x86-64) Linux 호스트를 준비하고 저장소 디렉터리에서 [compose.example.yaml](compose.example.yaml)과 [.env.example](.env.example)을 복사하세요. Compose는 공개 이미지 `ghcr.io/e-larex/vrcx-docker:latest`를 사용합니다.

```sh
cp compose.example.yaml compose.yaml
cp .env.example .env
```

`.env`를 열고 `VRCX_WEB_PASSWORD`에 VRChat 비밀번호와 다른 12자 이상의 웹사이트 전용 비밀번호를 설정하세요. 접속 방식에 맞춰 다음 중 하나를 선택하세요.

- **로컬 네트워크** — `VRCX_WEB_LAN_MODE=1`과 `VRCX_WEB_LISTEN=0.0.0.0`을 설정하세요. 실행 후 `http://192.168.1.10:8080`의 IP를 서버의 LAN 주소로 바꿔 접속하세요. 웹사이트 비밀번호를 비워 두면 이 주소에 접속할 수 있는 사람은 누구나 같은 세션을 사용할 수 있습니다.
- **공개 HTTPS 도메인** — 기본 수신 주소를 유지하고 `VRCX_WEB_ORIGIN`을 브라우저에서 열 HTTPS 주소(예: `https://vrcx.example.com`)로 설정한 뒤 HTTPS 리버스 프록시를 구성하세요. [Nginx 설정](guides/deployment.ko-KR.md#https)

다음 명령으로 서비스를 시작하고 설정한 주소를 여세요. 먼저 웹사이트에 로그인한 다음 VRChat에 로그인하고 필요하면 2단계 인증을 완료하세요.

```sh
docker compose pull
docker compose up -d
```

## 업데이트, 백업 및 중지

업데이트 전에 `docker compose stop web`을 실행하고 숨김 파일을 포함해 `./data` 전체를 복사한 다음 `docker compose start web`으로 다시 시작하세요. 백업에는 VRChat 로그인 세션이 들어 있습니다.

업데이트하려면 `docker compose pull`과 `docker compose up -d`를 차례로 실행하세요. 중지하려면 `docker compose down`을 실행하세요.

[배포, 비밀번호 설정 및 데이터 이전](guides/deployment.ko-KR.md) · [소스에서 빌드](DEVELOPMENT.md#building-the-docker-image)

## 출처와 라이선스

[Map1en/VRCX-0](https://github.com/Map1en/VRCX-0)의 제작자와 기여자에게 감사드립니다. 이 저장소는 독립적인 Docker 웹 파생 버전이며 웹 버전 문제는 이 저장소에 제보하세요. [GNU GPL v3.0](LICENSE)을 따릅니다. VRCX에서 유래한 코드의 저작권 및 MIT 라이선스는 [NOTICE](NOTICE)와 [LICENSES/MIT.txt](LICENSES/MIT.txt)를 참고하세요. 본 프로젝트는 VRChat Inc.의 공식 승인을 받지 않았으며 관련 상표는 각 권리자에게 귀속됩니다.
