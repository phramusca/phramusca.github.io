---
layout: content
---

# systemd

systemd gère les services, les montages et les tâches planifiées. Pour choisir où placer une unité :

| Besoin                                                                  | Emplacement                                                         | Commandes              |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------- |
| Service système, démarré au boot et indépendant d'une session graphique | `/etc/systemd/system/`                                              | `sudo systemctl ...`   |
| Service d'un utilisateur, notamment une application graphique           | `~/.config/systemd/user/`                                           | `systemctl --user ...` |
| Tâche planifiée                                                         | Un service et un timer, généralement dans `~/.config/systemd/user/` | `systemctl --user ...` |

Un service système s'exécute en root par défaut. Pour une application graphique, préférer un service utilisateur : il s'exécute avec les droits de l'utilisateur et peut utiliser l'environnement de sa session graphique.

Exemple : [démarrer JaMuz à l'ouverture de session](/wiki/linux/soft/jamuz-systemd).

## Gérer un service

Après avoir créé ou modifié une unité, recharger la configuration puis l'activer et la démarrer :

```bash
systemctl --user daemon-reload
systemctl --user enable --now mon-service.service
```

Pour une unité système, utiliser `sudo systemctl daemon-reload` et `sudo systemctl enable --now mon-service.service`.

Commandes de diagnostic et de contrôle :

```bash
systemctl --user status mon-service.service
journalctl --user -u mon-service.service
journalctl --user -u mon-service.service -f
systemctl --user stop mon-service.service
systemctl --user disable mon-service.service
```

Ajouter `sudo` aux commandes `systemctl` et utiliser `journalctl -u` pour consulter une unité système. La documentation détaillée des unités est disponible dans les pages [systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) et [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html).

Pour une interface graphique de gestion, **Cockpit** permet notamment de consulter et gérer les services ; les commandes restent souvent le plus simple pour configurer une unité utilisateur.

## Attendre le montage d'un disque

Une unité système qui utilise un disque doit déclarer sa dépendance au montage. Calculer le nom de l'unité `.mount` à partir du chemin réel du point de montage :

```bash
systemd-escape --path --suffix=mount /chemin/du/point/de/montage
```

Remplacer `UNITE_DE_MONTAGE.mount` par le nom renvoyé dans le fichier du service système :

```ini
[Unit]
Requires=UNITE_DE_MONTAGE.mount
After=UNITE_DE_MONTAGE.mount
```

`Requires=` entraîne le démarrage du montage avec le service et fait échouer le service si le montage échoue ; `After=` impose l'ordre de démarrage. Cette méthode est utilisée pour Docker dans la page [Docker : monter un disque externe avant Docker](/wiki/docker#monter-un-disque-externe-avant-de-lancer-docker).

Les gestionnaires systemd système et utilisateur sont distincts : une unité utilisateur ne peut pas déclarer directement `Requires=` sur une unité système de montage. Si un service utilisateur dépend d'un disque monté par systemd système, prévoir une vérification ou une attente adaptée au service ; si une dépendance stricte est nécessaire, déclarer le service et le montage dans le même gestionnaire systemd.

## Planifier une tâche avec un timer

Un timer systemd s'appuie sur deux fichiers : un **service** qui lance le script, et un **timer** qui définit quand le lancer. Pour une tâche personnelle, crée-les dans `~/.config/systemd/user/`.

Par exemple, pour lancer `/home/alice/bin/mon-script.sh` tous les jours à 2 h 30 :

`~/.config/systemd/user/mon-script.service` :

```ini
[Unit]
Description=Exécute mon script

[Service]
Type=oneshot
ExecStart=/home/alice/bin/mon-script.sh
```

`~/.config/systemd/user/mon-script.timer` :

```ini
[Unit]
Description=Planifie mon script chaque jour

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

Remplacer `/home/alice` par le chemin réel et vérifier que le script est exécutable (`chmod +x ~/bin/mon-script.sh`). Activer le timer et contrôler la prochaine exécution ainsi que les logs :

```bash
systemctl --user daemon-reload
systemctl --user enable --now mon-script.timer
systemctl --user list-timers
journalctl --user -u mon-script.service
```

Avec `Persistent=true`, si l'ordinateur était éteint à l'heure prévue, le timer lance le script au prochain démarrage de la session. Sans cette option, l'exécution manquée est ignorée. La syntaxe de `OnCalendar` est détaillée dans la [documentation systemd.time](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html#Calendar%20Events).
