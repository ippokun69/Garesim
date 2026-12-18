# La Grande Ligne — contexte du projet

Jeu de Mehmet, fait en vibe coding : Claude code, Mehmet teste et décide. Il ne code pas vraiment, il connaît Blender. Il veut **apprendre le processus pro** : GDD, prototype, vertical slice, tests.

## Comment travailler avec Mehmet
- Réponds en français, simplement, par petites étapes jouables.
- **Dis-lui les contraintes et les coûts cachés** de chaque idée. Ose dire non ou proposer mieux : il ne veut pas qu'on exécute tout ce qu'il dit.
- Son piège, selon lui : penser à trop de choses à la fois, puis abandonner quand il est insatisfait. Il faut donc un noyau solide d'abord, puis une couche à la fois, chacune peaufinée.
- Ambition : un jeu **profond et original**, pas un petit jeu IA qui recopie un gameplay. On emprunte des idées qui marchent, mais le mélange doit être neuf.
- Pour les artifacts, ne dis jamais « publié » : dis « j'ai créé » ou « j'ai mis à jour ».
- Pas de pull request. On pousse sur des branches ; on ne touche à `main` (la version en ligne) que si Mehmet le demande.

## Le jeu (détail dans le GDD)
- **Pitch :** construis le chemin de fer du Far West vers l'Ouest : extrais, fabrique, et pousse ta ligne jusqu'au Clou d'or. Un Factorio sur une seule voie ferrée, jouable au téléphone tenu vertical.
- **Piliers :** une seule grande ligne (la place est rare), tout se fabrique, le Far West a un prix.
- **Boucle :** extraire → fabriquer → transporter → avancer (le chantier pose les rails livrés, le brouillard recule).
- **Carte :** bande verticale (Est en haut, Pacifique en bas). On construit à 3 cases du rail au maximum. Voies d'évitement posées librement. Le chantier avance tout seul tant qu'il a des rails. Génération procédurale avec graine et règles de garantie.
- **But :** le Clou d'or, là où la ligne rejoint un rival qui monte du Pacifique. Zones : plaines → désert → terres amérindiennes → montagnes → côte.
- **Couches, plus tard et une à la fois :** ouvriers (manger + dormir), recherche (dossiers livrés au Bureau des ingénieurs), menaces vivantes.
- **Menaces vivantes :** les bandits d'abord, et seuls. L'argent transporté les attire, comme la pollution dans Factorio. On les voit venir (fumée, cavaliers, son, flèche radar), et on répond en construisant (fort, wagon blindé, clôtures…). Pas de pop-up « choix A/B » pour les petits événements. Seulement 2 ou 3 grands choix historiques (terres amérindiennes, prisonniers), traités sérieusement, avec des conséquences visibles dans le monde.
- **Le monde se met en pause** quand l'appli est fermée. Pas de Clash of Clans : Mehmet n'aime pas ce genre.
- **Format conseillé, pas encore tranché :** des chapitres (une zone = une partie de 20 à 40 min, ce qu'on construit sert pour la suite). Durée totale visée : 8-9 h ou plus.
- **Mis de côté :** le nom « Mégasonique » (gardé pour un éventuel DLC).

## Liens
- GDD (doc vivant, Mehmet y répond aux questions) : https://claude.ai/artifact/CZNioPSnfaxBwQRyHMxzZs
- Planche d'ambiance (4 écrans de téléphone) : https://claude.ai/artifact/LgeUJanygoHZC9oSCshrEL
  - Palette : sable #DCC18B, bois sombre #2A1D14, rouille #B5532A, crème #FBF3E0.
  - Polices : Rye (titres) et Barlow Semi Condensed.

## Prototype 0 : fait (`grandeligne/index.html`, branche `grande-ligne`)
Artifact pour le téléphone : https://claude.ai/artifact/AikxCduP7p7eJWZ137stJM

Une seule zone, les Plaines, carte n°1869 générée avec une graine. 5 bâtiments + voie d'évitement. Rails à la main au début. Trains automatiques. But : km 100 avec un chrono et un record par carte. **Pas** d'ouvriers, de recherche, de bandits ni de rival.

Choix faits en le codant :
- **Pas de rails dessinés au doigt.** Chaque bâtiment se branche seul sur la Grande Ligne par un petit embranchement. La seule voie posée à la main est la voie d'évitement (4 cases, une boucle à droite).
- **Bande de 3 cases :** une seule colonne de bâtiments 2×2 de chaque côté. On ne bâtit qu'entre le dépôt et le camp.
- **Le camp du chantier sert aussi de magasin :** le bois et le fer livrés au camp vont dans le même stock que le dépôt. Sinon tout remontait au km 0.
- **Le dépôt garde une réserve :** sous 20 fer ou 20 bois, il est servi en priorité, sinon on ne pouvait jamais acheter de 2ᵉ train.
- **Conseils (ligne en haut), seulement s'ils sont faisables, dans cet ordre :** chaîne de base → mine épuisée → « refais une chaîne près du front » → voie d'évitement (panneaux rouges sur les trains arrêtés) → acheter un train ou un wagon.

Technique des trains, vérifiée par tests :
- Réservation **par tronçon entre deux gares** : les gares (bâtiments, camp, évitements) ont une place infinie, et un train ne part que si tout le tronçon jusqu'à la gare suivante est à lui.
- Un train de 4 wagons tient pile dans une voie d'évitement : c'est pour ça que le maximum est de 4 wagons.
- Poser ou retirer un évitement, ou faire avancer le camp, = un « gel » de ces cases. **Un seul gel à la fois**, sinon deux gels peuvent se bloquer (bug trouvé au test de torture).

Tests (scripts Playwright, joueur automatique) :
- Le bot qui suit les conseils finit en **15-18 min** (un humain : sans doute 20-25 min).
- Torture : 40 cartes, des centaines de poses et retraits au hasard, 12 trains de 4 wagons → 0 collision, 0 blocage.

## Prochaine étape : faire tester le prototype 0
2-3 personnes, sans rien expliquer. On les regarde en silence, on reprend le téléphone après 10 min, on pose 3 questions. Bons signes : ils comprennent en 2 min, ils râlent quand on reprend le téléphone, Mehmet y rejoue sans que ce soit pour tester.

## Ce qu'on garde de Mégasonique (megasonique/index.html, branche `megasonique`)
Le code peut être repris, c'est un seul fichier HTML5 canvas en JS pur :
- **Réseau :** rails = arêtes entre cases (`ek(a,b)`), adjacence `ADJ`. Les cases d'un bâtiment sont reliées entre elles, donc les trains traversent les bâtiments.
- **Trains répartiteurs (`pickJob`) :** producteurs × consommateurs, priorité au consommateur à sec, entrée d'une usine bouchée en dernier, tour de rôle (vieillissement par liaison), besoin de l'objectif plafonné.
- **Réservations sans collision ni blocage :** file d'attente par case, dans l'ordre des départs. Un train n'entre sur une case que s'il est premier de sa file, et la libère quand sa queue est passée. Le chemin le plus court pénalise les cases chargées, donc une 2ᵉ voie sert d'évitement.
- **Leçons d'interface au doigt :**
  - tracé « en projet » à valider (pas de pose accidentelle) ;
  - cadre de couleur quand un outil est actif ;
  - hystérésis de 0,2 case pour la précision ;
  - prix affiché au-dessus du doigt ;
  - un doigt pour dessiner, deux pour bouger.
- **Leçons de jeu :** les trains qui disparaissent dans les bâtiments, c'est amusant à regarder. Les incidents réglés en tapant dessus plaisaient, mais les menaces réglées en construisant iront plus loin.
- **Méthode de test :** scripts Playwright avec un joueur automatique qui suit les astuces. On mesure le temps des objectifs et on vérifie l'absence de collision et de blocage sur des réseaux au hasard.

## Technique
- Prototypes : une page HTML5 canvas autonome, testée au téléphone via un artifact.
- Version finale : à décider pour du mobile. L'ancienne idée était Godot 4 (exporte sur Android et iOS) avec des modèles Blender.

## Archives
`archives/NOTES-gare-du-desert-et-megasonique.md` contient l'historique complet des anciens prototypes :
- **Gare du Désert** (`index.html` à la racine, branches `economie-en-tension`, `incidents-objectifs`, `terrain-extensible`, `polissage`) : mis de côté.
- **Mégasonique** (dossier `megasonique/`) : mis de côté.

Rien n'est supprimé, tout est rangé.
