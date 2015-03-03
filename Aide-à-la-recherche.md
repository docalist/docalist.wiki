> Le tableau suivant est une aide rapide sur la syntaxe à utiliser dans les requêtes de recherche docalist. Pour plus d'informations, consultez le [**guide complet**](Syntaxe-des-requêtes).

| Pour..                                   | Saisissez...                                                                                         |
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
