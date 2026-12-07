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

[mkcert](https://github.com/FiloSottile/mkcert), destiné au développement
local, permet aussi d'utiliser une CA pour ses appareils personnels sans domaine
public. Si sa clé privée fuit, un attaquant peut créer des certificats acceptés
par ces appareils : pour des clients qu'on ne contrôle pas, préférer une CA
publique.

**Une seule fois**, sur Linux Mint, dans un terminal du PC et non du dev
container :

```bash
sudo apt install mkcert libnss3-tools
mkcert -install
```

`mkcert -install` crée et installe la CA sur Mint ; redémarrer Firefox. Si le
magasin de Firefox n'est pas pris en charge, y importer la CA manuellement. Pour
une demande « NSS Certificate DB », utiliser le mot de passe principal de
Firefox s'il existe, ou essayer Entrée sinon.

`mkcert -CAROOT` indique où trouver `rootCA.pem` (certificat public à installer
sur les clients) et `rootCA-key.pem` (**clé privée**, à ne jamais partager ni
importer dans Nginx Proxy Manager). Protéger cette clé et en conserver une
sauvegarde chiffrée ; ne pas la mettre dans Git.

### Installer la CA sur les autres appareils

Transférer uniquement `rootCA.pem` par un moyen sûr, et vérifier qu'il s'agit
bien du certificat de sa propre CA avant de lui accorder sa confiance. Une CA
déjà approuvée ne doit pas être réinstallée pour chaque service.

**Raspberry Pi OS** : pour ajouter la CA au magasin système, adapter le chemin
du fichier copié sur le Pi :

```bash
sudo install -m 644 /chemin/vers/rootCA.pem /usr/local/share/ca-certificates/mkcert-local.crt
sudo update-ca-certificates
```

Le visualiseur de certificat peut ne pas proposer d'importation système.
Firefox sur Linux ne fait pas nécessairement confiance au magasin système :
si nécessaire, importer aussi `rootCA.pem` dans **Paramètres > Vie privée et
sécurité > Certificats > Afficher les certificats > Autorités > Importer**,
cocher la confiance pour identifier les sites web, puis redémarrer Firefox.

**Android** : dans les paramètres de l'appareil, chercher **Installer un
certificat**, puis sélectionner **Certificat d'autorité de certification**
et le fichier `rootCA.pem`. Selon l'appareil, le chemin passe par **Sécurité
et confidentialité > Chiffrement et identifiants** ; les intitulés varient.
La CA est ajoutée aux certificats utilisateur, que certaines applications
Android n'acceptent pas.

**Firefox Android** : après installation de la CA dans Android :

1. Dans Firefox, ouvrir **Paramètres > À propos de Firefox** et appuyer cinq
   fois sur le logo Firefox pour activer les paramètres cachés.
2. Revenir aux paramètres, ouvrir **Secret Settings**, puis activer
   **Use third party CA certificates**. Les intitulés peuvent varier selon
   la version, et ce menu peut rester en anglais.
3. Vérifier l'accès au service HTTPS sans ajouter d'exception de certificat.

Cette option autorise Firefox à faire confiance aux CA tierces installées sur
l'appareil, pas uniquement à celle de mkcert. Vérifier séparément les autres
applications clientes : l'installation de la CA ne garantit pas leur confiance.

**Pour chaque nouveau service** :

1. Ajouter son nom dans Pi-hole et configurer son Proxy Host dans Nginx Proxy
   Manager. Voir la [procédure Docker](/wiki/docker#https-pour-les-services-docker)
   pour le réseau partagé et la suppression de l'accès HTTP direct.
2. Sur le même compte Mint et avec la même CA, générer son certificat en
   adaptant les noms de fichiers et le nom DNS. Par exemple pour `romm.rpi5` :

   ```bash
   mkcert -cert-file romm.pem -key-file romm-key.pem romm.rpi5
   ```

   Le nom doit correspondre exactement à l'URL et au nom configuré dans
   Pi-hole et Nginx Proxy Manager. Protéger la clé serveur `romm-key.pem` et
   ne pas la mettre dans Git.
3. Ouvrir l'interface HTTPS d'administration de Nginx Proxy Manager, par
   exemple `https://npm.rpi5/`. Si elle n'est pas encore configurée ou est
   inaccessible, publier temporairement `127.0.0.1:81:81` dans sa stack et la
   redéployer. Puis ouvrir un tunnel SSH depuis Mint pour éviter de transmettre
   la clé en clair sur le réseau :

   ```bash
   ssh -N -L 8181:127.0.0.1:81 UTILISATEUR@192.168.1.92
   ```

4. Dans l'interface HTTPS, ou à `http://localhost:8181` si le tunnel est
   ouvert, importer le certificat et la clé serveur dans **SSL Certificates >
   Add SSL Certificate > Custom**. Sélectionner le certificat dans l'onglet
   **SSL** du Proxy Host. Une fois l'accès HTTPS d'administration vérifié,
   retirer la publication temporaire du port `81` et redéployer.
5. Vérifier `https://romm.rpi5/` (adapter le nom) et les applications clientes
   sans exception de certificat avant de retirer l'accès direct. Laisser
   **Force SSL** désactivé si HTTP doit être refusé plutôt que redirigé.

Un certificat peut aussi couvrir plusieurs noms précis :

```bash
mkcert -cert-file services.pem -key-file services-key.pem calibre.rpi5 romm.rpi5
```

Il faut alors le sélectionner pour chaque Proxy Host. Pour un nouveau nom,
générer un certificat séparé ou un nouveau certificat avec tous les noms.
Surveiller l'expiration des certificats et les renouveler en les générant et
important à nouveau. Si la clé de la CA est perdue, une nouvelle CA devra être
approuvée sur chaque client ; si elle est compromise, retirer la confiance
accordée à l'ancienne CA et remplacer les certificats concernés.

**HSTS** demande aux navigateurs de n'utiliser que HTTPS pour un nom pendant
une durée déterminée, sans permettre de passer outre une erreur de certificat.
Ne l'activer qu'après vérification de tous les clients : en cas de problème de
certificat, le navigateur peut bloquer l'accès jusqu'à expiration de cette durée.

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
