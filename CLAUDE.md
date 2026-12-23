# La Grande Ligne — contexte du projet

Jeu de Mehmet, fait en vibe coding : Claude code, Mehmet teste et décide. Il ne code pas vraiment, il connaît Blender. Il veut **apprendre le processus pro** : GDD, prototype, vertical slice, tests.

## Comment travailler avec Mehmet
- Réponds en français, simplement, par petites étapes jouables.
- **Dis-lui les contraintes et les coûts cachés** de chaque idée. Ose dire non ou proposer mieux : il ne veut pas qu'on exécute tout ce qu'il dit.
- Son piège, selon lui : penser à trop de choses à la fois, puis abandonner quand il est insatisfait. Il faut donc un noyau solide d'abord, puis une couche à la fois, chacune peaufinée.
- Ambition : un jeu **profond et original**, pas un petit jeu IA qui recopie un gameplay. On emprunte des idées qui marchent, mais le mélange doit être neuf.
- Pour les artifacts, ne dis jamais « publié » : dis « j'ai créé » ou « j'ai mis à jour ».
- Pas de pull request. Depuis le 19/12, `main` ne contient que le prototype 2 (à la racine, `index.html`), à la demande de Mehmet ; on travaille sur `grande-ligne` et on ne met `main` à jour que s'il le demande.
- Les anciens fichiers (Gare du Désert, Mégasonique, prototypes 0 et 1, `archives/`) ont été retirés de `main` et de `grande-ligne` le 19/12 ; ils restent dans l'historique git (dernier commit qui les contient : 88e84c8).

## Le jeu (détail dans le GDD)
- **Pitch :** construis le chemin de fer du Far West vers l'Ouest : extrais, fabrique, et pousse ta ligne jusqu'au Clou d'or. Un Factorio sur une seule voie ferrée, jouable au téléphone tenu vertical.
- **Piliers :** une seule grande ligne (la place est rare), tout se fabrique, le Far West a un prix.
- **Boucle :** extraire → fabriquer → transporter → avancer (le chantier pose les rails livrés, le brouillard recule).
- **Carte :** bande verticale (Est en haut, Pacifique en bas). On construit à 5 cases du rail au maximum (3 au prototype 0, jugé trop étroit). Voies tiroirs et d'évitement posées librement. Le chantier avance tout seul tant qu'il a des rails. Génération procédurale avec graine et règles de garantie.
- **But :** le Clou d'or, là où la ligne rejoint un rival qui monte du Pacifique. Zones : plaines → désert → terres amérindiennes → montagnes → côte.
- **Couches, plus tard et une à la fois :** ouvriers (manger + dormir), recherche (dossiers livrés au Bureau des ingénieurs), menaces vivantes.
- **Menaces vivantes :** les bandits d'abord, et seuls. L'argent transporté les attire, comme la pollution dans Factorio. On les voit venir (fumée, cavaliers, son, flèche radar), et on répond en construisant (fort, wagon blindé, clôtures…). Pas de pop-up « choix A/B » pour les petits événements. Seulement 2 ou 3 grands choix historiques (terres amérindiennes, prisonniers), traités sérieusement, avec des conséquences visibles dans le monde.
- **Le monde se met en pause** quand l'appli est fermée. Pas de Clash of Clans : Mehmet n'aime pas ce genre.
- **Format conseillé, pas encore tranché :** des chapitres (une zone = une partie de 20 à 40 min, ce qu'on construit sert pour la suite). Durée totale visée : 8-9 h ou plus.
- **Mis de côté :** le nom « Mégasonique » (gardé pour un éventuel DLC).

## Liens
- GDD (doc vivant, refait le 19/12 pour le prototype 2) : https://claude.ai/artifact/CZNioPSnfaxBwQRyHMxzZs
- Jeu jouable (prototype 2) : https://claude.ai/artifact/T5qFLqsRjgHy8hAnRtq33W ; en appli : GitHub Pages sur `main` (https://ippokun69.github.io/garesim/), à activer par Mehmet.
- Planche d'ambiance : supprimée le 19/12 (il reste la palette et les polices ci-dessous).
  - Palette : sable #DCC18B, bois sombre #2A1D14, rouille #B5532A, crème #FBF3E0.
  - Polices : Rye (titres) et Barlow Semi Condensed.

## Prototype 0 : fait (historique seulement : fichier et artifact supprimés le 19/12)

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

Retour de Mehmet : « un peu long ». Ce qui était long, c'étaient **les attentes**, pas la distance : on garde le km 100.

## Prototype 1 : fait (historique seulement : fichier et artifact supprimés le 19/12)

Demandes de Mehmet : conduire soi-même un train principal puis l'automatiser, un trajet précis par train, des wagons mixtes de plus en plus nombreux, charger sans quitter la grande ligne, optimiser les allers-retours, petits trains achetés plus tard, poser tiroirs et évitements librement, plus de place en largeur. Monnaie : pas pour l'instant (on paie en bois et en fer).

Choix faits en le codant :
- **Bande de 5 cases** de chaque côté (colonnes 2 à 12, grande ligne en colonne 7). Deux colonnes de bâtiments 2×2 par côté.
- **Un bâtiment a besoin d'un quai :** une case de grande ligne ou de voie droite juste à côté. Un gisement loin du rail se sert donc avec un **tiroir** posé devant.
- **Conduite : toucher un arrêt** (bâtiment, camp, dépôt, voie, case de ligne). Le train choisi y va par le chemin le plus court.
- **Wagons mixtes** (versions 1.1 et 1.2, voir plus bas). On décharge partout où la marchandise est acceptée.
- **Répéter / Conduire / Reprendre :** « Répéter » rejoue la plus petite boucle du journal d'arrêts. « Conduire » reprend la main en gardant le trajet, « Reprendre » le relance.
- **Charbon avec filet :** le tender se remplit aux arrêts (stock, mine de charbon, ou ses propres wagons de charbon sous 34 %). Tender vide = train lent (0,8 au lieu de 3), jamais bloqué.
- **Les mines coûtent seulement du bois.** Sinon : pas de charbon → pas de fer → pas de mine = blocage au démarrage.
- **Un wagon acheté s'attache au dépôt ou au camp** (le trajet automatique ne remonte jamais au dépôt).
- **Petit train :** 12 fer + 8 bois, 2 wagons au plus, brûle moitié moins. Train principal : 6 wagons au plus.
- **Voies :** on tire du doigt depuis la grande ligne, de côté puis le long. Si on revient sur la ligne, c'est un évitement. Un simple toucher pose un tiroir de 4 cases. Ensuite on règle avec ◀ ▶ − + et on valide ✓.

Technique des trains (tests réussis) :
- Réseau **monotone** : chaque arête change la ligne de ±1, donc un train garde son sens et tient sur W+1 lignes consécutives.
- Plan = Dijkstra sur (case, sens, phase), avec **un seul rebroussement** permis, seulement quand la queue est sur un aiguillage. **Tout le chemin est réservé d'un coup**, puis chaque case est libérée quand la queue passe.
- Déblocage : **refuge** (un train qui attend > 1 s se gare sur une voie de côté sur son chemin) et **esquive** (un train auto qui attend > 5 s s'écarte). Sans aucune voie de côté, deux trains face à face restent bloqués : le conseil le dit (« pose une voie d'évitement entre eux »).

Tests (scripts Playwright dans le scratchpad, `p1/`) :
- Bot qui suit les conseils : **14 à 23 min** avec cadenas, 21 à 28 min sans (4 cartes).
- Torture (6 cartes, 5 petits trains aux trajets au hasard, voies posées et retirées au hasard) : 0 collision, 0 erreur de réservation. Il reste des blocages créés par le joueur (ex. un trajet dont tous les arrêts sont au même endroit).
- Face à face : évitement 20 s, tiroir 33 s. Interface tactile (iPhone 13) OK. Sauvegarde puis rechargement OK. 0,07 ms par pas de simulation.

### Version 1.1 (après la 1re partie de Mehmet)
Sa 1re partie : km 100 en 33:40, 2 trains, 8 bâtiments, 2 voies. Ses retours :
- les voies sont trop limitées (formes + geste au doigt), et elles devraient coûter des rails ;
- il n'a trouvé ni « Répéter » ni les cadenas ;
- **trop de ressources en quantité.** Le bot le confirme : 156 fer inutilisés à la fin, alors que le bois manque tout le temps ;
- il ne comprenait pas qu'un 2ᵉ wagon refuse la même marchandise. Selon lui, des wagons dédiés à une marchandise viendront plus tard, avec la recherche.

Changements :
- **Plus de cadenas.** À la main, les wagons se remplissent librement, plusieurs wagons avec la même marchandise. En automatique, le train **attribue ses wagons** : un par marchandise de son trajet (une marchandise compte si un arrêt la produit et qu'un autre arrêt du trajet la prend), puis les wagons en plus vont aux rails, puis au charbon. Un wagon vide montre sa marchandise en grisé. S'il manque des wagons, le conseil le dit.
- **En automatique, on ne charge pas ce que personne sur le trajet ne peut prendre** (stock plein, usine pleine). Sinon un wagon reste bouché pour toujours.
- **Bouton « Vider »** (la cargaison est perdue). Il apparaît si le train est plein, à l'arrêt, sans échange depuis 4 s, ou si personne ne veut sa cargaison (avec un conseil). Raison : à la main, un train garé à une mine remplit tous ses wagons de minerai, la forge est pleine sans charbon, et il n'y a plus de place pour le charbon = blocage total.
- **Les voies se paient en rails :** 1 par case + 1 par aiguillage. On prend d'abord les rails du chantier, puis ceux du dépôt. Le chantier pose ses rails tout de suite, donc en pratique on **fabrique les rails au dépôt** (2 fer + 2 bois → 4 rails), et les messages le disent.
- **Économie plus serrée :**
  - la forge donne 1 fer (au lieu de 2) toutes les 1,6 s ;
  - les gisements font 200 (au lieu de 300) ;
  - départ avec 34 bois, 22 fer, 12 charbon ;
  - **la 1re scierie est offerte**, pour qu'on ne puisse pas se bloquer sans bois.
- **Carte :** un gisement de fer et un de charbon **collés au rail** au moins toutes les 30 lignes (vérifié sur 300 cartes). Sinon : mine épuisée → tiroir → rails → fer → charbon = blocage (le bot l'a trouvé).
- Les records repartent à zéro (`grandeligne-p1b-rec`), car la carte et les règles ont changé. La sauvegarde passe en v:3.

Tests 1.1 :
- **Bot : 10 cartes, 16 à 24 min (vers 19 min en général).** Les stocks restent bas : 0 à 46 fer au lieu de 156.
- Le bot conduit maintenant à la main comme un joueur raisonnable jusqu'à 5 wagons : livrer ce qu'il porte, sinon aller chercher ce qui manque. Il fait aussi des allers-retours bois et fer, fabrique des rails pour les tiroirs et vide ses wagons si besoin.
- Torture : 0 collision, 0 erreur. Sauvegarde puis rechargement OK.

### Version 1.2 (chargement à la main, recherche)
Demandes de Mehmet : « on ne contrôle pas assez ce qui entre dans le wagon ». D'abord charger à la main, puis la recherche apporte le chargement automatique, puis une autre recherche permet de dédier un wagon à une marchandise. Il a aussi vu un petit train prendre des rails dans son wagon (ça l'a bloqué). Et il veut pouvoir ranger des rails au dépôt, à la main.

Ses choix : déchargement automatique ; une mini-recherche ; avant les wagons dédiés, le chargement auto remplit tout.

Changements :
- **Charger = toucher le wagon** (pastille en bas) quand le train est à l'arrêt. Chaque toucher passe à la marchandise suivante de l'arrêt (celle du bâtiment visé d'abord), puis « on arrête ». La pastille devient pointillée, avec « + ». L'ordre s'efface quand le train repart ou que le wagon est plein.
- **Ou toucher le bâtiment** où le train est arrêté (un appui long marche aussi, c'est le même geste). Idée de Mehmet. Chaque toucher remplit un wagon de plus avec ce que fait le bâtiment : d'abord un wagon entamé de la même marchandise, sinon un wagon vide. Avant, ce toucher ne faisait rien. Si le train roule encore, un message dit d'attendre l'arrêt.
- **Décharger reste automatique** partout où la marchandise est acceptée. Seule exception : **le dépôt ne prend jamais les rails tout seul.** Pour les ranger, on touche le wagon de rails au dépôt (« ↓ »). Les rails rangés paient les voies.
- **Recherches** (menu « Trains », une à la fois) :
  - « Chargement automatique » : 10 fer + 10 bois, 20 s. Un train en trajet charge tout seul, il remplit tout. Il ne charge pas ce que personne sur le trajet ne prend, et jamais les rails du dépôt.
  - « Wagons dédiés » : 20 fer + 20 bois, 40 s, après la 1re. Sur un train automatique, toucher un wagon lui donne une marchandise (cadenas, wagon couleur rouille).
- « Répéter » est grisé tant que le chargement automatique n'est pas trouvé.
- Le plan automatique de la 1.1 (wagons attribués d'office) est remplacé par ces choix du joueur.
- Les conseils et l'écran d'accueil expliquent le chargement à la main. Records remis à zéro (`grandeligne-p1c-rec`), sauvegarde v:4.

Tests 1.2 :
- **Bot : 10 cartes, 22 à 29 min (vers 25 min en général),** contre 19 en 1.1. Phase à la main : 7 à 13 min ; le bot automatise vers 8 à 11 min. Un humain mettra sans doute 35 à 45 min. Réglable : prix et durée des recherches, wagons de départ.
- Interface (iPhone 13) : charger à la mine (minerai dans le wagon après 6 s), lancer une recherche, ranger 8 rails au dépôt. Tout marche.
- Torture : 0 collision, 0 erreur de réservation, 0 erreur. Il reste des blocages créés par des trajets au hasard (comme avant).
- Sauvegarde puis rechargement OK (km 41 → 75, 0,02 ms par pas).

### Boîte noire (journal de partie), ajoutée pendant le test de la 1.2
Mehmet voulait que je le regarde jouer. Je ne vois pas son écran, donc le jeu tient un journal : menu (roue) → « Journal de partie (pour Claude) » → « Copier le journal », puis il le colle dans la conversation. Le bouton est aussi sur l'écran de fin.
- Le journal vit dans la sauvegarde (`S.jl`), rien n'est envoyé nulle part. Une vieille sauvegarde commence son journal à la reprise (« journal depuis … »).
- Ce qu'il note :
  - ordres donnés aux trains (`P → Mine de fer`) ;
  - chaque arrêt d'un train conduit à la main : durée, temps passé à ne rien faire, ce qui est entré ou sorti des wagons ;
  - messages, avec « ✗ » quand le son « non » sonne ; les répétitions sont regroupées (×n) ;
  - conseils affichés ;
  - constructions, voies, achats, menus ouverts, poses annulées, vitesse ;
  - une ligne de bilan par minute : km, stocks, et répartition du temps du train principal (roule / échange / attend la production / rien / bloqué), touchers, touchers dans le vide.
- Le début est un résumé, avec les plus longues attentes sans rien faire.
- Partie complète du bot : environ 150 lignes, 10 000 caractères. Pas de coût mesurable (0,024 ms par pas).
- Pour lire un journal : regarder d'abord le résumé, puis les « rien » longs, les ✗ et les touchers dans le vide.

### 1re partie de la 1.2 avec la boîte noire (carte 1869)
**Km 100 en 22:34** (1re partie de la 1.1 : 33:40). 5 bâtiments, 1 voie (posée à 15:36), un petit train à 14:21, et la recherche « Chargement automatique » seulement à 18:13. **On gagne sans jamais automatiser.**

Ce que le journal montre :
- **Trop facile, trop court** (confirme le n°8) : 4 voyages de 40 rails suffisent. De km 22 à km 59 en 2 minutes, puis km 79 à 13:00.
- **Le pire moment : bloqué à km 79 de 12:30 à 17:42.** Mine de charbon épuisée à 10:17, mine de fer à 11:26. Plus de charbon pour le tender (train lent). 36 fer au dépôt, mais **le dépôt ne rend pas le fer ni le bois aux wagons** (seulement les rails). Il s'en sort seul : nouvelle mine de charbon à 16:31 (km 5), nouvelle mine de fer à 20:11 (km 16). À améliorer : montrer où est le prochain gisement, et pouvoir reprendre du stock au dépôt (lien avec les zones de stockage, n°4).
- **Bug du 1er conseil** : « Ton train porte 10 rails. Touche le chantier » est resté affiché de 0:00 à 4:07, alors qu'il avait rangé ces rails au dépôt à 0:48. Et « Le train descend vers le chantier… » s'affichait à chaque départ, même vers la scierie. Ce conseil (`!S.f.del1` dans `hintText`) cachait tous les autres. À corriger : se baser sur ce que le train porte vraiment, et sur sa destination.
- **102 sons « non »**, surtout « Plus de wagon libre » (×28 à 20:33, ×10 à 5:40) : il touche un bâtiment pour charger alors que tous les wagons sont pleins. Intention à lui demander.
- **« Attends qu'il soit arrêté, puis touche encore… » environ 20 fois** (×8 au chantier à 4:31) : il touche pendant que le train roule. Il voudrait sans doute commander le chargement à l'avance. Petit bug aussi : ce message parle de charger au chantier, qui ne donne rien.
- **Beaucoup de « P → Ce point de la voie »** : il place le train au case près dans son bloc compact.
- **Mehmet confirme : devant une mine, parfois le train « ne voulait pas » charger, il devait le replacer.** Cause probable, d'après le journal (5:40 → 6:07, « Plus de wagon libre » ×10) : chaque wagon garde **un reste** d'une autre marchandise (ex. 4 bois, 6 fer, 3 minerai). Un wagon = une marchandise, donc aucun wagon ne peut prendre la nouvelle. En roulant, le train décharge un peu ailleurs, ce qui libère un wagon : d'où l'impression qu'il faut « se replacer ». Le message ne dit pas quel wagon bloque, ni pourquoi. **Mehmet dit que non : il avait des wagons libres.** La cause reste donc inconnue. Il va refaire la situation et m'envoyer le journal. Attention : le journal ne note pas encore où il touche, ni pourquoi un toucher n'a rien donné.
  - Correction proposée pour la 1.3 : un message qui nomme les wagons bloquants (« Wagon 1 : 4 bois, personne ici n'en veut ») et les fait clignoter ; pouvoir **vider un seul wagon** (pas tout le train).
- Le jeu marche bien sur ces points : 12 touchers dans le vide sur 503 (la précision du toucher est bonne), le chargement en touchant le bâtiment est adopté tout de suite, les trains ne se bloquent presque pas entre eux (1 %).

### Version 1.3 (après le journal de la 1re partie de la 1.2)
Mehmet a validé 6 points ; j'en ai ajouté un 7e, petit.
- **Rails rééquilibrés** : 4 rails par km au lieu de 2 (l'atelier donne toujours 2 rails pour 1 fer + 1 bois). Les 100 km demandent donc 400 rails, soit 200 fer. Le chantier démarre avec 26 rails au lieu de 8, pour garder les 9 premiers km comme avant : avec une ligne de départ plus courte, les premiers gisements sont hors d'atteinte et le bot se perd.
  - Bot sur 10 cartes : **32 à 41 min**, contre 22 à 29 en 1.2. Autres réglages essayés : 5 rails/km → 43 à 46 min ; 3 rails/km avec 1 fer → 1 rail → 49 à 52 min ; 4 rails/km avec 1 fer → 1 rail → pas fini en 40 min.
- **Charger par dizaine** : un ordre compte ce qu'il charge (`w.lq`, 10 au plus, moins si le wagon est entamé) et s'arrête après. Le « tapis roulant » d'un bloc compact ne tourne plus tout seul (testé : 1 toucher = 10 pris, même si l'usine voisine vide le wagon au fur et à mesure).
- **Commander à l'avance** : pendant que le train roule vers un bâtiment, le toucher encore ajoute un wagon à charger à l'arrivée (`T.pq`, exécuté dans `onStop` par `runPre`). Un nouvel ordre de trajet annule la commande. Vers un lieu qui ne produit rien (chantier) : « Le train y va déjà. »
- **Message clair quand aucun wagon n'est libre** : il nomme les wagons qui gênent (« wagon 1 (4 rails), wagon 2 (3 bois) ») et ils clignotent 6 s.
- **Vider un seul wagon** : toucher un wagon qui gêne (il clignote, ou il n'a rien à charger ici) l'arme. Le toucher encore dans les 4 s le vide (perdu). Noté dans le journal.
- **Bug du 1er conseil corrigé** : il se base sur les rails que le train porte vraiment, et « Le train descend vers le chantier… » ne s'affiche que s'il y va.
- **7e point, pas demandé : le train reste sélectionné** après le menu Bâtir ou la pose d'un bâtiment (`keepSel` / `backSel`). Avant, toucher une mine juste après une pose ouvrait sa fiche au lieu de charger. C'est peut-être le souci de chargement refusé que Mehmet a décrit.
- **« Pas de wagon libre » alors qu'un wagon est vide** (signalé par Mehmet). Cause probable : un wagon vide garde un ordre pour une autre marchandise qui n'est pas venue (ex. fer à une forge vide). Il apparaît vide, mais il n'était pas compté comme libre. Maintenant, toucher un bâtiment reprend ce wagon (ordre : wagon entamé de la même marchandise, puis wagon vide sans ordre, puis wagon vide en attente). Le message signale aussi un wagon acheté qui attend au dépôt. Pas encore confirmé que c'était son cas.
- **Le chargement s'arrête quand le bâtiment est vide** (idée de Mehmet). Un ordre prend jusqu'à 10, mais si le bâtiment n'a plus rien depuis 1 s, l'ordre s'arrête, avec un message (« Wagon 1 : 4 charbon, la mine de charbon n'en a plus »). Toucher un bâtiment vide le dit tout de suite. Le train n'attend donc plus la production. Bot : 9 parties sur 11 finies en 32 à 44 min. Sur la carte 1869, il cale 2 fois sur 3 (wagons encombrés en automatique) ; c'est une faiblesse du bot, car Mehmet a fini cette carte en 23 min.
- **Conseils stables** : un conseil reste affiché au moins 3 s (`hintT`). Avant, deux conseils pouvaient alterner chaque seconde.
- **Boutons « Aller à »** (Mehmet confirme : ses usines étaient hors de l'écran, d'où les sauts de puce sur la ligne). Dans le panneau d'un train conduit à la main, une rangée de boutons qui défile au doigt : Chantier, Dépôt, Scierie, Mine de fer, Mine de charbon, Forge, Atelier (le plus récent de chaque sorte, mine épuisée exclue). Un bouton agit comme toucher le bâtiment (`orderTo`) : y aller, charger si le train y est déjà, commander à l'avance s'il y va. Remplace la ligne « Trajet noté » en conduite à la main.
- **Boutons « Tes trains »** (demande de Mehmet : au tout début, il devait passer par « Trains » puis « Voir »). Quand rien n'est sélectionné, le panneau du bas montre un bouton par train (« Principal », « Petit 1 »…). Un toucher sélectionne le train et y amène la carte. Le bouton « Chantier » flottant remonte au-dessus de ce panneau. Pas de place dans la barre du haut : il reste 5 px sur un écran de 360 px.
- Records remis à zéro (`grandeligne-p1d-rec`). La sauvegarde reste en v:4 : une partie en cours continue avec les nouvelles règles.
- Tests : interface iPhone 13, chacun des 6 points ; sauvegarde et rechargement ; journal ; torture (0 collision, 0 erreur). 0,04 ms par pas.

### 1re partie de la 1.3 (journal, carte 1869)
**Km 100 en 23:37**, toujours avec 1 seul train, 5 bâtiments et 0 voie. La recherche « Chargement automatique » est trouvée à 3:25, mais il n'a **jamais utilisé Répéter**. Il bat le bot (32 à 41 min) de 10 minutes : **en jouant à la main dans un bloc compact, automatiser ne rapporte rien.** C'est le vrai problème de fond (voir n°8 et l'idée du train de chantier ci-dessous).
- Ce qui va mieux : 15 sons « non » au lieu de 102, « rien » 22 % au lieu de 50 %. Il utilise beaucoup la commande à l'avance.
- **Bug : les conseils clignotent.** De 1:22 à 1:57, « Touche la mine de fer… » et « Porte le minerai… à la forge » alternent chaque seconde (dans un bloc compact, la cargaison change sans arrêt). Au début, « Ton train porte 10 rails » alterne aussi avec « pose une scierie », selon que le train roule ou non. À corriger : garder un conseil affiché au moins quelques secondes.
- **Sauts de puce sur la ligne** : séries de 8 « P → Ce point de la voie » en 5 s (5:47, 11:39, 21:51), juste après une livraison au chantier. **Confirmé par Mehmet** : ses usines étaient hors de l'écran. Corrigé avec les boutons « Aller à ».
- À 18:45, il démolit scierie, forge et atelier pour les reconstruire plus bas (km 8 à 11), près des nouvelles mines : il déplace son usine.
- Idée à lui proposer (gros changement) : **le train principal devient le train de chantier.** Le chantier ne pose des rails que si le train principal est à côté. Il faut alors des petits trains automatiques pour l'approvisionner, et l'automatisation devient nécessaire. Ça rejoint son idée de départ (« un train principal, et des trains moins importants pour automatiser »).

### Version 1.4 « train de chantier » (à l'essai, pas encore équilibrée)
- **Le chantier ne pose que si le train principal est au front.** Zone du chantier = les 12 dernières rangées de la ligne (`FZ`, quai du camp dans `netBuild`).
  - Le train principal envoyé au chantier va **au bout de la ligne** (`goalFn` et `atGoal` alignés : rangée ≥ `S.R-1`). Les autres trains s'arrêtent à l'entrée de la zone.
  - Le train principal suit seul le chantier quand on l'y a envoyé (`M.front`, but « case » au bout dans `tickCamp`).
  - Le bois, le fer et le charbon ne vont au stock que si le train est venu exprès au chantier (`T.campStop`). Sinon, au début, la zone couvre les usines et avalerait leur fer.
  - Étiquette « attend le train » sur le chantier, et un conseil.
- **Tracer le trajet** remplace « Répéter » : bouton « Tracer » ; on touche les arrêts (carte ou boutons « Aller à ») ; ils sont numérotés sur la carte ; ↶ retire le dernier ; ✓ valide (`routing`, `setRoute`). La tournée d'un train automatique sélectionné est aussi numérotée.
- **Évitement en un toucher** : l'outil voie propose d'abord un évitement de 6 cases (10 rails), sinon un tiroir.
- **1er charbon plus loin** (rangée ~15 au lieu de ~9), 8 à 10 rangées après le 1er fer (vérifié sur 300 cartes).
- **Filet : la 1re forge ne coûte que du bois.** Sinon : wagons achetés, plus de fer, pas de forge = blocage (le bot l'a trouvé). La démolition rend la moitié de ce qui a été payé.
- Conseil quand plusieurs trains roulent sans évitement.
- Bugs trouvés par le bot en route, tous de vrais blocages : arrivée au chantier « au milieu des usines », attente sans fin à mi-zone, train principal garé devant les usines quand le front est proche.
- **Bot 1.4** (`botlib14.js`) : petits trains sur la chaîne des usines jusqu'au chantier, train principal au front quand le chantier est à plus de 18 rangées des usines, évitements le long de la ligne. **Seulement 2 parties sur 8 finies en 75 min (39 et 46 min) ; les autres s'arrêtent entre km 29 et km 96.** On ne sait pas encore si le jeu est trop lent ou si le bot joue mal (petits trains de 2 wagons, croisements).
- Tests interface (iPhone 13) : tout passe, y compris tracé, évitement, train de chantier, sauvegarde et rechargement.
- **Menus sur les côtés** (demande de Mehmet : les menus prenaient trop de place ; il veut voir le plus possible de la ligne verticale). Plus de barre en haut ni en bas :
  - colonne gauche (`#railL`) : bois, fer, charbon, km ;
  - colonne droite (`#railR`) : Menu, Bâtir, Trains, Chantier/Dépôt, Plein écran ;
  - les colonnes (44 px) se posent sur les marges décoratives, et la carte est un peu plus étroite (`ts=W/13.6`) ;
  - le menu du bas (feuille) a une croix ✕.
  - Résultat : 21,5 rangées visibles au-dessus du panneau du train au lieu de 15,4 (+40 %) sur un iPhone 13.
- **Panneau du train repliable** (Mehmet : oui, et « les boutons pour l'envoyer quelque part, c'est nul en vrai »). Les boutons « Aller à » sont retirés du panneau ; ils restent seulement pendant « Tracer ». Replié (par défaut, mémorisé) : nom + wagons, 97 px, 24,5 rangées visibles. Déplié (toucher le nom) : + état, nombre de wagons, trajet noté.
- **Conseils transparents** (demande de Mehmet : fond à 20 % d'opacité, car ils cachaient le dépôt). Texte gras avec un halo clair pour rester lisible.
- **On peut monter 6 rangées au-dessus du dépôt** (`minCam`), pour le voir sous les conseils. La vue « Dépôt » (début de partie, bouton Dépôt) le place juste sous les conseils (`depCam`). Le sol est peint aussi au-dessus du dépôt (rangées négatives).
- **Bouton Plein écran** : Fullscreen API, puis verrouillage en portrait si possible. Mehmet a un téléphone Android (il installait des APK). Dans l'appli Claude, le cadre de l'artifact peut refuser le plein écran : un message propose alors d'ouvrir le jeu dans Chrome. Pas vérifié sur un vrai téléphone.

## Prochaine étape (proposée à Mehmet, pas encore tranchée)
Mehmet joue la 1.2 et fait **une grande liste** d'idées ; on la traitera ensuite. Conseil donné : on la code par petits lots testés, pas tout d'un coup.
1. Il teste la 1.3 (la partie est-elle plus longue sans être pénible ? Doit-il automatiser maintenant ?).
2. **Les voies plus libres.** C'est son 1er reproche, et ça revient depuis 3 prototypes. Il teste la 1.2 **sans poser de voies**, car c'est « trop pénible actuellement ». Il doit d'abord dessiner sur une capture ce qu'il voulait faire. Contrainte : le réseau « monotone » (chaque pas change de ligne) garantit l'absence de blocage ; des formes libres = réécrire le cœur des trains. Garder le pilier « une seule grande ligne ».
3. **Remplacer « Répéter » par un tracé de trajet** : on touche les arrêts 1, 2, 3 sur la carte, on valide. Je le recommande : plus visible, et c'est la planification qui est amusante (comme Mini Metro).

4. **Zone de stockage** (demande de Mehmet, « à ajouter prochainement »). Pas encore précisé. À trancher avec lui :
   - quoi on y range : **tranché, une zone par marchandise.** Plus tard, une recherche donnera de plus grandes zones, avec des filtres ;
   - si ce stock compte pour payer les constructions, ou s'il faut le transporter.
   Piège : si les trains y déchargent tout seuls, elle avale tout et la forge n'a plus rien, comme les rails au dépôt en 1.1. Donc on y décharge sur ordre (toucher), et on y charge comme à un bâtiment.
   À savoir : le chantier sert déjà de stock pour le bois, le fer et le charbon (ils vont dans le stock commun).

5. **Une coche « Déchargement auto » par train** (demande de Mehmet). Raison : il veut emmener une marchandise au dépôt, et **une usine** la décharge en route (confirmé). À faire plus tard, avec le reste de la liste.
   - Piège : une coche qu'on oublie donne un train qui ne livre plus rien, et on croit à un bug.
   - À savoir : le chantier et le dépôt ont **le même stock** pour le bois, le fer et le charbon. Décharger ces marchandises au chantier, c'est déjà les mettre au dépôt.

6. **Alimenter les usines et les mines** (demande de Mehmet). Aujourd'hui, elles tournent sans arrêt tant qu'elles ont de la place ; il veut qu'elles aient besoin d'être alimentées. Il n'a pas encore dit avec quoi : charbon (vapeur), eau, nourriture des ouvriers ?
   - Coût caché : beaucoup plus d'allers-retours, lourds tant que le chargement se fait à la main. Tout l'équilibre testé par le bot est à refaire.
   - Piège : si la mine de charbon a besoin de charbon, une panne de charbon arrête tout. Proposition : sans alimentation, le bâtiment **tourne au ralenti** au lieu de s'arrêter, comme le tender (« charbon avec filet »).
   - À savoir : la forge consomme déjà du charbon (minerai + charbon → fer).

7. **Ramasser à la main au tout début, comme dans Factorio** (idée de Mehmet). C'est la vraie solution au piège du n°6 : si tout est en panne, on peut toujours ramasser à la main, donc la partie ne se bloque jamais. Ça pourrait aussi remplacer la « 1re scierie offerte ».
   - Forme : le train s'arrête à côté d'un gisement ou d'une forêt **sans bâtiment**. **Geste choisi par Mehmet : rester appuyé dessus** (comme le clic droit maintenu de Factorio). Le wagon se remplit tant que le doigt reste posé, **lentement** (bien moins vite qu'une mine), avec un anneau de progression au-dessus du doigt. Lever le doigt arrête.
   - À régler en le codant : bouger le doigt fait défiler la carte et annule le ramassage. Bloquer le menu d'appui long d'iPhone. Vitesse : environ 5 s d'appui pour un wagon, à tester.
   - À éviter : un toucher = 1 unité. Taper 50 fois sur un téléphone, c'est pénible. Mehmet trouve déjà les attentes trop longues.

8. **Rééquilibrer : trop de rails, trop vite** (constat de Mehmet, avec une capture). Deux causes :
   - **Le train garé fait tapis roulant.** Mehmet a collé mine de fer, mine de charbon, forge, scierie et atelier autour de la ligne. Garé au milieu, le train touche tout et fait tourner la chaîne sans rouler. La carte y aide : forêt, fer et charbon sont placés exprès près du départ.
   - **Les rails ne coûtent rien.** RPK = 2 rails par km, 1 fer → 2 rails, un gisement = 200 minerais = 400 rails, alors que les 100 km n'en demandent que 200. Un train de 6 wagons porte 60 rails = 30 km : la partie se finit en 4 voyages.
   - Proposition : (1) les chiffres d'abord, par exemple 5 rails par km et 1 fer + 1 bois → 1 rail, vérifiés au bot ; (2) écarter les gisements de départ de plus d'une longueur de train ; (3) ne pas interdire le regroupement (c'est une bonne idée de joueur), mais faire qu'il ne suffise plus.

9. **Charger par dizaine** (demande de Mehmet). Un toucher = 10 unités, puis on arrête. Aujourd'hui, l'ordre ne s'arrête que quand le wagon est plein. Or dans un bloc compact, l'usine voisine vide le wagon au fur et à mesure (le déchargement passe avant le chargement dans `xferStep`). Le wagon n'est donc jamais plein, et le chargement ne s'arrête jamais : c'est le moteur du « tapis roulant » du n°8.
   - Code prévu : compter les unités chargées par l'ordre (`w.lq` = 10, −1 à chaque chargement, l'ordre finit à 0).
   - Sauvegarde compatible : un vieil ordre sans `lq` compte comme 10.

10. **Traverser une rivière = une nouvelle mécanique** (idée de Mehmet). **Tranché pour l'instant : version simple, le pont demande une plus grande commande au chantier.** Les poutres et la charpenterie viendront plus tard. Aujourd'hui les 2 rivières (vers km 24-32 et km 58-68) sont un décor : le chantier pose un pont tout seul. On interdit seulement les aiguillages et les bâtiments sur l'eau.
    - Ma recommandation : **le pont est un grand chantier.** Arrivé à la rivière, le chantier s'arrête et demande une commande spéciale, par exemple des **poutres** faites dans un nouveau bâtiment (charpenterie : bois + fer → poutre). Une barre montre l'avancement du pont.
    - Pourquoi : un objectif clair et court, une raison de changer sa production, et les 2 rivières découpent la partie en 3 actes (avant, entre, après). Le 2ᵉ pont peut être un pont métallique, plus cher.
    - Autres pistes, moins bonnes sur téléphone : un bac (trop compliqué), un remblai de pierres (une ressource de plus), ou une simple recherche « Ponts » (ce n'est qu'une attente).
    - Coût : un bâtiment, une marchandise, la logique du chantier, un affichage, l'équilibre et le bot à revoir. Taille moyenne.

11. **Recherche payée en argent (ingénieurs), comme objectif intermédiaire**, à la façon des fioles de science de Factorio (idée de Mehmet). **Pour plus tard**, quand le cœur du jeu sera stable : c'est de la durée de vie, pas le cœur. Mon conseil : que la recherche consomme des marchandises **livrées en train** (ex. un bureau d'ingénieurs qui veut des rails et des poutres). Elle nourrit alors la boucle de transport, au lieu d'ouvrir une 2ᵉ économie. L'argent pourra venir encore après.

**Principe validé avec Mehmet : d'abord un cœur de jeu stable et simple, ensuite les couches qui allongent la durée de vie.** Tri proposé (à valider par lui) :
- Cœur, maintenant : rééquilibrer les rails (n°8), charger par dizaine (n°9), coche déchargement (n°5), poser une voie plus facilement (n°2), tracer le trajet (n°3), pont = plus grande commande (n°10, version simple).
- Durée de vie, plus tard : zone de stockage (n°4), alimentation (n°6), ramasser à la main (n°7, va avec le n°6), recherche avec argent et « fioles » (n°11), poutres et charpenterie (n°10, version complète).
(Numéros de ce fichier ; dans la conversation avec Mehmet, chaque numéro vaut 1 de moins.)

**Pilier validé par Mehmet (la boucle de Factorio)** : au début, faire quelque chose à la main prend du temps ; on trouve comment l'automatiser, et on accumule très vite ; puis de nouveaux besoins apparaissent, beaucoup plus gros, et il faut revoir toute sa production. Chaque version doit servir cette boucle.

**Feuille de route (Mehmet a dit « vas-y » pour la 1.4)**
Diagnostic : à la main, dans un bloc compact, un seul train fait tout. Automatiser, avoir plusieurs trains ou poser des voies ne sert à rien. Le cœur visé : faire suivre une logistique à un front qui s'éloigne.
- **1.4, « le train de chantier »** :
  - le chantier ne pose que si le train principal est à côté (il devient le train de travaux) ;
  - les petits trains automatiques approvisionnent le front ;
  - tracer le trajet (n°3) remplace « Répéter », puisque l'automatisation devient centrale ;
  - des gisements plus espacés, pour qu'un bloc compact ne tienne plus dans un seul arrêt.
  - Coût : gros (chantier, conseils, tuto, bot à refaire, équilibre). Risque : plus complexe.
  - Effet de bord : plusieurs trains sur une seule ligne = il faut des évitements, donc **poser une voie doit devenir facile** (son reproche n°1). Version minimale : un évitement standard posé en un toucher.
- **1.5** : zone de stockage au front (« gare de chantier » : les petits trains y déposent, le train de chantier y prend), et la coche « Déchargement auto ».
- **1.6** : le pont, version simple (grande commande à la rivière).
- **Plus tard** : alimentation et ramassage à la main, recherche avec « fioles », voies totalement libres.
- Option plus légère, si la 1.4 fait peur : seulement espacer les gisements et rendre le stock du dépôt aux wagons. Moins risqué, mais ne règle pas « automatiser ne sert à rien ».

## Prototype 2 : « les petites usines » (`index.html` à la racine ; avant le 19/12 : `grandeligne/prototype2.html`)
Artifact : https://claude.ai/artifact/T5qFLqsRjgHy8hAnRtq33W (slug d33a504d-67f2-4881-a9f7-7f0f3780c949).

**La vision de Mehmet, enfin claire** (après la 1.4 refusée et une tentative de convoyeurs arrêtée) :
- À la verticale, la grande ligne et le **train principal**, qui fait les allers-retours dépôt ↔ gares ↔ chantier.
- Sur les côtés, ses **petites usines** à lui : des **foreuses** posées sur le minerai (réparti par cases, comme dans Factorio), avec une **zone d'extraction visible** à la pose ; des **fabricateurs qu'il règle** sur une recette ; des **voies secondaires** qu'il trace librement, horizontales comprises.
- Les **petits trains sont les convoyeurs** : ils font circuler les matériaux d'un bâtiment à l'autre, puis jusqu'à une gare au bord de la grande ligne.
- Rien n'est donné directement au train : le but est de **ralentir le jeu**.
- Caméra : on reste en vertical. Un glissement à gauche ou à droite fait passer sur un côté, et la grande ligne reste visible au bord.
- Il ne veut ni convoyeurs, ni bâtiments qui se passent les marchandises tout seuls, ni usines toutes faites.

**Choix faits en le codant :**
- Carte de 33 colonnes, grande ligne en colonne 16. Trois vues (`VIEWS`) : gauche, ligne, droite. Glisser franchement à l'horizontale (ou les boutons Gauche / Droite) change de vue.
- Minerai par case (`S.ore[case]={k,a}`) : minerai de fer, charbon, forêt. Au départ, fer et charbon à gauche, forêts des deux côtés, fer à droite.
- Voies secondaires : `S.tk[case]` = masque des liaisons (1 haut, 2 droite, 4 bas, 8 gauche). On les trace au doigt, en 4 directions ; les croisements et embranchements se font tout seuls. 1 bois la case. Gomme pour retirer.
- **Les petits trains ne vont jamais sur la grande ligne**, et le train principal ne quitte jamais la grande ligne. Le passage se fait par la **gare** (2×2, collée à la grande ligne). Conséquence : chaque côté a son propre réseau, et le moteur du train principal reste simple (une seule colonne).
- Trains = file de cases. Chemin le plus court (parcours en largeur) depuis la tête ou la queue (le train repart dans les deux sens à l'arrêt), réservé d'un coup ; chaque case est libérée quand la queue la quitte. Pas encore d'esquive : deux trains face à face sur une voie unique restent bloqués.
- Bâtiments : foreuse (minerai/charbon sous une zone 4×4), scierie (forêt, la 1re offerte), fabricateur (recettes Fer = minerai + charbon ; Traverses = 2 bois ; Rails = 1 fer → 2 rails), gare (stock de tout, 40 par sorte). Tout est disponible dès le début, sans recherche (demande de Mehmet).
- Le chantier pose 1 km toutes les 3 s avec **2 rails + 2 traverses**. Les constructions se paient au **dépôt**, que le train principal remplit (il y décharge tout sauf rails et traverses).
- Un petit train charge ce que produisent ses arrêts (si un autre arrêt de sa tournée en veut) et décharge où on en veut. « Tracer » dès le début ; coche « Déch. auto / ✋ » par train.
- Le train principal ne décharge jamais tout seul dans une gare (il y vient pour charger). À la gare, chaque toucher charge d'abord une marchandise qu'il n'a pas encore.
- Interface reprise de la 1.4 : menus sur les côtés, panneau du train, conseils transparents, journal léger.

**Retour de Mehmet n°1** : « les voies secondaires, pas précises, pas pratiques, pas belles » ; « au lieu d'une gare, fais un quai ». Fait :
- **Tracé en L** : on pose le doigt sur la case de départ et on glisse ; la voie suit le sens du premier mouvement, puis tourne (`lPath`). Aperçu, prix ou raison du refus, et case d'arrivée encadrée pendant le glissé. Rien n'est construit avant de lever le doigt (`trackCommit`). La gomme suit le même tracé.
- **Rendu** (`drawTracks`) : traverses puis rails, comme la grande ligne ; virages arrondis (quart d'ellipse) quand une case a 2 liaisons perpendiculaires ; butoir rouge au bout d'une voie.
- **Quai** (remplace la gare) : 1 case de large, 3 de long, posé le long de la grande ligne (colonne 15 ou 17). Les petits trains déposent du côté extérieur, le train principal charge de l'autre. 6 bois.

**Retour de Mehmet n°2 : « un gros travail sur l'ergonomie, un système de navigation et de menus simple, qui peut accueillir les nouveautés ».** Fait :
- **Barre du haut** fine (`#topbar`) : bois, fer, charbon au dépôt, km, menu ☰. Le plein écran est passé dans le menu.
- **Barre d'outils en bas** (`#dock`), 3 boutons au pouce : Construire, Voies (entre directement dans le tracé), Trains.
- **Catalogue « Construire » par familles** (Extraction, Fabrication, Logistique), avec icône, prix et une phrase. Les cartes trop chères sont grisées. Pour ajouter un bâtiment plus tard : une entrée dans `BT` avec `cat`, et une icône dans `cardIcon`. Une nouvelle famille (Énergie…) apparaît d'elle-même.
- **Mini-carte verticale** sur le bord droit (`#minimap`, `drawMini`) : la ligne du dépôt au chantier, les bâtiments à gauche ou à droite, les trains, et le cadre de ce qu'on voit. Toucher ou glisser dessus = y aller. Elle s'arrête au-dessus du panneau du bas.
- **Onglets ‹ › sur les bords** pour changer de côté (le glissement marche toujours). Tuiles un peu plus grandes (`ts=W/12.4`) pour la précision.
- **Ramassage à la main** (Mehmet : « si je me loupe au début, sans bois, la partie est morte ») : rester appuyé sur une forêt ou un gisement libre. Un anneau se remplit au-dessus du doigt, et ça va **au dépôt** : forêt → bois (0,5 s), charbon → charbon (1 s), minerai → fer (1,6 s). Conseil quand le bois manque.
- Question de Mehmet en attente de sa réponse : laisser le train principal aller sur les voies secondaires ?
- **Contenu des bâtiments posé sur le bâtiment** (demande de Mehmet : la bulle créait des chevauchements). Petite étiquette au centre du bâtiment ; sur le quai, une icône et un nombre par case. Un « ! » rouge signale un problème (épuisée, manque, à régler). **Option dans le menu** : « Contenu des bâtiments : Affiché / Caché » (`OPT`, gardé sur le téléphone).
- **Inventaire séparé du dépôt, à cases comme Minecraft, avec l'artisanat dedans ; les bâtiments sont des objets qu'on fabrique puis qu'on pose** (demandes de Mehmet). Sa règle : « je dois pouvoir mettre ou enlever ce que je veux des bâtiments ; à la main, ce sera toujours plus lent qu'automatiser ».
  - Inventaire `S.inv` : 30 cases, piles de 50 (10 pour un bâtiment). Le haut de l'écran montre bois, fer, charbon de l'inventaire ; le bouton 🎒 ouvre l'inventaire.
  - Artisanat (`HCRAFT`, file `S.cq`, ingrédients pris au départ) : fer, traverses, rails, et les objets foreuse, scierie, fabricateur, quai, petit train. Plus lent qu'un fabricateur (fer 4 s à la main contre 2,5 s).
  - « Construire » pose un objet de l'inventaire. S'il n'y en a pas mais qu'on a les matériaux, la fabrication se lance toute seule. Le petit train aussi est un objet.
  - « Ouvrir » sur un bâtiment, un wagon ou le dépôt : son contenu en haut, l'inventaire en bas ; toucher une pile la fait passer de l'un à l'autre. Un fabricateur n'accepte que ses ingrédients ; foreuse et scierie ne prennent rien. **Le chantier n'est pas ouvrable** : seul le train principal le livre (sinon on court-circuite les trains et le besoin d'automatiser).
  - Dépôt (`S.stock`) : stock sans limite, rempli par le train principal (il y décharge tout) ; le train peut y recharger en touchant le dépôt. Ce qui ne rentre pas dans l'inventaire part au dépôt.
  - Les constructions, voies et wagons se paient avec **l'inventaire**. Le ramassage à la main remplit l'inventaire. Démonter un bâtiment le rend dans l'inventaire, avec son contenu.
  - Départ : 50 bois, 30 fer, 1 scierie dans l'inventaire. Sauvegarde v:2 (les anciennes parties ne se chargent plus).
- **Plus de barre d'outils en bas** (demande de Mehmet : tout se fabrique dans l'inventaire). **Toucher un objet de l'inventaire le pose** : un bâtiment → placement ; des rails → tracé de voie ; un petit train → pose sur une voie. Les **voies secondaires coûtent 1 rail par case** (fabriqué à la main) ; départ avec 20 rails. Les wagons s'achètent depuis le panneau du train (« + Wagon »). Les actions du train sont sur leur propre ligne. Le catalogue « Construire » et la feuille « Trains » ont été retirés du code le 19/12.
- **Barre de raccourcis en bas** (demande de Mehmet) : c'est la 1re rangée de l'inventaire (6 cases, `drawHot`). Un toucher pose l'objet (bâtiment, rails → voie, petit train) ; retoucher le même arrête la pose. **Glisser la barre vers le haut ouvre l'inventaire.**
- **Inventaire à 2 onglets** : Inventaire (par défaut) et Artisanat. Dans l'onglet Inventaire, toucher un objet ouvre un menu : **Placer, Diviser** (la moitié dans une case vide), **Déplacer** (puis toucher la case d'arrivée : échange ; c'est ainsi qu'on choisit sa barre de raccourcis), **Jeter**. Dans un coffre (« Ouvrir »), toucher une pile la déplace toujours d'un côté à l'autre.
- **Option Caméra (menu ☰)**, 3 modes (`OPT.free`) ; le mode « Côtés » simple a été retiré à la demande de Mehmet :
  - **Côtés +** (3, défaut) : les 3 vues calées ; sur un côté, on glisse librement vers l'extérieur (les vues fixes cachaient les colonnes 0–6 et 27–33) ; un glissé de plus de 1,2 case vers la ligne ramène au centre. Flèches ‹ › affichées.
  - **Un axe** (2) : chaque glissé bouge soit à l'horizontale, soit à la verticale, sans calage. **Libre** (1) : tous les sens. Flèches cachées dans ces deux modes.
  - **Zoom à deux doigts** (et Ctrl + molette) seulement en Un axe et Libre : `OPT.z` de 0,45 à 1,8, autour du milieu des doigts ; lien « zoom normal » dans le menu. Côtés + reste à l'échelle 1.
  - **Élan horizontal** (`velX`) : un lancer rapide fait filer la carte puis ralentir (même ralenti que la verticale) ; en Côtés +, l'élan reste sur le côté, ou ramène au centre s'il porte assez loin vers la ligne.
- **Panneaux** (inventaire, coffre…) : un glissé vers le bas de plus de 70 px les range, quand la liste est en haut (événements tactiles, car le navigateur annule les pointeurs en défilant).
- **Inventaire** : glisser à gauche → onglet suivant, à droite → onglet précédent, dans l'ordre de `INVTABS` (un nouvel onglet s'ajoute là). Une **barre d'onglets fine** en haut (Inventaire · Artisanat · Recherche, texte de 12,5 px souligné en rouille, environ 30 px, touchable ; demande de Mehmet : « clarifier les onglets sans prendre trop de place »). Pas de ✕ sur ce panneau : l'Artisanat se reconnaît à son fond plus foncé (`#sheet.craftbg`) ; on ferme en glissant vers le bas ou en touchant la carte. Le panneau Inventaire/Artisanat garde la hauteur juste de l'inventaire (mesurée à l'ouverture, environ 333 px au lieu de 439) pour les deux onglets ; ce qui dépasse se voit en glissant vers le haut. Cases un peu plus basses (5/4), plus de ligne d'en-tête, menu d'objet sur une seule ligne.
- **Inventaire, retours de Mehmet** : **appui demi-long (0,3 s) puis glisser** = déplacer un objet (fantôme sous le doigt, case d'arrivée en pointillés ; lâcher = échange, ou regroupe la même marchandise) ; un geste qui bouge avant 0,3 s reste un glissé d'onglet ou de panneau. **Recettes impossibles grisées** (`.crow.no`, mises à jour en continu). **Recettes en symboles** : icône + quantité de chaque ingrédient (`ingH`), puis la durée. **Pastille dans le coin de l'icône** : combien de fois on peut fabriquer la recette avec l'inventaire (`.cn`, minimum sur les ingrédients ; cachée à 0). **Croix ✕ rouge** au bout de la file d'artisanat (dès 2 en file) : annule ce qui n'a pas commencé et rend les ingrédients (`cancelCraft`, surplus au dépôt) ; la fabrication en cours continue.
- **Bug corrigé (signalé par Mehmet sur Chrome PC) : clic compté une case plus haut.** Cause : la barre du bas apparaît au lancement d'une partie, la zone de jeu rétrécit de 50 px sans événement « resize », l'image du canevas restait à l'ancienne taille et s'étirait. Corrigé par un `ResizeObserver` sur le canevas. Valait aussi sur téléphone.
- **Four (fonderie)** (idée de Mehmet : « le fabricateur niveau 1 assemble ; tout ce qui est fonderie se fait dans un four ») : nouveau bâtiment `four` (8 bois, 4 s à la main), recette unique Fer (minerai + charbon → fer, 2,5 s), réglée d'office à la pose. Le fabricateur n'a plus que Traverses et Rails (`BT.*.recs`, `isMach`). **Le fer ne se fabrique plus à la main**, et le ramassage à la main sur le minerai donne du minerai (1 s), plus du fer. Pas de blocage possible : le four ne coûte que du bois. Dessin : briques, cheminée qui fume et gueule qui rougeoie quand il chauffe. Plus tard : d'autres recettes de four (acier, briques).
- **Ramasser en balayant** (demande de Mehmet) : appui long (0,38 s) sur un bâtiment, puis glisser : chaque bâtiment survolé vide tout son contenu dans l'inventaire (une fois par geste ; ce qui ne rentre pas reste). **Limité à 10 objets par bâtiment ou wagon et par geste** (`SWEEPMAX`, choix de Mehmet : option 1, pour que la main reste plus lente qu'un train). Marche aussi sur les **wagons** (pas la locomotive ; `carAt`). Pas le dépôt ni le chantier. Message de bilan au lâcher, « +n » flottant sur chaque bâtiment ou wagon vidé. Un toucher court sélectionne toujours, un glissé rapide fait toujours défiler (`P.sweep`, `sweepAt`).
- **Icônes partout où on parle de recettes ou de contenu** (demande de Mehmet) : boutons de recette du fabricateur (`recH` : entrées → sorties), ligne « Fond / Assemble », « Contient », stock du dépôt, chantier, zone de foreuse, pastilles des wagons. Helpers `ingH`, `recH`, `listH`. Les messages (toasts) restent en mots.
- **Icône de l'inventaire** (Mehmet : « change l'icône ») : le 🎒 est remplacé par une **sacoche de selle** dessinée (`BAG`, SVG clair sur la pastille rouille). Les conseils disent « (dans l’Artisanat) » au lieu de « (🎒) ».
- **Contenu d'un bâtiment directement dans son panneau** (demande de Mehmet : « pas besoin de faire Ouvrir ») : toucher un bâtiment affiche son contenu en cases (`.bsl`, `data-act="bxs"`) ; toucher une case la ramasse dans l'inventaire. Plus de bouton « Ouvrir » sur les bâtiments (il reste sur les trains). **Inventaire ouvert avec un bâtiment sélectionné** : le panneau du bâtiment reste visible au-dessus de l'inventaire (`#selbar.oversheet`, `bottom` = hauteur du panneau) ; on y **glisse** un objet de l'inventaire (appui demi-long puis glisser, le panneau s'entoure de pointillés) pour le déposer (`boxPut`), ou on touche l'objet puis « Dedans ».
- **Petit train = motrice seule** (demande de Mehmet : « une rame motrice, et derrière on doit fabriquer des wagons ») : l'objet s'appelle « Motrice » (même recette, 12 fer + 8 bois), se pose sur **une seule case** de voie libre, sans wagon (`newTrain` : 0 wagon pour un petit train). On lui accroche des wagons fabriqués depuis l'inventaire. Conseil tant qu'une motrice n'a pas de wagon. Le train principal garde ses 2 wagons de départ.
- **Chantier à l'arrêt mieux expliqué** (Mehmet : « rien ne se construit » avec 20 rails et 0 traverse) : conseil prioritaire quand le chantier a l'un mais pas l'autre (quoi fabriquer, comment le charger dans le train principal), et un ⚠ devant ce qui manque sur l'étiquette du chantier.
- **Reprendre un wagon ou un train** (demande de Mehmet) : dans le panneau d'un train à l'arrêt, « − Wagon » décroche le dernier wagon et le range dans l'inventaire avec sa cargaison (`removeWagon`) ; « Ranger » (petits trains seulement) remet la motrice, ses wagons et leur cargaison dans l'inventaire (`removeTrain`). Le surplus va au dépôt. Le train principal ne se range pas.
- **Économie et recherche, 1re version** (Mehmet : « il faut que ça coûte des ressources pour faire les dollars, et une montée exponentielle des coûts pour que je me dise : il faut que je produise plus, je dois automatiser ») :
  - **Fort Clark** (`type:'ville'`, fixe, 2×3, colonne 17, vers la rangée 5 ; ajoutée aux vieilles parties par `addVille`) : un **contrat** à la fois (`S.ct`) : article qui tourne (`CITEMS` : bois, traverses, fer, rails, charbon…), quantité `10×1,35^n`, paiement = quantité × prix (`PRICE`) × (1 + 5 %·n). Le train principal ou un petit train y décharge l'article demandé (`accepts`/`put` → `deliverVille`). Dessin : 3 maisons, panneau, barre de progression du contrat sous la ville.
  - **Dollars** `S.money`, pastille dorée en haut (la pastille charbon est cachée ; le fer aussi sur les écrans de moins de 370 px).
  - **Onglet Recherche** (3e onglet de l'inventaire, fond `.rechbg`) : 4 recherches à niveaux (`RS`), une à la fois (`S.rs.cur`), coût `base×2,2^niveau`, durée `10 s×(niveau+1)` : foreuses rapides (+25 %), machines rapides (+25 %), grands wagons (+5 places, `WCAP`), équipe de pose (−20 % de temps, `LAY`). `applyRS` au chargement et à chaque fin de recherche.
  - **Le chantier demande de plus en plus** : `RPK = rpkAt(km)` = 2×1,2^(km/10) arrondi au-dessus (2 au départ, 5 au km 50, 13 au km 100) ; environ 570 de chaque pour finir.
  - **Matières plus lentes à la main** : traverses 8 s (fabricateur 2 s), rails 10 s (fabricateur 2,5 s).
  - Plan suivant (validé dans l'idée par Mehmet : « l'important ce n'est pas où l'on va, c'est ce qu'on rencontre en chemin ») : des **zones** avec chacune une ville et ses contrats, un obstacle (rivière → pont, désert → eau, canyon → viaduc, montagne → tunnel), une nouveauté et un danger. On fait la zone 1 complète d'abord (tranche verticale) : la rivière vers le km 25 et le pont en poutres d'acier viennent ensuite.
- **Journal de Mehmet (18:30, km 6, 20 $)** : 15 min d'installation à la main avant la 1re tournée automatique ; le chantier n'a avancé qu'avec son stock de départ (12 rails, 12 traverses = 6 km) ; au quai, le train principal chargeait du charbon au lieu des rails (« Plus de wagon libre » ×5) → **corrigé** : le train principal charge d'abord rails, traverses, puis l'article du contrat (`loadHere`) ; il a tenté 5 recherches avec 20 $ (« Il manque 10 $… 40 $ ») ; il ramasse beaucoup en balayant les bâtiments (5 fois, jusqu'à 71 objets d'un coup), ce qui court-circuite les petits trains. À trancher : argent du début, balayage à limiter ?
- **Quai réglable et limité** (Mehmet : « sur le quai j'aurais aimé mettre que les rails, mais il mettait tout ; et le quai n'a pas de limite ») : 60 places **au total** (`GCAP`, avant 40 par article), et un réglage « Accepte : » dans son panneau (icônes à toucher, `b.flt`, null = tout). Les petits trains ne déposent et ne chargent pour le quai que ce qu'il accepte (`accepts` → `routeWants`).
- **Tournée du train principal** (Mehmet : « on ne peut pas automatiser le train principal ») : il a maintenant « Tracer / Conduire » comme les petits trains ; ses arrêts sont limités à la grande ligne (dépôt, quais, Fort Clark, chantier). En tournée, il charge aux quais et au dépôt ce que veulent le chantier ou la ville de sa tournée (`mainWants`), un wagon vide allant d'abord à une marchandise qu'il ne porte pas encore (rails ET traverses), et il ne décharge jamais au dépôt. Testé : quai (40 rails, 20 traverses) ↔ chantier = 7 km en 32 s sans toucher.
- **Règles de chargement et de quai** (demandes de Mehmet) :
  - ~~En tournée, un wagon au plus par arrêt~~ : **retiré** à la demande de Mehmet (« le principe d'un train, c'est de charger et décharger ailleurs ») ; un train en tournée remplit tant qu'il peut. C'est au joueur de gérer, et les **wagons dédiés** (plus tard : wagons filtrants, un objet de rang supérieur) sont la solution pour ne pas trop charger d'une marchandise.
  - **Wagons dédiés** (recherche, 80 $, un seul niveau) : en tournée, toucher un wagon fait tourner la marchandise qui lui est réservée (`w.ded`, liseré rouille et petite icône) ; il ne charge plus que celle-là.
  - **Un quai accepte 2 marchandises au départ** (réglage par défaut : rails et traverses) ; recherche « Quais polyvalents » (+1 par niveau, 45 $) ; « Grands quais » (+30 places par niveau, 35 $, `quaiCap`).
- **Principe validé par Mehmet pour la suite : les améliorations sont du matériel, pas des bonus.** À terme, une recherche **débloque une recette** d'un nouvel objet de rang supérieur (quai 2, wagon filtrant, motrice 2, foreuse 2…), plus cher, souvent fabriqué à partir de l'ancien + d'autres pièces (électronique, acier…). Le joueur doit **remplacer** son ancien matériel par le nouveau : c'est ce qui garde le besoin d'améliorer sa production. Rangs repérés par un **code couleur** (comme Factorio : gris, jaune, rouge, bleu). **Pour l'instant** (début du jeu, simple) : on garde les recherches automatiques actuelles (bonus de zone). À prévoir au moment de faire les rangs : action « remplacer » (poser le nouveau sur l'ancien rend l'ancien à l'inventaire), place dans l'inventaire, icônes avec liseré de couleur.
- **Acier et Four 2 (1er objet de rang 2, jaune)** : recherche « Acier » (60 $, un niveau) ; elle débloque la recette Artisanat du **Four 2** (1 four + 12 fer + 6 charbon, 10 s ; `HCRAFT.four2.need`), cadenas affiché sinon. Le Four 2 fond 1,5× plus vite (`BT.four2.spd`) et a 2 recettes : Fer, ou **Acier** (2 fer + 1 charbon → 1 acier, 4 s). Nouvel article `acier` (prix 16 $). Rang : `TIER={four2:2}` → liseré jaune sur la case et la recette ; bande jaune sur le bâtiment. L'acier servira aux poutres du pont (étape suivante).
- **Partie du joueur automatique (`p1/bot2.js`, 13 min de jeu)** : usine complète + petit train 3 wagons sur 7 arrêts + train principal quai ↔ chantier. Les rails arrivent (chantier plein à 60), mais **bloqué au km 5 faute de traverses** : les wagons du petit train sont accaparés par le minerai et le fer, le bois de la scierie n'a jamais de place. Avec 1 seul wagon, blocage total dès la minute 3 (minerai dans le wagon, four plein de minerai sans charbon). Le charbon de départ était derrière le chantier. Corrections choisies par Mehmet (A et C) :
  - **A. Conseil « train à court de place »** (prioritaire sur celui du chantier) : un train en tournée dont un arrêt déborde d'une marchandise voulue plus loin, sans wagon libre pour elle → « Le petit train 1 n'a plus de place pour du bois alors que la scierie déborde. Ajoute-lui un wagon, fais un 2ᵉ train pour cette chaîne, ou réserve un wagon ».
  - **C. Petit gisement de charbon toujours atteignable** (colonnes 10-12, rangées 3-4, 60 par case) dans les nouvelles parties.
  - Gardé de côté (B) : remplir les wagons vides d'abord avec une marchandise que le train ne porte pas.
- **Rivière et pont (fin de la zone 1)** : rivière au km 25 (rangées `RIV0`=37 à 39, sans gisement, ni bâtiment ni voie dessus). Le chantier s'y arrête (`atRiver`) jusqu'à recevoir **30 poutres** (`BRIDGE`), livrées par le train principal (le chantier accepte les poutres à partir de 6 km avant). Nouvel article **poutre** (2 acier + 2 bois, 5 s au fabricateur, prix 40 $), recette débloquée par la recherche **Charpente** (90 $, qui demande d'abord « Acier » : `RS.*.need`). Dessin : rivière bleue animée, pont en bois une fois construit. Conseil prioritaire et étiquette « ⚠ Pont : x/30 poutres ». Remarque : un quai n'accepte que 2 marchandises au départ, donc livrer aussi des poutres demande un 2ᵉ quai ou « Quais polyvalents ».
- **Alimentation en charbon (phase « burner » de Factorio)** : foreuses, scieries, fours et fabricateurs ont un **foyer** (`b.fuel`, 10 au plus) ; 1 charbon pour 24 s de travail (`BURN` ; Factorio : 27 s pour la foreuse) ; **sans charbon, tout s'arrête** (demande de Mehmet : « que rien ne fonctionne sans alimentation » ; avant : 30 %). État `st2='feu'` : machine figée, bulle charbon sur la carte, « Plus de charbon. » dans le panneau. Une foreuse posée sur du charbon s'alimente elle-même **une fois allumée** (`selfFuel`) : le premier charbon se met à la main. « Remplir » met le foyer à 10 (3 d'abord, puis la recette, puis le reste). Les grues et la pompe à vent n'ont pas besoin de charbon. Le guide a 3 étapes de plus (charger la foreuse à minerai, allumer celle à charbon, recharger à la fin). Test : `feu.js`. **Correctif (Mehmet : « le train ne distribue pas de charbon aux mines »)** : les trains ne remplissent un foyer que jusqu'à 3 (`FUELAUTO`), pour que le charbon se répartisse entre tous les bâtiments de la tournée (avant, la scierie en prenait 9 et les foreuses suivantes rien) ; un four met d'abord 2 charbons dans son foyer avant d'en mettre dans sa recette (avant, il tournait toujours à 30 %). Si les foreuses restent vides, c'est qu'il n'y a pas assez de charbon produit : poser une 2ᵉ foreuse à charbon. Les trains livrent le charbon dans les foyers comme n'importe quelle marchandise (`accepts`/`put`), à la main avec « Dedans ». Jauge jaune à gauche du bâtiment (grise si vide), ligne « Foyer : x/10 » dans le panneau. Effet constaté au joueur automatique : km 12 à 5 min au lieu d'un blocage au km 5.
- **Les dollars restent, pour le lore western** (Mehmet). Autres usages possibles plus tard, à décider : acheter à la ville (wagons, machines, matières rares), payer des ouvriers, des terrains ou un droit de passage, une rançon ou des gardes contre les bandits (l'argent transporté attire les bandits).
- **Validé par Mehmet (20/12) : on garde ce système** — les dollars (contrats des villes) **lancent** une recherche, les bureaux d'études la **font avancer** en consommant des plans de couleur.
- **Recherche par plans (comme les fioles de Factorio)** : lancer une recherche coûte des dollars (`base×0,5×2^niveau`), puis elle avance quand un **bureau d'études** (objet `bureau`, 12 bois + 6 fer) reçoit des **plans** : chaque « unité » consomme 1 plan de chaque couleur demandée (2 s) ; `rsUnits` = 10×1,8^niveau. Plusieurs bureaux vont plus vite. **Engrenage** (2 fer), **plan rouge** (engrenage + bois ; aussi à la main, 8 s), **plan vert** (rails + engrenage ; débloqué par la recherche **Mécanique**). Acier, Charpente et Wagons dédiés demandent rouge + vert et passent après Mécanique. Conseil si une recherche tourne sans bureau.
- **Onglet Production** (4ᵉ onglet de l'inventaire, comme l'écran de production de Factorio) : par marchandise, produit (vert) et consommé (rouge) par minute sur la dernière minute (`stat`, `tickStat`, `perMin`, tranches de 10 s) ; le nombre passe en rouge quand on consomme plus qu'on ne produit. Consommé = machines, chantier, Fort Clark, bureaux d'études (pas encore le charbon brûlé dans les foyers).
- **Rang 2 (jaune) : Foreuse 2 et Fabricateur 2** : Foreuse 2 = foreuse + 6 engrenages + 8 fer (recherche « Foreuse 2 », après Mécanique), extrait 2× plus vite (`BT.*.spd`) ; Fabricateur 2 = fabricateur + 6 engrenages + 4 acier (recherche « Fabricateur 2 », après Acier), 1,6× plus vite. Icônes et bâtiments avec bande jaune. **Contrats plus variés** : engrenages, acier et poutres entrent dans la rotation de Fort Clark.
- **Partie « comme un humain » du joueur automatique (`p1/bot3.js`, 27 min de jeu)** : usine complète, petit train 4 wagons, train principal quai → chantier → Fort Clark. **Km 25 (rivière) en 11 min**, puis arrêt au pont. Avant correction : **0 $ toute la partie** (1er contrat = bois, que le train principal ne prend jamais au quai) → contrats réordonnés (`CITEMS` commence par rails, traverses, rails) : **193 $ à 7 min**, puis l'argent s'arrête au contrat de bois. Le gisement de charbon de l'usine s'épuise vite (foreuse charbon souvent vide). Sans recherche (bureau, plans), le pont est impossible : il faut Mécanique → Acier → Charpente (environ 85 $, ~30 plans rouges, ~20 verts) puis 30 poutres = 60 acier = 120 fer.
- **Tailles (Mehmet : peu de place en largeur, bâtiments trop larges)** : rang 1 sur **une case** (foreuse, scierie, four ; zone d'extraction 3×3) ; fabricateur, bureau et rang 2 (Foreuse 2 zone 4×4, Four 2, Fabricateur 2) sur 2×2. Bâtiments dessinés plus minces (largeur 1,56 au lieu de 1,76 case). Une case = même dessin à demi-taille (`drawBuilding`), étiquette de contenu sous le bâtiment. Effet au joueur automatique : zone plus petite → la foreuse de charbon s'épuise vers 9 min → arrêt au km 21 faute de fer (il faut aller chercher d'autres gisements, ou passer en Foreuse 2).
- **Début de partie plus clair** (Mehmet : « retravailler la clarté, surtout au début ») : les longs conseils du tutoriel sont remplacés par une **carte d'objectif** courte (icône + phrase + « n/15 », fond sombre) ; toucher la carte montre ou cache le détail (`OPT.hdet`). 15 étapes (`OBJ`) : côté, foreuse minerai, foreuse charbon, four, fabricateur Rails, quai, voie, motrice, wagon, tournée du petit train, tournée du train principal, traverses, contrat de Fort Clark, recherche, pont. **Repère sur la carte** (`drawObjMark`) : anneau doré qui pulse sur la cible (gisement le plus proche, fabricateur à régler, emplacement du quai, ville), ou flèche au bord si elle est hors de l'écran. Les alertes (train sans place, chantier, rivière, recherche sans bureau, bois) restent prioritaires, avec un ⚠. **Kit de départ** : 2 foreuses et 1 four en plus dans l'inventaire.
- **Voies de mine (les « tapis ») et grues (les « bras »)** — changement de cap validé par Mehmet le 22/12 (« les grues sont une très bonne idée, les wagonnets oui » ; les trains n'étaient « pas aussi souples que les tapis »). Il avait refusé les convoyeurs au début : ce n'est plus d'actualité. Partage des rôles : **voies de mine dans une usine, trains entre les usines et vers le chantier**. Code dans `p2-mine.js`.
  - **Voie de mine** (objet `mine`, 1 bois + 1 fer → 4) : `S.mk[case]={d,L}`, sens 0 haut / 1 droite / 2 bas / 3 gauche, 3 wagonnets par case au plus, 1,2 case/s. Se trace au doigt dans le sens du mouvement (en L, comme les voies) ; toucher une case en mode pose la tourne ; gomme (les wagonnets reviennent dans l'inventaire). Jonctions à tour de rôle. Ne croise ni voie ferrée ni bâtiment (pas encore de tunnel ni de passage à niveau).
  - **Foreuses et scieries versent seules** sur une voie de mine collée à elles. Tout le reste passe par une grue. Une foreuse à charbon garde d'abord 1 charbon pour son foyer.
  - **Grue** (objet `grue`, 2 bois + 2 fer, type de bâtiment d'une case, sans foyer) : prend derrière, dépose devant (flèche jaune), environ 50 objets/min. Voie ↔ bâtiment, bâtiment ↔ bâtiment, voie ↔ voie. Sens deviné à la pose (`grueDir`), retoucher pour tourner. Réglage « Ne prend que » = un article (`b.flt`). Ne gave pas une machine : 2 fabrications d'avance (`gWants`). Marche avec quai, bureau d'études et Fort Clark ; pas avec le dépôt, le chantier ni les wagons.
  - Kit de départ : 2 foreuses, 1 four, 24 voies de mine, 4 grues dans la barre du bas, dont **2 cases restent libres** pour ce qu'on fabrique ; en dessous : 1 scierie, 20 rails, 50 bois, 30 fer. `invAdd` range les matières à partir de la 2ᵉ rangée et les objets à poser dans la barre. Objectifs réordonnés (17) : voie de mine et grue juste après le four ; la voie ferrée et le petit train viennent après le contrat, pour les gisements éloignés.
  - Balayage (appui long) : ramasse aussi sur les voies de mine. Alertes limitées à 2 lignes (toucher = tout lire).
  - Tests : `mine1.js` (usine complète sans petit train), `mine2.js` (gestes), `mine3.js` (boucle, jonction, charge : 0,09 ms par pas avec 1182 wagonnets).
  - Pistes : tunnel sous une voie, caisse de stockage, grue qui charge un wagon, rangs 2 (voie rapide, grue rapide).
- **Cases carrées et plus petites** (demande de Mehmet, 22/12) : `K=1`, 15 cases dans la largeur de l'écran (`TILES`, avant 12,4 et des cases plus larges que hautes) ; vues latérales à ±5 colonnes.
- **Tas par terre** (demande de Mehmet) : une foreuse ou une scierie sans voie de mine à côté dépose en **tas** sur une case libre voisine (`PILE`, `tickPiles`, `drawPiles`). Le tas est le contenu du bâtiment (`b.buf`, 20 au plus, compteur rouge si plein) : une grue, un train ou le doigt y prennent la même chose. **Toucher un tas en ramasse 10.** Bouton « Tas ↻ » dans le panneau pour changer de côté (`b.oz`). S'il y a une **voie de mine collée**, les wagonnets prennent directement ; tracer une voie sur un tas le vide dedans. Construire sur la case du tas le déplace.
- **Voies de mine à deux rangs, tunnels, répartiteur, bords de carte, zoom partout, nouveaux dessins** (demandes de Mehmet, 22/12)
  - **Deux rangs** : chaque wagonnet a `l` = -1 (gauche) ou 1 (droite). Rangs indépendants. Une foreuse remplit le rang le plus proche, une grue dépose sur le plus loin, une voie qui arrive de côté ne remplit que le rang de ce côté (`laneTo`, `mLane`, `gLane`).
  - **Tunnel** (objet `tunnel`, 4 voies + 3 fer → 2) : `u:1` entrée, `u:2` sortie, `g` cases cachées (`TUNMAX`=4). Passe sous tout. **Pose automatique** : un tracé de voie de mine qui franchit un obstacle tout droit pose le tunnel (`minePlan`). Toucher = inverser.
  - **Répartiteur** (objet `repart`, 2 voies + 1 engrenage) : `sp:1`, une case, partage devant / gauche / droite à tour de rôle par rang (`spGives`, `spPick`).
  - **Carte de 45 colonnes** : `XMIN=-6` à `COLS-1=38`, `MC` reste 16. Gros gisements sur les bords (`addWide`, ajoutés une fois aux anciennes parties, drapeau `S.wide`).
  - **Caméra** : zoom à deux doigts dans les trois modes, double toucher = zoom normal.
  - **Dessins** (`p2-art.js`) : images gardées en mémoire (`spr`), sol et gisements par carrés de 8×8 cases (`drawGround`). Mesuré avec 756 wagonnets, processeur ralenti 4 fois : calcul par image 21 → 9 ms.
  - Tests : `tunnel.js`, `rangs.js`, `perf.js` (avant/après).
- **Deux grilles** (demande de Mehmet, 22/12 : « divise les cases par deux, double la taille des bâtiments, gisements divisés par deux »). **Remplace les tailles écrites plus haut.**
  - **Grille du rail** (15 cases dans la largeur) : trains, `S.tk`, grande ligne, km, caméra, `b.x/b.y/b.w/b.h` (multiples de 0,5). **Grille fine** (30 cases) : clés de `S.ore`, `S.mk`, `BLD`, `PILE` = position × 2. Passerelles : `fkey`, `railOf`, `fineOf`, `tkAt`, `fr(b)`.
  - En cases fines : foreuse, scierie, four 2×2 ; fabricateur 1 et 2 : 3×3 depuis le 23/12 (ceux déjà posés gardent 4×4, `b.w` est enregistré) ; bureau, foreuse 2, four 2 : 4×4 ; quai 2×6 ; voie ferrée 2 de large ; voie de mine, grue, tunnel, répartiteur 1×1 ; tas 2×2. Zone d'extraction = 1 case fine autour.
  - Dessin en grille fine : toujours dans `inFine(...)`. `MGAP`=.5 (2 wagonnets par rang et par case), `MSPD`=2,2 cases/s.
  - Gisements : `fineOre` réduit chaque gisement autour de son centre (mêmes quantités). Anciennes parties (`toFine`) : gisements gardés en grand, voies de mine et grues rendues dans l'inventaire.
  - Pose au doigt : **loupe** (`drawLoupe`) pour voie de mine, tunnel, grue, répartiteur (`FINEP`), posés au lâcher ; un bâtiment en attente **se glisse** (`ghostAt`, `ptr.gh`). Toucher tolérant pour les grues (`hitB`) et la cueillette (`oreNear`).
  - Kit : 40 voies de mine, 5 grues ; 1 bois + 1 fer → 8 voies. Sens deviné d'une grue : une voie que rien n'alimente est une sortie (`mFed`).
  - Tests : `fine2.js` (usine, gestes, ancienne partie), `bot5.js` (usine + petit train de bois : km 24 en 12 min).
- **Entrepôt, rang jaune, débits** (22/12, liberté donnée par Mehmet : « garder l'idée du Factorio sur mobile avec des trains »)
  - **Entrepôt** (`entrepot`, 2×2 fin, 200 places, filtre `b.flt` = une seule marchandise) : lien voies de mine ↔ petits trains. Rôle pour les trains deviné à ses grues (`entRole` : `donne`, `recoit`, `deux`), forçable (`b.io`). Les trains passent par `tAcc` / `tOuts`, pas directement par `accepts` / `outsOf`.
  - **Rang jaune** (recherche `jaune`) : `mine2` = voie avec `m.t=2` (×2), `grue2` = grue avec `b.t2=1` (×2) ; le type posé reste `mine` / `grue` (`placing.t=2`). Se pose par-dessus l'ancien, qui est rendu. Tunnels et répartiteurs vont à la vitesse jaune dès la recherche.
  - **Grue aimantée** : `snapGrue(tx,ty)` cale sur la case voisine utile (score `grueBest` ≥ 3), seulement si la case visée ne relie rien.
  - **Débits** : `bRate(b)` (dernière minute, `b.rh`) et `bMax(b)`, affichés dans le panneau avec ce qui bloque. Attention : `b.h` est la HAUTEUR du bâtiment.
- **Clarté** (demande de Mehmet, 22/12) : un seul message à la fois ; pastilles de trains (`.tchip`, point vert = roule, orange = attend) ; alertes et objectifs dans la même carte (1re phrase = titre, le reste au toucher : écrire `hintText` dans ce sens) ; consignes de pose en une phrase ; Artisanat par familles (`CFAM` : y ajouter toute nouvelle recette) ; bouton Ranger (`sortInv`) ; sur la carte, un nombre au coin des machines et une bulle avec la marchandise qui manque.
- **Zone 2 : le désert de Red Mesa** (22/12, « fais la nouvelle zone après le pont ») : km 28 à 50, entre la rivière et le canyon.
  - **Obstacles** : liste `OBST` (`y`, `h`, drapeau `f` dans S, `need`). Rivière km 25 → pont (30 poutres, `S.bridged`) ; canyon km 50 → viaduc (40 poutres + 40 câbles, `S.via`). `isRiver(y)` = n'importe quel obstacle. Pour en ajouter un : une ligne dans `OBST`, un dessin, un `hintText`.
  - **Eau** : `RPK.eau` = 2 par km dans le désert. La **pompe à vent** (`pompe`, sans charbon) se pose au bord de la rivière : `oreAt(k)` rend la rivière « gisement » sans fin (`WATER`).
  - **Cuivre** : minerai `cuivrem` (seulement dans le désert, les forêts y deviennent du cuivre, 1 sur 5 reste) → `cuivre` (four, recette visible après le pont, `z2:1`) → `cable` (recherche `cablage`). Un four neuf est réglé sur le fer.
  - **Red Mesa** : 2e ville, contrats `S.ct2` (`ctOf(b)`, `CITEMS2`), mieux payés.
  - **Train principal entre zones** : un quai vidé par une grue (et que rien ne remplit) est un quai d'arrivée (`qIn`) : le train principal y décharge. `mainWants` compte ce qui est déjà à bord (pas de wagon coincé), `mainRank` charge d'abord ce qui manque le plus au chantier.
  - `addZone2(s)` (drapeau `S.z2`) convertit aussi les anciennes parties, sans toucher à ce qui est posé. Test : `zone2.js`.
- **Démarrage en douceur** (22/12, « un démarrage en douceur avec un tutoriel, mais on commence sans rien ») : « Commencer » = poches vides + guide ; « Départ rapide » = l'ancien kit. `fresh(seed,tuto)`, état `S.tu={i,done,end}`.
  - `TUT` : 12 étapes, chacune `{ok, go}`. `go()` rend ce qu'il faut faire **maintenant** selon la situation (`tGather`, `tIron`, `tMake`, `tPlace`, `tLine`) : le joueur peut faire autrement ou perdre un objet, le guide s'adapte. `tip` = bouton qui clignote, `at` + `g` = doigt animé sur la carte.
  - Pendant le guide : 2 onglets seulement (`invTabs`), Artisanat réduit (`TUTR`), aucune alerte ; puis 3 min de calme. Menu → « Passer le guide ». Recommencer demande confirmation (`askNew`).
  - Minerai et charbon ont chacun **leur voie et leur grue** : sur une voie partagée, le minerai peut boucher l'arrivée du charbon.
  - Bouton **« Remplir »** (`fillB`) dans le panneau des machines.
- **Voie de mine : quatre gestes** (demandes de Mehmet, 22/12) :
  - toucher = poser une case ; toucher une voie = la tourner (`mineTap`, `mineAuto` pour le sens) ;
  - **glisser = poser tout le long du doigt** (`layMove`) : petit écart de côté ignoré (pas de zigzag), revenir en arrière reprend les cases, contourne un obstacle si un coude suffit ;
  - **appui long puis glisser = gomme** (`eraseMove`) : seulement voies de mine, tunnels, répartiteurs ;
  - **appui long puis lâcher = départ marqué** (`placing.from`), puis toucher l'arrivée trace d'un coup (`linePoint`, tunnels automatiques compris). Une machine peut servir de bout.
  - Déplacer la carte pendant la pose : deux doigts, ou glisser sur la grande ligne, ou glisser quand un départ est marqué.
- **Voie ferrée et tunnel : deux touchers**, départ puis arrivée (`linePoint`, `linePath`, `lineEnds`) ; rester appuyé = loupe.
- **Inventaire : toucher un objet posable = le poser** (demande de Mehmet), sans menu. Appui long sans bouger = menu (Placer, Diviser, Déplacer, Jeter). Exception : une machine ouverte qui accepte l'objet (rails dans un quai) garde le menu avec « Dedans ». Test : `ivpose.js`.
- **File de fabrication** (`#cqg`) : barre fixe en bas de l'Artisanat, toujours là même vide, pour que lancer une fabrication **ne décale jamais** les cases (demande de Mehmet).
- **Démonter** (« une option plus simple ») : bouton en bas de l'écran → mode `demo`, on touche ce qu'on veut reprendre (`demoAt`) ; voies : « Ligne entière » jusqu'au croisement (`mineLine`, `railLine`) ou « Une case ». **Annuler** (`snap` / `undo`) : photo de toute la partie avant chaque pose de voie ou démontage, valable 30 s ; revenir remet aussi le temps en arrière.
- Tests : `tuto.js graine` (robot débutant, ne fait que ce que le guide montre, 3 min), `guide.js`, `poser.js`. Les anciens tests partent de `[data-act=newk]` (départ rapide).
- **Moins de boutons, moins de texte** (demande de Mehmet, 22/12 : « le moins de boutons possible », « tout ce que tu peux expliquer avec une icône et sans texte, tu enlèves le texte ») : règle pour toute la suite. Jeu d'icônes `UI`, bouton `ib(icône, nom, attributs, classe)` ; le nom est dans `aria-label` et se lit à l'**appui long** (`data-lp="tip"`). Les phrases d'aide d'un outil ne s'affichent que les 3 premières fois (`tipT`, `OPT.seen`). Onglets, train, grue, démonter, annuler, fini : icônes. Un seul bandeau quand la barre du bas a son ✓ (`#banner.dup`).
- **Sens de sortie** (demande de Mehmet) : foreuses, scieries, pompes, fours et fabricateurs (`hasDir`) déposent du côté de leur **flèche** (`b.dir`, 0 haut, 1 droite, 2 bas, 3 gauche ; `drawOut`). `outState` dit ce qu'il y a devant (`b.os`) : voie de mine (dépose dessus), place libre (tas, `pileAt`), bâtiment qui en veut (il est nourri directement), grue, rail, ou `bouché` → la machine **s'arrête** (`b.st2='bouché'`, flèche rouge). Exception : une grue ou un train qui la vide lui suffit.
  - Tant que le joueur ne l'a pas tournée (`b.da`), elle se tourne seule (`autoDir`) vers une voie qu'on lui colle, sinon vers une place libre ; une machine évite la voie qui la nourrit. Tirer une voie depuis elle lui donne ce sens. Les anciennes parties reçoivent leur sens ainsi (l'ancien `b.oz` est repris).
  - **Tourner** : retoucher la machine choisie (ou une grue), ou ↻ dans le panneau (`turnB`).
- **Poser un bâtiment = un toucher** (`placeB`) : plus de ✓. L'aimant (`MAGN` dans `ghostAt`) prend la bonne place la plus proche. Appui long : on ajuste avec la loupe, on lâche pour poser. Si c'est impossible, il reste en rouge avec la raison.
- **Cases des machines** (demande de Mehmet) : `bSlots`/`slotsH`/`updSlots` : feu (charbon : celui du feu et de la recette ensemble), entrées, sortie. Une case sans rien est **vraiment vide** (ni icône pâle ni 0). Rouge = ce qui manque. Toucher feu ou entrée remplit tout depuis le sac (`fillTap`), toucher la sortie prend, appui long reprend. Remplace le bouton « Remplir ».
- **Artisanat : un carré par objet** ; appui long (ou toucher si on ne peut pas) = la recette (`showRec`, `#rcard`). Les recettes d'un fabricateur sont aussi des carrés.
- **Sons et effets** : `snd` (build, lay, turn, put, drop, craft, no…) ; poser ou ramasser à la suite fait monter la mélodie (`step1`). Rebond et poussière à la pose (`popB`, `puff`), objets qui volent (`flyTo`), tas et cases qui rebondissent. Menu → Son avec / sans (`OPT.mute`). Réglage « réduire les animations » du téléphone respecté (`calm`).
- **Glisser depuis la barre du bas vers le haut** (demande de Mehmet) : côté gauche = Inventaire, côté droit = Artisanat (deux petites icônes le rappellent).
- **Effacer = une gomme** (demande de Mehmet) : mode `demo`, icône gomme. **Glisser** efface tout ce qui passe sous le doigt (`gomAt`/`gomMove` : voies de mine, rails, grues, machines ; pas les trains), **toucher** en retire un seul, **appui long** retire toute la ligne. Tout revient dans le sac ; un coup de gomme s'annule d'un bloc. Se déplacer : deux doigts. Remplace le choix « Ligne entière / Une case ».
- **Pendant l'absence : rien, comme Factorio** (choix de Mehmet, 23/12) : le jeu s'arrête quand on part et reprend au même endroit. Une version « l'usine rejoue 10 min en accéléré » a été essayée puis retirée (commit e0e55fb).
  - **Idée mise de côté, à ne pas coder sans son accord : le train de nuit.** Quand on quitte, un train part livrer au loin ce que l'usine a mis au dépôt ; au retour, il siffle et rentre en gare avec l'argent. Rien à charger = rien de gagné. Ni bouton ni fenêtre. L'usine reste en pause.
  - Quand Mehmet dit « il faut trouver un moyen de… », il veut d'abord des idées, pas du code.
- **Objectif « Glisse l'écran vers un côté »** : validé dans les trois caméras (`sideSeen`), pas seulement en Côtés +. Tout nouvel objectif lié à la caméra se teste dans les trois modes (`cam.js`).
- **Une foreuse pose UNE unité au sol, puis s'arrête** (demande de Mehmet, comme Factorio ; remplace tous les « tas » décrits plus haut) : `DROP` = 1, `outCap`, `pileK` (les deux cases fines du milieu, devant la flèche), dessin `drawPiles` (un objet, liseré clair, pas de case). Elle repart quand un doigt, une grue ou une voie de mine la prend. Exception : si une grue ou un train se sert directement DANS la foreuse, elle garde jusqu'à 16 dedans et ne pose rien. Dans les wagons, un objet par unité. Les icônes minerai, charbon, minerai de cuivre, bois et traverse montrent **un seul** morceau (`itemIcon0` sur la carte, `ICON` dans les menus).
- **Seule la foreuse dépose devant elle** (« tous sauf la foreuse ») : `hasDir` = foreuse, foreuse2 ; `needGrue` = scierie, pompe, four, fabricateur : ni flèche ni sens, le produit **reste dedans** ; une grue, un train ou le doigt le sort. Pleins (16), ils s'arrêtent avec une bulle « ! ». Remplace ce que dit « Sens de sortie » plus haut pour tout sauf la foreuse.
- **Appui long sur l'interface** : 520 ms, drapeau `lpOn` remis à zéro à chaque nouveau toucher. Avant, un minuteur (`lpT`) était relancé à chaque toucher et bloquait tous les boutons après un appui long (bug signalé par Mehmet, « aucun bouton ne fonctionne »). Test : `appui.js`.
- **Fabrication en chaîne** (demande de Mehmet, comme Factorio) : si un ingrédient manque mais se fabrique à la main (et est débloqué), il est fait d'abord. `planCraft(r, fois)` calcule les étapes et ce qui manque en matières de base, `maxCraft` le nombre affiché au coin de la case, `canMake` si c'est possible. File `S.cq` : `{r, n, p, pd: déjà payé, id, to: étape qui attend}` ; tout est pris au clic, le surplus et les annulations reviennent dans le sac. La fiche (appui long) montre « D'abord » ou « Il manque ». Test : `chaine.js`.
- **Grue et rangs** (demande de Mehmet, comme Factorio) : elle **prend sur les deux rangs** du tapis, en alternant (`b.pl` = dernier rang pris), et **dépose seulement sur le rang le plus loin d'elle** (`gLane`). Test : `rangs.js` (tous les sens, tapis qui roule ou bouché).
- **Étude de Factorio (wiki officiel, 23/12/2026)**, à comparer avec le jeu :
  - Charbon : foreuse à charbon 0,25 minerai/s et 27 s par charbon (~7 minerais) ; four en pierre 44 s par charbon. Foyer vide = arrêt.
  - Grue à charbon : ~58 gestes par charbon, rien au repos, **se sert elle-même** si elle attrape du charbon ; livrée avec un peu d'énergie. Chez nous : grue sans charbon.
  - Grue sur tapis : prend d'abord le rang proche, puis le loin (chez nous : alterne) ; dépose sur le rang loin ; tapis dans l'axe = rang de droite (pareil chez nous). Pour le carburant, elle s'arrête à 5 dans la machine ; ingrédients : 2 fabrications d'avance (pareil chez nous).
  - Deux foreuses à charbon face à face s'alimentent l'une l'autre. Gisement vide : la foreuse s'arrête et une icône apparaît.
  - Électricité : pompe → chaudière (charbon) → machine à vapeur → poteaux ; foreuse électrique 2× plus rapide et sans charbon. C'est ce qui remplace la corvée du charbon. Manque de courant : les machines ralentissent.
  - Séparateur : 1 sur 2, garde les rangs, filtre et priorité possibles.
- **Électricité** (accord de Mehmet : « charbon, mais aussi ensuite l'électricité ») : recherche **Vapeur** (10 $, 10 plans rouges) → **centrale à vapeur** (2×2, four + 4 engrenages + 10 fer) et **poteau** (1 bois + 1 fer → 2). Pas d'eau ni de tuyaux.
  - Réseau (`pwBuild`, refait à chaque pose/démontage par `netBuild`) : poteaux et centrales se relient seuls (fil ≤ `PWL` = 10 cases fines, arbre le plus court) et alimentent tout ce qui est à `PWR` = 4 cases fines. Rien n'est sauvegardé : tout se recalcule. `PWU` = machine → réseau, `PNET` = réseaux, `PWIRE` = fils.
  - Une centrale = `PWMAX` 8 machines **au travail** ; 1 charbon pour 6 s à pleine charge (deux fois mieux que les foyers), rien au repos ; foyer de 30, les grues et trains le remplissent jusqu'à 10. Trop de machines : toutes ralentissent. Plus de charbon : arrêt (`st2='elec'`, bulle éclair).
  - Machine branchée : la case charbon devient un éclair, elle ne prend plus de charbon sauf pour sa recette (four). S'il lui reste du charbon, il sert de secours pendant une coupure ; une foreuse à charbon redémarre donc seule.
  - Pose : zones de courant en jaune, poteaux posés à la suite, éclair et son `elec` sur chaque machine branchée. Grues et bureau : toujours sans courant. Test : `elec.js`.
- **Gisements** (`addRich`, marque `s.rich`, vaut aussi pour les parties en cours) : une case fine de plus tout autour, quantités ×3. Cause : la foreuse à charbon de Mehmet a vidé le sien en 12 min sans que ce soit clair. Gisement vide : minerai barré sur la foreuse + message, une seule fois par foreuse.
- **Schémas des recettes de Factorio** (fichiers `factorio-data`), à suivre pour les prochaines recettes : (1) l'engrenage est dans presque tout ce qui bouge ; (2) une machine contient la précédente (foreuse et chaudière contiennent un four) ; (3) le rang 2 = le rang 1 + une pièce nouvelle ; (4) les fioles sont faites d'objets qu'on fabrique déjà (verte = grue + tapis) ; (5) 2 ou 3 ingrédients, nombres simples (1, 2, 3, 5, 10) ; (6) une matière nouvelle sert ensuite partout (cuivre + fer = circuit) ; (7) temps des fioles croissant (5, 6, 24 s). Chez nous : 2, 3 et 5 respectés ; 1 et 4 à améliorer (proposé à Mehmet, pas codé).
- **Recettes suivant ces schémas** (accord de Mehmet ; remplace les anciennes recettes citées plus haut) : grue = 1 engrenage + 1 fer + 1 bois ; foreuse = 1 four + 1 engrenage + 2 fer (pas 2 : à 6 fer, le guide faisait garder le doigt appuyé 30 s) ; **plan vert = 1 grue + 1 voie de mine**. Le fabricateur sait faire `grue` et `mine` (donc aussi dans `ITEMS`). Engrenage à la main : 2 s. Les objectifs du guide comptent les étapes comprises.
- **Foreuse, sortie automatique** : `OSC` préfère maintenant un bâtiment qui prend le minerai au sol libre (sinon une seule unité au sol arrêtait la ligne four collé).
- **Équilibre mesuré** (robot `equil.js`, du premier arbre au pont, tout porté à la main, gisements posés près de la gare ; 6 parties par version, car une seule varie de plusieurs minutes) : pont à 30 min en moyenne (28 à 32,5), contre 27,5 avec les anciennes recettes (24 à 30). Même début (plans rouges 6,4 min, Mécanique 10) ; l'écart vient des plans verts (Acier à 21 min au lieu de 18). Guide du débutant : environ 195 s.
- **Guide en 3 chapitres** (Mehmet : faire jouer quelqu'un qui ne connaît pas Factorio) : (1) « Ta première usine », 15 étapes ; (2) « Ton premier kilomètre », 6 étapes : quai, rails et traverses à la main, dépôt au quai, tournée du train, 1 km posé (c'est là que le joueur comprend le but) ; (3) « Des rails sans rien faire », 6 étapes : fabricateur, recette, charbon, grue vers le quai, grue depuis le four. Code : `TUT2`, `TUT3`, `CHAP` dans `p2-ui.js`. Principe : d'abord à la main, puis la machine ; toujours un doigt ou une case qui clignote.
  - `trio()` choisit la place du quai et du fabricateur pour n'avoir que 2 grues et aucune voie entre four, fabricateur et quai (300 cartes sur 300, `geo2.js`). Fabricateur mal posé : `tLink` guide vers grue + voie + grue.
  - **Une voie tracée de machine à machine ne se mélange jamais à une autre** (`mix` dans `linePath`) : le charbon entrait dans la voie du minerai, le guide croyait la grue à charbon déjà posée et bloquait. Test : `geo3.js` (900 usines posées au hasard : 0 mélange). Secours : `tDead` fait remplir le four à la main s'il manque de quelque chose alors que la foreuse attend.
  - Pendant le guide, le train ne donne rien à la ville (sinon elle prenait les premiers rails du débutant).
  - **Quai** : ses cases se remplissent d'un toucher depuis le sac, comme une machine ; appui long = reprendre.
  - Robot : `tuto.js` ; `START=ch2_42.json` repart d'une sauvegarde de chapitre.
  - Suite possible : chapitre traverses, contrat de la ville, première recherche (aujourd'hui de simples objectifs écrits, sans doigt).
- **Zoom** jusqu'à 5 (`ZMAX`).
- **Bâtiments dans leurs cases** (Mehmet : « un peu plus haut que leurs cases ») : le relief faisait dépasser le toit au-dessus de la case. `drawBuilding` décale maintenant le dessin vers le bas de la hauteur du relief (`BFIT`) et `box` raccourcit le toit d'autant : le toit commence sur la case, le bas du mur reste au bas de la case.
- **Appli installable (PWA)** (demande de Mehmet) : `manifest.webmanifest`, `icons/` (soleil couchant sur la voie, 192/512/maskable/apple), `sw.js` (réseau d'abord, cache si hors connexion ; changer `CACHE` pour forcer). Le service worker ne s'enregistre qu'en https (ou localhost) hors cadre : il faut GitHub Pages sur `main`, l'artifact claude.ai ne s'installe pas.
- **Wagon = objet d'inventaire** (demande de Mehmet) : recette Artisanat `wagon` (4 fer, 2 bois, 4 s, pile de 10). Depuis la barre : mode pose « wagon », toucher un train à l'arrêt l'accroche (`addWagon`) ; la pose s'arrête quand il n'y en a plus. **Plus de bouton « + Wagon »** (retiré à la demande de Mehmet) : on place le wagon depuis l'inventaire (barre du bas ou menu « Placer »), puis on touche le train. Le train principal accepte un wagon **partout sur la grande ligne** s'il est à l'arrêt et que la case derrière sa queue est libre (avant : seulement au dépôt).
- **La grande ligne a son propre look** : ballast de gravier, grosses traverses sombres, rails épais avec un reflet. Les voies secondaires sont plus étroites et plus claires. La grande ligne reste construite par les ouvriers du chantier.
- Notes de Mehmet pour la suite : il a perdu de la largeur avec les cases agrandies (proposé : zoom à deux doigts) ; plus tard, passerelles ou tunnels entre la gauche et la droite ; **le plus important : la recherche et l'évolution — pouvoir tout automatiser, et avoir besoin d'automatiser.** Plan proposé (en attente de son « vas-y ») : début de partie à la main ; un Bureau d'études qui consomme des « plans » livrés en train ; recherches qui débloquent foreuses rapides, tournées automatiques, wagons, chargeurs de quai, tournée du train principal, énergie, acier, passerelles ; le chantier demande toujours plus (boulons après km 20, pont en poutres d'acier à la rivière, plus de rails par km ensuite).

**Tests (Playwright, iPhone 13)** : gestes réels (glisser pour changer de côté, poser une foreuse avec sa zone, tracer une voie au doigt, poser un petit train, tracer sa tournée) ; une usine complète (2 foreuses → fabricateur « Fer » → gare) tourne seule ; train principal gare → chantier, le chantier avance ; sauvegarde et rechargement. Aucune erreur.

**Pas encore fait / à voir avec Mehmet** : équilibre (rien de réglé), esquive entre petits trains, énergie, acier et ponts, journal complet, et les sources séparées (`patch/p2-*.js` dans le scratchpad, assemblées en un seul fichier).

## Ce qu'on garde de Mégasonique (dans l'historique git, avant le commit 97fa30e)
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
Les anciens prototypes (Gare du Désert, Mégasonique, Grande Ligne 0 et 1) et `archives/NOTES-gare-du-desert-et-megasonique.md` ne sont plus dans les fichiers depuis le 19/12. Ils restent dans l'historique git : `git show 88e84c8:<chemin>` les retrouve. Les anciennes branches (`economie-en-tension`, `incidents-objectifs`, `megasonique`, `polissage`, `terrain-extensible`) sont toutes contenues dans `main` ; Mehmet doit les supprimer sur GitHub (l'environnement refuse la suppression).

## Code du prototype 2
- Sources dans le scratchpad (`p1/patch/`) : `p2-head.html`, `p2-body.html`, `p2-core.js` (règles, carte, trains, inventaire), `p2-mine.js` (voies de mine et grues), `p2-art.js` (dessins gardés en mémoire), `p2-draw.js` (dessin, options), `p2-ui.js` (panneaux, barre du bas, toucher), `p2-loop.js` (gestes, caméra, boucle, PWA). Assemblées par `cat` dans `index.html`. Si le scratchpad a disparu, `index.html` fait foi.
- Nettoyé le 19/12 : retirés l'ancien catalogue « Construire », la feuille « Trains », leurs icônes, les CSS de la 1.4 (colonnes latérales, radar, tender) et quelques fonctions inutilisées.
