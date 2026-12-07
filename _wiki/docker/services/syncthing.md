---
layout: content
---

# Syncthing

[Retour à Docker](/wiki/docker)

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
