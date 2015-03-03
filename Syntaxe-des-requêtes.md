### <a name="intro"></a> Introduction

Le moteur de recherche reconnaît des équations de recherche dont la syntaxe est très proche de celle utilisée sur des moteurs de recherche généralistes tels que Google, Bing ou Yahoo.

La syntaxe utilisée permet de formuler des recherches de la plus simple (quels sont les documents qui contiennent tel mot ?) à la plus élaborée (quels sont les articles publiés dans la revue Science entre 2010 et 2015 qui traitent de tel sujet ?).

### <a name="toc"></a> Sommaire

- [Référence rapide](#quickref)
- [Rechercher un terme](#term)
- [Les variations des mots sont ignorées (stemming)](#stemming)
- [Troncature et joker](#wildcard)
- [Champs de recherche par défaut](#default-fields)
- [Spécifier les champs recherchés](#fields)
- [Rechercher plusieurs termes](#operators)
- [Rechercher tous les documents](#matchall)
- [Recherche de champs vides ou de champs renseignés](#exists)
- [Recherche par plages de valeurs](#ranges)
- [Mots vides](#stopwords)
- [Recherche d'expression régulières](#regexp)
- [Recherche floue](#fuzzy)
- [Recherche par proximité](#proximity)
- [Donner de l'importance à certains termes](#boost)
- [Synonymes](#synonyms)
- [Crédits](#credits)

### <a name="quickref"></a> Référence rapide

| Pour..                                   | Taper...                                                                                         |
|------------------------------------------|--------------------------------------------------------------------------------------------------|
| Rechercher un mot                        | `atelier` (insensible aux accents, à la casse des caractères et aux variations)                  |
| Rechercher une expression                | `"rapport d'activités"`                                                                          |
| Caractère joker                          | `renau?`, `a?e?ie?`                                                                              |
| Troncature                               | `renau*`, `a*ier`                                                                                |
| Spécifier le champ recherché             | `title:atelier`, `title:(atelier pédagogique)`, `title:"atelier pédagogique"`                    |
| Rendre un terme obligatoire              | `+rapport`,  `+"atelier pédagogique" +(synthèse 2015)`                                           |
| Exclure un terme                         | `-rapport`,  `-"atelier pédagogique" -(synthèse 2015)`                                           |
| Combinatoire par défaut                  | Termes requis + 75% des termes optionnels                                                        |
| Rechercher tous les documents            | `*`                                                                                              |
| Rechercher les champs renseignés         | `_exists_:title`                                                                                 |
| Rechercher les champs vides              | `_missing_:content`                                                                              |
| Recherche par plages de valeurs          | `ref:>10`, `ref:>=10`, `ref:<10`, `ref:<=10`, `ref:[10 TO 20]`, `ref:[* TO 20]`, `ref:[10 TO *]` |
| Mots-vides                               | Pas de mots-vides, tous les mots sont pris en compte (pour le moment).                           |
| Recherche d'expression régulières        | `title:/p[ade]+gogi(qu)e/`                                                                   |
| Recherche floue                          | `arport~`, `arport~3`                                                                            |
| Recherche par proximité                  | `"rapport d'activité"~2`                                                                         |
| Donner de l'importance à certains termes | `atelier^2 pédagogie`, `"atelier pédagogie"^2`, `(atelier pédagogie)^4`                          |
| Synonymes                                | Pas de gestion de synonymes (pour le moment).                                                    |



### <a name="term"></a> Rechercher un terme

Dans sa version la plus simple, une requête contient simplement un *terme*.

Il existe deux catégories de termes : les *termes isolés* et les *expressions*.

- **Un terme isolé** est un mot unique tel que `atelier` ou `pédagogie`.

  Dans ce cas, le moteur recherche simplement les documents qui contiennent le mot indiqué.

- **Une expression** est un groupe de mots délimités par des guillemets doubles tel que `"ateliers pédagogiques"`, `"rapport d'activités"` ou `"prise en charge des patients"`.

  Dans ce cas, le moteur recherche les documents qui contiennent, *de façon contiguë et dans l'ordre indiqué*, tous les mots composant l'expression recherchée.

  > Remarque : vous devez utiliser les guillemets doubles standard également appelés guillemets droits (`" … "`). Les autres types de guillemets ne fonctionneront pas : guillemets français (`« … »`), anglais (`“ … ”`), allemands (`„ … “`) ou autres (`» … «`).

Dans les deux cas, le moteur recherchera le terme ou l'expression dans le ou les champs du document définis par l'administrateur comme [**champs de recherche par défaut**](#default-fields).

Avant de lancer la recherche, le moteur **normalise les termes** afin de ne pas tenir compte des  variations des caractères et des mots :

  - Seuls les [caractères alphanumériques](http://fr.wikipedia.org/wiki/Caract%C3%A8re_alphanum%C3%A9rique) sont conservés : les signes de ponctuation, les symboles sont ignorés.

  - Les caractères sont convertis en minuscules : `FORÊT` devient `forêt`.

  - Les [signes diacritiques](http://fr.wikipedia.org/wiki/Diacritique) (accents, tréma, cédille, tilde...) sont supprimés : `â` devient `a`, `ç` devient `c`, `ñ` devient `n`, etc.

  - Les [ligatures](http://fr.wikipedia.org/wiki/Ligature_%28%C3%A9criture%29) et les caractères possédant plusieurs représentations sont normalisés : `œ` est remplacé par `oe`, `æ` est remplacé par `ae`, `ß` est remplacé par `ss`, `Þ` est remplacé par `th`, etc.

  - Les [élisions](http://fr.wikipedia.org/wiki/%C3%89lision) (par exemple le `l'` dans `l'appel` ou le `qu'` dans `qu'importe`) sont supprimées.

  - Un traitement appelé *stemming* (cf. [plus bas](#stemming)) est également appliqué à chaque terme afin de ne pas tenir compte des variations des mots (féminin/masculin, singulier/pluriel...)

Au final, le terme recherché est ramené à une forme de base en minuscules non accentuées. La recherche consiste alors à rechercher tous les documents qui contiennent des mots ayant la même forme de base.



### <a name="stemming"></a> Les variations des mots sont ignorées (stemming)

Lorsque vous recherchez un terme, le moteur de recherche applique un traitement appelé *stemming* afin de ne pas tenir compte des variations (les *flexions*) des mots (féminin/masculin, singulier/pluriel...)

> Le mot anglais "stemming" peut se traduire en français par "racinisation" ou "désuffixation" mais le terme anglais est le plus souvent utilisé. Le terme "lemmatisation" est parfois utilisé mais c'est un peu différent du stemming : la lemmatisation connaît la structure du langage et produit des racines qui sont des mots qui existent (`chercheur` donne `cherche`) alors que le stemming utilise uniquement un algorithme et peut produire des racines qui n'existent pas (`chercheur` donne `cherch`).

Le stemming consiste à supprimer la fin du mot pour le ramener à une forme de base contenant uniquement la racine du mot (un *stemme*).

> Le stemming n'est appliqué qu'aux champs contenant du texte (titre, traduction, résumé...), pas aux champs qui contiennent des valeurs (nom d'auteurs, codes, etc.)

Ce traitement est fait à la fois lors de l'indexation des documents et lors de la recherche.

Ainsi, pour une recherche contenant les mots `atelier` et `pédagogique`, les termes effectivement recherchés seront `atelier` et `pedagog`, ce qui permettra de trouver des documents contenant `atelier` (au singulier ou au pluriel) et `pédagogie`, `pédagogique`, `pédagogue`, `pédagogiquement`, etc.

Remarques : 
- Lorsqu'un terme est recherché à la fois sur des champs avec et sans stemming, le moteur de recherche réécrit la requête en interne pour n'appliquer le stemming que sur les champs concernés. Par exemple la recherche `boulanger` exécutera une requête du style `title:boulang | author:boulanger | ...` (i.e. le stemming est appliqué pour `title` mais pas pour `author`).
- Le stemming est également appliqué lorsque vous faites une recherche par expression (`title:"ateliers pédagogiques"` recherche `title:"ateli pedagog"`). C'est différent du comportement de Google ou Yahoo dans lequel les guillemets doubles servent à la fois à indiquer une recherche par expression et à désactiver les traitements avancés.

Notes internes :
- Il existe plusieurs algorithmes de stemming plus ou moins "agressifs". Un stemming trop poussé conduit à générer du bruit dans les réponses obtenues. Docalist-search utilise le stemming "light" développé par [Jacques Savoy](http://dl.acm.org/citation.cfm?id=1141523) qui est considéré comme le [meilleur compromis](http://gibrown.com/2013/05/01/three-principles-for-multilingal-indexing-in-elasticsearch/).
- Actuellement, la langue "français" est fixée en dur dans les mappings et on ne peut pas la changer.
- De même, il faudrait pouvoir choisir le stemmer utilisé (french, light_french, minimal_french). [Liste complète içi](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/analysis-stemmer-tokenfilter.html).
- Seul les stemmes sont stockés dans les index. Pour cette raison, on ne peut pas désactiver le stemming dans une requête.
- Si on stockait les deux (mot d'origine et stemme), probablement dans deux champs différents (title et title.raw par exemple), cela permettrait [d'améliorer la pertinence](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/using-language-analyzers.html).
- Et du coup le stemming pourrait être désactivé en changeant le nom du champ interrogé (`title:atelier` -> stemming, `title.raw:atelier` -> pas de stemming).
- A étudier et à élucider : le stemming utilisé a également pour effet de modifier certains mots (rapport -> raport). Voir si c'est normal et si c'est documenté.


### <a name="wildcard"></a> Troncature et joker

Dans chaque [terme recherché](#term), des caractères jokers peuvent être utilisés pour remplacer un (`?`) ou plusieurs (`*`) caractères. 

Ces jokers sont pratiques lorsque vous avez un doute sur l'orthographe d'un terme (renaud ou renaut : `renau?`) ou pour lancer une recherche sur plusieurs mots en utilisant un seul terme (troncature : `renau*`).

Les caractères jokers peuvent être utilisés n'importe où (au début, au milieu ou à la fin des termes) et vous pouvez utiliser plusieurs jokers au sein d'un même terme :`atel*`, `a*ier`, `*lier`, `a?e?ie*`, etc.

> Attention : les recherches joker peuvent être lentes et consommer une grande quantité de mémoire sur le serveur car le moteur doit balayer l'index pour déterminer les termes qui commencent par le préfixe indiqué. Par ailleurs, plus ce préfixe est court, plus le nombre de termes qui vont être injectés dans la requête va être élevé. Une requête de la forme `a* b* c*` peut ainsi générer une requête contenant des milliers de termes. La troncature en début de mot (`*a`) est particulièrement coûteuse, car tous les termes présents dans l'index doivent être examinés.


### <a name="default-fields"></a> Champs de recherche par défaut

Par défaut, les termes présents dans la requête sont recherchés dans les *champs de recherche par défaut* définis par l'administrateur.

Une requête simple comme `atelier` sera ainsi traduite en interne par `champ1:atelier champ2:atelier ... champN:atelier` où *champ1*, *champ2* ... *champN* correspondent aux champs de recherche par défaut définis par l'administrateur.

A mettre dans un fichier à part : 
> Ainsi, pour une requête simple comme `atelier`, le terme sera recherché dans les champs :
- `type` : type de la notice (article de périodique, livre, rapport...)
- `genre` : nature du document (magasine, essai, documentaire...)
- `media` : support du document (imprimé, électronique, dvd...)
- `author` : personnes physiques auteurs du document
- `organisation` : organismes auteurs du document
- `title` : titre principal du document
- `othertitle` : autres titres du document (variante, sous-titre, titre du dossier, acronyme...)
- `translation` : traduction dans d'autres langues du titre principal du document
- `journal` : titre du périodique
- `number.issn` : numéro ISSN
- `number.isbn` : numéro ISBN
- `editor` : éditeur du document
- `collection` : collection
- `event` : événement
- `content` : contenu du document (résumé, notes, etc.)
- `topic` : mots-clés du document


### <a name="fields"></a> Spécifier les champs recherchés

Vous pouvez faire porter la recherche sur un champ spécifique en indiquant, devant le terme recherché, le nom du champ suivi du signe `:`. Par exemple, la requête `title:atelier` ne recherchera le terme `atelier` que dans le champ `title`.

> Attention : pas d'espace, ni avant, ni après le signe `:`.

Pour rechercher plusieurs termes au sein d'un champ particulier, vous devez utiliser des parenthèses. Par exemple : `title:(atelier pédagogique)`.

> Attention : le nom de champ indiqué ne s'applique qu'au terme qui suit immédiatement le nom du champ. La requête `title:atelier pédagogique`, par exemple, recherchera `atelier` dans le champ `title` mais le mot `pédagogique` sera recherché dans tous les champs par défaut.

La liste complète des noms de champs que vous pouvez utiliser dans les requêtes figure dans un document à part. (faire lien)

Un champ spécifique peut également être indiqué pour une recherche par expression. Par exemple, la requête `title:"rapport d'activités"` recherchera l'expression uniquement dans le champ `title`. Dans ce cas, les parenthèses ne sont pas nécessaires, l'expression étant considérée comme un terme unique. Mais si vous voulez rechercher plusieurs expressions au sein d'un même champ, vous pouvez les utiliser. Par exemple : `title:("ateliers pédagogiques" "rapport d'activités")`


### <a name="operators"></a> Rechercher plusieurs termes

Pour rechercher plusieurs termes, il suffit de les mettre les uns à la suite des autres. Par exemple : `rapport "ateliers pédagogiques" 2015`. Les différents termes recherchés sont alors combinés pour rechercher les documents les plus pertinents.

**Combinatoire par défaut**

Si votre requête comporte plusieurs termes et que vous ne spécifiez pas d'opérateurs, ceux-ci sont optionnels et le moteur classe les résultats par pertinence en privilégiant d'abord les documents qui contiennent tous les termes indiqués, puis ceux qui contiennent plusieurs des termes indiqués et enfin ceux qui ne contiennent qu'un seul des termes.

Beaucoup de moteurs utilisent la notion **d'opérateur par défaut** qui permet de combiner les termes en "et" (tous les termes doivent être présents) ou en "ou" (tous les termes sont optionnels).

Cette approche est très manichéenne : tous les termes sont requis ou tous les termes sont optionnels.

Docalist-search utilise une approche plus souple qui permet de requérir *la plupart des termes optionnels*. Cette approche permet d'avoir quasiment les mêmes résultats que si on croisait en "et", mais autorise un peu de flou en trouvant également les documents qui ne comportent pas certains des termes optionnels présents dans la requête.

> Ce paramétre ne concerne que les termes optionnels : les termes requis (`+terme`) ou exclus (`-terme`) ne sont pas concernés (cf. ci-dessous).

Concrètement, le moteur utilise un pourcentage (`minimum_should_match=75%`) qui détermine dynamiquement le nombre de termes optionnels qui doivent figurer dans un document pour que celui-ci apparaisse dans la liste des réponses.

> Actuellement le pourcentage est fixé à 75% et ne peut pas être modifié.

Exemple :
- Dans la requête `+chômage +pauvreté austérité arrêtez casse` nous avons deux termes requis (`chomage`, `pauvreté`) et trois termes optionnels (`austérité`, `arrêtez`, `casse`).
- Avec un pourcentage de 75%, le moteur recherchera les documents qui contiennent les deux termes requis et deux des trois termes optionnel (4 *75% = 2,25 = 2 arrondi à l'entier inférieur).
- On trouvera donc les documents qui contiennent tous les termes recherchés mais également ceux qui n'ont pas l'un des trois termes optionnels.
- Les documents qui contiennent les termes requis mais seulement un ou deux des trois termes optionnels ne sortiront pas.

> Remarque : Si la requête ne comporte qu'un seul terme, celui-ci n'est pas optionnel.

Avec un pourcentage de 75%, le nombre de termes optionnels qui doivent figurer dans les réponses évolue de la façon suivante :

| Nombre de termes optionnels dans la requête | Nombre de termes optionnels qui doivent figurer dans les documents | Nombre de termes optionnels pouvant être absents des documents |
|---------------------------------------------|--------------------------------------------------------------------|----------------------------------------------------------------|
| 1                                           | 1                                                                  | 0                                                              |
| 2                                           | 1                                                                  | 1                                                              |
| 3                                           | 2                                                                  | 1                                                              |
| 4                                           | 3                                                                  | 1                                                              |
| 5                                           | 3                                                                  | 2                                                              |
| 6                                           | 4                                                                  | 2                                                              |
| 7                                           | 5                                                                  | 2                                                              |
| 8                                           | 6                                                                  | 2                                                              |
| 9                                           | 6                                                                  | 3                                                              |
| 10                                          | 7                                                                  | 3                                                              |


**Opérateurs**

Le moteur de recherche supporte également les opérateurs `+` et `-` qui vous permettent de rendre un terme obligatoire ou au contraire de l'exclure.

Par exemples, pour la requête `rapport annuel +"atelier pédagogique" +2015 -synthèse` :

- l'expression `atelier pédagogique` doit être présente dans les réponses
- le terme `2015` doit être présent dans les réponses
- le terme `synthèse` ne doit pas être présent
- les termes `rapport` et `annuel` sont optionnels.

Vous pouvez également utiliser les opérateurs `+` et `-` avec des noms de champs et des groupes parenthésés pour rendre obligatoires ou exclure plusieurs termes en une seule fois : `rapport annuel +("atelier pédagogique" 2015) -title:(synthèse article)`

Le moteur de recherche gère également les opérateurs booléens classiques `AND`, `OR` et `NOT` :

- `AND` (ou `&&`) : combine deux termes en "et" et les rend obligatoires (conjonction de termes)
- `OR` (ou `||`) : combine deux termes en "ou et les rend optionnels (coordination de termes)
- `NOT` (ou `AND NOT`, ou `!` ) : rend un terme interdit (exclusion de termes)

L'usage de ces opérateurs classiques est **déconseillé** car leur utilisation est *beaucoup plus compliquée à maîtriser* que `+` et `-` :

- De manière générale, les opérateurs `+` et `-` n'affectent que le terme, l'expression ou le groupe parenthésé qui suit.
- Les opérateurs classiques, au contraire, affectent à la fois l'opérande qui précède et l'opérande qui suit.
- De ce fait, il faut tenir compte de la précédence des opérateurs (`NOT` est prioritaire sur `AND` qui est lui-même prioritaire sur `OR`) et utiliser des groupes parenthésés lorsqu'on veut modifier la précédence par défaut.
- Enfin, les opérateurs `+` et `-` ont un plus grand "pouvoir d'expression" que les opérateurs classiques : une équation écrite avec les opérateurs classiques peut facilement être réécrite en utilisant les opérateurs `+` et `-` alors que l'inverse n'est pas toujours vrai.



### <a name="matchall"></a> Rechercher tous les documents

Une requête `*` permet de retourner la totalité des documents.



### <a name="exists"></a> Recherche de champs vides ou de champs renseignés

La requête `_exists_:title` permet de rechercher tous les documents qui ont un titre (vous pouvez également utiliser la syntaxe `_field_names:title` ou tout simmplement `title:*` qui est plus facile à retenir).

Inversement, la requête `_missing_:title` permet de rechercher tous les documents qui n'ont pas de titres (ou dont le titre est vide). Vous pouvez également utiliser `NOT title:*` ou `!title:*`.

Ce type de requête est utile, notamment; pour rechercher des documents mal saisis ou qui contiennent des erreurs :
- notices sans résumé : `_missing_:content`
- notices sans mots-clés : `_missing_:topic`
- livres sans isbn : `+type:livre +_missing_:number.isbn`
- articles sans titre de périodique : `+type:article +_missing_:journal`
- rapports publiés : `+type:rapport +_exists_:(editor number.isbn)`



### <a name="ranges"></a> Recherche par plages de valeurs

La recherche par plages de valeurs permet de rechercher des termes qui sont :

- supérieurs à une borne : `ref:>10`, `ref:>=10`
- inférieurs à une borne : `ref:<10`, `ref:<=10`
- compris entre deux bornes : `ref:[10 TO 20]` (bornes incluses donc 10 à 20), `ref:{10 TO 20}` (bornes excluses donc 11 à 19)

Remarques : 
- dans la syntaxe `xx TO yy`, l'opérateur `TO` doit être saisi en majuscules, avec un espace avant et après.
- vous pouvez mixer bornes inclusives et exclusives : `ref:[10 TO 20}` (références 10 à 19)
- pour définir une plage, les syntaxes suivantes peuvent également être utilisées (mais cela devient compliqué !) : `ref:(>=10 AND <20)`, `ref:(+>=10 +<20)`
- vous pouvez également utiliser `*` si vous ne voulez pas fixer l'une des bornes : `ref:[* TO 20]`, `ref:[10 TO *]`.

La recherche par plages de valeurs peut aussi être utilisée pour des dates (détailler)

> Attention subtilité : `date:1989` est interprété comme `date:1989/01/01 00:00:00` donc il faut taper `date:[1989 TO 1990]` (ou `date:[1989 TO 1990}`) pour avoir toute l'année 1989.

Utilisable également pour des chaines (détailler).
Exemple : `statut:[brouillon to publié]`



### <a name="stopwords"></a> Mots vides

*Version courte :*
- les mots-vides (`le`, `la`, `les`, `de`, `du`...) ne sont pas supprimés et sont pris en compte dans les requêtes.

*Version longue :*
- expliquer en quoi consiste les mots vides
- expliquer pourquoi c'est compliqué à gérer (dépend du domaine, du contexte, etc.) : une liste universelle de mots-vides, ça n'existe pas.
- expliquer pourquoi ce n'est pas une bone solution de supprimer les mots-vides lors de l'indexation ou lors de la recherche
- meilleure solution : mots-vides "dynamiques" :
  - ignorés si on suffisamment de mots "forts" dans la requête et servent alors uniquement à améliorer la pertinence des réponses
  - pris en compte si la requête ne contient que des mots vides (exemple classique : `to be or not to be`)
- avantage : pas de "listes de mots-vides" à maintenir, les mots considérés comme vides sont déterminés automatiquement en fonction de la fréquence des termes au sein de l'index.
- cf. [cet article](http://www.elasticsearch.org/blog/stop-stopping-stop-words-a-look-at-common-terms-query/) qui explique cela en détail
- actuellement, dans ES, ce mode "auto" ne fonctionne que pour [certains types de requêtes](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/common-terms.html) et n'est pas disponible pour le mode "Query string" que nous utilisons, donc les mots-vides sont, pour le moment, pris en compte dans les requêtes.
- Il existe un [ticket en cours dans ES](https://github.com/elasticsearch/elasticsearch/issues/4839) qui permettra de disposer de ça prochainement.
- Notre moteur sera adapté en conséquence quand ce sera disponible.



### <a name="regexp"></a> Recherche d'expression régulières

>Note : il semble qu'il y ait un bug dans ES et que cela ne fonctionne plus dans la version actuelle.

Le moteur de recherche supporte la recherche de termes basé sur des [expressions régulières](http://fr.wikipedia.org/wiki/Expression_rationnelle) en encadrant l'expression recherchée entre deux slashs.

Par exemple : `title:/p[eé]dagogi(e|que)s?/`


Consultez [cette page pour connaître la syntaxe supporté](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl-regexp-query.html#regexp-syntax).



### <a name="fuzzy"></a> Recherche floue

L'opérateur de recherche floue (`~` : tilde) placé à la fin d'un terme permet de rechercher des termes qui sont similaires, mais pas strictement identiques au terme indiqué. Par exemple : `arport~` recherchera les termes `apport`, `rapport`, etc.

Cet opérateur est pratique quand vous avez un doute sur l'orthographe exacte d'un terme (un nom d'auteur par exemple).

La recherche floue utilise l'algorithme de calcul de [distance de Damerau–Levenshtein](http://fr.wikipedia.org/wiki/Distance_de_Damerau-Levenshtein) qui permet de calculer le nombre de modifications à effectuer (la distance) pour transformer un terme en un autre terme (insertion d'une lettre, suppression d'un lettre ou remplacement d'une lettre par une autre).

La distance par défaut est de 2, ce qui permet (d'après Damereau) de détecter 80% des coquilles. Cela signifie que `arport~` recherchera `apport` (remplacer "r" par "p" donc distance de 1) et `rapport` (insérer "r", remplacer "r" par "p" donc distance de 2) mais pas `harpon` qui a une distance de 3 (insérer "h", supprimer "r", remplacer "t" par "n").

Vous pouvez modifier la distance par défaut en l'indiquant après le `~`. Par exemple, `arport~3` recherchera également `harpon`.

> Remarque : en recherche floue, les termes sont simplement convertis en minuscules. Les autres traitements (suppression des accents, [stemming](#stemming)...) ne sont pas appliqués. Il faut donc de préférence utiliser cet opérateur sur des champs qui utilise une indexation simple (ou supprimer vous mêmes les accents et les suffixes du terme recherché).

La recherche floue peut également être appliquée sur des champs de type "entier". Dans ce cas, la distance indique une marge (i.e. la valeur recherché +/- marge). Par exemple, la requête `ref:500~10` recherche le numéro 500 +/- 10, c'est à dire les références 490 à 510 (c'est équivalent à une requête [par plage](#range) de la forme `ref:[490 TO 510]`).

Remarque : en théorie, également utilisable sur des dates, mais cela ne fonctionne pas comme cela devrait. A investiguer, car ce sera pratique de pouvoir faire une requête de la forme `date:1989~5`.



### <a name="proximity"></a> Recherche par proximité

L'opérateur de proximité est similaire à l'opérateur de [recherche floue](#fuzzy) et permet "d'assouplir" une [recherche par expression](#term).

Dans une recherche par expression, tous les termes doivent apparaître exactement dans l'ordre indiqué et être adjacent. Avec une recherche par proximité, on autorise les mots à être un peu plus éloignés ou dans un ordre différent.

De la même façon qu'une recherche floue nous permet d'indiquer la distance d'édition des caractères d'un mot, la recherche par proximité nous permet d'indiquer la distance d'édition des mots d'une expression.

Exemple : la requête `"rapport d'activité"~2` trouvera également les documents contenant l'expression `"rapport annuel d'activité"`.



### <a name="boost"></a> Donner de l'importance à certains termes
Utilisez l'opérateur de boost (`^`) pour donner plus d'importance à certains termes et augmenter la pertinence des documents contentant ces termes.

>`atelier^2 pédagogie`

Utilisable pour les expressions (`"atelier pédagogie"^2`) et pour les groupes parenthésés (`(atelier pédagogie)^4`).


### <a name="synonyms"></a> Synonymes

En bref : Pas de gestion de synonymes pour le moment.

Prévu pour plus tard : possibilité, pour chaque champ, de définir une liste de synonymes (ES contient tout ce qu'il faut pour gérer ça).


### <a name="credits"></a> Crédits

Auteur : Daniel Ménard - Docalist

Ce document est basé en partie sur l'information qui figure dans les documents suivants :
- [Elasticsearch - The Definitive Guide](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/index.html)
- [Elasticsearch reference   1.4](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index.html)

