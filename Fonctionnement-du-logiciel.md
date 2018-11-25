## Indexation
`python3 -m wortraveller.wordmapper -d [dossier] -f [filename] -o [output] --zip="" --algo [algorithme]` 

Paramètre       | Description     
--------------- |-------------
-d [dossier]    | dossier avec les documents `latimes`.
-f [filename]   | nom de fichier pour enregistrer les fichier après l'indexation. Nom arbitraire à choisir par l'utilisateur. 
-o [output] | dossier pour enregistrer les fichier après l'indexation (VOC et PL)
--zip="" | compression à faire à la fin. 
--partial [granularité] | créer les fichiers par réunion de plusieurs fichiers avec une granularité de documents choisie. Valeur conseillée : `1000`. 
--stemmer | activer stemmer. Stemmer désactivé par défaut. 
--randomindexing | activer indexation avec random indexing. 


## Query
- `python3 -m wordtraveller.wordexplorer -d [dossierMapper] -f [filename] -q [query] -n [nombreResultat] --algo [algorithme] --view [typeDeVue] --vpath [vpath]`


Paramètre       | Description     
--------------- |-------------
-d [dossierMapper] | dossier avec les fichier VOC et PL résultat de l'indexation
-f [filename]   | nom du ficher où sont stoké les fichiers indexés. 
-q [query]   |  requête des termes separés par une virgule. Ex: `voiture,maison` 
-n [nombre] | nombre de résultats souhaité de documents.
--algo [algo] | algorithme souhaité pour la rêquete
--view [V] | type de visualisation. Options possible: `simple` ou `fullText` 
--vpath [path] | source des fichier latimes pour l'option `--view fullText`
--improvedrequest | activer recherche de synonymes pour l'amélioration de la requête.
