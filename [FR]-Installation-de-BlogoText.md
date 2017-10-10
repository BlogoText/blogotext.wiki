
> **!** Ce document est en cours de rédaction.     
> **!** Ce document est destiné à BT >= 3.8

***

### Configuration Serveur requise
- Serveur Apache ou Nginx
- Serveur MySQL ou mariaDB ou SQLite
- PHP version 5.5 ou supérieur
- Les extensions PHP
   - PDO avec pdo_sqlite ou pdo_mysql
   - GD
   - cURL
   - mbstring
   - intl
   - GZip

### Sécurité
- serveur Linux (debian ...) et tenu à jour
- support de l'HTTP2 ou HTTPS
- serveur web sécurisé et tenu à jour
   - utilisateur dédié et limité au dossier web
   - chmod 755 sur les dossiers et 644 sur les fichiers
- BlogoText tenu à jour
- Renommer le dossier admin de BlogoText
- Retirer toutes mentions de BlogoText dans le thème
