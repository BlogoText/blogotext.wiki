Cette page est dédiée au tags disponibles pour le système de template de BlogoText.

**!** Ce document est en cours de rédaction.     
**!** Ce document est destiné à BT >= 4.0


***

**{tag}** _{ancien_tag}_    
description    
relatif à `function, code, constante...`

***


**{version}**    
la version de BlogoText    
CONST `BLOGOTEXT_VERSION`

**{app_name}**    
le nom du système (BlogoText)    
CONST `BLOGOTEXT_NAME`

**{tpl_url_relative}** _{style}_    
URL relative du template    
`$GLOBALS['theme_style'] = str_replace(BT_ROOT, '', DIR_THEMES).$GLOBALS['site_theme'];`

**{racine_du_site}**    
URL du site    
CONST `URL_ROOT`

**{tpl_class}**    
class css fournissant des informations concernant le type de contenu    

**{pagination}**    
pagination    
`lien_pagination()`

**{rss}**
**{rss_comments}**

    // Blog
**{blog_nom}**
**{blog_description}**
**{blog_auteur}**
**{blog_email}**
**{keywords}**

    // Formulaires
**{recherche}**
**{formulaire_commentaire}**

    // Encarts
**{commentaires_encart}**
**{categories_encart}**

    // Article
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

    // Commentaire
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

    // Liens
**{lien_titre}**
**{lien_url}**
**{lien_date}**
**{lien_date_iso}**
**{lien_heure}**
**{lien_description}**
**{lien_permalink}**
**{lien_id}**
**{lien_tags}**