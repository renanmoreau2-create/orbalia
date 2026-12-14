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
