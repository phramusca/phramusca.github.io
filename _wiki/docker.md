---
layout: content
---

# Docker

J'utilise [Docker](https://www.docker.com/) pour faire tourner des services
sur mon [Raspberry Pi](/wiki/raspberry).

## Installation

- [Installer Docker](/wiki/docker/installation).
- [Supprimer Docker](/wiki/docker/installation#suppression).

## Services

Les exemples ne publient plus les ports web des applications migrées : vérifier
HTTPS et les clients de chaque service avant de retirer un accès direct.

### Services sur le réseau partagé

Ces services web sont directement connectés à `proxy-services`. Déployer
d'abord la stack Nginx Proxy Manager, qui crée ce réseau. L'accès direct à
Portainer peut être rétabli temporairement si nécessaire.

| Service                                             | Utilisation                      |
| --------------------------------------------------- | -------------------------------- |
| [Portainer CE](/wiki/docker/services/portainer)     | Gestion des conteneurs et stacks |
| [Forgejo](/wiki/docker/services/forgejo)            | Dépôts Git                       |
| [RomM](/wiki/docker/services/romm)                  | Bibliothèque de jeux             |
| [Calibre Web](/wiki/docker/services/calibre-web)    | Bibliothèque de livres           |
| [Wanderer](/wiki/docker/services/wanderer)          | Catalogue de sentiers            |
| [Cooklang](/wiki/docker/services/cooklang)          | Recettes                         |
| [Syncthing](/wiki/docker/services/syncthing)        | Synchronisation de fichiers      |
| [Page d'accueil Nginx](/wiki/docker/services/nginx) | Portail des services             |

### Cas particuliers

| Service                                                          | Particularité                                                                                                       |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [Nginx Proxy Manager](/wiki/docker/services/nginx-proxy-manager) | Crée `proxy-services` et sert de reverse proxy ; son accès direct d'administration peut être rétabli temporairement |
| [Pi-hole](/wiki/docker/services/pihole)                          | Utilise le réseau de l'hôte et conserve ses accès directs                                                           |
| [slskd avec PIA](/wiki/docker/services/slskd)                    | Partage le réseau de Gluetun, qui est connecté à `proxy-services`                                                   |
| [Lazy Docker](/wiki/docker/services/lazydocker)                  | Fonctionne en terminal, sans interface web ni connexion à `proxy-services`                                          |

## Configuration

- [Accéder aux applications par leur nom](/wiki/docker/reseau-local) : DNS et reverse proxy.
- [Configurer HTTPS pour les services Docker](/wiki/docker/https).
- [Configurer DHCP et IPv6 avec Freebox ou Livebox](/wiki/docker/dhcp).
- [Monter un disque externe avant Docker](/wiki/docker/disques).
- [Certificats et HTTPS](/wiki/linux/system/certificats).
