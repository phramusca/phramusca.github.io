---
layout: content
---

# slskd avec PIA

[Retour à Docker](/wiki/docker)

[slskd](https://github.com/slskd/slskd) peut utiliser
[Gluetun](https://github.com/qdm12/gluetun) pour faire passer son trafic
Soulseek par Private Internet Access (PIA), sans placer les autres services
Docker derrière ce VPN. Cet exemple utilise OpenVPN, pris en charge directement
par Gluetun pour PIA.

**Attention :** cette stack est indépendante de JaMuz. La version actuelle de
JaMuz crée et peut recréer son propre conteneur `jamuz-slskd`, et se connecte
à `localhost:5030` : elle ne sait pas encore utiliser cette stack comme service
externe. Ne pas lancer deux instances avec le même compte Soulseek ; arrêter
l'ancienne instance et empêcher JaMuz de la recréer avant la migration.
Sauvegarder ses données et sa configuration avant tout changement. Ne pas
supprimer ses volumes ; adapter les chemins et vérifier leurs permissions.

1. Dans Portainer, créer une stack avec le YAML ci-dessous. Le réseau
   `proxy-services` doit déjà exister. Renseigner les variables dans Portainer
   ou dans un fichier `.env` protégé, **sans les mettre dans Git ni les
   partager**. La clé Gluetun peut être générée avec `openssl rand -hex 32`.
   Créer les répertoires indiqués et donner à slskd les droits nécessaires.
2. Créer le fichier `auth/config.toml` dans le répertoire `GLUETUN_PATH`,
   avec la même valeur de clé que `GLUETUN_API_KEY` dans les variables :

   ```toml
   [[roles]]
   name = "slskd"
   routes = ["GET /v1/publicip/ip", "GET /v1/portforward"]
   auth = "apikey"
   apikey = "REMPLACER_PAR_LA_CLE_GLUETUN"
   ```

   Remplacer entièrement la valeur d'exemple par la clé générée. Protéger ce
   fichier ainsi que le répertoire et les variables de la stack : ils
   contiennent des secrets. Ne pas publier le port `8000` de Gluetun.
3. Déployer la stack et attendre la connexion VPN. Dans Pi-hole, créer
   `slskd.rpi5` vers l'IP du Raspberry ; dans Nginx Proxy Manager, créer un
   Proxy Host `slskd.rpi5` vers **`http` / `gluetun` / `5030`** et sélectionner
   un certificat pour ce nom. Tester `https://slskd.rpi5/` et sa connexion.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:v3.41.3
    container_name: slskd-gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ${GLUETUN_PATH}:/gluetun
    environment:
      VPN_SERVICE_PROVIDER: "private internet access"
      VPN_TYPE: openvpn
      OPENVPN_USER: ${PIA_USER}
      OPENVPN_PASSWORD: ${PIA_PASSWORD}
      PORT_FORWARD_ONLY: "true"
      VPN_PORT_FORWARDING: "on"
      FIREWALL_INPUT_PORTS: "5030"
    networks:
      - proxy-services
    restart: unless-stopped

  slskd:
    image: slskd/slskd:0.26.2
    container_name: slskd
    network_mode: "service:gluetun"
    depends_on:
      - gluetun
    environment:
      SLSKD_SLSK_USERNAME: ${SOULSEEK_USER}
      SLSKD_SLSK_PASSWORD: ${SOULSEEK_PASSWORD}
      SLSKD_USERNAME: ${SLSKD_WEB_USER}
      SLSKD_PASSWORD: ${SLSKD_WEB_PASSWORD}
      SLSKD_SHARED_DIR: /music
      SLSKD_VPN: "true"
      SLSKD_VPN_PORT_FORWARDING: "true"
      SLSKD_VPN_GLUETUN_URL: http://127.0.0.1:8000
      SLSKD_VPN_GLUETUN_API_KEY: ${GLUETUN_API_KEY}
    volumes:
      - ${SLSKD_PATH}:/app
      - ${MUSIC_PATH}:/music:ro
    restart: unless-stopped

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Variables à renseigner :

```ini
GLUETUN_PATH="/chemin/vers/gluetun"
SLSKD_PATH="/chemin/vers/slskd"
MUSIC_PATH="/chemin/vers/musique"
PIA_USER=
PIA_PASSWORD=
SOULSEEK_USER=
SOULSEEK_PASSWORD=
SLSKD_WEB_USER=
SLSKD_WEB_PASSWORD=
GLUETUN_API_KEY=
```

Utiliser des identifiants web propres à slskd et un mot de passe fort ; ne
pas désactiver son authentification. `/music` est partagé en lecture seule,
tandis que téléchargements et données restent dans `SLSKD_PATH` sous `/app`.
Un fichier `slskd.yml` existant peut prendre le pas sur les variables :
vérifier notamment authentification, partages et intégration VPN avant de
réutiliser une configuration. Le port `5030` n'est pas publié sur l'hôte,
mais reste accessible aux conteneurs du réseau partagé ; le trajet entre
NPM et Gluetun est en HTTP.

Le réseau de slskd est celui de Gluetun : le nom à utiliser dans NPM est donc
`gluetun`, et non `slskd`. La règle `FIREWALL_INPUT_PORTS` autorise le port
web sur l'interface Docker, pas sur l'interface VPN. Le port Soulseek transféré
par PIA n'est pas un mapping Docker : Gluetun le demande à PIA et slskd le
récupère via son API. Si aucun port n'est attribué, slskd attend ; vérifier
les journaux et la disponibilité du transfert de port dans la région PIA.

**Vérifier avant utilisation :**

1. Contrôler les journaux des deux conteneurs et la connexion de slskd. Une
   erreur d'authentification de l'API Gluetun indique notamment une clé ou une
   configuration `config.toml` incorrecte.
2. Sur le Pi, comparer l'IP publique de l'hôte et celle obtenue depuis le
   réseau de slskd :

   ```sh
   curl -4 --max-time 15 https://ifconfig.me/ip
   docker run --rm --network container:slskd curlimages/curl:latest -4 --max-time 15 https://ifconfig.me/ip
   ```

   La seconde doit être celle de PIA et non celle de la connexion directe.
   Si l'hôte utilise lui-même un VPN, une comparaison identique ne suffit pas
   à établir le routage. Ces requêtes divulguent l'IP de sortie au service
   interrogé.
3. Tester aussi une interruption VPN dans un environnement contrôlé :
   arrêter Gluetun, puis vérifier depuis le réseau de slskd que la requête
   externe échoue et ne retourne pas l'IP directe. Examiner les erreurs et
   les journaux : un conteneur arrêté ou un simple échec DNS ne prouve pas à
   lui seul l'étanchéité. Redéployer les deux services ensemble et revérifier
   la connexion. Ne pas utiliser Soulseek si la protection n'est pas vérifiée.

Le pare-feu de Gluetun est le mécanisme de blocage en cas de panne ; le suivi
VPN intégré à slskd ne modifie pas le routage et ne remplace pas ce pare-feu.
Après recréation de Gluetun, redémarrer aussi slskd pour qu'il rejoigne le bon
réseau. Voir la documentation [PIA pour Gluetun](https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/private-internet-access.md)
et [VPN de slskd](https://github.com/slskd/slskd/blob/0.26.2/docs/vpn.md).
