---
layout: content
---

# Certificats et HTTPS

HTTPS utilise TLS pour chiffrer la connexion et vérifier l'identité du serveur.
Le certificat doit couvrir le nom utilisé dans l'URL et être signé par une
autorité de certification (CA) approuvée par le client. Un fichier PEM peut
contenir un certificat **ou une clé privée** : son extension ne suffit pas à
identifier son contenu.

Pour les applications derrière [Nginx Proxy Manager](/wiki/docker#nginx-proxy-manager),
deux solutions :

| Solution | Noms | Confiance et renouvellement |
| -------- | ---- | --------------------------- |
| CA locale | Noms privés existants, par exemple `calibre.rpi5` | Installer la CA sur chaque client ; renouveler les certificats manuellement. Certaines applications n'acceptent pas les CA ajoutées par l'utilisateur. |
| Let's Encrypt | Domaine public dont on contrôle le DNS, par exemple `calibre.maison.example.com` | CA généralement déjà reconnue ; Nginx Proxy Manager peut demander et renouveler le certificat. Il faut remplacer les noms locaux actuels. |

Dans les deux cas, Pi-hole doit résoudre le nom choisi vers l'adresse du
reverse proxy. HTTPS chiffre la connexion du client à Nginx Proxy Manager ; si
le proxy utilise HTTP vers l'application, ce second trajet n'est pas chiffré.

## CA locale avec mkcert

[mkcert](https://github.com/FiloSottile/mkcert) est un outil destiné au
développement local. Il peut aussi servir pour des appareils personnels de
confiance, sans domaine public ni port ouvert sur Internet. Installer une CA
locale donne toutefois un pouvoir important à sa clé privée : si elle fuit,
un attaquant peut produire des certificats acceptés par les appareils qui
approuvent cette CA. Pour des clients qu'on ne contrôle pas, préférer une CA
publique.

Sur Linux Mint, dans un terminal du PC et non du dev container :

```bash
sudo apt install mkcert libnss3-tools
mkcert -install
mkcert -cert-file calibre.pem -key-file calibre-key.pem calibre.rpi5
```

Le nom doit être exactement celui défini dans Pi-hole et Nginx Proxy Manager.
`mkcert -install` crée et installe une CA locale sur Mint ; redémarrer Firefox.
Si sa version ou son installation utilise un magasin séparé non pris en charge,
importer la CA dans les paramètres de certificats de Firefox.

`mkcert -CAROOT` affiche le répertoire de la CA :

- `rootCA.pem` est le certificat public de la CA à installer sur les clients ;
- `rootCA-key.pem` est sa **clé privée** : ne jamais la partager ni la
  transférer à Nginx Proxy Manager. Conserver une sauvegarde protégée.
- `calibre.pem` et `calibre-key.pem`, créés dans le répertoire courant, sont
  le certificat du serveur et sa clé privée. Protéger également cette clé.

Dans Nginx Proxy Manager, sous **SSL Certificates > Add SSL Certificate >
Custom**, importer `calibre.pem` et `calibre-key.pem`, puis sélectionner ce
certificat dans l'onglet **SSL** du Proxy Host `calibre.rpi5`. L'interface
d'administration étant en HTTP sur le port `81`, effectuer cet import via un
tunnel SSH depuis Mint plutôt que transmettre la clé en clair sur le réseau :

```bash
ssh -N -L 8181:127.0.0.1:81 UTILISATEUR@192.168.1.92
```

Laisser le tunnel ouvert et accéder à `http://localhost:8181`. Tester ensuite
`https://calibre.rpi5/` depuis Mint avant d'activer **Force SSL**. Ne pas
activer HSTS avant d'avoir vérifié tous les clients.

Sur Android, transférer uniquement `rootCA.pem` par un moyen sûr, puis
l'installer comme certificat d'autorité dans les paramètres de sécurité ; le
chemin exact varie selon l'appareil. Vérifier la confiance dans le navigateur :
les applications Android ne font pas toutes confiance aux CA ajoutées par
l'utilisateur. Les autres appareils ont également besoin de la CA. Pour un
autre nom, générer et importer un certificat couvrant ce nom, depuis le même
compte Mint et avec la même CA. Les clients qui lui font déjà confiance n'ont
pas à la réinstaller.

Un certificat peut couvrir plusieurs noms précis, par exemple :

```bash
mkcert -cert-file services.pem -key-file services-key.pem calibre.rpi5 romm.rpi5
```

Adapter la liste aux noms réellement configurés. Importer ce certificat et sa
clé dans Nginx Proxy Manager, puis le sélectionner pour chaque Proxy Host.
Pour ajouter un nom qui n'est pas dans la liste, générer et importer un
nouveau certificat ou un certificat séparé.

Les certificats générés par mkcert expirent : surveiller leur date et les
renouveler en les générant et les important à nouveau. Protéger et sauvegarder
la clé de la CA ; si elle est perdue, une nouvelle CA devra être approuvée sur
chaque client. En cas de compromission, supprimer la confiance accordée à
l'ancienne CA sur chaque appareil et remplacer les certificats concernés.

## Let's Encrypt et domaine public

Nginx Proxy Manager intègre [Let's Encrypt](https://letsencrypt.org/) :
**SSL Certificates > Add SSL Certificate > Let's Encrypt** permet de demander
un certificat. Nginx Proxy Manager tente de le renouveler automatiquement :
vérifier les renouvellements et conserver ses volumes de données.

Let's Encrypt ne peut pas valider le nom purement local `calibre.rpi5`.
Avec un domaine public contrôlé, comme `maison.example.com`, configurer par
exemple `calibre.maison.example.com` dans Pi-hole et le Proxy Host.

Pour garder l'application accessible uniquement sur le réseau local, utiliser
le défi **DNS-01** : sélectionner **Use a DNS Challenge**, choisir un
fournisseur DNS compatible et renseigner ses identifiants API. Let's Encrypt
vérifie un enregistrement TXT dans le DNS public ; aucun port entrant n'est
nécessaire pour ce défi. Utiliser un jeton API aux droits aussi limités que
possible et le protéger : il permet de modifier le DNS public. Les certificats
et leurs noms figurent dans des journaux publics de transparence.

Un certificat wildcard comme `*.maison.example.com` nécessite DNS-01 et couvre
les sous-domaines directs, pas `maison.example.com` lui-même. Pi-hole doit
toujours fournir les enregistrements locaux nécessaires.

Le défi alternatif **HTTP-01** nécessite l'accès public au port 80 et ne prend
pas en charge les wildcards. Ne pas ouvrir de port sur la box sans comprendre
les conséquences pour les services exposés. Voir la
[documentation Let's Encrypt sur les défis](https://letsencrypt.org/docs/challenge-types/).
