# Tests à réaliser

**- Vérifier que les deux joueurs aient bien 2 cartes en main**

> **- Vérifier les actions du premier joueur (attend/mise/passe):**
>     - attend = 0 jetons
>     - passe = perdu
>     - mise = 1 ou 2 jetons

> **- Vérifier les actions du deuxième joueur (suit/passe/relance):**
>     - suit = mise autant de jetons que j1
>     - passe = perdu
>     - relance = 2 jetons

> **- Vérifier si il y a relance :**
>     - si relance, on vérifie les actions de j1 (suit/passe)
>     - sinon, on passe à la suite

> **- vérifier si aucun joueur n'a passé après avoir parlé : **
>     - faux si le joueur choisi une autre action
>     - vrai si le joueur choisi passe

**- vérifier que les joueurs reçoivent bien la troisième carte après le 1er tour**

> **- Vérifier si aucun joueur n'a passé durant le 2nd tour:**
>     - si vrai, afficher les deux mains et déterminer le gagnant
>     - si faux, le joueur qui a passé a perdu

> **- Vérifier la main de chaque joueurs (suite-flush/suite/flush/paire/carte haute):**
>     - Suite-Flush = 3 cartes qui se suivent, même famille
>     - Suite = 3 cartes, même famille
>     - Paire = 2 cartes identiques
>     - Carte Haute = aucune des autres possiblités

**- Vérifier si les joueurs ont la même main quand on détermine le gagnant**

> **- Vérifier le nombre de jetons de chaque joueur : **
>     - si un joueur n'a plus de jetons, la partie est finie
