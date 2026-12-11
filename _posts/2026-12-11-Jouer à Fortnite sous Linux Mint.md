---
layout: content
excerpt: Installer Fortnite sur Linux Mint 22.3, configurer Easy Anti-Cheat et résoudre les plantages rencontrés avec une carte NVIDIA.
title: Jouer à Fortnite sous Linux Mint 22.3
---

# Jouer à Fortnite sous Linux Mint 22.3

Fortnite est maintenant disponible sous Linux, en **bêta** (Source : [Fortnite est jouable en bêta sur Linux, mais pas sur le Steam Deck — Korben](https://korben.info/fortnite-est-jouable-en-beta-sur-linux-mais-pas-sur-le-steam-deck.html))

Il s'agit de la version Windows, lancée grâce à Proton et au nouvel Epic Games Launcher. Par contre, son anti-triche a quelques exigences et j'ai rencontré quelques problèmes avant de pouvoir jouer.

Voici ce qui a fonctionné chez moi, en décembre 2026 :

- Linux Mint **22.3**, en démarrage UEFI
- AMD Ryzen 7 5700X, carte mère Gigabyte B450M DS3H
- NVIDIA GeForce RTX 4060, pilote `620.73.04` avec modules signés par Canonical
- Noyau `7.0.0-44-generic`
- Epic Games Launcher et `GE-Proton11-14`

Le résultat peut être différent selon le matériel et les versions. Voir aussi les [instructions d'Epic](https://www.epicgames.com/help/c-34254770/c-38015632/linuxfortnite-a22610900) et le [guide Easy Anti-Cheat](https://www.easy.ac/support/articles#linux-setup), qui fait référence si les étapes changent.

## Installation et configuration

### 1. Vérifier les prérequis BIOS/UEFI

Easy Anti-Cheat Linux v2 demande notamment **Secure Boot**, **TPM 2.0** et **IOMMU**. Secure Boot doit utiliser des clés reconnues par Epic, pas une clé auto-signée générée sur son propre PC.

Sur mon PC, TPM et IOMMU étaient déjà actifs, mais pas Secure Boot. La commande suivante permet de vérifier son état :

```bash
mokutil --sb-state
```

`SecureBoot enabled` indique qu'il est activé. Si le PC est en **Setup Mode**, cela signifie qu'aucune clé de plateforme n'est enregistrée : activer simplement Secure Boot ne suffit pas.

Dans mon BIOS Gigabyte, j'ai désactivé **CSM**, restauré les clés Secure Boot d'usine, puis activé Secure Boot. CSM sert à démarrer en mode BIOS traditionnel : le désactiver est nécessaire sur cette carte pour utiliser Secure Boot.

> ⚠️ Les menus diffèrent selon les cartes mères. Avant de modifier les clés ou le mode de démarrage, vérifiez que le système démarre bien en UEFI, consultez la documentation du fabricant et gardez à portée de main la clé de récupération de tout disque chiffré. Un système installé en mode BIOS traditionnel peut ne plus démarrer si l'on désactive CSM.

### 2. Vérifier le pilote NVIDIA

Après l'activation de Secure Boot, mon pilote NVIDIA ne se chargeait plus : le jeu ramait, le GPU n'apparaissait plus dans Mission Center et `nvidia-smi` échouait. Le module DKMS installé était signé avec une clé locale non enregistrée.

J'ai utilisé à la place les **modules NVIDIA précompilés et signés par Canonical**, correspondant à mon pilote et à mon noyau:

```bash
sudo apt install linux-modules-nvidia-620-open-generic nvidia-dkms-620-open-
```

> *Le `-` final demande à APT de retirer le paquet DKMS. Cette commande correspond à ma configuration d'alors, pas nécessairement à la vôtre.*

Après redémarrage, `nvidia-smi` affichait à nouveau la RTX 4060.

La solution dépend du pilote et du noyau installés : vérifier les paquets disponibles dans le gestionnaire de pilotes de Mint et les dépôts Ubuntu, plutôt que d'installer un paquet prévu pour une autre version. Une clé MOK personnelle peut permettre à Secure Boot de charger un module, mais cela ne garantit pas qu'Easy Anti-Cheat acceptera sa signature.

### 3. Installer le lanceur et le jeu

J'ai téléchargé et lancé l'AppImage du nouvel [Epic Games Launcher](https://launcher.epicgames.com/), puis Fortnite via le lanceur et automatiquement l'anti-triche Easy Anti-Cheat lors du lancement du jeu.

### 4. Configurer Easy Anti-Cheat

Pour Mint 22.3, basée sur Ubuntu 24.04, j'ai ensuite utilisé les instructions **Ubuntu 26.04 or older** du [guide EAC](https://www.easy.ac/support/articles#linux-setup). Elles ajoutent les paramètres nécessaires au noyau via GRUB :

> Vérifier le guide officiel avant de copier ces commandes : les paramètres peuvent évoluer. La commande `tee` remplace le fichier `eac.cfg` s'il existe déjà.

```bash
sudo mkdir -p /etc/default/grub.d
echo 'GRUB_CMDLINE_LINUX_DEFAULT="$GRUB_CMDLINE_LINUX_DEFAULT lsm=landlock,lockdown,yama,integrity,apparmor,bpf lockdown=integrity iommu.passthrough=0 intel_iommu=on sysctl.kernel.kexec_load_disabled=1"' | sudo tee /etc/default/grub.d/eac.cfg
sudo update-grub
```

Ces paramètres ont les effets suivants :

- `lsm=landlock,lockdown,yama,integrity,apparmor,bpf` définit la liste et l'ordre des modules de sécurité Linux à activer. Elle comprend notamment Landlock et AppArmor pour limiter les accès, Lockdown pour protéger le noyau, Yama pour restreindre le débogage entre processus, Integrity pour les contrôles d'intégrité et BPF pour les programmes de sécurité eBPF. Sur ma machine, `bpf` n'était pas présent dans la liste active, mais était pris en charge par le noyau.
- `lockdown=integrity` active explicitement le mode qui restreint les actions pouvant modifier le noyau en cours d'exécution. Il était déjà actif chez moi grâce à Secure Boot.
- `iommu.passthrough=0` demande à l'IOMMU d'utiliser la traduction des accès mémoire des périphériques plutôt que le mode passthrough. `intel_iommu=on` active l'IOMMU Intel : cette option ne concerne pas mon processeur AMD.
- `sysctl.kernel.kexec_load_disabled=1` empêche le chargement à chaud d'un autre noyau via `kexec` ; un redémarrage normal reste possible.

Puis j'ai redémarré.

> Pour annuler cette configuration et les autres changements, voir [Revenir en arrière](#revenir-en-arrière).

## Problèmes rencontrés

### Erreur 210 au lancement

Malgré cette configuration, j'ai d'abord eu **« The anti-cheat module failed to start »**, erreur 210. Les vérifications de base étaient pourtant bonnes.

Je suis passé du noyau 6.8 au noyau HWE 7.0, avec les modules NVIDIA signés correspondants. Fortnite a ensuite démarré. Je ne sais pas si la version du noyau était l'unique cause : ce n'est pas une solution garantie pour toutes les erreurs 210.

Avec mon pilote NVIDIA 620, j'ai lancé :

```bash
sudo apt install linux-generic-hwe-24.04 linux-modules-nvidia-620-open-generic-hwe-24.04
```

Attention : l'installation du nouveau noyau a d'abord échoué parce que mon ancien module **VirtualBox DKMS** ne compilait pas pour ce noyau. J'ai retiré `virtualbox-dkms` et terminé la configuration des paquets :

```bash
sudo apt remove virtualbox-dkms && sudo apt -f install
```

Cela rend VirtualBox inutilisable tant que ses modules ne sont pas réinstallés ; vérifiez les conséquences et les paquets qu'APT propose de retirer avant de faire de même. J'ai ensuite redémarré et vérifié le noyau et le pilote :

```bash
uname -r
nvidia-smi
```

Le noyau affiché était `7.0.0-44-generic` et `nvidia-smi` reconnaissait ma RTX 4060.

### Blocages en mode Performance

Mieux vaut garder le mode de rendu **DirectX 12** par défaut dans **Paramètres → Vidéo → Mode de rendu**. Chez moi, le passage en mode Performance provoquait des blocages. Un [signalement chez NVIDIA](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1628) décrit des symptômes similaires.

## Revenir en arrière

> Je n'ai pas effectué toutes ces opérations moi-même, mais je les documente pour permettre un retour en arrière si nécessaire.

Ces opérations sont **facultatives** et peuvent empêcher Fortnite de fonctionner.

Il n'est pas nécessaire de désactiver Secure Boot ou de changer de noyau simplement pour désinstaller le jeu. 

Avant de toucher au démarrage ou aux pilotes, sauvegarder ses données et prévoir un moyen de récupération.

### Retirer les paramètres GRUB d'EAC

Si le fichier a été créé uniquement pour EAC et ne contient aucune autre configuration à conserver :

```bash
sudo rm /etc/default/grub.d/eac.cfg
sudo update-grub
```

Redémarrer ensuite. Cela retire les paramètres ajoutés par ce fichier ; d'éventuels réglages identiques provenant d'autres fichiers restent en place. Vérifier la configuration active avec :

```bash
cat /proc/cmdline
```

### Désinstaller Fortnite et Easy Anti-Cheat

Désinstaller Fortnite depuis sa bibliothèque dans le lanceur Epic. Conserver toute sauvegarde ou tout dossier de jeu à garder : la désinstallation peut supprimer les fichiers du jeu.

EAC est un service **partagé par plusieurs jeux**. Le programme indique qu'il retire le service lorsque le dernier jeu enregistré est désinstallé, sauf si le service a été installé en mode autonome. Pour mon installation, si le lanceur ne l'a pas déjà fait, on peut retirer uniquement l'enregistrement de Fortnite (`prod-fn`) :

```bash
sudo /usr/local/bin/easyanticheat_eos uninstall prod-fn
```

Ne pas utiliser `uninstall standalone` ou une réinitialisation complète si d'autres jeux utilisent EAC. La commande peut également supprimer le cache EAC de l'utilisateur ; consulter `easyanticheat_eos --help` et le guide officiel pour la version installée. Le lanceur et son AppImage peuvent ensuite être retirés séparément si on ne les utilise plus.

### Revenir à l'ancien noyau

1. Au démarrage, ouvrir GRUB, choisir **Options avancées pour Linux Mint**, puis un noyau 6.8 encore installé. Vérifier après connexion avec `uname -r` et vérifier l'affichage NVIDIA avec `nvidia-smi`.
2. Si tout fonctionne et que l'on ne souhaite plus recevoir le noyau HWE, examiner d'abord ce qu'APT propose de retirer :

   ```bash
   sudo apt -s remove linux-generic-hwe-24.04 linux-modules-nvidia-620-open-generic-hwe-24.04
   ```

3. Si la liste est acceptable pour sa machine, exécuter la même commande sans `-s`. Cela retire les métapaquets HWE, pas nécessairement tous les noyaux déjà installés. Conserver le métapaquet `linux-generic` pour les mises à jour du noyau 6.8.
4. Si l'on veut aussi supprimer le noyau 7.0, utiliser **Gestionnaire de mises à jour → Vue → Noyaux Linux**, après avoir démarré sur le 6.8. Retirer le noyau 7.0 et ses en-têtes seulement après avoir vérifié que le noyau de remplacement et son pilote fonctionnent. Ne jamais retirer le noyau en cours ni le seul noyau fonctionnel.

Les versions et les noms de paquets évolueront. Ne pas lancer `apt autoremove` sans examiner sa liste : d'autres éléments peuvent avoir été ajoutés depuis.

### Restaurer VirtualBox et le pilote NVIDIA

Une fois sur un noyau compatible, on peut réinstaller le module VirtualBox retiré :

```bash
sudo apt install virtualbox-dkms
```

DKMS peut essayer de compiler pour tous les noyaux dont les en-têtes sont installés : si le noyau 7.0 incompatible est encore présent, l'installation peut à nouveau échouer. Avec Secure Boot, le module DKMS doit aussi être signé avec une clé que le système accepte ; suivre les instructions de Mint pour son éventuel enregistrement. Vérifier ensuite que les machines virtuelles démarrent.

Pour revenir à l'ancien pilote NVIDIA, choisir la version appropriée dans **Gestionnaire de pilotes** de Mint, appliquer puis redémarrer. Les versions disponibles peuvent avoir changé : vérifier `nvidia-smi` après redémarrage. Le retour à un pilote DKMS auto-signé n'est pas indispensable et peut nécessiter l'enregistrement d'une clé MOK sous Secure Boot. Ne pas supprimer le pilote ou ses modules à l'aveugle.

### BIOS/UEFI

Chez moi, TPM et IOMMU étaient déjà actifs : je n'ai rien à annuler pour eux. Si l'on veut malgré tout revenir aux réglages de démarrage précédents, désactiver Secure Boot et réactiver CSM dans le BIOS/UEFI selon la documentation de la carte mère. **Ce n'est pas obligatoire** et cela réduit la protection du démarrage.

Ne pas effacer les clés Secure Boot pour cela : les anciennes clés personnalisées éventuelles ne sont pas récupérées en désactivant Secure Boot ; seules une sauvegarde et la procédure du fabricant peuvent permettre de les restaurer. Les modifications de Secure Boot ou de CSM peuvent aussi empêcher le démarrage ou demander la clé de récupération d'un disque chiffré : la préparer avant toute modification.
