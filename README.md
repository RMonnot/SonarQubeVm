# SonarQube Community sur une VM Azure

Ce dépôt permet d'installer Docker Engine sur Ubuntu 24.04 LTS puis de lancer SonarQube Community Build et PostgreSQL avec Docker Compose. Les données sont conservées dans des volumes Docker. Les conteneurs démarrent automatiquement avec Docker après un redémarrage de la VM, sauf s'ils ont été arrêtés manuellement.

1. [Installer Docker sur la VM](docs/installation-docker.md).
2. [Installer et exploiter SonarQube](docs/installation-sonarqube.md).
3. [Configurer l'accès HTTPS sur le port 443](docs/configuration-https.md).

La configuration publie SonarQube uniquement sur `127.0.0.1:9000` de la VM. L'accès initial se fait par tunnel SSH ; pour un accès partagé, Nginx peut servir de reverse proxy HTTPS sur le port 443. PostgreSQL n'est pas publié sur le réseau de la VM.
