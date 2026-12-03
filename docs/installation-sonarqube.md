# Installer SonarQube Community Build

Ces étapes s'exécutent sur la VM Ubuntu après [l'installation de Docker](installation-docker.md). Elles supposent un déploiement sur une seule VM, avec un disque persistant local et un accès SSH fonctionnel. Pour une utilisation en production, prévoyez sauvegardes, supervision, mises à jour et accès HTTPS adapté à votre environnement.

## 1. Préparer Linux

SonarQube utilise Elasticsearch et nécessite des limites système adaptées. Si ces valeurs sont déjà plus élevées sur la VM, conservez les valeurs les plus élevées.

```bash
sysctl vm.max_map_count fs.file-max
```

Définissez dans `/etc/sysctl.d/99-sonarqube.conf` des valeurs au moins égales à celles ci-dessous, en adaptant les valeurs si nécessaire :

```text
vm.max_map_count=524288
fs.file-max=131072
```

Appliquez puis vérifiez :

```bash
sudo sysctl -p /etc/sysctl.d/99-sonarqube.conf
sysctl vm.max_map_count fs.file-max
```

Les limites de fichiers et de processus du conteneur SonarQube sont définies dans `compose.yaml`. Ces paramètres sont persistants après redémarrage.

## 2. Récupérer le dépôt et créer le mot de passe

```bash
sudo apt-get install -y git openssl
git clone https://github.com/RMonnot/SonarQubeVm.git
cd SonarQubeVm
umask 077
printf 'POSTGRES_PASSWORD=%s\n' "$(openssl rand -hex 32)" > .env
chmod 600 .env
```

Le fichier `.env` contient le mot de passe PostgreSQL et ne doit être ni partagé ni commité. Il est ignoré par Git. Les utilisateurs ayant accès à Docker peuvent néanmoins accéder aux variables des conteneurs. Sauvegardez ce secret dans un coffre adapté. Si le dépôt est déjà présent, placez-vous dans son répertoire au lieu de le cloner. Ne régénérez pas `.env` pour une installation existante : modifier cette variable ne change pas le mot de passe déjà enregistré dans PostgreSQL.

## 3. Démarrer et vérifier

Depuis le répertoire du dépôt :

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f sonarqube
```

Quittez les journaux avec `Ctrl+C`. Le premier démarrage peut prendre plusieurs minutes. Depuis la VM, vérifiez que le statut vaut `UP` :

```bash
curl -fsS http://127.0.0.1:9000/api/system/status
```

La base PostgreSQL doit d'abord être prête pour le premier lancement de SonarQube. Les deux services utilisent `restart: unless-stopped` : Docker les relance après un redémarrage de la VM ou une sortie inattendue. Au redémarrage du démon, Docker ne réévalue pas l'ordre de démarrage Compose ; si la base n'est pas encore prête, SonarQube peut redémarrer pendant son initialisation. Si vous avez arrêté les conteneurs explicitement, relancez-les avec `sudo docker compose up -d`. Les volumes et le fichier `.env` doivent rester disponibles sur le disque de la VM.

## 4. Accéder à l'interface

Depuis votre **poste local**, établissez un tunnel et gardez la session ouverte :

```bash
ssh -L 9000:127.0.0.1:9000 UTILISATEUR@ADRESSE_VM
```

Utilisez l'adresse et, si nécessaire, les options de clé SSH correspondant à votre VM. Ouvrez ensuite <http://localhost:9000> sur votre poste. Si son port 9000 est déjà utilisé, remplacez le premier `9000` du tunnel par un port libre et utilisez ce port dans le navigateur.

Connectez-vous avec `admin` / `admin` puis changez immédiatement le mot de passe demandé. Le trafic du tunnel est chiffré par SSH. Autorisez SSH dans le groupe de sécurité réseau Azure uniquement depuis les adresses de confiance, ou utilisez votre accès privé habituel. Aucun port 9000 public n'est nécessaire.

Pour un accès partagé sur le port HTTPS 443, suivez le [guide de configuration HTTPS](configuration-https.md). N'exposez pas directement le port HTTP 9000 sur Internet. Attention : les ports publiés par Docker peuvent contourner les règles UFW ; ne vous reposez pas sur UFW seul.

## 5. Exploitation et persistance

```bash
sudo docker compose ps
sudo docker compose logs --tail=100 sonarqube
sudo docker compose logs --tail=100 db
sudo docker compose stop
sudo docker compose up -d
```

`stop` arrête les conteneurs jusqu'à leur relance manuelle. `down` supprime les conteneurs et le réseau mais conserve les volumes. **Ne lancez pas `docker compose down -v`, `docker volume prune` ou une commande de nettoyage de volumes sans avoir vérifié leur impact** : les données pourraient être supprimées.

Sauvegardez régulièrement la base PostgreSQL, les extensions SonarQube et les secrets sur un stockage distinct, puis testez la restauration. Les volumes locaux seuls ne protègent pas contre la perte de la VM ou du disque. Planifiez les mises à jour : les versions d'images sont fixées dans `compose.yaml`, et les changements de version peuvent nécessiter une migration de base de données. Consultez les instructions de mise à jour SonarQube et PostgreSQL avant de modifier les tags ; ne changez pas simplement la version majeure de PostgreSQL sur un volume existant.

## Dépannage

- **SonarQube ne démarre pas** : vérifiez les journaux, les valeurs `sysctl`, la mémoire et l'espace disque disponibles.
- **Base inaccessible** : vérifiez `sudo docker compose ps` et les journaux `db` ; assurez-vous que `.env` correspond au mot de passe initial de la base.
- **Interface inaccessible** : vérifiez que le statut est `UP`, que le tunnel SSH est ouvert et que le port local choisi est libre.

Sources : [prérequis Linux SonarQube](https://docs.sonarsource.com/sonarqube-community-build/server-installation/pre-installation/linux), [installation Docker SonarQube](https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/set-up-and-start-container), [redémarrage automatique Docker](https://docs.docker.com/engine/containers/start-containers-automatically/), [pare-feu Docker](https://docs.docker.com/engine/network/packet-filtering-firewalls/).
