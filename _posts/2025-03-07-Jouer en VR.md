---
layout: content
excerpt: Jouer en VR avec un casque Meta Quest 2 et un volant ThrusthMaster T150, à l'aide de SteamVR et ALVR.
title: Jouer sur PC Linux en VR avec un Quest 2 (ALVR) et un volant
---

> ⚠️ **01/12/2026**: **ALVR ne fonctionne plus correctement** avec les dernières versions de SteamVR et du Quest 2. Il est recommandé d'utiliser WiVRn à la place.

Voir [Jouer en VR sur Steam again avec WiVRn](../../../2026/11/30/Jouer-en-VR-again)

Configuration qui a fini par fonctionner à peu près : Linux Mint 22.3, Quest 2, RTX 4060, pilote NVIDIA 595.99.02, `ALVR nightly 21.0.0-dev14 du 21 octobre 2026`, avec la `résolution SteamVR à 50 %`. Creed fonctionnait bien et Arizona Sunshine Remake correctement, mais d’autres jeux restaient problématiques.

- **Bug principal** : erreur SteamVR 303. L’image suivait les mouvements de la tête au lieu de rester stable et le suivi ne fonctionnait pas correctement. ALVR renommait le compositeur en vrcompositor.real, ce que les versions récentes de SteamVR ne reconnaissaient plus. Le [correctif #3348](https://github.com/alvr-org/ALVR/pull/3348) est fusionné depuis le 10 août 2026, mais toujours absent de la dernière stable 20.14.1 au moment de cette vérification.

- **Autre problème distinct** : la mémoire vidéo. Certains jeux provoquaient des écrans noirs ou des échecs de l’encodeur ; la VRAM était descendue à 30 Mo libres sur 8 Go pendant un chargement. Les tests NVENC ont pourtant réussi hors jeu.

# Jouer en VR sur Steam

Comment jouer en VR sur Linux avec un casque Meta Quest 2 et un volant ThrusthMaster T150, à l'aide de SteamVR et ALVR.

Ce post est inspiré de ce [post reddit](https://www.reddit.com/r/linux_gaming/comments/1apuds8/my_setup_experience_with_meta_quest_2_on_linux/?tl=fr).

## Installation

- [Installer Steam](https://store.steampowered.com/about/), créer un compte, ...
  - Installer [SteamVR](https://store.steampowered.com/app/250820/SteamVR/?l=french)
  - Installer un jeu ou appli compatible VR, voir [les jeux](#les-jeux)
- Installer [ALVR](https://github.com/alvr-org/ALVR) sur le PC
  - ( Au besoin: [Installation Guide](https://github.com/alvr-org/ALVR/wiki/Installation-guide) et [Troubleshooting](https://github.com/alvr-org/ALVR/wiki/Linux-Troubleshooting) )
  - Télécharger [alvr_launcher_linux.tar.gz](https://github.com/alvr-org/ALVR/releases/latest/download/alvr_launcher_linux.tar.gz)
  - Dézipper
    - Dans un dossier qui ne contient que des caractères ASCII - anglais seulement - et pour lequel l'utilisateur a les droits d'écriture)
    - Pour ma part, j'ai copié `ALVR Launcher` sur le Bureau.
  - Double cliquer sur `ALVR Launcher`
    - Cliquer sur `Add version`
      - Cliquer sur `Install` (pour une installation par défaut garder `channel` et `version` tels quels)
      - Attendre la fin du téléchargement et de l'installation

- Installer ALVR sur le casque
  - Il faut d'abord activer le mode développeur pour pouvoir installer un apk:
    - [Créer une organisation](https://developer.oculus.com/manage/organizations/create/)
    - Sur l'appli Android `Meta Horizon` (téléphone ou tablette), connecter le casque (j'ai du effacer les données de l'appli pour pouvoir re-connecter le casque), Choisir `Paramètres du casque`, puis `Mode développeur` et activer le mode.
  - Ensuite, connecter le casque en USB-C (sur le casque directement, sans l'extension de batterie !) au PC.
  - Sur le casque, cliquer sur la notification `USB détécté`, puis `Autoriser` le débogage USB.
  - Sur le PC, lancer `ALVR Launcher`
    - Cliquer sur `Install APK`
    - Attendre la fin de l'installation
  - Déconnecter le casque de l'USB (plus besoin)
  - Sur le casque:
    - L'appli devrait apparaitre dans la bibliothèque, dans `Sources inconnues`
    - lancer `ALVR` si pas fait tout seul
  - Sur le PC, dans `ALVR Launcher`, cliquer sur `Launch`
    - Dans `Installation`, lancer `Run setup wizard` (surtout pour ajouter le règles de firewall), puis `Register ALVR driver`.
    - Cliquer sur `Launch SteamVR` et attendre qu'il soit lancé et connecté à ALVR
    - Dans `Devices`, un appareil devrait apparaitre dans `New Wireless Devices` (le casque doit etre actif). Cliquer sur `Trust`
  - Il faut redémarrer SteamVR pour qu'il puisse enregistrer le pilote. Ensuite, ça devrait marcher.

> Il est possible qu'il faille redemarrer le PC et ou le casque à un ou plusieurs moments, mais je ne sais plus quand...

## Lancer un jeu  

- Double cliquer sur `ALVR Launcher`
  - Cliquer sur `Launch`
  - Cliquer sur `Launch SteamVR`
- Mettre le casque et jouer
  - Le menu Oculus se fait avec la manette droite
  - Le menu SteamVR avec la gauche

> Penser à régler la sortie audio et le micro de Linux vers le casque

### Les jeux

Voici les jeux que j'ai pu essayer. Tous ne marchent pas mais seulement 2 sur 7 pour le moment.

Se référer à la base [protondb.com](https://www.protondb.com) pour connaitre la compatibilité pour d'autres jeux.

|                                                                                                     |                                  |            |
| --------------------------------------------------------------------------------------------------- | -------------------------------- | ---------- |
| Nom                                                                                                 | Description                      | Fonctionne |
| [Google Earth VR](https://store.steampowered.com/app/348250/Google_Earth_VR/)                       | Gratuit                          | ✅         |
| [Epic Roller Coasters](https://store.steampowered.com/app/787790/Epic_Roller_Coasters/)             | Gratuit                          | ✅         |
| [The Lab](https://store.steampowered.com/app/450390/The_Lab/)                                       | Gratuit                          | ✅         |
| [Adventure Climb VR](https://store.steampowered.com/app/1040430/Adventure_Climb_VR/)                | Gratuit                          | ❌         |
| [RaceRoom_Racing_Experience](https://store.steampowered.com/app/211500/RaceRoom_Racing_Experience/) | Gratuit                          | ❌         |
| [DiRT Rally 2.0](https://store.steampowered.com/app/690790/DiRT_Rally_20/)                          | Payant mais top avec un volant ! | ✅         |
| [Half-Life Alyx](#half-life-alyx)                                                                   | Payant                           | ✅         |
|                                                                                                     |                                  |            |

#### Half-Life Alyx

Workaround (fix sous-titres): <https://www.protondb.com/app/546560>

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

### Volant

Le ThrusthMaster T150ThrusthMaster T150 doit être en mode `PS3` pour fonctionner sous PC.

[Oversteer](/wiki/linux/soft#category-0-accessoires) permet de gérer un volant sous Linux grâce aux fonctions de son pilote. Il ne fournit pas le pilote : le volant doit déjà être pris en charge par Linux.
