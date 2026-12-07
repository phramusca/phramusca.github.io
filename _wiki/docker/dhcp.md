---
layout: content
---

# DHCP et IPv6 : Freebox et Livebox

[Retour à Docker](/wiki/docker)

## DHCP et IPv6 avec la Freebox

La Freebox reste le serveur DHCP : dans ses paramètres réseau local / DHCP,
indiquer `192.168.1.92` comme serveur DNS IPv4. Laisser le DNS secondaire vide
si possible : un autre serveur DNS peut être utilisé à la place de Pi-hole et
ne pas connaître les noms locaux. Réserver l'adresse `192.168.1.92` pour le
Raspberry Pi dans la Freebox, ou lui attribuer une adresse statique hors de la
plage DHCP. Il n'est pas nécessaire d'activer le DHCP de Pi-hole.

Si Pi-hole fournissait le DHCP avec la Livebox, le désactiver dans
**Settings > DHCP** avant d'activer celui de la Freebox : sa configuration
persiste dans son volume Docker. Le mode `host` de la
[stack Pi-hole](/wiki/docker/services/pihole) peut être conservé.

Pour revenir en mode bridge si Pi-hole ne fournit plus le DHCP :

1. Dans le service `pihole`, retirer `network_mode: host`, le bloc `cap_add:`
   et les variables `FTLCONF_dns_interface` et `FTLCONF_webserver_port`.
   Conserver les autres variables et le volume de données.
2. Ajouter au service :

   ```yaml
   ports:
     - "53:53/tcp"
     - "53:53/udp"
     - "8085:80/tcp"
     - "4435:443/tcp"
   networks:
     - default
     - proxy-services
   ```

3. Ajouter à la racine de la stack, au même niveau que `services:` :

   ```yaml
   networks:
     proxy-services:
       external: true
       name: proxy-services
   ```

   Le réseau doit avoir été créé par la stack Nginx Proxy Manager. Redéployer
   Pi-hole, vérifier le DNS et l'interface web, puis modifier si nécessaire
   son Proxy Host pour utiliser `http`, `pihole`, port `80` sur le réseau
   partagé. Le port `8085` reste accessible directement sur l'hôte.

La Freebox peut également annoncer son propre DNS IPv6 aux clients, qui
risquent alors de contourner Pi-hole. Dans Freebox OS, l'option **Activer le
serveur DHCPv6** peut modifier cette annonce : sur certains réseaux, son
activation fait disparaître le DNS IPv6 affiché par Android. Le résultat
dépend du modèle, du firmware et de la configuration IPv6. Après modification,
reconnecter les clients et vérifier leurs DNS et leur connectivité IPv6. La
Freebox peut avertir que DHCPv6 dégrade la connectivité IPv6 de certains
appareils Android.

## DHCP Pi-hole et Livebox

La Livebox ne permet pas ici de choisir Pi-hole comme DNS distribué par son
DHCP. Pi-hole remplace donc le serveur DHCP IPv4 de la Livebox et annonce
`192.168.1.92` comme DNS aux clients.

La configuration `host` de la [stack Pi-hole](/wiki/docker/services/pihole) permet à
Pi-hole de recevoir les broadcasts DHCP du réseau local. Le simple mapping du
port `67` en mode bridge ne suffit pas pour les recevoir. Voir la
[documentation Pi-hole](https://docs.pi-hole.net/docker/dhcp/).

Avant de basculer :

1. Donner au Raspberry Pi une adresse IPv4 statique : une réservation DHCP de la
   Livebox ne suffit plus lorsque son DHCP est désactivé. Ici, `eth0` utilise
   `192.168.1.92/24` et la passerelle `192.168.1.1`, configurées dans
   NetworkManager et enregistrées dans Netplan.

   Sur ce Raspberry Pi, la connexion NetworkManager s'appelle `netplan-eth0` :

   ```sh
   sudo nmcli connection modify netplan-eth0 ipv4.method manual ipv4.addresses 192.168.1.92/24 ipv4.gateway 192.168.1.1 ipv4.dns 192.168.1.1
   sudo nmcli connection up netplan-eth0
   ```

   Adapter le nom de connexion et les adresses. La reconnexion peut couper
   temporairement SSH ; prévoir un autre accès au Raspberry Pi. Vérifier
   ensuite `ip -4 address show eth0` et `ip -4 route`.
2. Vérifier que Pi-hole fonctionne et que la plage prévue ne contient aucune
   adresse statique ni aucun bail encore actif. Ici, la Livebox distribuait
   `.10` à `.150` ; la plage Pi-hole `.151` à `.250` évite ces anciens baux
   et l'adresse statique `.92`. Adapter cette plage à son réseau.
3. Dans l'interface de la Livebox, onglet **DHCP**, désactiver son serveur DHCP
   et enregistrer. Dans **Settings > DHCP** de Pi-hole, activer le serveur DHCP
   et configurer :

   | Paramètre  | Valeur          |
   | ---------- | --------------- |
   | Début      | `192.168.1.151` |
   | Fin        | `192.168.1.250` |
   | Passerelle | `192.168.1.1`   |
   | Masque     | `255.255.255.0` |

   Laisser l'option IPv6 de Pi-hole désactivée dans la configuration décrite
   ci-dessous.

Ne pas laisser les deux serveurs DHCP actifs simultanément. En cas de problème,
désactiver celui de Pi-hole avant de réactiver celui de la Livebox. Si la
Livebox reprend le DHCP, réserver à nouveau l'adresse du Raspberry Pi ou
l'exclure de sa plage afin d'éviter un conflit. Tant que Pi-hole est arrêté,
les clients ne peuvent pas obtenir de nouveaux baux ni utiliser son DNS.

## IPv6 et Livebox

La Livebox peut annoncer son propre DNS IPv6. Un appareil peut alors
contourner Pi-hole et ne pas trouver un nom local comme `calibre.rpi5`, même
si Pi-hole est bien distribué comme DNS IPv4. Activer IPv6 dans Pi-hole
n'empêche pas la Livebox d'annoncer son propre DNS.

Dans mon installation, j'ai désactivé **Activer la connectivité IPv6** dans
l'onglet **IPv6** de la Livebox et laissé **IPv6 support (SLAAC + RA)**
désactivé dans Pi-hole. Cela supprime la connectivité IPv6 vers Internet ;
la réactiver si un service en a besoin. Pour conserver IPv6 et Pi-hole sur
tout le réseau, il faut pouvoir contrôler les DNS annoncés par le routeur ou
configurer les clients individuellement. Un DNS privé Android ou DNS sécurisé
du navigateur peut aussi contourner Pi-hole indépendamment d'IPv6.

Un VPN sur le Raspberry Pi peut également bloquer les requêtes DNS sortantes
de Pi-hole. Si les noms locaux fonctionnent mais que les noms publics échouent,
vérifier les journaux Pi-hole et la configuration du VPN avant de modifier son
pare-feu ou son coupe-circuit.

## Renouveler le réseau sur les hôtes clients

Après avoir modifié les paramètres DHCP/DNS, les appareils doivent récupérer la
nouvelle configuration. Le plus simple est par le gestionnaire de réseau de la distrib. Sinon, en ligne de commande, il faut: 

Identifier la connexion active :

```sh
nmcli -f NAME,DEVICE connection show --active
```

Exemple de sortie:

```sh
NAME                  DEVICE          
Connexion Ethernet 1  enxa84a6391096a 
docker0               docker0         
lo                    lo              
lxcbr0                lxcbr0          
veth7372412           veth7372412     
virbr0                virbr0 
```

Dans cet exemple, la connexion active est `Connexion Ethernet 1` sur
l'interface `enxa84a6391096a`. La désactiver puis la réactiver demande une
nouvelle configuration DHCP :

```sh
sudo nmcli connection down id "Connexion Ethernet 1"
sudo nmcli connection up id "Connexion Ethernet 1"
```

Le nom de l'interface (`enxa84a6391096a`) n'est pas le nom à utiliser avec
`nmcli connection down/up` : ces commandes attendent le nom de la connexion,
ici `Connexion Ethernet 1`.

Vérifier ensuite que Pi-hole est bien utilisé et que le nom se résout :

```sh
nmcli -f IP4.ADDRESS,IP4.GATEWAY,IP4.DNS,DHCP4.OPTION device show enxa84a6391096a
resolvectl dns
nslookup calibre.rpi5
nslookup example.com
curl -I http://calibre.rpi5
```

Le DNS annoncé doit être `192.168.1.92` et la passerelle `192.168.1.1`.
Avec la Livebox, le serveur DHCP doit aussi être `192.168.1.92` ; avec la
Freebox, c'est l'adresse de la Freebox. Si le nom local échoue, comparer avec
`nslookup calibre.rpi5 192.168.1.92` : si seul ce dernier fonctionne, vérifier
les DNS effectivement utilisés par le client.
