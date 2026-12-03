# Les images Docker (dev et prod)

Chaque partie de l'application (backend, frontend) a **deux Dockerfiles** : un pour développer, un pour la production.
Ils ne répondent pas au même besoin.

| | `Dockerfile.dev` | `Dockerfile.prod` |
| --- | --- | --- |
| Objectif | coder vite, voir ses modifications tout de suite | tourner en sécurité, longtemps, sans surprise |
| Image de base | `node:20` (Debian complète, outils de debug) | `node:20-alpine` / `nginx:alpine` (minimales) |
| Dépendances | toutes, y compris celles de dev (nodemon, jest, vite) | uniquement celles de production |
| Code | monté depuis le PC (volume) → rechargement automatique | copié dans l'image → figé, identique partout |
| Utilisateur | root (simple en local) | `node`, sans droits root (backend) |
| Construite par | le développeur (`docker compose up --build`) | le pipeline GitLab, poussée dans le registre |

## 1. Backend

### `backend/Dockerfile.dev`

```dockerfile
FROM node:20
WORKDIR /app
COPY package*.json ./        # d'abord les fichiers de dépendances seuls…
RUN npm install              # …installés dans une couche mise en cache
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]    # nodemon : redémarre l'API à chaque modification
```

### `backend/Dockerfile.prod`

```dockerfile
FROM node:20-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev        # versions exactes du package-lock, sans outils de dev
COPY src ./src               # seulement le code : pas les tests ni la config locale
USER node                    # pas de root dans le conteneur
EXPOSE 3000
CMD ["node", "src/server.js"]
```

Points clés :

- **Cache des couches** : `package*.json` est copié avant le code. Tant que les dépendances ne changent pas,
  Docker réutilise la couche `npm install` et le build ne prend que quelques secondes.
- **`npm ci` plutôt que `npm install`** : installe exactement ce qui est écrit dans `package-lock.json`.
  Le build donne le même résultat sur un PC, dans la CI et sur le serveur.
- **`--omit=dev`** : jest, supertest et nodemon ne partent pas en production (image plus petite, moins de failles possibles).
- **`USER node`** : si quelqu'un trouvait une faille dans l'API, il n'aurait pas les droits administrateur du conteneur.
- **`node` et pas `npm start`** : `node` reçoit directement le signal d'arrêt de Docker et s'arrête proprement.

## 2. Frontend

### `frontend/Dockerfile.dev`

Même principe que le backend, avec le serveur de développement Vite sur le port `5173`.
`vite --host 0.0.0.0` (script `dev` du `package.json`) est nécessaire : sans `--host`, Vite n'écoute que
l'intérieur du conteneur et le navigateur ne peut pas l'atteindre.

### `frontend/Dockerfile.prod` : build en deux étapes (multi-stage)

```dockerfile
# Étape 1 : compiler
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci                   # ici on a besoin de Vite (dépendance de dev) pour compiler
COPY . .
RUN npm run build            # produit des fichiers HTML/CSS/JS statiques dans /app/dist

# Étape 2 : servir
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

L'image finale ne garde **que le résultat** de l'étape 1 : ni Node, ni `node_modules`, ni le code source.
Elle contient Nginx et quelques fichiers statiques.

`frontend/nginx.conf` :

- sert les fichiers du site, et renvoie `index.html` pour toute page inconnue (application React d'une seule page) ;
- transmet les appels `/api/...` au backend. Le resolver DNS de Docker (`127.0.0.11`, rafraîchi chaque seconde)
  permet de découvrir automatiquement un 2ᵉ backend pendant une mise à jour (voir
  [ARCHITECTURE.md](ARCHITECTURE.md#6-la-mise-à-jour-sans-coupure)).

## 3. `.dockerignore`

Présent dans `backend/` et `frontend/`. Il liste ce qui **n'est jamais envoyé** à Docker pendant un build :

| Entrée | Pourquoi |
| --- | --- |
| `node_modules` | réinstallés dans l'image ; ceux du PC peuvent être incompatibles (autre système) |
| `dist` | ancien build : il est refait dans l'image |
| `.env` | **sécurité** : un mot de passe ne doit jamais se retrouver dans une image |
| `coverage` | rapports de tests, inutiles dans l'image |

## 4. Les fichiers Compose

| | `docker-compose.yml` (dev) | `docker-compose.prod.yml` (staging et prod) |
| --- | --- | --- |
| Images | construites localement (`build:` + `Dockerfile.dev`) | téléchargées du registre GitLab (`image: …:<commit>`) |
| Services | `db`, `backend`, `frontend` | `db`, `backend`, `frontend`, `proxy` |
| Volumes | code monté (`./backend:/app`) + données de la base | données de la base uniquement |
| Ports ouverts | `3000` (API) et `5173` (site) | uniquement le proxy (`HTTP_PORT` : 80 ou 8080) |
| Healthchecks | base de données | base, backend (`/api/health`), frontend |
| Redémarrage | non | `restart: always` |
| Secrets | `.env` local | `.env` copié par le pipeline depuis la variable GitLab `ENV_FILE` |

Le volume anonyme `/app/node_modules` du compose de dev empêche le dossier du PC (souvent vide) de masquer
les modules installés dans l'image.

## 5. Commandes utiles

```bash
# Développement
# une seule fois : crée .env avec un mot de passe aléatoire
printf 'POSTGRES_USER=trinity\nPOSTGRES_PASSWORD=%s\nPOSTGRES_DB=trinity\n' "$(openssl rand -hex 16)" > .env
docker compose up --build                  # lance db + backend + frontend
docker compose logs -f backend             # suivre les logs de l'API
docker compose down                        # tout arrêter (les données restent)
docker compose down -v                     # tout arrêter ET effacer la base de dev

# Construire les images de production en local (comme le fait le pipeline)
docker build -t trinity-backend:prod  -f backend/Dockerfile.prod  backend
docker build -t trinity-frontend:prod -f frontend/Dockerfile.prod frontend
```

## 6. Dépannage

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `sh: nodemon: not found` ou `vite: not found` | `npm install` n'a rien pu télécharger pendant le build (réseau), ou anciens volumes `node_modules` vides | réparer le réseau, puis `docker compose build --no-cache` et `docker compose up -d --force-recreate --renew-anon-volumes` |
| `npm error Exit handler never called!` pendant le build | les conteneurs n'ont pas de DNS ou d'IPv6 fonctionnel (fréquent sous WSL) | `wsl --shutdown` depuis PowerShell, puis vérifier : `docker run --rm alpine nslookup registry.npmjs.org` |
| `copie .env.example en .env` | fichier `.env` absent | le créer (voir « Commandes utiles » ci-dessus) |
| Le site affiche « API injoignable » | le backend n'a pas démarré | `docker compose logs backend` |
| `port is already allocated` | un autre programme utilise 3000 ou 5173 | arrêter l'autre programme, ou changer le port à gauche dans `ports:` |
