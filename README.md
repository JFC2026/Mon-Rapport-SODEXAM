# Rapport de suivi des activités, Mission CTSDD SODEXAM (version mobile)

Version mobile, en lecture, du rapport d'activités du Conseiller Stratégie et
Développement Durable (référence SDX/CTSDD Curtis/RA2026, arrêté au
9 décembre 2026). Reprend l'intégralité du rapport : synthèse exécutive,
matrice détaillée, leviers d'activation, points de vigilance, prochaines étapes,
dans une mise en page pensée pour la lecture au téléphone. Fonctionne hors
connexion une fois chargé.

## Ce que contient le dépôt

- `index.html`, le rapport mobile (contenu, graphiques, navigation).
- `favicon.svg`, `favicon.ico`, `favicon-16.png`, `favicon-32.png`,
  `apple-touch-icon.png`, `favicon-512.png`, l'icône du rapport (avion sur
  trajectoire), déclinée pour l'onglet, le `.ico` et l'écran d'accueil.
- `.nojekyll`, indique à GitHub de servir les fichiers tels quels.
- `README.md`, cette note.

## Mise en ligne sur GitHub Pages

1. Créer un dépôt sur GitHub (bouton **New**), le nommer par exemple
   `rapport-mobile-sodexam`, visibilité **Public**.
2. **Add file › Upload files**, y déposer **tous** les fichiers du dossier,
   puis **Commit changes**.
3. Dans le dépôt, ouvrir **Settings › Pages**. Source **Deploy from a branch**,
   branche **main**, dossier **/ (root)**, puis **Save**.
4. Une à deux minutes plus tard, GitHub affiche l'adresse publique, du type
   `https://votre-nom.github.io/rapport-mobile-sodexam/`.
5. Ouvrir cette adresse sur le téléphone et, depuis le menu du navigateur,
   **Ajouter à l'écran d'accueil**.

## Mettre à jour à chaque cycle

À chaque nouveau rapport, on régénère `index.html` puis on le remplace dans le
dépôt (même nom, Commit). Les fichiers d'icône ne changent pas : inutile de les
redéposer. L'adresse reste la même.

## Repères de lecture

- Barre de progression en haut, bouton **Sommaire** pour sauter à une section.
- Barre d'onglets d'accès rapide (Synthèse, Avancement, Matrice, Leviers,
  Vigilance, Suite).
- Matrice détaillée repliable par domaine ; le premier est ouvert par défaut.
- Trois graphiques : avancement global, trajectoire 2026, répartition par domaine.

## À savoir

- **Page en lecture seule** : elle affiche l'état du rapport au 9 décembre 2026.
- **Un dépôt public expose le contenu du rapport**, classé confidentiel. Pour
  fermer l'accès, passer le dépôt en privé (Settings › General › Danger Zone ›
  Change visibility) ; GitHub Pages, en offre gratuite, publie au grand jour
  même depuis un dépôt privé.
