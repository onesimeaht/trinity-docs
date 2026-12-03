# Installation

Trois façons d'installer Trinity, selon le besoin :

| Où | Pour quoi faire | Méthode |
| --- | --- | --- |
| [En local avec Docker](#1-en-local-avec-docker-recommandé) | développer, tester l'application | `docker compose` + `Dockerfile.dev` |
| [En local sans Docker](#2-en-local-sans-docker) | développer sans Docker | Node.js + PostgreSQL installés sur le PC |
| [Sur le serveur](#3-sur-le-serveur-staging-et-production) | staging et production | images construites par GitLab, déployées par le pipeline |

---

## 1. En local avec Docker (recommandé)

### Prérequis

| Outil | Version | Vérifier |
| --- | --- | --- |
| Git | toute version récente | `git --version` |
| Docker | 24 ou plus | `docker --version` |
| Docker Compose | v2 | `docker compose version` |

Sous Windows, utiliser **WSL 2** (Ubuntu) avec Docker installé dans WSL ou Docker Desktop.

### Étapes

**1. Récupérer le code**

```bash
git clone git@gitlab.com:Jordanamouzoun/trinity-app.git
cd trinity-app
```

**2. Créer le fichier `.env`** (mots de passe locaux, jamais commité : il est dans `.gitignore`)

```bash
printf 'POSTGRES_USER=trinity\nPOSTGRES_PASSWORD=%s\nPOSTGRES_DB=trinity\n' "$(openssl rand -hex 16)" > .env
```

**3. Lancer l'application**

```bash
docker compose up --build
```

Docker construit les images de développement, démarre PostgreSQL, attend qu'il soit prêt, puis lance l'API et le site.

**4. Vérifier**

| Quoi | Adresse | Résultat attendu |
| --- | --- | --- |
| Site | <http://localhost:5173> | la liste de tâches, « État : API et base OK » |
| API | <http://localhost:3000/api/health> | `{"status":"ok","database":"up"}` |

Le code est partagé avec le conteneur : toute modification dans `backend/` ou `frontend/` est prise en compte
immédiatement, sans relancer.

### Commandes du quotidien

```bash
docker compose up -d            # lancer en arrière-plan
docker compose logs -f backend  # suivre les logs de l'API
docker compose ps               # état des conteneurs
docker compose down             # arrêter (les données de la base sont gardées)
docker compose down -v          # arrêter ET effacer la base de dev
```

### Lancer les tests

```bash
cd backend
npm install
npm test
```

Les tests n'ont pas besoin de la base (elle est simulée), voir [Tests](TESTS.md).

---

## 2. En local sans Docker

Utile si Docker n'est pas disponible. Prérequis : **Node.js 20** et **PostgreSQL 16**.

**1. Installer et démarrer PostgreSQL** (Ubuntu / WSL)

```bash
sudo apt install -y postgresql
sudo service postgresql start
```

**2. Créer l'utilisateur et la base** : le mot de passe est passé en paramètre, il n'est jamais écrit dans le dépôt

```bash
sudo -u postgres psql -v db_password='mon-mot-de-passe' -f db/setup.sql
```

**3. Lancer l'API** (terminal 1)

```bash
cd backend
npm install
DB_PASSWORD='mon-mot-de-passe' npm run dev
```

Les autres réglages ont une valeur par défaut (`localhost`, port `5432`, utilisateur et base `trinity`).
Le modèle complet est dans `backend/.env.example`.

**4. Lancer le site** (terminal 2)

```bash
cd frontend
npm install
npm run dev
```

Le site est sur <http://localhost:5173>. Vite transmet les appels `/api` à l'API sur `localhost:3000`.

---

## 3. Sur le serveur (staging et production)

Sur le serveur, **on n'installe pas le code** : on y fait tourner les images Docker construites par le pipeline GitLab.
Staging et production tournent sur la même machine, dans deux dossiers et sur deux ports différents.

| Environnement | Branche | Dossier | Port |
| --- | --- | --- | --- |
| Staging | `dev` | `/opt/trinity-staging` | `8080` |
| Production | `main` | `/opt/trinity-prod` | `80` |

### Prérequis

- Une VM **Debian 12** ou **Ubuntu Server**, sans interface graphique (2 vCPU, 2 à 4 Go de RAM, 20 Go de disque).
- Un accès SSH **par clé uniquement**.
- Le **GitLab Runner** installé et connecté (voir [Runner GitLab](RUNNER.md)).

### Étape 1 : sécuriser et préparer la VM

```bash
sudo apt update && sudo apt upgrade -y

# Pare-feu : on n'ouvre que SSH et les ports de l'application
sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp       # production
sudo ufw allow 8080/tcp     # staging
sudo ufw enable

# Désactiver la connexion SSH par mot de passe
sudo sed -i 's/^#\?PasswordAuthentication .*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

!!! warning "Avant de désactiver les mots de passe"
    Vérifiez que votre connexion **par clé** fonctionne depuis un autre terminal, sinon vous perdez l'accès à la VM.

### Étape 2 : installer Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
docker --version && docker compose version
```

### Étape 3 : créer l'utilisateur de déploiement

Le pipeline se connecte avec un utilisateur dédié, `deploy`, qui peut utiliser Docker mais n'a pas de mot de passe.

```bash
sudo adduser --disabled-password --gecos "" deploy
sudo usermod -aG docker deploy
sudo mkdir -p /opt/trinity-staging /opt/trinity-prod
sudo chown deploy:deploy /opt/trinity-staging /opt/trinity-prod
```

Puis créer la clé SSH de déploiement et l'autoriser : voir
[Runner GitLab, section 5](RUNNER.md#5-préparer-le-serveur-dapplication-vm-serveur).

### Étape 4 : configurer GitLab

Dans GitLab, renseigner les variables CI/CD (`DEPLOY_HOST`, `DEPLOY_USER`, `SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS`,
et `ENV_FILE` pour chaque environnement) : voir [Mise en place GitLab](SETUP.md#4-variables-cicd-les-secrets).

`ENV_FILE` contient les mots de passe du serveur. C'est lui qui devient le fichier `.env` sur la VM :

```
POSTGRES_USER=trinity
POSTGRES_PASSWORD=<mot de passe généré avec openssl rand -hex 16>
POSTGRES_DB=trinity
HTTP_PORT=8080      # 80 pour la production
```

### Étape 5 : premier déploiement

Il n'y a **rien à lancer à la main** : un push suffit.

```bash
git checkout dev
git merge ma-branche
git push            # → pipeline : test → build → déploiement en staging
```

Le job de déploiement :

1. copie `docker-compose.prod.yml`, `proxy.conf` et `deploy.sh` dans `/opt/trinity-staging` ;
2. copie `ENV_FILE` en `.env` ;
3. connecte le serveur au registre d'images de GitLab ;
4. lance `deploy.sh`, qui démarre la nouvelle version **sans coupure**.

Pour la production : merge request `dev` → `main`.

### Étape 6 : vérifier

```bash
# Depuis n'importe quel PC
curl http://IP_DU_SERVEUR:8080/api/health    # staging
curl http://IP_DU_SERVEUR/api/health         # production

# Sur la VM
cd /opt/trinity-staging
docker compose -f docker-compose.prod.yml ps        # tous les services "healthy"
docker compose -f docker-compose.prod.yml logs --tail 50 backend
```

Dans GitLab : *Operate > Environments* montre la version déployée sur chaque environnement.

### Déployer à la main (dépannage)

Si le pipeline est indisponible, on peut relancer un déploiement depuis la VM, avec une version déjà construite
(son tag est le SHA court du commit, visible dans *Deploy > Container Registry*) :

```bash
cd /opt/trinity-prod
docker login registry.gitlab.com          # avec un jeton d'accès GitLab (scope read_registry)
bash deploy.sh registry.gitlab.com/jordanamouzoun/trinity-app <sha_du_commit>
```

Pour revenir à une version précédente, préférer le bouton **Rollback** de GitLab
(*Operate > Environments > production*).

---

## 4. Problèmes fréquents

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `copie .env.example en .env` au lancement | fichier `.env` absent | le créer (étape 2 de l'installation locale) |
| `nodemon: not found` / `vite: not found` | `npm install` n'a rien pu télécharger pendant le build | réparer le réseau, puis `docker compose build --no-cache` et `docker compose up -d --force-recreate --renew-anon-volumes` |
| `npm error Exit handler never called!` sous WSL | DNS / IPv6 cassé dans les conteneurs | `wsl --shutdown` dans PowerShell, puis vérifier `docker run --rm alpine nslookup registry.npmjs.org` |
| `port is already allocated` | 3000 ou 5173 déjà utilisé | arrêter l'autre programme, ou changer le port de gauche dans `ports:` |
| Site : « API injoignable » | le backend n'a pas démarré | `docker compose logs backend` |
| Pipeline : `SSH_PRIVATE_KEY doit être de type File` | variable GitLab mal créée | la recréer avec le type **File** |
| Pipeline : `Permission denied (publickey)` | clé de déploiement non autorisée sur la VM | vérifier `/home/deploy/.ssh/authorized_keys` |
| Déploiement : `FAILURE: the new version of … does not work` | le healthcheck échoue | lire les 30 lignes de logs affichées par `deploy.sh` ; l'ancienne version continue de tourner |
