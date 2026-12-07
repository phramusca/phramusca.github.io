---
layout: content
---

# Accéder aux applications Docker par leur nom

[Retour à Docker](/wiki/docker)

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

Voir [Pi-hole et DNS local](/wiki/docker/services/pihole), [Nginx Proxy Manager](/wiki/docker/services/nginx-proxy-manager) et la [configuration HTTPS](/wiki/docker/https).
