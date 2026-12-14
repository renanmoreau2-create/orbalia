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

## J'explore la France

8 modes : régions, départements (noms, numéros, contours), préfectures, sous-préfectures, villes, fleuves et rivières, montagnes, mers, côtes et lacs. Outre-mer en encarts.

Données : [découpage administratif Etalab](https://github.com/etalab/decoupage-administratif) (préfectures et sous-préfectures officielles), contours [france-geojson](https://github.com/gregoiredavid/france-geojson). Tracés des cours d'eau reconstruits à partir des communes traversées.

## Niveaux d'expédition

Mousse (grands repères, 3 choix), Navigateur (tout, 4 choix), Cartographe (détails, 6 choix voisins), Géographe d'exception (réponse à écrire, joker à 4 choix pour la moitié des XP). Le cap automatique promeut ou rétrograde mode par mode selon les 20 dernières réponses.

## Réponse sur la carte

Pays, départements, régions et villes peuvent aussi se jouer en touchant la carte : sélection, validation, puis bonne réponse en vert, choix en rouge et distance en kilomètres. Cartes colorées en exploration (coloriage par voisinage), sobres en quiz, étiquettes après chaque réponse, petits drapeaux dans les réponses au rang Mousse, bouton Passer, Pays du jour.
