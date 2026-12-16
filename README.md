# Gare du Désert (GareSim)

> Ici, les trains ne s'arrêtent pas. À toi de les convaincre.

Un jeu de gestion calme (idle) : tu hérites d'un bout de désert traversé par deux voies ferrées, et tu fais naître une gare, puis une ville autour.

**Jouer :** https://ippokun69.github.io/Garesim/

## État
Prototype v0.6, en HTML (un seul fichier, `index.html`), vue isométrique low poly, ambiance western.

- Affiches publicitaires, quai, achat d'arrêts de trains
- Hall de gare aménageable, abri de quai
- Une ville qui grandit avec les voyageurs
- Économie en tension : bilan chaque jour (salaires, entretien), redevance par arrêt, personnel, tarif
- Terrain extensible : parcelles à acheter, constructions à placer librement (palmiers, fontaine, food truck, parking, arrêt de bus)
- Incidents à gérer (serpent, tempête de sable, panne, intrusion…) et contrats du réseau
- Cycle jour/nuit (heure dorée, nuit éclairée par les lampadaires et les fenêtres), ombres qui suivent le soleil, pause / vitesse x3, sauvegarde automatique dans le navigateur
- Panneau en onglets (Gare, Gestion, Terrain, Ville), pensé pour le téléphone

## Prochaines étapes
1. ~~Économie en tension (charges, coûts croissants, arbitrages)~~ fait en v0.2
2. ~~Terrain extensible et placement libre~~ fait en v0.4
3. ~~Incidents et objectifs courts~~ fait en v0.3
4. ~~Polissage de l'existant~~ fait en v0.5, ~~ambiance et visuels~~ fait en v0.6
5. Voie de service, puis électrification

## Prototype « Mégasonique » (exploration)
Dans `megasonique/` : un jeu d'usine ferroviaire façon Factorio, en version très simple. On trace des voies au doigt entre des mines, des fonderies et des ateliers, et de petits trains transportent tout seuls les ressources. Objectif final : un train mégasonique.

Le contexte complet du projet est dans `CLAUDE.md`.
