# Fonctionnement du logiciel
## Indexation
`python3 -m wortraveller.wordmapper -d [dossier] -f [filename] [-o [output]] [--zip=""] [--partial [granularité]] [--stemmer] [--randomindexing]` 

Paramètre       | Description     
--------------- |-------------
-d [dossier]    | dossier avec les documents `latimes`.
-f [filename]   | nom de fichier pour enregistrer les fichier après l'indexation. Nom arbitraire à choisir par l'utilisateur. 
-o [output] | dossier pour enregistrer les fichier après l'indexation (VOC et PL). Défaut : `./workspace/`.
--zip="" | compression à faire à la fin. 
--partial [granularité] | créer les fichiers par réunion de plusieurs fichiers avec une granularité de documents choisie. Valeur conseillée : `1000`. 
--stemmer | activer stemmer. Stemmer désactivé par défaut. 
--randomindexing | activer indexation avec random indexing. 


## Query
- `python3 -m wordtraveller.wordexplorer  -f [filename] [-d [dossierMapper]] -q [query] [-n [nombreResultat]] [--algo [algorithme]] [--view [typeDeVue]] [--vpath [vpath]] [--improvedquery]` 


Paramètre       | Description     
--------------- |-------------
-f [filename]   | nom du ficher où sont stoké les fichiers indexés. 
-d [dossierMapper] | dossier avec les fichier VOC et PL résultat de l'indexation. Défaut : `./workspace/`
-q [query]   |  requête des termes separés par une virgule. Ex: `voiture,maison` 
-n [nombre] | nombre de résultats souhaité de documents. Défaut : `3`.
--algo [algo] | algorithme souhaité pour la rêquete. Options possibles : `naive`, `fagins` ou `faginsTA`
--view [V] | type de visualisation. Options possible: `simple` ou `fullText`. Défaut: `simple`
--vpath [path] | source des fichier latimes pour l'option `--view fullText`
--improvedquery | activer recherche de synonymes pour l'amélioration de la requête.
