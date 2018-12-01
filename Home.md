# Fonctionnement du logiciel
## Indexation
`python3 -m wortraveller.wordmapper -d [dossier] -f [filename] [-o [output]] [--zip] [--partial [granularité]] [--stemmer] [--randomindexing]` 

Paramètre       | Description     
--------------- |-------------
-d [dossier]    | dossier avec les documents `latimes`.
-f [filename]   | nom de fichier pour enregistrer les fichier après l'indexation. Nom arbitraire à choisir par l'utilisateur. 
-o [output] | dossier pour enregistrer les fichier après l'indexation (VOC et PL). Défaut : `./workspace/`.
--zip | compression à faire à la fin. 
--partial [granularité] | créer les fichiers par réunion de plusieurs fichiers avec une granularité de documents choisie. Valeur conseillée : `1000`. 
--stemmer | activer stemmer. Stemmer désactivé par défaut. 
--randomindexing | activer indexation avec random indexing. 


## Query
- `python3 -m wordtraveller.wordexplorer  -f [filename] [-d [dossierMapper]] -q [query] [-n [nombreResultat]] [--algo [algorithme]] [--view [typeDeVue]] [--vpath [vpath]] [--improvedquery]` 


Paramètre       | Description     
--------------- |-------------
-f [filename]   | nom du fichers indexés. 
-d [dossierMapper] | dossier avec les fichier VOC et PL résultat de l'indexation. Défaut : `./workspace/`
-q [query]   |  requête des termes separés par une virgule. Ex: `voiture,maison` 
-n [nombre] | nombre de résultats souhaité de documents. Défaut : `3`.
--algo [algo] | algorithme souhaité pour la rêquete. Options possibles : `naive`, `fagins` ou `faginsTA`
--view [V] | type de visualisation. Options possible: `simple` ou `fullText`. Défaut: `simple`
--vpath [path] | source des fichier latimes pour l'option `--view fullText`
--improvedquery | activer recherche de synonymes pour l'amélioration de la requête.

## Recherche de synonymes
### Approche Random Indexing
Atention: Il faut que avant d'utiliser ce module, l'indexation avec `--randomindexing` soit faite

`python3 -m wordtraveller.randomIndexingFindSynonym -n [nombre] -d [workspace] -f [filename] -t [term] [--stemmer]`

Paramètre       | Description     
--------------- |-------------
-n [nombre]   | nombre de termes souhaité en résultat. 
-d [workspace] | dossier avec les fichiers .vori et .ri résultat de l'indexation. Défaut : `./workspace/`
-f [filename]   |  nom du fichers indexés. 
-t [term] | requête contenant le terme (juste un terme).
--stemmer | activer stemmer. Stemmer désactivé par défaut.

### Approche Word2Vec

`python3 -m wordtraveller.findsynonym -n [nombre] -d [data] -f [filename] -t [term]`

Paramètre       | Description     
--------------- |-------------
-n [nombre]   | nombre de termes souhaité en résultat. 
-d [workspace] | dossier avec les documents. Défaut : `./data/latimes/`.( Paramètre optionnel. Quand il est présent, un nouveau modèle va être rentraîner. Sinon chercher le synonyme dans un modèle existant. )
-f [filename]   |  nom du modèle entraîné.
-t [term] | requête contenant le terme (juste un terme).

