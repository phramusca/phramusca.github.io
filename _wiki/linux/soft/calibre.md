---
layout: software
---

# Calibre

Accès à la [librairie Kobo](https://www.kobo.com/fr/fr/library).

Signaler erreurs Babelio: <https://babelio.freshdesk.com/support/tickets/new> 

## Installation

[Voir l’entrée dans la liste des programmes](../#category-1-bureautique)

## Configuration

- Installer les extensions suivantes depuis `Préférences / Extensions`:
  - [DeDRM](https://github.com/noDRM/DeDRM_tools/releases) pour supprimer les DRM.
    - Dernière version Beta 10.0.9 de 2023
    - ATTENTION: Liste aussi les extraits de livre, venant des livres "Recommandés" par ex. Généralement ils n'ont pas de DRM, mais ce ne sont peut etre pas les seuls.
    - [Guide d'installation](https://www.epubor.com/enlvement-des-drm-avec-calibre.html)
  - Source de métadonnées pour Babelio:
    - [Babelio_db](https://www.mobileread.com/forums/showthread.php?t=349713) mais ne marche plus vraiment.
    - [Babelio(plugin)](https://github.com/xballoy/calibre-babelio-plugin/tree/main) mais en attente d'une nouvelle version car la 0.2 actuelle demande de récupérer un token depuis le site Babelio, ce qui n'est pas pratique, surtout que ce token peut expirer rapidement et n'est pas toujours facile à obtenir.
  - [Find Duplicates](https://www.mobileread.com/forums/showthread.php?t=131017)
- **IMPORTANT** Configurer `Télécharger les métadonnées`:
  - **Déselectionner** globalement les champs comme `Note` par ex, pour ne pas voir ses propres données écrasées !
  - Ne garder que Babelio_db, ou déselectionner `étiquettes` des autres..
  - Voir les autres options si besoin

### Envoyer vers le périphérique

> Sur le Boox (Android, donc MTP), Calibre ne détecte pas l'appareil automatiquement: monter avec jmtpfs puis utiliser `Connecter à un dossier`. Voir [Accéder aux fichiers depuis Linux (MTP)](/wiki/android#accéder-aux-fichiers-depuis-linux-mtp).

Je trouve préférable d'envoyer les livres venant de Calibre dans un dossier spécifique, au lieu d'à la racine directement.

Pour cela, dans `Périphérique/Configurer ce périphérique`, il suffit d'ajouter un dossier dans le `Modèle de sauvegarde`.

Exemple: `calibre/{author_sort}/{title} - {authors}` (au lieu de `{author_sort}/{title} - {authors}` par défaut). Bien sur, il est possible de changer le modèle. Voir la documentation dans Calibre.

> Attention, il ne vaut mieux pas toucher aux dossiers cachés:

```shell
├── .adobe-digital-editions  # Gestion des DRM
├── .kobo                    # Fichiers système de Kobo
│   ├── ...
│   ├── kepub                # Stockage des libres Kobo
│   └── ...
└── .kobo-images             # Un cache des images Kobo a priori
```

### Process recommandé (Boox)

La règle d'or: **la bibliothèque Calibre est la source unique**. Tout livre entre d'abord dans Calibre, quel que soit le canal d'envoi ensuite.

1. Nouveau livre → import dans Calibre. Éviter les téléchargements directs sur le Boox hors bibliothèque: ils n'auront aucun lien avec Calibre.
2. Envoi vers le Boox, au choix:
   - Câble + jmtpfs + `Envoyer vers le périphérique`: le lien `Sur l'appareil` est garanti (comme avec le Kobo).
   - Calibre Web Companion / OPDS: pratique sans câble. Le fichier vient de la même bibliothèque (même UUID), mais comme Calibre ne l'a pas envoyé lui-même, il n'est pas marqué `Sur l'appareil`.

> À quoi bon le lien `Sur l'appareil` ? Il sert à savoir ce qui est déjà sur le Boox (éviter les doublons, retrouver les livres non envoyés). Mais sans synchro des collections/états, il n'apporte rien d'autre. Si on envoie tout via CWC/OPDS, on peut s'en passer.

### Collections et état de lecture

Le pilote "dossier"/Android de Calibre ne synchronise **ni collections ni état de lecture** (contrairement au pilote KoboTouch qui gérait les étagères du Kobo).

- **Collections**: gérées localement par l'application de lecture du Boox (NeoReader), sans synchro possible avec Calibre. Alternative: les étagères (*shelves*) de calibre-web, visibles dans Calibre Web Companion.
- **Lu / non lu**: Calibre Web Companion synchronise ce statut avec calibre-web (base propre à calibre-web, par utilisateur — pas avec Calibre desktop).
- **Progression (%)**: via KOReader (synchro KOReader/WebDAV). Côté Calibre desktop, le plugin [KOReader Sync](https://www.mobileread.com/forums/showthread.php?t=338004) lit les fichiers sidecar de KOReader et met à jour une colonne personnalisée quand l'appareil est connecté.

## Calibre web

### OPDS

Après la [configuration HTTPS de Calibre Web](/wiki/docker#https-pour-les-services-docker),
le flux OPDS est accessible à l'adresse `https://calibre.rpi5/opds`.
Vérifier que l'application de lecture accepte le certificat local. L'ancienne
adresse `http://rpi5.local:8083/opds` reste accessible uniquement tant que le
port direct est publié.

### calibre-web

<https://phramusca.github.io/wiki/docker/#calibre-web>

<https://github.com/janeczku/calibre-web#calibre-web>

<https://calibre.rpi5/>

<https://calibre.rpi5/opds>

### Configuration OPDS

Pour ajouter le catalogue OPDS dans une application :

1. Ouvrir l'application de lecture
2. Aller dans les paramètres / bibliothèques / catalogues OPDS (selon l'application)
3. Ajouter un nouveau catalogue avec l'URL : `https://calibre.rpi5/opds`
4. Si authentification requise, utiliser les identifiants Calibre-Web

### Applications pour lire OPDS sur Android Boox

TODO: Tester ces applications sur le boox

<https://github.com/janeczku/calibre-web/wiki/FAQ#which-opds-readers-work-with-calibre-web>

Pour accéder au flux OPDS de Calibre-Web sur une liseuse Android Boox, plusieurs applications sont recommandées :

#### **KOReader** (Recommandé pour Boox)

- Open-source, optimisé pour les appareils à encre électronique
- Excellente prise en charge OPDS
- Personnalisation avancée (polices, marges, thèmes)
- Support de nombreux formats (EPub, PDF, MOBI, etc.)
- Synchronisation de la progression de lecture
- Site : <https://koreader.com/>

#### **Moon+ Reader**

- Application populaire avec connexion directe aux catalogues Calibre
- Support OPDS
- Formats : EPub, PDF, MOBI, CHM, CBR, CBZ
- Personnalisation étendue (polices, thèmes, modes de lecture)

#### **ReadEra**

- Interface épurée, sans publicité
- Support OPDS et Calibre
- Formats : EPub, PDF, MOBI, AZW, DJVU, FB2
- Conserve les métadonnées, séries et informations auteurs
- Thèmes et polices personnalisables

#### **Aldiko**

- Support OPDS intégré
- Interface conviviale
- Options de personnalisation

#### **FBReader**

- Open-source, multi-plateforme
- Support OPDS
- Personnalisation (polices, couleurs, marges)
