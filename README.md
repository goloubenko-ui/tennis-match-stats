# CourtVision — Tennis Match Stats

Prototype web indépendant de suivi statistique tennis, conçu pour une saisie point par point sur mobile ou ordinateur.

## Lancer rapidement

1. Ouvre [`index.html`](./index.html) sur GitHub, puis clique sur le bouton **Download raw file** (ou ouvre le lien Raw et enregistre le fichier).
2. Ouvre le fichier téléchargé dans Chrome, Safari, Firefox ou Edge. Sur téléphone, la méthode la plus pratique est de publier le site avec GitHub Pages (voir ci-dessous).
3. Les données restent dans le stockage local de ce navigateur et de cet appareil. Elles ne sont pas automatiquement synchronisées : exporte régulièrement le CSV et garde une copie de sauvegarde.

> Pour un accès en ligne plus pratique sur téléphone, active GitHub Pages : dans le dépôt, va dans **Settings → Pages**, choisis **Deploy from a branch**, branche **main**, dossier **/(root)**, puis **Save**. Attends le déploiement et ouvre l’adresse affichée dans Pages. Ce site est public si le dépôt est public : ne saisis pas de données personnelles ou confidentielles.

## Utilisation pendant un match

1. Renseigne l’adversaire et le format du match, puis clique sur **Nouveau match**. Commence un nouveau match avant de saisir les points; si tu veux définir un premier serveur différent, choisis-le au début du premier point.
2. Pour chaque point, choisis qui sert. Saisis la première balle : ace, service gagnant, faute ou point joué. Après une faute, l’écran passe à la deuxième balle; une faute sur cette balle doit être comptée comme double faute.
3. Enregistre le retour de Florent comme **gagnant**, **faute** ou **remis en jeu** lorsque c’est pertinent, y compris lorsqu’il est lui-même au service. La zone du service adverse n’est pas demandée.
4. Choisis le résultat final du point et ajoute, si utile, la situation, longueur, montée au filet, observation de coup et axe de travail. Puis clique **Enregistrer le point**.
5. Consulte **Statistiques & axes** et **Historique**. **Annuler dernier point** retire la dernière saisie. **Exporter CSV** télécharge les données.

## Fonctions du prototype

- Suivi du score de tennis et choix du serveur.
- Saisie du service de Florent, de sa zone (extérieur, corps, T), première/deuxième balle et résultat.
- Saisie du service adverse sans zone, avec première/deuxième balle.
- Retour de Florent : gagnant, faute ou retour remis en jeu, quel que soit le serveur.
- Fin de point par coup droit, revers, volée, amortie ou autre résultat.
- Situation favorable/équilibrée/défavorable, longueur du point, montée au filet, observations de coups (zone/vitesse approximative) et axes de travail.
- Tableau de bord, indicateurs, historique local et export CSV.

## Limites à garder en tête

- Aucune connexion au flux live ATP Challenger pour l'instant.
- Les données sont locales au navigateur : pas de synchronisation ni sauvegarde automatique dans le dépôt.
- La notation des axes est approximative; les critères et pondérations restent à définir.
- Le score et le jeu décisif doivent être testés et validés avant de s’y fier en match. Le prototype est à essayer d’abord sur un match d’entraînement.
