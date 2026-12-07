---
layout: content
---

# Monter un disque externe avant de lancer Docker

[Retour à Docker](/wiki/docker)

J'utilise un disque externe pour stocker les données des services Docker. Le disque doit être monté **avant** `docker.service`. Un script automatise les unités `.mount` et le *drop-in* `docker.service` (`After=` / `Requires=`).

Pour comprendre les dépendances entre un service et un montage, ainsi que les commandes systemd usuelles, voir la [référence systemd](/wiki/linux/system/systemd#attendre-le-montage-dun-disque).

## Script [docker-pre-mount-disks.sh](/scripts/docker-pre-mount-disks.sh)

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

## Référence manuelle (sans script)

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
