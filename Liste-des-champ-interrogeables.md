> Ce document donne la liste des champs interrogeables (utilisables dans une [requête](Syntaxe-des-requêtes)) en fonction du type de contenu recherché.

> Remarque : document à réviser une fois que le [ticket #241](https://github.com/daniel-menard/prisme/issues/241) sera fermé.

### <a name="toc"></a> Sommaire

- [Introduction](#intro)
- [Notices documentaires](#references)
- [Articles et pages](#posts)

### <a name="introduction"></a> Introduction

Les sections qui suivent indiquent, pour chaque type de contenu, la liste des champs qui peuvent être utilisés dans une [requête de recherche](Syntaxe-des-requêtes).

Pour chaque champ, le tableau indique le nom de champ à utiliser, le [type d'indexation](Types-d'indexation) et des remarques d'utilisation.



### <a name="references"></a> Notices documentaires

| Champ de recherche     | Type d'indexation                                                                | Remarques                                                                                                                                                  |
|------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `status`               | [default-fr](Types-d'indexation#text-fr)                                         | Contient le libellé, pas le code (par exemple "publié", pas "publish")                                                                                     |
| `status.filter`        | [filter](Types-d'indexation#filter)                                              | Contient le libellé, pas le code (par exemple "publié", pas "publish")                                                                                     |
| `creation`             | [date-heure](Types-d'indexation#datetime)                                        |                                                                                                                                                            |
| `lastupdate`           | [date-heure](Types-d'indexation#datetime)                                        |                                                                                                                                                            |
| `ref`                  | [entier](Types-d'indexation#long)                                                |                                                                                                                                                            |
| `type`                 | [default-fr](Types-d'indexation#text-fr)                                         | Contient le libellé, pas le code (par exemple "Livre", pas "book")                                                                                         |
| `type.filter`          | [filter](Types-d'indexation#filter)                                              | Contient le libellé, pas le code (par exemple "Livre", pas "book")                                                                                         |
| `genre`                | [default-fr](Types-d'indexation#text-fr)                                         | Contient le libellé, pas le code (par exemple "Thèse", pas "thesis")                                                                                       |
| `genre.filter`         | [filter](Types-d'indexation#filter)                                              | Contient le libellé, pas le code (par exemple "Thèse", pas "thesis")                                                                                       |
| `media`                | [default-fr](Types-d'indexation#text-fr)                                         | Contient le libellé, pas le code (par exemple "CD audio", pas "AC")                                                                                        |
| `media.filter`         | [filter](Types-d'indexation#filter)                                              | Contient le libellé, pas le code (par exemple "CD audio", pas "AC")                                                                                        |
| `title`                | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `othertitle`           | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `translation`          | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `author`               | [text](Types-d'indexation#text)                                                  |                                                                                                                                                            |
| `author.filter`        | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `author.suggest`       | [suggest](Types-d'indexation#suggest)                                            | Format de l'index suggest : name¤firstname                                                                                                                 |
| `organisation`         | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `organisation.filter`  | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `organisation.suggest` | [suggest](Types-d'indexation#suggest)                                            |                                                                                                                                                            |
| `date`                 | [multichamp](Types-d'indexation#multi), [date](Types-d'indexation#date)          | Format de l'index suggest : name¤acronym¤city¤country                                                                                                      |
| `date.*`               | [date](Types-d'indexation#date)                                                  | * = valeurs de la colonne "code" de la table "types de dates" associée au champ date (date.publication, date.embargo, date.recording, etc.)                |
| `journal`              | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `journal.filter`       | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `journal.suggest`      | [suggest](Types-d'indexation#suggest)                                            |                                                                                                                                                            |
| `number`               | [multichamp](Types-d'indexation#multi), [raw](Types-d'indexation#raw)            |                                                                                                                                                            |
| `number.*`             | [text](Types-d'indexation#text)                                                  | * = valeurs de la colonne "code" de la table "types de numéros" associée au champ number (number.isbn, number.issn, number.doi, etc.)                      |
| `language`             | [default-fr](Types-d'indexation#text-fr)                                         | Contient le libellé, pas le code (par exemple "français", pas "fre")                                                                                       |
| `language`             | [filter](Types-d'indexation#filter)                                              | Contient le libellé, pas le code (par exemple "français", pas "fre")                                                                                       |
| `editor`               | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `editor.filter`        | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `editor.suggest`       | [suggest](Types-d'indexation#suggest)                                            | Format de l'index suggest : name¤city¤country                                                                                                              |
| `collection`           | [default-fr](Types-d'indexation#text-fr)                                         | Seul nom de la collection est indexé, le numéro au sein de la collection ne l'est pas.                                                                     |
| `edition`              | [raw](Types-d'indexation#raw)                                                    |                                                                                                                                                            |
| `event`                | [default-fr](Types-d'indexation#text-fr)                                         | Format : title¤date¤place¤number                                                                                                                           |
| `topic`                | [multichamp](Types-d'indexation#multi), [default-fr](Types-d'indexation#text-fr) |                                                                                                                                                            |
| `topic.filter`         | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `topic.suggest`        | [suggest](Types-d'indexation#suggest)                                            |                                                                                                                                                            |
| `topic.*`              | [default-fr](Types-d'indexation#text-fr)                                         | * = valeurs de la colonne "code" de la table "types d'indexation" associée au champ topic (topic.free, topic.prisme, topic.geo, etc.)                      |
| `topic.*.filter`       | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `topic.*.suggest`      | [suggest](Types-d'indexation#suggest)                                            |                                                                                                                                                            |
| `content`              | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `link`                 | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `relation`             | [multichamp](Types-d'indexation#multi), [entier](Types-d'indexation#long)        |                                                                                                                                                            |
| `relation.*`           | [entier](Types-d'indexation#long)                                                | * = valeurs de la colonne "code" de la table "types de relations" associée au champ relation (relation.see, relation.replaces, relation.replaced-by, etc.) |
| `owner`                | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `owner.filter`         | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                            |
| `error`                | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `error.filter`         | [filter](Types-d'indexation#filter)                                              |                                                                                                                                                           |

> Remarque : les champs suivants ne sont [pas indexés](Types-d'indexation#notindexed) : 
- posttytpe
- password
- parent
- slug
- extent
- format
- imported


### <a name="posts"></a> Articles et pages

| Champ de recherche     | Type d'indexation                                                                | Remarques                                                                                                                                                  |
|------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `title`               | [default-fr](Types-d'indexation#text-fr)                                         |                                                                                                                                                            |
| `content`              | [default-fr](Types-d'indexation#filter)                                          |                                                                                                                                                            |
