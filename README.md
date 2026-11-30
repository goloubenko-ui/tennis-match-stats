# CourtVision — Tennis Match Stats

Prototype web de suivi statistique tennis, conçu pour une saisie point par point sur mobile ou ordinateur.

## Utilisation

Ouvrir `index.html` dans un navigateur, ou publier le dépôt avec GitHub Pages (Settings → Pages → Deploy from a branch → `main` → `/(root)`). Les données sont conservées localement dans le navigateur utilisé. Export CSV régulièrement pour sauvegarder.

## Avant le match

1. Renseigner les noms des joueurs.
2. Choisir le format :
   - **3 sets gagnants — Grand Chelem** (maximum cinq sets).
   - **2 sets gagnants — troisième set classique** avec avantage/égalité.
   - **2 sets gagnants — super tie-break au troisième set**, point décisif.
3. Choisir qui sert en premier.
4. Démarrer le match. Les réglages sont verrouillés une fois les points saisis.

## Saisie d’un point

Le serveur est déduit du match et change automatiquement après chaque jeu (pas à chaque point). Pour chaque point, l’écran propose les actions selon le déroulement : service, faute et deuxième balle si nécessaire, retour, puis résultat du point. Une faute en retour ou un retour gagnant clôt directement la saisie du point. Les observations (zone/vitesse de coups, situation, longueur, montée au filet, axe et note) sont complémentaires.

Le point décisif en égalité du troisième set classique et le super tie-break sont pris en compte dans le score. Le prototype ne remplace pas un système de score officiel : tester les scénarios avant usage en compétition.

## Fonctions

- Score et serveur suivis automatiquement.
- Zone du service de Florent (extérieur, corps, T); pas de zone demandée pour le service adverse.
- Statistiques de service et retour, fin de point, axes, observations de coups, historique local et export CSV.

## Limites

- Aucun flux live ATP Challenger n’est connecté. Il faut identifier une source/API autorisée.
- Pas de synchronisation entre appareils.
- Les axes et leurs calculs restent à valider et affiner avec Cécile.
- Le super tie-break et les règles doivent être testés sur des cas réels avant d’utiliser le score comme référence officielle.