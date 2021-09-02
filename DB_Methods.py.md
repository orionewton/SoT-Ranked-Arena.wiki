Le fichier DB_Methods.py contient toutes les fonctions appelées via le [menu principal](https://github.com/orionewton/SoT-Ranked-Arena/wiki/Main).

Il y est défini l'objet "**Team**" représentant une équipe via un elo, un identifiant (id) et une valeur de calcul (exp) expliquée plus loin.

- scores:
Cherche (dans la base de données) et affiche les scores selon l'option 2 du menu

- add_team:
Fonction de l'option 3 du menu (ajout d'équipe)

- mod_team:
Fonction de l'option 4 du menu (modifier une équipe)

- scrim:
Fonction de l'option 1 du menu (lancer un scrim)

- redo:
Fonction de l'option 5 du menu (réinitialiser la base de données)

- elo:
Algorithme de calcul du elo, "**LA formule**".
C'est ici qu'est utilisée la variable exp des équipes permettant d'établir une cote en fonction des écarts de Elo avec les autres équipes.