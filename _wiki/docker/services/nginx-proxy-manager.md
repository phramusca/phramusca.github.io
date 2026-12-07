---
layout: content
---

# Nginx Proxy Manager

[Retour à Docker](/wiki/docker)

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

Destinations correspondant aux exemples des pages Docker :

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
