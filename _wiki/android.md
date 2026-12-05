---
layout: content
---

# Android

![50px-Android](/assets/images/wiki/50px-Android.jpg)

Android est un système d'exploitation Open Source, racheté à la société Android par Google, basé sur un noyau [Linux](/wiki/linux). Il tourne sur de plus en plus d'équipements mobiles: smartphones, PDA, tablettes, téléviseurs, autoradios ...

TODO: Revoir cette doc Android. Y ajouter /e/OS et lien vers https://keepandroidopen.org/fr/

## Astuces

### Sonneries et notifications

- Sonneries: /sdcard/media/audio/ringtones/
- Notifications: sdcard/media/audio/notifications/

### Accéder aux fichiers depuis Linux (MTP)

Les appareils Android ne se connectent pas en *USB mass storage* mais en **MTP**: ils n'apparaissent donc pas comme un disque amovible.

Pour monter l'appareil comme un système de fichiers, utiliser [jmtpfs](https://github.com/JasonFerrara/jmtpfs):

```shell
sudo apt install jmtpfs
mkdir ~/android
jmtpfs ~/android
```

> Si l'appareil est déjà monté automatiquement en gvfs (visible dans Nautilus), le démonter d'abord (éjecter depuis Nautilus ou `gio mount -u /run/user/$UID/gvfs/mtp:*`), sinon jmtpfs ne peut pas accéder au périphérique USB.

Démontage:

```shell
fusermount -u ~/android
```

> Le montage gvfs de Nautilus (`/run/user/<uid>/gvfs/mtp:...`) fonctionne aussi, mais il est souvent instable. `jmtpfs` est plus fiable.

#### Avec Calibre

Calibre ne détecte **pas** automatiquement un montage MTP (ni gvfs ni jmtpfs): sous Linux, il ne détecte que les périphériques *USB mass storage*. Le choix du périphérique dans Calibre (Onyx, tablette Android, générique, ...) n'a donc aucun effet.

Il faut utiliser `Connecter à un dossier` (bouton `Connecter/partager`, à ajouter via `Préférences / Barres d'outils` si absent) et sélectionner le point de montage (ou un sous-dossier, `Books` par exemple). Calibre le traite alors comme un périphérique: `Envoyer vers le périphérique` fonctionne, avec le modèle de sauvegarde configuré dans `Périphérique / Configurer ce périphérique`.

## Informations

- <http://www.lesapplicationsandroid.fr/>
- <http://android-france.fr/>
- <http://android.smartphonefrance.info/>
- <http://www.lesapplicationsandroid.fr/>
- <http://www.frandroid.com/>

## A tester

Partager la connexion PC sur Android via USB (Reverse Tethering)

- Apparemment ces 3 méthodes sont semblables:
  - Sous Windows:
    <http://www.codeproject.com/kb/android/usbportforwarding.aspx>

Navigation GPS

- <http://www.andnav.org/>
- <http://www.youtube.com/watch?v=YTpvvEGpvqI>

MetrO *A tester*

- <http://metromobile.blogspot.com/search/label/android>
- <http://metro.nanika.net/>

tu enregistres l'appli dans ton tel où tu veux. Moi je l'avais mise dans
«usb storage». Ensuite avec ton tel tu vas dans «mes fichiers/usb
storage». Tu appuis sur «MetrO.apk» et tu sélectionnes «installer».
Ensuite tu peux l'effacer.

gMote

- <http://www.gmote.org/>
- Alternatives: <http://alternativeto.net/software/gmote/>
