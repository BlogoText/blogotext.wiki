Cette page est dédiée aux flux de sortie RSS/ATOM/JSON

> **!** Ce document est en cours de rédaction.     
> **!** Le format JSON est disponible à partir de la version 3.8 de BlogoText


***

Votre BlogoText peux générer beaucoup de flux différents. Pour illustrer les URLs des flux possibles nous allons utiliser le site officiel de Blogotext  `https://blogotext.org/blog/`.

## Contenus
Récupère les articles du blog, les liens partagés et les commentaires dans le même flux :         
`https://blogotext.org/blog/feed.php?mode=blog-links-comments`

Récupère les articles du blog et les liens partagés dans le même flux :         
`https://blogotext.org/blog/feed.php?mode=blog-links`

Récupère les commentaires d'un article :         
`https://blogotext.org/blog/feed.php?mode=01234567890123`     
`01234567890123` est à remplacer par l'ID de l'article du blog.

Récupère le contenu relatif à un tag :      
`https://blogotext.org/blog/feed.php?tag=nom_du_tag`   

## Formats
Pour que le flux soit au format RSS :     
`https://blogotext.org/blog/feed.php?format=rss`

Pour que le flux soit au format ATOM :     
`https://blogotext.org/blog/feed.php?format=atom`

Pour que le flux soit au format JSON (à partir de Blogotext 3.8) :     
`https://blogotext.org/blog/feed.php?format=json`    

## Format & Contenus
Pour récupérer les commentaires de l'article `01234567890123`     
Au format ATOM `https://blogotext.org/blog/feed.php?format=atom&mode=01234567890123`      
Au format JSON `https://blogotext.org/blog/feed.php?format=json&mode=01234567890123` (BT >= 3.8)      
Au format RSS  `https://blogotext.org/blog/feed.php?format=rss&mode=01234567890123`      

