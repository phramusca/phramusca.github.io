---
layout: content
---

# Page d'accueil avec Nginx

[Retour à Docker](/wiki/docker)

Cette page d'accueil statique rassemble les liens vers les services du
Raspberry Pi. Nginx sert le fichier HTML et Nginx Proxy Manager fournit l'accès
HTTPS à `home.rpi5`.

## Page HTML

Créer le fichier `index.html` avec le contenu suivant :

```html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Accueil Raspberry Pi</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%231e293b'/%3E%3Cpath d='M10 31 32 12l22 19h-5v21H36V38h-8v14H15V31z' fill='%2360a5fa'/%3E%3C/svg%3E">
  <style>
    body {
      max-width: 1000px;
      margin: 0 auto;
      padding: 2rem;
      background: #101827;
      color: #f3f4f6;
      font-family: system-ui, sans-serif;
    }
    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 1rem;
      margin: 1rem 0 2rem;
    }
    .service {
      display: block;
      padding: 1.5rem;
      border-radius: 12px;
      background: #1e293b;
      color: inherit;
      text-decoration: none;
    }
    .service:hover, .service:focus-visible {
      outline: 2px solid #60a5fa;
      background: #293950;
    }
    .service strong { display: block; margin-bottom: 0.5rem; }
    .service span { color: #b6c2d3; font-size: 0.9rem; }
  </style>
</head>
<body>
  <h1>Bienvenue sur le Raspberry Pi 5</h1>

  <h2>Services</h2>
  <nav class="services" aria-label="Services">
    <a class="service" href="https://calibre.rpi5/">
      <strong>📚 Calibre Web</strong><span>Bibliothèque de livres</span>
    </a>
    <a class="service" href="https://romm.rpi5/">
      <strong>🎮 RomM</strong><span>Bibliothèque de jeux</span>
    </a>
    <a class="service" href="https://wanderer.rpi5/">
      <strong>🥾 Wanderer</strong><span>Sentiers et randonnées</span>
    </a>
    <a class="service" href="https://cook.rpi5/">
      <strong>🍳 Cooklang</strong><span>Recettes de cuisine</span>
    </a>
    <a class="service" href="https://forgejo.rpi5/">
      <strong>💻 Forgejo</strong><span>Dépôts Git</span>
    </a>
    <a class="service" href="https://slskd.rpi5/">
      <strong>🎵 slskd</strong><span>Partage de fichiers</span>
    </a>
  </nav>

  <h2>Administration</h2>
  <nav class="services" aria-label="Administration">
    <a class="service" href="https://portainer.rpi5/">
      <strong>🐳 Portainer</strong><span>Gestion des conteneurs</span>
    </a>
    <a class="service" href="https://pihole.rpi5/admin/">
      <strong>🛡️ Pi-hole</strong><span>DNS et filtrage</span>
    </a>
    <a class="service" href="https://nginx.rpi5/">
      <strong>🔀 Nginx Proxy Manager</strong><span>Gestion du proxy</span>
    </a>
    <a class="service" href="https://syncthing.rpi5/">
      <strong>🔄 Syncthing</strong><span>Synchronisation de fichiers</span>
    </a>
</nav>
</body>
</html>
```

Le favicon est intégré à la page : aucun fichier supplémentaire n'est
nécessaire.

## Conteneur

Déployer d'abord la stack [Nginx Proxy Manager](/wiki/docker/services/nginx-proxy-manager),
qui crée le réseau partagé `proxy-services`. Dans `~/home-rpi5`, créer
`compose.yaml` :

```yaml
services:
  home-rpi5:
    image: nginx:alpine
    restart: unless-stopped
    volumes:
      - ${VOLUME_PATH}/index.html:/usr/share/nginx/html/index.html:ro
    networks:
      - proxy-services

networks:
  proxy-services:
    external: true
    name: proxy-services
```

Avec fichier `.env` :

```ini
VOLUME_PATH="/chemin/avec des espaces"
```

Le port `80` de Nginx est interne au conteneur : aucun port n'est publié sur le Raspberry Pi, donc il ne concurrence pas le port `80` de Nginx Proxy Manager. Après modification de `index.html`, recharger la page. Si un éditeur remplace le fichier et que les changements n'apparaissent pas, recréer le
conteneur.

## DNS et HTTPS

1. Dans [Pi-hole](/wiki/docker/services/pihole), ajouter `home.rpi5` vers
   l'adresse IP du Raspberry Pi.
2. Dans Nginx Proxy Manager, ajouter un Proxy Host :

   | Paramètre             | Valeur      |
   | --------------------- | ----------- |
   | Domain Names          | `home.rpi5` |
   | Scheme                | `http`      |
   | Forward Hostname / IP | `home-rpi5` |
   | Forward Port          | `80`        |

3. Créer un certificat pour `home.rpi5`, l'importer dans Nginx Proxy Manager
   et le sélectionner pour ce Proxy Host. Suivre la procédure
   [CA locale avec mkcert](/wiki/linux/system/certificats#ca-locale-avec-mkcert).
4. Depuis un client utilisant Pi-hole et approuvant la CA, ouvrir
   `https://home.rpi5/`. Si le proxy répond 502, vérifier que les deux
   conteneurs sont démarrés et connectés à `proxy-services`.
