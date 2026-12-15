# Gare du Désert — contexte du projet

Projet de jeu de Mehmet, mené à son rythme en vibe coding. Mehmet connaît Blender (props, personnages) mais ne code pas vraiment : Claude écrit le code, Mehmet teste et décide. Il veut aussi **apprendre le processus pro** (GDD, prototype, vertical slice, production, tests).

Réponds en français, simplement, par petites étapes jouables.

## L'idée
- Pitch : « Ici, les trains ne s'arrêtent pas. À toi de les convaincre. » Le joueur hérite d'un bout de désert traversé par deux voies ferrées (qui appartiennent au réseau, pas à lui), et fait naître une gare, puis une ville autour.
- Axe unique : **ta gare fait naître une ville**. L'argent n'est qu'un moyen.
- Pilier : gérer sa gare comme une entreprise (revenus, charges, personnel, réputation), à introduire progressivement.
- Réalisme accessible : règles cohérentes avec le vrai métier, présentées simplement.
- Sensations visées : calme (ambiances, avec parcimonie), stress de gestion, satisfaction de voir tourner ce qu'on a construit, fierté.
- Direction artistique : low poly, ambiance désert/western ensoleillée (même si contemporain). Saisons plus tard.

## Progression (linéaire pour l'instant)
1. Affiches publicitaires (premier revenu)
2. Quai, puis achat d'arrêts (« 1 train sur 10 » jusqu'à 10/10)
3. Hall (accueil + bureau)
4. Aménagement du hall (bancs, distributeur, kiosque, boulangerie…)
5. Agrandissement, abri de quai
6. Voie de service (entretien/maintenance des trains) — pas encore faite

Plus tard : électrification des voies du joueur (domaine de Mehmet : alimentation caténaire), partie libre (gare voyageurs ou technicentre), imprévus (panne sur la voie principale, intrusion sur les voies, manifestation, parc d'attractions), progression chronologique, version 3D vue FPS sous Godot 4.

## État actuel du prototype (gare-prototype.html)
- Page HTML autonome, canvas 2D en vue isométrique, sauvegarde auto (localStorage), pause / x3, jour/nuit.
- Mehmet aime le format **idle** (petites sessions) ; une version FPS viendra éventuellement plus tard.
- Déjà corrigé : placement des objets au toucher, trains qui se chevauchaient (distance de sécurité), arrêt plus court, beaucoup moins de trains.
- Retour de Mehmet : progression trop exponentielle (l'argent ne compte plus), terrain trop limité, peu de choses à faire, « manque de peps ».
- Prochains chantiers proposés : 1) économie en tension (charges, coûts croissants, arbitrages) ; 2) terrain extensible et placement libre ; 3) incidents et objectifs courts.

## Technique visée pour la version finale
Godot 4 + GDScript, modèles Blender en .glb, PC Windows (GPU AMD), Git/GitHub.
