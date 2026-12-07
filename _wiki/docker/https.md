---
layout: content
---

# HTTPS pour les services Docker

[Retour à Docker](/wiki/docker)

Nginx Proxy Manager est le point d'entrée HTTPS commun aux services. Il
présente un certificat adapté à chaque nom et transmet les requêtes à
l'application correspondante. Une seule autorité locale peut signer les
certificats de plusieurs services ; il suffit de l'approuver une fois par
client, sous réserve que l'application cliente accepte cette autorité.

La procédure ci-dessous utilise Calibre Web comme exemple : conserver
`calibre.rpi5`, chiffrer l'accès depuis les clients et supprimer l'accès HTTP
direct à Calibre sur le port `8083`. Nginx Proxy Manager communique encore en
HTTP avec Calibre à l'intérieur d'un réseau Docker : ce trajet interne n'est
pas chiffré. Le réseau partagé `proxy-services` et l'autorité locale peuvent
ensuite servir aux autres services.

La procédure suppose que les deux stacks sont gérées séparément dans
Portainer, comme dans les exemples de [Nginx Proxy Manager](/wiki/docker/services/nginx-proxy-manager)
et de [Calibre Web](/wiki/docker/services/calibre-web), et que Pi-hole résout déjà
`calibre.rpi5` vers `192.168.1.92`. Ne pas supprimer les volumes ni modifier
les autres services. Conserver une copie protégée des configurations des
stacks et de leurs variables avant de les modifier : elles peuvent contenir des
secrets. Chaque redéploiement peut interrompre brièvement le service concerné.

1. **Configurer le certificat.** Suivre les étapes
   [CA locale avec mkcert](/wiki/linux/system/certificats#ca-locale-avec-mkcert)
   sur Mint : créer le certificat pour `calibre.rpi5`, l'importer dans Nginx
   Proxy Manager via son interface HTTPS ou le tunnel SSH, puis le sélectionner dans l'onglet
   **SSL** du Proxy Host. Si le certificat est déjà installé et sélectionné,
   ne pas le recréer. Si le proxy utilise déjà `192.168.1.92:8083` et que ce
   port est publié, conserver cette destination jusqu'à l'étape 4. Sinon,
   connecter d'abord les deux conteneurs au réseau partagé et utiliser la
   destination de l'étape 4. Ne pas activer HSTS avant d'avoir vérifié les
   clients.

   Tester `https://calibre.rpi5/` sur Mint, puis installer le certificat
   racine public sur Android et tester dans son navigateur. Tester aussi
   `https://calibre.rpi5/opds` dans les applications OPDS utilisées :
   certaines applications Android ne font pas confiance aux CA installées
   par l'utilisateur. Ne pas supprimer l'accès direct tant que les clients
   nécessaires ne fonctionnent pas. Une exception de certificat dans un
   navigateur ne prouve pas qu'il approuve l'autorité.

2. **Déployer le réseau partagé.** Dans Portainer, ajouter à la stack Nginx
   Proxy Manager les blocs `networks` de son
   [exemple](/wiki/docker/services/nginx-proxy-manager), puis la redéployer.
   Portainer crée ainsi `proxy-services` automatiquement ; il
   n'est pas nécessaire de le créer à la main. Le service `app` garde aussi son
   réseau `default`, ou ses réseaux personnalisés s'il en utilise.

   Si `proxy-services` a déjà été créé séparément, vérifier qu'il s'agit du bon
   réseau avec `docker network inspect proxy-services` et le déclarer dans la
   stack Nginx Proxy Manager avec `external: true` et `name: proxy-services`,
   comme dans l'[exemple Calibre](/wiki/docker/services/calibre-web). Ne pas supprimer
   un réseau utilisé.

3. **Connecter Calibre.** Dans Portainer, éditer la stack Calibre Web. Si ces
   blocs ne figurent pas déjà dans la stack, ajouter sous le service
   `calibre-web`, au même niveau que `volumes:` :

   ```yaml
       networks:
         - default
         - proxy-services
   ```

   Ajouter en fin de stack, au même niveau que `services:` :

   ```yaml
   networks:
     proxy-services:
       external: true
       name: proxy-services
   ```

   Si la stack publie déjà `8083:8083`, le conserver pour l'instant ; conserver
   aussi les autres options, puis redéployer si elle a été modifiée. Le réseau
   `default` conserve le réseau d'origine ; si la stack utilise déjà des
   réseaux personnalisés, conserver ceux-ci au lieu de les remplacer.

   Le réseau partagé appartient à la stack Nginx Proxy Manager dans cet
   exemple. Déployer celle-ci avant les stacks qui le déclarent externe ; ne
   pas supprimer son réseau tant que d'autres conteneurs l'utilisent.

4. **Faire passer Calibre par le réseau partagé.** Dans Nginx Proxy Manager,
   modifier le Proxy Host `calibre.rpi5` :

   | Paramètre             | Valeur        |
   | --------------------- | ------------- |
   | Scheme                | `http`        |
   | Forward Hostname / IP | `calibre-web` |
   | Forward Port          | `8083`        |

   Enregistrer et retester `https://calibre.rpi5/` et OPDS depuis les clients.
   Si une erreur 502 apparaît, vérifier que les deux conteneurs sont présents
   dans `docker network inspect proxy-services` et que Calibre est démarré.
   Si le port `8083` est encore publié, il reste accessible directement.

5. **Rediriger HTTP vers HTTPS.** Une fois HTTPS vérifié, activer **Force SSL**
   dans le Proxy Host. HTTP sera redirigé vers HTTPS ; la première requête HTTP
   peut toutefois être transmise en clair. Vérifier depuis Mint :

   ```sh
   curl -I http://calibre.rpi5/
   curl -I https://calibre.rpi5/
   ```

   La première réponse doit rediriger vers HTTPS, et la seconde ne doit pas
   présenter d'erreur de certificat. Vérifier également l'ouverture et la
   connexion dans le navigateur. Ne pas activer HSTS avant d'avoir vérifié tous
   les clients.

6. **Supprimer le port direct.** Seulement après ces vérifications, si le port
   est encore publié, supprimer la ligne `8083:8083` du bloc `ports:` de la
   stack Calibre Web, puis supprimer le bloc `ports:` s'il est vide et
   redéployer. L'[exemple Calibre](/wiki/docker/services/calibre-web) ne le publie déjà plus. Depuis Mint,
   vérifier que `https://calibre.rpi5/` et OPDS
   fonctionnent toujours, et que `http://192.168.1.92:8083/` n'est plus
   accessible. Par exemple :

   ```sh
   curl -I --connect-timeout 5 http://192.168.1.92:8083/
   ```

   Cette dernière commande doit échouer à se connecter ; une réponse HTTP
   signifie qu'un service écoute encore sur ce port. Retester aussi Android.
   Les anciennes URL en `http://rpi5.local:8083` ne fonctionneront plus.

En cas d'échec, rétablir le bloc suivant dans le service Calibre et redéployer :

```yaml
    ports:
      - "8083:8083"
```

Puis remettre `192.168.1.92` comme destination du Proxy Host si
nécessaire. Pour rétablir aussi l'accès HTTP par le nom, désactiver **Force
SSL**. Refaire les vérifications avant de réessayer.
Ne pas retirer le réseau partagé tant qu'un Proxy Host en dépend.

L'absence de port publié limite l'accès depuis le réseau local avec la
configuration Docker bridge standard ; les conteneurs du réseau partagé et
l'hôte peuvent toujours joindre Calibre. Vérifier aussi toute configuration de
routage Docker personnalisée avant de considérer le port isolé.

**Pour ajouter les autres services**, réutiliser `proxy-services` et Nginx
Proxy Manager sans les recréer ni redéployer le proxy pour chaque service.
Pour chacun :

1. Réutiliser la même CA locale pour générer un certificat couvrant le nom
   choisi et l'importer dans Nginx Proxy Manager. Une CA déjà approuvée sur
   un appareil n'a pas à être réinstallée pour chaque service.
2. Ajouter le nom dans Pi-hole, connecter le service web au réseau partagé en
   conservant ses réseaux existants, et configurer son Proxy Host avec le nom
   et le port internes du conteneur.
3. Tester HTTPS et les clients avant d'activer **Force SSL** pour ce Proxy Host
   et de retirer son port web publié. Conserver les ports non web nécessaires, comme
   SSH pour Forgejo ou la synchronisation pour Syncthing. Vérifier également
   les réglages propres au service, par exemple ses URL et CORS.

Les services connectés au réseau partagé peuvent communiquer entre eux ; ce
réseau n'isole pas les applications les unes des autres. N'y connecter que les
services web nécessaires, sans y ajouter leurs bases de données. Lazy Docker
n'a pas d'interface web à connecter. Pour Pi-hole en mode `host`, utiliser
l'adresse de l'hôte et son port web comme destination du proxy : ce mode ne
peut pas être combiné avec un réseau Docker supplémentaire.
