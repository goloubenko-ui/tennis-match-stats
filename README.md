# CourtVision — Tennis Match Stats

Prototype web de suivi statistique tennis, conçu pour une saisie point par point sur mobile ou ordinateur.

## Utilisation

Ouvrir `index.html` dans un navigateur, ou publier le dépôt avec GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/(root)`). Les données sont conservées localement dans le navigateur utilisé : exporter régulièrement le CSV pour sauvegarder.

## Avant le match

1. Renseigner les noms des joueurs.
2. Choisir un format :
   - **3 sets gagnants — format Grand Chelem**.
   - **2 sets gagnants — troisième set classique avec égalité/avantage**.
   - **2 sets gagnants — troisième set en super tie-break, point décisif**.
3. Sélectionner qui sert en premier et démarrer.

Les réglages sont mémorisés dans le match. Le serveur n’est plus à sélectionner à chaque point : il suit l’alternance des jeux.

## Saisie d’un point

- L’écran ne montre que l’étape en cours : service, deuxième balle après faute, retour sur service adverse, puis fin du point.
- Une faute en retour ou un retour gagnant clôt immédiatement la saisie du point. Aucune fin de point supplémentaire n’est demandée.
- La zone du service de Florent est facultative et n’est proposée que lorsqu’il sert.
- Les observations (situation, nombre de frappes, montée au filet, note, axe, zone/vitesse de coups) sont repliées ou séparées pour ne pas encombrer le parcours de base.
- Le bouton « Annuler dernier point » retire le point puis recalcule le score.

## Limites et validation

- Aucun flux live ATP Challenger n’est connecté.
- Pas de synchronisation entre appareils.
- Les calculs d’axes sont exploratoires et doivent être définis/validés avec Cécile.
- Le super tie-break et les variantes de tie-break doivent être testés sur des scénarios réels avant de s’appuyer sur le score en compétition. Ce prototype n’est pas un système de score officiel.
