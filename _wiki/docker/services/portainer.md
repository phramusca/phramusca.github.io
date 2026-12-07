---
layout: content
---

# Portainer CE

[Retour à Docker](/wiki/docker)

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
