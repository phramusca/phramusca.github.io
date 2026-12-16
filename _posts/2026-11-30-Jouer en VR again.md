---
layout: content
excerpt: Jouer en VR avec un casque Meta Quest 2 et un volant ThrusthMaster T150, à l'aide de WiVRn
title: Jouer sur PC Linux en VR avec un Quest 2 (WiVRn) et un volant
---

# Jouer en VR sur Steam sous Linux avec un Quest 2 (et un volant)

J'avais déjà testé [SteamVR et ALVR](../../../2025/03/07/Jouer-en-VR), mais j'ai eu beaucoup de problèmes avec la dernière version.

J'ai donc testé `WiVRn` qui **fonctionne bien mieux** et est **beaucoup plus simple à installer** que `ALVR`.

## Installation

Pas besoin de SteamVR pour WiVRn car celui-ci remplace à la fois ALVR et SteamVR.

- [Installer Steam](https://store.steampowered.com/about/), créer un compte, ...
  - Installer un jeu ou appli compatible VR, voir [les jeux](#les-jeux)
- [Installer WiVRn](https://github.com/WiVRn/WiVRn#pc-serverdashboard) sur le PC
  - Le PPA n'étant pas disponible pour ma version de Mint, j'ai utilisé le flatpak.

- Installer WiVRn sur le Quest 2
  - Simplement depuis le [Meta Store](https://www.meta.com/fr-fr/experiences/wivrn/7959676140827574/)
  - Ensuite, lancer l'application sur le casque, suivre l'assistant et se connecter au PC.

## Lancer un jeu  

- Lancer `WiVRn` et `Steam` sur le PC.
- Mettre le casque, lancer `WiVRn` et choisir un jeu.

> Bien penser à :
>
> - **Régler la sortie audio** et le micro de Linux vers le casque
> - **Rajouter l'option de lancement aux jeux Steam**, come indiqué dans l'interface de WiVRn.
>
> Pour mettre à jour la liste des jeux dans WiVRn sur le casque, il faut redémarrer WinVR et Steam sur le PC !

### Les jeux

Voici les jeux que j'ai pu essayer

Se référer à la base [protondb.com](https://www.protondb.com) pour connaitre la compatibilité pour d'autres jeux.

|                                                                             |                                             |                                          |
| --------------------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------- |
| [Adventure Climb VR](https://www.protondb.com/app/1040430) `Gratuit`        | Escalade, sympa                             | ✅                                       |
| [Arizona Sunshine VR Remake](https://www.protondb.com/app/2897700)          | Du bon shoot de zombies                     | ✅                                       |
| [Arizona Sunshine VR 2](https://www.protondb.com/app/1540210)               | Encore plus de zombies                      | ✅                                       |
| [Bootstrap Island](https://www.protondb.com/app/1942110) `Demo`             | Survie sur une île déserte. Original        | ✅                                       |
| [Creed: Rise to Glory](https://www.protondb.com/app/804490)                 | Boxe, sympa                                 | ✅                                       |
| [DiRT Rally 2.0](https://www.protondb.com/app/690790)                       | Rallye, top avec un volant !                | ✅                                       |
| [Epic Roller Coasters](https://www.protondb.com/app/787790) `Gratuit`       | Roller Coaster                              | ✅                                       |
| [Google Earth VR](https://www.protondb.com/app/348250) `Gratuit`            | La terre vue du ciel                        | ✅                                       |
| [Half-Life Alyx](https://www.protondb.com/app/546560)                       | Excellent                                   | ✅ [⚠️ *](#half-life-alyx)             |
| [KartKraft](https://www.protondb.com/app/406350)                            | Pleins de soucis (centrage, commandes, ...) | ⚠️                                     |
| [Maestro](https://www.protondb.com/app/2701700) `Demo`                      | Jeu de rythme original                      | ✅                                       |
| [RaceRoom Racing Experience](https://www.protondb.com/app/211500) `Gratuit` | Simulation de course                        | ✅ [⚠️ *](#raceroom-racing-experience) |
| [Star Wars: Squadrons](https://www.protondb.com/app/1222730)                | Jeu Clavier/Souris ou manette               | ✅                                     |
| [The Lab](https://www.protondb.com/app/450390) `Gratuit`                    | Expérience VR                               | ✅                                       |

Contexte matériel et logiciel:

- Linux Mint 21.2
- WiVRn 26.11
- Steam (1794536281)
- Nvidia GPU (nvidia-driver-595-open)
- Quest 2
- Thrustmaster T150

#### Half-Life Alyx

Workaround pour faire fonctionner les sous-titres trouvé sur [protondb](https://www.protondb.com/app/546560):

Il faut créer 2 liens symboliques entièrement en minuscule, car le jeu s'attend à ça.

- Passer le dossier Steam en minuscule

```bash
ln -sv ~/.local/share/Steam ~/.local/share/steam
```

- Passer le dossier du jeu en minuscule aussi

  ```bash
  ln -sv /path/to/steamapps/common/Half-Life\ Alyx /path/to/steamapps/common/half-life\ alyx
  ```

  - Dans mon cas:

  ```bash
  ln -sv /steam-games/steamapps/common/Half-Life\ Alyx /steam-games/steamapps/common/half-life\ alyx
  ```

#### RaceRoom Racing Experience

- Dans Steam, choisir l'option "Lancer RaceRoom (VR) with DXVK en mode OpenXR" et connecter le casque (sinon erreur OpenXR -51).
- Pour lancer le jeu depuis le casque, créer `~/.local/share/applications/RaceRoom-WiVRn.desktop` (Steam ne le reconnaît pas comme jeu VR):

    ```ini
    [Desktop Entry]
    Name=RaceRoom Racing Experience (VR)
    Comment=Lancer RaceRoom depuis le menu WiVRn
    Exec=steam steam://rungameid/211500
    Icon=steam_icon_211500
    Terminal=false
    Type=Application
    Categories=Game;X-WiVRn-VR; 
    ```

- Une fois le jeu lancé, il faut configurer un minimum de choses:
  - Gameplay / System / Language
  - Gameplay / VR
    - Distance et taille du menu VR: les réglages sont surprenants mais permettent de voir le menu correctement.
    - Assigner un bouton pour "RAZ Position" ! Indispensable pour se repositionner correctement dans le jeu.
  - Commandes / Assistant de configuration
  - Commandes / Assignation des touches

### Volant

Le ThrusthMaster T150ThrusthMaster T150 doit être en mode `PS3` pour fonctionner sous PC.

[Oversteer](/wiki/linux/soft#category-0-accessoires) permet de gérer un volant sous Linux grâce aux fonctions de son pilote. Il ne fournit pas le pilote : le volant doit déjà être pris en charge par Linux.
