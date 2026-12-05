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
    ports:
      - "9443:9443"
```

Avec fichier `.env` :

```ini
  VOLUME_PATH="/chemin/avec des espaces"
```

- Naviguer vers [https://localhost:9443](https://localhost:9443) et suivre la procédure d'installation. Le certificat auto-signé par défaut peut provoquer un avertissement : voir [certificats et HTTPS](/wiki/linux/system/certificats).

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
      - 3000:3000
```

Avec fichier `.env` :

```ini
  VOLUME_PATH="/chemin/avec des espaces"
```

#### Se connecter aux repos git avec `ssh`
{: .no_toc}

1. **Configuration de Forgejo**

   - Modifier le fichier `/data/gitea/conf/app.ini` pour activer le serveur SSH intégré de Forgejo sur le port 2222:

     ```ini
     [server]
     DOMAIN = rpi5.local
     SSH_DOMAIN = rpi5.local
     START_SSH_SERVER = true
     SSH_LISTEN_PORT = 2222
     ```

   - Modifier le fichier `docker-compose.yml` pour exposer le port 2222:

      ```yaml
      ports:
        - "3000:3000"
        - "2222:2222"
      ```

   - Redémarrer le conteneur Docker pour prendre en compte la nouvelle configuration.

1. **Configuration du client SSH**

   - Créer l'hôte `forgejo` dans `~/.ssh/config` sur la machine cliente :

      ```config
      # Pour Git/Forgejo (git@rpi5.local)
      Host forgejo
        HostName rpi5.local
        User git
        Port 2222
      ```

   - Changer l'URL du remote Git :

     ```bash
     git remote set-url origin git@forgejo:phramusca/taratata-downloader.git
     ```

   - Ajouter la clé publique du client dans l'interface web Forgejo (Settings > SSH Keys).

   - Tester la connexion SSH :

      ```bash
      ssh git@rpi5.local -p 2222
      ```

      ou

      ```bash
      ssh git@forgejo
      ```

     Ce qui doit donner un message du genre:

      ```text
      PTY allocation request failed on channel 0
      Hi there, xxxxxx! You've successfully authenticated with the key named yyyyy, but Forgejo does not provide shell access.
      If this is unexpected, please log in with password and setup Forgejo under another user.
      Connection to rpi5.local closed.
      ```

   - Tester les commandes Git (`git fetch`, `git pull`, `git push`, ...) qui doivent fonctionner sans demander de mot de passe.

### Lazy Docker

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
    image: rommapp/romm:3.7.3
    container_name: romm
    restart: unless-stopped
    environment:
      - DB_HOST=romm-db
      - DB_NAME=romm # doit correspondre à MYSQL_DATABASE dans MariaDB
      - DB_USER=romm-user # doit correspondre à MYSQL_USER dans MariaDB
      - DB_PASSWD=${DB_PASSWD} # doit correspondre à MYSQL_PASSWORD dans MariaDB
      - ROMM_AUTH_SECRET_KEY=${ROMM_AUTH_SECRET_KEY} # clé : openssl rand -hex 32
      - IGDB_CLIENT_ID=${IGDB_CLIENT_ID} # créer un ID et un secret sur IGDB
      - IGDB_CLIENT_SECRET=${IGDB_CLIENT_SECRET} # https://api-docs.igdb.com/#account-creation
      - MOBYGAMES_API_KEY=${MOBYGAMES_API_KEY} # https://www.mobygames.com/info/api/
      - STEAMGRIDDB_API_KEY=${STEAMGRIDDB_API_KEY} # https://github.com/rommapp/romm/wiki/Generate-API-Keys#steamgriddb
    volumes:
      - ${VOLUME_PATH}/cache/romm_resources:/romm/resources # ressources IGDB (jaquettes, captures, etc.)
      - ${VOLUME_PATH}/cache/romm_redis_data:/redis-data # cache pour les tâches en arrière-plan
      - ${VOLUME_PATH}/library:/romm/library # bibliothèque de jeux
      - ${VOLUME_PATH}/assets:/romm/assets # sauvegardes et états uploadés, etc.
      - ${VOLUME_PATH}/config:/romm/config # répertoire du config.yml
    ports:
      - 80:8080
    depends_on:
      - romm-db

  romm-db:
    image: linuxserver/mariadb:10.11.8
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
```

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
```

### Calibre Web

[https://github.com/janeczku/calibre-web](https://github.com/janeczku/calibre-web)

```yaml
services:
  calibre-web:
    image: linuxserver/calibre-web
    container_name: calibre-web
    ports:
      - 8083:8083
    volumes:
      - ${VOLUME_PATH}/books:/app/calibre-web/books
      - ${VOLUME_PATH}/config:/config
    restart: unless-stopped
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
```

Pour tester HTTPS et supprimer l'accès HTTP direct depuis le réseau local,
voir la [procédure Calibre Web](#test-https-pour-calibre-web).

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
    ports:
      - 7700:7700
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
    ports:
      - "8090:8090"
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
    ports:
      - "${WANDERER_WEB_PORT:-3000}:3000"
    networks:
      - wanderer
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
```

Fichier `.env` ([dépôt](https://github.com/open-wanderer/wanderer), [documentation](https://wanderer.to/welcome)) :

```ini
# Chemin des données de Wanderer
WANDERER_DATA_DIR="/chemin/vers/données/wanderer"

# Application version : "latest" ou "v1.0.0" (ou autre tag du dépôt)
APP_VERSION=latest

# URL exacte dans le navigateur : protocole + hôte + port, sinon erreurs CORS.
# WANDERER_ORIGIN=http://localhost:3000
# Port sur l'hôte pour l'interface web. Doit être cohérent avec WANDERER_ORIGIN.
# WANDERER_WEB_PORT=3000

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
    ports:
      - "9080:9080"
    volumes:
      - ${VOLUME_PATH}/recipes:/recipes
    environment:
      COOK_CORS_ORIGIN: http://rpi5.local:9080
    restart: unless-stopped
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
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
      - 8384:8384
      - 22000:22000/tcp
      - 22000:22000/udp
      - 21027:21027/udp
    restart: unless-stopped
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
`443` de l'hôte. Les applications peuvent continuer à utiliser leurs ports
actuels (par exemple `8082` pour RomM), mais ces ports ne sont plus nécessaires
dans l'URL des clients.

```yaml
services:
  app:
    image: 'jc21/nginx-proxy-manager:2.15.1'
    restart: unless-stopped
    ports:
      # These ports are in format <host-port>:<container-port>
      - '80:80' # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81' # Admin Web Port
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
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
```

Après le déploiement, l'interface d'administration est disponible sur
`http://rpi5.local:81`. Dans **Hosts > Proxy Hosts**, ajouter par exemple :

| Domain Names   | Scheme | Forward Host   | Forward Port |
| -------------- | ------ | -------------- | -----------: |
| `calibre.rpi5` | `http` | `192.168.1.92` |       `8083` |

Activer **Websockets Support** si l'application en a besoin. Pour les autres
applications, ajouter un proxy host avec le même principe, en utilisant le
port et le protocole de chaque application. Sans certificat HTTPS configuré,
utiliser par exemple `http://calibre.rpi5/`. Pour configurer HTTPS avec un
certificat local ou Let's Encrypt, voir [certificats et HTTPS](/wiki/linux/system/certificats).

Ne pas exposer le port `81` sur Internet. Il sert uniquement à administrer
Nginx Proxy Manager depuis le réseau local.

#### Test HTTPS pour Calibre Web
{: .no_toc}

Objectif : conserver `calibre.rpi5`, chiffrer l'accès depuis les clients et
supprimer l'accès HTTP direct à Calibre sur le port `8083`. Nginx Proxy
Manager communique encore en HTTP avec Calibre à l'intérieur d'un réseau
Docker : ce trajet interne n'est pas chiffré.

Calibre est le premier service à migrer : la même autorité locale, Nginx Proxy
Manager et le réseau partagé `proxy-services` pourront ensuite servir aux
autres applications. Chaque service garde son propre Proxy Host et doit être
testé séparément.

La procédure suppose que les deux stacks sont gérées séparément dans
Portainer, comme dans les exemples ci-dessus, et que Pi-hole résout déjà
`calibre.rpi5` vers `192.168.1.92`. Ne pas supprimer les volumes ni modifier
les autres services. Conserver une copie protégée des configurations des
stacks et de leurs variables avant de les modifier : elles peuvent contenir des
secrets. Chaque redéploiement peut interrompre brièvement le service concerné.

1. **Créer et tester le certificat.** Suivre les étapes
   [CA locale avec mkcert](/wiki/linux/system/certificats#ca-locale-avec-mkcert)
   sur Mint : créer le certificat pour `calibre.rpi5`, l'importer dans Nginx
   Proxy Manager via le tunnel SSH, puis le sélectionner dans l'onglet
   **SSL** du Proxy Host. Pour l'instant, conserver `192.168.1.92:8083`
   comme destination et laisser **Force SSL** et HSTS désactivés.

   Tester `https://calibre.rpi5/` sur Mint, puis installer le certificat
   racine public sur Android et tester dans son navigateur. Tester aussi
   `https://calibre.rpi5/opds` dans les applications OPDS utilisées :
   certaines applications Android ne font pas confiance aux CA installées
   par l'utilisateur. Ne pas supprimer l'accès direct tant que les clients
   nécessaires ne fonctionnent pas.

2. **Créer un réseau partagé.** Sur le Raspberry Pi, créer une fois un réseau
   bridge Docker :

   ```sh
   docker network create proxy-services
   ```

   S'il existe déjà, vérifier qu'il s'agit bien du réseau voulu avec
   `docker network inspect proxy-services` ; ne pas le supprimer s'il est
   utilisé. Ce réseau permettra aux deux conteneurs de se joindre par leur
   nom sans publier le port Calibre.

3. **Connecter les deux stacks.** Dans Portainer, éditer d'abord la stack
   Calibre Web. Ajouter sous le service `calibre-web`, au même niveau que
   `ports:` :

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

   Conserver pour l'instant le bloc `ports:` avec `8083:8083` et toutes les autres
   options, puis redéployer la stack. Dans la stack Nginx Proxy Manager,
   ajouter les mêmes blocs sous le service `app` et en fin de stack, puis
   redéployer. Adapter le nom du service s'il diffère dans Portainer. Le réseau
   `default` conserve le réseau d'origine de chaque stack ; si une stack
   utilise déjà des réseaux personnalisés, conserver ceux-ci au lieu de les
   remplacer.

4. **Faire passer Calibre par le réseau partagé.** Dans Nginx Proxy Manager,
   modifier le Proxy Host `calibre.rpi5` :

   | Paramètre | Valeur |
   | --------- | ------ |
   | Scheme | `http` |
   | Forward Hostname / IP | `calibre-web` |
   | Forward Port | `8083` |

   Enregistrer et retester `https://calibre.rpi5/` et OPDS depuis les clients.
   Si une erreur 502 apparaît, vérifier que les deux conteneurs sont présents
   dans `docker network inspect proxy-services` et que Calibre est démarré.
   Le port `8083` est encore accessible directement pendant ce test.

5. **Bloquer l'accès HTTP au Proxy Host.** Une fois HTTPS vérifié, ajouter dans
   l'onglet **Advanced** du Proxy Host :

   ```nginx
   if ($scheme = http) {
       return 403;
   }
   ```

   Enregistrer en laissant **Force SSL** désactivé : HTTP répondra par une
   erreur plutôt que d'afficher Calibre ou de rediriger. Le port `80` reste
   ouvert pour les autres Proxy Hosts ; cette règle ne s'applique qu'à
   `calibre.rpi5`. Vérifier depuis Mint :

   ```sh
   curl -I http://calibre.rpi5/
   curl -I https://calibre.rpi5/
   ```

   La première réponse doit être `403`, et la seconde ne doit pas présenter
   d'erreur de certificat. Vérifier également l'ouverture et la connexion dans
   le navigateur. Ne pas activer HSTS pendant le test.

6. **Supprimer le port direct.** Seulement après ces vérifications, supprimer
   la ligne `8083:8083` du bloc `ports:` de la stack Calibre Web, puis
   supprimer le bloc `ports:` s'il est vide et
   redéployer. Depuis Mint, vérifier que `https://calibre.rpi5/` et OPDS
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
nécessaire. Pour rétablir aussi l'accès HTTP par le nom, retirer la règle
`return 403` dans **Advanced**. Refaire les vérifications avant de réessayer.
Ne pas retirer le réseau partagé tant qu'un Proxy Host en dépend.

L'absence de port publié limite l'accès depuis le réseau local avec la
configuration Docker bridge standard ; les conteneurs du réseau partagé et
l'hôte peuvent toujours joindre Calibre. Vérifier aussi toute configuration de
routage Docker personnalisée avant de considérer le port isolé.

**Pour les autres services**, réutiliser `proxy-services` sans le recréer.
Pour chacun :

1. Réutiliser la même CA locale pour générer un certificat couvrant le nom
   choisi et l'importer dans Nginx Proxy Manager. Une CA déjà approuvée sur
   un appareil n'a pas à être réinstallée pour chaque service.
2. Ajouter le nom dans Pi-hole, connecter le service web au réseau partagé en
   conservant ses réseaux existants, et configurer son Proxy Host avec le nom
   et le port internes du conteneur.
3. Tester HTTPS et les clients avant de bloquer HTTP pour ce Proxy Host et de
   retirer son port web publié. Conserver les ports non web nécessaires, comme
   SSH pour Forgejo ou la synchronisation pour Syncthing. Vérifier également
   les réglages propres au service, par exemple ses URL et CORS.

Les services connectés au réseau partagé peuvent communiquer entre eux ; ce
réseau n'isole pas les applications les unes des autres. N'y connecter que les
services web nécessaires, sans y ajouter leurs bases de données.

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
DHCP si la box peut annoncer son adresse comme serveur DNS. Le service ci-dessous
utilise le réseau Docker bridge pour le DNS. Avec la Livebox, il faut l'adapter
pour que Pi-hole fournisse aussi le DHCP, comme indiqué plus bas.

```yaml
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      # DNS Ports
      - "53:53/tcp"
      - "53:53/udp"
       # Default HTTP Port
      - "8085:80/tcp"
       # Default HTTPs Port. FTL will generate a self-signed certificate
      - "4435:443/tcp"
    environment:
      # Set the appropriate timezone for your location (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), e.g:
      TZ: 'Europe/Paris'
      FTLCONF_webserver_api_password: ${FTLCONF_webserver_api_password}
      FTLCONF_dns_listeningMode: 'ALL'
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
le conflit avec Nginx Proxy Manager sur `80` et `443`.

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
persiste dans son volume Docker. Le mode `host` peut être conservé, ou remplacé
par le mode bridge ci-dessus.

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

Pour que Pi-hole reçoive les broadcasts DHCP du réseau local, remplacer le
bloc `ports:` de son service Docker ci-dessus par :

```yaml
    network_mode: host
    cap_add:
      - NET_ADMIN
```

Ajouter également dans `environment:` :

```yaml
      FTLCONF_dns_interface: 'eth0'
      FTLCONF_webserver_port: '8085,4435s'
```

Adapter `eth0` à l'interface réseau du Raspberry Pi. En mode `host`, Pi-hole
utilise directement les ports de l'hôte ; ses ports web doivent donc éviter
ceux de Nginx Proxy Manager. Le simple mapping du port `67` en mode bridge
ne suffit pas pour recevoir les broadcasts DHCP. Voir la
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

   | Paramètre | Valeur |
   | --------- | ------ |
   | Début | `192.168.1.151` |
   | Fin | `192.168.1.250` |
   | Passerelle | `192.168.1.1` |
   | Masque | `255.255.255.0` |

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
