# Installer Docker Engine sur Ubuntu 24.04 LTS

Ces commandes s'exécutent sur la VM, avec un compte disposant de `sudo` et d'un accès Internet. Connectez-vous par SSH en utilisant l'adresse publique ou privée accessible de la VM. Prévoyez une architecture 64 bits, au moins 2 vCPU et suffisamment de mémoire : SonarQube nécessite 4 Go pour démarrer, 8 Go sont recommandés en production, sans compter PostgreSQL et l'OS. Prévoyez aussi un disque persistant avec suffisamment d'espace libre.

## 1. Installer depuis le dépôt officiel Docker

Sur une VM neuve, installez les prérequis puis ajoutez la clé et le dépôt officiels :

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Si Docker ou un moteur de conteneurs est déjà installé, vérifiez les paquets en conflit et les conséquences de leur suppression dans la [documentation Docker](https://docs.docker.com/engine/install/ubuntu/) avant de continuer. Ne supprimez pas les données existantes sans sauvegarde.

## 2. Activer et vérifier Docker

```bash
sudo systemctl enable --now docker
sudo systemctl is-enabled docker
sudo systemctl is-active docker
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

L'activation du service Docker est nécessaire au redémarrage automatique des conteneurs après un redémarrage de la VM. Les guides utilisent `sudo` pour Docker ; l'ajout d'un utilisateur au groupe `docker` lui donne des privilèges équivalents à root.

Passez ensuite à [l'installation de SonarQube](installation-sonarqube.md).

Source : [installation officielle de Docker Engine sur Ubuntu](https://docs.docker.com/engine/install/ubuntu/).
