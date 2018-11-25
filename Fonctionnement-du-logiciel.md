## Indexation
`python3 -m wortraveller.wordmapper -d [dossier] -f [filename] -o [output] --zip="" --algo [algorithme]` 

Paramètre       | Description     
--------------- |-------------| 
-d [dossier]    | dossier avec les documents `latimes`.
-f [filename]   | nom de fichier pour enregistrer les fichier après l'indexation. Nom arbitraire à choisir par l'utilisateur. 
-o [output] | dossier pour enregistrer les fichier après l'indexation (VOC et PL)
--zip="" | compression à faire à la fin. 
--partial [granularité] | créer les fichiers par réunion de plusieurs fichiers avec une granularité de documents choisie. Valeur conseillée : `1000`. 
--stemmer | activer stemmer. Stemmer désactivé par défaut. 
--randomindexing | activer indexation avec random indexing. 


## Query
- `python3 wordtraveller -d [dossierMapper] -f [input file] -q [query] -n [nombreResultat] --algo [algorithme] --view [typeDeVue] --vpath [vpath]`
- `python3 wordtraveller -d [dossierMapper] -f [input file] --file [file] -n [nombreResultat] --algo [algorithme]`


[dossierMapper] = dossier avec les fichier VOC et PL résultat de l'indexation

[query] = requête des termes separés par un virgule. Ex: `voiture,maison`

[nombreResultat] = nombre de résultats souhaité de documents

[input file] = nom du ficher ou sont stoker les fichier indexer

[file] = fichier avec un nombre de mots pour la requête (à definir la structure de ce fichier)

[algorithme] = algorithme souhaité pour la recherche (à definir)

[typeDeVue] = "simple" ou "fullText"

[vpath] = path des doc sourse si il est souhter d'afficher le fullText