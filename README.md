# SonarQube Community sur une VM Azure Ubuntu 24.04

Ce guide installe la dernière version de **SonarQube Community Build** dans Docker, avec une base PostgreSQL persistante, sur une VM Ubuntu 24.04 LTS neuve. L'accès initial se fait par un tunnel SSH : le port SonarQube n'est pas exposé sur Internet.

## 1. Prérequis Azure

- Une VM Ubuntu 24.04 LTS 64 bits, accessible en SSH avec un compte disposant de `sudo`, et une clé SSH configurée.
- Au moins 2 vCPU et 4 Go de RAM pour démarrer SonarQube ; prévoir **au moins 8 Go pour la production**, davantage selon la charge. La base et Docker utilisent aussi les ressources de la VM. Prévoir suffisamment d'espace disque pour le système, les images et les données, et surveiller son occupation.
- Une connexion sortante vers les dépôts Ubuntu et Docker et vers Docker Hub.
- Dans le portail Azure, relever l'adresse IP publique de la VM. Dans **VM > Mise en réseau**, autoriser le port TCP 22 dans le groupe de sécurité réseau (NSG), uniquement depuis l'adresse IP publique de votre poste ou un réseau d'administration de confiance. Vérifier également les règles du NSG du sous-réseau s'il y en a un. Ne pas ouvrir les ports 9000 et 5432 sur Internet.

Depuis votre poste, connectez-vous (remplacez les valeurs entre chevrons) :

```bash
ssh -i <chemin-vers-cle-privee> <utilisateur>@<ip-publique-vm>
```

Les commandes des sections 2 à 5 s'exécutent **sur la VM**.

## 2. Installer Docker Engine et Docker Compose

Installer les mises à jour et ajouter le dépôt officiel Docker :

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl openssl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

La suite utilise `sudo` plutôt que d'ajouter l'utilisateur au groupe `docker`, qui donne des privilèges équivalents à root.

## 3. Configurer le noyau Linux

Elasticsearch, intégré à SonarQube, nécessite des limites spécifiques. Configurer ces paramètres sur **la VM**, pas dans le conteneur. Vérifiez d'abord les valeurs actuelles avec `sysctl vm.max_map_count fs.file-max` ; si l'une est supérieure au minimum ci-dessous, utilisez la valeur supérieure correspondante dans le fichier, afin de ne pas la réduire :

```bash
sudo tee /etc/sysctl.d/99-sonarqube.conf > /dev/null <<'EOF'
vm.max_map_count=524288
fs.file-max=131072
EOF
sudo sysctl --system
sysctl vm.max_map_count fs.file-max
```

Les limites de fichiers ouverts et de processus du conteneur seront définies dans Compose.

## 4. Configurer et démarrer les conteneurs

Créer un répertoire privé et un mot de passe PostgreSQL aléatoire. Le fichier `.env` contient un secret : ne le partagez pas et ne le commitez pas.

```bash
mkdir -p ~/sonarqube
chmod 700 ~/sonarqube
cd ~/sonarqube
umask 077
printf 'POSTGRES_PASSWORD=%s\n' "$(openssl rand -hex 32)" > .env
```

Ne relancez pas cette génération sur une installation existante : PostgreSQL conserve son mot de passe initial dans son volume.

Créer `~/sonarqube/compose.yaml` :

```yaml
services:
  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Définir POSTGRES_PASSWORD dans .env}
      POSTGRES_DB: sonar
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar -d sonar"]
      interval: 10s
      timeout: 5s
      retries: 10

  sonarqube:
    image: sonarqube:community
    restart: unless-stopped
    stop_grace_period: 1h
    depends_on:
      db:
        condition: service_healthy
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: ${POSTGRES_PASSWORD:?Définir POSTGRES_PASSWORD dans .env}
    ports:
      - "127.0.0.1:9000:9000"
    ulimits:
      nofile:
        soft: 131072
        hard: 131072
      nproc: 8192
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

volumes:
  postgresql_data:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
```

Par exemple, utilisez `nano ~/sonarqube/compose.yaml`, collez le contenu, puis enregistrez. PostgreSQL n'a aucun port publié ; les services communiquent sur le réseau privé Compose. Les volumes nommés conservent les données lors du remplacement des conteneurs.

```bash
cd ~/sonarqube
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f sonarqube
```

Le premier démarrage peut prendre plusieurs minutes. Attendez le message indiquant que SonarQube est opérationnel ; quittez les journaux avec `Ctrl+C` sans arrêter les services. Le tag `community` pointe vers la version Community courante **au moment du téléchargement** ; il évolue dans le temps. En production, après validation, remplacez-le par le tag exact correspondant figurant sur [Docker Hub](https://hub.docker.com/_/sonarqube/tags) afin de maîtriser les mises à jour.

## 5. Se connecter

Sur **votre poste**, dans un autre terminal, ouvrez le tunnel et laissez-le actif :

```bash
ssh -i <chemin-vers-cle-privee> -L 9000:127.0.0.1:9000 <utilisateur>@<ip-publique-vm>
```

Ouvrez ensuite <http://localhost:9000> sur votre poste. Connectez-vous avec `admin` / `admin`, puis changez immédiatement le mot de passe lorsqu'il est demandé. Configurez vos utilisateurs et leurs droits avant utilisation.

Le tunnel protège le trafic entre votre poste et la VM, mais l'URL locale reste en HTTP. Pour un accès partagé ou pour les pipelines CI, mettez en place un accès réseau contrôlé et un reverse proxy HTTPS avec un certificat valide ; n'exposez pas directement le port 9000 en HTTP. Les ports publiés par Docker peuvent contourner UFW : ne comptez pas uniquement sur UFW pour les protéger. Le NSG doit aussi être configuré en conséquence.

## 6. Exploitation et dépannage

Depuis `~/sonarqube` sur la VM :

```bash
sudo docker compose ps
sudo docker compose logs --tail=100 sonarqube
sudo docker compose logs --tail=100 db
sudo docker compose restart
sudo docker compose down
```

`down` arrête les conteneurs sans supprimer les volumes. **N'utilisez pas `docker compose down -v`**, ni de commande de nettoyage des volumes, si vous souhaitez conserver les données. Le redémarrage de Docker et de la VM relance normalement les services grâce à `restart: unless-stopped`.

- Si SonarQube ne démarre pas, consultez ses journaux, vérifiez `sysctl vm.max_map_count fs.file-max`, la mémoire et l'espace disque (`free -h`, `df -h`).
- Si la base ne démarre pas, consultez ses journaux et vérifiez que le fichier `.env` correspond au mot de passe utilisé lors de la création du volume.
- Si la page est inaccessible, vérifiez l'état des conteneurs, le tunnel SSH et les règles NSG pour SSH. Sur la VM, `curl http://127.0.0.1:9000/api/system/status` permet de vérifier l'état du serveur.

### Sauvegardes et mises à jour

Planifiez des sauvegardes régulières de PostgreSQL, du fichier `.env` et des extensions/configurations nécessaires, stockées chiffrées hors de la VM. Testez leur restauration. Exemple de sauvegarde logique de la base, depuis `~/sonarqube` :

```bash
umask 077
sudo docker compose exec -T db pg_dump -U sonar sonar > sonar-backup.sql
```

Le fichier SQL contient des données potentiellement sensibles : protégez-le, transférez-le vers un stockage sécurisé et supprimez la copie locale selon votre politique de conservation. Une sauvegarde de la base seule ne comprend pas les extensions.

Avant toute mise à jour, sauvegardez et vérifiez les [instructions officielles de mise à jour](https://docs.sonarsource.com/sonarqube-community-build/server-update-and-maintenance/update/update), notamment les étapes intermédiaires, les plugins compatibles et la migration de la base. Testez d'abord sur une copie. Choisissez ensuite le nouveau tag SonarQube dans `compose.yaml`, puis exécutez `sudo docker compose pull` et `sudo docker compose up -d`. Si nécessaire, terminez la migration via `/setup` et surveillez les journaux. Ne changez pas simplement le numéro majeur de l'image PostgreSQL : une migration de ses données est nécessaire.

## Références

- [Installation de Docker Engine sur Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Prérequis de la VM SonarQube](https://docs.sonarsource.com/sonarqube-community-build/server-installation/server-host-requirements)
- [Paramètres Linux de SonarQube](https://docs.sonarsource.com/sonarqube-community-build/server-installation/pre-installation/linux)
- [Installation SonarQube avec Docker Compose](https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/set-up-and-start-container)
- [Versions de PostgreSQL prises en charge](https://docs.sonarsource.com/sonarqube-community-build/server-installation/installing-the-database)
- [Fonctionnement des groupes de sécurité réseau Azure](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
