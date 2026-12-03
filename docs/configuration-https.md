# Accéder à SonarQube en HTTPS

Ce guide installe Nginx **sur la VM** comme reverse proxy : les clients accèdent à `https://sonar.exemple.fr` sur le port 443 et Nginx transmet les requêtes à SonarQube sur `127.0.0.1:9000`. Conservez le port local défini dans `compose.yaml` ; n'ouvrez pas le port 9000 dans Azure. PostgreSQL reste privé. Le HTTPS protège le trajet entre le client et Nginx ; Nginx et SonarQube communiquent localement en HTTP.

## 1. Prérequis réseau et DNS

- SonarQube doit fonctionner selon le [guide d'installation](installation-sonarqube.md), notamment la vérification de `/api/system/status`.
- Disposez d'un nom de domaine public, par exemple `sonar.exemple.fr`, et créez un enregistrement DNS `A` pointant vers l'adresse IPv4 publique de la VM. Utilisez de préférence une adresse IP publique Azure statique. Attendez la propagation DNS avant de continuer. Si un enregistrement `AAAA` existe, son adresse IPv6 doit aussi atteindre cette VM et autoriser les connexions nécessaires.
- Dans le portail Azure, consultez **VM > Mise en réseau** et les groupes de sécurité réseau (NSG) applicables à la carte réseau et au sous-réseau. Ajoutez des règles entrantes TCP autorisant le port **443** depuis les adresses de confiance, et le port **80** depuis Internet pour le défi HTTP-01 de Let's Encrypt, à l'émission **et aux renouvellements**. Choisissez des priorités disponibles plus élevées que les éventuelles règles de refus correspondantes : dans Azure, un nombre plus petit est prioritaire. Vérifiez les règles effectives à tous les niveaux et, le cas échéant, les pare-feu intermédiaires. Conservez SSH accessible uniquement aux sources autorisées.
- Si UFW est activé, autorisez également TCP 80 et TCP 443 pour les sources appropriées, sans supprimer les règles SSH existantes. Vérifiez les règles avant activation ou modification : `sudo ufw status numbered`. Docker peut contourner UFW pour ses ports publiés ; l'écoute SonarQube doit rester limitée à `127.0.0.1`.

Cette procédure utilise le défi HTTP-01 : le port 80 et le nom de domaine doivent être accessibles publiquement par Let's Encrypt. Pour une VM strictement privée ou si le port 80 ne peut pas être ouvert, utilisez plutôt un certificat fourni par votre organisation ou un défi DNS-01 avec un client et des droits DNS adaptés ; la procédure ci-dessous ne s'applique pas telle quelle.

## 2. Installer Nginx et préparer le site

Exécutez ces commandes sur la VM. Si Nginx est déjà utilisé, vérifiez sa configuration et les sites existants avant toute modification. Les ports 80 et 443 doivent être disponibles pour Nginx.

```bash
sudo apt-get update
sudo apt-get install -y nginx certbot python3-certbot-nginx
sudo systemctl enable --now nginx
sudo ss -ltnp | grep -E ':(80|443|9000)\b'
```

Créez `/etc/nginx/sites-available/sonarqube` avec le contenu suivant. Remplacez `sonar.exemple.fr` par votre nom DNS réel :

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name sonar.exemple.fr;

    location / {
        return 404;
    }
}
```

Cette configuration provisoire ne publie pas SonarQube en HTTP. Activez le site et vérifiez Nginx :

```bash
sudo ln -s /etc/nginx/sites-available/sonarqube /etc/nginx/sites-enabled/sonarqube
sudo nginx -t
sudo systemctl reload nginx
```

Si le lien existe déjà, vérifiez sa destination et la configuration en place au lieu de l'écraser. Assurez-vous qu'aucun autre bloc Nginx ne déclare le même `server_name`.

## 3. Obtenir le certificat et activer le proxy

Remplacez le nom dans la commande suivante. Certbot demande une adresse e-mail et l'acceptation des conditions, vérifie le domaine par HTTP et configure le certificat dans Nginx :

```bash
sudo certbot --nginx --redirect -d sonar.exemple.fr
```

En cas d'échec, ne poursuivez pas avant d'avoir corrigé le DNS, le port 80, les règles Azure et les éventuels pare-feu. Les journaux sont disponibles dans `/var/log/letsencrypt/`.

Après succès, éditez `/etc/nginx/sites-available/sonarqube`. Dans le bloc `server` HTTPS correspondant au domaine, que Certbot a créé avec `listen 443 ssl`, remplacez le bloc `location /` provisoire par :

```nginx
location / {
    proxy_pass http://127.0.0.1:9000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto https;
}
```

Conservez les directives de certificat gérées par Certbot ainsi que la redirection HTTP vers HTTPS. Vérifiez et rechargez la configuration :

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl is-enabled nginx
sudo systemctl is-active nginx
```

Le service Nginx activé redémarre avec la VM ; Docker redémarre les conteneurs comme indiqué dans le guide d'installation. Nginx peut temporairement retourner une erreur 502 pendant le démarrage de SonarQube.

## 4. Vérifier et configurer SonarQube

Depuis un poste autorisé, ouvrez `https://sonar.exemple.fr` et vérifiez que le certificat est valide et que l'interface s'affiche. Vérifiez aussi l'état et la redirection HTTP :

```bash
curl -fsS https://sonar.exemple.fr/api/system/status
curl -I http://sonar.exemple.fr/
```

Le premier résultat doit indiquer `"status":"UP"` et le second une redirection vers HTTPS. Connectez-vous et changez le mot de passe administrateur initial si ce n'est pas déjà fait. Dans **Administration > Configuration > General settings > General > General**, renseignez **Server base URL** avec `https://sonar.exemple.fr`. Configurez aussi les droits d'accès SonarQube adaptés aux utilisateurs et projets : le certificat HTTPS ne remplace pas l'authentification.

## 5. Renouvellement et dépannage

Certbot renouvelle les certificats arrivant à expiration via son mécanisme planifié ; vérifiez qu'il est actif et testez le renouvellement :

```bash
systemctl list-timers --all | grep certbot
sudo certbot renew --dry-run
```

Le port 80 doit rester accessible publiquement pour les renouvellements HTTP-01. Surveillez l'expiration du certificat. Si le test échoue, consultez `/var/log/letsencrypt/letsencrypt.log`.

- **502 Bad Gateway** : vérifiez `sudo docker compose ps`, les journaux SonarQube et `curl http://127.0.0.1:9000/api/system/status` depuis la VM.
- **Connexion impossible** : vérifiez le DNS, les règles NSG effectives, les pare-feu, `sudo systemctl status nginx` et `sudo nginx -t`.
- **Certificat invalide** : utilisez le nom DNS inscrit dans le certificat, vérifiez son expiration et le renouvellement Certbot.

Sources : [reverse proxy SonarQube](https://docs.sonarsource.com/sonarqube-community-build/server-installation/network-security/securing-behind-proxy), [URL de base SonarQube](https://docs.sonarsource.com/sonarqube-community-build/instance-administration/server-base-url), [certificats TLS sur Ubuntu](https://ubuntu.com/server/docs/how-to/security/obtain-tls-certificates/), [NSG Azure](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works).
