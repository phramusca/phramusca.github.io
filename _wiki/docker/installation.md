---
layout: content
---

# Installation de Docker

[Retour à Docker](/wiki/docker)

Installation depuis la [liste des logiciels](/wiki/linux/soft#category-6-programmation)

- Puis, ajouter l'utilisateur au groupe docker (pour éviter d'utiliser `sudo` à chaque commande docker)

  ```shell
  sudo usermod -aG docker $USER
  ```

  > ⚠️ **Important** : Il faut se déconnecter et se reconnecter (ou redémarrer) pour que les changements de groupe prennent effet.

- Voir la version de docker

  ```shell
  docker --version
  ```

## Sinon, manuellement

- Ajouter la clé GPG de Docker

  ```shell
  sudo install -m 0755 -d /etc/apt/keyrings
  ```

  ```shell
  curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  ```

  ```shell
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
  ```

- Ajouter le dépôt Docker (choisir **une** ligne selon la base — voir [la doc officielle](https://docs.docker.com/engine/install/)) :

  Debian / Raspberry Pi OS :

  ```shell
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  ```

  Ubuntu / Linux Mint :

  ```shell
  echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  ```

- Mettre à jour les dépôts et installer la **version courante** du dépôt (moteur + CLI + containerd ; plugins optionnels)

  ```shell
  sudo apt-get update
  sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  ```

- Démarrer Docker

  ```shell
  sudo systemctl start docker
  ```

  ```shell
  sudo systemctl enable docker
  ```

- Ajouter l'utilisateur au groupe docker (pour éviter d'utiliser `sudo` à chaque commande docker)

  ```shell
  sudo usermod -aG docker $USER
  ```

  > ⚠️ **Important** : Il faut se déconnecter et se reconnecter (ou redémarrer) pour que les changements de groupe prennent effet.

- Voir la version de docker

  ```shell
  docker --version
  ```

## Suppression

```shell
# Arrêter Docker
sudo systemctl stop docker
sudo systemctl stop docker.socket

# Désinstaller Docker et ses dépendances
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Supprimer les fichiers de configuration et données
# /!\ Ne pas supprimer si vous voulez garder les volumes, ...
# sudo rm -rf /var/lib/docker
# sudo rm -rf /var/lib/containerd
# sudo rm -rf /etc/docker
```
