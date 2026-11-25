# VRCX-0 Web

[English](README.md) | [Français](README.fr-FR.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | 日本語 | [한국어](README.ko-KR.md)

**オリジナルの [VRCX-0](https://github.com/Map1en/VRCX-0) をベースに、ChatGPT 主導で開発した Docker 向け Web 版です。**

Linux サーバーで VRCX-0 を動かし、ブラウザーからフレンドの近況や交流履歴を確認したり、お気に入りを管理したりできます。ブラウザーを閉じた後もサーバーは記録を続けます。個人向けで、複数のブラウザーで同じ VRChat アカウントとデータを共有します。ローカルのゲームログや VR オーバーレイを使うにはデスクトップ版が必要です。

## Docker Compose で起動する

Docker と Compose プラグインをインストールした amd64（Intel/AMD x86-64）の Linux ホストを用意し、リポジトリのディレクトリで [compose.example.yaml](compose.example.yaml) と [.env.example](.env.example) をコピーします。Compose は公開イメージ `ghcr.io/e-larex/vrcx-docker:latest` を使用します。

```sh
cp compose.example.yaml compose.yaml
cp .env.example .env
```

`.env` を編集し、`VRCX_WEB_PASSWORD` に VRChat とは別の、12 文字以上のサイト用パスワードを設定します。接続方法に合わせて次のいずれかを選びます。

- **自宅の LAN から** — `VRCX_WEB_LAN_MODE=1` と `VRCX_WEB_LISTEN=0.0.0.0` を設定します。起動後に `http://192.168.1.10:8080` の IP をサーバーの LAN アドレスに置き換えて開きます。サイト用パスワードを空にすると、そのアドレスに接続できる人は誰でも同じセッションを利用できます。
- **公開 HTTPS ドメインから** — 待ち受けアドレスは初期値のままにします。`VRCX_WEB_ORIGIN` をブラウザーで開く HTTPS アドレス（例 `https://vrcx.example.com`）に設定し、HTTPS リバースプロキシを構成します。[Nginx の設定](guides/deployment.ja-JP.md#https)

次のコマンドで起動して、設定したアドレスを開きます。まずサイトにログインし、続いて VRChat にログインします。求められたら二要素認証を完了してください。

```sh
docker compose pull
docker compose up -d
```

## 更新・バックアップ・停止

更新前に `docker compose stop web` を実行し、隠しファイルを含めて `./data` 全体をコピーしてから `docker compose start web` で再開します。バックアップには VRChat のログインセッションが含まれます。

更新するには `docker compose pull`、`docker compose up -d` の順に実行します。停止するには `docker compose down` を実行します。

[デプロイ、パスワード設定、データ移行](guides/deployment.ja-JP.md) · [ソースからのビルド](DEVELOPMENT.md#building-the-docker-image)

## クレジットとライセンス

[Map1en/VRCX-0](https://github.com/Map1en/VRCX-0) の作者と貢献者に感謝します。本リポジトリは独立した Docker Web 派生版です。Web 版の問題は本リポジトリに報告してください。[GNU GPL v3.0](LICENSE) を継承します。VRCX 由来のコードの帰属と MIT ライセンスは [NOTICE](NOTICE) および [LICENSES/MIT.txt](LICENSES/MIT.txt) を参照してください。本プロジェクトは VRChat Inc. の公式な承認を受けていません。商標は各権利者に帰属します。
