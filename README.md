# CourtVision — Tennis Match Stats

Prototype web indépendant de suivi statistique tennis, conçu pour une saisie point par point sur mobile ou ordinateur.

## Lancer

Ouvrir `index.html` dans un navigateur. Les données sont conservées dans le stockage local du navigateur et peuvent être exportées en CSV.

## Fonctions du prototype

- Suivi du score de tennis et choix du serveur au début d'un match.
- Saisie du service de Florent, de sa zone (extérieur, corps, T), première/deuxième balle et résultat.
- Saisie du service adverse sans zone, avec première/deuxième balle.
- Retour de Florent : gagnant, faute ou retour remis en jeu, quel que soit le serveur.
- Fin de point par coup droit, revers, volée, amortie ou autre résultat.
- Situation favorable/équilibrée/défavorable, longueur du point, montée au filet, observations de coups (zone/vitesse approximative) et axes de travail.
- Tableau de bord, indicateurs, historique local et export CSV.

## Limites connues / prochaines étapes

- Aucune connexion au flux live ATP Challenger pour l'instant : il faut identifier une source de données/API autorisée et vérifier sa disponibilité.
- Les données sont locales au navigateur et ne sont pas synchronisées entre appareils.
- La notation automatique des axes est une première approximation; les critères et pondérations doivent être définis avec Cécile.
- À valider ensuite : règles exactes de jeu décisif, correction du suivi score, distinction fautes directes / provoquées et ergonomie finale de la saisie en direct.

## Prévisualiser

GitHub Pages peut être activé dans Settings → Pages, en publiant depuis la branche `main` à la racine.