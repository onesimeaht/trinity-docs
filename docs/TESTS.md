# Les tests

## 1. Stratégie

| Partie | Ce qui est vérifié | Outil | Où |
| --- | --- | --- | --- |
| Backend | chaque route de l'API : réponses, codes HTTP, validation, erreurs | Jest + Supertest | job `test-backend` |
| Frontend | le site compile sans erreur | `vite build` | job `test-frontend` |
| Backend + frontend | qualité du code | ESLint | jobs `lint-backend`, `lint-frontend` |
| Dockerfiles | bonnes pratiques | Hadolint | job `lint-dockerfiles` |
| Historique git | aucun secret commité | gitleaks | job `secret-scan` |

Les tests et les linters tournent **à chaque push, sur toutes les branches**. Si l'un d'eux échoue, le pipeline s'arrête :
aucune image n'est construite et rien n'est déployé.

## 2. Une base de données simulée

Les tests du backend n'utilisent **pas** de vraie base PostgreSQL. Le module `src/db.js` est remplacé par une
fausse version dont on contrôle les réponses :

```js
jest.mock('../src/db', () => ({ pool: { query: jest.fn() }, init: jest.fn() }));
```

Avantages :

- **rapide** : la suite entière tourne en quelques secondes ;
- **sans dépendance** : pas de base à installer dans la CI ;
- **pannes simulables** : on peut faire « tomber » la base dans un test et vérifier la réaction de l'API.

C'est possible parce que `src/app.js` (les routes) est séparé de `src/server.js` (démarrage) :
Supertest envoie des requêtes à l'application en mémoire, sans ouvrir de port.

## 3. Les tests du backend (`backend/tests/app.test.js`)

Chaque test suit le même schéma : **1.** on choisit ce que la base va répondre, **2.** on appelle la route,
**3.** on vérifie la réponse.

| # | Test | Ce qu'il garantit |
| --- | --- | --- |
| 1 | `GET /api/health` répond ok quand la base répond | le healthcheck dit « prêt » quand tout va bien |
| 2 | `GET /api/tasks` renvoie la liste | la lecture fonctionne |
| 3 | `POST /api/tasks` refuse un titre vide | la validation bloque la requête **avant** la base (`400`) |
| 4 | `POST /api/tasks` crée une tâche | la création renvoie `201` et la tâche |
| 5 | `GET /api/health` répond 503 quand la base est injoignable | le healthcheck dit « pas prêt » : le déploiement sans coupure refusera cette version |
| 6 | `PATCH /api/tasks/:id` renvoie 404 si la tâche n'existe pas | les cas d'erreur sont gérés |
| 7 | `DELETE /api/tasks/:id` supprime une tâche | la suppression renvoie `204` |
| 8 | une erreur SQL renvoie 500 sans fuiter de détails | **sécurité** : aucun message interne n'est envoyé au client |

## 4. Lancer les tests en local

```bash
cd backend
npm install
npm test                    # résultats dans le terminal
npm test -- --coverage      # + tableau du pourcentage de code testé
```

Fichiers produits (ignorés par git) :

- `backend/junit.xml` : résultats au format JUnit ;
- `backend/coverage/` : rapport de couverture (format Cobertura).

## 5. Lire les résultats dans GitLab

Configuration dans `backend/package.json` (`jest.reporters` : `default` + `jest-junit`) et dans `.gitlab-ci.yml` :

```yaml
test-backend:
  script:
    - npm test -- --coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'   # lit le % de couverture dans le log
  artifacts:
    when: always                                   # rapport publié même si un test échoue
    reports:
      junit: backend/junit.xml
```

- *Build > Pipelines > (un pipeline) > onglet **Tests*** : la liste des tests, leur durée, et pour chaque échec
  le message d'erreur.
- Sur le job `test-backend` et dans les merge requests : le **pourcentage de couverture**.
- `when: always` : le rapport est publié même quand un test échoue, c'est justement là qu'il est utile.

## 6. Qualité du code : les linters

En plus des tests, trois contrôles automatiques vérifient la **forme** du code. Ils ne lancent pas l'application :
ils lisent les fichiers et signalent les erreurs probables.

| Outil | Vérifie | Configuration | Job CI |
| --- | --- | --- | --- |
| **ESLint** | le JavaScript du backend (Node) | `backend/eslint.config.js` | `lint-backend` |
| **ESLint** | le JavaScript/JSX du frontend (React) | `frontend/eslint.config.js` | `lint-frontend` |
| **Hadolint** | les 4 Dockerfiles | options de la ligne de commande | `lint-dockerfiles` |
| **gitleaks** | aucun secret dans l'historique git | options de la ligne de commande | `secret-scan` |

Règles appliquées :

- **ESLint** : les règles recommandées (`@eslint/js` recommended) : variables inutilisées, variables non déclarées,
  code inaccessible… Une exception : Express impose la signature `(err, req, res, next)`, donc `req` et `next` peuvent
  rester inutilisés.
- **Hadolint** : seules les **erreurs** bloquent le pipeline ; les avertissements sont affichés mais acceptés.

Le linter a déjà servi : il a trouvé un import inutile (`React` dans `frontend/src/main.jsx`, inutile avec le
runtime JSX automatique de Vite), qui a été supprimé.

### Lancer les linters en local

```bash
cd backend  && npm run lint      # ESLint backend
cd frontend && npm run lint      # ESLint frontend
npx eslint . --fix               # corrige automatiquement ce qui peut l'être

# Hadolint (depuis la racine du projet)
docker run --rm -v "$PWD:/w" -w /w hadolint/hadolint:v2.12.0-debian \
  hadolint --failure-threshold error backend/Dockerfile.* frontend/Dockerfile.*
```

### Sur GitHub aussi

Le dépôt miroir GitHub a son propre workflow, `.github/workflows/lint.yml`, qui lance les mêmes contrôles (ESLint
backend et frontend, Hadolint) à chaque push et à chaque pull request.
