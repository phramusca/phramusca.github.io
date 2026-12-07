---
layout: content
---

# Wanderer

[Retour à Docker](/wiki/docker)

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
