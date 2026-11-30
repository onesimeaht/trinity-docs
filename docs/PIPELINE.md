# Le pipeline CI/CD

Fichier : `.gitlab-ci.yml` (à la racine du dépôt). Il se lance **à chaque `git push`**, sur toutes les branches.

## Le schéma

```mermaid
flowchart TD
    A([git push]) --> T1[test-backend<br/>tests Jest]
    A --> T2[test-frontend<br/>le site compile ?]
    T1 --> B[build<br/>construit et range les images<br/>dans le registre GitLab]
    T2 --> B
    T1 -->|un test échoue| X([STOP : rien n'est déployé])
    B -->|branche dev| S[deploy-staging<br/>serveur, port 8080]
    B -->|branche main| P[deploy-production<br/>serveur, port 80]
    B -->|autre branche| F([Fin : le code est vérifié])
    S --> D[deploy.sh<br/>mise à jour sans coupure]
    P --> D
```

## Vue d'ensemble : qui parle à qui

```mermaid
flowchart LR
    DEV([Développeur]) -->|1. git push / merge request| GL

    subgraph GL[Serveur GitLab]
        REPO[(Dépôt Git<br/>branches dev / main protégées)]
        CI[Orchestrateur CI<br/>.gitlab-ci.yml]
        VARS[[Variables CI/CD<br/>protégées, masquées]]
        REG[(Container Registry<br/>images backend / frontend<br/>tag = SHA du commit)]
        ENV[Environnements<br/>staging / production<br/>+ Rollback]
    end

    subgraph VMR[VM Runner]
        RUN[gitlab-runner<br/>tag trinity<br/>executor Docker]
        JOB[Conteneurs jetables<br/>node:20-alpine, docker:27 + dind, alpine]
    end

    subgraph VMS[VM Serveur d'application]
        STG[/opt/trinity-staging<br/>port 8080/]
        PRD[/opt/trinity-prod<br/>port 80/]
    end

    REPO --> CI
    RUN -->|2. demande du travail<br/>HTTPS sortant| CI
    RUN --> JOB
    JOB -->|3. résultats tests JUnit<br/>+ couverture| CI
    JOB -->|4. docker push| REG
    VARS -.->|5. clé SSH, ENV_FILE| JOB
    JOB -->|6. SSH + scp| STG
    JOB -->|6. SSH + scp| PRD
    STG -->|7. docker pull| REG
    PRD -->|7. docker pull| REG
    CI --> ENV
    USR([Utilisateurs]) -->|HTTP| PRD
```

1. Le développeur pousse du code (sur `main`, uniquement via merge request).
2. Le runner, installé sur notre VM, interroge GitLab et récupère les jobs portant le tag `trinity`.
   C'est toujours lui qui contacte GitLab : aucun port n'a besoin d'être ouvert sur la VM runner.
3. Chaque job tourne dans un conteneur neuf, détruit à la fin. Les résultats des tests remontent dans GitLab.
4. Le job `build` pousse les images de production dans le registre.
5. Seuls les jobs des branches protégées reçoivent les secrets (variables **protected**).
6. Le job de déploiement copie les fichiers sur le serveur par SSH.
7. Le serveur télécharge les images de ce commit et les démarre sans coupure.

## Détail des jobs

| Stage | Job | Image | Quand | Produit |
| --- | --- | --- | --- | --- |
| `test` | `test-backend` | `node:20-alpine` | toutes les branches | `junit.xml` (onglet Tests), % de couverture |
| `test` | `test-frontend` | `node:20-alpine` | toutes les branches | le site compile |
| `build` | `build` | `docker:27` + service `docker:27-dind` | toutes les branches, si les tests passent | `…/backend:<sha>` et `…/frontend:<sha>` dans le registre |
| `deploy` | `deploy-staging` | `alpine:3.20` | branche `dev` | environnement `staging` mis à jour |
| `deploy` | `deploy-production` | `alpine:3.20` | branche `main` | environnement `production` mis à jour |

Les deux jobs de déploiement partagent le même modèle (`.deploy`). Seuls changent le dossier cible et l'environnement.

## Le déploiement pas à pas

```mermaid
sequenceDiagram
    participant J as Job deploy (runner)
    participant S as Serveur
    participant R as Registre GitLab
    participant N as Proxy Nginx

    J->>S: scp docker-compose.prod.yml, proxy.conf, deploy.sh
    J->>S: scp ENV_FILE → .env (mots de passe)
    J->>S: docker login (CI_JOB_TOKEN, temporaire)
    J->>S: bash deploy.sh <registre> <sha>
    S->>R: docker compose pull backend frontend
    S->>S: démarre db + proxy si besoin
    loop pour backend puis frontend
        S->>S: lance un 2ᵉ conteneur (nouvelle version)
        S->>S: attend healthcheck = healthy (60 s max)
        alt nouvelle version en bonne santé
            N-->>S: répartit le trafic sur les 2 conteneurs
            S->>S: arrête l'ancien conteneur
        else nouvelle version en échec
            S->>S: supprime la nouvelle, garde l'ancienne
            S-->>J: exit 1 → pipeline rouge
        end
    end
    S->>N: vérification finale GET /api/health
    S-->>J: déploiement terminé
```

## Qui déclenche quoi

| Je pousse sur… | Test | Build | Déploiement |
| --- | :-: | :-: | --- |
| une autre branche | ✅ | ✅ | aucun |
| `dev` | ✅ | ✅ | **staging**, automatique |
| `main` | ✅ | ✅ | **production**, automatique |

Le chemin d'une modification : `ma-branche` → merge request vers `dev` (staging) → merge request vers `main` (production).

## Les 3 étapes

**1. Test**
- `test-backend` : installe les dépendances et lance les tests. Les résultats s'affichent dans l'onglet **Tests** du
  pipeline (fichier `junit.xml`) et le pourcentage de code testé s'affiche sur le job.
- `test-frontend` : vérifie que le site compile.
- Si un de ces jobs échoue, le pipeline s'arrête.

**2. Build**
- Construit les deux images de production (`Dockerfile.prod`).
- Leur donne comme nom de version le numéro du commit (ex. `7f29081`).
- Les range dans le registre d'images de GitLab (*Deploy > Container Registry*).

**3. Deploy** (seulement sur `dev` et `main`)
1. copie `docker-compose.prod.yml`, `proxy.conf` et `deploy.sh` sur le serveur ;
2. copie les mots de passe (variable GitLab `ENV_FILE`) dans le fichier `.env` du serveur ;
3. connecte le serveur au registre d'images de GitLab ;
4. lance `deploy.sh`, qui fait la mise à jour sans coupure (voir [ARCHITECTURE.md](ARCHITECTURE.md#6-la-mise-à-jour-sans-coupure)).

## Où regarder

- *Build > Pipelines* : chaque étape et son log.
- *Build > Pipelines > (un pipeline) > Tests* : résultat de chaque test.
- *Operate > Environments* : quelle version tourne en staging et en production, et le bouton **Rollback**.
