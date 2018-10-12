## Modules
- `filemanager.py` : Sers à être le lien entre la RAM et le disque. Module interne, l'utilisateur n'a pas d'access. Il fera aussi les differents merges entre les fichier `.vo` et `.pl`
- `analysis.py` : Sers à indexer les journaux et les differents documents. L'utilisateur pourra saisir des parametres pour changer le fonctionnement du module. Dés l'exterieur, on peut l'utiliser comme une module ou directement à partir de la terminal.
- `query.py` : Sers à faire de requêtes après la indexation. L'utilisateur pourra saisir les termes qu'il veut cherché à partir de la terminal ou utiliser de forme externe le module. 
- `test.py` : Tests sur notre logiciel.