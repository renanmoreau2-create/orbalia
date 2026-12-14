# Orbalia

Jeu de géographie mondiale en français : drapeaux, capitales, pays, océans, mers et fleuves.

- 6 modes, parties de 10 questions, cartes mémoire, défi chrono 60 s
- Globe 3D animé (d3-geo, projection orthographique)
- Répétition espacée (boîtes 0 à 5, intervalles 1, 2, 4, 8, 16 jours)
- XP, niveaux, combos, série de jours, objectif quotidien
- Progression enregistrée dans le navigateur (localStorage)

## Lancer

Site statique : ouvrir via GitHub Pages ou un serveur local (`python3 -m http.server`).
L'ouverture directe du fichier (`file://`) ne charge pas les données JSON.

## Données

- Drapeaux : [flag-icons](https://github.com/lipis/flag-icons) (MIT), optimisés avec SVGO
- Carte : [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth, domaine public)

## Jouer à plusieurs

- **Défi du jour** : 10 questions identiques pour tout le monde, un essai par jour, grille à partager (`#jour`).
- **Défi entre amis** : le lien `#defi-…` contient le mode, la difficulté, la graine du tirage et le score. L'ami joue exactement les mêmes questions ; à égalité de score, le plus rapide gagne.
- **Partage** : partage natif du téléphone, WhatsApp, Telegram, X, Facebook, SMS, e-mail, et image de résultat générée.
- **Trophées** : 14 trophées, +25 XP chacun.
- **Application** : installable sur l'écran d'accueil (manifest + service worker), fonctionne hors ligne après la première visite.
