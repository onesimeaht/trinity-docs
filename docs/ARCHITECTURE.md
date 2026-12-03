# Architecture du projet Trinity

## 1. En une phrase

À chaque `git push`, GitLab **teste** le code, **fabrique** les images Docker, puis les **déploie** sur le serveur
**sans couper le site**. Aucun mot de passe n'est écrit dans le code.

## 2. Choix technologiques

| Brique | Choix | Pourquoi | Alternative écartée |
| --- | --- | --- | --- |
| Frontend | React + Vite | Standard, rapide, base du futur back-office web (partie 702) | Angular : plus lourd à mettre en place pour un échantillon |
| Backend | Node.js + Express | API REST simple, même langage (JavaScript) que le frontend : toute l'équipe peut intervenir partout | Spring Boot, Django : une 2ᵉ langue à maîtriser, images plus lourdes |
| Base | PostgreSQL 16 | Base relationnelle fiable pour des données liées : produits, stocks, ventes, commandes | MongoDB : moins adapté à des données très reliées entre elles |
| Tests | Jest + Supertest | Testent l'API sans vraie base → rapides, marchent dans la CI, export JUnit lisible par GitLab | Tests avec une vraie base : plus lents, une dépendance de plus dans la CI |
| Qualité / sécurité | ESLint, Hadolint, gitleaks | Erreurs de code, Dockerfiles mal écrits et secrets détectés automatiquement à chaque push | Revue manuelle seule : lente et faillible |
| Conteneurs | Docker + Docker Compose | Même environnement partout : PC, CI, serveur. Compose suffit pour une seule machine | Kubernetes : trop lourd pour une VM et un projet de cette taille |
| CI/CD | GitLab CI | Imposé par le sujet ; code, pipeline, registre d'images et environnements au même endroit | GitHub Actions, Jenkins : un outil de plus à héberger ou connecter |
| Porte d'entrée | Nginx | Répartit les visiteurs entre les conteneurs → mise à jour sans coupure ; sert aussi le frontend compilé | Traefik : plus de configuration pour le même résultat ici |

**Lien avec les objectifs du projet** : la même API servira le back-office web (702) et l'application mobile (801).
La chaîne DevOps est donc posée **avant** le développement, pour que chaque fonctionnalité ajoutée ensuite soit
testée et déployée automatiquement.

## 3. Les fichiers

```
trinity-app/
├── .gitlab-ci.yml           # le pipeline : test → build → deploy
├── docker-compose.yml       # DEV  : lance l'app sur ton PC (Dockerfile.dev, rechargement auto)
├── docker-compose.prod.yml  # PROD : lance l'app sur le serveur (images construites par GitLab)
├── proxy.conf               # réglage de la porte d'entrée Nginx (prod)
├── deploy.sh                # script de mise à jour sans coupure (lancé sur le serveur)
├── backend/
│   ├── Dockerfile.dev / Dockerfile.prod
│   ├── src/        app.js (routes), db.js (connexion), server.js (démarrage)
│   └── tests/      app.test.js (tests Jest)
├── frontend/
│   ├── Dockerfile.dev / Dockerfile.prod
│   ├── nginx.conf  # Nginx de l'image frontend : sert le site, transmet /api au backend
│   └── src/        App.jsx (l'interface React)
├── db/setup.sql    # création de la base pour un lancement SANS Docker
└── docs/           ARCHITECTURE, PIPELINE, DOCKER, TESTS, RUNNER, SETUP
```

Le détail des images est dans [DOCKER.md](DOCKER.md), celui des tests dans [TESTS.md](TESTS.md).

## 4. Dev ou prod : les différences

| | Développement | Production |
| --- | --- | --- |
| Fichier | `docker-compose.yml` | `docker-compose.prod.yml` |
| Images | construites sur ton PC avec `Dockerfile.dev` | construites par GitLab avec `Dockerfile.prod` |
| Code | partagé avec ton PC → l'app se recharge à chaque modification | copié dans l'image → figé |
| Outils de dev (nodemon, jest…) | oui | non (image plus légère et plus sûre) |
| Frontend | serveur Vite (port 5173) | fichiers compilés servis par Nginx |
| Ports ouverts | 3000 et 5173 | uniquement la porte d'entrée (80 ou 8080) |
| Mots de passe | fichier `.env` sur ton PC | variable GitLab, copiée en `.env` sur le serveur |
| Redémarrage auto | non | oui (`restart: always`) |

**Staging et production** utilisent le même fichier `docker-compose.prod.yml`, dans deux dossiers différents du serveur
(`/opt/trinity-staging` sur le port 8080, `/opt/trinity-prod` sur le port 80). Et ce sont **les mêmes images** :
ce qui a été testé en staging est exactement ce qui part en production.

## 5. Ce qui tourne sur le serveur

```mermaid
flowchart LR
    U([Visiteur]) -->|port 80| P[proxy<br/>Nginx]
    P --> F[frontend]
    F -->|/api| B[backend]
    B --> D[(db<br/>PostgreSQL)]
```

Seul le `proxy` est accessible depuis Internet. La base de données ne l'est pas.

## 6. La mise à jour sans coupure

`deploy.sh` fait ceci pour le backend, puis pour le frontend :

1. il démarre **un 2e exemplaire** avec la nouvelle version, **à côté** de l'ancien ;
2. il attend que le nouveau soit **en bonne santé** (son healthcheck répond) ;
3. si le nouveau ne marche pas : il le supprime, l'ancien continue de servir, le pipeline passe au rouge ;
4. s'il marche : il arrête l'ancien.

Pendant quelques secondes, il y a deux exemplaires et Nginx envoie les visiteurs vers les deux. Quand l'ancien est
arrêté, Nginx ne l'utilise plus. Personne ne voit de page d'erreur.

**Testé en vrai** : environ 500 requêtes envoyées pendant une mise à jour, **0 échec**. Une version cassée a été
refusée et l'ancienne a continué de tourner.

**Revenir en arrière** : dans GitLab, *Operate > Environments > production* → bouton **Rollback** sur une ancienne
version. GitLab relance son déploiement, toujours sans coupure.

## 7. Sécurité

| Risque | Ce qu'on fait |
| --- | --- |
| Mot de passe dans git | Aucun : le code lit les variables d'environnement ; `.env` et tous les `.env*` sont dans `.gitignore` |
| Secret commité par erreur | Le job `secret-scan` (gitleaks) analyse **tout l'historique** à chaque push et bloque le pipeline s'il trouve un secret |
| Variable mal configurée | Le job de déploiement refuse de continuer si la clé SSH ou `ENV_FILE` ne sont pas de type *File* |
| Mot de passe dans le pipeline | Stocké dans GitLab (*Settings > CI/CD > Variables*), en **protected** : seules `dev` et `main` y ont accès |
| Mot de passe sur le serveur | Fichier `.env` dans le dossier de l'app |
| Connexion au serveur | Clé SSH dédiée, empreinte du serveur vérifiée (`SSH_KNOWN_HOSTS`) |
| Accès aux images | Jeton temporaire de GitLab (`CI_JOB_TOKEN`), valable uniquement pendant le job |
| Attaques | Seul le proxy est exposé ; images légères ; backend lancé sans droits root |
| Code cassé en prod | Le déploiement n'a lieu que si les tests et les linters passent ; `dev` et `main` sont protégées |
| Image mal construite | Hadolint vérifie les Dockerfiles (versions, utilisateur, bonnes pratiques) |
