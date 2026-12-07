---
layout: content
---

# Forgejo

[Retour à Docker](/wiki/docker)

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

## Accès web HTTPS et Git en SSH

L'interface web et Git en HTTPS passent par Nginx Proxy Manager. Git en SSH
reste indépendant et utilise le port `2222` directement ; conserver ce port
publié. L'exemple ne publie pas le port web `3000`.

1. Pour le web, ajouter par exemple `forgejo.rpi5` dans Pi-hole, créer son
   certificat et configurer son Proxy Host vers `http://forgejo:3000` : voir
   la [procédure HTTPS](/wiki/docker/https).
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
