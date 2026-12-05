---
layout: content
---

# Démarrer JaMuz automatiquement sous Linux

Cette configuration lance JaMuz, application Java Swing, dans la session graphique de l'utilisateur après son ouverture de session. Elle suppose que MAXTOR est monté au démarrage sous `/media/NOM_DU_COMPTE/MAXTOR` et que Java est installé.

Vérifier le nom de l'unité de montage et que le disque est monté. `$USER` est remplacé par le nom du compte courant :

```bash
systemd-escape --path --suffix=mount "/media/$USER/MAXTOR"
findmnt "/media/$USER/MAXTOR"
```

Créer `~/.config/systemd/user/jamuz.service` :

```ini
[Unit]
Description=JaMuz
After=graphical-session.target
PartOf=graphical-session.target

[Service]
Type=simple
WorkingDirectory=/media/%u/MAXTOR/Documents/JaMuz
ExecStartPre=/usr/bin/mountpoint -q /media/%u/MAXTOR
ExecStart=/usr/bin/java -jar /media/%u/MAXTOR/Documents/JaMuz/JaMuz.jar
Restart=on-failure
RestartSec=15

[Install]
WantedBy=graphical-session.target
```

`%u` est remplacé par le nom de l'utilisateur. `ExecStartPre` vérifie le montage avant de lancer Java ; en cas d'échec, le service réessaie après 15 secondes. Cette configuration ne nécessite pas d'activer le *linger*.

Activer puis vérifier le service depuis la session graphique :

```bash
systemctl --user daemon-reload
systemctl --user enable --now jamuz.service
systemctl --user status jamuz.service
journalctl --user -u jamuz.service -f
```

L'activation automatique suppose que l'environnement de bureau démarre `graphical-session.target` et transmet les variables graphiques au gestionnaire systemd utilisateur. `enable --now` lance immédiatement le service pour le test, mais ne garantit pas son lancement à la prochaine connexion. Vérifier après une reconnexion ; si nécessaire, utiliser le mécanisme de lancement automatique du bureau ou le service systemd documenté par cet environnement.

Voir aussi la [référence systemd](/wiki/linux/system/systemd).
