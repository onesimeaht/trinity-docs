# Trinity — Documentation DevOps

Échantillon de l'application Trinity servant à mettre en place la chaîne DevOps du projet :
**Docker (dev/prod) · pipeline GitLab CI (test → build → deploy) · runner sur VM · déploiement sans coupure.**

```mermaid
flowchart LR
    U([Navigateur]) --> P[Proxy Nginx]
    P --> F[Frontend<br/>React servi par Nginx]
    F -->|/api| B[Backend<br/>Node / Express]
    B --> D[(PostgreSQL)]
```

## En une phrase

À chaque `git push`, GitLab **teste** le code, **fabrique** les images Docker, puis les **déploie** sur le serveur
**sans couper le site**. Aucun mot de passe n'est écrit dans le code.

## Sommaire

| Page | Contenu |
| --- | --- |
| [Installation](INSTALLATION.md) | Installer en local (avec ou sans Docker) ou sur le serveur (staging, production) |
| [Architecture](ARCHITECTURE.md) | Choix techniques et justification, structure, différences dev/prod, zero downtime, sécurité |
| [Pipeline CI/CD](PIPELINE.md) | Schémas complets du pipeline, déclencheurs, détail de chaque job et du déploiement |
| [Images Docker](DOCKER.md) | Dockerfiles dev et prod expliqués, fichiers Compose, commandes, dépannage |
| [Tests](TESTS.md) | Stratégie de tests, liste des tests, lecture des résultats dans GitLab |
| [Runner GitLab](RUNNER.md) | Installation et configuration du GitLab Runner et du serveur |
| [Mise en place GitLab](SETUP.md) | Branches, variables CI/CD (secrets), registre, dépôt miroir GitHub |

## Démarrer en local

Prérequis : Docker et Docker Compose.

```bash
# crée le fichier .env (jamais commité) avec un mot de passe aléatoire
printf 'POSTGRES_USER=trinity\nPOSTGRES_PASSWORD=%s\nPOSTGRES_DB=trinity\n' "$(openssl rand -hex 16)" > .env
docker compose up --build
```

- Site : <http://localhost:5173> (rechargement automatique)
- API : <http://localhost:3000/api/health>

Tests du backend (la base est simulée, pas besoin de PostgreSQL) :

```bash
cd backend && npm install && npm test
```

## API

| Méthode | Route | Rôle |
| --- | --- | --- |
| GET | `/api/health` | Vérifie que l'API et la base répondent (utilisé par les healthchecks) |
| GET | `/api/tasks` | Liste les tâches |
| POST | `/api/tasks` | Crée une tâche (`{ "title": "..." }`) |
| PATCH | `/api/tasks/:id` | Coche / décoche une tâche |
| DELETE | `/api/tasks/:id` | Supprime une tâche |

## Configuration

Tout passe par des variables d'environnement : `PORT`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`.
Aucun mot de passe n'est écrit dans le dépôt : en local il vient de `.env`, sur les serveurs des variables CI/CD GitLab.

## À propos de cette documentation

- **En ligne** : <https://onesimeaht.github.io/trinity-docs/>
- **Construite avec** MkDocs Material, à partir des fichiers Markdown du dossier `docs/`.
- **Publiée automatiquement** : à chaque push sur `main` du dépôt de documentation, un workflow GitHub Actions
  (`.github/workflows/docs.yml`) construit le site en mode strict (un lien cassé bloque la publication) puis le
  déploie sur GitHub Pages.

Pour la consulter en local :

```bash
pip install -r requirements.txt
mkdocs serve                # http://127.0.0.1:8000
```
