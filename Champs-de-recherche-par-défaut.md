> Ce document liste les champs qui sont interrogés lorsqu'aucun champ n'est indiqué dans une requête. Pour plus d'informations, consultez le [**guide sur la syntaxe des requêtes**](Syntaxe-des-requêtes#default-fields).


### <a name="toc"></a> Sommaire

- [Introduction](#intro)
- [Notices documentaires](#references)
- [Articles et pages](#posts)



### <a name="toc"></a> Introduction

Lorsque vous faites une recherche comprenant un ou plusieurs termes et que vous ne spécifiez pas [le champ sur lequel porte la recherche](Syntaxe-des-requêtes#fields), le moteur de recherche utilise les *champs de recherche par défaut définis* pour chaque type de contenu.

> Remarque : si votre requête a un filtre sur un type de contenu, seuls les champs par défaut de ce type sont utilisés. Si votre recherche n'a aucun filtre de contenu ou porte sur plusieurs types de contenus (recherche multi-bases), les champs recherchés correspondent à l'union des champs de recherche par défaut des contenus.



### <a name="references"></a> Notices documentaires

Les champs recherchés par défaut sont :
- `type` : type de document (article de périodique, livre, rapport...)
- `genre` : nature du document (magasine, essai, documentaire...)
- `media` : support du document (imprimé, électronique, dvd...)
- `title` : titre principal du document
- `othertitle` : autres titres du document (variante du titre, sous-titre, titre du dossier, acronyme...)
- `translation` : traduction dans d'autres langues du titre principal du document
- `author` : personnes physiques auteurs du document
- `organisation` : organismes auteurs du document
- `date` : dates du document (date d'édition, de publication, de diffusion...)
- `journal` : titre du périodique
- `number` : numéro(s) du document (ISSN, ISBN, numéro de fascicule, numéro de diplôme...)
- `editor` : éditeur du document
- `collection` : collection
- `event` : événement
- `content` : contenu du document (résumé, notes, etc.)
- `topic` : mots-clés du document

> Remarque : pour les références, les champs recherchés sont les mêmes quel que soit le type de document ou la grille utilisée (article, livre, rapport, etc.)

Pour les champs qui regroupent plusieurs champs (`othertitle`, `translation`, `date`, `number`, `content` et `topic`), la recherche porte sur le champ et tous ses sous-champs. Une requête `number:xxx`, par exemple, recherche `xxx` dans `number`, `number.issue`, `number.isbn`, `number.issn`, etc.


### <a name="posts"></a> Articles et pages

Les champs recherchés par défaut sont :
- `title` : titre de l'article ou de la page
- `content` : contenu de l'article ou de la page

> Remarque : par la suite, d'autres champs seront ajoutés (metas, taxonomies, etc.)