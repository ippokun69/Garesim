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

## État actuel du prototype (index.html)
- Page HTML autonome, canvas 2D en vue isométrique, sauvegarde auto (localStorage), pause / x3, jour/nuit.
- Mehmet aime le format **idle** (petites sessions) ; une version FPS viendra éventuellement plus tard.
- Déjà corrigé : placement des objets au toucher, trains qui se chevauchaient (distance de sécurité), arrêt plus court, beaucoup moins de trains.
- Retour de Mehmet : progression trop exponentielle (l'argent ne compte plus), terrain trop limité, peu de choses à faire, « manque de peps ».
- v0.2 « économie en tension » (fait) :
  - Les voyageurs arrivent en continu sur le quai et attendent un train qui s'arrête. Demande/jour = (150 + bonus ville) × fréquence (rendement décroissant) × satisfaction × tarif. Quai plein → des voyageurs repartent et la satisfaction baisse.
  - Redevance de 60 € au réseau à chaque arrêt : trop d'arrêts pour une petite ville = perte.
  - Bilan quotidien à l'aube (1 jour = 300 s) : salaires (agents d'accueil, 90 €/j, 150 voyageurs/j chacun) et entretien (quai, hall, abri, objets).
  - Tarif du droit de gare : Bas 4 € / Normal 5 € / Élevé 7 € (satisfaction et demande).
  - Coûts croissants : chaque objet identique +30 % ; un commerce en double ne rapporte rien de plus.
  - Découvert : deux bilans négatifs de suite → le réseau supprime un arrêt. On peut résilier un arrêt ou licencier.
  - Équilibrage mesuré avec un bot glouton : tout acheté vers le jour 7 (avant : jour 2). Ensuite l'argent s'accumule encore (~8 000 €/jour) : il manque des choses à acheter, ce sera le rôle du terrain extensible.
- Retour de Mehmet sur la v0.2 : « on ne fait qu'attendre ». La boucle de jeu manquait d'actions entre deux achats.
- v0.3 « incidents et contrats » (fait) :
  - Incidents toutes les ~70-120 s de jeu (après l'inauguration), une carte en haut de la scène avec 2-3 choix et un minuteur ; sans réponse, la dernière option (la pire) s'applique. Un marqueur flotte dans le décor. Liste : vieille dame, valise oubliée (colis suspect), serpent, tempête de sable (voile orange), panne d'aiguillage, intrusion sur les voies, fête au village, journaliste (dépend de la satisfaction), distributeur en panne. Coûts × (1 + 0,25 × jour).
  - Effets temporaires (S.fx) : demande, satisfaction, renfort de personnel, plus d'arrêts possibles, tempête. Affichés en pastilles dans « Comptes ».
  - Contrats du réseau : une offre à la fois (accepter/refuser), but court (voyageurs, argent gagné, satisfaction, aucun voyageur perdu, objets à installer, arrêt en plus), récompense en argent ; échec = −5 satisfaction.
- v0.4 « terrain extensible » (fait) :
  - Monde x −12..36, y −6..24 (voies et route sur toute la largeur), découpé en parcelles de 6×6. Le terrain de départ = l'ancienne carte 0..24 × 0..18 (12 parcelles). Terrain non possédé plus sombre, parcelles achetables en pointillés avec un panneau « À vendre » (visibles une fois le hall construit).
  - Achat : toucher une parcelle voisine → barre en bas de l'écran « Acheter ». Prix 600 € × 1,45^(parcelles achetées).
  - Constructions libres (après le hall) : palmier, fontaine, food truck, parking (2×2), arrêt de bus (au bord de la route, lignes 15 ou 17). Coût +30 % par exemplaire, entretien quotidien, satisfaction des constructions plafonnée à +25. Toucher une construction → démolir (50 % remboursé). Zones réservées : gare, chemin, affiches, bâtiments prévus de la ville.
  - Après le parc, la ville continue : une maison (2×2, +25 voyageurs/jour) tous les ~350 voyageurs (×1,12 à chaque fois), posée sur ton terrain libre près du centre, jamais collée aux voies. Sans place → message « achète un terrain ».
  - Bot glouton : l'argent ne s'accumule plus en fin de partie (reste < 1 000 € jusqu'au jour 16).
- v0.5 « polissage » (fait, sans nouvelle mécanique) :
  - Plus fluide : le sol (tuiles, voies, quai) est dessiné une fois dans une image en cache ; rendu ~3-5 ms au lieu de 12-20 ms. Le panneau n'est plus reconstruit à chaque fois (mise à jour fine du DOM).
  - Panneau en onglets Gare / Gestion / Terrain / Ville (pastille quand il y a quelque chose à faire), contrat épinglé en haut, textes raccourcis. Barre du haut sur une seule ligne au téléphone.
  - Moins de messages : astuces courtes (une idée à la fois), « quai plein » devient une bulle dans le décor, bilan en une ligne.
  - Début plus doux : satisfaction de départ 30, quai 30 places, satisfaction visée de base 28.
  - Rendu : ombres au sol qui tournent avec le soleil, fumée plus claire, textes flottants plus lisibles, voyageurs qui bougent en attendant, l'écran d'accueil laisse voir les trains passer.
- v0.6 « ambiance » (fait, visuels et ressenti) :
  - Sol : grains de sable, rides du vent, touffes sèches, ballast sous les voies (tout dans l'image en cache).
  - Lumière : heure dorée à l'aube et au couchant, vraie nuit bleutée ; la nuit, halos autour des fenêtres, des 3 lampadaires du quai et des phares des trains. Étoiles qui scintillent, oiseaux qui planent le jour, ombres de nuages qui glissent sur le désert.
  - Ombres des objets fixes calculées dans le cache du sol (recalculées quand le soleil a tourné) ; seules celles des trains sont live.
  - Vie : nuage de poussière quand une construction se pose, jambes qui marchent, bogies sous les voitures.
  - Interface : l'argent défile vers sa valeur et le compteur pulse (vert = gain, rouge = dépense), boutons qui s'enfoncent, messages qui s'effacent en douceur, minuteur d'incident qui clignote en rouge à la fin, astuce qui glisse quand elle change.
- Prochains chantiers : plus d'incidents (manifestation, grève, panne de train) ; voie de service ; voir avec Mehmet ce qu'il veut « faire avec ses mains ».

## Piste explorée : « Mégasonique » (megasonique/index.html)
- Après une étude des jeux similaires, Mehmet trouve l'idle passé de mode, l'idée FPS trop ambitieuse et le « roguelite par saisons » trop linéaire. Il pense à Factorio : au lieu d'une fusée, concevoir un train « mégasonique ».
- Prototype v0.1 (test du plaisir, à part de Gare du Désert) : on ouvre des mines (charbon, fer) sur des gisements, on pose des fonderies (1 charbon + 1 minerai → 1 acier), et on trace au doigt des voies entre deux bâtiments. Une draisine y fait la navette toute seule et transporte ce que l'un produit et l'autre accepte. Tout se paie en acier livré aux Ateliers. Objectif : locomotive à vapeur (160 acier + 60 charbon, on démarre avec 120 acier) → les draisines deviennent des trains à vapeur (2× plus rapides, plus de place).
- Simplifications voulues : voies point à point (pas d'aiguillages ni de signaux), les trains se croisent sans collision. Carte aléatoire 30×22 (graine).
- Époques prévues : vapeur → diesel → électrique (caténaire, sous-stations) → grande vitesse → maglev → mégasonique (tube sous vide).
- v0.2 : Mehmet trouve que la vue iso ne convient pas → **vue de dessus** façon Factorio (cases carrées, léger relief : on voit la façade des bâtiments, ombres vers le bas à droite). Les trains s'arrêtent au bord des bâtiments, locomotive devant dans le sens de la marche. Mines plus productives (0,7/s) et astuce « ouvre une 2ᵉ mine de charbon » quand le charbon traîne.
- v0.3 : caméra inclinée (sol écrasé à 78 %, hauteurs plus marquées) et objets penchés vers la gauche pour voir leur flanc droit ; brume légère en haut de l'écran ; vue de départ centrée sur les Ateliers et les premiers gisements.
- v0.4 : au téléphone, le panneau du bas devient un **tiroir** caché : le terrain prend tout l'écran. Une jauge 🚂 dans la barre du haut montre l'avancement et ouvre le tiroir ; un bouton « Construire la locomotive ! » apparaît sur le terrain quand c'est payable. Le son se coupe depuis le tiroir.
- v0.5 « croisements » : Mehmet veut que les trains ne se rentrent plus dedans. Une case partagée par deux voies = un croisement avec un feu (vert/rouge). Un train réserve d'un coup les croisements trop proches pour s'arrêter entre eux, et n'attend jamais posé dessus (pas de collision ni de blocage, vérifié sur 15 cartes chargées). (Règle des quais sans croisement abandonnée en v1.0, voir plus bas.)
- Nuit du 16/12 (Mehmet dort, consigne : « améliore le gameplay de base, essaie, teste, recommence ») :
  - Lisibilité : débit /min sous l'acier et le charbon (HUD), bulles d'état sur les bâtiments (📦 plein, ⚠️ manque ⚫/🟤/🛢️, 🛤️ relie-moi, ⏳ s'épuise, 🪨 épuisée), explication dans la barre de sélection, débit par voie.
  - v0.6 « jalons » : chaque livraison aux Ateliers remplit une barre dorée (en haut). Pleine → pause et choix d'1 amélioration parmi 3 (mines, fours, roues, grue de quai, ridelles, entrepôts, rails d'occasion, ferraille, filon riche). Une carte toutes les ~45-70 s.
  - Gisements finis : 240 près des Ateliers, 600 plus loin ; alerte à 25 %, mine « épuisée » ensuite. Des prospecteurs trouvent un nouveau gisement quand un type n'a plus de filon libre (pas de blocage possible).
  - v0.7 « diesel » : après la vapeur, découverte du pétrole (flaques, anneau doré), puits (chevalet de pompage), raffinerie (2 🛢️ → 1 ⛽), objectif locomotive diesel (200 🔩 + 100 ⛽) → trains jaunes encore plus rapides. Chip ⛽ remplace ⚫ au téléphone.
  - v0.8 « imprévus » (inspiré des incidents de Gare du Désert, que Mehmet avait aimés) : toutes les ~60-110 s, une voie ensablée (3 touchers pour dégager), un train en panne (1 toucher) ou une caisse d'acier perdue près des Ateliers (1 toucher = bonus). Bulle « 👆 » avec compte à rebours ; sans réaction tout se règle seul (60 s / 25 s / 30 s). Joueur réactif ≈ 20 % plus rapide.
  - v0.9 « chrono » : temps de jeu noté à chaque locomotive, records gardés (localStorage `megasonique-records`), écran de fin avec résumé et « Rejouer (battre le record) ».
  - Joueur auto complet (réactif, 6 cartes) : vapeur ~4-6 min, diesel ~10-13,5 min avec une seule fonderie ; passif : plus lent, parfois pas de diesel en 30 min ; l'acier est le frein à la fin (astuce « 2ᵉ fonderie »).
- v1.0 (17/12, demande de Mehmet : « je ne voulais pas supprimer les croisements, mais des feux ») :
  - Croisements permis partout, même collés aux bâtiments et aux quais. Feux plus malins : un train garé à quai sur un croisement attendu repart (cède le passage) ; priorité au train qui attend depuis le plus longtemps ; en dernier recours (blocage rare) un train « rentre au dépôt » dans son bâtiment et revient quand c’est libre. Vérifié : jamais deux trains sur un croisement, aucun blocage définitif sur 15 cartes surchargées.
  - **Modifier une voie** : toucher une voie → « ✏️ Modifier » → on la redessine (l’ancienne en bleu). On paie seulement les cases en plus, ou on récupère la moitié des cases en moins ; les wagons sont gardés.
- v2.0 « réseau libre » (18/12, demande de Mehmet : « créer les voies plus précisément et librement, et les trains vont là où il y a besoin ») :
  - Rails peints case par case au doigt (outil Voie), n'importe où, en partant d'un bâtiment ou d'un rail : embranchements, boucles, voie double. Un rail qui touche un bâtiment en fait une gare ; on peut traverser un bâtiment. 1 🔩 par case. Outil **Gomme** 🧽 (toucher ou glisser) : retire des rails, moitié remboursée, refusé si un train va y passer. Au téléphone : un doigt dessine, deux doigts bougent la carte.
  - Trains libres, achetés aux Ateliers (10 🔩, +4 par train) ; on démarre avec une draisine. Chaque train choisit seul sa course : il prend ce qui déborde et l'amène là où ça manque (fonderie à sec en priorité, entrée d'une usine pleine en dernier, Ateliers : acier toujours, charbon/gazole seulement ce que l'objectif demande), avec un tour de rôle entre les liaisons. Toucher un train : sa course (trajet surligné) et « + Wagon ».
  - Feux : avant de partir, un train réserve toutes les cases de son trajet (file d'attente par case, dans l'ordre des départs) → jamais deux trains sur une case, jamais de blocage (vérifié sur 12 réseaux au hasard avec 12 trains). Au départ il évite les rails déjà réservés : une 2ᵉ voie parallèle sert d'évitement (attente divisée par ~2). Feu dessiné sur chaque embranchement.
  - Les trains disparaissent dans les bâtiments pendant le chargement (pastille 🚂×n). Astuce « achète un train » seulement si une mine/usine déborde alors que tous les trains sont pris.
  - Joueur auto qui suit les astuces (4 trains) : vapeur 4 min 45-7 min 20, diesel 12-16 min. Anciennes sauvegardes converties (rails + un train par ancienne voie).
- v2.1 (18/12) — retours de Mehmet sur la v2.0 : trains qui disparaissent dans les bâtiments = bien, « amusant de les regarder faire » ; mais on oublie que l'outil Voie est actif et on pose des rails sans faire exprès, et le tracé manque de précision.
  - Tracé « en projet » : les traits s'ajoutent en bleu sans rien payer ; barre « ✓ Poser · N 🔩 / ↩︎ dernier trait / ✕ tout annuler ». Après validation, retour automatique sur « Voir ». Gomme pareil (projet rouge, « ✓ Retirer »).
  - Cadre doré (rouge pour la Gomme) autour du terrain tant qu'un outil de tracé est actif ; zoom auto à 0,95 minimum en prenant l'outil.
  - Précision : on ne passe à la case suivante que si le doigt est sorti de la case actuelle d'au moins 0,2 case (plus de zigzag sur les bords) ; prix affiché au-dessus du doigt ; case sous le doigt encadrée de blanc.
- Joueur auto : locomotive en ~5 min à vitesse ×1 avec l'installation minimale (1 mine de chaque, 1 fonderie, 4 voies).

## Nouvelle direction : « La Grande Ligne » (GDD en cours, rien de codé)
- Factorio western sur téléphone vertical : une voie principale qui descend vers l'Ouest, bâtiments à 3 cases du rail max, voies d'évitement, chantier qui avance si on lui livre des rails, brouillard en dessous.
- But final : le Clou d'or (jonction avec une compagnie rivale qui monte du Pacifique). Zones : plaines → désert → terres amérindiennes → montagnes → côte.
- Couches plus tard, une à la fois : ouvriers (manger + dormir), recherche (dossiers livrés au Bureau des ingénieurs), cartes de décision (terres, prisonniers…, traitées sérieusement).
- Prototype 0 = seulement les Plaines, 5 bâtiments (scierie, mine fer, mine charbon, forge, atelier de rails), trains auto de Mégasonique v2, but km 100. Pas d'ouvriers, recherche, décisions ni rival.
- Mehmet veut qu'on lui explique les contraintes et qu'on lui dise non quand une idée a un coût caché.
- GDD : https://claude.ai/artifact/CZNioPSnfaxBwQRyHMxzZs · planche d'ambiance : https://claude.ai/artifact/LgeUJanygoHZC9oSCshrEL

## Technique visée pour la version finale
Godot 4 + GDScript, modèles Blender en .glb, PC Windows (GPU AMD), Git/GitHub.
