> **!** Ce document est en cours de rédaction.

***

# Les Valias ?

Un Valias (virtual alias, alias virtuel) est un alias de vhost vous permettant d'utiliser le même vhost pour plusieurs blog.

## Comment ça marche ?
Les vhosts se trouvent dans le répertoire `/var/` de votre installation, chaque vhost contient les médias, la configuration, le cache (...) spécifique à un blog, si vous souhaitez qu'un autre blog utilisent le même contenu, média, configuration (...) qu'un autre blog (TOR, ferme...) il vous faut déclarer un alias virtuel.
Un valias utilisera donc tout le contenu et la configuration d'un vhost, sans retourner l'URL du vhost.


## Explication par l'exemple
Soit 2 URL devant héberger le même blog
  - toto.com/blog (a)
  - dfgdfgdsfg.onion/blog (b)

a est le domaine hébergeant le blog
b est un domaine TOR diffusant le blog a (via TOR)

1- installer/configurer BlogoText pour toto.com, le blog A utilisera le vhost `/var/toto.com-blog/`    
2- créer (via ssh, ftp ...) le répertoire pour dfgdfgdsfg.onion : `/var/dfgdfgdsfg.onion-blog/`    
3- créer le fichier du valias `/var/dfgdfgdsfg.onion-blog/settings/valias.php`    
4- éditer le fichier du valias tel que :    
```   
<?php   
// l'url de l'alias (b)   
$valias = 'http://dfgdfgdsfg.onion/blog/';   
   
// /var/{le nom du répertoire du vost(a)}/   
$vhost = 'toto.com-blog';   
?>   
```
5- faites pointer (b) vers (a) (DNS ou autre ...)    
6- Enjoy!    


## tester un valias
Pour tester qu'un valias est bien fonctionnel, rendez-vous sur le vhost ciblé par le valias et créer un article, le valias doit l'afficher sans délai.

## supprimer un valias
Si vous désirez supprimer complètement le valias :    
- supprimer `/var/{répertoire de votre valias}/` et tout son contenu.

Si vous désirez transformer un valias en un nouveau vhost :     
- Supprimer `/var/{répertoire de votre valias}/` et tout son contenu    
- rendez vous sur la page d'installation http://votre-valias/ et suivez la procédure d'installation

Si vous désirez transformer un valias en un vhost indépendant, mais en utilisant le contenu d'un autre vhost pour la création :     
- Supprimer `/var/{répertoire de votre valias}/settings/` et tout son contenu
- copier le répertoire du vhost source (et tout son contenu) `/var/{répertoire de votre vhost source}/` vers `/var/{répertoire de votre valias}/`    
- rendez-vous dans l'administration de votre valias, créer un article, vérifier qu'il n'apparaisse pas dans le vhost source.   
- Configurer le nouveau vhost (admin / préférences), en précisant la nouvelle URL
- Vider le cache du nouveau vhost
