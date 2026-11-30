# Installer et configurer le GitLab Runner (VM)

## Architecture des machines

```mermaid
flowchart LR
    GL[Serveur GitLab] <-->|le runner interroge GitLab<br/>HTTPS sortant uniquement| R[VM Runner<br/>gitlab-runner + Docker]
    R -->|SSH + clé de déploiement| S[VM Serveur d'application<br/>Docker : staging :8080 + prod :80]
    S -->|docker pull| GL
```

- **VM Runner** : exécute les jobs (tests, builds) dans des conteneurs jetables.
- **VM Serveur** : héberge staging et production (projets Docker séparés, ports différents).
  Avec peu de ressources, la même VM peut jouer les deux rôles : mettez son IP dans `DEPLOY_HOST`.

VM légère conseillée : Debian 12 *netinst*, sans interface graphique, 2 vCPU, 4 Go de RAM, 20 Go de disque, SSH activé.

## 1. Installer Docker (sur chaque VM)

```bash
sudo apt update && sudo apt install -y ca-certificates curl
curl -fsSL https://get.docker.com | sudo sh
docker --version && docker compose version
```

## 2. Installer GitLab Runner (VM Runner)

```bash
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install -y gitlab-runner
gitlab-runner --version
```

## 3. Créer le runner dans GitLab

Projet GitLab > *Settings > CI/CD > Runners* > **New project runner** :
- Tags : `trinity`
- décocher *Run untagged jobs*
- *Create runner* → GitLab affiche une commande avec un jeton `glrt-…` (**ne jamais le commiter**).

## 4. Enregistrer le runner (VM Runner)

```bash
sudo gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.com" \
  --token "glrt-XXXXXXXX" \
  --executor "docker" \
  --docker-image "alpine:3.20" \
  --docker-privileged \
  --docker-volumes "/certs/client" \
  --description "trinity-runner"
```

- `--url` : l'adresse de **votre** serveur GitLab (celui de l'école ou gitlab.com).
- `--docker-privileged` + `/certs/client` : nécessaires pour construire des images avec Docker-in-Docker.

Vérifier :

```bash
sudo gitlab-runner verify
sudo gitlab-runner status
sudo cat /etc/gitlab-runner/config.toml   # concurrent, privileged = true, volumes…
```

Dans GitLab, le runner apparaît avec une pastille verte. Pour la soutenance (« preuve de connexion + test simple »),
lancer un pipeline : les jobs affichent `Running on runner-xxxx via trinity-runner`.

Optionnel : `sudo sed -i 's/^concurrent = .*/concurrent = 2/' /etc/gitlab-runner/config.toml && sudo gitlab-runner restart`
pour exécuter les jobs en parallèle.

## 5. Préparer le serveur d'application (VM Serveur)

```bash
# Utilisateur dédié au déploiement, autorisé à utiliser Docker
sudo adduser --disabled-password --gecos "" deploy
sudo usermod -aG docker deploy
sudo mkdir -p /opt/trinity-staging /opt/trinity-prod
sudo chown deploy:deploy /opt/trinity-staging /opt/trinity-prod
```

Créer une paire de clés dédiée au déploiement et autoriser la clé publique pour `deploy`
(l'utilisateur `deploy` n'a pas de mot de passe : `ssh-copy-id` ne marcherait pas, on copie donc la clé à la main) :

```bash
ssh-keygen -t ed25519 -C "gitlab-deploy-trinity" -f ~/trinity_deploy -N ""
sudo mkdir -p /home/deploy/.ssh
sudo cp ~/trinity_deploy.pub /home/deploy/.ssh/authorized_keys
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 700 /home/deploy/.ssh && sudo chmod 600 /home/deploy/.ssh/authorized_keys

ssh -i ~/trinity_deploy deploy@IP_DU_SERVEUR "docker ps"     # test : doit afficher l'en-tête CONTAINER ID…
ssh-keyscan -t ed25519 IP_DU_SERVEUR                         # => valeur de SSH_KNOWN_HOSTS
```

Le contenu de `trinity_deploy` (clé privée) va dans GitLab (voir [SETUP.md](SETUP.md)), puis **supprimez le fichier** (`rm ~/trinity_deploy`).
Ne mettez jamais ces fichiers dans le dépôt.
