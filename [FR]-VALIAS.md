> **!** Ce document est en cours de rédaction.     
> **!** Le support des VALIAS existe depuis la version 3.7 de BlogoText.

***

# Les Valias ?

Un Valias (virtual alias, ou en français un alias virtuel) est un alias de vhost vous permettant d'utiliser le même vhost pour plusieurs blog.

## Comment ça marche ?
Les vhosts se trouvent dans le répertoire `/var/` de votre installation, chaque vhost contient les médias, la configuration, le cache (...) spécifique à un blog, si vous souhaitez qu'un autre blog utilisent le même contenu, média, configuration (...) qu'un autre blog, **mais avec une URL différente** (TOR, ferme...) il vous faut déclarer un alias virtuel.
Un valias utilisera donc tout le contenu et la configuration d'un vhost, sans retourner l'URL du vhost.


## Créer un valias
Soit 2 URL devant héberger le même blog
  - toto.com/blog (a)
  - dfgdfgdsfg.onion/blog (b)

(a) est le domaine hébergeant le blog (VHOST), son dossier sera `/var/toto.com-blog/`  
(b) est un domaine TOR diffusant le blog a (via TOR) (VALIAS), son dossier sera `/var/dfgdfgdsfg.onion-blog/`  

1- installer et configurer BlogoText pour (a)    
2- créer (via ssh, ftp ...) le dossier de (b) `/var/dfgdfgdsfg.onion-blog/`    
3- créer le fichier du valias (b) `/var/dfgdfgdsfg.onion-blog/settings/valias.php`    
4- éditer le fichier du valias tel que :    
```   
<?php   
// l'url de l'alias (b)   
$valias = 'http://dfgdfgdsfg.onion/blog/';   
   
// le nom du dossier du VHOST (a)  
$vhost = 'toto.com-blog';   
?>   
```
5- faites pointer (b) vers (a) (DNS ou autre ...)    
6- Enjoy!    


## tester un valias
Pour tester qu'un valias est bien fonctionnel, rendez-vous sur le vhost (a) et créer un article, puis rendez-vous sur le valias (b) et vérifier la présence de votre article.

## supprimer un valias
Si vous désirez supprimer complètement le valias :    
- supprimer `/var/{dossier de votre valias}/` et tout son contenu.

## transformer un valias en vhost
Si vous désirez transformer un valias en un nouveau vhost :     
**Procédure en cours**
