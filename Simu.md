Fichier de simulation, le contenu varie selon les demandes et ne sert que de base de tests aux diverses formules de calcul.
Des équipes sont crées en un jeu d'essai avec des puissance théoriques.
On effectue des Scrims (contenant 4 parties) et on affiche les résultats des Elo.
Chaque scrim comporte 5 équipe dont la puissance est altérée aléatoirement avec un facteur de 10% (en gardant un maximum de 100).
Chaque partie est simulé via une part d'aléatoire: les équipes feront des points en fonctions de leur puissance qui se trouve modifié pour chaque partie avec un facteur de plus ou moins 2,5% (avec un maximum de 100 de puissance).

Le nombre total de scrim est indiqué en bas de programme, et la sélection des équipes est faite par la fonction roll.
Il est possible d'utiliser la fonction elo de [DB_Methods](https://github.com/orionewton/SoT-Ranked-Arena/wiki/DB_Methods.py)