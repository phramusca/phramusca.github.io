---
layout: content
---

# Romm

[Retour à Docker](/wiki/docker)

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
