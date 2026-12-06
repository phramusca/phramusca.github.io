---
layout: content
---

# Docker

J'utilise [Docker](https://www.docker.com/) pour faire tourner quelques services sur mon [Raspberry](/wiki/raspberry) Pi.

## Installation

Installation depuis la [liste des logiciels](../linux/soft#category-6-programmation)

- Puis, ajouter l'utilisateur au groupe docker (pour éviter d'utiliser `sudo` à chaque commande docker)

  ```shell
  sudo usermod -aG docker $USER
  ```

  > ⚠️ **Important** : Il faut se déconnecter et se reconnecter (ou redémarrer) pour que les changements de groupe prennent effet.

- Voir la version de docker

  ```shell
  docker --version
  ```

### Sinon, manuellement

- Ajouter la clé GPG de Docker

  ```shell
  sudo install -m 0755 -d /etc/apt/keyrings
  ```

  ```shell
  curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  ```

  ```shell
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
  ```

- Ajouter le dépôt Docker (choisir **une** ligne selon la base — voir [la doc officielle](https://docs.docker.com/engine/install/)) :

  Debian / Raspberry Pi OS :

  ```shell
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  ```

  Ubuntu / Linux Mint :

  ```shell
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  ```

- Mettre à jour les dépôts et installer la **version courante** du dépôt (moteur + CLI + containerd ; plugins optionnels)

  ```shell
  sudo apt-get update
  sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  ```

- Démarrer Docker

  ```shell
  sudo systemctl start docker
  ```

  ```shell
  sudo systemctl enable docker
  ```

- Ajouter l'utilisateur au groupe docker (pour éviter d'utiliser `sudo` à chaque commande docker)

  ```shell
  sudo usermod -aG docker $USER
  ```

  > ⚠️ **Important** : Il faut se déconnecter et se reconnecter (ou redémarrer) pour que les changements de groupe prennent effet.

- Voir la version de docker

  ```shell
  docker --version
  ```

## Suppression

```shell
# Arrêter Docker
sudo systemctl stop docker
sudo systemctl stop docker.socket

# Désinstaller Docker et ses dépendances
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Supprimer les fichiers de configuration et données
# /!\ Ne pas supprimer si vous voulez garder les volumes, ...
# sudo rm -rf /var/lib/docker
# sudo rm -rf /var/lib/containerd
# sudo rm -rf /etc/docker
```

## Docker Compose

Les exemples des services web utilisent généralement le réseau partagé
`proxy-services`. Déployer d'abord la stack Nginx Proxy Manager, qui le crée.
Pi-hole en mode `host` fait exception. Les exemples ci-dessous ne publient plus
les ports web des applications migrées ; avant d'appliquer ce changement,
vérifier HTTPS et les clients de chaque service séparément. Pi-hole en mode
`host` conserve ses accès directs ; les accès directs à NPM et Portainer
peuvent être rétablis temporairement si nécessaire.

### Portainer CE

Vérifier la **compatibilité** entre la version du moteur Docker et Portainer sur [les prérequis Portainer](https://docs.portainer.io/start/requirements-and-prerequisites) (les exigences évoluent avec les versions).

[Documentation d'installation](https://docs.portainer.io/start/install-ce/server/docker/linux)

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ${VOLUME_PATH}/portainer:/data
    # Accès HTTPS direct à l'administration, désactivé au profit du proxy
    # ports:
    #   - "9443:9443"
    networks:
      - default
      - proxy-services

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Avec fichier `.env` :

```ini
  VOLUME_PATH="/chemin/avec des espaces"
```

Pour une première installation, ou en cas de problème avec le proxy, publier
temporairement le port `9443`, puis utiliser `https://rpi5.local:9443/`. Le
certificat auto-signé de Portainer peut provoquer un avertissement : voir
[certificats et HTTPS](/wiki/linux/system/certificats). Vérifier l'accès via
le Proxy Host HTTPS, y compris la console, avant de supprimer la publication
du port et de redéployer. Si Portainer doit être installé avant NPM, omettre
temporairement le réseau `proxy-services` de sa stack et l'ajouter après sa
création par NPM. Pour rétablir l'accès direct en cas de besoin, modifier et
redéployer la stack depuis un accès de secours au Raspberry.

### Forgejo

[Documentation d'installation](https://forgejo.org/docs/latest/admin/installation-docker/)

```yaml
services:
  forgejo:
    image: codeberg.org/forgejo/forgejo:9.0.0
    container_name: forgejo
    restart: unless-stopped
    volumes:
      - ${VOLUME_PATH}/forgejo/data:/data
    ports:
      # Interface web HTTP directe, désactivée au profit du proxy HTTPS
      # - "3000:3000"
      - 2222:2222 # SSH Git
    networks:
      - default
      - proxy-services

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Avec fichier `.env` :

```ini
  VOLUME_PATH="/chemin/avec des espaces"
```

#### Accès web HTTPS et Git en SSH
{: .no_toc}

L'interface web et Git en HTTPS passent par Nginx Proxy Manager. Git en SSH
reste indépendant et utilise le port `2222` directement ; conserver ce port
publié. L'exemple ne publie pas le port web `3000`.

1. Pour le web, ajouter par exemple `forgejo.rpi5` dans Pi-hole, créer son
   certificat et configurer son Proxy Host vers `http://forgejo:3000` : voir
   la [procédure HTTPS](#https-pour-les-services-docker).
2. Dans le fichier `/data/gitea/conf/app.ini` du conteneur, adapter les
   paramètres existants de la section `[server]` (sans créer une seconde
   section). Par exemple :

   ```ini
   [server]
   DOMAIN = forgejo.rpi5
   ROOT_URL = https://forgejo.rpi5/
   SSH_DOMAIN = rpi5.local
   START_SSH_SERVER = true
   SSH_PORT = 2222
   SSH_LISTEN_PORT = 2222
   ```

   `ROOT_URL` est l'adresse publique du web ; `SSH_DOMAIN` est le nom utilisé
   pour Git en SSH. `SSH_PORT` indique le port affiché dans les URL de clonage,
   tandis que `SSH_LISTEN_PORT` est le port d'écoute dans le conteneur.
   Conserver les autres réglages existants et redémarrer Forgejo. Le mapping
   `2222:2222` de la stack correspond à ces deux ports. Tester ensuite HTTPS
   avant de retirer le port web publié.
3. Ajouter la clé publique du client dans Forgejo (**Settings > SSH Keys**),
   puis tester :

   ```bash
   ssh -p 2222 git@rpi5.local
   ```

   Vérifier l'empreinte de la clé hôte avant de l'accepter à la première
   connexion. Un message de bienvenue indiquant que Forgejo ne fournit pas
   d'accès shell confirme l'authentification ; la commande peut retourner un
   code non nul.
4. Aucun fichier `~/.ssh/config` n'est nécessaire : utiliser l'URL SSH affichée
   par Forgejo, qui inclut le port. Pour un dépôt déjà cloné, remplacer l'URL
   du remote si besoin :

   ```bash
   git remote set-url origin ssh://git@rpi5.local:2222/UTILISATEUR/DEPOT.git
   git ls-remote origin
   ```

   Adapter l'utilisateur et le dépôt, ou copier l'URL depuis Forgejo. Une clé
   privée protégée peut toujours demander sa phrase secrète.

### Lazy Docker

> Je n'utilise pas Lazy Docker mais Portainer pour gérer mes conteneurs Docker.

[Documentation d'installation](https://github.com/jesseduffield/lazydocker?tab=readme-ov-file#docker)

Pour Raspberry Pi 5 :

```yaml
services:
  lazydocker:
    build:
      context: https://github.com/jesseduffield/lazydocker.git
      args:
        BASE_IMAGE_BUILDER: arm64v8/golang
        GOARCH: arm64
        GOARM:
    image: lazyteam/lazydocker
    container_name: lazydocker
    stdin_open: true
    tty: true
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ${VOLUME_PATH}/lazydocker/config:/.config/jesseduffield/lazydocker
```

Avec fichier `.env` :

```ini
  VOLUME_PATH="/chemin/avec des espaces"
```

Puis lancer avec :

```sh
docker exec -it lazydocker lazydocker
```

### Romm

[Documentation](https://github.com/rommapp/romm/wiki/Quick-Start-Guide)

```yaml
volumes:
  mysql_data:

services:
  romm:
    image: rommapp/romm:5.2.0
    container_name: romm
    restart: unless-stopped
    environment:
      - DB_HOST=romm-db
      - DB_NAME=romm # doit correspondre à MYSQL_DATABASE dans MariaDB
      - DB_USER=romm-user # doit correspondre à MYSQL_USER dans MariaDB
      - DB_PASSWD=${DB_PASSWD} # doit correspondre à MYSQL_PASSWORD dans MariaDB
      - ROMM_AUTH_SECRET_KEY=${ROMM_AUTH_SECRET_KEY} # Générer un clé avec `openssl rand -hex 32`
      - IGDB_CLIENT_ID=${IGDB_CLIENT_ID} # créer un ID et un secret sur IGDB
      - IGDB_CLIENT_SECRET=${IGDB_CLIENT_SECRET} # https://api-docs.igdb.com/#account-creation
      - MOBYGAMES_API_KEY=${MOBYGAMES_API_KEY} # https://www.mobygames.com/info/api/
      - STEAMGRIDDB_API_KEY=${STEAMGRIDDB_API_KEY} # https://github.com/rommapp/romm/wiki/Generate-API-Keys#steamgriddb
      - SCREENSCRAPER_USER=${SCREENSCRAPER_USER}
      - SCREENSCRAPER_PASSWORD=${SCREENSCRAPER_PASSWORD}
      - LAUNCHBOX_API_ENABLED=true
      - DISABLE_DOWNLOAD_ENDPOINT_AUTH=true
    volumes:
      - ${VOLUME_PATH}/cache/romm_resources:/romm/resources # ressources IGDB (jaquettes, captures, etc.)
      - ${VOLUME_PATH}/cache/romm_redis_data:/redis-data # cache pour les tâches en arrière-plan
      - ${VOLUME_PATH}/library:/romm/library # bibliothèque de jeux
      - ${VOLUME_PATH}/assets:/romm/assets # sauvegardes et états uploadés, etc.
      - ${VOLUME_PATH}/config:/romm/config # répertoire du config.yml
    # Interface web HTTP directe, désactivée au profit du proxy HTTPS
    # ports:
    #   - "8082:8080"
    networks:
      - default
      - proxy-services
    depends_on:
      - romm-db

  romm-db:
    image: linuxserver/mariadb:11.4.8
    container_name: romm-db
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD} # mot de passe root unique et solide
      - MYSQL_DATABASE=romm
      - MYSQL_USER=romm-user
      - MYSQL_PASSWORD=${DB_PASSWD}
    volumes:
      - ${VOLUME_PATH}/mariadb/config:/config

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Le port web `8080` est accessible au proxy sur le réseau partagé, sans
publication sur l'hôte. La base de données reste uniquement sur le réseau de
la stack.

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
DB_PASSWD=
MYSQL_ROOT_PASSWORD=
ROMM_AUTH_SECRET_KEY=
IGDB_CLIENT_ID=
IGDB_CLIENT_SECRET=
MOBYGAMES_API_KEY=
STEAMGRIDDB_API_KEY=
SCREENSCRAPER_USER=
SCREENSCRAPER_PASSWORD=
```

### Calibre Web

[https://github.com/janeczku/calibre-web](https://github.com/janeczku/calibre-web)

```yaml
services:
  calibre-web:
    image: linuxserver/calibre-web
    container_name: calibre-web
    # Interface web HTTP directe, désactivée au profit du proxy HTTPS
    # ports:
    #   - "8083:8083"
    volumes:
      - ${VOLUME_PATH}/books:/app/calibre-web/books
      - ${VOLUME_PATH}/config:/config
    networks:
      - default
      - proxy-services
    restart: unless-stopped

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
```

Pour configurer HTTPS et supprimer l'accès HTTP direct depuis le réseau local,
voir la [procédure HTTPS](#https-pour-les-services-docker).

### Wanderer

[Wanderer](https://wanderer.to/) est une base de données de sentiers GPX (ou Kml) décentralisée et auto-hébergée. Vous pouvez télécharger vos trajets GPS enregistrés ou en créer de nouveaux et ajouter diverses métadonnées pour créer un catalogue facilement consultable.

```yaml
x-common-env: &cenv
  MEILI_URL: http://search:7700
  MEILI_MASTER_KEY: ${MEILI_MASTER_KEY}

services:
  search:
    container_name: wanderer-search
    image: getmeili/meilisearch:v1.36.0
    environment:
      <<: *cenv
      MEILI_NO_ANALYTICS: "true"
    # Accès HTTP direct à Meilisearch, non publié
    # ports:
    #   - "7700:7700"
    networks:
      - wanderer
    volumes:
      - ${WANDERER_DATA_DIR:-./data}/data.ms:/meili_data/data.ms
    restart: unless-stopped
    healthcheck:
      test: curl --fail http://localhost:7700/health || exit 1
      interval: 15s
      retries: 10
      start_period: 20s
      timeout: 10s
  db:
    container_name: wanderer-db
    image: flomp/wanderer-db:${APP_VERSION:-latest}
    depends_on:
      search:
        condition: service_healthy
    environment:
      <<: *cenv
      POCKETBASE_ENCRYPTION_KEY: ${POCKETBASE_ENCRYPTION_KEY}
      POCKETBASE_PROXY_SECRET: ${POCKETBASE_PROXY_SECRET}
      ORIGIN: ${WANDERER_ORIGIN:-http://localhost:3000}
      POCKETBASE_CRON_SYNC_SCHEDULE: ${POCKETBASE_CRON_SYNC_SCHEDULE}
    # Accès HTTP direct à PocketBase, non publié
    # ports:
    #   - "8090:8090"
    networks:
      - wanderer
    restart: unless-stopped
    volumes:
      - ${WANDERER_DATA_DIR:-./data}/pb_data:/pb_data
      - ${WANDERER_DATA_DIR:-./data}/plugins:/data/plugins
    healthcheck:
      test: ["CMD", "/curl", "--fail", "http://localhost:8090/health"]
      interval: 15s
      retries: 10
      start_period: 20s
      timeout: 10s
  web:
    container_name: wanderer-web
    image: flomp/wanderer-web:${APP_VERSION:-latest}
    depends_on:
      search:
        condition: service_healthy
      db:
        condition: service_healthy
    environment:
      <<: *cenv
      ORIGIN: ${WANDERER_ORIGIN:-http://localhost:3000}
      BODY_SIZE_LIMIT: Infinity
      POCKETBASE_PROXY_SECRET: ${POCKETBASE_PROXY_SECRET}
      PUBLIC_POCKETBASE_URL: http://db:8090
      PUBLIC_DISABLE_SIGNUP: "false"
      UPLOAD_FOLDER: /app/uploads
      UPLOAD_USER: ${UPLOAD_USER:-}
      UPLOAD_PASSWORD: ${UPLOAD_PASSWORD:-}
      OVERPASS_API_URL: https://overpass-api.de
      VALHALLA_URL: https://valhalla1.openstreetmap.de
      NOMINATIM_URL: https://nominatim.openstreetmap.org
      PUBLIC_MAP_MAX_POLYLINES: 100
    volumes:
      - ${WANDERER_DATA_DIR:-./data}/uploads:/app/uploads
      # - ${WANDERER_DATA_DIR:-./data}/about.md:/app/build/client/md/about.md
    # Interface web HTTP directe, désactivée au profit du proxy HTTPS
    # ports:
    #   - "${WANDERER_WEB_PORT:-3000}:3000"
    networks:
      - wanderer
      - proxy-services
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "/curl", "--fail", "http://localhost:3000/"]
      interval: 15s
      retries: 10
      start_period: 20s
      timeout: 10s

networks:
  wanderer:
    driver: bridge
  proxy-services:
    external: true
    name: proxy-services
```

Pour un accès par le proxy, utiliser `wanderer-web:3000` comme destination et
définir `WANDERER_ORIGIN` avec l'URL HTTPS exacte. Les ports `3000`, `7700`
et `8090` ne sont pas publiés : vérifier les éventuels usages directs de
Meilisearch et de l'administration PocketBase avant de les retirer. Pour
accéder temporairement à PocketBase depuis le Pi ou par tunnel SSH, on peut
publier `127.0.0.1:8090:8090` pour le service `db`.

Fichier `.env` ([dépôt](https://github.com/open-wanderer/wanderer), [documentation](https://wanderer.to/welcome)) :

```ini
# Chemin des données de Wanderer
WANDERER_DATA_DIR="/chemin/vers/données/wanderer"

# Application version : "latest" ou "v1.0.0" (ou autre tag du dépôt)
APP_VERSION=latest

# URL exacte dans le navigateur : protocole + hôte + port, sinon erreurs CORS.
# WANDERER_ORIGIN=http://localhost:3000
# MEILI_MASTER_KEY : en production ou instance exposée, clé obligatoire (pas celle du dépôt). Générer : openssl rand -hex 32
MEILI_MASTER_KEY=

# POCKETBASE_ENCRYPTION_KEY : base neuve — openssl rand -hex 16 avant le 1er lancement (doc Wanderer) ; ne pas changer après (déchiffrement cassé)
POCKETBASE_ENCRYPTION_KEY=
# POCKETBASE_PROXY_SECRET : Inbound ActivityPub deliveries authentication key between the web and db services. Generate with openssl rand -hex 32 and set it in both the db and web services.
POCKETBASE_PROXY_SECRET=

# POCKETBASE_CRON_SYNC_SCHEDULE : absent du compose d'origine ; expression cron de synchro PocketBase (décommenter si besoin)
# POCKETBASE_CRON_SYNC_SCHEDULE="0 */2 * * *"

# UPLOAD_USER / UPLOAD_PASSWORD : optionnel ; HTTP basic sur l'endpoint d'upload si renseignés
# UPLOAD_USER=
# UPLOAD_PASSWORD=
```

### slskd avec PIA

[slskd](https://github.com/slskd/slskd) peut utiliser
[Gluetun](https://github.com/qdm12/gluetun) pour faire passer son trafic
Soulseek par Private Internet Access (PIA), sans placer les autres services
Docker derrière ce VPN. Cet exemple utilise OpenVPN, pris en charge directement
par Gluetun pour PIA.

**Attention :** cette stack est indépendante de JaMuz. La version actuelle de
JaMuz crée et peut recréer son propre conteneur `jamuz-slskd`, et se connecte
à `localhost:5030` : elle ne sait pas encore utiliser cette stack comme service
externe. Ne pas lancer deux instances avec le même compte Soulseek ; arrêter
l'ancienne instance et empêcher JaMuz de la recréer avant la migration.
Sauvegarder ses données et sa configuration avant tout changement. Ne pas
supprimer ses volumes ; adapter les chemins et vérifier leurs permissions.

1. Dans Portainer, créer une stack avec le YAML ci-dessous. Le réseau
   `proxy-services` doit déjà exister. Renseigner les variables dans Portainer
   ou dans un fichier `.env` protégé, **sans les mettre dans Git ni les
   partager**. La clé Gluetun peut être générée avec `openssl rand -hex 32`.
   Créer les répertoires indiqués et donner à slskd les droits nécessaires.
2. Créer le fichier `auth/config.toml` dans le répertoire `GLUETUN_PATH`,
   avec la même valeur de clé que `GLUETUN_API_KEY` dans les variables :

   ```toml
   [[roles]]
   name = "slskd"
   routes = ["GET /v1/publicip/ip", "GET /v1/portforward"]
   auth = "apikey"
   apikey = "REMPLACER_PAR_LA_CLE_GLUETUN"
   ```

   Remplacer entièrement la valeur d'exemple par la clé générée. Protéger ce
   fichier ainsi que le répertoire et les variables de la stack : ils
   contiennent des secrets. Ne pas publier le port `8000` de Gluetun.
3. Déployer la stack et attendre la connexion VPN. Dans Pi-hole, créer
   `slskd.rpi5` vers l'IP du Raspberry ; dans Nginx Proxy Manager, créer un
   Proxy Host `slskd.rpi5` vers **`http` / `gluetun` / `5030`** et sélectionner
   un certificat pour ce nom. Tester `https://slskd.rpi5/` et sa connexion.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:v3.41.3
    container_name: slskd-gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ${GLUETUN_PATH}:/gluetun
    environment:
      VPN_SERVICE_PROVIDER: "private internet access"
      VPN_TYPE: openvpn
      OPENVPN_USER: ${PIA_USER}
      OPENVPN_PASSWORD: ${PIA_PASSWORD}
      PORT_FORWARD_ONLY: "true"
      VPN_PORT_FORWARDING: "on"
      FIREWALL_INPUT_PORTS: "5030"
    networks:
      - proxy-services
    restart: unless-stopped

  slskd:
    image: slskd/slskd:0.26.2
    container_name: slskd
    network_mode: "service:gluetun"
    depends_on:
      - gluetun
    environment:
      SLSKD_SLSK_USERNAME: ${SOULSEEK_USER}
      SLSKD_SLSK_PASSWORD: ${SOULSEEK_PASSWORD}
      SLSKD_USERNAME: ${SLSKD_WEB_USER}
      SLSKD_PASSWORD: ${SLSKD_WEB_PASSWORD}
      SLSKD_SHARED_DIR: /music
      SLSKD_VPN: "true"
      SLSKD_VPN_PORT_FORWARDING: "true"
      SLSKD_VPN_GLUETUN_URL: http://127.0.0.1:8000
      SLSKD_VPN_GLUETUN_API_KEY: ${GLUETUN_API_KEY}
    volumes:
      - ${SLSKD_PATH}:/app
      - ${MUSIC_PATH}:/music:ro
    restart: unless-stopped

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Variables à renseigner :

```ini
GLUETUN_PATH="/chemin/vers/gluetun"
SLSKD_PATH="/chemin/vers/slskd"
MUSIC_PATH="/chemin/vers/musique"
PIA_USER=
PIA_PASSWORD=
SOULSEEK_USER=
SOULSEEK_PASSWORD=
SLSKD_WEB_USER=
SLSKD_WEB_PASSWORD=
GLUETUN_API_KEY=
```

Utiliser des identifiants web propres à slskd et un mot de passe fort ; ne
pas désactiver son authentification. `/music` est partagé en lecture seule,
tandis que téléchargements et données restent dans `SLSKD_PATH` sous `/app`.
Un fichier `slskd.yml` existant peut prendre le pas sur les variables :
vérifier notamment authentification, partages et intégration VPN avant de
réutiliser une configuration. Le port `5030` n'est pas publié sur l'hôte,
mais reste accessible aux conteneurs du réseau partagé ; le trajet entre
NPM et Gluetun est en HTTP.

Le réseau de slskd est celui de Gluetun : le nom à utiliser dans NPM est donc
`gluetun`, et non `slskd`. La règle `FIREWALL_INPUT_PORTS` autorise le port
web sur l'interface Docker, pas sur l'interface VPN. Le port Soulseek transféré
par PIA n'est pas un mapping Docker : Gluetun le demande à PIA et slskd le
récupère via son API. Si aucun port n'est attribué, slskd attend ; vérifier
les journaux et la disponibilité du transfert de port dans la région PIA.

**Vérifier avant utilisation :**

1. Contrôler les journaux des deux conteneurs et la connexion de slskd. Une
   erreur d'authentification de l'API Gluetun indique notamment une clé ou une
   configuration `config.toml` incorrecte.
2. Sur le Pi, comparer l'IP publique de l'hôte et celle obtenue depuis le
   réseau de slskd :

   ```sh
   curl -4 --max-time 15 https://ifconfig.me/ip
   docker run --rm --network container:slskd curlimages/curl:latest -4 --max-time 15 https://ifconfig.me/ip
   ```

   La seconde doit être celle de PIA et non celle de la connexion directe.
   Si l'hôte utilise lui-même un VPN, une comparaison identique ne suffit pas
   à établir le routage. Ces requêtes divulguent l'IP de sortie au service
   interrogé.
3. Tester aussi une interruption VPN dans un environnement contrôlé :
   arrêter Gluetun, puis vérifier depuis le réseau de slskd que la requête
   externe échoue et ne retourne pas l'IP directe. Examiner les erreurs et
   les journaux : un conteneur arrêté ou un simple échec DNS ne prouve pas à
   lui seul l'étanchéité. Redéployer les deux services ensemble et revérifier
   la connexion. Ne pas utiliser Soulseek si la protection n'est pas vérifiée.

Le pare-feu de Gluetun est le mécanisme de blocage en cas de panne ; le suivi
VPN intégré à slskd ne modifie pas le routage et ne remplace pas ce pare-feu.
Après recréation de Gluetun, redémarrer aussi slskd pour qu'il rejoigne le bon
réseau. Voir la documentation [PIA pour Gluetun](https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/private-internet-access.md)
et [VPN de slskd](https://github.com/slskd/slskd/blob/0.26.2/docs/vpn.md).

### Cooklang

Voir:

- [docker-compose.yml](https://github.com/cooklang/cookcli/blob/main/docker-compose.yml) sur le dépôt GitHub de [Cookcli](https://github.com/cooklang/cookcli).
- la documentation sur [Gérer les utilisateurs](https://github.com/cooklang/cookcli#sign-in-in-a-container) pour la configuration des utilisateurs dans le conteneur.
- la documentation sur [Guides Cooklang](https://cooklang.org/guides/) pour plus d'informations sur l'utilisation de Cooklang.
- la documentation officielle sur [Cooklang](https://cooklang.org/docs/)
- L'[extension Cook pour Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=dubadub.cook) pour l'édition des fichiers Cooklang dans VS Code.
- Des recettes sur [Cooklang Recipes](https://recipes.cooklang.org/?q=&locale=fr&sort=relevance)
- La liste des recettes Cooklang sur [Awesome Cooklang Recipes](https://github.com/cooklang/awesome-cooklang-recipes)

```yaml
services:
  cookcli:
    image: ghcr.io/cooklang/cookcli:0.41.1
    # Interface web HTTP directe, désactivée au profit du proxy HTTPS
    # ports:
    #   - "9080:9080"
    volumes:
      - ${VOLUME_PATH}/recipes:/recipes
    environment:
      COOK_CORS_ORIGIN: ${COOK_CORS_ORIGIN}
    restart: unless-stopped
    networks:
      - default
      - proxy-services

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
COOK_CORS_ORIGIN="https://cook.rpi5"
```

### Syncthing

[syncthing](https://syncthing.net/) est un outil de synchronisation de fichiers en temps réel. 

[Documentation Docker Syncthing](https://docs.linuxserver.io/images/docker-syncthing)

```yaml
services:
  syncthing:
    image: lscr.io/linuxserver/syncthing:latest
    container_name: syncthing
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - ${VOLUME_PATH}/syncthing/config:/config
      - ${VOLUME_PATH}/cooklang/recipes:/volume/cooklang
    ports:
      # Interface web HTTP directe, désactivée au profit du proxy HTTPS
      # - "8384:8384"
      - 22000:22000/tcp # Synchronisation TCP (sécurisée)
      - 22000:22000/udp # Synchronisation QUIC (UDP sécurisé)
      - 21027:21027/udp # Découverte sur le réseau local (annonces non chiffrées)
    restart: unless-stopped
    networks:
      - default
      - proxy-services

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
```

## Configuration

### Accéder aux applications Docker par leur nom

Pour accéder aux applications sans mémoriser un port, j'utilise deux services
complémentaires :

- [Pi-hole](https://pi-hole.net/) fournit le DNS local et fait correspondre les
  noms aux adresses IP ;
- [Nginx Proxy Manager](https://nginxproxymanager.com/) est le reverse proxy :
  il reçoit les requêtes HTTP/HTTPS sur les ports `80`/`443` et les transmet au
  bon conteneur.

L'architecture est par exemple la suivante :

```text
calibre.rpi5
        │
        ├── DNS Pi-hole ──> 192.168.1.92
        │
        └── Nginx Proxy Manager:80/443
                         └──> Calibre Web:8083
```

Pi-hole ne transmet pas le trafic web vers Internet : la box reste la
passerelle. Seul le trafic destiné aux applications hébergées passe par le
reverse proxy du Raspberry Pi.

J'utilise ici des noms comme `calibre.rpi5`, définis dans Pi-hole. Le suffixe
`rpi5.local` est fourni (par défaut) par mDNS/Avahi pour le nom de l'hôte, mais ne crée pas
automatiquement de sous-domaines.

#### Nginx Proxy Manager
{: .no_toc}

Nginx Proxy Manager doit être le seul service qui utilise les ports `80` et
`443` de l'hôte. Les applications restent joignables par leurs ports internes
sur le réseau Docker, sans que ces ports soient publiés sur l'hôte.

Cette stack crée le réseau partagé `proxy-services` pour les autres stacks.

```yaml
services:
  app:
    image: 'jc21/nginx-proxy-manager:2.15.1'
    restart: unless-stopped
    ports:
      - '80:80' # HTTP : nécessaire aux redirections Force SSL
      - '443:443' # HTTPS : accès aux services via le proxy
      # - '127.0.0.1:81:81' # Administration HTTP locale, à activer temporairement en cas de besoin
      # Add any other Stream port you want to expose
      # - '21:21' # FTP
    environment:
      TZ: "Europe/Paris"

      # Uncomment this if you want to change the location of
      # the SQLite DB file within the container
      # DB_SQLITE_FILE: "/data/database.sqlite"

      # Uncomment this if IPv6 is not enabled on your host
      # DISABLE_IPV6: 'true'
    volumes:
      - ${VOLUME_PATH}/data:/data
      - ${VOLUME_PATH}/letsencrypt:/etc/letsencrypt
    networks:
      - default
      - proxy-services

networks:
  proxy-services:
    name: proxy-services
    driver: bridge
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
```

L'interface d'administration est accessible via son Proxy Host HTTPS, par
exemple `https://npm.rpi5/`. Avant de commenter la publication du port `81`,
configurer ce Proxy Host et vérifier son accès. Pour une première installation
ou en cas de problème, publier temporairement `127.0.0.1:81:81` et redéployer
la stack, puis utiliser le tunnel SSH décrit dans
[certificats et HTTPS](/wiki/linux/system/certificats#ca-locale-avec-mkcert).
Sans cette publication, le tunnel vers le port `81` de l'hôte ne fonctionne
pas, même depuis le Raspberry en SSH ou VNC.

Dans **Hosts > Proxy Hosts**, ajouter par exemple :

| Domain Names   | Scheme | Forward Host  | Forward Port |
| -------------- | ------ | ------------- | -----------: |
| `calibre.rpi5` | `http` | `calibre-web` |       `8083` |

Activer **Websockets Support** si l'application en a besoin. Pour les autres
applications, ajouter un proxy host avec le même principe, en utilisant le
port et le protocole de chaque application. La destination dans NPM est
l'adresse **interne** de l'application, distincte du nom public que saisit le
navigateur :

- **Domain Names** : le nom local défini dans Pi-hole, par exemple
  `forgejo.rpi5`.
- **Forward Hostname / IP** : le nom du service sous `services:` dans son
  YAML, par exemple `forgejo`. Docker le résout sur le réseau partagé
  `proxy-services`, auquel NPM et l'application doivent être connectés. Un
  `container_name` peut aussi servir de nom, comme `wanderer-web` pour le
  service Wanderer nommé `web`. Éviter les noms ou alias identiques sur le
  réseau partagé.
- **Forward Port** : le port sur lequel l'application écoute **dans le
  conteneur**. Dans un ancien mapping `8082:8080`, `8082` est le port de
  l'hôte et `8080` celui à utiliser dans NPM.
- **Scheme** : le protocole utilisé entre NPM et l'application, indépendant
  du HTTPS entre le navigateur et NPM.

Destinations correspondant aux exemples de ce document :

| Service                | Scheme  | Forward Hostname / IP | Forward Port |
| ---------------------- | ------- | --------------------- | -----------: |
| Calibre Web            | `http`  | `calibre-web`         |       `8083` |
| Forgejo                | `http`  | `forgejo`             |       `3000` |
| RomM                   | `http`  | `romm`                |       `8080` |
| Wanderer               | `http`  | `wanderer-web`        |       `3000` |
| slskd avec Gluetun     | `http`  | `gluetun`             |       `5030` |
| Cooklang               | `http`  | `cookcli`             |       `9080` |
| Syncthing              | `http`  | `syncthing`           |       `8384` |
| Portainer              | `https` | `portainer`           |       `9443` |
| Pi-hole en mode `host` | `http`  | `192.168.1.92`        |       `8085` |
| Administration NPM     | `http`  | `127.0.0.1`           |         `81` |

Adapter ces valeurs si les noms ou ports de la stack diffèrent. Pi-hole en
mode `host` utilise l'adresse du Raspberry Pi, pas un nom sur le réseau
Docker. Pour l'administration NPM, `127.0.0.1` désigne le conteneur NPM
lui-même. Portainer utilise HTTPS aussi entre NPM et le conteneur ; ce
chiffrement ne garantit pas à lui seul la vérification de son certificat.

Avant de retirer un port publié, remplacer l'ancienne destination IP et port
de l'hôte par la destination interne, enregistrer puis tester HTTPS et les
clients. Sinon, le proxy peut répondre **502 Bad Gateway** une fois le port
supprimé. En cas de 502, vérifier aussi le réseau partagé et que l'application
écoute sur le port indiqué.

Sans certificat HTTPS configuré,
utiliser par exemple `http://calibre.rpi5/`. Pour configurer HTTPS avec un
certificat local ou Let's Encrypt, voir [certificats et HTTPS](/wiki/linux/system/certificats).

Le port `80` n'est pas indispensable à HTTPS lui-même, mais il est conservé
pour rediriger HTTP vers HTTPS. Le port `81` reste accessible dans le conteneur
pour le Proxy Host d'administration, sans être publié sur l'hôte.

#### HTTPS pour les services Docker
{: .no_toc}

Nginx Proxy Manager est le point d'entrée HTTPS commun aux services. Il
présente un certificat adapté à chaque nom et transmet les requêtes à
l'application correspondante. Une seule autorité locale peut signer les
certificats de plusieurs services ; il suffit de l'approuver une fois par
client, sous réserve que l'application cliente accepte cette autorité.

La procédure ci-dessous utilise Calibre Web comme exemple : conserver
`calibre.rpi5`, chiffrer l'accès depuis les clients et supprimer l'accès HTTP
direct à Calibre sur le port `8083`. Nginx Proxy Manager communique encore en
HTTP avec Calibre à l'intérieur d'un réseau Docker : ce trajet interne n'est
pas chiffré. Le réseau partagé `proxy-services` et l'autorité locale peuvent
ensuite servir aux autres services.

La procédure suppose que les deux stacks sont gérées séparément dans
Portainer, comme dans les exemples ci-dessus, et que Pi-hole résout déjà
`calibre.rpi5` vers `192.168.1.92`. Ne pas supprimer les volumes ni modifier
les autres services. Conserver une copie protégée des configurations des
stacks et de leurs variables avant de les modifier : elles peuvent contenir des
secrets. Chaque redéploiement peut interrompre brièvement le service concerné.

1. **Configurer le certificat.** Suivre les étapes
   [CA locale avec mkcert](/wiki/linux/system/certificats#ca-locale-avec-mkcert)
   sur Mint : créer le certificat pour `calibre.rpi5`, l'importer dans Nginx
   Proxy Manager via son interface HTTPS ou le tunnel SSH, puis le sélectionner dans l'onglet
   **SSL** du Proxy Host. Si le certificat est déjà installé et sélectionné,
   ne pas le recréer. Si le proxy utilise déjà `192.168.1.92:8083` et que ce
   port est publié, conserver cette destination jusqu'à l'étape 4. Sinon,
   connecter d'abord les deux conteneurs au réseau partagé et utiliser la
   destination de l'étape 4. Ne pas activer HSTS avant d'avoir vérifié les
   clients.

   Tester `https://calibre.rpi5/` sur Mint, puis installer le certificat
   racine public sur Android et tester dans son navigateur. Tester aussi
   `https://calibre.rpi5/opds` dans les applications OPDS utilisées :
   certaines applications Android ne font pas confiance aux CA installées
   par l'utilisateur. Ne pas supprimer l'accès direct tant que les clients
   nécessaires ne fonctionnent pas. Une exception de certificat dans un
   navigateur ne prouve pas qu'il approuve l'autorité.

2. **Déployer le réseau partagé.** Dans Portainer, ajouter à la stack Nginx
   Proxy Manager les blocs `networks` de son exemple ci-dessus, puis la
   redéployer. Portainer crée ainsi `proxy-services` automatiquement ; il
   n'est pas nécessaire de le créer à la main. Le service `app` garde aussi son
   réseau `default`, ou ses réseaux personnalisés s'il en utilise.

   Si `proxy-services` a déjà été créé séparément, vérifier qu'il s'agit du bon
   réseau avec `docker network inspect proxy-services` et le déclarer dans la
   stack Nginx Proxy Manager avec `external: true` et `name: proxy-services`,
   comme dans l'exemple Calibre ci-dessous. Ne pas supprimer un réseau utilisé.

3. **Connecter Calibre.** Dans Portainer, éditer la stack Calibre Web. Si ces
   blocs ne figurent pas déjà dans la stack, ajouter sous le service
   `calibre-web`, au même niveau que `volumes:` :

   ```yaml
       networks:
         - default
         - proxy-services
   ```

   Ajouter en fin de stack, au même niveau que `services:` :

   ```yaml
   networks:
     proxy-services:
       external: true
       name: proxy-services
   ```

   Si la stack publie déjà `8083:8083`, le conserver pour l'instant ; conserver
   aussi les autres options, puis redéployer si elle a été modifiée. Le réseau
   `default` conserve le réseau d'origine ; si la stack utilise déjà des
   réseaux personnalisés, conserver ceux-ci au lieu de les remplacer.

   Le réseau partagé appartient à la stack Nginx Proxy Manager dans cet
   exemple. Déployer celle-ci avant les stacks qui le déclarent externe ; ne
   pas supprimer son réseau tant que d'autres conteneurs l'utilisent.

4. **Faire passer Calibre par le réseau partagé.** Dans Nginx Proxy Manager,
   modifier le Proxy Host `calibre.rpi5` :

   | Paramètre             | Valeur        |
   | --------------------- | ------------- |
   | Scheme                | `http`        |
   | Forward Hostname / IP | `calibre-web` |
   | Forward Port          | `8083`        |

   Enregistrer et retester `https://calibre.rpi5/` et OPDS depuis les clients.
   Si une erreur 502 apparaît, vérifier que les deux conteneurs sont présents
   dans `docker network inspect proxy-services` et que Calibre est démarré.
   Si le port `8083` est encore publié, il reste accessible directement.

5. **Rediriger HTTP vers HTTPS.** Une fois HTTPS vérifié, activer **Force SSL**
   dans le Proxy Host. HTTP sera redirigé vers HTTPS ; la première requête HTTP
   peut toutefois être transmise en clair. Vérifier depuis Mint :

   ```sh
   curl -I http://calibre.rpi5/
   curl -I https://calibre.rpi5/
   ```

   La première réponse doit rediriger vers HTTPS, et la seconde ne doit pas
   présenter d'erreur de certificat. Vérifier également l'ouverture et la
   connexion dans le navigateur. Ne pas activer HSTS avant d'avoir vérifié tous
   les clients.

6. **Supprimer le port direct.** Seulement après ces vérifications, si le port
   est encore publié, supprimer la ligne `8083:8083` du bloc `ports:` de la
   stack Calibre Web, puis supprimer le bloc `ports:` s'il est vide et
   redéployer. L'exemple Calibre ci-dessus ne le publie déjà plus. Depuis Mint,
   vérifier que `https://calibre.rpi5/` et OPDS
   fonctionnent toujours, et que `http://192.168.1.92:8083/` n'est plus
   accessible. Par exemple :

   ```sh
   curl -I --connect-timeout 5 http://192.168.1.92:8083/
   ```

   Cette dernière commande doit échouer à se connecter ; une réponse HTTP
   signifie qu'un service écoute encore sur ce port. Retester aussi Android.
   Les anciennes URL en `http://rpi5.local:8083` ne fonctionneront plus.

En cas d'échec, rétablir le bloc suivant dans le service Calibre et redéployer :

```yaml
    ports:
      - "8083:8083"
```

Puis remettre `192.168.1.92` comme destination du Proxy Host si
nécessaire. Pour rétablir aussi l'accès HTTP par le nom, désactiver **Force
SSL**. Refaire les vérifications avant de réessayer.
Ne pas retirer le réseau partagé tant qu'un Proxy Host en dépend.

L'absence de port publié limite l'accès depuis le réseau local avec la
configuration Docker bridge standard ; les conteneurs du réseau partagé et
l'hôte peuvent toujours joindre Calibre. Vérifier aussi toute configuration de
routage Docker personnalisée avant de considérer le port isolé.

**Pour ajouter les autres services**, réutiliser `proxy-services` et Nginx
Proxy Manager sans les recréer ni redéployer le proxy pour chaque service.
Pour chacun :

1. Réutiliser la même CA locale pour générer un certificat couvrant le nom
   choisi et l'importer dans Nginx Proxy Manager. Une CA déjà approuvée sur
   un appareil n'a pas à être réinstallée pour chaque service.
2. Ajouter le nom dans Pi-hole, connecter le service web au réseau partagé en
   conservant ses réseaux existants, et configurer son Proxy Host avec le nom
   et le port internes du conteneur.
3. Tester HTTPS et les clients avant d'activer **Force SSL** pour ce Proxy Host
   et de retirer son port web publié. Conserver les ports non web nécessaires, comme
   SSH pour Forgejo ou la synchronisation pour Syncthing. Vérifier également
   les réglages propres au service, par exemple ses URL et CORS.

Les services connectés au réseau partagé peuvent communiquer entre eux ; ce
réseau n'isole pas les applications les unes des autres. N'y connecter que les
services web nécessaires, sans y ajouter leurs bases de données. Lazy Docker
n'a pas d'interface web à connecter. Pour Pi-hole en mode `host`, utiliser
l'adresse de l'hôte et son port web comme destination du proxy : ce mode ne
peut pas être combiné avec un réseau Docker supplémentaire.

#### Pi-hole et DNS local
{: .no_toc}

Pi-hole est le serveur DNS utilisé par les appareils du réseau. Il doit être
joignable sur le port DNS `53` de l'hôte. Dans son interface
(`http://192.168.1.92:8085/admin/` avec la configuration ci-dessous), ajouter
les enregistrements dans **Local DNS > DNS Records** :

| Domaine        | Adresse IP     |
| -------------- | -------------- |
| `calibre.rpi5` | `192.168.1.92` |

Tous les noms utilisés dans Nginx Proxy Manager doivent avoir un
enregistrement DNS Pi-hole qui pointe vers l'adresse IP du Raspberry Pi.
Pi-hole ne redirige pas le trafic web : il fait uniquement la résolution du
nom. C'est Nginx Proxy Manager qui choisit ensuite l'application et son port.
Les noms définis par la Livebox, comme `livebox`, ne sont pas nécessairement
connus de Pi-hole ; l'interface reste accessible par `http://192.168.1.1/`.

Le DNS suffit pour résoudre les noms : Pi-hole n'a pas besoin de fournir le
DHCP si la box peut annoncer son adresse comme serveur DNS. La configuration
ci-dessous correspond à la Livebox : Pi-hole utilise le réseau de l'hôte pour
fournir aussi le DHCP. Les adaptations possibles pour la Freebox sont
indiquées plus bas.

```yaml
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    network_mode: host
    cap_add:
      - NET_ADMIN
    environment:
      # Set the appropriate timezone for your location (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), e.g:
      TZ: 'Europe/Paris'
      FTLCONF_webserver_api_password: ${FTLCONF_webserver_api_password}
      # If using Docker's default `bridge` network setting the dns listening mode should be set to 'ALL'
      FTLCONF_dns_listeningMode: 'ALL'
      FTLCONF_dns_interface: 'eth0'
      FTLCONF_webserver_port: '8085,4435s'
    volumes:
      - ${VOLUME_PATH}:/etc/pihole
    restart: unless-stopped
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
FTLCONF_webserver_api_password="votre_mot_de_passe"
```

Le mode d'écoute `ALL` accepte les requêtes DNS sur toutes les interfaces :
ne pas exposer le port `53` à Internet. Les ports web `8085` et `4435` évitent
le conflit avec Nginx Proxy Manager sur `80` et `443`. Adapter `eth0` à
l'interface réseau du Raspberry Pi. En mode `host`, il n'y a ni bloc `ports:`
ni connexion à `proxy-services` ; pour le proxy, utiliser `192.168.1.92:8085`
comme destination HTTP.

#### DHCP et IPv6 avec la Freebox
{: .no_toc}

La Freebox reste le serveur DHCP : dans ses paramètres réseau local / DHCP,
indiquer `192.168.1.92` comme serveur DNS IPv4. Laisser le DNS secondaire vide
si possible : un autre serveur DNS peut être utilisé à la place de Pi-hole et
ne pas connaître les noms locaux. Réserver l'adresse `192.168.1.92` pour le
Raspberry Pi dans la Freebox, ou lui attribuer une adresse statique hors de la
plage DHCP. Il n'est pas nécessaire d'activer le DHCP de Pi-hole.

Si Pi-hole fournissait le DHCP avec la Livebox, le désactiver dans
**Settings > DHCP** avant d'activer celui de la Freebox : sa configuration
persiste dans son volume Docker. Le mode `host` ci-dessus peut être conservé.

Pour revenir en mode bridge si Pi-hole ne fournit plus le DHCP :

1. Dans le service `pihole`, retirer `network_mode: host`, le bloc `cap_add:`
   et les variables `FTLCONF_dns_interface` et `FTLCONF_webserver_port`.
   Conserver les autres variables et le volume de données.
2. Ajouter au service :

   ```yaml
   ports:
     - "53:53/tcp"
     - "53:53/udp"
     - "8085:80/tcp"
     - "4435:443/tcp"
   networks:
     - default
     - proxy-services
   ```

3. Ajouter à la racine de la stack, au même niveau que `services:` :

   ```yaml
   networks:
     proxy-services:
       external: true
       name: proxy-services
   ```

   Le réseau doit avoir été créé par la stack Nginx Proxy Manager. Redéployer
   Pi-hole, vérifier le DNS et l'interface web, puis modifier si nécessaire
   son Proxy Host pour utiliser `http`, `pihole`, port `80` sur le réseau
   partagé. Le port `8085` reste accessible directement sur l'hôte.

La Freebox peut également annoncer son propre DNS IPv6 aux clients, qui
risquent alors de contourner Pi-hole. Dans Freebox OS, l'option **Activer le
serveur DHCPv6** peut modifier cette annonce : sur certains réseaux, son
activation fait disparaître le DNS IPv6 affiché par Android. Le résultat
dépend du modèle, du firmware et de la configuration IPv6. Après modification,
reconnecter les clients et vérifier leurs DNS et leur connectivité IPv6. La
Freebox peut avertir que DHCPv6 dégrade la connectivité IPv6 de certains
appareils Android.

#### DHCP Pi-hole et Livebox
{: .no_toc}

La Livebox ne permet pas ici de choisir Pi-hole comme DNS distribué par son
DHCP. Pi-hole remplace donc le serveur DHCP IPv4 de la Livebox et annonce
`192.168.1.92` comme DNS aux clients.

La configuration `host` ci-dessus permet à Pi-hole de recevoir les broadcasts
DHCP du réseau local. Le simple mapping du port `67` en mode bridge ne suffit
pas pour les recevoir. Voir la
[documentation Pi-hole](https://docs.pi-hole.net/docker/dhcp/).

Avant de basculer :

1. Donner au Raspberry Pi une adresse IPv4 statique : une réservation DHCP de la
   Livebox ne suffit plus lorsque son DHCP est désactivé. Ici, `eth0` utilise
   `192.168.1.92/24` et la passerelle `192.168.1.1`, configurées dans
   NetworkManager et enregistrées dans Netplan.

   Sur ce Raspberry Pi, la connexion NetworkManager s'appelle `netplan-eth0` :

   ```sh
   sudo nmcli connection modify netplan-eth0 ipv4.method manual ipv4.addresses 192.168.1.92/24 ipv4.gateway 192.168.1.1 ipv4.dns 192.168.1.1
   sudo nmcli connection up netplan-eth0
   ```

   Adapter le nom de connexion et les adresses. La reconnexion peut couper
   temporairement SSH ; prévoir un autre accès au Raspberry Pi. Vérifier
   ensuite `ip -4 address show eth0` et `ip -4 route`.
2. Vérifier que Pi-hole fonctionne et que la plage prévue ne contient aucune
   adresse statique ni aucun bail encore actif. Ici, la Livebox distribuait
   `.10` à `.150` ; la plage Pi-hole `.151` à `.250` évite ces anciens baux
   et l'adresse statique `.92`. Adapter cette plage à son réseau.
3. Dans l'interface de la Livebox, onglet **DHCP**, désactiver son serveur DHCP
   et enregistrer. Dans **Settings > DHCP** de Pi-hole, activer le serveur DHCP
   et configurer :

   | Paramètre  | Valeur          |
   | ---------- | --------------- |
   | Début      | `192.168.1.151` |
   | Fin        | `192.168.1.250` |
   | Passerelle | `192.168.1.1`   |
   | Masque     | `255.255.255.0` |

   Laisser l'option IPv6 de Pi-hole désactivée dans la configuration décrite
   ci-dessous.

Ne pas laisser les deux serveurs DHCP actifs simultanément. En cas de problème,
désactiver celui de Pi-hole avant de réactiver celui de la Livebox. Si la
Livebox reprend le DHCP, réserver à nouveau l'adresse du Raspberry Pi ou
l'exclure de sa plage afin d'éviter un conflit. Tant que Pi-hole est arrêté,
les clients ne peuvent pas obtenir de nouveaux baux ni utiliser son DNS.

#### IPv6 et Livebox
{: .no_toc}

La Livebox peut annoncer son propre DNS IPv6. Un appareil peut alors
contourner Pi-hole et ne pas trouver un nom local comme `calibre.rpi5`, même
si Pi-hole est bien distribué comme DNS IPv4. Activer IPv6 dans Pi-hole
n'empêche pas la Livebox d'annoncer son propre DNS.

Dans mon installation, j'ai désactivé **Activer la connectivité IPv6** dans
l'onglet **IPv6** de la Livebox et laissé **IPv6 support (SLAAC + RA)**
désactivé dans Pi-hole. Cela supprime la connectivité IPv6 vers Internet ;
la réactiver si un service en a besoin. Pour conserver IPv6 et Pi-hole sur
tout le réseau, il faut pouvoir contrôler les DNS annoncés par le routeur ou
configurer les clients individuellement. Un DNS privé Android ou DNS sécurisé
du navigateur peut aussi contourner Pi-hole indépendamment d'IPv6.

Un VPN sur le Raspberry Pi peut également bloquer les requêtes DNS sortantes
de Pi-hole. Si les noms locaux fonctionnent mais que les noms publics échouent,
vérifier les journaux Pi-hole et la configuration du VPN avant de modifier son
pare-feu ou son coupe-circuit.

#### Renouveler le réseau sur les hôtes clients
{: .no_toc}

Après avoir modifié les paramètres DHCP/DNS, les appareils doivent récupérer la
nouvelle configuration. Le plus simple est par le gestionnaire de réseau de la distrib. Sinon, en ligne de commande, il faut: 

Identifier la connexion active :

```sh
nmcli -f NAME,DEVICE connection show --active
```

Exemple de sortie:

```sh
NAME                  DEVICE          
Connexion Ethernet 1  enxa84a6391096a 
docker0               docker0         
lo                    lo              
lxcbr0                lxcbr0          
veth7372412           veth7372412     
virbr0                virbr0 
```

Dans cet exemple, la connexion active est `Connexion Ethernet 1` sur
l'interface `enxa84a6391096a`. La désactiver puis la réactiver demande une
nouvelle configuration DHCP :

```sh
sudo nmcli connection down id "Connexion Ethernet 1"
sudo nmcli connection up id "Connexion Ethernet 1"
```

Le nom de l'interface (`enxa84a6391096a`) n'est pas le nom à utiliser avec
`nmcli connection down/up` : ces commandes attendent le nom de la connexion,
ici `Connexion Ethernet 1`.

Vérifier ensuite que Pi-hole est bien utilisé et que le nom se résout :

```sh
nmcli -f IP4.ADDRESS,IP4.GATEWAY,IP4.DNS,DHCP4.OPTION device show enxa84a6391096a
resolvectl dns
nslookup calibre.rpi5
nslookup example.com
curl -I http://calibre.rpi5
```

Le DNS annoncé doit être `192.168.1.92` et la passerelle `192.168.1.1`.
Avec la Livebox, le serveur DHCP doit aussi être `192.168.1.92` ; avec la
Freebox, c'est l'adresse de la Freebox. Si le nom local échoue, comparer avec
`nslookup calibre.rpi5 192.168.1.92` : si seul ce dernier fonctionne, vérifier
les DNS effectivement utilisés par le client.

### Monter un disque externe avant de lancer docker

J'utilise un disque externe pour stocker les données des services Docker. Le disque doit être monté **avant** `docker.service`. Un script automatise les unités `.mount` et le *drop-in* `docker.service` (`After=` / `Requires=`).

Pour comprendre les dépendances entre un service et un montage, ainsi que les commandes systemd usuelles, voir la [référence systemd](/wiki/linux/system/systemd#attendre-le-montage-dun-disque).

#### Script [docker-pre-mount-disks.sh](../../scripts/docker-pre-mount-disks.sh)
{: .no_toc}

```sh
chmod +x docker-pre-mount-disks.sh
sudo ./docker-pre-mount-disks.sh          # menu interactif
sudo ./docker-pre-mount-disks.sh list
sudo ./docker-pre-mount-disks.sh add      # liste + numéro ; chemin [défaut = montage actuel]
sudo ./docker-pre-mount-disks.sh remove   # liste des unités avec détail, puis numéro
```

- **État** : liste des unités dans `/etc/docker/pre-mount-disks.units` ; *drop-in* Docker : `/etc/systemd/system/docker.service.d/10-docker-pre-mount-disks.conf`.
- **add** : liste les volumes avec UUID/FSTYPE (via `lsblk -P`) ; tu choisis le **numéro** (ou `0` pour saisir l'UUID à la main). Le point de montage est demandé avec le **chemin actuel** (`MOUNTPOINT`) comme défaut entre crochets si le volume est déjà monté ; **Entrée** le conserve. Le **propriétaire** propose par défaut `USER:USER`, sinon le propriétaire du répertoire ou du parent ; **Entrée** le conserve (tu peux saisir `root:root` si besoin). Puis `chown` du point de montage. Vérifie `/dev/disk/by-uuid/…`, crée l'unité `*.mount` (nom via `systemd-escape`), active le montage, régénère le *drop-in* et redémarre Docker.
- **remove** : liste numérotée avec les colonnes **Where / What / état** (où / quoi / état) pour chaque unité, puis choix du numéro.
- Après une réinstall, il suffit de **remettre le script** et, si les fichiers système ont sauté, de refaire **add** pour chaque disque (mêmes UUID et chemins).

Vérification après redémarrage :

```sh
sudo systemctl status media-…-.mount
sudo systemctl status docker
```

#### Référence manuelle (sans script)
{: .no_toc}

Procédure :

- Identifier l'UUID du disque USB :

  ```sh
  lsblk -o NAME,UUID,MOUNTPOINT
  ```

  - Notez l'UUID du disque correspondant.

- Créer un fichier d'unité systemd `.mount` pour gérer le montage du disque :  

  ```sh
  sudo nano /etc/systemd/system/media-myuser-MyDiskLabel.mount
  ```

  - Y insérer le contenu suivant, en remplaçant `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` par l'UUID du disque :  

    ```toml
    [Unit]  
    Description=Montage du disque USB MyDiskLabel  
    Before=docker.service  

    [Mount]  
    What=/dev/disk/by-uuid/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  
    Where=/media/myuser/MyDiskLabel  
    Type=ext4  
    Options=defaults  

    [Install]  
    WantedBy=multi-user.target
    ```

- Créer le répertoire de montage :  

   ```sh
   sudo mkdir -p /media/myuser/MyDiskLabel
   sudo chown myuser:myuser /media/myuser/MyDiskLabel
   ```

- Recharger la configuration de `systemd` et activer l'unité :

   ```sh
   sudo systemctl daemon-reload
   sudo systemctl enable media-myuser-MyDiskLabel.mount
   sudo systemctl start media-myuser-MyDiskLabel.mount
  ```

- Vérifier que le montage fonctionne :

   ```sh
   sudo systemctl status media-myuser-MyDiskLabel.mount
   ls /media/myuser/MyDiskLabel
  ```

- Configurer Docker pour attendre le montage :  

   ```sh
   sudo systemctl edit docker.service
   ```

  - Ajouter les lignes suivantes :  

      ```toml
      [Unit]  
      After=media-myuser-MyDiskLabel.mount  
      Requires=media-myuser-MyDiskLabel.mount  
      ```

  - Pour plusieurs disques, les séparer par un espace dans `After=` et `Requires=`.

      ```toml
      [Unit]
      After=media-myuser-MyDiskLabel.mount media-myuser-MySecondDisk.mount
      Requires=media-myuser-MyDiskLabel.mount media-myuser-MySecondDisk.mount
      ```

- Enregistrer le fichier, recharger systemd et redémarrer Docker :

    ```sh
   sudo systemctl daemon-reload  
   sudo systemctl restart docker
   ```

- Redémarrer le Raspberry Pi et vérifier que :

  - le disque est monté sur `/media/myuser/MyDiskLabel` ;
  - Docker démarre correctement après le montage :

    ```sh
    sudo systemctl status media-myuser-MyDiskLabel.mount
    sudo systemctl status docker
    ```

(voir [systemd.mount](https://www.freedesktop.org/software/systemd/man/systemd.mount.html)).
