---
layout: content
---

# Pi-hole et DNS local

[Retour à Docker](/wiki/docker)

Pi-hole est le serveur DNS utilisé par les appareils du réseau. Il doit être
joignable sur le port DNS `53` de l'hôte. Dans son interface
(`http://192.168.1.92:8085/admin/` avec la configuration ci-dessous), ajouter
les enregistrements dans **Local DNS > DNS Records** :

| Domaine        | Adresse IP     |
| -------------- | -------------- |
| `calibre.rpi5` | `192.168.1.92` |

Tous les noms utilisés dans Nginx Proxy Manager doivent avoir un
enregistrement DNS Pi-hole qui pointe vers l'adresse IP du Raspberry Pi.
Pi-hole ne redirige pas le trafic web : il fait uniquement la résolution du
nom. C'est Nginx Proxy Manager qui choisit ensuite l'application et son port.
Les noms définis par la Livebox, comme `livebox`, ne sont pas nécessairement
connus de Pi-hole ; l'interface reste accessible par `http://192.168.1.1/`.

Le DNS suffit pour résoudre les noms : Pi-hole n'a pas besoin de fournir le
DHCP si la box peut annoncer son adresse comme serveur DNS. La configuration
ci-dessous correspond à la Livebox : Pi-hole utilise le réseau de l'hôte pour
fournir aussi le DHCP. Voir les configurations [DHCP et IPv6 pour Freebox et Livebox](/wiki/docker/dhcp).

```yaml
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    network_mode: host
    cap_add:
      - NET_ADMIN
    environment:
      # Set the appropriate timezone for your location (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), e.g:
      TZ: 'Europe/Paris'
      FTLCONF_webserver_api_password: ${FTLCONF_webserver_api_password}
      # If using Docker's default `bridge` network setting the dns listening mode should be set to 'ALL'
      FTLCONF_dns_listeningMode: 'ALL'
      FTLCONF_dns_interface: 'eth0'
      FTLCONF_webserver_port: '8085,4435s'
    volumes:
      - ${VOLUME_PATH}:/etc/pihole
    restart: unless-stopped
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
FTLCONF_webserver_api_password="votre_mot_de_passe"
```

Le mode d'écoute `ALL` accepte les requêtes DNS sur toutes les interfaces :
ne pas exposer le port `53` à Internet. Les ports web `8085` et `4435` évitent
le conflit avec Nginx Proxy Manager sur `80` et `443`. Adapter `eth0` à
l'interface réseau du Raspberry Pi. En mode `host`, il n'y a ni bloc `ports:`
ni connexion à `proxy-services` ; pour le proxy, utiliser `192.168.1.92:8085`
comme destination HTTP.
