# Mise en place GitLab / GitHub (à faire une fois)

Ordre conseillé : **1 → 6**. Comptez environ 1 h.

## 1. Branches

```bash
git checkout main && git pull
git checkout -b dev && git push -u origin dev
```

GitLab > *Settings > Repository > Protected branches* :

| Branche | Allowed to merge | Allowed to push |
| --- | --- | --- |
| `main` | Maintainers | **No one** |
| `dev` | Developers + Maintainers | **No one** |

*Settings > Merge requests* : cocher **Pipelines must succeed**.

## 2. Container Registry

*Settings > General > Visibility, project features* : vérifier que **Container registry** est activé.
Les images apparaîtront dans *Deploy > Container Registry* après le premier pipeline sur `dev`.

## 3. Runner

Suivre [RUNNER.md](RUNNER.md). Le runner doit avoir le tag `trinity`.

## 4. Variables CI/CD (les secrets)

*Settings > CI/CD > Variables > Add variable*. Cocher **Protected** pour toutes.

**Les mêmes pour les deux environnements** (*Environment scope* = `*`) :

| Clé | Type | Contenu |
| --- | --- | --- |
| `DEPLOY_HOST` | Variable | IP de la VM serveur |
| `DEPLOY_USER` | Variable | `deploy` |
| `SSH_PRIVATE_KEY` | **File** | contenu de la clé privée `trinity_deploy` (avec une ligne vide à la fin) |
| `SSH_KNOWN_HOSTS` | Variable | résultat de `ssh-keyscan -t ed25519 IP_DU_SERVEUR` |

**`ENV_FILE`, créée deux fois** (type **File**), une par environnement :

*Environment scope* = `staging` :
```
POSTGRES_USER=trinity
POSTGRES_PASSWORD=un-mot-de-passe-staging
POSTGRES_DB=trinity
HTTP_PORT=8080
```

*Environment scope* = `production` :
```
POSTGRES_USER=trinity
POSTGRES_PASSWORD=un-autre-mot-de-passe-prod
POSTGRES_DB=trinity
HTTP_PORT=80
```

Pour générer un mot de passe : `openssl rand -hex 16` (lettres et chiffres uniquement, pas de `$`).

- **Protected** : seuls les pipelines des branches protégées (`dev`, `main`) peuvent lire ces variables.
- **Environment scope** : le job `deploy-production` ne voit que l'`ENV_FILE` de production.
- Le contenu de `ENV_FILE` n'est jamais affiché dans les logs : le pipeline copie juste le fichier sur le serveur.

## 5. Premier déploiement

```bash
git checkout dev
git merge ma-branche      # ou via une merge request (recommandé)
git push
```

Suivre *Build > Pipelines*. Ensuite *Operate > Environments > staging* → *Open* pour voir l'application.
Pour la production : merge request `dev` → `main`.

## 6. Dépôt miroir GitHub

GitLab reste la **source de vérité** (c'est là que tourne la CI). GitHub reçoit une copie automatique à chaque push.

1. Sur GitHub : créer un dépôt **vide** `trinity-app` (sans README).
2. Sur GitHub : *Settings > Developer settings > Personal access tokens > Fine-grained tokens* :
   accès limité au dépôt `trinity-app`, permission **Contents : Read and write**, date d'expiration.
3. Sur GitLab : *Settings > Repository > Mirroring repositories* :
   - Git repository URL : `https://github.com/<votre-compte>/trinity-app.git`
   - Mirror direction : **Push**
   - Authentication : *Username and Password* → votre identifiant GitHub + **le token** (pas votre mot de passe)
   - laisser les autres options par défaut
4. *Mirror repository* puis bouton 🔄 *Update now* pour tester. Ensuite c'est automatique (quelques minutes après chaque push).

> Sens inverse (coder sur GitHub et faire tourner la CI sur GitLab) : le *pull mirroring* de GitLab est payant ;
> il faudrait une GitHub Action qui pousse vers GitLab. Plus compliqué, donc on garde GitLab comme dépôt principal.

## 7. Vérifier que l'historique ne contient pas de secret

```bash
git log --all -p | grep -inE "password|secret|token|PRIVATE KEY"
```

Les premiers commits du projet contenaient un mot de passe de démonstration. L'historique a été **nettoyé** avec
`git filter-repo --replace-text` : dans tous les anciens commits, ce mot de passe a été remplacé par une variable
(`${POSTGRES_PASSWORD}`) ou par `change-me`. Les anciennes versions ont ensuite été supprimées de GitLab
(*Settings > Repository > Repository maintenance > Repository cleanup*). La commande ci-dessus ne trouve plus aucun mot de passe.
