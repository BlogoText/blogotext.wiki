Cette page est dédiée au tags disponibles pour le système de template de BlogoText.

**!** Ce document est en cours de rédaction.     
**!** Ce document est destiné à BT >= 4.0


***

**{tag}** _{ancien_tag}_    
description    
relatif à `function, code, constante...`

***

## About Blogotext
`{app_XXX}` relatif à blogotext

**{app_version}** _{version}_    
la version de BlogoText    
CONST `BLOGOTEXT_VERSION`

**{app_name}**    
le nom du système (BlogoText)    
CONST `BLOGOTEXT_NAME`

**{app_url}**     
l'url de la source de l'app (https://github.com/BoboTiG/blogotext/)

## About this site
`{site_XXX}` relatif à toutes informations, données touchant l'intégralité du site (blog, links...)

**{site_name}** _{blog_nom}_     
Site name, définit dans les préférences     

**{site_url}** _{racine_du_site}_    
URL du site    
CONST `URL_ROOT`

**{site_description}** _{blog_description}_     
Description du site

**{site_author}** _{blog_auteur}_  
Auteur du site
   
**{site_email}**  _{blog_email}_    
Email de contact

## Template
{tpl_XXX}, relatif à tout ce qui est propre au template utilisé

**{tpl_url_relative}** _{style}_    
URL relative du template    
`$GLOBALS['theme_style'] = str_replace(BT_ROOT, '', DIR_THEMES).$GLOBALS['site_theme'];`

**{tpl_class}**    
class css fournissant des informations concernant le type de contenu    

## feed (flux RSS/ATOM)

**{rss}**    
**{rss_comments}**    

## Article
**{article_titre}**    
**{article_titre_page}**    
**{article_titre_echape}**    
**{article_chapo}**    
**{article_contenu}**    
**{article_heure}**    
**{article_date}**    
**{article_date_iso}**    
**{article_lien}**    
**{article_tags}**    
**{article_tags_plain}**    
**{nombre_commentaires}**    

## commentaire
**{commentaire_auteur}**    
**{commentaire_auteur_lien}**    
**{commentaire_contenu}**    
**{commentaire_heure}**    
**{commentaire_date}**    
**{commentaire_date_iso}**    
**{commentaire_email}**    
**{commentaire_webpage}**    
**{commentaire_ancre}**    
**{commentaire_lien}**    
**{commentaire_md5email}**    
**{formulaire_commentaire}**   

## Liens
**{lien_titre}**    
**{lien_url}**    
**{lien_date}**    
**{lien_date_iso}**    
**{lien_heure}**    
**{lien_description}**    
**{lien_permalink}**    
**{lien_id}**    
**{lien_tags}**    


## Divers

**{pagination}**    
Pagination    
`lien_pagination()`

**{keywords}**

## Formulaire de recherche
**{search_form}** _{recherche}_    
Formulaire de recherche
 

## Encarts

**{aside_comments}** _{commentaires_encart}_     
Encart affichant les derniers commentaires

    
**{aside_comments}** _{categories_encart}_    
Encart affichant les tags

## Loop/boucles
Les boucles permettent d'afficher plusieurs éléments de même nature (article de blog, lien...)

**{loop_content}{/loop_content}** _{BOUCLE_posts}{/BOUCLE_posts}_     

**{loop_comments}{/loop_comments}** _{BOUCLE_commentaires}{/BOUCLE_commentaires}_     
