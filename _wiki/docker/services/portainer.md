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

## Permissions et sauvegarde

Avec la configuration ci-dessus, Portainer tourne normalement en root et peut
créer des fichiers appartenant à root dans son dossier `/data`. Une sauvegarde
effectuée avec un utilisateur non privilégié, notamment via SSHFS, peut alors
échouer. `sudo` sur le client SSHFS ne donne pas les droits root sur le serveur.
Les fichiers de stacks et variables peuvent contenir des secrets : protéger
également leurs sauvegardes.

Pour sauvegarder la configuration de Portainer, se connecter en administrateur
et choisir **Settings > Back up Portainer > Download backup** ; l'option
**Password protect** chiffre l'archive. Elle inclut la base Portainer et les
fichiers de stacks, mais pas les données des applications. La sauvegarde
planifiée intégrée vers S3 nécessite Portainer Business Edition. Voir la
[documentation Portainer](https://docs.portainer.io/admin/settings/general#back-up-portainer).
Les données des applications doivent être sauvegardées séparément.

### Essayer Portainer avec un utilisateur non root

On peut essayer d'exécuter Portainer avec l'utilisateur du Pi pour que les
fichiers qu'il crée directement lui appartiennent. Cela ne change pas
l'utilisateur des autres conteneurs ni les fichiers qu'ils créent. Cette
configuration doit être testée : des opérations ou des fichiers créés par
d'autres processus peuvent encore nécessiter des droits différents.

1. Télécharger une sauvegarde Portainer et conserver le Compose actuel.
   Prévoir un accès de secours au Pi : Portainer sera momentanément arrêté,
   mais ses autres conteneurs ne sont pas arrêtés par cette opération.
2. Sur le Pi, relever les identifiants de l'utilisateur et du groupe du socket :

   ```sh
   id
   stat -c '%U %G %g %a %n' /var/run/docker.sock
   ```

   Sur mon Pi, `raph` utilise l'UID et le GID `1000`, et le groupe du socket
   Docker a le GID `984`. Ces valeurs dépendent de la machine.
3. Depuis le répertoire du Compose de Portainer, arrêter son conteneur :

   ```sh
   docker compose stop portainer
   ```

   Vérifier les propriétaires et permissions du dossier monté sur `/data`,
   en adaptant le chemin et l'utilisateur :

   ```sh
   sudo find /media/raph/MAXTOR/docker-volumes/portainer \
     ! -user raph -printf '%u:%g %m %p\n'
   ```

   Rendre accessibles à l'utilisateur les éléments nécessaires à Portainer.
   Par exemple, pour un fichier root identifié par la commande précédente :

   ```sh
   sudo chown raph:raph /chemin/vers/le/fichier
   ```

   Adapter le chemin et l'utilisateur, y compris pour les répertoires
   concernés ; ne pas modifier récursivement les droits d'autres services.
4. Ajouter au service `portainer` de son Compose, avec les valeurs relevées :

   ```yaml
   user: "1000:1000"
   group_add:
     - "984"
   ```

   Le groupe supplémentaire donne accès au socket Docker. Cet accès permet
   de contrôler Docker et confère des privilèges importants sur l'hôte, même
   si Portainer ne tourne pas en root.
5. Depuis le répertoire du Compose, recréer Portainer et vérifier ses journaux
   et son interface :

   ```sh
   docker compose up -d portainer
   docker logs --tail 30 portainer
   ```

   Tester la création d'une stack sans données importantes, vérifier les
   propriétaires des nouveaux fichiers et relancer la prévisualisation de la
   sauvegarde. Tester aussi les fonctionnalités nécessaires avant de compter
   sur cette configuration.

En cas d'échec, retirer `user` et `group_add`, puis relancer
`docker compose up -d portainer`. Ne pas supprimer le dossier de données.
