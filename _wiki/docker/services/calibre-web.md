---
layout: content
---

# Calibre Web

[Retour à Docker](/wiki/docker)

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
voir la [procédure HTTPS](/wiki/docker/https).
