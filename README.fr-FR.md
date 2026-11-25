# VRCX-0 Web

[English](README.md) | Français | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja-JP.md) | [한국어](README.ko-KR.md)

**Une version Web Docker basée sur [VRCX-0](https://github.com/Map1en/VRCX-0), dont le développement est piloté par ChatGPT.**

Installez VRCX-0 sur un serveur Linux pour consulter l’activité de vos amis, parcourir votre historique et gérer vos favoris depuis un navigateur. Le serveur continue d’enregistrer les événements après la fermeture du navigateur. Le service est prévu pour une seule personne. Tous les navigateurs partagent le même compte VRChat et ses données. Les journaux de jeu locaux et la surcouche VR nécessitent la version de bureau.

## Démarrage avec Docker Compose

Sur un hôte Linux amd64 (Intel/AMD x86-64) équipé de Docker et du plugin Compose, copiez [compose.example.yaml](compose.example.yaml) et [.env.example](.env.example) depuis le répertoire du dépôt. Compose utilise l’image publique `ghcr.io/e-larex/vrcx-docker:latest`.

```sh
cp compose.example.yaml compose.yaml
cp .env.example .env
```

Dans `.env`, attribuez à `VRCX_WEB_PASSWORD` un mot de passe d’au moins 12 caractères, distinct de celui de VRChat. Choisissez ensuite votre mode d’accès.

- **Réseau local** — Réglez `VRCX_WEB_LAN_MODE=1` et `VRCX_WEB_LISTEN=0.0.0.0`. Après le démarrage, ouvrez `http://192.168.1.10:8080` en remplaçant l’IP par celle du serveur sur le réseau local. Si le mot de passe du site reste vide, toute personne qui peut joindre cette adresse peut utiliser votre session.
- **Domaine HTTPS public** — Conservez l’adresse d’écoute par défaut. Donnez à `VRCX_WEB_ORIGIN` l’adresse HTTPS exacte que vous ouvrirez, par exemple `https://vrcx.example.com`, et configurez votre proxy inverse HTTPS. [Configuration de Nginx](guides/deployment.fr-FR.md#https)

Lancez le service avec les commandes suivantes et ouvrez l’adresse choisie. Connectez-vous au site, puis à VRChat. Effectuez l’authentification à deux facteurs si elle vous est demandée.

```sh
docker compose pull
docker compose up -d
```

## Mise à jour, sauvegarde et arrêt

Avant une mise à jour, exécutez `docker compose stop web`, copiez tout le dossier `./data`, fichiers cachés compris, puis relancez le service avec `docker compose start web`. La sauvegarde contient votre session VRChat.

Pour mettre à jour, exécutez `docker compose pull` puis `docker compose up -d`. Pour arrêter le service, exécutez `docker compose down`.

[Déploiement, mots de passe et migration des données](guides/deployment.fr-FR.md) · [Compilation depuis les sources](DEVELOPMENT.md#building-the-docker-image)

## Crédits et licence

Merci aux auteurs et contributeurs de [Map1en/VRCX-0](https://github.com/Map1en/VRCX-0). Ce dépôt est une version dérivée indépendante pour Docker et le Web. Signalez ici les problèmes propres à cette version. La licence [GNU GPL v3.0](LICENSE) est conservée. Pour les portions provenant de VRCX, consultez [NOTICE](NOTICE) et [LICENSES/MIT.txt](LICENSES/MIT.txt). Ce projet n’est pas approuvé par VRChat Inc. ; les marques appartiennent à leurs propriétaires respectifs.
